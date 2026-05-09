# PRD — Cocos: Gestión de Precios y Márgenes

## Visión General

Sistema de control de precios y márgenes de ganancia para el negocio automotriz Cocos. Permite trackear la evolución de costos por producto, sugerir precios de venta basados en márgenes objetivo, validar márgenes en cada venta, y visualizar la salud financiera del negocio mediante métricas de margen.

**Contexto del negocio**: Cocos es un centro automotriz que vende repuestos al público final y realiza servicios mecánicos. Los precios de compra de los distribuidores varían constantemente por escasez, temporada y condiciones del mercado. Sin un control de márgenes, el negocio puede vender productos a pérdida sin darse cuenta.

---

## Estado Actual del Manejo de Precios

### Lo que YA existe (implementado)

| Componente | Descripción |
|------------|-------------|
| `Product.price` | Precio de venta único por producto (editable manualmente) |
| `Lot.priceBuy` | Precio de compra de cada lote recibido |
| `Lot.priceLot` | Total del lote (`quantity × priceBuy`) |
| `DetailSale.priceUnit` | Precio al que se vendió en cada transacción |
| Dashboard `profit-margin` | Cálculo de ingresos vs costos usando `departure_lot.quantity × lot.priceBuy` |

### Problemas identificados

| # | Problema | Impacto |
|---|----------|---------|
| 1 | No hay `lastPriceBuy` en Product | No se sabe cuál fue el último costo sin revisar lotes |
| 2 | No hay `marginPercent` en Product | No hay un margen objetivo por producto |
| 3 | No hay histórico de precios | No se puede ver la evolución de costos ni precios |
| 4 | Checkout no valida márgenes | El cajero puede vender a pérdida sin alertas |
| 5 | No hay alertas de margen bajo | Los productos pueden quedar con margen negativo sin avisar |
| 6 | No hay dashboard de evolución de márgenes | El dueño no ve si sus márgenes se están deteriorando |

---

## Requerimientos Funcionales

### R1: Campos nuevos en Product

**Backend — Entidad `Product` (modificación)**

```typescript
@Entity()
export class Product {
  // ... campos existentes ...
  
  @Column('decimal', { precision: 10, scale: 2, default: 0 })
  lastPriceBuy: number;        // Último precio de compra (se actualiza automático)
  
  @Column('decimal', { precision: 5, scale: 2, default: 30 })
  marginPercent: number;       // Margen objetivo % (default 30%)
  
  // ... resto de campos ...
}
```

**Reglas:**
- `lastPriceBuy` se actualiza automáticamente cuando se recibe una orden de compra (`POST /purchase-order/:id/receive`)
- `marginPercent` es editable por producto, con rango 0% - 200%
- Si `lastPriceBuy > 0`, el sistema puede sugerir: `price = lastPriceBuy × (1 + marginPercent / 100)`

---

### R2: Tabla ProductPriceHistory

**Backend — Nueva entidad**

```typescript
@Entity('product_price_history')
export class ProductPriceHistory {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ nullable: false })
  codeProduct: string;         // FK → Product.code

  @Column('decimal', { precision: 10, scale: 2 })
  priceBuy: number;            // Costo de compra

  @Column('decimal', { precision: 10, scale: 2 })
  priceSell: number;           // Precio de venta al momento del registro

  @Column('decimal', { precision: 5, scale: 2 })
  marginPercent: number;       // Margen % configurado al momento

  @Column({ nullable: true })
  idLot: string;               // Referencia al lote (opcional)

  @Column({ nullable: true })
  idPurchaseOrder: string;      // Referencia a orden de compra (opcional)

  @CreateDateColumn()
  createdAt: Date;
}
```

**Reglas:**
- Se crea automáticamente al recibir una orden de compra (un registro por producto recibido)
- Se crea automáticamente cuando se actualiza `Product.price` manualmente
- Permite ver la evolución: "Ene: costo 15, venta 25, margen 40% → Mar: costo 18, venta 25, margen 28%"

---

### R3: Sugerencia de precio al recibir mercadería

**Backend — Modificación en PurchaseOrderService.receiveOrder()**

Al recibir una orden de compra:
1. Actualizar `Product.lastPriceBuy = item.priceBuy`
2. Calcular precio sugerido: `suggestedPrice = item.priceBuy × (1 + product.marginPercent / 100)`
3. Redondear a 2 decimales
4. Si `suggestedPrice !== product.price`, crear notificación tipo `PRICE_SUGGESTION`:
   ```json
   {
     "type": "PRICE_SUGGESTION",
     "title": "Revisar precio de venta",
     "message": "Filtro de aceite: costo subió a S/ 22.00 (antes S/ 18.00). Precio sugerido con margen del 30%: S/ 28.60. Precio actual: S/ 25.00.",
     "metadata": {
       "productCode": "PROD-001",
       "oldPriceBuy": 18.00,
       "newPriceBuy": 22.00,
       "currentPriceSell": 25.00,
       "suggestedPrice": 28.60,
       "marginPercent": 30
     }
   }
   ```

**Frontend — Modal de confirmación al recibir**

En el modal de recepción de orden de compra, después de confirmar:
- Si hay productos con sugerencia de precio, mostrar modal: "Se detectaron cambios de costo. ¿Deseas revisar los precios de venta?"
- Tabla con: producto, costo anterior, costo nuevo, precio actual, precio sugerido, botón "Actualizar"

---

### R4: Validación de márgenes en checkout

**Backend — Modificación en SaleService.checkout()**

Antes de crear la venta, para cada item:
```typescript
const margin = ((item.priceUnit - product.lastPriceBuy) / item.priceUnit) * 100;
if (margin < 10) {
  // No bloquear, pero incluir warning en la respuesta
  warnings.push({
    productCode: item.productCode,
    priceUnit: item.priceUnit,
    lastPriceBuy: product.lastPriceBuy,
    marginPercent: margin,
    message: `Margen de ganancia bajo: ${margin.toFixed(1)}%`
  });
}
```

La respuesta del checkout incluye:
```json
{
  "sale": { ... },
  "details": [ ... ],
  "departureLots": [ ... ],
  "warnings": [
    {
      "productCode": "PROD-001",
      "marginPercent": 8.5,
      "message": "Margen de ganancia bajo: 8.5%"
    }
  ]
}
```

**Frontend — Proforma/Checkout**

- Al confirmar compra, si el backend devuelve `warnings`, mostrar SweetAlert de confirmación:
  - "⚠️ Algunos productos tienen margen de ganancia bajo:"
  - Lista de productos con margen < 10%
  - Botones: "Continuar igual" / "Revisar precios"
  - Si elige "Revisar precios", redirigir a edición de productos

---

### R5: Dashboard de evolución de márgenes

**Backend — Nuevos endpoints**

1. `GET /api/dashboard/margin-evolution`
   - Query params: `?days=30` (default), `?productCode=PROD-001` (opcional)
   - Response:
     ```json
     {
       "period": { "from": "2026-04-01", "to": "2026-04-30" },
       "overall": {
         "averageMargin": 32.5,
         "trend": "decreasing"   // "increasing" | "decreasing" | "stable"
       },
       "byProduct": [
         {
           "productCode": "PROD-001",
           "productName": "Filtro de aceite",
           "currentMargin": 18.0,
           "previousMargin": 35.0,
           "trend": "decreasing",
           "dataPoints": [
             { "date": "2026-04-01", "priceBuy": 15.00, "priceSell": 25.00, "margin": 40.0 },
             { "date": "2026-04-15", "priceBuy": 18.00, "priceSell": 25.00, "margin": 28.0 },
             { "date": "2026-04-30", "priceBuy": 22.00, "priceSell": 25.00, "margin": 12.0 }
           ]
         }
       ],
       "lowMarginProducts": [
         { "productCode": "PROD-001", "margin": 12.0, "threshold": 15 }
       ]
     }
     ```

2. `GET /api/dashboard/product-margin/:code`
   - Detalle de margen de un producto específico con histórico

**Frontend — Nuevos componentes**

1. **MarginEvolutionChart** (en dashboard):
   - Gráfico de líneas: margen promedio del negocio a lo largo del tiempo
   - Línea de umbral configurable (default 15%)
   - Tooltip: "Abril: margen promedio 32% → Mayo: 28% → Junio: 24%"

2. **LowMarginAlert** (en dashboard):
   - Tabla de productos con margen < `threshold` (default 15%)
   - Columnas: producto, costo actual, precio venta, margen %, precio sugerido, botón "Actualizar precio"
   - Se actualiza automáticamente cuando cambian los costos

3. **ProductMarginDetail** (nueva página o modal):
   - Gráfico de líneas del margen de UN producto específico
   - Tabla del histórico completo
   - Comparativa con proveedores

---

### R6: Notificaciones de margen bajo

**Backend — Nuevo tipo de notificación**

Agregar a `NotificationType`:
```typescript
PRICE_SUGGESTION = 'PRICE_SUGGESTION',   // Sugerir actualizar precio de venta
MARGIN_ALERT = 'MARGIN_ALERT',           // Margen actual bajo del umbral
```

**Reglas de generación:**
- `PRICE_SUGGESTION`: Se genera al recibir orden de compra con costo diferente al anterior
- `MARGIN_ALERT`: Se genera cuando el margen de un producto cae bajo del umbral (default 15%). Verificación diaria o al checkout.

---

## Requerimientos No Funcionales

- **Umbral de margen bajo**: Configurable global, default 15%
- **Precisión decimal**: 2 decimales para precios, 1 decimal para porcentajes
- **Performance**: El cálculo de margen en checkout debe agregar < 50ms a la transacción
- **Histórico**: Conservar registros por 2 años (TTL futuro configurable)
- **Redondeo de precios sugeridos**: Redondeo estándar a 2 decimales (ej: 28.60, no 28.599)

---

## Dependencias

- **Módulo Productos**: existente. Se agregan campos `lastPriceBuy` y `marginPercent`
- **Módulo Lotes**: existente. `Lot.priceBuy` ya existe
- **Módulo Órdenes de Compra**: existente. Se modifica `receiveOrder()` para actualizar `lastPriceBuy`
- **Módulo Ventas**: existente. Se modifica `checkout()` para validar márgenes
- **Módulo Dashboard**: existente. Se agregan endpoints de márgenes
- **Módulo Notificaciones**: existente. Se agregan tipos `PRICE_SUGGESTION` y `MARGIN_ALERT`

---

## Criterios de Aceptación

1. ✅ Al recibir una orden de compra, `Product.lastPriceBuy` se actualiza automáticamente
2. ✅ Al recibir una orden de compra con costo diferente, se genera notificación de sugerencia de precio
3. ✅ El dashboard muestra el margen promedio del negocio y su tendencia
4. ✅ Productos con margen < 15% aparecen en alerta en el dashboard
5. ✅ El checkout incluye warnings si algún item deja margen < 10%
6. ✅ Se puede ver el histórico de precios y márgenes de cada producto
7. ✅ La sugerencia de precio respeta el `marginPercent` configurado por producto

---

## Fuera de Alcance (por ahora)

- Múltiples listas de precios (mayorista/minorista) — No aplica al modelo de negocio actual
- Tier pricing (precios por cantidad) — Posible en futuro, no prioritario
- Ajustes masivos de precios ("subir todos los productos 10%") — Posible feature futura
- Precios por cliente específico — Posible si se abre canal B2B

---

## Orden de Implementación Sugerido

```
Fase 1 — Fundamentos (Backend)
  1. Migración: agregar lastPriceBuy y marginPercent a Product
  2. Migración: crear tabla product_price_history
  3. Modificar PurchaseOrderService.receiveOrder() para actualizar lastPriceBuy
  4. Modificar PurchaseOrderService.receiveOrder() para crear registro en product_price_history
  5. Modificar SaleService.checkout() para calcular y devolver warnings de margen

Fase 2 — Notificaciones
  6. Agregar tipos PRICE_SUGGESTION y MARGIN_ALERT
  7. Generar notificación al recibir orden con costo cambiado
  8. Generar notificación de MARGIN_ALERT periódica

Fase 3 — Dashboard (Backend)
  9. Endpoint GET /dashboard/margin-evolution
  10. Endpoint GET /dashboard/product-margin/:code

Fase 4 — Dashboard (Frontend)
  11. Componente MarginEvolutionChart
  12. Componente LowMarginAlert
  13. Integrar en dashboard/page.tsx

Fase 5 — Frontend de Checkout
  14. Mostrar warnings de margen en Proforma
  15. Modal de confirmación si hay márgenes bajos

Fase 6 — Frontend de Recepción
  16. Modal de sugerencia de precio al recibir orden de compra
  17. Botón rápido "Aplicar precio sugerido" en notificaciones
```
