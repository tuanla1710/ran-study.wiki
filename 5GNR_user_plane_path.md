# 5G NR User Plane — UL/DL Packet Transform (UE → DU → CU-UP → UPF)

**Stack:** OAI gNB v26.w14 (split DU + CU-UP or monolithic) + Open5GS UPF  
**Project root:** `/home/oran/latuan/build/original/open5g-ran-core`

This document explains how **user-plane packets** are transformed on **uplink (UL)** and **downlink (DL)** across UE, DU, CU-UP, and UPF.

---

## Architecture snapshot (split E2E)

| Node | User-plane layers | Tunnel interfaces |
|------|-------------------|-------------------|
| **UE** | SDAP → PDCP → RLC → MAC → PHY | TUN `oaitun_ue1` (IP in/out) |
| **DU** | RLC → MAC → PHY (+ O-RU/eCPRI or rfsim) | **F1-U** GTP-U ↔ CU-UP |
| **CU-UP** | SDAP → PDCP | **F1-U** ↔ DU, **N3** GTP-U ↔ UPF |
| **UPF** | GTP decap/encap | **N3** ↔ CU-UP, **N6** via `ogstun` |

**Bearer setup (control plane, once):** CU-CP → E1 → CU-UP creates N3 + F1-U tunnels (`e1_bearer_context_setup()` in `cucp_cuup_handler.c`). DU creates matching F1-U tunnel (`drb_gtpu_create()` in `mac_rrc_dl_handler.c`).

**Lab IPs (sim):**

| Interface | Address |
|-----------|---------|
| CU-UP N3 | `127.0.0.115:2152` |
| UPF N3 | `127.0.0.7:2152` |
| DU F1-U | `127.0.0.102` |
| CU-UP F1-U | `127.0.0.114` |

---

## Uplink (UE → DU → CU-UP → UPF)

### End-to-end flow

```mermaid
flowchart TB
    subgraph UE
        IP_UL["IP packet<br/>src 10.45.0.2 → dst 8.8.8.8"]
        SDAP_U["SDAP TX: map QFI→DRB<br/>optional SDAP UL header"]
        PDCP_U["PDCP TX: cipher, SN, PDCP PDU"]
        RLC_U["RLC TX: AM segments"]
        MAC_U["MAC/PHY: PUSCH TB"]
    end

    subgraph DU
        PHY_DU["PHY RX → MAC UL decode"]
        RLC_DU["RLC RX: reassemble SDU"]
        F1U_UL["F1-U GTP-U encaps<br/>gtpv1uSendDirect(DUuniqInstance)"]
    end

    subgraph CUUP["CU-UP"]
        F1U_RX["F1-U RX → cu_f1u_data_req<br/>→ nr_pdcp_data_ind"]
        PDCP_CU["PDCP UL: decrypt, reorder"]
        SDAP_CU["SDAP RX: strip SDAP hdr"]
        N3_UL["N3 GTP-U encaps<br/>gtpv1uSendDirect(N3)"]
    end

    subgraph UPF
        GTP_DEC["GTP-U decap by TEID"]
        TUN["ogs_tun_write → ogstun"]
    end

    IP_UL --> SDAP_U --> PDCP_U --> RLC_U --> MAC_U
    MAC_U -->|"Uu / rfsim / eCPRI"| PHY_DU --> RLC_DU --> F1U_UL
    F1U_UL -->|"UDP 2152"| F1U_RX --> PDCP_CU --> SDAP_CU --> N3_UL
    N3_UL -->|"UDP 2152"| GTP_DEC --> TUN
```

### Step-by-step packet transform

| Step | Location | What goes in | What comes out | Code / mechanism |
|------|----------|--------------|----------------|------------------|
| 1 | **UE app** | Ping / TCP payload | **IPv4 packet** | Kernel → `oaitun_ue1` |
| 2 | **UE SDAP** | IPv4 SDU | SDAP SDU (+ optional 1-byte QFI header) | `sdap_tun_read_thread()` → `nr_sdap_tx_entity()` |
| 3 | **UE PDCP** | SDAP SDU | **PDCP PDU** (ciphered, with SN) | `nr_pdcp_data_req_drb()` |
| 4 | **UE RLC** | PDCP PDU | **RLC PDU** (segments if needed) | `nr_rlc_data_req()` |
| 5 | **UE MAC/PHY** | RLC PDU | **PUSCH transport block** (IQ over air) | Scheduler + PHY |
| 6 | **DU PHY/MAC** | RF IQ / rfsim TCP | MAC PDU → RLC | `NR_UL_indication()` |
| 7 | **DU RLC** | RLC PDUs | **RLC SDU** (reassembled user data) | `nr_mac_rlc_data_ind()` |
| 8 | **DU → CU-UP (F1-U)** | RLC SDU (DRB payload) | **GTP-U UDP packet** | `gtpv1uSendDirect(DUuniqInstance, ue, drb, buf, len)` in `nr_rlc_oai_api.c` |
| 9 | **CU-UP F1-U RX** | GTP-U payload | PDCP UL input | `cu_f1u_data_req()` → `nr_pdcp_data_ind()` |
| 10 | **CU-UP PDCP** | PDCP PDU | **Decrypted SDU** (IP or SDAP PDU) | PDCP UL processing |
| 11 | **CU-UP SDAP** | SDAP SDU | **Plain IPv4 packet** (strip SDAP header if present) | `nr_sdap_rx_entity()` → `gtpv1uSendDirect(N3GTPUInst, ...)` |
| 12 | **CU-UP → UPF (N3)** | Inner IP packet | **GTP-U** (TEID + optional QFI extension) | `gtp_itf.cpp` `_gtpv1uSendDirect()` → `sendto()` port **2152** |
| 13 | **UPF** | GTP-U | **Inner IP on ogstun** | `_gtpv1_u_recv_cb()` → `ogs_tun_write()` in Open5GS `gtp-path.c` |
| 14 | **Host** | IP on ogstun | NAT → Internet | `setup_network.sh` MASQUERADE |

### F1-U UL packet (example)

```
[ Ethernet/IP/UDP ]
  UDP dst port: 2152
  GTP-U v1:
    TEID: <DU→CU-UP tunnel TEID from bearer setup>
    Payload: <RLC SDU = PDCP PDU from UE>
```

### N3 UL packet (example)

```
[ Ethernet/IP/UDP ]
  UDP: 127.0.0.115:2152 → 127.0.0.7:2152
  GTP-U v1:
    TEID: <UPF TEID from PDU session setup>
    Extension (optional): PDU Session UL info, QFI=1
    Payload: <IPv4 packet 10.45.0.2 → 8.8.8.8>
```

---

## Downlink (UPF → CU-UP → DU → UE)

### End-to-end flow

```mermaid
flowchart TB
    subgraph UPF_DL
        TUN_R["ogs_tun_read(ogstun)<br/>dst IP = 10.45.0.2"]
        GTP_ENC["ogs_pfcp_up_handle_pdr<br/>GTP-U encapsulate"]
    end

    subgraph CUUP_DL["CU-UP"]
        N3_RX["N3 GTP-U RX<br/>callback: nr_pdcp_data_req_drb"]
        PDCP_DL["PDCP DL: cipher, PDCP PDU"]
        F1U_DL["F1-U GTP-U<br/>gtpv1uSendDirectWithNRUSeqNum(CUuniqInstance)"]
    end

    subgraph DU_DL
        F1U_DU["F1-U RX → DURecvCb<br/>→ nr_rlc_data_req"]
        RLC_D["RLC DL PDU"]
        MAC_D["MAC/PHY PDSCH"]
    end

    subgraph UE_DL
        RLC_U2["RLC RX → PDCP RX"]
        SDAP_D["SDAP DL → TUN write"]
        APP["Application receives ping reply"]
    end

    TUN_R --> GTP_ENC --> N3_RX --> PDCP_DL --> F1U_DL
    F1U_DL --> F1U_DU --> RLC_D --> MAC_D
    MAC_D -->|"Uu"| RLC_U2 --> SDAP_D --> APP
```

### Step-by-step packet transform

| Step | Location | What goes in | What comes out | Code / mechanism |
|------|----------|--------------|----------------|------------------|
| 1 | **Internet → host** | Reply packet | IP routed to **ogstun** (de-NAT) | Kernel routing |
| 2 | **UPF** | IP dst=10.45.0.2 | **GTP-U toward gNB** | `_gtpv1_tun_recv_common_cb()` → `ogs_pfcp_up_handle_pdr()` |
| 3 | **CU-UP N3 RX** | GTP-U payload (IP packet) | PDCP DL SDU input | Tunnel callback **`nr_pdcp_data_req_drb`** (set in `drb_gtpu_create()` for N3) |
| 4 | **CU-UP PDCP** | IP SDU | **PDCP PDU** (ciphered) | PDCP DL TX |
| 5 | **CU-UP → DU (F1-U)** | PDCP PDU | **GTP-U UDP** | `deliver_pdu_drb_gnb()` on CU → `gtpv1uSendDirectWithNRUSeqNum(CUuniqInstance, ...)` |
| 6 | **DU F1-U RX** | GTP-U payload | RLC DL SDU | **`DURecvCb()`** → `nr_rlc_data_req()` in `mac_rrc_dl_handler.c` |
| 7 | **DU RLC** | SDU | RLC PDUs | RLC segmentation |
| 8 | **DU MAC/PHY** | RLC PDU | **PDSCH TB** → O-RU/eCPRI/rfsim | Scheduler + PHY |
| 9 | **UE PHY/MAC** | PDSCH | RLC PDU | UE L1/L2 |
| 10 | **UE PDCP** | PDCP PDU | Decrypted SDU | `nr_pdcp_data_ind()` |
| 11 | **UE SDAP** | SDAP SDU | **IPv4 packet** | `nr_sdap_rx_entity()` (UE side) |
| 12 | **UE TUN** | IP packet | App socket | `write()` to `oaitun_ue1` |

### N3 DL packet (example)

```
[ UDP 127.0.0.7:2152 → 127.0.0.115:2152 ]
  GTP-U TEID: <gNB-side N3 TEID>
  Payload: IPv4 8.8.8.8 → 10.45.0.2 (ICMP echo reply)
```

### F1-DL packet (example)

```
[ UDP DU IP ↔ CU-UP IP, port 2152 ]
  GTP-U TEID: <F1-U DL TEID>
  Payload: <PDCP PDU> (encrypted IP inside)
  Optional: NR-U seqnum extension (F1-U 3GPP)
```

---

## What changes at each hop (summary)

| Hop | Outer wrapper | Inner payload | Identifiers used |
|-----|---------------|---------------|------------------|
| UE → gNB (Uu) | Radio frame (PUSCH/PDSCH) | MAC/RLC/PDCP stack | C-RNTI, LCID, DRB ID |
| DU ↔ CU-UP (F1-U) | **GTP-U/UDP** | RLC SDU (UL) or PDCP PDU (DL) | **TEID**, UE ID, DRB ID |
| CU-UP ↔ UPF (N3) | **GTP-U/UDP** | **Plain IP packet** | **TEID**, optional **QFI** |
| UPF ↔ DN (N6) | None (TUN) | IP packet | UE IP 10.45.0.x |

---

## Monolithic vs split (deploy modes)

| Mode | PDCP/SDAP location | F1-U | N3 |
|------|-------------------|------|-----|
| **Split E2E** (`MODE_IDX=1`) | CU-UP | **Yes** — DU↔CU-UP | CU-UP↔UPF |
| **Monolithic SA** (`MODE_IDX=3`) | Same `nr-softmodem` | **No** — RLC calls PDCP directly | Same process ↔ UPF |

In monolithic, DU RLC skips GTP-U and calls `nr_pdcp_data_ind()` locally (`nr_rlc_oai_api.c`).

---

## FHI 7.2 (production) vs rfsimulator

| Segment | rfsimulator (lab) | FHI 7.2 + O-RU |
|---------|-------------------|----------------|
| UE ↔ DU | TCP IQ samples | **eCPRI Msg 0** (frequency-domain IQ) |
| DU internal | Same RLC/MAC/PHY logic | PHY → `xran_fh_tx_send_slot()` → DPDK |
| DU ↔ CU-UP | Same **F1-U GTP-U** | Same **F1-U GTP-U** |
| CU-UP ↔ UPF | Same **N3 GTP-U** | Same **N3 GTP-U** |

Only the **radio access** between UE and DU changes; **F1-U and N3 packet formats stay the same**.

---

## Verify in your environment

```bash
# Tunnel endpoints
ss -ulnp | grep 2152

# Data path
./scripts/open5gs/check_data_path.sh

# UL trace hints
grep -iE 'gtp|sdap|pdcp|rlc|F1' /var/log/oai-gnb/du.log | tail -30
journalctl -u open5gs-upfd --since "5 min ago" | grep -iE 'recv|gtp|session'
```

---

## Key source files

| Path | Role |
|------|------|
| `openair2/SDAP/nr_sdap/nr_sdap_entity.c` | SDAP TX/RX, `gtpv1uSendDirect()` to N3 |
| `openair2/LAYER2/nr_pdcp/nr_pdcp_oai_api.c` | PDCP; `cu_f1u_data_req`, `deliver_pdu_drb_gnb` |
| `openair2/LAYER2/nr_rlc/nr_rlc_oai_api.c` | DU UL: `gtpv1uSendDirect(DUuniqInstance)` |
| `openair2/LAYER2/NR_MAC_gNB/mac_rrc_dl_handler.c` | `DURecvCb` (F1-U DL → RLC) |
| `openair2/LAYER2/nr_pdcp/cucp_cuup_handler.c` | E1 bearer setup, N3 + F1-U tunnel creation |
| `openair3/ocp-gtpu/gtp_itf.cpp` | GTP-U encap/decap, `sendto()` |
| `open5gs/src/upf/gtp-path.c` | UPF N3 ↔ ogstun |
| `docs/ue_to_internet_data_path_analysis.md` | Full sim path with Mermaid (in repo) |

---

## Related docs (`~/latuan`)

| Document | Topic |
|----------|-------|
| `analysis_5gnr_ue_attach_messages.md` | Attach / NAS / NGAP message reference |
| `analysis_5gnr_call_dropt.md` | Call drop / session interruption debug |
| `test_mode_files.md` | TM3.1a RF test mode files |

---

## One-line summary

- **UL:** IP → (UE SDAP/PDCP/RLC) → radio → DU RLC → **F1-U GTP** → CU-UP PDCP/SDAP → **N3 GTP** → UPF → ogstun.
- **DL:** ogstun → UPF **N3 GTP** → CU-UP PDCP → **F1-U GTP** → DU RLC → radio → (UE PDCP/SDAP) → IP.

---

*Last updated: 2026-06-15 — open5g-ran-core / OAI v26.w14 / Open5GS*
