# Open5G RAN — LDPC DL-SCH Segment Buffer Sizing Fix

**Date:** 2026-06-26  
**Project:** open5g-ran-core (OAI v26.w14, FHI 7.2, band n79)  
**Tag:** `__PORTING_TM_MODE__` / LATUAN 2026.06.24–26

---

## 1. Executive summary

| Item | Detail |
|------|--------|
| **Problem** | Heap buffer **under-allocation** for LDPC code-block segments in gNB DL-SCH encoding |
| **Symptom** | **SIGSEGV** in `nr_dlsch_encoding()` during 100 MHz phy-test (MCS 27, 273 PRB) |
| **Root cause** | `dlsch->b` / `dlsch->c[]` too small — `nr_segmentation()` needs **C = 38** segments, stock OAI allocated **36–37** |
| **Fix** | `MAX_NUM_NR_DLSCH_SEGMENTS_PER_LAYER` **36 → 40** + central helper `nr_gnb_dlsch_num_segments()` |
| **Memory trade-off** | Pre-alloc worst-case slots → some idle RAM; fix adds ~38 KB/DLSCH at 273 PRB (see §8) |
| **Not this fix** | 100 MHz **4×4 TTI overload** (`TTI processing delay`, `xran_queue_length`) — separate real-time issue |

**One-line takeaway:** Large-BWP 256-QAM needs more LDPC segment slots than stock OAI reserved; raising MAX to 40 and using one sizing function fixes the encode crash.

---

## 2. What goes wrong (symptom chain)

```
MAC schedules full-band PDSCH (273 PRB, MCS 27)
        ↓
nr_dlsch_encoding() → memcpy TB into dlsch->b
        ↓
nr_segmentation() splits TB into C LDPC code blocks (C = 38 at 100 MHz MCS27)
        ↓
C > a_segments (allocated slots, was 36–37)
        ↓
Writes past dlsch->b / dlsch->c[r] malloc bounds
        ↓
Heap corruption → SIGSEGV in nr_dlsch_encoding()
```

### Typical crash context

- **Config:** 100 MHz / 273 PRB / 1×1 / `--phy-test -m 27 -M 273`
- **When:** First DL slot with full TBS (not at DU startup)
- **Where:** `sources/openairinterface5g-v26.w14/openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c` — inside `nr_dlsch_encoding()`

Lower MCS or smaller `-M` may not hit C > 36 and can appear to work until maximum TBS is scheduled.

---

## 3. Background — LDPC segmentation (3GPP TS 38.212 §5.2.2)

After MAC builds the transport block:

1. **`nr_dlsch_encoding()`** receives the TB (`A` bits) and appends CRC → `B` bits.
2. **`nr_segmentation()`** splits `B` into **`C`** LDPC code-block segments (each up to 8448 bits / BG-dependent).
3. Each segment index **`r ∈ [0, C−1]`** uses:
   - **`dlsch->c[r]`** — 8448-byte workspace per segment (max CB size 68×Zc)
   - A **1056-byte slot** in the contiguous **`dlsch->b`** array

The segment count **`C`** depends on **TBS, MCS, PRB, symbols, layers** — not on `N_RB` alone. OAI **pre-allocates** at gNB init from `N_RB` and `max_layers` because `C` is unknown until each encode.

### Buffer layout (`new_gNB_dlsch`)

| Field | Size |
|-------|------|
| `dlsch->b` | `a_segments × 1056` bytes |
| `dlsch->c[r]` | 8448 bytes each, `r = 0 .. a_segments−1` |

**Rule:** `a_segments` must be **≥ C** for every TB the gNB can schedule at that bandwidth.

---

## 4. Lab cases that exposed the bug

### Case A — 100 MHz / 273 PRB / MCS 27 / 1 layer (primary)

| Parameter | Value |
|-----------|-------|
| Bandwidth | 100 MHz, 273 PRB |
| MCS | 27 (256-QAM) |
| PDSCH | Full slot (14 symbols), phy-test |
| TBS | ~320 kbit |
| **`C` from `nr_segmentation()`** | **38** |

| Sizing method | `a_segments` | Result |
|---------------|--------------|--------|
| Stock `MAX = 36`, no scaling | 36 | **FAIL** (C > 36) |
| Old inline `(36×273+272)/273+1` | 37 | **FAIL** (C > 37) |
| **Fix: `MAX = 40`, N_RB=273 no scale** | **40** | **OK** |

### Case B — 20 MHz / 51 PRB / MCS 27 / full slot (earlier find)

| Parameter | Value |
|-----------|-------|
| TBS | ~7429 bytes |
| **`C`** | **8** |

| Sizing method | `a_segments` | Result |
|---------------|--------------|--------|
| Original truncating `(36×51/273)+1` | 7 | **FAIL** (heap overrun) |
| **Fix: `ceil(40×51/273)+1`** | **8** | **OK** |

---

## 5. Changes applied

### 5.1 `common/utils/nr/nr_common.h`

```c
#define MAX_NUM_NR_DLSCH_SEGMENTS_PER_LAYER 40   /* was 36 */

static inline uint16_t nr_gnb_dlsch_num_segments(uint16_t N_RB, int nr_layers)
{
  uint16_t a_segments = MAX_NUM_NR_DLSCH_SEGMENTS_PER_LAYER * nr_layers;
  if (N_RB != 273) {
    a_segments = (uint16_t)((a_segments * N_RB + 272) / 273 + 1);
  }
  return a_segments;
}
```

**Formula:**

| `N_RB` | `a_segments` |
|--------|----------------|
| **273** | `40 × nr_layers` (full large-BWP headroom, no down-scale) |
| **< 273** | `ceil(40 × nr_layers × N_RB / 273) + 1` |

**Examples:**

| N_RB | layers | `a_segments` |
|------|--------|--------------|
| 273 | 1 | 40 |
| 273 | 4 | 160 |
| 51 | 1 | 8 |
| 51 | 4 | 32 |

### 5.2 `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c`

| Function | Change |
|----------|--------|
| `new_gNB_dlsch()` | `a_segments = nr_gnb_dlsch_num_segments(N_RB, max_layers)` |
| `free_gNB_dlsch()` | Same formula (must match alloc size for `free16()`) |
| `nr_dlsch_encoding()` | `max_bytes` already uses helper; runtime check `C > MAX×layers` |

All three call sites **must stay in sync** — mismatched alloc/free corrupts the heap even without an immediate crash.

---

## 6. Why a shared helper (not inline math only)

Stock OAI duplicated segment sizing in `new_gNB_dlsch()` with bugs:

1. **`MAX = 36`** too small for 273 PRB MCS 27 (`C = 38`).
2. **Always applied** `(base × N_RB + 272) / 273 + 1` even at 273 PRB → spurious +1 but still only 37 slots with MAX=36.
3. **Truncating division** for `N_RB < 273` → 51 PRB MCS 27 needed 8 segments, got 7.

Centralizing in **`nr_gnb_dlsch_num_segments()`** gives one formula for init, free, and encode-time bounds checks.

---

## 7. Distinction from 100 MHz 4×4 TTI overload

| | LDPC segment fix | TTI overload |
|---|------------------|--------------|
| **Type** | Memory / correctness | Real-time CPU / FHI |
| **Symptom** | SIGSEGV in encode | `TTI processing delay detected, skipping` |
| **Trigger** | Large TBS → C > allocated segments | 273 PRB × 4 streams exceeds 0.5 ms slot |
| **QPSK vs 256-QAM** | High MCS worse (larger TBS → more segments) | QPSK fails same (FH/scheduling bound) |
| **Fix** | MAX 40 + helper | Core map, `sl_ahead`, 1×1 workflow, etc. |

See also: `~/latuan/open5g-100mhz-4x4-issue-summary.md`

---

## 8. Memory overhead — is `a_segments` wasteful?

**Yes, in many cases** — but that is **intentional OAI design** (pre-allocate worst-case at init). The fix only adds a **small** increment on top of stock behavior.

### 8.1 Worst-case alloc vs runtime `C`

OAI does **not** allocate exactly `C` segments per TB at encode time. At gNB init, `new_gNB_dlsch()` reserves **`a_segments`** fixed slots. At encode, `nr_segmentation()` returns the actual **`C`**; only `dlsch->c[0..C−1]` are used — the rest sit idle in RAM.

| Per segment slot | Bytes |
|------------------|-------|
| Slot in `dlsch->b` | 1056 |
| `dlsch->c[r]` workspace | 8448 |
| **Total per slot** | **~9504** |

LDPC encode loops iterate **`C`**, not `a_segments` — unused slots do not add CPU work per slot.

### 8.2 How much extra does MAX 36 → 40 cost?

**273 PRB, 1 layer (100 MHz MCS 27 worst case):**

| | `a_segments` | Segment RAM* | Runtime `C` | Headroom |
|---|-------------|--------------|-------------|----------|
| Stock MAX=36 | 36–37 | ~342 KB | 38 | **Too small → crash** |
| Fix MAX=40 | 40 | ~380 KB | 38 | ~2 slots (~19 KB unused) |

\* `dlsch->b` + `dlsch->c[]` only; excludes `dlsch->f`.

**Increment from fix:** 4 slots × ~9504 B ≈ **+38 KB per `NR_gNB_DLSCH_t`** (~11% more segment buffer vs MAX=36).

### 8.3 Other scenarios — more waste (mostly pre-existing)

| Scenario | `a_segments` | Typical runtime `C` | Notes |
|----------|-------------|---------------------|-------|
| 273 PRB, QPSK MCS 4 | 40 | ~5–10 | Large idle headroom — **same pattern with stock MAX=36** |
| 273 PRB, short PDSCH (few symbols) | 40 | much smaller | Same |
| 51 PRB, MCS 27 full slot | 8 | 8 | Tight fit (ceil+1 formula) |
| 51 PRB, QPSK | 8 | ~2–3 | ~5 idle slots |
| 273 PRB, 4 TX antennas (`max_layers=4`) | **160** | ~38 per 1-layer TB | 160 slots reserved; each encode uses only ~38 |

The formula `ceil(40 × N_RB / 273) + 1` for `N_RB < 273` adds a deliberate **+1 margin** — may leave one extra unused segment on smaller BW.

### 8.4 Total DU footprint context

Each `NR_gNB_DLSCH_t` also allocates **`dlsch->f`**, which is usually **much larger** than segment buffers:

```
dlsch->f  ≈  N_RB × 14 sym × 12 SC × 8 × NR_MAX_NB_LAYERS
273 PRB, 4 layers  →  ~1.4 MB   (vs ~380 KB segment buffers at 40 slots)
```

OAI allocates **`max_nb_pdsch`** DLSCH structs at init (`nr_init.c` → `MAX_MOBILES_PER_GNB`), **even in phy-test with one fake UE**. That static multiplier dominates RAM — not introduced by this fix.

**Practical impact of segment fix:** a few percent more on segment buffers only; negligible vs full PHY transport allocation and vs DPDK/hugepages on FHI DU.

### 8.5 Runtime impact summary

| Aspect | Effect |
|--------|--------|
| **RAM** | Fixed increase at init; **does not grow per slot** |
| **CPU / encode latency** | Loops use **`C`** only — **no meaningful change** |
| **Cache** | Slightly larger buffers; minor vs LDPC + modulation cost |
| **TTI / real-time** | **Unrelated** — does not fix 100 MHz 4×4 overload |
| **Stability** | **Better** — avoids heap overrun / SIGSEGV |

### 8.6 If RAM optimization were needed (not required for lab)

Dynamic allocation sized to runtime `C` after `nr_segmentation()` would save headroom but requires a larger OAI refactor (upstream has a similar TODO in `defs_gNB.h`: *"can we remove c from NR_gNB_DLSCH_t and put it on the stack?"*). For FHI 7.2 phy-test lab, **fixed worst-case alloc is the right trade-off**.

---

## 9. Rebuild and verify

### Rebuild

```bash
cd /home/oran/latuan/build/original/open5g-ran-core
sudo scripts/gnb/gnb_manager.sh build-gnb
sudo scripts/gnb/deploy.sh install
sudo systemctl restart oai-du
```

### Pass criteria (100 MHz 1×1 MCS 27)

```bash
# Config: configs/gnb/002.gnb.sa.tm.band79.100mhz.273.fhi72.1x1.tm3p1.256qam.conf
# DU args: --phy-test -m 27 -M 273 -l 1 --D 7

tail -f /var/log/oai-gnb/du.log | grep -E 'SIGSEGV|segmentation|DLSCH'
```

- DU stays up ≥ 60 s on DL slots  
- `dlsch_stats.total_bytes_tx` increasing  
- **No** crash in `nr_dlsch_encoding`  
- Log may show `Allocating 40 segments` at PHY init (debug level)

### If encode still fails with “too many segments”

```
LOG_E(PHY, "nr_segmentation.c: too many segments %d, B %d\n", ...)
```

Increase `MAX_NUM_NR_DLSCH_SEGMENTS_PER_LAYER` in `nr_common.h` above runtime `C` and rebuild.

---

## 10. Related source files

| File | Role |
|------|------|
| `common/utils/nr/nr_common.h` | `MAX_NUM_NR_DLSCH_SEGMENTS_PER_LAYER`, `nr_gnb_dlsch_num_segments()` |
| `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c` | `new_gNB_dlsch()`, `free_gNB_dlsch()`, `nr_dlsch_encoding()` |
| `openair1/PHY/CODING/nr_segmentation.c` | Computes runtime `C` from TB size `B` |
| `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_phytest.c` | Schedules TBS that drives `C` |

### In-tree comments

Detailed block comments live in:

- `nr_common.h` — full rationale (38.212, lab cases, formula)
- `nr_dlsch_coding.c` — alloc/free/encode call-site notes

---

## 11. Timeline

| Date | Change |
|------|--------|
| 2026-06-24 | 51 PRB ceil fix for `N_RB < 273` (truncating division bug) |
| 2026-06-26 | `MAX` 36→40; `nr_gnb_dlsch_num_segments()`; 273 PRB no erroneous down-scale |
| 2026-06-26 | In-code comments + this document |

| 2026-06-26 | Section 8: memory overhead / runtime impact analysis |

---

## 12. Quick reference

```
Stock OAI:  MAX=36  →  273 PRB MCS27 needs C=38  →  CRASH
Fixed OAI:  MAX=40  →  a_segments=40 at 273 PRB  →  OK

Helper: nr_gnb_dlsch_num_segments(N_RB, nr_layers)
  N_RB==273: 40 * layers
  else:      ceil(40 * layers * N_RB / 273) + 1
```
