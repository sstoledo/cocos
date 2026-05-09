# PRD + TDD — Fase 9: Sistema de Notificaciones

## Visión General

Sistema de notificaciones internas que alerta a los usuarios sobre eventos importantes del negocio: stock bajo, órdenes de compra pendientes, devoluciones recientes, y más. Las notificaciones se muestran en el navbar con una campanita y badge de conteo, con un panel desplegable para ver el detalle.

---

## Estado Actual

- **No existe** ningún sistema de notificaciones
- Las alertas actuales son solo SweetAlert2 (efímeras, por acción del usuario)
- El dashboard tiene `LowStockAlert` pero es un componente visual estático, no genera notificaciones persistentes
- El endpoint `GET /dashboard/low-stock` ya devuelve productos con stock bajo

---

## Nuevos Requerimientos

### R1: Entidad Notification
```typescript
export enum NotificationType {
  LOW_STOCK = 'LOW_STOCK',
  ORDER_RECEIVED = 'ORDER_RECEIVED',
  ORDER_PARTIAL = 'ORDER_PARTIAL',
  REFUND_CREATED = 'REFUND_CREATED',
  SALE_CANCELLED = 'SALE_CANCELLED',
  PRICE_SUGGESTION = 'PRICE_SUGGESTION',
  MARGIN_ALERT = 'MARGIN_ALERT',
}

export enum NotificationPriority {
  LOW = 'LOW',
  MEDIUM = 'MEDIUM',
  HIGH = 'HIGH',
}

@Entity()
export class Notification {
  id: string;                          // UUID
  type: NotificationType;              // tipo de notificación
  title: string;                       // "Stock bajo: Filtro de Aceite"
  message: string;                     // "Quedan 3 unidades. Proveedor: AutoParts SA"
  priority: NotificationPriority;      // prioridad visual
  isRead: boolean;                     // default false
  metadata: Record<string, any>;       // JSON — datos extra (productId, orderId, etc.)
  createdAt: Date;
  isActive: boolean;
}
```

### R2: Generación Automática de Notificaciones

**LOW_STOCK** — Se genera cuando:
- Después de un checkout (sale.service.ts), verificar si algún producto vendido quedó con stock < umbral
- Umbral default: 10 unidades (configurable por producto en el futuro)
- NO duplicar: si ya existe una notificación LOW_STOCK no leída para ese producto, no crear otra
- Priority: HIGH si stock <= 3, MEDIUM si stock <= 10
- Metadata: `{ productCode, productName, currentStock, threshold, providerId, providerName }`

**REFUND_CREATED** — Se genera cuando:
- Se procesa una devolución (refund.service.ts → refundSale)
- Priority: MEDIUM
- Metadata: `{ saleId, refundId, totalRefunded, reason }`

**SALE_CANCELLED** — Se genera cuando:
- Se anula una venta (refund.service.ts → cancelSale)
- Priority: MEDIUM
- Metadata: `{ saleId, totalRestored }`

**ORDER_RECEIVED / ORDER_PARTIAL** — Se genera cuando (Fase 8):
- Se registra recepción de orden de compra
- Priority: LOW
- Metadata: `{ orderId, orderNumber, providerName, itemsReceived }`

**PRICE_SUGGESTION** — Se genera cuando:
- Se recibe una orden de compra con un costo (`priceBuy`) diferente al anterior (`Product.lastPriceBuy`)
- Calcula precio sugerido: `suggestedPrice = newPriceBuy × (1 + marginPercent/100)`
- NO duplicar: si ya existe una notificación PRICE_SUGGESTION no leída para ese producto, actualizarla en vez de crear nueva
- Priority: MEDIUM
- Metadata: `{ productCode, productName, oldPriceBuy, newPriceBuy, currentPriceSell, suggestedPrice, marginPercent }`

**MARGIN_ALERT** — Se genera cuando:
- Un producto tiene `lastPriceBuy > 0` y su margen actual (`((price - lastPriceBuy) / price) × 100`) cae bajo del umbral configurable (default 15%)
- Se verifica periódicamente o al checkout
- Priority: HIGH si margen < 5%, MEDIUM si margen < 15%
- Metadata: `{ productCode, productName, lastPriceBuy, currentPriceSell, currentMargin, threshold, suggestedPrice }`

### R3: API Endpoints

```
GET    /notifications              — listar notificaciones (paginado)
GET    /notifications/unread-count — conteo de no leídas
PATCH  /notifications/:id/read    — marcar como leída
POST   /notifications/read-all    — marcar todas como leídas
DELETE /notifications/:id          — eliminar (soft delete)
```

**GET /notifications** query params:
- `page`, `limit` (paginación)
- `type` (filtrar por tipo)
- `isRead` (filtrar por leídas/no leídas)

**GET /notifications/unread-count** response:
```json
{
  "total": 5,
  "byType": {
    "LOW_STOCK": 3,
    "REFUND_CREATED": 1,
    "SALE_CANCELLED": 1
  }
}
```

### R4: NotificationService — Servicio Central

```typescript
@Injectable()
export class NotificationService {
  // CRUD
  findAll(filters): Promise<PaginatedResponse<Notification>>
  getUnreadCount(): Promise<UnreadCount>
  markAsRead(id): Promise<void>
  markAllAsRead(): Promise<void>
  remove(id): Promise<void>

  // Generación (llamado desde otros servicios)
  createNotification(data: CreateNotificationDto): Promise<Notification>
  checkLowStock(productCode: string): Promise<void>
  notifyRefund(saleId, refundId, totalRefunded, reason): Promise<void>
  notifyCancellation(saleId, totalRestored): Promise<void>
  notifyOrderReceived(orderId, orderNumber, providerName): Promise<void>
  notifyPriceSuggestion(productCode, oldPriceBuy, newPriceBuy, currentPriceSell, marginPercent): Promise<void>
  checkMarginAlert(productCode: string): Promise<void>
}
```

### R5: Integración con Servicios Existentes

**sale.service.ts → checkout():**
```typescript
// Después de commitTransaction:
for (const { item } of validatedItems) {
  await this.notificationService.checkLowStock(item.productCode);
}
```

**refund.service.ts → refundSale():**
```typescript
// Después de commitTransaction:
await this.notificationService.notifyRefund(saleId, savedRefund.id, totalRefunded, reason);
// También verificar stock de productos devueltos (podrían ya no estar bajos)
```

**refund.service.ts → cancelSale():**
```typescript
// Después de commitTransaction:
await this.notificationService.notifyCancellation(saleId, sale.total);
```

### R6: Frontend — Componente de Notificaciones

**Navbar — Campanita:**
```
┌─────────────────────────────────────────┐
│  Logo   [Navegación]    🔔(5)  [User]  │
└─────────────────────────────────────────┘
```
- Ícono Bell de Lucide
- Badge rojo con conteo de no leídas
- Polling cada 30 segundos para actualizar conteo (o al navegar entre páginas)

**Panel desplegable (al click en campanita):**
```
┌──────────────────────────────┐
│  Notificaciones    [✓ Todas] │
├──────────────────────────────┤
│ 🔴 Stock bajo: Filtro Aceite│
│    Quedan 3 unidades         │
│    Hace 5 minutos            │
├──────────────────────────────┤
│ 🟡 Devolución procesada     │
│    $150.00 — Producto defect.│
│    Hace 1 hora               │
├──────────────────────────────┤
│ 🟡 Venta anulada            │
│    $500.00 reintegrados      │
│    Hace 2 horas              │
├──────────────────────────────┤
│       Ver todas →            │
└──────────────────────────────┘
```

**Comportamiento:**
- Click en notificación → marcar como leída + navegar al recurso (ej: click en LOW_STOCK → ir a productos)
- Botón "✓ Todas" → marcar todas como leídas
- "Ver todas" → navegar a `/dashboard/notificaciones` (página completa con filtros)

**Página completa** (`/dashboard/notificaciones`):
- Tabla/lista con todas las notificaciones
- Filtros: por tipo, por leída/no leída
- Paginación
- Acciones: marcar leída, eliminar

### R7: Colores por Prioridad y Tipo
```
HIGH   → Rojo (border-red-500, bg-red-50)
MEDIUM → Amarillo (border-yellow-500, bg-yellow-50)
LOW    → Azul (border-blue-500, bg-blue-50)
```

Íconos por tipo:
```
LOW_STOCK         → PackageX (lucide)
REFUND_CREATED    → Undo2 (lucide)
SALE_CANCELLED    → Ban (lucide)
ORDER_RECEIVED    → PackageCheck (lucide)
ORDER_PARTIAL     → PackageOpen (lucide)
PRICE_SUGGESTION  → TrendingUp (lucide)
MARGIN_ALERT      → AlertTriangle (lucide)
```

---

## TDD — Plan de Testing

### Backend Tests

#### Test Suite: `notification.service.spec.ts`

**T1: createNotification()**
```
RED:  should create notification with correct type, title, message
RED:  should set isRead to false by default
RED:  should set priority correctly
RED:  should store metadata as JSON
```

**T2: checkLowStock(productCode)**
```
RED:  should create HIGH priority notification when stock <= 3
RED:  should create MEDIUM priority notification when stock <= 10
RED:  should NOT create notification when stock > threshold
RED:  should NOT duplicate if unread LOW_STOCK notification exists for same product
RED:  should include provider info in metadata
RED:  should create new notification if previous one was read
```

**T3: notifyRefund()**
```
RED:  should create REFUND_CREATED notification with correct metadata
RED:  should include reason and totalRefunded in message
```

**T4: notifyCancellation()**
```
RED:  should create SALE_CANCELLED notification
RED:  should include total restored in message
```

**T5: findAll(filters)**
```
RED:  should return paginated notifications ordered by createdAt DESC
RED:  should filter by type
RED:  should filter by isRead
RED:  should return total count for pagination
```

**T6: getUnreadCount()**
```
RED:  should return total unread count
RED:  should return breakdown by type
RED:  should only count active notifications
```

**T7: markAsRead(id)**
```
RED:  should set isRead to true
RED:  should throw NotFoundException for invalid id
```

**T8: markAllAsRead()**
```
RED:  should mark all unread notifications as read
RED:  should not affect already read notifications
```

**T9: notifyPriceSuggestion()**
```
RED:  should create PRICE_SUGGESTION when cost changes
RED:  should update existing notification instead of duplicating
RED:  should include suggestedPrice in metadata
RED:  should calculate suggestedPrice correctly (priceBuy * (1 + margin/100))
```

**T10: checkMarginAlert()**
```
RED:  should create HIGH priority alert when margin < 5%
RED:  should create MEDIUM priority alert when margin < 15%
RED:  should NOT create alert when margin >= 15%
RED:  should NOT duplicate if unread MARGIN_ALERT exists
RED:  should create new alert if previous was read
```

**T11: Integration with existing services**
```
RED:  should call checkLowStock after checkout completes
RED:  should call notifyRefund after refund completes
RED:  should call notifyCancellation after cancel completes
RED:  should call notifyPriceSuggestion after receiveOrder with changed cost
RED:  should call checkMarginAlert after checkout with low margin
RED:  should NOT create notifications if transaction rolls back
```

---

## Implementación por Tareas

| # | Tarea | Tipo | Archivos |
|---|-------|------|----------|
| 1 | Entidad Notification + migración | Backend | entities/, migration |
| 2 | DTOs + módulo | Backend | dto/, notification.module.ts |
| 3 | Service: CRUD (findAll, getUnreadCount, markAsRead, markAllAsRead, remove) | Backend | notification.service.ts |
| 4 | Service: createNotification + checkLowStock | Backend | notification.service.ts |
| 5 | Service: notifyRefund + notifyCancellation | Backend | notification.service.ts |
| 6 | Service: notifyPriceSuggestion + checkMarginAlert | Backend | notification.service.ts |
| 7 | Controller + endpoints | Backend | notification.controller.ts |
| 8 | Integrar en sale.service (checkout) | Backend | sale.service.ts, sale.module.ts |
| 9 | Integrar en refund.service (refund + cancel) | Backend | refund.service.ts, refund.module.ts |
| 10 | Integrar en purchase-order.service (receiveOrder) | Backend | purchase-order.service.ts |
| 11 | Interfaces + API helpers frontend | Frontend | interfaces/, helpers/apis/ |
| 12 | Componente NotificationBell en Navbar | Frontend | components/ui/Navbar.tsx, NotificationBell |
| 13 | Panel desplegable de notificaciones | Frontend | components/notifications/NotificationPanel |
| 14 | Página completa /dashboard/notificaciones | Frontend | app/dashboard/notificaciones/ |
| 15 | Polling o refresh de conteo | Frontend | hooks/ o en layout |

---

## Dependencias

- **Fase 7 (Dashboard):** Las notificaciones se muestran en el navbar que ya existe en el dashboard
- **Fase 8 (Proveedores):** ORDER_RECEIVED, ORDER_PARTIAL y PRICE_SUGGESTION se activan cuando se implemente receiveOrder
- **Fase 10 (Precios y Márgenes):** PRICE_SUGGESTION y MARGIN_ALERT dependen de la implementación de `lastPriceBuy` y `marginPercent`
- **Nota:** Las notificaciones de LOW_STOCK, REFUND_CREATED, y SALE_CANCELLED funcionan independientemente de las Fases 8 y 10.

---

## Consideraciones Futuras (NO en esta fase)

- **WebSockets:** Notificaciones en tiempo real sin polling (requiere gateway NestJS)
- **Email:** Enviar email al admin cuando hay stock crítico
- **Configuración por usuario:** Cada usuario elige qué notificaciones recibir
- **Umbral configurable por producto:** Hoy es global (10), futuro por producto
