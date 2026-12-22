# Learning Access Guide · ARA 3874

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Learning Access Guide logo">

**Interactive guide to accessible study good practices with examples and frequently asked questions.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Interactive guide to accessible study good practices with examples and frequently asked questions. The demo is offline and deterministic: same input, same output, every time.

- Good practice examples should show the before and after, not only the rule.
- Frequently asked questions are best written from real questions people asked.
- Plain language is an accessibility feature, not a simplification for its own sake.
- Link every recommendation to a way to test it with the people affected.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:38740> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Guide topics** = `12.0`
- **Minutes per topic** = `39.0`
- **Frequently asked questions** = `20.0`
- **Worked examples** = `10.0`

Outputs:

- **Reading time (min)**: `468.0`
- **Topics + FAQs + examples**: `42.0`
- **Examples per topic**: `0.83`
- **Reading time (hours)**: `7.8`

```console
$ ./bin/ara3874 demo
Learning Access Guide
{"agent": "ara3874", "name": "Learning Access Guide", "inputs": [12.0, 39.0, 20.0, 10.0], "result": [468.0, 42.0, 0.83, 7.8]}
$ ./bin/ara3874 calculate 12.0 39.0 20.0 10.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3874","port":38740}` |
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
