# ESP32 Slaves & Standalone Firmwares

Companion firmwares for ESP32 devices that work alongside the Cardputer or run standalone.

## Overview

| Category | Description |
|----------|-------------|
| **Wardriving Slave** | Scan APs on static/hopping channels, forward via ESP-NOW to Wardriving Master |
| **Sniffer Slave** | Capture EAPOL handshakes, forward to Handshake Master |
| **Auto-Deauther** | Continuous deauth, can stimulate EAPOL capture |
| **Evil Twin** | Standalone captive portal + deauth (C5: dual-band) |
| **EvilChatMesh Relay** | ESP-NOW repeater for mesh chat |
| **Portal** | Standalone captive portal with WebUI |
| **NTLM Sniffer** | Capture NTLM hashes, forward via webhook |
| **FindMyEvil** | FindMy/OpenHaystack BLE advertiser |
| **CSI-Beacon** | WiFi CSI transmitter for [CSI Radar](CSI-Radar) presence detection |
| **Serial Deauther** | UART-controlled deauther bridged to Cardputer |

Deploy multiple slaves for better coverage. Static slaves on fixed channels prevent packet loss.

## Generic ESP32 Firmwares (2.4 GHz)

| Firmware | Role | Pairs With | MCU |
|----------|------|-----------|-----|
| `slave_deauth_hopping.ino` | Deauther (hopping) | Optional Sniffer | Any ESP32 |
| `slave_deauth_hopping_atoms3.ino` | Deauther (hopping) | Optional Sniffer | AtomS3 (display) |
| `slave_deauth_static.ino` | Deauther (static) | Optional Sniffer | Any ESP32 |
| `slave_gps_channel_static.ino` | Wardriving (static) | Wardriving Master | Any ESP32 |
| `slave_gps_hopping.ino` | Wardriving (hopping) | Wardriving Master | Any ESP32 |
| `slave_gps_hopping_atoms3.ino` | Wardriving (hopping) | Wardriving Master | AtomS3 (display) |
| `slave_sniffer_channel_static.ino` | EAPOL sniffer (static) | Handshake Master | Any ESP32 |
| `slave_unified_C3.ino` | Multi-mode (serial) | Master (UART) | ESP32-C3 |
| `slave_portal.ino` | Captive portal | Standalone | Any ESP32 |
| `EvilChatMesh-Relay.ino` | Mesh relay | EvilChatMesh | Any ESP32 |
| `EvilChatMesh-Relay-atomS3.ino` | Mesh relay | EvilChatMesh | AtomS3 (display) |
| `FindMyEsp.ino` | BLE advertiser | Standalone | ESP32-S3 |
| `NTLM-Sniffer-WebHook-ESP32.ino` | NTLM sniffer | Standalone | Any ESP32 |
| `NTLM-Sniffer-WebHook-NanoC6.ino` | NTLM sniffer | Standalone | NanoC6 |
| `2-4ghz-deauther-serial.ino` | Serial deauther | Cardputer (UART) | ESP32-S3/C3 |
| `CSI-Beacon.ino` | CSI transmitter | [CSI Radar](CSI-Radar) | ESP32-C3 (best) |

## ESP32-C5 Firmwares (2.4 + 5 GHz Dual-Band)

| Firmware | Role | Pairs With |
|----------|------|-----------|
| `C5-Slave/Evil-Twin-C5.ino` | Evil Twin portal + deauth | Standalone |
| `C5-Slave/slave_deauther_C5.ino` | Deauther (dual-band) | Optional Sniffer |
| `C5-Slave/slave_gps_channel_multi_C5_5GHz.ino` | Wardriving (dual-band) | Wardriving Master |
| `C5-Slave/slave_multi_C5.ino` | Multi-mode (scan/deauth/sniff) | Master (Evil) |
| `C5-Slave/slave_sniffer_channel_hopping_c5.ino` | EAPOL sniffer (hopping) | Handshake Master |
| `C5-Slave/slave_unified_C5.ino` | Multi-mode (serial) | Master (UART) |

## CSI-Beacon

Turns any ESP32 into a WiFi CSI transmitter for the [CSI Radar](CSI-Radar) feature.

- **Best hardware**: ESP32-C3 (ESP32-C6 has [known CSI bugs](https://github.com/espressif/esp-idf/issues/14271))
- **Protocol**: ESP-NOW broadcast at 100Hz + AP fallback on channel 11
- **Fixed MAC**: `1A:00:00:00:00:ID` (Espressif convention)
- **Serial commands**: `beacon id N`, `beacon channel N`, `beacon status`, `beacon help`

See [CSI Radar](CSI-Radar) for full setup instructions.

## Installation

1. Install [Arduino IDE 1.x](https://www.arduino.cc/en/software)
2. Add ESP32 core: `https://espressif.github.io/arduino-esp32/package_esp32_dev_index.json`
3. Select appropriate board, install Adafruit NeoPixel library
4. Apply [deauth prerequisites](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/deauth_prerequisites)
5. Open `.ino`, compile and flash

## Tested Hardware

- AtomS3 / AtomS3 Lite
- ESP32-C3 (external antenna recommended)
- ESP32-C5 (dual-band)
- M5Stack NanoC6
- WEMOS D1 Mini
