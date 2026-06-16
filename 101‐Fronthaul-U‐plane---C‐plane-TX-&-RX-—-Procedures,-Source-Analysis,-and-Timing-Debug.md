# Fronthaul U-plane / C-plane TX & RX — Procedures, Source Analysis, and Timing Debug

> O-RAN 7.2x fronthaul packet generation in the Intel xRAN FHI library acting as the **O-DU**.
> Focus: U-plane and C-plane packet generation on both RX and TX paths, and a debug guide for the
> "eCPRI timing fails under port-mirror capture, but passes against the Keysight DU emulator" issue.

## Scope and code locations

| Component | Path |
|-----------|------|
| xRAN FHI library (DUT) | `sources/o-du-phy-oran_f_release_v1.9/fhi_lib/lib/` |
| OAI ↔ xRAN integration | `sources/openairinterface5g-v26.w14/radio/fhi_72/` |
| gNB FHI72 configs | `configs/gnb/` |
| Older FHI copy (same layout) | `sources/o-du-phy-oran_f_release_v1.0/fhi_lib/lib/` |

All `lib/...` paths below are relative to `sources/o-du-phy-oran_f_release_v1.9/fhi_lib/`.

---

## 0. What "packet timing" means in O-RAN 7.2x

Every fronthaul packet must be transmitted (or must arrive) inside a **window defined relative to the
air-interface OTA (over-the-air) time**. OTA time itself is derived from **PTP / SyncE (G.8275.1)** and
the radio frame grid (SFN/slot/symbol). The windows:

| Window | Plane / Dir | Meaning | Config field (`struct xran_fh_config`) |
|--------|-------------|---------|------------------------------------------|
| `T1a_max_up` / `T1a_min_up`   | DL U-plane (DU→RU) | How far **before** OTA the DU must send IQ | `fh_cfg.T1a_max_up`, `T1a_min_up` |
| `T1a_max_cp_dl` / `min`       | DL C-plane         | DL C-plane send window | `fh_cfg.T1a_*_cp_dl` |
| `T1a_max_cp_ul` / `min`       | UL C-plane         | UL scheduling C-plane window | `fh_cfg.T1a_*_cp_ul` |
| `Ta4_min` / `Ta4_max`         | UL U-plane (RU→DU) | Window in which UL IQ must **arrive** at DU | `fh_cfg.Ta4_min/max` |

- Defined in `lib/api/xran_fh_o_du.h` (≈ lines 666–679).
- Converted to per-symbol deadlines in `lib/src/xran_cb_proc.c`.
- **Reference is OTA/PTP time — never a value carried inside the packet.**

### Critical fact: U-plane / C-plane packets carry NO transmit timestamp

The radio application header only carries the **logical grid position**, not a clock value:

```c
// lib/api/xran_pkt.h  (struct radio_app_common_hdr)
uint8_t  frame_id:8;     // 10 ms frame counter
uint16_t symb_id:6;      // first symbol within slot
uint16_t slot_id:6;      // slot within 1 ms subframe
uint16_t subframe_id:4;  // subframe within 10 ms frame
```

The eCPRI transport header (`struct xran_ecpri_hdr`) carries only `ecpri_xtc_id` (eAxC) and
`ecpri_seq_id` — **no timestamp**. The only frames that contain IEEE-1588 timestamps are the
**eCPRI one-way delay measurement** messages (msg type 5) in `lib/src/xran_delay_measurement.c`
(`TimeStamp ts`). This single fact is the root of the mirror-vs-Keysight problem (see §6).

---

## 1. U-plane TX (DL: DU → RU) — packet generation

**Pipeline:** `tti_ota_cb()` (OTA tick) → TX-window timer (`T1a`) → `xran_process_tx_sym()`
→ `xran_prepare_iq_symbol_portion()` → `xran_ethdi_mbuf_send()` → DPDK NIC → wire.

### Timing / pacing driver — `lib/src/xran_tx_proc.c`

`xran_process_tx_sym()` (`:2055`) computes which symbol to send as an **offset from the current OTA
symbol index**, so the DU transmits *in advance* of OTA:

```c
/* O-DU: send symb in advance of OTA time (DL) */
sym_idx = XranOffsetSym(p_xran_dev_ctx->sym_up, xran_lib_ota_sym_idx[PortId], ...);
tti         = XranGetTtiNum(sym_idx, XRAN_NUM_OF_SYMBOL_PER_SLOT);
slot_id     = XranGetSlotNum(tti, SLOTNUM_PER_SUBFRAME(interval));
subframe_id = XranGetSubFrameNum(tti, ...);
frame_id    = XranGetFrameNum(tti, sfnSecStart, ...);
sym_id      = XranGetSymNum(sym_idx, XRAN_NUM_OF_SYMBOL_PER_SLOT);
```

The actual *send instant* is enforced by timers armed at `T1a_max_up` (window begin) and
`T1a_min_up` (window end) — see §5.

### Packet builders — `lib/src/xran_up_api.c`

| Function | Line | Role |
|----------|------|------|
| `xran_build_ecpri_hdr_ex()` | 110 | eCPRI common hdr, msg type `ECPRI_IQ_DATA (0x00)`, sets `ecpri_xtc_id` + `seq_id`. No timestamp. |
| `build_application_layer()` | 158 | Writes `radio_app_common_hdr` (direction, frame/subframe/slot/symbol). |
| `build_section_hdr()` | 182 | Data section header (startPrbu, numPrbu, etc.). |
| `build_compression_hdr()` | 288 | Dynamic compression header. |
| `append_iq_samples_ex()` | 208 | Appends IQ payload to mbuf. |
| `xran_prepare_iq_symbol_portion()` | 482 | Orchestrates all of the above for one symbol portion. |

Supporting:
- `prepare_sf_slot_sym()` — `lib/src/xran_common.c:1039`
- `send_symbol_mult_section_ex()` — `lib/src/xran_common.c:1062`
- `send_symbol_ex()` — `lib/src/xran_common.c:1181`
- IQ compression: `xran_bfp_uplane.cpp`, `xran_compression.cpp`, `xran_mod_compression.cpp`
- Ethernet egress: `xran_ethdi_mbuf_send()` (`lib/ethernet/ethdi.c:105`),
  `xran_add_eth_hdr_vlan()` (`lib/ethernet/ethernet.c:313`), `process_dpdk_io_tx()` (`ethdi.c:760`)

### OAI trigger
- `xran_fh_tx_send_slot()` — `radio/fhi_72/oaioran.c:511`
- `oran_fh_if4p5_south_out()` — `radio/fhi_72/oran_isolate.c:277`

---

## 2. U-plane RX (UL: RU → DU) — packet parsing & deadline

**Pipeline:** DPDK RX → `handle_ecpri_ethertype()` → `process_mbuf_batch()` →
`xran_extract_iq_samples()` → `xran_process_rx_sym()` → FE buffers → OAI read.

| Function | Path | Role |
|----------|------|------|
| `handle_ecpri_ethertype()` | `lib/src/xran_main.c:1615` | eCPRI demux; `IQ_DATA`→U-plane, `RT_CONTROL`→C-plane |
| `process_mbuf_batch()` | `lib/src/xran_common.c:136` | Batch RX dispatch of U-plane mbufs |
| `xran_extract_iq_samples()` | `lib/src/xran_up_api.c:335` | Strips eCPRI+app+section hdrs, decompress IQ |
| `xran_parse_ecpri_hdr()` | `lib/src/xran_transport.c:206` | Parse eCPRI fields (msg type, seq_id, payload len) |
| `xran_pkt_validate()` | `lib/src/xran_rx_proc.c:459` | seq_id validation, RX counters |
| `xran_process_rx_sym()` | `lib/src/xran_rx_proc.c:501` | Store IQ for symbol into FE buffer ring |
| `xran_process_prach_sym()` | `lib/src/xran_rx_proc.c:72` | PRACH UL RX |
| `xran_process_srs_sym()` | `lib/src/xran_rx_proc.c:220` | SRS UL RX |

**Ta4 deadline judgment** — arrival is compared against the deadline armed from `Ta4_max`/`Ta4_min`
(see `xran_reg_sym_cb_rx_win_end/begin()` in `xran_cb_proc.c`). Late/early frames are counted by
`rx_ul_deadline_*_cb()` (`xran_main.c:801–969`). The "on-time/late" verdict uses the DU's **own
OTA/PTP clock at the moment of reception** — nothing from inside the packet.

### OAI read-back
- `xran_fh_rx_read_slot()` — `radio/fhi_72/oaioran.c:300`
- `oai_xran_fh_rx_callback()` — `radio/fhi_72/oaioran.c:56`
- `oran_fh_if4p5_south_in()` — `radio/fhi_72/oran_isolate.c:193`

---

## 3. C-plane TX (DU → RU) — packet generation

**Pipeline:** TX-window timer (`T1a_*_cp_dl/ul`) → `tx_cp_dl_cb()` / `tx_cp_ul_cb()` →
`xran_cp_create_and_send_section()` → `xran_prepare_ctrl_pkt()` → `xran_ethdi_mbuf_send_cp()`.

| Function | Path | Role |
|----------|------|------|
| `tx_cp_dl_cb()` | `lib/src/xran_main.c:670` | DL C-plane TX timer callback |
| `tx_cp_ul_cb()` | `lib/src/xran_main.c:1276` | UL C-plane TX timer callback |
| `xran_cp_create_and_send_section()` | `lib/src/xran_cp_proc.c:249` | Create + send C-plane sections per PRB map |
| `xran_prepare_ctrl_pkt()` | `lib/src/xran_cp_api.c:1941` | Main C-plane builder |
| `xran_append_radioapp_header()` | `lib/src/xran_cp_api.c:1856` | C-plane radio app hdr (sectionType, frame/slot/sym) |
| `xran_append_control_section()` | `lib/src/xran_cp_api.c:1718` | Append control section(s) |
| `xran_append_section_extensions()` | `lib/src/xran_cp_api.c:1429` | Append section extensions (ext1–ext11) |
| `xran_build_ecpri_hdr()` | `lib/src/xran_transport.c:152` | eCPRI hdr, msg type `ECPRI_RT_CONTROL_DATA (0x02)` |
| `generate_cpmsg_dlul()` | `lib/src/xran_common.c:1310` | Generate DL/UL C-plane message |
| `generate_cpmsg_prach()` | `lib/src/xran_common.c:1370` | Generate PRACH C-plane message |
| `send_cpmsg()` | `lib/src/xran_common.c:1284` | Send C-plane mbuf via ethdi |

C-plane BFP compression: `xran_bfp_cplane8/16/32/64.cpp`.

---

## 4. C-plane RX (RU → DU) — packet parsing

**Pipeline:** `handle_ecpri_ethertype()` (`RT_CONTROL`) → `process_cplane()` → `xran_parse_cp_pkt()`.

| Function | Path | Role |
|----------|------|------|
| `process_cplane()` | `lib/src/xran_cp_proc.c:147` | C-plane RX entry |
| `xran_parse_cp_pkt()` | `lib/src/xran_cp_api.c:2582` | Main C-plane parser (all section types) |
| `xran_parse_section_extension()` | `lib/src/xran_cp_api.c:2491` | Extension dispatch |
| `xran_parse_section_ext1()`…`ext11()` | `lib/src/xran_cp_api.c:1976–2395` | Per-extension parsers |
| `xran_cp_add_section_info()` | `lib/api/xran_cp_api.h:526` | Store parsed section into section DB |
| `xran_cp_reset_section_info()` | `lib/api/xran_cp_api.h:544` | Reset section DB per slot |

---

## 5. Timing windows: how T1a / T2a / Ta4 become per-symbol deadlines

`lib/src/xran_cb_proc.c` converts µs windows into a symbol offset against OTA and arms a timer:

| Window register fn | Window source | Line |
|--------------------|---------------|------|
| `xran_reg_sym_cb_tx_win_begin()` | `T1a_max_up` | 606 |
| `xran_reg_sym_cb_tx_win_end()`   | `T1a_min_up` | 560 |
| `xran_reg_sym_cb_rx_win_begin()` | `Ta4_min`    | 519 |
| `xran_reg_sym_cb_rx_win_end()`   | `Ta4_max`    | 474 |

Representative conversion (TX window begin):

```c
time_diff_us    = p_dev_ctx->fh_cfg.T1a_max_up;                 // window edge in us
time_diff_nSymb = time_diff_us*1000 / (interval_us_local*1000/N_SYM_PER_SLOT);
// rounding-up guard:
if ((time_diff_nSymb/1000/(interval_us_local*1000/N_SYM_PER_SLOT)) < time_diff_us)
    time_diff_nSymb += 1;
absolute_ota_sym = ((symb + XRAN_NUM_OF_SYMBOL_PER_SLOT) - time_diff_nSymb) % XRAN_NUM_OF_SYMBOL_PER_SLOT;
```

These functions print the configured windows at init — useful to cross-check against the O-RU /
emulator M-plane `delay-management` profile:

```
TX WIN begin -T1a_max_up is <us> where TTI is <us>
TX WIN end   -T1a_min_up is <us> ...
RX WIN begin  Ta4_min    is <us> ...
RX WIN end    Ta4_max    is <us> ...
```

Other timing infrastructure:
- `tti_ota_cb()` — `lib/src/xran_main.c:489` (advances `xran_lib_ota_tti[]` / `xran_lib_ota_sym_idx[]`)
- `xran_tick()` / `poll_next_tick()` — `lib/src/xran_timer.c:149 / 182` (PTP-aligned ticks)
- `xran_timing_create_cbs()` — `lib/src/xran_cb_proc.c:173` (computes all windows, arms callbacks)
- PTP sync check: `xran_is_synchronized()` — `lib/src/xran_sync_api.c:113`

---

## 6. Debug: eCPRI timing fails on port-mirror capture, passes on Keysight DU emulator

### Root cause

The DUT (this xRAN O-DU) almost certainly transmits correctly — the **Keysight DU emulator confirms
it** because Keysight measures timing **on the live link with its own PTP-locked hardware
timestamper, anchored to the same grandmaster as the DU**, against the OTA grid.

A **port mirror (SPAN) capture cannot validate O-RAN 7.2x timing**, because:

1. **Packets carry no TX timestamp** (see §0). To judge "was this symbol sent inside
   `T1a_max..T1a_min` before OTA," the analyzer must timestamp the frame itself and compare to a
   **PTP-derived OTA reference**. With a mirror, the *capture box* does the timestamping, so the
   measurement is only as good as the capture clock and the mirror path.
2. **The mirror path adds variable delay/jitter.** SPAN is best-effort: the switch copies frames at
   lower priority, buffers them, and serializes ingress+egress onto one mirror port. Under load this
   adds microseconds of non-deterministic delay — the same scale as `T1a`/`Ta4` margins.
3. **Capture clock not synced to the GM.** If the capture NIC/host is NTP-only or free-running (not
   PTP-slaved to the same G.8275.1 grandmaster as the DU), absolute timestamps drift relative to OTA,
   so every window measurement is offset → "không đạt".
4. **Software / OS timestamping jitter.** libpcap/tcpdump timestamps at kernel RX of the *mirrored*
   copy, adding scheduling jitter. Even HW-timestamping NICs timestamp **after** the mirror path, not
   at DU egress.
5. **Mirror oversubscription / drops / reordering.** DL+UL mirrored to one port can exceed link rate
   → frames queued, reordered, or dropped → false "late"/"missing" verdicts.

> **Conclusion:** the timing failure is a **measurement-methodology artifact of the mirror**, not a
> fault in U-plane/C-plane packet generation.

### Verification checklist (theo thứ tự)

1. **PTP/clock first** — confirm the capture device is PTP-slaved to the *same* GM as the DU
   (state `Locked`, low offset). If NTP/free-running, all mirror timing is invalid.
2. **Compare timestamp source** — Keysight = HW timestamp on the live link; mirror =
   capture-after-SPAN. They are not comparable; do not expect the mirror to match Keysight.
3. **Use an inline TAP, not a SPAN/mirror** — optical/copper TAP + PTP-synced HW-timestamping capture
   (DAG / Napatech / Exablaze class). A mirror must never be used for sub-µs O-RAN timing.
4. **Check OTA reference in the analyzer** — it must reconstruct OTA from
   `frame/subframe/slot/symbol` + numerology + PTP. Verify SCS/numerology and `sfnSecStart` alignment
   match the DU config.
5. **Rule out mirror jitter** — capture at the mirror and via TAP simultaneously; if TAP passes and
   mirror fails, the mirror is the culprit.
6. **Confirm DU config windows** — read the init prints (`TX WIN begin -T1a_max_up ...`,
   `RX WIN end Ta4_max ...` from `xran_cb_proc.c`) and confirm they match the O-RU/Keysight expected
   M-plane `delay-management` profile.

### One-line answer

Mirror capture corrupts the only thing O-RAN timing relies on — the **arrival timestamp relative to
PTP/OTA** — because eCPRI U/C-plane frames have no embedded timestamp. Keysight passes because it
timestamps the live link in hardware against the shared grandmaster. **Fix the test method
(PTP-synced TAP + HW timestamping), not the packet-generation code.**

---

## 7. End-to-end data-flow summary

```
DL (DU → RU):
  OAI PHY → oran_fh_if4p5_south_out() → xran_fh_tx_send_slot() → xRAN FE buffers
    → tti_ota_cb() [OTA tick]
    → tx_cp_dl_cb()  [T1a_cp_dl window] → xran_cp_create_and_send_section()   (C-plane TX)
    → xran_process_tx_sym() [T1a_up window] → xran_prepare_iq_symbol_portion() (U-plane TX)
    → xran_ethdi_mbuf_send() → DPDK → Ethernet/eCPRI → O-RU

UL (RU → DU):
  O-RU → DPDK RX → handle_ecpri_ethertype()
    → IQ_DATA:    process_mbuf_batch() → xran_extract_iq_samples() → xran_process_rx_sym() [Ta4]
                  → oai_xran_fh_rx_callback() → xran_fh_rx_read_slot() → OAI PHY
    → RT_CONTROL: process_cplane() → xran_parse_cp_pkt()                       (C-plane RX)
```

## 8. Tests

| File | Coverage |
|------|----------|
| `fhi_lib/test/test_xran/u_plane_functional.cc` | U-plane build/parse |
| `fhi_lib/test/test_xran/u_plane_performance.cc` | U-plane performance |
| `fhi_lib/test/test_xran/c_plane_tests.cc` | C-plane sections/extensions |
| `fhi_lib/test/test_xran/chain_tests.cc` | Full TX/RX chain |
| `fhi_lib/test/test_xran/conf.json` | Test configs incl. T1a/T2a/Ta4 |

---

## 9. DL source-code trace — from IQ bit data to eCPRI on the wire (DU)

This section traces the **downlink** path step by step at the O-DU: how frequency-domain IQ
("bit data") produced by the OAI PHY becomes C-plane and U-plane eCPRI frames on the fronthaul link.
Two independent producers run off the same timing grid:
**C-plane** (scheduling/section info, sent first within `T1a_cp_dl`) and
**U-plane** (IQ payload, sent within `T1a_up`).

### Stage 0 — Source data: what "bit data" is

The input is **frequency-domain, beamformed IQ** in OAI's `ru->txdataF_BF[ant_id][sym*fftsize]`,
produced by the PHY DL chain (encode → modulation mapper → RE mapper → precoding/beamforming).
Each complex sample is two `int16_t` (I,Q). This is the payload that ultimately fills the U-plane
data sections. The **PRB map** (`struct xran_prb_map`) describes, per PRB element, which RBs, the
compression method/`iqWidth`, the beam index, and section descriptors.

### Stage 1 — PHY → xRAN shared buffers — `radio/fhi_72/oaioran.c`

Entry: `oran_fh_if4p5_south_out()` (`oran_isolate.c:277`) → `xran_fh_tx_send_slot()` (`oaioran.c:511`).

```c
int tti = 20 * frame + slot;                 // slot index into the xRAN ring
...
uint8_t *pData       = bufs->src[ant][tti % XRAN_N_FE_BUF_LEN].pBuffers[sym_idx].pData;  // U-plane IQ dst
uint8_t *pPrbMapData = bufs->srccp[ant][tti % XRAN_N_FE_BUF_LEN].pBuffers->pData;         // C-plane PRB map
pos = &ru->txdataF_BF[ant_id][sym_idx * fftsize];                                         // PHY IQ src
```

Per DL antenna / DL symbol / PRB element (`oaioran.c:578–741`):

1. **Beam index** is resolved from `ru->beam_id[...]` into `pRbElm->nBeamIndex` (used by C-plane ext-1).
2. **Header offset** reserved: `dst = xran_add_hdr_offset(dst, compMethod)`.
3. **Format / compress the IQ into the xRAN `src` buffer:**
   - `XRAN_COMPMETHOD_NONE` → byte-swap to network order: `dst16[idx] = htons(pos_start[idx])`,
     `payload_len = numRB * N_SC_PER_PRB * 4`.
   - `XRAN_COMPMETHOD_BLKFLOAT` → BFP compress: `xranlib_compress_avx512()` (x86) or
     `armral_bfp_compression()` (aarch64), `payload_len = (3*iqWidth + 1) * numRB`.
4. **Record section descriptor** so U-plane TX knows where the IQ is:
   `p_sec_desc->iq_buffer_offset = dst - u8dptr; p_sec_desc->iq_buffer_len = payload_len;`

After this returns, the IQ for the slot is resident in the xRAN FE ring buffers (`src` = U-plane IQ,
`srccp` = PRB map). **No packet exists yet** — transmission is driven later by the timing thread.
(Test-mode IQ injection hook `tm_iq_inject_apply_symbol()` at `oaioran.c:629` can overwrite `pos`.)

### Stage 2 — Timing thread arms the send

The PTP-aligned timing thread (`xran_timer.c` `poll_next_tick()` → `tti_ota_cb()` `xran_main.c:489`)
advances `xran_lib_ota_sym_idx[]`. Per-symbol callbacks armed in `xran_cb_proc.c` (see §5) fire the
two DL producers at their window edges:
- DL **C-plane**: `tx_cp_dl_cb()` (`xran_main.c:670`) inside `T1a_*_cp_dl`.
- DL **U-plane**: `xran_process_tx_sym()` (`xran_tx_proc.c:2055`) inside `T1a_*_up`.

### Stage 3 — C-plane packet formation — `xran_cp_proc.c` / `xran_cp_api.c`

`tx_cp_dl_cb()` → `xran_cp_create_and_send_section()` (`xran_cp_proc.c:249`):

1. Derive `frame/subframe/slot` from `tti` (`XranGetSlotNum/SubFrameNum/FrameNum`, `frame_id &= 0xff`).
2. Read `prbMap` from the `srccp` buffer; `nsection = prbMap->nPrbElm` (Cat-A may split sections
   across DL CP symbols via `numSymsForDlCP`).
3. Per section, fill `xran_cp_gen_params` — typically via `generate_cpmsg_dlul()` (`xran_common.c:1310`):
   `sectionType = XRAN_CP_SECTIONTYPE_1`, `filterIdx`, `frameId/subframeId/slotId`, `startSymId`,
   `iqWidth`, `compMeth`, `startPrbc/numPrbc`, `numSymbol`, section id (`xran_alloc_sectionid`), beam.
4. Allocate mbuf and serialize via `xran_prepare_ctrl_pkt()` (`xran_cp_api.c:1941`):
   - `xran_build_ecpri_hdr()` (`xran_transport.c:152`) → msg type **`ECPRI_RT_CONTROL_DATA (0x02)`**,
     `ecpri_xtc_id` (eAxC), `seq_id`.
   - `xran_append_radioapp_header()` (`:1856`) → section-type-1 radio app header.
   - `xran_append_control_section()` (`:1718`) + `xran_append_section_extensions()` (`:1429`)
     (ext-1 BF weights, ext-4, ext-9, ext-11 as configured).
5. `send_cpmsg()` (`xran_common.c:1284`): prepend Ethernet header, then
   `send_cpmbuf2ring(mbuf, ETHER_TYPE_ECPRI, xran_map_ecpriRtcid_to_vf(...))`, and
   `xran_cp_add_section_info()` stores the section in the **section DB** so the matching U-plane
   (and the RU) can correlate section id / seq id.

### Stage 4 — U-plane packet formation — `xran_tx_proc.c` → `xran_common.c` → `xran_up_api.c`

`xran_process_tx_sym()` (`xran_tx_proc.c:2055`):

1. Compute the symbol to send as an **advance from OTA**:
   `sym_idx = XranOffsetSym(sym_up, xran_lib_ota_sym_idx[PortId], ...)`, then derive
   `tti/frame/subframe/slot/sym` (the DU "sends in advance" of OTA — comment at `:2089`).
2. For **O-DU with `enableCP`**, dispatch the registered generator (`xran_tx_proc.c:2191`):
   ```c
   p_xran_dev_ctx->tx_sym_gen_func(pHandle, ctx_id, tti, 0, num_CCPorts, 0, num_eAxc,
                                   frame_id, subframe_id, slot_id, sym_id,
                                   compType, XRAN_DIR_DL, xran_port_id, p_sec_db);
   ```
   (`tx_sym_gen_func` is bound at init to `xran_process_tx_sym_cp_on_dispatch[_opt]`; the CP-off Cat-A
   path uses `xran_process_tx_sym_cp_off()` at `:265`.)
3. The generator walks the PRB map / section DB and, per section, builds one U-plane frame via
   `send_symbol_ex()` / `send_symbol_mult_section_ex()` (`xran_common.c:1181 / 1062`):
   - `mb = xran_ethdi_mbuf_alloc()`; reserve `hdr_len + n_bytes`, where
     `n_bytes = (3*iqWidth + parm_size) * prb_num`; **`memcpy` the (already compressed) IQ** from the
     `src` buffer into the payload area.
   - `prepare_symbol_ex()` → `xran_prepare_iq_symbol_portion()` (`xran_up_api.c:482`) writes the headers:
     - `xran_build_ecpri_hdr_ex()` (`:110`) → msg type **`ECPRI_IQ_DATA (0x00)`**, payload size,
       `ecpri_xtc_id = xran_compose_cid(0,0,CC_ID,Ant_ID)`, `seq_id` (`xran_get_upul_seqid`).
     - `build_application_layer()` (`:158`) ← `prepare_sf_slot_sym()` (`xran_common.c:1039`) fills
       `radio_app_common_hdr` (`data_direction`, `frame_id`, `subframe_id`, `slot_id`, `symb_id`,
       converted to network order). **(Still no timestamp — see §0.)**
     - `build_section_hdr()` (`:182`) → `data_section_hdr` (`startPrbu`, `numPrbu`, `sectionId`);
       `build_compression_hdr()` (`:288`) when dynamic compression.
   - On success: `tx_counter++`, `tx_bytes_counter += pkt_len`, then
     `send_upmbuf2ring(mb, ETHER_TYPE_ECPRI, xran_map_ecpriPcid_to_vf(...))`.

### Stage 5 — eCPRI / Ethernet egress (DPDK) — `lib/ethernet/`

`send_upmbuf2ring` / `send_cpmbuf2ring` are function pointers bound to
`xran_ethdi_mbuf_send()` / `xran_ethdi_mbuf_send_cp()` (`ethdi.c:105 / 117`):

```c
mb->port = ctx->io_cfg.port[vf_id];
xran_add_eth_hdr_vlan(&ctx->entities[vf_id][ID_O_RU], ethertype, mb); // dst/src MAC + VLAN, ethertype 0xAEFE
res = xran_enqueue_mbuf(mb, ctx->tx_ring[vf_id]);                     // enqueue to per-VF TX ring
```

The DPDK TX I/O thread `process_dpdk_io_tx()` (`ethdi.c:760`) drains `tx_ring[vf_id]` and calls
`rte_eth_tx_burst()` → NIC → wire. The **eAxC ID** (`ecpri_xtc_id`) and the **VF/VLAN** mapping
(`xran_map_ecpriPcid_to_vf` for U-plane, `xran_map_ecpriRtcid_to_vf` for C-plane) determine the
flow/queue and VLAN of each eCPRI frame.

### DL frame layout on the wire

```
| Ethernet (DA/SA) | VLAN (802.1Q) | eCPRI common hdr | eCPRI xtc_id | eCPRI seq_id | <plane-specific> |
   C-plane: <plane-specific> = radioapp section-type-1 hdr + control section(s) + extensions
   U-plane: <plane-specific> = radio_app_common_hdr + data_section_hdr [+ compr_hdr] + IQ payload
```
eCPRI message type distinguishes them: **0x00 = IQ data (U-plane)**, **0x02 = RT control (C-plane)**.

### DL chain at a glance

```
OAI PHY txdataF_BF (freq-domain IQ)
  └─ oran_fh_if4p5_south_out()  [oran_isolate.c:277]
       └─ xran_fh_tx_send_slot()  [oaioran.c:511]   ── format/BFP-compress IQ → xRAN src buffers; PRB map → srccp
                                                       (records sec_desc.iq_buffer_offset/len)
  [timing] poll_next_tick → tti_ota_cb()  [xran_main.c:489]  advances xran_lib_ota_sym_idx
   ├─ C-plane:  tx_cp_dl_cb() [670] → xran_cp_create_and_send_section() [cp_proc.c:249]
   │             → generate_cpmsg_dlul() [common.c:1310] → xran_prepare_ctrl_pkt() [cp_api.c:1941]
   │               (xran_build_ecpri_hdr 0x02 + radioapp hdr + sections + ext)
   │             → send_cpmsg() [common.c:1284] → send_cpmbuf2ring → xran_ethdi_mbuf_send_cp() [ethdi.c:117]
   └─ U-plane:  xran_process_tx_sym() [tx_proc.c:2055] → tx_sym_gen_func() [2191]
                 → send_symbol_ex() [common.c:1181] → xran_prepare_iq_symbol_portion() [up_api.c:482]
                   (xran_build_ecpri_hdr_ex 0x00 + radio_app_common_hdr + data_section_hdr [+compr] + IQ)
                 → send_upmbuf2ring → xran_ethdi_mbuf_send() [ethdi.c:105]
  add Eth+VLAN (0xAEFE) → xran_enqueue_mbuf → tx_ring[vf] → process_dpdk_io_tx() [ethdi.c:760]
  → rte_eth_tx_burst → NIC → eCPRI on fronthaul
```

### Where timing is (and is not) stamped

Nothing in Stages 1–5 writes a wall-clock value into the C-plane or U-plane frame — only the
logical `frame/subframe/slot/symbol` grid position. The *physical send instant* is governed solely
by **when the timing thread fires the callbacks** (`T1a` windows), relative to OTA/PTP. This is why
on-wire timing can only be judged by a **PTP-synced capture clock**, and why a SPAN/mirror path
invalidates the measurement (see §6).
