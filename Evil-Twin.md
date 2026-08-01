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

<hr/>
<h2>❓ FAQ</h2>

<h3>❔ How does Evil Twin work technically?</h3>
<p>It clones the target SSID, starts a captive portal on a fake AP, then sends deauthentication frames to the real AP to push clients toward the clone. The Cardputer runs in <code>WIFI_MODE_APSTA</code> (simultaneous AP and STA).</p>

<h3>❔ Where are captured credentials stored?</h3>
<p>Credentials are saved to <code>/evil/credentials.txt</code> on the SD card. You can also view them from the Admin WebUI under the Credentials section.</p>

<h3>❔ Do target devices connect automatically?</h3>
<p>Not always. Devices with saved credentials for the target SSID may auto-connect after being deauthenticated from the real AP. Success depends on the target OS, saved network settings, and whether the user interacts with the captive portal.</p>
