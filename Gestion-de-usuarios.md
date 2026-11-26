# Gestión de usuarios (módulo privado)

Solo se accede con sesión iniciada. Ruta: `#/usuarios`.

![Gestión de usuarios](https://raw.githubusercontent.com/andrewk-g/proyectocamilojs/main/capturas/usuarios.png)

| Archivo | Rol |
| --- | --- |
| `js/views/users-view.js` | Pantalla: coordina formulario y tabla, maneja la eliminación |
| `js/components/user-form.js` | Formulario de creación y actualización |
| `js/components/user-table.js` | Tabla con buscador y acciones |
| `js/services/users.service.js` | CRUD de usuarios |

## Datos

| Campo | Regla |
| --- | --- |
| Número de identificación | Entre 5 y 15 dígitos; único |
| Nombre completo | Mínimo 3 caracteres |
| Email | Formato válido; único (se guarda en minúsculas) |
| Teléfono | Entre 7 y 15 dígitos; acepta espacios, guiones y `+` |
| Cargo | `Administrativo` o `Docente` |
| Contraseña | Mínimo 8 caracteres, con al menos una letra y un número. Obligatoria al crear; opcional al editar (vacía = se conserva la actual) |

## Pantalla

- **Tabla** con los usuarios registrados (ordenados por nombre), insignia de color por cargo y buscador por nombre, email o identificación.
- **Formulario** único para crear y actualizar, con botón para mostrar u ocultar la contraseña.
- Botones **Editar** y **Eliminar** en cada fila. Eliminar pide confirmación.
- Contador de usuarios registrados.
- En pantallas pequeñas, la tabla se convierte en tarjetas.

## Reglas de negocio

- No se puede eliminar la cuenta **con la que se inició sesión**.
- No se puede eliminar el **último usuario** (si no, nadie podría volver a entrar).
- La interfaz nunca recibe la sal ni el hash de la contraseña (`toPublicUser`).

## Servicio: `users.service.js`

| Función | Qué hace |
| --- | --- |
| `listUsers()` | Usuarios públicos (sin datos sensibles) ordenados por nombre |
| `getUser(id)` | Un usuario público o `null` |
| `createUser(input)` | Normaliza, valida, comprueba unicidad, cifra la contraseña y guarda |
| `updateUser(id, input)` | Igual; solo vuelve a cifrar si viene una contraseña nueva |
| `deleteUser(id, { currentUserId })` | Elimina, respetando las reglas de arriba |

`createUser` y `updateUser` son `async` porque cifrar la contraseña con la Web Crypto API devuelve una promesa. Después del `await` **vuelven a leer** la lista y a comprobar duplicados, por si algo cambió mientras se cifraba.

## Cuenta inicial

Si no hay usuarios registrados, `seed.js` crea el administrador `admin@acmeschool.edu` / `Admin1234` usando `createUser`, así su contraseña también queda cifrada.
