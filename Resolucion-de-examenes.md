# Resolución de exámenes (módulo público)

Este módulo **no requiere iniciar sesión**. Es la página de inicio de la aplicación.

| Archivo | Rol |
| --- | --- |
| `js/views/public-exams-view.js` | Lista de exámenes disponibles (`#/`) |
| `js/views/exam-runner-view.js` | Presentación del examen (`#/presentar/:id`) |
| `js/views/exam-result-view.js` | Resultado (`#/resultado/:id`) |
| `js/components/exam-timer.js` | Reloj en tiempo real. Ver [Reloj del examen](Reloj-del-examen) |
| `js/components/exam-question.js` | Una pregunta con sus opciones |
| `js/components/score-ring.js` | Anillo animado con el porcentaje |
| `js/services/attempts.service.js` | Examen en curso, calificación y resultados |

## 1. Lista de exámenes disponibles

![Exámenes disponibles](https://raw.githubusercontent.com/andrewk-g/proyectocamilojs/main/capturas/inicio.png)

- Muestra una tarjeta por examen con **título, tiempo para resolverlo y porcentaje para aprobar**, además del número de preguntas.
- Solo aparecen los exámenes con **al menos una pregunta** (`listAvailableExams()`).
- Buscador por título o código.
- Si hay un examen a medias, aparece un aviso **"Tienes un examen en curso… Continuar"**. Si ese examen se eliminó o se quedó sin preguntas, el intento se descarta en lugar de mostrar un aviso roto.

## 2. Datos del estudiante

Al elegir un examen se muestran sus datos, las reglas y un formulario con:

- **Número de identificación**: entre 5 y 15 dígitos.
- **Nombre completo**: entre 3 y 80 caracteres.

Estos son los datos a los que quedan asociadas las respuestas. Al pulsar **Comenzar examen**, `startAttempt()` valida los datos, calcula la hora límite y guarda el intento en `acme:activeAttempt`.

## 3. Vista del examen

![Examen en curso](https://raw.githubusercontent.com/andrewk-g/proyectocamilojs/main/capturas/examen.png)

- **Encabezado fijo** (se queda arriba al bajar) con el título del examen, el número total de preguntas y el porcentaje para aprobar.
- **Reloj** que empieza en los minutos asignados y termina en 0.
- Barra de progreso: "N de M respondidas".
- **Preguntas enumeradas** con sus posibles respuestas. Cada pregunta es un `<fieldset>` con radios del mismo grupo, así que **solo se puede elegir una respuesta**.
- La pantalla **no contiene cuál es la respuesta correcta**: `<exam-question>` no la recibe ni la pinta.
- Cada clic guarda la respuesta al instante (`saveAnswer`), así que recargar la página no la pierde.
- Botón **Terminar** al final. Si quedan preguntas sin responder, pide confirmación ("contarán como incorrectas").
- Si se intenta cerrar o recargar la pestaña, el navegador pregunta antes de salir.

## 4. Fin del examen

El examen termina de dos formas:

```mermaid
stateDiagram-v2
    [*] --> Intro: abre el examen
    Intro --> EnCurso: Comenzar examen
    EnCurso --> EnCurso: elige respuestas (se guardan al instante)
    EnCurso --> Confirmar: Terminar con preguntas sin responder
    Confirmar --> EnCurso: Cancelar
    Confirmar --> Calificado: Terminar
    EnCurso --> Calificado: Terminar con todo respondido
    EnCurso --> Calificado: el reloj llega a 0
    Calificado --> Resultado: muestra el resultado
    Resultado --> [*]
```

`finish(reason)` usa una bandera (`this.finishing`) para que **nunca se entregue dos veces**, por ejemplo si el tiempo se acaba justo cuando se pulsa Terminar. Detiene el reloj, bloquea las opciones, cierra el diálogo de confirmación si estaba abierto y llama a `finishAttempt()`.

## 5. Calificación

`finishAttempt()` en `attempts.service.js`:

```mermaid
sequenceDiagram
    participant Vista as exam-runner-view
    participant Servicio as attempts.service
    participant Datos as localStorage
    Vista->>Servicio: finishAttempt({ reason })
    Servicio->>Datos: lee acme:activeAttempt y el examen
    Servicio->>Servicio: compara cada respuesta elegida con la correcta guardada
    Servicio->>Servicio: porcentaje = correctas / total × 100
    Servicio->>Servicio: aprobado = porcentaje >= porcentajeAprobacion
    Servicio->>Datos: agrega el resultado a acme:attempts
    Servicio->>Datos: borra acme:activeAttempt
    Servicio-->>Vista: resultado
    Vista->>Vista: navega a #/resultado/:id
```

- El porcentaje se redondea a un decimal.
- Sacar **exactamente** el porcentaje mínimo **sí** aprueba (`>=`).
- `finalizadoPor` es `"tiempo"` si ya pasó la hora límite; si no, `"usuario"`.
- La hora de fin nunca es posterior a la hora límite.
- **El puntaje lo calcula el servicio**, nunca la pantalla.

## 6. Resultado

![Resultado del examen](https://raw.githubusercontent.com/andrewk-g/proyectocamilojs/main/capturas/resultado.png)

- Anillo animado con el **porcentaje de respuestas acertadas**.
- Mensaje **"¡Aprobaste el examen!"** (verde) o **"No aprobaste el examen"** (rojo), según el porcentaje configurado en el examen.
- Respuestas correctas (x de N), porcentaje para aprobar, tiempo usado y forma de entrega.
- Detalle de cada pregunta: acertada (✓) o no (✗) y la respuesta elegida. **No se revela la respuesta correcta**, para que no se filtre a otros estudiantes.
- Botones **Volver a exámenes** e **Intentar de nuevo**.

## Reanudar después de recargar

Al abrir `#/presentar/:id`, la vista revisa `acme:activeAttempt`:

| Situación | Qué pasa |
| --- | --- |
| El examen no existe o no tiene preguntas | "Este examen no está disponible" (y se descarta un intento huérfano) |
| Hay un intento de este examen y el tiempo no ha vencido | Se reanuda con las respuestas ya marcadas y el tiempo real restante |
| Hay un intento de este examen y el tiempo ya venció | Se entrega automáticamente y se muestra el resultado |
| No hay intento, o es de otro examen | Se muestra el formulario de datos (avisa si se descartará otro examen en curso) |
