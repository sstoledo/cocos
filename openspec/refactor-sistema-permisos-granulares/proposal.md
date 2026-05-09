# Proposal — Refactor a Sistema de Permisos Granulares

## 1. Intent

Reemplazar el sistema de autorización basado en 3 roles hardcodeados (`admin`, `manager`, `employee`) por un sistema de **permisos granulares CRUD** que permita:

- Control de acceso por acción (ver, crear, editar, eliminar) en cada módulo
- Diferenciación real entre manager y employee (hoy ambos tienen acceso casi idéntico)
- Preparar el backend para el rewrite del frontend con un sistema de auth robusto
- Sentar las bases para futuras expansiones de roles sin tocar código

## 2. Scope

### In Scope
- Rediseñar la entidad `Permission` para soportar `resource:action`
- Crear enum `Permission` con todos los permisos del sistema
- Implementar `PermissionGuard` funcional (ya existe pero está abandonado)
- Crear `@Permission()` decorator (ya existe `@HasPermission` abandonado)
- Migrar 40+ `@Auth(ValidRoles...)` a `@Permission('resource:action')`
- Actualizar JWT strategy para incluir permissions en payload
- Seed de permisos base por rol
- Tests para el nuevo sistema de guards

### Out of Scope
- Cambiar el sistema de autenticación (login, JWT, cookies) — solo autorización
- Feature flags — se mantienen como están
- Frontend — solo asegurar que el backend devuelva `permissions[]` en `/auth/me`
- Cambiar la tabla `User` o `Role` — solo agregar relación Role↔Permission

## 3. Approach

### Decisiones clave

1. **Modelo de permisos**: `resource:action`
   - `resource`: nombre del módulo (products, sales, whatsapp, dashboard, etc.)
   - `action`: `create`, `read`, `update`, `delete`, `manage`, `use`
   - Ejemplo: `products:read`, `sales:create`, `whatsapp:admin`

2. **Jerarquía de roles con permisos predefinidos**:
   - `admin`: tiene todos los permisos (`*`)
   - `manager`: subset de permisos (sin gestión de usuarios/roles)
   - `employee`: solo operaciones del día a día (ventas, consultas)

3. **Backward compatibility**: 
   - `@Auth(ValidRoles...)` se marca como `@Deprecated`
   - Se mantiene funcional hasta que todo esté migrado
   - Nueva convención: usar `@Permission()`

4. **Performance**:
   - Cachear permissions en JWT payload para evitar query a DB por request
   - TTL de 5 minutos (si cambian permisos, el usuario reloguea o espera)

## 4. Phasing

```
Phase 1: Foundation
  ├─ Rediseñar Permission entity (resource, action, role)
  ├─ Crear enum Permission con todos los valores
  ├─ Migration + seed de permisos por rol
  └─ Tests de entity y migración

Phase 2: Core Infrastructure
  ├─ Rewrite PermissionGuard (check resource:action)
  ├─ Crear @Permission() decorator
  ├─ Actualizar JwtStrategy (incluir permissions en payload)
  ├─ Actualizar /auth/me para devolver permissions[]
  └─ Tests de guards y decorators

Phase 3: Controller Migration
  ├─ Migrar controllers críticos (auth, users, roles)
  ├─ Migrar controllers de negocio (products, sales, clients)
  ├─ Migrar controllers de Fase 15 (whatsapp, chatbot)
  └─ Tests de integración por controller

Phase 4: Cleanup
  ├─ Marcar @Auth() como deprecated
  ├─ Eliminar UserRoleGuard si ya no se usa
  ├─ Documentar convención en AGENTS.md
  └─ Verificación completa (todos los endpoints protegidos)
```

## 5. Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Romper endpoint existente | Medium | High | Tests de integración por controller migrado |
| Olvidar migrar algún endpoint | Medium | High | Checklist de todos los controllers + grep final |
| Frontend no recibe permissions | Low | Medium | Asegurar /auth/me devuelve array antes de migrar frontend |
| Performance con permissions en JWT | Low | Low | Array de strings es liviano (< 1KB) |
| Confusión entre feature flags y permissions | Medium | Medium | Documentar claramente: features = empresa, permissions = usuario |

## 6. Dependencies

- **No hay dependencias externas bloqueantes**
- **Afecta**: Todos los módulos del backend (20+ controllers)
- **Blocking para**: Rewrite del frontend (el nuevo frontend necesita este auth)

## 7. Success Criteria

- [ ] Todos los endpoints usan `@Permission()` en vez de `@Auth(ValidRoles...)`
- [ ] `PermissionGuard` verifica correctamente resource:action
- [ ] JWT payload incluye permissions[]
- [ ] `/auth/me` devuelve permissions[]
- [ ] Tests pasan: unit (guards), integration (controllers), e2e (auth flow)
- [ ] Admin puede todo, manager puede subset, employee puede operaciones básicas
- [ ] Documentación actualizada (AGENTS.md)

## 8. Resources

| Resource | Hours |
|----------|-------|
| Phase 1: Foundation | 2h |
| Phase 2: Core Infrastructure | 3h |
| Phase 3: Controller Migration | 4h |
| Phase 4: Cleanup + Tests | 2h |
| **Total** | **~11h** |

## Next Step

Ready for **sdd-spec** (especificaciones detalladas con requerimientos y escenarios).
