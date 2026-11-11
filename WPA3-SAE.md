<div align="center">
  <h1>🔐 WPA3 / SAE</h1>
  <p>
    A two-part WPA3 toolkit: a <b>passive checker</b> that scans and labels nearby networks by auth mode,<br/>
    and an <b>active SAE commit flood</b> that hammers a WPA3 AP's handshake state. One tool reads, the other attacks.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
The <b>checker is passive</b> and only reads beacons, but the <b>SAE commit flood is an active denial-of-service</b> attack that
floods a WPA3 access point with bogus handshake requests. Use the flood <b>only</b> on networks you own or are explicitly
authorized to test. Running it against third-party networks is illegal in most jurisdictions.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Built-in Wi-Fi radio (hardware)
         │
         ├── WPA3 checker (passive) ──────────────────────────────
         │     scan APs -> keep WPA3 / WPA2+WPA3 only -> list them
         │     with auth-mode label and channel
         │
         └── SAE commit flood (active) ───────────────────────────
               scan APs -> list only WPA3 / WPA2+WPA3 targets
                         │
                         ▼
               pick target AP (; / . + Enter)
                         │
                         ▼
               ENTER starts the flood: SAE commit auth frames with
               random source MACs + random commit values, 8 per loop,
               via raw 802.11 TX, to exhaust the AP's SAE state
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
WPA3 replaces WPA2's pre-shared-key handshake with <b>SAE (Simultaneous Authentication of Equals)</b>, the Dragonfly handshake.
Authentication begins with a <i>commit</i> exchange, and each commit forces the AP to do an elliptic-curve computation and hold
some state. This toolkit both identifies WPA3 networks and stress-tests that commit step.
</p>
<h3>WPA3 checker (passive)</h3>
<ul>
  <li>Runs a normal Wi-Fi scan and reads each AP's advertised authentication mode from its beacon.</li>
  <li>Keeps only <b>WPA3</b> and <b>WPA2+WPA3 transition</b> networks and lists them with a short auth-mode label
  (<code>OPEN</code>, <code>WEP</code>, <code>WPA</code>, <code>WPA2</code>, <code>WPA2-E</code>, <code>WPA3</code>, <code>WPA2/3</code>, …)
  and their channel. No frames are transmitted.</li>
</ul>
<h3>SAE commit flood (active)</h3>
<ul>
  <li>Targets a single WPA3 / WPA2+WPA3 AP picked from the scan.</li>
  <li>Forges <b>authentication frames</b> (frame control <code>0xb0</code>) with authentication algorithm <b>3 (SAE)</b>,
  sequence <b>1 (commit)</b>, group ID <b>19</b> (ECP group P-256), followed by a 32-byte scalar and 64-byte element.</li>
  <li>Both the <b>source MAC</b> and the commit scalar/element are filled with random bytes on every frame, so each commit looks
  like a fresh client. The idea is to make the AP burn CPU and SAE/anti-clogging state on junk handshakes.</li>
  <li>Frames are injected with <code>esp_wifi_80211_tx</code> on the station interface, 8 at a time, relying on the firmware's
  raw-frame sanity-check bypass. A live screen shows the target SSID + channel, the <code>[ FLOODING ]</code> state and a running
  commit count.</li>
</ul>

<hr/>

<h2>🎛️ Controls</h2>
<p>From the WPA3 / SAE menu, pick <b>WPA3 checker</b>, <b>SAE commit flood</b> or <b>About</b>.</p>
<ul>
  <li><code>;</code> / <code>.</code> - scroll the AP list / move selection</li>
  <li><code>Enter</code> - select a target, and on the flood screen start / stop the flood</li>
  <li><code>Backspace</code> - exit the current view</li>
</ul>

<hr/>

<h2>🖥️ Serial Commands</h2>
<ul>
  <li><code>sae check</code> - scan and print every AP with its auth-mode label, channel and RSSI</li>
  <li><code>sae flood &lt;bssid&gt; &lt;ch&gt;</code> - run the SAE commit flood against that BSSID on the given channel for ~5 seconds</li>
  <li><code>sae help</code> - usage</li>
</ul>

<hr/>

<h2>📌 Notes</h2>
<ul>
  <li>The flood only offers WPA3 / WPA2+WPA3 targets; WPA2-only and open networks have no SAE to flood.</li>
  <li>Effectiveness varies by AP: hardware with hardened anti-clogging / rate limiting may absorb the flood.</li>
  <li>Cardputer radio is 2.4 GHz only, so only 2.4 GHz WPA3 networks are in range.</li>
</ul>
