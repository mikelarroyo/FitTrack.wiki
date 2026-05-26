# FitTrack

Aplicación web de seguimiento de entrenamientos personales desarrollada como proyecto del módulo de **Diseño de Interfaces Web** del ciclo de Grado Superior en Desarrollo de Aplicaciones Web (DAW).

FitTrack permite crear planes de entrenamiento estructurados en días y ejercicios, ejecutar sesiones registrando el peso real levantado en cada serie, consultar el historial de sesiones completadas y visualizar la evolución del rendimiento mediante gráficos. Incluye además tres secciones de análisis (Responsive, Usabilidad y Accesibilidad) con 30 vídeos explicativos.

---

## Roles del sistema

| Rol | Descripción |
|---|---|
| **Usuario** | Gestiona sus propios planes, días, ejercicios y sesiones de entrenamiento. Accede a historial, progreso y análisis. |
| **Administrador** | Todo lo anterior más el panel `/admin`: lista de usuarios, activar/desactivar cuentas, cambiar roles y eliminar usuarios. |

Las credenciales de prueba se generan automáticamente en el primer arranque (ver `docker-compose.yml`).

---

## Planificación de lanzamientos

### Release 1 — Gestión de planes

**HU01 — Crear plan de entrenamiento**
Como usuario, quiero crear un plan con nombre y descripción, para tener una estructura base que organice mis días de entrenamiento.

**HU02 — Añadir días y ejercicios al plan**
Como usuario, quiero añadir días (con nombre, día de la semana y descripción) y asignarles ejercicios (nombre, series, repeticiones, peso objetivo y opción "hasta el fallo"), para definir con detalle cada sesión de entrenamiento.

**HU03 — Editar y eliminar planes, días y ejercicios**
Como usuario, quiero modificar o eliminar cualquier elemento de mi plan, para mantener la estructura actualizada conforme cambia mi programa.

**HU04 — Marcar plan como activo**
Como usuario, quiero establecer un plan como "actual", para que aparezca destacado en el dashboard y pueda acceder rápidamente a él.

### Release 2 — Sesiones y seguimiento

**HU05 — Iniciar sesión de entrenamiento**
Como usuario, quiero iniciar una sesión a partir de un día de mi plan y registrar el peso y las repeticiones reales en cada serie, para llevar un control exacto de la carga real en cada entrenamiento.

**HU06 — Ver resumen al finalizar la sesión**
Como usuario, quiero ver al terminar un resumen con el volumen total, la duración, el número de series y los récords personales (PR) batidos, para evaluar el rendimiento de cada sesión.

**HU07 — Consultar historial de sesiones**
Como usuario, quiero revisar la lista de sesiones completadas con fecha, duración y plan asociado, para consultar mi progreso y planificar la siguiente sesión.

**HU08 — Ver progreso con gráficos**
Como usuario, quiero ver la evolución del volumen de entrenamiento y los mejores pesos por ejercicio en gráficos de línea, para identificar tendencias en mi rendimiento a lo largo del tiempo.

### Release 3 — Experiencia de usuario

**HU09 — Cambiar y persistir el tema visual**
Como usuario, quiero cambiar entre los tres temas visuales disponibles y que mi elección se recuerde entre visitas, para usar el diseño que mejor se adapte a mis necesidades sin volver a configurarlo cada vez.

**HU10 — Navegar con teclado**
Como usuario que utiliza el teclado como método principal de entrada, quiero poder navegar por toda la aplicación sin ratón, para acceder a todas las funciones de forma autónoma.

**HU11 — Acceso desde dispositivos móviles**
Como usuario, quiero que la aplicación sea usable desde cualquier dispositivo (móvil, tablet, escritorio), para poder registrar mis entrenamientos directamente en el gimnasio.

---

## Enfoque de diseño y desarrollo

FitTrack usa un sistema de **tres temas (skins)** basado en CSS Custom Properties como eje central del proyecto. El mismo HTML y lógica de servidor sirven los tres temas; el cambio de apariencia ocurre exclusivamente mediante clases CSS en el elemento `<body>`.

| Tema | Clase CSS | Propósito |
|---|---|---|
| ✅ Base | `theme-base` | Diseño de referencia con buenas prácticas: contraste suficiente, tipografía legible, jerarquía visual clara, foco visible y áreas táctiles adecuadas. |
| ❌ Usabilidad | `theme-usability` | Demostración de malas prácticas de usabilidad: tipografía ilegible, contraste bajo, jerarquía visual rota, botones sin etiquetas claras. Errores extraídos de las 10 heurísticas de Nielsen. |
| ♿ Accesibilidad | `theme-accessibility` | Errores de accesibilidad detectables con ARC Toolkit: contraste insuficiente, imágenes sin alt, botones sin nombre accesible, áreas táctiles pequeñas, vídeo sin subtítulos, etc. Mapeados a criterios WCAG 2.1. |

El tema seleccionado persiste en `localStorage` y se muestra en una banda de estado en la parte superior de la pantalla para identificarlo claramente en los vídeos de análisis.

Los **errores se introducen exclusivamente mediante CSS** — sin modificar el HTML ni la lógica del servidor — lo que garantiza que el código base permanece íntegro y los errores son reproducibles y controlados.

---

## Tecnologías utilizadas

| Capa | Tecnología |
|---|---|
| **Runtime** | Node.js 20 |
| **Framework web** | Express 4 |
| **Base de datos** | SQLite 3 — `better-sqlite3` |
| **Plantillas** | Handlebars (`hbs`) |
| **Estilos** | Bootstrap 5 + CSS Custom Properties |
| **Gráficos** | Chart.js |
| **Iconos** | Bootstrap Icons |
| **Despliegue** | Docker + Docker Compose |

---

## Despliegue rápido

```bash
docker compose up -d
```

La aplicación queda disponible en `http://localhost:3000`.  
La base de datos SQLite se persiste en un volumen Docker (`fittrack-db`) y sobrevive a reinicios y actualizaciones del contenedor.  
Los datos de prueba (usuarios admin y demo) se generan automáticamente en el primer arranque si la base de datos está vacía.
