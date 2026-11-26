# Accesibilidad y responsive

## Accesibilidad

### Estructura semántica
- `<header>`, `<nav>`, `<main>`, `<form>`, `<fieldset>` con `<legend>`, `<table>` con `<caption>` y encabezados `scope="col"`, listas `<ol>`/`<ul>`, `<dl>` para datos.
- Cada pregunta del examen es un `<fieldset>` cuyo `<legend>` es el enunciado: el lector de pantalla anuncia la pregunta al entrar a sus opciones.

### Formularios
- Cada campo tiene su `<label for>`.
- Los mensajes de error se asocian al campo con `aria-describedby` y el campo se marca con `aria-invalid="true"`.
- Al enviar con errores, el foco va al primer campo con error.

### Teclado y foco
- Todo se puede usar con teclado; el foco es siempre visible (`:focus-visible`).
- Enlace **"Saltar al contenido"** al inicio de la página.
- Al cambiar de pantalla, el foco pasa a `<main>`; en el examen y en el resultado, al título.
- El diálogo de confirmación es un `<dialog>` modal: atrapa el foco, se cierra con Escape y empieza en **Cancelar**.
- El menú móvil se cierra con Escape y su botón indica `aria-expanded`.

### Lectores de pantalla
- Botones de solo ícono con `aria-label` descriptivo ("Editar a María López", "Eliminar la pregunta 3").
- Íconos decorativos con `aria-hidden="true"`.
- Regiones `aria-live` para notificaciones, contadores y avisos del reloj ("Queda 1 minuto").
- `role="timer"` en el reloj.
- El enlace de la pantalla actual tiene `aria-current="page"`.
- Textos ocultos visualmente (`.sr-only`) donde la información solo era visual, por ejemplo "Correcta" / "Incorrecta" en el detalle del resultado.

### Movimiento
- Con `prefers-reduced-motion` se desactivan las animaciones.

## Responsive

El diseño se pensó primero para móvil y se amplía con `@media`.

![Examen en un celular](https://raw.githubusercontent.com/andrewk-g/proyectocamilojs/main/capturas/movil.png)

| Pantalla pequeña | Comportamiento |
| --- | --- |
| Navbar | Se colapsa en un menú hamburguesa |
| Tablas | Cada fila se convierte en una tarjeta con etiquetas (`data-label`) |
| Formulario + tabla | Se apilan uno encima del otro |
| Tarjetas de exámenes | La grilla se reacomoda sola (`auto-fill` + `minmax`) |
| Encabezado del examen | Se compacta, pero sigue mostrando título, total de preguntas, porcentaje para aprobar y reloj |
| Botones y opciones | Al menos 44 px de alto, fáciles de tocar |

Se revisó en 375–390 px (celular), 768 px (tablet) y 1280–1366 px (escritorio), sin desbordamiento horizontal.
