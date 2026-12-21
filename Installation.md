<h1>🛠️ Installation</h1>

<p>
Evil V2 is <strong>one modular firmware for every supported device</strong>. Pick whichever install
method fits your workflow. They all flash the same firmware; the only per-device difference is which
binary you select.
</p>

<p>
<strong>An SD card with the <code>evil/</code> folder is mandatory in every case.</strong> Flashing only
writes the firmware; all runtime assets live on the card.
</p>

<hr>

<h2>💾 SD card (mandatory, do this first)</h2>

<p>
Every method below only flashes firmware. <strong>The runtime assets must be on the SD card</strong>, or
most features (UI images, captive portals, NTLM, logs, DeadDrop, audio, wordlists) will not work.
</p>

<ol>
  <li>Format a microSD card as <strong>FAT32</strong>.</li>
  <li>
    Download the <code>SD-Card-File</code> folder and copy its contents so you end up with an
    <code>evil/</code> folder at the <strong>root</strong> of the card. One-click download:
    <br>
    <a href="https://uberguidoz.github.io/DownGit/#/home?url=https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/SD-Card-File" target="_blank">
      DownGit: SD-Card-File
    </a>
  </li>
</ol>

<pre><code>/SD
 └── evil/
     ├── IMG/
     ├── sites/
     ├── NTLM/
     ├── config/
     ├── audio/
     └── ...
</code></pre>

<p>
Optional: drop an <code>evilpins.conf</code> at the SD root to override radio/HAT pins (Bruce format,
opt-in). See <code>evilpins.conf.example</code> in the repo.
</p>

<hr>

<h2>🌐 Web Flasher (easiest, nothing to install)</h2>

<p>
Flash straight from your browser over <strong>Web Serial</strong>. No app, no esptool, nothing to install.
This is the fastest way to get started.
</p>

<p>
👉 <strong><a href="https://7h30th3r0n3.github.io/Evil-Flasher/" target="_blank">Open the Evil-Flasher</a></strong>
</p>

<ol>
  <li>Prepare your SD card first (mandatory step above).</li>
  <li>Open the flasher in <strong>Chrome</strong> or <strong>Edge</strong> on desktop (Windows / macOS /
      Linux). Firefox, Safari, iOS and Android do not support Web Serial.</li>
  <li>Connect your device over USB and select it in the list.</li>
  <li>Click <strong>Install</strong>, pick the serial port, and let it flash.</li>
</ol>

<p>
Supported devices: Cardputer and Cardputer ADV, Core2, CoreS3 / SE, Fire, StickC Plus / Plus2, StickS3,
CYD, the <strong>Tab5</strong> (ESP32-P4, see its section below), the LilyGo <strong>T-Deck</strong> and
<strong>T-LoRa Pager</strong>, and the <strong>AWOK</strong> Dual Mini / Touch and C5 variants. The images
are served from this repository's <code>binaries/</code> folder.
</p>

<hr>

<h2>🔥 M5Burner (web)</h2>

<p>
The old <strong>M5Burner desktop app is deprecated</strong>. M5Stack now ships M5Burner as a
<strong>web app</strong> that flashes over Web Serial, like the Evil-Flasher:
</p>

<p>
👉 <strong><a href="https://burner.m5stack.com" target="_blank">https://burner.m5stack.com</a></strong>
</p>

<ol>
  <li>Prepare your SD card first (mandatory).</li>
  <li>Open <a href="https://burner.m5stack.com" target="_blank">burner.m5stack.com</a> in
      <strong>Chrome</strong> or <strong>Edge</strong> on desktop.</li>
  <li>Connect your device over USB.</li>
  <li>Search for <code>evil-</code> and pick the firmware matching your device.</li>
  <li>Click <strong>Burn</strong>, select the serial port, and flash.</li>
</ol>

<hr>

<h2>🚀 Launcher (bmorcelli)</h2>

<p>
You can also install and run Evil through the community
<a href="https://github.com/bmorcelli/Launcher" target="_blank">Launcher by bmorcelli</a>. It lets you
download and flash the Evil binary and switch between multiple firmwares <strong>without a PC</strong>,
straight from the device.
</p>

<ol>
  <li>Flash the Launcher once (from its repo, or from the <a href="https://burner.m5stack.com" target="_blank">M5Burner web app</a>, search <code>Launcher</code>).</li>
  <li>Start the Launcher on your device.</li>
  <li>Use its menu to download and flash the <strong>Evil</strong> binary for your board.</li>
  <li>⚠️ The Launcher does <strong>not</strong> replace the SD card. You still prepare the <code>evil/</code> folder yourself.</li>
</ol>

<hr>

<h2>🧩 Compile it yourself</h2>

<p>
Evil V2 is <strong>one modular codebase</strong> (<code>src/</code> with per-feature modules), not a
per-device <code>.ino</code>. You no longer open a sketch in the Arduino IDE and tune partitions by hand.
Everything is driven by a single script, <code>tools/build.sh</code>, which selects the right FQBN,
partition layout and board defines for the target you name.
</p>

<p><strong>1. Install arduino-cli and the M5Stack ESP32 core:</strong></p>
<pre><code>arduino-cli core install m5stack:esp32</code></pre>

<p><strong>2. Build for your board</strong> from the repo root:</p>
<pre><code>tools/build.sh cardputer</code></pre>

<p>Available targets:</p>
<pre><code>cardputer   core2   cores3   corefire
stickc_plus   stickc_plus2   sticks3   tab5   generic</code></pre>

<p>
The script uses the <code>arduino-cli</code> on your <code>$PATH</code> (or set
<code>ACLI=/path/to/arduino-cli tools/build.sh ...</code>). It writes a merged
<code>evil-&lt;board&gt;-v2.0.0-full.bin</code> you can flash at <code>0x0</code>.
</p>

<p><strong>3. Build and flash in one step</strong> by passing the port (hold <code>G0</code> while
plugging the Cardputer in if it does not enter download mode on its own):</p>
<pre><code>tools/build.sh cardputer --upload /dev/ttyACM0</code></pre>

<p>
To build the whole device matrix at once, use <code>tools/build-release.sh</code>. The prebuilt images in
<code>binaries/</code> are produced by it.
</p>

<p>
<strong>BadUSB and raw 802.11.</strong> A few modules need the ESP32 core patched (HID keyboard layouts,
raw frame injection). The one-time helper scripts live in
<code>utilities/compilation_prerequisites/</code> and <code>utilities/Bad_Usb_Lib/</code>. Run them once
before building.
</p>

<p>
The script already sets per-board flash size, partition scheme and PSRAM, so there is nothing to change in
a Tools menu. If you insist on building by hand, read the FQBN and defines for your board at the top of
<code>tools/build.sh</code>.
</p>

<hr>

<h2>📟 Tab5 (ESP32-P4 + ESP32-C6) specifics</h2>

<p>
The <strong>M5Stack Tab5</strong> is not a single-chip board. It carries <strong>two</strong> processors:
</p>

<ul>
  <li><strong>ESP32-P4</strong> (dual RISC-V, 32 MB PSRAM, 1280x720 MIPI-DSI touchscreen) runs the firmware.</li>
  <li><strong>ESP32-C6</strong> is a co-processor that does all WiFi and BLE, linked to the P4 over an
      internal <strong>SDIO</strong> bus (esp-hosted). The P4 has no radio of its own.</li>
</ul>

<h3>⚡ One flash, both chips</h3>

<p>
You flash <strong>only the P4</strong>. The matching C6 radio firmware is bundled inside the P4 image. On
the <strong>first boot</strong> the P4 detects it and reflashes the C6 by itself over the SDIO link, then
reboots once. No second cable, no USB-TTL adapter.
</p>

<p>
⚠️ <strong>The first boot takes about 30 seconds and the screen may look idle. Do not unplug during that
time.</strong> Later boots are instant; the C6 update only runs once (gated by an NVS flag).
</p>

<p>Any method ends up doing the same single flash:</p>

<ul>
  <li><strong>Web Flasher</strong> (easiest):
      <a href="https://7h30th3r0n3.github.io/Evil-Flasher/" target="_blank">Evil-Flasher</a>, select Tab5, Install.
      Needs a Chromium browser with ESP32-P4 support.</li>
  <li><strong>M5Burner web</strong>: <a href="https://burner.m5stack.com" target="_blank">burner.m5stack.com</a>, search <code>Evil-M5Tab5</code>, Burn.</li>
  <li><strong>esptool</strong> with the combined image from this repo:
    <pre><code>esptool --chip esp32p4 -p /dev/ttyACM0 write-flash 0x0 binaries/evil-tab5-v2.0.0-full.bin</code></pre>
    (<code>binaries/evil-tab5-v2.0.0-full.bin</code> is a full 16 MB image flashed at <code>0x0</code>:
    app plus the embedded C6 image.)
  </li>
</ul>

<p>As with every device, the <code>evil/</code> folder must be present on the SD card.</p>

<h3>🧩 Compile the Tab5 yourself</h3>

<p>
<code>tools/build.sh tab5</code> handles it, but the Tab5 needs a <strong>separate P4 toolchain</strong>
(Arduino-ESP32 3.x / IDF 5), kept in its own arduino-cli data directory so it does not clobber the 2.x
core used by the other boards. The <code>tab5</code> target in <code>tools/build.sh</code> points to that
directory (<code>toolchain-p4/</code>) and sets the rest:
</p>

<ul>
  <li>FQBN <code>m5stack:esp32:m5stack_tab5</code>, core <code>m5stack:esp32@3.x</code>.</li>
  <li><strong>PSRAM stays ENABLED</strong> (the P4 build uses it, opposite of the Cardputer).</li>
  <li>16 MB layout with a large app and LittleFS.</li>
  <li>The P4 bootloader lives at <code>0x2000</code>, not <code>0x1000</code> (only matters if you flash parts separately).</li>
</ul>

<pre><code>tools/build.sh tab5
# or build + flash:
tools/build.sh tab5 --upload /dev/ttyACM0</code></pre>

<p>
<strong>The C6 radio firmware.</strong> The P4 flashes the C6 from an image named
<code>c6_slave.bin</code>. When you build yourself, drop that file on the SD card at
<code>/evil/c6_slave.bin</code>; on first boot the P4 picks it up, flashes the C6 and reboots. The C6
image is the esp-hosted <code>network_adapter.bin</code> built for the Tab5 (take the one from the
releases in the <code>Evil-Flasher</code> repo, or rebuild it from <code>esp-hosted-mcu</code>).
</p>

<p>
⚠️ <strong>WiFi Access-Point features need one host-library patch.</strong> With the stock esp-hosted
host library the Tab5 softAP comes up but <strong>emits no beacon</strong>, so every AP-side feature is
dead (Captive Portal, Karma, Evil Twin, Beacon Spam, Rogue DHCP, Honeypot, CIW, the victim side of MITM).
It is a known esp-hosted bug: the C6 caches the WiFi config in NVS and ignores the host push. The fix is a
one-line change in the host driver <code>rpc_wrap.c</code> (<code>rpc_wifi_init</code>): force
<code>req-&gt;u.wifi_init_config.nvs_enable = NO;</code> instead of <code>YES</code>, then rebuild
<code>libespressif__esp_hosted.a</code> and relink. The released binaries already include this fix.
Station mode (connecting to a WiFi) works without it.
</p>

<p>
(Optional) For high-definition <strong>CCTV</strong> streaming above 320x240, a second host patch moves the
SDIO RX buffer into PSRAM (<code>sdio_drv.c</code>), which stops an out-of-DMA-memory assert on large MJPEG
frames. Not needed for anything else.
</p>

<hr>

<h2>⚠️ Important notes</h2>

<ul>
  <li>The SD card <code>evil/</code> folder is required for startup images, captive portals, NTLM, DeadDrop, logs and configuration. No method skips it.</li>
  <li>Flash from a desktop <strong>Chrome</strong> or <strong>Edge</strong>. Firefox, Safari and mobile browsers do not support Web Serial.</li>
  <li>Per-board flash size, partition and PSRAM are set by <code>tools/build.sh</code>. You do not tune them by hand anymore.</li>
  <li>Not every module exists on every board (no BLE on the classic-ESP32 Core2 / Fire, HAT-only radio modules need the matching cap, and so on). See the Compatibility page.</li>
</ul>

<hr>

<h2>🆘 Need help?</h2>

<ul>
  <li>Check the <a href="https://github.com/7h30th3r0n3/Evil-M5Project/wiki" target="_blank">wiki</a> (controls, modules, per-device notes).</li>
  <li>Watch the video tutorials.</li>
  <li>Ask on the <a href="https://discord.com/invite/qbwAJch25S" target="_blank">Discord</a>.</li>
</ul>

<p><strong>Happy hacking 🔥</strong></p>
