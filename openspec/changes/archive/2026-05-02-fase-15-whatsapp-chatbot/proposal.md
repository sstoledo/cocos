# Proposal: WhatsApp Chatbot para Clientes (Fase 15)

## Intent

Atender consultas de clientes finales vía WhatsApp 24/7 con un bot de IA conversacional, reduciendo carga del personal en consultas repetitivas (stock, precios, horarios) y capturando leads comerciales fuera del horario presencial. Soporta el diseño pre-experimental de la tesis: pre-test (atención humana) vs post-test (bot activo) con métricas medibles.

## Scope

### In Scope
- Webhook público para Meta WhatsApp Cloud API (verificación + recepción)
- 3 tablas nuevas: `whatsapp_conversation`, `whatsapp_message`, `whatsapp_log`
- `WhatsAppBotService` separado que importa `LlmModule` + tools restringidas
- Client-facing tools: `searchProducts`, `getProductStock` (limitado), `getStoreInfo`, `getServicesOffered`, `estimateServicePrice`, `escalateToHuman`
- HMAC verification + idempotencia por `metaMessageId`
- Async processing (ACK < 3s, bot responde en background)
- Feature flag `whatsapp-chatbot` (backend + frontend)
- Panel admin `/dashboard/whatsapp`: inbox con lista, historial, respuesta manual, take-over/return-to-bot
- Notificación `WHATSAPP_ESCALATED` vía sistema existente (Fase 9)
- Aviso legal + comando "BORRAR MIS DATOS"
- Métricas para tesis: tiempo de respuesta, % resueltas sin humano, satisfacción, leads

### Out of Scope
- Procesamiento de imágenes/audios (v2)
- Mensajes multimedia salientes
- Múltiples números de teléfono (multi-tenant)
- Instagram/Messenger bots
- Pagos por WhatsApp
- Reservas/citas vía bot
- Reutilización de tablas `ChatSession`/`ChatMessage` (esquema separado, phone-based)

## Capabilities

### New Capabilities
- `whatsapp-webhook`: endpoints públicos de verificación y recepción de mensajes de Meta
- `whatsapp-bot-service`: procesamiento async de mensajes, integración con Mistral LLM, tool calling restringido
- `whatsapp-admin-panel`: inbox de conversaciones para admins con take-over/return-to-bot
- `whatsapp-client-tools`: subset de tools del chatbot interno adaptadas para clientes externos

### Modified Capabilities
- `notification-system`: agregar tipo `WHATSAPP_ESCALATED` al enum `NotificationType`
- `feature-flags`: agregar flag `whatsapp-chatbot` (backend + frontend)

## Approach

1. **LLM: Mistral (no Gemini)** — El proyecto usa `MistralLlmProvider` desde Fase 14. El WhatsApp bot inyecta el mismo provider con system prompt distinto y toolset restringido.
2. **Servicio separado, no reutilizar ChatSession** — Las conversaciones WhatsApp se identifican por número de teléfono (E.164), no por `userId`. Tablas propias: `whatsapp_conversation`, `whatsapp_message`, `whatsapp_log`.
3. **Async webhook** — Controller responde 200 OK inmediatamente; `setImmediate` dispara `WhatsAppBotService.handleInboundMessage()` para no bloquear.
4. **Capa de cliente HTTP aislada** — `WhatsAppApiClient` encapsula toda la lógica de Meta Graph API. Permite cambiar a Twilio Sandbox (Plan B) sin tocar el bot.
5. **rawBody en main.ts** — NestJS parsea JSON por defecto; se configura `req.rawBody` para validar HMAC SHA-256 del header `X-Hub-Signature-256`.
6. **Idempotencia** — `metaMessageId` único evita procesar duplicados por reintentos de Meta.
7. **Tools restringidas** — Solo 6 tools client-facing. Tools internas (`getSalesSummary`, `getClientDebt`, `getTopSellingProducts`) están EXCLUIDAS.
8. **Polling en frontend** — Cada 15s refresca la lista de conversaciones (SSE/WebSockets en v2).

## Affected Areas

| Area | Impact | Description |
|------|--------|-------------|
| `CocosBackend/src/whatsapp/` | New | Módulo completo: controller, service, client, entities, DTOs, constants |
| `CocosBackend/src/notification/` | Modified | Agregar `WHATSAPP_ESCALATED` a `NotificationType` enum |
| `CocosBackend/src/main.ts` | Modified | Configurar `rawBody` en middleware JSON para HMAC verification |
| `CocosBackend/.env.example` | Modified | Agregar variables de entorno WhatsApp (6 vars) |
| `CocosBackend/src/chatbot/tools/` | New | `client-facing-tools.ts` con subset restringido |
| `Frontend/src/app/dashboard/whatsapp/` | New | Página inbox + componentes |
| `Frontend/src/components/whatsapp/` | New | ConversationList, MessageThread, ManualReplyInput, etc. |
| `Frontend/src/helpers/apis/whatsapp/` | New | API helpers para endpoints admin |

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Meta rechaza verificación del negocio | Med | **CRÍTICO** | Iniciar trámite día 1. Plan B: Twilio Sandbox. Documentos digitalizados listos. |
| Webhook timeout (>5s) → reintentos Meta | Med | Medio | ACK inmediato 200 OK + async processing. Idempotencia por metaMessageId. |
| Bot alucina precios/info | Med | Alto | System prompt estricto + uso obligatorio de tools. Auditoría manual periódica. |
| Cliente cree que habla con humano | Alto | Medio | Disclaimer explícito en primer mensaje. Bot se identifica como virtual. |
| Costo LLM se dispara con volumen | Baja | Medio | Logging de tokens + alerta si supera umbral mensual. |
| Datos sensibles por error (DNI, tarjeta) | Baja | Alto | Regex detector + NO loggear ni pasar al LLM. Escalar a humano. |
| Backend HTTPS expirado | Baja | Alto | Let's Encrypt auto-renovable + monitoreo. |
| Privacidad: teléfono = dato personal | Alta | Alto | Disclaimer + comando "BORRAR MIS DATOS" + cumplir Ley 29733 (Perú). |

## Rollback Plan

1. **Feature flag**: setear `whatsapp-chatbot=false` en DB → webhook sigue recibiendo pero NO responde con bot (útil para pre-test).
2. **Webhook**: desconfigurar URL en Meta Developer Console → Meta deja de enviar eventos.
3. **DB**: las tablas nuevas no afectan datos existentes. Rollback = eliminar migraciones + dropear tablas.
4. **Código**: revertir commits del módulo `whatsapp/`. Los cambios en `notification/` y `main.ts` son aditivos y seguros.

## Dependencies

| Dependency | Status | Notes |
|------------|--------|-------|
| Fase 14 (Chatbot Interno) | ✅ Ready | `LlmModule`, `MistralLlmProvider`, tool pattern, embeddings infra |
| Fase 9 (Notificaciones) | ✅ Ready | `NotificationModule` exporta `NotificationService`. Agregar tipo nuevo. |
| Fase 11 (Búsqueda semántica) | ✅ Ready | `SearchProductsTool` reutilizable con ajustes de salida |
| Feature flags system | ✅ Ready | `FeatureFlagGuard` + `FeaturesService` operativos |
| Meta Business Verification | ⚠️ External | 1-3 semanas. Empezar día 1. Riesgo crítico. |
| HTTPS público del backend | ✅ Ready | `api.cocos.pe` ya existe (asumido por contexto de fases previas) |
| Twilio Sandbox (Plan B) | ⚠️ External | Opción si Meta falla. Requiere opt-in del cliente. |

## Success Criteria

- [ ] Webhook GET devuelve `hub.challenge` con token correcto
- [ ] Webhook POST con HMAC válido responde 200 OK en < 3s
- [ ] Mensaje nuevo crea conversación y persiste en DB
- [ ] Bot responde con Mistral + tools en < 8s (medido en `whatsapp_log.responseSeconds`)
- [ ] Feature flag OFF: mensajes se persisten pero bot NO responde
- [ ] Conversación escalada: bot deja de responder, notificación admin creada
- [ ] Admin puede tomar control, responder manualmente, y devolver al bot
- [ ] Panel admin muestra inbox con filtros (active/escalated/closed)
- [ ] Primer mensaje incluye disclaimer legal
- [ ] Comando "BORRAR MIS DATOS" escala a humano
- [ ] Métricas tesis disponibles: tiempo promedio, % resueltas, satisfacción, leads
