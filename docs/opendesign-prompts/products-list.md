# Prompt para Open Design — Vista Listado de Productos (Interfaz Visual)

## Contexto

Diseña la **interfaz visual pura** de la página de listado de productos para **"Cocos"**, un ERP de gestión empresarial para una empresa mecánica/automotriz.

**Stack del proyecto final:** React 19 + Tailwind CSS v4 + Vite + TypeScript  
**Entregable esperado:** HTML5 completo y autocontenido con CSS puro en `<style>` tag. NO usar Tailwind CSS. NO usar frameworks.

---

## IMPORTANTE: Selección en Open Design

Al usar Open Design, seleccioná:
- **Skill:** Prototype / Dashboard
- **Design System:** **Neutral Modern (default)**
- **Fidelity:** **High Fidelity** (diseño final, no wireframe)
- **Visual Direction:** Elegí la que prefieras, pero la paleta de colores se sobreescribe abajo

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
--primary: oklch(0.51 0.24 264);           /* Indigo vibrante */
--primary-foreground: oklch(0.99 0 0);     /* Blanco */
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
--error: oklch(0.55 0.22 25);
--success: oklch(0.65 0.20 150);
--warning: oklch(0.75 0.15 80);
```

### Modo Oscuro (data-theme="dark")
```css
--background: oklch(0.092 0.006 265);
--foreground: oklch(0.94 0.004 265);
--card: oklch(0.135 0.007 265);
--card-foreground: oklch(0.94 0.004 265);
--primary: oklch(0.68 0.20 264);           /* Indigo más claro */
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
--error: oklch(0.65 0.22 20);
--success: oklch(0.70 0.18 150);
--warning: oklch(0.80 0.14 80);
```

### Tokens Compartidos
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, system-ui, sans-serif;
--font-mono: 'JetBrains Mono', ui-monospace, monospace;
--radius-sm: 6px;
--radius-md: 10px;
--radius-lg: 14px;
--transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
```

### Reglas de Color
- **NO uses hex, rgb, hsl.** Todos los colores DEBEN ser oklch.
- **NO uses los colores por defecto** del design system "Neutral Modern".
- **Todos los fondos, textos, bordes y acentos** deben usar las variables CSS de arriba.
- El **primary** es un indigo oklch(0.51 0.24 264) en claro / oklch(0.68 0.20 264) en oscuro.

---

## Requisitos Visuales

### Layout General

- **Fondo:** Color de fondo del tema (no gradiente, es una vista interna del dashboard)
- **Estructura:** Header + Toolbar + Tabla + Paginación
- **Padding:** 24px en desktop, 16px en mobile
- **Espaciado entre secciones:** 24px

### 1. Header

- **Título:** "Productos" — Fuente grande (~1.5rem), bold, color foreground
- **Breadcrumb:** "Inicio / Productos" — Texto pequeño (~0.75rem), color muted-foreground
- **Alineación:** Título a la izquierda, breadcrumb debajo

### 2. Toolbar (Barra de Herramientas)

Layout horizontal con:

#### A. Búsqueda (izquierda, ocupa más espacio)
- Input con icono Search (lupa) a la izquierda
- Placeholder: "Buscar por código o nombre..."
- Ancho: ~320px en desktop, 100% en mobile
- Estados: default, hover, focus (ring primario)

#### B. Botón "Crear Producto" (derecha)
- Icono Plus (+) a la izquierda del texto
- Texto: "Crear producto"
- Fondo: Color primario
- Texto: blanco
- Hover: brightness(1.1)

#### C. Botón "Importar Excel" (derecha, al lado del anterior)
- Icono Upload (flecha hacia arriba)
- Texto: "Importar"
- Variante: outline/borde (fondo transparente, borde gris)
- Hover: fondo sutil

En mobile: Los botones pueden ir en una segunda fila o como iconos compactos.

### 3. Tabla de Productos

Card contenedora con:
- **Header de tabla:** Fondo sutil (muted), texto en muted-foreground, uppercase, tracking-wider, font-medium
- **Filas:** Hover con fondo muted/50, borde sutil inferior
- **Bordes:** 1px border entre filas, redondeo en las esquinas de la card

#### Columnas (de izquierda a derecha):

| Columna | Contenido | Ancho |
|---------|-----------|-------|
| Código | Texto mono, font-medium | ~120px |
| Producto | Nombre + descripción truncada debajo | Flexible (máximo espacio) |
| Precio | "$1,250.00" — font-medium, alineado derecha | ~120px |
| Stock | Número + indicador de color | ~100px |
| Categoría | Badge/tag con color de categoría | ~140px |
| Estado | Badge "Activo" (verde) o "Inactivo" (gris) | ~100px |
| Acciones | Tres iconos: Eye (ver), Pencil (editar), Trash (eliminar) | ~120px |

#### Datos de ejemplo (6-8 filas):

1. **FIL-001** / Filtro de aceite Honda / $45.00 / Stock: 12 / Repuestos / Activo
2. **PST-001** / Pastillas de freno Brembo / $89.50 / Stock: 5 / Repuestos / Activo
3. **BUJ-001** / Bujía NGK Iridium / $12.30 / Stock: 48 / Repuestos / Activo
4. **ACE-001** / Aceite sintético 5W-30 Castrol / $25.00 / Stock: 2 / Lubricantes / Activo
5. **COR-001** / Correa de distribución Gates / $156.00 / Stock: 0 / Repuestos / Inactivo
6. **BAT-001** / Batería 12V 45Ah Bosch / $185.00 / Stock: 8 / Accesorios / Activo
7. **NEU-001** / Neumático Michelin 205/55R16 / $120.00 / Stock: 15 / Neumáticos / Activo
8. **LIM-001** / Líquido de frenos DOT 4 / $8.50 / Stock: 3 / Lubricantes / Activo

#### Estados visuales:

- **Stock bajo (≤5):** Texto en color warning (oklch amarillo/naranja) + icono de alerta
- **Stock crítico (0):** Texto en color destructive (rojo) + "Sin stock"
- **Stock normal:** Texto en color success (verde)
- **Inactivo:** Badge gris, toda la fila con opacidad reducida (0.6)

### 4. Paginación

Debajo de la tabla:
- Texto: "Mostrando 1-8 de 124 productos"
- Botones: « Anterior | 1 | 2 | 3 | ... | 16 | Siguiente »
- Botón activo: Fondo primario, texto blanco
- Botones inactivos: Fondo transparente, hover sutil
- Selector: "10 por página" (dropdown estilizado)

### 5. Acciones de fila (iconos)

- **Eye** (ver detalle): Color muted-foreground, hover: primario
- **Pencil** (editar): Color muted-foreground, hover: primario
- **Trash** (eliminar): Color muted-foreground, hover: destructive
- Tamaño: 16x16px
- Espaciado: 8px entre iconos

---

## Componentes Visuales Detallados

### Card Contenedora

```css
.table-card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  box-shadow: 0 1px 3px oklch(0 0 0 / 5%);
  overflow: hidden;
}
```

### Badges de Estado

- **Activo:** Fondo success al 10%, texto success, border success al 20%
- **Inactivo:** Fondo muted, texto muted-foreground
- **Stock bajo:** Fondo warning al 10%, texto warning

### Botones

- **Primary (Crear):** Fondo primario, texto blanco, hover brightness(1.1)
- **Outline (Importar):** Fondo transparente, borde border, hover fondo muted
- **Iconos de acción:** Sin fondo, hover fondo sutil

### Inputs

- Default: fondo sutil, borde gris
- Focus: ring-2 con primario al 20%, borde primario

---

## Responsive

| Breakpoint | Comportamiento |
|---|---|
| Mobile (< 768px) | Tabla con scroll horizontal, toolbar en columna (input arriba, botones debajo), paginación simplificada |
| Tablet (768-1023px) | Tabla con scroll horizontal si es necesario, toolbar en fila |
| Desktop (≥ 1024px) | Layout completo, tabla 100% ancho disponible |

En mobile, la tabla debe poder hacer scroll horizontal sin cortar el layout de la página.

---

## Iconos

Usar **SVG inline** para todos los iconos:
- Search (lupa)
- Plus (+)
- Upload (flecha arriba)
- Eye (ojo)
- Pencil (lápiz)
- Trash (tacho de basura)
- ChevronLeft / ChevronRight (paginación)
- AlertTriangle (stock bajo)

NO usar librerías de iconos (no Lucide, no FontAwesome).

---

## Estructura de Archivos del Output

El output debe ser **un solo archivo HTML** autocontenido:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Productos — Cococars</title>
  <style>
    /* Todos los estilos CSS van aquí */
    /* Variables oklch */
    /* Clases custom */
    /* Media queries */
    /* Animaciones @keyframes */
  </style>
</head>
<body data-theme="light">
  <!-- HTML semántico -->
  <script>
    /* JS mínimo solo para interacciones visuales básicas */
  </script>
</body>
</html>
```

---

## Restricciones Importantes

✅ **SÍ:**
- HTML5 semántico puro
- CSS puro en `<style>` tag
- Variables CSS custom properties
- Iconos inline SVG
- JavaScript mínimo
- oklch para TODOS los colores
- Responsive con media queries
- Datos de ejemplo realistas
- Estados hover/focus en todos los elementos interactivos

❌ **NO:**
- Tailwind CSS
- Bootstrap, Material UI, o cualquier framework CSS
- React, Vue, Angular, Svelte
- Validaciones de formulario con JS
- Submits reales o fetch/XHR
- Librerías externas (sin CDN de nada)
- Colores hex, rgb, hsl (usar oklch exclusivamente)
- Tablas sin scroll horizontal en mobile

---

## Checklist de Entrega

- [ ] HTML5 válido y semántico
- [ ] CSS puro en `<style>` (NO frameworks)
- [ ] Variables CSS oklch definidas para light y dark
- [ ] Header con título "Productos" y breadcrumb
- [ ] Toolbar con búsqueda, botón "Crear producto" y "Importar"
- [ ] Tabla con 6-8 filas de datos de ejemplo realistas
- [ ] Columnas: Código, Producto, Precio, Stock, Categoría, Estado, Acciones
- [ ] Badges de estado (Activo/Inactivo) con colores
- [ ] Indicadores de stock (normal/bajo/crítico) con colores
- [ ] Iconos de acciones (Eye, Pencil, Trash) por fila
- [ ] Paginación con números y botones anterior/siguiente
- [ ] Texto "Mostrando X-Y de Z productos"
- [ ] Estados hover en filas y botones
- [ ] Responsive: scroll horizontal en tablas mobile
- [ ] Toolbar se adapta en mobile
- [ ] NO frameworks CSS
- [ ] NO JavaScript de lógica de negocio

---

## Ejemplo de Calidad Esperada

El output debe ser comparable en calidad visual a:
- **Linear** — tablas limpias, estados claros
- **Vercel Dashboard** — simple, eficiente
- **Notion databases** — información densa pero legible

Evitar:
- Tablas de bootstrap de los 2010s
- Bordes gruesos y sombras exageradas
- Colores saturados y chillones
- Espaciado inconsistente

---

## Notas para el Desarrollador (Nosotros)

Después de recibir el HTML de Open Design, nosotros convertiremos:
- Las clases CSS custom → Clases de Tailwind CSS v4
- El `<style>` tag → `@apply` en Tailwind o clases utilitarias
- El JavaScript → React hooks y componentes
- Las variables CSS oklch → Variables del design system de Tailwind v4
- Las animaciones CSS → Animaciones de Tailwind
- La tabla estática → Componente React con datos dinámicos
- El drawer de detalle → Componente Drawer de shadcn/ui

Así que el HTML debe ser fácil de "mapear" a Tailwind:
- Usar nombres de clases descriptivos (`.table-card`, `.product-row`, `.action-btn`)
- Separar claramente estados (`.hover`, `.focus`, `.inactive`)
- Usar variables CSS para colores (fácil de reemplazar con theme tokens)
- Mantener la estructura semántica de la tabla (`<table>`, `<thead>`, `<tbody>`)
