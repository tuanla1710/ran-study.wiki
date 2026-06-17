# OAI gNB phy-test: SSB–PDSCH Rate Matching Design

**Project:** open5g-ran-core / OAI v26.w14  
**Context:** Band n79, 20 MHz, 51 PRB, DDSUU TDD, FHI 7.2, phy-test TM3.1 256-QAM  
**Author / date:** LATUAN, 2026-06-17  
**Status:** Design (implementation prototyped, reverted; operational workaround: `--D 6`)

**Codebase:** `/home/oran/latuan/build/original/open5g-ran-core`

---

## 1. Summary (with figures)

| Question | Answer |
|----------|--------|
| **Why needed?** | SSB and 51-PRB PDSCH overlap on the same REs; OAI phy-test only supports contiguous RB allocation. |
| **Why conflict?** | Same slot, same frequency, symbols 2–5 — scheduler marks SSB PRBs busy → no 51 PRB block. |
| **Design** | MAC: full RB + TBS minus overlap; PHY: puncture + flank copy, never overwrite SSB. |
| **Can fix?** | Yes — standard 3GPP approach; previously prototyped, reverted for complexity. |
| **`--D 6`** | Workaround: no PDSCH on slot 0 → no collision, not a real fix. |

---

### Figure 1 — Why rate matching is needed (RE overlap)

Band n79, 51 PRB, SSB in the **center** of the BWP. On **SSB slots**, PDSCH and SSB share the same time–frequency grid.

```
Frequency (PRB)  →
                 PRB 0      PRB 15     PRB 35     PRB 50
                 ┌──────────┬──────────┬──────────┐
Symbol 0–1       │ PDCCH    │ PDCCH    │ PDCCH    │  (no PDSCH)
Symbol 2–5       │ PDSCH    │▓▓ SSB ▓▓│ PDSCH    │  ← OVERLAP (same REs)
Symbol 6–9       │ PDSCH    │ PDSCH    │ PDSCH    │  (phy-test TDA)
Symbol 10–13     │ (empty)  │ (empty)  │ (empty)  │  (full DL slot)
                 └──────────┴──────────┴──────────┘

Legend:  PDSCH = phy-test wants 256-QAM here
         SSB   = PSS / SSS / PBCH (must stay for VSA sync)
         ▓▓    = both channels want these REs → conflict
```

**3GPP / commercial TM:** PDSCH is scheduled over the full BWP but **rate-matched** around SSB REs (no modulation on those REs; TBS reduced accordingly).

**OAI phy-test today:** scheduler searches for **one contiguous free RB block** of 51 PRB → fails when SSB marks center PRBs busy.

```mermaid
flowchart LR
  subgraph need["Why needed"]
    A["phy-test: -M 51\nfull bandwidth PDSCH"]
    B["SSB: 20 PRB center\nsym 2-5 every 10 ms"]
    C["Same REs\non SSB slot"]
  end
  A --> C
  B --> C
  C --> D["Without rate-match:\nskip slot OR partial RB"]
  D --> E["VSA: dropout / EVM spike"]
```

---

### Figure 2 — Why conflict happens (scheduler + VRB map)

Two independent schedulers touch the same slot:

```mermaid
sequenceDiagram
  participant BCH as gNB_scheduler_bch.c
  participant VRB as vrb_map[beam]
  participant PHY as gNB_scheduler_phytest.c

  BCH->>VRB: schedule_ssb()
  BCH->>VRB: fill_ssb_vrb_map()<br/>mark PRB 15-35 sym 2-5 busy
  PHY->>VRB: get_rb_alloc(51 PRB contiguous)
  VRB-->>PHY: FAIL — center block reserved
  alt Patch A (ssb-fill)
    PHY->>PHY: get_rb_alloc(~16 PRB beside SSB)
  else Original OAI
    PHY->>PHY: return — skip entire slot
  end
```

**VRB map view (one OFDM symbol during SSB, e.g. sym 3):**

```
PRB index:  0  1  2 ...  14 15 16 ... 34 35 36 ... 50
            ├── free ──────┤▓▓ SSB busy ▓▓├── free ──┤

get_rb_alloc(need=51 contiguous):
  [0 ─────────────────────────────── 50]  → blocked by SSB in the middle ✗

Largest free blocks:
  [0 ── ~14]  ~15 PRB   or   [36 ── 50]  ~15 PRB   ✓ Patch A only
```

| Step | Code | Effect |
|------|------|--------|
| SSB TX | `gNB_scheduler_bch.c` → `fill_ssb_vrb_map()` | Center PRBs marked occupied sym 2–5 |
| PDSCH search | `gNB_scheduler_phytest.c` → `get_rb_alloc(51,51,…)` | No contiguous 51-PRB run |
| Fallback | `phytest_ssb_fill` | ~16 PRB beside SSB — **not** full TM waveform |

---

### Figure 3 — Design: rate matching (MAC + PHY)

```mermaid
flowchart TB
  subgraph MAC["MAC — gNB_scheduler_phytest.c"]
    M1["Detect SSB slot"]
    M2["Force rbStart=0, rbSize=51"]
    M3["overlap_RE = SSB ∩ PDSCH<br/>(SC-accurate, 240 SC)"]
    M4["TBS = f(Qm,R, N_RE − overlap − DMRS)"]
    M5["Uniform TDA: sym 2..9"]
    M1 --> M2 --> M3 --> M4 --> M5
  end

  subgraph PHY["PHY — nr_dlsch.c + phy_procedures_nr_gNB.c"]
    P1["phy_test_ssb_sym_start from SSB proc"]
    P2["Encode: nb_re − overlap<br/>unav_res for LDPC"]
    P3["Map PDSCH: left flank | skip SSB | right flank"]
    P4["do_txdataF: copy flanks only<br/>never overwrite SSB"]
    P1 --> P2 --> P3 --> P4
  end

  MAC -->|"FAPI PDSCH PDU"| PHY
  BCH["gNB_scheduler_bch.c<br/>SSB always TX"] -->|"txdataF SSB region"| P4
```

**Resource grid after rate-match (symbol 3):**

```
                 PRB 0-14      PRB 15-34 (SSB)    PRB 35-50
PDSCH mapped:    ████████████  (punctured)        ████████████
SSB mapped:                     ████████████
On air:          PDSCH           SSB only          PDSCH
                 └─ flank ─┘     └ no PDSCH ┘     └─ flank ─┘
```

**Flank copy (subcarrier-accurate):**

```
Subcarriers:  |←── PDSCH flank ──→|← SSB 240 SC →|←── PDSCH flank ──→|
              sc0              ssb_sc0         ssb_sc1              sc_end

PHY must use k_SSB fractional offset — PRB-only skip wrongly wipes SSB → VSA sync lost.
```

---

### Figure 4 — Can it be fixed? (yes — 3GPP path vs workarounds)

```mermaid
quadrantChart
  title Approach comparison (SSB slot PDSCH)
  x-axis "Implementation effort" --> "High"
  y-axis "Waveform / EVM quality" --> "Good"
  quadrant-1 "Target: rate-match"
  quadrant-2 "Ideal but more code"
  quadrant-3 "Quick workarounds"
  quadrant-4 "Avoid"
  "Rate-match MAC+PHY": [0.75, 0.92]
  "ssb-fill Patch A": [0.25, 0.45]
  "--D 6 skip slot 0": [0.15, 0.65]
  "Original skip slot": [0.05, 0.15]
```

| Approach | SSB slot behaviour | Full 51 PRB? | EVM / VSA | Real fix? |
|----------|-------------------|--------------|-----------|-----------|
| Original OAI | No PDSCH | — | 10 ms dropout | No |
| **ssb-fill** (current) | ~16 PRB + SSB | Partial | Spike vs slot 1 | No |
| **`--D 6`** | No PDSCH on slot 0 | On slot 1 only | Stable; gap every period | **Workaround** |
| **Rate-match** | 51 PRB punctured around SSB | Yes | TM-aligned | **Yes** |

Prototype in session 2026-06 achieved **~1.66% EVM RMS** with `--D 7` + rate-match + uniform sym 2–9; reverted due to flag sprawl, not technical failure.

---

### Figure 5 — `--D 6` workaround vs rate-match target

**DDSUU period (5 slots, 2.5 ms):**

```
Period slot:   [ 0:D ] [ 1:D ] [ 2:S ] [ 3:U ] [ 4:U ]
                 ↑SSB
               every 10 ms
```

**Bitmap `--D` (LSB = slot 0):**

| `--D` | Binary | PDSCH slots | SSB slot 0 PDSCH? |
|-------|--------|-------------|-------------------|
| 3 | `011` | 0, 1 | Yes → **conflict** |
| **6** | `110` | 1, 2 | **No** → stable |
| 7 | `111` | 0, 1, 2 | Yes → needs rate-match |

```mermaid
gantt
    title One TDD period (2.5 ms) — PDSCH presence
    dateFormat X
    axisFormat %s

    section D7_target
    Slot0_SSB_conflict     :0, 1
    Slot1_D_full           :1, 2
    Slot2_S_mixed          :2, 3

    section D6_workaround
    Slot0_skip             :crit, 0, 1
    Slot1_D_full           :1, 2
    Slot2_S_mixed          :2, 3
```

**Why `--D 6` feels stable:** VSA always measures **full 51 PRB** on slot 1; slot 0 carries **SSB only** (no partial PDSCH). Conflict removed by **not transmitting** PDSCH where SSB lives — not by sharing REs correctly.

**Trade-off:**

```
--D 6:  [gap 0.5 ms slot 0] [PDSCH slot 1] [PDSCH slot 2] [UL][UL]
--D 7 + rate-match:  [PDSCH+SSB slot 0] [PDSCH slot 1] [PDSCH slot 2] [UL][UL]
                      ↑ punctured center      ↑ all full band
```

---

## 2. Problem statement (lab)

### 2.1 Symptoms

| Symptom | When |
|---------|------|
| ~10 ms DL power dropout | SSB slot, no PDSCH (original OAI) |
| Partial-band slot (~16 PRB) | `ssb-fill=1` on SSB slot |
| EVM RMS ~1.6% but narrow spikes | Slot boundaries, SSB slot, mixed-slot tail |
| `Sync Error` (intermittent) | VSA after waveform asymmetry |
| `--D 7` worse than `--D 6` | Slot 0 included in bitmap |

### 2.2 Secondary conflict: mixed slot (slot S)

With `nrofDownlinkSymbols = 10`, PDSCH sym 2–9 ends at DL/UL boundary (sym 9→10). Spike ~sym 247 in VSA often aligns with **end of mixed-slot PDSCH**, not SSB. Rate-match does not remove this; `--D 3` or O-RU TDD tuning may help.

---

## 3. Deployment context (Band n79 TM)

From `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.4x4.tm3p1.256qam.conf`:

| Parameter | Value |
|-----------|-------|
| BW | 51 PRB (~20 MHz) |
| SCS | 30 kHz (μ=1) |
| TDD | DDSUU, 2.5 ms period |
| `absoluteFrequencySSB` | 718000 |
| `ssb_periodicityServingCell` | 10 ms |
| `dmrs_TypeA_Position` | pos2 (symbol 2) |
| phy-test target | `-m 27 -M 51 --D 7` |

**SSB alignment (Keysight must match):**

- `dl_absoluteFrequencyPointA` = 717392  
- `k_SSB` = 8 → **SC 184–423** (240 SC), symbols **2–5**

---

## 4. Design goals

### Functional

1. SSB slots: PDSCH `rbStart=0`, `rbSize=51`.
2. Puncture PDSCH REs overlapping SSB (sym 2–5, 240 SC).
3. TBS from available RE count.
4. PHY preserves SSB in `txdataF`.
5. Uniform TDA sym 2–9 on all DL phy-test slots.

### Non-functional

- Single enable path (`--phytest-ssb-rate-match` or implicit in phy-test).
- No flag explosion (`FULL_DL_SYMBOLS`, `SKIP_SSB_TX`, etc.).
- Target EVM RMS < 1.7% (256-QAM TM).

---

## 5. MAC layer detail

### 5.1 SSB slot detection

`phytest_is_ssb_slot(mac, scc, frame, slot)` — frame matches SSB periodicity; period slot = `ssb_start_symbol / 14`.

### 5.2 RB allocation (rate-match path)

```c
if (ssb_slot && rate_match) {
  rbStart = 0;
  rbSize  = target_dl_bw;  // 51 — ignore VRB contiguous failure
}
```

### 5.3 Overlap RE (SC-accurate)

```
ssb_sc0 = prb_offset * 12 + k_SSB_sc
overlap_RE = Σ symbols in (PDSCH ∩ SSB) over scheduled RBs
TBS = nr_compute_tbs_from_re(Qm, R, N_RE - overlap_RE - DMRS, ...)
```

### 5.4 TDA

Force `tda = 2`, `nrOfSymbols = 8`, `startSymbolIndex = len_coreset` (sym 2–9) on **all** DL slots including SSB slot.

---

## 6. PHY layer detail

| Step | File | Action |
|------|------|--------|
| SSB sym handoff | `phy_procedures_nr_gNB.c` | `gNB->phy_test_ssb_sym_start` |
| RE accounting | `nr_dlsch.c` | `phytest_ssb_skip_sc()`, `unav_res` |
| Layer mapping | `nr_dlsch.c` | `do_onelayer()` flank recursion |
| TX combine | `nr_dlsch.c` | `phytest_copy_pdsch_flanks()` — **critical** |

Without flank copy, PDSCH encoding **overwrites** SSB → VSA `Sync not found`, EVM `--/--`.

---

## 7. Implementation checklist (minimal package)

### MAC (`gNB_scheduler_phytest.c`)

- [ ] `phytest_is_ssb_slot()`
- [ ] SSB slot: `rbStart=0`, `rbSize=51`
- [ ] `phytest_ssb_overlap_re()` SC-accurate
- [ ] `phytest_compute_pdsch_tbs()` / `nr_compute_tbs_from_re()`
- [ ] Force `tda=2`, sym 2–9
- [ ] `fill_pdcch_vrb_map` before RB search

### PHY (`nr_dlsch.c`, `phy_procedures_nr_gNB.c`)

- [ ] `phy_test_ssb_sym_start` in `defs_gNB.h`
- [ ] Overlap in encoding + `unav_res`
- [ ] Flank mapping + `phytest_copy_pdsch_flanks()`

### Config

- [ ] `DU_PHYTEST_DL_BITMAP=7`
- [ ] `DU_PHYTEST_SSB_RATE_MATCH=1`
- [ ] `DU_PHYTEST_SSB_FILL=0` when rate-match on
- [ ] Keysight: SSB auto-detect, matching `absoluteFrequencySSB`

---

## 8. Validation plan

| Check | Pass |
|-------|------|
| Sync Source | SS Block, > 99% |
| EVM RMS | < 1.7% @ MCS 27 256-QAM |
| Peak EVM | No fixed narrow spikes > ~6% |
| Raw Main Time | No 10 ms dropout |
| A/B | `--D 7` + rate-match ≥ `--D 6` on flatness + EVM |

---

## 9. Current codebase state (post-undo)

**Present:**

- `--phytest-ssb-fill` (Patch A) in `gNB_scheduler_phytest.c`
- Mixed-slot TDA in `nr_radio_config.c`
- Optional uniform `tda=2` force in phytest scheduler

**Not present (reverted):**

- PHY rate-match (`nr_dlsch.c` phytest blocks)
- MAC overlap RE / `nr_compute_tbs_from_re`

**Operational workaround:** `DU_PHYTEST_DL_BITMAP=6`

---

## 10. References

- 3GPP TS 38.214 — PDSCH mapping and rate matching  
- 3GPP TS 38.212 — TBS determination  
- 3GPP TS 38.141 — TM waveforms  
- OAI: `gNB_scheduler_phytest.c`, `gNB_scheduler_bch.c`, `nr_dlsch.c`  
- Config: `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.4x4.tm3p1.256qam.conf`

---

## 11. One-page decision guide

```
                    Need full --D 7 + flat power + EVM < 1.7%?
                                    │
                    ┌───────────────┴───────────────┐
                    │ YES                           │ NO (lab OK with gap)
                    ▼                               ▼
            Implement rate-match              Use --D 6
            (MAC + PHY, 1 flag)               (config only)
                    │                               │
                    ▼                               ▼
            --D 7, SSB_RATE_MATCH=1          DL_BITMAP=6
            SSB_FILL=0                         SSB_FILL=1
```
