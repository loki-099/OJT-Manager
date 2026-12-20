# OJT Manager

**An internship and on-the-job training (OJT) tracking platform built with Django 4.2, MySQL 8, and vanilla ES modules—featuring server-verified time tracking, explainable student risk analytics, secure private PDF workflows, and audit-logged exports.**

![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Django 4.2 LTS](https://img.shields.io/badge/Django-4.2%20LTS-092E20?style=flat-square&logo=django&logoColor=white)
![MySQL 8](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bootstrap 5.3](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-166%20passing-10B981?style=flat-square)

[Overview](#overview) · [Screenshots](#screenshots) · [Key Features](#key-features) · [Engineering Highlights](#architecture--engineering-highlights) · [Security](#security-controls) · [Local Setup](#local-setup) · [Demo Accounts](#demo-accounts) · [Testing](#testing--verification) · [Documentation](#documentation)

---

## Overview

Many university internship programs still rely on paper daily time records (DTRs), spreadsheets, and emailed reports—making it hard to verify logged hours or spot trainees falling behind until it is too late.

**OJT Manager** replaces those manual workflows with a centralized, role-based web application that tracks trainees from enrollment through their **300 approved hours**:

- **Students** clock in and out with server-generated timestamps, submit daily task summaries, upload weekly PDF reports, track live progress charts, and download their official OJT summary PDF.
- **Supervisors** activate assigned trainees with validated date ranges, review and approve/reject daily logs (including confirming auto-closed shifts), grade weekly reports, filter an AJAX risk dashboard to identify at-risk students early, and export roster/student records to CSV or PDF.
- **Administrators** provision supervisor accounts and inspect an immutable, read-only audit log through Django Admin.

---

## Screenshots

### Supervisor Dashboard — Risk Analytics & Live Filtered Roster (Light Mode)
![Supervisor dashboard in light mode showing overview metrics, risk distribution doughnut chart, and AJAX-filtered student progress table](docs/supervisor-dashboard.png)

### Supervisor Dashboard — Dark Mode
![Supervisor dashboard in dark mode with theme-synced Chart.js visuals and student risk badges](docs/supervisor-dashboard-dark.png)

### Student Dashboard — Time Tracker, Progress & Weekly Hours
![Student dashboard showing server-synced time tracker, OJT progress bar, Chart.js weekly hours breakdown, recent logs, and weekly report checklist](docs/student-dashboard.png)

### Student Weekly Reports — Validated PDF Upload & Grading Workflow
![Student weekly reports view showing submitted, passed, revise, failed, overdue, and upcoming report weeks with feedback and download actions](docs/student-reports.png)

---

## Key Features

### Role-Based Workflows
| Role | Capabilities |
|---|---|
| **Student** | Self-registration with supervisor selection, one-click clock in/out (no page reload), daily task summaries, inline resubmission of rejected or auto-closed logs, weekly PDF report uploads, live progress bar and Chart.js weekly breakdown, self-service PDF summary export. |
| **Supervisor** | Pending student enrollment and OJT date management, pending log review queue (approve/reject with remarks and auto-close time confirmation), weekly report grading (`PASSED` / `REVISE` / `FAILED`), debounced search & risk-filtered student roster, per-student detail view with risk breakdown, scoped CSV and PDF exports. |
| **Administrator** | Supervisor provisioning via Django Admin and read-only inspection of the security/activity audit log. |

### Automated Timekeeping & Explainable Risk Detection
- **Server-authoritative timestamps:** Clients never submit clock-in or clock-out times; only supervisors can confirm a corrected clock-out time when approving an auto-closed log.
- **Idempotent auto-close (20:00 cutoff):** Unclosed shifts past 20:00 (`Asia/Manila`) automatically close via row-level locking (`select_for_update`), running both lazily on request and via a schedulable management command (`auto_close_logs`).
- **Explainable risk engine:** Dynamically classifies every active trainee as **On Track**, **At Risk**, or **Critical** based on three transparent signals—weekday pace deficit (>10% / >25%), missed weekdays in the last 7 days (≥2 / ≥4), and overdue weekly reports (≥1 / ≥2)—and surfaces the exact triggering reasons in the UI.
- **Responsive UI with light & dark modes:** Built with Bootstrap 5.3, Bootstrap Icons, Chart.js 4, and shared CSS custom properties; verified across desktop (`1200px`), tablet (`768px`), and mobile (`375px`) viewports with accessible status labels and Offcanvas navigation.

---

## Architecture & Engineering Highlights

OJT Manager is intentionally engineered as a clean, zero-build-step server-rendered Django application enhanced with modular vanilla JavaScript (`fetch()` ES modules) communicating with JSON endpoints.

```mermaid
flowchart LR
  Browser["Browser<br/>Bootstrap 5 · ES Modules · Chart.js 4"]
  subgraph Django["Django 4.2 (backend/)"]
    MW["Middleware Pipeline<br/>Security · Session · CSRF · Auth<br/>RateLimit → RBAC → AuditLog"]
    Views["Thin Page & JSON Views"]
    Services["Domain Services Layer<br/>clock · autoclose · review · hours · risk · exports"]
    ORM["Django ORM (Zero Raw SQL)"]
  end
  DB[("MySQL 8<br/>utf8mb4 · 3NF")]
  Files[("private_media/<br/>UUID PDF Storage")]

  Browser -->|HTML / AJAX JSON + X-CSRFToken| MW
  MW --> Views --> Services --> ORM --> DB
  Services --> Files
```

### Notable Engineering Decisions
- **Strict Layered Separation:** URLs route to thin views (auth, input parsing, response shaping), which delegate all business rules, state transitions, and atomic transactions to dedicated service modules (`app/tracking/services/`, `app/reports/services.py`). Templates never execute queries.
- **Computed, Never Stored:** Log durations, approved/pending/remaining hours, progress percentages, weekly aggregates, report due dates, and risk classifications are computed dynamically via Django ORM expressions and service functions—preventing stale denormalized state.
- **Constant-Query Supervisor Dashboard (No N+1):** The supervisor roster endpoint bulk-fetches aggregated hours, logged dates, and submitted report weeks so database query count stays constant regardless of student count (enforced by automated `assertNumQueries` tests).
- **Explicit 3NF Relational Schema:** Normalized MySQL 8 (`utf8mb4`) schema with database-level `UNIQUE` and `CHECK` constraints, `PROTECT` foreign keys, and composite indexes aligned to filter/sort access patterns.

<details>
<summary><strong>View Database Entity-Relationship Diagram (ERD)</strong></summary>

![OJT Manager Database ERD](docs/erd.png)

</details>

<details>
<summary><strong>View Project Structure</strong></summary>

```text
final_lab/
├── backend/
│   ├── manage.py
│   ├── config/                 # Django settings, root URLs, WSGI/ASGI
│   └── app/
│       ├── accounts/           # Custom User model, Student/Supervisor profiles, auth
│       ├── tracking/           # DailyLog, enrollment, clock, auto-close, review, risk
│       │   ├── services/       # Business logic & state machines
│       │   └── management/     # auto_close_logs & seed_demo commands
│       ├── reports/            # WeeklyReport, multi-stage PDF validation, CSV/PDF exports
│       ├── audit/              # Immutable AuditLog model, middleware, auth signals
│       └── core/               # RBAC & rate-limit middleware, HTTP helpers, test runner
├── templates/                  # Server-rendered Django templates & partials
├── static/                     # Shared CSS variables (light/dark) & vanilla ES modules
├── docs/                       # Architecture, API reference, PRD, SRS, ERD, screenshots
├── database_seed.sql           # Optional pre-seeded MySQL snapshot
├── requirements.txt            # Minimal, pinned runtime dependencies
└── .env.example                # Environment variable template
```

</details>

---

## Security Controls

Security was designed into the middleware pipeline, storage layer, and export generators from the ground up:

- **Ordered Custom Middleware:** `RateLimitMiddleware` → `RoleAccessMiddleware` → `AuditLogMiddleware` (runs last to observe final HTTP responses).
- **Rate Limiting:** Fixed-window throttling (`5 req/min` per IP on auth POSTs; `60 req/min` per user/IP on `/api/*`), returning HTTP `429` with `Retry-After` headers and auditing the first over-limit event.
- **RBAC & Anti-Enumeration Scoping:** Unauthenticated page requests redirect with validated `next` URLs while API requests return `401` JSON; wrong-role requests return `403`; cross-supervisor object lookups return `404` rather than `403` to prevent ID enumeration.
- **Multi-Stage Private PDF Validation:** Uploads are checked in strict order—`.pdf` extension → ≤5 MB cap → `%PDF-` magic bytes & `filetype` MIME inspection (never trusting browser `Content-Type`) → structural parse with `pypdf` (≥1 page, unencrypted) → valid OJT week—then stored outside web roots in `private_media/` with randomized UUID filenames and served only via permission-checked attachment downloads (`X-Content-Type-Options: nosniff`).
- **Injection, CSRF & XSS Hardening:**
  - **100% Django ORM** (no `.raw()`, `.extra()`, or string-built SQL—verified by an automated codebase test).
  - **CSRF everywhere:** Zero `@csrf_exempt` endpoints; `CSRF_COOKIE_HTTPONLY = True` with AJAX requests reading the token from `<meta name="csrf-token">`.
  - **XSS-safe rendering:** Auto-escaped Django templates, `escapeHtml`/`textContent` in JS modals and tables, and escaped text in ReportLab PDFs.
  - **CSV formula neutralization:** Exported CSVs include a UTF-8 BOM and prefix cells starting with `=`, `+`, `-`, `@`, `\t`, or `\r` with `'` to neutralize spreadsheet formula injection.
- **Immutable Audit Trail:** Records 14 sensitive events (logins, failed logins, log approvals/rejections, time confirmations, report grading/downloads, exports, access denials, rate limits) with actor, target, IP address, and metadata. Read-only in Django Admin.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.12, Django 4.2 LTS, `python-dotenv` |
| **Database** | MySQL 8.0 (`utf8mb4`, `STRICT_TRANS_TABLES`, `mysqlclient`) |
| **Frontend** | HTML5, CSS3 (custom properties, light/dark themes), Bootstrap 5.3, Bootstrap Icons, Vanilla JS (ES Modules), Chart.js 4 |
| **Documents & Validation** | ReportLab (PDF summary generation), `filetype` (magic-byte MIME detection), `pypdf` (structural PDF validation) |

---

## Local Setup

### Prerequisites
- **Python 3.12**
- **MySQL 8.0** (running locally; ensure the `mysql` CLI is available if using the SQL snapshot option)

### 1. Clone and install dependencies

```powershell
python -m venv venv
$ojtPython = ".\venv\Scripts\python.exe"
& $ojtPython -m pip install -r requirements.txt
Copy-Item .env.example .env
```

*(Run `Copy-Item` on first-time setup only.)*

### 2. Provision the MySQL database and `.env`

In a MySQL admin session, create the schema and local user (including privileges for Django's isolated test database):

```sql
CREATE DATABASE ojt_manager CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'ojt_user'@'localhost' IDENTIFIED BY 'replace-with-a-local-password';
GRANT ALL PRIVILEGES ON ojt_manager.* TO 'ojt_user'@'localhost';
GRANT ALL PRIVILEGES ON test_ojt_manager.* TO 'ojt_user'@'localhost';
```

Update `.env` with a unique `DJANGO_SECRET_KEY` and your local MySQL credentials:

| Variable | Local Setting |
|---|---|
| `DJANGO_SECRET_KEY` | Unique secret key used by Django |
| `DJANGO_DEBUG` | `True` for local development and demo seeding |
| `DJANGO_ALLOWED_HOSTS` | `127.0.0.1,localhost` |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | MySQL database name and credentials |
| `DB_HOST`, `DB_PORT` | `127.0.0.1`, `3306` |
| `SESSION_COOKIE_SECURE` | `False` for local HTTP |
| `TRUST_PROXY_HEADERS` | `False` for direct local connections |

### 3. Run migrations

```powershell
& $ojtPython backend/manage.py migrate
```

### 4. Seed demo data (recommended for evaluation)

**Option A — Generate fresh relative-to-today demo data (recommended):**

```powershell
& $ojtPython backend/manage.py createsuperuser
& $ojtPython backend/manage.py seed_demo
```

`seed_demo` (idempotent; requires `DJANGO_DEBUG=True`) creates 2 supervisors, 10 students covering every enrollment and risk state, sample daily logs, and private PDF files relative to today's date. If the default usernames already exist, pass `--namespace demo` to seed `demo_supervisor1`, `demo_student1`, etc.

<details>
<summary><strong>Option B — Import the SQL snapshot instead</strong></summary>

After running migrations on an empty database, import `database_seed.sql` and restore the referenced private PDF files:

```powershell
cmd /c "mysql -h 127.0.0.1 -u ojt_user -p ojt_manager < database_seed.sql"
& $ojtPython backend/manage.py seed_demo
& $ojtPython backend/manage.py createsuperuser
```

*Note: Snapshot dates reflect when the dump was created. Use Option A for risk indicators relative to today.*

</details>

### 5. Launch the development server

```powershell
& $ojtPython backend/manage.py runserver
```

Open **http://127.0.0.1:8000/** in your browser. Use the navbar moon/sun toggle to switch between light and dark themes.

---

## Demo Accounts

All seeded accounts share the local demo password **`Demo@12345`** (prepend `demo_` if seeded with `--namespace demo`):

| Username | Role | Scenario Demonstrated |
|---|---|---|
| `supervisor1` | Supervisor | Manages `student1`–`student8` (enrollment, log review, grading, risk table, exports) |
| `supervisor2` | Supervisor | Manages `student9`–`student10` (demonstrates cross-supervisor isolation / `404` scoping) |
| `student1` | Student | `PENDING` enrollment (blocked from clocking in or uploading reports) |
| `student2` | Student | `ACTIVE` — **On Track** |
| `student3` | Student | `ACTIVE` — **At Risk** |
| `student4` | Student | `ACTIVE` — **Critical** |
| `student5` | Student | `ACTIVE` — **Completed** (≥300 approved hours) |
| `student6` | Student | `ACTIVE` — Mixed approved, pending, rejected, and auto-closed logs |

---

## Testing & Verification

The project includes **166 automated tests** executed via Django's `TestCase` against MySQL, covering authentication, RBAC, enrollment, clock-in/out, auto-close idempotency, review state transitions, ORM hour aggregation, risk boundaries, constant query counts, PDF upload security, rate limiting, audit logging, XSS/CSRF/ORM-only checks, and CSV/PDF exports.

```powershell
& $ojtPython backend/manage.py check
& $ojtPython backend/manage.py test
```

Run targeted test modules individually:

```powershell
& $ojtPython backend/manage.py test app.accounts
& $ojtPython backend/manage.py test app.tracking.tests.test_risk
& $ojtPython backend/manage.py test app.audit app.core.tests.test_ratelimit
& $ojtPython backend/manage.py test app.reports.tests.test_exports
```

> **Scheduled Auto-Close:** Auto-close executes lazily on relevant requests, and can also be run on a schedule via `backend/manage.py auto_close_logs` (for example, every 15 minutes in Windows Task Scheduler or cron).

---

## Documentation

| Document | Contents |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System design, layering rules, middleware order, schema, algorithms, and security model |
| [docs/API.md](docs/API.md) | Complete JSON API & CSV/PDF export endpoint contracts |
| [docs/PRD.md](docs/PRD.md) | Product requirements, business rules (`BR-01`–`BR-18`), and risk specification |
| [docs/SRS.md](docs/SRS.md) | Software requirements specification |
| [docs/Phases.md](docs/Phases.md) | Incremental delivery plan and acceptance checklist |
| [docs/erd.png](docs/erd.png) | Database entity-relationship diagram |

---

## Scope & Known Limitations

- **Deployment target:** Verified for local deployment on Django's development server with MySQL 8; rate limiting uses Django's in-process `LocMemCache` (per server process; swap to a shared backend such as Redis for multi-worker production deployments).
- **Calendar model:** Risk pace and missed-day metrics evaluate Monday–Friday weekdays without a regional holiday calendar.
- **Notifications & password resets:** Email delivery is intentionally excluded from scope; administrators handle account resets through Django Admin.
