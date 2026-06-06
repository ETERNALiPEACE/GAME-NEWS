# AGENTS.md

Guidance for AI agents and cloud development sessions working in this repository.

## Project overview

**GAME-NEWS** is a greenfield gaming news product (breaking updates, reviews, industry analysis). The repository currently contains only `README.md` — no application code, dependency manifests, tests, or deployment configuration yet.

## Repository layout

```
/workspace/
├── README.md    # Product description
└── AGENTS.md    # This file
```

## Development environment

The cloud VM provides standard tooling out of the box:

| Tool | Notes |
|------|--------|
| Git | Clone, branch, commit, push |
| Node.js | v22.x via nvm (`/home/ubuntu/.nvm`) |
| pnpm / npm | Available for future JS/TS projects |
| Python 3 | v3.12+ for scripts or backends |

There is **nothing to install** for the current repository state. The VM update script is a no-op until dependency manifests are added.

## Running the application

**No runnable application exists yet.** When code is added, document run commands here and in `README.md`. Typical patterns to adopt:

- **Node/frontend:** `pnpm install` then `pnpm dev`
- **Python backend:** `pip install -r requirements.txt` or `uv sync`, then the project's run command
- **Docker:** `docker compose up` if a `docker-compose.yml` is introduced

## Lint, test, and build

Not applicable until source code and tooling configs (e.g. ESLint, pytest, CI workflows) are added.

## Cursor Cloud specific instructions

- **Update script:** No dependency refresh is required; the startup script runs `true` until lockfiles or manifests exist.
- **Services:** None must run for the current repo. There is no dev server, API, or database.
- **Smoke check:** Confirm the repo is present with `git status` and `cat README.md`. Node and Python are available for future scaffolding.
- **When adding an app:** Update this file with exact install, lint, test, and run commands; replace the VM update script with the real install step (e.g. `pnpm install`).
