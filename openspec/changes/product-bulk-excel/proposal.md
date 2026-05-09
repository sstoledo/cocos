# Proposal: Bulk Product Creation via Excel Upload (Backend-Only)

## Intent

Currently, bulk product creation is only supported via a JSON array endpoint (`POST /api/product/bulk`). Frontend users who receive product catalogs as Excel files must manually convert them to JSON or use the frontend's CSV import, which requires an extra conversion step. This proposal adds a **backend-only Excel upload endpoint** so users can upload `.xlsx` or `.xls` files directly, reducing friction and eliminating the need for frontend-side Excel parsing or third-party conversion tools.

The backend will handle the full pipeline: parsing the Excel file, resolving foreign keys by name (or accepting UUIDs), validating each row, and reusing the existing bulk creation logic.

## Scope

### In Scope
- New endpoint `POST /api/product/bulk-excel` accepting `multipart/form-data` with a single Excel file
- Permission guard: `PRODUCTS_CREATE`
- File size limit: 5MB; max rows: 500
- Excel parsing library integration (`xlsx` — SheetJS)
- Parse first worksheet only; headers in row 1; skip empty rows
- Column mapping supporting **both UUID-based and name-based FK resolution**:
  - `idProvider` / `providerName` (or `providerCode`)
  - `idCategory` / `categoryName` (or `categoryCode`)
  - `idPresentacion` / `presentacionName` (or `presentacionCode`)
- Core columns: `code`, `name`, `description`, `price`
- Optional columns: `lastPriceBuy`, `marginPercent`
- Validation: same rules as `BulkProductItemDto` + uniqueness within file + DB + FK existence
- Convert parsed rows to `BulkProductItemDto[]` and reuse `ProductService.bulkCreate()`
- Structured response with `totalRows`, `created`, and per-row `errors`
- Partial failures allowed (non-atomic, consistent with existing bulk JSON)

### Out of Scope
- **No frontend changes** — frontend will adapt its existing upload flow to hit the new endpoint
- **No CSV support changes** — CSV import stays as-is
- **No transaction atomicity** — same non-atomic behavior as existing `bulkCreate()`
- **No image upload within Excel** — images must be uploaded separately via existing endpoint
- **No update of existing products via Excel** — create-only; updates are deferred to future work
- **No preview/step wizard** — backend-only processing, single-shot upload

## Approach

### 1. Library Choice: `xlsx` (SheetJS)

| Library | Pros | Cons | Verdict |
|---------|------|------|---------|
| **xlsx (SheetJS)** | Mature, widely used, zero-dependency core, excellent `.xlsx`/`.xls` support, lightweight for read-only use cases, good TypeScript community support | Larger bundle if writing; we only read | **Chosen** — best fit for our read-only, server-side parsing |
| **exceljs** | Streaming API, rich styling support | Heavier dependency tree, slower for simple parsing, more complex API | Overkill for our use case |

We only need to **read** Excel files, not write them. `xlsx` is the industry standard for this, has a simpler API for extracting worksheet data into JSON arrays, and adds minimal overhead.

### 2. Architecture

```
Client (multipart/form-data .xlsx)
  → ProductController.bulkExcel()
    → FileInterceptor + FileValidationPipe (5MB, .xlsx/.xls)
    → ExcelParserService.parse(file.buffer)
      → xlsx.read(buffer) → worksheet_to_json()
    → ProductExcelMapper.map(rows)
      → Normalize headers (case-insensitive, trim)
      → Detect column strategy (UUID vs name-based)
      → Resolve names → UUIDs via Provider/Category/Presentacion repos
    → ProductService.bulkCreate(mappedItems)
      → Existing validation + creation logic
    → Return structured result
```

### 3. FK Resolution Strategy

The mapper will inspect each row and determine the resolution mode per entity:

- **UUID mode**: If `idProvider` / `idCategory` / `idPresentacion` columns are present and non-empty, validate they are valid UUIDs and exist in DB.
- **Name mode**: If `providerName` / `categoryName` / `presentacionName` (or `*Code` variants) are present, query the respective repository by `name` (or `code`) to resolve the UUID.
- **Mixed mode**: Each row can use either mode independently. If both are present, UUID takes precedence.

Pre-load lookup maps for name→UUID resolution to avoid N+1 queries:
```typescript
const providers = await this.providerRepository.find({ select: ['id', 'name'] });
const providerMap = new Map(providers.map(p => [p.name.toLowerCase(), p.id]));
```

### 4. Reuse of `bulkCreate()`

The existing `ProductService.bulkCreate()` already:
- Pre-loads validation sets (existing codes, valid FK UUIDs)
- Validates each item with detailed error collection
- Creates valid items in batch
- Returns `{ created, errors }`

We will **extend** `bulkCreate()` to optionally accept `lastPriceBuy` and `marginPercent`, or create a new `bulkCreateWithExtras()` that delegates to the same core logic. This avoids duplicating validation rules.

### 5. Response Format

The controller will wrap the service result in the standard API response envelope:

```json
{
  "success": true,
  "data": {
    "totalRows": 150,
    "created": 148,
    "errors": [
      { "row": 5, "code": "PROD-005", "errors": ["Categoría 'Filtros' no encontrada"] },
      { "row": 12, "code": "PROD-012", "errors": ["El código ya existe"] }
    ]
  },
  "message": "148 de 150 productos creados exitosamente",
  "metadata": { "timestamp": "...", "path": "/api/product/bulk-excel", "statusCode": 200 }
}
```

## Affected Areas

| Area | Impact | Description |
|------|--------|-------------|
| `src/product/product.controller.ts` | Modified | Add `POST /bulk-excel` endpoint with `FileInterceptor` |
| `src/product/product.service.ts` | Modified | Extend `bulkCreate()` to support optional `lastPriceBuy` / `marginPercent` |
| `src/product/dto/` | New | `bulk-excel-product.dto.ts` — DTOs for Excel upload (if needed for swagger) |
| `src/product/services/excel-parser.service.ts` | New | Parse Excel buffer to raw row objects using `xlsx` |
| `src/product/services/excel-mapper.service.ts` | New | Map raw rows to `BulkProductItemDto`, resolve FKs by name |
| `src/product/product.module.ts` | Modified | Register new services |
| `package.json` | Modified | Add `xlsx` dependency |

## Risks

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| Excel files with malformed/merged cells produce unexpected row counts | Med | Use `xlsx.utils.sheet_to_json(..., { defval: null, blankrows: false })`; validate row count before processing |
| Name-based FK resolution fails due to case sensitivity or accents | Med | Normalize lookups: lowercase + trim; document expected naming in frontend |
| Large Excel files cause memory spikes | Low | 5MB limit + 500 row cap prevents this; `xlsx` reads into memory but 5MB is safe |
| Duplicate codes within file slip through | Low | `bulkCreate()` already maintains `batchCodes` Set for intra-file uniqueness |
| Users upload wrong column headers | Med | Return clear error: "Columna 'providerName' o 'idProvider' requerida"; support flexible header mapping |
| Existing `bulkCreate()` changes break JSON bulk endpoint | Low | Extend, don't replace; keep `BulkProductItemDto` backward-compatible |

## Rollback Plan

1. Revert `package.json` to remove `xlsx` dependency
2. Remove new service files (`excel-parser.service.ts`, `excel-mapper.service.ts`)
3. Remove new endpoint from `ProductController`
4. Revert any changes to `ProductService.bulkCreate()` (if modified)
5. All changes are isolated to the Product module — no DB migrations required

## Dependencies

- `xlsx` npm package (SheetJS)
- No DB schema changes required
- No frontend coordination required (backend-only)

## Success Criteria

- [ ] `POST /api/product/bulk-excel` accepts `.xlsx` and `.xls` files up to 5MB
- [ ] Endpoint requires `PRODUCTS_CREATE` permission
- [ ] Parses first worksheet, headers in row 1, skips empty rows
- [ ] Supports both UUID-based (`idProvider`, `idCategory`, `idPresentacion`) and name-based (`providerName`, `categoryName`, `presentacionName`) columns
- [ ] Validates all rows: required fields, positive price, unique code (file + DB), valid FKs
- [ ] Returns structured response with `totalRows`, `created`, and per-row `errors`
- [ ] Reuses `ProductService.bulkCreate()` for actual creation (or shared validation logic)
- [ ] Partial failures allowed — valid rows are created, invalid rows return error details
- [ ] Returns 400 for: invalid file format, file too large, empty file, >500 rows
- [ ] Existing `POST /api/product/bulk` JSON endpoint remains unchanged and functional
- [ ] Unit tests cover: parser, mapper, controller endpoint, FK resolution
