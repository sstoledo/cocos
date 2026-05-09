# Cocos — Notas de Reinstalación

> **Fecha:** 2026-05-09  
> **Motivo:** Cambio de SO — preservar setup del proyecto

---

## Requisitos del Sistema

- **Node.js**: v20 para backend, v22 para frontend nuevo (ver `.nvmrc` en cada proyecto)
- **Package manager**: npm (backend), npm (frontend viejo), npm (frontend nuevo)
- **Database**: PostgreSQL con extensión pgvector
- **Docker**: Opcional, hay Dockerfiles en ambos proyectos
- **Git**: Subproyectos tienen historiales independientes

## Instalación Rápida

```bash
# 1. Clonar el repo (este repo tiene docs/ + openspec/ + engram-backup/)
git clone <repo-url> cocos
cd cocos

# 2. Backend
cd CocosBackend
nvm use        # usa Node 20
npm install
# copiar .env.template a .env y configurar
npm run migration:run
npm run start:dev

# 3. Frontend Viejo (Next.js)
cd ../CocosFrontend
nvm use        # usa Node 20
npm install
# copiar .env.local si aplica
npm run dev

# 4. Frontend Nuevo (React 19 + Vite) — en desarrollo
cd ../CocosFrontendV2
nvm use        # usa Node 22
npm install
npm run dev
```

## Estructura del Repo

```
cocos/
├── docs/                        # PRDs, TDDs, fases del proyecto
│   ├── PRD.md                   # PRD general
│   ├── FASES.md                 # Lista de fases
│   ├── BACKLOG.md               # Backlog
│   └── fase-NN-*/               # Una carpeta por fase
├── openspec/                    # SDD artifacts
│   ├── specs/                   # Specs generales
│   └── changes/                 # Cambios específicos
├── engram-backup/               # Este directorio — backup de conocimiento
│   └── README.md                # Observaciones de engram exportadas
├── CocosBackend/                # NestJS + TypeORM (git propio)
├── CocosFrontend/               # Next.js 15 (git propio)
└── CocosFrontendV2/             # React 19 + Vite (git propio)
```

## Conocimiento Clave (de Engram)

### Backend
- **Testing**: Jest configurado. Comando: `npm run test`
- **Auth**: Usa `@Permission()` decorator, `@Auth()` está deprecado
- **Response**: `ResponseInterceptor` envuelve automáticamente — NO retornar `{success: true}` manualmente
- **Bulk Excel**: Endpoint `POST /api/product/bulk-excel` con parser de Excel

### Frontend Viejo (CocosFrontend)
- **Next.js App Router** — está siendo reemplazado por CocosFrontendV2
- **Tailwind 3** con config masiva de colores custom
- **No tiene tests** — cero cobertura
- **SweetAlert2** para notificaciones (feo, bloqueante)

### Frontend Nuevo (CocosFrontendV2)
- **React 19 + Vite + Tailwind v4**
- **Tailwind v4** = plugin de Vite, NO usa PostCSS
- **No hay `tailwind.config.js`** — config en CSS con `@theme inline`
- **Colores oklch** exclusivamente — ver docs en `docs/opendesign-prompts/`
- **shadcn/ui v4** crea archivos en directorio literal `@/` — mover a `src/`
- **Testing**: Vitest + Testing Library + MSW configurado
- **Auth**: Context propio con guards (`RequireAuth`, `GuestOnly`)
- **Node v22** — `.nvmrc` incluido

## Reglas de Trabajo (Mías)

1. **NUNCA commitear sin que yo lo pida explícitamente**
2. **Modo interactivo para SDD** cuando son tareas largas
3. **Colores oklch** para todo diseño nuevo
4. **Feature-based architecture** en CocosFrontendV2
5. **Commits atómicos** — un cambio lógico por commit, máx 50 chars

## Pendientes / Next Steps

- [ ] Conectar CocosFrontendV2 con API real del backend
- [ ] Implementar más vistas (Productos, Clientes, Ventas, etc.)
- [ ] Agregar Recharts para gráficos
- [ ] Mejorar cobertura de tests en backend
- [ ] Frontend nuevo necesita tests unitarios e integración
- [ ] Template de Excel para bulk upload (`GET /api/product/bulk-excel/template`)

## Contacto / Contexto

- **Proyecto**: ERP para empresa mecánica/automotriz
- **Stack preferido**: NestJS backend + React 19 frontend
- **Metodología**: SDD (Spec-Driven Development) con engram
- **Diseño**: Open Design → HTML/CSS puro → React + Tailwind v4
