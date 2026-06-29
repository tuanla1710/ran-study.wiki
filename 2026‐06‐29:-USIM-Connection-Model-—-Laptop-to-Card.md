# USIM Connection Model — Laptop to Card

Connection reference for the **GIGALANE** open5g-ran-core lab: how a laptop reaches a
programmable **sysmoISIM-SJA5** USIM through a PC/SC smart-card reader.

| Item | Lab default |
|------|-------------|
| Laptop OS | Ubuntu Linux |
| Reader | HID Global **OMNIKEY 3x21** (USB CCID) |
| Card | **sysmoISIM-SJA5** triple-cut (2FF / 3FF / 4FF) |
| Pack | sysmoISIM-SJA5-S17-10p-adm (10 cards) |
| Configs | `configs/nrue/USIM/usim1.conf` … `usim10.conf` |
| Tools | `scripts/nrue/pysim/read_usim.sh`, `config_usim.sh` |

---

## 1. Physical connection model

The laptop does **not** talk to the USIM directly. USB carries CCID commands to the
reader; the reader provides power and the ISO 7816 electrical interface to the card.

```mermaid
flowchart LR
    subgraph Laptop["Laptop (Ubuntu)"]
        USB["USB host port<br/>Type-A / Type-C"]
    end

    subgraph Reader["HID OMNIKEY 3x21"]
        CCID["CCID firmware"]
        Slot["Card slot<br/>chip contacts down"]
    end

    subgraph Card["sysmoISIM-SJA5"]
        UICC["USIM / ISIM<br/>ICCID + Ki + OPc + ADM1"]
    end

    USB -->|"USB 2.0"| CCID
    CCID -->|"ISO 7816-3<br/>contact interface"| Slot
    Slot --> UICC
```

### 1.1 Physical wiring (lab setup)

```
  ┌──────────────────────────────────────────────────────────────────────┐
  │  LAPTOP (Ubuntu)                                                     │
  │  ┌────────────┐                                                      │
  │  │ USB port   │─── USB cable ───┐                                    │
  │  └────────────┘                 │                                    │
  └─────────────────────────────────┼────────────────────────────────────┘
                                    │
                    ┌───────────────▼───────────────┐
                    │  HID OMNIKEY 3x21             │
                    │  Smart Card Reader (CCID)     │
                    │  ┌─────────────────────┐    │
                    │  │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │    │  ← card inserted
                    │  │   sysmoISIM-SJA5      │    │    chip facing down
                    │  └─────────────────────┘    │
                    └─────────────────────────────┘
```

### 1.2 Card insertion (triple-cut)

| Form factor | Use case | Insert into reader |
|-------------|----------|-------------------|
| **4FF** (full) | OMNIKEY 3x21 native slot | Insert directly, gold contacts **down**, notch aligned |
| **3FF** (micro) | Adapter in 4FF frame | Snap 3FF into plastic carrier, then insert carrier |
| **2FF** (mini) | Adapter in 4FF frame | Snap 2FF into plastic carrier, then insert carrier |

**Rules**

1. Power off heavy USB hubs if the reader resets often — prefer a direct laptop port.
2. Insert the card **before** starting `config_usim.sh` when possible.
3. Match the physical card to the correct slot config (`usimN.conf` ICCID).
4. Do not remove the card while `pySim-prog.py` is running.

---

## 2. Software connection model

Applications use **PC/SC** (Personal Computer / Smart Card). The daemon `pcscd` owns
the reader; tools open a session through `libpcsclite` / `pyscard`.

```mermaid
flowchart TB
    subgraph Apps["Application layer"]
        CLI_R["read_usim.sh"]
        CLI_C["config_usim.sh"]
        WEB["GIGALANE USIM Manager<br/>:8088"]
    end

    subgraph PySim["osmocom pySim"]
        READ["pySim-read.py"]
        PROG["pySim-prog.py"]
        LIB["pySim Python API<br/>transport / commands / cards"]
    end

    subgraph PCSC["PC/SC stack"]
        PYSCARD["pyscard<br/>(Python)"]
        PCSCLITE["libpcsclite"]
        PCSCD["pcscd<br/>daemon"]
    end

    subgraph Driver["Kernel / driver"]
        CCID["libccid<br/>CCID driver"]
        USBDRV["usbhid / usbcore"]
    end

    subgraph HW["Hardware"]
        READER["OMNIKEY 3x21"]
        USIM["sysmoISIM-SJA5"]
    end

    CLI_R --> READ
    CLI_C --> PROG
    WEB --> LIB
    READ --> PYSCARD
    PROG --> PYSCARD
    LIB --> PYSCARD
    PYSCARD --> PCSCLITE
    PCSCLITE -->|Unix socket| PCSCD
    PCSCD --> CCID
    CCID --> USBDRV
    USBDRV --> READER
    READER --> USIM
```

### 2.1 Layer responsibilities

| Layer | Component | Role |
|-------|-----------|------|
| Config | `configs/nrue/USIM/usimN.conf` | ICCID, factory Ki/OPc, ADM1, PIN/PUK |
| Profile | `configs/nrue/nrueN.uicc.conf` | E2E IMSI, Ki, OPc, DNN, SST (Open5GS / OAI) |
| CLI | `config_usim.sh` | Select slot 1–10, preview, program |
| CLI | `read_usim.sh` | Read card contents (verify) |
| Web | `sources/osmocom-pysim/web/` | Browser UI over same PC/SC path |
| pySim | `pySim-prog.py` | Write IMSI, Ki, OPc, SPN, PLMN to card |
| pySim | `pySim-read.py` | Read ICCID, IMSI, card type, ATR |
| Python | `pyscard` | PC/SC API (`smartcard` module) |
| System | `pcscd` | Reader discovery, session multiplexing |
| Driver | `libccid` | USB CCID protocol for OMNIKEY |
| Electrical | ISO 7816 | APDU exchange with USIM chip |

### 2.2 Reader port numbering

| Setting | Default | Meaning |
|---------|---------|---------|
| `USIM_READER_PORT` | `0` | First PC/SC reader (`-p0`) |
| `pcsc_scan` output | `Reader 0: …` | Same index as pySim `-p0` |

List readers:

```bash
pcsc_scan
# or
lsusb | grep -i omnikey
```

Expected OMNIKEY line:

```
Bus … Device …: ID 076b:… HID Global OMNIKEY 3x21 Smart Card Reader
```

---

## 3. Session flow — read card

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Sh as read_usim.sh
    participant Py as pySim-read.py
    participant Pc as pcscd
    participant Rd as OMNIKEY 3x21
    participant Sim as sysmoISIM-SJA5

    Op->>Sh: ./read_usim.sh
    Sh->>Sh: ensure pcscd running
    Sh->>Py: python pySim-read.py -p0
    Py->>Pc: SCardConnect(reader 0)
    Pc->>Rd: CCID PowerOn / Reset
    Rd->>Sim: ISO 7816 ATR
    Sim-->>Rd: ATR bytes
    Rd-->>Pc: card present
    Pc-->>Py: handle + ATR
    loop Read EF files
        Py->>Pc: TRANSMIT APDU
        Pc->>Rd: CCID XfrBlock
        Rd->>Sim: SELECT / READ BINARY
        Sim-->>Py: ICCID, IMSI, …
    end
    Py-->>Op: card dump on terminal
```

---

## 4. Session flow — program card

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Sh as config_usim.sh
    participant Cfg as usimN.conf
    participant Ue as nrueN.uicc.conf
    participant Py as pySim-prog.py
    participant Pc as pcscd
    participant Sim as sysmoISIM-SJA5

    Op->>Sh: ./config_usim.sh (select slot N)
    Sh->>Cfg: load ICCID, ADM1, PLMN
    Sh->>Ue: load E2E IMSI, Ki, OPc
    Sh-->>Op: display summary + confirm
    Op->>Sh: yes
    Sh->>Py: pySim-prog -p0 -a ADM -i IMSI -k Ki -o OPc …
    Py->>Pc: SCardConnect + authenticate (ADM1)
    Pc->>Sim: VERIFY PIN/ADM
    Py->>Sim: UPDATE EF.IMSI, EF.KEYS, SPN, …
    Sim-->>Py: 90 00 (success)
    Sh->>Py: pySim-read.py (verify)
    Py-->>Op: programmed ICCID / IMSI
    Note over Op,Sim: Add same IMSI/K/OPc in Open5GS WebUI :9999
```

---

## 5. End-to-end lab connection (USIM → 5G attach)

After programming, the **same USIM** leaves the reader and is used in the UE path
(physical phone, or OAI NR-UE with a modem that accepts the card — lab NR-UE sim
uses `nrueN.uicc.conf` keys directly).

```mermaid
flowchart LR
    subgraph Program["Programming path (laptop)"]
        L1["Laptop"]
        R1["OMNIKEY reader"]
        S1["sysmoISIM-SJA5"]
        L1 --> R1 --> S1
    end

    subgraph Runtime["Runtime path (e2e)"]
        S2["Programmed USIM<br/>IMSI 00101000000000N"]
        UE["OAI NR-UE / phone"]
        gNB["OAI gNB"]
        AMF["Open5GS AMF"]
        S2 --> UE --> gNB --> AMF
    end

    Program -->|"remove card<br/>insert in UE"| Runtime
```

| Stage | Connection | Credential source |
|-------|------------|-------------------|
| Program on laptop | USB → reader → card | `configs/nrue/USIM/usimN.conf` + `nrueN.uicc.conf` |
| Open5GS subscriber | HTTP WebUI :9999 | Same IMSI / K / OPc as `nrueN.uicc.conf` |
| OAI NR-UE sim | config file mount | `configs/nrue/nrueN.uicc.conf` |

---

## 6. Install and verify connection

### 6.1 One-time software setup

```bash
sudo apt-get install -y pcscd pcsc-tools libccid python3-pyscard libpcsclite-dev
sudo systemctl enable --now pcscd

# osmocom pySim (once)
./scripts/nrue/pysim/fetch_osmocom_pysim.sh
./scripts/nrue/pysim/read_usim.sh --setup-only
```

### 6.2 Connection checklist

| Step | Command | Expected |
|------|---------|----------|
| USB visible | `lsusb \| grep -i omnikey` | OMNIKEY 3x21 listed |
| Daemon active | `systemctl is-active pcscd` | `active` |
| Reader enumerated | `pcsc_scan` (Ctrl+C to exit) | `Reader 0: HID Global OMNIKEY 3x21 …` |
| Card detected | insert card, run `pcsc_scan` | `Card inserted` |
| Read works | `./scripts/nrue/pysim/read_usim.sh` | ICCID, IMSI, card type printed |
| Program works | `./scripts/nrue/pysim/config_usim.sh` | Slot menu → confirm → success |

### 6.3 Troubleshooting

| Symptom | Likely cause | Action |
|---------|--------------|--------|
| No reader in `pcsc_scan` | USB / cable / hub | Direct laptop port; reseat cable |
| Reader seen, no card | Wrong insertion / empty slot | Reinsert chip-down; try 4FF adapter |
| `SCardConnect` failed | `pcscd` stale | `sudo systemctl restart pcscd` |
| ADM verify failed | Wrong `usimN.conf` for this ICCID | Match ICCID from `read_usim.sh` to config |
| Permission denied | Reader busy | Close `pcsc_scan`; stop web UI on :8088 |

---

## 7. Security notes

| Secret | Stored in | Used when |
|--------|-----------|-----------|
| **ADM1** | `usimN.conf` (`USIM_ADM`) | Programming only — pySim authenticate |
| **Ki / OPc** | `usimN.conf`, `nrueN.uicc.conf` | Program card + Open5GS subscriber |
| **PIN1 / PUK1** | `usimN.conf` | Phone / UE PIN challenge (not pySim prog) |

Keep delivery sheets and `usimN.conf` off shared git remotes if ADM1 is present.
Restrict LAN access when running GIGALANE USIM Manager with `--lan`.

---

## 8. Quick reference

```bash
# Read inserted card
./scripts/nrue/pysim/read_usim.sh

# Interactive program (choose USIM 1–10)
./scripts/nrue/pysim/config_usim.sh

# Program slot 3 without prompt
./scripts/nrue/pysim/config_usim.sh --ue 3 --yes

# Web UI (same PC/SC connection)
./scripts/nrue/pysim/start_usim_web.sh
```

**Connection summary:** Laptop → USB → OMNIKEY 3x21 → sysmoISIM-SJA5, software path
`app → pySim → pyscard → pcscd → libccid → USB → reader → ISO 7816 → USIM`.
