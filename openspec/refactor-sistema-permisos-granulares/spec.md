# Spec — Refactor a Sistema de Permisos Granulares

## 1. Requerimientos Funcionales

### RF-1: Entidad Permission con resource:action
**Descripción**: La entidad Permission debe almacenar permisos granulares como pares resource:action.

**Campos**:
- `id`: UUID (PK)
- `roleId`: UUID (FK → Role)
- `resource`: string (ej: 'products', 'sales', 'whatsapp')
- `action`: enum ('create', 'read', 'update', 'delete', 'manage', 'use')
- `isActive`: boolean (default: true)
- `createdAt`: timestamp
- `updatedAt`: timestamp

**Restricciones**:
- Unique constraint en (`roleId`, `resource`, `action`)
- `resource` solo puede contener letras minúsculas y guiones

### RF-2: Enum de permisos del sistema
**Descripción**: Definir TODOS los permisos disponibles como constantes tipadas.

**Permisos por módulo**:
```typescript
export enum Permission {
  // Auth / Users / Roles
  USERS_READ = 'users:read',
  USERS_CREATE = 'users:create',
  USERS_UPDATE = 'users:update',
  USERS_DELETE = 'users:delete',
  ROLES_READ = 'roles:read',
  ROLES_MANAGE = 'roles:manage',
  
  // Products
  PRODUCTS_READ = 'products:read',
  PRODUCTS_CREATE = 'products:create',
  PRODUCTS_UPDATE = 'products:update',
  PRODUCTS_DELETE = 'products:delete',
  
  // Sales
  SALES_READ = 'sales:read',
  SALES_CREATE = 'sales:create',
  SALES_UPDATE = 'sales:update',
  SALES_DELETE = 'sales:delete',
  
  // Clients
  CLIENTS_READ = 'clients:read',
  CLIENTS_CREATE = 'clients:create',
  CLIENTS_UPDATE = 'clients:update',
  CLIENTS_DELETE = 'clients:delete',
  
  // Dashboard
  DASHBOARD_READ = 'dashboard:read',
  
  // Services
  SERVICES_READ = 'services:read',
  SERVICES_CREATE = 'services:create',
  SERVICES_UPDATE = 'services:update',
  SERVICES_DELETE = 'services:delete',
  
  // Providers
  PROVIDERS_READ = 'providers:read',
  PROVIDERS_CREATE = 'providers:create',
  PROVIDERS_UPDATE = 'providers:update',
  PROVIDERS_DELETE = 'providers:delete',
  
  // Purchase Orders
  PURCHASE_ORDERS_READ = 'purchase-orders:read',
  PURCHASE_ORDERS_CREATE = 'purchase-orders:create',
  PURCHASE_ORDERS_UPDATE = 'purchase-orders:update',
  PURCHASE_ORDERS_DELETE = 'purchase-orders:delete',
  
  // Refunds
  REFUNDS_READ = 'refunds:read',
  REFUNDS_CREATE = 'refunds:create',
  
  // WhatsApp
  WHATSAPP_READ = 'whatsapp:read',
  WHATSAPP_REPLY = 'whatsapp:reply',
  WHATSAPP_ADMIN = 'whatsapp:admin',
  
  // Chatbot
  CHATBOT_USE = 'chatbot:use',
  
  // Notifications
  NOTIFICATIONS_READ = 'notifications:read',
  NOTIFICATIONS_MANAGE = 'notifications:manage',
  
  // Features
  FEATURES_READ = 'features:read',
  FEATURES_TOGGLE = 'features:toggle',
  
  // OCR / Semantic Search (operaciones)
  OCR_USE = 'ocr:use',
  SEMANTIC_SEARCH_USE = 'semantic-search:use',
}
```

### RF-3: PermissionGuard
**Descripción**: Guard que verifica si el usuario tiene el permiso requerido para acceder a un endpoint.

**Comportamiento**:
1. Extraer permisos requeridos del metadata del handler
2. Extraer permisos del usuario (desde request.user.permissions)
3. Verificar si el usuario tiene AL MENOS UNO de los permisos requeridos
4. Si admin (tiene permiso `*`), permitir siempre
5. Si no tiene permiso, lanzar `ForbiddenException`

### RF-4: @Permission() decorator
**Descripción**: Decorador que reemplaza @Auth() para proteger endpoints con permisos granulares.

**Sintaxis**:
```typescript
@Permission(Permission.PRODUCTS_READ)
@Permission(Permission.PRODUCTS_CREATE, Permission.PRODUCTS_UPDATE) // OR lógico
```

**Comportamiento**:
- Aplica `JwtAuthGuard` + `PermissionGuard`
- Soporta múltiples permisos (OR lógico)
- El usuario solo necesita UNO de los permisos listados

### RF-5: JWT con permissions
**Descripción**: El payload del JWT debe incluir el array de permisos del usuario para evitar queries a la DB.

**Payload**:
```typescript
interface JwtPayload {
  sub: string;       // userId
  email: string;
  permissions: string[];  // ['products:read', 'sales:create', ...]
  iat: number;
  exp: number;
}
```

**Regeneración**: Si cambian los permisos del rol, el usuario debe reloguear para obtener nuevo JWT.

### RF-6: /auth/me devuelve permissions
**Descripción**: El endpoint de perfil debe incluir los permisos del usuario.

**Response**:
```typescript
{
  user: { ... },
  role: { ... },
  permissions: ['products:read', 'sales:create', ...]
}
```

### RF-7: Seed de permisos por rol
**Descripción**: Crear permisos iniciales para cada rol existente.

**Admin**: Todos los permisos (incluyendo `*` como wildcard)
**Manager**: Todos excepto gestión de usuarios/roles y features
**Employee**: Solo operaciones básicas

## 2. Requerimientos No Funcionales

### RNF-1: Performance
- JWT payload con permissions ≤ 2KB (array de strings)
- No query a DB para verificar permisos (usar JWT payload)
- Cachear permissions por 5 minutos

### RNF-2: Seguridad
- Permissions solo en JWT (no en localStorage)
- HttpOnly cookies
- ForbiddenException no revela qué permiso falta (mensaje genérico)

### RNF-3: Backward Compatibility
- `@Auth(ValidRoles...)` sigue funcionando durante la transición
- Marcado como @Deprecated
- Se elimina en cleanup phase

## 3. Escenarios (Given/When/Then)

### Escenario 1: Usuario admin accede a todo
**Given**: Usuario con rol admin y JWT con `permissions: ['*']`
**When**: Llama a cualquier endpoint protegido
**Then**: Acceso permitido

### Escenario 2: Employee intenta crear producto
**Given**: Usuario con rol employee (permissions: ['products:read', 'sales:create'])
**When**: POST /api/products con `products:create` requerido
**Then**: `ForbiddenException` (no tiene permiso)

### Escenario 3: Manager puede leer usuarios pero no crear
**Given**: Usuario con rol manager (permissions: ['users:read'])
**When**: GET /api/users (requiere `users:read`)
**Then**: Acceso permitido
**When**: POST /api/users (requiere `users:create`)
**Then**: `ForbiddenException`

### Escenario 4: Endpoint con múltiples permisos (OR)
**Given**: Usuario con `permissions: ['sales:create']`
**When**: Endpoint con `@Permission(Permission.SALES_CREATE, Permission.SALES_UPDATE)`
**Then**: Acceso permitido (tiene sales:create)

### Escenario 5: Sin permisos en JWT
**Given**: JWT sin campo `permissions` (usuario antiguo)
**When**: Llama a endpoint con @Permission()
**Then**: `ForbiddenException` (fallback seguro)

### Escenario 6: Feature flag ON + Permission OK
**Given**: Feature `whatsapp-chatbot` ON, usuario tiene `whatsapp:read`
**When**: GET /api/whatsapp/conversations
**Then**: 200 OK (ambos checks pasan)

### Escenario 7: Feature flag ON + Permission DENIED
**Given**: Feature `whatsapp-chatbot` ON, usuario no tiene `whatsapp:read`
**When**: GET /api/whatsapp/conversations
**Then**: `ForbiddenException` (permission check falla)

### Escenario 8: Feature flag OFF + Permission OK
**Given**: Feature `whatsapp-chatbot` OFF, usuario tiene `whatsapp:read`
**When**: GET /api/whatsapp/conversations
**Then**: `ForbiddenException` (feature check falla primero)

## 4. API Contract Changes

### GET /api/auth/me
**Before**:
```json
{
  "user": { ... },
  "role": { "id": "...", "name": "admin" }
}
```

**After**:
```json
{
  "user": { ... },
  "role": { "id": "...", "name": "admin" },
  "permissions": ["products:read", "sales:create", "*"]
}
```

## 5. DTOs

### CreatePermissionDto
```typescript
export class CreatePermissionDto {
  @IsUUID()
  roleId: string;
  
  @IsString()
  @Matches(/^[a-z-]+$/)
  resource: string;
  
  @IsEnum(['create', 'read', 'update', 'delete', 'manage', 'use'])
  action: string;
}
```

## 6. Error Handling

| Error | HTTP | Mensaje |
|-------|------|---------|
| Permiso faltante | 403 | "No tienes permiso para realizar esta acción" |
| JWT sin permissions | 403 | "Sesión inválida, por favor inicia sesión nuevamente" |
| Rol no encontrado | 500 | "Error de configuración de permisos" |

## 7. Testing Strategy

### Unit Tests
- PermissionGuard: 10 casos (admin, employee, missing, wildcard, etc.)
- @Permission() decorator: 5 casos
- JwtStrategy: 5 casos

### Integration Tests
- Cada controller migrado: 2-3 tests por endpoint (con/sin permiso)
- /auth/me: devuelve permissions correctamente

### E2E Tests
- Login → obtener JWT con permissions → acceder a endpoint protegido
- Login → obtener JWT sin permiso → 403 en endpoint protegido

## 8. Migration Plan

### Paso 1: Database
```sql
-- Agregar columna resource a permissions
ALTER TABLE permissions ADD COLUMN resource VARCHAR(50);
ALTER TABLE permissions ADD COLUMN action VARCHAR(20);

-- Crear unique constraint
ALTER TABLE permissions ADD CONSTRAINT uk_permission_role_resource_action 
  UNIQUE (role_id, resource, action);

-- Migrar datos existentes (Permission era join table Role↔Feature)
-- Borrar datos viejos, insertar nuevos
DELETE FROM permissions;

-- Insertar permisos por rol
-- Admin
INSERT INTO permissions (role_id, resource, action) 
SELECT id, '*', 'manage' FROM roles WHERE name = 'admin';

-- Manager
INSERT INTO permissions (role_id, resource, action) 
SELECT id, resource, action FROM (
  SELECT r.id, 'products' as resource, 'read' as action FROM roles r WHERE r.name = 'manager'
  UNION ALL SELECT r.id, 'products', 'create' FROM roles r WHERE r.name = 'manager'
  -- ... etc
);

-- Employee
INSERT INTO permissions (role_id, resource, action)
SELECT id, resource, action FROM (
  SELECT r.id, 'sales', 'create' FROM roles r WHERE r.name = 'employee'
  UNION ALL SELECT r.id, 'sales', 'read' FROM roles r WHERE r.name = 'employee'
  -- ... etc
);
```

### Paso 2: Code
1. Actualizar Permission entity
2. Crear enum Permission
3. Rewrite PermissionGuard
4. Crear @Permission() decorator
5. Actualizar JwtStrategy
6. Actualizar /auth/me
7. Migrar controllers uno por uno

## Next Step

Ready for **design** (decisiones de arquitectura, diagramas de flujo, patrones).
