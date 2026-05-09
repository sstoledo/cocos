# TDD — Ventas

> Fase 1 — Checkout transaccional, historial de ventas y devoluciones

---

## Backend — Checkout Transaccional

---

## Método bajo test

`SaleService.checkout(checkoutDto: CheckoutDto)`

### Input

```typescript
{
  clientId: string;          // UUID del cliente
  items: [
    {
      productCode: string;   // código único del producto
      quantity: number;       // cantidad a vender (>= 1)
      priceUnit: number;     // precio unitario (> 0)
      lotId?: string;        // UUID del lote específico (opcional, FIFO si no viene)
    }
  ]
}
```

### Output (éxito)

```typescript
{
  sale: Sale;                // venta creada con total calculado
  details: DetailSale[];     // líneas de detalle
  departureLots: DepartureLot[]; // registros de descuento de stock
  warnings: Warning[];       // alertas de margen bajo (informativo, no bloquea)
}

interface Warning {
  productCode: string;
  priceUnit: number;
  lastPriceBuy: number;
  marginPercent: number;
  message: string;
}
```

### Reglas de negocio
1. El cliente debe existir y estar activo
2. Cada producto debe existir y estar activo
3. El stock disponible (SUM de lotes activos) debe ser >= quantity solicitada
4. Si no hay stock suficiente → rechazo TOTAL (no parcial)
5. Stock se descuenta FIFO (lote más viejo primero) salvo que venga `lotId`
6. Si viene `lotId`, se descuenta SOLO de ese lote (debe tener stock suficiente)
7. Total = SUM(quantity * priceUnit) de todos los items
8. Todo dentro de una transacción — rollback si cualquier paso falla
9. Items vacíos → rechazo inmediato
10. **Validación de márgenes**: Si `Product.lastPriceBuy > 0`, calcular `margin = ((priceUnit - lastPriceBuy) / priceUnit) * 100`. Si `margin < 10%`, incluir warning en la respuesta (no bloquea la venta)
11. **Precio negativo o cero**: `priceUnit` debe ser > 0 (ya validado por DTO)

---

## Casos de test

### 1. Happy path — FIFO
- **Input**: 1 item, quantity 5, 2 lotes disponibles (viejo: 10, nuevo: 20)
- **Esperado**: Sale creada, stock descontado del lote viejo, total = 5 * priceUnit
- **Verificaciones**: transacción committed, release llamado

### 2. FIFO con múltiples lotes
- **Input**: 1 item, quantity 12, lotes (viejo: 10, nuevo: 20)
- **Esperado**: lote viejo agotado (10 → 0), lote nuevo pierde 2 (20 → 18)
- **Verificaciones**: lotRepository.find ordenado por dateEntry ASC

### 3. Lote específico (lotId)
- **Input**: 1 item con lotId apuntando al lote nuevo
- **Esperado**: stock descontado SOLO del lote especificado, transacción committed

### 4. Cliente no encontrado
- **Input**: clientId inexistente
- **Esperado**: NotFoundException, transacción rollback + release

### 5. Producto no encontrado
- **Input**: productCode inexistente, cliente válido
- **Esperado**: NotFoundException, transacción rollback

### 6. Stock insuficiente
- **Input**: quantity 100, stock total disponible 2
- **Esperado**: BadRequestException con mensaje de stock, transacción rollback

### 7. Cálculo de total con múltiples items
- **Input**: 2 items (qty 2 * $100 + qty 3 * $50)
- **Esperado**: total = 350 en el sale creado

### 8. Rollback en error inesperado
- **Input**: happy path setup pero save falla con error de DB
- **Esperado**: error propagado, rollback + release llamados

### 9. Items vacíos
- **Input**: items = []
- **Esperado**: BadRequestException inmediata (sin abrir transacción)

### 10. Margen saludable (sin warning)
- **Input**: 1 item, priceUnit = 25.00, Product.lastPriceBuy = 15.00
- **Esperado**: margin = 40%, no hay warnings en la respuesta

### 11. Margen bajo (con warning)
- **Input**: 1 item, priceUnit = 25.00, Product.lastPriceBuy = 23.00
- **Esperado**: margin = 8%, respuesta incluye warning con productCode y marginPercent
- **Verificación**: La venta SE CREA IGUAL (el warning es informativo)

### 12. Margen cero (con warning)
- **Input**: 1 item, priceUnit = 25.00, Product.lastPriceBuy = 25.00
- **Esperado**: margin = 0%, respuesta incluye warning

### 13. Producto sin costo registrado (sin warning)
- **Input**: 1 item, priceUnit = 25.00, Product.lastPriceBuy = 0
- **Esperado**: No se calcula margen, no hay warnings (no hay datos para comparar)

### 14. Múltiples items, uno con margen bajo
- **Input**: 2 items (A: margin 40%, B: margin 5%)
- **Esperado**: Warning solo para el item B

---

## DTO Validation (class-validator)

| Campo | Validación | Error si falla |
|-------|-----------|----------------|
| clientId | @IsUUID, @IsNotEmpty | 400 Bad Request |
| items | @IsArray, @ArrayMinSize(1) | 400 Bad Request |
| items[].productCode | @IsString, @IsNotEmpty | 400 Bad Request |
| items[].quantity | @IsNumber, @Min(1) | 400 Bad Request |
| items[].priceUnit | @IsNumber, @IsPositive | 400 Bad Request |
| items[].lotId | @IsUUID, @IsOptional | 400 Bad Request (si viene mal) |


---

## Frontend — Integración y UI


---

## Scope

Dos piezas:
1. **Conectar el flujo de proforma al backend** (checkout real)
2. **Página de historial de ventas** (`/dashboard/ventas`)

---

## Pieza 1: Checkout real desde Proforma

### Cambios necesarios

#### 1.1 CartItem necesita `code`
- **Estado actual**: `CartItem` = `{ id, name, price, quantity, stock }`
- **Cambio**: agregar `code: string` al interface
- **Impacto**: `ProductActions.tsx` debe pasar `code` al `addToCart`
- **Origen del dato**: `ProductsCatalogoResponse.code` (ya disponible en el catálogo)

#### 1.2 API helper para checkout
- **Archivo nuevo**: `helpers/apis/sale/sale-api.ts`
- **Función**: `checkout(token, data)` → `POST /api/sale/checkout`
- **Input**:
  ```typescript
  {
    clientId: string;
    items: Array<{
      productCode: string;
      quantity: number;
      priceUnit: number;
    }>
  }
  ```
- **Output**: `{ sale, details, departureLots }` (extraído de `response.data`)

#### 1.3 ProformaPage — conectar handleConfirmPurchase
- **Estado actual**: `handleConfirmPurchase` solo limpia el carrito
- **Cambio**:
  1. Mapear `cart` a formato checkout: `cart.map(item => ({ productCode: item.code, quantity: item.quantity, priceUnit: item.price }))`
  2. Llamar `checkout(token, { clientId: selectedClientId, items })`
  3. Si éxito: SweetAlert success → limpiar carrito → redirect a `/dashboard/ventas`
  4. Si error: SweetAlert error con mensaje del backend (stock insuficiente, etc.)
  5. Mostrar loading state en botón mientras se procesa

#### 1.4 Interfaces nuevas
```typescript
interface CheckoutRequest {
  clientId: string;
  items: CheckoutItem[];
}

interface CheckoutItem {
  productCode: string;
  quantity: number;
  priceUnit: number;
  lotId?: string;
}

interface CheckoutResponse {
  sale: { id: string; total: number; date: string };
  details: Array<{ id: string; codeProduct: string; quantity: number; priceUnit: number }>;
}
```

### Casos de test (funcionales)

| # | Caso | Input | Resultado esperado |
|---|------|-------|--------------------|
| 1 | Checkout exitoso | carrito con items + cliente seleccionado | Sale creada, carrito limpio, redirect a /ventas |
| 2 | Stock insuficiente | producto con qty > stock real | Error mostrado, carrito intacto |
| 3 | Sin cliente | confirmar sin seleccionar cliente | Botón deshabilitado (ya implementado) |
| 4 | Carrito vacío | ir a proforma sin items | Mensaje "no hay productos" (ya implementado) |
| 5 | Error de red | backend caído | SweetAlert error genérico |

---

## Pieza 2: Página de historial `/dashboard/ventas`

### Backend necesario (endpoints existentes)
- `GET /api/sale` — lista todas las ventas activas
- **Faltante**: no trae relación con cliente ni detalles

### Backend — mejoras necesarias antes del frontend

#### 2.1 SaleService.findAll() mejorado
- Incluir relación `parentClient` (nombre del cliente)
- Incluir relación con DetailSale para contar items

#### 2.2 SaleService.findOne() mejorado
- Incluir `parentClient`
- Incluir DetailSales con producto (nombre)

### Frontend — componentes

#### 2.3 API helper
- `getSales(token)` → `GET /api/sale`
- `getSaleById(token, id)` → `GET /api/sale/:id`

#### 2.4 Página `/dashboard/ventas`
- **DataTable** con columnas:
  - Fecha (formateada)
  - Cliente (nombre)
  - Total (formateado con $)
  - Cantidad de items
  - Acciones: ver detalle
- **Modal detalle de venta**:
  - Info del cliente
  - Tabla de items (producto, cantidad, precio unitario, subtotal)
  - Total
- **Botón "Nueva Venta"** → redirect a `/dashboard/productos` (para llenar carrito)

#### 2.5 Hook `useSales`
- Patrón igual que `useClients`, `useProducts`, etc.
- Fetch token de cookie, loading/error state, retorna `{ sales, loading, error }`

#### 2.6 Interfaces
```typescript
interface SaleResponse {
  id: string;
  date: string;
  total: number;
  clientName: string;
  isActive: boolean;
}

interface SaleDetailResponse {
  id: string;
  date: string;
  total: number;
  client: { id: string; name: string; dni: string };
  details: Array<{
    id: string;
    productName: string;
    codeProduct: string;
    quantity: number;
    priceUnit: number;
  }>;
}
```

### Casos de test (funcionales)

| # | Caso | Resultado esperado |
|---|------|--------------------|
| 1 | Historial con ventas | Tabla renderiza ventas con fecha, cliente, total |
| 2 | Historial vacío | Mensaje "No hay ventas registradas" |
| 3 | Ver detalle | Modal muestra items de la venta con subtotales |
| 4 | Nueva venta | Redirect a /dashboard/productos |

---

## Orden de implementación

```
1. CartItem + code (mínimo cambio, desbloquea todo)
2. Interfaces de checkout y ventas
3. API helper checkout + getSales
4. Conectar ProformaPage al backend
5. Backend: mejorar findAll/findOne con relaciones
6. Página de historial de ventas
7. Hook useSales + DataTable + Modal detalle
```
