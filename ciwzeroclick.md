<div align="center">
  <h1>📡 CIW Zeroclick</h1>
  <p>
    SSID Injection Testing Framework for IoT & WiFi device security assessment.<br/>
    Broadcasts crafted SSID payloads to detect parsing vulnerabilities, buffer overflows, and command injection flaws in nearby devices.
  </p>
  <p>
    Based on <a href="https://github.com/V33RU/CommandInWiFi-Zeroclick"><b>CommandInWiFi-Zeroclick</b></a> by <b>V33RU</b>.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
CIW Zeroclick Menu
        │
        ▼
[1] Select Categories → choose payload types (14 categories)
        │
        ▼
[2] Start Attack → loads payloads from SD, starts WiFi AP
        │
        ▼
[3] SSID Rotation → broadcasts each payload as AP name
        │
        ▼
[4] Device Monitoring → tracks connections & disconnections
        │
        ▼
[5] Crash Detection → alerts on quick disconnect (<10s)
        │
        ▼
[6] View Results → devices list & crash alerts

</pre>
</div>

<hr/>

<h2>🎯 How It Works</h2>
<p>
WiFi devices constantly scan for available networks. When a device encounters an SSID, it must <b>parse the network name</b> to display it in its UI, store it in logs, or process it internally.<br/><br/>
CIW Zeroclick exploits this by broadcasting <b>specially crafted SSIDs</b> containing:
</p>
<ul>
  <li><b>Command injection</b> sequences (<code>|reboot|</code>, <code>$(cmd)</code>, <code>`cmd`</code>)</li>
  <li><b>Buffer overflow</b> patterns (oversized strings, boundary values)</li>
  <li><b>Format string</b> attacks (<code>%s%s%s%s</code>, <code>%n%n%n</code>)</li>
  <li><b>Escape sequences</b> (ANSI terminal escapes, control characters)</li>
  <li><b>Serialization attacks</b> (JSON/XML/YAML injection, SQL injection)</li>
  <li><b>And more...</b> (XSS, path traversal, CRLF, Log4Shell, NoSQL, heap spray)</li>
</ul>
<p>
If a device <b>crashes, reboots, or disconnects abruptly</b> after encountering a specific payload, it indicates a potential vulnerability in the device's SSID parsing logic.
</p>

<hr/>

<h2>📦 Payload Categories (14)</h2>
<table>
  <tr><th>#</th><th>Category</th><th>Count</th><th>Description</th></tr>
  <tr><td>1</td><td><code>wifi_cmd</code></td><td>25</td><td>Command injection (pipe, backtick, subshell, semicolon)</td></tr>
  <tr><td>2</td><td><code>wifi_overflow</code></td><td>26</td><td>Buffer overflow (oversized, boundary, null-fill, patterns)</td></tr>
  <tr><td>3</td><td><code>wifi_fmt</code></td><td>15</td><td>Format string (%s, %n, %x, %p, positional)</td></tr>
  <tr><td>4</td><td><code>wifi_probe</code></td><td>14</td><td>Encoding probes (null bytes, UTF-8 edge cases, BOM, RTL)</td></tr>
  <tr><td>5</td><td><code>wifi_esc</code></td><td>8</td><td>Terminal escape sequences (ANSI clear, OSC title, color)</td></tr>
  <tr><td>6</td><td><code>wifi_serial</code></td><td>13</td><td>Serialization attacks (JSON, XML, SQL, YAML, SSTI, DDE)</td></tr>
  <tr><td>7</td><td><code>wifi_enc</code></td><td>8</td><td>Encoding bypasses (fullwidth Unicode, URL-encoding, HTML entities)</td></tr>
  <tr><td>8</td><td><code>wifi_chain</code></td><td>8</td><td>Multi-SSID chained attacks (split payloads across rotations)</td></tr>
  <tr><td>9</td><td><code>wifi_heap</code></td><td>8</td><td>Heap exploitation patterns (dlmalloc, canaries, spray)</td></tr>
  <tr><td>10</td><td><code>wifi_xss</code></td><td>8</td><td>Cross-site scripting (script tags, event handlers, iframe)</td></tr>
  <tr><td>11</td><td><code>wifi_path</code></td><td>6</td><td>Path traversal (../../../, URL-encoded, /proc/self)</td></tr>
  <tr><td>12</td><td><code>wifi_crlf</code></td><td>6</td><td>HTTP header injection (Set-Cookie, Location, smuggling)</td></tr>
  <tr><td>13</td><td><code>wifi_jndi</code></td><td>6</td><td>Log4Shell / JNDI (LDAP, DNS, RMI, env leak)</td></tr>
  <tr><td>14</td><td><code>wifi_nosql</code></td><td>6</td><td>NoSQL / LDAP injection (MongoDB operators, LDAP filter)</td></tr>
  <tr><td></td><td><b>Total</b></td><td><b>157</b></td><td></td></tr>
</table>

<hr/>

<h2>📱 Cardputer UI</h2>

<h3>Main Menu</h3>
<ul>
  <li><b>Select Categories</b> → toggle individual categories on/off with checkboxes</li>
  <li><b>[START] Attack</b> → load payloads and begin broadcasting</li>
  <li><b>View Devices</b> → list of devices that connected during broadcast</li>
  <li><b>View Alerts</b> → crash alerts (devices that disconnected in &lt;10 seconds)</li>
  <li><b>Set Rotation</b> → configure SSID rotation interval (1–3600 seconds, default 5s)</li>
</ul>

<h3>Broadcast Screen</h3>
<pre>
CIW Broadcasting

SSID: |reboot|
Payload: 3/157
Cat: wifi_cmd
Devices: 2
Alerts: 1
Next: 3s

;/. prev/next  BS stop
</pre>

<hr/>

<h2>🌐 Web Dashboard</h2>
<p>
Accessible from the Admin Console (<code>/evil-menu</code> → <b>CIW Zeroclick</b>) or directly at <code>/ciw</code>.
</p>
<ul>
  <li><b>Category selector</b> — click to toggle categories before deploying</li>
  <li><b>Start / Stop</b> — control broadcast remotely</li>
  <li><b>Live status</b> — current SSID, payload index, device count, alert count</li>
  <li><b>Devices panel</b> — MAC addresses + triggering SSID for each connected device</li>
  <li><b>Alerts panel</b> — crash alerts with MAC, SSID, and disconnect duration</li>
</ul>

<h3>Web API Endpoints</h3>
<table>
  <tr><th>Method</th><th>Endpoint</th><th>Description</th></tr>
  <tr><td>GET</td><td><code>/ciw</code></td><td>Dashboard HTML page</td></tr>
  <tr><td>GET</td><td><code>/api/ciw/payloads</code></td><td>List all payloads (JSON)</td></tr>
  <tr><td>GET</td><td><code>/api/ciw/payloads?cat=wifi_cmd</code></td><td>Filter by category</td></tr>
  <tr><td>POST</td><td><code>/api/ciw/deploy</code></td><td>Start broadcast (body: <code>cats=wifi_cmd,wifi_fmt</code>)</td></tr>
  <tr><td>POST</td><td><code>/api/ciw/stop</code></td><td>Stop broadcast</td></tr>
  <tr><td>GET</td><td><code>/api/ciw/status</code></td><td>Current status (JSON)</td></tr>
  <tr><td>GET</td><td><code>/api/ciw/devices</code></td><td>Connected devices (JSON)</td></tr>
  <tr><td>GET</td><td><code>/api/ciw/alerts</code></td><td>Crash alerts (JSON)</td></tr>
</table>

<hr/>

<h2>💻 Serial Commands</h2>
<table>
  <tr><th>Command</th><th>Description</th></tr>
  <tr><td><code>ciw_start</code></td><td>Load payloads and start broadcasting</td></tr>
  <tr><td><code>ciw_stop</code></td><td>Stop broadcast</td></tr>
  <tr><td><code>ciw_status</code></td><td>Show current status (broadcasting, payload index, devices, alerts)</td></tr>
</table>

<hr/>

<h2>📁 SD Card Structure</h2>
<pre>
/evil/
  └── ciw/
       └── payloads.json    ← 157 default payloads (auto-created on first use)
</pre>
<p>
The <code>payloads.json</code> file is automatically generated on first launch if not present.<br/>
You can also <b>edit it manually</b> to add custom payloads. Format:
</p>
<pre>
[
  {"t":"|reboot|", "c":"wifi_cmd", "d":"Pipe operator reboot"},
  {"t":"AAAA...","c":"wifi_overflow","d":"32-byte A fill"},
  ...
]
</pre>
<ul>
  <li><code>t</code> — payload text (used as SSID, max 32 chars)</li>
  <li><code>c</code> — category name (must match one of the 14 categories)</li>
  <li><code>d</code> — description (for reference only)</li>
</ul>

<hr/>

<h2>🔍 Crash Detection</h2>
<p>
When a device connects to the broadcast AP and <b>disconnects within 10 seconds</b>, it is flagged as a potential crash:
</p>
<ul>
  <li>The <b>LED turns red</b> momentarily</li>
  <li>An <b>alert entry</b> is created with the device MAC, triggering SSID, and disconnect duration</li>
  <li>Up to <b>10 alerts</b> are stored in a circular buffer</li>
  <li>Alerts are visible on the Cardputer screen, web dashboard, and serial output</li>
</ul>
<p>
<b>Note:</b> A quick disconnect does not guarantee a crash — the device may have simply moved away or rejected the AP. Further investigation (device logs, firmware analysis) is needed to confirm the root cause.
</p>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Context</th><th>Keys</th><th>Action</th></tr>
  <tr><td>Menu</td><td><code>;</code> / <code>.</code></td><td>Navigate up / down</td></tr>
  <tr><td>Menu</td><td><code>Enter</code></td><td>Select / toggle category</td></tr>
  <tr><td>Menu</td><td><code>Backspace</code></td><td>Back to main menu</td></tr>
  <tr><td>Broadcast</td><td><code>;</code> / <code>.</code></td><td>Previous / next payload (manual)</td></tr>
  <tr><td>Broadcast</td><td><code>Backspace</code></td><td>Stop broadcast and return</td></tr>
  <tr><td>Rotation</td><td><code>0-9</code></td><td>Type interval value</td></tr>
  <tr><td>Rotation</td><td><code>Enter</code></td><td>Confirm interval</td></tr>
</table>

<hr/>

<h2>📑 Example Serial Output</h2>
<pre>
CIW: Created default payloads.json on SD
CIW: Loaded 157 payloads
CIW: Broadcasting started - 157 payloads
CIW: First SSID: |reboot|
CIW: Rotated to [2/157] &reboot&
CIW: Device connected AA:BB:CC:DD:EE:FF
CIW: Rotated to [3/157] `reboot`
CIW: ALERT crash detected! Duration: 847ms
CIW: Rotated to [4/157] $reboot$
CIW: Broadcasting stopped
</pre>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
This module is designed for <b>authorized security testing and research only</b>.<br/>
It evaluates device behavior under abnormal WiFi SSID input conditions.<br/>
Use <b>ethically, legally, and only on devices you own or have written authorization to test</b>.<br/>
Unauthorized wireless interference may be illegal in your jurisdiction.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>Will this actually hack/exploit devices?</b></h3>
<p>
No. CIW Zeroclick is a <b>detection tool</b>, not an exploit framework. It broadcasts strings that <i>would</i> be dangerous if a device passes SSIDs to a shell or parser unsanitized. It detects <b>behavioral anomalies</b> (crash, reboot, disconnect) — confirming root cause requires separate device-side analysis.
</p>

<h3><b>Can I add my own custom payloads?</b></h3>
<p>
Yes. Edit <code>/evil/ciw/payloads.json</code> on the SD card. Add entries in the format <code>{"t":"your_payload","c":"wifi_cmd","d":"description"}</code>. The category must be one of the 14 predefined categories. SSIDs are limited to 32 characters.
</p>

<h3><b>Why does the broadcast stop other WiFi features?</b></h3>
<p>
CIW uses the ESP32 in <b>AP mode</b> to broadcast the crafted SSIDs. This replaces any active captive portal or AP. When you stop the broadcast, WiFi mode is restored to <code>APSTA</code>.
</p>

<h3><b>What devices are most likely to be affected?</b></h3>
<p>
IoT devices, embedded systems, routers, and older firmware implementations that parse SSIDs without proper input sanitization are most susceptible. Modern smartphones and laptops generally handle malformed SSIDs safely.
</p>

<h3><b>How does chained mode (wifi_chain) work?</b></h3>
<p>
Some payloads are split across multiple SSIDs. If a device caches and concatenates SSIDs from sequential scans (e.g., in a log file), the combined result forms a complete attack string. This tests for <b>persistent storage injection</b> rather than single-parse vulnerabilities.
</p>
