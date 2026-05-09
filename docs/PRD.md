# PRD — Cocos: Sistema de Gestión Automotriz e Inventario

## Visión General

Sistema de gestión para negocio automotriz: inventario de productos, ventas, clientes, vehículos y servicios. Stack: NestJS (backend) + Next.js 15 (frontend) + PostgreSQL.

---

## Estado Actual

> **Última actualización**: 2026-04-27  
> **Fase actual**: 14 (completada)

### Módulos Completos (Backend + Frontend)

| Módulo | Backend | Frontend | Notas |
|--------|---------|----------|-------|
| Auth (Login) | ✅ | ✅ | JWT + cookies, role en response |
| Clientes | ✅ | ✅ | CRUD completo + vista detalle |
| Productos | ✅ | ✅ | Catálogo con filtros, stock desde lotes |
| Lotes | ✅ | ✅ | Gestión de inventario por lote |
| Proveedores | ✅ | ✅ | CRUD con modales |
| Categorías | ✅ | ✅ | Jerárquicas (padre-hijo, niveles) |
| Presentaciones | ✅ | ✅ | Tipo de empaque/presentación |
| Marcas (autos) | ✅ | ✅ | Marcas de vehículos |
| Automóviles | ✅ | ✅ | Vehículos vinculados a clientes |
| Proforma/Boleta | ✅ | ✅ | Carrito → cliente → recibo PDF |
| Ventas | ✅ | ✅ | Checkout transaccional, historial, devoluciones |
| Dashboard Home | ✅ | ✅ | Stats, gráficos, métricas, reportes |
| Usuarios | ✅ | ✅ | ABM completo con roles |
| Roles | ✅ | ✅ | CRUD + gestión de permisos por feature |
| Registro | ✅ | ✅ | Formulario público con validación |
| Servicios | ✅ | ✅ | CRUD de servicios mecánicos |
| Cloudinary | ✅ | ✅ | Upload/update/delete imágenes |
| RBAC | ✅ | ✅ | Roles, Features, Permissions (backend + frontend) |
| Devoluciones | ✅ | ✅ | Estados COMPLETED/CANCELLED/REFUNDED, reposición de stock |
| Órdenes de Compra | ✅ | ✅ | Flujo DRAFT→SENT→PARTIAL→RECEIVED, creación automática de lotes |
| Notificaciones | ✅ | ✅ | Sistema completo con campanita, panel, generación automática |
| Paginación | ✅ | ✅ | Server-side en productos, clientes, ventas, lotes, servicios |
| **Precios y Márgenes** | ✅ | ✅ | lastPriceBuy, marginPercent, historial, alertas |
| **OCR Inventario** | ✅ | ✅ | Upload imágenes → Mistral Pixtral → match semántico → confirmar |
| **Búsqueda Semántica** | ✅ | ✅ | Embeddings Mistral + pgvector HNSW + toggle en UI |
| **Feature Flags RBAC** | ✅ | ✅ | Tabla features + @FeatureFlag() + useAuth() |

### Features Avanzadas

| # | Feature | Backend | Frontend | Prioridad | Documento | Estado |
|---|---------|---------|----------|-----------|-----------|--------|
| 1 | OCR para Inventario | ✅ | ✅ | Alta | `PRD-ocr-inventory.md` | **Implementado Fase 11** |
| 2 | Búsqueda Semántica | ✅ | ✅ | Alta | `PRD-semantic-search.md` | **Implementado Fase 11** |
| 3 | Carga Masiva de Imágenes | — | — | Media | `PRD-bulk-image-upload.md` | ✅ Implementado Fase 12 |
| 4 | Carga Masiva de Productos (CSV) | — | — | Media | `PRD-bulk-products.md` | ✅ Implementado Fase 13 |
| 5 | Chatbot Interno | ✅ | ✅ | Alta | `fase-14-chatbot-interno/PRD.md` | ✅ Implementado Fase 14 |
| 6 | WhatsApp Chatbot | — | — | Media | `PRD-whatsapp-chatbot.md` | ❌ Pendiente Fase 15 |

### Mejoras Core Completadas

| # | Mejora | Estado | Documento |
|---|--------|--------|-----------|
| 1 | Gestión de Precios y Márgenes | ✅ Completada | `PRD-pricing-margin.md` |

---

## Módulo 1: Dashboard Home

### Descripción
Página principal del dashboard con métricas y resumen del negocio.

### Requerimientos

**Cards de métricas:**
- Total de ventas del día/semana/mes
- Productos con stock bajo (< umbral configurable)
- Cantidad de clientes activos
- Cantidad de vehículos registrados

**Gráficos:**
- Ventas por período (últimos 7 días / mes)
- Top 5 productos más vendidos
- Distribución de ventas por categoría

**Backend necesario:**
- `GET /api/dashboard/stats` — métricas generales
- `GET /api/dashboard/sales-chart` — datos para gráficos de ventas
- `GET /api/dashboard/top-products` — productos más vendidos
- `GET /api/dashboard/low-stock` — productos con stock bajo

**Frontend:**
- Nuevo módulo `dashboard` (no existe)
- Cards con números e iconos
- Gráficos (librería por definir)
- Responsive, dark/light mode

---

## Módulo 2: Ventas

### Descripción
Flujo completo de venta: crear venta → agregar líneas de detalle → descontar stock de lotes.

### Estado actual
- **Backend**: Entidades `Sale`, `DetailSale`, `DepartureLot` existen con CRUD básico
- **Frontend**: Página placeholder, carrito de compras existe en Proforma
- **Faltante**: Lógica de negocio transaccional, UI de historial

### Decisiones de diseño
- **Precio**: el frontend envía `priceUnit` por item (permite descuentos/precios negociados)
- **Stock insuficiente**: rechazo total de la venta, no parcial
- **Descuento de lotes**: FIFO por defecto (lote más viejo primero), con opción de especificar `lotId` por item
- **Flujo**: Carrito existente (Proforma) → Seleccionar cliente → Confirmar → `POST /api/sale/checkout`

### Requerimientos

**Flujo de venta (backend):**
1. Validar stock disponible para TODOS los items antes de crear nada
2. Crear `Sale` con cliente, fecha y total calculado
3. Crear `DetailSale` por cada item (productCode, quantity, priceUnit)
4. Crear `DepartureLot` para descontar stock (FIFO o lote específico)
5. Calcular total automáticamente: `SUM(quantity * priceUnit)`
6. Todo en una transacción (rollback si cualquier paso falla)

**Endpoint nuevo:**
- `POST /api/sale/checkout` — recibe:
  ```json
  {
    "clientId": "uuid",
    "items": [
      { "productCode": "PROD-001", "quantity": 5, "priceUnit": 99.99 },
      { "productCode": "PROD-002", "quantity": 2, "priceUnit": 50.00, "lotId": "uuid-opcional" }
    ]
  }
  ```
  - Valida stock de todos los items
  - Crea Sale + DetailSales + DepartureLots en transacción
  - Descuenta stock FIFO (o del lote especificado si viene `lotId`)
  - Retorna venta completa con detalles

**Frontend:**
- Reutilizar carrito existente de Proforma
- Conectar "Confirmar" al endpoint checkout
- Página `/dashboard/ventas` con:
  - Tabla de historial de ventas (fecha, cliente, total, estado)
  - Detalle de venta al hacer click (productos, cantidades, subtotales)
  - Botón "Nueva Venta" que abre el flujo de carrito
- Filtros: por fecha, por cliente, por rango de montos

---

## Módulo 3: Gestión de Usuarios

### Descripción
ABM de usuarios del sistema desde el frontend.

### Estado actual
- **Backend**: Registro y login funcionan, entidad User con roleId
- **Frontend**: Scaffold vacío en `/components/users/`

### Requerimientos

**Backend nuevo:**
- `GET /api/auth/users` — listar usuarios (admin only)
- `GET /api/auth/users/:id` — detalle de usuario
- `PATCH /api/auth/users/:id` — actualizar usuario (nombre, email, rol, isActive)
- `DELETE /api/auth/users/:id` — desactivar usuario

**Frontend:**
- Página `/dashboard/usuarios`
- DataTable: nombre, email, rol, estado (activo/inactivo)
- Modal crear usuario (nombre, email, password, rol)
- Modal editar usuario (nombre, email, rol, estado)
- Modal desactivar usuario (confirmación)

---

## Módulo 4: Gestión de Roles (Frontend)

### Descripción
Administración visual de roles y permisos.

### Estado actual
- **Backend**: CRUD de Roles, Features, Permissions completo
- **Frontend**: Directorio vacío

### Requerimientos

**Frontend:**
- Página `/dashboard/roles`
- DataTable: nombre del rol, descripción, cantidad de permisos
- Modal crear/editar rol
- Vista de permisos por rol: lista de Features con toggle on/off
- Usar endpoints existentes: `/api/roles`, `/api/features`, `/api/permissions`

---

## Módulo 5: Registro de Usuarios

### Descripción
Página de registro público para nuevos usuarios.

### Estado actual
- **Backend**: `POST /api/auth/register` funciona
- **Frontend**: Página placeholder

### Requerimientos

**Frontend:**
- Formulario: nombre, email, password, confirmar password
- Validación client-side (Zod)
- Redirigir a login tras registro exitoso
- Mismo estilo visual que login

---

## Módulo 6: Servicios

### Descripción
Registro de servicios realizados a vehículos (mantenimiento, reparaciones).

### Estado actual
- **Backend**: No existe
- **Frontend**: Página placeholder

### Requerimientos

**Entidad `Service`:**
- `id` (UUID)
- `description` (text)
- `date` (date)
- `cost` (decimal 10,2)
- `automovilId` (FK → Automovil)
- `isActive`, `createdAt`, `updatedAt`

**Backend:**
- Módulo NestJS completo: entity, dto, service, controller, module
- CRUD estándar + listar servicios por vehículo
- `GET /api/services/automovil/:id` — servicios de un vehículo

**Frontend:**
- Página `/dashboard/servicios`
- DataTable: fecha, vehículo (matrícula), descripción, costo
- Modal crear servicio (seleccionar vehículo, descripción, costo, fecha)
- Filtros: por vehículo, por rango de fechas

---

## Gaps de Lógica de Negocio (Backend)

Problemas técnicos que afectan a múltiples módulos:

| # | Gap | Impacto | Módulo | Estado |
|---|-----|---------|--------|--------|
| 1 | No hay validación de stock al vender | Se puede vender más de lo disponible | Ventas | ✅ Resuelto en checkout transaccional |
| 2 | No hay descuento FIFO de lotes | Stock no se actualiza al vender | Ventas | ✅ Resuelto |
| 3 | No hay transacciones en ventas | Sale/DetailSale/DepartureLot pueden quedar inconsistentes | Ventas | ✅ Resuelto con queryRunner |
| 4 | No hay cálculo automático del total | Total de venta se pasa manual | Ventas | ✅ Resuelto |
| 5 | No hay paginación | Todos los endpoints devuelven listas completas | Todos | ✅ Resuelto |
| 6 | No hay búsqueda/filtrado server-side | Filtros solo en frontend | Todos | ✅ Resuelto |
| 7 | No hay control de márgenes ni histórico de costos | Se puede vender a pérdida sin darse cuenta | Productos, Ventas, Dashboard | 🔄 En diseño — ver `PRD-pricing-margin.md` |
| 8 | No hay validación de precios en checkout | El cajero puede tipear precio erróneo | Ventas | 🔄 En diseño — ver `PRD-pricing-margin.md` |

---

## Orden de Implementación Sugerido

### Fases Completadas ✅
```
Fase 1 — Ventas (funcionalidad core del negocio)
Fase 2 — Usuarios + Roles (administración)
Fase 3 — Dashboard Home (visibilidad)
Fase 4 — Registro + Servicios
Fase 5 — Mejoras transversales (paginación, filtros)
Fase 6 — Devoluciones y Estados de Venta
Fase 7 — Reportes y Dashboard Avanzado
Fase 8 — Gestión de Proveedores y Órdenes de Compra
Fase 9 — Sistema de Notificaciones
Fase 10 — Gestión de Precios y Márgenes
Fase 11 — OCR para Inventario + Búsqueda Semántica
```

### Próximas Fases
```
Fase 12 — Carga Masiva de Imágenes 🔄
  └─ Drag & drop de múltiples imágenes a Cloudinary
  └─ Nombre de archivo = código de producto
  └─ Standalone, no depende de nadie
  └─ Ver: fase-12-carga-imagenes/PRD.md

Fase 13 — Carga Masiva de Productos (CSV)
  └─ Import CSV con validación por fila
  └─ Previsualización con errores resaltados
  └─ Standalone
  └─ Ver: fase-13-carga-productos/PRD.md

Fase 14 — Chatbot Interno ✅
  └─ Botón flotante en dashboard
  └─ Consultas en lenguaje natural con function calling
  └─ Depende de Fase 11 (búsqueda semántica ✅)
  └─ Ver: fase-14-chatbot-interno/PRD.md

Fase 15 — WhatsApp Chatbot para Clientes
  └─ Integración WhatsApp Business Cloud API
  └─ Depende de Fase 14
  └─ Riesgo: verificación Meta
  └─ Ver: fase-15-whatsapp-chatbot/PRD.md
```

---

## Documentación Relacionada

| Documento | Descripción | Estado |
|-----------|-------------|--------|
| `PRD.md` | Este documento — Visión general y estado | ✅ Actualizado |
| `FASES.md` | Índice maestro de fases 1-15 | ✅ Actualizado |
| `fase-10-precios-margenes/PRD.md` | Gestión de precios y márgenes | ✅ Implementado Fase 10 |
| `fase-01-ventas/checkout.tdd.md` | Checkout transaccional | ✅ Implementado |
| `fase-03-dashboard/home.tdd.md` | Dashboard y métricas | ✅ Implementado |
| `fase-04-registro-servicios/README.md` | Registro + Servicios | ✅ Implementado |
| `fase-05-paginacion-filtrado/README.md` | Paginación server-side | ✅ Implementado |
| `fase-06-devoluciones/README.md` | Devoluciones y estados | ✅ Implementado |
| `fase-07-reportes/README.md` | Reportes avanzados | ✅ Implementado |
| `fase-08-proveedores/README.md` | Órdenes de compra | ✅ Implementado |
| `fase-09-notificaciones/README.md` | Notificaciones | ✅ Implementado |
| `fase-11-ocr-busqueda-semantica/README.md` | OCR + Búsqueda Semántica | ✅ Implementado Fase 11 |
| `fase-11-ocr-busqueda-semantica/PRD-ocr.md` | OCR para inventario | ✅ Implementado |
| `fase-11-ocr-busqueda-semantica/TDD-ocr.md` | TDD OCR | ✅ Implementado |
| `fase-11-ocr-busqueda-semantica/PRD-semantic-search.md` | Búsqueda semántica | ✅ Implementado |
| `fase-11-ocr-busqueda-semantica/TDD-semantic-search.md` | TDD Semantic Search | ✅ Implementado |
| `fase-12-carga-imagenes/PRD.md` | Carga masiva de imágenes | ✅ Implementado Fase 12 |
| `fase-12-carga-imagenes/TDD.md` | TDD Bulk Images | ❌ Pendiente |
| `fase-13-carga-productos/PRD.md` | Carga masiva de productos CSV | ✅ Implementado Fase 13 |
| `fase-13-carga-productos/TDD.md` | TDD Bulk Products | ❌ Pendiente |
| `fase-15-whatsapp-chatbot/PRD.md` | WhatsApp Business | ❌ Pendiente Fase 15 |
| `fase-15-whatsapp-chatbot/TDD.md` | TDD WhatsApp | ❌ Pendiente |
| `BACKLOG.md` | Backlog global refinamientos | ✅ Actualizado |
| `fase-10-precios-margenes/REFINAMIENTOS.md` | Refinamientos Fase 10 | 🔄 Pendientes |
