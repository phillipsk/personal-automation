# AGENTS.md — Guardrails for `phillipsk/personal-automation`

Read this before modifying repository settings, visibility, or files in `phillipsk/personal-automation`:

1. **MUST STAY `PUBLIC`:** Do **NOT** change this repository's visibility to `PRIVATE`. This repo exists solely to serve the live GitHub Pages OAuth verification URLs (`https://phillipsk.github.io/personal-automation/` and `/privacy.html`) required for Google OAuth 2.0 Drive sync workflows. Making it private disables GitHub Pages on a free GitHub plan.
2. **DO NOT DELETE OR STRIP PAGES FILES:** Keep `index.html` and `privacy.html` intact on `main` (`/`) and keep GitHub Pages enabled.
3. **ZERO CODE, SECRETS, OR PII HERE:** Do **NOT** commit `rclone` scripts, OAuth client JSONs, refresh tokens, personal email addresses, or local macOS paths to this public repository. All automation scripts and private docs belong exclusively in the private `phillipsk/kevin-personal-automation` repository.
