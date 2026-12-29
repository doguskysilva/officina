# AGENTS.md

Guidance for coding agents working in this repository. This is a monorepo with two independent parts. Read the AGENTS.md of the folder you change; it has the commands and conventions for that part.

- [`android/AGENTS.md`](android/AGENTS.md): the Android app (Kotlin, Jetpack Compose). Patterns index and file layout.
- [`server/AGENTS.md`](server/AGENTS.md): the REST API (FastAPI, SQLite). Commands, architecture rules and tests.

The app does not call the server today, so a change in one part does not need a change in the other.

CI for both parts is defined in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).
