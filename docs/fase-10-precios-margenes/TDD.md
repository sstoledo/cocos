# TDD — Implementación de Precios y Márgenes

## Referencia
- **PRD**: `docs/PRD-pricing-margin.md`

---

## Pieza 1: Backend — Migraciones y Entidades

### 1.1 Migración: Agregar campos a Product

```sql
ALTER TABLE product 
  ADD COLUMN last_price_buy DECIMAL(10,2) DEFAULT 0,
  ADD COLUMN margin_percent DECIMAL(5,2) DEFAULT 30;
```

### 1.2 Migración: Crear product_price_history

```sql
CREATE TABLE product_price_history (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  code_product VARCHAR(50) NOT NULL,
  price_buy DECIMAL(10,2) NOT NULL,
  price_sell DECIMAL(10,2) NOT NULL,
  margin_percent DECIMAL(5,2) NOT NULL,
  id_lot UUID,
  id_purchase_order UUID,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_pph_code_product ON product_price_history(code_product);
CREATE INDEX idx_pph_created_at ON product_price_history(created_at);
```

---

## Pieza 2: Backend — Modificación de Servicios

### 2.1 PurchaseOrderService.receiveOrder()

**Comportamiento nuevo:**
Por cada item recibido:
1. Buscar producto por `codeProduct`
2. Guardar `oldPriceBuy = product.lastPriceBuy`
3. Actualizar `product.lastPriceBuy = item.priceBuy`
4. Calcular `suggestedPrice = item.priceBuy × (1 + product.marginPercent / 100)`
5. Redondear `suggestedPrice` a 2 decimales
6. Crear registro en `ProductPriceHistory`:
   ```typescript
   {
     codeProduct: item.codeProduct,
     priceBuy: item.priceBuy,
     priceSell: product.price,
     marginPercent: product.marginPercent,
     idLot: createdLot.id,
     idPurchaseOrder: order.id
   }
   ```
7. Si `oldPriceBuy > 0` y `oldPriceBuy !== item.priceBuy`:
   - Crear notificación `PRICE_SUGGESTION`

**Casos de test:**

| # | Caso | Esperado |
|---|------|----------|
| T1 | Recibir item con costo 18 (producto tenía lastPriceBuy 15) | lastPriceBuy actualizado a 18, notificación PRICE_SUGGESTION generada |
| T2 | Recibir item con costo 18 (producto no tenía lastPriceBuy) | lastPriceBuy = 18, sin notificación (no hay cambio respecto a nada) |
| T3 | Recibir item con costo 18 (producto ya tenía lastPriceBuy 18) | lastPriceBuy = 18, sin notificación (costo igual) |
| T4 | marginPercent = 30, priceBuy = 22 | suggestedPrice = 28.60 |
| T5 | marginPercent = 0, priceBuy = 22 | suggestedPrice = 22.00 |
| T6 | Registro en product_price_history | Todos los campos poblados correctamente |

### 2.2 SaleService.checkout()

**Comportamiento nuevo:**
Después de validar stock y antes de crear la venta:

```typescript
const warnings = [];
for (const item of items) {
  const product = await productRepository.findOne({ code: item.productCode });
  if (product.lastPriceBuy > 0) {
    const margin = ((item.priceUnit - product.lastPriceBuy) / item.priceUnit) * 100;
    if (margin < 10) {
      warnings.push({ productCode: item.productCode, marginPercent: margin });
    }
  }
}
```

Incluir `warnings` en la respuesta.

**Casos de test:**

| # | Caso | Esperado |
|---|------|----------|
| T7 | priceUnit = 25, lastPriceBuy = 15 | margin = 40%, sin warning |
| T8 | priceUnit = 25, lastPriceBuy = 23 | margin = 8%, warning incluido |
| T9 | priceUnit = 25, lastPriceBuy = 0 | Sin warning (no hay costo registrado) |
| T10 | priceUnit = 25, lastPriceBuy = 25 | margin = 0%, warning incluido |
| T11 | Múltiples items, uno con warning | Respuesta incluye solo el item con warning |
| T12 | Transacción con warning | Venta se crea igual, warning es informativo |

### 2.3 NotificationService — Nuevos tipos

Agregar a `NotificationType` enum:
```typescript
PRICE_SUGGESTION = 'PRICE_SUGGESTION',
MARGIN_ALERT = 'MARGIN_ALERT',
```

**Casos de test:**

| # | Caso | Esperado |
|---|------|----------|
| T13 | Generar PRICE_SUGGESTION | Notificación con metadata completa |
| T14 | Generar MARGIN_ALERT para producto con margen 12% | Notificación HIGH priority |
| T15 | No duplicar MARGIN_ALERT si ya existe no leída | Evitar spam |

---

## Pieza 3: Backend — Dashboard de Márgenes

### 3.1 GET /api/dashboard/margin-evolution

**Query:**
```sql
WITH daily_margins AS (
  SELECT 
    DATE(created_at) as date,
    code_product,
    price_buy,
    price_sell,
    ((price_sell - price_buy) / price_sell * 100) as margin
  FROM product_price_history
  WHERE created_at >= $1 AND created_at <= $2
)
SELECT 
  code_product,
  AVG(margin) as avg_margin,
  MAX(margin) as max_margin,
  MIN(margin) as min_margin
FROM daily_margins
GROUP BY code_product
```

**Casos de test:**

| # | Caso | Esperado |
|---|------|----------|
| T16 | Histórico de 3 meses con datos | Array con evolución por producto |
| T17 | Sin datos en el período | Array vacío, overall averageMargin = 0 |
| T18 | Un producto con margen decreciente | trend = "decreasing" |
| T19 | Producto con margen < 15% | Incluido en lowMarginProducts |

### 3.2 GET /api/dashboard/product-margin/:code

**Casos de test:**

| # | Caso | Esperado |
|---|------|----------|
| T20 | Producto con histórico | Array de dataPoints ordenados por fecha |
| T21 | Producto sin histórico | Array vacío |

---

## Pieza 4: Frontend — Dashboard

### 4.1 MarginEvolutionChart

**Props:** `{ data: MarginEvolutionData }`

**Comportamiento:**
- Recharts LineChart con margen promedio del negocio por día/semana
- Línea horizontal punteada en el umbral (default 15%)
- Tooltip: "Semana del 01/04: Margen promedio 32%"
- Color rojo cuando el margen está bajo del umbral

**Casos funcionales:**

| # | Caso | Esperado |
|---|------|----------|
| T22 | Datos de 30 días | Gráfico con 30 puntos |
| T23 | Margen baja de 20% a 12% | Línea cambia a color rojo en el punto donde cruza 15% |
| T24 | Sin datos | Estado vacío con mensaje "No hay datos de margen" |

### 4.2 LowMarginAlert

**Props:** `{ products: LowMarginProduct[], threshold: number }`

**Comportamiento:**
- Tabla con productos que tienen margen < threshold
- Columnas: Producto, Costo, Precio Venta, Margen %, Precio Sugerido, Acción
- Botón "Actualizar precio" abre modal de edición rápida
- Se actualiza al cambiar el rango de fechas del dashboard

**Casos funcionales:**

| # | Caso | Esperado |
|---|------|----------|
| T25 | 3 productos con margen < 15% | Tabla con 3 filas |
| T26 | Ningún producto con margen bajo | Componente oculto o mensaje "Todos los márgenes están OK" |
| T27 | Click en "Actualizar precio" | Abre modal con precio sugerido pre-cargado |

---

## Pieza 5: Frontend — Checkout / Proforma

### 5.1 Manejo de warnings en checkout

**Comportamiento:**
- Después de llamar a `checkout()`, verificar si `response.warnings` tiene items
- Si tiene, mostrar SweetAlert con:
  - Título: "⚠️ Revisar precios"
  - Lista: "Filtro de aceite — Margen: 8.5% (costo: 22.00, venta: 25.00)"
  - Botones: "Continuar igual" / "Revisar precios"

**Casos funcionales:**

| # | Caso | Esperado |
|---|------|----------|
| T28 | Checkout sin warnings | Flujo normal, redirige a ventas |
| T29 | Checkout con 2 warnings | SweetAlert muestra ambos productos |
| T30 | Usuario click "Continuar igual" | Venta se completa, redirige a ventas |
| T31 | Usuario click "Revisar precios" | Redirige a /dashboard/productos con filtros |

---

## Pieza 6: Frontend — Recepción de Órdenes

### 6.1 Modal de sugerencia de precio

**Comportamiento:**
- Aparece después de confirmar la recepción de una orden de compra
- Solo si hay productos cuyo `lastPriceBuy` cambió
- Tabla: Producto | Costo Anterior | Costo Nuevo | Precio Actual | Precio Sugerido | Checkbox "Aplicar"
- Botón "Aplicar seleccionados" actualiza `Product.price` para los marcados

**Casos funcionales:**

| # | Caso | Esperado |
|---|------|----------|
| T32 | Recepción sin cambio de costos | Modal no aparece |
| T33 | Recepción con 2 productos de costo cambiado | Modal con 2 filas |
| T34 | Marcar 1 de 2 productos y aplicar | Solo ese producto actualiza su precio de venta |
| T35 | Precio sugerido respeta marginPercent | Si margin=30 y costo=22, sugerido=28.60 |

---

## Pieza 7: ProductPriceHistory — Página de detalle

### 7.1 Página /dashboard/productos/[code]/historial-precios

**Backend:**
- `GET /api/product/:code/price-history?page=1&limit=20`
- Paginado, ordenado por fecha DESC

**Frontend:**
- Tabla con: Fecha, Costo, Precio Venta, Margen %, Orden de Compra (link)
- Gráfico de líneas: costo y precio de venta en el tiempo
- Gráfico de líneas: margen % en el tiempo

**Casos funcionales:**

| # | Caso | Esperado |
|---|------|----------|
| T36 | Producto con 10 registros | Tabla paginada, gráfico con 10 puntos |
| T37 | Click en orden de compra | Navega al detalle de la orden |
| T38 | Sin registros | Mensaje "Este producto aún no tiene historial de precios" |

---

## Orden de Implementación Completo

```
1. Backend: Migraciones (Product + product_price_history)
2. Backend: Modificar Product entity + DTOs (UpdateProductDto)
3. Backend: Modificar PurchaseOrderService.receiveOrder()
4. Backend: Modificar SaleService.checkout()
5. Backend: Agregar tipos de notificación
6. Backend: Endpoints de dashboard de márgenes
7. Backend: Endpoint de histórico por producto
8. Frontend: Actualizar interfaces (Product, PriceHistory)
9. Frontend: MarginEvolutionChart component
10. Frontend: LowMarginAlert component
11. Frontend: Integrar en dashboard/page.tsx
12. Frontend: Actualizar checkout para manejar warnings
13. Frontend: Modal de sugerencia de precio en recepción
14. Frontend: Página de histórico de precios por producto
15. Commits atómicos
```

---

## Dependencias a Implementar Primero

- [ ] `fase8-gestion-proveedores.md` debe estar implementado (recibir órdenes)
- [ ] `checkout.tdd.md` debe estar implementado (checkout transaccional)
- [ ] `dashboard-home.tdd.md` debe estar implementado (dashboard base)
- [ ] `fase9-notificaciones.md` debe estar implementado (sistema de notificaciones)

**Nota**: Todas estas dependencias YA están implementadas en código. Este TDD asume que existen.
