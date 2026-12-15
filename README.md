# SDI 4213 Week 11 - Cloud Deployment Starter

This repository contains the Help Desk / Service Request Tracker used for the Week 11 individual exercise.

## Week 11 Goal
Deploy the containerized application to a real cloud web service and connect it to a managed PostgreSQL database. The application should be publicly reachable through HTTPS and retain ticket data across application redeployments.

## Local Run

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

macOS/Linux activation:

```bash
source .venv/bin/activate
```

The local version uses SQLite unless `DATABASE_URL` is configured.

## Tests

```bash
python -m pytest -v
```

## Docker

```bash
docker build -t helpdesk-cloud:week11 .
docker run --rm -p 8501:8501 -e DEPLOY_ENV=Local-Docker helpdesk-cloud:week11
```

Open `http://localhost:8501`.

## Cloud Deployment

**Live application:** https://devops-week11-proj.onrender.com/

The application runs on [Render](https://render.com) using the Free plan:

| Component | Render resource |
|-----------|-----------------|
| Web service | Docker runtime, built from this repository's `Dockerfile` |
| Database | Managed PostgreSQL (Free plan), same region as the web service |
| Health check | `/_stcore/health` |

### Deployment process
1. Changes are made on a feature branch and opened as a pull request into `main`.
2. GitHub Actions CI runs the test suite and builds the Docker image.
3. After CI passes, the pull request is merged into `main`.
4. Render auto-deploys the new `main` commit: it builds the Docker image and starts Streamlit on `0.0.0.0` using the platform-supplied `PORT`.
5. The deployment is verified in the Render logs and on the public HTTPS URL.

### Runtime configuration
These environment variables are set in the Render dashboard, not in this repository:

| Variable | Purpose |
|----------|---------|
| `DEPLOY_ENV` | Environment label shown in the app (`Cloud`) |
| `APP_VERSION` | Version shown in the app (currently `1.1.0`) |
| `DATABASE_URL` | Render's internal PostgreSQL connection string (secret, never committed) |

Ticket data lives in the managed PostgreSQL database, not in the container, so it persists across redeploys and restarts.

> Note: Free Render web services spin down after inactivity, so the first request may be slow. The free PostgreSQL database expires after 30 days.

## Security
- Do not commit `.env`.
- Do not place database passwords in source code.
- In the cloud dashboard, environment-variable names may be visible in screenshots, but secret values must be hidden.
