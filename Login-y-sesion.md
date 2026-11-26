# Login y sesión

Ruta: `#/login`. Es la vista inicial de los módulos privados.

| Archivo | Rol |
| --- | --- |
| `js/views/login-view.js` | Pantalla de inicio de sesión |
| `js/services/auth.service.js` | `login`, `logout`, `getCurrentUser`, `isAuthenticated` |
| `js/router.js` | Protege las rutas privadas |
| `js/components/app-navbar.js` | Muestra los enlaces privados solo con sesión |

## Iniciar sesión

```mermaid
sequenceDiagram
    actor Usuario
    participant Login as login-view
    participant Auth as auth.service
    participant Datos as localStorage
    participant Router as router
    Usuario->>Login: correo + contraseña
    Login->>Auth: login(email, password)
    Auth->>Datos: busca el usuario por email
    Auth->>Auth: SHA-256(sal + contraseña) == passwordHash ?
    alt credenciales correctas
        Auth->>Datos: guarda acme:session
        Auth-->>Login: usuario público
        Auth->>Auth: lanza auth:change (el navbar se repinta)
        Login->>Router: navigate(consumeRedirect())
    else incorrectas
        Auth-->>Login: Error "Correo o contraseña incorrectos."
        Login->>Login: muestra el error, borra la contraseña y la enfoca
    end
```

- Si el correo no existe, igual se calcula un hash con una sal falsa. Así la respuesta tarda lo mismo y el mensaje es idéntico: no revela qué correos están registrados.
- Con campos vacíos se muestra un error y el formulario hace una pequeña animación de "sacudida".
- Botón para mostrar u ocultar la contraseña.

## Sesión

- Se guarda en `acme:session` como `{ userId, startedAt }`.
- `getCurrentUser()` lee la sesión y busca el usuario. Si el usuario fue eliminado, la sesión se invalida sola.
- **Cerrar sesión** (en el navbar) borra la sesión, lanza `auth:change` y lleva a `#/login`.

## Rutas privadas

Las rutas `#/examenes`, `#/examenes/:id/preguntas` y `#/usuarios` están marcadas como `private: true`. Si alguien entra sin sesión:

1. El router guarda la ruta que pidió en `sessionStorage` (`acme:redirect`).
2. Lo envía a `#/login`.
3. Después de iniciar sesión, `consumeRedirect()` lo devuelve a esa ruta.

Si alguien con sesión abre `#/login`, se le envía a `#/examenes`. Ver [[Router]].

## Navbar según la sesión

| Sin sesión | Con sesión |
| --- | --- |
| Presentar examen · **Acceso docentes** | Presentar examen · Gestionar exámenes · Usuarios · avatar con nombre y cargo · Cerrar sesión |
