# EvilChatMesh - Offline ESP-NOW Mesh Chat for M5Stack Cardputer

📡 A decentralized, infrastructure-less IRC-style chat system built for M5Stack Cardputer and ESP32 devices using ESP-NOW. Fully local, low-power, and mesh-friendly.

<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/EvilChatMesh.jpg" width="600" />
</div>

---

## ✅ Prerequisites
---------------------------
- One or more **M5Stack Cardputer** (ESP32-S3)
- Optional **ESP32 repeaters** for extended mesh range

---

## 🔌 Core Features
---------------------------

| Feature              | Description                                      |
|----------------------|--------------------------------------------------|
| 💬 IRC-like Chat      | Multi-node text chat over ESP-NOW               |
| 📡 ESP-NOW Mesh       | Broadcast-based message distribution            |
| 🔒 CRC16 + Hashing    | Ensures message integrity and de-duplication    |
| 👥 Presence Tracking  | Ping-based live presence with auto timeouts     |
| 🎭 IRC Commands       | `/nick`, `/me`, `/people`, `/clear`, `/help`   |
| 📟 UI Rendering       | Full terminal-style chat display on Cardputer   |
| 🛰️ Repeater Support   | Silent ESP32 nodes relaying mesh messages       |

---

## 💻 Commands
---------------------------

| Command        | Description                          |
|----------------|--------------------------------------|
| `/nick <name>` | Change current nickname              |
| `/me <action>` | Roleplay-style action message        |
| `/people`      | Show online users                    |
| `/clear`       | Clear chat screen                    |
| `/help`        | Display command list                 |

---

## 🧠 Presence System
---------------------------

- Devices periodically send `"PING"` every 500ms.
- Other peers update `lastSeen` timestamp.
- If a device isn't seen for >2000ms:
  - It is removed from the presence list.
  - A system message like `"X left the chat!"` is broadcasted.

---

## 📟 UI (Cardputer)
---------------------------

- Display shows:
  - Number of connected peers (`Connected: X`)
  - Last 13 messages (circular buffer)
  - Input prompt (`> message`)
- Input from `M5Cardputer.Keyboard`:
  - Character appending
  - Backspace support
  - `Enter` to send

---

## 🛰️ ESP32 Repeater Mode
---------------------------

Simple ESP32 boards can relay mesh messages without UI:
- These repeaters are useful for extending range.
- Can optionally print chat messages to Serial.  
https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/slave/EvilChatMesh-Relay.ino
---

## 🎉 Ready to Chat!
---------------------------

Power on your Cardputer fleet, spread your ESP32 relays around, and enjoy a fully offline, local, decentralized chat system.

No Wi-Fi required. No internet. Just pure ESP-NOW mesh magic ⚡️

<hr/>
<h2>❓ FAQ</h2>

<h3>❔ What technology does EvilChatMesh use?</h3>
<p>ESP-NOW for peer-to-peer communication. No WiFi AP or internet connection is needed. Messages are broadcast and relayed by other ESP32 devices running the EvilChatMesh-Relay firmware.</p>

<h3>❔ How can I extend the range?</h3>
<p>Flash the <code>EvilChatMesh-Relay.ino</code> on additional ESP32 devices. Each relay receives messages via ESP-NOW and rebroadcasts them. Messages are deduplicated using seen IDs so they don't loop.</p>
