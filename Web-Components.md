# Web Components

Toda la interfaz está hecha con **Web Components** (Custom Elements): etiquetas HTML propias con su comportamiento, por ejemplo `<exam-timer>` o `<user-table>`.

## Cómo se define uno

```js
class ExamTimer extends HTMLElement {
  connectedCallback() {        // se ejecuta al insertar la etiqueta en la página
    this.innerHTML = `...`;    // pinta su contenido
  }
  disconnectedCallback() {     // se ejecuta al quitarla de la página
    this.stop();               // limpia intervalos y listeners
  }
}
customElements.define('exam-timer', ExamTimer); // el nombre debe tener un guion
```

- `connectedCallback`: pintar y agregar listeners.
- `disconnectedCallback`: limpiar. Por ejemplo, el reloj detiene su intervalo si el usuario sale de la pantalla.
- Algunos componentes reciben datos con **propiedades** (`table.users = [...]`, `question.data = {...}`) y otros con **atributos** (`<score-ring value="80" passed>`).

### Light DOM

Los componentes escriben su HTML directamente (`this.innerHTML`), sin Shadow DOM. Así **un solo CSS global** estiliza toda la aplicación con la misma identidad visual, sin repetir estilos dentro de cada componente.

## Componentes reutilizables (`js/components/`)

| Etiqueta | Para qué sirve |
| --- | --- |
| `<app-navbar>` | Barra superior; enlaces según la sesión; menú hamburguesa en móvil |
| `<app-toast>` | Notificaciones temporales (región `aria-live`) |
| `<app-confirm>` | Diálogo de confirmación con `<dialog>`; `open()` devuelve una promesa |
| `<user-form>` / `<user-table>` | Formulario y tabla de usuarios |
| `<exam-form>` / `<exam-table>` | Formulario y tabla de exámenes |
| `<question-form>` / `<question-list>` | Editor y lista de preguntas |
| `<exam-timer>` | Reloj en tiempo real. Ver [Reloj del examen](Reloj-del-examen) |
| `<exam-question>` | Una pregunta con sus opciones al presentar el examen |
| `<score-ring>` | Anillo animado con el porcentaje obtenido |

## Vistas (`js/views/`)

Cada pantalla también es un Web Component. El router crea la etiqueta y le pasa los parámetros de la URL (`view.params = { id }`).

| Etiqueta | Ruta |
| --- | --- |
| `<public-exams-view>` | `#/` |
| `<exam-runner-view>` | `#/presentar/:id` |
| `<exam-result-view>` | `#/resultado/:id` |
| `<login-view>` | `#/login` |
| `<exams-view>` | `#/examenes` |
| `<exam-questions-view>` | `#/examenes/:id/preguntas` |
| `<users-view>` | `#/usuarios` |

## Comunicación con eventos

Los componentes no se llaman entre sí: **avisan con `CustomEvent`** y el padre decide qué hacer.

```js
// <user-table> avisa
this.dispatchEvent(new CustomEvent('user:edit', {
  bubbles: true,         // sube por el árbol hasta la vista
  detail: { id },        // datos que viajan con el evento
}));

// <users-view> escucha
this.addEventListener('user:edit', (event) => this.form.edit(event.detail.id));
```

| Evento | Lo lanza | Lo escucha | Significa |
| --- | --- | --- | --- |
| `user:saved` · `exam:saved` · `question:saved` | formularios | vistas | Se guardó: hay que refrescar |
| `user:edit` · `exam:edit` · `question:edit` | tablas y listas | vistas | Quieren editar el registro |
| `user:delete` · `exam:delete` · `question:delete` | tablas y listas | vistas | Quieren eliminar el registro |
| `user:editing` · `exam:editing` · `question:editing` | formularios | vistas | Qué registro se está editando (para resaltarlo) |
| `answer:change` | `<exam-question>` | `<exam-runner-view>` | El estudiante eligió una respuesta |
| `timer:expired` | `<exam-timer>` | `<exam-runner-view>` | Se acabó el tiempo |
| `auth:change` | `auth.service` | `<app-navbar>` | Se inició o cerró sesión |
| `route:change` | `router` | `<app-navbar>` | Cambió la pantalla |
| `app:toast` | `toast()` | `<app-toast>` | Mostrar una notificación |

## Delegación de eventos

Las tablas y listas usan **un solo listener** de `click` para todos sus botones:

```js
this.addEventListener('click', (event) => {
  const button = event.target.closest('button[data-action]');
  if (!button) return;
  const id = button.closest('tr').dataset.id;
  this.dispatchEvent(new CustomEvent(`user:${button.dataset.action}`, { bubbles: true, detail: { id } }));
});
```

Así funciona aunque las filas se vuelvan a pintar, y no hace falta agregar un listener por botón.

## Diálogo de confirmación

`<app-confirm>` usa el elemento nativo `<dialog>` con `showModal()`: bloquea el fondo, atrapa el foco y se cierra con Escape. `open()` devuelve una promesa que se resuelve con `true` o `false`:

```js
const confirmed = await confirmDialog({ title: 'Eliminar examen', message: '…', confirmText: 'Eliminar' });
if (!confirmed) return;
```

- Se resuelve en el evento `submit` del formulario interno, que es síncrono. Cada apertura se resuelve **una sola vez**, aunque se cancele y se vuelva a abrir rápido.
- El foco inicial queda en **Cancelar**, la opción segura.
- `dismiss()` lo cierra como cancelado. Se usa si el examen se entrega por tiempo mientras el diálogo estaba abierto.
