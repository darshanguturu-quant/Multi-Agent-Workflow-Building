# Multi-Agent Workflow Building

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Architecture](https://img.shields.io/badge/Architecture-Hybrid%20Multi--Agent-green.svg)](#architecture--design-patterns)
[![License](https://img.shields.io/badge/License-Proprietary%20%2F%20Assignment-purple.svg)](#assignment-reference)

An end-to-end repository of production-grade autonomous agentic workflows designed for the **AIntropy AI/ML Researcher Assignment (Part 2 — Option 2: Multi-Agent Workflow Building)**. 

Each solution pairs a **deterministic action engine** with a **cognitive reasoning layer** (`claude -p` / LLM), protected by strict security guardrails, verification benchmarks, and automated report generators.

---

## Task Directory & Scope

This repository implements all 8 assignment tasks across dedicated project directories:

| Task # | Project Name | Directory | Primary Architectural Pattern |
| :---: | :--- | :--- | :--- |
| **09** | **Website Health Checker** | [`task-9-website-health-checker/`](./task-9-website-health-checker) / root | 4-Tier Hybrid: DNS/SSL/HTTP Socket Probers + Selective Playwright + Cognitive SRE Diagnoser |
| **10** | **Timecard Curator** | [`task-10-timecard-curator/`](./task-10-timecard-curator) | Hybrid Rules Engine + LLM Anomaly Resolver + Manager Escalation + Payroll Exporters |
| **11** | **Burn Rate Monitor** | [`task-11-burn-rate-monitor/`](./task-11-burn-rate-monitor) | Deterministic Financial Core (Pandas/OpenPyXL) + LLM Variance Interpretation & Alerts |
| **12** | **Conference & Events Tracker** | [`task-12-conference-events-tracker/`](./task-12-conference-events-tracker) | Scheduled Ingestion + Structured JSON Schema Extraction + SQLite Deduplication + Auto-Fill Gate |
| **13** | **Developer Video Generator** | [`task-13-developer-video-generator/`](./task-13-developer-video-generator) | Code AST/Doc Retrieval Engine + Storyboard Generator + MoviePy/Wav Synthesis (<60s Video) |
| **14** | **GitHub Documentation Agent** | [`task-14-github-documentation/`](./task-14-github-documentation) | Git Diff & AST Impact Analyzer + Claude Patch Generator + Human-in-the-Loop Validation Gate |
| **15** | **Legal Agreements Agent** | [`task-15-legal-agreements-agent/`](./task-15-legal-agreements-agent) | Local Contract Lifecycle (DocuSign Alternative) + Clause Risk Analyzer + Audit Logger |
| **16** | **Accounting Agent** | [`task-16-accounting-agent/`](./task-16-accounting-agent) | Double-Entry General Ledger + OFX/CSV Bank Ingestion + Automated Reconciliation Engine |

---

## Core Engineering Principles

1. **Reasoning Layer Decoupled from Action Layer**:
   - Deterministic calculations (payroll math, financial runway, socket latency, bank reconciliation) are strictly executed in verified Python code.
   - Cognitive layers (`claude -p`) provide anomaly triage, natural language drafting, unstructured schema extraction, and root-cause explanations.
2. **Comprehensive Security Guardrails**:
   - Pre-flight SSRF and DNS rebinding prevention blocking RFC 1918, loopback, and cloud IMDS (`169.254.169.254`).
   - Sensitive credential and token masking (`Authorization`, `Cookie`, `X-Api-Key`).
   - Human-in-the-Loop (HITL) gates before executing external actions (e.g., submitting conference applications, approving payroll, committing doc changes).
3. **Reproducibility & Grader Compliance**:
   - Every task includes an explicit `run.yaml` specifying dependencies, setup steps, and entrypoint CLI commands.
   - Comprehensive test suites (`pytest`) and scenario-based benchmark matrices.
   - Full documentation packages (`docs/` containing write-ups and 5-minute presentation slide outlines).

---

## Project Structure

```
Multi-Agent Workflow Building/
├── problem.md                         # Master assignment specification and reference URLs
├── run.yaml                           # Grader configuration for primary entrypoint
├── requirements.txt                   # Global Python dependencies
├── specs/                             # System specifications, architecture, and roadmap
├── src/                               # Primary application source (Task 9 orchestrator)
├── tests/                             # Unit tests, integration tests, and synthetic mock servers
├── docs/                              # Executive writeups and 5-minute presentation decks
│
├── task-9-website-health-checker/     # Dedicated Task 9 package
├── task-10-timecard-curator/          # Task 10: Timecard curation & payroll pipeline
├── task-11-burn-rate-monitor/         # Task 11: Burn rate, runway & headcount financial engine
├── task-12-conference-events-tracker/ # Task 12: Event discovery, CFP tracking & form autofiller
├── task-13-developer-video-generator/ # Task 13: Documentation-to-video synthesis pipeline
├── task-14-github-documentation/      # Task 14: Documentation drift detector & patch agent
├── task-15-legal-agreements-agent/    # Task 15: Document signing & legal risk analyzer
└── task-16-accounting-agent/          # Task 16: Bank feed ingestion & double-entry ledger
```

---

## Quickstart

### Prerequisites
- Python 3.10+
- `pip install -r requirements.txt`

### Running Individual Tasks

Each task subfolder is self-contained with its own `src/main.py`, `tests/`, `specs/`, and `run.yaml`.

#### Task 9: Website Health Checker
```bash
python src/main.py demo
pytest tests/ -v
```

#### Task 10: Timecard Curator
```bash
cd task-10-timecard-curator
python src/main.py --audit
pytest tests/ -v
```

#### Task 11: Burn Rate Monitor
```bash
cd task-11-burn-rate-monitor
python src/main.py --data data/financial_data.xlsx
pytest tests/ -v
```

#### Task 12: Conference and Events Tracker
```bash
cd task-12-conference-events-tracker
python src/main.py --discover
pytest tests/ -v
```

#### Task 13: Developer Video Generator
```bash
cd task-13-developer-video-generator
python src/main.py --repo . --output demo.mp4
pytest tests/ -v
```

#### Task 14: GitHub Documentation Agent
```bash
cd task-14-github-documentation
python src/main.py --audit
pytest tests/ -v
```

#### Task 15: Legal Agreements Agent
```bash
cd task-15-legal-agreements-agent
python src/main.py --verify-all
pytest tests/ -v
```

#### Task 16: Accounting Agent
```bash
cd task-16-accounting-agent
python src/main.py --reconcile
pytest tests/ -v
```

---

## Assignment Reference
- Official Assignment Specification: [problem.md](./problem.md)
