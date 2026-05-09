# Backlog Global — Refinamientos y Features Futuras

> **Última actualización**: 2026-04-27  
> **Estado**: Fases 1-11 completadas. Este documento consolida features pendientes y refinamientos.  

---

## 📋 Índice

1. [Features Implementadas (Fases 10-11)](#features-implementadas-fases-10-11)
2. [Refinamientos Fase 9 — Notificaciones](#refinamientos-fase-9--notificaciones)
3. [Refinamientos Fase 10 — Precios y Márgenes](#refinamientos-fase-10--precios-y-márgenes)
4. [Features Avanzadas Pendientes (Fases 12+)](#features-avanzadas-pendientes-fases-12)
5. [Recomendación de orden de implementación](#recomendación-de-orden-de-implementación)

---

## Refinamientos Fase 9 — Notificaciones

### Estado actual de la Fase 9

El sistema de notificaciones **está implementado y funcionando**:
- ✅ Entidad `Notification` con tipos y prioridades
- ✅ CRUD completo (listar, marcar leída, marcar todas, eliminar)
- ✅ Campanita en navbar con badge de conteo
- ✅ Panel desplegable con lista de notificaciones
- ✅ Página completa `/dashboard/notificaciones`
- ✅ Generación automática de: `LOW_STOCK`, `REFUND_CREATED`, `SALE_CANCELLED`, `ORDER_RECEIVED`, `ORDER_PARTIAL`
- ✅ Integrado en: checkout, devoluciones, anulaciones, recepción de órdenes

### Refinamientos pendientes

#### R9.1: WebSockets — Notificaciones en tiempo real

**Prioridad**: Media  
**Descripción**: Actualmente el frontend hace polling cada 30 segundos para actualizar el conteo de notificaciones. WebSockets permitiría:
- Recibir notificaciones instantáneamente sin polling
- Reducir carga en el servidor
- Mejor experiencia de usuario

**Implementación**:
- Backend: NestJS Gateway con `@nestjs/websockets` + Socket.IO
- Frontend: `socket.io-client` conectado al gateway
- Eventos: `notification:new`, `notification:read`, `notification:count`

**Archivos a crear/modificar**:
- `src/notification/notification.gateway.ts` — Gateway WebSocket
- `src/notification/notification.module.ts` — Importar WebSocket module
- Frontend: Hook `useNotificationsSocket()` en navbar

---

#### R9.2: Email de alertas críticas

**Prioridad**: Baja-Media  
**Descripción**: Enviar email al admin cuando:
- Stock de un producto llega a 0 (crítico)
- Margen de un producto cae bajo 5%
- Venta anulada con monto > $500

**Implementación**:
- Servicio `EmailService` usando Nodemailer o SendGrid
- Templates HTML para cada tipo de alerta
- Configurable: qué alertas se envían por email (no todas)

**Archivos a crear**:
- `src/email/email.service.ts`
- `src/email/email.module.ts`
- `src/email/templates/*.html`

---

#### R9.3: Configuración por usuario

**Prioridad**: Baja  
**Descripción**: Cada usuario elige qué tipos de notificación recibe:
- Empleado de mostrador: solo `LOW_STOCK`, `PRICE_SUGGESTION`
- Admin: todas
- Dueño: solo alertas críticas (`MARGIN_ALERT`, stock en 0)

**Implementación**:
- Tabla `user_notification_preferences`: `userId`, `notificationType`, `enabled`
- UI en perfil de usuario: toggles por tipo
- `NotificationService` filtra por preferencias al crear

---

#### R9.4: Umbral configurable por producto

**Prioridad**: Baja  
**Descripción**: Actualmente el umbral de stock bajo es global (10 unidades). Permitir configurar por producto:
- Producto A: umbral = 5
- Producto B: umbral = 20
- Campo `Product.lowStockThreshold` (nullable, default usa global)

---

## Refinamientos Fase 10 — Precios y Márgenes

### Estado actual de la Fase 10

El core de precios y márgenes **está implementado y funcionando**:
- ✅ Campos `lastPriceBuy` y `marginPercent` en `Product`
- ✅ Entidad `ProductPriceHistory` con tabla
- ✅ Actualización automática al recibir órdenes
- ✅ Validación de márgenes en checkout
- ✅ Dashboard de evolución de márgenes
- ✅ Notificación `PRICE_SUGGESTION`

### Refinamientos pendientes

Ver archivo detallado: [fase-10-precios-margenes/REFINAMIENTOS.md](./BACKLOG-fase10-refinamientos.md)

Resumen:

#### R10.1: Generación periódica de `MARGIN_ALERT`
**Prioridad**: Media**  
Generar notificación cuando margen < 15%. Verificar en checkout o vía cron diario. Evitar duplicados.

#### R10.2: Modal completo de sugerencia de precio al recibir orden
**Prioridad**: Baja-Media**  
Reemplazar el Swal simple por un modal con tabla editable: producto, costo anterior/nuevo, precio sugerido, botón "Aplicar".

#### R10.3: Página de detalle de margen por producto
**Prioridad**: Baja**  
Ruta `/dashboard/productos/margen/:code` con gráfico del histórico de un producto. El endpoint ya existe.

#### R10.4: Tests unitarios
**Prioridad**: Baja**  
Configurar Jest/Vitest y tests para los servicios modificados.

#### R10.5: Umbral de margen configurable global
**Prioridad**: Baja**  
Tabla `app_config` con `margin_alert_threshold` (default 15%). Usado en dashboard, checkout, notificaciones.

---

## Features Implementadas (Fases 10-11)

### ✅ Fase 10 — Gestión de Precios y Márgenes
**Documentos**: [`PRD-pricing-margin.md`](./PRD-pricing-margin.md), [`TDD-pricing-margin.md`](./TDD-pricing-margin.md)

**Estado**: Core implementado. Refinamientos pendientes en [fase-10-precios-margenes/REFINAMIENTOS.md](./BACKLOG-fase10-refinamientos.md)

---

### ✅ Fase 11 — OCR para Inventario + Búsqueda Semántica
**Documentos**: [`PRD-ocr-inventory.md`](./PRD-ocr-inventory.md), [`TDD-ocr-inventory.md`](./TDD-ocr-inventory.md), [`PRD-semantic-search.md`](./PRD-semantic-search.md), [`TDD-semantic-search.md`](./TDD-semantic-search.md)

**Documentación**: [fase-11-ocr-busqueda-semantica/README.md](./fase11-ocr-busqueda-semantica.md)

**Estado**: **Completada** (2026-04-27)

**Qué incluye**:
- OCR con Mistral Pixtral (upload imágenes → extracción → revisión → confirmación)
- Match semántico de productos extraídos con productos existentes
- Creación automática de productos + lotes en transacción
- Embeddings Mistral (1024 dims) en PostgreSQL/pgvector
- Índice HNSW para búsqueda por similitud coseno
- SmartSearchInput con toggle exacta/semántica
- Feature Flags RBAC completos (tabla `features` + `@FeatureFlag()` + `useAuth()`)
- 28 tests unitarios nuevos

---

## Features Avanzadas Pendientes (Fases 12+)

### Fase 12 — Carga Masiva de Imágenes (Prioridad: Media)

**PRD**: [`PRD-bulk-image-upload.md`](./PRD-bulk-image-upload.md)  
**TDD**: [`TDD-bulk-image-upload.md`](./TDD-bulk-image-upload.md)

**Descripción**: Drag & drop de múltiples imágenes de productos. El nombre de archivo = código de producto. Upload concurrente controlado (5 en paralelo) a Cloudinary.

**Complejidad**: Media  
**Costo estimado**: Solo costo de Cloudinary (ya existe)  
**Dependencias**: Cloudinary (✅ existe)  
**Tiempo estimado**: 1-2 semanas

---

### Fase 13 — Carga Masiva de Productos (CSV) (Prioridad: Media)

**PRD**: [`PRD-bulk-products.md`](./PRD-bulk-products.md)  
**TDD**: [`TDD-bulk-products.md`](./TDD-bulk-products.md)

**Descripción**: Importar múltiples productos desde archivo CSV. Validación por fila, previsualización con errores, insertar solo filas válidas.

**Complejidad**: Media  
**Costo estimado**: Gratis  
**Dependencias**: Ninguna  
**Tiempo estimado**: 2 semanas

---

### Fase 14 — Chatbot Interno ✅ (Prioridad: Alta)

**PRD**: [`PRD-semantic-search.md`](./PRD-semantic-search.md) (sección chatbot)  
**TDD**: [`TDD-semantic-search.md`](./TDD-semantic-search.md) (sección chatbot)

**Descripción**: Botón flotante en el dashboard donde el dueño/empleado pregunta en lenguaje natural ("¿cuánto stock tengo de aceite Mobil?") y el bot consulta la base de datos vía function calling.

**Valor para la tesis**: Dimensión "eficiencia en consulta operativa". Medible: tiempo de respuesta a consultas, % resueltas sin navegar pantallas.

**Complejidad**: Alta  
**Costo estimado**: ~$10-15 USD/mes (LLM API)  
**Dependencias**: Fase 11 (búsqueda semántica ✅ lista)  
**Tiempo estimado**: 3-4 semanas

**Endpoints nuevos**:
- `POST /api/chatbot/internal/ask` — Chatbot con function calling
- `GET /api/chatbot/internal/sessions/:id` — Historial de sesión
- `POST /api/chatbot/internal/feedback` — Feedback de respuesta

**Componentes frontend**:
- Botón flotante "Asistente IA" en dashboard
- Panel lateral de chat con historial
- Feature flag: `chatbot-internal`

---

### Fase 15 — WhatsApp Chatbot para Clientes (Prioridad: Media)

**PRD**: [`PRD-whatsapp-chatbot.md`](./PRD-whatsapp-chatbot.md)  
**TDD**: [`TDD-whatsapp-chatbot.md`](./TDD-whatsapp-chatbot.md)

**Descripción**: Integración con WhatsApp Business Cloud API (Meta). Los clientes escriben al número del negocio y un bot con IA les responde: consulta de stock, precios, horarios, dirección. Escalación a humano cuando no puede resolver.

**Valor para la tesis**: Dimensión "atención al cliente externa". Medible: tiempo de respuesta, consultas resueltas sin humano, satisfacción del cliente.

**Complejidad**: Muy Alta  
**Costo estimado**: Primeras 1000 conversaciones/mes gratis, luego ~$0.005/conversación  
**Dependencias**: **OBLIGATORIO** tener Fase 14 (chatbot interno + tools). También requiere:
- Verificación de negocio en Meta (1-3 semanas, riesgo de rechazo)
- Backend público con HTTPS para webhook
- Meta Business Suite + WABA  
**Tiempo estimado**: 4-6 semanas

**Endpoints nuevos**:
- `GET /api/whatsapp/webhook` — Verificación de webhook
- `POST /api/whatsapp/webhook` — Recepción de mensajes
- `POST /api/whatsapp/send` — Enviar mensaje manual
- `GET /api/whatsapp/conversations` — Listar conversaciones
- `GET /api/whatsapp/conversations/:id/messages` — Historial
- `POST /api/whatsapp/conversations/:id/take-over` — Escalar a humano
- `POST /api/whatsapp/conversations/:id/return-to-bot` — Devolver al bot

**Componentes frontend**:
- Página `/dashboard/whatsapp` — Inbox tipo WhatsApp Web
- Sidebar con conversaciones, panel con historial + input
- Feature flag: `whatsapp-chatbot`

**⚠️ Riesgo crítico**: La verificación de negocio en Meta puede rechazarse. Plan B: Twilio Sandbox.

---

## Recomendación de orden de implementación

### Orden recomendado (por valor/riesgo)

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
  ├─ Mayor valor de negocio (canal de atención 24/7)
  ├─ Depende de Fase 14 (obligatorio)
  ├─ Riesgo: verificación Meta
  └─ Iniciar trámite de verificación EN PARALELO

Refinamientos (paralelos o entre fases)
  ├─ R9.1 WebSockets (media prioridad)
  ├─ R10.1 MARGIN_ALERT periódica (media prioridad)
  ├─ R10.2 Modal de sugerencia de precio (baja-media)
  ├─ R9.2 Email de alertas (baja)
  └─ R10.5 Umbral configurable (baja)
### Comparativa de features pendientes

| Fase | Feature | Complejidad | Costo mensual | Tiempo estimado | Riesgo | Valor tesis | Valor negocio |
|------|---------|------------|---------------|-----------------|--------|-------------|---------------|
| **12** | Carga Masiva Imágenes | Media | Solo Cloudinary | 1-2 semanas | Bajo | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **13** | Carga Masiva Productos | Media | Gratis | 2 semanas | Bajo | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **14** | Chatbot Interno | Alta | ~$10-15 | 3-4 semanas | Medio | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **15** | WhatsApp Chatbot | Muy Alta | ~$0-5* | 4-6 semanas | Alto | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

*WhatsApp: primeras 1000 conversaciones gratis/mes

### Mi recomendación personal

**Fase 12 = Carga Masiva de Imágenes**

Razones:
1. **Standalone**: No depende de nadie. Cloudinary ya existe.
2. **Rápido**: 1-2 semanas de trabajo. Win rápido.
3. **Valor inmediato**: El dueño sube 50 fotos de productos en 5 minutos en vez de una por una.
4. **Prepara el terreno**: Antes de cargar productos por CSV, tener las imágenes listas es más lógico.

**Fase 13 = Carga Masiva de Productos (CSV)**

Razones:
1. **Standalone**: No depende de nadie
2. **Rápido**: 2 semanas. Win rápido.
3. **Onboarding**: Útil para migrar catálogo desde Excel o sistema anterior
4. **Combo con Fase 12**: Primero subís las imágenes, después el CSV. Flujo natural.

**Fase 14 = Chatbot Interno**

Razones:
1. **Menor riesgo que WhatsApp**: No depende de Meta ni verificaciones externas
2. **Enables WhatsApp**: Sin esta, no podés hacer el WhatsApp Chatbot
3. **Tesis gold**: Function calling + LLM es tecnología de punta, muy valorada en una tesis
4. **ROI operativo**: El empleado nuevo no necesita memorizar códigos. El dueño pregunta "¿cuánto vendí?" en vez de navegar 3 pantallas.
5. **Dep Fase 11 lista**: La búsqueda semántica ya está implementada, se reutiliza

**Fase 15 = WhatsApp Chatbot**

Razones:
1. **Mayor impacto de negocio**: Atención 24/7, canal que los clientes YA usan
2. **Pero**: Alto riesgo con Meta. Recomiendo empezar el trámite de verificación EN PARALELO con el desarrollo de Fase 14, no al final.
3. **Depende de Fase 14**: Necesita las tools de function calling del chatbot interno

---

*Documento vivo — actualizar cuando se complete una fase o refinamiento.*
