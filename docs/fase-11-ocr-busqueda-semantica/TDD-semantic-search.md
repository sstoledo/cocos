# TDD — Búsqueda Semántica + Chatbot Interno para Empleados

## Arquitectura

```
Frontend                              Backend                            Servicios IA
┌─────────────────────────┐          ┌──────────────────────────┐       ┌──────────────┐
│ Toggle "semántica"      │          │ GET /product/search      │       │              │
│ Input + autocomplete    │─────────▶│   ?q=...&mode=semantic   │       │ Embeddings   │
│ Tracking de clicks      │          │                          │──────▶│ API          │
└─────────────────────────┘          │ ProductSearchService     │       │ (text-       │
                                     │  ├─ generateEmbedding(q) │       │  embedding-  │
                                     │  ├─ pgvector cosine sim  │◀──────│  3-small)    │
                                     │  └─ log search           │       │              │
                                     │                          │       └──────────────┘
                                     │                          │
┌─────────────────────────┐          │ POST /chatbot/internal/  │       ┌──────────────┐
│ ChatbotPanel (drawer)   │          │      ask                 │       │              │
│ ChatInput               │─────────▶│                          │       │ LLM API      │
│ ChatMessage[]           │          │ ChatbotInternalService   │──────▶│ (Gemini 1.5  │
│ Persist sessionId       │          │  ├─ load history         │       │  Flash)      │
│   in localStorage       │          │  ├─ build prompt         │       │              │
└─────────────────────────┘          │  ├─ call LLM with tools  │◀──────│ function     │
                                     │  ├─ execute tools (DB)   │       │ calling      │
                                     │  ├─ second LLM call      │       │              │
                                     │  └─ log + return         │       └──────────────┘
                                     └──────────────────────────┘
                                              │
                                     ┌──────────────────────┐
                                     │ PostgreSQL           │
                                     │  - product           │
                                     │  - product_embeddings│ ← pgvector
                                     │  - search_log        │
                                     │  - chatbot_session   │
                                     │  - chatbot_log       │
                                     └──────────────────────┘
```

**Decisión clave 1**: Usamos **pgvector** en PostgreSQL en lugar de un motor vectorial separado (Pinecone, Qdrant, Weaviate). Razón:
- Ya tenemos PostgreSQL en el stack
- Volumen pequeño (1000-5000 productos): pgvector rinde perfectamente
- Cero infraestructura adicional
- Backups y migraciones unificados

**Decisión clave 2**: El chatbot usa **function calling** del LLM en lugar de generar SQL crudo. Razón:
- Seguridad: el LLM nunca ejecuta SQL arbitrario, sólo invoca funciones predefinidas
- Cada función tiene validaciones, permisos y queries optimizadas
- Más predecible y testeable

**Decisión clave 3**: La búsqueda semántica **degrada a búsqueda exacta** si la API de embeddings falla. Razón:
- Resilencia: el negocio no se frena si falla un servicio externo
- Transparente para el usuario (con un toast informativo)

---

## Backend — Búsqueda Semántica

### 1. Habilitar pgvector

**Migración**: `xxxx-enable-pgvector.ts`

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

**Docker**: actualizar `docker-compose.yml` para usar imagen `pgvector/pgvector:pg15`.

### 2. Entidad nueva: `ProductEmbedding`

**Archivo**: `src/product/entities/product-embedding.entity.ts`

```typescript
// Tabla: product_embedding
// Campos:
//   id: UUID (PK)
//   productId: UUID (FK → product, ON DELETE CASCADE, UNIQUE)
//   embedding: vector(1536)   ← pgvector type, dimensiones según modelo
//   sourceText: text          ← el texto original que se embedeó (debug + reindex)
//   modelVersion: string      ← ej: "openai-text-embedding-3-small"
//   createdAt: timestamp
//   updatedAt: timestamp
```

**Migración**:
```sql
CREATE TABLE product_embedding (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  product_id UUID UNIQUE REFERENCES product(id) ON DELETE CASCADE,
  embedding vector(1536),
  source_text TEXT,
  model_version VARCHAR(100),
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX product_embedding_idx
  ON product_embedding
  USING ivfflat (embedding vector_cosine_ops)
  WITH (lists = 100);
```

**Nota**: el índice `ivfflat` con `vector_cosine_ops` permite búsquedas eficientes por similitud coseno. Para 1000-5000 productos, `lists=100` es suficiente.

### 3. Entidad nueva: `SearchLog`

**Archivo**: `src/search/entities/search-log.entity.ts`

```typescript
// Tabla: search_log
// Campos:
//   id: UUID
//   userId: UUID (FK)
//   query: text
//   mode: enum('exact', 'semantic')
//   resultsCount: int
//   selectedProductId: UUID (nullable, se llena con /search/click)
//   selectedRank: int (nullable, posición del resultado clickeado, 0-indexed)
//   timeStart: timestamp (request received)
//   timeClick: timestamp (nullable, set on /search/click)
//   embeddingTokens: int (nullable, sólo modo semantic)
//   createdAt: timestamp
```

### 4. Interface `EmbeddingProvider`

**Archivo**: `src/embeddings/embedding-provider.interface.ts`

```typescript
// interface EmbeddingProvider
//   embed(text: string): Promise<EmbeddingResult>
//   embedBatch(texts: string[]): Promise<EmbeddingResult[]>
//
// EmbeddingResult
//   vector: number[]
//   tokens: number
//   modelVersion: string
```

### 5. Implementación: `OpenAiEmbeddingProvider`

**Archivo**: `src/embeddings/providers/openai-embedding.provider.ts`

**Librería**: `openai` (oficial)

```
class OpenAiEmbeddingProvider implements EmbeddingProvider {
  constructor(apiKey: string)
    this.client = new OpenAI({ apiKey })
    this.model = 'text-embedding-3-small'

  async embed(text: string): Promise<EmbeddingResult> {
    const response = await this.client.embeddings.create({
      model: this.model,
      input: text,
    })
    return {
      vector: response.data[0].embedding,
      tokens: response.usage.total_tokens,
      modelVersion: 'openai-text-embedding-3-small',
    }
  }

  async embedBatch(texts: string[]): Promise<EmbeddingResult[]> {
    // OpenAI permite hasta 2048 inputs por call
    const response = await this.client.embeddings.create({
      model: this.model,
      input: texts,
    })
    // ... mapear cada embedding
  }
}
```

### 6. Servicio: `ProductEmbeddingService`

**Archivo**: `src/product/product-embedding.service.ts`

**Inyectar**: `EmbeddingProvider`, `ProductRepository`, `ProductEmbeddingRepository`

**Métodos**:

```
async generateForProduct(productId: string): Promise<void>
  1. Cargar producto con: name, description, code, category.name, presentacion.name
  2. Construir sourceText:
     "Código: ${code}. Nombre: ${name}. ${description}.
      Categoría: ${categoryName}. Presentación: ${presentacionName}."
  3. Llamar a embeddingProvider.embed(sourceText)
  4. UPSERT en product_embedding: { productId, embedding, sourceText, modelVersion }

async generateForAllProducts(): Promise<{ count, errors }>
  1. SELECT id FROM product WHERE isActive = true
  2. Para cada chunk de 100: llamar embedBatch
  3. UPSERT cada uno
  4. Retornar resumen

async deleteForProduct(productId: string): Promise<void>
  → DELETE FROM product_embedding WHERE productId = ?
```

**Hook en `ProductService`**:
- `create()` → llamar a `embeddingService.generateForProduct(newProduct.id)` (async, no bloquea)
- `update()` → si cambian name/description/category/presentacion, regenerar embedding
- `remove()` → llamar a `embeddingService.deleteForProduct(id)`

### 7. Servicio: `ProductSearchService`

**Archivo**: `src/product/product-search.service.ts`

**Inyectar**: `EmbeddingProvider`, `ProductRepository`, `SearchLogRepository`

**Método**:

```
async search(query: string, mode: 'exact' | 'semantic', limit: number, userId: string)

  const timeStart = now()

  if (mode === 'exact' || !semanticSearchEnabled):
    results = await this.productRepo.find({
      where: [{ name: ILike(`%${query}%`) }, { code: ILike(`%${query}%`) }],
      take: limit,
    })
    embeddingTokens = null

  else (semantic):
    try:
      const { vector, tokens } = await embeddingProvider.embed(query)
      embeddingTokens = tokens
      // Query con pgvector
      results = await this.productRepo.query(
        `SELECT p.*, 1 - (pe.embedding <=> $1) AS relevance_score
         FROM product p
         JOIN product_embedding pe ON pe.product_id = p.id
         WHERE p.is_active = true
         ORDER BY pe.embedding <=> $1
         LIMIT $2`,
        [vector, limit]
      )
    catch e:
      // Degradación: caer a modo exact
      logger.warn('Embedding API failed, fallback to exact')
      return this.search(query, 'exact', limit, userId)

  // Enriquecer con stock
  for r in results: r.stock = await getStock(r.code)

  // Log
  const log = await searchLogRepo.save({
    userId,
    query,
    mode: actualMode,
    resultsCount: results.length,
    timeStart,
    embeddingTokens,
  })

  return { results, searchLogId: log.id }
```

**Operador `<=>` de pgvector**: distancia coseno. `1 - distancia = similitud`. Más bajo = más similar.

### 8. Endpoint de tracking de clicks

```
@Post('search/click')
async trackClick(@Body() dto: TrackClickDto, @GetUser() user: User)
  → searchLogRepo.update(dto.searchLogId, {
      selectedProductId: dto.productId,
      selectedRank: dto.rank,
      timeClick: now(),
    })
```

### 9. Endpoint de re-índice

```
@Post('admin/embeddings/reindex')
@Auth(ValidRoles.admin)
async reindex()
  → return this.productEmbeddingService.generateForAllProducts()
```

### 10. Tests backend (e2e conceptuales)

| # | Caso | Setup | Expected |
|---|------|-------|----------|
| 1 | Búsqueda exacta funciona | mode=exact, query='filtro' | ILIKE matching |
| 2 | Búsqueda semántica con producto similar | DB tiene "Filtro Toyota 1.5", query "filtro Hilux" | resultado top 1 = Filtro Toyota |
| 3 | Búsqueda semántica con feature flag OFF | SEMANTIC_SEARCH_ENABLED=false, mode=semantic | mode pasa a 'exact' silenciosamente |
| 4 | Embedding API falla | mock embedProvider tira error | fallback a exact, log con mode='exact' |
| 5 | SearchLog se crea por cada búsqueda | cualquier search | log persistido con timeStart |
| 6 | Tracking de click actualiza log | POST /search/click | log.selectedProductId actualizado |
| 7 | Crear producto dispara embedding | POST /product | hook genera embedding async |
| 8 | Update de producto regenera embedding | PATCH /product/:id con nuevo nombre | embedding actualizado |
| 9 | Reindex masivo | 100 productos sin embedding | 100 embeddings creados |

---

## Backend — Chatbot Interno

### 1. Entidades nuevas

#### `ChatbotSession`

```typescript
// Tabla: chatbot_session
// Campos:
//   id: UUID
//   userId: UUID (FK)
//   createdAt: timestamp
//   lastActivityAt: timestamp
//   isActive: boolean
```

#### `ChatbotMessage`

```typescript
// Tabla: chatbot_message
// Campos:
//   id: UUID
//   sessionId: UUID (FK)
//   role: enum('user', 'assistant', 'tool')
//   content: text
//   toolCalls: jsonb (nullable, function calls del LLM)
//   toolResults: jsonb (nullable, resultados de las tools)
//   tokensInput: int (nullable)
//   tokensOutput: int (nullable)
//   createdAt: timestamp
```

#### `ChatbotLog`

```typescript
// Tabla: chatbot_log
// Campos:
//   id: UUID
//   sessionId: UUID
//   userId: UUID
//   question: text
//   answer: text
//   toolsUsed: text[] (array de nombres de funciones)
//   intent: string (nullable, clasificación opcional)
//   tokensInputTotal: int
//   tokensOutputTotal: int
//   costEstimateUsd: decimal(10,5)
//   timeRequest: timestamp
//   timeResponse: timestamp
//   feedbackRating: int (nullable, 1-5)
//   feedbackComment: text (nullable)
//   success: boolean
//   errorMessage: text (nullable)
```

### 2. Interface `LlmChatProvider`

**Archivo**: `src/chatbot/providers/llm-chat-provider.interface.ts`

```typescript
// interface LlmChatProvider
//   chat(messages: ChatMessage[], tools: ToolDefinition[]): Promise<ChatResponse>
//
// ChatMessage = { role, content, toolCalls?, toolResults? }
// ToolDefinition = { name, description, parameters: JSON Schema }
// ChatResponse = { content?, toolCalls?, tokensInput, tokensOutput }
```

### 3. Implementación: `GeminiChatProvider`

**Archivo**: `src/chatbot/providers/gemini-chat.provider.ts`

Reusa `@google/generative-ai` (ya instalado por el feature de OCR). Usa modo function calling de Gemini.

### 4. Tools (funciones disponibles para el LLM)

**Archivo**: `src/chatbot/tools/internal-tools.ts`

Cada tool es una función pura que recibe parámetros tipados y devuelve datos. El LLM las invoca por nombre.

```typescript
// Tools v1:

// 1. getProductStock
//    description: "Obtiene el stock disponible de un producto por nombre o código"
//    params: { query: string }
//    returns: { name, code, stock, lots: [{lotId, quantity, dateEntry}] }

// 2. searchProducts
//    description: "Busca productos por nombre, código o descripción"
//    params: { query: string, limit?: number }
//    returns: ProductInfo[]

// 3. getLowStockProducts
//    description: "Lista productos con stock por debajo del umbral"
//    params: { threshold?: number }
//    returns: ProductInfo[]

// 4. getSalesInPeriod
//    description: "Obtiene total de ventas en un período"
//    params: { from: 'YYYY-MM-DD', to: 'YYYY-MM-DD' }
//    returns: { totalAmount, salesCount, topProducts: [...] }

// 5. getTopSellingProducts
//    description: "Top N productos más vendidos en un período"
//    params: { from, to, limit?: number }
//    returns: ProductInfo[]

// 6. getClientInfo
//    description: "Información de un cliente por nombre"
//    params: { query: string }
//    returns: { name, totalPurchases, lastPurchaseDate, ... }

// 7. getInactiveClients
//    description: "Clientes que no compraron en los últimos N días"
//    params: { days: number }
//    returns: ClientInfo[]

// 8. getProductsByProvider
//    description: "Productos de un proveedor"
//    params: { providerName: string }
//    returns: ProductInfo[]

// 9. getCurrentDate
//    description: "Fecha actual del sistema (útil para el LLM cuando interpreta 'hoy', 'esta semana')"
//    params: {}
//    returns: { iso: string, dayOfWeek: string }
```

**Cada tool tiene un handler en el backend que ejecuta la query y devuelve el resultado.** El LLM nunca ejecuta SQL.

### 5. Servicio: `ChatbotInternalService`

**Archivo**: `src/chatbot/chatbot-internal.service.ts`

**Inyectar**: `LlmChatProvider`, repositorios de session/message/log, todos los servicios necesarios para las tools

**Método principal**:

```
async ask(question: string, sessionId: string | null, userId: string)

  const timeRequest = now()

  // 1. Cargar o crear sesión
  const session = sessionId
    ? await loadSession(sessionId, userId)
    : await createSession(userId)

  // 2. Cargar últimos N mensajes del historial
  const history = await loadMessages(session.id, limit=10)

  // 3. Guardar el mensaje del usuario
  await saveMessage(session.id, 'user', question)

  // 4. Construir mensajes para el LLM
  const messages = [
    { role: 'system', content: SYSTEM_PROMPT },
    ...history,
    { role: 'user', content: question }
  ]

  // 5. Primera llamada al LLM con tools disponibles
  let response = await llmProvider.chat(messages, AVAILABLE_TOOLS)

  let tokensInputTotal = response.tokensInput
  let tokensOutputTotal = response.tokensOutput
  const toolsUsed: string[] = []

  // 6. Loop de function calling (max 5 iteraciones para evitar bucles)
  let iteration = 0
  while (response.toolCalls && response.toolCalls.length > 0 && iteration < 5) {
    iteration++

    // Ejecutar cada tool call
    const toolResults = []
    for (const toolCall of response.toolCalls) {
      toolsUsed.push(toolCall.name)
      const result = await this.executeToolByName(toolCall.name, toolCall.args)
      toolResults.push({ name: toolCall.name, result })
    }

    // Guardar los tool calls + results en el historial
    await saveMessage(session.id, 'assistant', '', { toolCalls: response.toolCalls })
    await saveMessage(session.id, 'tool', '', { toolResults })

    // Agregar al messages y volver a llamar al LLM
    messages.push({ role: 'assistant', toolCalls: response.toolCalls })
    messages.push({ role: 'tool', toolResults })

    response = await llmProvider.chat(messages, AVAILABLE_TOOLS)
    tokensInputTotal += response.tokensInput
    tokensOutputTotal += response.tokensOutput
  }

  // 7. Guardar la respuesta final
  await saveMessage(session.id, 'assistant', response.content)

  const timeResponse = now()

  // 8. Crear ChatbotLog
  const log = await chatbotLogRepo.save({
    sessionId: session.id,
    userId,
    question,
    answer: response.content,
    toolsUsed,
    tokensInputTotal,
    tokensOutputTotal,
    costEstimateUsd: calculateCost(tokensInputTotal, tokensOutputTotal),
    timeRequest,
    timeResponse,
    success: true,
  })

  // 9. Update session.lastActivityAt
  await sessionRepo.update(session.id, { lastActivityAt: now() })

  return {
    sessionId: session.id,
    answer: response.content,
    toolsUsed,
    logId: log.id,
  }
```

### 6. System Prompt del chatbot

**Archivo**: `src/chatbot/prompts/internal-system.prompt.ts`

```
const SYSTEM_PROMPT = `
Eres el asistente interno de Cocos, un centro automotriz en Huacho, Perú.
Tu rol es ayudar a los empleados y al dueño a consultar información del
negocio: stock, ventas, clientes y productos.

Reglas:
- Respondes SIEMPRE en español neutro, claro y conciso.
- Sólo das información que obtuviste mediante las funciones (tools) disponibles.
  NUNCA inventes datos.
- Si no podés responder con las herramientas disponibles, decilo claramente.
- Cuando uses datos numéricos (montos, cantidades, fechas), usá el formato
  local peruano (S/ para soles, dd/mm/yyyy para fechas).
- No tenés permiso para modificar, crear ni eliminar datos. Sólo lectura.
- Si te preguntan algo que requeriría modificar datos, explicá amablemente que
  no tenés ese permiso.
- Cuando interpretes referencias temporales como "hoy", "esta semana", "el mes
  pasado", primero llamá a getCurrentDate() para conocer la fecha actual del
  sistema.
- Mantenete dentro del contexto del centro automotriz Cocos. No respondas
  preguntas fuera de ese ámbito.
`
```

### 7. Endpoint del chatbot

```
@Controller('chatbot/internal')
@Auth()
export class ChatbotInternalController {

  @Post('ask')
  ask(@Body() dto: AskDto, @GetUser() user: User) {
    return this.chatbotService.ask(dto.question, dto.sessionId, user.id)
  }

  @Get('sessions/:id')
  getSession(@Param('id') id: string, @GetUser() user: User) {
    return this.chatbotService.getSession(id, user.id)
  }

  @Post('feedback')
  feedback(@Body() dto: FeedbackDto, @GetUser() user: User) {
    return this.chatbotService.saveFeedback(dto, user.id)
  }
}
```

### 8. Tests backend (e2e conceptuales)

| # | Caso | Setup | Expected |
|---|------|-------|----------|
| 1 | Pregunta simple sin tools | Mock LLM responde sin toolCalls | answer presente, toolsUsed: [] |
| 2 | Pregunta requiere getProductStock | Mock LLM hace toolCall → backend ejecuta → mock LLM responde con datos | answer contiene el stock, toolsUsed incluye getProductStock |
| 3 | Pregunta requiere múltiples tools | Mock LLM hace varias iteraciones | toolsUsed con todas las tools, max 5 iteraciones |
| 4 | Sesión nueva | sessionId null | crea session, retorna sessionId |
| 5 | Sesión existente | sessionId válido | carga historial, agrega mensaje |
| 6 | Sesión de otro usuario | sessionId de otro user | 403 |
| 7 | Tool falla | Mock tool tira error | log success=false, mensaje genérico al cliente |
| 8 | Feedback se guarda | POST /feedback | log.feedbackRating actualizado |
| 9 | Costo se calcula | cualquier ask | log.costEstimateUsd > 0 |
| 10 | Feature flag OFF | SEMANTIC_SEARCH_ENABLED=false | endpoint devuelve 404 |

---

## Frontend

### 1. API Helpers

**Archivo**: `src/helpers/apis/search/search-api.ts`

```typescript
// searchProducts(query, mode, limit) → GET /api/product/search
// trackSearchClick(searchLogId, productId, rank) → POST /api/product/search/click
```

**Archivo**: `src/helpers/apis/chatbot/chatbot-api.ts`

```typescript
// askChatbot(question, sessionId) → POST /api/chatbot/internal/ask
// getChatbotSession(sessionId) → GET /api/chatbot/internal/sessions/:id
// sendChatbotFeedback(logId, rating, comment?) → POST /api/chatbot/internal/feedback
```

### 2. Interfaces

```typescript
// SearchResult { id, code, name, price, stock, relevanceScore }
// SearchResponse { results: SearchResult[], searchLogId: string }
// ChatMessage { role: 'user' | 'assistant', content, toolsUsed?, logId? }
// ChatbotResponse { sessionId, answer, toolsUsed, logId }
```

### 3. Componentes — Búsqueda Semántica

**Modificar**: el input de búsqueda existente en `/dashboard/productos`

- Agregar un toggle visual: "🔍 Búsqueda inteligente"
- Cuando está ON, las búsquedas usan `mode=semantic`
- Cuando un usuario clickea un resultado, se llama a `trackSearchClick(logId, productId, rank)`

**Component nuevo**: `SmartSearchInput.tsx`
- Encapsula el input + toggle + tracking
- Reusable en `/productos` y en el carrito de proforma
- Props: `onSelect: (product) => void`, `mode?: 'exact' | 'semantic'`

### 4. Componentes — Chatbot

**Estructura**:
```
src/components/chatbot-internal/
├── ChatbotFloatingButton.tsx    ← FAB en esquina inferior derecha
├── ChatbotPanel.tsx             ← Drawer lateral o modal
├── ChatHeader.tsx               ← Título + botón cerrar + nueva conversación
├── ChatMessageList.tsx          ← Lista de mensajes con auto-scroll
├── ChatMessage.tsx              ← Burbuja individual (user/assistant)
├── ChatInput.tsx                ← Input + botón enviar + loader
├── ChatFeedback.tsx             ← Estrellas para calificar respuesta
└── useChatbot.ts                ← Hook principal
```

### 5. Hook: `useChatbot`

**Estado**:
```
- isOpen: boolean
- sessionId: string | null  ← persistido en localStorage
- messages: ChatMessage[]
- isLoading: boolean
- error: string | null
```

**Acciones**:
```
- toggleOpen()
- sendMessage(text):
    1. Agregar mensaje de user al state
    2. Llamar askChatbot()
    3. Agregar mensaje de assistant con la respuesta
    4. Actualizar sessionId si era null
- newConversation():
    1. Limpiar messages
    2. Limpiar sessionId
    3. Limpiar localStorage
- sendFeedback(logId, rating, comment):
    → llamar sendChatbotFeedback()
```

### 6. Persistencia del sessionId

```typescript
// useEffect inicial:
//   const stored = localStorage.getItem('cocos-chatbot-session')
//   if (stored) setSessionId(stored)
//
// Cuando sessionId cambia:
//   if (sessionId) localStorage.setItem('cocos-chatbot-session', sessionId)
//   else localStorage.removeItem('cocos-chatbot-session')
```

**TTL**: el backend invalida sesiones inactivas >7 días. El frontend debe manejar el caso de "session no encontrada" (404) limpiando el sessionId local.

### 7. Tracking de tiempos en el frontend

Para los indicadores de la tesis, el frontend captura:
- `tBusquedaInicio`: cuando el usuario empieza a tipear (debounce)
- `tBusquedaResultado`: cuando llega la respuesta del backend
- `tBusquedaClick`: cuando el usuario clickea un resultado (esto se manda al backend con `/search/click`)
- `tCarritoAdd`: cuando el producto se agrega al carrito

Estos tiempos se persisten en `SearchLog` y permiten calcular los indicadores 1, 2 y 3 del PRD.

---

## Manejo de Errores

### Backend

| Error | HTTP | Comportamiento |
|-------|------|----------------|
| Embedding API timeout/down | — | Fallback a búsqueda exacta + log con `mode='exact'` |
| LLM API timeout/down | 504 | Mensaje "El asistente no está disponible temporalmente" |
| Tool execution error | 500 | El LLM recibe el error como tool result, intenta otra estrategia |
| Sesión no existe | 404 | El frontend limpia su sessionId local |
| Sesión de otro usuario | 403 | Mensaje claro |
| Pregunta vacía | 400 | Validación DTO |
| Feature flag OFF | 404 | "Feature no disponible" |

### Frontend

| Error | Manejo |
|-------|--------|
| Embedding API caída → degradación silenciosa | Toast "Búsqueda inteligente no disponible, usando modo clásico" |
| Chatbot timeout | Mensaje en el chat: "El asistente tardó demasiado, intentá de nuevo" |
| Error 5xx en chatbot | Mensaje genérico + botón retry |
| Pérdida de conexión durante respuesta | Reintento automático una vez |

---

## Orden de Implementación

```
1. Infraestructura
   ├── Habilitar pgvector en Docker postgres
   ├── Migración: CREATE EXTENSION vector
   └── Variables de entorno

2. Backend — Búsqueda Semántica
   ├── Entity ProductEmbedding + migración
   ├── Entity SearchLog + migración
   ├── Interface EmbeddingProvider
   ├── OpenAiEmbeddingProvider
   ├── ProductEmbeddingService (generate, generateAll, delete)
   ├── Hooks en ProductService (create/update/delete)
   ├── ProductSearchService (search exact + semantic con fallback)
   ├── Endpoints search + search/click + admin/reindex
   └── Tests con mocks

3. Backend — Chatbot
   ├── Entities ChatbotSession + ChatbotMessage + ChatbotLog + migraciones
   ├── Interface LlmChatProvider
   ├── GeminiChatProvider (function calling)
   ├── Definición de las 9 tools + handlers
   ├── ChatbotInternalService (ask + getSession + saveFeedback)
   ├── Controller con 3 endpoints
   ├── Job de limpieza de sesiones inactivas (cron)
   └── Tests con mocks

4. Frontend — Búsqueda
   ├── API helpers
   ├── Interfaces
   ├── SmartSearchInput component
   ├── Integración en /productos
   └── Integración en carrito de proforma

5. Frontend — Chatbot
   ├── API helpers
   ├── Interfaces
   ├── useChatbot hook
   ├── ChatbotFloatingButton
   ├── ChatbotPanel + sub-componentes
   ├── ChatFeedback
   ├── Persistencia localStorage
   └── Integración en layout del dashboard
```

---

## Notas Técnicas

- **Migraciones requeridas**: 5 (extensión vector, product_embedding, search_log, chatbot_session/message, chatbot_log)
- **Reindex inicial**: tras desplegar la feature, correr `POST /admin/embeddings/reindex` una vez para generar embeddings de todos los productos existentes
- **Costo estimado mensual**:
  - Embeddings: ~$0.02 USD para 1000 productos + ~$0.005 USD por mes en queries
  - Chatbot: ~$1-3 USD/mes asumiendo 30 consultas/día con Gemini 1.5 Flash
- **Cron job**: limpiar `chatbot_session` inactivas >7 días, diario a las 3am
- **Reuso del proveedor de IA**: Gemini ya está integrado por el feature de OCR. Sólo agregamos la capa de function calling

---

## Métricas para la Tesis

| Indicador | Query SQL aprox. |
|-----------|------------------|
| Tiempo promedio de búsqueda + click | `AVG(EXTRACT(EPOCH FROM (timeClick - timeStart))) FROM search_log WHERE timeClick IS NOT NULL` |
| % aciertos al primer intento (modo semantic) | `COUNT(*) FILTER (WHERE selectedRank = 0) / COUNT(*)::float * 100 FROM search_log WHERE mode='semantic'` |
| Tiempo promedio de respuesta del chatbot | `AVG(EXTRACT(EPOCH FROM (timeResponse - timeRequest))) FROM chatbot_log` |
| % de respuestas con feedback positivo (rating >= 4) | `COUNT(*) FILTER (WHERE feedbackRating >= 4) / COUNT(*) FILTER (WHERE feedbackRating IS NOT NULL)::float * 100` |
| Tools más usadas | `SELECT unnest(toolsUsed), COUNT(*) FROM chatbot_log GROUP BY 1 ORDER BY 2 DESC` |
| Costo total acumulado | `SUM(costEstimateUsd) FROM chatbot_log` |

---

## Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| El LLM inventa datos (alucinaciones) | Media | Alto | System prompt estricto + tools con datos reales + auditoría manual periódica |
| Costo del LLM crece con el uso | Baja | Medio | Logging de tokens + alerta si supera umbral mensual |
| pgvector lento con catálogos grandes | Baja | Bajo | Índice ivfflat ya cubre hasta 100k vectores. Si crece, migrar a HNSW |
| Embeddings desactualizados tras edits | Media | Medio | Hook automático en update + endpoint de reindex manual |
| El usuario abusa del chatbot fuera de scope | Media | Bajo | Prompt restringe el dominio + tools acotadas |
| Privacidad: datos sensibles van al LLM | Alta | Alto | NO mandar nombres de clientes en queries. Si una tool devuelve datos de cliente, anonimizar antes de pasar al LLM (open question — definir antes de implementar) |
