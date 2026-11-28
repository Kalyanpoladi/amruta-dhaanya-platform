
# Amruta Dhaanya — System Architecture

## 1. Architecture Overview

Amruta Dhaanya follows a layered architecture integrating mobile and web applications, API-driven business logic, structured data storage and automated operational workflows.

## 2. High-Level System Architecture

```mermaid
flowchart TD

    subgraph CLIENT["Presentation Layer"]
        A["Android Application<br/>Kotlin · Jetpack Compose · WebView"]
        B["Web Application<br/>HTML · CSS · JavaScript"]
    end

    subgraph API["Integration Layer"]
        C["HTTPS API Requests"]
        D["JSON Responses"]
    end

    subgraph BACKEND["Application and Processing Layer"]
        E["Google Apps Script"]
        F["Request Validation"]
        G["Pricing and Delivery Engine"]
        H["Inventory Validation"]
        I["Duplicate Request Protection"]
        J["Order Approval and Processing"]
    end

    subgraph DATA["Structured Data Layer"]
        K[("Product Inventory")]
        L[("Basket Plans")]
        M[("Customer Requests")]
        N[("Request Items")]
        O[("Customer Orders")]
        P[("Order Items")]
        Q[("Approval Audit Logs")]
    end

    subgraph OPERATIONS["Business Operations"]
        R["Staff Approval"]
        S["Inventory Deduction"]
        T["Order Fulfilment"]
    end

    A --> C
    B --> C
    C --> E
    E --> D
    D --> A
    D --> B

    E --> F
    E --> G
    E --> H
    E --> I

    F --> M
    F --> N
    G --> M
    H --> K
    H --> L
    I --> M

    M --> R
    R --> J

    J --> O
    J --> P
    J --> Q
    J --> S
    S --> K
    O --> T

    classDef client fill:#214D32,color:#ffffff,stroke:#D5B878
    classDef api fill:#E8EFDF,color:#214D32,stroke:#214D32
    classDef backend fill:#FFF3D6,color:#51401C,stroke:#D5B878
    classDef data fill:#DCEBDD,color:#214D32,stroke:#214D32
    classDef operations fill:#173D29,color:#ffffff,stroke:#D5B878

    class A,B client
    class C,D api
    class E,F,G,H,I,J backend
    class K,L,M,N,O,P,Q data
    class R,S,T operations
```

## 3. Architecture Layers

| Layer | Responsibility | Technology |
|---|---|---|
| Presentation | Customer interaction and shopping | Kotlin, Jetpack Compose, HTML, CSS, JavaScript |
| Integration | Client-server communication | HTTPS, JSON |
| Processing | Validation and business rules | Google Apps Script |
| Data Storage | Structured operational datasets | Google Sheets |
| Operations | Approval, stock deduction and fulfilment | Automated workflows and staff operations |

## 4. Architectural Principles

- Separation of presentation, processing and storage.
- Centralized backend business logic.
- Server-side data validation.
- Consistent inventory management.
- Request idempotency and duplicate prevention.
- Approval-based order processing.
- Audit logging and recovery support.
- Secure HTTPS communication.

## 5. Design Considerations

The current architecture is designed for local commerce operations using a lightweight and cost-effective technology stack.

Google Sheets acts as the structured operational data store. Future scaling may require migration to a dedicated transactional database and independently deployed backend services.

## 6. Documentation Scope

This diagram represents the conceptual architecture of the existing platform. Production credentials, private endpoints, customer information and confidential configurations are intentionally excluded.
