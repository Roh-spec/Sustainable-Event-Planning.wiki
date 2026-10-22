# Architecture

EcoPlan is a **modular monolith**: one FastAPI application with clearly separated layers.

```mermaid
flowchart TD
  UI[React wizard] -->|JSON over /api/v1| API[FastAPI routes]
  API --> SVC[Services]
  SVC --> ORCH[Orchestrator]
  ORCH --> ASM[Assumption engine]
  ORCH --> FOOD[Food module]
  ORCH --> WASTE[Waste module]
  ORCH --> COST[Cost engine]
  ORCH --> CON[Constraint engine]
  ORCH --> SCH[Scheduling module]
  SVC --> DB[(PostgreSQL)]
```

## Layers
| Layer | Folder | Responsibility |
| --- | --- | --- |
| API | `backend/app/api/` | HTTP routes, validation, status codes |
| Services | `backend/app/services/` | Fetch data, coordinate engines, persist results |
| Planning engines | `backend/app/planning/` | Pure calculations and rules |
| Models | `backend/app/models/` | SQLAlchemy tables |
| Schemas | `backend/app/schemas/` | Pydantic request and response shapes |

## Design rules
- **Calculators are pure.** They never touch the database, which keeps them deterministic and easy to test.
- **Services own data access.** They gather the event, budget, constraints and assumptions, then call the calculators.
- **Assumptions are resolved in one place.** The assumption engine applies the precedence rule and records the source of every value. See [[Assumptions and Provenance]].
- **Each domain module has a calculator and a rules engine.** The calculator produces numbers; the rules engine produces constraint checks and recommendations.

## Domain modules
Implemented: food, waste, scheduling. Scaffolded but not yet implemented: water, energy, materials, transport, venue, vendors, carbon. See [[Roadmap]].

## Frontend
React 18 with TypeScript, Vite and Tailwind. Pages are the wizard steps; shared components live in `frontend/src/components/common/`; page logic lives in custom hooks. Design details are in [[Frontend Design System]].

## Database
PostgreSQL with Alembic migrations in `database/migrations/versions/`. Tables: events, budgets, cost items, constraints, assumptions, plans. Migration `002` loads the baseline assumptions.