# TDD — Chatbot Interno

## 1. Arquitectura

### Diagrama de Componentes

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND                              │
│  ┌─────────────┐    ┌──────────────┐    ┌──────────────┐   │
│  │  Chatbot    │───▶│  useChatbot  │───▶│  chatbot-api │   │
│  │  Floating   │    │    (hook)    │    │   (fetch)    │   │
│  │   Button    │    └──────────────┘    └──────────────┘   │
│  └─────────────┘           │                                 │
│         │                  │                                 │
│         ▼                  ▼                                 │
│  ┌─────────────────────────────────────────────┐             │
│  │           ChatbotPanel (drawer)              │             │
│  │  ┌────────────┐  ┌────────────┐             │             │
│  │  │ ChatInput  │  │ ChatMessage│             │             │
│  │  │  (textarea)│  │   (bubbles)│             │             │
│  │  └────────────┘  └────────────┘             │             │
│  └─────────────────────────────────────────────┘             │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ HTTP
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        BACKEND                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │          ChatbotInternalController                    │   │
│  │  POST /ask  │  GET /sessions/:id  │  POST /feedback │   │
│  └──────────────────────────────────────────────────────┘   │
│                              │                               │
│                              ▼                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │          ChatbotInternalService                       │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │  Session    │  │  Message    │  │    Log      │  │   │
│  │  │  Manager    │  │  Manager    │  │  Manager    │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  │  ┌─────────────────────────────────────────────────┐  │   │
│  │  │           LLM Conversation Loop                  │  │   │
│  │  │  1. Build messages (system + history + user)    │  │   │
│  │  │  2. Call Mistral.complete()                     │  │   │
│  │  │  3. If toolCalls → execute tools → repeat       │  │   │
│  │  │  4. Return final content                        │  │   │
│  │  └─────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────┘   │
│                              │                               │
│                              ▼                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              MistralLlmProvider                       │   │
│  │  fetch("https://api.mistral.ai/v1/chat/completions") │   │
│  └──────────────────────────────────────────────────────┘   │
│                              │                               │
│                              ▼                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │getProduct│  │searchProd│  │getCurrent│  │getSales  │   │
│  │ Stock    │  │ ucts     │  │ Date     │  │ Summary  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│  ┌──────────┐  ┌──────────┐                                │
│  │getClient │  │getTopSell│                                │
│  │ Debt     │  │ ing      │                                │
│  └──────────┘  └──────────┘                                │
└─────────────────────────────────────────────────────────────┘
```

## 2. Entidades

### ChatSession
```typescript
@Entity('chat_sessions')
class ChatSession {
  id: string;          // uuid PK
  userId: string;      // uuid FK → users
  sessionType: string; // 'internal' | 'public'
  contextJson: string; // Contexto adicional
  lastActivityAt: Date;
  createdAt: Date;
  updatedAt: Date;
}
```

### ChatMessage
```typescript
@Entity('chat_messages')
class ChatMessage {
  id: string;          // uuid PK
  sessionId: string;   // uuid FK → chat_sessions
  role: ChatMessageRole; // enum: system, user, assistant, tool
  content: string;
  toolName: string;    // Si es tool call/result
  toolArgs: any;       // Argumentos del tool
  toolResult: any;     // Resultado del tool
  orderIndex: number;  // Orden cronológico
  createdAt: Date;
}
```

### ChatbotLog
```typescript
@Entity('chatbot_logs')
class ChatbotLog {
  id: string;          // uuid PK
  sessionId: string;   // uuid FK → chat_sessions
  userId: string;      // uuid FK → users
  question: string;
  answer: string;
  toolsUsed: string[]; // Nombres de tools
  tokensInputTotal: number;
  tokensOutputTotal: number;
  costEstimateUsd: number;
  timeRequest: Date;
  timeResponse: Date;
  success: boolean;
  errorMessage: string;
  feedbackRating: number;    // 1-5
  feedbackComment: string;
  createdAt: Date;
}
```

## 3. Contrato de API

### POST /api/chatbot/internal/ask
**Body**:
```json
{
  "question": "¿Cuánto stock tengo de ACE-001?",
  "sessionId": "uuid-optional"
}
```

**Response**:
```json
{
  "sessionId": "uuid",
  "answer": "El producto ACE-001 tiene 45 unidades en stock.",
  "toolsUsed": ["getProductStock"],
  "logId": "uuid"
}
```

### GET /api/chatbot/internal/sessions/:id
**Response**:
```json
{
  "id": "uuid",
  "userId": "uuid",
  "sessionType": "internal",
  "messages": [
    { "role": "user", "content": "..." },
    { "role": "assistant", "content": "...", "toolsUsed": [...] }
  ],
  "createdAt": "...",
  "updatedAt": "..."
}
```

### POST /api/chatbot/internal/feedback
**Body**:
```json
{
  "logId": "uuid",
  "rating": 5,
  "comment": "Muy útil!"
}
```

**Response**:
```json
{ "success": true }
```

## 4. Implementación del LLM Provider

### MistralLlmProvider
```typescript
class MistralLlmProvider implements LlmProvider {
  async complete(options: LlmCompletionOptions): Promise<LlmCompletionResult> {
    // 1. Construir body para Mistral API
    const body = {
      model: 'mistral-large-latest',
      messages: options.messages,
      tools: options.tools,
      tool_choice: 'auto',
      temperature: 0.2,
      max_tokens: 2048,
    };

    // 2. fetch a https://api.mistral.ai/v1/chat/completions
    // 3. Parsear respuesta
    // 4. Retornar { content, toolCalls, usage }
  }
}
```

## 5. System Prompt

```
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
```

## 6. Tests Conceptuales

| # | Caso | Setup | Expected |
|---|------|-------|----------|
| 1 | Pregunta sin tools | Mock LLM responde sin toolCalls | answer presente, toolsUsed: [] |
| 2 | Pregunta con 1 tool | Mock LLM hace toolCall → ejecuta → responde | answer con datos, toolsUsed incluye tool |
| 3 | Pregunta con múltiples tools | Mock LLM hace 2 toolCalls | toolsUsed con ambas, max 5 iteraciones |
| 4 | Sesión nueva | sessionId null | crea session, retorna sessionId |
| 5 | Sesión existente | sessionId válido | carga historial, agrega mensaje |
| 6 | Sesión de otro usuario | sessionId de otro user | 403 Forbidden |
| 7 | Tool falla | Mock tool tira error | log success=false, mensaje genérico |
| 8 | Feedback se guarda | POST /feedback | log.feedbackRating actualizado |
| 9 | Costo se calcula | cualquier ask | log.costEstimateUsd > 0 |
| 10 | Feature flag OFF | chatbot-internal=false | endpoint devuelve 404 |

## 7. Frontend — Estructura de Componentes

```
src/components/chatbot/
├── ChatbotFloatingButton.tsx    ← FAB en esquina inferior derecha
├── ChatbotPanel.tsx             ← Drawer lateral
├── ChatMessageItem.tsx          ← Burbuja individual (user/assistant)
├── ChatInput.tsx                ← Input + botón enviar
├── useChatbot.ts                ← Hook principal (estado + API)
```

### Hook useChatbot
- Estado: `messages`, `sessionId`, `isLoading`, `error`
- `sendMessage(question)`:
  1. Agrega mensaje del usuario al estado
  2. Agrega mensaje de carga
  3. Llama a `askChatbot(question, sessionId)`
  4. Reemplaza carga con respuesta real
  5. Guarda sessionId si es nueva
- `clearChat()`: Resetea estado

## 8. Costos

### Mistral Large (aproximado)
- Input: $0.002 / 1K tokens
- Output: $0.006 / 1K tokens

### Ejemplo de consulta
- System prompt: ~500 tokens
- Historial (10 msgs): ~800 tokens
- Respuesta: ~200 tokens
- Total: ~1500 tokens ≈ $0.006 por consulta

### Límite mensual estimado
- 1000 consultas/mes ≈ $6
- 5000 consultas/mes ≈ $30

## 9. Seguridad

- ✅ Solo lectura (tools no modifican datos)
- ✅ Autenticación JWT requerida
- ✅ Usuario solo puede ver sus propias sesiones
- ✅ Feature flag controla acceso por rol
- ✅ Validación de DTOs con class-validator
- ✅ No se expone información sensible (solo datos de negocio)

## 10. Escalabilidad

- Las sesiones se limpian manualmente (no hay TTL automático)
- Para producción: agregar job que archive sesiones antiguas (> 90 días)
- Logs pueden crecer rápido: considerar particionamiento por mes
- Tokens de Mistral: máximo 32K contexto (suficiente para historial corto)
