<div align="center">
  <h1>📡 Beacon Scan (iBeacon / Eddystone)</h1>
  <p>
    Passive <strong>BLE beacon scanner</strong>. Detects and decodes
    <strong>iBeacon</strong> and <strong>Eddystone</strong> broadcasts -
    UUIDs, URLs, telemetry - with no connection and no transmission.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
Built-in BLE radio (no HAT needed)
         │
         ▼
Listen for broadcast (non-connectable) BLE adverts
         │
         ▼
Decode iBeacon (Apple 0x004C, type 0x02)
   and Eddystone (service 0xFEAA: UID / URL / TLM / EID)
         │
         ▼
Live list + detail per beacon
</pre>
</div>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Bluetooth beacons are tiny transmitters that broadcast a fixed identifier (or a URL) so apps can trigger location-aware actions - think museum exhibits, retail aisles, asset tags. They come in two main flavours:
</p>
<ul>
  <li><b>iBeacon</b> (Apple): a 16-byte proximity <b>UUID</b> + <b>major</b> + <b>minor</b> + calibrated TX power, inside Apple manufacturer data (0x004C, type 0x02).</li>
  <li><b>Eddystone</b> (Google, service <b>0xFEAA</b>): several frame types - <b>UID</b> (namespace + instance), <b>URL</b> (a compressed web link), <b>TLM</b> (telemetry: battery voltage, temperature), <b>EID</b> (ephemeral/rotating ID).</li>
</ul>
<p>
This module listens passively and decodes whatever beacons are nearby. No connection, no transmission - non-intrusive reconnaissance. (Reminder: "appless" URL pop-ups are long dead - iOS never had them, Android dropped them end of 2018 - so this just reads what beacons shout in the clear.)
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>None extra - uses the Cardputer's <b>built-in BLE radio</b>. No Cap HAT required.</p>

<hr/>

<h2>📟 Decoded Fields</h2>
<table>
  <tr><th>Beacon</th><th>Fields shown</th></tr>
  <tr><td>iBeacon</td><td>UUID (16 B), Major, Minor, TX power, RSSI</td></tr>
  <tr><td>Eddystone-UID</td><td>Namespace (10 B) + Instance (6 B)</td></tr>
  <tr><td>Eddystone-URL</td><td>Decoded URL (scheme + suffix expansion)</td></tr>
  <tr><td>Eddystone-TLM</td><td>Battery voltage (mV), temperature (°C)</td></tr>
  <tr><td>Eddystone-EID</td><td>Ephemeral identifier (rotating)</td></tr>
</table>
<p>Each entry also tracks MAC, advertisement count, and last-seen time. De-duplicated by MAC + frame type.</p>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Keys</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Scroll the beacon list</td></tr>
  <tr><td><code>Enter</code></td><td>Detail view (full UUID / URL / telemetry)</td></tr>
  <tr><td><code>Backspace</code></td><td>Back to main menu</td></tr>
</table>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Radio</td><td>Built-in BLE (NimBLE), passive scan</td></tr>
  <tr><td>iBeacon</td><td>Apple manufacturer data 0x004C, type 0x02</td></tr>
  <tr><td>Eddystone</td><td>Service 0xFEAA (frames: UID / URL / TLM / EID)</td></tr>
  <tr><td>Capacity</td><td>Up to 40 tracked beacons</td></tr>
  <tr><td>Mode</td><td>Receive-only (no connection, no transmission)</td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for <b>authorized security testing and research</b>.<br/>
This tool only <b>reads public BLE broadcasts</b> - it does not connect, spoof, or transmit.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>What is the difference with the Apple BLE Sniff module?</b></h3>
<p>
Beacon Scan focuses on <b>location beacons</b> (iBeacon / Eddystone). Apple BLE Sniff focuses on Apple <b>Continuity</b> messages (AirPods battery, Handoff, hotspot...). Both are passive BLE readers but decode different advertisement types.
</p>

<h3><b>Can I clone or spoof a beacon?</b></h3>
<p>
This module is read-only. It identifies and decodes beacons; it does not broadcast them.
</p>

<h3><b>Why does an Eddystone-URL look truncated?</b></h3>
<p>
Eddystone-URL uses a compressed encoding (scheme prefix + known suffixes like <code>.com/</code>). Long URLs are shortened by the beacon itself to fit the advertisement; the module expands what is present.
</p>
