# Data: schema changes, migrations and queries

Load when a change touches a database schema, stored fields, a migration, an index or a data pipeline.

## Migrations
- Every migration has an up and a down step; test both on an empty store and on seeded data, and check the schema after down matches the start.
- Never edit a migration that has already run anywhere; write a new one.
- Backwards-compatible in steps: add → code moves over → copy data → stop using the old field → remove it, across separate releases. No rename or drop in one step while old code still runs.
- Large tables: avoid long locks; build indexes in the least blocking way the database offers; copy data in batches.
- A migration that can lose data is marked **owner decision** in the report and never run outside a local or test store by an agent.
- Persisted identifiers stay unchanged unless the brief asks for a migration (`working-agreement`).

## Integrity and queries
- Constraints (not null, unique, foreign keys, checks) where the business rule requires them, enforced in the store, not only in code.
- Parameterized queries only; no `SELECT *` in production code; indexes on filter and join columns; pagination for large results; check the query plan of the main queries.
- Timestamps in UTC with time zone.

## Personal data
- Mark new fields that hold personal data in `core-api.md`, with retention, encryption and who can read them; keep the profile's privacy files in sync.

## Pipelines
- Idempotent and re-runnable; bad records go to a separate place with the reason, never dropped silently.
