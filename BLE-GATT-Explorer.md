<div align="center">
  <h1>🔍 BLE GATT Explorer</h1>
  <p>
    A generic Bluetooth Low Energy inspector.<br/>
    Scan for nearby BLE devices, connect, enumerate their GATT services and
    characteristics, then <strong>read</strong>, <strong>write</strong>, and
    <strong>subscribe to notifications</strong> on any characteristic - all from
    the Cardputer, using the built-in BLE radio.
  </p>
</div>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Built-in BLE radio (hardware)
         │
         ▼
[Scan]  4s active scan → list devices (name or address + RSSI)
         │
         ▼
[Connect]  pick a device → open the GATT link
         │
         ▼
[Services]  enumerate services (SIG names resolved)
         │
         ▼
[Characteristics]  open a service → list its chars with [R/W/N/I] props
         │
         ▼
[Interact]  R=read  W=write hex  N=toggle notify
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The Explorer turns WiFi off and brings up the ESP32's BLE stack as a <b>central</b>.
A 4-second <b>active scan</b> collects nearby advertisers (up to 40), each shown by
its advertised name (or its address if nameless) together with the RSSI.<br/><br/>
Connecting opens a GATT link and discovers the device's <b>services</b> (up to 48).
Characteristics are discovered <b>lazily</b> - only when you open a service - so a
device with a huge attribute table (a BLE speaker, for example) never allocates
every characteristic at once. Standard 16-bit Bluetooth-SIG UUIDs are shown with a
<b>friendly name</b> (Battery, Device Info, HID, Heart Rate, Current Time, and
more); vendor 128-bit UUIDs are shown as the tail of the UUID.<br/><br/>
Each characteristic lists its <b>properties</b> - <code>R</code> (read),
<code>W</code> (write / write-no-response), <code>N</code> (notify),
<code>I</code> (indicate) - plus its handle. From the characteristic view you can
read the current value as hex, write hex bytes you type in, or toggle a
notification subscription and watch incoming values live.<br/><br/>
The whole feature is written to be memory-safe on the tight BLE heap: it draws
straight to the screen (no off-screen sprite) and guards every step against the
remote device dropping the link mid-discovery.
</p>

<hr/>

<h2>🎛️ Controls</h2>

<h3>Device list</h3>
<ul>
  <li><code>;</code> / <code>.</code> - move up / down the device list</li>
  <li><code>Enter</code> - connect to the selected device</li>
  <li><code>r</code> / <code>R</code> - rescan</li>
  <li><code>Backspace</code> - exit the Explorer</li>
</ul>

<h3>Services list</h3>
<ul>
  <li><code>;</code> / <code>.</code> - move up / down the services</li>
  <li><code>Enter</code> - open the service (discovers its characteristics)</li>
  <li><code>Backspace</code> - disconnect, back to the device list</li>
</ul>

<h3>Characteristics list</h3>
<ul>
  <li><code>;</code> / <code>.</code> - move up / down the characteristics</li>
  <li><code>Enter</code> - open the characteristic</li>
  <li><code>Backspace</code> - back to the services list (stays connected)</li>
</ul>

<h3>Characteristic view</h3>
<ul>
  <li><code>R</code> - read the value (shown as hex, first 16 bytes)</li>
  <li><code>W</code> - write: type hex bytes (e.g. <code>01 ff a0</code>), up to 32 bytes, written with response</li>
  <li><code>N</code> - toggle notify: subscribe / unsubscribe; incoming notifications are shown live as hex</li>
  <li><code>Backspace</code> - back to the characteristics list (unsubscribes first)</li>
</ul>
<p>Read, write, and notify are only offered when the characteristic's properties allow them.</p>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Role</td><td>BLE central (Bluedroid), read / inspect tool</td></tr>
  <tr><td>Scan</td><td>Active scan, 4 s, up to 40 devices, name or address + RSSI</td></tr>
  <tr><td>Services</td><td>Up to 48 per device, SIG 16-bit names resolved</td></tr>
  <tr><td>Characteristics</td><td>Lazily discovered per service (up to 60), props R/W/N/I + handle</td></tr>
  <tr><td>Read</td><td>Value shown as hex (first 16 bytes)</td></tr>
  <tr><td>Write</td><td>Hex entered via keyboard, up to 32 bytes, write-with-response</td></tr>
  <tr><td>Notify</td><td>Subscribe / unsubscribe, live hex of incoming notifications</td></tr>
  <tr><td>Memory</td><td>No off-screen sprite; heap-guarded discovery (drops handled safely)</td></tr>
  <tr><td>Radio</td><td>Built-in ESP32 BLE (WiFi turned off while active)</td></tr>
</table>
