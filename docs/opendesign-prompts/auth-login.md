# Prompt para Open Design — Vista Login (Interfaz Visual)

## Contexto

Diseña la **interfaz visual pura** de la página de login para **"Cocos"**, un ERP de gestión empresarial para una empresa mecánica/automotriz.

**Stack del proyecto final:** React 19 + Tailwind CSS v4 + Vite + TypeScript  
**Entregable esperado:** HTML5 completo y autocontenido con CSS puro en `<style>` tag. NO usar Tailwind CSS. NO usar frameworks.

---

## IMPORTANTE: Selección en Open Design

Al usar Open Design, seleccioná:
- **Skill:** Prototype / Dashboard (según lo que ofrezca)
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
--error-bg: oklch(0.55 0.22 25 / 0.08);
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
--error-bg: oklch(0.55 0.22 25 / 0.15);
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
- Los **fondos oscuros** usan gradientes radiales con oklch para crear profundidad.

---

## Requisitos Visuales

### Layout General

- **Fondo oscuro:** Gradiente oscuro sutil con formas geométricas/radiales difuminadas (no solo un color sólido)
- **Centrado:** Todo centrado vertical y horizontalmente
- **Card principal:** Glassmorphism (translúcido con `backdrop-blur`, opacidad ~95%)
- **Ancho máximo:** ~420px en móvil, centrada con márgenes
- **Espaciado:** Padding generoso

### Elementos de la Card

#### 1. Header con Icono

- Círculo con gradiente (indigo/azul vibrante)
- Icono de candado (Lock) en blanco dentro del círculo
- Tamaño: 64x64px
- Sombra pronunciada + efecto sutil de pulse/glow

#### 2. Título

- Texto: **"Bienvenido de nuevo"**
- Fuente: Grande, bold, tracking-tight
- Tamaño: ~2rem (responsive con clamp)
- Color: Blanco en modo oscuro / oscuro en modo claro
- Alineación: Centrado

#### 3. Subtítulo

- Texto: **"Ingresa tus credenciales para acceder a tu dashboard"**
- Color: Gris medio/muted
- Alineación: Centrado
- Tamaño: ~1rem

#### 4. Campo Email

- Label: "Correo electrónico"
- Input con icono Mail a la izquierda (absolute positioning)
- Placeholder: `tu@ejemplo.com`
- Estados: default, hover, focus (ring de foco con color primario), error (borde rojo)
- **NO incluir validaciones JS** — solo la estructura visual del error (clase `.error` en CSS)

#### 5. Campo Contraseña

- Label: "Contraseña"
- Input con icono Lock a la izquierda
- Botón toggle a la derecha (Eye/EyeOff) — **solo estructura visual**, el JS de toggle lo agregamos nosotros después
- Placeholder: `••••••••`
- Estados: default, hover, focus, error

#### 6. Botón Submit

- Texto: **"Iniciar sesión"**
- Ancho completo
- Altura: ~44px
- Fondo: Color primario (indigo)
- Texto: blanco, font-medium
- Hover: brillo aumentado + scale(1.02)
- Active: scale(0.98)
- Loading state: spinner + texto "Iniciando sesión..."
- **NO incluir el JS del loading** — solo las clases CSS para cada estado

#### 7. Link de Registro

- Texto: "¿No tenés cuenta? Registrate"
- "Registrate" en color primario con hover:underline
- Alineación: Centrado
- Tamaño: ~0.875rem

#### 8. Toggle de Tema (Opcional pero deseable)

- Botón flotante arriba a la derecha
- Icono sol/luna (SVG inline)
- **NO incluir el JS del toggle** — solo la estructura visual

---

## Sistema de Colores (Variables CSS con oklch)

Usar **obligatoriamente** el espacio de color oklch para TODOS los colores:

```css
:root {
  --background: oklch(0.979 0.004 75);
  --foreground: oklch(0.11 0.006 265);
  --card: oklch(1 0 0);
  --primary: oklch(0.51 0.24 264);
  --primary-foreground: oklch(0.99 0 0);
  --secondary: oklch(0.935 0.006 75);
  --muted: oklch(0.935 0.006 75);
  --muted-foreground: oklch(0.52 0.013 265);
  --border: oklch(0.875 0.006 75);
  --ring: oklch(0.51 0.24 264);
  --error: oklch(0.55 0.22 25);
  --error-bg: oklch(0.55 0.22 25 / 0.08);
  --font-sans: 'Inter', system-ui, sans-serif;
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
  --transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

[data-theme="dark"] {
  --background: oklch(0.092 0.006 265);
  --foreground: oklch(0.94 0.004 265);
  --card: oklch(0.135 0.007 265);
  --primary: oklch(0.68 0.20 264);
  --primary-foreground: oklch(0.11 0.006 265);
  --secondary: oklch(0.18 0.008 265);
  --muted: oklch(0.18 0.008 265);
  --muted-foreground: oklch(0.60 0.01 265);
  --border: oklch(1 0 0 / 10%);
  --ring: oklch(0.68 0.20 264);
  --error-bg: oklch(0.55 0.22 25 / 0.15);
}
```

**IMPORTANTE:** Todos los colores deben usar oklch, no hex, no rgb, no hsl.

---

## Efectos y Estilos

### Glassmorphism (Card Principal)

```css
.login-card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  backdrop-filter: blur(20px) saturate(1.2);
  box-shadow: 0 20px 50px -10px oklch(0 0 0 / 30%);
}
```

### Inputs

- Default: fondo sutil (50% opacidad), borde gris
- Hover: borde más visible
- Focus: ring-3 con color primario al 15% opacidad, fondo al 100%
- Error: borde rojo, fondo rojo al 8%
- Transición: 0.3s cubic-bezier

### Botón

- Default: color primario sólido
- Hover: brightness(1.1), scale(1.02)
- Active: scale(0.98)
- Loading: opacidad reducida, spinner animado

### Animaciones

- **Card enter:** fade-in + slide-up al cargar (0.7s, easing suave)
- **Lock icon:** pulse sutil de sombra (3s loop)
- **Error:** shake horizontal al aparecer (0.4s)
- **Spinner:** rotación continua

---

## Responsive

| Breakpoint | Comportamiento |
|---|---|
| Mobile (< 480px) | Card con márgenes reducidos, padding reducido |
| Tablet (480-1023px) | Card centrada con max-width |
| Desktop (≥ 1024px) | Opcional: split layout con ilustración/hero a la izquierda, formulario a la derecha |

---

## Split Layout (Desktop)

En desktop (≥ 1024px), opcionalmente mostrar:
- **Izquierda:** Ilustración o mensaje de marca ("Gestión inteligente para tu taller" + descripción)
- **Derecha:** La card de login

En mobile/tablet: solo la card centrada (la ilustración se oculta).

---

## Iconos

Usar **SVG inline** para todos los iconos:
- Lock (candado)
- Mail (sobre)
- Eye / EyeOff (ojo)
- Sun / Moon (tema)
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
  <title>Iniciar sesión — Cococars</title>
  <style>
    /* Todos los estilos CSS van aquí */
    /* Variables oklch */
    /* Clases custom */
    /* Media queries */
    /* Animaciones @keyframes */
  </style>
</head>
<body data-theme="dark">
  <!-- HTML semántico -->
  <script>
    /* JS mínimo solo para interacciones visuales básicas */
    /* Theme toggle, password toggle */
    /* NO validaciones de formulario, NO submits */
  </script>
</body>
</html>
```

---

## Restricciones Importantes

✅ **SÍ:**
- HTML5 semántico puro (`<form>`, `<input>`, `<button>`, `<label>`)
- CSS puro en `<style>` tag
- Variables CSS custom properties
- Iconos inline SVG
- JavaScript mínimo (solo toggles visuales)
- oklch para TODOS los colores
- Glassmorphism con backdrop-filter
- Animaciones CSS
- Responsive con media queries

❌ **NO:**
- Tailwind CSS
- Bootstrap, Material UI, o cualquier framework CSS
- React, Vue, Angular, Svelte
- Validaciones de formulario con JS
- Submits reales o fetch/XHR
- Librerías externas (sin CDN de nada)
- `tailwind.config.js`
- Colores hex, rgb, hsl (usar oklch exclusivamente)

---

## Checklist de Entrega

- [ ] HTML5 válido y semántico
- [ ] CSS puro en `<style>` (NO frameworks)
- [ ] Variables CSS oklch definidas
- [ ] Modo oscuro funcional (atributo `data-theme`)
- [ ] Card glassmorphism con backdrop-filter
- [ ] Icono de candado con gradiente + animación pulse
- [ ] Campo email con icono Mail
- [ ] Campo password con icono Lock + toggle Eye/EyeOff
- [ ] Estados visuales: default, hover, focus, error
- [ ] Botón "Iniciar sesión" con efectos hover/active/loading
- [ ] Link "Registrate" estilizado
- [ ] Toggle de tema (sol/luna) — estructura visual
- [ ] Animaciones: card-enter, lock-pulse, error-shake, spinner
- [ ] Responsive (mobile-first, split layout opcional en desktop)
- [ ] Split layout con ilustración/hero en desktop (opcional pero deseable)
- [ ] NO validaciones JS de formulario
- [ ] NO submit real
- [ ] NO frameworks CSS
- [ ] Todos los colores en oklch

---

## Ejemplo de Calidad Esperada

El output debe ser comparable en calidad visual a:
- **Vercel** — limpio, oscuro, centrado
- **Linear** — glassmorphism, elegante
- **Notion** — simple, sin distracciones

Evitar:
- Login corporativo aburrido de los 2010s
- Bordes gruesos y sombras feas
- Colores saturados y chillones
- Diseño genérico de bootstrap

---

## Notas para el Desarrollador (Nosotros)

Después de recibir el HTML de Open Design, nosotros convertiremos:
- Las clases CSS custom → Clases de Tailwind CSS v4
- El `<style>` tag → `@apply` en Tailwind o clases utilitarias
- El JavaScript → React hooks (useState, useForm, useAuth)
- Las variables CSS oklch → Variables del design system de Tailwind v4
- Las animaciones CSS → Animaciones de Tailwind o Framer Motion

Así que el HTML debe ser fácil de "mapear" a Tailwind:
- Usar nombres de clases descriptivos (`.login-card`, `.form-input`, `.submit-btn`)
- Separar claramente estados (`.error`, `.loading`, `.focus`)
- Usar variables CSS para colores (fácil de reemplazar con theme tokens)
