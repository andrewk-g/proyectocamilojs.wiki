# Modelo de datos

Toda la información se guarda en `localStorage` como **JSON**. Cada colección usa el prefijo `acme:` para no chocar con otras aplicaciones del mismo dominio (por ejemplo, otros proyectos abiertos con Live Server).

| Clave | Contenido |
| --- | --- |
| `acme:users` | Arreglo de usuarios |
| `acme:exams` | Arreglo de exámenes, cada uno con sus preguntas y respuestas adentro |
| `acme:session` | Usuario con sesión iniciada |
| `acme:activeAttempt` | Examen que alguien está presentando en este momento |
| `acme:attempts` | Historial de resultados |
| `acme:meta` | Banderas internas |

## Relaciones

```mermaid
erDiagram
    USUARIO ||--o{ EXAMEN : "crea (createdBy)"
    EXAMEN ||--|{ PREGUNTA : contiene
    PREGUNTA ||--|{ RESPUESTA : "tiene entre 2 y 6"
    EXAMEN ||--o{ INTENTO : "se presenta en"
    USUARIO {
        string id
        string identificacion
        string nombre
        string email
        string telefono
        string cargo
        string salt
        string passwordHash
    }
    EXAMEN {
        string id
        string codigo
        string titulo
        number tiempo
        number porcentajeAprobacion
        string descripcion
    }
    PREGUNTA {
        string id
        string enunciado
    }
    RESPUESTA {
        string id
        string descripcion
        boolean correcta
    }
    INTENTO {
        string id
        string identificacion
        string nombre
        number porcentaje
        boolean aprobado
    }
```

Las preguntas y respuestas se guardan **dentro** del examen (documento anidado), no en colecciones separadas: así un examen se lee y se guarda completo en una sola operación.

## `acme:users`

```json
[
  {
    "id": "3f1c…",
    "identificacion": "1000000001",
    "nombre": "Administrador Acme",
    "email": "admin@acmeschool.edu",
    "telefono": "3001234567",
    "cargo": "Administrativo",
    "salt": "9a7e…",
    "passwordHash": "c41d…",
    "createdAt": "2026-11-23T22:00:00.000Z",
    "updatedAt": "2026-11-23T22:00:00.000Z"
  }
]
```

- `cargo`: `"Administrativo"` o `"Docente"`.
- La contraseña nunca se guarda: solo `salt` y `passwordHash`. Ver [[Seguridad y validaciones|Seguridad-y-validaciones]].
- El email se guarda en minúsculas para que `Ana@X.com` y `ana@x.com` cuenten como el mismo correo.

## `acme:session`

```json
{ "userId": "3f1c…", "startedAt": "2026-11-23T22:05:00.000Z" }
```

Si el usuario de la sesión se elimina, la sesión se invalida automáticamente.

## `acme:exams`

```json
[
  {
    "id": "a46e…",
    "codigo": "JS-101",
    "titulo": "Fundamentos de JavaScript",
    "tiempo": 10,
    "porcentajeAprobacion": 60,
    "descripcion": "Evalúa los conceptos básicos de JavaScript…",
    "preguntas": [
      {
        "id": "9b2d…",
        "enunciado": "¿Qué palabra clave declara una variable que no se puede reasignar?",
        "respuestas": [
          { "id": "c1…", "descripcion": "var", "correcta": false },
          { "id": "c2…", "descripcion": "let", "correcta": false },
          { "id": "c3…", "descripcion": "const", "correcta": true }
        ]
      }
    ],
    "createdBy": "3f1c…",
    "createdAt": "2026-11-24T20:00:00.000Z",
    "updatedAt": "2026-11-24T20:10:00.000Z"
  }
]
```

- `tiempo`: minutos para resolverlo (entero de 1 a 300).
- `porcentajeAprobacion`: entero de 1 a 100.
- Cada pregunta tiene **exactamente una** respuesta con `"correcta": true`.

## `acme:activeAttempt`

```json
{
  "id": "0bc0…",
  "examId": "a46e…",
  "identificacion": "1122334455",
  "nombre": "Laura Pérez",
  "startedAt": 1795660000000,
  "deadline": 1795660600000,
  "respuestas": { "9b2d…": "c3…" }
}
```

- `startedAt` y `deadline` están en milisegundos. `deadline = startedAt + tiempo × 60 000`.
- `respuestas` relaciona cada pregunta con la respuesta elegida. Se actualiza en cada clic.
- Gracias a este registro el examen sobrevive a una recarga de la página. Ver [[Reloj del examen|Reloj-del-examen]].

## `acme:attempts`

```json
[
  {
    "id": "0bc0…",
    "examId": "a46e…",
    "examCodigo": "JS-101",
    "examTitulo": "Fundamentos de JavaScript",
    "identificacion": "1122334455",
    "nombre": "Laura Pérez",
    "tiempoLimite": 10,
    "porcentajeAprobacion": 60,
    "correctas": 4,
    "total": 5,
    "porcentaje": 80,
    "aprobado": true,
    "finalizadoPor": "usuario",
    "startedAt": "2026-11-25T15:00:00.000Z",
    "finishedAt": "2026-11-25T15:04:12.000Z",
    "detalle": [
      {
        "preguntaId": "9b2d…",
        "enunciado": "¿Qué palabra clave…?",
        "respuestaId": "c3…",
        "respuestaTexto": "const",
        "acertada": true
      }
    ]
  }
]
```

- `finalizadoPor`: `"usuario"` (pulsó Terminar) o `"tiempo"` (se acabó el reloj).
- El resultado guarda una **copia** del título, el enunciado y la respuesta elegida. Así sigue siendo legible aunque después se edite o elimine el examen.

## `acme:meta`

```json
{ "examsSeeded": true }
```

Marca que el examen de ejemplo ya se creó, para no volver a crearlo si se elimina.

## Capa de acceso: `storage.js`

| Función | Qué hace |
| --- | --- |
| `read(key, fallback = [])` | Lee y hace `JSON.parse`. Si la clave no existe o el JSON está dañado, devuelve `fallback` sin romper la app |
| `write(key, value)` | Hace `JSON.stringify` y guarda. Si el navegador no tiene espacio, lanza un error con mensaje claro |
| `remove(key)` | Borra la clave |
