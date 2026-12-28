# ledger

The service stores the invoices of each customer in a separate schema.

## Exports

`GET /exports/{id}` returns the invoices of one customer as CSV. A customer can request ten
exports per hour.

[docs/glossary.md](docs/glossary.md) defines the project terms.
