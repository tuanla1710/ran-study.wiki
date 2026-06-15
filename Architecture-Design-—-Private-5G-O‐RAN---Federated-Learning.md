# AI-RAN Final Architecture Design — Private 5G O-RAN + Federated Learning

**Project:** `private5g-aioran` on Open5G RAN Core lab  
**Stack:** OAI O-DU (FHI 7.2) + Commercial O-RU + Open5GS + FlexRIC + Flower FL  
**Date:** 2026-06-12  
**Repo:** `open5g-ran-core/sources/private5g-aioran`

---

## 1. Executive summary

This design defines a **standard O-RAN AI-RAN** architecture with **Federated Learning (FL)** for multi-site private 5G eMBB SLA optimization.

| Layer | O-RAN role | Implementation | Timescale |
|-------|------------|----------------|-----------|
| RAN | O-DU + E2 Agent | OAI `nr-softmodem`, Split 7.2 | ~1 ms (scheduler) |
| nearRT | nearRT-RIC + xApps | FlexRIC + `aioran-xapp` | ~0.5 s (inference) |
| Non-RT | Non-RT RIC + rApps | nonrtric + `aioran-rapp` | hours (FL/train) |
| 5GC | Core | Open5GS | — |

**Key principles:**

1. **E2 is nearRT-only** — Non-RT RIC does not subscribe to DU via E2.
2. **Two Application Functions:** AF-FL (rApp, central) and AF-RT (xApp, DU host or edge).
3. **FL shares weights, not raw KPI** — privacy-friendly multi-campus learning.
4. **AI-RAN is a policy layer** on top of the OAI scheduler, not a replacement.
5. **Single-site pilot:** co-locate nearRT-RIC + xApp on DU host; **multi-DU scale:** centralize RIC at edge MEC.
6. **RAN KPI first** — every AI project maps Input → Model → E2 control → measurable KPI (§17–§19).

---

## 2. Full architecture diagram

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AI-RAN + FL — O-RAN STANDARD                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌── CENTRAL (VM / K8s) ── Non-RT RIC (nonrtric) ──────────────────────┐   │
│  │  rApp: aioran-rapp  [AF-FL]                                          │   │
│  │    • Flower FL server (FedProx, port 8090)                           │   │
│  │    • Per-site FL clients (weights only)                              │   │
│  │    • KPI ingest → Parquet (batch, from site export)                  │   │
│  │    • Train GRU / CNN / XGB / GNN                                     │   │
│  │    • Model registry: global_gru.pt, global_cnn.pt                    │   │
│  │    • SLA policy YAML → publish via A1                                │   │
│  └──────────────────────────────┬───────────────────────────────────────┘   │
│                                 │ A1 (model vN, SLA policy, control mode)   │
│                                                                              │
│  ┌── DU HOST (per site) ───────▼───────────────────────────────────────┐   │
│  │  ┌ nearRT-RIC (FlexRIC) — E2 platform, NOT the AI ──────────────┐  │   │
│  │  │  xApp: xapp_gtp_mac_rlc_pdcp_moni  → /tmp/xapp_db_* (KPI)    │  │   │
│  │  │  xApp: aioran-xapp [AF-RT]                                    │  │   │
│  │  │    • A1 subscriber → load global model                        │  │   │
│  │  │    • Live KPI → AutonomousOrchestrator (~0.5 s)               │  │   │
│  │  │    • SLA closed-loop → E2 CONTROL                             │  │   │
│  │  └──────────────────────────┬────────────────────────────────────┘  │   │
│  │                             │ E2AP                                   │   │
│  │  ┌──────────────────────────▼────────────────────────────────────┐  │   │
│  │  │  OAI O-DU (nr-softmodem) + E2 Agent                           │  │   │
│  │  │    KPI indication OUT │ control IN │ slot scheduler ~1 ms     │  │   │
│  │  └──────────────────────────┬────────────────────────────────────┘  │   │
│  │                             │ FHI 7.2 eCPRI                          │   │
│  └─────────────────────────────┼───────────────────────────────────────┘   │
│                                ▼                                             │
│                         Commercial O-RU                                      │
│                                                                              │
│  Open5GS (5GC) ◄── N2/N3 ── O-DU   (PDU sessions, 5QI — not AI data path)   │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. RIC roles

### 3.1 nearRT-RIC (FlexRIC)

**nearRT-RIC is not the AI brain.** It is the **platform and message router** between RAN and applications.

| Does | Does NOT |
|------|----------|
| Route E2 subscribe / indication / control | Train ML / run FL |
| Host xApps | Replace DU scheduler |
| Connect E2 Agent ↔ xApps | Store long-term KPI for training |

**AI logic = xApps (`aioran-xapp`), not FlexRIC itself.**

```text
         xApps (your code)
    ┌────────┬────────┬────────┐
    │ monitor│ aioran │ future │
    │  xApp  │  xApp  │  xApps │
    └───┬────┴───┬────┴────────┘
        │        │
        └────┬───┘
             │ E2AP (inside nearRT-RIC process)
      ┌──────▼──────┐
      │ nearRT-RIC  │  ← FlexRIC: platform only
      └──────┬──────┘
             │ E2AP
      ┌──────▼──────┐
      │  O-DU       │
      │  E2 Agent   │
      └─────────────┘
```

### 3.2 Non-RT RIC (nonrtric)

| Does | Does NOT |
|------|----------|
| Host rApps (FL, train, model registry) | Talk E2 to RAN directly |
| Federated Learning orchestration | Real-time inference |
| Push model/policy to nearRT via **A1** | Per-slot RAN control |

**Target:** [O-RAN SC nonrtric](https://github.com/o-ran-sc/nonrtric) hosts **`aioran-rapp`** (FL + train).

---

## 4. Two Application Functions (AF)

| AF | O-RAN app | Where | Code (v0.1 → v0.2) |
|----|-----------|-------|-------------------|
| **AF-FL** | rApp | Central Non-RT RIC | `fl/`, `pipeline/`, train scripts → `rapp/` |
| **AF-RT** | xApp | DU host (NUMA0) or edge MEC | `xapp/`, `orchestrator/` |

### 4.1 AF-FL — Federated Learning (rApp)

**Timescale:** Hours

| Function | Module (v0.1) | Description |
|----------|---------------|-------------|
| FL orchestrator | `fl/server.py` | FedProx aggregation |
| FL site client | `fl/client_site.py` | Local train; upload **weights only** |
| Data ingest | `pipeline/e2_sqlite_ingest.py` | Site KPI → Parquet |
| Local train | `train_local_baseline.py` | Baseline before/after FL |
| Model registry | `fl/save_strategy.py` | `global_gru.pt`, `global_cnn.pt` |
| Policy | `config/default.yaml` | SLA threshold, safety caps |
| A1 publish | `rapp/a1_publisher.py` (planned) | Deploy model to xApp |

**Privacy:** raw KPI traces stay at each site; central sees **weight updates** only.

```text
Site A Parquet ──► FL client A ──► Δw_A ──┐
Site B Parquet ──► FL client B ──► Δw_B ──┼──► FL server (FedProx) ──► global model
Site C Parquet ──► FL client C ──► Δw_C ──┘                              │
                                                                          ▼
                                                                    A1 → xApps
```

### 4.2 AF-RT — Real-Time Inference & Control (xApp)

**Timescale:** ~0.5 s  
**Runs on DU host** — good for latency. **Not inside** `nr-softmodem`.

| Function | Module (v0.1) | Description |
|----------|---------------|-------------|
| KPI bridge | `xapp/e2_bridge.py` | JSONL / SQLite from monitor xApp |
| Sidecar | `scripts/xapp_kpi_sidecar.py` | Live KPI stream |
| A1 subscribe | `xapp/a1_subscriber.py` (planned) | Hot-reload model from rApp |
| Orchestrator | `orchestrator/autonomous_loop.py` | GRU+CNN+XGB+GNN → action |
| Inference loop | `xapp/rt_inference.py` | nearRT main loop |
| E2 control | `xapp/e2_control_adapter.py` (planned) | MAC boost / RC QoS |

### 4.3 nearRT-RIC vs xApp vs O-DU

| | **nearRT-RIC** | **xApp (aioran)** | **O-DU** |
|---|----------------|-------------------|----------|
| **Product** | FlexRIC | `private5g-aioran` | OAI nr-softmodem |
| **Role** | E2 platform | AI inference + policy | RAN + E2 Agent |
| **FL** | No | No (loads FL result) | No |
| **Inference** | No | **Yes** | No |
| **E2 control** | Routes only | **Sends** | **Executes** |
| **Scheduler** | No | Advises (~0.5 s) | **Runs** (~1 ms) |
| **Deploy** | DU host | DU host (NUMA0) | DU host (NUMA1) |

---

## 5. Data paths

### 5.1 Live KPI (E2 → nearRT only)

```text
O-DU E2 Agent ──E2AP──► nearRT-RIC ──► monitor xApp ──► /tmp/xapp_db_*
                                              │
                                              ▼
                                    sidecar → JSONL
                                              │
                                              ▼
                                    aioran-xapp (rt_inference)
```

### 5.2 Non-RT / FL data (batch — NOT direct E2)

**Non-RT RIC does NOT collect from DU via E2.**

```text
O-DU E2 → monitor xApp → SQLite (/tmp/xapp_db_*)
       → ingest_e2_db.py (offline, per site)
       → site_X_sequences.parquet  (STAYS AT SITE)
       → FL client local train
       → weight tensors ONLY → central FL server
```

| Data | Leaves site? |
|------|--------------|
| Raw KPI / Parquet | **No** |
| Model weights | **Yes** (FL rounds) |
| Sample count n | **Yes** (aggregation) |

### 5.3 Model deploy (Non-RT → nearRT)

```text
FL server → global_gru.pt → A1 publish (target)
                         → models_registry/ file watch (v0.1 interim)
                         → xApp hot-reload → live inference
```

### 5.4 Closed-loop SLA (xApp)

```text
KPI → GRU/CNN/XGB/GNN → action → E2 CONTROL → O-DU → KPI verify
         ↑
    model from AF-FL (A1)
```

---

## 6. Federated Learning

### 6.1 Algorithm

- **Framework:** Flower
- **Strategy:** FedProx (`proximal_mu: 0.01`)
- **Models federated:** GRU (regression) or 1D-CNN (SLA classification)
- **Default:** 20 rounds, 3 local epochs, lr=0.001, batch=64, min 2 clients

### 6.2 One FL round

```text
1. Server broadcasts global weights W_global → all site clients
2. Each client: load W_global → train on LOCAL Parquet → return W_site + n_samples
3. Server: FedProx aggregate → W_global_new
4. ExportFedProx: save models_registry/global_gru.pt + latest_fl.json
5. xApp on each site loads new model for inference
```

### 6.3 Offline / periodic (AF-FL)

```text
1. Each site: monitor xApp collects KPIs → ingest → site_X_sequences.parquet
2. Each site: FL client trains locally on Parquet
3. Central: FL server aggregates with FedProx (μ=0.01)
4. Central: export global_gru.pt / global_cnn.pt + validation metrics
5. Central: if val OK → A1 publish to all site xApps
```

### 6.4 Online / continuous (AF-RT)

```text
1. E2 indication → monitor xApp → sidecar → e2_bridge
2. Orchestrator: 30×16 KPI window → GRU/CNN/XGB/GNN
3. If SLA at risk + safety OK → E2 CONTROL (BOOST_PRB / REQUEST_QOS)
4. O-DU scheduler applies policy; KPI improves or ESCALATE
5. Periodic: new KPI data feeds next FL round (AF-FL, not inline)
```

**FL never blocks the 0.5 s inference loop.**

### 6.5 Commands

```bash
# Central (AF-FL / rApp)
./scripts/run_fl_server.sh

# Per site
export FL_SERVER=<central-ip>:8090
./scripts/run_fl_client.sh site_A data/site_A_sequences.parquet
./scripts/run_fl_client.sh site_B data/site_B_sequences.parquet
```

### 6.6 Multi-site FL topology

```text
                    [Central Non-RT RIC / VM]
                    Flower FL server :8090
                           ▲     ▲     ▲
                      weights  weights weights
                           │     │     │
              ┌────────────┘     │     └────────────┐
         [Site A]           [Site B]           [Site C]
         FL client          FL client          FL client
         local Parquet       local Parquet      local Parquet
         xApp + DU           xApp + DU          xApp + DU
```

---

## 7. ML models

| Model | Train (AF-FL) | Infer (AF-RT) | Output | FL? |
|-------|---------------|---------------|--------|-----|
| GRU | Yes | Yes | Next DL throughput (Mbps) | FedProx |
| 1D-CNN | Yes | Yes | SLA violation probability | FedProx |
| XGBoost | Per-site | Yes | Root cause: RF/SCHED/CORE/FH | Local |
| GNN | Optional | Yes | Cell congestion score | Optional FedProx |
| DQN | Centralized | Optional | RAN action | Later |

**Input:** 30 × 16 KPI features (`pipeline/constants.py`)  
**SLA default:** `thp_dl_mbps ≥ 50.0`

### Ensemble decision (AutonomousOrchestrator)

```text
GRU  → thp_pred
CNN  → sla_prob
XGB  → root_cause
GNN  → congestion
Rules/DQN → HOLD | BOOST_PRB_WEIGHT | REQUEST_QOS_UPGRADE
Safety → block BOOST if RF_LIMITED or congestion > 0.85
```

---

## 8. Deployment topologies

### 8.1 Phase 1 — Single site pilot (current lab)

```text
[Central VM]                    [DU host — same server]
 nonrtric / FL server             FlexRIC nearRT-RIC (NUMA0)
       │ A1 or file bridge           monitor xApp
       └──────────────────────────► aioran-xapp (inference)
                                     O-DU + E2 Agent (NUMA1)
                                     O-RU FHI 7.2
[Open5GS]
```

**CPU map** (`configs/gnb/env/oai_gnb_fhi72_env.conf`):

| NUMA | Cores | Workload |
|------|-------|----------|
| NUMA1 | 16–26 | O-DU RAN (isolated) |
| NUMA0 | 0–14 | nearRT-RIC, xApps, rt_inference |
| NUMA1 | 27–29 | CU-UP / CU-CP (split profile) |
| NUMA1 | 30–31 | PTP / SyncE |

Pin xApp: `taskset -c 0-4` on NUMA0.

### 8.2 Phase 2+ — Multi-DU scale (recommended)

**Problem:** Multiple UEs × multiple DUs with nearRT-RIC + inference on every DU host causes CPU/load issues.

**Solution:** Centralize nearRT-RIC + xApps at **edge MEC**; DU hosts keep **E2 Agent + RAN only**.

```text
                    [Central Non-RT RIC — AF-FL]
                              │ A1
              ┌───────────────▼───────────────┐
              │  Edge MEC — nearRT-RIC cluster │
              │  monitor + aioran-xapp (scale) │
              └───┬─────────┬─────────┬───────┘
                  │ E2      │ E2      │ E2
               DU host₁  DU host₂  DU host₃
               (RAN only) (RAN only) (RAN only)
```

| Scale | nearRT-RIC | Inference |
|-------|------------|-----------|
| 1 DU, 1–3 UE | DU host OK | DU host NUMA0 |
| 1 DU, many UE | DU or edge | Batch inference / GPU |
| Many DUs | **Edge centralized** | Edge xApp pool (K8s) |

**Optimizations:** batch inference, prioritize at-risk UEs, increase interval 0.5→1 s, GPU offload, drop SQLite poll for direct E2 SDK.

---

## 9. Interfaces

| Interface | From → To | Payload |
|-----------|-----------|---------|
| **E2** | O-DU ↔ nearRT-RIC ↔ xApp | KPI indications, MAC/RC control |
| **A1** | Non-RT rApp → nearRT xApp | ML model, SLA policy, mode |
| **FL (Flower)** | site client → FL server | Model weights (:8090) |
| **N2/N3** | O-DU ↔ Open5GS | Signaling (not AI path) |

---

## 10. E2 CONTROL — what it controls at the O-DU

**E2 CONTROL is not the ML model.** It is an **O-RAN E2AP RIC Control message** that the nearRT-RIC **forwards** from an xApp to the O-DU E2 Agent. The xApp turns AI output (PRB weight, QoS request) into a **RAN parameter change**; the DU **executes** it inside existing RAN functions.

```text
xApp decision  →  nearRT-RIC (router)  →  E2 CONTROL  →  O-DU E2 Agent  →  RAN module
     ↑                                                                              ↓
  ML model                                                                   Scheduler / RRC / bearer
  (local/A1)                                                                 (not replaced)
```

**nearRT-RIC does not invent control.** It routes `control_sm_xapp_api()` from xApp to DU. **Non-RT rApp / FL never sends E2 CONTROL directly** — only via nearRT xApp after loading a model.

### 10.1 E2 message directions

| Direction | E2AP procedure | Payload | Purpose |
|-----------|----------------|---------|---------|
| DU → RIC | **RIC INDICATION** | KPI / stats | Observe (CQI, BSR, PRB, BLER, throughput…) |
| RIC → DU | **RIC CONTROL** | Control header + message | **Actuate** RAN policy |
| DU → RIC | **RIC CONTROL ACK** | Outcome OK / fail | Confirm apply |

Monitor xApps today use **INDICATION only**. Closed-loop AI-RAN adds **CONTROL**.

### 10.2 Service models — what each CONTROL changes

| RAN fn ID | Service model | E2 CONTROL changes at O-DU | OAI status | AI-RAN use |
|-----------|---------------|------------------------------|------------|------------|
| **142** | **MAC** (custom) | **Per-UE scheduler policy** — PRB weight / priority hint | `write_ctrl_mac_sm` **stub** | **FL1 PRB scheduler**, P1, P10 |
| **3** | **RC** (E2SM-RC v1.03) | **Radio bearer / QoS** — DRB, QFI, 5QI mapping | Parse only; limited RRC apply | P10, P11, `REQUEST_QOS_UPGRADE` |
| KPM | E2SM-KPM | **Report only** — no CONTROL in OAI | N/A | Observe only |
| 143 / 144 | RLC / PDCP | Report only (custom SM) | N/A | Features for ML, not control |
| Slice (FlexRIC) | Custom slice SM | Slice add/delete, UE↔slice association | Not in OAI main | P11 slice admission (future) |

### 10.3 MAC CONTROL (fn 142) — FL1 / scheduling

**Controls:** O-DU **MAC layer scheduler input** for a specific **RNTI** — not the whole cell config.

| Control field (FL1 design) | RAN effect | KPI impact |
|------------------------------|------------|------------|
| `prb_weight` (0.1–1.0) | Scales UE priority in proportional-fair / round-robin metric | Cell TP ↑, UE fairness |
| `prb_weight_delta` (±0.2) | Relative boost or reduce vs current weight | Latency ↓ for boosted UE |
| Target hook | `NR_UE_sched_ctrl.ai_prb_weight` → `gNB_scheduler_*` | HARQ ↓ if MCS stable |

**FlexRIC message struct today:**

```c
typedef struct { uint32_t action; } mac_ctrl_msg_t;  // FL1 extends: + rnti + prb_weight
```

**O-DU handler:** `ran_func_mac.c` → `write_ctrl_mac_sm()` → scheduler (today: prints *not supported*).

**Does NOT control:** MCS table, HARQ process count, beam ID, cell PCI, TX power — those need other SMs or RRC.

### 10.4 RC CONTROL (fn 3) — QoS / slicing

**Controls:** **RRC / bearer configuration** via E2SM-RC **Control Style 1** — *Radio Bearer Control*.

| RC parameter | Meaning | RAN effect |
|--------------|---------|------------|
| DRB ID | Data radio bearer | Which bearer to modify |
| QFI | QoS flow ID | Which flow |
| 5QI / mapping | QoS class | Core-aligned priority, GBR/MBR |
| Direction | UL/DL | Mapping direction |

**O-DU handler:** `write_ctrl_rc_sm()` — logs QoS mapping; **full RRC reconfig apply incomplete** on OAI main.

**AI-RAN use:** When root cause is `CORE_LIMITED` or slice congestion → upgrade 5QI instead of boosting PRB.

### 10.5 What E2 CONTROL does **not** control

| Not via E2 (this lab) | Where it lives |
|------------------------|----------------|
| ML model / FL weights | xApp memory, `models_registry/`, A1 |
| O-RU beam / RF | O-RU vendor M-plane or future CSI SM |
| Handover A3/TTT | RRC mobility — needs RC mobility style or OAM |
| Core UPF rate limit | Open5GS SMF/UPF — N2/N4, not E2 |
| Cell sleep / energy | OAI DRX/sleep API — not wired to E2 yet |
| Fronthaul (FHI 7.2) | eCPRI timing — separate from E2 MAC |

### 10.6 xApp actions → E2 CONTROL mapping

| xApp action | When | E2 SM | Control payload |
|-------------|------|-------|-----------------|
| `HOLD` | SLA OK | — | No message |
| `BOOST_PRB_WEIGHT` | SCHED_LIMITED + at risk | MAC **142** | `{rnti, prb_weight↑}` |
| `REDUCE_PRB_WEIGHT` | Over-fairness / congestion | MAC **142** | `{rnti, prb_weight↓}` |
| `REQUEST_QOS_UPGRADE` | CORE_LIMITED + at risk | RC **3** | `{drb_id, qfi, 5qi}` |

### 10.7 Rollout modes

| Mode | Behavior |
|------|----------|
| `recommend` | Log intended CONTROL; **no E2 message** |
| `supervised` | Send E2 CONTROL + kill switch |
| `auto` | Full closed-loop |

Kill switch: `/tmp/aioran_kill_switch` or `/tmp/fl1_kill_switch`

### 10.8 Implementation status (this testbed)

| Layer | Component | Status |
|-------|-----------|--------|
| xApp | `e2_bridge.send_mac_control()` | Stub — log only |
| xApp | `e2_control_adapter.py` | Planned — `control_sm_xapp_api(142)` |
| nearRT-RIC | FlexRIC control route | **Works** (platform) |
| O-DU | `write_ctrl_mac_sm` | **Stub** |
| O-DU | `write_ctrl_rc_sm` | Parse only |
| Scheduler | `ai_prb_weight` hook | **Not implemented** |

**Target closed loop:**

```text
KPI (INDICATION) → xApp infer → E2 CONTROL (MAC/RC) → scheduler/RRC → KPI improves
```

See [Federated_PRB_Schedule.md §5](Federated_PRB_Schedule.md#5-e2-mac-control-design-close-the-loop) for FL1 MAC control detail.

---

## 11. Build and runtime (lab)

### 11.1 Build

```bash
# FlexRIC (submodule if missing)
cd openairinterface5g-v26.w14/openair2/E2AP
git clone --branch service-models-integration \
  https://gitlab.eurecom.fr/mosaic5g/flexric.git flexric

# OAI O-DU + E2 + FHI 7.2
cd ../cmake_targets
./build_oai --gNB --build-e2 -w FHI72 --ninja \
  --cmake-opt -DE2AP_VERSION=E2AP_V2 --cmake-opt -DKPM_VERSION=KPM_V3_00

# FlexRIC
cd flexric/build && cmake .. -DXAPP_MULTILANGUAGE=ON && make -j && sudo make install

# private5g-aioran
cd private5g-aioran && pip install -r requirements.txt && pip install -e .
```

DU config:

```bash
e2_agent = {
  near_ric_ip_addr = "127.0.0.1";
  sm_dir = "/usr/local/lib/flexric/";
}
```

### 11.2 Runtime (DU host — 5 terminals)

```bash
# T1: nearRT-RIC
./build/examples/ric/nearRT-RIC

# T2: OAI DU
sudo ./nr-softmodem -O gnb_fhi72.conf \
  --e2_agent.near_ric_ip_addr "127.0.0.1" \
  --e2_agent.sm_dir "/usr/local/lib/flexric/"

# T3: Monitor xApp
XAPP_DURATION=3600 ./build/examples/xApp/c/monitor/xapp_gtp_mac_rlc_pdcp_moni

# T4: Sidecar
python3 scripts/xapp_kpi_sidecar.py

# T5: Inference xApp
python3 -m private5g_aioran.xapp.rt_inference --live --no-mock
```

**KPI prerequisites:** UE attached, PDU session (LCID 4), slice SST=1.

---

## 12. Repository map (target v0.2)

```text
private5g-aioran/
├── private5g_aioran/
│   ├── rapp/              # AF-FL (Non-RT)
│   │   ├── fl_orchestrator.py
│   │   ├── train_manager.py
│   │   ├── ingest_service.py
│   │   ├── model_registry.py
│   │   └── a1_publisher.py
│   ├── xapp/              # AF-RT (nearRT / DU host)
│   │   ├── rt_inference.py
│   │   ├── e2_bridge.py
│   │   ├── e2_control_adapter.py
│   │   └── a1_subscriber.py
│   ├── orchestrator/      # Ensemble brain
│   ├── models/            # GRU, CNN, XGB, GNN, DQN
│   ├── pipeline/          # Features, ingest, synthetic
│   └── fl/                # Flower server/client
├── config/default.yaml
├── models_registry/       # global_gru.pt, global_cnn.pt
├── deploy/
│   ├── docker-compose.fl.yml
│   └── nonrtric/          # Helm / K8s (planned)
└── docs/
    ├── DESIGN.md
    └── INTEGRATION.md
```

---

## 13. Development roadmap (AI-RAN program phases)

Program organized by **RAN domain** — every project maps to measurable KPIs, not generic AI.

| Phase | Timeline | Focus | Deliverables |
|-------|----------|-------|--------------|
| **0** | Now | Platform PoC | E2 KPI ingest, FlexRIC, FL skeleton (`private5g-aioran` v0.1) |
| **1** | Mo 1–3 | **Scheduling + QoS** | AI PRB Scheduler, QoS-aware scheduler, E2 MAC control |
| **2** | Mo 3–6 | **FL core (Top 5)** | Federated PRB, Traffic, Slice Admission + platform stack |
| **3** | Mo 4–8 | **Timing + Anomaly** | FL Timing Health, DU anomaly, KPI RCA, Grafana/Prometheus |
| **4** | Mo 6–10 | **Mobility + Beamforming** | HO optimization, beam selection (CSI extension) |
| **5** | Mo 9–12 | **Energy + scale** | Cell sleep policy, edge nearRT-RIC, A1 closed-loop |

See **§17–§21** for full project portfolio, FL program, and 6–12 month architect priorities.

---

## 14. Production readiness

| Component | Pilot | Production |
|-----------|-------|------------|
| O-RU commercial | Yes | Yes |
| Open5GS | Yes (with hardening) | With HA/support |
| OAI O-DU + E2 monitor | Yes | Pilot |
| FlexRIC nearRT-RIC | Lab/PoC | Vendor RIC for SLA |
| private5g-aioran FL | PoC | + nonrtric + governance |
| E2 closed-loop control | **Not yet** | Needs OAI actuation |
| nonrtric | Experimental | Not production alone |

---

## 15. One-page summary

```text
nearRT-RIC (FlexRIC)     = E2 switchboard + xApp host     [DU host or edge MEC]
Non-RT RIC (nonrtric)    = rApp host for FL + train       [Central K8s]

AF-FL  (rApp)  = Federated Learning + model registry + SLA policy  →  A1
AF-RT  (xApp)  = Live inference + SLA loop + E2 control            →  E2
O-DU           = RAN scheduler + E2 Agent (KPI in, control out)    ~1 ms

E2        = nearRT only (live KPI)
Non-RT    = batch KPI export + FL weights (NOT direct E2)
A1        = model/policy from rApp to xApp

private5g-aioran implements AF-FL + AF-RT.
Inference on DU host is good for single-site latency.
Multi-DU: centralize nearRT-RIC + xApp at edge; DU keeps RAN + E2 Agent only.

Program focus (§17): Scheduling, Beamforming, Mobility, Timing, QoS/Slicing,
Energy, Anomaly Detection, Federated Learning — all tied to RAN KPIs.
Top 5 (§19): FL1 PRB Scheduler, FL2 Beam, FL4 Traffic, FL6 Timing, FL5 Slice.
```

---

## 16. AI + Federated Learning framework (`private5g-aioran`)

This section documents the **AI/ML + FL framework** embedded in the testbed.  
**RAN use-case portfolio:** §17 (P1–P15) · **FL portfolio:** §18 (FL1–FL8) · **6–12 mo program:** §19.

### 16.1 Framework stack

| Layer | Technology | Role |
|-------|------------|------|
| **FL runtime** | [Flower](https://flower.dev/) (`flwr`) | Server/client protocol, FedProx aggregation |
| **Deep learning** | PyTorch | GRU, 1D-CNN, GNN, DQN |
| **Tabular ML** | XGBoost | Root-cause diagnosis (local per site) |
| **Data format** | Parquet | `(N, T, F)` KPI sequences per site |
| **Config** | YAML | `config/default.yaml` — single source of truth |
| **Model artifacts** | `models_registry/` | `global_gru.pt`, `global_cnn.pt`, `latest_fl.json` |

### 16.2 Framework architecture

```text
┌──────────────────────────────── AI + FL FRAMEWORK ────────────────────────────────┐
│                                                                                    │
│  DATA PLANE (per site)                    TRAIN PLANE (central + sites)           │
│  ─────────────────────                    ─────────────────────────────           │
│                                                                                    │
│  E2 KPI ──► ingest_e2_db.py              ┌── FL Server (rApp) ──────────────┐   │
│       ──► feature_builder.py             │  fl/server.py                     │   │
│       ──► site_X_sequences.parquet       │  ExportFedProx (FedProx + export) │   │
│            (N, 30, 16)                   │  :8090                            │   │
│                                          └──────────────▲────────────────────┘   │
│  synthetic_data.py (dev/CI)                           │ weights only            │
│                                                       │                         │
│                                          ┌────────────┴────────────────────┐   │
│                                          │  FL Client × N (one per site)    │   │
│                                          │  fl/client_site.py              │   │
│                                          │  local Parquet → local epochs   │   │
│                                          └────────────┬────────────────────┘   │
│                                                       │                         │
│                                                       ▼                         │
│                                          models_registry/                       │
│                                          global_gru.pt | global_cnn.pt           │
│                                          latest_fl.json (round, metrics)        │
│                                                                                    │
│  INFER PLANE (nearRT xApp on DU host)                                            │
│  ─────────────────────────────────────                                           │
│                                                                                    │
│  KPI stream ──► e2_bridge ──► AutonomousOrchestrator                             │
│                    │              │ GRU → thp_pred                               │
│                    │              │ CNN → sla_prob                               │
│                    │              │ XGB → root_cause                             │
│                    │              │ GNN → congestion                             │
│                    │              ▼                                               │
│                    └──► rt_inference.py ──► E2 control (planned)                 │
│                                                                                    │
└────────────────────────────────────────────────────────────────────────────────────┘
```

### 16.3 Module map

| Package | Key files | AF | Purpose |
|---------|-----------|-----|---------|
| **`fl/`** | `server.py`, `client_site.py`, `save_strategy.py`, `model_registry.py` | AF-FL | Flower FedProx server/client; export global checkpoints |
| **`pipeline/`** | `feature_builder.py`, `e2_sqlite_ingest.py`, `synthetic_data.py`, `constants.py` | AF-FL | KPI → sequences; 16-feature schema |
| **`models/`** | `gru.py`, `cnn1d.py`, `xgb_diagnosis.py`, `gnn.py`, `dqn.py` | Both | Model definitions + train/eval helpers |
| **`orchestrator/`** | `autonomous_loop.py` | AF-RT | Ensemble inference → RAN action |
| **`xapp/`** | `rt_inference.py`, `e2_bridge.py`, `kpi_stream.py` | AF-RT | Live loop + KPI bridge |
| **`config/`** | `default.yaml` | Both | SLA, FL hyperparams, paths, safety |

### 16.4 Feature schema (16 KPIs)

Input window: **30 timesteps × 16 features** (`seq_len=30`, `n_features=16`).

| # | Feature | Source (E2 SM) |
|---|---------|----------------|
| 1–2 | `thp_dl_mbps`, `thp_ul_mbps` | MAC / GTP |
| 3–4 | `prb_dl`, `prb_ul` | MAC |
| 5–6 | `bler_dl`, `bler_ul` | MAC |
| 7–8 | `snr_pusch`, `snr_pucch` | MAC |
| 9–10 | `mcs_dl`, `mcs_ul` | MAC |
| 11 | `rlc_delay_dl_ms` | RLC |
| 12–13 | `pdcp_vol_dl`, `pdcp_vol_ul` | PDCP |
| 14 | `harq_retx_ratio` | MAC |
| 15 | `bsr` | MAC |
| 16 | `cell_prb_util` | MAC |

**Labels:** GRU → next `thp_dl_mbps`; CNN → SLA violation (`thp_dl < 50 Mbps`).

### 16.5 FL configuration (`config/default.yaml`)

```yaml
fl:
  server_address: "0.0.0.0:8090"
  num_rounds: 20
  fraction_fit: 1.0
  min_fit_clients: 2
  min_available_clients: 2
  proximal_mu: 0.01          # FedProx — stabilizes non-IID sites
  local_epochs: 3
  learning_rate: 0.001
  batch_size: 64
  model_type: gru              # gru | cnn1d
  export_after_round: true     # → models_registry/ each round
```

**Why FedProx:** Private 5G campuses have **non-IID** traffic (factory vs office vs warehouse). FedProx adds a proximal term so local updates stay close to the global model — better convergence than plain FedAvg on heterogeneous sites.

### 16.6 FL round lifecycle (code path)

```text
1. fl/server.py::start_fl_server()
      └── ExportFedProx strategy (extends FedProx)

2. Each round:
      a. Server broadcasts global weights → clients
      b. fl/client_site.py::SiteClient.fit()
           • load local Parquet (site_X_sequences.parquet)
           • train GRU or CNN for local_epochs
           • return (weights, n_samples, {site_id})
      c. ExportFedProx.aggregate_fit()
           • FedProx weighted average
           • fl/model_registry.py::save_fl_parameters()
           • write global_gru.pt + fl_round_NNNN.json + latest_fl.json

3. xApp / orchestrator:
      • AutonomousOrchestrator._load_models() reads global_gru.pt / global_cnn.pt
      • rt_inference.py loop uses updated weights on next cycle
```

### 16.7 Train vs infer split

| Stage | Where | Input | Output | Latency |
|-------|-------|-------|--------|---------|
| **Ingest** | Site (batch) | `/tmp/xapp_db_*` SQLite | `site_X.parquet` | Minutes (offline) |
| **Local baseline** | Site or central | Parquet | `models_registry/local_*.pt` | Minutes |
| **FL train** | Central server + site clients | Parquet (local only) | `global_*.pt` | Hours |
| **Inference** | DU host xApp | Live KPI JSONL | Action + log | ~0.5 s |

**Rule:** FL never runs in the nearRT loop. Training is **async**; inference loads the latest exported checkpoint.

### 16.8 Quick start (framework only)

```bash
# 1. Synthetic data (no RAN required)
python3 scripts/generate_synthetic_data.py

# 2. Local baseline train
python3 scripts/train_local_baseline.py --data data/site_A_sequences.parquet

# 3. FL server (central / rApp)
./scripts/run_fl_server.sh
# or: python3 -m private5g_aioran.fl.server

# 4. FL clients (one terminal per site)
export FL_SERVER=<central-ip>:8090
./scripts/run_fl_client.sh site_A data/site_A_sequences.parquet
./scripts/run_fl_client.sh site_B data/site_B_sequences.parquet

# 5. Live ingest → Parquet (after monitor xApp run)
python3 scripts/ingest_e2_db.py --glob '/tmp/xapp_db_*' --site-id site_A

# 6. Inference (loads models_registry/global_*.pt)
python3 -m private5g_aioran.xapp.rt_inference --live --no-mock
```

### 16.9 Framework extension points

| Extension | Hook | Use case |
|-----------|------|----------|
| New FL strategy | Subclass `ExportFedProx` or swap `FedProx` in `server.py` | FedNova, FedAvg, custom aggregation |
| New federated model | Add to `models/`, branch in `client_site.py` | Federated GNN, transformer |
| Feature versioning | `pipeline/constants.py` + YAML `features.names` | Add KPM counters from OAI E2 |
| Model validation gate | After `save_fl_parameters()` | Block deploy if val MSE > threshold |
| A1 publish | `rapp/a1_publisher.py` (planned) | Push `global_*.pt` metadata to xApp |
| Hot reload | `AutonomousOrchestrator._load_models()` + file watch | Reload on `latest_fl.json` change |

### 16.10 Privacy & governance

| Data | Stays at site | Sent to central |
|------|---------------|-----------------|
| Raw KPI / SQLite / Parquet | **Yes** | No |
| Model weight tensors | — | **Yes** (FL rounds) |
| Sample count `n` | — | **Yes** (aggregation weight) |
| Site ID in metrics | — | Yes (debug only; strip for production) |

For regulated campuses (factory, hospital), FL is the **default** training mode — central learns a global policy without raw traces leaving the site.

---

## 17. AI-RAN project portfolio (RAN KPI–driven)

**Engineering principle:** AI must attach directly to **RAN KPIs** — not generic ML demos.  
Each project defines: **Input (E2/KPM)** → **Model** → **Control output** → **KPI impact**.

### 17.1 Domain map

| Domain | Projects | Primary KPI |
|--------|----------|-------------|
| **1. Scheduling** | P1, P2, P3, P9 | Throughput ↑, Latency ↓, Retransmission ↓ |
| **2. Beamforming** | P4, P5, P6 | SINR ↑, BLER ↓, RLF ↓ |
| **3. Mobility** | P7, P8 | Ping-pong ↓, HO failure ↓ |
| **4. Timing** | P13 | Sync failure ↓, holdover readiness |
| **5. QoS / Slicing** | P10, P11 | SLA ↑, slice isolation |
| **6. Energy saving** | P12 | Power ↓ |
| **7. Anomaly detection** | P14, P15 | MTTR ↓, OAM automation |
| **8. Federated learning** | FL1–FL8 (§18) | Multi-site learning without raw KPI export |

### 17.2 Full portfolio

| # | Project | RAN inputs (E2/KPM) | Model | Control output | Target KPI |
|---|---------|---------------------|-------|----------------|------------|
| **P1** | AI PRB Scheduler | CQI, BSR, HARQ, UE count, PRB util | RL / XGBoost | PRB allocation weights | Throughput ↑, latency ↓ |
| **P2** | AI MCS Selection | CQI, SINR, BLER | DNN | Optimal MCS index | Spectral efficiency ↑ |
| **P3** | HARQ Failure Prediction | CQI, BLER, HARQ history | XGBoost | HARQ failure probability | Retransmission ↓ |
| **P4** | AI Beam Selection | PMI, RI, CQI, CSI-RS | DNN | Beam ID | SINR ↑ |
| **P5** | Beam Failure Prediction | RSRP, SINR, BLER | LSTM | Beam failure score | RLF ↓ |
| **P6** | Mobility-aware Beam Tracking | Location, speed, beam history | LSTM | Next beam ID | Beam switch ↓ |
| **P7** | AI Handover Optimization | RSRP, RSRQ, SINR, speed | RF / XGBoost | A3 offset, TTT | Ping-pong ↓ |
| **P8** | HO Failure Prediction | HO logs, RRC events | LSTM | HO success probability | HO failure ↓ |
| **P9** | Traffic Prediction | PRB, throughput, UE count | LSTM / GRU | Future load forecast | Resource planning |
| **P10** | QoS-aware Scheduler | 5QI, delay, BSR | RL | QoS scheduling policy | SLA ↑ |
| **P11** | Slice Admission Control | Slice load, PRB usage | DQN | Accept / reject | Slice SLA ↑ |
| **P12** | Energy Saving | Traffic pattern, PRB util | RL | Cell sleep / DRX policy | Power ↓ |
| **P13** | O-RAN Timing Health | PTP offset, TAE, SyncE | Isolation Forest | Timing alarm | Sync failure ↓ |
| **P14** | DU Anomaly Detection | CPU, HARQ, latency, KPI | Autoencoder | Anomaly score | OAM automation |
| **P15** | KPI Root Cause Analysis | KPI + logs | XGB / LLM-RAG | Root cause label | MTTR ↓ |

### 17.3 Testbed fit (this lab)

| # | Project | E2 features today | Lab gap | Phase |
|---|---------|-------------------|---------|-------|
| P1 | AI PRB Scheduler | `prb_*`, `bsr`, `harq_retx_ratio`, `cell_prb_util`, `thp_*` | E2 MAC control stub | **1** ⭐ |
| P2 | AI MCS Selection | `mcs_*`, `snr_*`, `bler_*` | MCS actuation hook | 1 |
| P3 | HARQ Failure Prediction | `harq_retx_ratio`, `bler_*`, `mcs_*` | HARQ history window | 1 |
| P4 | AI Beam Selection | — | PMI/RI/CSI-RS not in MAC SM yet; O-RU 7.2 | 4 |
| P5 | Beam Failure Prediction | `snr_*`, `bler_*` | RSRP, beam-level KPI | 4 |
| P6 | Mobility Beam Tracking | — | TA, mobility trace | 4 |
| P7 | AI Handover Optimization | — | Multi-cell / second gNB | 4 |
| P8 | HO Failure Prediction | — | HO event logging | 4 |
| P9 | Traffic Prediction | `prb_*`, `thp_*`, UE count (monitor xApp) | Multi-UE load gen | **2** ⭐ |
| P10 | QoS-aware Scheduler | `bsr`, `rlc_delay_dl_ms`, 5QI (GTP) | RC QoS control | **1–2** ⭐ |
| P11 | Slice Admission Control | PRB, slice SST (lab SST=1) | Multi-slice Open5GS | **2** ⭐ |
| P12 | Energy Saving | `cell_prb_util`, traffic pattern | OAI sleep API | 5 |
| P13 | Timing Health | PTP/SyncE (host metrics) | E2 timing SM / Prometheus | **3** ⭐ |
| P14 | DU Anomaly Detection | KPI + host CPU (Prometheus) | Autoencoder pipeline | 3 |
| P15 | KPI RCA | 16-feature KPM + logs | XGB exists; LLM-RAG optional | 3 |

**Maps to existing code:** P1/P9/P10 overlap `orchestrator/` + `rt_inference.py`; P15 overlaps `xgb_diagnosis.py`; P9 overlaps `KPI_GRU`.

### 17.4 Domain detail — scheduling (P1–P3, P9)

**P1 — AI PRB Scheduler**  
- **Input:** CQI proxy (`snr_*`), `bsr`, `harq_retx_ratio`, UE count, `cell_prb_util`  
- **Train:** Local DQN/XGB on Parquet; **FL:** see FL1 (§18)  
- **Output:** E2 MAC — PRB weight per UE / priority class  
- **KPI:** Cell DL throughput +10–20%, p99 latency ↓  
- **Testbed:** `write_ctrl_mac_sm` + FlexRIC MAC SM (Project enabler E1, §20)

**P2 — AI MCS Selection**  
- **Input:** `mcs_dl`, `snr_pusch`, `bler_dl`  
- **Output:** Recommended MCS cap / floor → MAC policy hint  
- **KPI:** Spectral efficiency (bps/Hz) ↑, BLER stable  

**P3 — HARQ Failure Prediction**  
- **Input:** `harq_retx_ratio`, `bler_dl`, `mcs_dl`, rolling window  
- **Output:** Pre-emptive MCS downgrade before HARQ collapse  
- **KPI:** Retransmission ratio ↓  

**P9 — Traffic Prediction**  
- **Input:** `prb_dl`, `thp_dl_mbps`, UE count  
- **Output:** Load forecast → proactive PRB reservation / scaling alert  
- **KPI:** Proactive resource planning; overlaps FL4 (§18)

### 17.5 Domain detail — beamforming (P4–P6)

**P4 — AI Beam Selection**  
- **Input:** PMI, RI, CQI, CSI-RS SINR  
- **Output:** Beam ID for O-RU / DU coordination  
- **KPI:** SINR +2–4 dB, BLER ↓  
- **Note:** Requires CSI extension beyond current 16-feature MAC KPM; commercial O-RU may expose via vendor API or future E2 SM  

**P5 — Beam Failure Prediction**  
- **Input:** RSRP, SINR, BLER trend  
- **Output:** Beam failure score → proactive beam switch  
- **KPI:** RLF ↓  

**P6 — Mobility-aware Beam Tracking**  
- **Input:** UE speed, beam history, TA  
- **Output:** Predicted next beam → reduce switch count  
- **KPI:** Beam switch rate ↓  

### 17.6 Domain detail — mobility (P7–P8)

**P7 — AI Handover Optimization**  
- **Input:** RSRP, RSRQ, SINR, speed  
- **Output:** Optimized A3 offset, TTT  
- **KPI:** Ping-pong ↓  

**P8 — HO Failure Prediction**  
- **Input:** HO logs, RRC reconfiguration events  
- **Output:** HO success probability → delay or skip HO  
- **KPI:** HO failure rate ↓  
- **Note:** Needs multi-cell lab (second OAI gNB or neighbor sim)

### 17.7 Domain detail — timing, QoS, energy, anomaly (P10–P15)

**P10 — QoS-aware Scheduler** — 5QI + `rlc_delay_dl_ms` + `bsr` → RL policy → E2 MAC/RC; **SLA ↑**  
**P11 — Slice Admission Control** — slice PRB + load → DQN accept/reject; **slice SLA ↑**  
**P12 — Energy Saving** — traffic pattern → RL cell sleep / DRX; **power ↓**  
**P13 — O-RAN Timing Health** — PTP offset, TAE, SyncE, GNSS lock → Isolation Forest alarm; fits **PTP Grandmaster** lab background (cores 30–31)  
**P14 — DU Anomaly Detection** — host CPU + HARQ + KPI autoencoder → OAM alert  
**P15 — KPI Root Cause Analysis** — KPM + logs → XGB (now) / LLM-RAG (later); **MTTR ↓**

---

## 18. Federated Learning project portfolio

FL is the **multi-campus differentiator** — local DU trains on local KPI; central aggregates **weights only**.

### 18.1 FL architecture (per project)

```text
Local DU                          Central (Non-RT RIC / rApp)
─────────                         ────────────────────────────
E2 KPM → feature_builder          Flower server (FedProx/FedAvg)
       → local Parquet                    ▲
       → local train                       │ weights only
       → upload weights ──────────────────┘
                                          aggregate
                                               │
                                          global model
                                               │
                                          A1 publish ──► nearRT xApp ──► E2 control
```

### 18.2 FL projects

| FL# | Project | Local inputs | Local train | Aggregator | Inference output | Expected KPI |
|-----|---------|--------------|-------------|------------|------------------|--------------|
| **FL1** | Federated PRB Scheduler | CQI, BSR, HARQ, UE count, PRB util | Scheduler model (RL/XGB) | FedAvg / FedProx | Optimal PRB allocation | Cell TP +10–20% |
| **FL2** | Federated Beam Selection | CSI, PMI, RI, CQI, SINR | Beam selection DNN | FedAvg | Best beam ID | SINR +2–4 dB, BLER ↓ |
| **FL3** | Federated Mobility Prediction | TA, RSRP, RSRQ, speed, PCI | LSTM mobility model | FedProx | Future cell / proactive HO | HO failure ↓ |
| **FL4** | Federated Traffic Prediction | PRB, UE count, traffic volume | GRU/LSTM | FedProx | Future traffic load | Resource planning |
| **FL5** | Federated Slice Management | Slice KPI, 5QI, PRB, latency | Congestion classifier | FedProx | Admission policy | SLA ↑ |
| **FL6** | Federated Timing Health | PTP offset, freq offset, SyncE, GNSS, TAE | Degradation predictor | FedAvg | Alarm + holdover rec | Timing outage ↓ |
| **FL7** | Federated HARQ Failure Prediction | CQI, MCS, BLER, HARQ history | XGBoost | FedAvg | HARQ fail prob → MCS adj | Retransmission ↓ |
| **FL8** | Federated O-RAN KPI Analytics | KPM, PRB, TP, latency, HO KPI | Trend + anomaly model | FedProx | A1 policy update | Closed-loop optimization |

### 18.3 FL project detail

**FL1 — Federated PRB Scheduler** (highest priority)  
```text
Input:  CQI, BSR, HARQ, UE count, PRB utilization (E2 MAC)
Train:  Local scheduler model per DU site
Upload: Model weights only
Agg:    FedAvg or FedProx (μ=0.01)
Infer:  xApp → E2 MAC PRB weights
KPI:    Cell throughput +10~20%
Code:   Extend fl/client_site.py + new SchedulerPolicy model; maps to P1
```

**Detailed design:** [Federated_PRB_Schedule.md](Federated_PRB_Schedule.md) — source analysis, Live KPI at E2, examples, deployment phases, **Mermaid diagrams §10**.

**FL1 architecture (summary):**

```mermaid
flowchart LR
    E2["O-DU E2 Agent<br/>CQI BSR HARQ PRB"] --> RIC["FlexRIC fn 142"]
    RIC --> DB["SQLite / JSONL"]
    DB --> FL["FL Client local train"]
    FL -->|weights| SRV["Flower FedProx"]
    SRV --> GM["global_scheduler.pt"]
    GM --> xApp["prb_scheduler_xapp"]
    xApp -->|E2 CONTROL| E2
    xApp --> KPI["Cell TP +10-20%"]
```

**FL2 — Federated Beam Selection**  
```text
Input:  CSI, PMI, RI, CQI, SINR
Train:  Beam selection DNN per site (different antenna / O-RU profiles)
Agg:    FedAvg
Infer:  Best beam ID
KPI:    SINR +2~4 dB, BLER reduction
Gap:    CSI-RS KPM extension + O-RU coordination
```

**FL3 — Federated Mobility Prediction**  
```text
Input:  TA, RSRP, RSRQ, speed, PCI
Infer:  Future serving cell → proactive handover trigger
KPI:    HO failure reduction
Gap:    Multi-cell lab, mobility trace ingest
```

**FL4 — Federated Traffic Prediction**  
```text
Input:  PRB, UE count, traffic volume (pdcp_vol_*)
Train:  GRU/LSTM — already closest to current KPI_GRU + FedProx
Infer:  Load forecast → scaling / PRB reservation
KPI:    Better resource planning
Code:   Near-ready in private5g-aioran (§16)
```

**FL5 — Federated Slice Management**  
```text
Input:  Slice KPI, 5QI, PRB, latency
Infer:  Slice congestion prediction → admission accept/reject
KPI:    Slice SLA improvement
Stack:  Open5GS slice + E2 GTP/KPM + RC control
```

**FL6 — Federated Timing Health Monitoring**  
```text
Input:  PTP offset, frequency offset, SyncE state, GNSS lock, TAE
Infer:  Timing degradation prediction → alarm, holdover recommendation
KPI:    Reduced timing outage
Fit:    Strong match to PTP Grandmaster lab (oai_gnb_fhi72_env.conf NUMA1 cores 30–31)
Stack:  Prometheus node_exporter + custom FL client (non-KPM features)
```

**FL7 — Federated HARQ Failure Prediction**  
```text
Input:  CQI, MCS, BLER, HARQ history
Infer:  HARQ failure probability → MCS adjustment
KPI:    Retransmission reduction
Code:   XGBoost FL client variant of client_site.py
```

**FL8 — Federated O-RAN KPI Analytics**  
```text
Input:  Full KPM set — PRB, throughput, latency, HO KPI
Infer:  KPI trend + anomaly → A1 policy refresh
Output: Closed-loop optimization policy to nearRT xApps
Code:   Meta-layer over FL4 + FL1; feeds A1 publisher (§20 E3)
```

### 18.4 FL ↔ nearRT mapping

| FL project | rApp (train) | xApp (infer) | E2 SM | A1 |
|------------|--------------|--------------|-------|-----|
| FL1 | `fl/server.py` + scheduler model | PRB policy xApp | MAC | Policy |
| FL2 | Beam DNN FL | Beam xApp | Custom / RC | Model |
| FL3 | Mobility LSTM FL | HO advisory xApp | RC | Policy |
| FL4 | `KPI_GRU` FedProx | Load forecast xApp | KPM | Model |
| FL5 | Slice classifier FL | Admission xApp | RC + MAC | Policy |
| FL6 | Timing FL client | Timing alarm xApp | OAM / custom | Alarm |
| FL7 | XGB FL client | MCS advisor xApp | MAC | Model |
| FL8 | KPI analytics FL | Policy orchestrator | KPM | Policy |

---

## 19. Architect-level AI-RAN program (6–12 months)

**Top 5 projects** to build a credible **AI-RAN platform** on this testbed:

| Priority | Project | AI | FL | Phase | Stack |
|----------|---------|:--:|:--:|-------|-------|
| ⭐⭐⭐⭐⭐ | **FL1** Federated PRB Scheduler | ✓ | ✓ | 1–2 | OAI MAC E2, FlexRIC, Flower |
| ⭐⭐⭐⭐⭐ | **FL2** Federated Beam Selection | ✓ | ✓ | 4 | O-RU CSI extension, FlexRIC |
| ⭐⭐⭐⭐⭐ | **FL4** Federated Traffic Prediction | ✓ | ✓ | 2 | GRU + FedProx (existing) |
| ⭐⭐⭐⭐ | **FL6** Federated Timing Health | ✓ | ✓ | 3 | PTP/SyncE, Prometheus, Grafana |
| ⭐⭐⭐⭐ | **FL5** Federated Slice Admission | ✓ | ✓ | 2–3 | Open5GS, RC SM, DQN |

### 19.1 Six-month milestone plan

| Month | Milestone | Projects | KPI proof |
|-------|-----------|----------|-----------|
| **M1–M2** | E2 KPI pipeline + dashboard | E2, E4, P9 baseline | Live KPM in Grafana |
| **M2–M4** | FL4 traffic + FL1 PRB (recommend mode) | FL4, FL1, P1 | Throughput trend forecast; PRB policy logged |
| **M4–M6** | E2 MAC closed-loop + FL5 slice | E1, FL5, P10, P11 | SLA ↑ on iperf UE; slice admit/reject demo |
| **M6–M8** | FL6 timing + P14 anomaly | FL6, P13, P14 | PTP alarm before holdover; anomaly on injected fault |
| **M8–M10** | FL2 beam (CSI path) + A1 deploy | FL2, E3, P4 | SINR improvement on O-RU |
| **M10–M12** | FL8 closed-loop + multi-DU edge RIC | FL8, E5, FL3 | Full A1 → xApp → E2 loop at 2 DUs |

### 19.2 Platform stack (target end state)

When Top 5 + enablers complete on **OpenAirInterface + Open5GS + FlexRIC + Prometheus + Grafana + Docker/K8s**:

```text
Data Collection (KPM / E2 / PTP metrics)
              ↓
Feature Engineering (pipeline/ — 16+ RAN features)
              ↓
Local Training (DU / site — Parquet, no raw export)
              ↓
Federated Learning (Flower FedProx — rApp on Non-RT RIC)
              ↓
Global Model (models_registry/ — GRU, scheduler, slice, timing)
              ↓
Near-RT RIC xApp (FlexRIC — inference ~0.5 s)
              ↓
A1 Policy / E2 Control (nonrtric → xApp → O-DU MAC/RC)
              ↓
Closed-Loop RAN KPI Optimization
```

This is a complete **AI-RAN platform** — not a single model demo.

---

## 20. Platform enabler projects

These are **not** RAN AI use cases — they unlock P1–P15 and FL1–FL8 on the testbed.

| Enabler | Purpose | Enables | Est. |
|---------|---------|---------|------|
| **E1** | E2 closed-loop MAC control (`write_ctrl_mac_sm`) | P1, FL1, P10 | 4–8 wk |
| **E2** | KPI observability (Prometheus + Grafana) | All projects | 1–2 wk |
| **E3** | A1 model & policy registry (nonrtric) | FL8, all FL deploy | 3–4 wk |
| **E4** | Automated KPI → Parquet → FL pipeline | FL1–FL8 | 2–3 wk |
| **E5** | Edge-centralized nearRT-RIC (multi-DU) | Multi-site FL infer | 4–8 wk |
| **E6** | SLA / RAN regression harness (CI) | Safe iteration on P1–P15 | 2–3 wk |

**Build order:**

```text
Enablers:  E2 → E4 → E6 → E1 → E3 → E5
RAN AI:    P9/FL4 → P1/FL1 → P10/P11/FL5 → P13/FL6 → P4/FL2 → FL8
Mobility:  P7/P8/FL3 (after multi-cell)
```

---

## 21. References

| Resource | Path / URL |
|----------|------------|
| private5g-aioran DESIGN | `open5g-ran-core/sources/private5g-aioran/docs/DESIGN.md` |
| Integration guide | `open5g-ran-core/sources/private5g-aioran/docs/INTEGRATION.md` |
| FL server / client | `private5g-aioran/private5g_aioran/fl/server.py`, `client_site.py` |
| **FL1 Federated PRB Scheduler design** | [Federated_PRB_Schedule.md](Federated_PRB_Schedule.md) |
| Orchestrator | `private5g_aioran/orchestrator/autonomous_loop.py` |
| Flower (FL) | https://flower.dev/ |
| OAI E2 Agent | `openairinterface5g-v26.w14/openair2/E2AP/README.md` |
| OAI MAC control stub | `openair2/E2AP/RAN_FUNCTION/CUSTOMIZED/ran_func_mac.c` |
| FlexRIC | https://gitlab.eurecom.fr/mosaic5g/flexric |
| O-RAN SC Non-RT RIC | https://github.com/o-ran-sc/nonrtric |
| Lab CPU / PTP env | `open5g-ran-core/configs/gnb/env/oai_gnb_fhi72_env.conf` |
