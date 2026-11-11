<div align="center">
  <h1>🦎 Chameleon (ChameleonUltra BLE)</h1>
  <p>
    A companion controller for the <strong>ChameleonUltra</strong> NFC emulator.<br/>
    The Cardputer connects to the Chameleon over <strong>BLE</strong> and drives it:
    read device info, scan HF/LF tags, dump MIFARE Classic, manage the 8 emulation
    slots, set tag types, and move dumps both ways between the Chameleon and the
    Evil SD card.
  </p>
</div>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Built-in BLE radio (Bluedroid central)
         │
         ▼
[Connect]  scan for "ChameleonUltra" (Nordic UART Service) + pair with bind PIN
         │
         ▼
[Device Info]  FW version, battery, chip ID, mode, active slot
         │
         ▼
[Reader]  HF-14A scan, MIFARE dump, find keys, EM410x read/clone
         │
         ▼
[Slots]  list slots, select slot + mode, set tag type, save to flash
         │
         ▼
[Emulate]  set UID, emulate EM410x, mfkey nonce capture
         │
         ▼
[Transfer]  Chameleon slot &lt;-&gt; Evil SD (Flipper .nfc)
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The ChameleonUltra is a standalone NFC reader/emulator with 8 slots. This firmware
acts as a <b>BLE central</b> (Bluedroid) and speaks the native ChameleonUltra command
protocol over the <b>Nordic UART Service</b> (NUS). It scans for a peripheral
advertising the name <code>ChameleonUltra</code> (or the NUS service), connects, and
hooks the write + notify characteristics.<br/><br/>
The Chameleon firmware guards its link with <b>LESC + MITM + bonding</b>, so the
Cardputer pairs using the 6-digit <b>bind password</b> (passkey entry). The default
is <code>123456</code>; change it with the <b>Set PIN</b> menu entry or the
<code>chameleon pin</code> serial command before connecting.<br/><br/>
Once linked, every menu action sends a framed command and waits for the response.
The <b>Reader</b> actions put the Chameleon into reader mode and use its radio to
scan and dump tags; dumps are saved to the Evil SD card as Flipper <code>.nfc</code>
files. The <b>Slots</b> and <b>Emulate</b> actions configure the Chameleon's own
emulation slots. On exit the firmware drops the BLE link and tears down the BLE host
to return its heap, so the Cap NFC menus that need a large sprite work again
afterwards.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
A <b>ChameleonUltra</b> device (the NFC emulator being controlled). No Cap HAT is
required on the Cardputer side - this feature uses the built-in BLE radio only.
Keep the Chameleon awake while connecting (BLE advertising on).
</p>

<hr/>

<h2>📦 Menu</h2>

<h3>Connect / Disconnect</h3>
<p>Scans for the ChameleonUltra and pairs over BLE using the bind PIN. The header shows a connection pill (green <code>BLE link</code> when connected). Selecting it again while connected disconnects.</p>
<ul>
  <li>Reports <b>Chameleon not found</b>, <b>Pairing failed</b> (wrong PIN / bond), or <b>Link dropped</b> on failure</li>
</ul>

<h3>Device Info</h3>
<p>Reads and shows (when the device replies):</p>
<ul>
  <li><b>FW</b> - firmware version (major.minor)</li>
  <li><b>Batt</b> - battery voltage (mV) and percent</li>
  <li><b>Chip</b> - device chip ID</li>
  <li><b>Mode</b> - reader or tag/emul</li>
  <li><b>Slot</b> - active slot</li>
</ul>

<h3>Reader (HF/LF)</h3>
<ul>
  <li><b>HF-14A scan</b> - ISO14443A scan: UID, ATQA, SAK</li>
  <li><b>MIFARE dump -&gt; SD</b> - reads the tag with the key dictionary, exports a Flipper <code>.nfc</code> to <code>/evil/nfc/</code>, reports blocks read</li>
  <li><b>Find keys (dict)</b> - native dictionary key check across sectors (16 or 40), saves found A/B keys to <code>/evil/nfc/keys/cham_&lt;UID&gt;_keys.txt</code></li>
  <li><b>LF EM410x read</b> - scans a 125 kHz EM410x tag, shows the 5-byte ID</li>
  <li><b>Clone EM410x -&gt; T5577</b> - writes the last-read EM410x ID onto a blank T5577</li>
</ul>

<h3>Slots</h3>
<ul>
  <li><b>List slots</b> - shows all 8 slots with their HF and LF tag types (the active slot is marked <code>*</code>)</li>
  <li><b>Select &amp; Mode</b> - pick the active slot (0-7) and toggle reader / tag(emulate) mode (<code>r</code> / <code>t</code>)</li>
  <li><b>Set tag type</b> - set the active slot to MIFARE 1K, MIFARE 4K, NTAG215, or EM410x</li>
  <li><b>Save config</b> - persist the slot configuration to the Chameleon's flash</li>
</ul>

<h3>Emulate</h3>
<ul>
  <li><b>Mode: tag (emulate)</b> / <b>Mode: reader</b> - switch the Chameleon's device mode</li>
  <li><b>Set UID (last HF scan)</b> - write the UID/ATQA/SAK from the last HF scan onto the active slot's anti-collision data</li>
  <li><b>Emulate EM410x (LF)</b> - emulate the last-read EM410x ID</li>
  <li><b>mfkey capture</b> - enables the Chameleon's detection mode, reads the nonce counter, and dumps captured <code>{uid, nt, nr, ar}</code> nonces to <code>/evil/nfc/keys/cham_mfkey32.txt</code> for offline mfkey32 key recovery</li>
</ul>

<h3>Transfer</h3>
<ul>
  <li><b>Chameleon slot -&gt; Evil</b> - reads the active slot's emulator memory and saves it as a Flipper <code>.nfc</code> on the SD card</li>
  <li><b>Evil .nfc -&gt; Chameleon</b> - pick a <code>.nfc</code> from <code>/evil/nfc/</code>, set the matching tag type + UID, write it into the active slot, and save to flash</li>
</ul>

<h3>Set PIN</h3>
<p>Type the 6-digit bind password (default <code>123456</code>). It is applied on the next Connect.</p>

<hr/>

<h2>🎛️ Controls</h2>
<ul>
  <li><code>;</code> / <code>.</code> - navigate menus and scroll result pages</li>
  <li><code>Enter</code> - select / confirm</li>
  <li><code>Backspace</code> - go back / exit (exiting the top menu tears down BLE)</li>
  <li><code>r</code> / <code>t</code> - in Select &amp; Mode: reader / tag(emulate) mode</li>
  <li><code>0</code>-<code>9</code> - in Set PIN: type digits (<code>Enter</code> to set)</li>
  <li><code>Enter</code> - in Clone EM410x: confirm the write once a blank T5577 is placed</li>
</ul>

<hr/>

<h2>🖥️ Serial Commands</h2>
<p>All actions are also available over the serial console as <code>chameleon &lt;sub&gt;</code>. Run <code>chameleon</code> or <code>chameleon help</code> for the list.</p>
<ul>
  <li><code>chameleon pin &lt;123456&gt;</code> - set the bind password before connecting</li>
  <li><code>chameleon scanlist [secs]</code> - list all advertising BLE devices (diagnostic)</li>
  <li><code>chameleon connect [secs]</code> - scan + connect (pairs with the PIN)</li>
  <li><code>chameleon disconnect</code></li>
  <li><code>chameleon status</code> - connected / not connected</li>
  <li><code>chameleon version | chipid | batt</code> - device info</li>
  <li><code>chameleon mode r|t</code> - reader / tag(emulate) mode</li>
  <li><code>chameleon modeget</code></li>
  <li><code>chameleon slot &lt;0-7&gt; | slotget</code> - set / get active slot</li>
  <li><code>chameleon scan</code> - HF ISO14443A scan (reader)</li>
  <li><code>chameleon dump</code> - MIFARE Classic dump to serial (reader)</li>
  <li><code>chameleon checkkeys</code> - native dictionary key check, saves to SD</li>
  <li><code>chameleon em410x</code> - LF EM410x scan (reader)</li>
  <li><code>chameleon lfclone</code> - clone last EM410x ID onto a T5577</li>
  <li><code>chameleon lfemu [10hex]</code> - emulate an EM410x ID (defaults to last read)</li>
  <li><code>chameleon slotinfo</code> - list slot tag types</li>
  <li><code>chameleon settype &lt;slot&gt; &lt;mf1k|mf4k|ntag215|em410x&gt;</code> - set a slot's tag type</li>
  <li><code>chameleon save</code> - persist slots to flash</li>
  <li><code>chameleon mfkey</code> - enable detection + dump captured nonces</li>
  <li><code>chameleon raw14 &lt;opt&gt; &lt;hex&gt;</code> - raw 14A transceive (EMV/APDU)</li>
  <li><code>chameleon cmd &lt;hhhh&gt; [hex]</code> - send a raw protocol command (hex command ID + data)</li>
</ul>
<p>Diagnostic / heap helpers: <code>chameleon heap</code>, <code>chameleon bleoff</code>, <code>chameleon bleoffhard</code>, <code>chameleon bletest</code>.</p>

<hr/>

<h2>📁 SD Card</h2>
<pre>
/evil/nfc/
  &lt;UID&gt;.nfc                       ← MIFARE dumps / slot exports (Flipper format)
/evil/nfc/keys/
  cham_&lt;UID&gt;_keys.txt             ← found A/B keys (Find keys)
  cham_mfkey32.txt                ← captured reader nonces (mfkey capture)
</pre>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Role</td><td>BLE central (Bluedroid), controls the ChameleonUltra</td></tr>
  <tr><td>Transport</td><td>Nordic UART Service <code>6e400001-...</code> (write <code>...0002</code>, notify <code>...0003</code>)</td></tr>
  <tr><td>Protocol</td><td>ChameleonUltra command frames (SOF 0x11, LRC-checked, CMD/STATUS/LEN big-endian)</td></tr>
  <tr><td>Pairing</td><td>LESC + MITM + bonding, 6-digit bind password (default 123456)</td></tr>
  <tr><td>Slots</td><td>8 slots, HF + LF tag types per slot</td></tr>
  <tr><td>Tag types set</td><td>MIFARE 1K / 4K, NTAG215, EM410x</td></tr>
  <tr><td>Export format</td><td>Flipper <code>.nfc</code> on the Evil SD card</td></tr>
  <tr><td>On exit</td><td>BLE host torn down to free heap for Cap NFC</td></tr>
</table>
