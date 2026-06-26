# GIGALANE USIM Manager — Web UI Design

Design document for the USIM read/program web interface integrated with the
**open5g-ran-core** e2e stack and **osmocom pySim**.

| Item | Value |
|------|-------|
| Product name | **GIGALANE USIM Manager** |
| Provider (card operator field) | **GIGALANE** |
| Web root | `sources/osmocom-pysim/web/` |
| Default URL | `http://127.0.0.1:8088` |
| Status | Design / not yet implemented |

---

## 1. Purpose

Provide a browser-based tool to:

1. **Read** programmable USIM/SIM cards (ICCID, IMSI, Ki, OPc, card type, ATR).
2. **Program** cards with subscriber parameters aligned to Open5GS and OAI NR-UE.
3. **Compare** card contents against `configs/nrue/nrue{N}.uicc.conf` profiles.
4. **Guide** the operator to add matching subscribers in Open5GS WebUI.

This replaces manual CLI use of `pySim-read.py`, `pySim-prog.py`, and
`scripts/nrue/pysim/config_usim.sh` for day-to-day lab work.

---

## 2. Context in the repository

### 2.1 Related components

| Component | Path | Role |
|-----------|------|------|
| osmocom pySim | `sources/osmocom-pysim/` | Card read/program Python library and CLIs |
| USIM shell config | `configs/nrue/usim.conf` | PLMN, reader, provider name, defaults |
| UE profiles | `configs/nrue/nrue{N}.uicc.conf` | IMSI, Ki, OPc, DNN, SST per UE slot |
| CLI read | `scripts/nrue/pysim/read_usim.sh` | Read card via PC/SC |
| CLI program | `scripts/nrue/pysim/config_usim.sh` | Program card from profiles |
| Open5GS core | `configs/open5gs/` | PLMN, AMF, UPF, session defaults |
| Open5GS WebUI | port **9999** | Subscriber database (MongoDB) |

### 2.2 Not to be confused with

| Path | Project | Purpose |
|------|---------|---------|
| `sources/pysim-2.4.0/` | aldebjer/pysim | Physics ODE simulator — **not** USIM |
| `sources/osmocom-pysim/` | osmocom pySim | USIM/SIM programming — **this** project |

### 2.3 Hardware assumptions

- PC/SC daemon (`pcscd`) running.
- Smart-card reader (e.g. HID OMNIKEY 3x21) on USB.
- Programmable USIM (e.g. sysmoUSIM-SJS1).
- `python3-pyscard` from apt (venv uses `--system-site-packages`).

---

## 3. E2E alignment reference

All programmed cards and WebUI subscribers must match the core design.

### 3.1 Open5GS (canonical)

| Parameter | Value | Source |
|-----------|-------|--------|
| PLMN | **001 / 01** | `configs/open5gs/nrf.yaml`, `amf.yaml` |
| TAC | **1** | `amf.yaml` |
| S-NSSAI | **SST 1** (no SD) | `amf.yaml` `plmn_support` |
| DNN | **internet** | Open5GS default session |
| UE IP pool | **10.45.0.0/16** | `upf.yaml`, `smf.yaml` |

### 3.2 Default UE #1 subscriber

| Field | Value |
|-------|-------|
| IMSI | `001010000000001` |
| Ki | `465B5CE8B199B49FAA5F0A2EE238A6BC` |
| OPc | `E8ED289DEBA952E4283B54E88E6183CA` |
| DNN | `internet` |
| S-NSSAI SST | `1` |
| Provider on card | **GIGALANE** (replaces `Open5GS` in `usim.conf`) |

### 3.3 UE profile IMSI pattern

| UE slot | IMSI | Config file |
|---------|------|-------------|
| 1 | `001010000000001` | `nrue1.uicc.conf` |
| 2 | `001010000000002` | `nrue2.uicc.conf` |
| … | … | … |
| 10 | `001010000000010` | `nrue10.uicc.conf` |

All slots share the same Ki/OPc/DNN/SST in the current e2e design.

---

## 4. Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  Browser — GIGALANE USIM Manager (HTML + CSS + JS)              │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTP / WebSocket
┌────────────────────────────▼────────────────────────────────────┐
│  FastAPI — sources/osmocom-pysim/web/gigalane/                  │
│    ├── api/health, readers, cards, profiles                     │
│    ├── services/pcsc, read, program, profiles, open5gs          │
│    └── models/schemas (Pydantic)                                │
└────────────┬───────────────────────────────┬────────────────────┘
             │                               │
   ┌─────────▼─────────┐           ┌─────────▼─────────┐
   │  pySim Python API │           │  Repo config files │
   │  transport, app,  │           │  usim.conf         │
   │  commands, cards  │           │  nrue*.uicc.conf   │
   └─────────┬─────────┘           │  open5gs/amf.yaml │
             │                     └───────────────────┘
   ┌─────────▼─────────┐
   │  pcscd → Reader   │
   │  → USIM card      │
   └───────────────────┘
```

### 4.1 Technology stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Backend | **FastAPI** | Async, OpenAPI, fits Python/pySim ecosystem |
| Server | **uvicorn** | Lightweight ASGI |
| Frontend | **Jinja2 templates + vanilla JS** | No separate Node build; fast to ship |
| Styling | **Custom CSS** (`static/css/gigalane.css`) | GIGALANE branding |
| Card access | **pySim Python imports** | Same tree as `pySim-read.py` / `pySim-prog.py` |
| Jobs | Background task + optional **WebSocket** log stream | Card ops take seconds |

### 4.2 Directory layout (planned)

```
sources/osmocom-pysim/web/
├── usim_web_design.md          # this document
├── README.md                   # quick start (to be added)
├── requirements.txt            # fastapi, uvicorn, jinja2
├── run.sh                      # start server on 127.0.0.1:8088
├── gigalane/
│   ├── __init__.py
│   ├── main.py                 # FastAPI app
│   ├── config.py               # paths, env, branding
│   ├── services/
│   │   ├── pcsc.py             # pcscd health, reader list
│   │   ├── read.py             # wrap pySim read
│   │   ├── program.py          # wrap pySim-prog logic
│   │   ├── profiles.py         # parse nrueN + usim.conf
│   │   └── open5gs.py          # PLMN/SST/DNN alignment check
│   ├── models/
│   │   └── schemas.py
│   └── api/
│       ├── health.py
│       ├── readers.py
│       ├── cards.py
│       └── profiles.py
├── static/
│   ├── css/gigalane.css
│   └── img/logo.svg
└── templates/
    ├── base.html
    └── index.html              # single-page or multi-section UI
```

### 4.3 Path resolution

From `web/gigalane/config.py`:

| Variable | Default |
|----------|---------|
| `PYSIM_ROOT` | `sources/osmocom-pysim` |
| `REPO_ROOT` | `open5g-ran-core` (three levels up from `web/`) |
| `USIM_CONF` | `{REPO_ROOT}/configs/nrue/usim.conf` |
| `NRUE_PROFILE` | `{REPO_ROOT}/configs/nrue/nrue{N}.uicc.conf` |
| `OPEN5GS_AMF` | `{REPO_ROOT}/configs/open5gs/amf.yaml` |
| `PROVIDER_NAME` | `GIGALANE` |

Environment overrides: `GIGALANE_REPO_ROOT`, `USIM_CONF`, `OSMOCOM_PYSIM_DIR`.

---

## 5. User interface

### 5.1 Navigation

| Page | Route | Description |
|------|-------|-------------|
| Dashboard | `/` | Status overview, quick actions |
| Read Card | `/#read` | Read physical USIM |
| Program Card | `/#program` | Write USIM from UE profile |
| UE Profiles | `/#profiles` | Table of nrue1..10 vs Open5GS |
| Settings | `/#settings` | Paths, reader defaults |

### 5.2 Global chrome

- **Header brand:** `GIGALANE` + subtitle `USIM Manager · Private 5G Lab`
- **Status pills (top-right):** pcscd, reader, card inserted
- **Footer:** `open5g-ran-core` reference, version

### 5.3 Dashboard

**Status cards:**

| Card | Content |
|------|---------|
| Provider | GIGALANE |
| PLMN | 001 / 01 |
| Active UE | UE #N + IMSI |
| Session | DNN `internet`, SST `1` |

**Quick actions:** Read Card · Program Card · Compare with profile

**Open5GS reminder:** link to WebUI `:9999`, subscriber fields to copy.

### 5.4 Read Card

**Inputs:**

| Field | Type | Default |
|-------|------|---------|
| Reader port | select | `0` |

**Actions:** Read Card

**Output table:**

| Field | Notes |
|-------|-------|
| ICCID | From card |
| IMSI | 15 digits |
| Ki | Masked by default, reveal toggle |
| OPc | Masked by default, reveal toggle |
| Card type | e.g. sysmoUSIM-SJS1 |
| ATR | Hex string |

**Activity log:** scrollable console (pySim output).

**Compare panel (optional):** side-by-side card vs selected UE profile (match/mismatch badges).

### 5.5 Program Card

**Inputs:**

| Field | Source | Editable |
|-------|--------|----------|
| UE profile | `nrue{N}.uicc.conf` | select 1–10 |
| Provider name | fixed | **GIGALANE** (readonly) |
| MCC / MNC | `usim.conf` / IMSI | readonly |
| IMSI | UE profile | readonly |
| Ki | UE profile | editable (password field) |
| OPc | UE profile | editable (password field) |
| DNN | UE profile | readonly (`internet`) |
| S-NSSAI SST | UE profile | readonly (`1`) |
| Reader port | `usim.conf` | select |
| ICCID | optional | empty = auto-generate |
| Card type | `usim.conf` | auto / sysmoUSIM-SJS1 |
| ADM PIN | user entry | **required**, never stored on disk |

**Actions:**

| Button | Behavior |
|--------|----------|
| Dry Run | Show equivalent `pySim-prog.py` command, no card write |
| Program Card | Confirm dialog → background job → optional verify read |
| Verify after program | checkbox (default on) |

**Program log:** live output via polling or WebSocket.

### 5.6 UE Profiles

Table of all `nrue1` … `nrue10`:

| Column | Content |
|--------|---------|
| UE | 1–10 |
| IMSI | From uicc.conf |
| DNN | internet |
| SST | 1 |
| Open5GS | Manual status badge (Add in WebUI / OK) |
| Action | “Use” → pre-fill Program page |

Export: **Open5GS subscriber JSON** snippet for WebUI copy-paste.

### 5.7 Settings

| Setting | Description |
|---------|-------------|
| pySim root | `sources/osmocom-pysim` |
| USIM config path | `configs/nrue/usim.conf` |
| UE profile pattern | `configs/nrue/nrue{N}.uicc.conf` |
| Default reader port | from `usim.conf` |
| Bind address | `127.0.0.1` (readonly) |
| Port | `8088` |

ADM PIN is **not** persisted in settings.

---

## 6. REST API

Base URL: `http://127.0.0.1:8088/api`

### 6.1 Health and readers

```
GET  /health
     → { pcscd: bool, reader: bool, card_inserted: bool, pysim_ready: bool }

GET  /readers
     → [{ port: 0, name: "OMNIKEY 3x21 Smart Card Reader" }]

GET  /card/status?port=0
     → { inserted: bool, atr: string | null }
```

### 6.2 Profiles

```
GET  /profiles
     → [{ ue_id, imsi, ki, opc, dnn, nssai_sst, config_path }]

GET  /profiles/{ue_id}
     → single profile + open5gs_checklist

GET  /config/usim
     → parsed usim.conf as JSON

PUT  /config/usim
     → save usim.conf (no ADM field)
```

### 6.3 Card operations

```
POST /card/read
     Body: { "port": 0 }
     → { iccid, imsi, ki, opc, card_type, atr, log }

POST /card/compare
     Body: { "port": 0, "ue_id": 1 }
     → { matches: [{ field, card, expected, ok }] }

POST /card/program
     Body: {
       "ue_id": 1,
       "port": 0,
       "adm_pin": "...",
       "provider_name": "GIGALANE",
       "verify": true,
       "dry_run": false
     }
     → { ok, log, verify_result? }

WS   /jobs/{job_id}/stream
     → live stdout/stderr from program job
```

### 6.4 pySim-prog mapping

Web `POST /card/program` maps to osmocom `pySim-prog.py` arguments:

| Web field | pySim flag |
|-----------|------------|
| provider_name | `-n GIGALANE` |
| imsi | `-i` |
| mcc | `-x` |
| mnc | `-y` |
| mnc_len | `--mnclen` |
| ki | `-k` |
| opc | `-o` |
| iccid | `-s` (optional) |
| adm_pin | `-a` |
| port | `-p` |
| card_type | `-t` (if not auto) |

---

## 7. Branding — GIGALANE

| Element | Specification |
|---------|---------------|
| Primary | Navy `#0B1F3A` |
| Accent | Teal `#00A3B5` |
| Background | Dark `#0F1419` |
| Surface | `#1A2332` |
| Success | `#22C55E` |
| Warning | `#F59E0B` |
| Error | `#EF4444` |
| Monospace fields | IMSI, Ki, OPc, ICCID, ATR |
| Card operator name | **GIGALANE** (pySim `-n`) |
| Page title | `GIGALANE USIM Manager` |

Style: operator NOC / lab tool — clean tables, status badges, minimal decoration.

---

## 8. Security

| Topic | Policy |
|-------|--------|
| Bind address | **127.0.0.1 only** by default |
| ADM PIN | Session memory or per-request only; never write to `usim.conf` or logs |
| Ki / OPc | Mask in UI; full values only on program/export with confirmation |
| Authentication | Optional HTTP basic auth or API token for shared lab hosts (phase 2) |
| Audit log | `logs/gigalane-usim.log` — timestamp, action, IMSI; no secrets |
| HTTPS | Optional reverse proxy (nginx) for remote access |

---

## 9. Integration with existing CLI scripts

| CLI | Web equivalent |
|-----|----------------|
| `read_usim.sh` | Dashboard → Read Card |
| `read_usim.sh --setup-only` | Server startup checks venv + pyscard |
| `config_usim.sh --ue N` | Program Card with UE #N |
| `config_usim.sh --dry-run` | Dry Run button |
| `config_usim.sh --read-only` | Read Card only |
| `fetch_osmocom_pysim.sh` | Install/setup prerequisite (manual or health warning) |

Optional launcher (future):

```bash
# scripts/nrue/pysim/start_usim_web.sh
exec "$REPO_ROOT/sources/osmocom-pysim/web/run.sh"
```

---

## 10. Implementation phases

| Phase | Scope | Deliverable |
|-------|-------|-------------|
| **1** | Scaffold + static UI | `web/` tree, CSS, HTML, health API |
| **2** | Read card | pySim read service, reader status |
| **3** | Program card | pySim-prog service, dry-run, verify |
| **4** | Profiles + Open5GS | Load nrueN, compare, subscriber export |
| **5** | Polish | WebSocket logs, auth, audit log |

---

## 11. Run procedure (planned)

```bash
cd ~/latuan/e2e/open5g-ran-core/sources/osmocom-pysim
source .venv/bin/activate
pip install -r web/requirements.txt
./web/run.sh
# → http://127.0.0.1:8088
```

Prerequisites:

```bash
sudo systemctl enable --now pcscd
# Reader + card inserted
# configs/nrue/usim.conf — set paths; ADM entered in UI only
```

Post-program workflow:

1. Open GIGALANE USIM Manager → verify IMSI/K/OPc on card.
2. Open Open5GS WebUI → add subscriber with same values.
3. Run OAI NR-UE or insert card in UE device → attach test.

---

## 12. Open questions

| # | Question | Default assumption |
|---|----------|-------------------|
| 1 | Open5GS WebUI API integration? | Manual subscriber entry; export JSON only |
| 2 | Store ADM in OS keyring? | No; prompt each program |
| 3 | Multi-user / remote access? | Localhost only in v1 |
| 4 | Upstream osmocom merge? | Keep `web/` as local GIGALANE extension |

---

## 13. References

- Project README: `open5g-ran-core/README.md` — Matching configuration section
- USIM config: `configs/nrue/usim.conf`
- UE profiles: `configs/nrue/nrue*.uicc.conf`
- CLI tools: `scripts/nrue/pysim/read_usim.sh`, `config_usim.sh`
- osmocom pySim: `sources/osmocom-pysim/pySim-read.py`, `pySim-prog.py`
- Open5GS tutorial (USIM): `sources/open5gs-v2.7.6/docs/_docs/tutorial/01-your-first-lte.md`

---

*Document version: 1.0 — GIGALANE USIM Manager web design for open5g-ran-core.*
