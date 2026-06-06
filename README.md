# AI Analytics Platform

> **Enterprise-grade AI Analytics Platform** — natural language to SQL, agentic workflows, RAG pipelines, security scanning, observability, and Kubernetes deployment. Built by an AI Platform Engineer targeting FAANG-level production systems.

![CI](https://github.com/keerthireddy/ai-analytics-platform/actions/workflows/ci.yml/badge.svg)
![Security](https://github.com/keerthireddy/ai-analytics-platform/actions/workflows/semgrep.yml/badge.svg)
![Docker](https://img.shields.io/badge/docker-ready-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## What this is

Most AI projects are chatbots. This is not a chatbot.

This is a production-grade AI analytics platform that lets business users query data in plain English, get root cause analysis from autonomous agents, and receive explainable insights from dashboards — all backed by enterprise security controls, evaluation frameworks, and full observability.

**Built for:**
- Analytics teams that want AI-powered insights without writing SQL
- Engineering teams that need a reference architecture for secure, production AI systems
- Anyone who wants to see how LLMs, agents, RAG, and data engineering fit together in one real system

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        User Interface                        │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                    FastAPI Backend                           │
│              (REST API + WebSocket streaming)                │
└──────┬──────────────────┬──────────────────┬────────────────┘
       │                  │                  │
┌──────▼──────┐  ┌────────▼───────┐  ┌──────▼──────────────┐
│  LangGraph  │  │   RAG Engine   │  │   Security Layer    │
│   Agents    │  │  (pgvector +   │  │  SAST · DAST · SCA  │
│  NL→SQL     │  │   reranking)   │  │  Prompt injection   │
│  RCA Agent  │  │                │  │  RBAC · Audit logs  │
│  Report     │  └────────────────┘  └─────────────────────┘
│  Dashboard  │
└──────┬──────┘
       │
┌──────▼──────────────────────────────────────────────────────┐
│                      Data Layer                              │
│         PostgreSQL · Redshift · Snowflake · Redis            │
└─────────────────────────────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────────────────────┐
│                   Observability Layer                        │
│           OpenTelemetry · LangSmith · Grafana               │
└─────────────────────────────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────────────────────┐
│                   Deployment Layer                           │
│              Docker · Kubernetes · AWS ECS/EKS              │
└─────────────────────────────────────────────────────────────┘
```

---

## Features

### 🤖 AI Agents (LangGraph)
- **NL→SQL Agent** — translate plain English questions into validated SQL queries
- **Dashboard Explainer** — upload a screenshot, get trends, anomalies, and KPIs explained
- **Root Cause Analysis Agent** — investigate metric drops by dimension (region, product, cohort)
- **Report Agent** — auto-generate business reports from query results

### 🔍 Enterprise RAG
- Hybrid retrieval (semantic + keyword)
- Reranking with cross-encoders
- Role-based document access control
- Metadata filtering by user permissions

### 🔒 Security
- **SAST** — Semgrep + CodeQL on every PR
- **DAST** — OWASP ZAP scans on deployed app
- **SCA** — Dependabot + Trivy for vulnerable dependencies
- **Secrets scanning** — no credentials ever committed
- **Prompt injection defense** — input filtering and prompt isolation
- **RBAC** — role-based access to data, agents, and endpoints
- **Audit logs** — every query and agent action logged

### 📊 Evaluation
- Ragas metrics (faithfulness, answer relevancy, context recall)
- DeepEval integration
- LangSmith tracing on all agent runs
- Hallucination detection

### 🔭 Observability
- OpenTelemetry traces on every request
- Latency, cost-per-query, and token usage metrics
- Grafana dashboards for ops teams
- Alerting on degraded accuracy

### ☁️ Deployment
- Docker Compose for local development
- Kubernetes manifests (pods, services, ingress, HPA)
- AWS ECS/EKS deployment with CloudWatch
- GitHub Actions CI/CD pipeline

---

## Tech Stack

| Layer | Technology |
|---|---|
| API | FastAPI, Python 3.11 |
| Agents | LangGraph, LangChain |
| LLM | OpenAI GPT-4o, GPT-4o-mini (cost routing) |
| RAG | pgvector, OpenAI embeddings, cross-encoder reranking |
| Database | PostgreSQL, Redis |
| Security | Semgrep, CodeQL, OWASP ZAP, Trivy, Dependabot |
| Evaluation | Ragas, DeepEval, LangSmith |
| Observability | OpenTelemetry, Grafana, Prometheus |
| Deployment | Docker, Kubernetes, AWS ECS/EKS |
| CI/CD | GitHub Actions |

---

## Getting Started

### Prerequisites
- Docker + Docker Compose
- Python 3.11+
- OpenAI API key

## Project Roadmap

This platform is being built in public over 16 weeks (Jun–Oct 2026).

| Week | Milestone | Status |
|---|---|---|
| 0 | Repo setup · FastAPI · Docker · GitHub Actions · SAST | ✅ Done |
| 1 | NL→SQL agent with LangGraph | 🔄 In progress |
| 2 | Dashboard explainer agent (vision model) | ⬜ Upcoming |
| 3 | Root cause analysis agent | ⬜ Upcoming |
| 4 | Enterprise RAG with RBAC | ⬜ Upcoming |
| 5 | Evaluation framework (Ragas + DeepEval) | ⬜ Upcoming |
| 6 | Observability with OpenTelemetry + Grafana | ⬜ Upcoming |
| 7 | DAST scanning with OWASP ZAP | ⬜ Upcoming |
| 8 | Multi-agent orchestration | ⬜ Upcoming |
| 9–10 | Kubernetes + AWS deployment | ⬜ Upcoming |
| 11–12 | Security hardening + RBAC + audit logs | ⬜ Upcoming |
| 13–16 | Cost optimization · personal site · open source | ⬜ Upcoming |

Follow along on [Medium](https://medium.com/@keerthireddysure) for weekly write-ups on what I'm building and why.

---

## Blog Series

Weekly articles published alongside this build:

1. [Why most AI projects fail in production](#) *(coming Week 1)*


## Contributing

This is an active personal build — PRs and issues welcome, especially around:
- Security improvements
- Evaluation metrics
- Alternative LLM integrations
- Performance optimizations

---

## Author

**Keerthi Reddy** — AI Platform Engineer  
Analytics + LLMs + Security + Cloud  

[LinkedIn](https://www.linkedin.com/in/keerthireddysure/) · [Medium](https://medium.com/@keerthireddysure) 

---

## License

MIT — use it, fork it, build on it.
