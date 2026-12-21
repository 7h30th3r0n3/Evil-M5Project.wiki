<div align="center">

  <h1>📡 Evil-M5Project Wiki</h1>

  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/wiki.png" width="280" />

  <p>Per-module guides, setup and reference for <b>Evil-M5Project</b>, the all-in-one WiFi · BLE · NFC · Sub-GHz · RF pentest toolkit for M5Stack &amp; ESP32.</p>

  <p>
    <a href="https://github.com/7h30th3r0n3/Evil-M5Project">Main repo</a> ·
    <a href="https://7h30th3r0n3.github.io/Evil-Flasher/">Flash in 30s</a> ·
    <a href="https://discord.com/invite/qbwAJch25S">Discord</a> ·
    <a href="https://ko-fi.com/7h30th3r0n3">Ko-fi</a>
  </p>

  <blockquote><i>Disclaimer:</i> The creator of Evil-M5Project is not responsible for any misuse of this tool. It is intended solely for ethical and educational purposes. Use it only on networks, radios and devices you own or are explicitly authorized to test, and comply with all applicable laws in your jurisdiction. Misuse or illegal use is strictly prohibited and not supported.</blockquote>



---

## 🚀 Start here

**New here?** Flash and set up your device: [Installation](Installation)</br>

**What runs on your board?** Per-module, per-device matrix: [Compatibility](Compatibility)</br>

**Multi-board wardriving:** [ESP32 Rig / Slave](Slave) · [ESP32 RIG Tutorial](ESP32-RIG-tutorial)</br>

**Drive it remotely:** [Admin WebUI](adminwebui) · [Serial API](Serial-API)</br>

**Want to add a module?** [Architecture](Architecture) · [Adding a Feature](Adding-a-Feature)</br>

---


## 🧰 Modules by category

Every module has its own page in the **sidebar**, grouped exactly like the on-device menu:

<div align="center">

📡 WiFi · 🔐 Portal · 📶 BLE · 💳 NFC / RFID · 📻 Sub-GHz · 🌐 Network<br/>
🖱️ USB / HID · 🛰️ GPS · 🔴 Infrared · 🔗 Mesh / Comms · 🖥️ UART / Shell · 🧩 System

</div>

Pick a category in the sidebar, then a module, for its "what it does", quick-start and FAQ.

---

<div align="center">

  <h3>🛒 Get the hardware &amp; support the project</h3>
  <p>
    <a href="https://shop.m5stack.com/products/m5stack-cardputer-adv-version-esp32-s3?ref=7h30th3r0n3"><b>M5Stack</b></a> ·
    <a href="https://s.click.aliexpress.com/e/_c4CfjBAR"><b>AliExpress</b></a> ·
    <a href="https://www.lilygo.cc/en-us/products/t-deck-plus-1?bg_ref=MkZ2BJ7QWY"><b>LilyGo</b></a> <code>Evil-project</code> -5% ·
    <a href="https://www.pingequa.com/EVIL5"><b>PingEqua</b></a> <code>EVIL5</code> ·
    <a href="https://ko-fi.com/7h30th3r0n3"><b>Ko-fi</b></a>
  </p>
  <p><sub>Buying through these affiliate links (or leaving a ⭐) funds the project at no extra cost to you.</sub></p>

</div>

<div align="center">

## 🧱 Compatible hardware

### M5Stack devices
<table>
  <tr>
    <th>Device</th>
    <th>Chip</th>
    <th>Buy</th>
  </tr>
  <tr>
    <td>⭐ M5Cardputer / Cardputer ADV <sub>(recommended)</sub></td>
    <td>ESP32-S3</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-cardputer-adv-version-esp32-s3?ref=7h30th3r0n3">M5Stack</a> / <a href="https://s.click.aliexpress.com/e/_c4CfjBAR">AliExpress</a></td>
  </tr>
  <tr>
    <td>M5Stack Core2</td>
    <td>ESP32</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-core2-esp32-iot-development-kit-v1-1?ref=7h30th3r0n3">M5Stack</a> / <a href="https://s.click.aliexpress.com/e/_DBIMh8l">AliExpress</a></td>
  </tr>
  <tr>
    <td>M5Stack Fire</td>
    <td>ESP32</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-fire-iot-development-kit-psram-v2-7?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td>M5Stack CoreS3</td>
    <td>ESP32-S3</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-cores3-esp32s3-lotdevelopment-kit?ref=7h30th3r0n3">M5Stack</a> / <a href="https://s.click.aliexpress.com/e/_DlFvqIT">AliExpress</a></td>
  </tr>
  <tr>
    <td>M5Stack CoreS3 SE</td>
    <td>ESP32-S3</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-cores3-se-iot-controller-w-o-battery-bottom?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td>M5AtomS3R <sub>(GPS cap needed)</sub></td>
    <td>ESP32-S3</td>
    <td><a href="https://shop.m5stack.com/products/atoms3r-dev-kit?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td>M5StickC Plus v1.1</td>
    <td>ESP32</td>
    <td><a href="https://s.click.aliexpress.com/e/_olZdFPx">AliExpress</a></td>
  </tr>
  <tr>
    <td>M5StickC Plus2</td>
    <td>ESP32</td>
    <td><a href="https://s.click.aliexpress.com/e/_oBAJVn3">AliExpress</a></td>
  </tr>
  <tr>
    <td>M5StickS3</td>
    <td>ESP32-S3</td>
    <td><a href="https://shop.m5stack.com/products/m5sticks3-esp32s3-mini-iot-dev-kit?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td>M5Stack Tab5</td>
    <td>ESP32-P4 + C6</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-tab5-iot-development-kit-esp32-p4?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
</table>

### 🖥️ Other supported boards
<table>
  <tr>
    <th>Device</th>
    <th>Chip</th>
    <th>Buy</th>
  </tr>
  <tr>
    <td>CYD (ESP32-2432S028R) <sub>1× / 2× USB</sub></td>
    <td>ESP32</td>
    <td><a href="https://s.click.aliexpress.com/e/_oCIMyQN">AliExpress</a></td>
  </tr>
  <tr>
    <td>LilyGo T-Deck / T-Deck Plus <sub>(SX1262 LoRa + GNSS, trackball + keyboard)</sub></td>
    <td>ESP32-S3</td>
    <td><a href="https://www.lilygo.cc/en-us/products/t-deck-plus-1?bg_ref=MkZ2BJ7QWY">LilyGo</a> <sub>code <code>Evil-project</code> -5%</sub></td>
  </tr>
  <tr>
    <td>LilyGo T-LoRa Pager <sub>(480×222, QWERTY + rotary, SX1262 + GNSS)</sub></td>
    <td>ESP32-S3</td>
    <td><a href="https://www.lilygo.cc/en-us/products/t-lora-pager?bg_ref=MkZ2BJ7QWY">LilyGo</a> <sub>code <code>Evil-project</code> -5%</sub></td>
  </tr>
</table>

### 📟 AWOK boards
<table>
  <tr>
    <th>Device</th>
    <th>Chip</th>
    <th>Buy</th>
  </tr>
  <tr>
    <td>AWOK Dual Mini v2 <sub>(no screen)</sub></td>
    <td>2× ESP32</td>
    <td><a href="https://awokdynamics.com">AWOK</a></td>
  </tr>
  <tr>
    <td>AWOK Dual Touch v2</td>
    <td>2× ESP32</td>
    <td><a href="https://awokdynamics.com">AWOK</a> / <a href="https://lab401.com/products/awok-dual-touch-v3">Lab401</a></td>
  </tr>
  <tr>
    <td>AWOK Dual C5 Mini <sub>(no screen, 2.4 + 5 GHz)</sub></td>
    <td>2× ESP32-C5</td>
    <td><a href="https://awokdynamics.com">AWOK</a></td>
  </tr>
  <tr>
    <td>AWOK Dual C5 Touch <sub>(2.4 + 5 GHz)</sub></td>
    <td>2× ESP32-C5</td>
    <td><a href="https://lab401.com/products/awok-dual-touch-c5">Lab401</a> / <a href="https://awokdynamics.com">AWOK</a></td>
  </tr>
</table>

</div>

<div align="center">

## 📦 Add-on caps & accessories

<table>
  <tr>
    <th>Add-on</th>
    <th>Unlocks</th>
    <th>Buy</th>
  </tr>
  <tr>
    <td><strong>SD Card</strong> <sub>(FAT32)</sub></td>
    <td>Captures, portals, maps, WiGLE (strongly recommended)</td>
    <td>any</td>
  </tr>
  <tr>
    <td><strong>Cap CC1101-NFC</strong> <sub>(Cardputer)</sub></td>
    <td>Sub-GHz + NFC toolkits</td>
    <td><a href="https://shop.m5stack.com/products/cap-cc1101-nfc-for-cardputer?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td><strong>Cap LoRa-1262</strong> <sub>(Cardputer ADV)</sub></td>
    <td>LoRaWAN sniffer, PoisonMesh / PoisonCore, GPS wardriving</td>
    <td><a href="https://shop.m5stack.com/products/cap-lora-1262-for-cardputer-adv-sx1262-atgm336h?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td><strong>PingEqua Scout Cap</strong> <sub>(Cardputer ADV)</sub></td>
    <td>ESP32-C5 + GNSS → 2.4 + 5 GHz wardriving &amp; on-board GPS</td>
    <td><a href="https://collabs.shop/ofcl4f">PingEqua</a></td>
  </tr>
  <tr>
    <td><strong>PingEqua Hydra RF</strong> <sub>(Cardputer ADV)</sub></td>
    <td>CC1101 + nRF24 (Sub-GHz + nRF24 toolkits)</td>
    <td><a href="https://collabs.shop/yu8kfp">433 MHz</a> / <a href="https://collabs.shop/7fxkdd">868 MHz</a></td>
  </tr>
  <tr>
    <td><strong>PingEqua RF module</strong> <sub>(StickS3)</sub></td>
    <td>CC1101 433 MHz Sub-GHz</td>
    <td><a href="https://collabs.shop/zaxglg">RF Pack S3</a> / <a href="https://collabs.shop/4sfrow">RF 424</a></td>
  </tr>
  <tr>
    <td><strong>M5 GPS Module</strong></td>
    <td>GPS for boards without on-board GNSS</td>
    <td><a href="https://shop.m5stack.com/products/gps-bds-unit-with-sma-antenna-at6668?ref=7h30th3r0n3">M5Stack</a> / <a href="https://s.click.aliexpress.com/e/_oB7Yknf">DIY</a></td>
  </tr>
  <tr>
    <td><strong>M5 LLM Module</strong></td>
    <td>On-device LLM chat</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-llm-large-language-model-module-kit-ax630c?ref=7h30th3r0n3">M5Stack</a> / <a href="https://s.click.aliexpress.com/e/_omg0Ezb">AliExpress</a></td>
  </tr>
</table>

</div>

---

## 💬 Community &amp; support

**Discord:** [Join the Evil-M5 Discord](https://discord.com/invite/qbwAJch25S) </br>
**Repo:** [Evil-M5Project](https://github.com/7h30th3r0n3/Evil-M5Project) </br>
**Ko-fi:** [Support the project](https://ko-fi.com/7h30th3r0n3) </br>

---
