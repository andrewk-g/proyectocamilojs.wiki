# Estilos y diseño

## Identidad visual

| Elemento | Valor |
| --- | --- |
| Color primario | Índigo institucional `#4338ca` / `#3730a3` |
| Acento | Ámbar `#f59e0b` |
| Éxito / error | Verde `#15803d` / rojo `#b91c1c` |
| Fondo | Gris azulado claro `#f5f6fb` |
| Tipografía | Plus Jakarta Sans |
| Bordes | Redondeados de 8, 12 y 20 px |

El verde y el rojo tienen un significado fijo en toda la app: verde = respuesta correcta, aprobado o respondido; rojo = error, eliminar o no aprobado.

## Archivos CSS

Se cargan en este orden; cada uno puede usar lo del anterior.

| Archivo | Contenido |
| --- | --- |
| `css/variables.css` | **Tokens de diseño** en `:root`: colores, tamaños de letra, espaciado (escala de 4 px), radios, sombras, curvas y duraciones de animación |
| `css/base.css` | Reset, tipografía base, foco visible, utilidades (`.container`, `.sr-only`), animación de entrada de cada vista y `prefers-reduced-motion` |
| `css/components.css` | Botones, tarjetas, campos, insignias, buscador, tablas, estado vacío, navbar, notificaciones, modal, barra de progreso |
| `css/views.css` | Estilos propios de cada pantalla |

Cambiar un token en `variables.css` cambia ese valor en toda la aplicación.

## Convenciones

- **BEM**: `bloque__elemento--modificador`. Ejemplos: `.exam-card__title`, `.btn--primary`.
- **Estados** con prefijo `is-`: `.is-active`, `.is-editing`, `.is-selected`, `.is-answered`, `.is-passed`.
- Títulos con tamaños fluidos `clamp()`: crecen con la pantalla sin saltos.
- `:has()` para estados sin JavaScript: `.option:has(input:checked)` pinta la opción elegida.
- `position: sticky` para el navbar y el encabezado del examen. El sticky del navbar va en el propio `<app-navbar>`, porque un custom element es *inline* por defecto y un hijo sticky no puede pegarse fuera de su contenedor.

## Animaciones

Todas usan `transform` y `opacity`, las propiedades más baratas para el navegador, y una curva *ease-out*.

| Dónde | Animación |
| --- | --- |
| Cada pantalla | Entra con fundido y un desplazamiento corto hacia arriba |
| Filas, tarjetas y preguntas | Entran escalonadas (cada una un poco después que la anterior) |
| Botones | Se encogen levemente al pulsarlos |
| Notificaciones | Entran desde abajo y salen hacia la derecha |
| Diálogo | Aparece con escala y fundido sobre un fondo desenfocado |
| Login con error | El formulario se sacude |
| Tarjetas de examen | Se elevan al pasar el mouse |
| Reloj | Cambia a ámbar y luego a rojo con un pulso suave |
| Barra de progreso | Avanza con transición al responder |
| Resultado | El anillo se llena y el número cuenta de 0 al porcentaje |

Si el usuario activó **reducir movimiento** en su sistema operativo (`prefers-reduced-motion`), las animaciones se desactivan y el anillo del resultado se muestra completo de inmediato.

## Estados de la interfaz

Cada pantalla contempla sus estados, no solo el "feliz":

- **Vacío**: "Aún no hay exámenes", "Sin resultados", "Este examen aún no tiene preguntas".
- **Error**: mensajes junto a cada campo y notificaciones.
- **Cargando**: botones deshabilitados con "Guardando…" o "Ingresando…".
- **No encontrado**: examen o resultado inexistente, con un botón para volver.
- **Confirmación** antes de cualquier eliminación o de terminar con preguntas sin responder.
