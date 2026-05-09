# TDD — Dashboard Home

> **⚠️ Nota de actualización**: Este TDD cubre el dashboard base (implementado). La gestión de precios y márgenes se documenta en `PRD-pricing-margin.md` y `TDD-pricing-margin.md`. Los endpoints de márgenes (`/dashboard/margin-evolution`, `/dashboard/product-margin/:code`) son parte de la Fase 10.

## Referencia
- **PRD**: `docs/PRD.md` → Módulo 1: Dashboard Home
- **PRD Precios**: `docs/PRD-pricing-margin.md` → Fase 10

---

## Pieza 1: Backend — DashboardModule

### Nuevo módulo: `DashboardModule`
No tiene entidad propia. Inyecta repositorios de Sale, Product, Lot, Client, Automovil para queries de agregación.

### 1.1 `GET /api/dashboard/stats`
- **Auth**: admin only
- **Output**:
  ```typescript
  {
    salesToday: number;       // ventas del día (count)
    salesWeek: number;        // ventas de la semana (count)
    salesMonth: number;       // ventas del mes (count)
    revenueMonth: number;     // ingresos del mes (sum totals)
    activeClients: number;    // clientes activos (count)
    activeVehicles: number;   // vehículos activos (count)
    totalProducts: number;    // productos activos (count)
    lowStockCount: number;    // productos con stock < 10 (count)
  }
  ```
- **Queries**: COUNT/SUM con WHERE en fechas y isActive

### 1.2 `GET /api/dashboard/sales-chart`
- **Auth**: admin only
- **Query param**: `?days=7` (default 7, max 30)
- **Output**: array de `{ date: string, total: number, count: number }` por día
- **Query**: GROUP BY date, SUM(total), COUNT(*) de los últimos N días

### 1.3 `GET /api/dashboard/top-products`
- **Auth**: admin only
- **Query param**: `?limit=5` (default 5)
- **Output**: array de `{ productCode: string, productName: string, totalSold: number }`
- **Query**: JOIN DetailSale → Product, SUM(quantity), GROUP BY product, ORDER BY totalSold DESC

### 1.4 `GET /api/dashboard/low-stock`
- **Auth**: admin only
- **Query param**: `?threshold=10` (default 10)
- **Output**: array de `{ productCode: string, productName: string, stock: number }`
- **Query**: SUM(lot.quantity) por producto, HAVING < threshold

### Casos de test — DashboardService

| # | Método | Caso | Esperado |
|---|--------|------|----------|
| 1 | getStats | datos existen | objeto con todos los conteos |
| 2 | getStats | sin ventas | salesToday/week/month = 0 |
| 3 | getSalesChart | últimos 7 días | array de 7 entries con date/total/count |
| 4 | getSalesChart | sin ventas | array de entries con total = 0 |
| 5 | getTopProducts | productos vendidos | top 5 ordenados por totalSold DESC |
| 6 | getTopProducts | sin ventas | array vacío |
| 7 | getLowStock | productos bajo umbral | array con stock < threshold |
| 8 | getLowStock | todo con stock | array vacío |

---

## Pieza 2: Frontend — Página Dashboard

### Librería de gráficos
**Recharts** — la más usada en React, ligera, declarativa, soporta responsive.

### 2.1 API helpers (`helpers/apis/dashboard/dashboard-api.ts`)
- `getDashboardStats(token)` → `GET /api/dashboard/stats`
- `getSalesChart(token, days?)` → `GET /api/dashboard/sales-chart?days=N`
- `getTopProducts(token, limit?)` → `GET /api/dashboard/top-products?limit=N`
- `getLowStock(token, threshold?)` → `GET /api/dashboard/low-stock?threshold=N`

### 2.2 Interfaces
```typescript
interface DashboardStats {
  salesToday: number;
  salesWeek: number;
  salesMonth: number;
  revenueMonth: number;
  activeClients: number;
  activeVehicles: number;
  totalProducts: number;
  lowStockCount: number;
}

interface SalesChartEntry {
  date: string;
  total: number;
  count: number;
}

interface TopProduct {
  productCode: string;
  productName: string;
  totalSold: number;
}

interface LowStockProduct {
  productCode: string;
  productName: string;
  stock: number;
}
```

### 2.3 Página `/dashboard` (reemplaza placeholder actual)
Server component que fetch stats, luego renderiza componentes client.

**Layout** (grid responsive):
```
[Stats Cards — 4 columnas en desktop, 2 en tablet, 1 en mobile]
[Sales Chart — 2/3 ancho] [Top Products — 1/3 ancho]
[Low Stock Alert — full width, solo si hay productos]
```

### 2.4 Componentes

**StatsCards** (client component):
- 4 cards en grid: Ventas del mes, Ingresos, Clientes activos, Productos
- Cada card: icono (lucide), número grande, label, color de acento
- Sugeridos: DollarSign, ShoppingCart, Users, Package

**SalesChart** (client component):
- Recharts BarChart o AreaChart
- Eje X: fechas, Eje Y: total de ventas
- Tooltip con detalle
- Dark/light mode compatible

**TopProductsList** (client component):
- Lista rankeada (1-5)
- Nombre del producto + cantidad vendida
- Barra de progreso visual relativa al #1

**LowStockAlert** (client component):
- Tabla simple: producto, stock actual
- Badge rojo para los que tienen stock = 0
- Badge amarillo para stock > 0 pero < threshold
- Solo se muestra si hay productos con stock bajo

### Casos de test (funcionales)

| # | Caso | Esperado |
|---|------|----------|
| 1 | Dashboard con datos | Cards con números, gráfico con barras, top 5 lista |
| 2 | Sin ventas | Cards en 0, gráfico vacío, lista vacía |
| 3 | Productos sin stock | LowStockAlert visible con badge rojo |
| 4 | Todo con stock ok | LowStockAlert oculto |

---

## Orden de implementación

```
1. Backend: DashboardModule + DashboardService + tests
2. Backend: DashboardController con 4 endpoints
3. npm install recharts en frontend
4. Frontend: interfaces + API helpers
5. Frontend: StatsCards component
6. Frontend: SalesChart component (Recharts)
7. Frontend: TopProductsList component
8. Frontend: LowStockAlert component
9. Frontend: página /dashboard integrando todo
10. Commits atómicos
```
