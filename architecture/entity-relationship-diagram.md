
# Amruta Dhaanya — Entity Relationship Diagram

## 1. Data Model Overview

The Amruta Dhaanya platform uses a structured operational data model to manage product inventory, basket configurations, customer requests, confirmed orders and approval audit records.

The data model supports traceability throughout the customer request and order fulfilment lifecycle.

## 2. Entity Relationship Diagram

```mermaid
erDiagram

    INVENTORY ||--o{ BASKET_COMPONENTS : contains
    BASKET_PLANS ||--o{ BASKET_COMPONENTS : defines

    CUSTOMER_REQUESTS ||--|{ REQUEST_ITEMS : contains
    CUSTOMER_REQUESTS ||--o| CUSTOMER_ORDERS : generates

    CUSTOMER_ORDERS ||--|{ ORDER_ITEMS : contains
    REQUEST_ITEMS ||--o| ORDER_ITEMS : converts_to

    INVENTORY o|--o{ REQUEST_ITEMS : references
    BASKET_PLANS o|--o{ REQUEST_ITEMS : references

    CUSTOMER_REQUESTS ||--o{ APPROVAL_LOGS : tracks

    INVENTORY {
        string inventory_id PK
        string item_name
        string category
        string unit
        decimal total_quantity
        decimal available_quantity
        decimal price
        string status
    }

    BASKET_PLANS {
        string basket_id PK
        string basket_name
        decimal basket_price
        string status
    }

    BASKET_COMPONENTS {
        string basket_id FK
        string inventory_id FK
        decimal quantity
        string unit
    }

    CUSTOMER_REQUESTS {
        string request_id PK
        string customer_name
        string mobile_number
        string delivery_address
        datetime request_date
        decimal order_amount
        decimal delivery_charge
        decimal final_amount
        string request_status
    }

    REQUEST_ITEMS {
        string request_item_id PK
        string request_id FK
        string item_reference
        string item_type
        decimal requested_quantity
        decimal unit_price
        decimal total_amount
        string status
    }

    CUSTOMER_ORDERS {
        string order_id PK
        string request_id FK
        datetime order_date
        decimal order_amount
        decimal delivery_charge
        decimal final_amount
        string order_status
        string payment_status
    }

    ORDER_ITEMS {
        string order_item_id PK
        string order_id FK
        string request_item_id FK
        string item_name
        decimal quantity
        decimal unit_price
        decimal total_amount
        string status
    }

    APPROVAL_LOGS {
        string request_id FK
        string processing_status
        datetime processing_timestamp
        string processing_details
    }
```

## 3. Entity Descriptions

| Entity | Business Purpose |
|---|---|
| Inventory | Maintains product availability, pricing and stock quantities |
| Basket Plans | Defines curated fresh produce baskets |
| Basket Components | Maps baskets to individual inventory products |
| Customer Requests | Captures incoming customer requests |
| Request Items | Stores requested products and baskets |
| Customer Orders | Maintains approved customer orders |
| Order Items | Stores confirmed order line items |
| Approval Logs | Records approval processing and audit information |

## 4. Relationship Design

| Relationship | Cardinality |
|---|---|
| Customer Request to Request Items | One-to-Many |
| Customer Request to Customer Order | One-to-Zero-or-One |
| Customer Order to Order Items | One-to-Many |
| Request Item to Order Item | One-to-Zero-or-One |
| Basket Plan to Basket Components | One-to-Many |
| Inventory to Basket Components | One-to-Many |
| Customer Request to Approval Logs | One-to-Many |

## 5. Data Integrity Controls

- Unique identifiers for requests, orders and line items.
- Logical primary and foreign key relationships.
- Duplicate order prevention.
- Inventory availability validation.
- Quantity and price validation.
- Order amount reconciliation.
- Request-to-order traceability.
- Approval processing audit records.

## 6. Data Modelling Principles

The operational data model separates master data, transactional data and audit information.

### Master Data

- Product inventory
- Basket plans
- Basket components

### Transactional Data

- Customer requests
- Customer request items
- Customer orders
- Customer order items

### Audit Data

- Approval processing logs
- Processing status
- Inventory deduction details

## 7. Design Considerations

Google Sheets currently serves as the operational data storage layer.

Primary and foreign key relationships are logical relationships maintained through application-level validation rather than database-enforced constraints.

A future migration to a relational database could introduce:

- Database-enforced primary keys
- Foreign key constraints
- Unique constraints
- Database transactions
- Indexing and query optimization
- Improved concurrency management

## 8. Documentation Scope

This ERD represents a simplified logical data model of the Amruta Dhaanya platform.

Entity and attribute names are standardized for documentation purposes and may differ from physical spreadsheet column names.

No actual customer records, production credentials or confidential business information are included.
