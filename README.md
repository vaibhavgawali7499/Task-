<<<<<<< HEAD
# Task Tracker

A full-stack task-tracker web application built with **React (TypeScript + Vite)**, **FastAPI (Python)**, and **PostgreSQL** as a separate database server.

## Architecture & Database Schema

- **Frontend (`frontend/`)**: React 18 + TypeScript + Vite. In Docker, built into static assets served by Nginx with `/api/*` proxied to the FastAPI backend.
- **Backend (`backend/`)**: FastAPI + SQLAlchemy 2.0 + PyJWT + bcrypt.
- **Database (`db`)**: Separate PostgreSQL 16 server storing three linked tables:
  - `users`: `id`, `email` (unique), `name`, `hashed_password`, `created_at`
  - `task_lists`: `id`, `name`, `user_id` (`FK -> users.id`, cascade delete), `created_at`
  - `tasks`: `id`, `title`, `is_done`, `priority` (`low` | `medium` | `high`), `due_date`, `list_id` (`FK -> task_lists.id`, cascade delete), `user_id` (`FK -> users.id`, cascade delete), `created_at`, `updated_at`

## Features

### Core Features
- **Authentication**: Sign up and log in with email and password (bcrypt-hashed passwords, JWT bearer authentication). Users only see and manage their own lists and tasks.
- **Task Lists**: Create custom lists (e.g., Work, Personal) and delete lists. Default `Personal` and `Work` lists are created on signup.
- **Tasks**: Add tasks to a list, view tasks grouped by list (`All Lists`) or filtered by a specific list, toggle done / not done, and delete tasks.

### Bonus Features
- **Edit tasks**: Inline edit of task title, priority, and due date.
- **Status filters**: View `All`, `Active`, or `Completed` tasks.
- **Search**: Case-insensitive title search (`q` query parameter).
- **Due dates & priority**: Assign `Low`, `Medium`, or `High` priority and optional due dates; sort by `Created`, `Due Date`, or `Priority` (ascending or descending).
- **Pagination**: Server-side pagination (`page`, `page_size`) with page controls and selectable page size.
- **One-command setup**: `docker-compose.yml` launches PostgreSQL, FastAPI, and React/Nginx together.
- **Automated backend tests**: `pytest` suite covering auth, user isolation, CRUD, filtering, search, sorting, and pagination.

## One-Command Setup (Docker Compose)

Make sure Docker and Docker Compose are installed, then run from the project root:

```bash
docker compose up --build
```

- **Frontend**: http://localhost:3000
- **Backend API & Swagger docs**: http://localhost:8000/docs
- **PostgreSQL**: `localhost:5432` (`postgres` / `postgres`, database `tasktracker`)

To stop and remove containers:

```bash
docker compose down
```

## Manual Local Setup

### 1. Start PostgreSQL
Run a PostgreSQL instance and create a database named `tasktracker` (or set `DATABASE_URL` in `backend/.env`).

### 2. Run the Backend
```bash
cd backend
python -m venv .venv
# On Windows PowerShell: .\.venv\Scripts\Activate.ps1
# On macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env   # or cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

### 3. Run the Frontend
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173 (Vite proxies `/api` requests to `http://localhost:8000`).

## Running Backend Tests

```bash
cd backend
python -m pytest -v
```

By default, tests run against an isolated in-memory SQLite database with foreign keys enabled (`PRAGMA foreign_keys=ON`). To run tests against a dedicated PostgreSQL test database, set `TEST_DATABASE_URL`:

```bash
TEST_DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/tasktracker_test python -m pytest -v
```

## Deployment

- **Live URL**: *Not yet deployed — deploy the three services (`db`, `backend`, `frontend`) and add your live link here.*
- Recommended hosting:
  1. Provision a managed **PostgreSQL** database (e.g., Render, Railway, Neon, or Supabase).
  2. Deploy `backend/` as a Python/Docker web service with `DATABASE_URL`, a strong `JWT_SECRET_KEY`, and `CORS_ORIGINS` set to your frontend domain.
  3. Deploy `frontend/` (static build via `npm run build`, or the `frontend/Dockerfile` with `VITE_API_URL` pointing to your deployed backend URL).
=======
# Task-
>>>>>>> 43ff89a51343ee3bebadca8f78ea036e4de5b7a7
