# Fase 14 — Chatbot Interno

## Resumen Ejecutivo

Asistente de IA integrado en el dashboard del negocio que permite a empleados y dueño consultar información del sistema en lenguaje natural. Usa function calling de Mistral AI para interactuar con la base de datos de forma segura (solo lectura).

**Estado**: ✅ Completada  
**Fecha de implementación**: Abril 2026  
**Dependencias**: Fase 11 (Búsqueda Semántica — ✅)

---

## Qué se construyó

### Backend
- **Módulo LLM** (`src/llm/`): Provider genérico + implementación Mistral con soporte para tool calling
- **Módulo Chatbot** (`src/chatbot/`):
  - 3 entidades: `ChatSession`, `ChatMessage`, `ChatbotLog`
  - 6 tools: stock, búsqueda de productos, fecha actual, resumen de ventas, deuda de cliente, top productos
  - Servicio `ChatbotInternalService` con loop de conversación (max 5 iteraciones)
  - Controller con endpoints: `POST /ask`, `GET /sessions/:id`, `POST /feedback`
  - System prompt en español con reglas de negocio
  - Tracking de costos por consulta (tokens input/output)
  - Feedback con estrellas (1-5) por respuesta

### Frontend
- **Botón flotante** en esquina inferior derecha del dashboard
- **Panel lateral** con animación slide-in desde la derecha
- **Historial de mensajes** con auto-scroll
- **Indicador de tools usados** por respuesta
- **Sugerencias** de preguntas comunes al iniciar
- **Feedback** con estrellas para calificar respuestas
- **Nueva conversación** (limpiar chat)

### Infraestructura
- Feature flag `chatbot-internal` con RBAC
- 2 migraciones: tablas del chatbot + feature flag

---

## Cómo funciona

1. El usuario escribe una pregunta en el panel del chatbot
2. El backend recibe la pregunta y la envía a Mistral AI con el system prompt y las tools disponibles
3. Si Mistral decide usar una tool, el backend la ejecuta y devuelve el resultado
4. Este proceso puede repetirse hasta 5 veces (multi-turn tool calling)
5. La respuesta final se guarda en `ChatMessage` y se loguea en `ChatbotLog`
6. El usuario puede calificar la respuesta con estrellas

---

## Archivos clave

### Backend
| Archivo | Descripción |
|---------|-------------|
| `src/llm/llm.types.ts` | Tipos genéricos del provider LLM |
| `src/llm/mistral-llm.provider.ts` | Implementación Mistral con fetch |
| `src/llm/llm.module.ts` | Módulo LLM |
| `src/chatbot/entities/*.ts` | Entidades Session, Message, Log |
| `src/chatbot/tools/*.ts` | 6 tools de consulta a la BD |
| `src/chatbot/chatbot-internal.service.ts` | Orquestador del chatbot |
| `src/chatbot/chatbot-internal.controller.ts` | Endpoints REST |
| `src/chatbot/chatbot.module.ts` | Módulo Chatbot |

### Frontend
| Archivo | Descripción |
|---------|-------------|
| `src/helpers/apis/chatbot/chatbot-api.ts` | API helpers |
| `src/components/chatbot/ChatbotFloatingButton.tsx` | Botón flotante |
| `src/components/chatbot/ChatbotPanel.tsx` | Panel principal |
| `src/components/chatbot/ChatMessageItem.tsx` | Burbuja de mensaje |
| `src/components/chatbot/ChatInput.tsx` | Input de texto |
| `src/components/chatbot/useChatbot.ts` | Hook de estado |

### Migraciones
| Archivo | Descripción |
|---------|-------------|
| `20260427020505-CreateChatbotTables.ts` | Tablas session, message, log |
| `20260427020606-AddChatbotInternalFeature.ts` | Feature flag |

---

## Próximos pasos

- **Tests unitarios** para ChatbotInternalService y tools
- **Tool adicional**: `searchProductsSemantic` usando embeddings
- **Contexto enriquecido**: Agregar info de vehículos y servicios
- **Fase 15**: WhatsApp Chatbot (reutiliza tools del chatbot interno)

---

## Valor para la tesis

- ✅ Function calling con LLM (Mistral)
- ✅ Multi-turn conversation con tool execution
- ✅ Cost tracking por consulta
- ✅ Feedback loop para mejorar respuestas
- ✅ Feature flags con RBAC
- ✅ Arquitectura extensible (nuevas tools = nuevo provider)
