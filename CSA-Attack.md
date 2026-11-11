<div align="center">
  <h1>📻 CSA Attack</h1>
  <p>
    Spoofs a target access point's beacon carrying an 802.11 Channel Switch Announcement (CSA) element,<br/>
    telling associated clients to move to a bogus channel so they lose their link. A management-frame denial-of-service attack, in the same family as the deauther.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This is an <b>active, disruptive attack</b>. It forges beacons for a network you do not own and pushes its clients off-channel,
knocking them offline. Use it <b>only</b> on networks you own or are explicitly authorized to test, in an isolated environment.
Running it against third-party networks is illegal in most jurisdictions.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Built-in Wi-Fi radio (hardware)
         │
         ▼
[scan]   device scans nearby APs and lists them (SSID + channel)
         │
         ▼
[pick]   choose the target AP with ; / . and Enter
         │
         ▼
[build]  craft a spoofed beacon for that BSSID/SSID carrying a
         CSA information element pointing at a bogus channel
         │
         ▼
[send]   ENTER starts the flood: 8 beacons per loop via raw 802.11 TX,
         each with a fresh sequence number and a "newer" TSF timestamp
         │
         ▼
[effect] clients that honour CSA leave the real channel -> link drops
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The 802.11 standard lets an AP tell its clients to follow it to a new channel using the <b>Channel Switch Announcement</b>
information element (element ID 37, <code>0x25</code>), for example to avoid radar interference. A client that trusts the
announcement switches channels at the scheduled time. This module abuses that trust: it impersonates the target AP and announces
a switch to a channel the real AP is not on, so compliant clients walk away from the real network.
</p>
<ul>
  <li><b>Spoofed beacon:</b> builds a beacon frame (frame control <code>0x80</code>) with a broadcast destination and the target's
  BSSID as source/BSSID, the real SSID, standard supported rates, and a DS Parameter element advertising the AP's current channel.</li>
  <li><b>CSA element:</b> appends element ID <code>0x25</code>, length 3, with <i>switch mode = 1</i> (stop transmitting until the
  switch), the new channel, and <i>count = 1</i> (switch almost immediately).</li>
  <li><b>New channel choice:</b> if the real channel is ≤ 6 it announces channel + 5, otherwise channel - 5, so the bogus target
  is well away from the real one.</li>
  <li><b>Looking legit:</b> before each transmission the frame's 802.11 sequence number is bumped (so clients do not de-duplicate
  the frames) and the TSF timestamp is advanced to a large, increasing value (so the spoofed beacon looks <i>newer</i> than the
  real AP's and the CSA is acted on rather than discarded as stale).</li>
  <li><b>Transmission:</b> frames are injected with <code>esp_wifi_80211_tx</code> on the station interface, 8 at a time, relying on
  the raw-frame sanity-check bypass built into the firmware. A live screen shows the SSID, the <code>ch X -&gt; Y</code> switch,
  the <code>[ ATTACKING ]</code> state and a running beacon count.</li>
</ul>

<hr/>

<h2>🎛️ Controls</h2>
<p>AP picker:</p>
<ul>
  <li><code>;</code> / <code>.</code> - scroll the scanned AP list</li>
  <li><code>Enter</code> - select the target AP</li>
  <li><code>Backspace</code> - cancel</li>
</ul>
<p>Attack screen:</p>
<ul>
  <li><code>Enter</code> - start / stop the CSA beacon flood</li>
  <li><code>Backspace</code> - exit</li>
</ul>

<hr/>

<h2>🖥️ Serial Commands</h2>
<ul>
  <li><code>csa &lt;bssid&gt; &lt;ch&gt; [ssid]</code> - send spoofed CSA beacons for that BSSID on the given channel for ~5 seconds</li>
  <li><code>csa help</code> - usage</li>
</ul>

<hr/>

<h2>📌 Notes</h2>
<ul>
  <li>Effect depends on the client: devices that ignore or validate CSA (and WPA3 Protected Management Frames can blunt related
  spoofing) may shrug it off, while compliant clients hop to the dead channel and drop.</li>
  <li>Cardputer radio is 2.4 GHz only, so both the real and announced channels are in the 2.4 GHz band.</li>
  <li>The serial form runs for a fixed ~5 seconds; the on-device form runs until you stop it with <code>Backspace</code>.</li>
</ul>
