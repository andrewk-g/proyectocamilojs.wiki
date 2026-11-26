# Reloj del examen

Archivo: `js/components/exam-timer.js` → componente `<exam-timer>`.

El enunciado pide un reloj que muestre el tiempo restante **en tiempo real**, que empiece en los minutos asignados y termine en 0, y que la interacción sea **fluida y sin bloqueos**.

## La idea clave: calcular contra la hora límite

Al comenzar el examen se guarda la hora límite:

```js
deadline = startedAt + examen.tiempo * 60_000; // milisegundos
```

El reloj **no resta un segundo cada segundo**. En cada actualización calcula:

```js
const remaining = this.deadline - Date.now();
```

### ¿Por qué así?

| Enfoque | Problema |
| --- | --- |
| `segundos--` cada 1000 ms | Se atrasa: los navegadores ralentizan `setInterval` cuando la pestaña está en segundo plano. Al recargar, empezaría de nuevo |
| `deadline - Date.now()` | Siempre exacto: no importa si el intervalo se retrasa, la pestaña se oculta o la página se recarga |

Como la hora límite está guardada en `acme:activeAttempt`, al recargar la página el reloj continúa con el tiempo real que queda.

## Ciclo de vida

```mermaid
sequenceDiagram
    participant Vista as exam-runner-view
    participant Reloj as exam-timer
    Vista->>Reloj: start({ deadline, durationMs })
    Reloj->>Reloj: tick() inmediato
    loop cada 250 ms
        Reloj->>Reloj: tick(): remaining = deadline - Date.now()
        Reloj->>Reloj: actualiza mm:ss, barra y colores
    end
    Reloj-->>Vista: timer:expired (una sola vez, al llegar a 0)
    Vista->>Vista: finish('tiempo')
```

- `start()` ejecuta un primer `tick()` y solo crea el intervalo si el tiempo no venció en ese primer tic.
- El intervalo es de **250 ms** para que el número cambie justo al cambiar de segundo, sin saltos.
- `stop()` limpia el intervalo. Se llama al expirar, al terminar el examen y en `disconnectedCallback()` (si el usuario sale de la pantalla), así no quedan intervalos corriendo.

## Qué muestra

| Tiempo restante | Aspecto |
| --- | --- |
| Normal | Índigo |
| ≤ 20 % del tiempo total, o ≤ 1 minuto | Ámbar |
| ≤ 10 segundos | Rojo con un pulso suave |

- Formato `mm:ss`, o `h:mm:ss` si pasa de una hora (`formatDuration()`, que también usa la pantalla de resultado para el tiempo usado).
- Una barra que se encoge con `transform: scaleX(...)`, la propiedad más barata de animar para el navegador.
- Números con `font-variant-numeric: tabular-nums` para que no "bailen" al cambiar.

## Accesibilidad

- `role="timer"` con su etiqueta "Tiempo restante".
- El valor del reloj **no** se anuncia cada segundo (sería molesto). En cambio, una región `aria-live` anuncia hitos: "Quedan 5 minutos", "Queda 1 minuto", "Quedan 10 segundos" y "Se acabó el tiempo".
- Al reanudar, no se anuncian los hitos que ya pasaron.

## Protección del tiempo

- `saveAnswer()` **ignora** respuestas después de la hora límite.
- `finishAttempt()` marca `finalizadoPor: "tiempo"` si ya pasó la hora límite, aunque la entrega llegue tarde.
- Si el tiempo se acaba mientras el estudiante está en otra pantalla, el examen se entrega en cuanto vuelve.
