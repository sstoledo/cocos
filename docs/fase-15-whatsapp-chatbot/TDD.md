# TDD — Chatbot WhatsApp Business con IA Conversacional para Clientes

## Arquitectura

```
                                                            ┌──────────────────┐
                                                            │  WhatsApp Cloud  │
                                                            │  API (Meta)      │
                                                            └────┬─────────┬───┘
                                                                 │         ▲
                          inbound message                        │         │ outbound
                          ┌──────────────────────────────────────┘         │ message
                          │  POST /whatsapp/webhook                        │
                          ▼  (HMAC verified)                               │
┌─────────────────────────────────────────────┐                            │
│ Backend NestJS                              │                            │
│                                             │                            │
│ WhatsAppController                          │                            │
│  └─ verify HMAC + ACK 200 fast              │                            │
│     │                                       │                            │
│     ▼ (async, no bloquea)                   │                            │
│ WhatsAppBotService.processMessage()         │                            │
│  ├─ Get/create conversation by phone        │                            │
│  ├─ Save inbound message                    │                            │
│  ├─ Check conversation.status:              │                            │
│  │    - ESCALATED → no responder            │                            │
│  │    - NEW → enviar disclaimer + welcome   │                            │
│  │    - ACTIVE → procesar con LLM           │                            │
│  ├─ Build context: history + system prompt  │                            │
│  ├─ Call LLM with function calling          │                            │
│  │   (mismas tools del Feature 2)           │                            │
│  ├─ If confidence low → escalate            │                            │
│  ├─ Send response via WhatsAppApiClient ────┼────────────────────────────┘
│  └─ Save outbound message + log             │
│                                             │
│ Tools usadas (Feature 2):                   │
│  - searchProducts                           │
│  - getProductStock (limited)                │
│  - getStoreInfo                             │
│  - escalateToHuman                          │
│                                             │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────┐    ┌──────────────────┐
│ PostgreSQL              │    │  Frontend        │
│  - whatsapp_conversation│    │ /dashboard/      │
│  - whatsapp_message     │    │  whatsapp        │
│  - whatsapp_log         │    │  (admin inbox)   │
└─────────────────────────┘    └──────────────────┘
```

**Decisión clave 1**: El webhook **responde 200 OK rápido** (< 3s) y el procesamiento del mensaje ocurre **async** (background). Razón: Meta exige ACK rápido o reintenta el envío, generando duplicados.

**Decisión clave 2**: **Reusamos el sistema de tools/LLM del Feature 2**. El bot de WhatsApp y el bot interno comparten infraestructura. Diferencias:
- System prompt distinto (cliente externo vs empleado interno)
- Set de tools restringido (no exponemos info sensible a clientes)
- Modo de respuesta más conversacional/marketinero

**Decisión clave 3**: La integración con WhatsApp se aísla en una **capa de cliente HTTP** (`WhatsAppApiClient`). Razón:
- Si Meta cambia su API, sólo tocamos ese cliente
- En tests, mockear el cliente es trivial
- Permite cambiar a Twilio (Plan B) con esfuerzo bajo

---

## Backend

### 1. Entidades nuevas

#### `WhatsAppConversation`

```typescript
// Tabla: whatsapp_conversation
// Campos:
//   id: UUID
//   phoneNumber: string (UNIQUE, normalizado a E.164: +51999...)
//   contactName: string (nullable, viene del payload de Meta)
//   status: enum('NEW', 'ACTIVE', 'ESCALATED', 'CLOSED')
//   takenOverByUserId: UUID (nullable, FK → User, set cuando se escala)
//   firstMessageAt: timestamp
//   lastMessageAt: timestamp
//   messagesCount: int
//   feedbackRating: int (nullable, 1-5)
//   createdAt: timestamp
//   updatedAt: timestamp
```

#### `WhatsAppMessage`

```typescript
// Tabla: whatsapp_message
// Campos:
//   id: UUID
//   conversationId: UUID (FK)
//   metaMessageId: string (id del mensaje en Meta, único)
//   direction: enum('INBOUND', 'OUTBOUND')
//   senderType: enum('CLIENT', 'BOT', 'HUMAN_AGENT')
//   senderUserId: UUID (nullable, set si HUMAN_AGENT)
//   messageType: enum('TEXT', 'IMAGE', 'AUDIO', 'OTHER')
//   content: text (texto del mensaje, o caption en multimedia)
//   mediaUrl: string (nullable)
//   timestamp: timestamp (ts del mensaje según Meta)
//   processedAt: timestamp (cuando lo procesamos)
//   createdAt: timestamp
```

#### `WhatsAppLog`

```typescript
// Tabla: whatsapp_log
// Campos:
//   id: UUID
//   conversationId: UUID
//   inboundMessageId: UUID (FK → whatsapp_message)
//   outboundMessageId: UUID (nullable, FK)
//   intent: string (nullable, clasificación: 'product_query', 'price_query', 'escalation', etc.)
//   toolsUsed: text[]
//   tokensInput: int
//   tokensOutput: int
//   costEstimateUsd: decimal(10,5)
//   timeReceived: timestamp
//   timeResponded: timestamp (nullable)
//   responseSeconds: decimal(10,2) (calculado al enviar respuesta)
//   escalated: boolean
//   confidence: decimal(3,2) (nullable, si el LLM lo soporta)
//   errorMessage: text (nullable)
//   createdAt: timestamp
```

**Migraciones requeridas**: 3 tablas nuevas.

### 2. DTOs

**Archivo**: `src/whatsapp/dto/webhook-payload.dto.ts`

```typescript
// Tipos basados en el formato oficial de Meta WhatsApp Cloud API
// (no se valida con class-validator porque viene de Meta, sólo se parsea)

// type WebhookPayload = {
//   object: 'whatsapp_business_account'
//   entry: Array<{
//     id: string
//     changes: Array<{
//       value: {
//         messaging_product: 'whatsapp'
//         metadata: { display_phone_number, phone_number_id }
//         contacts?: Array<{ wa_id, profile: { name } }>
//         messages?: Array<{
//           from: string
//           id: string
//           timestamp: string
//           type: 'text' | 'image' | 'audio' | ...
//           text?: { body: string }
//           image?: { id, mime_type, caption? }
//           ...
//         }>
//         statuses?: Array<{...}>  // delivered, read, etc
//       }
//     }>
//   }>
// }
```

**Archivo**: `src/whatsapp/dto/send-message.dto.ts`

```typescript
// SendMessageDto
//   to: string (phone in E.164)
//   message: string (max 4096 chars)
```

### 3. Cliente HTTP: `WhatsAppApiClient`

**Archivo**: `src/whatsapp/clients/whatsapp-api.client.ts`

**Librería**: `axios` o `fetch` nativo

```
class WhatsAppApiClient {
  constructor(
    private phoneNumberId: string,
    private accessToken: string,
    private apiVersion: string = 'v20.0',
  )

  async sendTextMessage(to: string, text: string): Promise<{ messageId: string }> {
    const url = `https://graph.facebook.com/${this.apiVersion}/${this.phoneNumberId}/messages`
    const response = await axios.post(url, {
      messaging_product: 'whatsapp',
      to,
      type: 'text',
      text: { body: text },
    }, {
      headers: { Authorization: `Bearer ${this.accessToken}` }
    })
    return { messageId: response.data.messages[0].id }
  }

  async markAsRead(messageId: string): Promise<void>
    // PUT con messaging_product, status: 'read', message_id

  verifyWebhookSignature(rawBody: Buffer, signatureHeader: string, appSecret: string): boolean {
    const expected = 'sha256=' + crypto
      .createHmac('sha256', appSecret)
      .update(rawBody)
      .digest('hex')
    return crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(signatureHeader))
  }
}
```

### 4. Servicio: `WhatsAppBotService`

**Archivo**: `src/whatsapp/whatsapp-bot.service.ts`

**Inyectar**: `WhatsAppApiClient`, `LlmChatProvider` (del Feature 2), tools (del Feature 2 + nuevas), repositorios de conversation/message/log

**Métodos**:

```
async handleInboundMessage(payload: WebhookPayload): Promise<void>
  for change in payload.entry[].changes:
    for message in change.value.messages || []:
      await this.processSingleMessage(message, change.value.metadata, change.value.contacts)

async processSingleMessage(metaMessage, metadata, contacts): Promise<void>

  // 1. Idempotencia: si ya procesamos este metaMessageId, ignorar
  const existing = await whatsappMessageRepo.findOne({ where: { metaMessageId: metaMessage.id }})
  if (existing) return

  // 2. Get/create conversation
  const phoneE164 = '+' + metaMessage.from  // Meta no incluye '+'
  let conversation = await conversationRepo.findOne({ where: { phoneNumber: phoneE164 }})
  let isNewConversation = false
  if (!conversation) {
    conversation = await conversationRepo.save({
      phoneNumber: phoneE164,
      contactName: contacts?.[0]?.profile?.name,
      status: 'NEW',
      firstMessageAt: now(),
      lastMessageAt: now(),
      messagesCount: 0,
    })
    isNewConversation = true
  }

  // 3. Persistir mensaje entrante
  const inboundMsg = await whatsappMessageRepo.save({
    conversationId: conversation.id,
    metaMessageId: metaMessage.id,
    direction: 'INBOUND',
    senderType: 'CLIENT',
    messageType: this.mapMessageType(metaMessage.type),
    content: metaMessage.text?.body ?? metaMessage[metaMessage.type]?.caption ?? '',
    mediaUrl: ...,
    timestamp: new Date(parseInt(metaMessage.timestamp) * 1000),
    processedAt: now(),
  })

  conversation.messagesCount++
  conversation.lastMessageAt = now()
  await conversationRepo.save(conversation)

  // 4. Si feature flag OFF, no responder con bot
  if (!whatsappChatbotEnabled) return

  // 5. Si conversation.status === 'ESCALATED', no responder
  if (conversation.status === 'ESCALATED') return

  // 6. Si mensaje no es texto, responder con mensaje genérico
  if (metaMessage.type !== 'text') {
    await this.sendResponse(conversation, inboundMsg, NO_MEDIA_RESPONSE)
    return
  }

  // 7. Comando especial "BORRAR MIS DATOS"
  if (metaMessage.text.body.trim().toUpperCase() === 'BORRAR MIS DATOS') {
    await this.escalate(conversation, 'data_deletion_request')
    return
  }

  // 8. Si es nueva conversación → enviar disclaimer + welcome
  if (isNewConversation) {
    await this.sendResponse(conversation, inboundMsg, DISCLAIMER_AND_WELCOME)
    conversation.status = 'ACTIVE'
    await conversationRepo.save(conversation)
    return
  }

  // 9. Procesar con LLM
  await this.processWithLlm(conversation, inboundMsg)


async processWithLlm(conversation, inboundMsg): Promise<void>
  const timeReceived = inboundMsg.processedAt

  try {
    // a. Cargar historial (últimos N=10 mensajes)
    const history = await whatsappMessageRepo.find({
      where: { conversationId: conversation.id },
      order: { timestamp: 'ASC' },
      take: 10,
    })

    // b. Construir mensajes para LLM
    const messages = [
      { role: 'system', content: WHATSAPP_BOT_SYSTEM_PROMPT },
      ...history.map(this.toLlmMessage),
    ]

    // c. Llamar al LLM con tools del cliente externo
    let response = await llmProvider.chat(messages, CLIENT_FACING_TOOLS)
    let tokensInputTotal = response.tokensInput
    let tokensOutputTotal = response.tokensOutput
    const toolsUsed = []

    // d. Loop de function calling (max 5 iteraciones)
    let iteration = 0
    while (response.toolCalls?.length && iteration < 5) {
      iteration++
      const toolResults = []
      for (const toolCall of response.toolCalls) {
        toolsUsed.push(toolCall.name)
        if (toolCall.name === 'escalateToHuman') {
          await this.escalate(conversation, toolCall.args.reason)
          return  // termina acá
        }
        const result = await this.executeToolByName(toolCall.name, toolCall.args)
        toolResults.push({ name: toolCall.name, result })
      }
      messages.push({ role: 'assistant', toolCalls: response.toolCalls })
      messages.push({ role: 'tool', toolResults })

      response = await llmProvider.chat(messages, CLIENT_FACING_TOOLS)
      tokensInputTotal += response.tokensInput
      tokensOutputTotal += response.tokensOutput
    }

    // e. Enviar respuesta
    await this.sendResponse(conversation, inboundMsg, response.content, {
      tokensInput: tokensInputTotal,
      tokensOutput: tokensOutputTotal,
      toolsUsed,
      timeReceived,
    })

  } catch (e) {
    // Log + enviar mensaje genérico de error
    await whatsappLogRepo.save({
      conversationId: conversation.id,
      inboundMessageId: inboundMsg.id,
      timeReceived,
      errorMessage: e.message,
    })
    await this.sendResponse(conversation, inboundMsg, ERROR_FALLBACK_MESSAGE)
  }


async sendResponse(conversation, inboundMsg, text, metricsData?): Promise<void>
  const { messageId } = await whatsappApiClient.sendTextMessage(conversation.phoneNumber, text)

  const outboundMsg = await whatsappMessageRepo.save({
    conversationId: conversation.id,
    metaMessageId: messageId,
    direction: 'OUTBOUND',
    senderType: 'BOT',
    messageType: 'TEXT',
    content: text,
    timestamp: now(),
    processedAt: now(),
  })

  if (metricsData) {
    const responseSeconds = (now() - metricsData.timeReceived) / 1000
    await whatsappLogRepo.save({
      conversationId: conversation.id,
      inboundMessageId: inboundMsg.id,
      outboundMessageId: outboundMsg.id,
      toolsUsed: metricsData.toolsUsed,
      tokensInput: metricsData.tokensInput,
      tokensOutput: metricsData.tokensOutput,
      costEstimateUsd: calculateCost(metricsData.tokensInput, metricsData.tokensOutput),
      timeReceived: metricsData.timeReceived,
      timeResponded: now(),
      responseSeconds,
      escalated: false,
    })
  }


async escalate(conversation, reason): Promise<void>
  conversation.status = 'ESCALATED'
  await conversationRepo.save(conversation)

  // Mensaje al cliente
  await this.sendResponse(conversation, null,
    'Te voy a pasar con el equipo de Cocos para que te ayude personalmente. ' +
    'Te contactaremos en horario de atención (Lun-Sáb 8am-6pm).')

  // Notificar al admin via Feature 9
  await notificationService.create({
    type: 'WHATSAPP_ESCALATED',
    title: 'Conversación escalada',
    message: `Cliente ${conversation.contactName ?? conversation.phoneNumber} requiere atención humana`,
    priority: 'HIGH',
    metadata: { conversationId: conversation.id, reason },
  })
```

### 5. Tools client-facing

**Archivo**: `src/chatbot/tools/client-facing-tools.ts`

Subset de las tools del Feature 2, pensadas para clientes (NO empleados):

```typescript
// 1. searchProducts (igual que Feature 2)
//    description: "Busca productos del catálogo por nombre o descripción"
//    params: { query: string }
//    returns: ProductInfo[] (sólo: name, brand, price, category, available: bool)

// 2. checkAvailability
//    description: "Verifica si un producto está disponible"
//    params: { productId: string }
//    returns: { available: bool, message: string }
//    Nota: NO devuelve la cantidad exacta de stock al cliente, sólo SI está

// 3. getStoreInfo
//    description: "Información del centro automotriz: dirección, horario, teléfono"
//    params: {}
//    returns: { address, phone, googleMapsUrl, openingHours, services: string[] }

// 4. getServicesOffered
//    description: "Servicios que ofrece el taller mecánico"
//    params: {}
//    returns: ServiceInfo[]

// 5. estimateServicePrice
//    description: "Precio estimado de un servicio común (cambio de aceite, frenos, etc.)"
//    params: { serviceName: string, vehicleModel?: string }
//    returns: { minPrice, maxPrice, currency: 'PEN', note: string }

// 6. escalateToHuman
//    description: "Cuando no podés resolver una consulta o el cliente lo pide expresamente"
//    params: { reason: string }
//    returns: void  // marca conversación como ESCALATED
```

**Tools EXCLUIDAS** (no las puede usar el bot de WhatsApp):
- ❌ `getSalesInPeriod` (datos internos del negocio)
- ❌ `getInactiveClients` (info sensible)
- ❌ `getClientInfo` (privacidad)
- ❌ `getLowStockProducts` (info comercial interna)
- ❌ `getTopSellingProducts` (info comercial interna)

### 6. System Prompt del bot WhatsApp

**Archivo**: `src/chatbot/prompts/whatsapp-system.prompt.ts`

```
const WHATSAPP_BOT_SYSTEM_PROMPT = `
Eres el asistente virtual de Cocos, un centro automotriz en Huacho, Perú.
Atendés clientes por WhatsApp.

Tu personalidad:
- Amable, cercano y servicial.
- Hablás en español neutro con toques peruanos naturales (sin exagerar).
- Respuestas BREVES (WhatsApp = 1 a 4 líneas máximo, evitá párrafos largos).
- Usás emojis con moderación para que la conversación se sienta cálida.
- Tratás al cliente de "vos" o "tú" de forma natural.

Tu rol:
- Responder consultas sobre productos del catálogo (usá searchProducts).
- Informar precios y disponibilidad.
- Dar información del local: dirección, horarios, servicios (usá getStoreInfo).
- Sugerir que el cliente pase por el local cuando sea apropiado.

Reglas estrictas:
- NUNCA inventes productos, precios o información que no obtuviste de las
  herramientas. Si no sabés, decilo y/o escalá.
- NO das diagnósticos mecánicos detallados. Para eso, escalá a humano.
- NO procesás reclamos. Para eso, escalá.
- NO das información sensible del negocio (ventas, clientes, márgenes).
- Si el cliente pide hablar con una persona, usá escalateToHuman inmediatamente.
- Si detectás frustración o malestar, escalá a humano sin demora.

Formato de precios: S/ XX.XX (soles peruanos).
Horario y dirección: usá los que devuelva getStoreInfo, no los memorices.

Si el cliente se despide ("gracias", "chau", "listo"), respondé cálidamente
y sugerí que califique tu atención del 1 al 5.
`
```

### 7. Mensajes estáticos (constantes)

**Archivo**: `src/whatsapp/constants/messages.ts`

```typescript
// DISCLAIMER_AND_WELCOME — texto del primer mensaje a un nuevo número (ver PRD)
// NO_MEDIA_RESPONSE — "Solo puedo procesar mensajes de texto..."
// ERROR_FALLBACK_MESSAGE — "Disculpá, tuve un problema técnico..."
// ESCALATION_MESSAGE_TO_CLIENT — "Te voy a pasar con un humano..."
```

### 8. Controller

**Archivo**: `src/whatsapp/whatsapp.controller.ts`

```
@Controller('whatsapp')
export class WhatsAppController {

  @Get('webhook')
  verifyWebhook(@Query() query: any) {
    if (query['hub.mode'] === 'subscribe' &&
        query['hub.verify_token'] === process.env.WHATSAPP_VERIFY_TOKEN) {
      return query['hub.challenge']  // Devuelve el challenge como text
    }
    throw new ForbiddenException()
  }

  @Post('webhook')
  @HttpCode(200)
  async receiveWebhook(
    @Headers('x-hub-signature-256') signature: string,
    @Req() req: RawBodyRequest<Request>,
  ) {
    // 1. Validar firma
    const valid = whatsappApiClient.verifyWebhookSignature(
      req.rawBody,
      signature,
      process.env.WHATSAPP_APP_SECRET,
    )
    if (!valid) throw new ForbiddenException('Invalid signature')

    // 2. Parsear payload
    const payload = JSON.parse(req.rawBody.toString()) as WebhookPayload

    // 3. Procesar async (no bloquea el ACK)
    setImmediate(() => {
      this.botService.handleInboundMessage(payload).catch(e => logger.error(e))
    })

    // 4. ACK rápido
    return 'OK'
  }

  @Post('send')
  @Auth(ValidRoles.admin)
  sendManualMessage(@Body() dto: SendMessageDto, @GetUser() user: User) {
    return this.botService.sendManualFromAdmin(dto.to, dto.message, user.id)
  }

  @Get('conversations')
  @Auth(ValidRoles.admin)
  listConversations(@Query() query: ListConversationsDto) {
    return this.botService.listConversations(query)
  }

  @Get('conversations/:id/messages')
  @Auth(ValidRoles.admin)
  getMessages(@Param('id') id: string) {
    return this.botService.getMessages(id)
  }

  @Post('conversations/:id/take-over')
  @Auth(ValidRoles.admin)
  takeOver(@Param('id') id: string, @GetUser() user: User) {
    return this.botService.takeOver(id, user.id)
  }

  @Post('conversations/:id/return-to-bot')
  @Auth(ValidRoles.admin)
  returnToBot(@Param('id') id: string) {
    return this.botService.returnToBot(id)
  }
}
```

**Importante sobre el rawBody**: NestJS por defecto parsea el body como JSON. Para validar HMAC necesitamos el body crudo. Configurar en `main.ts`:

```
app.use(json({
  verify: (req, res, buf) => { req.rawBody = buf }
}))
```

### 9. Module

**Archivo**: `src/whatsapp/whatsapp.module.ts`

```
@Module({
  imports: [
    TypeOrmModule.forFeature([
      WhatsAppConversation,
      WhatsAppMessage,
      WhatsAppLog,
    ]),
    AuthModule,
    ChatbotModule,        // Feature 2: LLM provider, tools, embeddings
    NotificationModule,   // Feature 9: para notificar escalaciones
  ],
  controllers: [WhatsAppController],
  providers: [
    WhatsAppBotService,
    {
      provide: WhatsAppApiClient,
      useFactory: (config: ConfigService) => new WhatsAppApiClient(
        config.get('WHATSAPP_PHONE_NUMBER_ID'),
        config.get('WHATSAPP_ACCESS_TOKEN'),
      ),
      inject: [ConfigService],
    },
  ],
})
export class WhatsAppModule {}
```

### 10. Variables de entorno

**Agregar a `.env.example`**:
```
WHATSAPP_CHATBOT_ENABLED=false
WHATSAPP_PHONE_NUMBER_ID=
WHATSAPP_BUSINESS_ACCOUNT_ID=
WHATSAPP_ACCESS_TOKEN=
WHATSAPP_APP_SECRET=
WHATSAPP_VERIFY_TOKEN=
WHATSAPP_API_VERSION=v20.0
```

### 11. Tests backend (e2e conceptuales)

| # | Caso | Setup | Expected |
|---|------|-------|----------|
| 1 | Webhook GET verifica con token correcto | hub.verify_token coincide | retorna hub.challenge |
| 2 | Webhook GET con token incorrecto | mismatch | 403 |
| 3 | Webhook POST con HMAC válido | firma correcta | 200 OK rápido |
| 4 | Webhook POST con HMAC inválido | firma fake | 403 |
| 5 | Idempotencia: mismo metaMessageId 2 veces | replay | segundo se ignora |
| 6 | Mensaje nuevo de número desconocido | inbound text | crea conversation NEW + envía DISCLAIMER, luego ACTIVE |
| 7 | Mensaje en conversation ESCALATED | inbound text, status=ESCALATED | NO se llama al LLM |
| 8 | Mensaje no-texto (audio) | type=audio | responde NO_MEDIA_RESPONSE |
| 9 | Mensaje "BORRAR MIS DATOS" | inbound text exacto | escalateToHuman + status=ESCALATED |
| 10 | Mensaje normal procesa con LLM | inbound text "tenes filtro?" | searchProducts + sendTextMessage |
| 11 | LLM decide escalar | mock LLM hace toolCall escalateToHuman | conversation pasa a ESCALATED, notification creada |
| 12 | LLM falla | mock tira error | envía ERROR_FALLBACK_MESSAGE, log con errorMessage |
| 13 | Feature flag OFF | WHATSAPP_CHATBOT_ENABLED=false | persiste mensaje pero NO llama al LLM ni envía respuesta |
| 14 | Costo se calcula | cualquier procesamiento | log.costEstimateUsd > 0 |
| 15 | Tiempo de respuesta se mide | inbound + outbound | log.responseSeconds presente |
| 16 | takeOver desde admin | POST /conversations/:id/take-over | status=ESCALATED |
| 17 | returnToBot desde admin | POST /return-to-bot | status=ACTIVE |
| 18 | Cliente externo NO puede invocar tools internas | mock LLM intenta getSalesInPeriod | tool no existe en CLIENT_FACING_TOOLS, LLM no puede llamarla |

**Mocks necesarios**:
- Mock de `WhatsAppApiClient` (no llamar a Meta real)
- Mock de `LlmChatProvider` (reusar mock del Feature 2)

---

## Frontend — Panel del Admin

### 1. API Helpers

**Archivo**: `src/helpers/apis/whatsapp/whatsapp-api.ts`

```typescript
// listWhatsappConversations(filters) → GET /api/whatsapp/conversations
// getWhatsappMessages(conversationId) → GET /api/whatsapp/conversations/:id/messages
// sendWhatsappMessage(to, message) → POST /api/whatsapp/send
// takeOverConversation(id) → POST /api/whatsapp/conversations/:id/take-over
// returnConversationToBot(id) → POST /api/whatsapp/conversations/:id/return-to-bot
```

### 2. Interfaces

```typescript
// WhatsAppConversation { id, phoneNumber, contactName, status, lastMessageAt, ... }
// WhatsAppMessage { id, direction, senderType, content, timestamp }
```

### 3. Componentes

**Estructura**:
```
src/components/whatsapp/
├── ConversationList.tsx       ← Sidebar con lista de conversaciones
├── ConversationItem.tsx       ← Item individual con preview
├── MessageThread.tsx          ← Panel derecho con historial
├── MessageBubble.tsx          ← Burbuja de mensaje (estilo WhatsApp)
├── ManualReplyInput.tsx       ← Input para que el admin responda manualmente
├── ConversationActions.tsx    ← Botones takeOver/returnToBot/close
└── useWhatsappInbox.ts        ← Hook con polling de conversaciones
```

### 4. Página `/dashboard/whatsapp`

**Layout**:
```
┌────────────────────────────────────────────────────────────┐
│  Cocos > WhatsApp Inbox             [Filtros: ▼]           │
├──────────────────┬─────────────────────────────────────────┤
│ Conversaciones   │  Juan Pérez +51999...     [Tomar ctrl] │
│                  │  ────────────────────────────────────── │
│ ● Juan Pérez     │  [10:30] Hola, tienes filtro hilux?    │
│   "Hola..." 2m   │                                         │
│                  │       [10:30] ¡Hola! 👋 Sí, tenemos:   │
│ ● María (esc)    │              - Filtro Bosch S/ 28      │
│   "necesito.." 1h│              - Filtro Mahle S/ 32      │
│                  │                                         │
│ ○ Carlos         │  [10:31] cuanto el cambio de aceite?  │
│   "perfecto..."  │                                         │
│                  │  ┌─────────────────────────────┐        │
│                  │  │ Escribir mensaje...    [→]  │        │
│                  │  └─────────────────────────────┘        │
└──────────────────┴─────────────────────────────────────────┘
```

### 5. Hook: `useWhatsappInbox`

**Estado**:
```
- conversations: WhatsAppConversation[]
- selectedConversationId: string | null
- messages: WhatsAppMessage[]
- isLoading: boolean
```

**Polling**: cada 15 segundos refresca la lista de conversaciones (o usar SSE/WebSockets en futuro)

### 6. Integración con Notificaciones (Feature 9)

- Cuando una conversación se escala (`WHATSAPP_ESCALATED`), aparece una notificación en el navbar (campanita)
- Click en la notificación → navega a `/dashboard/whatsapp?conversationId=...`

---

## Manejo de Errores

### Backend

| Error | HTTP | Comportamiento |
|-------|------|----------------|
| Webhook con HMAC inválido | 403 | NO procesar |
| LLM falla | 200 (ACK rápido) | Internamente: log + envía ERROR_FALLBACK_MESSAGE |
| WhatsApp API rechaza el envío | — | Log error, NO reintentar (puede ser número inválido) |
| Tool execution falla | — | El LLM recibe el error, intenta otra estrategia |
| Conversation no encontrada en take-over | 404 | Mensaje claro |
| Feature flag OFF | — | Persiste mensaje, no responde, NO error |

### Frontend (panel admin)

| Error | Manejo |
|-------|--------|
| API caída | Toast + retry automático |
| Conversación seleccionada eliminada | Volver a la lista |
| Envío manual falla | Toast con error específico |

---

## Orden de Implementación

```
1. Trámites paralelos (empezar día 1)
   ├── Crear cuenta Meta Business Suite
   ├── Iniciar verificación del negocio (RUC, etc.)
   └── Mientras: usar Twilio Sandbox para desarrollo

2. Backend — Infraestructura
   ├── Migraciones (3 tablas)
   ├── Variables de entorno
   ├── Configurar rawBody en main.ts
   ├── WhatsAppApiClient (cliente HTTP + HMAC verifier)
   └── Tools client-facing

3. Backend — Webhook
   ├── Controller con GET (verify) y POST (receive) endpoints
   ├── HMAC validation
   ├── Async processing wrapper
   └── Tests del controller

4. Backend — Bot Service
   ├── handleInboundMessage / processSingleMessage
   ├── Manejo de conversation states (NEW/ACTIVE/ESCALATED)
   ├── Procesamiento con LLM (reusa Feature 2)
   ├── escalateToHuman + integración con notificaciones
   ├── Mensajes estáticos (disclaimer, error, etc.)
   └── Tests con mocks

5. Backend — Endpoints admin
   ├── List conversations
   ├── Get messages
   ├── Send manual message
   ├── Take over / return to bot
   └── Tests

6. Frontend — Panel admin
   ├── API helpers
   ├── Interfaces
   ├── ConversationList
   ├── MessageThread
   ├── ManualReplyInput
   ├── ConversationActions
   ├── useWhatsappInbox hook con polling
   ├── Página /dashboard/whatsapp
   └── Integración con notificaciones (badge en navbar)

7. Despliegue + verificación Meta
   ├── Backend con HTTPS público
   ├── Configurar webhook URL en Meta Developer Console
   ├── Verificación inicial del webhook (debe pasar el GET)
   └── Pruebas end-to-end con número real
```

---

## Notas Técnicas

- **Migraciones requeridas**: 3 tablas (conversation, message, log)
- **Reusa Feature 2**: el `LlmChatProvider`, las tools y el sistema de function calling vienen del Feature 2. Esto simplifica enormemente la implementación de Feature 3
- **HTTPS público obligatorio**: Meta no acepta webhooks HTTP. Necesitamos un dominio con SSL válido. Si el backend está en local durante desarrollo, usar **ngrok** o similar
- **Costo estimado mensual**: depende del volumen
  - 1000 conversaciones gratis/mes (categoría servicio)
  - LLM (Gemini Flash): ~$2-5 USD/mes para 100 conversaciones/día
  - Total: < $5 USD/mes en fase experimental
- **Plan B (Twilio)**: si Meta rechaza la verificación, usar Twilio WhatsApp Sandbox. Cambia sólo `WhatsAppApiClient` (otra implementación de la misma interface). Sandbox de Twilio requiere que el cliente envíe primero un código de opt-in, lo cual limita la experiencia, pero alcanza para fase experimental
- **Idempotencia**: Meta puede reintentar webhooks. La validación por `metaMessageId` evita procesar duplicados

---

## Métricas para la Tesis

| Indicador | Query SQL aprox. |
|-----------|------------------|
| Tiempo promedio de respuesta del bot | `AVG(responseSeconds) FROM whatsapp_log WHERE escalated = false` |
| % de consultas resueltas sin humano | `COUNT(*) FILTER (WHERE escalated = false) / COUNT(*)::float * 100 FROM whatsapp_log` |
| Conversaciones por día | `SELECT DATE(firstMessageAt), COUNT(DISTINCT id) FROM whatsapp_conversation GROUP BY 1` |
| Distribución de consultas por horario | `SELECT EXTRACT(HOUR FROM timestamp), COUNT(*) FROM whatsapp_message WHERE direction='INBOUND' GROUP BY 1` |
| Top tools usadas | `SELECT unnest(toolsUsed), COUNT(*) FROM whatsapp_log GROUP BY 1 ORDER BY 2 DESC` |
| Satisfacción promedio | `AVG(feedbackRating) FROM whatsapp_conversation WHERE feedbackRating IS NOT NULL` |
| Costo total acumulado | `SUM(costEstimateUsd) FROM whatsapp_log` |

---

## Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| Meta rechaza la verificación del negocio | Media | **CRÍTICO** | Empezar trámite día 1. Plan B: Twilio Sandbox. Tener todos los documentos digitalizados |
| Webhook no responde a tiempo (>5s) y Meta reintenta | Media | Medio | Procesamiento async + ACK inmediato. Idempotencia por metaMessageId |
| El bot inventa precios o información (alucinación) | Media | Alto | System prompt estricto + uso obligatorio de tools + auditoría manual |
| Cliente cree que habla con humano y se enoja | Alta | Medio | Disclaimer explícito en primer mensaje. Bot se identifica como virtual |
| Costo del LLM se dispara con volumen | Baja | Medio | Logging de tokens + alerta si supera umbral mensual |
| Cliente envía datos sensibles (DNI, tarjeta) por error | Baja | Alto | Detectar patrones (regex) y NO loggear ni pasar al LLM. Escalar a humano |
| Mensajes del cliente en quechua/inglés | Media | Bajo | El LLM detecta y responde "sólo entiendo español". Escalar |
| Backend con HTTPS expirado | Baja | Alto | Cert auto-renovable (Let's Encrypt) + monitoreo de expiración |
| Privacidad: número de teléfono = dato personal | Alta | Alto | Disclaimer explícito + comando "BORRAR MIS DATOS" + cumplir Ley 29733 (Perú) |
