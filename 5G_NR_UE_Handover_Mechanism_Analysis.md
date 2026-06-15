# 5G NR UE Handover Mechanism — Analysis (OAI + Open5GS)

**Stack:** OAI gNB v26.w14 + Open5GS AMF/SMF/UPF  
**Project root:** `/home/oran/latuan/build/original/open5g-ran-core`  
**Specs:** TS 38.300 (mobility), TS 38.331 (RRC), TS 38.413 (NGAP), TS 38.473 (F1AP), TS 38.423 (XnAP), TS 23.502 (5GC procedures)

**OAI reference:** `sources/openairinterface5g-v26.w14/doc/handover-tutorial.md`

---

## 1. What handover is

Handover moves a **connected UE** from a **source cell/gNB** to a **target cell/gNB** while preserving the PDU session (user plane) and RRC connection (with reconfiguration).

| Scenario | Interfaces involved | Typical use |
|----------|---------------------|-------------|
| **F1 HO** (intra-CU) | CU-CP ↔ source DU, CU-CP ↔ target DU (F1AP) | Same gNB, different DU/cell |
| **N2 HO** (inter-gNB) | Source gNB ↔ AMF ↔ target gNB (NGAP) | Different gNBs, same 5GC |
| **Xn HO** (inter-gNB direct) | Source gNB ↔ target gNB (XnAP) | Lower latency, no AMF in prep phase |
| **Path Switch** | Target gNB → AMF (after Xn HO) | Update UPF N3 anchor to new gNB |

In this stack, **F1 HO** and **N2 HO** are implemented in OAI CU-CP RRC. **Xn HO runtime is not implemented** (only XnAP encode/decode library for Xn Setup exists).

---

## 2. Handover types in this codebase

```mermaid
flowchart TD
    subgraph trigger [Trigger]
        A3[A3 Measurement Report]
        Telnet[Manual telnet trigger]
    end

    subgraph decision [CU-CP RRC decision]
        TargetKnown{Target cell on F1?}
    end

    subgraph f1 [F1 HO - intra-CU]
        F1Prep[HandoverPreparationInformation]
        F1Setup[UE Context Setup on target DU]
        F1Reconf[RRCReconfiguration to UE]
        F1Rel[Release source DU context]
    end

    subgraph n2 [N2 HO - inter-gNB]
        N2Req[NGAP Handover Required]
        AMF[Open5GS AMF + SMF]
        N2Alloc[NGAP Handover Request to target]
        N2Ack[Handover Request Ack + HO Command]
        N2Exec[Source sends RRCReconfiguration]
        N2Notify[Handover Notify]
    end

    A3 --> TargetKnown
    Telnet --> TargetKnown
    TargetKnown -->|Yes| f1
    TargetKnown -->|No, neighbour in config| n2
```

**Decision logic** (`rrc_gNB.c` — `process_Event_Based_Measurement_Report`, Event A3):

- If neighbour PCI maps to a cell **connected over F1** → **`nr_rrc_trigger_f1_ho()`**
- If neighbour is in static config but **no F1 connection** → **`nr_rrc_trigger_n2_ho()`**
- Otherwise → log warning, no HO

---

## 3. F1 handover (intra-CU, multi-DU)

### 3.1 Architecture

One **CU-CP** controls multiple **DUs**. UE moves from DU0 (PCI0) to DU1 (PCI1). **No AMF involvement** for preparation; user plane tunnels are re-pointed within the same CU-UP.

```
UE ──Uu── DU0 (source)          UE ──Uu── DU1 (target)
              │                              │
              └──── F1 ──── CU-CP ──── F1 ───┘
                              │
                           CU-UP (E1)
                              │
                            UPF
```

### 3.2 Message flow

```mermaid
sequenceDiagram
    participant UE
    participant SrcDU as Source DU
    participant CU as CU-CP RRC
    participant TgtDU as Target DU
    participant CUUP as CU-UP

    Note over CU: A3 or telnet trigger
    CU->>CU: do_NR_HandoverPreparationInformation()
    CU->>TgtDU: F1AP UE Context Setup (HO prep info)
    TgtDU->>CU: UE Context Setup Response (new RNTI, CellGroupConfig)
    CU->>CU: Encode RRCReconfiguration (PDCP re-establish SRB2/DRB)
    CU->>SrcDU: F1AP UE Context Modification (stop TX + RRC container)
    SrcDU->>UE: RRCReconfiguration (reconfigurationWithSync)
    UE->>TgtDU: RA on target cell
    UE->>TgtDU: RRCReconfigurationComplete
    TgtDU->>CU: UL RRC (Reconfig Complete)
    CU->>CU: Apply target context (RNTI, DU assoc)
    CU->>SrcDU: F1AP UE Context Release Command
    CU->>CUUP: E1 bearer mod (new F1-U TEIDs)
```

### 3.3 Key implementation

| Step | Function / file |
|------|-----------------|
| Trigger | `nr_rrc_trigger_f1_ho()` — `rrc_gNB_mobility.c` |
| HO prep ASN.1 | `do_NR_HandoverPreparationInformation()` — `asn1_msg.c` |
| Target DU setup | `rrc_f1_ue_context_setup_for_target_du()` — `rrc_gNB_du.c` |
| Send RRC to UE | `rrc_gNB_trigger_reconfiguration_for_handover()` |
| Ack callback | `nr_rrc_f1_ho_acknowledge()` — PDCP re-establish SRB2 |
| Success callback | `nr_rrc_f1_ho_complete()` — release source DU |
| HO complete | `handle_rrcReconfigurationComplete()` → `ho_success()` → `nr_rrc_finalize_ho()` |
| Manual trigger | `nr_HO_F1_trigger_telnet()` — telnet `ci trigger_f1_ho [cu-ue-id]` |

### 3.4 Context saved for failure rollback

Source context (`nr_ho_source_cu_t`) stores:

- Old RNTI, DU UE ID, CellGroupConfig, GTP-U tunnel config
- On HO failure (UE re-establishes on source): `ho_cancel()` releases target DU, rolls back tunnels

---

## 4. N2 handover (inter-gNB via AMF)

### 4.1 Architecture

Two independent gNBs (each may be monolithic or CU+DU). AMF orchestrates UE context relocation and SMF updates PDU session anchors.

```
Source gNB ──N2── AMF ──N2── Target gNB
                  │
                 SMF ── N4 ── UPF (N3 path update)
```

### 4.2 Preparation phase (source → AMF → target)

```mermaid
sequenceDiagram
    participant UE
    participant Src as Source gNB CU-CP
    participant AMF as Open5GS AMF
    participant SMF as Open5GS SMF
    participant Tgt as Target gNB CU-CP
    participant TgtDU as Target DU

    Src->>Src: HandoverPreparationInformation
    Src->>AMF: NGAP Handover Required
    AMF->>SMF: Nsmf_PDUSession_UpdateSMContext (HO)
    AMF->>Tgt: NGAP Handover Request
    Tgt->>Tgt: Create UE ctx, derive KgNB*, setup PDU sessions
    Tgt->>TgtDU: F1 UE Context Setup
    Tgt->>Tgt: Encode HandoverCommand (RRCReconfiguration + masterKeyUpdate)
    Tgt->>AMF: NGAP Handover Request Acknowledge
    AMF->>Src: NGAP Handover Command
    Src->>UE: RRCReconfiguration (via source DU, stop TX first)
```

### 4.3 Execution phase

```mermaid
sequenceDiagram
    participant UE
    participant SrcDU as Source DU
    participant Src as Source CU-CP
    participant TgtDU as Target DU
    participant Tgt as Target CU-CP
    participant AMF as AMF

    UE->>TgtDU: Random Access on target
    UE->>TgtDU: RRCReconfigurationComplete
    Tgt->>AMF: NGAP Handover Notify
    AMF->>AMF: Switch serving gNB, update location
    Note over Src: Source releases UE after timer / AMF indication
    Src->>Src: UL RAN Status Transfer (PDCP SN) optional
    AMF->>Tgt: DL RAN Status Transfer
```

### 4.4 Key OAI source functions

| Role | Function | File |
|------|----------|------|
| Source: start HO | `nr_rrc_trigger_n2_ho()` | `rrc_gNB_mobility.c` |
| Source: NGAP send | `rrc_gNB_send_NGAP_HANDOVER_REQUIRED()` | `rrc_gNB_NGAP.c` |
| Target: NGAP receive | `rrc_gNB_process_Handover_Request()` | `rrc_gNB_NGAP.c` |
| Target: security | Derive KgNB* from NH + target PCI/ARFCN (TS 33.501) | same |
| Target: HO Command | `rrc_gNB_encode_HandoverCommand()` — `masterKeyUpdate`, PDCP re-establish | `rrc_gNB_mobility.c` |
| Target: ack to AMF | `nr_rrc_n2_ho_acknowledge()` → `rrc_gNB_send_NGAP_HANDOVER_REQUEST_ACKNOWLEDGE()` | mobility + NGAP |
| Source: HO Command | `rrc_gNB_process_HandoverCommand()` → extract RRCReconfiguration | `rrc_gNB_NGAP.c` |
| Target: complete | `nr_rrc_n2_ho_complete()` → `rrc_gNB_send_NGAP_HANDOVER_NOTIFY()` | mobility + NGAP |
| PDCP status (source) | `rrc_gNB_send_NGAP_ul_ran_status_transfer()` | `rrc_gNB_NGAP.c` |
| PDCP status (target) | `rrc_gNB_process_NGAP_DL_RAN_STATUS_TRANSFER()` → E1 notify CU-UP | `rrc_gNB.c` |
| Manual trigger | `nr_HO_N2_trigger_telnet()` — `ci trigger_n2_ho <pci>,<cu-ue-id>` | `rrc_gNB_mobility.c` |

### 4.5 NGAP messages (N2)

| Message | Direction | Purpose |
|---------|-----------|---------|
| Handover Required | Source gNB → AMF | Target gNB ID, cause, PDU session list, Source-to-Target transparent container |
| Handover Request | AMF → Target gNB | Security context, UE caps, PDU sessions to setup, HO prep info |
| Handover Request Ack | Target gNB → AMF | Target-to-Source transparent container (Handover Command) |
| Handover Command | AMF → Source gNB | RRC container for UE |
| UL/DL RAN Status Transfer | Source ↔ AMF ↔ Target | PDCP SN status for lossless HO |
| Handover Notify | Target gNB → AMF | HO succeeded; update UE location |
| Handover Cancel / Failure | Either direction | Abort or reject HO |

### 4.6 Open5GS AMF handling

**Files:** `src/amf/ngap-handler.c`, `ngap-sm.c`, `nsmf-handler.c`

| NGAP procedure | Handler |
|----------------|---------|
| Handover Required | `ngap_handle_handover_required()` — selects target gNB, calls SMF |
| Handover Request Ack | `ngap_handle_handover_request_ack()` — forwards HO Command to source |
| Handover Failure | `ngap_handle_handover_failure()` — preparation failure to source |
| Handover Notify | `ngap_handle_handover_notification()` — relocate UE context, SMF path update |
| Path Switch Request | `ngap_handle_path_switch_request()` — for Xn-based HO (AMF updates UPF) |

Open5GS includes integration tests: `tests/handover/5gc-n2-test.c`.

---

## 5. Measurement-based handover trigger

### 5.1 Configuration

Neighbour relations are configured at the CU in **`neighbour-config.conf`** (included via `@include` in gNB CU config):

- Outer key: serving `nr_cellid`
- Inner list: neighbour `physicalCellId`, target `gNB_ID`, `nrcell_id`, offsets

Parsed in `openair2/GNB_APP/gnb_config.c` → `parse_neighbour_cells_list()`.

Measurement configuration (A2/A3 events, meas objects) is in CU RRC → sent to UE in RRCReconfiguration.

### 5.2 A3 event processing

When UE sends **MeasurementReport** (Event A3 — neighbour better than serving):

1. Extract serving/neighbour RSRP from report
2. Look up neighbour by PCI in config
3. Compare RSRP margin vs `a3-Offset` + hysteresis
4. Choose **F1 HO** if target cell registered on F1, else **N2 HO**

**COTS UE:** Measurement reporting works (Quectel, iPhone, Samsung verified per OAI doc).  
**OAI nr-uesoftmodem:** Measurement reporting for mobility is **incomplete** — use telnet trigger for lab.

---

## 6. UE-side handover behavior

### 6.1 RRCReconfiguration with sync

**File:** `openair2/RRC/NR_UE/rrc_UE.c` — `nr_rrc_process_reconfigurationWithSync()`

On receiving `reconfigurationWithSync` in RRCReconfiguration:

1. Update target PCI, ARFCN_SSB from `spCellConfigCommon`
2. Apply new RNTI (`newUE-Identity`)
3. Start **T304** timer; stop T310
4. Reset MAC entity (at MAC layer)
5. Clear neighbour meas objects
6. Perform RA on target cell (unless phy-test mode)

### 6.2 T304 expiry

**File:** `rrc_timers_and_constants.c` — on T304 expiry for MCG: initiate **RRC re-establishment** (handover failure).

### 6.3 Handover failure at gNB

If UE re-establishes on **source cell** during ongoing HO:

- `rrc_gNB.c` — reestablishment handler detects `ho_reestab_on_source`
- Calls `ho_cancel()`, rolls back GTP-U tunnels, restores old CellGroupConfig
- Logs: `handover failed, rollback to original cell`

Re-establishment cause `handoverFailure` is recognized in gNB RRC.

---

## 7. Security during handover

| Item | Behavior (OAI) |
|------|----------------|
| Source (N2 prep) | Includes AS security caps, NH, NCC in HandoverPreparationInformation |
| Target (N2) | Derives **KgNB\*** from NH + target PCI/SSB-ARFCN; enables ciphering with **old** keys until UE processes `masterKeyUpdate` |
| HO Command | Includes `masterKeyUpdate` + `nextHopChainingCount`; PDCP re-establish for SRB2/DRBs |
| F1 HO | PDCP re-establish SRB2 in `nr_rrc_f1_ho_acknowledge()`; keys unchanged (same CU) |

Reference: TS 33.501 key derivation; comments in `rrc_gNB_process_Handover_Request()` and `rrc_gNB_encode_HandoverCommand()`.

---

## 8. User plane during handover

### 8.1 F1 HO

- CU-CP updates DRB F1-U tunnels via E1 bearer modification after target DU setup
- Source DU tunnels saved in `ho_context->source->old_du_tunnel_config` for rollback
- UPF **N3 anchor unchanged** (same gNB NGU)

### 8.2 N2 HO

- SMF receives HO indication from AMF (`nsmf-handler.c`)
- UPF N3 TEID/IP updated to **target gNB** after Handover Notify
- **PDCP status transfer** (optional, lossless HO):
  - Source → AMF: UL RAN Status Transfer
  - AMF → Target: DL RAN Status Transfer
  - Target CU-CP → CU-UP: `e1_notify_pdcp_status()`

### 8.3 E1 split CU-UP

Functions in `rrc_gNB.c`:

- `e1_request_pdcp_status()` — inter-CU HO prep
- `e1_notify_pdcp_status()` — apply SN status at target CU-UP

---

## 9. Xn handover and Path Switch — status

| Feature | OAI v26.w14 | Open5GS |
|---------|-------------|---------|
| XnAP HO procedures (runtime) | **Not implemented** | N/A (AMF handles N2 path) |
| XnAP library (Xn Setup encode/decode) | `openair2/XNAP/lib/` | — |
| NGAP Path Switch Request (gNB originator) | **Not implemented** (would follow Xn HO) | `ngap_handle_path_switch_request()` **implemented** |
| NGAP Path Switch Ack handler (gNB) | **TODO stub** in `ngap_gNB_handlers.c` | Sends Ack |

Xn HO would skip AMF during preparation; after UE completes HO, target sends **Path Switch Request** to AMF to update core bindings. This path is **not available in OAI** today.

---

## 10. Implementation status summary

| Component | F1 HO | N2 HO | Xn HO |
|-----------|-------|-------|-------|
| CU-CP RRC mobility | **Done** | **Done** | — |
| F1AP UE Context Setup/Mod/Release for HO | **Done** | **Done** | — |
| NGAP encode/decode (HO messages) | N/A | **Done** | — |
| NGAP Path Switch | N/A | Stub | Stub |
| Measurement A3 → auto HO | **Done** (COTS UE) | **Done** (with neighbour config) | — |
| OAI UE auto HO | **Limited** | **Limited** | — |
| Telnet manual HO | **Done** | **Done** | — |
| PDCP status transfer (N2) | N/A | **Done** | — |
| HO failure rollback | **Done** | Partial (cancel via NGAP) | — |
| Open5GS AMF HO | N/A | **Done** | Path Switch **Done** |
| Official tutorial / CI configs | **Done** | **Done** | — |

---

## 11. Message tables

### 11.1 RRC (air interface)

| Message | Direction | Content (HO-related) |
|---------|-----------|----------------------|
| MeasurementReport | UE → gNB | Event A3, neighbour PCI/RSRP |
| RRCReconfiguration | gNB → UE | `reconfigurationWithSync` (new RNTI, t304, spCellConfigCommon), `masterKeyUpdate` (N2), radioBearerConfig |
| RRCReconfigurationComplete | UE → gNB | Confirms HO execution |
| RRCReestablishmentRequest | UE → gNB | After T304 expiry or HO failure |

### 11.2 F1AP (CU-CP ↔ DU)

| Message | HO role |
|---------|---------|
| UE Context Setup Request | Target DU: carry HO preparation info |
| UE Context Setup Response | New DU UE ID, C-RNTI, CellGroupConfig |
| UE Context Modification Request | Stop DL TX + embed RRCReconfiguration |
| UE Context Release Command | Release source (or failed target) DU |

### 11.3 NGAP (N2 HO)

| IE in Handover Required | Example |
|-------------------------|---------|
| Target ID | Global gNB ID of neighbour |
| Cause | `radioNetwork: handoverDesirableForRadioReasons` |
| SourceToTarget-TransparentContainer | HandoverPreparationInformation (UE caps, meas config, AS context) |
| PDUSessionResourceListHORqd | Active PDU session IDs |

---

## 12. Lab setup (quick reference)

### 12.1 F1 HO (1 CU + 2 DUs, RFsim)

Build with telnet:

```bash
./build_oai --ninja --nrUE --gNB --build-lib telnetsrv
```

Configs: `gnb-cu.sa.f1.conf`, `gnb-du.sa.band78.106prb.rfsim.pci0.conf`, `gnb-du.sa.band78.106prb.rfsim.pci1.conf`

Trigger:

```bash
echo ci trigger_f1_ho | nc 127.0.0.1 9090
```

**Note:** UE must act as RFsim **server**; DUs are clients. Start order: DU0 → UE → DU1.

### 12.2 N2 HO (2 gNBs + 5GC)

Trigger from source gNB:

```bash
echo ci trigger_n2_ho 1,1 | nc 127.0.0.1 9090
# args: <target PCI>, <CU UE ID>
```

Include neighbour config: `ci-scripts/conf_files/neighbour-config.conf`

For same-host dual gNB: assign distinct N2/NGU IP on second gNB.

### 12.3 COTS UE auto HO

- Configure `neighbour-config.conf` at CU
- Use synchronized radios (GPS/Octoclock for USRP)
- Attenuators or physical separation for A3 trigger
- Verified phones: Quectel, iPhone, Samsung S23 (per OAI doc)

---

## 13. Debug checklist

```bash
# CU-CP / gNB logs
grep -iE 'Handover|HO LOG|trigger.*ho|ReconfigurationComplete|A3|Measurement Report' /var/log/oai-gnb/*.log

# Open5GS AMF
journalctl -u open5gs-amfd | grep -iE 'Handover|PathSwitch|RANStatus'

# UE RRC
grep -iE 'reconfigurationWithSync|T304|handover|Reestablishment' /var/log/oai-nr-ue/*.log 2>/dev/null

# Verify neighbour config loaded
grep -i neighbour /var/log/oai-gnb/cucp.log
```

| Symptom | Likely cause |
|---------|--------------|
| HO rejected (telnet) | Multiple UEs connected — specify `cu-ue-id`; or only one DU |
| A3 logged but no HO | Neighbour PCI not in config; or RSRP margin below offset+hyst |
| N2 HO fails at target | PLMN mismatch; cell ID not found; PDU session setup failure |
| UE stays on source after reconf | T304 expiry; target SSB not visible; RFsim server/client roles wrong |
| Data loss after N2 HO | PDCP status transfer not completed; check UL/DL RAN Status Transfer logs |
| HO then immediate drop | SMF/UPF path not updated — check AMF Handover Notify handling |

Check periodic **`nrRRC_stats.log`** in CU working directory for UE IDs and serving cells.

---

## 14. Key source file map

| Layer | Path |
|-------|------|
| Mobility core | `openair2/RRC/NR/rrc_gNB_mobility.c`, `.h` |
| A3 measurement HO trigger | `openair2/RRC/NR/rrc_gNB.c` |
| NGAP HO procedures | `openair2/RRC/NR/rrc_gNB_NGAP.c` |
| NGAP codec | `openair3/NGAP/ngap_gNB_mobility_management.c` |
| NGAP handlers | `openair3/NGAP/ngap_gNB_handlers.c` |
| F1 DU HO setup | `openair2/RRC/NR/rrc_gNB_du.c` |
| HO ASN.1 messages | `openair2/RRC/NR/MESSAGES/asn1_msg.c` |
| Neighbour config parse | `openair2/GNB_APP/gnb_config.c` |
| UE reconfigurationWithSync | `openair2/RRC/NR_UE/rrc_UE.c` |
| UE T304 / re-establish | `openair2/RRC/NR_UE/rrc_timers_and_constants.c` |
| E1 PDCP status | `openair2/RRC/NR/rrc_gNB.c` |
| XnAP lib (setup only) | `openair2/XNAP/lib/` |
| Open5GS AMF HO | `sources/open5gs-v2.7.6/src/amf/ngap-handler.c` |
| Open5GS HO test | `sources/open5gs-v2.7.6/tests/handover/5gc-n2-test.c` |
| Tutorial | `sources/openairinterface5g-v26.w14/doc/handover-tutorial.md` |

---

## 15. Comparison with related procedures

| Procedure | UE state | Core involvement | Air interface |
|-----------|----------|------------------|---------------|
| **Handover** | RRC_CONNECTED | N2 HO: AMF+SMF; F1 HO: none | RRCReconfiguration with sync |
| **Paging** | RRC_IDLE/INACTIVE | AMF | PCCH (see paging analysis doc) |
| **RRC Re-establishment** | After RL failure / T304 | None (unless triggers release) | RRCReestablishment |
| **Registration / attach** | IDLE → CONNECTED | Full 5GC | RRCSetup / Registration |

---

## 16. Summary

**F1 handover** moves a UE between DUs under one CU-CP. Preparation, RRC reconfiguration, source release, and F1-U tunnel update are **implemented and testable** (telnet or A3 with COTS UE).

**N2 handover** moves a UE between gNBs via **Open5GS AMF**: Handover Required → Request → Ack → Command → execution → Notify, with SMF/UPF path update and optional PDCP status transfer. **Implemented end-to-end** in OAI + Open5GS.

**Xn handover** and **NGAP Path Switch** from gNB are **not implemented** in OAI (Open5GS AMF supports Path Switch for external gNBs).

**OAI nr-uesoftmodem** lacks full measurement-driven HO; use **telnet** (`trigger_f1_ho` / `trigger_n2_ho`) or **COTS UE** for automatic A3-based HO.

See **§18** for a phased implementation design to complete Xn HO, Path Switch, and OAI-UE measurement-driven mobility.

---

## 17. Related docs (`~/latuan`)

| Document | Topic |
|----------|-------|
| `analysis_5gnr_ue_attach_messages.md` | Initial registration before mobility |
| `analysis_5gnr_user_plane_path.md` | F1-U / N3 bearer paths updated during HO |
| `analysis_5gnr_rlc_du_ue.md` | RLC/PDCP re-establishment during HO |
| `analysis_5gnr_paging_mechanism.md` | Idle-mode reachability (not HO) |
| `analysis_5gnr_call_dropt.md` | RLF / release vs mobility failure |

---

## 18. HO Mechanism — Implementation Design

This section proposes a **phased design** to implement and harden handover in `open5g-ran-core`, reusing existing F1/N2 code in `rrc_gNB_mobility.c` and extending where gaps remain.

### 18.1 Design goals

| Goal | Rationale |
|------|-----------|
| **Unified mobility decision** | Single entry point for A3/telnet/OAM triggers → F1, N2, or Xn |
| **Reuse existing HO context** | Extend `nr_handover_context_t` rather than parallel state machines |
| **Split-CU compatible** | F1/E1 paths must work in CU-CP + CU-UP + multi-DU deploy |
| **Open5GS interop** | N2 HO + Path Switch must match Open5GS AMF/SMF behaviour already in tree |
| **Testability** | Telnet triggers retained; add CI cases mirroring `5gc-n2-test.c` |

**Non-goals (initial phases):** Inter-RAT HO (LTE↔NR), conditional HO (CHO), DAPS HO, NTN-specific mobility.

### 18.2 Current baseline vs target

| Capability | Baseline (v26.w14) | Target |
|--------------|-------------------|--------|
| F1 HO (intra-CU) | Working (telnet + A3 + COTS) | Harden rollback, multi-UE, E1 split |
| N2 HO (inter-gNB) | Working with Open5GS | Same + automated CI in p5g-ran |
| Xn HO (inter-gNB direct) | ASN.1 only (`XNAP/`) | Full source/target procedures |
| NGAP Path Switch | Ack/Failure handlers = TODO | Encode Request + handle Ack/Failure |
| OAI UE A3 auto-HO | Partial (`rrc_ue_generate_measurementReport`) | End-to-end with gNB A3 |
| HO type selection | Implicit in `rrc_gNB.c` A3 handler | Explicit policy (config + neighbour type) |

### 18.3 Target architecture

```mermaid
flowchart TB
    subgraph triggers [Triggers]
        MR[MeasurementReport A3]
        TN[Telnet / OAM]
        OAM[E2 / future policy]
    end

    subgraph mm [Mobility Manager - NEW layer]
        POL[HO policy: F1 / N2 / Xn]
        SM[HO state machine]
        SEL[Target cell selector]
    end

    subgraph exec [Existing executors]
        F1[nr_rrc_trigger_f1_ho]
        N2[nr_rrc_trigger_n2_ho]
        XN[nr_rrc_trigger_xn_ho - NEW]
    end

    subgraph ifaces [Interfaces]
        F1AP[F1AP]
        NGAP[NGAP]
        XNAP[XnAP - NEW task]
    end

    MR --> POL
    TN --> POL
    OAM --> POL
    POL --> SEL --> SM
    SM --> F1 --> F1AP
    SM --> N2 --> NGAP
    SM --> XN --> XNAP
    XN --> PS[NGAP Path Switch - NEW]
    PS --> NGAP
```

**Design choice:** Add a thin **Mobility Manager** module that wraps existing `nr_rrc_trigger_*` functions. Do **not** duplicate F1 UE Context Setup or HandoverPreparationInformation logic.

**Suggested new files:**

| File | Role |
|------|------|
| `openair2/RRC/NR/rrc_gNB_mobility_mgr.c` | Policy, state machine, target selection |
| `openair2/RRC/NR/rrc_gNB_mobility_mgr.h` | Public API for triggers and callbacks |
| `openair2/XNAP/xnap_gNB.c` | XnAP SCTP task (mirror `NGAP/` pattern) |
| `openair2/XNAP/xnap_gNB_mobility.c` | HO Request/Ack/Command encode-decode |
| `openair3/NGAP/ngap_gNB_path_switch.c` | Path Switch Request encode + Ack/Failure handlers |

### 18.4 HO state machine (CU-CP)

Extend `gNB_RRC_UE_t::ho_context` usage with explicit states:

```mermaid
stateDiagram-v2
    [*] --> Idle: UE connected
    Idle --> Preparing: HO trigger accepted
    Preparing --> Executing: HO Ack / Command sent to UE
    Executing --> Completed: RRCReconfigurationComplete
    Executing --> Failed: T304 / reestab on source
    Preparing --> Cancelled: HO Cancel / prep failure
    Completed --> Idle: nr_rrc_finalize_ho()
    Failed --> Idle: rollback + finalize
    Cancelled --> Idle: source release / NGAP cancel
```

| State | Source CU actions | Target CU actions |
|-------|-------------------|-------------------|
| **Preparing** | Save source ctx; F1 setup or NGAP/Xn prep | UE ctx create; F1 setup; build HO Command |
| **Executing** | Stop TX; send RRCReconfiguration | Wait for RA + ReconfigComplete |
| **Completed** | Release source DU; UL RAN Status (N2/Xn) | Handover Notify or Path Switch |
| **Failed** | `ho_cancel()`; restore tunnels/CGC | Release target DU |

**Implementation note:** Map states to existing callbacks in `nr_ho_target_cu_t` (`ho_req_ack`, `ho_success`, `ho_failure`) and add `ho_type` enum:

```c
typedef enum {
  HO_TYPE_NONE,
  HO_TYPE_F1,   /* intra-CU */
  HO_TYPE_N2,   /* via AMF */
  HO_TYPE_XN,   /* direct gNB-gNB */
} nr_ho_type_t;
```

Store in `nr_handover_context_t` for logging, rollback, and test assertions.

### 18.5 Phase 1 — Harden F1 / N2 HO (low risk)

**Scope:** Production readiness for already-working paths in split deploy (`p5g-ran` CU-CP + DUs + Open5GS).

| # | Task | Files | Acceptance |
|---|------|-------|------------|
| 1.1 | Guard concurrent HO + reconfiguration | `rrc_gNB_mobility.c` (partially done) | Second HO rejected with clear log |
| 1.2 | Multi-UE telnet HO | `nr_HO_F1_trigger_telnet`, `nr_HO_N2_trigger_telnet` | Mandatory `cu-ue-id` when >1 UE |
| 1.3 | E1 bearer mod after F1 HO | `rrc_gNB.c` post-HO hooks | DL/UL traffic continues on target DU |
| 1.4 | PDCP status on N2 HO | `rrc_gNB_send_NGAP_ul_ran_status_transfer`, `e1_notify_pdcp_status` | No DL loss in iperf after N2 HO |
| 1.5 | Neighbour config validation at CU boot | `gnb_config.c` | Fail fast on duplicate PCI / missing nrcell_id |
| 1.6 | Deploy template | `private5g-aioran` or install conf | `@include neighbour-config` in CU template |
| 1.7 | CI / lab script | `tests/` or `deploy.sh` hook | F1 + N2 HO pass with Open5GS |

**F1 HO decision rule (unchanged):**

```
IF target_cell = get_cell_by_cell_id(neighbour.nrcell_id) AND F1 assoc up
  → nr_rrc_trigger_f1_ho()
```

### 18.6 Phase 2 — Xn handover (main new feature)

Xn HO avoids AMF during preparation (lower latency). AMF is involved **after** UE completes HO via **Path Switch Request** (§18.7).

#### 18.6.1 Xn interface setup

Mirror NGAP task structure:

1. **SCTP client/server** between gNB pairs (`XNAP_PORT`, config per neighbour gNB)
2. **Xn Setup** — reuse `openair2/XNAP/lib/xnap_gNB_interface_management.c` (`encode_xn_setup_request/response`)
3. Store neighbour Xn association in CU-CP: `xn_neighbour_t { gnb_id, assoc_id, tai_list, pdu_sessions_supported }`

**Config extension** (in `neighbour-config.conf`):

```conf
neighbour_cell_configuration = (
  {
    gNB_ID = 0xe00;
    nr_cellid = 12345678;
    physicalCellId = 1;
    # NEW: Xn interface toward this neighbour gNB
    xn_ipv4 = "192.168.71.181";
    xn_port = 38422;
    ho_preference = "xn";   # "xn" | "n2" | "auto"
  }
);
```

#### 18.6.2 Xn HO message flow (design)

```mermaid
sequenceDiagram
    participant UE
    participant Src as Source gNB
    participant Tgt as Target gNB
    participant AMF as AMF

    Src->>Tgt: XnAP HandoverRequest (prep info, PDU list)
    Tgt->>Tgt: F1 UE Context Setup
    Tgt->>Src: XnAP HandoverRequestAcknowledge (HO Command)
    Src->>UE: RRCReconfiguration
    UE->>Tgt: RA + RRCReconfigurationComplete
    Tgt->>Src: XnAP UE Context Release (optional)
    Tgt->>AMF: NGAP PathSwitchRequest
    AMF->>Tgt: PathSwitchRequestAcknowledge
    Note over Src: Release source UE context after timer
```

#### 18.6.3 Source gNB — new functions

| Function | Responsibility |
|----------|----------------|
| `nr_rrc_trigger_xn_ho()` | Build prep info; send Xn HandoverRequest |
| `rrc_gNB_process_Xn_HandoverRequestAck()` | Extract HO Command; call `rrc_gNB_trigger_reconfiguration_for_handover()` |
| `rrc_gNB_process_Xn_HandoverPreparationFailure()` | Notify mobility mgr; resume on source |
| `rrc_gNB_send_Xn_HandoverCancel()` | On T304 / reestab failure during prep |

Reuse from N2 source path:

- `rrc_gNB_generate_HandoverPreparationInformation()`
- `ho_context->source` fields (old RNTI, CGC, tunnels)
- UL RAN Status Transfer after execution (optional)

#### 18.6.4 Target gNB — new functions

| Function | Responsibility |
|----------|----------------|
| `rrc_gNB_process_Xn_HandoverRequest()` | Mirror `rrc_gNB_process_Handover_Request()` without NGAP |
| `rrc_gNB_send_Xn_HandoverRequestAck()` | Encode HO Command (reuse `rrc_gNB_encode_HandoverCommand()`) |
| `nr_rrc_xn_ho_complete()` | On ReconfigComplete → **Path Switch** (not Handover Notify) |

Target-side F1 setup and security derivation are **identical** to N2 target (`rrc_gNB_process_Handover_Request` logic extracted to shared `rrc_gNB_ho_target_setup()`).

#### 18.6.5 HO type selection policy

Replace inline A3 logic in `rrc_gNB.c` with mobility manager call:

```c
void nr_mm_on_a3_report(gNB_RRC_INST *rrc, gNB_RRC_UE_t *ue,
                          const nr_neighbour_cell_t *nb,
                          const nr_rrc_cell_container_t *src,
                          const nr_rrc_cell_container_t *tgt)
{
  nr_ho_type_t type = nr_mm_select_ho_type(rrc, nb, tgt);
  switch (type) {
    case HO_TYPE_F1:  nr_rrc_trigger_f1_ho(rrc, ue, src, tgt); break;
    case HO_TYPE_XN:  nr_rrc_trigger_xn_ho(rrc, ue, nb); break;
    case HO_TYPE_N2:  nr_rrc_trigger_n2_ho(rrc, ue, nb); break;
    default: break;
  }
}
```

**Selection rules:**

| Condition | HO type |
|-----------|---------|
| Target cell on local F1 | **F1** |
| Neighbour has active Xn assoc + `ho_preference=xn` | **Xn** |
| No Xn assoc or Xn prep fails | **N2** (fallback) |
| Config `ho_preference=n2` | **N2** always |

### 18.7 Phase 3 — NGAP Path Switch Request

Required for Xn HO completion. Open5GS AMF handler **`ngap_handle_path_switch_request()`** already exists.

#### 18.7.1 gNB-side work

| Component | Action |
|-----------|--------|
| `ngap_gNB_path_switch.c` (new) | `encode_ng_path_switch_request()`, `decode_ng_path_switch_request_ack/failure()` |
| `ngap_gNB_handlers.c` | Implement TODO stubs at lines ~1371–1380 |
| `rrc_gNB_NGAP.c` | `rrc_gNB_send_NGAP_PATH_SWITCH_REQUEST()` after Xn HO complete |
| `rrc_gNB.c` | ITTI handler `NGAP_PATH_SWITCH_REQUEST_ACK/FAILURE` → update UE location, confirm to mobility mgr |

**Path Switch content (per PDU session):**

- DL NG-U TNL at target gNB (IP + TEID)
- Security context unchanged (same KgNB after HO)
- User location (NR CGI + TAI)

**Difference from N2 Handover Notify:**

| | N2 HO | Xn HO |
|---|-------|-------|
| Core notification | Handover Notify | Path Switch Request |
| AMF relocates UE | Yes (new RAN UE ID at target) | Updates session anchor only |
| Source gNB release | AMF-driven | Timer-based locally |

### 18.8 Phase 4 — OAI UE measurement-driven HO

OAI UE already has measurement report encoding (`rrc_ue_generate_measurementReport()`). Gaps are in **L3 measurement feeding** and **multi-neighbour A3**.

| # | Task | Layer | Detail |
|---|------|-------|--------|
| 4.1 | Populate `l3_measurements.neighboring_cell[]` | MAC/PHY → RRC | SSB measurements from `nr_ue_procedures.c` / MAC sync |
| 4.2 | Honour `measConfig` events A2/A3 | NR_UE RRC | Timer triggers in `rrc_timers_and_constants.c` already call report generator |
| 4.3 | Multi-neighbour in one report | NR_UE RRC | Extend `do_nrMeasurementReport_SA()` for `measResultListNR` |
| 4.4 | Apply `reconfigurationWithSync` at MAC | NR_UE MAC | `handle_reconfiguration_with_sync` — verify RA on target PCI |
| 4.5 | RFsim dual-DU | Test | UE as RFsim server (per handover-tutorial) |

**Acceptance:** OAI UE attached to DU0 triggers F1 HO to DU1 on attenuation/simulated RSRP change **without telnet**.

### 18.9 Shared target setup refactor (recommended)

Extract common target preparation from `rrc_gNB_process_Handover_Request()` into:

```c
/* rrc_gNB_ho_target.c */
int rrc_ho_target_prepare(gNB_RRC_INST *rrc,
                          gNB_RRC_UE_t *ue,
                          const nr_rrc_cell_container_t *cell,
                          byte_array_t ho_prep_info,
                          nr_ho_type_t ho_type);
```

Used by:

- NGAP Handover Request (N2)
- XnAP Handover Request (Xn)
- F1 HO (local prep info only)

Returns: success → schedule `nr_initiate_handover()` with type-specific callbacks.

### 18.10 User plane alignment (CU-UP / UPF)

| HO type | CU-UP action | UPF action (Open5GS) |
|---------|--------------|----------------------|
| F1 | E1 bearer mod: new F1-U TEIDs at target DU | No N3 change |
| N2 | E1 setup at target CU-UP; PDCP status if split | SMF updates N3 via AMF Handover Notify |
| Xn | Same as N2 at target | SMF updates N3 via Path Switch Ack |

Verify in split deploy:

- CU-UP associated on **both** gNBs for N2/Xn inter-gNB HO
- `gtpv1u` / F1-U handlers in `nr_rlc_oai_api.c` and CU-UP `deliver_pdu_drb_gnb()` accept post-HO TEID change

### 18.11 Configuration checklist (deploy)

```conf
# CU-CP gNB config
@include "neighbour-config.conf"

# Per serving cell in neighbour_list:
#   - physicalCellId, gNB_ID, nr_cellid (global)
#   - sib3/sib4 offsets for measConfig
#   - xn_ipv4 / ho_preference (after Phase 2)

# DU configs (F1 HO):
#   - Unique gNB_DU_ID, nr_cellid, PCI
#   - Different ssb_PositionsInBurst_Bitmap per DU
#   - Same band/SCS for intra-freq HO

# N2 HO (two gNBs):
#   - Distinct GNB_IPV4_ADDRESS_FOR_NG_AMF / NGU on same host
#   - Both registered to same AMF (Open5GS)
```

### 18.12 Test plan

| Phase | Test | Environment |
|-------|------|-------------|
| 1 | F1 HO telnet | 1 CU + 2 DUs, RFsim, `--build-lib telnetsrv` |
| 1 | F1 HO A3 | 2 DUs + COTS UE or attenuator |
| 1 | N2 HO telnet | 2 monolithic gNBs + Open5GS |
| 1 | N2 HO + iperf | Verify no session drop; check SMF N3 update |
| 2 | Xn Setup | Two gNBs, SCTP up, Xn Setup Request/Response |
| 2 | Xn HO | Telnet trigger; compare latency vs N2 |
| 3 | Path Switch | Xn HO complete; AMF log `PathSwitchRequestAck` |
| 4 | OAI UE A3 | RFsim, no telnet; UE moves DU0→DU1 |
| All | HO failure | Block target SSB → T304 → reestab on source |
| All | HO cancel | Trigger HO then `trigger_ho_cancel` / disconnect target DU |

**Regression commands:**

```bash
# F1
echo ci trigger_f1_ho 1 | nc 127.0.0.1 9090

# N2
echo ci trigger_n2_ho 1,1 | nc 127.0.0.1 9090

# Logs
grep -iE 'Handover|PathSwitch|XnAP|HO state|rollback' /var/log/oai-gnb/*.log
journalctl -u open5gs-amfd | grep -iE 'Handover|PathSwitch'
```

### 18.13 Implementation priority (recommended order)

```mermaid
gantt
    title HO Implementation Roadmap
    dateFormat YYYY-MM
    section Phase 1
    F1/N2 harden + deploy templates     :p1, 2026-06, 4w
    section Phase 2
    Xn Setup + assoc mgmt               :p2a, after p1, 3w
    Xn HO source/target RRC             :p2b, after p2a, 4w
    section Phase 3
    NGAP Path Switch                    :p3, after p2b, 2w
    section Phase 4
    OAI UE L3 meas + A3                 :p4, after p1, 6w
```

| Priority | Deliverable | Effort | Dependency |
|----------|-------------|--------|------------|
| **P0** | Phase 1 hardening + lab scripts | S | Existing code |
| **P1** | Path Switch encode + handlers | M | None (enables future Xn) |
| **P2** | Xn Setup + Xn HO | L | XnAP task, neighbour config |
| **P3** | Mobility manager refactor | M | Optional before P2 |
| **P4** | OAI UE auto-HO | M | MAC L3 meas |

### 18.14 Risk and mitigation

| Risk | Mitigation |
|------|------------|
| Xn SCTP / firewall between gNBs | Document ports; same as NGAP pattern |
| N2 vs Xn duplicate prep | Policy flag `ho_preference`; Xn failure → N2 fallback |
| PDCP SN mismatch after HO | Mandatory UL/DL RAN Status for N2/Xn inter-gNB |
| Split CU-UP on wrong gNB | AMF Handover Request includes CU-UP info; verify E1 on target |
| RFsim HO flakiness | UE as RFsim server; distinct SSB bitmap per DU |
| Open5GS Path Switch session fail | Match PDU session list in Path Switch to SMF context |

### 18.15 Summary of design intent

1. **Keep** `rrc_gNB_mobility.c` executors for F1/N2 — they are proven.
2. **Add** XnAP task + `nr_rrc_trigger_xn_ho()` reusing target setup from N2.
3. **Complete** NGAP Path Switch for Xn HO completion with Open5GS.
4. **Centralize** HO type selection in a mobility manager called from A3 and telnet.
5. **Close** OAI UE gap by feeding real SSB RSRP into existing `rrc_ue_generate_measurementReport()`.

This design delivers incremental value: Phase 1 improves today's deploy; Phases 2–3 add standards-compliant Xn HO; Phase 4 removes telnet dependency for OAI UE labs.

---

*Last updated: 2026-06-15 — open5g-ran-core / OAI v26.w14 / Open5GS v2.7.6*
