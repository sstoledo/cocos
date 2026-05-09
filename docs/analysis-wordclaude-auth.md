# Análisis: Sistema de Permisos y Features - WordClaude vs Cocos

> **Fecha**: 2026-05-02
> **Contexto**: Análisis del sistema de autenticación/autorización de WordClaude para evaluar si replicarlo en Cocos

---

## Cómo funciona WordClaude

### Backend (API)

Al login devuelve:
```typescript
{
  token: jwt,
  user: { ...user, vendor, role },
  permissions: ['products-read', 'orders-write', ...],
  needsAuthMigration: false
}
```

**Features** están anidadas en `vendor`:
```typescript
vendor.features = [
  { slug: 'bulk-ordering', isEnabled: true, settings: {} },
  ...
]
```

**Auth guard** (ValidateAuthorization):
```typescript
ValidateAuthorization.execute({
  originChannel: 'back-office',
  backOfficeAccess: {
    requiredPermission: 'orders-write',
    memberPermissions: ['orders-read', 'orders-write', ...]
  }
})
```

### Frontend (Back-office)

**SessionManager** guarda en localStorage:
```typescript
storage.set('TOKEN', token)
storage.set('USER', user)
storage.set('VENDOR', vendor)
storage.set('PERMISSIONS', permissions)
```

**Dashboard layout** crea contextos React:
```typescript
<FeatureContext.Provider value={{
  features: map(vendor.features, 'slug'),
  hasFeature: (slug) => some(vendor.features, { slug }),
  settings: filter(vendor.features, 'settings')
}}>
```

**Hook** para consumir:
```typescript
const { hasFeature } = useContext(FeatureContext)
const ownsFeature = hasFeature('bulk-ordering')
```

---

## ✅ Lo BUENO

| Aspecto | Por qué es bueno |
|---------|-----------------|
| Permissions en login | Un solo request. No necesita endpoint aparte |
| Array de strings | Liviano, serializable, fácil de comparar con `.includes()` |
| Features con el vendor | Un solo source of truth (el vendor trae todo) |
| FeatureContext | `hasFeature()` disponible en cualquier componente |
| filterByPermissions | Filtro declarativo de UI |

---

## ❌ Los PROBLEMAS

| Problema | Impacto |
|----------|---------|
| localStorage para sesión | **Vulnerable a XSS**. Script malicioso puede robar token + permissions |
| Permissions estáticos | Si cambian en la DB, el usuario debe relogearse |
| Features por vendor | No permite granularidad por rol. Empleado = Admin en features |
| Sin refresh automático | Vendor/permissions/features se cargan una sola vez |
| GraphQL específico | Muy acoplado a Apollo Client. No reusable en REST |

---

## 🎯 Recomendación para Cocos

**NO copiar WordClaude tal cual**. Tomar lo bueno, corregir lo malo.

### ✅ Adoptar de WordClaude

```typescript
// 1. Login response incluye permissions
POST /api/auth/login
{
  token: "...",
  user: { ... },
  permissions: ['sales-read', 'products-write', 'whatsapp-chatbot'],
  features: ['ocr-inventory', 'semantic-search', 'whatsapp-chatbot']
}

// 2. Frontend: Zustand store (NO localStorage por seguridad)
const useAuthStore = create((set) => ({
  user: null,
  permissions: [],
  features: [],
  hasPermission: (p) => get().permissions.includes(p),
  hasFeature: (f) => get().features.includes(f),
}))

// 3. Componentes consumen hooks limpios
const { hasFeature, hasPermission } = useAuthStore()
const canAccessWhatsapp = hasFeature('whatsapp-chatbot')
const canTakeOver = hasPermission('whatsapp-admin')
```

### ✅ Mantener lo bueno de Cocos

```typescript
// 1. HttpOnly cookies (más seguro que localStorage)
// JWT en cookie httpOnly, no en localStorage

// 2. FeatureFlagGuard en backend (no confiar solo en frontend)
@UseGuards(FeatureFlagGuard)
@FeatureFlag('whatsapp-chatbot')
@Controller('whatsapp')

// 3. Features por usuario/rol (más granular que WordClaude)
// WordClaude: features por vendor (todo o nada)
// Cocos: features por tabla features + relación con roles
```

### 🆕 Mejora híbrida propuesta

```typescript
// Backend: Cachear features/permissions en JWT payload
interface JwtPayload {
  sub: userId,
  role: 'admin' | 'employee',
  fp: {
    f: ['whatsapp-chatbot', 'ocr-inventory'],
    p: ['sales-read', 'products-write']
  }
}

// Frontend: useAuth() hook mejorado
const useAuth = () => {
  const { permissions, features } = useAuthStore()
  
  return {
    hasFeature: (key: string) => features.includes(key),
    hasPermission: (key: string) => permissions.includes(key),
    hasRole: (role: string) => user?.role === role,
    canAccess: (feature: string, permission?: string) => 
      features.includes(feature) && (!permission || permissions.includes(permission))
  }
}
```

---

## 📊 Comparativa

| | WordClaude | Cocos Actual | Cocos Propuesto |
|---|---|---|---|
| **Sesión** | localStorage (XSS) | HttpOnly cookie | HttpOnly cookie |
| **Permissions** | En login + localStorage | Tabla DB + query | En login + JWT claim |
| **Features** | Por vendor (grueso) | Por tabla DB | Por tabla DB + JWT claim |
| **Backend guard** | ValidateAuthorization | FeatureFlagGuard | FeatureFlagGuard optimizado |
| **Frontend hook** | useContext | useAuth() básico | useAuth() con hasFeature + hasPermission |
| **Refresh en caliente** | No | Sí (DB query) | Sí (TTL cache + manual refresh) |

---

## Conclusión

WordClaude tiene una arquitectura interesante pero con problemas de seguridad (localStorage) y granularidad (features por vendor, no por rol). Cocos ya tiene una base más sólida con HttpOnly cookies y features en DB. La mejora clave es **cachear features/permissions en el JWT** para evitar queries a la DB por cada request, manteniendo la flexibilidad de la tabla `features`.
