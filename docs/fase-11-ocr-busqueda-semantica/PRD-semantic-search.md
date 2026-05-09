# PRD — Búsqueda Semántica + Chatbot Interno para Empleados

## Visión General

Reemplazar/complementar la búsqueda exacta del catálogo de productos por una **búsqueda semántica** basada en embeddings vectoriales. El empleado escribe consultas en lenguaje natural ("filtro de aceite para Toyota Hilux 2018") y el sistema encuentra el producto correcto aunque el nombre no coincida exactamente. Adicionalmente, un **chatbot interno** accesible desde el dashboard permite al empleado o al dueño hacer preguntas operativas en lenguaje natural ("¿cuánto stock tengo del aceite Mobil 5W30?", "¿qué clientes me deben dinero?", "¿cuánto vendí esta semana?") y recibir respuestas que el bot extrae consultando la base de datos.

---

## Contexto

- **Producto actual**: La búsqueda de productos en el catálogo es por `ILIKE` sobre `name` y `code`. Si el empleado escribe "filtro Hilux" pero el producto se llama "Filtro de aceite Toyota 1.5", no aparece
- **Pain point #1**: La curva de aprendizaje del personal nuevo es alta. Tienen que memorizar códigos o nombres exactos
- **Pain point #2**: En mostrador, cada segundo cuenta. La búsqueda lenta = clientes esperando = pérdida de venta
- **Pain point #3**: El dueño no entra al dashboard a navegar reportes. Necesita una vía rápida para preguntar al sistema sin clickear 5 menús
- **Usuarios objetivo**:
  - **Búsqueda semántica**: empleados de mostrador
  - **Chatbot interno**: dueño + admins
- **Volumen esperado**:
  - Búsquedas semánticas: 50-200 por día (cada venta + cada consulta de cliente)
  - Consultas al chatbot: 10-30 por día

---

## Justificación para la Tesis

Esta feature corresponde a la **dimensión de "eficiencia en la atención al cliente y consulta operativa interna"** de la variable dependiente.

**Hipótesis**: El uso de búsqueda semántica + chatbot interno reduce significativamente el tiempo para encontrar productos en el catálogo y para responder consultas operativas, comparado con la búsqueda exacta tradicional y la navegación manual de dashboards.

**Diseño pre-experimental**:
- **Pre-test**: Tiempo de los empleados/dueño usando la búsqueda exacta y navegando dashboards manualmente
- **Post-test**: Tiempo usando la búsqueda semántica y el chatbot

---

## Indicadores Medibles

| # | Indicador | Unidad | Cómo se mide |
|---|-----------|--------|--------------|
| 1 | Tiempo promedio para encontrar un producto en el catálogo | segundos | Timestamp inicio búsqueda → timestamp click en resultado |
| 2 | % de aciertos al primer intento | porcentaje | (búsquedas con click en primer resultado / total búsquedas) × 100 |
| 3 | Tiempo de cierre de una línea de venta (desde búsqueda hasta agregar al carrito) | segundos | Timestamp búsqueda → timestamp add-to-cart |
| 4 | Tiempo de respuesta a consultas operativas del dueño | segundos | Timestamp pregunta enviada → timestamp respuesta recibida |
| 5 | % de consultas al chatbot resueltas correctamente | porcentaje | Auditoría manual: respuestas correctas / total consultas |
| 6 | Cantidad de búsquedas que requieren reformulación | conteo | Búsquedas seguidas en <30s sin click en resultado intermedio |

**Logging requerido**:
- Tabla `SearchLog`: cada búsqueda registra `userId`, `query`, `resultsCount`, `selectedResultId`, `selectedResultRank`, `timeStart`, `timeClick`, `searchType` (`exact`/`semantic`)
- Tabla `ChatbotLog`: cada consulta registra `userId`, `question`, `answer`, `intent`, `entitiesUsed`, `timeRequest`, `timeResponse`, `tokensInput`, `tokensOutput`

---

## Flujo del Usuario

### Búsqueda Semántica

**Ubicación**: Reemplaza/complementa el input de búsqueda existente en `/dashboard/productos` y en el carrito de proforma.

1. Empleado escribe en el campo de búsqueda: "filtro de aceite para Hilux 2018"
2. El sistema dispara una búsqueda semántica (debounced 300ms)
3. Aparecen los top 10 productos más relevantes, ordenados por similitud
4. Cada resultado muestra: nombre, código, stock disponible, precio, **score de relevancia**
5. Click en un resultado → lo agrega al carrito (o navega al detalle, según contexto)

**Toggle visible**: 🔘 Búsqueda exacta | 🟢 Búsqueda semántica
- El usuario puede alternar entre los dos modos
- Default según feature flag

### Chatbot Interno

**Ubicación**: Botón flotante en el dashboard (esquina inferior derecha) tipo "Asistente IA". Sólo visible si el feature flag está activo.

1. Empleado/dueño click en el ícono → se abre un panel lateral o un drawer
2. Header: "Asistente Cocos" + botón cerrar
3. Área de chat: mensajes anteriores + input para escribir
4. El usuario escribe: "¿cuánto stock tengo de aceite Mobil 5W30?"
5. El bot responde:
   ```
   Tenés 23 unidades de "Aceite Mobil Super 5W30" en stock,
   distribuidas en 2 lotes. El más viejo es del 12/03/2026.
   ```
6. El usuario puede seguir preguntando: "¿y cuántas vendí este mes?"
7. El bot mantiene contexto de la conversación

**Tipos de consultas que el bot debe poder responder**:
- **Stock**: "¿cuánto stock tengo de X?", "¿qué productos tienen stock bajo?"
- **Ventas**: "¿cuánto vendí hoy/esta semana/este mes?", "¿cuál es mi top 5 de productos vendidos?"
- **Clientes**: "¿cuáles son mis mejores clientes?", "¿qué clientes no compraron en los últimos 3 meses?"
- **Productos**: "¿qué precio tiene X?", "¿quién es el proveedor de Y?"
- **Lotes**: "¿cuándo vence el lote más viejo de Z?" (si manejamos fecha de vencimiento)

**Consultas que el bot NO debe poder hacer (lectura solo)**:
- ❌ Crear, modificar o eliminar registros
- ❌ Acceder a datos sensibles fuera del scope del usuario
- ❌ Ejecutar SQL arbitrario

---

## Requerimientos Funcionales

### Backend — Búsqueda Semántica

**Endpoints nuevos:**

1. `GET /api/product/search`
   - Auth: cualquier rol autenticado
   - Query params: `q` (string, required), `limit` (default 10), `mode` (`exact` | `semantic`, default semantic)
   - Lógica:
     - Si `mode=exact`: ILIKE sobre `name` y `code` (comportamiento actual)
     - Si `mode=semantic`:
       1. Generar embedding del query
       2. Hacer búsqueda vectorial (similitud coseno) sobre `product_embeddings`
       3. Devolver top N productos ordenados por score
   - Logging: registra cada búsqueda en `SearchLog` con `mode`, `query`, `resultsCount`
   - Response:
     ```json
     {
       "results": [
         {
           "id": "uuid",
           "code": "PROD-001",
           "name": "Filtro de aceite Toyota 1.5",
           "price": 25.50,
           "stock": 12,
           "relevanceScore": 0.92
         }
       ],
       "searchLogId": "uuid"
     }
     ```

2. `POST /api/product/search/click`
   - Auth: cualquier rol autenticado
   - Body: `{ searchLogId: string, productId: string, rank: number }`
   - Lógica: actualiza el `SearchLog` con el resultado clickeado y el rank
   - Permite calcular el indicador "% de aciertos al primer intento"

3. `POST /api/admin/embeddings/reindex`
   - Auth: admin only
   - Lógica: regenera todos los embeddings de productos. Se llama:
     - Manualmente desde una pantalla admin
     - Automáticamente cada vez que se crea/edita un producto (vía hook en `ProductService`)

### Backend — Chatbot Interno

**Endpoints nuevos:**

1. `POST /api/chatbot/internal/ask`
   - Auth: cualquier rol autenticado
   - Body:
     ```json
     {
       "question": "¿cuánto stock tengo de aceite Mobil?",
       "sessionId": "uuid-opcional"
     }
     ```
   - Lógica:
     1. Si no viene `sessionId`, crear uno nuevo
     2. Recuperar historial de la sesión (últimos N mensajes)
     3. Enviar al LLM con: prompt sistema + historial + pregunta + lista de "tools/funciones" disponibles
     4. El LLM puede decidir llamar tools (function calling): `getProductStock(name)`, `getSalesInPeriod(from, to)`, etc.
     5. Ejecutar las tools internamente (queries SQL controladas)
     6. Pasar el resultado de las tools de vuelta al LLM para que genere la respuesta en lenguaje natural
     7. Loggear todo en `ChatbotLog`
   - Response:
     ```json
     {
       "sessionId": "uuid",
       "answer": "Tenés 23 unidades de Aceite Mobil Super 5W30...",
       "toolsUsed": ["getProductStock"],
       "logId": "uuid"
     }
     ```

2. `GET /api/chatbot/internal/sessions/:id`
   - Auth: el usuario dueño de la sesión
   - Devuelve el historial de mensajes de la sesión

3. `POST /api/chatbot/internal/feedback`
   - Body: `{ logId, rating: 1-5, comment? }`
   - Permite al usuario calificar la respuesta (útil para mejorar el bot y para la tesis)

### Frontend — Búsqueda Semántica

**Cambios en la página de productos** (`/dashboard/productos`):
- El input de búsqueda existente queda como está visualmente
- Se agrega un toggle "Búsqueda inteligente" arriba o al costado
- Cuando el toggle está ON, las búsquedas usan el modo `semantic`
- Default según feature flag `SEMANTIC_SEARCH_ENABLED`
- Cada click en un resultado dispara `POST /search/click` para tracking

**Cambios en el carrito de proforma**:
- El selector de productos del carrito usa el mismo endpoint de búsqueda

### Frontend — Chatbot Interno

**Componentes nuevos:**
- `ChatbotFloatingButton.tsx` — botón flotante esquina inferior derecha
- `ChatbotPanel.tsx` — drawer/panel lateral
- `ChatMessage.tsx` — burbuja de mensaje (user vs bot)
- `ChatInput.tsx` — input + botón enviar
- `ChatFeedback.tsx` — estrellas para calificar respuestas
- `useChatbot.ts` — hook con estado de la sesión

**Comportamiento**:
- Persistir el `sessionId` en `localStorage` para mantener contexto entre páginas
- Mostrar loader mientras el bot procesa
- Permitir cancelar una respuesta en progreso
- Botón "Nueva conversación" que limpia el historial

---

## Feature Flag

**Nombre**: `SEMANTIC_SEARCH_ENABLED`

**Valores**:
- `false`: la búsqueda en el frontend usa modo `exact`. El chatbot no aparece. El endpoint `/search?mode=semantic` devuelve 404.
- `true`: la búsqueda semántica está disponible (con toggle al modo exacto). El chatbot está visible.

**Configuración**:
- Backend: `SEMANTIC_SEARCH_ENABLED=true|false`
- Frontend: `NEXT_PUBLIC_SEMANTIC_SEARCH_ENABLED=true|false`

**Razón crítica para la tesis**: Permite el pre-test (sólo búsqueda exacta) y el post-test (búsqueda semántica + chatbot).

---

## Requerimientos No Funcionales

- **Tiempo de respuesta de búsqueda semántica**: < 500ms para catálogos de hasta 5000 productos
- **Tiempo de respuesta del chatbot**: < 5 segundos para consultas simples, < 10s para consultas con tools múltiples
- **Costo objetivo**:
  - Embeddings: ~$0.02 USD por mes para un catálogo de 1000 productos
  - Chatbot: < $5 USD/mes asumiendo 30 consultas/día
- **Privacidad**: las consultas no contienen datos personales del cliente. Los nombres de clientes en queries del chatbot deben ser anonimizables (open question)
- **Idioma**: español. El modelo de embeddings y el LLM deben soportar español de forma nativa
- **Disponibilidad**: si el servicio de IA cae, la búsqueda semántica debe degradar a búsqueda exacta automáticamente

---

## Decisiones Pendientes / Open Questions

1. **Modelo de embeddings**:
   - OpenAI `text-embedding-3-small` (1536 dimensiones, ~$0.02/1M tokens)
   - Google `text-embedding-004` (768 dimensiones, similar costo)
   - Open source local (Sentence Transformers) — requiere infraestructura propia
   - **Recomendación inicial**: OpenAI `text-embedding-3-small` por su robustez en español y bajo costo
2. **LLM del chatbot**:
   - GPT-4o-mini (recomendado por costo)
   - Gemini 1.5 Flash (alternativa, ya usado en OCR — coherencia de stack)
   - **Recomendación**: Gemini 1.5 Flash para reusar credenciales/proveedor del Feature 1
3. **¿Re-indexar embeddings en cada update de producto, o batch nocturno?** Recomendación: en cada update (es barato y mantiene consistencia)
4. **¿El chatbot puede leer datos de TODOS los clientes o filtrar por permisos?** Por ahora, admin ve todo. Empleados normales: ¿qué? **Open question**
5. **Memoria de la sesión**: ¿persistir conversaciones para siempre o con TTL? Recomendación: TTL de 7 días + limpieza diaria
6. **Tools del chatbot**: hay que definir el catálogo exacto de funciones que el LLM puede invocar. Empezar con 5-10 tools básicas (ver TDD)

---

## Fuera de Alcance

- **Búsqueda semántica multimodal** (texto + imagen)
- **Voice input** para el chatbot (escribir por voz)
- **Sugerencias proactivas** del chatbot ("vi que vendés mucho de X, deberías reordenar")
- **Generación de reportes en PDF** desde el chatbot
- **Modificación de datos** desde el chatbot (solo lectura)
- **Soporte multi-idioma** (sólo español)
- **Aprendizaje del usuario individual** (cada usuario tiene su propio modelo) — todos comparten el mismo

---

## Dependencias

- **Módulo Productos**: existente. Se agrega tabla `product_embeddings` vinculada
- **Módulo Lotes**: existente. El chatbot consulta stock desde lotes
- **Módulo Ventas**: existente. El chatbot consulta ventas
- **Módulo Clientes**: existente. El chatbot consulta clientes
- **PostgreSQL extension `pgvector`**: NUEVA. Hay que habilitarla en la DB. Es una extensión oficial de PostgreSQL, gratis, ampliamente usada
- **Servicio externo de embeddings**: OpenAI o Google (a definir)
- **Servicio externo de LLM**: el mismo proveedor del Feature 1 (Gemini 1.5 Flash recomendado)

---

## Habilitación de pgvector

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

Si el ambiente es Docker (suposición razonable dado el resto del proyecto), reemplazar la imagen `postgres:15` por `pgvector/pgvector:pg15` en `docker-compose.yml`.
