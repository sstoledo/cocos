# Cocos — Índice Maestro de Fases

> **Última actualización**: 2026-04-27  
> **Fase actual**: 14 (completada)  
> **Próxima fase**: 15 — WhatsApp Chatbot

---

## 📋 Fases Completadas

### Fase 1 — Ventas (Core del Negocio)
- **Estado**: ✅ Completada
- **Documento**: `fase-01-ventas/PRD.md`
- **Qué incluye**:
  - Checkout transaccional (`POST /api/sale/checkout`)
  - Validación de stock antes de vender
  - Descuento FIFO de lotes (`DepartureLot`)
  - Cálculo automático de totales
  - Historial de ventas con filtros
  - Devoluciones con reposición de stock
- **Archivos clave**:
  - `src/sale/sale.service.ts` — Lógica de checkout
  - `src/sale/entities/sale.entity.ts`
  - `src/sale/entities/detail-sale.entity.ts`
  - `src/sale/entities/departure-lot.entity.ts`

---

### Fase 2 — Usuarios + Roles (Administración)
- **Estado**: ✅ Completada
- **Documentos**: `docs/usuarios.tdd.md`, `docs/roles-frontend.tdd.md`
- **Qué incluye**:
  - ABM de usuarios con roles
  - CRUD de roles y permisos
  - Gestión visual de permisos por feature toggle
  - Registro público de usuarios
- **Archivos clave**:
  - `src/auth/` — Módulo de autenticación
  - `src/roles/` — CRUD de roles
  - `src/permissions/` — CRUD de permisos
  - `src/features/` — CRUD de features
  - `src/app/dashboard/usuarios/` — Frontend ABM usuarios
  - `src/app/dashboard/roles/` — Frontend ABM roles

---

### Fase 3 — Dashboard Home (Visibilidad)
- **Estado**: ✅ Completada
- **Documento**: `fase-03-dashboard/PRD.md`
- **Qué incluye**:
  - Cards de métricas (ventas del día/semana/mes, stock bajo, clientes, vehículos)
  - Gráficos: ventas por período, top 5 productos, distribución por categoría
  - Stats generales del negocio
- **Archivos clave**:
  - `src/dashboard/dashboard.service.ts` — Agregaciones y métricas
  - `src/app/dashboard/page.tsx` — Página principal

---

### Fase 4 — Registro + Servicios
- **Estado**: ✅ Completada
- **Documento**: `fase-04-registro-servicios/PRD.md`
- **Qué incluye**:
  - CRUD de servicios mecánicos
  - Vinculación servicio ↔ vehículo
  - Registro público de usuarios
  - Formulario con validación Zod
- **Archivos clave**:
  - `src/services/` — Módulo de servicios
  - `src/app/dashboard/servicios/` — Frontend servicios

---

### Fase 5 — Mejoras Transversales (Paginación + Filtrado)
- **Estado**: ✅ Completada
- **Documento**: `fase-05-paginacion-filtrado/PRD.md`
- **Qué incluye**:
  - Paginación server-side en todos los listados
  - Filtros server-side (búsqueda por texto, por categoría, por fecha)
  - Parámetros: `page`, `limit`, `search`, `sort`
  - Metadata de paginación en respuestas
- **Módulos afectados**: Productos, Clientes, Ventas, Lotes, Servicios, Órdenes de Compra

---

### Fase 6 — Devoluciones y Estados de Venta
- **Estado**: ✅ Completada
- **Documento**: `fase-06-devoluciones/PRD.md`
- **Qué incluye**:
  - Estados de venta: `COMPLETED`, `CANCELLED`, `REFUNDED`
  - Flujo de devolución con reposición automática de stock
  - Entidad `Refund` y `RefundDetail`
  - Validación de que no se devuelva más de lo vendido
- **Archivos clave**:
  - `src/refund/` — Módulo de devoluciones
  - `src/sale/sale.service.ts` — Estados y validaciones

---

### Fase 7 — Reportes y Dashboard Avanzado
- **Estado**: ✅ Completada
- **Documento**: `fase-07-reportes/PRD.md`
- **Qué incluye**:
  - Reportes de ventas por período
  - Top productos vendidos
  - Evolución de ventas (gráficos)
  - Dashboard con métricas operativas
- **Archivos clave**:
  - `src/dashboard/` — Servicio de métricas
  - Componentes de gráficos en frontend

---

### Fase 8 — Gestión de Proveedores y Órdenes de Compra
- **Estado**: ✅ Completada
- **Documento**: `fase-08-proveedores/PRD.md`
- **Qué incluye**:
  - CRUD de proveedores
  - Órdenes de compra con estados: `DRAFT` → `SENT` → `PARTIAL` → `RECEIVED`
  - Recepción de órdenes con creación automática de lotes
  - Historial de órdenes por proveedor
- **Archivos clave**:
  - `src/provider/` — CRUD proveedores
  - `src/purchase-order/` — Órdenes de compra
  - `src/purchase-order-item/` — Items de orden

---

### Fase 9 — Sistema de Notificaciones
- **Estado**: ✅ Completada (core)
- **Documento**: `fase-09-notificaciones/PRD.md`
- **Qué incluye**:
  - Entidad `Notification` con tipos y prioridades
  - CRUD completo (listar, marcar leída, marcar todas, eliminar)
  - Campanita en navbar con badge de conteo
  - Panel desplegable con lista
  - Página completa `/dashboard/notificaciones`
  - Generación automática: `LOW_STOCK`, `REFUND_CREATED`, `SALE_CANCELLED`, `ORDER_RECEIVED`, `ORDER_PARTIAL`
- **Refinamientos pendientes**: Ver `BACKLOG.md` (R9.1-R9.4)
- **Archivos clave**:
  - `src/notification/` — Módulo completo

---

### Fase 10 — Gestión de Precios y Márgenes
- **Estado**: ✅ Completada (core)
- **Documentos**: `fase-10-precios-margenes/PRD.md`, `fase-10-precios-margenes/TDD.md`, `fase-10-precios-margenes/REFINAMIENTOS.md`
- **Qué incluye**:
  - Campos `lastPriceBuy` y `marginPercent` en `Product`
  - Entidad `ProductPriceHistory` con tabla
  - Actualización automática al recibir órdenes
  - Validación de márgenes en checkout (alerta si < 15%)
  - Dashboard de evolución de márgenes
  - Notificación `PRICE_SUGGESTION`
  - Endpoints `GET /dashboard/margin-evolution` y `GET /dashboard/product-margin/:code`
- **Refinamientos pendientes**: Ver `fase-10-precios-margenes/REFINAMIENTOS.md` (R10.1-R10.5)
- **Archivos clave**:
  - `src/product/entities/product.entity.ts` — Campos nuevos
  - `src/product/entities/product-price-history.entity.ts`
  - `src/dashboard/dashboard.service.ts` — Métricas de márgenes

---

### Fase 11 — OCR para Inventario + Fundamentos de Búsqueda Semántica
- **Estado**: ✅ Completada
- **Documentos**: `fase-11-ocr-busqueda-semantica/PRD-ocr.md`, `fase-11-ocr-busqueda-semantica/TDD-ocr.md`, `fase-11-ocr-busqueda-semantica/PRD-semantic-search.md`, `fase-11-ocr-busqueda-semantica/TDD-semantic-search.md`
- **Qué incluye**:
  - **OCR**: Upload de imágenes → Cloudinary → Mistral Pixtral → extracción de datos
  - **OCR**: Tabla editable de revisión (4 pasos: proveedor → imágenes → revisión → confirmación)
  - **OCR**: Creación automática de productos + lotes, o solo lotes para productos existentes
  - **OCR**: Tracking completo en `OcrInventoryLog`
  - **Búsqueda Semántica**: Embeddings Mistral (1024 dims) almacenados en pgvector
  - **Búsqueda Semántica**: Índice HNSW para búsqueda por similitud coseno
  - **Búsqueda Semántica**: Endpoint `GET /product/search/semantic?q=...`
  - **Búsqueda Semántica**: Componente `SmartSearchInput` con toggle exacta/semántica
  - **Feature Flags RBAC**: Tabla `features` + `@FeatureFlag()` + `@Auth()`
  - **Feature Flags RBAC**: Frontend con `useAuth()` (hasFeature, hasRole)
- **Archivos clave**:
  - `src/ocr-inventory/` — Módulo OCR completo
  - `src/embeddings/` — Mistral + Semantic Search
  - `src/product/entities/product-embedding.entity.ts` — Entidad pgvector
  - `src/auth/guards/feature-flag/` — Guard + decorador
  - `src/migrations/20260427020101-CreateProductEmbeddingsTable.ts`
  - `src/migrations/20260427020404-AddOcrAndSemanticSearchFeatures.ts`
  - `src/components/ocr-inventory/ModalOcrInventory.tsx`
  - `src/components/ui/SmartSearchInput.tsx`
  - `src/hooks/useAuth.ts`
- **Tests**: 28 nuevos (FeatureFlagGuard 6, MistralEmbeddingsService 11, SemanticSearchService 11)

---

## 🚀 Fases Pendientes (PRDs/TDDs existentes)

### Fase 12 — Carga Masiva de Imágenes
- **Estado**: ✅ Completada
- **PRD**: `fase-12-carga-imagenes/PRD.md`
- **TDD**: `fase-12-carga-imagenes/TDD.md`
- **Descripción**: Drag & drop de múltiples imágenes de productos. Nombre de archivo = código de producto. Upload concurrente a Cloudinary.
- **Dependencias**: Ninguna (Cloudinary ya existe)
- **Complejidad**: Media
- **Tiempo estimado**: 1-2 semanas

---

### Fase 13 — Carga Masiva de Productos (CSV)
- **Estado**: ✅ Completada
- **PRD**: `fase-13-carga-productos/PRD.md`
- **TDD**: `fase-13-carga-productos/TDD.md`
- **Descripción**: Importar múltiples productos desde CSV. Validación por fila, previsualización, insertar solo válidos.
- **Dependencias**: Ninguna
- **Complejidad**: Media
- **Tiempo estimado**: 2 semanas

---

### Fase 14 — Chatbot Interno
- **Estado**: ✅ Completada
- **PRD**: `fase-14-chatbot-interno/PRD.md`
- **TDD**: `fase-14-chatbot-interno/TDD.md`
- **Descripción**: Botón flotante en dashboard. El dueño/empleado pregunta en lenguaje natural ("¿cuánto stock tengo de aceite Mobil?") y el bot consulta la BD vía function calling.
- **Dependencias**: Fase 11 (búsqueda semántica — ✅ lista)
- **Valor tesis**: ⭐⭐⭐⭐⭐ (function calling, LLM, embeddings)
- **Tiempo estimado**: 3-4 semanas

---

### Fase 15 — WhatsApp Chatbot para Clientes
- **Estado**: ❌ No implementado
- **PRD**: `fase-15-whatsapp-chatbot/PRD.md`
- **TDD**: `fase-15-whatsapp-chatbot/TDD.md`
- **Descripción**: Integración con WhatsApp Business Cloud API. Clientes escriben al negocio y un bot IA responde: stock, precios, horarios. Escalación a humano.
- **Dependencias**: Fase 14 (chatbot interno + tools)
- **Riesgo**: Verificación de negocio en Meta (puede rechazarse)
- **Valor tesis**: ⭐⭐⭐⭐⭐ (canal 24/7, atención automatizada)
- **Tiempo estimado**: 4-6 semanas

---

## 🔧 Refinamientos Pendientes (Paralelos)

### Refinamientos Fase 9 — Notificaciones
Ver `BACKLOG.md`:
- **R9.1**: WebSockets — Notificaciones en tiempo real
- **R9.2**: Email de alertas críticas
- **R9.3**: Configuración por usuario
- **R9.4**: Umbral configurable por producto

### Refinamientos Fase 10 — Precios y Márgenes
Ver `fase-10-precios-margenes/REFINAMIENTOS.md`:
- **R10.1**: Generación periódica de `MARGIN_ALERT`
- **R10.2**: Modal completo de sugerencia de precio al recibir orden
- **R10.3**: Página de detalle de margen por producto
- **R10.4**: Tests unitarios (parcialmente resuelto en Fase 11)
- **R10.5**: Umbral de margen configurable global

---

## 📊 Comparativa de Features Pendientes

| Fase | Feature | Complejidad | Costo mensual | Tiempo estimado | Riesgo | Valor tesis | Valor negocio |
|------|---------|------------|---------------|-----------------|--------|-------------|---------------|
| **12** | Carga Masiva Imágenes | Media | Solo Cloudinary | 1-2 semanas | Bajo | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **13** | Carga Masiva Productos | Media | Gratis | 2 semanas | Bajo | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **14** | Chatbot Interno | Alta | ~$10-15 | 3-4 semanas | Medio | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **15** | WhatsApp Chatbot | Muy Alta | ~$0-5* | 4-6 semanas | Alto | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

*WhatsApp: primeras 1000 conversaciones gratis/mes

---

## 🎯 Recomendación de Orden

```
Fase 12 — Carga Masiva Imágenes
  ├─ Standalone, no depende de nadie
  ├─ Baja complejidad (1-2 semanas)
  ├─ Valor inmediato: subir catálogo de fotos rápido
  └─ Cloudinary ya existe

Fase 13 — Carga Masiva Productos (CSV)
  ├─ Standalone, no depende de nadie
  ├─ Baja complejidad (2 semanas)
  ├─ Útil para onboarding inicial
  └─ Buen feature para entre fases complejas

Fase 14 — Chatbot Interno
  ├─ Menor riesgo que WhatsApp
  ├─ Habilita Fase 15
  ├─ Tecnología thesis-worthy (function calling)
  ├─ Valor inmediato para el negocio
  └─ Depende de Fase 11 (✅ lista)

Fase 15 — WhatsApp Chatbot
  ├─ Mayor valor de negocio (canal 24/7)
  ├─ Depende de Fase 14 (obligatorio)
  ├─ Riesgo: verificación Meta
  └─ Iniciar trámite de verificación EN PARALELO
```

---

## 📝 Documentación de Fases

### Estructura estándar por fase

Todas las fases siguen el mismo formato:
```
fase-XX-nombre/
├── README.md          ← Resumen ejecutivo
├── PRD.md             ← Requerimientos y funcionalidad
├── TDD.md             ← Diseño técnico (opcional)
└── REFINAMIENTOS.md   ← Pendientes (opcional)
```

### Índice

| Fase | Nombre | Documentos | Estado |
|------|--------|-----------|--------|
| 1 | Ventas | [README](./fase-01-ventas/README.md) · [PRD](./fase-01-ventas/PRD.md) · [TDD](./fase-01-ventas/TDD.md) | ✅ |
| 2 | Usuarios + Roles | [README](./fase-02-usuarios-roles/README.md) · [PRD](./fase-02-usuarios-roles/PRD.md) · [TDD-Users](./fase-02-usuarios-roles/TDD-usuarios.md) · [TDD-Roles](./fase-02-usuarios-roles/TDD-roles.md) | ✅ |
| 3 | Dashboard Home | [README](./fase-03-dashboard/README.md) · [PRD](./fase-03-dashboard/PRD.md) · [TDD](./fase-03-dashboard/TDD.md) | ✅ |
| 4 | Registro + Servicios | [README](./fase-04-registro-servicios/README.md) · [PRD](./fase-04-registro-servicios/PRD.md) | ✅ |
| 5 | Paginación + Filtrado | [README](./fase-05-paginacion-filtrado/README.md) · [PRD](./fase-05-paginacion-filtrado/PRD.md) | ✅ |
| 6 | Devoluciones y Estados | [README](./fase-06-devoluciones/README.md) · [PRD](./fase-06-devoluciones/PRD.md) | ✅ |
| 7 | Reportes y Dashboard | [README](./fase-07-reportes/README.md) · [PRD](./fase-07-reportes/PRD.md) | ✅ |
| 8 | Gestión de Proveedores | [README](./fase-08-proveedores/README.md) · [PRD](./fase-08-proveedores/PRD.md) | ✅ |
| 9 | Notificaciones | [README](./fase-09-notificaciones/README.md) · [PRD](./fase-09-notificaciones/PRD.md) | ✅ |
| 10 | Precios y Márgenes | [README](./fase-10-precios-margenes/README.md) · [PRD](./fase-10-precios-margenes/PRD.md) · [TDD](./fase-10-precios-margenes/TDD.md) · [REFINAMIENTOS](./fase-10-precios-margenes/REFINAMIENTOS.md) | ✅ |
| 11 | OCR + Búsqueda Semántica | [README](./fase-11-ocr-busqueda-semantica/README.md) · [PRD-OCR](./fase-11-ocr-busqueda-semantica/PRD-ocr.md) · [TDD-OCR](./fase-11-ocr-busqueda-semantica/TDD-ocr.md) · [PRD-Search](./fase-11-ocr-busqueda-semantica/PRD-semantic-search.md) · [TDD-Search](./fase-11-ocr-busqueda-semantica/TDD-semantic-search.md) | ✅ |
| 12 | Carga Masiva de Imágenes | [README](./fase-12-carga-imagenes/README.md) · [PRD](./fase-12-carga-imagenes/PRD.md) · [TDD](./fase-12-carga-imagenes/TDD.md) | ✅ |
| 13 | Carga Masiva de Productos (CSV) | [README](./fase-13-carga-productos/README.md) · [PRD](./fase-13-carga-productos/PRD.md) · [TDD](./fase-13-carga-productos/TDD.md) | ✅ |
| 14 | Chatbot Interno | [README](./fase-14-chatbot-interno/README.md) · [PRD](./fase-14-chatbot-interno/PRD.md) · [TDD](./fase-14-chatbot-interno/TDD.md) | ✅ |
| 15 | WhatsApp Chatbot | [README](./fase-15-whatsapp-chatbot/README.md) · [PRD](./fase-15-whatsapp-chatbot/PRD.md) · [TDD](./fase-15-whatsapp-chatbot/TDD.md) | ❌ |

---

*Documento vivo — actualizar cuando se complete una fase o se agregue una nueva.*
