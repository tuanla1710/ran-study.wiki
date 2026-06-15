# Private 5G (P5G) Stack — End-to-End Technical Review

**Project:** open5g-ran-core (GIGALANE Private 5G)  
**Stack:** Open5GS 5GC + OAI gNB v26.w14 (CU-CP, CU-UP, DU) + NR-UE  
**Band / BW:** n79, 20 MHz (51 PRB), O-RAN FHI 7.2  
**PLMN:** 001/01 | **Slice:** SST=1 | **DNN:** internet | **UE subnet:** 10.45.0.0/16

This document addresses the ten review areas requested by the e2em reviewer, with flow charts, short explanations, and lab examples from the deployed system.

**Section 7.1–7.5** provide an extended **downlink source-code analysis**: Internet → UPF → CU-UP → DU → eCPRI → O-RU → UE, including how IP packets become transport blocks, QAM symbols, frequency-domain I/Q, and eCPRI frames.

**Section 8.0** documents **Session 1 troubleshooting**: observed ~1.2 Mbps UL / ~10 Mbps DL iperf3, ranked bottlenecks, and step-by-step fix guide.

**Section 11** lists **20 essential flows** for a e2em P5G / AI-RAN review: 5G call flows, O-RAN/RIC, and where AI fits in the GIGALANE stack.

---

## Stack Overview

```mermaid
flowchart TB
    subgraph UE["UE Layer"]
        NRUE[NR-UE / USRP B210]
    end
    subgraph RAN["OAI gNB (RAN)"]
        DU[DU — L1/MAC/PRACH]
        CUCP[CU-CP — RRC/NGAP]
        CUUP[CU-UP — PDCP/SDAP/N3]
        ORU[O-RU via eCPRI FHI 7.2]
    end
    subgraph CORE["Open5GS 5GC"]
        AMF[AMF — N2 NGAP]
        SMF[SMF — N4 PFCP]
        UPF[UPF — N3 GTP-U / N6]
        UDM[UDM/AUSF/PCF/NSSF]
    end
    subgraph DN["Data Network"]
        INET[Internet via ogstun NAT]
    end

    NRUE <-->|Uu Air| ORU
    ORU <-->|eCPRI/DPDK| DU
    DU <-->|F1-C/F1-U| CUCP
    DU <-->|F1-U| CUUP
    CUCP <-->|E1| CUUP
    CUCP <-->|N2 SCTP| AMF
    CUUP <-->|N3 UDP:2152| UPF
    AMF <-->|N11 SBI| SMF
    SMF <-->|N4 PFCP| UPF
    AMF <-->|N8/N12| UDM
    UPF --> INET
```

**Example — start full stack:**
```bash
# Core
tar xzf p5g-core-*.tar.gz && cd p5g-core-* && sudo ./deploy.sh install && sudo ./deploy.sh start

# gNB (hardware or sim)
tar xzf p5g-ran-gnb-*.tar.gz && cd p5g-ran-gnb-* && sudo ./deploy.sh install && sudo ./deploy.sh start

# Verify
sudo ./deploy.sh status          # gNB
sudo ./deploy.sh health          # Core
```

---

## 1. gNB Behavior

### Architecture

The gNB runs in one of three modes controlled by `MODE_IDX` in `configs/gnb/env/oai_gnb_fhi72_env.conf`:

| MODE_IDX | Profile | Description |
|----------|---------|-------------|
| 1 | `split` | Separate DU + CU-CP + CU-UP (production O-RAN) |
| 2 | `monolithic-tm` | Single `nr-softmodem` with `--phy-test` (no core) |
| 3 | `monolithic-e2e` | Single `nr-softmodem` with local RRC + AMF (SA E2E) |

### gNB Startup Flow

```mermaid
flowchart TD
    A[systemd: oai-gnb-env.service] --> B[DPDK bind VF / hugepages / SR-IOV]
    B --> C{MODE_IDX?}
    C -->|1 split| D1[oai-cucp.service]
    D1 --> D2[oai-cuup.service]
    D2 --> D3[oai-du.service]
    C -->|2/3 monolithic| E[oai-du.service with GNB_CONF]
    D3 --> F[nr-softmodem -O DU_CONF]
    E --> G[nr-softmodem -O GNB_CONF]
    F --> H[Load config → NRRCConfig → init_gNB]
    G --> H
    H --> I[create_gNB_tasks: RRC, MAC, NGAP, F1AP]
    I --> J[wait_f1_setup_response]
    J --> K[start_NR_RU — FHI 7.2 / xRAN]
    K --> L[L1 TX/RX slot loop]
    L --> M[MAC scheduler → PHY → O-RU]
```

### Key Components

| Binary | Role |
|--------|------|
| `nr_softmodem` | DU, CU-CP, or monolithic gNB |
| `nr_cuup` | CU-UP — PDCP, SDAP, N3 GTP-U (required for PDU session) |

**Slot processing (DU):** `tx_func` → MAC DL scheduler → PHY encode → eCPRI TX → `rx_func` → PRACH/PUSCH decode → MAC UL indication.

### Example — split stack start order

```bash
sudo systemctl start oai-gnb-env    # DPDK + hugepages
sudo systemctl start oai-cucp       # CU-CP: NGAP to AMF
sudo systemctl start oai-cuup       # CU-UP: N3 to UPF
sudo systemctl start oai-du         # DU: FHI 7.2 to O-RU
journalctl -u oai-du -f             # confirm "F1 Setup Response" + slot loop
```

### Key Config Parameters

| Parameter | Example | File |
|-----------|---------|------|
| `amf_ip_address` | `127.0.0.5` | `cu-cp.conf` |
| `GNB_IPV4_ADDRESS_FOR_NG_AMF` | `127.0.0.101/24` | `cu-cp.conf` |
| `dl_carrierBandwidth` | 51 PRB (20 MHz) | `du.conf` |
| `absoluteFrequencySSB` | 718752 (n79) | `du.conf` |
| `prach_ConfigurationIndex` | 159 (Format B4) | `du.conf` |
| `DU_CPU_CORE` | 16–26 | `oai_gnb_fhi72_env.conf` |
| `THREAD_POOL` | 23,24,25,26 | `oai_gnb_fhi72_env.conf` |

---

## 2. UE Attach Flow

### End-to-End Attach Sequence

```mermaid
sequenceDiagram
    participant UE
    participant DU as DU (MAC/L1)
    participant CU as CU-CP (RRC)
    participant CUUP as CU-UP
    participant AMF as AMF
    participant SMF as SMF
    participant UPF as UPF

    Note over UE,DU: Phase 1 — Random Access
    UE->>DU: Msg1 PRACH preamble
    DU->>DU: L1_nr_prach_procedures → nr_initiate_ra_proc
    DU->>UE: Msg2 RAR (TA, TC-RNTI, Msg3 grant)

    Note over UE,CU: Phase 2 — RRC Setup
    UE->>DU: Msg3 RRCSetupRequest (CCCH)
    DU->>CU: F1AP Initial UL RRC Message
    CU->>UE: RRCSetup (SRB1)
    UE->>CU: RRCSetupComplete + NAS Registration Request

    Note over CU,AMF: Phase 3 — 5GMM Registration
    CU->>AMF: NGAP Initial UE Message
    AMF->>AMF: Auth (AUSF/UDM)
    AMF->>CU: Initial Context Setup + Registration Accept
    CU->>UE: Security Mode Command → Complete

    Note over UE,UPF: Phase 4 — PDU Session
    UE->>CU: NAS PDU Session Establishment Request
    CU->>AMF: Uplink NAS Transport
    AMF->>SMF: Nsmf_PDUSession_CreateSMContext
    SMF->>UPF: PFCP Session Establishment (N4)
    AMF->>CU: PDU Session Resource Setup Request
    CU->>CUUP: E1 Bearer Context Setup
    CUUP->>UPF: N3 GTP-U tunnel
    UE->>UE: oaitun_ue1 IP assigned (10.45.0.x)
```

### Phase Detail

| Phase | Protocol | Key Source |
|-------|----------|------------|
| PRACH | L1/MAC | `nr_prach.c`, `gNB_scheduler_RA.c` |
| RRC Setup | F1AP/RRC | `rrc_gNB.c`, F1AP handlers |
| Registration | NAS/NGAP | AMF `gmm_handle_registration_request` |
| PDU Session | NAS/SMF/PFCP | `cucp_cuup_handler.c`, SMF N4 |

### Example — verify attach (simulation)

```bash
# UE log
grep -E "Registration accept|PDU Session Establishment accept" /tmp/oai-nrue-pids/nr-ue1.log

# UE gets IP
docker exec -it oai-nr-ue1 ip addr show oaitun_ue1
# Expected: inet 10.45.0.2/32 (or similar)

# AMF sees UE
curl -s http://127.0.0.5:9090/metrics | grep gmm_registered
```

### Alignment Requirements (must match across stack)

| Item | Value | Config |
|------|-------|--------|
| PLMN | 001/01 | AMF, gNB, UE UICC |
| TAC | 1 | `amf.yaml`, gNB conf |
| S-NSSAI | SST=1 | AMF, gNB `snssaiList`, UE |
| IMSI | 001010000000001 | `nrue1.uicc.conf`, WebUI |
| DNN | internet | UE UICC, SMF, subscriber DB |
| K/OPc | lab key | UE UICC = WebUI subscriber |

---

## 3. 5G Core Integration

### Open5GS NF Topology

```mermaid
flowchart LR
    subgraph SBI["Service Based Interface (HTTP/2)"]
        NRF[NRF :127.0.0.10]
        AMF[AMF :127.0.0.5]
        SMF[SMF :127.0.0.4]
        UDM[UDM :127.0.0.12]
        AUSF[AUSF :127.0.0.11]
        PCF[PCF :127.0.0.13]
        NSSF[NSSF :127.0.0.14]
    end

    GNB[OAI CU-CP] -->|N2 NGAP SCTP :38412| AMF
    GNB2[OAI CU-UP] -->|N3 GTP-U UDP :2152| UPF[UPF :127.0.0.7]
    AMF -->|N11| SMF
    SMF -->|N4 PFCP UDP :8805| UPF
    AMF -->|N8/N12| UDM
    AMF -->|N15| PCF
    AMF -->|N22| NSSF
    UPF -->|N6 ogstun| NET[Internet]
```

### Interface Summary

| Interface | Protocol | gNB Endpoint | Core Endpoint |
|-----------|----------|--------------|---------------|
| **N2** | NGAP/SCTP :38412 | CU-CP `amf_ip_address` | AMF `ngap.server` |
| **N3** | GTP-U/UDP :2152 | CU-UP `GNB_IPV4_ADDRESS_FOR_NGU` | UPF `gtpu.server` |
| **N4** | PFCP/UDP :8805 | — | SMF ↔ UPF |
| **N6** | IP routing | — | UPF `ogstun` + NAT |
| **E1** | Bearer mgmt | CU-CP ↔ CU-UP | internal |
| **F1** | UE context/DRB | DU ↔ CU-CP/CU-UP | internal |

### PDU Session Control Plane

```mermaid
flowchart TD
    A[UE NAS: PDU Session Est. Request] --> B[CU-CP RRC → NGAP]
    B --> C[AMF receives UL NAS Transport]
    C --> D[AMF → SMF: Nsmf_PDUSession_CreateSMContext]
    D --> E[SMF selects UPF + assigns UE IP]
    E --> F[SMF → UPF: PFCP Session Establishment]
    F --> G[SMF → AMF: PDU Session Created]
    G --> H[AMF → CU-CP: PDU Session Resource Setup Request]
    H --> I[CU-CP → CU-UP: E1 Bearer Context Setup]
    I --> J[CU-UP creates N3 GTP-U tunnel to UPF]
    J --> K[CU-CP → DU: F1 DRB Setup]
    K --> L[UE receives PDU Session Accept + IP]
```

### Example — core health check

```bash
scripts/open5gs/check_open5gs_health.sh
# Checks: NRF, AMF NGAP, SMF PFCP, UPF GTP-U, ogstun interface

curl http://127.0.0.5:9090/metrics    # AMF Prometheus metrics
curl http://127.0.0.4:9090/pdu-info     # SMF active PDU sessions
```

### Config Files

| NF | Path |
|----|------|
| AMF | `configs/open5gs/amf.yaml` |
| SMF | `configs/open5gs/smf.yaml` |
| UPF | `configs/open5gs/upf.yaml` |
| Network setup | `scripts/open5gs/setup_network.sh` |

---

## 4. Radio KPIs

### KPI Collection Architecture

```mermaid
flowchart TD
    subgraph L1["L1 Layer (nr-gnb.c)"]
        L1S[nrL1_stats.log — every 1s]
        L1M[DLSCH encode, PDSCH gen, PUSCH RX, PRACH RX, FH TX/RX]
    end
    subgraph MAC["MAC Layer (main.c)"]
        MACS[nrMAC_stats.log — every 1s]
        MACM[RSRP, SINR, CQI, RI, PMI, BLER, MCS, PUCCH SNR]
    end
    subgraph LOG["Application Logs"]
        DUL[du.log — systemd journal]
        NGAP[ngap_log_level = debug]
    end
    subgraph TOOLS["Lab Tools"]
        PRACH[PRACH dump → prach_report.py]
        IMSCOPE[ImScope PHY scope — optional]
    end

    L1 --> L1S
    MAC --> MACS
    L1 --> DUL
    MAC --> DUL
```

### Key Radio KPIs

| KPI | Source | Typical Use |
|-----|--------|-------------|
| RSRP / SINR | `nrMAC_stats.log` | Link quality per UE |
| CQI / RI / PMI | `nrMAC_stats.log` | DL MCS adaptation |
| BLER / MCS | `nrMAC_stats.log` | Scheduler efficiency |
| PUCCH SNR / DTX | `nrMAC_stats.log` | UL control reliability |
| PRACH detection | `nrL1_stats.log`, PRACH dump | RA success rate |
| FH latency | `nrL1_stats.log` (fronthaul TX/RX) | eCPRI timing |
| Slot timing | `print_meas_log` in L1 | Real-time budget |

### Example — monitor KPIs live

```bash
# L1 timing (refreshed every 1s)
watch -n1 'head -40 /var/log/oai-gnb/nrL1_stats.log'

# Per-UE MAC stats
watch -n1 'head -80 /var/log/oai-gnb/nrMAC_stats.log'

# Enable periodic UE stats in du.conf:
# MACRLCs = ( { stats_max_ue = 4; ... } );

# PRACH lab analysis (enable OAI_PRACH_DUMP=1 in env)
python3 sources/tools/prach/prach_report.py /tmp/prach_dump_<pid>.bin -d ./out
```

### Log Locations

| Component | Path |
|-----------|------|
| DU | `/var/log/oai-gnb/du.log`, `nrL1_stats.log`, `nrMAC_stats.log` |
| CU-CP / CU-UP | `/var/log/oai-gnb/cu.log`, `cuup.log` |
| Open5GS | `/var/log/open5gs/{amf,smf,upf}.log` |
| Simulation | `/tmp/oai-sim-pids/nr-{cu,du,ue1}.log` |

---

## 5. Latency and Throughput

### Data Path Latency Budget

```mermaid
flowchart LR
    subgraph Air["Air Interface"]
        T1[PRACH + RRC + SRB] 
        T2[DRB scheduling slots]
    end
    subgraph RAN["RAN Processing"]
        T3[L1 encode/decode ~0.5ms/slot]
        T4[MAC scheduler]
        T5[F1-U GTP-U]
    end
    subgraph FH["Fronthaul eCPRI"]
        T6[T1a/Ta4 budget]
    end
    subgraph Core["5GC"]
        T7[N3 GTP-U]
        T8[UPF forwarding]
    end

    UE --> T1 --> T2 --> T3 --> T4 --> T5 --> T6 --> T7 --> T8 --> NET[Internet]
```

### Fronthaul Timing Parameters

Configured in `fhi_72.fh_config` (gNB conf):

| Parameter | Range (μs) | Meaning |
|-----------|------------|---------|
| `T1a_cp_dl` | 240–450 | DL control-plane delivery to RU |
| `T1a_up` | 115–325 | DL user-plane delivery to RU |
| `Ta4` | 75–99 | UL reception window at DU |

### Throughput Measurement Flow

```mermaid
flowchart TD
    A[UE attached — oaitun_ue1 IP] --> B{Test type}
    B -->|Latency| C[ping -I oaitun_ue1 10.45.0.1]
    B -->|DL TCP| D[iperf3 -c server -R -t 20]
    B -->|UL TCP| E[iperf3 -c server -t 20]
    B -->|Bidirectional| F[iperf3 --bidir -t 20]
    C --> G[Report RTT ms]
    D --> H[Report DL Mbps]
    E --> I[Report UL Mbps]
```

### Example — latency and throughput tests

```bash
# Latency baseline (after attach)
ping -I oaitun_ue1 -c 20 10.45.0.1      # UPF gateway: expect <5 ms (sim), <20 ms (HW)
ping -I oaitun_ue1 -c 20 8.8.8.8        # Internet via NAT

# Throughput (Docker NR-UE sim)
docker exec -it oai-nr-ue1 iperf3 -c <server_ip> -B 10.45.0.2 -t 30 -R   # DL
docker exec -it oai-nr-ue1 iperf3 -c <server_ip> -B 10.45.0.2 -t 30      # UL

# Hardware UE (B210)
# scripts/nrue/nrue-oai/nrue_b210_oai_run_20Mhz_gnb_20Mhz.sh
iperf3 -c <server> -B $(ip -4 addr show oaitun_ue1 | grep inet | awk '{print $2}' | cut -d/ -f1) -t 30
```

### Expected Ranges (lab, 20 MHz n79)

| Metric | Simulation | Hardware (B210 + O-RU) |
|--------|------------|------------------------|
| Attach time | 2–5 s | 3–8 s |
| Ping to UPF | 1–3 ms | 5–15 ms |
| DL TCP throughput | 50–150 Mbps | 20–80 Mbps (RF limited) |
| UL TCP throughput | 10–40 Mbps | 5–30 Mbps |

*Actual values depend on RF conditions, CPU load, and fronthaul latency.*

---

## 6. QoS Behavior

### QoS Flow Through the Stack

```mermaid
flowchart TD
    A[AMF: PDU Session Setup Request] --> B[NGAP: QFI + 5QI per QoS Flow]
    B --> C[CU-CP RRC: store QoS per PDU session]
    C --> D[F1AP: DRB To Be Setup with QFI + 5QI]
    D --> E[CU-UP E1: SDAP entity + PDCP DRB]
    E --> F[N3 GTP-U with QFI in extension header]
    F --> G[DU MAC: LCID priority from 5QI table]
    G --> H[Scheduler: prioritize by 5QI]
```

### 5QI → DRB Mapping (current implementation)

| Layer | Mapping Rule |
|-------|-------------|
| PDU Session | 1 session → 1 DRB → 1 QoS flow (1 QFI) |
| SDAP | QFI → DRB ID (`qfi2drb_map`) |
| N3 GTP-U | QFI embedded in extension header |
| F1-U GTP-U | QFI not embedded (`qfi = -1`) |
| MAC | LCID priority = min priority across QoS flows on DRB |

### Supported 5QI Values

OAI RRC validates **5QI 1–9** (3GPP TS 23.501 Table 5.7.4-1). Other values cause PDU session setup failure.

| 5QI | Resource Type | Example Use |
|-----|---------------|-------------|
| 1 | GBR | Conversational voice |
| 5 | Non-GBR | IMS signaling |
| 9 | Non-GBR | Default internet (used in lab) |

### Example — default QoS in lab

```yaml
# configs/open5gs/pcf.yaml (policy template)
# Default session uses 5QI 9 (non-GBR, best effort)

# UE UICC — single PDU session, DNN internet
# configs/nrue/nrue1.uicc.conf:
#   dnn = "internet"
#   nssai_sst = 1
```

### QoS Source Files

| Layer | File |
|-------|------|
| NGAP decode | `openair3/NGAP/ngap_common.c` — `fill_qos()` |
| RRC → F1 | `openair2/RRC/NR/rrc_gNB.c` |
| CU-UP bearer | `openair2/LAYER2/nr_pdcp/cucp_cuup_handler.c` |
| SDAP | `openair2/SDAP/nr_sdap/nr_sdap_entity.c` |
| MAC scheduling | `openair2/LAYER2/NR_MAC_gNB/mac_rrc_dl_handler.c` |

---

## 7. Packet Flow

### User Plane — UE to Internet

```mermaid
flowchart LR
    subgraph UE["UE"]
        APP[Application]
        TUN[oaitun_ue1 TUN]
        PDCP_U[PDCP/RLC/MAC]
    end
    subgraph RAN["gNB"]
        DU_U[DU MAC/PHY]
        F1U[F1-U GTP-U]
        SDAP[SDAP + PDCP]
        N3[N3 GTP-U :2152]
    end
    subgraph CORE["5GC"]
        UPF_U[UPF GTP-U decap]
        OGS[ogstun 10.45.0.1/16]
        NAT[iptables MASQUERADE]
    end
    subgraph EXT["External"]
        INT[Internet]
    end

    APP --> TUN
    TUN -->|UL IP pkt| PDCP_U
    PDCP_U -->|Uu| DU_U
    DU_U --> F1U
    F1U --> SDAP
    SDAP -->|+QFI| N3
    N3 --> UPF_U
    UPF_U --> OGS
    OGS --> NAT
    NAT --> INT

    INT -->|DL| NAT
    NAT --> OGS
    OGS --> UPF_U
    UPF_U -->|GTP encap| N3
    N3 --> SDAP
    SDAP --> F1U
    F1U --> DU_U
    DU_U -->|Uu| PDCP_U
    PDCP_U --> TUN
    TUN --> APP
```

### Control Plane — Registration Packet Flow

```mermaid
flowchart TD
    A[UE NAS Registration Request] --> B[SRB1 → RRC → CU-CP]
    B --> C[NGAP Initial UE Message → AMF]
    C --> D[AMF → AUSF: Authentication]
    D --> E[AMF → UDM: Subscription data]
    E --> F[AMF → CU-CP: Initial Context Setup Request]
    F --> G[CU-CP → UE: Security Mode Command]
    G --> H[UE → CU-CP: Security Mode Complete]
    H --> I[CU-CP → UE: RRC Reconfiguration + Registration Accept]
```

### Address Plan (single-host lab)

| Entity | IP | Interface |
|--------|-----|-----------|
| AMF (N2) | 127.0.0.5 | lo / 10.10.0.5 |
| UPF (N3) | 127.0.0.7 | lo / 10.11.0.7 |
| CU-CP (N2) | 127.0.0.101 | lo |
| CU-UP (N3) | 127.0.0.115 | lo |
| UE (data) | 10.45.0.x | oaitun_ue1 |
| UPF gateway | 10.45.0.1 | ogstun |

### Example — trace packet path

```bash
# Verify UE tunnel
ip addr show oaitun_ue1

# Check UPF has session
curl -s http://127.0.0.4:9090/pdu-info

# Ping data path
ping -I oaitun_ue1 -c 4 10.45.0.1    # UE → UPF
ping -I oaitun_ue1 -c 4 8.8.8.8      # UE → Internet

# Capture N3 (lab)
sudo tcpdump -i lo port 2152 -n
```

---

### 7.1 Downlink Data Processing — Internet to UE

End-to-end downlink path for user data (e.g. `iperf3 -R` or HTTP response). Split architecture (CU-UP + DU) is shown; monolithic E2E combines CU-UP layers inside `nr-softmodem`.

```mermaid
flowchart TB
    subgraph Internet["Internet / DN"]
        SRV[Server e.g. 8.8.8.8]
    end
    subgraph Host["Host Kernel"]
        ICE[Physical NIC ice0/eno2]
        NAT[iptables MASQUERADE de-NAT]
        RT[ip_forward route to 10.45.0.0/16]
    end
    subgraph UPF["Open5GS UPF"]
        OGS[ogstun TUN read]
        PFCP[PFCP session PDR/FAR lookup]
        GTPENC[GTP-U encapsulate TEID + QFI]
    end
    subgraph CUUP["OAI CU-UP"]
        N3RX[N3 GTP-U recv :2152]
        SDAP_DL[SDAP DL strip QFI]
        PDCP_DL[PDCP decipher + reorder]
        F1TX[F1-U GTP-U send to DU]
    end
    subgraph DU["OAI DU — L2/L1"]
        F1RX[F1-U GTP-U recv]
        RLC_DL[RLC AM reassembly]
        MAC_DL[MAC scheduler + TB build]
        PHY_DL[LDPC + QAM + RE map]
        FH[txdataF_BF freq-domain IQ]
    end
    subgraph FH["O-RAN FHI 7.2"]
        XRAN[xRAN BFP compress + eCPRI]
        DPDK[DPDK VF UDP/Ethernet]
    end
    subgraph ORU["O-RU"]
        DECOMP[I/Q decompress]
        IDFT[OFDM iFFT + CP]
        RF[DAC + PA + Antenna]
    end
    subgraph UE["UE"]
        UU[Uu over-the-air]
        STACK[PHY→MAC→RLC→PDCP→SDAP]
        TUN[oaitun_ue1]
        APP[Application]
    end

    SRV --> ICE
    ICE --> NAT --> RT --> OGS
    OGS --> PFCP --> GTPENC
    GTPENC -->|N3 UDP 127.0.0.7→127.0.0.115| N3RX
    N3RX --> SDAP_DL --> PDCP_DL --> F1TX
    F1TX -->|F1-U UDP| F1RX
    F1RX --> RLC_DL --> MAC_DL --> PHY_DL --> FH
    FH --> XRAN --> DPDK -->|eCPRI VLAN 1101| DECOMP
    DECOMP --> IDFT --> RF --> UU
    UU --> STACK --> TUN --> APP
```

**Example — trigger downlink and observe:**
```bash
# After UE attach (oaitun_ue1 = 10.45.0.x)
ping -I oaitun_ue1 -c 4 8.8.8.8                    # small DL packets
iperf3 -c <server> -B 10.45.0.2 -t 10 -R           # sustained DL throughput

# Capture at each hop (lab)
sudo tcpdump -i ogstun -n host 10.45.0.2           # inner IP before GTP encap
sudo tcpdump -i lo port 2152 -n                    # N3 GTP-U
sudo tcpdump -i lo udp port 2152 and host 127.0.0.102  # F1-U to DU
```

---

### 7.2 Source Code Analysis — Downlink Packet Flow by Layer

| Step | Layer | Function | Source File |
|------|-------|----------|-------------|
| 1 | Kernel → UPF | Route de-NAT packet to `ogstun` | `scripts/open5gs/setup_network.sh` |
| 2 | UPF TUN read | `_gtpv1_tun_recv_cb()` → `ogs_tun_read()` | Open5GS `src/upf/gtp-path.c` |
| 3 | UPF session lookup | `upf_sess_find_by_ue_ip_address()` (dst 10.45.0.x) | `gtp-path.c` |
| 4 | UPF GTP encap | `ogs_pfcp_up_handle_pdr()` → send to gNB TEID | `lib/pfcp/handler.c` |
| 5 | CU-UP N3 recv | `gtpv1uReceiveHandleMessage()` → `Gtpv1uHandleGpdu()` | `openair3/ocp-gtpu/gtp_itf.cpp` |
| 6 | CU-UP SDAP DL | `sdap_data_req()` → `nr_sdap_tx_entity()` | `openair2/SDAP/nr_sdap/nr_sdap.c` |
| 7 | CU-UP PDCP DL | `nr_pdcp_data_req_drb()` → `deliver_pdu_drb_gnb()` | `openair2/LAYER2/nr_pdcp/nr_pdcp_oai_api.c` |
| 8 | CU-UP F1-U send | `gtpv1uSendDirect()` (CU instance) | `gtp_itf.cpp` |
| 9 | DU F1-U recv | `Gtpv1uHandleGpdu()` → `DURecvCb()` | `mac_rrc_dl_handler.c` |
| 10 | DU RLC DL | `nr_rlc_data_req()` enqueue SDU | `openair2/LAYER2/nr_rlc/nr_rlc_oai_api.c` |
| 11 | DU MAC schedule | `gNB_dlsch_ulsch_scheduler()` → `nr_schedule_ue_spec()` | `gNB_scheduler.c`, `gNB_scheduler_dlsch.c` |
| 12 | DU MAC TB build | `nr_mac_rlc_multi_data_req()` → transport block | `gNB_scheduler_dlsch.c:1254` |
| 13 | DU PHY encode | `nr_generate_pdsch()` → `nr_dlsch_encoding()` | `nr_dlsch.c`, `nr_dlsch_coding.c` |
| 14 | DU PHY mod/map | `do_one_dlsch()` → `nr_pdsch_symbol_processing()` | `nr_dlsch.c` |
| 15 | DU → RU buffer | `nr_feptx_prec()` copy `txdataF` → `txdataF_BF` | `nr_ru_procedures.c:145` |
| 16 | eCPRI TX | `xran_fh_tx_send_slot()` → DPDK send | `radio/fhi_72/oaioran.c` |

#### Step 1–4: Internet → UPF → N3

```mermaid
sequenceDiagram
    participant NET as Internet
    participant K as Kernel/NAT
    participant OGS as ogstun
    participant UPF as Open5GS UPF
    participant CUUP as CU-UP N3 socket

    NET->>K: IP pkt dst=host_public_ip
    K->>K: de-NAT → dst=10.45.0.2
    K->>OGS: forward to ogstun
    OGS->>UPF: _gtpv1_tun_recv_cb reads TUN fd
    UPF->>UPF: upf_sess_find_by_ue_ip_address
    UPF->>UPF: PDR src=CORE dst=ACCESS, FAR encap
    UPF->>CUUP: GTP-U G-PDU TEID + optional QFI ext hdr
```

**UPF downlink key logic** (`sources/open5gs-v2.7.6/src/upf/gtp-path.c`):
- Reads inner IP from `ogstun` (e.g. `8.8.8.8 → 10.45.0.2`)
- Matches PFCP session by UE IP
- Encapsulates with GTP-U header + PDU Session Container (QFI) if configured
- Sends UDP to CU-UP at `127.0.0.115:2152` (lab)

#### Step 5–8: CU-UP — N3 → SDAP → PDCP → F1-U

Bearer setup registers callbacks in `e1_bearer_context_setup()` (`cucp_cuup_handler.c`):

```c
// N3 tunnel: incoming GTP → PDCP (+ SDAP for QFI)
drb_gtpu_create(n3inst, ..., nr_pdcp_data_req_drb, sdap_data_req, &resp_n3);

// F1-U tunnel: incoming from DU perspective is UL; DL sends via gtpv1uSendDirect
drb_gtpu_create(f1inst, ..., cu_f1u_data_req, NULL, &resp_f1);
```

**N3 receive path** (`gtp_itf.cpp` → `Gtpv1uHandleGpdu`):
1. `recvfrom()` on N3 socket
2. Parse GTP-U header; extract **QFI** from PDU Session Container extension (TS 29.281)
3. If QFI present → `callBackSDAP` = `sdap_data_req()` with QFI
4. Else → `callBack` = `nr_pdcp_data_req_drb()`

**SDAP DL** (`nr_sdap.c` → `sdap_data_req`):
- Maps QFI → DRB via `qfi2drb_map`
- Optionally adds/strips SDAP header
- Calls `nr_pdcp_data_req_drb()` with IP packet as SDU

**PDCP DL** (`nr_pdcp_oai_api.c`):
- `process_sdu()`: add PDCP header, cipher (AES), assign SN
- `deliver_pdu_drb_gnb()` at CU-UP: `gtpv1uSendDirect(CUuniqInstance, ...)` → **F1-U GTP-U to DU**

#### Step 9–12: DU — F1-U → RLC → MAC Transport Block

**DU does not terminate IP.** At the DU, user data arrives as **PDCP PDUs inside F1-U GTP**:

```c
// mac_rrc_dl_handler.c — F1-U tunnel callback at DU
bool DURecvCb(...) {
  uint8_t *sdu = malloc16(sdu_buffer_sizeP);
  memcpy(sdu, sdu_buffer_pP, sdu_buffer_sizeP);
  nr_rlc_data_req(ctxt_pP, srb_flagP, rb_idP, muiP, sdu_buffer_sizeP, sdu);
  return true;
}
```

F1-U tunnel created in `handle_ue_context_drbs_setup()` with `DURecvCb` as GTP callback.

```mermaid
flowchart TD
    A[F1-U GTP-U PDU arrives at DU] --> B[Gtpv1uHandleGpdu decap]
    B --> C[DURecvCb — PDCP PDU bytes]
    C --> D[nr_rlc_data_req — AM RLC RX]
    D --> E[RLC SDU queued per LCID/DRB]
    E --> F[MAC slot: gNB_dlsch_ulsch_scheduler]
    F --> G[nr_mac_rlc_multi_data_req pulls RLC SDUs]
    G --> H[Build MAC TB: subheaders + SDUs + padding]
    H --> I[Store in harq->transportBlock.buf TBS bytes]
    I --> J[NFAPI DL_TTI_REQUEST PDSCH PDU to PHY]
```

**MAC scheduler** (`gNB_scheduler_dlsch.c`, initial transmission ~line 1224):
1. Compute TBS from allocated PRBs, MCS, layers (`nr_compute_tbs`)
2. `allocate_transportBlock_buffer(&harq->transportBlock, TBS)`
3. Write MAC CEs (if any) via `nr_write_ce_dlsch_pdu()`
4. For each active LCID with data: `nr_mac_rlc_multi_data_req()` copies RLC PDUs into TB
5. Add MAC sub-header (LCID, length) per SDU
6. Pass `dlsch->pdu = harq->transportBlock.buf` to PHY via `DL_req` / `TX_req`

At this point the **IP packet is embedded inside**: GTP stripped → PDCP/RLC headers stripped → raw IP bytes in MAC SDU → concatenated into one **Transport Block (TB)** bit stream.

---

### 7.3 DU Deep Dive — Bits → QAM Symbols → Frequency-Domain I/Q → eCPRI

This section traces how the MAC transport block becomes over-the-air signal in the **O-RAN FHI 7.2** deployment (frequency-domain IQ over eCPRI; O-RU performs iFFT and RF).

#### Slot Processing Trigger

```mermaid
flowchart TD
    A[L1_tx_thread: tx_func] --> B[NR_slot_indication → MAC scheduler]
    B --> C[phy_procedures_gNB_TX DL_req TX_req]
    C --> D[nr_generate_pdsch for each PDSCH]
    D --> E[nr_feptx_prec: txdataF → txdataF_BF]
    E --> F[ru_tx_func → fh_south_out]
    F --> G[xran_fh_tx_send_slot → eCPRI]
```

**Entry point** (`executables/nr-gnb.c`):
```c
// tx_func() per slot:
ifi->NR_slot_indication(&ind, &sched_response);   // MAC runs here
phy_procedures_gNB_TX(gNB, &sched_response.DL_req, &sched_response.TX_req, ...);
ru_tx_func(&syncMsgRU);                            // RU TX + fronthaul
```

#### Phase A: Channel Coding (Bits → Coded Bits)

**Function:** `nr_generate_pdsch()` → `nr_dlsch_encoding()` (`nr_dlsch_coding.c`)

| Sub-step | 3GPP Ref | Implementation |
|----------|----------|----------------|
| TB bits | 38.212 §7.2 | `dlsch->pdu` = MAC TB (`A` bits) |
| CRC-24A | 38.212 §7.2.1 | `crc24a()` append to TB → `B` bits |
| Code block segmentation | 38.212 §5.2.2 | Split into CBs, per-CB CRC-24B |
| LDPC encoding | 38.212 §5.3.2 | `nrLDPC_coding` encoder |
| Rate matching | 38.212 §5.4.2 | Bit selection, interleaving |
| Output | — | `output[]` — coded bit stream per codeword |

```c
// nr_dlsch.c:740 — top-level PDSCH generation
nr_dlsch_encoding(gNB, n_dlsch, dlsch_array, frame, slot, output, ...);
for (int i = 0; i < n_dlsch; i++)
  do_one_dlsch(output_ptr, gNB, &dlsch_array[i], slot);
```

#### Phase B: Scrambling → Modulation (Bits → Complex QAM Symbols)

**Function:** `do_one_dlsch()` (`nr_dlsch.c:552`)

```mermaid
flowchart LR
    A[Coded bits] --> B[nr_pdsch_codeword_scrambling]
    B --> C[Gold sequence XOR per 38.211 §7.3.1]
    C --> D[nr_modulation Qm]
    D --> E[Complex QAM symbols c16_t]
    E --> F[nr_layer_mapping]
    F --> G[nr_pdsch_symbol_processing per OFDM symbol]
```

```c
// Scrambling (38.211 §7.3.1.1)
nr_pdsch_codeword_scrambling(input_ptr, encoded_length, codeWord,
                             rel15->dataScramblingId, rel15->rnti, scrambled_output);

// Modulation — QPSK/16QAM/64QAM/256QAM based on MCS (Qm from scheduler)
nr_modulation(scrambled_output, encoded_length, Qm, (int16_t *)mod_symbs[codeWord]);

// Layer mapping (38.211 §7.3.1.3)
nr_layer_mapping(rel15->NrOfCodewords, encoded_length, mod_symbs,
                 rel15->nrOfLayers, layerSz2, nb_re, tx_layers);
```

`nr_modulation()` (`PHY/MODULATION/nr_modulation.c`) maps groups of `Qm` bits to constellation points (I/Q as int16 pairs in `c16_t`).

#### Phase C: Resource Mapping → Frequency-Domain RE Grid (Symbols → txdataF)

**Function:** `nr_pdsch_symbol_processing()` (`nr_dlsch.c:470`)

For each OFDM symbol in the PDSCH allocation:
1. Generate DMRS via `nr_gold_pdsch()` + `nr_modulation()` (QPSK)
2. `do_onelayer()`: map data symbols + DMRS + PTRS to resource elements
3. `do_txdataF()`: layer precoding → antenna ports → **`gNB->common_vars.txdataF[beam][ant]`**

```c
c16_t **txdataF = gNB->common_vars.txdataF[rdata->beam_nb];
uint16_t start_sc = (rel15->rbStart + rel15->BWPStart) * 12;  // 12 SC per PRB
// Per symbol: map modulated symbols to subcarrier indices in txdataF
do_txdataF(txdataF, symbol_sz, txdataF_precoding, gNB, rel15, ant, start_sc, ...);
```

**`txdataF`** = frequency-domain buffer per antenna: array of complex samples (`c16_t`) indexed by `[symbol × FFT_size + subcarrier]`. Each RE carries one QAM symbol (I+jQ).

Also in the slot: SSB, PDCCH, CSI-RS generated by `phy_procedures_gNB_TX()` and mapped to the same grid.

#### Phase D: Copy to Beamforming Buffer (txdataF → txdataF_BF)

**Function:** `nr_feptx_prec()` (`nr_ru_procedures.c:145`)

```c
// Copy gNB frequency-domain grid to RU beamforming buffer
memcpy(ru->common.txdataF_BF[tx_idx],
       gNB->common_vars.txdataF[b][i],
       fp->samples_per_slot_wCP * sizeof(int32_t));
```

`txdataF_BF[ant][symbol × fftsize + sc]` holds the **per-slot frequency-domain I/Q** ready for fronthaul.

> **Note:** For O-RAN 7.2 in this stack, `xran_fh_tx_send_slot()` reads **`txdataF_BF`** (frequency domain). The O-RU performs **iFFT/OFDM modulation** and RF. Local `nr_feptx_ofdm()` (time-domain `PHY_ofdm_mod`) is used for rfsimulator/USRP, not for eCPRI to O-RU.

#### Phase E: I/Q Sample Format

Each resource element = one complex sample:
- **Format:** `c16_t` — int16 I (real) + int16 Q (imaginary), fixed-point
- **FFT size:** `1 << nDLFftSize` (e.g. 1024 for 20 MHz numerology 1)
- **Per PRB:** 12 subcarriers × N symbols
- **Per symbol IQ size (uncompressed):** `numRB × 12 × 4` bytes (2 × int16 per RE)

Example for 51 PRB PDSCH, 1 symbol, no compression:
- `51 × 12 × 4 = 2448` bytes of I/Q per antenna per symbol

#### Phase F: xRAN Pack → eCPRI → O-RU

**Function:** `xran_fh_tx_send_slot()` (`radio/fhi_72/oaioran.c:511`)

```mermaid
flowchart TD
    A[txdataF_BF per ant/symbol] --> B{Compression?}
    B -->|NONE compMethod=0| C[htons byte-swap each I/Q sample]
    B -->|BFP compMethod=1| D[xranlib_compress_avx512 Block Floating Point]
    C --> E[Write to xRAN section buffer pData]
    D --> E
    E --> F[Fill xran_prb_map section descriptors]
    F --> G[Set iq_buffer_offset / iq_buffer_len per PRB section]
    G --> H[xRAN DPDK: Ethernet + eCPRI hdr + IQ payload]
    H --> I[O-RU MAC via DPDK VF VLAN 1101]
```

```c
// Source IQ from frequency-domain buffer
pos = &ru->txdataF_BF[ant_id][sym_idx * fftsize];

if (p_prbMapElm->compMethod == XRAN_COMPMETHOD_NONE) {
  payload_len = numRB * N_SC_PER_PRB * 4L;
  for (idx = 0; idx < (numRB * N_SC_PER_PRB) * 2; idx++)
    ((uint16_t *)dst16)[idx] = htons(((uint16_t *)pos_start)[idx]);
} else if (p_prbMapElm->compMethod == XRAN_COMPMETHOD_BLKFLOAT) {
  // BFP compression — iq_width from fhi_72 config (e.g. 9-bit)
  xranlib_compress_avx512(&bfp_com_req, &bfp_com_rsp);
}
```

**Called from** `oran_fh_if4p5_south_out()` (`radio/fhi_72/oran_isolate.c`):
```c
void oran_fh_if4p5_south_out(RU_t *ru, int frame, int slot, uint64_t timestamp) {
  xran_fh_tx_send_slot(&ru_info, frame, slot, timestamp);
}
```

**eCPRI packet structure (O-RAN 7.2):**
```
[Ethernet HDR] [eCPRI HDR: type=0x00 IQ Data] [RTC: frame/slot/symbol] [Section hdr] [IQ payload]
```

Configured in `configs/gnb/*.conf` under `fhi_72`:
- `DPDK_VF_MAC` / `DPDK_VF_VLAN=1101` — fronthaul L2
- `ru_config.iq_width = 9` — BFP compression bit width
- `fh_config.T1a_up` — DL user-plane delivery window (μs)

#### Phase G: O-RU → UE

| Step | Where | Action |
|------|-------|--------|
| 1 | O-RU eCPRI RX | Receive IQ sections per symbol/PRB |
| 2 | O-RU Low-PHY | Decompress BFP → freq-domain RE grid |
| 3 | O-RU | iFFT per OFDM symbol + add cyclic prefix |
| 4 | O-RU | DAC → RF upconvert → antenna |
| 5 | UE | FFT → demod → decode PDSCH → RLC → PDCP → SDAP → TUN |

---

### 7.4 Downlink Data Transformation Summary

```mermaid
flowchart LR
    subgraph L3["L3 — IP"]
        IP[IP packet bytes]
    end
    subgraph L2["L2 — DU/CU"]
        PDCP[PDCP PDU]
        RLC[RLC SDU]
        MAC[MAC TB bitstream]
    end
    subgraph L1["L1 — DU PHY"]
        CB[Coded bits LDPC]
        QAM[QAM symbols c16_t]
        RE[RE grid txdataF]
        IQ[txdataF_BF I/Q int16]
    end
    subgraph FH["Fronthaul"]
        BFP[BFP compressed IQ]
        ECPRI[eCPRI Ethernet]
    end
    subgraph RU["O-RU"]
        TD[Time-domain waveform]
        RF[RF signal]
    end

    IP --> PDCP --> RLC --> MAC --> CB --> QAM --> RE --> IQ --> BFP --> ECPRI --> TD --> RF
```

| Stage | Data representation | Size example (DL ping ~64 B) |
|-------|---------------------|-------------------------------|
| Internet → UPF | IP packet | 64 B |
| UPF → CU-UP (N3) | GTP-U PDU (IP + GTP hdr + QFI ext) | ~100 B |
| CU-UP → DU (F1-U) | GTP-U PDU (PDCP PDU inside) | ~80 B |
| DU RLC | RLC SDU (PDCP PDU) | ~75 B |
| DU MAC TB | MAC subhdr + RLC PDUs + CRC | TBS per scheduler (e.g. 256 B–several KB) |
| PHY LDPC output | Coded bits | Depends on MCS and PRBs |
| PHY modulation | QAM symbols (c16_t) | `nb_RE × Qm` bits |
| txdataF / txdataF_BF | Freq-domain I/Q (int16) | `PRBs × 12 × symbols × 4 B` |
| eCPRI (BFP iq_width=9) | Compressed IQ | ~`(3×9+1) × numRB` B per section |
| O-RU output | Analog RF | — |

### 7.5 Key Source Files — Downlink Quick Reference

| Topic | Path |
|-------|------|
| UPF DL from TUN | `sources/open5gs-v2.7.6/src/upf/gtp-path.c` |
| GTP-U stack | `openair3/ocp-gtpu/gtp_itf.cpp` |
| CU-UP bearer setup | `openair2/LAYER2/nr_pdcp/cucp_cuup_handler.c` |
| SDAP | `openair2/SDAP/nr_sdap/nr_sdap.c`, `nr_sdap_entity.c` |
| PDCP | `openair2/LAYER2/nr_pdcp/nr_pdcp_oai_api.c` |
| DU F1-U recv | `openair2/LAYER2/NR_MAC_gNB/mac_rrc_dl_handler.c` (`DURecvCb`) |
| MAC DL scheduler | `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_dlsch.c` |
| L1 TX thread | `executables/nr-gnb.c` (`tx_func`) |
| PDSCH coding | `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c` |
| PDSCH modulation/map | `openair1/PHY/NR_TRANSPORT/nr_dlsch.c` |
| OFDM (sim/USRP only) | `openair1/SCHED_NR/nr_ru_procedures.c` |
| FHI 7.2 eCPRI TX | `radio/fhi_72/oaioran.c`, `oran_isolate.c` |
| Full path analysis doc | `docs/ue_to_internet_data_path_analysis.md` |
| Fronthaul debug | `docs/oran_fronthaul_data_path_analysis.md` |

---

### 7.6 Bit → I/Q Transformation — Detailed Explanation

This section explains **what changes at each boundary** when user data becomes over-the-air signal in the P5G stack (band n79, 20 MHz, 51 PRB, FHI 7.2). The key insight: **bits and I/Q are different representations of the same information** — the DU stops at **frequency-domain complex samples**; the O-RU converts those to **time-domain analog RF**.

#### 7.6.1 Conceptual Model — Five Representations

```mermaid
flowchart TB
    subgraph R0["Representation 0 — User bytes"]
        B0[IP packet: uint8_t stream]
    end
    subgraph R1["Representation 1 — TB bitstream"]
        B1[MAC TB: packed bits A + CRC]
    end
    subgraph R2["Representation 2 — Coded bits"]
        B2[LDPC output: scrambled bit groups of Qm]
    end
    subgraph R3["Representation 3 — QAM symbols"]
        B3[c16_t: int16 I + int16 Q per RE]
    end
    subgraph R4["Representation 4 — RE grid"]
        B4[txdataF / txdataF_BF: 2D freq grid per antenna]
    end
    subgraph R5["Representation 5 — Fronthaul IQ"]
        B5[eCPRI payload: int16 or BFP-compressed bytes]
    end
    subgraph R6["Representation 6 — RF (O-RU)"]
        B6[Analog waveform after iFFT + DAC]
    end

    B0 -->|RLC/MAC pack| B1
    B1 -->|LDPC + rate match| B2
    B2 -->|scramble + nr_modulation| B3
    B3 -->|RE map + precoding| B4
    B4 -->|memcpy + BFP| B5
    B5 -->|O-RU iFFT| B6
```

| Stage | Unit | OAI type / buffer | 3GPP |
|-------|------|-------------------|------|
| MAC TB | **bit** | `dlsch->pdu` (`uint8_t[]`, `A = TBSize×8`) | 38.212 §7.2 |
| After CRC | **bit** | `dlsch->b[]` (`B = A + 24` or `A + 16`) | 38.212 §7.2.1 |
| LDPC output | **bit** | `output[]` / `dlsch->f[]` (`encoded_length` bits) | 38.212 §5.3.2, §5.4.2 |
| Scrambled | **bit** | `scrambled_output[]` (`uint32_t` words) | 38.211 §7.3.1.1 |
| Modulated | **complex sample** | `mod_symbs[]` (`c16_t`: `.r`, `.i`) | 38.211 §5.1 |
| Layer-mapped | **complex sample** | `tx_layers[][]` | 38.211 §7.3.1.3 |
| RE-mapped | **complex sample** | `txdataF[ant][idx]` | 38.211 §7.3.1.6 |
| Fronthaul | **network-order int16 or BFP** | `xran` section buffer | O-RAN WG4 CUS |

**Important:** From modulation onward, data is no longer a bit stream — each resource element (RE) carries one **complex number** (I + jQ). The number of bits that created that symbol is `Qm` (2=QPSK, 4=16QAM, 6=64QAM, 8=256QAM).

#### 7.6.2 Worked Example — One PDSCH Allocation (P5G Lab)

Assume scheduler grants for one UE in one slot (from `000.gnb.sa.tm.band79.20mhz.51.fhi72.1x1.tm3p1.256qam.conf` style config):

| Parameter | Value | Source |
|-----------|-------|--------|
| Bandwidth | 20 MHz, μ=1 | `frame_parms` |
| BWP / carrier PRBs | 51 | gNB conf |
| PDSCH PRBs | e.g. 48 (3 reserved for CORESET) | scheduler |
| MCS | 27 → **256QAM** (`Qm = 8`) | `rel15->qamModOrder[0]` |
| Layers | 1 | TM3.1 single layer |
| OFDM symbols | e.g. 12 data symbols (rest DMRS/guard) | DCI + RRC |
| FFT size | 1024 (`nDLFftSize = 10`) | `fhi_72` / `frame_parms` |
| TB size | e.g. `TBS = 19352` bytes → `A = 154816` bits | `nr_compute_tbs()` |

**Step 1 — TB bits (Representation 1)**

```
MAC builds harq->transportBlock.buf:
  [MAC subhdr][RLC PDU = PDCP PDU ≈ IP packet][padding to TBS]
A = TBS × 8 = 19352 × 8 = 154816 bits
After CRC-24A: B = 154840 bits → fed to LDPC
```

**Step 2 — LDPC + rate matching (Representation 2)**

```
nr_dlsch_encoding():
  Segment into C code blocks → LDPC encode → rate match
  Output: encoded_length bits (matches available RE capacity)
  
Available data REs (simplified):
  nb_RE ≈ PRBs × 12 × data_symbols − DMRS_REs − PTRS
  e.g. 48 × 12 × 10 ≈ 5760 REs (1 layer, no DMRS on every symbol)
  
Bits on air: encoded_length ≈ nb_RE × Qm
  e.g. 5760 × 8 = 46080 coded bits mapped (actual includes overhead)
```

**Step 3 — Scrambling (still bits)**

```c
// nr_dlsch.c — Gold sequence XOR, 38.211 §7.3.1.1
nr_pdsch_codeword_scrambling(input_ptr, encoded_length, codeWord,
                             dataScramblingId, rnti, scrambled_output);
```

Each bit `b̃(i) = b(i) ⊕ c(i)` where `c(i)` comes from the Gold generator seeded by `dataScramblingId` and `rnti`. Output remains packed in `uint32_t` words — still **bits**, not I/Q.

**Step 4 — Modulation: bits → `c16_t` (Representation 3)**

```c
// nr_modulation.c — table lookup: Qm bits → one complex sample
nr_modulation(scrambled_output, encoded_length, Qm=8, (int16_t *)mod_symbs);
```

`c16_t` definition (`common/platform_types.h`):

```c
typedef struct complex16 {
  int16_t r;   // In-phase  (real)
  int16_t i;   // Quadrature (imaginary)
} c16_t;
```

For **256QAM** (`Qm = 8`): every **8 scrambled bits** become **one** constellation point:

```
Bits:  b7 b6 b5 b4 b3 b2 b1 b0  (one byte)
         ↓ nr_modulation (256-entry table)
Symbol: c16_t { r = int16, i = int16 }   // fixed-point, normalized constellation
```

`nr_modulation()` reads bits from byte-packed `scrambled_output`, indexes a precomputed table (`nr_256qam_mod_table`), and writes **pairs of int16** — this is the **first appearance of I/Q** in the DL chain.

Example (illustrative values):

| 8 bits (hex) | I (`r`) | Q (`i`) | Meaning |
|--------------|---------|---------|---------|
| `0x3A` | +7231 | −2410 | one 256QAM point |
| `0xF1` | −1204 | +9102 | next symbol |

**Step 5 — Layer mapping → RE mapping (Representation 4)**

```c
nr_layer_mapping(..., mod_symbs, nrOfLayers, tx_layers);
// Per OFDM symbol:
do_onelayer(...);   // place data + DMRS + PTRS on RE indices
do_txdataF(...);    // precoding → gNB->common_vars.txdataF[beam][ant]
```

RE index in the frequency grid:

```
subcarrier_index = (rbStart + BWPStart) × 12 + sc_within_prb
buffer_index     = symbol_index × FFT_size + subcarrier_index
sample           = txdataF[ant][buffer_index]   // c16_t
```

For 51-PRB carrier, FFT 1024, symbol 3, PRB 10, SC 5:

```
subcarrier = 10 × 12 + 5 = 125
index      = 3 × 1024 + 125 = 3197
→ txdataF[0][3197] = { r, i }   // antenna 0
```

DMRS and PTRS REs get their own `c16_t` values (Gold + QPSK). Empty REs stay zero.

**Step 6 — Copy to RU buffer (`txdataF` → `txdataF_BF`)**

```c
// nr_ru_procedures.c — nr_feptx_prec()
memcpy(ru->common.txdataF_BF[tx_idx],
       gNB->common_vars.txdataF[b][i],
       fp->samples_per_slot_wCP * sizeof(int32_t));
```

Each `c16_t` is 4 bytes (`2 × int16`). The full slot grid per antenna:

```
samples_per_slot ≈ 14 symbols × 1024 FFT = 14336 complex samples
raw size         ≈ 14336 × 4 = 57344 bytes / antenna / slot (all REs)
```

Only allocated PRB sections are sent on eCPRI; unallocated RBs are omitted per `xran_prb_map`.

**Step 7 — Fronthaul pack (Representation 5)**

```c
// oaioran.c:625 — pointer into freq-domain buffer for this symbol
pos = &ru->txdataF_BF[ant_id][sym_idx * fftsize];
pos_start = pos + (startRB + sectionRB) * 12;   // 12 SC per PRB
```

**Uncompressed** (`compMethod = NONE`, 16-bit I/Q):

```
Per PRB per symbol: 12 subcarriers × 4 bytes = 48 bytes
51 PRB section:     51 × 48 = 2448 bytes / ant / symbol
Wire format:        htons() byte-swap each uint16 (network order)
```

**BFP compressed** (`compMethod = BLKFLOAT`, `iq_width = 9` in P5G conf):

```
payload_len = (3 × iq_width + 1) × numRB
            = (3 × 9 + 1) × 51 = 28 × 51 = 1428 bytes / ant / symbol
```

BFP (O-RAN block floating point): each PRB block shares one exponent; each I/Q component uses 9 bits instead of 16 — **lossy compression** of the same `c16_t` values, not a return to bits.

```mermaid
flowchart LR
    subgraph DU["DU — still digital complex"]
        A[c16_t per RE] --> B[txdataF_BF]
        B --> C{BFP iq_width=9?}
        C -->|yes| D[9-bit I + 9-bit Q + exponent / PRB]
        C -->|no| E[16-bit I + 16-bit Q network order]
    end
    subgraph Wire["eCPRI Ethernet"]
        D --> F[Section IQ payload]
        E --> F
    end
    subgraph RU["O-RU"]
        F --> G[Decompress → c16_t grid]
        G --> H[iFFT 1024-pt]
        H --> I[Add CP → time samples]
        I --> J[DAC → RF n79]
    end
```

**Step 8 — O-RU (Representation 6 — not in OAI DU)**

The DU **never** runs `PHY_ofdm_mod()` for FHI 7.2. That path exists only for rfsimulator/USRP:

```c
// nr_ru_procedures.c — nr_feptx_ofdm() [sim/USRP only]
PHY_ofdm_mod(&ru->common.txdataF_BF[aa][slot_offsetF], ...);
// → time-domain txdata[ant] samples
```

On O-RAN 7.2, the O-RU receives **frequency-domain I/Q** and performs:

1. BFP decompress → restore `c16_t`-like samples per RE  
2. Place into 1024-point FFT grid (with nulls in guard bands)  
3. **iFFT** per OFDM symbol → time-domain chip sequence  
4. Append cyclic prefix, window, upconvert to n79 (~4.7 GHz), DAC  

The UE reverses: FFT → channel equalize → demap 256QAM → descramble → LDPC decode → MAC → IP.

#### 7.6.3 Bit / Symbol / RE / Byte Accounting

| Quantity | Formula | Example (48 PRB, 12 sym, Qm=8) |
|----------|---------|--------------------------------|
| REs per layer | `PRB × 12 × symbols − DMRS − PTRS` | ≈ 5760 |
| Coded bits | `nb_RE × Qm` | ≈ 46080 |
| `c16_t` symbols | one per data RE | ≈ 5760 |
| Bytes in `mod_symbs` | `nb_RE × 4` | ≈ 23 KB |
| Bytes in one PRB (1 sym, raw IQ) | `12 × 4 = 48` | 48 B |
| eCPRI BFP (51 PRB, 1 sym) | `(3×9+1) × 51` | 1428 B |

Relationship:

```
TB bits (A)  →  LDPC  →  E coded bits  →  ⌈E/Qm⌉ QAM symbols  →  ⌈E/Qm⌉ REs
                     rate matching ensures E ≤ nb_RE × Qm
```

#### 7.6.4 Where Each Function Touches I/Q vs Bits

| Function | Input | Output | Domain |
|----------|-------|--------|--------|
| `nr_mac_rlc_multi_data_req` | RLC SDUs (bytes) | MAC TB (bytes) | L2 |
| `nr_dlsch_encoding` | TB bits | coded bits | L1 — **bits** |
| `nr_pdsch_codeword_scrambling` | coded bits | scrambled bits | L1 — **bits** |
| `nr_modulation` | scrambled bits | `c16_t[]` | L1 — **first I/Q** |
| `nr_layer_mapping` | `c16_t` codewords | `c16_t` layers | L1 — I/Q |
| `do_onelayer` / `do_txdataF` | `c16_t` layers | `txdataF` grid | L1 — I/Q |
| `nr_feptx_prec` | `txdataF` | `txdataF_BF` | L1 — I/Q (copy) |
| `xran_fh_tx_send_slot` | `txdataF_BF` | eCPRI bytes | FH — I/Q (compressed) |
| `PHY_ofdm_mod` | `txdataF_BF` | `txdata` time | L1 — **sim/USRP only** |

#### 7.6.5 Uplink — I/Q → Bits (Reverse Path, Brief)

UL is the inverse at the DU after O-RU FFT:

```mermaid
flowchart LR
    A[UE RF] --> B[O-RU FFT → eCPRI UL IQ]
    B --> C[xran_fh_rx_read_slot → rxdataF]
    C --> D[nr_ulsch_procedures: demap + demod]
    D --> E[LLRs / soft bits]
    E --> F[LDPC decode → TB bits]
    F --> G[MAC → RLC → PDCP → GTP-U]
```

| UL stage | Representation | OAI |
|----------|----------------|-----|
| eCPRI RX | BFP or int16 I/Q | `oaioran.c` RX path |
| FFT at RU | freq-domain `c16_t` | O-RU |
| DU UL PHY | `rxdataF` → equalize → QAM demap | `nr_ulsch.c` |
| After demod | **soft bits / LLRs** | LDPC decoder input |
| After decode | **TB bytes** | `nr_rx_pusch()` → MAC |

PRACH uses `iq_width_prach = 16` (uncompressed) in P5G conf to avoid detection issues — same `c16_t` semantics, different section type on eCPRI.

#### 7.6.6 Deployment Fork — Same Bits, Different Last Mile

| Mode | Last L1 step in OAI | Who does iFFT |
|------|---------------------|---------------|
| **O-RAN FHI 7.2** (P5G prod) | `xran_fh_tx_send_slot(txdataF_BF)` | O-RU |
| **rfsimulator** | `PHY_ofdm_mod(txdataF_BF → txdata)` | OAI DU |
| **USRP/B210** | `PHY_ofdm_mod` + `trx_write` | OAI DU + RF IC |

In all modes, the **bit → `c16_t` → RE grid** stages (`nr_dlsch_encoding` through `do_txdataF`) are identical. Only the final delivery format differs: Ethernet IQ sections vs local time-domain buffer.

---

## 8. Alarms and Troubleshooting

### 8.0 Case Study — Session 1: Low E2E iperf3 Throughput

**Observed (first end-to-end session):**

| Direction | Path | Measured | Expected (lab target) |
|-----------|------|----------|---------------------|
| **Uplink** | OAI-UE → UPF (`10.45.0.1`) | **~1.2 Mbps** | 15–40 Mbps (sim) / 15+ Mbps (HW, OAI CI UL target) |
| **Downlink** | UPF → OAI-UE | **~10 Mbps** | 50–150 Mbps (sim) / 140 Mbps (HW CI DL target) |

Both results indicate the RAN or test setup is the bottleneck — not the 5GC (UPF/NAT can do line-rate on loopback for these rates).

```mermaid
flowchart TD
    A[Low iperf3 result] --> B{Which direction worse?}
    B -->|UL << DL| C[Check TDD UL slots + UE CPU + PUSCH MCS]
    B -->|Both low| D[Check rfsimulator / BW / L1 Late]
    B -->|DL only low| E[Check PDSCH MCS BLER PRB grant]
    C --> F[nrMAC_stats.log]
    D --> G[journalctl L1 RX Late]
    E --> F
    F --> H{MCS low or BLER high?}
    H -->|Yes| I[RF gain BW match SINR]
    H -->|No| J[CPU pinning logs Docker cgroup]
    G -->|Late messages| K[Reduce PRB disable stats CPU isolate]
    J --> L[Re-run iperf with correct flags]
```

#### Step 0 — Confirm measurement is valid

Use these commands so the test measures the 5G data path, not the wrong interface:

```bash
# UE IP (after attach)
UE_IP=$(docker exec oai-nr-ue1 ip -4 -o addr show oaitun_ue1 | awk '{print $4}' | cut -d/ -f1)
echo "UE IP: $UE_IP"

# On UPF host — start server bound to data subnet
iperf3 -s -B 10.45.0.1 &

# UL: UE → UPF (upload to server)
docker exec oai-nr-ue1 iperf3 -c 10.45.0.1 -B $UE_IP -t 30 -i 1

# DL: UPF → UE (reverse)
docker exec oai-nr-ue1 iperf3 -c 10.45.0.1 -B $UE_IP -t 30 -i 1 -R

# Better for TCP: parallel streams + longer run
docker exec oai-nr-ue1 iperf3 -c 10.45.0.1 -B $UE_IP -t 60 -P 4 -w 512K
docker exec oai-nr-ue1 iperf3 -c 10.45.0.1 -B $UE_IP -t 60 -P 4 -w 512K -R
```

**Common measurement mistakes that fake low throughput:**

| Mistake | Symptom | Fix |
|---------|---------|-----|
| iperf without `-B oaitun_ue1` IP | Traffic bypasses PDU session | Bind to `10.45.0.x` |
| Testing before PDU session up | No `oaitun_ue1` | Wait for `PDU Session Establishment accept` |
| Server on wrong interface | Packets routed outside GTP | Server on `10.45.0.1` or UE subnet |
| Single-thread TCP on high-BDP path | Artificial cap ~few Mbps | Use `-P 4` and `-w 512K` |
| Short `-t 5` during MCS ramp-up | Under-reports steady state | Use `-t 30` minimum |

#### Step 1 — Isolate the bottleneck (segment tests)

Run in order; stop when a segment fails.

| # | Test | Command | If slow → bottleneck is |
|---|------|---------|-------------------------|
| 1 | UPF loopback (no RAN) | `iperf3 -c 127.0.0.1` on host | Host/kernel (rare) |
| 2 | ogstun ↔ host | `iperf3 -s -B 10.45.0.1` + client on host | UPF TUN / PFCP |
| 3 | Ping RTT | `ping -I oaitun_ue1 10.45.0.1 -c 20` | >50 ms in sim → CPU/scheduling |
| 4 | MAC KPIs during iperf | `watch -n1 head -80 /var/log/oai-gnb/nrMAC_stats.log` | MCS, BLER, RSRP |
| 5 | L1 timing | `grep -i late /var/log/oai-gnb/du.log` | CPU overload |
| 6 | GTP capture | `tcpdump -i lo port 2152 -n` | N3/F1 retransmits, tiny GTP payloads |

---

### 8.0.1 Bottleneck Causes — Ranked by Likelihood (Session 1)

| Priority | Cause | Why it limits throughput | UL impact | DL impact | How to verify | Fix |
|----------|-------|--------------------------|-----------|-----------|---------------|-----|
| **P1** | **rfsimulator TCP IQ pipe** (sim only) | All Uu IQ serialized over one TCP socket; kernel copy + no DPDK | High | High | Sim stack; `simulator.c` fullwrite/recv | Expected in sim; use **`-r 51`** not 273; single UE; or move to **O-RU + FHI 7.2** for real throughput |
| **P2** | **CPU overload / L1 Late** | LDPC/FFT cannot finish in slot budget | High (UE encodes UL) | High | `[PHY] L1 RX: Late!` in DU/UE logs | Reduce PRB (`-r 51` or 24); `--disable-stats`; lower `log_config` to `warn`; **CPU governor performance**; pin cores; sim: increase Docker `--cpus` |
| **P3** | **Docker UE CPU cgroup `1.5` CPUs** | UE PHY+RLC starved in container | **Very high** | Medium | `docker inspect oai-nr-ue1` → NanoCpus | Raise to `--cpus="4.0"` or run UE natively (`nr_uesoftmodem` on host) |
| **P4** | **Bandwidth / PRB mismatch** (gNB vs UE) | Wrong FFT size → poor sync, low MCS, wasted RBs | High | High | Compare `dl_carrierBandwidth` in gNB conf vs UE `-r` | Align: **51 PRB = 20 MHz**, **24 PRB = 10 MHz** on **both** sides |
| **P5** | **TDD slot pattern UL-heavy deficit** | Few UL slots per frame | **Very high** | Lower | `nrofUplinkSlots` in gNB conf | Sim default: 7 DL + 2 UL + 1 special. UL cap is structural; expect UL < DL. For UL testing use more UL slots (lab only) or FDD profile |
| **P6** | **Low MCS / high BLER** | Scheduler picks low MCS; HARQ retries | Both | Both | `nrMAC_stats.log`: MCS, BLER, RSRP | Fix RF: `max_rxgain`, `ue-rxgain`, `ue-txgain`; sim: match `-C`, `--ssb`; check `pusch_TargetSNRx10` |
| **P7** | **Excessive logging / stats threads** | `LOG_I` + `nrMAC_stats` every 1s competes with L1 | Medium | Medium | High disk I/O on `du.log` | `log_config.* = "warn"`; `stats_max_ue = 0`; `--disable-stats` on DU |
| **P8** | **100 MHz sim config (`-r 273`)** | 5× IQ samples vs 20 MHz | High | High | `configs/gnb/sim/du.conf` has 273 PRB | Change DU to **51 PRB** and UE to **`-r 51`** |
| **P9** | **F1-U + N3 double GTP encapsulation** (split CU) | Extra copy + UDP on loopback | Low–medium | Low–medium | `tcpdump port 2152` shows small packets | Normal for split; use monolithic for bench; ensure CU-UP on same NUMA |
| **P10** | **RLC AM window / poll timer** | RTT × window limits in-flight data | Medium | Medium | Steady TCP but flat Mbps below RF cap | OAI RLC defaults usually OK; check long RTT + single stream |
| **P11** | **Open5GS MTU / fragmentation** | Large frames split on GTP | Low | Low | `smf.yaml` / `upf.yaml` `mtu` | Set `mtu: 1400` or enable jumbo on loopback consistently |
| **P12** | **No CPU isolation (HW gNB)** | OS jitter on L1 threads | Medium | Medium | `ps -T` shows threads migrating | `isolcpus`, `numactl`, `chrt -f 99` per `oai_gnb_fhi72_env.conf` |
| **P13** | **Fronthaul latency / T1a** (HW only) | DU drops slots if IQ late to O-RU | Low | **High** | FH KPI in `nrL1_stats.log` | Tune `fh_config.T1a_up`; PTP lock; `docs/timing_checklist.md` |
| **P14** | **Mixed slot / CSI-RS overhead** | Fewer PDSCH REs per slot | Low | Medium | Scheduler logs PDSCH RB < carrier BW | TM/E2E conf overlap; use dedicated throughput profile |

---

### 8.0.2 Recommended Fix Guide (apply in order)

#### Phase A — Quick wins (no config rebuild)

```bash
# 1. Performance governor
sudo cpupower frequency-set -g performance

# 2. Reduce logging during test (restart DU after editing conf)
# log_config: global_log_level = "warn"; nr_mac_log_level = "warn"; stats_max_ue = 0

# 3. Disable stats thread on DU
# Add to DU_EXTRA_ARGS in env or systemd: --disable-stats

# 4. Re-run iperf with parallel TCP
docker exec oai-nr-ue1 iperf3 -c 10.45.0.1 -B 10.45.0.2 -t 60 -P 4 -w 512K
docker exec oai-nr-ue1 iperf3 -c 10.45.0.1 -B 10.45.0.2 -t 60 -P 4 -w 512K -R

# 5. Watch KPIs during test
watch -n1 'grep -E "MCS|BLER|RB|SNR" /var/log/oai-gnb/nrMAC_stats.log | tail -20'
```

#### Phase B — Align bandwidth (10 MHz vs 20 MHz)

| Profile | gNB `dl_carrierBandwidth` | UE `-r` | Center `-C` (band n79) |
|---------|---------------------------|---------|-------------------------|
| **10 MHz** | 24 | 24 | 4770000000 (see `001.gnb.sa.e2e.band79.10mhz.24.*`) |
| **20 MHz** | 51 | 51 | 4770000000 (see `000.gnb.sa.e2e.band79.20mhz.51.*`) |

```bash
# DU log prints exact UE command after start — use those values:
grep "Command line parameters for OAI UE" /var/log/oai-gnb/du.log
# Example: -C 4770000000 -r 51 --numerology 1 --ssb 178
```

**Mismatch example (causes low MCS):** gNB at 51 PRB, UE at `-r 24`, or sim DU at 273 PRB with UE at 51.

#### Phase C — Simulation-specific

```bash
# 1. Reduce sim DU from 100 MHz to 20 MHz
# Edit configs/gnb/sim/du.conf: dl_carrierBandwidth = 51; ul_carrierBandwidth = 51
# Redeploy and restart stack

# 2. Increase UE container CPU (deploy script default --cpus=1.5 is tight)
docker update --cpus=4 oai-nr-ue1
docker restart oai-nr-ue1

# 3. Single UE only for baseline (NUM_UES=1)

# 4. Check for L1 Late
grep -E "Late|late" /tmp/oai-sim-pids/nr-du.log /tmp/oai-sim-pids/nr-ue1.log
```

#### Phase D — Hardware (O-RU + FHI 7.2) for production throughput

| Item | Action |
|------|--------|
| CPU pinning | `scripts/gnb/env/oai_gnb_env.sh install` — hugepages, SR-IOV, core map |
| Thread pool | `THREAD_POOL=23,24,25,26` in `oai_gnb_fhi72_env.conf` |
| PTP | `journalctl -u ptp-master` — offset < 100 ns |
| Fronthaul | `docs/oran_fronthaul_data_path_analysis.md` §5.6 acceptance gate |
| AVX2 build | `gnb_manager.sh` already uses `-mavx2` |

#### Phase E — Interpret MAC KPIs during iperf

Example healthy vs unhealthy (`nrMAC_stats.log`):

| KPI | Healthy (20 MHz sim) | Unhealthy (Session 1 likely) |
|-----|----------------------|--------------------------------|
| DL MCS | 15–28 (64QAM–256QAM) | < 10 (QPSK/16QAM) |
| DL BLER | < 10% | > 20% |
| UL MCS | 10–20 | < 5 |
| PUSCH SNR | > 15 dB | < 5 dB |
| PRBs scheduled | Near carrier BW | Few PRBs |

If MCS is low despite good SNR in sim → check BW/SSB alignment. If SNR is low → gain / rfsim connection.

#### Phase F — When to accept sim limits

For **rfsimulator + Docker + software LDPC**, **10 Mbps DL / 1–5 Mbps UL** can occur on a busy host without a bug. Session 1 numbers (**1.2 UL / 10 DL**) are consistent with:

1. TDD giving UL ~20–25% of air time  
2. rfsimulator TCP serialization  
3. Docker CPU cap on UE  
4. Possible 100 MHz DU config with CPU struggle  

**Target after Phase A–C on same hardware:** UL **5–15 Mbps**, DL **30–80 Mbps** (sim, 20 MHz, single UE).  
**Target on O-RU hardware:** DL **80–140 Mbps**, UL **15–40 Mbps** (per OAI CI with USRP).

---

### 8.0.4 Throughput Bottleneck — Step-by-Step Debug Walkthrough

Use this when iperf3 is low (e.g. UL ~1 Mbps, DL ~10 Mbps). Work **top-down**: prove the test is valid → exclude core → find RAN layer → fix.

```mermaid
flowchart TD
    S0[Step 0: Valid iperf + attach] --> S1{Step 1: Core fast?}
    S1 -->|No| FIX_CORE[UPF ogstun NAT]
    S1 -->|Yes| S2{Step 2: L1 Late?}
    S2 -->|Yes| FIX_CPU[PRB / logs / CPU / Docker cpus]
    S2 -->|No| S3{Step 3: MCS low or BLER high?}
    S3 -->|Yes| FIX_RF[Gain BW SSB align]
    S3 -->|No| S4{Step 4: PRBs << carrier BW?}
    S4 -->|Yes| FIX_SCHED[RLC queue TDD slots]
    S4 -->|No| S5{Step 5: Sim or HW?}
    S5 -->|Sim| FIX_SIM[rfsim TCP / 273→51 PRB]
    S5 -->|HW B210| FIX_HW[txgain PTP FH T1a]
```

---

#### STEP 0 — Baseline (5 min) — do not skip

**Goal:** Confirm attach and iperf measures the 5G tunnel.

```bash
# --- Pick your UE type ---
# Docker sim UE:
UE_IP=$(docker exec oai-nr-ue1 ip -4 -o addr show oaitun_ue1 2>/dev/null | awk '{print $4}' | cut -d/ -f1)
IPERF="docker exec oai-nr-ue1 iperf3"
DU_LOG=/var/log/oai-gnb/du.log
MAC_LOG=/var/log/oai-gnb/nrMAC_stats.log

# B210 native UE (on UE host):
# UE_IP=$(ip -4 -o addr show oaitun_ue1 | awk '{print $4}' | cut -d/ -f1)
# IPERF=iperf3
# DU_LOG=/var/log/oai-gnb/du.log   # on gNB host
# MAC_LOG=/var/log/oai-gnb/nrMAC_stats.log

test -n "$UE_IP" || { echo "FAIL: no oaitun_ue1 — fix attach first"; exit 1; }
echo "UE IP: $UE_IP"

# Attach proof
grep -q "PDU Session Establishment accept" /tmp/oai-nrue-pids/nr-ue1.log 2>/dev/null || \
grep -q "PDU Session Establishment accept" scripts/nrue/nrue-oai/logs/ue_*.log 2>/dev/null || \
echo "WARN: check UE log for PDU accept"

# Ping baseline (note RTT)
$IPERF 2>/dev/null; ping -I oaitun_ue1 10.45.0.1 -c 10 2>/dev/null || \
  docker exec oai-nr-ue1 ping -I oaitun_ue1 10.45.0.1 -c 10

# Kill old iperf servers
sudo pkill iperf3 2>/dev/null || true
iperf3 -s -B 10.45.0.1 -D
sleep 1

# Measure (save numbers for comparison)
echo "=== UL test ==="
$IPERF -c 10.45.0.1 -B $UE_IP -t 30 -P 4 -w 512K -i 5
echo "=== DL test ==="
$IPERF -c 10.45.0.1 -B $UE_IP -t 30 -P 4 -w 512K -R -i 5
```

**Record:** UL_Mbps, DL_Mbps, ping_avg_ms. If ping > 50 ms (sim) or > 20 ms (B210 OTA), suspect CPU/scheduling before RF.

---

#### STEP 1 — Is the core the bottleneck? (2 min)

**Goal:** Prove UPF is not limiting you.

```bash
# Host-only (no RAN) — should be >> 100 Mbps
iperf3 -s -D && iperf3 -c 127.0.0.1 -t 5

# ogstun path (optional): create temp veth or use existing session
scripts/open5gs/check_data_path.sh
curl -s http://127.0.0.4:9090/pdu-info   # active PDU while UE attached
```

| Result | Meaning | Next |
|--------|---------|------|
| Loopback >> 100 Mbps | Core/host OK | Go to STEP 2 |
| Loopback slow | Host load / NIC issue | `top`, reduce load |
| `check_data_path` fails | ogstun / NAT | `scripts/open5gs/setup_network.sh` |

---

#### STEP 2 — CPU / real-time (5 min)

**Goal:** Find L1 missing slot deadlines (most common hidden cap).

```bash
# Governor
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor | sort -u

# L1 Late on gNB
grep -iE "L1 RX: Late|Late!" "$DU_LOG" /tmp/oai-sim-pids/nr-du.log 2>/dev/null | tail -30

# Docker UE CPU cap (sim only)
docker inspect oai-nr-ue1 --format '{{.HostConfig.NanoCpus}}' 2>/dev/null
# 1500000000 = 1.5 CPUs → raise: docker update --cpus=4 oai-nr-ue1

# L1 timing file (fronthaul + PHY ms)
tail -30 /var/log/oai-gnb/nrL1_stats.log 2>/dev/null
```

| Finding | Fix |
|---------|-----|
| `L1 RX: Late` present | `sudo cpupower frequency-set -g performance`; reduce PRB to 51 or 24; add `--disable-stats` to DU; lower logs to `warn` |
| Docker NanoCpus = 1.5e9 | `docker update --cpus=4 oai-nr-ue1 && docker restart oai-nr-ue1` |
| `nrL1_stats` PHY ms very high | Same as Late; check `top` on DU host during iperf |

**Quick test after fix:** Re-run STEP 0 iperf; expect meaningful jump if Late was the issue.

---

#### STEP 3 — Air interface / MCS (10 min) — run iperf while watching KPIs

**Goal:** See if scheduler is using low MCS or high BLER.

Open **two terminals:**

```bash
# Terminal A — run iperf DL
$IPERF -c 10.45.0.1 -B $UE_IP -t 60 -P 4 -w 512K -R

# Terminal B — watch MAC stats (gNB host)
watch -n1 'tail -40 /var/log/oai-gnb/nrMAC_stats.log'
```

**Read the log while iperf runs:**

| Field | Good (20 MHz) | Bad → action |
|-------|---------------|--------------|
| DL MCS | 15–28 | < 10 → STEP 3a alignment / gain |
| DL BLER | < 10% | > 20% → gain, interference, FH timing |
| UL MCS | 10–20 | < 5 → raise `--ue-txgain` (B210) |
| PUSCH SNR | > 15 dB | < 5 dB → `--ue-rxgain` / `max_rxgain` |
| PRBs used | ~40–51 (20 MHz) | << 20 → scheduling / RLC empty |

**STEP 3a — BW / SSB alignment**

```bash
# gNB says what UE must use:
grep "Command line parameters for OAI UE" "$DU_LOG"

# gNB configured PRB:
grep -E "dl_carrierBandwidth|absoluteFrequencySSB|dl_absoluteFrequencyPointA" \
  /etc/oai-gnb/conf/*.conf 2>/dev/null | head -5

# B210 UE command line must match -C -r --ssb --numerology
```

| gNB PRB | UE `-r` | MHz |
|---------|---------|-----|
| 51 | 51 | 20 |
| 24 | 24 | 10 |

**STEP 3b — B210 gain (hardware UE only)**

```bash
# In nrue_b210_oai_run_*.sh or CLI:
UE_RXGAIN=75 UE_TXGAIN=10 ./nrue_b210_oai_run_20Mhz_gnb_20Mhz.sh
# Effective RX ≈ UE_RXGAIN - 47 dB
```

Re-run STEP 0 after changes.

---

#### STEP 4 — TDD / scheduling / RLC (5 min)

**Goal:** Explain UL much lower than DL (e.g. 1.2 vs 10 Mbps).

```bash
# TDD pattern in gNB conf
grep -E "nrofDownlinkSlots|nrofUplinkSlots|dl_UL_TransmissionPeriodicity" \
  /etc/oai-gnb/conf/*.conf | head -6
```

Example sim DU: **7 DL + 2 UL slots** → UL air-time ~20–25% of DL → UL Mbps often **4–5× lower** than DL even when healthy.

```bash
# During UL iperf — any data waiting in RLC?
# (Enable mac debug briefly if needed: nr_mac_log_level = debug, restart DU)
grep -iE "rlc|buffer|LCID" "$DU_LOG" | tail -20
```

| Symptom | Cause | Fix |
|---------|-------|-----|
| UL << DL, MCS OK | TDD slot ratio | Expected; compare to slot config |
| PRBs low, MCS OK | Not enough RLC data / TCP window | `iperf -P 4 -w 512K`; longer `-t 60` |
| DL flat ~10 Mbps sim | rfsimulator TCP | Reduce to 51 PRB; single UE; or use B210/O-RU |

---

#### STEP 5 — GTP path (optional, 5 min)

**Goal:** Confirm user plane is flowing N3/F1 with reasonable packet sizes.

```bash
# During iperf DL (gNB or core host)
sudo tcpdump -i lo port 2152 -n -c 50 2>/dev/null | head -20
# Expect UDP 127.0.0.x:2152, payload length often 1000+ bytes for TCP bulk
```

| Observation | Meaning |
|-------------|---------|
| No port 2152 traffic | CU-UP down or wrong bind — `systemctl status oai-cuup` |
| Many tiny GTP payloads | Control/small packets only — iperf may not be on oaitun |
| Steady large GTP | GTP OK — bottleneck is RAN or TCP params |

---

#### STEP 6 — Decision table (what to fix first)

| Your symptom | Most likely cause | First fix to try |
|--------------|-------------------|------------------|
| UL 1 Mbps, DL 10 Mbps, sim | Docker 1.5 CPU + TDD + rfsim | `docker update --cpus=4`, 51 PRB, `-P 4` iperf |
| Both directions low, `L1 Late` | CPU overload | `--disable-stats`, `warn` logs, 51 PRB not 273 |
| Low MCS, high BLER | RF / misaligned BW | Match `-r`/`--ssb`/`-C`; tune gain |
| DL OK, UL near zero | `ue-txgain` too low (B210) | `UE_TXGAIN=10..30` |
| DL OK on sim, need real Mbps | rfsimulator limit | B210 or O-RU + FHI 7.2 |
| DL OK, drops under load (HW) | Fronthaul / PTP | `docs/timing_checklist.md`, `T1a_up` |

---

#### STEP 7 — Minimal “throughput test profile”

Apply before benchmarking; restart stack:

```ini
# gNB conf — log_config
global_log_level = "warn";
nr_mac_log_level = "warn";
nr_phy_log_level = "warn";

# MACRLCs
stats_max_ue = 0;
```

```bash
# DU extra arg (env or systemd)
DU_EXTRA_ARGS="--disable-stats"

# System
sudo cpupower frequency-set -g performance
```

**Expected after full debug (20 MHz, single UE):**

| Setup | UL | DL |
|-------|-----|-----|
| Sim + Docker (tuned) | 5–15 Mbps | 30–80 Mbps |
| B210 OTA + O-RU | 15–40 Mbps | 50–100+ Mbps |

---

### 8.0.3 Session 1 Checklist (copy-paste)

```bash
# Pre-flight
sudo ./deploy.sh status
scripts/open5gs/check_data_path.sh
docker exec oai-nr-ue1 ip addr show oaitun_ue1
grep "Command line parameters for OAI UE" /var/log/oai-gnb/du.log

# Baseline ping
docker exec oai-nr-ue1 ping -I oaitun_ue1 10.45.0.1 -c 20

# Throughput (correct binding + parallel)
UE_IP=$(docker exec oai-nr-ue1 ip -4 -o addr show oaitun_ue1 | awk '{print $4}' | cut -d/ -f1)
iperf3 -s -B 10.45.0.1 &
docker exec oai-nr-ue1 iperf3 -c 10.45.0.1 -B $UE_IP -t 60 -P 4 -w 512K      # UL
docker exec oai-nr-ue1 iperf3 -c 10.45.0.1 -B $UE_IP -t 60 -P 4 -w 512K -R  # DL

# KPI capture
cp /var/log/oai-gnb/nrMAC_stats.log /tmp/session1_mac_stats.log
grep -i late /var/log/oai-gnb/du.log | tail -20
```

---

### Troubleshooting Decision Flow

```mermaid
flowchart TD
    A[Symptom observed] --> B{Attach fails?}
    B -->|Yes| C{NGAP up?}
    C -->|No| C1[Check amf_ip_address vs amf.yaml]
    C -->|Yes| D{Registration OK?}
    D -->|No| D1[Check PLMN/TAC/IMSI/K in UICC vs WebUI]
    D -->|Yes| E{PDU session?}
    E -->|No| E1[CU-UP running? DNN match?]
    E -->|Yes| F{No data?}
    F -->|Yes| F1[ogstun up? NAT rule? IP forwarding?]
    F -->|No| G{Poor RF/KPIs?}
    G -->|Yes| G1[PRACH dump, nrMAC_stats, FH debug]
    B -->|No| H{gNB won't start?}
    H -->|Yes| H1[DPDK bind, hugepages, PTP lock]
```

### Common Symptoms and Fixes

| Symptom | Likely Cause | Action |
|---------|--------------|--------|
| NGAP SCTP fail | AMF IP mismatch | Align `amf_ip_address` with `amf.yaml` |
| Registration then immediate release | CU-UP not running | `systemctl start oai-cuup` |
| No `oaitun_ue1` interface | PDU session fail | Check DNN=`internet`, subscriber in WebUI |
| PRACH not detected | SSB/PRACH misconfig | Verify `prach_ConfigurationIndex`, PRACH dump |
| DU crash on start | DPDK/hugepages | `oai_gnb_env.sh status`, rebind VF |
| No internet | NAT/ogstun | `check_data_path.sh`, `setup_network.sh` |
| High BLER | RF gain / FH latency | Tune `ue-rxgain`, check `T1a`/`Ta4` |

### Log Level Tuning

```ini
# In gNB conf — log_config section
log_config: {
  global_log_level = "info";
  ngap_log_level   = "debug";   # NGAP attach debug
  nr_phy_log_level = "info";    # "debug" for PHY deep dive
  nr_mac_log_level = "info";
  f1ap_log_level   = "info";
}
```

### Example — diagnostic commands

```bash
# Stack status
sudo scripts/gnb/deploy.sh status
scripts/open5gs/check_open5gs_health.sh
scripts/open5gs/check_data_path.sh

# gNB logs
journalctl -u oai-du -n 200 --no-pager
tail -f /var/log/oai-gnb/du.log

# DPDK / fronthaul
scripts/gnb/env/oai_gnb_env.sh status
ethtool -i ice1
/opt/oai-gnb/bin/dpdk-devbind.py --status

# PTP timing
journalctl -u ptp-master -n 50
# docs/timing_checklist.md

# Core logs
tail -f /var/log/open5gs/amf.log
tail -f /var/log/open5gs/smf.log
```

### Debug Tools

| Tool | Purpose | Enable |
|------|---------|--------|
| PRACH dump | RA detection analysis | `OAI_PRACH_DUMP=1` in env |
| eCPRI pcap | Fronthaul Wireshark | `docs/oai_ecpri_dump_design.md` |
| IQ capture (sim) | RF pattern debug | `CAPTURE_IQ=1` |
| ImScope | Live PHY KPI GUI | Build with imscope, `--imscope` |

---

## 9. Network Slicing Concepts

### Slice Architecture in P5G Stack

```mermaid
flowchart TD
    subgraph UE["UE"]
        NSSAI_UE[Requested NSSAI: SST=1]
    end
    subgraph RAN["gNB"]
        SIB[Broadcast PLMN + S-NSSAI]
        NGAP_REG[NGAP: Registered NSSAI]
    end
    subgraph CORE["5GC"]
        AMF_SL[AMF: plmn_support s_nssai]
        NSSF_SL[NSSF: slice selection]
        SMF_SL[SMF: per-slice DNN + subnet]
        UPF_SL[UPF: per-slice session]
    end

    NSSAI_UE --> SIB
    SIB --> NGAP_REG
    NGAP_REG --> AMF_SL
    AMF_SL --> NSSF_SL
    NSSF_SL --> SMF_SL
    SMF_SL --> UPF_SL
```

### Slice Identifiers

| Field | Size | Lab Value | Description |
|-------|------|-----------|-------------|
| **SST** | 8 bits | 1 | Slice/Service Type (1=eMBB) |
| **SD** | 24 bits | (none) | Slice Differentiator (optional) |

### Default Lab Configuration (single slice eMBB)

| Component | Config | Setting |
|-----------|--------|---------|
| gNB | `snssaiList` in plmn_list | `sst = 1` |
| AMF | `amf.yaml` plmn_support | `s_nssai: [{ sst: 1 }]` |
| NSSF | `nssf.yaml` | `sst: 1` |
| SMF | `smf.yaml` | `sst: 1`, DNN `internet` |
| UE | `nrue1.uicc.conf` | `nssai_sst = 1` |

### Multi-Slice Extension (conceptual)

```mermaid
flowchart LR
    subgraph Slice1["eMBB — SST=1, SD=000001"]
        DNN1[DNN: internet]
        IP1[10.45.0.0/16]
    end
    subgraph Slice2["URLLC — SST=2, SD=000080"]
        DNN2[DNN: urllc]
        IP2[10.46.0.0/16]
    end
    AMF2[AMF] --> NSSF2[NSSF]
    NSSF2 --> SMF1[SMF session SST=1]
    NSSF2 --> SMF2[SMF session SST=2]
    SMF1 --> UPF2[UPF]
    SMF2 --> UPF2
```

To add a second slice, align: AMF `plmn_support`, NSSF NSI, SMF `info.s_nssai`, gNB `snssaiList`, UE `nssai_sst`/`nssai_sd`, and WebUI subscriber NSSAI.

### Example — verify slice in attach

```bash
# gNB broadcasts SST=1
grep -i snssai /etc/oai-gnb/conf/cu-cp.conf

# AMF accepts SST=1
grep -A3 plmn_support configs/open5gs/amf.yaml

# UE requests SST=1
grep nssai configs/nrue/nrue1.uicc.conf
```

---

## 10. Performance Optimization

### Optimization Layers

```mermaid
flowchart TD
    subgraph BUILD["Build Time"]
        B1[-O3 -mavx2 -mfma -march=haswell]
        B2[XRAN_ISA=avx2]
        B3[-DOAI_FHI72_USE_POLLING=ON]
    end
    subgraph SYSTEM["OS / Hardware"]
        S1[CPU isolation — isolcpus]
        S2[hugepages 8192/node]
        S3[cpupower performance governor]
        S4[Disable C-states / USB autosuspend]
    end
    subgraph RUNTIME["Runtime Config"]
        R1[CPU pinning per component]
        R2[THREAD_POOL for MAC]
        R3[fh_config T1a/Ta4 tuning]
        R4[--disable-stats in RT tests]
    end
    subgraph FH["Fronthaul"]
        F1[DPDK vfio-pci, MTU 9000]
        F2[SR-IOV VF for O-RU]
        F3[PTP grandmaster lock]
        F4[owdm_enable for delay meas]
    end

    BUILD --> SYSTEM --> RUNTIME --> FH
```

### CPU Pinning Map (example from env)

| Component | Cores | NUMA |
|-----------|-------|------|
| FHI system | 16 | 1 |
| FHI IO (DPDK) | 17 | 1 |
| xRAN workers | 18–19 | 1 |
| L1 TX / RX | 20 / 21 | 1 |
| RU thread | 22 | 1 |
| MAC thread pool | 23–26 | 1 |
| CU-UP | 27–28 | 1 |
| CU-CP | 29 | 1 |
| PTP/SyncE | 30–31 | 1 |

### Build Optimization Flags

```bash
# scripts/gnb/gnb_manager.sh
CFLAGS="-O3 -mavx2 -mfma -mbmi2 -march=haswell"
./build_oai ... --noavx512

# xRAN
export XRAN_ISA=avx2
make XRAN_ISA=avx2
```

### Runtime Tuning Checklist

| Knob | Location | Recommendation |
|------|----------|----------------|
| `NR_HUGEPAGES` | `oai_gnb_fhi72_env.conf` | 8192 (16 GiB/socket) |
| `THREAD_POOL` | env + systemd | MAC cores 23–26 |
| `stats_max_ue` | du.conf | 0 for TM (no overhead), 4 for monitoring |
| `--disable-stats` | nr-softmodem CLI | Remove stats thread in benchmarks |
| `OAI_PRACH_DUMP` | env | 0 in production |
| `T1a_cp_dl` | fhi_72.fh_config | Tune to O-RU capability |
| `cpupower` | `oai_ue_tune_and_run.sh` | `performance` governor |
| `numactl` | systemd units | `--cpunodebind=1 --membind=1` |

### Example — apply performance tuning

```bash
# Install gNB environment (hugepages, SR-IOV, governor)
sudo scripts/gnb/env/oai_gnb_env.sh install

# Verify
scripts/gnb/env/oai_gnb_env.sh status

# UE tuning (B210)
scripts/nrue/nrue-oai/oai_ue_tune_and_run.sh

# Disable stats for benchmark run
nr_softmodem -O du.conf --disable-stats

# CPU isolation guide
# docs/cpu_core_isolcate_to_ubuntu_os_guide.md
```

### Fronthaul Latency Tuning

```ini
fhi_72 = {
  mtu = 9600;
  fh_config = ({
    T1a_cp_dl = (240, 450);   # DL CP window (μs)
    T1a_cp_ul = (20, 350);    # UL CP window
    T1a_up    = (115, 325);   # DL UP window
    Ta4       = (75, 99);     # UL RX window
  });
  owdm_enable = 0;            # 1 = eCPRI one-way delay measurement
};
```

---

## 11. e2em AI-RAN — Essential Flows (P5G Stack)

This section maps **interview-critical 5G + AI-RAN flows** to the **GIGALANE P5G** deployment: Open5GS 5GC + OAI gNB v26.w14 (CU-CP, CU-UP, DU, O-RU FHI 7.2) + NR-UE (sim / B210).

### P5G stack position for AI-RAN

```mermaid
flowchart TB
    subgraph NonRT["Non-RT RIC / rApp (>1 s)"]
        DL[Data Lake / Training]
        rApp[rApp — policy, models]
    end
    subgraph NearRT["Near-RT RIC / xApp (10 ms – 1 s)"]
        xApp[xApp — KPM, MAC, scheduler]
        E2[E2AP / E2SM-KPM]
    end
    subgraph RAN["OAI RAN — P5G deployed"]
        CUCP[CU-CP RRC/NGAP]
        CUUP[CU-UP PDCP/SDAP]
        DU[DU MAC/PHY/L1]
        RU[O-RU FHI 7.2]
    end
    subgraph CORE["Open5GS"]
        AMF[AMF] --- SMF[SMF] --- UPF[UPF]
    end
    UE[UE sim / B210]

    rApp -.->|A1 policy| NearRT
    xApp <-->|E2| DU
    xApp <-->|E2| CUCP
    UE <-->|Uu| RU
    RU <--> DU
    DU <-->|F1| CUCP
    DU <-->|F1-U| CUUP
    CUCP <-->|E1| CUUP
    CUCP <-->|N2| AMF
    CUUP <-->|N3| UPF
    DL -.->|offline train| xApp
```

| Layer | P5G status | AI insertion point |
|-------|------------|-------------------|
| PHY/L1 (DU) | **Deployed** — FHI 7.2, AVX2 LDPC | BLER/MCS prediction, PRACH detect (research) |
| MAC scheduler (DU) | **Deployed** — `gNB_scheduler*.c` | AI scheduler, traffic prediction |
| RRC/CU-CP | **Deployed** | HO timing, RRC release prediction |
| E2 agent + FlexRIC | **OAI optional** (`--build-e2`) | KPM xApps, near-RT control |
| 5GC | **Deployed** — Open5GS | rApp analytics on AMF/SMF metrics |

---

### Top 10 flows — interview priority

| # | Flow | P5G example / source |
|---|------|----------------------|
| 1 | Initial access (SSB→PRACH→RRC) | §2, `RACH_Process_DU_Study_Guide.md` |
| 2 | Registration (5GMM) | §2, AMF `amf.yaml` |
| 3 | PDU session | §3, `cucp_cuup_handler.c` |
| 4 | User plane GTP-U | §7, `gtp-path.c`, `gtp_itf.cpp` |
| 5 | Handover | OAI mobility — not default in lab |
| 6 | Beam management | `beam_id`, SSB, 4×4 MIMO conf |
| 7 | CSI reporting → scheduler | `nrMAC_stats.log`, CQI/RI/PMI |
| 8 | MAC scheduling | `gNB_scheduler_dlsch.c` |
| 9 | O-RAN split + E2/xApp | FHI 7.2 + FlexRIC README |
| 10 | AI inference pipeline | KPM → xApp → E2 control |

---

### Flow 1 — UE initial access

```mermaid
flowchart TD
    A[UE Power ON] --> B[Cell search / SSB scan]
    B --> C[SSB sync — PCI, timing]
    C --> D[MIB on PBCH]
    D --> E[SIB1 on PDSCH]
    E --> F[PRACH Msg1]
    F --> G[RAR Msg2]
    G --> H[Msg3 RRCSetupRequest]
    H --> I[RRC Setup + continue to registration]
```

| Interview topic | Short answer (P5G) |
|-----------------|-------------------|
| How UE finds cell? | Scans band n79 sync raster; detects **SSB** (`absoluteFrequencySSB=717984`, 4.77 GHz) |
| PCI? | **Physical Cell ID** = 3N_ID_cell + N_ID_sync; from SSB DMRS — `physCellId` in gNB conf |
| MIB? | SFN, SCS common, CORESET0 index, cell barred |
| SIB1? | PLMN, TAC, cell selection, RACH config, initial BWP |
| PRACH? | Format B4, index 159; DU `L1_nr_prach_procedures` → `nr_initiate_ra_proc` |

**AI-RAN:** Predict PRACH load, cell selection, beam for access, congestion avoidance.  
**P5G hook:** `docs/analysis/RACH_Process_DU_Study_Guide.md`, `prach_dump.c` + `OAI_PRACH_DUMP`.

---

### Flow 2 — RRC connection

```mermaid
sequenceDiagram
    participant UE
    participant DU
    participant CU as CU-CP
    UE->>DU: RRCSetupRequest (CCCH)
    DU->>CU: F1AP Initial UL RRC
    CU->>UE: RRCSetup (SRB1)
    UE->>CU: RRCSetupComplete + NAS Registration Request
```

| Topic | Answer |
|-------|--------|
| Why RRC? | Establishes AS security, SRBs, measurement config before data |
| SRB1? | Signalling RB for DCCH after setup; carries NAS embedded in RRCSetupComplete |
| UE context? | RNTI, SRB/DRB state, security keys, AMF UE NGAP ID, capability |

**AI-RAN:** Predict mobility, RRC release timing, setup failure.  
**P5G:** `rrc_gNB.c`, F1AP in split mode (`configs/gnb/cu-cp.conf`).

---

### Flow 3 — Registration (5GMM)

```mermaid
flowchart LR
    UE -->|NAS in RRC| CU
    CU -->|NGAP Initial UE Message| AMF
    AMF --> AUSF
    AUSF --> UDM
    AMF -->|Initial Context Setup| CU
    CU -->|Sec Mode + Reg Accept| UE
```

| Topic | Answer |
|-------|--------|
| SUCI? | Concealed SUPI (IMSI encrypted); lab uses plain IMSI `001010000000001` |
| 5G-GUTI? | Temporary ID assigned by AMF after registration |
| NAS security? | 5G-IA / 5G-EA algorithms from AUSF auth vector |

**P5G:** PLMN `001/01`, TAC `1`, Open5GS WebUI subscriber = `configs/nrue/nrue1.uicc.conf`.

---

### Flow 4 — PDU session establishment

```mermaid
sequenceDiagram
    participant UE
    participant CU as CU-CP
    participant AMF
    participant SMF
    participant UPF
    UE->>CU: NAS PDU Session Est. Request
    CU->>AMF: UL NAS Transport
    AMF->>SMF: Nsmf_PDUSession_CreateSMContext
    SMF->>UPF: PFCP Session Establishment
    AMF->>CU: PDU Session Resource Setup
    CU->>CU: E1 bearer setup → CU-UP
    Note over UE,UPF: UE IP 10.45.0.x on oaitun_ue1
```

| Topic | Answer |
|-------|--------|
| DNN? | Data network name — **`internet`** in P5G |
| S-NSSAI? | Slice ID — **SST=1** (eMBB) |
| PFCP? | SMF programs UPF forwarding (PDR/FAR/QER) |
| TEID? | GTP-U tunnel endpoint ID on N3 |

**P5G:** CU-UP **required** — `e1_bearer_context_setup()` in `cucp_cuup_handler.c`.

---

### Flow 5 — User plane downlink

```mermaid
flowchart LR
    INT[Internet] --> UPF
    UPF -->|N3 GTP-U QFI| CUUP
    CUUP -->|F1-U| DU
    DU -->|PDSCH| UE
    UE --> TUN[oaitun_ue1]
```

See **§7.1–7.5** for bit→IQ→eCPRI detail.  
**AI-RAN:** Predict DL traffic, proactive DRB scheduling, cache at CU-UP.

---

### Flow 6 — User plane uplink

```mermaid
flowchart LR
    APP --> TUN[oaitun_ue1]
    TUN --> UE
    UE -->|PUSCH| DU
    DU -->|F1-U| CUUP
    CUUP -->|N3 GTP-U| UPF
    UPF --> INT
```

**AI-RAN:** UL traffic prediction, grant sizing, power control ML.

---

### Flow 7 — Handover

```mermaid
flowchart TD
    A[UE measures neighbors] --> B[Measurement Report A3/A5]
    B --> C{HO type?}
    C -->|Xn| D[Source → Target direct]
    C -->|N2| E[Via AMF]
    D --> F[RRC Reconfiguration]
    E --> F
    F --> G[HO Complete]
```

| Topic | Answer |
|-------|--------|
| A3 event? | Neighbor offset better than serving + offset |
| Xn vs N2? | Xn = direct gNB-gNB; N2 = AMF-orchestrated |
| P5G lab? | Single cell default — HO not exercised in E2E attach tests |

**AI-RAN:** Predict HO target, timing, failure; ML on MR history.  
**OAI:** `rrc_gNB_mobility.c`, F1 handover procedures.

---

### Flow 8 — Beam management

```mermaid
flowchart TD
    SSB[SSB beams broadcast] --> MEAS[UE measures RSRP per SSB]
    MEAS --> CSI[CSI-RS optional]
    CSI --> SEL[Network selects TX/RX beam]
    SEL --> SW[Beam switch / refinement]
    SW --> BFR[Beam Failure Recovery if needed]
```

| Topic | Answer |
|-------|--------|
| SSB vs CSI-RS? | SSB = cell search + coarse beam; CSI-RS = fine CSI / tracking |
| P5G? | 4×4 MIMO O-RU; `beam_id` in `txdataF_BF`; analog beam in `fhi_72` conf |

**AI-RAN:** Predict best beam without exhaustive search; reduce CSI-RS overhead.  
**e2em focus:** mmWave / sub-6 beamforming — tie answer to **O-RU + DU beam index** in `oaioran.c`.

---

### Flow 9 — CSI feedback → scheduler

```mermaid
flowchart LR
    GNB_TX[CSI-RS TX] --> UE_M[UE measure]
    UE_M --> RPT[UCIs: CQI PMI RI]
    RPT --> MAC[MAC scheduler]
    MAC --> MCS[MCS + PRB allocation]
```

| Report | Meaning | P5G KPI file |
|--------|---------|--------------|
| **CQI** | Channel quality → MCS table | `nrMAC_stats.log` |
| **PMI** | Precoding matrix index | same |
| **RI** | Rank (MIMO layers) | same |

**AI-RAN:** Predict CSI between reports; compress feedback; AI link adaptation.  
**P5G:** `stats_max_ue` in MAC conf; E2 custom SM `mac_ue_stats_impl_t`.

---

### Flow 10 — MAC scheduling

```mermaid
flowchart TD
    BSR[UE BSR / PHR] --> SCHED[gNB_dlsch_ulsch_scheduler]
    SCHED --> DCI[PDCCH grant]
    DCI --> PDSCH_PUSCH[PDSCH / PUSCH]
    SCHED --> KPI[MCS PRB HARQ PID]
```

| Topic | Answer |
|-------|--------|
| BSR? | Buffer status — UE tells gNB pending UL data |
| Inputs? | CQI, BSR, QoS priority (5QI), HARQ state |
| P5G source? | `gNB_scheduler.c`, `gNB_scheduler_dlsch.c`, `gNB_scheduler_ulsch.c` |

**AI-RAN:** AI scheduler — predict demand, CQI evolution, PRB allocation (e2em favorite).  
**Real-time:** Slot loop ~0.5 ms @ 30 kHz; inference must be **< 1 ms** for slot-level control.

---

### Flow 11 — HARQ

```mermaid
flowchart LR
    TX[TX TB] --> RX[UE decode]
    RX -->|OK| ACK
    RX -->|Fail| NACK
    NACK --> RTX[Retransmission same/redundancy]
    RTX --> SC[Soft combining at receiver]
```

| Topic | Answer |
|-------|--------|
| Processes? | Up to 16 DL HARQ processes (config dependent) |
| RTT? | Several slots — affects TCP throughput |
| AI? | Predict BLER, optimize MCS without waiting for NACK |

**P5G:** BLER in `nrMAC_stats.log`; throughput debug §8.0.

---

### Flow 12 — O-RAN functional split (P5G deployed)

```mermaid
flowchart TB
    RIC[near-RT RIC] <-->|E2 E2AP| CUCP[CU-CP]
    CUCP <-->|E1 E1AP| CUUP[CU-UP]
    CUCP <-->|F1-C F1AP| DU
    CUUP <-->|F1-U GTP-U| DU
    CUCP <-->|N2 NGAP| AMF[AMF]
    CUUP <-->|N3 GTP-U| UPF[UPF]
    DU <-->|eCPRI FHI 7.2| RU[O-RU]
```

| Interface | Protocol | P5G address (lab) |
|-----------|----------|-------------------|
| E2 | E2AP | Optional FlexRIC `127.0.0.1` |
| F1 | F1AP / F1-U | DU `.102` ↔ CU `.101` |
| E1 | E1AP | CU-CP `.113` ↔ CU-UP `.114` |
| N2 | NGAP | CU `.101` → AMF `.5` |
| N3 | GTP-U | CU-UP `.115` → UPF `.7` |
| FH | O-RAN 7.2 | DPDK VF VLAN 1101 |

**P5G:** `MODE_IDX=1` split or `MODE_IDX=3` monolithic; FHI in `radio/fhi_72/`.

---

### Flow 13 — E2 / KPM data collection

```mermaid
flowchart LR
  DU[DU E2 agent] -->|RIC INDICATION| RIC[nearRT-RIC]
  CU[CU-CP E2 agent] --> RIC
  RIC --> KPM[KPM measurements]
  KPM --> M1[DRB.UEThpDl/Ul]
  KPM --> M2[RRU.PrbTotDl/Ul]
```

**OAI E2SM-KPM (TS 28.552):** `DRB.PdcpSduVolumeDL/UL`, `DRB.UEThpDl/Ul`, `RRU.PrbTotDl/Ul`, etc.  
**Build:** `./build_oai --gNB --build-e2 -DE2_AGENT=ON`  
**Config:** `e2_agent = { near_ric_ip_addr = "127.0.0.1"; sm_dir = "/usr/local/lib/flexric/"; }`  
**P5G:** Not in default production tarball — **roadmap / lab add-on** via FlexRIC submodule.

---

### Flow 14 — xApp / rApp control loop

```mermaid
flowchart TD
    subgraph NearRT["10 ms – 1 s"]
        KPM[KPM subscribe] --> xApp[xApp logic]
        xApp --> CTRL[E2 CONTROL]
        CTRL --> RAN[RAN parameter change]
    end
    subgraph NonRT["> 1 s"]
        rApp[rApp] -->|A1 policy| xApp
        Train[Offline training] --> rApp
    end
```

| Term | Meaning |
|------|---------|
| **xApp** | Near-RT app on RIC; closed loop control |
| **rApp** | Non-RT analytics / training orchestration |
| **Near-RT RIC** | 10 ms – 1 s — MAC/scheduling friendly |
| **Non-RT RIC** | > 1 s — model training, policy |

**Example xApp:** KPM monitor → detect low throughput → E2SM-RC QoS mapping (OAI demo).  
**Start:** `nearRT-RIC` + `build/examples/xApp/kpm/xapp_kpm_moni.c`.

---

### Flow 15 — AI-RAN inference pipeline (near-RT)

```mermaid
flowchart LR
    A[UE/KPM measurements] --> B[Feature extraction]
    B --> C[AI model inference]
    C --> D{Latency OK?}
    D -->|Yes| E[RAN decision: MCS/beam/PRB]
    D -->|No| F[Fallback 3GPP algorithm]
    E --> G[Apply via E2 or internal API]
```

| Use case | Input features | Output | Latency budget |
|----------|----------------|--------|----------------|
| Link adaptation | CQI history, SINR | MCS | < 1 slot (hard) or slot-ahead |
| Beam prediction | RSRP per SSB | beam index | few ms |
| Traffic prediction | KPM throughput | PRB reserve | 10–100 ms |
| HO prediction | MR, position | target cell | 100 ms – 1 s |

**P5G today:** KPI collection via `nrMAC_stats.log` / optional E2; **inference not in production path**.

---

### Flow 16 — AI training & deployment (non-RT)

```mermaid
flowchart TD
    A[RAN traces KPM logs] --> B[Data lake]
    B --> C[Offline training GPU]
    C --> D[Model validation]
    D --> E[Container to xApp]
    E --> F[Near-RT inference CPU/GPU/NPU]
```

| Topic | Answer |
|-------|--------|
| Offline training? | Yes — hours/days on GPU cluster |
| Online inference? | Near-RT xApp; model hot-swap via rApp |
| Federated learning? | Train across sites without raw data centralization — rApp orchestration |

---

### Flow 17 — GPU / NPU / accelerator boundaries

```mermaid
flowchart TB
    subgraph HardRT["Hard real-time < 1 ms"]
        PHY[PHY LDPC FFT — DU CPU AVX2 or ASIC]
        FH[eCPRI — DPDK / FPGA]
    end
    subgraph NearRT2["Near-RT 1–1000 ms"]
        INF[AI inference GPU/NPU]
        MAC2[MAC scheduler hook]
    end
    subgraph Offline["> 1 s"]
        TR[Training GPU cluster]
    end
    PHY --> NearRT2
    INF --> MAC2
    TR -.-> INF
```

| Workload | Accelerator | Why |
|----------|-------------|-----|
| LDPC / FFT (slot) | **CPU AVX2** or **ASIC/FPGA** | Deterministic, μs budget |
| AI training | **GPU** | Batch parallelism |
| AI inference (xApp) | **GPU / NPU / AI engine** | Matrix ops; must meet E2 deadline |
| Fronthaul | **DPDK / NIC** | Line-rate IQ |

**P5G:** `gnb_manager.sh` uses `-mavx2`; FHI via **xRAN + DPDK**; no GPU in default DU build.

---

### Flow 18 — Network slicing (NSSAI)

```mermaid
flowchart LR
    UE[UE requested NSSAI SST=1] --> AMF
    AMF --> NSSF[NSSF selection]
    NSSF --> SMF[SMF session SST=1]
    SMF --> UPF[UPF slice context]
    AMF --> GNB[gNB snssaiList]
```

**P5G:** Single slice **SST=1**, DNN `internet`; multi-slice = coordinated AMF/SMF/gNB/UE change.

---

### Flow 19 — QoS flow (5QI / QFI)

```mermaid
flowchart LR
    AMF -->|NGAP QFI 5QI| CUCP
    CUCP -->|F1 DRB| DU
    CUUP -->|SDAP QFI| N3
```

**P5G:** 1 DRB / 1 QFI / 1 PDU session; 5QI 1–9 validated in `rrc_gNB.c`.

---

### Flow 20 — PRACH at DU (AI-relevant)

```mermaid
flowchart TD
    A[MAC schedules PRACH] --> B[rx_func L1]
    B --> C[L1_nr_prach_procedures]
    C --> D[rx_nr_prach detect preamble]
    D --> E[RACH indication to MAC]
    E --> F[nr_initiate_ra_proc Msg2]
```

**AI-RAN:** ML-based PRACH detection in low SNR; load forecasting for RACH occasions.  
**P5G lab tool:** `OAI_PRACH_DUMP=1` → `sources/tools/prach/prach_report.py`.

---

### AI-RAN issues & risks (20 topics for interview)

| # | Issue | Why it matters | P5G / mitigation |
|---|-------|----------------|------------------|
| 1 | **Inference latency** | Slot is 0.5 ms @ 30 kHz | Keep AI above MAC or slot-ahead prediction |
| 2 | **Training/serving skew** | Model degrades on new cell | Continuous KPM retrain via rApp |
| 3 | **Data quality** | Bad labels → bad MCS | `nrMAC_stats` + E2 KPM alignment |
| 4 | **E2 overhead** | KPM floods DU CPU | Subscribe selectively; plain SM for MAC |
| 5 | **Closed-loop stability** | xApp oscillates PRB | Rate-limit E2 CONTROL; guardrails |
| 6 | **Real-time safety** | AI wrong MCS → BLER spike | Fallback to 3GPP OLLA |
| 7 | **Multi-vendor E2** | SM version mismatch | E2AP v3 + KPM v3.00 match FlexRIC |
| 8 | **FH timing** | AI cannot fix late IQ | PTP + `T1a_up` before AI tuning |
| 9 | **Slice isolation** | AI policy leaks across SST | Per-slice xApp context |
| 10 | **Privacy** | KPM exposes per-UE data | SUCI, aggregation in rApp |
| 11 | **HO + AI** | Wrong target cell | Don't HO solely on ML without A3 |
| 12 | **Beam mismatch** | AI beam ≠ O-RU config | Validate against `beam_id` map |
| 13 | **CPU contention** | AI + L1 on same core | `isolcpus`, separate GPU |
| 14 | **Sim vs OTA gap** | rfsim CSI not realistic | Validate on B210 + O-RU |
| 15 | **Open loop KPI** | Logs not real-time enough | Enable E2 for closed loop |
| 16 | **Model size on DU** | NN too large for edge | Run inference on RIC/GPU |
| 17 | **Regulatory** | Changing RF params | O-RAN CONTROL scope limits |
| 18 | **Federated drift** | Sites diverge | Periodic central validation |
| 19 | **Energy saving AI** | Symbol/TTI shutdown | Needs accurate traffic forecast |
| 20 | **Throughput debug** | AI claimed but KPIs low | §8.0 — fix L1 Late before AI |

---

### One-minute AI-RAN elevator pitch (P5G)

*"Our P5G stack deploys Open5GS plus OAI split gNB with O-RAN 7.2 fronthaul to the O-RU. User plane runs N3 GTP-U through CU-UP; control is NGAP to AMF. For AI-RAN we expose MAC and KPM data through OAI stats files today and optional E2/FlexRIC near-RT RIC. Hard real-time PHY stays on AVX2 CPU and DPDK fronthaul; AI inference belongs in the near-RT RIC or GPU on the 10 ms–1 s timescale for scheduling, beam, and mobility; offline training runs on GPU in the non-RT rApp. We do not put neural networks inside the slot-critical LDPC path without hardware acceleration."*

---

### P5G source map — AI-RAN flows

| Flow | Key path in repo |
|------|------------------|
| Initial access | `nr_prach_procedures.c`, `gNB_scheduler_RA.c` |
| RRC | `openair2/RRC/NR/rrc_gNB.c` |
| NGAP | `openair3/NGAP/` |
| PDU / E1 | `cucp_cuup_handler.c` |
| Scheduler | `gNB_scheduler*.c` |
| CSI/KPI | `nrMAC_stats.log`, `mac_ue_stats_impl_t` |
| E2 | `openair2/E2AP/README.md` |
| Fronthaul | `radio/fhi_72/oaioran.c` |
| Core | `configs/open5gs/`, `scripts/open5gs/` |
| PRACH AI lab | `sources/tools/prach/` |

---

## Appendix A — Quick Reference

### Deploy Commands

```bash
# Build
sudo ./env.sh install && ./build.sh

# Core
sudo ./deploy.sh install && sudo ./deploy.sh start && sudo ./deploy.sh health

# gNB
sudo ./deploy.sh install && sudo ./deploy.sh start && sudo ./deploy.sh status

# Simulation E2E
./build.sh --gnb-sim-only && ./build.sh --nrue-sim-only
```

### Key Documentation

| Topic | Path |
|-------|------|
| Main guide | `open5g-ran-core/README.md` |
| gNB config | `docs/oai_gnb_config_reference.md` |
| Simulation E2E | `docs/oai_open5gs_simulation_guide.md` |
| RACH study | `docs/analysis/RACH_Process_DU_Study_Guide.md` |
| Fronthaul debug | `docs/oran_fronthaul_data_path_analysis.md` |
| Data path | `docs/ue_to_internet_data_path_analysis.md` |
| Timing | `docs/timing_checklist.md` |
| E2 / FlexRIC / xApp | `sources/.../openair2/E2AP/README.md` |
| AI-RAN flows (this doc) | **§11** — 20 flows + interview Q&A |

### Project Layout

```
open5g-ran-core/
├── configs/
│   ├── open5gs/     # AMF, SMF, UPF, NSSF YAML
│   ├── gnb/         # DU, CU-CP, CU-UP, monolithic confs
│   ├── nrue/        # UE UICC (IMSI, K, DNN, NSSAI)
│   └── systemd/     # oai-*.service units
├── scripts/
│   ├── gnb/         # deploy.sh, gnb_manager.sh, env/
│   ├── open5gs/     # deploy.sh, health checks
│   └── nrue/        # UE sim + B210 scripts
├── sources/
│   ├── openairinterface5g-v26.w14/   # OAI RAN
│   └── tools/prach/                  # PRACH analysis
└── docs/            # Analysis and guides
```

---

*Document generated for e2em technical review. Stack version: Open5GS v2.7.6 / OAI v26.w14 / Image v26.0.1.*
