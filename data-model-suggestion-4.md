# Data Model Suggestion 4: Graph-Relational (Traceability-First)

> Project: Farm Management Software · Created: 2026-05-24

## Philosophy

This model combines **relational tables for operational CRUD** with a **property graph layer for traceability, lineage, and supply chain queries**. The relational core handles day-to-day farm management (fields, crops, operations, financials), while the graph layer captures the "connects-to" relationships that are difficult to express in pure relational schemas: input-to-harvest traceability chains, equipment-to-field assignment histories, agronomist recommendation networks, and supply chain provenance from seed purchase through grain delivery.

The approach is motivated by the growing demand for **farm-to-fork traceability** driven by retailer sustainability mandates, carbon credit verification, and food safety regulations. When a contamination event occurs or a carbon credit must be verified, the system needs to answer graph traversal questions: "Which fields received Product X? Which harvest lots came from those fields? Where were those lots delivered?" These questions are multi-hop relationship queries that are awkward as SQL joins but natural as graph traversals.

The graph is implemented using a **relational property graph pattern** (`graph_nodes` and `graph_edges` tables with JSONB properties), keeping everything in PostgreSQL. This avoids the operational complexity of a separate graph database (Neo4j/Neptune) while providing graph query capabilities via recursive CTEs. For deployments that need sub-second graph traversal on millions of edges, the design can be migrated to a dedicated graph database by exporting the node/edge tables.

**Best for:** Farm management platforms where traceability, supply chain integration, carbon credit provenance, and food safety compliance are primary differentiators.

**Trade-offs:**
- (+) Natural multi-hop traceability queries — "trace this grain lot back to every input applied"
- (+) Carbon credit verification chains with full provenance
- (+) Supply chain visibility from seed supplier to grain buyer
- (+) Flexible relationship modeling — new relationship types don't require schema changes
- (+) Single PostgreSQL database — no separate graph infrastructure needed
- (-) Graph queries via recursive CTEs are slower than native graph databases for very large graphs
- (-) Dual write pattern (relational tables + graph edges) adds application complexity
- (-) Developers must understand both relational and graph query patterns
- (-) Graph edge maintenance requires careful lifecycle management (stale edges)
- (-) Reporting tools work well with relational tables but poorly with graph traversals

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ADAPT Standard (AgGateway) | Operational entities (Plan, WorkOrder, WorkRecord) are relational tables. ADAPT's cross-entity references become graph edges. |
| GS1 Standards | Product GTINs and lot numbers are properties on graph nodes, enabling GS1-compatible traceability queries (GTIN + batch → origin field). |
| ISO 11783-10 (ISOXML) | ISOXML Task records create both relational operation records and graph edges (Task → Field, Task → Device, Task → Product). |
| RFC 7946 (GeoJSON) | Field boundaries stored as PostGIS geometry. Graph nodes reference spatial entities for geographic traceability queries. |
| EU Code of Conduct on Ag Data | The graph layer provides a verifiable provenance chain for every data point, supporting farmer data sovereignty claims. |
| ISO 22000 / HACCP | Food safety traceability chains are modeled as graph paths from input → field → harvest → delivery. |
| GHG Protocol | Carbon accounting follows graph edges to attribute emissions from inputs and operations to specific harvest lots. |

---

## Relational Core (Operational CRUD)

```sql
-- ============================================================
-- ORGANIZATIONS, USERS, FARMS, FIELDS — standard relational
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
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE TABLE farms (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    country_code    CHAR(2) NOT NULL,
    timezone        VARCHAR(50) DEFAULT 'UTC',
    total_area_ha   NUMERIC(12, 4),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_farms_org ON farms(organization_id);

CREATE TABLE fields (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    farm_id         UUID NOT NULL REFERENCES farms(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    area_ha         NUMERIC(12, 4),
    boundary        geometry(MultiPolygon, 4326),
    soil_type       VARCHAR(100),
    irrigation_type VARCHAR(100),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fields_farm ON fields(farm_id);
CREATE INDEX idx_fields_geom ON fields USING GIST(boundary);

CREATE TABLE seasons (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    year            INTEGER NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE crop_plans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    season_id       UUID NOT NULL REFERENCES seasons(id) ON DELETE CASCADE,
    field_id        UUID NOT NULL REFERENCES fields(id) ON DELETE CASCADE,
    crop_type       VARCHAR(100) NOT NULL,
    crop_variety    VARCHAR(255),
    planned_area_ha NUMERIC(12, 4),
    status          VARCHAR(50) NOT NULL DEFAULT 'planned',
    planting_date   DATE,
    harvest_date    DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_crop_plans_season ON crop_plans(season_id);
CREATE INDEX idx_crop_plans_field ON crop_plans(field_id);

CREATE TABLE products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category        VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    manufacturer    VARCHAR(255),
    gtin            VARCHAR(14),
    registration_no VARCHAR(100),
    active_ingredients TEXT[],
    default_unit    VARCHAR(20) NOT NULL,
    is_restricted   BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_products_gtin ON products(gtin) WHERE gtin IS NOT NULL;

CREATE TABLE equipment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    equipment_type  VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    make            VARCHAR(100),
    model           VARCHAR(100),
    serial_number   VARCHAR(100),
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_equipment_org ON equipment(organization_id);

-- ============================================================
-- OPERATIONS
-- ============================================================

CREATE TABLE operations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    field_id        UUID NOT NULL REFERENCES fields(id),
    crop_plan_id    UUID REFERENCES crop_plans(id),
    operation_type  VARCHAR(50) NOT NULL,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    actual_area_ha  NUMERIC(12, 4),
    source          VARCHAR(50) DEFAULT 'manual',
    recorded_by     UUID NOT NULL REFERENCES users(id),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ops_org ON operations(organization_id);
CREATE INDEX idx_ops_field ON operations(field_id);
CREATE INDEX idx_ops_type ON operations(operation_type);
CREATE INDEX idx_ops_date ON operations(started_at);

CREATE TABLE operation_products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    operation_id    UUID NOT NULL REFERENCES operations(id) ON DELETE CASCADE,
    product_id      UUID NOT NULL REFERENCES products(id),
    lot_number      VARCHAR(100),              -- critical for traceability
    rate_per_ha     NUMERIC(12, 4),
    rate_unit       VARCHAR(20),
    total_quantity  NUMERIC(14, 4),
    total_unit      VARCHAR(20),
    cost_per_unit   NUMERIC(12, 4),
    total_cost      NUMERIC(14, 2),
    currency        CHAR(3) DEFAULT 'USD',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_op_products_op ON operation_products(operation_id);
CREATE INDEX idx_op_products_product ON operation_products(product_id);
CREATE INDEX idx_op_products_lot ON operation_products(lot_number) WHERE lot_number IS NOT NULL;

CREATE TABLE operation_equipment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    operation_id    UUID NOT NULL REFERENCES operations(id) ON DELETE CASCADE,
    equipment_id    UUID NOT NULL REFERENCES equipment(id),
    hours_used      NUMERIC(8, 2),
    fuel_used_l     NUMERIC(10, 2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_op_equip_op ON operation_equipment(operation_id);

-- ============================================================
-- HARVEST LOTS — the key traceability unit
-- ============================================================

CREATE TABLE harvest_lots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    operation_id    UUID NOT NULL REFERENCES operations(id),
    crop_plan_id    UUID NOT NULL REFERENCES crop_plans(id),
    field_id        UUID NOT NULL REFERENCES fields(id),
    lot_number      VARCHAR(100) NOT NULL UNIQUE, -- unique traceability identifier
    quantity        NUMERIC(14, 4) NOT NULL,
    quantity_unit   VARCHAR(20) NOT NULL,
    moisture_pct    NUMERIC(5, 2),
    test_weight     NUMERIC(8, 2),
    grade           VARCHAR(50),
    quality_data    JSONB DEFAULT '{}',
    harvested_at    TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_harvest_lots_org ON harvest_lots(organization_id);
CREATE INDEX idx_harvest_lots_field ON harvest_lots(field_id);
CREATE INDEX idx_harvest_lots_lot ON harvest_lots(lot_number);

-- ============================================================
-- SUPPLY CHAIN ENTITIES
-- ============================================================

CREATE TABLE trading_partners (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    partner_type    VARCHAR(50) NOT NULL,       -- supplier, buyer, transporter, storage
    name            VARCHAR(255) NOT NULL,
    gln             VARCHAR(13),               -- GS1 Global Location Number
    address         TEXT,
    contact_email   VARCHAR(255),
    contact_phone   VARCHAR(50),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_partners_org ON trading_partners(organization_id);
CREATE INDEX idx_partners_type ON trading_partners(partner_type);

CREATE TABLE deliveries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    delivery_type   VARCHAR(50) NOT NULL,       -- inbound_input, outbound_grain, internal_transfer
    partner_id      UUID REFERENCES trading_partners(id),
    delivery_date   TIMESTAMPTZ NOT NULL,
    reference_number VARCHAR(100),
    vehicle_id      VARCHAR(100),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE delivery_lines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    delivery_id     UUID NOT NULL REFERENCES deliveries(id) ON DELETE CASCADE,
    product_id      UUID REFERENCES products(id),
    harvest_lot_id  UUID REFERENCES harvest_lots(id),
    lot_number      VARCHAR(100),
    quantity        NUMERIC(14, 4) NOT NULL,
    quantity_unit   VARCHAR(20) NOT NULL,
    quality_data    JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_delivery_lines_delivery ON delivery_lines(delivery_id);
CREATE INDEX idx_delivery_lines_lot ON delivery_lines(harvest_lot_id);
```

## Property Graph Layer

```sql
-- ============================================================
-- PROPERTY GRAPH — nodes and edges for traceability traversal
-- ============================================================

-- Graph nodes represent any entity that participates in traceability chains.
-- Each node references a relational table row via (entity_type, entity_id).
CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,       -- field, crop_plan, operation, product, equipment,
                                                -- harvest_lot, delivery, partner, product_lot
    entity_id       UUID NOT NULL,              -- FK to the relational table
    label           VARCHAR(255) NOT NULL,      -- human-readable label for display
    properties      JSONB NOT NULL DEFAULT '{}', -- cached/denormalized properties for graph queries
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (entity_type, entity_id)
);

CREATE INDEX idx_gnodes_org ON graph_nodes(organization_id);
CREATE INDEX idx_gnodes_type ON graph_nodes(entity_type);
CREATE INDEX idx_gnodes_entity ON graph_nodes(entity_type, entity_id);
CREATE INDEX idx_gnodes_props ON graph_nodes USING GIN(properties jsonb_path_ops);

-- Graph edges represent typed, directed relationships between nodes.
CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    source_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    edge_type       VARCHAR(100) NOT NULL,      -- see edge type taxonomy below
    properties      JSONB NOT NULL DEFAULT '{}', -- relationship-specific data
    valid_from      TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_to        TIMESTAMPTZ,                -- NULL = currently valid
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_gedges_org ON graph_edges(organization_id);
CREATE INDEX idx_gedges_source ON graph_edges(source_node_id);
CREATE INDEX idx_gedges_target ON graph_edges(target_node_id);
CREATE INDEX idx_gedges_type ON graph_edges(edge_type);
CREATE INDEX idx_gedges_validity ON graph_edges(valid_from, valid_to);
CREATE INDEX idx_gedges_props ON graph_edges USING GIN(properties jsonb_path_ops);

-- Composite index for the most common traversal pattern
CREATE INDEX idx_gedges_traverse ON graph_edges(source_node_id, edge_type, valid_to);
```

### Edge Type Taxonomy

```
-- STRUCTURAL RELATIONSHIPS
BELONGS_TO          farm → organization, field → farm
PLANNED_FOR         crop_plan → field, crop_plan → season

-- INPUT TRACEABILITY (forward chain: input → field → harvest)
APPLIED_TO          operation → field        { date, area_ha }
USED_IN             product → operation      { rate, quantity, lot_number }
OPERATED_BY         equipment → operation    { hours }
PERFORMED_BY        user → operation         { role }

-- HARVEST TRACEABILITY (forward chain: field → harvest → delivery)
PRODUCED_FROM       harvest_lot → field      { season, crop }
HARVESTED_BY        operation → harvest_lot  { date }
DELIVERED_TO        harvest_lot → partner    { date, quantity, reference }
RECEIVED_FROM       delivery → partner       { date }

-- SUPPLY CHAIN (input sourcing)
PURCHASED_FROM      product_lot → partner    { date, invoice, lot_number }
SUPPLIED_TO         partner → organization   { contract }

-- AGRONOMIC RELATIONSHIPS
RECOMMENDED_BY      operation → user         { recommendation_date }
OBSERVED_IN         pest/disease → field     { date, severity }
ROTATES_WITH        crop_plan → crop_plan    { previous_season }

-- CARBON / SUSTAINABILITY
EMITS               operation → carbon_event { ghg_kg_co2e, source }
SEQUESTERS          field → carbon_event     { tonnes_c, method }
VERIFIED_BY         carbon_event → user      { verification_date, standard }
```

## Carbon & Sustainability Tracking

```sql
-- ============================================================
-- CARBON EVENTS — tracked as graph nodes for provenance chains
-- ============================================================

CREATE TABLE carbon_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    field_id        UUID NOT NULL REFERENCES fields(id),
    season_id       UUID REFERENCES seasons(id),
    event_type      VARCHAR(50) NOT NULL,       -- emission, sequestration, avoidance
    source_category VARCHAR(100) NOT NULL,      -- fuel_combustion, n2o_fertilizer, soil_carbon_change, cover_crop
    ghg_kg_co2e     NUMERIC(14, 4) NOT NULL,   -- positive = emission, negative = sequestration
    calculation_method VARCHAR(100),            -- ipcc_tier1, measured, modeled
    verification_status VARCHAR(50) DEFAULT 'unverified', -- unverified, pending, verified, rejected
    evidence        JSONB DEFAULT '{}',
    -- evidence example: {
    --   "operation_id": "uuid",
    --   "fuel_litres": 45,
    --   "emission_factor": 2.68,
    --   "n_applied_kg": 150,
    --   "n2o_fraction": 0.01
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_carbon_org ON carbon_events(organization_id);
CREATE INDEX idx_carbon_field ON carbon_events(field_id);
CREATE INDEX idx_carbon_season ON carbon_events(season_id);
CREATE INDEX idx_carbon_type ON carbon_events(event_type);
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
    category        VARCHAR(50) NOT NULL,
    transaction_type VARCHAR(20) NOT NULL,
    amount          NUMERIC(14, 2) NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    transaction_date DATE NOT NULL,
    description     TEXT,
    vendor          VARCHAR(255),
    invoice_ref     VARCHAR(100),
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fin_txn_org ON financial_transactions(organization_id);
CREATE INDEX idx_fin_txn_field ON financial_transactions(field_id);
CREATE INDEX idx_fin_txn_date ON financial_transactions(transaction_date);
```

## Audit Log

```sql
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
    old_values      JSONB,
    new_values      JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id, created_at);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

---

## Example Graph Queries

### Full Input Traceability: What inputs were applied to the field that produced harvest lot X?

```sql
-- Trace backward from a harvest lot to all inputs
WITH RECURSIVE trace AS (
    -- Start at the harvest lot node
    SELECT
        gn.id AS node_id,
        gn.entity_type,
        gn.entity_id,
        gn.label,
        ge.edge_type,
        0 AS depth,
        ARRAY[gn.id] AS path
    FROM graph_nodes gn
    WHERE gn.entity_type = 'harvest_lot'
      AND gn.entity_id = '<harvest-lot-uuid>'

    UNION ALL

    -- Follow edges backward (target → source)
    SELECT
        gn2.id,
        gn2.entity_type,
        gn2.entity_id,
        gn2.label,
        ge.edge_type,
        t.depth + 1,
        t.path || gn2.id
    FROM trace t
    JOIN graph_edges ge ON ge.target_node_id = t.node_id
    JOIN graph_nodes gn2 ON gn2.id = ge.source_node_id
    WHERE t.depth < 5                          -- max traversal depth
      AND NOT gn2.id = ANY(t.path)             -- cycle prevention
      AND (ge.valid_to IS NULL OR ge.valid_to > now())
)
SELECT entity_type, entity_id, label, edge_type, depth
FROM trace
ORDER BY depth, entity_type;
```

### Forward Traceability: Where did the grain from Field X end up?

```sql
WITH RECURSIVE forward_trace AS (
    SELECT
        gn.id AS node_id,
        gn.entity_type,
        gn.entity_id,
        gn.label,
        NULL::varchar AS edge_type,
        0 AS depth
    FROM graph_nodes gn
    WHERE gn.entity_type = 'field'
      AND gn.entity_id = '<field-uuid>'

    UNION ALL

    SELECT
        gn2.id,
        gn2.entity_type,
        gn2.entity_id,
        gn2.label,
        ge.edge_type,
        ft.depth + 1
    FROM forward_trace ft
    JOIN graph_edges ge ON ge.source_node_id = ft.node_id
    JOIN graph_nodes gn2 ON gn2.id = ge.target_node_id
    WHERE ft.depth < 6
      AND ge.edge_type IN ('PRODUCED_FROM', 'HARVESTED_BY', 'DELIVERED_TO')
      AND (ge.valid_to IS NULL OR ge.valid_to > now())
)
SELECT entity_type, entity_id, label, edge_type, depth
FROM forward_trace
WHERE depth > 0
ORDER BY depth;
```

### Contamination Impact: Which deliveries are affected if Product X (lot Y) is recalled?

```sql
WITH RECURSIVE impact AS (
    -- Start at the recalled product lot
    SELECT gn.id AS node_id, gn.entity_type, gn.label, 0 AS depth
    FROM graph_nodes gn
    WHERE gn.entity_type = 'product'
      AND gn.entity_id = '<product-uuid>'
      AND gn.properties->>'lot_number' = '<recalled-lot>'

    UNION ALL

    SELECT gn2.id, gn2.entity_type, gn2.label, i.depth + 1
    FROM impact i
    JOIN graph_edges ge ON ge.source_node_id = i.node_id
    JOIN graph_nodes gn2 ON gn2.id = ge.target_node_id
    WHERE i.depth < 8
      AND ge.edge_type IN ('USED_IN', 'APPLIED_TO', 'PRODUCED_FROM', 'DELIVERED_TO')
)
SELECT entity_type, label, COUNT(*) AS affected_count
FROM impact
WHERE entity_type IN ('field', 'harvest_lot', 'delivery')
GROUP BY entity_type, label
ORDER BY entity_type;
```

### Carbon Credit Provenance: Full chain for a verified carbon credit

```sql
SELECT
    gn.label AS entity,
    gn.entity_type,
    ge.edge_type AS relationship,
    ge.properties AS details,
    ce.ghg_kg_co2e,
    ce.verification_status
FROM carbon_events ce
JOIN graph_nodes gn_carbon ON gn_carbon.entity_type = 'carbon_event' AND gn_carbon.entity_id = ce.id
JOIN graph_edges ge ON ge.source_node_id = gn_carbon.id OR ge.target_node_id = gn_carbon.id
JOIN graph_nodes gn ON gn.id = CASE
    WHEN ge.source_node_id = gn_carbon.id THEN ge.target_node_id
    ELSE ge.source_node_id
END
WHERE ce.organization_id = '<org-uuid>'
  AND ce.season_id = '<season-uuid>'
  AND ce.verification_status = 'verified'
ORDER BY ce.field_id, ce.event_type;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & RBAC | 3 | organizations, users, organization_memberships |
| Farm & Field | 3 | farms, fields, seasons |
| Crop Plans | 1 | crop_plans |
| Products & Equipment | 2 | products, equipment |
| Operations | 3 | operations, operation_products, operation_equipment |
| Harvest & Supply Chain | 4 | harvest_lots, trading_partners, deliveries, delivery_lines |
| Graph Layer | 2 | graph_nodes, graph_edges |
| Carbon | 1 | carbon_events |
| Financial | 1 | financial_transactions |
| Audit | 1 | audit_log |
| **Total** | **21** | Plus graph nodes/edges provide flexible relationship modeling |

---

## Key Design Decisions

1. **Relational for CRUD, graph for traversal**: Day-to-day operations (create a field, record an operation, enter a transaction) use standard relational tables with foreign keys. The graph layer is populated in parallel (via application-level hooks or database triggers) and used specifically for traceability, impact analysis, and supply chain queries. This avoids forcing graph thinking on routine CRUD operations.

2. **Harvest lots as the primary traceability unit**: The `harvest_lots` table with a unique `lot_number` is the linchpin of the traceability system. Every input that went into producing a lot, and every delivery that consumed a lot, is connected via graph edges. This aligns with GS1 traceability standards where the lot/batch identifier is the fundamental unit of trace.

3. **Temporal edges with `valid_from`/`valid_to`**: Graph edges have validity windows, enabling temporal traceability queries ("who was responsible for this field in January 2026?") without deleting historical relationships. Edges with `valid_to = NULL` represent currently active relationships.

4. **Trading partners as first-class entities**: Unlike the other models, this design explicitly models suppliers, buyers, and transporters in a `trading_partners` table with GS1 GLN (Global Location Number) support. This enables full supply chain graph traversal from seed supplier through to grain buyer.

5. **Carbon events connected via graph edges**: Carbon emissions and sequestration events are stored relationally but connected to their source operations, fields, and verification agents via the graph layer. This creates an auditable provenance chain for every carbon credit claim — a requirement for verified carbon credit markets.

6. **Product lot numbers tracked at the operation level**: `operation_products.lot_number` captures which specific lot of a product was used in each operation. This enables product recall traceability: if a fertilizer lot is contaminated, the graph can trace every field and harvest affected by that specific lot.

7. **Dual-write managed at the application layer**: When a new operation is created, the application simultaneously creates the relational record and the corresponding graph nodes and edges. This could alternatively be implemented as PostgreSQL triggers, but application-level management provides more control over edge types and properties.

8. **Graph performance boundary**: For farms with fewer than 100,000 graph edges (typical for even large operations spanning several seasons), PostgreSQL recursive CTEs perform well (< 100ms for 5-hop traversals). For agricultural cooperatives or supply chain platforms with millions of edges, the `graph_nodes` and `graph_edges` tables can be exported to Neo4j or Amazon Neptune with a straightforward ETL process, since the schema is already property-graph-compatible.
