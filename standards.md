# Standards & API Reference

> Project: Farm Management Software · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO 11783 (ISOBUS) — Tractors and Machinery for Agriculture and Forestry: Serial Control and Communications Data Network**
- URL: https://www.iso.org/standard/57556.html
- The foundational communication protocol for agricultural machinery, derived from SAE J1939/CAN bus. Divided into multiple parts covering general mobile data communication, physical and data link layers, task control, implement messages, diagnostics, and file server functions. Any farm management system that needs to receive field operation data (planting populations, spray rates, yield maps) from equipment must understand ISOBUS and ISOXML. The AEF (Agricultural Industry Electronics Foundation) maintains a certification database at https://aef-isobus-database.org/ that catalogues certified tractor–implement combinations.

**ISO/TC 347 — Data-Driven Agrifood Systems (new committee, 2024)**
- URL: https://www.ansi.org/standards-news/all-news/4-30-24-harnessing-the-power-of-data-in-the-agrifood-industry-join-us-tag-to-iso-tc-347
- Established in 2024, this ISO technical committee focuses on uniform agricultural semantics, data exchange frameworks, and fundamental requirements for data-driven systems across the entire agrifood sector. Nine thematic areas include crop production, livestock, supply chains, OEMs, climate adaptation, and data governance. Directly relevant to the data model architecture of any farm management platform.

**ISO 21622-1:2026 — Remote Monitoring and Control Systems (RMCS) for Irrigation**
- URL: https://standards.iteh.ai/articles/blog/agriculture/agriculture-irrigation-standards-apr-2026
- Establishes a comprehensive framework for any remote monitoring and control system used in irrigation, applicable to open-field farming, greenhouses, orchards, and other agricultural infrastructures. Relevant to farm management systems that incorporate irrigation scheduling modules.

**ISO 18497-1:2024 — Safety of Partially Automated, Semi-Autonomous and Autonomous Agricultural Machinery**
- URL: https://www.iso.org/standard/82684.html
- Defines machine design principles and vocabulary for automated agricultural machinery. Relevant to farm management software that integrates with autonomous tractors, drones, or robotic platforms.

**ISO 24882 (in development) — Agricultural Machinery Cybersecurity Engineering**
- URL: https://compliancehub.wiki/iso-24882-the-new-global-standard-for-agricultural-machinery-cybersecurity/
- Under development by ISO/TC 23/SC 19 (Agricultural Electronics). As of late 2025, progressed to Draft International Standard (DIS) stage. Directly relevant to any farm software that interfaces with connected machinery or stores sensitive operational data.

**ISO 19115-1:2014 — Geographic Information: Metadata — Part 1: Fundamentals**
- URL: https://www.iso.org/standard/53798.html
- Defines the schema for describing geographic information and services, including identification, extent, quality, spatial reference, and distribution. The USDA's Cropland Data Layer already uses ISO 19115-3 metadata in XML format. Any farm management system storing field boundaries, soil maps, or yield maps should comply with this standard for interoperability with government agricultural datasets.

### W3C & IETF Standards

**RFC 7946 — GeoJSON**
- URL: https://datatracker.ietf.org/doc/html/rfc7946
- The de-facto standard format for encoding geographic features (field boundaries, field zones, waypoints) as JSON. All major farm management APIs (John Deere, Trimble, Leaf, FieldView) return field boundary data as GeoJSON. Any farm management system must support GeoJSON for field polygon import/export.

**OGC API — Features**
- URL: https://features.developer.ogc.org/
- Open Geospatial Consortium's RESTful API standard for serving geospatial feature data. Provides a standardised interface for requesting vector geospatial data including field boundaries and agricultural features. Relevant for farm systems that expose or consume field layer data through web services.

**OGC JSON-FG (Features and Geometries JSON)**
- URL: https://www.ogc.org/standards/json-fg/
- Extends GeoJSON to support coordinate reference systems beyond WGS 84 longitude/latitude, which is critical in many jurisdictions that use Cartesian or alternative geodetic coordinate systems for land registration. Relevant for global deployment of farm management platforms.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The standard authentication mechanism used by every major farm data platform (John Deere, Trimble, FieldView, Leaf Agriculture). All integrations require implementing the OAuth 2.0 Authorization Code flow (for user-delegated access) or Client Credentials flow (for machine-to-machine service integrations).

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Companion to OAuth 2.0; used for representing claims/tokens between farm data providers and third-party applications. Used by the John Deere Operations Center API and Trimble Agriculture API.

### Data Model & API Specifications

**ISOXML / ISO 11783-10 Task Data**
- URL: https://dev4agriculture.de/isoxml-library/
- The XML data exchange format defined within ISO 11783 for transferring task controller data (field operations, prescriptions, work records) between machine terminals and farm management information systems. The de-facto format for as-applied and as-planted data export from precision agriculture equipment. Open-source parsing libraries exist (ISOXML Library by dev4Agriculture).

**ADAPT Standard (AgGateway) — Agricultural Data Application Programming Toolkit**
- URL: https://adaptframework.org/ and https://aggateway.org/GetConnected/ADAPTStandard.aspx
- Released in 2024, ADAPT Standard v1.0 is the world's first standard supporting a broad range of farm data across farm management information systems. Contains a common data model for crop operations (Crop Plan, Observations & Measurements, Recommendation, Work Order, Work Record), a plugin architecture for format conversion, an open-source ISO plugin for ISOXML, and a set of open-source RESTful APIs. Over 500,000 downloads since 2014. Critical reference for designing the data model of any new farm management system.

**SPADE (Standardized Precision Ag Data Exchange) — AgGateway**
- URL: https://aggateway.org/eConnectivityActivities/Implementation/SPADEPrecisionAg.aspx
- The predecessor working group that produced ADAPT. Identified five canonical farm business process documents: Crop Plan, Observations & Measurements, Recommendation, Work Order, and Work Record. These map directly to the core data entities any farm management system must model.

**PICS (Aerial Imagery Metadata) — AgGateway**
- URL: https://aggateway.org/CurrentWork/On-Farm.aspx
- Defines metadata standards for satellite, aerial, and drone imagery used in field monitoring. Ensures imagery from different sources can be interpreted consistently across farm management platforms.

**OpenAPI Specification 3.2.0**
- URL: https://spec.openapis.org/oas/v3.2.0.html
- The current standard (released September 2025) for documenting REST APIs, with native support for OAuth 2.0, streaming media types (SSE, JSON Lines), and structured data. Any farm management platform exposing a developer API should publish an OpenAPI 3.1 or 3.2 specification.

**JSON:API Specification**
- URL: https://jsonapi.org/
- Used by farmOS (the leading open-source FMIS) for its REST API. Provides a standard convention for structuring JSON responses including relationships, pagination, and filtering. A viable alternative to bare REST for farm management APIs.

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749) + OpenID Connect 1.0**
- URL: https://openid.net/connect/
- All major farm data providers (John Deere, Trimble, FieldView, Leaf) require OAuth 2.0 for API access. OpenID Connect extends OAuth 2.0 with identity information. Implementing both is mandatory for any farm management platform that integrates third-party data providers or allows third-party apps to access its own data.

**OWASP API Security Top 10 (2023)**
- URL: https://owasp.org/API-Security/editions/2023/en/0x11-t10/
- The definitive security reference for API-driven applications. Particularly relevant given that farm data contains commercially sensitive crop plans, yield data, and financial records that require rigorous access control, rate limiting, and input validation.

**EU Data Act (2024) and GDPR**
- URL: https://enveve.com/agri-data-regulation-eu-gdpr-and-us/
- The EU Data Act (2024) introduces horizontal legal requirements for data sharing across sectors including agriculture. While the GDPR's direct application to agricultural data is limited (farm entities are not natural persons), identifiers of natural persons (farmer names, emails, phone numbers) within farm records are subject to GDPR. Any farm management platform operating in Europe must implement appropriate data subject rights mechanisms.

**EU Code of Conduct on Agricultural Data Sharing**
- URL: https://fefac.eu/wp-content/uploads/2020/07/eu_code_of_conduct_on_agricultural_data_sharing-1.pdf
- A voluntary framework (2018) establishing rights and responsibilities for data sharing in the EU agri-food sector. Defines principles including farmer data ownership and contractual requirements for data processors. De-facto expected compliance for any commercial farm management platform targeting European markets.

**Open Ag Data Alliance (OADA) — Privacy & Interoperability Framework**
- URL: https://openag.io/ and https://github.com/OADA
- An open standards project (aligned with IETF and W3C processes) providing protocols and reference implementations for secure agricultural data storage, transfer, and privacy. Core principle: each farmer owns data generated on their farm. Provides open-source reference server implementations. Key framework for any platform prioritising farmer data sovereignty.

### MCP Server Specifications

Model Context Protocol (MCP) is relevant to AI-native farm management systems that expose farm data and agronomic knowledge as context for AI agents. An MCP server wrapping the farm management system's data (field records, crop plans, work orders, weather data) would allow AI assistants to provide context-aware agronomic advice.

- MCP Specification: https://modelcontextprotocol.io/specification
- Relevant tool categories: field boundary resources, crop plan resources, agronomic recommendation tools, weather data resources, equipment telematics resources.

---

## Similar Products — Developer Documentation & APIs

### John Deere Operations Center API

- **Description:** John Deere's cloud platform for farm data management. Provides APIs for field operations data (as-applied, as-planted, harvest), equipment telematics, field boundaries, prescriptions, and files. The most widely used farm data API in precision agriculture.
- **API Documentation:** https://developer.deere.com/dev-doc-landing
- **Field Operations API:** https://developer.deere.com/dev-docs/field-operations
- **Equipment API:** https://developer.deere.com/dev-docs/equipment
- **Files API:** https://developer.deere.com/dev-docs/files
- **SDKs/Libraries:** No official SDK; community libraries available (e.g., Ruby gem `myjohndeere`). Leaf Agriculture provides a unified SDK that abstracts the John Deere API.
- **Developer Guide:** https://developer.deere.com/precision/get-started
- **Standards:** REST/JSON, OAuth 2.0 (migrated from OAuth 1.0 to OAuth 2.0). Supports ISOXML for field operation data.
- **Authentication:** OAuth 2.0 (Authorization Code flow). Developers register callback URLs in their OAuth Profile at developer.deere.com.

### Trimble Agriculture API (PTx Trimble)

- **Description:** Trimble's precision agriculture platform supporting field operations for mixed-equipment fleets. APIs cover as-applied data, field boundaries, guidance lines, prescriptions, and telematics. Works across all equipment brands.
- **API Documentation:** https://developer.trimble.com/docs/ag/ag-api/ and https://agdeveloper.trimble.com/api-docs
- **Ag Data API:** https://developer.trimble.com/docs/ag/data/
- **As-Applied Data:** https://developer.trimble.com/docs/ag/as-applied-data/
- **SDKs/Libraries:** Not publicly listed; access via API credentials request.
- **Developer Guide:** https://developer.trimble.com/docs/ag/guides/access
- **Standards:** REST/JSON, OpenAPI specification available. Supports Client/Farm/Field alignment, boundary exchange, prescription delivery.
- **Authentication:** OAuth 2.0 — both Authorization Code flow and Client Credentials Grant supported. Access credentials obtained via a request form.

### Climate FieldView API (Bayer)

- **Description:** FieldView is Bayer's digital farming platform with machine data integration for John Deere, Case IH, and other equipment. APIs expose field boundaries, seeding prescriptions, soil sample results, and as-applied/as-planted machine data.
- **API Documentation:** https://dev.fieldview.com/technical-documentation/
- **Developer Portal:** https://dev.fieldview.com/
- **SDKs/Libraries:** No official SDK; integration via REST API. Leaf Agriculture provides unified SDK access.
- **Developer Guide:** https://dev.fieldview.com/ (includes OAuth2 overview, field/boundary formats, prescription formats)
- **Standards:** REST/JSON, OAuth 2.0. Returns field boundaries as GeoJSON.
- **Authentication:** OAuth 2.0; developers receive clientId, clientSecret, and API Key after approval. All API calls must be made server-side (not from browser).
- **Contact:** fieldview.developer@bayer.com

### Leaf Agriculture API (Unified Farm Data)

- **Description:** Leaf provides a single unified API abstracting data from all major farm platforms (John Deere, Trimble, Climate FieldView, CNH, Raven, and others). Normalises machine data files into standard GeoJSON. The easiest path for developers who need to support multiple equipment brands.
- **API Documentation:** https://docs.withleaf.io/docs/
- **Introduction:** https://docs.withleaf.io/docs/introduction/
- **Developer Hub:** https://withleaf.io/for-developers/
- **SDKs/Libraries:** cURL, Node.js, and Python examples provided. REST API.
- **Developer Guide:** https://withleaf.io/for-developers/ and provider-specific guides (e.g., https://withleaf.io/en/tutorials/john-deere-authentication-with-leaf/)
- **Standards:** REST/JSON, GeoJSON for all spatial data. OAuth 2.0 for third-party provider connections.
- **Authentication:** Leaf API Key for primary authentication. OAuth 2.0 flows managed by Leaf when connecting user accounts to third-party providers.

### farmOS (Open-Source FMIS)

- **Description:** Open-source web-based farm record keeping and management application, built on Drupal. Provides a comprehensive REST API following the JSON:API specification. Licensed under GNU GPL v2.
- **API Documentation:** https://farmos.org/development/api/
- **GitHub Repository:** https://github.com/farmOS/farmOS
- **API Reference:** https://farmos.org/development/farmos-js/api/
- **SDKs/Libraries:** farmos.js (JavaScript/Node.js library). Python client library also available in the community.
- **Developer Guide:** https://farmos.org/development/api/
- **Standards:** JSON:API specification for all resources. UUIDs for all records. REST/HTTP. Data model covers logs (activity records), assets (lands, plants, animals, equipment), quantities, and terms.
- **Authentication:** OAuth 2.0 (personal access tokens and full OAuth flows). All resources accessible via /api/[entity-type]/[bundle] endpoints.

### Farmonaut API (Satellite & Weather Data)

- **Description:** Farmonaut provides satellite remote sensing and weather APIs for agricultural applications. Offers NDVI/EVI vegetation indices, soil moisture mapping, crop health monitoring, and historical satellite data back to 2015.
- **API Documentation:** https://farmonaut.com/farmonaut-satellite-weather-api-developer-docs
- **API Portal:** https://farmonaut.com/api
- **SDKs/Libraries:** REST API with JSON responses. Mobile and web integration supported.
- **Developer Guide:** https://farmonaut.com/farmonaut-satellite-weather-api-developer-docs
- **Standards:** REST/JSON. Sentinel satellite imagery (5-day revisit). NDVI, EVI, NDWI indices.
- **Authentication:** Bearer token authentication. Subscription-based API access.

### Microsoft Azure Data Manager for Agriculture (Deprecated)

- **Description:** Microsoft's cloud farm data platform (now retired — Microsoft announced retirement effective September 1, 2025). Provided APIs for farm operations data, satellite data, weather, and sensor integration, acting as a hub aggregating data from providers including Climate FieldView.
- **API Documentation (archived):** https://learn.microsoft.com/en-us/rest/api/data-manager-for-agri/
- **Overview:** https://learn.microsoft.com/en-us/azure/data-manager-for-agri/overview-azure-data-manager-for-agriculture
- **Standards:** REST/JSON, OpenAPI. Base URL pattern: https://{resource-name}.farmbeats.azure.net
- **Authentication:** Microsoft Entra (Azure AD) service principal access tokens.
- **Note:** This service is retired as of September 2025. It is documented here for reference, as its data model concepts (farms, fields, seasons, crop activities) inform the standard nomenclature used across the industry.

### OADA Reference Server (Open Ag Data Alliance)

- **Description:** Open-source reference implementation of the OADA API specification for secure, farmer-controlled agricultural data storage and exchange. Provides a privacy-preserving alternative to proprietary farm data platforms.
- **GitHub:** https://github.com/OADA
- **Specification:** https://openag.io/principles/
- **Standards:** REST/JSON. Built on IETF/W3C protocols. Designed for interoperability with ADAPT and ISOXML.
- **Authentication:** OAuth 2.0 with farmer-controlled consent management.

---

## Notes

### Data Model Nomenclature

Across the major platforms, a common hierarchy has emerged for organizing farm data:

```
Organization / Enterprise
  └── Farm (a legal/operating entity)
        └── Field (a named parcel or management unit)
              └── Season / Crop Year
                    └── Operation / Activity (planting, spraying, harvesting)
                          └── Machine Data / As-Applied Records
```

This hierarchy is reflected in ADAPT Standard, the John Deere Operations Center API, Trimble's API, and farmOS's asset/log data model. Any new farm management system should adopt this hierarchy to maximise interoperability.

### Emerging Standards

- **High-Speed ISOBUS (Ethernet-based):** AEF is developing a next-generation ISOBUS standard based on Ethernet, offering speeds approximately 4,000 times faster than current CAN-based systems. This will enable real-time video, large file transfer, and cloud connectivity directly from implements.
- **ISO/TC 347 Data Standards:** The new ISO committee formed in 2024 is expected to publish foundational agrifood data standards through 2026–2028. Monitoring its work programme is recommended.
- **ISO 24882 Cybersecurity:** Once finalised, this standard will set baseline cybersecurity engineering requirements for connected agricultural machinery, which will cascade into requirements for farm management software that interfaces with such machinery.

### Areas Where Standards Remain Immature

- **Smallholder and low-connectivity farm data**: Existing standards assume connected machinery and cloud infrastructure; standards for paper-based or offline-first farm record keeping are lacking.
- **Carbon and sustainability accounting**: No universal standard yet for farm-level carbon sequestration, emission accounting, or sustainability reporting, though ISO/TC 347 is beginning work in this area.
- **AI-generated agronomic recommendations**: No formal standard for the provenance, audibility, or liability attribution of AI-generated crop advice integrated into FMIS platforms.
