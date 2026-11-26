# Guía de uso

## Ejecutar el proyecto

La aplicación usa módulos de JavaScript (`<script type="module">`) y la Web Crypto API, por eso **debe abrirse desde un servidor local**; con doble clic sobre `index.html` (`file://`) no funciona.

1. Clona el repositorio:
   ```bash
   git clone https://github.com/andrewk-g/proyectocamilojs.git
   ```
2. Abre la carpeta en Visual Studio Code.
3. Instala la extensión **Live Server**.
4. Clic derecho sobre `index.html` → **Open with Live Server**.

También sirve cualquier servidor estático:

```bash
npx serve .
```

> **¿Por qué no funciona con doble clic?** Los navegadores bloquean los módulos ES cargados desde `file://`, y `crypto.subtle` (usado para cifrar contraseñas) solo existe en contextos seguros: `https://` o `http://localhost`.

## Cuenta inicial

La primera vez que se abre la aplicación se crea automáticamente un administrador:

| Correo | Contraseña |
| --- | --- |
| `admin@acmeschool.edu` | `Admin1234` |

También se crea un examen de ejemplo, **Fundamentos de JavaScript (JS-101)**, con 5 preguntas. Si se elimina, no vuelve a crearse.

## Recorrido de prueba

1. **Presentar un examen (sin iniciar sesión)**
   - En la página de inicio aparece la lista de exámenes disponibles.
   - Pulsa **Presentar examen**, escribe tu identificación y tu nombre, y pulsa **Comenzar examen**.
   - Responde y pulsa **Terminar**. Verás tu porcentaje y si aprobaste.
2. **Gestionar exámenes**
   - Pulsa **Acceso docentes** e inicia sesión con la cuenta inicial.
   - En **Gestionar exámenes** crea un examen; se abre su pantalla de preguntas.
   - Agrega preguntas, marca la respuesta correcta de cada una y vuelve a **Presentar examen** para verlo publicado.
3. **Gestionar usuarios**
   - En **Usuarios** crea, edita o elimina cuentas de administrativos y docentes.

## Empezar desde cero

Los datos viven en el `localStorage` del navegador. Para borrarlos: **F12** → pestaña **Application** → **Local Storage** → clic derecho sobre el sitio → **Clear**. Al recargar se vuelven a crear la cuenta inicial y el examen de ejemplo.

## Navegación

| Ruta | Pantalla | Acceso |
| --- | --- | --- |
| `#/` | Exámenes disponibles | Público |
| `#/presentar/:id` | Presentar un examen | Público |
| `#/resultado/:id` | Resultado de un intento | Público |
| `#/login` | Iniciar sesión | Solo sin sesión |
| `#/examenes` | Gestión de exámenes | Privado |
| `#/examenes/:id/preguntas` | Preguntas de un examen | Privado |
| `#/usuarios` | Gestión de usuarios | Privado |
