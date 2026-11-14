# KONGALI-POS — Database Architecture

## 1. Current Storage

The current development implementation uses a local JSON file:

```text
db.json
```

The backend reads and writes this file through its database helper functions.

## 2. Current Data Collections

The initial database structure contains:

| Collection | Purpose |
|---|---|
| operators | Operator profiles and development PIN values |
| merchantWallet | Merchant payment configuration |
| products | Product catalog and inventory |
| transactions | Recorded transactions |
| offlineQueue | Pending offline transactions |
| shifts | Shift closing reports |

## 3. Product Structure

Example:

```json
{
  "id": "P01",
  "name": "Example Product",
  "priceIDR": 750000,
  "stock": 25,
  "category": "Apparel"
}
```

## 4. Transaction Structure

The application records information including:

- Transaction ID
- Timestamp
- Operator
- Payment method
- Items
- Subtotal
- Tax
- Service amount
- Total amount
- Currency
- Transaction status

## 5. Storage Limitations

JSON storage is suitable for local development and demonstration.

It is not recommended for concurrent production financial transactions because it does not provide database-level transaction isolation, locking, or robust recovery.

## 6. Future PostgreSQL Schema

Recommended entities:

- users
- roles
- permissions
- stores
- terminals
- products
- product_categories
- inventory
- inventory_movements
- customers
- orders
- order_items
- payments
- payment_events
- shifts
- audit_logs

## 7. Data Integrity

Future database implementation should support:

- ACID transactions
- Foreign key constraints
- Unique transaction references
- Idempotency keys
- Database migrations
- Automated backups
- Recovery procedures

## 8. Migration Strategy

1. Review existing JSON structure.
2. Define relational schema.
3. Build migration scripts.
4. Validate imported records.
5. Reconcile record counts and financial totals.
6. Switch application storage.
7. Test recovery and backup procedures.
