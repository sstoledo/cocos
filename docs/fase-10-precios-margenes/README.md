# Fase 10 — Precios y Márgenes

> **Estado**: ✅ Completada (core)
> **Refinamientos**: 🔄 Pendientes

## Descripción
Gestión de precios de compra, márgenes de ganancia y historial de precios por producto.

## Documentación
- [PRD.md](./PRD.md) — Requerimientos y funcionalidad
- [TDD.md](./TDD.md) — Diseño técnico
- [REFINAMIENTOS.md](./REFINAMIENTOS.md) — Mejoras pendientes

## Funcionalidades principales
- Campos `lastPriceBuy` y `marginPercent` en Producto
- Historial de precios (`ProductPriceHistory`)
- Validación de márgenes en checkout (alerta si < 15%)
- Dashboard de evolución de márgenes
- Notificación `PRICE_SUGGESTION` al recibir órdenes
