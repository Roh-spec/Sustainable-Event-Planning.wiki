# Deployment Guide

A free demo setup (checked October 2026; free tiers change, so confirm each provider's pricing page first):

| Part | Service | Free limits to know |
| --- | --- | --- |
| Frontend | Vercel Hobby | Personal, non-commercial use only |
| Backend | Render free web service | Sleeps after 15 idle minutes; about a minute to wake |
| Database | Neon Free | 0.5 GB, scales to zero when idle |

Avoid Render's free Postgres for anything lasting (it expires after 30 days), and note Fly.io has no free tier for new accounts.

## Steps
1. **Neon:** create a project and copy its connection string (use the direct, non-pooled one for migrations).
2. **Render (backend):** create a Web Service from the repo with the **Python runtime**, root at the repository root.
   - Build: `pip install -r backend/requirements.txt`
   - Start: `alembic upgrade head && uvicorn backend.app.main:app --host 0.0.0.0 --port $PORT`
   - Variables: `DATABASE_URL`, `SECRET_KEY` (long random), `DEBUG=False`, `ENVIRONMENT=production`, `ALLOWED_ORIGINS`
3. **Vercel (frontend):** root directory `frontend`, build `npm run build`, output `dist`, variable `VITE_API_BASE_URL=https://<backend>.onrender.com/api/v1`. Add `frontend/vercel.json`:

       { "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }

4. Put the Vercel address into the backend's `ALLOWED_ORIGINS` and redeploy. The frontend variable is baked in at build time, so redeploy it after any change.

## Cautions
- Do not deploy `backend/Dockerfile` as it is: it waits for a host named `db`, uses auto-reload and a fixed port.
- There is no authentication, so treat a public demo as public and never enter real data.
- The first request after idle is slow (backend and database both wake up).