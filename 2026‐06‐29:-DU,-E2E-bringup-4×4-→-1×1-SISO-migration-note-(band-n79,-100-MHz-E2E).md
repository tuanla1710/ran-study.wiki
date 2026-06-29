# 4×4 → 1×1 SISO migration note (band n79, 100 MHz E2E)

Monolithic **SA E2E** retune: **4×4 MIMO** → **1×1 SISO on antenna port 0**, same carrier (n79, 273 PRB @ 30 kHz, 4.77 GHz), FHI 7.2.

| Item | 4×4 (before) | 1×1 SISO port 0 (after) |
|------|--------------|-------------------------|
| Profile | `002.gnb.sa.e2e.band79.100mhz.273.fhi72.4x4.conf` | `002.gnb.sa.e2e.band79.100mhz.273.fhi72.1x1.conf` |
| Mode | `DEPLOY_PROFILE=monolithic-e2e`, `MODE_IDX=3` | **unchanged** |
| Band / BW / center | n79, 273 PRB, 4.77 GHz | **unchanged** |
| RF chains on wire | 4 TX + 4 RX eAxC | **1 TX + 1 RX** (eAxC 0) |
| MIMO layers | up to 4 | **1** |

---

## 1. Quick checklist — parameters to update

### 1.1 Must change (gNB / RU — antenna & MIMO)

| Location | Parameter | 4×4 | 1×1 SISO |
|----------|-----------|-----|----------|
| `gNBs` | `pdsch_AntennaPorts_XP` | 2 | **1** |
| `gNBs` | `pdsch_AntennaPorts_N1` | 2 | **1** |
| `gNBs` | `maxMIMO_layers` | 4 | **1** |
| `gNBs` | `pusch_AntennaPorts` | 4 | **1** |
| `gNBs` | `do_CSIRS` | 1 | **0** |
| `gNBs` | `do_SRS` | 1 | **0** |
| `RUs` | `nb_tx` | 4 | **1** |
| `RUs` | `nb_rx` | 4 | **1** |
| `RUs` | `sl_ahead` | 15 | **12** (tune 10–15 if L1 Late) |

### 1.2 Deploy / env

| Location | Parameter | 4×4 | 1×1 SISO |
|----------|-----------|-----|----------|
| `oai_gnb_fhi72_env.conf` | `GNB_CONF` | `…4x4.conf` | **`…1x1.conf`** |
| `oai_gnb_fhi72_env.conf` | `LAST_GNB_TEMPLATE` | `*.4x4.conf` | **`002.gnb.sa.e2e.band79.100mhz.273.fhi72.1x1.conf`** |
| `oai_gnb_fhi72_env.conf` | `DU_EXTRA_ARGS` | empty (E2E) | **empty** (no `-l` for E2E) |

`deploy.sh` wizard: same `MODE_IDX=3` (monolithic E2E); pick the `*.1x1.*` template from the matching-files list.

### 1.3 O-RU M-plane (outside gNB conf)

| Item | 4×4 | 1×1 SISO port 0 |
|------|-----|-----------------|
| Active TX/RX antennas | 0, 1, 2, 3 | **port 0 only** |
| eAxC / PC_ID on FHI 7.2 | 0x0000 … 0x0003 | **0x0000 only** |
| Physical RF connection | 4 chains | **1 chain** on antenna 0 |

`nb_tx = nb_rx = 1` tells OAI to send/receive **one** IQ stream per direction. The O-RU must map that stream to **antenna port 0**. Disable or unmap ports 1–3 on a 4-port RU.

### 1.4 Unchanged (same 100 MHz E2E carrier)

| Parameter | Value | Notes |
|-----------|-------|-------|
| `dl/ul_frequencyBand` | 79 | Same band |
| `dl_absoluteFrequencyPointA` | 714724 | 4720.86 MHz |
| `absoluteFrequencySSB` | 718752 | 4781.28 MHz, GSCN 8736 |
| `dl/ul_carrierBandwidth` | 273 | 100 MHz @ 30 kHz |
| `initialDL/ULBWPlocationAndBandwidth` | 1099 | Full 273 PRB @ RB0 |
| `initialDLBWPcontrolResourceSetZero` | 9 | n79 273 PRB Table 13-6 |
| `prach_ConfigurationIndex` | 159 | O-RU/FHI band79 |
| TDD (`dl_UL_TransmissionPeriodicity`, slots) | DDSUU | Same pattern |
| `MACRLCs` (BLER, MCS caps) | E2E lab values | Same |
| `L1s` (thresholds, `tx_amp_backoff_dB`) | E2E lab values | Same |
| `fhi_72` (`dpdk_devices`, `ru_addr`, `vlan_tag`, T1a/Ta4) | lab values | Same file content; **fewer eAxC** on wire due to `nb_tx`/`nb_rx` |
| `porting_options`, `prach_test_mode` | E2E defaults | Same |

**Not used in E2E** (phy-test only — do not add for SA attach):

- `tm_mode { … }`
- `ssb_tx_antennas`, `independent_stream_mode`
- `uecap_ports4.xml` / `DU_EXTRA_ARGS=-l 4`

---

## 2. Why each change matters

### 2.1 gNB antenna ports (`pdsch_*`, `pusch_*`, `maxMIMO_layers`)

OAI RRC/MAC/L1 derive DL/UL DMRS ports and layer count from these fields. For SISO:

- **1** PDSCH antenna port → single spatial layer DL.
- **1** PUSCH antenna port → UE transmits one layer.
- `maxMIMO_layers = 1` caps scheduling at one layer.

Mismatch (e.g. `nb_tx=1` but `maxMIMO_layers=4`) causes scheduler/L1 vs FHI stream count errors.

### 2.2 `do_CSIRS = 0`, `do_SRS = 0`

Multi-port CSI-RS and SRS require multiple antenna ports. For 1×1 SISO they are disabled to avoid RRC/L1 configuring resources the RU cannot transmit/receive.

### 2.3 `RUs.nb_tx` / `nb_rx`

Controls how many **eAxC IQ streams** OAI drives on FHI 7.2:

| `nb_tx` | eAxC TX | FHI behaviour |
|---------|---------|---------------|
| 4 | PC_ID 0…3 | 4 parallel DL streams |
| **1** | **PC_ID 0 only** | SSB + PDSCH on **antenna port 0** |

With `nb_tx = 1`, SSB and user plane automatically use the single chain (port 0). No `tm_mode.ssb_tx_antennas` needed in E2E.

### 2.4 `sl_ahead`

RU scheduling lead time (slots). 4×4 @ 100 MHz uses **15** for extra FHI/L1 headroom. 1×1 has less per-slot work → **12** is a reasonable start; increase to **15** if logs show `L1 Late` / RU underrun.

Reference values in repo:

| Profile | `sl_ahead` |
|---------|------------|
| 20 MHz E2E 4×4 | 12 |
| 100 MHz E2E 4×4 | 15 |
| 100 MHz E2E **1×1** | **12** |
| 100 MHz TM 1×1 | 10 |

---

## 3. Side-by-side diff (gNB template)

```diff
  gNBs:
-   pdsch_AntennaPorts_XP = 2;
-   pdsch_AntennaPorts_N1 = 2;
-   maxMIMO_layers        = 4;
-   pusch_AntennaPorts    = 4;
-   do_CSIRS              = 1;
-   do_SRS                = 1;
+   pdsch_AntennaPorts_XP = 1;
+   pdsch_AntennaPorts_N1 = 1;
+   maxMIMO_layers        = 1;
+   pusch_AntennaPorts    = 1;
+   do_CSIRS              = 0;
+   do_SRS                = 0;

  RUs:
-   nb_tx    = 4;
-   nb_rx    = 4;
-   sl_ahead = 15;
+   nb_tx    = 1;
+   nb_rx    = 1;
+   sl_ahead = 12;
```

All `servingCellConfigCommon` frequency/BWP/PRACH/TDD fields: **no change** between the two E2E files.

---

## 4. Comparison with 1×1 phy-test (TM) template

Same antenna/RU settings as `002.gnb.sa.tm.band79.100mhz.273.fhi72.1x1.tm3p1.256qam.conf`, but E2E differs:

| Aspect | E2E 1×1 | TM 1×1 |
|--------|---------|--------|
| `DEPLOY_PROFILE` | `monolithic-e2e` | `monolithic-tm` |
| `MODE_IDX` | 3 | 2 |
| `--phy-test` | **no** | yes |
| AMF / NGAP | yes | no (local test) |
| `tm_mode` block | absent | present |
| `disable_harq` | absent | 1 |
| MAC MCS | adaptive (`dl_max_mcs=18`) | fixed TM (`dl_min/max_mcs=27`) |

Use the **E2E** file for real UE attach; use the **TM** file for Keysight/VSA phy-test only.

---

## 5. UE expectations

For SISO cell, UE should use **1 RX / 1 TX** antenna (or at least rank-1 capability):

```text
# Example USRP B210 @ 100 MHz (from gNB log / SIB)
-C 4770000000 -r 273 --numerology 1 --ssb 178
```

UE reporting rank > 1 while gNB is 1×1 can limit throughput but attach may still work if network caps layers at 1.

---

## 6. Deploy workflow

1. Copy or select `002.gnb.sa.e2e.band79.100mhz.273.fhi72.1x1.conf`.
2. Apply antenna / `nb_tx` / `nb_rx` / `sl_ahead` changes above.
3. Configure O-RU M-plane: **single chain → antenna port 0**.
4. Update `oai_gnb_fhi72_env.conf`:
   ```bash
   DEPLOY_PROFILE=monolithic-e2e
   MODE_IDX=3
   GNB_CONF=/etc/oai-gnb/conf/002.gnb.sa.e2e.band79.100mhz.273.fhi72.1x1.conf
   LAST_GNB_TEMPLATE=002.gnb.sa.e2e.band79.100mhz.273.fhi72.1x1.conf
   ```
5. `sudo ./deploy.sh install` (or copy `gnb.conf`) → `sudo ./deploy.sh start`.
6. Verify: one eAxC per direction in FHI logs; UE attach on 273 PRB.

---

## 7. Troubleshooting

| Symptom | Likely cause | Action |
|---------|--------------|--------|
| No RF on ports 1–3 | Expected for 1×1 | Use port 0 only |
| No SSB on spectrum | Wrong O-RU port map | Map eAxC 0 → antenna 0 |
| `L1 Late` / RU drop | `sl_ahead` too low | Try 15 |
| PRACH fail | O-RU PRACH on wrong port | PRACH index 159 + single RX chain |
| 4 streams on wire with 1×1 conf | stale `gnb.conf` | Redeploy / check `GNB_CONF` path |

---

## 8. Related files

| Path | Role |
|------|------|
| `configs/gnb/002.gnb.sa.e2e.band79.100mhz.273.fhi72.1x1.conf` | **1×1 SISO E2E** (target) |
| `configs/gnb/002.gnb.sa.e2e.band79.100mhz.273.fhi72.4x4.conf` | 4×4 E2E reference |
| `configs/gnb/002.gnb.sa.tm.band79.100mhz.273.fhi72.1x1.tm3p1.256qam.conf` | 1×1 phy-test reference |
| `configs/gnb/env/oai_gnb_fhi72_env.conf` | Runtime deploy keys |
| `scripts/gnb/deploy.sh` | Template staging wizard |

---

*Generated for open5g-ran-core: band n79 100 MHz E2E, 4×4 → 1×1 SISO antenna port 0, FHI 7.2.*
