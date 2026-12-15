# FastAPI & API Layer Walkthrough

This guide documents how **FastAPI** is structured in `backend/app/`, covering request lifecycle, dependency injection, Pydantic v2 validation, authentication/RBAC, sync vs. async execution, and testing.

---

## 1. Application Entry Point & Startup Lifecycle

In [backend/app/main.py](../backend/app/main.py):
- **FastAPI instance:** Exposes OpenAPI schema at `/openapi.json`, Swagger UI at `/docs`, and ReDoc at `/redoc`.
- **Lifespan context manager (`@asynccontextmanager async def lifespan(app)`):**
  1. Runs `alembic upgrade head` (via `alembic.config.Config("alembic.ini")`), falling back to `Base.metadata.create_all(bind=engine)` if needed.
  2. Calls `seed_database()` to ensure default admin/researcher users and sample studies exist idempotently.
- **CORS (`CORSMiddleware`):** Allows requests from the Angular frontend (`http://localhost:4200`, etc.).
- **Router Mounting:** Mounts six `APIRouter` modules under `/api`:
  - `/api/health` ([health.py](../backend/app/routers/health.py)) — executes `SELECT 1` and reports engine type (`PostgreSQL (Neon)` vs `MySQL 8.0`).
  - `/api/auth` ([auth.py](../backend/app/routers/auth.py)) — `/login` and `/me`.
  - `/api/surveys` ([surveys.py](../backend/app/routers/surveys.py)) — file extraction, dry-run validation, survey creation, version upload/approval, status/deadline updates, cloning.
  - `/api/respondent` & `/api/surveys/{slug}/join` ([respondent.py](../backend/app/routers/respondent.py)) — token generation, session resume, answer submission, back-navigation pruning, language toggle.
  - `/api/surveys/{id}/dashboard`, `/dropoff`, `/export` ([dashboard_export.py](../backend/app/routers/dashboard_export.py)) — live KPIs, drop-off funnel, CSV/XLSX downloads.
  - `/api/analytics` ([analytics.py](../backend/app/routers/analytics.py)) — portfolio-level metrics and breakdowns.
- **SPA Fallback (`@app.get("/{full_path:path}")`):** Registered after all `/api` routers so frontend routes serve Angular's `index.html` when static assets are bundled.

---

## 2. Dependency Injection (`Depends`)

FastAPI's `Depends()` powers both database session management and chained role-based access control:

```mermaid
flowchart LR
    Req["Incoming HTTP Request"] --> GetDB["Depends(get_db): opens SessionLocal()"]
    Req --> Bearer["Depends(HTTPBearer): extracts Bearer JWT"]
    Bearer --> CurrUser["Depends(get_current_user): decodes HS256 JWT + loads AdminUser"]
    CurrUser --> Role["Depends(require_role(['admin', 'researcher'])): verifies role"]
    GetDB --> Handler["Route Handler executes"]
    Role --> Handler
    Handler --> Cleanup["finally: db.close() runs after response"]
```

### Key Implementation Details
1. **Per-Request DB Session ([database.py](../backend/app/core/database.py)):**
   `get_db()` is a generator dependency (`yield db` wrapped in `try ... finally: db.close()`). FastAPI injects the session into the route handler and guarantees cleanup even if an `HTTPException` is raised.
2. **JWT Authentication & RBAC ([security.py](../backend/app/core/security.py)):**
   - `HTTPBearer(auto_error=False)` avoids Starlette's default `403` on missing headers so `get_current_user` returns a consistent `401 Unauthorized` with `WWW-Authenticate: Bearer`.
   - Passwords are verified with `bcrypt` (`verify_password`); tokens are signed/verified with `python-jose` (`HS256`, `exp`, `sub`).
   - `require_role(allowed_roles)` is a **dependency factory** returning a closure `role_checker(current_user = Depends(get_current_user))` that raises `403 Forbidden` when a `researcher` attempts an `admin`-only operation (such as approving a version or closing a survey).

---

## 3. Sync `def` vs. `async def` Handlers

- **Why most route handlers are synchronous `def`:**
  SQLAlchemy uses synchronous database drivers (`pymysql` and `psycopg2`). If blocking DB queries ran inside `async def` handlers, they would block the single `asyncio` event loop. Declaring routes as plain `def` tells FastAPI/Starlette to run them in its **AnyIO worker threadpool**, keeping concurrent requests non-blocking across threads.
- **Where `async def` is used:**
  `POST /api/surveys/extract-file` ([surveys.py](../backend/app/routers/surveys.py)) is `async def` because `await file.read()` awaits FastAPI's async `UploadFile` stream before parsing `.txt` or `.docx` bytes.

---

## 4. Request Validation, Response Shaping & Exports

- **Automatic Input Validation:** Request bodies (`BaseModel` subclasses in [backend/app/schemas/](../backend/app/schemas/)), path types (`survey_id: int`), and query constraints (`format: str = Query("csv", pattern="^(csv|xlsx)$")`) are validated before route code executes, returning `422 Unprocessable Entity` on schema errors.
- **ORM-to-Schema Serialization:** Response models like `UserResponse` and `QuotaItem` configure `model_config = ConfigDict(from_attributes=True)` (Pydantic v2) so FastAPI serializes SQLAlchemy ORM models directly while stripping internal columns such as `password_hash`.
- **Binary / File Downloads:** `GET /api/surveys/{survey_id}/export` returns a Starlette/FastAPI `Response` with explicit `media_type` (`text/csv` or `.xlsx` MIME type) and `Content-Disposition: attachment; filename=...` headers.
- **Error Handling:** Domain and state errors raise `HTTPException` (`400`, `401`, `403`, `404`), including structured error payloads (`{"message": ..., "errors": [{"line": ..., "message": ...}]}`) when questionnaire validation fails.

---

## 5. Testing Strategy with FastAPI

- **`TestClient(app)`:** Executes ASGI requests in-process without binding a TCP port. Wrapping it as `with TestClient(app) as c:` (used in [test_mysql_phase_b.py](../backend/tests/test_mysql_phase_b.py)) executes the `lifespan` startup/shutdown hook.
- **`app.dependency_overrides`:** [test_auth_and_surveys.py](../backend/tests/test_auth_and_surveys.py) overrides `get_db` with an in-memory SQLite `StaticPool` session (`app.dependency_overrides[get_db] = override_get_db`) to test auth and survey CRUD without modifying application code, while integration tests in `test_mysql_phase_b.py`, `test_bonus_features.py`, and `test_analytics.py` hit a real MySQL `survey_test` database.
