# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `bb168fb` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
note pad is a generated two-application project from the Quorq AI SDLC platform: a React 19 + Vite single-page frontend with fully approved, reviewed screens running on seeded sample data, and a FastAPI 0.115 backend that currently only exposes a health check and a stub auth flow (no approved backend architecture existed yet when this repo was generated). The backend uses SQLAlchemy models with Alembic migrations against PostgreSQL in production/tests (SQLite by default locally), and the frontend talks to it through a generated openapi-fetch client.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for Vite 6 / React 19 tooling, used by frontend/package.json scripts)
- npm
- Python 3.12 (matches backend/Dockerfile base image)
- pip
- PostgreSQL 16 (required for backend pytest per TESTING.md; SQLite is used by default for local dev/e2e)
- Docker and Docker Compose (optional, to run the Postgres service in docker-compose.yml)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository.
2. Copy the example environment file if needed: cp .env.example .env (at the repo root) and adjust values such as DATABASE_URL / ALLOWED_ORIGINS for your environment.
3. Backend: cd backend && pip install -r requirements.txt
4. (Optional) Start PostgreSQL with Docker: docker compose up -d db (from the repo root, uses docker-compose.yml)
5. Backend: run the API with uvicorn app.main:app --reload (it runs Alembic migrations and seeding on startup via the lifespan hook in app/main.py)
6. Frontend: cd frontend && npm install
7. Frontend: npm run dev to start the Vite dev server (CORS defaults in app/main.py allow http://localhost:5173)
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend dev | `uvicorn app.main:app --reload` | Runs the FastAPI backend locally with auto-reload (run from backend/, after pip install). |
| frontend dev | `npm run dev` | Starts the Vite development server for the React SPA. |
| frontend build | `npm run build` | Bundles the frontend with Vite (does not typecheck). |
| frontend typecheck | `npm run typecheck` | Runs tsc --noEmit over the frontend source. |
| frontend preview | `npm run preview` | Serves the production build locally. |
| db up | `docker compose up -d db` | Starts the PostgreSQL 16 container defined in docker-compose.yml. |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `backend` | FastAPI service: app code, Alembic migrations, tests, scripts, Dockerfile. |
| `backend/app` | Application package: main.py entrypoint, models.py (SQLAlchemy), schemas.py (Pydantic ApiModel), auth.py, database.py, seed.py, routers/. |
| `backend/alembic` | Alembic migration environment and versioned migration scripts (versions/) that define the database schema. |
| `backend/tests` | Pytest test suite, split into unit/ and integration/ (e.g. test_auth.py, test_health.py). |
| `backend/scripts` | Utility scripts: export_openapi.py (generates the OpenAPI doc for the frontend) and smoke.py. |
| `frontend` | Vite + React SPA: source, API client, E2E tests, build/lint/test config. |
| `frontend/src` | Application source: blocks/ (UI components), api/ (generated client and schema), lib/ (api helpers, icons, navigation, ui). |
| `frontend/e2e` | Playwright end-to-end specs and support helpers. |
| `.devcontainer` | VS Code/Codespaces devcontainer configuration. |
| `.quorq` | Quorq platform metadata (handoff.json) for this generated project. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend Pydantic models extend a shared ApiModel (app/api_model.py) so all API JSON uses camelCase while Python code stays snake_case.
- One FastAPI router per architecture component that owns endpoints (backend/app/routers/, plus auth.py); unimplemented routes return a typed StubResponse rather than erroring.
- Database schema is managed exclusively through Alembic migrations (backend/alembic/versions/), never via SQLAlchemy create_all.
- Backend lint/format via ruff (ruff.toml); frontend lint/format via ESLint (eslint.config.js) and Prettier (.prettierrc).
- Frontend component tests live beside the code they cover and run under Vitest with jsdom; Playwright E2E specs live separately under e2e/.
- DATABASE_URL and ALLOWED_ORIGINS are read from the environment, with sqlite:///./app.db and localhost:5173 as local defaults respectively.
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `pytest` | Runs the backend pytest suite (tests/); requires PostgreSQL, see TESTING.md. Writes a JUnit report to reports/junit/pytest.xml. |
| backend lint | `ruff check .` | Lints the backend Python code. |
| backend format check | `ruff format .` | Formats backend Python code with ruff. |
| frontend unit tests | `npm run test` | Runs Vitest component tests with coverage reporting; writes JUnit output to reports/junit/vitest.xml. |
| frontend e2e tests | `npm run test:e2e` | Runs Playwright acceptance tests from e2e/; boots the backend (via .venv) and the built frontend locally unless E2E_BASE_URL is set. |
| frontend e2e browser install | `npm run test:e2e:install` | Installs the Chromium browser Playwright needs before running test:e2e. |
| frontend lint | `npm run lint` | Runs ESLint over the frontend app; this is the gate the platform runs during development. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend fails to start with an error about alembic.ini being missing. | Ensure alembic.ini and the alembic/ directory are present beside backend/app (they ship together in the Dockerfile and repo); prepare_database() in app/main.py requires both. |
| Frontend calls to the API are blocked by CORS in the browser. | Set the ALLOWED_ORIGINS environment variable (comma-separated) for the backend to include the frontend's origin; locally it already defaults to http://localhost:5173 and http://127.0.0.1:5173. |
| pytest fails or behaves unexpectedly against the default SQLite database. | Point DATABASE_URL at a PostgreSQL 16 instance before running pytest, as described in TESTING.md; the default sqlite:///./app.db is for local dev/e2e convenience only. |
| npm run test:e2e cannot start the backend web server. | Create a Python virtualenv at backend/.venv and install backend/requirements.txt into it beforehand, since playwright.config.ts invokes backend/.venv/bin/python directly. |
<!-- sdlc:auto:end troubleshooting -->
