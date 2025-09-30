# EvilTwin - Captive Portal Fake AP + Deauth Attack


🎭 This module clones a selected SSID and launches a fake Access Point (AP) with captive portal, while deauthing clients from the original AP to force reconnection onto the rogue one. You can configure via Set Password a know password for an AP to achieve KARMA Attack on this network.

<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/EvilTwin.jpg" width="600" />
</div>

---


## ✅ Prerequisites
---------------------------
- Evil-M5Project v1.4.0

---

## 🔌 Core Features
---------------------------

| Feature               | Description                                      |
|------------------------|--------------------------------------------------|
| 📡 Fake AP Launch       | Clones target SSID and starts rogue SoftAP      |
| 🔐 Captive Portal       | Redirects HTTP traffic to local interface       |
| ⚔️ Deauth Injection      | Sends continuous deauth frames to original BSSID |
| 🖥️ Real-time Stats       | Displays packet count + client connection count |
| 🛑 Safe Exit             | Press `BACKSPACE` to cleanly exit the attack    |

---

## 🎯 Target Cloning
---------------------------

The function does the following:

- Retrieves:
  - `targetSSID` → SSID of target
  - `targetChannel` → Channel of the AP
  - `targetBSSID` → BSSID of the real AP
- Starts the **fake AP** with matching SSID using
- Enters a loop to:
  - Send deauth frames
  - Update live stats
  - Handle DNS redirection
  - Display clients connected to rogue AP

---

## 📺 LCD Display Output
---------------------------

Real-time screen shows:

    == Evil Twin Mode ==
    SSID : TargetSSID
    Channel : X
    Deauth : [count]
    Client : [connected devices]

---

## 🚨 Ethical Warning
---------------------------

> ⚠️ This technique simulates a real-world Evil Twin attack used in phishing, MiTM, and credential harvesting.

Use strictly for **educational**, **demo**, or **authorized testing** purposes only.

---

## 🎉 Enjoy
---------------------------

Boot up your Cardputer, select a target SSID, and launch `startEvilTwin(index)` to test captive portal behavior and simulate rogue AP attacks — all directly on embedded hardware.
