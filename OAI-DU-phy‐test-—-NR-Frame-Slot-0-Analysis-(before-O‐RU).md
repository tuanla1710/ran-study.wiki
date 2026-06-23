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

**On air:** SSB occupies **symbols 2–5**, **20 RB** (~240 subcarriers).

**Frequency on μ=1 CRB grid** (Point A `717388`, SSB `718000`):

| Parameter | Value |
|-----------|-------|
| `offsetToPointA` (15 kHz units) | **30** (Keysight SS/PBCH shows **RB offset 31** — same quantity, 15 kHz SCS) |
| `k_SSB` | **12** → **0** in Keysight MIB (`SsbSubcarrierOffset=0`) |
| SSB start CRB @ 30 kHz | **CRB 15** (`prb_offset = offsetToPointA >> 1`) |
| SSB CRB span | **15–34** (20 RB, 240 SC) |

> **Do not** use Keysight `RBOffset=31` directly as the μ=1 rate-match RB index. Rate-match and overlap math use **CRB 15:34**.

**Per-symbol SSB content** (DU PHY, `ssb_start_symbol = 2`):

| Slot sym | SSB block sym | DU PHY (`nr_pss.c`, `nr_sss.c`, `nr_pbch.c`) |
|----------|---------------|-----------------------------------------------|
| **2** | 0 | **PSS** (`l = ssb_start_symbol`) |
| **3** | 1 | **PBCH + PBCH DMRS** |
| **4** | 2 | **SSS + PBCH + PBCH DMRS** |
| **5** | 3 | **PBCH + PBCH DMRS** |

PHY maps **4 consecutive symbols** (`SL_to_bitmap(ssb_start_symbol, 4)` in `phy_procedures_nr_gNB.c`).

**VSA** (`LG-i79A_20MHz_01_SSB_3.scp` / `keysight_band79_51prb_mcs27_1x1.xml`):

| Parameter | Value | Matches DU? |
|-----------|-------|-------------|
| `SSBlockPattern` | Case C | ✓ |
| `SSB30KSymbolIndex` | Option1 | ✓ → sym **2–5** |
| `SSBActiveIndex` | 0 | ✓ (`ssb_PositionsInBurst_Bitmap=0x1`) |
| `SSBPeriod` | OneFrame (10 ms) | ✓ (`ssb_periodicityServingCell=1`) |
| `HalfFrameIndex` | 0 | ✓ (SSB only in slots 0–9) |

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

1. `phytest_is_ssb_slot()` — **absolute** half-frame slot (`rel_slot < 10` when `ssb_periodicityServingCell=1`)
2. `phytest_ssb_overlap_re()` — sym **2–5** on CRB **15–34** → **960 RE** (4 sym × 240 SC)
3. TBS: full **54296 bits** → rate-matched **47112 bits** (`nr_compute_tbs_from_re`, `nb_re -= 960`)
4. PHY punctures PDSCH REs in `nr_dlsch.c` when `ssb_sym_start ≤ l < ssb_sym_start + 4` (sym **2–5**)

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

**Frequency layout (μ=1 CRB, 51 PRB BWP):**

```
CRB:  0         15──────────34              50
      |← PDSCH only →|← SSB 20 RB →|← PDSCH only →|
      Point A (4760.82 MHz)              4770 MHz (SSB center)
```

Keysight SS/PBCH tab **RB Offset by 15 kHz SCS = 31** is `offsetToPointA` (≈30), **not** CRB 31 on the 30 kHz grid.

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
| **0** | 0 | **Yes** (sym 2–5) | Yes | Rate-matched TBS **47112 bits** |
| **5** | 0 | **No** | Yes | Full TBS **54296 bits** |
| **10** | 0 | **No** | Yes | Full TBS **54296 bits** |
| **15** | 0 | **No** | Yes | Full TBS **54296 bits** |

With `ssb_periodicityServingCell=1` (10 ms), SSB is scheduled only in the **first half-frame** (`slot < 10`). `phytest_is_ssb_slot()` returns false for `rel_slot ≥ 10`, so **slot 10 does not carry SSB** even though it shares `period_slot=0` in DDSUU.

`phytest_is_ssb_slot()` uses **absolute** half-frame slot (`rel_slot`), not `slot % 5`. Only **frame slot 0** (among period-slot-0 frames) has SSB for `SSBActiveIndex=0`.

---

## 7. Summary table — slot 0 contents to O-RU

| Signal | Present? | Symbols | RBs | Notes |
|--------|------------|---------|-----|-------|
| **SSB/PBCH/MIB** | Yes (frame slot **0** only) | 2–5 | CRB 15–34 | PCI=1, 4770 MHz |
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
| 0, 5, 10, 15 | 0 | D | **0 only** | Yes | 1–13 |
| 1, 6, 11, 16 | 1 | D | No | Yes | 1–13 |
| 2, 7, 12, 17 | 2 | S (mixed) | No | Yes | **1–9** (TDA mixed) |
| 3, 8, 13, 18 | 3 | U | No | No | — |
| 4, 9, 14, 19 | 4 | U | No | No | — |

VSA profiles in `configs/vsa/keysight_band79_51prb_mcs27_1x1.xml` (same as `LG-i79A_20MHz_01_SSB_3.scp`):

| Profile | Slots | PDSCH sym | TBS (bits) | Rate-match |
|---------|-------|-----------|------------|------------|
| `DL-SCH1_D` | 1,5,6,10,11,15,16 | 1–13 | 54296 | Off |
| `DL-SCH1_D_SSB` | **0** | 1–13 | **47112** | **On** — CRB **15:34**, sym **2–5** |
| `DL-SCH1_S` | 2,7,12,17 | 1–9 | 35856 | Off |

`DL-SCH1_D_SSB` rate-match pattern (corrected 2026-06-22):

```xml
<RBIndexStr>15:34</RBIndexStr>
<RBBitmap>000000000000000111111111111111111110000000000000000</RBBitmap>
<SymbolBitmap>00111100000000</SymbolBitmap>   <!-- MSB = sym 0 → sym 2,3,4,5 -->
<TransportBlockSize>47112</TransportBlockSize>
```

UCI / UL-SCH: disabled; UL slots only (`3,4,8,9,13,14,18,19`) — **not** slot 0.

---

## 9. SSB symbols — DU transmit vs VSA receive (slot 0)

### 9.1 Slot and symbol window

| Item | DU | VSA (`SSB_3.scp`) |
|------|-----|-------------------|
| SSB frame slot | **0** (every 10 ms) | SS/PBCH on slot **0** |
| SSB OFDM symbols | **2, 3, 4, 5** | Case C Option1 → **2–5** |
| Symbol 0 | Empty (no PDSCH) | Not part of SSB |
| Symbol 1 | PDSCH data | PDSCH (no SSB overlap) |
| Symbols 6–13 | PDSCH data | PDSCH (sym 13 = last data) |

### 9.2 Slot 0 symbol map (aligned)

```
Sym:  0    1    2       3       4       5       6-12    13
      |    |    |       |       |       |       |       |
      emp  PDSCH PSS    PBCH    SSS+    PBCH    PDSCH   PDSCH
                +DMRS   +PBCH   +DMRS   +DMRS   data    data
                [-------- SSB + rate-match (CRB 15-34) --------]
```

### 9.3 Source references (SSB symbols)

| File | Role |
|------|------|
| `nr_mac_common.c` | `get_ssb_start_symbol()` → `symbol_ssb_AC[0]=2` (band 79, Case C) |
| `nr_parms.c` | `nr_get_ssb_start_symbol()` — PHY absolute symbol index |
| `gNB_scheduler_bch.c` | `schedule_nr_mib()` — SSB PDU when `ssb_start_symbol/14 == rel_slot` |
| `phy_procedures_nr_gNB.c` | `nr_common_signal_procedures()` — 4-symbol SSB TX |
| `nr_pss.c` / `nr_sss.c` / `nr_pbch.c` | PSS sym 2, SSS sym 4, PBCH/DMRS sym 3–5 |
| `gNB_scheduler_phytest.c` | `phytest_ssb_overlap_re()` — punch sym 2–5, CRB 15–34 |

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

#### B. UL channels — fixed in current XML (no slot 0)

| Channel | SlotIndexStr | Status |
|---------|--------------|--------|
| **UCI1** | `3,4,8,9,13,14,18,19` | **Disabled** — UL slots only |
| **UL-SCH1** | UL slots only | **Disabled** |

Older profiles (`SSB.scp`, `SSB_1.scp`) had **UCI1 on slot 0 sym 13** — wrong for DL phy-test. Current `SSB_3.scp` / `keysight_band79_51prb_mcs27_1x1.xml` does **not** schedule UCI on slot 0.

OAI phy-test on slot 0 sym 13 transmits **PDSCH 256-QAM data**, not PUCCH/PUSCH.

#### C. Rate-match RB range — was wrong, now fixed

Earlier `DL-SCH1_D_SSB` used `RBIndexStr 31:50` (confused Keysight 15 kHz RB offset with μ=1 CRB). Correct value: **CRB 15:34** (matches DU `phytest_ssb_overlap_re()` and Keysight Signal Studio grid).

#### D. SSB auto-detect off

Screenshot: **SSB / PDCCH / PDSCH Auto Detect = Off**. Manual channel profile must match exactly; any mismatch on slot 0 hits symbols 2–5 hardest.

### 10.4 Symbol 13 slot diagram (OAI vs VSA)

```
Slot 0 (DL) — symbol index:

Sym:  0    1    2    3    4    5    6   ...   11   12   13
      |    |    [---- SSB/PBCH ----]    |    ...  DMRS  |  PDSCH
      empty PDSCH  punctured PDSCH       full PDSCH      last data sym
                                    (DMRS@2,7,11)

OAI TX on sym 13:  PDSCH 256-QAM (51 PRB)  ✓
VSA DL-SCH1_D_SSB: PDSCH sym 1-13, rate-match 2-5  ✓
VSA UCI1 (old profiles): UL PUCCH on slot 0  ✗ — removed in SSB_3
```

### 10.5 Recommended VSA setup (fix EVM)

1. **Import** `LG-i79A_20MHz_01_SSB_3.scp` or `keysight_band79_51prb_mcs27_1x1.xml` (re-import after edits).

2. **Slot 0** (SSB + PDSCH with `--D 7`):
   - Enable **`DL-SCH1_D_SSB`** (rate-match CRB 15:34, sym 2–5, TBS **47112**)
   - Enable **SS/PBCH** (sym 2–5)
   - Do **not** use `DL-SCH1_D` on slot 0 (wrong TBS 54296)

3. **Other full-DL slots** (1, 5, 6, 10, 11, 15, 16): use **`DL-SCH1_D`**.

4. **Mixed slots** (2, 7, 12, 17): use **`DL-SCH1_S`**.

5. **Disable** UCI / UL-SCH for DL-only EVM (already disabled in SSB_3 profile).

6. **Verify DU log** on slot 0:

   ```bash
   grep 'SSB rate-match.*overlap_re' /var/log/oai-gnb/du.log | head
   ```

   Expect: `overlap_re=960`, `tbs=5889` (bytes) = **47112 bits** in VSA.

7. **Alternative:** `--D 6` skips period slot 0 → measure only `DL-SCH1_D` slots (no slot 0).

### 10.6 Per-slot profile matrix

| Frame slot | SSB? | VSA profile | DU TBS (bits) |
|------------|------|-------------|---------------|
| **0** | Yes | `DL-SCH1_D_SSB` + SS/PBCH | 47112 |
| 1, 5, 6, 11, 15, 16 | No | `DL-SCH1_D` | 54296 |
| 10 | No | `DL-SCH1_D` | 54296 |
| 2, 7, 12, 17 | No | `DL-SCH1_S` | 35856 |

### 10.7 Quick decision tree

```
EVM spike on slot 0?
├─ Spike at sym 2–5  → Wrong rate-match RB (use CRB 15:34, not 31:50) or wrong TBS (use 47112)
├─ Spike at sym 13 only → Old VSA profile with UCI on slot 0; re-import SSB_3
├─ Spike at sym 0      → VSA includes sym 0; OAI leaves sym 0 empty (start sym 1)
└─ Flat sym 6–13     → DU OK; check VSA uses DL-SCH1_D_SSB on slot 0
```

---

## 12. DMRS location on DU (vs Keysight VSA)

Verified against OAI source for default phy-test (`--D 7`, MCS 27, 256-QAM, full DL TDA sym **1–13**).

### 12.1 Configuration chain

| Parameter | gNB conf / RRC | VSA (your screenshot) | Match? |
|-----------|----------------|----------------------|--------|
| `dmrs_TypeA_Position` | `0` → **pos2** | `DMRS-typeA-pos: 2` | ✓ |
| `dmrs_AdditionalPosition` | **pos1** (`nr_radio_config.c`) | `DMRS-add-pos: 1` | ✓ |
| PDSCH mapping | **Type A** | `PDSCH Mapping: Type A` | ✓ |
| DMRS config | **Type 1** (default, `dmrs_Type=NULL`) | `DMRS Configuration: Type 1` | ✓ |
| DMRS duration | **Single symbol** (`maxLength=NULL` → 1) | `DMRS Duration: Single Symbol` | ✓ |
| DCI format (phy-test) | **1_1** (256-QAM patch forces 1_1) | Implicit for MCS 27 / Table 51312 | ✓ |
| PDSCH symbols | **1–13** (start=1, len=13) | VSA shows **0–13** | **✗ sym 0** |

### 12.2 DMRS symbol positions (computed from `fill_dmrs_mask()`)

Source: `nr_mac_common.c` → `fill_dmrs_mask()`, 38.211 Table 7.4.1.1.2-3 / 38.214 Table 5.1.2.1-1.

**Full DL slot** (TDA: `startSymbol=1`, `NrOfSymbols=13`, mapping Type A):

```
l0 = 2                          (dmrs_TypeA_Position = pos2)
ld = startSymbol + NrOfSymbols = 14
row = ld - 2 = 12
column = dmrs_AdditionalPosition = 1   (pos1)
l' from table = 2048  →  bit 11 set
l0_shift = (1 << 2) = 4               →  bit 2 set
dl_dmrs_symb_pos = 0x804 = 2052       →  DMRS at symbols 2 and 11
```

```
Symbol:  0    1    2    3    4    5    6    7    8    9   10   11   12   13
         |    |    D    |    |    |    |    |    |    |    |    D    |    |
              PDSCH  ^DMRS                              PDSCH  ^DMRS  PDSCH
              data   l0=2                               data   add    data
              (empty sym 0 on DU — no PDSCH)
```

**Mixed slot** (TDA: sym **1–9**, `NrOfSymbols=9`, same DMRS config):

```
ld = 10, row = 8, column = 1  →  l' = 128 | 4 = 132 = 0x84  →  DMRS at symbols 2 and 7
```

| Slot type | PDSCH symbols (DU) | DMRS symbols (DU) | VSA profile |
|-----------|-------------------|-------------------|-------------|
| Full DL (D) | 1–13 | **2, 11** | `DL-SCH1_D` |
| Mixed (S) | 1–9 | **2, 7** | `DL-SCH1_S` |

### 12.3 DMRS subcarrier positions (frequency)

From `get_dl_dmrs_params()` with **DCI 1_1**, **1 layer**:

- `numDmrsCdmGrpsNoData = 1`
- `dmrsConfigType = Type 1` → **6 RE/RB** per DMRS symbol
- Subcarriers within RB: **0, 2, 4, 6, 8, 10** (comb-2 pattern)

Matches Keysight RB resource map (red at SC 0,2,4,6,8,10).

### 12.4 PHY mapping (`nr_dlsch.c`)

`dlDmrsSymbPos` bitmask from MAC is used directly:

```c
if (rel15->dlDmrsSymbPos & (1 << l_symbol))  // map DMRS on symbols 2 and 11
```

TBS / RE counting uses `get_num_dmrs(dlDmrsSymbPos) == 2` DMRS occasions × 6 RE/RB.

### 12.5 DU vs VSA — remaining mismatches

| Item | DU | VSA (screenshot) | Impact |
|------|-----|------------------|--------|
| **Symbol 0** | Empty (no PDSCH) | Included in DL-SCH1 (sym 0–13) | EVM error on sym 0 if VSA expects data |
| **Symbol 13** | PDSCH **data only** (no DMRS) | Same in RB map | OK if profile aligned |
| **Slot 0 + SSB** | Rate-match sym 2–5, CRB 15–34, TBS 47112 bits | `DL-SCH1_D_SSB` (fixed RB) | EVM spike sym 2–5 if RB 31:50 or TBS 54296 |

**Conclusion:** DMRS **time** (sym 2, 11) and **frequency** (Type 1, 6 RE) on the DU **match** Keysight. The main alignment gaps are **symbol 0** (DU empty vs VSA included) and **slot 0 SSB** (rate-match / TBS), not DMRS position.

### 12.5 Source references

| File | Function |
|------|----------|
| `nr_radio_config.c` | `dmrs_AdditionalPosition = pos1`, TDA sym 1–13 |
| `gNB_scheduler_primitives.c` | `get_dl_dmrs_params()`, forces DCI 1_1 in phy-test |
| `nr_mac_common.c` | `fill_dmrs_mask()`, Table 7.4.1.1.2-3 |
| `gNB_scheduler_dlsch.c` | `pdsch_pdu->dlDmrsSymbPos` |
| `nr_dlsch.c` | DMRS RE mapping + SSB puncturing |

---

## 13. Source code references

| File | Role |
|------|------|
| `gNB_scheduler.c` | Main scheduler; calls MIB, SIB1, CSI-RS, phy-test PDSCH |
| `gNB_scheduler_bch.c` | `schedule_nr_mib()`, `schedule_ssb()`, `schedule_nr_sib1()` |
| `gNB_scheduler_phytest.c` | `nr_preprocessor_phytest()`, `--D` bitmap, SSB rate-match |
| `phy_procedures_nr_gNB.c` | `phy_procedures_gNB_TX()` — SSB + PDSCH generation |
| `nr_dlsch.c` | PDSCH encoding; SSB RE puncturing |
| `nr_mac_common.c` | `get_ssb_start_symbol()` |
| `nr_pss.c` / `nr_sss.c` / `nr_pbch.c` | PSS/SSS/PBCH symbol mapping |
| `configs/vsa/LG-i79A_20MHz_01_SSB_3.scp` | VSA channel profile (mirror of keysight XML) |

---

*Created 2026-06-22 — OAI DU phy-test slot 0 analysis for Band n79 DDSUU default config.*

*Updates:*
- *§10: symbol 13 / VSA EVM investigation*
- *§9: SSB symbols DU vs VSA; §3.1 CRB 15–34; §6 slot 10 no SSB; `DL-SCH1_D_SSB` rate-match fix (CRB 15:34, TBS 47112)*
