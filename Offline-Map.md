<div align="center">
  <h1>🗺️ Offline Map</h1>
  <p>
    An <strong>offline satellite / street map viewer with live GPS tracking</strong>. Raster tiles prepared on a
    PC and copied to the SD card are drawn straight from the card - no network, no PSRAM - and the device overlays
    your live GPS position, your geofences, and a recorded, Strava-style <strong>track</strong> you can export to
    GPX for Strava / Komoot.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This feature is <b>passive</b>: it only reads GPS NMEA from the attached receiver and draws pre-downloaded tiles
from SD. It transmits nothing. The one thing to keep in mind is the <b>track log</b> - the recorded GPX is a
precise, time-stamped history of where the device (and whoever carries it) has been, saved in clear text on the
SD card. Treat exported tracks as sensitive location data. The tiles themselves come from third-party map
providers (ESRI World Imagery, OpenStreetMap); their terms allow personal / offline use and ask that you keep the
attribution (<code>Esri, Maxar, Earthstar Geographics</code> for satellite).
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
A <b>GPS receiver</b> wired to the Cardputer's UART (the firmware reads <code>cardgps</code> through
<code>TinyGPSPlus</code>) is needed for the live position marker, GPS-follow and track recording. A
<b>FAT32 SD card</b> holding the pre-downloaded tiles under <code>/evil/maps/</code> is required for the map to
show anything. The viewer <b>still opens without a GPS fix</b> - it starts centered on a default point (Caen,
<code>49.1829, -0.3707</code>) and lets you free-pan - but position, follow and recording stay inactive until a
fix arrives. No WiFi / HAT radio is used.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  PC (one time)                      Cardputer (field, offline)
  -------------                      --------------------------
  map_tiles_downloader.py            1. Geofences -> "Offline map + track"
    --source satellite  (ESRI)       2. Tiles drawn from SD  (/evil/maps/z/x/y.jpg|png)
    --place "Caen, France"           3. GPS fix -> red dot centers, "follow" mode
    --zoom 13 17                     4. r = start REC -> magenta track, distance + speed
       |                             5. geofences drawn (orange), ENTER/EXIT banners + actions
       v                             6. DEL/` to exit -> GPX written to /evil/tracks/
  copy evil/maps/ -> SD card root       (import into Strava / Komoot / etc.)
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The viewer lives in <code>src/mapview.h</code> (<code>mapview::mapViewUI(startLat, startLon)</code>) and is
reached from the <b>Geofences</b> menu entry <b>"Offline map + track"</b> (<code>geofenceMenu()</code> in
<code>src/wigle_geofence.h</code>). It works entirely from <b>256x256 raster tiles on the SD card</b> in the
standard slippy-map layout <code>/evil/maps/&lt;z&gt;/&lt;x&gt;/&lt;y&gt;</code>. For each on-screen tile it tries
<code>.jpg</code> first (ESRI satellite) and falls back to <code>.png</code> (OSM street), so both layers can
coexist; a missing tile is filled with a dark grey square and counted. Tiles are blitted <b>directly</b> from the
card with M5GFX <code>drawJpgFile</code> / <code>drawPngFile</code>, so there is no giant framebuffer and the view
runs fine <b>without PSRAM</b>.
</p>
<p>
<b>Flicker-free rendering.</b> Each frame is composed off-screen into a full-screen <code>M5Canvas</code> sprite
and pushed to the display in a single transfer (<code>pushSprite</code>), so there is zero flicker. The sprite is
created at 16-bit depth (~64&nbsp;KB, true colour); if RAM is tight it falls back to 8-bit (~32&nbsp;KB, 256
colours) and, only if even that fails, to direct drawing (tiles overwrite the previous frame). The visible map is
a 3x3 block of tiles around the current centre, and the Web-Mercator math
(<code>deg2tilef</code> / <code>tilef2deg</code>) converts between lat/lon and fractional tile coordinates for
panning and for projecting overlays.
</p>
<p>
<b>GPS, follow and track.</b> NMEA is decoded every loop. When a fix is present a marker is drawn at screen
centre (<b>red</b> in follow mode, <b>blue</b> when free-panning; a red crosshair when there is no fix). In
<b>follow</b> mode the centre re-snaps to the live position about once a second. Pressing <code>r</code> starts a
<b>Strava-style recording</b>: a new track point is appended whenever you move more than <b>5&nbsp;m</b>, the
cumulative distance and current speed (km/h) are shown, and the path is drawn as a <b>magenta polyline</b>. Points
are held on the heap (up to <b>1200</b> points, ~9.6&nbsp;KB, so no boot-time RAM cost). On exit, if the track has
more than one point, it is written as <b>GPX</b> to <code>/evil/tracks/trk_NNN.gpx</code> with per-point UTC
timestamps derived from the GPS clock (days-from-civil algorithm), ready to import into Strava / Komoot.
</p>
<p>
<b>Geofence overlay.</b> Zones loaded from the geofence store are drawn as orange circles (true metric radius,
scaled to the zoom) with a centre dot. The same entry/exit detection used by the background check runs live here:
crossing a zone boundary logs the event (with UTC time), shows a green ENTER / orange EXIT banner, and - for a
zone that carries an action - launches that module by name (<code>runByName</code>) before returning to the map.
</p>

<hr/>

<h2>📦 What It Does</h2>
<table>
  <tr><th>Function</th><th>Behaviour</th></tr>
  <tr><td>Offline tiles</td><td>Reads 256x256 tiles from SD (<code>.jpg</code> satellite first, then <code>.png</code> street); no network needed</td></tr>
  <tr><td>Direct draw</td><td><code>drawJpgFile</code> / <code>drawPngFile</code> straight from SD - no large framebuffer, works without PSRAM</td></tr>
  <tr><td>Flicker-free</td><td>Full-screen <code>M5Canvas</code> double-buffer, one <code>pushSprite</code> per frame</td></tr>
  <tr><td>Live position</td><td>GPS marker at centre (red=follow, blue=free), re-centres ~1&nbsp;Hz in follow mode</td></tr>
  <tr><td>Track recording</td><td>Appends a point every &gt;5&nbsp;m moved, accumulates distance + speed, magenta polyline (max 1200 pts)</td></tr>
  <tr><td>GPX export</td><td>On exit writes <code>/evil/tracks/trk_NNN.gpx</code> with UTC timestamps (Strava / Komoot)</td></tr>
  <tr><td>Geofence overlay</td><td>Orange radius circles + dots; live ENTER/EXIT banners, event log, and per-zone action launch</td></tr>
  <tr><td>Pan / zoom</td><td>Arrow-cluster pan (48&nbsp;px steps), zoom 13-17</td></tr>
</table>

<hr/>

<h2>💾 SD Layout</h2>
<p>
Tiles follow the standard <b>slippy-map</b> folder tree, under <code>/evil/maps/</code> (a legacy
<code>/maps/</code> at the card root is auto-migrated to <code>/evil/maps/</code> on first open via an instant
<code>SD.rename</code>, and is also accepted as a fallback base):
</p>
<pre>
/evil/maps/&lt;z&gt;/&lt;x&gt;/&lt;y&gt;.jpg     satellite tile  (ESRI World Imagery, JPEG)  <- tried first
/evil/maps/&lt;z&gt;/&lt;x&gt;/&lt;y&gt;.png     street tile     (OpenStreetMap, PNG)        <- fallback

  e.g.  /evil/maps/16/33123/22543.jpg
        z = zoom level (13..17)
        x = tile column, y = tile row  (Web-Mercator / OSM scheme)

/evil/tracks/trk_000.gpx            recorded tracks, auto-numbered on export
</pre>
<p>
Tiles are prepared on a PC with the companion tool <b><code>tools/map_tiles_downloader.py</code></b>. It
downloads a region by place name, bounding box, or
centre + radius for a zoom range, writing the exact <code>evil/maps/&lt;z&gt;/&lt;x&gt;/&lt;y&gt;</code> layout the
firmware expects; you then copy the <code>evil/</code> folder to the SD root. <b>Satellite (ESRI) is recommended</b>
- OSM blocks bulk downloads and returns an identical "blocked" placeholder, which the tool detects and aborts on.
This page is about the on-device viewer; the downloader is only a one-time preparation step.
</p>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p>Open it from <b>Geofences &rarr; "Offline map + track"</b>. All interaction is on the Cardputer keyboard:</p>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Pan up / down (48&nbsp;px) - also drops out of follow into free mode</td></tr>
  <tr><td><code>,</code> / <code>/</code></td><td>Pan left / right (48&nbsp;px)</td></tr>
  <tr><td><code>=</code> / <code>+</code></td><td>Zoom in (up to z17)</td></tr>
  <tr><td><code>-</code> / <code>_</code></td><td>Zoom out (down to z13)</td></tr>
  <tr><td><code>g</code></td><td>Toggle GPS-follow; when re-enabled it recentres on your live position immediately</td></tr>
  <tr><td><code>r</code></td><td>Start / stop track recording (REC)</td></tr>
  <tr><td><code>` </code> / <code>BACKSPACE</code> (DEL)</td><td>Exit the viewer (writes the GPX if a track was recorded)</td></tr>
</table>
<p>
<b>Top bar</b> shows the zoom level, <code>GPS</code>/<code>no-fix</code>, <code>follow</code>/<code>free</code>, a
<code>g=GPS</code> hint when free with a fix, and an orange <code>&lt;n&gt; miss</code> count of tiles not found on
SD. <b>Bottom bar</b> shows <code>REC</code>/<code>---</code>, cumulative distance (km) and speed (km/h), or
<code>track n/a (RAM)</code> if the point buffers could not be allocated.
</p>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li><b>On a PC</b>, run <code>map_tiles_downloader.py --source satellite --place "Caen, France" --zoom 13 17 --out ./sd</code>
      (or <code>--bbox</code> / <code>--lat --lon --radius-km</code>) to fetch the region.</li>
  <li>Copy the generated <code>evil/maps/</code> folder onto the <b>FAT32</b> SD card (merge into <code>/evil/</code>)
      and insert the card.</li>
  <li>On the device, go to <b>Geofences &rarr; "Offline map + track"</b>. Wait for a GPS fix - the centre marker
      turns red and the view follows you.</li>
  <li>Pan with <code>;</code>&nbsp;<code>.</code>&nbsp;<code>,</code>&nbsp;<code>/</code>, zoom with
      <code>=</code>/<code>-</code>. Press <code>g</code> to snap back to your position.</li>
  <li>Press <code>r</code> to record a track; watch the magenta trail, distance and speed grow. Any geofence you
      cross raises an ENTER/EXIT banner (and runs its action if it has one).</li>
  <li>Press <code>DEL</code> / <code>` </code> to exit. If the track has more than one point it is saved to
      <code>/evil/tracks/trk_NNN.gpx</code>; import it into Strava / Komoot.</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Source file</td><td><code>src/mapview.h</code> - <code>mapview::mapViewUI(startLat, startLon)</code></td></tr>
  <tr><td>Entry point</td><td>Geofences menu "Offline map + track" (<code>geofenceMenu()</code>, <code>src/wigle_geofence.h</code>)</td></tr>
  <tr><td>Tile size</td><td>256x256 px</td></tr>
  <tr><td>Tile base</td><td><code>/evil/maps</code> (fallback <code>/maps</code>; auto-migrated via <code>SD.rename</code>)</td></tr>
  <tr><td>Tile format</td><td><code>.jpg</code> (ESRI satellite) tried first, else <code>.png</code> (OSM street)</td></tr>
  <tr><td>Zoom range</td><td>z13 - z17 (<code>ZMIN</code>=13, <code>ZMAX</code>=17); opens at z16</td></tr>
  <tr><td>Default centre</td><td>Caen <code>49.1829, -0.3707</code> when no GPS fix at launch</td></tr>
  <tr><td>Rendering</td><td><code>M5Canvas</code> 16-bit (~64&nbsp;KB) &rarr; 8-bit (~32&nbsp;KB) &rarr; direct; one <code>pushSprite</code>/frame; 3x3 tile grid</td></tr>
  <tr><td>Track buffer</td><td>Heap, up to 1200 points (~9.6&nbsp;KB); new point every &gt;5&nbsp;m moved</td></tr>
  <tr><td>Track export</td><td>GPX 1.1 to <code>/evil/tracks/trk_NNN.gpx</code>, UTC <code>&lt;time&gt;</code> per point when GPS clock valid</td></tr>
  <tr><td>GPS</td><td><code>TinyGPSPlus</code> over <code>cardgps</code> UART; follow re-centres ~1&nbsp;Hz</td></tr>
  <tr><td>Overlays</td><td>Magenta track polyline, orange geofence circles + dots, red/blue position marker</td></tr>
  <tr><td>Radio</td><td>None - fully offline, no WiFi / HAT</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>No tiles = grey squares.</b> You must pre-download and copy the tiles first; missing tiles render as dark
      grey and are counted as <code>miss</code> in the top bar. Make sure your downloaded zoom range covers the
      levels you actually pan to (the viewer allows z13-z17).</li>
  <li><b>Satellite over street.</b> ESRI <code>.jpg</code> tiles tolerate offline caching; OSM <code>.png</code>
      bulk downloads are blocked by the provider (identical "blocked" placeholder), so prefer
      <code>--source satellite</code>. If both <code>.jpg</code> and <code>.png</code> exist for a tile, the JPEG
      wins.</li>
  <li><b>FAT32 only.</b> The firmware's SD library dislikes exFAT / NTFS - format the card FAT32.</li>
  <li><b>GPS clock drives timestamps.</b> GPX points only get a <code>&lt;time&gt;</code> when the GPS date/time is
      valid (year &ge; 2020); without it the track still records positions, just untimed.</li>
  <li><b>Track lives in RAM until you exit.</b> Points are held on the heap and only flushed to GPX on exit; if the
      1200-point buffer fills, no further points are added. If the heap allocation fails at entry the bottom bar
      reads <code>track n/a (RAM)</code> and recording is disabled (the map still works).</li>
  <li><b>Panning drops follow.</b> Any pan switches to free mode; press <code>g</code> to re-enable follow and
      snap back to your live position.</li>
  <li><b>Geofence actions fire from the map.</b> Entering a zone that has an associated action launches that module
      (blocking) and returns to the map afterwards - expect the map to disappear briefly when that happens.</li>
  <li>The same SD tile set is reused by the WiFi-radar "satellite + wardriving track" page; it reads the identical
      <code>/evil/maps/</code> layout via <code>mapview::tileBase()</code>.</li>
</ul>
