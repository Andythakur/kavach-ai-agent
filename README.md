<img src="assets/banner.png" alt="Kavach, personal AI coding agent" width="100%" />

# Kavach

**A personal AI coding agent on free local models, built safety-first.**

Kavach (कवच, "protective armour") writes, checks and fixes code, and shows what it is doing through an animated particle Orb that can become a lifelike face. It runs on free models only: a local model through Ollama first, with no paid API key.

> **Showcase page.** Kavach is built for personal use, and its source code is in a private repository.

## Highlights

- **Own agent engine.** A TypeScript agent loop on Ollama's official JavaScript library, behind a swappable engine adapter (OpenCode as the fallback engine).
- **Local models.** gpt-oss 20B as the main model and qwen3 14B as a lighter backup. Only one is loaded at a time, to fit a 24 GB machine.
- **Privacy classes.** Only providers verified as "no training, no retention" may ever see code or private data.
- **Safety guard.** Hooks block dangerous actions before they run: `sudo`, `rm -rf`, reading `.env`, `chmod 777` and writing outside the project. The guard has its own 44-check self-test.
- **Undo and audit.** An undo point is saved before every task. An activity log records every file read, every change and every command, in order.
- **Knows when to stop.** Given a task it can't do, it stops after three tries and asks instead of guessing.
- **Desktop app.** Built on Electron, following Electron's security checklist. It has a chat, an activity log and a status line showing which model is answering.
- **The Orb and Anna.** The Orb shows nine states (idle, listening, thinking, searching, working, checking, asking, done, problem). In Anna mode, about 115,000 particles form a lifelike face at 60 fps, with lip-sync driven by 24 face shapes. Her eyes lead and her head follows 30 to 100 ms later, and she switches between two looks ("Code glyphs" and "Sand and dust") by situation.

## How a task runs

```mermaid
flowchart LR
    T[Task] --> G{Safety guard}
    G -- blocked --> X[Refused and logged]
    G -- allowed --> U[Undo point saved]
    U --> M[Agent loop on a<br/>local model via Ollama]
    M --> Tools[Read, search, edit,<br/>run tests]
    Tools --> V{Tests pass?}
    V -- no, under 3 tries --> M
    V -- no, 3 tries --> Q[Stops and asks]
    V -- yes --> D[Done, with<br/>activity log]
```

## Quality

- 273 unit tests, plus lint and type checks.
- A full app check of 170 steps that drives the real desktop app.
- Every check is shown failing once, so it is proven able to catch a problem.

## Roadmap

| Phase | Status |
|---|---|
| Workshop, safety guard and git | Done |
| Agent engine and local model choice | Done |
| Text agent in the terminal, in a sandbox | Done |
| Desktop app with the Orb and Anna | Done; realism work ongoing |
| Voice | In progress |
| Checker and analyser | Planned |
| Whole-computer control, tested first in a separate standard user account | Planned |

---

<sub>Designed and built by <b>Anmol Thakur</b>, with Claude Code. © 2026, all rights reserved.</sub>
