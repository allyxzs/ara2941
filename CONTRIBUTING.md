# Contributing to ARA 2941 — Organizer · Shopping

Thanks for improving ARA 2941, a local-first, trilingual (EN/PT/ES) Organizer agent for Shopping. Welcome contributions: better categories, aisle ordering, recurring-item cycles, translation fixes, or new scenarios in `examples/scenarios.md`.

## Principles
- **Local-first:** no accounts, servers, analytics or network calls. Lists, budgets and household notes stay in the browser.
- **Trilingual parity (i18n):** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Change one language, update all three; keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync.
- **Single-file app:** the agent lives in `index.html`, dependency-free and offline-capable after first load.
- **Calm organisation:** clear categories, no dark patterns, printable lists, accessible contrast and focus.

## Development
1. Open `index.html` in a browser or serve the folder statically.
2. Edit `index.html`, `docs/guide.md` or `examples/scenarios.md`.
3. Run the tests before committing:

```bash
node tests/run.mjs
```

CI runs the same command on push and pull request; tests verify required files and trilingual local-first markers.

## Pull requests
- One topic per PR (e.g. "add pharmacy category" or "fix Spanish urgency labels").
- Explain the organising benefit in any of the three languages.
- Confirm `node tests/run.mjs` passes; note manual checks (browser, language, print).
- Update `CHANGELOG.md` under "Unreleased" for behaviour changes.

## Translations
Use everyday shopping vocabulary — aisle/corredor/pasillo, list/lista/lista, budget/orçamento/presupuesto — and keep units and quantities locale-aware.
