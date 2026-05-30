# Data Model Suggestion 2: Event-Sourced / Audit-First

> Project: Farm Management Software · Created: 2026-05-24

## Philosophy

This model treats every change to every farm entity as an immutable **domain event** stored in an append-only event store. The current state of any field, crop plan, or operation is derived by replaying its event stream. Materialised read models (views) are rebuilt from events to serve common query patterns (field dashboards, season summaries, financial reports).

The approach is inspired by **CQRS (Command Query Responsibility Segregation)** and **event sourcing** patterns used in financial systems, logistics platforms, and compliance-heavy domains. In agriculture, this is particularly powerful because: (a) regulatory compliance increasingly demands a complete, tamper-evident history of every input application, chemical use, and harvest movement; (b) carbon credit and sustainability reporting requires proving what happened at a specific field on a specific date; (c) AI-driven analytics benefit from the complete operational history rather than just current state.

The event store is the single source of truth. Read models are projections that can be rebuilt, reshaped, or extended without modifying historical data. New analytics requirements (e.g., a carbon accounting projection) can be added by creating a new materialised view that replays the entire event history.

**Best for:** Farm management platforms where regulatory compliance, carbon credit verification, full traceability, and AI-powered temporal analytics are primary requirements.

**Trade-offs:**
- (+) Complete, immutable audit trail — every change to every entity is preserved forever
- (+) Temporal queries are native — "what was the state of field X on March 15?" is a simple event replay
- (+) New read models can be added without schema migration — just create a new projection
- (+) Natural fit for carbon credit MRV (Measurement, Reporting, Verification)
- (+) AI training data is richer — full history of decisions and outcomes
- (-) Higher complexity — developers must understand event sourcing and CQRS patterns
- (-) Eventually consistent read models — writes to the event store are not immediately reflected in read views
- (-) Storage grows linearly with every change — requires archival/compaction strategy
- (-) Debugging is harder — current state requires replaying events rather than a single row lookup
- (-) Reporting queries are indirect — must query materialised views rather than source tables

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ADAPT Standard (AgGateway) | ADAPT Documents (Plan, WorkOrder, WorkRecord) map to event sequences rather than mutable rows. Each document lifecycle is a stream of events. |
| ISO 11783-10 (ISOXML) | ISOXML Task records are ingested as `OperationRecorded` events. The as-applied data from equipment is naturally event-shaped. |
| RFC 7946 (GeoJSON) | Field boundary changes are `BoundaryUpdated` events with GeoJSON payloads stored in the event data. |
| EU Code of Conduct on Ag Data | Farmer data sovereignty is enforced by the immutable event log — data cannot be silently modified or deleted. |
| Carbon Credit MRV | The event store provides a verifiable, timestamped record of every practice change, input application, and yield outcome needed for carbon credit verification. |
| OADA (Open Ag Data Alliance) | The event-first approach aligns with OADA's principle that farmers own their data history. Event streams can be exported as complete farm data packages. |

---

## Event Store (Core)

```sql
-- ============================================================
-- EVENT STORE — THE SINGLE SOURCE OF TRUTH
-- ============================================================

CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,             -- aggregate root ID (field, crop_plan, etc.)
    stream_type     VARCHAR(100) NOT NULL,      -- Field, CropPlan, WorkRecord, Equipment, etc.
    event_type      VARCHAR(150) NOT NULL,      -- FieldCreated, CropPlanApproved, OperationRecorded, etc.
    event_version   INTEGER NOT NULL,           -- sequence number within this stream
    event_data      JSONB NOT NULL,             -- the full event payload
    metadata        JSONB NOT NULL DEFAULT '{}', -- correlation_id, causation_id, user_agent, ip
    organization_id UUID NOT NULL,              -- tenant isolation
    actor_id        UUID,                       -- user who caused the event (NULL for system events)
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, event_version)           -- optimistic concurrency control
);

-- Partition by month for manageability
-- In production, use declarative partitioning:
-- CREATE TABLE event_store (...) PARTITION BY RANGE (recorded_at);

CREATE INDEX idx_events_stream ON event_store(stream_id, event_version);
CREATE INDEX idx_events_type ON event_store(stream_type, event_type);
CREATE INDEX idx_events_org ON event_store(organization_id, recorded_at);
CREATE INDEX idx_events_occurred ON event_store(occurred_at);
CREATE INDEX idx_events_actor ON event_store(actor_id) WHERE actor_id IS NOT NULL;

-- GIN index for querying inside event payloads
CREATE INDEX idx_events_data ON event_store USING GIN(event_data jsonb_path_ops);
```

### Event Type Taxonomy

```
-- FIELD LIFECYCLE
FieldCreated              { name, farm_id, area_ha, soil_type, irrigation_type }
FieldUpdated              { changed_fields: { name: "North 40" } }
FieldDeactivated          { reason }
BoundaryUpdated           { geojson: { type: "MultiPolygon", coordinates: [...] }, source, area_ha }
ZoneCreated               { zone_type, name, geojson, area_ha }

-- CROP PLANNING
CropPlanCreated           { season_id, field_id, crop_type_id, variety_id, planned_area_ha }
CropPlanUpdated           { changed_fields: { target_yield_per_ha: 12.5 } }
CropPlanApproved          { approved_by }
CropPlanAbandoned         { reason }

-- OPERATIONS
WorkOrderCreated          { operation_type, field_id, planned_date, assigned_to }
WorkOrderAssigned         { assigned_to }
WorkOrderCompleted        { completed_at }
WorkOrderCancelled        { reason }
OperationRecorded         { operation_type, field_id, started_at, completed_at, area_ha,
                            products: [{ product_id, rate_per_ha, total_qty }],
                            equipment: [{ equipment_id, hours }],
                            workers: [{ user_id, hours }],
                            weather: { temp_c, wind_kmh, humidity_pct },
                            source: "manual"|"isoxml"|"telematics" }

-- HARVEST
HarvestRecorded           { field_id, crop_plan_id, total_yield, yield_unit, moisture_pct,
                            test_weight, grade, storage_location }

-- SCOUTING
ScoutingReportCreated     { field_id, scouted_by, scouted_at, location_geojson, growth_stage }
ObservationAdded          { pest_disease_id, type, severity, coverage_pct, photo_urls }

-- EQUIPMENT
EquipmentRegistered       { name, make, model, serial_number, equipment_type }
EquipmentUpdated          { changed_fields }
MaintenanceRecorded       { maintenance_type, description, cost, performed_at }

-- FINANCIAL
TransactionRecorded       { category, type, amount, currency, date, description, vendor }
BudgetSet                 { season_id, field_id, category, amount, currency }

-- WEATHER
WeatherObserved           { station_id, temp_max_c, temp_min_c, precipitation_mm, ... }

-- INTEGRATION
IntegrationConnected      { provider, external_org_id }
SyncCompleted             { provider, direction, records_processed }
SyncFailed                { provider, error }
```

## Materialised Read Models (Projections)

```sql
-- ============================================================
-- READ MODEL: CURRENT FIELD STATE
-- Rebuilt by replaying all Field* and Boundary* events per stream
-- ============================================================

CREATE TABLE rm_fields (
    id              UUID PRIMARY KEY,          -- same as stream_id
    farm_id         UUID NOT NULL,
    organization_id UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(50),
    area_ha         NUMERIC(12, 4),
    soil_type       VARCHAR(100),
    irrigation_type VARCHAR(100),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    current_boundary geometry(MultiPolygon, 4326),
    boundary_source VARCHAR(100),
    last_event_version INTEGER NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_fields_org ON rm_fields(organization_id);
CREATE INDEX idx_rm_fields_farm ON rm_fields(farm_id);
CREATE INDEX idx_rm_fields_geom ON rm_fields USING GIST(current_boundary);

-- ============================================================
-- READ MODEL: CURRENT CROP PLANS
-- ============================================================

CREATE TABLE rm_crop_plans (
    id              UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    season_id       UUID NOT NULL,
    field_id        UUID NOT NULL,
    crop_type       VARCHAR(255),
    crop_variety    VARCHAR(255),
    planned_area_ha NUMERIC(12, 4),
    target_yield_per_ha NUMERIC(10, 2),
    status          VARCHAR(50) NOT NULL,
    planting_date   DATE,
    harvest_date    DATE,
    last_event_version INTEGER NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_plans_org ON rm_crop_plans(organization_id);
CREATE INDEX idx_rm_plans_season ON rm_crop_plans(season_id);
CREATE INDEX idx_rm_plans_field ON rm_crop_plans(field_id);

-- ============================================================
-- READ MODEL: OPERATION TIMELINE (denormalised for fast reads)
-- ============================================================

CREATE TABLE rm_operations (
    id              UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    field_id        UUID NOT NULL,
    field_name      VARCHAR(255),
    farm_name       VARCHAR(255),
    season_id       UUID,
    crop_plan_id    UUID,
    operation_type  VARCHAR(100) NOT NULL,
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    area_ha         NUMERIC(12, 4),
    product_summary TEXT,                      -- "Roundup @ 2.5 L/ha, AMS @ 1 kg/ha"
    equipment_summary TEXT,                    -- "JD 8370R + Hagie STS16"
    total_cost      NUMERIC(14, 2),
    currency        CHAR(3),
    weather_summary TEXT,
    source          VARCHAR(50),
    recorded_by     VARCHAR(255),
    last_event_version INTEGER NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_ops_org ON rm_operations(organization_id);
CREATE INDEX idx_rm_ops_field ON rm_operations(field_id);
CREATE INDEX idx_rm_ops_date ON rm_operations(started_at);
CREATE INDEX idx_rm_ops_type ON rm_operations(operation_type);

-- ============================================================
-- READ MODEL: FIELD-SEASON FINANCIAL SUMMARY
-- ============================================================

CREATE TABLE rm_field_season_financials (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    farm_id         UUID NOT NULL,
    field_id        UUID NOT NULL,
    season_id       UUID NOT NULL,
    total_income    NUMERIC(14, 2) DEFAULT 0,
    total_expense   NUMERIC(14, 2) DEFAULT 0,
    seed_cost       NUMERIC(14, 2) DEFAULT 0,
    fertilizer_cost NUMERIC(14, 2) DEFAULT 0,
    chemical_cost   NUMERIC(14, 2) DEFAULT 0,
    fuel_cost       NUMERIC(14, 2) DEFAULT 0,
    labour_cost     NUMERIC(14, 2) DEFAULT 0,
    other_expense   NUMERIC(14, 2) DEFAULT 0,
    revenue         NUMERIC(14, 2) DEFAULT 0,
    profit          NUMERIC(14, 2) DEFAULT 0,
    currency        CHAR(3) DEFAULT 'USD',
    last_event_version INTEGER NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    UNIQUE (field_id, season_id)
);

CREATE INDEX idx_rm_financials_org ON rm_field_season_financials(organization_id);
CREATE INDEX idx_rm_financials_season ON rm_field_season_financials(season_id);

-- ============================================================
-- READ MODEL: CARBON / SUSTAINABILITY METRICS
-- Built by replaying OperationRecorded, HarvestRecorded events
-- ============================================================

CREATE TABLE rm_carbon_metrics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    field_id        UUID NOT NULL,
    season_id       UUID NOT NULL,
    total_n_applied_kg NUMERIC(12, 2) DEFAULT 0,
    total_p_applied_kg NUMERIC(12, 2) DEFAULT 0,
    total_k_applied_kg NUMERIC(12, 2) DEFAULT 0,
    total_chemical_applications INTEGER DEFAULT 0,
    tillage_passes  INTEGER DEFAULT 0,
    cover_crop_planted BOOLEAN DEFAULT false,
    fuel_consumed_l NUMERIC(12, 2) DEFAULT 0,
    estimated_ghg_kg_co2e NUMERIC(14, 2),
    yield_tonnes    NUMERIC(12, 2),
    yield_per_ha    NUMERIC(10, 2),
    last_event_version INTEGER NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    UNIQUE (field_id, season_id)
);

CREATE INDEX idx_rm_carbon_org ON rm_carbon_metrics(organization_id);
```

## Reference Data (Mutable — Not Event-Sourced)

```sql
-- ============================================================
-- REFERENCE DATA — these change rarely and don't need event sourcing
-- ============================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    country_code    CHAR(2) NOT NULL,
    subscription_tier VARCHAR(50) DEFAULT 'free',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'local',
    auth_subject    VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organization_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE TABLE farms (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    country_code    CHAR(2) NOT NULL,
    timezone        VARCHAR(50) DEFAULT 'UTC',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE crop_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    scientific_name VARCHAR(255),
    crop_group      VARCHAR(100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE crop_varieties (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    crop_type_id    UUID NOT NULL REFERENCES crop_types(id),
    name            VARCHAR(255) NOT NULL,
    brand           VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category        VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    manufacturer    VARCHAR(255),
    gtin            VARCHAR(14),
    active_ingredients TEXT[],
    default_unit    VARCHAR(20) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE equipment_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL UNIQUE,
    category        VARCHAR(50) NOT NULL
);

CREATE TABLE seasons (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(100) NOT NULL,
    year            INTEGER NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE pest_disease_library (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    scientific_name VARCHAR(255),
    category        VARCHAR(50) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE integration_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL UNIQUE,
    api_base_url    VARCHAR(512),
    auth_type       VARCHAR(50) NOT NULL DEFAULT 'oauth2'
);
```

## Snapshot Table (Performance Optimisation)

```sql
-- ============================================================
-- SNAPSHOTS — periodic state captures to avoid full replay
-- ============================================================

CREATE TABLE stream_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(100) NOT NULL,
    snapshot_version INTEGER NOT NULL,         -- event_version at snapshot time
    state           JSONB NOT NULL,            -- full aggregate state at this version
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, snapshot_version)
);

CREATE INDEX idx_snapshots_stream ON stream_snapshots(stream_id, snapshot_version DESC);

-- Example: to reconstruct a field's state at version 47:
-- 1. Load the latest snapshot where snapshot_version <= 47
-- 2. Replay events from snapshot_version+1 to 47
-- 3. Apply each event to the snapshot state
```

## Example Queries

### Temporal Query: Field state at a past date

```sql
-- What was the crop plan for field X on March 15, 2026?
SELECT event_data
FROM event_store
WHERE stream_type = 'CropPlan'
  AND (event_data->>'field_id')::uuid = '...'
  AND occurred_at <= '2026-03-15T23:59:59Z'
ORDER BY event_version ASC;
-- Application code replays these events to reconstruct the plan state at that date.
```

### Aggregate Query: Total chemical applications per field per season

```sql
-- Uses the materialised read model for fast access
SELECT f.name AS field_name, s.name AS season_name,
       COUNT(*) AS spray_count,
       SUM((o.total_cost)) AS total_chemical_cost
FROM rm_operations o
JOIN rm_fields f ON f.id = o.field_id
JOIN rm_crop_plans cp ON cp.field_id = o.field_id
JOIN seasons s ON s.id = cp.season_id
WHERE o.organization_id = '...'
  AND o.operation_type IN ('spraying', 'fertilizing')
  AND o.started_at BETWEEN s.start_date AND s.end_date
GROUP BY f.name, s.name
ORDER BY total_chemical_cost DESC;
```

### Event Stream Reconstruction

```sql
-- Full history of a specific field (for compliance export)
SELECT event_type, event_data, actor_id, occurred_at
FROM event_store
WHERE stream_id = '<field-uuid>'
ORDER BY event_version ASC;
```

### Carbon Audit Report

```sql
-- Carbon metrics across all fields for a season (uses projection)
SELECT f.name, cm.*
FROM rm_carbon_metrics cm
JOIN rm_fields f ON f.id = cm.field_id
WHERE cm.organization_id = '...'
  AND cm.season_id = '...'
ORDER BY cm.estimated_ghg_kg_co2e DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | event_store (partitioned by month in production) |
| Snapshots | 1 | stream_snapshots |
| Read Models | 5 | rm_fields, rm_crop_plans, rm_operations, rm_field_season_financials, rm_carbon_metrics |
| Reference Data | 12 | organizations, users, memberships, farms, crop_types, varieties, products, equipment_types, seasons, pest_disease_library, integration_providers |
| **Total** | **19** | Plus additional read models as needed |

---

## Key Design Decisions

1. **Single event store table with JSONB payloads**: Rather than separate event tables per aggregate type, a single `event_store` table with `stream_type` discrimination and JSONB `event_data` keeps the write path simple and allows cross-aggregate queries. The GIN index on `event_data` enables efficient filtering by any field within event payloads.

2. **Optimistic concurrency via `(stream_id, event_version)` unique constraint**: When two users attempt to modify the same field simultaneously, the second write fails because the event_version sequence has already advanced. The application retries with the updated version, preventing lost updates without database-level locking.

3. **Materialised read models, not live views**: Read models (`rm_*` tables) are maintained by background projection workers that consume the event stream. This decouples read performance from write complexity. Read models can be dropped and rebuilt at any time by replaying the event store.

4. **Reference data is NOT event-sourced**: Lookup tables (crop_types, products, pest_disease_library) are standard mutable tables. Event sourcing adds value where history matters — it adds unnecessary complexity for rarely-changing reference data.

5. **Snapshots for performance**: For long-lived aggregates (fields that accumulate hundreds of events over years), periodic snapshots avoid replaying the entire event history. The snapshot stores the full aggregate state as JSONB, and reconstruction only needs to replay events after the snapshot.

6. **Carbon metrics as a first-class projection**: The `rm_carbon_metrics` table is a dedicated read model that accumulates sustainability-relevant data from operations. This can be rebuilt, extended, or versioned independently as carbon accounting standards evolve, without modifying the event store or other read models.

7. **Partitioning strategy**: The event store should be partitioned by `recorded_at` (monthly or quarterly) in production. This enables efficient archival of old partitions and fast range queries for recent events. PostgreSQL declarative partitioning handles this transparently.

8. **Event metadata for correlation**: The `metadata` JSONB column stores `correlation_id` (linking related events from a single user action) and `causation_id` (the event that caused this event), enabling full causal chain tracing for debugging and compliance investigations.
