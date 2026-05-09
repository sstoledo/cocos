# TDD — Fase 4: Registro + Servicios

## Referencia
- **PRD**: `docs/PRD.md` → Módulos 5 y 6

---

## Módulo 5: Registro (Frontend only)

### Descripción
Página pública de registro. Backend `POST /api/auth/register` ya existe.

### Componente: RegisterForm
- **Ruta**: `/auth/nueva-cuenta`
- **Mismo estilo visual que LoginForm** (Card, gradient icon, fonts, dark/light)
- **Campos**: nombre, email, password, confirmar password
- **Validación client-side**:
  - nombre: requerido, min 1 char
  - email: requerido, formato email
  - password: requerido, min 6 chars, must have uppercase + lowercase + number
  - confirmar password: debe coincidir con password
- **Submit**: llama `POST /api/auth/register` con `{ name, email, password }`
- **Éxito**: SweetAlert success → redirect a `/auth/login`
- **Error**: SweetAlert con mensaje del backend (email duplicado, etc.)
- **Link**: "¿Ya tenés cuenta? Iniciá sesión" → `/auth/login`
- **Link en login**: "¿No tenés cuenta? Registrate" → `/auth/nueva-cuenta`

### Casos funcionales

| # | Caso | Esperado |
|---|------|----------|
| 1 | Registro exitoso | SweetAlert success, redirect a login |
| 2 | Email duplicado | SweetAlert error "Email already registered" |
| 3 | Passwords no coinciden | Validación client-side, no llama backend |
| 4 | Password débil | Validación client-side, mensaje de requisitos |

### Orden
```
1. RegisterForm component
2. Reemplazar placeholder en /auth/nueva-cuenta/page.tsx
3. Agregar link cruzado en LoginForm
```

---

## Módulo 6: Servicios (Backend + Frontend)

### Pieza 1: Backend

#### Entidad Service
```typescript
@Entity('service')
class Service {
  id: string;              // UUID
  description: string;     // text, not null
  date: Date;              // date, not null
  cost: number;            // decimal(10,2), not null
  automovilId: string;     // FK → Automovil
  automovil: Automovil;    // ManyToOne
  isActive: boolean;       // default true
  createdAt: Date;         // CreateDateColumn
  updatedAt: Date;         // UpdateDateColumn
}
```

#### DTOs
- `CreateServiceDto`: description (string, required), date (date string, required), cost (number, positive, required), automovilId (UUID, required)
- `UpdateServiceDto`: todos opcionales

#### Endpoints
- `POST /api/services` — crear servicio
- `GET /api/services` — listar activos (con relación automovil → matrícula, modelo, marca)
- `GET /api/services/:id` — detalle
- `GET /api/services/automovil/:automovilId` — servicios de un vehículo
- `PATCH /api/services/:id` — actualizar
- `DELETE /api/services/:id` — soft delete

#### Casos de test — ServiceService

| # | Método | Caso | Esperado |
|---|--------|------|----------|
| 1 | create | datos válidos | servicio creado |
| 2 | findAll | servicios existen | array con matrícula de automóvil |
| 3 | findOne | existe | servicio con relaciones |
| 4 | findOne | no existe | NotFoundException |
| 5 | findByAutomovil | servicios del auto | array filtrado |
| 6 | update | datos válidos | servicio actualizado |
| 7 | update | no existe | NotFoundException |
| 8 | remove | existe | isActive = false |
| 9 | remove | no existe | NotFoundException |

### Pieza 2: Frontend

#### API helpers (`helpers/apis/services/`)
- `getServices(token)` → GET /api/services
- `getServiceById(token, id)` → GET /api/services/:id
- `getServicesByAutomovil(token, automovilId)` → GET /api/services/automovil/:id
- `createService(token, data)` → POST /api/services
- `updateService(token, id, data)` → PATCH /api/services/:id
- `deleteService(token, id)` → DELETE /api/services/:id

#### Interfaces
```typescript
interface ServiceResponse {
  id: string;
  description: string;
  date: string;
  cost: number;
  automovilId: string;
  matricula: string;
  modelo: string;
  marcaName: string;
}

interface ServiceTable {
  id: string;
  date: string;
  matricula: string;
  description: string;
  cost: number;
}

interface ServiceFormInputs {
  description: string;
  date: string;
  cost: number;
  automovilId: string;
}
```

#### Página `/dashboard/servicios`
- DataTable: fecha, matrícula, descripción, costo ($), acciones
- ModalCreateService: select de automóvil, descripción, fecha, costo
- ModalEditService: precargado
- ModalDeleteService: confirmación

#### Casos funcionales

| # | Caso | Esperado |
|---|------|----------|
| 1 | Lista con servicios | Tabla con fecha, matrícula, descripción, costo |
| 2 | Lista vacía | Mensaje "No hay servicios registrados" |
| 3 | Crear servicio | Modal con form, select automóvil, crea |
| 4 | Editar servicio | Modal precargado, actualiza |
| 5 | Eliminar servicio | Confirmación, soft delete |

### Orden de implementación
```
1. Frontend: RegisterForm + page (no necesita backend nuevo)
2. Backend: Service entity + module + tests
3. Backend: ServiceController endpoints
4. Frontend: interfaces + API helpers
5. Frontend: servicios page + DataTable + modales
6. Commits atómicos
```
