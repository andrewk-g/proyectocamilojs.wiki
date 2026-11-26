# Requisitos del enunciado

Dónde se cumple cada requisito de la plataforma de exámenes de Acme School.

## Módulos

| Requisito | Dónde |
| --- | --- |
| Login con correo y contraseña como vista inicial de los módulos privados | `login-view.js`, `auth.service.js`. Ver [Login y sesión](Login-y-sesion) |
| Gestión de usuarios: identificación, nombre completo, email, teléfono, cargo (Administrativo, Docente) y contraseña | `users-view.js`, `user-form.js`, `user-table.js`, `users.service.js`. Ver [Gestión de usuarios](Gestion-de-usuarios) |
| Tabla de registros, formulario de creación y actualización, botones para actualizar y eliminar | Usuarios: `user-table` + `user-form`. Exámenes: `exam-table` + `exam-form` |
| Módulos privados solo para usuarios autenticados | `router.js` (`private: true`) y navbar. Ver [Router](Router) |
| Gestión de exámenes: código, título, tiempo, porcentaje de aprobación y descripción | `exam-form.js`, `exams.service.js`. Ver [Gestión de exámenes](Gestion-de-examenes) |
| Preguntas dentro de cada examen, con respuestas que tienen descripción e indicador de correcta | `question-form.js`, `question-list.js` |
| Solo una respuesta correcta por pregunta | Radios del mismo grupo en `question-form.js` + `validateQuestion()` |
| Módulo de resolución público, sin autenticación | Rutas `#/`, `#/presentar/:id`, `#/resultado/:id`. Ver [Resolución de exámenes](Resolucion-de-examenes) |
| Lista de exámenes con título, tiempo y porcentaje de aprobación | `public-exams-view.js` |
| Pedir identificación y nombre completo, y asociarles las respuestas | Paso 1 de `exam-runner-view.js` + `startAttempt()` |
| Encabezado con título, número total de preguntas y porcentaje para aprobar | `renderExam()` en `exam-runner-view.js` |
| Preguntas enumeradas con sus respuestas y un mecanismo de selección | `exam-question.js` |
| Solo se puede seleccionar una respuesta | Radios con el mismo `name` por pregunta |
| Botón Terminar para entregar antes de tiempo | `exam-runner-view.js` |
| Reloj en tiempo real que empieza en los minutos asignados y termina en 0 | `exam-timer.js`. Ver [Reloj del examen](Reloj-del-examen) |
| Porcentaje de respuestas acertadas y mensaje de aprobación o no aprobación | `exam-result-view.js` + `finishAttempt()` |

## Consideraciones adicionales

| Requisito | Dónde |
| --- | --- |
| Cada vista diseñada pensando en la UX: agradable e intuitiva | Estados vacíos, notificaciones, confirmaciones, errores por campo, resaltado del registro en edición. Ver [Estilos y diseño](Estilos-y-diseno) |
| Estructura de datos en JSON con localStorage | `storage.js`. Ver [Modelo de datos](Modelo-de-datos) |
| Módulos privados visibles solo con sesión | Router y navbar |

## Resultado esperado

| Requisito | Dónde |
| --- | --- |
| Frontend funcional, responsive y accesible | Ver [Accesibilidad y responsive](Accesibilidad-y-responsive) |
| Flujo completo desde la creación hasta la finalización del examen | Ver el diagrama de la [página de inicio](Home) |
| Persistencia con localStorage | `acme:users`, `acme:exams`, `acme:attempts`, `acme:activeAttempt`, `acme:session` |
| README con la documentación general | `README.md` |
| Archivos modularizados que dan funcionalidad al HTML y CSS mediante JavaScript | Carpetas `data/`, `utils/`, `services/`, `components/`, `views/`. Ver [Arquitectura](Arquitectura) |

## Puntos a tener en cuenta

| Requisito | Dónde |
| --- | --- |
| Colores y estilo general definidos para una identidad visual coherente | Tokens en `css/variables.css` |
| Animaciones o transiciones | Entrada de vistas, filas, notificaciones, diálogos, reloj y anillo del resultado |
| Interacción fluida y sin bloqueos, especialmente en el manejo del tiempo | Reloj calculado contra la hora límite; respuestas guardadas al instante |
| Uso de Web Components | Toda la interfaz. Ver [Web Components](Web-Components) |
