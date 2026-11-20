<div align="center">
  <h1>📡 Wigle</h1>
  <p>
    Uploads the <strong>wardriving</strong> engine's captured <code>WigleWifi-1.4</code> CSV sessions to the
    <a href="https://wigle.net">Wigle.net</a> API over TLS, with a per-session stats dashboard before you send.
    Pairs with <a href="Geofences">Geofences</a> (the GPS-zone side of the same wardriving data) and the
    <a href="Wardriving">Wardriving</a> capture itself.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
Wardriving the surrounding WiFi/BLE is passive, but <b>uploading those captures to Wigle.net publishes</b> the
BSSIDs, SSIDs and GPS coordinates you logged to a public database tied to your account - only upload data you are
comfortable sharing, and respect local rules on collecting location-tagged network data. Your Wigle API token is a
credential: it lives only on the SD card and is never printed in clear.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
The <b>Wigle upload</b> needs only the Cardputer's <b>built-in WiFi</b> (an internet-connected STA link) and an SD
card - no GPS, no HAT. The CSV sessions it ships are produced earlier by <a href="Wardriving">Wardriving</a> (which
does need a GPS fix to tag the captures).
</p>

<hr/>

<h2>🎯 How It Works</h2>
<p>
<b>Wigle upload.</b> The <b>Wigle</b> menu lists every <code>.csv</code> / <code>.wiglecsv</code> session in
<code>/evil/wardriving/</code>. Credentials are read from <code>/evil/wardriving/wigle.txt</code> - a single line
<code>apiname:apitoken</code> - which is Base64-encoded into an HTTP <b>Basic</b> header and then wiped from RAM
(never hard-coded, never shown in clear). The CSV is <b>streamed</b> from SD in 512-byte chunks as a
<code>multipart/form-data</code> body (field <code>file</code>, <code>Content-Type: text/csv</code>, boundary
<code>----EvilCardputerWigle</code>) straight to <code>POST /api/v2/file/upload</code> on
<code>api.wigle.net:443</code>, so a large session never needs a RAM copy. A progress bar tracks the upload and the
response is parsed for <code>"success":true</code>. The last result is remembered for the dashboard.
</p>
<p>
<b>Per-session stats.</b> Before uploading you get an M5GFX dashboard per CSV: network / WiFi / BLE counts, GPS-fix
percentage, 2.4 GHz vs 5 GHz split, and an encryption breakdown (OPN / WEP / WPA / WPA2 / WPA3) drawn as a stacked
bar. Encryption, band and type are read from the WigleWifi columns <b>indexed from the end of the line</b>, so an
SSID containing commas (or the literal word "WPA") never skews the counts. It also shows unique channel count, best
RSSI and the first/last timestamps.
</p>

<hr/>

<h2>📦 What It Does</h2>
<table>
  <tr><th>Capability</th><th>Detail</th></tr>
  <tr><td>Wigle upload</td><td>Streams a <code>WigleWifi-1.4</code> CSV to <code>api.wigle.net /api/v2/file/upload</code> over TLS, HTTP Basic auth, multipart <code>file</code> field</td></tr>
  <tr><td>Session stats</td><td>Per-CSV dashboard: nets / WiFi / BLE, GPS %, 2.4G vs 5G, OPN/WEP/WPA/WPA2/WPA3 stacked bar, channel count, best RSSI, first/last time</td></tr>
  <tr><td>Session management</td><td>List, switch and delete CSV sessions straight from the dashboard</td></tr>
</table>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p><b>Wigle</b> opens an M5GFX dashboard (WiFi state, Token OK/ABSENT, CSV session count, endpoint, last upload result):</p>
<table>
  <tr><th>Context</th><th>Keys</th></tr>
  <tr><td>Dashboard</td><td><code>ENTER</code> = session list, <code>DEL</code>/<code>`</code> = back</td></tr>
  <tr><td>Session detail</td><td><code>ENTER</code> = upload this CSV, <code>;</code>/<code>.</code> = switch session, <code>d</code> = delete (confirm), <code>DEL</code> = back</td></tr>
</table>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li><b>Capture.</b> Run <a href="Wardriving">Wardriving</a> with a GPS fix so sessions land in
      <code>/evil/wardriving/wardriving-NN.csv</code> (<code>WigleWifi-1.4</code>).</li>
  <li><b>Set Wigle creds (once).</b> Put your API name/token on SD as <code>/evil/wardriving/wigle.txt</code>
      (one line <code>apiname:apitoken</code>, from <a href="https://wigle.net/account">wigle.net/account</a> &gt;
      "Show my token"), or over serial with <code>set_wigle apiname:token</code>.</li>
  <li><b>Upload.</b> Connect the Cardputer to WiFi with internet, open <code>Wigle</code>, <code>ENTER</code> into a
      session, review the stats, then <code>ENTER</code> to upload. A progress bar runs and the result
      (<code>HTTP 200 OK</code> or an error) is shown and kept on the dashboard.</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Endpoint</td><td><code>POST https://api.wigle.net/api/v2/file/upload</code> (TLS, <code>setInsecure()</code> - no cert pinning)</td></tr>
  <tr><td>Auth</td><td>HTTP Basic, Base64 of <code>apiname:apitoken</code> from <code>/evil/wardriving/wigle.txt</code>; token wiped from RAM after use</td></tr>
  <tr><td>Body</td><td><code>multipart/form-data</code>, boundary <code>----EvilCardputerWigle</code>, field <code>file</code>, <code>text/csv</code>, streamed in 512-byte chunks (no RAM copy), <code>User-Agent: Evil-Cardputer</code></td></tr>
  <tr><td>Success</td><td><code>"success":true</code> in the JSON response; HTTP code returned and cached in <code>g_wigleLastCode</code>/<code>g_wigleLastMsg</code></td></tr>
  <tr><td>Heap guard</td><td>Aborts if free heap &lt; 50 KB (mbedTLS handshake needs ~40 KB contiguous); sprite freed before the TLS handshake</td></tr>
  <tr><td>Credentials</td><td><code>/evil/wardriving/wigle.txt</code> - one line <code>apiname:apitoken</code>; also writable over serial with <code>set_wigle</code></td></tr>
  <tr><td>Device name</td><td>CSV pre-header advertises <code>model=Evil-Cardputer</code>, so Wigle.net shows the uploads as "M5Stack Evil-Cardputer (v1.5.9)"</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>Wigle upload needs internet, not just WiFi.</b> Wardriving leaves the radio in promiscuous STA with no
      association. From the Wigle menu, connect to an internet AP yourself first (the dashboard shows
      <code>WiFi</code> and <code>Token</code> state).</li>
  <li><b>Keep the token on SD only.</b> It is read into a Basic header and then cleared from RAM; it is never
      printed. <code>set_wigle apiname:token</code> over serial writes the same <code>wigle.txt</code>.</li>
  <li><b>TLS is unpinned</b> (<code>setInsecure()</code>) - fine for a pentest tool, but it does not verify the
      Wigle certificate.</li>
  <li><b>Encryption / band stats are read from the tail columns</b> of each WigleWifi line, so SSIDs with commas do
      not corrupt the OPN/WEP/WPA counts or the 2.4/5 GHz split.</li>
  <li><b>Large sessions are fine.</b> The CSV is streamed in 512-byte chunks with a retry/pacing path, so multi-MB
      files upload without an out-of-memory abort.</li>
</ul>

<hr/>

<p align="center"><i>See also: <a href="Wardriving">Wardriving</a> · <a href="Geofences">Geofences</a> · <a href="Offline-Map">Offline Map</a></i></p>
