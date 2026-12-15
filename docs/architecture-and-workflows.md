# Architecture & Core Workflows

This document explains how **Concave Insights — Custom Survey System** works end to end, from authoring plain-text questionnaires to concurrency-safe survey completion and standardized dataset exports.

---

## 1. System Architecture

```mermaid
flowchart LR
    subgraph Client["Angular 18 SPA (frontend/)"]
        AdminUI["Admin & Researcher Portal (Upload, Dashboard, Analytics, Export)"]
        RespUI["Mobile-First Respondent UI (Question Renderer, Back/Next, Language Toggle)"]
    end

    subgraph API["FastAPI Backend (/api)"]
        Auth["Auth Router (/auth/login, /auth/me)"]
        Surveys["Surveys Router (Validate, Create, Approve, Clone)"]
        RespAPI["Respondent Router (/session, /answer, /back, /join)"]
        DashAPI["Dashboard, Dropoff, Analytics & Export Routers"]
        Parser["Parser & Line-Aware Validator"]
        Logic["Logic Engine (show-if, skip-to, piping, rotation)"]
        Svc["Survey Service (Lazy Close, Quotas, Row-Lock Completion)"]
    end

    subgraph DB["Relational Database (SQLAlchemy 2.x + Alembic)"]
        Tables["surveys, survey_versions, quotas, respondents, answers, answer_options, respondent_terminations, admin_users"]
    end

    AdminUI -->|"Bearer JWT"| Auth
    AdminUI -->|"Bearer JWT"| Surveys
    AdminUI -->|"Bearer JWT"| DashAPI
    RespUI -->|"Participation Token"| RespAPI

    Surveys --> Parser
    RespAPI --> Logic
    RespAPI --> Svc
    DashAPI --> Svc

    Auth --> Tables
    Surveys --> Tables
    RespAPI --> Tables
    DashAPI --> Tables
```

### Codebase Module Map
- **FastAPI Entry & Lifespan:** [backend/app/main.py](../backend/app/main.py) — configures `lifespan` (Alembic migrations + idempotent seeding), CORS middleware, `/api` routers, and Angular static/SPA fallback.
- **Configuration & DB Session:** [backend/app/core/config.py](../backend/app/core/config.py), [backend/app/core/database.py](../backend/app/core/database.py) — environment-driven SQLAlchemy engine (`MySQL` or `PostgreSQL`), `SessionLocal`, and `get_db()`.
- **Auth & RBAC:** [backend/app/core/security.py](../backend/app/core/security.py) — `bcrypt` password hashing, HS256 JWT tokens, `get_current_user`, and `require_role`.
- **DSL Parser & Validator:** [backend/app/parser/parser.py](../backend/app/parser/parser.py), [backend/app/parser/validator.py](../backend/app/parser/validator.py), [backend/app/parser/conditions.py](../backend/app/parser/conditions.py).
- **Runtime Logic Engine:** [backend/app/engine/logic.py](../backend/app/engine/logic.py).
- **Survey Services & Exports:** [backend/app/services/survey_service.py](../backend/app/services/survey_service.py), [backend/app/services/export_service.py](../backend/app/services/export_service.py).
- **Frontend:** [frontend/src/app/](../frontend/src/app/) — standalone Angular 18 components, Angular Material UI, JWT interceptor, and route guards.

---

## 2. Survey Authoring, Versioning & Lifecycle Workflow

Surveys move through an immutable versioning pipeline (`DRAFT` → `LIVE` → `CLOSED`) so editing a questionnaire never breaks in-flight respondents.

```mermaid
flowchart TD
    Upload["Researcher uploads .txt or .docx"] --> Extract["Extract text (UTF-8 / Latin-1 / DOCX XML)"]
    Extract --> Parse["parse_questionnaire() builds AST"]
    Parse --> Validate["validate_questionnaire_ast() checks rules"]
    Validate -->|"Errors found"| Reject["HTTP 400 with line number + message"]
    Validate -->|"Valid"| Draft["Create Survey (DRAFT) + SurveyVersion v1 (DRAFT)"]

    Draft --> Preview["Admin creates Test Session (is_test=true, excluded from metrics)"]
    Draft --> Approve["Admin approves version (/versions/{id}/approve)"]
    Approve --> Freeze["Freeze SurveyVersion (APPROVED), sync Quota rows, set 15-day deadline, Survey = LIVE"]

    Freeze --> UploadV2["Upload v2 (DRAFT) while v1 stays LIVE"]
    UploadV2 --> Approve
    Freeze --> Clone["POST /surveys/{id}/clone -> New DRAFT survey with fresh slug"]
    Freeze --> Close["Lazy close on TARGET / DEADLINE or manual ADMIN close -> Survey = CLOSED"]
```

### Key Design Guarantees
- **Version Pinning:** A respondent's `survey_version_id` is pinned on their first answer in `submit_answer()` ([backend/app/routers/respondent.py](../backend/app/routers/respondent.py)). If an admin later approves v2, active respondents continue on v1 while new joins receive v2.
- **Test Isolation:** Preview tokens created via `/surveys/{id}/test-session` set `is_test=True`. Every dashboard tally, quota counter, analytics metric, quality flag, and export excludes `is_test=True`.
- **Lazy Auto-Close:** `check_and_lazy_close()` checks `deadline_at` and `completed_count >= survey.target` on survey interactions and transitions `status` to `CLOSED` with `closed_reason` (`DEADLINE` or `TARGET`) without requiring a background cron job.

---

## 3. Respondent Session, Screener & Back-Navigation Flow

```mermaid
flowchart TD
    Join["POST /surveys/{slug}/join or Batch Token"] --> LazyClose["check_and_lazy_close()"]
    LazyClose -->|"Survey CLOSED"| ClosedUI["Screen: Survey closed"]
    LazyClose -->|"Survey LIVE"| Session["GET /respondent/{token}/session"]

    Session --> Reopen{"Already COMPLETED or TERMINATED?"}
    Reopen -->|"COMPLETED"| DoneUI["Screen: Already completed"]
    Reopen -->|"TERMINATED"| TermUI["Screen: Not eligible (hides reason if silent=true)"]
    Reopen -->|"Active"| Render["Assign rotation arm (AB/BA), resolve piping & matrix shuffle -> QuestionView"]

    Render --> Submit["POST /respondent/{token}/answer"]
    Submit --> SaveAns["validate_answer() + autosave Answer & AnswerOption rows"]
    SaveAns --> QuotaChk{"check_quota_available() (single + nested)"}
    QuotaChk -->|"Full"| TermFinal["Mark TERMINATED + RespondentTermination -> Not eligible"]
    QuotaChk -->|"OK"| Screener{"Consent=No or terminate-on match?"}

    Screener -->|"Consent=No"| TermFinal
    Screener -->|"terminate-on match"| LogTerm["Log RespondentTermination & rebuild chained reason"]
    Screener -->|"Pass"| NextQ["get_next_question_info() (show-if, skip-to)"]
    LogTerm --> NextQ

    NextQ -->|"should_terminate"| TermFinal
    NextQ -->|"Next question exists"| Advance["Update current_question_id & append path -> Next Question"]
    NextQ -->|"End of survey (next_q is None)"| Complete["complete_survey_with_lock(resp.id, db)"]

    Render --> Back["POST /respondent/{token}/back"]
    Back --> Prune["Pop prev_qid from path, delete downstream Answer & RespondentTermination rows"]
    Prune --> Rebuild["rebuild_termination_reason(); reset TERMINATED -> IN_PROGRESS"]
```

### Why `AnswerOption` Exists Alongside `Answer.answer_value` (JSON)
- `answers.answer_value` stores flexible JSON payloads (strings, arrays for `multi`, row-to-column maps for `matrix`).
- `answer_options` normalizes categorical choices (`single`, `dropdown`, `yesno`, `consent`, `multi`) into indexed `(answer_id, question_id, option_value)` rows. This enables fast relational `JOIN` + `GROUP BY` queries for single quotas, **nested cross-tab quotas** (`question_id + value` AND `question_id_2 + value_2`), and dashboard counts without JSON scans.

---

## 4. Concurrency-Safe Completion (`complete_survey_with_lock`)

When two respondents reach the end of a survey simultaneously, naive "count then insert" logic can overshoot `survey.target` or a `Quota.target`. `complete_survey_with_lock()` in [backend/app/services/survey_service.py](../backend/app/services/survey_service.py) serializes capacity checks under a database row lock:

```mermaid
sequenceDiagram
    participant T1 as Thread 1 (Respondent A)
    participant T2 as Thread 2 (Respondent B)
    participant DB as MySQL InnoDB / PostgreSQL

    Note over T1,T2: Survey has target=1, status=LIVE, 0 completed
    T1->>DB: SELECT ... FROM surveys WHERE id=... FOR UPDATE
    T2->>DB: SELECT ... FROM surveys WHERE id=... FOR UPDATE (waits for lock)

    T1->>DB: Open short-lived read_db -> COUNT(COMPLETED)=0, quota_counts
    T1->>DB: Mark Resp A = COMPLETED, Survey = CLOSED (TARGET)
    T1->>DB: COMMIT (releases row lock)

    DB-->>T2: Lock acquired (populate_existing refreshes Survey status=CLOSED)
    T2->>DB: Sees survey.status != LIVE (and read_db sees COUNT=1 >= 1)
    T2->>DB: Mark Resp B = TERMINATED ("Target full"), COMMIT
```

### Why `read_db` Is Used After Acquiring the Row Lock
1. **MySQL InnoDB (`REPEATABLE READ`) MVCC behavior:** If any `SELECT` ran earlier on `db` (such as reading `Respondent` or `Answer` inside `submit_answer`), MySQL pins the transaction's MVCC snapshot at that first read. Even after waiting on `SELECT ... FOR UPDATE`, a plain `SELECT COUNT(*)` on the same session `db` would still read the stale pre-commit snapshot (`0` instead of `1`).
2. **PostgreSQL compatibility:** PostgreSQL forbids `SELECT ... FOR UPDATE` / `FOR SHARE` on aggregate queries (`COUNT`, `GROUP BY`, `DISTINCT`). Opening a short-lived `Session(bind=bind)` *after* holding the `Survey` row lock (falling back to `db` for SQLite `StaticPool` unit tests) starts a fresh snapshot that sees all prior committed completions on both MySQL `REPEATABLE READ` and PostgreSQL `READ COMMITTED`.

---

## 5. Database & Deployment Topology

| Environment | Database Engine | Driver / Configuration |
| :--- | :--- | :--- |
| **Production (Render + Vercel)** | **Neon PostgreSQL** | `DATABASE_URL` env var (`postgresql+psycopg2://...`) |
| **Docker Compose** | **MySQL 8.0** | `mysql:8.0` service in [docker-compose.yml](../docker-compose.yml) |
| **Local Default** | **MySQL (`survey_db`)** | `mysql+pymysql` fallback in [backend/app/core/config.py](../backend/app/core/config.py) |
| **Automated Tests (`pytest`)** | **MySQL 8.0 (`survey_test`) + SQLite** | [conftest.py](../backend/tests/conftest.py) uses MySQL `survey_test`; [test_auth_and_surveys.py](../backend/tests/test_auth_and_surveys.py) overrides `get_db` with `sqlite:///:memory:` |
| **CI (GitHub Actions)** | **MySQL 8.0** | [.github/workflows/ci.yml](../.github/workflows/ci.yml) (`ubuntu-latest` + `mysql:8.0` service) |
