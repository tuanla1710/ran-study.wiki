# Open5G RAN — 100 MHz 4×4 Independent-Stream Issue Summary

**Date:** 2026-06-25  
**Project:** open5g-ran-core (OAI v26.w14, FHI 7.2, band n79)  
**Config:** `configs/gnb/000.gnb.sa.tm.band79.100mhz.273.fhi72.4x4.tm3p1.256qam.conf`

---

## Executive summary

| Scenario | Result |
|----------|--------|
| **100 MHz / 273 PRB / 1×1** (any MCS: QPSK … 256-QAM) | **OK** — no TTI skips, stable |
| **20 MHz / 51 PRB / 4×4** + `independent_stream_mode=1` | **OK** |
| **100 MHz / 273 PRB / 4×4** + `independent_stream_mode=1` (QPSK or 256-QAM) | **FAIL** — TTI processing delay, slot mismatch, crash |

**Conclusion:** The problem is **not** carrier/SSB/VSA alignment or MCS/TBS mismatch. It is **real-time CPU/FHI overload** when running **four independent full-band PDSCH streams at 273 PRB**. QPSK failing the same way as 256-QAM confirms FH bandwidth and 4-stream scheduling dominate; LDPC at high MCS is secondary.

---

## Symptoms

### Log pattern (DU `/var/log/oai-gnb/du.log`)

1. Startup sync (normal on FHI bring-up):
   ```
   before adjusting, OAI: frame=0 slot=0, XRAN: frame=0 slot=9
   After adjusting, OAI: frame=0 slot=9, XRAN: frame=0 slot=9
   ```

2. Repeated TTI lag and slot skips (~3 slots behind):
   ```
   [HW] TTI processing delay detected, skipping 1.3 => 1.6
   [HW] Received Time doesn't correspond ... (slot mismatch / frame mismatch)
   ```

3. MAC/PHY desync (consequence, not root cause):
   ```
   [NR_MAC] Current 5.12 : future UL_tti_req's frame.slot 1.12 does not match PUCCH 5.12
   [NR_PHY] PUCCH job for UE 1234 is in the past
   ```

4. Fatal assert:
   ```
   Assertion (xran_queue_length == 0) failed!
   In xran_fh_rx_read_slot() ... radio/fhi_72/oaioran.c:331
   ```

5. CPU stats at crash (example):
   ```
   xran_get_time_stats(): total thread time ..., essential tasks ..., num cores used 3
   ```

### What still works before crash

- DLSCH TX counters increase (`current_Qm 8` for 256-QAM, `Qm 2` for QPSK).
- UL/PRACH all zeros — expected for phy-test + VSA-only (no real UE).

---

## Root cause

### Mechanism (`oaioran.c`)

xRAN slot callbacks push events into `oran_sync_fifo`. If the RU/L1 thread cannot finish each 0.5 ms slot in time, `xran_queue_length` grows. When `>= 3` (`MAX_QUEUE_LENGTH_NO_JUMP`), OAI **drops intermediate TTIs** and jumps to the latest slot. MAC/PUCCH state then references past slots. Under sustained overload, queue drain races with new callbacks → `DevAssert(xran_queue_length == 0)` at line 331.

### Why 100 MHz 4×4 fails but 1×1 does not

| Factor | 1×1 @ 100 MHz | 4×4 @ 100 MHz (`independent_stream_mode=1`) |
|--------|---------------|---------------------------------------------|
| PRB | 273 | 273 |
| PDSCH per DL slot | 1 full-band TB | **4** full-band TBs (one per antenna) |
| LDPC / PHY TX | 1× | **4×** |
| FH IQ per slot | 1 eAxC × 273 PRB | **4 eAxC × 273 PRB** |
| `ssb_tx_antennas` | 1 (typical) | **4** (SSB replicated on all ports) |

Compared to **20 MHz 4×4** (works): same 4-stream structure but **~5.3× smaller** FH payload and TBS per stream (51 vs 273 PRB).

**QPSK at 100 MHz 4×4 still fails** → IQ transport + 4-stream scheduling are the bottleneck, not 256-QAM LDPC size.

### Code path: `independent_stream_mode`

In `gNB_scheduler_phytest.c`, when `independent_stream_mode=1`, MAC schedules **one SISO PDSCH per TX antenna** per DL slot (`post_process_dlsch` × N streams). PHY maps stream *n* → antenna *n* with identity precoding (`nr_dlsch.c`).

---

## Config reference (100 MHz 4×4)

**File:** `configs/gnb/000.gnb.sa.tm.band79.100mhz.273.fhi72.4x4.tm3p1.256qam.conf`

| Item | Value |
|------|-------|
| `dl_carrierBandwidth` | 273 |
| `absoluteFrequencySSB` | 718752 (4781.28 MHz) |
| `dl_absoluteFrequencyPointA` | 714724 |
| `initialDLBWPlocationAndBandwidth` | 1099 |
| `initialDLBWPcontrolResourceSetZero` | 9 |
| `ssb_periodicityServingCell` | 1 (10 ms, VSA OneFrame) |
| `nb_tx` / `nb_rx` | 4 |
| `sl_ahead` | 12 |
| `tm_mode.independent_stream_mode` | 1 |
| `tm_mode.ssb_tx_antennas` | 4 |
| `tm_mode.ssb_rate_match` | 1 |
| `tm_mode.dl_bitmap` | 7 (DDSUU slots 0,1,2) |
| FHI workers | cores 18–19 (2 workers) |

**Phy-test CLI (256-QAM):**
```bash
--phy-test -m 27 -M 273 -l 4 --D 7
```

**Phy-test CLI (QPSK):**
```bash
--phy-test -m 4 -M 273 -l 4 --D 7
```

**VSA (per-port):** use 1×1 SCP per CC, e.g. `LG-i79A_100MHz_DDSUU_DL_*_1x1.scp`; slot 0 → profile `DL-SCH1_D_SSB`.

---

## Isolation matrix (recommended)

| # | Test | Expected | Proves |
|---|------|----------|--------|
| 1 | 100 MHz 1×1, any MCS | Pass (confirmed) | Carrier/FH/VSA baseline OK |
| 2 | 100 MHz 4×4, `independent_stream_mode=0`, `-l 4` | ? | 4 eAxC FH without 4 TBs |
| 3 | 100 MHz 4×4, `independent_stream_mode=1`, QPSK | Fail (observed) | Independent-stream + 273 PRB overload |
| 4 | 20 MHz 4×4, `independent_stream_mode=1` | Pass (observed) | Mode OK at lower bandwidth |

---

## Mitigations to try (not yet applied)

1. **`sl_ahead`:** 12 → **15–16** (more DL scheduling lead time for 100 MHz 4×4).
2. **`worker_cores`:** add 3rd (or 4th) xRAN worker on NUMA1 if cores free (avoid 20/21/22).
3. **`ssb_tx_antennas`:** set **1** during debug (SSB on eAxC 0 only).
4. **Logging:** `mac/phy/hw_log_level` → `"error"` for tests.
5. **CPU:** performance governor, isolated cores, no background load.
6. **`T1a_cp_dl` / `T1a_up`:** widen upper bound if O-RU needs more DL lead at 100 MHz.
7. **Code hardening:** `oaioran.c:331` `DevAssert` is fragile under load; drain race can crash even when skipping TTIs (does not fix underlying lateness).

---

## Recommended VSA workflow at 100 MHz

| Goal | Approach |
|------|----------|
| Per-modulation TM3.1 at 100 MHz | **1×1 DU conf** + matching `LG-i79A_100MHz_DDSUU_DL_*_1x1.scp`; measure one RF port at a time |
| All 4 TX active simultaneously | **20 MHz 4×4** + `independent_stream_mode=1` + `LG-i79A_20MHz_DDSUU_DL_*_4x4_new.scp` |
| 100 MHz all ports at once | Requires DU real-time headroom not met on current host — needs tuning above or stronger hardware |

**Gnb conf variants (1×1, per MCS):**
- `configs/gnb/002.gnb.sa.tm.band79.100mhz.273.fhi72.1x1.tm3p1.qpskqam.conf` (MCS 4)
- `configs/gnb/002.gnb.sa.tm.band79.100mhz.273.fhi72.1x1.tm3p1.16qam.conf` (MCS 9)
- `configs/gnb/002.gnb.sa.tm.band79.100mhz.273.fhi72.1x1.tm3p1.64qam.conf` (MCS 16)
- `configs/gnb/002.gnb.sa.tm.band79.100mhz.273.fhi72.1x1.tm3p1.256qam.conf` (MCS 27)

---

## Related files

| Path | Role |
|------|------|
| `configs/gnb/000.gnb.sa.tm.band79.100mhz.273.fhi72.4x4.tm3p1.256qam.conf` | Failing 4×4 template |
| `configs/gnb/002.gnb.sa.tm.band79.100mhz.273.fhi72.1x1.tm3p1.*.conf` | Working 1×1 templates |
| `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.4x4.tm3p1.256qam.conf` | Working 20 MHz 4×4 reference |
| `configs/vsa/band79/LG-i79A_100MHz_DDSUU_DL_*_1x1.scp` | VSA waveforms (100 MHz) |
| `sources/.../radio/fhi_72/oaioran.c` | TTI skip + assert |
| `sources/.../gNB_scheduler_phytest.c` | `independent_stream_mode` scheduling |
| `sources/.../nr_dlsch.c` | Per-stream → antenna mapping |

---

## One-line takeaway

**100 MHz × 4 independent full-band phy-test streams exceeds real-time on the current DU host; 1×1 at 100 MHz is fine — use 1×1 per port for 100 MHz VSA, or 20 MHz 4×4 for simultaneous multi-TX lab.**
