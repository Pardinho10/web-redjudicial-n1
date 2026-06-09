# 🏛️ Guía de Desarrollo: Plataforma "RedJudicial"

Este documento sirve como hoja de ruta y referencia permanente para la construcción del prototipo de la interfaz de gestión interna del Poder Judicial.

## 🎯 Objetivos Técnicos (Requisitos del Examen)
Para obtener la máxima calificación, el proyecto debe cumplir con:
- [ ] **HTML5 Semántico:** Uso de `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`.
- [ ] **Jerarquía de Títulos:** Uso correcto de `<h1>` $\rightarrow$ `<h3>`.
- [ ] **Formulario Correcto:** `<label>` vinculados mediante `id` a sus inputs.
- [ ] **CSS Moderno:** 
    - Uso de **Variables CSS** (`:root`).
    - **Flexbox** para el menú de navegación.
    - **CSS Grid** para la grilla de tarjetas.
- [ ] **Responsividad:** Diseño adaptable (Media Queries). Grilla: 1 col (móvil) $\rightarrow$ 3 cols (escritorio).
- [ ] **Interactividad:** 
    - Al menos una **animación** (`@keyframes`).
    - Al menos una **transformación** (`transform`).
    - Al menos una **transición** (`transition`).
    - Efectos `:hover` en botones y `:focus` en inputs.
- [ ] **Elementos Adicionales:** Listas ordenadas, desordenadas, tablas, enlaces y anclas.

---

## 🗺️ Estructura del Sitio y Contenido

### 1. Header (Navegación)
- **Logo/Nombre:** RedJudicial
- **Menú (Anclas):** 
    - `Inicio` $\rightarrow$ `#inicio`
    - `Requerimientos` $\rightarrow$ `#requerimientos`
    - `Mi Equipo` $\rightarrow$ `#equipo`

### 2. Sección de Bienvenida (Hero) - `#inicio`
- **Título (h1):** "Gestión de Infraestructura y Soporte Tecnológico"
- **Texto:** "Bienvenido al portal interno de RedJudicial. Optimiza la comunicación y gestiona tus requerimientos técnicos de manera eficiente y centralizada."
- **Extra:** Lista desordenada de beneficios (ej. Respuesta rápida, Seguimiento en tiempo real, Soporte especializado).

### 3. Panel Principal (Dashboard) - `#equipo`
- **Título (h2):** "Nuestros Pilares de Soporte"
- **Grilla de Tarjetas (CSS Grid):**
    - **Tarjeta 1: Infraestructura**
        - Icono: `ri-server-line`
        - Descripción: "Gestión de servidores, redes y conectividad institucional."
        - Botón: "Más información"
    - **Tarjeta 2: Desarrollo de Software**
        - Icono: `ri-code-s-slash-line`
        - Descripción: "Creación y mantenimiento de aplicaciones judiciales y bases de datos."
        - Botón: "Más información"
    - **Tarjeta 3: Soporte Técnico**
        - Icono: `ri-customer-service-2-line`
        - Descripción: "Asistencia directa al usuario y mantenimiento de hardware."
        - Botón: "Más información"

### 4. Guía de Incidencias (Sección Técnica)
- **Contenido:** Tabla con columnas `Tipo de Error`, `Prioridad` y `Tiempo de Respuesta`.
- **Extra:** Lista ordenada de "Pasos para reportar una falla".

### 5. Formulario de Reportes - `#requerimientos`
- **Título (h2):** "Reporte de Incidencia Técnica"
- **Campos:**
    - Nombre (`text`)
    - Correo Institucional (`email`)
    - Área/Oficina (`text`)
    - Tipo de Incidencia (`select`)
    - Descripción (`textarea`)
- **Botón:** "Enviar Reporte"

### 6. Footer
- **Texto Principal:** "© 2026 Poder Judicial - Todos los derechos reservados."
- **Texto Secundario:** "Versión del Sistema: v1.0.2 - Entorno de Producción"

---

## 🎨 Identidad Visual

### Paleta de Colores (Variables CSS)
| Variable | Color | Hex | Uso |
| :--- | :--- | :--- | :--- |
| `--primary-color` | Azul Marino | `#1B365D` | Header, Títulos, Fondos principales |
| `--secondary-color`| Dorado Mate | `#C5A059` | Botones, Acentos, Bordes destacados |
| `--bg-color` | Gris Azulado | `#F4F7F9` | Fondo general de la página |
| `--text-color` | Gris Oscuro | `#333333` | Textos generales |
| `--accent-color` | Rojo Suave | `#D9534F` | Alertas, Errores, Foco de atención |

### Tipografías (Google Fonts)
- **Títulos:** `Montserrat` (600, 700) $\rightarrow$ Profesional y Robusta.
- **Cuerpo:** `Open Sans` (400, 600) $\rightarrow$ Alta legibilidad.
- **CDN:** 
  `<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700&family=Open+Sans:wght@400;600&display=swap" rel="stylesheet">`

### Iconografía (RemixIcons)
- **Infraestructura:** `ri-server-line`
- **Desarrollo:** `ri-code-s-slash-line`
- **Soporte:** `ri-customer-service-2-line`
- **Formulario:** `ri-user-line`, `ri-mail-line`, `ri-building-line`, `ri-error-warning-line`

---

## 🚀 Sugerencias de Implementación (UX/UI)
- **Efecto Hover Tarjetas:** `transform: translateY(-10px)` + `box-shadow` más intenso.
- **Inputs:** Cambio de `border-color` al recibir `:focus`.
- **Hero Section:** Fondo con `linear-gradient` desde el azul marino.
- **Carga:** Animación `@keyframes fade-in` para que el contenido aparezca suavemente.
- **Responsividad:** 
    - Pantallas < 768px: Menú vertical y Grilla de 1 columna.
    - Pantallas > 768px: Menú horizontal y Grilla de 3 columnas.
