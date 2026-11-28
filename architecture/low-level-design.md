
# Amruta Dhaanya — Low-Level Design (LLD)

| Document Information | Details |
|---|---|
| Project | Amruta Dhaanya Digital Commerce Platform |
| Document Type | Low-Level Design |
| Version | 1.0 |
| Environment | Production |
| Architecture | Layered Application Architecture |

---

## 1. Introduction

This document describes the implementation-level design of the Amruta Dhaanya platform, including application components, API integration, data processing, inventory management and reliability mechanisms.

## 2. Android Application Components

| Component | Responsibility |
|---|---|
| MainActivity | Application lifecycle, navigation and integration |
| HomeScreen | Customer-facing application home |
| Product Catalogue | Product discovery and availability |
| Fresh Basket Components | Curated basket presentation |
| CartScreen | Cart management and quantity selection |
| CheckoutRepository | Backend communication and request protection |
| Checkout Models | Structured customer and transaction data |
| RequestConfirmationScreen | Request confirmation and receipt actions |
| RequestPdfGenerator | Native PDF document generation |

## 3. Component Interaction

```mermaid
flowchart TD
    A["MainActivity"] --> B["Home Screen"]
    B --> C["Product Catalogue"]
    B --> D["Fresh Baskets"]
    C --> E["Shared Shopping Cart"]
    D --> E
    E --> F["Checkout"]
    F --> G["Checkout Repository"]
    G --> H["Backend API"]
    H --> I["Request Confirmation"]
    I --> J["PDF Generator"]

    classDef green fill:#214D32,color:#ffffff,stroke:#D5B878
    classDef gold fill:#FFF3D6,color:#51401C,stroke:#D5B878

    class A,B,G,H green
    class C,D,E,F,I,J gold
```

## 4. API Processing Design

The backend receives HTTP requests from the Android and web applications.

The API processing layer performs:

- Request parsing.
- Action identification.
- Mandatory field validation.
- Product and basket validation.
- Quantity normalization.
- Pricing verification.
- Delivery charge calculation.
- Duplicate request protection.
- Structured data persistence.
- JSON response generation.

### Conceptual API Operations

| Operation | Purpose |
|---|---|
| Product Availability | Retrieve available inventory |
| Basket Availability | Retrieve curated basket configurations |
| Delivery Preview | Calculate delivery distance and charges |
| Mixed Customer Request | Submit individual products and baskets |
| Request Recovery | Recover an uncertain submission using its original identifier |

The operation names above describe logical capabilities rather than exposing the complete production API contract.

## 5. Customer Request Sequence

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Android App
    participant R as Checkout Repository
    participant B as Backend API
    participant D as Google Sheets

    C->>A: Place request
    A->>R: Validate checkout details
    R->>R: Persist request identifier and payload
    R->>B: Submit customer request
    B->>B: Validate request and pricing
    B->>D: Check inventory availability

    alt Valid request
        B->>D: Save request and line items
        D-->>B: Persistence result
        B-->>R: Request ID and response
        R->>R: Save confirmed submission state
        R-->>A: Successful request
        A-->>C: Display request confirmation
    else Validation failure
        B-->>R: Error response
        R-->>A: Validation message
        A-->>C: Display error
    end
```

## 6. Data Validation Design

| Validation | Implementation Objective |
|---|---|
| Customer Details | Ensure mandatory information is provided |
| Inventory Identifier | Validate product references |
| Quantity | Reject invalid or non-positive quantities |
| Availability | Verify requested stock |
| Pricing | Validate amounts against backend pricing |
| Basket Components | Validate individual component requirements |
| Delivery Charges | Apply configured delivery rules |
| Duplicate Requests | Prevent repeated transaction creation |
| Order Totals | Reconcile line amounts and final totals |

## 7. Data Transformation Design

The platform transforms customer selections into structured operational records.

### Transformation Examples

| Input | Transformation | Output |
|---|---|---|
| Product selection | Quantity and price validation | Request item |
| Basket selection | Component expansion | Inventory requirements |
| Mixed cart | Product and basket classification | Structured request |
| Customer location | Delivery calculation | Delivery charge |
| Approved request | Order record generation | Confirmed order |
| Approved quantities | Stock deduction | Updated inventory |

## 8. Inventory Management Algorithm

Inventory requirements are consolidated before approval.

For individual products:

    Required Quantity = Requested Quantity

For curated baskets:

    Required Quantity = Basket Quantity × Component Quantity

Where units differ, configured conversion rules normalize quantities into the inventory unit.

For successful approval:

    Remaining Stock = Available Stock - Required Stock

Stock deduction must not proceed when the available quantity is insufficient.

### Inventory Processing Workflow

```mermaid
flowchart TD
    A["Customer Request"] --> B["Read Request Items"]
    B --> C{"Item Type"}
    C -->|Individual| D["Read Product Quantity"]
    C -->|Basket| E["Expand Basket Components"]
    D --> F["Normalize Inventory Requirements"]
    E --> F
    F --> G["Aggregate Required Stock"]
    G --> H{"Sufficient Inventory?"}
    H -->|No| I["Hold for Approval Review"]
    H -->|Yes| J["Prepare Stock Changes"]
    J --> K["Protected Approval Processing"]
    K --> L["Update Inventory"]
    K --> M["Create Order Records"]
    K --> N["Update Approval Audit Log"]
```

## 9. Idempotency and Duplicate Prevention

Customer request submission uses a generated request identifier and persisted submission information.

The design aims to prevent duplicate requests caused by:

- Repeated button clicks.
- Network interruptions.
- Request retries.
- Application restarts.
- Uncertain server responses.

When a submission result is uncertain, the original identifier and payload are retained for recovery.

A modified request must not silently replace an unresolved submission.

## 10. Checkout Recovery Design

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Submitting
    Submitting --> RequestReceived: Successful response
    Submitting --> Rejected: Definitive rejection
    Submitting --> Uncertain: Network or response failure
    Uncertain --> Recovering: Retry original request
    Recovering --> RequestReceived: Request recovered
    Recovering --> Uncertain: Result still uncertain
    Recovering --> Rejected: Definitive rejection
    RequestReceived --> CartVerification
    CartVerification --> Completed: Original cart verified
    CartVerification --> ReviewRequired: Cart mismatch
    ReviewRequired --> CartVerification: Retry verification
    Rejected --> Ready
    Completed --> [*]
```

The application verifies the submitted cart before clearing it.

This reduces the risk of accidentally removing unrelated or modified cart items.

The diagram represents logical application states rather than exact internal state names.

## 11. Protected Order Approval

Customer requests are initially recorded separately from confirmed orders.

During staff approval, the backend performs:

1. Acquire the approval processing lock.
2. Validate the request and existing order references.
3. Check previous approval processing records.
4. Validate request amounts.
5. Calculate consolidated inventory requirements.
6. Verify available stock.
7. Record processing information.
8. Apply inventory changes.
9. Generate order and order item records.
10. Update request and order relationships.
11. Record successful completion.
12. Release the processing lock.

If an error occurs after processing has started, the approval journal supports identification of transactions requiring recovery.

## 12. Approval Processing States

| Logical State | Description |
|---|---|
| New Request | Customer request received |
| Approval Review | Request requires validation or intervention |
| Processing | Protected approval operation started |
| Completed | Approval processing completed |
| Recovery Required | Interrupted or partially completed processing requires review |

Customer request status and approval journal status are maintained as separate operational concepts.

## 13. Pricing and Delivery Calculation

The platform calculates product and basket amounts using configured pricing rules.

    Item Amount = Quantity × Applicable Unit Price

    Order Amount = Sum of Billable Item Amounts

    Delivery Charge = Base Charge + Applicable Distance Charge

    Final Amount = Order Amount + Delivery Charge

Applicable basket promotions are evaluated using backend pricing rules.

The backend validates submitted amounts to reduce inconsistencies between client-side calculations and operational records.

## 14. PDF Receipt Generation

The Android application generates a customer request receipt using native PDF generation capabilities.

The document includes:

- Request identifier.
- Customer and delivery information.
- Selected products and baskets.
- Requested quantities.
- Pricing summary.
- Delivery charges.
- Request confirmation status.
- Customer support information.

The PDF represents a customer request receipt, not a final tax invoice or proof of payment.

## 15. Security and Privacy Controls

- HTTPS communication.
- Backend input validation.
- Restricted WebView configuration.
- Signed Android release builds.
- Controlled staff API access.
- Duplicate request protection.
- Restricted application backup configuration.
- FileProvider-based PDF sharing.
- Customer privacy documentation.

These controls reduce risk but do not constitute a formal security certification.

## 16. Error Handling

| Failure Scenario | Handling Approach |
|---|---|
| Invalid input | Validation error |
| Insufficient inventory | Reject or hold approval |
| Duplicate request | Reuse existing submission result where applicable |
| Duplicate approval | Existing order and journal checks |
| Network timeout | Preserve pending submission |
| Cart mismatch | Prevent automatic cart clearance |
| Interrupted approval | Recovery-required audit record |
| PDF generation failure | Display error and allow retry |

## 17. Testing Strategy

### Functional Testing

- Product and basket discovery.
- Quantity selection.
- Shopping cart operations.
- Checkout validation.
- Delivery charge calculation.
- Customer request submission.
- Order approval.
- PDF generation and sharing.

### Data Quality Testing

- Invalid quantity rejection.
- Insufficient stock rejection.
- Basket component conversion.
- Order amount reconciliation.
- Duplicate approval prevention.
- Request-to-order relationship validation.

### Release Testing

- Signed APK generation.
- Android application installation.
- Production API connectivity.
- Website and Android integration.

Testing coverage is incremental. Comprehensive concurrency, interruption recovery and cross-device testing remain areas for further validation.

## 18. Known Technical Limitations

- Google Sheets does not provide database-level ACID transactions.
- Approval locking does not protect against every external spreadsheet modification.
- Recovery may require manual operational intervention.
- Automatic cancellation and inventory restoration require further development.
- Google Apps Script execution quotas constrain scalability.
- Application analytics and centralized monitoring are future enhancements.
- Privacy consent and broader release verification require completion.

## 19. Related Documentation

- [High-Level Design](high-level-design.md)
- [System Architecture](system-architecture.md)
- [Data Flow Diagram](data-flow-diagram.md)
- [Entity Relationship Diagram](entity-relationship-diagram.md)

## 20. Conclusion

The Amruta Dhaanya implementation demonstrates practical mobile development, API engineering, operational data modelling, data validation, business-rule transformations and automated order processing.

The platform applies reliability and data integrity controls while maintaining a lightweight architecture appropriate for its current operational scale.

---

**Documentation Notice**

This document is a sanitized implementation-level engineering case study. Production source code, credentials, private endpoints, customer records and confidential configurations are intentionally excluded.
