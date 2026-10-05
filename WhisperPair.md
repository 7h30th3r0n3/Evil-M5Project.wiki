<div align="center">
  <h1>🎧 WhisperPair (Fast Pair Scanner)</h1>
  <p>
    Passive <strong>BLE scanner</strong> for Google <strong>Fast Pair</strong> devices.<br/>
    Detects nearby earbuds/headphones, reads their Model ID, and flags the ones
    listed as affected in the <em>WhisperPair</em> research (KU Leuven COSIC, 2025).
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
Built-in BLE radio (no HAT needed)
         │
         ▼
Scan for Fast Pair service 0xFE2C
         │
         ▼
Read the 3-byte Model ID (adv service-data, or GATT read)
         │
         ▼
Match against the published WhisperPair device table
         │
         ▼
List devices + flag: AFFECTED / nonce type / hijack time
</pre>
</div>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Google <b>Fast Pair</b> lets earbuds and accessories pop up a one-tap pairing prompt on nearby Android phones. To do that, the accessory broadcasts a BLE advertisement for the Fast Pair service <b>0xFE2C</b> containing a <b>Model ID</b> (a 3-byte value identifying the exact product).<br/><br/>
WhisperPair listens for that service, extracts the Model ID (from the advertisement service-data when the device is in discoverable/pairing mode, or via a GATT read otherwise), and looks it up in the table of <b>25 devices tested by the WhisperPair researchers</b>. For each match it shows the product name and whether the research flagged it as <b>affected</b>, which <b>nonce</b> behaviour it uses, and the <b>hijack time</b> measured in the paper.<br/><br/>
This is a <b>scanner / identifier only</b>. The ESP32-S3 has BLE only (no Bluetooth Classic / BR-EDR), so the audio-capture/replay part of the original research is <b>out of scope and not implemented</b> — this tool recognises and flags targets, nothing more.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>None extra — uses the Cardputer's <b>built-in BLE radio</b>. No Cap HAT required.</p>

<hr/>

<h2>📟 On-screen Info</h2>
<ul>
  <li>Live list of discovered Fast Pair devices, sorted by signal, with de-duplication</li>
  <li>Per device: <b>name</b> (if the Model ID is known) or the raw Model ID, <b>RSSI</b>, and a status tag</li>
  <li>Status tags from the research table:
    <ul>
      <li><b>AFFECTED</b> — listed as vulnerable in the paper</li>
      <li><b>nonce</b> behaviour: <code>NO</code> / <code>SESSION</code> / <code>YES</code></li>
      <li><b>hijack time</b> — the time to take over measured in the paper (e.g. <code>6.89s</code>), or <code>-</code> when N/A</li>
    </ul>
  </li>
  <li>Unknown Model IDs are still listed (as a decimal ID) so you can research them</li>
</ul>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Keys</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Scroll the device list</td></tr>
  <tr><td><code>Enter</code></td><td>Detail view (Model ID, status, nonce, hijack time)</td></tr>
  <tr><td><code>Backspace</code></td><td>Back to main menu</td></tr>
</table>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Radio</td><td>Built-in BLE (NimBLE), passive scan</td></tr>
  <tr><td>Service UUID</td><td>0xFE2C (Google Fast Pair)</td></tr>
  <tr><td>Model ID source</td><td>Advertisement service-data (discoverable) or GATT characteristic read (<code>FE2C1233-…</code>)</td></tr>
  <tr><td>Reference</td><td>WhisperPair, KU Leuven COSIC (2025) — 25 tested devices</td></tr>
  <tr><td>Scope</td><td>Identification / flagging only (no BR-EDR audio capture)</td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for <b>authorized security testing and research</b>.<br/>
This tool only <b>reads public BLE advertisements</b> and classifies them — it does not attack, connect to, or hijack any device.<br/>
Only test devices you own or are authorized to assess.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>Does this hijack earbuds?</b></h3>
<p>
No. It identifies Fast Pair devices and flags those the research marked as affected. The actual takeover uses Bluetooth Classic (BR-EDR) audio, which the ESP32-S3 cannot do — so it is <b>not</b> implemented here.
</p>

<h3><b>Why does a device show only a number?</b></h3>
<p>
That is its raw Fast Pair Model ID — the device is not in the built-in table of 25 researched products. It is still a Fast Pair device; the ID just hasn't been mapped to a name.
</p>

<h3><b>Nothing shows up — why?</b></h3>
<p>
Fast Pair devices advertise the Model ID openly mainly when <b>discoverable</b> (lid open / pairing mode). An already-paired device in your pocket may not broadcast it. Open the case or put the device in pairing mode.
</p>
