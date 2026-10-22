# Testing and CI

## Run everything locally
    # Backend (no database needed)
    pytest tests -q

    # Frontend
    cd frontend
    npm test
    npx tsc --noEmit
    npm run check:contrast
    npm run build

At the time of writing: 123 backend tests and 104 frontend tests pass.

## Notes
- Backend tests use an in-memory SQLite database, so they don't prove the Postgres migrations work. A CI job should also run `alembic upgrade head` against a real PostgreSQL service.
- The frontend build also type-checks the project.

## Continuous integration
GitHub Actions is free for public repositories using standard runners. The planned workflow runs three jobs:

| Job | Checks |
| --- | --- |
| Backend | tests, migrations on PostgreSQL, health check |
| Frontend | types, tests, contrast, build, bundle size |
| Compose smoke | the Docker stack starts and answers |