# PRD — Chatbot WhatsApp Business con IA Conversacional para Clientes

> **⚠️ Nota de dependencia**: Este PRD fue escrito antes de `PRD-pricing-margin.md`. Cuando se implemente la gestión de precios y márgenes, el chatbot debe considerar:
> - Al responder consultas de precios: usar `Product.price` (precio de venta actual)
> - Si el cliente pregunta "¿por qué subió el precio?", el bot puede acceder a `ProductPriceHistory` para explicar la evolución
> - El bot puede tener una tool `getProductMargin(productCode)` para responder consultas del dueño sobre rentabilidad
> - Si un producto tiene margen negativo o muy bajo, el bot puede sugerir al dueño revisar el precio

## Visión General

Integración del centro automotriz Cocos con **WhatsApp Business Cloud API** (de Meta). Los clientes escriben al número oficial del negocio por WhatsApp y un bot con IA conversacional les responde automáticamente: consulta disponibilidad de repuestos en el catálogo, informa precios, horarios, dirección, sugiere servicios mecánicos comunes, y escala a humano cuando no puede resolver.

---

## Contexto

- **Producto actual**: Cocos atiende clientes presencialmente o por llamada. No tiene canal digital de atención
- **Realidad del cliente peruano**: WhatsApp es ubicuo. El cliente NO va a bajar una app del centro automotriz, ni va a entrar a una web. Ya tiene WhatsApp instalado, lo usa todos los días
- **Pain point #1**: Las consultas básicas ("¿tienen filtro para mi Hilux?", "¿cuánto cuesta?", "¿a qué hora abren?") consumen tiempo del personal en horario presencial
- **Pain point #2**: Fuera del horario presencial, los clientes quedan sin respuesta — y se van a la competencia
- **Pain point #3**: El dueño no puede contestar todos los WhatsApp que llegan al número personal
- **Usuarios objetivo**: clientes finales del centro automotriz Cocos
- **Volumen esperado**: 30-100 conversaciones/día en fase experimental

---

## Justificación para la Tesis

Esta feature corresponde a la **dimensión de "atención al cliente externa y disponibilidad del canal"** de la variable dependiente.

**Hipótesis**: El uso de un chatbot de IA en WhatsApp aumenta la cantidad de consultas atendidas por día y reduce el tiempo de respuesta promedio, comparado con la atención humana presencial/telefónica tradicional.

**Diseño pre-experimental**:
- **Pre-test**: Medición de tiempos de respuesta y volumen de consultas atendidas por canal humano (presencial + llamadas + WhatsApp respondido manualmente desde el celular del dueño)
- **Post-test**: Mismas métricas con el chatbot activo

---

## Indicadores Medibles

| # | Indicador | Unidad | Cómo se mide |
|---|-----------|--------|--------------|
| 1 | Tiempo promedio de respuesta a una consulta | segundos | Timestamp recepción del mensaje → timestamp envío de la respuesta |
| 2 | % de consultas resueltas sin intervención humana | porcentaje | Conversaciones cerradas por el bot / total conversaciones |
| 3 | Cantidad de consultas atendidas por día | conteo | Conversaciones únicas/día |
| 4 | Satisfacción del cliente | escala 1-5 | Encuesta automática post-conversación |
| 5 | % de conversaciones que terminan con un "lead" comercial (cliente pidió pasar por el local) | porcentaje | Mensajes con intent `purchase_intent` o `visit_intent` |
| 6 | Distribución de consultas por horario | conteo | Consultas en horario presencial vs fuera de horario |
| 7 | Top 10 productos más consultados | ranking | Conteo de menciones de productos en consultas |

**Logging requerido**:
- Tabla `WhatsAppConversation`: identifica una conversación por número de teléfono
- Tabla `WhatsAppMessage`: cada mensaje individual (entrante o saliente)
- Tabla `WhatsAppLog`: cada interacción del bot con tokens, latencia, intent detectado, herramientas usadas, escalación a humano

---

## Flujo del Cliente

### Conversación típica

```
[Cliente] Hola, buenas tardes
[Bot]    ¡Hola! 👋 Bienvenido a Cocos, tu centro automotriz en Huacho.
         Soy el asistente virtual. ¿En qué te puedo ayudar hoy?

[Cliente] tenes filtro de aceite para toyota hilux 2018?
[Bot]    Déjame revisar nuestro stock... ✓
         Sí, tenemos:
         - Filtro de aceite Bosch para Toyota 2.5 — S/ 28.00 (8 unidades)
         - Filtro de aceite Mahle para Toyota 2.5 — S/ 32.00 (5 unidades)
         ¿Te interesa alguno? Si querés podés pasar por el local hoy
         hasta las 6pm o reservártelo.

[Cliente] cuanto cuesta el cambio de aceite completo?
[Bot]    Para un Hilux 2018 el cambio de aceite con filtro nuevo te sale
         entre S/ 80 y S/ 120 según el aceite que elijas.
         Te recomiendo que pases para asesorarte mejor en persona.
         Estamos en Av. Echenique 234, Huacho — abierto Lun-Sáb de 8am
         a 6pm.

[Cliente] gracias!
[Bot]    ¡De nada! 🙌 Cualquier consulta más, escribime acá nomás.
         (Si querés calificar mi atención, respondé con un número del
         1 al 5 ⭐)
```

### Escalación a humano

```
[Cliente] necesito que alguien me explique como instalar la bujía en el carro
[Bot]    Eso requiere asistencia técnica personalizada. Te voy a pasar con
         el equipo de Cocos para que te ayuden directamente.
         📌 Te contactarán dentro del horario de atención (Lun-Sáb 8am-6pm).
         Si es urgente, podés llamar al [teléfono].
         [internamente: marca la conversación como ESCALATED → notificación al admin]
```

---

## Tipos de Consultas que el Bot debe Resolver

### Consultas de información estática (alta confianza, respuesta directa)

- Horario de atención
- Dirección y ubicación (link de Google Maps)
- Teléfono de contacto
- Servicios ofrecidos (cambio de aceite, alineamiento, balanceo, frenos, etc.)
- Métodos de pago aceptados

### Consultas de catálogo (usa búsqueda semántica del Feature 2)

- "¿Tenés X repuesto?"
- "¿Cuánto cuesta Y?"
- "¿Qué marcas de aceite manejan?"
- "¿Tenés algo para Z modelo de auto?"

### Consultas comerciales (uso de tools del Feature 2 + IA)

- "¿Hay descuento por cantidad?"
- "¿Aceptan tarjeta?"
- "¿Hacen delivery?"

### Consultas que se escalan a humano

- Diagnóstico mecánico complejo
- Reclamos y quejas
- Pedidos de repuesto que no están en stock
- Cualquier consulta que el bot no pueda responder con confianza > umbral

---

## Requerimientos Funcionales

### Backend

**Endpoints nuevos:**

1. `GET /api/whatsapp/webhook`
   - Auth: NO (es público, validado por el verify_token de Meta)
   - Sirve para la verificación inicial del webhook por parte de Meta
   - Devuelve `hub.challenge` si `hub.verify_token` coincide

2. `POST /api/whatsapp/webhook`
   - Auth: NO público pero validado por **firma HMAC** del header `X-Hub-Signature-256`
   - Recibe los eventos de mensajes entrantes desde Meta
   - Lógica:
     1. Validar firma HMAC (rechazar si no coincide)
     2. Parsear el payload de Meta (estructura específica)
     3. Por cada mensaje entrante:
        - Identificar/crear `WhatsAppConversation` por número de teléfono
        - Persistir el mensaje entrante en `WhatsAppMessage`
        - Si la conversación está marcada como `ESCALATED`, NO responder con el bot
        - Si no, llamar a `WhatsAppBotService.processMessage()` (async, no bloquea el webhook)
     4. Devolver 200 OK rápido (Meta exige < 5 segundos)

3. `POST /api/whatsapp/send`
   - Auth: admin only
   - Body: `{ to: string, message: string }`
   - Permite al admin enviar mensajes manualmente desde el dashboard (útil para conversaciones escaladas)

4. `GET /api/whatsapp/conversations`
   - Auth: admin only
   - Query params: `page`, `limit`, `status` (active/escalated/closed)
   - Devuelve la lista de conversaciones con último mensaje y status

5. `GET /api/whatsapp/conversations/:id/messages`
   - Auth: admin only
   - Devuelve el historial completo de mensajes de una conversación

6. `POST /api/whatsapp/conversations/:id/take-over`
   - Auth: admin only
   - Marca una conversación como `ESCALATED` (el bot deja de responder)
   - Notifica al admin via la feature de notificaciones existente

7. `POST /api/whatsapp/conversations/:id/return-to-bot`
   - Auth: admin only
   - Devuelve el control al bot

### Frontend — Panel del Admin

**Página nueva**: `/dashboard/whatsapp`

- Vista tipo "inbox" tipo Slack/WhatsApp Web:
  - **Sidebar izquierdo**: lista de conversaciones (nombre/teléfono, último mensaje, badge "escalada")
  - **Panel derecho**: historial de la conversación seleccionada + input para responder manualmente
- Filtros: activas / escaladas / cerradas / todas
- Botones por conversación:
  - "Tomar control" (escalar a humano, el bot deja de responder)
  - "Devolver al bot" (el bot vuelve a responder)
  - "Cerrar conversación"
- Notificación en navbar (badge en el ícono de WhatsApp) cuando hay conversaciones escaladas pendientes

---

## Verificación del Negocio en Meta (proceso paralelo)

**Lead time**: 1-3 semanas. Empezar el día 1 del proyecto, en paralelo con la implementación técnica.

**Pasos**:
1. Crear cuenta en Meta Business Suite (`business.facebook.com`)
2. Crear una **WhatsApp Business Account (WABA)**
3. Verificar el negocio. Documentos requeridos:
   - **RUC** del negocio (Cocos)
   - **Comprobante de domicilio fiscal**
   - **Datos del representante legal** (DNI, dirección)
   - **Página web del negocio o prueba de existencia online** (puede usarse el mismo Cocos web)
4. Vincular un número de teléfono al WABA (puede ser un número nuevo o portar el existente con desbloqueo previo)
5. Configurar el **Display Name** del negocio (debe pasar revisión de Meta)
6. Crear una app en Meta for Developers y obtener:
   - **Phone Number ID**
   - **WhatsApp Business Account ID**
   - **Permanent Access Token** (System User)
   - **Webhook verify token** (lo definimos nosotros)
7. Configurar el webhook apuntando a `https://api.cocos.pe/whatsapp/webhook` (URL pública del backend)

**⚠️ Atención**: La verificación de Meta puede rechazarse si los documentos están incompletos. Tener todo digitalizado y prolijo. **Este es el riesgo de cronograma más alto del proyecto.**

---

## Conversation State Machine

Cada `WhatsAppConversation` tiene un estado:

```
        ┌──────────┐
        │   NEW    │  ← primer mensaje del cliente
        └────┬─────┘
             │ bot responde
             ▼
        ┌──────────┐
   ┌───▶│  ACTIVE  │  ← bot maneja la conversación
   │    └────┬─────┘
   │         │
   │         ├── admin clickea "Tomar control"
   │         │       │
   │         │       ▼
   │         │  ┌────────────┐
   │         │  │ ESCALATED  │  ← solo humanos responden
   │         │  └────┬───────┘
   │         │       │
   └─────────┘       │ admin clickea "Devolver al bot"
   ◄─────────────────┘
             │
             │ inactividad > 30 días
             ▼
        ┌──────────┐
        │  CLOSED  │
        └──────────┘
```

---

## Feature Flag

**Nombre**: `WHATSAPP_CHATBOT_ENABLED`

**Valores**:
- `false`: el webhook devuelve 200 OK pero NO responde ningún mensaje. Útil durante el pre-test (los mensajes se reciben y registran en DB pero no hay bot)
- `true`: el bot responde automáticamente

**Configuración**:
- Backend: `WHATSAPP_CHATBOT_ENABLED=true|false`
- Frontend: `NEXT_PUBLIC_WHATSAPP_CHATBOT_ENABLED=true|false`

**Razón crítica para la tesis**: en el pre-test, el sistema recibe los mensajes pero no responde con IA. Permite medir el tiempo de respuesta humano (cuando el admin contesta manualmente desde el panel) y compararlo con el tiempo del bot en post-test.

---

## Requerimientos No Funcionales

- **Tiempo de respuesta del bot**: < 8 segundos desde recepción del mensaje
- **Tiempo de procesamiento del webhook**: < 3 segundos (Meta requiere ACK rápido)
- **Disponibilidad del webhook**: 99% (un downtime corto = mensajes no respondidos)
- **Costo de WhatsApp Cloud API**:
  - 1000 conversaciones/mes gratis (de cualquier categoría)
  - Después: ~$0.005 USD por conversación de servicio (consulta del cliente)
- **Costo del LLM**: usar Gemini 1.5 Flash (mismo del Feature 2)
- **Privacidad**: el número de teléfono del cliente es dato personal. Aplicar Ley de Protección de Datos Personales del Perú (Ley 29733):
  - Aviso de privacidad en el primer mensaje del bot
  - Derecho del cliente a solicitar borrado de sus datos
- **Idioma**: español neutro / español de Perú

---

## Decisiones Pendientes / Open Questions

1. **¿El bot debe presentarse como bot explícitamente?** Recomendación: SÍ, en el primer mensaje. Por ética y por requisito legal en algunos países. ("Soy el asistente virtual de Cocos")
2. **¿Qué hacer si Meta no aprueba la verificación a tiempo para la tesis?** Plan B: usar **Twilio Sandbox para WhatsApp** (no requiere verificación pero los clientes deben opt-in primero). Opción menos elegante pero funcional para fase experimental.
3. **Encuesta de satisfacción**: ¿al final de cada conversación o sólo cuando el cliente la cierra? **Recomendación**: al detectar despedida ("gracias", "chau", "listo"), enviar pregunta de calificación
4. **Múltiples idiomas**: por ahora sólo español. Si llegan mensajes en quechua o inglés, escalar a humano
5. **Imágenes y audios**: el cliente podría mandar foto de un repuesto o audio. **Decisión v1**: ignorar audios y responder "Solo puedo procesar mensajes de texto. ¿Podrías escribir tu consulta?". Imágenes: misma estrategia (en v2 se podría usar la visión del Feature 1)
6. **Escalación por inactividad**: si una conversación queda en `ACTIVE` sin actividad por X horas, ¿cerrarla automáticamente? Recomendación: 24h sin actividad → `CLOSED`
7. **Horario del bot**: ¿el bot responde 24/7 o solo fuera del horario presencial? Recomendación: 24/7. Si el cliente quiere humano, escala
8. **Notificación al admin de escalaciones**: usar el sistema de notificaciones existente (Fase 9). Crear tipo nuevo `WHATSAPP_ESCALATED`

---

## Fuera de Alcance

- **Procesamiento de imágenes** (v2: usar visión del Feature 1)
- **Procesamiento de audios** (transcripción con Whisper, futuro)
- **Mensajes multimedia salientes** (catálogos, imágenes de productos en respuestas)
- **Integración con WhatsApp Business App** (la app del celular) — usamos sólo Cloud API
- **Múltiples números de teléfono** (multi-tenant)
- **Bots para Instagram/Messenger** (mismo proveedor pero scope distinto)
- **Pagos por WhatsApp** (WhatsApp Pay aún no disponible en Perú al momento del PRD)
- **Reservas/citas mediante el bot** (futuro)

---

## Dependencias

- **Feature 2 (Búsqueda semántica + chatbot interno)**: ⚠️ **OBLIGATORIO**. El bot de WhatsApp reutiliza:
  - El proveedor de embeddings (OpenAI) para búsqueda semántica de productos
  - El LLM (Gemini) y el sistema de tools/function calling
  - La mayoría de las tools son las mismas (con permisos más restrictivos para clientes)
- **Feature 9 (Notificaciones)**: ya existente. Se agrega tipo `WHATSAPP_ESCALATED`
- **WhatsApp Business Cloud API de Meta**: nueva integración externa
- **Verificación del negocio en Meta**: trámite paralelo (1-3 semanas)
- **Backend público con HTTPS**: el webhook debe ser accesible desde internet vía HTTPS válido
- **Base de datos**: tablas nuevas (conversation, message, log)

---

## Aviso Legal y Privacidad

El primer mensaje del bot a un nuevo número incluye un disclaimer:

```
👋 Bienvenido a Cocos, centro automotriz en Huacho.

Soy un asistente virtual. Las conversaciones se almacenan para mejorar
nuestro servicio. Tus datos son tratados según la Ley de Protección de
Datos Personales del Perú.

Si en algún momento querés que borremos tu información, escribí "BORRAR
MIS DATOS" y un humano te asistirá.

¿En qué te puedo ayudar hoy?
```

**Comando "BORRAR MIS DATOS"**: el bot detecta este intent y escala a humano para procesar el pedido.
