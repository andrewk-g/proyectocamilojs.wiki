# Plataforma de exámenes · Acme School

Aplicación web hecha con **HTML, CSS y JavaScript puro con Web Components** para que la escuela Acme gestione usuarios y exámenes, y para que sus estudiantes presenten los exámenes desde la web. Toda la información se guarda en el navegador con `localStorage` en formato JSON.

![Exámenes disponibles](https://raw.githubusercontent.com/andrewk-g/proyectocamilojs/main/capturas/inicio.png)

## Módulos

| Módulo | Acceso | Qué permite |
| --- | --- | --- |
| [Resolución de exámenes](Resolucion-de-examenes) | Público | Ver los exámenes disponibles, presentarlos con reloj en tiempo real y ver el resultado |
| [Login y sesión](Login-y-sesion) | Público | Iniciar sesión con correo y contraseña para entrar a los módulos privados |
| [Gestión de exámenes](Gestion-de-examenes) | Privado | Crear, actualizar y eliminar exámenes, con sus preguntas y respuestas |
| [Gestión de usuarios](Gestion-de-usuarios) | Privado | Crear, actualizar y eliminar usuarios administrativos y docentes |

## Flujo completo

```mermaid
flowchart LR
    A["Docente inicia sesión"] --> B["Crea un examen"]
    B --> C["Agrega preguntas y marca la respuesta correcta"]
    C --> D["El examen aparece en la lista pública"]
    D --> E["Estudiante escribe identificación y nombre"]
    E --> F["Responde con el reloj corriendo"]
    F --> G{"¿Terminó o se acabó el tiempo?"}
    G --> H["Se califica y se muestra el resultado"]
```

## Contenido de la wiki

**Uso**
- [[Guía de uso|Guia-de-uso]]: cómo ejecutar el proyecto, la cuenta inicial y un recorrido de prueba.

**Funcionalidad**
- [[Resolución de exámenes|Resolucion-de-examenes]]: el módulo público, paso a paso.
- [[Reloj del examen|Reloj-del-examen]]: cómo funciona el temporizador y por qué no se desfasa.
- [[Gestión de exámenes|Gestion-de-examenes]]: exámenes, preguntas y respuestas.
- [[Gestión de usuarios|Gestion-de-usuarios]]: CRUD de usuarios.
- [[Login y sesión|Login-y-sesion]]: autenticación y rutas privadas.

**Técnica**
- [[Arquitectura]]: capas, carpetas y cómo se conectan.
- [[Web Components|Web-Components]]: todos los componentes y cómo se comunican.
- [[Router]]: navegación por hash y protección de rutas.
- [[Modelo de datos|Modelo-de-datos]]: estructura JSON de cada colección en `localStorage`.
- [[Estilos y diseño|Estilos-y-diseno]]: identidad visual, tokens y animaciones.
- [[Seguridad y validaciones|Seguridad-y-validaciones]]: contraseñas, XSS y reglas de cada formulario.
- [[Accesibilidad y responsive|Accesibilidad-y-responsive]]: teclado, lectores de pantalla y móvil.
- [[Requisitos del enunciado|Requisitos-del-enunciado]]: dónde se cumple cada requisito.

## Tecnologías

- HTML5 semántico
- CSS3: variables, Grid, Flexbox, `:has()`, `position: sticky`, animaciones y `prefers-reduced-motion`
- JavaScript: módulos ES, Web Components (`customElements`), `CustomEvent`, `localStorage`, Web Crypto API, `async/await`
- Sin frameworks ni librerías externas (solo la fuente Plus Jakarta Sans de Google Fonts)
