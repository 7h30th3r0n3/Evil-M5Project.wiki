<div align="center">
  <h1>📶 Open WiFi Internet Finder</h1>
  <p>
    Detect nearby <strong>OPEN</strong> and <strong>WEP</strong> Wi-Fi networks and (for OPEN only) check whether they provide real Internet access.<br/>
    Optimized for the M5Stack Cardputer (ESP32-S3) with a fast, low-flicker dashboard UI.
  </p>
</div>

<hr/>

<h2>🧠 What is this module?</h2>
<p>
Open WiFi Internet Finder continuously scans for Wi-Fi networks and keeps a short, real-time list of:
</p>
<ul>
  <li><strong>OPEN networks</strong> (no password) — optionally tested for Internet access</li>
  <li><strong>WEP networks</strong> — shown for awareness only (no cracking, no testing)</li>
</ul>

<p>
For OPEN networks, the Cardputer can temporarily connect and run a lightweight connectivity test to decide if the network is:
<strong>UNKNOWN</strong>, <strong>NO INTERNET</strong>, or <strong>INTERNET OK</strong>.
</p>

<hr/>
<div align="center">
<h2>🚀 Workflow</h2>
<pre>
Nearby Wi-Fi Networks
        │
        ▼
[1] Async Scan (STA mode, hidden SSIDs included)
        │
        ▼
[2] Keep only OPEN + WEP (real-time list with TTL)
        │
        ▼
[3] Scheduled Testing (OPEN only, RSSI-gated)
        │
        ▼
[4] Status Classification:
    - UNKNOWN (not tested yet)
    - NO INTERNET
    - INTERNET OK
        │
        ▼
[5] Live Dashboard UI + Optional Beep on new OPEN+INTERNET
</pre>
</div>
<hr/>

<h2>🎨 UI & Color Meaning</h2>
<p>
The left list is color-coded for quick decision making:
</p>

<ul>
  <li><strong style="color:#00aa00;">Green</strong> → OPEN network with <strong>Internet OK</strong> (sorted by strongest RSSI first)</li>
  <li><strong>White</strong> → OPEN network <strong>UNKNOWN</strong> (not tested yet)</li>
  <li><strong style="color:#aa0000;">Red</strong> → OPEN network <strong>NO INTERNET</strong> (or blocked connectivity test)</li>
  <li><strong style="color:#aaaa00;">Yellow</strong> → <strong>WEP</strong> network (listed only)</li>
</ul>

<p>
The right panel shows live stats:
</p>
<ul>
  <li><strong>Seen</strong> → total networks seen in the last scan (all types)</li>
  <li><strong>Open</strong> → OPEN networks seen in the last scan</li>
  <li><strong>NetOK</strong> → OPEN networks confirmed with Internet</li>
  <li><strong>Beep</strong> → ON/OFF state (sound alert when a new OPEN+INTERNET is discovered)</li>
</ul>

<hr/>

<h2>⌨️ Controls</h2>
<ul>
  <li><strong>S</strong> → Toggle <strong>Beep</strong> ON/OFF (sound when a new OPEN+INTERNET is detected)</li>
  <li><strong>BACKSPACE</strong> → Exit and return to menu</li>
</ul>

<hr/>

<h2>🌍 How “Internet OK” is detected</h2>
<p>
For OPEN networks only, the device may temporarily connect and perform a quick HTTP connectivity check using:
</p>
<pre>
http://clients3.google.com/generate_204
</pre>

<p>
If the expected response is received, the network is marked as <strong>INTERNET OK</strong>.
If the device cannot connect, times out, or the check is blocked/captive, it is marked as <strong>NO INTERNET</strong>.
</p>

<hr/>

<h2>⚙️ Stability & Smart Testing (what makes it usable)</h2>
<ul>
  <li><strong>Async scanning</strong> to keep UI responsive</li>
  <li><strong>Short TTL</strong> for networks (list stays “fresh”)</li>
  <li><strong>RSSI gate</strong>: very weak networks are skipped for testing to avoid wasting time</li>
  <li><strong>Retest scheduling</strong>:
    <ul>
      <li>Successful networks are rechecked less often</li>
      <li>Failed networks can be retried sooner</li>
    </ul>
  </li>
  <li><strong>Low flicker UI</strong> using sprites + “dirty” redraw logic</li>
</ul>

<hr/>

<h2>📁 Output / Files</h2>
<p>
This dashboard is designed for live use and does not export results by default.
All information is displayed in real time on screen and in serial logs.
</p>

<hr/>

<h2>⚠️ Limitations</h2>
<ul>
  <li><strong>WEP networks are not tested</strong> and are shown only for awareness.</li>
  <li>Captive portals may appear as <strong>NO INTERNET</strong> because the connectivity endpoint is blocked/redirected.</li>
  <li>Some networks block the test URL; results may vary depending on filtering/DNS policies.</li>
  <li>The list is intentionally short-lived (TTL) to reflect what is <em>currently</em> in range.</li>
</ul>

<hr/>

<h2>❓ FAQ</h2>

<h3>Is this an “auto connect” tool?</h3>
<p>
It is a <strong>scanner + verifier</strong>. For OPEN networks, it may connect briefly in order to verify Internet connectivity.
It does not attempt authentication attacks, cracking, or bypass.
</p>

<h3>Why do some OPEN networks show “NO INTERNET” even though they work on my phone?</h3>
<p>
Many OPEN networks require a captive portal (web login/accept page) or block the test endpoint.
In such cases the Cardputer cannot confirm direct Internet access and will classify it as <strong>NO INTERNET</strong>.
</p>

<h3>Why are WEP networks listed?</h3>
<p>
WEP is legacy and insecure. Listing WEP networks is useful for audits and awareness,
but this module does not try to crack or connect to them.
</p>

<hr/>

<p style="border:2px solid #ff003c; padding:12px; background:#12000a;">
  ⚠️🚨 <strong>LEGAL & AUTHORIZATION WARNING</strong> 🚨⚠️<br/><br/>
  Scanning and connecting to networks you do not own or have permission to test may be illegal.<br/>
  Use this module <strong>only</strong> on networks you own or where you have <u>explicit authorization</u> (lab, assessment, or controlled environment).
</p>
