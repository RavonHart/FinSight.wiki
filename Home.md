Welcome to the FinSight wiki!
# 🏛️ Welcome to the FinSight Documentation Wiki

**FinSight** is an institutional-grade, multi-agent financial research, portfolio analytics, and investment education platform. It combines generative AI reasoning with calibrated structured evaluation, bank-grade deterministic math, and defense-in-depth security.

---

## 🧭 Navigation & Wiki Index

| Section | Description | Key Focus Areas |
| :--- | :--- | :--- |
| [🚀 Quickstart & Setup](#-getting-started) | Run the stack locally | Docker Compose, Environment Variables, Health Checks |
| [🏛️ System Philosophy](#-core-system-philosophy) | Design rules | Separation of concerns: LLMs vs. Jev vs. Deterministic Math |
| [📐 Architecture](#-system-architecture) | Topology & layout | Modular Monolith, Celery Workers, Redis, PostgreSQL + pgvector |
| [🧠 Autonomous Research](#-autonomous-research-engine) | LangGraph agent flow | State machines, tool execution, live SSE streaming |
| [⚖️ Jev / TypeSafe AI](#️-typesafe-system-one-judgment-layer) | Structured evaluations | Bias auditing, confidence scoring, confidence routing |
| [📊 Portfolio & Risk Engine](#-portfolio--valuation-engine) | Bank-grade math | Decimal precision, Sharpe ratio, Max Drawdown, allocations |
| [📈 Forward Simulations](#-forward-simulations) | Wealth projections | Monte Carlo pathways, compound growth, fee drag |
| [🎓 Financial Academy](#-financial-learning-academy) | Interactive education | 5-tier curriculum, interactive quizzes, Socratic AI Tutor |
| [🛡️ Security & Compliance](#️-security--compliance-audit-packager) | Enterprise isolation | PostgreSQL Row-Level Security (RLS), SHA-256 audit packs |

---

## ⚡ Core System Philosophy

FinSight operates under an immutable architectural principle:

> 🧠 **LLMs Reason and Synthesize** &nbsp;⟷&nbsp; ⚖️ **Jev Evaluates and Validates** &nbsp;⟷&nbsp; 🔢 **Deterministic Code Computes**

1. **LLMs Reason & Synthesize**: OpenAI GPT-4o decomposes research queries, formulates analytical plans, and drafts narrative syntheses.
2. **TypeSafe System One (Jev) Validates**: Structured judgment endpoints audit claims, detect cognitive biases (Confirmation Bias, Recency Bias), and score confidence levels.
3. **Deterministic Math Computes**: All financial calculations (IRR, CAGR, Sharpe ratio, Max Drawdown, compound interest) use Python's `Decimal` module (`ROUND_HALF_UP`). Floating-point arithmetic is strictly prohibited in valuation code.
4. **Verifiable External Evidence**: Research claims require grounded citations from real-time quotes (Yahoo Finance), web research tools, and local pgvector embeddings.
5. **Human Decision Sovereignty**: FinSight is strictly an informational and educational platform. It contains no execution endpoints and never holds custody of user funds.

---

## 📐 System Architecture

FinSight is built as a production-style modular monolith containerized across 6 coordinated microservices:

```text
                                  +-------------------+
                                  | Next.js 14 Web App|
                                  |  (Port 3000)      |
                                  +---------+---------+
                                            | REST & SSE Streams
                                            v
                                  +-------------------+
                                  | FastAPI Gateway   |
                                  |  (Port 8000)      |
                                  +----+--------+-----+
                                       |        |
             +-------------------------+        +--------------------------+
             |                                                             |
             v                                                             v
+--------------------------+                                 +---------------------------+
| PostgreSQL 16 + pgvector |                                 | Redis 7 Broker & Cache    |
| (RLS Tenant Isolation)   |                                 | (Port 6379)               |
+--------------------------+                                 +-------------+-------------+
                                                                           | Tasks & Pub/Sub
                                                             +-------------+-------------+
                                                             |                           |
                                                             v                           v
                                                   +------------------+        +-------------------+
                                                   | Celery Worker    |        | Celery Beat       |
                                                   | (LangGraph Flow) |        | (Scheduled Scans) |
                                                   +------------------+        +-------------------+
🚀 Getting Started
Prerequisites
[Docker Desktop](https://www.docker.com/products/docker-desktop/) (running)
Git
1. Clone & Configure
bash
git clone https://github.com/RavonHart/FinSight.git
cd FinSight
cp .env.example .env
Set your API keys inside .env:

dotenv
OPENAI_API_KEY=sk-proj-...
JEV_API_KEY=typesafe_...
2. Boot the Cluster
bash
docker compose up --build -d
3. Verify Health
Run the deep readiness probe:

bash
curl http://localhost:8000/health/ready
When healthy, navigate to http://localhost:3000 in your browser.

📚 Key Modules Overview
🧠 Autonomous Research Engine
Dispatches asynchronous jobs through Celery.
LangGraph cycles through planner, tool_executor, and synthesizer states.
Redis SSE publishes live thoughts and tool results directly to the user's browser.
Evidence Provenance links quantitative claims to source URLs and timestamps.
⚖️ TypeSafe System One Judgment Layer
Direct HTTP integration with https://api.typesafe.ai/v1/systemone.
Dual-evaluator structure assesses bias and quantitative conviction before reports reach users.
Built-in circuit breakers with local deterministic fallbacks for high resilience.
📊 Portfolio & Valuation Engine
Bank-grade calculation of portfolio weights, cost bases, and returns.
Risk analytics: Annualized Sharpe ratio, historical Maximum Drawdown (MDD), and asset class breakdowns.
📈 Forward Simulations
Deterministic compound growth calculations with inflation adjustments.
Compounding fee drag visualization demonstrating wealth erosion from high MERs.
Probabilistic Monte Carlo pathways (5th, 25th, 50th, 75th, 95th percentiles).
🎓 Financial Learning Academy
5 comprehensive learning tracks from basic cash flows to advanced options & hedging.
Dynamic quizzes with immediate answer rationales and module mastery tracking.
Interactive Socratic AI Tutor for on-demand concept clarification.
🛡️ Security & Compliance Audit Packager
Defense-in-depth Row-Level Security (RLS) enforced at the database level.
Formal logging of advisory refusals as legal proof of boundary enforcement.
Cryptographic SHA-256 tamper-evident export and verification endpoints.
📄 Legal & Compliance Disclaimer
FinSight is an educational, research, and simulation platform. It does not provide personalized investment advice, act as a fiduciary or registered investment advisor, execute financial transactions, or hold custody of user funds. All research outputs, forward projections, and simulations are generated strictly for educational and informational purposes.