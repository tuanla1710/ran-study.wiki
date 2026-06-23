# OAI DU phy-test — NR Frame Slot 0 Analysis (before O-RU)

Source-code analysis of what OAI inserts into the **NR downlink resource grid at frame slot 0** before FHI 7.2 sends IQ to the O-RU.

**Config:** `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam.conf`  
**Env defaults:** `configs/gnb/env/oai_gnb_fhi72_env.conf` (`MODE_IDX=2`, monolithic phy-test)  
**Related:** [`phytest_mode_d_option_explaination.md`](phytest_mode_d_option_explaination.md), [`testguide_10d.md`](testguide_10d.md)

---

## 1. Default operating point

| Item | Value |
|------|-------|
| TDD pattern | **DDSUU** (5 slots @ 30 kHz, 2.5 ms period) |
| Slot 0 type | **Full DL** (period slot 0 = D) |
| Band / BW | n79, **51 PRB** (20 MHz), 30 kHz |
| Center / SSB | **4770 MHz** (`absoluteFrequencySSB = 718000`) |
| Point A | 4760.82 MHz (`dl_absoluteFrequencyPointA = 717388`) |
| MIMO | **1×1** (`maxMIMO_layers = 1`) |
| CLI (`oai-du.service` + env) | `--phy-test -m 27 -M 51 --D 7 --phytest-ssb-rate-match 1 --phytest-no-pdcch 1` |
| UE | Pre-configured **RNTI 0x1234** (phy-test) |
| `do_CSIRS` | **0** → no NZP CSI-RS for TM |
| `disable_harq` | **1** |

**TDD block in conf:**

```
dl_UL_TransmissionPeriodicity = 5    # 2.5 ms → 5 slots
nrofDownlinkSlots             = 2
nrofDownlinkSymbols           = 10   # mixed slot S
nrofUplinkSlots               = 2
nrofUplinkSymbols             = 2
```

**`--D 7`** = `0b111` → PDSCH on period slots **0, 1, 2** (two full DL + mixed S).

---

## 2. End-to-end path (slot 0)

```mermaid
flowchart TB
    subgraph MAC["MAC scheduler (gNB_scheduler.c)"]
        MIB["schedule_nr_mib() → SSB PDU"]
        SIB["schedule_nr_sib1() → usually NOT slot 0"]
        CSI["nr_csirs_scheduling() → skip (do_CSIRS=0)"]
        PDSCH["nr_preprocessor_phytest() → PDSCH PDU"]
    end

    subgraph NFAPI["NFAPI / FAPI"]
        DL_TTI["DL_TTI_request: SSB + PDSCH PDUs"]
        TX["TX_data_request: PDSCH TB bytes"]
    end

    subgraph PHY["L1 TX (phy_procedures_gNB_TX)"]
        SSB_PHY["nr_common_signal_procedures() → SSB/PBCH"]
        PDSCH_PHY["nr_generate_pdsch() → LDPC + RE map"]
        TXF["txdataF_BF — freq-domain IQ grid"]
    end

    subgraph FHI["FHI 7.2 / xRAN"]
        XRAN["xran_fh_tx_send_slot()"]
        ECPRI["eCPRI U-plane Msg 0 → O-RU"]
    end

    MIB --> DL_TTI
    PDSCH --> DL_TTI
    PDSCH --> TX
    DL_TTI --> SSB_PHY
    DL_TTI --> PDSCH_PHY
    TX --> PDSCH_PHY
    SSB_PHY --> TXF
    PDSCH_PHY --> TXF
    TXF --> XRAN --> ECPRI
```

MAC runs every slot inside `gNB_dlsch_ulsch_scheduler()` → `gNB_scheduler()`:

| Step | Function | Slot 0 effect |
|------|----------|---------------|
| 1 | `schedule_nr_mib()` | SSB PDU if SSB start symbol in slot 0 |
| 2 | `schedule_nr_sib1()` | SIB1 only if Type0 CSS slot == 0 (usually **not**) |
| 3 | `nr_csirs_scheduling()` | No CSI-RS (`do_CSIRS=0`) |
| 4 | `nr_schedule_ue_spec()` → `nr_preprocessor_phytest()` | PDSCH if period slot in `--D` bitmap |

Source: `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler.c`

---

## 3. Signals inserted at slot 0

### 3.1 SSB / PBCH / MIB — **YES** (on SSB frames)

**Config:**

| Parameter | Value |
|-----------|-------|
| `ssb_PositionsInBurst_Bitmap` | `0x1` → SSB index 0 only |
| `ssb_periodicityServingCell` | `1` → **10 ms** |
| `physCellId` | 1 |
| `dmrs_TypeA_Position` | 0 → **pos2** |
| `ssPBCH_BlockPower` | -11 dBm |

Band n79 @ 30 kHz uses SSB **Type C** → start symbol `symbol_ssb_AC[0] = **2**` (`nr_mac_common.c` → `get_ssb_start_symbol()`).

`schedule_nr_mib()` (`gNB_scheduler_bch.c`) adds an **SSB PDU** when:

- Frame matches SSB periodicity (every 10 ms for `ssb_periodicityServingCell=1`)
- Slot is in first half-frame (`slot < 10` @ 30 kHz)
- `ssb_start_symbol / 14 == rel_slot` → **slot 0**

**SSB PDU contents (`NFAPI_NR_DL_TTI_SSB_PDU_TYPE`):**

| Field | Content |
|-------|---------|
| PBCH payload | **MIB** (24 bits); re-encoded when `slot==0 && (frame&7)==0` |
| SSB index | 0 |
| PCI | 1 |
| kSSB / offsetToPointA | 20 RB SSB block placement |
| Beam | 1×1 (`dig_bf_interfaces = 1`) |

**On air:** SSB occupies **symbols 2–5**, **20 RB** (~240 subcarriers) at configured offset (Keysight profile: ~RB offset 31).

---

### 3.2 PDSCH (phy-test DL-SCH) — **YES** (`--D 7`)

`--D 7` includes period slot 0 (bit 0). `nr_preprocessor_phytest()` (`gNB_scheduler_phytest.c`):

```c
int slot_period = slot % mac->frame_structure.numb_slots_period;
if (!is_xlsch_in_slot(dlsch_slot_bitmap, dlsch_slot_modval, slot_period))
  return;
```

**PDSCH parameters (default env):**

| Parameter | Value |
|-----------|-------|
| RNTI | **0x1234** |
| MCS | **27** (256-QAM, table 51312) |
| PRB | **51** (full BWP) |
| Layers | **1** |
| TDA | Full DL → sym **1–13** (13 symbols) |
| DMRS | Type A **pos2** → DMRS at symbol **2** |
| PDCCH | **Disabled** (`--phytest-no-pdcch 1`) |
| HARQ | Off (`disable_harq=1`) |
| Payload | Phy-test **padding** (exact TBS, no RLC user data) |

**SSB rate-match on slot 0** (`--phytest-ssb-rate-match 1`):

1. `phytest_is_ssb_slot()` — uses **absolute** slot index (not TDD period slot)
2. `phytest_ssb_overlap_re()` — overlap with SSB region (~**960 RE** typical)
3. Reduced TBS vs full slot (~54296 B → smaller on SSB slots)
4. PHY punctures PDSCH REs in `nr_dlsch.c` (`OAI_PHYTEST_SSB_RATE_MATCH`)

Outputs: `NFAPI_NR_DL_TTI_PDSCH_PDU_TYPE` + transport block in `TX_data_request`.

---

### 3.3 PDCCH — **NO**

`phytest_no_pdcch = 1` → no DCI, no PDCCH PDU, `cce_index = -1`. Keysight TM data-only waveform.

---

### 3.4 SIB1 — **usually NOT on slot 0**

`schedule_nr_sib1()` fires only when `slotP == type0_PDCCH_CSS_config->slot`.

With `initialDLBWPcontrolResourceSetZero = 12`, `initialDLBWPsearchSpaceZero = 0`, SIB1 is typically scheduled on **slot 1** (Type0-PDCCH CSS after SSB), not slot 0.

Slot 0 still carries **MIB inside PBCH** (part of SSB), but not the separate **SIB1 PDSCH**.

---

### 3.5 CSI-RS — **NO**

`do_CSIRS = 0` in gNB conf → `nr_csirs_scheduling()` does not add NZP CSI-RS PDUs for TM.

---

### 3.6 UL — **nothing in slot 0**

DDSUU slot 0 is DL. No PUSCH TX. Minimal UL scheduling (no PDCCH → no DL HARQ-ACK PUCCH for phy-test PDSCH).

---

## 4. Slot 0 resource grid (14 symbols × 51 PRB)

```
Symbol:  0    1    2    3    4    5    6    7    8    9   10   11   12   13
         |----|----|----|----|----|----|----|----|----|----|----|----|----|
Sym 0:   [ empty — phy-test TDA patch: sym 0 unused for PDSCH ]

Sym 1:   [======== PDSCH 51 PRB (256-QAM test data) ========================]

Sym 2:   [== PDSCH ==][ SSB/PBCH block (20 RB, center) ][==== PDSCH =======]
              ^DMRS pos2     ^SSB start (PCI=1, MIB in PBCH)
              overlap: PDSCH REs punctured (rate-match)

Sym 3-5: [  PDSCH outer RBs  ][ SSB sym 3-5 / PBCH ][  PDSCH outer RBs  ]
                              (center REs: SSB wins, PDSCH punctured)

Sym 6-13:[============== PDSCH full 51 PRB, no SSB overlap =================]

Legend:
  SSB/PBCH  = SS/PBCH (4 symbols, 20 RB)
  PDSCH     = UE 0x1234 DL-SCH, MCS 27, Keysight TM padding
  PDCCH     = (none)
  CSI-RS    = (none)
```

**Frequency layout (conceptual):**

```
Point A ───────────────────────────────────────────────────────►
         |← 51 PRB BWP (4760.82 MHz area) →|
                    |← ~20 RB SSB @ ~RB31 →|
                              4770 MHz center
```

---

## 5. PHY → FHI → O-RU processing

`phy_procedures_gNB_TX()` (`phy_procedures_nr_gNB.c`) for slot 0:

| Step | Action |
|------|--------|
| 1 | Clear `txdataF` for slot |
| 2 | Process `DL_TTI_request` PDUs in order: **SSB** → (no PDCCH) → **PDSCH** |
| 3 | `nr_common_signal_procedures()` — map PSS/SSS/PBCH (symbols 2–5) |
| 4 | `nr_generate_pdsch()` — LDPC, scramble, 256-QAM, map sym 1–13; puncture SSB overlap |
| 5 | Phase compensation → `txdataF_BF` |
| 6 | `xran_fh_tx_send_slot()` — pack freq-domain IQ per symbol/PRB |
| 7 | eCPRI **U-plane Msg 0** over DPDK → O-RU |
| 8 | O-RU: decompress → IFFT → RF @ 4770 MHz |

---

## 6. DDSUU trap: “period slot 0” ≠ always SSB slot

In DDSUU, **period slot 0** maps to **four** frame slots per 20-slot frame:

| Frame slot | Period slot | SSB? | PDSCH (`--D 7`)? | TBS / notes |
|------------|-------------|------|------------------|-------------|
| **0** | 0 | **Yes** | Yes | Rate-matched TBS (SSB overlap) |
| **5** | 0 | **No** | Yes | Full TBS (~54296 B) |
| **10** | 0 | **Yes** | Yes | Rate-matched TBS |
| **15** | 0 | **No** | Yes | Full TBS |

`phytest_is_ssb_slot()` uses **absolute** half-frame slot (`rel_slot`), not `slot % 5`. Slots 5 and 15 share `period_slot=0` but carry **no SSB** — important for VSA slot-to-slot EVM comparison.

---

## 7. Summary table — slot 0 contents to O-RU

| Signal | Present? | Symbols | RBs | Notes |
|--------|------------|---------|-----|-------|
| **SSB/PBCH/MIB** | Yes (frames 0,10,20…) | 2–5 | 20 | PCI=1, 4770 MHz |
| **PDSCH (0x1234)** | Yes | 1–13 | 51 | MCS 27, 256-QAM |
| **PDCCH/DCI** | No | — | — | `--phytest-no-pdcch 1` |
| **SIB1 PDSCH** | Usually no | — | — | Typically slot 1 |
| **CSI-RS** | No | — | — | `do_CSIRS=0` |
| **PRS** | No | — | — | Not configured |

**Slot 0 composite waveform:** SSB (sync + MIB) + full-bandwidth phy-test PDSCH, with SSB–PDSCH rate matching on overlapping REs → IQ over FHI 7.2 eCPRI → O-RU RF.

---

## 8. Other slots (quick reference, DDSUU + `--D 7`)

| Frame slot | Period | Type | SSB? | PDSCH? | PDSCH symbols |
|------------|--------|------|------|--------|---------------|
| 0, 5, 10, 15 | 0 | D | 0,10 only | Yes | 1–13 |
| 1, 6, 11, 16 | 1 | D | No | Yes | 1–13 |
| 2, 7, 12, 17 | 2 | S (mixed) | No | Yes | **1–9** (TDA mixed) |
| 3, 8, 13, 18 | 3 | U | No | No | — |
| 4, 9, 14, 19 | 4 | U | No | No | — |

VSA profiles in `configs/vsa/keysight_band79_51prb_mcs27_1x1.xml`:

- `DL-SCH1_D` — slots **1,5,6,10,11,15,16** (full DL TBS 54296; **slot 0 excluded**)
- `DL-SCH1_S` — slots 2,7,12,17 (mixed TBS)
- `DL-SCH1_D_SSB` — slot 0 only (rate-match + reduced TBS; use with `--D 7` on SSB frames)

---

## 10. Slot 0 / Symbol 13 — EVM issue analysis

Analysis of Keysight **5G NR Modulation Analysis** EVM vs symbol (Band n79, DDSUU, `--D 7`, MCS 27) and the reported **slot 0 symbol 13** problem.

### 10.1 What the VSA screenshot shows

| Panel | Observation |
|-------|-------------|
| IQ constellation | Clean **256-QAM** grid → bulk PDSCH is correct |
| RMS EVM vs symbol | **Large spike at measurement start** (symbols ~0–5), then ~1–2% RMS |
| Error summary | RMS **1.64%**, Peak **10.88%**, sync on **SS Block** |

The dominant spike in **RMS Error Vector Time** is at the **beginning of the capture** (first ~5 OFDM symbols of the demodulated channel), **not** at relative symbol index 13 within a normal DL slot.

Map to NR slot 0:

| Relative symbol (0–13) | OAI content | Typical EVM impact |
|------------------------|-------------|-------------------|
| **0** | Empty (no PDSCH; TDA starts sym 1) | High if VSA expects data |
| **1** | PDSCH data start | OK |
| **2–5** | **SSB/PBCH** overlaps PDSCH center RBs | **High** if rate-match / TBS wrong |
| **6–12** | Full PDSCH | Low (~1–2%) |
| **13** | Last PDSCH symbol (data only) | Should be low if profile correct |

So the visible spike aligns with **symbols 0–5 (SSB region)**, not symbol 13 alone. Peak EVM 10.88% is likely from **SSB overlap** or **wrong channel profile on slot 0**, not from FHI dropping symbol 13.

### 10.2 OAI behaviour at slot 0 symbol 13 (source code)

**MAC TDA** (`nr_radio_config.c` patch): full DL → `startSymbolIndex=1`, `nrOfSymbols=13` → covers symbols **1…13** inclusive.

**SSB rate-match** (`nr_dlsch.c`): puncturing applies only when  
`ssb_sym_start ≤ l_symbol < ssb_sym_start + 4` (symbols **2–5** for band n79):

```39:40:sources/openairinterface5g-v26.w14/openair1/PHY/NR_TRANSPORT/nr_dlsch.c
  if (l_symbol < ssb_sym_start || l_symbol >= ssb_sym_start + 4)
    return 0;
```

**Symbol 13 is outside the SSB window** → full 51 PRB PDSCH, no SSB puncture, normal RE count for TBS.

**DMRS** (VSA / OAI): Type A **pos2**, `DMRSaddpos=1` → DMRS on symbols **2, 7, 11** (not 13). Symbol 13 is **data-only**; channel estimate extrapolation may add slight EVM rise at slot end, but not 10% peak.

**FHI 7.2** (`oaioran.c`): symbol 13 is transmitted like any other DL symbol (`sym_idx` 0…13 loop, no special case).

**Conclusion (DU side):** No known OAI bug that corrupts **only** symbol 13 on slot 0. Symbol 13 should carry valid 256-QAM PDSCH.

### 10.3 VSA / Keysight profile conflicts (root cause)

The Signal Studio XML (`keysight_band79_51prb_mcs27_1x1.xml`) has channels that **conflict** with OAI phy-test on slot 0:

#### A. `DL-SCH1_D` does not include slot 0

```xml
<SlotIndexStr>1,5,6,10,11,15,16</SlotIndexStr>
<FirstSymbol>1</FirstSymbol>
<LastSymbol>13</LastSymbol>
<TransportBlockSize>54296</TransportBlockSize>
```

Slot **0 is excluded**. If VSA demods slot 0 with `DL-SCH1_D` (or auto wrong profile):

- TBS = 54296 but DU sends **rate-matched smaller TBS** on SSB slots → EVM blow-up on **symbols 2–5** (matches screenshot spike).

#### B. Phantom **UL** channels on slot 0

| Channel | SlotIndexStr | Symbols | Problem |
|---------|--------------|---------|---------|
| **UCI1** | `0` | **13 only** (`FirstSymbol=13`) | Expects **PUCCH/UCI** on DL slot 0 sym 13 |
| **UL-SCH1** | `0:19` | **0–13** (full slot) | Expects **PUSCH** on all slots including DL |

OAI phy-test on slot 0 transmits **PDSCH 256-QAM on symbol 13**, not PUCCH or PUSCH. If VSA enables **UCI1** or **UL-SCH1**, symbol 13 on slot 0 is misinterpreted → localized EVM error at **symbol 13**.

#### C. SSB auto-detect off

Screenshot: **SSB / PDCCH / PDSCH Auto Detect = Off**. Manual channel profile must match exactly; any mismatch on slot 0 hits symbols 2–5 hardest.

### 10.4 Symbol 13 slot diagram (OAI vs VSA)

```
Slot 0 (DL) — symbol index:

Sym:  0    1    2    3    4    5    6   ...   11   12   13
      |    |    [---- SSB/PBCH ----]    |    ...  DMRS  |  PDSCH
      empty PDSCH  punctured PDSCH       full PDSCH      last data sym
                                    (DMRS@2,7,11)

OAI TX on sym 13:  PDSCH 256-QAM (51 PRB)  ✓
VSA UCI1 on sym 13: expects UL PUCCH      ✗ conflict
VSA UL-SCH1:       expects PUSCH entire slot ✗ conflict
```

### 10.5 Recommended VSA setup (fix EVM)

1. **Disable** or remove for DL-only phy-test measurement:
   - `UCI1` (slot 0, sym 13)
   - `UL-SCH1` (slots 0:19)
   - `CSI-RS1` (disabled already)

2. **Slot 0 PDSCH** (if `--D 7` includes slot 0):
   - Use **`DL-SCH1_D_SSB`** profile (rate-match enabled, reduced TBS), **or**
   - Set DU `--D 6` (exclude period slot 0) and use **`DL-SCH1_D`** only on slots 1,5,6,…

3. **Per-slot profiles** (match XML intent):

   | Slots | VSA profile | DU `--D` |
   |-------|-------------|----------|
   | 0, 10 (SSB) | `DL-SCH1_D_SSB` + rate-match | 7 + `--phytest-ssb-rate-match 1` |
   | 1,5,6,11,15,16 | `DL-SCH1_D` | 7 |
   | 2,7,12,17 | `DL-SCH1_S` | 7 |

4. **Verify DU log** on slot 0:

   ```bash
   grep 'SSB rate-match.*overlap_re' /var/log/oai-gnb/du.log | head
   ```

   Match VSA `TransportBlockSize` to log `tbs=` for slot 0.

5. **Isolate symbol 13**: In VSA, plot EVM for **DL-SCH only**, sym **13 only**, slot **0** — if EVM is good with UCI/UL disabled, root cause was **UCI1/UL-SCH1**, not DU PHY.

### 10.6 Quick decision tree

```
EVM spike on slot 0?
├─ Spike at sym 2–5  → Wrong TBS / no rate-match on SSB slot (use DL-SCH1_D_SSB)
├─ Spike at sym 13 only → Disable VSA UCI1 + UL-SCH1 on slot 0
├─ Spike at sym 0      → VSA includes sym 0; OAI leaves sym 0 empty (start sym 1)
└─ Flat sym 6–13     → DU OK; fix VSA channel list only
```

---

## 11. Source code references

| File | Role |
|------|------|
| `gNB_scheduler.c` | Main scheduler; calls MIB, SIB1, CSI-RS, phy-test PDSCH |
| `gNB_scheduler_bch.c` | `schedule_nr_mib()`, `schedule_ssb()`, `schedule_nr_sib1()` |
| `gNB_scheduler_phytest.c` | `nr_preprocessor_phytest()`, `--D` bitmap, SSB rate-match |
| `phy_procedures_nr_gNB.c` | `phy_procedures_gNB_TX()` — SSB + PDSCH generation |
| `nr_dlsch.c` | PDSCH encoding; SSB RE puncturing |
| `nr_mac_common.c` | `get_ssb_start_symbol()` |
| `oran-init.c` / `oaioran.c` | FHI 7.2 xRAN TX to O-RU |

---

*Created 2026-06-22 — OAI DU phy-test slot 0 analysis for Band n79 DDSUU default config. §10 added: symbol 13 / VSA EVM investigation.*
