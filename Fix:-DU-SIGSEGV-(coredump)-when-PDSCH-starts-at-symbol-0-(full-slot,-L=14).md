# Fix: DU SIGSEGV (coredump) when PDSCH starts at symbol 0 (full slot, L=14)

**Date:** 2026-06-24  
**Project:** open5g-ran-core (OAI v26.w14)  
**Mode:** phy-test, `--phytest-no-pdcch 1`, `--phytest-ssb-rate-match 1`, `-m 27 -M 51 --D 7`  
**Tag:** `__PORTING_TESTMODE__` (buffer fix is general; not phy-test specific)

---

## Symptom

- DU crashes (SIGSEGV) when PDSCH Time Domain Allocation (TDA) is forced to **S=0, L=14** (full DL slot) in phy-test with PDCCH disabled.
- PDSCH starting at **symbol 1** (S=1, L=13) worked without crash.
- Earlier work on SSB rate-match / RE counting (`nr_dlsch.c`) fixed EVM/buffer consistency on slot 0 but did **not** stop this crash.

---

## Coredump evidence

| Field | Value |
|---|---|
| Signal | SIGSEGV (11) |
| PID | 329763 |
| Timestamp | 2026-06-24 13:02:18 KST |
| Binary | `/opt/oai-gnb/bin/nr_softmodem` |
| Command line | `--phy-test --phytest-ssb-rate-match 1 --phytest-no-pdcch 1 -m 27 -M 51 --D 7` |

**Faulting thread (330322) backtrace:**

```
#0  __memcpy_avx_unaligned_erms
#1  memcpy
#2  nr_dlsch_encoding          ← crash here
#3  nr_generate_pdsch
#4  phy_procedures_gNB_TX
#5  tx_func
```

Crash location in source: `nr_dlsch_coding.c`, inside `nr_dlsch_encoding()`:

```c
memcpy(dlsch->b, a, (A / 8) + 3);   // A = TBSize << 3 bits
```

where `a = dlsch->pdu` (FAPI TX data) and `dlsch->b` is the LDPC input buffer.

---

## Root cause

### Buffer under-allocation in `new_gNB_dlsch()`

Segment count for `dlsch->b` and `dlsch->c[]` is estimated at PHY init from `N_RB`:

```c
// Original (truncating integer division)
a_segments = a_segments * N_RB / 273 + 1;
dlsch_bytes = a_segments * 1056;
```

For **N_RB = 51**:

| Item | Original formula | Result |
|---|---|---|
| Proportional estimate | 36 × 51 / 273 | 6 (truncated from 6.72) |
| `a_segments` | 6 + 1 | **7** |
| `dlsch->b` size | 7 × 1056 | **7392 bytes** |
| Code-block segments allocated | 7 | `dlsch->c[0..6]` |

### Why S=0 / L=14 triggers it but S=1 / L=13 does not

At MCS 27 (256QAM), 51 RB, 1 layer:

| TDA | N_RE' per RB (approx.) | TBS (bytes) | Segments needed (C) | Fits in 7392 B? |
|---|---|---|---|---|
| S=1, L=13 | 150 | ~7046 | 7 | Yes |
| **S=0, L=14** | **156** (capped) | **~7429** | **8** | **No → overflow** |

Full slot adds one more symbol → higher TBS → needs **8** code-block segments, but only **7** were allocated.

Effects:

1. `memcpy(dlsch->b, pdu, TBS+3)` writes ~40 bytes past `dlsch->b` end.
2. LDPC loop may access `dlsch->c[7]` which was never allocated.
3. Heap corruption → SIGSEGV in `memcpy`.

### Why AssertFatal did not catch it

`nr_dlsch_encoding()` checks against a different limit:

```c
max_bytes = MAX_NUM_NR_DLSCH_SEGMENTS_PER_LAYER * nrOfLayers * 1056;  // 36 * 1056 = 38016
AssertFatal((A / 8) + 3 <= max_bytes, ...);
```

That limit assumes full 273-RB scaling, **not** the actual `dlsch->b` size from `new_gNB_dlsch()`. The assert passes even when the real buffer is too small.

### Not the cause

- PTP / XRAN slot mismatch (separate startup timing issue).
- SSB rate-match RE counting fix in `nr_dlsch.c` (addresses EVM on slot 0 sym 2, not this memcpy crash).
- MAC scheduling / TBS formula (TBS is correct; PHY buffer was too small to hold it).

---

## Fix

**File:** `sources/openairinterface5g-v26.w14/openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c`  
**Functions:** `new_gNB_dlsch()`, `free_gNB_dlsch()` (both must use the same formula)

Replace truncating division with **ceil-style** rounding:

```c
#if 1 /* fix dlsch->b/c under-allocation for N_RB<273 at max MCS, LATUAN 2026.06.24 __PORTING_TESTMODE__ */
    a_segments = (a_segments * N_RB + 272) / 273 + 1;
#else /* original */
    a_segments = a_segments * N_RB;
    a_segments = a_segments / 273 + 1;
#endif
```

For N_RB = 51: `(36×51 + 272) / 273 + 1 = 8` → `dlsch->b = 8448 bytes ≥ 7432` (TBS + CRC).

---

## Impact analysis

### Does not affect scheduling

- Fix only changes **PHY init-time buffer size**.
- MAC scheduling (slot, RB, TDA, TBS, HARQ) is unchanged.
- Per-slot segment count `C` is still computed from actual TBS in `nr_dlsch_encoding()`.
- Smaller TBS slots use fewer segments; extra buffer space is unused.

### Does not affect non-full slots

- TDA with L < 14 produces smaller TBS → fewer segments needed.
- Behavior identical to before; only the **maximum** buffer capacity increased.

### Memory overhead (per dlsch instance)

| Component | Before | After | Delta |
|---|---|---|---|
| `dlsch->b` | 7392 B | 8448 B | +1056 B |
| One extra `dlsch->c[r]` | — | 8448 B | +8448 B |
| **Total per dlsch** | ~66 KB | ~75 KB | **~9 KB** |

Negligible for typical 1–2 PDSCH instances.

### Scope

This is a **general OAI buffer-sizing bug** exposed at high MCS + full slot + N_RB < 273. Not limited to phy-test mode; phy-test with S=0/L=14 and MCS 27 simply hits the boundary reliably.

---

## Related changes (same feature, different issues)

These address EVM / TDA / VSA alignment, **not** this coredump:

| File | Change | Purpose |
|---|---|---|
| `nr_radio_config.c` | Force TDA S=0, L=14 when phy-test + no PDCCH | PDSCH from symbol 0 |
| `nr_dlsch.c` | Consistent RE count via `phytest_pdsch_re_per_symbol()` | EVM on slot 0 sym 2 (SSB + DMRS) |
| `gNB_scheduler_phytest.c` | SSB rate-match TBS, no PDCCH path | MAC TBS matches PHY |
| VSA `.scp` | FirstSymbol=0, SymbolNumber=14 | Keysight decode alignment |

---

## Verification

1. Rebuild and install: `gnbbuild` (compile + `deploy.sh install`).
2. Start DU: `gnbstart` with phy-test flags above.
3. Confirm no new coredump:
   ```bash
   coredumpctl list | grep nr_softmodem
   ```
4. Confirm binary is updated (mtime after build).
5. VSA: decode PDSCH slot 0, symbols 0–13; check EVM on sym 2 (separate from this fix).

---

## Summary

| Question | Answer |
|---|---|
| What crashed? | `memcpy` in `nr_dlsch_encoding` |
| Why only full slot (S=0, L=14)? | TBS exceeds 7392-byte `dlsch->b`; needs 8 segments, only 7 allocated |
| Fix? | Ceil segment estimate: `(a_segments * N_RB + 272) / 273 + 1` |
| Affects scheduling? | No |
| Affects non-full slots? | No (only larger max buffer) |
| Memory cost? | ~9 KB per dlsch instance at init |
