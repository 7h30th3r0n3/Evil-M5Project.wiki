<div align="center">
  <h1>💡 LED-B-GONE</h1>
  <p>
    A BLE <strong>"TV-B-Gone" for smart LED strips</strong>. It scans for commodity Bluetooth LED
    controllers, fingerprints them into one of <strong>five families</strong>, and can turn them
    <strong>OFF</strong> in a sweep, flood them with chaos in <strong>STORM</strong>, or take fine
    control of one with <strong>Panel</strong> - all over the Cardputer's built-in radio, with a
    live target list showing family and RSSI. These controllers ship with no authentication,
    pairing or encryption (CWE-306), so a plain GATT write is all it takes.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This <b>writes commands to other people's devices</b> over the air: it powers LED strips off, strobes
them, and changes their colour / brightness with no handshake. Only run it against hardware you
<b>own or are explicitly authorized to test</b>. The module ships with two safety walls on by default:
an <b>RSSI floor</b> (<code>-70 dBm</code>, so only nearby strips are touched) and an optional
<b>scope allowlist</b> (attack only the MACs listed in a file on SD). The source header labels it
"USAGE RESPONSABLE : materiel possede ou autorise seulement". It performs <b>no jamming</b> - every
action is an application-layer GATT write to a real controller.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>None extra.</b> It uses the Cardputer's <b>built-in Bluetooth radio</b> through the firmware's
existing <b>Bluedroid</b> BLE stack (the same stack as the rest of the firmware - no NimBLE, so no
mixed BLE technologies). No HAT, no SD card needed unless you use the scope allowlist. WiFi is turned
<b>off</b> while the module runs (to free RAM for BLE) and restored to STA mode on exit.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  Cardputer (BLE central)  --(GATT write, no auth)-->  commodity LED controller
                                                             (ELK / Triones / Zengge / SP110E / Govee)

  1. Enter menu : WiFi off, BLEDevice::init, TX power max (P9)   -> 0 RAM used at boot
  2. Scan 5 s   : active scan, match name-prefix + service UUID  -> family-tagged target list
  3. Filter     : RSSI >= floor  AND  family enabled  AND  (scope off OR MAC in allowlist)
  4. Act on targets :
       o : OFF    -> sweep every attackable target, send its family power-off sequence
       s : STORM  -> round-robin, burst random colour / effect frames (~80 ms rate limit)
       ENTER : Panel -> connect ONE target, drive on/off / colour / brightness / squat
       r : rescan     g : settings (scope / RSSI floor / per-family enable)
  5. Exit : disconnect, BLEDevice::deinit (frees BLE), WiFi back to STA
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
On entry the module shuts WiFi down, brings up Bluedroid BLE at <b>maximum TX power</b>
(<code>ESP_PWR_LVL_P9</code>) for range, and runs a <b>5-second active scan</b> (interval 45, window
30). Each advertiser is passed through a <b>fingerprinter</b> that matches on <b>name prefix</b> and,
as a fallback, an <b>advertised 16-bit service UUID</b>, classifying it into one of five families (or
ignoring it). The result is a live target list showing name, family label and RSSI.
</p>
<p>
Every action is a <b>GATT write without response</b> to the write characteristic for that family
(resolved by walking <i>all</i> discovered services, which is robust against the variable service
UUIDs some controllers - e.g. Zengge - use). A single <code>BLEClient</code> is reused and
reconnected (up to 4 attempts each) across a whole sweep, so a run does not leak GATT connections.
The frame payloads are byte-exact per family; there is no encryption or pairing step because these
controllers require none.
</p>
<ul>
  <li><b>OFF (sweep)</b> - walks the target list, connects to each attackable strip, sends its
      family-specific power-off sequence, disconnects, and tallies <code>OK / KO / skip</code>.</li>
  <li><b>STORM (chaos)</b> - round-robins across the attackable targets, and for each one bursts
      ~6 frames of <b>random colour</b> (Triones also randomly fires a max-speed mode/effect frame),
      rate-limited to roughly one frame per 80 ms, until you stop it. Counts total frames sent.</li>
  <li><b>Panel (fine control)</b> - connects to one chosen target and holds the link open so you can
      toggle on/off, step the colour wheel, cycle brightness, or "squat" (keep the connection) live
      from the keyboard.</li>
</ul>
<p>
Targets are only acted on if they pass all three gates: the family is <b>enabled</b>, the RSSI is at
or above the <b>floor</b>, and (when scope is on) the MAC is in the <b>allowlist</b>.
</p>

<hr/>

<h2>📦 Supported Controllers</h2>
<table>
  <tr><th>Family</th><th>Detected by (name prefix / adv. service UUID)</th><th>Write characteristic</th></tr>
  <tr><td><b>ELK</b></td><td><code>ELK-BLE</code>, <code>MELK-</code>, <code>LEDBLE</code>, <code>XROCKER</code>, <code>ELK-BLEDDM</code>, or service <code>0xFFF0</code></td><td><code>0xFFF3</code> (ELK/MELK), <code>0xFFE1</code> (LEDBLE/XROCKER)</td></tr>
  <tr><td><b>Triones</b></td><td><code>Triones</code>, <code>Dream</code>, <code>BRGlight</code>, <code>QHM-</code>, or service <code>0xFFD5</code></td><td><code>0xFFD9</code></td></tr>
  <tr><td><b>Zengge</b></td><td><code>LEDnetWF</code>, <code>IOTBT</code>, <code>SURPLIFE</code></td><td><code>0xFF01</code></td></tr>
  <tr><td><b>SP110E</b></td><td><code>SP110E</code>, <code>SP107E</code>, <code>SP105E</code>, or service <code>0xFFE0</code></td><td><code>0xFFE1</code> (+ <code>0xFFE2</code> init)</td></tr>
  <tr><td><b>Govee</b></td><td><code>ihoment_H6</code>, <code>Govee_H6</code>, <code>GBK_H6</code></td><td><code>00010203-0405-0607-0809-0a0b0c0d2b11</code></td></tr>
</table>
<p>
All five families are <b>enabled by default</b>; any can be toggled off in Settings. Frame formats
(byte-exact):
</p>
<table>
  <tr><th>Family</th><th>Colour frame</th><th>Power-off sequence</th></tr>
  <tr><td>ELK</td><td><code>7E 00 05 03 R G B 00 EF</code></td><td><code>7E 00 04 00 00 00 FF 00 EF</code>, <code>7E 07 04 … 02 01 EF</code>, <code>7E 04 04 … FF 00 EF</code> (+ an <code>XROCKER</code> variant <code>7B FF 04 …</code>)</td></tr>
  <tr><td>Triones</td><td><code>56 R G B 00 F0 AA</code></td><td><code>CC 24 33</code></td></tr>
  <tr><td>Zengge</td><td><code>00 05 80 00 00 05 E2 0B R G B</code></td><td>envelope <code>00 04 80 00 00 04 71 24 0F A4</code> then raw <code>71 24 0F A4</code></td></tr>
  <tr><td>SP110E</td><td><code>R G B 1E</code></td><td>init <code>01 00</code> (FFE2), <code>01 B7 E3 D5</code>, then <code>B0 4F C2 AB</code> / <code>00 00 00 AB</code> (FFE1)</td></tr>
  <tr><td>Govee</td><td>20-byte <code>33 05 02 R G B … [19]=XOR</code></td><td>power <code>33 01 00 … XOR</code> then brightness-0 <code>33 04 14 … XOR</code></td></tr>
</table>
<p>
Govee frames are always 20 bytes with the last byte an <b>XOR checksum</b> of the preceding 19.
Brightness is a dedicated frame for ELK (<code>7E 00 01 v …</code>), SP110E (<code>v ED 29 2A</code>)
and Govee (<code>33 04 v …</code>); Triones and Zengge fall back to writing an equal-RGB grey as a
pseudo-brightness.
</p>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p>The target list (shown after the scan) is driven entirely from the keyboard:</p>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Move selection up / down the target list</td></tr>
  <tr><td><code>ENTER</code></td><td>Open <b>Panel</b> for the selected target</td></tr>
  <tr><td><code>o</code></td><td>Run the <b>OFF</b> sweep across all attackable targets</td></tr>
  <tr><td><code>s</code></td><td>Run <b>STORM</b> (chaos burst) across all attackable targets</td></tr>
  <tr><td><code>r</code></td><td>Re-scan for LED controllers</td></tr>
  <tr><td><code>g</code></td><td>Open <b>Settings</b> (scope / RSSI floor / per-family enable)</td></tr>
  <tr><td><code>BACKSPACE</code> (DEL) / <code>`</code></td><td>Exit the module (tears BLE down, restores WiFi)</td></tr>
</table>
<p>Inside <b>Panel</b> (one connected target):</p>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>SPACE</code></td><td>Toggle ON (white) / OFF</td></tr>
  <tr><td><code>.</code></td><td>Step the colour wheel (hue +16, HSV approx)</td></tr>
  <tr><td><code>;</code></td><td>Cycle brightness (+0x20, wraps)</td></tr>
  <tr><td><code>k</code></td><td>"Squat" - hold the connection open (deny the owner's app)</td></tr>
  <tr><td><code>BACKSPACE</code> (DEL)</td><td>Disconnect and return to the target list</td></tr>
</table>
<p>In <b>Settings</b>: <code>;</code>/<code>.</code> move, <code>ENTER</code> edits the row (toggle
scope, step the RSSI floor, or enable/disable a family), <code>BACKSPACE</code> returns.</p>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li>From the main menu open <b>LED-B-Gone</b>. WiFi drops, BLE comes up at max power, and a 5 s scan
      runs automatically.</li>
  <li>Read the target list: each row is <code>name family RSSI</code>. A <code>[SCOPE]</code> tag in
      the header means the allowlist is active.</li>
  <li>(Optional) press <code>g</code> for <b>Settings</b> to tighten the RSSI floor, turn the scope
      allowlist on, or disable families you do not want to touch.</li>
  <li>Press <code>o</code> for a clean <b>OFF</b> sweep (watch the <code>OK / KO / skip</code> tally),
      or <code>s</code> for <b>STORM</b> (watch the frame counter climb).</li>
  <li>For surgical control, select a target and press <code>ENTER</code> for <b>Panel</b>:
      <code>SPACE</code> on/off, <code>.</code> colour, <code>;</code> brightness, <code>k</code> to
      squat the link. <code>DEL</code> drops back.</li>
  <li><code>r</code> to rescan as strips move in and out of range; <code>DEL</code> from the list to
      exit cleanly (BLE is deinited, WiFi returns to STA).</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>BLE stack</td><td>Bluedroid (<code>BLEDevice</code>), not NimBLE - same stack as the rest of the firmware</td></tr>
  <tr><td>Role</td><td>BLE central; GATT <b>write without response</b> to the per-family characteristic</td></tr>
  <tr><td>RAM at boot</td><td><b>Zero</b> - <code>BLEDevice::init</code> only on menu entry, <code>deinit(true)</code> on exit</td></tr>
  <tr><td>TX power</td><td><code>ESP_PWR_LVL_P9</code> (maximum, for range)</td></tr>
  <tr><td>Scan</td><td>Active, interval 45 / window 30, 5 s duration</td></tr>
  <tr><td>Fingerprint</td><td>Name prefix, with advertised 16-bit service UUID fallback (ELK 0xFFF0, Triones 0xFFD5, SP110E 0xFFE0)</td></tr>
  <tr><td>Connection</td><td>One reused <code>BLEClient</code>, up to 4 connect attempts per target (no GATT leak over a sweep)</td></tr>
  <tr><td>Char lookup</td><td>Walks all discovered services/characteristics by UUID (handles variable service UUIDs)</td></tr>
  <tr><td>STORM rate</td><td>~6 frames per connection, ~80 ms per frame, round-robin over attackable targets</td></tr>
  <tr><td>Safety gates</td><td>RSSI floor (default <code>-70 dBm</code>), per-family enable, optional MAC allowlist</td></tr>
  <tr><td>Scope file</td><td><code>/ledbgone_scope.txt</code> on SD, one MAC per line (substring match, case-insensitive)</td></tr>
  <tr><td>Serial log</td><td>Prefixed <code>[LEDBG]</code> (scan results, connects, frames, settings changes)</td></tr>
  <tr><td>Vuln class</td><td>CWE-306 - missing authentication / pairing / encryption on the controllers</td></tr>
  <tr><td>Scope</td><td>Owned or authorized hardware only</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>WiFi is off while it runs.</b> The module disables WiFi to free RAM for BLE and restores STA
      mode on exit, so it cannot run alongside the network features.</li>
  <li><b>SP110E needs an init handshake.</b> Before any command it must receive an init write on
      <code>0xFFE2</code> (<code>01 00</code>) and <code>0xFFE1</code> (<code>01 B7 E3 D5</code>);
      OFF, STORM and Panel all do this first, otherwise commands are ignored.</li>
  <li><b>Govee frames carry a checksum.</b> Every Govee write is 20 bytes with byte 19 an XOR of the
      first 19 - a wrong checksum is silently dropped by the controller.</li>
  <li><b>Zengge OFF is best-effort.</b> Firmwares diverge, so it sends both an enveloped and a raw
      power-off payload and hopes one lands; a given strip may ignore it.</li>
  <li><b>Scope ON with no list = nothing happens.</b> If the allowlist is enabled but
      <code>/ledbgone_scope.txt</code> is missing or empty, every target is skipped (fail-closed).</li>
  <li><b>The RSSI floor really filters.</b> Strips weaker than the floor (default <code>-70 dBm</code>)
      are skipped in sweeps and excluded from STORM; loosen it in Settings (it cycles up to
      <code>-40</code>, then wraps to <code>-100</code>) if a legitimate target is being missed.</li>
  <li><b>"Squat" denies the owner.</b> In Panel, <code>k</code> holds the GATT link open; while the
      Cardputer is connected the strip's own app typically cannot reconnect.</li>
  <li><b>No status/read-back.</b> All commands are write-without-response and fire-and-forget; the
      module reports what it <i>sent</i>, not what the strip actually did.</li>
</ul>
