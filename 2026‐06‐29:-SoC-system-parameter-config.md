# SOC Parameter Configuration Reference

**Platform:** Picocom PC805 O-RU (RANsemi stack)  
**Use case:** `uc2.gl.100` — Gigalane customization  
**Radio profile:** 4.77 GHz center, 100 MHz NR, 30 kHz SCS, 4T4R, TDD 7DSUU  

This document describes every OAM JSON parameter under `uc2.gl.100`. Parameters are sent from OAM/NETCONF to the PC805 SoC firmware as binary OAM messages defined in **Picocom RU OAM API** (`oru_oam_api.h`).

---

## Table of Contents

1. [Configuration Flow](#1-configuration-flow)
2. [Frequency and Bandwidth Conventions](#2-frequency-and-bandwidth-conventions)
3. [ru_init_req.json](#3-ru_init_reqjson-msg_id-6)
4. [ru_sw_config_req.json](#4-ru_sw_config_reqjson-msg_id-13)
5. [rf_config_req.json](#5-rf_config_reqjson-msg_id-11)
6. [dfe_config_req.json](#6-dfe_config_reqjson-msg_id-9)
7. [du_config_req.json](#7-du_config_reqjson-msg_id-7)
8. [carrier_config_req.json](#8-carrier_config_reqjson-msg_id-8)
9. [carrier_activate_req.json](#9-carrier_activate_reqjson-msg_id-12)
10. [status_read_req.json](#10-status_read_reqjson-msg_id-108)
11. [Optional / Runtime Messages](#11-optional--runtime-messages)
12. [Gigalane vs Default Picocom Summary](#12-gigalane-vs-default-picocom-summary)

---

## 1. Configuration Flow

File: `msg_req_list.ini`

Messages are applied sequentially at RU bring-up:

| Step | msg_id | File | Action |
|------|--------|------|--------|
| 1 | 6 | `ru_init_req.json` | Initialize SoC, Ethernet, sync, logging |
| 2 | 13 | `ru_sw_config_req.json` | Configure JESD, low-PHY, eCPRI options |
| 3 | 11 | `rf_config_req.json` | Set RF center frequency and antenna chains |
| 4 | 9 | `dfe_config_req.json` | Configure digital front-end (FFT/WOLA/gain) |
| 5 | 7 | `du_config_req.json` | Configure DU transport and timing windows |
| 6 | 8 | `carrier_config_req.json` | Bind carrier, TDD GPIO, eAxC mapping |
| 7 | 12 | `carrier_activate_req.json` | Activate carrier on air |
| 8 | 108 | `status_read_req.json` | Query SoC status |

**Commented out in this use case:** PRACH (4), measurements (109/110), DL gain (114).

---

## 2. Frequency and Bandwidth Conventions

### Carrier frequency

```
carrier_freq_in_Hz = carrier_freq × 10^(freq_scale − 3)
```

| Parameter | uc2.gl.100 value | Physical meaning |
|-----------|------------------|------------------|
| `carrier_freq` | `4770000` | Fixed-point value in kHz units |
| `freq_scale` | `6` | Scaling exponent (always 6 → multiply by 1000) |
| **Result** | **4.77 GHz** | RF center frequency at the antenna reference plane |

**Example:** `4770000 × 10³ = 4,770,000,000 Hz = 4.77 GHz`

### RF bandwidth enum (`bandwidth` in `rf_config_req`)

| Value | Bandwidth | uc2.gl.100 |
|-------|-----------|------------|
| 12 | 100 MHz | **Used** |
| 11 | 90 MHz | — |
| 10 | 70 MHz | — |
| 5 | 20 MHz | — |

### Common bandwidth (`bandwidth` in `carrier_config_req`)

Expressed in **kHz**. Example: `100000` = 100 MHz channel bandwidth.

### Subcarrier spacing

| Field | Value | Physical meaning |
|-------|-------|------------------|
| `subcarrier_spacing` (RF) | `1` | 30 kHz (TS 38.211 index 1) |
| `nr_numerology` (DFE) | `1` | 30 kHz numerology |
| `scs_hz` (carrier) | `30000` | 30,000 Hz SCS |
| `fft_length` | `4096` | 4096-point FFT → 273 PRB at 30 kHz |

---

## 3. ru_init_req.json (msg_id = 6)

Initializes the PC805 SoC: networking, clock/sync, hardware identity, heartbeat, and logging.

### 3.1 transport_params_sm — S/M-plane Ethernet

| Parameter | Example | Range / Type | Physical meaning |
|-----------|---------|--------------|------------------|
| `vlan_id_splane` | `0` | 0, 1–4094 | VLAN tag for S-Plane (PTP/sync). `0` = shared VLAN with C/U-plane. |
| `vlan_id_mplane` | `1` | 1–4094 | VLAN for M-Plane NETCONF management traffic. |
| `vlan_pcp_splane` | `7` | 0–7 | IEEE 802.1Q priority for S-Plane. `7` = highest priority, protects timing packets from congestion. |
| `vlan_pcp_mplane` | `2` | 0–7 | QoS priority for management traffic. |
| `l2_mtu` | `1500` | bytes | Maximum Ethernet frame size for non-eCPRI traffic. Standard 1500-byte MTU. |
| `oru_mac_addr` | `00:38:F3:AB:1E:E2` | 6-byte MAC | Layer-2 address of the O-RU. Used as source MAC for eCPRI and NETCONF. |
| `mp_mac_addr` | `8C:1F:64:41:F0:7D` | 6-byte MAC | Expected MAC of the NETCONF client (host/DU). Used for management session filtering. |

**Physical meaning:** Defines how management and sync Ethernet frames are tagged and addressed on the wire between DU and O-RU.

---

### 3.2 ecpri_link_params — eCPRI Ethernet PHY (host link)

| Parameter | Example | Range / Type | Physical meaning |
|-----------|---------|--------------|------------------|
| `eth_link_type` | `1` | 0=25G, 1=10G, 2=25G RSFEC | Speed/mode of the eCPRI Ethernet link to the DU. `1` = 10 GbE SFP. |
| `serdes_lane_mapping` | `0x01` | bitmap | Which SERDES lanes are active. Bit0=1 → lane 0 used for eCPRI. |
| `update_phy_config` | `0` | 0/1 | `0` = use default PHY tuning; `1` = apply `phy_config` overrides. |
| `tx_config.txX_invert` | `0` | 0/1 | Invert TX differential pair polarity (PCB routing compensation). |
| `tx_config.txX_vboost_en` | `1` | 0/1 | Enable TX voltage boost for longer PCB/trace reach. |
| `tx_config.txX_vboost_lvl` | `5` | 0–7 | TX voltage boost level. Higher = stronger output swing. |
| `tx_config.txX_iboost_lvl` | `15` | 0–15 | TX current boost. Compensates channel loss on copper/fiber path. |
| `tx_config.txX_eq_pre` | `0` | 0–24 | TX FFE pre-cursor tap. Pre-emphasis before main cursor. |
| `tx_config.txX_eq_post` | `0` | 0–32 | TX FFE post-cursor tap. De-emphasis after main cursor. |
| `tx_config.txX_eq_main` | `18` | 0–24 | TX FFE main cursor amplitude. Primary signal drive strength. |
| `rx_config.rxX_eq_vga1_gain` | `5` | 0–7 | RX variable gain amplifier stage 1. Boosts weak received signal. |
| `rx_config.rxX_eq_vga2_gain` | `5` | 0–7 | RX VGA stage 2. |
| `rx_config.rxX_eq_dfe_tap1` | `15` | 0–255 | RX decision-feedback equalizer tap. Cancels ISI from channel. |
| `rx_config.rxX_eq_ctle_pole` | `2` | 0–3 | CTLE pole frequency. High-frequency boost for lossy channels. |
| `rx_config.rxX_eq_ctle_boost` | `17` | 0–31 | CTLE boost amount in dB. |
| `rx_config.rxX_eq_att_lvl` | `0` | 0–7 | RX attenuation for strong signals (prevents saturation). |
| `rx_config.rxX_eq_afe_rate` | `4` | 0–7 | Analog front-end sampling rate setting. |
| `rx_config.rxX_dfe_bypass` | `0` | 0/1 | `0` = DFE active; `1` = bypass (raw ADC data). |
| `rx_config.rxX_adapt_sel` | `0` | 0/1 | RX adaptation storage bank selection. |
| `rx_config.rxX_adapt_mode` | `3` | 0–3 | RX equalizer adaptation algorithm. `3` = continuous adaptation. |
| `rx_config.rxX_adapt_cont` | `0` | 0/1 | Continuous offset cancellation during adaptation. |
| `rx_config.rxX_invert` | `0` | 0/1 | Invert RX differential pair polarity. |

**Physical meaning:** Tunes the 10 GbE SERDES transceiver so eCPRI IQ packets arrive reliably over the optical/copper link. EQ settings compensate board and cable loss — analogous to "turning the knob" on a high-speed serial link eye diagram.

---

### 3.3 hw_config_params — Hardware identity

| Parameter | Example | Range / Type | Physical meaning |
|-----------|---------|--------------|------------------|
| `chip_version` | `2` | 0=PC802_A0, 1=PC802_A3, **2=PC805_A0** | Identifies SoC silicon generation. Drives internal driver tables. |
| `has_ddr` | `1` | 0/1 | `1` = external DDR connected. Required for full RU software stack. |
| `sysclk_sync_condition` | `0` | 0/1 | `0` = 20 MHz free-running system clock. `1` = 20.48 MHz locked to JESD/eCPRI. |
| `mac_addr_from_eeprom` | `0` | 0/1/2 | `0` = use OAM MAC; `1` = read MAC from I2C EEPROM; `2` = Picocom SCB default. |
| `eeprom_i2c_addr` | `0x56` | I2C addr | EEPROM device address (valid if `mac_addr_from_eeprom=1`). |
| `eeprom_i2c_reg_addr_type` | `1` | 0/1 | `0` = 1-byte register addr; `1` = 2-byte. |
| `eeprom_i2c_reg_addr` | `8` | offset | Byte offset in EEPROM where MAC starts. |
| `ethnet_transceiver_type` | `0` | 0=SFP, 1=AQR113, 2=AQR113c | PHY/SFP module type on eCPRI port. |
| `gnss_device` | `0` | 0–2 | GNSS receiver selection. `0` = not used (PTP is sync source). |

**Physical meaning:** Tells firmware which board variant is running so it selects correct drivers, memory map, and peripheral bindings.

---

### 3.4 sync_scheme_params — Clock and time synchronization

| Parameter | Example | Range / Type | Physical meaning |
|-----------|---------|--------------|------------------|
| `sync_source` | `3` | 0=free-run, 1=1PPS, 2=GNSS, **3=PTP**, 4=SyncE, 5=PTP+SyncE | Primary time/frequency reference. PTP locks O-RU frame timing to the DU grandmaster clock. |
| `hsclk_freq_controller` | `3` | 0–5 | Which cluster controls the high-speed clock DPLL. `3` = C/U-plane via DCO (NCS233C5E on PC805 EVB/RDB). |
| `enable_sw_filtering_on_1ppsin` | `0` | 0/1 | Software filter on external 1PPS input. |
| `pps_tod_sync_threshold` | `100` | 10–255 ns | Max PPS–ToD offset to declare "in sync". Tighter = stricter lock. |
| `count_pps_insync` | `10` | 1–255 | Consecutive in-sync PPS pulses required before declaring LOCKED. |
| `freq_adj_rate_factor` | `4` | 0–6 | How fast the DPLL adjusts frequency when drifting. |
| `pps_tod_outsync_threshold` | `100` | ns | Offset threshold to declare out-of-sync. |
| `gpio_pps_out` | `0xFF` | 0–31, 0xFF | GPIO pin for 1PPS output. `0xFF` = disabled. |
| `ptp_domain_number` | `24` | 0–255 | IEEE 1588 domain. Must match DU `ptp4l` domain. |
| `holdover_timer` | `60` | seconds | After sync loss, hold last frequency for 60 s before freerun. |
| `oru_sfn_source` | `0` | 0/1 | `0` = SFN from DU eCPRI; `1` = SFN from local GPS/ToD. |
| `dpll_special_handler` | `0` | 0–2 | Board-specific DPLL workarounds. `0` = none. |
| `synce_acceptable_ssm` | `7` | bitmask | Acceptable SyncE quality levels. Bit7=`1` → accept EEC1. Backup clock quality filter. |
| `synce_ssm_timeout` | `5` | seconds | Max time SyncE SSM can differ from configured QL. |
| `tsu_static_phy_delay_rx_ns` | `0` | ns | Static RX timestamp correction in Time Stamp Unit. Compensates PHY pipeline delay. |
| `tsu_static_phy_delay_rx_fns` | `0` | fractional ns | Sub-nanosecond RX TSU correction. |
| `tsu_static_phy_delay_tx_ns` | `0` | ns | Static TX timestamp correction. |
| `tsu_static_phy_delay_tx_fns` | `0` | fractional ns | Sub-nanosecond TX TSU correction. |

**Physical meaning:** Determines how the SoC aligns its internal radio frame counter (SFN/slot) to the network. Without correct sync, DL/UL slots misalign and the cell cannot operate. PTP over Ethernet is the primary reference; SyncE provides backup clock quality monitoring.

**Example:** `sync_source=3` + `ptp_domain_number=24` → O-RU runs `ptp4l` as slave in domain 24, disciplining the radio clock to the DU.

---

### 3.5 heartbeat_params

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `heartbeat_period` | `1000` ms | O-RU sends heartbeat to host every 1 s. `0` = disabled. Used for watchdog / liveness detection. |

---

### 3.6 log_control_params

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `log_level_mask` | `0x00000003` | Bit0=ERROR, Bit1=INFO, Bit2=DEBUG. `0x3` = ERROR + INFO enabled. |
| `log_module_mask` | `0x00000001` | Per-module log enable bitmap. |
| `error_prohibit_period` | `60` s | Suppress repeated identical error logs for 60 s to avoid log flooding. |

---

## 4. ru_sw_config_req.json (msg_id = 13)

Configures JESD204 link to RFIC (TI AFE7769D), low-level PHY behavior, and eCPRI Msg5.

### 4.1 jesd_lane_params — JESD204 to RFIC

| Parameter | Example | Range / Type | Physical meaning |
|-----------|---------|--------------|------------------|
| `jesd_lane_rate` | `2` | 0=2.5G, 1=4.9G, **2=9.8G**, 3=19.7G | Serial data rate per JESD lane between PC805 and RFIC. Must match RFIC configuration. 9.8 Gbps carries 100 MHz IQ at 30 kHz. |
| `update_phy_config` | `0` | 0/1 | Override JESD SERDES EQ settings. |
| `phy_config` | (same as ru_init) | — | JESD lane equalization (identical structure to eCPRI PHY). |

**Physical meaning:** JESD204 is the high-speed digital interface carrying sampled IQ data between the SoC baseband and the RF transceiver chip. Lane rate must be high enough for 4×100 MHz carriers worth of sample throughput.

---

### 4.2 ordered_transmission_params — eCPRI packet ordering

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `num_order_group` | `0` | `0` = ordered transmission disabled. eCPRI packets sent as received. |
| `order_group_0.num_of_eaxc` | `4` | Number of eAxC streams in order group (inactive when `num_order_group=0`). |
| `order_group_0.order_group` | `[0,1,2,3,255,...]` | Transmission order of RU port IDs. `255` = unused slot. |

**Physical meaning:** Forces the SoC to transmit UL eCPRI packets in a defined antenna order — useful for DU receivers expecting fixed stream sequencing.

---

### 4.3 low_phy_params

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `stop_radio_when_unsync` | `1` | `1` = shut down RF immediately if sync is lost. Prevents transmitting on wrong slot/timing (regulatory safety). |
| `smart_dl_gain_enable` | `0` | `0` = fixed DL digital gain. `1` = auto-adjust from SSS measurement. |
| `sss_amplitude_fd` | `1024` | Target SSS amplitude in frequency domain (only if smart gain enabled). `1024/32767 ≈ -30 dBFS`. |
| `unified_ca_power` | `1` | `1` = same digital power in CA and single-carrier mode. Avoids 6 dB power step when adding carriers. |

---

### 4.4 ecpri_msg5_params — One-way delay measurement

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `msg5_enable` | `0` | eCPRI Message Type 5 (delay measurement) disabled. |
| `compensation_enable` | `0` | No automatic delay compensation from Msg5. |
| `tcv2` | `0` ns | Compensation: DU receive → O-RU timestamp path. |
| `tcv1` | `0` ns | Compensation: O-RU timestamp → O-RU transmit path. |

**Physical meaning:** Msg5 supports O-RAN delay management (T12/T34 measurement). Disabled here; timing is handled via static `wave_delay` parameters instead.

---

## 5. rf_config_req.json (msg_id = 11)

Configures RF transceiver chains: center frequency, bandwidth, antenna enables, and gain references.

### 5.1 Top level

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `tx_rfchain_num` | `1` | One TX RF chain (shared across 4 TX antennas via RFIC). |
| `rx_rfchain_num` | `1` | One RX RF chain. |

---

### 5.2 tx_rfchain_cfg[] / rx_rfchain_cfg[]

| Parameter | Example (TX / RX) | Range / Type | Physical meaning |
|-----------|-------------------|--------------|------------------|
| `rf_chain_idx` | `0` | 0–N | Index of this RF chain configuration block. |
| `rf_chain_ctrl` | `15` | bitmap (4 bits) | Antenna port enable mask. `15 = 0b1111` → all 4 TX/RX paths active. Bit=0 disabled, Bit=1 enabled. |
| `band_type` | `0` | 0=5G NR, 1=LTE, 2=DSS | Radio access technology for band tables. NR per TS 38.104. |
| `band_num` | `0` | band number | 3GPP band index (informational for RFIC driver). |
| `carrier_idx` | `0` | 0–31 | Logical carrier ID on this RF chain. |
| `bandwidth` | `12` | enum | **100 MHz** channel bandwidth. See [§2](#2-frequency-and-bandwidth-conventions). |
| `carrier_freq` | **`4770000`** | kHz (fixed-point) | **RF center frequency = 4.77 GHz.** Sets RFIC NCO/mixer tuning. |
| `nominal_rms_out_power` | `32767` | 0.1 dBm steps, `0x7FFF`=invalid | Target TX output power (not used here). |
| `nominal_rms_input_power` | `32767` | same | Reference input power for TX gain calculation (not used). |
| `gain` (TX) | `0` | 64–65535 | DL amplitude scale baseline. `0` = minimum; maps to digital TX back-off. |
| `gain` (RX) | `32767` | `0x7FFF` | Not used on RX (per API). RX gain controlled by RFIC AGC. |
| `subcarrier_spacing` | `1` | 0=15k, **1=30k**, 2=60k… | SCS index for RFIC channel filter configuration. |
| `cyclic_prefix` | `0` | 0=Normal, 1=Extended | CP type. Normal CP for 30 kHz NR. |
| `external_antenna_group_delay` | `0` | 0–1,966,080 Tc | Extra propagation delay from 1PPS reference to antenna port (ns equivalent). Used for fine TA alignment. |

**Physical meaning:** This is where the **actual RF center frequency** is programmed into the AFE7769D transceiver. `carrier_freq=4770000` tunes the analog front-end to transmit and receive at **4.77 GHz** with 100 MHz occupied bandwidth.

**Example — 4-antenna enable:**

```
rf_chain_ctrl = 15 = 0b1111
  bit0 → antenna 0 ON
  bit1 → antenna 1 ON
  bit2 → antenna 2 ON
  bit3 → antenna 3 ON
```

---

## 6. dfe_config_req.json (msg_id = 9)

Configures the PC805 internal Digital Front End: FFT/IFFT, filtering, resampling, and digital gain.

### 6.1 Profile level

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `DFE_profile_num` | `1` | Number of DFE profiles (carrier templates). |
| `dfe_profile_idx` | `0` | Profile index 0. |
| `wb_num` | `2` | 2 wideband chains: UL (idx 0) + DL (idx 256). |
| `nb_num` | `2` | 2 narrowband chains: UL (idx 16) + DL (idx 272). |

---

### 6.2 Chain index encoding

`chain_idx` is a 16-bit union: low byte = chain index, high byte = direction.

| chain_idx | chain_index | direction | Role |
|-----------|-------------|-----------|------|
| `0` | 0 | 0 (UL) | Wideband uplink |
| `256` | 0 | 1 (DL) | Wideband downlink |
| `16` | 16 | 0 (UL) | Narrowband uplink (FFT) |
| `272` | 16 | 1 (DL) | Narrowband downlink (IFFT) |

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `wbchain_ctrl` / `nbchain_ctrl` | `15` | Enable all 4 DFE channels in this chain (4T4R). |

---

### 6.3 dfe_config_fft — FFT / IFFT engine

| Parameter | Example (UL / DL) | Physical meaning |
|-----------|-------------------|------------------|
| `fft_mode` | `0` / `1` | `0` = FFT (UL: time→freq), `1` = IFFT (DL: freq→time). |
| `fft_length` | `4096` | 4096-point transform. At 30 kHz SCS → 100 MHz usable BW (273 PRB). |
| `fft_gains_fractional_bits` | `0` | Fractional bits for fixed-point gain scaling. |
| `fft_input_scale_fixed_point` | `0` | Input scale factor. `0xFFFF` = no scaling. |
| `fft_output_scale_fixed_point` | `0` | Output scale factor. |
| `cp_length` | `65535` | `0xFFFF` = ignored; CP comes from C-Plane at runtime. |
| `symbol_length` | `65535` | `0xFFFF` = ignored at RU SW. |
| `cp_and_rat_type` | `1` | Bit0=1 → NR; Bit1=0 → Normal CP. |
| `nr_numerology` | `1` | 30 kHz numerology (μ=1). |
| `freq_scale` | `6` | kHz scaling for `carrier_freq`. |
| `carrier_freq` | **`4770000`** | DFE NCO center = **4.77 GHz**. Phase rotator for baseband frequency offset. |
| `phase_compensation_enable` | `1` | Apply 3GPP TS 38.211 phase compensation (corrects subcarrier phase across band). |
| `half_subcarrier_shift_reset` | `0` | `0` = no 7.5 kHz UL half-subcarrier shift reset. |

**Physical meaning:** The FFT engine converts between time-domain IQ samples (from JESD) and frequency-domain RE grid (for eCPRI). `carrier_freq` aligns the digital NCO with the RF center so eCPRI resource blocks map to correct RF frequencies.

---

### 6.4 dfe_config_wola — Windowed Overlap-Add

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `wola_enabled` | `1` | Enable WOLA filter bank for spectral containment. Reduces adjacent-channel leakage. |
| `wola_window_length` | `116` samples | Analysis/synthesis window length. |
| `wola_shift_length` | `58` samples | 50% overlap (116/2). Standard overlap-add processing. |
| `wola_window_type` | `0` | Rectangular window. |

**Physical meaning:** WOLA shapes the frequency response of the channel filter, controlling out-of-band emissions (OOBE) from the 100 MHz carrier.

---

### 6.5 dfe_config_gain — Digital gain

| Parameter | Example (UL / DL) | Physical meaning |
|-----------|-------------------|------------------|
| `gain_index` | `0` | Gain stage index within chain. |
| `fixed_point_gain_real` | `0` / `1024` | Real part of complex gain. DL `1024` ≈ +0 dB reference (Q10 format). |
| `fixed_point_gain_imag` | `0` | Imaginary part (zero = no phase rotation). |

**Physical meaning:** Sets baseband digital gain before/after FFT. DL gain `1024` sets nominal downlink digital amplitude.

---

### 6.6 dfe_config_filter_bank / dfe_config_resampling

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `filter_bank_idx` | `0` | Filter bank instance index. |
| `num_filter_bank_params` | `0` | No custom FIR coefficients (use defaults). |
| `numerator` / `denominator` | `1` / `1` | Resampling ratio N/M = 1:1 (no rate change). |

---

### 6.7 dfe_config_dpd / dfe_config_cfr — PA linearization

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `DPD_state` / `cfr_state` | `0` | NULL — DPD (Digital Pre-Distortion) and CFR (Crest Factor Reduction) not active. |
| `chain_idx` | `256` | WB DL chain where DPD/CFR would attach (before PA). |

**Physical meaning:** DPD pre-corrects PA non-linearity; CFR limits PAPR. Both disabled in this use case — PA linearity handled by RFIC defaults.

---

## 7. du_config_req.json (msg_id = 7)

Configures how the SoC communicates with the DU over eCPRI: VLAN, compression, and O-RAN timing windows.

### 7.1 transport_params_cu

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `transport_session_type` | `0` | VLAN-based C/U-plane (not UDP/IP). |
| `vlan_pcp` | `7` | Highest QoS for eCPRI IQ packets. |
| `vlan_id` | **`10`** | CU-plane VLAN ID (Gigalane network). |
| `l2_mtu` | `1500` | Ethernet MTU for CU traffic. |
| `mac_addr` | `80:09:02:0F:08:01` | DU/O-DU destination MAC for eCPRI frames. |

**Physical meaning:** Identifies the L2 path for IQ data between DU and O-RU. Must match DU switch configuration.

---

### 7.2 ecpri_cu_plane_params

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `is_static_compress` | `0` | Dynamic compression — IQ width set per C-Plane section. |
| `compress_method` | `1` | Block Floating Point (BFP) when static. |
| `compress_iq_width` | `9` | 9-bit IQ samples (O-RAN default for 100 MHz). |
| `c_plane_enable` | `1` | Process C-Plane (section control) messages. |
| `ul_padding_enable` | `1` | Pad UL eCPRI payload to 4-byte boundary. |
| `fhm_via_sectionid_enable` | `0` | FHM (Fronthaul Multiplexer) section ID generation off. |
| `cu_mac_check_enable` | `1` | Drop eCPRI packets with wrong source MAC (security/integrity). |
| `eAxC_id_bit_alloc` | `0` | eAxC ID bit layout: DU_Port(2) / BandSector(6) / CC(4) / RU_Port(4). |

**Physical meaning:** Controls how IQ samples are compressed and identified in eCPRI headers. 9-bit BFP reduces fronthaul bandwidth ~44% vs 16-bit uncompressed.

---

### 7.3 ecpri_time_window_params — O-RAN timing (nanoseconds)

These define the allowed time window for eCPRI packet arrival relative to the air interface.

| Parameter | Example | Default (API) | Physical meaning |
|-----------|---------|---------------|------------------|
| `t2a_min_cp_dl` | `195000` | 70000 | Earliest DL C-Plane arrival before TX air time. |
| `t2a_max_cp_dl` | `470000` | 450000 | Latest DL C-Plane arrival before TX air time. |
| `t2a_min_up` | `70000` | 70000 | Earliest U-Plane packet arrival. |
| `t2a_max_up` | `345000` | 190000 | Latest U-Plane packet arrival. |
| `tcp_adv_dl` | `125000` | 50000 | DL timing advance (DU schedules C-Plane earlier). |
| `t2a_min_cp_ul` | `125000` | 70000 | Earliest UL C-Plane arrival. |
| `t2a_max_cp_ul` | `336000` | 500000 | Latest UL C-Plane arrival. |
| `ta3_min` | `92000` | 37000 | Minimum O-RU UL processing time (IQ capture → eCPRI TX). |
| `ta3_max` | `171000` | 62000 | Maximum O-RU UL processing time. |

**Physical meaning:** These windows define the "timing budget" for fronthaul. If a DL IQ packet arrives outside `[t2a_min, t2a_max]`, the SoC drops it and the slot goes empty. Gigalane widened several windows vs defaults to accommodate 4.77 GHz board delays.

**Example:** `t2a_max_cp_dl=470000` ns = DU can send DL control up to 470 µs before the symbol air time.

---

## 8. carrier_config_req.json (msg_id = 8)

Binds RF, DFE, DU, and GPIO into one operational carrier. Largest configuration block.

### 8.1 Carrier routing

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `carrier_type` | `1` | NR carrier type. |
| `carrier_index` | `0` | Carrier slot 0 (first/only carrier). |
| `du_index` | `0` | Associated DU index 0. |
| `dfe_profile_index` | `0` | Use DFE profile 0. |
| `dl_dfe_nbchain_index` | `16` | DL narrowband chain 16 (IFFT path). |
| `ul_dfe_nbchain_index` | `16` | UL narrowband chain 16 (FFT path). |
| `dl_re_offset` | `0` | Starting RE index in DL frequency buffer. |
| `ul_re_offset` | `0` | Starting RE index in UL frequency buffer. |
| `tx_rfchain_index` | `0` | TX RF chain 0. |
| `rx_rfchain_index` | `0` | RX RF chain 0. |

**Physical meaning:** Crossbar routing — connects the logical carrier to specific DFE and RF hardware paths inside the SoC.

---

### 8.2 common_params — Waveform and timing

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `bandwidth` | `100000` kHz | 100 MHz channel bandwidth. |
| `dl_frame_start_offset` | `0` ns | DL frame boundary offset vs DU reference. |
| `ul_frame_start_offset` | `-13021` ns | UL frame offset. Negative = UL frame starts before DL reference (TDD guard). |
| `sfn_offset` | `0` | System Frame Number offset vs DU. |
| `dl_wave_delay` | **`3807`** ns | Total DL chain delay (fronthaul + baseband + RF). Gigalane-calibrated for 4.77 GHz board. |
| `ul_wave_delay` | **`1740`** ns | Total UL chain delay. Used for TA (Timing Advance) alignment. |
| `scs_hz` | `30000` | 30 kHz subcarrier spacing. |
| `cp_type` | `0` | Normal cyclic prefix. |
| `num_tx_port` | `4` | 4 downlink antenna ports. |
| `num_rx_port` | `4` | 4 uplink antenna ports. |
| `ul_fft_dynamic_scaling_enable` | `0` | Fixed UL FFT scaling (not dynamic AGC in FFT). |
| `slotnum_txrx_pattern` | `10` | 10-slot TDD repeating pattern. |

**Physical meaning:** `dl_wave_delay` and `ul_wave_delay` are the most critical timing parameters. They represent the round-trip delay from the DU's eCPRI timestamp reference to the actual RF emission/reception at the antenna. Incorrect values cause UL/DL slot misalignment and UE sync failures.

**Example:** `dl_wave_delay=3807` ns ≈ 1.14 m equivalent propagation distance in fiber/air chain.

---

### 8.3 slotconfig — TDD slot pattern (7DSUU)

10 entries for a 10-slot period. Each 32-bit hex value encodes TX/RX direction for 14 OFDM symbols in that slot (per Picocom PC-002659-DC).

| Slot index | Value | Pattern | Physical meaning |
|------------|-------|---------|------------------|
| 0–6 | `0xF0000000` | **D** (DL) | 7 consecutive downlink slots — DU transmits, UE receives. |
| 7 | `0xF55AA000` | **S** (Special) | Switching slot: DL→GP→UL transition. Contains guard period. |
| 8–9 | `0xF5555555` | **U** (UL) | 2 uplink slots — UE transmits, DU receives. |

**Physical meaning:** Tells the SoC which direction the RF path should be active in each slot. The GPIO switching parameters (§8.5) turn PA/LNA/TRX switches in sync with this pattern.

**Example — 7DSUU at 30 kHz, 10 slots = 5 ms period:**

```
Slots:  D D D D D D D | S | U U
        ←── 7 DL ──→  GP  ←2 UL→
```

---

### 8.4 ecpri_eaxc_params — eAxC stream mapping

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `du_port_id` | `0` | DU port field in eAxC ID (2 bits). |
| `bandsector_id` | `0` | Band-sector field (6 bits). |
| `cc_id` | `0` | Component carrier ID (4 bits). |
| `ru_port_dl` | `[0,1,2,3]` | RU port ID per DL antenna. eAxC IDs: ant0→0, ant1→1, ant2→2, ant3→3. |
| `ru_port_ul_nonprach` | `[0,1,2,3]` | RU port ID per UL data antenna. |
| `ru_port_ul_prach` | **`[8,1,2,3]`** | RU port ID per PRACH antenna. Antenna 0 uses port **8** (Gigalane custom). |

**Physical meaning:** eAxC ID maps each eCPRI stream to a specific antenna and channel type. DU and O-RU must use identical mapping. PRACH port 8 for antenna 0 separates PRACH IQ from PUSCH on the same antenna.

**Example eAxC ID for DL antenna 0:**

```
eAxC = (du_port_id << 14) | (bandsector_id << 8) | (cc_id << 4) | ru_port_dl[0]
     = (0 << 14) | (0 << 8) | (0 << 4) | 0 = 0
```

---

### 8.5 tdd_switching_params — GPIO RF front-end control

Controls physical GPIO pins on the Gigalane board that enable/disable PA, LNA, TRX switches, and RFIC paths.

#### GPIO pin assignment

| Signal | Antenna 0 | Antenna 1 | Ant 2/3 | Physical meaning |
|--------|-----------|-----------|---------|------------------|
| `gpio_rfic_tx_en` | 0 | 1 | 255 (NC) | Enable RFIC TX path. |
| `gpio_rfic_rx_en` | 2 | 3 | 255 | Enable RFIC RX path. |
| `gpio_trx_switch` | 19 | 20 | 255 | TDD TRX switch (shared antenna path). |
| `gpio_pa_en` | 15 | 16 | 255 | Power Amplifier enable. |
| `gpio_lna_en` | 13 | 14 | 255 | Low Noise Amplifier enable. |
| `gpio_lna_bp` | 11 | 12 | 255 | LNA bypass (high-input-level path). |
| `gpio_tx_driver_en` | 7 | 8 | 255 | TX driver stage enable. |
| `gpio_rx_driver_en` | 9 | 10 | 255 | RX driver stage enable. |

`255` = GPIO not connected for that antenna.

#### GPIO polarity

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `gpio_polarity_rfic_tx_en` | `1` | Active-high: GPIO HIGH → TX enabled. |
| `gpio_polarity_rfic_rx_en` | `1` | Active-high: GPIO HIGH → RX enabled. |
| `gpio_polarity_trs_tx` | `1` | Active-high TRX switch TX position. |
| `gpio_polarity_pa_en` | `1` | Active-high PA enable. |
| `gpio_polarity_lna_en` | `0` | **Active-low**: GPIO LOW → LNA enabled. |
| `gpio_polarity_lna_bp` | `0` | Active-low LNA bypass. |
| `gpio_polarity_tx_driver_en` | `0` | Active-low TX driver. |
| `gpio_polarity_rx_driver_en` | `0` | Active-low RX driver. |

#### TDD switching padding times (nanoseconds)

Advance/delay of each GPIO transition relative to the slot boundary.

| Parameter | Example (ns) | Physical meaning |
|-----------|--------------|------------------|
| `update_tdd_padding_time` | `1` | Apply custom padding values below. |
| `rfic_tx_en_on_pad` | `7685` | Turn RFIC TX on 7.685 µs **before** DL slot boundary. |
| `rfic_tx_en_off_pad` | `2000` | Turn RFIC TX off 2 µs after boundary. |
| `rfic_rx_en_on_pad` | `12700` | Turn RFIC RX on 12.7 µs before UL slot. |
| `rfic_rx_en_off_pad` | `2000` | Turn RFIC RX off 2 µs after UL slot end. |
| `trs_tx_on_pad` | `5000` | Switch TRX to TX 5 µs early. |
| `trs_tx_off_pad` | `2000` | Hold TRX in TX 2 µs late. |
| `pa_en_on_pad` | `5000` | Enable PA 5 µs before DL emission. |
| `pa_en_off_pad` | `2000` | Disable PA 2 µs after DL ends. |
| `lna_en_on_pad` | `12700` | Enable LNA 12.7 µs before UL reception. |
| `lna_en_off_pad` | `2000` | Disable LNA 2 µs after UL ends. |
| `lna_bp_on_pad` | `12700` | LNA bypass timing (same as LNA on). |
| `lna_bp_off_pad` | `2000` | LNA bypass off delay. |
| `tx_driver_en_on_pad` | `5000` | TX driver early enable. |
| `tx_driver_en_off_pad` | `2000` | TX driver late disable. |
| `rx_driver_en_on_pad` | `12700` | RX driver early enable. |
| `rx_driver_en_off_pad` | `2000` | RX driver late disable. |

**Physical meaning:** RF switches and PAs take finite time to turn on/off (µs scale). Padding ensures the PA is fully enabled **before** IQ samples reach the antenna, and disabled **after** the last sample — preventing spurious emissions and receiver desense. Values are board-specific (PCB trace length, RFIC settling time).

**Example — DL slot transition:**

```
Time →
        |← 7685 ns →|  DL slot starts
        RFIC TX ON ─┤
        |← 5000 ns →|
        PA ON ──────┤
                      |← 2000 ns →| DL slot ends
                      RFIC TX OFF ─┤
```

---

## 9. carrier_activate_req.json (msg_id = 12)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `carrier_status_switch` | `2` | 2 bits per carrier in bitmap. `2` = **activate**. `1` = deactivate. `0` = no change. |

**Example:** `carrier_status_switch=2` → binary `10` → activate carrier 0.

**Physical meaning:** Final "go live" command. Until this message, the SoC is configured but not transmitting RF energy. Activation enables PA, starts TDD switching, and begins eCPRI IQ processing.

---

## 10. status_read_req.json (msg_id = 108)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `status_id` | `4` | Status type to query. |

### status_id values

| ID | Name | Physical meaning |
|----|------|------------------|
| 0 | CHIP_STATUS | SoC health, boot state. |
| 1 | TOD_SYNC | PTP/1PPS lock state (FREERUN/LOCKED/HOLDOVER). |
| 2 | ECPRI_LINK | eCPRI Ethernet link up/down. |
| 3 | PVT | Process/Voltage/Temperature sensors. |
| **4** | **PVT** (used) | Die temperature, voltage rails — thermal protection. |
| 5 | ECPRI_PACKET_PROCESSOR | IQ packet processing stats. |
| 6 | SW_VERSION_INFO | Firmware version string. |
| 7 | ECPRI_RS_FEC | FEC corrected/uncorrected errors. |
| 8 | ECPRI_MAC | MAC-level counters. |
| 9 | ECPRI_SWITCH | Internal switch stats. |
| 10 | DPLL | Clock PLL lock status. |

**Example:** `status_id=4` → read SoC temperature and supply voltages after carrier activation.

---

## 11. Optional / Runtime Messages

These files exist in `uc2.gl.100` but are not in the active `msg_req_list.ini` flow.

### 11.1 prach_config_req.json (msg_id = 4)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `static_prach_config_id` | `0` | PRACH configuration index. |
| `pattern_period` | `1` | PRACH pattern repeats every 1 frame. |
| `sequence_duration` | `1024` Ts | PRACH sequence length in samples (1/30.72 MHz units). |
| `scs_config` | `193` (`0xC1`) | MSB=FFT size (4096), LSB=SCS (30 kHz). |
| `number_of_prach_patterns` | `1` | One PRACH pattern. |
| `carrier_idx` | `0` | Associated carrier 0. |
| `guard_tone_low_re` | `2` | Guard REs below PRACH in frequency. |
| `num_prach_re` | `139` | PRACH occupies 139 REs (Format B4). |
| `guard_tone_high_re` | `3` | Guard REs above PRACH. |
| `subframe_id` | `9` | PRACH in subframe 9. |
| `time_offset` | `15360` Ts | Time offset within subframe. |
| `number_of_repetition` | `12` | 12 PRACH repetitions per occasion. |
| `cp_length` | `484` Ts | PRACH cyclic prefix length. |
| `gp_length` | `396` Ts | PRACH guard period. |
| `is_static_compress` | `1` | Static 9-bit BFP for PRACH eCPRI. |

**Physical meaning:** Configures random access channel reception. Disabled in current flow — PRACH may be handled via O-RAN NETCONF uplane-conf instead.

---

### 11.2 sync_update_req.json (msg_id = 14)

Same parameters as `sync_scheme_params` in §3.4. Used for runtime sync source changes without full RU re-init.

---

### 11.3 eth_phy_delay_modify_req.json (msg_id = 17)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `tsu_delta_phy_delay_rx_ns` | `0` | Incremental RX timestamp correction (ns). |
| `tsu_delta_phy_delay_rx_fns` | `0` | Incremental RX fractional ns correction. |
| `tsu_delta_phy_delay_tx_ns` | `0` | Incremental TX timestamp correction. |
| `tsu_delta_phy_delay_tx_fns` | `0` | Incremental TX fractional ns correction. |

**Physical meaning:** Fine-tune eCPRI timestamp alignment after initial bring-up (e.g., after fiber length change).

---

### 11.4 dl_gain_update_req.json (msg_id = 114)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `carrier_idx` | `0` | Target carrier. |
| `dl_amplitude_scale` | `1024` | DL digital gain (64–65535). Higher = more TX power (within PA limits). |

**Example:** `dl_amplitude_scale=1024` → nominal power; `2048` → ~+6 dB digital gain.

---

### 11.5 ul_scale_update_req.json (msg_id = 115)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `carrier_idx` | `0` | Target carrier. |
| `scale` | `0` | UL power scale: -1=−6dB, 0=0dB, 1=+6dB, 2=+12dB. Only valid when `ul_fft_dynamic_scaling_enable=0`. |

---

### 11.6 dco_step_ctrl_req.json (msg_id = 65282)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `step` | `1` | Nudge the DCO (Digitally Controlled Oscillator) by N steps. Positive = increase frequency, negative = decrease. Used for fine PTP frequency adjustment. |

---

### 11.7 measurement_status_update_req_list.json (msg_id = 109)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `measurement_group` | `0` / `1` | 0=TX measurement, 1=RX window, 2=EPE, 3=Transceiver, 4=Symbol RSSI. |
| `measurement_interval` | `0` | `0` = aperiodic; N = report every N seconds. |
| `active` | `0` | `0` = disabled, `1` = enabled. |
| `object_unit` | `0` | 0=RU, 1=Transport, 2=eAxC ID. |
| `report_info` | `0` | 0=Count, 1=Max, 2=Min, 3=Average, 4=First, 5=Latest, 6=Histogram. |

---

### 11.8 measurement_counter_read_req.json (msg_id = 110)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `measurement_group` | `0` | TX measurement counters (tx_total, tx_total_c). |
| `object_unit` | `0` | RU-level aggregation. |
| `report_info` | `0` | Return count values. |

**RX window counters (group 1):** `rx_on_time`, `rx_early`, `rx_late`, `rx_corrupted` — measure fronthaul timing quality.

---

### 11.9 fault_condition_update_req.json (msg_id = 116)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `fault_id` | `1` | Fault alarm ID to update thresholds. |
| `num_data` | `2` | Number of threshold values. |
| `condition_info` | `[110, 100]` | Fault-specific threshold pairs (e.g., temperature warning/critical in °C). |

---

### 11.10 cli_config_db.json — AIMAS (optional)

| Parameter | Example | Physical meaning |
|-----------|---------|------------------|
| `infer_enable` | `0` | AI inference disabled. |
| `train_enable` | `0` | On-device training disabled. |
| `upload_enable` | `0` | Data upload disabled. |
| `server` | `192.168.150.15:1883` | MQTT broker for AI telemetry. |
| `infer_interval` | `3` s | Inference period. |
| `upload_interval` | `5` s | Upload period. |
| `upload_max_samples` | `0` | Unlimited upload samples. |

---

## 12. Gigalane vs Default Picocom Summary

Key parameters customized for **4.77 GHz** on the Gigalane PC805 board:

| Parameter | File | Picocom default | Gigalane uc2.gl.100 | Why it matters |
|-----------|------|-----------------|---------------------|----------------|
| `carrier_freq` | rf_config, dfe_config | 3522180 (3.52 GHz) | **4770000 (4.77 GHz)** | RF center frequency |
| `dl_wave_delay` | carrier_config | 5685 ns | **3807 ns** | DL timing for 4.77 GHz RF path |
| `ul_wave_delay` | carrier_config | 1026 ns | **1740 ns** | UL timing / TA calibration |
| `ru_port_ul_prach[0]` | carrier_config | 0 | **8** | PRACH eAxC stream mapping |
| `vlan_id` | du_config | 96 | **10** | CU-plane network VLAN |
| `vlan_id_mplane` | ru_init | 96 | **1** | Management VLAN |
| `oru_mac_addr` | ru_init | demo MAC | **00:38:F3:AB:1E:E2** | Board factory MAC |
| `mac_addr` | du_config | demo MAC | **80:09:02:0F:08:01** | DU MAC |
| `synce_acceptable_ssm` | ru_init | 0 | **7** | Accept EEC1 SyncE quality |

---

## References

- Picocom RU OAM API: `sources/rfic_afe7769d-1.6/AFECLibs/CAFE/oru_oam_api/ecpri/oru_oam_api.h`
- Measurement counters: `sources/rfic_afe7769d-1.6/AFECLibs/CAFE/oru_oam_api/measurement_counter_definitions.h`
- O-RAN uplane-conf (4.77 GHz): `sources/robotframework-7.0.1/tests/scripts/uplane_conf/uplane_conf_4770000_7dsuu.xml`
- Use case configs: `sources/oam_netconf_2.0.0/usecases/pc805/uc2.gl.100/`

---

*Document generated for Gigalane PC805 SOC parameter configuration. Align O-RAN NETCONF XML with these values before field deployment.*
