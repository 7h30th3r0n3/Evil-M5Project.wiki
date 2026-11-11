<div align="center">
  <h1>🛰️ Drone Detector</h1>
  <p>
    Passive, receive-only detector for Remote ID drone broadcasts.<br/>
    Listens for Open Drone ID / ASTM F3411 beacons over both Wi-Fi and BLE and shows a live list of nearby drones with their operator ID, GPS position, signal strength and age.
  </p>
</div>

<hr/>

<h2>📡 Passive / Receive-Only</h2>
<p>
This module only <b>listens</b>. It never transmits, deauthenticates or interferes with any drone or radio.
It decodes the Remote ID identification beacons that compliant drones broadcast by regulation, exactly as a bystander with an antenna could.
Both radios are used one at a time (Wi-Fi promiscuous capture or BLE advertisement scan), so there is no injection path.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Built-in Wi-Fi + BLE radio (hardware)
         │
         ▼
[pick radio]  WiFi RemoteID  |  BLE RemoteID
         │
         ▼
[WiFi]  promiscuous RX, hop channels 6/1/11/3/8 (~350 ms each)
         capture mgmt beacons / probe-resp carrying the ODID vendor IE
[BLE]   passive advertisement scan, look for ODID service data (UUID 0xFFFA)
         │
         ▼
[parse]  Basic ID -> operator/serial   |   Location -> lat/lon
         │
         ▼
[show]   live list of up to 16 drones: ID/MAC, src (W/B),
         GPS or "(no GPS)", RSSI dBm, age in seconds
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Remote ID is the "digital licence plate" standard for drones (ASTM F3411 / Open Drone ID). A compliant aircraft broadcasts
small identification messages in the clear, over Wi-Fi beacons and/or Bluetooth advertisements, so anyone nearby can see who is
flying and where. This module parses those broadcasts on the Cardputer's built-in radio.
</p>
<ul>
  <li><b>Wi-Fi path:</b> runs the radio in promiscuous mode, hopping across channels 6, 1, 11, 3 and 8. It inspects management
  frames (beacons, subtype 8, and probe responses, subtype 5) for the Open Drone ID vendor-specific information element
  (tag <code>0xDD</code>, OUI <code>FA:0B:BC</code>, vendor type <code>0x0D</code>) and extracts the ODID payload that follows.</li>
  <li><b>BLE path:</b> runs a <i>passive</i> advertisement scan and looks for ODID service data (16-bit UUID <code>0xFFFA</code>,
  application code <code>0x0D</code>) inside each advertisement's AD structures.</li>
  <li><b>Message parsing:</b> a payload can be a single ODID message or a Message Pack (type <code>0xF</code>) holding several.
  The decoder handles two message types:
    <ul>
      <li><b>Basic ID</b> (type 0x0) - the UAS serial / operator ID, up to 20 ASCII characters.</li>
      <li><b>Location/Vector</b> (type 0x1) - latitude and longitude as signed 1e-7 degree integers, converted to decimal degrees.</li>
    </ul>
  </li>
  <li><b>Tracking:</b> records are keyed by source MAC, up to 16 drones at once (the oldest entry is evicted when full). Each row
  shows the operator ID if known (otherwise the MAC), the source radio (<code>W</code> = Wi-Fi, <code>B</code> = BLE), the GPS
  position or <code>(no GPS)</code>, the RSSI in dBm, and how many seconds ago it was last heard.</li>
</ul>

<hr/>

<h2>🎛️ Controls</h2>
<p>From the Drone Detector menu, pick <b>WiFi RemoteID</b>, <b>BLE RemoteID</b> or <b>About</b>.</p>
<ul>
  <li><code>;</code> / <code>.</code> - move selection / scroll the drone list</li>
  <li><code>Enter</code> - open the selected radio (or, in a live scan, stop it)</li>
  <li><code>Backspace</code> - stop the scan / leave the menu</li>
</ul>

<hr/>

<h2>🖥️ Serial Commands</h2>
<ul>
  <li><code>drone wifi [secs]</code> - Wi-Fi promiscuous scan (default 15 s), then print the drone list</li>
  <li><code>drone ble [secs]</code> - BLE passive scan (default 15 s), then print the drone list</li>
  <li><code>drone list</code> - print the current drone table (src, ID, lat/lon, RSSI, MAC)</li>
  <li><code>drone help</code> - usage</li>
</ul>

<hr/>

<h2>📌 Notes</h2>
<ul>
  <li>Only Remote ID / Open Drone ID compliant aircraft are visible. Drones that do not broadcast Remote ID will not appear.</li>
  <li>The Cardputer radio is 2.4 GHz only; detection covers the Wi-Fi and BLE Remote ID transports, not any proprietary control link.</li>
  <li>A drone may be seen with no GPS yet (ID only) until its Location message is received.</li>
</ul>
