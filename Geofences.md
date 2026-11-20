<div align="center">
  <h1>📍 Geofences</h1>
  <p>
    GPS zones grafted onto the Cardputer's <strong>wardriving</strong> engine. Loaded from SD (or dropped at your
    current position with "HERE"), each zone fires an <b>on-entry action</b> - the name of any menu module launched
    automatically - and is logged and drawn on an M5GFX compass radar while you drive. The capture they watch comes
    from <a href="Wardriving">Wardriving</a>; uploading those captures is the <a href="Wigle">Wigle</a> page.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
Geofence <b>on-entry actions can auto-launch active modules</b> (deauth, handshake capture, Evil Twin, Responder...):
the zone's action field runs <code>runByName</code> with no extra confirmation, so only attach an action you are
authorized to run in that physical location. Logging your own movements against GPS zones is passive, but treat the
<code>geofence-events.txt</code> trail as location data.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>A GPS unit</b> (Grove, on UART2 / <code>cardgps</code>) is required for geofences and for GPS-tagged wardriving
CSVs - without a fix, zones never trigger and the radar waits on "no fix". The pins are <b>auto-detected</b> (the
firmware sweeps the plausible RX/TX pairs: ADV 15/13, Grove G1/G2 = 1/2, etc.), default baud 115200. No HAT.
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

  GEOFENCES (define the zones)
    /evil/wardriving/geofences.txt : "lat,lon,radius_m,name[,action]" per line
       4 fields = tracking/log only      5th field = module to launch on ENTRY
    "Add zone HERE" : capture current GPS position, no lat/lon to type
</pre>

<hr/>

<h2>🎯 How It Works</h2>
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
cardinal arrow, and "DANS LA ZONE" when you are inside it. An <code>Offline map + track</code> view
(<a href="Offline-Map">satellite tiles from SD plus a GPX-style track</a>) is also reachable from the same menu.
</p>

<hr/>

<h2>📦 What It Does</h2>
<table>
  <tr><th>Capability</th><th>Detail</th></tr>
  <tr><td>Geofence zones</td><td>Up to 32 GPS circles from <code>geofences.txt</code> (<code>lat,lon,radius_m,name[,action]</code>), ENTER/EXIT detected while wardriving</td></tr>
  <tr><td>On-entry action</td><td>Optional 5th field = exact name of a menu module auto-launched via <code>runByName</code> on <b>entry</b> (exit never launches)</td></tr>
  <tr><td>"HERE" zone</td><td>Drop a zone at the current GPS fix - radius + name + optional action only, no coordinates typed</td></tr>
  <tr><td>Event log</td><td><code>geofence-events.txt</code> appended with <code>time,ENTER|EXIT,name,lat,lon</code> per transition</td></tr>
  <tr><td>Radar / map</td><td>M5GFX compass radar (bearing + distance per zone) and an offline satellite map + GPX track</td></tr>
</table>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p><b>Geofences</b> is a seven-item menu:</p>
<table>
  <tr><th>Entry</th><th>Purpose</th></tr>
  <tr><td><code>Program zones (N)</code></td><td>List zones; add a manual zone (lat/lon/radius/name/action prompts) or set/remove an action or delete a zone</td></tr>
  <tr><td><code>Add zone HERE (GPS)</code></td><td>Capture the current fix as a zone - asks radius (def 50 m), name, optional action</td></tr>
  <tr><td><code>GPS view (radar)</code></td><td>Compass radar of all zones; <code>;</code>/<code>.</code> focus a zone, <code>DEL</code> back</td></tr>
  <tr><td><code>Offline map + track</code></td><td>Offline satellite tiles from SD + live GPX-style track (see <a href="Offline-Map">Offline Map</a>)</td></tr>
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
  <li><b>Wardrive.</b> Run <a href="Wardriving">Wardriving</a> with a GPS fix. New APs are written to
      <code>wardriving-NN.csv</code>; crossing a zone appends to <code>geofence-events.txt</code> and, on entry with
      an action, launches that module. Check progress on the <code>GPS view (radar)</code> and
      <code>Stats / triggers</code>.</li>
  <li><b>Ship it.</b> When you are back online, upload the sessions from the <a href="Wigle">Wigle</a> menu.</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Geofence file</td><td><code>/evil/wardriving/geofences.txt</code> - <code>lat,lon,radius_m,name[,action]</code>, <code>#</code> comments, max 32 zones (runtime), name &le;24 ch / action &le;28 ch</td></tr>
  <tr><td>Distance</td><td>Haversine (R = 6 371 000 m); bearing 0-360 deg for the radar</td></tr>
  <tr><td>Trigger point</td><td><code>geoCheck</code> runs only when a <b>new</b> AP is logged with a valid fix; ENTER launches <code>runByName(action)</code>, EXIT logs only</td></tr>
  <tr><td>Event log</td><td><code>/evil/wardriving/geofence-events.txt</code> - <code>time,ENTER|EXIT,name,lat,lon</code></td></tr>
  <tr><td>GPS</td><td>Grove GPS on UART2 (<code>cardgps</code>), pins auto-swept, default 115200 baud, TinyGPSPlus</td></tr>
  <tr><td>Memory</td><td>Zero RAM at boot - zone array allocated on entry, freed on exit</td></tr>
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
</ul>

<hr/>

<p align="center"><i>See also: <a href="Wardriving">Wardriving</a> · <a href="Wigle">Wigle</a> · <a href="Offline-Map">Offline Map</a></i></p>
