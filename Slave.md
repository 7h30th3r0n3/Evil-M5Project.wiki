# ESP32 Slaves & Standalone Firmwares

Companion firmwares for ESP32 devices that work alongside the Cardputer or run standalone.

Deploy multiple slaves for better coverage. Static slaves on fixed channels prevent packet loss. Devices with external antennas give better results.

---

## Generic ESP32 Firmwares (2.4 GHz)

| Firmware | Role | Pairs With | MCU | Details |
|----------|------|-----------|-----|---------|
| `slave_deauth_hopping.ino` | Deauther (hopping) | Optional Sniffer | Any ESP32 | [details](#slave_deauth_hoppingino) |
| `slave_deauth_hopping_atoms3.ino` | Deauther (hopping) | Optional Sniffer | AtomS3 | [details](#slave_deauth_hopping_atoms3ino) |
| `slave_deauth_static.ino` | Deauther (static) | Optional Sniffer | Any ESP32 | [details](#slave_deauth_staticino) |
| `slave_gps_channel_static.ino` | Wardriving (static) | Wardriving Master | Any ESP32 | [details](#slave_gps_channel_staticino) |
| `slave_gps_hopping.ino` | Wardriving (hopping) | Wardriving Master | Any ESP32 | [details](#slave_gps_hoppingino) |
| `slave_gps_hopping_atoms3.ino` | Wardriving (hopping) | Wardriving Master | AtomS3 | [details](#slave_gps_hopping_atoms3ino) |
| `slave_sniffer_channel_static.ino` | EAPOL sniffer (static) | Handshake Master | Any ESP32 | [details](#slave_sniffer_channel_staticino) |
| `slave_unified_C3.ino` | Multi-mode (serial) | Master (UART) | ESP32-C3 | [details](#slave_unified_c3ino) |
| `slave_portal.ino` | Captive portal | Standalone | Any ESP32 | [details](#slave_portalino) |
| `EvilChatMesh-Relay.ino` | Mesh relay | EvilChatMesh | Any ESP32 | [details](#evilchatmesh-relayino) |
| `EvilChatMesh-Relay-atomS3.ino` | Mesh relay | EvilChatMesh | AtomS3 | [details](#evilchatmesh-relay-atoms3ino) |
| `FindMyEsp.ino` | BLE advertiser | Standalone | ESP32-S3 | [details](#findmyespino) |
| `NTLM-Sniffer-WebHook-ESP32.ino` | NTLM sniffer | Standalone | Any ESP32 | [details](#ntlm-sniffer-webhook-esp32ino) |
| `NTLM-Sniffer-WebHook-NanoC6.ino` | NTLM sniffer | Standalone | NanoC6 | [details](#ntlm-sniffer-webhook-nanoc6ino) |
| `2-4ghz-deauther-serial.ino` | Serial deauther | Cardputer (UART) | ESP32-S3/C3 | [details](#2-4ghz-deauther-serialino) |
| `CSI-Beacon.ino` | CSI transmitter | [CSI Radar](CSI-Radar) | ESP32-C3 (best) | [details](#csi-beaconino) |

---

## ESP32-C5 Firmwares (2.4 + 5 GHz Dual-Band)

| Firmware | Role | Pairs With | Details |
|----------|------|-----------|---------|
| `Evil-Twin-C5.ino` | Evil Twin portal + deauth | Standalone | [details](#evil-twin-c5ino) |
| `slave_deauther_C5.ino` | Deauther (dual-band) | Optional Sniffer | [details](#slave_deauther_c5ino) |
| `slave_gps_channel_multi_C5_5GHz.ino` | Wardriving (dual-band) | Wardriving Master | [details](#slave_gps_channel_multi_c5_5ghzino) |
| `slave_multi_C5.ino` | Multi-mode (scan/deauth/sniff) | Master (Evil) | [details](#slave_multi_c5ino) |
| `slave_sniffer_channel_hopping_c5.ino` | EAPOL sniffer (hopping) | Handshake Master | [details](#slave_sniffer_channel_hopping_c5ino) |
| `slave_unified_C5.ino` | Multi-mode (serial) | Master (UART) | [details](#slave_unified_c5ino) |

---

## Detailed Descriptions

---

### slave_deauth_hopping.ino

Channel-hopping deauthentication attack. Scans for APs and sends deauth frames while cycling through WiFi channels. Sends AP info via ESP-NOW. Configurable `boardID`.

- **MCU**: Any ESP32
- **Use with**: Optional Sniffer Slave (to stimulate EAPOL capture)

---

### slave_deauth_hopping_atoms3.ino

Same as `slave_deauth_hopping` but with M5Unified display support. Shows deauth status and channel info on the AtomS3 screen.

- **MCU**: AtomS3
- **Use with**: Optional Sniffer Slave

---

### slave_deauth_static.ino

Deauthentication attack on a single fixed WiFi channel. Stays on one channel for continuous deauth without hopping.

- **MCU**: Any ESP32
- **Use with**: Optional Sniffer Slave

---

### slave_gps_channel_static.ino

Wardriving slave that scans APs on a single static channel and forwards results via ESP-NOW. The `boardID` defines which channel to monitor. Used with Wardriving Master on the Cardputer which adds GPS coordinates.

- **MCU**: Any ESP32
- **Use with**: Wardriving Master

---

### slave_gps_hopping.ino

Wardriving slave that hops across configured WiFi channels while scanning APs. Forwards detected networks via ESP-NOW to the Cardputer Wardriving Master.

- **MCU**: Any ESP32
- **Use with**: Wardriving Master

---

### slave_gps_hopping_atoms3.ino

Same as `slave_gps_hopping` with M5Unified display and avatar on screen. Shows scan status and detected AP count.

- **MCU**: AtomS3
- **Use with**: Wardriving Master

---

### slave_sniffer_channel_static.ino

Passive EAPOL handshake sniffer on a static channel. Captures EAPOL packets and fragments them via ESP-NOW to the Cardputer Handshake Master for PCAP creation. Set the `CHANNEL` define per device.

- **MCU**: Any ESP32
- **Use with**: Handshake Master

---

### slave_unified_C3.ino

Multi-mode unified slave controlled via serial (UART1 on GPIO6/7). Supports DEAUTH, WARDRIVING, and MULTI modes, switchable via serial commands. Stores config in Preferences (NVS).

- **MCU**: ESP32-C3
- **Use with**: Cardputer Master (serial)

---

### slave_portal.ino

Standalone captive portal. Creates a WiFi AP with a configurable captive portal page. Uses LittleFS for file storage and provides a WebUI for configuration and portal file upload. Captures credentials.

- **MCU**: Any ESP32
- **Use with**: Standalone (no Cardputer needed)

---

### EvilChatMesh-Relay.ino

ESP-NOW mesh relay for the EvilChatMesh offline chat network. Receives messages and rebroadcasts them to extend range. Deduplicates messages using seen IDs.

- **MCU**: Any ESP32
- **Use with**: EvilChatMesh

---

### EvilChatMesh-Relay-atomS3.ino

Same as `EvilChatMesh-Relay` with M5Unified display. Shows relay activity on the AtomS3 screen.

- **MCU**: AtomS3
- **Use with**: EvilChatMesh

---

### FindMyEsp.ino

Standalone FindMy/OpenHaystack BLE advertiser. Broadcasts BLE advertisement packets compatible with Apple's FindMy network. Configurable advertisement interval and TX power.

- **MCU**: ESP32-S3
- **Use with**: Standalone

---

### NTLM-Sniffer-WebHook-ESP32.ino

Standalone NTLM hash sniffer with webhook forwarding. Creates a rogue service that captures NTLMv2 authentication hashes and forwards them to a configurable webhook URL. Has a WebUI for configuration. Uses LittleFS, config pin on GPIO4.

- **MCU**: Any ESP32
- **Use with**: Standalone

---

### NTLM-Sniffer-WebHook-NanoC6.ino

Same as `NTLM-Sniffer-WebHook-ESP32` adapted for the M5Stack NanoC6. Uses NeoPixel RGB LED on GPIO20/19 for status indication.

- **MCU**: NanoC6
- **Use with**: Standalone

---

### 2-4ghz-deauther-serial.ino

Serial-controlled deauthentication tool with UART bridge. Provides a full serial CLI for target selection, channel control, and deauth execution. Connects to the Cardputer via UART1 (GPIO6/7).

- **MCU**: ESP32-S3 / ESP32-C3
- **Use with**: Cardputer (serial bridge)

---

### CSI-Beacon.ino

WiFi CSI transmitter for the [CSI Radar](CSI-Radar) presence detection feature. Runs in APSTA mode: creates an AP "CSI-Beacon-N" for single-beacon mode and sends ESP-NOW broadcasts at 100Hz for multi-beacon mode. Uses a fixed MAC address `1A:00:00:00:00:ID` per Espressif convention, HT40 bandwidth, MCS0 rate on channel 11.

- **MCU**: ESP32-C3 recommended (ESP32-C6 has [known CSI bugs](https://github.com/espressif/esp-idf/issues/14271))
- **Use with**: [CSI Radar](CSI-Radar)
- **Serial commands**: `beacon id N`, `beacon channel N`, `beacon status`, `beacon help`

---

### Evil-Twin-C5.ino

Standalone Evil Twin captive portal with dual-band deauthentication. Creates a rogue AP mimicking a target network on both 2.4 GHz and 5 GHz. Web-configurable portal with credential capture.

- **MCU**: ESP32-C5
- **Use with**: Standalone

---

### slave_deauther_C5.ino

Dual-band deauthentication attack with WS2812 RGB LED status and serial control. Deauths targets on both 2.4 GHz and 5 GHz channels. Requires Arduino-ESP32 >= v3.3.0.

- **MCU**: ESP32-C5
- **Use with**: Optional Sniffer Slave

---

### slave_gps_channel_multi_C5_5GHz.ino

Dual-band wardriving slave. Sweeps predefined channels on both 2.4 GHz and 5 GHz, logging detected APs and forwarding via ESP-NOW to Wardriving Master.

- **MCU**: ESP32-C5
- **Use with**: Wardriving Master

---

### slave_multi_C5.ino

All-in-one dual-band slave: scans APs, sends deauth frames, and sniffs EAPOL handshakes. Forwards captured data to the Cardputer Master. WS2812 LED for status.

- **MCU**: ESP32-C5
- **Use with**: Master (Evil)

---

### slave_sniffer_channel_hopping_c5.ino

Passive EAPOL sniffer with dual-band channel hopping. Captures handshakes across the full 2.4 GHz and 5 GHz channel list and fragments them via ESP-NOW to Handshake Master.

- **MCU**: ESP32-C5
- **Use with**: Handshake Master

---

### slave_unified_C5.ino

Multi-mode unified slave for ESP32-C5, controlled via serial (UART1 on GPIO6/7). Supports DEAUTH, WARDRIVING, and MULTI modes on both 2.4 and 5 GHz. Stores config in Preferences (NVS).

- **MCU**: ESP32-C5
- **Use with**: Cardputer Master (serial)

---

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
