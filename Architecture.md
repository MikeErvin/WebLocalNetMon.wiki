# Architecture

## Overview

WebLocalNetMon is an **ASP.NET Core 8 Blazor Server** application. All business logic — serial port access, packet parsing, filtering, and file I/O — runs on the server. The browser receives rendered HTML updates over a persistent SignalR WebSocket connection managed automatically by the Blazor runtime.

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser                              │
│   Bootstrap 5 UI  ◄──── SignalR WebSocket ────►  Blazor     │
└─────────────────────────────────────────────────────────────┘
                                │
                    ASP.NET Core 8 Host
                                │
         ┌──────────────────────┼──────────────────────┐
         │                      │                      │
   SerialPortService     CaptureFileService       PpvService
         │                      │                      │
   PacketParserService    FilterService         SettingsService
         │
   PacketDecoderService
         │
   COM Port (Hardware)
```

---

## Technology Stack

| Layer | Technology |
|:---|:---|
| Host | ASP.NET Core 8 Kestrel |
| UI Framework | Blazor Server (Interactive Server render mode) |
| Real-time transport | SignalR WebSocket (built into Blazor Server) |
| Styling | Bootstrap 5.3 (CDN) |
| Serial port | `System.IO.Ports` 8.0.0 NuGet package |
| Settings persistence | `appsettings.json` via `System.Text.Json` |
| File I/O | `BinaryWriter` / `BinaryReader` (compatible with `.loc` format from LocoNetMon) |

---

## Project Structure

```
WebLocalNetMon/
│
├── Program.cs                      # App startup, DI registration, minimal API
├── appsettings.json                # Default settings (COM ports, baud rate)
├── _Imports.razor                  # Global Razor using statements
├── WebLocalNetMon.csproj
│
├── Models/
│   ├── LocoNetPacket.cs            # Decoded packet data transfer object
│   ├── CaptureFilter.cs            # Include/exclude filter state
│   ├── DisplayFilter.cs            # Opcode + address display filter state
│   ├── PpvPattern.cs               # One row of the PPV pattern table
│   ├── PpvState.cs                 # PPV runtime state and summary entries
│   └── AppSettings.cs              # Strongly-typed settings model
│
├── Services/
│   ├── SerialPortService           # Owns SerialPort, fires PacketReceived events
│   ├── PacketParserService         # Checksum validation, packet length, hex formatting
│   ├── PacketDecoderService        # Opcode decode → summary columns + detail view
│   ├── FilterService               # Capture and display filter evaluation
│   ├── CaptureFileService          # .loc binary file read/write
│   ├── PpvService                  # Pattern Packet Verification engine
│   └── SettingsService             # Reads/writes appsettings.json
│
├── Components/
│   ├── App.razor                   # HTML shell, Bootstrap CDN links, Blazor script
│   ├── Routes.razor                # Blazor router
│   ├── _Imports.razor
│   ├── Layout/
│   │   ├── MainLayout.razor        # Top navbar + @Body
│   │   └── NavMenu.razor
│   ├── Pages/
│   │   └── Home.razor              # Main page (@page "/") — tab host
│   └── Shared/
│       ├── SetupTab.razor          # COM port config, Start/Pause, stats, file controls
│       ├── CaptureFiltersTab.razor # Capture include/exclude opcode checkboxes
│       ├── DisplayFiltersTab.razor # Display opcode + address filters
│       ├── CaptureWindow.razor     # Live scrolling packet table
│       ├── DetailPane.razor        # Selected packet decode output
│       └── PpvTab.razor            # Pattern Packet Verification UI
│
├── Properties/
│   └── launchSettings.json         # Dev server URL (http://localhost:5000)
│
└── wwwroot/
    ├── app.css                     # Custom styles
    └── js/
        └── fileHelper.js           # JS interop for browser file download
```

---

## Service Layer

All services are registered as **Singletons** in `Program.cs`. Because the serial port and capture state are shared across all browser connections (this is a single-user local tool), singleton scope is correct. Each service has a matching interface for testability.

### SerialPortService

The highest-level runtime service. Owns the `System.IO.Ports.SerialPort` instance.

```
SerialPort.DataReceived (background thread)
    │
    ▼
Accumulate bytes in internal buffer
    │
    ▼
PacketParserService.TryParseNextPacket()
    │
    ├── Checksum invalid → increment ChecksumErrors, discard
    │
    └── Valid packet
            │
            ├── Increment BytesReceived, PacketsReceived
            ├── Fire PacketReceived event (EventHandler<LocoNetPacket>)
            └── Blazor components call InvokeAsync(StateHasChanged)
```

Configuration: RTS/CTS handshaking, 57600 baud default (configurable in Setup tab).

### PacketParserService

Stateless. Determines packet length from opcode bits D6–D5:

| Bits D6-D5 | Packet Length |
|:---:|:---|
| `0x00` | 2 bytes |
| `0x20` | 4 bytes |
| `0x40` | 6 bytes |
| `0x60` | Variable (length in byte 2) |

Validates checksum: XOR of all bytes must equal `0xFF`.

### PacketDecoderService

Two methods:

- **`DecodePacketSummary(byte[], useIBit)`** — produces the four summary columns shown in the capture window: destination address, status text (e.g. `"SetSpeed"`, `"thrown  "`), and error flag. Operates directly on `byte[]`.

- **`DecodePacketDetail(byte[])`** — returns `List<DecodeEntry>` where each entry has a human-readable string and a Bootstrap CSS class. Used by `DetailPane.razor` to render the full packet breakdown. Replaces the original string-offset parsing approach with direct byte-array operations.

Color mapping from original WinForms to Bootstrap:

| WinForms Color | Bootstrap Class |
|:---|:---|
| `Color.DarkGreen` | `text-success` |
| `Color.Firebrick` | `text-danger` |
| `Color.DarkOrange` | `text-warning` |
| `Color.DarkBlue` | `text-primary` |
| `Color.DarkRed` | `text-danger fw-bold` |
| `Color.Black` | `text-dark` |

### FilterService

Evaluates two independent filter sets:

- **`PassesCaptureFilter`** — controls which packets are counted, written to file, and passed to PPV. Checks the opcode include list and the A0 exclude flag.
- **`PassesDisplayFilter`** — controls which packets appear in the capture window. Checks the opcode list and up to 8 specific destination addresses.

### CaptureFileService

Reads and writes `.loc` binary capture files in a format byte-for-byte compatible with the original LocoNetMon desktop application:

```
[Length-prefixed string]  Version (e.g. "1.3")
  repeated per packet:
  [Int64]  DateTime.ToBinary() timestamp
  [Int32]  Packet byte count
  [bytes]  Raw LocoNet packet bytes
```

Download is served via `GET /api/capture/download` (minimal API in `Program.cs`).
Upload uses the Blazor `<InputFile>` component.

### PpvService

Implements the Pattern Packet Verification engine. Holds `List<PpvPattern>` (up to 20) and `PpvState` (runtime status).

On each incoming packet:
1. Check duration timeout since the last match.
2. Compare against the current expected pattern (opcode + address + on/off).
3. Match → advance pattern pointer, log to summary.
4. Out-of-order match or timeout → log error, optionally stop.

### SettingsService

Reads `appsettings.json` at startup into a strongly-typed `AppSettings` object. Writes changes back to `appsettings.json` using `System.Text.Json.Nodes.JsonNode` (preserving other JSON sections). Replaces the Windows Registry used in the original WinForms app.

---

## Component Architecture

```
Home.razor  (@page "/")
│   Owns: CaptureFilter, DisplayFilter, SelectedPacket
│   Hosts Bootstrap tab control
│
├── SetupTab.razor
│       Injects: ISerialPortService, ISettingsService, ICaptureFileService
│       Raises: OnPacketsLoaded (→ switches to Display tab)
│
├── CaptureFiltersTab.razor
│       Parameter: CaptureFilter (two-way via FilterChanged callback)
│
├── DisplayFiltersTab.razor
│       Parameter: DisplayFilter (two-way via FilterChanged callback)
│
├── [Display tab]
│   ├── CaptureWindow.razor  (70% height)
│   │       Injects: ISerialPortService, IFilterService
│   │       Subscribes to: SerialPortService.PacketReceived
│   │       Raises: PacketSelected EventCallback<LocoNetPacket>
│   │       Uses: <Virtualize> for scroll performance
│   │
│   └── DetailPane.razor  (30% height)
│           Injects: IPacketDecoderService
│           Parameter: SelectedPacket
│
└── PpvTab.razor
        Injects: IPpvService, ISerialPortService, IJSRuntime
        Subscribes to: SerialPortService.PacketReceived
        Handles: pattern table editing, Start/Stop, file load/save
```

---

## Real-Time Data Flow

```
COM Port hardware
    │  bytes arrive
    ▼
SerialPortService.DataReceived()          [background thread]
    │  complete validated packet
    ▼
PacketReceived event fires
    │
    ├──► CaptureWindow.razor
    │       FilterService.PassesDisplayFilter()
    │       → append to display list
    │       → InvokeAsync(StateHasChanged)
    │       → Blazor diffs DOM, sends update over SignalR to browser
    │
    ├──► PpvTab.razor
    │       PpvService.ProcessPacket()
    │       → InvokeAsync(StateHasChanged)
    │
    └──► CaptureFileService.WritePacket()   (if capture file open)
```

---

*Back to [[Home]]*
