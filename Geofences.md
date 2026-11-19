<div align="center">
  <h1>📍 Geofences &amp; Wigle</h1>
  <p>
    Two features grafted onto the Cardputer's <strong>wardriving</strong> engine. <strong>Wigle</strong> uploads the
    captured <code>WigleWifi-1.4</code> CSV sessions to the <a href="https://wigle.net">Wigle.net</a> API over TLS,
    with a per-session stats dashboard. <strong>Geofences</strong> are GPS zones (loaded from SD, or dropped at your
    current position with "HERE") that fire an <b>on-entry action</b> - the name of any menu module launched
    automatically - and are logged and drawn on an M5GFX compass radar while you drive.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
Wardriving the surrounding WiFi/BLE is passive, but <b>uploading those captures to Wigle.net publishes</b> the
BSSIDs, SSIDs and GPS coordinates you logged to a public database tied to your account - only upload data you are
comfortable sharing, and respect local rules on collecting location-tagged network data. Geofence <b>on-entry
actions can auto-launch active modules</b> (deauth, handshake capture, Evil Twin, Responder...): the zone's action
field runs <code>runByName</code> with no extra confirmation, so only attach an action you are authorized to run in
that physical location. Your Wigle API token is a credential - it lives only on the SD card and is never printed in
clear.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>A GPS unit</b> (Grove, on UART2 / <code>cardgps</code>) is required for geofences and for GPS-tagged wardriving
CSVs - without a fix, zones never trigger and the radar waits on "no fix". The pins are <b>auto-detected</b> (the
firmware sweeps the plausible RX/TX pairs: ADV 15/13, Grove G1/G2 = 1/2, etc.), default baud 115200. The
<b>Wigle upload</b> itself needs only the Cardputer's <b>built-in WiFi</b> (an internet-connected STA link) and an
SD card - no GPS. No HAT.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  WARDRIVING (produces the data)
    GPS fix + sniffed APs  -->  /evil/wardriving/wardriving-NN.csv   (WigleWifi-1.4)
                                       |
            each NEW AP (with fix) --> geoCheck() --> on ENTER/EXIT transition:
                                       log geofence-events.txt
                                       on ENTER with action --> runByName("&lt;module&gt;")

  WIGLE (ships the data)
    /evil/wardriving/*.csv  --(TLS, Basic auth)-->  api.wigle.net /api/v2/file/upload
         creds: /evil/wardriving/wigle.txt  = one line "apiname:apitoken"

  GEOFENCES (define the zones)
    /evil/wardriving/geofences.txt : "lat,lon,radius_m,name[,action]" per line
       4 fields = tracking/log only      5th field = module to launch on ENTRY
    "Add zone HERE" : capture current GPS position, no lat/lon to type
</pre>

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
<p>
<b>Geofences.</b> Zones are loaded from <code>/evil/wardriving/geofences.txt</code> (up to <b>32</b>, allocated at
runtime - zero RAM at boot). Each line is <code>lat,lon,radius_m,name</code> with an optional 5th
<code>action</code> field. During wardriving, every time a <b>new</b> AP is logged with a valid GPS fix, the current
position is tested against every zone with a <b>haversine</b> distance; crossing a zone boundary is a transition. On
<b>ENTER</b> or <b>EXIT</b> an event is appended to <code>geofence-events.txt</code>; on <b>ENTER</b> only, if the
zone carries an action, <code>runByName("&lt;module&gt;")</code> launches that menu item by its exact name. A zone
with no action is tracking/log only.
</p>
<p>
<b>"HERE" zone.</b> <code>Add zone HERE (GPS)</code> drops a zone at your <b>current GPS position</b> with no
coordinates to type: it waits for a fix (up to 120 s, <code>DEL</code> to cancel), then asks only for a radius
(default 50 m), a name and an optional action, and appends the line to <code>geofences.txt</code>.
</p>
<p>
<b>Radar dashboard.</b> <code>GPS view (radar)</code> draws an M5GFX compass (you at the centre, North up): each zone
is a dot at its true bearing, its distance from centre scaled by <code>sqrt(distance)</code> for spread. The focused
zone (cycled with <code>;</code>/<code>.</code>) is shown large on the left - name, distance, bearing in degrees, a
cardinal arrow, and "DANS LA ZONE" when you are inside it. An <code>Offline map + track</code> view (satellite tiles
from SD plus a GPX-style track) is also reachable from the same menu.
</p>

<hr/>

<h2>📦 What It Does</h2>
<table>
  <tr><th>Capability</th><th>Detail</th></tr>
  <tr><td>Wigle upload</td><td>Streams a <code>WigleWifi-1.4</code> CSV to <code>api.wigle.net /api/v2/file/upload</code> over TLS, HTTP Basic auth, multipart <code>file</code> field</td></tr>
  <tr><td>Session stats</td><td>Per-CSV dashboard: nets / WiFi / BLE, GPS %, 2.4G vs 5G, OPN/WEP/WPA/WPA2/WPA3 stacked bar, channel count, best RSSI, first/last time</td></tr>
  <tr><td>Geofence zones</td><td>Up to 32 GPS circles from <code>geofences.txt</code> (<code>lat,lon,radius_m,name[,action]</code>), ENTER/EXIT detected while wardriving</td></tr>
  <tr><td>On-entry action</td><td>Optional 5th field = exact name of a menu module auto-launched via <code>runByName</code> on <b>entry</b> (exit never launches)</td></tr>
  <tr><td>"HERE" zone</td><td>Drop a zone at the current GPS fix - radius + name + optional action only, no coordinates typed</td></tr>
  <tr><td>Event log</td><td><code>geofence-events.txt</code> appended with <code>time,ENTER|EXIT,name,lat,lon</code> per transition</td></tr>
  <tr><td>Radar / map</td><td>M5GFX compass radar (bearing + distance per zone) and an offline satellite map + GPX track</td></tr>
</table>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p>Two menu entries drive the feature.</p>
<p><b>Wigle</b> opens an M5GFX dashboard (WiFi state, Token OK/ABSENT, CSV session count, endpoint, last upload result):</p>
<table>
  <tr><th>Context</th><th>Keys</th></tr>
  <tr><td>Dashboard</td><td><code>ENTER</code> = session list, <code>DEL</code>/<code>`</code> = back</td></tr>
  <tr><td>Session detail</td><td><code>ENTER</code> = upload this CSV, <code>;</code>/<code>.</code> = switch session, <code>d</code> = delete (confirm), <code>DEL</code> = back</td></tr>
</table>
<p><b>Geofences</b> is a seven-item menu:</p>
<table>
  <tr><th>Entry</th><th>Purpose</th></tr>
  <tr><td><code>Program zones (N)</code></td><td>List zones; add a manual zone (lat/lon/radius/name/action prompts) or set/remove an action or delete a zone</td></tr>
  <tr><td><code>Add zone HERE (GPS)</code></td><td>Capture the current fix as a zone - asks radius (def 50 m), name, optional action</td></tr>
  <tr><td><code>GPS view (radar)</code></td><td>Compass radar of all zones; <code>;</code>/<code>.</code> focus a zone, <code>DEL</code> back</td></tr>
  <tr><td><code>Offline map + track</code></td><td>Offline satellite tiles from SD + live GPX-style track</td></tr>
  <tr><td><code>Stats / triggers</code></td><td>ENTER / EXIT totals and the 8 most recent events</td></tr>
  <tr><td><code>Active: ON/OFF</code></td><td>Toggles the <code>g_geofenceEnabled</code> flag</td></tr>
  <tr><td><code>Back</code></td><td>Leave</td></tr>
</table>
<p>
List navigation: <code>;</code> up, <code>.</code> down, <code>ENTER</code> select, <code>DEL</code> /
<code>`</code> back.
</p>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li><b>Define zones.</b> Either edit <code>/evil/wardriving/geofences.txt</code> directly
      (<code>lat,lon,radius_m,name[,action]</code>, <code>#</code> for comments), or use
      <code>Geofences &gt; Program zones &gt; + Add zone</code>, or stand on the spot and use
      <code>Add zone HERE (GPS)</code>. Attach an action only if you want a module to auto-launch on entry (leave
      empty for tracking only).</li>
  <li><b>Wardrive.</b> Run <code>Wardriving</code> with a GPS fix. New APs are written to
      <code>wardriving-NN.csv</code>; crossing a zone appends to <code>geofence-events.txt</code> and, on entry with
      an action, launches that module. Check progress on the <code>GPS view (radar)</code> and
      <code>Stats / triggers</code>.</li>
  <li><b>Set Wigle creds (once).</b> Put your API name/token on SD as <code>/evil/wardriving/wigle.txt</code>
      (one line <code>apiname:apitoken</code>), or over serial with
      <code>set_wigle apiname:token</code>.</li>
  <li><b>Upload.</b> Connect the Cardputer to WiFi with internet, open <code>Wigle</code>, <code>ENTER</code> into a
      session, review the stats, then <code>ENTER</code> to upload. A progress bar runs and the result
      (<code>HTTP 200 OK</code> or an error) is shown and kept on the dashboard. You can also accept the
      "Upload to Wigle.net?" prompt at the end of a wardriving run.</li>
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
  <tr><td>Geofence file</td><td><code>/evil/wardriving/geofences.txt</code> - <code>lat,lon,radius_m,name[,action]</code>, <code>#</code> comments, max 32 zones (runtime), name &le;24 ch / action &le;28 ch</td></tr>
  <tr><td>Distance</td><td>Haversine (R = 6 371 000 m); bearing 0-360 deg for the radar</td></tr>
  <tr><td>Trigger point</td><td><code>geoCheck</code> runs only when a <b>new</b> AP is logged with a valid fix; ENTER launches <code>runByName(action)</code>, EXIT logs only</td></tr>
  <tr><td>Event log</td><td><code>/evil/wardriving/geofence-events.txt</code> - <code>time,ENTER|EXIT,name,lat,lon</code></td></tr>
  <tr><td>GPS</td><td>Grove GPS on UART2 (<code>cardgps</code>), pins auto-swept, default 115200 baud, TinyGPSPlus</td></tr>
  <tr><td>Memory</td><td>Zero RAM at boot - zone array and upload buffers allocated on entry, freed on exit</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>Geofence triggers are tied to new-AP captures.</b> A transition is tested only when a brand-new AP is
      logged with a GPS fix - if nothing new is being captured as you cross a boundary, the ENTER/EXIT fires on the
      next new network, not the instant you step over the line. No fix = no trigger at all.</li>
  <li><b>The <code>Active: ON/OFF</code> toggle flips <code>g_geofenceEnabled</code>, but the current wardriving
      path keys off whether any zones are loaded</b> (<code>geo.count &gt; 0</code>), not the flag. To silence
      geofences for a run, remove or empty <code>geofences.txt</code>.</li>
  <li><b>On-entry actions run with no confirmation.</b> The 5th CSV field must be the <b>exact</b> menu name
      (e.g. <code>Handshake Master</code>, <code>Responder</code>); a typo simply does nothing. A zone name may
      contain commas only when there is no action field.</li>
  <li><b>Wigle upload needs internet, not just WiFi.</b> Wardriving leaves the radio in promiscuous STA with no
      association, so the firmware reconnects to your saved network before the end-of-run upload prompt. From the
      Wigle menu, connect to an internet AP yourself first (the dashboard shows <code>WiFi</code> and
      <code>Token</code> state).</li>
  <li><b>Keep the token on SD only.</b> It is read into a Basic header and then cleared from RAM; it is never
      printed. <code>set_wigle apiname:token</code> over serial writes the same <code>wigle.txt</code>.</li>
  <li><b>TLS is unpinned</b> (<code>setInsecure()</code>) - fine for a pentest tool, but it does not verify the
      Wigle certificate.</li>
  <li><b>Encryption / band stats are read from the tail columns</b> of each WigleWifi line, so SSIDs with commas do
      not corrupt the OPN/WEP/WPA counts or the 2.4/5 GHz split.</li>
</ul>
