# QR Coil Tracking with a Virtual S7 PLC

## 📌 Project Overview

In this project, operators needed to see every detail of each coil (coil number, thickness, width, batch and more) on the WinCC SCADA screens as the coil moved along the production line. The data was available in a QR code on each coil, but the production PLC had little free memory and its program could not be changed safely. Using Node-RED, I built a pipeline that receives each QR scan, stores the full coil record, and writes only the three values the PLC needs to run (thickness, width and batch). I then created a **virtual S7 PLC** that mirrors the real PLC's coil queue slot by slot, filling each slot with the full record of the coil that occupies it. WinCC connects to the virtual PLC like any other S7 station, so operators see all coil data at each position on the line without any change to the production PLC's memory.

## ⚙️ Key Engineering Challenges Solved

* **PLC Memory Constraint:** Kept the production PLC untouched beyond three tags. The full QR record lives in Node-RED, and only the values needed for line control are written to the PLC.
* **Queue Mirroring:** Read the real PLC's 10-slot coil queue on every change and re-mapped each slot to its full coil record, so virtual DB1 row *r* always matches PLC queue slot *r*.
* **Self-Healing Sync:** Added a full resync every 10 seconds on top of change-driven updates, so the virtual PLC never drifts from the real queue after a restart, a missed event or a network glitch.
* **Virtual S7 Station for SCADA:** Exposed the data as a standard S7 data block (DB1), so WinCC reads it with a normal S7 connection, no custom driver needed. A live `/db1` web view makes it easy to check exactly what WinCC should see.
* **Hardware-Free Testing:** Built test inject nodes that simulate scans of sample coils, so the full chain (scan → PLC → virtual PLC → WinCC) can be tested without a scanner on site.

## 🔄 Node-RED Flow Design

### 1. QR Scan Ingestion & PLC Write

![QR Flow](screenshots/flow.png)

Scans arrive as JSON on an HTTP endpoint (`POST /scan-qr`) and are acknowledged immediately. *Function 1* parses the QR content, stores every field in a coil store keyed by coil number, and sends three keys (thickness, width, batch) to the main PLC through an S7 write node.

### 2. Queue Mirror to the Virtual PLC

An S7 read node watches the main PLC's coil queue, and a 10-second resync re-sends the whole queue. For each slot, the flow looks up the coil's full record and posts it as one row to the virtual PLC's DB1 over HTTP.

### 3. Virtual PLC DB1 Live View

![Virtual PLC DB1](screenshots/db1-view.png)

The virtual S7 server listens on the standard S7 port (102, rack 0 / slot 2) and holds a 1600-byte DB1: **10 rows of 160 bytes**, one per queue slot (row *r* starts at DBB (r−1)×160). A browser page shows DB1 live, refreshing every 2 seconds, with empty rows greyed out; the same data is available as JSON at `/db1.json`.

| Field | Offset | Type |
| --- | --- | --- |
| Batch | +0 | STRING[10] |
| Thk | +12 | REAL |
| Width | +16 | INT |
| Weight | +18 | REAL |
| Zinc | +22 | REAL |
| InnerDia | +26 | INT |
| OuterDia | +28 | INT |
| Date | +30 | STRING[10] |
| MatCode | +42 | STRING[8] |
| Grade | +52 | STRING[10] |
| Edge | +64 | STRING[4] |
| VendorGrade | +70 | STRING[10] |
| CustGrade | +82 | STRING[10] |
| OrderNo | +94 | STRING[12] |
| HeatNo | +108 | STRING[12] |
| Customer | +122 | STRING[34] |

### 4. WinCC Operator Screen

![WinCC Screen](screenshots/wincc.png)

WinCC reads DB1 from the virtual PLC through a standard S7 connection and shows every field of every coil at its current position on the line. The coil tracking screen has:

* **Active entry and exit coil panels** with the full record of the mother coil (batch, thickness, width, weight, customer, material, edge, grades, zinc, order and heat numbers, diameters, date).
* **Weld tracking zones** following each weld through the line.
* **The entry queue** (coils 1–5, with a page for coils 6–10), each row showing its coil's data, plus UP / DN / PULL / DEL buttons for managing the queue.
* A switch between card view and table view, and an AUTO / MANUAL mode.

## 🚀 Getting Started

### 1. Virtual S7 PLC

WinCC's S7 driver always uses TCP port **102**, and on a PC with WinCC or STEP 7 installed, the Siemens service `s7oiehsx64` already holds that port. Run the virtual PLC on a **separate device** where port 102 is free (for example an industrial edge device or a small PC).

```bash
npm install          # installs node-snap7 (Snap7 is compiled if no prebuilt binary matches)
npm start            # S7 on :102 (rack 0 / slot 2), HTTP bridge on 0.0.0.0:1881
npm test             # second window: writes a coil into DB1 over HTTP and reads it back over S7
```

On Windows you can also double-click `run-virtual-plc.bat`. Open the firewall once (admin PowerShell):

```powershell
New-NetFirewallRule -DisplayName "Virtual S7 PLC" -Direction Inbound -Protocol TCP -LocalPort 102,1881 -Action Allow
```

| Option | Effect |
| --- | --- |
| `node server.js <ip>` | Listen for S7 on one IP only |
| `--s7port=<n>` | Use another S7 port (for tests; WinCC needs 102) |
| `--http=<host>:<port>` | Move the HTTP bridge |
| `--verbose` | Print every read and write an HMI sends |
| `--wire` | Decode every S7 message in both directions (for HMIs that show bad or uncertain values) |
| `--no-cyclic` | Tell the HMI that cyclic reads are not supported, so it falls back to normal reads |

DB1 lives only in the server's memory. After a restart it is empty until the flow's 10-second resync refills it.

**Run as a service on a SIMATIC IOT2050 (Debian):** copy the folder to the device and run `sudo sh deploy/install-iot2050.sh`. It installs the `virtual-s7-plc` systemd service, which starts on every boot and restarts on failure.

### 2. Writing rows from Node-RED

Any client can fill DB1 by posting one row at a time to the HTTP bridge (in this project, an `http request` node with method POST):

```http
POST http://<virtual-plc-host>:1881/update
Content-Type: application/json

{ "row": 1, "record": { "batch": "50401", "thk": 0.45, "width": 1220, "customerFull": "..." } }
```

`row` is 1–10; the `record` keys are listed in `layout.js`. Send `"record": null` to clear a row.

### 3. WinCC

- Add an S7 connection to the virtual PLC: *SIMATIC S7 300/400*, Ethernet, the virtual PLC device's IP, rack 0, slot 2.
- Create one tag per field and row at `DB1` + `(row − 1) × 160` + the field's offset (see the DB1 layout above).
- **WinCC 7.5:** in the S7 channel, untick **"Use cyclic read services in the AS"**. The virtual PLC doesn't support cyclic services.

## 🛠️ Tech Stack & Protocols

* **Edge Runtime:** Node-RED
* **Industrial Hardware & Software:** Siemens S7 PLC, Virtual S7 PLC (software S7 server), Siemens WinCC 7.5, QR scanners
* **Protocols:** Siemens S7 (ISO-on-TCP, port 102), HTTP / REST, JSON
* **Virtual PLC:** Node.js, [Snap7](https://snap7.sourceforge.net/) through [node-snap7](https://github.com/mathiask88/node-snap7), systemd (SIMATIC IOT2050)
