# Prompt para Open Design — Vista Dashboard (Interfaz Visual)

## Contexto

Diseña la **interfaz visual pura** del dashboard principal para **"Cocos"**, un ERP de gestión empresarial para una empresa mecánica/automotriz.

**Stack del proyecto final:** React 19 + Tailwind CSS v4 + Vite + TypeScript  
**Entregable esperado:** HTML5 completo y autocontenido con CSS puro en `<style>` tag. NO usar Tailwind CSS. NO usar frameworks.

---

## IMPORTANTE: Selección en Open Design

Al usar Open Design, seleccioná:
- **Skill:** Prototype / Dashboard
- **Design System:** **Neutral Modern (default)**
- **Fidelity:** **High Fidelity**
- **Visual Direction:** Elegí la que prefieras, pero la paleta se sobreescribe abajo

---

## 🎨 COLOR PALETTE OVERRIDE (CRÍTICO)

**IGNORÁ completamente los colores del design system seleccionado.**  
**Usá EXCLUSIVAMENTE esta paleta en oklch.**

### Modo Claro (data-theme="light")
```css
--background: oklch(0.979 0.004 75);
--foreground: oklch(0.11 0.006 265);
--card: oklch(1 0 0);
--card-foreground: oklch(0.11 0.006 265);
--primary: oklch(0.51 0.24 264);
--primary-foreground: oklch(0.99 0 0);
--secondary: oklch(0.935 0.006 75);
--secondary-foreground: oklch(0.22 0.008 265);
--muted: oklch(0.935 0.006 75);
--muted-foreground: oklch(0.52 0.013 265);
--accent: oklch(0.935 0.006 75);
--accent-foreground: oklch(0.22 0.008 265);
--destructive: oklch(0.57 0.22 27);
--border: oklch(0.875 0.006 75);
--input: oklch(0.875 0.006 75);
--ring: oklch(0.51 0.24 264);
--sidebar: oklch(0.935 0.006 75);
--sidebar-foreground: oklch(0.22 0.008 265);
--chart-1: oklch(0.51 0.24 264);
--chart-2: oklch(0.55 0.16 165);
--chart-3: oklch(0.53 0.17 25);
--chart-4: oklch(0.56 0.17 305);
--chart-5: oklch(0.60 0.15 220);
```

### Modo Oscuro (data-theme="dark")
```css
--background: oklch(0.092 0.006 265);
--foreground: oklch(0.94 0.004 265);
--card: oklch(0.135 0.007 265);
--card-foreground: oklch(0.94 0.004 265);
--primary: oklch(0.68 0.20 264);
--primary-foreground: oklch(0.10 0.006 265);
--secondary: oklch(0.18 0.008 265);
--secondary-foreground: oklch(0.94 0.004 265);
--muted: oklch(0.18 0.008 265);
--muted-foreground: oklch(0.60 0.01 265);
--accent: oklch(0.18 0.008 265);
--accent-foreground: oklch(0.94 0.004 265);
--destructive: oklch(0.65 0.22 20);
--border: oklch(1 0 0 / 10%);
--input: oklch(1 0 0 / 12%);
--ring: oklch(0.68 0.20 264);
--sidebar: oklch(0.135 0.007 265);
--sidebar-foreground: oklch(0.94 0.004 265);
--chart-1: oklch(0.68 0.20 264);
--chart-2: oklch(0.60 0.17 165);
--chart-3: oklch(0.57 0.17 25);
--chart-4: oklch(0.60 0.17 305);
--chart-5: oklch(0.65 0.15 220);
```

### Tokens Compartidos
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, system-ui, sans-serif;
--font-mono: 'JetBrains Mono', ui-monospace, monospace;
--radius-sm: 6px;
--radius-md: 10px;
--radius-lg: 14px;
--radius-xl: 18px;
--transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
```

---

## Layout General

### Estructura

```
+----------------------------------------------------------+
|  SIDEBAR (fijo, izquierda)    |  HEADER (topbar)        |
|  - Logo                       |  - Título página        |
|  - Navegación                 |  - Breadcrumb           |
|  - User dropdown              |  - Notificaciones       |
|                               |  - Theme toggle         |
|                               |                         |
+-------------------------------+-------------------------+
|                               |                         |
|                               |  CONTENT AREA           |
|                               |  - Stats cards (row)    |
|                               |  - Charts (2 cols)      |
|                               |  - Tables / Lists       |
|                               |                         |
+----------------------------------------------------------+
```

### Sidebar

- **Ancho:** 260px (desktop), colapsable a 72px
- **Fondo:** `var(--sidebar)`
- **Items:** Dashboard, Productos, Clientes, Ventas, Servicios, Órdenes, WhatsApp, Configuración
- **Cada item:** Icono + texto, hover `bg-sidebar-accent`, active `bg-sidebar-primary/10 text-sidebar-primary`
- **User section al final:** Avatar + nombre + dropdown
- **Toggle:** Botón para colapsar/expandir

### Header (Topbar)

- **Altura:** 64px
- **Fondo:** `var(--background)` con `backdrop-blur`
- **Izquierda:** Título "Dashboard" + breadcrumb "Inicio / Dashboard"
- **Derecha:**
  - Botón notificaciones (campana con badge rojo)
  - Theme toggle
  - Avatar del usuario con dropdown

### Content Area

- **Padding:** 24px
- **Grid:** 12-columnas, max-width fluido

---

## Secciones del Dashboard

### 1. Stats Cards (Fila superior)

**4 cards en grid (1x4 en desktop, 2x2 en tablet, 1x4 en mobile):**

```
+------------+------------+------------+------------+
| 💰 Ventas  | 📦 Stock   | 👥 Clientes| 🔔 Alertas |
|   $45,230  |   1,234    |   89       |   3        |
|   ↑ 12.5%  |   ↓ 2.3%   |   ↑ 5.1%   |   ↑ 1      |
+------------+------------+------------+------------+
```

**Cada card:**
- Fondo: `var(--card)`
- Borde: `var(--border)`
- Border-radius: `var(--radius-lg)`
- Padding: 20px
- Icono circular con fondo semitransparente del color correspondiente
- Número grande, bold
- Label pequeño, muted
- Badge de tendencia (flecha arriba/abajo + porcentaje)
- Hover: `shadow-lg translateY(-2px)`

**Colores por card:**
- Ventas: Primary (indigo)
- Stock: Success (verde)
- Clientes: Info (azul claro)
- Alertas: Warning/Danger (naranja/rojo)

### 2. Charts Row (2 columnas)

**Gráfico de Ventas (izquierda, 60%):**
- Título: "Ventas últimos 30 días"
- Subtítulo: "Comparación con mes anterior"
- Gráfico de líneas/área suave
- Eje Y: montos
- Eje X: días
- Tooltip al hover
- Línea principal: `var(--primary)`
- Área bajo la línea: gradiente `primary/20` a `transparent`
- Línea secundaria (mes anterior): `var(--muted-foreground)` dashed

**Gráfico de Categorías (derecha, 40%):**
- Título: "Ventas por categoría"
- Subtítulo: "Distribución del mes"
- Gráfico de dona/pie
- Colores: `chart-1`, `chart-2`, `chart-3`, `chart-4`, `chart-5`
- Leyenda a la derecha o debajo
- Hover: segmento resaltado

### 3. Recent Activity + Low Stock (2 columnas)

**Actividad Reciente (izquierda):**
- Título: "Actividad reciente"
- Lista de items:
  - Icono circular (color según tipo)
  - Texto: "Nueva venta #1234 - $1,250"
  - Timestamp: "Hace 5 minutos"
  - Separador sutil entre items
- Scrollable si hay más de 5 items
- "Ver todo" link al final

**Productos con Stock Bajo (derecha):**
- Título: "Stock bajo" (con badge de cantidad)
- Lista de productos:
  - Miniatura/imagen placeholder (40x40px, redondeada)
  - Nombre del producto
  - Stock actual (en rojo si < 10)
  - Botón "Reponer" (outline, pequeño)
- Máximo 5 items visibles
- "Ver todos" link al final

### 4. Tabla de Ventas Recientes (Full width)

- Título: "Últimas ventas"
- Subtítulo: "Historial de transacciones"
- Tabla con columnas:
  - ID (#)
  - Cliente
  - Fecha
  - Productos
  - Total
  - Estado (badge: Completada/Pendiente/Cancelada)
  - Acciones (icono de ojo/ver)
- 5 filas visibles
- Hover en fila: `bg-muted/50`
- Estado badges:
  - Completada: verde con fondo verde/10
  - Pendiente: amarillo/naranja con fondo/10
  - Cancelada: rojo con fondo rojo/10
- Paginación simple abajo (opcional)

---

## Componentes Reutilizables

### Card Base

```css
.card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 20px;
  transition: all var(--transition);
}
.card:hover {
  box-shadow: 0 10px 40px -10px oklch(0 0 0 / 15%);
}
```

### Stat Card

```css
.stat-card {
  /* Hereda .card */
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.stat-icon {
  width: 40px;
  height: 40px;
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
}
.stat-value {
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--foreground);
}
.stat-label {
  font-size: 0.875rem;
  color: var(--muted-foreground);
}
.stat-trend {
  font-size: 0.75rem;
  font-weight: 500;
  padding: 2px 8px;
  border-radius: var(--radius-sm);
}
```

### Badge

```css
.badge {
  display: inline-flex;
  align-items: center;
  padding: 4px 12px;
  border-radius: var(--radius-sm);
  font-size: 0.75rem;
  font-weight: 500;
}
.badge-success { background: oklch(0.65 0.20 150 / 0.1); color: oklch(0.65 0.20 150); }
.badge-warning { background: oklch(0.75 0.15 80 / 0.1); color: oklch(0.75 0.15 80); }
.badge-danger { background: oklch(0.55 0.22 25 / 0.1); color: oklch(0.55 0.22 25); }
```

---

## Sidebar Navigation Items

Con sus iconos SVG inline:

1. **Dashboard** — LayoutDashboard icon
2. **Productos** — Package icon
3. **Clientes** — Users icon
4. **Ventas** — ShoppingCart icon
5. **Servicios** — Wrench icon
6. **Órdenes** — ClipboardList icon
7. **WhatsApp** — MessageCircle icon
8. **Configuración** — Settings icon

**Active item:**
- Fondo: `oklch(0.51 0.24 264 / 0.1)` (light) / `oklch(0.68 0.20 264 / 0.15)` (dark)
- Texto: `var(--primary)`
- Borde izquierdo: 3px sólido `var(--primary)`

**Inactive item:**
- Texto: `var(--sidebar-foreground)`
- Hover: `bg-sidebar-accent`

---

## Responsive

| Breakpoint | Sidebar | Stats | Charts | Tables |
|---|---|---|---|---|
| Desktop (≥ 1024px) | Visible 260px | 4 cols | 60/40 split | Full table |
| Tablet (768-1023px) | Collapsed 72px | 2 cols | Stacked | Full table |
| Mobile (< 768px) | Hidden (hamburger) | 1 col | Stacked | Horizontal scroll |

---

## Animaciones

- **Cards enter:** stagger fade-in + slide-up (0.1s delay entre cada una)
- **Stats counter:** animación de conteo al cargar (0 → valor)
- **Chart draw:** líneas que se dibujan progresivamente
- **Sidebar toggle:** slide smooth (0.3s)
- **Row hover:** transición suave de fondo

---

## Restricciones

✅ **SÍ:**
- HTML5 semántico
- CSS puro en `<style>`
- Variables CSS oklch
- Iconos SVG inline
- JS mínimo (solo toggles)
- Tablas con HTML semántico (`<table>`, `<thead>`, `<tbody>`)

❌ **NO:**
- Tailwind, Bootstrap, frameworks CSS
- React, Vue, Angular
- Datos reales (usar placeholders/mock data)
- Charts con librerías (usar SVG/CSS para representación visual)
- Colores hex, rgb, hsl

---

## Checklist de Entrega

- [ ] HTML5 válido con estructura sidebar + header + content
- [ ] CSS puro con variables oklch
- [ ] Modo oscuro/claro
- [ ] Sidebar con navegación (8 items) + user section
- [ ] Header con título, breadcrumb, notificaciones, theme toggle, avatar
- [ ] 4 Stats cards con iconos, valores, tendencias
- [ ] Gráfico de líneas (ventas 30 días) — SVG/CSS visual
- [ ] Gráfico de dona (categorías) — SVG/CSS visual
- [ ] Lista de actividad reciente (5 items)
- [ ] Lista de stock bajo (5 items)
- [ ] Tabla de ventas recientes (5 filas + badges de estado)
- [ ] Badges: success, warning, danger
- [ ] Hover effects en cards, filas, botones
- [ ] Animaciones: card-enter, sidebar-toggle
- [ ] Responsive: desktop/tablet/mobile
- [ ] NO frameworks CSS
- [ ] NO datos reales (mock data con nombres genéricos)
- [ ] Todos los colores en oklch

---

## Notas para el Desarrollador

Este es el dashboard más complejo. Después de recibir el HTML:
- Sidebar → Componente React reutilizable (`AppSidebar`)
- Header → Componente React (`AppHeader`)
- Stats cards → Componente genérico (`StatCard`)
- Charts → Integrar con Recharts (librería de gráficos)
- Tabla → Componente con TanStack Table
- Datos mock → Reemplazar con TanStack Query + API real
