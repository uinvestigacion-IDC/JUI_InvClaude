# Herramientas Claude para Investigación Académica

## Infografía Interactiva — Instituto de Educación Superior Público Diseño y Comunicación (IDC)

Guía práctica en formato HTML interactivo para el uso de inteligencia artificial (Claude, Anthropic) en el desarrollo de trabajos de investigación en carreras de Diseño y Comunicación dentro del contexto de la educación superior pública no universitaria en Perú.

---

## Descripción del Proyecto

Este recurso educativo digital fue desarrollado por la Unidad de Investigación del IDC como material de referencia para estudiantes y docentes de las cuatro carreras profesionales de la institución. Presenta una metodología completa de 10 secciones que guía al usuario desde la configuración inicial de Claude como herramienta de investigación hasta la validación ética de fuentes, pasando por la formulación de preguntas con marco PICO, la selección de métodos de investigación y la visualización de hallazgos.

El archivo es completamente autocontenido: un solo documento HTML con CSS, JavaScript, gráficos Chart.js, iconos SVG inline y el logo institucional embebido en base64. No requiere conexión a internet para funcionar (excepto para la carga inicial de Google Fonts y Chart.js desde CDN).

---

## Carreras Profesionales Cubiertas

| Carrera | Color Identificador | Líneas de Investigación |
|---|---|---|
| Diseño de Interiores | Azul (#0072b9) | Sostenibilidad, espacios reducidos, domótica, diseño inclusivo, ergonomía |
| Diseño Publicitario | Naranja (#f3a100) | Publicidad digital, psicología del color, publicidad sostenible, interactiva, branding |
| Diseño de Modas | Verde (#28a745) | Moda sostenible, innovación textil, moda inclusiva, consumo responsable, tecnología |
| Comunicación Audiovisual | Púrpura (#7c3aed) | Narrativas transmedia, documental social, postproducción, bajo presupuesto, plataformas |

---

## Estructura de Contenidos (10 Secciones)

### Sección 1 — Configuración del Contexto y Rol Crítico
Establece a Claude como supervisor académico riguroso. Presenta el sistema de evaluación basado en los "3 Pilares": Novedad, Relevancia y Viabilidad. Incluye prompt de configuración inicial copiable.

### Sección 2 — Identificación de Vacíos de Investigación (Research Gaps)
Metodología para encontrar lo que aún no se ha investigado. Clasifica los vacíos en cuatro tipos: metodológicos, contextuales, temporales y teóricos. Prompt para análisis de limitaciones de artículos subidos.

### Sección 3 — Formulación y Refinamiento de la Pregunta (PICO)
Aplicación del marco PICO (Población, Intervención, Comparación, Outcome) para transformar ideas vagas en preguntas de investigación precisas. Ejemplo aplicado a Diseño Publicitario con comparativa antes/después.

### Sección 4 — Extracción de Datos y Síntesis Comparativa
Creación de matrices de literatura comparativa con columnas personalizadas. Prompt para generar tablas con autor, metodología, muestra, hallazgos, limitaciones y sesgos.

### Sección 5 — Flujo de Trabajo de Redacción Académica
Método de embudo en 5 pasos: esquema estructurado, secciones centrales, resultados y discusión, introducción al final, ajuste de tono y transiciones. Timeline visual interactivo.

### Sección 6 — Validación de Citación y Ética
Checklist interactiva de 6 ítems para verificar fuentes. Énfasis en la mitigación de alucinaciones y el rol del investigador como "arquitecto" del conocimiento.

### Sección 7 — Ejemplos Prácticos por Carrera
Sistema de tabs con ejemplos diferenciados para estudiantes y docentes de cada carrera. Incluye las 6 líneas de investigación transversales institucionales. Temas formulados con marco PICO.

### Sección 8 — Métodos de Investigación
Sistema de acordeón interactivo con 16 métodos (8 cuantitativos + 8 cualitativos), cada uno desplegable con 4 ejemplos prácticos contextualizados por carrera (64 ejemplos totales). Los ejemplos están situados en el contexto peruano: mercados de Surquillo, tiendas de Gamarra, comunidades tejedoras de Chinchero, creadores de TikTok, oficinas de San Isidro, festivales de cine, entre otros.

Métodos cuantitativos: Experimental, Encuestas, Longitudinal, Transversal, Correlacional, Comparación causal, Meta-análisis, Cuasi-experimentos.

Métodos cualitativos: Estudio de caso, Etnografía, Fenomenología, Investigación histórica, Análisis de contenido, Teoría fundamentada, Investigación-Acción, Investigación observacional.

### Sección 9 — Cómo Usar Claude: 6 Pasos Prácticos
Flujo completo de trabajo en Claude para investigación:

1. Crear un Proyecto de Investigación como base (instrucciones permanentes).
2. Subir e interrogar documentos (PDF, DOCX, CSV, TXT).
3. Utilizar la Búsqueda Web para descubrimiento de fuentes en vivo.
4. Conectar herramientas existentes (Google Drive, Gmail, Notion, Slack, Gamma, Zapier).
5. Desarrollar Habilidades para flujos de trabajo académicos repetibles.
6. Visualizar hallazgos con Artefactos interactivos.

### Sección 10 — Impacto Comparativo: Con IA vs. Sin IA
Seis gráficos estadísticos Chart.js que comparan procesos tradicionales con procesos asistidos por Claude:

1. Tiempo promedio por fase de investigación (barras verticales).
2. Calidad de outputs académicos (radar de 6 dimensiones).
3. Artículos revisados por semana según carrera (barras horizontales).
4. Nivel de confianza en fuentes verificadas (dona).
5. Mejora porcentual por fase con uso de Claude (barras horizontales multicolor).
6. Adopción de métodos de investigación por carrera (barras apiladas cuanti/cuali/mixto).

---

## Elementos Interactivos

| Componente | Cantidad | Descripción |
|---|---|---|
| Secciones navegables | 10 | Con scroll tracking automático vía IntersectionObserver |
| Prompts copiables | 15 | Botón "Copiar" con feedback visual ("Copiado") |
| Acordeones de métodos | 16 | Clic para expandir, colapso automático de hermanos |
| Ejemplos por carrera | 64 | 16 métodos × 4 carreras, codificados por color |
| Tabs de carreras | 4 | Interiores, Publicitario, Modas, Audiovisual |
| Checklist interactiva | 6 | Ítems marcables con animación de completado |
| Gráficos Chart.js | 6 | Barras, radar, dona, apilados, horizontales |
| Tooltips informativos | 2 | Hover/focus para definiciones académicas |
| Pilares visuales | 3 | Tarjetas animadas: Novedad, Relevancia, Viabilidad |
| Timeline de redacción | 5 | Pasos con línea de progreso vertical degradada |
| Pasos de Claude | 6 | Tarjetas numeradas con degradados diferenciados |

---

## Especificaciones Técnicas

### Tecnologías Utilizadas

- HTML5 semántico (etiquetas section, nav, main, header, footer, article)
- CSS3 con Custom Properties (variables corporativas centralizadas)
- JavaScript vanilla (sin frameworks ni dependencias pesadas)
- Chart.js 4.4.1 (vía CDN) para visualizaciones estadísticas
- Google Fonts: Source Sans 3 (cuerpo) + Playfair Display (títulos)
- SVG inline para todos los iconos (sin bibliotecas externas)
- Logo institucional embebido en base64

### Paleta Cromática Corporativa IDC

| Variable CSS | Hex | Uso |
|---|---|---|
| `--idc-blue` | #0072b9 | Color primario, enlaces, acentos principales |
| `--idc-blue-dark` | #005a94 | Header, gradientes oscuros |
| `--idc-blue-light` | #e8f4fd | Fondos de procedimiento, hover states |
| `--idc-orange` | #f3a100 | Acento secundario, alertas, ejemplos |
| `--idc-gray-dark` | #545452 | Texto principal del cuerpo |
| `--idc-gray-mid` | #838584 | Texto secundario, descripciones |
| `--idc-white` | #ffffff | Fondos de tarjetas, contraste |

### Accesibilidad (WCAG 2.1 AA)

- Enlace "Saltar al contenido principal" para lectores de pantalla
- Roles ARIA en navegación, tabs, checklist y regiones de contenido
- `aria-label`, `aria-selected`, `aria-checked`, `aria-controls` implementados
- Contraste de color verificado en combinaciones texto/fondo
- Navegación por teclado en checklist (Enter/Espacio)
- `focus-visible` con outline naranja (#f3a100) de 3px
- Etiquetas descriptivas en todos los canvas de gráficos

### Responsive Design

- Breakpoints: 768px (tablet) y 480px (móvil)
- Tipografía fluida con `clamp()` en títulos
- Grid CSS con `auto-fit` y `minmax` para adaptación automática
- Navegación horizontal con scroll overflow en pantallas pequeñas
- Tarjetas de métodos pasan de 2 columnas a 1 en móvil

### Compatibilidad de Impresión

- Navegación sticky, skip links y botones de copiar ocultos en `@media print`
- Secciones con `break-inside: avoid`
- Tarjetas sin sombras, con bordes visibles para impresión

---

## Estructura del Archivo

```
infografia_idc_investigacion_v3.html    (304 KB, ~1444 líneas)
├── <head>
│   ├── Meta tags (charset, viewport)
│   ├── Google Fonts (Source Sans 3, Playfair Display)
│   ├── Chart.js 4.4.1 CDN
│   └── <style> (~400 líneas de CSS)
│       ├── Custom Properties (colores corporativos)
│       ├── Reset y base tipográfica
│       ├── Componentes (cards, pills, tabs, accordions)
│       ├── Layouts (grid, flexbox, timeline)
│       ├── Responsive (@media queries)
│       └── Print styles
├── <body>
│   ├── Skip link (accesibilidad)
│   ├── Header (logo base64, título, badge)
│   ├── Nav sticky (10 enlaces con scroll tracking)
│   ├── Main (10 secciones)
│   │   ├── sec1: Contexto y Rol Crítico
│   │   ├── sec2: Vacíos de Investigación
│   │   ├── sec3: Marco PICO
│   │   ├── sec4: Extracción y Síntesis
│   │   ├── sec5: Redacción Académica
│   │   ├── sec6: Validación y Ética
│   │   ├── sec7: Ejemplos por Carrera (tabs)
│   │   ├── sec8: Métodos de Investigación (acordeones)
│   │   ├── sec9: Claude Paso a Paso (6 pasos)
│   │   └── sec10: Estadísticas Comparativas (6 charts)
│   ├── Footer (logo, firma institucional)
│   └── <script> (~150 líneas de JavaScript)
│       ├── IntersectionObserver (nav tracking)
│       ├── copyPrompt() (clipboard API)
│       ├── switchTab() (gestión de tabs)
│       ├── toggleAcc() (acordeones)
│       ├── toggleCheck() (checklist)
│       └── Chart.js initialization (6 gráficos)
```

---

## Líneas de Investigación Transversales Institucionales

1. Sostenibilidad ambiental y cambio climático
2. Transformación digital e innovación tecnológica
3. Identidad cultural e interculturalidad
4. Emprendimiento y gestión de proyectos creativos
5. Educación, comunicación y cambio social
6. Inclusión, accesibilidad y bienestar social

---

## Principios de UX Research Aplicados

| Principio | Implementación |
|---|---|
| Jerarquía visual clara | Numeración de secciones, tipografía Display vs. Body, colores por carrera |
| Feedback inmediato | Botón "Copiado" en prompts, checkmarks animados, hover states en tarjetas |
| Reducción de carga cognitiva | Tabs por carrera, acordeones colapsables, contenido progresivo |
| Consistencia | Mismos patrones de tarjeta, prompt box y example box en todas las secciones |
| Navegación intuitiva | Sticky nav con highlight automático, numeración secuencial, scroll suave |
| Accesibilidad | WCAG 2.1 AA, ARIA roles, navegación por teclado, contraste verificado |
| Responsive design | Mobile-first, grids adaptativos, tipografía fluida |
| Micro-interacciones | Hover translate, scale, border-color transitions, fadeInUp animations |

---

## Uso y Distribución

### Para Estudiantes
Utilizar como referencia durante el desarrollo de trabajos de investigación. Los prompts copiables pueden pegarse directamente en Claude. La sección de métodos (Sección 8) ayuda a seleccionar la metodología adecuada con ejemplos concretos de cada carrera.

### Para Docentes
Puede utilizarse como material de apoyo en asignaturas de metodología de investigación, talleres de tesis y capacitaciones sobre herramientas de IA en educación superior. Los 64 ejemplos de métodos sirven como banco de ideas para orientar a estudiantes.

### Para la Institución
Recurso de la Unidad de Investigación del IDC que documenta las líneas de investigación vigentes y promueve el uso ético y responsable de herramientas de IA en el proceso investigativo.

---

## Requisitos de Visualización

- Navegador web moderno (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- JavaScript habilitado (para interactividad, gráficos y navegación)
- Conexión a internet para carga inicial de fuentes y Chart.js (opcional si se cachean)
- Resolución mínima recomendada: 320px de ancho (responsive completo)

---

## Créditos

| Rol | Responsable |
|---|---|
| Producción y diseño instruccional | Mg. Mario Rafael Quiroz Martínez |
| Marca de diseño | d3magindesign |
| Desarrollo técnico | Asistido por Claude (Anthropic) |
| Firma institucional | Unidad de Investigación del IDC |
| Institución | Instituto de Educación Superior Público Diseño y Comunicación |

---

## Historial de Versiones

| Versión | Fecha | Cambios Principales |
|---|---|---|
| v1.0 | 2026-03-21 | 8 secciones base, 4 gráficos, tabs por carrera, prompts copiables |
| v2.0 | 2026-03-21 | +Sección de Métodos (cuanti/cuali), +6 Pasos de Claude, gráficos ampliados (+2 nuevos) |
| v3.0 | 2026-03-21 | Métodos expandidos con sistema de acordeón: 64 ejemplos prácticos (16 métodos × 4 carreras) contextualizados al ecosistema peruano |

---

## Licencia

Material educativo de uso institucional desarrollado para el Instituto de Educación Superior Público Diseño y Comunicación (IDC), Lima, Perú. Todos los contenidos están destinados a fines académicos y de investigación.

---

UNIDAD DE INVESTIGACIÓN DEL IDC
Instituto de Educación Superior Público Diseño y Comunicación
Carreras de Diseño Publicitario, Diseño de Modas, Diseño de Interiores y Comunicación Audiovisual
2026
