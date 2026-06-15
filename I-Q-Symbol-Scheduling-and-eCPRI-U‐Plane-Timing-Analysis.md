# I/Q Symbol Scheduling and eCPRI U-Plane Timing Analysis

**Purpose:** Debug timing between two consecutive eCPRI **U-plane** (IQ) symbols when the measured gap is **not ~35 µs**.

**Context:** Open5G-RAN / OAI gNB with O-RAN FHI 7.2 (`fhi_72` + Intel libxRAN). Typical deployment: μ=1 (30 kHz SCS), slot = 500 µs, 14 symbols/slot.

**Related docs:** [DU_gNB_PHY_Guide_Modulation_Coding_Rate_Matching.md](DU_gNB_PHY_Guide_Modulation_Coding_Rate_Matching.md), [oran_fronthaul_data_path_analysis.md](../oran_fronthaul_data_path_analysis.md)

---

## 1. Problem Statement

At the eCPRI interface, two consecutive **DL U-plane** packets for the **same eAxC** with consecutive `symbId` values are expected to be spaced by approximately:

| Numerology (μ) | SCS | Slot duration | Symbols/slot | **Symbol interval (xRAN timer)** |
|----------------|-----|---------------|--------------|----------------------------------|
| 0 | 15 kHz | 1000 µs | 14 | **71.428 µs** (71428/71429 ns) |
| **1** | **30 kHz** | **500 µs** | **14** | **35.714 µs** (35714/35715 ns) |
| 2 | 60 kHz | 250 µs | 14 | (timer not fully supported in xRAN) |
| 3 | 120 kHz | 125 µs | 14 | **8.928 µs** (8928/8929 ns) |

> **Important:** The correct reference for μ=1 is **35.714 µs**, not exactly **35.0 µs**. Rounding to 35 µs alone can make a healthy system look “wrong” by ~714 ns per symbol (~20 µs over a full slot).

If capture shows gaps such as **0–5 µs**, **50–100 µs**, **71 µs**, or **missing symbols**, the cause is usually **measurement method**, **async TX drain**, **intra-symbol bursts**, or **TDD/guard symbols** — not OAI PHY `feptx`.

---

## 2. Architecture: Two Decoupled Stages

FHI 7.2 splits **IQ buffer fill** (OAI) from **wire scheduling** (libxRAN). This is the most common source of confusion when correlating eCPRI timestamps with OAI slot processing.

```mermaid
flowchart TB
    subgraph OAI["OAI PHY (slot-based, sl_ahead early)"]
        L1TX["L1_tx_thread → tx_func"]
        PHYTX["phy_procedures_gNB_TX"]
        RUTX["ru_tx_func → nr_feptx_ofdm"]
        SOUTH["oran_fh_if4p5_south_out()"]
        FILL["xran_fh_tx_send_slot()<br/>writes IQ into xRAN src[] buffers"]
        L1TX --> PHYTX --> RUTX --> SOUTH --> FILL
    end

    subgraph XRAN["libxRAN (symbol-based, PTP-driven)"]
        TIMER["xran_timing_source_thread"]
        POLL["poll_next_tick(500µs/14)"]
        SYM["sym_ota_cb()"]
        TXSYM["xran_process_tx_sym()"]
        RING["send_upmbuf2ring()"]
        IO["process_dpdk_io → rte_eth_tx_burst()"]
        TIMER --> POLL --> SYM --> TXSYM --> RING --> IO
    end

    FILL -.->|"buffers only, no wire send"| TXSYM
    IO -->|"eCPRI U-plane"| ECPRI["eCPRI capture point"]
```

| Stage | When | What moves | Sets wire cadence? |
|-------|------|------------|------------------|
| **A. Buffer fill** | `sl_ahead` slots before OTA RX | Frequency-domain IQ → xRAN `src[]` | **No** |
| **B. Symbol TX** | Every ~35.714 µs (μ=1) | eCPRI mbuf → DPDK NIC | **Yes** |

From `radio/fhi_72/README.md`:

> For PDSCH, `oran_fh_if4p5_south_out()` calls `xran_fh_tx_send_slot()` that optionally compresses IQ data, then **writes it into IQ buffers of xran**.

Wire transmission is driven by the xRAN timing thread, not by `south_out`.

---

## 3. Symbol Timer (Authoritative Wire Cadence)

### 3.1 TTI and symbol interval

```70:77:sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_frame_struct.c
// TTI interval in us (slot duration)
static uint16_t nTtiInterval[4] =
{
    1000,    // mu = 0
    500,     // mu = 1
    250,     // mu = 2
    125     // mu = 3
};
```

Fine-tuning alternates two nanosecond values so 14 symbols sum exactly to one slot:

```77:84:sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_timer.c
static long fine_tuning[5][2] =
{
    {71428L, 71429L},  /* mu = 0 */
    {35714L, 35715L},  /* mu = 1 */
    ...
};
```

**μ=1 math:**

```
symbol_ns = slot_us × 1000 / 14 = 500 × 1000 / 14 ≈ 35714.29 ns
         ≈ 35.714 µs (alternating 35714 and 35715 ns)
```

xRAN uses **uniform 1/14 slot** ticks. 3GPP normal CP has slightly unequal per-symbol lengths (longer CP on symbol 0); the fronthaul timer does **not** model per-symbol CP variation.

### 3.2 Timing thread loop

```1577:1597:sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_main.c
        int64_t delta = poll_next_tick(interval_us*1000L/N_SYM_PER_SLOT, &tUsed);
        ...
        if (likely(XRAN_RUNNING == xran_if_current_state)) {
            ...
                            sym_ota_cb(&p_dev_ctx_run->sym_timer, p_dev_ctx_run, &tUsed);
                            xran_lib_ota_sym[xran_port_id]++;
```

`poll_next_tick()` sleeps/spins on **`CLOCK_REALTIME`** (PTP-disciplined). On overrun it increments `timer_missed_sym`:

```216:218:sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_timer.c
        if (unlikely(labs(delta) > tm_threshold_low)) {
            print_dbg("poll_next_tick exceed 2 symbols threshold with delta:%ld(ns), used_tick:%ld(tick) \n", delta, used_tick);
            pCnt->timer_missed_sym++;
```

At startup, xRAN logs:

```
TTI interval 500 [us]
Start U-plane DL <T1a_max_up> us before OTA [offset in sym <sym_up>]
Start Sym timer <TX_TIMER_INTERVAL/14> ns    # ≈ 35714000 ns for μ=1
```

---

## 4. Per-Symbol U-Plane TX Path

### 4.1 `sym_ota_cb` — symbol OTA callback

```400:417:sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_main.c
sym_ota_cb(struct rte_timer *tim, void *arg, unsigned long *used_tick)
{
    ...
    if (xran_process_tx_sym(p_xran_dev_ctx))
    {
        *used_tick += get_ticks_diff(xran_tick(), t3);
    }
    /* symbol-registered callbacks (CP DL/UL, RX deadlines) */
    LIST_FOREACH(cb_elm, &p_xran_dev_ctx->sym_cb_list_head[...], ...)
        cb_elm->pSymCallback(...);
}
```

On symbol 0 of each slot, `tti_ota_cb()` fires (slot boundary).

### 4.2 `xran_process_tx_sym` — which symbol is sent

For O-DU DL, U-plane is sent **in advance of OTA** by `T1a_max_up`:

```2089:2091:sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_tx_proc.c
    /* O-RU: send symb after OTA time with delay (UL) */
    /* O-DU: send symb in advance of OTA time (DL) */
    sym_idx = XranOffsetSym(p_xran_dev_ctx->sym_up, xran_lib_ota_sym_idx[PortId], ...);
```

`sym_up` is computed at init in `xran_timing_create_cbs()`:

```271:278:sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_cb_proc.c
        p_dev_ctx->sym_up = sym_up = -(delay_up*1000/(interval_us_local*1000/N_SYM_PER_SLOT));
        ...
        printf("Start U-plane DL %d us before OTA [offset  in sym %d]\n", delay_up, sym_up);
```

**Symbol ↔ µs conversion (used everywhere in xRAN):**

```
nSymb = time_us × 14 / slot_us
```

Example (μ=1, `T1a_max_up = 325 µs`): wire lead ≈ `325 × 14 / 500 ≈ 9.1` symbols before RF OTA. This shifts **absolute phase** vs RF but **consecutive U-plane symbols should still be ~35.714 µs apart** on the wire.

### 4.3 DPDK TX — async drain (major jitter source)

`sym_ota_cb` enqueues mbufs to a per-VF ring. A separate **IO thread** drains to the NIC:

```653:684:sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/ethernet/ethdi.c
static inline uint16_t xran_tx_from_ring(int port, struct rte_ring *r)
{
    dequeued = rte_ring_dequeue_burst(r, (void **)mbufs, BURST_SIZE, &remaining);
    ...
    while (1) {
        sent += rte_eth_tx_burst(port, 0, &mbufs[sent], dequeued - sent);
        if (sent == dequeued){
            MLogXRANTask(PID_RADIO_ETH_TX_BURST, t1, MLogXRANTick());
            return remaining;
        }
    }
}
```

**Gap between `send_upmbuf2ring` (symbol N) and `rte_eth_tx_burst` (symbol N+1) is not guaranteed to be 35.714 µs.** Measuring at the NIC often shows bursts within a symbol and variable gaps between symbols.

---

## 5. OAI I/Q Buffer Fill (Not Wire Timing)

### 5.1 Southbound hook

```277:294:sources/openairinterface5g-v26.w14/radio/fhi_72/oran_isolate.c
void oran_fh_if4p5_south_out(RU_t *ru, int frame, int slot, uint64_t timestamp)
{
  start_meas(&ru->tx_fhaul);
  ...
  int ret = xran_fh_tx_send_slot(&ru_info, frame, slot, timestamp);
  ...
  stop_meas(&ru->tx_fhaul);
}
```

### 5.2 `xran_fh_tx_send_slot` — per-slot, all symbols

```508:511:sources/openairinterface5g-v26.w14/radio/fhi_72/oaioran.c
/** @details Write PDSCH IQ-data from OAI txdataF_BF buffer to xran buffers. If
 * I/Q compression (bitwidth < 16 bits) is configured, compresses the data
 * before writing. */
int xran_fh_tx_send_slot(ru_info_t *ru, int frame, int slot, uint64_t timestamp)
```

- Runs **once per slot** when `ru_tx_func` completes DL processing.
- Iterates all DL symbols in the slot, copies/compresses IQ into xRAN `src[]` buffers.
- **Does not call `rte_eth_tx_burst`.**
- Scheduled `sl_ahead` slots **before** the RX slot that triggers `ru_thread` (see config comment below).

### 5.3 `sl_ahead` — DL advance in slots

From `configs/gnb/000.gnb.sa.e2e.band79.20mhz.51.fhi72.4x4.conf`:

```
# sl_ahead: DL TX advance in slots (RX slot N → schedule/send DL for N+sl_ahead).
# μ=1: 1 slot = 0.5 ms; 12 slots ≈ 6 ms.
sl_ahead = 12;
```

`sl_ahead` covers DU PHY + buffer fill latency. It does **not** define inter-symbol wire spacing.

### 5.4 OAI slot sync (UL-driven)

`oai_xran_fh_rx_callback()` unblocks `ru_thread` when a **full slot** of UL data is ready (`rx_sym == 7`):

```82:82:sources/openairinterface5g-v26.w14/radio/fhi_72/oaioran.c
  if (rx_sym == 7) { // XRAN_FULL_CB_SYM (full slot)
```

OAI MAC slot indication (`NR_slot_indication`) runs in `tx_func` on the L1 TX thread — separate from xRAN symbol timer.

---

## 6. End-to-End DL Timeline (μ=1)

```
PTP second boundary
  │
  ├─ every 35714/35715 ns ─► xran_timing_source_thread
  │                              poll_next_tick()
  │                              sym_ota_cb()
  │                                xran_process_tx_sym(sym = OTA + sym_up)
  │                                  build eCPRI UP (type 0) per ant/section
  │                                  send_upmbuf2ring()
  │                              process_dpdk_io (io_core)
  │                                rte_eth_tx_burst()  ◄── eCPRI capture point
  │
  ├─ every 500 µs (slot) ───► tti_ota_cb() at sym 0
  │
  └─ sl_ahead × 500 µs earlier ─► ru_thread → L1_tx → south_out → xran_fh_tx_send_slot()
                                    (fills buffers for a future OTA slot)
```

---

## 7. Why Two U-Plane Symbols May Not Measure ~35 µs Apart

### 7.1 Measurement errors (check first)

| Mistake | Observed gap | Fix |
|---------|--------------|-----|
| Compare **last antenna** of sym N to **first antenna** of sym N+1 | µs–tens of µs | Compare **same eAxC/PC_ID**, first UP pkt of each symbol |
| Compare **C-plane (type 2)** to **U-plane (type 0)** | arbitrary | Filter eCPRI `message type = 0` only |
| Use **35.0 µs** instead of **35.714 µs** | systematic ~0.7 µs/symbol drift | Use 35714.29 ns reference |
| Measure **within-symbol burst** (4×4 MIMO) | 0–20 µs between packets | Decode O-RAN `symbId`; only compare跨 symbol boundary |
| Capture on **wrong VLAN/port** | mixed CP/UP/S-plane | Single DU→RU stream, one eAxC |

### 7.2 System causes

| Cause | Symptom | Mechanism |
|-------|---------|-----------|
| **Async DPDK TX drain** | Wire gaps jitter; bursts at sym boundary | IO thread decoupled from timing thread |
| **Timer overrun** | Gaps >> 36 µs sporadically | `timer_missed_sym++`, `poll_next_tick too long` logs |
| **CPU isolation / preemption** | Random stretch on `timing_core` or `io_core` | Non-RT kernel, wrong NUMA, core sharing |
| **PTP unlock / 1PPS resync** | One anomalous interval per second | `xran_timer.c` second-boundary adjustment |
| **TDD guard / UL symbol** | ~71 µs or multi-symbol gap | No DL UP for guard/UL symbols |
| **Heavy compression in `sym_ota_cb`** | Stretches symbol processing | BFP in xRAN TX path blocks next tick |
| **TX ring backlog** | Increasing delay symbol-to-symbol | `rte_eth_tx_burst` retry loop |
| **OWD T1a adjustment** | Phase shift (not spacing) | `xran_delay_measurement.c` modifies `T1a_*` |
| **Late buffer fill** | RU sees stale/empty IQ (separate issue) | `south_out` not done before xRAN sends that slot |

### 7.3 Expected vs abnormal gaps

| Measured gap (μ=1) | Likely meaning |
|--------------------|----------------|
| **35.0–36.0 µs** | Normal (35714/35715 ns + capture jitter) |
| **0–10 µs** | Same symbol, different eAxC/section — not inter-symbol |
| **~71 µs** | Skipped one symbol (TDD UL/guard) or missed timer tick |
| **>> 100 µs** | Timer stall, IO thread starvation, or wrong filter |
| **Negative / out of order** | Capture timestamp domain (NIC vs host) mismatch |

---

## 8. eCPRI U-Plane Packet Identity

For correct symbol-to-symbol comparison, decode:

| Field | Location | Use |
|-------|----------|-----|
| eCPRI message type | eCPRI header | **0** = IQ (U-plane), **2** = RTCP/C-plane |
| `ecpriPcid` | eCPRI header | Filter one eAxC |
| `dataDirection` | O-RAN CUS header | 0 = DL |
| `frameId`, `subframeId`, `slotId`, `symbId` | O-RAN section header | Confirm consecutive `symbId` |
| `sectionId`, `startPrbc`, `numPrbc` | Section header | Multiple sections per symbol possible |

**Rule:** Measure timestamp of **first U-plane IQ packet** for `(pcid, symbId=N)` vs **first** for `(pcid, symbId=N+1)`.

---

## 9. Configuration Parameters

Example from `configs/gnb/000.gnb.sa.e2e.band79.20mhz.51.fhi72.4x4.conf`:

| Parameter | Example | Effect on symbol timing |
|-----------|---------|------------------------|
| `frame_conf.nNumerology` | 1 | Sets 500 µs slot, 35.714 µs/symbol |
| `T1a_up` | (115, 325) | DL UP sent up to 325 µs **before** OTA; `sym_up ≈ -9` symbols |
| `T1a_cp_dl` | (240, 450) | C-plane DL window (separate from UP spacing) |
| `Ta4` | (75, 99) | UL RX window |
| `sl_ahead` | 12 | OAI buffer fill lead (~6 ms); not wire cadence |
| `system_core` / `io_core` / `worker_cores` | 16 / 17 / (18,19) | DPDK + timing isolation |
| `ru_thread_core` | 22 | OAI RU thread |
| `iq_width` | 9 | BFP compression; adds CPU in fill + TX paths |
| `mtu` | 9000 | Jumbo frames; affects burst size on wire |

DPDK core map and PTP setup: `sources/openairinterface5g-v26.w14/doc/ORAN_FHI7.2_Tutorial.md`.

---

## 10. Debug Checklist

### A. Confirm measurement

- [ ] Numerology μ=1 (30 kHz); expect **35.714 µs**, not 35.0 µs
- [ ] Filter eCPRI **message type 0** (U-plane IQ only)
- [ ] Same `ecpriPcid` / eAxC for both packets
- [ ] Consecutive `symbId` in O-RAN header (both DL, same slot)
- [ ] Not crossing TDD guard symbol (check `frame_conf` TDD pattern)

### B. Verify xRAN init logs

- [ ] `TTI interval 500 [us]`
- [ ] `Start Sym timer 35714000 ns` (or `500000000/14`)
- [ ] `Start U-plane DL 325 us before OTA [offset in sym -9]` (values depend on config)
- [ ] No repeating `poll_next_tick exceed 2 symbols threshold`
- [ ] No `poll_next_tick too long, delta:...` (> 300 µs)

### C. PTP / clock

- [ ] `ptp4l` + `phc2sys` locked to NIC PHC
- [ ] S-plane (PTP) active before xRAN start
- [ ] `CLOCK_REALTIME` aligned (xRAN timer source)

### D. CPU / cores

- [ ] RT kernel; `isolcpus` for `timing_core`, `io_core`, worker cores
- [ ] Timing thread and NIC on same NUMA node
- [ ] Check `/proc/cmdline` and `fhi_72` core assignment vs `lscpu`

### E. Runtime stats (OAI)

- [ ] `nrL1_stats.log`: `tx_fhaul`, `feptx_total`, `L1 Tx processing`
- [ ] Rising `tx_fhaul` max → late `xran_fh_tx_send_slot` / compression
- [ ] xRAN `fh_counters.timer_missed_sym` (via stats API / logs)

### F. Instrumentation

| Tool | Location | What it measures |
|------|----------|------------------|
| **MLog** | xRAN `PID_SYM_OTA_CB`, `PID_RADIO_ETH_TX_BURST` | Symbol callback vs NIC burst |
| **OAI_ECPRI_TS_DUMP** | `fhi_lib/lib/ethernet/timestamp_ecpri_pkt_dump.c` | Wall clock + TSC at `rte_eth_tx_burst` |
| **Wireshark/tcpdump** | eCPRI on DU NIC | Full header decode; watch capture timestamp mode |

#### OAI_ECPRI_TS_DUMP (optional build)

Build with `HAVE_GL_OAI_DU_PORTING` + `OAI_ECPRI_TS_DUMP`. Hooks fire in `xran_tx_from_ring()` at `rte_eth_tx_burst`.

- Control socket: `/tmp/oai-ecpri-ts-dump.sock`
- Log: `/tmp/timestamp_ecpri_pkt_dump.log`
- Filter: direction (`tx`/`rx`), plane (`up`/`cp`)

Compare **wall_usec** delta between consecutive UP rows with same `msg_type` and matching symbol index.

### G. T1a / O-RU alignment

- [ ] `T1a_up`, `Ta4` match O-RU M-plane / `o-ran-delay-management`
- [ ] If OWD enabled, check post-adjustment values in `xran_delay_measurement.c`

### H. Load scenarios

- [ ] Reproduce at idle (SSB only) vs full DL traffic
- [ ] Count packets per symbol per eAxC (4×4 → up to 4 UP packets/symbol before wire)
- [ ] Monitor TX ring depth before `xran_tx_from_ring`

---

## 11. Key Source File Index

| Path | Role |
|------|------|
| `sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_timer.c` | Symbol tick `poll_next_tick`, 35714/35715 ns |
| `sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_main.c` | Timing thread, `sym_ota_cb`, `tti_ota_cb` |
| `sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_tx_proc.c` | `xran_process_tx_sym`, eCPRI UP build |
| `sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_cb_proc.c` | T1a/Ta4 → `sym_up`, symbol callbacks |
| `sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_frame_struct.c` | `nTtiInterval[]`, SCS tables |
| `sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/ethernet/ethdi.c` | `xran_tx_from_ring`, `rte_eth_tx_burst` |
| `sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/ethernet/timestamp_ecpri_pkt_dump.c` | Optional TX timestamp capture |
| `sources/openairinterface5g-v26.w14/radio/fhi_72/oran_isolate.c` | `oran_fh_if4p5_south_out` |
| `sources/openairinterface5g-v26.w14/radio/fhi_72/oaioran.c` | `xran_fh_tx_send_slot`, RX callback |
| `sources/openairinterface5g-v26.w14/radio/fhi_72/README.md` | OAI↔xRAN integration overview |
| `sources/openairinterface5g-v26.w14/executables/nr-gnb.c` | `tx_func`, `L1_tx_thread`, stats |
| `sources/openairinterface5g-v26.w14/executables/nr-ru.c` | `ru_thread`, `ru_tx_func`, FH chain |
| `configs/gnb/000.gnb.sa.e2e.band79.20mhz.51.fhi72.4x4.conf` | Reference `fhi_72` timing |

---

## 12. Quick Diagnosis Flowchart

```mermaid
flowchart TD
    START["2 UP symbols gap ≠ ~35 µs"]
    Q1{"Same eAxC +<br/>consecutive symbId?"}
    Q2{"Gap ~0–10 µs?"}
    Q3{"Gap ~71 µs?"}
    Q4{"timer_missed_sym > 0?"}
    OK["Likely normal:<br/>use 35.714 µs ref"]
    BURST["Intra-symbol burst:<br/>compare first pkt/sym"]
    TDD["TDD guard/UL symbol<br/>or skipped sym"]
    STALL["Timer/IO stall:<br/>cores, PTP, RT kernel"]
    ASYNC["Async TX drain jitter:<br/>use TS_DUMP at rte_eth_tx_burst"]

    START --> Q1
    Q1 -->|no| BURST
    Q1 -->|yes| Q2
    Q2 -->|yes| BURST
    Q2 -->|no| Q3
    Q3 -->|yes| TDD
    Q3 -->|no| Q4
    Q4 -->|yes| STALL
    Q4 -->|no| ASYNC
    ASYNC --> OK
```

---

## 13. Summary

1. **Wire symbol cadence is set by libxRAN** `xran_timing_source_thread` at **500/14 ≈ 35.714 µs** for μ=1 — not by OAI `feptx` or `xran_fh_tx_send_slot`.
2. **OAI fills IQ buffers per slot** (`south_out` → `xran_fh_tx_send_slot`) **`sl_ahead` slots early**; this is decoupled from per-symbol eCPRI transmission.
3. **DL U-plane is advanced by `T1a_max_up`** before OTA; spacing between consecutive symbols on the wire should still be ~35.714 µs if the timer and IO path are healthy.
4. **Most “not 35 µs” reports are measurement artifacts**: wrong packet pair (multi-antenna burst), C-plane mixed in, or expecting 35.0 instead of 35.714 µs.
5. **Real timing faults** show up as `timer_missed_sym`, `poll_next_tick too long`, or multi-symbol gaps — investigate PTP, core isolation, and DPDK IO thread latency.

---

*Generated for Open5G-RAN FHI 7.2 timing debug. Paths relative to repository root.*
