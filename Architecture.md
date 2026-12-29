# Architecture

Predictive maintenance with historical failure retrieval: estimate remaining useful life (RUL), raise alerts and explain them with similar past failures.

> Items marked *(proposed)* are design choices added here. The project proposal does not fix them.

**Contents:** [Principles](#1-design-principles) · [System view](#2-system-view) · [Offline pipeline](#3-offline-pipeline) · [Online flow](#4-online-flow) · [Components](#5-component-design) · [Data](#6-data-design) · [API](#7-api) · [Failures](#8-failure-handling) · [Deployment](#9-deployment-and-configuration) · [Quality](#10-quality-targets-and-tests) · [Decisions](#11-key-decisions)

## 1. Design principles

1. **Cheap path every cycle, expensive path on alerts.** Only the health models run on every reading. Retrieval and the LLM run when an alert opens.
2. **Evidence before explanation.** The LLM receives retrieved facts only and cannot decide whether to alert.
3. **One preprocessing code path.** Training and serving import the same module and load the same fitted scalers.
4. **No leakage.** Data is split by engine id, and only training engines enter the vector index.
5. **Synthetic is always visible.** Maintenance records carry a flag from storage through to the screen.

## 2. System view

```mermaid
flowchart TB
    OP(["Operator"])
    subgraph FE["Presentation"]
        UI["React dashboard"]
    end
    subgraph BE["FastAPI backend"]
        REST["REST API"]
        WS["WebSocket hub"]
        SIM["Replay simulator"]
        PRE["Preprocessor"]
        HEALTH["Health service<br/>RUL + anomaly"]
        ALERT["Alert manager"]
        WORK["Explanation worker"]
        RET["Episode retriever"]
        ATTR["Sensor attribution"]
        EXP["LLM explainer + validator"]
    end
    subgraph ST["Storage"]
        PG[("PostgreSQL")]
        VDB[("Vector DB")]
        ART[("Model artifacts")]
    end
    LLM["LLM provider"]

    OP --> UI
    UI -->|commands and queries| REST
    WS -->|live updates| UI
    REST --> SIM
    REST --> PG
    SIM --> PRE --> HEALTH --> ALERT
    HEALTH --> WS
    HEALTH --> PG
    ALERT -->|new alert| WORK
    ALERT --> PG
    ALERT --> WS
    WORK --> RET --> VDB
    WORK --> ATTR
    WORK --> EXP --> LLM
    WORK --> PG
    WORK --> WS
    ART -.loaded at startup.-> PRE
    ART -.-> HEALTH
```

The backend is a single deployable service with clear internal modules. Separate microservices would add work without helping a six-person, 12-week build.

## 3. Offline pipeline

Runs on a developer machine or a free GPU notebook. Its only outputs are files the backend loads.

```mermaid
flowchart LR
    RAW["C-MAPSS files"] --> SPLIT["Split by engine id"]
    SPLIT --> FIT["Fit sensor filter<br/>and scalers on train"]
    FIT --> WIN["30-cycle windows<br/>RUL capped at 125"]
    WIN --> RUL["Train RUL model"]
    WIN --> AE["Train autoencoder<br/>on early-life windows"]
    RUL --> EVAL["Evaluate and set thresholds"]
    AE --> EVAL
    AE --> IDX["Embed training windows"]
    IDX --> VDB[("Vector DB")]
    FIT --> ART[("artifacts/")]
    RUL --> ART
    AE --> ART
    EVAL --> ART
```

| Artifact | Contents |
|---|---|
| `preprocess.pkl` | Kept sensors, scalers, operating-condition clusters |
| `rul_model.pt` | RUL weights |
| `autoencoder.pt` | Encoder, decoder and anomaly normalisation |
| `thresholds.yaml` | Tuned alert thresholds |
| `manifest.json` | *(proposed)* Version, subset, engine split, metrics |

The backend refuses to start if the manifest and vector collection versions differ. This stops embeddings from one model being searched with another.

## 4. Online flow

```mermaid
sequenceDiagram
    participant S as Simulator
    participant H as Health service
    participant A as Alert manager
    participant W as Explanation worker
    participant R as Retriever
    participant L as LLM
    participant DB as PostgreSQL
    participant UI as Dashboard

    loop every replay tick
        S->>H: latest 30-cycle window
        H->>DB: save reading and scores
        H->>UI: reading update
        H->>A: RUL and anomaly score
    end
    opt alert opens
        A->>DB: insert alert, note pending
        A->>UI: alert raised
        A->>W: enqueue alert id
        W->>R: window embedding
        R-->>W: top 5 episodes
        W->>W: find top 5 changed sensors
        W->>L: fixed template with evidence
        L-->>W: draft note
        W->>W: validate citations
        W->>DB: save evidence and note
        W->>UI: explanation ready
    end
```

The alert appears immediately and the note follows, so a slow LLM never stalls the replay.

### Alert lifecycle *(proposed)*

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Watch: threshold crossed
    Watch --> Healthy: recovers
    Watch --> Open: 3 cycles in a row
    Open --> Acknowledged: operator acts
    Open --> Closed: replay ends or restarts
    Acknowledged --> Closed: replay ends or restarts
    Closed --> [*]
```

A machine has at most one open alert per replay run, which prevents a new alert and LLM call on every cycle.

## 5. Component design

| Component | Input → output | Key rules |
|---|---|---|
| Replay simulator | Engine, speed → one reading per tick | Jumping to a cycle starts a new run and warms up from the preceding readings |
| Preprocessor | Raw rows → `30 × n_sensors` window | Waits for 30 cycles; status shows "warming up" |
| RUL model | Window → RUL in cycles | Gradient boosting baseline, then 1D-CNN or GRU |
| Anomaly model | Window → score | Reconstruction error scaled against validation early-life data *(proposed)* |
| Alert manager | RUL, score → state | Opens when RUL < 30 or score > threshold for 3 cycles *(proposed)* |
| Retriever | Embedding → 5 episodes | Cosine search, best hit per engine |
| Attribution | Window → 5 sensors | Permutation importance or integrated gradients, plus direction of change |
| Explainer | Evidence → note | Fixed template, ids `E1`–`E5` and `M1…` |
| Validator | Note → pass or fail | Every cited id was supplied, and numbers match the evidence *(proposed)* |

**Retrieval detail.** Fetch about 50 nearest windows, keep the closest one for each engine, then take the top 5. Filter to the same subset as the query.

### Core interfaces *(proposed)*

```python
class HealthResult:
    machine_id: int
    cycle: int
    rul: float
    anomaly_score: float
    embedding: list[float]

class Episode:
    ref: str             # "E1"
    engine_id: int
    cycle: int
    remaining_life: int
    similarity: float

def score(window) -> HealthResult: ...
def retrieve(embedding, subset, k=5) -> list[Episode]: ...
def explain(health, episodes, sensors, records) -> Note: ...
```

Agreeing these in weeks 1–2 lets the backend and frontend build against stubs while the models are trained.

## 6. Data design

### Relational schema *(proposed)*

```mermaid
erDiagram
    MACHINE ||--o{ REPLAY_RUN : has
    REPLAY_RUN ||--o{ READING : produces
    REPLAY_RUN ||--o{ ALERT : raises
    ALERT ||--o{ EVIDENCE : cites
    ALERT ||--o{ NOTE : has
    MACHINE {
        int id
        string subset
        int engine_unit
    }
    REPLAY_RUN {
        int id
        int machine_id
        float speed
        string status
    }
    READING {
        int run_id
        int cycle
        json sensors
        float rul_pred
        float anomaly_score
    }
    ALERT {
        int id
        int run_id
        int cycle
        string status
        string explanation
        string explanation_status
    }
    EVIDENCE {
        int alert_id
        string ref
        string source_type
        json snapshot
    }
    NOTE {
        int alert_id
        string body
        datetime created_at
    }
```

Evidence is stored as a snapshot, so an old alert still shows what the LLM saw after the index is rebuilt.

### Vector entry

```json
{
  "id": "FD001-u042-c150",
  "embedding": "[64 floats]",
  "metadata": {"subset": "FD001", "engine_id": 42, "cycle": 150, "remaining_life": 37}
}
```

A `fault_mode` field is safe for FD001 (HPC degradation only). FD003 has two fault modes without per-engine labels, so leave it empty or mark it estimated.

### Maintenance record

```json
{"id": "MR-01", "fault_mode": "HPC", "component": "compressor",
 "action": "Inspect compressor blades", "synthetic": true}
```

The overlay chart reads each retrieved engine's sensor trace from the processed training data, using `engine_id`.

## 7. API

All routes are *(proposed)* and prefixed with `/api/v1`.

| Method | Path | Purpose |
|---|---|---|
| GET | `/machines` | Fleet status, sortable by urgency |
| GET | `/machines/{id}/history` | Sensor, RUL and anomaly series |
| POST | `/replays` | Start a run |
| PATCH | `/replays/{id}` | Pause, resume, speed, jump |
| GET | `/alerts` | History with filters |
| GET | `/alerts/{id}` | Evidence, sensors and note |
| PATCH | `/alerts/{id}` | Acknowledge |
| POST | `/alerts/{id}/notes` | Add operator note |
| GET, PUT | `/config/thresholds` | Alert thresholds |
| GET | `/health` | Liveness and artifact version |

### WebSocket `/ws/fleet`

```json
{"type": "reading", "run_id": 3, "machine_id": 42, "cycle": 151,
 "rul": 28.4, "anomaly_score": 0.81, "state": "open"}
```

Other message types are `alert_raised` and `explanation_ready`. After a reconnect, the dashboard reloads state over REST before applying new messages.

## 8. Failure handling

| Failure | Behaviour |
|---|---|
| LLM timeout or error | Show alert and evidence, mark note unavailable, allow retry |
| Invalid citation | Retry once, then show evidence only |
| Vector DB unavailable | Alert still opens, explanation marked pending |
| WebSocket drops | Reconnect with backoff, then poll `/machines` |
| Fewer than 30 cycles | No prediction, status "warming up" |
| Missing or non-numeric sensor | Reject the reading and log it |

## 9. Deployment and configuration

`docker compose` runs three containers: `frontend`, `api` and `db`. The vector DB is embedded in `api` (Chroma), and `artifacts/` is mounted read-only apart from the index.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection |
| `LLM_API_KEY`, `LLM_MODEL` | Explainer provider |
| `ARTIFACT_DIR`, `VECTOR_DIR` | Model and index paths |
| `REPLAY_HZ` | Default ticks per second |

Secrets stay in `.env`, which is not committed. The dashboard has no login in this version, so run it locally or behind access control.

## 10. Quality targets and tests

Targets are *(proposed)*. Check them on the demo laptop.

| Measure | Target |
|---|---|
| Reading to screen | under 500 ms |
| Alert to evidence | under 2 s |
| Alert to note | under 10 s |
| Replay | 10 engines at 1 tick per second |

| Test | Proves |
|---|---|
| Leakage | No engine appears in two splits, and the index holds training engines only |
| Parity | Offline and online preprocessing give identical windows |
| Retrieval | Results contain at most one window per engine |
| Citation | Unknown ids are rejected |
| End to end | One replay opens one alert with evidence (week 6 gate) |

## 11. Key decisions

| Decision | Choice | Reason | Alternative |
|---|---|---|---|
| Service shape | One backend, modular | Simple to build and deploy | Microservices |
| Vector store | Chroma *(proposed)* | Metadata filtering built in | FAISS, faster but filtering is manual |
| Live updates | WebSocket | Server pushes each cycle | Polling, kept as fallback |
| Explanation timing | Background task | Replay never blocks | Inline call |
| Embedding source | Autoencoder latent *(proposed)* | Needs no RUL labels | GRU latent, compare in evaluation |
