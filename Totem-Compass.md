<div align="center">
  <h1>🧭 Totem Compass</h1>
  <p>
    ESP-NOW Long Range mesh scanner for <strong>Totem Compass</strong> devices.<br/>
    Detect, track, bond, and navigate toward nearby Totem and Evil-Cardputer peers.
  </p>
</div>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
ESP-NOW LR (LoRa 250K, channel 6)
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

<hr/>

<h2>📦 Modules</h2>

<h3>1) Scanner</h3>
<ul>
  <li>Live list of detected Totem/Cardputer peers.</li>
  <li>Per peer: last 3 bytes of MAC, RSSI (dBm), name.</li>
  <li>If local GPS is valid: distance (meters or km) + cardinal direction (e.g. <code>230m NE</code>).</li>
  <li>Bonded peers shown in green, SOS peers in red.</li>
  <li>Selected peer highlighted with navy background / green text.</li>
  <li>Header bar: state (idle/PAIR./PAIR&gt;/GRP), active peer count, GPS indicator, SOS indicator.</li>
  <li>Stats row: rx/bonds/pairRx/relayed counts.</li>
  <li>Press <code>Enter</code> on a peer to open its Info page.</li>
</ul>

<h3>2) Compass (Need GPS)</h3>
<ul>
  <li>Requires GNSS Cap HAT with valid GPS fix on both local device and target peer.</li>
  <li>Visual compass circle (radius 38px) with cardinal points (N/S/E/W).</li>
  <li>Green arrow (filled triangle) pointing toward tracked peer relative to device heading.</li>
  <li>Shows distance and bearing text (e.g. <code>1.5km SW 225°</code>).</li>
  <li><strong>IMU heading</strong> (Cardputer ADV): gyroscope Z-axis integration. Press <code>n</code> while facing North to calibrate. Arrow updates in real time as you turn.</li>
  <li><strong>GPS heading fallback</strong>: derived from GPS course when speed &gt; 3 km/h.</li>
  <li><strong>No heading</strong>: if neither IMU nor GPS heading available, arrow shows absolute bearing (North-referenced).</li>
  <li>Heading source shown on screen: <code>IMU:xxx</code>, <code>GPS:xxx</code>, <code>IMU: press N=calib</code>, or <code>No IMU - move for GPS hdg</code>.</li>
  <li>Access: Scanner → select peer → <code>Enter</code> (Info page) → <code>c</code> (Compass page).</li>
</ul>

<h3>3) Spoofer</h3>
<ul>
  <li>Broadcast a fake GPS position on the mesh.</li>
  <li>Prompts for latitude (default 48.8566) and longitude (default 2.3522) via keyboard input.</li>
  <li>Accepted characters: <code>-0123456789.</code></li>
  <li>Enters scanner mode but transmits spoofed coordinates instead of real GPS.</li>
</ul>

<h3>4) DemiGod Controller</h3>
<ul>
  <li>Remote control Totem devices on the mesh.</li>
  <li>Target a single peer (<code>;</code>/<code>.</code> to select) or broadcast to ALL (<code>t</code> to toggle).</li>
  <li><strong>Find</strong> (<code>f</code>): flash target LEDs for 15 seconds.</li>
  <li><strong>Colour</strong> (<code>c</code>): cycle through 6 LED colours (orange, green, blue, white, magenta, yellow).</li>
  <li><strong>Power OFF</strong> (<code>o</code>): double-press within 5 seconds to confirm.</li>
  <li><strong>Reboot</strong> (<code>r</code>): double-press within 5 seconds to confirm.</li>
</ul>

<h3>5) Pair Manager</h3>
<ul>
  <li>Initiate pairing window (60 seconds) with <code>p</code> — TX rate increases during pairing.</li>
  <li>Bond (<code>b</code>) or unbond (<code>u</code>) peers.</li>
  <li>Shows bond status: <code>[B]</code> (bonded) or <code>[ ]</code> per peer.</li>
  <li>Max 20 bonds, saved to NVS (ESP32 Preferences, namespace "totem").</li>
  <li>States: idle → ARMED (pairing window open) → LATCHED (peer responded).</li>
</ul>

<h3>6) Capabilities</h3>
<ul>
  <li>Sends a capability query broadcast to all peers.</li>
  <li>Displays per peer: last 2 MAC bytes, category value.</li>
  <li>Press <code>Enter</code> to refresh (re-send query).</li>
</ul>

<h3>7) BLE App Status</h3>
<ul>
  <li>Starts BLE GATT server for Totem mobile app connectivity.</li>
  <li>Switches ESP-NOW from LR to regular Wi-Fi (11B/G/N) for BLE coexistence.</li>
  <li>Shows: BLE state (ACTIVE/OFF), app connection status, peer count, bonded count, up to 5 peers.</li>
  <li>BLE Service UUID: <code>7913b588-0000-4635-b066-baa2cfc197cf</code></li>
  <li>MTU: 200, TX worker on core 0.</li>
  <li>On exit: stops BLE, switches back to LR protocol.</li>
</ul>

<hr/>

<h2>⌨️ Controls</h2>

<h3>Sub-menu</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code></td><td>Move up (wrapping, 150ms debounce)</td></tr>
  <tr><td><code>.</code></td><td>Move down (wrapping, 150ms debounce)</td></tr>
  <tr><td><code>Enter</code></td><td>Select mode</td></tr>
  <tr><td><code>Backspace</code></td><td>Exit to main menu</td></tr>
</table>

<h3>Scanner</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Navigate peers</td></tr>
  <tr><td><code>Enter</code></td><td>Open peer info</td></tr>
  <tr><td><code>s</code></td><td>Toggle SOS beacon</td></tr>
  <tr><td><code>m</code></td><td>Send mesh relay with current GPS</td></tr>
  <tr><td><code>x</code></td><td>Clear non-bonded (deactivate) peers</td></tr>
  <tr><td><code>Backspace</code></td><td>Return to sub-menu</td></tr>
</table>

<h3>Peer Info</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>b</code></td><td>Bond peer (saved to NVS)</td></tr>
  <tr><td><code>u</code></td><td>Unbond peer (saved to NVS)</td></tr>
  <tr><td><code>c</code></td><td>Open compass bearing page</td></tr>
  <tr><td><code>Backspace</code></td><td>Return to scanner</td></tr>
</table>

<h3>Compass Bearing</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>n</code></td><td>Calibrate North (IMU only: face North and press)</td></tr>
  <tr><td><code>Backspace</code></td><td>Return to peer info</td></tr>
</table>

<h3>DemiGod</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Select target peer</td></tr>
  <tr><td><code>t</code></td><td>Toggle target (single / ALL broadcast)</td></tr>
  <tr><td><code>c</code></td><td>Cycle LED colour</td></tr>
  <tr><td><code>f</code></td><td>Find (flash LEDs 15s)</td></tr>
  <tr><td><code>o</code></td><td>Power OFF (double-press to confirm)</td></tr>
  <tr><td><code>r</code></td><td>Reboot (double-press to confirm)</td></tr>
  <tr><td><code>Backspace</code></td><td>Return to sub-menu</td></tr>
</table>

<h3>Pair Manager</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Navigate peers</td></tr>
  <tr><td><code>p</code></td><td>Start pairing window (60 seconds)</td></tr>
  <tr><td><code>b</code></td><td>Bond selected peer</td></tr>
  <tr><td><code>u</code></td><td>Unbond selected peer</td></tr>
  <tr><td><code>Backspace</code></td><td>Return to sub-menu</td></tr>
</table>

<h3>Capabilities</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>Enter</code></td><td>Refresh (re-send capability query)</td></tr>
  <tr><td><code>Backspace</code></td><td>Return to sub-menu</td></tr>
</table>

<hr/>

<h2>📡 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Protocol</td><td>ESP-NOW Long Range (<code>WIFI_PHY_RATE_LORA_250K</code>)</td></tr>
  <tr><td>Wi-Fi channel</td><td>6</td></tr>
  <tr><td>Max peers</td><td>32</td></tr>
  <tr><td>Peer timeout</td><td>60 seconds</td></tr>
  <tr><td>TX interval</td><td>800ms (normal), 50–100ms (pairing)</td></tr>
  <tr><td>Mesh TX interval</td><td>6000ms</td></tr>
  <tr><td>Mesh max hops</td><td>5</td></tr>
  <tr><td>RSSI capture</td><td>Promiscuous mode callback (<code>esp_wifi_set_promiscuous</code>)</td></tr>
  <tr><td>RX queue</td><td>FreeRTOS queue, 24 slots</td></tr>
  <tr><td>Beacon magic</td><td><code>0xA7 0x74</code></td></tr>
  <tr><td>Beacon size</td><td>71 + name length bytes</td></tr>
  <tr><td>Bearing calculation</td><td>Haversine distance + azimuth from GPS coordinates</td></tr>
  <tr><td>IMU heading</td><td>Gyroscope Z-axis integration, manual North calibration</td></tr>
  <tr><td>Bond storage</td><td>NVS Preferences, max 20 bonds (1 byte count + N×6 bytes MAC)</td></tr>
  <tr><td>DG find duration</td><td>15 seconds</td></tr>
  <tr><td>Device name</td><td>"Evil-Cardputer"</td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
This module interacts with Totem Compass devices via ESP-NOW.<br/>
DemiGod commands (power off, reboot) should only be used on devices you own or have explicit authorization to control.<br/>
GPS spoofing is for testing purposes only.
</p>

<hr/>

<h2>📚 Credits</h2>
<ul>
  <li><strong><a href="https://github.com/dagnazty" target="_blank">dagnazty</a></strong> — Research and testing of the Totem Compass protocol.</li>
</ul>
