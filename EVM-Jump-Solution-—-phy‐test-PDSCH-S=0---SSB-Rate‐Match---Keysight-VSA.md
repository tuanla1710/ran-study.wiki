# EVM Jump Solution — phy-test PDSCH S=0 / SSB Rate-Match / Keysight VSA

**Project:** open5g-ran-core (OAI v26.w14)  
**Author:** LATUAN  
**Date:** 2026-06-24  
**Status:** Resolved (PDSCH EVM ~1.6%; PBCH overlay fix built, pending final VSA retest)

---

## 1. Executive Summary

This document describes the investigation and fixes for **high EVM** and **DU crashes** when running OAI gNB in **phy-test mode** with:

- **PDSCH from symbol 0** (S=0, L=14, full DL slot)
- **SSB rate-matching** on slot 0 (RB 14:33, symbols 2–5)
- **PDCCH disabled** (`--phytest-no-pdcch 1`)
- **256QAM MCS 27**, Band n79, 20 MHz, 51 RB, DDSUU
- Keysight VSA modulation analysis (`LG-i79A_20MHz_DDSUU_DL_1x1.scp`)

Five distinct root causes were identified across MAC, PHY coding, PHY mapping, and TX overlay layers. After fixes and VSA manual alignment, **overall RMS EVM ~1.58%**, **PDSCH ~1.6%**, **PSS/SSS ~1–2%**. A separate **PBCH/PBCH DMRS** issue (PDSCH overwriting SSB tail subcarriers) was fixed in the final patch.

---

## 2. Test Configuration

### 2.1 DU / gNB

| Parameter | Value |
|-----------|-------|
| Config file | `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam.conf` |
| Env file | `configs/gnb/env/oai_gnb_fhi72_env.conf` |
| Deploy profile | `monolithic-tm` (`MODE_IDX=2`) |
| CLI flags | `--phy-test --phytest-no-pdcch 1 --phytest-ssb-rate-match 1 -m 27 -M 51 --D 7` |
| `absoluteFrequencyPointA` | 717388 |
| `absoluteFrequencySSB` | 717984 |
| `dmrs_TypeA_Position` | 0 (pos2) |
| Carrier (DL) | ~4770 MHz |

### 2.2 Keysight VSA

| Parameter | Value |
|-----------|-------|
| SCP file | `configs/vsa/LG-i79A_20MHz_DDSUU_DL_1x1.scp` |
| SCS | 30 kHz (μ=1) |
| Sync source | SS Block |
| **PDSCH Auto Detect** | **Off** (required — see Section 7) |
| SSB Auto Detect | On (recommended) |
| Slot 0 PDSCH | `DL-SCH1_D_SSB`: S=0, L=14, RB 0–50, rateMatch RB **14:33**, sym bitmap **001111** |
| Other DL slots | `DL-SCH1_D` (sym 0–13, no rate-match) |
| Special slots | `DL-SCH1_S` (sym 0–9, slots 2,7,12,17) |

### 2.3 SSB / Rate-Match Geometry (hand-calculated)

From `nr_common.c` / DU SSB PDU with `ssbOffsetPointA=28`, `k_SSB=20`:

| Region | PRB / SC range | Notes |
|--------|----------------|-------|
| Rate-match (RB-aligned) | CRB **14:33** → SC **168–408** | 3GPP rateMatchPattern; used for RE counting / TBS |
| Physical SSB (240 SC) | SC **178–418** | `ssb_start_subcarrier + 240`; includes k_SSB offset |
| Gap (high side) | SC **408–417** | Inside SSB but **outside** RM zone — PBCH/DMRS live here |
| SSB symbols (slot 0) | Symbols **2–5** | Case C, 30 kHz, half-frame 0 |

This 10-SC gap (408–417) was the key to the PBCH EVM problem (Section 6).

---

## 3. Problem Statement

### 3.1 Goals

1. Enable **PDSCH transmission from symbol 0** through end of slot (14 symbols) in phy-test.
2. Apply **SSB rate-matching** so PDSCH punctures RB 14–33 on SSB symbols 2–5 without corrupting SSB.
3. Align DU output with Keysight VSA for **EVM validation** (256QAM, PN23 test pattern).
4. Run stably without **SIGSEGV** on full-slot allocation.

### 3.2 Observed Symptoms (before fixes)

| Symptom | When | Approx. EVM / effect |
|---------|------|----------------------|
| DU **SIGSEGV** | Full slot PDSCH (S=0, L=14) | Crash in `nr_dlsch_encoding` |
| High PDSCH EVM | Slot 0, especially **symbol 2** (DMRS + SSB) | >> 5%, often decode fail |
| High PBCH / PBCH DMRS EVM | Slot 0, SSB symbols | **16–27%** while PSS/SSS ~1–2% |
| VSA freq / sync errors | Early testing | ~60 kHz error, SSB not detected |
| PDSCH Auto Detect errors | VSA with auto on | Wrong allocation, spurious EVM |

---

## 4. Root Causes and Fixes

### Issue 1 — SSB frequency / Point A mismatch (DU vs VSA)

**Symptom:** VSA could not auto-detect SSB; large frequency error (~60 kHz).

**Cause:** `absoluteFrequencySSB` not on ARFCN raster; VSA `SsbSubcarrierOffset` / `RBOffset` did not match DU.

**Fix:**

- Set DU `absoluteFrequencySSB = 717984` (raster-clean).
- Align VSA MIB: `SsbSubcarrierOffset=20`, `RBOffset=28`, `DmrstypeApos=2`.

**Files:** `000.gnb.sa.tm.*.conf`, `LG-i79A_*.scp`

---

### Issue 2 — PDCCH vs PDSCH overlap (symbol 0 not allowed with PDCCH on)

**Symptom:** RB conflict; bad EVM if PDSCH starts before CORESET0 ends.

**Cause:** Standard TDA starts PDSCH at `len_coreset` (symbol 2 for 20 MHz). Symbol 0–1 are reserved for CORESET0/PDCCH.

**Fix:**

- Enable `--phytest-no-pdcch 1` / `DU_PHYTEST_NO_PDCCH=1`.
- Force TDA **S=0, L=14** only when `phy_test && phytest_no_pdcch` in `nr_radio_config.c`.
- VSA: DCI/PDCCH channels `Enabled=False`.

**Code (`nr_radio_config.c`):**

```c
if (get_softmodem_params()->phy_test && phytest_no_pdcch) {
  timedomainresourceallocation->startSymbolAndLength = get_SLIV(0, 14);
} else {
  timedomainresourceallocation->startSymbolAndLength = get_SLIV(len_coreset, 14 - len_coreset);
}
```

**Files:** `nr_radio_config.c`, `gNB_scheduler_dlsch.c`, `oai_gnb_fhi72_env.conf`, VSA `.scp`

---

### Issue 3 — DU SIGSEGV on full-slot PDSCH (buffer under-allocation)

**Symptom:** Crash on first full-slot TX; backtrace through `memcpy` → `nr_dlsch_encoding`.

**Cause:** For N_RB=51, segment formula truncated: 7 segments × 1056 B = 7392 B, but MCS 27 full-slot TBS ≈ **7429 B** needs **8** segments.

**Fix:** Ceil segment count in `new_gNB_dlsch()` and `free_gNB_dlsch()`:

```c
a_segments = (a_segments * N_RB + 272) / 273 + 1;  /* was: /273 without +1 ceil */
```

**File:** `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c`

**Reference:** `~/latuan/fixbugs_coredump_full_symbols.md`

---

### Issue 4 — PDSCH EVM spike on slot 0 symbol 2 (rate-match / RE count / mapping)

**Symptom:** PDSCH data and DMRS EVM high on symbol 2; other symbols often OK.

**Root causes (three coupled bugs):**

#### 4a. Wrong rate-match subcarrier bounds for mapping

Old code punctured by **SSB physical SC** (178–418). VSA and 3GPP rateMatchPattern expect **RB-aligned** bounds (168–408 from `ssbOffsetPointA` PRB offset).

→ 10 SC wrong at each RM boundary on symbols 2–5; symbol 2 also has DMRS.

#### 4b. DMRS buffer misalignment on split segments

On SSB symbols, `do_onelayer()` splits PDSCH around the skip zone. Old code used `txl += left` (SC count) instead of consumed **RE** count on DMRS symbols → codeword bits mapped to wrong REs.

#### 4c. MAC TBS vs PHY RE count mismatch

MAC used flat formula (~6996 RE); PHY per-symbol count with SSB skip + DMRS was ~7116 RE → encoder length ≠ mapper length.

**Fixes:**

| Component | Change |
|-----------|--------|
| `phy_procedures_nr_gNB.c` | Set `phy_test_rm_sc0/sc1` from `ssbOffsetPointA >> scs` (RB-aligned), not `ssb_start_subcarrier` |
| `defs_gNB.h` | Add `phy_test_rm_sc0`, `phy_test_rm_sc1`, `phy_test_ssb_sym_start` |
| `nr_dlsch.c` | `phytest_ssb_skip_sc()`, RB-aligned split in `do_onelayer()`, `phytest_pdsch_re_per_symbol()` for `nb_re` / `encoded_length` |
| `gNB_scheduler_phytest.c` | `phytest_pdsch_nb_re_per_layer()` for MAC TBS (mirrors PHY per-symbol logic) |

**Result after fix:** PDSCH EVM **~1.6%**, PDSCH DMRS **~1.4–1.6%**.

---

### Issue 5 — High PBCH / PBCH DMRS EVM (PDSCH overlay clobbering SSB tail)

**Symptom:**

| Channel | EVM (before overlay fix) |
|---------|--------------------------|
| P-SS | ~1.1% |
| S-SS | ~1.1% |
| PDSCH | ~1.6% |
| PDSCH DMRS | ~1.4% |
| **PBCH** | **~16–27%** |
| **PBCH DMRS** | **~21–24%** |

PSS/SSS are in the **center** 127 SC of the 240-SC SSB block. PBCH and PBCH DMRS use REs across the full SSB bandwidth, including the **high edge** SC 408–417.

**Cause:** TX merge order is:

1. SSB TX writes PSS/SSS/PBCH/DMRS into `txdataF` (`nr_common_signal_procedures`).
2. PDSCH TX merges via `do_txdataF()` → `phytest_copy_pdsch_flanks()` on SSB symbols.

Flank copy used **RM bounds only** (protect SC 168–408). Right flank started at SC **408**, copying PDSCH onto SC **408–417**, **overwriting PBCH/PBCH DMRS** at the SSB tail. PSS/SSS (center) and PDSCH flanks outside SSB were unaffected.

**Fix (`nr_dlsch.c`, `phytest_ssb_pdsch_overlay_symbol`):**

- **RE counting / rate-match / TBS:** still use RM bounds `rm_sc0/rm_sc1` (168–408).
- **TX overlay protection:** use **union(RM, physical SSB)**:

```c
const int ssb_sc0 = fp->ssb_start_subcarrier;       /* 178 */
const int ssb_sc1 = ssb_sc0 + 240;                  /* 418 */
*prot_sc0 = min(gNB->phy_test_rm_sc0, ssb_sc0);     /* 168 */
*prot_sc1 = max(gNB->phy_test_rm_sc1, ssb_sc1);     /* 418 */
```

Right flank now starts at SC **418**, not 408. Middle SC 168–417 preserved for SSB on symbols 2–5.

**Expected after retest:** PBCH / PBCH DMRS EVM → similar to PSS/SSS (~2% or below).

---

## 5. Code Change Summary

All changes tagged `__PORTING_TESTMODE__` / `LATUAN 2026.06.xx`. Guarded by `OAI_PHYTEST_SSB_RATE_MATCH` and runtime flags `phy_test`, `phytest_ssb_rate_match`, `phytest_no_pdcch`.

| File | Purpose |
|------|---------|
| `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c` | Ceil LDPC segment buffer for max TBS |
| `openair2/LAYER2/NR_MAC_gNB/nr_radio_config.c` | TDA S=0, L=14 when phy-test + no PDCCH |
| `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_phytest.c` | Per-symbol TBS via `phytest_pdsch_nb_re_per_layer()` |
| `openair1/SCHED_NR/phy_procedures_nr_gNB.c` | RB-aligned `phy_test_rm_sc0/sc1`, SSB sym start |
| `openair1/PHY/defs_gNB.h` | `phy_test_rm_sc0`, `phy_test_rm_sc1`, `phy_test_ssb_sym_start` |
| `openair1/PHY/NR_TRANSPORT/nr_dlsch.c` | Skip SC, split mapping, RE count, overlay protect, flank copy |

### Key PHY helpers (`nr_dlsch.c`)

| Function | Role |
|----------|------|
| `phytest_ssb_skip_sc()` | Overlap SC count between PDSCH allocation and RM zone |
| `phytest_pdsch_re_per_symbol()` | Per-symbol available RE (SSB skip + DMRS + PTRS) |
| `do_onelayer()` | RB-aligned split; correct DMRS index on right flank |
| `phytest_ssb_pdsch_overlay_symbol()` | Detect SSB symbols; compute protect zone for TX |
| `phytest_copy_pdsch_flanks()` | Copy PDSCH only outside protect zone |
| `do_txdataF()` | On SSB symbols, flank copy instead of full bandwidth memcpy |

---

## 6. TX Data Flow (Slot 0)

```
phy_procedures_gNB_TX()
  │
  ├─ memset(txdataF)                    // clear slot
  │
  ├─ nr_common_signal_procedures()      // SSB: PSS, SSS, PBCH, PBCH DMRS → txdataF[178:418, sym 2-5]
  │     └─ set phy_test_ssb_sym_start, phy_test_rm_sc0/sc1
  │
  └─ nr_generate_pdsch()                // PDSCH: encode + map
        ├─ do_onelayer()                // skip RM SC 168-408 on sym 2-5; map flanks
        └─ do_txdataF()                 // on sym 2-5: copy flanks only, protect SC 168-418
```

**Critical distinction:**

| Use case | SC bounds |
|----------|-----------|
| Rate-match RE count, TBS, codeword mapping skip | RM: **168–408** |
| TX overlay (do not overwrite SSB on air) | Protect: **168–418** |

---

## 7. Keysight VSA — Why PDSCH Auto Detect Fails

With **PDSCH Auto Detect = On**, Keysight tries to decode **PDCCH/DCI** or apply heuristics for standard slot layout. Our phy-test signal violates those assumptions:

| Our setup | Auto detect expectation |
|-----------|-------------------------|
| **No PDCCH** (`phytest-no-pdcch`) | DCI schedules PDSCH |
| PDSCH **S=0, L=14** | PDSCH starts after CORESET (sym 2+) |
| Slot 0 **SSB rate-match holes** | Continuous PDSCH grid |
| Fixed **PN23** / RNTI=0 test pattern | Params from decoded DCI |
| Multiple slot-specific DLSCH profiles | One detected allocation |

**Result:** Wrong reference signal → high EVM or analyzer error, even when RF is clean.

**Recommended VSA settings:**

- **PDSCH Auto Detect = Off** — use manual `.scp` profiles
- **SSB Auto Detect = On** — OK; sync from SS Block works
- **PDCCH Auto Detect = Off** — no PDCCH in signal

Working manual profiles in `.scp`:

- `DL-SCH1_D_SSB` — slot **0** only, with rateMatch enabled
- `DL-SCH1_D` — DL slots without SSB overlap
- `DL-SCH1_S` — shortened DL slots (10 symbols)

---

## 8. Measurement Results

### 8.1 After PDSCH / rate-match fixes (manual VSA config)

| Metric | Value |
|--------|-------|
| RMS EVM | **1.58%** |
| Peak EVM | 6.30% |
| Freq error | ~−17 Hz |
| Sync correlation | 99.4% |
| PDSCH data EVM | ~1.6% |
| PDSCH DMRS EVM | ~1.4–1.7% |
| P-SS / S-SS EVM | ~1.0–1.2% |

### 8.2 PBCH (before overlay fix — pre-deploy measurement)

| Channel | EVM |
|---------|-----|
| PBCH | 16–27% |
| PBCH DMRS | 21–24% |

Overlay fix built; **final PBCH retest pending** after deploy of image with `phytest_ssb_pdsch_overlay_symbol()` protect zone 168–418.

---

## 9. Build and Verification

```bash
cd /home/oran/latuan/build/original/open5g-ran-core
./build.sh --gnb-only
# deploy: output/p5g-ran-gnb-26.0.1-x86_64.tar.gz
# restart DU with monolithic-tm profile
```

**Checklist:**

- [ ] DU starts without SIGSEGV on slot 0 full-slot TX
- [ ] VSA: load `LG-i79A_20MHz_DDSUU_DL_1x1.scp`, PDSCH Auto Detect **Off**
- [ ] Frame summary: PDSCH EVM < 2% all symbols
- [ ] Frame summary: PBCH / PBCH DMRS EVM < 2% (after overlay fix deploy)
- [ ] No `coredumpctl list | grep nr_softmodem`

---

## 10. Related Documents

| Document | Content |
|----------|---------|
| `~/latuan/fixbugs_coredump_full_symbols.md` | SIGSEGV / buffer allocation detail |
| `configs/vsa/LG-i79A_20MHz_DDSUU_DL_1x1.scp` | Keysight channel profile |
| `configs/gnb/env/oai_gnb_fhi72_env.conf` | phy-test env vars |

---

## 11. Lessons Learned

1. **Rate-match bounds ≠ SSB physical bounds** when `k_SSB ≠ 0`. RE counting uses RM; TX overlay must protect full SSB on air.
2. **MAC TBS and PHY mapping must share one RE-count path** per symbol — any mismatch shows as EVM spikes on DMRS+SSB symbols first.
3. **phy-test is not DCI-driven** — VSA auto detect will not work; always use manual channel profiles.
4. **Full-slot TBS** can exceed truncated LDPC buffer allocation — verify segment count with ceil, not floor.
5. **PSS/SSS good + PBCH bad** is a strong indicator of **partial SSB corruption** (edge RE overwrite), not global sync or PCI error.

---

*End of report.*
