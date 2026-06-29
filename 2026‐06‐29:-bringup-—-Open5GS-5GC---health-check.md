# One-page bringup — Open5GS 5GC + health check

**Profile:** Open5GS **5G SA** core · PLMN **001/01** · AMF **127.0.0.5** (N2 also **10.10.0.5**) · lab subscriber in MongoDB

**Pair with gNB:** `configs/gnb/bringup_e2e_band79_100mhz_1x1_onepage.md` (start **core first**, then gNB)

---

## A. Before you start

| # | Item | Expected |
|---|------|----------|
| 1 | **Root / sudo** | All deploy commands run as root |
| 2 | **MongoDB** | `mongod` installed and enabled (`systemctl status mongod`) |
| 3 | **Package** | Release image extracted **or** built Open5GS binaries under `/usr/bin/open5gs-*` |
| 4 | **Configs** | `/etc/open5gs/*.yaml` from `configs/open5gs/` (or package `open5gs/etc/open5gs/`) |
| 5 | **Subscriber** | USIM/subscriber in MongoDB (WebUI or `open5gs-dbctl`) — PLMN **001/01**, SST **1** |

---

## B. Install (first time)

From **release package** root (contains `deploy.sh` + `scripts/`):

```bash
cd /path/to/p5g-core-*/          # e.g. packages/release/p5g-core-26.0.1-x86_64/
sudo ./deploy.sh install         # Core + WebUI + network + start
```

From **repo** (development):

```bash
cd /path/to/open5g-ran-core/scripts/open5gs/
sudo ./deploy.sh install         # same actions
```

Options:

| Flag | Effect |
|------|--------|
| `--core-only` | 5GC NFs only (no WebUI) |
| `--webui-only` | WebUI only |

`install` runs: copy binaries → `/etc/open5gs` → **`setup_network.sh set`** (loopback NF IPs, `ogstun`, NAT) → **start all services**.

---

## C. Day-2 commands

```bash
sudo ./deploy.sh start      # start all Open5GS + WebUI services
sudo ./deploy.sh stop       # stop all
sudo ./deploy.sh restart    # ordered restart (NRF → SMF → UPF → …)
sudo ./deploy.sh status     # NF / PID / active table
sudo ./deploy.sh health     # full health check (exit 0 = healthy)
```

Direct scripts (equivalent):

```bash
sudo scripts/open5gs_service.sh status
sudo scripts/open5gs_health.sh          # if symlinked; else check_open5gs_health.sh
sudo scripts/check_open5gs_health.sh -v # verbose
```

---

## D. Lab IP map (must match gNB)

| NF / iface | Address | Port | gNB / UE use |
|------------|---------|------|----------------|
| **AMF** (N2 NGAP) | `127.0.0.5` | 38412 SCTP | `amf_ip_address` in gNB conf |
| AMF (SBI) | `127.0.0.5` | 7777 | internal |
| AMF metrics | `127.0.0.5` | 9090 | health: `gnb`, `ran_ue` |
| **SMF** | `127.0.0.4` | 7777 / 8805 | PFCP N4 |
| **UPF** (N3 GTP-U) | `127.0.0.7` / `10.11.0.7` | 2152 | gNB NGU `127.0.0.115` |
| **NRF** | `127.0.0.10` | 7777 | NF registration |
| **ogstun** (N6 UE pool) | `10.45.0.1/16` | — | UE data IPs |
| **gNB NG** (typical) | `127.0.0.101` | — | `GNB_IPV4_ADDRESS_FOR_NG_AMF` |
| **gNB NGU** (typical) | `127.0.0.115` | — | `GNB_IPV4_ADDRESS_FOR_NGU` |
| **WebUI** | host IP | **9999** | `http://<host>:9999/` |

Configs: `configs/open5gs/amf.yaml`, `smf.yaml`, `upf.yaml` · network: `scripts/open5gs/setup_network.sh`

---

## E. Health check — what to expect

```bash
sudo ./deploy.sh health
```

| Section | PASS looks like | FAIL action |
|---------|-----------------|-------------|
| **Required services** | 12/12 running (`open5gs-*`, `mongod`, `open5gs-webui`) | `journalctl -u open5gs-amfd -n 50` |
| **NRF API** | Reachable (HTTP/2 :7777) | `systemctl restart open5gs-nrfd` |
| **NF registration** | AMF, SMF, AUSF, UDM, … registered | restart failed NF |
| **Interfaces** | AMF :38412 SCTP, SMF :8805, UPF :2152 listening | re-run `setup_network.sh set` |
| **MongoDB** | listener + ping | `systemctl start mongod` |
| **ogstun** | exists, UP, `10.45.0.1/16` | `setup_network.sh set` |
| **NAT / forwarding** | `ip_forward=1`, MASQUERADE 10.45.0.0/16 | `setup_network.sh set` |
| **gNB / UE** (after attach) | `gnb ≥ 1`, `ran_ue ≥ 1` | start gNB; check AMF log |

**Score:** `Health Score : 100 / 100`, `STATUS: HEALTHY`, exit code **0**.

Metrics export: `/var/tmp/open5gs_metrics.prom`

Quick AMF metrics (no full health script):

```bash
curl -s http://127.0.0.5:9090/metrics | grep -E '^gnb |^ran_ue '
```

---

## F. Bring-up order (full lab)

```
1. MongoDB          systemctl start mongod
2. Open5GS          sudo ./deploy.sh install   # or start
3. Health           sudo ./deploy.sh health    # expect HEALTHY (no gNB yet = WARN on gNB/UE OK)
4. PTP / timing     (if separate host)
5. O-RU + gNB       see gnb bringup one-pager
6. Health again     gnb ≥ 1, ran_ue ≥ 1 after UE attach
```

---

## G. Logs & debug

| Component | Log path |
|-----------|----------|
| AMF | `/var/log/open5gs/amf.log` |
| SMF | `/var/log/open5gs/smf.log` |
| UPF | `/var/log/open5gs/upf.log` |
| Any NF | `/var/log/open5gs/<nf>.log` |
| systemd | `journalctl -u open5gs-amfd -f` |

Common checks:

```bash
ss -Snl | grep 38412          # AMF NGAP (SCTP)
ss -tln  | grep 7777          # SBI
ss -uln  | grep 8805          # PFCP
ip addr show ogstun
ping -c1 127.0.0.5            # AMF loopback
```

---

## H. Quick faults

| Symptom | Fix |
|---------|-----|
| `mongod not active` | `sudo systemctl start mongod` |
| AMF won't start | Check `/etc/open5gs/amf.yaml`, `mongod`, port 38412 not in use |
| gNB NGAP fail | gNB `amf_ip_address = 127.0.0.5`; route to AMF; PLMN **001/01** match |
| UE auth fail | Add subscriber via WebUI; keys match USIM |
| No PDU session | SMF–UPF PFCP: grep `PFCP associated` in `upf.log` |
| No internet on UE | `ogstun` up + NAT for `10.45.0.0/16` (`setup_network.sh set`) |
| Health WARN on gNB/UE | Normal before gNB/UE connected |

---

## I. Uninstall

```bash
sudo ./deploy.sh uninstall              # remove Core + WebUI
sudo ./deploy.sh uninstall --core-only  # keep WebUI
```

MongoDB data is **not** removed automatically.

---

*Scripts: `scripts/open5gs/deploy.sh`, `check_open5gs_health.sh`, `setup_network.sh` · Configs: `configs/open5gs/`*
