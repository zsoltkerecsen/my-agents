# Core API contract

The single source of truth for the data model, write contracts and pure-function signatures. Change this file first, then the server rules or backend, then the UI, then the tests (see the `contract-first` skill).

## Data model
### <collection / table / entity>
| Field | Type | Limits | Written by | Readable by |
|---|---|---|---|---|

## Write contracts (enforced by <rules / backend>)
### <operation name>
- Who: 
- Shape: <batch or request body, every key>
- Server checks: 
- Errors: 

## Pure logic (<lib path>)
### <module>
- `functionName(input) -> output`: behaviour, edge cases.

## Read paths
- <Each query or listener the client uses, with its limit>

## Changelog
| Version | Section | Change |
|---|---|---|
