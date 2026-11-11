<div align="center">
  <h1>🔐 WPA3 / SAE</h1>
  <p>
    A two-part WPA3 toolkit: a <strong>passive checker</strong> that scans and labels nearby networks by authentication mode,<br/>
    and an <strong>active SAE commit flood</strong> that hammers a WPA3 AP's Dragonfly handshake with bogus commits.
    One tool reads, the other attacks.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
The two halves are very different in kind. The <b>checker is passive</b>: it runs an ordinary Wi-Fi scan and only reads the
authentication mode each AP advertises - no frames are transmitted. The <b>SAE commit flood is an active denial-of-service</b>
attack: it floods a WPA3 access point with forged handshake requests to exhaust its SAE / anti-clogging state. Use the flood
<b>only</b> on networks you own or are explicitly authorized to test. It relies on the firmware's raw-frame sanity-check bypass
and raw transmit (<code>esp_wifi_80211_tx</code>), which the stock stack would refuse. Running it against third-party networks is
<b>illegal in most jurisdictions</b>.
</p>

<hr/>

<h2>🛒 Hardware Requirements</h2>
<p>
None extra. Uses the Cardputer's <b>built-in 2.4 GHz Wi-Fi radio</b> - no Cap HAT, no external antenna. Only 2.4 GHz WPA3
networks are in range; 5 GHz APs are invisible to this radio.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Built-in Wi-Fi radio (no HAT)
         │
         ├── WPA3 checker (passive) ──────────────────────────────
         │     scan APs  ›  keep WPA3 / WPA2+WPA3 only  ›  list them
         │     with auth-mode label + channel.  No frames sent.
         │
         └── SAE commit flood (active) ───────────────────────────
               scan APs  ›  list only WPA3 / WPA2+WPA3 targets
                         │
                         ▼
               pick target AP  (; / .  +  Enter)
                         │
                         ▼
               ENTER starts the flood: SAE commit auth frames with
               random source MACs + random scalar/element, 8 per loop,
               via esp_wifi_80211_tx, to exhaust the AP's SAE state
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
WPA3 replaces WPA2's pre-shared-key 4-way handshake with <b>SAE (Simultaneous Authentication of Equals)</b>, the
<b>Dragonfly</b> handshake. Authentication opens with a <i>commit</i> exchange, and each commit forces the AP to perform an
elliptic-curve computation and hold per-peer state. That is exactly the cost this toolkit measures (checker) and abuses (flood).
</p>

<h3>WPA3 checker (passive)</h3>
<ul>
  <li>Runs a normal <code>WiFi.scanNetworks()</code> and reads each AP's advertised authentication mode from its beacon.</li>
  <li>Keeps only <b>WPA3</b> (<code>WIFI_AUTH_WPA3_PSK</code>) and <b>WPA2+WPA3 transition</b> (<code>WIFI_AUTH_WPA2_WPA3_PSK</code>)
  networks - up to 64 - and lists each with a short auth-mode label and its channel.</li>
  <li>No frames are transmitted. The on-device checker shows only WPA3-class APs; the serial <code>sae check</code> prints
  <i>every</i> AP it saw with its label (see below).</li>
</ul>
<p>The auth-mode labels come from <code>authmode_label()</code>:</p>
<table>
  <tr><th>Label</th><th>Auth mode</th></tr>
  <tr><td><code>OPEN</code></td><td>open / no encryption</td></tr>
  <tr><td><code>WEP</code></td><td>WEP</td></tr>
  <tr><td><code>WPA</code></td><td>WPA-PSK</td></tr>
  <tr><td><code>WPA2</code></td><td>WPA2-PSK</td></tr>
  <tr><td><code>WPA/2</code></td><td>WPA + WPA2 mixed PSK</td></tr>
  <tr><td><code>WPA2-E</code></td><td>WPA2-Enterprise</td></tr>
  <tr><td><code>WPA3</code></td><td>WPA3-PSK (SAE)</td></tr>
  <tr><td><code>WPA2/3</code></td><td>WPA2+WPA3 transition</td></tr>
  <tr><td><code>?</code></td><td>unknown / other</td></tr>
</table>

<h3>SAE commit flood (active)</h3>
<p>
Targets a single WPA3 / WPA2+WPA3 AP picked from the scan, and forges SAE <b>commit</b> authentication frames
(<code>frame[160]</code>):
</p>
<table>
  <tr><th>Field</th><th>Bytes</th><th>Value / meaning</th></tr>
  <tr><td>Frame control</td><td><code>b0 00</code></td><td>type = management, subtype = authentication</td></tr>
  <tr><td>Duration</td><td><code>3a 01</code></td><td>-</td></tr>
  <tr><td>Destination / BSSID</td><td>target BSSID</td><td>the AP</td></tr>
  <tr><td>Source</td><td>random MAC</td><td>locally-administered (<code>02:xx:xx:xx:xx:xx</code>), new every frame</td></tr>
  <tr><td>Seq control</td><td><code>00 00</code></td><td>-</td></tr>
  <tr><td>Auth algorithm</td><td><code>03 00</code></td><td><b>3 = SAE</b></td></tr>
  <tr><td>Auth seq</td><td><code>01 00</code></td><td><b>1 = commit</b></td></tr>
  <tr><td>Status code</td><td><code>00 00</code></td><td>success</td></tr>
  <tr><td>Group ID</td><td><code>13 00</code></td><td><b>19 = ECP group P-256</b></td></tr>
  <tr><td>Scalar</td><td>32 bytes</td><td>random (<code>esp_random()</code>)</td></tr>
  <tr><td>Element</td><td>64 bytes</td><td>random (<code>esp_random()</code>)</td></tr>
</table>
<p>
Both the <b>source MAC</b> and the commit <b>scalar/element</b> are refilled with random bytes on <i>every</i> frame, so each
commit looks like a fresh, unique client beginning a handshake. The intent is to make the AP burn CPU on the elliptic-curve
commit math and spend SAE / anti-clogging-token state on junk peers.
</p>
<p>
The radio is parked on the target's channel and frames are injected with <code>esp_wifi_80211_tx(WIFI_IF_STA, …)</code>,
<b>8 per loop</b> with a 4 ms pause, relying on the firmware's raw-frame sanity-check bypass. The attack runs until you stop it.
</p>

<hr/>

<h2>🖥️ What the Screen Shows</h2>
<p><b>Checker list:</b> header <code>WPA3 APs  N</code> (count of WPA3-class APs), then rows of
<code>SSID  LABEL cCH</code>. <b>Flood screen:</b> header <code>SAE Flood</code> with:</p>
<table>
  <tr><th>Field</th><th>Shown as</th></tr>
  <tr><td>Target</td><td>SSID (up to 18 chars) + <code>cCH</code> channel</td></tr>
  <tr><td>State</td><td><code>[ FLOODING ]</code> in red while running, <code>[ stopped ]</code> otherwise</td></tr>
  <tr><td>Counter</td><td><code>commits: N</code> - total SAE commit frames sent</td></tr>
</table>
<p>The counter and state redraw about every 300 ms while flooding.</p>

<hr/>

<h2>🎛️ On-Device Controls</h2>
<p>From the WPA3 / SAE menu, pick <b>WPA3 checker</b>, <b>SAE commit flood</b> or <b>About</b>.</p>
<table>
  <tr><th>Context</th><th>Key</th><th>Action</th></tr>
  <tr><td>Menu</td><td><code>;</code> / <code>.</code></td><td>move the selection (wraps around 3 items)</td></tr>
  <tr><td>Menu</td><td><code>Enter</code></td><td>open the highlighted tool / About</td></tr>
  <tr><td>Menu</td><td><code>Backspace</code></td><td>leave the module</td></tr>
  <tr><td>Checker list</td><td><code>;</code> / <code>.</code></td><td>scroll the AP list (6 visible)</td></tr>
  <tr><td>Checker list</td><td><code>Backspace</code></td><td>return to the menu</td></tr>
  <tr><td>Flood AP picker</td><td><code>;</code> / <code>.</code></td><td>move the target selection</td></tr>
  <tr><td>Flood AP picker</td><td><code>Enter</code></td><td>select the target</td></tr>
  <tr><td>Flood screen</td><td><code>Enter</code></td><td>start / stop the commit flood (toggle)</td></tr>
  <tr><td>Flood screen</td><td><code>Backspace</code></td><td>exit the attack</td></tr>
</table>

<hr/>

<h2>⌨️ Serial Commands</h2>
<p>Over the USB serial console, prefixed <code>sae</code>:</p>
<table>
  <tr><th>Command</th><th>Action</th></tr>
  <tr><td><code>sae check</code></td><td>scan and print <b>every</b> AP seen with its auth-mode label, channel and RSSI (<code>SSID  LABEL cCH  RSSIdBm</code>) - unlike the on-device checker it does not filter to WPA3</td></tr>
  <tr><td><code>sae flood &lt;bssid&gt; &lt;ch&gt;</code></td><td>run the SAE commit flood against that BSSID on channel <code>ch</code> for a fixed <b>~5 seconds</b>. <code>bssid</code> is colon-hex; a zero/invalid channel defaults to 1</td></tr>
  <tr><td><code>sae help</code></td><td>usage (also shown for a bare <code>sae</code>)</td></tr>
</table>
<p>
On completion the flood prints, e.g., <code>sae flood: 9880 commits on ch6</code>. The serial flood cannot be stopped early; it
always runs the full ~5 s burst. Note <code>sae flood</code> does not pre-check that the BSSID is actually WPA3 - it will send
commits to whatever BSSID/channel you give it.
</p>

<hr/>

<h2>🧭 Usage Walkthrough</h2>
<ol>
  <li>Launch <b>WPA3 SAE</b> (menu entry 105).</li>
  <li><b>Recon first:</b> choose <b>WPA3 checker</b> to see which nearby networks actually run SAE. Only <code>WPA3</code> and
  <code>WPA2/3</code> transition APs appear - those are the only valid flood targets.</li>
  <li>Return and choose <b>SAE commit flood</b>. It re-scans and lists only WPA3-class APs; scroll with <code>;</code> /
  <code>.</code> and press <code>Enter</code> on your authorized target.</li>
  <li>The flood screen shows the target and <code>[ stopped ]</code>. Press <code>Enter</code> to begin: the state flips to
  <code>[ FLOODING ]</code> and the commit counter climbs.</li>
  <li>Press <code>Enter</code> to pause or <code>Backspace</code> to exit. For a scripted test:
  <code>sae check</code> to find a BSSID, then <code>sae flood aa:bb:cc:dd:ee:ff 6</code>.</li>
</ol>

<hr/>

<h2>📌 Gotchas &amp; Notes</h2>
<ul>
  <li>The on-device flood only offers <b>WPA3 / WPA2+WPA3</b> targets; WPA2-only and open networks have no SAE to flood. The
  serial <code>sae flood</code> skips this guard, so aim it carefully.</li>
  <li><b>Effectiveness varies by AP.</b> SAE includes an <b>anti-clogging token</b> mechanism precisely to resist commit floods;
  hardware with hardened anti-clogging / rate limiting may absorb the flood with little effect.</li>
  <li>Each commit carries a <b>random source MAC and random commit values</b>, so the AP cannot trivially filter by address - but
  the scalar/element are not valid Dragonfly points, so a strict AP may reject them cheaply.</li>
  <li>Only <b>group 19 (P-256)</b> commits are sent; an AP that only accepts other groups will reject them.</li>
  <li><b>2.4 GHz only</b> - 5 GHz WPA3 networks are out of reach of this radio.</li>
</ul>

<hr/>

<h2>🔗 Related</h2>
<ul>
  <li><a href="Deauther">Deauther</a> / <a href="CSA-Attack">CSA Attack</a> - other management-frame DoS tools in this firmware;
  note WPA3's Protected Management Frames are designed to blunt deauth-style attacks.</li>
  <li><a href="Handshake-Master">Handshake Master</a> - capturing WPA2 handshakes, the pre-WPA3 attack surface.</li>
  <li><a href="Beacon-Scan">Beacon Scan</a> - broader passive AP reconnaissance.</li>
</ul>
