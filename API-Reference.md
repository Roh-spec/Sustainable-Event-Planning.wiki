# API Reference

Interactive documentation is always available at `/docs` (Swagger) on the running backend. This page is a map; request and response shapes are in Swagger.

Base path: `/api/v1`

## Health
| Method | Path |
| --- | --- |
| GET | `/health` and `/api/v1/health` |

## Events
| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/v1/events` | Create an event |
| GET | `/api/v1/events` | List events |
| GET | `/api/v1/events/{event_id}` | Get one event |

## Assumptions
| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v1/assumptions` | List assumptions |
| POST | `/api/v1/assumptions` | Create an assumption |
| GET | `/api/v1/assumptions/resolve` | Resolve a parameter with its source |
| GET | `/api/v1/assumptions/{assumption_id}` | Read one |
| PUT / PATCH | `/api/v1/assumptions/{assumption_id}` | Replace / update |
| DELETE | `/api/v1/assumptions/{assumption_id}` | Delete |

## Planning
| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/v1/planning/generate` | Generate the plan alternatives |
| POST | `/api/v1/planning/food` | Food estimate |
| POST | `/api/v1/planning/waste` | Waste estimate |
| POST | `/api/v1/planning/complete-plan` | Full run-of-show plan |

## Notes
- There is no authentication yet. See [[Known Issues]].
- Validation errors return HTTP 422 with details per field.
- The `plans`, `budget` and other scaffolded route files exist but are not implemented.