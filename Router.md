# Router

Archivo: `js/router.js`.

La navegación usa el **hash** de la URL (lo que va después de `#`). Cambiar el hash no recarga la página y dispara el evento `hashchange`, que el router escucha para montar la pantalla correspondiente dentro de `<main id="app">`.

> **¿Por qué hash y no rutas normales como `/examenes`?** Sin un servidor configurado, recargar `/examenes` daría error 404. Con `#/examenes` el servidor siempre entrega `index.html` y JavaScript decide qué mostrar.

## Tabla de rutas

```js
{ path: '/',                       tag: 'public-exams-view' }
{ path: '/presentar/:id',          tag: 'exam-runner-view' }
{ path: '/resultado/:id',          tag: 'exam-result-view' }
{ path: '/login',                  tag: 'login-view',          guestOnly: true }
{ path: '/usuarios',               tag: 'users-view',          private: true }
{ path: '/examenes',               tag: 'exams-view',          private: true }
{ path: '/examenes/:id/preguntas', tag: 'exam-questions-view', private: true }
```

| Marca | Significado |
| --- | --- |
| (ninguna) | Pública |
| `private: true` | Requiere sesión |
| `guestOnly: true` | Solo sin sesión (el login) |

## Parámetros

`compile()` convierte cada ruta en una expresión regular: cada `:nombre` se vuelve un grupo `([^/]+)`.

```
/presentar/:id   →   ^/presentar/([^/]+)/?$
```

`match()` prueba la URL actual contra cada ruta y arma los parámetros: `#/presentar/abc123` → `{ id: 'abc123' }`.

## Qué pasa en cada navegación

```mermaid
flowchart TD
    A["hashchange"] --> B{"¿La ruta existe?"}
    B -- "No" --> B1["Con sesión: #/examenes<br/>Sin sesión: #/"]
    B -- "Sí" --> C{"¿Es privada y no hay sesión?"}
    C -- "Sí" --> C1["Guarda la ruta en sessionStorage<br/>y va a #/login"]
    C -- "No" --> D{"¿Es solo para invitados y hay sesión?"}
    D -- "Sí" --> D1["Va a #/examenes"]
    D -- "No" --> E["Crea la vista con document.createElement(tag)"]
    E --> F["view.params = { id }"]
    F --> G["Título de la pestaña, foco en main,<br/>reemplaza la vista anterior, scroll arriba"]
    G --> H["Lanza route:change"]
```

- La vista anterior se reemplaza con `replaceChildren`, así ejecuta su `disconnectedCallback` y limpia lo suyo (por ejemplo, el reloj).
- El título de la pestaña se fija **antes** de montar la vista, para que la vista pueda refinarlo (por ejemplo "Preguntas · Fundamentos de JavaScript").
- El foco va a `<main>` para que quien navega con teclado o lector de pantalla empiece desde el contenido nuevo.

## Funciones exportadas

| Función | Qué hace |
| --- | --- |
| `startRouter(outlet)` | Escucha `hashchange` y pinta la ruta actual |
| `navigate(path)` | Cambia el hash. Si ya estás en esa ruta, fuerza un repintado |
| `consumeRedirect()` | Después del login, devuelve la ruta privada que se había pedido (o `#/examenes`) y la borra |
