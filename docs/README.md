# 📚 Documentación del Proyecto Cocos

> **Sistema de Gestión Automotriz e Inventario**  
> **Stack**: NestJS + Next.js 15 + PostgreSQL  
> **Última actualización**: 2026-04-27

---

## 📋 Documentos Principales

| Documento | Descripción |
|-----------|-------------|
| [**FASES.md**](./FASES.md) | Índice maestro de todas las fases (1-15) |
| [**PRD.md**](./PRD.md) | Product Requirements Document global — estado de todos los módulos |
| [**BACKLOG.md**](./BACKLOG.md) | Backlog de refinamientos y features futuras |

---

## 🗂️ Estructura de Carpetas

```
docs/
├── README.md                          ← Este archivo
├── FASES.md                           ← Índice maestro de fases
├── PRD.md                             ← Visión global del producto
├── BACKLOG.md                         ← Refinamientos pendientes
│
├── fase-01-ventas/                    ✅ Completada
│   ├── README.md                      ← Resumen
│   ├── PRD.md                         ← Requerimientos
│   └── TDD.md                         ← Diseño técnico
│
├── fase-02-usuarios-roles/            ✅ Completada
│   ├── README.md
│   ├── PRD.md
│   ├── TDD-usuarios.md
│   └── TDD-roles.md
│
├── fase-03-dashboard/                 ✅ Completada
│   ├── README.md
│   ├── PRD.md
│   └── TDD.md
│
├── fase-04-registro-servicios/        ✅ Completada
│   ├── README.md
│   └── PRD.md
│
├── fase-05-paginacion-filtrado/       ✅ Completada
│   ├── README.md
│   └── PRD.md
│
├── fase-06-devoluciones/              ✅ Completada
│   ├── README.md
│   └── PRD.md
│
├── fase-07-reportes/                  ✅ Completada
│   ├── README.md
│   └── PRD.md
│
├── fase-08-proveedores/               ✅ Completada
│   ├── README.md
│   └── PRD.md
│
├── fase-09-notificaciones/            ✅ Completada
│   ├── README.md
│   └── PRD.md
│
├── fase-10-precios-margenes/          ✅ Completada (core)
│   ├── README.md
│   ├── PRD.md
│   ├── TDD.md
│   └── REFINAMIENTOS.md
│
├── fase-11-ocr-busqueda-semantica/    ✅ Completada
│   ├── README.md
│   ├── PRD.md                         ← Índice de ambas features
│   ├── PRD-ocr.md
│   ├── TDD-ocr.md
│   ├── PRD-semantic-search.md
│   └── TDD-semantic-search.md
│
├── fase-12-carga-imagenes/            ✅ Completada
│   ├── README.md
│   ├── PRD.md
│   └── TDD.md
│
├── fase-13-carga-productos/           ❌ Pendiente
│   ├── README.md
│   ├── PRD.md
│   └── TDD.md
│
├── fase-14-chatbot-interno/           ❌ Pendiente
│   └── README.md                      ← Apunta a docs en fase-11
│
├── fase-15-whatsapp-chatbot/          ❌ Pendiente
│   ├── README.md
│   ├── PRD.md
│   └── TDD.md
│
└── extras/
    └── sustento-arbol-problemas.md
```

---

## 📖 Convención de Nombres

Todas las fases siguen esta estructura estándar:

```
fase-XX-nombre-descriptivo/
├── README.md              ← SIEMPRE presente. Resumen ejecutivo
├── PRD.md                 ← SIEMPRE presente. Qué se implementó
├── TDD.md                 ← OPCIONAL. Cómo se implementó técnicamente
└── REFINAMIENTOS.md       ← OPCIONAL. Pendientes
```

### Excepciones justificadas

- **Fase 1**: Tiene TDD con nombre descriptivo (`TDD.md`) porque documenta dos aspectos técnicos (backend transaccional + frontend UI) en un solo archivo
- **Fase 11**: Tiene `PRD-ocr.md` + `TDD-ocr.md` y `PRD-semantic-search.md` + `TDD-semantic-search.md` porque son **dos features independientes** documentadas en un solo PRD/TDD original. El `PRD.md` actúa como índice.
- **Fase 14**: Solo `README.md` porque la documentación completa está en `fase-11/PRD-semantic-search.md` (sección chatbot)

---

## 🎯 Fases del Proyecto

### ✅ Completadas

| Fase | Nombre | Docs |
|------|--------|------|
| 1 | Ventas | [README](./fase-01-ventas/README.md) · [PRD](./fase-01-ventas/PRD.md) |
| 2 | Usuarios + Roles | [README](./fase-02-usuarios-roles/README.md) · [PRD](./fase-02-usuarios-roles/PRD.md) |
| 3 | Dashboard Home | [README](./fase-03-dashboard/README.md) · [PRD](./fase-03-dashboard/PRD.md) |
| 4 | Registro + Servicios | [README](./fase-04-registro-servicios/README.md) · [PRD](./fase-04-registro-servicios/PRD.md) |
| 5 | Paginación + Filtrado | [README](./fase-05-paginacion-filtrado/README.md) · [PRD](./fase-05-paginacion-filtrado/PRD.md) |
| 6 | Devoluciones y Estados | [README](./fase-06-devoluciones/README.md) · [PRD](./fase-06-devoluciones/PRD.md) |
| 7 | Reportes y Dashboard | [README](./fase-07-reportes/README.md) · [PRD](./fase-07-reportes/PRD.md) |
| 8 | Gestión de Proveedores | [README](./fase-08-proveedores/README.md) · [PRD](./fase-08-proveedores/PRD.md) |
| 9 | Notificaciones | [README](./fase-09-notificaciones/README.md) · [PRD](./fase-09-notificaciones/PRD.md) |
| 10 | Precios y Márgenes | [README](./fase-10-precios-margenes/README.md) · [PRD](./fase-10-precios-margenes/PRD.md) · [REFINAMIENTOS](./fase-10-precios-margenes/REFINAMIENTOS.md) |
| 11 | OCR + Búsqueda Semántica | [README](./fase-11-ocr-busqueda-semantica/README.md) · [PRD](./fase-11-ocr-busqueda-semantica/PRD.md) |
| 12 | Carga Masiva de Imágenes | [README](./fase-12-carga-imagenes/README.md) · [PRD](./fase-12-carga-imagenes/PRD.md) · [TDD](./fase-12-carga-imagenes/TDD.md) |
| 13 | Carga Masiva de Productos (CSV) | [README](./fase-13-carga-productos/README.md) · [PRD](./fase-13-carga-productos/PRD.md) · [TDD](./fase-13-carga-productos/TDD.md) |

### ❌ Pendientes

| Fase | Nombre | Prioridad | Docs |
|------|--------|-----------|------|
| 14 | Chatbot Interno | Alta | [README](./fase-14-chatbot-interno/README.md) |
| 15 | WhatsApp Chatbot | Media | [PRD](./fase-15-whatsapp-chatbot/PRD.md) · [TDD](./fase-15-whatsapp-chatbot/TDD.md) |

---

## 🔗 Enlaces Rápidos

### Fase Actual (13)
- [Resumen Fase 13](./fase-13-carga-productos/README.md)
- [PRD Carga Masiva de Productos (CSV)](./fase-13-carga-productos/PRD.md)
- [TDD Carga Masiva de Productos (CSV)](./fase-13-carga-productos/TDD.md)

### Próxima Fase (14)
- [README Chatbot Interno](./fase-14-chatbot-interno/README.md)

---

*Documentación mantenida por el equipo de desarrollo. Última actualización: 2026-04-27.*
