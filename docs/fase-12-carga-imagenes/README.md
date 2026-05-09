# Fase 12 — Carga Masiva de Imágenes

> **Estado**: ✅ Completada  
> **Fecha**: 2026-04-27

## Descripción
Permite al administrador subir múltiples imágenes de productos en una sola operación, asociando automáticamente cada imagen al producto correspondiente mediante el nombre del archivo (que debe coincidir con el `code` del producto).

## Documentación
- [PRD.md](./PRD.md) — Requerimientos y funcionalidad
- [TDD.md](./TDD.md) — Diseño técnico

## Funcionalidades implementadas

### Backend
- **Endpoint**: `POST /api/product/upload-image-by-code`
- **Auth**: Admin only
- **Body**: `multipart/form-data` con `file`, `code`, `replace`
- **Lógica**:
  - Valida archivo (tipo imagen, máximo 10MB)
  - Busca producto por código (debe estar activo)
  - Si no existe → 404
  - Si existe y ya tiene imagen + replace=false → 409 Conflict
  - Si existe y ya tiene imagen + replace=true → elimina anterior, sube nueva
  - Subida a Cloudinary con `public_id = code`
  - Cleanup automático: si DB falla después de subir a Cloudinary, elimina la imagen huérfana

### Frontend
- **Botón**: "Subir imágenes" en página de productos
- **Modal con 3 pasos**:
  1. **Drop zone**: Drag & drop múltiples archivos
  2. **Preview**: Tabla con validación (producto existe, ya tiene imagen, error)
  3. **Progress**: Barra de progreso con uploads en paralelo (5 concurrentes)
- **Concurrencia**: Promise pool con 5 workers en paralelo
- **Resumen final**: Subidas, omitidas, errores

## Archivos creados/modificados

### Backend
- `src/cloudinary/dto/upload-options.dto.ts` — Agregado `public_id` y `overwrite`
- `src/product/dto/upload-image-by-code.dto.ts` — Nuevo DTO
- `src/product/product.service.ts` — Método `uploadImageByCode()`
- `src/product/product.controller.ts` — Endpoint `POST upload-image-by-code`
- `src/product/product.module.ts` — Importa `CloudinaryModule`

### Frontend
- `src/helpers/apis/products/products-api.ts` — Función `uploadImageByCode()`
- `src/interfaces/products/products-response.ts` — Tipos `UploadImageResult`, `UploadImageStatus`
- `src/components/product/bulk-images/useBulkImageUpload.ts` — Hook con Promise pool
- `src/components/product/bulk-images/ModalBulkImageUpload.tsx` — Modal 3 pasos
- `src/components/product/bulk-images/ButtonBulkImageUpload.tsx` — Botón integrador
- `src/app/dashboard/productos/page.tsx` — Integra botón en página

## Tests
- No se agregaron tests unitarios nuevos (siguiendo patrón del proyecto)
- Build exitoso: backend ✅, frontend ✅

## Costos
- Solo Cloudinary (ya existente)
- Sin costos adicionales de infraestructura
