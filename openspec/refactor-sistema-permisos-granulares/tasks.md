# Tasks — Refactor a Sistema de Permisos Granulares

## Phase 1: Foundation (DB + Entities)
- [x] 1.1 Modificar `Permission` entity: agregar `resource` (varchar 50) y `action` (enum)
- [x] 1.2 Eliminar relación `Permission` ↔ `Feature` (ManyToOne)
- [x] 1.3 Agregar unique constraint (`roleId`, `resource`, `action`)
- [x] 1.4 Crear enum `Permission` con todos los permisos (43 valores)
- [x] 1.5 Modificar `User` entity: agregar campo transiente `permissions: string[]`
- [x] 1.6 Generar migración `UpdatePermissionTable` con seed de permisos por rol
- [x] 1.7 Correr migración en DB local
- [x] 1.8 Test: Verificar que `roles` tienen permisos correctos

## Phase 2: Core Infrastructure (Guards + Decorators)
- [x] 2.1 Rewrite `PermissionGuard`: leer metadata, verificar `resource:action`, wildcard `*`
- [x] 2.2 Crear `@Permission()` decorator (aplica JwtAuthGuard + PermissionGuard)
- [x] 2.3 Actualizar `JwtStrategy`: cargar `role.permissions`, mapear a `user.permissions[]`
- [x] 2.4 Actualizar `/auth/me`: incluir `permissions[]` en respuesta
- [x] 2.5 Test unit: `PermissionGuard` (10 casos)
- [x] 2.6 Test unit: `@Permission()` decorator
- [x] 2.7 Test integration: `/auth/me` devuelve permissions

## Phase 3: Controller Migration (25 controllers)
- [x] 3.1 `auth.controller.ts` → `@Permission(Permission.USERS_READ, etc.)`
- [x] 3.2 `product.controller.ts` → `@Permission(Permission.PRODUCTS_*)`
- [x] 3.3 `sale.controller.ts` → `@Permission(Permission.SALES_*)`
- [x] 3.4 `clientes.controller.ts` → `@Permission(Permission.CLIENTS_*)`
- [x] 3.5 `provider.controller.ts` → `@Permission(Permission.PROVIDERS_*)`
- [x] 3.6 `purchase-order.controller.ts` → `@Permission(Permission.PURCHASE_ORDERS_*)`
- [x] 3.7 `services.controller.ts` → `@Permission(Permission.SERVICES_*)`
- [ ] 3.8 `refund.controller.ts` → `@Permission(Permission.REFUNDS_*)` (controller no existe — funcionalidad en sale.controller.ts)
- [x] 3.9 `dashboard.controller.ts` → `@Permission(Permission.DASHBOARD_READ)`
- [x] 3.10 `whatsapp.controller.ts` → `@Permission(Permission.WHATSAPP_*)`
- [x] 3.11 `chatbot-internal.controller.ts` → `@Permission(Permission.CHATBOT_USE)`
- [x] 3.12 `ocr-inventory.controller.ts` → `@Permission(Permission.OCR_USE)`
- [x] 3.13 `notification.controller.ts` → `@Permission(Permission.NOTIFICATIONS_*)`
- [x] 3.14 `features.controller.ts` → `@Permission(Permission.FEATURES_*)`
- [x] 3.15 `roles.controller.ts` → `@Permission(Permission.ROLES_*)`
- [x] 3.16 `permissions.controller.ts` → `@Permission(Permission.ROLES_MANAGE)`
- [x] 3.17 `category.controller.ts` → comparte `products:*`
- [x] 3.18 `lot.controller.ts` → comparte `products:*`
- [x] 3.19 `automovil.controller.ts` → comparte `clients:*`
- [x] 3.20 `marcacars.controller.ts` → comparte `clients:*`
- [x] 3.21 `presentacion.controller.ts` → comparte `products:*`
- [x] 3.22 `detailsale.controller.ts` → comparte `sales:*`
- [x] 3.23 `departurelot.controller.ts` → comparte `products:*`
- [x] 3.24 `cloudinary.controller.ts` → `@Permission(Permission.PRODUCTS_CREATE)`
- [ ] 3.25 `embeddings.controller.ts` → `@Permission(Permission.SEMANTIC_SEARCH_USE)` (controller no existe)

## Phase 4: Testing & Validation
- [x] 4.1 Test integration: Employee puede leer products (200)
- [x] 4.2 Test integration: Employee NO puede crear products (403)
- [x] 4.3 Test integration: Manager puede crear sales (200)
- [x] 4.4 Test integration: Manager NO puede crear users (403)
- [x] 4.5 Test integration: Admin puede todo (wildcard)
- [x] 4.6 Test integration: Feature flag + permission combinados
- [x] 4.7 Test E2E: Login → JWT con permissions → acceso endpoint
- [x] 4.8 Run full test suite: `npm run test` (todas las suites pasan)
- [x] 4.9 Run linter: `npm run lint` (0 errores en módulo auth)

## Phase 5: Cleanup & Documentation
- [x] 5.1 Marcar `@Auth()` como `@Deprecated` en `auth.decorator.ts`
- [x] 5.2 Agregar comentario: "Usar @Permission() en vez de @Auth()"
- [x] 5.3 Actualizar `AGENTS.md` (backend): documentar @Permission()
- [x] 5.4 Actualizar `.env.template`: quitar FEATURES_* variables residuales
- [x] 5.5 Verificar: no quedan `@Auth(ValidRoles...)` sin migrar (grep final)
- [x] 5.6 Guardar session summary en engram

**Total: 42 tareas**
**Estimado: ~11 horas**
**Orden: Secuencial por phase (1→2→3→4→5)**
