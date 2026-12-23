# Real-Time Fraud Detection Engine

A FastAPI service that explains why a synthetic payment was approved, flagged for review or declined. The React and TypeScript dashboard displays decisions and their reasons. SQLite supports a local run without Docker. The Compose stack uses PostgreSQL and Redis.

[Try the interactive rules](https://mahesh-portfolio-beta-seven.vercel.app/#risk-demo) · [Architecture](docs/architecture.md) · [Run locally](#run-locally)

## Walk through a decision

A $2,500 payment with no recent activity scores **40 points** and goes to review. If the same customer already made five payments in the previous 10 minutes, the score rises to **70** and the decision changes to decline.

The browser example uses the [default settings](backend/app/core/config.py) with the optional model switched off. It runs without a server or account and makes no payment requests.

| Signal | Points |
| --- | ---: |
| Amount of at least $2,500 USD | 40 |
| At least five earlier payments with the same customer token in 10 minutes | 30 |
| At least three earlier payments with the same payment instrument token in 10 minutes | 35 |

The [rule engine](backend/app/rules/engine.py) evaluates each signal independently. The [scoring function](backend/app/services/scoring.py) adds the points and caps the score at 100. Scores under 30 are approved, scores from 30 to 69 go to review and scores of 70 or more are declined.

<details>
<summary>Check all eight signal combinations</summary>

| Amount | Previous customer payments | Previous instrument payments | Score | Decision |
| ---: | ---: | ---: | ---: | --- |
| $2,499.99 | 4 | 2 | 0 | Approve |
| $2,500.00 | 4 | 2 | 40 | Review |
| $2,499.99 | 5 | 2 | 30 | Review |
| $2,499.99 | 4 | 3 | 35 | Review |
| $2,500.00 | 5 | 2 | 70 | Decline |
| $2,500.00 | 4 | 3 | 75 | Decline |
| $2,499.99 | 5 | 3 | 65 | Review |
| $2,500.00 | 5 | 3 | 100 | Decline |

Each row is an independent example. The final row triggers all three rules, so the raw total of 105 is capped at 100. These are expected policy decisions on made-up inputs, not estimates of fraud probability.

</details>

## What happens if a request is retried?

Imagine the server saved a decision but the client lost the response. The client can resend the original payload with the same `Idempotency-Key`. The [transaction service](backend/app/services/transactions.py) compares the request with the stored record before counting recent payments.

- **Same key and same payload** — the API returns the saved decision without adding a second transaction.
- **Same key and different payload** — the [API route](backend/app/api/v1/transactions.py) returns HTTP 409.
- **New key** — the service evaluates a new request. The 10-minute window uses the server’s receipt time.

## Features

- Versioned FastAPI endpoints for liveness/readiness, transaction decisions, transaction history, and summary metrics.
- Durable transaction and decision records. SQLite is the local default; Compose uses PostgreSQL.
- Transactional outbox events for review/decline decisions, published to a Redis Stream by a retrying worker in Compose.
- USD-only amounts in the initial policy; adding other currencies requires FX normalization and calibrated thresholds.
- Optional model-artifact integration; without a model, the API does not invent a prediction.
- Responsive monitoring dashboard with sample transaction controls and five-second refresh.
- Synthetic model-data generator and evaluation workflow. Synthetic performance is not evidence of real-world fraud detection quality.

## Requirements

- Python 3.12–3.14 for the API and optional model workflow.
- Node.js 22 or newer for the dashboard development server.
- Docker Desktop with the WSL2 backend for the PostgreSQL, Redis, and outbox-worker Compose stack. Docker is optional when using the local SQLite setup.

## Run locally

From the repository root, create the virtual environment and install the API:

```powershell
python -m venv backend\.venv
backend\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .\backend
Copy-Item .env.example backend\.env
Set-Location .\backend
.\.venv\Scripts\alembic.exe upgrade head
```

In one PowerShell window, start the API:

```powershell
Set-Location .\backend
.\.venv\Scripts\Activate.ps1
uvicorn app.main:app --reload
```

In another PowerShell window, start the dashboard:

```powershell
Set-Location .\frontend
npm install
npm run dev
```

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal and activate again.

Open `http://localhost:5173` for the dashboard and `http://127.0.0.1:8000/docs` for the API. Use the sample controls to create synthetic transactions with opaque demo tokens only.

## Run with PostgreSQL and Redis

Start Docker Desktop, then run from the repository root:

```powershell
docker compose up --build
```

The dashboard is at `http://localhost:5173`; the API docs are at `http://localhost:8000/docs`. Compose credentials are local development values. Replace them and add reviewer identity, secret management, and deployment hardening before any shared or production environment.

## Deploy a Render demo

The root `render.yaml` defines a public dashboard, API, PostgreSQL database, and Redis-compatible Key Value instance. Connect this GitHub repository to Render as a Blueprint and select the `main` branch. To fit the free plan, the API runs the outbox poller in a background thread instead of creating a separate paid worker service.

This Blueprint is configured for a portfolio demo with synthetic transactions. It sets the API to development mode so the browser dashboard can use the demo endpoints; do not send real payment or personal data to this deployment. Restrict CORS and add real authentication before using it beyond a demo.

The dashboard, API, PostgreSQL, and Key Value use free plans. The free API can spin down after 15 minutes without traffic, so outbox publishing pauses while the API sleeps and resumes when it wakes. Free PostgreSQL expires after 30 days, and free Key Value data is not persistent across restarts. This setup is temporary and not production-grade.

## Train the illustrative model

Install the optional ML extra and follow [ml-engine/README.md](ml-engine/README.md):

```powershell
python -m pip install -e .\backend[ml]
python ml-engine/data/generate_synthetic.py --rows 20000
python ml-engine/training/train.py --model sklearn
```

The generated data is synthetic and only exercises feature and evaluation plumbing. A real deployment requires a representative, licensed dataset, leakage controls, threshold calibration, monitoring, and human review policy.
