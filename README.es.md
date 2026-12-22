# Entrenador de Práctica con Documentos · ARA 3882

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Entrenador de Práctica con Documentos logo">

**Entrenador práctico de documentos accesibles con ejercicios progresivos y respuesta inmediata.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Entrenador práctico de documentos accesibles con ejercicios progresivos y respuesta inmediata. La demo es offline y determinista: misma entrada, misma salida, siempre.

- La práctica corta y frecuente vence a las sesiones largas y raras en habilidades de accesibilidad.
- La respuesta inmediata funciona mejor cuando nombra el paso exacto a ajustar.
- Sube la dificultad solo cuando el nivel actual se sienta cómodo dos veces seguidas.
- Practica también en el entorno real: la habilidad se transfiere cuando el contexto coincide.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:38820> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Sesiones de práctica por semana** = `5.0`
- **Minutos por sesión** = `31.0`
- **Ejercicios por sesión** = `8.0`
- **Tasa de acierto hasta aquí (%)** = `70.0`

Salidas:

- **Minutos de práctica por semana**: `155.0`
- **Ejercicios por semana**: `40.0`
- **Ejercicios con acierto por semana**: `28.0`
- **Sesiones en 4 semanas**: `20.0`

```console
$ ./bin/ara3882 demo
Document Practice Trainer
{"agent": "ara3882", "name": "Document Practice Trainer", "inputs": [5.0, 31.0, 8.0, 70.0], "result": [155.0, 40.0, 28.0, 20.0]}
$ ./bin/ara3882 calculate 5.0 31.0 8.0 70.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3882","port":38820}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación y práctica, no auditoría profesional de accesibilidad ni consejo de salud: cada número lo escribes tú, la demo es determinista sin conexión y ninguna tecnología de apoyo, lector de pantalla, subtitulado o servicio de lengua de señas corre dentro de este agente. La accesibilidad real se verifica con personas con discapacidad usando su propia tecnología; los deberes legales (por ejemplo afirmaciones de conformidad WCAG o la ley local de accesibilidad) piden profesionales cualificados y fuentes oficiales.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, textos alternativos - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
