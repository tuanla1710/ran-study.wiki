# DL U-plane / C-plane Packet Formation — Source-Code Analysis (O-DU)

> Intel xRAN FHI v1.9 + OAI FHI72 integration  
> Scope: Downlink path from MAC bit data to eCPRI on Ethernet wire  
> Codebase: `/home/oran/latuan/build/original/open5g-ran-core`

---

## 1. Overview

Two independent packet producers run off the same PTP/OTA timing grid:

| Plane | eCPRI msg type | Purpose | Send window |
|-------|----------------|---------|-------------|
| **C-plane** | `0x02` RT_CONTROL | Section descriptors (RB range, beam, compression) | `T1a_max_cp_dl` … `T1a_min_cp_dl` before OTA |
| **U-plane** | `0x00` IQ_DATA | IQ payload per section | `T1a_max_up` … `T1a_min_up` before OTA |

**Critical fact:** U/C-plane frames carry **no transmit timestamp** — only logical `frame/subframe/slot/symbol`. On-wire timing is determined by **when the timing thread fires callbacks** relative to PTP/OTA.

There is **no** function named `xran_cplane_send`. C-plane send path:

```
tx_cp_dl_cb() → xran_cp_create_and_send_section() → send_cpmbuf2ring() → xran_ethdi_mbuf_send_cp()
```

---

## 2. Thread Map — Who Schedules / Pushes What

| Layer | Function | Thread / Core | Role |
|-------|----------|---------------|------|
| MAC → PHY | `nr_generate_pdsch()` | **OAI L1 worker** (`phy_procedures_nr_gNB.c`) | MAC bits → RE-mapped freq IQ (`txdataF`) |
| PHY → BF IQ | `nr_feptx_prec()` | **RU thread** (`ru_tx_func`, `nr-ru.c:745`) | Precoding → `txdataF_BF[]` |
| IQ → xRAN buffer | `xran_fh_tx_send_slot()` | **RU thread** (via `fh_south_out`) | Format/BFP IQ → `src[]`; PRB map → `srccp[]` |
| OTA tick | `xran_timing_source_thread()` | **`timing_core`** (`fh_main_poll`) | PTP poll every symbol → `sym_ota_cb()` |
| Slot advance | `tti_ota_cb()` | **`timing_core`** (sym 0 in `sym_ota_cb`) | Advance `xran_lib_ota_tti[]`, arm PHY callback |
| CP schedule | `xran_timer_arm_cp_dl()` | **`timing_core`** (arms timer at T1a window) | Schedules `tx_cp_dl_cb` on CP worker core |
| CP build+send | `tx_cp_dl_cb()` → `xran_cp_create_and_send_section()` | **CP worker** (`fh_cp_gen`, via `rte_timer_manage`) | Build C-plane → `send_cpmbuf2ring()` |
| UP schedule | `xran_process_tx_sym()` | **`timing_core`** (every symbol in `sym_ota_cb`) | Compute OTA offset, call `tx_sym_gen_func` |
| UP build+send | `xran_process_tx_sym_cp_on_opt()` | **`timing_core`** or **`fh_tx_gen`** worker | Build U-plane → `send_upmbuf2ring()` |
| Eth TX drain | `process_dpdk_io_tx()` | **`fh_eth_tx`** worker | `tx_ring[vf]` → `rte_eth_tx_burst()` → NIC |

Worker layout (6-worker O-DU) is configured in `xran_main.c:2832+`:

| Worker | Thread name | `task_func` |
|--------|-------------|-------------|
| timing_core | `fh_main_poll` | `xran_timing_source_thread()` |
| worker 0 | `fh_rx_bbdev` | `ring_processing_func()` |
| worker 1 | `fh_eth_tx` | `process_dpdk_io_tx()` |
| worker 2 | `fh_cp_gen` | `xran_dl_pkt_ring_processing_func()` |
| worker 3–4 | `fh_tx_gen` | `xran_dl_pkt_ring_processing_func()` |

Core assignment via `xran_schedule_to_worker()` (`xran_main.c:433`).

---

## 3. End-to-End Layer Diagram (MAC → Wire)

```mermaid
flowchart TB
    subgraph MAC_L2["OAI L2 — MAC"]
        MAC["MAC scheduler\nDL TTI + TX data (FAPI)"]
    end

    subgraph PHY_L1["OAI L1 — PHY"]
        PDSCH["nr_generate_pdsch()\nphy_procedures_nr_gNB.c:290\nbits → RE → txdataF"]
        PREC["nr_feptx_prec()\nnr_ru_procedures.c:145\nprecoding → txdataF_BF"]
    end

    subgraph RU_TH["OAI RU thread — ru_tx_func() nr-ru.c:745"]
        SOUTH["oran_fh_if4p5_south_out()\noran_isolate.c:277"]
        TXSLOT["xran_fh_tx_send_slot()\noaioran.c:511\nhtons / BFP → src[] buffer\nPRB map → srccp[]"]
    end

    subgraph TIMING["xRAN timing thread — xran_timing_source_thread()\nxran_main.c:1490  core=timing_core"]
        POLL["poll_next_tick()\nxran_timer.c:182"]
        SYMCB["sym_ota_cb()\nxran_main.c:401"]
        TTI["tti_ota_cb()  @ sym=0\nxran_main.c:489"]
        ARMDL["sym_cb_list → xran_timer_arm_cp_dl()\nxran_cb_proc.c:66"]
        UPTX["xran_process_tx_sym()\nxran_tx_proc.c:2055"]
    end

    subgraph CP_WKR["CP worker — fh_cp_gen\nxran_dl_pkt_ring_processing_func()\nrte_timer_manage()"]
        CPDL["tx_cp_dl_cb()\nxran_main.c:670"]
        CPBUILD["xran_cp_create_and_send_section()\nxran_cp_proc.c:249\nxran_prepare_ctrl_pkt() cp_api.c:1941"]
        CPSEND["send_cpmbuf2ring()\n→ xran_ethdi_mbuf_send_cp() ethdi.c:117"]
    end

    subgraph UP_BUILD["U-plane build — tx_sym_gen_func\ncp_on_opt / cp_on_ring"]
        UPOPT["xran_process_tx_sym_cp_on_opt()\nxran_tx_proc.c:1338\nsection DB + src[] IQ"]
        UPSEND["send_upmbuf2ring()\n→ xran_ethdi_mbuf_send() ethdi.c:105"]
    end

    subgraph ETH_TX["Eth TX worker — fh_eth_tx\nprocess_dpdk_io_tx() ethdi.c:760"]
        RING["xran_tx_from_ring()\ntx_ring[vf]"]
        NIC["rte_eth_tx_burst() → eCPRI wire"]
    end

    MAC --> PDSCH --> PREC --> SOUTH --> TXSLOT
    TXSLOT -->|"IQ in src[]\nPRB map in srccp[]"| TIMING

    POLL --> SYMCB
    SYMCB -->|"sym=0"| TTI
    SYMCB --> ARMDL
    SYMCB --> UPTX

    ARMDL -->|"rte_timer on CP core"| CPDL --> CPBUILD --> CPSEND
    UPTX --> UPOPT --> UPSEND

    CPSEND --> RING
    UPSEND --> RING
    RING --> NIC
```

---

## 4. Timing / Scheduling Sequence (Per Symbol, Per Slot)

```mermaid
sequenceDiagram
    participant PTP as PTP / HW clock
    participant T as timing_core<br/>xran_timing_source_thread
    participant S as sym_ota_cb
    participant CPw as CP worker<br/>rte_timer_manage
    participant UP as xran_process_tx_sym
    participant Eth as fh_eth_tx<br/>process_dpdk_io_tx

    loop every symbol period
        PTP->>T: poll_next_tick()
        T->>S: sym_ota_cb(port)
        alt symbol == 0
            S->>S: tti_ota_cb() — advance xran_lib_ota_tti
        end
        S->>S: sym_cb_list — xran_timer_arm_cp_dl(T1a_cp_dl window)
        S->>UP: xran_process_tx_sym() — T1a_up window
        UP->>UP: tx_sym_gen_func → build U-plane mbuf
        UP->>Eth: send_upmbuf2ring → tx_ring[vf]
    end

    loop CP worker loop
        CPw->>CPw: rte_timer_manage()
        CPw->>CPw: tx_cp_dl_cb() fires
        CPw->>CPw: xran_cp_create_and_send_section()
        CPw->>Eth: send_cpmbuf2ring → tx_ring[vf]
    end

    loop Eth TX worker loop
        Eth->>Eth: xran_tx_from_ring()
        Eth->>Eth: rte_eth_tx_burst() → wire
    end
```

**Scheduling rules (from `xran_cb_proc.c`):**

- C-plane DL armed at **`T1a_max_cp_dl` … `T1a_min_cp_dl`** relative to OTA (`xran_timing_create_cbs`, lines 274–316).
- U-plane DL sent **`T1a_max_up` before OTA** via `sym_up` offset (line 271, `xran_tx_proc.c:2091`).
- C-plane is always sent **before** U-plane: `delay_cp2up = T1a_max_cp_dl - T1a_max_up` (line 267).

---

## 5. C-plane Packet Formation (DL)

```mermaid
flowchart LR
    subgraph INPUT["Input — already in xRAN buffers"]
        PRB["srccp[] PRB map\nsFrontHaulTxPrbMapBbuIoBufCtrl"]
    end

    subgraph BUILD["tx_cp_dl_cb → xran_cp_create_and_send_section()"]
        A1["Derive frame/subframe/slot from tti"]
        A2["generate_cpmsg_dlul()\nxran_common.c:1310\nsectionType=1, startPrbc, numPrbc, beam"]
        A3["xran_prepare_ctrl_pkt()\nxran_cp_api.c:1941"]
        A4["xran_build_ecpri_hdr()\ntransport.c:152\nmsg=0x02 RT_CONTROL"]
        A5["xran_append_radioapp_header()\nxran_cp_api.c:1856"]
        A6["xran_append_control_section()\n+ section extensions ext1/4/9/11"]
        A7["rte_pktmbuf_prepend(Ethernet hdr)"]
    end

    subgraph SEND["Push to wire path"]
        B1["send_cpmbuf2ring()\nxran_cp_proc.c:702"]
        B2["xran_ethdi_mbuf_send_cp()\n+ VLAN ethertype 0xAEFE"]
        B3["xran_enqueue_mbuf(tx_ring[vf])"]
        B4["xran_cp_add_section_info()\n→ section DB for U-plane match"]
    end

    PRB --> A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7 --> B1 --> B2 --> B3
    B3 --> B4
```

**Wire format (C-plane):**

```
[Eth DA/SA][VLAN 802.1Q][eCPRI hdr 0x02][xtc_id eAxC][seq_id][radioapp sect hdr][control section(s)][extensions]
```

---

## 6. U-plane Packet Formation (DL)

```mermaid
flowchart LR
    subgraph INPUT["Input"]
        IQ["src[] IQ buffer\n(already htons/BFP from xran_fh_tx_send_slot)"]
        SECDB["section DB\n(from C-plane xran_cp_add_section_info)"]
    end

    subgraph BUILD["xran_process_tx_sym → tx_sym_gen_func"]
        B1["XranOffsetSym(sym_up, ota_sym)\n→ frame/slot/sym for packet"]
        B2["xran_process_tx_sym_cp_on_opt()\ntx_proc.c:1338"]
        B3["For each section in DB:\nattach extbuf / alloc mbuf"]
        B4["Write eCPRI hdr 0x00\nradio_app_common_hdr\nframe/subframe/slot/symb_id"]
        B5["data_section_hdr\nstartPrbu, numPrbu, sectionId"]
        B6["IQ payload from src[]\n(compressed or raw)"]
    end

    subgraph SEND["Push"]
        C1["send_upmbuf2ring()\nor xran_enqueue_mbuf(tx_ring)"]
        C2["process_dpdk_io_tx()\nrte_eth_tx_burst"]
    end

    IQ --> B2
    SECDB --> B2
    B1 --> B2 --> B3 --> B4 --> B5 --> B6 --> C1 --> C2
```

**Alternative path (multi-worker / ring offload):**

- `tx_sym_gen_func = xran_process_tx_sym_cp_on_ring` → enqueue to `up_dl_pkt_gen_ring`
- `fh_tx_gen` worker: `xran_dl_pkt_ring_processing_func()` → `xran_pkt_gen_process_ring()` → `xran_process_tx_sym_cp_on_opt()` (`xran_main.c:2343–2325`)

---

## 7. Two-Phase Model: Data Prep vs Packet Send

```mermaid
gantt
    title DL slot timeline (source-driven, not to scale)
    dateFormat X
    axisFormat %s

    section RU thread (OAI)
    xran_fh_tx_send_slot — IQ to src[]     :a1, 0, 3
    section timing_core
    tti_ota_cb @ sym0                       :a2, 3, 1
    xran_timer_arm_cp_dl @ T1a_cp          :a3, 4, 1
    xran_process_tx_sym @ T1a_up            :a4, 6, 2
    section CP worker
    tx_cp_dl_cb — C-plane send             :crit, a5, 5, 2
    section fh_eth_tx
    process_dpdk_io_tx — NIC burst         :a6, 5, 4
```

| Phase | When | Thread | What happens |
|-------|------|--------|--------------|
| **Data prep** | DL slot, after PHY TX | RU thread | Bits mapped to `txdataF_BF`; copied/compressed into xRAN `src[]` |
| **C-plane send** | `T1a_cp_dl` window before OTA | CP worker (DPDK timer) | Section descriptors on wire; section DB updated |
| **U-plane send** | `T1a_up` window before OTA | timing_core (or fh_tx_gen) | IQ mbuf on wire, matched to C-plane section id |
| **Wire push** | Continuous loop | fh_eth_tx | Drain `tx_ring` → NIC |

---

## 8. DL Source-Code Trace — Stage by Stage

### Stage 0 — MAC bit data → frequency-domain IQ

Input is **frequency-domain, beamformed IQ** in OAI's `ru->txdataF_BF[ant][sym*fftsize]`:

```
MAC scheduler (FAPI DL TTI)
  → nr_generate_pdsch()          phy_procedures_nr_gNB.c:290   bits → RE → txdataF
  → nr_feptx_prec()              nr_ru_procedures.c:145        precoding → txdataF_BF
```

xRAN does **not** see raw MAC bits — only freq-domain IQ after PHY processing.

### Stage 1 — PHY → xRAN shared buffers

```
ru_tx_func()                     nr-ru.c:745
  → oran_fh_if4p5_south_out()    oran_isolate.c:277
  → xran_fh_tx_send_slot()       oaioran.c:511
```

Per DL antenna / symbol / PRB element (`oaioran.c:578–741`):

1. Resolve beam index → `pRbElm->nBeamIndex`
2. Copy IQ from `txdataF_BF` into xRAN `src[]` buffer:
   - `XRAN_COMPMETHOD_NONE` → `htons()` byte swap, `payload_len = numRB * N_SC * 4`
   - `XRAN_COMPMETHOD_BLKFLOAT` → `xranlib_compress_avx512()` / `armral_bfp_compression()`
3. Record `p_sec_desc->iq_buffer_offset / iq_buffer_len`

**No packet exists yet** — only FE ring buffers (`src` = U-plane IQ, `srccp` = PRB map).

### Stage 2 — Timing thread arms send

```
xran_timing_source_thread()      xran_main.c:1490   (timing_core, PTP-aligned)
  → poll_next_tick()             xran_timer.c:182   (every symbol period)
  → sym_ota_cb()                 xran_main.c:401
       @ sym=0 → tti_ota_cb()    xran_main.c:489   (advance xran_lib_ota_tti)
       → sym_cb_list → xran_timer_arm_cp_dl()      (arm CP timer at T1a_cp_dl)
       → xran_process_tx_sym()  xran_tx_proc.c:2055 (U-plane at T1a_up)
```

### Stage 3 — C-plane packet formation

```
tx_cp_dl_cb()                              xran_main.c:670        (CP worker, DPDK timer)
  → xran_cp_create_and_send_section()      xran_cp_proc.c:249
       → generate_cpmsg_dlul()             xran_common.c:1310
       → xran_prepare_ctrl_pkt()           xran_cp_api.c:1941
            → xran_build_ecpri_hdr()        xran_transport.c:152   msg=0x02
            → xran_append_radioapp_header() xran_cp_api.c:1856
            → xran_append_control_section() xran_cp_api.c:1718
            → xran_append_section_extensions()
       → send_cpmbuf2ring()                xran_cp_proc.c:702
            → xran_ethdi_mbuf_send_cp()    ethdi.c:117
            → xran_cp_add_section_info()   (section DB for U-plane correlation)
```

### Stage 4 — U-plane packet formation

```
xran_process_tx_sym()                      xran_tx_proc.c:2055    (timing_core)
  → tx_sym_gen_func()                        (cp_on_opt / cp_on_dispatch_opt / cp_on_ring)
  → xran_process_tx_sym_cp_on_opt()         xran_tx_proc.c:1338
       For each section in section DB:
         → attach extbuf / alloc mbuf
         → write eCPRI hdr 0x00 + radio_app_common_hdr + data_section_hdr + IQ
       → send_upmbuf2ring()                 xran_common.c:1274
            → xran_ethdi_mbuf_send()        ethdi.c:105
```

Core builder for single-section path:

```
send_symbol_ex()                           xran_common.c:1181
  → xran_prepare_iq_symbol_portion()        xran_up_api.c:482
       → xran_build_ecpri_hdr_ex()           xran_up_api.c:110    msg=0x00
       → build_application_layer()           xran_up_api.c:158    frame/slot/sym
       → build_section_hdr()                 xran_up_api.c:182
       → build_compression_hdr()             xran_up_api.c:288    (if dynamic)
```

### Stage 5 — eCPRI / Ethernet egress

```
send_cpmbuf2ring / send_upmbuf2ring
  → xran_ethdi_mbuf_send[_cp]()             ethdi.c:105/117
       → xran_add_eth_hdr_vlan()             ethdi.c:111          ethertype 0xAEFE
       → xran_enqueue_mbuf(tx_ring[vf])     ethernet.h:93

process_dpdk_io_tx()                         ethdi.c:760          (fh_eth_tx worker)
  → xran_tx_from_ring()
  → rte_eth_tx_burst() → NIC → wire
```

---

## 9. Wire Frame Layout

```
| Ethernet (DA/SA) | VLAN (802.1Q) | eCPRI common hdr | eCPRI xtc_id | eCPRI seq_id | <plane-specific> |

C-plane: <plane-specific> = radioapp section-type-1 hdr + control section(s) + extensions
U-plane: <plane-specific> = radio_app_common_hdr + data_section_hdr [+ compr_hdr] + IQ payload

eCPRI msg type: 0x00 = IQ data (U-plane), 0x02 = RT control (C-plane)
EtherType: 0xAEFE (XRAN_ETHER_TYPE)
```

---

## 10. Key Source Entry Points

| Step | File : Line |
|------|-------------|
| RU calls fronthaul | `nr-ru.c:760` `ru->fh_south_out()` |
| OAI → xRAN IQ copy | `oaioran.c:511` `xran_fh_tx_send_slot()` |
| OTA symbol tick | `xran_main.c:1490` `xran_timing_source_thread()` |
| Per-symbol dispatch | `xran_main.c:401` `sym_ota_cb()` |
| Slot boundary | `xran_main.c:489` `tti_ota_cb()` |
| C-plane TX callback | `xran_main.c:670` `tx_cp_dl_cb()` |
| C-plane build+send | `xran_cp_proc.c:249` + `:702` `send_cpmbuf2ring()` |
| U-plane TX per symbol | `xran_tx_proc.c:2055` `xran_process_tx_sym()` |
| U-plane build | `xran_tx_proc.c:1338` `xran_process_tx_sym_cp_on_opt()` |
| U-plane packet builder | `xran_up_api.c:482` `xran_prepare_iq_symbol_portion()` |
| Timing window setup | `xran_cb_proc.c:173` `xran_timing_create_cbs()` |
| Eth egress | `ethdi.c:760` `process_dpdk_io_tx()` |
| Callback registration | `xran_main.c:4077` `xran_register_cb_mbuf2ring()` |

---

## 11. send_cpmbuf2ring / send_upmbuf2ring

Function pointers in `struct xran_device_ctx` (`xran_dev.h:282–283`):

```c
xran_ethdi_mbuf_send_fn send_cpmbuf2ring;  // C-plane → tx_ring
xran_ethdi_mbuf_send_fn send_upmbuf2ring;  // U-plane → tx_ring
```

Default binding at `xran_open()` (`xran_main.c:3940–3943`):

```c
send_cpmbuf2ring = xran_ethdi_mbuf_send_cp;
send_upmbuf2ring = xran_ethdi_mbuf_send;
```

Both add Ethernet/VLAN header and enqueue to `tx_ring[vf]`. Override via `xran_register_cb_mbuf2ring()` between `xran_init` and `xran_open` (for emulator/test hooks).

---

## 12. Debug Note — Mirror vs Keysight Timing

Mirror/SPAN capture **cannot validate** O-RAN 7.2x timing because:

1. U/C-plane frames carry **no timestamp** — only logical grid position.
2. Mirror path adds variable delay/jitter (µs scale = same as T1a/Ta4 margins).
3. Capture clock must be PTP-slaved to the same GM as the DU.

Keysight DU emulator passes because it timestamps the **live link** with PTP-locked hardware against the shared grandmaster.

**Fix:** use PTP-synced inline TAP + hardware timestamping, not SPAN/mirror.

---

## 13. Related Docs in Repo

| File | Content |
|------|---------|
| `docs/front_hault_uplane_cplane_tx_rx.md` | Full U/C-plane TX/RX reference + §9 DL trace |
| `docs/oran_fronthaul_data_path_analysis.md` | End-to-end data path analysis |
