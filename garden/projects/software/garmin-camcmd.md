---
title: "CamCommand: Garmin to Lumix BLE Camera Remote"
tags:
  - software
  - garmin
  - ble
  - hardware
  - wip
---

# CamCommand (`camcmd`)

> *Status: Protocol Verified — Direct Watch BLE Blocked on Upstream Garmin Bug [`CIQQA-4786`](https://forums.garmin.com/developer/connect-iq/i/bug-reports/fenix-8-ble-scan-never-returns-advertisements-from-peripherals-using-a-resolvable-private-address); Hybrid iOS Relay Built*

![[garmin-camcmd-launcher-icon.png]]
*CamCommand Garmin Connect IQ application icon for Instinct 3 Solar.*

**CamCommand** is a custom Garmin Connect IQ application for the **Garmin Instinct 3 Solar (45mm)** designed to provide direct, phone-free Bluetooth Low Energy (BLE) remote control and 1 Hz GPS geotagging for a **Panasonic Lumix DC-G95 (`G95D`)** mirrorless camera.

---

## Current Status & What We're Waiting On

### 1. Lumix G95 BLE Protocol: 100% Cracked & Verified
Using a Makerdiary nRF52840 BLE hardware sniffer and a standalone Python (`bleak`) test harness, we fully mapped the Lumix G95 GATT table and proved that a third-party BLE central can authenticate and control the camera **without Wi-Fi**:
- **3-step BLE handshake**: Write `MEI0` token to `8D08A420` → write `"iPhone"` piggyback name to `CD7A71A0` → read 4-byte XOR key from `03E23A31`.
- **Verified controls**: Still photo shutter (`0x04`/`0x05`) and video record toggle (`0x06`/`0x07`) on `7BE5FD56` work reliably from both macOS (`bleak`) and iPhone (`CoreBluetooth`).

### 2. Direct Watch-to-Camera BLE: Blocked on Garmin Bug `CIQQA-4786`
Simultaneous over-the-air nRF52840 packet sniffing and watch logging proved that **direct watch scanning is blocked by an upstream Garmin firmware bug**, not our protocol implementation:
- **Open Garmin Ticket:** [CIQQA-4786 — BLE scan never returns advertisements from peripherals using a Resolvable Private Address](https://forums.garmin.com/developer/connect-iq/i/bug-reports/fenix-8-ble-scan-never-returns-advertisements-from-peripherals-using-a-resolvable-private-address)
- **Root Cause:** The Lumix G95 *always* advertises using an unbonded **Resolvable Private Address (RPA, `TxAdd=1`, top bits `0b01`)**. On the Instinct 3 Solar (Firmware `15.19`, Connect IQ `6.0.2`), the watch's BLE controller privacy filter silently discards 100% of advertisements from unbonded RPAs before `BleDelegate.onScanResults()` is ever called (while Public, Static Random `0b11`, and bonded iPhone RPA packets pass through normally).
- **What We're Waiting On:** A Garmin Connect IQ / Instinct 3 Solar firmware update (`> 15.19`) resolving `CIQQA-4786` so unbonded RPA advertisements reach Connect IQ apps. Once Garmin ships that fix, the direct phone-free BLE code already in `CamCommand` can be re-tested immediately.

### 3. Active Workaround: Hybrid iOS Relay (`Toybox.Communications`)
While waiting on Garmin, we built a native SwiftUI iOS companion app (`CamCommandCompanion` using `CoreBluetooth` + `ConnectIQ.xcframework` v1.8.0) that bridges `Toybox.Communications` commands from the Instinct 3 Solar to the Lumix G95 (while keeping direct watch BLE scanning active in hybrid mode):
- **Done:** iPhone ↔ Lumix G95 BLE connection, photo shutter, and video record toggle are verified on hardware.
- **Next Test Pass:** Re-sign and install the latest iOS companion build via Xcode (free Apple ID certs expire every 7 days), sideload the updated `.prg` to the watch, and verify the latest `ConnectIQ.xcframework` handshake fixes (waiting for `deviceCharacteristicsDiscovered` before TX, deterministic `storeUuid`, and half-duplex BLE collision guard).

---

## The Vision

When shooting outdoors or vlogging, taking out an iPhone to trigger camera record or wait for the clunky Panasonic Image App to sync is slow and cumbersome.

The goal of `camcmd` is to let the Garmin Instinct 3 Solar act as an always-accessible wrist remote:
- **`[START]` button**: Start / stop video recording with wrist haptic confirmation.
- **Photo Shutter**: Single shutter release with focus lock.
- **1 Hz GPS Geotagging**: Continuously stream watch GPS coordinates directly into the camera's EXIF metadata stream via BLE (`DAFF1BC0`).
- **Zero Phone Dependency**: Connects directly between the watch and the camera over BLE once Garmin resolves `CIQQA-4786` (with an optional iOS relay bridge in the meantime, plus planned Stage 2 Blackmagic Camera control).

---

## Reverse-Engineering Findings & Fixes

Panasonic cameras use a proprietary, undocumented BLE GATT handshake that expects the official Panasonic Image App on iOS/Android. Reverse-engineering this with a hardware BLE sniffer uncovered several key quirks:

### 1. Sequential `registerProfile()` Chaining
Calling `BluetoothLowEnergy.registerProfile()` multiple times synchronously in Connect IQ causes profile registration to fail silently. Chaining the 3 Lumix services sequentially inside `onProfileRegister()` resolved service discovery.

### 2. `37701B80` (`0x011C`) Is Notify-Only with No CCCD
Live GATT introspection proved `37701B80` has property **`Notify` ONLY** and **no `0x2902` CCCD descriptor**. Attempting to read it returns `ATT Error 0x02 (Read Not Permitted)`, and registering a CCCD in Connect IQ breaks profile matching. The camera automatically pushes `0x01` (Ready) ~30 ms after receiving `"iPhone"` on `CD7A71A0`.

### 3. Power-OFF Remote Wake Mode (`0x06`) vs. Standby (`0x00`)
When switched off, the G95 still advertises in Power-OFF Remote Wake Mode (`Mode = 0x06`) and rotates its Random BLE MAC address when powered back on (`Mode = 0x00`). Both scanner and sniffer must filter out `Mode = 0x06`.

---

## Tech Stack & Tooling

- **Target Hardware**: Garmin Instinct 3 Solar (45mm, FW `15.19` / CIQ `6.0.2`) & Panasonic Lumix DC-G95
- **Watch App**: Monkey C (Garmin Connect IQ SDK `9.2.0`)
- **iOS Relay App**: Swift / SwiftUI, `CoreBluetooth`, Garmin `ConnectIQ.xcframework` v1.8.0
- **Protocol**: Bluetooth Low Energy (GATT custom services: `054AC620`, `1D74AFE0`, `7BE5FAAE`)
- **Analysis Tools**: Makerdiary nRF52840 BLE Sniffer, Wireshark, Python `bleak` harness, OpenMTP sideloading

---

## Interconnected Notes

- [[projects/vlog/filming-gear|Filming Gear]] — Lumix G95 camera hardware and filming setup.
