# 100 MHz / 4×4 MIMO gNB — TTI Delay Debug Tracking

**Setup:** OAI gNB (openairinterface5g-v26.w14) + O-RAN 7.2 fronthaul (o-du-phy F-release v1.9), band 79, 100 MHz, 273 PRB, SCS 30 kHz, TDD DDSUU, 4×4 MIMO, full-buffer DL saturation test.
**Date:** 2026-07-02  ·  **Tag:** `__PORTING_E2E__`
**Result:** TTI-processing-delay skips reduced from **~10,269 per run → 0** (1 benign startup transient at frame 1).

---

## 1. Problem

The 100 MHz / 4×4 gNB continuously logged, several times per frame:

```
[HW] TTI processing delay detected, skipping   94.13 =>   95. 1
[HW] Received Time doesn't correspond to the time we think it is (slot mismatch, received 95.1, expected 94.13)
[HW] Received Time doesn't correspond to the time we think it is (frame mismatch, 95.1 , expected 94.1)
[NR_PHY] 99. 8 PRACH job is in the past ( 98.19)
```

The identical config at **1×1 MIMO** ran clean — no delays. Early on, the condition also hard-crashed the gNB via a `DevAssert()`.

### Symptom characteristics
- Skips occurred ~1–2× per frame, tracking DL load (1/frame under lighter load, 2/frame under heavier).
- Skip distance matched the FIFO backlog threshold (see §3), i.e. the RX sync FIFO steadily filled faster than L1 could drain it.
- Fronthaul counters were healthy (`tx ~99000 pps`, `rx ~67700 pps`, PUSCH/PRACH even across all 4 eAxC) — the link worked; the DU just could not keep up per-slot.

---

## 2. Root cause

A **compute bottleneck on the single-threaded L1-TX path**, not a timing or config bug.

Under 100 MHz / 4×4 full-buffer DL, the L1-TX thread (core 20) builds the entire O-RAN downlink U-plane — **BFP compression + framing for all 4 antennas, every DL symbol — serially, inline**, inside `xran_fh_tx_send_slot()`. On this CPU (no AVX-512) that work exceeded the per-slot real-time budget by ~15–20%, so the fronthaul RX sync FIFO backed up and the driver skipped slots to catch up.

**Why 1×1 was fine:** 1 antenna = ¼ the compression/framing work and no serialization across antennas, so it fit the slot budget.

---

## 3. Investigation timeline (what was tried)

| Step | Hypothesis / action | Outcome |
|------|--------------------|---------|
| 1 | Hard `DevAssert(xran_queue_length == 0)` aborted the gNB on any transient delay | Replaced assert with a debug log so a transient backlog no longer kills the process (`oaioran.c`). |
| 2 | BFP compress/decompress was scalar (slow) under `HAVE_GL_OAI_DU_PORTING` | Added AVX2 kernels + runtime dispatch in `xran_bfp_ref.cpp`. Helped, but delays persisted. |
| 3 | AVX2 "not taking effect" | Found a **build-system bug**: `rm build/obj/*.o` did not remove *nested* object files, so edited sources were silently not recompiled. Fixed the clean step in `xran_manager.sh`. |
| 4 | More xRAN worker cores | `xran_spawn_workers` rejects >2 workers for O-RU **Category A** (hard architectural limit). Reverted core changes. |
| 5 | Backlog was a transient burst → raise `MAX_QUEUE_LENGTH_NO_JUMP` 3→8 | Disproved: queue simply climbed to 8. Confirmed a **steady** real-time deficit, not bursts. Reverted to 3. |
| 6 | **Single-thread L1-TX capacity ceiling** — parallelize the independent per-antenna DL compression across idle cores | **Fixed it.** See §4. |

Key diagnostic that pointed at §6: live CPU load showed **core 20 (L1-TX) pinned at 100%** while the 4 MAC thread-pool cores (23–26) and the CU cores (27–29, unused in monolithic mode) sat idle.

---

## 4. The fix — parallel DL fronthaul compression

The per-antenna DL U-plane build is **embarrassingly parallel**: each antenna reads only its own `ru->txdataF_BF[ant]` and writes only its own `bufs->src[ant]` / `bufs->srccp[ant]` — no cross-antenna sharing. So the 4 antennas are fanned out over a small thread pool, with one antenna run inline on the L1-TX thread, then a spin-join.

### 4.1 `radio/fhi_72/oaioran.c`

**a) Added include** (near the top, after the notified-FIFO include):
```c
/* parallel DL fronthaul compression LATUAN 2026.07.02 __PORTING_E2E__ */
#include "common/utils/threadPool/thread-pool.h"
```

**b) Added a dedicated, lazily-initialized DL-compression thread pool + a per-antenna worker** (just before `xran_fh_tx_send_slot()`):
- `dl_tx_ant_ctx_t` — per-antenna task context (ru, fh_cfg, frame, slot, tti, fftsize, nb_tx_per_ru, ant_id, atomic `remaining`).
- `dl_tx_compress_one_antenna(ctx)` — the extracted body of the original per-antenna loop (compress/frame for one antenna).
- `dl_tx_ant_task(arg)` — thread-pool wrapper: runs the worker, then `atomic_fetch_sub(remaining, 1)`.
- `dl_comp_pool` (`static tpool_t`) + `dl_comp_pool_init_once()` — reads env `OAI_FHI72_DL_WORKER_CORES`; if unset/empty it initializes the pool with `"n"` (0 workers), so **every task runs inline = original serial behaviour** (safe default).

**c) Replaced the serial antenna loop** inside `xran_fh_tx_send_slot()` with dispatch + inline + spin-join:
```c
dl_comp_pool_init_once();
const int n_ant = ru->nb_tx;
dl_tx_ant_ctx_t ctx[XRAN_MAX_ANTENNA_NR];
_Atomic int remaining;
atomic_store_explicit(&remaining, n_ant, memory_order_relaxed);

for (int ant_id = 0; ant_id < n_ant; ant_id++) {
  ctx[ant_id] = (dl_tx_ant_ctx_t){ .ru=ru, .fh_cfg=fh_cfg, .frame=frame, .slot=slot,
                                   .tti=tti, .fftsize=fftsize, .nb_tx_per_ru=nb_tx_per_ru,
                                   .ant_id=ant_id, .remaining=&remaining };
  if (ant_id < n_ant - 1)
    pushTpool(&dl_comp_pool, (task_t){ .args=&ctx[ant_id], .func=dl_tx_ant_task });
  else
    dl_tx_ant_task(&ctx[ant_id]);      /* last antenna runs on the L1-TX thread */
}
/* spin-join: ctx[] must stay valid until all workers finish */
while (atomic_load_explicit(&remaining, memory_order_acquire) != 0)
  _mm_pause();
```
Removed the now-unused `ptr` / `pos` / `idx` locals from the outer function.

> With 4 antennas: 3 dispatched to the pool + 1 inline = **4 parallel lanes**.
> For 1×1 (`nb_tx==1`): the single antenna runs inline, no pool use — path unchanged.

**Thread-safety confirmed:**
- Antenna buffers are disjoint (`src[ant]`, `srccp[ant]`, `txdataF_BF[ant]`).
- `tm_iq_inject_apply_symbol()` only *reads* the `g_tm` globals (written at init, not during the RT loop) and writes the caller's per-antenna `pos` buffer.
- `get_xran_buffers()` / `get_xran_fh_config()` are read-only getters.
- Every code path (including early guard-slot/beam `return`s) still decrements `remaining`, so the spin-join cannot hang.

**Linking:** `oran_fhlib_5g` is a dlopen'd MODULE that already resolves host-exported symbols at load (e.g. the `LOG_*` implementation `logRecord_mt`/`g_log`, since it only links `log_headers`). `pushTpool`/`initNamedTpool`/`threadCreate` live in the same host libutils and resolve the same way — no CMake change needed.

### 4.2 `configs/gnb/env/oai_gnb_fhi72_env.conf`

Added the worker-core selection (loaded into the process env via `EnvironmentFile=` in `oai-du.service`):
```
OAI_FHI72_DL_WORKER_CORES=27,28,29
```
Cores 27–29 are the CU-UP/CU-CP cores, which are **idle in monolithic modes** (`MODE_IDX=2/3`), so there is **no RT contention** with the MAC thread pool (23–26) or the FHI/xRAN/L1 cores (16–22). The service uses `numactl --cpunodebind` (no cpuset restriction), so pinning worker threads to those NUMA-1 cores is allowed.

---

## 5. Related earlier fixes (kept)

- **`radio/fhi_72/oaioran.c`** — the `DevAssert(xran_queue_length == 0)` in `xran_fh_rx_read_slot()` was replaced by a debug log so a transient FIFO backlog no longer aborts the gNB. `MAX_QUEUE_LENGTH_NO_JUMP` kept at **3**.
- **`sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_bfp_ref.cpp`** — AVX2 BFP compress/expand kernels (`oai_bfp_*_9b24_avx2`) with `__attribute__((target("avx2")))` + runtime `__builtin_cpu_supports("avx2")` dispatch.
- **`scripts/gnb/xran_manager.sh`** — clean step now recursively removes `build/obj`, nested `*.o` and `*.dep`, so edited xran sources are always recompiled (fixes silent stale-object relinking).

---

## 6. Build & deploy

```bash
cd /home/oran/latuan/build/e2e_4x4
./build_deploy_gnb.sh                # build --gnb-only -> package -> extract -> sudo deploy.sh install
sudo ./deploy_work/p5g-ran-gnb-26.0.1-x86_64/deploy.sh restart
```

> **Pitfall observed during this session:** building alone updates only the cmake build tree. The gNB will keep running the **stale `/opt/oai-gnb/lib`** library until `deploy.sh install` copies the new artifacts and the service is **restarted**. Verify with the startup line below.

### Verification
```bash
# new code is live:
grep -c fhtxcomp /opt/oai-gnb/lib/liboran_fhlib_5g.so          # -> 1
grep OAI_FHI72_DL_WORKER_CORES /etc/oai-gnb/conf/env/oai_gnb_fhi72_env.conf
grep "DL U-plane compression worker cores" /var/log/oai-gnb/du.log
#   -> [HW] fhi72 DL U-plane compression worker cores: "27,28,29"
```

---

## 7. Results

| Metric | Old (serial L1-TX) | New (parallel, 27,28,29) |
|--------|--------------------|--------------------------|
| `TTI processing delay` skips | **10,269 / run** | **1** (frame 1, startup transient) |
| `slot mismatch` / `frame mismatch` | continuous | none in steady state |
| Steady-state run | skipping every frame | clean through Frame.Slot 512 → 640 → 768 → 896 … |
| Fronthaul | tx ~99000 pps, rx ~67700 pps | unchanged, steady |

The single remaining skip is at **frame 1**, before the compression pool warms up and the `first_call_set` handshake completes — benign.

---

## 8. Notes / future work

- **Payoff cause:** the deficit lived almost entirely in the per-antenna fronthaul compression/framing; parallelizing it across 4 lanes was sufficient. (A `perf` profile of core 20 was not possible here — no sudo/CAP_PERFMON.) If a future, heavier config still shows a residual deficit, the next lever is offloading **LDPC DL encoding** onto the pool.
- **Split mode (`MODE_IDX=1`):** cores 27–29 host CU-CP/CU-UP. Change `OAI_FHI72_DL_WORKER_CORES` there (e.g. shrink `THREAD_POOL` to `23,24` and set workers to `25,26`) to avoid contention.
- **Disable the feature (runtime):** set `OAI_FHI72_DL_WORKER_CORES=` (empty) — all antennas then run inline, identical to the original behaviour.
- **Disable the feature (compile-time):** every `oaioran.c` change is wrapped in `#if 1 /* LATUAN 2026.07.02 __PORTING_E2E__ */ … #else … #endif`. Flip the three `#if 1` guards tagged `__PORTING_E2E__` to `#if 0` to compile the original serial per-antenna path (preserved verbatim in the `#else` branches).
- **Category A O-RU limit:** `xran_spawn_workers` caps xRAN FH workers at 2 (+1 timing core); do not attempt to grow `worker_cores` beyond `(18,19)` for this RU category.

---

## 9. Files changed

| File | Change |
|------|--------|
| `sources/openairinterface5g-v26.w14/radio/fhi_72/oaioran.c` | Parallel per-antenna DL compression pool (`dl_comp_pool`, worker fn, dispatch+spin-join); retained assert→log fix and `MAX_QUEUE_LENGTH_NO_JUMP=3`. |
| `configs/gnb/env/oai_gnb_fhi72_env.conf` | `OAI_FHI72_DL_WORKER_CORES=27,28,29`. |
| `sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/src/xran_bfp_ref.cpp` | AVX2 BFP compress/expand kernels + runtime dispatch. |
| `scripts/gnb/xran_manager.sh` | Deep clean of xran build objects (fix stale-object relinking). |
