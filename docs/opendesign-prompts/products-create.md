# Prompt para Open Design — Vista Crear Producto (Interfaz Visual)

## Contexto

Diseña la **interfaz visual pura** del formulario de creación de productos para **"Cocos"**, un ERP de gestión empresarial para una empresa mecánica/automotriz.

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

- **Fondo:** Color de fondo del tema (vista interna del dashboard)
- **Estructura:** Header + Card con formulario
- **Padding:** 24px en desktop, 16px en mobile
- **Ancho máximo:** ~900px centrado (no ocupar todo el ancho en desktop)

### 1. Header

- **Breadcrumb:** "Inicio / Productos / Crear producto" — Texto pequeño (~0.75rem), color muted-foreground
- **Título:** "Crear producto" — Fuente grande (~1.5rem), bold, color foreground
- **Subtítulo:** "Completa los datos del nuevo producto" — Texto small, muted-foreground
- **Icono:** Package o PlusCircle en un círculo con fondo primary/10

### 2. Card del Formulario

Card contenedora con:
- Fondo: var(--card)
- Borde: 1px solid var(--border)
- Border-radius: var(--radius-lg)
- Padding: 24px-32px
- Sombra sutil

### 3. Campos del Formulario (en orden)

Layout: **2 columnas en desktop** (grid de 2), **1 columna en mobile**

#### Fila 1 (2 columnas):

**A. Código del producto** (izquierda)
- Label: "Código" + asterisco rojo (requerido)
- Input tipo text
- Placeholder: "Ej: FIL-001"
- Icono: Tag o Hash a la izquierda del input
- Help text: "Código único del producto"

**B. Nombre del producto** (derecha)
- Label: "Nombre" + asterisco rojo
- Input tipo text
- Placeholder: "Ej: Filtro de aceite Honda"
- Icono: Type a la izquierda

#### Fila 2 (2 columnas):

**C. Precio de venta** (izquierda)
- Label: "Precio de venta" + asterisco rojo
- Input tipo number
- Placeholder: "0.00"
- Prefijo: "$" al inicio del input
- Icono: DollarSign
- Validación visual: > 0

**D. Stock inicial** (derecha)
- Label: "Stock inicial"
- Input tipo number
- Placeholder: "0"
- Icono: Package
- Opcional (sin asterisco)

#### Fila 3 (1 columna - full width):

**E. Descripción**
- Label: "Descripción"
- Textarea (3-4 filas)
- Placeholder: "Descripción detallada del producto..."
- Opcional
- Contador: "0 / 500" caracteres (en esquina inferior derecha)

#### Fila 4 (2 columnas):

**F. Categoría** (izquierda)
- Label: "Categoría" + asterisco rojo
- Select dropdown
- Placeholder: "Seleccionar categoría"
- Opciones de ejemplo: Repuestos, Lubricantes, Accesorios, Neumáticos, Eléctrico, Frenos, Suspensión, Motor
- Icono: Folder o Tag

**G. Proveedor** (derecha)
- Label: "Proveedor" + asterisco rojo
- Select dropdown
- Placeholder: "Seleccionar proveedor"
- Opciones de ejemplo: Bosch, Castrol, Brembo, NGK, Michelin, Gates
- Icono: Truck

#### Fila 5 (2 columnas):

**H. Presentación** (izquierda)
- Label: "Presentación" + asterisco rojo
- Select dropdown
- Placeholder: "Seleccionar presentación"
- Opciones de ejemplo: Unidad, Caja x6, Bidón 4L, Par, Kit
- Icono: Box

**I. Estado** (derecha)
- Label: "Estado"
- Toggle switch (ON/OFF)
- Texto: "Activo" cuando está ON, "Inactivo" cuando OFF
- Por defecto: ON (Activo)
- Icono: Power

#### Fila 6 (1 columna - full width):

**J. Imagen del producto**
- Label: "Imagen del producto"
- Área de drag & drop:
  - Borde dashed (2px dashed var(--border))
  - Fondo sutil (muted/30)
  - Icono grande: Image o UploadCloud (48px, color muted-foreground)
  - Texto: "Arrastra una imagen aquí o haz clic para seleccionar"
  - Subtexto: "JPG, PNG, WEBP. Máximo 10MB"
  - Hover: borde primario, fondo primary/5
- Preview: Si hay imagen seleccionada, mostrar thumbnail con botón X para eliminar
- Opcional

### 4. Botones de Acción (al final del formulario)

Layout horizontal alineado a la derecha, con gap de 12px:

**A. Botón "Cancelar"** (izquierda)
- Variante: outline/borde
- Texto: "Cancelar"
- Icono: X
- Hover: fondo sutil

**B. Botón "Crear producto"** (derecha)
- Variante: primary (fondo primario, texto blanco)
- Texto: "Crear producto"
- Icono: Check o Plus (a la izquierda)
- Hover: brightness(1.1)
- Loading state: spinner + "Creando..."

---

## Estados de Inputs

### Default
- Fondo: var(--card) o sutil
- Borde: 1px solid var(--border)
- Texto: var(--foreground)

### Hover
- Borde: un poco más visible

### Focus
- Ring: 2px con var(--ring) al 20%
- Borde: var(--ring)
- Fondo: var(--card)

### Error
- Borde: var(--error)
- Fondo: var(--error) al 5%
- Texto de error debajo del input: "Este campo es requerido" (color var(--error), texto small)
- Icono de error (AlertCircle) a la derecha del input

### Disabled
- Opacidad: 0.5
- Cursor: not-allowed

---

## Componentes Visuales Detallados

### Labels
- Font-size: 0.875rem (14px)
- Font-weight: 500 (medium)
- Color: var(--foreground)
- Margin-bottom: 6px
- Asterisco requerido: color var(--error)

### Inputs
- Height: 40-44px
- Padding: 10px 12px (o 10px 12px 10px 40px si tiene icono)
- Border-radius: var(--radius-md)
- Font-size: 0.9375rem

### Textarea
- Min-height: 100px
- Resize: vertical
- Padding: 12px
- Border-radius: var(--radius-md)

### Select
- Mismo estilo que input
- Flecha dropdown a la derecha ( ChevronDown )

### Toggle Switch
- Width: 44px, Height: 24px
- Track: muted cuando OFF, primary cuando ON
- Thumb: blanco, 20px diámetro, centrado
- Transición suave

### Drag & Drop Area
- Min-height: 160px
- Border: 2px dashed var(--border)
- Border-radius: var(--radius-lg)
- Centered content (flex, column, center)
- Hover: border-color primary, bg primary/5

---

## Responsive

| Breakpoint | Comportamiento |
|---|---|
| Mobile (< 768px) | Formulario en 1 columna, inputs 100% ancho, botones apilados (Cancelar arriba, Crear abajo) |
| Tablet (768-1023px) | Formulario en 1-2 columnas mixto |
| Desktop (≥ 1024px) | Formulario en 2 columnas, card centrada con max-width 900px |

---

## Iconos

Usar **SVG inline** para todos los iconos:
- Package (para el header)
- Tag o Hash (código)
- Type (nombre)
- DollarSign (precio)
- Package (stock)
- Folder o Tag (categoría)
- Truck (proveedor)
- Box (presentación)
- Power (estado)
- Image o UploadCloud (imagen)
- X (cancelar)
- Check o Plus (crear)
- ChevronDown (select)
- AlertCircle (error)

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
  <title>Crear Producto — Cococars</title>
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
    /* Toggle switch, drag & drop visual, contador de caracteres */
  </script>
</body>
</html>
```

---

## Restricciones Importantes

✅ **SÍ:**
- HTML5 semántico puro (`<form>`, `<input>`, `<select>`, `<textarea>`, `<label>`)
- CSS puro en `<style>` tag
- Variables CSS custom properties
- Iconos inline SVG
- JavaScript mínimo (solo toggles visuales, contador de chars)
- oklch para TODOS los colores
- Glassmorphism con backdrop-filter (solo si es apropiado)
- Animaciones CSS
- Responsive con media queries
- Estados hover/focus en todos los elementos interactivos
- Formulario con layout de 2 columnas en desktop
- Drag & drop visual para imagen
- Toggle switch para estado activo/inactivo
- Contador de caracteres en textarea

❌ **NO:**
- Tailwind CSS
- Bootstrap, Material UI, o cualquier framework CSS
- React, Vue, Angular, Svelte
- Validaciones de formulario con JS (solo estados visuales)
- Submits reales o fetch/XHR
- Librerías externas (sin CDN de nada)
- `tailwind.config.js`
- Colores hex, rgb, hsl (usar oklch exclusivamente)
- Formulario de una sola columna en desktop

---

## Checklist de Entrega

- [ ] HTML5 válido y semántico
- [ ] CSS puro en `<style>` (NO frameworks)
- [ ] Variables CSS oklch definidas para light y dark
- [ ] Header con breadcrumb "Inicio / Productos / Crear producto"
- [ ] Card contenedora del formulario
- [ ] Campo "Código" (requerido) con icono
- [ ] Campo "Nombre" (requerido) con icono
- [ ] Campo "Precio de venta" (requerido) con prefijo $
- [ ] Campo "Stock inicial" (opcional)
- [ ] Textarea "Descripción" con contador de caracteres
- [ ] Select "Categoría" (requerido) con opciones
- [ ] Select "Proveedor" (requerido) con opciones
- [ ] Select "Presentación" (requerido) con opciones
- [ ] Toggle "Estado" (Activo/Inactivo)
- [ ] Área de drag & drop para imagen
- [ ] Estados de input: default, hover, focus, error
- [ ] Botón "Cancelar" (outline)
- [ ] Botón "Crear producto" (primary)
- [ ] Layout de 2 columnas en desktop
- [ ] Layout de 1 columna en mobile
- [ ] Botones apilados en mobile
- [ ] NO validaciones JS
- [ ] NO submit real
- [ ] Todos los colores en oklch

---

## Ejemplo de Calidad Esperada

El output debe ser comparable en calidad visual a:
- **Vercel** — formularios limpios, inputs elegantes
- **Linear** — espaciado perfecto, estados claros
- **Notion settings** — simple, enfocado, sin distracciones

Evitar:
- Formularios de bootstrap de los 2010s
- Bordes gruesos y sombras exageradas
- Labels e inputs pegados sin espacio
- Selects nativos sin estilizar
- Botones de diferentes alturas

---

## Notas para el Desarrollador (Nosotros)

Después de recibir el HTML de Open Design, nosotros convertiremos:
- Las clases CSS custom → Clases de Tailwind CSS v4
- El `<style>` tag → `@apply` en Tailwind o clases utilitarias
- El JavaScript → React hooks (useState, useForm de react-hook-form)
- Las variables CSS oklch → Variables del design system de Tailwind v4
- Las animaciones CSS → Animaciones de Tailwind o Framer Motion
- El formulario estático → Formulario controlado con validación Zod
- Los selects → Componentes Select de shadcn/ui
- El toggle → Componente Switch de shadcn/ui
- El drag & drop → react-dropzone o similar
- Los iconos SVG → Lucide React

Así que el HTML debe ser fácil de "mapear" a Tailwind:
- Usar nombres de clases descriptivos (`.form-group`, `.form-input`, `.form-label`)
- Separar claramente estados (`.error`, `.focus`, `.disabled`)
- Usar variables CSS para colores (fácil de reemplazar con theme tokens)
- Mantener la estructura semántica del formulario
