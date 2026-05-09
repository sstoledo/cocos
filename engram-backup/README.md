# Engram Backup — Cocos Project

**Fecha de exportación:** 2026-05-09
**Motivo:** Migración de SO — preservar conocimiento del proyecto
**Total observaciones:** 20

---

## Índice de Observaciones

1. [sdd-init/cocos](#1-sdd-initcocos) — Project overview y stack técnico
2. [sdd/cocos/testing-capabilities](#2-sddcocostesting-capabilities) — Capacidades de testing
3. [Exploración: Nuevo Frontend Cocos basado en bitubi](#3-exploración-nuevo-frontend-cocos-basado-en-bitubi) — Análisis de rewrite
4. [Node.js version standardization](#4-nodejs-version-standardization) — .nvmrc con Node v22
5. [Git init + first commit CocosFrontendV2](#5-git-init--first-commit-cocosfrontendv2) — Bootstrap del nuevo frontend
6. [Open Design prompt with color palette override](#6-open-design-prompt-with-color-palette-override) — Workflow de diseño
7. [Session summary: Implementar CocosFrontendV2](#7-session-summary-implementar-cocosfrontendv2) — Sesión de implementación
8. [Skill Registry](#8-skill-registry) — Reglas compactas del proyecto
9. [Session summary: Bulk upload Excel](#9-session-summary-bulk-upload-excel) — Backend bulk import
10. [Apply Progress — Refactor Permisos](#10-apply-progress--refactor-permisos) — Refactor granular permissions
11. [SDD modo interactivo](#11-sdd-modo-interactivo) — Estrategia contra compaction
12. [User preference: only commit when explicitly requested](#12-user-preference-only-commit-when-explicitly-requested) — Regla global de commits

---

## 1. sdd-init/cocos

**What**: Initialized SDD context for the Cocos fullstack project
**Why**: Project setup for spec-driven development workflow
**Where**: /home/lord/Documentos/Proyectos/cocos

### Project Overview

**Name**: cocos  
**Type**: Full-stack web application (monorepo-style, two independent projects)  
**Persistence**: engram  

### Backend (CocosBackend/)

**Stack**: NestJS 10.0, TypeScript 5.1, Node.js 20 (via .nvmrc), TypeORM 0.3.20, PostgreSQL (pg 8.13), JWT Auth (passport-jwt)  
**Architecture**: Modular NestJS with repository pattern, feature-based modules  
**Key Libraries**: class-validator, class-transformer, bcrypt, cloudinary, openai, rxjs, pgvector  
**Database**: TypeORM with PostgreSQL, migrations managed via CLI scripts  
**Build**: nest-cli, ts-node, standalone Docker deployment  
**Node Version**: 20 (from .nvmrc)

**Patterns**:
- UUID primary keys with audit columns (@CreateDateColumn, @UpdateDateColumn)
- Repository pattern with @InjectRepository
- Custom ResponseBuilder wrapping all API responses (success, error, paginated)
- Global interceptor + exception filter for consistent responses
- DTOs with class-validator decorators
- JWT-based auth with permission-based access control (@Permission decorator, replaces @Auth)
- Absolute imports via `src/` prefix with moduleNameMapper in jest
- Feature modules: auth, common (adapters, filters, interceptors), and domain modules
- Soft delete with `isActive` boolean field

### Frontend (CocosFrontend/)

**Stack**: Next.js 15.1.2, React 18.3.1, TypeScript 5.7.3 (strict mode ON), Tailwind CSS 3.4.17  
**Architecture**: App Router with mixed Server/Client Components  
**Key Libraries**: Radix UI primitives, shadcn/ui components, Zustand 5.0.2, React Hook Form + Zod 3.24, Framer Motion, Recharts, SweetAlert2, js-cookie, next-themes  
**Build**: Next.js standalone output for Docker, tsup for bundling  
**Styling**: Custom design system with light/dark mode tokens  
**Node Version**: 20.18.0 (from .nvmrc)

**Patterns**:
- Server Components by default, `'use client'` for interactivity
- Custom path aliases: `@ui/*`, `@apis/*`, `@store/*`, `@interfaces/*`, `@hooks/*`, etc.
- API helpers in `src/helpers/apis/`
- Zustand stores in `src/store/`
- Component organization: `components/ui/`, `components/auth/`, feature folders
- JWT stored in HttpOnly cookies, middleware for route protection
- Mobile-first responsive design with custom breakpoint `am: '250px'`
- Forms with React Hook Form + zodResolver

### Quality Tools

| Tool | Backend | Frontend |
|------|---------|----------|
| ESLint | v8 + @typescript-eslint | v9 + eslint-config-next |
| Prettier | v3 | Not installed |
| TypeScript | 5.1 (strict: OFF) | 5.7 (strict: ON) |

### Environment

- **Node Version**: Managed via `.nvmrc` files in both subprojects
- **Docker**: Both backend and frontend have Dockerfiles
- **Environment**: `.env` + `.env.template` pattern in both
- **Database**: PostgreSQL with pgvector extension
- **Git**: Root repo has no commits yet; both subprojects have independent git histories

---

## 2. sdd/cocos/testing-capabilities

## Testing Capabilities

**Strict TDD Mode**: enabled  
**Detected**: 2026-05-04

### Test Runner
- Command: `npm run test` (backend), not available (frontend)
- Framework: jest (backend)

### Test Layers
| Layer | Available | Tool |
|-------|-----------|------|
| Unit | ✅ / ❌ | jest (backend only) |
| Integration | ✅ / ❌ | supertest + NestJS TestingModule (backend only) |
| E2E | ⚠️ / ❌ | jest config referenced but `test/jest-e2e.json` missing (backend) |

### Coverage
- Available: ✅ (backend only)
- Command: `npm run test:cov` (jest --coverage)

### Quality Tools
| Tool | Available | Command |
|------|-----------|---------|
| Linter | ✅ | `npm run lint` (eslint) |
| Type checker | ✅ | `tsc --noEmit` (frontend), `nest build` (backend) |
| Formatter | ✅ / ❌ | `npm run format` (prettier, backend only) |

### Notes
- Backend has 57 `.spec.ts` files across src/ modules
- Frontend has NO testing framework configured
- Backend E2E tests: `test:e2e` script references `./test/jest-e2e.json` but the file does not exist
- Recommendation: Add Vitest or Jest + React Testing Library to frontend for full TDD coverage

---

## 3. Exploración: Nuevo Frontend Cocos basado en bitubi

## Exploration: Nuevo Frontend Cocos basado en bitubi

### Current State

**CocosFrontend** es un dashboard de gestión empresarial (ERP) para una empresa mecánica/automotriz. Está construido con Next.js 15.1.2 + App Router + TypeScript 5.7.3 + Tailwind CSS 3.4.17.

**Features existentes (15 módulos):**
1. **Dashboard** — Stats cards, gráficos de ventas (recharts), top productos, low stock alerts, profit margins, top clients, service stats, margin evolution
2. **Productos** — Catálogo con filtros, CRUD, bulk import CSV, bulk image upload, OCR inventory (IA para extraer productos de fotos)
3. **Clientes** — CRUD con data table (tanstack table)
4. **Ventas** — Historial con data table, checkout/proforma con carrito
5. **Lotes** — Gestión de inventario por lotes
6. **Proveedores** — CRUD
7. **Órdenes de Compra** — Gestión de órdenes a proveedores
8. **Categorías** — CRUD
9. **Presentaciones** — CRUD
10. **Marcas** — CRUD
11. **Servicios** — Gestión de servicios mecánicos
12. **Automóviles** — CRUD vinculado a clientes
13. **Roles** — Gestión de roles y permisos
14. **Usuarios** — Gestión de usuarios
15. **WhatsApp** — Inbox de conversaciones con bot/polling cada 15s
16. **Notificaciones** — Sistema de notificaciones con filtros
17. **Chatbot** — Chatbot flotante con IA

**Arquitectura actual:**
- Next.js App Router con Server Components por defecto
- Middleware para auth (JWT en cookies)
- Server Actions para pasar user info entre middleware y layouts
- Client Components con 'use client' para interactividad
- API helpers: fetch directo al backend REST (NestJS)
- State: Zustand (solo UI store — sidebar), React Context (cart)
- Forms: React Hook Form + validación inline (no Zod en forms)
- Styling: Tailwind con design system custom (colores light-* y dark-*)
- UI Components: Radix UI + shadcn/ui (botón, card, dialog, etc.)
- Tables: TanStack Table
- Charts: Recharts
- PDF: jsPDF + html2canvas
- Images: Cloudinary
- Auth: JWT en cookies (js-cookie), login básico

**Conexión al backend:**
- Backend: NestJS (CocosBackend) en `/api/*`
- REST API con JWT Bearer token
- No GraphQL, no tRPC
- Cada page server component hace fetch con el token de cookies

### Affected Areas
- Todo el frontend actual (`CocosFrontend/`) necesita reemplazo
- Backend REST API se mantiene (no cambia)
- Auth system actual (JWT cookies) vs nuevo (better-auth)

### Comparison: Current Cocos vs bitubi

| Aspect | Cocos (Current) | bitubi (Reference) |
|--------|-----------------|-------------------|
| **Framework** | Next.js 15 App Router | React 19 + Vite 7 |
| **Routing** | File-based (App Router) | react-router-dom v7 (code-based) |
| **Data Fetching** | Server Components + fetch | Apollo Client (GraphQL) + TanStack Query |
| **Auth** | Custom JWT (cookies) | better-auth (org-based, sessions) |
| **State Mgmt** | Zustand (minimal) + Context | Apollo cache + TanStack Query |
| **Forms** | React Hook Form (inline validation) | React Hook Form + Zod (@hookform/resolvers) |
| **Styling** | Tailwind 3 + custom colors | Tailwind 4 + CSS variables (oklch) |
| **UI Components** | Radix + shadcn/ui | Base UI (@base-ui/react) + custom |
| **Theme** | next-themes | Custom ThemeContext |
| **Notifications** | SweetAlert2 | sonner (toasts) |
| **Build** | Next.js standalone | Vite + SPA |
| **Testing** | None | Vitest + jsdom + Testing Library |
| **Package Manager** | npm | bun |
| **Monorepo** | No | Yes (turbo) |

### What's Working / What's Not

**Working:**
- Dashboard con métricas y gráficos funcionales
- CRUDs básicos para todas las entidades
- Sistema de carrito + checkout (proforma)
- WhatsApp inbox con polling
- Notificaciones en tiempo real
- OCR inventory (feature avanzada con IA)
- Bulk import/export
- Dark mode

**Pain Points (Why it needs replacement):**
1. **Next.js App Router overkill** — No necesita SSR/SSG; es una app dashboard puramente cliente
2. **Server Components complejidad** — Auth check repetido en CADA page, token pasado como prop a cada API helper
3. **No testing** — Cero cobertura de tests
4. **Form validation inconsistente** — Inline rules en RHF, no Zod schemas centralizados
5. **State management débil** — Zustand solo para UI, no hay cache de datos global
6. **Polling en vez de realtime** — WhatsApp hace polling cada 15s en vez de subscriptions
7. **window.location.reload()** — Usado después de mutaciones en vez de invalidar cache
8. **SweetAlert2** — Bloqueante y feo; no encaja con el diseño moderno
9. **Código duplicado** — Cada page repite el patrón cookie check + redirect
10. **No type safety en API** — Interfaces manuales, no generadas del backend
11. **Tailwind config masivo** — 238 líneas de colores custom vs CSS variables limpias
12. **React 18** — bitubi usa React 19 con mejoras de performance

### Key Differences & Lessons from bitubi

**1. Feature-Based Architecture**
bitubi organiza por features, no por tipo de archivo:
```
features/
  categories/
    components/
    graphql/
    hooks/
    pages/
    index.ts
```
Cocos mezcla todo en `components/` y `app/`.

**2. GraphQL + Apollo Client**
- Type-safe queries con codegen
- Cache automático y normalizado
- Subscriptions SSE para realtime
- Pagination con relay style

**3. better-auth**
- Sessions con cookies httpOnly automáticas
- Organizaciones multi-tenant
- Hooks `useSession()`, `useActiveOrganization()`
- Invitations, forgot password, etc.

**4. React Hook Form + Zod**
- Schemas de validación centralizados
- `applyServerErrors()` para mapear errores del backend a campos
- `useUnsavedChanges()` para detectar cambios sin guardar

**5. Tailwind 4 + CSS Variables**
- Colores con oklch en `:root` y `.dark`
- `@theme inline` para custom properties
- No `tailwind.config.js` masivo

**6. Base UI en vez de Radix**
- `@base-ui/react` es más ligero y moderno
- Componentes headless con mejor DX

**7. Vite + SPA**
- Build rápido
- No SSR innecesario
- Hot reload instantáneo

### Recommendation

**Approach: React 19 + Vite + TypeScript (basado en bitubi)**

**Pros:**
- SPA pura, sin complejidad de SSR
- Feature-based architecture limpia
- GraphQL opcional (si backend lo soporta) o REST con TanStack Query
- better-auth para auth moderno
- Testing desde el día 1 (Vitest)
- Tailwind 4 con CSS variables
- React 19 con mejoras de compiler

**Cons:**
- Migración completa de todas las páginas
- Si backend no tiene GraphQL, hay que mantener REST
- Re-entrenamiento del equipo en nuevos patrones

**Effort: High** — Es un rewrite completo, pero bitubi da el blueprint.

### Risk Areas
1. **Backend coupling** — Cocos backend es REST; bitubi usa GraphQL. Decidir si se mantiene REST o se agrega GraphQL al backend.
2. **Auth migration** — Cambiar de JWT custom a better-auth requiere cambios en backend.
3. **Feature parity** — OCR inventory, WhatsApp inbox, chatbot son features complejas que no existen en bitubi.
4. **Data migration** — No aplica (mismo backend), pero el frontend nuevo debe soportar todas las entidades.
5. **Tiempo de desarrollo** — ~2-3 meses para rewrite completo con 1 developer.
6. **Testing** — Cocos no tiene tests; el nuevo frontend debe tener cobertura desde el inicio.

### Ready for Proposal
**Yes.** El siguiente paso es crear una propuesta formal con:
1. Stack tecnológico definitivo (React 19 + Vite + Tailwind 4 + TanStack Query + better-auth)
2. Estructura de carpetas feature-based
3. Plan de migración por módulos (dashboard primero, luego CRUDs)
4. Definición de API: ¿REST con TanStack Query o GraphQL?
5. Auth: ¿better-auth con backend actual o mantener JWT?

### Relevant Files
- `/home/lord/Documentos/Proyectos/cocos/CocosFrontend/src/app/dashboard/*` — Todas las páginas
- `/home/lord/Documentos/Proyectos/cocos/CocosFrontend/src/components/*` — Componentes por feature
- `/home/lord/Documentos/Proyectos/cocos/CocosFrontend/src/helpers/apis/*` — API helpers REST
- `/home/lord/Documentos/Work/bitubi/apps/admin/src/App.tsx` — Router y providers
- `/home/lord/Documentos/Work/bitubi/apps/admin/src/features/*` — Feature-based architecture
- `/home/lord/Documentos/Work/bitubi/apps/admin/src/lib/auth-client.ts` — Auth con better-auth
- `/home/lord/Documentos/Work/bitubi/apps/admin/src/index.css` — Tailwind 4 + CSS variables

---

## 4. Node.js version standardization

**What**: Created `.nvmrc` with Node v22 as the standardized version for CocosFrontendV2

**Why**: User had Node v24.7.0 installed which is very recent and caused npm install timeout issues (ETIMEDOUT). While v24 is technically LTS, v22 has much wider package ecosystem support and better stability.

**Where**: `/home/lord/Documentos/Proyectos/cocos/CocosFrontendV2/.nvmrc`

**Learned**:
- Node v24 Krypton is LTS as of April 2026, but package ecosystem support is still catching up
- The npm ETIMEDOUT errors are primarily network connectivity issues, not Node version issues
- Having `.nvmrc` ensures all developers use the same Node version
- To switch: `nvm install` (reads .nvmrc) or `nvm use` in the project directory

---

## 5. Git init + first commit CocosFrontendV2

**What**: Initialized git repository in CocosFrontendV2 and made first commit with entire project bootstrap

**Why**: User requested to start versioning the project before continuing with more features

**Where**: `/home/lord/Documentos/Proyectos/cocos/CocosFrontendV2/`

**Commit:**
- `b619988` feat: bootstrap CocosFrontendV2 with React 19 + Vite + Tailwind v4
- 59 files changed, 12,489 insertions
- Includes: Phase 1 (Foundation) + Phase 2 (Core Infrastructure) + Login page

**Files included:**
- Config: package.json, vite.config.ts, tsconfig*, eslint, prettier, .nvmrc
- Tailwind v4: src/index.css with oklch tokens
- Core infra: api-client, query-client, AuthContext, hooks (useAuth, useUser, usePermissions)
- Router: router.tsx with lazy loading + guards (RequireAuth, GuestOnly, RequirePermission)
- Layout: AppLayout, AppSidebar with permission filtering
- UI: shadcn components (button, card, input, dialog, sidebar, sonner, etc.)
- Testing: Vitest + Testing Library + MSW setup
- Auth feature: LoginPage, LoginForm, login-schema (Zod)
- Placeholder pages: Dashboard, Products, Clients, Sales, Services, PurchaseOrders, WhatsApp, Settings

**Learned:**
- For new projects, the first commit can include the entire bootstrap
- Subsequent commits should be atomic (one logical change per commit)
- Git conventions: feat prefix, max 50 chars, no period at end

---

## 6. Open Design prompt with color palette override

**What**: Added explicit COLOR PALETTE OVERRIDE section to the Open Design prompt to force oklch colors instead of design system defaults

**Why**: Open Design's 71 design systems each enforce their own color palette (hex values). Our project uses custom oklch colors (indigo primary). Without an override, Open Design would generate interfaces with incorrect colors that don't match our design system.

**Solution implemented:**
1. Instruct user to select "Neutral Modern (default)" design system (most neutral, B2B-oriented)
2. Set High Fidelity (not wireframe)
3. Add CRITICAL section: "COLOR PALETTE OVERRIDE" that says:
   - IGNORE completely the design system's default colors
   - Use EXCLUSIVELY the provided oklch palette
   - NO hex, rgb, hsl allowed
   - All backgrounds, texts, borders, accents must use CSS variables
   - Include both light and dark themes with exact oklch values
4. Include shared tokens (font, radius, transitions)

**Key oklch values for Cocos:**
- Primary light: oklch(0.51 0.24 264) — Indigo
- Primary dark: oklch(0.68 0.20 264) — Indigo lighter
- Background light: oklch(0.979 0.004 75) — Warm off-white
- Background dark: oklch(0.092 0.006 265) — Dark blue-black

**Where**: `docs/opendesign-prompts/auth-login.md`

**Learned:**
- Open Design design systems have hardcoded hex colors
- Must explicitly override with "IGNORE default colors" instruction
- oklch color space must be enforced with "NO hex, rgb, hsl" rule
- Both light and dark themes need full palette specification
- "Neutral Modern (default)" is the best starting point for B2B dashboards

---

## 7. Session summary: Implementar CocosFrontendV2

## Goal
Implementar el nuevo frontend CocosFrontendV2 (React 19 + Vite + Tailwind CSS v4) comenzando desde la fase de diseño con Open Design hasta la implementación de las primeras vistas funcionales.

## Instructions
- NUNCA commitear sin instrucción explícita del usuario (regla global guardada)
- Usar modo interactivo para SDD
- Open Design genera HTML/CSS puro, nosotros convertimos a React + Tailwind v4
- Colores oklch exclusivamente
- Tailwind CSS v4 con plugin de Vite (sin PostCSS)

## Discoveries
- Node v24 puede causar problemas con npm install en conexiones lentas
- Tailwind CSS v4 es un plugin de Vite (@tailwindcss/vite), NO usa PostCSS
- No existe tailwind.config.js en v4 - toda la config va en CSS con @theme inline
- Open Design genera HTML + CSS puro con <style> tags, no Tailwind
- Open Design tiene 71 design systems que fuerzan colores hex - hay que hacer override con oklch
- shadcn/ui v4 crea archivos en directorio literal @/ en vez de src/ - requiere mover manualmente
- @radix-ui/react-slot no expone .Root en v4 - hay que ajustar componentes

## Accomplished
- ✅ SDD Phase 1: Foundation (Vite + React 19 + Tailwind v4 + shadcn/ui + Vitest + MSW)
- ✅ SDD Phase 2: Core Infrastructure (apiClient, TanStack Query, AuthContext, Router, Layout, Guards)
- ✅ Open Design workflow establecido: HTML/CSS puro → React + Tailwind v4
- ✅ Prompts creados para Open Design (auth-login, auth-register, dashboard)
- ✅ Login page implementada con glassmorphism, animaciones, validación Zod
- ✅ Register page implementada con indicador de fortaleza de contraseña
- ✅ Dashboard implementado con stats cards, gráficos SVG, tablas, listas
- ✅ Theme toggle global (claro/oscuro) en todas las vistas
- ✅ Auth guards con feature flag VITE_DISABLE_AUTH_GUARDS
- ✅ Mobile sidebar refactor con header dedicado (estilo Tico)
- ✅ Git versionado: 12 commits atómicos en CocosFrontendV2/
- ✅ .nvmrc con Node v22 para estandarización
- ✅ Regla global establecida: solo commitear cuando el usuario lo pida explícitamente

## Next Steps
- Implementar más vistas con Open Design (Productos, Clientes, Ventas, etc.)
- Conectar formularios con API real del backend
- Implementar gráficos con Recharts en lugar de SVG puro
- Agregar más tests unitarios e integración
- Polish responsive design en todas las vistas

## Relevant Files
- CocosFrontendV2/src/features/auth/pages/LoginPage.tsx — Login con glassmorphism
- CocosFrontendV2/src/features/auth/pages/RegisterPage.tsx — Registro con fortaleza de password
- CocosFrontendV2/src/features/dashboard/pages/DashboardPage.tsx — Dashboard con charts SVG
- CocosFrontendV2/src/components/layout/app-layout.tsx — Layout con sidebar mobile
- CocosFrontendV2/src/components/layout/app-sidebar.tsx — Sidebar con navegación
- CocosFrontendV2/src/components/ui/theme-toggle.tsx — Toggle claro/oscuro global
- CocosFrontendV2/src/index.css — Tailwind v4 con tokens oklch y animaciones
- docs/opendesign-prompts/ — Prompts para Open Design
- .nvmrc — Node v22 estandarizado

---

## 8. Skill Registry

# Skill Registry

**Delegator use only.** Any agent that launches sub-agents reads this registry to resolve compact rules, then injects them directly into sub-agent prompts. Sub-agents do NOT read this registry or individual SKILL.md files.

See `_shared/skill-resolver.md` for the full resolution protocol.

## User Skills

| Trigger | Skill | Path |
|---------|-------|------|
| When working with Next.js - routing, Server Actions, data fetching | nextjs-15 | /home/lord/.config/opencode/skills/nextjs-15/SKILL.md |
| When writing TypeScript code - types, interfaces, generics | typescript | /home/lord/.config/opencode/skills/typescript/SKILL.md |
| When styling with Tailwind - cn(), theme variables, no var() in className | tailwind-4 | /home/lord/.config/opencode/skills/tailwind-4/SKILL.md |
| When using Zod for validation - breaking changes from v3 | zod-4 | /home/lord/.config/opencode/skills/zod-4/SKILL.md |
| When managing React state with Zustand | zustand-5 | /home/lord/.config/opencode/skills/zustand-5/SKILL.md |
| Cuando se hacen commits, se escriben mensajes de commit, o se discute sobre flujo de trabajo de Git | tico-git-conventions | /home/lord/.config/opencode/skills/tico-git-conventions/SKILL.md |
| Cuando se habla de review, mergear PR, revisar código, o verificar cambios antes de mergear | tico-review-flow | /home/lord/.config/opencode/skills/tico-review-flow/SKILL.md |

## Compact Rules

### nextjs-15
- Server Components by default — no directive needed for async data fetching
- Add `'use client'` ONLY for interactivity: useState, useEffect, event handlers, browser APIs
- Server Actions: use `"use server"`, call `revalidatePath()` / `redirect()` after mutations
- Route handlers: `app/api/*/route.ts` with `NextRequest` / `NextResponse`
- Metadata: export `metadata` object from page/layout, no `<Head>` component
- Middleware: root-level `middleware.ts` with `NextResponse.redirect()` for auth guards
- Use `Suspense` + `loading.tsx` for streaming, parallel fetching with `Promise.all`

### typescript
- NEVER use `any` — prefer `unknown` + type guards, or generics
- ALWAYS create const objects first, then extract types: `as const` → `(typeof OBJ)[keyof typeof OBJ]`
- Flat interfaces: one level depth max, nested objects → dedicated interface
- Use `import type` for type-only imports
- Backend tsconfig: strict mode is OFF (strictNullChecks: false, noImplicitAny: false)
- Frontend tsconfig: strict mode is ON

### tailwind-4
- **NOTE: Project uses Tailwind CSS 3.4, NOT v4. Ignore v4-specific breaking changes.**
- Use `cn()` for conditional/merged classes; static classes → plain `className`
- NEVER use hex colors in className: use Tailwind semantic colors (`text-slate-400`, `bg-white`)
- NEVER use `var()` in className — use `style` prop for dynamic values
- For libraries that don't accept className (Recharts): use `var()` in style constants only
- Responsive: `mobile-first` with `md:`, `lg:` prefixes
- Use `dark:` prefix for dark mode classes

### zod-4
- **NOTE: Project uses Zod 3.24, NOT v4. Ignore v4 breaking changes section.**
- Use `z.string().email()`, `z.string().uuid()`, `z.string().url()` (v3 syntax)
- Use `z.string().min(1)` instead of `.nonempty()`
- Parse with `.parse()` (throws) or `.safeParse()` (returns `{success, data/error}`)
- Extract type: `type T = z.infer<typeof schema>`
- Integration: use `zodResolver(schema)` with React Hook Form
- Refine passwords with `.refine()` for custom validation rules

### zustand-5
- Use selectors to prevent re-renders: `const name = useStore(s => s.name)`
- For multiple fields: `useShallow` from `zustand/react/shallow`
- NEVER select entire store: `const store = useStore()` causes re-renders on ANY change
- Async actions: set loading/error flags, wrap fetch in try/catch, set state after
- Slices pattern: create slice functions, combine in main store with spread
- Persist middleware: `persist(storeFn, { name: 'key' })` for localStorage
- DevTools: wrap with `devtools(storeFn, { name: 'StoreName' })`

### tico-git-conventions
- **NUNCA commitear directamente a `master`/`main`** — siempre crear rama
- Flujo: crear rama → cambios → review local con `git diff` → usuario dice "está listo" → commit → push → PR → esperar review → mergear
- Commits atómicos: UN solo cambio lógico por commit, máximo 50 caracteres
- Tipos: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `style`
- Sin body, sin bullets, sin punto final
- NUNCA mergear automáticamente sin review

### tico-review-flow
- **NUNCA mergear sin review previo**
- Self-review, peer review, o AI review antes de mergear
- Solo mergear cuando: código funciona, sin bugs obvios, sigue convenciones, PR tiene contexto claro
- **NUNCA usar merge commit** — preferir squash para historial lineal
- Comando: `gh pr merge <n> --squash --delete-branch`

## Project Conventions

| File | Path | Notes |
|------|------|-------|
| AGENTS.md (Backend) | /home/lord/Documentos/Proyectos/cocos/CocosBackend/AGENTS.md | Index — comprehensive NestJS backend conventions |
| AGENTS.md (Frontend) | /home/lord/Documentos/Proyectos/cocos/CocosFrontend/AGENTS.md | Index — comprehensive Next.js frontend conventions |

---

## 9. Session summary: Bulk upload Excel

## Goal
Implementar backend para bulk upload de productos vía Excel en CocosBackend (NestJS).

## Discoveries
- El proyecto YA tenía bulk import por CSV en el frontend (PapaParse), pero NO por Excel
- El endpoint `POST /api/product/bulk` ya existía para JSON — solo recibía array de items
- `ProductService.bulkCreate()` no usaba transacciones explícitas (mismo comportamiento que mantuvimos)
- Los tests de Product estaban rotos previamente por falta de mocks (CategoryRepository, FeaturesService, SemanticSearchService)
- El ResponseInterceptor detecta objetos con `success` y NO los envuelve — por eso el controller debe retornar datos crudos

## Accomplished
- ✅ Agregada librería `xlsx` (SheetJS) al backend
- ✅ Creado `ExcelParserService` (`src/product/services/excel-parser.service.ts`) — parsea .xlsx/.xls a array de objetos con headers normalizados
- ✅ Extendido `BulkProductItemDto` con `lastPriceBuy` y `marginPercent` opcionales
- ✅ Extraído `bulkCreateCore()` del service — lógica compartida entre JSON bulk y Excel bulk
- ✅ Agregado `bulkCreateFromExcel()` al service — resuelve FKs por nombre o UUID, valida, crea productos
- ✅ Nuevo endpoint `POST /api/product/bulk-excel` en controller con `FileInterceptor` y `FileValidationPipe` (5MB, .xlsx/.xls)
- ✅ Corregidos 3 bugs críticos:
  1. Keys repetidas en fallback de columnas (agregado camelCase: `lastPriceBuy`, `marginPercent`)
  2. Controller retornaba `success: true` manualmente — ahora retorna datos crudos para que el ResponseInterceptor maneje
  3. Números de fila incorrectos en errores — ahora usa `rowMapping` para reportar la fila real del Excel
- ✅ Tests arreglados: `product.service.spec.ts` (18 PASSED) y `product.controller.spec.ts` (15 PASSED)
- ✅ TypeScript compila sin errores

## Next Steps
- Implementar frontend para subir Excel (adaptar componente existente de CSV o crear uno nuevo)
- Probar manualmente con archivo Excel real
- Considerar agregar endpoint `GET /api/product/bulk-excel/template` para descargar plantilla

## Relevant Files
- `CocosBackend/src/product/services/excel-parser.service.ts` — parser de Excel
- `CocosBackend/src/product/product.service.ts` — bulkCreateCore(), bulkCreateFromExcel()
- `CocosBackend/src/product/product.controller.ts` — endpoint POST /api/product/bulk-excel
- `CocosBackend/src/product/dto/bulk-create-product.dto.ts` — DTOs extendidos
- `CocosBackend/src/product/product.module.ts` — registro de ExcelParserService
- `CocosBackend/package.json` — dependencia xlsx
- `CocosBackend/src/product/product.service.spec.ts` — tests del service (18 pasan)
- `CocosBackend/src/product/product.controller.spec.ts` — tests del controller (15 pasan)

---

## 10. Apply Progress — Refactor Permisos

**What**: Completed all Phase 5 cleanup and documentation tasks for the granular permissions refactor
**Why**: Final phase — deprecate old auth, document new system, clean config files, verify migration completeness
**Where**: 
- CocosBackend/src/auth/decorators/auth.decorator.ts
- CocosBackend/AGENTS.md
- CocosBackend/.env.template
- openspec/refactor-sistema-permisos-granulares/tasks.md
- openspec/refactor-sistema-permisos-granulares/apply-progress.md
**Learned**: 
- No @Auth(ValidRoles...) usages remain in the entire backend — 100% migration complete
- FEATURES_* env vars were still in .env.template even though features moved to DB-managed model
- AGENTS.md had outdated auth patterns that needed replacement, not just addition

---

## 11. SDD modo interactivo

**What**: Decisión de usar modo interactivo en SDD cuando hay tareas largas que podrían trigger compaction
**Why**: En modo automático, si ocurre compaction durante una tarea larga, el orquestador pierde todo el contexto de por qué lanzó sub-agentes y qué fase sigue. El usuario no puede enviar mensajes durante el automático para decir "guardá el summary". Resultado: trabajo perdido o duplicado.
**Where**: Flujo de trabajo SDD en general
**Learned**: 
- Modo automático = OK para tareas cortas (una fase, pocos minutos)
- Modo interactivo = OBLIGATORIO para tareas largas (múltiples fases, horas de trabajo)
- En interactivo, el usuario puede ver el compaction y decir "guardá el summary" antes de continuar
- Checkpoints automáticos en engram entre fases ayudan a recuperar contexto si algo falla
- Siempre guardar session_summary antes de largar una nueva fase pesada

---

## 12. User preference: only commit when explicitly requested

**What**: User mandated that I should NEVER commit code without explicit instruction

**Why**: User wants full control over git commits to ensure they review and approve changes before version control

**Rule**: 
- NEVER commit code automatically or proactively
- NEVER commit even after successful implementation
- ONLY commit when user explicitly says words like "commitea", "hacé commit", "commit", etc.
- Wait for explicit instruction before staging or committing any files
- This applies to ALL projects, not just the current one

**Scope**: Global / Personal preference
**Applies to**: All projects and repositories
