# AI-DEVOPS-INCIDENT-ASSISTANT

> **From crash to root cause in minutes, not hours.**
> An AI-assisted watcher that detects production incidents in Kubernetes, diagnoses the likely root cause, recommends a fix, and asks a human to approve it before anything is applied.

---

## 📌 Overview

When a production system breaks — a container crashes, a pod gets OOMKilled, an e-commerce checkout starts failing — engineers are flooded with alerts across server logs, application logs, database logs, and monitoring dashboards. Manually correlating all of this to find the root cause typically takes **30–60 minutes**, often at the worst possible hour.

**AI DevOps Incident Assistant** closes that gap. It watches your Kubernetes cluster in real time (or accepts uploaded logs for post-incident analysis), uses an LLM to explain *what* broke and *why* in plain language, proposes a fix — and waits for a human to approve before touching production.

Think of it like a car's check-engine light: it tells you exactly what's wrong and how to fix it, but it still asks *"should I go ahead?"* before doing anything.

---

## 🎯 The Problem

- Hundreds of alerts fire simultaneously across multiple tools during an incident
- Engineers manually cross-reference logs across 5+ dashboards to find root cause
- Kubernetes failures (CrashLoopBackOff, OOMKilled) require digging through pod logs, often at 2 AM
- Fully autonomous remediation without human review risks making outages worse

## 💡 The Solution

A shared AI diagnosis engine reached through **two entry points**:

1. **Live detection** — a lightweight agent watches the Kubernetes Events API and reacts to crashes in real time
2. **Log upload / connector mode** — the same engine accepts uploaded logs or connects to existing monitoring tools, covering failures outside the cluster (app/DB layer)

```
Watch → Detect → Diagnose → Investigate → Approve → Act → Report
```

| Stage | What happens |
|---|---|
| **Watch** | Monitor pods/services for crashes, restarts, resource spikes (or ingest uploaded logs) |
| **Detect** | Flag the anomaly against normal baseline behavior |
| **Diagnose** | LLM explains the likely root cause in plain language |
| **Investigate** | Agent pulls logs, metrics, and past-incident context for supporting evidence |
| **Approve** | Human reviews the suggested fix — nothing executes automatically |
| **Act** | Only the exact approved action runs, via a narrowly-scoped service account |
| **Report** | Incident summary auto-drafted for the postmortem record |

---

## 🏗️ Architecture

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  Containers   │   │    CI/CD      │   │ Cloud/Network │   │ App/Database │
│ Docker, K8s   │   │ Jenkins, GHA  │   │  AWS, CDN     │   │  APM, DB logs│
└──────┬───────┘   └──────┬───────┘   └──────┬───────┘   └──────┬───────┘
       └──────────────────┴──────────────────┴──────────────────┘
                                   │
                         ┌─────────────────────┐
                         │  AI Correlation      │
                         │  Engine (LLM +       │
                         │  incident memory)    │
                         └──────────┬──────────┘
                                    │
                         ┌─────────────────────┐
                         │  Root cause & fix    │
                         │  suggestion          │
                         └──────────┬──────────┘
                                    │
                         ┌─────────────────────┐
                         │  Human approval UI   │
                         │  (approve / reject)  │
                         └─────────────────────┘
```

The system is deployed **entirely inside the client's own Kubernetes cluster** (like installing a monitoring agent) — there is no central hosted service that sees data from multiple clusters.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Local cluster | Kind / Minikube |
| Detection | Python + `kubernetes` client (Events API) |
| Diagnosis / reasoning | Claude API |
| Investigation agent | LangGraph (multi-step tool-calling) |
| Incident memory | Chroma (vector DB for similar-past-incident retrieval) |
| Human review UI | Streamlit |
| Remediation | `kubectl` via a narrowly-scoped ServiceAccount (RBAC) |
| Metrics (optional) | Prometheus + Grafana |
| Persistence | SQLite / PostgreSQL |

---

## ⚙️ Getting Started

### Prerequisites
- Python 3.10+
- Docker
- [Kind](https://kind.sigs.k8s.io/) or [Minikube](https://minikube.sigs.k8s.io/)
- An Anthropic API key ([console.anthropic.com](https://console.anthropic.com))

### Installation

```bash
# Clone the repo
git clone https://github.com/<your-username>/ai-devops-incident-assistant.git
cd ai-devops-incident-assistant

# Create a local cluster
kind create cluster --name incident-assistant-demo

# Install dependencies
pip install -r requirements.txt

# Set your API key
export ANTHROPIC_API_KEY="your-key-here"

# Deploy the RBAC-scoped watcher into the cluster
kubectl apply -f k8s/rbac.yaml
kubectl apply -f k8s/watcher-deployment.yaml

# Launch the human-review dashboard
streamlit run app/dashboard.py
```

### Try it out

```bash
# Simulate a crash (e.g., a pod that exceeds its memory limit)
kubectl apply -f demo/oom-crash-pod.yaml

# Watch the dashboard — a diagnosis should appear within seconds
```

---

## 📂 Project Structure

```
.
├── watcher/              # Kubernetes event watcher (detection layer)
├── engine/               # LLM diagnosis + LangGraph investigation agent
├── memory/               # Chroma-based incident history & retrieval
├── app/                  # Streamlit dashboard (human-in-the-loop UI)
├── k8s/                  # RBAC manifests, Helm chart for deployment
├── demo/                 # Sample failure scenarios for testing
└── docs/                 # Research notes, architecture diagrams
```

---

## 🔍 Use Cases

- Kubernetes pod crash diagnosis (OOMKilled, CrashLoopBackOff)
- E-commerce peak-traffic incident triage
- CI/CD deployment failure remediation
- On-call engineer copilot
- Database bottleneck detection
- Auto-drafted incident postmortems

---

## 🚧 Roadmap / Future Work

- [ ] eBPF-based observability (e.g., Pixie) for predictive detection before a crash occurs
- [ ] Confidence scoring on AI diagnoses
- [ ] Slack/Discord alert integration
- [ ] Support for non-Kubernetes environments via a pluggable log-adapter layer
- [ ] Multi-node cluster testing

---

## 📚 Research Foundation

This project is grounded in recent AIOps and LLM-based incident response research, including:

- Ahmed et al., *Recommending Root-Cause and Mitigation Steps for Cloud Incidents Using LLMs*, ICSE 2023
- Almodovar et al., *LogFiT: Log Anomaly Detection Using Fine-Tuned Language Models*, IEEE TNSM 2024
- *Automatic Root Cause Analysis via LLMs for Cloud Incidents (ARGUS)*, EuroSys 2024
- *A Survey of AIOps in the Era of Large Language Models*, ACM Computing Surveys 2025
- *Intelligent Root Cause Analysis and Autonomous Recovery in Kubernetes Using ML and LLMs (KubeHealer)*, 2026

Full reference list in [`docs/references.md`](docs/references.md).

---

## ⚠️ Safety Design

- **No blind automation** — every remediation action requires explicit human approval
- **Least-privilege RBAC** — read-only permissions for detection; write access scoped only to specific, pre-approved actions
- **Full audit trail** — every incident is logged with its diagnosis, the action taken, and who approved it

---

## 👤 Author

**Sahil** — Third Year Computer Engineering Student
Built as an academic project exploring applied AIOps and LLM-based incident response.

## 📄 License

MIT License — see [`LICENSE`](LICENSE) for details.
