id:: 6b1a48db-26e5-407e-8c49-7f05feef2d89

- ## Preface
  - [Custom rules](https://bob.ibm.com/docs/shell/configuration/bobshell-custom-rules) influence how Bob Shell responds to your requests in the terminal environment, aligning output with your specific preferences and project requirements. You can control coding style, documentation approach, and decision-making processes.
  - Bob Shell supports two rule scopes that determine where your rules apply:
    - **Global rules**: Apply automatically across all your projects
    - **Workspace rules**: Apply only within your current project
  - Bob Shell combines rules from multiple sources in this order:
    - Global rules (`~/.bob/rules/`)
    - Workspace rules (`<project>/.bob/rules/`)
- ## Bob Shell Rules
  - ### Global Rules
    - Use global rules for personal or organization-wide standards.
    - ```
      ~/.bob/
      └── rules/              # Global rules
          └── coding-style.md
      ```
  - ### Workspace Rules
    - Use workspace rules for project-specific requirements.
    - Workspace rules can override global rules.
    - ```
      <proejct>/
      └── .bob/
          ├── rules/              # General rules
          │   └── coding-style.md
          └── rules-agent/        # Agent mode rules
              └── typescript.md
      ```
    - Bob Shell loads `AGENTS.md` file as workspace rules for every mode.
    - Workspace rules can override global rules.
  - ### Rule Priority
    - Bob Shell combines rule from multiple sources in this order:
      1. global rules
        1. mode-specific rules (`~/.bob/rules/*.md`)
        2. README for AI coding agent (`~/.bob/AGENTS.md`)
        3. general rules (`~/.bob/rules-<mode-slug>/*.md`)
      2. workspace rules
        1. mode-specific rules (`<project>/.bob/rules-<mode-slug>/*.md`)
        2. README for AI coding agent `AGENTS.md`
          1. project context (in `<project>/`)
          2. component-specific context (in subdirectories beneath `<project>/`)
        3. general rules (`<project>/.bob/rules/*.md`)
    - File behvior
      - **Recursive reading**: Bob Shell reads all files in rules directories, including subdirectories
      - **Alphabetical order**: Files process in alphabetical order by filename
      - **Automatic filtering**: Excludes cache files (`.DS_Store`, `*.bak`, `*.cache`, `*.log`, `*.tmp`, `Thumbs.db`)
      - **Symbolic links**: Supported with maximum depth of 5
      - **Empty files**: Silently skipped
- ## `AGENTS.md` in Bob Shell
  - [Start a project in Bob Shell](https://bob.ibm.com/docs/shell/tutorials/start-a-project)
  - The Bob Shell `/init` command scans a project and generates a structured summary file called `AGENTS.md` that Bob uses as persistent context in every conversation. The `/init` command is how you give Bob knowledge about a project's structure, conventions, and codebase, without requiring Bob to re-read every file at the start of each interaction.
  - Large language models are stateless. Each new conversation starts with no memory of previous interactions. Without explicit project context, Bob must discover the codebase with every new interaction, which is inefficient and becomes impractical at scale.
  - With Bob Shell 2.1.0, the `/init` command creates the following `AGENTS.md` files for projects that have only the built-in modes (Agent, Plan, and Ask):
    - `<project>/AGENTS.md` — Workspace root `AGENTS.md`
    - `<project>/.bob/rules-agent/AGENTS.md` — `AGENTS.md` for the Agent mode
    - `<project>/.bob/rules-plan/AGENTS.md` — `AGENTS.md` for the Plan mode
    - `<project>/.bob/rules-ask/AGENTS.md` — `AGENTS.md` for the Ask mode
  - `AGENTS.md` files typically contains the following components:
    - Project overview and purpose
    - Directory structure and key file locations
    - Technology stack and dependencies
    - Architectural patterns and conventions
    - Development workflows
- ## The [Galaxium Travels](https://github.com/IBM/galaxium-travels) demo code
  - ### Workspace Root `AGENTS.md`
    - This file provides guidance to agents when working with code in this repository.
    - #### Project Overview
      - Galaxium Travels is an interplanetary flight booking system with two separate sub-projects:
      - **`booking_system_backend/`** — Python FastAPI + SQLite (also exposes an MCP server)
      - **`booking_system_frontend/`** — React 19 + TypeScript + Vite + Tailwind CSS
    - #### Commands
      - All backend commands must be run from `booking_system_backend/` with the venv active.
      - All frontend commands must be run from `booking_system_frontend/`.
      - ```
        # Backend
        cd booking_system_backend
        source .venv/bin/activate   # venv lives inside booking_system_backend/.venv
        python server.py            # runs on http://localhost:8080
        
        # Run all backend tests
        pytest
        
        # Run a single backend test file
        pytest tests/test_services.py
        
        # Run a single backend test by name
        pytest tests/test_services.py::TestClassName::test_function_name
        
        # Frontend
        cd booking_system_frontend
        npm run dev        # http://localhost:5173
        npm run build      # tsc -b && vite build
        npm run lint       # eslint
        
        # Start both together from project root
        ./start.sh
        ```
    - #### Backend Architecture
      - **`server.py`** — single file: defines both FastAPI REST routes AND an MCP server (`FastMCP`). MCP is mounted at `/mcp`. **MCP tools use `SessionLocal()` directly (not `Depends(get_db)`); REST endpoints use `Depends(get_db)`.**
      - **`services/`** — business logic (`booking.py`, `flight.py`, `user.py`). Service functions return `SomeOut | ErrorResponse` — never raise exceptions; callers check the return type.
      - **`models.py`** — SQLAlchemy ORM models. `datetime` columns are stored as `String` (ISO format), not native DateTime.
      - **`db.py`** — SQLite at `booking.db`. `SessionLocal` is importable for direct use in MCP tools; `get_db` is a FastAPI dependency yielding the same session.
      - **`seed.py`** — clears and re-seeds on every server start (called in lifespan). Tests patch this via `monkeypatch.setattr(server, "seed", lambda: None)`.
      - Pydantic schemas use `class Config: from_attributes = True` (Pydantic v2) and `model_validate(orm_obj)` for ORM → schema conversion.
    - #### Testing (Backend)
      - Tests live in `booking_system_backend/tests/`. `conftest.py` uses an **in-memory SQLite** database with `StaticPool` and patches both `db.SessionLocal` and `server.SessionLocal`. Tests are **not async** — `TestClient` from `httpx` is used. pytest.ini sets `testpaths = tests` so pytest must be run from `booking_system_backend/`.
    - #### Frontend Architecture
      - **`src/services/api.ts`** — single Axios instance. Base URL defaults to `http://localhost:8080`; override with `VITE_API_URL` env var (see `.env.example`). Error responses are normalized to `ErrorResponse` shape by a response interceptor.
      - **`src/types/index.ts`** — single source of truth for all types. Frontend types mirror backend Pydantic schemas exactly (snake_case field names).
      - Use `isErrorResponse(response)` from `src/services/api.ts` to discriminate `SomeType | ErrorResponse` unions.
      - **Tailwind custom tokens** (from `tailwind.config.js`): `space-dark`, `space-blue`, `cosmic-purple`, `nebula-pink`, `alien-green`, `solar-orange`, `star-white`; gradients `bg-space-gradient`, `bg-cosmic-gradient`; animations `animate-float`, `animate-twinkle`.
    - #### Code Style
      - **Backend:**
        - Service return types use `|` union syntax: `def fn() -> BookingOut | ErrorResponse`
        - Import from sibling modules by name (not relative): `from models import ...`, `from schemas import ...`
        - Error responses always include `error`, `error_code`, and a detailed `details` message string.
      - **Frontend:**
        - All types in `src/types/index.ts` only — no inline type definitions in components.
        - API calls only in `src/services/api.ts` — components never import `axios` directly.
        - No `any` (TypeScript strict via `typescript-eslint` recommended).
  - ### `AGENTS.md` — Plan Mode
    - This file provides guidance to agents when working with code in this repository.
    - #### Architectural Constraints to Respect
      - **MCP server must be instantiated before FastAPI app** — `mcp_app = mcp.http_app()` is called at module level, and the combined lifespan (`@asynccontextmanager async def lifespan`) initialises the DB. Restructuring startup order will break this.
      - **Service layer is stateless and returns unions, not exceptions.** Any new service function must follow the `ReturnType | ErrorResponse` pattern. Raising HTTP exceptions from service layer would break MCP tool compatibility (MCP tools re-raise as generic `Exception`).
      - **Single SQLite file, no migrations.** Schema changes require dropping and re-creating tables (handled by `Base.metadata.create_all`). There is no Alembic or migration framework — forward-only schema changes must be coordinated with `seed.py`.
      - **No shared code between frontend and backend** — types are duplicated intentionally (Python Pydantic schemas + TypeScript interfaces in `src/types/index.ts`). Any schema change must be reflected in both.
      - **Frontend has no auth** — user identity is established by providing name + email (looked up via `/user`). Do not design features that assume session tokens or cookies.
      - The two sub-projects (`booking_system_backend/`, `booking_system_frontend/`) are independent; there is no monorepo tooling (no Nx, Turborepo, etc.). Each has its own dependency management.
  - ### `AGENTS.md` — Agent (Coding) Mode
    - This file provides guidance to agents when working with code in this repository.
    - #### Critical Coding Rules — Backend
      - **Service functions must return `ErrorResponse`, never raise exceptions.** REST endpoints return the `ErrorResponse` object directly (FastAPI serializes it); MCP tools check `isinstance(result, ErrorResponse)` and `raise Exception(result.details or result.error)`.
      - **MCP tools open `SessionLocal()` manually** (no dependency injection). Always use `try/finally: db.close()`.
      - **ORM → Pydantic:** always use `Model.model_validate(orm_obj)` — do NOT call `Model(**orm_obj.__dict__)`.
      - **DateTime stored as String.** `booking_time` is stored and returned as ISO string (not `datetime`). Use `datetime.utcnow().isoformat()` when writing.
      - **Imports are absolute**, not relative: `from models import ...`, `from services import booking`. Never use `from .models import ...`.
      - Adding a new MCP tool requires decorating it with `@mcp.tool()` in `server.py` and placing business logic in the appropriate `services/*.py` file. The MCP server (`mcp`) must be created before the FastAPI `app`.
    - #### Critical Coding Rules — Frontend
      - **All new API types go in `src/types/index.ts` only.** Components import from `'../types'` (the barrel).
      - **All API calls go in `src/services/api.ts` only.** Use the existing `api` axios instance — do not create new axios instances.
      - **Discriminate `T | ErrorResponse` unions with `isErrorResponse()` from `src/services/api.ts`**, not by checking fields manually.
      - **Use Tailwind custom design tokens** (`cosmic-purple`, `space-dark`, etc.) for all UI — do not add raw hex colors inline.
      - Frontend has no test setup — do not add test files without first installing a test framework.
    - #### Critical Coding Rules — Tests (Backend only)
      - Tests run from `booking_system_backend/` directory. `pytest.ini` sets `testpaths = tests`.
      - Run a single test: `pytest tests/test_services.py::TestClass::test_name -v`
      - `conftest.py` patches `seed` to a no-op — do not call `seed()` in tests.
      - Use `db_session` fixture for service-layer tests; use `client` fixture for REST endpoint tests.
  - ### `AGENTS.md` — Ask Mode
    - This file provides guidance to agents when working with code in this repository.
    - #### Key Context for Answering Questions
      - The backend is **both a REST API and an MCP server** in a single process. REST routes and MCP tools share the same business logic in `services/` but wire the DB session differently (FastAPI dependency injection vs. manual `SessionLocal()`).
      - **`seed.py` wipes and re-seeds the database on every server start** — data is not persistent across restarts.
      - The **MCP server endpoint** is `http://localhost:8080/mcp` (mounted into the FastAPI app via `app.mount("/mcp", mcp_app)`). Swagger UI is at `http://localhost:8080/docs`.
      - Frontend API base URL is configured via `VITE_API_URL` env var; falls back to `http://localhost:8080`.
      - `booking.db` (SQLite) is created in `booking_system_backend/` at runtime — it is not committed to the repo.
      - There are no frontend tests; backend tests use an in-memory SQLite database.
      - Booking `status` values: `"booked"`, `"cancelled"`, `"completed"`.