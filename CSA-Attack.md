<div align="center">
  <h1>📻 CSA Attack</h1>
  <p>
    Forges a target access point's beacon carrying an 802.11 <strong>Channel Switch Announcement</strong> (CSA) element,<br/>
    telling associated clients to follow the AP to a <strong>bogus channel</strong> the real AP is not on - so they walk off the
    network and lose their link. An active management-frame denial-of-service attack, in the same family as the
    <a href="Deauther">Deauther</a>.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety - Active DoS</h2>
<p>
This is an <b>active, disruptive attack</b>. It transmits forged beacons for a network you do not own and pushes its clients
off-channel, knocking them offline for as long as the flood runs. Use it <b>only</b> on networks you own or are explicitly
authorized to test, ideally in an isolated / RF-shielded environment. Transmitting spoofed management frames against third-party
networks is <b>illegal in most jurisdictions</b>. The module relies on the firmware's raw-frame sanity-check bypass to inject
these frames, which the stock Wi-Fi stack would otherwise refuse.
</p>

<hr/>

<h2>🛒 Hardware Requirements</h2>
<p>
None extra. Uses the Cardputer's <b>built-in 2.4 GHz Wi-Fi radio</b> - no Cap HAT, no external antenna. Both the scan and the raw
transmit run on the station interface (<code>WIFI_IF_STA</code>). Because the radio is 2.4 GHz only, both the real channel and the
announced bogus channel are in the 2.4 GHz band (1-13).
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Built-in Wi-Fi radio (no HAT)
         │
         ▼
[scan]   WiFi.scanNetworks()  ›  list APs (SSID + channel)
         │
         ▼
[pick]   choose the target AP with ; / . and Enter
         │
         ▼
[build]  craft ONE spoofed beacon for that BSSID/SSID carrying a
         CSA information element pointing at a bogus channel
         (real ch ≤ 6  ›  ch + 5    else  ›  ch - 5)
         │
         ▼
[send]   ENTER starts the flood: 8 beacons per loop via esp_wifi_80211_tx,
         each re-stamped with a fresh sequence number and a "newer" TSF
         │
         ▼
[effect] clients that honour CSA leave the real channel  ›  link drops
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The 802.11 standard lets an AP tell its clients to follow it to a new channel using the <b>Channel Switch Announcement</b>
information element (element ID 37, <code>0x25</code>) - legitimately used, for example, to vacate a channel when radar is
detected (DFS). A client that trusts the announcement switches channels at the scheduled time. This module abuses that trust: it
impersonates the target AP and announces a switch to a channel the real AP is <i>not</i> on, so compliant clients walk away from
the real network and cannot find it again.
</p>

<h3>The spoofed beacon, byte by byte</h3>
<p>A single beacon frame (<code>frame[128]</code>) is built once, then re-stamped and re-sent:</p>
<table>
  <tr><th>Field</th><th>Bytes</th><th>Value / meaning</th></tr>
  <tr><td>Frame control</td><td><code>80 00</code></td><td>type = management, subtype = beacon</td></tr>
  <tr><td>Duration</td><td><code>00 00</code></td><td>-</td></tr>
  <tr><td>Destination</td><td><code>FF FF FF FF FF FF</code></td><td>broadcast</td></tr>
  <tr><td>Source / BSSID</td><td>target BSSID ×2</td><td>impersonates the real AP</td></tr>
  <tr><td>Seq control</td><td><code>00 00</code></td><td>re-stamped before each TX</td></tr>
  <tr><td>Timestamp (TSF)</td><td>8 bytes</td><td>re-stamped before each TX</td></tr>
  <tr><td>Beacon interval</td><td><code>64 00</code></td><td>100 TU</td></tr>
  <tr><td>Capabilities</td><td><code>01 04</code></td><td>ESS + Privacy</td></tr>
  <tr><td>SSID IE</td><td><code>00</code> len ssid</td><td>the real SSID (≤ 32 chars)</td></tr>
  <tr><td>Supported Rates IE</td><td><code>01 08</code> …</td><td>82 84 8b 96 24 30 48 6c</td></tr>
  <tr><td>DS Parameter IE</td><td><code>03 01</code> realch</td><td>advertises the AP's current channel</td></tr>
  <tr><td><b>CSA IE</b></td><td><code>25 03 01</code> newch <code>01</code></td><td>element 37, len 3, <b>mode = 1</b>, new channel, <b>count = 1</b></td></tr>
</table>
<p>
In the CSA element, <b>switch mode = 1</b> tells the client to <i>stop transmitting</i> until the switch happens, and
<b>count = 1</b> schedules the switch almost immediately (one beacon interval away). The <b>new channel</b> is chosen to be well
clear of the real one: if the real channel is <code>&lt;= 6</code> it announces <code>ch + 5</code>, otherwise
<code>ch - 5</code>.
</p>

<h3>Why it looks legitimate</h3>
<p>
Before every transmission the frame is re-stamped by <code>csa_stamp()</code>:
</p>
<ul>
  <li><b>Sequence number bumped</b> - a 12-bit counter is incremented and written into the sequence-control field (bytes 22-23),
  so the client does not de-duplicate the frames as retransmissions of one beacon.</li>
  <li><b>TSF timestamp advanced</b> - the 64-bit timestamp (bytes 24-31) starts at a deliberately high value
  (<code>0x0000010000000000</code>) and is incremented by <code>0x19000</code> (~102400 µs, one beacon interval) each time, so the
  spoofed beacon always looks <b>newer</b> than the real AP's uptime-based TSF and the client acts on the CSA rather than
  discarding it as stale.</li>
</ul>

<h3>Transmission</h3>
<p>
The radio is parked on the <b>real</b> channel (<code>esp_wifi_set_channel(realch)</code>) so clients currently associated there
receive the beacon. Frames are injected with <code>esp_wifi_80211_tx(WIFI_IF_STA, …)</code>, <b>8 at a time per loop</b> with a
5 ms pause, relying on the raw-frame sanity-check bypass compiled into the firmware. The attack runs until you stop it.
</p>

<hr/>

<h2>🖥️ What the Screen Shows</h2>
<p>The attack screen (header <code>CSA Attack</code>) shows:</p>
<table>
  <tr><th>Field</th><th>Shown as</th></tr>
  <tr><td>Target</td><td>the SSID (up to 18 chars)</td></tr>
  <tr><td>Switch</td><td><code>ch X -&gt; Y</code> (real channel to announced bogus channel)</td></tr>
  <tr><td>State</td><td><code>[ ATTACKING ]</code> in red while running, <code>[ stopped ]</code> otherwise</td></tr>
  <tr><td>Counter</td><td><code>beacons: N</code> - total spoofed beacons sent</td></tr>
</table>
<p>The counter and state redraw about every 300 ms while attacking.</p>

<hr/>

<h2>🎛️ On-Device Controls</h2>
<table>
  <tr><th>Context</th><th>Key</th><th>Action</th></tr>
  <tr><td>AP picker</td><td><code>;</code> / <code>.</code></td><td>scroll the scanned AP list (6 visible)</td></tr>
  <tr><td>AP picker</td><td><code>Enter</code></td><td>select the highlighted target AP</td></tr>
  <tr><td>AP picker</td><td><code>Backspace</code></td><td>cancel and return</td></tr>
  <tr><td>Attack screen</td><td><code>Enter</code></td><td>start / stop the CSA beacon flood (toggle)</td></tr>
  <tr><td>Attack screen</td><td><code>Backspace</code></td><td>exit the attack</td></tr>
</table>

<hr/>

<h2>⌨️ Serial Commands</h2>
<p>Over the USB serial console, prefixed <code>csa</code>:</p>
<table>
  <tr><th>Command</th><th>Action</th></tr>
  <tr><td><code>csa &lt;bssid&gt; &lt;ch&gt; [ssid]</code></td><td>send spoofed CSA beacons for that BSSID on channel <code>ch</code> for a fixed <b>~5 seconds</b>. <code>bssid</code> is colon-hex (<code>aa:bb:cc:dd:ee:ff</code>); <code>ssid</code> defaults to <code>test</code>; an invalid or zero channel defaults to 1.</td></tr>
  <tr><td><code>csa help</code></td><td>usage (also shown for a bare <code>csa</code>)</td></tr>
</table>
<p>
The announced bogus channel is derived the same way as on-device (<code>ch + 5</code> if <code>ch &lt;= 6</code>, else
<code>ch - 5</code>). On completion it prints, e.g., <code>csa: 7920 beacons ch6-&gt;11 on MyNet</code>. The serial form cannot be
stopped early; it always runs the full ~5 s burst.
</p>

<hr/>

<h2>🧭 Usage Walkthrough</h2>
<ol>
  <li>Launch <b>CSA Attack</b> (menu entry 104). The device scans and lists nearby APs with their SSID and channel.</li>
  <li>Scroll with <code>;</code> / <code>.</code>, press <code>Enter</code> on your authorized target.</li>
  <li>The attack screen shows the target SSID and the <code>ch X -&gt; Y</code> switch it will announce. Nothing is transmitted
  yet - the state reads <code>[ stopped ]</code>.</li>
  <li>Press <code>Enter</code> to begin. The state flips to <code>[ ATTACKING ]</code> and the beacon counter climbs. Clients that
  honour CSA on the target will hop to the dead channel and drop their connection.</li>
  <li>Press <code>Enter</code> again to pause, or <code>Backspace</code> to exit. For a quick scripted test:
  <code>csa aa:bb:cc:dd:ee:ff 6 MyNet</code>.</li>
</ol>

<hr/>

<h2>📌 Gotchas &amp; Notes</h2>
<ul>
  <li><b>Client-dependent.</b> Effect varies by device: clients that ignore or strictly validate CSA may shrug it off. Notably,
  <b>WPA3 / 802.11w Protected Management Frames</b> protect many management frames and can blunt related spoofing, though a beacon
  CSA is a broadcast beacon rather than a unicast action frame.</li>
  <li><b>2.4 GHz only.</b> Both the real and announced channels are in the 2.4 GHz band, so the bogus channel is always a valid
  2.4 GHz channel number.</li>
  <li><b>On-device vs serial.</b> The on-device form runs until you stop it with <code>Backspace</code>; the serial form runs a
  fixed ~5 s burst and cannot be interrupted.</li>
  <li>The radio transmits on the <b>real</b> channel (where the clients currently are), announcing a move to the bogus one - it
  does not sit on the bogus channel.</li>
  <li>A single beacon template is built once per attack; only the sequence number and TSF change between sends.</li>
</ul>

<hr/>

<h2>🔗 Related</h2>
<ul>
  <li><a href="Deauther">Deauther</a> / <a href="Auto-Deauther">Auto-Deauther</a> - the classic management-frame DoS; CSA is a
  quieter cousin that moves clients instead of kicking them.</li>
  <li><a href="Client-Sniff-And-Deauth">Client Sniff and Deauth</a> - target specific associated clients.</li>
  <li><a href="Beacon-Spam">Beacon Spam</a> / <a href="Evil-Twin">Evil Twin</a> - other beacon-forging tools in this firmware.</li>
</ul>
