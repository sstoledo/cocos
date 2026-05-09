# Fase 13 — Carga Masiva de Productos (CSV)

> **Estado**: ✅ Completada  
> **Fecha**: 2026-04-27

## Descripción
Permite al administrador importar múltiples productos desde un archivo CSV, validando datos antes de persistir. El sistema muestra previsualización con errores por fila e inserta solo las filas válidas.

## Documentación
- [PRD.md](./PRD.md) — Requerimientos y funcionalidad
- [TDD.md](./TDD.md) — Diseño técnico

## Funcionalidades implementadas

### Backend
- **Endpoint**: `POST /api/product/bulk`
- **Auth**: Admin only
- **Body**: JSON con array de items
- **Validaciones**:
  - Campos requeridos: code, name, price, idProvider, idCategory, idPresentacion
  - Code único (no existe en DB ni duplicado en batch)
  - Price > 0
  - FKs existen y están activos
- **Respuesta**: `{ created: number, errors: Array<{row, code, errors}> }`
- **Performance**: Pre-carga sets de validación en una query

### Frontend
- **Botón**: "Importar CSV" en página de productos
- **Modal con 3 pasos**:
  1. **Upload**: Drag & drop CSV + descarga de plantilla
  2. **Preview**: Tabla con validación y resolución de nombres→UUIDs
  3. **Result**: Resumen de creados vs errores
- **Resolución de nombres**: providerCode → idProvider, categoryName → idCategory, presentacionName → idPresentacion
- **Librería**: papaparse para parsear CSV en el browser

## Archivos creados/modificados

### Backend
- `src/product/dto/bulk-create-product.dto.ts` — DTOs para bulk create
- `src/product/product.service.ts` — Método `bulkCreate()`
- `src/product/product.controller.ts` — Endpoint `POST /product/bulk`
- `src/product/product.module.ts` — Agregados Provider y Presentacion repositories

### Frontend
- `src/helpers/apis/products/products-api.ts` — Función `bulkCreateProducts()`
- `src/interfaces/products/products-response.ts` — Tipos BulkProductRow, BulkProductItem, BulkError, BulkCreateResponse
- `src/components/product/bulk-import/useBulkImport.ts` — Hook con lógica de CSV
- `src/components/product/bulk-import/ModalBulkImport.tsx` — Modal 3 pasos
- `src/components/product/bulk-import/ButtonBulkImport.tsx` — Botón integrador
- `src/app/dashboard/productos/page.tsx` — Integra botón y carga combos

## Dependencias instaladas
- `papaparse` — Parseo de CSV en el browser
- `@types/papaparse` — Tipos TypeScript

## Tests
- No se agregaron tests unitarios nuevos (siguiendo patrón del proyecto)
- Build exitoso: backend ✅, frontend ✅

## Costos
- Sin costos adicionales
