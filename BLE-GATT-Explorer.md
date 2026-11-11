<div align="center">
  <h1>🔍 BLE GATT Explorer</h1>
  <p>
    A generic <strong>Bluetooth Low Energy inspector</strong> running entirely on the Cardputer's
    built-in radio.<br/>
    Actively scan for nearby BLE devices, connect to one, enumerate its <strong>GATT</strong>
    services and characteristics (with Bluetooth-SIG friendly names), and then
    <strong>read</strong>, <strong>write</strong> hex bytes, and <strong>subscribe to
    notifications</strong> on any characteristic the device exposes - a pocket <code>gatttool</code>
    / nRF&nbsp;Connect, built to stay memory-safe on the tight BLE heap.
  </p>
</div>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Cardputer built-in BLE radio  (Bluedroid central, WiFi off)
         │
         ▼
[Scan]    4 s active scan → list advertisers (name or address + RSSI), up to 40
         │
         ▼
[Connect]   pick a device → open the GATT link (uses its advertised address type)
         │
         ▼
[Services]   enumerate services (up to 48), SIG 16-bit UUIDs shown by name
         │
         ▼
[Characteristics]   open ONE service → lazily discover its chars (up to 60)
                    each shown as  UUID [R/W/N/I]  + handle
         │
         ▼
[Interact]   R = read (hex)    W = write hex bytes    N = toggle notify (live hex)
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The Explorer turns WiFi off and brings up the ESP32's BLE stack (Bluedroid) as a <b>central</b>.
A 4-second <b>active scan</b> collects nearby advertisers - de-duplicated by address, capped at
<b>40</b> devices - each shown by its advertised name (or its address if nameless) with the RSSI.
Each entry also remembers the device's <b>address type</b> (public / random), which is needed to
connect reliably.
</p>
<p>
Connecting opens a GATT link and discovers the device's <b>services</b> (up to 48). Service
discovery is cheap; <b>characteristics are discovered lazily</b> - only when you open a service -
so a device with a huge attribute table (a BLE speaker, for instance) never allocates every
characteristic at once. Standard 16-bit <b>Bluetooth-SIG UUIDs</b> are resolved to a friendly
name (Battery, Device Info, HID, Heart Rate, Current Time, Nordic DFU, Eddystone, and more);
vendor 128-bit UUIDs are shown as the tail of the UUID (<code>…</code> + last 8 hex). The short
form of a standard UUID is printed as <code>0xXXXX</code>.
</p>
<p>
Each characteristic lists its <b>properties</b> - <code>R</code> (read), <code>W</code> (write or
write-without-response), <code>N</code> (notify), <code>I</code> (indicate) - plus its 16-bit
<b>handle</b>. From the characteristic view you can read the current value as hex, write hex bytes
you type in, or toggle a notification subscription and watch incoming values live.
</p>
<p>
The whole feature is written to be <b>memory-safe on the tight BLE heap</b>. It draws straight to
the screen (no 32&nbsp;KB off-screen sprite, which there isn't room for next to the BLE stack) and
guards every step against the remote device dropping the link mid-discovery. The ESP32 BLE library
is built <code>-fno-exceptions</code>, so a <code>bad_alloc</code> deep inside it cannot be caught -
it would call <code>std::terminate</code>. The fix is prevention: before opening a service it checks
free heap (skips char discovery below ~14&nbsp;KB, marking the list <b>partial!</b>), and it stops
adding characteristics past 60 entries or below ~9&nbsp;KB free. A single reused <code>BLEClient</code>
avoids the Bluedroid use-after-free that deleting one would cause.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>None extra - uses the Cardputer's <b>built-in BLE radio</b>. No Cap HAT required. WiFi is turned off while the Explorer is active.</p>

<hr/>

<h2>🧭 Screens &amp; Controls</h2>

<h3>1. Device list (scan results)</h3>
<p>Shows each advertiser as <code>name&nbsp;&nbsp;RSSI</code> (name truncated to 20 chars; address if unnamed). Header shows the live device count.</p>
<table>
  <tr><th>Keys</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Move up / down the device list</td></tr>
  <tr><td><code>Enter</code></td><td>Connect to the selected device, then enumerate its services</td></tr>
  <tr><td><code>r</code> / <code>R</code></td><td>Rescan (fresh 4&nbsp;s active scan)</td></tr>
  <tr><td><code>Backspace</code></td><td>Exit the Explorer</td></tr>
</table>

<h3>2. Services list</h3>
<p>Each row shows the short UUID and, for standard services, the SIG name. A failed or dropped connection shows <b>Connect failed</b> or <b>Device dropped the link</b> and returns you to the device list.</p>
<table>
  <tr><th>Keys</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Move up / down the services</td></tr>
  <tr><td><code>Enter</code></td><td>Open the service (lazily discovers its characteristics)</td></tr>
  <tr><td><code>Backspace</code></td><td>Disconnect, back to the device list</td></tr>
</table>

<h3>3. Characteristics list</h3>
<p>Each row shows the short UUID, the <code>[props]</code> (e.g. <code>[RWN]</code>), and the SIG name if known. The header shows the count and appends <b>partial!</b> if discovery was cut short to protect the heap.</p>
<table>
  <tr><th>Keys</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Move up / down the characteristics</td></tr>
  <tr><td><code>Enter</code></td><td>Open the characteristic</td></tr>
  <tr><td><code>Backspace</code></td><td>Back to the services list (stays connected)</td></tr>
</table>

<h3>4. Characteristic view</h3>
<p>Shows the service UUID + name, the characteristic UUID + name, the handle (<code>0x….</code>) and props. The last read/write result and any live notification are printed below.</p>
<table>
  <tr><th>Keys</th><th>Action</th></tr>
  <tr><td><code>R</code></td><td><b>Read</b> the value - shown as hex, first 16 bytes (only if the char is readable)</td></tr>
  <tr><td><code>W</code></td><td><b>Write</b>: type hex bytes (e.g. <code>01 ff a0</code>), up to 32 bytes, sent <b>with response</b> (only if the char is writable)</td></tr>
  <tr><td><code>N</code></td><td><b>Notify</b>: subscribe / unsubscribe; incoming notifications are shown live as hex (only if the char can notify)</td></tr>
  <tr><td><code>Backspace</code></td><td>Back to the characteristics list (unsubscribes first)</td></tr>
</table>
<p>Read, write, and notify are only acted on when the characteristic's properties allow them.</p>

<hr/>

<h2>🏷️ Resolved SIG UUIDs</h2>
<p>
Standard 16-bit UUIDs are shown with a friendly name. The built-in table covers:
</p>

<h4>Services</h4>
<table>
  <tr><th>UUID</th><th>Name</th><th>UUID</th><th>Name</th></tr>
  <tr><td><code>0x1800</code></td><td>Generic Access</td><td><code>0x1811</code></td><td>Alert Notification</td></tr>
  <tr><td><code>0x1801</code></td><td>Generic Attribute</td><td><code>0x1812</code></td><td>HID</td></tr>
  <tr><td><code>0x1802</code></td><td>Immediate Alert</td><td><code>0x1816</code></td><td>Cycling Speed</td></tr>
  <tr><td><code>0x1803</code></td><td>Link Loss</td><td><code>0x1818</code></td><td>Cycling Power</td></tr>
  <tr><td><code>0x1804</code></td><td>Tx Power</td><td><code>0x1819</code></td><td>Location/Nav</td></tr>
  <tr><td><code>0x1805</code></td><td>Current Time</td><td><code>0x181A</code></td><td>Environmental</td></tr>
  <tr><td><code>0x180A</code></td><td>Device Info</td><td><code>0x181C</code></td><td>User Data</td></tr>
  <tr><td><code>0x180D</code></td><td>Heart Rate</td><td><code>0x1822</code></td><td>Pulse Oximeter</td></tr>
  <tr><td><code>0x180F</code></td><td>Battery</td><td><code>0xFE2C</code></td><td>Google Fast Pair</td></tr>
  <tr><td><code>0x1810</code></td><td>Blood Pressure</td><td><code>0xFEAA</code></td><td>Eddystone</td></tr>
  <tr><td><code>0xFD6F</code></td><td>Exposure Notif</td><td><code>0xFE59</code></td><td>Nordic DFU</td></tr>
</table>

<h4>Characteristics</h4>
<table>
  <tr><th>UUID</th><th>Name</th><th>UUID</th><th>Name</th></tr>
  <tr><td><code>0x2A00</code></td><td>Device Name</td><td><code>0x2A28</code></td><td>Software Rev</td></tr>
  <tr><td><code>0x2A01</code></td><td>Appearance</td><td><code>0x2A29</code></td><td>Manufacturer</td></tr>
  <tr><td><code>0x2A04</code></td><td>Pref Conn Params</td><td><code>0x2A2A</code></td><td>IEEE Cert</td></tr>
  <tr><td><code>0x2A05</code></td><td>Service Changed</td><td><code>0x2A2B</code></td><td>Current Time</td></tr>
  <tr><td><code>0x2A06</code></td><td>Alert Level</td><td><code>0x2A37</code></td><td>Heart Rate Meas</td></tr>
  <tr><td><code>0x2A07</code></td><td>Tx Power Level</td><td><code>0x2A38</code></td><td>Body Sensor Loc</td></tr>
  <tr><td><code>0x2A19</code></td><td>Battery Level</td><td><code>0x2A46</code></td><td>New Alert</td></tr>
  <tr><td><code>0x2A23</code></td><td>System ID</td><td><code>0x2A4A</code></td><td>HID Info</td></tr>
  <tr><td><code>0x2A24</code></td><td>Model Number</td><td><code>0x2A4B</code></td><td>Report Map</td></tr>
  <tr><td><code>0x2A25</code></td><td>Serial Number</td><td><code>0x2A4D</code></td><td>HID Report</td></tr>
  <tr><td><code>0x2A26</code></td><td>Firmware Rev</td><td><code>0x2A4E</code></td><td>Protocol Mode</td></tr>
  <tr><td><code>0x2A27</code></td><td>Hardware Rev</td><td><code>0x2A50</code></td><td>PnP ID</td></tr>
  <tr><td><code>0x2A6D</code></td><td>Pressure</td><td><code>0x2A6E</code></td><td>Temperature</td></tr>
  <tr><td><code>0x2A6F</code></td><td>Humidity</td><td></td><td></td></tr>
</table>
<p>Any UUID not in the table (including all vendor 128-bit UUIDs) is shown as its short/tail form with no name.</p>

<hr/>

<h2>🖥️ Serial Commands</h2>
<p>
<b>None.</b> The BLE GATT Explorer is an interactive, on-screen tool only - it has no serial
console interface. Drive it entirely from the Cardputer keyboard. (For a serial-driven BLE
client, see the Chameleon feature's <code>chameleon</code> commands, which target a specific
device over the Nordic UART Service.)
</p>

<hr/>

<h2>🧪 Usage Walkthrough</h2>
<ol>
  <li>Open <b>BLE GATT Explorer</b> from the main menu. It scans for 4&nbsp;s and lists what it hears.</li>
  <li><code>;</code>/<code>.</code> to the device you want (press <code>R</code> to rescan if it isn't listed), then <code>Enter</code> to connect.</li>
  <li>On the <b>Services</b> list, open one with <code>Enter</code> - say <b>Battery</b> (<code>0x180F</code>).</li>
  <li>In its characteristics, select <b>Battery Level</b> (<code>0x2A19</code>, usually <code>[RN]</code>) and <code>Enter</code>.</li>
  <li>Press <code>R</code> to read: you'll see the battery percentage as a single hex byte (e.g. <code>RD 5A</code> = 90%).</li>
  <li>Press <code>N</code> to subscribe; when the device pushes an update you'll see the live hex. Press <code>N</code> again or <code>Backspace</code> to unsubscribe.</li>
  <li>To <b>write</b>, open a writable characteristic, press <code>W</code>, type the bytes as hex (<code>01 ff a0</code>), and confirm - up to 32 bytes are sent with response.</li>
  <li><code>Backspace</code> walks back out: char list → services (still connected) → device list (disconnects) → exit.</li>
</ol>

<hr/>

<h2>⚠️ Gotchas / Notes</h2>
<ul>
  <li><b>No pairing / bonding.</b> The Explorer connects as an unpaired central, so it can only read/write characteristics that don't require an encrypted link. Encrypted or authenticated characteristics may return nothing or refuse the write.</li>
  <li><b>Devices may drop an unpaired client.</b> Some peripherals (BLE speakers, phones) close the link during discovery; the Explorer detects this (<b>Device dropped the link</b>) and never touches freed service/char pointers.</li>
  <li><b>partial!</b> in the characteristics header means discovery stopped early to protect the heap (below ~14&nbsp;KB free before opening, past 60 chars, or below ~9&nbsp;KB mid-discovery). Reconnect or pick a lighter service to see the rest.</li>
  <li><b>Writes are always "with response."</b> Even for write-without-response characteristics the value is sent with response.</li>
  <li><b>WiFi is off</b> while the Explorer runs; it is restored when you leave for a WiFi feature.</li>
  <li><b>Read/notify display is truncated</b> - reads show the first 16 bytes, notifications are formatted into an ~80-byte buffer.</li>
</ul>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Role</td><td>BLE central (Bluedroid), read / inspect / interact tool</td></tr>
  <tr><td>Scan</td><td>Active scan, 4&nbsp;s, de-duped by address, up to 40 devices, name or address + RSSI + address type</td></tr>
  <tr><td>Services</td><td>Up to 48 per device; SIG 16-bit names resolved, custom shown as <code>…</code>+tail</td></tr>
  <tr><td>Characteristics</td><td>Lazily discovered per service, up to 60; props R/W/N/I + 16-bit handle</td></tr>
  <tr><td>Read</td><td>Value shown as hex (first 16 bytes)</td></tr>
  <tr><td>Write</td><td>Hex entered from the keyboard, up to 32 bytes, write-with-response</td></tr>
  <tr><td>Notify</td><td>Subscribe / unsubscribe, live hex of incoming notifications</td></tr>
  <tr><td>Memory</td><td>No off-screen sprite; heap-guarded discovery (14&nbsp;KB / 9&nbsp;KB thresholds); single reused BLEClient</td></tr>
  <tr><td>Radio</td><td>Built-in ESP32 BLE (WiFi off while active)</td></tr>
  <tr><td>Serial</td><td>None (on-screen tool only)</td></tr>
</table>

<hr/>

<h2>🔗 See Also</h2>
<p>
Other built-in BLE features that are <b>passive</b> (receive-only) rather than interactive:
</p>
<ul>
  <li><b><a href="Beacon-Scan">Beacon Scan</a></b> - decodes iBeacon / Eddystone location broadcasts (no connection).</li>
  <li><b><a href="Apple-BLE-Sniff">Apple BLE Sniff</a></b> - decodes Apple Continuity advertisements (AirPods, Handoff, hotspot).</li>
</ul>
<p>The GATT Explorer is the only built-in feature that <i>connects</i> and interacts with a device's attribute table.</p>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for <b>authorized security testing and research</b>, on devices you own or are
permitted to assess. Writing to a characteristic can change a device's state - do it only when you
understand the effect.
</p>
