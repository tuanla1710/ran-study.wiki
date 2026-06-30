# IQ Data Inject — TM3.1a Test Design Report

**Tag:** `added iq inject LATUAN 2026.06.29 __PORTING_TM_MODE__`  
**Status:** Phase B validated (inject infrastructure); Phase C pending (real TM3.1a golden IQ)  
**Related:** [tm_mode_iq_inject.md](tm_mode_iq_inject.md) (implementation), [README.md](README.md) (asset format)

---

## 1. Executive Summary

OAI DU phy-test can generate a **Keysight-aligned TM3.1a** waveform (256-QAM, MCS 27, 273 PRB, 1×1, DDSUU) over O-RAN FHI 7.2. An optional **frequency-domain IQ inject** overlay (`fhi_72.tm_iq_inject`) can replace `txdataF_BF` samples before eCPRI packing.

**Current finding:** With `enable=1` and `mode=REPLAY` using the **default synthetic** `.testmode.bin`, the VSA shows **RF power** but **no valid TM3.1a EVM or constellation**. This is expected: the synthetic file is infrastructure smoke-test data, not a compliant TM3.1a waveform.

**Path forward:** Capture **real TM3.1a IQ** when `enable=0` and VSA EVM passes, convert to OAIT `.testmode.bin`, then re-test with `REPLAY`. Until golden IQ is available, use **`enable=0`** for TM/EVM validation.

> **One-line conclusion:** EVM is not visible with the current inject method because REPLAY overwrites the entire PHY-generated TM3.1a waveform with synthetic random-QAM data that is not a valid test model. Real TM3.1a IQ capture and replay is required for inject-based EVM validation.

---

## 1.1 요약 (Korean Summary)

OAI DU phy-test는 O-RAN FHI 7.2(eCPRI) 환경에서 **Keysight 정렬 TM3.1a** 파형(256-QAM, MCS 27, 273 PRB, 1×1, DDSUU)을 생성할 수 있습니다. 선택적 **주파수 영역 IQ 인젝트**(`fhi_72.tm_iq_inject`)는 eCPRI 패킹 직전 `txdataF_BF` 샘플을 덮어쓸 수 있습니다.

### 현재 결과

| 항목 | `enable=0` (PHY만) | `enable=1` + REPLAY (합성 파일) |
|------|-------------------|--------------------------------|
| RF 전력 | 있음 | 있음 |
| SSB 동기 | 정상 | 불안정 / 실패 |
| PDSCH 별자리 | 표시됨 | 표시 안 됨 |
| **EVM (TM3.1a)** | **통과** | **실패 / 측정 불가** |

### 근본 원인

`REPLAY` 모드는 모든 DL OFDM 심볼에 대해 **전체 심볼 `memcpy`**를 수행하여, OAI가 생성한 TM3.1a 파형(SSB, DMRS, 스크램블링, 속도 매칭)을 **합성 랜덤 256-QAM** 파일로 교체합니다. 합성 파일은 TM3.1a 테스트 모델이 아니므로 VSA가 디코딩할 수 없습니다.

**RF 전력 ≠ 유효한 TM 구조.** 인젝트 경로는 정상 동작하지만, 공중파형이 TM3.1a 규격을 만족하지 않습니다.

### 권장 사항

| 시점 | 조치 |
|------|------|
| **지금** | TM/EVM 검증: **`enable=0`** 사용 |
| **지금** | 인젝트 인프라 스모크 테스트: `enable=1` + 합성 bin (EVM 기대하지 않음) |
| **이후** | `enable=0`에서 VSA EVM 통과 시 **실제 TM3.1a IQ 캡처** → OAIT `.testmode.bin` 변환 → `REPLAY` 재테스트 |

### 테스트 단계

- **Phase A** (완료): `enable=0` — 기준 TM3.1a, VSA EVM 통과  
- **Phase B** (완료): `enable=1` + 합성 파일 — 인젝트 경로·RF 전력 검증  
- **Phase C** (대기): 실제 TM3.1a golden IQ 캡처 후 REPLAY  
- **Phase D** (설계): `phy_first`, `respect_dl_bitmap` — PHY와 인젝트 공존  

> **한 줄 결론:** 현재 방식에서 EVM이 보이지 않는 이유는 REPLAY가 PHY TM3.1a 파형 전체를 합성 랜덤 QAM으로 덮어쓰기 때문입니다. 인젝트 기반 EVM 검증에는 **실제 TM3.1a IQ 캡처 및 재생**이 필요합니다.

---

## 2. Scope and Test Objectives

| Objective | Method | Status |
|-----------|--------|--------|
| Run TM3.1a phy-test on OAI DU (FHI 7.2) | `MODE_IDX=2`, `--phy-test`, `tm_mode` | Done |
| VSA sync, constellation, EVM (Keysight) | `enable=0`, `*.256qam.conf` or inject conf with `enable=0` | Pass |
| Verify IQ inject compile/runtime path | `enable=1`, `mode=REPLAY`, synthetic `.testmode.bin` | Pass (power, logs) |
| Replay **real** TM3.1a IQ through inject | Golden capture → OAIT bin → `REPLAY` | **Pending** |
| Hybrid PHY + inject (optional) | `phy_first`, `respect_dl_bitmap`, `skip_ssb` | Design only |

**Reference template:** `configs/gnb/002.gnb.sa.tm.band79.100mhz.273.fhi72.1x1.tm3p1.iq.inject.conf`

**TM3.1a parameters:**

| Parameter | Value |
|-----------|--------|
| Test model | TM3.1 / TM3.1a, 256-QAM |
| DL MCS | 27 |
| PRB / BW | 273 / 100 MHz |
| Numerology | 1 (30 kHz) |
| MIMO | 1×1 |
| TDD | DDSUU (`dl_bitmap=7` or `--D 3` for slots 0–1) |
| FH | FHI 7.2 eCPRI, IQ width 9 (uncompressed inject path) |

---

## 3. Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  oai-du.service  (MODE_IDX=2)                                    │
│  nr-softmodem -O gnb.conf --phy-test                            │
├─────────────────────────────────────────────────────────────────┤
│  tm_mode (gNB conf)          │  fhi_72.tm_iq_inject (gNB conf)   │
│  • dl_mcs / dl_bw / bitmap   │  • enable, mode, iq_file          │
│  • ssb_rate_match            │  • ant_mask, sym_mask             │
├──────────────────────────────┴──────────────────────────────────┤
│  PHY / MAC phy-test  →  ru->txdataF_BF[ant][sym × nfft]         │
│                              │                                   │
│                    tm_iq_inject_apply_symbol()  (if enabled)    │
│                              │                                   │
│  oaioran.c  →  eCPRI pack  →  O-RU  →  RF  →  VSA               │
└─────────────────────────────────────────────────────────────────┘
```

**Key point:** IQ inject is an **FH overlay**, not a replacement for phy-test scheduling. PHY/MAC continue to run; inject modifies frequency samples immediately before FH export.

**Inject hook:** `sources/openairinterface5g-v26.w14/radio/fhi_72/oaioran.c` (~line 629), before eCPRI pack.  
**Inject logic:** `sources/openairinterface5g-v26.w14/radio/fhi_72/tm_iq_inject.c`

![IQ inject architecture](iq_inject_report_architecture.png)

*Figure 1 — Signal path: PHY generates TM3.1a into `txdataF_BF`; when `enable=1`, REPLAY overwrites before eCPRI.*

### Two independent gates

| Layer | Gate | Control |
|-------|------|---------|
| Compile | `ENABLE_TM_IQ_INJECT` | CMake on `oran_fhlib_5g`; default ON in porting tree |
| Runtime | `fhi_72.tm_iq_inject.enable` | `0` = PHY TX only; `1` = arm after file load |

---

## 4. Current Configuration

```conf
fhi_72.tm_iq_inject = {
  enable   = 1;
  mode     = "REPLAY";
  iq_file  = "/etc/oai-gnb/conf/tm_iq/tm31a_n79_100m_1x1.testmode.bin";
  ant_mask = 0;    # 0 = all TX antennas
  sym_mask = 0;    # 0 = all DL OFDM symbols
  max_file_mb = 256;
};
```

**Default asset:** `configs/gnb/tm_iq/tm31a_n79_100m_1x1.testmode.bin`  
- Profile: `frame` (280 symbols = 10 ms)  
- Source: **synthetic** random 256-QAM in PDSCH band (SC 0–3276)  
- Purpose: inject infrastructure validation only  

**Replay indexing:**

```
gsym   = (20 × frame + slot) × 14 + sym_idx
sym_ix = gsym % num_symbols
offset = sym_ix × nfft    (int32 c16_t per RE)
```

---

## 5. Why EVM Is Not Visible (Current Method)

### 5.1 Root cause: full-symbol overwrite with non-TM content

In `REPLAY` mode, inject performs a **full-symbol `memcpy`** over the entire `txdataF_BF` vector for every downlink OFDM symbol:

```c
memcpy(pos, g_tm.replay[ant_id] + off, (size_t)fftsize * sizeof(int32_t));
```

This **replaces** the OAI-generated TM3.1a waveform — SSB, PDSCH DMRS, scrambling, rate-matching, and 256-QAM mapping — with the replay file contents.

![Signal overwrite concept](iq_inject_report_signal_overwrite.png)

*Figure 2 — REPLAY replaces the entire frequency-domain symbol; PHY TM structure is lost.*

### 5.2 Synthetic file ≠ TM3.1a waveform

The default `.testmode.bin` contains **pseudo-random 256-QAM** in the PDSCH subcarrier range. It does **not** include:

- Correct **SSB / PBCH** structure and periodicity  
- **DMRS** sequences and positions per TM3.1a / 3GPP  
- **Scrambling** and **rate-matching** around SSB REs  
- Correct **slot / symbol** alignment with VSA measurement windows  

### 5.3 Observed symptoms

| Observation | `enable=0` (PHY only) | `enable=1` + REPLAY (synthetic) |
|-------------|----------------------|----------------------------------|
| RF power on port 0 | Present | Present |
| O-RU `dl_pauout` | Active | Active |
| O-RU TSSI | May read sentinel (-163 dBm) | Same — not reliable for RF proof |
| SSB sync | OK | Unreliable / broken |
| PDSCH constellation | OK | Not visible |
| EVM (TM3.1a) | Pass | **Fail / not measurable** |

**RF power ≠ valid TM structure.** Inject successfully drives the TX chain; the VSA cannot decode a non-compliant waveform.

![VSA observation comparison](iq_inject_report_evm_comparison.png)

*Figure 3 — VSA: RF power present in both modes; EVM only with `enable=0` or golden REPLAY file.*

![Constellation concept](iq_inject_report_constellation.png)

*Figure 4 — PHY TM3.1a has structured 256-QAM; synthetic file is random QAM without TM encoding.*

### 5.4 Inject scope vs PHY scheduling

| Mechanism | Slot filter | Symbol scope |
|-----------|-------------|--------------|
| PHY phy-test (`dl_bitmap` / `--D N`) | Only bitmap slots (e.g. 0,1 for `--D 3`) | PDSCH per scheduler |
| IQ inject (`REPLAY`) | All TDD DL slots (not UL) | **All DL symbols**, full `nfft` |

On scheduled DL slots, inject **overwrites** valid PHY TM. On mixed slots (e.g. slot 2 in DDSUU), PHY may not schedule PDSCH, but inject can still transmit synthetic IQ on DL symbols.

**`skip_ssb` alone is insufficient:** even if SSB symbols (0–3) were preserved, PDSCH symbols on DL slots 0 and 1 would still be overwritten.

---

## 6. Test Phases

### Phase A — Baseline TM3.1a (production validation)

| Item | Value |
|------|--------|
| Config | `*.256qam.conf` or `iq.inject.conf` with **`enable=0`** |
| Purpose | Confirm OAI phy-test TM3.1a: SSB sync, PDSCH, EVM on VSA |
| Pass criteria | VSA locks, constellation visible, EVM within Keysight limits |

```bash
# In iq.inject.conf set enable=0, or use stock TM conf
sudo systemctl restart oai-du
journalctl -u oai-du | grep -E 'phy-test|tm_iq_inject'
# Expect: tm_iq_inject disabled; VSA EVM OK
```

### Phase B — Inject infrastructure (current synthetic file)

| Item | Value |
|------|--------|
| Config | `enable=1`, `mode=REPLAY`, synthetic `.testmode.bin` |
| Purpose | Verify inject path: file load, CRC, hook, deploy, RF power |
| Pass criteria | Log `tm_iq_inject: ACTIVE`; eCPRI TX; RF power present |
| **EVM** | **Not required** — expected to fail |

```bash
sudo systemctl restart oai-du
journalctl -u oai-du | grep tm_iq_inject
# Expect:
#   tm_iq_inject: ... v2 mu=1 prb=273 tm_mode=31 ...
#   tm_iq_inject: ACTIVE mode=REPLAY nfft=4096 num_symbols=280 ...
```

### Phase C — Golden TM3.1a IQ replay (planned)

| Item | Value |
|------|--------|
| IQ source | Capture from Phase A when `enable=0` and VSA EVM passes |
| Conversion | `generate_tm_iq.sh --time-bin <capture> --profile capture` or FD dump from `txdataF_BF` |
| Config | `enable=1`, `mode=REPLAY`, golden `.testmode.bin` |
| Purpose | Replay **identical** TM3.1a waveform through inject path |
| Pass criteria | VSA EVM comparable to Phase A (± tolerance) |

**Workflow:**

```
1. enable=0  →  run TM3.1a  →  VSA EVM PASS (baseline)
2. Capture IQ (see §7)
3. generate_tm_iq.sh --time-bin <file> --profile capture --basename tm31a_golden
4. Update iq_file in gnb.conf
5. enable=1  →  REPLAY golden bin  →  VSA EVM compare to step 1
```

### Phase D — Hybrid overlay (optional, future)

| Item | Value |
|------|--------|
| Config | `phy_first=1`, `respect_dl_bitmap=1`, `skip_ssb=1` *(not yet implemented)* |
| Purpose | PHY TM on scheduled slots; inject only on empty symbols |
| Use case | Coexist PHY EVM and inject on non-scheduled resources |

![Test phases roadmap](iq_inject_report_test_phases.png)

*Figure 6 — Test roadmap: Phase A baseline → Phase B inject smoke → Phase C golden replay.*

---

## 7. Real TM3.1a IQ Capture Sources

| Source | Feasibility | Quality | Notes |
|--------|-------------|---------|-------|
| **FD dump from DU** (`txdataF_BF`) | Best | Exact inject layout | Requires dump hook (not in tree yet) |
| **VSA / RF TD export** → `--time-bin` | Good | High if aligned | 30.72 Msps @ μ=1; slot/CP alignment; verify SC mapping |
| **Vendor raw int16 TD** | Good | Depends on capture point | `generate_tm_iq.sh --time-bin` |
| **eCPRI pcap (DU–RU)** | Hard | N/A today | IQ is block-float compressed; no direct converter |
| **Synthetic generator** | Infra only | **No TM EVM** | Default `.testmode.bin`; power test only |

### Golden file requirements (OAIT v2)

| Field | Requirement |
|-------|-------------|
| `payload_format` | `FD_C16` (int32 `c16_t` per RE) |
| Layout | Same as `txdataF_BF`: RB0 @ SC0, `nfft=4096` |
| `num_ant` | Match DU TX count (1×1 → 1) |
| `num_symbols` | 14 (slot) or 280 (frame); drives replay period |
| FH path | Uncompressed (`XRAN_COMPMETHOD_NONE`) |
| CRC | OAIT v2 CRC32 over payload |

### Generate commands

```bash
# Synthetic (infra only — no TM EVM)
./scripts/tm_iq/generate_tm_iq.sh

# Import vendor / VSA time-domain capture (golden path)
./scripts/tm_iq/generate_tm_iq.sh \
  --time-bin /path/to/captured_tm.iq \
  --profile capture \
  --basename tm31a_golden

# Inspect
./scripts/tm_iq/inspect_tm_iq.sh configs/gnb/tm_iq/tm31a_golden.testmode.bin
```

### TD → FD conversion caveat

`generate_tm_iq.py` converts time-domain captures via FFT. The synthetic generator uses **OAI `txdataF_BF` layout (RB0 @ SC0)**. RF captures must be verified for:

- Correct sample rate (30.72 Msps for μ=1, 4096 FFT)  
- Slot / CP boundary alignment  
- Subcarrier index mapping (compare debug PNG constellation vs Phase A baseline)  

---

## 8. Slot Behavior Reference (`--D 3`, DDSUU)

| Slot | TDD role | PHY PDSCH (`--D 3`) | Inject (`REPLAY`, current) | On-air with synthetic |
|------|----------|---------------------|----------------------------|------------------------|
| 0 | DL + SSB | TM3.1a from PHY | Overwrites all DL symbols | Synthetic — no EVM |
| 1 | DL | TM3.1a from PHY | Overwrites all DL symbols | Synthetic — no EVM |
| 2 | Mixed | No PDSCH | Injects on DL symbols | Synthetic power only |
| 3, 4 | UL | No DL TX | Skipped (no DL path) | Silent |

With **`enable=0`:** slots 0–1 carry valid PHY TM3.1a; VSA EVM OK.  
With **`enable=1` + synthetic REPLAY:** slots 0–1 carry random QAM; VSA cannot decode TM3.1a.

![DDSUU slot timeline --D 3](iq_inject_report_slot_timeline.png)

*Figure 5 — PHY schedules PDSCH on slots 0–1 only (`--D 3`); inject active on all DL slots and overwrites TM.*

---

## 9. Recommendations

### Now (before golden IQ)

| Task | Action |
|------|--------|
| TM3.1a / EVM validation | **`enable=0`** |
| Inject path smoke test | `enable=1` + synthetic bin; check logs and RF power only |
| Do not expect EVM | With synthetic `REPLAY` — by design |

### After golden IQ available

| Task | Action |
|------|--------|
| Capture | Phase A baseline with VSA EVM pass |
| Convert | `generate_tm_iq.sh --time-bin` or FD dump |
| Replay test | `enable=1`, `mode=REPLAY`, golden `iq_file` |
| Compare | EVM Phase A vs Phase C |

### Optional future enhancements

- `phy_first=1` — skip inject when PHY already has IQ in PDSCH band  
- `respect_dl_bitmap=1` — skip inject on `dl_bitmap` slots  
- `skip_ssb=1` — protect SSB symbols on SSB slots  
- `txdataF_BF` dump hook in DU for bit-exact golden files  
- eCPRI pcap → OAIT converter  

---

## 10. File Index

| Path | Role |
|------|------|
| `configs/gnb/tm_iq/iq_data_inject_tm31a_report.md` | This report |
| `configs/gnb/tm_iq/plot_tm_iq_report_figures.py` | Regenerate report figures (PNG) |
| `configs/gnb/tm_iq/iq_inject_report_*.png` | Report figures (6 panels) |
| `configs/gnb/tm_iq/tm_mode_iq_inject.md` | Implementation design |
| `configs/gnb/tm_iq/README.md` | OAIT format and tooling |
| `configs/gnb/tm_iq/tm31a_n79_100m_1x1.testmode.bin` | Default synthetic asset |
| `configs/gnb/002...iq.inject.conf` | Active inject gNB template |
| `sources/.../radio/fhi_72/tm_iq_inject.c` | Loader and REPLAY logic |
| `sources/.../radio/fhi_72/oaioran.c` | Inject hook before eCPRI |
| `scripts/tm_iq/generate_tm_iq.sh` | Asset generator wrapper |
| `scripts/tm_iq/inspect_tm_iq.sh` | Header / CRC validation |

---

## 11. Revision History

| Date | Author | Change |
|------|--------|--------|
| 2026-06-29 | LATUAN | Initial report: synthetic REPLAY EVM analysis; golden IQ test plan |
| 2026-06-29 | LATUAN | Added Korean summary (§1.1) and 6 explanatory figures |
