# QUANTUM NEXUS

**Discover the exposure. Understand the impact. Prioritise the migration. Prove the readiness.**

[![Quantum Nexus CI](https://github.com/heerdedakia/quantum-nexus/actions/workflows/ci.yml/badge.svg?branch=integration/phase9-verified)](https://github.com/heerdedakia/quantum-nexus/actions/workflows/ci.yml)

Shows which suppliers could expose an organisation to quantum attacks and what to fix first. Built for **CODE RED 2026 — Unisys Challenge (Problem Statement 03: Quantum-Readiness Network Map)**, Quantum Nexus maps multi-tier supplier dependencies, scores partner post-quantum readiness and evidence confidence from incomplete disclosures, models Harvest-Now-Decrypt-Later (HNDL) urgency, and schedules upgrades with a classical HiGHS MILP optimiser.

## Live Demo

- **URL:** https://quantum-nexus-weld.vercel.app
- **Demo CISO login:** `ciso@apexbank.demo` / `QuantumNexus#2026`
- **Note:** All seeded organisations, suppliers, people, cryptographic assets, and simulated scans are fictional demonstration data (`is_demo=True`). Quantum Nexus is not endorsed by Unisys.

## Screenshots

| View | Preview |
|---|---|
| **Overview Dashboard** — KPIs, risk/confidence distributions, and top exposures (`120` suppliers, `2,373` crypto assets) | ![Overview Dashboard](docs/screenshots/01-overview.png) |
| **Partner Readiness** — Ranked supplier inventory with filters, risk scores, and confidence badges | ![Partner Readiness](docs/screenshots/02-partner-readiness.png) |
| **Network View (SecureID Systems)** — Multi-tier blast-radius graph (`8` business services, `6` applications impacted) | ![Network View](docs/screenshots/03-network-view.png) |
| **Upgrade Priorities** — HiGHS MILP vs. FCFS baseline comparison, waves, and migration timeline | ![Upgrade Priorities](docs/screenshots/04-upgrade-priorities.png) |
| **AI Assistant** — Grounded RAG answer separating Verified Facts, Assumptions, and Recommended Actions | ![AI Assistant](docs/screenshots/05-ai-assistant.png) |

## Key Results

Simulated 18-month plan on fictional demo data (120 suppliers, 2,373 crypto assets); prototype validation, not a real deployment. Visible live on the **Upgrade Priorities** page (`/upgrade-priorities`).

| Metric (18-Month Horizon) | HiGHS MILP Optimiser | FCFS Greedy Baseline | Difference |
|---|---:|---:|---|
| Risk removed at month 3 | **28.9%** | 20.0% | **+8.9 pts earlier** |
| Risk removed at month 6 | **58.3%** | 43.3% | **+15.0 pts earlier** |
| Missed deadlines | **4** | 9 | **5 fewer misses** |
| Risk-exposure months | **34,554.7** | 41,248.9 | **16.2% lower exposure** |
| Scheduled cost | **$4.274M** ($4,274,025) | $4.313M ($4,313,225) | ~0.9% lower |
| Unscheduled / residual risk (18m) | 2 packages / 0.9% | 0 packages / 0.0% | FCFS finishes all; MILP defers 2 low-priority packages within 18-month capacity |

While FCFS completes all packages (`0` unscheduled, `0.0%` residual), the MILP plan leaves 2 lower-priority packages unscheduled (`0.9%` residual) within the 18-month capacity—but removes risk faster (`28.9%` vs `20.0%` by month 3, `58.3%` vs `43.3%` by month 6) and misses fewer deadlines (`4` vs `9`). *Solver status: `Optimal (within 0.5% gap)` (about a second or less; varies by machine).*

## Quality

- **Backend:** `77/77` `pytest` tests passing across isolated PostgreSQL 16 (`alembic` migrations `0001`–`0009` + clean seed)
- **Frontend:** `npx tsc --noEmit` clean, `npx eslint src` clean, `npm run build` succeeds (`40` `page.tsx` pages / `42` App Router build routes)
- **CI:** GitHub Actions (`Quantum Nexus CI`) runs PostgreSQL 16 + `pytest` and frontend static/build checks on every push to `integration/phase9-verified` and PRs to `main`

## Unisys Challenge Alignment (Problem Statement 03)

| Challenge Requirement | How Quantum Nexus Addresses It |
|---|---|
| **1. Assess partner readiness with incomplete info** | Scores suppliers from verified CBOM/X.509/audit evidence, self-declarations, and inferred posture without assuming full disclosure. |
| **2. Rank partners by multi-factor risk** | Combines cryptographic exposure, Mosca record lifetime, business criticality, downstream blast radius, and migration difficulty. |
| **3. Confidence for every assessment** | Distinguishes **Verified**, **Self-Reported**, **Inferred**, **Missing**, and **Contradictory** evidence (`0–100` confidence score); never silently guesses. |
| **4. Non-expert network visualisation** | Interactive React Flow graph, Digital Twin, and SPOF Heatboard showing how one vulnerable supplier affects downstream services. |
| **5. Actionable, dependency-aware prioritisation** | Uses classical **HiGHS** MILP (`scipy.optimize.milp` / `highspy`) with dependency, capacity, freeze-window, and budget constraints. |

## Platform Capabilities

- **Multi-Industry & Onboarding:** 11 industry profiles (Banking, Healthcare, Government, Telecom, Manufacturing, Energy, Retail, Aerospace & Defence, IT, Education, Custom), role-based perspectives (8 RBAC roles), and a 7-step guided onboarding flow.
- **Automated Discovery & Evidence:** Parses CycloneDX CBOMs (JSON), X.509 certificates (`.pem`, `.crt`, `.cer`, `.der`), CSV/XLSX inventories, and PDF/DOCX/config files with human review queues and PEM private-key upload blocking (`HTTP 422`).
- **Grounded AI & Multilingual Voice:** RAG assistant supporting Gemini, OpenAI, Anthropic, Local LLM, or a deterministic grounded fallback across Beginner, Analyst, and Executive modes; Voice Workspace in English, Hindi, and Kannada with RBAC route guards.
- **Predictive & Simulation:** Early warnings, cycle-safe direct vs. indirect risk propagation, data-sufficiency-guarded forecasting, non-persistent What-If simulator, Financial Exposure model, and Budget Simulator.
- **Enterprise Governance:** Decision Centre, 8-dimension Readiness Scorecard (`0–100`, missing controls score `0`), NIST FIPS 203/204/205 + IR 8547 + CISA + CNSA 2.0 compliance tracker, Supplier Collaboration Portal, ML-DSA-65 selective-disclosure attestations, Certificate Watchboard, SPOF Heatboard, PQC Procurement Clause Generator, Remediation SLAs, SSRF/HMAC webhooks, and SHA-256 hash-chained Audit Explorer.

## Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 16 (App Router, React 19, TypeScript), Tailwind CSS v4, Radix UI, React Flow (`@xyflow/react`), Recharts, Framer Motion, Lucide React (`40` `page.tsx` pages / `42` build routes) |
| **Backend** | Python 3.11+ (tested on 3.14) · FastAPI · SQLAlchemy 2 · Alembic (`0001`–`0009`) · Pydantic v2 (`17` router files / `18` registered routers) |
| **Database** | PostgreSQL 16 |
| **Optimisation** | HiGHS MILP via `scipy.optimize.milp` & `highspy` (+ FCFS greedy baseline) |
| **Post-Quantum Crypto** | ML-DSA-65 (FIPS 204) via `dilithium-py` + Fernet encryption at rest |
| **Reporting & CI** | ReportLab PDF, CSV exports, GitHub Actions (`postgres:16` + `pytest` + `tsc`/`eslint`/`next build`) |

## Quick Start (Local Development)

Prerequisites: Python >= 3.11, Node.js >= 20, PostgreSQL >= 14.

```bash
# 1. Start PostgreSQL (or: docker compose up -d db)
psql -U postgres -f scripts/create_db.sql

# 2. Configure environment
cp .env.example .env

# 3. Backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt
cd backend
alembic upgrade head
python -m app.seed        # loads fictional Apex National Bank demo ecosystem
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

In a second terminal:

```bash
cd frontend
npm ci
npm run dev               # http://localhost:3000
```

API documentation (Swagger): `http://127.0.0.1:8000/docs`

## Demo Accounts

All seeded demo accounts use password **`QuantumNexus#2026`**:

| Email | Role | Scope |
|---|---|---|
| `ciso@apexbank.demo` | CISO | Full executive, governance, approval, and audit access |
| `cio@apexbank.demo` | CIO | Migration and decision approvals |
| `tprm@apexbank.demo` | Third-Party Risk Manager | Supplier inventory, discovery, collaboration |
| `architect@apexbank.demo` | Security Analyst / Architect | Evidence verification, crypto discovery, scans |
| `admin@apexbank.demo` | Organisation Admin | Users, webhooks, organisation settings |
| `consultant@nexus.demo` | Consultant | Multi-workspace switching and creation |
| `platform@nexus.demo` | Platform Admin | Cross-workspace and market comparison management |
| `supplier@secureid.demo` | Supplier User | Isolated external Supplier Portal (`SecureID Systems`) |
| `ciso@meridianhealth.demo` | CISO (Healthcare) | Second workspace verifying tenant isolation |

## Testing

```bash
# Backend full suite (77 tests on isolated quantum_nexus_test PostgreSQL DB)
cd backend && python -m pytest -q

# Frontend static checks & production build
cd frontend && npx tsc --noEmit && npx eslint src && npm run build
```

## Repository Structure

```
.github/workflows/ci.yml   GitHub Actions CI (PostgreSQL 16 + pytest + tsc/eslint/next build)
backend/
  alembic/versions/        9 Alembic migrations (0001 through 0009)
  app/
    engines/               Pure scoring, confidence, lifetime, graph, predictive, copilot & governance engines
    routers/               17 router modules (18 FastAPI routers registered in main.py)
    services/              RAG orchestrator, multi-provider AI, document parser, attestation, webhooks & audit chain
  tests/                   77 pytest tests (engines, API, security hardening, RBAC, isolation, workflows A-E)
frontend/src/
  app/(app)/               37 authenticated workspace pages (overview, discovery, twin, copilot, scorecard, compliance, audit, etc.)
  app/portal/              Isolated supplier portal + invite acceptance (2 pages)
  app/login/ & welcome/    Authentication and industry-neutral onboarding entry (2 pages; 40 page.tsx total)
docs/screenshots/          Live-site verification screenshots
samples/                   Sample CycloneDX CBOM, X.509 PEM certificate, supplier CSV & config files
```

## Roadmap

Today the migration optimiser uses the **classical HiGHS MILP solver** (`scipy.optimize.milp` / `highspy`), and **no quantum advantage is claimed**.

1. **Phase 1 — Stabilise:** Verify live LLM provider keys, configure persistent evidence storage on Render, and complete production environment hardening (`JWT_SECRET`, `KEY_ENCRYPTION_KEY`, `COOKIE_SECURE=true`).
2. **Phase 2 — Pilot:** Run a real enterprise pilot, enable email/Slack alert connectors, and move rate limiting and drift scheduling to Redis and a dedicated background worker.
3. **Phase 3 — Integrate:** Add TPRM/GRC/CMDB connectors, container and binary cryptographic discovery, and supplier-held HSM signing keys.
4. **Phase 4 — Scale:** Evaluate a QpiAI Opt adapter as future scope once a verified public API exists, scale multi-tenant SaaS operations, and complete an independent third-party security audit.

## Honesty & Limitations

- **AI Assistant Fallback:** The RAG assistant operates fully with a **deterministic grounded fallback** when no external LLM API key (`GEMINI_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) is configured.
- **Compliance Mappings:** NIST FIPS 203/204/205, NIST IR 8547, CISA, and NSA CNSA 2.0 mappings are internal readiness references only—not formal audit accreditation or regulatory certification.
- **Cryptographic Attestations:** `dilithium-py` (ML-DSA-65) is pure Python and **demo-grade** (not constant-time or FIPS 140-3 validated); production deployments should replace it with a FIPS-validated module and supplier-held HSM keys.

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) — System design, data model, and scoring formulas
- [DEMO_GUIDE.md](DEMO_GUIDE.md) — Step-by-step walkthrough
- [API_DOCUMENTATION.md](API_DOCUMENTATION.md) — REST endpoints and RBAC permissions
- [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md) — Verified feature matrix and test counts
- [ASSUMPTIONS_AND_LIMITATIONS.md](ASSUMPTIONS_AND_LIMITATIONS.md) — Modelling assumptions and honest boundaries
