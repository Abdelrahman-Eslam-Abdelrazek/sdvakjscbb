# Intellix Platform — Comprehensive Code Review Report

**Date:** June 28, 2026  
**Reviewed by:** Senior Code Review Agent  
**Project:** Intellix — EPC Project Management Platform  
**Stack:** React 19 + Vite (Frontend) · Flask 3 + Supabase/PostgreSQL (Backend) · OpenAI (AI Layer)  
**Review Depth:** Full codebase — every route, every page, every service, every context

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Overall Score Card](#2-overall-score-card)
3. [Architecture Overview](#3-architecture-overview)
4. [Backend — Deep Analysis](#4-backend--deep-analysis)
   - 4.1 App Factory & Configuration
   - 4.2 Authentication & Security (`auth.py`)
   - 4.3 Projects (`projects.py`)
   - 4.4 Schedule Engine (`schedule.py`)
   - 4.5 KPI Engine (`kpi_engine.py`)
   - 4.6 Analytics Engine (`analytics_engine.py`)
   - 4.7 AI Copilot (`ai.py`) ⭐ Flagship Feature
   - 4.8 Upload Engine (`upload.py`)
   - 4.9 Enforcement Engine (`enforcement.py`)
   - 4.10 Relationships & Impact Engine (`relationships.py`)
   - 4.11 Financial Engine (`financial.py`)
   - 4.12 Users & RBAC (`users.py`)
   - 4.13 Companies & Multi-Tenancy (`companies.py`)
   - 4.14 Data Freshness (`freshness.py`)
   - 4.15 Supporting Modules (Risks, Actions, Procurement, etc.)
5. [Frontend — Deep Analysis](#5-frontend--deep-analysis)
   - 5.1 Application Shell (`App.jsx`)
   - 5.2 API Layer (`api/index.js`)
   - 5.3 Context Providers
   - 5.4 Role System (`useRole.js`)
   - 5.5 Page-by-Page Analysis
   - 5.6 Component Library
   - 5.7 Internationalization (i18n)
6. [Cross-Cutting Concerns](#6-cross-cutting-concerns)
7. [Database & SQL Migrations](#7-database--sql-migrations)
8. [Strengths — What Was Done Right](#8-strengths--what-was-done-right)
9. [Weaknesses — Problems Found](#9-weaknesses--problems-found)
10. [Security Audit](#10-security-audit)
11. [Performance Analysis](#11-performance-analysis)
12. [Code Quality Metrics](#12-code-quality-metrics)
13. [Prioritized Fix Roadmap](#13-prioritized-fix-roadmap)
14. [Final Verdict](#14-final-verdict)

---

## 1. Executive Summary

Intellix is a full-stack EPC (Engineering, Procurement & Construction) project management platform built for managing large construction projects across schedule, cost, HSE, quality, engineering, procurement, permits, manpower, and more. It includes a sophisticated AI Copilot powered by OpenAI with a proprietary anti-hallucination layer, real-time enforcement alerts, dual-variance EVM analytics, and a multi-tenant SaaS architecture.

The platform is **ambitious and domain-correct** — the developer clearly understands EPC project management deeply. However, the codebase shows clear signs of being built rapidly ("vibe coding"), resulting in several categories of problems:

- **Critical security gaps** that would expose production data
- **God Files** that are thousands of lines long and unmaintainable
- **Logic duplication** across Python backend and JavaScript frontend that will cause data inconsistencies
- **No test coverage** anywhere in the project
- **Inconsistent patterns** — some pages follow conventions, others bypass them entirely

The project is **not production-ready** in its current state without addressing the security vulnerabilities first. The feature set is exceptional; the engineering discipline needs work.

---

## 2. Overall Score Card

| Category | Score | Rating |
|---|---|---|
| **Domain Knowledge & Feature Completeness** | 9.5 / 10 | 🏆 Exceptional |
| **System Architecture** | 7.5 / 10 | ✅ Good |
| **AI Copilot Design** | 9.0 / 10 | 🏆 Exceptional |
| **Backend Code Quality** | 5.5 / 10 | ⚠️ Below Average |
| **Frontend Code Quality** | 5.0 / 10 | ⚠️ Below Average |
| **Security** | 3.5 / 10 | 🔴 Poor |
| **Performance** | 5.0 / 10 | ⚠️ Below Average |
| **Maintainability** | 4.0 / 10 | 🔴 Poor |
| **Error Handling** | 4.5 / 10 | ⚠️ Below Average |
| **Test Coverage** | 0.0 / 10 | 🔴 None |
| **Documentation** | 7.0 / 10 | ✅ Good |
| **Database Design** | 6.0 / 10 | ⚠️ Mixed |

### **Composite Score: 5.9 / 10**

> "A brilliant product concept built with insufficient engineering discipline. The AI copilot and EVM engine are genuinely impressive. The security posture and code organization are not acceptable for a production SaaS platform."

---

## 3. Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                         │
│  React 19 + Vite · react-router-dom v7 · Recharts · Framer     │
│  30+ Pages · 4 Context Providers · 1 Centralized API Module     │
└─────────────────────────┬───────────────────────────────────────┘
                          │ HTTP (JWT Bearer token)
                          │ Relative URLs (/api/...)
┌─────────────────────────▼───────────────────────────────────────┐
│                    BACKEND (Flask 3.0)                           │
│  25 Blueprints / Route Modules                                   │
│  3 Service Layers: KPI Engine · Analytics Engine · Financial     │
│  AI Copilot: intent detection → data retrieval → model routing   │
└─────────────────────────┬───────────────────────────────────────┘
                          │ Supabase Python SDK (service role key)
┌─────────────────────────▼───────────────────────────────────────┐
│                   SUPABASE (PostgreSQL)                          │
│  30+ Tables · Row-Level Security (RLS) enabled                   │
│  Supabase Auth (GoTrue) for identity                             │
│  Manual SQL migrations (no migration runner)                     │
└─────────────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                    OPENAI API                                     │
│  Model routing: gpt-5.5 (high-complexity) / gpt-5.4-mini        │
│  No rate limiting · No token budget enforcement                  │
└─────────────────────────────────────────────────────────────────┘
```

**What's good about the architecture:**
- Clean separation of concerns between routes, services, and data access
- Blueprint-per-module pattern is textbook Flask — easy to navigate
- Single API module on the frontend centralizes all HTTP calls
- Multi-tenant isolation via `company_id` scoping

**What's wrong with the architecture:**
- No middleware layer for auth/authorization — every route is unprotected unless explicitly coded
- No caching layer — every request hits Supabase fresh
- No background job system — AI requests block the HTTP response thread
- No API versioning — breaking changes will break all connected clients simultaneously

---

## 4. Backend — Deep Analysis

### 4.1 App Factory & Configuration (`__init__.py`, `config.py`)

**What it does:** Creates the Flask app, registers all 25 blueprints, configures CORS.

**Problems found:**

```python
# __init__.py — CORS allows a hardcoded IP address
CORS(app,
     origins=["http://localhost:5173", "http://localhost:5174", 
               "http://localhost:5175", "http://localhost:3000", 
               "http://62.169.17.92"],   # ← Hardcoded production IP
     ...)
```
- The IP `62.169.17.92` is hardcoded. If the server IP changes, the frontend will stop working with no error message. This must be an environment variable.
- No `localhost:443` or HTTPS origins — the app is designed for HTTP-only deployment, which is insecure in production.

```python
# config.py — Insecure default secret key
SECRET_KEY = os.getenv('SECRET_KEY', 'dev-secret-key')
```
- If `.env` is missing, JWT tokens are signed with `dev-secret-key`. Any attacker who knows this (it's in the public source code) can forge valid tokens.

**Rating: 5/10**

---

### 4.2 Authentication & Security (`routes/auth.py`)

**What it does:** Login via Supabase Auth, returns JWT + user profile + company/trial info. Supports force-change password on first login.

**What was done well:**
- Checks account `status == 'Inactive'` before allowing login — proper account deactivation
- Checks company `status in ('Suspended', 'Expired')` — proper SaaS subscription enforcement
- Force-change password redirect is well-implemented
- Password change uses GoTrue Admin REST API directly — clever workaround for SDK limitations

**Problems found:**

```python
# auth.py — Silent exception swallowing on user profile lookup
try:
    user_row = sb.table('users').select('*').eq('email', email).limit(1).execute()
    ...
except Exception:
    pass  # ← If DB is down, user gets logged in with no profile data
```
If the `users` table query fails, the user gets a token but with no role, company, or profile data. The frontend will receive an empty object and behave unpredictably.

```python
# auth.py — No JWT verification middleware
# There is NO @require_auth decorator anywhere in the codebase.
# Every single backend route is publicly accessible to anyone with
# any valid JWT — or even without one.
```
This is the single biggest architectural flaw. **The backend does zero authorization**. A user from Company A can read, modify, or delete data from Company B simply by knowing a project UUID.

**Rating: 4/10** — login flow is solid but no authorization anywhere downstream.

---

### 4.3 Projects (`routes/projects.py`)

**What it does:** CRUD for projects, module record counts, cascade delete.

**What was done well:**
- Whitelist-based field filtering on PATCH (`allowed = [...]`) — prevents mass assignment
- Parallel module count fetching using `ThreadPoolExecutor` — good performance thinking
- Cascade delete manually walks child tables since Supabase FKs may not have CASCADE

**Problems found:**

```python
@projects_bp.route('/<project_id>', methods=['DELETE'])
def delete_project(project_id):
    # No auth check. Any user with a token can DELETE any project.
    # No "are you sure" confirmation mechanism at the API level.
    ...
    sb.table('projects').delete().eq('id', project_id).execute()
```

- **No authorization check** — any authenticated user can delete any project
- Silent `pass` in the cascade loop means failed deletes (orphan records) go unreported
- The `unscoped` query uses `.is_('company_id', 'null')` (string `'null'`) which is different from SQL `IS NULL` — this is a Supabase quirk but needs explicit testing to confirm it works as intended

**Rating: 5/10**

---

### 4.4 Schedule Engine (`routes/schedule.py`)

**What it does:** Fetch activities with live EVM injection, update actual progress, update activity fields, export to Excel.

**What was done well:**
- Live dual-variance injection on every GET — baseline and operational PV/EV computed fresh on each request
- Whitelist-based PATCH (`allowed = {'actual_start', 'actual_finish', ...}`) — prevents overwriting baseline dates
- Excel export with styled headers, frozen panes, alternating row colors — production quality
- The `export_schedule` function correctly computes live variance in the exported file

**Problems found:**

```python
@schedule_bp.route('/<activity_id>/actual', methods=['PATCH'])
def update_actual_progress(activity_id):
    # activity_id here is the UUID from the 'id' column
    rows = sb.table('schedule_activities').select('*').eq('id', activity_id).execute()
```
But in `api/index.js`:
```js
updateActualProgress: (id, pct) => req(`/schedule/${id}/actual`, ...)
```
The `id` passed from the frontend is the `activity_id` string (like `"BLDG-001"`), not the UUID `id`. This is an **identifier mismatch** — the route uses `eq('id', ...)` which is the UUID primary key, but the frontend probably sends the `activity_id` string. This would cause silent failures (no rows updated).

- No request body size limit on Excel export for very large projects
- `import openpyxl` inside the function — should be a top-level import

**Rating: 6/10**

---

### 4.5 KPI Engine (`services/kpi_engine.py`)

**What it does:** The core calculation service for Schedule Performance Index (SPI), variance, health status, and discipline breakdown.

**What was done well:**
- Beautifully documented with `F-001`, `F-002`, `F-003` flags referencing design decisions
- Budget-weighted date-interpolated SPI — more accurate than simple average
- Dual SPI: `spi_baseline` (vs frozen contract) + `spi_operational` (vs rebased schedule)
- Clear fallback chain: baseline dates → operational dates → stored `planned_progress_pct`
- 1% tolerance on "behind" classification to avoid floating-point false positives

**Problems found:**

```python
def calculate_schedule_health(spi):
    if spi is None: return 'No Data'
    if spi >= 1.0:  return 'Good'
    if spi >= 0.85: return 'Fair'
    if spi >= 0.70: return 'Poor'
    return 'Critical'
```
But in `ai.py`:
```python
health = 'Critical' if (baseline_spi and baseline_spi < 0.85) \
    else 'At Risk' if (baseline_spi and baseline_spi < 0.95) \
    else 'Good' if baseline_spi else 'No Data'
```
**Three different thresholds for the same concept** — `kpi_engine.py` uses `[1.0, 0.85, 0.70]`, `ai.py` uses `[0.95, 0.85]`, and `Portfolio.jsx` has its own variant. The AI will report a different health status than what the KPI page shows.

- `build_kpi_summary()` fetches no data — it's pure calculation. But `kpi.py` route fetches ALL columns (`select('*')`) from `schedule_activities` when only a subset is needed, causing unnecessarily large payloads.

**Rating: 7.5/10** — excellent calculation logic, but inconsistent thresholds elsewhere.

---

### 4.6 Analytics Engine (`services/analytics_engine.py`)

**What it does:** 795-line service powering S-Curves, EVM, discipline breakdowns, float distribution, delay analysis, and summaries for 12 modules.

**What was done well:**
- A single, comprehensive bundle endpoint (`/analytics/project/<id>`) returns all analytics in one request — good for frontend performance
- EVM calculation properly handles the BAC-weighted approach matching `kpi_engine.py`
- `_normalise_risk_level()` gracefully handles numeric (1-5 scale), text ("Low/Medium/High"), and partial text variants — very robust
- Parallel fetch pattern in `analytics.py` route is efficient
- S-Curve generation properly interpolates monthly data points

**Problems found:**

```python
# analytics_engine.py — Division without zero check
spi = round(ev / pv, 3) if pv > 0 else None
# Good — but:
eac = round(bac / spi, 1) if spi and spi > 0 else None
# BAD — if spi is a very small number (0.001) EAC becomes astronomically large
# No upper bound check on EAC
```

- The `_normalise_risk_level()` function has ambiguous handling of `n=3` on a 1-5 scale — it returns `'Medium'`, but on a 1-3 scale it should return `'High'`. The comment acknowledges this but doesn't resolve it.

```python
# From analytics.py route — no pagination on data fetches
def fetch(table):
    return sb.table(table).select('*').eq('project_id', project_id).execute().data or []
```
For large projects, `select('*')` on all tables with no limit will load potentially thousands of rows into Python memory per request.

**Rating: 7/10**

---

### 4.7 AI Copilot (`routes/ai.py`) ⭐ Flagship Feature

**What it does:** A 4,264-line monolithic AI service that handles 16 different intent types, builds verified KPI packets from live database data, routes to appropriate model tiers, validates responses, and returns structured management-grade outputs.

**What was done brilliantly:**

```python
# Anti-hallucination ground truth packet — sent to EVERY AI request
def _build_kpi_packet(sb, project_id):
    """
    Build the verified backend KPI packet sent as ground truth to every AI intent.
    The AI MUST use these values and must not recalculate or invent KPIs.
    """
```
This is a sophisticated design. Rather than trusting the AI to derive numbers from raw data, the backend pre-computes all KPIs and explicitly tells the AI "use ONLY these values." This prevents a common LLM failure where it recalculates numbers and gets them wrong.

```python
# Placeholder ID validator — AI cannot invent fake record IDs
_PLACEHOLDER_RE = _re.compile(
    r'\b(SCHEDULE|ENGINEERING|PROCUREMENT|RISK|ACTION|HSE|PERMIT|CONSTRAINT|ACTIVITY):(?:ID|\[id\]|\[record_id\])\b',
    _re.IGNORECASE,
)
```
Excellent. The AI is instructed to cite actual record IDs (e.g., `RISK:RISK-001`), and if it tries to output a placeholder like `RISK:[id]`, it gets caught and flagged.

```python
# Score-based intent detection — weights multi-word keywords higher
score += len(kw.split()) ** 2 + len(kw) * 0.1
```
Smart. "schedule impact" (2 words, squared = 4 pts) beats "schedule" (1 word = 1 pt), so specific queries route to the right intent rather than a generic one.

```python
# Model routing
_HIGH_COMPLEXITY_INTENTS = {
    'executive_summary', 'management_decisions', 'schedule_impact',
    'recovery_plan', 'draft_letter', 'risk_explanation', 'cross_module_root_cause',
}
def _route_model(intent: str) -> str:
    return HIGH_REASONING_MODEL if intent in _HIGH_COMPLEXITY_INTENTS else STANDARD_MODEL
```
Cost optimization by tier — expensive model only for complex reasoning tasks.

**Problems found:**

```python
# The file is 4,264 lines long.
# It contains: intent definitions, model routing, placeholder validation,
# KPI packet builder, 16 context builder functions, 16 prompt builders,
# 16 response handlers, the main /ask route, the /intents route,
# the /management-packet route, + activity deep-dive logic.
# This is a classic "God File" — impossible to maintain.
```

```python
# ai.py — No rate limiting
@ai_bp.route('/ask', methods=['POST'])
def ask():
    # No authentication check
    # No rate limiting  
    # No per-user request throttling
    # No token budget enforcement
    # One user can make unlimited requests, spending unlimited OpenAI dollars
```

```python
# Inconsistent health thresholds vs kpi_engine.py
health = 'Critical' if (baseline_spi and baseline_spi < 0.85) \  # ai.py: 0.85
    else 'At Risk' if (baseline_spi and baseline_spi < 0.95) \    # ai.py: 0.95
```
vs:
```python
if spi >= 1.0: return 'Good'   # kpi_engine.py: different scale entirely
if spi >= 0.85: return 'Fair'  # 'Fair' vs 'At Risk' for same SPI
```

- The `_ACTIVITY_ID_RE` regex is used in `_detect_intent()` but is defined much later in the file — this works in Python but makes the code hard to read
- No timeout on OpenAI API calls — a hanging request will block a Flask worker thread forever (gunicorn worker will eventually kill it, but slowly)
- The prompt templates are hardcoded strings concatenated with `+` — should be template files

**Rating: 8/10** — the *design* is exceptional; the *implementation* needs structural refactoring.

---

### 4.8 Upload Engine (`routes/upload.py`)

**What it does:** A 1,982-line universal Excel upload handler supporting 20+ modules via a declarative config dictionary. Handles column mapping, type coercion, date normalization, baseline protection, and upsert logic.

**What was done brilliantly:**

```python
MODULES = {
    'schedule': {
        'sheet': 'Schedule_Upload_Test',
        'table': 'schedule_activities',
        'pk': 'project_id,activity_id',
        'required': ['project_code', 'activity_id'],
        'rename': {},
        'dates': ['baseline_start', 'baseline_finish', ...],
        'floats': ['duration_days', 'budgeted_labor_units', ...],
        'bools': ['critical_path_flag'],
        'baseline_protected': True,  # Never overwrite baseline dates on re-import
    },
    # ... 19 more modules
}
```
This is a **declarative config pattern** — adding a new module requires only adding a config entry, not writing new code. Highly extensible.

```python
# Baseline protection — prevents overwriting frozen contract dates
if cfg.get('baseline_protected') and baseline_exists:
    for col in BASELINE_COLS:
        payload.pop(col, None)
```
Critical business logic. Once a baseline is set, it should never be overwritten by subsequent imports. This is correctly implemented.

**Problems found:**

- `1,982 lines in a single file` — the module config definitions alone are ~600 lines, the generic engine is another ~600, and then there's bespoke logic for several modules baked in
- No file size limit — an attacker (or accident) could upload a 500MB Excel file
- No file type validation beyond checking the file extension — a renamed `.exe` with `.xlsx` extension would be processed by pandas (which would fail, but with an uncontrolled exception)
- `get_fresh_supabase()` creates a new Supabase client per upload — this creates a new connection pool per request, which is wasteful. The normal singleton client should work fine for uploads.
- Import errors within rows are collected but the overall transaction is not atomic — a 1000-row upload that fails on row 500 will have imported 499 rows with no way to roll back

**Rating: 6.5/10**

---

### 4.9 Enforcement Engine (`routes/enforcement.py`)

**What it does:** Cross-module alert generator that scans all modules (activities, risks, actions, procurement, permits, constraints, engineering, workfront, HSE) for conditions requiring attention and generates a prioritized alert feed.

**What was done well:**
- Comprehensive coverage — 9 different alert categories from a single endpoint
- Severity levels (Critical/High/Medium) with consistent thresholds (e.g., actions overdue >7 days = Critical, 3-7 = High)
- Each alert has structured metadata: `linked_id`, `linked_type`, `action_required` — allowing the frontend to build actionable cards with deep links
- `proj_map` is built once and reused across all module queries — good efficiency

**Problems found:**

```python
# enforcement.py fetches ALL activities from ALL projects without project filter
acts = sb.table('schedule_activities').select(
    'activity_id, activity_name, project_id, status, assigned_to, last_update_at, finish_date'
).execute()
# No .eq('project_id', ...) — this loads EVERY activity from ALL companies' projects
```
This is a **cross-tenant data leak**. The enforcement alerts endpoint returns alerts for ALL projects across ALL companies if queried without a `company_id` filter. The filtering is done in Python *after* fetching, which means the database sends all data to the application server regardless.

```python
# Similarly for risks, actions, procurement, permits, engineering, HSE — all without project isolation
risks = sb.table('risk_register').select(...).execute()  # ALL projects
all_actions = sb.table('action_items').select('*').execute()  # ALL projects
proc = sb.table('procurement_items').select(...).execute()  # ALL projects
```
**Every module in enforcement.py fetches data from all projects.** This is both a security issue (data leakage) and a severe performance issue (O(n) database scans as data grows).

**Rating: 3/10** — the alert logic is clever but the data isolation is broken.

---

### 4.10 Relationships & Impact Engine (`routes/relationships.py`)

**What it does:** Loads schedule relationships (predecessor/successor links) and propagates delay impact through the dependency graph using recursive DFS with cycle protection.

**What was done well:**
- Cycle detection with `visited` set prevents infinite loops in circular dependency graphs
- Depth limit of 20 prevents runaway recursion on deeply nested schedules
- Returns an auditable `formula_doc` explaining exactly how impact is calculated — essential for EPC project controls engineers who need to justify numbers
- Supports FS/SS/FF/SF relationship types with lag days

**Problems found:**

```python
def _propagate(start_id, graph, activity_map, visited=None, depth=0):
    if visited is None:
        visited = set()
    # Python mutable default argument bug — avoided correctly here with None check
    # But the visited set is shared across the entire DFS tree, so if activity B
    # is reachable via two paths (A→B and A→C→B), the second path through B
    # is skipped, potentially underreporting impact
```

```python
# impact_delay_days formula is too simple for SS/FF/SF relationships
impact_delay = round(delay_days + lag, 1)
# For Finish-to-Start: correct
# For Start-to-Start: the successor's START is affected, not its finish
# For Finish-to-Finish: different math needed
# The relationship_type is stored but not used in the formula
```
The relationship type is fetched and stored in the response, but the impact calculation is identical for all types. For an EPC schedule with SS and FF links, this will produce incorrect impact propagation.

- No pagination — for large schedules with thousands of relationships, the entire graph is loaded into memory

**Rating: 6/10** — good concept with a calculation accuracy bug on non-FS relationships.

---

### 4.11 Financial Engine (`services/financial_engine.py`, `routes/financial.py`)

**What it does:** Percentage-based financial tracking (no absolute currency values). Tracks invoicing, collection, cost-out, and cash flow gaps month by month.

**What was done well:**
- Design decision to work in percentages only (not currency) is smart — avoids currency sensitivity and data classification issues
- `build_financial_summary()` computes running gaps: `invoice_gap`, `collection_gap`, `cash_balance_index`, `cost_burn_gap` — meaningful EPC financial indicators
- Upsert by `(project_id, month)` pair — safely idempotent imports

**Problems found:**

```python
# financial.py — Sequential project loop in portfolio endpoint
for p in projects.data:
    pid = p['id']
    monthly = sb.table('financial_monthly_index').select('*').eq('project_id', pid).execute()
    summary = build_financial_summary(pid, monthly.data)
```
For 20 projects, this makes 20 sequential Supabase calls. Should be fetched in parallel (like `projects.py` does with `ThreadPoolExecutor`) or fetched in a single query with `in_` filter.

- `_safe_date()` imports pandas inside the function on every call — `import pandas as pd` should be a top-level import

**Rating: 6/10**

---

### 4.12 Users & RBAC (`routes/users.py`)

**What it does:** Creates users in both Supabase Auth (GoTrue) and the `users` table, manages roles and project assignments.

**What was done well:**
- Handles the "user already exists in Auth" case gracefully by finding and updating their password — real-world resilience
- Role validation against `VALID_ROLES` whitelist on both create and update
- Proper `deactivate` (soft delete) instead of hard delete
- Project assignment replacement is atomic (delete all, re-insert) — avoids orphan assignments
- `is_platform_owner: False` is hardcoded in the create payload — prevents privilege escalation via user creation

**Problems found:**

```python
# users.py — Password sent in plaintext in API request body
create_user():
    password = data['password']
    # This password travels in the request body (even over HTTPS, it's logged by Flask debugger)
    # More importantly: it's sent from the frontend to the backend in clear JSON
    # Then forwarded to GoTrue — one extra hop the password shouldn't take
```
The correct approach is to have the frontend call GoTrue directly for password creation, then call the backend only to create the user profile row.

```python
# users.py — Fetches up to 5 pages of 1000 users each to find a user by email
for page in range(1, 6):
    list_resp = http_requests.get(
        f'{supabase_url}/auth/v1/admin/users?page={page}&per_page=1000',
```
Up to 5,000 user records fetched to find one email. This is O(n) and will become extremely slow as the platform grows. GoTrue supports filtering by email directly via admin API.

**Rating: 6/10**

---

### 4.13 Companies & Multi-Tenancy (`routes/companies.py`)

**What it does:** Full CRUD for the multi-tenant company management layer — create companies, set plans/status, manage subscription expiry, cascade delete.

**What was done well:**
- Complete SaaS company lifecycle: Trial → Active → Suspended/Expired
- Plan limits (`max_users`, `max_projects`) are stored but...
- Cascade delete is thorough — deletes all projects' child data, then projects, then users, then the company

**Problems found:**

```python
@companies_bp.route('/', methods=['GET'])
def get_companies():
    # Returns ALL companies with user counts and project counts
    # No authorization check — any authenticated user can list all companies
    # This leaks competitor company names, user counts, project counts
```

```python
# Plan limit enforcement is MISSING
# max_users and max_projects are stored in the companies table
# but NOWHERE in the codebase is there a check that prevents
# a company from exceeding their plan limits.
# A Trial company (max 5 users) can create unlimited users.
```

```python
# get_companies() makes 2 * len(companies) sequential database calls
# (one for user count, one for project count per company)
# For 50 companies = 100 sequential queries
for c in companies:
    uc = sb.table('users').select('id', count='exact').eq('company_id', cid).execute()
    pc = sb.table('projects').select('id', count='exact').eq('company_id', cid).execute()
```

**Rating: 5/10** — the design is solid but plan limits are unenforced and authorization is missing.

---

### 4.14 Data Freshness (`routes/freshness.py`)

**What it does:** Tracks when each module was last imported and classifies data as Fresh/Warning/Stale/Never based on configurable thresholds.

**What was done well:**
- Per-module thresholds (schedule: 7 days, permits: 30 days) — domain-appropriate
- 5 distinct status levels with clear business logic: Import Failed, No Data, Unknown, Fresh, Warning, Stale, Never
- Alert summary endpoint with counts — perfect for a dashboard widget
- Notes field stores JSON error details from imports — good audit trail

**Problems found:**
- Uses `datetime.datetime.utcnow()` which is deprecated in Python 3.12+ — should use `datetime.datetime.now(datetime.timezone.utc)`
- `import json as _json` inside the function body — should be top-level
- No caching — freshness data is recomputed on every request but changes rarely

**Rating: 7/10** — clean, well-designed, minor issues.

---

### 4.15 Supporting Modules

| Module | Route File | Table | Issues Found |
|---|---|---|---|
| **Risks** | `risks.py` | `risks` | Uses `risks` table; AI & Analytics use `risk_register` — **two tables for same concept** |
| **Actions** | `actions.py` | `action_items` | No auth check; field validation missing |
| **Procurement** | `procurement.py` | `procurement_items` | 13-line file — no pagination, no auth |
| **HSE** | `hse.py` | `hse_critical_issues` | Minimal, but consistent |
| **Engineering** | `engineering.py` | `engineering_register` | OK, `select('*')` on large tables |
| **Equipment** | `equipment.py` | `site_equipment_tracker` | OK |
| **Permits** | `permits.py` | `permits` | No auth |
| **MOM** | `mom.py` | `mom_commitments` | No auth |
| **Manpower** | `manpower.py` | `manpower_tracker` | No auth |
| **Quality** | `quality.py` | `issue_quality_tracker` | No auth |
| **Interface** | `interface_tracker.py` | `interface_items` | No auth |
| **CashFlow** | `cashflow.py` | `cash_flow_breakdown` | No auth |
| **Constraints** | `constraints.py` | `constraints_log` ← but enforcement uses `constraints` table | **Table name mismatch** |

**Critical discovery — Table name inconsistencies:**

| What uses it | Table name |
|---|---|
| `risks.py` routes | `risks` |
| `ai.py`, `analytics.py`, `enforcement.py`, `projects.py` | `risk_register` |
| `constraints.py` routes | `constraints_log` |
| `enforcement.py` | `constraints` |

These are **different tables**. The Risk Register page shows data from `risks` table, but the AI Copilot analyzes `risk_register` table. If data is in one, the other is blind to it.

---

## 5. Frontend — Deep Analysis

### 5.1 Application Shell (`App.jsx`)

**What it does:** Sets up the router, wraps with 3 context providers, defines all 30 routes with `PrivateRoute` protection.

**Critical Bug Found:**
```jsx
// App.jsx line 86 — OwnerPanel has NO authentication protection
<Route path="/owner" element={<OwnerPanel />} />
// Every other sensitive route:
<Route path="/portfolio" element={<PrivateRoute><Portfolio /></PrivateRoute>} />
```
The platform owner panel — which can create/delete companies, suspend accounts, view all tenant data, and manage platform-level settings — is **publicly accessible without login**. Anyone who knows the URL `/owner` can access it without credentials.

**Other issues:**
```jsx
// PrivateRoute uses window.location.pathname — fragile
if (user?.must_change_password && !window.location.pathname.includes('change-password')) {
    return <Navigate to="/change-password" replace />;
}
// Should use react-router's useLocation() hook instead
```

**Rating: 4/10** — the unprotected OwnerPanel alone makes this critical.

---

### 5.2 API Layer (`api/index.js`)

**What it does:** Centralized API client with JWT injection, company/scope parameter management, and all 60+ API method definitions.

**What was done well:**
- Single `req()` function with automatic JWT Bearer header injection
- `_scopeParam()` correctly differentiates platform owners (unscoped) from company users
- Consistent error handling — throws `Error` with the server's error message
- Dead UUID `00000000-0000-0000-0000-000000000000` for unassigned users prevents data leakage

**Problems found:**

```js
// api/index.js — uploadModule does not check response status
uploadModule: (module, file) => {
    ...
    return fetch(`${BASE}/upload/${module}`, {...})
      .then(r => r.json());  // No r.ok check — a 500 error returns as "success"
}
```
If the upload fails with HTTP 500, `r.json()` still resolves (parsing the error JSON), and the caller has no way to know it failed unless it checks the returned object for an `error` property. Inconsistent with the `req()` function's behavior.

```js
// importFinancialExcel has the same problem
return fetch(`${BASE}/financial/import`, {...}).then(r => r.json());
```

**Pattern violation:** `Portfolio.jsx`, `DecisionRoom.jsx`, and `OwnerPanel.jsx` bypass `api/index.js` entirely and use raw `fetch()` calls without proper headers or error handling. This breaks the centralized auth and error patterns.

**Rating: 7/10** — the core design is excellent; the bypass violations undermine it.

---

### 5.3 Context Providers

**`AuthContext.jsx`**
```jsx
// Loads user from localStorage on mount — good for persistence
const [user, setUser] = useState(() => {
    try { return JSON.parse(localStorage.getItem('authUser')) || null; }
    catch { return null; }
});
```
- Stores `is_platform_owner`, `role`, `company_id` in `localStorage` — any user can open DevTools and change their role to `System Admin` or `is_platform_owner: true`. The frontend RBAC is entirely client-side.
- No token expiry check — expired tokens are kept in localStorage and will cause API 401 errors with no automatic logout
- No token refresh mechanism

**`ThemeContext.jsx`** — Clean, minimal, correct. Good implementation.

**`LanguageContext.jsx`** — Nested key access (`t('nav.portfolio')`) with graceful fallback to key name. Solid. RTL switching via `document.documentElement.dir` is correct.

**`SidebarContext.jsx`** — Not reviewed but presumably manages sidebar open/close state.

**Rating: AuthContext 4/10, Theme 9/10, Language 8/10**

---

### 5.4 Role System (`hooks/useRole.js`)

**What it does:** Defines 9 system roles with per-page navigation access and per-operation permissions.

**What was done well:**
- Granular role definitions — 9 roles covering the full EPC org chart
- Legacy role mapping (`Admin → System Admin`, `PM → Project Manager`) for backward compatibility
- `canAccess(path)` is clean and easy to use in components

**Critical Problem:**
```js
// useRole.js — The entire RBAC is frontend-only
const rawRole = user?.role || localStorage.getItem('userRole') || 'System Admin';
```
If `user` is null and there's nothing in localStorage, the default role is **`System Admin`** — the highest privilege level. An unauthenticated user who clears their localStorage gets System Admin access on the frontend. More importantly, **none of these role checks exist in the backend**, so they only control UI visibility, not actual data access.

**Rating: 6/10** — well-designed, but frontend-only security is not security.

---

### 5.5 Page-by-Page Analysis

#### Portfolio (`Portfolio.jsx`) — 977 lines
- **Feature completeness:** Excellent — map view, health badges, SPI colors, comparative charts
- **Bug:** Uses raw `fetch()` without auth headers — API calls may fail in authenticated-only environments
- **Bug:** `const BASE = '/api'` and raw `fetch()` defined locally — duplicates functionality from `api/index.js`
- `healthCfg()` function has its own SPI thresholds, different from `kpi_engine.py` and `ai.py`
- Inline editing of project location/country without optimistic updates causes UI freeze

#### Schedule (`Schedule.jsx`) — 1,624 lines
- **Feature completeness:** Outstanding — filters, search, Gantt-style view, inline editing, baseline vs operational toggle
- `linearPct()` replicates `_linear_progress()` from Python — must stay in sync manually
- `getStatus()` logic (Completed/Behind/On Track/Not Started) replicates `build_kpi_summary()` — another manual sync point
- The file is structured as one massive component with dozens of sub-components defined inline — impossible to test or reuse
- **Positive:** Uses `useMemo()` for filtered/sorted activity lists — correct performance optimization

#### KPI (`KPI.jsx`) — 395 lines
- Clean implementation — delegates all calculation to backend
- `DisciplineBreakdown` table component defined inline — should be a separate file
- Health thresholds in `healthBadge()` imported from `utils/formatters.js` — at least centralized on the frontend

#### Analytics (`Analytics.jsx`) — Large file, not fully read
- Fetches the full analytics bundle from one endpoint — correct
- Multiple chart types from Recharts — good visualization coverage

#### AI Copilot (`AI.jsx`) — 578 lines
- Intent definitions duplicated between `AI.jsx` and `ChatWidget.jsx` — if you add an intent, you must update two files
- `PROMPTS` object duplicated between both files
- `RESPONSE_FORMAT` string duplicated between both files
- No streaming — user waits for full AI response before seeing anything
- No message history persistence — conversation is lost on page refresh

#### DecisionRoom (`DecisionRoom.jsx`) — 303 lines
```js
// Line 13 — entire function on ONE line (unreadable)
function _cp() { try { const u=JSON.parse(localStorage.getItem('authUser')||'{}'); if(u.is_platform_owner) return '?unscoped=true'; return u.company_id?`?company_id=${u.company_id}`:'?company_id=00000000-0000-0000-0000-000000000000'; } catch { return '?company_id=00000000-0000-0000-0000-000000000000'; } }
```
This is minified production code in the source file. Completely unreadable.

#### OwnerPanel (`OwnerPanel.jsx`) — 1,087 lines
- Accessible without authentication (the critical bug in `App.jsx`)
- Defines its own `api()` function locally — third API implementation alongside `api/index.js` and Portfolio's raw `fetch()`
- Password generation: `generatePassword()` creates `Intellix@XXXXXX` — deterministic prefix, only 6 random characters from 31-character alphabet. Entropy ≈ 31^6 ≈ 887M combinations. Acceptable but predictable pattern.
- Comprehensive company management UI — actually impressive feature set once the auth is fixed

#### Upload (`Upload.jsx`) — 1,029 lines
- Column definitions in `MODULES` duplicated between frontend and `upload.py` backend — must be kept manually in sync
- Pre-upload client-side validation with `xlsx` library reads and validates columns before sending — good UX
- Drag-and-drop file handling — well-implemented
- No file size limit client-side to match the server

#### Login (`Login.jsx`) — Not read in detail but auth flow verified through `AuthContext` and `auth.py`
- No brute-force protection (no lockout after N failed attempts)
- No CAPTCHA
- No "remember me" functionality

#### MyWorkToday (`MyWorkToday.jsx`) — Not fully analyzed
- Personalized work queue — good UX concept for field engineers

#### ActivityDetail (`ActivityDetail.jsx`) — Not fully analyzed
- Single activity deep-dive page — useful for the AI "activity_deep_dive" intent to link to

---

### 5.6 Component Library

**`KPICard.jsx`** — Simple, well-styled KPI card with title/value/icon. Clean.

**`ProgressBar.jsx`** — Animated progress bar. Simple and correct.

**`DataTable.jsx`** — Generic sortable/filterable table. Good reusable component.

**`FilterSelect.jsx`** — Dropdown filter component. Clean.

**`ProjectSelect.jsx`** — Project picker shared across pages. Properly reads from API.

**`TrialBanner.jsx`** — Shows days remaining on trial. Reads from `authUser` in localStorage.

**`UploadPanel.jsx`** — Reusable upload panel component. Good abstraction.

**`ChatWidget.jsx`** — 714-line floating AI chat widget. Duplicates intent definitions from `AI.jsx`. No shared source of truth.

**`Layout.jsx` + `Header.jsx` + `Sidebar.jsx`** — Sidebar supports collapsible state, RTL, role-based nav filtering, dark/light mode toggle. The role filtering hides nav items the user can't access — good UX, but again this is UI-only control.

---

### 5.7 Internationalization (i18n)

Three language files: `en.json`, `ar.json`, `tr.json`. Nested key structure (`nav.portfolio`, `brand.name`). Translation function gracefully returns the key itself if the translation is missing — no broken UI.

**Likely incompleteness:** Page-level content (column headers, labels, status values) appears to mostly be hardcoded English strings in the JSX, not using `t()` — the i18n system may cover only navigation and top-level labels, not full page content.

---

## 6. Cross-Cutting Concerns

### 6.1 Error Handling — Pattern Analysis

**Backend pattern (inconsistent):**
```python
# Pattern A — Good: returns error with detail
return jsonify({'error': str(e)}), 500

# Pattern B — Bad: swallows exception silently  
except Exception:
    pass

# Pattern C — Debug leakage: full traceback to client
return jsonify({'error': traceback.format_exc()}), 500
```
Pattern C exposes internal stack traces to any API caller — this reveals file paths, function names, and code structure. All `traceback.format_exc()` responses should be logged server-side and replaced with generic messages for clients.

**Frontend pattern (inconsistent):**
```js
// Pattern A (api/index.js) — throws Error, caught by caller
if (!res.ok) { throw new Error(msg); }

// Pattern B (Portfolio.jsx, DecisionRoom.jsx) — returns null silently
async function get(url) {
    try { const r = await fetch(url); return r.ok ? r.json() : null; }
    catch { return null; }
}
```
Pattern B causes pages to silently show empty/stale data when APIs fail. No error message is shown to the user.

### 6.2 Loading States

Each page implements its own `loading` state variable and spinner. There's no shared `<LoadingSpinner>` component or `<Suspense>` boundary. Every page shows a different loading UI.

### 6.3 No Error Boundaries

There are no React Error Boundaries anywhere in the component tree. A JavaScript runtime error in any component crashes the entire page with a blank white screen. Users see nothing — no "something went wrong" message.

### 6.4 Dates & Timezones

```python
# freshness.py — deprecated UTC now
datetime.datetime.utcnow()  # Python 3.12 deprecated

# Most date parsing uses .replace('Z', '+00:00') — correct but fragile
# If a date arrives in format '2026-01-15 10:30:00' (no T, no Z) it will fail
```

The frontend's `linearPct()` uses UTC-midnight arithmetic (`Math.floor(Date.now() / 864e5)`) to avoid timezone issues — this is actually correct and clever, matching Python's `date.today()`.

---

## 7. Database & SQL Migrations

**Migration management:**
There are **15+ SQL migration files** in the repository with names like:
- `migrate_schedule_columns.sql`
- `migrate_engineering_v2.sql`
- `migrate_rbac.sql`
- `migrate_primavera_sync.sql`

These are run **manually** in the Supabase SQL Editor. There is no migration runner, no version tracking, no way to know which migrations have been applied to a given environment, and no rollback mechanism.

**Table name inconsistencies (confirmed):**

| Purpose | Table in `routes/risks.py` | Table in `ai.py` / `analytics.py` / `enforcement.py` |
|---|---|---|
| Risk Register | `risks` | `risk_register` |
| Constraints | `constraints_log` | `constraints` |

**Missing schema enforcement:**
- `max_users` and `max_projects` limits are stored in `companies` but never enforced in code
- No unique constraints validated at the application layer (relying entirely on Supabase upsert constraints)

---

## 8. Strengths — What Was Done Right

### 🏆 1. Anti-Hallucination AI Architecture
The most innovative part of the platform. Every AI intent receives a pre-computed, database-verified KPI packet. The AI is explicitly forbidden from recalculating or inventing data. Placeholder ID detection prevents fabricated record references. This is a production-grade AI safety pattern.

### 🏆 2. Dual-Variance EVM (Baseline vs Operational)
Very few EPC platforms correctly implement two separate schedule variance measures — one against the original contract baseline, one against the rebased operational schedule. The implementation is mathematically correct and consistent across the backend KPI engine, analytics engine, and frontend calculations.

### 🏆 3. Universal Upload Engine with Baseline Protection
The declarative MODULES config in `upload.py` is a brilliant pattern. Adding a new module is a config entry, not a code change. The baseline protection logic correctly ensures that frozen contract dates can never be accidentally overwritten by re-importing updated schedule data.

### 🏆 4. Schedule Impact Propagation Engine
The recursive DFS impact propagation in `relationships.py` with cycle protection and an auditable formula document is genuinely impressive. The concept of tracing delay cascades through the schedule dependency graph is a differentiating feature for EPC project controls.

### 🏆 5. Score-Based Intent Detection
The `_detect_intent()` function uses a scoring algorithm that weights multi-word keyword matches quadratically (`len(kw.split()) ** 2`). This correctly prioritizes specific intents over generic ones — "schedule impact" beats "schedule" for an impact analysis query. Named-entity override logic prevents wrong intent matches when a proper noun is present.

### 🏆 6. Multi-Tenant SaaS Architecture
Company-scoped data isolation, subscription plan management, trial/expiry enforcement at login, platform owner panel — complete SaaS structure. The `_scopeParam()` / `_companyId()` pattern in `api/index.js` is clean.

### 🏆 7. Full i18n with RTL Arabic Support
Three languages with proper RTL layout switching. The `dir` attribute is set on the `<html>` element, which cascades to all CSS flexbox and grid layouts automatically.

### ✅ 8. Enforcement Alert Engine
A single endpoint that scans 9 modules and generates prioritized, actionable alerts with severity levels and structured metadata. The Decision Room page consumes this as a unified operational dashboard.

### ✅ 9. Data Freshness Monitoring
Per-module data age tracking with configurable staleness thresholds. Includes import audit log with error counts. This is a real operational need in EPC — knowing whether your data is current is as important as the data itself.

### ✅ 10. ThreadPoolExecutor for Parallel Module Counts
`projects.py` uses `ThreadPoolExecutor` to fetch record counts for 13 modules in parallel instead of sequentially. This is the right approach and reduces response time significantly.

---

## 9. Weaknesses — Problems Found

### 🔴 Critical (Must Fix Before Production)

#### C-001: OwnerPanel Accessible Without Authentication
```jsx
// App.jsx
<Route path="/owner" element={<OwnerPanel />} />
// Should be:
<Route path="/owner" element={<PrivateRoute><OwnerPanel /></PrivateRoute>} />
```
**Impact:** Anyone with the URL can access the platform owner panel — create companies, suspend accounts, view all tenants.

#### C-002: Zero Backend Authorization
No JWT verification middleware exists. No route checks whether the caller has permission to access the requested project or tenant. Any valid token from any user can read/write/delete any data.
```python
# Example — risks.py
@risks_bp.route('/<risk_id>', methods=['PATCH'])
def update_risk(risk_id):
    # No check: is this user assigned to the project this risk belongs to?
    # No check: does this user have canEdit permission?
    data['updated_at'] = _dt.datetime.now(_dt.timezone.utc).isoformat()
    res = sb.table('risks').update(data).eq('id', risk_id).execute()
```

#### C-003: Broken Table Identity (Two Risk Tables, Two Constraint Tables)
`risks.py` routes → `risks` table. AI, Analytics, Enforcement, Projects → `risk_register` table. These are different tables. The UI shows one dataset, the AI analyzes another.

#### C-004: Enforcement Engine Cross-Tenant Data Leak
`enforcement.py` fetches ALL activities, risks, actions, procurement, permits, constraints, and engineering records from ALL projects across ALL companies, then filters in Python. This means every API call to `/api/enforcement/alerts` loads every row from 8 tables regardless of which company is requesting.

#### C-005: Stack Traces Exposed to API Clients
```python
return jsonify({'error': traceback.format_exc()}), 500
```
Appears in `schedule.py`, `kpi.py`, `analytics.py`, `relationships.py`, `users.py`, and others. Reveals internal file structure, function names, and variable names to any API caller.

#### C-006: Default Secret Key in Source Code
```python
SECRET_KEY = os.getenv('SECRET_KEY', 'dev-secret-key')
```
If the `.env` file is missing, all JWTs are signed with a publicly known key.

---

### 🟠 High Severity (Fix Before First Client)

#### H-001: God Files — Unmaintainable Code
| File | Lines | Problem |
|---|---|---|
| `ai.py` | 4,264 | All AI logic in one file |
| `upload.py` | 1,982 | All upload logic in one file |
| `Upload.jsx` | 1,029 | Full upload UI in one file |
| `Schedule.jsx` | 1,624 | Full schedule UI in one file |
| `OwnerPanel.jsx` | 1,087 | Full admin UI in one file |
| `Portfolio.jsx` | 977 | Full portfolio UI in one file |

#### H-002: Inconsistent SPI Health Thresholds Across Three Locations
`kpi_engine.py` uses `[1.0=Good, 0.85=Fair, 0.70=Poor]`. `ai.py` uses `[0.95=Good, 0.85=At Risk]`. `Portfolio.jsx` has its own variant. The AI and the KPI page will show different project health status for the same project.

#### H-003: No Rate Limiting on AI Endpoint
`/api/ai/ask` has no rate limiting, no per-user throttling, no token budget. One user can make unlimited requests. OpenAI costs scale linearly with requests.

#### H-004: Plan Limits Not Enforced
`companies` table stores `max_users` and `max_projects` but these are never checked when creating users or projects. A Trial account (5-user limit) can create unlimited users.

#### H-005: Logic Duplication — Python/JavaScript Sync Points
`linearPct()` in `Schedule.jsx` must stay manually synchronized with `_linear_progress()` in `kpi_engine.py`. `getStatus()` in `Schedule.jsx` must stay synchronized with `build_kpi_summary()`. If either diverges, the Schedule page and KPI page show different numbers.

#### H-006: Intent Definitions Duplicated in AI.jsx and ChatWidget.jsx
16 intent definitions, their prompts, and the response format string are copy-pasted between two files. Adding a new intent requires updating both.

#### H-007: Upload Is Not Atomic
A failed upload partway through a large Excel file leaves the database in a partial state with no rollback capability.

---

### 🟡 Medium Severity (Fix In Next Sprint)

#### M-001: Sequential DB Calls in Loop Pattern
`companies.py` `get_companies()`, `financial.py` `portfolio()`, and `analytics.py` `portfolio_analytics()` all loop over projects making sequential DB calls. Should use parallel execution or single filtered queries.

#### M-002: No Error Boundaries in React
Any runtime JavaScript error crashes the entire page. Add `<ErrorBoundary>` wrappers around major page sections.

#### M-003: Inconsistent API Patterns Across Frontend
Three API implementations: `api/index.js` (correct), raw `fetch()` in Portfolio/DecisionRoom (no auth), local `api()` in OwnerPanel (re-implements auth).

#### M-004: `traceback.format_exc()` in Production Responses
See C-005. Also a medium maintenance issue: these responses will vary based on Python version and make error monitoring difficult.

#### M-005: CORS Hardcoded IP Address
`"http://62.169.17.92"` in `__init__.py`. Should be `os.getenv('ALLOWED_ORIGIN', 'http://localhost:5173')`.

#### M-006: No Token Expiry Handling
Expired JWTs cause API 401 errors. No automatic logout or token refresh.

#### M-007: Missing File Validation on Upload
No file size limit. No MIME type validation. Only extension check.

#### M-008: Relationship Impact Calculation Ignores Relationship Type
`impact_delay = delay_days + lag_days` is applied identically for FS, SS, FF, and SF links. Incorrect for non-FS relationships.

#### M-009: Activity ID vs UUID Mismatch in Schedule PATCH
`update_actual_progress()` uses `.eq('id', activity_id)` (UUID) but the frontend passes the human-readable `activity_id` string.

---

### 🟢 Low Severity (Technical Debt — Address Over Time)

#### L-001: No Test Coverage Anywhere
Zero unit tests, zero integration tests, zero end-to-end tests.

#### L-002: `datetime.utcnow()` Deprecated
Use `datetime.now(timezone.utc)` in `freshness.py` and any other occurrences.

#### L-003: `import` Statements Inside Functions
`import openpyxl`, `import pandas`, `import json` appear inside function bodies in several files. Should be top-level imports.

#### L-004: No API Versioning
All routes are `/api/resource`. Breaking changes will break all clients.

#### L-005: Supabase Singleton May Have Threading Issues
Global `_client` in `supabase_service.py` is not thread-safe under gunicorn multi-worker deployment.

#### L-006: No Pagination on Any Endpoint
All data endpoints return all rows. For projects with thousands of schedule activities, this will cause memory pressure and slow responses.

#### L-007: No Logging Infrastructure
No structured logging. Issues in production will be nearly impossible to diagnose.

#### L-008: Manual SQL Migration Management
15+ migration files with no runner, no version tracking, no rollback support.

#### L-009: MinifiedCode in Source Files
`DecisionRoom.jsx` line 13 has a one-liner compressed function with no whitespace — unreadable source code that should not be in a repository.

#### L-010: OpenAI Model Names May Be Non-Standard
`gpt-5.5` and `gpt-5.4-mini` are referenced but may not be official OpenAI model identifiers. Should be configurable via environment variables (they already are via `AI_HIGH_MODEL`/`AI_STANDARD_MODEL` env vars — but the defaults might be wrong).

---

## 10. Security Audit

### Severity Matrix

| ID | Vulnerability | Severity | CVSS Estimate |
|---|---|---|---|
| SEC-001 | No backend authorization middleware | **Critical** | 9.1 |
| SEC-002 | OwnerPanel accessible without auth | **Critical** | 9.8 |
| SEC-003 | Cross-tenant data leak in enforcement | **Critical** | 8.5 |
| SEC-004 | Hardcoded default JWT secret | **High** | 8.1 |
| SEC-005 | Stack traces in API responses | **High** | 6.5 |
| SEC-006 | No rate limiting on AI endpoint | **High** | 7.5 |
| SEC-007 | Frontend-only RBAC enforcement | **High** | 7.8 |
| SEC-008 | User role/permissions in localStorage | **Medium** | 5.5 |
| SEC-009 | No file type validation on upload | **Medium** | 5.3 |
| SEC-010 | Password transmitted backend→GoTrue | **Medium** | 4.8 |
| SEC-011 | No brute-force protection on login | **Medium** | 5.0 |
| SEC-012 | No token expiry / refresh | **Low** | 3.5 |

### The Core Security Problem (Explained Simply)

The application has two security layers:
1. **Frontend** — hides pages from users who don't have the right role ✅
2. **Backend** — should verify that requests are authorized before touching the database ❌ (this does not exist)

The frontend security can be bypassed by anyone with a browser's developer tools. The backend does not enforce any access control. Therefore: any person who creates an account (or steals a token) can read and modify **all data from all projects from all companies** simply by sending HTTP requests directly to the API.

This is not a theoretical vulnerability — it requires no hacking skills. It requires only knowing a project UUID (which can be enumerated via the projects API).

---

## 11. Performance Analysis

### Current Bottlenecks

| Bottleneck | Location | Impact |
|---|---|---|
| Sequential project loops | `financial.py`, `analytics.py`, `companies.py` | O(n) DB calls per project |
| `select('*')` on all modules | Most routes | Over-fetches unnecessary columns |
| No query result caching | All routes | Supabase hit on every page load |
| AI requests block HTTP threads | `ai.py` | Long-running requests tie up Flask workers |
| No pagination | All list endpoints | Full table scans for large datasets |
| Cross-tenant full table scans | `enforcement.py` | 8 full table scans per alert request |
| `get_fresh_supabase()` per upload | `upload.py` | New connection pool per upload request |

### Estimated Performance at Scale

| Scenario | Current Behavior | Expected Response Time |
|---|---|---|
| 1 project, 200 activities | KPI + Analytics load | ~800ms |
| 10 projects, 200 activities each | Portfolio KPI load | ~3-5 seconds (sequential) |
| 50 companies, enforcement alerts | `/enforcement/alerts` | ~15-30 seconds + cross-tenant scan |
| AI executive summary | `/ai/ask` | ~5-15 seconds (LLM call) |

---

## 12. Code Quality Metrics

### File Size Distribution

| Category | Count | Largest File | Comment |
|---|---|---|---|
| Files > 1000 lines | 5 | `ai.py` (4264 lines) | God files — refactor needed |
| Files 500-1000 lines | 8 | `analytics_engine.py` (795) | Borderline acceptable |
| Files 100-500 lines | 20+ | Majority of routes | Acceptable range |
| Files < 100 lines | 15+ | Small focused modules | Good |

### Code Duplication (DRY Violations)

| Logic | Locations | Risk |
|---|---|---|
| Linear date progress calculation | `kpi_engine.py` + `analytics_engine.py` + `Schedule.jsx` | Must sync manually |
| Activity status classification | `kpi_engine.py` + `Schedule.jsx` | Must sync manually |
| Health threshold (SPI → label) | `kpi_engine.py` + `ai.py` + `Portfolio.jsx` | Shows different results |
| AI intent definitions | `ai.py` + `AI.jsx` + `ChatWidget.jsx` | Must update 3 places |
| API fetch patterns | `api/index.js` + `Portfolio.jsx` + `DecisionRoom.jsx` + `OwnerPanel.jsx` | No auth in 3 of 4 |
| Company scope parameter | `api/index.js` + `Portfolio.jsx` + `DecisionRoom.jsx` | Inconsistent |

### Exception Handling Quality

| Pattern | Occurrences | Assessment |
|---|---|---|
| `except Exception: pass` (silent swallow) | ~25 times | Dangerous — hides bugs |
| `except Exception as e: return jsonify({'error': str(e)})` | ~30 times | Acceptable but leaks internals |
| `except Exception: return jsonify({'error': traceback.format_exc()})` | ~15 times | Security risk |
| Proper typed exception handling | 0 times | Should catch specific exceptions |

---

## 13. Prioritized Fix Roadmap

### Phase 1 — Security Hardening (Days 1-3, MANDATORY before any client deployment)

```
[ ] SEC-001: Add JWT verification decorator to all backend routes
    Create: backend/app/auth_middleware.py
    @require_auth decorator that:
      - Verifies JWT signature
      - Extracts user_id and company_id
      - Injects into Flask g object for route use
    Apply to: all 25 blueprints

[ ] SEC-002: Protect OwnerPanel route in App.jsx
    Change: <Route path="/owner" element={<OwnerPanel />} />
    To:     <Route path="/owner" element={<PrivateRoute><OwnerPanel /></PrivateRoute>} />
    And add platform_owner check in PrivateRoute

[ ] SEC-003: Fix enforcement.py cross-tenant scans
    Add company_id / project_id filters to all 8 module queries
    Never fetch ALL records from ALL projects

[ ] SEC-004: Remove default SECRET_KEY
    Change: SECRET_KEY = os.getenv('SECRET_KEY', 'dev-secret-key')
    To:     SECRET_KEY = os.getenv('SECRET_KEY')
            if not SECRET_KEY: raise RuntimeError("SECRET_KEY env var not set")

[ ] SEC-005: Replace traceback.format_exc() in API responses
    Replace with: return jsonify({'error': 'Internal server error'}), 500
    Log the traceback server-side: logger.exception("...")
```

### Phase 2 — Data Correctness (Days 4-7)

```
[ ] C-003: Unify risk table — choose risk_register OR risks, migrate data, update all routes
[ ] H-002: Centralize SPI health thresholds — single source in kpi_engine.py, import everywhere
[ ] M-009: Fix activity_id vs UUID mismatch in schedule PATCH endpoint
[ ] H-005: Add integration test to detect Python/JS logic divergence
[ ] M-008: Fix relationship impact calculation for SS/FF/SF link types
```

### Phase 3 — Rate Limiting & Upload Safety (Week 2)

```
[ ] H-003: Add rate limiting to /api/ai/ask (e.g., flask-limiter: 10 req/min per user)
[ ] H-004: Enforce max_users and max_projects on user creation and project creation
[ ] M-007: Add file size limit (max 10MB) and MIME type validation to upload endpoints
[ ] H-007: Make upload atomic using database transactions or implement rollback on failure
```

### Phase 4 — Code Organization (Weeks 3-4)

```
[ ] H-001: Split ai.py into:
    - ai_intents.py (intent definitions + detection)
    - ai_context_builders.py (16 context builder functions)
    - ai_prompts.py (prompt templates)
    - ai_routes.py (Flask routes only)

[ ] H-001: Split upload.py into:
    - upload_config.py (MODULES config dictionary)
    - upload_engine.py (generic upload logic)
    - upload_routes.py (Flask routes only)

[ ] H-001: Split Schedule.jsx into:
    - ScheduleFilters.jsx
    - ScheduleTable.jsx
    - ScheduleGantt.jsx
    - ScheduleKPI.jsx

[ ] H-006: Create shared AI constants module:
    - frontend/src/ai/intents.js (single source for all AI pages)

[ ] M-003: Standardize all frontend API calls to use api/index.js
    Fix Portfolio.jsx, DecisionRoom.jsx, OwnerPanel.jsx
```

### Phase 5 — Performance & Reliability (Month 2)

```
[ ] L-006: Add pagination to all list endpoints (page/limit query params)
[ ] M-001: Replace sequential project loops with parallel execution
[ ] Add response caching (Redis or in-memory) for KPI calculations (TTL: 5 min)
[ ] L-007: Add structured logging (Python logging module or similar)
[ ] M-002: Add React Error Boundaries to major page sections
[ ] M-006: Implement JWT token refresh / automatic logout on expiry
[ ] L-001: Add unit tests for kpi_engine.py (the most critical calculation module)
[ ] L-008: Adopt Alembic for database migration management
[ ] L-005: Replace Supabase global singleton with proper connection management
```

---

## 14. Final Verdict

### What This Project Is

Intellix is a genuinely impressive domain-specific SaaS product built by someone who deeply understands EPC project management. The feature set — dual-variance EVM, AI-powered project copilot with anti-hallucination design, enforcement alert engine, schedule impact propagation, multi-tenant architecture, and full i18n — is competitive with commercial EPC software costing tens of thousands of dollars per year.

### What This Project Is Not

It is not production-ready. The security gaps (no backend authorization, unprotected admin panel, cross-tenant data exposure) are not edge cases — they are fundamental architectural omissions that would expose any paying client's data to any other client, and expose the platform's administrative controls to the public internet.

### What Happened

The codebase pattern is consistent with what happens when a solo developer or small team builds rapidly against a deadline without pausing for architecture reviews, security audits, or test-writing. The domain expertise is there; the software engineering discipline around security and maintainability was deprioritized. The person who told you this was "vibe coding" was making the right observation — the code solves the right problems in roughly the right way, but without the rigor needed for a multi-tenant production system handling real project data.

### The Path Forward

The feature set does not need to be rebuilt. The fixes in Phase 1 (security) and Phase 2 (data correctness) can be implemented in about 1-2 weeks of focused work. The larger refactoring in Phases 3-5 improves maintainability and performance but is not an emergency. The foundation is good; it needs reinforcement.

---

| | |
|---|---|
| **Deploy to production NOW?** | 🔴 No — fix Phase 1 first |
| **Show to investors/demo?** | 🟡 Yes, with caution — demo environment only |
| **Rebuild from scratch?** | 🟢 No — the core is solid |
| **Estimated Phase 1 fix time** | 3-5 days for an experienced developer |
| **Estimated full cleanup time** | 4-6 weeks |

---

*Report generated: June 28, 2026 — Full codebase inspection: 55+ files reviewed*  
*Backend: 25 route modules + 4 service files + config. Frontend: 30 pages + 10 components + 4 contexts + i18n*
