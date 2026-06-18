# EVM Spike / Jump on Period Slot 0 (SSB Slot)

**Project:** open5g-ran-core / OAI v26.w14 phy-test TM3.1a  
**Band:** n79, 51 PRB, 30 kHz, DDSUU 2.5 ms  
**Author / date:** LATUAN, 2026-06-18  
**Related:** [rate_matching_design.md](rate_matching_design.md)

---

## 1. Executive summary

| Observation | Cause |
|-------------|--------|
| EVM **stable** with `--D 6` | PDSCH **not scheduled** on period slot 0 → VSA never demods “SSB + punctured PDSCH” |
| EVM **spike / jump** with `--D 3` or `--D 7` | Period slot 0 includes **SSB (sym 2–5)** + phy-test PDSCH on the **same slot** |
| Rate-match fixes **power dropout** | Does **not** make slot 0 look like slot 1 to Keysight TM reference |
| TM3.1a reference (`.scp`) | **PDSCH-only** waveform — **no SSB** in the EVM measurement model |

**Root cause in one line:** Keysight demodulates slot 0 as **uniform 51-PRB 256-QAM PDSCH**, but on-air slot 0 (SSB frame) is **heterogeneous** (PSS/SSS/PBCH + punctured/flank PDSCH + empty sym 0–1).

---

## 2. Why slot 0 is special

### 2.1 DDSUU period layout

```
Period (2.5 ms, 70 symbols):

  slot 0 [D]   slot 1 [D]   slot 2 [S]   slot 3 [U]   slot 4 [U]
  14 sym       14 sym       14 sym       14 sym       14 sym
  sym 0–13     sym 14–27    sym 28–41    sym 42–55    sym 56–69
     ↑
  SSB here every 10 ms (frame slot 0)
```

### 2.2 `--D` bitmap (LSB = period slot 0)

| `--D` | Slots with phy-test PDSCH | Slot 0 PDSCH? | EVM (lab) |
|-------|---------------------------|---------------|-----------|
| **6** | 1, 2 | **No** | **Stable** &lt; 1.7% |
| **3** | 0, 1 | **Yes** | Spike on slot 0 |
| **7** | 0, 1, 2 | **Yes** | Spike slot 0 + mixed slot 2 |

### 2.3 What happens inside slot 0 (SSB frame, ~every 10 ms)

```
Symbol:     0      1      2        3        4        5      6 … 13
            ├──────┼──────┼────────┼────────┼────────┼──────┼─────────
PDCCH:       ✓      ✓
SSB:                        ████████████████████  (center ~20 PRB, 240 SC)
PDSCH phy:                  flank │ punctured │ flank   ████████████
            (no full          only│  (no mod) │ only    full 51 PRB
             51 PRB)          ~15 PRB         ~15 PRB

VSA expects: ████████████████████████████████████████████████████
             uniform 256-QAM 51 PRB — FAIL on sym 2–5 (and weak on 0–1)
```

| Region | RE content | VSA demod error |
|--------|------------|-----------------|
| sym **0–1** | PDCCH only (no phy-test PDSCH) | Low power / wrong RE → mild EVM rise |
| sym **2–5** | SSB + rate-matched PDSCH flanks | **Large EVM jump** (reference ≠ on-air) |
| sym **6–13** | Full 51 PRB PDSCH | Good (similar to slot 1) |

---

## 3. Why rate-match does not fix EVM on slot 0

Rate-match (MAC + PHY) correctly:

- Schedules `rbStart=0`, `rbSize=51` on SSB slot
- Reduces TBS by overlap RE count
- Punctures SSB REs in encoder; **flank copy** in `do_txdataF` (does not overwrite SSB)

But Keysight still fails because:

1. **Reference waveform** (`4770.20Mhz.ddsuu.dl.scp`) is TM PDSCH — no SSB RE pattern in sym 2–5.
2. **Modulation mix:** SSB uses PSS/SSS/QPSK PBCH; VSA expects 256-QAM on all measured REs.
3. **EPRE / scaling:** SSB power ≠ PDSCH 256-QAM EPRE (SSB alignment patch was tried — negligible VSA change).
4. **DMRS / mapping:** Same DMRS Type A pos2, but punctured RE count and flank geometry differ from slot 1.
5. **Sync vs measure:** `Sync Source = SS Block` (good) but EVM is computed on **PDSCH symbols that include SSB interval**.

---

## 4. When EVM jump happens — concrete examples

Assume: `--phy-test`, `-m 27`, `-M 51`, 30 kHz, VSA capture **279 symbols**, `Sync Source = SS Block`.

### Example A — `--D 3` or `--D 7`, SSB frame, slot 0 (worst case)

**Config:** `DU_PHYTEST_DL_BITMAP=3` or `7`, rate-match ON.

**When:** Every **10 ms** (SSB periodicity), on period **slot 0** (symbols **0–13** of each 70-symbol period, but only sym 2–5 carry SSB on SSB frames).

| Symbol index (in period) | Slot | Sym in slot | Event | Typical EVM |
|--------------------------|------|-------------|-------|-------------|
| 0–1 | 0 | 0–1 | No PDSCH (TDA starts sym 2) | Low / not measured |
| **2–5** | **0** | **2–5** | **SSB + flank PDSCH** | **Jump / spike (high %)** |
| 6–13 | 0 | 6–13 | Full PDSCH | ~1–2% |
| 14–27 | 1 | 2–13 | Full PDSCH | ~1–2% |

**In a 279-symbol window:** spikes at symbols **2–5**, **72–75**, **142–145**, **212–215** (every 70 sym + offset 2–5 on SSB frames).  
On SSB frames only for the large jump; non-SSB frames slot 0 may look like normal DL.

**Lab:** RMS EVM ~2.0%+; peak **up to ~22%** when mixed-slot boundary aligns in same capture (`--D 7`).

---

### Example B — `--D 6` (no PDSCH on slot 0)

**Config:** `DU_PHYTEST_DL_BITMAP=6`.

**When:** Period slot 0 has **SSB only** (no phy-test PDSCH). VSA measures slot **1** and **2** only.

| Symbol index (in period) | Slot | Content | EVM |
|--------------------------|------|---------|-----|
| 0–13 | 0 | SSB only (no PDSCH phy-test) | **Not in PDSCH EVM average** |
| 14–27 | 1 | Full 51 PRB PDSCH | ~1.5–1.7% |
| 28–37 | 2 | PDSCH sym 2–9 (mixed) | ~1.5–2% |

**Lab:** EVM RMS **&lt; 1.7%** stable; SSB still on-air for sync.

---

### Example C — Power notch vs EVM spike (do not confuse)

**Raw Main Time:** 3 notches per DL burst (~+25 → +15 dB) at **start of each DL slot** (sym 0–1, TDA start sym 2).

| Phenomenon | Period | Cause | EVM impact |
|------------|--------|-------|------------|
| Power **notch** | Every **2.5 ms** (each DL slot start) | sym 0–1 no full PDSCH | Usually **mild** |
| EVM **spike** | Every **10 ms** + slot 0 sym 2–5 | **SSB slot** | **Severe** (drives peak EVM) |

---

### Example D — `--D 7` only: extra spike at mixed slot (not slot 0)

Slot 2 (sym 28–41): PDSCH sym 2–9, then **UL sym 10–13**.

| Symbol (in period) | Event | EVM |
|--------------------|-------|-----|
| **38–41** | End of mixed slot / UL | **Spike** (~sym 245 in 279-sym capture) |
| 2–5 (slot 0) | SSB slot | Spike (Example A) |

`--D 6` removes slot 0 spike but **keeps** mixed-slot tail if slot 2 is scheduled — lab showed mixed slot acceptable for EVM.

---

## 5. Timeline diagram (one 10 ms SSB cycle)

```
Time (ms):    0        2.5       5.0       7.5       10.0
              |         |         |         |          |
Period:       [slot0]   [slot1]   [slot2]   [UL][UL]  [slot0 SSB again]
              SSB+PDSCH  PDSCH     PDSCH

--D 3/7:      ^EVM BAD  ^EVM OK   ^EVM OK              ^EVM BAD
--D 6:        SSB only  ^EVM OK   ^EVM OK              SSB only
              (no PDSCH)                              (no PDSCH)
```

---

## 6. Keysight / TM3.1a perspective

| Item | Slot 0 (SSB frame) | Slot 1 (full D) |
|------|--------------------|-----------------|
| TM3.1a `.scp` reference | Not modeled (no SSB) | Matches |
| Sync | SS Block ✓ | — |
| EVM measurement | Tries 256-QAM on SSB interval | Pass |
| Recommended for TM pass | **Exclude** or **don’t schedule PDSCH** (`--D 6`) | **Measure here** |

---

## 7. Recommendations

| Goal | Action |
|------|--------|
| **Pass EVM &lt; 1.7%** (lab proven) | `DU_PHYTEST_DL_BITMAP=6` — no PDSCH on slot 0 |
| Keep SSB for VSA lock | Default OAI config (SSB TX unchanged) |
| Flat burst including slot 0 | `--D 7` + rate-match — accept EVM spike or VSA symbol gate |
| E2E production | No phy-test; slot 0 uses normal scheduler (`vrb_map` avoids SSB overlap) — different path |
| Document / debug | Compare VSA zoom at sym **2–5** vs **16–27** in same capture |

---

## 8. Quick reference — symbol map (`--D 7`, one period)

```
sym:  0  1 | 2  3  4  5 | 6  7  8  9 10 11 12 13 | 14 … 27 | 28 … 37 | 38…41
      notch   SSB spike region    OK slot0 tail      OK slot1   OK slot2  UL spike
      └─ slot 0 ─────────────┘
```

**EVM jump on slot 0:** sym **2–5** on SSB frames when `--D` includes bit 0.  
**Fix for TM:** use `--D 6` so VSA never averages those symbols as PDSCH.

---

## 9. References

- [rate_matching_design.md](rate_matching_design.md) — design, build flag, E2E §12  
- Config: `configs/gnb/env/oai_gnb_fhi72_env.conf` (`DU_PHYTEST_DL_BITMAP=6`)  
- MAC: `gNB_scheduler_phytest.c` — `phytest_is_ssb_slot()`, rate-match RB/TBS  
- PHY: `nr_dlsch.c` — `do_txdataF`, `phytest_copy_pdsch_flanks()`  
- TM config: `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.4x4.tm3p1.256qam.conf`
