# Backlog de Refinamientos — Fase 10: Gestión de Precios y Márgenes

> **Estado**: Fase 10 completada — Core implementado y funcionando  
> **Creado**: 2026-04-27  
> **Última actualización**: 2026-04-27  

---

## ✅ Qué YA está implementado (Core)

### Backend
- [x] Campos `lastPriceBuy` y `marginPercent` en `Product`
- [x] Entidad `ProductPriceHistory` con tabla en DB
- [x] `PurchaseOrderService.receiveOrder()` actualiza `lastPriceBuy` y crea historial
- [x] `SaleService.checkout()` valida márgenes y devuelve `warnings`
- [x] Notificación `PRICE_SUGGESTION` generada automáticamente al cambiar costos
- [x] Endpoints `GET /dashboard/margin-evolution` y `GET /dashboard/product-margin/:code`
- [x] Enum `NotificationType` con `PRICE_SUGGESTION` y `MARGIN_ALERT`

### Frontend
- [x] Componente `MarginEvolutionChart` — gráfico de evolución de márgenes con umbral 15%
- [x] Componente `LowMarginAlert` — alerta de productos con margen < 15%
- [x] Integración en Dashboard page
- [x] Checkout con SweetAlert de confirmación cuando hay márgenes bajos
- [x] Post-recepción de orden con info para revisar notificaciones

### Infraestructura
- [x] 17 migraciones limpias ejecutadas
- [x] `synchronize: false` en `app.module.ts`
- [x] Formato estándar de migraciones `YYYYMMDDhhmmss`
- [x] Build backend y frontend sin errores

---

## 🔧 Refinamientos Pendientes (Nice-to-Have)

### R1: Generación periódica de `MARGIN_ALERT`

**Prioridad**: Media  
**Descripción**: Actualmente el tipo `MARGIN_ALERT` existe en el enum pero no se genera automáticamente. Debería:
- Ejecutarse diariamente (cron job) o al checkout
- Revisar todos los productos activos
- Si `lastPriceBuy > 0` y `margin < 15%`, generar notificación
- Evitar duplicados: no generar si ya existe una no leída para ese producto

**Archivos a tocar**:
- `src/notification/notification.service.ts` — Agregar `notifyMarginAlert()`
- `src/sale/sale.service.ts` — Llamar al checkout o crear cron

**Criterio de aceptación**:
- Al hacer checkout, si un producto tiene margen < 15%, se genera `MARGIN_ALERT`
- Si ya existe una notificación no leída del mismo tipo para el mismo producto, no se duplica

---

### R2: Modal completo de sugerencia de precio al recibir orden

**Prioridad**: Baja-Media  
**Descripción**: Actualmente al recibir una orden, se muestra un Swal simple que dice "Revisa las notificaciones". Sería mejor un modal con:
- Tabla de productos cuyo costo cambió
- Columnas: Producto, Costo Anterior, Costo Nuevo, Precio Actual, Precio Sugerido
- Botón "Aplicar precio sugerido" por producto (batch update)
- Precio sugerido calculado: `lastPriceBuy * (1 + marginPercent / 100)`

**Archivos a tocar**:
- `src/components/ordenes-compra/modal/ModalViewOrder.tsx` — Reemplazar el Swal simple por un modal completo
- `src/helpers/apis/product/product-api.ts` — Necesitar endpoint para actualizar precio

**Criterio de aceptación**:
- Al recibir orden con costos cambiados, aparece modal con tabla de productos
- Se puede aplicar precio sugerido individualmente o masivamente
- El precio sugerido redondea a 2 decimales

---

### R3: Página de detalle de margen por producto

**Prioridad**: Baja  
**Descripción**: El endpoint `GET /dashboard/product-margin/:code` ya existe y funciona. Falta la UI:
- Nueva ruta: `/dashboard/productos/margen/:code` o modal
- Gráfico de líneas del histórico de UN producto específico
- Tabla con todas las entradas del historial
- Comparativa: costo vs precio de venta a lo largo del tiempo

**Archivos a crear**:
- `src/app/dashboard/productos/margen/[code]/page.tsx` — Server Component
- `src/components/product/margin/ProductMarginDetail.tsx` — Client Component con gráfico

**Criterio de aceptación**:
- Accesible desde el dashboard o desde la lista de productos
- Muestra gráfico de evolución de costo y precio de venta
- Muestra tabla del historial completo

---

### R4: Tests unitarios

**Prioridad**: Baja  
**Descripción**: El proyecto no tiene framework de tests configurado. Sería valioso agregar:
- Tests para `PurchaseOrderService.receiveOrder()` (último precio, historial, notificaciones)
- Tests para `SaleService.checkout()` (cálculo de márgenes, warnings)
- Tests para `DashboardService.getMarginEvolution()` (agregaciones, tendencias)

**Archivos a crear**:
- Configurar Jest o Vitest
- Tests en `src/purchase-order/purchase-order.service.spec.ts`
- Tests en `src/sale/sale.service.spec.ts`
- Tests en `src/dashboard/dashboard.service.spec.ts`

---

### R5: Configuración global del umbral de margen

**Prioridad**: Baja  
**Descripción**: El umbral de 15% está hardcodeado en múltiples lugares. Sería mejor configurable:
- Tabla `app_config` o similar
- Key: `margin_alert_threshold` (default 15)
- Usado en: dashboard, checkout warnings, notificaciones

**Archivos a tocar**:
- Backend: `src/config/` o nueva tabla
- Frontend: Leer de la API al cargar la app

---

## 📝 Dependencias entre refinamientos

```
R1 (MARGIN_ALERT) ──→ No depende de nadie
R2 (Modal precios) ──→ Depende de tener endpoint para update de precio masivo
R3 (Detalle producto) ──→ No depende de nadie (endpoint ya existe)
R4 (Tests) ──→ No depende de nadie
R5 (Umbral configurable) ──→ Idealmente se hace antes que R1, R2, R3
```

## 🎯 Recomendación de orden de implementación

Si en algún momento se decide trabajar en estos refinamientos, el orden sugerido es:

1. **R5** — Umbral configurable (fundamento para los demás)
2. **R1** — MARGIN_ALERT (valor inmediato para el negocio)
3. **R2** — Modal de sugerencia (mejora UX significativa)
4. **R3** — Detalle por producto (feature nice-to-have)
5. **R4** — Tests (deuda técnica)

---

## 📊 Impacto de cada refinamiento

| Refinamiento | Esfuerzo estimado | Valor para el negocio | Cuándo hacerlo |
|--------------|-------------------|----------------------|----------------|
| R1 — MARGIN_ALERT | Medio | Alto | Próxima iteración |
| R2 — Modal precios | Medio | Medio-Alto | Cuando se trabaje en UX de compras |
| R3 — Detalle producto | Bajo | Medio | Cuando se trabaje en dashboard |
| R4 — Tests | Medio-Alto | Medio (deuda técnica) | Cuando se estabilice el feature |
| R5 — Umbral configurable | Bajo | Medio | Antes que R1, R2, R3 |

---

## 🔗 Relación con otras fases

- **Fase 9 (Notificaciones)**: R1 extiende el sistema de notificaciones
- **Fase 8 (Gestión de proveedores)**: R2 mejora la experiencia de recepción
- **Dashboard home**: R3 añade navegación desde el dashboard

---

*Documento creado al cerrar la Fase 10. Los refinamientos son optativos y pueden implementarse en futuras iteraciones según prioridad del negocio.*
