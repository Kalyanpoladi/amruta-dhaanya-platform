
# Amruta Dhaanya — High-Level Design (HLD)

| Document Information | Details |
|---|---|
| Project | Amruta Dhaanya Digital Commerce Platform |
| Document Type | High-Level Design |
| Version | 1.0 |
| Architecture | Layered Application Architecture |
| Environment | Production |
| Platform | Android and Web |

---

## 1. Executive Summary

Amruta Dhaanya is a digital commerce platform designed to connect local growers with households through technology.

The platform integrates mobile development, web technologies, API-driven business logic, structured operational data management and automated order processing.

The solution focuses on simplifying fresh produce discovery, inventory management, customer ordering and delivery operations.

## 2. Business Requirements

- Provide customers with current product availability.
- Support individual products and curated fresh baskets.
- Enable mobile and web-based shopping.
- Automate customer request processing.
- Validate product quantities and inventory availability.
- Calculate delivery charges dynamically.
- Maintain traceability between requests and confirmed orders.
- Reduce manual operational effort.
- Support cash-on-delivery transactions.

## 3. Project Scope

### In Scope

- Android application.
- Responsive web application.
- Product and basket catalogue.
- Shopping cart management.
- Customer checkout.
- Location-assisted delivery.
- Backend API integration.
- Inventory management.
- Approval-based order processing.
- PDF request receipts.
- Operational audit logging.

### Out of Scope

- Online payment gateway.
- Enterprise data warehouse.
- Distributed microservices.
- Real-time delivery vehicle tracking.
- Machine learning recommendation engine.

## 4. Solution Architecture

```mermaid
flowchart TD
    A["Android Application"] --> C["HTTPS API Layer"]
    B["Web Application"] --> C
    C --> D["Google Apps Script Backend"]
    D --> E["Validation and Business Rules"]
    E --> F["Google Sheets Data Layer"]
    F --> G["Staff Approval Workflow"]
    G --> H["Order Processing"]
    H --> I["Inventory Updates"]
    H --> J["Order Fulfilment"]
    I --> F

    classDef green fill:#214D32,color:#ffffff,stroke:#D5B878
    classDef gold fill:#FFF3D6,color:#51401C,stroke:#D5B878

    class A,B,D,F green
    class C,E,G,H,I,J gold
```

Detailed architecture:

[System Architecture](system-architecture.md)

## 5. Technology Selection

| Technology | Purpose | Selection Rationale |
|---|---|---|
| Kotlin | Android development | Native Android capabilities |
| Jetpack Compose | Mobile user interface | Declarative UI development |
| WebView | Hybrid integration | Reuse existing web functionality |
| HTML and CSS | Web presentation | Responsive customer interface |
| JavaScript | Frontend logic | Dynamic shopping functionality |
| Google Apps Script | Backend processing | Lightweight API and workflow automation |
| Google Sheets | Operational data storage | Cost-effective structured data management |
| JSON and HTTPS | API communication | Standard client-server integration |
| Android PdfDocument | Receipt generation | Native PDF creation |
| IONOS | Website deployment | Managed website hosting |

## 6. Functional Components

### 6.1 Product Catalogue

Displays fresh produce, categories, prices and inventory availability.

### 6.2 Basket Management

Supports curated product combinations and component-level inventory validation.

### 6.3 Shopping Cart

Maintains selected products, quantities, prices and basket totals.

### 6.4 Checkout

Captures customer details, delivery preferences and location information.

### 6.5 Pricing and Delivery Engine

Calculates product amounts, basket pricing, delivery charges and applicable distance-based charges.

### 6.6 Order Management

Processes customer requests through an approval-based workflow before generating confirmed orders.

### 6.7 Inventory Management

Validates stock availability and deducts inventory during successful order approval processing.

### 6.8 Receipt Generation

Generates downloadable and shareable PDF request receipts.

## 7. Data Architecture

The platform separates operational data into three logical categories.

### Master and Configuration Data

- Product inventory.
- Basket configurations.
- Basket component mappings.
- Pricing information.

### Transactional Data

- Customer requests.
- Customer request items.
- Customer orders.
- Customer order items.

### Audit Data

- Approval processing status.
- Inventory deduction details.
- Processing audit records.

Detailed documentation:

- [Data Flow Diagram](data-flow-diagram.md)
- [Entity Relationship Diagram](entity-relationship-diagram.md)

## 8. Order Processing Workflow

```mermaid
flowchart TD
    A["Customer Selects Products"] --> B["Shopping Cart"]
    B --> C["Checkout"]
    C --> D["Backend Validation"]
    D --> E{"Request Valid?"}
    E -->|No| F["Return Validation Error"]
    E -->|Yes| G["Create Customer Request"]
    G --> H["Request Receipt"]
    G --> I["Staff Approval"]
    I --> J{"Stock Available?"}
    J -->|No| K["Approval Review"]
    J -->|Yes| L["Protected Order Processing"]
    L --> M["Inventory Deduction"]
    L --> N["Create Confirmed Order"]
    L --> O["Approval Audit Log"]
    M --> P["Order Fulfilment"]
    N --> P
```

The initial customer request does not represent a confirmed order. Order confirmation occurs through the approval workflow.

## 9. Non-Functional Requirements

| Requirement | Design Approach |
|---|---|
| Usability | Responsive web and mobile interfaces |
| Reliability | Validation, duplicate protection and recovery controls |
| Maintainability | Separation of presentation and backend logic |
| Data Integrity | Logical relationships and application-level validation |
| Security | HTTPS, restricted WebView settings and signed builds |
| Performance | Availability caching and efficient data retrieval |
| Auditability | Request identifiers and approval logs |
| Compatibility | Android 6.0 and above, subject to device testing |

These are design objectives and implemented controls, not independently certified service-level guarantees.

## 10. Security Architecture

The platform incorporates:

- HTTPS-based client-server communication.
- Backend input validation.
- Request idempotency protection.
- Approval workflow locking.
- Restricted Android WebView configuration.
- Signed Android application builds.
- Controlled staff API access.
- Customer privacy documentation.

Production credentials, API keys and confidential configurations are excluded from public documentation.

## 11. Error Handling and Recovery

| Scenario | Handling Approach |
|---|---|
| Invalid customer request | Return validation error |
| Insufficient inventory | Reject or hold approval for review |
| Duplicate submission | Request idempotency checks |
| Duplicate order approval | Existing order and audit checks |
| Network interruption | Pending request recovery mechanism |
| Interrupted approval | Recovery-required audit status |
| Invalid pricing | Backend validation and reconciliation |

Recovery controls reduce operational risk but do not provide full database-level transactional guarantees.

## 12. Deployment Architecture

```mermaid
flowchart LR
    A["Android APK"] --> B["Customer Device"]
    C["IONOS Hosting"] --> D["Web Browser"]
    B --> E["Google Apps Script Deployment"]
    D --> E
    E --> F[("Google Sheets")]
    G["Authorized Staff"] --> F
```

### Current Deployment

- Website hosted through IONOS.
- Backend deployed as a Google Apps Script web application.
- Operational data maintained in Google Sheets.
- Android application packaged as signed APK and AAB.
- Direct APK installation tested.
- Google Play Store publication preparation in progress.

## 13. Architectural Limitations

The current architecture is optimized for local commerce operations.

Known considerations include:

- Google Apps Script execution quotas.
- Google Sheets storage and concurrency limitations.
- Application-managed relational integrity.
- Absence of database-level ACID transactions.
- Manual operational intervention in certain recovery scenarios.
- Automatic cancellation and inventory restoration improvements.
- Further privacy, consent and release verification requirements.

## 14. Future Architecture Roadmap

Potential future enhancements:

- Dedicated relational database.
- Cloud-native backend services.
- Centralized monitoring and alerting.
- Automated inventory restoration.
- Analytical data warehouse.
- Incremental data ingestion pipelines.
- Business intelligence dashboards.
- Application usage analytics.
- Automated CI/CD pipelines.

These are proposed enhancements, not currently implemented capabilities.

## 15. Conclusion

Amruta Dhaanya demonstrates the practical implementation of mobile engineering, API integration, structured data modelling, operational data processing and business workflow automation.

The architecture provides a cost-effective foundation for local commerce while supporting future technical improvements.

---

**Documentation Notice**

This document is a sanitized high-level engineering case study. It excludes production credentials, private configurations, customer records and proprietary implementation details.
