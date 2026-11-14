# KONGALI-POS — System Architecture

## 1. Architecture Overview

KONGALI-POS currently uses a web-based frontend connected to a Node.js and Express backend.

The backend exposes REST endpoints for operator authentication, product data, invoice generation, transaction authorization, shift closing, and offline synchronization.

## 2. Logical Architecture

```mermaid
flowchart TD
    A[Cashier / Operator] --> B[POS Web Terminal]
    B --> C[HTML CSS JavaScript]
    C --> D[Express.js REST API]
    D --> E[Operator Authentication]
    D --> F[Product Catalog]
    D --> G[Transaction Processing]
    D --> H[Shift Management]
    G --> I[Card Workflow]
    G --> J[QRIS Workflow]
    G --> K[TRC20 USDT Workflow]
    G --> L[Offline Queue]
    D --> M[JSON Development Database]
    L --> N[Transaction Synchronization]
```

## 3. Frontend

The frontend provides:

- Operator login interface
- Product catalog
- Shopping cart
- Currency selector
- Payment method selector
- Transaction confirmation
- Receipt display
- Shift management controls

## 4. Backend

The Express backend is responsible for:

- API routing
- Input processing
- Product lookup
- Stock validation
- Transaction calculations
- Transaction recording
- Offline queue handling

## 5. Storage

The current implementation uses `db.json` for local development persistence.

A production architecture should migrate to a transactional database such as PostgreSQL.

## 6. Future Architecture

Recommended future components:

- PostgreSQL
- Redis for caching and queues where appropriate
- Authentication middleware
- Role-based access control
- Payment provider adapters
- Webhook processing
- Audit logging
- Centralized monitoring

## 7. Design Principles

- Separation of concerns
- Secure API boundaries
- Consistent transaction states
- Idempotent payment processing
- Observable application behavior
- Scalable infrastructure
