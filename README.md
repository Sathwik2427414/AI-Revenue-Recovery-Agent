# RecoverAI — Autonomous AI Revenue Recovery Agent

> **Razorpay AI Buildathon 2026 — Track 03: AI Revenue Recovery**

RecoverAI is an autonomous AI revenue recovery agent designed to help merchants recover revenue lost through failed payments, payment abandonment, and other payment failures.

It combines a stateful LangGraph agent, deterministic financial guardrails, Human-in-the-Loop (HITL) review, Razorpay integration, payment verification, simulation, audit logging, and a responsive Next.js dashboard.

---

## 🏆 Buildathon Highlights

| Feature | Description |
|---|---|
| **LangGraph Agent** | Stateful multi-node AI recovery pipeline |
| **Revenue Risk Detection** | Identifies payments with recoverable revenue |
| **Recovery Strategy** | Selects the most appropriate recovery action |
| **Policy Engine** | Deterministic financial guardrails prevent unsafe AI actions |
| **Human-in-the-Loop** | High-risk cases are escalated for merchant approval |
| **Razorpay Integration** | Supports Razorpay test-mode webhook and payment workflows |
| **Payment Verification** | Recovery is confirmed only after payment status verification |
| **Idempotency** | Prevents duplicate recovery actions |
| **Audit Trail** | Records agent decisions, actions, policy results, and outcomes |
| **Simulation Mode** | Deterministic revenue recovery simulation for demonstrations |
| **Live Agent Console** | Displays agent activity and recovery workflow |
| **Analytics Dashboard** | Tracks revenue at risk, recovered revenue, recovery rate, and activity |

---

## 🎯 Problem

Merchants lose significant revenue when payments fail or customers abandon payment flows.

Common causes include:

- Temporary payment failures
- Bank declines
- Insufficient funds
- Expired payment methods
- Authentication failures
- Checkout abandonment
- Subscription renewal failures
- Repeated payment failures

Traditional payment systems usually stop at:

```text
Payment Failed
      ↓
Merchant Notification
      ↓
Manual Intervention
```

RecoverAI goes further.

It transforms payment failures into an autonomous recovery workflow:

```text
Payment Event
      ↓
Detect Revenue Risk
      ↓
Analyze Failure
      ↓
Select Recovery Strategy
      ↓
Apply Financial Guardrails
      ↓
Execute Recovery Action
      ↓
Verify Payment
      ↓
Measure Revenue Recovered
```

---

## 💡 Solution

RecoverAI analyzes payment events and customer context to determine whether failed revenue can be safely recovered.

The platform uses a hybrid approach:

**AI reasoning + deterministic financial policies + controlled execution + independent verification**

The LLM helps with contextual reasoning and strategy selection, while deterministic systems control financial authorization, retry limits, idempotency, and final revenue accounting.

---

## 🗺️ Architecture

```mermaid
flowchart TD

    subgraph Client["Client and Gateway Ingestion"]
        UI["Next.js Dashboard"]
        RZP["Razorpay Gateway and Webhooks"]
    end

    subgraph Backend["FastAPI Backend"]

        API["API Routers and Middleware"]

        subgraph Agent["LangGraph Recovery Agent"]

            N1["1. Normalize Event"]
            N2["2. Customer Context"]
            N3["3. Risk Detector"]
            N4["4. Failure Analyzer"]
            N5["5. Strategy Selector"]
            N6["6. Policy Engine"]
            H{"HITL Gate"}
            PAUSE["Human Review"]
            N7["7. Action Executor"]
            N8["8. Payment Verification"]
            N9["9. Outcome Recorder"]

            N1 --> N2
            N2 --> N3
            N3 --> N4
            N4 --> N5
            N5 --> N6
            N6 --> H

            H -->|Needs Review| PAUSE
            PAUSE -->|Approved| N7
            H -->|Approved| N7
            H -->|Blocked| N9

            N7 --> N8
            N8 --> N9
        end

        subgraph Data["Data and Observability"]
            DB[("PostgreSQL or SQLite")]
            METRICS["Prometheus Metrics"]
            AUDIT["Audit Logs"]
        end
    end

    UI <-->|REST and SSE| API
    RZP -->|Webhook| API
    API --> Agent
    Agent <--> DB
    Agent --> METRICS
    Agent --> AUDIT
```

---

## 🤖 Agent Workflow

RecoverAI uses a stateful multi-node LangGraph workflow instead of a single unrestricted LLM call.

### 1. Normalize Event

Validates and normalizes the incoming payment event.

### 2. Customer Context

Retrieves customer and transaction history.

Examples:

- Customer lifetime value
- Successful payments
- Failed payments
- Previous recovery outcomes
- Subscription status
- Previous recovery attempts

### 3. Risk Detector

Calculates:

- Recovery probability
- Revenue at risk
- Expected recoverable value
- Recovery priority

Example:

```text
Revenue at Risk: ₹2,499
Recovery Probability: 87%
Expected Recoverable Value: ₹2,174
Priority: HIGH
```

### 4. Failure Analyzer

Classifies payment failures.

Examples:

```text
TEMPORARY_DECLINE
INSUFFICIENT_FUNDS
EXPIRED_PAYMENT_METHOD
AUTHENTICATION_FAILURE
CHECKOUT_ABANDONMENT
NETWORK_TIMEOUT
UNKNOWN
```

### 5. Strategy Selector

Selects an appropriate recovery strategy.

Possible strategies:

```text
Retry Payment
Delayed Retry
Create Payment Link
Send Payment Reminder
Request Payment Method Update
Human Escalation
No Action
```

### 6. Policy Engine

Every proposed action passes through deterministic financial guardrails.

The AI cannot bypass these rules.

### 7. Human-in-the-Loop Gate

High-risk cases are escalated for merchant review.

```text
AI Decision
     ↓
Policy Check
     ↓
Low Risk → Execute
High Risk → Human Review
```

### 8. Action Executor

Executes only policy-approved recovery actions through the payment-provider abstraction.

### 9. Payment Verification

The system checks the final payment status after the action.

A transaction is not considered recovered until the payment state has been independently verified.

### 10. Outcome Recorder

Stores:

- Final payment state
- Recovered amount
- Agent decision
- Policy result
- Action result
- Audit event

---

## 📊 Revenue Recovery Metrics

RecoverAI focuses on measurable financial outcomes.

### Revenue at Risk

Total eligible failed or abandoned payment value.

### Revenue Recovered

Total value of payments successfully recovered.

### Recovery Rate

```text
Revenue Recovered
----------------- × 100
Revenue At Risk
```

### Expected Recoverable Value

```text
Revenue At Risk × Recovery Probability
```

This helps prioritize transactions that have the highest expected recoverable value.

---

## 🛡️ Policy Engine

The LLM never receives unrestricted control over financial operations.

| Rule | Trigger | Decision |
|---|---|---|
| **R01** | Action is not in allowlist | `BLOCK` |
| **R02** | Payment is already recovered | `BLOCK` |
| **R03** | Fraud is suspected | `HUMAN_REVIEW` |
| **R04** | Maximum recovery attempts reached | `HUMAN_REVIEW` |
| **R05** | Retry limit reached | `BLOCK` |
| **R06** | High-value automated retry | `HUMAN_REVIEW` |
| **R07** | Automated refund requested | `BLOCK` |
| **R08** | Unauthorized payment-method modification | `BLOCK` |
| **R09** | High-value transaction with fraud indicators | `HUMAN_REVIEW` |

---

## 👤 Human-in-the-Loop

RecoverAI knows when it should not act autonomously.

Example:

```text
Transaction Amount: ₹85,000
Recovery Probability: 42%
Previous Failures: 4

Decision:
HUMAN REVIEW REQUIRED
```

The merchant can review the proposed action and approve or reject it.

---

## 🔐 Security and Safety

RecoverAI uses multiple layers of protection:

- Deterministic policy enforcement
- Action allowlists
- Retry limits
- Idempotency protection
- Payment verification
- Human review escalation
- HMAC-SHA256 webhook verification
- Backend-only payment credentials
- Structured audit logging
- Controlled agent tool execution

The system does not allow unrestricted automated financial actions.

---

## 💳 Razorpay Integration

RecoverAI supports Razorpay test-mode integration.

Configure the required environment variables in `.env`:

```env
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=
```

For local development and demonstrations, enable the mock provider:

```env
MOCK_PAYMENT_PROVIDER=true
```

The mock provider follows the same internal payment-provider interface so the complete recovery workflow can be demonstrated without live payment credentials.

**Never commit real API keys, secrets, or `.env` files to GitHub.**

---

## 🔄 Example Recovery

Suppose a subscription payment fails:

```text
Customer: Rahul Sharma
Amount: ₹2,499
Failure: Temporary Bank Decline
Previous Successful Payments: 11
Previous Failed Payments: 1
```

RecoverAI analyzes the transaction:

```text
Recovery Probability: 87%
Revenue at Risk: ₹2,499
Strategy: Retry Payment
```

The policy engine evaluates the action:

```text
Policy Decision: APPROVED
```

The action executes.

The payment is then independently verified:

```text
Payment Status: SUCCESS
Revenue Recovered: ₹2,499
```

The dashboard updates the merchant's recovery metrics.

---

## 🔄 End-to-End Recovery Workflow

```text
Payment Failure
      ↓
Revenue Risk Detection
      ↓
Customer Context
      ↓
Failure Analysis
      ↓
Recovery Probability
      ↓
Strategy Selection
      ↓
Policy and Guardrail Check
      ↓
Human Review if Required
      ↓
Recovery Action
      ↓
Payment Verification
      ↓
Revenue Recovered
      ↓
Audit and Analytics
```

---

## 📈 Dashboard

The RecoverAI dashboard provides a real-time merchant view of revenue recovery.

Key metrics include:

- Revenue at Risk
- Revenue Recovered
- Recovery Rate
- Successful Recoveries
- Recovery Attempts
- Human Reviews
- Agent Activity
- Recovery Trends

The transaction explorer allows merchants to inspect individual recovery cases.

---

## 🤖 Agent Operations Console

The Agent Operations page displays live agent activity.

Example:

```text
Payment failure detected
        ↓
Customer context loaded
        ↓
Recovery probability calculated
        ↓
Strategy selected
        ↓
Policy approved
        ↓
Recovery action executed
        ↓
Payment verified
        ↓
₹2,499 recovered
```

---

## 📜 Audit Trail

Every important recovery event is recorded.

Example:

```text
17:42:03
Payment failure detected

17:42:04
Risk analysis completed

17:42:04
Recovery strategy selected: Retry Payment

17:42:04
Policy decision: APPROVED

17:42:05
Recovery action executed

17:42:07
Payment verification: SUCCESS

17:42:07
Revenue recovered: ₹2,499
```

This provides traceability for merchant operations.

---

## 🧪 Simulation Mode

RecoverAI includes a deterministic simulation mode for demonstrating revenue recovery at scale.

Example output:

```text
Payments Analyzed: 100
Revenue at Risk: ₹3,42,800
Recovery Attempts: 51
Successful Recoveries: 38
Revenue Recovered: ₹1,84,600
Recovery Rate: 53.8%
```

Simulation results are persisted so they can be inspected through the dashboard and API.

---

## 📡 Key API Endpoints

### Recovery Agent

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/webhooks/payment` | Trigger recovery simulation |
| `POST` | `/api/webhooks/razorpay` | Process Razorpay webhook |
| `GET` | `/api/agent/state/{case_id}` | Retrieve agent state |
| `GET` | `/api/agent/node-latencies/{case_id}` | Retrieve node execution latencies |

### Simulation

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/simulation/run?seed=42` | Run deterministic batch simulation |
| `POST` | `/api/simulation/demo` | Run curated demo scenarios |
| `GET` | `/api/simulation/runs` | List stored simulation reports |
| `GET` | `/api/simulation/status` | Get latest simulation status |

### Human Review

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/reviews` | List pending human reviews |
| `POST` | `/api/reviews/{id}/decision` | Approve or reject a review |

---

## 🧪 Test Suite

Run backend tests using:

```bash
cd backend
pytest tests/ -v
```

### Test Modules

1. `tests/test_config.py` — Configuration validation
2. `tests/test_webhooks.py` — Webhook signature verification
3. `tests/test_policy_engine.py` — Policy and safety rules
4. `tests/test_langgraph.py` — Agent state machine and checkpointing
5. `tests/test_recovery.py` — Recovery services
6. `tests/test_concurrency_and_hitl.py` — Idempotency, concurrency, and HITL workflows

---

## 🚀 Quick Start

### Option A — Automated Demo

#### Linux / macOS

```bash
./scripts/demo.sh
```

#### Windows PowerShell

```powershell
.\scripts\demo.ps1
```

### Option B — Docker Compose

Create a local environment file:

```bash
cp .env.example .env
```

Start the application:

```bash
docker compose up --build
```

Application URLs:

```text
Dashboard:
http://localhost:3000

API Documentation:
http://localhost:8000/docs

Metrics:
http://localhost:8000/metrics
```

---

## 📁 Project Structure

```text
recoverai/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   └── lib/
│
├── backend/
│   ├── api/
│   ├── agents/
│   ├── database/
│   ├── models/
│   ├── policies/
│   ├── providers/
│   ├── schemas/
│   ├── services/
│   └── tests/
│
├── docs/
├── scripts/
├── .env.example
├── .gitignore
├── docker-compose.yml
├── LICENSE
└── README.md
```

---

## 🧠 Technology Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS

### Backend

- Python
- FastAPI
- SQLAlchemy
- PostgreSQL / SQLite

### AI and Agents

- LangGraph
- LLM provider abstraction
- Stateful agent workflow
- Deterministic scoring
- Policy-based decision making

### Payments

- Razorpay Test APIs
- Mock Payment Provider

### Observability

- Server-Sent Events
- Prometheus metrics
- Structured audit logs

---

## 🎯 Why RecoverAI?

Most payment systems stop at:

> **"Payment failed."**

RecoverAI asks:

> **"Can this revenue be safely recovered, what is the best recovery action, and did the action actually recover the money?"**

The system turns payment failure detection into a measurable autonomous revenue recovery workflow.

---

## 🏆 Buildathon Objective

RecoverAI is designed for the **Razorpay AI Buildathon — AI Revenue Recovery track**.

The project demonstrates how agentic AI can:

1. Detect revenue at risk
2. Understand the reason behind payment failure
3. Prioritize recovery opportunities
4. Select an appropriate recovery strategy
5. Execute bounded financial actions
6. Verify the actual payment outcome
7. Measure recovered revenue
8. Escalate risky decisions to humans

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
