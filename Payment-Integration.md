# KONGALI-POS — Payment Integration

## 1. Overview

KONGALI-POS is designed with modular payment workflows.

The current application includes development workflows for:

- Card EDC
- QRIS
- TRON TRC20 USDT

These are development implementations and are not confirmed live payment integrations.

## 2. Card EDC

The current card workflow accepts card-related input and creates a local transaction record.

A production EDC integration requires:

- Acquiring bank or payment processor
- Approved terminal or integration credentials
- Secure card-data handling
- Provider authorization response
- Settlement and reconciliation

KONGALI-POS must not generate its own approval code and represent it as an actual bank authorization.

## 3. QRIS

The current application generates a QRIS-like development payload.

A production QRIS implementation requires an authorized payment service provider and valid dynamic QRIS generation.

Required components:

- Merchant onboarding
- Official merchant identifier
- Provider API credentials
- Valid EMVCo-compliant QR generation
- Payment notification webhook
- Signature verification
- Settlement reconciliation

A generated string is not proof that a QRIS payment is valid or paid.

## 4. TRON TRC20 USDT

The current application includes a development workflow for USDT invoice calculations and transaction hash input.

Production verification requires:

- Official TRON network configuration
- Correct token contract address
- Transaction receipt verification
- Successful transaction status
- Recipient wallet verification
- Token transfer event verification
- Amount verification
- Confirmation policy
- Duplicate transaction prevention

A manually entered transaction hash must never be accepted as sufficient proof of settlement.

## 5. Payment Lifecycle

```mermaid
flowchart TD
    A[Create Order] --> B[Calculate Amount]
    B --> C[Select Payment Method]
    C --> D[Create Provider Payment Request]
    D --> E[Customer Payment]
    E --> F[Receive Provider Notification]
    F --> G[Verify Signature and Payment]
    G --> H{Payment Valid?}
    H -->|Yes| I[Mark Paid]
    H -->|No| J[Keep Pending or Rejected]
    I --> K[Reconciliation]
```

## 6. Transaction States

Recommended states:

- CREATED
- PENDING
- AUTHORIZED
- SETTLED
- FAILED
- CANCELLED
- REFUNDED
- RECONCILIATION_REQUIRED

## 7. Security Requirements

- Never store raw card security codes.
- Do not expose payment credentials in frontend code.
- Validate all provider callbacks.
- Verify transaction amount and merchant identity.
- Implement idempotency.
- Maintain immutable payment event records.
- Reconcile provider settlement reports.

## 8. Production Principle

Only trusted acquiring systems, payment gateways, or independently verified blockchain records may establish the corresponding payment status.
