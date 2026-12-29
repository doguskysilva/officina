# AGENTS.md

Guidance for coding agents working in `server/` (the Officina REST API). Paths are relative to `server/`.

## Commands

Run all project commands through `uv`:

```bash
uv sync --locked                                        # install dependencies (incl. dev)
uv run uvicorn app.main:app --reload                    # dev server at localhost:8000
uv run pytest                                           # all tests
uv run pytest tests/unit                                # unit tests only
uv run pytest tests/integration                         # integration tests only
uv run pytest tests/unit/domain                         # domain unit tests only
uv run pytest -k test_name                              # single test by name
uv run pytest --cov=app --cov-report=term-missing       # with coverage
uv run ruff check --fix .                               # lint + auto-fix
uv run ruff format .                                    # format
```

## Architecture

Hexagonal (ports and adapters) style. Dependencies are one-directional: outer layers may import inner layers, never the reverse.

```text
domain  <-  repository
domain  <-  services  <-  routers
domain  <-  adapters  <-  routers
ports   <-  adapters  <-  routers
```

### Layer responsibilities

- **`app/domain/`**: core business logic, pure Python, no framework imports. Enums live with their entities (`ProjectStatus` in `project.py`, `TaskStatus` and `Priority` in `task.py`). Entities own state transitions through explicit methods (`project.start()`, `project.complete()`, `project.cancel()`, `project.add_task()`, etc.) and raise `InvalidProjectOperation` / `InvalidTaskOperation` (`domain/exceptions.py`) on violations. Services must not mutate domain attributes directly.
- **`app/ports/`**: Pydantic wire schemas without business logic. `project_wire.py` holds `ProjectCreate`, `ProjectResponse` and `ProjectListResponse`; `task_wire.py` holds `TaskCreate`, `TaskIdsRequest` and `TaskResponse`. Computed API fields (`pending_count`, `can_finish`, `is_active`) are plain values populated by adapters.
- **`app/adapters/`**: translation between domain entities, wire schemas and ORM models. `project_adapter.from_request()` extracts the name from a `ProjectCreate`; `project_adapter.to_response()` and `to_list_response()` build the responses; `to_model()` / `from_model()` map to and from SQLModel rows.
- **`app/repository/`**: SQLite persistence via SQLModel. `base.py` defines the `ProjectRepository` Protocol; `sqlite.py` implements it. `connection.py` holds the active repository (`get_repository()` / `set_repository()`), set in the app lifespan (`main.py`) and in `tests/conftest.py`. `models.py` defines the `ProjectModel` / `TaskModel` table classes and must not be imported outside the repository layer.
- **`app/services/`**: orchestration only. Fetch the entity, call the domain method, save. Services raise `ProjectNotFound` / `ProjectConflict` (`services/exceptions.py`) and never `HTTPException`; `main.py` maps those to 404 and 409. Domain errors are translated to `ProjectConflict` in the services.
- **`app/routers/`**: HTTP boundary. All task endpoints live in `routers/projects.py` as nested routes under `/{id}/tasks`. Path parameters use `id` (not `project_id`) because the router prefix already gives the context.

## API

Base URL: `/api`, with no version prefix.

Project routes:
- `GET /api/projects` (optional `sort`, `offset`, `limit`)
- `POST /api/projects` (returns 201)
- `GET /api/projects/{id}`
- `DELETE /api/projects/{id}` (returns 204; blocked while `IN_PROGRESS`)
- `POST /api/projects/{id}/start`
- `POST /api/projects/{id}/finish`
- `POST /api/projects/{id}/cancel`

Task routes under `/api/projects/{id}/tasks`:
- `POST` (add, returns 201), `DELETE` (remove, body `task_ids`)
- `PATCH /complete`, `PATCH /cancel` (body `task_ids`), `PATCH /complete-all`

System routes (outside `/api`): `GET /health` (200 when the database answers, 503 with `"status": "degraded"` otherwise) and `GET /hello`.

## Tests

- Integration tests use `httpx.AsyncClient` with `ASGITransport`, so no live server is needed.
- `tests/conftest.py` gives every test a fresh `sqlite:///:memory:` database (`StaticPool`) through an autouse fixture, and resets the repository with `set_repository()`.
- Tests may seed state directly with the helpers in `tests/seeds.py` (`seed_project`, `seed_projects`) instead of going through HTTP.
- Task operations require the project to be `IN_PROGRESS`; tests that need that state must start the project first.
- Unit tests are split by concern: `tests/unit/domain/` for entity behaviour and `tests/unit/adapters/` for adapter mapping.
