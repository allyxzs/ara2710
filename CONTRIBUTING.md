# Contributing to ARA 2710 — Tracker · Insects

Thank you for helping improve this local-first, trilingual (EN/PT/ES) insect-tracking agent.

## Ground rules
- **Local-first**: no accounts, no servers, no trackers, no network calls. The agent must keep working fully offline from `index.html`, and user data must never leave the device.
- **Trilingual parity (i18n)**: every user-facing string, README section, guide paragraph and scenario must exist in English, Portuguese (pt-BR) and Spanish (es) with equivalent meaning. A change that adds text in only one language is incomplete.
- **Wildlife ethics**: contributions must not encourage handling, collecting or disturbing insects, nor publishing precise locations of rare species.

## Development
1. Clone the repository and open `index.html` in a browser — there is no build step.
2. Make your change, keeping the three languages in sync.
3. Run the test suite before committing:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass (file presence, trilingual markers, workflow sanity).
4. Keep commits small and focused, with a clear imperative message (for example `Add dragonfly phenology notes`).

## Pull requests
- Describe what changed and why, in any of the three languages.
- Confirm `node tests/run.mjs` passes locally; CI runs the same command on every push and pull request.
- For documentation changes, update `docs/guide.md` and `examples/scenarios.md` in all three languages.

## Reporting issues
Include your browser, language setting, the insect group or route involved, and steps to reproduce. Never attach precise locations of sensitive species.
