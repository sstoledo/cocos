# Prompt para Open Design — Vista Registro (Interfaz Visual)

## Contexto

Diseña la **interfaz visual pura** de la página de registro para **"Cocos"**, un ERP de gestión empresarial para una empresa mecánica/automotriz.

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
--error: oklch(0.55 0.22 25);
--error-bg: oklch(0.55 0.22 25 / 0.08);
--success: oklch(0.65 0.20 150);
--success-bg: oklch(0.65 0.20 150 / 0.1);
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
--error-bg: oklch(0.55 0.22 25 / 0.15);
--success-bg: oklch(0.65 0.20 150 / 0.15);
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

---

## Requisitos Visuales

### Layout General

- **Fondo oscuro:** Gradiente oscuro sutil con formas geométricas/radiales difuminadas
- **Centrado:** Todo centrado vertical y horizontalmente
- **Card principal:** Glassmorphism (translúcido con `backdrop-blur`, opacidad ~95%)
- **Ancho:** `max-w-md` (448px) en móvil, centrada
- **Espaciado:** Padding generoso

### Elementos de la Card

#### 1. Header con Icono

- Círculo con gradiente (indigo/azul vibrante)
- Icono de usuario/plus (UserPlus) en blanco dentro del círculo
- Tamaño: 64x64px
- Sombra pronunciada + efecto sutil de pulse/glow

#### 2. Título

- Texto: **"Crear cuenta"**
- Fuente: Grande, bold, tracking-tight
- Tamaño: ~2rem (responsive con clamp)
- Color: Blanco en dark / oscuro en light
- Alineación: Centrado

#### 3. Subtítulo

- Texto: **"Completá tus datos para empezar a usar Cocos"**
- Color: Gris medio/muted
- Alineación: Centrado
- Tamaño: ~1rem

#### 4. Campos del Formulario

**Nombre completo:**
- Label: "Nombre completo"
- Input con icono User a la izquierda
- Placeholder: "Juan Pérez"
- Estados: default, hover, focus, error

**Email:**
- Label: "Correo electrónico"
- Input con icono Mail a la izquierda
- Placeholder: "tu@ejemplo.com"
- Estados: default, hover, focus, error

**Contraseña:**
- Label: "Contraseña"
- Input con icono Lock a la izquierda
- Botón toggle a la derecha (Eye/EyeOff)
- Placeholder: "••••••••"
- Indicador de fortaleza (barra visual debajo del input): débil/medio/fuerte
- Estados: default, hover, focus, error

**Confirmar contraseña:**
- Label: "Confirmar contraseña"
- Input con icono Lock a la izquierda
- Placeholder: "••••••••"
- Estados: default, hover, focus, error

#### 5. Botón Submit

- Texto: **"Crear cuenta"** (o **"Creando cuenta..."** cuando está cargando)
- Ancho completo
- Altura: ~44px
- Fondo: Color primario (indigo)
- Hover: brillo aumentado + scale(1.02)
- Active: scale(0.98)
- Loading: spinner + texto

#### 6. Link de Login

- Texto: "¿Ya tenés cuenta? Iniciar sesión"
- "Iniciar sesión" en color primario con hover:underline
- Alineación: Centrado
- Tamaño: ~0.875rem

#### 7. Divider opcional (entre form y botón)

- Línea horizontal con texto "o registrate con"
- Dos botones secundarios: "Google" y "Microsoft" (solo estructura visual)

#### 8. Toggle de Tema

- Botón flotante arriba a la derecha
- Icono sol/luna (SVG inline)

---

## Sistema de Diseño (CSS puro)

### Glassmorphism (Card Principal)

```css
.register-card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  backdrop-filter: blur(20px) saturate(1.2);
  box-shadow: 0 20px 50px -10px oklch(0 0 0 / 30%);
}
```

### Inputs

- Default: `bg-input border-border`
- Hover: `border-[oklch(0.6_0.01_265)]`
- Focus: `border-primary bg-card ring-[3px] ring-primary/15`
- Error: `border-error bg-error-bg`
- Success: `border-success bg-success-bg`

### Indicador de Fortaleza de Contraseña

- **Débil:** Rojo (oklch(0.55 0.22 25)) — 1 de 4 barras
- **Medio:** Amarillo/Naranja (oklch(0.7 0.15 80)) — 2-3 de 4 barras
- **Fuerte:** Verde (oklch(0.65 0.20 150)) — 4 de 4 barras
- Barra horizontal segmentada en 4 partes

### Botones Sociales (opcional)

- Fondo: `bg-card` o `bg-secondary`
- Borde: `border-border`
- Iconos: SVG inline de Google y Microsoft
- Hover: `bg-muted`

---

## Animaciones

- **Card enter:** fade-in + slide-up al cargar (0.7s)
- **Icono pulse:** sombra pulsante (3s loop)
- **Error shake:** shake horizontal al aparecer (0.4s)
- **Spinner:** rotación continua
- **Barra de fortaleza:** transición suave al cambiar

---

## Responsive

| Breakpoint | Comportamiento |
|---|---|
| Mobile (< 480px) | Card con margen mx-4, padding reducido |
| Desktop (≥ 480px) | max-w-md centrada, padding normal |

---

## Restricciones

✅ **SÍ:**
- HTML5 semántico puro
- CSS puro en `<style>` tag
- Variables CSS oklch
- Iconos SVG inline
- JS mínimo (solo toggles visuales)

❌ **NO:**
- Tailwind, Bootstrap, frameworks CSS
- React, Vue, Angular
- Validaciones JS de formulario
- Submits reales
- Colores hex, rgb, hsl

---

## Checklist de Entrega

- [ ] HTML5 válido y semántico
- [ ] CSS puro en `<style>`
- [ ] Variables CSS oklch (light + dark)
- [ ] Card glassmorphism
- [ ] Icono UserPlus con gradiente + animación pulse
- [ ] Campo Nombre con icono User
- [ ] Campo Email con icono Mail
- [ ] Campo Password con icono Lock + toggle Eye/EyeOff + indicador de fortaleza
- [ ] Campo Confirmar Password con icono Lock
- [ ] Estados visuales: default, hover, focus, error, success
- [ ] Botón "Crear cuenta" con efectos hover/active/loading
- [ ] Link "Iniciar sesión"
- [ ] Divider "o registrate con" + botones Google/Microsoft (opcional)
- [ ] Toggle de tema
- [ ] Animaciones: card-enter, icon-pulse, error-shake, spinner
- [ ] Responsive
- [ ] NO validaciones JS
- [ ] NO submit real
- [ ] Todos los colores en oklch

---

## Notas para el Desarrollador

Después de recibir el HTML, convertiremos:
- Clases CSS custom → Clases de Tailwind CSS v4
- `<style>` tag → Utilidades de Tailwind
- JS toggles → React hooks (useState, useForm, useAuth)
- Variables CSS oklch → Theme tokens de Tailwind v4
- Animaciones CSS → Animaciones de Tailwind o Framer Motion
