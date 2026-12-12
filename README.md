# Pragatheesh Portfolio

An interactive, tactile pinboard and engineering dossier portfolio built with **Next.js 16**, **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Framer Motion**, backed by four runnable **Python 3.12+ / FastAPI** AI engineering microservices.

## Direct Links

- **Live Portfolio (Render):** https://pragatheesh-portfolio.onrender.com
- **Classic Profile Page:** https://pragatheeshuidev.github.io/profile.html
- **GitHub Repository:** https://github.com/pragatheeshr9-star/PortfolioPg
- **LinkedIn:** https://www.linkedin.com/in/pragathees-r

### Live Backend Service Endpoints (Render)

| Service | Role | Live URL |
| :--- | :--- | :--- |
| **GroundTruth** | Evaluation-first RAG API | https://pragatheesh-groundtruth.onrender.com |
| **SteadyAgent** | Constrained Tool-Plan Runner | https://pragatheesh-steadyagent.onrender.com |
| **TokenSense** | OpenAI-Compatible Model Gateway | https://pragatheesh-tokensense.onrender.com |
| **SmallWins** | Model Tradeoff Benchmark API | https://pragatheesh-smallwins.onrender.com |

> Note: Free-tier Render services sleep after 15 minutes of inactivity, so the first request after idle time may take ~1 minute to wake up.

---

## Portfolio Highlights

- **Interactive Pinboard UI:** Filterable sections (`01 About`, `02 Experience`, `03 Projects`, `04 Education`, `05 Certifications`, `06 Dispatch`) with tactile cards, modals, and live backend integration.
- **Dossier & Prototype Modals:** Detailed architecture notes, metrics, and interactive workbenches (`DossierModal`, `ProjectPrototypeModal`, `GroundTruthWorkbench`).
- **PDF Intelligence Workbench:** Client-side PDF parsing and OCR powered by `pdf.js` and `tesseract.js`.
- **Dispatch Memo Modal:** Direct contact and inquiry workflow (`DispatchMemoModal`).

---

## Architecture & Projects

Each backend project is an independent Python 3.12+ package with its own `README.md`, `Dockerfile`, and `pytest` suite. When running locally, the Next.js frontend connects to ports `8000–8003` (or to the URLs configured in `.env`).

### 1. GroundTruth (`groundtruth/` — Port `8000`)

Evaluation-first RAG service for citation-backed technical documentation answers.

- Returns cited answers or explicitly abstains when evidence is insufficient.
- Records per-query telemetry and machine-readable evaluation artifacts.
- Includes a local synthetic fixture index (100 cases, `1.000` Recall@4 / MRR on fixture).
- API docs: `http://localhost:8000/docs`

### 2. SteadyAgent (`steadyagent/` — Port `8001`)

Deterministic local tool-runner service (`POST /v1/run`) with explicit guardrails and step-level tracing.

- Executes explicit plans through a read-only allowlist (restricted arithmetic AST calculator and note search) and blocks unknown tools.
- Enforces bounded retries (`0–2`) and records status, attempts, duration, and failure codes per step.
- API docs: `http://localhost:8001/docs`

### 3. TokenSense (`tokensense/` — Port `8002`)

OpenAI-compatible chat-completions gateway with routing, per-user semantic caching, and budget enforcement.

- Starts in deterministic no-key local demo mode; supports configurable upstream providers with Bearer authentication.
- Uses a user-scoped SQLite cache and daily budget ledger, reserving estimated spend before upstream calls and falling back to an alternate model on failure.
- See [tokensense/README.md](tokensense/README.md) for upstream, token, price, and persistent-volume configuration.
- API docs: `http://localhost:8002/docs`

### 4. SmallWins (`smallwins/` — Port `8003` & CLI)

Reproducible benchmark harness comparing local extractive baselines against OpenAI-compatible remote models.

- Evaluates fixed JSONL datasets and records exact match, token F1, observed latency, configured cost, failures, and dataset SHA-256.
- Writes dated JSON reports under `smallwins/results/` and exposes an optional FastAPI demo service on port `8003`.
- See [smallwins/README.md](smallwins/README.md) for model and token-pricing configuration.
- API docs: `http://localhost:8003/docs`

---

## Repository Structure

```text
.
├── src/
│   ├── app/                  # Next.js App Router pages, layout, global styles
│   ├── components/pinboard/  # Modals, PDF workbench, GroundTruth & prototype UIs
│   └── data/ledgerData.ts    # Portfolio dossiers, metrics, and project metadata
├── groundtruth/              # RAG evaluation FastAPI service + Dockerfile
├── steadyagent/              # Constrained tool-runner FastAPI service + Dockerfile
├── tokensense/               # LLM gateway FastAPI service + Dockerfile
├── smallwins/                # Model benchmark CLI & FastAPI service + Dockerfile
├── scripts/                  # Render standalone build helper
├── docs/PRD.md               # Product requirements document
├── docker-compose.yml        # Full-stack local orchestration (web + 4 APIs)
├── render.yaml               # Render Blueprint for 5 free web services
├── .env.example              # Frontend API URL overrides
└── package.json              # Next.js scripts and dependencies
```

---

## Running Locally

### Option A: Full Stack with Docker Compose (Recommended)

With Docker Desktop running, build and start the Next.js site and all four Python APIs together:

```powershell
docker compose up --build
```

- Portfolio UI: `http://localhost:3000`
- APIs: `http://localhost:8000` (GroundTruth), `8001` (SteadyAgent), `8002` (TokenSense), `8003` (SmallWins)
- Named volumes (`groundtruth-logs`, `groundtruth-results`, `tokensense-data`) persist logs, evaluation artifacts, and the TokenSense SQLite ledger across container restarts.
- Stop with `Ctrl+C`, then run `docker compose down` to remove containers while preserving volumes.

> Note: `docker-compose.yml` binds ports to `127.0.0.1` for local use. For public hosting, place services behind a TLS reverse proxy and review CORS origins, credentials, and backup policies.

### Option B: Frontend Only (Node.js)

Requires Node.js and npm:

```powershell
npm install
npm run dev
```

Open `http://localhost:3000`.

Available npm scripts:

- `npm run dev` — Start development server
- `npm run build` — Create production build
- `npm run start` — Start production Next.js server
- `npm run render:build` — Build and prepare standalone Render output
- `npm run render:start` — Run `.next/standalone/server.js`
- `npm run lint` — Run ESLint

To point the frontend at custom or remote backend URLs, copy `.env.example` to `.env` and set:

```env
NEXT_PUBLIC_GROUNDTRUTH_API_URL=
NEXT_PUBLIC_STEADYAGENT_API_URL=
NEXT_PUBLIC_TOKENSENSE_API_URL=
NEXT_PUBLIC_SMALLWINS_API_URL=
```

### Option C: Run Individual Python Services (`uv`)

Each project is an independent Python 3.12+ package managed with `uv`.

**GroundTruth:**

```powershell
cd groundtruth
uv sync --all-groups
uv run python -m scripts.ingest_fixture
uv run uvicorn app.main:app --reload --port 8000
```

**SteadyAgent:**

```powershell
cd steadyagent
uv sync --all-groups
uv run uvicorn app.main:app --reload --port 8001
```

**TokenSense:**

```powershell
cd tokensense
uv sync --all-groups
uv run uvicorn app.main:app --reload --port 8002
```

**SmallWins (CLI & API):**

```powershell
cd smallwins
uv sync --all-groups
uv run python -m app.cli --dataset data/sample.jsonl --output-dir results
uv run uvicorn app.main:app --reload --port 8003
```

Run any package's test suite from inside its directory:

```powershell
uv run pytest -q
```

---

## Deploying on Render (Free Blueprint)

This repository includes a Render Blueprint at [render.yaml](render.yaml):

1. In the Render dashboard, select **New > Blueprint**.
2. Connect `https://github.com/pragatheeshr9-star/PortfolioPg`.
3. Approve the five free web services (`pragatheesh-portfolio` + the four Docker APIs).
4. Render automatically builds and wires the frontend environment variables to the live API URLs.

Free Render filesystems are ephemeral: the TokenSense SQLite ledger and local artifacts reset on restart, redeploy, or sleep. Free hosting is intended for demo use rather than durable production storage.
