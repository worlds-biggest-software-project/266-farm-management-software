# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Farm Management Software · Created: 2026-05-24

## Philosophy

This model uses a pragmatic hybrid approach: **core structural relationships are relational** (farms, fields, seasons, operations), while **variable, domain-specific, and jurisdiction-dependent attributes are stored in JSONB columns**. This is the "best of both worlds" strategy — foreign keys and indexes guarantee data integrity for the relationships that matter most, while JSONB columns absorb the variability that would otherwise require dozens of nullable columns or complex EAV (entity-attribute-value) patterns.

The motivation comes from the reality of farm management software: a corn field in Iowa has different relevant attributes than an olive grove in Tuscany or a rice paddy in Thailand. Pest libraries differ by region. Regulatory compliance fields vary by jurisdiction. Equipment telemetry schemas vary by manufacturer. Rather than designing the superset of all possible columns (leading to wide, sparse tables) or maintaining per-jurisdiction schema variants, JSONB columns provide a single codebase that flexes to local needs. PostgreSQL's GIN indexes on JSONB ensure these flexible fields are still queryable at scale.

This approach also enables **rapid MVP development** — new attributes can be added to JSONB without a database migration, allowing the product to iterate quickly based on user feedback while maintaining a stable relational core.

**Best for:** Farm management platforms that must serve diverse crop types, multiple jurisdictions, and varying equipment ecosystems from a single codebase, while moving quickly from MVP to production.

**Trade-offs:**
- (+) Fast schema evolution — new attributes don't require migrations
- (+) Handles multi-region/multi-crop variation naturally
- (+) Fewer tables than fully normalised approach (~25 vs ~42)
- (+) Foreign keys enforce critical relationships; JSONB absorbs the rest
- (+) PostgreSQL JSONB is queryable, indexable, and well-supported
- (+) Equipment telemetry from different manufacturers can have different schemas
- (-) JSONB fields lack database-level type enforcement — validation shifts to the application layer
- (-) JSONB column discipline requires clear documentation of expected structures
- (-) Complex JSONB queries can be slower than indexed relational columns
- (-) Reporting tools may struggle with variable JSONB structures
- (-) Risk of "schema drift" if JSONB structures are not governed by application-level JSON Schema validation

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ADAPT Standard (AgGateway) | Core entity hierarchy (Farm > Field > Season > Operation) is relational. ADAPT's variable "properties" per entity type map to JSONB `attributes` columns. |
| ISO 11783-10 (ISOXML) | ISOXML imports populate relational operation records; manufacturer-specific device data and non-standard values go into JSONB. |
| RFC 7946 (GeoJSON) | Field boundaries stored as PostGIS geometry for spatial queries. The original GeoJSON (including non-standard properties) preserved in JSONB for round-trip fidelity. |
| ISO 3166 / ISO 4217 | Country codes and currencies are relational columns; jurisdiction-specific regulatory fields live in JSONB. |
| GS1 Standards | Product GTIN is a relational column; additional GS1 attributes (lot numbers, packaging) stored in JSONB. |
| JSON Schema (IETF draft) | Application-layer validation uses JSON Schema definitions to govern JSONB column structures, documented per entity type. |

---

## Core Identity & Multi-Tenancy

```sql
-- ============================================================
-- ORGANIZATIONS, USERS, AND ACCESS CONTROL
-- ============================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    country_code    CHAR(2) NOT NULL,           -- ISO 3166-1 alpha-2
    subscription_tier VARCHAR(50) DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example: {
    --   "default_currency": "USD",
    --   "units": "imperial",              -- imperial | metric
    --   "timezone": "America/Chicago",
    --   "features_enabled": ["carbon_tracking", "satellite_imagery"],
    --   "regulatory_profile": "us_epa",
    --   "legal_name": "Smith Family Farms LLC",
    --   "tax_id": "12-3456789",
    --   "address": { "line1": "123 Farm Rd", "city": "Ames", "state": "IA", "postal": "50010" }
    -- }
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
    preferences     JSONB NOT NULL DEFAULT '{}',
    -- preferences example: {
    --   "language": "en",
    --   "measurement_units": "imperial",
    --   "dashboard_layout": "grid",
    --   "notification_channels": ["email", "push"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organization_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member', -- owner, admin, agronomist, operator, viewer
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- permissions example: ["fields:read", "fields:write", "operations:read", "financials:read"]
    -- Empty array = use role defaults
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE INDEX idx_org_memberships_org ON organization_memberships(organization_id);
CREATE INDEX idx_org_memberships_user ON organization_memberships(user_id);
```

## Farm & Field Management

```sql
-- ============================================================
-- FARMS & FIELDS
-- ============================================================

CREATE TABLE farms (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    country_code    CHAR(2) NOT NULL,
    subdivision     VARCHAR(10),
    timezone        VARCHAR(50) DEFAULT 'UTC',
    total_area_ha   NUMERIC(12, 4),
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example: {
    --   "soil_survey_id": "IA169",
    --   "fsa_farm_number": "1234",
    --   "elevation_range_m": [280, 310],
    --   "water_sources": ["well", "creek"],
    --   "certifications": ["organic_usda", "non_gmo_project"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_farms_org ON farms(organization_id);

CREATE TABLE fields (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    farm_id         UUID NOT NULL REFERENCES farms(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    area_ha         NUMERIC(12, 4),
    boundary        geometry(MultiPolygon, 4326), -- PostGIS, WGS 84
    is_active       BOOLEAN NOT NULL DEFAULT true,
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example (Iowa corn/soy): {
    --   "soil_type": "Nicollet clay loam",
    --   "csr2_rating": 87.4,
    --   "drainage": "pattern_tiled",
    --   "tile_spacing_ft": 40,
    --   "irrigation_type": null,
    --   "slope_pct": 2.1,
    --   "previous_crops": ["corn_2024", "soybean_2025"],
    --   "soil_test": { "date": "2025-11-15", "ph": 6.8, "om_pct": 4.2, "p_ppm": 32, "k_ppm": 180 },
    --   "fsa_tract": "4567", "fsa_field": "12"
    -- }
    -- attributes example (Italian olive grove): {
    --   "soil_type": "calcareous clay",
    --   "tree_count": 340,
    --   "tree_age_years": 45,
    --   "variety": "Frantoio",
    --   "pruning_cycle": "biennial",
    --   "organic_cert_id": "IT-BIO-006-12345",
    --   "dop_designation": "Terre di Siena"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fields_farm ON fields(farm_id);
CREATE INDEX idx_fields_geom ON fields USING GIST(boundary);
CREATE INDEX idx_fields_attrs ON fields USING GIN(attributes jsonb_path_ops);

-- Historical boundaries tracked as separate records
CREATE TABLE field_boundary_history (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    field_id        UUID NOT NULL REFERENCES fields(id) ON DELETE CASCADE,
    boundary        geometry(MultiPolygon, 4326) NOT NULL,
    geojson_raw     JSONB,                     -- original GeoJSON with properties preserved
    source          VARCHAR(100),
    area_ha         NUMERIC(12, 4),
    valid_from      TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_to        TIMESTAMPTZ,               -- NULL = current
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_boundary_hist_field ON field_boundary_history(field_id);
CREATE INDEX idx_boundary_hist_geom ON field_boundary_history USING GIST(boundary);
```

## Crop & Season Management

```sql
-- ============================================================
-- SEASONS & CROP PLANS
-- ============================================================

CREATE TABLE seasons (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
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
    crop_type       VARCHAR(100) NOT NULL,      -- corn, soybean, wheat, olive, rice, etc.
    crop_variety    VARCHAR(255),
    planned_area_ha NUMERIC(12, 4),
    status          VARCHAR(50) NOT NULL DEFAULT 'planned',
    planting_date   DATE,
    harvest_date    DATE,
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example (corn): {
    --   "target_population_seeds_per_acre": 34000,
    --   "row_spacing_in": 30,
    --   "target_yield_bu_per_acre": 220,
    --   "seed_treatment": "CruiserMaxx Vibrance",
    --   "traits": ["VT2P", "RIB"],
    --   "insurance_coverage_level": 0.80,
    --   "crop_insurance_unit": "enterprise"
    -- }
    -- attributes example (rice paddy): {
    --   "nursery_sow_date": "2026-01-15",
    --   "transplant_date": "2026-02-20",
    --   "water_depth_target_cm": 5,
    --   "target_yield_kg_per_rai": 750,
    --   "rice_type": "jasmine_105"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_crop_plans_season ON crop_plans(season_id);
CREATE INDEX idx_crop_plans_field ON crop_plans(field_id);
CREATE INDEX idx_crop_plans_attrs ON crop_plans USING GIN(attributes jsonb_path_ops);
```

## Products & Equipment

```sql
-- ============================================================
-- PRODUCTS (combined reference table with JSONB for category-specific attrs)
-- ============================================================

CREATE TABLE products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID REFERENCES organizations(id), -- NULL = global/shared
    category        VARCHAR(50) NOT NULL,       -- seed, fertilizer, herbicide, insecticide, fungicide
    name            VARCHAR(255) NOT NULL,
    manufacturer    VARCHAR(255),
    gtin            VARCHAR(14),
    default_unit    VARCHAR(20) NOT NULL,
    is_restricted   BOOLEAN NOT NULL DEFAULT false,
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example (herbicide): {
    --   "active_ingredients": [{"name": "glyphosate", "concentration_g_per_l": 360}],
    --   "epa_registration": "524-549",
    --   "re_entry_interval_hours": 4,
    --   "pre_harvest_interval_days": 14,
    --   "signal_word": "caution",
    --   "restricted_use": false
    -- }
    -- attributes example (seed): {
    --   "brand": "DeKalb",
    --   "maturity_group": "2.8",
    --   "traits": ["VT2P", "RIB Complete"],
    --   "seeds_per_unit": 80000,
    --   "treatment": "Acceleron"
    -- }
    -- attributes example (fertilizer): {
    --   "analysis": "28-0-0",
    --   "n_pct": 28, "p_pct": 0, "k_pct": 0,
    --   "form": "liquid",
    --   "density_lbs_per_gallon": 10.66
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_products_org ON products(organization_id);
CREATE INDEX idx_products_category ON products(category);
CREATE INDEX idx_products_gtin ON products(gtin) WHERE gtin IS NOT NULL;
CREATE INDEX idx_products_attrs ON products USING GIN(attributes jsonb_path_ops);

-- ============================================================
-- EQUIPMENT (relational core + JSONB for manufacturer-specific data)
-- ============================================================

CREATE TABLE equipment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    equipment_type  VARCHAR(50) NOT NULL,       -- tractor, combine, sprayer, planter, drone
    name            VARCHAR(255) NOT NULL,
    make            VARCHAR(100),
    model           VARCHAR(100),
    year            INTEGER,
    serial_number   VARCHAR(100),
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example (tractor): {
    --   "engine_hp": 370,
    --   "pto_hp": 315,
    --   "fuel_type": "diesel",
    --   "transmission": "IVT",
    --   "isobus_ut": true,
    --   "autosteer": "StarFire 7000",
    --   "telematics_provider": "john_deere",
    --   "telematics_id": "JD-8370R-12345",
    --   "hours_at_registration": 2450
    -- }
    -- attributes example (drone): {
    --   "max_payload_kg": 16,
    --   "spray_width_m": 6.5,
    --   "battery_flight_time_min": 15,
    --   "camera": "multispectral_5band",
    --   "faa_registration": "FA3ABC123"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_equipment_org ON equipment(organization_id);
CREATE INDEX idx_equipment_type ON equipment(equipment_type);
CREATE INDEX idx_equipment_attrs ON equipment USING GIN(attributes jsonb_path_ops);
```

## Operations (The Heart of the System)

```sql
-- ============================================================
-- OPERATIONS — single table for all operation types, JSONB for type-specific data
-- ============================================================

CREATE TABLE operations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    field_id        UUID NOT NULL REFERENCES fields(id),
    crop_plan_id    UUID REFERENCES crop_plans(id),
    season_id       UUID REFERENCES seasons(id),
    operation_type  VARCHAR(50) NOT NULL,       -- tillage, planting, spraying, fertilizing, irrigating, scouting, harvesting
    status          VARCHAR(50) NOT NULL DEFAULT 'completed', -- planned, in_progress, completed, cancelled
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    actual_area_ha  NUMERIC(12, 4),
    source          VARCHAR(50) DEFAULT 'manual', -- manual, isoxml, telematics, api
    external_ref    VARCHAR(255),
    recorded_by     UUID NOT NULL REFERENCES users(id),

    -- Products used (embedded array instead of junction table)
    products_used   JSONB NOT NULL DEFAULT '[]',
    -- products_used example: [
    --   { "product_id": "uuid-1", "name": "Roundup PowerMax 3",
    --     "rate": 32, "rate_unit": "oz/acre", "total_qty": 160, "total_unit": "oz",
    --     "cost_per_unit": 0.18, "total_cost": 28.80, "currency": "USD" },
    --   { "product_id": "uuid-2", "name": "AMS",
    --     "rate": 8.5, "rate_unit": "lbs/acre", "total_qty": 42.5, "total_unit": "lbs",
    --     "cost_per_unit": 0.12, "total_cost": 5.10, "currency": "USD" }
    -- ]

    -- Equipment used (embedded array)
    equipment_used  JSONB NOT NULL DEFAULT '[]',
    -- equipment_used example: [
    --   { "equipment_id": "uuid-3", "name": "JD 8370R", "role": "power_unit", "hours": 2.5, "fuel_l": 45 },
    --   { "equipment_id": "uuid-4", "name": "Hagie STS16", "role": "implement", "hours": 2.5 }
    -- ]

    -- Workers involved (embedded array)
    workers         JSONB NOT NULL DEFAULT '[]',
    -- workers example: [
    --   { "user_id": "uuid-5", "name": "John Smith", "role": "operator", "hours": 2.5 }
    -- ]

    -- Weather at time of operation
    weather         JSONB NOT NULL DEFAULT '{}',
    -- weather example: {
    --   "temp_c": 22.5, "humidity_pct": 65, "wind_speed_kmh": 12,
    --   "wind_direction": "SW", "conditions": "partly_cloudy"
    -- }

    -- Operation-type-specific attributes
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example (planting): {
    --   "population_seeds_per_acre": 34200,
    --   "row_spacing_in": 30,
    --   "planting_depth_in": 2.0,
    --   "seed_speed_mph": 5.5,
    --   "downforce_lbs": 250,
    --   "singulation_pct": 98.7
    -- }
    -- attributes example (spraying): {
    --   "nozzle_type": "TTI11004",
    --   "spray_pressure_psi": 40,
    --   "water_volume_gpa": 15,
    --   "boom_height_in": 20,
    --   "buffer_zone_ft": 100,
    --   "target_pest": "waterhemp"
    -- }
    -- attributes example (harvesting): {
    --   "total_yield": 1250, "yield_unit": "bushels",
    --   "moisture_pct": 15.2, "test_weight_lbs_per_bu": 56.1,
    --   "yield_per_acre": 250, "grade": "US #2 Yellow",
    --   "drying_required": true, "storage": "bin_3"
    -- }

    -- Spatial data for variable-rate or as-applied data
    coverage_geojson JSONB,
    -- GeoJSON FeatureCollection of as-applied points/polygons with per-point values

    total_cost      NUMERIC(14, 2),
    currency        CHAR(3) DEFAULT 'USD',
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ops_org ON operations(organization_id);
CREATE INDEX idx_ops_field ON operations(field_id);
CREATE INDEX idx_ops_plan ON operations(crop_plan_id);
CREATE INDEX idx_ops_type ON operations(operation_type);
CREATE INDEX idx_ops_date ON operations(started_at);
CREATE INDEX idx_ops_source ON operations(source);
CREATE INDEX idx_ops_products ON operations USING GIN(products_used jsonb_path_ops);
CREATE INDEX idx_ops_attrs ON operations USING GIN(attributes jsonb_path_ops);
```

## Scouting & Observations

```sql
-- ============================================================
-- SCOUTING (relational header + JSONB observations)
-- ============================================================

CREATE TABLE scouting_reports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    field_id        UUID NOT NULL REFERENCES fields(id),
    crop_plan_id    UUID REFERENCES crop_plans(id),
    scouted_by      UUID NOT NULL REFERENCES users(id),
    scouted_at      TIMESTAMPTZ NOT NULL,
    location        geometry(Point, 4326),
    growth_stage    VARCHAR(100),
    overall_health  VARCHAR(50),
    observations    JSONB NOT NULL DEFAULT '[]',
    -- observations example: [
    --   { "type": "weed", "species": "Waterhemp", "severity": "high",
    --     "coverage_pct": 15, "height_in": 6, "photo_urls": ["s3://..."] },
    --   { "type": "insect", "species": "Western corn rootworm", "severity": "moderate",
    --     "count_per_trap": 12, "threshold_per_trap": 15 },
    --   { "type": "nutrient_deficiency", "nutrient": "nitrogen", "severity": "low",
    --     "leaf_stage": "V8", "photo_urls": ["s3://..."] }
    -- ]
    photos          TEXT[],
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scouting_org ON scouting_reports(organization_id);
CREATE INDEX idx_scouting_field ON scouting_reports(field_id);
CREATE INDEX idx_scouting_date ON scouting_reports(scouted_at);
CREATE INDEX idx_scouting_geom ON scouting_reports USING GIST(location);
CREATE INDEX idx_scouting_obs ON scouting_reports USING GIN(observations jsonb_path_ops);
```

## Financial Management

```sql
-- ============================================================
-- FINANCIAL TRANSACTIONS
-- ============================================================

CREATE TABLE financial_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    farm_id         UUID REFERENCES farms(id),
    field_id        UUID REFERENCES fields(id),
    season_id       UUID REFERENCES seasons(id),
    operation_id    UUID REFERENCES operations(id),
    category        VARCHAR(50) NOT NULL,       -- seed, fertilizer, chemical, fuel, labour, equipment_lease, land_rent, crop_sale
    transaction_type VARCHAR(20) NOT NULL,      -- expense, income
    amount          NUMERIC(14, 2) NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    transaction_date DATE NOT NULL,
    description     TEXT,
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example (crop sale): {
    --   "buyer": "Cargill Eddyville",
    --   "contract_number": "C-2026-4567",
    --   "bushels": 12500,
    --   "price_per_bushel": 4.85,
    --   "basis": -0.25,
    --   "delivery_date": "2026-11-15"
    -- }
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fin_txn_org ON financial_transactions(organization_id);
CREATE INDEX idx_fin_txn_field ON financial_transactions(field_id);
CREATE INDEX idx_fin_txn_season ON financial_transactions(season_id);
CREATE INDEX idx_fin_txn_date ON financial_transactions(transaction_date);
CREATE INDEX idx_fin_txn_category ON financial_transactions(category);
```

## Weather & Satellite Data

```sql
-- ============================================================
-- WEATHER (time-series with JSONB for variable sensor data)
-- ============================================================

CREATE TABLE weather_observations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    farm_id         UUID NOT NULL REFERENCES farms(id),
    observed_at     TIMESTAMPTZ NOT NULL,
    source          VARCHAR(100) NOT NULL,      -- on_farm_davis, noaa, openweather
    data            JSONB NOT NULL,
    -- data example: {
    --   "temp_max_c": 31.2, "temp_min_c": 18.5, "temp_avg_c": 24.8,
    --   "precipitation_mm": 12.4, "humidity_pct": 72,
    --   "wind_speed_kmh": 18, "wind_gust_kmh": 35, "wind_direction": "SSW",
    --   "solar_radiation_mj": 22.4, "et_mm": 5.8,
    --   "gdd_base10": 14.8, "gdd_cumulative": 1245.6,
    --   "soil_temp_4in_c": 21.3, "soil_moisture_pct": 28.5
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_weather_farm_date ON weather_observations(farm_id, observed_at);

-- ============================================================
-- SATELLITE / IMAGERY DATA
-- ============================================================

CREATE TABLE imagery_layers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    field_id        UUID NOT NULL REFERENCES fields(id),
    captured_at     TIMESTAMPTZ NOT NULL,
    source          VARCHAR(100) NOT NULL,      -- sentinel2, planet, drone, farmonaut
    layer_type      VARCHAR(50) NOT NULL,       -- ndvi, evi, ndwi, rgb, nir, thermal
    resolution_m    NUMERIC(6, 2),
    cloud_cover_pct NUMERIC(5, 2),
    file_url        VARCHAR(512),
    thumbnail_url   VARCHAR(512),
    statistics      JSONB NOT NULL DEFAULT '{}',
    -- statistics example: {
    --   "mean_ndvi": 0.72, "min_ndvi": 0.15, "max_ndvi": 0.88,
    --   "std_dev": 0.12, "healthy_pct": 78, "stressed_pct": 15, "bare_pct": 7
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_imagery_field ON imagery_layers(field_id);
CREATE INDEX idx_imagery_date ON imagery_layers(captured_at);
CREATE INDEX idx_imagery_type ON imagery_layers(layer_type);
```

## Integrations, Documents & Audit

```sql
-- ============================================================
-- EXTERNAL INTEGRATIONS
-- ============================================================

CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    provider        VARCHAR(100) NOT NULL,      -- john_deere, trimble, climate_fieldview, leaf
    status          VARCHAR(50) NOT NULL DEFAULT 'connected',
    credentials     JSONB NOT NULL DEFAULT '{}', -- encrypted token data
    sync_state      JSONB NOT NULL DEFAULT '{}',
    -- sync_state example: {
    --   "last_sync_at": "2026-05-24T10:30:00Z",
    --   "fields_synced": 42, "operations_synced": 156,
    --   "last_error": null, "consecutive_failures": 0
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, provider)
);

-- ============================================================
-- DOCUMENTS (generic attachment system)
-- ============================================================

CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    title           VARCHAR(255) NOT NULL,
    document_type   VARCHAR(100) NOT NULL,
    file_url        VARCHAR(512) NOT NULL,
    mime_type       VARCHAR(100),
    file_size_bytes BIGINT,
    related_entity  VARCHAR(50),
    related_id      UUID,
    metadata        JSONB NOT NULL DEFAULT '{}',
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_documents_org ON documents(organization_id);
CREATE INDEX idx_documents_related ON documents(related_entity, related_id);

-- ============================================================
-- AUDIT LOG
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    user_id         UUID,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID NOT NULL,
    action          VARCHAR(20) NOT NULL,
    changes         JSONB NOT NULL DEFAULT '{}',
    -- changes example: {
    --   "field_name": { "old": "North 40", "new": "North Quarter" },
    --   "attributes.soil_type": { "old": "silty clay loam", "new": "Nicollet clay loam" }
    -- }
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id, created_at);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

## Example Queries

### JSONB Containment Query: Find all fields with pattern tile drainage

```sql
SELECT id, name, area_ha, attributes->'soil_test' AS soil_test
FROM fields
WHERE farm_id = '<farm-uuid>'
  AND attributes @> '{"drainage": "pattern_tiled"}'
  AND is_active = true;
```

### JSONB Path Query: All operations where Roundup was applied at > 30 oz/acre

```sql
SELECT id, field_id, started_at, products_used
FROM operations
WHERE organization_id = '<org-uuid>'
  AND operation_type = 'spraying'
  AND products_used @? '$[*] ? (@.name like_regex "Roundup" && @.rate > 30)';
```

### Cross-Join JSONB: Seasonal cost by product category

```sql
SELECT
    s.name AS season,
    f.name AS field,
    p.elem->>'name' AS product_name,
    SUM((p.elem->>'total_cost')::numeric) AS total_cost
FROM operations o
JOIN fields f ON f.id = o.field_id
JOIN seasons s ON s.id = o.season_id,
LATERAL jsonb_array_elements(o.products_used) AS p(elem)
WHERE o.organization_id = '<org-uuid>'
GROUP BY s.name, f.name, p.elem->>'name'
ORDER BY total_cost DESC;
```

### Spatial + JSONB: Fields within 10 km of a point that have organic certification

```sql
SELECT id, name, area_ha, attributes->>'organic_cert_id' AS cert
FROM fields f
JOIN farms fa ON fa.id = f.farm_id
WHERE ST_DWithin(
    f.boundary::geography,
    ST_SetSRID(ST_MakePoint(-93.62, 42.03), 4326)::geography,
    10000  -- 10 km
)
AND f.attributes ? 'organic_cert_id';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & RBAC | 3 | organizations, users, organization_memberships |
| Farm & Field | 3 | farms, fields, field_boundary_history |
| Crop & Season | 2 | seasons, crop_plans |
| Products & Equipment | 2 | products, equipment |
| Operations | 1 | operations (single table with JSONB for products, equipment, workers, type-specific data) |
| Scouting | 1 | scouting_reports (observations embedded as JSONB array) |
| Financial | 1 | financial_transactions |
| Weather & Imagery | 2 | weather_observations, imagery_layers |
| Integrations | 1 | integrations |
| Documents | 1 | documents |
| Audit | 1 | audit_log |
| **Total** | **18** | |

---

## Key Design Decisions

1. **Single operations table with JSONB arrays for products, equipment, and workers**: Instead of three junction tables, the many-to-many relationships are embedded as JSONB arrays within the operation record. This dramatically simplifies the most common query pattern ("show me operation details") from a 4-table join to a single row fetch. The trade-off is that querying "all operations that used product X" requires JSONB containment operators, but the GIN index makes this efficient.

2. **Attributes JSONB on every core entity**: Fields, crop plans, products, equipment, and operations all have an `attributes` JSONB column for type-specific or jurisdiction-specific data. This eliminates the need for subtables (e.g., `corn_planting_details`, `olive_grove_details`) and allows the same codebase to serve Iowa corn farms and Tuscan olive groves.

3. **Weather data as pure JSONB**: Weather observations vary by source and sensor availability. A Davis Instruments station reports different metrics than a NOAA grid point or an in-canopy IoT sensor. JSONB accommodates all sources without schema changes. The `(farm_id, observed_at)` index enables efficient time-range queries.

4. **Scouting observations embedded in the report**: Rather than a separate `scouting_observations` table, observations are a JSONB array within the report. This keeps the scouting workflow simple (one write per report) and matches the natural UX (a scout walks a field and records multiple observations in one session).

5. **Application-layer JSON Schema validation**: Every JSONB column has a documented JSON Schema (shown in comments). The application layer validates incoming data against these schemas before writing. This provides type safety comparable to relational columns while retaining JSONB flexibility.

6. **18 tables vs. 42 in the normalized model**: The hybrid approach achieves the same domain coverage with less than half the table count. This means fewer migrations, simpler ORM mappings, and faster development iteration — critical advantages for an MVP-stage product.

7. **PostGIS for spatial, JSONB for the rest**: Field boundaries use native PostGIS geometry for spatial indexing and operations (`ST_Area`, `ST_Intersects`, `ST_DWithin`). The original GeoJSON with its properties is preserved in `field_boundary_history.geojson_raw` for round-trip fidelity when exchanging data with external systems.

8. **Flat permission arrays over role-permission tables**: `organization_memberships.permissions` uses a JSONB array of permission strings (e.g., `["fields:read", "operations:write"]`). For most farm operations with small teams (2-20 users), this is simpler than a 3-table RBAC join and more than adequate for the access patterns involved.
