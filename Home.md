Setup guide for running [MeshCore](https://github.com/meshcore-dev/MeshCore) on a **Dragino LoRa GPS HAT** (SX1276, 915MHz, L80 GPS) paired with an **ESP32-S3-DevKitC-1-N16R8**.

## Pages

| Page | What it covers |
|---|---|
| [1. Hardware and Wiring](1.-Hardware-and-Wiring) | Parts list, choosing a build, carrier PCB, jumper-wire pin mapping |
| [2. Firmware Setup](2.-Firmware-Setup) | Installing PlatformIO, cloning MeshCore, adding this project's board variant |
| [3. Flashing and Node Roles](3.-Flashing-and-Node-Roles) | Build and flash commands, Repeater, Companion Radio (BLE), Companion Radio (USB) |
| [4. Troubleshooting](4.-Troubleshooting) | Common errors and fixes, hardware gotchas |

## Two Builds

| Build | Hardware | Node Roles | Firmware Folder |
|---|---|---|---|
| **Full Node** | Carrier PCB (or jumpers) with LoRa, GPS, SSD1306 OLED, button, and buzzer | Repeater, Companion (BLE), Companion (USB) | [`firmware/full_node`](https://github.com/SethHibpshman/Dragino-LoRa-RPi-Hat-ESP32-S3-Retrofit/tree/main/firmware/full_node) |
| **LoRa Only** | Dragino HAT jumper-wired to the ESP32-S3, nothing else | Repeater, Companion (BLE) | [`firmware/lora_only`](https://github.com/SethHibpshman/Dragino-LoRa-RPi-Hat-ESP32-S3-Retrofit/tree/main/firmware/lora_only) |

If you're not sure, build the **Full Node**. The LoRa-only build was the first proof of concept and is the quickest way to confirm the radio works.

## Node Roles at a Glance

| Role | Connectivity | Use Case |
|---|---|---|
| **Repeater** | None (headless) | Deploy high, leave powered, extends mesh range, beacons GPS |
| **Companion Radio (BLE)** | Bluetooth to phone | Carry with you, pairs with the MeshCore app |
| **Companion Radio (USB)** | Wired serial | Same as BLE, but plugs into a PC or SBC instead of pairing |

> **Critical:** Always connect the 915MHz antenna to the Dragino's LoRa SMA connector **before** powering on. Transmitting without an antenna can permanently damage the SX1276.

_Built and tested June 2026 with MeshCore, PlatformIO espressif32@6.11.0, RadioLib 7.7.1, ESP32-S3-DevKitC-1-N16R8, and Dragino LoRa GPS HAT v1.0. USB companion option added July 2026._
