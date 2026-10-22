# Contributing

## Ground rules
1. Show real units. Never invent, default or score a value the engine didn't produce.
2. Keep calculators pure (no database access); put data access in services.
3. Add or update tests with every behaviour change.

## Before you open a pull request
    pytest tests -q
    cd frontend
    npx tsc --noEmit && npm test && npm run check:contrast && npm run build

## Frontend conventions
- TypeScript strict, no `any`.
- Use palette tokens, never hex colours in components.
- Animate only `transform` and `opacity`; respect reduced motion.
- Keep components small (about 300 lines at most).
- Glass is for floating layers only.

## Adding a planning module
1. Pure calculator and rules engine in `backend/app/planning/modules/<name>/`.
2. Service, schema and route; register the route in `backend/app/main.py`.
3. Baseline assumptions through a new Alembic migration, each with a source note. Mark values `ASSUMED` unless you can cite a source.
4. Tests, a section in `docs/modules.md`, and a wizard step or section.

## Reporting a problem
Open an issue with what you did, what you expected, what happened, and your browser or Python/Node versions.