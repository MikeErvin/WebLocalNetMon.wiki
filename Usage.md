# Usage

## Table of Contents

- [Requirements](#requirements)
- [Running the App](#running-the-app)
- [Setup Tab](#setup-tab)
- [Capture Filters Tab](#capture-filters-tab)
- [Display Filters Tab](#display-filters-tab)
- [Display Tab — Live Capture](#display-tab--live-capture)
- [Display Tab — Packet Detail](#display-tab--packet-detail)
- [Loading and Rescanning a Capture File](#loading-and-rescanning-a-capture-file)
- [Pattern Packet Verification (PPV)](#pattern-packet-verification-ppv)
- [Capture File Format](#capture-file-format)

---

## Requirements

| Requirement | Details |
|:---|:---|
| .NET 8 SDK | Install via VS 2022 ".NET desktop development" workload, or `winget install Microsoft.DotNet.SDK.8` |
| LocoNet Interface | Digitrax PR3, PR4, or any compatible USB-to-LocoNet adapter (appears as a COM port) |
| Browser | Any modern browser on the same machine or local network |

---

## Running the App

```
cd C:\Users\mikee\source\repos\WebLocalNetMon
dotnet run
```

Then open **http://localhost:5000** in your browser.

The app will also open the browser automatically if launched from Visual Studio 2022 (`F5`).

> **Note:** The app must run on the PC that has the LocoNet interface plugged in, since serial port access happens on the server. Other devices on the local network can connect to the browser UI by navigating to `http://<host-ip>:5000`.

---

## Setup Tab

The Setup tab is the starting point on every launch.

### Serial Port Configuration

| Control | Description |
|:---|:---|
| **LocoNet COM Port** | Select the COM port your LocoNet interface is connected to |
| **Baud Rate** | Typically `57600` for LocoNet |
| **DCC COM Port** | Optional second port for a DCC command station |
| **Refresh Ports** | Re-scans available COM ports (useful if you plug in the interface after launch) |
| **Start** | Opens the selected COM port and begins receiving packets |
| **Pause** | Closes the COM port without clearing the capture window |
| **Save Settings** | Writes current port/baud selections back to `appsettings.json` |

### Statistics

Displays live counters updated every second:

- **Status** — Running (green) / Stopped (grey)
- **Packets Received** — total valid packets since Start
- **Bytes Received** — total raw bytes received
- **Checksum Errors** — packets discarded due to invalid XOR checksum

### Capture File

| Control | Description |
|:---|:---|
| **Open New Capture File** | Starts buffering packets in memory for download |
| **Close Capture File** | Stops buffering |
| **Download Capture** | Downloads the buffered packets as a `.loc` file |
| **Load Capture File** | Upload a previously saved `.loc` file to replay in the Display tab |

---

## Capture Filters Tab

Controls which packets are **counted, saved to file, and passed to PPV**. Packets that don't pass the capture filter are silently discarded before they reach any other part of the application.

### Include Filters

Check the opcodes you want to capture. Check **ALL** to capture everything (default).

| Checkbox | OpCode | Description |
|:---|:---:|:---|
| ALL | — | Capture all opcodes |
| B0 | `0xB0` | Switch request |
| B1 | `0xB1` | Turnout sensor state |
| B2 | `0xB2` | General sensor input |
| B4 | `0xB4` | Long acknowledge |
| B5 | `0xB5` | Slot sound/state |
| BB | `0xBB` | Request slot data |
| BF | `0xBF` | Request loco address |
| E5 | `0xE5` | Peer-to-peer move |
| E7 | `0xE7` | Slot data return |
| EE/EF | `0xEE/0xEF` | Write/read slot data |

### Exclude Filters

- **Exclude A0** — Silently drops `0xA0` (Set Slot Speed) packets. Useful to suppress high-frequency speed updates from cluttering the capture.

### I-Bit Option

- **Use I-Bit for B2 Address** — When checked, includes the sensor "I" bit in the address calculation for `0xB2` packets, giving a full input address. When unchecked, uses the simpler two-byte address.

---

## Display Filters Tab

Controls which captured packets are **shown in the capture window**. This filter is applied independently of the capture filter — packets can be captured to file but hidden from the display, and vice versa.

### Opcode Filters

Same opcode checkboxes as the Capture Filters tab. Check **ALL** to show everything.

### Address Filters

Up to **8 address slots**. Enable a slot with its checkbox and enter a destination address. Only packets whose decoded destination address matches one of the enabled slots will be shown.

- Useful for focusing on a specific turnout, sensor range, or loco slot.
- Click **Clear Addresses** to reset all slots to 0 and uncheck them.
- Click **Clear Filters** to reset opcodes back to ALL.

---

## Display Tab — Live Capture

The Display tab shows the packet capture window (top 70%) and the detail pane (bottom 30%).

### Capture Window Columns

| Column | Color | Description |
|:---|:---|:---|
| **Packet #** | Orange | Sequential packet count since Start |
| **Timestamp** | Black | Date and time the packet was received |
| **Address** | Red | Decoded destination address (blank if unknown) |
| **Status** | Green | Short human-readable status (e.g. `SetSpeed`, `thrown`, `EmrgSTOP`) |
| **Hex** | Blue/Red | Raw packet bytes in hex; red indicates a packet error |

### Controls

- **Clear** — Clears the capture window display (does not affect the capture file).
- Click any row to decode that packet in the Detail Pane below.
- Use the **Up/Down arrow keys** to move the selection between rows.

---

## Display Tab — Packet Detail

Clicking a row in the capture window populates the detail pane with a full human-readable breakdown of that packet, including:

- Opcode name and description
- Switch address and thrown/closed state
- Loco slot number, address, speed, direction
- Function bits F0–F8
- Consist status (free, top, mid, sub-member)
- Decoder type and speed step mode
- Slot busy/active/idle/free state
- Device ID
- Global power on/off and emergency stop

---

## Loading and Rescanning a Capture File

1. Go to the **Setup** tab.
2. Under **Capture File**, use the **Load Capture File** input to upload a `.loc` file.
3. The file is replayed through the current **Display Filters** and the app switches automatically to the **Display** tab.
4. To re-analyze with different filters: adjust the Display Filters tab, then re-upload the same file — this is the "Rescan" equivalent.

> `.loc` files saved by the original LocoNetMon desktop application are fully compatible.

---

## Pattern Packet Verification (PPV)

The PPV feature validates that a specific sequence of LocoNet packets arrives in the correct order and within expected time windows. It is useful for testing automation scripts, DCC accessory decoder sequences, or verifying that a series of layout events fires correctly.

### Defining Patterns

Go to the **PPV** tab. The pattern table has up to **20 rows**, each defining one expected packet:

| Field | Description |
|:---|:---|
| **OpCode** | Expected opcode in hex (e.g. `B2`) — case insensitive |
| **Address** | Expected destination address |
| **On/Off** | Expected sensor or switch state (checked = On/Closed) |
| **Duration (s)** | Maximum seconds allowed since the previous match (0 = no limit) |

The first pattern's duration is typically set to `0` (no timeout for the trigger packet).

### Running Verification

1. Click **Start**. The `Current ->` label highlights the pattern step being waited for.
2. As live LocoNet traffic arrives, each packet is checked:
   - **Match** — logged in blue to the summary; pointer advances to next pattern.
   - **Out-of-order match** — logged in red as a **Pattern Mismatch**.
   - **Duration exceeded** — logged in red as a **Duration Error**.
3. If **Stop on Mismatch** is checked, verification halts automatically on any error.
4. Click **Stop** to end verification manually.
5. Click **Clear Summary** to clear the results log.
6. Click **Clear Patterns** to reset all 20 pattern rows.

### Saving and Loading Pattern Files

- **Save Patterns** — downloads the current pattern table as a `.ppv` file.
- **Load Patterns** — uploads a previously saved `.ppv` file and populates the table.

---

## Capture File Format

`.loc` files are binary and fully compatible with the original LocoNetMon desktop application.

| Field | .NET Type | Description |
|:---|:---|:---|
| Version | `string` | Length-prefixed version string (e.g. `"1.3"`) |
| *(repeated per packet)* | | |
| Timestamp | `Int64` | `DateTime.ToBinary()` ticks |
| Packet length | `Int32` | Number of bytes in the packet |
| Packet bytes | `byte[]` | Raw LocoNet packet bytes |

> Files written by a different version of LocoNetMon will show an incompatibility warning when loaded.

---

*Back to [[Home]]*
