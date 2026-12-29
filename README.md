# Officina

Officina is a monorepo with two independent parts: an Android app and a REST server for projects and tasks. It is a personal project, used as a practical lab for the technologies it covers.

| Part | What it is | Details |
| --- | --- | --- |
| `android/` | An Android app written in Kotlin with Jetpack Compose. It walks through modern Android APIs (Navigation 3, Material 3 Expressive, Glance widgets) module by module | [`android/README.md`](android/README.md) |
| `server/` | A REST API built with FastAPI and SQLite to manage projects and their tasks | [`server/README.md`](server/README.md) |

The app does not call the server today. The two parts share a repository and CI, not runtime data: the app keeps its data in memory.

## About the name

*Officina* is Latin for *workshop*.

## Contributing

AI agent rules are in [`AGENTS.md`](AGENTS.md), with one file per part: [`android/AGENTS.md`](android/AGENTS.md) and [`server/AGENTS.md`](server/AGENTS.md). Read the one for the folder you change before opening a pull request.
