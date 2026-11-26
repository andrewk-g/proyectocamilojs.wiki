# Seguridad y validaciones

## Contraseñas

Las contraseñas **nunca** se guardan en texto plano.

1. Al crear un usuario se genera una **sal**: 16 bytes aleatorios (`crypto.getRandomValues`).
2. Se calcula `SHA-256("sal:contraseña")` con la Web Crypto API (`crypto.subtle.digest`).
3. Se guardan solo `salt` y `passwordHash`.

Al iniciar sesión se repite el cálculo con la sal del usuario y se compara con el hash guardado. Como cada usuario tiene su propia sal, dos usuarios con la misma contraseña tienen hashes distintos.

La interfaz nunca recibe la sal ni el hash: los servicios devuelven usuarios "públicos" (`toPublicUser`).

## Login sin filtraciones

Si el correo no existe, igual se calcula un hash con una sal falsa. Así la respuesta tarda lo mismo y el mensaje es siempre "Correo o contraseña incorrectos.": no se puede averiguar qué correos están registrados.

## XSS

Si un texto escrito por un usuario (un nombre, una pregunta) se insertara tal cual en un `innerHTML`, alguien podría colar código, por ejemplo `<img src=x onerror="...">`. Para evitarlo:

- Todo texto de usuario que va a un `innerHTML` pasa antes por `escapeHtml()`, que convierte `< > & " '` en entidades HTML.
- Los textos sueltos se asignan con `textContent`.
- Los IDs que van en URLs pasan por `encodeURIComponent()`.

Se probó escribiendo `María <b>López</b>` como nombre: aparece literal, no en negrita.

## Validación en dos niveles

Los formularios muestran los errores junto a cada campo, pero **la validación que decide está en los servicios**. Aunque alguien manipule el HTML desde las herramientas del navegador, el servicio rechaza los datos inválidos.

```mermaid
flowchart LR
    A["Formulario"] --> B["Servicio: normaliza"]
    B --> C["validators.js"]
    C -- "errores" --> D["ValidationError { campo: mensaje }"]
    D --> E["showFieldErrors: mensaje, aria-invalid y foco"]
    C -- "válido" --> F["storage.write"]
```

## Reglas de cada formulario

| Formulario | Reglas |
| --- | --- |
| Usuario | Identificación 5–15 dígitos y única · nombre ≥ 3 · email válido y único · teléfono 7–15 dígitos · cargo Administrativo o Docente · contraseña ≥ 8 con letras y números |
| Examen | Código 3–20 (letras, números, guiones) y único · título 3–100 · tiempo entero 1–300 · porcentaje entero 1–100 · descripción 10–500 |
| Pregunta | Enunciado 5–300 · entre 2 y 6 respuestas · ninguna vacía · sin repetidas · **exactamente una correcta** |
| Estudiante | Identificación 5–15 dígitos · nombre 3–80 |

Antes de validar, los datos se **normalizan**: se quitan espacios sobrantes, el email pasa a minúsculas y el código del examen a mayúsculas.

## Integridad del examen

- La pantalla del examen **no contiene** cuál es la respuesta correcta.
- El puntaje lo calcula `attempts.service.js` comparando con las respuestas guardadas en el examen, nunca la interfaz.
- Las respuestas enviadas después de la hora límite se ignoran.
- La entrega está protegida para que no ocurra dos veces.
- El resultado no revela la respuesta correcta.

## Otras reglas

- No se puede eliminar la cuenta con la que se inició sesión, ni el último usuario.
- Si se elimina el usuario de la sesión, la sesión se invalida.
- Toda eliminación pide confirmación.

## Limitación conocida

La aplicación funciona **100 % en el navegador** con `localStorage`, como pide el enunciado. Eso significa que alguien con conocimientos técnicos podría abrir las herramientas de desarrollador y leer o modificar los datos guardados, incluidas las respuestas correctas. En una plataforma en producción, las respuestas correctas y la calificación vivirían en un servidor con base de datos.
