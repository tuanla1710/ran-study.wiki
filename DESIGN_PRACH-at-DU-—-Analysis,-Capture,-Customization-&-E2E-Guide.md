# PRACH at DU — Analysis, Capture, Customization & E2E Guide

**Scope:** Open5G-RAN lab stack — OAI gNB DU over O-RAN FHI 7.2 (band 79, 20 MHz, GORU-LG).  
**Audience:** Lab engineers debugging random access (Msg1 → RAR → Msg3) on the DU side.

**Related deep-dive docs:**

| Doc | Focus |
|-----|--------|
| [prach_source_analysis.md](prach_source_analysis.md) | UE TX / gNB RX source map, MAC scheduling, detection |
| [prach_response_source_analysis.md](prach_response_source_analysis.md) | RAR (Msg2) build, RA-RNTI, Msg3 grant |
| [design_du_testmode.md](design_du_testmode.md) | phy-test mode — **PRACH/RA skipped** (`MODE_IDX=2`) |

---

## 1. Executive summary

| Layer | What happens |
|-------|----------------|
| **UE** | Selects preamble + PRACH occasion → `generate_nr_prach()` → UL over air |
| **O-RU** | Receives PRACH, forwards IQ on eCPRI U-plane (dedicated PRACH section, 16-bit IQ on band79) |
| **DU FHI** | libxRAN RX → `read_prach_data()` copies/decompresses into `ru->prach_buf` |
| **DU L1** | `L1_nr_prach_procedures()` → `rx_nr_prach()` correlation → RACH indication |
| **DU MAC** | `nr_fill_rar()` → RAR PDSCH (Msg2) + Msg3 UL grant |
| **Capture** | Binary dump (`OAI_PRACH_DUMP=1`) or PHY `[RAPROC]` logs + Python tools |

**Key lab constraint:** OAI only reports a detected preamble and triggers RA after **100 PRACH occasions** (`NUM_PRACH_RX_FOR_NOISE_ESTIMATE`) so that noise floor `prach_I0` is stable.

---

## 2. E2E model (SA random access)

### 2.1 Deployment context

PRACH analysis requires **E2E mode**, not phy-test:

| Profile | `MODE_IDX` | Config template | PRACH |
|---------|------------|-----------------|-------|
| Split E2E | `1` | `001.du.sa.e2e.*.conf` | Active |
| Monolithic phy-test | `2` | `*.tm.*.conf` | **Skipped** |
| Monolithic E2E | `3` | `000.gnb.sa.e2e.*.conf` | Active |

Set in `configs/gnb/env/oai_gnb_fhi72_env.conf`:

```bash
DEPLOY_PROFILE=monolithic-e2e
MODE_IDX=3
GNB_CONF=/etc/oai-gnb/conf/gnb.conf   # staged from 000.gnb.sa.e2e.band79.20mhz.51.fhi72.4x4.conf
```

### 2.2 End-to-end sequence

```mermaid
sequenceDiagram
    participant UE as UE (COTS / OAI UE)
    participant RU as O-RU (GORU-LG)
    participant FH as DU FHI (libxRAN)
    participant L1 as DU L1 PHY
    participant MAC as DU MAC
    participant CN as 5GC (AMF)

    UE->>RU: Msg1 PRACH (ZC preamble, air)
    RU->>FH: eCPRI U-plane PRACH IQ (iq_width_prach=16)
    FH->>L1: read_prach_data() → ru->prach_buf
    MAC->>L1: schedule_nr_prach() → UL_tti_req (PRACH PDU)
    L1->>L1: rx_nr_prach() correlation
    alt energy > I0 + threshold AND counter ≥ 100
        L1->>MAC: RACH indication (preamble, TA, delay)
        MAC->>MAC: nr_fill_rar() + nr_add_msg3()
        MAC->>UE: Msg2 RAR PDSCH (RA-RNTI)
        UE->>RU: Msg3 PUSCH
        MAC->>CN: Initial UE context / NGAP
    else below threshold or noise cal pending
        L1->>L1: log [RAPROC] only (or binary dump)
    end
```

### 2.3 DU internal data path (FHI 7.2)

```mermaid
flowchart LR
    subgraph O_RU["O-RU"]
        RF["RF / ADC"]
        eCPRI["eCPRI PRACH section"]
    end
    subgraph DU_FHI["DU — radio/fhi_72"]
        xran_rx["xran FH RX callback"]
        prach_buf_xran["bufs->prachdstdecomp[][]"]
        read_prach["read_prach_data()"]
        oai_prach_buf["ru->prach_buf[ant][occ]"]
    end
    subgraph DU_PHY["DU — openair1"]
        sched_rx["nr_schedule_rx_prach()"]
        prach_list["gNB->prach_list"]
        L1["L1_nr_prach_procedures()"]
        rx["rx_nr_prach()"]
        dump["prach_dump_enqueue()"]
    end

    RF --> eCPRI --> xran_rx --> prach_buf_xran
    prach_buf_xran --> read_prach --> oai_prach_buf
    sched_rx --> prach_list --> L1 --> rx
    rx --> dump
    rx --> MAC_out["RACH indication → MAC"]
```

**Source anchors (OAI v26.w14 tree):**

| Step | File | Function |
|------|------|----------|
| FH PRACH RX copy | `radio/fhi_72/oaioran.c` | `read_prach_data()` |
| PRACH occasion schedule | `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_RA.c` | `schedule_nr_prach()` |
| Store PRACH PDU | `openair1/PHY/NR_TRANSPORT/nr_prach.c` | `nr_schedule_rx_prach()` |
| Detection loop | `openair1/SCHED_NR/nr_prach_procedures.c` | `L1_nr_prach_procedures()` |
| Correlation | `openair1/PHY/NR_TRANSPORT/nr_prach.c` | `rx_nr_prach()` |
| Binary capture | `openair1/PHY/NR_TRANSPORT/prach_dump.c` | `prach_dump_enqueue()` |
| RAR build | `gNB_scheduler_RA.c` | `nr_fill_rar()` |

---

## 3. NR UE source code analysis (PRACH TX)

> **Note:** The UE does **not** run PRACH *detection* — it **generates** Msg1 and later **detects RAR** on PDCCH (RA-RNTI). This section covers the UE TX path that must align with DU detection parameters.

**Base path:** `sources/openairinterface5g-v26.w14/`

### 3.1 Call chain (MAC → PHY → air)

```mermaid
flowchart TB
    subgraph UE_MAC["NR MAC UE"]
        init_RA["init_RA()"]
        ra_sel["ra_resource_selection()"]
        ra_state["ra_state = nrRA_GENERATE_PREAMBLE"]
        prach_sched["nr_ue_prach_scheduler()"]
        ul_cfg["fapi_nr_ul_config_request (PRACH PDU)"]
    end
    subgraph UE_PHY["NR PHY UE"]
        ue_proc["nr_ue_prach_procedures()"]
        gen["generate_nr_prach()"]
        txData["txData[slot] — time-domain IQ"]
    end

    init_RA --> ra_sel --> ra_state --> prach_sched --> ul_cfg
    ul_cfg --> ue_proc --> gen --> txData
```

| Step | File | Function | Role |
|------|------|----------|------|
| RA trigger | `openair2/LAYER2/NR_MAC_UE/nr_ue_scheduler.c` | `init_RA()` ~L1359 | Sets `UE_PERFORMING_RA` |
| Preamble + RO pick | `openair2/LAYER2/NR_MAC_UE/nr_ra_procedures.c` | `ra_resource_selection()` ~L607 | Sets `ra_PreambleIndex`, PRACH occasion |
| UL config PDU | `nr_ue_scheduler.c` | `nr_ue_prach_scheduler()` ~L1529 | Fills `fapi_nr_ul_config_prach_pdu` from `prach_ConfigurationIndex` tables |
| PHY entry | `openair1/SCHED_NR_UE/phy_procedures_nr_ue.c` | `nr_ue_prach_procedures()` ~L1363 | When `prach_pdu->prach_slot == nr_slot_tx` |
| Sequence gen | `openair1/PHY/NR_UE_TRANSPORT/nr_prach.c` | `generate_nr_prach()` ~L28 | ZC root + cyclic shift → `txData` |

### 3.2 `generate_nr_prach()` — key algorithm

Inputs from `fapi_nr_ul_config_prach_pdu` / RRC (`prach_config`):

| Input | Source field | Must match gNB |
|-------|--------------|----------------|
| Preamble index | `ra_PreambleIndex` | Detected as `max_preamble` at gNB |
| Root sequence | `root_seq_id` | `prach_RootSequenceIndex` in gNB RRC |
| NCS | `num_cs` | `zeroCorrelationZoneConfig` → `get_NCS()` |
| Format | `prach_format` | From `prach_ConfigurationIndex` table |
| FDM occasion | `num_ra` | `prach_msg1_FDM` / `k1` |
| TX power | `prach_tx_power` | `preambleReceivedTargetPower` + pathloss |

Processing steps in `nr_prach.c`:

1. **Root tables** — `compute_nr_prach_seq()` once; builds `ue->X_u[]` (DFT of ZC roots).
2. **Preamble offset / shift** — unrestricted set (`restricted_set == 0`):
   - `preamble_offset = preamble_index / (N_ZC/NCS)`
   - `preamble_shift = (preamble_index % (N_ZC/NCS)) * NCS`
3. **Frequency mapping** — `k = 12*n_ra_prb - 6*N_RB_UL`, scaled by `K` and `kbar` (TS 38.211).
4. **Time mapping** — `prach_start` sample offset from `prach_start_symbol` and numerology.
5. **OFDM insertion** — ZC sequence placed into `txData[ant][prach_start + …]` for the PRACH slot(s); long formats span multiple slots via `num_prach_slots`.

### 3.3 UE ↔ DU parameter lock

Both sides derive occasion timing from the same **TS 38.211 Tables 6.3.3.2-2/3/4** via `prach_ConfigurationIndex`:

| Side | Lookup function | File |
|------|-----------------|------|
| UE | `is_prach_frame()`, occasion from `ra->sched_ro_info` | `nr_ue_scheduler.c` |
| gNB MAC | `get_nr_prach_sched_from_info()` | `gNB_scheduler_RA.c` |
| gNB/DU FHI | `get_prach_info()` → `xran_is_prach_slot()` | `oran-init.c`, libxRAN |

Mismatch in `prach_ConfigurationIndex`, `msg1_FrequencyStart`, or root/NCS produces valid-looking IQ at UE but zero or wrong correlation at DU.

### 3.4 UE debug hooks

| Hook | Location | Effect |
|------|----------|--------|
| `LOG_D(PHY, "Generate NR PRACH …")` | `nr_prach.c` ~L48 | TX slot confirmation |
| `LOG_D(PHY, "[RAPROC] Generating PRACH Msg1 …")` | `phy_procedures_nr_ue.c` ~L1376 | Preamble index + power |
| `NR_PRACH_DEBUG` | `nr_prach.c` compile flag | Verbose root/shift logs |
| `T_NRUE_MAC_UL_PDU_WITH_DATA` | `nr_ue_scheduler.c` | Tracer for Msg3 after RAR |

**gdb breakpoints:** `ra_resource_selection`, `nr_ue_prach_scheduler`, `generate_nr_prach`.

---

## 4. DU source code analysis (PRACH RX / detection)

### 4.1 Call chain (MAC schedule → FH IQ → correlate → RACH ind)

```mermaid
flowchart TB
    subgraph MAC_gNB["gNB MAC"]
        sched["schedule_nr_prach()"]
        ul_tti["UL_tti_req (NFAPI PRACH PDU)"]
    end
    subgraph L1_cfg["gNB L1 — config path"]
        nr_sched_rx["nr_schedule_rx_prach()"]
        ru_q["prach_ru_queue (SPSC)"]
    end
    subgraph FH["FHI 7.2 — oran_isolate.c"]
        south_in["xran_fh_rx_read_slot()"]
        read_prach["read_prach_data() in oaioran.c"]
        l1_q["prach_l1rx_queue (SPSC)"]
    end
    subgraph L1_rx["gNB L1 — RX path"]
        rx_func["nr-gnb.c rx_func()"]
        L1_proc["L1_nr_prach_procedures()"]
        rx_corr["rx_nr_prach()"]
        dump["prach_dump_enqueue()"]
        rach_ind["nfapi_nr_rach_indication_t"]
    end

    sched --> ul_tti --> nr_sched_rx --> ru_q
    ru_q --> south_in
    south_in --> read_prach
    read_prach --> l1_q
    l1_q --> rx_func --> L1_proc --> rx_corr
    rx_corr --> dump
    rx_corr --> rach_ind
```

| Step | File | Function | Role |
|------|------|----------|------|
| MAC schedule | `gNB_scheduler_RA.c` | `schedule_nr_prach()` ~L321 | `UL_tti_req->rach_present=1`, fills `nfapi_nr_prach_pdu_t` |
| L1 config | `nr_prach.c` | `nr_schedule_rx_prach()` ~L62 | Allocates `prach_buf`, enqueues `prach_item_t` → `prach_ru_queue` |
| FH south-in | `oran_isolate.c` | `xran_fh_rx_read_slot()` ~L207 | Matches current slot to queued PRACH job |
| FH IQ copy | `oaioran.c` | `read_prach_data()` ~L158 | `prachdstdecomp` → `p.prach_buf` (NTOH, optional BFP) |
| Queue handoff | `oran_isolate.c` ~L235 | `spsc_q_put(prach_l1rx_queue)` | After FH read completes |
| L1 tick | `executables/nr-gnb.c` | `rx_func()` ~L171 | Drains `prach_l1rx_queue` |
| Detection | `nr_prach_procedures.c` | `L1_nr_prach_procedures()` ~L27 | Per-occasion `rx_nr_prach()`, gate + RACH ind |
| Correlation | `nr_prach.c` | `rx_nr_prach()` ~L381 | 64-preamble search, PDP peak |
| Capture | `prach_dump.c` | `prach_dump_enqueue()` | Async binary record |

### 4.2 Two-queue PRACH pipeline

OAI decouples **MAC scheduling** from **FH sample arrival**:

```
prach_ru_queue  ──(MAC/L1 config, slot-matched)──►  FH read + read_prach_data()
                                                          │
                                                          ▼
                                              prach_l1rx_queue  ──►  L1_nr_prach_procedures()
```

- `prach_ru_queue`: filled by `nr_schedule_rx_prach()` when MAC sends UL TTI with PRACH PDU.
- `prach_l1rx_queue`: filled after `read_prach_data()` copies IQ into `prach_item_t.prach_buf`.
- `get_next_nr_prach()` drops stale jobs (`fsn_in_the_past`) and matches `frame.slot` to current FH slot.

### 4.3 `rx_nr_prach_ru_internal()` — time → freq buffer

Before correlation, RU path extracts PRACH from full-slot `rxdata` into freq-domain `prach_buf[ant][occasion]`:

1. Compute `sample_offset_slot` from `prachStartSymbol` (CP-aware).
2. Extract time samples per antenna / beam.
3. DFT → store in `p->prach_buf[aa][prachOccasion]` (length `N_ZC`).

With FHI 7.2, `read_prach_data()` bypasses OFDM extraction — IQ arrives pre-formed in xRAN PRACH buffers (`N_ZC` samples per symbol, `g_kbar` offset).

### 4.4 `rx_nr_prach()` — correlation detector

Core loop over **64 preamble indices** (`nr_prach.c` ~L435–609):

```
for preamble_index in 0..63:
    compute preamble_offset, preamble_shift from NCS / restricted set
    if new root:
        for each RX antenna aa:
            prachF = conj(Xu) * prach_buf[aa]     # matched filter in freq
            prach_ifft = |IDFT(prachF)|²           # PDP, accumulate antennas
    search peak in [preamble_shift2 .. preamble_shift2 + NCS2)
    update max_preamble, max_preamble_energy, max_preamble_delay
normalize max_preamble_delay → TA units (format-dependent, ~L611-633)
```

| Symbol | Meaning |
|--------|---------|
| `N_ZC` | 839 (long) or 139 (short) |
| `dft_sz` | 1024 or 256 (oversampled PDP) |
| `NCS2` | `NCS` scaled to oversampled grid |
| `Xu[]` | Precomputed DFT of root sequence (`gNB->X_u`) |
| `max_preamble_energy` | Peak in dB × 10 (`dB_fixed_times10`) |
| `max_preamble_delay` | Bin index → converted to TA for RAR |

### 4.5 Detection gate (`L1_nr_prach_procedures`)

```c
// nr_prach_procedures.c
detected = (prach_energy_counter == NUM_PRACH_RX_FOR_NOISE_ESTIMATE)  // 100
        && (max_preamble_energy > prach_I0 + prach_thres);

if (detected)
    fill nfapi_nr_prach_indication_pdu_t → rach_ind
```

`prach_thres` ← config `prach_dtx_threshold`. `prach_I0` ← running noise estimate updated each occasion.

### 4.6 DU debug hooks

| Hook | File | Purpose |
|------|------|---------|
| `DEBUG_PRACH` / `LOG_DUMPFLAG(DEBUG_PRACH)` | `nr_prach.c` | Matlab dumps `prach_rxF0.m`, PDP |
| `[RAPROC]` logs | `nr_prach_procedures.c` | Per-occasion metrics |
| `OAI_PRACH_DUMP_*` | `prach_dump.c` | Binary IQ/PDP capture |
| `T_ENB_PHY_INITIATE_RA_PROCEDURE` | `nr_prach_procedures.c` | Tracer on detection |

**gdb breakpoints:** `schedule_nr_prach`, `nr_schedule_rx_prach`, `read_prach_data`, `rx_nr_prach`, `L1_nr_prach_procedures`, `nr_fill_rar`.

---

## 5. Packet and PDU flow model

### 5.1 Layered packet flow (E2E + O-RAN)

```mermaid
flowchart TB
    subgraph Air["Over the air"]
        MSG1["Msg1 — PRACH preamble"]
    end
    subgraph RU_Layer["O-RU"]
        eCPRI_UP["eCPRI U-plane Section Type 3 (PRACH)"]
        eCPRI_CP["eCPRI C-plane Section Type 1 (PRACH config)"]
    end
    subgraph DU_FHI_Layer["DU FHI 7.2"]
        xran_prach_buf["xran prachdstdecomp[ant][tti][sym]"]
        oai_prach["ru->prach_buf via read_prach_data()"]
    end
    subgraph DU_OAI["DU OAI — internal PDUs"]
        UL_TTI["nfapi_nr_ul_tti_request_t (PRACH PDU)"]
        PRACH_ITEM["prach_item_t (queues)"]
        RACH_IND["nfapi_nr_rach_indication_t"]
        RAR_DL["DL TTI — RAR PDSCH (RA-RNTI)"]
    end
    subgraph UE_Stack["UE"]
        PRACH_PDU["fapi_nr_ul_config_prach_pdu"]
        RAR_RX["FAPI_NR_RX_PDU_TYPE_RAR"]
    end

    MSG1 --> eCPRI_UP
    eCPRI_CP -.-> eCPRI_UP
    eCPRI_UP --> xran_prach_buf --> oai_prach
    UL_TTI --> PRACH_ITEM
    oai_prach --> PRACH_ITEM
    PRACH_ITEM --> RACH_IND --> RAR_DL
    PRACH_PDU --> MSG1
    RAR_DL --> RAR_RX
```

### 5.2 Internal PDU structures

| PDU / struct | Direction | Key fields | Producer → Consumer |
|--------------|-----------|------------|---------------------|
| `fapi_nr_ul_config_prach_pdu` | UE MAC → UE PHY | `ra_PreambleIndex`, `root_seq_id`, `num_cs`, `prach_format`, `prach_slot`, `prach_start_symbol` | `nr_ue_prach_scheduler` → `nr_ue_prach_procedures` |
| `nfapi_nr_prach_pdu_t` | gNB MAC → gNB PHY | Same + `num_prach_ocas`, `num_ra`, beam index | `schedule_nr_prach` → `nr_schedule_rx_prach` |
| `prach_item_t` | L1 internal | `prach_buf`, `pdu`, `rootSequenceIndex`, `frame`, `slot` | Queues between MAC config and FH IQ |
| `rx_prach_out_t` | PHY internal | `max_preamble`, `max_preamble_energy`, `max_preamble_delay` | `rx_nr_prach` → `L1_nr_prach_procedures` |
| `nfapi_nr_rach_indication_pdu_t` | PHY → MAC | `preamble_index`, `timing_advance`, `rssi` | `L1_nr_prach_procedures` → `gNB_scheduler_RA` |
| `NR_MAC_RAR` | MAC → UE | TA, TC-RNTI, UL grant | `nr_fill_rar` → RAR PDSCH |

### 5.3 eCPRI PRACH U-plane (FHI 7.2)

| Item | band79 lab value | Code reference |
|------|------------------|----------------|
| IQ width | 16 bits (`iq_width_prach`) | `xran_fh_config.ru_conf.iqWidth_PRACH` |
| Compression | NONE | `compMeth_PRACH == XRAN_COMPMETHOD_NONE` |
| Buffer size | 840 × 4 B (long) / 144 × 4 B (short) | `PRACH_PLAYBACK_BUFFER_BYTES` in `oran-init.c` |
| Sample layout | Network byte order int16 I/Q | `ntohs()` in `read_prach_data()` |
| Symbol loop | `prach_start_sym` … `prach_end_sym` | `N_dur` from `get_prach_info()` |

**Wire capture:** Use tcpdump on N3/N6 or mirror port toward O-RU; filter eCPRI (Ethertype 0xAEFE). PRACH sections appear in UL slots defined by `prach_ConfigurationIndex=159`, not in every slot.

### 5.4 FAPI / NFAPI slot timeline (one PRACH occasion)

```
Slot N (UL):
  T0  MAC: schedule_nr_prach() → UL_tti_req[rach_present=1]
  T1  L1:  nr_schedule_rx_prach() → prach_ru_queue
  T2  FH:  eCPRI PRACH U-plane arrives → prachdstdecomp
  T3  FH:  read_prach_data() → prach_buf filled → prach_l1rx_queue
  T4  L1:  rx_nr_prach() → correlation
  T5  L1:  prach_dump_enqueue() [if OAI_PRACH_DUMP=1]
  T6  L1:  rach_ind → MAC (if detected)
  T7  MAC: nr_fill_rar() in slot N+k (within ra_ResponseWindow)
```

---

## 6. Test and capture model

Three test tiers — increasing fidelity and setup cost:

```mermaid
flowchart LR
    T1["Tier 1 — Log parse\n(tests/prach/)"]
    T2["Tier 2 — Binary dump\n(sources/tools/prach/)"]
    T3["Tier 3 — PHY sim\n(prachsim)"]
    T4["Tier 4 — O-RU E2E\n(MODE_IDX=3)"]

    T1 --> T2 --> T3 --> T4
```

### 6.1 Tier 1 — Log-based capture (lowest effort)

| Item | Detail |
|------|--------|
| **Requires** | Running E2E gNB, `nr_phy_log_level=debug` |
| **Capture point** | After `rx_nr_prach()`, before/after detection gate |
| **Data** | `[RAPROC]` text — preamble, energy, delay, counter |
| **Tool** | `tests/prach/prach_report.py` |
| **Validates** | Detection threshold, TA stability, noise cal progress |
| **Limitation** | No IQ/PDP; no FH verification |

### 6.2 Tier 2 — Binary dump capture (DU L1 deep dive)

| Item | Detail |
|------|--------|
| **Requires** | `OAI_PRACH_DUMP=1`, `__FOR_PORTING_PRACH__` build |
| **Capture point** | Inside `L1_nr_prach_procedures()` after `rx_nr_prach()` |
| **Data** | `prach_dump_rec_hdr_t` + optional IQ, PDP, Xu, 64 peaks |
| **Tool** | `sources/tools/prach/prach_report.py`, `prach_eval.py` |
| **Validates** | Correlation shape, root/NCS alignment, margin vs threshold |
| **Limitation** | DU-side only; no UE TX visibility |

**Recommended lab defaults** (already in `oai_gnb_fhi72_env.conf`):

```bash
OAI_PRACH_DUMP=1
OAI_PRACH_DUMP_DETECTED_ONLY=0   # capture all occasions for noise-cal plots
OAI_PRACH_DUMP_MAX=2000
```

### 6.3 Tier 3 — OAI `prachsim` (no O-RU, algorithm regression)

| Item | Detail |
|------|--------|
| **Binary** | `openair1/SIMULATION/NR_PHY/prachsim.c` |
| **Path** | `generate_nr_prach(UE)` → `rx_nr_prach_ru()` → `rx_nr_prach()` |
| **Purpose** | Isolate PHY correlation from FH/RU |
| **Use when** | Suspect OAI detector regression vs config/FH issue |

Loop reference (`prachsim.c` ~L651–775): UE generates preamble, RU buffer fed to `rx_nr_prach_ru`, then `rx_nr_prach` — same functions as production DU L1.

### 6.4 Tier 4 — Full O-RU E2E capture stack

| Layer | Capture method | Artifact |
|-------|----------------|----------|
| eCPRI wire | tcpdump / Wireshark | `.pcap` — PRACH section timing, IQ width |
| DU FH | `LOG_D(HW, …)` in `oaioran.c` | PRACH slot match warnings |
| DU L1 | Binary dump or `[RAPROC]` log | `.bin` or `.log` |
| DU MAC | `NR_MAC` logs, `DEBUG_RAR` | RAR TA, TC-RNTI |
| UE | `journalctl` on UE / COTS trace | Msg1 power, RAR receipt |
| 5GC | AMF logs | Registration accept |

### 6.5 Capture decision matrix

| Question | Use tier |
|----------|----------|
| Is noise cal reaching 100? | Tier 1 (log) |
| Is correlation peak present but below threshold? | Tier 2 (binary PDP) |
| Is `prach_buf` empty / flat IQ? | Tier 4 + eCPRI pcap |
| Did OAI detector change after rebuild? | Tier 3 (prachsim) then Tier 2 |
| End-to-end attach failing at Msg3? | Tier 1 + MAC RAR logs (see [prach_response_source_analysis.md](prach_response_source_analysis.md)) |

### 6.6 Unified test procedure

```bash
# --- Tier 4 setup ---
export MODE_IDX=3 OAI_PRACH_DUMP=1
sudo systemctl restart oai-du.service

# --- Tier 1 (parallel) ---
sudo journalctl -u oai-du.service -f | tee /tmp/gnb_prach.log &
# wait ≥ 100 PRACH occasions (~3 min)

# --- Tier 2 (on stop) ---
sudo systemctl stop oai-du.service
python3 sources/tools/prach/prach_report.py /tmp/prach_dump_*.bin -d /tmp/prach_bin_out
python3 tests/prach/prach_report.py /tmp/gnb_prach.log -d /tmp/prach_log_out --threshold 230

# --- Compare ---
# CSV: /tmp/prach_bin_out/prach_records.csv vs /tmp/prach_log_out/prach_occasions.csv
# Align on frame.slot.occasion; energy/delay should match within quantization
```

---

## 7. PRACH analysis (what DU measures)

### 7.1 Detection algorithm (simplified)

For each PRACH occasion in a slot:

1. MAC fills `nfapi_nr_prach_pdu_t` (format, root sequence, NCS, start symbol, `num_ra`).
2. FH delivers time-domain / freq-domain samples into `prach_buf`.
3. `rx_nr_prach()` correlates received signal against 64 preamble sequences (ZC-based).
4. Outputs `rx_prach_out_t`:
   - `max_preamble` — best-matching preamble index
   - `max_preamble_energy` — correlation peak (dB × 10 internal scale)
   - `max_preamble_delay` — delay bin → basis for **TA** in RAR
5. Acceptance gate (`nr_prach_procedures.c`):

   ```
   prach_energy_counter == 100
   AND max_preamble_energy > prach_I0 + prach_thres
   ```

### 7.2 Noise calibration (100 occasions)

| Counter | Meaning |
|---------|---------|
| `prach_energy_counter` 0…99 | Collecting noise floor; detections **not** sent to MAC |
| `prach_energy_counter` ≥ 100 | `prach_I0` stable; threshold compare is active |

Lab implication: allow **≥ 2–5 minutes** of PRACH activity before expecting `[RAPROC] Initiating RA procedure`.

### 7.3 Log signatures

**Every occasion** (`nr_phy_log_level = "debug"`):

```text
[RAPROC] Frame 412, slot 7, occasion 0 (prachStartSymbol 0) : Most likely preamble 12, energy 82.3 dB delay 145 (prach_energy counter 105)
```

**Detection** (`info`):

```text
[RAPROC] 412.7 Initiating RA procedure with preamble 12, energy 82.3 dB (I0 95, thres 230), delay 145 start symbol 0 freq index 0
```

**MAC RAR** (`NR_MAC` info + `DEBUG_RAR`):

```text
Generate RAR MAC PDU frame 412 slot 9 preamble index 12 TA command ...
```

---

## 8. PRACH capture at DU

Two complementary methods: **binary dump** (IQ + PDP, low overhead async writer) and **log parsing** (quick polar/scatter plots).

### 8.1 Binary dump (`__FOR_PORTING_PRACH__`)

Compile-time porting in OAI (`#if 1` under `__FOR_PORTING_PRACH__` in `prach_dump.c` / `prach_dump.h`).

#### Enable

Edit `configs/gnb/env/oai_gnb_fhi72_env.conf`:

```bash
OAI_PRACH_DUMP=1
OAI_PRACH_DUMP_DIR=/tmp
OAI_PRACH_DUMP_IQ=1          # freq-domain prach_buf per RX antenna
OAI_PRACH_DUMP_PDP=1         # correlation power delay profile
OAI_PRACH_DUMP_XU=1          # reference Xu (TX ZC)
OAI_PRACH_DUMP_METRICS=1     # 64 preamble peak metrics (larger records)
OAI_PRACH_DUMP_DETECTED_ONLY=0   # 0 = all occasions; 1 = RA-triggered only
OAI_PRACH_DUMP_MAX=2000      # cap records (0 = unlimited)
```

Restart DU, run UE random access, then **stop** DU to flush async writer:

```bash
sudo systemctl restart oai-du.service
# ... UE attaches / PRACH repeats ...
sudo systemctl stop oai-du.service
```

Output: `/tmp/prach_dump_<pid>.bin`

#### Analyze

```bash
cd sources/tools/prach
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python3 prach_report.py /tmp/prach_dump_<pid>.bin -d ./out
```

**Outputs:**

| File | Content |
|------|---------|
| `dashboard.png` | Energy, preamble, delay vs time; PASS/WARN/FAIL per occasion |
| `rec_XXXX_report.png` | Single-occasion PDP, IQ, Xu, verdict banner |
| `prach_records.csv` | Metadata export |

**Verdict logic** (`prach_eval.py`): mirrors OAI gate — `PASS` when noise cal ready and margin above threshold; `WARN` for strong correlation below RA gate; `FAIL` for noise/false peak.

#### Binary record fields (selected)

| Field | Use |
|-------|-----|
| `frame`, `slot`, `occasion` | Time alignment with MAC/FH logs |
| `root_sequence_index`, `num_cs`, `prach_format` | Config cross-check |
| `max_preamble`, `max_preamble_energy`, `max_preamble_delay` | Detection result |
| `prach_i0`, `prach_thres`, `prach_energy_counter` | Threshold debug |
| IQ / PDP / Xu payloads | Root cause: FH scaling, frequency offset, wrong root |

### 8.2 Log-based capture (`tests/prach/`)

No binary compile flag required — uses PHY `[RAPROC]` lines only.

```bash
# gNB config: nr_phy_log_level = "debug" for all occasions
sudo journalctl -u oai-du.service -f > gnb_prach.log

cd tests/prach
python3 prach_report.py gnb_prach.log -d ./out --threshold 230
```

| Tool path | Input | Best for |
|-----------|-------|----------|
| `sources/tools/prach/` | `.bin` dump | IQ/PDP deep dive |
| `tests/prach/` | text log | Quick timeline, no dump build |

> **Disclaimer:** Energy and delay are OAI internal correlation metrics — not Keysight EVM/CFO without calibration.

---

## 9. DU customization (O-RU band 79)

### 9.1 RRC / MAC parameters

Primary config: `configs/gnb/000.gnb.sa.e2e.band79.20mhz.51.fhi72.4x4.conf`

| Parameter | Lab value | Notes |
|-----------|-----------|-------|
| `prach_ConfigurationIndex` | **159** | O-RU / FHI band79 template (Table 13-6). **Not** Keysight DL `.scp` index 16 |
| `prach_msg1_FDM` | `0` | Single PRACH FDM occasion |
| `prach_msg1_FrequencyStart` | `0` | PRB start in BWP |
| `prach_RootSequenceIndex` | `1` | ZC root (with `prach_RootSequenceIndex_PR = 2`) |
| `preambleReceivedTargetPower` | `-96` dBm | Raised from -118 for O-RU sensitivity (LATUAN 2026-06-01) |
| `preambleTransMax` | `6` | |
| `powerRampingStep` | `1` | |
| `ra_ResponseWindow` | per RRC | RAR must land within window slots |

### 9.2 L1 detection tuning

| Parameter | Lab value | File section |
|-----------|-----------|--------------|
| `prach_dtx_threshold` | **230** | `L1s { }` — added to `prach_I0` (raw units, not dB) |
| `pusch_dtx_threshold` | `10` | Helps Msg3 detection after PRACH |
| `nr_phy_log_level` | `"debug"` / `"info"` | `"debug"` for all occasions in plots |

### 9.3 FHI 7.2 / O-RU alignment

| Parameter | Lab value | Why |
|-----------|-----------|-----|
| `iq_width_prach` | **16** | Matches GORU-LG PRACH no-compression (was 9) |
| `compMeth_PRACH` | `NONE` at RU | 16-bit IQ on wire |
| Carrier center | 4.770 GHz | `dl_absoluteFrequencyPointA`, SSB raster |
| 51 PRB BWP | `initialDLBWPlocationAndBandwidth = 13750` | Full 20 MHz for UE initial access |

**PRACH index 159 vs Keysight 16:** Keysight `.scp` uses UL-only PRACH index 16 for waveform generation. O-RU M-plane / FHI templates for band79 expect **159**. DU, RU, and UE must agree on the same `prach_ConfigurationIndex`.

### 9.4 Code-level customization hooks

| Hook | Location | Action |
|------|----------|--------|
| Disable binary dump at compile time | `prach_dump.h` | `#if 1` → `#if 0` under `__FOR_PORTING_PRACH__` |
| Detection threshold | gNB config `prach_dtx_threshold` | Maps to `gNB->prach_thres` |
| Noise cal count | `nr_prach_procedures.c` | `NUM_PRACH_RX_FOR_NOISE_ESTIMATE` (default 100) |
| FH PRACH decompress | `oaioran.c` `read_prach_data()` | BFP path if RU uses compression |
| Extra detect dump | `rx_nr_prach_get_dump_extra()` | PDP/Xu for `prach_dump` |

---

## 10. Configuration & operational guide (E2E)

### 10.1 Prerequisites checklist

- [ ] PTP locked on DU and O-RU (see `docs/timing_checklist.md`)
- [ ] O-RU M-plane carrier **READY**, PRACH section active
- [ ] 5GC / AMF reachable (`127.0.0.5` in lab)
- [ ] `DEPLOY_PROFILE=monolithic-e2e`, `MODE_IDX=3`
- [ ] `GNB_CONF` points to `000.gnb.sa.e2e.band79.20mhz.51.fhi72.4x4.conf` (or equivalent)
- [ ] UE band 79, 20 MHz (51 PRB), same SSB / PRACH as gNB

### 10.2 Step-by-step lab procedure

```bash
# 1. Deploy / start stack
sudo ./scripts/gnb/deploy.sh install
sudo ./scripts/gnb/deploy.sh start

# 2. (Optional) Enable PRACH binary capture
#    Edit /etc/oai-gnb/conf/env/oai_gnb_fhi72_env.conf → OAI_PRACH_DUMP=1
sudo systemctl restart oai-du.service

# 3. Verify FH + slot sync in logs
sudo journalctl -u oai-du.service | grep -E 'xran|PRACH|RAPROC'

# 4. Trigger UE random access (power cycle UE or toggle airplane mode)

# 5a. Binary path — stop DU to flush
sudo systemctl stop oai-du.service
python3 sources/tools/prach/prach_report.py /tmp/prach_dump_*.bin -d ./prach_out

# 5b. Log path — while running
sudo journalctl -u oai-du.service --since "10 min ago" > gnb_prach.log
python3 tests/prach/prach_report.py gnb_prach.log -d ./prach_out --threshold 230
```

### 10.3 Success criteria

| Stage | Indicator |
|-------|-----------|
| FH delivery | No decompress errors; PRACH slots show non-zero energy in dump IQ |
| Noise cal | `prach_energy_counter` reaches 100 in logs or CSV |
| Detection | `[RAPROC] Initiating RA procedure` |
| RAR | MAC log `Generate RAR MAC PDU` / UE receives Msg2 |
| Attach | Msg3 ACK, RRC Setup, NGAP Initial UE Message |

---

## 11. Troubleshooting matrix

| Symptom | Likely cause | Action |
|---------|--------------|--------|
| Flat PDP / near-zero IQ | Wrong PRACH slot map; RU not sending PRACH section; `iq_width_prach` mismatch | Verify `prach_ConfigurationIndex=159`, RU template, wireshark eCPRI |
| Energy present, never "Initiating RA" | `prach_energy_counter < 100` | Wait longer; check dump CSV counter column |
| Energy below threshold | `prach_dtx_threshold` too high; low UE power | Lower threshold lab-only; check `preambleReceivedTargetPower` |
| Detect in L1, no RAR | `msg2_in_response_window` false; PDCCH monitoring | MAC logs `exceeded RA window`; check `ra_ResponseWindow` |
| Msg3 fails | `pusch_dtx_threshold`; TA wrong | Tune `pusch_dtx_threshold`; inspect `max_preamble_delay` stability |
| Works on simulator, not O-RU | 16 vs 9-bit PRACH IQ; NTOH byte order | Confirm `iq_width_prach=16`, `compMeth_PRACH=NONE` |
| phy-test mode | `MODE_IDX=2` skips RA | Switch to `MODE_IDX=3` E2E config |

---

## 12. File index

| Path | Role |
|------|------|
| `openair2/LAYER2/NR_MAC_UE/nr_ra_procedures.c` | UE `ra_resource_selection()` |
| `openair2/LAYER2/NR_MAC_UE/nr_ue_scheduler.c` | UE `nr_ue_prach_scheduler()` |
| `openair1/SCHED_NR_UE/phy_procedures_nr_ue.c` | UE `nr_ue_prach_procedures()` |
| `openair1/PHY/NR_UE_TRANSPORT/nr_prach.c` | UE `generate_nr_prach()` |
| `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_RA.c` | gNB `schedule_nr_prach()`, `nr_fill_rar()` |
| `openair1/PHY/NR_TRANSPORT/nr_prach.c` | gNB `nr_schedule_rx_prach()`, `rx_nr_prach()` |
| `openair1/SCHED_NR/nr_prach_procedures.c` | gNB `L1_nr_prach_procedures()` |
| `radio/fhi_72/oran_isolate.c` | PRACH queue handoff at FH south-in |
| `radio/fhi_72/oaioran.c` | `read_prach_data()` |
| `radio/fhi_72/oran-init.c` | xRAN PRACH buffer alloc, `get_prach_info()` |
| `executables/nr-gnb.c` | Drains `prach_l1rx_queue` |
| `openair1/SIMULATION/NR_PHY/prachsim.c` | Tier-3 PHY loopback sim |
| `configs/gnb/000.gnb.sa.e2e.band79.20mhz.51.fhi72.4x4.conf` | E2E gNB + PRACH + FHI params |
| `configs/gnb/env/oai_gnb_fhi72_env.conf` | `MODE_IDX`, `OAI_PRACH_DUMP_*` |
| `configs/systemd/oai-du.service` | `nr-softmodem` launch per `MODE_IDX` |
| `sources/openairinterface5g-v26.w14/openair1/PHY/NR_TRANSPORT/prach_dump.c` | Async binary writer |
| `sources/openairinterface5g-v26.w14/openair1/SCHED_NR/nr_prach_procedures.c` | Detection + dump enqueue |
| `sources/openairinterface5g-v26.w14/radio/fhi_72/oaioran.c` | `read_prach_data()` |
| `sources/tools/prach/` | Binary dump parse/plot/eval |
| `tests/prach/` | Log parse/plot |
| `docs/analysis/prach_source_analysis.md` | WBS 1.7 full source map |
| `docs/analysis/prach_response_source_analysis.md` | WBS 1.8 RAR source map |

---

## 13. Quick reference — environment variables

| Variable | Default | Meaning |
|----------|---------|---------|
| `OAI_PRACH_DUMP` | `0` | Master enable |
| `OAI_PRACH_DUMP_DIR` | `/tmp` | Output directory |
| `OAI_PRACH_DUMP_IQ` | `1` | Freq-domain `prach_buf` |
| `OAI_PRACH_DUMP_PDP` | `1` | Correlation PDP |
| `OAI_PRACH_DUMP_XU` | `1` | Reference Xu (TX ZC) |
| `OAI_PRACH_DUMP_METRICS` | `0` | 64 preamble peaks |
| `OAI_PRACH_DUMP_DETECTED_ONLY` | `0` | Only RA-detected occasions |
| `OAI_PRACH_DUMP_MAX` | `0` | Max records (`0` = unlimited) |

---

*Document version: 2026-06-15 — adds NR UE TX + DU RX source analysis (§3–4), packet/PDU flow (§5), tiered test/capture model (§6); consolidates PRACH capture, O-RU band79 customization, and E2E (`MODE_IDX=3`) operations.*
