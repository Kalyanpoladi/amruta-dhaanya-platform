
<div align="center">

<img src="./project-banner.png" alt="Amruta Dhaanya Digital Commerce and Data Engineering Platform" width="100%"/>

# AMRUTA DHAANYA

### End-to-End Digital Commerce & Data Engineering Platform

*Connecting Local Growers with Households Through Technology*

![Android](https://img.shields.io/badge/Android-Kotlin-3DDC84)
![Jetpack Compose](https://img.shields.io/badge/Jetpack-Compose-4285F4)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E)
![Google Apps Script](https://img.shields.io/badge/Google-Apps%20Script-4285F4)
![Google Sheets](https://img.shields.io/badge/Data-Google%20Sheets-34A853)
![Status](https://img.shields.io/badge/Status-Live-success)

[Live Website](https://www.amrutadhaanya.com/)

**Mobile Engineering | Data Engineering | System Design | Business Automation**

</div>

---

## 📖 Project Overview

Amruta Dhaanya is a real-world digital commerce platform designed to connect local growers with households in Warangal, Hanamkonda and Kazipet, India.

The platform integrates a hybrid Android application, responsive web frontend, API-driven backend and structured data management system to support fresh produce discovery, inventory management, customer ordering and delivery operations.

This project demonstrates the practical application of software engineering, data engineering and business process automation.

## 🎯 Business Objectives

- Connect local growers directly with households.
- Digitize fresh produce inventory management.
- Simplify customer ordering and delivery workflows.
- Reduce manual operational effort.
- Improve data accuracy and inventory visibility.
- Provide a consistent mobile and web shopping experience.


## 📱 Application Showcase

Explore the Amruta Dhaanya Android application, from fresh produce discovery to customer request confirmation.

### Product Discovery & Shopping

<table>
  <tr>
    <th>Home Screen</th>
    <th>Fresh Products</th>
    <th>Fresh Baskets</th>
  </tr>
  <tr>
    <td><img src="./screenshots/home.png" width="250" alt="Home Screen"/></td>
    <td><img src="./screenshots/products.png" width="250" alt="Product Catalogue"/></td>
    <td><img src="./screenshots/baskets.png" width="250" alt="Fresh Baskets"/></td>
  </tr>
  <tr>
    <td>Native application navigation</td>
    <td>Live product availability</td>
    <td>Curated fresh produce baskets</td>
  </tr>
</table>

### Checkout & Order Processing

<table>
  <tr>
    <th>Shopping Cart</th>
    <th>Checkout</th>
    <th>Request Confirmation</th>
  </tr>
  <tr>
    <td><img src="./screenshots/cart.png" width="250" alt="Shopping Cart"/></td>
    <td><img src="./screenshots/checkout.png" width="250" alt="Checkout"/></td>
    <td><img src="./screenshots/confirmation.png" width="250" alt="Request Confirmation"/></td>
  </tr>
  <tr>
    <td>Quantity and pricing management</td>
    <td>Delivery and location integration</td>
    <td>Request confirmation and PDF receipt</td>
  </tr>
</table>

> Actual application screenshots demonstrating the end-to-end customer shopping experience.


## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Android Application] --> B[API Integration]
    C[Web Application] --> B
    B --> D[Google Apps Script Backend]
    D --> E[Data Validation]
    E --> F[Business Logic]
    F --> G[Google Sheets Data Layer]
    G --> H[Inventory Management]
    G --> I[Customer Requests]
    G --> J[Order Management]
    G --> K[Approval Audit Logs]
    I --> L[Order Confirmation]
    L --> M[PDF Receipt]
    J --> N[Order Fulfilment]
```

## ⚙️ Technology Stack

| Layer | Technologies |
|---|---|
| Mobile Development | Kotlin, Jetpack Compose, Android SDK |
| Web Frontend | HTML5, CSS3, JavaScript |
| Backend | Google Apps Script |
| Data Storage | Google Sheets |
| API Integration | HTTP, JSON |
| Location Services | Android GPS, Google Maps |
| Document Generation | Android PdfDocument, jsPDF |
| Web Deployment | IONOS |
| Mobile Deployment | Signed APK and Android App Bundle |

## 📊 Data Engineering & Automation

### Data Ingestion

- API-based customer request ingestion.
- Structured inventory data retrieval.
- Mobile and web application integration.
- JSON-based data exchange.

### Data Processing

- Product and basket quantity validation.
- Unit conversion and normalization.
- Dynamic pricing calculations.
- Delivery charge calculations.
- Inventory availability checks.

### Data Quality

- Mandatory field validation.
- Duplicate request prevention.
- Stock availability verification.
- Order amount reconciliation.
- Request and order relationship validation.

### Workflow Automation

- Customer request processing.
- Approval-based order generation.
- Automated inventory deduction.
- Order status management.
- Approval audit logging.

## 🗄️ Data Model

The platform maintains structured datasets for:

| Dataset | Purpose |
|---|---|
| Inventory | Product availability, quantities and pricing |
| Basket Plans | Curated basket configurations |
| Customer Requests | Incoming customer transactions |
| Customer Request Items | Requested products and baskets |
| Customer Orders | Confirmed customer orders |
| Customer Order Items | Individual order line items |
| Approval Logs | Processing history and audit records |

## 🔐 Reliability & Security

- HTTPS-based communication.
- Request idempotency protection.
- Duplicate order prevention.
- Backend input validation.
- Approval workflow locking.
- Pending checkout recovery mechanisms.
- Restricted Android WebView configuration.
- Signed Android release builds.
- Customer privacy and data protection considerations.

## 🚀 Key Application Features

- Fresh produce catalogue.
- Curated fresh baskets.
- Dynamic product quantity selection.
- Shared shopping cart.
- GPS-assisted delivery location.
- Automated delivery charge calculation.
- Cash on delivery.
- Customer request confirmation.
- Downloadable and shareable PDF receipts.

## 👨‍💻 My Engineering Contributions

- End-to-end platform design and development.
- Android application implementation.
- Frontend development and integration.
- Backend API development.
- Structured data modelling.
- Inventory and order processing automation.
- Data validation and reliability improvements.
- Production deployment and application testing.
- Business workflow design.

## 📈 Project Status

| Component | Status |
|---|---|
| Website | Live |
| Production Backend | Operational |
| Android Application | Direct APK distribution |
| Google Play Store | Publication preparation in progress |
| Technical Documentation | In progress |

## 🌐 Live Platform

**Website:** https://www.amrutadhaanya.com/

**Service Region:** Warangal and Hanamkonda, Telangana, India.

## 🔒 Source Code & Privacy Notice

This repository is a professional engineering case study showcasing the architecture, application visuals, technical implementation approach and business workflows of Amruta Dhaanya.

Proprietary production source code, credentials, customer information and confidential business configurations are maintained privately.

---

<div align="center">

### AMRUTA DHAANYA

**Built to solve real-world business problems through technology.**

*Harvested by the Sun, Blessed by the Moon.*

</div>
