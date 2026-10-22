# Getting Started

## Option 1: Docker (recommended)
Requirements: Docker Desktop (or Docker Engine with Compose).

From the project folder:

    cp .env.example .env        # Windows: copy .env.example .env
    docker compose up --build

| Service | URL |
| --- | --- |
| Web app | http://localhost:5173 |
| API docs (Swagger) | http://localhost:8000/docs |
| PostgreSQL | localhost:5432, database `sustainable_events` |

The backend waits for the database, runs `alembic upgrade head` (which also loads the baseline assumptions), and starts with auto-reload.

    docker compose down        # stop
    docker compose down -v     # stop and wipe the database

## Option 2: Run locally
Requirements: Python 3.11+, Node.js 18+ (20 LTS recommended), and a running PostgreSQL instance. The quickest way to get one:

    docker compose up db

**Backend** (run from the project root):

    python -m venv venv
    # Windows: venv\Scripts\activate      Linux/macOS: source venv/bin/activate
    pip install -r backend/requirements.txt
    alembic upgrade head
    python -m uvicorn backend.app.main:app --reload --port 8000

**Frontend:**

    cd frontend
    npm install
    npm run dev

Open http://localhost:5173.

## Configuration
Copy `.env.example` to `.env`.

| Variable | Purpose | Default |
| --- | --- | --- |
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://postgres:postgres@localhost:5432/sustainable_events` |
| `ALLOWED_ORIGINS` | Allowed browser origins (CORS) | `http://localhost:5173,http://127.0.0.1:5173` |
| `SECRET_KEY` | Application secret | change before any real deployment |
| `DEBUG`, `ENVIRONMENT` | Runtime mode | `True`, `development` |
| `VITE_API_BASE_URL` | API address used by the frontend | `http://localhost:8000/api/v1` |

## Your first plan
1. Open the web app and start a new event.
2. Fill in the seven steps in order. The Food and Waste steps show a live receipt as you type.
3. On the plans step, compare the three alternatives, pick one, and open the complete plan.
4. Use your browser's print function on the complete plan for a printable day sheet.

Problems? See [[FAQ and Troubleshooting]].