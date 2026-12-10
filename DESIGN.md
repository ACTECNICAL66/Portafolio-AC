# Alejandro Cantón — Blueprint & Hardware

## Dirección

Portfolio técnico con identidad de laboratorio: software, electrónica, datos e investigación. La interfaz usa un lienzo oscuro, retícula de ingeniería y paneles funcionales; evita el acabado corporativo genérico. El header, el footer y el CV muestran Alejandro Cantón. `ACTECNICAL66` se conserva como handle de GitHub en los enlaces y referencias de cuenta; no se hace una sustitución global de esa identidad.

La portada es una estación interactiva con cuatro proyectos reales: Chip Laboratory 66 (plataforma web con selector de calculadora de Ohm), AIAC / Agentes IA & El Fin de los Niños, HYDRO-SMART (IoT & Datos) y Neun (robot cuadrúpedo en C++). Los controles anterior/siguiente y el contador recorren las cuatro diapositivas. El número 66 actúa como coordenada tenue: `LAB // 66`.

## Paleta

| Uso | Valor | Nota |
| --- | --- | --- |
| Fondo | `#070B14` | Fondo principal y base de la retícula |
| Superficie | `#0B1220` | Tarjetas, paneles y menú móvil |
| Cian | `#00E5FF` / `#38BDF8` | Interacción, datos, enlaces y foco |
| Ámbar | `#F59E0B` | Indicador de estado y detalles puntuales |
| Texto principal | `#E8F1FA` | Titulares y contenido |
| Texto secundario | `#B9C7D6` | Descripciones y navegación |
| Metadatos | `#91A1B3` | Etiquetas, índices y coordenadas |
| Bordes | `rgba(148,163,184,.20)` | Separadores discretos |
| Cuadrícula | `rgba(56,189,248,.035)` | Módulo de `40px × 40px` |

El header es translúcido, con `backdrop-filter: blur(12px)`. El cian se ajusta a `#38BDF8` en texto e interacción para conservar legibilidad; el ámbar no se usa en párrafos.

## Tipografía y composición

- **Display:** Fraunces local para titulares.
- **Lectura:** IBM Plex Sans local para interfaz y cuerpo.
- **Código/datos:** JetBrains Mono variable local para roles, fórmulas y coordenadas. Las variantes y la licencia OFL están en `assets/fonts/`.
- Retícula responsive con contenedor máximo de 1200 px; paneles con bordes contenidos, fondos sólidos y sombras reservadas a la portada.
- Área táctil mínima de 44 px. Foco visible, etiquetas asociadas a controles y respeto por `prefers-reduced-motion`.

## Componentes e interacción

- **Navegación:** Perfil, CV, Proyectos, Investigación y Contacto; menú móvil operable por teclado, Escape y cierre al navegar.
- **Hero/typewriter:** «Soy …». Reemplaza el titular anterior por los cargos profesionales; escribe, borra y recorre los roles en un ciclo visible, con cursor en línea y alto estable. Roles: Desarrollador Full Stack, Especialista en IoT, Investigador Matemático y Diseñador de Sistemas 3D. El encabezado ofrece una alternativa accesible estática.
- **Chip Laboratory 66:** la tarjeta permite alternar entre la plataforma web y la calculadora local de corriente `I = V / R`; la demo externa también tiene enlace directo.
- **AIAC / El Fin de los Niños:** muestra componentes públicos y enlaces pertinentes a los repositorios/sitio; no afirma que sean un solo repositorio.
- **HYDRO-SMART / análisis de datos:** el esquema de sensores y ESP32-S3 es conceptual. El explorador local visualiza NASA POWER anual (2000–2025) para siete puntos de coordenadas, con filtro por variable y punto, estadísticos y vista espacial. Son estimaciones históricas en puntos, no telemetría en vivo ni polígonos de cuenca.
- **Neun:** ficha conceptual enlazada al repositorio público; distingue firmware y hardware sin afirmar que todas las funciones estén terminadas.
- **Laboratorio `Cₖ`:** deslizador `k = 1…9`; calcula la fracción exacta `(10ᵏ − 1)/(9k)` y el repunit de k unos.
- **CV digital:** `cv.html`, una columna y títulos convencionales; `Alejandro-Canton-CV.pdf` es un PDF con texto seleccionable. Ambos evitan barras de nivel, autoevaluaciones y adornos de maquetación. Los botones de descarga/impresión usan `.no-print` y se ocultan al imprimir.
- **Formulario:** validación nativa y aviso de que se prepara un correo `mailto`; el sitio no almacena ni envía los datos.

## Contenido y límites de verificación

El promedio académico queda omitido por solicitud. El CV usa las secciones Perfil profesional, Experiencia y liderazgo, Investigación y Publicaciones, Premios y reconocimientos, Educación y certificaciones, Stack técnico e Idiomas; los contactos aparecen una sola vez en el encabezado. Se usan nombres de herramientas sin niveles subjetivos; Inglés A2 y Alemán A2 se conservan como niveles declarados. La formación en Tecnicatura en Electrónica figura como 2021–2027 (En curso).

El CV escaneado compartido no permitió extraer texto fiable. Para experiencia, estudios, cursos y tecnologías, se incorporaron los datos proporcionados por el usuario y los que ya estaban publicados en el portfolio. Las credenciales concretas deben cotejarse con el documento original antes de reutilizar el CV como solicitud formal. No se incluye promedio ni se presentan las investigaciones como publicaciones revisadas. La redacción del Teorema de la Unidad Latente identifica la identidad algebraica original sobre repdigits y constantes universales; el Principio de Incertidumbre Computacional se mantiene como marco teórico con simulaciones en Python, sin atribuirle una demostración de P ≠ NP ni un límite universal.

## Responsive y movimiento

Breakpoints de referencia: 1050, 900, 760, 620 y 560 px; revisar 320, 375, 768, 1024 y 1440 px. En móvil, hero en una columna, flujo IoT en dos filas y controles amplios. No hay autoplay en el carrusel. Las transiciones decorativas y el parpadeo del cursor se reducen con `prefers-reduced-motion`; el typewriter continúa porque es contenido solicitado y acorta sus intervalos.
