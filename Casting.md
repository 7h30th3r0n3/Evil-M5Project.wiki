<div align="center">
  <h1>📺 Casting</h1>
  <p>
    A LAN <strong>cast discovery + media-push</strong> tool. The Cardputer finds cast receivers on the
    network - <strong>Chromecast</strong> (mDNS), <strong>DIAL</strong> smart TVs (SSDP) and <strong>Roku</strong>
    (ECP) - then launches YouTube on them, drives a <strong>universal remote</strong> (volume / mute / stop,
    play / pause / next), and stops playback. Preset videos are read from a plain-text list on the SD card. All
    buffers and sockets are allocated only while the menu is open (zero static RAM at boot).
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This <b>actively drives other people's screens</b>. It probes the LAN with SSDP / mDNS, then issues real
LAUNCH / volume / stop commands to any Chromecast, DIAL TV or Roku it finds. Only run it on a network and
against devices you <b>own or are explicitly authorized to test</b>. Casting unexpected media to a display you
do not control, or interrupting someone else's playback, can be disruptive and is likely unlawful in most
jurisdictions. Treat it as a lab / demo tool.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>None extra.</b> It uses the Cardputer's <b>built-in WiFi radio</b> in station (STA) mode - the Cardputer
must already be joined to the same LAN as the target (the menu refuses to start if WiFi is not connected). A
<b>microSD card</b> is needed only for the preset-video list (<code>/casting_videos.txt</code>); it is created
automatically with defaults on first use. No HAT.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  Cardputer (STA, same LAN)  ----- discover ----->  cast receivers
                                                        |
    1. DISCOVER :
         SSDP M-SEARCH :1900  -> DIAL smart TVs (urn:dial-multiscreen-org:service:dial:1) + Roku (roku:ecp)
         mDNS PTR     :5353   -> Chromecast (_googlecast._tcp.local), friendly name from "fn="
    2. PICK a target from the list (tagged [Cast] / [DIAL] / [Roku]), or ** Rescan **
    3. ACT :
         Chromecast -> Cast v2 YouTube (TLS :8009 LAUNCH + YouTube Lounge) , Remote (sound/play)
         DIAL TV    -> DIAL YouTube (POST to the device's Application-URL) , Stop
         Roku       -> ECP keypress / launch (YouTube 837, Netflix 12, Media Player 2213)
    4. Preset videos loaded from SD : /casting_videos.txt  ("name|videoId" per line)
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Discovery runs two independent probes at the entry of the menu, each with a <b>2.5 s</b> budget (and
cancellable with the <code>`</code> backtick):
</p>
<ul>
  <li><b>SSDP (UDP :1900)</b> - sends three unicast-reply <code>M-SEARCH</code> datagrams to
      <code>239.255.255.250</code> with search targets <code>urn:dial-multiscreen-org:service:dial:1</code>,
      <code>roku:ecp</code> and <code>ssdp:all</code>, then parses the replies. A device with a
      <code>Roku</code> <code>SERVER:</code> / <code>roku:ecp</code> is tagged as <b>Roku</b> (control port
      8060); anything advertising DIAL (or just a <code>LOCATION:</code>) is tagged <b>DIAL</b>, with the control
      port taken from the <code>LOCATION</code> URL.</li>
  <li><b>mDNS (UDP :5353)</b> - sends a multicast <b>PTR query</b> for <code>_googlecast._tcp.local</code> and
      keeps replies that mention <code>_googlecast</code>, tagging them as <b>Chromecast</b> (port 8008). A
      friendly name is lifted from the <code>fn=</code> TXT field when present, otherwise it shows as
      "Chromecast".</li>
</ul>
<p>
<b>Chromecast playback uses the Cast v2 protocol</b> (<code>castv2.h</code>). Google removed the simple DIAL
app endpoint on Chromecast, so a real play needs the CastChannel: the Cardputer opens a <b>TLS socket to port
8009</b> (<code>WiFiClientSecure</code>, <code>setInsecure()</code>, 8 s handshake) and speaks the
length-prefixed <b>protobuf</b> <code>CastMessage</code> format, encoded by hand (no protobuf library). The
sequence is:
</p>
<ol>
  <li><code>CONNECT</code> + <code>LAUNCH</code> the YouTube receiver app (appId <code>233637DE</code>) on the
      receiver channel, replying to <code>PING</code> with <code>PONG</code> heartbeats, and read back the
      app's <code>transportId</code>.</li>
  <li>Connect to that transport and ask the YouTube MDX namespace
      (<code>urn:x-cast:com.google.youtube.mdx</code>) for <code>getMdxSessionStatus</code> to obtain the
      <b>screenId</b>, then close the TLS socket (one TLS session at a time, heap-safe).</li>
  <li>Over HTTPS to <code>youtube.com</code>, call the <b>YouTube Lounge API</b>: fetch a lounge token for the
      screenId, <code>bind</code> a remote-control session (device name <code>Evil-Cardputer</code>), then
      <code>setPlaylist</code> with the chosen <code>videoId</code> - which is what actually starts playback.</li>
</ol>
<p>
Once bound, the same Lounge session is reused to send <code>play</code> / <code>pause</code> /
<code>next</code> / <code>previous</code> commands. Separately, the <b>receiver channel</b> commands
(<code>GET_STATUS</code>, <code>SET_VOLUME</code>, <code>SET_MUTE</code>, <code>STOP</code>) are <b>universal</b>
- they work on any Chromecast / Cast device over the :8009 TLS channel, independent of the Lounge session, and
each opens and closes its own short-lived TLS connection.
</p>
<p>
<b>DIAL TVs</b> are driven over plain HTTP: the Cardputer GETs the device-description (the SSDP
<code>LOCATION</code>, or <code>/ssdp/device-desc.xml</code> as a fallback) to read the real
<code>Application-URL</code> header, then <code>POST</code>s to <code>&lt;Application-URL&gt;/YouTube</code>
with <code>v=&lt;videoId&gt;</code> to launch, and <code>DELETE</code>s <code>.../YouTube/run</code> to stop.
<b>Roku</b> uses its ECP REST API on :8060 (<code>/keypress/&lt;key&gt;</code> and
<code>/launch/&lt;appId&gt;</code>).
</p>

<hr/>

<h2>📦 What It Does</h2>
<table>
  <tr><th>Capability</th><th>Detail</th></tr>
  <tr><td>Discover Chromecast</td><td>mDNS PTR <code>_googlecast._tcp.local</code> on :5353; friendly name from <code>fn=</code>; control over Cast v2 TLS :8009</td></tr>
  <tr><td>Discover DIAL TVs</td><td>SSDP M-SEARCH <code>urn:dial-multiscreen-org:service:dial:1</code> on :1900; control port parsed from <code>LOCATION</code></td></tr>
  <tr><td>Discover Roku</td><td>SSDP <code>roku:ecp</code> / <code>Roku</code> SERVER header; ECP control on :8060</td></tr>
  <tr><td>Launch YouTube (Chromecast)</td><td>Cast v2 LAUNCH appId <code>233637DE</code> + YouTube Lounge <code>setPlaylist</code> by videoId</td></tr>
  <tr><td>Launch YouTube (DIAL)</td><td>HTTP POST <code>v=&lt;videoId&gt;</code> to the TV's <code>Application-URL</code>/YouTube</td></tr>
  <tr><td>Launch YouTube / Netflix (Roku)</td><td>ECP launch (YouTube appId 837 with <code>contentId</code>, Netflix 12, Media Player 2213 for an mp4 URL)</td></tr>
  <tr><td>Universal remote</td><td>Volume, mute, stop (Cast receiver channel) + play / pause / next / previous (Lounge)</td></tr>
  <tr><td>Stop playback</td><td>Cast <code>STOP</code> (back to backdrop), or DIAL DELETE of the YouTube app instance</td></tr>
  <tr><td>Preset videos</td><td>Loaded from <code>/casting_videos.txt</code> on SD (<code>name|videoId</code>, up to 60 entries); default list auto-created</td></tr>
</table>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p>
Open <b>Casting Chrome</b> from the main menu. The Cardputer must already be on WiFi (STA). It scans, then shows
the target list; selecting a target opens an action sub-menu that differs by kind.
</p>
<table>
  <tr><th>Context</th><th>Entries</th></tr>
  <tr><td>Target list</td><td>One row per device, tagged <code>[Cast]</code> / <code>[DIAL]</code> / <code>[Roku]</code> with name + IP, plus <code>** Rescan **</code></td></tr>
  <tr><td>Chromecast actions</td><td><code>Cast v2 YouTube (SD)</code>, <code>Remote (sound/play)</code>, <code>DIAL YouTube (SD)</code>, <code>DIAL videoId (input)</code>, <code>App by name (Netflix...)</code>, <code>Stop YouTube</code>, <code>Back</code></td></tr>
  <tr><td>DIAL actions</td><td><code>DIAL YouTube (SD)</code>, <code>DIAL videoId (input)</code>, <code>App by name (Netflix...)</code>, <code>Stop YouTube</code>, <code>Back</code></td></tr>
  <tr><td>Roku actions</td><td><code>Home</code>, <code>Play URL (Media Player)</code>, <code>Launch YouTube</code>, <code>Launch Netflix</code>, <code>Remote keypad</code>, <code>Type text</code>, <code>Back</code></td></tr>
</table>
<p>
Menu navigation: <code>;</code> up, <code>.</code> down, <code>ENTER</code> select, <code>BACKSPACE</code> or
<code>`</code> back / cancel (the backtick also aborts a scan in progress). In the <b>Chromecast remote</b>
screen the live keys are: <code>;</code>/<code>.</code> volume up/down, <code>m</code> mute toggle,
<code>ENTER</code> play / pause, <code>/</code> next, <code>,</code> previous, <code>s</code> stop,
<code>`</code> quit. In the <b>Roku remote keypad</b>: <code>;</code>/<code>.</code>/<code>,</code>/<code>/</code>
are Up/Down/Left/Right, <code>ENTER</code> Select, <code>BACKSPACE</code> Back, <code>h</code> Home,
<code>`</code> quit.
</p>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li>Join the Cardputer to the same WiFi (STA) as the target TV / Chromecast.</li>
  <li>Open <b>Casting Chrome</b>. It scans SSDP then mDNS (about 2.5 s each) and lists what it found; use
      <code>** Rescan **</code> if a device is missing.</li>
  <li>Select the target. For a <b>Chromecast</b>, pick <code>Cast v2 YouTube (SD)</code>, choose a preset video,
      and wait a few seconds for the LAUNCH + Lounge handshake - the screen confirms the video launched on success.</li>
  <li>For a <b>DIAL smart TV</b>, pick <code>DIAL YouTube (SD)</code> (or <code>DIAL videoId (input)</code> to
      type an id); an HTTP 2xx / 3xx is reported as OK.</li>
  <li>Open <code>Remote (sound/play)</code> on a Chromecast to adjust volume / mute, play / pause, skip
      tracks, or stop.</li>
  <li>Edit <code>/casting_videos.txt</code> on the SD card to add your own <code>name|videoId</code> lines; the
      default list is regenerated by the serial command <code>cast_reset_videos</code>.</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Menu entry</td><td>"Casting Chrome" -&gt; <code>castingMenu()</code> (requires WiFi STA connected)</td></tr>
  <tr><td>Discovery</td><td>SSDP M-SEARCH :1900 (DIAL + Roku) and mDNS PTR <code>_googlecast._tcp.local</code> :5353, ~2.5 s each</td></tr>
  <tr><td>Chromecast control</td><td>Cast v2 CastChannel over <b>TLS :8009</b>, length-prefixed protobuf <code>CastMessage</code> (hand-encoded)</td></tr>
  <tr><td>YouTube receiver</td><td>appId <code>233637DE</code>; namespaces connection / heartbeat / receiver / <code>youtube.mdx</code></td></tr>
  <tr><td>Play path</td><td>Cast v2 LAUNCH + <code>getMdxSessionStatus</code> (screenId) -&gt; YouTube Lounge API over HTTPS (token -&gt; bind -&gt; <code>setPlaylist</code>)</td></tr>
  <tr><td>Universal remote</td><td>Receiver channel <code>GET_STATUS</code> / <code>SET_VOLUME</code> / <code>SET_MUTE</code> / <code>STOP</code>; Lounge <code>play</code>/<code>pause</code>/<code>next</code>/<code>previous</code></td></tr>
  <tr><td>TLS</td><td><code>WiFiClientSecure</code> <code>setInsecure()</code>, 6-8 s handshake; one TLS session at a time (heap-safe)</td></tr>
  <tr><td>DIAL control</td><td>HTTP GET device-desc for <code>Application-URL</code>, POST <code>v=&lt;videoId&gt;</code> to launch, DELETE <code>/run</code> to stop</td></tr>
  <tr><td>Roku control</td><td>ECP :8060 <code>/keypress/&lt;key&gt;</code> and <code>/launch/&lt;appId&gt;</code> (YouTube 837, Netflix 12, Media Player 2213)</td></tr>
  <tr><td>Preset list</td><td><code>/casting_videos.txt</code> on SD: <code>name|videoId</code> per line, <code>#</code> comments, up to 60 entries</td></tr>
  <tr><td>Serial commands</td><td><code>castv2 &lt;ip&gt; [videoId]</code> (launch on a Chromecast), <code>cast_reset_videos</code> (regenerate the default list)</td></tr>
  <tr><td>Memory</td><td>Zero static RAM at boot; lists / sockets allocated on menu entry, freed on exit</td></tr>
  <tr><td>Scope</td><td>Lab / authorized use only</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>Chromecast needs Cast v2, not DIAL.</b> Only <code>Cast v2 YouTube (SD)</code> actually starts
      playback on a Chromecast; the plain <code>DIAL YouTube</code> path works on DIAL-compatible smart TVs,
      not on Chromecast.</li>
  <li><b>Internet is required for a Chromecast play.</b> The second stage talks to the real YouTube Lounge API
      over HTTPS (<code>youtube.com</code>), so the Cardputer's STA link must have internet, not just LAN
      reachability to the device.</li>
  <li><b>TLS is unauthenticated.</b> The Cast v2 socket uses <code>setInsecure()</code> (no certificate
      validation) - fine for a local receiver, but worth knowing.</li>
  <li><b>Universal remote vs Lounge.</b> Volume / mute / stop go straight to the Cast receiver channel and work
      on any Cast device; play / pause / next / previous need a bound Lounge session (shown as
      <code>Lounge: ok</code> in the remote UI), which only exists after a YouTube launch.</li>
  <li><b>Preset file is auto-seeded.</b> If <code>/casting_videos.txt</code> is missing it is created with a
      default list (Evil-M5project / hacking videos plus a couple of classics); <code>videoId</code> is the part
      after <code>watch?v=</code> in a YouTube URL.</li>
  <li><b>Results are HTTP codes.</b> Actions report the raw HTTP status; a 2xx / 3xx is treated as success, a
      <code>Fail/limit</code> often means the device rejected or rate-limited the request.</li>
  <li><b>Everything is echoed to serial</b> (<code>[CAST]</code> / <code>[CV2]</code> lines), including the
      enumerated target list - handy for scripting or driving it over the USB console.</li>
</ul>
