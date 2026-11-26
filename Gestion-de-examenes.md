# Gestión de exámenes (módulo privado)

Solo se accede con sesión iniciada. Rutas: `#/examenes` y `#/examenes/:id/preguntas`.

![Gestión de exámenes](https://raw.githubusercontent.com/andrewk-g/proyectocamilojs/main/capturas/gestion-examenes.png)

| Archivo | Rol |
| --- | --- |
| `js/views/exams-view.js` | Pantalla de exámenes: coordina formulario y tabla |
| `js/components/exam-form.js` | Formulario de creación y actualización |
| `js/components/exam-table.js` | Tabla con buscador y acciones |
| `js/views/exam-questions-view.js` | Pantalla de preguntas de un examen |
| `js/components/question-form.js` | Editor de una pregunta y sus respuestas |
| `js/components/question-list.js` | Lista numerada de preguntas |
| `js/services/exams.service.js` | CRUD de exámenes y preguntas |

## Exámenes

### Datos

| Campo | Regla |
| --- | --- |
| Código | Único, de 3 a 20 caracteres: letras, números o guiones. Se guarda en mayúsculas |
| Título | Entre 3 y 100 caracteres |
| Tiempo | Minutos para resolverlo: entero de 1 a 300 |
| Porcentaje de aprobación | Entero de 1 a 100 |
| Descripción | Entre 10 y 500 caracteres (con contador) |

### Tabla

- Columnas: código, título, tiempo, porcentaje de aprobación y número de preguntas.
- Insignia **"Sin preguntas"** (roja) si todavía no tiene preguntas; esos exámenes no aparecen en la lista pública.
- Buscador por código o título.
- Acciones por fila: **Preguntas** (enlace a su pantalla de preguntas), **Editar** y **Eliminar**.

### Crear, editar y eliminar

- **Crear**: al guardar, se abre directamente la pantalla de preguntas del examen nuevo.
- **Editar**: el botón de la tabla carga los datos en el formulario, que cambia a "Editar examen", se resalta en ámbar y muestra "Cancelar edición". La fila en edición también se resalta. Editar el examen no toca sus preguntas.
- **Eliminar**: pide confirmación e indica cuántas preguntas se perderán.

## Preguntas y respuestas

![Preguntas del examen](https://raw.githubusercontent.com/andrewk-g/proyectocamilojs/main/capturas/preguntas.png)

### Editor de preguntas (`<question-form>`)

- **Enunciado**: entre 5 y 300 caracteres.
- **Respuestas**: entre 2 y 6. Cada respuesta tiene una **descripción** y un **indicador de respuesta correcta**.
- Botones para **agregar** y **quitar** respuestas. Se deshabilitan al llegar a los límites, y las etiquetas se renumeran solas ("Respuesta 1, 2…").
- No se permiten respuestas vacías ni repetidas (sin distinguir mayúsculas).

### Una sola respuesta correcta

Se garantiza en dos niveles:

1. **Interfaz**: todos los indicadores de "correcta" son radios con el mismo `name="correcta"`, así que el navegador solo deja marcar uno.
2. **Servicio**: `validateQuestion()` exige exactamente una respuesta con `correcta: true` antes de guardar, aunque alguien manipule el HTML.

### Lista de preguntas (`<question-list>`)

- Tarjetas numeradas con las respuestas identificadas con A, B, C…
- La respuesta correcta aparece en verde con la insignia **Correcta**.
- Botones para editar y eliminar cada pregunta. Al editar, cada respuesta conserva su `id`.

## Servicio: `exams.service.js`

| Función | Qué hace |
| --- | --- |
| `listExams()` | Exámenes ordenados por título |
| `getExam(id)` | Un examen o `null` |
| `createExam(input, { createdBy })` | Normaliza, valida, comprueba código único y guarda con `preguntas: []` |
| `updateExam(id, input)` | Actualiza los datos generales sin tocar las preguntas |
| `deleteExam(id)` | Elimina el examen con sus preguntas |
| `addQuestion(examId, input)` | Valida y agrega una pregunta |
| `updateQuestion(examId, questionId, input)` | Valida y reemplaza una pregunta |
| `deleteQuestion(examId, questionId)` | Elimina una pregunta |

Todas las funciones de preguntas usan el helper interno `mutateExam()`, que lee los exámenes, aplica el cambio, actualiza `updatedAt` y guarda. Así esa lógica no se repite.

Un campo numérico vacío se convierte en `NaN` (no en `0`) para que la validación lo rechace con su mensaje.

## Flujo de eventos

```mermaid
sequenceDiagram
    participant Tabla as exam-table
    participant Vista as exams-view
    participant Form as exam-form
    participant Servicio as exams.service
    Tabla->>Vista: exam:edit { id }
    Vista->>Form: edit(id)
    Form->>Vista: exam:editing { id }
    Vista->>Tabla: selectedId = id (resalta la fila)
    Form->>Servicio: updateExam(id, datos)
    Servicio-->>Form: examen actualizado
    Form->>Vista: exam:saved { mode: 'update' }
    Vista->>Tabla: exams = listExams()
```
