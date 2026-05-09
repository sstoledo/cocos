# PRD — Ventas

## Visión General
Sistema de ventas con checkout transaccional, carrito de compras, historial y devoluciones.

## Funcionalidades implementadas
- **Checkout transaccional**: Creación de venta + detalles + descuento de lotes en una transacción
- **Validación de stock**: Verifica disponibilidad antes de procesar
- **Descuento FIFO**: Descuenta del lote más antiguo primero
- **Historial**: Lista de ventas con filtros por fecha, cliente, monto
- **Devoluciones**: Proceso de devolución con reposición automática de stock

## Endpoints principales
- `POST /api/sale/checkout` — Procesar venta
- `GET /api/sale` — Listar ventas
- `GET /api/sale/:id` — Detalle de venta
- `POST /api/refund` — Crear devolución

## Entidades
- `Sale` — Venta
- `DetailSale` — Línea de venta
- `DepartureLot` — Salida de stock por lote
- `Refund` / `RefundDetail` — Devoluciones
