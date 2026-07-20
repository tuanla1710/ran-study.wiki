# DL MIMO / RI Debug & Fix (n79 40/80 MHz)

**Tree:** `openairinterface5g-v26.w14`  
**Date:** 2026-07-20 · **Tag:** `LATUAN 2026.07.20 __PORTING_E2E__`  
**Context:** E2E band 79, 4×4, Woorinet UE — RI capped at 2 on 40/80 MHz despite UE `fourLayers`

---

## Problem (one table)

| Item | Content |
|------|---------|
| **Symptom** | UE Cap: DL 4 layers (`fourLayers`) / `mhz100`; gNB conf `maxMIMO_layers=4`; but @ 40/80 MHz → `maxMIMO-Layers=2`, RI≤2 |
| **Cause** | OAI FeatureSet BW matched with `==` → 40/80 ≠ 100 → miss FeatureSet → fallback 2 layers |
| **Fix** | `supported_bw_comparison()`: `bw==N` → `bw<=N` (`nr_mac_common.c`) |
| **Result** | 40/80 MHz can use 4-layer ceiling (RI≤4). Actual RI from CSI. UL RI≤2 = UE SRS `n2` (OK) |

---

## Debug → Solution

### Debug flow

| Step | What to check | Where / command |
|------|----------------|-----------------|
| 1 | Live RI (CSI) | `/var/log/oai-gnb/nrMAC_stats.log` → `CQI …, RI n` |
| 2 | Cell BW | RRC stats / conf → 106 PRB = 40 MHz, 217 PRB = 80 MHz |
| 3 | Dump UE Capability | `oai-du.service`: add `--log_config.ASN1_debug` → restart → UE re-attach |
| 4 | Read Capability | `du.log`: `fourLayers`? `mhz100`? SRS `n2`? |
| 5 | Read gNB → UE config | CellGroupConfig: `maxMIMO-Layers`, `ri-Restriction` |
| 6 | Compare | Cap = 4 but gNB sets 2 → FeatureSet BW match bug |

### Decision

| If… | Then… |
|-----|--------|
| Cap `fourLayers`, gNB `maxMIMO-Layers=2`, RI≤2 @ 40/80 | BW `==` miss → fix `supported_bw_comparison` |
| Cap SRS `n2`, UL-RI=2 | Expected (not this bug) |
| `maxMIMO-Layers=4`, RI=3~4 sometimes | Config OK; RI from channel CSI |

### Solution

| Item | Detail |
|------|--------|
| **File** | `openair2/LAYER2/NR_MAC_COMMON/nr_mac_common.c` |
| **Function** | `supported_bw_comparison()` |
| **Change** | FR1/FR2: `bw_mhz == N` → `bw_mhz <= N` |
| **Why** | TS 38.306 FeatureSet `supportedBandwidth` = **max** BW, not exact cell BW |
| **Revert** | `#if 1 /* LATUAN 2026.07.20 */` → `#if 0` |
| **Deploy** | Rebuild → `systemctl restart oai-du` → UE re-attach |
| **Verify** | `maxMIMO-Layers=4`; `ri-Restriction` allows RI 1–4; MAC RI can be >2 |

---

## Mechanism (before fix)

```text
UE Cap: fourLayers + mhz100
        ↓
supported_bw_comparison(40/80 == 100) → FAIL
        ↓
ue_supported_dl_layers() → -1
        ↓
set_dl_maxmimolayers(): fallback ue_supported_layers = 2
        ↓
maxMIMO-Layers = min(4, 2) = 2
        ↓
ri-Restriction = 00000011  (RI 1–2 only)
        ↓
UE CSI / MAC schedule ≤ 2 DL layers
```

After fix: `40/80 <= 100` → match → apply `fourLayers` → ceiling 4.

---

## Layer determination (reminder)

| Question | Who decides |
|----------|-------------|
| Max layers allowed? | UE Capability + gNB `maxMIMO-Layers` / `ri-Restriction` |
| Layers this slot? | UE CSI **RI** → `get_dl_nrOfLayers()` → PDSCH `nrOfLayers` |

RI in `nrMAC_stats.log` is scheduled DL layers (1-based). UL uses SRS → `UL-RI`.

---

## Capture cheat-sheet

```bash
# Live RI
grep -E 'CQI|RI|UL-RI' /var/log/oai-gnb/nrMAC_stats.log | tail -20

# UE Capability dump (ASN1_debug on)
grep -n 'Received UE capabilities\|UE-NR-Capability\|maxNumberMIMO\|mhz100\|SRS configured' \
  /var/log/oai-gnb/du.log | head -40

# Save Capability body for vendor
LINE=$(grep -n 'Received UE capabilities' /var/log/oai-gnb/du.log | tail -1 | cut -d: -f1)
sed -n "${LINE},$((LINE+2000))p" /var/log/oai-gnb/du.log > /tmp/uecap.txt
```

---

## Related

- `docs/analysis/ri_mimo_source_analysis.md` — RI → MIMO scheduling source map  
- Band enquiry fix (n79 vs hardcoded 78) — separate LATUAN patch in `asn1_msg.c` / `rrc_gNB.c`
