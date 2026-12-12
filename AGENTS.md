# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this is

FastAPI web app that tracks missing audiobooks across series. Users keep a
watch list (series) and a wish list (books), while the app syncs with
Audiobookshelf (their library), Audible (release data), and Audnexus/audimeta
(metadata). Hobby project, no authentication on the UI — it must never be
exposed to the open internet.

## Commands

```bash
uv sync --extra dev                 # install deps (pytest lives in the dev extra)
uv run fastapi dev main.py          # dev server with reload, port 8000
uv run fastapi run main.py          # prod server
uv run --extra dev pytest           # e2e tests (in-memory DB, no external services)
uv run ruff format                  # format
uv run ruff check --fix             # lint (optional autofix)
sh build.sh                         # docker dev container (compose-dev, watch mode)
```

Always use `--extra dev` for pytest; plain `uv run pytest` fails because
pytest is not installed by default.

## Architecture

### Startup (`main.py`)

The `lifespan()` context manager: `readSettings()` → `SQLiteService.create_tables()`
→ `BackgroundTaskManagerService.start()`. Services are module-level globals in
`main.py`; routers get them via `get_db_service()` / `get_background_manager()`
dependency functions.

### Background jobs (`app/services/task_manager.py`)

APScheduler (UTC timezone, in-memory job store) runs three daily jobs:

- **0:00 UTC** `job_refresh_audiobookshelf_data()` — sync Audiobookshelf library (sets `isOwned`)
- **1:00 UTC** `job_refresh_book_metadata()` — enrich books via Audnexus/audimeta
- **2:00 UTC** `job_check_for_new_books()` — check series for new releases via Audible

Jobs read settings fresh on every execution.

### Data flow

```
app/custom_objects/     plain Python domain models (Book, Series, Author, ...)
app/db_models/tables/   SQLModel tables + helpers.py converters (object ↔ row)
app/db_models/views/    SQL views: booksandseries, seriesandcounts
app/response_models/    Pydantic response schemas
app/routers/            FastAPI endpoints
```

### External API 3-module pattern

Each integration under `app/app_helpers/` follows: `*_api.py` (HTTP client) →
`*_functions.py` (business logic) → `*_helpers.py` (custom object conversion).

- **audibleapi** — `audible` library, auth file `config/audible_auth` (created from the Settings page)
- **audiobookshelf** — REST, needs url/api_key/library_id from `config/settings.toml`
- **audnexus / audimeta** — free metadata APIs; retries via `tenacity` in `app/app_helpers/rest_handler/methods.py`

### Routers

- Pages: `app/routers/pages/*` — HTML via Jinja2, router has `include_in_schema=False`
- API: `app/routers/api/*` — JSON, router prefix `/api`

**New routers must be registered in `main.py`** or they silently do nothing.

## Configuration

- Config dir: `CONFIG_DIR` env var, default `<project>/config`
- Overrides: `SETTINGS_FILE`, `AUDIBLE_AUTH_FILE`, `ALLOWED_ORIGINS`
  (default `http://localhost:8000,http://127.0.0.1:8000`)
- `readSettings()` reads `settings.toml` fresh on each call and auto-creates a
  default file if missing

## Conventions

- Naming: `snake_case` files/columns, `camelCase` methods, `PascalCase` classes
- Adding a field: custom object → DB table + `tables/helpers.py` converters → response model
- DB access: SQLModel `Session` + `select()`/`where()`; complex reads go through the views
- Errors: raise `ValueError` with a message; the REST helper catches and retries failed requests
- All external calls are async (`aiohttp`, `audible.AsyncClient`)

## Gotchas

- **Destructive admin endpoints**: `GET /api/database/resetdb` and
  `GET /api/database/import` drop all tables first. Import/export use the fixed
  path `config/db_dump.json`.
- `app/routers/api/authors_api.py` is an empty stub: no routes, not registered
  in `main.py`. Don't assume it works; the "author/narrator detail lists"
  feature does not exist yet.
- `tests/e2e/conftest.py` patches `get_db_service` on each router module
  individually — a new router module with its own getter must be added there.
- The repo was transferred from `tupcakes/audibleismissing`; use
  `audibleismissing/audibleismissing` in links.
- `.github/copilot-instructions.md` holds similar guidance for GitHub Copilot;
  keep it in sync if you change architecture facts here.

## Key files

- `main.py` — lifespan, CORS, static mount, router registration
- `app/services/sqlite.py` — DB engine, table/view creation, JSON import/export
- `app/services/task_manager.py` — scheduler and daily jobs
- `app/custom_objects/settings.py` — settings file handling
- `app/app_helpers/rest_handler/methods.py` — HTTP client wrapper with retries
- `tests/e2e/test_main_endpoints.py` — e2e coverage for pages and API
