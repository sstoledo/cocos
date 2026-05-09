# PRD — Dashboard Home

## Visión General
Dashboard principal con métricas operativas y gráficos de rendimiento.

## Funcionalidades implementadas
- **Métricas generales**: Ventas del día, semana, mes
- **Stock bajo**: Alerta de productos con stock crítico
- **Gráficos**: Ventas por período, distribución por categoría
- **Top productos**: Los 5 más vendidos

## Endpoints principales
- `GET /api/dashboard/stats` — Métricas generales
- `GET /api/dashboard/sales-chart` — Datos para gráficos
- `GET /api/dashboard/top-products` — Productos más vendidos
- `GET /api/dashboard/low-stock` — Stock bajo
