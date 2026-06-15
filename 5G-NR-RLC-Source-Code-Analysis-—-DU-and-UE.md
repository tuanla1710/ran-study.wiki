# 5G NR RLC Source Code Analysis — DU and UE

**Stack:** OAI gNB v26.w14 (split DU + CU-UP or monolithic) + OAI UE  
**Project root:** `/home/oran/latuan/build/original/open5g-ran-core`  
**Spec:** 3GPP TS 38.322 (RLC), TS 38.321 (MAC subheaders + LCID)

This document explains how **NR RLC** works in open5g-ran-core, how **DU** and **UE** differ, and how RLC connects to **PDCP**, **MAC**, and **F1-U**.

---

## 1. Module layout

| File / directory | Role |
|------------------|------|
| `openair2/LAYER2/nr_rlc/nr_rlc_oai_api.c` | **MAC↔RLC** and **PDCP↔RLC** API (main integration point) |
| `openair2/LAYER2/nr_rlc/nr_rlc_oai_api.h` | Public RLC API declarations |
| `openair2/LAYER2/nr_rlc/nr_rlc_entity.h` | Entity interface (`recv_pdu`, `generate_pdu`, `recv_sdu`, …) |
| `openair2/LAYER2/nr_rlc/nr_rlc_entity_am.c` | **AM** mode (SRB + most DRBs) — TS 38.322 |
| `openair2/LAYER2/nr_rlc/nr_rlc_entity_um.c` | **UM** mode DRBs |
| `openair2/LAYER2/nr_rlc/nr_rlc_entity_tm.c` | **TM** mode (SRB0 / CCCH) |
| `openair2/LAYER2/nr_rlc/nr_rlc_pdu.c` | PDU encode/decode, segmentation |
| `openair2/LAYER2/nr_rlc/nr_rlc_ue_manager.c` | Per-UE bearers, **split vs monolithic vs UE** mode |
| `openair2/LAYER2/nr_rlc/nr_rlc_sdu.c` | SDU queue management |

---

## 2. Operating modes (DU vs CU-UP vs UE)

RLC is initialized with one of three modes via `nr_rlc_module_init()` in `nr_rlc_oai_api.c`:

| Mode | Where | Set in |
|------|-------|--------|
| `NR_RLC_OP_MODE_SPLIT_GNB` | **DU** (no PDCP on DU for user plane in split) | `NR_MAC_gNB/main.c` when `NODE_IS_DU` |
| `NR_RLC_OP_MODE_MONO_GNB` | Monolithic gNB (PDCP+RLC same process) | `NR_MAC_gNB/main.c` when monolithic |
| `NR_RLC_OP_MODE_UE` | **UE** | `NR_MAC_UE/main_ue_nr.c` |

**Per-UE structure** (`nr_rlc_ue_manager.h`):

- `srb0` — TM (CCCH / RRCSetupRequest)
- `srb[0..2]` — SRB1/2/3 (AM)
- `drb[0..MAX_DRBS-1]` — DRBs (AM or UM)
- `lcid2rb[32]` — maps **LCID ↔ SRB/DRB ID**

---

## 3. Layer stack (where RLC sits)

```
Control plane (SRB):
  RRC ↔ PDCP ↔ RLC ↔ MAC ↔ PHY

User plane (DRB) — split CU/DU:
  UPF ↔ (N3) ↔ CU-UP: SDAP ↔ PDCP
                    ↕ F1-U GTP-U (PDCP PDU)
              DU:  RLC ↔ MAC ↔ PHY ↔ UE

User plane (DRB) — monolithic:
  UPF ↔ SDAP ↔ PDCP ↔ RLC ↔ MAC ↔ PHY ↔ UE
```

RLC sees **PDCP PDUs** as SDUs (not IP). IP is above SDAP/PDCP.

---

## 4. Core RLC entity API

Each bearer is a **vtable-style** entity (`nr_rlc_entity.h`):

| Callback | Direction | Purpose |
|----------|-----------|---------|
| `recv_pdu()` | UL: MAC → RLC | Process received RLC PDU |
| `generate_pdu()` | DL: MAC ← RLC | Build RLC PDU for MAC TB |
| `recv_sdu()` | DL: PDCP → RLC | Enqueue SDU from upper layer |
| `buffer_status()` | MAC scheduling | Report bytes ready (tx + retx + status) |
| `deliver_sdu()` | UL: RLC → PDCP/F1-U | Deliver reassembled SDU upward |

**AM mode** (`nr_rlc_entity_am.c`): SN, window, segmentation/reassembly, status PDUs, poll/retransmit, `t_reassembly`, `t_status_prohibit`, etc. (38.322).

**Bearer creation:** `nr_rlc_add_srb()` / `nr_rlc_add_drb()` parse `NR_RLC_BearerConfig` from RRC/F1 and call `new_nr_rlc_entity_am()` or `new_nr_rlc_entity_um()`.

---

## 5. Downlink path (PDCP → RLC → MAC → PHY)

### 5.1 PDCP → RLC (SDU injection)

**Monolithic / UE / DU (local PDCP):**

```
nr_rlc_data_req() → rb->recv_sdu(rb, sdu, size, mui)
```

PDCP calls this via **`enqueue_rlc_data_req()`** → dedicated **`rlc_data_req_thread`** (async queue in `nr_pdcp_oai_api.c`, avoids lock contention with MAC).

**Split CU-UP → DU (F1-U):** PDCP on CU-UP does **not** call DU RLC directly.

```c
// nr_pdcp_oai_api.c — deliver_pdu_drb_gnb()
if (NODE_IS_CU(node_type)) {
  gtpv1uSendDirectWithNRUSeqNum(CUuniqInstance, ue_id, rb_id, buf, size);
} else {
  enqueue_rlc_data_req(&ctxt, 0, rb_id, sdu_id, 0, size, memblock);
}
```

On **DU**, F1-U receive callback **`DURecvCb()`** (`mac_rrc_dl_handler.c`) forwards into RLC:

```c
nr_rlc_data_req(ctxt_pP, srb_flagP, rb_idP, muiP, sdu_buffer_sizeP, sdu);
```

On split DU, the "SDU" entering RLC is actually a **PDCP PDU** tunneled over F1-U.

### 5.2 MAC polls RLC buffer (scheduling)

Before DL scheduling (`gNB_scheduler_dlsch.c` → `update_dlsch_buffer()`):

```
nr_mac_rlc_status_ind(UE->rnti, frame, n, ch, ret)
  → per-LCID bytes_in_buffer = tx_size + retx_size + status_size
```

MAC uses this to decide PDSCH TB size and which LCIDs to serve.

### 5.3 MAC builds DL MAC SDU (RLC PDU)

When PDSCH is scheduled (`gNB_scheduler_dlsch.c`):

```c
int num = nr_mac_rlc_multi_data_req(module_id, rnti, true, lcid,
                                    bufEnd - buf, (char *)buf, pdu_siz, ...);
// MAC subheader: LCID + length, then RLC PDU bytes
header->LCID = lcid;
header->L = htons(pdu_siz[j]);
```

`generate_pdu()` builds one or more RLC PDUs that fit the TB.

**UE DL** is symmetric: `nr_ue_process_mac_pdu()` in `nr_ue_procedures.c` parses MAC subheaders → `nr_mac_rlc_data_ind()`.

---

## 6. Uplink path (PHY → MAC → RLC → PDCP / F1-U)

### 6.1 MAC → RLC (UL MAC SDU demux)

**gNB DU** — after PUSCH decode and MAC PDU parse (`gNB_scheduler_ulsch.c`):

```c
nr_mac_rlc_data_ind(module_idP, UE->rnti, true, data_ind, num_data_ind);
```

**UE** — same pattern (`nr_ue_procedures.c`):

```c
nr_mac_rlc_data_ind(mac->ue_id, mac->ue_id, false, data_ind, num_data_ind);
```

`nr_mac_rlc_data_ind()` dispatches each LCID to **`entity->recv_pdu()`** (AM reassembly, UM reorder, etc.).

### 6.2 RLC → upper layer (`deliver_sdu` callback)

When a complete SDU is ready, AM/UM calls **`deliver_sdu()`** registered at bearer setup (`nr_rlc_oai_api.c`):

```c
static void deliver_sdu(void *_ue, nr_rlc_entity_t *entity, char *buf, int size)
{
  if (is_gnb && rlc_split) {
    if (is_srb)
      /* F1AP_UL_RRC_MESSAGE to CU-CP */
    else
      gtpv1uSendDirect(DUuniqInstance, ue->ue_id, rb_id, buf, size, ...);  /* F1-U UL */
    return;
  }
  /* UE or monolithic gNB: */
  nr_pdcp_data_ind(&ctx, is_srb, rb_id, size, memblock);
}
```

| Node | SRB UL | DRB UL |
|------|--------|--------|
| **UE** | `nr_pdcp_data_ind` → PDCP → RRC | `nr_pdcp_data_ind` → SDAP → TUN |
| **Monolithic gNB** | PDCP/RRC | PDCP → SDAP → GTP-U N3 |
| **Split DU** | F1AP UL RRC to CU-CP | **F1-U GTP-U** to CU-UP (no local PDCP) |
| **Split CU-UP** | (no RLC) | F1-U RX → `cu_f1u_data_req` → PDCP |

### 6.3 UE UL MAC builds RLC PDUs

On PUSCH grant, UE MAC pulls from RLC (mirror of gNB DL) — `nr_ue_scheduler.c`:

```c
uint16_t sdu_length = nr_mac_rlc_data_req(mac->ue_id, mac->ue_id, false, lcid,
                                          bytes_requested, buffer + header_sz);
```

---

## 7. DU vs UE — side-by-side

| Function | gNB DU / monolithic | UE |
|----------|---------------------|-----|
| Init | `nr_rlc_module_init(SPLIT_GNB \| MONO_GNB)` | `nr_rlc_module_init(UE)` |
| DL SDU in (from PDCP) | Split: **F1-U → DURecvCb → nr_rlc_data_req**; Mono: PDCP thread → `nr_rlc_data_req` | PDCP → `nr_rlc_data_req` |
| DL PDU out (to MAC) | `nr_mac_rlc_data_req` / `multi_data_req` | Same (UE scheduler) |
| UL PDU in (from MAC) | `nr_mac_rlc_data_ind` (`gNB_scheduler_ulsch.c`) | `nr_mac_rlc_data_ind` (`nr_ue_procedures.c`) |
| UL SDU out | Split DRB: **F1-U**; SRB: **F1AP**; Mono: **PDCP** | **PDCP** |
| Buffer query | `nr_mac_rlc_status_ind` (`gNB_scheduler_dlsch.c`) | Used in UE UL scheduling |
| SRB0 (CCCH) | TM entity, `deliver_sdu_srb0` → RRC | TM, UL → initial RRC |

---

## 8. Split architecture — full DRB data flow

### DL (Internet → UE)

```
UPF → N3 GTP → CU-UP PDCP (deliver_pdu_drb_gnb)
           → F1-U GTP (PDCP PDU)
           → DU DURecvCb → nr_rlc_data_req → RLC TX buffer
           → MAC nr_mac_rlc_multi_data_req → PDSCH
           → UE nr_mac_rlc_data_ind → PDCP → SDAP → TUN
```

### UL (UE → Internet)

```
UE TUN → SDAP → PDCP → RLC → MAC PUSCH
           → DU nr_mac_rlc_data_ind → RLC reassembly
           → deliver_sdu → gtpv1uSendDirect(DU) F1-U
           → CU-UP cu_f1u_data_req → PDCP → SDAP → N3 GTP → UPF
```

**Important:** On split DU, RLC UL output for DRBs is **raw PDCP PDU over F1-U**, not IP. SDAP/N3 encap happens only on **CU-UP**.

---

## 9. MAC integration details

| MAC concept | RLC interaction |
|-------------|-----------------|
| **LCID** | Index into `lcid2rb[]` → SRB/DRB entity |
| **DL scheduling** | `update_dlsch_buffer()` uses `bytes_in_buffer` per LCID |
| **DL HARQ** | MAC keeps TB; RLC AM handles **RLC-level** retx via status/poll |
| **UL HARQ** | MAC CRC OK → MAC PDU to RLC; CRC fail → RLC never sees PDU |
| **BSR** | MAC schedules UL grants; RLC `generate_pdu` fills granted TB |
| **SRB0 / RA** | `gNB_scheduler_RA.c`: `nr_mac_rlc_data_req` for Msg3/CCCH |

---

## 10. Bearer lifecycle (relation to RRC/F1)

1. **RRC/F1** delivers `NR_CellGroupConfig` with `rlc-BearerToAddModList`.
2. **DU** (`mac_rrc_dl_handler.c`): `nr_rlc_add_drb()` + F1-U tunnel via `drb_gtpu_create(..., DURecvCb)`.
3. **CU-UP** (`cucp_cuup_handler.c`): `e1_bearer_context_setup()` → N3 + F1-U tunnels, PDCP/SDAP entities.
4. **MAC** adds LCID via `nr_mac_add_lcid()` for scheduling.

Release: `nr_rlc_release_entity()`, `newGtpuDeleteOneTunnel()`, `nr_rlc_remove_ue()`.

---

## 11. End-to-end flow diagrams

### DL user plane (split)

```mermaid
flowchart LR
    UPF["UPF N3"]
    CUPDCP["CU-UP PDCP"]
    F1DL["F1-U GTP-U"]
    DURLC["DU RLC"]
    MACDL["DU MAC/PHY"]
    UERLC["UE RLC/PDCP"]

    UPF --> CUPDCP --> F1DL --> DURLC --> MACDL --> UERLC
```

### UL user plane (split)

```mermaid
flowchart LR
    UERLC["UE RLC/PDCP"]
    MACUL["DU MAC/PHY"]
    DURLC["DU RLC"]
    F1UL["F1-U GTP-U"]
    CUPDCP["CU-UP PDCP/SDAP"]
    UPF["UPF N3"]

    UERLC --> MACUL --> DURLC --> F1UL --> CUPDCP --> UPF
```

---

## 12. Debugging tips

```bash
# RLC / MAC interaction on gNB
grep -iE 'RLC|LCID|generate_pdu|deliver_sdu|F1-U|rlc_data_req' /var/log/oai-gnb/du.log

# Enable in gNB config (log_config section):
# rlc_log_level = "debug"
```

**Common issues:**

| Symptom | Likely RLC-related cause |
|---------|--------------------------|
| No DL data, `bytes_in_buffer=0` | F1-U not reaching DU (`DURecvCb` never called) |
| UL works, DL not | CU-UP → F1-U DL path (`deliver_pdu_drb_gnb` on CU) |
| SRB OK, DRB fail | Split mode: DRB bypasses DU PDCP, check GTP TEID |
| MAC "unknown LCID" | RLC bearer not added or LCID mismatch |

---

## 13. Key source file map

| Question | File | Function |
|----------|------|----------|
| MAC UL → RLC | `nr_rlc_oai_api.c` | `nr_mac_rlc_data_ind` |
| MAC DL ← RLC | `nr_rlc_oai_api.c` | `nr_mac_rlc_data_req`, `nr_mac_rlc_multi_data_req` |
| PDCP DL → RLC | `nr_rlc_oai_api.c` | `nr_rlc_data_req` |
| RLC UL → PDCP / F1-U | `nr_rlc_oai_api.c` | `deliver_sdu` |
| F1-U DL → RLC (DU) | `mac_rrc_dl_handler.c` | `DURecvCb` |
| PDCP DL → F1-U (CU) | `nr_pdcp_oai_api.c` | `deliver_pdu_drb_gnb` |
| PDCP → RLC async queue | `nr_pdcp_oai_api.c` | `enqueue_rlc_data_req`, `rlc_data_req_thread` |
| gNB DL scheduling | `gNB_scheduler_dlsch.c` | `update_dlsch_buffer`, `nr_mac_rlc_multi_data_req` |
| gNB UL demux | `gNB_scheduler_ulsch.c` | → `nr_mac_rlc_data_ind` |
| UE DL demux | `nr_ue_procedures.c` | `nr_ue_process_mac_pdu` |
| UE UL build | `nr_ue_scheduler.c` | `nr_mac_rlc_data_req` |
| AM logic | `nr_rlc_entity_am.c` | SN, ARQ, segmentation |
| Bearer setup (CU-UP) | `cucp_cuup_handler.c` | `e1_bearer_context_setup` |
| Bearer setup (DU) | `mac_rrc_dl_handler.c` | `drb_gtpu_create`, `nr_rlc_add_drb` |

---

## 14. Related docs

| Document | Topic |
|----------|-------|
| `analysis_5gnr_user_plane_path.md` | Full UL/DL packet transform (UE → UPF) |
| `analysis_5gnr_ue_attach_messages.md` | Attach / bearer setup messages |
| `analysis_5gnr_call_dropt.md` | Call drop debug |
| `docs/analysis/DU_CU_IO_Control_APIs_Internal_External_Data_Paths.md` | F1-U / N3 API reference (in repo) |
| `docs/ue_to_internet_data_path_analysis.md` | Sim data path with source refs (in repo) |

---

## Summary

- **RLC** is the **MAC–PDCP boundary** on DU and UE: segments/reassembles, AM reliability, maps **LCID ↔ bearer**.
- **DU** in split mode holds **RLC + MAC + PHY** only; UL DRBs exit via **F1-U**, DL DRBs enter via **`DURecvCb`**.
- **UE** runs full **RLC ↔ PDCP** locally; UL/DL symmetric with gNB MAC APIs (`nr_mac_rlc_*`).
- **CU-UP** has **no RLC**; it terminates F1-U and runs PDCP/SDAP/N3.
- **MAC** drives timing: it **pulls** DL RLC PDUs and **pushes** UL RLC PDUs; RLC does not talk to PHY directly.

---

*Last updated: 2026-06-15 — open5g-ran-core / OAI v26.w14*
