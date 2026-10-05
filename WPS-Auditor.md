<div align="center">
  <h1>🛡️ WPS Auditor</h1>
  <p>
    Passive <strong>WPS (Wi-Fi Protected Setup) auditor</strong>. Scans nearby
    access points, parses their WPS information element, and flags the ones whose
    configuration looks weak - including a <strong>Pixie-Dust</strong> likelihood heuristic.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
Built-in WiFi radio (no HAT needed)
         │
         ▼
Scan APs + capture beacon / probe-response IEs
         │
         ▼
Parse WPS IE (Microsoft OUI 00:50:F2, type 0x04)
         │
         ▼
Read: WPS present? configured? AP locked? PIN method? version
         │
         ▼
Classify each AP: OPEN (WPS) / LIKELY (Pixie-Dust) / -
</pre>
</div>

<hr/>

<h2>🎯 How It Works</h2>
<p>
<b>WPS</b> was meant to make joining a WiFi network easy - type an 8-digit PIN instead of the passphrase. The problem: the PIN is validated in two halves, and old/badly-implemented routers leak enough during the exchange that the whole PIN (and therefore the WPA passphrase) can be recovered. The <b>Pixie-Dust</b> attack goes further - some chipsets generate the registrar nonces so poorly that the PIN can be computed offline in seconds.
</p>
<p>
This module works <b>entirely passively</b>. Access points advertise their WPS capabilities in a <b>WPS information element</b> inside their beacon and probe-response frames (Microsoft OUI <code>00:50:F2</code>, vendor type <code>0x04</code>). WPS Auditor parses that IE and reports:
</p>
<ul>
  <li>whether <b>WPS is present</b> at all;</li>
  <li>whether it is <b>configured</b> (vs. not-configured out-of-the-box);</li>
  <li>whether the AP is <b>locked</b> (lockout after failed PINs);</li>
  <li>whether the <b>PIN method</b> is offered;</li>
  <li>the <b>WPS version</b> (1.0 vs 2.0).</li>
</ul>
<p>
It does <b>not</b> send any PIN, association, or attack frame - it only reads what the APs broadcast and classifies them.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>None extra - uses the Cardputer's <b>built-in WiFi radio</b>. No Cap HAT required.</p>

<hr/>

<h2>📟 Classification</h2>
<table>
  <tr><th>Tag</th><th>Meaning</th></tr>
  <tr><td><b>OPEN</b></td><td>WPS is present, configured, not locked, and the external-registrar PIN method is advertised - i.e. a WPS PIN surface is exposed.</td></tr>
  <tr><td><b>LIKELY</b></td><td>OPEN <em>and</em> the AP advertises <b>WPS 1.0 only</b> - a heuristic for Pixie-Dust susceptibility (many vulnerable chipsets are v1.0-era).</td></tr>
  <tr><td><code>-</code></td><td>No WPS, locked, or not configured - no obvious WPS surface.</td></tr>
</table>
<p>Per AP it also shows SSID, BSSID, channel, RSSI, and encryption.</p>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Keys</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Scroll the AP list</td></tr>
  <tr><td><code>Enter</code></td><td>Detail view (WPS flags, version, method)</td></tr>
  <tr><td><code>Backspace</code></td><td>Back to main menu</td></tr>
</table>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Radio</td><td>Built-in WiFi, passive IE capture</td></tr>
  <tr><td>WPS IE</td><td>Vendor-specific, OUI 00:50:F2, type 0x04</td></tr>
  <tr><td>Parsed attributes</td><td>WPS State, AP Setup Locked, Config Methods, Version / Version2</td></tr>
  <tr><td>Pixie heuristic</td><td>OPEN + WPS 1.0-only → LIKELY</td></tr>
  <tr><td>Mode</td><td>Detection only (no PIN, no association, no attack)</td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for <b>authorized security testing and research</b>, on networks you own or are authorized to assess.<br/>
This tool is <b>detection only</b> - it does not perform the WPS PIN or Pixie-Dust attack, it only flags APs whose advertised configuration looks susceptible.<br/>
The <b>LIKELY</b> tag is a heuristic, not proof of vulnerability.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>Does this crack the WPS PIN?</b></h3>
<p>
No. WPS Auditor is passive and detection-only. It reads the WPS information element that APs broadcast and classifies them. It never sends a PIN attempt or associates with the AP.
</p>

<h3><b>What does LIKELY actually mean?</b></h3>
<p>
It means the AP exposes a WPS PIN surface (OPEN) <em>and</em> advertises only WPS 1.0, which correlates with the chipset generations historically vulnerable to Pixie-Dust. It is a screening heuristic to prioritize - confirmation would require an actual (authorized) test with dedicated tooling.
</p>

<h3><b>Why is a known-vulnerable router showing as locked / "-"?</b></h3>
<p>
If the AP has entered WPS lockout (after failed PIN attempts) or has WPS disabled/not-configured, it does not currently expose the surface, so it is not flagged - even if the hardware is otherwise susceptible.
</p>
