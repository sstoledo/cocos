# TDD — Carga Masiva de Productos

## Arquitectura

```
Frontend (CSV → JSON)          Backend (JSON → DB)
┌─────────────────────┐       ┌──────────────────────────┐
│ papaparse            │       │ POST /api/product/bulk    │
│ CSV → rows[]         │       │                          │
│ name→UUID resolver   │──────▶│ BulkCreateProductDto     │
│ preview table        │       │ validate each item       │
│ error highlighting   │       │ transaction insert       │
└─────────────────────┘       │ return created + errors  │
                              └──────────────────────────┘
```

**Decisión clave**: El CSV se parsea en el FRONTEND. El backend recibe JSON puro. Esto porque:
1. No necesitamos librería CSV en el backend
2. El frontend puede resolver nombres→UUIDs usando combos ya cargados
3. El usuario ve previsualización antes de enviar

---

## Backend

### 1. DTO: `BulkCreateProductDto`

**Archivo**: `src/product/dto/bulk-create-product.dto.ts`

```typescript
// BulkProductItemDto — cada item del array
// Campos: code (string, required), name (string, required),
//   description (string, optional), price (number, positive, required),
//   idProvider (UUID, required), idCategory (UUID, required),
//   idPresentacion (UUID, required)
//
// NOTA: NO incluye `publicId`. Todos los productos del bulk se crean con
// publicId: null. La asociación con imágenes se hace después vía la feature
// futura de sincronización (Cloudinary public_id == product code).

// BulkCreateProductDto — wrapper
// Campo: items (array de BulkProductItemDto, min 1, max 500)
```

### 2. Servicio: `ProductService.bulkCreate()`

**Archivo**: `src/product/product.service.ts`

**Lógica:**
```
1. Pre-cargar sets de validación (1 query cada uno):
   - existingCodes: Set<string> ← SELECT code FROM product WHERE isActive = true
   - validProviders: Set<string> ← SELECT id FROM provider WHERE isActive = true
   - validCategories: Set<string> ← SELECT id FROM category WHERE isActive = true
   - validPresentaciones: Set<string> ← SELECT id FROM presentacion WHERE isActive = true

2. Validar cada item:
   - code no vacío, no duplicado en batch, no existe en DB
   - price > 0
   - idProvider existe en validProviders
   - idCategory existe en validCategories
   - idPresentacion existe en validPresentaciones
   - Acumular errores por fila (row index + array de mensajes)

3. Separar: validItems[] vs errorItems[]

4. Si validItems.length === 0 → throw BadRequestException con todos los errores

5. Transacción:
   - queryRunner.startTransaction()
   - INSERT validItems usando queryRunner.manager.save(Product, validItems)
   - queryRunner.commitTransaction()

6. Retornar: { created: validItems.length, errors: errorItems }
```

**Performance**: Pre-cargar los sets evita N+1 queries. Un solo INSERT para todos los items válidos.

### 3. Controller: nuevo endpoint

**Archivo**: `src/product/product.controller.ts`

```
POST /product/bulk
@Auth(ValidRoles.admin)
@HttpCode(HttpStatus.CREATED)
Body: BulkCreateProductDto
→ productService.bulkCreate(dto)
```

**Nota**: La ruta `/product/bulk` debe registrarse ANTES de `/product/:id` para evitar conflicto de rutas.

### 4. Tests backend (e2e conceptuales)

| # | Caso | Input | Expected |
|---|------|-------|----------|
| 1 | Bulk exitoso | 3 items válidos | 201, created: 3, errors: [] |
| 2 | Algunos inválidos | 3 válidos + 2 con code duplicado | 201, created: 3, errors: 2 |
| 3 | Todos inválidos | 3 items con provider inexistente | 400, created: 0, errors: 3 |
| 4 | Code duplicado en batch | 2 items con mismo code | 201, created: 1, errors: 1 |
| 5 | Code ya existe en DB | Item con code existente | errors incluye "código ya existe" |
| 6 | Price negativo | Item con price: -5 | Falla validación DTO |
| 7 | Array vacío | items: [] | 400 (min 1) |
| 8 | Más de 500 items | 501 items | 400 (max 500) |
| 9 | Campos faltantes | Item sin name | Falla validación DTO |

---

## Frontend

### 1. Librería CSV

**Instalar**: `papaparse` (sin tipos incluidos, agregar `@types/papaparse`)

```bash
npm install papaparse
npm install -D @types/papaparse
```

### 2. API Helper

**Archivo**: `src/helpers/apis/products/products-api.ts`

```typescript
// Nueva función:
// bulkCreateProducts(items: BulkProductItem[]) → POST /api/product/bulk
// Retorna: { created: number, errors: BulkError[] }
```

### 3. Interfaces

**Archivo**: `src/interfaces/products/products-response.ts`

```typescript
// Nuevas interfaces:
// BulkProductItem — item parseado del CSV (con UUIDs ya resueltos)
// BulkProductRow — fila cruda del CSV (con nombres legibles)
// BulkCreateResponse — { created: number, errors: BulkError[] }
// BulkError — { row: number, code: string, errors: string[] }
```

### 4. Componentes

**Estructura de archivos:**
```
src/components/product/bulk/
├── ModalBulkImport.tsx       ← Modal principal (3 pasos)
├── StepUpload.tsx            ← Paso 1: zona de drop + file input
├── StepPreview.tsx           ← Paso 2: tabla con preview + errores
├── StepResult.tsx            ← Paso 3: resumen final
└── useBulkImport.ts          ← Hook con lógica de estado
```

### 5. Hook: `useBulkImport`

**Responsabilidades:**
```
Estado:
- step: 'upload' | 'preview' | 'result'
- rows: BulkProductRow[]        ← filas parseadas del CSV
- resolvedItems: BulkProductItem[] ← filas con UUIDs resueltos
- clientErrors: Map<number, string[]>  ← errores detectados en frontend
- serverResult: BulkCreateResponse | null
- isLoading: boolean

Acciones:
- parseFile(file: File) → usa papaparse, setea rows, avanza a preview
- resolveNames() → traduce nombres a UUIDs usando combos ya cargados
- validateClient() → validaciones que se pueden hacer sin backend
- submit() → llama bulkCreateProducts(), setea serverResult, avanza a result
- reset() → vuelve al paso 1
- downloadTemplate() → genera y descarga CSV plantilla
```

### 6. Flujo de resolución nombres → UUIDs

```
CSV del usuario tiene:              Backend espera:
  providerCode: "PROV-001"    →      idProvider: "uuid-xxx"
  categoryName: "Filtros"      →      idCategory: "uuid-yyy"
  presentacionName: "Unidad"   →      idPresentacion: "uuid-zzz"
```

**Resolución:**
1. Cargar combos al abrir modal: providers (code→id), categories (name→id), presentaciones (name→id)
2. Para cada fila: buscar match en los mapas
3. Si no hay match → marcar fila como error con mensaje "Proveedor 'X' no encontrado"

### 7. StepUpload

- Zona de drag & drop con borde punteado
- Acepta solo `.csv`
- Botón "Descargar plantilla" que genera:
  ```
  code,name,description,price,providerCode,categoryName,presentacionName
  ```
- Al seleccionar archivo → `parseFile()` → avanza automáticamente a preview

### 8. StepPreview

- Tabla con columnas: #, code, name, price, provider, category, presentacion, estado
- Filas con error: fondo rojo claro, columna estado muestra mensajes de error
- Filas válidas: fondo verde claro, columna estado muestra checkmark
- Footer: "X filas válidas de Y total"
- Botones: "Volver" (step upload) | "Importar X productos" (submit)

### 9. StepResult

- Card con icono de éxito/error
- "Se crearon X productos exitosamente"
- Si hay errores: tabla colapsable con las filas que fallaron y sus errores
- Botones: "Importar otro archivo" (reset) | "Cerrar" (cierra modal + recarga productos)

---

## Orden de Implementación

```
1. Backend
   ├── DTO (bulk-create-product.dto.ts)
   ├── Service method (bulkCreate)
   └── Controller endpoint (POST /product/bulk)

2. Frontend
   ├── npm install papaparse @types/papaparse
   ├── Interfaces (BulkProductItem, BulkProductRow, etc.)
   ├── API helper (bulkCreateProducts)
   ├── Hook (useBulkImport)
   ├── StepUpload
   ├── StepPreview
   ├── StepResult
   ├── ModalBulkImport
   └── Integrar botón en página de productos
```

---

## Notas Técnicas

- **Sin migración**: No hay cambios de esquema, solo nuevo endpoint
- **publicId siempre null en bulk**: El campo no aparece en el DTO ni en el CSV. Todos los productos creados vía bulk tienen `publicId: null`. La asociación con imágenes ocurre después vía feature de sincronización Cloudinary↔productos (por convención: el `public_id` en Cloudinary == `code` del producto).
- **Límite 500**: Validado tanto en DTO (backend) como en UI (frontend)
- **Encoding**: papaparse maneja UTF-8 por defecto
- **Errores parciales**: El backend inserta lo válido y reporta lo inválido. No es "todo o nada" por defecto.
