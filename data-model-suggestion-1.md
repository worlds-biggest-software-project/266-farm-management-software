# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Farm Management Software · Created: 2026-05-24

## Philosophy

This model follows classic third-normal-form relational design, creating a dedicated table for every concept in the farm management domain. It maps directly to the **ADAPT Standard** data model (AgGateway), the **ISOXML Task Data** schema (ISO 11783-10), and the **farmOS** entity hierarchy, ensuring maximum interoperability with existing agricultural data ecosystems.

The core hierarchy mirrors the industry-standard pattern observed across John Deere Operations Center, Trimble Ag, Climate FieldView, and Leaf Agriculture APIs: **Organization > Farm > Field > Season > Operation**. Every entity is a first-class citizen with its own table, foreign keys enforce referential integrity at every level, and junction tables handle the many-to-many relationships inherent in farming (multiple products applied in one operation, multiple workers assigned to one task, equipment shared across fields).

This approach prioritises data integrity, standards compliance, and query flexibility over development speed. It is the natural choice for a platform that must exchange data with ISOBUS equipment, government registries, and third-party agronomic services.

**Best for:** Enterprise farm management platforms that must integrate with precision agriculture hardware, comply with regulatory reporting, and exchange data with multiple third-party systems via ADAPT/ISOXML.

**Trade-offs:**
- (+) Maximum referential integrity — broken relationships are impossible
- (+) Direct mapping to ADAPT Standard entities simplifies import/export
- (+) Complex cross-entity queries (e.g., "total fertiliser cost per field per season") are natural SQL joins
- (+) Well-understood by any backend developer; extensive PostgreSQL tooling
- (-) High table count (~45+) increases migration complexity
- (-) Schema changes require migrations for every new attribute
- (-) Multi-region variations (different crop types, regulatory fields) require either many nullable columns or additional tables
- (-) Junction tables add verbosity to common queries

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ADAPT Standard (AgGateway) | Catalog/Document split maps to reference-data tables (crops, products, devices) vs. transactional tables (plans, work_orders, work_records). Entity names align with ADAPT terminology. |
| ISO 11783-10 (ISOXML) | Task, Partfield, Device, Product, Worker entities map directly to corresponding tables. ISOXML import/export is a table-to-XML mapping. |
| RFC 7946 (GeoJSON) | Field boundaries stored as PostGIS `geometry(MultiPolygon, 4326)` with `ST_AsGeoJSON()` export. |
| ISO 19115 (Geographic Metadata) | Spatial reference metadata stored in `field_boundaries` table attributes. |
| ISO 3166 (Country/Region Codes) | `jurisdictions` reference table uses ISO 3166-1 alpha-2 and ISO 3166-2 subdivision codes. |
| GS1 Standards | `products` table includes optional `gtin` column for barcode/traceability. |
| FAO FMIS Data Dictionary | Entity naming and categorisation aligned with FAO reference model. |
| OAuth 2.0 / OpenID Connect | `users` and `api_credentials` tables support multi-provider authentication. |

---

## Core Identity & Multi-Tenancy

```sql
-- ============================================================
-- ORGANIZATIONS & USERS
-- ============================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    legal_name      VARCHAR(255),
    tax_id          VARCHAR(100),
    country_code    CHAR(2) NOT NULL,          -- ISO 3166-1 alpha-2
    subdivision     VARCHAR(10),               -- ISO 3166-2
    address_line_1  VARCHAR(255),
    address_line_2  VARCHAR(255),
    city            VARCHAR(100),
    postal_code     VARCHAR(20),
    phone           VARCHAR(50),
    email           VARCHAR(255),
    subscription_tier VARCHAR(50) DEFAULT 'free',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    phone           VARCHAR(50),
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'local', -- local, google, azure_ad
    auth_subject    VARCHAR(255),              -- external IdP subject ID
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL UNIQUE, -- owner, admin, agronomist, operator, viewer
    description     TEXT
);

CREATE TABLE permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource        VARCHAR(100) NOT NULL,     -- fields, operations, financials
    action          VARCHAR(50) NOT NULL,       -- read, write, delete, share
    UNIQUE (resource, action)
);

CREATE TABLE role_permissions (
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id   UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE organization_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id),
    invited_at      TIMESTAMPTZ,
    accepted_at     TIMESTAMPTZ,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE INDEX idx_org_memberships_org ON organization_memberships(organization_id);
CREATE INDEX idx_org_memberships_user ON organization_memberships(user_id);
```

## Farm & Field Management

```sql
-- ============================================================
-- FARMS & FIELDS (ADAPT: Grower / Farm / Field / CropZone)
-- ============================================================

CREATE TABLE farms (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(50),               -- internal farm code
    country_code    CHAR(2) NOT NULL,
    subdivision     VARCHAR(10),
    total_area_ha   NUMERIC(12, 4),
    timezone        VARCHAR(50) DEFAULT 'UTC',
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_farms_org ON farms(organization_id);

CREATE TABLE fields (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    farm_id         UUID NOT NULL REFERENCES farms(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(50),               -- internal field code
    area_ha         NUMERIC(12, 4),
    soil_type       VARCHAR(100),
    irrigation_type VARCHAR(100),              -- rainfed, center_pivot, drip, flood
    elevation_m     NUMERIC(8, 2),
    slope_pct       NUMERIC(5, 2),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fields_farm ON fields(farm_id);

CREATE TABLE field_boundaries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    field_id        UUID NOT NULL REFERENCES fields(id) ON DELETE CASCADE,
    boundary        geometry(MultiPolygon, 4326) NOT NULL,  -- PostGIS, WGS 84
    source          VARCHAR(100),              -- manual, gps, satellite, import
    captured_at     TIMESTAMPTZ,
    is_current      BOOLEAN NOT NULL DEFAULT true,
    area_ha         NUMERIC(12, 4),            -- computed from geometry
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_field_boundaries_field ON field_boundaries(field_id);
CREATE INDEX idx_field_boundaries_geom ON field_boundaries USING GIST(boundary);

CREATE TABLE field_zones (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    field_id        UUID NOT NULL REFERENCES fields(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    zone_type       VARCHAR(50) NOT NULL,      -- management_zone, soil_zone, yield_zone
    boundary        geometry(MultiPolygon, 4326),
    area_ha         NUMERIC(12, 4),
    attributes      JSONB,                     -- zone-specific attributes (soil test results, etc.)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_field_zones_field ON field_zones(field_id);
CREATE INDEX idx_field_zones_geom ON field_zones USING GIST(boundary);
```

## Crop & Season Management

```sql
-- ============================================================
-- CROPS, SEASONS, AND CROP PLANS (ADAPT: Crop, Season, Plan)
-- ============================================================

CREATE TABLE crop_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    scientific_name VARCHAR(255),
    crop_group      VARCHAR(100),              -- cereals, oilseeds, pulses, vegetables, fruits
    default_growing_days INTEGER,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE crop_varieties (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    crop_type_id    UUID NOT NULL REFERENCES crop_types(id),
    name            VARCHAR(255) NOT NULL,
    brand           VARCHAR(255),
    maturity_group  VARCHAR(50),
    traits          TEXT[],                    -- e.g., ['Bt', 'RR2', 'drought_tolerant']
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_crop_varieties_type ON crop_varieties(crop_type_id);

CREATE TABLE seasons (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,     -- e.g., '2026 Spring', '2025-26'
    year            INTEGER NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_seasons_org ON seasons(organization_id);

CREATE TABLE crop_plans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    season_id       UUID NOT NULL REFERENCES seasons(id) ON DELETE CASCADE,
    field_id        UUID NOT NULL REFERENCES fields(id) ON DELETE CASCADE,
    crop_type_id    UUID NOT NULL REFERENCES crop_types(id),
    crop_variety_id UUID REFERENCES crop_varieties(id),
    planned_area_ha NUMERIC(12, 4),
    target_yield_per_ha NUMERIC(10, 2),
    target_yield_unit   VARCHAR(20) DEFAULT 'tonnes',
    planting_date   DATE,
    harvest_date    DATE,
    status          VARCHAR(50) NOT NULL DEFAULT 'planned', -- planned, active, completed, abandoned
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_crop_plans_season ON crop_plans(season_id);
CREATE INDEX idx_crop_plans_field ON crop_plans(field_id);

-- ADAPT: CropZone — a sub-field area assigned to a specific crop
CREATE TABLE crop_zones (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    crop_plan_id    UUID NOT NULL REFERENCES crop_plans(id) ON DELETE CASCADE,
    field_zone_id   UUID REFERENCES field_zones(id),
    boundary        geometry(MultiPolygon, 4326),
    area_ha         NUMERIC(12, 4),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_crop_zones_plan ON crop_zones(crop_plan_id);
```

## Products & Inputs

```sql
-- ============================================================
-- PRODUCTS & INPUTS (ADAPT: Product / ProductUse)
-- ============================================================

CREATE TABLE product_categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL UNIQUE, -- seed, fertilizer, herbicide, insecticide, fungicide, adjuvant, growth_regulator
    parent_id       UUID REFERENCES product_categories(id)
);

CREATE TABLE products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category_id     UUID NOT NULL REFERENCES product_categories(id),
    name            VARCHAR(255) NOT NULL,
    manufacturer    VARCHAR(255),
    registration_no VARCHAR(100),              -- EPA registration, etc.
    gtin            VARCHAR(14),               -- GS1 Global Trade Item Number
    active_ingredients TEXT[],
    default_unit    VARCHAR(20) NOT NULL,       -- kg, L, seeds, units
    is_restricted   BOOLEAN NOT NULL DEFAULT false,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_gtin ON products(gtin) WHERE gtin IS NOT NULL;

CREATE TABLE product_prices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id      UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    organization_id UUID NOT NULL REFERENCES organizations(id),
    price_per_unit  NUMERIC(12, 4) NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD', -- ISO 4217
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_product_prices_product ON product_prices(product_id);
```

## Equipment & Machinery

```sql
-- ============================================================
-- EQUIPMENT & MACHINERY (ADAPT: Device / DeviceElement)
-- ============================================================

CREATE TABLE equipment_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL UNIQUE, -- tractor, combine, sprayer, planter, tillage, drone, sensor
    category        VARCHAR(50) NOT NULL          -- power_unit, implement, aerial, sensor
);

CREATE TABLE equipment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    equipment_type_id UUID NOT NULL REFERENCES equipment_types(id),
    name            VARCHAR(255) NOT NULL,
    make            VARCHAR(100),
    model           VARCHAR(100),
    year            INTEGER,
    serial_number   VARCHAR(100),
    isobus_name     VARCHAR(255),              -- ISO 11783 device description
    telematics_id   VARCHAR(255),              -- external telematics provider ID
    working_width_m NUMERIC(6, 2),
    fuel_type       VARCHAR(50),               -- diesel, electric, hybrid
    status          VARCHAR(50) NOT NULL DEFAULT 'active', -- active, maintenance, retired
    purchase_date   DATE,
    purchase_price  NUMERIC(14, 2),
    currency        CHAR(3) DEFAULT 'USD',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_equipment_org ON equipment(organization_id);
CREATE INDEX idx_equipment_type ON equipment(equipment_type_id);

CREATE TABLE equipment_maintenance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipment_id    UUID NOT NULL REFERENCES equipment(id) ON DELETE CASCADE,
    maintenance_type VARCHAR(50) NOT NULL,      -- scheduled, unscheduled, inspection
    description     TEXT NOT NULL,
    performed_at    TIMESTAMPTZ NOT NULL,
    cost            NUMERIC(12, 2),
    currency        CHAR(3) DEFAULT 'USD',
    next_due_at     TIMESTAMPTZ,
    next_due_hours  NUMERIC(10, 1),
    performed_by    UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_equip_maint_equip ON equipment_maintenance(equipment_id);
```

## Field Operations

```sql
-- ============================================================
-- OPERATIONS (ADAPT: WorkOrder / WorkRecord / WorkItem)
-- ============================================================

CREATE TABLE operation_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL UNIQUE, -- tillage, planting, spraying, fertilizing, irrigating, scouting, harvesting
    category        VARCHAR(50) NOT NULL          -- soil_prep, crop_establishment, crop_protection, nutrient_mgmt, water_mgmt, monitoring, harvest
);

CREATE TABLE work_orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    crop_plan_id    UUID REFERENCES crop_plans(id),
    operation_type_id UUID NOT NULL REFERENCES operation_types(id),
    assigned_to     UUID REFERENCES users(id),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    planned_date    DATE,
    due_date        DATE,
    priority        VARCHAR(20) DEFAULT 'normal', -- low, normal, high, urgent
    status          VARCHAR(50) NOT NULL DEFAULT 'pending', -- pending, in_progress, completed, cancelled
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_work_orders_plan ON work_orders(crop_plan_id);
CREATE INDEX idx_work_orders_status ON work_orders(status);

CREATE TABLE work_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    work_order_id   UUID REFERENCES work_orders(id),
    crop_plan_id    UUID REFERENCES crop_plans(id),
    field_id        UUID NOT NULL REFERENCES fields(id),
    operation_type_id UUID NOT NULL REFERENCES operation_types(id),
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    actual_area_ha  NUMERIC(12, 4),
    weather_conditions VARCHAR(255),
    temperature_c   NUMERIC(5, 1),
    wind_speed_kmh  NUMERIC(5, 1),
    wind_direction  VARCHAR(10),
    humidity_pct    NUMERIC(5, 1),
    notes           TEXT,
    recorded_by     UUID NOT NULL REFERENCES users(id),
    source          VARCHAR(50) DEFAULT 'manual', -- manual, isoxml, telematics, api
    external_ref    VARCHAR(255),              -- reference ID from external system
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_work_records_field ON work_records(field_id);
CREATE INDEX idx_work_records_plan ON work_records(crop_plan_id);
CREATE INDEX idx_work_records_type ON work_records(operation_type_id);
CREATE INDEX idx_work_records_date ON work_records(started_at);

-- Products used in an operation (ADAPT: ProductUse)
CREATE TABLE work_record_products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    work_record_id  UUID NOT NULL REFERENCES work_records(id) ON DELETE CASCADE,
    product_id      UUID NOT NULL REFERENCES products(id),
    rate_per_ha     NUMERIC(12, 4),
    rate_unit       VARCHAR(20),               -- kg/ha, L/ha, seeds/ha
    total_quantity  NUMERIC(14, 4),
    total_unit      VARCHAR(20),
    cost_per_unit   NUMERIC(12, 4),
    total_cost      NUMERIC(14, 2),
    currency        CHAR(3) DEFAULT 'USD',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wr_products_record ON work_record_products(work_record_id);
CREATE INDEX idx_wr_products_product ON work_record_products(product_id);

-- Equipment used in an operation
CREATE TABLE work_record_equipment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    work_record_id  UUID NOT NULL REFERENCES work_records(id) ON DELETE CASCADE,
    equipment_id    UUID NOT NULL REFERENCES equipment(id),
    hours_used      NUMERIC(8, 2),
    fuel_used_l     NUMERIC(10, 2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wr_equipment_record ON work_record_equipment(work_record_id);

-- Workers involved in an operation
CREATE TABLE work_record_workers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    work_record_id  UUID NOT NULL REFERENCES work_records(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    hours_worked    NUMERIC(8, 2),
    role            VARCHAR(100),              -- operator, scout, supervisor
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wr_workers_record ON work_record_workers(work_record_id);
```

## Harvest & Yield

```sql
-- ============================================================
-- HARVEST RECORDS & YIELD DATA
-- ============================================================

CREATE TABLE harvest_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    work_record_id  UUID NOT NULL REFERENCES work_records(id) ON DELETE CASCADE,
    crop_plan_id    UUID NOT NULL REFERENCES crop_plans(id),
    field_id        UUID NOT NULL REFERENCES fields(id),
    total_yield     NUMERIC(14, 4) NOT NULL,
    yield_unit      VARCHAR(20) NOT NULL DEFAULT 'tonnes',
    moisture_pct    NUMERIC(5, 2),
    test_weight     NUMERIC(8, 2),
    grade           VARCHAR(50),
    yield_per_ha    NUMERIC(10, 2),            -- computed
    storage_location VARCHAR(255),
    buyer           VARCHAR(255),
    sale_price_per_unit NUMERIC(12, 4),
    currency        CHAR(3) DEFAULT 'USD',
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_harvest_plan ON harvest_records(crop_plan_id);
CREATE INDEX idx_harvest_field ON harvest_records(field_id);
```

## Scouting & Observations

```sql
-- ============================================================
-- SCOUTING & PEST/DISEASE OBSERVATIONS (ADAPT: Observation)
-- ============================================================

CREATE TABLE pest_disease_library (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    scientific_name VARCHAR(255),
    category        VARCHAR(50) NOT NULL,      -- insect, weed, fungal, bacterial, viral, nematode
    affected_crops  UUID[],                    -- array of crop_type IDs
    description     TEXT,
    image_url       VARCHAR(512),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE scouting_reports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    field_id        UUID NOT NULL REFERENCES fields(id),
    crop_plan_id    UUID REFERENCES crop_plans(id),
    scouted_by      UUID NOT NULL REFERENCES users(id),
    scouted_at      TIMESTAMPTZ NOT NULL,
    location        geometry(Point, 4326),     -- GPS point of observation
    growth_stage    VARCHAR(100),              -- e.g., V6, R1 (crop-specific)
    overall_health  VARCHAR(50),               -- excellent, good, fair, poor, critical
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scouting_field ON scouting_reports(field_id);
CREATE INDEX idx_scouting_date ON scouting_reports(scouted_at);
CREATE INDEX idx_scouting_geom ON scouting_reports USING GIST(location);

CREATE TABLE scouting_observations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scouting_report_id UUID NOT NULL REFERENCES scouting_reports(id) ON DELETE CASCADE,
    pest_disease_id UUID REFERENCES pest_disease_library(id),
    observation_type VARCHAR(50) NOT NULL,     -- pest, disease, weed, nutrient_deficiency, other
    severity        VARCHAR(20),               -- none, low, moderate, high, severe
    coverage_pct    NUMERIC(5, 2),
    count_per_sample INTEGER,
    photo_urls      TEXT[],
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scout_obs_report ON scouting_observations(scouting_report_id);
```

## Weather Data

```sql
-- ============================================================
-- WEATHER DATA
-- ============================================================

CREATE TABLE weather_stations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    farm_id         UUID REFERENCES farms(id),
    name            VARCHAR(255) NOT NULL,
    location        geometry(Point, 4326),
    source          VARCHAR(100) NOT NULL,     -- on_farm, noaa, openweather, davis
    external_id     VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE weather_observations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station_id      UUID NOT NULL REFERENCES weather_stations(id) ON DELETE CASCADE,
    observed_at     TIMESTAMPTZ NOT NULL,
    temp_max_c      NUMERIC(5, 1),
    temp_min_c      NUMERIC(5, 1),
    temp_avg_c      NUMERIC(5, 1),
    precipitation_mm NUMERIC(7, 2),
    humidity_pct    NUMERIC(5, 1),
    wind_speed_kmh  NUMERIC(6, 1),
    wind_gust_kmh   NUMERIC(6, 1),
    wind_direction  VARCHAR(10),
    solar_radiation_mj NUMERIC(8, 2),
    evapotranspiration_mm NUMERIC(7, 2),
    gdd             NUMERIC(7, 1),            -- Growing Degree Days
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_weather_obs_station ON weather_observations(station_id, observed_at);
```

## Financial Management

```sql
-- ============================================================
-- FINANCIAL MANAGEMENT
-- ============================================================

CREATE TABLE account_categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL,     -- seed, fertilizer, chemical, fuel, labour, equipment, land, revenue
    parent_id       UUID REFERENCES account_categories(id),
    category_type   VARCHAR(20) NOT NULL       -- income, expense, asset
);

CREATE TABLE financial_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    farm_id         UUID REFERENCES farms(id),
    field_id        UUID REFERENCES fields(id),
    season_id       UUID REFERENCES seasons(id),
    category_id     UUID NOT NULL REFERENCES account_categories(id),
    transaction_type VARCHAR(20) NOT NULL,     -- expense, income
    amount          NUMERIC(14, 2) NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    transaction_date DATE NOT NULL,
    description     TEXT,
    vendor          VARCHAR(255),
    invoice_ref     VARCHAR(100),
    work_record_id  UUID REFERENCES work_records(id), -- link to operation if applicable
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fin_txn_org ON financial_transactions(organization_id);
CREATE INDEX idx_fin_txn_farm ON financial_transactions(farm_id);
CREATE INDEX idx_fin_txn_date ON financial_transactions(transaction_date);
CREATE INDEX idx_fin_txn_season ON financial_transactions(season_id);

CREATE TABLE budgets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    season_id       UUID NOT NULL REFERENCES seasons(id),
    farm_id         UUID REFERENCES farms(id),
    field_id        UUID REFERENCES fields(id),
    category_id     UUID NOT NULL REFERENCES account_categories(id),
    budgeted_amount NUMERIC(14, 2) NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_budgets_season ON budgets(season_id);
```

## Compliance & Documents

```sql
-- ============================================================
-- COMPLIANCE & DOCUMENT MANAGEMENT
-- ============================================================

CREATE TABLE compliance_requirements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    regulation      VARCHAR(255),              -- e.g., 'EPA Worker Protection Standard'
    jurisdiction    VARCHAR(100),
    frequency       VARCHAR(50),               -- annual, per_application, on_change
    due_date        DATE,
    status          VARCHAR(50) NOT NULL DEFAULT 'pending', -- pending, compliant, non_compliant, expired
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    title           VARCHAR(255) NOT NULL,
    document_type   VARCHAR(100) NOT NULL,     -- sds, label, certificate, report, invoice, prescription
    file_url        VARCHAR(512) NOT NULL,
    file_size_bytes BIGINT,
    mime_type       VARCHAR(100),
    related_entity  VARCHAR(50),               -- field, crop_plan, work_record, equipment, product
    related_id      UUID,
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_documents_org ON documents(organization_id);
CREATE INDEX idx_documents_related ON documents(related_entity, related_id);
```

## External Integrations

```sql
-- ============================================================
-- EXTERNAL INTEGRATIONS & DATA SYNC
-- ============================================================

CREATE TABLE integration_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL UNIQUE, -- john_deere, trimble, climate_fieldview, leaf, farmonaut
    api_base_url    VARCHAR(512),
    auth_type       VARCHAR(50) NOT NULL DEFAULT 'oauth2',
    is_active       BOOLEAN NOT NULL DEFAULT true
);

CREATE TABLE organization_integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    provider_id     UUID NOT NULL REFERENCES integration_providers(id),
    access_token    TEXT,                      -- encrypted
    refresh_token   TEXT,                      -- encrypted
    token_expires_at TIMESTAMPTZ,
    external_org_id VARCHAR(255),
    status          VARCHAR(50) NOT NULL DEFAULT 'connected', -- connected, expired, revoked
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider_id)
);

CREATE TABLE sync_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    integration_id  UUID NOT NULL REFERENCES organization_integrations(id) ON DELETE CASCADE,
    sync_type       VARCHAR(50) NOT NULL,      -- full, incremental, fields, operations, equipment
    direction       VARCHAR(10) NOT NULL,      -- inbound, outbound
    status          VARCHAR(50) NOT NULL,      -- started, completed, failed
    records_processed INTEGER DEFAULT 0,
    error_message   TEXT,
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sync_logs_integration ON sync_logs(integration_id);
```

## Audit Trail

```sql
-- ============================================================
-- AUDIT LOG
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    user_id         UUID,
    entity_type     VARCHAR(100) NOT NULL,     -- field, crop_plan, work_record, etc.
    entity_id       UUID NOT NULL,
    action          VARCHAR(20) NOT NULL,      -- create, update, delete
    old_values      JSONB,
    new_values      JSONB,
    ip_address      INET,
    user_agent      VARCHAR(512),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_date ON audit_log(created_at);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & RBAC | 6 | organizations, users, roles, permissions, role_permissions, organization_memberships |
| Farm & Field | 4 | farms, fields, field_boundaries, field_zones |
| Crop & Season | 5 | crop_types, crop_varieties, seasons, crop_plans, crop_zones |
| Products & Inputs | 3 | product_categories, products, product_prices |
| Equipment | 3 | equipment_types, equipment, equipment_maintenance |
| Operations | 6 | operation_types, work_orders, work_records, work_record_products, work_record_equipment, work_record_workers |
| Harvest & Yield | 1 | harvest_records |
| Scouting | 3 | pest_disease_library, scouting_reports, scouting_observations |
| Weather | 2 | weather_stations, weather_observations |
| Financial | 3 | account_categories, financial_transactions, budgets |
| Compliance & Docs | 2 | compliance_requirements, documents |
| Integrations | 3 | integration_providers, organization_integrations, sync_logs |
| Audit | 1 | audit_log |
| **Total** | **42** | |

---

## Key Design Decisions

1. **Direct ADAPT Standard alignment**: The Catalog/Document split maps to reference tables (crop_types, products, equipment_types) vs. transactional tables (crop_plans, work_orders, work_records). This ensures ISOXML import/export is a straightforward table-to-XML mapping.

2. **PostGIS for spatial data**: Field boundaries are stored as `geometry(MultiPolygon, 4326)` with GiST indexes, enabling spatial queries (field overlap detection, area calculation) and native GeoJSON export via `ST_AsGeoJSON()`. This aligns with RFC 7946 (GeoJSON) used by all major farm data APIs.

3. **Explicit junction tables for operations**: `work_record_products`, `work_record_equipment`, and `work_record_workers` capture the many-to-many relationships between operations and their resources. This matches the ISOXML Task > Product Allocation / Device Allocation / Worker Allocation pattern.

4. **ISO currency and country codes throughout**: All monetary amounts include `currency CHAR(3)` (ISO 4217) and all locations include `country_code CHAR(2)` (ISO 3166-1), enabling multi-currency and multi-jurisdiction support from day one.

5. **Versioned field boundaries**: The `field_boundaries` table supports multiple boundary records per field with an `is_current` flag, allowing historical boundary tracking without losing precision agriculture history when field boundaries change.

6. **Separate weather infrastructure**: Weather observations are modeled independently from operations, supporting both on-farm stations and third-party data sources. The `gdd` (Growing Degree Days) column enables agronomic growth-stage calculations.

7. **Generic audit log**: A single `audit_log` table with JSONB `old_values`/`new_values` captures changes across all entity types, providing a full compliance trail without requiring trigger-per-table complexity.

8. **Integration-first design**: The `integration_providers` / `organization_integrations` / `sync_logs` tables support OAuth 2.0 token management and sync state tracking for John Deere, Trimble, FieldView, and Leaf Agriculture APIs.
