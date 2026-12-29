# Project B — Project Specification

Predictive Maintenance with Historical Failure Retrieval. Six people, 12 weeks.

## 1. Problem and goal

Unplanned failures stop production. A remaining-life number alone gives maintenance staff no reason to act, and past failures are not searchable.

Build a system that estimates a machine's remaining useful life (RUL) from its sensor stream, raises an alert when health drops, and shows similar past degradation episodes with their outcomes so the alert can be understood and acted on.

## 2. User flow

1. A replay simulator streams recorded engine data cycle by cycle in place of live sensors.
2. The health model estimates RUL and an anomaly score for each machine.
3. When health crosses the alert threshold, the retriever finds the most similar past episodes, one per engine, with how long each lasted before failure.
4. The explainer writes a short note from those episodes, the most changed sensors and the attached maintenance records.
5. The operator sees the alert, evidence and suggested action on the dashboard.

## 3. Features

### Core (by week 9)
- Fleet overview with health status and predicted RUL for every machine.
- Machine detail with sensor charts, RUL trend and anomaly score over time.
- Replay controls: choose engine, start, pause, set speed and jump to a cycle.
- Automatic alerts on a configurable RUL or health score threshold.
- Similar-episode panel drawn over the current sensor trace, showing time to failure.
- Cited alert explanation from retrieved episodes and top-changing sensors.
- Alert history with acknowledgement and operator notes.

### Stretch (dropped first)
- RUL uncertainty band.
- Side-by-side machine comparison.
- Maintenance planner ranking machines by urgency.
- PDF export of alert reports.
- Model performance screen.
- Transformer encoder, and evaluation on FD002 and FD004.

## 4. Data

| Dataset | Use | Notes |
|---|---|---|
| C-MAPSS FD001 | Main training and test | About 100 training and 100 test engines; one condition, one fault mode |
| C-MAPSS FD003 | Second fault mode | About 100 training and 100 test engines; one condition, two fault modes |
| C-MAPSS FD002, FD004 | Stretch | About 250 engines each; six conditions, needs per-condition normalisation |
| AI4I 2020 | Optional baseline | 10,000 rows of tabular failure-type data |
| Maintenance records | RAG source for suggested actions | Synthetic; one short record per fault mode and component |

Each cycle has an engine ID, cycle number, 3 operating settings and 21 sensor channels.

C-MAPSS has no real maintenance logs. The team writes the records from the fault-mode descriptions. **Label them synthetic in the app, report and demo, and never present them as real outcomes.**

## 5. Machine learning

- **Preprocessing:** drop constant sensors, normalise per operating condition, use sliding windows of about 30 cycles, cap the RUL label at about 125 cycles.
- **RUL baseline:** gradient boosting on window mean, slope and standard deviation.
- **RUL improved:** 1D-CNN or GRU; Transformer encoder as stretch.
- **Health score:** autoencoder reconstruction error, trained on early-life windows, combined with predicted RUL.
- **Sensor attribution:** permutation importance or integrated gradients; return the top 5 sensors.
- **Leakage rule:** split by engine ID, never by window, and add a test that checks it.

## 6. Retrieval and explanation

- Embed the latest window with the autoencoder or GRU latent vector.
- Store each episode with engine ID, cycle, remaining life and fault mode in Chroma or FAISS.
- Use cosine search, top 5, one result per engine; require a gap in cycles to avoid near-duplicates.
- The prompt holds only retrieved episodes, top sensors and synthetic records, in a fixed output template.
- The LLM may cite only what the retriever returns. Show the evidence beside the note.
- Recommended: build the index from training engines only.

## 7. Backend

### Requirements
- Replay test engines without exposing future readings or true RUL to inference.
- Stream readings, predictions and alerts over WebSocket, with REST polling as fallback.
- Avoid duplicate alerts for an ongoing condition.
- Save the alert before calling retrieval or the LLM; record pending, ready or failed explanation status.
- Use mock ML and RAG adapters until the real services are ready.

### Proposed API contract

| Method | Route | Purpose |
|---|---|---|
| GET | /health | Service health |
| GET | /machines | Fleet overview |
| GET | /machines/{id} | Machine detail |
| GET | /machines/{id}/readings | Paginated sensor history |
| GET | /machines/{id}/predictions | Prediction history |
| GET | /alerts | Filtered alert history |
| GET | /alerts/{id} | Alert, explanation and evidence |
| PATCH | /alerts/{id}/acknowledge | Acknowledge alert |
| POST | /alerts/{id}/notes | Add operator note |
| GET | /settings/thresholds | Read alert thresholds |
| PUT | /settings/thresholds | Change alert thresholds |
| GET | /replay/status | Replay state |
| POST | /replay/start | Select engine and start |
| POST | /replay/pause | Pause |
| POST | /replay/speed | Set positive speed |
| POST | /replay/seek | Jump to a valid cycle |
| WS | /ws/{machine_id} | Live readings, predictions and alerts |

Agree payloads, event types, score ranges, threshold rules and replay session behaviour before coding. RUL is in cycles. Do not treat anomaly scores as probabilities.

### Persistence
Suggested tables: machines, sensor_readings, predictions, alerts, alert_notes, replay_sessions. Index machine/cycle and alert status. Separate replay runs so repeated cycles do not overwrite history. Store evidence IDs and synthetic labels with alerts.

## 8. Frontend

| Screen | Purpose | Key elements |
|---|---|---|
| Fleet overview | See every machine | Cards with health colour, RUL, alert badge; sort by urgency |
| Machine detail | Investigate one machine | Sensor charts, RUL trend, anomaly score, alert marker |
| Alert explanation | Understand an alert | Episode overlay, top sensors, cited note, synthetic label |
| Replay controls | Drive the demo | Engine selector, play, pause, speed, jump to cycle |
| Alert history | Review and acknowledge | Time, machine, status, operator notes |
| Model performance (stretch) | Transparency | RMSE, score, lead time, precision@5 |

The frontend also handles loading, pending and failed explanations, and lost connections (recommended).

## 9. Evaluation

| Area | Measure |
|---|---|
| RUL model | RMSE and C-MAPSS score on FD001 and FD003, on engines held out from training |
| Alerts | Lead time before failure and false-alarm rate on test engines |
| Retrieval | Precision@5 by matching fault mode; closeness of remaining life |
| Explanations | Manual faithfulness review of 50 notes |
| Ablations | With and without retrieval; baseline against improved model |

C-MAPSS score, where d = predicted RUL − true RUL, summed over engines:

- d < 0: exp(−d / 13) − 1
- d ≥ 0: exp(d / 10) − 1

Late predictions are penalised more than early ones. Tune alert thresholds on validation engines.

## 10. Non-functional requirements and testing

- Validate inputs, restrict CORS, keep secrets out of Git and log failures.
- Document the API with OpenAPI and keep streaming responsive.
- Test preprocessing, engine splits, retrieval, citations, REST, WebSocket, replay, alert deduplication, persistence, service failures and the main UI flows.
- CI runs the automated tests.

## 11. Team roles

| Member | Role | Responsibilities | Deliverable |
|---|---|---|---|
| 1 | ML lead | Windowing, RUL models, tuning | RUL model and model card |
| 2 | ML engineer | Health score, thresholds, metrics, ablations, error analysis | Evaluation report |
| 3 | Retrieval and RAG engineer | Embeddings, vector database, synthetic records, prompts | Retrieval service |
| 4 | Backend engineer | FastAPI, replay, database, Docker | Deployed API |
| 5 | Frontend engineer | Dashboard, charts, alert panel, usability testing | Working UI |
| 6 | Integration, QA and documentation lead | Project board, CI, test plan, report, demo script | Test suite and final report |

The two ML members pair on the week 6 thin slice.

## 12. Milestones

| Weeks | Phase | Work |
|---|---|---|
| 1–2 | Foundations | Repo and CI, data loading, windows and labels, baseline, wireframes, API skeleton |
| 3–5 | Model and retrieval | 1D-CNN or GRU, anomaly score, embeddings, vector database, replay |
| 6 | Thin slice | One engine through model, alert, retrieval and stub explanation; mid-point demo |
| 7–8 | Explain and dashboard | Cited notes, screens, alert history, threshold settings, synthetic records |
| 9 | Evaluation | Metrics and ablations; **gate: metrics frozen, no new features** |
| 10–11 | Deploy and write | Docker deployment, latency checks, fixes, report and slides |
| 12 | Demo | Rehearsals, submission buffer, demo replaying three prepared engines |

## 13. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Engine windows leak across splits | High | High | Split by engine ID and test it |
| Model good on FD001 only | Medium | Medium | Evaluate on FD003; FD002/FD004 as stretch |
| Synthetic records mistaken for real | Medium | Medium | Label everywhere |
| Near-duplicate retrieval | High | Medium | One hit per engine, cycle gap |
| Too many false alerts | Medium | High | Tune thresholds, track false-alarm rate |
| LLM invents causes | Medium | High | Evidence-only prompt, fixed template |
| Streaming complexity | Medium | Medium | Fixed replay rate, polling fallback |
| Scope creep | High | Medium | Core/stretch lists and gates |

**Additional implementation note (not in the proposal):** C-MAPSS test engines stop before failure, so some may never cross the alert threshold. Choose the three demo engines early and check that they alert. Lead time on test engines needs the supplied true RUL values, used for evaluation only.

## 14. Acceptance criteria

- One command (Docker Compose) starts the frontend, backend and database.
- A replay streams cycle updates with real model predictions to the dashboard.
- A threshold crossing creates one saved alert and triggers retrieval once.
- Alert details show five similar episodes, top sensors, a cited note and labelled synthetic records.
- Acknowledgements and notes survive a restart.
- Evaluation report covers every measure in section 9.
- Tests, API docs, model card, final report and demo script are complete.

## 15. Research extensions (optional)

- Blend predictions with the remaining life of retrieved episodes and compare RMSE.
- RUL intervals by quantile regression or Monte Carlo dropout, with alerts on the lower bound.
- Train on FD001 and test on FD002 and FD004.
- Compare autoencoder, GRU and contrastive embeddings.
- Counterfactual explanations of which sensor changes would clear an alert.

## Out of scope

Real IoT hardware, real maintenance records and production use on real machines.

## Source

Project B proposal, sections B1–B11. API routes, tables, repository layout and items marked recommended or proposed are implementation suggestions, not proposal requirements.
