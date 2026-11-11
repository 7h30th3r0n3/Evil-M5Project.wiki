<div align="center">
  <h1>🛰️ Drone Detector</h1>
  <p>
    Passive, <strong>receive-only</strong> detector for drone <strong>Remote ID</strong> broadcasts.<br/>
    Listens for Open Drone ID / ASTM F3411 beacons over both <strong>Wi-Fi</strong> and <strong>BLE</strong>, decodes the
    operator serial and GPS position, and shows a live list of up to <strong>16</strong> nearby aircraft with signal
    strength and age - a pocket "digital licence plate" scanner.
  </p>
</div>

<hr/>

<h2>📡 Legal &amp; Safety - Passive / Receive-Only</h2>
<p>
This module <b>only listens</b>. It never transmits, never associates, never deauthenticates and never interferes with any
drone, controller or radio. It decodes the Remote ID identification beacons that compliant aircraft are <i>required by
regulation</i> to broadcast in the clear, exactly as a bystander with an antenna could. Each radio is used one at a time
(Wi-Fi promiscuous capture <b>or</b> BLE advertisement scan), and the BLE scan is explicitly a <b>passive</b> scan
(<code>setActiveScan(false)</code>), so there is no scan-request or injection path at all. Watching public Remote ID traffic is
normally lawful; confirm local rules before use.
</p>

<hr/>

<h2>🛒 Hardware Requirements</h2>
<p>
None extra. Uses the Cardputer's <b>built-in 2.4 GHz Wi-Fi and BLE radios</b> - no Cap HAT, no external antenna, no SD card.
The drone table is <b>lazily allocated</b> (<code>calloc</code> of 16 records only while the detector runs, freed on exit), so
it costs <b>zero boot RAM</b> when you are not using it.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Built-in Wi-Fi + BLE radio (no HAT)
         │
         ▼
Drone Detector menu:  WiFi RemoteID  |  BLE RemoteID  |  About
         │
         ├── [WiFi]  promiscuous RX, hop channels 6 › 1 › 11 › 3 › 8 (350 ms each)
         │           keep mgmt beacons (sub 8) / probe-resp (sub 5)
         │           match ODID vendor IE  (tag 0xDD, OUI FA:0B:BC, vtype 0x0D)
         │
         └── [BLE]   passive advertisement scan (no scan-req)
                     match ODID service data  (AD 0x16, UUID 0xFFFA, app 0x0D)
         │
         ▼
[parse]  single ODID message  OR  Message Pack (type 0xF, qty × 25 B)
         Basic ID (type 0x0) › serial/operator   Location (type 0x1) › lat/lon
         │
         ▼
[track]  upsert by source MAC, max 16 (oldest evicted when full)
         │
         ▼
[show]   live list: ID-or-MAC, src W/B, GPS or "(no GPS)", RSSI dBm, age s
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
<b>Remote ID</b> is the "digital licence plate" standard for drones (<b>ASTM F3411</b>, implemented as <b>Open Drone ID /
OpenDroneID</b>). A compliant aircraft broadcasts small identification messages in the clear, over Wi-Fi beacons and/or
Bluetooth advertisements, so anyone nearby can see who is flying and roughly where. This module parses those broadcasts on the
Cardputer's built-in radio and reassembles the operator identity and GPS fix.
</p>

<h3>Wi-Fi path</h3>
<p>
Runs the radio in <b>promiscuous</b> mode and hops the channels <code>6, 1, 11, 3, 8</code>, dwelling <b>~350 ms</b> on each.
It only considers <b>management</b> frames whose subtype is <b>8 (beacon)</b> or <b>5 (probe response)</b> - the frames that
carry the vendor IE. Starting at the tagged-parameter offset (byte 36, after the 24-byte header and the 12-byte fixed beacon
fields), it walks the IE list looking for the Open Drone ID vendor-specific element:
</p>
<table>
  <tr><th>Field</th><th>Value</th><th>Meaning</th></tr>
  <tr><td>Tag ID</td><td><code>0xDD</code></td><td>Vendor-specific information element</td></tr>
  <tr><td>OUI</td><td><code>FA:0B:BC</code></td><td>Open Drone ID organisationally unique identifier</td></tr>
  <tr><td>Vendor type</td><td><code>0x0D</code></td><td>ODID application code</td></tr>
  <tr><td>+1 byte</td><td>counter</td><td>message counter (skipped)</td></tr>
  <tr><td>then</td><td>ODID payload</td><td>message or Message Pack</td></tr>
</table>
<p>
The source MAC (bytes 10-15 of the frame) keys the record, and the ODID payload begins 5 bytes into the IE data (3-byte OUI +
1-byte vendor type + 1-byte counter).
</p>

<h3>BLE path</h3>
<p>
Runs a <b>passive</b> advertisement scan (interval 100, window 99) and parses each advertisement's raw AD structures. It looks
for a <b>Service Data</b> AD element (AD type <code>0x16</code>) whose 16-bit UUID is <code>0xFFFA</code> (encoded little-endian
as <code>FA FF</code>) followed by the ODID application code <code>0x0D</code>. The ODID payload starts 4 bytes in (2-byte UUID
+ 1-byte app code + 1-byte counter). Stale advertisements are cleared every 5 s so the list reflects what is currently airborne.
</p>

<h3>Message parsing (shared by both paths)</h3>
<p>
Each ODID message is <b>25 bytes</b>. The top nibble of the first byte is the message type. A payload may be one message, or a
<b>Message Pack</b> (type <code>0xF</code>): byte 1 is the per-message size (default 25), byte 2 is the quantity, then that many
fixed-size messages follow. The decoder understands two message types:
</p>
<ul>
  <li><b>Basic ID</b> (type <code>0x0</code>) - the UAS serial / operator ID, taken from bytes 2-21 as up to <b>20 ASCII
  characters</b>, with trailing spaces and nulls trimmed.</li>
  <li><b>Location / Vector</b> (type <code>0x1</code>) - latitude (bytes 5-8) and longitude (bytes 9-12) as signed little-endian
  <b>1e-7 degree</b> integers, divided by <code>1e7</code> to decimal degrees. A 0,0 fix is treated as "no position yet".</li>
</ul>

<h3>Tracking</h3>
<p>
Records are keyed by <b>source MAC</b> and stored in a 16-slot table (<code>DRONE_MAX = 16</code>). A new drone takes a free
slot; when the table is full the <b>oldest</b> entry (smallest last-seen timestamp) is evicted. Every match refreshes that
record's RSSI, source radio and last-seen time, so a drone that stops broadcasting simply ages out of view.
</p>

<hr/>

<h2>🖥️ What the Screen Shows</h2>
<p>The header reads <code>Drone WiFi chN  C</code> (Wi-Fi, with current hop channel) or <code>Drone BLE  C</code>, where
<code>C</code> is the live drone count. Each drone occupies two lines:</p>
<table>
  <tr><th>Field</th><th>Shown as</th><th>Source</th></tr>
  <tr><td>Identity</td><td>operator/serial ID if known, else the 6-byte MAC</td><td>Basic ID message, or the frame's source address</td></tr>
  <tr><td>Radio</td><td><code>W</code> = Wi-Fi, <code>B</code> = BLE</td><td>which path captured it</td></tr>
  <tr><td>Position</td><td><code>lat,lon</code> to 5 decimals, or <code>(no GPS)</code></td><td>Location message (or not yet received)</td></tr>
  <tr><td>Signal</td><td>RSSI in <code>dBm</code></td><td>receiver signal strength</td></tr>
  <tr><td>Age</td><td>seconds since last heard</td><td><code>millis()</code> delta</td></tr>
</table>
<p>
Up to <b>5 rows</b> are visible at once; scroll for the rest. Before any drone appears the body shows
<code>scanning for RemoteID...</code>. The list redraws about twice a second.
</p>

<hr/>

<h2>🎛️ On-Device Controls</h2>
<p>From the Drone Detector menu, pick <b>WiFi RemoteID</b>, <b>BLE RemoteID</b> or <b>About</b>.</p>
<table>
  <tr><th>Context</th><th>Key</th><th>Action</th></tr>
  <tr><td>Menu</td><td><code>;</code> / <code>.</code></td><td>move the selection (wraps around 3 items)</td></tr>
  <tr><td>Menu</td><td><code>Enter</code></td><td>open the highlighted radio / open About</td></tr>
  <tr><td>Menu</td><td><code>Backspace</code></td><td>leave the module</td></tr>
  <tr><td>Live scan</td><td><code>;</code> / <code>.</code></td><td>scroll the drone list up / down</td></tr>
  <tr><td>Live scan</td><td><code>Enter</code> <i>or</i> <code>Backspace</code></td><td>stop the scan and return to the menu</td></tr>
  <tr><td>About</td><td><code>Enter</code> / <code>Backspace</code></td><td>return to the menu</td></tr>
</table>

<hr/>

<h2>⌨️ Serial Commands</h2>
<p>Over the USB serial console, all commands are prefixed <code>drone</code>:</p>
<table>
  <tr><th>Command</th><th>Action</th></tr>
  <tr><td><code>drone wifi [secs]</code></td><td>Wi-Fi promiscuous scan for <code>secs</code> seconds (<b>default 15</b>), hopping 6/1/11/3/8, then auto-print the drone list</td></tr>
  <tr><td><code>drone ble [secs]</code></td><td>BLE passive scan for <code>secs</code> seconds (<b>default 15</b>), then auto-print the drone list</td></tr>
  <tr><td><code>drone list</code></td><td>print the current table: <code>[W/B] ID  lat,lon  RSSIdBm  MAC</code></td></tr>
  <tr><td><code>drone help</code></td><td>usage (also shown for a bare <code>drone</code>)</td></tr>
</table>
<p>
After a <code>wifi</code> or <code>ble</code> scan finishes, the list is printed automatically and the table is freed. Serial
output example: <code>[W] 1581F...ABC  48.85830,2.29440  -67dBm AA:BB:CC:DD:EE:FF</code>.
</p>

<hr/>

<h2>🧭 Usage Walkthrough</h2>
<ol>
  <li>Open the main menu and launch <b>Drone Detector</b> (menu entry 103).</li>
  <li>Choose <b>WiFi RemoteID</b> for Wi-Fi-broadcasting drones, or <b>BLE RemoteID</b> for Bluetooth ones. Many consumer drones
  use Wi-Fi beacon Remote ID; some use BLE. If you are unsure, try one, then the other.</li>
  <li>Watch the list populate. A drone often appears first as a bare <b>MAC with <code>(no GPS)</code></b> (its Basic ID and/or
  Location message has not been captured yet), then fills in the operator ID and a lat/lon as more messages arrive.</li>
  <li>Use <code>;</code> / <code>.</code> to scroll if more than five aircraft are in range. Read the RSSI to gauge proximity and
  the age to spot stale entries.</li>
  <li>Press <code>Enter</code> or <code>Backspace</code> to stop. For a scripted capture, use the serial form, e.g.
  <code>drone wifi 30</code> then <code>drone list</code>.</li>
</ol>

<hr/>

<h2>📌 Gotchas &amp; Notes</h2>
<ul>
  <li>Only <b>Remote ID / Open Drone ID compliant</b> aircraft are visible. Drones that do not broadcast Remote ID (older or
  modified units) will never appear - absence of a hit is <b>not</b> proof the sky is empty.</li>
  <li>The Cardputer radio is <b>2.4 GHz only</b>. This covers the Wi-Fi and BLE Remote ID transports, but <b>not</b> any
  proprietary drone control/telemetry link.</li>
  <li>Wi-Fi capture is <b>channel-hopped</b>, so a drone that broadcasts on a channel you are not currently dwelling on may take
  a moment (up to one full 5-channel cycle) to show up.</li>
  <li>A drone may show an ID but <code>(no GPS)</code> until its Location message is received, or a position but a MAC instead of
  an ID until its Basic ID arrives - the two messages are independent.</li>
  <li>GPS is shown to 5 decimals on-device (~1 m) and 6 decimals over serial.</li>
</ul>

<hr/>

<h2>🔗 Related</h2>
<ul>
  <li><a href="skyjack">SkyJack</a> - the active counterpart: hunting and hijacking drone Wi-Fi rather than passively listening.</li>
  <li><a href="Beacon-Scan">Beacon Scan</a> / <a href="Wardriving">Wardriving</a> - general Wi-Fi beacon reconnaissance built on the same promiscuous capture.</li>
  <li><a href="Apple-BLE-Sniff">Apple BLE Sniff</a> - another passive BLE advertisement decoder in this firmware.</li>
</ul>
