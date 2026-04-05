# WebLocalNetMon

> A browser-based LocoNet traffic monitor — a web conversion of the original [LocoNetMon](https://github.com/MikeErvin/LocoNetMon) Windows desktop application.

![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Framework](https://img.shields.io/badge/ASP.NET%20Core-8.0-purple)
![UI](https://img.shields.io/badge/UI-Blazor%20Server-blueviolet)
![Language](https://img.shields.io/badge/language-C%23-green)

---

## What is WebLocalNetMon?

WebLocalNetMon connects to a LocoNet serial interface on the host PC and streams decoded LocoNet packets to any browser on the local network in real time. It preserves all the functionality of the original WinForms application — live capture, filtering, packet decoding, capture file save/load, and Pattern Packet Verification — in a browser-based interface backed by an ASP.NET Core Blazor Server host.

---

## Wiki Pages

| Page | Description |
|:---|:---|
| [[Architecture]] | System design, component layout, and data flow |
| [[Usage]] | How to run the app and use each feature |

---

## Quick Start

1. Install the **.NET 8 SDK** (via VS 2022 → ".NET desktop development" workload, or `winget install Microsoft.DotNet.SDK.8`).
2. Clone the repo and `cd` into `WebLocalNetMon`.
3. Run `dotnet run`.
4. Open **http://localhost:5000** in any browser on the same machine.

See [[Usage]] for full details.
