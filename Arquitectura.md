# Arquitectura

La aplicación es una **SPA** (Single Page Application): hay un solo HTML (`index.html`) y JavaScript cambia lo que se ve dentro de `<main id="app">` según el hash de la URL. La página nunca se recarga al navegar.

## Capas

```mermaid
flowchart TB
    subgraph UI["Interfaz (Web Components)"]
        V["views/<br/>una pantalla por ruta"]
        C["components/<br/>piezas reutilizables"]
    end
    R["router.js<br/>decide qué vista montar"]
    S["services/<br/>reglas del negocio: validar, calificar, guardar"]
    U["utils/<br/>validaciones, errores, cifrado, DOM"]
    D["data/storage.js<br/>localStorage en JSON"]

    R --> V
    V --> C
    V --> S
    C --> S
    S --> U
    S --> D
```

**Regla del proyecto:** la interfaz nunca toca `localStorage` directamente. Siempre pasa por un servicio, así la lógica (validar, calificar) está en un solo lugar y no se duplica.

## Carpetas

```
index.html              → único HTML; carga los CSS y js/main.js
assets/favicon.svg
capturas/               → capturas de pantalla del README y la wiki
css/
  variables.css         → tokens de diseño (colores, tipografía, espaciado, movimiento)
  base.css              → reset, tipografía, utilidades, animación de entrada de vistas
  components.css        → botones, formularios, tablas, navbar, toasts, modal
  views.css             → estilos de cada pantalla
js/
  main.js               → punto de entrada
  router.js             → router por hash con rutas públicas y privadas
  data/
    storage.js          → read / write / remove sobre localStorage
    seed.js             → administrador y examen de ejemplo iniciales
  utils/
    crypto.js           → IDs aleatorios y hash SHA-256 de contraseñas
    dom.js              → escapeHtml, toast, confirmDialog, formToObject…
    errors.js           → ValidationError y assertValid
    forms.js            → mostrar y limpiar errores de formularios
    icons.js            → íconos SVG
    validators.js       → reglas de validación
  services/
    auth.service.js     → login, logout, usuario actual
    users.service.js    → CRUD de usuarios
    exams.service.js    → CRUD de exámenes y preguntas
    attempts.service.js → examen en curso, calificación y resultados
  components/           → Web Components reutilizables
  views/                → Web Components de pantalla completa
```

## Arranque

```mermaid
sequenceDiagram
    participant HTML as index.html
    participant Main as main.js
    participant Seed as seed.js
    participant Router as router.js
    HTML->>Main: carga el módulo (después de leer el HTML)
    Main->>Main: importa componentes y vistas (customElements.define)
    Main->>Seed: await ensureSeed()
    Seed-->>Main: admin y examen de ejemplo listos
    Main->>Router: startRouter(main#app)
    Router->>Router: lee el hash y monta la vista
```

1. `index.html` carga los CSS y `js/main.js` como módulo.
2. `main.js` importa todos los componentes y vistas; al importarse, cada archivo registra su etiqueta con `customElements.define`.
3. `ensureSeed()` crea la cuenta inicial y el examen de ejemplo si hace falta. Si falla, se muestra una notificación en lugar de dejar la página en blanco.
4. `startRouter()` monta la pantalla que corresponde al hash actual.

## Patrón de los módulos de gestión

Los tres módulos privados (usuarios, exámenes, preguntas) siguen el mismo patrón: **la vista coordina un formulario y una tabla o lista** que no se conocen entre sí.

```mermaid
flowchart LR
    F["Formulario<br/>user-form / exam-form / question-form"]
    T["Tabla o lista<br/>user-table / exam-table / question-list"]
    V["Vista<br/>users-view / exams-view / exam-questions-view"]
    S["Servicio"]

    T -- "edit / delete" --> V
    F -- "saved / editing" --> V
    V -- "edit(id), reset()" --> F
    V -- "users / exams / questions" --> T
    F -- "create / update" --> S
    V -- "delete" --> S
```

Ver [[Web Components|Web-Components]] para la lista completa de eventos.
