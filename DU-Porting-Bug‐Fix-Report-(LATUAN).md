# DU Porting Bug-Fix Report (LATUAN)

| Field | Value |
|-------|-------|
| **Project** | open5g-ran-core / OAI v26.w14 (FHI 7.2, Band n79, Gigalane O-RU) |
| **Author tag** | `LATUAN` / `__PORTING_*__` / `__FOR_PORTING_*__` |
| **Date** | 2026-06-24 (updated) |
| **Source tree** | `/home/oran/latuan/build/original/open5g-ran-core` |
| **Report path** | `/home/oran/latuan/report_du_bug_fix.md` |

---

## 1. Operating modes

| Mode | `MODE_IDX` | CLI | Config | Use case |
|------|------------|-----|--------|----------|
| **E2E** | 3 | no `--phy-test` | `000.gnb.sa.e2e.*.conf` | SA attach, AMF, real UE |
| **Testmode DL** | 2 | `--phy-test` | `tm_mode` in gnb.conf | Keysight VSA TM3.1, DDSUU DL |
| **Testmode UL** | 2 | `--phy-test --U … -t … -T …` | `prach_test_mode` | PUSCH / PRACH lab (partial) |

**Effect legend:** **None** = inactive (stock OAI) · **Low** = debug/config only · **Medium** = phy-test partial · **High** = required for target test

**gnb.conf sections (per template, not env):**

- `porting_options { skip_ssb_raster_check }`
- `tm_mode { pdcch_enabled, ssb_rate_match, dl_mcs, dl_bw, dl_bitmap, uecap_file }`
- `prach_test_mode { enable, dump_dir, dump_iq, dump_pdp, dump_xu, dump_metrics, detected_only, max_records }`

**CMake:** `PHYTEST_SSB_RATE_MATCH=ON` (default) → `-DOAI_PHYTEST_SSB_RATE_MATCH=1`

---

## 2. Tag map

| Tag | Scope |
|-----|--------|
| `__PORTING_E2E_MODE__` | Lab freq layout, SSB raster bypass, n79 10 MHz CORESET0 table |
| `__PORTING_E2E__` | CORESET0-aware PDSCH TDA (all modes using SCC) |
| `__PORTING_TESTMODE__` | `--phy-test` DL: Keysight TM, DDSUU, 256-QAM, SSB rate-match, scheduler |
| `__FOR_TESTMODE__` | 10D DL-only TDD pattern guards |
| `__FOR_PORTING_PRACH__` | PRACH IQ binary capture (`prach_dump.c`) |

---

## 3. Bug list (master table)

| ID | Title | Tag | Issue | Solution | Action (source files) | Steps to verify | E2E | TM DL | TM UL |
|----|-------|-----|-------|----------|----------------------|-----------------|-----|-------|-------|
| **BUG-01** | SSB off sync raster @ 4.77 GHz | `__PORTING_E2E_MODE__` | Stock `check_ssb_raster()` → `AssertFatal` at DU init for off-raster SSB (e.g. `718752`, 10 MHz `717974`). | Retune 20 MHz to **717984** (on raster). Per-template `porting_options.skip_ssb_raster_check` (`0`=strict, `1`=lab). Removed `OAI_SKIP_SSB_RASTER_CHECK` env. | `gnb_config.c`, `gnb_paramdef.h`, `gnb_config.h` | 20 MHz: `skip=0`, boot OK, log `717984`. 10 MHz: `skip=1`, no crash. Bad SSB + `skip=0` → init fail (expected). | **Medium** | **Low** | **Low** |
| **BUG-02** | PDSCH overlaps CORESET0 | `__PORTING_E2E__` | Default TDA `startSymbol=1` wrong vs real CORESET0 length → PDSCH over CORESET, assert in RA / bad E2E. | Pass `coreset_zero_index` to `nr_rrc_config_dl_tda()`; `len_coreset` from TS 38.213 Tab 13-4/13-6. | `gnb_config.c` (~529), `nr_radio_config.c` (~1018–1074), `nr_radio_config.h` | E2E 51 PRB + `controlResourceSetZero=0`: DU init OK; UE gets SIB1/RAR. | **High** | **Medium** | **Low** |
| **BUG-03** | n79 10 MHz wrong CORESET0 table | `__PORTING_E2E_MODE__` | Band 79 always `bw_40MHz` min → wrong Table 13-6 for 24 PRB. | `nr_band==79 && grid_size<=24` → `bw_10MHz` (Table 13-4). | `nr_mac_common.c` (~3538) | Deploy `001.gnb...10mhz.24`; no CORESET geometry assert. | **High** | **None** | **None** |
| **BUG-04** | Phy-test options in env/CLI only | `__PORTING_TESTMODE__` | `UECAP_FILE`, MCS/BW/bitmap, PDCCH/SSB flags drift between deploys. | `tm_mode { }` in gnb.conf; `get_phytest_conf_options()` at startup. Priority: **CLI > tm_mode > default**. | `gnb_paramdef.h`, `nr-softmodem.c`, TM templates, `oai-du.service` | `MODE_IDX=2`, no env; log 256-QAM / `dl_bitmap=7`; CLI override still works. | **None** | **High** | **Low** |
| **BUG-05** | Keysight TM needs no PDCCH | `__PORTING_TESTMODE__` | VSA `*_DL_1x1.scp` expects PDSCH without PDCCH; stock phy-test schedules PDCCH/DCI. | `tm_mode.pdcch_enabled=0` → skip CCE/PDCCH in scheduler; skip DCI in `post_process_dlsch()`. | `gNB_scheduler_phytest.c`, `gNB_scheduler_dlsch.c`, `nr-softmodem.h` | VSA: no PDCCH sym 0–1; `DL-SCH1_D` OK. Log: `no PDCCH (Keysight TM)`. | **None** | **High** | **None** |
| **BUG-06** | PDSCH must start sym 0 (PDCCH-off) | `__PORTING_TESTMODE__` | PDCCH off leaves sym 0–1 empty; TDA from sym 2 clips DL vs Keysight S=0,L=14. | `phy_test && !pdcch_enabled` → full slot S=0,L=14; mixed slot TDA2 → S=0,L=dl_symb. | `nr_radio_config.c` (~1062, ~1099) | VSA slot 1/5: sym 0–13, TBS ~54296. Mixed S: sym 0–9. | **None** | **High** | **None** |
| **BUG-07** | Clipped PDSCH RBs (scheduler order) | `__PORTING_TESTMODE__` | Stock: `get_rb_alloc` before PDCCH VRB map → no contiguous RBs / clipped waveform. | Phy-test: CCE/PUCCH → `fill_pdcch_vrb_map` → `get_rb_alloc`. | `gNB_scheduler_phytest.c` (~226–277) | `pdcch_enabled=1`: full 51 PRB; no `no contiguous RB` skip. | **None** | **High**¹ | **None** |
| **BUG-08** | Mixed slot S: no PDSCH if PUCCH fails | `__PORTING_TESTMODE__` | Slots 2,7,12,17: `nr_acknack_scheduling()` fails → stock skips PDSCH (`DL-SCH1_S` missing). | `alloc<0 && mixed_slot` → keep PDSCH, `alloc=-1` (no DL HARQ-ACK). | `gNB_scheduler_phytest.c` (~251–265); see `fixbugs_mixed_slot.md` | `pdcch_enabled=1`, `--D 7`: air on S slots. Inactive when `pdcch_enabled=0`. | **None** | **Medium**² | **None** |
| **BUG-09** | Phy-test MCS 27 / 256-QAM | `__PORTING_TESTMODE__` | Stock phy-test 64-QAM max; Keysight TM3.1 needs MCS 27 256-QAM. | Force `mcs_Table=qam256`, DCI 1_1; assert MCS≤27. | `gNB_scheduler_primitives.c` (~2961), `gNB_scheduler_phytest.c` (~161) | Log `DL 256-QAM enabled`; VSA MCS 27 lock. | **None** | **High** | **None** |
| **BUG-10** | SSB slot PDSCH overlay (bad EVM) | `__PORTING_TESTMODE__` | MAC rate-match TBS OK but PHY maps PDSCH over SSB → VSA SSB EVM fail. | `ssb_rate_match=1` + `OAI_PHYTEST_SSB_RATE_MATCH`: MAC RE/TBS + PHY puncture/flank copy + rateMatch pattern. | `nr_dlsch.c`, `phy_procedures_nr_gNB.c`, `gNB_scheduler_phytest.c`, `nr_compute_tbs_common.c`, `defs_gNB.h`, `CMakeLists.txt` | Slot 0: SSB sym 2–5 clean; TBS ~47112. `PHYTEST_SSB_RATE_MATCH=OFF` → bad EVM. | **None** | **High** | **None** |
| **BUG-11** | SIGSEGV `nr_dlsch_encoding` | `__PORTING_TESTMODE__` | `dlsch->b/c` segment count truncated at 51 PRB MCS27 → heap overrun. | Ceil segments: `(a_segments*N_RB+272)/273+1`. | `nr_dlsch_coding.c` (~32, ~66) | Phy-test DL >10 min stable; no SIGSEGV in encoding. | **Low** | **High** | **None** |
| **BUG-12** | 10D DL-only TDD (`dl_bitmap=1023`) | `__FOR_TESTMODE__` | 10 DL / 0 UL per period → div-by-zero / invalid UL in MAC, UCI, SRS, O-RAN FH. | Guards: `ul_slots_period==0`, `is_ul_slot()`, O-RAN mixed-slot for all-DL. | `gNB_scheduler_phytest.c`, `nr_radio_config.c`, `gNB_scheduler_uci.c`, `gNB_scheduler_srs.c`, `config.c`, `oran-init.c` | `*_10D.conf`, `dl_bitmap=1023`: DU runs, DL 10 slots/period. | **None** | **High**³ | **Medium** |
| **BUG-13** | PRACH lab capture | `__FOR_PORTING_PRACH__` | PRACH debug only via env; not per-template. | `prach_test_mode` in gnb.conf → `prach_dump_apply_config()`; async `prach_dump.c`. | `prach_dump.c/h`, `nr-softmodem.c`, `nr_init.c`, `nr_prach*.c`, `gnb_paramdef.h` | `enable=1` → `/tmp/prach_dump_<pid>.bin`; `prach_report.py`. `enable=0` → no overhead. | **Low** | **Low** | **High**⁴ |

**Footnotes**

1. BUG-07: **None** when `pdcch_enabled=0` (current Keysight TM).
2. BUG-08: **None** for current TM (`pdcch_enabled=0`); active only for PDCCH-on regression.
3. BUG-12: applies to `*_10D.conf` template only.
4. BUG-13: **High** for TM UL when `prach_test_mode.enable=1`.

---

## 4. Config-only parameters (no C patch)

| Parameter | Templates | Issue addressed |
|-----------|-----------|-----------------|
| `iq_width_prach = 16` | All FHI72 gnb | O-RU PRACH IQ width / detection |
| TDD 10+2 DDSUU (`nrofDownlinkSymbols=10`, `nrofUplinkSymbols=2`) | E2E / TM | Match O-RU static TDD |
| `initialDLBWPcontrolResourceSetZero = 0` | E2E 20 MHz 51 PRB | CORESET0 24 RB fits grid (Tab 13-6) |
| `absoluteFrequencySSB=717984`, `PointA=717388` | 20 MHz | Center 4.77 GHz + sync raster |
| `skip_ssb_raster_check = 0` (20 MHz) / `= 1` (10 MHz) | per template | Strict vs lab raster |
| PRACH / Msg3 tuning (`preambleReceivedTargetPower`, `pusch_dtx_threshold`, …) | E2E | O-RU sensitivity |

---

## 5. Current TM operating point (reference)

| Item | Value |
|------|-------|
| Template | `000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam.conf` |
| TDD | DDSUU, 5 slots @ 30 kHz, 10 DL + 2 UL sym in S slot |
| `tm_mode` | `pdcch_enabled=0`, `ssb_rate_match=1`, `dl_mcs=27`, `dl_bw=51`, `dl_bitmap=7` |
| VSA | `configs/vsa/band79/LG-i79A_20MHz_DDSUU_DL_1x1.scp` |
| Slot map (`--D 7`) | 0: `DL-SCH1_D_SSB` · 1,5,6…: `DL-SCH1_D` · 2,7,12,17: `DL-SCH1_S` sym 0–9 |

10D variant: `*_10D.conf`, `dl_bitmap=1023` (requires BUG-12).

---

## 6. Source file index

| File | Bugs / topics |
|------|----------------|
| `executables/nr-softmodem.c` | BUG-04, BUG-13 (`tm_mode`, `prach_test_mode`) |
| `executables/nr-softmodem.h` | BUG-05, BUG-10 externs |
| `openair2/GNB_APP/gnb_config.c` | BUG-01, BUG-02 |
| `openair2/GNB_APP/gnb_paramdef.h` | BUG-01, BUG-04, BUG-13 config strings |
| `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_phytest.c` | BUG-05–08, BUG-10, BUG-12 |
| `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_dlsch.c` | BUG-05 |
| `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_primitives.c` | BUG-09 |
| `openair2/LAYER2/NR_MAC_gNB/nr_radio_config.c` | BUG-02, BUG-06, BUG-12 |
| `openair2/LAYER2/NR_MAC_COMMON/nr_mac_common.c` | BUG-03 |
| `openair2/LAYER2/NR_MAC_COMMON/nr_compute_tbs_common.c` | BUG-10 |
| `openair1/PHY/NR_TRANSPORT/nr_dlsch.c` | BUG-10 |
| `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c` | BUG-11 |
| `openair1/SCHED_NR/phy_procedures_nr_gNB.c` | BUG-10 |
| `openair1/PHY/NR_TRANSPORT/prach_dump.c` | BUG-13 |
| `radio/fhi_72/oran-init.c` | BUG-12 |
| `CMakeLists.txt` | BUG-10 (`PHYTEST_SSB_RATE_MATCH`) |

---

## 7. Verification matrix

| Mode | Template / command | Checklist |
|------|-------------------|-----------|
| **E2E** | `MODE_IDX=3`, `000.gnb.sa.e2e...4x4.conf` | DU boot · AMF attach · UE RRC · DL/UL iperf · PRACH/RAR/Msg3 · `skip_ssb_raster_check=0` on 717984 |
| **TM DL** | `MODE_IDX=2`, `--phy-test`, `1x1.tm3p1.256qam.conf` | VSA `LG-i79A_20MHz_DDSUU_DL_1x1.scp` · slot 0 SSB EVM · slots 1/5 `DL-SCH1_D` MCS27 · slots 2/7 `DL-SCH1_S` sym 0–9 |
| **TM DL (10D)** | `*_10D.conf`, `dl_bitmap=1023` | 10 DL slots/period · no UL assert · BUG-12 guards |
| **TM UL** | `--phy-test --U 24 -t 0 -T 51` | `prach_test_mode.enable=1` · `prach_report.py` PDP · PUSCH (GAP: no PDCCH-off CCE bypass) |

---

## 8. Open gaps

| ID | Gap | Workaround |
|----|-----|------------|
| GAP-01 | UL phy-test with `pdcch_enabled=0` — no PUSCH CCE bypass | PDCCH on for UL test, or E2E UL |
| GAP-02 | Split `du.conf` lacks `porting_options` / `prach_test_mode` | Use monolithic `gnb.conf` or add sections |
| GAP-03 | VSA decode EVM: OAI random TB vs Keysight PN23 | Pilot-based EVM only |
| GAP-04 | Mixed-slot sym range doc vs code | PDCCH-off: sym **0–9** (not 1–9) |

---

## 9. Deploy checklist

```bash
# Build (SSB rate-match ON by default)
cd /home/oran/latuan/build/original/open5g-ran-core/sources/openairinterface5g-v26.w14/build
cmake .. && make nr-softmodem -j$(nproc)

# Deploy
scripts/gnb/deploy.sh    # → /etc/oai-gnb/conf/gnb.conf

# Monolithic phy-test DL: MODE_IDX=2, DEPLOY_PROFILE=monolithic-tm
systemctl restart oai-du

# PRACH capture: set prach_test_mode { enable = 1; } in active gnb.conf, redeploy, restart
python3 sources/tools/prach/prach_report.py /tmp/prach_dump_*.bin -d ./prach_out
```

---

## 10. References

| Document | Path |
|----------|------|
| Mixed-slot fix detail | `/home/oran/latuan/fixbugs_mixed_slot.md` |
| PRACH tools | `sources/tools/prach/README.md` |
| TM 1×1 template | `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam.conf` |
| TM 10D template | `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam_10D.conf` |
| E2E template | `configs/gnb/000.gnb.sa.e2e.band79.20mhz.51.fhi72.4x4.conf` |
| Env (no PRACH/tm env vars) | `configs/gnb/env/oai_gnb_fhi72_env.conf` |

---

*End of report.*
