# Design — Refactor a Sistema de Permisos Granulares

## 1. Decisiones de Arquitectura

### AD-1: Modelo de Permisos: resource:action

**Decisión**: Usar el formato `resource:action` (ej: `products:read`, `sales:create`)

**Alternativas consideradas**:
1. **Rol hardcodeado** (actual): `admin`, `manager`, `employee` — Rechazado: sin granularidad
2. **Bitmask/flags**: Cada permiso es un bit en un integer — Rechazado: difícil de leer/debuggear
3. **resource:action**: String separado por `:` — **Elegido**: legible, extensible, fácil de comparar

**Justificación**:
- Legible en logs y código
- Extensible (agregar nuevo resource/action sin cambiar estructura)
- Fácil de filtrar (`startsWith('products:')` para todos los permisos de productos)
- Compatible con JWT payload (array de strings)

### AD-2: Almacenamiento de Permisos en JWT

**Decisión**: Incluir `permissions: string[]` en el JWT payload

**Alternativas**:
1. **Query a DB por request**: Verificar permisos en la DB cada vez — Rechazado: N+1 queries
2. **Redis cache**: Cachear permissions en Redis con TTL — Rechazado: overkill para este proyecto
3. **JWT payload**: Incluir permissions en el token — **Elegido**: una sola query al login, cero queries después

**Tradeoffs**:
- ✅ Performance: cero queries a DB para verificar permisos
- ❌ Tamaño: JWT crece ~1-2KB con 50+ permisos
- ❌ Staleness: si cambian permisos, el usuario debe reloguear (TTL implícito = vida del token)

**Mitigación**: Token dura 24h. Cambios de permisos son raros. Si es crítico, invalidar tokens manualmente.

### AD-3: Relación Role-Permission

**Decisión**: Muchos-a-muchos con tabla intermedia (actual `permissions`)

**Esquema**:
```
Role 1───* Permission *───1 Resource:Action
```

**No elegido**: Permissions embebidos en Role (JSON array)
- Rechazado: difícil de queryar desde SQL, no normalizado

### AD-4: PermissionGuard vs FeatureFlagGuard

**Decisión**: Mantener ambos guards separados y composables

**Flujo de autorización**:
```
Request → JwtAuthGuard → FeatureFlagGuard? → PermissionGuard? → Handler
```

**Regla**: FeatureFlag se evalúa PRIMERO (¿la empresa tiene esta feature?), luego Permission (¿el usuario puede usarla?)

**Ejemplo**:
```typescript
@Controller('whatsapp')
@UseGuards(FeatureFlagGuard)  // Feature ON?
@FeatureFlag('whatsapp-chatbot')
export class WhatsAppController {
  @Get('conversations')
  @Permission(Permission.WHATSAPP_READ)  // User tiene permiso?
  list() { }
}
```

### AD-5: Backward Compatibility

**Decisión**: `@Auth(ValidRoles...)` se mantiene funcionando durante la transición

**Estrategia**:
1. Phase 1-2: Construir nuevo sistema (`@Permission()`)
2. Phase 3: Migrar controllers uno por uno
3. Phase 4: Marcar `@Auth()` como `@Deprecated`
4. Post-release: Eliminar `@Auth()` cuando todo esté estable

**No hacer**: Big-bang migration (riesgo de romper todo de una)

## 2. Diagramas

### 2.1 Flujo de Autorización

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐     ┌─────────────┐
│   Client    │────▶│  JwtAuthGuard│────▶│FeatureFlagGuard?│────▶│PermissionGuard│
└─────────────┘     └──────────────┘     └─────────────────┘     └─────────────┘
                                                                              │
        ┌───────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────┐
│  Handler    │
└─────────────┘

JwtAuthGuard:
  1. Extraer token de cookie
  2. Verificar firma JWT
  3. Decodificar payload (sub, email, permissions[])
  4. Adjuntar user a request

FeatureFlagGuard (opcional):
  1. Leer metadata @FeatureFlag('key')
  2. Si no hay metadata → permitir
  3. Consultar features table (cacheada)
  4. Si feature OFF → 403

PermissionGuard:
  1. Leer metadata @Permission(Permission.X, Permission.Y)
  2. Extraer permissions[] de request.user
  3. Si user.permissions.includes('*') → permitir (admin)
  4. Si user.permissions intersecta requiredPermissions → permitir
  5. Si no → 403
```

### 2.2 Estructura de Datos

```
Role (roles)
├── id: UUID
├── name: string
├── description: string
├── isActive: boolean
└── permissions: Permission[]

Permission (permissions)
├── id: UUID
├── roleId: UUID (FK)
├── resource: string
├── action: enum
├── isActive: boolean
└── unique(roleId, resource, action)

User (users)
├── id: UUID
├── email: string
├── roleId: UUID (FK)
└── role: Role (eager loaded)

JWT Payload
{
  sub: "user-uuid",
  email: "user@example.com",
  permissions: [
    "products:read",
    "sales:create",
    "clients:read",
    "*"
  ],
  iat: 1234567890,
  exp: 1234654290
}
```

### 2.3 Jerarquía de Permisos por Rol

```
Admin (rol: admin)
└── permissions: ['*']  // Wildcard = todos los permisos

Manager (rol: manager)
├── products:read, products:create, products:update
├── sales:read, sales:create, sales:update
├── clients:read, clients:create, clients:update
├── providers:read, providers:create, providers:update
├── purchase-orders:read, purchase-orders:create, purchase-orders:update
├── services:read, services:create, services:update
├── refunds:read, refunds:create
├── dashboard:read
├── whatsapp:read, whatsapp:reply
├── chatbot:use
├── notifications:read
├── features:read
├── ocr:use
├── semantic-search:use
└── users:read (solo ver, no crear/editar/eliminar)

Employee (rol: employee)
├── products:read (solo buscar/ver)
├── sales:create, sales:read (crear ventas, ver historial)
├── clients:read, clients:create
├── services:read
├── refunds:create (crear devoluciones)
├── dashboard:read
├── whatsapp:read (solo ver, no tomar control)
├── chatbot:use
├── notifications:read
└── ocr:use
```

## 3. Componentes

### 3.1 Permission Entity

```typescript
@Entity('permissions')
export class Permission {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column('uuid')
  roleId: string;

  @Column('varchar', { length: 50 })
  resource: string;

  @Column('enum', { enum: ['create', 'read', 'update', 'delete', 'manage', 'use'] })
  action: string;

  @Column('bool', { default: true })
  isActive: boolean;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

### 3.2 Permission Enum

```typescript
export enum Permission {
  // Admin / Users / Roles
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

  // OCR / Semantic Search
  OCR_USE = 'ocr:use',
  SEMANTIC_SEARCH_USE = 'semantic-search:use',

  // Wildcard (admin only)
  ALL = '*',
}
```

### 3.3 PermissionGuard

```typescript
@Injectable()
export class PermissionGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredPermissions = this.reflector.getAllAndOverride<Permission[]>(
      PERMISSIONS_KEY,
      [context.getHandler(), context.getClass()],
    );

    if (!requiredPermissions || requiredPermissions.length === 0) {
      return true; // No permission required
    }

    const { user } = context.switchToHttp().getRequest();
    
    if (!user || !user.permissions) {
      throw new ForbiddenException('No tienes permiso para realizar esta acción');
    }

    const userPermissions: string[] = user.permissions;

    // Admin wildcard
    if (userPermissions.includes(Permission.ALL)) {
      return true;
    }

    // Check if user has at least one required permission
    const hasPermission = requiredPermissions.some((permission) =>
      userPermissions.includes(permission),
    );

    if (!hasPermission) {
      throw new ForbiddenException('No tienes permiso para realizar esta acción');
    }

    return true;
  }
}
```

### 3.4 @Permission() Decorator

```typescript
export const PERMISSIONS_KEY = 'permissions';

export const Permission = (...permissions: Permission[]) => {
  return applyDecorators(
    SetMetadata(PERMISSIONS_KEY, permissions),
    UseGuards(JwtAuthGuard, PermissionGuard),
  );
};
```

### 3.5 JwtStrategy Update

```typescript
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(
    @InjectRepository(User)
    private readonly userRepository: Repository<User>,
  ) {
    super({
      secretOrKey: process.env.JWT_SECRET,
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
    });
  }

  async validate(payload: JwtPayload): Promise<User> {
    const { email } = payload;
    
    const user = await this.userRepository.findOne({
      where: { email },
      relations: ['role', 'role.permissions'],
    });

    if (!user) {
      throw new UnauthorizedException('Token no válido');
    }

    if (!user.isActive) {
      throw new UnauthorizedException('Usuario inactivo');
    }

    // Attach permissions array to user
    const permissions = user.role.permissions
      .filter((p) => p.isActive)
      .map((p) => `${p.resource}:${p.action}`);

    user.permissions = permissions;

    return user;
  }
}
```

### 3.6 User Entity Update

```typescript
@Entity('users')
export class User {
  // ... existing fields ...

  @ManyToOne(() => Role, (role) => role.users, { eager: true })
  role: Role;

  // Transient property (not stored in DB, attached by JwtStrategy)
  permissions: string[];
}
```

## 4. Migración de Controllers

### Patrón de migración

**Antes**:
```typescript
@Controller('products')
@Auth(ValidRoles.admin)
export class ProductController {
  @Get()
  @Auth(ValidRoles.admin, ValidRoles.manager, ValidRoles.employee)
  findAll() { }

  @Post()
  @Auth(ValidRoles.admin)
  create() { }
}
```

**Después**:
```typescript
@Controller('products')
export class ProductController {
  @Get()
  @Permission(Permission.PRODUCTS_READ)
  findAll() { }

  @Post()
  @Permission(Permission.PRODUCTS_CREATE)
  create() { }
}
```

### Lista de controllers a migrar

| # | Controller | Métodos | Permisos |
|---|-----------|---------|----------|
| 1 | auth.controller.ts | 5 | users:read, users:create, users:update |
| 2 | product.controller.ts | 10 | products:* |
| 3 | sale.controller.ts | 5 | sales:* |
| 4 | clientes.controller.ts | 5 | clients:* |
| 5 | provider.controller.ts | 5 | providers:* |
| 6 | purchase-order.controller.ts | 5 | purchase-orders:* |
| 7 | services.controller.ts | 5 | services:* |
| 8 | refund.controller.ts | 3 | refunds:* |
| 9 | dashboard.controller.ts | 5 | dashboard:read |
| 10 | whatsapp.controller.ts | 7 | whatsapp:* |
| 11 | chatbot-internal.controller.ts | 3 | chatbot:use |
| 12 | ocr-inventory.controller.ts | 3 | ocr:use |
| 13 | notification.controller.ts | 5 | notifications:* |
| 14 | features.controller.ts | 5 | features:read, features:toggle |
| 15 | roles.controller.ts | 5 | roles:* |
| 16 | permissions.controller.ts | 5 | roles:manage |
| 17 | category.controller.ts | 5 | products:* (compartido) |
| 18 | lot.controller.ts | 5 | products:* (compartido) |
| 19 | automovil.controller.ts | 5 | clients:* (compartido) |
| 20 | marcacars.controller.ts | 5 | clients:* (compartido) |
| 21 | presentacion.controller.ts | 3 | products:* (compartido) |
| 22 | detailsale.controller.ts | 3 | sales:* (compartido) |
| 23 | departurelot.controller.ts | 3 | products:* (compartido) |
| 24 | cloudinary.controller.ts | 2 | products:create (upload images) |
| 25 | embeddings.controller.ts | 2 | semantic-search:use |

## 5. Tests

### 5.1 Unit: PermissionGuard

```typescript
describe('PermissionGuard', () => {
  let guard: PermissionGuard;
  let reflector: Reflector;

  beforeEach(() => {
    reflector = new Reflector();
    guard = new PermissionGuard(reflector);
  });

  it('should allow access when no permissions required', () => {
    // No @Permission() decorator
    expect(guard.canActivate(mockContext([]))).toBe(true);
  });

  it('should allow admin with wildcard', () => {
    const context = mockContext(['products:read'], ['*']);
    expect(guard.canActivate(context)).toBe(true);
  });

  it('should allow when user has required permission', () => {
    const context = mockContext(['products:read'], ['products:read', 'sales:create']);
    expect(guard.canActivate(context)).toBe(true);
  });

  it('should deny when user lacks required permission', () => {
    const context = mockContext(['products:delete'], ['products:read']);
    expect(() => guard.canActivate(context)).toThrow(ForbiddenException);
  });

  it('should allow with OR logic (multiple permissions)', () => {
    const context = mockContext(['products:read', 'products:create'], ['products:create']);
    expect(guard.canActivate(context)).toBe(true);
  });

  it('should deny when user has no permissions array', () => {
    const context = mockContext(['products:read'], undefined);
    expect(() => guard.canActivate(context)).toThrow(ForbiddenException);
  });
});
```

### 5.2 Integration: Controller

```typescript
describe('ProductController (integration)', () => {
  it('should allow employee to read products', async () => {
    const token = await getTokenForRole('employee'); // has products:read
    await request(app.getHttpServer())
      .get('/api/products')
      .set('Authorization', `Bearer ${token}`)
      .expect(200);
  });

  it('should deny employee to create products', async () => {
    const token = await getTokenForRole('employee'); // lacks products:create
    await request(app.getHttpServer())
      .post('/api/products')
      .set('Authorization', `Bearer ${token}`)
      .expect(403);
  });
});
```

## 6. Variables de Entorno

No se agregan nuevas variables de entorno. El sistema usa las existentes:
- `JWT_SECRET`: para firmar tokens (ya existe)
- `JWT_EXPIRATION`: duración del token (ya existe o default 24h)

## 7. Migrations

### Migration 1: Update Permission Table
```typescript
export class UpdatePermissionTable20260502160000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    // Drop old foreign keys (Permission was join table)
    await queryRunner.query(`ALTER TABLE permissions DROP CONSTRAINT IF EXISTS fk_permission_role`);
    await queryRunner.query(`ALTER TABLE permissions DROP CONSTRAINT IF EXISTS fk_permission_feature`);
    
    // Drop old columns
    await queryRunner.query(`ALTER TABLE permissions DROP COLUMN IF EXISTS feature_id`);
    
    // Add new columns
    await queryRunner.query(`ALTER TABLE permissions ADD COLUMN resource VARCHAR(50)`);
    await queryRunner.query(`ALTER TABLE permissions ADD COLUMN action VARCHAR(20)`);
    
    // Create unique constraint
    await queryRunner.query(`ALTER TABLE permissions ADD CONSTRAINT uk_permission_role_resource_action UNIQUE (role_id, resource, action)`);
    
    // Seed permissions
    await this.seedPermissions(queryRunner);
  }

  private async seedPermissions(queryRunner: QueryRunner): Promise<void> {
    // Clear existing
    await queryRunner.query(`DELETE FROM permissions`);
    
    // Get role IDs
    const roles = await queryRunner.query(`SELECT id, name FROM roles`);
    const roleMap = {};
    roles.forEach(r => roleMap[r.name] = r.id);
    
    // Admin: wildcard
    await queryRunner.query(`INSERT INTO permissions (role_id, resource, action) VALUES ($1, '*', 'manage')`, [roleMap['admin']]);
    
    // Manager permissions
    const managerPerms = [
      'products:read', 'products:create', 'products:update',
      'sales:read', 'sales:create', 'sales:update',
      'clients:read', 'clients:create', 'clients:update',
      'providers:read', 'providers:create', 'providers:update',
      'purchase-orders:read', 'purchase-orders:create', 'purchase-orders:update',
      'services:read', 'services:create', 'services:update',
      'refunds:read', 'refunds:create',
      'dashboard:read',
      'whatsapp:read', 'whatsapp:reply',
      'chatbot:use',
      'notifications:read',
      'features:read',
      'ocr:use',
      'semantic-search:use',
      'users:read',
    ];
    
    for (const perm of managerPerms) {
      const [resource, action] = perm.split(':');
      await queryRunner.query(
        `INSERT INTO permissions (role_id, resource, action) VALUES ($1, $2, $3)`,
        [roleMap['manager'], resource, action]
      );
    }
    
    // Employee permissions
    const employeePerms = [
      'products:read',
      'sales:create', 'sales:read',
      'clients:read', 'clients:create',
      'services:read',
      'refunds:create',
      'dashboard:read',
      'whatsapp:read',
      'chatbot:use',
      'notifications:read',
      'ocr:use',
    ];
    
    for (const perm of employeePerms) {
      const [resource, action] = perm.split(':');
      await queryRunner.query(
        `INSERT INTO permissions (role_id, resource, action) VALUES ($1, $2, $3)`,
        [roleMap['employee'], resource, action]
      );
    }
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`ALTER TABLE permissions DROP CONSTRAINT IF EXISTS uk_permission_role_resource_action`);
    await queryRunner.query(`ALTER TABLE permissions DROP COLUMN IF EXISTS resource`);
    await queryRunner.query(`ALTER TABLE permissions DROP COLUMN IF EXISTS action`);
  }
}
```

## 8. Next Steps

Ready for **tasks** breakdown.
