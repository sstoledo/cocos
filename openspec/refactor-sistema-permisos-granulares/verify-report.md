# Verification Report — Refactor a Sistema de Permisos Granulares

**Change**: refactor-sistema-permisos-granulares  
**Version**: N/A  
**Mode**: Standard  
**Date**: 2026-05-04  
**Verifier**: sdd-verify sub-agent  

---

## Completeness

| Metric | Value |
|--------|-------|
| Tasks total | 42 |
| Tasks complete | 40 |
| Tasks incomplete | 2 |

### Incomplete Tasks
- `3.8` `refund.controller.ts` → `@Permission(Permission.REFUNDS_*)` — Controller no existe (funcionalidad en `sale.controller.ts`). Nota documentada en tasks.md.
- `3.25` `embeddings.controller.ts` → `@Permission(Permission.SEMANTIC_SEARCH_USE)` — Controller no existe. Nota documentada en tasks.md.

> Ambos están marcados explícitamente como "no existe" en el tasks.md original. No son omisiones sino controladores que no existían en la base de código.

---

## Build & Tests Execution

### Build
**Status**: ❌ FAILED

```
src/auth/decorators/has-permission.decorator.ts:3:10 - error TS2305:
Module '"./permission.decorator"' has no exported member 'PermissionProtected'.
```

**Root cause**: `has-permission.decorator.ts` importa `PermissionProtected` desde `./permission.decorator`, pero ese archivo exporta `Permission` (no `PermissionProtected`). Este archivo solo se usa en `examples/product.controller.example.ts` (código de ejemplo), pero rompe el build de TypeScript.

---

### Tests
**Status**: ✅ 174 passed / ❌ 4 failed / ⚠️ 0 skipped

```
Test Suites: 1 failed, 14 passed, 15 total
Tests:       4 failed, 174 passed, 178 total
```

**Failed tests** (all in `src/migrations/__tests__/update-permission-table.spec.ts`):
- `Permission Migration Seed › should seed admin role with wildcard permission` — `connect EHOSTUNREACH 172.17.0.3:5432`
- `Permission Migration Seed › should seed manager role with correct permissions` — `connect EHOSTUNREACH 172.17.0.3:5432`
- `Permission Migration Seed › should seed employee role with correct permissions` — `connect EHOSTUNREACH 172.17.0.3:5432`
- `Permission Migration Seed › should enforce unique constraint on roleId + resource + action` — `connect EHOSTUNREACH 172.17.0.3:5432`

> Los 4 fallos son por **conectividad a la base de datos** (host no alcanzable), no por errores de código. Las 14 suites restantes (incluyendo unit + integration) pasan correctamente.

---

### Linter (Auth Module)
**Status**: ✅ 0 errores, 13 warnings (todos pre-existentes / menores)

```
src/auth/auth.controller.permissions.spec.ts    warning  unused var
src/auth/auth.service.spec.ts                    warning  unused var
src/auth/auth.service.ts                         warning  unused vars (5)
src/auth/decorators/permission.decorator.spec.ts warning  unused imports (3)
src/auth/guards/feature-flag/feature-flag.guard.spec.ts  warning  unused vars (2)
src/auth/guards/permission/permission.guard.spec.ts      warning  unused var
```

> Ningún error en el módulo `auth`. Los 55 errores del proyecto entero están en módulos ajenos a este cambio (chatbot, embeddings, dashboard, etc.) — mayoritariamente `any` types pre-existentes.

---

## Spec Compliance Matrix

| Requirement | Scenario | Test | Result |
|-------------|----------|------|--------|
| **RF-1**: Permission entity | Entity structure | `permission.entity.ts` + migration | ✅ COMPLIANT |
| **RF-2**: Permission enum (43+ values) | 44 valores definidos | `permission.enum.ts` | ✅ COMPLIANT |
| **RF-3**: PermissionGuard | Admin wildcard | `permission.guard.spec.ts > should allow admin with wildcard` | ✅ COMPLIANT |
| **RF-3**: PermissionGuard | Has required perm | `permission.guard.spec.ts > should allow when user has required permission` | ✅ COMPLIANT |
| **RF-3**: PermissionGuard | Lacks permission | `permission.guard.spec.ts > should deny when user lacks required permission` | ✅ COMPLIANT |
| **RF-3**: PermissionGuard | OR logic | `permission.guard.spec.ts > should allow with OR logic` | ✅ COMPLIANT |
| **RF-3**: PermissionGuard | No permissions array | `permission.guard.spec.ts > should deny when user has no permissions array` | ✅ COMPLIANT |
| **RF-4**: @Permission() decorator | Applies guards | `permission.decorator.spec.ts` | ✅ COMPLIANT |
| **RF-4**: @Permission() decorator | Sets metadata | `permission.decorator.spec.ts` | ✅ COMPLIANT |
| **RF-5**: JWT con permissions | Payload includes permissions | `jwt-strategy.ts` carga de DB (ver nota) | ⚠️ PARTIAL |
| **RF-6**: /auth/me returns permissions | Devuelve permissions[] | `auth.controller.permissions.spec.ts > should return user with permissions` | ✅ COMPLIANT |
| **RF-7**: Seed de permisos | Admin wildcard | `UpdatePermissionTable.ts` migration | ✅ COMPLIANT |
| **RF-7**: Seed de permisos | Manager 29 perms | `UpdatePermissionTable.ts` migration | ✅ COMPLIANT |
| **RF-7**: Seed de permisos | Employee 12 perms | `UpdatePermissionTable.ts` migration | ✅ COMPLIANT |
| **Escenario 1**: Admin accede a todo | Wildcard permite todo | `permissions.integration.spec.ts > 4.5` | ✅ COMPLIANT |
| **Escenario 2**: Employee no crea producto | POST /products → 403 | `permissions.integration.spec.ts > 4.2` | ✅ COMPLIANT |
| **Escenario 3**: Manager lee users, no crea | GET /users 200, PATCH 403 | `permissions.integration.spec.ts > 4.4` | ✅ COMPLIANT |
| **Escenario 4**: OR lógico | Tiene uno de varios | `permissions.integration.spec.ts > 4.6` | ✅ COMPLIANT |
| **Escenario 5**: JWT sin permissions | 403 fallback | `permission.guard.spec.ts > should deny when user has no permissions array` | ✅ COMPLIANT |
| **Escenario 6**: Feature ON + Permission OK | Ambos pasan → 200 | (no encontrado) | ❌ UNTESTED |
| **Escenario 7**: Feature ON + Permission DENIED | Permission falla → 403 | (no encontrado) | ❌ UNTESTED |
| **Escenario 8**: Feature OFF + Permission OK | Feature falla primero → 403 | (no encontrado) | ❌ UNTESTED |

**Compliance summary**: 19/22 scenarios compliant (86%). 3 scenarios UNTESTED (FeatureFlag + Permission combinados).

---

## Correctness (Static — Structural Evidence)

| Requirement | Status | Notes |
|------------|--------|-------|
| RF-1: Permission entity con resource, action, roleId, unique constraint | ✅ Implemented | `src/permissions/entities/permission.entity.ts` — `@Unique(['roleId', 'resource', 'action'])`, `@Column('varchar', { length: 50 }) resource`, `@Column('enum', { enum: [...] }) action` |
| RF-2: Enum Permission con 43+ valores | ✅ Implemented | `src/auth/enums/permission.enum.ts` — 43 valores + `ALL = '*'` = 44 total |
| RF-3: PermissionGuard verifica resource:action + wildcard | ✅ Implemented | `src/auth/guards/permission/permission.guard.ts` — `userPermissions.includes(Permission.ALL)`, `.some()` para OR lógico |
| RF-4: @Permission() aplica JwtAuthGuard + PermissionGuard | ✅ Implemented | `src/auth/decorators/permission.decorator.ts` — `applyDecorators(SetMetadata(...), UseGuards(JwtAuthGuard, PermissionGuard))` |
| RF-5: JWT payload incluye permissions[] | ⚠️ Partial | `JwtStrategy` carga permissions desde DB en cada request (`relations: ['role', 'role.permissions']`). El `generateToken()` en `auth.service.ts` solo firma `{ email }`. El `JwtPayload` interface solo tiene `email`. **No hay permissions en el token JWT**. |
| RF-6: /auth/me devuelve permissions[] | ✅ Implemented | `src/auth/auth.controller.ts:87` — `permissions: user.permissions \|\| []` |
| RF-7: Seed crea permisos correctos por rol | ✅ Implemented | `src/migrations/20260502160000-UpdatePermissionTable.ts` — admin: `*:manage`, manager: 29 perms, employee: 12 perms |
| No @Auth(ValidRoles...) restante en src/ | ✅ Implemented | Solo queda en `auth.decorator.ts` (definición del decorator, marcado `@deprecated`) |
| Todos los controllers usan @Permission() | ✅ Implemented | 140 matches en 20+ controllers |
| FeatureFlagGuard preservado donde se necesita | ✅ Implemented | Presente en `ocr-inventory.controller.ts`, `chatbot-internal.controller.ts`, `product.controller.ts` |

---

## Coherence (Design)

| Decision | Followed? | Notes |
|----------|-----------|-------|
| AD-1: Modelo resource:action | ✅ Yes | Todos los permisos usan formato `resource:action` |
| AD-2: Permissions en JWT payload | ⚠️ Deviated | La implementación carga permissions desde DB en cada request (JwtStrategy.validate), en lugar de extraerlos del JWT. Esto contradice el diseño que buscaba "cero queries a DB". Funciona, pero no cumple el objetivo de performance. |
| AD-3: Relación Role-Permission Many-to-Many | ✅ Yes | `Permission` entity tiene `roleId` FK + `@ManyToOne(() => Role)` |
| AD-4: PermissionGuard + FeatureFlagGuard separados y composables | ✅ Yes | Ambos guards están registrados en `auth.module.ts` y se usan independientemente donde corresponde |
| AD-5: Backward Compatibility con @Auth() | ✅ Yes | `@Auth()` marcado `@deprecated` en `auth.decorator.ts`, sigue funcionando |

---

## Issues Found

### CRITICAL (must fix before archive)

1. **Build falla por import inexistente**
   - **Archivo**: `src/auth/decorators/has-permission.decorator.ts:3`
   - **Error**: `import { PermissionProtected } from './permission.decorator';` — `permission.decorator.ts` exporta `Permission`, no `PermissionProtected`.
   - **Impacto**: `npm run build` devuelve exit code != 0.
   - **Fix recomendado**: Renombrar `PermissionProtected` a `Permission` en el import, o eliminar `has-permission.decorator.ts` si no se usa (solo se usa en `examples/product.controller.example.ts`).

2. **JWT payload no incluye permissions**
   - **Archivos**: `src/auth/auth.service.ts:115`, `src/auth/interfaces/jwt-payload.interface.ts`, `src/auth/strategies/jwt-strategy.ts`
   - **Problema**: `generateToken({ email: user.email })` solo firma el email. El `JwtPayload` interface solo tiene `email: string`. El spec RF-5 requiere `permissions: string[]` en el payload.
   - **Impacto**: El sistema funciona (JwtStrategy carga permissions desde DB), pero viola el requisito de performance (RNF-1: "No query a DB para verificar permisos").
   - **Fix recomendado**: Incluir `permissions` en el JWT payload al hacer login, y actualizar `JwtPayload` interface para reflejar `sub`, `email`, `permissions`, `iat`, `exp`.

### WARNING (should fix)

3. **4 tests de migración fallan por conectividad DB**
   - **Archivo**: `src/migrations/__tests__/update-permission-table.spec.ts`
   - **Problema**: Tests intentan conectar a `172.17.0.3:5432` que no está disponible en el entorno de CI.
   - **Impacto**: Falsos negativos. No es un bug de código.
   - **Fix recomendado**: Hacer que estos tests usen una DB en memoria (SQLite) o mock de QueryRunner, o marcarlos como skip si no hay DB disponible.

4. **Faltan tests de integración para escenarios FeatureFlag + Permission (6-8)**
   - **Problema**: No hay tests que validen la interacción entre `FeatureFlagGuard` y `PermissionGuard`.
   - **Impacto**: Los escenarios 6, 7 y 8 del spec no tienen cobertura de test.
   - **Fix recomendado**: Agregar tests en `permissions.integration.spec.ts` o crear `feature-flag-permission.integration.spec.ts`.

5. **JwtStrategy carga permissions desde DB en cada request**
   - **Problema**: Contradice AD-2 ("JWT payload: cero queries a DB"). Cada request autenticada hace un `findOne` con `relations: ['role', 'role.permissions']`.
   - **Impacto**: N+1 queries implícitas en cada endpoint protegido.
   - **Fix recomendado**: Incluir permissions en el JWT payload y extraerlos directamente en `JwtStrategy.validate()` sin hacer query a DB.

### SUGGESTION (nice to have)

6. **`has-permission.decorator.ts` parece muerto**
   - Solo se usa en `examples/product.controller.example.ts`. Considerar eliminarlo para reducir deuda técnica.

7. **`JwtPayload` interface incompleto**
   - Solo define `email: string`. Debería reflejar la estructura real del token: `sub`, `email`, `permissions`, `iat`, `exp`.

8. **La validación de `resource` (solo letras minúsculas y guiones) no está en el DTO/entity**
   - El spec RF-1 dice: "`resource` solo puede contener letras minúsculas y guiones". No se encontró `@Matches(/^[a-z-]+$/)` en `CreatePermissionDto` ni validación en la entity.

---

## Verdict

**FAIL**

El build falla por un import roto en `has-permission.decorator.ts`, y el JWT payload no incluye permissions como exige el spec RF-5. Aunque la funcionalidad de autorización funciona correctamente (PermissionGuard, @Permission(), migración de controllers, seed de permisos), hay 2 issues CRITICAL que bloquean el archive:

1. **Build roto** → cualquier deploy fallará.
2. **JWT sin permissions** → viola requisito funcional y de performance.

Una vez corregidos estos 2 issues, el cambio estaría listo para archive.
