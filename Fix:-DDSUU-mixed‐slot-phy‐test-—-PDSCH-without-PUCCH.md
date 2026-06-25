# Fix: DDSUU mixed-slot phy-test — PDSCH without PUCCH

**File:** `sources/openairinterface5g-v26.w14/openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_phytest.c`  
**Tag:** `__PORTING_TESTMODE__` — LATUAN 2026.06.16  
**Lines:** ~251–265 (inside `nr_preprocessor_phytest()`)

---

## Summary

On **DDSUU** TDD, period slot **2** (and frame slots **2, 7, 12, 17**) is a **mixed slot (S)** with short DL PDSCH (`DL-SCH1_S`, sym 1–9). When **PDCCH is enabled**, stock OAI skips PDSCH if **PUCCH / HARQ-ACK** scheduling fails (`alloc < 0`). PUCCH often fails on mixed slots in phy-test (few UL symbols, no real UE).

The patch allows **PDSCH on mixed slots only** when PUCCH allocation fails; **full DL slots** still skip PDSCH if PUCCH fails (stock behaviour).

---

## TDD pattern (DDSUU, 2.5 ms, 30 kHz)

```
Period slot:  0      1      2           3      4
              ┌──────┬──────┬───────────┬──────┬──────┐
Type:         D      D      S (mixed)   U      U
PDSCH (--D 7) ✓      ✓      ✓ sym 1–9   —      —
VSA channel   DL_SSB DL_D   DL_S       —      UL-SCH (separate)
              slot0  slot1  slot2
              └──────────────────────── frame slots repeat every 5 ──►
```

### Mixed slot 2 — symbol view

```
sym:  0  1  2  3  4  5  6  7  8  9 │ 10 11 12 13
      ─── PDSCH (DL) ──────────────│── UL / guard ──
      DMRS @2, @7 (9-symbol TDA)   │  no PDSCH
```

Config reference: `configs/gnb/000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam.conf`

- `dl_UL_TransmissionPeriodicity = 5`
- `nrofDownlinkSlots = 2`, `nrofDownlinkSymbols = 10`
- `nrofUplinkSlots = 2`, `nrofUplinkSymbols = 2`
- `tm_mode.dl_bitmap = 7` → slots 0, 1, 2 in period

---

## Problem (stock OAI)

```
PDCCH on → schedule PUCCH (nr_acknack_scheduling)
                │
                ├─ alloc >= 0  → PDSCH + PUCCH
                │
                └─ alloc < 0   → return; SKIP PDSCH   ← breaks slot S
```

**Symptom:** No PDSCH on slots 2, 7, 12, 17 → Keysight `DL-SCH1_S` missing on air.

**Why PUCCH fails on mixed slot S:**

- `nr_acknack_scheduling()` needs a future **UL slot** for HARQ-ACK.
- Mixed-slot UL region has **few symbols**; OAI may skip (`num_ul_symbols < 2` in `gNB_scheduler_uci.c`).
- Phy-test has **no real UE** to send ACK.

---

## Fix (patch logic)

```c
alloc = nr_acknack_scheduling(...);
if (alloc < 0 && mixed_slot) {
  /* mixed slot: keep PDSCH without DL HARQ-ACK */
  alloc = -1;
} else if (alloc < 0) {
  return;  /* full DL slot: stock behaviour */
}
```

### Decision flow

```
nr_acknack_scheduling()
         │
    alloc >= 0 ? ──yes──► PDSCH + PUCCH (wait ACK on UL)
         │
        no
         │
   mixed_slot ? ──no──► SKIP PDSCH (full DL slot D)
         │
        yes
         │
   PDSCH, alloc = -1 (no HARQ-ACK)
         │
   post_process_dlsch: pucch_allocation < 0
         │
   finish_nr_dl_harq() — do not wait for UL feedback
```

---

## Effect on UL

| Item | Impact |
|------|--------|
| PUCCH on mixed slot | **Not scheduled** (alloc failed) |
| PUSCH / UCI on UL slots 3, 4 | **Unchanged** — separate `nr_ul_preprocessor_phytest()` |
| UL symbols 10–13 on slot S | **No extra MAC scheduling** from this patch |
| HARQ DL | **Closed immediately** when `pucch_allocation = -1` |

**Conclusion:** Patch is **DL-only**. It does not enable UL traffic; it only prevents dropping PDSCH on mixed DL slots.

---

## When patch applies

| Condition | Patch active? |
|-----------|----------------|
| `phytest_pdcch_enabled = 1` (PDCCH on) | **Yes** |
| `phytest_pdcch_enabled = 0` (`tm_mode.pdcch_enabled = 0`) | **No** — whole PDCCH/PUCCH block skipped |
| Slot type **S** (mixed) | **Yes** (if PUCCH fails) |
| Slot type **D** (full DL) | **No bypass** — still skip PDSCH if PUCCH fails |

Current Keysight TM setup uses `pdcch_enabled = 0`; patch matters when testing with `LG-i79A_20MHz_DDSUU_DL_1x1_enabled_PDCCH.scp`.

---

## Related changes (same porting effort)

| File | Change |
|------|--------|
| `nr_radio_config.c` | Mixed-slot TDA sym 1–9; phy-test + PDCCH-off → sym 0 start on slot S |
| `gNB_scheduler_phytest.c` | `get_dl_tda()` per slot; mixed-slot TBS logging |
| `gNB_scheduler_dlsch.c` | Skip PDCCH/DCI when `!phytest_pdcch_enabled` |
| VSA `DL-SCH1_S` | Slots 2,7,12,17; sym 1–9; TBS 35856 |

---

## UL testing (separate topic)

This patch does **not** replace UL phy-test setup. For PUSCH on UL slots 3, 4:

- Set `--U 24` (bits 3+4 in 5-slot period), e.g. `-t 0 -T 51`
- Enable `UL-SCH1` in VSA profile
- With `pdcch_enabled = 0`, `nr_ul_preprocessor_phytest()` may still require `get_cce_index()` — may need a separate bypass for UL

---

## Verification

1. **DU log (mixed slot, PDCCH on):**  
   `phy-test [f.s] UE xxxx: mixed slot, no PUCCH — PDSCH without DL HARQ-ACK`  
   followed by mixed-slot TDA line: `sym 1 len 9` (or sym 0 len 10 if PDCCH off TDA patch).

2. **VSA:** PDSCH energy on frame slots 2, 7, 12, 17; sym 1–9 only (`DL-SCH1_S`).

3. **Compare:** Slot 1 (full DL, `DL-SCH1_D`) vs slot 2 (mixed, `DL-SCH1_S`) — different TBS and symbol count.

---

## References

- OAI phy-test DL fill: random TB (`gNB_scheduler_dlsch.c`, phy_test branch) — PN23 not required for pilot-based EVM.
- Keysight profiles: `configs/vsa/band79/LG-i79A_20MHz_DDSUU_DL_1x1.scp`, `*_enabled_PDCCH.scp`
