# Predictive Maintenance with Historical Failure Retrieval

A monitoring dashboard that estimates the remaining useful life (RUL) of a machine from its sensor stream, raises an alert when health drops, and explains the alert using similar past degradation episodes.

> **Status:** planning. No code exists yet. Commands below describe the intended setup.

## Problem

Unplanned failures stop production. A bare remaining-life number gives maintenance staff no reason to act, and past failures are usually not searchable.

## How it works

1. A replay simulator streams recorded engine data cycle by cycle, standing in for live sensors.
2. The health model predicts RUL and an anomaly score.
3. When health crosses the alert threshold, the retriever finds the most similar past episodes (one per engine).
4. An LLM writes a short, cited alert note from those episodes, the most changed sensors and the attached maintenance records.
5. The operator sees the alert, the evidence and a suggested action.

Retrieval and the LLM run only on alerts, which keeps the system fast and cheap.

> **Synthetic data notice:** C-MAPSS has no real maintenance logs. All maintenance records are written by the team and must be labelled **synthetic** in the app, report and demo.

## Tech stack

| Layer | Choice |
|---|---|
| ML | Python, PyTorch, gradient boosting baseline |
| Backend | FastAPI, WebSocket |
| Database | PostgreSQL |
| Vector store | Chroma or FAISS |
| Frontend | React |
| Deployment | Docker |

## Data

| Dataset | Role |
|---|---|
| NASA C-MAPSS FD001 | Main training and test |
| NASA C-MAPSS FD003 | Second fault mode, generalisation |
| C-MAPSS FD002, FD004 | Stretch: six operating conditions |
| AI4I 2020 | Optional tabular baseline |
| Synthetic maintenance records | RAG source for suggested actions |

## Intended quick start

```bash
cp .env.example .env            # database URL, LLM key, thresholds
python ml/scripts/download_data.py
python -m ml.preprocess --subset FD001
python -m ml.train_rul --subset FD001
python -m ml.train_autoencoder --subset FD001
python -m ml.build_index --subset FD001
docker compose up --build       # API on :8000, dashboard on :5173
```

## Documentation

| File | Contents |
|---|---|
| [SPECIFICATION.md](SPECIFICATION.md) | Requirements, data, models, evaluation, plan, risks |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Components, data flow, API and database design |
| [FLOWCHART.md](FLOWCHART.md) | Project, pipeline and runtime flowcharts |
| [DIRECTORY.md](DIRECTORY.md) | Repository layout and ownership |

## Team

Six roles: ML lead (sequence models), ML engineer (anomaly and evaluation), retrieval and RAG engineer, backend engineer, frontend engineer, and integration, QA and documentation lead.
