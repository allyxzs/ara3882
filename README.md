# Document Practice Trainer · ARA 3882

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Document Practice Trainer logo">

**Hands-on accessible documents trainer with progressive exercises and immediate feedback.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Hands-on accessible documents trainer with progressive exercises and immediate feedback. The demo is offline and deterministic: same input, same output, every time.

- Short frequent practice beats rare long sessions for accessibility skills.
- Immediate feedback works best when it names the exact step to adjust.
- Raise difficulty only after the current level feels comfortable twice in a row.
- Practice in the real environment too: skills transfer when context matches.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:38820> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Practice sessions per week** = `5.0`
- **Minutes per session** = `31.0`
- **Exercises per session** = `8.0`
- **Success rate so far (%)** = `70.0`

Outputs:

- **Practice minutes per week**: `155.0`
- **Exercises per week**: `40.0`
- **Successful exercises per week**: `28.0`
- **Sessions in 4 weeks**: `20.0`

```console
$ ./bin/ara3882 demo
Document Practice Trainer
{"agent": "ara3882", "name": "Document Practice Trainer", "inputs": [5.0, 31.0, 8.0, 70.0], "result": [155.0, 40.0, 28.0, 20.0]}
$ ./bin/ara3882 calculate 5.0 31.0 8.0 70.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3882","port":38820}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning and practice aid, not a professional accessibility audit and not health advice: every number is one you type, the demo is deterministic offline, and no assistive technology, screen reader, captioning or sign-language service runs inside this agent. Real accessibility is verified with disabled people using their own technology; legal duties (for example WCAG conformance claims or local accessibility law) need qualified professionals and official sources.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
