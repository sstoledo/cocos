# Proposal: Refactor Sistema Permisos Granulares

## Intent

Replace hardcoded 3-role auth (`admin`, `manager`, `employee`) with granular CRUD permissions per feature. Enables flexible access control and prepares the backend for the upcoming frontend rewrite.

## Scope

### In Scope
- Add `action` column to `Permission` entity (CRUD granularity)
- Activate `PermissionGuard` and `HasPermission` decorator (currently unused)
- Enrich JWT payload with `roleId` + permissions (avoid eager-loading on every request)
- Migrate all 40 `@Auth()` usages across 25+ controllers to `@Permission()`
- Seed default permissions for existing roles (backward-compatible)
- Update `JwtStrategy` to load user with permissions

### Out of Scope
- Frontend permission-aware UI (deferred to frontend rewrite)
- UI for admin to manage permissions dynamically
- Removal of `Role` entity (roles remain as permission groupings)

## Capabilities

### New Capabilities
- `granular-permissions`: Permission-based authorization with CRUD actions per feature
- `permission-guard`: NestJS guard that validates permissions from JWT payload
- `permission-decorator`: `@Permission()` decorator replacing `@Auth()`

### Modified Capabilities
- `auth`: JWT payload and strategy change to include permissions
- `user-management`: User entity/response now includes permission list

## Approach

Incremental migration in 4 phases:
1. **Foundation** — DB migration (`action` enum on `Permission`), seed data
2. **Core** — Update `JwtStrategy` to embed permissions in payload; finalize `PermissionGuard`
3. **Migration** — Replace `@Auth()` with `@Permission()` controller by controller
4. **Cleanup** — Deprecate `UserRoleGuard`, `@Auth`, `ValidRoles`; remove after verification

## Affected Areas

| Area | Impact | Description |
|------|--------|-------------|
| `src/permissions/entities/permission.entity.ts` | Modified | Add `action` column (CREATE/READ/UPDATE/DELETE) |
| `src/auth/strategies/jwt-strategy.ts` | Modified | Embed `roleId` + permission array in payload |
| `src/auth/guards/permission/permission.guard.ts` | Modified | Read permissions from JWT instead of DB query |
| `src/auth/decorators/has-permission.decorator.ts` | Modified | Rename/export as `@Permission()` |
| `src/auth/decorators/auth.decorator.ts` | Deprecated | Mark for removal after migration |
| `src/auth/guards/user-role/user-role.guard.ts` | Deprecated | Mark for removal after migration |
| `src/auth/interfaces/valid-roles.interface.ts` | Deprecated | Mark for removal after migration |
| `src/*/controllers/*.ts` (25 files) | Modified | Replace `@Auth()` with `@Permission(...)` |
| `src/auth/entities/user.entity.ts` | Modified | Ensure role relation supports permission loading |

## Risks

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| Breaking auth on migrated endpoints | Med | Migrate one module at a time; run tests after each |
| Missing permission mappings | Med | Create exhaustive permission-to-feature matrix before migration |
| JWT payload size increase | Low | Permissions are strings; payload stays < 2KB |
| Frontend relies on `role.name` | Med | Keep `role` in response; add `permissions` field |
| Tests fail due to guard changes | Med | Update test mocks to inject `permissions` in `req.user` |

## Rollback Plan

1. Revert controller decorators from `@Permission()` back to `@Auth()`
2. Restore `JwtStrategy` to original payload (`{ email }`)
3. Revert DB migration (remove `action` column)
4. All changes are in discrete commits per phase — revert phase by phase

## Dependencies

- None blocking. Affects all modules that use `@Auth()`.
- Coordinate with frontend team on `role.name` vs `permissions` in user response.

## Success Criteria

- [ ] All 40 `@Auth()` usages replaced by `@Permission()`
- [ ] `PermissionGuard` validates against JWT payload (no DB query per request)
- [ ] Existing tests pass; new tests cover `PermissionGuard`
- [ ] No security regressions (admin still has full access, employee limited)
- [ ] `ValidRoles` enum and `UserRoleGuard` marked deprecated (not yet removed)
