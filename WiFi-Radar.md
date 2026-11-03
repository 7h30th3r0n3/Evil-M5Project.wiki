<div align="center">
  <h1>📡 WiFi Radar</h1>
  <p>
    A <strong>100% passive</strong> 2.4 GHz radar in a green phosphor "scouter" style.<br/>
    Listens to 802.11 and BLE, plots every nearby device as a blip, classifies traffic,
    and flags deauth attacks and handshakes. Ported from the standalone DragonRadar app.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
  Built-in 2.4 GHz radio (no HAT)
      |
      v
  SCOPE    radar sweep, each device is a blip (angle = device, radius = signal)
      |
      +--  Types      how much mgmt / ctrl / data / attack traffic
      +--  List       every device (MAC, type, channel, RSSI, age)
      +--  Channels   activity bars across channels 1-14
      +--  BLE        switch the radio to a passive Bluetooth scan
      +--  Detail     full info on the aimed device
      |
      v
  Optional: live capture --&gt; Wireshark over USB  (press 'p')
</pre>
</div>

<p><i>In plain words: a passive "radar" that shows every WiFi and Bluetooth device around you as a
dot on a scope, tells you what kind of traffic is in the air, and warns you when it sees a WiFi
deauth attack. It only listens, it never transmits.</i></p>

<hr/>

<h2>🎯 How It Works</h2>
<p>
WiFi Radar puts the Cardputer's 2.4 GHz radio into <b>promiscuous mode</b> and listens to every
802.11 frame in the air, without ever transmitting. Each frame is classified as
<b>management</b>, <b>control</b>, <b>data</b> or <b>attack</b>, and every device it hears becomes a
<b>blip</b> on a circular radar scope: the angle is derived from a hash of the MAC address (so a
device always sits at the same bearing) and the radius from its signal strength (strong = near the
centre).<br/><br/>
It also watches for <b>deauthentication / disassociation</b> bursts (the classic WiFi denial-of-service
and handshake-forcing attack) and <b>EAPOL</b> handshakes, raising an on-screen alert (and an optional
beep) when it sees them. A separate <b>BLE</b> view switches the single 2.4 GHz radio over to a passive
Bluetooth Low Energy advertisement scan, tracking BLE devices as blips the same way.<br/><br/>
Everything is <b>receive-only</b>: no injection, no probe requests, no BLE scan requests. It is a
situational-awareness tool, not an attack tool.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
None. WiFi Radar uses the Cardputer's built-in ESP32-S3 2.4 GHz radio for both the WiFi and BLE views.
No Cap HAT required.
</p>

<hr/>

<h2>📦 Views</h2>

<h3>Scope</h3>
<p>The main radar. A sweeping line paints blips for every heard device.</p>
<ul>
  <li>Angle = MAC-hash bearing (stable per device), radius = RSSI (closer to centre = stronger).</li>
  <li>The aimed device is highlighted; cycle the aim with <code>;</code> / <code>.</code>.</li>
  <li>A deauth/disassoc burst flashes an attack alert on the scope.</li>
</ul>

<h3>Types</h3>
<p>Live counters for the four frame classes: <b>management</b>, <b>control</b>, <b>data</b> and
<b>attack</b> (deauth/disassoc/EAPOL), so you can see at a glance what the air is made of.</p>

<h3>List</h3>
<p>A scrollable table of tracked devices with MAC, frame type, channel, RSSI, and how long ago each was
last heard.</p>

<h3>Channels</h3>
<p>Activity bars across 2.4 GHz channels 1-14, showing where the traffic is. Lock onto a channel with
<code>,</code> / <code>/</code>, or let the radio hop with <code>h</code>.</p>

<h3>BLE</h3>
<p>Switches the radio to a <b>passive BLE advertisement scan</b> and plots BLE devices as blips. Because
there is a single 2.4 GHz radio, the BLE view and the WiFi views are mutually exclusive (the radio can do
one at a time).</p>

<h3>Detail</h3>
<p>Full information on the currently aimed device: MAC, vendor-ish class, channel (and the AP's declared
channel for APs), RSSI, frame counts and age.</p>

<hr/>

<h2>🧪 Wireshark bridge</h2>
<p>
Press <code>p</code> to stream the live capture to a computer as <b>pcap over USB-CDC</b>. On the desktop,
the extcap helper shipped in the repo (<code>utilities/WiFi-Radar-Wireshark/evil-wifi-radar-extcap.py</code>, see
<code>utilities/WiFi-Radar-Wireshark/WIRESHARK-CARDPUTER.md</code>) exposes the Cardputer as a capture interface in Wireshark, so
you can inspect the frames live with a proper link layer (radiotap for WiFi, BLE-LL for the BLE view).
</p>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Keys</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Aim: cycle the selected device</td></tr>
  <tr><td><code>,</code> / <code>/</code></td><td>Channel down / up (locks the channel)</td></tr>
  <tr><td><code>h</code></td><td>Unlock channel (resume hopping)</td></tr>
  <tr><td><code>Enter</code></td><td>Cycle view (Scope -> Types -> List -> Channels -> BLE -> Detail)</td></tr>
  <tr><td><code>p</code></td><td>Toggle pcap stream to Wireshark</td></tr>
  <tr><td><code>a</code></td><td>Toggle the deauth alert beep (off by default)</td></tr>
  <tr><td><code>c</code></td><td>Include / exclude control frames</td></tr>
  <tr><td><code>r</code></td><td>Reset the radar</td></tr>
  <tr><td><code>Backspace</code></td><td>Back / exit to the menu</td></tr>
</table>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Radio</td><td>Built-in ESP32-S3 2.4 GHz (WiFi promiscuous or BLE scan, one at a time)</td></tr>
  <tr><td>Mode</td><td>Receive only. No injection, no probe/scan requests, no transmit</td></tr>
  <tr><td>Frame classes</td><td>Management, control, data, attack (deauth / disassoc / EAPOL)</td></tr>
  <tr><td>Blip mapping</td><td>Angle = MAC hash, radius = RSSI</td></tr>
  <tr><td>Channels</td><td>1-14, lockable or hopping</td></tr>
  <tr><td>Export</td><td>Live pcap over USB-CDC (radiotap / BLE-LL), Wireshark extcap</td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
WiFi Radar is a <b>passive monitoring</b> tool. It only listens; it never transmits, injects, deauthenticates
or jams. Passive radio monitoring may still be regulated in your jurisdiction. Use for authorized
situational awareness and research.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>Can it deauth or jam?</b></h3>
<p>No. WiFi Radar is receive-only. It <b>detects</b> deauth/disassoc attacks from other devices, but it
never sends them. For nothing in this module is a frame ever transmitted.</p>

<h3><b>Why can't I see WiFi and BLE at the same time?</b></h3>
<p>The Cardputer has a single 2.4 GHz radio. It can run WiFi promiscuous mode or a BLE scan, but not both
simultaneously, so the BLE view takes the radio over while it is open and the WiFi views pause.</p>

<h3><b>How do I get the capture into Wireshark?</b></h3>
<p>Press <code>p</code> to start the pcap stream, then on your computer use the
<code>utilities/WiFi-Radar-Wireshark/evil-wifi-radar-extcap.py</code> helper (instructions in <code>utilities/WiFi-Radar-Wireshark/WIRESHARK-CARDPUTER.md</code>)
to add the Cardputer as a Wireshark capture interface over USB.</p>

<h3><b>Why do devices always appear at the same angle?</b></h3>
<p>The bearing is a hash of the MAC address, so a given device keeps a stable position on the scope while
its distance from the centre tracks its signal strength. This makes it easy to recognize the same device
across sweeps.</p>
