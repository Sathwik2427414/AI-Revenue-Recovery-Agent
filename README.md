# RecoverAI — Autonomous AI Revenue Recovery Agent

> **Razorpay AI Buildathon 2026 (Track 03 — AI Revenue Recovery)**

RecoverAI is a production-grade autonomous AI agent that recovers failed payments. It orchestrates a multi-node LangGraph pipeline with real Razorpay integration, deterministic policy guardrails, HITL (Human-in-the-Loop) oversight, live streaming, and a responsive Next.js dashboard.

---

## 🏆 Buildathon Highlights

| Feature | Detail |
|---|---|
| **LangGraph Agent** | 9-node stateful pipeline with `MemorySaver` checkpointing & per-node latency tracking |
| **Policy Engine** | 9 deterministic rules (R01–R09) — AI never bypasses financial guardrails |
| **HITL Oversight** | Human review gate via `langgraph.types.interrupt()` and state resumption |
| **Razorpay Webhooks** | HMAC-SHA256 signature verification over raw request bytes + DB idempotency |
| **Mechanically Honest** | Respects RBI 2FA card decline limits vs tokenized recurring vs payment links |
| **Stored Simulation** | Seed-deterministic batch simulation (seed=42) persisted to database |
| **Tests** | Comprehensive automated test suite across 6 test modules |

---

## 🗺️ Architecture

```mermaid
flowchart TD
    subgraph Client ["Client & Gateway Ingestion"]
        UI[Next.js 14 Dashboard\n:3000]
        RZP[Razorpay Gateway /\nWebhook Dispatch]
    end

    subgraph Backend ["FastAPI Backend :8000"]
        API[API Routers & Middleware\nSecurityHeaders | Logging | RequestId]
        
        subgraph Pipeline ["LangGraph Recovery Pipeline"]
            N1[1. Normalize Event] --> N2[2. Customer Context]
            N2 --> N3[3. Risk Detector]
            N3 --> N4[4. Failure Analyzer]
            N4 --> N5[5. Strategy Selector]
            N5 --> N6[6. Policy Engine R01-R09]
            N6 --> H{HITL Gate}
            H -->|Interrupt| Pause[Reviewer Approval\n/api/reviews]
            Pause --> N7[7. Action Executor]
            H -->|Allow| N7
            H -->|Block| N9[9. Outcome Recorder]
            N7 --> N8[8. Verification]
            N8 --> N9
        end

        subgraph Storage ["Database & Observability"]
            DB[(PostgreSQL / SQLite\n15 Tables + Idempotency Keys)]
            PROM[Prometheus /metrics\nNode Latencies & Recovery Counters]
        end
    end

    UI <-->|REST + SSE Stream| API
    RZP -->|Raw HMAC-SHA256 Webhook| API
    API --> Pipeline
    Pipeline <--> DB
    Pipeline --> PROM
```

Detailed design documentation on payment rails, RBI 2FA compliance, and state machines is available in [docs/design_decisions.md](docs/design_decisions.md).

---

## 🤖 LangGraph Agent Nodes

| Node | Responsibility |
|---|---|
| `normalize` | Validate + normalise payment event payload |
| `customer_context` | Fetch customer segment, lifetime value, history |
| `risk_detector` | Score recovery probability (0–1) and expected value |
| `failure_analyzer` | Classify failure (transient / permanent / behavioral / fraud) |
| `strategy_selector` | Choose recovery strategy based on segment + failure type |
| `policy_check` | Deterministic guardrails — AI cannot bypass rules |
| `hitl_gate` | Interrupt for human review on high-risk cases |
| `action_executor` | Execute recovery (retry / payment link / reminder / escalate) |
| `verification` | Re-fetch payment status post-action before confirming ₹ |
| `outcome_recorder` | Write final outcome to DB, ledger + append-only audit trail |

---

## 🛡️ Policy Engine Rules

| Rule | Trigger | Decision |
|---|---|---|
| **R01** | Action not in allowlist | `BLOCK` |
| **R02** | Payment already recovered | `BLOCK` |
| **R03** | Fraud suspected | `HUMAN_REVIEW` |
| **R04** | Max recovery attempts reached | `HUMAN_REVIEW` |
| **R05** | `retry_payment` + max retries reached | `BLOCK` |
| **R06** | Retry + amount > ₹50,000 | `HUMAN_REVIEW` |
| **R07** | Refund action | `BLOCK` (never automated) |
| **R08** | Payment method modification | `BLOCK` (never automated) |
| **R09** | High-value + fraud flag | `HUMAN_REVIEW` |

---

## 🚀 Quick Start (One Command)

### Option A: One-Command Demo

Run the automated demo script that sets up containers, verifies health, seeds demo data, runs the deterministic simulation, and prints batch recovery numbers:

```bash
# Linux / macOS
./scripts/demo.sh

# Windows (PowerShell)
.\scripts\demo.ps1
```

### Option B: Docker Compose

```bash
# 1. Copy environment configuration
cp .env.example .env

# 2. Run backend, frontend, and Postgres
docker compose up --build
```

- **Dashboard**: [http://localhost:3000](http://localhost:3000)
- **API Documentation**: [http://localhost:8000/docs](http://localhost:8000/docs)
- **Prometheus Metrics**: [http://localhost:8000/metrics](http://localhost:8000/metrics)

---

## 📡 Key API Endpoints

### Recovery Agent
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/webhooks/payment` | Trigger recovery simulation |
| `POST` | `/api/webhooks/razorpay` | Production Razorpay webhook (HMAC-verified over raw bytes) |
| `GET` | `/api/agent/state/{case_id}` | Live LangGraph checkpoint state |
| `GET` | `/api/agent/node-latencies/{case_id}` | Per-node execution latencies |

### Simulation & Stored Batch Metrics
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/simulation/run?seed=42` | Run mass batch simulation (deterministic & stored in DB) |
| `POST` | `/api/simulation/demo` | 5 curated demo scenarios (seed=42) |
| `GET` | `/api/simulation/runs` | List persisted historical batch simulation reports |
| `GET` | `/api/simulation/status` | Live progress polling & latest persisted result |

### Reviews (HITL)
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/reviews` | List pending human reviews |
| `POST` | `/api/reviews/{id}/decision` | Approve or reject review (resumes graph execution) |

---

## 🧪 Test Suite

```bash
cd backend
pytest tests/ -v
```

### Verified Test Modules:
1. `tests/test_config.py` — Config validation & startup environment checks
2. `tests/test_webhooks.py` — HMAC-SHA256 signature verification & raw-body handling
3. `tests/test_policy_engine.py` — Deterministic R01–R09 rule matrix & safety guardrails
4. `tests/test_langgraph.py` — Multi-node state machine, checkpointing & streaming
5. `tests/test_recovery.py` — End-to-end payment recovery services
6. `tests/test_concurrency_and_hitl.py` — Concurrent webhook idempotency, HITL pause/resume & batch persistence

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
