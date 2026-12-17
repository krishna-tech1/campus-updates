# Campus Updates Platform

Full-stack campus notifications and updates platform combining a **React + TanStack Query + Framer Motion + Tailwind CSS v4** frontend (`frontend/`) with a Dockerized **FastAPI + SQLAlchemy + PostgreSQL** API (`backend/`).

**Live Deployment:** [https://campus-updates.vercel.app](https://campus-updates.vercel.app)

## Tech Stack

- React 19, Vite & Tailwind CSS v4
- TanStack React Query, Axios & Framer Motion
- FastAPI, Gunicorn/Uvicorn & SQLAlchemy 2.0
- PostgreSQL & Docker

## Project Structure

- `frontend/` — React SPA with TanStack Query & Framer Motion
- `backend/` — FastAPI server (`app.py`), models, email service, and `Dockerfile`

## Getting Started

```bash
git clone https://github.com/krishna-tech1/campus-updates.git
cd campus-updates/backend && pip install -r requirements.txt && uvicorn app:app --reload
cd ../frontend && npm install && npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
