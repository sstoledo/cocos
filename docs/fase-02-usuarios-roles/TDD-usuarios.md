# TDD — Gestión de Usuarios

## Referencia
- **PRD**: `docs/PRD.md` → Módulo 3
- **Entidad**: User (id, name, email, password, isActive, role)
- **Estado actual**: solo register/login/private en AuthController

---

## Pieza 1: Backend — Endpoints de gestión de usuarios

### Endpoints nuevos en AuthController

#### 1.1 `GET /api/auth/users` — listar usuarios
- **Auth**: admin only
- **Output**: array de usuarios sin password, con nombre del rol
  ```typescript
  [{ id, name, email, isActive, role: { id, name } | null }]
  ```
- **Ordenado por**: name ASC

#### 1.2 `GET /api/auth/users/:id` — detalle de usuario
- **Auth**: admin only
- **Output**: usuario sin password, con rol completo
- **Error**: NotFoundException si no existe

#### 1.3 `PATCH /api/auth/users/:id` — actualizar usuario
- **Auth**: admin only
- **DTO** (UpdateUserDto): name?, email?, roleId?, isActive? (NO password)
- **Validaciones**: email único si cambia, usuario debe existir
- **Output**: usuario actualizado sin password

#### 1.4 `DELETE /api/auth/users/:id` — desactivar usuario
- **Auth**: admin only
- **Lógica**: soft delete (isActive = false)
- **Output**: mensaje de confirmación

### Casos de test — AuthService

| # | Método | Caso | Esperado |
|---|--------|------|----------|
| 1 | findAllUsers | usuarios existen | array sin password, con rol |
| 2 | findAllUsers | sin usuarios | array vacío |
| 3 | findUserById | usuario existe | usuario sin password |
| 4 | findUserById | no existe | NotFoundException |
| 5 | updateUser | datos válidos | usuario actualizado |
| 6 | updateUser | no existe | NotFoundException |
| 7 | updateUser | email duplicado | BadRequestException |
| 8 | removeUser | usuario existe | isActive = false |
| 9 | removeUser | no existe | NotFoundException |

### DTO nuevo: UpdateUserDto

```typescript
class UpdateUserDto {
  @IsString() @IsOptional() name?: string;
  @IsEmail() @IsOptional() email?: string;
  @IsUUID() @IsOptional() roleId?: string;
  @IsBoolean() @IsOptional() isActive?: boolean;
}
```

---

## Pieza 2: Frontend — Página de usuarios

### Componentes

#### 2.1 API helpers (`helpers/apis/users/users-api.ts`)
- `getUsers(token)` → `GET /api/auth/users`
- `getUserById(token, id)` → `GET /api/auth/users/:id`
- `createUser(token, data)` → `POST /api/auth/register`
- `updateUser(token, id, data)` → `PATCH /api/auth/users/:id`
- `deleteUser(token, id)` → `DELETE /api/auth/users/:id`

#### 2.2 Interfaces (`interfaces/users/`)
```typescript
interface UserListResponse {
  id: string;
  name: string;
  email: string;
  isActive: boolean;
  role: { id: string; name: string } | null;
}

interface UserFormInputs {
  name: string;
  email: string;
  password: string;
  roleId?: string;
}

interface UpdateUserFormInputs {
  name?: string;
  email?: string;
  roleId?: string;
  isActive?: boolean;
}
```

#### 2.3 Página `/dashboard/usuarios`
- Server component, patrón de clientes
- DataTable columnas: nombre, email, rol (badge), estado (badge activo/inactivo)
- Acciones: editar, desactivar
- Botón "Nuevo Usuario" → modal crear

#### 2.4 Modales
- **ModalCreateUser**: formulario con nombre, email, password, select de rol
- **ModalEditUser**: formulario con nombre, email, select de rol, toggle activo
- **ModalDeleteUser**: confirmación para desactivar

#### 2.5 Hook `useRolesSelect`
- Fetch roles para llenar el select de rol en formularios de usuario
- `GET /api/roles` → mapear a `[{ id, name }]`

### Casos de test (funcionales)

| # | Caso | Esperado |
|---|------|----------|
| 1 | Lista con usuarios | Tabla muestra nombre, email, rol, estado |
| 2 | Lista vacía | Mensaje "No hay usuarios registrados" |
| 3 | Crear usuario | Modal con form, llama register, refresca tabla |
| 4 | Editar usuario | Modal con datos precargados, actualiza |
| 5 | Desactivar usuario | Confirmación, soft delete |

---

## Orden de implementación

```
1. Backend: UpdateUserDto
2. Backend: métodos findAllUsers, findUserById, updateUser, removeUser en AuthService
3. Backend: tests RED → GREEN
4. Backend: endpoints en AuthController
5. Frontend: interfaces + API helpers
6. Frontend: página + DataTable + modales
7. Commits atómicos
```
