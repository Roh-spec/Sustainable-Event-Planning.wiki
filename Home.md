# EcoPlan: Sustainable Event Planning Assistant

Plan a college event that wastes less, costs what you can afford, and shows its working.

EcoPlan walks an organiser through seven steps, from event details to a printable run-of-show. It estimates food surplus and single-use waste, compares three plan alternatives, and explains every number it produces. It is built entirely from open-source tools.

## The idea in four lines
- **Physical units, never invented scores.** You see servings, kilograms, item counts and rupees. There is no "87/100 eco score".
- **Nothing is silently invented.** Every value carries its source, and missing values are shown as missing.
- **Honest trade-offs.** Three plan alternatives show what you gain and what you pay.
- **Deterministic core.** No external AI service is needed to plan an event.

## The seven steps
1. Event setup
2. Budget
3. Preferences and constraints
4. Food planning
5. Waste planning
6. Plan alternatives and comparison
7. Complete plan (timetable, checklist, resources, budget ledger, printable day sheet)

## Where to go next
| I want to... | Read |
| --- | --- |
| Run it on my machine | [[Getting Started]] |
| Put it online for free | [[Deployment Guide]] |
| Understand the design | [[Architecture]] |
| See how results are calculated | [[How the Numbers Work]] |
| Know where each value comes from | [[Assumptions and Provenance]] |
| Call the API | [[API Reference]] |
| Work on the interface | [[Frontend Design System]] |
| Run tests and checks | [[Testing and CI]] |
| Contribute | [[Contributing]] |
| See what's built and planned | [[Roadmap]] and [[Known Issues]] |
| Fix a problem | [[FAQ and Troubleshooting]] |

## Status at a glance
Implemented: events, budget, constraints, assumption engine, food planning, waste planning, cost engine, constraint engine, plan alternatives, complete plan, 7-step wizard.
Planned: water, energy, materials, transport, venue, vendors, carbon, exports, authentication, saved plans. See [[Roadmap]].