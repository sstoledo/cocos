# PRD + TDD — Fase 8: Gestión de Proveedores Mejorada

## Visión General

Transformar el módulo de proveedores de un CRUD simple a un sistema de órdenes de compra que cierra el ciclo de abastecimiento: crear orden → enviar al proveedor → recibir mercadería → generar lotes automáticamente. Esto conecta proveedores con inventario de forma trazable.

---

## Estado Actual

### Proveedor — CRUD existente
- Entidad: `id`, `name`, `address`, `phone`, `email`, `isActive`
- Endpoints: POST, GET, GET/:id, PATCH/:id, DELETE/:id
- Frontend: tabla + modales (crear, editar, ver, eliminar)
- Relación: Product tiene FK `idProvider` → Provider

### Lotes — Sistema actual
- Se crean manualmente desde `/dashboard/lotes/create`
- Campos: `codeProduct`, `quantity`, `dateEntry`, `priceBuy`, `priceLot`
- No hay referencia a qué proveedor lo suministró (se infiere por el producto)
- No hay trazabilidad de órdenes de compra

---

## Nuevos Requerimientos

### R1: Entidad PurchaseOrder (Orden de Compra)
```typescript
@Entity()
export class PurchaseOrder {
  id: string;                    // UUID
  orderNumber: string;           // auto-generado: OC-2026-0001
  idProvider: string;            // FK → Provider
  status: PurchaseOrderStatus;   // DRAFT, SENT, PARTIAL, RECEIVED, CANCELLED
  notes: string;                 // observaciones
  totalEstimated: number;        // decimal(10,2) — suma de items × priceBuy
  dateCreated: Date;
  dateExpected: Date;            // fecha esperada de recepción
  dateReceived: Date;            // fecha real de recepción (nullable)
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

**Estados:**
```
DRAFT → SENT → PARTIAL → RECEIVED
  ↓                        
CANCELLED (solo desde DRAFT o SENT)
```

### R2: Entidad PurchaseOrderItem
```typescript
@Entity()
export class PurchaseOrderItem {
  id: string;                    // UUID
  idPurchaseOrder: string;       // FK → PurchaseOrder
  codeProduct: string;           // FK → Product.code
  quantityOrdered: number;       // cantidad solicitada
  quantityReceived: number;      // cantidad recibida (default 0)
  priceBuy: number;              // precio unitario de compra
  isActive: boolean;
}
```

### R3: Flujo de Orden de Compra

**Crear (DRAFT):**
- Seleccionar proveedor
- Agregar productos (solo los del proveedor seleccionado)
- Definir cantidad y precio de compra por item
- Guardar como borrador

**Enviar (SENT):**
- Marcar como enviada al proveedor
- Registrar fecha esperada de recepción
- (Futuro: enviar email al proveedor)

**Recibir (PARTIAL o RECEIVED):**
- Endpoint: `POST /purchase-order/:id/receive`
- Body: array de `{ itemId, quantityReceived }`
- Por cada item recibido:
  - Actualizar `quantityReceived` en PurchaseOrderItem
  - Crear un `Lot` nuevo automáticamente:
    - `codeProduct` = item.codeProduct
    - `quantity` = quantityReceived
    - `dateEntry` = now
    - `priceBuy` = item.priceBuy
    - `priceLot` = quantityReceived × priceBuy
  - Actualizar `Product.lastPriceBuy = item.priceBuy`
  - Crear registro en `ProductPriceHistory`:
    - `codeProduct`, `priceBuy`, `priceSell` (actual), `marginPercent` (actual), `idLot`, `idPurchaseOrder`
  - Si `oldPriceBuy !== item.priceBuy`, generar notificación `PRICE_SUGGESTION` con precio sugerido (`priceBuy × (1 + marginPercent/100)`)
  - Esto actualiza el stock automáticamente
- Si todos los items tienen quantityReceived >= quantityOrdered → status = RECEIVED
- Si al menos uno tiene quantityReceived > 0 pero no todos completos → status = PARTIAL

**Cancelar:**
- Solo desde DRAFT o SENT
- No afecta stock (no se recibió nada)
- Si tiene recepciones parciales, NO se puede cancelar

### R4: API Endpoints

```
POST   /purchase-order              — crear orden (DRAFT)
GET    /purchase-order              — listar órdenes (paginado + filtros)
GET    /purchase-order/:id          — detalle con items
PATCH  /purchase-order/:id          — editar (solo DRAFT)
POST   /purchase-order/:id/send     — marcar como SENT
POST   /purchase-order/:id/receive  — registrar recepción (crea lotes)
POST   /purchase-order/:id/cancel   — cancelar orden
```

### R5: Frontend — Páginas

**Lista de Órdenes** (`/dashboard/ordenes-compra`)
- Tabla paginada con columnas: #Orden, Proveedor, Estado (badge), Total, Fecha, Acciones
- Filtros: por estado, por proveedor
- Botón "Nueva Orden"

**Crear/Editar Orden** (`/dashboard/ordenes-compra/create`)
- Paso 1: Seleccionar proveedor (dropdown)
- Paso 2: Agregar productos del proveedor con cantidad y precio
- Tabla editable con totales
- Botones: Guardar borrador / Enviar

**Detalle de Orden** (Modal o página)
- Info del proveedor
- Tabla de items con: producto, pedido, recibido, precio, subtotal
- Barra de progreso de recepción
- Botón "Registrar Recepción" → formulario para ingresar cantidades recibidas

### R6: Vista de Proveedor Mejorada
- En el modal/detalle de proveedor, agregar pestaña/sección:
  - Historial de órdenes de compra
  - Productos que suministra
  - Total comprado (monto)

---

## TDD — Plan de Testing

### Backend Tests

#### Test Suite: `purchase-order.service.spec.ts`

**T1: create()**
```
RED:  should create order with DRAFT status
RED:  should auto-generate orderNumber with format OC-YYYY-NNNN
RED:  should calculate totalEstimated from items
RED:  should validate provider exists and is active
RED:  should validate all products belong to provider
RED:  should reject empty items array
```

**T2: findAll()**
```
RED:  should return paginated orders with provider name
RED:  should filter by status
RED:  should filter by provider
RED:  should order by dateCreated DESC
```

**T3: sendOrder(id)**
```
RED:  should change status from DRAFT to SENT
RED:  should set dateExpected if provided
RED:  should reject if status is not DRAFT
```

**T4: receiveOrder(id, items)**
```
RED:  should update quantityReceived for each item
RED:  should create a new Lot for each received item
RED:  should set lot.codeProduct from item.codeProduct
RED:  should set lot.priceBuy from item.priceBuy
RED:  should set lot.quantity from received quantity
RED:  should calculate lot.priceLot as quantity × priceBuy
RED:  should set status to RECEIVED when all items fully received
RED:  should set status to PARTIAL when not all items received
RED:  should set dateReceived when fully received
RED:  should reject quantities exceeding ordered amount
RED:  should allow multiple partial receptions
RED:  should reject if order status is DRAFT or CANCELLED
RED:  should use transaction for atomicity
```

**T5: cancelOrder(id)**
```
RED:  should cancel DRAFT orders
RED:  should cancel SENT orders (nothing received yet)
RED:  should reject cancellation of PARTIAL orders
RED:  should reject cancellation of already RECEIVED orders
RED:  should reject cancellation of already CANCELLED orders
```

**T6: Provider history**
```
RED:  should return purchase orders for a specific provider
RED:  should calculate total purchased amount per provider
```

**T7: Price update on receive**
```
RED:  should update Product.lastPriceBuy when receiving items
RED:  should create ProductPriceHistory record when receiving items
RED:  should generate PRICE_SUGGESTION notification when cost changes
RED:  should calculate suggestedPrice based on marginPercent
RED:  should NOT generate notification when cost is unchanged
RED:  should NOT generate notification on first receipt (no previous cost)
```

---

## Implementación por Tareas

| # | Tarea | Tipo | Archivos |
|---|-------|------|----------|
| 1 | Entidades PurchaseOrder + PurchaseOrderItem | Backend | entities/, migration |
| 2 | DTOs (create, receive) + módulo | Backend | dto/, module |
| 3 | Service: create, findAll, findOne | Backend | purchase-order.service.ts |
| 4 | Service: sendOrder | Backend | purchase-order.service.ts |
| 5 | Service: receiveOrder (con creación de lotes) | Backend | purchase-order.service.ts |
| 6 | Service: cancelOrder | Backend | purchase-order.service.ts |
| 7 | Controller + registrar en app.module | Backend | controller, app.module |
| 8 | Interfaces + API helpers frontend | Frontend | interfaces/, helpers/apis/ |
| 9 | Página lista de órdenes (tabla paginada) | Frontend | app/dashboard/ordenes-compra/ |
| 10 | Página crear orden (formulario multi-step) | Frontend | ordenes-compra/create/ |
| 11 | Modal/página detalle + recepción | Frontend | components/ordenes-compra/ |
| 12 | Vista proveedor mejorada (historial) | Frontend | components/provider/ |
| 13 | Integrar métricas de compras en dashboard | Frontend+Backend | dashboard/ |

---

## Dependencias

- **Fase 7 (Dashboard):** Los reportes pueden incluir métricas de compras una vez implementado
- **Fase 9 (Notificaciones):** Las alertas de stock bajo podrán sugerir "Crear orden de compra al proveedor X"
