<div align="center">
  <h1>🧭 Totem Compass</h1>
  <p>
    ESP-NOW Long Range mesh scanner for <strong>Totem Compass</strong> devices.<br/>
    Detect, track, bond, and navigate toward nearby Totem and Evil-Cardputer peers.
  </p>
  <p>
    Research and testing with <a href="https://github.com/dagnazty"><b>dagnazty</b></a>.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
ESP-NOW LR (WiFi Long Range, channel 6)
         │
         ▼
[1] Scanner → detect peers, RSSI, distance, bearing
         │
         ▼
[2] Peer Info → MAC, name, GPS coords, bond status
         │
         ▼
[3] Compass Bearing → visual arrow pointing toward peer
         │
         ▼
[4] DemiGod → remote control (find, colour, power)
</pre>
</div>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Totem Compass creates an <b>ESP-NOW Long Range</b> mesh network between Cardputer devices and Totem Compass wearables. Each device broadcasts its GPS position, name, and status over WiFi Long Range (ESP-NOW LR) on a dedicated channel.<br/><br/>
The Cardputer acts as a <b>scanner</b>: it listens for nearby peers, shows their distance and direction, and can even display a <b>real-time compass arrow</b> pointing toward any tracked peer. This makes it easy to physically locate friends, teammates, or devices in the field.<br/><br/>
With the <b>DemiGod Controller</b>, you can remotely interact with Totem wearables: flash their LEDs to find them, change their colour, or send power commands. The <b>Pair Manager</b> lets you bond with specific peers so they stay tracked across reboots.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
This module requires the <b>Cap GNSS</b> HAT for GPS positioning (the ATGM336H provides coordinates for distance/bearing/compass):
</p>
<p>
👉 <a href="https://shop.m5stack.com/products/cap-lora-1262-for-cardputer-adv-sx1262-atgm336h?ref=7h30th3r0n3" target="_blank"><b>Cap LoRa 1262 for Cardputer ADV (SX1262 + ATGM336H)</b></a>
</p>
<p>
The Compass feature additionally benefits from the <b>IMU</b> (available on Cardputer ADV) for real-time heading tracking without moving.
</p>

<hr/>

<h2>📦 Modules</h2>

<h3>1) Scanner</h3>
<p>The main view — a live list of all detected Totem and Evil-Cardputer peers in range.</p>
<ul>
  <li>Shows per peer: last 3 bytes of MAC, RSSI (dBm), name</li>
  <li>If GPS is available: distance (meters or km) + cardinal direction (e.g. <code>230m NE</code>)</li>
  <li>Bonded peers highlighted in green, SOS peers in red</li>
  <li>Header bar shows: state (idle/PAIR./PAIR&gt;/GRP), active peer count, GPS indicator, SOS status</li>
  <li>Press <code>Enter</code> on a peer to open its detailed Info page</li>
</ul>

<h3>2) Compass (Need GPS)</h3>
<p>A visual compass that points toward a tracked peer. Requires a GPS fix on both your device and the target peer.</p>
<ul>
  <li><b>Visual compass circle</b> with cardinal points (N/S/E/W) and a green arrow pointing toward the tracked peer</li>
  <li>Distance and bearing displayed as text (e.g. <code>1.5km SW 225°</code>)</li>
  <li><b>IMU heading</b> (Cardputer ADV only): press <code>n</code> while facing North to calibrate. The gyroscope tracks your rotation in real time — the arrow updates as you turn</li>
  <li><b>GPS heading fallback</b>: when no IMU is available, heading is derived from GPS course (requires moving at &gt; 3 km/h)</li>
  <li><b>No heading source</b>: if neither IMU nor GPS heading is available, the arrow shows absolute bearing (North-referenced)</li>
  <li>Heading source indicator on screen: <code>IMU:xxx</code>, <code>GPS:xxx</code>, <code>IMU: press N=calib</code>, or <code>No IMU - move for GPS hdg</code></li>
</ul>
<p>
<b>Access path:</b> Scanner → select peer → <code>Enter</code> (Info page) → <code>c</code> (Compass page)
</p>

<h3>3) Spoofer</h3>
<p>Broadcasts a fake GPS position on the mesh for testing purposes.</p>
<ul>
  <li>Prompts for latitude (default 48.8566) and longitude (default 2.3522) via keyboard</li>
  <li>After input, enters scanner mode but transmits spoofed coordinates instead of real GPS</li>
  <li>Useful for testing distance/bearing calculations or simulating presence at a location</li>
</ul>

<h3>4) DemiGod Controller</h3>
<p>Remote control Totem wearable devices on the mesh.</p>
<ul>
  <li>Target a single peer (<code>;</code>/<code>.</code> to select) or broadcast to ALL (<code>t</code>)</li>
  <li><b>Find</b> (<code>f</code>): flash target LEDs for 15 seconds — use to physically locate a device</li>
  <li><b>Colour</b> (<code>c</code>): cycle through 6 LED colours (orange, green, blue, white, magenta, yellow)</li>
  <li><b>Power OFF</b> (<code>o</code>): double-press within 5 seconds to confirm</li>
  <li><b>Reboot</b> (<code>r</code>): double-press within 5 seconds to confirm</li>
</ul>

<h3>5) Pair Manager</h3>
<p>Bond with specific peers so they stay tracked across reboots.</p>
<ul>
  <li>Start pairing window (60 seconds) with <code>p</code> — TX rate increases during pairing</li>
  <li>Bond (<code>b</code>) or unbond (<code>u</code>) peers</li>
  <li>Shows bond status: <code>[B]</code> (bonded) or <code>[ ]</code> per peer</li>
  <li>Max 20 bonds, saved to flash (NVS) and restored on boot</li>
  <li>States: idle → ARMED (pairing window open) → LATCHED (peer responded)</li>
</ul>

<h3>6) Capabilities</h3>
<p>Query mesh peers for their hardware capabilities.</p>
<ul>
  <li>Sends a capability query broadcast to all peers</li>
  <li>Displays per peer: last 2 MAC bytes, category value</li>
  <li>Press <code>Enter</code> to refresh</li>
</ul>

<h3>7) BLE App Status</h3>
<p>Connects the Cardputer to the <b>Totem mobile companion app</b> via Bluetooth Low Energy.</p>
<ul>
  <li>Starts BLE GATT server and switches ESP-NOW from LR to regular Wi-Fi for BLE coexistence</li>
  <li>Shows: BLE state (ACTIVE/OFF), app connection status, peer count, bonded count, up to 5 peers</li>
  <li>On exit: stops BLE and switches back to LR protocol</li>
</ul>

<hr/>

<h2>📱 Cardputer UI</h2>

<h3>Scanner Screen</h3>
<pre>
idle ▸ 3 peers   GPS ☉   SOS ✕
rx:47  bonds:2  pRx:5  relay:3
─────────────────────────────────
▸ A7:04:00  -45dBm  Alice    230m NE
  88:7C:3C  -62dBm  Bob      1.5km SW
  B7:53:3C  -78dBm  ?        48.85,2.35

;/. sel ENTER=info s=SOS x=clr
</pre>

<h3>Compass Screen</h3>
<pre>
       N
   ╭───────╮
   │   ▲   │     Peer: 04:00 Alice
 W │   │   │ E   420m NE 45°
   │       │     IMU:45
   ╰───────╯
       S

n=calibrate(North) BACK=info
</pre>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Context</th><th>Keys</th><th>Action</th></tr>
  <tr><td>Sub-menu</td><td><code>;</code> / <code>.</code></td><td>Navigate up / down</td></tr>
  <tr><td>Sub-menu</td><td><code>Enter</code></td><td>Select mode</td></tr>
  <tr><td>Sub-menu</td><td><code>Backspace</code></td><td>Exit to main menu</td></tr>
  <tr><td>Scanner</td><td><code>;</code> / <code>.</code></td><td>Navigate peers</td></tr>
  <tr><td>Scanner</td><td><code>Enter</code></td><td>Open peer info</td></tr>
  <tr><td>Scanner</td><td><code>s</code></td><td>Toggle SOS beacon</td></tr>
  <tr><td>Scanner</td><td><code>m</code></td><td>Send mesh relay</td></tr>
  <tr><td>Scanner</td><td><code>x</code></td><td>Clear non-bonded peers</td></tr>
  <tr><td>Peer Info</td><td><code>b</code> / <code>u</code></td><td>Bond / Unbond peer</td></tr>
  <tr><td>Peer Info</td><td><code>c</code></td><td>Open compass</td></tr>
  <tr><td>Compass</td><td><code>n</code></td><td>Calibrate North (face North, then press)</td></tr>
  <tr><td>DemiGod</td><td><code>t</code></td><td>Toggle target (single / ALL)</td></tr>
  <tr><td>DemiGod</td><td><code>c</code></td><td>Cycle LED colour</td></tr>
  <tr><td>DemiGod</td><td><code>f</code></td><td>Find (flash LEDs 15s)</td></tr>
  <tr><td>DemiGod</td><td><code>o</code> / <code>r</code></td><td>Power OFF / Reboot (double-press)</td></tr>
  <tr><td>Pair Manager</td><td><code>p</code></td><td>Start pairing window (60s)</td></tr>
  <tr><td>Capabilities</td><td><code>Enter</code></td><td>Refresh query</td></tr>
  <tr><td>All pages</td><td><code>Backspace</code></td><td>Go back</td></tr>
</table>

<hr/>

<h2>📡 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Protocol</td><td>ESP-NOW Long Range — WiFi LR PHY (<code>WIFI_PHY_RATE_LORA_250K</code>, not actual LoRa)</td></tr>
  <tr><td>Wi-Fi channel</td><td>6</td></tr>
  <tr><td>Max peers</td><td>32</td></tr>
  <tr><td>Peer timeout</td><td>60 seconds</td></tr>
  <tr><td>TX interval</td><td>800ms (normal), 50–100ms (pairing)</td></tr>
  <tr><td>Mesh relay interval</td><td>6000ms, max 5 hops</td></tr>
  <tr><td>RSSI capture</td><td>Promiscuous mode callback</td></tr>
  <tr><td>Bearing calculation</td><td>Haversine distance + azimuth from GPS</td></tr>
  <tr><td>IMU heading</td><td>Gyroscope Z-axis integration, manual North calibration</td></tr>
  <tr><td>Bond storage</td><td>NVS (flash), max 20 bonds</td></tr>
  <tr><td>BLE Service UUID</td><td><code>7913b588-0000-4635-b066-baa2cfc197cf</code></td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
This module interacts with Totem Compass devices via ESP-NOW.<br/>
DemiGod commands (power off, reboot) should only be used on devices you own or have explicit authorization to control.<br/>
GPS spoofing is for testing purposes only.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>Do I need a GPS fix for the scanner to work?</b></h3>
<p>
No. The scanner detects peers via ESP-NOW radio regardless of GPS. However, <b>distance and bearing</b> are only shown when both your device and the peer have a valid GPS fix. Without GPS, you still see MAC, RSSI, and name.
</p>

<h3><b>How does the compass work without a magnetometer?</b></h3>
<p>
The Cardputer ADV has a <b>gyroscope (IMU)</b> but no magnetometer. You calibrate by facing North and pressing <code>n</code>. The gyroscope then tracks your rotation relative to that initial heading. This works well for short sessions but may drift over time. If your device has no IMU, the compass falls back to GPS course (you need to be moving at &gt; 3 km/h).
</p>

<h3><b>What is the range of ESP-NOW LR?</b></h3>
<p>
ESP-NOW Long Range (WiFi LR) typically reaches <b>200-500 meters</b> in open areas, depending on antenna quality and environment. In urban environments with obstacles, expect 50-150 meters. The mesh relay feature (max 5 hops) extends effective range.
</p>

<h3><b>Can I use this with regular Cardputer (not ADV)?</b></h3>
<p>
Yes, but without IMU for compass heading calibration. The compass will rely on GPS course only (you must be moving). You also need the <b>Cap GNSS HAT</b> for GPS. ESP-NOW LR uses the ESP32-S3 built-in WiFi radio, no extra hardware needed for the radio part.
</p>

<h3><b>What are the 6 DemiGod LED colours?</b></h3>
<p>
Orange (0xFF4000), Green (0x00FF00), Blue (0x0000FF), White (0xFFFFFF), Magenta (0xFF00FF), Yellow (0xFFFF00). Cycle through them with <code>c</code>.
</p>
