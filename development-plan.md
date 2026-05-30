# Farm Management Software — Phased Development Plan

> Project: 266-farm-management-software · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and `data-model-suggestion-1..4.md` into concrete technology decisions, an architecture, and a phased build sequence. The product is an open, AI-native, interoperable Farm Management Information System (FMIS) targeting growers, agronomists, and farm management companies who want field-level planning, compliance, and profitability analysis without single-vendor lock-in.

---

## Core Requirements (synthesised)

- **What it does:** Field mapping and boundary management, crop planning, input tracking, equipment management, weather integration, financial P&L, and compliance tracking — all at field level, with standards-based import/export so farm data is portable.
- **Who uses it:** Large row-crop producers, specialist horticultural growers, agronomists managing multiple grower accounts, farm management companies, and agri-lenders needing operational/financial reports.
- **Key differentiators:** (1) Interoperability — ADAPT / ISOXML / GeoJSON in and out, no agrochemical-vendor lock-in; (2) AI-native — crop-plan recommendations, automated record generation from telemetry, and a natural-language farm advisor grounded in the farm's own data via MCP.
- **MVP feature set (features.md "Must-have"):** field mapping & boundaries, crop planning & input tracking, weather integration, financial reporting & P&L, equipment management, compliance tracking.
- **Post-MVP (v1.1):** pest/disease monitoring library, yield prediction, equipment telematics integration, precision recommendations, budgeting & forecasting, multi-party collaboration.
- **Backlog:** satellite imagery, sustainability/carbon reporting, supply chain, market prices, predictive maintenance, AI-driven input/rotation optimisation.
- **Deployment model:** Self-hostable (Docker Compose) and SaaS-ready. API-first, with a web dashboard and an MCP server for AI agents.
- **Integration surface:** John Deere Operations Center, Trimble Ag, Climate FieldView, Leaf Agriculture (unified), Farmonaut (satellite/weather), generic weather (Open-Meteo/NOAA), and ISOXML file import/export. All OAuth 2.0.
- **Standards to implement:** RFC 7946 GeoJSON (field boundaries), ISO 11783-10 ISOXML (task data), ADAPT Standard entity nomenclature, OAuth 2.0 (RFC 6749) + OIDC, JWT (RFC 7519), OpenAPI 3.1, OWASP API Security Top 10 (2023), ISO 3166/4217 codes, ISO 19115 spatial metadata, MCP.
- **Data model:** Adopt **Data Model Suggestion 3 (Hybrid Relational + JSONB)** as the primary schema — a normalized relational core for the industry-standard `Organization > Farm > Field > Season > Operation` hierarchy (per Suggestion 1 and standards.md), with JSONB columns absorbing crop/jurisdiction/manufacturer variability. The generic `audit_log` from Suggestion 1 is included for compliance.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | Python 3.12 | The product is LLM-heavy (advisor, crop-plan AI, telemetry-to-record conversion) and geospatial/agronomic-analytics heavy. Python has the strongest ecosystem for both (Shapely, GeoPandas, pyproj, pandas, the official OpenAI/Anthropic SDKs, MCP Python SDK). |
| API framework | FastAPI | Async-native (needed for many concurrent third-party API/webhook calls), generates OpenAPI 3.1 automatically (a standards.md requirement), and integrates cleanly with Pydantic v2 for request/response validation. |
| Data validation / schemas | Pydantic v2 | Single source of truth for API schemas and config; powers OpenAPI generation and ISOXML/GeoJSON (de)serialisation models. |
| ORM / DB access | SQLAlchemy 2.0 (async) + Alembic | Mature, supports the hybrid relational+JSONB model, and Alembic gives reproducible migrations. GeoAlchemy2 adds PostGIS geometry column support. |
| Database | PostgreSQL 16 + PostGIS 3.4 | Spatial queries on field boundaries (RFC 7946 / ISO 19115), JSONB with GIN indexes for the hybrid model, and TimescaleDB-compatible if weather time-series volume grows. PostGIS is mandatory given geometry-centric requirements. |
| Spatial libraries | Shapely 2, pyproj, GeoAlchemy2 | GeoJSON ↔ geometry conversion, area/centroid computation, CRS transforms (OGC JSON-FG / non-WGS84 jurisdictions). |
| Task queue | Celery + Redis | Webhook processing, third-party sync jobs, ISOXML parsing, and LLM calls are long-running/async and must not block API requests. Redis doubles as cache and Celery broker/result backend. |
| Cache / broker | Redis 7 | Celery broker/result backend, response caching, rate-limit counters, weather-data short-TTL cache. |
| LLM access | Provider-agnostic via a thin `LLMClient` wrapping the Anthropic SDK (default) with an OpenAI fallback | AI-native features must not lock to one model vendor — mirrors the project's anti-lock-in thesis. |
| AI context exposure | MCP server (Python MCP SDK) | standards.md explicitly calls out MCP for exposing farm data/agronomic tools to AI agents; powers the natural-language advisor. |
| Frontend | Next.js 15 (App Router, TypeScript) + MapLibre GL JS | Dashboard with interactive field maps. MapLibre is open-source (no Mapbox token lock-in) and renders GeoJSON natively. shadcn/ui for component library. |
| Auth | OAuth 2.0 + OIDC; Authlib (server) + python-jose (JWT) | Mandatory per standards.md for both first-party login and third-party provider connections; supports Authorization Code and Client Credentials flows. |
| Containerisation | Docker + Docker Compose | Self-hosted deployment mode (README); one-command local stack (api, worker, postgres, redis, web). |
| Testing | pytest + pytest-asyncio + httpx + testcontainers + Playwright | Unit/integration for backend (testcontainers spins real Postgres/PostGIS), Playwright for web e2e. |
| Code quality | ruff (lint+format), mypy (strict), pre-commit | Fast linting/formatting and static typing across the Python codebase. |
| Package manager | uv (Python), pnpm (web) | uv for fast, reproducible Python installs; pnpm for the Next.js app. |
| Key libraries | `shapely`, `pyproj`, `geoalchemy2`, `httpx`, `tenacity` (retries), `cryptography` (token encryption), `python-multipart` (uploads), `lxml` (ISOXML), `openpyxl`/`pandas` (CSV/Excel reports) | Domain-specific needs: ISOXML parsing, encrypted OAuth token storage, resilient external API calls, report generation. |

### Standards Mapping

| Standard | Where implemented |
|----------|-------------------|
| RFC 7946 GeoJSON | Field/zone boundary import/export endpoints; PostGIS `ST_AsGeoJSON`/`ST_GeomFromGeoJSON`. |
| ISO 11783-10 ISOXML | `integrations/isoxml/` parser+writer (Phase 7). |
| ADAPT Standard nomenclature | Entity names: Organization, Farm, Field, CropZone, Product, WorkOrder, WorkRecord, Observation. |
| OAuth 2.0 / OIDC / JWT | `auth/` module (Phase 2) and `integrations/oauth/` (Phase 7). |
| OpenAPI 3.1 | Auto-generated by FastAPI at `/openapi.json`, served at `/docs`. |
| OWASP API Security Top 10 (2023) | RBAC + org-scoped access (A01), input validation via Pydantic (A03), rate limiting (A04), token encryption + secret mgmt (A02/A08). |
| ISO 3166 / 4217 | `country_code CHAR(2)`, `currency CHAR(3)` columns + enum validation. |
| ISO 19115 | Spatial metadata stored alongside boundaries (`source`, `captured_at`, CRS). |
| MCP | `mcp_server/` exposing field/crop/weather resources and advisor tools (Phase 9). |

### Project Structure

```
farm-management-software/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── alembic.ini
├── README.md
├── api/
│   ├── pyproject section lives in root; package below
│   └── src/fms/
│       ├── main.py                 # FastAPI app factory, router registration
│       ├── config.py               # Pydantic Settings (env-driven)
│       ├── db/
│       │   ├── session.py          # async engine/session
│       │   ├── base.py             # declarative base, naming conventions
│       │   └── migrations/         # Alembic env + versions
│       ├── models/                 # SQLAlchemy ORM models (one file per domain area)
│       │   ├── identity.py
│       │   ├── farm.py
│       │   ├── crop.py
│       │   ├── product.py
│       │   ├── equipment.py
│       │   ├── operation.py
│       │   ├── observation.py
│       │   ├── weather.py
│       │   ├── finance.py
│       │   ├── compliance.py
│       │   ├── integration.py
│       │   └── audit.py
│       ├── schemas/                # Pydantic request/response models
│       ├── crud/                   # data-access functions per domain
│       ├── services/               # business logic (P&L calc, GDD, recommendations)
│       ├── routers/                # FastAPI routers per domain
│       ├── auth/                   # OAuth/OIDC, JWT, RBAC dependencies
│       ├── geo/                    # GeoJSON <-> PostGIS helpers, CRS transforms
│       ├── integrations/
│       │   ├── oauth/              # provider OAuth flows
│       │   ├── isoxml/             # ISO 11783-10 parser/writer
│       │   ├── leaf.py
│       │   ├── john_deere.py
│       │   ├── trimble.py
│       │   ├── fieldview.py
│       │   └── weather/            # open-meteo, farmonaut adapters
│       ├── ai/                     # LLMClient, prompt templates, advisor, crop-plan AI
│       ├── tasks/                  # Celery app + task definitions
│       └── mcp_server/             # MCP server exposing farm data/tools
├── tests/
│   ├── conftest.py                 # testcontainers Postgres/PostGIS fixtures
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── fixtures/                       # sample GeoJSON, ISOXML, API responses
└── web/                            # Next.js 15 dashboard
    ├── package.json
    ├── app/
    ├── components/
    ├── lib/api-client.ts
    └── tests/                      # Playwright
```

The structure groups by concern (models, routers, services, integrations) so each phase adds files without restructuring.

---

## Phase 1: Foundation & Project Skeleton

### Purpose
Establish a runnable, tested, containerised skeleton: FastAPI app, PostgreSQL+PostGIS, Redis, Celery, configuration, migrations, and CI quality gates. After this phase the stack boots with `docker compose up`, a health endpoint responds, and the test/lint/type toolchain is wired. Everything else builds on this.

### Tasks

#### 1.1 — Repository, tooling, and configuration
**What:** Initialise the Python package, dependency management, linting/typing, and environment-driven config.

**Design:**
- `pyproject.toml` with dependencies listed in Technology Decisions; dev extras: `pytest`, `pytest-asyncio`, `httpx`, `testcontainers`, `ruff`, `mypy`, `pre-commit`.
- `fms/config.py` using Pydantic Settings:
```python
class Settings(BaseSettings):
    environment: Literal["dev", "test", "prod"] = "dev"
    database_url: str            # postgresql+asyncpg://...
    redis_url: str = "redis://localhost:6379/0"
    jwt_secret: str
    jwt_algorithm: str = "HS256"
    access_token_ttl_minutes: int = 30
    refresh_token_ttl_days: int = 30
    token_encryption_key: str    # Fernet key for OAuth token at-rest encryption
    llm_provider: Literal["anthropic", "openai"] = "anthropic"
    llm_api_key: str | None = None
    cors_origins: list[str] = ["http://localhost:3000"]
    model_config = SettingsConfigDict(env_file=".env", env_prefix="FMS_")
```
- `.env.example` documenting every variable.
- `ruff.toml` / `mypy` config in `pyproject.toml` (mypy strict).

**Testing:**
- `Unit: Settings loads from env with FMS_ prefix → fields populated correctly`
- `Unit: missing required FMS_DATABASE_URL → ValidationError naming the field`
- `Unit: invalid environment value → ValidationError`

#### 1.2 — Database engine, base model, and PostGIS migration
**What:** Async SQLAlchemy engine/session, declarative base with naming conventions, and the initial Alembic migration enabling PostGIS.

**Design:**
- `db/session.py`: `create_async_engine(settings.database_url)`, `async_sessionmaker`, and a `get_session()` FastAPI dependency yielding an `AsyncSession`.
- `db/base.py`: `Base(DeclarativeBase)` with a metadata `naming_convention` (so Alembic produces deterministic constraint names) and a shared `TimestampMixin` (`created_at`, `updated_at TIMESTAMPTZ DEFAULT now()`).
- Alembic env configured for async; first migration runs `CREATE EXTENSION IF NOT EXISTS postgis;` and `CREATE EXTENSION IF NOT EXISTS "pgcrypto";` (for `gen_random_uuid()`).

**Testing:**
- `Integration (testcontainers): apply migrations to fresh DB → postgis extension present, alembic_version table created`
- `Integration: get_session yields a working session that can SELECT 1`

#### 1.3 — App factory, health endpoint, and middleware
**What:** FastAPI app with CORS, request-ID logging, exception handlers, and `/healthz`.

**Design:**
- `main.py: create_app() -> FastAPI` registers routers, CORS (from `settings.cors_origins`), a global exception handler returning RFC-7807-style `{ "type", "title", "status", "detail" }`, and structured JSON logging with a per-request `X-Request-ID`.
- `GET /healthz` → `{ "status": "ok", "db": "ok" | "down", "redis": "ok" | "down" }` (pings DB and Redis).

**Testing:**
- `Integration: GET /healthz with DB+Redis up → 200, all "ok"`
- `Integration: GET /healthz with DB down → 503, db:"down"`
- `Unit: unhandled exception → 500 with problem+json body, no stack trace leaked`

#### 1.4 — Celery worker and Docker Compose stack
**What:** Celery app wired to Redis, a sample task, and a Compose stack for the full local environment.

**Design:**
- `tasks/celery_app.py`: `Celery("fms", broker=settings.redis_url, backend=settings.redis_url)`; `tasks/ping.py: @app.task def ping() -> str: return "pong"`.
- `docker-compose.yml` services: `postgres` (postgis/postgis:16-3.4), `redis`, `api`, `worker`, `web`. Healthchecks + `depends_on`. Named volume for Postgres data.
- `Dockerfile` multi-stage (uv install → slim runtime).

**Testing:**
- `Integration: enqueue ping task → result "pong" (eager mode in tests)`
- `E2E (CI): docker compose up; poll /healthz until 200 → stack boots within timeout`

### Definition of Done
Stack boots via Compose; `/healthz` green; `ruff`, `mypy --strict`, and `pytest` all pass in CI; first migration applies cleanly.

---

## Phase 2: Identity, Multi-Tenancy & RBAC

### Purpose
Every farm record is org-scoped and access-controlled. This phase delivers organizations, users, roles/permissions, membership, JWT auth, and the org-scoping dependency that all later routers depend on. It directly addresses OWASP API Security A01 (Broken Object Level/Property Authorization).

### Tasks

#### 2.1 — Identity & RBAC data model
**What:** ORM models and migration for organizations, users, roles, permissions, role_permissions, organization_memberships.

**Design:** Adopt Suggestion 1's Identity & RBAC tables verbatim (organizations, users, roles, permissions, role_permissions, organization_memberships) with `country_code CHAR(2)` and `currency` validated against ISO 3166/4217 enums. Seed roles: `owner, admin, agronomist, operator, viewer`. Seed permissions as `(resource, action)` pairs across `fields, crop_plans, operations, financials, equipment, compliance, integrations` × `read, write, delete, share`.

```python
class Organization(Base, TimestampMixin):
    __tablename__ = "organizations"
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, server_default=func.gen_random_uuid())
    name: Mapped[str]
    country_code: Mapped[str] = mapped_column(String(2))
    subscription_tier: Mapped[str] = mapped_column(default="free")
    settings: Mapped[dict] = mapped_column(JSONB, default=dict)   # hybrid: org-level preferences
```

**Testing:**
- `Integration: migration creates 6 tables + unique(organization_id,user_id) on memberships`
- `Unit: Organization with country_code "ZZ" → validation error (not ISO 3166)`
- `Integration: seed script inserts 5 roles and permission matrix idempotently`

#### 2.2 — Authentication (registration, login, JWT, refresh)
**What:** Local auth with password hashing plus JWT issuance/refresh, structured to extend to OIDC later.

**Design:**
- Endpoints:
  - `POST /auth/register` → `{ email, display_name, password, organization_name }` → creates user + org + owner membership; returns user.
  - `POST /auth/login` → `{ email, password }` → `{ access_token, refresh_token, token_type:"bearer" }`.
  - `POST /auth/refresh` → `{ refresh_token }` → new access token.
  - `GET /auth/me` → current user + memberships.
- Passwords hashed with `argon2`. Access tokens are JWTs (RFC 7519) with claims `sub` (user id), `orgs` (membership map role→org), `exp`, `iat`. Refresh tokens are opaque, stored hashed in a `refresh_tokens` table with rotation on use.

**Testing:**
- `Integration: register → 201, user+org+owner-membership exist`
- `Integration: register duplicate email → 409`
- `Integration: login valid → access+refresh tokens; decode access → correct sub/claims`
- `Integration: login wrong password → 401, generic message (no user enumeration)`
- `Integration: refresh rotates token; reusing old refresh token → 401`
- `Unit: expired access token → 401`

#### 2.3 — RBAC dependency & org scoping
**What:** Reusable FastAPI dependencies that resolve the current user, the active organization, and enforce permissions.

**Design:**
```python
async def current_user(token=Depends(bearer)) -> User: ...
def require_org() -> Callable:               # reads X-Organization-Id header, checks membership
    ...
def require_permission(resource: str, action: str) -> Callable:
    # 403 if the user's role in the active org lacks (resource, action)
    ...
```
Every later router declares `Depends(require_permission("fields", "write"))` etc. All CRUD functions take `organization_id` and filter by it — no cross-org reads possible.

**Testing:**
- `Integration: request without token → 401`
- `Integration: request with valid token but X-Organization-Id the user doesn't belong to → 403`
- `Integration: viewer role calling a write endpoint → 403`
- `Integration: owner role calling write endpoint → allowed`
- `Integration (object-level): user A requests org B's resource by id → 404 (not 403, no existence leak)`

### Definition of Done
Auth flow works end-to-end; RBAC dependency blocks unauthorised access; object-level scoping verified; OpenAPI shows secured endpoints; tests + lint + types pass.

---

## Phase 3: Farm & Field Mapping (GeoJSON core)

### Purpose
This is the spatial heart of the product and ships the first MVP feature: field mapping and boundary management. It establishes the `Organization > Farm > Field` hierarchy and the GeoJSON ↔ PostGIS pipeline that every spatial feature reuses.

### Tasks

#### 3.1 — Geo helpers (GeoJSON ↔ PostGIS, area, CRS)
**What:** A `geo/` module converting between GeoJSON (RFC 7946) and PostGIS geometries, computing area in hectares, and handling CRS.

**Design:**
- `geo/geojson.py`:
  - `geojson_to_geometry(feature_or_geometry: dict) -> WKBElement` (via `ST_GeomFromGeoJSON`, validates it's a Polygon/MultiPolygon, coerces to MultiPolygon).
  - `geometry_to_geojson(geom) -> dict` (via `ST_AsGeoJSON`).
  - `compute_area_ha(geom) -> Decimal` (transform to an equal-area projection with pyproj, then `ST_Area`/10000).
  - Input validation: reject self-intersecting polygons (`ST_IsValid`), reject coordinates outside [-180,180]/[-90,90] for WGS84.
- Pydantic models `GeoJSONPolygon`, `GeoJSONMultiPolygon` for request validation.

**Testing:**
- `Unit: valid GeoJSON polygon → MultiPolygon geometry, area within 1% of known value (fixture: a 10 ha square)`
- `Unit: self-intersecting polygon → ValidationError`
- `Unit: coordinates out of WGS84 range → ValidationError`
- `Unit: round-trip geojson → geometry → geojson preserves coordinates`

#### 3.2 — Farm & Field models and CRUD
**What:** Farms and fields with hybrid relational+JSONB attributes.

**Design:** Relational core from Suggestion 1 (`farms`, `fields`) plus a JSONB `attributes` column on `fields` (Suggestion 3) for crop/jurisdiction-specific data (e.g., soil test JSON, drainage class). Fields belong to farms; farms belong to organizations.
```python
class Field(Base, TimestampMixin):
    __tablename__ = "fields"
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, server_default=func.gen_random_uuid())
    farm_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("farms.id", ondelete="CASCADE"))
    name: Mapped[str]
    area_ha: Mapped[Decimal | None] = mapped_column(Numeric(12, 4))
    soil_type: Mapped[str | None]
    irrigation_type: Mapped[str | None]
    attributes: Mapped[dict] = mapped_column(JSONB, default=dict)
    is_active: Mapped[bool] = mapped_column(default=True)
```

**Testing:**
- `Integration: create farm under org → 201, scoped to org`
- `Integration: create field under another org's farm → 404`
- `Integration: list fields → only current org's fields returned`

#### 3.3 — Field boundary management (versioned)
**What:** Store and version field boundaries; auto-compute area; export GeoJSON.

**Design:** `field_boundaries` table from Suggestion 1 (`geometry(MultiPolygon,4326)`, `source`, `captured_at`, `is_current`, `area_ha`) with a GiST index. Setting a new current boundary flips prior `is_current=false`. `area_ha` computed via 3.1 and written back to the field.
- Endpoints:
  - `POST /farms/{farm_id}/fields` — create field, optional inline boundary GeoJSON.
  - `POST /fields/{id}/boundary` — set new current boundary (GeoJSON Feature); returns computed `area_ha`.
  - `GET /fields/{id}/boundary?format=geojson` — current boundary as a GeoJSON Feature.
  - `GET /fields/{id}/boundary/history` — all versions.
  - `GET /farms/{farm_id}/fields.geojson` — FeatureCollection of all field boundaries (for map rendering).

**Testing:**
- `Integration: POST boundary with valid GeoJSON → 201, area_ha computed and persisted on field`
- `Integration: POST second boundary → previous version is_current=false, history has 2`
- `Integration: GET fields.geojson → valid FeatureCollection, each feature has field id/name in properties`
- `Integration: POST boundary with invalid polygon → 422`
- `Integration (spatial): two overlapping fields detectable via ST_Intersects helper`

### Definition of Done
Fields and boundaries CRUD work; GeoJSON import/export round-trips; areas computed correctly; spatial index present; web map (Phase 6) can consume `fields.geojson`.

---

## Phase 4: Crops, Seasons, Plans & Input Tracking

### Purpose
Delivers the second and third MVP features — crop planning and input tracking — on top of the field hierarchy. Introduces the reference catalog (crop types/varieties, products) and the `Season > CropPlan` layer, plus the products/inputs needed for operations and costing.

### Tasks

#### 4.1 — Crop & product reference catalog
**What:** Reference tables for crop types, varieties, product categories, and products.

**Design:** From Suggestion 1: `crop_types`, `crop_varieties`, `product_categories`, `products` (with optional `gtin` for GS1 traceability, `active_ingredients`, `default_unit`, `is_restricted`). Add JSONB `attributes` to `products` for jurisdiction-specific registration data (Suggestion 3). Reference data is global but extendable per-org via an `organization_id NULL` (global) vs set (org-custom) pattern.
- Endpoints: `GET/POST /crop-types`, `GET/POST /products`, `GET /product-categories`. Seed a starter catalog (corn, soy, wheat, common fertilizers/herbicides) via a fixture.

**Testing:**
- `Integration: list crop-types returns seeded global catalog`
- `Integration: create org-custom product → visible to that org only`
- `Unit: product with restricted=true flagged for compliance checks downstream`

#### 4.2 — Seasons and crop plans
**What:** Seasons (crop years) and per-field crop plans.

**Design:** `seasons` and `crop_plans` from Suggestion 1. `crop_plans` link `season_id + field_id + crop_type_id (+ variety)`, with `planned_area_ha`, `target_yield_per_ha`, `planting_date`, `harvest_date`, and a `status` state machine: `planned → active → completed | abandoned`. A field may have at most one active crop plan per season (enforced by a partial unique index where `status IN ('planned','active')`).
- Endpoints: `GET/POST /seasons`, `GET/POST /crop-plans`, `PATCH /crop-plans/{id}` (status transitions validated).

**Testing:**
- `Integration: create crop plan for field+season → 201`
- `Integration: second active plan for same field+season → 409`
- `Unit: illegal status transition (completed → planned) → 422`
- `Integration: list crop plans filtered by season → correct subset`

#### 4.3 — Input/application tracking (lightweight work records)
**What:** Record input applications (product, rate, area, cost) against a field/crop plan — the input-tracking MVP feature. (Full operations/work-order model arrives in Phase 5; here we ship the minimal application record.)

**Design:** Introduce `work_records` and `work_record_products` (Suggestion 1) but only the fields needed for input tracking now: `field_id`, `crop_plan_id`, `operation_type` (`spraying|fertilizing|planting`), `started_at`, `actual_area_ha`, and product lines `{ product_id, rate_per_ha, rate_unit, total_quantity, cost_per_unit, total_cost }`. `total_cost` auto-computed (`rate_per_ha * area_ha * cost_per_unit`, or explicit override). Source defaults to `manual`.
- Endpoints: `POST /work-records` (with embedded product lines), `GET /fields/{id}/inputs?season=...` (aggregated input summary).

**Testing:**
- `Integration: create application record with 2 product lines → totals computed`
- `Unit: total_cost = rate_per_ha * area * cost_per_unit when not overridden`
- `Integration: input summary per field aggregates product quantities and cost`
- `Integration: restricted product application flagged in response`

### Definition of Done
Reference catalog seeded; seasons/crop plans with state machine; input applications recorded with correct costing; per-field input summaries returned; tests + lint + types pass.

---

## Phase 5: Equipment, Operations & Harvest Records

### Purpose
Completes the operational core: equipment management (MVP feature), the full work-order/work-record model (ADAPT WorkOrder/WorkRecord), and harvest/yield records. After this phase the system captures the full lifecycle of a season's field operations.

### Tasks

#### 5.1 — Equipment management
**What:** Equipment catalog with maintenance records.

**Design:** `equipment_types`, `equipment`, `equipment_maintenance` from Suggestion 1, with `isobus_name` and `telematics_id` columns reserved for Phase 7. JSONB `attributes` for manufacturer-specific specs (Suggestion 3). `equipment.status`: `active|maintenance|retired`.
- Endpoints: `GET/POST /equipment`, `POST /equipment/{id}/maintenance`, `GET /equipment/{id}/maintenance`.

**Testing:**
- `Integration: create equipment → scoped to org`
- `Integration: add maintenance with next_due_at → appears in due-soon query`
- `Unit: retired equipment excluded from active-equipment listing by default`

#### 5.2 — Work orders & full work records
**What:** Plan operations (work orders) and record their execution (work records) with equipment, workers, weather, and products.

**Design:** Full `operation_types`, `work_orders`, `work_records`, `work_record_equipment`, `work_record_workers` from Suggestion 1 (extending the partial `work_records` from 4.3 via migration). Work order state machine: `pending → in_progress → completed | cancelled`. A work record can reference a work order or stand alone (e.g., an imported telemetry record). `weather_conditions`, `temperature_c`, `wind_speed_kmh`, etc., captured for spray compliance.
- Endpoints: `GET/POST /work-orders`, `PATCH /work-orders/{id}` (status), `POST /work-records` (extended), `GET /work-records?field=&season=&type=`.

**Testing:**
- `Integration: create work order → pending; transition to completed creates/links work record`
- `Integration: work record with equipment + workers + products → all junctions persisted`
- `Unit: cancel a completed work order → 422`
- `Integration: filter work records by operation type and date range`

#### 5.3 — Harvest & yield records
**What:** Capture harvest results and compute yield per hectare.

**Design:** `harvest_records` from Suggestion 1, linked to a `crop_plan` + `field` (+ originating `work_record`). `yield_per_ha` computed from `total_yield / actual_area`. Completing a harvest work record on the last field of a crop plan offers to transition the plan to `completed`.
- Endpoints: `POST /harvest-records`, `GET /crop-plans/{id}/yield` (total + per-ha + vs target).

**Testing:**
- `Integration: create harvest record → yield_per_ha computed`
- `Integration: crop plan yield endpoint → actual vs target_yield_per_ha delta`
- `Unit: moisture/test-weight stored; grade optional`

### Definition of Done
Equipment + maintenance, full work-order/record lifecycle, and harvest records all functioning with correct computed fields and state machines; tests + lint + types pass.

---

## Phase 6: Weather Integration, Financial P&L, Compliance & Web Dashboard

### Purpose
Ships the remaining three MVP features (weather integration, financial reporting & P&L, compliance tracking) and the Next.js dashboard that makes the MVP usable. Weather and the dashboard depend on Phase 3 geometry; financials depend on Phases 4–5 cost data.

### Tasks

#### 6.1 — Weather integration
**What:** Pull and store weather observations per field/farm and compute agronomic metrics (Growing Degree Days).

**Design:** `weather_stations`, `weather_observations` from Suggestion 1. A weather adapter interface:
```python
class WeatherProvider(Protocol):
    async def fetch_daily(self, lat: float, lon: float, start: date, end: date) -> list[DailyWeather]: ...
```
Implement `OpenMeteoProvider` (free, no key) as default; `FarmonautProvider` stub for Phase 8. A Celery beat task fetches daily weather for each field centroid and stores observations, computing `gdd` (`max(0, (tmax+tmin)/2 - base_temp)`, base configurable per crop). Short-TTL Redis cache on forecast calls.
- Endpoints: `GET /fields/{id}/weather?from=&to=`, `GET /fields/{id}/weather/gdd?crop_plan=`.

**Testing:**
- `Integration (mocked HTTP): OpenMeteo response → observations stored, gdd computed`
- `Unit: GDD with tmax=30 tmin=10 base=10 → 10`
- `Unit: GDD never negative`
- `Integration: weather fetch for field uses boundary centroid`

#### 6.2 — Financial transactions, P&L, and field-level profitability
**What:** Record financial transactions and compute field/season-level P&L — the headline differentiator (field-level profitability replacing whole-farm averages).

**Design:** `account_categories`, `financial_transactions`, `budgets` from Suggestion 1. Transactions can be tagged to `farm/field/season` and optionally linked to a `work_record` (so input costs auto-flow into P&L). A `PnLService`:
```python
def field_pnl(org_id, field_id, season_id) -> PnLReport
# revenue = sum(harvest sales) ; costs = sum(input costs + tagged expenses + allocated overheads)
# returns { revenue, costs_by_category, gross_margin, margin_per_ha }
```
Costs are sourced from both `work_record_products.total_cost` and standalone `financial_transactions`. Multi-currency: amounts stored with `currency` (ISO 4217); reports computed per org base currency (FX conversion out of MVP scope — same-currency assumed, flagged otherwise).
- Endpoints: `GET/POST /transactions`, `GET /reports/pnl?scope=field|farm|season&id=`, `GET /reports/pnl.csv` (export).

**Testing:**
- `Unit: field P&L = harvest revenue - (input costs + tagged expenses); margin_per_ha = gross/area`
- `Integration: input applications + a fuel expense + harvest sale → correct P&L breakdown by category`
- `Integration: P&L CSV export → well-formed, totals match JSON report`
- `Unit: mixed currencies in scope → report flags currency_mismatch`

#### 6.3 — Compliance tracking
**What:** Track compliance requirements, deadlines, and link supporting documents.

**Design:** `compliance_requirements` and `documents` from Suggestion 1. Requirements have `frequency` (`annual|per_application|on_change`), `due_date`, and `status` (`pending|compliant|non_compliant|expired`). A nightly Celery task flips overdue items to `expired` and surfaces upcoming deadlines. Restricted-product applications (from 4.1/4.3) automatically create a `per_application` compliance record requiring a recorded SDS/label document.
- Endpoints: `GET/POST /compliance/requirements`, `PATCH /compliance/requirements/{id}`, `POST /documents` (upload to object storage; store metadata), `GET /compliance/dashboard` (status counts + upcoming due).

**Testing:**
- `Integration: requirement past due_date after nightly task → status expired`
- `Integration: restricted product application → auto-created per_application requirement`
- `Integration: upload document linked to work_record → retrievable via related_entity/related_id`

#### 6.4 — Next.js dashboard (MVP)
**What:** Web UI for auth, field map, crop plans, operations, weather, P&L, and compliance.

**Design:** Next.js 15 App Router + TypeScript + shadcn/ui + MapLibre GL JS. `lib/api-client.ts` is a typed client generated from the OpenAPI 3.1 spec (`openapi-typescript`). Pages: login, org switcher, fields map (renders `fields.geojson`, draw/edit boundaries), field detail (boundary, crop plan, inputs, weather chart, P&L card), operations list, compliance dashboard. Server Components fetch via the API; auth token stored in httpOnly cookie set by a Next route handler proxying `/auth/login`.

**Testing:**
- `E2E (Playwright): login → fields map renders boundaries from API`
- `E2E: draw a field boundary → POST persists → reload shows it`
- `E2E: field detail shows P&L card with values matching API`
- `E2E: unauthenticated visit to /fields → redirected to /login`

### Definition of Done
All six MVP features usable end-to-end through the dashboard; weather/P&L/compliance computed correctly; OpenAPI-typed client in use; backend + web tests + lint + types pass; Docker stack runs the web app.

---

## Phase 7: Interoperability — OAuth Providers & ISOXML

### Purpose
Delivers the core anti-lock-in promise and the v1.1 equipment-telematics-integration feature: connect third-party farm-data platforms via OAuth 2.0, import/export ISOXML, and normalise everything into the internal model. This is the project's primary differentiator versus closed ecosystems.

### Tasks

#### 7.1 — Integration framework & encrypted token storage
**What:** Provider registry, OAuth connection storage, and a sync-job framework.

**Design:** `integration_providers`, `organization_integrations`, `sync_logs` from Suggestion 1. Access/refresh tokens encrypted at rest with Fernet (`settings.token_encryption_key`). A `Provider` interface:
```python
class FarmDataProvider(Protocol):
    name: str
    async def authorize_url(self, redirect_uri: str, state: str) -> str: ...
    async def exchange_code(self, code: str) -> OAuthTokens: ...
    async def refresh(self, refresh_token: str) -> OAuthTokens: ...
    async def fetch_fields(self, conn) -> list[NormalizedField]: ...      # GeoJSON boundaries
    async def fetch_operations(self, conn, since: datetime) -> list[NormalizedWorkRecord]: ...
```
Normalisation maps each provider's payloads into internal Pydantic DTOs (boundaries → GeoJSON, operations → work records). OAuth flow endpoints: `GET /integrations/{provider}/connect` (redirect), `GET /integrations/{provider}/callback` (exchange + store), `POST /integrations/{id}/sync` (enqueue Celery sync job).

**Testing:**
- `Unit: tokens encrypted at rest (DB column is not plaintext); decrypt round-trips`
- `Integration (mocked OAuth): callback with valid code → tokens stored encrypted, status connected`
- `Integration: expired token triggers refresh before sync; refresh failure → status expired`
- `Integration: sync job writes a sync_log row with records_processed`

#### 7.2 — Leaf Agriculture adapter (unified) + John Deere
**What:** Implement the Leaf unified adapter first (covers multiple brands), then a direct John Deere adapter.

**Design:** `LeafProvider` uses Leaf API key + connects user provider accounts; `fetch_fields` returns GeoJSON (Leaf normalises to GeoJSON already), `fetch_operations` maps Leaf operation files to work records. `JohnDeereProvider` implements OAuth 2.0 Authorization Code against Operations Center, mapping field boundaries and field-operation (as-applied/as-planted/harvest) data. Imported records get `source` set to provider name and `external_ref` set to the provider's record id (idempotent upsert on `external_ref`).

**Testing:**
- `Integration (mocked Leaf API, fixture payloads): sync → fields + boundaries created, work records created`
- `Integration: re-running sync → no duplicate records (upsert on external_ref)`
- `Integration (mocked JD API): field boundaries imported as GeoJSON → valid geometries`

#### 7.3 — ISOXML import/export (ISO 11783-10)
**What:** Parse ISOXML TASKDATA and export work records as ISOXML.

**Design:** `integrations/isoxml/` using `lxml`. `parse_taskdata(zip_or_dir) -> IsoxmlTaskData` maps ISOXML `PFD` (Partfield) → Field/boundary, `TSK` (Task) → WorkRecord, `PDT` (Product) → Product, `WKR` (Worker) → user/worker, `DVC` (Device) → Equipment, allocations → junction rows. `write_taskdata(work_records) -> bytes` produces a TASKDATA.XML zip. Endpoint: `POST /import/isoxml` (multipart zip), `GET /work-records/export.isoxml?season=`.

**Testing:**
- `Fixture-based unit: parse sample TASKDATA.XML (committed fixture) → expected fields/tasks/products`
- `Unit: round-trip export then re-import → equivalent work records`
- `Integration: import zip → fields with GeoJSON boundaries + work records created`
- `Unit: malformed ISOXML → 422 with descriptive error`

### Definition of Done
At least Leaf + John Deere + ISOXML import/export working against mocked APIs/fixtures; tokens encrypted; syncs idempotent; data normalised into the internal model; tests + lint + types pass.

---

## Phase 8: Agronomic Depth — Pest/Disease, Scouting, Satellite & Yield Prediction

### Purpose
Adds v1.1 agronomic features: a pest/disease library, scouting/observation capture (ADAPT Observation), satellite NDVI ingestion, and a baseline yield-prediction model. These deepen the agronomic value and feed the AI features in Phase 9.

### Tasks

#### 8.1 — Pest/disease library & scouting
**What:** Reference pest/disease library and field scouting reports with geolocated observations.

**Design:** `pest_disease_library`, `scouting_reports`, `scouting_observations` from Suggestion 1. Scouting reports carry a GPS `Point` location, `growth_stage`, `overall_health`, and observations referencing the library with `severity`, `coverage_pct`, and `photo_urls`. Seed a starter library for major row crops.
- Endpoints: `GET /pest-disease`, `POST /scouting-reports` (with observations + photos), `GET /fields/{id}/scouting`.

**Testing:**
- `Integration: create scouting report with 2 observations + photos → persisted, geolocated`
- `Integration: scouting history per field ordered by date`
- `Unit: observation referencing unknown pest_disease_id → 422`

#### 8.2 — Satellite NDVI ingestion
**What:** Fetch and store time-series NDVI/vegetation indices per field (backlog feature, foundation for yield prediction).

**Design:** `FarmonautProvider` (from 6.1 stub) fetches NDVI for a field boundary; store as `field_index_observations(field_id, observed_at, index_type, mean_value, raster_url)`. PICS-style imagery metadata stored alongside. Celery task refreshes on the provider's revisit cadence (~5 days for Sentinel).
- Endpoints: `GET /fields/{id}/ndvi?from=&to=` (time series), `GET /fields/{id}/ndvi/latest`.

**Testing:**
- `Integration (mocked Farmonaut): NDVI series stored for field boundary`
- `Unit: index value out of [-1,1] → rejected`
- `Integration: NDVI time series returned sorted, gap-tolerant`

#### 8.3 — Baseline yield prediction
**What:** Mid-season yield estimate per crop plan from NDVI trend, GDD accumulation, and weather deviation.

**Design:** `services/yield_prediction.py`: a transparent baseline regression combining cumulative GDD, peak/mean NDVI, and precipitation-vs-normal into an estimated `yield_per_ha`, calibrated against historical `harvest_records` for the crop type when available (falls back to crop-type defaults). Returns a point estimate + confidence band + the input features used (for explainability — addresses the standards.md note on AI-recommendation provenance).
- Endpoint: `GET /crop-plans/{id}/yield-forecast`.

**Testing:**
- `Unit: forecast with strong NDVI + adequate GDD → above-default estimate`
- `Unit: missing NDVI data → falls back to crop-type default, lower confidence`
- `Integration: forecast response includes feature breakdown for explainability`
- `Integration: with historical harvests present → model calibrated (deterministic seed)`

### Definition of Done
Pest/disease + scouting capture, NDVI ingestion, and an explainable baseline yield forecast all functioning; tests + lint + types pass.

---

## Phase 9: AI-Native Layer — Advisor, Crop-Plan AI & MCP Server

### Purpose
Delivers the project's AI-native differentiators: a natural-language farm advisor grounded in the farm's own data, AI-assisted crop planning, automated record generation from telemetry, and an MCP server exposing farm data/tools to external AI agents. Depends on the data and integrations from all prior phases.

### Tasks

#### 9.1 — LLM client & prompt infrastructure
**What:** Provider-agnostic LLM client with prompt templates, tool-calling, and cost/latency logging.

**Design:** `ai/client.py: LLMClient` wrapping the Anthropic SDK (default) with an OpenAI fallback, selected by `settings.llm_provider`. Supports tool/function calling and streaming. All calls logged (model, tokens, latency, org) for cost tracking. Prompt templates live in `ai/prompts/` as versioned text with explicit system prompts. Guardrail: every AI agronomic output carries a `disclaimer` and a `sources` list (which farm records informed it) to address provenance/liability gaps noted in standards.md.

**Testing:**
- `Unit (mocked LLM): client routes to configured provider; fallback on primary failure`
- `Unit: tool-call response parsed into structured action`
- `Unit: every advisor response includes disclaimer + sources fields`

#### 9.2 — MCP server (farm data resources & tools)
**What:** An MCP server exposing read resources and action tools over the farm's data, per standards.md.

**Design:** `mcp_server/` using the Python MCP SDK. Resources: `field://{id}`, `crop-plan://{id}`, `weather://field/{id}`, `scouting://field/{id}`. Tools: `get_field_pnl`, `list_due_compliance`, `get_yield_forecast`, `search_pest_disease`, `record_observation` (write, permission-checked). The server authenticates with a scoped service token tied to an org and reuses the Phase 2 RBAC checks. Runs as a separate process in Compose.

**Testing:**
- `Integration: MCP list_resources → field/crop-plan/weather/scouting resources for the org`
- `Integration: MCP tool get_field_pnl → matches REST P&L for the same field`
- `Integration: MCP write tool with viewer-scoped token → permission denied`
- `Integration: MCP cannot access another org's resources`

#### 9.3 — Natural-language farm advisor
**What:** A chat endpoint answering agronomic questions grounded in the org's data via the MCP tools.

**Design:** `POST /advisor/chat` → `{ messages: [...] }`. The advisor uses `LLMClient` with the MCP tools as callable functions (pest ID, application timing, treatment options, P&L questions). It retrieves only the current org's data (RBAC-enforced). Responses include `answer`, `sources` (records cited), and a `disclaimer`. Conversation history optionally persisted per user.

**Testing:**
- `Integration (mocked LLM + real tools): "what's my corn field's margin per ha?" → calls get_field_pnl, answer cites the field`
- `Integration: pest question → calls search_pest_disease, returns library entry`
- `Integration: advisor never returns another org's data (RBAC enforced on tools)`
- `Unit: response schema always includes sources + disclaimer`

#### 9.4 — AI-assisted crop planning & telemetry-to-record generation
**What:** Recommend crop rotations/planting populations per field, and auto-generate work records from imported telemetry.

**Design:**
- `services/crop_plan_ai.py`: given field history (prior crop plans, yields), soil type, weather normals, and product costs, the LLM proposes a rotation + target population with rationale and an estimated margin (uses yield-prediction service for grounding). Output is a draft `crop_plan` the user accepts/edits — never auto-committed.
- `services/telemetry_to_record.py`: on integration sync (Phase 7), raw as-applied/as-planted payloads are converted into structured `work_records` + product/equipment allocations, with a confidence flag; low-confidence records are queued for user review rather than auto-confirmed.
- Endpoints: `POST /crop-plans/recommend?field=&season=`, sync hook in Phase 7 pipeline.

**Testing:**
- `Integration (mocked LLM): recommend for a field with corn-then-soy history → suggests rotation with rationale + margin estimate`
- `Integration: recommendation returns a draft (status=planned), not auto-active`
- `Integration: telemetry payload → work record with source=telematics, review flag set when fields incomplete`
- `Unit: recommendation always includes explainability (features + disclaimer)`

### Definition of Done
LLM client, MCP server, advisor, crop-plan recommendations, and telemetry-to-record generation all working against mocked LLMs; RBAC enforced through MCP tools; every AI output carries sources + disclaimer; tests + lint + types pass.

---

## Phase 10: Hardening — Security, Rate Limiting, Audit, Observability & Release

### Purpose
Brings the platform to production readiness against OWASP API Security Top 10, completes the compliance audit trail, adds observability, and packages for self-hosted and SaaS deployment.

### Tasks

#### 10.1 — Audit log & data-subject rights
**What:** Generic audit trail across all mutations and GDPR/EU-Data-Act data-export/erase support.

**Design:** `audit_log` table from Suggestion 1 with JSONB `old_values`/`new_values`, populated by a SQLAlchemy event listener (after_insert/update/delete) capturing org, user, entity, action, and diffs. PII-bearing fields (user names/emails) support export (`GET /me/export` → JSON bundle) and erasure (`DELETE /me` → anonymise user, retain farm records per EU Code of Conduct on farmer data ownership).

**Testing:**
- `Integration: update a field → audit_log row with old/new values`
- `Integration: data export bundle contains the user's PII and memberships`
- `Integration: erase request anonymises user but preserves work records`

#### 10.2 — Rate limiting, secrets, and security headers
**What:** Address OWASP API Security Top 10 across the API surface.

**Design:** Redis-backed sliding-window rate limiter (per-token + per-IP) on auth and write endpoints (A04). Security headers + strict CORS. Secrets only via env/secret store (A08); confirm OAuth tokens encrypted (A02). Input validation already enforced by Pydantic (A03). Add a dependency/SCA scan and `bandit` to CI. Object-level authorization tests from Phase 2 extended to every resource (A01).

**Testing:**
- `Integration: exceeding rate limit → 429 with Retry-After`
- `Integration: security headers present on all responses`
- `Integration (matrix): for each resource, cross-org access → 404; insufficient role → 403`
- `CI: bandit + dependency scan pass (no high severity)`

#### 10.3 — Observability & operational endpoints
**What:** Structured logging, metrics, and tracing.

**Design:** OpenTelemetry instrumentation for FastAPI + SQLAlchemy + Celery; Prometheus `/metrics`; per-request `X-Request-ID` propagated to logs and Celery tasks. Sync-job and LLM-cost dashboards (counts, latencies, token spend per org).

**Testing:**
- `Integration: /metrics exposes request + task counters`
- `Integration: request id propagates from API into a Celery task log`

#### 10.4 — Release packaging & docs
**What:** Production Docker images, deployment docs, and seed/demo data.

**Design:** Multi-stage production Dockerfiles for api/worker/web/mcp; `docker-compose.prod.yml` with env-based secrets; Alembic migrations run on startup via an entrypoint guard; a `seed-demo` command creating a sample farm with fields/crop plans/operations for evaluation. README updated with self-hosted and SaaS instructions; OpenAPI spec published.

**Testing:**
- `E2E (CI): prod compose up → migrate → /healthz green → seed-demo → dashboard renders demo farm`
- `Smoke: OpenAPI spec validates as OpenAPI 3.1`

### Definition of Done
OWASP Top 10 mitigations verified; audit trail + data-subject rights working; observability live; production images build and boot with demo data; full test suite + lint + types + security scans pass.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Skeleton            ─── required by everything
    │
Phase 2: Identity, Multi-Tenancy & RBAC   ─── requires 1
    │
Phase 3: Farm & Field Mapping (GeoJSON)   ─── requires 2
    │
Phase 4: Crops, Seasons, Plans & Inputs   ─── requires 3
    │
Phase 5: Equipment, Operations & Harvest  ─── requires 4
    │
Phase 6: Weather, P&L, Compliance, Web    ─── requires 5 (web reuses Phase 3 geometry)
    │
    ├── Phase 7: Interoperability (OAuth/ISOXML) ─── requires 5; can parallel with Phase 8
    └── Phase 8: Agronomic Depth (pest/NDVI/yield) ─── requires 5; can parallel with Phase 7
            │
Phase 9: AI-Native Layer (advisor/MCP/crop-AI) ─── requires 7 + 8
    │
Phase 10: Hardening & Release             ─── requires 9 (and audits all prior phases)
```

**Parallelism opportunities:**
- Phases 7 (Interoperability) and 8 (Agronomic Depth) are independent after Phase 5 and can be built concurrently by separate developers/agents.
- Within Phase 6, weather (6.1), financials (6.2), and compliance (6.3) are independent and can be built in parallel before the dashboard (6.4) integrates them.
- Within Phase 7, the three provider/format adapters (Leaf, John Deere, ISOXML) are independent once 7.1 (framework) exists.

**Estimated scope:** Large — full-stack, multi-integration, AI-native platform (10 phases, 33 tasks).

---

## Definition of Done (per phase)

Every phase must satisfy all of the following before it is considered complete:

1. All tasks in the phase implemented.
2. All unit and integration tests for the phase pass (testcontainers Postgres/PostGIS for DB-backed tests; external APIs and LLMs mocked).
3. `ruff` lint + format clean.
4. `mypy --strict` passes.
5. Docker build succeeds; affected services boot under `docker compose up`.
6. The phase's feature works end-to-end (REST and, where applicable, the web dashboard).
7. New config options added to `.env.example` and documented.
8. New API endpoints appear in the auto-generated OpenAPI 3.1 spec and `/docs`.
9. Alembic migration(s) created, apply cleanly forward, and (where feasible) downgrade.
10. New external-API or LLM interactions covered by mocked integration tests with committed fixtures.
11. Standards touched by the phase (GeoJSON, ISOXML, OAuth, OWASP, MCP) verified by an explicit test or check.
```
