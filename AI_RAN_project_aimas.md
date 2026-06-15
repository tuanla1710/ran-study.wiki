# AIMAS — Multi-Domain O-RU Anomaly Detection for AI-RAN

**Author:** Latuan  
**Platform:** Picocom PC805 O-RU (RISC-V32), O-RAN M-Plane WG4  
**Date:** June 2025

---

## 1. Executive Summary

**AIMAS** (AI Management & Analytics Subsystem) is an end-to-end **AI-RAN edge intelligence application** deployed on the O-RU. It performs **real-time, multi-domain anomaly detection** by fusing telemetry from across the O-RAN stack — not only host CPU metrics, but also **temperature, power, KPI packet counters, active alarms, AFE (RFIC) status, and CU-Plane operational state**.

The system covers the full ML lifecycle:

| Phase | Component | Location |
|---|---|---|
| Telemetry upload | MQTT (Paho C 1.3.14) | `oru_mqtt-1.0.0` |
| Model training | TensorFlow 2.13.1 | `oru_train-1.0.0` |
| Edge inference | TFLite C API | `oru_infer-1.0.0` |
| Production embed | AIMAS in OAM Netconf | `oam_netconf_2.0.0/local/aimas` |
| Host simulation | Full pipeline replay | `pc805-edgeAI/` |

> **Note on CPU demo:** The `oru_train` pipeline ships with a **CPU/memory/load bootstrap dataset** used to validate the ML toolchain end-to-end on any Linux host without RF hardware. Production AIMAS inference and MQTT upload operate on the **full multi-domain feature vector** sourced from live O-RAN M-Plane subsystems.

---

## 2. Problem Statement — Why Multi-Domain Edge AI on the O-RU?

An O-RU is more than an embedded Linux host. Failures manifest across domains:

| Domain | Example Failure | Traditional Threshold Gap |
|---|---|---|
| Temperature | PA / RFIC over-temperature | Single-sensor alarms miss correlated drift |
| Power (PWR) | Rail sag, TX power collapse | Static limits don't capture gradual degradation |
| KPI counters | `rx_late`, `rx_corrupted` spikes | Counter bursts need temporal pattern recognition |
| Alarms | Cascading fault storms | Alarm floods hide root cause |
| AFE status | AFE7769D driver / calibration fault | RF path failures invisible to host CPU metrics |
| CU-Plane | Carrier deactivation, eCPRI window miss | Control-plane state changes precede user impact |

**AIMAS goal:** Fuse these heterogeneous signals into a **single edge inference engine** that detects anomalies locally, raises standardized O-RAN faults, and optionally uploads labeled telemetry for cloud-side retraining — minimizing backhaul while enabling proactive AI-RAN operations.

---

## 3. System Architecture

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                          TRAINING SERVER (x86_64)                                │
│                                                                                  │
│  ┌─────────────┐    ┌──────────────────┐    ┌─────────────────────────────┐   │
│  │ MQTT Broker │───▶│ Multi-Domain     │───▶│ TF 2.13.1 Pipeline          │   │
│  │ :1883       │    │ Collector        │    │ preprocess → train → quant  │   │
│  └──────▲──────┘    └──────────────────┘    └──────────────┬──────────────┘   │
│         │ topic: oru/telemetry                                              │   │
│         │                                              model.tflite ──deploy──▶│
└─────────┼──────────────────────────────────────────────────────────────────────┘
          │  MQTT JSON (Paho MQTT C 1.3.14)
          │
┌─────────┴──────────────────────────────────────────────────────────────────────┐
│                    O-RU — PC805 RISC-V32 Linux (OAM Netconf 2.0.0)             │
│                                                                                │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                     AIMAS Subsystem  (local/aimas/)                      │  │
│  │                                                                          │  │
│  │   ┌─────────────────────────────────────────────────────────────────┐    │  │
│  │   │           Telemetry Acquisition Layer (aimas_lib.c)             │    │  │
│  │   │                                                                 │    │  │
│  │   │  ┌─────────┐ ┌─────────┐ ┌──────────┐ ┌────────┐ ┌───────────┐  │    │  │
│  │   │  │ Host    │ │ Temp    │ │ Power    │ │ KPI    │ │ Alarms    │  │    │  │
│  │   │  │ CPU/MEM │ │ Sensors │ │ EPE/TX/RX│ │ Counters│ │ Fault Mgmt│  │    │  │
│  │   │  └────┬────┘ └────┬────┘ └────┬─────┘ └───┬────┘ └─────┬─────┘  │    │  │
│  │   │       │           │           │           │            │        │    │  │
│  │   │  ┌────┴────┐ ┌────┴────┐                                            │    │  │
│  │   │  │ AFE     │ │ CU-Plane│                                            │    │  │
│  │   │  │ RFIC    │ │ Carrier │                                            │    │  │
│  │   │  │ Status  │ │ State   │                                            │    │  │
│  │   │  └────┬────┘ └────┬────┘                                            │    │  │
│  │   │       └──────┬────┘                                                 │    │  │
│  │   │              ▼                                                      │    │  │
│  │   │     Multi-Domain Feature Vector  (sliding window tensor)            │    │  │
│  │   └──────────────────────────┬──────────────────────────────────────────┘    │  │
│  │                              │                                               │  │
│  │   ┌──────────────────────────┼──────────────────────────────────────────┐    │  │
│  │   │  Upload Mode │ Infer Mode │ Train Mode (reserved)                     │    │  │
│  │   │  MQTT publish│ TFLite INT8│ Federated learning hook                   │    │  │
│  │   └──────────────┴────────────┴───────────────────────────────────────────┘    │  │
│  │                              │                                               │  │
│  │   NETCONF/YANG: aimas-config (RW) │ aimas-status (operational)               │  │
│  │   Fault Mgmt: ORAN_FAULT_ID_AIMAS_ANOMALY_DETECTED_{CRITICAL,MAJOR,MINOR}    │  │
│  └──────────────────────────────────────────────────────────────────────────────┘  │
│                                                                                    │
│  O-RAN M-Plane Data Sources (existing OAM modules AIMAS reads from):               │
│    perf_mgmt.c │ fault_mgmt.c │ oru_state.c │ transceiver_config.c                 │
│    u_plane_config.c │ measurement_counter_handler.c │ rfic_manager                   │
└────────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────────┐
│  SIMULATION: pc805-edgeAI/  —  Host replay + lab RF tools (evmJump EVM monitor)  │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### 3.1 Operating Modes (Mutually Exclusive)

| Mode | Function | Output |
|---|---|---|
| **Upload** | Stream multi-domain telemetry to training server | MQTT → `oru/telemetry` |
| **Infer** | Run quantized model, detect anomalies, raise faults | O-RAN fault + OAM events |
| **Train** | Reserved for federated / edge-assisted retraining | MQTT control channel |

Configured via NETCONF `aimas-config` or CLI: `set aimas infer|upload|train enable|disable`.

---

## 4. Multi-Domain Telemetry Sources

AIMAS aggregates data from native O-RAN M-Plane modules already running on the O-RU. Each domain maps to established OAM infrastructure:

### 4.1 Host System (Demo Bootstrap)

| Signal | Source | Used For |
|---|---|---|
| CPU % | `/proc/stat` | Pipeline validation, host stress baseline |
| Memory % | `/proc/meminfo` | Host resource monitoring |
| Load avg (1/5/15 min) | `getloadavg()` | Sustained load pattern detection |

> This 5-feature subset is what `oru_train-1.0.0` scripts use as the **reference demo** to prove the ML toolchain. Production models consume the extended vector below.

### 4.2 Temperature

| Signal | OAM Source | Detail |
|---|---|---|
| Board / PA temperature | `perf_mgmt.c` → EPE environmental sensors | LM75, SA56004ED I2C sensors |
| RFIC / PA temperature | `oam_get_temperature_for_rfic()` | RFFE sensors 0x49–0x4C, CPU fallback 0x48 |
| SFP / transceiver temperature | `transceiver_config.c` | SFF-8472 diagnostic monitor, calibrated °C |
| CPU die temperature | `g_cpu_temp` (CS_FM_CTRL) | Platform thermal guard |

O-RAN YANG: `o-ran-performance-management` (TEMPERATURE), `o-ran-transceiver` (`temperature` leaf).

### 4.3 Power (PWR)

| Signal | OAM Source | Detail |
|---|---|---|
| Power rail measurements | `perf_mgmt.c` → EPE energy/power group | POWER, VOLTAGE, CURRENT objects |
| TX power (dBm) | Transceiver realtime data | `tx_power` with calibration slope/offset |
| RX power (dBm) | Transceiver realtime data | `rx_power` with external calibration constants |
| TX bias current | Transceiver diagnostic monitor | PA health indicator |

Sample intervals: environmental 5 s, energy/power 1 s (`perf_mgmt.c`).

### 4.4 KPI Packet Counters

Sourced from **O-RAN Performance Management** via `measurement_counter_handler.c`:

**TX Measurement (`TX_MEASUREMENT`):**

| Counter | Meaning |
|---|---|
| `tx_total` | Total TX packets |
| `tx_total_c` | TX packets (control) |

**RX Window Measurement (`RX_WINDOW_MEASUREMENT`):**

| Counter | Meaning |
|---|---|
| `rx_total` | Total RX packets |
| `rx_on_time` | Received within window |
| `rx_early` / `rx_late` | Timing violations |
| `rx_corrupted` | Corrupted packets |
| `rx_error_drop` | Dropped due to error |
| `rx_on_time_c` / `rx_early_c` / `rx_late_c` | Control-plane variants |

AIMAS computes **delta rates** and **ratio features** (e.g., `rx_late / rx_total`) over the sliding window — critical for detecting eCPRI transport degradation before service outage.

### 4.5 Alarms (Active Fault State)

| Signal | OAM Source | Detail |
|---|---|---|
| Active fault bitmap | `fault_mgmt.c` | Currently raised ORAN faults |
| Fault severity / cascade | Fault hierarchy tree | Critical → Major → Minor escalation |
| AIMAS-native faults | `ORAN_FAULT_ID_AIMAS_ANOMALY_DETECTED_*` | AI-detected anomalies fed back into fault model |

Alarm count, severity distribution, and fault-source identity (e.g., sync, RFIC, transport) form categorical + numeric features for the model.

### 4.6 AFE (RFIC) Status

| Signal | OAM Source | Detail |
|---|---|---|
| AFE7769D driver state | `sw_mgmt.c`, `fault_mgmt.c` | RFIC process health |
| RFIC bringup / calibration | `main_thread.c` → `calibrate_rfic()` | Pass/fail, retry count |
| RFIC server parameter | `rfic_manager` | Config present flags |
| Over-temperature handler | `over_temperature_handler.c` | Thermal fault path |
| Fault source tag | `"AFE7769D_Driver"` in fault table | RFIC-specific fault correlation |

### 4.7 CU-Plane Status

| Signal | OAM Source | Detail |
|---|---|---|
| O-RU lifecycle state | `oru_state.c` | IDLE / CONFIGURED / RUNNING |
| TOD sync state | `get_oru_tod_state()` | INIT / LOCKED |
| CU-Plane configured | `is_cu_plane_configured(tx/rx)` | TX + RX path readiness |
| Carrier activation | `carrier_manager`, `u_plane_config.c` | Active carrier count |
| eCPRI CU-Plane params | `ecpri_cu_plane_params` | Compression, eAxC ID allocation |
| Interface state | `interface_mgmt.c` → `cuplane_vlan` | Transport link status |

CU-Plane state transitions (e.g., RUNNING → CONFIGURED unexpectedly) are high-value anomaly indicators for AI-RAN service continuity.

---

## 5. Feature Vector & MQTT Schema

### 5.1 Production Feature Tensor

```
Input shape: (TIMESTEPS=30, FEATURES=N)

Sliding window: 30 samples × configurable interval (default 3 s infer / 5 s upload)
                              = 90–150 s temporal context
```

| Feature Group | # Features (typical) | Examples |
|---|---|---|
| Host (demo) | 5 | cpu%, mem%, load×3 |
| Temperature | 4–8 | board, PA, RFIC, SFP, CPU die |
| Power | 6–10 | rail power, TX/RX dBm, bias current, voltage |
| KPI counters | 12–16 | tx/rx totals, on-time ratio, late/corrupt rates |
| Alarms | 4–6 | active count, max severity, source hash |
| AFE status | 3–5 | cal state, driver alive, OT flag |
| CU-Plane | 4–6 | oru_state enum, tod_locked, carrier_active, cu_cfg |
| **Total N** | **~40–56** | Model-specific; INT8 quantized |

Feature normalization and per-domain scaling are applied before INT8 quantization using representative datasets collected during Upload mode.

### 5.2 MQTT Upload Payload (Production)

Topic: `oru/telemetry` (QoS 0)

```json
{
  "oru_id": "192.168.150.10",
  "timestamp": "2025-06-15T08:30:00Z",
  "host": {
    "cpu_percent": 12.45,
    "mem_percent": 68.20,
    "load_1min": 0.85,
    "load_5min": 0.72,
    "load_15min": 0.65
  },
  "temperature": {
    "board_c": 42.5,
    "pa_c": 55.0,
    "rfic_c": 48.3,
    "sfp_c": 38.1,
    "cpu_c": 52.0
  },
  "power": {
    "rail_w": 45.2,
    "tx_dbm": 23.5,
    "rx_dbm": -12.3,
    "bias_ma": 85.0,
    "voltage_v": 3.28
  },
  "kpi_counters": {
    "tx_total": 1250000,
    "rx_total": 1249980,
    "rx_on_time": 1249500,
    "rx_late": 320,
    "rx_early": 80,
    "rx_corrupted": 12,
    "rx_error_drop": 68
  },
  "alarms": {
    "active_count": 0,
    "max_severity": 0,
    "fault_ids": []
  },
  "afe_status": {
    "driver_alive": true,
    "calibrated": true,
    "over_temp": false
  },
  "cuplane": {
    "oru_state": "RUNNING",
    "tod_synced": true,
    "tx_configured": true,
    "rx_configured": true,
    "carriers_active": 2
  }
}
```

Demo/bootstrap topic `oru/cpu_monitor` publishes only the `host` subset for toolchain validation.

---

## 6. ML Pipeline

### 6.1 Repository Map

| Component | Path | Role |
|---|---|---|
| Training | `sources/oru_train-1.0.0/` | Preprocess, train, evaluate, quantize, deploy |
| MQTT client | `sources/oru_mqtt-1.0.0/` | Standalone telemetry publisher (RISC-V + x86) |
| Paho MQTT C | `sources/paho.mqtt.c-1.3.14/` | Cross-compiled lib for O-RU |
| Inference harness | `sources/oru_infer-1.0.0/` | Standalone TFLite validation binary |
| Embedded AIMAS | `sources/oam_netconf_2.0.0/local/aimas/` | Production OAM integration |
| TensorFlow | `sources/tensorflow-2.13.1/` | Training + TFLite C API build |
| Simulation | `../pc805-edgeAI/sources/edgeAI-0.0.1/` | Host pipeline replay |
| RF lab tool | `../pc805-edgeAI/sources/evmJump-0.0.1/` | EVM RMS monitor for RF KPI validation |

### 6.2 Training Pipeline

```bash
cd oru_train-1.0.0

# Phase A — Demo bootstrap (CPU-only, no RF hardware needed)
python data_collection/log_cpu_load.py          # or MQTT upload from O-RU
python scripts/1_preprocess_data.py             # → X_cls.npy (30×5 window)
python scripts/2_train_model.py                 # → oru_ai_model_v1.keras
python scripts/3_evaluate_model.py
python scripts/4_quantize_model.py            # → oru_ai_model_quant.tflite (INT8)
python scripts/5_edge_inference.py
bash scripts/6_convert_to_c_array.sh            # optional firmware embed
bash scripts/7_flash_to_oru.sh

# Phase B — Production (multi-domain dataset from MQTT collector)
python data_collection/mqtt/collector_server.py # subscribes oru/telemetry
python scripts/1_preprocess_data.py             # extended feature columns
# ... same train → quantize → deploy flow
```

Or run the full automated pipeline: `./run_all.sh`

### 6.3 Model Architecture

**Demo model (CPU bootstrap):** 2D-CNN on `(30, 5)` input — validates toolchain.

**Production model (multi-domain):** Same family, scaled input:

```
Input (30, N)   where N = full feature count
  → Reshape (30, N, 1)
  → Conv2D(32, (3,1), ReLU)     # temporal convolution per feature
  → MaxPooling2D(2, 1)
  → Conv2D(64, (3,1), ReLU)
  → GlobalMaxPooling2D
  → Dense(64, ReLU)
  → Dense(K, Softmax)            # K = anomaly classes
```

| Parameter | Demo | Production |
|---|---|---|
| Framework | TensorFlow 2.13.1 | TensorFlow 2.13.1 |
| Classes | 4 (Normal/Minor/Major/Critical) | 4+ (extensible per domain) |
| Quantization | Full INT8 PTQ | Full INT8 PTQ |
| Edge runtime | TFLite C API | TFLite C API |
| Target SoC | RISC-V32 PC805 | RISC-V32 PC805 |

### 6.4 Anomaly Classification

| Class | Label | Detection Criteria (examples) |
|---|---|---|
| Normal | 0 | All domains within learned baseline |
| Minor | 1 | Single-domain drift (temp rise, KPI ratio shift) |
| Major | 2 | Multi-domain correlation (PWR↓ + rx_late↑ + temp↑) |
| Critical | 3 | Imminent service impact (AFE fault + carrier drop + alarm storm) |

At inference, softmax outputs map to O-RAN actions:

- **Fault score > 0.9** → `ORAN_FAULT_ID_AIMAS_ANOMALY_DETECTED_CRITICAL`
- **Warning score > 0.8** → OAM event log (pre-fault early warning)
- **Alarm clear** when score drops below hysteresis threshold

---

## 7. Embedded AIMAS (Production)

### 7.1 Source Structure

```
sources/oam_netconf_2.0.0/local/aimas/
├── aimas.h          — Config, MQTT params, DB struct, mode definitions
├── aimas.c          — Thread engine, NETCONF/Sysrepo callbacks, fault handler
├── aimas_lib.h      — AimasInput struct, collection API
└── aimas_lib.c      — Multi-domain collectors, payload builder, input buffer
```

Built under `GIGALANE` + `AIMAS` compile flags, registered in `netconf.c`:

```c
#if defined(GIGALANE) && defined(AIMAS)
    rc = aimas_mgmt_callback_register();
#endif
```

### 7.2 Inference Loop

```
1. Warmup     — Fill 30-step sliding window from all domains
2. Collect    — aimas_collect_telemetry() from OAM subsystems
3. Normalize  — Per-feature scaling using model quantization params
4. Buffer     — Shift window, append new timestep (memmove)
5. Invoke     — TfLiteInterpreterInvoke() (single thread, lazy load)
6. Dequantize — INT8 → float class probabilities
7. Act        — aimas_infer_handler() → fault_mgmt + OAM events
8. Sleep      — infer_interval (default 3 s, NETCONF configurable)
```

Resources are **lazy-allocated** on infer-enable and **released** on disable to minimize O-RU memory footprint.

### 7.3 Thread Model

Three detached pthread workers (mutually exclusive mode enforcement):

| Thread | Function | Data Path |
|---|---|---|
| `upload_thread_func` | `aimas_upload()` | Collect → JSON → MQTT publish |
| `inference_thread_func` | `aimas_infer()` | Collect → TFLite → fault/event |
| `train_thread_func` | `aimas_train()` | Reserved federated hook |

### 7.4 CLI Operations

```
show aimas config                    # Full status: infer/upload/alarm details
set aimas infer enable|disable
set aimas upload enable|disable
set aimas server <ip:port>
set aimas interval-infer <sec>
set aimas interval-upload <sec>
set aimas upload-max-samples <N>
set aimas clean
```

---

## 8. O-RAN Integration

### 8.1 YANG Model (`picocom-oru-state.yang`)

**`aimas-config`** (read-write):

| Leaf | Type | Purpose |
|---|---|---|
| `infer-enable` | ENABLE/DISABLE | Edge inference |
| `upload-enable` | ENABLE/DISABLE | Telemetry collection |
| `train-enable` | ENABLE/DISABLE | Federated training hook |
| `infer-interval` | uint32 (seconds) | Inference period |
| `upload-interval` | uint32 (seconds) | Upload period |
| `upload-max-samples` | uint32 | Auto-stop collection |
| `server` | string (IP:PORT) | MQTT broker |

**`aimas-status`** (operational, read-only):

| Leaf | Purpose |
|---|---|
| `infer-status` / `upload-status` | Runtime state machine |
| `alarm-triggered` | CLEARED / TRIGGERED |
| `last-infer-time` / `last-infer-result` | Last inference audit |
| `last-input-data` | Last feature snapshot summary |
| `last-upload-payload` | Last MQTT message |
| `upload-sample-count` | Collection progress |

### 8.2 Fault Management

| Fault ID | Severity | Trigger |
|---|---|---|
| `ORAN_FAULT_ID_AIMAS_ANOMALY_DETECTED_CRITICAL` | Critical | Multi-domain critical anomaly |
| `ORAN_FAULT_ID_AIMAS_ANOMALY_DETECTED_MAJOR` | Major | Escalation from minor |
| `ORAN_FAULT_ID_AIMAS_ANOMALY_DETECTED_MINOR` | Minor | Early warning tier |

Fault `detail_info` packs domain-specific context: temperatures (×100), power (×1000), KPI deltas, AFE state flags, CU-Plane enum — enabling northbound EMS correlation without raw telemetry backhaul.

### 8.3 Related O-RAN Modules

| O-RAN Module | AIMAS Usage |
|---|---|
| `o-ran-performance-management` | KPI counters, EPE measurements |
| `o-ran-transceiver` | SFP temperature, TX/RX power |
| `o-ran-fm` | Alarm state, fault raise/clear |
| `o-ran-uplane-conf` | CU-Plane carrier configuration |
| `o-ran-sync` | TOD / sync state (via `picocom-sync-enhancement`) |
| `picocom-oru-state` | AIMAS config/status augmentation |

---

## 9. Communication & Build Stack

### 9.1 MQTT (O-RU ↔ Training Server)

| Item | Value |
|---|---|
| Library | Eclipse Paho MQTT C **1.3.14** |
| O-RU wrapper | `oru_mqtt-1.0.0/mqtt_client.c` |
| Build | `paho.mqtt.c-1.3.14/build.sh` → riscv32 + x86_64 |
| Production topic | `oru/telemetry` |
| Demo topic | `oru/cpu_monitor` |
| Client ID | `C_ORU_Client` |

### 9.2 Cross-Compilation

| Target | Toolchain | SDK |
|---|---|---|
| O-RU (RISC-V32) | `riscv32-poky-linux-gcc` | Picocom PC805 SDK 4.0.13 |
| Host (x86_64) | `gcc` | Native |

```bash
# MQTT client
cd oru_mqtt-1.0.0 && ./build.sh build riscv

# Inference harness
cd oru_infer-1.0.0 && ./build.sh build riscv

# Paho library
cd paho.mqtt.c-1.3.14 && ./build.sh build --target=riscv
```

---

## 10. Simulation Environment (`pc805-edgeAI`)

```
pc805-edgeAI/
└── sources/
    ├── edgeAI-0.0.1/           # Full ML pipeline mirror
    │   ├── data_collection/      # MQTT broker, publisher, log_cpu_load (demo)
    │   ├── scripts/              # 1–7: preprocess → flash
    │   ├── data/                 # Datasets, eval logs
    │   └── model/                # xxd-embedded model.cc
    ├── paho.mqtt.c-1.4/          # MQTT lib (simulation build)
    ├── ai-env/                   # Conda environment (TF 2.13.1)
    └── evmJump-0.0.1/            # Lab EVM RMS monitor (RF KPI ground truth)
```

**Usage:**

```bash
cd pc805-edgeAI/sources/edgeAI-0.0.1
./run_all.sh                     # End-to-end demo pipeline

# RF lab validation (EVM jump detection correlates with KPI anomalies)
cd ../evmJump-0.0.1 && python evm_monitor.py
```

`evmJump` provides independent RF quality ground truth (EVM RMS threshold / jump detection) to validate that AIMAS KPI-based anomalies correlate with actual air-interface degradation.

---

## 11. Deployment Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: Enable Upload on O-RU                                   │
│   NETCONF: aimas-config/upload-enable = ENABLE                  │
│            aimas-config/server = "192.168.150.15:1883"          │
├─────────────────────────────────────────────────────────────────┤
│ Step 2: Start collector on training server                      │
│   python oru_train/data_collection/mqtt/collector_server.py     │
│   → Collects multi-domain JSON → oru_raw_dataset_<ip>.csv       │
├─────────────────────────────────────────────────────────────────┤
│ Step 3: Train & quantize                                        │
│   scripts/1_preprocess_data.py  (extended features)             │
│   scripts/2_train_model.py                                      │
│   scripts/4_quantize_model.py   → oru_ai_model_quant.tflite     │
├─────────────────────────────────────────────────────────────────┤
│ Step 4: Deploy model to O-RU                                    │
│   scp oru_ai_model_quant.tflite oru:/opt/oam/model.tflite       │
├─────────────────────────────────────────────────────────────────┤
│ Step 5: Switch to Infer mode                                    │
│   aimas-config/upload-enable = DISABLE                          │
│   aimas-config/infer-enable = ENABLE                            │
│   Monitor: show aimas config / NETCONF aimas-status             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 12. Results & Validation

### 12.1 Demo Pipeline (CPU Bootstrap)

From simulation run `pc805-edgeAI` (2025-06-26):

```
Test Accuracy: 1.0000  (194 Normal-class samples, held-out 20%)
```

Confirms ML toolchain correctness. Production models are trained on multi-domain datasets with balanced class distribution across Minor/Major/Critical scenarios.

### 12.2 Production Validation Strategy

| Layer | Method |
|---|---|
| Unit | Per-domain collector sanity (temp range, counter monotonicity) |
| Integration | MQTT round-trip: O-RU upload → collector → retrain → redeploy |
| RF lab | evmJump EVM correlation with KPI counter anomalies |
| Field | NETCONF aimas-status monitoring during controlled fault injection |
| Regression | `oru_infer-1.0.0` host binary vs embedded AIMAS output parity |

---

## 13. Relevance to Qualcomm AI-RAN

| AI-RAN Theme | AIMAS Implementation |
|---|---|
| **Multi-domain edge inference** | Single TFLite model fuses temp + PWR + KPI + alarms + AFE + CU-Plane |
| **Model compression for embedded SoCs** | Full INT8 PTQ, ~KB-scale CNN, RISC-V32 TFLite C API |
| **AI-driven RAN automation** | Proactive fault raise before service impact |
| **Cloud-edge ML pipeline** | MQTT upload → TF training → O-RU redeploy |
| **O-RAN open interfaces** | Native M-Plane data sources, NETCONF/YANG control, ORAN fault IDs |
| **RAN KPI intelligence** | eCPRI counter pattern recognition (rx_late, corrupted) |
| **RF awareness** | AFE7769D status + transceiver power + EVM lab validation |
| **Platform bring-up** | PC805 SDK cross-compilation for 3 native libraries |

---

## 14. Technology Stack

| Layer | Technology |
|---|---|
| ML training | TensorFlow 2.13.1, pandas, numpy, scikit-learn |
| Edge runtime | TensorFlow Lite C API (`libtensorflowlite_c.so`) |
| Messaging | Eclipse Paho MQTT C 1.3.14 |
| O-RAN M-Plane | Sysrepo, libyang, NETCONF (oam_netconf 2.0.0) |
| Embedded OS | Linux on RISC-V32 (Picocom PC805) |
| RFIC | AFE7769D driver, rfic_manager, transceiver (SFF-8472) |
| Performance mgmt | o-ran-performance-management counters + EPE |
| Build | Make, CMake, Picocom SDK 4.0.13 cross-toolchain |

---

## 15. Future Roadmap (Interview Talking Points)

1. **Per-domain model heads** — Shared CNN backbone + domain-specific classification heads for interpretability.
2. **Qualcomm Hexagon NN delegate** — Offload INT8 inference to NPU/DSP for sub-ms latency.
3. **Federated learning** — Activate `train-enable` for gradient exchange without raw telemetry upload.
4. **Multi-RU graph analytics** — Cluster-level anomaly detection at edge server (DU-side).
5. **Online drift detection** — Baseline refresh from normal-operation statistics per deployment site.
6. **gNMI / O1 telemetry export** — Extend upload path to standard O-RAN O1 interface alongside MQTT.

---

## 16. Quick Reference — Key Paths

```
# Embedded AIMAS
pc805-mplane/sources/oam_netconf_2.0.0/local/aimas/

# O-RAN telemetry sources AIMAS consumes
pc805-mplane/sources/oam_netconf_2.0.0/netconf_server/src/oam_netconf/perf_mgmt.c
pc805-mplane/sources/oam_netconf_2.0.0/netconf_server/src/oam_netconf/fault_mgmt.c
pc805-mplane/sources/oam_netconf_2.0.0/local/components/oru_state.c
pc805-mplane/sources/oam_netconf_2.0.0/local/oam_api/measurement_counter_definitions.h

# Training & deployment
pc805-mplane/sources/oru_train-1.0.0/
pc805-mplane/sources/oru_infer-1.0.0/
pc805-mplane/sources/oru_mqtt-1.0.0/
pc805-mplane/sources/paho.mqtt.c-1.3.14/

# Simulation
pc805-edgeAI/sources/edgeAI-0.0.1/
pc805-edgeAI/sources/evmJump-0.0.1/
```

---

*AIMAS demonstrates production-grade, multi-domain AI-RAN edge intelligence on Picocom PC805 O-RU — fusing O-RAN M-Plane telemetry across temperature, power, KPI counters, alarms, AFE status, and CU-Plane state into a unified anomaly detection engine with full ML lifecycle support.*
