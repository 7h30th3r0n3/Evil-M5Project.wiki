<div align="center">
  <h1>🔊 BLE NameFlood</h1>
  <p>
    A tool that rapidly cycles Bluetooth Low Energy advertisement names for stress‑testing,<br/>
    UI/UX validation, BLE discovery robustness, and wireless stack behavior analysis.<br/>
    Supports RANDOM emoji/ASCII names or SD‑card provided lists, with SLOW / NORMAL / TURBO modes.
  </p>
</div>

<hr/>

<h2>⚠️ Legal & Safety</h2>
<p>
Use strictly in controlled environments with explicit authorization.  
Aggressive BLE name flooding may confuse or degrade nearby devices (Android/iOS/IoT/TVs).  
Provided exclusively for research, demonstrations, and BLE protocol education.
</p>

<hr/>

<h2>💡 What It Does</h2>
<ul>
  <li>Initializes BLE with a <b>randomized static MAC address</b>, refreshed on each advertising cycle.</li>
  <li>Cycles advertisement <b>device names</b> at user‑selected intervals (5ms–500ms).</li>
  <li>Two name sources:
    <ul>
      <li><b>RANDOM</b> → High‑entropy ASCII + emoji generator (≤29 bytes)</li>
      <li><b>SD FILE</b> → Loads from <code>/evil/ble/names.txt</code> (auto‑created with default names)</li>
    </ul>
  </li>
  <li>Updates:
    <ul>
      <li>AdvertisementData (flags + name)</li>
      <li>ScanResponseData (name)</li>
      <li>DeviceName</li>
      <li>Random MAC via <code>esp_ble_gap_set_rand_addr()</code></li>
    </ul>
  </li>
  <li>UI shows:
    <ul>
      <li><b>NAME</b> – Current broadcast name</li>
      <li><b>ADS</b> – Advertisement counter</li>
      <li><b>TIME</b> – Runtime (MM:SS)</li>
      <li><b>RATE</b> – Ads/sec live meter</li>
    </ul>
  </li>
  <li>LED behavior:
    <ul>
      <li><b>NORMAL / SLOW</b> → RGB rotation</li>
      <li><b>TURBO</b> → Rainbow wheel animation</li>
    </ul>
  </li>
</ul>

<hr/>

<h2>🚀 Quick Start (Device UI Flow)</h2>
<ol>
  <li><b>Name Source</b>  
    Startup prompt:
    <ul>
      <li>Yes → RANDOM generator</li>
      <li>No → Load <code>/evil/ble/names.txt</code> (created automatically if missing)</li>
    </ul>
  </li>

  <li><b>Main UI</b>
    <ul>
      <li>Header: “BLE NameFlood”</li>
      <li>Mode: RANDOM or SD FILE</li>
      <li>Speed: NORMAL by default</li>
    </ul>
  </li>

  <li><b>Speed Modes</b>  
    <table>
      <tr><th>Key</th><th>Mode</th><th>Interval</th></tr>
      <tr><td><code>t</code></td><td>TURBO</td><td>~5ms</td></tr>
      <tr><td><code>s</code></td><td>SLOW</td><td>~500ms</td></tr>
      <tr><td><code>n</code></td><td>NORMAL</td><td>~55ms</td></tr>
    </table>
  </li>

  <li><b>Running Screen</b>
    <ul>
      <li>NAME → Live advertisement name</li>
      <li>ADS → Sent advertisements</li>
      <li>TIME → Elapsed MM:SS</li>
      <li>RATE → Ads/sec calculation refreshed every second</li>
      <li>Press <b>Backspace</b> to stop</li>
    </ul>
  </li>
</ol>

<hr/>

<h2>🧩 Random Name Generator</h2>
<p>Generates UTF‑8‑safe names respecting the BLE 29‑byte limit.</p>

<pre><code>
ASCII: A-Z a-z 0-9 !@#$%&*-_=+?
Emoji probability: 35%
Ensures: length_bytes(name) ≤ 29
</code></pre>

<p>Example outputs:</p>
<pre><code>
😈Aq9Kf4
🔥xZQ8@7!😱
L0r!💣Neo
👾T7_s3+9
</code></pre>

<hr/>

<h2>🗂️ SD Card Layout</h2>
<pre>
/evil/ble/names.txt
</pre>

<ul>
  <li>Auto‑generated if missing (20 emoji‑enhanced names)</li>
  <li>One name per line</li>
  <li>Names longer than 29 bytes are truncated automatically</li>
</ul>

<hr/>

<h2>🖥️ On‑Device Controls</h2>
<table>
  <tr><th>Context</th><th>Key</th><th>Action</th></tr>
  <tr><td>Main</td><td><code>t</code></td><td>Turbo mode</td></tr>
  <tr><td>Main</td><td><code>s</code></td><td>Slow mode</td></tr>
  <tr><td>Main</td><td><code>n</code></td><td>Normal mode</td></tr>
  <tr><td>Main</td><td>Backspace</td><td>Stop & return</td></tr>
</table>

<hr/>

<h2>📄 Example Auto‑Generated Names</h2>
<pre>
Evil👹Beacon
💀HackMyPhone
😈FreeVirusWiFi
📡BluetoothPolice
🔥PairedYouLOL
👾NotASpyDevice
💣DeleteSystem32
😱MomTurnOffTheBLE
🤖SkynetNode42
🔞AdultBLEOnly
🧠MindControlBLE
⚠️DoNotConnect
🐍PythonInside
💥BLEpocalypse
🪦RIP_Bluetooth
😈ISeeYourPhone
👽Area51_Scanner
🔥Sith_Bluetooth
💾FirmwareUpdate??
🚨NSA_Listener
</pre>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Do not use this tool on networks or environments where you do not have explicit authorization.<br/>
The authors assume no responsibility for misuse or operational impact.
</p>
