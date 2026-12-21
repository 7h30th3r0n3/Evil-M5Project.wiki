<div align="center">
  <h1>🧰 Utilities</h1>
  <p>Standalone host-side helper scripts shipped in the repo under <a href="https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities"><code>utilities/</code></a>.<br/>
  They are not part of the firmware; they support building, analysis, recon and post-processing. Each folder has its own <code>README.md</code> with exact usage.</p>
</div>

<hr/>

<h2>📦 What's in there</h2>

| Tool | What it does |
|---|---|
| [Bad_Usb_Lib](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/Bad_Usb_Lib) | USB HID keyboard-layout library for BadUSB (from Bruce), patched into the Arduino core before building |
| [compilation_prerequisites](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/compilation_prerequisites) | Patch the ESP32 Arduino core for raw 802.11 injection and BadUSB (run before compiling from source) |
| [MapTilesDownloader](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/MapTilesDownloader) | Build an offline satellite / street tile set for the on-device **Map View** |
| [Pygle](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/Pygle) | Turn a WigleWifi CSV into an offline, WiGLE-like interactive HTML map |
| [wardriving](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/wardriving) | Merge several wardriving CSV logs into one consolidated file |
| [WigleOpenFinder](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/WigleOpenFinder) | List open Wi-Fi SSIDs around a city using OpenStreetMap Nominatim + the WiGLE API |
| [pcap2hccapx](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/pcap2hccapx) | Extract WPA handshakes / PMKIDs from a pcap and convert them to hashcat **hccapx** |
| [mfkey](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/mfkey) | Offline **mfkey32** MIFARE Classic key recovery from nonces logged by Cap NFC (Emul MIFARE) |
| [FindMyMap](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/FindMyMap) | Decrypt Apple **Find My** offline-finding reports into an interactive HTML map |
| [WiFi-Radar-Wireshark](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/WiFi-Radar-Wireshark) | Use the Cardputer **WiFi / BLE Radar** as a live **Wireshark** capture interface (extcap) |
| [CCTV-Stream-Scripts](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/CCTV-Stream-Scripts) | Minimal zero-dependency MJPEG-over-HTTP streamers (webcam / screen / mp4) to test the CCTV toolkit |
| [ReverseTCPControlServer](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/ReverseTCPControlServer) | Asyncio TCP relay to control an ESP32 that dials out from behind NAT / firewall |

<hr/>

<p align="center"><sub>Each utility ships its own <code>README.md</code>; check it for prerequisites, exact commands and limitations.</sub></p>
