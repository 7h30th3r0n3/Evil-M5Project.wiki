<div align="center">
  <h1>🍎 Apple BLE Sniff (Continuity)</h1>
  <p>
    Passive decoder for Apple's <strong>Continuity</strong> BLE advertisements.<br/>
    See nearby AirPods, iPhones, Macs and what they are broadcasting - battery,
    activity, hotspot, AirDrop/Handoff/Find My presence - without connecting.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
Built-in BLE radio (no HAT needed)
         │
         ▼
Listen for Apple manufacturer data (company 0x004C)
         │
         ▼
Parse the Continuity TLV messages [type][len][payload]
         │
         ▼
Decode: AirPods battery, Nearby Info, Tethering, AirPlay...
         │
         ▼
Live list + detail per device
</pre>
</div>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Apple devices constantly broadcast small BLE advertisements for <b>Continuity</b> (the glue behind Handoff, AirDrop, instant hotspot, AirPods pairing...). They are sent as Apple manufacturer data (company ID <b>0x004C</b>) and carry one or more <b>TLV messages</b>: <code>[type][length][payload]</code>.<br/><br/>
This module listens passively and decodes the common message types, so you can see what Apple gear around you is announcing - no connection, no transmission, pure recon.<br/><br/>
<b>Privacy note:</b> Apple randomises the BLE MAC roughly every 15 minutes, so a device's identity is <b>not persistent</b> across rotations. These adverts no longer trigger any "appless" pop-up (iOS never did; Android stopped end of 2018) - you are simply reading what is shouted in the clear.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>None extra - uses the Cardputer's <b>built-in BLE radio</b>. No Cap HAT required.</p>

<hr/>

<h2>📟 Decoded Messages</h2>
<table>
  <tr><th>Type</th><th>Message</th><th>Decoded</th></tr>
  <tr><td>0x07</td><td>Proximity Pairing</td><td>AirPods model + left/right/case battery %, charging, lid state</td></tr>
  <tr><td>0x10</td><td>Nearby Info</td><td>device activity, lock state, WiFi status</td></tr>
  <tr><td>0x0E</td><td>Tethering Source</td><td>personal hotspot battery + cell signal</td></tr>
  <tr><td>0x09</td><td>AirPlay</td><td>target IPv4 address</td></tr>
  <tr><td>0x05 / 0x0C / 0x08 / 0x0F / 0x12</td><td>AirDrop / Handoff / Hey Siri / Nearby Action / Find My</td><td>presence flag</td></tr>
</table>
<p>AirPods / Beats models are mapped by their 16-bit model code (AirPods 1-4, Pro, Pro 2/3, Max, BeatsX, Beats Flex/Solo3/Studio3, Powerbeats...).</p>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Keys</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Scroll the device list</td></tr>
  <tr><td><code>Enter</code></td><td>Detail view (all decoded fields for the selected device)</td></tr>
  <tr><td><code>Backspace</code></td><td>Back to main menu</td></tr>
</table>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Radio</td><td>Built-in BLE (NimBLE), passive scan</td></tr>
  <tr><td>Manufacturer ID</td><td>0x004C (Apple)</td></tr>
  <tr><td>Format</td><td>Continuity TLV messages (type / length / payload)</td></tr>
  <tr><td>Byte layout</td><td>Per furiousMAC / OpenPods research</td></tr>
  <tr><td>Identity</td><td>Randomised MAC (~15 min) - not persistent</td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for <b>authorized security testing and research</b>.<br/>
This tool only <b>reads public BLE advertisements</b> - it does not connect, track, or transmit.<br/>
Respect the privacy of people around you.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>Can I track a specific person's iPhone?</b></h3>
<p>
No. Apple randomises the BLE MAC about every 15 minutes, so you cannot follow a device across rotations. This is a snapshot of what is being broadcast nearby.
</p>

<h3><b>Why can I see AirPods battery levels?</b></h3>
<p>
The battery/charge/lid info is part of the Proximity Pairing advertisement (type 0x07) that AirPods broadcast openly so your own Apple devices can show the pop-up. It is not encrypted, so any BLE receiver can read it.
</p>

<h3><b>Does this pop up anything on nearby phones?</b></h3>
<p>
No. It is receive-only. There is no transmission and no "appless" notification spam.
</p>
