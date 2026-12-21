# MouseJiggler - USB Anti-AFK Movement Simulator

🖱️ Simulates regular mouse movement over USB to prevent screen lock or idle timeout. Includes adjustable delay, pixel range, and a bouncing animation on M5Stack Cardputer.

<p align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/mousejiggling.gif?raw=true" alt="Mouse Jiggler demo" width="300">
</p>

---

## ✅ Prerequisites
---------------------------

- M5Stack Cardputer v1.4.0

---

## 🔌 Core Features
---------------------------

| Feature                | Description                                      |
|-------------------------|--------------------------------------------------|
| 🔁 USB Mouse Emulation   | Sends movement packets via `USBHIDMouse`        |
| 📅 Adjustable Delay      | Set delay between moves (`<` / `>`)             |
| 📏 Adjustable Distance   | Configure pixel delta (`;` / `.`)               |
| 🐰 Animated UI           | Bunny flips with each move                      |
| ⛔️ Safe Exit             | Press `BACKSPACE` to stop the attack            |

---

## 🖱️ USB Behavior
---------------------------

The function `runMouseJiggler()`:

1. Initializes USB and Mouse subsystem
2. Displays:
    - Delay in milliseconds
    - Movement amount in pixels
3. Every cycle:
    - If enough time has passed → send mouse movement
    - Flip direction to simulate real interaction
    - Animate ASCII on LCD

---

## 🎮 Keyboard Controls
---------------------------

| Key            | Action                                |
|----------------|----------------------------------------|
| `,`            | Decrease delay between moves (−500ms)  |
| `/`            | Increase delay between moves (+500ms)  |
| `;`            | Increase move distance (+1px)          |
| `.`            | Decrease move distance (−1px)          |
| `BACKSPACE`    | Exit jiggle mode                       |

---

## 🚨 Disclaimer
---------------------------

This module emulates USB input to **defeat idle timeouts** and **screen lock** mechanisms. Use only in authorized test environments or with your own devices.

---

## 🎉 Ready to Jiggle!
---------------------------

Plug your Cardputer into a host, run `Mouse Jiggler`, and enjoy eternal activity.