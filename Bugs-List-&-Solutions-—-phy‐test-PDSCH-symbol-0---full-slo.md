# Bugs List & Solutions — phy-test PDSCH symbol 0 / full slot

**Project:** open5g-ran-core (OAI v26.w14) | **Date:** 2026-06-24

---

## Bugs

| # | Bug | Symptom |
|---|---|---|
| 1 | SSB `k_SSB` / Point A mismatch (DU vs VSA) | 60 kHz freq error; VSA cannot auto-detect SSB |
| 2 | PDSCH sym 0–1 overlaps CORESET0 (PDCCH on) | RB conflict on VSA; bad EVM if PDSCH starts before sym 2 |
| 3 | SSB rate-match RE count ≠ mapping buffer (`nb_re`, `G`) | EVM fail on **slot 0, symbol 2** (DMRS + SSB overlap) |
| 4 | `dlsch->b` under-allocated for full slot (S=0, L=14) | **SIGSEGV** in `nr_dlsch_encoding` → `memcpy` heap overflow |

---

## Solutions

| # | Fix | File(s) |
|---|---|---|
| 1 | Set DU `absoluteFrequencySSB` to raster-clean ARFCN; VSA `SsbSubcarrierOffset`/`RBOffset` match DU | `000.gnb.sa.tm.*.conf`, `LG-i79A_*.scp` |
| 2 | phy-test: `DU_PHYTEST_NO_PDCCH=1`; VSA PDCCH/DCI `Enabled=False`; PDSCH start sym 0 only when PDCCH off | `oai_gnb_fhi72_env.conf`, `.scp`, `nr_radio_config.c` |
| 3 | Compute `nb_re`, `encoded_length`, `dlsch->unav_res` from same `phytest_pdsch_re_per_symbol()` as mapping | `nr_dlsch.c` |
| 4 | Ceil segment count: `a_segments = (a_segments * N_RB + 272) / 273 + 1` (was truncating `/273`) | `nr_dlsch_coding.c` |

---

## Bug 4 detail (coredump)

**Cause:** N_RB=51 → old formula gave 7 segments (7392 B). Full slot MCS27 TBS ≈ 7429 B needs 8 segments → `memcpy(dlsch->b, …)` overruns.

**Backtrace:** `memcpy` → `nr_dlsch_encoding` → `nr_generate_pdsch` → `tx_func`

**Not affected:** scheduling, non-full slots (L<14), TBS/MAC logic — only PHY init buffer size (+~9 KB/dlsch).

**Verify:** `gnbbuild` → `gnbstart` → no new `coredumpctl list | grep nr_softmodem`

---

## Config snapshot (working test)

```
--phy-test --phytest-no-pdcch 1 --phytest-ssb-rate-match 1 -m 27 -M 51 --D 7
TDA: S=0, L=14 (full DL) | PDCCH off | DMRS Type A pos2
```
