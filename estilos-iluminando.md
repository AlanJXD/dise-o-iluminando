# Sistema de Diseño - Iluminando
## Landing Page Dark con Efectos Neón Profesional

---

## 🎨 Paleta de Colores

### Colores de Fondo (Dark Theme)
```css
:root {
  /* Fondos principales */
  --color-bg-primary: #08090a;       /* Fondo principal más oscuro */
  --color-bg-secondary: #1c1c1f;     /* Fondo secciones */
  --color-bg-tertiary: #232326;      /* Fondo cards */
  --color-bg-quaternary: #28282c;    /* Fondo elementos elevados */
  --color-bg-marketing: #010102;     /* Fondo hero section */
  --color-bg-translucent: rgba(255, 255, 255, 0.05); /* Overlays sutiles */
}
```

### Colores Neón - Amarillo/Dorado
```css
:root {
  /* Amarillo/Dorado - Color principal de marca */
  --color-neon-gold: #FFD700;        /* Oro brillante */
  --color-neon-amber: #FDB714;       /* Ámbar neón */
  --color-neon-yellow: #FFED4E;      /* Amarillo neón */
  --color-gold-dark: #B8860B;        /* Oro oscuro para variaciones */

  /* Blanco brillante */
  --color-neon-white: #FFFFFF;       /* Blanco puro */
  --color-white-soft: #F7F8F8;       /* Blanco suave */
  --color-white-dimmed: #D0D6E0;     /* Blanco atenuado */

  /* Acentos complementarios */
  --color-accent-primary: #FFD700;   /* Acento principal (oro) */
  --color-accent-secondary: #FFFFFF; /* Acento secundario (blanco) */
}
```

### Colores de Texto
```css
:root {
  --color-text-primary: #f7f8f8;     /* Texto principal */
  --color-text-secondary: #d0d6e0;   /* Texto secundario */
  --color-text-tertiary: #8a8f98;    /* Texto terciario */
  --color-text-quaternary: #62666d;  /* Texto deshabilitado */
  --color-text-neon: #FFD700;        /* Texto con efecto neón */
}
```

### Colores de Bordes
```css
:root {
  --color-border-primary: #23252a;
  --color-border-secondary: #34343a;
  --color-border-tertiary: #3e3e44;
  --color-border-translucent: rgba(255, 255, 255, 0.05);
  --color-border-neon: rgba(255, 215, 0, 0.5); /* Borde con efecto neón */
}
```

---

## ✨ Efectos Neón y Glow

### Efectos de Resplandor (Glow)
```css
:root {
  /* Glow Amarillo/Dorado */
  --glow-gold-soft: 0 0 10px rgba(255, 215, 0, 0.3),
                    0 0 20px rgba(255, 215, 0, 0.2),
                    0 0 30px rgba(255, 215, 0, 0.1);

  --glow-gold-medium: 0 0 10px rgba(255, 215, 0, 0.5),
                      0 0 20px rgba(255, 215, 0, 0.4),
                      0 0 40px rgba(255, 215, 0, 0.3),
                      0 0 60px rgba(255, 215, 0, 0.2);

  --glow-gold-strong: 0 0 10px rgba(255, 215, 0, 0.8),
                      0 0 20px rgba(255, 215, 0, 0.6),
                      0 0 40px rgba(255, 215, 0, 0.4),
                      0 0 80px rgba(255, 215, 0, 0.3),
                      0 0 120px rgba(255, 215, 0, 0.2);

  /* Glow Blanco */
  --glow-white-soft: 0 0 10px rgba(255, 255, 255, 0.3),
                     0 0 20px rgba(255, 255, 255, 0.2);

  --glow-white-medium: 0 0 10px rgba(255, 255, 255, 0.5),
                       0 0 20px rgba(255, 255, 255, 0.3),
                       0 0 40px rgba(255, 255, 255, 0.2);

  /* Text Glow */
  --text-glow-gold: 0 0 10px rgba(255, 215, 0, 0.8),
                    0 0 20px rgba(255, 215, 0, 0.6),
                    0 0 30px rgba(255, 215, 0, 0.4);

  --text-glow-white: 0 0 10px rgba(255, 255, 255, 0.8),
                     0 0 20px rgba(255, 255, 255, 0.5);
}
```

### Sombras Estándar
```css
:root {
  --shadow-low: 0px 2px 4px rgba(0, 0, 0, 0.1);
  --shadow-medium: 0px 4px 24px rgba(0, 0, 0, 0.2);
  --shadow-high: 0px 7px 32px rgba(0, 0, 0, 0.35);
  --shadow-stack-low: 0px 8px 2px 0px transparent,
                      0px 5px 2px 0px rgba(0, 0, 0, 0.01),
                      0px 3px 2px 0px rgba(0, 0, 0, 0.04),
                      0px 1px 1px 0px rgba(0, 0, 0, 0.07),
                      0px 0px 1px 0px rgba(0, 0, 0, 0.08);
}
```

---

## 🔤 Tipografía

### Familias de Fuentes
```css
:root {
  --font-regular: 'Inter Variable', 'SF Pro Display', -apple-system,
                  BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
                  'Ubuntu', 'Cantarell', 'Open Sans', 'Helvetica Neue',
                  sans-serif;
  --font-display: 'Inter Variable', -apple-system, BlinkMacSystemFont,
                  'Segoe UI', sans-serif;
  --font-mono: 'Berkeley Mono', ui-monospace, 'SF Mono', 'Menlo',
               monospace;
}
```

### Pesos de Fuente
```css
:root {
  --font-weight-light: 300;
  --font-weight-normal: 400;
  --font-weight-medium: 510;
  --font-weight-semibold: 590;
  --font-weight-bold: 680;
}
```

### Escala Tipográfica
```css
/* Headings */
.heading-xl {
  font-size: 4.5rem;        /* 72px */
  line-height: 1.1;
  font-weight: var(--font-weight-bold);
  letter-spacing: -0.02em;
}

.heading-lg {
  font-size: 3.5rem;        /* 56px */
  line-height: 1.15;
  font-weight: var(--font-weight-bold);
  letter-spacing: -0.01em;
}

.heading-md {
  font-size: 2.5rem;        /* 40px */
  line-height: 1.2;
  font-weight: var(--font-weight-semibold);
  letter-spacing: -0.01em;
}

.heading-sm {
  font-size: 2rem;          /* 32px */
  line-height: 1.3;
  font-weight: var(--font-weight-semibold);
}

.heading-xs {
  font-size: 1.5rem;        /* 24px */
  line-height: 1.4;
  font-weight: var(--font-weight-semibold);
}

/* Body Text */
.body-lg {
  font-size: 1.25rem;       /* 20px */
  line-height: 1.6;
  font-weight: var(--font-weight-normal);
}

.body-md {
  font-size: 1rem;          /* 16px */
  line-height: 1.5;
  font-weight: var(--font-weight-normal);
}

.body-sm {
  font-size: 0.875rem;      /* 14px */
  line-height: 1.5;
  font-weight: var(--font-weight-normal);
}

.body-xs {
  font-size: 0.75rem;       /* 12px */
  line-height: 1.5;
  font-weight: var(--font-weight-normal);
}

/* Labels y Captions */
.label {
  font-size: 0.875rem;      /* 14px */
  font-weight: var(--font-weight-medium);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.caption {
  font-size: 0.75rem;       /* 12px */
  line-height: 1.4;
  color: var(--color-text-tertiary);
}
```

---

## 📐 Sistema de Espaciado

### Espacios Base
```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;
  --space-24: 96px;
  --space-32: 128px;
}
```

### Radios de Borde
```css
:root {
  --radius-4: 4px;
  --radius-6: 6px;
  --radius-8: 8px;
  --radius-12: 12px;
  --radius-16: 16px;
  --radius-24: 24px;
  --radius-32: 32px;
  --radius-rounded: 9999px;
  --radius-circle: 50%;
}
```

### Tamaños de Contenedor
```css
:root {
  --page-max-width: 1024px;
  --page-padding-inline: 24px;
  --page-padding-block: 64px;
  --header-height: 64px;
  --prose-max-width: 624px;
}
```

---

## 🧩 Componentes

### 1. Navbar (Header)
```css
.navbar {
  position: fixed;
  top: 0;
  width: 100%;
  height: var(--header-height);
  background: rgba(11, 11, 11, 0.8);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--color-border-translucent);
  z-index: 100;
  padding: 0 var(--page-padding-inline);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.navbar-logo {
  color: var(--color-neon-gold);
  font-size: 1.5rem;
  font-weight: var(--font-weight-bold);
  text-shadow: var(--text-glow-gold);
}

.navbar-links {
  display: flex;
  gap: var(--space-8);
}

.navbar-link {
  color: var(--color-text-secondary);
  font-size: 0.875rem;
  font-weight: var(--font-weight-medium);
  text-decoration: none;
  transition: all 0.25s ease;
}

.navbar-link:hover {
  color: var(--color-neon-gold);
  text-shadow: var(--text-glow-gold);
}
```

### 2. Botones
```css
/* Botón Primary (Neón Dorado) */
.btn-primary {
  padding: 12px 24px;
  background: var(--color-neon-gold);
  color: #000000;
  font-weight: var(--font-weight-semibold);
  border: none;
  border-radius: var(--radius-8);
  cursor: pointer;
  transition: all 0.25s ease;
  box-shadow: var(--glow-gold-soft);
}

.btn-primary:hover {
  background: var(--color-neon-yellow);
  box-shadow: var(--glow-gold-medium);
  transform: translateY(-1px);
}

/* Botón Secondary (Outline) */
.btn-secondary {
  padding: 12px 24px;
  background: transparent;
  color: var(--color-text-primary);
  font-weight: var(--font-weight-medium);
  border: 1px solid var(--color-border-neon);
  border-radius: var(--radius-8);
  cursor: pointer;
  transition: all 0.25s ease;
}

.btn-secondary:hover {
  border-color: var(--color-neon-gold);
  color: var(--color-neon-gold);
  box-shadow: var(--glow-gold-soft);
}

/* Botón Ghost */
.btn-ghost {
  padding: 12px 24px;
  background: var(--color-bg-translucent);
  color: var(--color-text-primary);
  font-weight: var(--font-weight-medium);
  border: 1px solid var(--color-border-translucent);
  border-radius: var(--radius-8);
  cursor: pointer;
  transition: all 0.25s ease;
}

.btn-ghost:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: var(--color-border-secondary);
}
```

### 3. Hero Section
```css
.hero {
  min-height: 100vh;
  background: var(--color-bg-marketing);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: var(--space-16) var(--page-padding-inline);
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 600px;
  height: 600px;
  background: radial-gradient(
    circle,
    rgba(255, 215, 0, 0.15) 0%,
    transparent 70%
  );
  filter: blur(40px);
  pointer-events: none;
}

.hero-title {
  font-size: clamp(3rem, 8vw, 5rem);
  font-weight: var(--font-weight-bold);
  color: var(--color-neon-white);
  text-align: center;
  margin-bottom: var(--space-6);
  line-height: 1.1;
  letter-spacing: -0.02em;
}

.hero-title-highlight {
  color: var(--color-neon-gold);
  text-shadow: var(--text-glow-gold);
}

.hero-subtitle {
  font-size: clamp(1.125rem, 2vw, 1.5rem);
  color: var(--color-text-secondary);
  text-align: center;
  max-width: 600px;
  margin-bottom: var(--space-10);
  line-height: 1.6;
}

.hero-cta {
  display: flex;
  gap: var(--space-4);
  flex-wrap: wrap;
  justify-content: center;
}
```

### 4. Section Nosotros
```css
.section-nosotros {
  padding: var(--space-24) var(--page-padding-inline);
  background: var(--color-bg-primary);
  max-width: var(--page-max-width);
  margin: 0 auto;
}

.section-title {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: var(--font-weight-bold);
  color: var(--color-text-primary);
  margin-bottom: var(--space-12);
  text-align: center;
}

.section-title-accent {
  color: var(--color-neon-gold);
  text-shadow: var(--text-glow-gold);
}

.nosotros-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--space-8);
  margin-top: var(--space-12);
}

.card-nosotros {
  background: var(--color-bg-secondary);
  border: 1px solid var(--color-border-primary);
  border-radius: var(--radius-16);
  padding: var(--space-8);
  transition: all 0.3s ease;
}

.card-nosotros:hover {
  border-color: var(--color-border-neon);
  box-shadow: var(--glow-gold-soft);
  transform: translateY(-4px);
}

.card-icon {
  width: 48px;
  height: 48px;
  background: var(--color-neon-gold);
  color: #000000;
  border-radius: var(--radius-12);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  margin-bottom: var(--space-4);
  box-shadow: var(--glow-gold-soft);
}

.card-title {
  font-size: 1.5rem;
  font-weight: var(--font-weight-semibold);
  color: var(--color-text-primary);
  margin-bottom: var(--space-3);
}

.card-description {
  font-size: 1rem;
  color: var(--color-text-secondary);
  line-height: 1.6;
}
```

### 5. Catálogo de Productos
```css
.section-catalogo {
  padding: var(--space-24) var(--page-padding-inline);
  background: var(--color-bg-marketing);
  position: relative;
}

.productos-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--space-6);
  max-width: var(--page-max-width);
  margin: 0 auto;
}

.producto-card {
  background: var(--color-bg-secondary);
  border: 1px solid var(--color-border-primary);
  border-radius: var(--radius-16);
  overflow: hidden;
  transition: all 0.3s ease;
  cursor: pointer;
}

.producto-card:hover {
  border-color: var(--color-neon-gold);
  box-shadow: var(--glow-gold-medium);
  transform: translateY(-4px);
}

.producto-image {
  width: 100%;
  height: 240px;
  object-fit: cover;
  background: var(--color-bg-tertiary);
  position: relative;
}

.producto-image::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    transparent 50%,
    var(--color-bg-secondary) 100%
  );
  opacity: 0;
  transition: opacity 0.3s ease;
}

.producto-card:hover .producto-image::after {
  opacity: 1;
}

.producto-content {
  padding: var(--space-6);
}

.producto-tag {
  display: inline-block;
  padding: 4px 12px;
  background: rgba(255, 215, 0, 0.1);
  color: var(--color-neon-gold);
  font-size: 0.75rem;
  font-weight: var(--font-weight-medium);
  border-radius: var(--radius-rounded);
  border: 1px solid rgba(255, 215, 0, 0.3);
  margin-bottom: var(--space-3);
}

.producto-title {
  font-size: 1.25rem;
  font-weight: var(--font-weight-semibold);
  color: var(--color-text-primary);
  margin-bottom: var(--space-2);
}

.producto-description {
  font-size: 0.875rem;
  color: var(--color-text-tertiary);
  line-height: 1.5;
}
```

### 6. Inputs y Forms
```css
.input {
  width: 100%;
  padding: 12px 16px;
  background: var(--color-bg-secondary);
  border: 1px solid var(--color-border-primary);
  border-radius: var(--radius-8);
  color: var(--color-text-primary);
  font-size: 1rem;
  font-family: var(--font-regular);
  transition: all 0.25s ease;
}

.input:focus {
  outline: none;
  border-color: var(--color-neon-gold);
  box-shadow: var(--glow-gold-soft);
}

.input::placeholder {
  color: var(--color-text-quaternary);
}

.label {
  display: block;
  font-size: 0.875rem;
  font-weight: var(--font-weight-medium);
  color: var(--color-text-secondary);
  margin-bottom: var(--space-2);
}
```

---

## 🎭 Animaciones y Transiciones

### Velocidades de Animación
```css
:root {
  --speed-quick: 0.1s;
  --speed-regular: 0.25s;
  --speed-slow: 0.4s;
  --ease-default: cubic-bezier(0.4, 0, 0.2, 1);
  --ease-in: cubic-bezier(0.4, 0, 1, 1);
  --ease-out: cubic-bezier(0, 0, 0.2, 1);
  --ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
}
```

### Animaciones de Neón
```css
@keyframes neon-pulse {
  0%, 100% {
    text-shadow: var(--text-glow-gold);
    opacity: 1;
  }
  50% {
    text-shadow: 0 0 20px rgba(255, 215, 0, 0.9),
                 0 0 40px rgba(255, 215, 0, 0.7),
                 0 0 60px rgba(255, 215, 0, 0.5);
    opacity: 0.9;
  }
}

.neon-pulse {
  animation: neon-pulse 2s ease-in-out infinite;
}

@keyframes neon-flicker {
  0%, 100% { opacity: 1; }
  41%, 43% { opacity: 0.8; }
  45%, 46% { opacity: 0.9; }
  48% { opacity: 1; }
}

.neon-flicker {
  animation: neon-flicker 3s linear infinite;
}
```

### Hover Effects
```css
.hover-lift {
  transition: transform var(--speed-regular) var(--ease-out),
              box-shadow var(--speed-regular) var(--ease-out);
}

.hover-lift:hover {
  transform: translateY(-4px);
}

.hover-glow {
  transition: all var(--speed-regular) var(--ease-out);
}

.hover-glow:hover {
  box-shadow: var(--glow-gold-medium);
}
```

---

## 📱 Responsive Breakpoints

```css
:root {
  --breakpoint-xs: 480px;
  --breakpoint-sm: 640px;
  --breakpoint-md: 768px;
  --breakpoint-lg: 1024px;
  --breakpoint-xl: 1280px;
  --breakpoint-2xl: 1536px;
}

/* Media Queries */
/* Mobile */
@media (max-width: 640px) {
  :root {
    --page-padding-inline: 16px;
    --page-padding-block: 48px;
  }

  .heading-xl { font-size: 2.5rem; }
  .heading-lg { font-size: 2rem; }
  .heading-md { font-size: 1.75rem; }
}

/* Tablet */
@media (min-width: 641px) and (max-width: 1024px) {
  :root {
    --page-padding-inline: 20px;
  }

  .heading-xl { font-size: 3.5rem; }
  .heading-lg { font-size: 2.75rem; }
}

/* Desktop */
@media (min-width: 1025px) {
  :root {
    --page-padding-inline: 24px;
  }
}
```

---

## 🌐 Configuración Global Base

```css
/* Reset y Base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  outline-color: transparent;
}

html {
  font-size: 100%;
  scroll-behavior: smooth;
  scroll-padding-top: calc(var(--header-height) + 36px);
}

body {
  font-family: var(--font-regular);
  background: var(--color-bg-primary);
  color: var(--color-text-primary);
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
  overflow-x: hidden;
}

::selection {
  background: var(--color-neon-gold);
  color: #000000;
}

/* Links */
a {
  color: inherit;
  text-decoration: none;
}

/* Imágenes */
img {
  max-width: 100%;
  height: auto;
  display: block;
}

/* Lists */
ul, ol {
  list-style: none;
}
```

---

## 💡 Ejemplos de Uso

### Ejemplo 1: Hero con Título Neón
```html
<section class="hero">
  <h1 class="hero-title">
    Iluminando tus
    <span class="hero-title-highlight neon-pulse">ideas</span>
  </h1>
  <p class="hero-subtitle">
    Especialistas en letreros LED, cajas de luz y soluciones
    publicitarias que brillan con calidad profesional
  </p>
  <div class="hero-cta">
    <button class="btn-primary">Ver Catálogo</button>
    <button class="btn-secondary">Contactar</button>
  </div>
</section>
```

### Ejemplo 2: Card de Producto
```html
<div class="producto-card hover-lift">
  <div class="producto-image">
    <img src="letrero-neon.jpg" alt="Letrero Neón LED">
  </div>
  <div class="producto-content">
    <span class="producto-tag">LED Neon Flex</span>
    <h3 class="producto-title">Letreros Personalizados</h3>
    <p class="producto-description">
      Diseños únicos con tecnología LED neon flex de alta durabilidad
    </p>
  </div>
</div>
```

### Ejemplo 3: Card Nosotros
```html
<div class="card-nosotros hover-glow">
  <div class="card-icon">💡</div>
  <h3 class="card-title">Misión</h3>
  <p class="card-description">
    Ofrecemos productos especializándonos en letreros y cursos
    led neon flex, cajas de luz, bordado, impresión en alta resolución.
  </p>
</div>
```

---

## 🎯 Guía de Implementación

### Orden de Implementación Recomendado:

1. **Setup Base**
   - Importar fuentes (Inter Variable)
   - Configurar variables CSS
   - Reset y estilos globales

2. **Componentes Fundamentales**
   - Navbar
   - Botones
   - Cards básicas

3. **Secciones Principales**
   - Hero Section con efecto neón
   - Section Nosotros (Misión/Visión)
   - Catálogo de productos

4. **Refinamiento**
   - Animaciones y transiciones
   - Responsive design
   - Optimización de performance

### Tips de Implementación:

- Usa CSS Variables para fácil personalización
- Implementa modo oscuro por defecto
- Los efectos de glow deben ser sutiles para mantener profesionalismo
- Prioriza la legibilidad sobre efectos visuales
- Optimiza las animaciones para performance (usa `transform` y `opacity`)
- Considera usar `backdrop-filter` para efectos de blur en navegadores compatibles

---

## 📊 Especificaciones Técnicas

- **Tema**: Dark mode con acentos neón amarillo/dorado
- **Fuente principal**: Inter Variable (Google Fonts)
- **Paleta**: Fondos oscuros (#08090a base) + Neón dorado (#FFD700)
- **Inspiración**: Linear.app (diseño limpio y profesional)
- **Responsive**: Mobile-first approach
- **Accesibilidad**: Contrastes WCAG AA compliant

---

**Versión**: 1.0
**Fecha**: 2025
**Empresa**: Iluminando
**Estilo**: Dark + Neon Professional
