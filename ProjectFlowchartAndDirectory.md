# Project B — Project Flowchart and Directory

## 1. Offline pipeline: training and indexing

```mermaid
flowchart TD
    DATA[C-MAPSS FD001 and FD003] --> SPLIT[Split by engine ID]
    SPLIT --> PREP[Drop constant sensors, normalise, window, cap RUL]
    PREP --> BASE[Baseline: gradient boosting]
    PREP --> SEQ[Improved: 1D-CNN or GRU]
    PREP --> AE[Autoencoder on early-life windows]
    SEQ --> ART[(Model artifacts)]
    AE --> ART
    PREP --> EMB[Episode embeddings from autoencoder or GRU]
    ART --> EMB
    EMB --> VECTOR[(Vector store)]
    REC[Synthetic maintenance records] --> LINK[Link to episodes by fault mode and component]
    LINK --> VECTOR
    BASE --> EVAL[Evaluation and ablations]
    SEQ --> EVAL
    AE --> EVAL
    VECTOR --> EVAL
```

## 2. Runtime flow: replay, alert and explanation

```mermaid
flowchart TD
    UI[React dashboard] <-->|REST| API[FastAPI]
    API --> REPLAY[Replay controller]
    DATA[Held-out engine data] --> REPLAY
    REPLAY --> WINDOW[Preprocessing and sliding window]
    WINDOW --> ML[Health model: RUL and anomaly score]
    ML --> SAVE[Persist reading and prediction]
    SAVE --> DB[(PostgreSQL)]
    SAVE --> CHECK{New threshold crossing?}
    SAVE --> WS[WebSocket update]
    CHECK -->|No| NEXT[Next cycle]
    CHECK -->|Yes| ALERT[Persist alert as pending]
    ALERT --> DB
    ALERT --> WS
    ALERT --> RAG[Retrieve top 5 episodes]
    RAG <--> VECTOR[(Vector store)]
    RAG --> EXPLAIN[LLM explainer: cited note]
    EXPLAIN --> UPDATE[Save evidence, note and status]
    UPDATE --> DB
    UPDATE --> WS
    WS --> UI
    DB --> API
```

Retrieval and the LLM run only on new alerts. The alert is saved before they are called, so a failure marks the explanation as failed without losing the alert. Replay should not wait for the explanation.

## 3. Build plan

```mermaid
flowchart TD
    A[Weeks 1-2: Foundations] --> B[Weeks 3-5: Model and retrieval]
    B --> C[Week 6: Thin slice]
    C --> G1{Gate: one engine end to end}
    G1 --> D[Weeks 7-8: Explain and dashboard]
    D --> E[Week 9: Evaluation]
    E --> G2{Gate: metrics frozen, no new features}
    G2 --> F[Weeks 10-11: Deploy and write]
    F --> H[Week 12: Demo]
```

## 4. Proposed project directory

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

## Module responsibilities

| # | Module | Folder | Output |
|---|---|---|---|
| 1 | Preprocessing | `ml/preprocessing` | Windowed training data |
| 2 | RUL model | `ml/training`, `ml/inference` | RUL per window |
| 3 | Anomaly and health score | `ml/training`, `ml/inference` | Alert flag |
| 4 | Episode embeddings | `rag/indexing` | Vector database of past episodes |
| 5 | Episode retrieval | `rag/retrieval` | Similar past episodes |
| 6 | Sensor attribution | `ml/inference` | Top 5 sensors |
| 7 | LLM explainer | `rag/explainer` | Cited alert note |
| 8 | Replay simulator | `backend/app/services` | Live feed for the dashboard |

## Stack

Python, PyTorch, FastAPI, PostgreSQL, Chroma or FAISS, React and Docker come from the proposal. Uvicorn, Pydantic, SQLAlchemy, Alembic, Pytest and Docker Compose are recommended implementation choices.

## Source

Project B proposal, sections B1–B11. The folder layout and the detail of the flows expand the proposal into a suggested implementation.
