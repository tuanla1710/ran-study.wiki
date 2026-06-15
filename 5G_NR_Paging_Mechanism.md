# 5G NR Paging Mechanism — Analysis (OAI + Open5GS)

**Stack:** OAI gNB v26.w14 + Open5GS AMF + OAI NR-UE  
**Project root:** `/home/oran/latuan/build/original/open5g-ran-core`  
**Specs:** TS 23.501/502 (5GC), TS 38.413 (NGAP), TS 38.473 (F1AP), TS 38.331 (RRC), TS 38.304 (UE idle), TS 38.321 (MAC)

---

## 1. What paging is for

Paging reaches a UE in **RRC_IDLE** or **RRC_INACTIVE** when the network has downlink data or a NAS message (e.g. mobile-terminated call, SMS, PDU session setup trigger).

| UE state | Has RAN context? | How network reaches UE |
|----------|------------------|------------------------|
| RRC_CONNECTED | Yes (CU-CP/DU) | Direct DCCH / NG-U (no paging) |
| RRC_INACTIVE | Partial (RNAU) | RAN paging → resume |
| RRC_IDLE | No | **Paging** on PCCH → RRC connection setup |

**Identity on air:** **5G-S-TMSI** (AMF Set ID + AMF Pointer + 5G-TMSI), not IMSI.

---

## 2. End-to-end paging flow (3GPP + this stack)

```mermaid
sequenceDiagram
    participant UPF as UPF / SMF trigger
    participant AMF as Open5GS AMF
    participant NGAP as CU-CP NGAP
    participant RRC as CU-CP RRC
    participant F1 as F1AP
    participant DU as DU (RRC/MAC/PHY)
    participant UE as UE (IDLE)

    UPF->>AMF: Downlink data / NAS pending (UE idle)
    AMF->>NGAP: NGAP Paging (5G-S-TMSI, TAI list)
    NGAP->>RRC: NGAP_PAGING_IND (itti)
    RRC->>FRC: Build f1ap_paging_t
    RRC->>F1: F1AP Paging (per DU, cell list)
    Note over DU: TODO: PCCH encode, PF/PO schedule
    DU->>UE: PDSCH PCCH (Paging message)
    UE->>DU: RACH + RRCSetupRequest
    DU->>RRC: Initial UL RRC
    RRC->>AMF: Service Request / NAS delivery
```

---

## 3. Core network — Open5GS AMF

### 3.1 When paging is triggered

Typical triggers in Open5GS (`src/amf/`):

| Trigger | File / function |
|---------|-----------------|
| Downlink data for idle UE | `namf-handler.c` → `ngap_send_paging()` |
| NAS / SM message pending | `gmm-sm.c` |
| T3513 expiry (retransmission) | `gmm-sm.c` — resends saved paging PDU |

### 3.2 NGAP Paging build

**File:** `sources/open5gs-v2.7.6/src/amf/ngap-build.c` — `ngap_build_paging()`

| IE | Content |
|----|---------|
| **UEPagingIdentity** | `fiveG-S-TMSI` from UE GUTI (AMF Set ID, AMF Pointer, 5G-TMSI) |
| **TAIListForPaging** | UE's last known TAI (PLMN + TAC) |

**Send:** `ngap-path.c` — `ngap_send_paging()`:

- Loops registered gNBs; matches PLMN + TAC
- Sends on **NGAP non-UE-associated** stream (`NGAP_NON_UE_SIGNALLING` = SCTP stream 0)
- Starts **T3513** timer; on timeout retransmits (max count from config)
- Caches paging PDU in `amf_ue->t3513.pkbuf` for retries

---

## 4. gNB CU-CP — NGAP receive → RRC

### 4.1 NGAP handler

**File:** `openair3/NGAP/ngap_gNB_handlers.c` — `ngap_gNB_handle_paging()`

1. Validates SCTP **stream 0** (non-UE-associated, TS 38.412)
2. Decodes via `decode_ng_paging()` (`ngap_gNB_paging.c`)
3. Sends ITTI message **`NGAP_PAGING_IND`** → `TASK_RRC_GNB`

### 4.2 Decoded NGAP fields

**File:** `openair3/NGAP/ngap_gNB_paging.c`

| IE | Mandatory | Maps to |
|----|-----------|---------|
| UEPagingIdentity (5G-S-TMSI) | Yes | `ue_paging_identity.s_tmsi` |
| TAIListForPaging | Yes | `tai_list[]`, `n_tai` |
| PagingDRX | Optional | `paging_drx` |
| PagingPriority | Optional | `paging_priority` |
| UERadioCapabilityForPaging | Optional | `ue_radio_capability` |
| PagingOrigin | Optional | `origin` |
| PagingAttemptInformation | Optional | attempt count / intended attempts |

### 4.3 RRC processing

**File:** `openair2/RRC/NR/rrc_gNB_NGAP.c` — `rrc_gNB_process_PAGING_IND()`

1. Builds **5G-S-TMSI** from paging identity
2. Fills **`f1ap_paging_t`**:
   - `ue_identity_index_value = m_tmsi % 1024` (for PF/PO, TS 38.304)
   - `identity.cn_ue_paging_identity = 5G-S-TMSI`
   - Optional DRX, priority, origin from NGAP
3. Calls **`rrc_send_paging_to_dus()`** for each matching DU

**File:** `openair2/RRC/NR/rrc_gNB_du.c` — `rrc_send_paging_to_dus()`

- For each DU: collect cells whose **(PLMN, TAC)** match any TAI in the paging message
- Invoke `mac_rrc->paging_transfer(du_assoc_id, msg)` → F1AP Paging to DU

**RRC dispatch:** `openair2/RRC/NR/rrc_gNB.c` — `NGAP_PAGING_IND` case in message handler.

---

## 5. F1AP — CU-CP → DU

| File | Role |
|------|------|
| `openair2/F1AP/lib/f1ap_paging.c` | Encode/decode F1AP Paging |
| `openair2/F1AP/f1ap_cu_paging.c` | `CU_send_Paging()` |
| `openair2/RRC/NR/mac_rrc_dl_f1ap.c` | `paging_f1ap()` → ITTI `F1AP_PAGING` |
| `openair2/F1AP/f1ap_du_paging.c` | **`DU_handle_Paging()`** at DU |

### F1AP Paging content (summary)

| Field | Purpose |
|-------|---------|
| `ue_identity_index_value` | 0..1023 — selects Paging Frame (PF) |
| `identity.cn_ue_paging_identity` | Full 5G-S-TMSI |
| `cells[]` | List of (PLMN, NR Cell ID) to page on |
| `drx`, `priority`, `origin` | Optional |

---

## 6. Air interface — PCCH, PF/PO, PDSCH

### 6.1 RRC: PCCH message encoding

**File:** `openair2/RRC/NR/MESSAGES/asn1_msg.c` — `do_NR_Paging()`

Builds **`NR_PCCH_Message`** → **`NR_Paging`** with:

- `pagingRecordList` containing one record
- `ue-Identity = ng-5G-S-TMSI` (bit string from TMSI)

UPER-encoded into buffer for transmission on PCCH.

### 6.2 PF / PO calculation (partial)

**File:** `openair2/RRC/NR/rrc_gNB.c` — `rrc_gNB_generate_pcch_msg()`

Implements TS 38.304-style parameters from **SIB1 `pcch-Config`**:

- `defaultPagingCycle` (Tc) → T ∈ {32, 64, 128, 256} frames
- UE-specific DRX (Tue) from paging message
- `nAndPagingFrameOffset` → N, PF offset
- `ns` → paging occasions per PF
- `pagingSearchSpace` from SIB1

**Note:** Function calls `do_NR_Paging()` but has **`// TODO, send message to pdcp`** — encoded PCCH is not fully wired to lower layers in this path.

### 6.3 Cell broadcast config (SIB1)

**Files:**

| File | Settings |
|------|----------|
| `openair2/GNB_APP/gnb_config.c` | `pagingSearchSpace = 2` (SearchSpace ID) |
| `openair2/LAYER2/NR_MAC_gNB/nr_radio_config.c` | `defaultPagingCycle = rf256`, `nAndPagingFrameOffset = quarterT`, `ns = one`, `firstPDCCH_MonitoringOccasionOfPO` |

UE reads these in **SIB1** to know when to monitor PDCCH for paging DCI.

### 6.4 MAC / PHY scheduling

**Intended path (38.321 / 38.213):**

1. DU queues PCCH RLC SDU (TM bearer)
2. At **Paging Frame (PF)** and **Paging Occasion (PO)**, MAC schedules PDSCH on **Paging Search Space** (common CSS)
3. UE decodes PDCCH → PDSCH → PCCH → RRC `Paging` message

**LTE reference (fully implemented):** `openair2/LAYER2/MAC/eNB_scheduler_dlsch.c` — PCCH → PCH scheduling.

**NR status in OAI v26.w14:** DU paging handler contains explicit **TODO**:

```c
// f1ap_du_paging.c — DU_handle_Paging()
/** @todo Build PCCH-Message (Paging) at DU per TS 38.331 §5.3.2; ...
 *  MAC schedules at PF/PO per TS 38.304 §7. */

// mac_rrc_dl_direct.c — f1_paging_transfer_direct()
/** @todo Build PCCH-Message ... queue for MAC ... */
```

**Conclusion:** NGAP → RRC → F1AP paging is implemented; **over-the-air NR PCCH scheduling at DU MAC is not complete** in this tree (unlike LTE eNB).

---

## 7. UE side — monitoring and response

### 7.1 Configuration from SIB1

**UE MAC** (`openair2/LAYER2/NR_MAC_UE/`):

- `config_ue.c`: reads `pagingSearchSpace` → `pdcch->paging_SS_id`
- `nr_ue_dci_configuration.c`: monitors **Paging Search Space** in applicable slots

### 7.2 Expected UE behavior (38.331 §7.1)

1. Compute PF/PO from `ue-IdentityIndexValue` (derived from 5G-S-TMSI) and `pcch-Config` in SIB1
2. Monitor PDCCH in paging occasion
3. Decode **PCCH** → `Paging` message
4. If own 5G-S-TMSI in `pagingRecordList`:
   - Initiate **RRC connection setup** (RACH → RRCSetupRequest)
   - Send **Service Request** (NAS) after security

**NR UE RRC:** No dedicated `Paging` handler found under `openair2/RRC/NR_UE/` in v26.w14 — UE paging response may be incomplete for full MT idle scenario.

---

## 8. Identity and DRX mapping

### 8.1 5G-S-TMSI structure

```
5G-S-TMSI = AMF Set ID (10 bit) + AMF Pointer (6 bit) + 5G-TMSI (32 bit)
```

Used in:

- NGAP `UEPagingIdentity`
- RRC `PagingUE-Identity::ng-5G-S-TMSI`
- PF index: `ue_identity_index_value = 5G-TMSI mod 1024`

### 8.2 Paging DRX

| Layer | Parameter | Typical value |
|-------|-----------|---------------|
| NGAP | PagingDRX | v32, v64, v128, v256 (optional) |
| SIB1 | defaultPagingCycle | rf256 (config) |
| Effective T | min(defaultPagingCycle, UE paging DRX) | Used in PF formula |

---

## 9. Implementation status in open5g-ran-core

| Stage | Status | Key files |
|-------|--------|-----------|
| AMF builds/sends NGAP Paging | **Implemented** | Open5GS `ngap-build.c`, `ngap-path.c` |
| gNB NGAP receive/decode | **Implemented** | `ngap_gNB_handlers.c`, `ngap_gNB_paging.c` |
| CU-CP RRC → F1AP Paging | **Implemented** | `rrc_gNB_NGAP.c`, `rrc_gNB_du.c` |
| F1AP encode/decode | **Implemented** | `f1ap_paging.c` |
| DU PCCH build + MAC PF/PO schedule | **TODO** | `f1ap_du_paging.c`, `mac_rrc_dl_direct.c` |
| `do_NR_Paging()` ASN.1 encode | **Implemented** | `asn1_msg.c` |
| `rrc_gNB_generate_pcch_msg()` → air | **Partial** (PF math, TODO PDCP) | `rrc_gNB.c` |
| SIB1 pcch-Config / pagingSearchSpace | **Configured** | `gnb_config.c`, `nr_radio_config.c` |
| UE monitor paging SS | **Partial** (MAC CSS) | `nr_ue_dci_configuration.c` |
| UE RRC paging → connection setup | **Limited / not found** | NR_UE RRC |
| LTE eNB paging (reference) | **Full** | `rrc_eNB_S1AP.c`, `eNB_scheduler_dlsch.c` |

---

## 10. Message tables

### 10.1 NGAP Paging (N2)

| IE | Example (lab) |
|----|---------------|
| UEPagingIdentity | 5G-S-TMSI from UE GUTI at registration |
| TAIListForPaging | PLMN 001-01, TAC 1 |
| PagingDRX | Optional (e.g. v256) |

### 10.2 F1AP Paging (CU-CP → DU)

| Field | Example |
|-------|---------|
| UE Identity Index | `m_tmsi % 1024` |
| CN UE Paging Identity | Full 5G-S-TMSI |
| Paging Cell List | `{PLMN 001-01, nr_cellid}` per matching cell |

### 10.3 RRC PCCH (air)

| IE | Content |
|----|---------|
| pagingRecordList[0].ue-Identity | ng-5G-S-TMSI |
| optionalExtensions | accessType, pagingCause (if present) |

---

## 11. Paging vs connected UE

| Scenario | Mechanism |
|----------|-----------|
| UE idle, MT data arrives | **Paging** → RRC setup → bearer activation |
| UE connected, DL data | Direct scheduling on DRB (no paging) |
| UE inactive (RNAU) | RAN paging with I-RNTI (if configured) — separate from CN paging |
| Registration Accept then release | **Not paging** — AMF-initiated UE context release (see call-drop doc) |

---

## 12. Debug checklist

```bash
# Open5GS AMF — paging sent / T3513
journalctl -u open5gs-amfd --since "10 min ago" | grep -iE 'Paging|NG-Paging|T3513'

# gNB CU-CP — NGAP / RRC / F1
grep -iE 'Paging|PAGING|pcch|F1AP_Paging' /var/log/oai-gnb/cucp.log
# or monolithic du.log if combined

# Verify TAI match (gNB TAC must match UE registration TAI)
grep -iE 'TAI|tac|Processing NGAP Paging' /var/log/oai-gnb/*.log
```

| Check | Expected |
|-------|----------|
| UE in CM-IDLE at AMF | `ngap_send_paging` called |
| gNB TAC/PLMN in NGAP TAI list | `rrc_send_paging_to_dus` finds cells |
| F1 link up | F1AP Paging reaches DU (log in F1AP) |
| Over-the-air paging | **May not occur** until DU TODO completed |
| UE responds to page | RACH + RRCSetupRequest in UE log |

---

## 13. Key source file map

| Layer | Path |
|-------|------|
| AMF paging send | `sources/open5gs-v2.7.6/src/amf/ngap-path.c` |
| AMF paging build | `sources/open5gs-v2.7.6/src/amf/ngap-build.c` |
| NGAP decode (gNB) | `sources/openairinterface5g-v26.w14/openair3/NGAP/ngap_gNB_paging.c` |
| NGAP handler | `sources/openairinterface5g-v26.w14/openair3/NGAP/ngap_gNB_handlers.c` |
| RRC process paging | `sources/openairinterface5g-v26.w14/openair2/RRC/NR/rrc_gNB_NGAP.c` |
| Send to DUs | `sources/openairinterface5g-v26.w14/openair2/RRC/NR/rrc_gNB_du.c` |
| F1AP paging lib | `sources/openairinterface5g-v26.w14/openair2/F1AP/lib/f1ap_paging.c` |
| DU paging handler | `sources/openairinterface5g-v26.w14/openair2/F1AP/f1ap_du_paging.c` |
| PCCH ASN.1 encode | `sources/openairinterface5g-v26.w14/openair2/RRC/NR/MESSAGES/asn1_msg.c` |
| PF/PO helper | `sources/openairinterface5g-v26.w14/openair2/RRC/NR/rrc_gNB.c` |
| SIB1 pcch config | `sources/openairinterface5g-v26.w14/openair2/LAYER2/NR_MAC_gNB/nr_radio_config.c` |
| pagingSearchSpace | `sources/openairinterface5g-v26.w14/openair2/GNB_APP/gnb_config.c` |
| UE paging SS monitor | `sources/openairinterface5g-v26.w14/openair2/LAYER2/NR_MAC_UE/nr_ue_dci_configuration.c` |
| LTE paging (reference) | `sources/openairinterface5g-v26.w14/openair2/RRC/LTE/rrc_eNB_S1AP.c` |

---

## 14. Related docs (`~/latuan`)

| Document | Topic |
|----------|-------|
| `analysis_5gnr_ue_attach_messages.md` | Registration, GUTI assignment (paging identity source) |
| `analysis_5gnr_call_dropt.md` | RRC Release vs paging |
| `analysis_5gnr_rlc_du_ue.md` | PCCH uses TM RLC bearer |
| `analysis_5gnr_user_plane_path.md` | Data path after UE becomes connected |

---

## 15. Summary

**Paging purpose:** Find an idle/inactive UE by **5G-S-TMSI** and trigger RRC connection so the core can deliver NAS/user data.

**This stack today:**

1. **Open5GS AMF** → NGAP Paging with 5G-S-TMSI + TAI — **working**
2. **OAI CU-CP** → decode, map to F1AP, send to DUs — **working**
3. **OAI DU** → PCCH over PDSCH at PF/PO — **TODO / incomplete**
4. **OAI NR UE** → monitor PO and respond — **partial**

For lab MT (mobile-terminated) tests while UE is idle, expect paging to work on **N2/F1** but verify whether over-the-air PCCH is actually transmitted in your OAI build. Connected-mode traffic does not use paging.

---

*Last updated: 2026-06-15 — open5g-ran-core / OAI v26.w14 / Open5GS v2.7.6*
