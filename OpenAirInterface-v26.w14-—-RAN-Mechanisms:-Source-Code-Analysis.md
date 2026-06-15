# OpenAirInterface v26.w14 — RAN Mechanisms: Source Code Analysis

Comprehensive analysis of how MAC scheduling, RLC, PDCP, SDAP, PHY, RRC, F1AP, NGAP, XnAP, NAS, handover, QoS, network slicing, RRM, mobility, throughput, and latency work in OAI, with concrete code paths and examples.

**Codebase:** `sources/openairinterface5g-v26.w14/`  
**Related:** `~/latuan/iq_data_5nr_frame_analysis.md` (I/Q and eCPRI)

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [End-to-End User Plane Stack](#2-end-to-end-user-plane-stack)
3. [PHY (L1) Mechanisms](#3-phy-l1-mechanisms)
4. [MAC Scheduling and RRM](#4-mac-scheduling-and-rrm)
5. [RLC Mechanisms](#5-rlc-mechanisms)
6. [PDCP Mechanisms](#6-pdcp-mechanisms)
7. [SDAP and QoS Flow Mapping](#7-sdap-and-qos-flow-mapping)
8. [RRC Mechanisms](#8-rrc-mechanisms)
9. [F1AP (CU–DU Split)](#9-f1ap-cudu-split)
10. [NGAP (N2 to AMF)](#10-ngap-n2-to-amf)
11. [XnAP](#11-xnap)
12. [NAS Signalling](#12-nas-signalling)
13. [Handover Procedures](#13-handover-procedures)
14. [Network Slicing](#14-network-slicing)
15. [Mobility Management](#15-mobility-management)
16. [Throughput Optimization](#16-throughput-optimization)
17. [Latency Analysis](#17-latency-analysis)
18. [Implementation Status Matrix](#18-implementation-status-matrix)
19. [Worked Example: PDU Session DL Through Full Stack](#19-worked-example-pdu-session-dl-through-full-stack)
20. [How Mechanisms Operate (General Principles)](#20-how-mechanisms-operate-general-principles)
21. [gNB vs UE: Symmetric Stack and Roles](#21-gnb-vs-ue-symmetric-stack-and-roles)
22. [Mechanism Matching gNB ↔ UE](#22-mechanism-matching-gnb--ue)
23. [Worked Examples: Matching in Operation](#23-worked-examples-matching-in-operation)
24. [Key Source File Index](#24-key-source-file-index)
25. [Appendix A — Mermaid Function Flow Diagrams](#appendix-a--mermaid-function-flow-diagrams)

---

## 1. Architecture Overview

OAI v26 supports three deployment modes:

| Mode | Executables / role | Stack location |
|------|-------------------|----------------|
| **Monolithic gNB** | `nr-softmodem` | MAC+RLC+PDCP+SDAP+PHY+RRC on one process |
| **Split CU/DU** | `nr-softmodem` (DU) + CU-CP + CU-UP | DU: MAC+RLC+PHY; CU-CP: RRC+F1; CU-UP: PDCP+SDAP+GTP |
| **Split with 5GC** | gNB + open5GS/free5GC | Full SA with external AMF/SMF/UPF |

```
                    ┌─────────────── CU-CP ───────────────┐
                    │  RRC, F1AP (control), E1AP          │
                    └───────────────┬─────────────────────┘
                                    │ F1-C
┌──────── CU-UP ────────┐           │           ┌──────── DU ─────────┐
│ PDCP, SDAP, GTP-U     │◄── F1-U ───┼──────────►│ RLC, MAC, PHY       │
│ (N3 to UPF)           │           │           │ (eCPRI to RU)       │
└───────────────────────┘           │           └─────────────────────┘
                                    │
                              NGAP (N2) ──► AMF
```

**L1/L2 boundary:** SCF nFAPI messages (`nfapi_nr_*`) between MAC and PHY — not legacy LTE FAPI.

### 1.1 Architecture (Mermaid)

```mermaid
flowchart TB
  subgraph Core["5GC"]
    AMF["AMF"]
    UPF["UPF"]
  end

  subgraph CUCP["CU-CP"]
    RRC["rrc_gNB.c"]
    F1C["F1AP"]
    E1["E1AP"]
  end

  subgraph CUUP["CU-UP"]
    PDCP_CU["nr_pdcp"]
    SDAP_CU["nr_sdap"]
    GTP_N3["GTP-U N3"]
  end

  subgraph DU["DU / gNB-DU"]
    MAC["gNB_scheduler.c"]
    RLC["nr_rlc"]
    PHY["phy_procedures_nr_gNB.c"]
    RU["eCPRI / RU"]
  end

  AMF -->|NGAP N2| RRC
  UPF -->|N3| GTP_N3
  RRC --> F1C
  RRC --> E1
  E1 --> PDCP_CU
  F1C --> MAC
  GTP_N3 -->|F1-U| RLC
  MAC --> RLC
  MAC -->|nFAPI| PHY
  PHY --> RU
```

---

## 2. End-to-End User Plane Stack

### 2.1 Downlink (monolithic gNB)

```
UPF (N3 GTP-U)
  → sdap_data_req(qfi)              [openair2/SDAP/nr_sdap/nr_sdap.c]
  → nr_pdcp_data_req_drb()          [openair2/LAYER2/nr_pdcp/nr_pdcp_oai_api.c]
  → nr_rlc_data_req()               [openair2/LAYER2/nr_rlc/nr_rlc_oai_api.c]
  → MAC scheduler pulls RLC PDU     [nr_mac_rlc_data_req()]
  → PDSCH NFAPI (DL_req + TX_req)   [gNB_scheduler_dlsch.c]
  → phy_procedures_gNB_TX()         [openair1/SCHED_NR/phy_procedures_nr_gNB.c]
  → eCPRI / RF
```

### 2.2 Uplink (monolithic gNB)

```
RF / eCPRI → phy_procedures_gNB_uespec_RX()
  → NR_UL_indication (CRC, RX data, UCI)
  → nr_rx_sdu()                     [gNB_scheduler_ulsch.c]
  → nr_mac_rlc_data_ind()
  → RLC recv_pdu → deliver_sdu
  → nr_pdcp_data_ind()
  → sdap_data_ind(qfi) → GTP-U (N3)
```

### 2.3 Split (CU-UP + DU)

| Direction | Path |
|-----------|------|
| DL | UPF → CU-UP PDCP/SDAP → **F1-U GTP** → DU RLC → MAC → PHY |
| UL | PHY → MAC → DU RLC → **F1-U GTP** → CU-UP PDCP/SDAP → UPF |

When `nr_rlc_manager_rlc_is_split()` is true, UL DRB SDUs bypass local PDCP and go via `gtpv1uSendDirect()`.

### 2.4 Downlink user plane — function sequence (Mermaid)

```mermaid
sequenceDiagram
  participant UPF
  participant SDAP as sdap_data_req
  participant PDCP as nr_pdcp_data_req_drb
  participant RLC as nr_rlc_data_req
  participant MAC as gNB_dlsch_ulsch_scheduler
  participant RLCm as nr_mac_rlc_data_req
  participant PHY as phy_procedures_gNB_TX
  participant RU as xran_fh_tx_send_slot

  UPF->>SDAP: GTP PDU + QFI
  SDAP->>PDCP: DRB SDU
  PDCP->>RLC: PDCP PDU
  Note over MAC: NR_slot_indication slot tick
  MAC->>MAC: pf_dl / prepare_pdsch_pdu
  MAC->>RLCm: pull MAC SDU per LCID
  RLCm->>RLC: generate_pdu
  MAC->>PHY: DL_req + TX_req
  PHY->>PHY: nr_generate_pdsch / nr_modulation
  PHY->>RU: txdataF_BF → eCPRI
```

### 2.5 Uplink user plane — function sequence (Mermaid)

```mermaid
sequenceDiagram
  participant RU as eCPRI RX
  participant PHY as phy_procedures_gNB_uespec_RX
  participant MAC as NR_UL_indication
  participant RX as nr_rx_sdu
  participant RLC as nr_mac_rlc_data_ind
  participant PDCP as nr_pdcp_data_ind
  participant SDAP as sdap_data_ind
  participant UPF

  RU->>PHY: rxdataF IQ
  PHY->>PHY: nr_ulsch_compute_llr / LDPC
  PHY->>MAC: CRC + RX data indication
  MAC->>RX: parse MAC subPDU
  RX->>RLC: recv_pdu
  RLC->>PDCP: deliver_sdu
  PDCP->>SDAP: deciphered SDU
  SDAP->>UPF: GTP-U N3 + QFI
```

---

## 3. PHY (L1) Mechanisms

### 3.1 Slot pipeline and threads

File: `executables/nr-gnb.c`

```
ru_thread (nr-ru.c)
  │  fh_south_in: receive UL slot from RU / eCPRI
  │  tti_tx = tti_rx + sl_ahead
  └─► push L1_tx_out
         │
L1_tx_thread: tx_func()
  ├─ NR_slot_indication → MAC scheduler
  ├─ phy_procedures_gNB_TX (SSB/PDCCH/PDSCH)
  └─ ru_tx_func → eCPRI TX

L1_rx_thread: rx_func()
  ├─ phy_procedures_gNB_uespec_RX (PUSCH/PUCCH/SRS)
  └─ NR_UL_indication → MAC
```

**`sl_ahead`:** Default 6 slots (`nr-softmodem.c`). RU RX at slot *N* triggers MAC/TX processing for slot *N + sl_ahead*. Drives pipeline latency and UL grant lookahead.

### 3.2 DL PHY (`phy_procedures_gNB_TX`)

Per slot (if not pure UL in TDD):

1. Clear `txdataF` buffers.
2. Generate PRS, UL DCI, SSB/PBCH, PDCCH, CSI-RS, PDSCH from NFAPI `DL_req` / `TX_req`.
3. LDPC encode + scramble + modulate + RE map (see `iq_data_5nr_frame_analysis.md`).
4. Phase compensation (`apply_nr_rotation_TX`).

### 3.3 UL PHY (`phy_procedures_gNB_uespec_RX`)

1. Process scheduled PUSCH/PUCCH/SRS from `UL_tti_req`.
2. Channel estimation, equalization, LLR, LDPC decode.
3. Fill `NR_UL_IND_t`: CRC indication, RX data, UCI (HARQ-ACK/CQI), RACH, SRS.

### 3.4 MAC ↔ PHY interface

File: `openair2/NR_PHY_INTERFACE/NR_IF_Module.c`

| Direction | NFAPI message | Handler |
|-----------|---------------|---------|
| L1 → MAC | `nfapi_nr_slot_indication_scf_t` | `gNB_dlsch_ulsch_scheduler()` |
| MAC → L1 DL | `nfapi_nr_dl_tti_request_t`, `nfapi_nr_tx_data_request_t` | `phy_procedures_gNB_TX()` |
| MAC → L1 UL | `nfapi_nr_ul_tti_request_t`, `nfapi_nr_ul_dci_request_t` | Saved in `UL_tti_req_ahead[]` |
| L1 → MAC UL | CRC/RX/UCI/RACH/SRS indications | `NR_UL_indication()` |

### 3.5 gNB L1 thread pipeline (Mermaid)

```mermaid
flowchart LR
  subgraph RUThread["ru_thread (nr-ru.c)"]
    A1["fh_south_in()"]
    A2["xran_fh_rx_read_slot()"]
    A3["push L1_tx_out"]
  end

  subgraph L1TX["L1_tx_thread (tx_func)"]
    B1["NR_slot_indication()"]
    B2["gNB_dlsch_ulsch_scheduler()"]
    B3["phy_procedures_gNB_TX()"]
    B4["ru_tx_func() / feptx_prec"]
    B5["xran_fh_tx_send_slot()"]
  end

  subgraph L1RX["L1_rx_thread (rx_func)"]
    C1["phy_procedures_gNB_uespec_RX()"]
    C2["NR_UL_indication()"]
    C3["nr_rx_sdu / handle_nr_uci"]
  end

  A1 --> A2 --> A3
  A3 --> B1 --> B2 --> B3 --> B4 --> B5
  A3 -.->|same slot RX| C1 --> C2 --> C3
```

---

## 4. MAC Scheduling and RRM

### 4.1 Per-slot scheduler entry

File: `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler.c`  
Function: **`gNB_dlsch_ulsch_scheduler()`**

Per-slot order:

1. `clear_nr_nfapi_information()` — reset NFAPI PDU buffers, advance `UL_tti_req_ahead`.
2. MIB/SIB (BCH).
3. PRACH occasions.
4. CSI-RS, CSI reporting config.
5. SRS.
6. Random access (Msg2/3/4).
7. **UL scheduling:** `nr_schedule_ulsch()`.
8. **DL scheduling:** `nr_schedule_ue_spec()`.
9. PUCCH for HARQ-ACK/SR/CSI.

Triggered from PHY via:

```c
// executables/nr-gnb.c — tx_func()
ifi->NR_slot_indication(&ind, &sched_response);
phy_procedures_gNB_TX(..., &sched_response.DL_req, &sched_response.TX_req, ...);
```

### 4.2 MAC scheduler per-slot flow (Mermaid)

```mermaid
flowchart TD
  START(["gNB_dlsch_ulsch_scheduler()"]) --> CLR["clear_nr_nfapi_information()"]
  CLR --> MIB["schedule_nr_mib / SIB"]
  MIB --> PRACH["PRACH occasions"]
  PRACH --> CSI["CSI-RS / SRS / RA"]
  CSI --> UL["nr_schedule_ulsch()"]
  UL --> ULsub["pf_ul() → get_rb_alloc() → UL_tti_req"]
  ULsub --> DL["nr_schedule_ue_spec()"]
  DL --> DLsub["pf_dl() → prepare_pdsch_pdu()"]
  DLsub --> RLC["nr_mac_rlc_multi_data_req()"]
  RLC --> PUCCH["PUCCH / HARQ-ACK resources"]
  PUCCH --> END(["Return DL_req, TX_req, UL_tti_req"])
```

### 4.3 DL scheduling function chain (Mermaid)

```mermaid
flowchart LR
  PF["pf_dl()"] --> RETX["post_process_dlsch() retx first"]
  RETX --> RB["get_rb_alloc()"]
  RB --> MCS["get_mcs_from_bler()"]
  MCS --> TBS["nr_find_nb_rb()"]
  TBS --> PDU["prepare_pdsch_pdu()"]
  PDU --> NFAPI["DL_req + TX_req"]
```

### 4.4 DL scheduling mechanism

File: `gNB_scheduler_dlsch.c`

| Step | Function | Mechanism |
|------|----------|-----------|
| UE selection | `pf_dl()` | Proportional fair: `coeff = hypothetical_TBS / dl_thr_ue`; sort descending |
| Retx priority | `post_process_dlsch()` | HARQ retx scheduled before new TX |
| RB allocation | `get_rb_alloc()` in `gNB_scheduler_primitives.c` | Largest contiguous free RB block in `vrb_map[]` |
| MCS | `get_mcs_from_bler()` | BLER window; ±1 MCS step toward target |
| TBS | `nr_find_nb_rb()` | Binary search RB count for target transport block size |
| RLC pull | `nr_mac_rlc_multi_data_req()` | Multiplex LCIDs into MAC PDU |
| PDSCH PDU | `prepare_pdsch_pdu()` | NFAPI PDSCH PDU + beam/MIMO/layer config |

**Proportional fair example:**

```
UE-A: instant rate 100 Mbps, avg 80 Mbps  → coeff = 1.25
UE-B: instant rate 50 Mbps,  avg 10 Mbps  → coeff = 5.0   ← scheduled first
```

Moving average: `dl_thr_ue = 0.99 * dl_thr_ue + 0.01 * measured_TBS` (approximate).

### 4.5 UL scheduling mechanism

File: `gNB_scheduler_ulsch.c`

- `pf_ul()` — same PF model as DL.
- `compute_ph_mcs_factor()` — power headroom limits MCS.
- `get_max_rb_range()` — contiguous RB allocation.
- `nr_rx_sdu()` — parse UL MAC SDU subheaders, forward to RLC.

### 4.6 Link adaptation (BLER-based)

File: `gNB_scheduler_primitives.c`

```c
get_mcs_from_bler()   // ±1 MCS based on DL/UL BLER vs target
get_mcs_from_cqi()    // cap from CSI report
get_mcs_from_SINRx10() // SINR-based cap
```

Configured in `openair2/GNB_APP/gnb_config.c`: `dl_bler_target_upper/lower`, `ul_bler_target_*`, `min_grant_prb`, `harq_round_max`.

### 4.7 HARQ

| Direction | Key functions | File |
|-----------|---------------|------|
| DL | `finish_nr_dl_harq`, `handle_dl_harq`, `allocate_dl_retransmission` | `gNB_scheduler_dlsch.c`, `gNB_scheduler_uci.c` |
| UL | `handle_nr_ul_harq`, `finish_nr_ul_harq` | `gNB_scheduler_ulsch.c` |
| RV mapping | `nr_get_rv(rel_round)` → {0,2,3,1} | `gNB_scheduler.c` |

### 4.8 RRM limitations (v26)

- **Single CC only** (`MAX_NUM_CCs == 1`).
- **No NR carrier aggregation** in MAC scheduler.
- **No URLLC MAC** (no mini-slots, preemption).
- PF scheduler, not strict QoS-aware per-5QI scheduling at MAC (priority via LCID only).

---

## 5. RLC Mechanisms

Directory: `openair2/LAYER2/nr_rlc/`

### 5.1 Entity model (vtable)

File: `nr_rlc_entity.h` — per-mode ops: `recv_pdu`, `generate_pdu`, `recv_sdu`, `buffer_status`, `reestablishment`.

| Mode | File | TX | RX |
|------|------|----|----|
| **AM** | `nr_rlc_entity_am.c` | `generate_pdu()` — new TX, retx, status | `recv_pdu()` — ARQ, reassembly, status |
| **UM** | `nr_rlc_entity_um.c` | Segmentation | Reassembly + `t_reassembly` |
| **TM** | `nr_rlc_entity_tm.c` | Transparent pass-through | Transparent deliver |

### 5.2 OAI integration

File: `nr_rlc_oai_api.c`

| Function | Direction | Description |
|----------|-----------|-------------|
| `nr_mac_rlc_data_req()` | MAC → RLC | MAC pulls TX PDU for scheduling |
| `nr_mac_rlc_data_ind()` | MAC → RLC | MAC pushes RX PDU after PUSCH decode |
| `nr_rlc_data_req()` | PDCP → RLC | Upper layer TX SDU |
| `deliver_sdu()` | RLC → PDCP | UL SDU delivery (or GTP in split) |

### 5.3 Example: DL RLC AM segment

```
PDCP PDU (500 B) → nr_rlc_data_req()
  → AM entity segments if > PDU size
  → MAC pulls via nr_mac_rlc_data_req() each slot
  → PDSCH transmits
  → UE ACK → status PDU on UL
  → retx if NACK
```

---

## 6. PDCP Mechanisms

Directory: `openair2/LAYER2/nr_pdcp/`

### 6.1 TX path (`nr_pdcp_entity_process_sdu`)

File: `nr_pdcp_entity.c`

```
SDU → assign PDCP SN → add PDCP header
  → integrity (NIA1/NIA2) if configured
  → cipher (NEA1/NEA2)
  → deliver PDU to RLC (or GTP on CU-UP)
```

### 6.2 RX path (`nr_pdcp_entity_recv_pdu`)

```
PDU → parse SN → decipher → verify integrity
  → insert in rx_list (reordering buffer)
  → in-order deliver to SDAP
  → or start t_reordering timer
```

### 6.3 Security

| Algorithm | File |
|-----------|------|
| NEA1 (128-EEA1) | `nr_pdcp_security_nea1.c` |
| NEA2 (128-EEA2/AES-CTR) | `nr_pdcp_security_nea2.c` |
| NIA1 (128-EIA1) | `nr_pdcp_integrity_nia1.c` |
| NIA2 (128-EIA2/AES-CMAC) | `nr_pdcp_integrity_nia2.c` |

Keys from AMF via NGAP → RRC `set_UE_security_key()`.

### 6.4 Reordering

`check_t_reordering()` — on timer expiry, deliver up to `rx_reord`, advance `rx_deliv`. Timer thread: `nr_pdcp_timer_thread.c`.

---

## 7. SDAP and QoS Flow Mapping

Directory: `openair2/SDAP/nr_sdap/`

SDAP maps **QoS Flow (QFI)** ↔ **DRB** per 3GPP TS 37.324.

### 7.1 Entity logic

File: `nr_sdap_entity.c`

| Function | Role |
|----------|------|
| `nr_sdap_tx_entity()` | DL: strip/add SDAP header, map QFI→DRB |
| `nr_sdap_rx_entity()` | UL: extract QFI from header |
| `nr_sdap_qfi2drb_map_add/update/delete()` | QFI→DRB table |
| `nr_sdap_qfi2drb()` | Lookup |

### 7.2 QoS mapping chain (3GPP → OAI code)

```
AMF PDU Session Setup (NGAP)
  → 5QI + QFI per QoS flow
  → RRC bearer setup (F1/E1)
  → SDAP: QFI → DRB          [cucp_cuup_handler.c, nr_sdap_add_qos_flows_to_drb()]
  → PDCP entity per DRB
  → RLC entity per DRB
  → MAC: DRB → LCID          [get_lcid_from_drbid(): drb_id + 3]
  → MAC priority from 5QI    [mac_rrc_dl_handler.c: qos_fiveqi[], get_qos_config()]
```

### 7.3 5QI → MAC priority

File: `mac_rrc_dl_handler.c`

```c
const uint64_t qos_fiveqi[26] = {1, 2, 3, 4, 65, ...};
static NR_QoS_config_t get_qos_config(const f1ap_qos_flow_param_t *qos);
// LCID priority = min(priority of all QoS flows on that DRB)
```

Reference: TS 23.501 Table 5.7.4-1 (standardized 5QI characteristics).

### 7.4 GTP QFI extension

File: `openair3/ocp-gtpu/gtpu_extensions.c` — QFI carried in GTP-U extension header between UPF and CU-UP.

---

## 8. RRC Mechanisms

Directory: `openair2/RRC/NR/`

### 8.1 gNB RRC key files

| File | Role |
|------|------|
| `rrc_gNB.c` | Main CU-CP task: connection, reconfig, measurements |
| `rrc_gNB_NGAP.c` | AMF-facing procedures |
| `rrc_gNB_mobility.c` | F1/N2 handover engine |
| `rrc_gNB_du.c` | F1 setup, SIB3/4 neighbours |
| `rrc_gNB_radio_bearers.c` | SRB/DRB, PDU session |
| `mac_rrc_dl_handler.c` | RRC → MAC bearer config (DU) |

### 8.2 Connection establishment (SA)

```
UE: RRCSetupRequest (Msg3)
  → rrc_handle_RRCSetupRequest()
  → RRCSetup
  → RRCSetupComplete (+ NAS Registration Request transparent)
  → rrc_gNB_send_NGAP_NAS_FIRST_REQ()
  → NGAP InitialUEMessage → AMF
  → InitialContextSetupRequest
  → SecurityModeCommand → nr_pdcp security
  → trigger_bearer_setup() → E1 + F1 + RRCReconfiguration
```

### 8.3 RRC reconfiguration

Used for: DRB add/modify, measurement config, handover (`reconfigurationWithSync`), BWP switch.

Function: `rrc_gNB_generate_dedicatedRRCReconfiguration()` — builds ASN.1, sends via F1AP DL RRC Message Transfer (split) or direct MAC (monolithic).

### 8.4 SA connection establishment (Mermaid)

```mermaid
sequenceDiagram
  participant UE
  participant UE_RRC as rrc_UE.c
  participant gNB_RRC as rrc_gNB.c
  participant AMF
  participant DU as MAC/RLC

  UE->>gNB_RRC: RRCSetupRequest (Msg3)
  gNB_RRC->>UE_RRC: RRCSetup + CellGroupConfig
  UE_RRC->>gNB_RRC: RRCSetupComplete + NAS Reg Request
  gNB_RRC->>AMF: NGAP InitialUEMessage
  AMF->>gNB_RRC: InitialContextSetupRequest
  gNB_RRC->>UE_RRC: SecurityModeCommand
  UE_RRC->>gNB_RRC: SecurityModeComplete
  gNB_RRC->>DU: handle_ue_context_drbs_setup()
  gNB_RRC->>UE_RRC: RRCReconfiguration (bearers)
  UE_RRC->>gNB_RRC: RRCReconfigurationComplete
  gNB_RRC->>AMF: InitialContextSetupResponse
```

### 8.5 Measurements

- Config: `fill_measurement_configuration()` in `gnb_config.c`; A2/A3/periodic in `rrc_gNB.c`.
- Report: `rrc_gNB_process_MeasurementReport()` → `process_Event_Based_Measurement_Report()`.
- A3 trigger: neighbour RSRP > serving + offset → handover decision.

---

## 9. F1AP (CU–DU Split)

Directory: `openair2/F1AP/`

### 9.1 Interface management

| Procedure | CU handler | DU handler |
|-----------|------------|------------|
| F1 Setup | `CU_send_F1_SETUP_RESPONSE()` | `DU_handle_F1_SETUP_REQUEST()` |
| CU/DU Config Update | `f1ap_cu_interface_management.c` | `f1ap_du_interface_management.c` |
| Reset | Both sides | |

### 9.2 UE context and bearers

| Procedure | File | Purpose |
|-----------|------|---------|
| UE Context Setup | `f1ap_cu_ue_context_management.c` | Initial UE + SRB/DRB on DU |
| UE Context Modification | Same | Reconfig, HO command delivery |
| UE Context Release | Same | Tear down |
| DL/UL RRC Message Transfer | `f1ap_*_rrc_message_transfer.c` | RRC over F1 |

### 9.3 Bearer setup example (split)

```
RRC trigger_bearer_setup()
  → E1AP Bearer Context Setup (CU-CP → CU-UP: PDCP/SDAP params)
  → F1AP UE Context Setup Request (SRB/DRB to DU)
  → DU MAC: mac_rrc_dl_handler (LCID, QoS, RLC config)
  → RRC Reconfiguration to UE
```

HO case: `HandoverPreparationInformation` IE in UE Context Setup to target DU (`rrc_f1_ue_context_setup_for_target_du()`).

---

## 10. NGAP (N2 to AMF)

Directory: `openair3/NGAP/`

### 10.1 Registration

| Step | NGAP message | OAI handler |
|------|--------------|-------------|
| 1 | InitialUEMessage | `ngap_gNB_handle_nas_first_req()` |
| 2 | InitialContextSetupRequest | `ngap_gNB_handle_initial_context_request()` |
| 3 | InitialContextSetupResponse | `rrc_gNB_send_NGAP_INITIAL_CONTEXT_SETUP_RESP()` |

AMF selection: `ngap_gNB_nnsf.c` — PLMN + slice-aware GUAMI matching.

### 10.2 PDU session

| Procedure | Handler |
|-----------|---------|
| PDU Session Resource Setup | `ngap_gNB_handle_pdusession_setup_request()` → RRC |
| Modify | `ngap_gNB_handle_pdusession_modify_request()` |
| Release | `ngap_gNB_handle_pdusession_release_command()` |

Each session carries **S-NSSAI** and QoS flow list (QFI, 5QI).

### 10.3 N2 handover (inter-gNB)

| Message | Encode/decode | RRC handler |
|---------|---------------|-------------|
| Handover Required | `encode_ng_handover_required()` | `rrc_gNB_send_NGAP_HANDOVER_REQUIRED()` |
| Handover Request | `decode_ng_handover_request()` | `rrc_gNB_process_Handover_Request()` |
| Handover Request Ack | `encode_ng_handover_request_ack()` | Target gNB setup |
| Handover Command | `decode_ng_handover_command()` | `rrc_gNB_process_HandoverCommand()` |
| Handover Notify | `encode_ng_handover_notify()` | After UE completes HO |
| UL/DL RAN Status Transfer | encode/decode | PDCP SN status |

### 10.4 Stubbed

- **Path Switch Request** Ack/Failure — TODO stubs in `ngap_gNB_handlers.c`.
- gNB-initiated Path Switch — not implemented.

---

## 11. XnAP

Directory: `openair2/XNAP/`

**Status: library and ASN.1 tests only — no runtime stack.**

| Present | Missing |
|---------|---------|
| Xn Setup Request/Response encode/decode (`lib/xnap_gNB_interface_management.c`) | SCTP task, Xn association |
| ASN.1 spec `xnap_R16.2.0.asn` | Handover Request/Preparation/Cancel |
| Unit tests `tests/xnap_lib_test.c` | SN Status Transfer over Xn |

All inter-gNB HO in v26 uses **N2/NGAP**, not Xn. RRC mobility code is architecturally Xn-ready (`nr_handover_context_t`) but no Xn trigger exists.

---

## 12. NAS Signalling

### 12.1 gNB role: transparent relay

The gNB does **not** implement NAS. NAS PDUs are carried inside:

- NGAP InitialUEMessage / UplinkNASTransport / DownlinkNASTransport
- RRC DLInformationTransfer / ULInformationTransfer (transparent container)

Security keys for NAS are derived at UE; AS keys come from AMF `securityKey` via NGAP → RRC.

### 12.2 UE-side NAS (OAI NR UE)

Directory: `openair3/NAS/NR_UE/`

| Implemented | Partial / missing |
|-------------|-------------------|
| Registration Request/Accept/Complete | Many messages decode-only |
| Authentication, Security Mode | |
| Service Request | |
| PDU Session Establishment Request/Ack | |
| Uplink NAS Transport | |

Doc: `doc/5Gnas.md`, test harness: `tests/nr-ue-nas-simulator/`.

### 12.3 Example: attach NAS flow

```
UE NAS: Registration Request
  → RRCSetupComplete (NAS container)
  → NGAP InitialUEMessage → AMF
AMF: Authentication Request/Response (via DL NAS Transport)
AMF: Security Mode Command
UE: Security Mode Complete
AMF: Registration Accept (+ Allowed NSSAI)
UE: Registration Complete
AMF: PDU Session Establishment (NGAP) → RRC bearers
```

---

## 13. Handover Procedures

Common engine: **`nr_initiate_handover()`** in `rrc_gNB_mobility.c` with callback table (`ho_req_ack`, `ho_success`, `ho_cancel`, `ho_failure`).

### 13.1 F1 handover (inter-DU, same CU-CP)

**Trigger:** A3 measurement report or telnet `nr_HO_F1_trigger_telnet()`.

```
process_Event_Based_Measurement_Report()
  → target DU has F1 association?
  → nr_rrc_trigger_f1_ho()
  → nr_initiate_handover()
      1. F1 UE Context Setup on target DU (HandoverPreparationInformation)
      2. RRC Reconfiguration (reconfigurationWithSync) via F1 Mod on source
      3. UE completes on target
      4. F1 UE Context Release on source
      5. nr_rrc_update_cell_assoc_after_ho()
```

**Key functions:** `nr_rrc_trigger_f1_ho()`, `rrc_f1_ue_context_setup_for_target_du()`, `rrc_gNB_trigger_reconfiguration_for_handover()`.

#### F1 HO function flow (Mermaid)

```mermaid
sequenceDiagram
  participant UE
  participant Src as Source DU/CU
  participant Tgt as Target DU
  participant RRC as rrc_gNB_mobility.c

  UE->>Src: MeasurementReport A3
  Src->>RRC: process_Event_Based_Measurement_Report()
  RRC->>RRC: nr_rrc_trigger_f1_ho()
  RRC->>RRC: nr_initiate_handover()
  RRC->>Tgt: F1 UE Context Setup + HO Prep Info
  Tgt-->>RRC: Setup Response
  RRC->>Src: F1 UE Context Mod + RRC Reconfig
  Src->>UE: reconfigurationWithSync
  UE->>Tgt: RRCReconfigurationComplete
  RRC->>Src: F1 UE Context Release
  RRC->>RRC: nr_rrc_update_cell_assoc_after_ho()
```

### 13.2 N2 handover (inter-gNB)

**Trigger:** A3 when neighbour has no F1 association (external gNB).

**Source gNB:**

```
nr_rrc_trigger_n2_ho()
  → NGAP Handover Required (target gNB ID, cause, PDU sessions)
  → AMF forwards Handover Request to target
  → (wait) Handover Command
  → rrc_gNB_process_HandoverCommand()
  → RRC Reconfiguration to UE via F1
  → NGAP Handover Notify
  → UL RAN Status Transfer (PDCP SN)
```

**Target gNB:**

```
ngap_gNB_handle_handover_request()
  → rrc_gNB_process_Handover_Request()
  → nr_rrc_trigger_n2_ho_target()
  → nr_initiate_handover() on target DU
  → NGAP Handover Request Acknowledge
```

#### N2 HO function flow (Mermaid)

```mermaid
sequenceDiagram
  participant UE
  participant SrcGNB as Source gNB RRC
  participant AMF
  participant TgtGNB as Target gNB RRC
  participant TgtDU as Target DU

  UE->>SrcGNB: A3 MeasurementReport
  SrcGNB->>SrcGNB: nr_rrc_trigger_n2_ho()
  SrcGNB->>AMF: Handover Required
  AMF->>TgtGNB: Handover Request
  TgtGNB->>TgtGNB: rrc_gNB_process_Handover_Request()
  TgtGNB->>TgtDU: nr_rrc_trigger_n2_ho_target()
  TgtGNB->>AMF: Handover Request Ack
  AMF->>SrcGNB: Handover Command
  SrcGNB->>UE: RRC Reconfiguration HO
  UE->>TgtGNB: ReconfigurationComplete
  SrcGNB->>AMF: Handover Notify
  SrcGNB->>TgtGNB: UL RAN Status Transfer
```

### 13.3 Reestablishment during HO

`rrc_handle_RRCReestablishmentRequest()` — if HO fails, rollback using `ho_context` and source cell info.

### 13.4 Not implemented

| Procedure | Status |
|-----------|--------|
| Xn handover | No XnAP runtime |
| Intra-cell / same-DU HO | No dedicated path |
| NGAP Path Switch | Stubbed |
| Conditional HO (DAPS) | Not in v26 |

---

## 14. Network Slicing

### 14.1 Configuration

File: `openair2/GNB_APP/gnb_config_common.c` — `set_snssai_config()` reads `snssaiList { sst, sd }` per PLMN from `.conf`:

```conf
plmn_list = ({ mcc = 208; mnc = 99; mnc_length = 2;
               snssaiList = ( { sst = 1; }); });
```

### 14.2 Signalling path

| Stage | S-NSSAI usage |
|-------|---------------|
| NG Setup | gNB advertises supported slices; AMF returns SliceSupportList |
| Initial Context Setup | AllowedNSSAI to UE context |
| PDU Session Setup | Per-session S-NSSAI |
| Handover Request | AllowedNSSAI + session S-NSSAI |
| E1 CU-UP selection | `get_new_cuup_for_ue(rrc, ue, sst, sd)` — slice-aware CU-UP pick |

### 14.3 Data plane

SDAP/QFI mapping is per-DRB; slice isolation is at **PDU session / S-NSSAI** level via separate bearers and CU-UP instances — not MAC-level slice scheduler (LTE `slicing/` module is LTE-only).

---

## 15. Mobility Management

### 15.1 Neighbour configuration

| Source | Function | Content |
|--------|----------|---------|
| SIB3 | `get_sib3_intra_freq_neighbors()` | Intra-freq neighbours, offsets |
| SIB4 | `get_sib4_inter_freq_neighbors()` | Inter-freq |
| Static config | gNB `.conf` neighbour list | For N2 HO target gNB ID |

### 15.2 Measurement events

| Event | Config | Action |
|-------|--------|--------|
| A2 | Serving becomes worse than threshold | Stop searching / trigger A3 prep |
| A3 | Neighbour offset better than serving | HO (F1 or N2) |
| Periodic | RSRP reporting | CSI/RRM input |

RSRP mapping in RRC: internal value → dBm via −157 offset (`process_Event_Based_Measurement_Report()`).

### 15.3 Idle mobility

Cell reselection — UE-side RRC from SIB; gNB does not control idle mobility beyond broadcast parameters.

---

## 16. Throughput Optimization

### 16.1 Scheduler mechanisms

| Mechanism | Effect | Code |
|-----------|--------|------|
| Proportional fair | Fairness vs peak rate | `pf_dl()`, `pf_ul()` |
| BLER link adaptation | MCS tracking | `get_mcs_from_bler()` |
| HARQ | Reliability, multi-round gain | DL/UL HARQ managers |
| MIMO layers | Peak rate | `get_dl_nrOfLayers()` from CSI RI |
| Min grant PRB | Avoid starvation | `min_grant_prb` config |
| phy-test mode | Peak bench (bypass PF/BLER) | `--phy-test`, `gNB_scheduler_phytest.c` |

### 16.2 Operational tuning

| Parameter | Typical effect |
|-----------|----------------|
| `sl_ahead` | Lower = less pipeline delay; too low → late processing |
| `dl_bler_target_*` | Lower BLER target → robust MCS, lower peak rate |
| Thread pool size | Parallel LDPC decode → higher UL throughput |
| FHI compression | BFP 9-bit vs 16-bit → bandwidth vs EVM |
| `--phy-test` + fixed MCS 27 + max RB | Maximum lab throughput, not production RRM |

### 16.3 Monitoring

| Output | Metrics |
|--------|---------|
| `nrMAC_stats.log` | Per-UE throughput (TX/RX bytes), BLER, MCS, HARQ rounds |
| `nrL1_stats.log` | DLSCH encode time, PUSCH LDPC time, slot indication latency |
| E2 KPM (`ran_func_kpm.c`) | PRB utilization, UE byte counters |
| `dump_pdsch_stats()` / `dump_pusch_stats()` | Per-RNTI Qm, total bytes |

---

## 17. Latency Analysis

### 17.1 Fixed pipeline components

| Component | Typical slots | Config / code |
|-----------|---------------|---------------|
| `sl_ahead` | 2–10 | RU `.conf`, `nr-softmodem.c` |
| UL grant lookahead | K2 (slot offset) | `UL_tti_req_ahead[]` |
| HARQ RTT | 1+ slots (process + feedback) | TDD pattern dependent |
| RRC reconfig delay | 10+ slots hardcoded | `nr_mac_get_reconfig_delay_slots()` |
| PDCP reordering | `t-Reordering` ms | PDCP config from RRC |
| RLC AM retx | RTT + processing | RLC timers |

### 17.2 End-to-end latency budget (connected mode DL, monolithic)

```
Core UPF scheduling          ~1–5 ms (external)
GTP → SDAP → PDCP → RLC      ~0.1 ms (software)
MAC scheduler wait           0–1 slot (0.5 ms @ 30 kHz)
sl_ahead pipeline            sl_ahead × slot_duration (e.g. 6 × 0.5 = 3 ms)
PHY encode + eCPRI           ~0.1–0.5 ms (L1 stats)
RU OTA                       1 slot air time
─────────────────────────────────────────────
Typical DU+RU minimum        ~4–8 ms (excluding core, HARQ retx)
```

### 17.3 L1 latency instrumentation

`dump_L1_meas_stats()` in `executables/nr-gnb.c`:

- `L1 Tx job`, `L1 Rx job` — thread scheduling delay
- `L1 Tx processing`, `L1 Rx processing` — PHY compute time
- `Slot Indication`, `UL Indication` — MAC callback duration
- `DLSCH encoding`, `PUSCH inner-receiver`, `LDPC decode`

No built-in user-plane RTT histogram; use external ping/iperf + MAC logs.

### 17.4 URLLC

**Not implemented** in v26 NR MAC: no mini-slot, preemption, or low-latency scheduler. L1 TX/RX thread split exists (`L1_tx_thread` / `L1_rx_thread` comment: "Added for URLLC") as infrastructure only.

---

## 18. Implementation Status Matrix

| Mechanism | Status | Notes |
|-----------|--------|-------|
| MAC PF scheduler + BLER LA | ✅ Full | Single CC |
| NR CA | ❌ | Not in scheduler |
| RLC AM/UM/TM | ✅ Full | |
| PDCP + NEA/NIA | ✅ Full | |
| SDAP QFI↔DRB | ✅ Full | Configurable |
| CU/DU split F1 | ✅ Full | |
| CU-UP E1 | ✅ Full | |
| RRC connection/reconfig/reestab | ✅ Full | |
| F1 HO | ✅ Full | Inter-DU |
| N2 HO | ✅ Full | Source + target |
| Xn HO | ❌ | Lib only |
| NGAP reg + PDU session | ✅ Full | |
| Path Switch | ❌ Stub | |
| NAS gNB | Relay only | |
| NAS UE 5GS | ✅ Partial | |
| Network slicing config | ✅ Full | No MAC slice scheduler |
| A3 mobility | ✅ Full | |
| URLLC MAC | ❌ | |
| E2 RAN functions | ✅ Partial | KPM, custom MAC/GTP |

---

## 19. Worked Example: PDU Session DL Through Full Stack

**Setup:** Monolithic gNB, 1 UE, PDU session with QFI=1, 5QI=9 (non-GBR), DRB ID=1, 1000-byte IP packet from UPF.

| Step | Layer | Function | Data |
|------|-------|----------|------|
| 1 | GTP-U | `gtp_itf` RX callback | IP packet + QFI=1 in extension |
| 2 | SDAP | `sdap_data_req()` | QFI→DRB1, add SDAP header (if configured) |
| 3 | PDCP | `nr_pdcp_data_req_drb()` | Assign SN, cipher → PDCP PDU |
| 4 | RLC AM | `nr_rlc_data_req()` | Segment if needed → RLC PDU |
| 5 | MAC | `gNB_dlsch_ulsch_scheduler()` | `pf_dl` selects UE |
| 6 | MAC | `nr_mac_rlc_multi_data_req()` | LCID=4 (DRB1+3), build MAC subPDU |
| 7 | MAC | `prepare_pdsch_pdu()` | RB alloc, MCS=16, layers=1 |
| 8 | PHY | `nr_dlsch_encoding` + `nr_modulation` | Bits→QAM→RE map |
| 9 | PHY | `phy_procedures_gNB_TX` | PDSCH in `txdataF` |
| 10 | RU | `xran_fh_tx_send_slot` | eCPRI U-plane IQ |
| 11 | UE | PDSCH decode | Reverse stack → IP at UE |

**QoS effect:** 5QI=9 → priority 90 (non-GBR); LCID 4 multiplexed with higher-priority SRBs if pending.

---

## 20. How Mechanisms Operate (General Principles)

Every RAN mechanism in OAI follows the same operating pattern:

```
┌─────────────────────────────────────────────────────────────────┐
│  CONTROL PLANE (slow, explicit signalling)                       │
│  RRC / F1AP / NGAP / NAS  →  configure both peers identically   │
└───────────────────────────────┬─────────────────────────────────┘
                                │ CellGroupConfig, RadioBearerConfig,
                                │ SecurityModeCommand, MeasConfig
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│  USER PLANE (fast, per-slot / per-PDU)                          │
│  gNB schedules  ←── air interface contract ──→  UE obeys grant  │
└─────────────────────────────────────────────────────────────────┘
```

### 20.1 Three ways mechanisms are synchronized

| Method | When used | OAI example |
|--------|-----------|-------------|
| **Broadcast (common)** | All UEs in cell | MIB → SIB1 → SIB2+ in `schedule_nr_mib()` / UE RRC acquire |
| **Dedicated RRC** | Per-UE bearers, BWP, measurements | `RRCReconfiguration` with `CellGroupConfig` + `RadioBearerConfig` |
| **Dynamic L1/L2 (DCI)** | Per-slot scheduling | gNB `prepare_pdsch_pdu()` ↔ UE DCI decode in `ue_dci_configuration()` |

If any matched parameter diverges (wrong RNTI, MCS table, LCID, cipher key), the link fails silently (CRC fail, decipher fail) or explicitly (RRC failure, RLF).

### 20.2 Mechanism = state machine + message contract

Each layer maintains **local state** updated by:

1. **Configuration** (RRC ASN.1 IEs applied once or on reconfig).
2. **Per-TTI signalling** (DCI, HARQ feedback, SR/BSR).
3. **Per-PDU processing** (RLC SN, PDCP SN, MAC CE).

The **contract** is 3GPP TS 38.2xx/38.3xx; OAI implements the same ASN.1 structures on gNB (`rrc_gNB.c`) and UE (`rrc_UE.c`).

### 20.3 OAI-specific coupling points

| Coupling | gNB side | UE side |
|----------|----------|---------|
| L2↔L1 | nFAPI (`nfapi_nr_*`) | FAPI (`fapi_nr_*`) |
| RRC↔MAC | `mac_rrc_dl_handler.c` / F1AP | `config_ue.c` via `nr_rrc_send_msg_to_mac()` |
| RRC↔RLC/PDCP | `nr_rlc_add_drb()`, `nr_pdcp_*` | `nr_rrc_ue_process_RadioBearerConfig()` |
| Core↔RAN | NGAP → RRC | NAS → RRC transparent container |

#### Control vs user plane (Mermaid)

```mermaid
flowchart TB
  subgraph CP["Control plane — configure once"]
    NGAP["NGAP / F1AP"]
    RRCg["rrc_gNB.c"]
    RRCu["rrc_UE.c"]
    CG["CellGroupConfig"]
    RB["RadioBearerConfig"]
    NGAP --> RRCg
    RRCg -->|RRCReconfiguration| RRCu
    RRCg --> CG
    RRCg --> RB
    RRCu -->|configure_ue| MACu["config_ue.c"]
    RRCg -->|mac_rrc_dl_handler| MACg["gNB MAC"]
  end

  subgraph UP["User plane — every slot"]
    MACg2["gNB_dlsch_ulsch_scheduler"]
    DCI["PDCCH DCI"]
    MACu2["nr_ue_dl/ul_scheduler"]
    MACg2 -->|OTA| DCI
    DCI --> MACu2
  end

  CP -.->|matched params| UP
```

---

## 21. gNB vs UE: Symmetric Stack and Roles

### 21.1 Side-by-side stack

```
         gNB (network)                          UE (terminal)
──────────────────────────────────────────────────────────────────
  NGAP / F1AP / E1AP                         NAS (5GMM/5GSM)
       RRC (rrc_gNB.c)                            RRC (rrc_UE.c)
  MAC sched (gNB_scheduler*.c)              MAC (nr_ue_scheduler.c)
  RLC (nr_rlc, same code path)              RLC (same nr_rlc module)
  PDCP (CU-UP or monolithic)                PDCP (nr_pdcp)
  SDAP (CU-UP or monolithic)                SDAP (nr_sdap)
  PHY TX/RX (phy_procedures_nr_gNB.c)       PHY (phy_procedures_nr_ue.c)
       RU / eCPRI                                 RF / rfsim
```

### 21.2 Complementary roles (not mirror images)

| Layer | gNB operates as… | UE operates as… |
|-------|------------------|-----------------|
| **RRC** | Configures cell + UE; decides HO | Applies config; reports measurements |
| **MAC** | **Scheduler** — assigns RBs, MCS, HARQ | **Executor** — decodes DCI, builds MAC PDU per grant |
| **RLC** | Same AM/UM/TM logic both directions | Same entities, opposite direction |
| **PDCP** | Cipher/decipher per direction | Same algorithms, reciprocal keys |
| **PHY DL** | **Transmitter** — encode PDSCH | **Receiver** — decode PDSCH |
| **PHY UL** | **Receiver** — decode PUSCH | **Transmitter** — encode PUSCH |

### 21.3 Slot pipeline symmetry

**gNB** (`executables/nr-gnb.c`):

```
ru_thread RX slot N  →  L1_tx (slot N+sl_ahead)  →  MAC schedule  →  PHY TX
                    →  L1_rx (slot N)           →  PHY RX UL      →  MAC UL ind
```

**UE** (`executables/nr-ue.c`):

```
RF RX slot N  →  processSlotRX  →  PHY DL decode  →  nr_ue_dl_scheduler (DCI)
RF TX slot N+k → processSlotTX →  nr_ue_ul_scheduler (PUSCH) → phy_procedures_nrUE_TX
```

UE L2 is triggered by PHY slot callbacks (`UE->if_inst->ul_indication`, `dl_indication`) — mirror of gNB `NR_slot_indication` / `NR_UL_indication`.

#### gNB vs UE slot threads (Mermaid)

```mermaid
flowchart TB
  subgraph gNB["gNB (nr-gnb.c / nr-ru.c)"]
    direction TB
    GRU["ru_thread: fh_south_in"]
    GTX["L1_tx_thread: tx_func"]
    GRX["L1_rx_thread: rx_func"]
    GRU -->|L1_tx_out| GTX
    GRU -.->|resp_L1| GRX
    GTX --> S1["NR_slot_indication → gNB_dlsch_ulsch_scheduler"]
    GTX --> S2["phy_procedures_gNB_TX → ru_tx_func"]
    GRX --> S3["phy_procedures_gNB_uespec_RX → NR_UL_indication"]
  end

  subgraph UE["UE (nr-ue.c)"]
    direction TB
    URX["processSlotRX: PHY DL"]
    UTX["processSlotTX: PHY UL"]
    URX --> S4["dl_indication → nr_ue_dl_scheduler"]
    UTX --> S5["ul_indication → nr_ue_ul_scheduler"]
    S5 --> S6["phy_procedures_nrUE_TX"]
  end

  S2 <-->|RF / rfsim| S4
  S6 <-->|RF / rfsim| S3
```

### 21.4 Key UE source files

| Component | Path |
|-----------|------|
| UE MAC scheduler | `openair2/LAYER2/NR_MAC_UE/nr_ue_scheduler.c` |
| UE MAC config from RRC | `openair2/LAYER2/NR_MAC_UE/config_ue.c` |
| UE RRC | `openair2/RRC/NR_UE/rrc_UE.c` |
| UE PHY TX/RX | `openair1/SCHED_NR_UE/phy_procedures_nr_ue.c` |
| UE main loop | `executables/nr-ue.c` |
| RRC→MAC messages | `openair2/COMMON/rrc_messages_types.h` (`nr_mac_rrc_config_*`) |

---

## 22. Mechanism Matching gNB ↔ UE

Matching means **both sides use the same parameter values** for a given mechanism. Parameters come from common config (SIB), dedicated RRC, or dynamic DCI.

### 22.1 Matching matrix (what must align)

| Mechanism | Matched parameters | Config source | gNB code | UE code |
|-----------|-------------------|---------------|----------|---------|
| **Cell access** | PCI, SCS, BW, Point A, TDD pattern | SIB1 + RRC | `gnb_config.c`, MIB/SIB sched | `rrc_UE.c` SIB decode → MAC |
| **RNTI** | C-RNTI, CS-RNTI | RRC Setup / Reconfig | `UE->rnti` in MAC sched | `mac->crnti` |
| **BWP** | DL/UL BWP id, RB count, SCS | `CellGroupConfig` | MAC `UE_sched_ctrl` | `config_ue.c` `configure_bwps()` |
| **PDCCH** | CORESET, SearchSpace, DCI format | `CellGroupConfig` | `find_pdcch_resources()` | `ue_dci_configuration()` |
| **PDSCH** | RB start/size, MCS, layers, DMRS | DCI + RRC PDSCH config | `prepare_pdsch_pdu()` | DCI → `fapi_nr_dl_config` → PHY |
| **PUSCH** | K2 offset, RB, MCS, TP | DCI (UL grant) | `nr_schedule_ulsch()` | `nr_ue_ul_scheduler()` PUSCH PDU |
| **HARQ** | Process ID, NDI, RV | DCI | `finish_nr_dl_harq()` | `pusch_data.harq_process_id` |
| **LCID↔DRB** | LCID = DRB + 3 | RRC bearer + F1 setup | `mac_rrc_dl_handler.c` | `nr_rrc_manage_rlc_bearers()` |
| **RLC mode** | AM/UM, SN length, timers | `RLC-BearerConfig` in CellGroup | `nr_rlc_add_drb()` | `nr_rrc_manage_rlc_bearers()` |
| **PDCP** | SN size, t-Reordering, ROHC | `RadioBearerConfig` | CU-UP / RRC | `nr_rrc_ue_process_RadioBearerConfig()` |
| **Security** | NEA/NIA alg, keys (K_rrcenc, K_upenc…) | SecurityModeCommand | `set_UE_security_key()` | `get_security_rrc_parameters()` |
| **SDAP** | QFI→DRB map, header presence | RRC + E1 | `nr_sdap_qfi2drb_map_add()` | `add_drb()` SDAP entity |
| **QoS priority** | 5QI → LC priority | NGAP QoS → MAC | `get_qos_config()` | Same tables in UE MAC LC list |
| **Measurements** | A3 offset, thresholds, object id | `MeasConfig` in RRC | `fill_measurement_configuration()` | `nr_rrc_ue_process_measConfig()` |
| **TA** | Timing advance command | MAC CE | MAC TA command | `schedule_ta_command()` |
| **PRACH** | Preamble index, occasion | SIB + RRC | `nr_schedule_RA()` | `nr_ue_prach_scheduler()` |

### 22.2 Configuration delivery path (the main matching pipeline)

```
gNB RRC builds parameters
  │
  ├─► DU MAC/RLC     handle_ue_context_drbs_setup()     [mac_rrc_dl_handler.c]
  │       nr_rlc_add_drb(), nr_mac_add_lcid()
  │
  └─► UE via RRCReconfiguration
        ├─ masterCellGroup (OCTET STRING) ──► transparent CellGroupConfig bytes
        │     UE RRC: nr_rrc_ue_process_masterCellGroup()
        │     UE MAC: configure_ue() in config_ue.c
        │
        └─ radioBearerConfig ──► nr_rrc_ue_process_RadioBearerConfig()
              PDCP/RLC/SDAP entities on UE
```

**Important (TS 38.473):** CU does not re-encode `CellGroupConfig` — DU generates ASN.1, CU forwards encoded bytes to UE (`rrc_gNB.c`: store for transparent forwarding). Both DU and UE parse the **same** `NR_CellGroupConfig_t` structure.

### 22.3 Dynamic matching per slot (DCI contract)

gNB and UE never exchange PDUs at MAC scheduling time over a backhaul link — they match **only through the air interface**:

```
gNB MAC: PDCCH DCI { RNTI, MCS=16, RB=50-99, NDI=1, HARQ_ID=3, RV=0 }
   ↓ over-the-air
UE MAC: ue_dci_configuration() decodes same DCI fields
UE PHY: PUSCH/PDSCH decode using those exact parameters
```

Mismatch example: gNB sends MCS 28 but UE table expects MCS 16 → CRC failure → HARQ retx.

### 22.4 Split-stack matching (CU/DU/UE)

| Parameter | Authoritative node | Consumer |
|-----------|-------------------|----------|
| CellGroupConfig (MAC/RLC PHY params) | DU | UE (via RRC) |
| RadioBearerConfig (PDCP/SDAP) | CU-CP → CU-UP + UE | CU-UP, UE |
| QoS flows (QFI, 5QI) | AMF via NGAP | CU-UP SDAP, DU MAC priority |
| GTP TEID | CU-UP / UPF | Must match at tunnel endpoints |
| F1-U TEID | CU-UP assigns, DU uses | `drb_gtpu_create()` both sides |

#### RRC config matching pipeline (Mermaid)

```mermaid
flowchart LR
  subgraph gNB_side["gNB / DU"]
    F1["F1AP Bearer Setup"]
    HD["handle_ue_context_drbs_setup()"]
    RLCa["nr_rlc_add_drb()"]
    MACa["nr_mac_add_lcid()"]
    CGb["CellGroupConfig ASN.1"]
    F1 --> HD --> RLCa --> MACa
    HD --> CGb
  end

  subgraph air["RRC over air"]
    REC["RRCReconfiguration"]
    MCG["masterCellGroup OCTET STRING"]
    RBC["radioBearerConfig"]
    REC --> MCG
    REC --> RBC
  end

  subgraph UE_side["UE"]
    PR["nr_rrc_ue_process_rrcReconfiguration()"]
    PM["nr_rrc_ue_process_masterCellGroup()"]
    CU["configure_ue() config_ue.c"]
    RBc["nr_rrc_ue_process_RadioBearerConfig()"]
    MCG --> PM --> CU
    RBC --> RBc
  end

  CGb -->|transparent bytes| MCG
  HD --> REC
```

#### Per-slot DCI matching (Mermaid)

```mermaid
sequenceDiagram
  participant gMAC as gNB MAC prepare_pdsch_pdu
  participant gPHY as phy_procedures_gNB_TX
  participant Air as Over-the-air
  participant uMAC as UE nr_ue_dl_scheduler
  participant uPHY as UE PHY decode

  Note over gMAC: slot 100.10 C-RNTI 0x4601
  gMAC->>gMAC: RB 20-69 MCS 16 HARQ 2 NDI=1
  gMAC->>gPHY: DL_req + TX_req
  gPHY->>Air: PDCCH DCI + PDSCH
  Air->>uMAC: ue_dci_configuration()
  uMAC->>uMAC: decode same RNTI RB MCS HARQ
  uMAC->>uPHY: fapi_nr_dl_config
  uPHY->>uPHY: LDPC decode → MAC SDU
```

---

## 23. Worked Examples: Matching in Operation

### 23.1 Example 1 — Cell search and initial access (mechanism bootstrap)

**Goal:** UE and gNB agree on physical layer before any dedicated config.

| Step | gNB | UE | Matched parameter |
|------|-----|-----|-------------------|
| 1 | `schedule_nr_mib()` transmits MIB | PHY sync → decode MIB | SFN, SCS common, CORESET0 idx |
| 2 | `schedule_nr_sib1()` | RRC acquire SIB1 | PLMN, cellBarred, TDD, initial BWP |
| 3 | UE sends RRCSetupRequest (Msg3) | `nr_rrc_ue_prepare_RRCSetupRequest()` | RA-RNTI → new C-RNTI pending |
| 4 | gNB `rrc_handle_RRCSetupRequest()` | RRCSetup | **C-RNTI assigned** — both store same value |
| 5 | RRCSetup includes CellGroupConfig | `nr_rrc_cellgroup_configuration()` | PDCCH/PDSCH/PUSCH common configs |

**Failure if mismatched:** UE uses wrong SCS → cannot decode SIB1; wrong PCI → never camps.

### 23.2 Example 2 — PDU session bearer setup (full stack matching)

**Scenario:** AMF creates PDU session QFI=1, 5QI=9, DRB ID=1.

**gNB/DU side** (`mac_rrc_dl_handler.c` — `handle_ue_context_drbs_setup()`):

```c
nr_rlc_add_drb(UE->rnti, drb->id, rlc_BearerConfig);   // LCID, AM SN=12
c.lcid = rlc_BearerConfig->logicalChannelIdentity;      // typically drb_id+3 = 4
c.qos_config[q] = get_qos_config(&drb->nr.flows[q].param); // 5QI=9 → priority
nr_mac_add_lcid(&UE->UE_sched_ctrl, &c);
// CellGroupConfig.rlc_BearerToAddModList updated for UE RRC message
```

**UE side** (`rrc_UE.c` — `nr_rrc_ue_process_RadioBearerConfig()`):

```c
rrc_ue_add_bearer(ue_id, drb, &security_up_parameters);  // PDCP entity, keys
// nr_rrc_manage_rlc_bearers() from CellGroupConfig → RLC AM same SN length
// SDAP entity + qfi2drb_map from NAS/RRC
```

**Matching checklist after reconfig:**

| Item | gNB value | UE value |
|------|-----------|----------|
| DRB ID | 1 | 1 |
| LCID | 4 | 4 |
| RLC mode | AM, SN=12 | AM, SN=12 |
| PDCP SN | 12-bit (from RRC) | 12-bit |
| Cipher | NEA2, K_upenc | NEA2, K_upenc (same key) |
| SDAP QFI→DRB | QFI 1 → DRB 1 | QFI 1 → DRB 1 |
| MAC priority | 90 (5QI 9) | 90 |

**First DL packet:** gNB MAC multiplexes LCID 4 in PDSCH; UE MAC parses subheader LCID=4 → RLC DRB 1 → PDCP decipher → SDAP strip QFI → IP.

### 23.3 Example 3 — DL slot: scheduler ↔ UE DCI match

**gNB** slot 10, frame 100 — schedules UE rnti=0x4601:

```
gNB MAC (gNB_scheduler_dlsch.c):
  pf_dl selects UE 0x4601
  prepare_pdsch_pdu: RB 20-69, MCS 16 (64-QAM), 1 layer, HARQ proc 2, NDI=1
  PDCCH: DCI format 1_1, C-RNTI=0x4601
  PHY: phy_procedures_gNB_TX → PDSCH on txdataF
```

**UE** slot 10, frame 100:

```
UE MAC (nr_ue_scheduler.c):
  nr_ue_dl_scheduler() → ue_dci_configuration()
    decodes DCI: C-RNTI=0x4601 ✓ (matches mac->crnti)
    extracts RB 20-69, MCS 16, HARQ ID 2, NDI=1
  scheduled_response → PHY DL config

UE PHY:
  phy_procedures_nrUE_RX (in RX thread)
    LDPC decode with MCS 16, same RB allocation
    CRC OK → MAC PDU to nr_ue_process_dlsch
    LCID 4 SDU → RLC → PDCP
```

**HARQ matching:**

| Field | gNB TX | UE feedback |
|-------|--------|-------------|
| HARQ process ID | 2 | PUCCH ACK/NACK for proc 2 |
| NDI toggle | 1 (new TX) | UE expects new data |
| RV on retx | 0→2→3→1 (`nr_get_rv()`) | Same RV in retx DCI |

### 23.4 Example 4 — UL slot: grant ↔ PUSCH match

**gNB** schedules UL in slot 12 (K2 from slot 10 DCI):

```
gNB: nr_schedule_ulsch() → UL_tti_req: PUSCH for rnti 0x4601, RB 30-49, MCS 12
     DCI format 0_1 in slot 10 with K2=2
```

**UE**:

```
UE slot 10: ue_dci_configuration() stores UL grant in ul_config_request[slot 12]
UE slot 12: nr_ue_ul_scheduler()
  lockGet_ul_config(frame, slot 12) — must match gNB UL_tti_req timing
  build PUSCH PDU: same RB, MCS, HARQ ID
  pull RLC data via nr_mac_rlc_data_req equivalent on UE side
  phy_procedures_nrUE_TX()
```

**gNB RX** slot 12:

```
phy_procedures_gNB_uespec_RX() → CRC OK
nr_rx_sdu() → parse LCID → nr_mac_rlc_data_ind()
```

Mismatch: UE transmits on wrong slot (K2 misread) → gNB sees no energy → UL BLER spike.

### 23.5 Example 5 — Security mechanism matching

**Flow:**

```
AMF provides K_gNB* in Initial Context Setup
  → rrc_gNB: SecurityModeCommand (cipher=NEA2, integrity=NIA2)
  → UE: applies algorithms in nr_rrc_ue_process_RadioBearerConfig()
  → Both derive K_rrcenc, K_rrcint, K_upenc, K_upint from same K_gNB
```

| Direction | gNB action | UE action | Must match |
|-----------|------------|-----------|------------|
| DL PDCP | Encrypt with K_upenc, COUNT | Decipher with K_upenc, COUNT | SN + direction bit |
| UL PDCP | Decipher | Encrypt | Same |
| SRB integrity | Verify MAC-I | Generate MAC-I | K_rrcint, COUNT |

COUNT desync (e.g. after HO without status transfer) → decipher failure → RLF.

### 23.6 Example 6 — Measurement and HO matching

**A3 config (gNB → UE via MeasConfig):**

```
gNB RRC: prepare_a3_event_report(offset=+3 dB, hysteresis=1 dB)
UE RRC:  nr_rrc_ue_process_measConfig() — stores same thresholds
UE MAC:  nr_rrc_mac_config_req_meas() — neighbour cell list
```

**UE reports:** neighbour RSRP = −90 dBm, serving = −95 dBm → A3 satisfied (neighbour better by 5 dB > offset+hyss).

**gNB decides:** `process_Event_Based_Measurement_Report()` → F1 HO or N2 HO.

**HO matching (reconfigurationWithSync):**

| Parameter | Source cell | Target cell | UE action |
|-----------|-------------|-------------|-----------|
| PCI | 0 | 1 | `nr_rrc_process_reconfigurationWithSync()` |
| C-RNTI | 0x4601 | 0x4702 (new) | Update `mac->crnti` |
| CellGroupConfig | Source DU | Target DU config | Re-apply MAC/RLC |
| PDCP | Status transfer (SN) | Continue COUNT | `reestablishPDCP` flags if needed |

Both gNB and UE must apply **`RadioBearerConfig.reestablishPDCP`** and **`reestablishRLC`** flags identically or data loss occurs.

### 23.7 Example 7 — QoS / slicing match (5GC → air)

```
AMF PDU Session Setup: S-NSSAI {sst=1}, QFI=1, 5QI=9
  → NGAP → RRC bearer setup
  → CU-UP: SDAP qfi2drb_map[1]=DRB1
  → DU MAC: LCID 4 priority from 5QI 9
  → UE: same SDAP map + LC priority from RRC
  → GTP-U: QFI extension header on N3 and F1-U
```

End-to-end QoS is matched by **QFI at SDAP** and **LCID priority at MAC**; gNB scheduler PF does not per-QFI schedule — both sides still agree on which DRB carries which QFI.

---

## 24. Key Source File Index

| Topic | Path |
|-------|------|
| MAC scheduler | `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler.c` |
| DL scheduling | `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_dlsch.c` |
| UL scheduling | `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_ulsch.c` |
| RRM primitives | `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_primitives.c` |
| MAC↔RRC | `openair2/LAYER2/NR_MAC_gNB/mac_rrc_dl_handler.c` |
| RLC | `openair2/LAYER2/nr_rlc/nr_rlc_oai_api.c` |
| PDCP | `openair2/LAYER2/nr_pdcp/nr_pdcp_entity.c` |
| SDAP | `openair2/SDAP/nr_sdap/nr_sdap_entity.c` |
| L1 TX/RX | `executables/nr-gnb.c`, `openair1/SCHED_NR/phy_procedures_nr_gNB.c` |
| L1/L2 IF | `openair2/NR_PHY_INTERFACE/NR_IF_Module.c` |
| RRC | `openair2/RRC/NR/rrc_gNB.c` |
| Mobility/HO | `openair2/RRC/NR/rrc_gNB_mobility.c` |
| F1AP | `openair2/F1AP/f1ap_cu_ue_context_management.c` |
| NGAP | `openair3/NGAP/ngap_gNB_handlers.c` |
| XnAP lib | `openair2/XNAP/lib/xnap_gNB_interface_management.c` |
| NAS UE | `openair3/NAS/NR_UE/nr_nas_msg.c` |
| gNB config | `openair2/GNB_APP/gnb_config.c` |
| CU-UP handler | `openair2/E1AP/cucp_cuup_handler.c` |
| RRC docs | `doc/RRC/rrc-dev.md`, `doc/MAC/mac-usage.md` |
| E2 KPM | `openair2/E2AP/RAN_FUNCTION/O-RAN/ran_func_kpm.c` |
| UE MAC scheduler | `openair2/LAYER2/NR_MAC_UE/nr_ue_scheduler.c` |
| UE MAC config | `openair2/LAYER2/NR_MAC_UE/config_ue.c` |
| UE RRC | `openair2/RRC/NR_UE/rrc_UE.c` |
| UE PHY | `openair1/SCHED_NR_UE/phy_procedures_nr_ue.c`, `executables/nr-ue.c` |
| RRC↔MAC UE IF | `openair2/COMMON/rrc_messages_types.h`, `openair2/RRC/NR_UE/L2_interface_ue.h` |
| gNB bearer setup | `openair2/LAYER2/NR_MAC_gNB/mac_rrc_dl_handler.c` |
| CellGroup transparent fwd | `openair2/RRC/NR/rrc_gNB.c` (store encoded bytes) |

---

## Appendix A — Mermaid Function Flow Diagrams

Quick-reference diagrams for all major OAI function chains. Render in any Mermaid viewer (GitHub, VS Code, Cursor preview).

### A.1 Layer stack — gNB and UE functions

```mermaid
flowchart LR
  subgraph gNB_L3["gNB L3"]
    gRRC["rrc_gNB.c"]
    gNGAP["ngap_gNB_handlers.c"]
  end
  subgraph gNB_L2["gNB L2"]
    gMAC["gNB_dlsch_ulsch_scheduler"]
    gRLC["nr_mac_rlc_* / nr_rlc_*"]
    gPDCP["nr_pdcp_*"]
    gSDAP["sdap_data_req"]
  end
  subgraph gNB_L1["gNB L1"]
    gPHY["phy_procedures_gNB_TX/RX"]
  end

  subgraph UE_L3["UE L3"]
    uNAS["nr_nas_msg.c"]
    uRRC["rrc_UE.c"]
  end
  subgraph UE_L2["UE L2"]
    uMAC["nr_ue_dl/ul_scheduler"]
    uRLC["nr_rlc_*"]
    uPDCP["nr_pdcp_*"]
    uSDAP["sdap_data_ind"]
  end
  subgraph UE_L1["UE L1"]
    uPHY["phy_procedures_nrUE_TX/RX"]
  end

  gNGAP --> gRRC
  gRRC --> gMAC
  gSDAP --> gPDCP --> gRLC --> gMAC --> gPHY
  uNAS --> uRRC --> uMAC
  uSDAP --> uPDCP --> uRLC --> uMAC --> uPHY
  gPHY <-->|air| uPHY
```

### A.2 PHY DL transmit — `phy_procedures_gNB_TX()`

```mermaid
flowchart TD
  IN(["DL_req + TX_req from MAC"]) --> CLR["Clear txdataF per slot"]
  CLR --> PRS["nr_generate_prs()"]
  PRS --> UDCI["nr_generate_dci() UL DCI"]
  UDCI --> LOOP{"For each DL PDU"}
  LOOP -->|SSB| SSB["nr_common_signal_procedures()"]
  LOOP -->|PDCCH| PDCCH["nr_generate_dci()"]
  LOOP -->|CSI-RS| CSI["nr_generate_csi_rs_gNB()"]
  LOOP -->|PDSCH| PDSCH["nr_generate_pdsch()"]
  PDSCH --> ENC["nr_dlsch_encoding() LDPC"]
  ENC --> SCR["Scramble + nr_modulation()"]
  SCR --> MAP["nr_pdsch_symbol_processing() → txdataF"]
  SSB --> ROT["apply_nr_rotation_TX()"]
  PDCCH --> ROT
  CSI --> ROT
  MAP --> ROT
  ROT --> OUT(["ru_tx_func → txdataF_BF → eCPRI"])
```

### A.3 PHY UL receive — `phy_procedures_gNB_uespec_RX()`

```mermaid
flowchart TD
  IN(["UL_tti_req scheduled PUSCH"]) --> PUCCH["handle_pucch() UCI/HARQ-ACK"]
  PUCCH --> PUSCH["handle_pusch_job_trigger()"]
  PUSCH --> EQ["Channel est + equalize rxdataF_comp"]
  EQ --> LLR["nr_ulsch_compute_llr()"]
  LLR --> DEC["LDPC decode nr_ulsch_procedures()"]
  DEC --> CRC{"CRC OK?"}
  CRC -->|Yes| IND["NR_UL_indication → nr_rx_sdu()"]
  CRC -->|No| HARQ["HARQ NACK via UCI"]
  IND --> RLC["nr_mac_rlc_data_ind()"]
```

### A.4 UE PHY/MAC slot — `processSlotTX` / `processSlotRX`

```mermaid
flowchart TD
  subgraph RX["processSlotRX (nr-ue.c)"]
    R1["PHY DL decode PDCCH/PDSCH"]
    R2["dl_indication → nr_ue_dl_scheduler()"]
    R3["ue_dci_configuration()"]
    R4["scheduled_response → PHY"]
    R1 --> R2 --> R3 --> R4
  end

  subgraph TX["processSlotTX (nr-ue.c)"]
    T1["ul_indication → nr_ue_ul_scheduler()"]
    T2["Build PUSCH from UL grant"]
    T3["nr_mac_rlc pull + BSR/SR"]
    T4["phy_procedures_nrUE_TX()"]
    T1 --> T2 --> T3 --> T4
  end

  RX --> TX
```

### A.5 RLC AM — gNB and UE matching functions

```mermaid
sequenceDiagram
  participant PDCP
  participant RLC as nr_rlc_entity_am
  participant MACg as gNB MAC
  participant Air
  participant MACu as UE MAC

  Note over PDCP,MACu: Downlink
  PDCP->>RLC: nr_rlc_data_req() SDU
  MACg->>RLC: nr_mac_rlc_data_req() pull PDU
  RLC->>MACg: generate_pdu()
  MACg->>Air: PDSCH
  Air->>MACu: DL MAC SDU
  MACu->>RLC: recv_pdu() UE side
  RLC->>PDCP: deliver_sdu()

  Note over PDCP,MACu: Uplink (reverse)
  PDCP->>RLC: UE nr_rlc_data_req()
  MACu->>RLC: UE generate_pdu()
  MACu->>Air: PUSCH
  Air->>MACg: nr_rx_sdu()
  MACg->>RLC: nr_mac_rlc_data_ind()
```

### A.6 PDCP security and reordering

```mermaid
flowchart LR
  subgraph TX["nr_pdcp_entity_process_sdu()"]
    T1["Assign SN"] --> T2["Add header"]
    T2 --> T3["NIA integrity"]
    T3 --> T4["NEA cipher"]
    T4 --> T5["To RLC"]
  end

  subgraph RX["nr_pdcp_entity_recv_pdu()"]
    R1["Parse SN"] --> R2["Decipher"]
    R2 --> R3["Verify integrity"]
    R3 --> R4{"In order?"}
    R4 -->|Yes| R5["Deliver to SDAP"]
    R4 -->|No| R6["t-Reordering timer"]
    R6 --> R7["check_t_reordering()"]
  end
```

### A.7 QoS flow — AMF to air (function chain)

```mermaid
flowchart TD
  AMF["AMF PDU Session Setup"] --> NGAP["ngap_gNB_handle_pdusession_setup_request()"]
  NGAP --> RRC["rrc_gNB_process_NGAP_PDUSESSION_SETUP_REQ()"]
  RRC --> E1["E1 Bearer Context Setup"]
  E1 --> SDAPc["nr_sdap_qfi2drb_map_add() CU-UP"]
  RRC --> F1["F1 UE Context Setup"]
  F1 --> DU["handle_ue_context_drbs_setup()"]
  DU --> QOS["get_qos_config() → nr_mac_add_lcid()"]
  RRC --> UERC["RRCReconfiguration → UE"]
  UERC --> UESDAP["UE SDAP + PDCP + RLC config"]
```

### A.8 Initial access — mechanism bootstrap (gNB ↔ UE match)

```mermaid
sequenceDiagram
  participant gNB_PHY as gNB PHY/MAC
  participant gNB_RRC
  participant UE_PHY
  participant UE_RRC

  gNB_PHY->>UE_PHY: MIB schedule_nr_mib()
  UE_PHY->>UE_RRC: Sync + MIB decode
  gNB_PHY->>UE_PHY: SIB1 schedule_nr_sib1()
  UE_RRC->>UE_RRC: Camp — match PCI SCS BW
  UE_RRC->>gNB_RRC: RRCSetupRequest
  gNB_RRC->>UE_RRC: RRCSetup + C-RNTI + CellGroupConfig
  UE_RRC->>UE_RRC: nr_rrc_cellgroup_configuration()
  Note over gNB_RRC,UE_RRC: Both sides now share C-RNTI + CellGroupConfig
```

### A.9 Bearer setup — matched parameters (Example 2)

```mermaid
flowchart TB
  subgraph Params["Parameters that MUST match"]
    P1["DRB ID = 1"]
    P2["LCID = 4"]
    P3["RLC AM SN=12"]
    P4["PDCP NEA2 + K_upenc"]
    P5["SDAP QFI1→DRB1"]
    P6["MAC priority 5QI9"]
  end

  subgraph gNB_fn["gNB functions"]
    G1["handle_ue_context_drbs_setup()"]
    G2["nr_rlc_add_drb()"]
    G3["nr_mac_add_lcid()"]
    G1 --> G2 --> G3
  end

  subgraph UE_fn["UE functions"]
    U1["nr_rrc_ue_process_RadioBearerConfig()"]
    U2["nr_rrc_manage_rlc_bearers()"]
    U3["configure_ue()"]
    U1 --> U2 --> U3
  end

  G3 --> Params
  U3 --> Params
```

### A.10 HARQ DL round-trip functions

```mermaid
sequenceDiagram
  participant gMAC as gNB MAC
  participant gPHY as gNB PHY
  participant UE
  participant gUCI as handle_nr_uci

  gMAC->>gMAC: prepare_pdsch_pdu NDI=1 HARQ=2 RV=0
  gMAC->>gPHY: PDSCH TX
  gPHY->>UE: Over air
  alt CRC OK
    UE->>gUCI: PUCCH ACK HARQ proc 2
    gUCI->>gMAC: finish_nr_dl_harq success
  else CRC fail
    UE->>gUCI: PUCCH NACK
    gUCI->>gMAC: allocate_dl_retransmission RV=2
    gMAC->>gPHY: Retx same HARQ ID
  end
```

### A.11 Split CU/DU — control vs user plane functions

```mermaid
flowchart TB
  AMF -->|NGAP| CUCP["CU-CP: rrc_gNB.c"]
  CUCP -->|F1-C| DU_RRC["mac_rrc_dl_handler.c"]
  CUCP -->|E1| CUUP["CU-UP: nr_pdcp + nr_sdap"]
  UPF -->|N3 GTP| CUUP
  CUUP -->|F1-U gtpv1uSendDirect| DU_RLC["DU: nr_rlc"]
  DU_RRC --> DU_MAC["gNB_scheduler.c"]
  DU_RLC --> DU_MAC
  DU_MAC --> DU_PHY["phy_procedures_gNB_TX"]
```

---

*Generated from OpenAirInterface v26.w14 source analysis. Paths relative to `sources/openairinterface5g-v26.w14/` unless absolute.*
