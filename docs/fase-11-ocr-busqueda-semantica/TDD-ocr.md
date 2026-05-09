# TDD — OCR para Carga Inteligente de Inventario

> **⚠️ Nota de dependencia**: Este TDD fue escrito antes de `PRD-pricing-margin.md`. Cuando se implemente la gestión de precios y márgenes:
> - En el paso de confirmación, al crear productos nuevos: calcular `price = priceBuy × (1 + marginPercent / 100)` usando el `marginPercent` default (30%)
> - Al confirmar lotes de productos existentes: actualizar `Product.lastPriceBuy` y crear registro en `ProductPriceHistory`
> - La tabla de revisión (paso 3) debe mostrar el precio de venta sugerido junto al costo extraído

## Arquitectura

```
Frontend                           Backend                           Servicio IA
┌────────────────────────┐        ┌─────────────────────────┐       ┌───────────────┐
│ Modal 4 pasos          │        │ POST /ocr-inventory/    │       │ Vision Model  │
│  1. Provider           │        │      extract            │       │ (Gemini 1.5 / │
│  2. Image upload       │───────▶│                         │       │  GPT-4o)      │
│  3. Edit extracted     │        │ OcrInventoryService     │       │               │
│  4. Confirm            │        │  .extractFromImages()   │──────▶│               │
└────────────────────────┘        │                         │       │               │
         │                        │   ├─ Upload Cloudinary  │       │               │
         │                        │   ├─ Call AI vision     │◀──────│               │
         │                        │   ├─ Parse JSON         │       │               │
         │                        │   ├─ Match products     │       └───────────────┘
         │                        │   └─ Log session        │
         │                        │                         │
         │                        │ POST /ocr-inventory/    │
         └───── confirm ─────────▶│      confirm            │
                                  │  .createLotFromOcr()    │
                                  │   ├─ Create Lot         │
                                  │   ├─ Create Products    │
                                  │   ├─ Create LotEntries  │
                                  │   └─ Update OcrLog      │
                                  └─────────────────────────┘
```

**Decisión clave 1**: Separamos la operación en **dos endpoints** (`extract` y `confirm`) en lugar de uno solo. Razón:
- Permite al usuario revisar y editar antes de persistir
- Evita crear productos basura si la IA falla
- El estado intermedio se guarda en `OcrInventoryLog` para auditoría

**Decisión clave 2**: El **frontend NO llama directo a la IA**. Toda la integración pasa por el backend. Razón:
- API keys protegidas
- Logging centralizado de uso/costos
- Lockdown del prompt (un usuario no puede manipularlo)

---

## Selección del Modelo de IA

### Comparación

| Modelo | Costo aprox. (input) | Costo aprox. (output) | Calidad visión | Soporta español | Notas |
|--------|----------------------|------------------------|----------------|-----------------|-------|
| Gemini 1.5 Flash | $0.075 / 1M tokens | $0.30 / 1M tokens | Buena | Sí | **Más barato**. SDK oficial de Google |
| Gemini 1.5 Pro | $1.25 / 1M tokens | $5.00 / 1M tokens | Excelente | Sí | Más caro pero más preciso |
| GPT-4o | $2.50 / 1M tokens | $10.00 / 1M tokens | Excelente | Sí | OpenAI, ampliamente probado |
| GPT-4o-mini | $0.15 / 1M tokens | $0.60 / 1M tokens | Buena | Sí | Buen balance |
| Claude 3.5 Sonnet | $3.00 / 1M tokens | $15.00 / 1M tokens | Excelente | Sí | Mejor en estructura/JSON |

### Recomendación

**Empezar con Gemini 1.5 Flash** por costo. Si la calidad de extracción no alcanza el umbral objetivo (>85% de campos correctos sin edición), escalar a **Gemini 1.5 Pro** o **GPT-4o**.

**Implementación**: Crear una abstracción (`AiVisionProvider` interface) para poder cambiar de proveedor sin tocar el resto del código.

---

## Backend

### 1. Entidades nuevas

#### `OcrInventoryLog`

**Archivo**: `src/ocr-inventory/entities/ocr-inventory-log.entity.ts`

```typescript
// Tabla: ocr_inventory_log
// Campos:
//   id: UUID (PK)
//   userId: UUID (FK → User)
//   providerId: UUID (FK → Provider)
//   imagePublicIds: text[] (Cloudinary public_ids de las imágenes)
//   itemsExtracted: int
//   itemsConfirmed: int (nullable, se llena en /confirm)
//   fieldsEdited: int (nullable, count de campos editados por el usuario)
//   modelUsed: string (ej: "gemini-1.5-flash")
//   tokensInput: int (para auditoría de costos)
//   tokensOutput: int
//   costEstimateUsd: decimal(10,5)
//   timeStartUpload: timestamp
//   timeExtractCompleted: timestamp
//   timeConfirm: timestamp (nullable)
//   success: boolean
//   errorMessage: text (nullable)
//   createdAt: timestamp
```

**Migración necesaria**: sí, tabla nueva.

### 2. DTOs

**Archivo**: `src/ocr-inventory/dto/extract-ocr.dto.ts`

```typescript
// ExtractOcrDto
//   providerId: string (UUID, required)
// (los archivos vienen como multipart con FileFieldsInterceptor o FilesInterceptor)
```

**Archivo**: `src/ocr-inventory/dto/confirm-ocr.dto.ts`

```typescript
// ConfirmOcrItemDto
//   code: string (required, regex: /^[a-zA-Z0-9._-]+$/)
//   name: string (required)
//   quantity: number (positive integer, required)
//   priceUnit: number (positive, required)
//   idCategory: string (UUID, required)
//   idPresentacion: string (UUID, required)
//   matchedProductId: string (UUID, optional)
//   wasEdited: boolean (default false, marca si el usuario editó algún campo)

// ConfirmOcrDto
//   ocrSessionId: string (UUID, required)
//   providerId: string (UUID, required)
//   items: ConfirmOcrItemDto[] (min 1, max 100)
```

### 3. Interface AiVisionProvider

**Archivo**: `src/ocr-inventory/providers/ai-vision-provider.interface.ts`

```typescript
// Interface AiVisionProvider
//   extractInventoryFromImages(images: Buffer[]): Promise<AiVisionResult>
//
// AiVisionResult
//   items: ExtractedItem[]
//   tokensInput: number
//   tokensOutput: number
//   modelUsed: string
//
// ExtractedItem
//   extractedName: string
//   extractedQuantity: number | null
//   extractedPrice: number | null
//   extractedPresentacion: string | null
//   confidence: number (0..1)
```

### 4. Implementación: GeminiVisionProvider

**Archivo**: `src/ocr-inventory/providers/gemini-vision.provider.ts`

**Librería**: `@google/generative-ai` (oficial de Google)

**Pseudocódigo**:
```
class GeminiVisionProvider implements AiVisionProvider {
  constructor(apiKey: string)
    this.client = new GoogleGenerativeAI(apiKey)
    this.model = this.client.getGenerativeModel({ model: 'gemini-1.5-flash' })

  async extractInventoryFromImages(images: Buffer[]): Promise<AiVisionResult> {
    const prompt = OCR_INVENTORY_PROMPT  // ver sección "Prompt" abajo

    const imageParts = images.map(buf => ({
      inlineData: {
        data: buf.toString('base64'),
        mimeType: 'image/jpeg'
      }
    }))

    const result = await this.model.generateContent([prompt, ...imageParts])
    const text = result.response.text()

    // Parsear JSON. La IA debe devolver JSON estricto (forzado por el prompt)
    const parsed = JSON.parse(extractJsonFromText(text))

    return {
      items: parsed.items.map(this.normalizeItem),
      tokensInput: result.response.usageMetadata.promptTokenCount,
      tokensOutput: result.response.usageMetadata.candidatesTokenCount,
      modelUsed: 'gemini-1.5-flash'
    }
  }
}
```

### 5. Prompt para la IA

**Archivo**: `src/ocr-inventory/prompts/ocr-inventory.prompt.ts`

```
const OCR_INVENTORY_PROMPT = `
Eres un asistente que extrae información de facturas, remitos y cuadernos de
inventario de un centro automotriz peruano. Te paso una o más imágenes y debes
devolver un JSON estricto con la lista de productos detectados.

Formato de respuesta OBLIGATORIO (devuelve SOLO el JSON, sin markdown, sin texto extra):

{
  "items": [
    {
      "extractedName": "string — nombre del producto tal como aparece",
      "extractedQuantity": number | null,
      "extractedPrice": number | null,
      "extractedPresentacion": "string | null — ej: 'Unidad', 'Litro', 'Caja'",
      "confidence": number entre 0 y 1
    }
  ]
}

Reglas:
- Si no podés leer un campo, devolvé null para ese campo.
- El precio es el precio UNITARIO. Si en la factura ves precio total, dividilo
  por la cantidad.
- Ignorá líneas que no sean productos: subtotales, IGV, totales, encabezados.
- Si la imagen es ilegible o no contiene productos, devolvé { "items": [] }.
- La confianza debe reflejar qué tan seguro estás de la lectura completa de
  esa fila (no solo del nombre).
- Mantené los nombres en español.
`
```

**Notas sobre el prompt**:
- Es **estricto en formato JSON** para evitar parseo fallido
- Incluye reglas específicas del dominio (centro automotriz, español, IGV, etc.)
- Versionable: el prompt vive en código y los cambios quedan en git

### 6. Servicio: `OcrInventoryService`

**Archivo**: `src/ocr-inventory/ocr-inventory.service.ts`

**Inyectar**: `CloudinaryService`, `AiVisionProvider`, `ProductService`, `LotService`, `OcrInventoryLogRepository`

**Método 1: `extractFromImages(files, providerId, userId)`**

```
async extractFromImages(files: Express.Multer.File[], providerId: string, userId: string)

  1. Validar feature flag OCR_INVENTORY_ENABLED. Si false → throw NotFoundException
  2. Validar provider existe
  3. Validar files: count <= 5, mimetype, size
  4. timeStartUpload = now()
  5. Subir cada imagen a Cloudinary (folder: 'cocos/ocr')
     → guardar publicIds
  6. Convertir files a Buffer[]
  7. Llamar a aiVisionProvider.extractInventoryFromImages(buffers)
  8. timeExtractCompleted = now()
  9. Para cada item extraído: intentar matchear contra productos existentes
     - Buscar por nombre con similitud (ILIKE / pg_trgm si está habilitado)
     - Si match con score > 0.7 → setear matchedProductId y matchedProductCode
  10. Crear OcrInventoryLog con: timestamps, modelUsed, tokens, itemsExtracted,
      success: true
  11. Calcular costEstimateUsd según tarifa del modelo
  12. Retornar:
     {
       ocrSessionId: log.id,
       items: [ ...con rowId UUID por item, matched info ],
       uploadedImages: [{ publicId, url }]
     }

  Catch:
    - Si la IA falla → log.success = false, log.errorMessage = e.message
    - throw InternalServerError con mensaje claro
```

**Método 2: `confirmAndCreate(dto: ConfirmOcrDto, userId: string)`**

```
async confirmAndCreate(dto: ConfirmOcrDto, userId: string)

  1. Validar feature flag
  2. Validar ocrSessionId existe en OcrInventoryLog
  3. Validar provider existe
  4. queryRunner = createQueryRunner; startTransaction
  5. Crear Lot:
     lot = { providerId, dateEntry: now(), description: 'OCR import' }
  6. Para cada item:
     a. Si matchedProductId presente:
        - Verificar que el producto existe y está activo
        - productId = matchedProductId
        - productsMatched++
     b. Si NO:
        - Validar code único (no existe en DB ni en otros items del batch)
        - Crear producto: { code, name, price: priceUnit, idProvider,
                            idCategory, idPresentacion }
        - productId = nuevoProductoId
        - productsCreated++
     c. Crear LotEntry / Lot detail con: lotId, productId, quantity, priceUnit
  7. commitTransaction
  8. Actualizar OcrInventoryLog:
     - timeConfirm = now()
     - itemsConfirmed = dto.items.length
     - fieldsEdited = sum(items where wasEdited === true)
  9. Retornar:
     {
       lotId,
       productsCreated,
       productsMatched,
       totalItems: dto.items.length,
       errors: []
     }

  Catch:
    - rollbackTransaction
    - Actualizar log con errorMessage, success: false
    - throw
```

**Método 3: `findLogs(filters)`**

```
findLogs(page, limit, from, to)
  → SELECT * FROM ocr_inventory_log
    WHERE createdAt BETWEEN from AND to
    ORDER BY createdAt DESC
    LIMIT/OFFSET
```

### 7. Controller

**Archivo**: `src/ocr-inventory/ocr-inventory.controller.ts`

```
@Controller('ocr-inventory')
@Auth(ValidRoles.admin)
export class OcrInventoryController {

  @Post('extract')
  @UseInterceptors(FilesInterceptor('files', 5))
  @HttpCode(HttpStatus.OK)
  extract(
    @UploadedFiles() files: Express.Multer.File[],
    @Body() dto: ExtractOcrDto,
    @GetUser() user: User,
  ) {
    return this.ocrService.extractFromImages(files, dto.providerId, user.id)
  }

  @Post('confirm')
  @HttpCode(HttpStatus.CREATED)
  confirm(@Body() dto: ConfirmOcrDto, @GetUser() user: User) {
    return this.ocrService.confirmAndCreate(dto, user.id)
  }

  @Get('logs')
  findLogs(@Query() query: LogsQueryDto) {
    return this.ocrService.findLogs(query)
  }
}
```

### 8. Module

**Archivo**: `src/ocr-inventory/ocr-inventory.module.ts`

```
@Module({
  imports: [
    TypeOrmModule.forFeature([OcrInventoryLog]),
    AuthModule,
    CloudinaryModule,
    ProductModule,
    LotModule,
    ProviderModule,
  ],
  controllers: [OcrInventoryController],
  providers: [
    OcrInventoryService,
    {
      provide: 'AiVisionProvider',
      useFactory: (config: ConfigService) => {
        return new GeminiVisionProvider(config.get('GEMINI_API_KEY'))
      },
      inject: [ConfigService],
    },
  ],
})
export class OcrInventoryModule {}
```

### 9. Variables de entorno

**Agregar a `.env.example`**:
```
OCR_INVENTORY_ENABLED=false
GEMINI_API_KEY=
OCR_VISION_MODEL=gemini-1.5-flash
OCR_MAX_IMAGES_PER_SESSION=5
OCR_MAX_IMAGE_SIZE_MB=10
```

### 10. Tests backend (e2e conceptuales)

| # | Caso | Setup | Expected |
|---|------|-------|----------|
| 1 | Extract con 1 imagen válida | Mock GeminiVisionProvider devuelve 3 items | 200, items.length === 3, log creado |
| 2 | Extract con feature flag OFF | OCR_INVENTORY_ENABLED=false | 404 |
| 3 | Extract con providerId inexistente | provider no existe | 404 |
| 4 | Extract con archivo no-imagen | file.mimetype=text/plain | 400 |
| 5 | Extract con 6 archivos | files.length=6 | 400 (max 5) |
| 6 | Extract, IA devuelve JSON inválido | mock devuelve "no es json" | 500, log.success=false, log.errorMessage poblado |
| 7 | Extract, matching de productos existentes | DB tiene "Filtro Bosch", IA detecta "Filtro de aceite Bosch" | items[0].matchedProductId presente |
| 8 | Confirm exitoso (todos productos nuevos) | items[3] todos sin matchedProductId | 201, productsCreated: 3, productsMatched: 0 |
| 9 | Confirm exitoso (mezcla) | items[3]: 2 con match, 1 sin | productsCreated: 1, productsMatched: 2 |
| 10 | Confirm con code duplicado en batch | items[2] con mismo code | 400 |
| 11 | Confirm con session inexistente | ocrSessionId random | 404 |
| 12 | Confirm, transaction rollback | mock falla en lotEntry save | rollback completo, log.success=false |
| 13 | Get logs filtrado por fechas | logs con from/to | retorna solo los del rango |
| 14 | Auditoría: log registra tokens/costo | extract exitoso | log.tokensInput, tokensOutput, costEstimateUsd no null |

**Mocks necesarios**:
- Mock de `AiVisionProvider` para devolver respuestas controladas
- Mock de `CloudinaryService.uploadImage()`
- No tocar la API real de Gemini en tests

---

## Frontend

### 1. API Helper

**Archivo**: `src/helpers/apis/ocr-inventory/ocr-inventory-api.ts`

```typescript
// extractOcr(files: File[], providerId: string) → POST /api/ocr-inventory/extract
//   Construye FormData con files + providerId
//   Retorna: ExtractOcrResponse

// confirmOcr(payload: ConfirmOcrPayload) → POST /api/ocr-inventory/confirm
//   Retorna: ConfirmOcrResponse

// getOcrLogs(filters) → GET /api/ocr-inventory/logs
//   (uso administrativo/tesis)
```

### 2. Interfaces

**Archivo**: `src/interfaces/ocr-inventory/index.ts`

```typescript
// ExtractedItem {
//   rowId: string  ← UUID generado en el frontend para el state
//   extractedName: string
//   extractedQuantity: number | null
//   extractedPrice: number | null
//   extractedPresentacion: string | null
//   confidence: number
//   matchedProductId: string | null
//   matchedProductCode: string | null
// }

// EditableItem extends ExtractedItem {
//   code: string
//   name: string
//   quantity: number
//   priceUnit: number
//   idCategory: string
//   idPresentacion: string
//   wasEdited: boolean
// }

// ExtractOcrResponse, ConfirmOcrResponse, ConfirmOcrPayload
```

### 3. Componentes

**Estructura**:
```
src/components/ocr-inventory/
├── ButtonOcrInventory.tsx          ← Botón visible si feature flag activa
├── ModalOcrInventory.tsx           ← Modal principal con stepper
├── steps/
│   ├── StepProviderSelect.tsx
│   ├── StepImageCapture.tsx
│   ├── StepReviewExtracted.tsx     ← Tabla editable (lo más importante)
│   └── StepConfirmCreate.tsx
└── useOcrInventory.ts              ← Hook con estado + acciones
```

### 4. Hook: `useOcrInventory`

**Estado**:
```
- step: 'provider' | 'capture' | 'review' | 'confirm' | 'result'
- providerId: string | null
- files: File[]
- ocrSessionId: string | null
- items: EditableItem[]   ← se actualiza cuando el usuario edita
- isExtracting: boolean
- isConfirming: boolean
- result: ConfirmOcrResponse | null
- error: string | null
```

**Acciones**:
```
- selectProvider(id): setea providerId, avanza a 'capture'
- addFiles(newFiles): valida y agrega
- removeFile(idx): quita un file
- runExtract(): llama a API, popula items, avanza a 'review'
- updateItem(rowId, field, value): actualiza item, marca wasEdited=true
- removeItem(rowId): excluye un item
- runConfirm(): llama a API, avanza a 'result'
- reset(): vuelve a 'provider', limpia todo
```

### 5. StepReviewExtracted (componente clave)

- Tabla editable con columnas:
  - # (row index)
  - Código (input editable, con sugerencia auto)
  - Nombre detectado (input editable)
  - Cantidad (input numérico)
  - Precio Unit (input numérico)
  - Presentación (dropdown)
  - Categoría (dropdown, obligatorio)
  - Confianza (badge color, NO editable)
  - Acción (eliminar fila)
- Filas con `confidence < 0.6` → fondo rojo claro, mensaje "revisar"
- Filas con `matchedProductId` presente → badge "Producto existente" + tooltip "Se incrementará el stock"
- Footer: contador de items + botón "Confirmar y crear lote" (deshabilitado hasta que todas las filas tengan los campos requeridos)

### 6. Feature flag en frontend

**Archivo**: `src/lib/feature-flags.ts`

```typescript
// export const featureFlags = {
//   ocrInventory: process.env.NEXT_PUBLIC_OCR_INVENTORY_ENABLED === 'true',
//   semanticSearch: process.env.NEXT_PUBLIC_SEMANTIC_SEARCH_ENABLED === 'true',
//   whatsappChatbot: process.env.NEXT_PUBLIC_WHATSAPP_CHATBOT_ENABLED === 'true',
// }
```

El botón "Cargar desde foto" sólo se renderiza si `featureFlags.ocrInventory === true`.

---

## Manejo de Errores

### Backend

| Error | HTTP | Comportamiento |
|-------|------|----------------|
| Feature flag OFF | 404 | "Feature no disponible" |
| Provider no existe | 404 | Mensaje claro |
| Archivos inválidos | 400 | FileValidationPipe |
| IA timeout | 504 | Log con success=false, sugerir reintento |
| IA devuelve JSON inválido | 500 | Log con errorMessage, mensaje genérico al cliente |
| IA devuelve items vacíos | 200 | items: [] (caso válido: imagen ilegible) |
| Cloudinary falla | 500 | Log + retry una vez |
| Confirm con producto huérfano (matchedProductId no existe) | 404 | Rollback |

### Frontend

| Error | Manejo |
|-------|--------|
| Network error en extract | Toast + permitir reintento sin perder selección |
| 504 timeout en extract | Mensaje específico "La IA tardó demasiado, intentá con menos imágenes" |
| 0 items extraídos | Mensaje "No se detectaron productos. ¿La imagen es legible?" |
| Confirmación parcialmente fallida | Mostrar qué se creó y qué falló, no perder los datos editados |

---

## Orden de Implementación

```
1. Backend
   ├── Migración: tabla ocr_inventory_log
   ├── Entity OcrInventoryLog
   ├── Interface AiVisionProvider
   ├── Implementación GeminiVisionProvider
   ├── Prompt OCR_INVENTORY_PROMPT
   ├── DTOs (extract, confirm, logs)
   ├── OcrInventoryService.extractFromImages() + tests con mock
   ├── OcrInventoryService.confirmAndCreate() + tests con mock
   ├── Controller con 3 endpoints
   ├── Module + variables de entorno
   └── Feature flag check en endpoints

2. Frontend
   ├── Feature flags helper
   ├── Interfaces
   ├── API helpers (extractOcr, confirmOcr)
   ├── Hook useOcrInventory
   ├── StepProviderSelect
   ├── StepImageCapture (drag & drop + cámara mobile)
   ├── StepReviewExtracted (la pantalla más compleja)
   ├── StepConfirmCreate
   ├── ModalOcrInventory (stepper)
   ├── ButtonOcrInventory (con feature flag check)
   └── Integrar botón en página de lotes/productos
```

---

## Notas Técnicas

- **Migración necesaria**: tabla `ocr_inventory_log` con índices en `userId`, `createdAt`
- **Reusa entidades existentes**: Product, Lot, Provider, Category, Presentacion
- **No requiere extensiones de PostgreSQL** (a diferencia de la búsqueda semántica)
- **Costo estimado por sesión**: con Gemini 1.5 Flash y una imagen tamaño A4 de 50 productos, ~3000 tokens input + 800 tokens output ≈ $0.0005 USD. Para 100 sesiones/mes: ~$0.05 USD/mes
- **Privacidad**: Verificar términos de Google AI Studio. Por defecto NO entrenan con datos enviados via API key (a diferencia del modo gratuito sin key)
- **Backup de imágenes**: Las imágenes en Cloudinary quedan como evidencia de la carga. Útil para auditoría (y para la tesis)

---

## Métricas para la Tesis

Cada llamada exitosa a `extract` y `confirm` deja un registro en `OcrInventoryLog`. Para el reporte de la tesis se pueden generar:

| Indicador | Query SQL aprox. |
|-----------|------------------|
| Tiempo promedio de carga | `AVG(EXTRACT(EPOCH FROM (timeConfirm - timeStartUpload))) FROM ocr_inventory_log WHERE success=true` |
| Productos cargados por hora | `SUM(itemsConfirmed) / (SUM(EXTRACT(EPOCH FROM (timeConfirm - timeStartUpload))) / 3600)` |
| % de campos editados (proxy de errores OCR) | `AVG(fieldsEdited::float / NULLIF(itemsConfirmed * 6, 0)) * 100` (6 campos editables por item) |
| Tasa de éxito | `COUNT(*) FILTER (WHERE success=true) / COUNT(*)::float * 100` |
| Costo total acumulado | `SUM(costEstimateUsd)` |

---

## Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| La IA confunde precios totales con precios unitarios | Media | Alto | Prompt explícito + revisión obligatoria del usuario antes de confirmar |
| Imágenes con sello/firma encima de los datos | Alta | Medio | Permitir múltiples imágenes (otra foto desde mejor ángulo) |
| Costo del modelo se dispara en uso real | Baja | Medio | Logging de tokens y costo. Alerta si supera umbral mensual |
| El proveedor de IA cae | Baja | Alto | Abstracción AiVisionProvider permite cambiar de proveedor |
| Letra manuscrita ilegible | Alta | Bajo | El sistema marca confidence baja, usuario corrige |
| El JSON devuelto por la IA no parsea | Media | Medio | Try/catch + log + reintento opcional |
