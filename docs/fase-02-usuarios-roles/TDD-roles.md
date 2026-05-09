# TDD — Gestión de Roles (Frontend)

## Referencia
- **PRD**: `docs/PRD.md` → Módulo 4
- **Backend**: CRUD de Roles, Features, Permissions ya existe y funciona
- **Endpoints disponibles**:
  - `GET /api/roles` — listar roles activos
  - `GET /api/roles/:id` — rol con permisos
  - `POST /api/roles` — crear rol
  - `PATCH /api/roles/:id` — actualizar rol
  - `DELETE /api/roles/:id` — desactivar rol
  - `GET /api/features` — listar features activas
  - `POST /api/permissions/assign` — asignar permiso `{ roleId, featureId }`
  - `POST /api/permissions/revoke` — revocar permiso `{ roleId, featureId }`
  - `GET /api/permissions/role/:roleId` — permisos de un rol

---

## Componentes a crear

### 1. API helpers (`helpers/apis/roles/roles-api.ts`)
- `getRoles(token)` → `GET /api/roles`
- `getRoleById(token, id)` → `GET /api/roles/:id`
- `createRole(token, data)` → `POST /api/roles`
- `updateRole(token, id, data)` → `PATCH /api/roles/:id`
- `deleteRole(token, id)` → `DELETE /api/roles/:id`
- `getFeatures(token)` → `GET /api/features`
- `getRolePermissions(token, roleId)` → `GET /api/permissions/role/:roleId`
- `assignPermission(token, data)` → `POST /api/permissions/assign`
- `revokePermission(token, data)` → `POST /api/permissions/revoke`

### 2. Interfaces (`interfaces/roles/`)
```typescript
interface RoleResponse {
  id: string;
  name: string;
  description: string;
  isActive: boolean;
}

interface RoleFormInputs {
  name: string;
  description: string;
}

interface FeatureResponse {
  id: string;
  name: string;
  description: string;
  key: string;
}

interface PermissionToggle {
  featureId: string;
  featureName: string;
  featureDescription: string;
  enabled: boolean;
}
```

### 3. Página `/dashboard/roles`
- Server component
- DataTable columnas: nombre, descripción, acciones (editar, permisos, desactivar)
- Botón "Nuevo Rol" → modal crear

### 4. Modales
- **ModalCreateRole**: form con nombre + descripción
- **ModalEditRole**: form con nombre + descripción precargados
- **ModalDeleteRole**: confirmación para desactivar
- **ModalPermissions**: vista de permisos del rol
  - Fetch features + permisos del rol
  - Lista de features con toggle (switch) on/off
  - Al togglear: llama assign o revoke según el estado
  - Feedback visual inmediato (optimistic update)

### 5. Hook `useRoles`
- Patrón estándar: token de cookie, loading, error
- Retorna `{ roles, loading, error, refreshRoles }`

### Casos de test (funcionales)

| # | Caso | Esperado |
|---|------|----------|
| 1 | Lista con roles | Tabla muestra nombre, descripción |
| 2 | Crear rol | Modal con form, crea, refresca |
| 3 | Editar rol | Modal precargado, actualiza |
| 4 | Desactivar rol | Confirmación, soft delete |
| 5 | Ver permisos | Modal con lista de features y toggles |
| 6 | Activar permiso | Toggle on → llama assign → feedback |
| 7 | Revocar permiso | Toggle off → llama revoke → feedback |

---

## Orden de implementación

```
1. Interfaces de roles (ya existe parcialmente en /interfaces/roles/)
2. API helpers (roles + features + permissions)
3. Página /dashboard/roles + DataTable
4. Modales CRUD
5. ModalPermissions con toggles
6. Commits atómicos
```
