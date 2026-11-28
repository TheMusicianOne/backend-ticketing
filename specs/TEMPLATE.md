# <Feature name>

**Status:** Draft | Implemented | Deprecated
**Packages:** `<package>/`
**Decision notes:** <links, if any>

## Purpose

One paragraph: what problem this solves, for whom.

## Endpoints

| Method and path | Access | Success | Errors |
|---|---|---|---|
| `POST /example` | Customer | `201` + `ExampleResponse` | `400` invalid, `404` unknown X, `409` conflict |

### Request and response shapes

```json
{ "field": "value" }
```

## Business rules

1. Numbered, testable statements. "A customer may hold at most 6 seats per event."
2. ...

## States (if the feature has a lifecycle)

```text
STATE_A ──event──▶ STATE_B
```

## Edge cases

| Situation | Expected behaviour |
|---|---|
| Two requests at the same moment | ... |
| The external service is down | ... |

## Data

Tables, columns and constraints this feature owns or changes. New migrations needed.

## Acceptance criteria

- [ ] Given ..., when ..., then ...
- [ ] ...

## Tests

Where each criterion is tested.

## Out of scope

What this feature deliberately doesn't do.
