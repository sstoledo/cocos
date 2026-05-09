# PRD + TDD — Fase 7: Reportes y Dashboard Avanzado

## Visión General

Expandir el dashboard existente con reportes avanzados: métricas de devoluciones, análisis de ingresos vs costos, reportes por período configurable, rankings de clientes, y gráficos interactivos. El dashboard actual tiene stats básicos, chart de ventas y top productos. Esta fase lo lleva a nivel gerencial.

---

## Estado Actual del Dashboard

### Backend — Endpoints existentes (`/dashboard/`)
- `GET /stats` → salesToday, salesWeek, salesMonth, revenueMonth, activeClients, activeVehicles, totalProducts, lowStockCount
- `GET /sales-chart?days=7` → [{date, total, count}]
- `GET /top-products?limit=5` → [{productCode, productName, totalSold}]
- `GET /low-stock?threshold=10` → [{productCode, productName, stock}]

### Frontend — Componentes existentes
- `StatsCards` — 4 cards (ventas mes, ingresos, clientes, productos)
- `SalesChart` — Área chart con Recharts (últimos 7 días)
- `TopProductsList` — Tabla top 5
- `LowStockAlert` — Alerta stock bajo

---

## Nuevos Requerimientos

### R1: Métricas de Devoluciones
**Endpoint:** `GET /dashboard/refund-stats`
**Response:**
```json
{
  "totalRefunds": 15,
  "totalRefundedAmount": 1250.50,
  "refundsByReason": [
    { "reason": "Producto defectuoso", "count": 5, "amount": 450.00 },
    { "reason": "Pedido incorrecto", "count": 3, "amount": 280.00 }
  ],
  "cancellationsCount": 4,
  "refundRate": 8.5
}
```
**Lógica:**
- `totalRefunds`: COUNT de refunds activos último mes
- `totalRefundedAmount`: SUM de totalRefunded último mes
- `refundsByReason`: GROUP BY reason con COUNT y SUM
- `cancellationsCount`: COUNT de sales con status CANCELLED último mes
- `refundRate`: (totalRefunds / totalSales) * 100

### R2: Ingresos vs Costos (Margen)
**Endpoint:** `GET /dashboard/profit-margin?days=30`
**Response:**
```json
{
  "revenue": 25000.00,
  "cost": 15000.00,
  "profit": 10000.00,
  "marginPercent": 40.0,
  "daily": [
    { "date": "2026-03-01", "revenue": 800.00, "cost": 480.00 }
  ]
}
```
**Lógica:**
- `revenue`: SUM de sale.total (COMPLETED + REFUNDED) en el período
- `cost`: SUM de (departureLot.quantity * lot.priceBuy) para las ventas del período
- `profit`: revenue - cost
- `daily`: agrupado por día para graficar

### R3: Ranking de Clientes
**Endpoint:** `GET /dashboard/top-clients?limit=10`
**Response:**
```json
[
  {
    "clientId": "uuid",
    "clientName": "Juan Pérez",
    "totalPurchases": 15,
    "totalSpent": 3500.00,
    "lastPurchase": "2026-03-28"
  }
]
```
**Lógica:** JOIN Sale + Client, GROUP BY clientId, ORDER BY totalSpent DESC

### R4: Ingresos por Servicios
**Endpoint:** `GET /dashboard/service-stats?days=30`
**Response:**
```json
{
  "totalServices": 25,
  "totalRevenue": 8500.00,
  "averageCost": 340.00,
  "topServices": [
    { "description": "Cambio de aceite", "count": 8, "revenue": 960.00 }
  ]
}
```

### R5: Filtro por Período Global
**Endpoint:** Todos los endpoints de dashboard aceptan `?from=2026-03-01&to=2026-03-31`
- Si no se envían, default = últimos 30 días
- El frontend tiene un date range picker que aplica a todas las cards y gráficos

### R6: Frontend — Nuevo Layout del Dashboard
**Estructura:**
```
┌─────────────────────────────────────────────────┐
│  Date Range Picker [Último mes ▼] [Custom]      │
├──────────┬──────────┬──────────┬────────────────┤
│ Ventas   │ Ingresos │ Margen   │ Devoluciones   │
│ 145      │ $25,000  │ 40%      │ 8.5%           │
├──────────┴──────────┴──────────┴────────────────┤
│  [Chart] Ingresos vs Costos (línea dual)        │
├─────────────────────┬───────────────────────────┤
│  Top Productos      │  Top Clientes             │
├─────────────────────┼───────────────────────────┤
│  Devoluciones       │  Servicios                │
│  por Razón (donut)  │  Ingresos (bar)           │
├─────────────────────┴───────────────────────────┤
│  Stock Bajo (alert banner)                      │
└─────────────────────────────────────────────────┘
```

---

## TDD — Plan de Testing

### Backend Tests

#### Test Suite: `dashboard.service.spec.ts` (extender existente)

**T1: getRefundStats()**
```
RED:  should return refund count, amounts, and breakdown by reason for period
RED:  should return refundRate as percentage of total sales
RED:  should return 0 values when no refunds in period
RED:  should only count active refunds
```

**T2: getProfitMargin(days)**
```
RED:  should calculate revenue from completed and refunded sales
RED:  should calculate cost from departureLot quantities × lot.priceBuy
RED:  should return daily breakdown with correct aggregation
RED:  should handle days with zero sales (fill with 0)
RED:  should accept custom date range (from/to)
```

**T3: getTopClients(limit)**
```
RED:  should return clients ordered by totalSpent DESC
RED:  should include purchase count and last purchase date
RED:  should respect limit parameter
RED:  should exclude cancelled sales from calculations
```

**T4: getServiceStats(days)**
```
RED:  should return total services count and revenue for period
RED:  should calculate average cost correctly
RED:  should group similar services by description
RED:  should return empty array when no services
```

**T5: Date range filter**
```
RED:  should filter all stats by from/to dates
RED:  should default to last 30 days when no dates provided
RED:  should validate from < to
```

### Frontend Tests (si se implementan)

**T6: Dashboard Page**
```
- should render all stat cards with correct values
- should update all components when date range changes
- should show loading state while fetching
```

**T7: Charts**
```
- should render profit margin chart with dual lines
- should render refund reasons donut chart
- should render service revenue bar chart
```

---

## Implementación por Tareas

| # | Tarea | Tipo | Archivos |
|---|-------|------|----------|
| 1 | Endpoint getRefundStats | Backend | dashboard.service.ts, dashboard.controller.ts |
| 2 | Endpoint getProfitMargin | Backend | dashboard.service.ts, dashboard.controller.ts |
| 3 | Endpoint getTopClients | Backend | dashboard.service.ts, dashboard.controller.ts |
| 4 | Endpoint getServiceStats | Backend | dashboard.service.ts, dashboard.controller.ts |
| 5 | Filtro de fecha en todos los endpoints | Backend | dashboard.service.ts, dashboard.controller.ts, DTO |
| 6 | Interfaces y API helpers | Frontend | interfaces/dashboard, helpers/apis/dashboard |
| 7 | Date Range Picker + Stats Cards mejoradas | Frontend | components/dashboard/ |
| 8 | Chart Ingresos vs Costos | Frontend | components/dashboard/ProfitChart |
| 9 | Donut Devoluciones + Bar Servicios | Frontend | components/dashboard/RefundChart, ServiceChart |
| 10 | Top Clientes tabla | Frontend | components/dashboard/TopClientsList |
| 11 | Integrar todo en dashboard/page.tsx | Frontend | app/dashboard/page.tsx |
