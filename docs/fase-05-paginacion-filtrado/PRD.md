# TDD — Fase 5: Paginación y Filtrado Server-Side

## Referencia
- **PRD**: `docs/PRD.md` → Gaps de Lógica de Negocio #5 y #6

---

## Problema
Todos los endpoints GET devuelven listas completas sin paginación ni filtrado. Con datos crecientes esto es insostenible.

## Scope
Aplicar paginación + búsqueda server-side a los módulos con listados grandes:
- Products
- Clients
- Sales
- Lots
- Services

Módulos con pocos registros (roles, features, marcas, presentaciones, proveedores, categorías) se dejan sin paginar — no lo justifican.

---

## Pieza 1: Backend — PaginationDto genérico

### 1.1 DTO común: `common/dto/pagination.dto.ts`
```typescript
class PaginationDto {
  @IsOptional() @IsPositive() @Type(() => Number)
  page?: number = 1;

  @IsOptional() @IsPositive() @Max(100) @Type(() => Number)
  limit?: number = 10;

  @IsOptional() @IsString()
  search?: string;
}
```

### 1.2 Response genérica
```typescript
interface PaginatedResponse<T> {
  items: T[];
  meta: {
    page: number;
    limit: number;
    totalItems: number;
    totalPages: number;
  };
}
```

### 1.3 Módulos a modificar

#### ProductService.findAll(pagination)
- **Búsqueda**: por `name` o `code` (ILIKE)
- **Query**: `WHERE isActive = true AND (name ILIKE '%search%' OR code ILIKE '%search%')`
- **Paginación**: `SKIP`, `TAKE`
- **Mantener**: cálculo de stock por producto

#### ClientesService.findAll(pagination)
- **Búsqueda**: por `name`, `apat` o `dni` (ILIKE)
- **Paginación**: SKIP/TAKE

#### SaleService.findAll(pagination)
- **Búsqueda**: por nombre de cliente (JOIN + ILIKE)
- **Paginación**: SKIP/TAKE
- **Mantener**: relación parentClient, order date DESC

#### LotService.findAll(pagination)
- **Búsqueda**: por nombre de producto (JOIN parentProduct + ILIKE)
- **Paginación**: SKIP/TAKE

#### ServicesService.findAll(pagination)
- **Búsqueda**: por matrícula de automóvil (JOIN + ILIKE)
- **Paginación**: SKIP/TAKE

### Casos de test por módulo

| # | Caso | Esperado |
|---|------|----------|
| 1 | Sin parámetros | Página 1, limit 10 por defecto |
| 2 | page=2, limit=5 | Offset 5, toma 5 |
| 3 | search="term" | Resultados filtrados |
| 4 | search sin resultados | items vacío, totalItems 0 |
| 5 | Meta correcta | totalPages = ceil(totalItems/limit) |

---

## Pieza 2: Frontend — Adaptar DataTables

### 2.1 Cambios en API helpers
Cada helper que llama a findAll ahora pasa query params:
```typescript
getProducts(token, page?, limit?, search?) →
  GET /api/product?page=1&limit=10&search=term
```

### 2.2 Cambios en páginas (server components)
Las páginas ahora reciben `searchParams` de Next.js:
```typescript
export default async function Page({ searchParams }) {
  const { page = '1', limit = '10', search = '' } = await searchParams;
  const result = await getProducts(token, +page, +limit, search);
  // result = { items: [...], meta: { page, limit, totalItems, totalPages } }
}
```

### 2.3 Componente Pagination reutilizable
Nuevo componente `components/ui/Pagination.tsx`:
- Botones: Primera, Anterior, números de página, Siguiente, Última
- Props: `{ currentPage, totalPages, basePath }`
- Usa `Link` con query params para navegación (no client-side state)

### 2.4 Search input en DataTables
Cambiar el filtro client-side por un input que navega con query param:
- Debounce de 300ms
- Al escribir: `router.push('?search=term&page=1')`
- El filtro client-side del DataTable se REMUEVE (el server ya filtra)

### Casos funcionales

| # | Caso | Esperado |
|---|------|----------|
| 1 | Primera carga | 10 items, paginación muestra total |
| 2 | Click página 2 | URL cambia, datos de página 2 |
| 3 | Buscar "juan" | Filtra server-side, resetea a página 1 |
| 4 | Sin resultados | Mensaje "No se encontraron resultados" |

---

## Orden de implementación

```
1. Backend: PaginationDto genérico
2. Backend: aplicar a ProductService + tests
3. Backend: aplicar a ClientesService + tests
4. Backend: aplicar a SaleService + tests
5. Backend: aplicar a LotService + tests
6. Backend: aplicar a ServicesService + tests
7. Frontend: componente Pagination
8. Frontend: actualizar API helpers con params
9. Frontend: actualizar páginas con searchParams + Pagination
10. Commits atómicos
```
