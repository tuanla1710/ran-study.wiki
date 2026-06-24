# Design: Add PDSCH DMRS Mapping Type B (phy-test, SSB-free slot 0)

**Author:** LATUAN · **Date:** 2026-06-24 · **Scope:** phy-test (Keysight TM) only — `__PORTING_TESTMODE__`

---

## 1. Goal

Provide an **optional** PDSCH transmission mode that uses **DMRS Mapping Type B** so that, in the
SSB slot (slot 0), the PDSCH allocation and its front-loaded DMRS start **after the SSB** and never
overlap it. This is an alternative to the current Type A pos2 + frequency-domain SSB rate-match path.

This is a **test-only** feature, gated behind phy-test (`--phytest`) and used to isolate a clean
PDSCH/EVM measurement without any SSB interaction.

---

## 2. Background

### 2.1 Current behavior (Type A)
- PDSCH uses **Mapping Type A**, `dmrs-TypeA-Position = pos2` → front-loaded DMRS at **symbol 2**.
- `dmrs-TypeA-Position` per TS 38.211 may only be **pos2 or pos3**; both fall inside the SSB symbols.
- SSB (Case C, n79, SCS30, `ssb_PositionsInBurst_Bitmap = 0x1`) occupies **symbols 2–5** of slot 0,
  on ~20 PRB / 240 SC around `k_SSB`.
- Overlap is handled in the **frequency domain** by `phytest_ssb_rate_match` (PDSCH/DMRS on flank
  PRBs only; SSB region punctured). RE counting is unified via `phytest_pdsch_re_per_symbol()`.

### 2.2 Why Type B
- Mapping Type B places the front-loaded DMRS at **`l0 = S`** (the first allocation symbol), not a
  fixed symbol. If `S` is after the SSB, neither PDSCH data nor DMRS touch the SSB region.
- No rate-match needed in slot 0 → simpler, fully clean constellation for EVM isolation.

---

## 3. SSB-free region in slot 0

With `ssb_PositionsInBurst_Bitmap = 0x1` (single SSB, index 0):

```
symbol:  0  1 [2  3  4  5] 6  7  8  9 10 11 12 13
SSB:           S  S  S  S
free:    .  .              .  .  .  .  .  .  .  .
```

SSB-free symbols: **0–1** and **6–13**.

### 3.1 Type B length constraint (critical)
TS 38.214 Table 5.1.2.1-1, PDSCH **Type B, normal CP**: allowed `L ∈ {2, 4, 7}` (Rel-15).
→ `L = 8` (symbols 6–13) is **not valid**. Best SSB-free Type B allocation:

| S | L | PDSCH symbols | DMRS | SSB overlap |
|---|---|---------------|------|-------------|
| 6 | 7 | 6–12          | sym 6 | none |
| 6 | 4 | 6–9           | sym 6 | none |
| 6 | 2 | 6–7           | sym 6 | none |

Recommended: **S=6, L=7** (symbols 6–12), DMRS at symbol 6, symbol 13 unused.

`get_dl_tda_info()` validates the SLIV against the mapping type; an invalid Type B (S,L) yields
`valid_tda = false` and the phy-test scheduler skips PDSCH. Use only valid combos above.

---

## 4. Required changes

### 4.1 (MANDATORY) Configure DMRS for Mapping Type B
File: `openair2/LAYER2/NR_MAC_gNB/nr_radio_config.c`, PDSCH config builder (near the existing
`dmrs_DownlinkForPDSCH_MappingTypeA` setup, ~line 1760).

Currently only Type A is allocated; `dmrs_DownlinkForPDSCH_MappingTypeB` is left NULL. If a Type B
TDA is ever selected, `get_dl_dmrs_params()` dereferences NULL and **crashes**:

```c
// gNB_scheduler_primitives.c (~line 350)
NR_DMRS_DownlinkConfig_t *dmrs_Config = tda_info->mapping_type == typeB
    ? pdsch_Config->dmrs_DownlinkForPDSCH_MappingTypeB->choice.setup   // NULL today -> crash
    : pdsch_Config->dmrs_DownlinkForPDSCH_MappingTypeA->choice.setup;
```

Add (guarded by `#if 1 /* ... __PORTING_TESTMODE__ */`):

```c
pdsch_Config->dmrs_DownlinkForPDSCH_MappingTypeB =
    calloc(1, sizeof(*pdsch_Config->dmrs_DownlinkForPDSCH_MappingTypeB));
pdsch_Config->dmrs_DownlinkForPDSCH_MappingTypeB->present =
    NR_SetupRelease_DMRS_DownlinkConfig_PR_setup;
pdsch_Config->dmrs_DownlinkForPDSCH_MappingTypeB->choice.setup =
    calloc(1, sizeof(*pdsch_Config->dmrs_DownlinkForPDSCH_MappingTypeB->choice.setup));
NR_DMRS_DownlinkConfig_t *dmrsB =
    pdsch_Config->dmrs_DownlinkForPDSCH_MappingTypeB->choice.setup;
dmrsB->dmrs_Type            = NULL;  // -> DMRS Configuration Type 1
dmrsB->maxLength            = NULL;  // single-symbol front-loaded
dmrsB->scramblingID0        = NULL;
dmrsB->scramblingID1        = NULL;
dmrsB->dmrs_AdditionalPosition = NULL; // or pos0 (no additional DMRS for a 7-sym Type B)
dmrsB->phaseTrackingRS      = NULL;
```

### 4.2 Add a Type B TDA entry
File: `nr_radio_config.c`, `nr_rrc_config_dl_tda()` (after the existing TDA entries, ~line 1063).

```c
struct NR_PDSCH_TimeDomainResourceAllocation *tdaB =
    CALLOC(1, sizeof(NR_PDSCH_TimeDomainResourceAllocation_t));
tdaB->mappingType = NR_PDSCH_TimeDomainResourceAllocation__mappingType_typeB;
tdaB->startSymbolAndLength = get_SLIV(6, 7);   // S=6, L=7 -> symbols 6..12 (SSB-free)
asn1cSeqAdd(&pdsch_TimeDomainAllocationList->list, tdaB);
// remember this TDA index (e.g. it becomes index N)
```

### 4.3 Select the Type B TDA for the SSB slot
File: `gNB_scheduler_dlsch.c`, `get_dl_tda()`.

Add a phy-test branch: when phy-test + Type B test mode is enabled and the slot is the SSB slot,
return the Type B TDA index instead of 0:

```c
// pseudo
if (get_softmodem_params()->phy_test && phytest_typeb_ssb && phytest_is_ssb_slot(...))
    return TYPEB_TDA_INDEX;
```

(Introduce a new gate, e.g. env `DU_PHYTEST_TYPEB=1` -> global `phytest_typeb_ssb`, mirroring the
existing `phytest_no_pdcch` pattern in `gNB_scheduler_phytest.c` / `nr-softmodem.h`.)

### 4.4 SSB rate-match interaction
With Type B S=6/L=7 the PDSCH never overlaps SSB (symbols 2–5), so `phytest_ssb_overlap_re_pdsch()`
returns 0 for this allocation and the rate-match path is a no-op. No buffer changes needed; the
unified `phytest_pdsch_re_per_symbol()` RE accounting already handles overlap=0 correctly.

### 4.5 VSA (`configs/vsa/LG-i79A_20MHz_DDSUU_DL_1x1.scp`)
For the slot-0 DL-SCH entry (`DL-SCH1_D_SSB`):
- `FirstSymbol = 6`, `SymbolNumber = 7` (symbols 6–12).
- PDSCH mapping type = **Type B**, DMRS front-loaded at symbol 6, DMRS Configuration Type 1.
- Keep PDCCH/DCI `Enabled = False` (PDCCH off) consistent with `DU_PHYTEST_NO_PDCCH=1`.

---

## 5. Trade-offs

| | Type A pos2 (current) | Type B S=6/L=7 |
|---|---|---|
| PDSCH symbols (slot 0) | 1–13 (13 sym) | 6–12 (7 sym) |
| SSB overlap | yes (freq-domain rate-match) | none |
| Throughput | high | ~half |
| Exercises SSB rate-match | yes | no |
| Code impact | done (RE-count/G fix) | DMRS-TypeB cfg + TDA + selector + VSA |

**Note:** Type B bypasses the very SSB rate-match feature under test. Use it only for isolated,
SSB-free PDSCH/EVM verification — not as a replacement for the full-slot rate-match path.

---

## 6. Test plan

1. Build DU; confirm no NULL-deref in `get_dl_dmrs_params()` when Type B TDA selected.
2. Verify scheduler log: slot 0 TDA = Type B, `sym 6 len 7`, `overlap_re = 0`.
3. VSA: decode slot 0 PDSCH (Type B, DMRS sym 6); check **no SSB conflict**, clean EVM on symbols 6–12.
4. Confirm other D slots (Type A) and mixed/S slots are unchanged.
5. Toggle `DU_PHYTEST_TYPEB` off → behavior reverts to Type A pos2 full-slot.

---

## 7. Key code references

- `openair2/LAYER2/NR_MAC_gNB/nr_radio_config.c` — PDSCH cfg (~1760), TDA list (`nr_rrc_config_dl_tda`, ~1056).
- `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_primitives.c` — `get_dl_dmrs_params()` (~320–363), Type A/B DMRS select (~350).
- `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_dlsch.c` — `get_dl_tda()` (~33).
- `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_phytest.c` — phy-test scheduler, `phytest_is_ssb_slot()`, `phytest_no_pdcch` pattern.
- `openair1/PHY/NR_TRANSPORT/nr_dlsch.c` — `phytest_pdsch_re_per_symbol()`, `nb_re`/`encoded_length`, `unav_res` (TB-size/G consistency).
- 3GPP: TS 38.211 §7.4.1.1 (DMRS), TS 38.214 §5.1.2.1 + Table 5.1.2.1-1 (PDSCH TDA / mapping type).
