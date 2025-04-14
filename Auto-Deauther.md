# AutoDeauther - Autonomous EAPOL/Deauth Detection & Disruption
===========================

🛡️ EAPOL handshake sniffer + active deauthentication system. Auto-switching channels, auto-detecting new APs, and sniffing handshakes.

---

## ✅ Prerequisites
---------------------------
- Evil-M5Project V1.4.0

---

## 🔌 Core Features
---------------------------

| Feature                   | Description                                      |
|---------------------------|--------------------------------------------------|
| 📡 Promiscuous Capture     | Sniffs all EAPOL frames in range                |
| 🧠 Beacon Association      | Matches EAPOLs with their beacons               |
| 🔁 Auto Channel Hopping    | Iterates over Wi-Fi channels 1–13               |
| 🧾 MAC History Cache       | Prevents re-deauthing same APs too frequently   |
| 📤 Deauth Injection        | Sends deauth packets to each seen AP |
| 🧠 BSSID Extraction        | Smart parsing for all 802.11 frame types        |
| 📊 LCD Live Feedback       | Shows SSID, BSSID, channel, security, RSSI      |
| 📁 PCAP Logging            | Sniff crackable PCAP                            |

---
