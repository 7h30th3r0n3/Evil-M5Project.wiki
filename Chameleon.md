<div align="center">
  <h1>🦎 Chameleon (ChameleonUltra over BLE)</h1>
  <p>
    A full <strong>companion controller</strong> for the <strong>ChameleonUltra</strong> NFC
    reader/emulator, driven from the Cardputer over <strong>Bluetooth Low Energy</strong>.<br/>
    The Cardputer becomes a BLE central, pairs with the Chameleon's 6-digit bind password, and
    speaks its native command protocol over the Nordic UART Service - so you can read device
    info, scan HF (ISO-14443A) and LF (EM410x 125&nbsp;kHz) tags, dump &amp; crack MIFARE Classic
    with the built-in key dictionary, manage all 8 emulation slots, set tag types, capture
    reader nonces for offline <code>mfkey32</code>, and shuttle dumps both ways between the
    Chameleon's flash and the Evil SD card as Flipper <code>.nfc</code> files.
  </p>
</div>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Cardputer built-in BLE radio  (Bluedroid central, WiFi off)
         │
         ▼
[Connect]   scan for "ChameleonUltra" (or NUS service UUID)
            connect + LESC/MITM pairing with 6-digit bind PIN (default 123456)
            hook NUS write (…0002) + notify (…0003) characteristics
         │
         ▼
[Device Info]   FW version · battery mV/% · chip ID · mode · active slot
         │
   ┌─────┴───────────────────────────────────────────────┐
   ▼                     ▼                 ▼               ▼
[Reader]            [Slots]           [Emulate]       [Transfer]
 HF-14A scan         list 8 slots      tag/reader      slot -&gt; Evil .nfc
 MIFARE dump-&gt;SD     select + mode     Set UID         Evil .nfc -&gt; slot
 Find keys (dict)    set tag type      Emulate EM410x
 EM410x read         save to flash     mfkey capture
 Clone -&gt; T5577
         │
         ▼
[Exit]   drop the BLE link + deinit the BT host to return ~30-40 KB heap
         so the Cap NFC sprite menus work again
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The <b>ChameleonUltra</b> is a standalone NFC device with 8 configurable slots that can each act
as a reader or emulate a tag. This firmware turns the Cardputer into a <b>BLE central</b> (built
on the Bluedroid host, not NimBLE) and drives the Chameleon with its own native command
protocol, carried over the <b>Nordic UART Service (NUS)</b>.
</p>
<p>
On <b>Connect</b>, the firmware turns WiFi off, runs an active BLE scan, and matches the first
peripheral whose advertised name starts with <code>ChameleonUltra</code> (or that advertises the
NUS service UUID <code>6e400001-b5a3-f393-e0a9-e50e24dcca9e</code>). It connects, raises the MTU
to 247, and pairs. The Chameleon firmware guards its UART with <b>LESC + MITM + bonding</b>, so
the Cardputer presents itself as a keyboard-input device (IO capability = input) and feeds the
<b>6-digit bind password</b> through <i>Passkey Entry</i>. The factory default is
<code>123456</code>; set your own with the <b>Set PIN</b> menu entry or the
<code>chameleon pin</code> serial command <b>before</b> connecting. A wrong PIN fails
authentication, drops any stale bond, and the firmware tells you to set the correct code and
reconnect.
</p>
<p>
Once linked, it hooks the NUS <b>write</b> characteristic (<code>…0002</code>) and subscribes to
the <b>notify</b> characteristic (<code>…0003</code>). Every action builds one framed command and
polls for the matching reply. Each frame is:
</p>
<pre>
0x11 | LRC1 | CMD(2, big-endian) | STATUS(2, BE) | LEN(2, BE) | LRC2 | DATA | LRC3
</pre>
<p>
where each <b>LRC</b> is a one-byte running-sum checksum (it makes the cumulative sum of the
covered range roll to zero), verified both on send and on the reassembled reply. Notifications
are streamed into a 600-byte heap buffer and parsed into complete frames; a per-command status
word (<code>0x00</code> HF&nbsp;tag&nbsp;OK, <code>0x40</code> LF&nbsp;tag&nbsp;OK,
<code>0x68</code> success, and friends) tells the UI whether the operation worked.
</p>
<p>
<b>Reader</b> actions put the Chameleon into reader mode and use <i>its</i> radio (the Cardputer
has no 125&nbsp;kHz LF radio at all - that band is only reachable through the Chameleon). HF
dumps are written to the Evil SD card as Flipper <code>.nfc</code> files. <b>Slots</b> and
<b>Emulate</b> actions configure the Chameleon's own emulation memory. On exit the firmware drops
the BLE link <i>and</i> tears down the Bluedroid host (<code>deinit(false)</code>) to return its
~30-40&nbsp;KB heap region, so the Cap NFC menus that need a 32&nbsp;KB off-screen sprite can
allocate again; <code>deinit(false)</code> keeps BLE re-initialisable, so other BLE features
still work after leaving.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<table>
  <tr><th>Side</th><th>Requirement</th></tr>
  <tr><td><b>Cardputer</b></td><td>Built-in BLE radio only - <b>no Cap HAT required</b>. WiFi is switched off while the feature is active.</td></tr>
  <tr><td><b>ChameleonUltra</b></td><td>A <b>ChameleonUltra</b> device (the NFC reader/emulator being controlled). It must be <b>awake and advertising</b> while you connect - press its button to wake it if it has gone to sleep.</td></tr>
  <tr><td><b>Blank media</b> (optional)</td><td>A blank <b>T5577</b> for LF EM410x cloning; a MIFARE Classic / NTAG target to read or dump.</td></tr>
</table>
<p><i>The Cardputer never touches the tags directly here - all RF is done by the Chameleon. The Cardputer is the keyboard, screen and SD-card brain.</i></p>

<hr/>

<h2>📦 Menu Breakdown</h2>
<p>
Open from the main menu entry <b>Chameleon</b>. The header carries a live <b>connection pill</b>:
green <code>BLE link</code> when connected, grey <code>no link</code> otherwise. The top list has
seven entries; the first toggles between <b>Connect</b> and <b>Disconnect</b> depending on link
state.
</p>

<h3>🔗 Connect / Disconnect</h3>
<p>
Scans ~10&nbsp;s for the ChameleonUltra and pairs with the bind PIN. Selecting it again while
connected disconnects. Possible outcomes:
</p>
<ul>
  <li><b>Connected + paired.</b> - link up, NUS ready</li>
  <li><b>Chameleon not found.</b> - nothing advertising (wake it, check BLE is on)</li>
  <li><b>Pairing failed.</b> - wrong bind password / bond mismatch (set the PIN and retry)</li>
  <li><b>Link dropped.</b> - connected but the service handshake failed</li>
</ul>

<h3>ℹ️ Device Info</h3>
<p>Reads and lists, for whatever the device replies to:</p>
<ul>
  <li><b>FW</b> - firmware version <code>major.minor</code></li>
  <li><b>Batt</b> - battery voltage (mV) and percentage</li>
  <li><b>Chip</b> - device chip ID (hex)</li>
  <li><b>Mode</b> - <code>reader</code> or <code>tag/emul</code></li>
  <li><b>Slot</b> - the active slot index</li>
</ul>

<h3>📡 Reader (HF/LF)</h3>
<table>
  <tr><th>Item</th><th>What it does</th></tr>
  <tr><td><b>HF-14A scan</b></td><td>Switches to reader mode, runs an ISO-14443A scan, shows <b>UID</b>, <b>ATQA</b>, <b>SAK</b>. (Display only - this screen does not persist the UID for emulation; see Gotchas.)</td></tr>
  <tr><td><b>MIFARE dump -&gt; SD</b></td><td>Scans the tag (storing UID/ATQA/SAK), auto-sizes by SAK (MIFARE 1K/Mini = 64 blocks, 4K = 256, Mini SAK&nbsp;0x09 = 20), reads every block by trying the <b>14-key dictionary</b>, and exports a Flipper <code>.nfc</code> to <code>/evil/nfc/&lt;UID&gt;.nfc</code>. Reports <code>blocks read / total</code>.</td></tr>
  <tr><td><b>Find keys (dict)</b></td><td>Native fast dictionary key check across all sectors (16 for 1K/Mini, 40 for 4K) using the Chameleon's <code>CHECK_KEYS_OF_SECTORS</code> command. Shows found A/B keys per sector and saves them to <code>/evil/nfc/keys/cham_&lt;UID&gt;_keys.txt</code>.</td></tr>
  <tr><td><b>LF EM410x read</b></td><td>Scans a 125&nbsp;kHz EM410x tag, shows the 5-byte ID, and remembers it for cloning / emulation.</td></tr>
  <tr><td><b>Clone EM410x -&gt; T5577</b></td><td>Reads an EM410x tag, shows its ID, then waits for you to place a blank <b>T5577</b> and press <code>Enter</code> to write the ID onto it.</td></tr>
</table>

<h3>🗂️ Slots</h3>
<table>
  <tr><th>Item</th><th>What it does</th></tr>
  <tr><td><b>List slots</b></td><td>Shows all 8 slots with their <b>HF</b> and <b>LF</b> tag types; the active slot is marked <code>*</code>. (Slots are labelled 1-8 on screen.)</td></tr>
  <tr><td><b>Select &amp; Mode</b></td><td>Live editor: <code>;</code>/<code>.</code> cycle the active slot 0-7 (applied immediately), <code>r</code>/<code>t</code> toggle reader / tag(emulate) mode.</td></tr>
  <tr><td><b>Set tag type</b></td><td>Set the active slot's tag type to <b>MIFARE 1K</b>, <b>MIFARE 4K</b>, <b>NTAG215</b>, or <b>EM410x</b>.</td></tr>
  <tr><td><b>Save config</b></td><td>Persist the current slot configuration to the Chameleon's flash.</td></tr>
</table>

<h3>🎭 Emulate</h3>
<table>
  <tr><th>Item</th><th>What it does</th></tr>
  <tr><td><b>Mode: tag (emulate)</b></td><td>Put the Chameleon into tag/emulation mode.</td></tr>
  <tr><td><b>Mode: reader</b></td><td>Put it back into reader mode.</td></tr>
  <tr><td><b>Set UID (last HF scan)</b></td><td>Write the captured UID/ATQA/SAK onto the active slot's anti-collision data. Needs a prior reader op that <i>stored</i> the UID (MIFARE dump or Find keys).</td></tr>
  <tr><td><b>Emulate EM410x (LF)</b></td><td>Set the active slot's LF type to EM410x, load the last-read 5-byte ID, switch to tag mode and save.</td></tr>
  <tr><td><b>mfkey capture</b></td><td>Enables the Chameleon's detection mode, reads the nonce counter, and dumps captured <code>{uid, nt, nr, ar}</code> records to <code>/evil/nfc/keys/cham_mfkey32.txt</code> for offline <code>mfkey32</code> key recovery. Emulate a slot, let a reader authenticate against it, then run this again to collect nonces.</td></tr>
</table>

<h3>🔁 Transfer</h3>
<table>
  <tr><th>Item</th><th>What it does</th></tr>
  <tr><td><b>Chameleon slot -&gt; Evil</b></td><td>Reads the active slot's anti-collision + emulator memory and saves it as a Flipper <code>.nfc</code> on the SD card.</td></tr>
  <tr><td><b>Evil .nfc -&gt; Chameleon</b></td><td>Pick a <code>.nfc</code> from <code>/evil/nfc/</code> (up to 40 listed), auto-detect the tag type from its block count (&gt;64 = 4K, &le;20 = Mini, else 1K), set the matching tag type + UID on the active slot, write the emulator blocks, and save to flash.</td></tr>
</table>

<h3>🔑 Set PIN</h3>
<p>
Type the 6-digit bind password (shows the current value; default <code>123456</code>). <code>Enter</code>
stores it once 6 digits are entered; it takes effect on the next <b>Connect</b>. This is the same
value as <code>chameleon pin</code> on the serial console.
</p>

<hr/>

<h2>🎛️ Controls (per screen)</h2>
<table>
  <tr><th>Screen</th><th>Keys</th><th>Action</th></tr>
  <tr><td rowspan="3">Any list / menu</td><td><code>;</code> / <code>.</code></td><td>Move the selection up / down (and scroll)</td></tr>
  <tr><td><code>Enter</code></td><td>Select / confirm</td></tr>
  <tr><td><code>Backspace</code></td><td>Go back (from the top menu: exit, which tears down BLE)</td></tr>
  <tr><td>Result pages</td><td><code>;</code> / <code>.</code></td><td>Scroll multi-line output</td></tr>
  <tr><td rowspan="2">Select &amp; Mode</td><td><code>;</code> / <code>.</code></td><td>Cycle active slot 0-7 (applied live)</td></tr>
  <tr><td><code>r</code> / <code>t</code></td><td>Reader / tag(emulate) mode</td></tr>
  <tr><td>Clone EM410x</td><td><code>Enter</code> / <code>Backspace</code></td><td>Write to the placed T5577 / cancel</td></tr>
  <tr><td>Set PIN</td><td><code>0</code>-<code>9</code>, <code>Enter</code></td><td>Type up to 6 digits, then set</td></tr>
</table>

<hr/>

<h2>🖥️ Serial Commands</h2>
<p>
Every action is also available on the USB serial console as <code>chameleon &lt;sub&gt;</code>.
Run <code>chameleon</code> or <code>chameleon help</code> for the list. Commands below the divider
require an active link.
</p>
<table>
  <tr><th>Command</th><th>Action</th></tr>
  <tr><td><code>chameleon pin &lt;123456&gt;</code></td><td>Set the 6-digit bind password (before connecting)</td></tr>
  <tr><td><code>chameleon scanlist [secs]</code></td><td>List ALL advertising BLE devices (diagnostic; default 8&nbsp;s)</td></tr>
  <tr><td><code>chameleon connect [secs]</code></td><td>Scan + connect, pairing with the PIN (default 8&nbsp;s)</td></tr>
  <tr><td><code>chameleon disconnect</code></td><td>Drop the link</td></tr>
  <tr><td><code>chameleon status</code></td><td>connected / not connected</td></tr>
  <tr><td><code>chameleon version</code> | <code>chipid</code> | <code>batt</code></td><td>Device info (FW / chip ID / battery)</td></tr>
  <tr><td><code>chameleon mode r|t</code></td><td>Reader / tag(emulate) mode</td></tr>
  <tr><td><code>chameleon modeget</code></td><td>Query the current mode</td></tr>
  <tr><td><code>chameleon slot &lt;0-7&gt;</code> | <code>slotget</code></td><td>Set / get the active slot</td></tr>
  <tr><td><code>chameleon scan</code></td><td>HF ISO-14443A scan (reader)</td></tr>
  <tr><td><code>chameleon dump</code></td><td>MIFARE Classic dump to serial (reader, dictionary)</td></tr>
  <tr><td><code>chameleon checkkeys</code></td><td>Native dictionary key check, saves keys to SD</td></tr>
  <tr><td><code>chameleon em410x</code></td><td>LF EM410x scan (reader)</td></tr>
  <tr><td><code>chameleon lfclone</code></td><td>Clone the last EM410x ID onto a T5577</td></tr>
  <tr><td><code>chameleon lfemu [10hex]</code></td><td>Emulate an EM410x ID (defaults to the last read)</td></tr>
  <tr><td><code>chameleon slotinfo</code></td><td>List the 8 slots' tag types</td></tr>
  <tr><td><code>chameleon settype &lt;slot&gt; &lt;mf1k|mf4k|ntag215|em410x&gt;</code></td><td>Set a slot's tag type</td></tr>
  <tr><td><code>chameleon save</code></td><td>Persist slots to flash</td></tr>
  <tr><td><code>chameleon mfkey</code></td><td>Enable detection + dump captured nonces to SD</td></tr>
  <tr><td><code>chameleon raw14 &lt;opt&gt; &lt;hex&gt;</code></td><td>Raw ISO-14443A transceive (EMV / APDU scripting)</td></tr>
  <tr><td><code>chameleon cmd &lt;hhhh&gt; [hex]</code></td><td>Send a raw protocol command (hex command ID + data)</td></tr>
</table>
<p><b>Diagnostic / heap helpers:</b> <code>chameleon heap</code> (free / largest block), <code>chameleon bleoff</code> and <code>chameleon bleoffhard</code> (teardown with <code>deinit(false)</code> / <code>deinit(true)</code>), <code>chameleon bletest</code> (isolate the deinit heap behaviour without a Chameleon present).</p>

<hr/>

<h2>📁 Output Files (Evil SD card)</h2>
<pre>
/evil/nfc/
  &lt;UID&gt;.nfc                 ← MIFARE dumps &amp; slot exports (Flipper .nfc format)
/evil/nfc/keys/
  cham_&lt;UID&gt;_keys.txt       ← per-sector A/B keys found by "Find keys (dict)"
  cham_mfkey32.txt          ← captured reader nonces for offline mfkey32
</pre>
<p>The <code>&lt;UID&gt;</code> filename is the tag UID in hex (up to the first 7 bytes).</p>

<hr/>

<h2>🧪 Usage Walkthrough</h2>
<ol>
  <li>Wake the ChameleonUltra (press its button) so it is advertising over BLE.</li>
  <li>If you set a custom bind password in the ChameleonUltra app, open <b>Set PIN</b> and enter it (default is <code>123456</code>).</li>
  <li>Select <b>Connect</b>. Wait for <b>Connected + paired.</b> and the green <code>BLE link</code> pill.</li>
  <li><b>Read a tag:</b> go to <b>Reader → MIFARE dump -&gt; SD</b>, place a MIFARE Classic tag. The firmware scans, tries the dictionary on every block, and writes <code>/evil/nfc/&lt;UID&gt;.nfc</code>.</li>
  <li><b>Recover keys:</b> <b>Reader → Find keys (dict)</b> on the same tag writes <code>/evil/nfc/keys/cham_&lt;UID&gt;_keys.txt</code> with the A/B keys per sector.</li>
  <li><b>Harvest nonces:</b> set the active slot to emulate (Slots / Emulate), then <b>Emulate → mfkey capture</b>; let a real reader authenticate, re-run it, and the <code>{uid, nt, nr, ar}</code> records land in <code>cham_mfkey32.txt</code> for offline <code>mfkey32</code> cracking of non-default keys.</li>
  <li><b>Clone LF:</b> <b>Reader → LF EM410x read</b> a 125&nbsp;kHz tag, then <b>Clone EM410x -&gt; T5577</b> with a blank T5577 on the Chameleon.</li>
  <li><b>Move a dump into a slot:</b> <b>Transfer → Evil .nfc -&gt; Chameleon</b>, pick a file; it sets the tag type + UID and loads the slot.</li>
  <li><b>Backspace</b> out of the top menu when done - BLE is torn down so Cap NFC regains its heap.</li>
</ol>

<hr/>

<h2>🔑 Key Dictionary</h2>
<p>The MIFARE dump and Find-keys actions try these 14 common keys (for both key A and key B):</p>
<pre>
FFFFFFFFFFFF  A0A1A2A3A4A5  D3F7D3F7D3F7  000000000000
A0B0C0D0E0F0  B0B1B2B3B4B5  4D3A99C351DD  1A982C7E459A
AABBCCDDEEFF  714C5C886E97  587EE5F9350F  A0478CC39091
533CB6C723F6  8FD0A4F256E9
</pre>
<p>Sectors protected by non-default keys will not be read by the dictionary - that is what <b>mfkey capture</b> + offline <code>mfkey32</code> is for.</p>

<hr/>

<h2>⚠️ Gotchas / Notes</h2>
<ul>
  <li><b>Keep the Chameleon awake</b> while connecting. If it has gone to sleep it stops advertising and shows up as <b>not found</b>; press its button first. Use <code>chameleon scanlist</code> to confirm it is visible.</li>
  <li><b>Bind password.</b> The default is <code>123456</code>. If you changed it in the ChameleonUltra app (Settings &gt; BLE pairing), set the same value in <b>Set PIN</b> / <code>chameleon pin</code> <i>before</i> Connect. A wrong PIN fails auth and drops the stale bond; just set the right code and reconnect.</li>
  <li><b>"Set UID" / emulate depend on a stored capture.</b> The plain <b>HF-14A scan</b> screen only displays the UID; it does not persist it. The UID used by <b>Set UID (last HF scan)</b> comes from a prior <b>MIFARE dump</b> or <b>Find keys</b>. The EM410x emulate/clone similarly needs a prior <b>LF EM410x read</b>.</li>
  <li><b>LF 125&nbsp;kHz is Chameleon-only.</b> The Cardputer has no LF radio, so EM410x read / clone / emulate are possible solely through the Chameleon.</li>
  <li><b>Set a tag type, then Save.</b> Tag-type and UID changes are not persisted until you run <b>Save config</b> (or the transfer actions, which save automatically).</li>
  <li><b>Exit returns the heap.</b> Leaving the menu runs a full BLE teardown (<code>deinit(false)</code>). This is deliberate - the Cap NFC sprite menus need that RAM. BLE stays re-initialisable, so other BLE features still work afterwards.</li>
</ul>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Role</td><td>BLE central (Bluedroid), controls a ChameleonUltra</td></tr>
  <tr><td>Transport</td><td>Nordic UART Service <code>6e400001-…</code> (write <code>…0002</code>, notify <code>…0003</code>)</td></tr>
  <tr><td>Framing</td><td><code>0x11 | LRC1 | CMD(2 BE) | STATUS(2 BE) | LEN(2 BE) | LRC2 | DATA | LRC3</code>, running-sum LRCs</td></tr>
  <tr><td>Pairing</td><td>LESC + MITM + bonding, IO cap = input, 6-digit bind password (default 123456), MTU 247</td></tr>
  <tr><td>Connect scan</td><td>~10&nbsp;s active scan (menu); 8&nbsp;s default on the serial console</td></tr>
  <tr><td>Slots</td><td>8 slots, independent HF + LF tag type each</td></tr>
  <tr><td>Tag types set</td><td>MIFARE 1K / 4K, NTAG215, EM410x (list view also names Mini / 2K / NTAG213 / 216)</td></tr>
  <tr><td>MIFARE sizing</td><td>By SAK: 1K/Mini(0x08) = 64 blocks, 4K(0x18) = 256, Mini(0x09) = 20</td></tr>
  <tr><td>Key dictionary</td><td>14 common MIFARE Classic keys (A &amp; B)</td></tr>
  <tr><td>Export format</td><td>Flipper <code>.nfc</code> on the Evil SD card</td></tr>
  <tr><td>Drawing</td><td>Direct-to-panel (no off-screen sprite) to spare the BLE heap</td></tr>
  <tr><td>On exit</td><td>BLE host deinit(false) to free ~30-40&nbsp;KB for Cap NFC</td></tr>
</table>

<hr/>

<h2>🔗 See Also</h2>
<p>
For NFC work with the Cardputer's own Cap HAT (no Chameleon), see <b><a href="Cap-NFC">Cap NFC</a></b> -
the Chameleon feature shares the same Flipper <code>.nfc</code> format and <code>/evil/nfc/</code>
layout, so dumps interoperate between them.
</p>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for <b>authorized security testing and research</b>, on hardware and credentials you
own or are explicitly permitted to assess. Cloning or emulating access credentials without
authorization may be illegal in your jurisdiction.
</p>
