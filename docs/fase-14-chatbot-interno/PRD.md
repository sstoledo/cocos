# PRD — Chatbot Interno

## 1. Visión

Asistente de IA para empleados y dueño del centro automotriz Cocos. Permite consultar información del negocio en lenguaje natural sin necesidad de navegar por el sistema.

## 2. Requerimientos Funcionales

### R14.1 — Consulta en lenguaje natural
- El usuario escribe una pregunta libre en español
- El sistema interpreta la intención y consulta la BD si es necesario
- El sistema responde con datos reales, nunca inventa información

### R14.2 — Tools disponibles
| Tool | Descripción | Parámetros |
|------|-------------|------------|
| `getProductStock` | Stock actual de un producto | `productCode` |
| `searchProductsByDescription` | Buscar productos por nombre/desc | `query`, `limit` |
| `getCurrentDate` | Fecha y hora actual (Perú) | — |
| `getSalesSummary` | Resumen de ventas en rango | `startDate`, `endDate` |
| `getClientDebt` | Deuda total de un cliente | `dni` |
| `getTopSellingProducts` | Productos más vendidos | `startDate`, `endDate`, `limit` |

### R14.3 — Multi-turn tool calling
- El LLM puede llamar múltiples tools en secuencia
- Máximo 5 iteraciones por consulta
- Cada resultado de tool se envía de vuelta al LLM

### R14.4 — Sesiones de conversación
- Las conversaciones persisten en la BD
- Cada usuario tiene sus propias sesiones
- Historial de hasta 10 mensajes se mantiene en contexto

### R14.5 — Feedback
- El usuario puede calificar cada respuesta con 1-5 estrellas
- El feedback se asocia al log de la consulta
- Permite análisis posterior de calidad

### R14.6 — Cost tracking
- Se registran tokens de input y output
- Se estima costo en USD por consulta
- Permite monitorear gasto de API

### R14.7 — Feature flag
- El feature se activa/desactiva vía tabla `features`
- Solo usuarios con permiso pueden usar el chatbot
- Decorador `@FeatureFlag('chatbot-internal')` en controller

## 3. Requerimientos No Funcionales

### RNF14.1 — Respuesta < 5 segundos
- La mayoría de consultas simples deben responder en menos de 5s
- Consultas con múltiples tools pueden tomar hasta 10s

### RNF14.2 — Solo lectura
- El chatbot NUNCA modifica datos
- Solo consulta información existente

### RNF14.3 — Límite de contexto
- Máximo 10 mensajes de historial por sesión
- Para evitar exceder tokens del LLM

## 4. Flujo de Usuario

```
1. Usuario clickea botón flotante "Asistente IA"
2. Se abre panel lateral con chat
3. Usuario escribe: "¿Cuánto stock tengo de aceite Mobil?"
4. Backend recibe pregunta → envía a Mistral
5. Mistral decide llamar a getProductStock("ACE-001")
6. Backend ejecuta tool → devuelve resultado
7. Mistral genera respuesta en lenguaje natural
8. Usuario recibe: "El producto ACE-001 (Aceite Mobil 10W-30) tiene 45 unidades en stock."
9. Usuario puede calificar con estrellas
```

## 5. Mockups / UI

### Botón flotante
- Esquina inferior derecha
- Ícono de chat/bot
- Azul (color primario)

### Panel de chat
- Ancho máximo: 420px
- Altura: 100% del viewport
- Header: título + botón cerrar + botón nueva conversación
- Área de mensajes con scroll
- Input fijo en la parte inferior
- Burbujas: usuario a la derecha (azul), bot a la izquierda (gris)

## 6. Dependencias

- Fase 11 (Búsqueda Semántica) — ✅ Completada
- Mistral API Key configurada en `.env`
- Feature flag RBAC implementado

## 7. Criterios de Aceptación

- [x] Backend compila sin errores
- [x] Frontend build exitoso
- [x] Endpoint `POST /chatbot/internal/ask` responde correctamente
- [x] Tool calling funciona con al menos 3 tools
- [x] Sesiones persisten en la BD
- [x] Feedback se guarda correctamente
- [x] Feature flag controla acceso al endpoint
- [x] UI responsive y accesible
