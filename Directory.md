# Project B — Project Directory

Suggested repository layout for the whole of Predictive Maintenance with Historical Failure Retrieval. This is a plan, not a generated codebase.

```text
predictive-maintenance/
├── backend/                        # Member 4
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                 # FastAPI app and router registration
│   │   ├── config.py               # Environment settings and alert thresholds
│   │   ├── database.py             # SQLAlchemy engine and sessions
│   │   ├── api/                    # health, machines, alerts, replay, settings, websocket
│   │   ├── models/                 # PostgreSQL ORM entities
│   │   ├── schemas/                # Pydantic request, response and event contracts
│   │   ├── services/
│   │   │   ├── replay_service.py
│   │   │   ├── alert_service.py
│   │   │   ├── health_service.py   # Adapter to ml/
│   │   │   ├── rag_service.py      # Adapter to rag/
│   │   │   └── stream_manager.py
│   │   └── repositories/           # Database queries
│   ├── alembic/                    # Database migrations
│   ├── alembic.ini
│   ├── tests/                      # API, replay, WebSocket, alert and integration tests
│   ├── requirements.txt
│   └── Dockerfile
├── ml/                             # Members 1 and 2
│   ├── preprocessing/              # Sensor filtering, normalisation, windows, RUL labels
│   ├── training/                   # Gradient boosting, 1D-CNN/GRU, autoencoder
│   ├── inference/                  # RUL, anomaly score, embedding, sensor attribution
│   ├── evaluation/                 # RMSE, C-MAPSS score, alert metrics, ablations
│   ├── tests/                      # Includes the engine-split leakage test
│   ├── model_card.md
│   └── requirements.txt
├── rag/                            # Member 3
│   ├── indexing/                   # Episode embeddings into Chroma or FAISS
│   ├── retrieval/                  # Cosine top 5, one result per engine
│   ├── explainer/                  # Fixed prompt template and citation checks
│   ├── records/                    # Synthetic maintenance records
│   ├── evaluation/                 # Precision@5 and faithfulness review
│   ├── tests/
│   └── requirements.txt
├── frontend/                       # Member 5
│   ├── src/
│   │   ├── pages/                  # Fleet, MachineDetail, AlertExplanation, AlertHistory
│   │   ├── components/             # Replay controls, charts, evidence panel
│   │   ├── api/                    # REST and WebSocket clients
│   │   └── types/                  # Payload types matching backend schemas
│   ├── tests/
│   ├── package.json
│   └── Dockerfile
├── data/
│   └── README.md                   # Dataset download and setup
├── artifacts/                      # Trained models and vector index (not in Git)
├── docs/                           # Member 6 coordinates
│   ├── Specification.md
│   ├── Directory.md
│   ├── ProjectFlowchartAndDirectory.md
│   ├── test_plan.md
│   ├── evaluation_report.md
│   ├── report/
│   └── demo_script.md
├── .github/workflows/ci.yml        # Member 6
├── compose.yaml
├── .env.example
├── .gitignore
└── README.md
```

## Ownership

| Member | Role | Main folders | Main deliverable |
|---|---|---|---|
| 1 | ML lead (sequence models) | `ml/preprocessing`, `ml/training`, `ml/inference` | Trained RUL model and model card |
| 2 | ML engineer (anomaly and evaluation) | `ml/training`, `ml/evaluation` | Evaluation report |
| 3 | Retrieval and RAG engineer | `rag/` | Retrieval service |
| 4 | Backend engineer | `backend/`, `compose.yaml` | Deployed API |
| 5 | Frontend engineer | `frontend/` | Working UI |
| 6 | Integration, QA and documentation lead | `docs/`, `.github/` | Test suite and final report |

## Interfaces between folders

| From | To | What is passed |
|---|---|---|
| `backend` | `ml` | A window of about 30 cycles for one engine |
| `ml` | `backend` | RUL, anomaly score, embedding, top 5 changed sensors |
| `backend` | `rag` | Embedding and top sensors, on a new alert only |
| `rag` | `backend` | Five similar episodes, synthetic records, cited note |
| `backend` | `frontend` | REST responses and WebSocket events |

Training and online inference must use the same preprocessing code and saved normalisation values.

## Setup notes

- PostgreSQL holds application data; Chroma or FAISS holds episode embeddings.
- Docker Compose runs the frontend, backend and PostgreSQL locally.
- Keep credentials in environment variables. Exclude `.env`, raw datasets, `artifacts/` and `node_modules/` from Git.
- The layout is a proposal. `ml/` and `rag/` are shown as packages the backend calls through adapters; they can become separate containers if the team prefers.
