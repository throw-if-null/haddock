# ledger

The service holds the invoices of each tenant in a separate schema.

## Exports

`GET /exports/{id}` returns the invoices of one tenant as CSV. The service holds a finished
export for seven days.

[docs/glossary.md](docs/glossary.md) defines the project terms.
