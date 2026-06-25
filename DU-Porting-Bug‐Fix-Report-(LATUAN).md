# DU Porting Bug-Fix Report (LATUAN)

| Field | Value |
|-------|-------|
| **Project** | open5g-ran-core / OAI v26.w14 (FHI 7.2, Band n79, Gigalane O-RU) |
| **Author tag** | `LATUAN` / `__PORTING_*__` |
| **Date** | 2026-06-24 (updated) |
| **Source tree** | `/home/oran/latuan/build/original/open5g-ran-core` |
| **Report path** | `/home/oran/latuan/report_du_bug_fix.md` |

---

## 1. Operating modes

| Mode | `MODE_IDX` | CLI | Config | Use case |
|------|------------|-----|--------|----------|
| **E2E** | 3 | no `--phy-test` | `000.gnb.sa.e2e.*.conf` | SA attach, AMF, real UE |
| **Testmode DL** | 2 | `--phy-test` | `tm_mode` in gnb.conf | Keysight VSA TM3.1, DDSUU DL |

**Effect legend:** **None** = inactive (stock OAI) · **Low** = debug/config only · **Medium** = phy-test partial · **High** = required for target test

**gnb.conf sections (per template, not env):**

- `porting_options { skip_ssb_raster_check }`
- `tm_mode { pdcch_enabled, ssb_rate_match, dl_mcs, dl_bw, dl_bitmap, uecap_file }`
- `prach_test_mode { enable, dump_dir, … }` — optional L1 PRACH capture (E2E lab debug)

**CMake:** `PHYTEST_SSB_RATE_MATCH=ON` (default) → `-DOAI_PHYTEST_SSB_RATE_MATCH=1`

---

## 2. Patch tagging convention

All LATUAN edits follow this pattern (documented in `oai_porting_phytest.h`):

```c
#if 1 /* <what changed>, LATUAN YYYY.MM.DD __PORTING_<AREA>__ */
  /* patched code */
#else /* original — stock OAI behaviour */
  /* stock code */
#endif /* <same tag> */
```

| Gate type | When active | Example |
|-----------|-------------|---------|
| `#if 1 /* … __PORTING_E2E__ */` | Always (runtime may no-op) | CORESET0 TDA, SSB raster |
| `#if 1 /* … __PORTING_TM_MODE__ */` | `--phy-test` at runtime | PDCCH skip, mixed slot |
| `#if OAI_PHYTEST_SSB_RATE_MATCH` | CMake ON **and** runtime phy-test + `ssb_rate_match=1` | `nr_dlsch.c` puncture |
| `#if 1 /* … __PORTING_E2E_PRACH__ */` | Build includes `prach_dump.c` | PRACH binary dump |

**Runtime gates (no recompile):**

| Variable | Source | Active when |
|----------|--------|-------------|
| `get_softmodem_params()->phy_test` | CLI `--phy-test` | Testmode DL |
| `phytest_pdcch_enabled` | `tm_mode.pdcch_enabled` | PDCCH on air |
| `phytest_ssb_rate_match` | `tm_mode.ssb_rate_match` | SSB slot rate-match |
| `porting_skip_ssb_raster_check()` | `porting_options` in gnb.conf | Skip raster check |
| `prach_dump_is_enabled()` | `prach_test_mode.enable` | PRACH capture |

---

## 3. Tag map

| Tag | Scope |
|-----|--------|
| `__PORTING_E2E__` | SSB raster, CORESET0/TDA, n79 10 MHz table, freq layout |
| `__PORTING_TM_MODE__` | Phy-test DL: Keysight TM, DDSUU, 256-QAM, SSB rate-match, 10D guards |
| `__PORTING_E2E_PRACH__` | PRACH IQ binary capture (`prach_dump.c`) |

---

## 4. Bug list (master table)

| ID | Title | Tag | Issue | Solution | Action (source files) | Steps to verify | E2E | TM DL |
|----|-------|-----|-------|----------|----------------------|-----------------|-----|-------|
| **BUG-01** | SSB off sync raster @ 4.77 GHz | `__PORTING_E2E__` | Stock `check_ssb_raster()` → `AssertFatal` at DU init for off-raster SSB (e.g. `718752`, 10 MHz `717974`). | Retune 20 MHz to **717984** (on raster). Per-template `porting_options.skip_ssb_raster_check` (`0`=strict, `1`=lab). Removed `OAI_SKIP_SSB_RASTER_CHECK` env. | `gnb_config.c`, `gnb_paramdef.h`, `gnb_config.h` | 20 MHz: `skip=0`, boot OK, log `717984`. 10 MHz: `skip=1`, no crash. | **Medium** | **Low** |
| **BUG-02** | PDSCH overlaps CORESET0 | `__PORTING_E2E__` | Default TDA `startSymbol=1` wrong vs real CORESET0 length → PDSCH over CORESET, assert in RA / bad E2E. | Pass `coreset_zero_index` to `nr_rrc_config_dl_tda()`; `len_coreset` from TS 38.213 Tab 13-4/13-6. | `gnb_config.c` (~529), `nr_radio_config.c` (~1018–1074) | E2E 51 PRB + `controlResourceSetZero=0`: DU init OK; UE gets SIB1/RAR. | **High** | **Medium** |
| **BUG-03** | n79 10 MHz wrong CORESET0 table | `__PORTING_E2E__` | Band 79 always `bw_40MHz` min → wrong Table 13-6 for 24 PRB. | `nr_band==79 && grid_size<=24` → `bw_10MHz` (Table 13-4). | `nr_mac_common.c` (~3538) | Deploy `001.gnb...10mhz.24`; no CORESET geometry assert. | **High** | **None** |
| **BUG-04** | Phy-test options in env/CLI only | `__PORTING_TM_MODE__` | `UECAP_FILE`, MCS/BW/bitmap, PDCCH/SSB flags drift between deploys. | `tm_mode { }` in gnb.conf; `get_phytest_conf_options()` at startup. Priority: **CLI > tm_mode > default**. | `gnb_paramdef.h`, `nr-softmodem.c`, TM templates | `MODE_IDX=2`, no env; log 256-QAM / `dl_bitmap=7`. | **None** | **High** |
| **BUG-05** | Keysight TM needs no PDCCH | `__PORTING_TM_MODE__` | VSA expects PDSCH without PDCCH; stock phy-test schedules PDCCH/DCI. | `tm_mode.pdcch_enabled=0` → skip CCE/PDCCH; skip DCI in `post_process_dlsch()`. | `gNB_scheduler_phytest.c`, `gNB_scheduler_dlsch.c` | VSA: no PDCCH sym 0–1; log `no PDCCH (Keysight TM)`. | **None** | **High** |
| **BUG-06** | PDSCH must start sym 0 (PDCCH-off) | `__PORTING_TM_MODE__` | PDCCH off → TDA from sym 2 clips DL vs Keysight S=0,L=14. | `phy_test && !pdcch_enabled` → S=0,L=14; mixed TDA2 → S=0,L=dl_symb. | `nr_radio_config.c` (~1062, ~1099) | VSA slot 1/5: sym 0–13, TBS ~54296. Mixed S: sym 0–9. | **None** | **High** |
| **BUG-07** | Clipped PDSCH RBs (scheduler order) | `__PORTING_TM_MODE__` | Stock: `get_rb_alloc` before PDCCH VRB map → clipped waveform. | CCE/PUCCH → `fill_pdcch_vrb_map` → `get_rb_alloc`. | `gNB_scheduler_phytest.c` (~226–277) | `pdcch_enabled=1`: full 51 PRB. | **None** | **High**¹ |
| **BUG-08** | Mixed slot S: no PDSCH if PUCCH fails | `__PORTING_TM_MODE__` | Slots 2,7,12,17: PUCCH alloc fails → stock skips PDSCH. | `alloc<0 && mixed_slot` → PDSCH with `alloc=-1`. | `gNB_scheduler_phytest.c` (~251–265) | `pdcch_enabled=1`, `--D 7`: air on S slots. | **None** | **Medium**² |
| **BUG-09** | Phy-test MCS 27 / 256-QAM | `__PORTING_TM_MODE__` | Stock phy-test 64-QAM max. | Force `mcs_Table=qam256`, DCI 1_1; assert MCS≤27. | `gNB_scheduler_primitives.c`, `gNB_scheduler_phytest.c`, `mac_rrc_dl_handler.c` | Log `DL 256-QAM enabled`; VSA MCS 27. | **None** | **High** |
| **BUG-10** | SSB slot PDSCH overlay (bad EVM) | `__PORTING_TM_MODE__` | PHY maps PDSCH over SSB despite MAC rate-match TBS. | `ssb_rate_match=1` + `OAI_PHYTEST_SSB_RATE_MATCH`: MAC + PHY puncture/flank. | `nr_dlsch.c`, `phy_procedures_nr_gNB.c`, `gNB_scheduler_phytest.c`, `nr_compute_tbs_common.c`, `CMakeLists.txt` | Slot 0 SSB EVM OK; TBS ~47112. | **None** | **High** |
| **BUG-11** | SIGSEGV `nr_dlsch_encoding` | `__PORTING_TM_MODE__` | `dlsch->b/c` undersized at 51 PRB MCS27. | Ceil segments: `(a_segments*N_RB+272)/273+1`. | `nr_dlsch_coding.c` (~32, ~66) | Phy-test DL stable >10 min. | **Low** | **High** |
| **BUG-12** | 10D DL-only TDD (`dl_bitmap=1023`) | `__PORTING_TM_MODE__` | 10 DL / 0 UL → div-by-zero in MAC/UCI/SRS/FH. | Guards: `ul_slots_period==0`, `is_ul_slot()`, O-RAN all-DL mixed-slot. | `gNB_scheduler_phytest.c`, `nr_radio_config.c`, `gNB_scheduler_uci.c`, `gNB_scheduler_srs.c`, `config.c`, `oran-init.c` | `*_10D.conf`: DU runs, 10 DL slots/period. | **None** | **High**³ |
| **BUG-13** | PRACH lab capture | `__PORTING_E2E_PRACH__` | PRACH debug via env only. | `prach_test_mode` in gnb.conf → `prach_dump_apply_config()`. | `prach_dump.c/h`, `nr-softmodem.c`, `nr_init.c`, `nr_prach*.c` | `enable=1` → `prach_dump_*.bin`; `prach_report.py`. | **Low** | **Low** |

**Footnotes:** ¹ inactive when `pdcch_enabled=0` · ² inactive when `pdcch_enabled=0` · ³ `*_10D.conf` only

---

## 5. Modification code details (master index)

| ID | File | Line(s) | `#if` gate | Key symbol / hook | Stock → patch (summary) |
|----|------|---------|------------|-------------------|-------------------------|
| BUG-01 | `gnb_config.c` | 895–923 | `__PORTING_E2E__` | `porting_load_options()`, `porting_skip_ssb_raster_check()` | New: load `skip_ssb_raster_check` from gnb.conf |
| BUG-01 | `gnb_config.c` | 989–1009 | `__PORTING_E2E__` | `get_scc_config()` | Always `check_ssb_raster()` → conditional skip |
| BUG-02 | `gnb_config.c` | 529–541 | `__PORTING_E2E__` | `fix_scc()` call | `nr_rrc_config_dl_tda(..., cset0)` extra arg |
| BUG-02 | `nr_radio_config.c` | 1018–1074 | `__PORTING_E2E__` | `nr_coreset0_num_symbols_for_pdsch_tda()`, `nr_rrc_config_dl_tda()` | `len_coreset=1` fixed → table 13-4/13-6 lookup |
| BUG-03 | `nr_mac_common.c` | 3538–3555 | `__PORTING_E2E__` | CORESET0 index selection | n79 always `bw_40MHz` → `bw_10MHz` if grid≤24 |
| BUG-04 | `nr-softmodem.c` | 294–358 | `__PORTING_TM_MODE__` | `get_phytest_conf_options()` | New: `config_get(..., "tm_mode")` for all TM fields |
| BUG-04 | `gnb_paramdef.h` | 1060–1082 | `__PORTING_TM_MODE__` | `GNB_CONFIG_STRING_TM_MODE_*` | New config string defs |
| BUG-05 | `gNB_scheduler_phytest.c` | 226–277 | `__PORTING_TM_MODE__` | `nr_preprocessor_phytest()` | Whole PDCCH block wrapped in `if (phytest_pdcch_enabled)` |
| BUG-05 | `gNB_scheduler_dlsch.c` | 1077–1120 | `__PORTING_TM_MODE__` | `post_process_dlsch()` | `phytest_skip_pdcch` skips PDCCH PDU + DCI |
| BUG-06 | `nr_radio_config.c` | 1062–1074 | `__PORTING_TM_MODE__` | `nr_rrc_config_dl_tda()` TDA index 0 | `get_SLIV(len_coreset,…)` → `get_SLIV(0,14)` if phy-test+PDCCH-off |
| BUG-06 | `nr_radio_config.c` | 1099–1112 | `__PORTING_TM_MODE__` | TDA index 2 (mixed slot) | `get_SLIV(len_coreset,…)` → `get_SLIV(0,dl_symb)` if phy-test+PDCCH-off |
| BUG-07 | `gNB_scheduler_phytest.c` | 226–277 | `__PORTING_TM_MODE__` | `nr_preprocessor_phytest()` | Reorder: CCE before `get_rb_alloc` |
| BUG-08 | `gNB_scheduler_phytest.c` | 251–265 | `__PORTING_TM_MODE__` | `nr_acknack_scheduling()` path | `alloc<0` → `return` → mixed_slot keeps PDSCH |
| BUG-09 | `gNB_scheduler_primitives.c` | 2961–2975 | `__PORTING_TM_MODE__` | UE BWP setup | Force `NR_PDSCH_Config__mcs_Table_qam256`, DCI 1_1 |
| BUG-09 | `gNB_scheduler_phytest.c` | 161–165 | `__PORTING_TM_MODE__` | MCS check | `AssertFatal(target_dl_mcs <= 27)` for 256-QAM table |
| BUG-10 | `gNB_scheduler_phytest.c` | 47–143, 281–434 | `OAI_PHYTEST_SSB_RATE_MATCH` | `phytest_is_ssb_slot()`, RE/TBS | Full-band RB on SSB slot + per-symbol RE count |
| BUG-10 | `nr_compute_tbs_common.c` | 86–126 | `OAI_PHYTEST_SSB_RATE_MATCH` | TBS with rate-match RE | Subtract 960 RE on SSB slot |
| BUG-10 | `phy_procedures_nr_gNB.c` | 124–138 | `OAI_PHYTEST_SSB_RATE_MATCH` | `rate_match_pattern` SC bounds | RB-aligned `rm_sc0/rm_sc1` (RB 14:33) |
| BUG-10 | `nr_dlsch.c` | 78–128, 398–800 | `OAI_PHYTEST_SSB_RATE_MATCH` | `phytest_ssb_pdsch_overlay_symbol()`, `phytest_copy_pdsch_flanks()` | Puncture/map PDSCH left+right of SSB; protect 240 SC grid |
| BUG-10 | `defs_gNB.h` | 430–437 | `OAI_PHYTEST_SSB_RATE_MATCH` | `phy_test_rm_sc0/1`, `phy_test_ssb_sym_start` | New PHY state for rate-match |
| BUG-10 | `CMakeLists.txt` | 584–596 | `PHYTEST_SSB_RATE_MATCH` | `-DOAI_PHYTEST_SSB_RATE_MATCH=1` | Compile-time enable/disable |
| BUG-11 | `nr_dlsch_coding.c` | 32–42, 66–76 | `__PORTING_TM_MODE__` | `nr_init_dl_harq_process()` | Truncating `/273` → ceil `(N_RB+272)/273+1` |
| BUG-12 | `gNB_scheduler_phytest.c` | 463–503 | `__PORTING_TM_MODE__` | `nr_ul_preprocessor_phytest()` | Early return if no UL slots / not UL slot |
| BUG-12 | `nr_radio_config.c` | 214–219 | `__PORTING_TM_MODE__` | `get_nb_pucch2_per_slot()` | Guard `ul_slots_period==0` |
| BUG-12 | `gNB_scheduler_uci.c` | 197–242 | `__PORTING_TM_MODE__` | CSI scheduling | DL-only TDD guards |
| BUG-12 | `gNB_scheduler_srs.c` | 517–521 | `__PORTING_TM_MODE__` | SRS scheduling | DL-only guard |
| BUG-12 | `oran-init.c` | 147–334 | `__PORTING_TM_MODE__` | `get_mixed_slot_info()` | All-DL symbol walk for FH 7.2 |
| BUG-13 | `prach_dump.c` | 5–325 | `__PORTING_E2E_PRACH__` | `prach_dump_apply_config()`, `prach_dump_enqueue()` | New module; was `getenv(OAI_PRACH_DUMP*)` |
| BUG-13 | `nr-softmodem.c` | 363–446 | `__PORTING_E2E_PRACH__` | `get_prach_test_mode_options()` | Load `prach_test_mode` from gnb.conf |
| BUG-13 | `nr_init.c` | 173–174 | `__PORTING_E2E_PRACH__` | `prach_dump_init()` | Called from `phy_init_nr_gNB()` |
| BUG-13 | `nr_prach_procedures.c` | 43–58 | `__PORTING_E2E_PRACH__` | After PRACH detect | `prach_dump_enqueue()` |

---

## 6. Modification code details (per bug)

### BUG-01 — SSB raster check

**Config load** (`gnb_config.c:895–923`):

```c
void porting_load_options(configmodule_interface_t *cfg) {
  paramdef_t porting_params[] = {
    { GNB_CONFIG_STRING_PORTING_SKIP_SSB_RASTER_CHECK, ..., .defintval = 0, ... },
  };
  config_get(cfg, porting_params, ..., GNB_CONFIG_STRING_PORTING_OPTIONS);
}
bool porting_skip_ssb_raster_check(void) {
  return porting_options_skip_ssb_raster_check != 0;
}
```

**Runtime check** (`gnb_config.c:989–1009`):

```c
const bool skip_check = porting_skip_ssb_raster_check();
if (skip_check) { LOG_W(...); }
else { check_ssb_raster(ssb_freq, band, scs); }  // stock path
```

---

### BUG-02 — CORESET0-aware PDSCH TDA

**Call site** (`gnb_config.c:529–535`):

```c
const int cset0 = pdcch_cc->controlResourceSetZero ? (int)*pdcch_cc->controlResourceSetZero : 0;
nr_rrc_config_dl_tda(..., NRRIV2BW(...), cset0);  // was 3 args, now 4
```

**Table lookup** (`nr_radio_config.c:1020–1034`):

```c
static int nr_coreset0_num_symbols_for_pdsch_tda(int curr_bwp, int coreset_zero_index) {
  // table_13_4_c3[16] if curr_bwp < 48
  // table_13_6_c3[10]  if curr_bwp >= 48
}
int len_coreset = nr_coreset0_num_symbols_for_pdsch_tda(curr_bwp, coreset_zero_index);
timedomainresourceallocation->startSymbolAndLength = get_SLIV(len_coreset, 14 - len_coreset);
```

---

### BUG-03 — n79 10 MHz CORESET0 table

**`nr_mac_common.c:3538–3545`:**

```c
if (nr_band == 79 && grid_size <= 24)
  min_channel_bw = bw_10MHz;   // Table 13-4
else if (nr_band == 79)
  min_channel_bw = bw_40MHz;   // Table 13-6
```

---

### BUG-04 — `tm_mode` from gnb.conf

**`nr-softmodem.c:get_phytest_conf_options()`** loads into globals:

| Config key | C variable | Default |
|------------|------------|---------|
| `pdcch_enabled` | `phytest_pdcch_enabled` | 1 |
| `ssb_rate_match` | `phytest_ssb_rate_match` | 1 |
| `dl_mcs` | `target_dl_mcs` | 9 |
| `dl_bw` | `target_dl_bw` | 50 |
| `dl_bitmap` | `dlsch_slot_bitmap` | 2 |
| `uecap_file` | `uecap_file` | `./uecap_ports1.xml` |

Called from `get_options()` **before** `config_process_cmdline()` so CLI `-m/-M/--D/--uecap_file` overrides.

---

### BUG-05 — PDCCH skip (Keysight TM)

**Scheduler** (`gNB_scheduler_phytest.c:232–277`):

```c
if (phytest_pdcch_enabled) {
  CCEIndex = get_cce_index(...);
  alloc = nr_acknack_scheduling(...);
  fill_pdcch_vrb_map(...);
} else {
  sched_ctrl->cce_index = -1;
  LOG_D(..., "no PDCCH (Keysight TM)");
}
```

**DCI path** (`gNB_scheduler_dlsch.c:1077–1081`):

```c
const bool phytest_skip_pdcch = get_softmodem_params()->phy_test && !phytest_pdcch_enabled;
if (!phytest_skip_pdcch) { /* build PDCCH PDU + DCI */ }
```

---

### BUG-06 — PDSCH start sym 0

**`nr_radio_config.c:1062–1071` (full DL slot TDA 0):**

```c
if (get_softmodem_params()->phy_test && !phytest_pdcch_enabled)
  timedomainresourceallocation->startSymbolAndLength = get_SLIV(0, 14);
else
  timedomainresourceallocation->startSymbolAndLength = get_SLIV(len_coreset, 14 - len_coreset);
```

**Mixed slot TDA 2** (`nr_radio_config.c:1105–1109`): same condition with `get_SLIV(0, dl_symb)`.

---

### BUG-07 — Scheduler order (CCE before RB alloc)

Stock OAI in phy-test called `get_rb_alloc()` first. Patch moves PDCCH reservation before RB search so VRB map reflects CORESET/PDCCH occupancy.

---

### BUG-08 — Mixed-slot PUCCH bypass

**`gNB_scheduler_phytest.c:251–268`:**

```c
alloc = nr_acknack_scheduling(...);
if (alloc < 0 && mixed_slot) {
  alloc = -1;   // PDSCH without DL HARQ-ACK
} else if (alloc < 0) {
  return;       // stock: skip PDSCH on full DL slot
}
```

`mixed_slot` from `is_mixed_slot(period_slot, &mac->frame_structure)`.

---

### BUG-09 — 256-QAM phy-test

**`gNB_scheduler_primitives.c:2963–2972`:**

```c
if (get_softmodem_params()->phy_test && !nr_mac->radio_config.force_256qam_off) {
  *DL_BWP->pdsch_Config->mcs_Table = NR_PDSCH_Config__mcs_Table_qam256;
  DL_BWP->dci_format = NR_DL_DCI_FORMAT_1_1;
  DL_BWP->mcsTableIdx = get_pdsch_mcs_table(...);
}
```

---

### BUG-10 — SSB rate-match (MAC + PHY)

**Activation:** `phy_test && phytest_ssb_rate_match && OAI_PHYTEST_SSB_RATE_MATCH && SSB slot (frame slot 0/10 mod period).`

**PHY overlay guard** (`nr_dlsch.c:78–109`):

```c
static bool phytest_ssb_pdsch_overlay_symbol(...) {
  if (!phy_test || !phytest_ssb_rate_match) return false;
  // protect union(rate-match SC, physical SSB 240 SC)
  *prot_sc0 = min(rm_sc0, ssb_sc0);
  *prot_sc1 = max(rm_sc1, ssb_sc1);
}
```

**Flank copy** (`nr_dlsch.c:112–118`): `phytest_copy_pdsch_flanks()` — copy PDSCH to `txdataF` only left/right of SSB region on sym 2–5.

**MAC** (`gNB_scheduler_phytest.c`): on SSB slot with rate-match → `rbStart=0`, `rbSize=target_dl_bw` (full band); per-symbol RE via `phytest_pdsch_re_per_symbol()`.

---

### BUG-11 — DLSCH buffer ceil

**`nr_dlsch_coding.c:38`:**

```c
// stock: a_segments = a_segments * N_RB / 273 + 1;  // truncates
a_segments = (a_segments * N_RB + 272) / 273 + 1;    // ceil
```

Fixes heap overrun when MCS27 full-slot TB needs 8 segments but trunc gave 7.

---

### BUG-12 — 10D DL-only guards

| Location | Guard |
|----------|--------|
| `gNB_scheduler_phytest.c:463` | `if (get_ul_slots_per_period()==0) return;` in UL preprocessor |
| `gNB_scheduler_phytest.c:499` | `if (!is_ul_slot(sched_slot,...)) return;` |
| `nr_radio_config.c:216` | `if (ul_slots_period==0) return 1;` in PUCCH2 sizing |
| `oran-init.c:154` | `get_mixed_slot_info()` walks per-symbol types for all-DL FH |

---

### BUG-13 — PRACH capture

**Config load** (`nr-softmodem.c:get_prach_test_mode_options()`):

```c
config_get(cfg, prach_params, ..., GNB_CONFIG_STRING_PRACH_TEST_MODE);
prach_dump_apply_config(&prach_cfg);
```

**Runtime** (`prach_dump.c`):

- `prach_dump_init()` — async writer thread + `prach_dump_<pid>.bin`
- `prach_dump_enqueue()` — called from `nr_prach_procedures.c` after detect
- Optional payloads: IQ, PDP, Xu, 64 peak metrics (flags from config)

**Parse:** `sources/tools/prach/prach_report.py`

---

## 7. Config-only parameters (no C patch)

| Parameter | Templates | Issue addressed |
|-----------|-----------|-----------------|
| `iq_width_prach = 16` | All FHI72 gnb | O-RU PRACH IQ width / detection |
| TDD 10+2 DDSUU | E2E / TM | Match O-RU static TDD |
| `initialDLBWPcontrolResourceSetZero = 0` | E2E 20 MHz 51 PRB | CORESET0 fits 51 PRB grid |
| `absoluteFrequencySSB=717984`, `PointA=717388` | 20 MHz | Center 4.77 GHz + sync raster |
| `skip_ssb_raster_check` | per template | Strict (0) vs lab (1) |
| PRACH / Msg3 tuning | E2E | O-RU sensitivity |

---

## 8. Current TM operating point

| Item | Value |
|------|-------|
| Template | `000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam.conf` |
| TDD | DDSUU, 5 slots @ 30 kHz, 10 DL + 2 UL sym in S slot |
| `tm_mode` | `pdcch_enabled=0`, `ssb_rate_match=1`, `dl_mcs=27`, `dl_bw=51`, `dl_bitmap=7` |
| VSA | `configs/vsa/band79/LG-i79A_20MHz_DDSUU_DL_1x1.scp` |
| Slot map (`--D 7`) | 0: `DL-SCH1_D_SSB` · 1,5,6…: `DL-SCH1_D` · 2,7,12,17: `DL-SCH1_S` sym 0–9 |

10D: `*_10D.conf`, `dl_bitmap=1023` (BUG-12).

---

## 9. Verification matrix

| Mode | Template / command | Checklist |
|------|-------------------|-----------|
| **E2E** | `MODE_IDX=3`, `000.gnb.sa.e2e...4x4.conf` | DU boot · AMF attach · UE RRC · DL/UL iperf · PRACH/RAR/Msg3 · `skip=0` on 717984 |
| **TM DL** | `MODE_IDX=2`, `--phy-test`, `1x1.tm3p1.256qam.conf` | VSA SCP · slot 0 SSB EVM · slots 1/5 MCS27 · slots 2/7 sym 0–9 |
| **TM DL (10D)** | `*_10D.conf`, `dl_bitmap=1023` | 10 DL slots/period · no crash |

---

## 10. Open gaps

| ID | Gap | Workaround |
|----|-----|------------|
| GAP-01 | Split `du.conf` lacks `porting_options` / `prach_test_mode` | Monolithic `gnb.conf` or add sections |
| GAP-02 | VSA decode EVM: OAI random TB vs Keysight PN23 | Pilot-based EVM only |
| GAP-03 | Mixed-slot doc sym range | PDCCH-off: sym **0–9** (not 1–9) |

---

## 11. Deploy checklist

```bash
cd /home/oran/latuan/build/original/open5g-ran-core/sources/openairinterface5g-v26.w14/build
cmake .. && make nr-softmodem -j$(nproc)
scripts/gnb/deploy.sh
systemctl restart oai-du   # MODE_IDX=2, DEPLOY_PROFILE=monolithic-tm
```

---

## 12. References

| Document | Path |
|----------|------|
| Patch convention | `sources/.../oai_porting_phytest.h` |
| Mixed-slot detail | `/home/oran/latuan/fixbugs_mixed_slot.md` |
| PRACH tools | `sources/tools/prach/README.md` |
| TM 1×1 | `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam.conf` |
| TM 10D | `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam_10D.conf` |
| E2E | `configs/gnb/000.gnb.sa.e2e.band79.20mhz.51.fhi72.4x4.conf` |

---

*End of report.*
