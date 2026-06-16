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
