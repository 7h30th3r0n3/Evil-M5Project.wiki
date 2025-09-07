<div align="center">
  <h1>🛰️SSDP / UPnP Device Poisoning</h1>
  <p>
    A tool for simulating many UPnP/SSDP devices from Evil and lead to portal page when a device is poisoned.<br/>
    Responds to <code>M-SEARCH</code> with configurable device types, names, and counts (1–300).<br/>
    Includes on-device UI, selective type picker, and SD-backed friendly names.
  </p>
</div>

<hr/>

<h2>⚠️ Legal & Safety</h2>
<p>
Use strictly in controlled environments where you have authorization. Flooding SSDP can confuse or degrade nearby hosts
(Windows/macOS/Smart TVs). This project is for testing, demos and protocol education only.
</p>

<hr/>

<h2>💡 What It Does</h2>
<ul>
  <li>Listens on SSDP multicast <code>239.255.255.250:1900/UDP</code>.</li>
  <li>Parses incoming <code>M-SEARCH</code> and classifies the search target (<code>ST</code>): <code>ssdp:all</code>, <code>upnp:rootdevice</code>, specific <code>urn:...:device:...</code>, or <code>uuid:...</code>.</li>
  <li>Replies unicast with HTTP/1.1 200 OK payload (UPnP style), per device:
    <ul>
      <li>Headers: <code>CACHE-CONTROL</code>, <code>EXT</code>, <code>LOCATION</code>, <code>SERVER</code>, <code>ST</code>, <code>USN</code>.</li>
      <li><code>LOCATION</code> points to <code>/desc&lt;N&gt;.xml</code> served by the embedded HTTP server.</li>
    </ul>
  </li>
  <li>Serves:
    <ul>
      <li><code>/desc&lt;N&gt;.xml</code> → Minimal UPnP device description with chosen <code>deviceType</code>, friendlyName, UDN (UUID v4), and a stubbed <code>ConnectionManager</code> service.</li>
      <li><code>/cmr.xml</code>, <code>/cmr_control</code>, <code>/cmr_event</code> → valid endpoints to avoid 404s during client probing.</li>
    </ul>
  </li>
</ul>

<hr/>

<h2>🚀 Quick Start (Device UI Flow)</h2>
<ol>
  <li><b>Device Count</b>: prompt — “How many devices? (1-300)” → choose total simulated devices.</li>
  <li><b>Name Source</b>:
    <ul>
      <li><b>Use SD list?</b> → if “Yes”, reads <code>/evil/config/SSDPName.txt</code> (one name per line).</li>
      <li><b>Custom name?</b> → if “No”, type one base name; it will be reused/suffixed for all devices as needed.</li>
    </ul>
  </li>
  <li><b>Type Picker</b>:
    <ul>
      <li>Screen lists the available UPnP device types (shown <i>short</i>, e.g. <code>MediaServer</code> instead of full URN).</li>
      <li>Top line is “Select All”.</li>
      <li>Use <code>;</code>/<code>.</code> to move the cursor, <code>x</code> to toggle, <code>Enter</code> to validate.</li>
    </ul>
  </li>
  <li><b>Run</b>: the main screen shows
    <ul>
      <li><b>M-SEARCH recv</b> → number of discovery requests seen</li>
      <li><b>SSDP sent</b> → total responses sent</li>
      <li><b>Client</b> → last requester IP</li>
      <li>Press <b>Backspace</b> to stop</li>
    </ul>
  </li>
</ol>

<hr/>

<h2>🧩 Device Types</h2>
<p>
<pre><code>
MediaServer
MediaRenderer
Printer
Scanner
InternetGatewayDevice
LANDevice
DimmableLight
Camera
</code></pre>

<p><b>Tip</b>: To get an even spread of icons in Windows “Network” view, keep a varied mix of types enabled.</p>

<hr/>

<h2>🗂️ SD Card Layout</h2>
<pre>
/evil/config/SSDPName.txt   ← optional friendly names, one per line
</pre>
<ul>
  <li>If you provide <code>N</code> names and simulate <code>&gt; N</code> devices, names are recycled with suffixes (e.g. <code>Name-42</code>).</li>
  <li>If the file is missing, fallback names are used (<code>Evil-000</code>, <code>Evil-001</code>, …).</li>
</ul>

<hr/>

<h2>🖥️ On-Device Menus & Controls</h2>
<table>
  <tr><th>Context</th><th>Key(s)</th><th>Action</th></tr>
  <tr><td>Type Picker</td><td>;</td><td>Move up</td></tr>
  <tr><td>Type Picker</td><td>.</td><td>Move down</td></tr>
  <tr><td>Type Picker</td><td>x</td><td>Toggle current (or Select All on first line)</td></tr>
  <tr><td>Type Picker</td><td>Enter</td><td>Validate selection</td></tr>
  <tr><td>Running</td><td>Backspace</td><td>Stop &amp; return</td></tr>
</table>

<hr/>

<h2>🧠 Internals</h2>

<h3>Core Functions</h3>
<ul>
  <li><code>classifyST(st, normalized)</code> → categorizes <code>ST</code> into: <code>SK_All</code>, <code>SK_Root</code>, <code>SK_DevType</code>, <code>SK_UUID</code>, <code>SK_Other</code>.</li>
  <li><code>loadDeviceNames()</code> → reads <code>SSDPName.txt</code> into a fixed array of <code>NAME_MAX_LEN+1</code> strings (bounded, trimmed).</li>
  <li><code>prepareDevices()</code> → builds <code>ssdpDeviceCount</code> entries: UUID v4 + type chosen cyclically among <i>enabled</i> types.</li>
  <li><code>registerScpdRoutesOnce()</code> → sets up <code>/cmr.xml</code>, stubs, and dynamic <code>/desc&lt;N&gt;.xml</code> handler.</li>
  <li><code>selectTypesUI()</code> → “Select All” + per-type toggle list (cursor <code>&gt;</code> on the left, checkboxes <code>[X]</code>/<code>[ ]</code>).</li>
  <li><code>updateFakeSSDPUI()</code> → runtime counters and last request info.</li>
  <li><code>fakeSSDP()</code> → main loop: prompt → prepare → listen → respond until Backspace.</li>
</ul>

<h3>HTTP/UPnP Endpoints</h3>
<ul>
  <li><code>/desc&lt;N&gt;.xml</code> (200 OK, <code>text/xml</code>) → a minimal UPnP device description containing:
    <ul>
      <li><code>&lt;deviceType&gt;</code> ← from <code>kTypes[]</code></li>
      <li><code>&lt;friendlyName&gt;</code> ← from SD/custom/generated</li>
      <li><code>&lt;UDN&gt;uuid:xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx</code></li>
      <li><code>&lt;serviceList&gt;</code> with <code>ConnectionManager:1</code> (SCPD/control/event URLs provided)</li>
    </ul>
  </li>
  <li><code>/cmr.xml</code> (SCPD), <code>/cmr_control</code>, <code>/cmr_event</code> → present to satisfy common client fetches.</li>
</ul>

<h3>SSDP Reply Format</h3>
<pre><code>HTTP/1.1 200 OK
CACHE-CONTROL: max-age=1800
EXT:
LOCATION: http://&lt;ip&gt;:80/desc&lt;N&gt;.xml
SERVER: ESP32/3.0 UPnP/1.0 EvilCardputer/1.4.5
ST: &lt;requested ST or device type&gt;
USN: uuid:&lt;uuid&gt;::&lt;ST or deviceType&gt;
CONTENT-LENGTH: 0
</code></pre>

<hr/>

<h2>🧪 Wireshark Tips</h2>
<ul>
  <li>Capture filter: <code>udp dst port 1900 or udp src port 1900</code></li>
  <li>Display filters:
    <ul>
      <li>All discoveries: <code>udp.port == 1900</code></li>
      <li>Only our replies (HTTP over UDP): <code>http && udp</code></li>
      <li>Requests to us (from last client): <code>ip.addr == &lt;client_ip&gt; && udp.port == 1900</code></li>
    </ul>
  </li>
  <li>Look for <code>M-SEARCH</code> requests and matching 200 OK bursts.</li>
</ul>

<hr/>

<h2>📌 Notes on Behavior</h2>
<ul>
  <li><b>Device selection</b>: If your device count exceeds the number of names, names are recycled with an index suffix.</li>
  <li><b>Type selection</b>: Devices are assigned types by cycling through <em>enabled</em> entries in <code>kTypes[]</code>.</li>
  <li><b>rootdevice</b>: When the requester asks for <code>upnp:rootdevice</code>, replies use the root ST and USN flavor.</li>
  <li><b>uuid</b>: A direct <code>uuid:...</code> query returns only the single matching device.</li>
</ul>

<hr/>

<h2>📄 Appendix — Example <code>SSDPName.txt</code></h2>
<pre>
Skynet-Hub
Vault-Door
R2-Unit
Neo-Bridge
Blade-NAS
...
</pre>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Do not use on networks without explicit permission. The authors and maintainers are not responsible for misuse or damage.
</p>
