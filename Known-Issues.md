# Known Issues

As of October 2026.

| Issue | Detail |
| --- | --- |
| No authentication | Anyone who can reach the API can list events. |
| Plans are not saved on the server | Wizard progress is kept in the browser's memory, so a refresh can lose it. |
| Only Food and Waste engines exist | Other modules are planned. |
| Docker setup is for development | Auto-reload, default database credentials, exposed database port. |
| Compose first start untested | The database seed folder is mounted into Postgres start-up while migration 002 also seeds the data; check `docker compose down -v && docker compose up --build`. |
| Baseline assumptions are estimates | Replace with your own quotes and measurements. |
| Trade-off chart fallbacks | A review found the plan trade-off chart could show fixed fallback percentages when data was missing; a fix is planned (see the project's UI round 2 notes). |