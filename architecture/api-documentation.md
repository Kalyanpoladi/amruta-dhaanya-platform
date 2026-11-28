
# Amruta Dhaanya — API Integration Documentation

| Document Information | Details |
|---|---|
| Project | Amruta Dhaanya Digital Commerce Platform |
| Document Type | API Integration Documentation |
| Version | 1.0 |
| Communication Protocol | HTTPS |
| Data Exchange Format | JSON |
| Backend | Google Apps Script |
| Consumers | Android and Web Applications |

---

## 1. Overview

The Amruta Dhaanya platform uses HTTP-based API integration to connect customer-facing applications with centralized backend services.

The integration layer supports product discovery, inventory retrieval, basket management, customer request submission and operational data processing.

## 2. API Architecture

```mermaid
flowchart LR
    A["Android Application"] --> C["HTTPS API"]
    B["Web Application"] --> C
    C --> D["Request Handler"]
    D --> E["Data Validation"]
    E --> F["Business Logic"]
    F --> G[("Google Sheets")]
    G --> H["Response Generation"]
    H --> I["JSON Response"]
    I --> A
    I --> B

    classDef green fill:#214D32,color:#ffffff,stroke:#D5B878
    classDef gold fill:#FFF3D6,color:#51401C,stroke:#D5B878

    class A,B,D,G green
    class C,E,F,H,I gold
```

## 3. API Design Principles

- Standardized JSON data exchange.
- Centralized business logic.
- Server-side input validation.
- Consistent response handling.
- Request idempotency.
- Duplicate transaction prevention.
- Separation of client and backend responsibilities.
- Protection of confidential configurations.

## 4. API Operations

| Logical Operation | Method | Responsibility |
|---|---|---|
| Product Availability | GET | Retrieve product information and stock availability |
| Basket Availability | GET | Retrieve curated basket configurations |
| Customer Request Submission | POST | Submit individual products and baskets |
| Request Recovery | POST | Retry an uncertain submission using its original identifier |

The backend uses action-based HTTP request handling rather than a conventional resource-based REST API.

The operation names and JSON examples in this document are illustrative and do not represent the exact production API contract.

## 5. Product Availability

### Purpose

Retrieve available products, categories, pricing and inventory information.

### Illustrative JSON Response

```json
{
  "success": true,
  "products": [
    {
      "inventoryId": "DEMO-001",
      "itemName": "Tomato",
      "category": "Vegetables",
      "unit": "kg",
      "price": 40,
      "availableQuantity": 25,
      "status": "Available"
    },
    {
      "inventoryId": "DEMO-002",
      "itemName": "Okra",
      "category": "Vegetables",
      "unit": "kg",
      "price": 60,
      "availableQuantity": 15,
      "status": "Available"
    }
  ]
}
```

### Data Processing

- Retrieve inventory records.
- Normalize product attributes.
- Evaluate stock availability.
- Prepare structured JSON output.
- Return product information to the client.

## 6. Basket Availability

### Purpose

Retrieve curated fresh produce baskets and their associated product components.

### Illustrative JSON Response

```json
{
  "success": true,
  "baskets": [
    {
      "basketId": "DEMO-BASKET-001",
      "basketName": "Nitya Basket",
      "price": 199,
      "status": "Available",
      "components": [
        {
          "inventoryId": "DEMO-001",
          "itemName": "Tomato",
          "quantity": 1,
          "unit": "kg"
        },
        {
          "inventoryId": "DEMO-002",
          "itemName": "Okra",
          "quantity": 0.5,
          "unit": "kg"
        }
      ]
    }
  ]
}
```

Basket component information supports inventory validation and stock deduction during order approval.

## 7. Customer Request Submission

### Purpose

Submit customer requests containing individual products, curated baskets or a combination of both.

### HTTP Method

POST

### Content Type

application/json

### Illustrative Request Payload

```json
{
  "action": "createMixedCustomerRequest",
  "idempotencyKey": "DEMO-UNIQUE-REQUEST-001",
  "customer": {
    "name": "Demo Customer",
    "mobile": "DEMO_PHONE",
    "address": "Demo Delivery Address"
  },
  "items": [
    {
      "itemType": "Individual",
      "inventoryId": "DEMO-001",
      "quantity": 2,
      "unit": "kg"
    },
    {
      "itemType": "Basket",
      "basketId": "DEMO-BASKET-001",
      "quantity": 1
    }
  ],
  "paymentMethod": "Cash on Delivery"
}
```

### Illustrative Successful Response

```json
{
  "success": true,
  "requestId": "DEMO-REQ-001",
  "status": "Request Received",
  "pricing": {
    "orderAmount": 279,
    "deliveryCharge": 45,
    "totalAmount": 324,
    "currency": "INR"
  },
  "message": "Customer request received successfully"
}
```

A successful request submission does not represent final order approval.

The request is processed through a separate staff approval workflow.

All customer details, identifiers, prices and amounts above are synthetic demonstration data.

## 8. Backend Processing Sequence

```mermaid
sequenceDiagram
    participant C as Client Application
    participant A as Backend API
    participant V as Validation Layer
    participant D as Operational Data Store

    C->>A: Submit JSON request
    A->>V: Validate request
    V->>D: Retrieve inventory and pricing
    D-->>V: Operational data
    V->>V: Validate quantities and calculate totals

    alt Valid request
        V-->>A: Validation successful
        A->>D: Persist request and line items
        D-->>A: Persistence result
        A-->>C: Request ID and pricing summary
    else Invalid request
        V-->>A: Validation failure
        A-->>C: Structured error response
    end
```

## 9. Error Response Design

### Insufficient Inventory

```json
{
  "success": false,
  "errorCode": "INSUFFICIENT_STOCK",
  "message": "Requested quantity exceeds available stock"
}
```

### Invalid Request

```json
{
  "success": false,
  "errorCode": "VALIDATION_ERROR",
  "message": "Required customer information is missing"
}
```

### Uncertain Submission

```json
{
  "success": false,
  "errorCode": "RECOVERY_REQUIRED",
  "message": "Verify the original request before resubmission"
}
```

These error codes are illustrative documentation conventions rather than verified production response codes.

## 10. Idempotency and Request Recovery

The application generates a unique identifier for each customer submission.

The identifier and submission payload are retained before the request is transmitted.

```mermaid
flowchart TD
    A["Generate Unique Identifier"] --> B["Persist Submission Payload"]
    B --> C["Submit Request"]
    C --> D{"Response Received?"}
    D -->|Yes| E["Process Response"]
    D -->|No| F["Preserve Pending Request"]
    F --> G["Retry Original Submission"]
    G --> H["Backend Duplicate Check"]
    H --> I{"Existing Request?"}
    I -->|Yes| J["Return Existing Result"]
    I -->|No| K["Process Valid Submission"]
    J --> E
    K --> E
```

This design reduces duplicate request creation during network interruptions and repeated submissions.

## 11. Data Validation Controls

| Validation Area | Purpose |
|---|---|
| Mandatory Fields | Ensure required information is present |
| Product Identifiers | Validate inventory references |
| Quantity | Reject invalid quantities |
| Stock Availability | Prevent requests exceeding available inventory |
| Pricing | Verify amounts using backend rules |
| Basket Components | Validate component-level requirements |
| Delivery Charges | Calculate applicable charges |
| Idempotency | Reduce duplicate submissions |
| Order Reconciliation | Maintain consistency between amounts |

## 12. Security Considerations

- HTTPS-based communication.
- Server-side input validation.
- Restricted staff operations.
- Request duplicate protection.
- Restricted Android WebView configuration.
- Protection of production configuration details.
- Customer privacy considerations.

Production endpoints, spreadsheet identifiers, staff access keys and credentials are intentionally excluded.

## 13. API Testing Strategy

| Test Scenario | Expected Behaviour |
|---|---|
| Valid product request | Return structured product information |
| Valid basket request | Return basket information |
| Valid checkout | Create customer request |
| Missing mandatory fields | Return validation failure |
| Invalid quantity | Reject request |
| Insufficient stock | Reject or hold processing |
| Repeated submission | Prevent duplicate request creation |
| Network interruption | Preserve pending submission |
| Duplicate approval | Prevent repeated order creation and stock deduction |

These scenarios describe the testing strategy, not a claim that every scenario has passed comprehensive production testing.

## 14. Current Limitations

- Google Apps Script execution quotas.
- Google Sheets concurrency limitations.
- Application-managed data integrity.
- No database-level ACID transaction guarantees.
- Further automated integration and load testing required.
- Centralized API monitoring remains a future enhancement.

## 15. Future Enhancements

- Versioned API endpoints.
- OpenAPI specification.
- Automated API contract testing.
- Centralized authentication and authorization.
- Rate limiting.
- Structured application monitoring.
- Cloud-native API deployment.

These are proposed enhancements and are not currently implemented capabilities.

## 16. Related Documentation

- [System Architecture](system-architecture.md)
- [Data Flow Diagram](data-flow-diagram.md)
- [Entity Relationship Diagram](entity-relationship-diagram.md)
- [High-Level Design](high-level-design.md)
- [Low-Level Design](low-level-design.md)

---

**Documentation Notice**

This document is a sanitized API integration case study.

All sample payloads, customer details, identifiers and response structures are illustrative. Proprietary implementation details and confidential production configurations are excluded.
