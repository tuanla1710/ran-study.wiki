# 5G NR UE Attach / Registration — Message Reference

**Stack:** OAI gNB v26.w14 + Open5GS + UE (OAI nr-uesoftmodem)  
**Lab defaults:** PLMN `001-01`, IMSI `001010000000001`, TAC `1`, DNN `internet`, S-NSSAI SST `1`, AMF `127.0.0.5`

Sequence overview (matches attach diagram):

```
UE → gNB PHY/MAC → rrc_gNB.c → Open5GS AMF → SMF → UPF
```

---

## Master message table

| # | Step | Message | Direction | Protocol | Interface | Key purpose |
|---|------|---------|-----------|----------|-----------|-------------|
| 1 | Cell search | MIB | gNB → UE | RRC (BCCH-BCH) | Uu | Basic cell params, SSB subcarrier spacing |
| 2 | Cell search | SIB1 | gNB → UE | RRC (BCCH-DLSCH) | Uu | PLMN, TAC, cell access, SI scheduling |
| 3 | Random access | PRACH preamble | UE → gNB | MAC | Uu | UL sync, obtain RA-RNTI |
| 4 | Random access | RAR (Msg2) | gNB → UE | MAC | Uu | UL grant, TC-RNTI, timing advance |
| 5 | RRC setup | RRCSetupRequest (Msg3) | UE → gNB | RRC (CCCH) | Uu | Establishment cause, UE identity |
| 6 | RRC setup | RRCSetup (Msg4) | gNB → UE | RRC (CCCH) | Uu | SRB1, masterCellGroup, C-RNTI |
| 7 | RRC setup | RRCSetupComplete | UE → gNB | RRC (DCCH/SRB1) | Uu | Selected PLMN, NAS piggyback |
| 8 | Registration | NAS Registration Request | UE → AMF (via gNB) | NAS-5GMM | N1 (in NGAP) | Register to 5GC, request PDU session |
| 9 | Registration | NGAP Initial UE Message | gNB → AMF | NGAP | N2 | Forward NAS, RAN UE NGAP ID, location |
| 10 | Auth | NAS Authentication Request | AMF → UE | NAS-5GMM | N1 | RAND, AUTN (5G-AKA) |
| 11 | Auth | NAS Authentication Response | UE → AMF | NAS-5GMM | N1 | RES* |
| 12 | Security | NAS Security Mode Command | AMF → UE | NAS-5GMM | N1 | Selected NAS algorithms, ngKSI |
| 13 | Security | NAS Security Mode Complete | UE → AMF | NAS-5GMM | N1 | Confirm NAS security |
| 14 | Context | NGAP Initial Context Setup Request | AMF → gNB | NGAP | N2 | Security key, GUAMI, PDU session list |
| 15 | AS security | RRC SecurityModeCommand | gNB → UE | RRC (DCCH) | Uu | AS algorithms, key derivation trigger |
| 16 | AS security | RRC SecurityModeComplete | UE → gNB | RRC (DCCH) | Uu | AS security active |
| 17 | Reconfig | RRCReconfiguration | gNB → UE | RRC (DCCH) | Uu | SRB2, DRB, NAS PDU (Reg Accept / PDU req) |
| 18 | Registration | NAS Registration Accept | AMF → UE | NAS-5GMM | N1 | 5G-GUTI, allowed NSSAI, T3512 |
| 19 | Registration | NAS Registration Complete | UE → AMF | NAS-5GMM | N1 | Ack registration |
| 20 | PDU session | NAS PDU Session Establishment Request | UE → AMF | NAS-5GSM | N1 | DNN, S-NSSAI, PDU type |
| 21 | PDU session | NGAP PDU Session Resource Setup Request | AMF → gNB | NGAP | N2 | QoS flows, UP transport info |
| 22 | PDU session | PFCP Session Establishment (N4) | SMF → UPF | PFCP | N4 | PDR/FAR/QER rules |
| 23 | PDU session | NGAP PDU Session Resource Setup Response | gNB → AMF | NGAP | N2 | DRB TEID, tunnel endpoints |
| 24 | Bearer | DRB setup (SDAP/PDCP/RLC) | gNB ↔ UE | RRC + PDCP | Uu / F1-U | User plane radio bearer |
| 25 | Data | GTP-U user traffic | UE ↔ UPF | GTP-U | N3 | IP packets (e.g. ping 10.45.0.1) |

---

## Phase 1 — Cell selection & system information

### 1. MIB (Master Information Block)

| Item | Value |
|------|-------|
| **Channel** | PBCH / BCH |
| **Direction** | gNB → UE (broadcast) |
| **Spec** | TS 38.331 §6.2.2 |
| **OAI source** | PHY PBCH (`nr_pbch.c`), MAC SIB scheduler |

| Field | Description | Example (lab) |
|-------|-------------|---------------|
| `systemFrameNumber` | 10-bit SFN (partial) | SFN = 0..1023 |
| `subCarrierSpacingCommon` | SCS for SIB1/Paging | `scs30or120` (30 kHz for band 79) |
| `ssb-SubcarrierOffset` | SSB offset | From gNB config |
| `dmrs-TypeA-Position` | DMRS position | `pos2` |
| `pdcch-ConfigSIB1` | CORESET#0, SearchSpace#0 | Index 4–12 per config |
| `cellBarred` | Cell barring | `notBarred` |

**Example:** UE decodes MIB on SSB → learns 30 kHz SCS → reads SIB1.

---

### 2. SIB1 (System Information Block 1)

| Item | Value |
|------|-------|
| **Channel** | DL-SCH (SI-RNTI) |
| **Direction** | gNB → UE |
| **Spec** | TS 38.331 §6.2.2 |

| Field | Description | Example (open5g-ran-core lab) |
|-------|-------------|-------------------------------|
| `cellAccessRelatedInfo.plmn-IdentityInfoList` | PLMN list | MCC=001, MNC=01 |
| `cellAccessRelatedInfo.tac` | Tracking Area Code | TAC = 1 |
| `cellAccessRelatedInfo.cellIdentity` | NR Cell ID | 36-bit from gNB ID + cell ID |
| `servingCellConfigCommon` | DL/UL BW, SCS, TDD | 51 PRB, 30 kHz, band 79 |
| `ue-TimersAndConstants` | t300, t301, etc. | Per gNB config |
| `useFullResumeID` | Resume ID flag | false (initial attach) |

**Example:**

```
PLMN: 001-01
TAC:  000001 (hex) / 1 (decimal in OAI conf)
Band: n79, 20 MHz, 51 PRB @ 30 kHz
```

---

## Phase 2 — Random access (4-step CBRA)

### 3. PRACH — RACH preamble (Msg1)

| Item | Value |
|------|-------|
| **Direction** | UE → gNB |
| **Protocol** | MAC (PRACH) |
| **Spec** | TS 38.321 §5.1.1 |

| Field | Description | Example (lab) |
|-------|-------------|---------------|
| Preamble index | Selected from SIB1 RA config | e.g. index 0–63 |
| Preamble format | Long/short | Format per band/BWP |
| RA-RNTI | Derived from slot/OFDM/frequency | Used to monitor RAR |
| `prach-ConfigurationIndex` | From SIB1 | 159 (band 79 FHI config) |
| `preambleReceivedTargetPower` | Initial TX power | -118 dBm (E2E conf) |

**Example log (UE):** `Random Access Preamble transmitted`

---

### 4. RAR — Random Access Response (Msg2)

| Item | Value |
|------|-------|
| **Direction** | gNB → UE |
| **Protocol** | MAC (RAR) |
| **Spec** | TS 38.321 §6.1.5 |

| Field | Description | Example |
|-------|-------------|---------|
| `RAPID` | Preamble ID echo | Same as Msg1 preamble |
| `Timing Advance Command` | UL timing adjustment | e.g. TA = 0 (lab, co-located) |
| `UL Grant` | Resources for Msg3 | 27-bit grant |
| `Temporary C-RNTI` | TC-RNTI for Msg3/4 | e.g. 0x4601 |

**Example:** gNB responds on RA-RNTI → UE sends RRCSetupRequest on UL grant.

---

### 5. RRCSetupRequest (Msg3)

| Item | Value |
|------|-------|
| **Direction** | UE → gNB |
| **Protocol** | RRC (CCCH) |
| **Spec** | TS 38.331 §6.2.2 |
| **OAI source** | UE RRC (`rrc_UE.c`) |

| IE / Field | Description | Example |
|------------|-------------|---------|
| `rrcSetupRequest` | Message choice | Initial access |
| `establishmentCause` | Why connecting | `mo-Signalling` or `mo-Data` |
| `ue-Identity` | Random value or 5G-S-TMSI | `randomValue` (39 bits) |
| `registeredAMF` | Optional AMF info | Absent on first attach |
| `ng-5G-S-TMSI-Part1` | Optional | Absent on first attach |

**Example (conceptual ASN.1):**

```
RRCSetupRequest {
  rrcSetupRequest {
    establishmentCause = mo-Signalling,
    ue-Identity = randomValue: 0x1A2B3C4D5E
  }
}
```

---

## Phase 3 — RRC connection establishment

### 6. RRCSetup (Msg4)

| Item | Value |
|------|-------|
| **Direction** | gNB → UE |
| **Protocol** | RRC (CCCH) |
| **Spec** | TS 38.331 §6.2.2 |
| **OAI source** | `rrc_gNB_generate_RRCSetup()` in `rrc_gNB.c` |

| IE / Field | Description | Example |
|------------|-------------|---------|
| `radioBearerConfig.srb-ToAddModList` | SRB1 config | SRB1 with PDCP/RLC |
| `masterCellGroup` | SpCell config (MAC/PHY) | BWP, PDCCH, PDSCH params |
| `rrc-TransactionIdentifier` | Transaction ID | 0 |
| C-RNTI | Assigned in MAC | e.g. 0x4601 → permanent C-RNTI |

**Example:** gNB assigns C-RNTI, activates SRB1; UE can send NAS on SRB1.

---

### 7. RRCSetupComplete

| Item | Value |
|------|-------|
| **Direction** | UE → gNB |
| **Protocol** | RRC (DCCH / SRB1) |
| **Spec** | TS 38.331 §6.2.2 |
| **OAI handler** | `rrc_gNB_process_RRCSetupComplete()` → triggers NGAP |

| IE / Field | Description | Example |
|------------|-------------|---------|
| `selectedPLMN-Identity` | PLMN index from SIB1 | 0 (first PLMN = 001-01) |
| `registeredAMF` | Optional | Absent |
| `ng-5G-S-TMSI` | Optional | Absent on first registration |
| `dedicatedNAS-Message` | **NAS Registration Request** | See message #8 |

---

## Phase 4 — NAS registration (5GMM)

### 8. NAS Registration Request (inside RRCSetupComplete)

| Item | Value |
|------|-------|
| **Direction** | UE → AMF (transparent via gNB) |
| **Protocol** | NAS-5GMM |
| **Spec** | TS 24.501 §8.2.6 |
| **Message type** | `0x41` (Registration request) |

| IEI | Information Element | M/C/O | Example (lab) |
|-----|---------------------|-------|---------------|
| — | Extended protocol discriminator | M | 5GMM (`0x7E`) |
| — | Security header type | M | Plain (`0x00`) |
| — | Message type | M | `0x41` |
| — | 5GS registration type | M | Initial registration (`0x01`) |
| — | ngKSI | M | `0` (no key) |
| — | 5GS mobile identity | M | SUPI type IMSI: `001010000000001` |
| 2F | Non-current native NAS key set identifier | O | — |
| 52 | 5GMM capability | O | S1 mode, etc. |
| 50 | UE security capability | O | NEA0/1, NIA0/1/2/3 |
| 2E | Requested NSSAI | O | SST=1 |
| 25 | Uplink data status | O | — |
| 77 | Additional GUTI | O | — |
| 25 | Allowed PDU session status | C | — |
| 18 | UE status | O | — |
| 51 | Requested DRX parameters | O | — |
| 70 | UE's usage setting | O | — |
| 2B | Requested extended DRX | O | — |
| 78 | UE radio capability ID | O | — |
| 79 | Requested mapped NSSAI | O | — |
| 35 | Additional information requested | O | — |
| 22 | Requested WUS assistance | O | — |
| 65 | N5GC indication | O | — |
| 29 | Requested NB-N1 mode DRX | O | — |
| **39** | **5GS update type** | O | — |
| **31** | **Mobile station classmark 2** | O | — |
| **13** | **PDU session status** | O | — |
| **12** | **PDU session establishment request** | O | **Often piggybacked** — DNN `internet`, SST 1 |

**Lab example (from `configs/nrue/nrue.uicc.conf`):**

```
IMSI:        001010000000001
PLMN:        001-01
Registration type: Initial registration
Requested NSSAI: { SST: 1 }
PDU Session Establishment Request (optional piggyback):
  DNN: internet
  PDU session type: IPv4
  S-NSSAI: { SST: 1 }
```

---

### 9. NGAP Initial UE Message

| Item | Value |
|------|-------|
| **Direction** | gNB → AMF |
| **Protocol** | NGAP (N2) |
| **Spec** | TS 38.413 §8.3.1 |
| **OAI source** | `ngap_gNB_nas_procedures.c` |

| IE | Criticality | Description | Example (lab) |
|----|-------------|-------------|---------------|
| **RAN-UE-NGAP-ID** | Reject | gNB-local UE ID | e.g. `1` |
| **NAS-PDU** | Reject | Registration Request bytes | Transparent NAS |
| **UserLocationInformation** | Reject | NR CGI + TAC | nRCellIdentity from gNB ID 0xe00, TAC=1 |
| **RRC-Establishment-Cause** | Ignore | From RRCSetupRequest | `mo-Signalling` |
| 5G-S-TMSI | Optional | If re-attaching | — |
| UE Context Request | Optional | Request AMF context | `requested` |

**Example:**

```
InitialUEMessage {
  RAN-UE-NGAP-ID = 1,
  NAS-PDU = [Registration Request 0x41 ...],
  UserLocationInformationNR {
    nR-CGI { pLMNIdentity = 001-01, nRCellIdentity = ... },
    tAI { pLMNIdentity = 001-01, tAC = 000001 }
  },
  RRCEstablishmentCause = mo-Signalling
}
```

---

## Phase 5 — Authentication & NAS security

### 10. NAS Authentication Request

| Item | Value |
|------|-------|
| **Direction** | AMF → UE (NGAP Downlink NAS Transport) |
| **Message type** | `0x56` |
| **Spec** | TS 24.501 §8.2.25 |

| IE | Description | Example |
|----|-------------|---------|
| ngKSI | Key set identifier | `0` |
| ABBA | Anti-downgrade | `0x0000` |
| Authentication parameter RAND (5G-AKA) | 128-bit challenge | From UDM/AUSF |
| Authentication parameter AUTN (5G-AKA) | Network auth token | From AUSF |

**Example:** Open5GS AMF fetches auth vector from UDM using IMSI `001010000000001`, K/OPc from subscriber DB.

---

### 11. NAS Authentication Response

| Item | Value |
|------|-------|
| **Direction** | UE → AMF (Uplink NAS Transport) |
| **Message type** | `0x57` |

| IE | Description | Example |
|----|-------------|---------|
| Authentication response parameter (RES*) | 128-bit response | Computed from K + RAND |

**Lab keys (`nrue.uicc.conf`):**

```
K   = 465B5CE8B199B49FAA5F0A2EE238A6BC
OPc = E8ED289DEBA952E4283B54E88E6183CA
```

---

### 12. NAS Security Mode Command

| Item | Value |
|------|-------|
| **Direction** | AMF → UE |
| **Message type** | `0x5D` |
| **Spec** | TS 24.501 §8.2.26 |

| IE | Description | Example |
|----|-------------|---------|
| Selected NAS security algorithms | Cipher + integrity | NEA0/NIA2 (typical lab) |
| ngKSI | Key identifier | `0` |
| Replayed UE security capabilities | Echo UE caps | From Registration Request |
| IMEISV request | Optional | — |
| Additional 5G security information | Optional | — |

---

### 13. NAS Security Mode Complete

| Item | Value |
|------|-------|
| **Direction** | UE → AMF |
| **Message type** | `0x5E` |

| IE | Description | Example |
|----|-------------|---------|
| IMEISV | If requested | Optional |

After this message, **NAS integrity protection** is active on subsequent NAS messages.

---

## Phase 6 — Initial context setup & AS security

### 14. NGAP Initial Context Setup Request

| Item | Value |
|------|-------|
| **Direction** | AMF → gNB |
| **Protocol** | NGAP |
| **Spec** | TS 38.413 §8.3.1 |
| **OAI handler** | `ngap_gNB_handlers.c` |

| IE | Description | Example |
|----|-------------|---------|
| **AMF-UE-NGAP-ID** | AMF UE ID | e.g. `2` |
| **RAN-UE-NGAP-ID** | gNB UE ID | `1` |
| **GUAMI** | AMF identity | PLMN 001-01, AMF Region/Set/Pointer |
| **Allowed NSSAI** | Allowed slices | SST=1 |
| **Security Key** | K_gNB (256-bit) | Derived from K_AMF |
| **MobilityRestrictionList** | Optional | — |
| **UE Aggregate Maximum Bit Rate** | UE-AMBR | DL/UL bitrates |
| **Core Network Assistance Information** | Optional | — |
| **PDU Session Resource Setup Request List** | Sessions to establish | PDU session ID 1, QoS flow 5QI 9 |
| **Serving PLMN** | Serving PLMN | 001-01 |

**PDU Session Resource Setup item (nested):**

| Field | Example |
|-------|---------|
| PDU Session ID | `1` |
| S-NSSAI | SST=1 |
| N3 UP transport info | UPF GTP-U IP + TEID (from SMF) |
| QoS Flow Setup Request List | QFI=1, 5QI=9, non-GBR |

---

### 15. RRC SecurityModeCommand

| Item | Value |
|------|-------|
| **Direction** | gNB → UE |
| **Protocol** | RRC |
| **Spec** | TS 38.331 §6.2.2 |

| IE | Description | Example |
|----|-------------|---------|
| `securityConfigSMC` | AS security algorithms | NEA0/NIA2 |
| `rrc-TransactionIdentifier` | Transaction ID | 0 |

Triggers K_gNB → K_RRCint / K_RRCenc / K_UP derivation at UE and gNB.

---

### 16. RRC SecurityModeComplete

| Item | Value |
|------|-------|
| **Direction** | UE → gNB |
| **Protocol** | RRC |

| IE | Description |
|----|-------------|
| `rrc-TransactionIdentifier` | Echo transaction ID |

AS security (SRB integrity/ciphering) is now active.

---

### 17. RRCReconfiguration

| Item | Value |
|------|-------|
| **Direction** | gNB → UE |
| **Protocol** | RRC |
| **OAI source** | `rrc_gNB_generate_dedicatedRRCReconfiguration()` |
| **Spec** | TS 38.331 §6.2.2 |

| IE | Description | Example |
|----|-------------|---------|
| `radioBearerConfig` | SRB2 + DRB to add | SRB2, DRB1 (PDU session 1) |
| `secondaryCellGroup` | SpCell MAC/PHY config | Full BWP, DRX |
| `measConfig` | Measurements | Optional |
| `masterKeyUpdate` | Optional key refresh | — |
| `dedicatedNAS-MessageList` | **NAS messages to UE** | Registration Accept, PDU Session Accept |
| `rrc-TransactionIdentifier` | Transaction ID | 0 |

**Example bearer config:**

```
SRB2: PDCP/RLC for DCCH
DRB1:
  pdcp-Config: headerCompression rohc/off
  rlc-Config: AM
  sdap-Config: mapped to PDU session ID 1, QFI 1
```

---

## Phase 7 — Registration complete & PDU session

### 18. NAS Registration Accept

| Item | Value |
|------|-------|
| **Direction** | AMF → UE (in DL NAS Transport or RRCReconfiguration) |
| **Message type** | `0x42` |
| **Spec** | TS 24.501 §8.2.7 |

| IE | Description | Example |
|----|-------------|---------|
| 5GS registration result | Registration outcome | `0x01` (3GPP access) |
| 5G-GUTI | Assigned GUTI | AMF-assigned |
| Equivalent PLMNs | Optional | — |
| TAI list | Registration area | TAC 1 |
| Allowed NSSAI | Allowed slices | SST=1 |
| Configured NSSAI | Optional | — |
| Rejected NSSAI | Optional | — |
| Network feature support | Optional | — |
| T3512 value | Periodic registration timer | e.g. 54 min |
| PDU session status | Optional | — |
| PDU session reactivation result | Optional | — |

**Example:**

```
Registration Accept {
  5GS registration result = 3GPP access,
  5G-GUTI = { PLMN 001-01, AMF Region 1, Set 1, Pointer 1, 5G-TMSI 0x... },
  TAI list = { TAC 1 },
  Allowed NSSAI = { SST 1 },
  T3512 = 54 min
}
```

---

### 19. NAS Registration Complete

| Item | Value |
|------|-------|
| **Direction** | UE → AMF |
| **Message type** | `0x43` |

Empty or with SMS/PDU session status IEs. Confirms UE processed Registration Accept.

---

### 20. NAS PDU Session Establishment Request

| Item | Value |
|------|-------|
| **Direction** | UE → AMF |
| **Message type** | `0xC1` (5GSM) |
| **Spec** | TS 24.501 §8.3.1 |

| IE | Description | Example (lab) |
|----|-------------|---------------|
| PDU session ID | Session identifier | `1` |
| PTI | Procedure transaction ID | `1` |
| PDU session type | IP type | IPv4 (`0x01`) |
| SSC mode | Session/service continuity | SSC mode 1 |
| Extended protocol config options | DNS, MTU | Optional |
| Integrity protection max data rate | Optional | — |
| SM PDU DN request container | **DNN** | `internet` |
| S-NSSAI | Network slice | SST=1 |

**Note:** May be piggybacked in initial Registration Request or sent separately after Registration Accept.

---

### 21. NGAP PDU Session Resource Setup Request

| Item | Value |
|------|-------|
| **Direction** | AMF → gNB (may be inside Initial Context Setup or standalone) |
| **Protocol** | NGAP |
| **Spec** | TS 38.413 §8.2.1 |

| IE | Description | Example |
|----|-------------|---------|
| AMF-UE-NGAP-ID | AMF UE ID | `2` |
| RAN-UE-NGAP-ID | gNB UE ID | `1` |
| PDU Session Resource Setup List | Per-session params | See below |

**Per PDU session item:**

| Field | Example |
|-------|---------|
| PDU Session ID | `1` |
| S-NSSAI | SST=1 |
| PDU Session NAS-PDU | PDU Session Establishment Accept (optional) |
| UL NG-U UP TNL Information | UPF GTP-U: `127.0.0.7:2152`, TEID |
| PDU Session Aggregate Maximum Bit Rate | Session AMBR |
| QoS Flow Setup Request List | QFI=1, 5QI=9, ARP |

---

### 22. PFCP Session Establishment (N4) — SMF → UPF

| Item | Value |
|------|-------|
| **Direction** | SMF → UPF |
| **Protocol** | PFCP (N4) |
| **Spec** | TS 29.244 |

| IE | Description | Example (Open5GS) |
|----|-------------|-------------------|
| Node ID | SMF identity | SMF F-SEID |
| F-SEID | Session endpoint | SMF + UPF session IDs |
| Create PDR | Packet detection | Match UE IP, QFI, TEID |
| Create FAR | Forwarding action | N6 to DN, N3 to RAN |
| Create QER | QoS enforcement | MBR/GBR |
| Create URR | Usage reporting | Optional |
| UE IP Address | Assigned UE IP | `10.45.0.2/32` |
| F-TEID | GTP-U tunnel | UPF N3 TEID |

**Example Open5GS UPF:**

```
UE IP:     10.45.0.2
UPF N3:    127.0.0.7:2152
DN (N6):   ogstun → internet via NAT
```

---

### 23. NGAP PDU Session Resource Setup Response

| Item | Value |
|------|-------|
| **Direction** | gNB → AMF |
| **Protocol** | NGAP |
| **OAI source** | `ngap_gNB_nas_procedures.c` (InitialContextSetupResponse) |

| IE | Description | Example |
|----|-------------|---------|
| AMF-UE-NGAP-ID | AMF UE ID | `2` |
| RAN-UE-NGAP-ID | gNB UE ID | `1` |
| PDU Session Resource Setup Response List | Success/fail per session | Transfer DL UP params |
| **DL NG-U UP TNL Information** | gNB GTP-U endpoint | gNB IP + TEID for N3 |

**Failure example (common in this stack):**

```
PDUSessionResourceSetupResponse {
  PDU Session ID = 1,
  Result = unsuccessful,
  Cause = radio-resources-not-available / unknown
}
→ AMF sends UE Context Release Command → RRC Release (call drop)
```

**Root cause:** CU-UP not running → bearer setup fails. See `analysis_5gnr_call_dropt.md`.

---

### 24. NAS PDU Session Establishment Accept

| Item | Value |
|------|-------|
| **Direction** | AMF → UE |
| **Message type** | `0xC2` (5GSM) |

| IE | Description | Example |
|----|-------------|---------|
| PDU session ID | Session ID | `1` |
| Selected PDU session type | IP type | IPv4 |
| Authorized QoS rules | QoS rule list | QFI 1, 5QI 9 |
| PDU address | **Assigned UE IP** | `10.45.0.2` |
| S-NSSAI | Slice | SST=1 |
| Session-AMBR | Session bit rate | Per subscription |
| Always-on PDU session indication | Optional | — |

---

## Phase 8 — User plane

### 25. GTP-U user traffic

| Item | Value |
|------|-------|
| **Direction** | UE ↔ UPF (via gNB DRB) |
| **Protocol** | GTP-U (N3) + IP |
| **Spec** | TS 29.281 |

| Field | Description | Example (lab) |
|-------|-------------|---------------|
| Outer IP src/dst | gNB N3 ↔ UPF N3 | 127.0.0.115 ↔ 127.0.0.7 |
| UDP port | GTP-U | 2152 |
| TEID | Tunnel ID | Per bearer (from NGAP response) |
| Inner IP | UE packet | src=10.45.0.2, dst=10.45.0.1 (UPF) |

**Verify:**

```bash
ping -I oaitun_ue1 10.45.0.1 -c 4
./scripts/open5gs/check_data_path.sh
```

---

## Response messages summary (gNB → AMF / UE)

| Trigger | Response message | Direction |
|---------|------------------|-----------|
| Initial UE Message | Downlink NAS Transport (Auth Request) | AMF → gNB → UE |
| Auth Response | Downlink NAS Transport (Security Mode Command) | AMF → gNB → UE |
| Security Mode Complete | Initial Context Setup Request | AMF → gNB |
| Initial Context Setup Request | Initial Context Setup Response | gNB → AMF |
| Initial Context Setup Request | SecurityModeCommand + RRCReconfiguration | gNB → UE |
| SecurityModeComplete | RRCReconfigurationComplete | UE → gNB |
| PDU Session Resource Setup Request | PDU Session Resource Setup Response | gNB → AMF |
| Registration Complete | — (attach done) | — |

---

## OAI log anchors (grep during attach)

```bash
# gNB RRC / NGAP
grep -iE 'RRCSetup|RRCSetupComplete|SecurityMode|RRCReconfiguration|Initial.*UE|InitialContext|PDUSession|Registration' /var/log/oai-gnb/du.log

# AMF
journalctl -u open5gs-amfd --since "5 min ago" | grep -iE 'Registration|Authentication|Security Mode|PDU Session|Initial Context'

# UE
grep -iE 'RRCSetup|Registration|Authentication|PDU Session|NAS' nr-ue.log
```

---

## Related files in open5g-ran-core

| Area | Path |
|------|------|
| RRC gNB | `sources/openairinterface5g-v26.w14/openair2/RRC/NR/rrc_gNB.c` |
| NGAP | `sources/openairinterface5g-v26.w14/openair3/NGAP/ngap_gNB_nas_procedures.c` |
| UE UICC / NAS keys | `configs/nrue/nrue.uicc.conf` |
| gNB PLMN/TAC/cell | `configs/gnb/000.gnb.sa.e2e.band79.20mhz.51.fhi72.4x4.conf` |
| NAS simulator (no RF) | `sources/openairinterface5g-v26.w14/tests/nr-ue-nas-simulator/` |
| Attach troubleshooting | `/home/oran/latuan/analysis_5gnr_call_dropt.md` |

---

*Last updated: 2026-06-15*
