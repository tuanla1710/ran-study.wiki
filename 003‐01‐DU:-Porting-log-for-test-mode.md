# __PORTING_TESTMODE__ — Porting Log History

**Project:** open5g-ran-core / OAI v26.w14  
**Platform:** Band n79, 20 MHz, 51 PRB, DDSUU TDD, O-RAN FHI 7.2  
**Author:** LATUAN  
**Tag:** `__PORTING_TESTMODE__` (phy-test / Keysight VSA TM3.1 256-QAM)  
**Base path:** `/home/oran/latuan/build/original/open5g-ran-core`

---

## 1. Scope

Patches tagged `__PORTING_TESTMODE__` enable OAI gNB **phy-test mode** (`--phy-test`, `MODE_IDX=2`) for lab TM verification on Keysight VSA:

- TM3.1 256-QAM (MCS 27, 51 PRB)
- DDSUU 2.5 ms TDD
- O-RAN FHI 7.2 → O-RU

**Related tags (not identical):**

| Tag | Scope |
|-----|--------|
| `__PORTING_TESTMODE__` | MAC phy-test scheduler, 256-QAM, SSB-fill, mixed-slot TDA/TBS |
| `__PORTING_TEST_MODE__` | FHI 7.2 IQ injection (`tm_iq_inject.c`, 2026.05.04) |
| `__PORTING_E2E__` | TDA/CORESET0 overlap (shared with E2E; required by phy-test) |

---

## 2. Timeline

| Date | ID | Summary | Status |
|------|----|---------|--------|
| 2026-05-04 | TM-IQ-001 | FHI 7.2 TM IQ injection hooks | Active (`__PORTING_TEST_MODE__`) |
| 2026-05-21 | TM-256QAM-001 | DL 256-QAM table + DCI 1_1 in phy-test | Active |
| 2026-06-01 | E2E-CORESET-001 | `len_coreset` from CORESET0 index (TDA overlap fix) | Active (`__PORTING_E2E__`) |
| 2026-06-16 | TM-SSB-001 | SSB-fill + scheduler reorder (Patch A) | Active |
| 2026-06-16 | TM-MIXED-001 | DDSUU mixed-slot TDA/TBS + PUCCH bypass | Active |
| 2026-06-16 | TM-CLI-001 | `--phytest-ssb-fill` CLI + env `DU_PHYTEST_SSB_FILL` | Active |
| 2026-06-17 | TM-MIXED-002 | **Revert** force `tda=2` on all DL slots | Active |
| 2026-06-17 | TM-CFG-001 | `DU_PHYTEST_DL_BITMAP=6`, `tx_amp_backoff_dB=12` | Config |
| 2026-06-17 | TM-RATE-001 | SSB rate-match MAC+PHY | **Reverted** |
| 2026-06-17 | — | Design docs: `design_fix_*.md`, `rate_matching_design.md` | Docs |

---

## 3. Active patches (by file)

### 3.1 `gNB_scheduler_phytest.c`

| Tag | Change | Why |
|-----|--------|-----|
| `add to support 256qam` | `AssertFatal(target_dl_mcs <= 27)` for 256-QAM table | MCS 28+ invalid on Table 5.1.3.1-2 |
| `fix clipped ddsuu signal` | `phytest_ssb_fill=1`; CCE→`fill_pdcch_vrb_map`→`get_rb_alloc`; ssb-fill fallback | Avoid ~10 ms DL notch on SSB slot |
| `fix DDSUU mixed-slot` | `get_dl_tda()` per slot; `mixed_slot` detect; PUCCH bypass; `num_total_bytes=0` | Correct TDA/TBS on slot S; no RLC merge |
| `2026.06.17` | Removed `tda=2` force on all slots | sym 10–13 empty on full DL → VSA dropout |

### 3.2 `gNB_scheduler_primitives.c`

| Tag | Change | Why |
|-----|--------|-----|
| `add to support 256qam` | Set `mcs_Table=qam256`, DCI 1_1 in phy-test | OAI default 64-QAM only |

### 3.3 `mac_rrc_dl_handler.c`

| Tag | Change | Why |
|-----|--------|-----|
| `add to support 256qam` | UE-specific search space in phy-test | DCI 1_1 needs UE-specific SS |

### 3.4 `nr_radio_config.c`

| Tag | Change | Why |
|-----|--------|-----|
| `fix DDSUU mixed-slot` | Comment on TDA index 2 SLIV | Document sym 2..9 on mixed slot |
| `__PORTING_E2E__` | `nr_coreset0_num_symbols_for_pdsch_tda()` | PDSCH must start after CORESET0 |

### 3.5 `nr-softmodem.h` / `nr-softmodem-common.h`

| Tag | Change | Why |
|-----|--------|-----|
| `fix clipped ddsuu signal` | `--phytest-ssb-fill` (default 1) | Runtime toggle without rebuild |

### 3.6 `configs/systemd/oai-du.service`

- `MODE_IDX=2`: `--phy-test -m -M --D --phytest-ssb-fill`
- Documents dependency on `#if 1` in `gNB_scheduler_phytest.c`

### 3.7 `configs/gnb/env/oai_gnb_fhi72_env.conf`

| Key | Recommended | Notes |
|-----|-------------|-------|
| `MODE_IDX` | `2` | Monolithic phy-test |
| `DU_PHYTEST_MCS` | `27` | 256-QAM |
| `DU_PHYTEST_BW` | `51` | Full BWP |
| `DU_PHYTEST_DL_BITMAP` | `6` | Slots 1+2; skips SSB slot 0 |
| `DU_PHYTEST_SSB_FILL` | `1` | Flank PDSCH beside SSB |

### 3.8 FHI (`__PORTING_TEST_MODE__`, 2026.05.04)

- `radio/fhi_72/tm_iq_inject.c`, `oran-config.c`, `oaioran.c`
- IQ injection path for TM lab (separate from MAC scheduler)

---

## 4. Reverted / not in tree

| Item | Reason |
|------|--------|
| SSB rate-match (`nr_dlsch.c`, `phy_procedures_nr_gNB.c`) | Complexity; design in `rate_matching_design.md` |
| CLI: `uniform_tda`, `ssb_rate_match`, `full_dl_symbols`, `skip_ssb_tx` | Removed with rate-match revert |
| PHY `phytest_copy_pdsch_flanks`, `nr_compute_tbs_from_re` | Reverted |
| Force `tda=2` on all phy-test DL slots | Caused sym 10–13 dropout on full DL slots |
| `phy_test_full_slot` (`#if 0` in `nr_radio_config.c`) | Dead code removed |

---

## 5. VSA results log

| Config | EVM RMS | Raw Main Time | Notes |
|--------|---------|---------------|-------|
| Original OAI, `--D 7` | — | ~10 ms notch (SSB slot skip) | No ssb-fill |
| ssb-fill ON | ~2.8% | No full-slot dropout | Partial RB on SSB slot |
| `--D 7` + force `tda=2` all slots | ~4.7% | Clipping + within-slot dropout | **Fixed 2026.06.17** |
| `--D 6` + per-slot TDA | Stable | Best without rate-match | **Recommended** |
| Rate-match prototype | ~1.66% | Flat | Reverted |

---

## 6. Recommended runtime (2026-06-17)

```bash
MODE_IDX=2
DU_PHYTEST_MCS=27
DU_PHYTEST_BW=51
DU_PHYTEST_DL_BITMAP=6      # --D 6
DU_PHYTEST_SSB_FILL=1
# gnb.conf: tx_amp_backoff_dB = 12 (4x4 TM3.1)
```

Verify in `du.log`:

```
--phy-test -m 27 -M 51 --D 6 --phytest-ssb-fill 1
```

---

## 7. Disable / revert

Set `#if 1` → `#if 0` on each `__PORTING_TESTMODE__` block, then:

```bash
ninja nr-softmodem   # in oran_fhi72_gnb_build/build
```

Or runtime only: `--phytest-ssb-fill 0`, change `--D` bitmap.

---

## 8. Related documents

| File | Content |
|------|---------|
| `~/latuan/design_fix_clipped_ddsuu_signal.md` | SSB-fill Patch A |
| `~/latuan/design_fix_DDSUU_mixed_slot_phytest.md` | Mixed-slot TDA/TBS |
| `~/latuan/rate_matching_design.md` | Future SSB rate-match |
| `docs/analysis/design_du_testmode.md` | DU test mode overview |

---

## 9. Change log (detailed)

### 2026-05-21 — TM-256QAM-001

- **Files:** `gNB_scheduler_phytest.c`, `gNB_scheduler_primitives.c`, `mac_rrc_dl_handler.c`
- **Problem:** phy-test limited to 64-QAM; Keysight TM3.1 needs MCS 27 / 256-QAM
- **Fix:** Enable 256-QAM MCS table, DCI 1_1, UE-specific SS; MCS≤27 assert

### 2026-06-16 — TM-SSB-001 + TM-MIXED-001 + TM-CLI-001

- **Files:** `gNB_scheduler_phytest.c`, `nr_radio_config.c`, `nr-softmodem.h`, `oai-du.service`, env conf
- **Problem:** SSB slot skips PDSCH (10 ms notch); mixed slot S wrong TDA/TBS with `--D 7`
- **Fix:** ssb-fill, scheduler reorder, per-slot TDA path, skip RLC, `--phytest-ssb-fill`

### 2026-06-17 — TM-MIXED-002 + TM-CFG-001

- **Files:** `gNB_scheduler_phytest.c`, `oai_gnb_fhi72_env.conf`, `*.tm3p1.256qam.conf`
- **Problem:** VSA clipping at 0 dB; ragged power within DL bursts
- **Root cause:** `tda=2` forced on full DL slots; `--D 7`; `tx_amp_backoff_dB=7` too low
- **Fix:** `get_dl_tda()` per slot; `--D 6`; `tx_amp_backoff_dB=12`

---

*Last updated: 2026-06-17 — LATUAN*
