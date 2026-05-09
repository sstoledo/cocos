# Fase 6 — Devoluciones y Estados de Venta

## Contexto

Actualmente una venta solo existe como "creada" (`isActive: true`) o "eliminada" (`isActive: false`). No hay forma de:
- Anular una venta y reponer el stock
- Hacer una devolución parcial (devolver algunos items)
- Saber el estado real de una venta (completada, anulada, con devolución)

Esto es un problema real de negocio: si un cliente devuelve un producto, el stock no se repone y no queda registro de la operación.

---

## Decisiones de Diseño

### Estados de Venta
```
COMPLETED  → Venta procesada correctamente (default al hacer checkout)
CANCELLED  → Venta anulada completamente (stock se repone 100%)
REFUNDED   → Devolución parcial o total procesada
```

### Modelo de Devolución
- Se crea una nueva entidad `Refund` que referencia a la `Sale` original
- Cada `Refund` tiene `RefundDetail` con los items devueltos y cantidades
- El stock se repone a los MISMOS lotes de donde salió (usando `DepartureLot` como guía)
- Una venta puede tener múltiples devoluciones parciales

### Anulación vs Devolución
- **Anular**: cancela la venta COMPLETA, repone TODO el stock. Solo si no tiene devoluciones previas.
- **Devolver**: devuelve items específicos con cantidades específicas. Puede ser parcial.

---

## Backend

### 1. Migración: agregar `status` a Sale

```sql
ALTER TABLE sale ADD COLUMN status VARCHAR(20) DEFAULT 'COMPLETED' NOT NULL;
```

### 2. Entidad Sale — agregar campo status

**Archivo**: `src/sale/entities/sale.entity.ts`

```typescript
@Column({ default: 'COMPLETED' })
status: 'COMPLETED' | 'CANCELLED' | 'REFUNDED';
```

### 3. Nueva Entidad: Refund

**Archivo**: `src/refund/entities/refund.entity.ts`

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID PK | |
| idSale | FK → Sale | Venta original |
| reason | text | Motivo de la devolución |
| totalRefunded | decimal(10,2) | Monto total devuelto |
| date | CreateDateColumn | Fecha de la devolución |
| isActive | boolean | Soft delete |

### 4. Nueva Entidad: RefundDetail

**Archivo**: `src/refund/entities/refund-detail.entity.ts`

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID PK | |
| idRefund | FK → Refund | |
| idDetailSale | FK → DetailSale | Item original de la venta |
| quantity | int | Cantidad devuelta |
| isActive | boolean | Soft delete |

### 5. Endpoints nuevos

#### `POST /sale/:id/cancel` — Anular venta completa
- Valida que la venta exista y esté en estado `COMPLETED`
- Valida que no tenga devoluciones previas
- En transacción:
  1. Buscar todos los `DepartureLot` de la venta
  2. Reponer `lot.quantity += departureLot.quantity` para cada uno
  3. Cambiar `sale.status = 'CANCELLED'`
- Retorna la venta actualizada

#### `POST /sale/:id/refund` — Devolución parcial/total
- Body:
  ```json
  {
    "reason": "Producto defectuoso",
    "items": [
      { "detailSaleId": "uuid", "quantity": 2 }
    ]
  }
  ```
- Valida que la venta esté en estado `COMPLETED` o `REFUNDED` (permite múltiples devoluciones)
- Valida que `quantity` no exceda lo vendido menos lo ya devuelto
- En transacción:
  1. Crear `Refund` con reason y totalRefunded calculado
  2. Por cada item devuelto:
     - Crear `RefundDetail`
     - Buscar `DepartureLot` del `DetailSale` correspondiente
     - Reponer stock a los lotes originales (inverso del FIFO)
  3. Calcular si la devolución es total → `sale.status = 'REFUNDED'`
  4. Si es parcial → `sale.status = 'REFUNDED'` igual (indica que tiene al menos una devolución)
- Retorna el Refund creado con detalles

#### `GET /sale/:id/refunds` — Historial de devoluciones de una venta
- Retorna todos los `Refund` con sus `RefundDetail` para esa venta

### 6. Actualizar endpoint existente `GET /sale/:id`
- Incluir `status` en la respuesta
- Incluir resumen de devoluciones si existen (cantidad devuelta por item)

### 7. Actualizar endpoint existente `GET /sale`
- Incluir `status` en la respuesta de lista
- Agregar filtro opcional por status: `?status=COMPLETED,CANCELLED,REFUNDED`

---

## Frontend

### 1. Actualizar interfaces

**Archivo**: `src/interfaces/sale/sale-response.ts`

- Agregar `status: 'COMPLETED' | 'CANCELLED' | 'REFUNDED'` a `SaleResponse` y `SaleDetailResponse`
- Nueva interface `RefundRequest` y `RefundResponse`

### 2. Actualizar columnas de la tabla de ventas

**Archivo**: `src/components/ventas/data-table/columns.tsx`

- Agregar columna **Estado** con badge de color:
  - `COMPLETED` → verde
  - `CANCELLED` → rojo
  - `REFUNDED` → amarillo/naranja

### 3. Actualizar Modal de detalle de venta

**Archivo**: `src/components/ventas/modal/ModalViewSale.tsx`

- Mostrar el estado de la venta con badge
- Si `COMPLETED`: mostrar botones "Anular venta" y "Hacer devolución"
- Si `REFUNDED`: mostrar botón "Hacer devolución" (para devolución adicional) + historial de devoluciones
- Si `CANCELLED`: solo mostrar info, sin acciones

### 4. Nuevo componente: Modal Anular Venta

**Archivo**: `src/components/ventas/modal/ModalCancelSale.tsx`

- Confirmación con SweetAlert2: "¿Estás seguro? Esto repondrá todo el stock"
- Llama a `POST /sale/:id/cancel`
- Refresca la tabla al confirmar

### 5. Nuevo componente: Modal Devolución

**Archivo**: `src/components/ventas/modal/ModalRefundSale.tsx`

- Muestra los items de la venta con checkboxes
- Input de cantidad a devolver por item (max = vendido - ya devuelto)
- Input de motivo (textarea)
- Resumen del monto a devolver
- Llama a `POST /sale/:id/refund`

### 6. Nuevo componente: Historial de Devoluciones

**Archivo**: `src/components/ventas/RefundHistory.tsx`

- Se muestra dentro del modal de detalle cuando la venta tiene devoluciones
- Lista: fecha, motivo, items devueltos, monto

### 7. Agregar filtro de estado en la página de ventas

**Archivo**: `src/app/dashboard/ventas/page.tsx`

- Tabs o dropdown para filtrar por estado: Todas | Completadas | Anuladas | Con devolución

---

## Orden de Implementación (TDD)

```
Paso 1 — Backend: Migración + campo status en Sale entity
Paso 2 — Backend: Entidades Refund + RefundDetail
Paso 3 — Backend: POST /sale/:id/cancel (tests primero)
Paso 4 — Backend: POST /sale/:id/refund (tests primero)
Paso 5 — Backend: GET /sale/:id/refunds + actualizar GET /sale y GET /sale/:id
Paso 6 — Frontend: Interfaces + API helpers
Paso 7 — Frontend: Columna de estado + badges en tabla
Paso 8 — Frontend: Modal anular venta
Paso 9 — Frontend: Modal devolución
Paso 10 — Frontend: Historial de devoluciones + filtro por estado
```

---

## Verificación

- [ ] Crear una venta → status = COMPLETED
- [ ] Anular venta → stock se repone, status = CANCELLED
- [ ] Intentar anular venta ya anulada → error
- [ ] Devolución parcial (2 de 5 unidades) → stock se repone parcialmente, status = REFUNDED
- [ ] Segunda devolución parcial sobre la misma venta → funciona
- [ ] Intentar devolver más de lo vendido → error
- [ ] Intentar devolver de venta anulada → error
- [ ] Filtrar ventas por estado en la tabla
- [ ] Ver historial de devoluciones en el detalle
