
# Amruta Dhaanya — Data Flow Diagram

## 1. Overview

The Amruta Dhaanya platform processes operational data from customer interactions, product inventory, basket configurations and business workflows.

The data flow architecture supports API-based ingestion, validation, transformation, structured storage and operational consumption.

## 2. End-to-End Data Flow

```mermaid
flowchart TD

    subgraph SOURCES["1. Data Sources"]
        A["Android Application"]
        B["Web Application"]
        C["Product Inventory"]
        D["Basket Configurations"]
    end

    subgraph INGESTION["2. Data Ingestion"]
        E["HTTP API Requests"]
        F["Google Apps Script"]
        G["Request Parsing"]
    end

    subgraph VALIDATION["3. Data Validation"]
        H["Mandatory Field Validation"]
        I["Inventory Availability Check"]
        J["Duplicate Request Check"]
        K["Quantity and Price Validation"]
    end

    subgraph PROCESSING["4. Data Transformation"]
        L["Unit Normalization"]
        M["Basket Component Processing"]
        N["Pricing Calculation"]
        O["Delivery Charge Calculation"]
    end

    subgraph STORAGE["5. Structured Data Storage"]
        P[("Customer Requests")]
        Q[("Customer Request Items")]
        R[("Customer Orders")]
        S[("Customer Order Items")]
        T[("Inventory")]
        U[("Approval Audit Logs")]
    end

    subgraph CONSUMPTION["6. Data Consumption"]
        V["Staff Approval"]
        W["Customer Confirmation"]
        X["PDF Receipt Generation"]
        Y["Inventory Updates"]
        Z["Order Fulfilment"]
    end

    A --> E
    B --> E
    E --> F
    F --> G

    G --> H
    H --> I
    C --> I
    I --> J
    J --> K

    K --> L
    L --> M
    D --> M
    M --> N
    N --> O

    O --> P
    O --> Q

    P --> W
    W --> X

    P --> V
    Q --> V
    V --> R
    V --> S
    V --> U
    V --> Y
    Y --> T
    R --> Z

    classDef source fill:#214D32,color:#ffffff,stroke:#D5B878
    classDef ingestion fill:#E8EFDF,color:#214D32,stroke:#214D32
    classDef validation fill:#DCEAF7,color:#173D59,stroke:#5289B5
    classDef processing fill:#FFF3D6,color:#51401C,stroke:#D5B878
    classDef storage fill:#DCEBDD,color:#214D32,stroke:#214D32
    classDef consumption fill:#173D29,color:#ffffff,stroke:#D5B878

    class A,B,C,D source
    class E,F,G ingestion
    class H,I,J,K validation
    class L,M,N,O processing
    class P,Q,R,S,T,U storage
    class V,W,X,Y,Z consumption
```

## 3. Data Processing Stages

| Stage | Description |
|---|---|
| Data Sources | Customer applications, inventory and basket configurations |
| Data Ingestion | API-based request collection and parsing |
| Data Validation | Mandatory fields, inventory, pricing and duplicate checks |
| Data Transformation | Quantity normalization, basket processing and pricing calculations |
| Data Storage | Structured operational datasets in Google Sheets |
| Data Consumption | Customer confirmation, order approval and fulfilment |

## 4. Data Quality Controls

- Mandatory field validation.
- Product availability verification.
- Positive quantity validation.
- Server-side pricing validation.
- Duplicate request prevention.
- Order amount reconciliation.
- Inventory sufficiency checks.
- Request and order relationship validation.

## 5. Data Transformation Rules

| Transformation | Business Purpose |
|---|---|
| Unit normalization | Maintain consistent inventory quantities |
| Basket component processing | Determine individual product requirements |
| Price calculation | Calculate product and basket amounts |
| Delivery calculation | Determine applicable delivery charges |
| Order amount reconciliation | Maintain consistency between line items and totals |
| Stock deduction | Update available inventory after approval |

## 6. Data Reliability

The platform implements reliability controls including:

- Request idempotency.
- Duplicate order prevention.
- Approval workflow locking.
- Processing audit logs.
- Pending request recovery.
- Inventory validation before approval.

## 7. Data Engineering Concepts Demonstrated

- API-based data ingestion.
- Structured data modelling.
- Data validation and cleansing.
- Business-rule transformations.
- Operational data processing.
- Data consistency and integrity.
- Workflow automation.
- Auditability and recovery.

## 8. Future Enhancements

Potential architectural improvements include:

- Dedicated relational database.
- Cloud-based analytical data warehouse.
- Automated data pipelines.
- Incremental data processing.
- Business intelligence dashboards.
- Centralized monitoring and alerting.

These enhancements are future possibilities and are not represented as currently implemented features.

## 9. Documentation Scope

This document represents a conceptual operational data flow. Confidential configurations, production credentials and customer information are excluded.
