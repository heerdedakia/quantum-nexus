# QUANTUM NEXUS

**Discover the exposure. Understand the impact. Prioritise the migration. Prove the readiness.**

[![Quantum Nexus CI](https://github.com/heerdedakia/quantum-nexus/actions/workflows/ci.yml/badge.svg?branch=integration/phase9-verified)](https://github.com/heerdedakia/quantum-nexus/actions/workflows/ci.yml)

**Quantum Nexus** is an enterprise-grade, multi-industry **Post-Quantum Cryptography (PQC) Readiness, Supply Chain Risk Intelligence, and Migration Governance Platform**, built for **CODE RED 2026 — Unisys Challenge (Problem Statement 03: Quantum-Readiness Network Map)**.

Unlike conventional asset scanners that only inspect a single organisation in isolation, Quantum Nexus extends cryptographic visibility across an entire multi-tier supplier ecosystem—assessing partner readiness from **incomplete, self-reported, and verified evidence**, quantifying **Harvest Now, Decrypt Later (HNDL)** urgency, propagating **direct vs. indirect blast-radius risk**, and mathematically optimising migration schedules with **HiGHS MILP**.

> **Demonstration & Honesty Notice:** The seeded **Apex National Bank** workspace, its suppliers, personnel, assets, and simulated scans are fictional demonstration data (`is_demo=True`) and are explicitly labelled everywhere. New organisations start industry-neutral without inheriting demo data. Missing evidence never defaults to "safe". Quantum Nexus is an independent prototype and is not endorsed by Unisys.

---

## Unisys Challenge Alignment (Problem Statement 03)

| Challenge Requirement | How Quantum Nexus Solves It |
|---|---|
| **1. Assess partner readiness with incomplete info** | Scores suppliers using verified CBOM/X.509/audit evidence, self-declarations, and inferred posture without assuming full disclosure. |
| **2. Rank partners by multi-factor risk** | Combines cryptographic exposure, Mosca record lifetime, business criticality, dependency reach, and migration complexity. |
| **3. Confidence for every assessment** | Distinguishes **Verified**, **Self-Reported**, **Inferred**, **Missing**, and **Contradictory** evidence (`0–100` confidence score); never silently guesses. |
| **4. Non-expert network visualisation** | Interactive React Flow Ecosystem Map, Digital Twin, and SPOF Heatboard showing how one vulnerable supplier cascades to business services. |
| **5. Actionable, dependency-aware prioritisation** | Uses **HiGHS** mathematical optimisation (`highspy` / `scipy.optimize.milp`) with budget, capacity, and prerequisite constraints + explainable priority drivers. |

---

## Platform Capabilities

### 1. Multi-Industry Foundation & Beginner-Friendly UX
- **11 Industry Profiles:** Banking & Financial Services, Healthcare, Government & Public Sector, Telecommunications, Manufacturing, Energy & Utilities, Retail & E-Commerce, Aerospace & Defence, IT & Technology, Education, and Custom Industry—each with tailored supplier categories, criticality context, and assessment templates without altering the core cryptographic engine.
- **Role-Based Perspectives & Guided 7-Step Onboarding:** Supports `ciso`, `cio`, `tprm_manager`, `security_analyst`, `org_admin`, `consultant`, `platform_admin`, and isolated `supplier_user` accounts.
- **Automated Supplier & Cryptographic Discovery:** Parses CycloneDX CBOMs (JSON), X.509 certificates (`.pem`, `.crt`, `.cer`, `.der`), CSV/XLSX inventories, PDF/DOCX/config files with human review queues (`discovered -> pending_review -> verified/rejected`).

### 2. Grounded RAG AI, Document Intelligence & Voice Copilot
- **Organisation-Aware RAG Assistant:** Provider-independent abstraction supporting **Gemini**, **OpenAI**, **Anthropic**, **Local LLM**, and a **100% deterministic grounded fallback** (zero API key required). Retrieves authoritative **NIST FIPS 203 (ML-KEM)**, **FIPS 204 (ML-DSA)**, **FIPS 205 (SLH-DSA)**, **NIST IR 8547**, **CISA**, and **NSA CNSA 2.0** guidance and separates **Verified Facts**, **Calculated/Optimisation Results**, **Predictions**, **Assumptions**, **Missing Info**, and **Recommendations**.
- **3 AI Modes:** **Beginner** (plain English + glossary), **Analyst** (engineering precision + citations), and **Executive** (board-level risk & budget impact).
- **Multilingual Voice Intelligence (`EN` / `HI` / `KN`):** Speech-to-text, text-to-speech, interruptible playback, RBAC-checked voice navigation (`ROUTE_REGISTRY`), and explicit confirmation guards on sensitive actions.

### 3. Predictive Intelligence, Digital Twin & Mathematical Migration Copilot
- **Early Warning & Cycle-Safe Risk Propagation:** Traverses supplier-to-application-to-service graphs without diamond-path double counting, distinguishing **Direct Risk** vs. **Indirect Propagated Risk**.
- **Predictive Forecasting with Data-Sufficiency Guards:** Refuses to fabricate forecasts when historical snapshots are insufficient.
- **AI Migration Copilot (HiGHS MILP) & Budget Simulator:** Solves optimal migration schedules under 5 objectives (`min_cost`, `min_duration`, `max_risk_reduction`, `max_critical_within_budget`, `balanced`), detects constraint conflicts cleanly (`infeasible`), and compares Conservative, Standard, Accelerated, and Custom budgets.

### 4. Enterprise Governance, Compliance & Security
- **Enterprise Decision Centre & 8-Dimension Readiness Scorecard:** Executive & Technical views, traceable decisions tied to real evidence, and a weighted `0–100` scorecard (missing dimensions strictly score `0`) with snapshots and CSV export.
- **Compliance Intelligence:** Maps controls across **NIST FIPS 203/204/205**, **NIST IR 8547**, **CISA PQC Guidance**, and **NSA CNSA 2.0** with evidence linkage and automatic SLA creation for open gaps.
- **Supplier Collaboration Portal & Privacy-Preserving Attestations:** Customer-to-supplier request workflow (`Requested -> Submitted -> Under Review -> Approved / Rejected / Changes Requested`) with **ML-DSA-65** signed selective-disclosure attestations, revocation, and trust classification (`self_declared`, `evidence_supported`, `independently_verified`).
- **Certificate Expiry Watchboard & SPOF Heatboard:** Tracks expired and `<7d / 30d / 60d / 90d` certificates and highlights single-point-of-failure suppliers.
- **PQC Procurement Clause Generator & Remediation SLA Tracker:** RAG-grounded contract clauses for legal review + non-auto-closing SLAs requiring concrete closure evidence.
- **Enterprise Security Controls:** Sequential **SHA-256 hash-chained Audit Trail** with tamper verification, **SSRF + HMAC-SHA256** webhook connectors with Fernet-encrypted secrets, **PEM private-key upload blocking (`HTTP 422`)**, and strict startup checks enforcing non-default `JWT_SECRET` and `COOKIE_SECURE=true` in production.

---

## Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 16 (App Router, React 19, TypeScript), Tailwind CSS v4, Radix UI, React Flow (`@xyflow/react`), Recharts, Framer Motion, Lucide React (`42` routes) |
| **Backend** | Python 3.11+ (tested on 3.14) · FastAPI · SQLAlchemy 2 · Alembic (`0001`–`0009`) · Pydantic v2 (`18` routers) |
| **Database** | PostgreSQL 16 |
| **Optimisation** | HiGHS MILP (`highspy` & `scipy.optimize.milp`) + FCFS greedy baseline |
| **Post-Quantum Crypto** | ML-DSA-65 (FIPS 204) via `dilithium-py` + Fernet key encryption at rest |
| **AI / Reporting** | Provider-independent RAG (Gemini / OpenAI / Anthropic / Deterministic), ReportLab PDF, CSV |
| **Testing & CI** | GitHub Actions (`postgres:16` + `pytest` **77/77 passing**, `tsc`, `eslint`, `next build`) |

---

## Quick Start (Local Development)

**Prerequisites:** Python >= 3.11, Node.js >= 20, PostgreSQL >= 14.

```bash
# 1. Start PostgreSQL (or: docker compose up -d db)
psql -U postgres -f scripts/create_db.sql

# 2. Configure environment
cp .env.example .env

# 3. Backend setup & migrations
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt
cd backend
alembic upgrade head
python -m app.seed        # Optional: loads fictional Apex National Bank demo ecosystem
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

In a second terminal:

```bash
cd frontend
npm ci
npm run dev               # http://localhost:3000
```

Swagger API documentation: `http://127.0.0.1:8000/docs`

---

## Demo Accounts

All seeded demo accounts use password **`QuantumNexus#2026`**:

| Email | Role | Scope |
|---|---|---|
| `ciso@apexbank.demo` | CISO | Full executive, governance, approval & audit access |
| `cio@apexbank.demo` | CIO | Migration & decision approvals |
| `tprm@apexbank.demo` | Third-Party Risk Manager | Supplier inventory, discovery, collaboration |
| `architect@apexbank.demo` | Security Analyst / Architect | Evidence verification, crypto discovery, scans |
| `admin@apexbank.demo` | Organisation Admin | Users, webhooks, organisation settings |
| `consultant@nexus.demo` | Consultant | Multi-workspace switching & creation |
| `supplier@secureid.demo` | Supplier User | Isolated external Supplier Portal (`SecureID Systems`) |
| `ciso@meridianhealth.demo` | CISO (Healthcare) | Second workspace verifying tenant isolation |

---

## Verification & Automated Tests

```bash
# Backend full suite (77 tests across Phases 1-9, isolated PostgreSQL test DB)
cd backend && python -m pytest -v

# Frontend static checks & production build (42 routes)
cd frontend && npx tsc --noEmit && npx eslint src && npm run build
```

---

## Repository Structure

```
.github/workflows/ci.yml   GitHub Actions CI (PostgreSQL 16 + pytest + tsc/eslint/next build)
backend/
  alembic/versions/        Migrations 0001 through 0009
  app/
    engines/               Pure scoring, confidence, Mosca lifetime, graph blast-radius, predictive, HiGHS copilot, governance
    routers/               18 FastAPI routers (/api/auth, /suppliers, /evidence, /ai, /voice, /predictive, /copilot, /governance, /portal, ...)
    services/              RAG orchestrator, multi-provider AI, document parser, attestation, webhooks, audit hash-chain
  tests/                   77 pytest integration, security, RBAC & E2E workflow tests
frontend/src/
  app/(app)/               40+ dashboard, discovery, twin, copilot, scorecard, compliance, decision, audit & SLA pages
  app/portal/              Isolated external supplier collaboration portal
  components/              AppShell, AI structured answers, voice assistant, charts & UI primitives
samples/                   Sample CycloneDX CBOM, X.509 PEM certificate, supplier CSV & config files
```

---

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) — System design, data model, and scoring engines
- [DEMO_GUIDE.md](DEMO_GUIDE.md) — Step-by-step walkthrough for judges
- [API_DOCUMENTATION.md](API_DOCUMENTATION.md) — REST endpoints and RBAC permissions
- [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md) — Verified feature matrix and test scope
- [ASSUMPTIONS_AND_LIMITATIONS.md](ASSUMPTIONS_AND_LIMITATIONS.md) — Modelling assumptions and honest boundaries
