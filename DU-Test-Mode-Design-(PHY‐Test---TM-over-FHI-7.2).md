# DU Test Mode Design (PHY-Test / TM over FHI 7.2)

Design reference for **Open5G-RAN** NR gNB **downlink test mode** on the O-DU: deterministic PHY patterns (`--phy-test`) over **O-RAN FHI 7.2** (eCPRI) to an **O-RU**, with optional **VSA** (vector signal analyzer) verification.

**Related docs:**

| Document | Topic |
|----------|--------|
| [gnb_test_mode_design.md](../gnb_test_mode_design.md) | Broader gNB TM design (sim + eCPRI) |
| [oai_tm3_1a_test_guide.md](../oai_tm3_1a_test_guide.md) | TM3.1a runbook |
| [oran_fronthaul_data_path_analysis.md](../oran_fronthaul_data_path_analysis.md) | DL IQ → eCPRI |
| [iq_symbol_scheduling.md](iq_symbol_scheduling.md) | Per-symbol eCPRI timing |
| [DU_gNB_PHY_Guide_Modulation_Coding_Rate_Matching.md](DU_gNB_PHY_Guide_Modulation_Coding_Rate_Matching.md) | LDPC / rate matching |

---

## 1. Purpose and scope

### 1.1 Goals

- Generate **repeatable NR downlink test waveforms** from the DU without full 5GC attach (no SMF, no PDU session, no real UE RRC).
- Deliver IQ over **FHI 7.2 / eCPRI** to a commercial **O-RU** for RF radiation or cabled measurement.
- Support **lab integration**: per-port RF check, 4×4 MIMO pattern (TM3.1 / TM3.1a style), alignment with **Keysight** reference waveforms.
- Provide a **single deploy path** (`deploy.sh` wizard, `MODE_IDX=2`) distinct from split E2E and monolithic SA E2E.

### 1.2 Out of scope

- Strict 3GPP TS 38.141 conformance certification (patterns are **integration/regression** unless validated against the standard).
- UL throughput / core data path (phy-test may schedule minimal UL; focus is DL TM).
- O-RU internal low-PHY implementation (treated as black box after eCPRI).

### 1.3 Test model labels (project)

| Label | Meaning in this repo | Typical antennas |
|-------|----------------------|------------------|
| **TM1.1** | Single-port PDSCH pattern | 1×1 |
| **TM3.1 / TM3.1a** | Multi-port / 4-layer MIMO DL pattern | 4×4 |
| **TM3.1p1 256-QAM** | TM3.1 with MCS 27, 256-QAM table | 4×4 |

Configs use filename convention: `*.gnb.*.tm.*.conf` (e.g. `000.gnb.sa.tm.band79.20mhz.51.fhi72.4x4.tm3p1.256qam.conf`).

---

## 2. Operating modes (`MODE_IDX`)

The DU is started by `oai-du.service` with behavior selected by `MODE_IDX` in `configs/gnb/env/oai_gnb_fhi72_env.conf`:

| `MODE_IDX` | Profile | Config file | `--phy-test` | Stack |
|------------|---------|-------------|--------------|-------|
| **1** | Split E2E | `du.conf` | No | `oai-gnb.target` (CU-CP + CU-UP + DU) |
| **2** | **Monolithic TM** | `gnb.conf` | **Yes** | `oai-gnb-env` + `oai-du` |
| **3** | Monolithic SA E2E | `gnb.conf` | No | `oai-gnb-env` + `oai-du` (+ AMF) |

**Test mode = `MODE_IDX=2`**, `DEPLOY_PROFILE=monolithic-tm`.

```56:57:configs/systemd/oai-du.service
       $BIN -O $CFG --thread-pool $TP --phy-test --uecap_file $UECAP \
            -m ${DU_PHYTEST_MCS:-27} -M ${DU_PHYTEST_BW:-51} ${DU_EXTRA_ARGS} --D 3; \
```

| CLI flag | Env / default | Role |
|----------|---------------|------|
| `--phy-test` | (always for MODE 2) | Enable phy-test MAC scheduler |
| `--uecap_file` | `UECAP_FILE` | UE capability XML (ports1/2/4) |
| `-m` | `DU_PHYTEST_MCS=27` | DL MCS index |
| `-M` | `DU_PHYTEST_BW=51` | DL bandwidth (PRBs) |
| `-l N` | `DU_EXTRA_ARGS` | DL MIMO layers (4×4 → `-l 4`) |
| `--D 3` | fixed in unit | TDD pattern index (DDSUU 2.5 ms) |

`deploy.sh` sets `DU_EXTRA_ARGS` and `UECAP_FILE` from the selected gNB template basename (`fhi72.4x4` → `uecap_ports4.xml`, `-l 4`).

---

## 3. High-level architecture

```mermaid
flowchart TB
    subgraph Deploy["Deploy / systemd"]
        ENV["oai-gnb-env.service<br/>DPDK, hugepages, VF"]
        PTP["ptp-master.service"]
        DU_SVC["oai-du.service<br/>MODE_IDX=2, --phy-test"]
    end

    subgraph DU["O-DU (nr-softmodem monolithic)"]
        MAC["MAC phy-test<br/>gNB_scheduler_phytest.c"]
        PHY["L1 DL PHY<br/>LDPC, scramble, QAM"]
        RU["RU thread<br/>fh_south_out"]
    end

    subgraph FHI["libxRAN / DPDK"]
        FILL["xran_fh_tx_send_slot<br/>buffer fill per slot"]
        TIM["xran_timing_source_thread<br/>~35.714 µs/symbol"]
        ECPRI["eCPRI U-plane TX"]
    end

    subgraph ORU["O-RU"]
        RF["IFFT + PA + Antennas"]
    end

    subgraph TE["Test equipment"]
        VSA["Keysight VSA / MXE"]
    end

    ENV --> DU_SVC
    PTP --> DU_SVC
    DU_SVC --> MAC --> PHY --> RU --> FILL
    FILL -.-> TIM --> ECPRI --> RF
    RF --> VSA
```

**Key split:** OAI fills frequency-domain IQ **per slot** (`south_out`); libxRAN transmits eCPRI **per symbol** on the PTP-driven timing thread (see [iq_symbol_scheduling.md](iq_symbol_scheduling.md)).

---

## 4. PHY-test MAC design

### 4.1 Concept

Normal gNB operation: scheduler waits for RRC attach, RA, dynamic UEs.  
**Phy-test:** one **preconfigured UE**; `nr_preprocessor_phytest()` allocates PDSCH (and optionally PUSCH) every eligible DL slot with fixed MCS/BW/layers from CLI (`-m`, `-M`, `-l`).

Entry: `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_phytest.c`

```42:51:sources/openairinterface5g-v26.w14/openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_phytest.c
/* schedules whole bandwidth for first user, all the time */
void nr_preprocessor_phytest(gNB_MAC_INST *mac, post_process_pdsch_t *pp_pdsch)
{
  ...
  if (!is_xlsch_in_slot(dlsch_slot_bitmap, dlsch_slot_modval, slot_period))
    return;
```

### 4.2 Differences vs normal mode

| Aspect | Normal (`MODE_IDX` 1/3) | Phy-test (`MODE_IDX` 2) |
|--------|-------------------------|-------------------------|
| UE setup | RRC / RA | Preconfigured UE in `mac_rrc_dl_handler.c` |
| Scheduler | `gNB_scheduler_*.c` | `nr_preprocessor_phytest()` |
| PRACH / RA | Scheduled | Skipped |
| MCS / BW | Dynamic | Fixed via `-m`, `-M` |
| HARQ | Enabled | Often disabled in TM conf (`disable_harq=1`) |
| 256-QAM | Policy-driven | Enabled when `mcsTableIdx=1` and MCS ≤ 27 (porting patch) |
| PDSCH TDA | Coreset-relative | **Full slot sym 0..13** when phy-test patch active (Keysight alignment) |

### 4.3 Porting patches (`__PORTING_TESTMODE__`)

Local OAI changes (tag `LATUAN 2026.05.21 __PORTING_TESTMODE__`) in:

- `gNB_scheduler_phytest.c` — 256-QAM MCS limit
- `gNB_scheduler_primitives.c` — DL 256-QAM table in phy-test
- `mac_rrc_dl_handler.c` — preconfigured UE, skip RA
- `nr_radio_config.c` — full-slot PDSCH TDA (when `#if 1` block enabled)

Rebuild `nr-softmodem` after changing these blocks.

---

## 5. Downlink data path (DU → O-RU)

### 5.1 L1 / L2 chain

```mermaid
flowchart LR
    A["NR_slot_indication"] --> B["gNB_dlsch_ulsch_scheduler"]
    B --> C["nr_preprocessor_phytest"]
    C --> D["PDSCH PDU<br/>MCS, PRB, layers"]
    D --> E["phy_procedures_gNB_TX"]
    E --> F["nr_dlsch_encoding<br/>LDPC + rate match"]
    F --> G["nr_generate_pdsch<br/>scramble + QAM"]
    G --> H["Precoding → txdataF_BF"]
    H --> I["ru_tx_func"]
    I --> J["oran_fh_if4p5_south_out"]
    J --> K["xran_fh_tx_send_slot"]
```

| Step | File / function |
|------|-----------------|
| Slot indication | `executables/nr-gnb.c` → `tx_func` |
| Phy-test schedule | `gNB_scheduler_phytest.c` |
| DL PHY | `openair1/SCHED_NR/phy_procedures_nr_gNB.c` |
| Coding | `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c` |
| PDSCH + mod | `openair1/PHY/NR_TRANSPORT/nr_dlsch.c` |
| FH south | `radio/fhi_72/oran_isolate.c` → `oaioran.c` |

### 5.2 Fronthaul (FHI 7.2)

```mermaid
sequenceDiagram
    participant L1 as ru_thread / L1_tx
    participant OAI as xran_fh_tx_send_slot
    participant BUF as xRAN IQ buffers
    participant TIM as xran_timing_source_thread
    participant NIC as DPDK TX
    participant RU as O-RU

    Note over L1: sl_ahead slots before OTA RX
    L1->>OAI: south_out (per slot)
    OAI->>BUF: BFP compress, per eAxC/sym/PRB

    loop Each symbol ~35.714 µs (μ=1)
        TIM->>BUF: xran_process_tx_sym (T1a advance)
        TIM->>NIC: eCPRI mbufs
        NIC->>RU: Ethernet
    end
```

Timing thread is started from `xran_open()` → `rte_eal_remote_launch(xran_timing_source_thread, ...)` (`xran_main.c`), typically when `dpdk_port == 0`.

### 5.3 O-RU and VSA

1. O-RU: eCPRI RX → decompress → IFFT + CP → RF (4 eAxC for 4×4).
2. VSA: capture at configured center frequency; demod NR PDSCH; measure EVM, power, spectrum.

Reference air interface (band79 TM config):

| Parameter | Value |
|-----------|--------|
| Band | n79 |
| Center / SSB | 4770 MHz (`absoluteFrequencySSB = 718000`) |
| SCS | 30 kHz |
| PRB | 51 (~20 MHz) |
| TDD | DDSUU (`--D 3`) |
| MCS | 27 (256-QAM) |
| Layers | 4 (`-l 4`) |
| PCI | 1 |

Aligned with Keysight waveform reference noted in TM config (`4770.20Mhz.ddsuu.dl.scp`).

---

## 6. Configuration model

### 6.1 Template files

| File | Use |
|------|-----|
| `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.4x4.tm3p1.256qam.conf` | 4×4 TM, 256-QAM, band79 51 PRB |
| `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam.conf` | 1×1 TM |
| `configs/gnb/env/oai_gnb_fhi72_env.conf` | DPDK, NUMA, `MODE_IDX`, phy-test CLI defaults |

### 6.2 Key `gnb.conf` knobs (TM)

| Section | Parameters |
|---------|------------|
| MIMO | `pdsch_AntennaPorts_N1/XP`, `maxMIMO_layers=4`, `RUs.nb_tx/nb_rx=4` |
| MCS | `mcs_table` index 1 (256-QAM), `force_256qam_off=0` |
| HARQ | `disable_harq=1` (stable TM, no reTX TBS mismatch) |
| Frequency | `absoluteFrequencySSB`, `dl_absoluteFrequencyPointA`, band 79 |
| TDD | `tdd-UL-DL-ConfigurationCommon` (DDSUU) |
| FHI 7.2 | `fhi_72`: `dpdk_devices`, `ru_addr`, `vlan_tag`, `T1a_up`, `Ta4`, `iq_width` |

### 6.3 Environment (`oai_gnb_fhi72_env.conf`)

```text
DEPLOY_PROFILE=monolithic-tm
MODE_IDX=2
DU_PHYTEST_MCS=27
DU_PHYTEST_BW=51
DU_EXTRA_ARGS=-l 4          # set by deploy.sh for 4×4 templates
UECAP_FILE=/etc/oai-gnb/conf/uecap_ports4.xml
GNB_CONF=/etc/oai-gnb/conf/gnb.conf
DU_NUMA_NODE=1
THREAD_POOL=23,24,25,26
```

### 6.4 CPU / DPDK map (example 4×4 TM)

| Role | Core (example) |
|------|----------------|
| FHI system | 16 |
| FHI IO | 17 |
| xRAN workers | 18–19 |
| L1 TX | 20 |
| L1 RX | 21 |
| RU thread | 22 |
| MAC pool | 23–26 |

Sync with `isolcpus` and `fhi_72` section in `gnb.conf`.

---

## 7. Deploy and runtime flow

### 7.1 Install wizard (`deploy.sh`)

```text
sudo ./scripts/gnb/deploy.sh install
  → mode 2 (tm) → select band79 51 PRB TM template
  → copies to gnb.conf, sets MODE_IDX=2, DU_EXTRA_ARGS, UECAP_FILE
```

### 7.2 Service start order

```text
oai-gnb-env.service   (DPDK bind, hugepages, VF)
ptp-master.service    (S-plane / PHC discipline)
oai-du.service        (nr-softmodem --phy-test)
```

Split E2E also starts CU-CP/CU-UP; **monolithic TM does not require CU** for DL waveform generation (local RRC inside monolithic binary).

### 7.3 Preconditions

| Check | Requirement |
|-------|-------------|
| PTP O-RU | `sync-state = LOCKED` (e.g. \|offset\| < 100 ns × 30 samples) |
| PTP O-DU | `ptp4l` + `phc2sys` locked before FH traffic |
| M-plane | Carriers READY, uplane configured (if `OAI_MPLANE` build) |
| DPDK | VF bound, `dpdk_devices` / `ru_addr` match lab |

After PTP lock: M-plane carrier activation → `transport_init` → `xran_open` → timing thread → `nr-softmodem` slot sync via RX callback (`oai_xran_fh_rx_callback`, `rx_sym == 7`).

---

## 8. Verification and debug

### 8.1 Layer checks

| Layer | Method |
|-------|--------|
| eCPRI | Mirror/tap NIC; filter eCPRI type 0; decode `symbId`, ~35.714 µs spacing |
| DU logs | `/var/log/oai-gnb/du.log`; no frame/slot jump |
| Stats | `nrL1_stats.log`: `tx_fhaul`, `DLSCH encoding`, `feptx_total` |
| RF | VSA: SSB lock → PDSCH EVM / constellation |

### 8.2 Common pitfalls

| Issue | Cause |
|-------|--------|
| No eCPRI on host `tcpdump` | DPDK owns NIC — use mirror or `OAI_ECPRI_TS_DUMP` |
| Symbol gap ≠ 35 µs | Wrong packet pair, async DPDK drain, or TDD guard symbol — see [iq_symbol_scheduling.md](iq_symbol_scheduling.md) |
| Frame jump | DU/RU PTP not aligned |
| HARQ / TBS errors | Use `disable_harq=1`; avoid mixed-slot `-D` without patch |
| 256-QAM fail | Rebuild with `__PORTING_TESTMODE__` patches; MCS ≤ 27 |

### 8.3 Simulation alternative

Same phy-test MAC over **rfsimulator** (no O-RU): `scripts/gnb/sim/deploy_gnb_sim.sh`, configs under `configs/gnb/sim/`. See [gnb_test_mode_design.md](../gnb_test_mode_design.md).

---

## 9. Software component map

```mermaid
flowchart TB
    subgraph Scripts
        DEPLOY["scripts/gnb/deploy.sh"]
        ENVSH["scripts/gnb/env/oai_gnb_env.sh"]
        DPDK["scripts/gnb/dpdk_manager.sh"]
    end

    subgraph Systemd
        DU_UNIT["configs/systemd/oai-du.service"]
        ENV_UNIT["oai-gnb-env.service"]
    end

    subgraph OAI
        SOFT["nr-softmodem"]
        PHYTEST["gNB_scheduler_phytest.c"]
        FHI72["radio/fhi_72/*"]
    end

    subgraph xRAN
        XRAN["o-du-phy-oran_f_release_v1.0/fhi_lib"]
    end

    DEPLOY --> DU_UNIT
    ENVSH --> ENV_UNIT
    DU_UNIT --> SOFT
    SOFT --> PHYTEST
    SOFT --> FHI72 --> XRAN
```

---

## 10. File index

| Path | Role |
|------|------|
| `docs/analysis/design_du_testmode.md` | This document |
| `configs/gnb/*.tm.*.conf` | TM gNB profiles |
| `configs/gnb/env/oai_gnb_fhi72_env.conf` | MODE_IDX, phy-test defaults |
| `configs/systemd/oai-du.service` | `--phy-test` launch |
| `scripts/gnb/deploy.sh` | Install wizard, TM profile selection |
| `scripts/gnb/env/oai_gnb_env.sh` | DPDK / hugepages / RT tuning |
| `scripts/gnb/dpdk_manager.sh` | DPDK bind helpers |
| `openair2/.../gNB_scheduler_phytest.c` | Phy-test scheduler |
| `radio/fhi_72/oran_isolate.c` | `transport_init`, south_out |
| `radio/fhi_72/oaioran.c` | `xran_fh_tx_send_slot`, RX sync |
| `radio/fhi_72/oran-init.c` | `oai_oran_initialize` → `xran_open` |
| `sources/o-du-phy-oran_f_release_v1.0/fhi_lib/lib/src/xran_main.c` | Timing thread, eCPRI TX |

---

## 11. Summary

| Item | Design choice |
|------|----------------|
| **Enable test mode** | `MODE_IDX=2`, `nr-softmodem --phy-test` |
| **Pattern** | Fixed DL scheduler + CLI `-m/-M/-l/--D` |
| **Transport** | FHI 7.2: slot buffer fill (OAI) + symbol eCPRI TX (xRAN) |
| **Config** | Monolithic `gnb.conf` TM templates + `oai_gnb_fhi72_env.conf` |
| **Measurement** | O-RU RF → VSA (4770 MHz, 51 PRB, MCS 27, 4-layer) |
| **Timing** | PTP locked on DU and RU before carriers and `nr-softmodem` |

---

*Open5G-RAN DU test mode design. Paths relative to repository root.*
