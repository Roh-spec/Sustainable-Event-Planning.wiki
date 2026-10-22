# Troubleshooting

## Common problems
| Problem | Fix |
| --- | --- |
| `ModuleNotFoundError: backend` | Run backend commands from the project root so `backend` is importable. |
| Port 5173 or 8000 is in use | Stop the other process, or change the port mapping in `docker-compose.yml`. |
| The database is in a bad state | `docker compose down -v`, then start again to recreate it. |
| The browser can't reach the API | Check `VITE_API_BASE_URL`, and that your frontend address is in `ALLOWED_ORIGINS`. |
| Blank page after a refresh on a deployed site | Add the single-page rewrite rule (see [[Deployment Guide]]). |
| Frontend tests fail after `npm install` | Run `npm ci` for a clean, lockfile-exact install. |