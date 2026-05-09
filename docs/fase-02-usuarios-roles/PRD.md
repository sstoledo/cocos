# PRD — Usuarios + Roles

## Visión General
Sistema de administración de usuarios y roles con control de acceso basado en permisos.

## Funcionalidades implementadas
- **ABM Usuarios**: Crear, editar, activar/desactivar usuarios
- **ABM Roles**: Crear roles personalizados
- **Permisos por feature**: Asignar/quitar permisos de features a roles
- **Registro público**: Formulario de registro con validación

## Endpoints principales
- `GET /api/auth/users` — Listar usuarios
- `POST /api/auth/register` — Registrar usuario
- `GET /api/roles` — Listar roles
- `GET /api/features` — Listar features
- `GET /api/permissions` — Listar permisos

## Entidades
- `User` — Usuario
- `Role` — Rol
- `Feature` — Feature del sistema
- `Permission` — Permiso (Role + Feature)
