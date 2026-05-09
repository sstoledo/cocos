# TDD — Carga Masiva de Imágenes de Productos

## Arquitectura

```
Frontend                                    Backend                       Cloudinary
┌────────────────────────┐                 ┌──────────────────────┐      ┌──────────┐
│ Modal: drag & drop     │                 │ POST /product/       │      │          │
│ ┌──────────────────┐   │                 │   upload-image-      │      │ uploader │
│ │ files: File[]    │   │                 │   by-code            │      │ .upload_ │
│ └──────────────────┘   │                 │                      │      │ stream() │
│         │              │                 │                      │      │          │
│  validateLocally()     │                 │ ProductService       │      │          │
│  resolveByCode()       │                 │  .uploadImageByCode()│      │          │
│         │              │                 │                      │      │          │
│  Por cada archivo:     │   POST file +   │ 1. Find product      │      │          │
│  ┌──────────────────┐  │──── code ──────▶│ 2. Check publicId    │      │          │
│  │ uploadOne(file)  │  │                 │ 3. Upload Cloudinary │─────▶│          │
│  └──────────────────┘  │   { success,    │ 4. Update DB         │◀─────│          │
│  (max 5 paralelo)      │◀─── publicId } ─│                      │      │          │
│                        │                 │                      │      │          │
│  Acumula resultados    │                 └──────────────────────┘      └──────────┘
└────────────────────────┘
```

**Decisión clave**: Un endpoint por archivo, no batch. El frontend coordina la subida con concurrencia controlada (5 paralelo). Esto da:
- Feedback de progreso real
- Errores granulares por archivo
- Backend simple y reusable
- Cada upload es atómico

---

## Backend

### 1. CloudinaryService: ajustes mínimos

**Archivo**: `src/cloudinary/cloudinary.service.ts`

**Verificar que `uploadImage()` ya soporta opciones con `public_id`**. Si no, agregarlo:

```
async uploadImage(file: Express.Multer.File, options?: {
  public_id?: string,
  folder?: string,
  overwrite?: boolean,
}): Promise<UploadApiResponse>
```

Las opciones se pasan a `cloudinary.v2.uploader.upload_stream(options, callback)`.

**Comportamiento clave**:
- Si `public_id` está seteado y `overwrite: true` → reemplaza la imagen existente con ese public_id
- Si `public_id` está seteado y `overwrite: false` → falla si ya existe (default)
- Si `folder` está seteado → el public_id real es `${folder}/${public_id}`

### 2. ProductService: nuevo método `uploadImageByCode`

**Archivo**: `src/product/product.service.ts`

**Inyectar**: `CloudinaryService` (agregar al constructor + module imports)

**Pseudocódigo**:
```
async uploadImageByCode(
  code: string,
  file: Express.Multer.File,
  replace: boolean = false,
): Promise<{ code: string, publicId: string }> {

  // 1. Buscar producto
  const product = await this.productRepo.findOne({
    where: { code, isActive: true }
  })
  if (!product) {
    throw NotFoundException(`Producto con código '${code}' no encontrado`)
  }

  // 2. Validar conflicto de imagen existente
  if (product.publicId && !replace) {
    throw ConflictException(
      `El producto '${code}' ya tiene una imagen. Use replace=true para reemplazarla.`
    )
  }

  // 3. Si hay imagen previa y replace=true, eliminarla de Cloudinary
  if (product.publicId && replace) {
    try {
      await this.cloudinaryService.deleteImage(product.publicId)
    } catch (e) {
      // Log pero no abortar (la imagen vieja puede no existir ya)
      this.logger.warn(`No se pudo eliminar imagen previa ${product.publicId}: ${e.message}`)
    }
  }

  // 4. Subir nueva imagen
  const folder = process.env.CLOUDINARY_PRODUCTS_FOLDER || undefined
  const uploadResult = await this.cloudinaryService.uploadImage(file, {
    public_id: code,
    folder,
    overwrite: replace,
  })

  // 5. Actualizar DB
  // El publicId que guardamos es el completo (con folder si existe)
  product.publicId = uploadResult.public_id
  await this.productRepo.save(product)

  return { code, publicId: uploadResult.public_id }
}
```

### 3. Controller: nuevo endpoint

**Archivo**: `src/product/product.controller.ts`

```
@Post('upload-image-by-code')
@Auth(ValidRoles.admin)
@UseInterceptors(FileInterceptor('file'))
@HttpCode(HttpStatus.OK)
uploadImageByCode(
  @UploadedFile(new FileValidationPipe()) file: Express.Multer.File,
  @Body() body: UploadImageByCodeDto,
) {
  return this.productService.uploadImageByCode(body.code, file, body.replace)
}
```

**Importante sobre routing**:
- Esta ruta `/upload-image-by-code` debe registrarse ANTES que `/product/:id` para evitar conflictos
- Mismo cuidado que con `/bulk` del PRD anterior

### 4. DTO

**Archivo**: `src/product/dto/upload-image-by-code.dto.ts`

```typescript
// UploadImageByCodeDto
//   code: string (required)
//     - validar formato Cloudinary: /^[a-zA-Z0-9._-]+$/
//   replace: boolean (optional, default false)
//     - en multipart se recibe como string "true"/"false", usar @Transform
```

**Validaciones**:
- `code`: required, string, no vacío, regex de caracteres válidos
- `replace`: optional, boolean (con transform desde string para multipart)

### 5. Validación del archivo

**Reusar `FileValidationPipe`** que ya existe en `src/cloudinary/pipes/`. Verificar que:
- Acepta tipos: `image/jpeg`, `image/jpg`, `image/png`, `image/webp`
- Tamaño máximo: 10 MB

Si no soporta esto, agregarlo o crear un pipe nuevo `ProductImageValidationPipe`.

### 6. Tests backend (e2e conceptuales)

| # | Caso | Setup | Expected |
|---|------|-------|----------|
| 1 | Upload exitoso, producto sin imagen | Producto code=PROD-001, publicId=null | 200, publicId actualizado |
| 2 | Upload, producto no existe | code=PROD-XXX no en DB | 404, mensaje claro |
| 3 | Upload, producto ya tiene imagen, replace=false | publicId=PROD-001 existente | 409 Conflict |
| 4 | Upload, producto ya tiene imagen, replace=true | publicId=PROD-001 existente | 200, imagen anterior borrada, nueva subida |
| 5 | Upload con archivo no-imagen | file.mimetype=text/plain | 400 (FileValidationPipe) |
| 6 | Upload con archivo >10MB | file.size=11MB | 400 (FileValidationPipe) |
| 7 | Upload con code inválido (espacios) | code="PROD 001" | 400 (DTO validation) |
| 8 | Upload sin archivo | body sin file | 400 |
| 9 | Upload con folder configurado | env CLOUDINARY_PRODUCTS_FOLDER=productos | publicId guardado: "productos/PROD-001" |
| 10 | Upload, Cloudinary falla | mock error | 500, producto NO modificado en DB |

**Mocks necesarios**:
- Mock de `CloudinaryService.uploadImage()` y `.deleteImage()`
- No tocar Cloudinary real en tests

---

## Frontend

### 1. API Helper

**Archivo**: `src/helpers/apis/products/products-api.ts`

```typescript
// Nueva función:
// uploadImageByCode(file: File, code: string, replace: boolean)
//   → POST /api/product/upload-image-by-code
//   Construye FormData con file, code, replace
//   Retorna: { code: string, publicId: string }
//   En error: lanza con el mensaje del backend
```

### 2. Interfaces

**Archivo**: `src/interfaces/products/products-response.ts`

```typescript
// UploadImageResult {
//   file: File
//   code: string
//   status: 'pending' | 'validating' | 'ready' | 'warning' | 'error' |
//           'uploading' | 'success' | 'failed'
//   product?: { id, name, hasImage }   ← resultado de validación
//   error?: string                      ← mensaje de error
//   publicId?: string                   ← solo si status === 'success'
// }
```

### 3. Componentes

**Estructura**:
```
src/components/product/bulk-images/
├── ModalBulkImageUpload.tsx     ← Modal principal con steps
├── StepDropZone.tsx              ← Paso 1: drag & drop
├── StepPreview.tsx               ← Paso 2: tabla validación
├── StepProgress.tsx              ← Paso 3: progreso + resultado
└── useBulkImageUpload.ts         ← Hook con la lógica
```

### 4. Hook: `useBulkImageUpload`

**Estado**:
```
- step: 'dropzone' | 'preview' | 'progress' | 'result'
- items: UploadImageResult[]
- replaceExisting: boolean
- isUploading: boolean
- progress: { done: number, total: number }
```

**Acciones**:
```
- handleFiles(files: File[]):
    1. Filtrar por tipo y tamaño (validación local)
    2. Para cada archivo: extraer code = filename sin extensión
    3. Validar formato del code (regex Cloudinary)
    4. Construir items[] con status: 'validating'
    5. Llamar resolveProducts() para validar contra backend

- resolveProducts():
    1. Extraer todos los codes de items[]
    2. Llamar a un endpoint de validación rápida:
       GET /product/codeName → ya existe, devuelve [{code, name}]
    3. Construir Map<code, productInfo>
    4. Para cada item: setear status según si existe + tiene imagen
       - existe sin imagen → 'ready'
       - existe con imagen → 'warning'
       - no existe → 'error'
    5. Avanzar a step 'preview'

- toggleReplaceExisting(value):
    Actualiza items con status 'warning' → 'ready' (si replace=true)
    O viceversa

- excludeItem(index):
    Marca un item específico como excluido

- startUpload():
    1. Filtrar items con status 'ready' (incluyendo warning si replaceExisting)
    2. Avanzar a step 'progress'
    3. Subir con concurrencia limitada (5 paralelo) usando Promise pool
    4. Por cada archivo:
       - status: 'uploading'
       - try uploadImageByCode(file, code, replaceExisting)
       - status: 'success' o 'failed' con error message
       - actualizar progress
    5. Al terminar: avanzar a step 'result'

- reset(): vuelve a step 'dropzone', limpia items
```

### 5. Concurrencia controlada (Promise pool)

Para no abrumar el backend con 200 requests simultáneas, usamos un pool simple:

```typescript
// Pseudocódigo de un Promise pool simple
// async function pool<T>(items: T[], concurrency: number, worker: (item: T, index: number) => Promise<void>) {
//   const queue = [...items.entries()]
//   const workers = Array(concurrency).fill(null).map(async () => {
//     while (queue.length > 0) {
//       const next = queue.shift()
//       if (!next) break
//       const [index, item] = next
//       await worker(item, index)
//     }
//   })
//   await Promise.all(workers)
// }
```

### 6. StepDropZone

- Zona drag & drop con borde punteado (estilo coherente con `ImageUpload.tsx` existente)
- `accept="image/jpeg,image/png,image/webp"`
- `multiple` en el input
- Al recibir archivos → llamar `handleFiles()` del hook
- Texto de ayuda visible:
  > "Arrastrá tus imágenes acá. El nombre del archivo debe ser igual al código del producto.
  > Ejemplo: PROD-001.jpg para el producto PROD-001"

### 7. StepPreview

- Tabla con columnas: archivo, code detectado, producto, estado, acción
- Filas coloreadas según status:
  - `ready` → verde claro, ✓ "Listo"
  - `warning` → amarillo, ⚠ "Ya tiene imagen"
  - `error` → rojo, ✗ con mensaje de error
- Footer con counts: "X listos, Y advertencias, Z errores"
- Checkbox global: "☐ Reemplazar imágenes existentes" (cuando se activa, las warnings pasan a ready)
- Botones: "Volver" (vuelve a dropzone) | "Subir N imágenes" (deshabilitado si N=0)

### 8. StepProgress

- Barra de progreso global: "Subiendo X de Y..."
- Lista compacta de archivos con estado individual:
  - ⏳ Subiendo
  - ✓ Subido
  - ✗ Error: {message}
- Cuando termina: cambia a vista de resultado
  - Cards de resumen: subidas / omitidas / errores
  - Lista colapsable de cada categoría
  - Botón "Cerrar" → cierra modal + recarga productos

### 9. Integración en página de productos

**Archivo**: `src/app/dashboard/productos/page.tsx`

- Agregar `<ButtonBulkImageUpload />` en la barra de acciones, junto a los otros botones
- Al cerrar el modal con cambios → forzar reload de productos (window.location.reload o refresh de Next.js)

---

## Manejo de Errores

### En el backend

| Error | HTTP | Comportamiento |
|-------|------|----------------|
| Producto no existe | 404 | Mensaje claro con el code |
| Producto ya tiene imagen + replace=false | 409 | Mensaje sugiriendo activar replace |
| Archivo no es imagen | 400 | FileValidationPipe |
| Archivo >10MB | 400 | FileValidationPipe |
| code con caracteres inválidos | 400 | DTO validation |
| Cloudinary timeout | 500 | DB NO se modifica |
| Cloudinary 401 (creds malas) | 500 | DB NO se modifica |
| DB error al guardar publicId | 500 | Considerar rollback de Cloudinary (eliminar imagen recién subida) |

### En el frontend

| Error | Manejo |
|-------|--------|
| Network error en un upload individual | Marcar item como failed, continuar con los demás |
| Backend devuelve 4xx | Marcar como failed con el mensaje del backend |
| Backend devuelve 5xx | Marcar como failed, opción de reintentar |
| Usuario cierra modal mid-upload | Confirmación: "Hay uploads en progreso, ¿cancelar?" |

---

## Consideración: rollback parcial en Cloudinary

**Problema**: Si subimos a Cloudinary OK pero la actualización en DB falla, queda una imagen huérfana en Cloudinary.

**Opciones**:
- **A. Ignorar**: Las imágenes huérfanas no causan problemas funcionales, ocupan algo de storage. Para 10 personas, despreciable.
- **B. Try/catch con cleanup**: Si el save en DB falla, llamar a `cloudinary.deleteImage(publicId)` para limpiar. Más complejo pero más limpio.

**Recomendación**: Opción B, es solo unas líneas más y evita basura acumulada.

```
// Pseudocódigo del wrapper
try {
  uploadResult = await cloudinary.upload(...)
} catch (e) {
  throw e // nada que limpiar
}
try {
  await productRepo.save(product)
} catch (e) {
  await cloudinary.deleteImage(uploadResult.public_id) // cleanup
  throw e
}
```

---

## Orden de Implementación

```
1. Backend
   ├── Verificar/ajustar CloudinaryService.uploadImage() para soportar public_id + overwrite
   ├── DTO UploadImageByCodeDto
   ├── ProductService.uploadImageByCode() + tests unitarios
   ├── Endpoint POST /product/upload-image-by-code
   └── Tests e2e del endpoint

2. Frontend
   ├── Interface UploadImageResult
   ├── API helper uploadImageByCode()
   ├── Hook useBulkImageUpload (con Promise pool)
   ├── StepDropZone
   ├── StepPreview
   ├── StepProgress
   ├── ModalBulkImageUpload
   └── Integrar botón en página de productos
```

---

## Notas Técnicas

- **Sin migración de DB**: No hay cambios de esquema
- **Reusa `getComboProducts()`**: Para validar codes en el frontend, usamos el endpoint existente `/product/codeName` que ya devuelve `{code, name}[]`. No necesitamos endpoint nuevo de validación.
- **Concurrencia 5**: Balance entre velocidad y no saturar. Configurable en una constante si después hay que tunearlo.
- **Tamaño 10 MB**: Cloudinary plan free permite hasta 10 MB por imagen, alineamos con eso
- **Folder configurable**: `CLOUDINARY_PRODUCTS_FOLDER` env var. Si no está → raíz de Cloudinary.
- **Reusable**: El endpoint `/upload-image-by-code` también podría usarse desde otros flujos en el futuro (ej: botón "subir imagen" desde el detalle de un producto)

---

## Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| Usuario sube archivos con nombres con espacios | Alta | Medio | Validación frontend con sugerencia de normalización |
| Códigos de producto con caracteres no válidos para Cloudinary | Media | Alto | Validar formato del `code` al CREAR producto (esto es deuda de otros módulos, no de este) |
| Subida lenta para 200 archivos grandes | Media | Bajo | Concurrencia 5, progreso visible, usuario sabe que tarda |
| Imagen subida pero DB falla → huérfana en Cloudinary | Baja | Bajo | Cleanup en catch (Opción B del rollback) |
| Usuario cierra el navegador a mitad del upload | Media | Bajo | Las que ya se subieron quedan persistidas. Las demás se pueden retomar en otra sesión. |
