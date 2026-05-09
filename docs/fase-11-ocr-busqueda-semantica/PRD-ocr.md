# PRD — OCR para Carga Inteligente de Inventario

> **⚠️ Nota de dependencia**: Este PRD fue escrito antes de `PRD-pricing-margin.md`. Cuando se implemente la gestión de precios y márgenes, el flujo de OCR debe considerar:
> - Al crear productos nuevos: usar `marginPercent` para calcular el precio de venta sugerido (`priceBuy × (1 + marginPercent/100)`)
> - Al actualizar productos existentes: actualizar `lastPriceBuy` y generar registro en `ProductPriceHistory`
> - La tabla de revisión debe mostrar el precio de venta sugerido basado en el margen configurado

## Visión General

Permitir al admin/dueño del centro automotriz cargar productos en bulk a partir de una **foto** de una factura/remito de proveedor o de un cuaderno de inventario en papel. Un modelo de visión IA (GPT-4o, Claude Vision o Gemini Vision) procesa la imagen y extrae automáticamente: lista de productos, cantidades, precios unitarios y presentación. El sistema crea un nuevo lote vinculado al proveedor seleccionado, con esos productos. Antes de confirmar, el usuario revisa y corrige los datos extraídos.

---

## Contexto

- **Producto actual**: La carga de productos al sistema es manual (uno por uno vía formulario, o vía CSV con la feature de bulk import)
- **Realidad de Cocos**: El negocio viene de papel y Excel. Los proveedores entregan facturas/remitos físicos. El stock histórico está en cuadernos
- **Pain point #1 al digitalizar**: Transcribir manualmente cientos de productos del papel al sistema. Es lento, tedioso, y se cometen errores de tipeo (precios mal copiados, cantidades equivocadas, nombres mal escritos)
- **Usuarios objetivo**: Admin del negocio (dueño + 1-2 personas de confianza)
- **Volumen esperado por sesión**: 1 imagen con 5-50 ítems. Múltiples imágenes para una misma carga de inventario

---

## Justificación para la Tesis

Esta feature corresponde a la **dimensión de "eficiencia en la carga de inventario"** de la variable dependiente "optimización de la gestión de inventario" del estudio.

**Hipótesis**: El uso de OCR + IA reduce significativamente el tiempo y los errores en la carga inicial y de reposición de inventario, comparado con la carga manual tradicional.

**Diseño pre-experimental**:
- **Pre-test**: Carga manual de N productos desde papel al sistema (sin asistencia de IA, formulario tradicional)
- **Post-test**: Carga de los mismos N productos usando la feature de OCR

---

## Indicadores Medibles

| # | Indicador | Unidad | Cómo se mide |
|---|-----------|--------|--------------|
| 1 | Tiempo promedio de carga de N productos | segundos | Timestamp inicio → timestamp confirmación |
| 2 | Productos cargados por hora | productos/hora | Conteo total / horas trabajadas |
| 3 | Errores de transcripción por cada 100 productos | errores | Auditoría manual post-carga: precio, nombre, cantidad |
| 4 | % de campos extraídos correctamente sin intervención humana | porcentaje | (campos no editados / campos totales) × 100 |
| 5 | Tiempo promedio de revisión por imagen | segundos | Timestamp upload → timestamp confirmación |
| 6 | Tasa de éxito del OCR (% de imágenes procesables) | porcentaje | Imágenes procesadas OK / imágenes subidas |

**Logging requerido**: Cada sesión de carga vía OCR debe registrar: `userId`, `imageId`, `itemsExtracted`, `itemsConfirmed`, `fieldsEdited`, `timeStartUpload`, `timeConfirm`, `providerId`, `success: bool`. Esto se persiste en una tabla nueva `OcrInventoryLog` para análisis posterior.

---

## Flujo del Usuario

### Carga
1. Admin entra a `/dashboard/lotes` (o `/dashboard/productos`)
2. Click en botón **"Cargar desde foto"** (visible solo si la feature flag `OCR_INVENTORY_ENABLED` está activa)
3. Se abre modal con 4 pasos:

**Paso 1 — Selección de proveedor:**
- Dropdown con proveedores activos
- Obligatorio antes de subir la foto
- Razón: el lote que se va a crear tiene que estar vinculado a un proveedor

**Paso 2 — Captura de imagen:**
- Drag & drop O botón "Tomar foto" (en mobile activa la cámara)
- Acepta: `.jpg`, `.jpeg`, `.png`, `.webp`, `.heic`
- Tamaño máximo: 10 MB
- Permite subir múltiples imágenes para una misma carga (ej: factura de 3 hojas)
- Vista previa antes de procesar

**Paso 3 — Procesamiento + revisión:**
- Loader: "Procesando imagen con IA..."
- Al recibir respuesta del backend, muestra una **tabla editable** con los productos extraídos:

| # | Código | Nombre detectado | Cantidad | Precio Unit | Presentación | Categoría | Confianza | Acción |
|---|--------|------------------|----------|-------------|--------------|-----------|-----------|--------|
| 1 | (vacío) | Filtro de aceite Bosch | 12 | 15.50 | Unidad | (vacío) | 95% | ✏ 🗑 |
| 2 | (vacío) | Bujía NGK BPR6E | 24 | 8.00 | Unidad | (vacío) | 88% | ✏ 🗑 |

- **Código**: queda vacío si no se puede generar automáticamente. El usuario puede asignarlo o el sistema sugiere uno (`AUTO-001`, `AUTO-002`...)
- **Nombre/Cantidad/Precio**: editables inline
- **Presentación**: dropdown con presentaciones existentes; si la IA detectó "Unidad" pero no existe → marca como warning
- **Categoría**: dropdown con categorías existentes; obligatorio antes de confirmar
- **Confianza**: % devuelto por la IA (si lo soporta), color verde/amarillo/rojo según umbral
- **Acción**: editar fila completa o eliminar fila

**Paso 4 — Confirmación:**
- Resumen: "Se van a crear N productos nuevos y M existentes (matched por código) en un lote nuevo"
- Si hay productos cuyo `code` ya existe en el sistema → se actualiza el stock del producto existente vía un nuevo lote (no se duplica)
- Si hay productos sin código → se crean como productos nuevos
- Botón **"Confirmar y crear lote"**
- Resultado: muestra el lote creado, cantidad de productos nuevos, cantidad de productos actualizados, errores

---

## Requerimientos Funcionales

### Backend

**Endpoints nuevos:**

1. `POST /api/ocr-inventory/extract`
   - Auth: admin only
   - Body: `multipart/form-data` con `files` (1 a 5 imágenes) y `providerId` (UUID)
   - Lógica:
     1. Validar archivos (tipo, tamaño)
     2. Subir imágenes a Cloudinary (para almacenamiento + auditoría)
     3. Llamar al servicio de IA (vision model) con la(s) imagen(es) y un prompt estructurado
     4. Parsear el JSON devuelto por la IA
     5. Para cada item extraído: intentar matchear contra productos existentes por nombre similar
     6. Crear un registro en `OcrInventoryLog` con timestamp inicio
     7. Retornar al frontend la lista de items con metadata
   - Response:
     ```json
     {
       "ocrSessionId": "uuid",
       "items": [
         {
           "rowId": "uuid",
           "extractedName": "Filtro de aceite Bosch 1.6",
           "extractedQuantity": 12,
           "extractedPrice": 15.50,
           "extractedPresentacion": "Unidad",
           "confidence": 0.95,
           "matchedProductId": null,
           "matchedProductCode": null,
           "suggestedCategoryId": null
         }
       ],
       "uploadedImages": [
         { "publicId": "cocos/ocr/abc123", "url": "https://..." }
       ]
     }
     ```

2. `POST /api/ocr-inventory/confirm`
   - Auth: admin only
   - Body:
     ```json
     {
       "ocrSessionId": "uuid",
       "providerId": "uuid",
       "items": [
         {
           "code": "PROD-001",
           "name": "Filtro de aceite Bosch",
           "quantity": 12,
           "priceUnit": 15.50,
           "idCategory": "uuid",
           "idPresentacion": "uuid",
           "matchedProductId": "uuid-or-null",
           "wasEdited": true
         }
       ]
     }
     ```
   - Lógica:
     1. Crear un `Lot` nuevo vinculado al proveedor
     2. Para cada item:
        - Si `matchedProductId` está presente → solo agregar entrada al lote (incrementa stock del producto existente)
        - Si NO → crear el producto nuevo y luego agregar entrada al lote
     3. Actualizar el `OcrInventoryLog` con: timestamp confirm, itemsConfirmed, fieldsEdited (count de `wasEdited: true`), success: true
     4. Todo en una transacción
   - Response:
     ```json
     {
       "lotId": "uuid",
       "productsCreated": 8,
       "productsMatched": 4,
       "totalItems": 12,
       "errors": []
     }
     ```

3. `GET /api/ocr-inventory/logs`
   - Auth: admin only
   - Query params: `page`, `limit`, `from`, `to`
   - Devuelve los registros de `OcrInventoryLog` para análisis (útil para el reporte de la tesis)

### Frontend

**Ubicación**: Botón "Cargar desde foto" en `/dashboard/lotes` o `/dashboard/productos` (definir en TDD)

**Modal con 4 pasos** (descritos en "Flujo del usuario"):
- Selección de proveedor → Captura → Revisión editable → Confirmación

**Componentes nuevos:**
- `ModalOcrInventory.tsx` — wrapper del modal
- `StepProviderSelect.tsx`
- `StepImageCapture.tsx`
- `StepReviewExtracted.tsx` — tabla editable
- `StepConfirmCreate.tsx`
- `useOcrInventory.ts` — hook con lógica de estado

---

## Feature Flag

**Nombre**: `OCR_INVENTORY_ENABLED`

**Valores posibles**:
- `false` (default): el botón "Cargar desde foto" NO aparece en la UI. Los endpoints del backend devuelven 404.
- `true`: la feature está activa.

**Configuración**:
- Backend: variable de entorno `OCR_INVENTORY_ENABLED=true|false`
- Frontend: variable de entorno `NEXT_PUBLIC_OCR_INVENTORY_ENABLED=true|false`

**Razón crítica para la tesis**: Permite correr el sistema en modo "sin IA" durante el pre-test (medición del proceso manual) y activar la feature solo durante el post-test (medición con IA).

---

## Requerimientos No Funcionales

- **Tipos de imagen aceptados**: jpg, jpeg, png, webp, heic
- **Tamaño máximo por imagen**: 10 MB
- **Cantidad máxima de imágenes por sesión OCR**: 5
- **Tiempo máximo de respuesta del modelo de IA**: 30 segundos por imagen (timeout configurable)
- **Costo objetivo por sesión**: < $0.05 USD por imagen procesada (depende del modelo, ver TDD)
- **Disponibilidad**: si el servicio de IA cae, mostrar mensaje claro y permitir reintento (no caer al modo manual silenciosamente)
- **Privacidad**: las imágenes se almacenan en Cloudinary del negocio, NO se entrenan modelos de terceros con ellas (verificar términos del proveedor de IA elegido)

---

## Decisiones Pendientes / Open Questions

1. **Modelo de IA a usar**: GPT-4o, Claude 3.5 Sonnet, Gemini 1.5 Pro u open-source (Qwen-VL). Decidir en TDD según costo + calidad. Recomendación inicial: empezar con **Gemini 1.5 Flash** (más barato y soporta visión) y comparar contra GPT-4o si la calidad es insuficiente.
2. **Idioma del prompt**: español neutro o español de Perú (modismos locales en facturas). Probablemente español neutro alcance.
3. **Manejo de imágenes muy borrosas**: ¿rechazar antes de mandar a la IA con un check de calidad local? ¿O dejar que la IA responda con confianza baja y el usuario decida?
4. **Aprendizaje incremental**: ¿guardamos las correcciones del usuario para mejorar prompts futuros? Fuera de alcance v1, pero importante anotarlo.
5. **Auditoría**: ¿quién puede ver los `OcrInventoryLog`? Sólo admin. ¿Permanente o con TTL?

---

## Fuera de Alcance

- Reconocimiento de **escritura a mano cursiva extrema** (la IA actual maneja imprenta y manuscrito legible, pero no caligrafía complicada)
- OCR de boletas con **logos protegidos** o **sellos** que tapan datos
- Carga de **vehículos** desde foto del DNI o documento del cliente (otra feature)
- Carga de **clientes** desde foto de DNI/cédula (otra feature)
- **Aprendizaje activo**: que el sistema aprenda de las correcciones del usuario para mejorar (futura iteración)
- **Procesamiento batch nocturno** de imágenes (no es necesario, las cargas son manuales y bajo demanda)

---

## Dependencias

- **Módulo Productos**: existente, se reusa para crear productos nuevos
- **Módulo Lotes**: existente, se reusa para crear el lote del proveedor
- **Módulo Proveedores**: existente, para la selección de proveedor
- **Cloudinary**: existente, para almacenar las imágenes originales como auditoría
- **Servicio externo de IA**: nuevo. Requiere cuenta y API key del proveedor elegido (Google AI Studio / OpenAI / Anthropic)
