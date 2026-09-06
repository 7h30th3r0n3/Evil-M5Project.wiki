<div align="center">
  <h1>💳 Cap NFC (ST25R3916)</h1>
  <p>
    NFC reader/writer/emulator toolkit using the <strong>ST25R3916</strong> Cap HAT.<br/>
    Read, clone, emulate, and write MIFARE Classic, Ultralight/NTAG, and EMV contactless cards.
  </p>
</div>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
ST25R3916 Cap HAT (SPI, ISO14443A)
         │
         ▼
[1] Read Tag → UID, ATQA, SAK, type detection, sector dump
         │
         ▼
[2] Saved Tags → browse, view, emulate, delete saved dumps
         │
         ▼
[3] EMV Reader → contactless payment card data extraction
         │
         ▼
[4] Write NDEF → write URL or text records to NTAG/Ultralight
         │
         ▼
[5] Write Clone → clone full dump to Magic/Chinese cards
         │
         ▼
[6] Write UID → write UID to blank cards (6 methods)
</pre>

<hr/>

<h2>📦 Modules</h2>

<h3>1) Read Tag</h3>
<ul>
  <li>Polls for ISO14443A cards and detects type by SAK byte:
    <ul>
      <li>SAK 0x08 → MIFARE Classic 1K</li>
      <li>SAK 0x18 → MIFARE Classic 4K</li>
      <li>SAK 0x09 → MIFARE Mini</li>
      <li>SAK 0x00 → Ultralight/NTAG</li>
      <li>SAK 0x20 → ISO14443-4</li>
      <li>SAK 0x28 → JCOP/SmartMX</li>
    </ul>
  </li>
  <li><strong>Ultralight/NTAG</strong> (SAK 0x00): reads up to 64 pages, parses NDEF (URL or Text records).</li>
  <li><strong>MIFARE Classic</strong>: reads all sectors with key brute-force (12 default keys + custom dictionary from <code>/evil/nfc/keys.txt</code>). Shows real-time progress on screen.</li>
  <li>Analysis screen: UID, ATQA, SAK, card type, NDEF content (if present), sectors read count (Classic).</li>
  <li><code>Enter</code> = save tag to SD. <code>E</code> = emulate UID (120s timeout). <code>Backspace</code> = rescan.</li>
</ul>

<h3>2) Saved Tags</h3>
<ul>
  <li>Lists up to 20 files from <code>/evil/nfc/</code> directory.</li>
  <li>Scrollable file list (7 visible at a time).</li>
  <li>File viewer has two pages:
    <ul>
      <li>Page 1: card info lines (UID, ATQA, SAK, Type, EMV fields) — scrollable.</li>
      <li>Page 2: block data (<code>D</code> key) — scrollable in pages of 8 blocks.</li>
    </ul>
  </li>
  <li><code>E</code> = emulate UID from saved file (ATQA=0x0004, SAK=0x08, 120s timeout).</li>
  <li><code>Delete</code>/<code>d</code> = delete file (with confirmation dialog).</li>
</ul>

<h3>3) EMV Reader</h3>
<ul>
  <li>Polls for ISO14443-4 cards (SAK &amp; 0x20).</li>
  <li>Sends RATS (E0 80) to establish ISO-DEP transport.</li>
  <li>Selects PPSE (2PAY.SYS.DDF01) to enumerate AIDs.</li>
  <li>If PPSE fails, tries fallback AIDs: Visa, Mastercard, CB (×4), Visa Electron, MC Debit, Maestro.</li>
  <li>For each AID: SELECT → GET PROCESSING OPTIONS → READ RECORD across SFIs.</li>
  <li>Extracts: PAN, expiry, effective date, cardholder name, AID, country, currency, language, Track2, ATC, PIN tries left, auth methods, usage restrictions.</li>
  <li><code>Enter</code> = save to SD. <code>Backspace</code> = return to menu.</li>
</ul>

<h3>4) Write NDEF</h3>
<ul>
  <li>Sub-selection: <code>1</code> = URL, <code>2</code> = Text.</li>
  <li>Text input via keyboard (all printable ASCII, with cursor and backspace).</li>
  <li>URL pre-filled with <code>https://</code>.</li>
  <li>Encodes NDEF record, wraps in TLV.</li>
  <li>Writes CC (page 3) then NDEF data starting at page 4.</li>
  <li>Target tags: NTAG/Ultralight only (SAK 0x00 or 0x04).</li>
</ul>

<h3>5) Write Clone</h3>
<ul>
  <li>Lists saved files from <code>/evil/nfc/</code> (<code>.nfc</code> or <code>.txt</code>).</li>
  <li>Parses block data from selected file.</li>
  <li>15-second timeout for card placement.</li>
  <li>Write methods tried in order:
    <ol>
      <li>Magic Gen1 backdoor (WUPC + 0x43 commands).</li>
      <li>Encrypted Crypto1 write with default key (FFFFFFFFFFFF), 5 retries per block.</li>
    </ol>
  </li>
  <li>Skips sector trailers (block % 4 == 3).</li>
  <li>Shows real-time progress bar with OK/Fail counts.</li>
  <li>Aborts if 3 consecutive "no card" errors.</li>
</ul>

<h3>6) Write UID</h3>
<ul>
  <li>Lists saved <code>.txt</code> files from <code>/evil/nfc/</code>.</li>
  <li>Parses UID and block 0 from selected file.</li>
  <li>Builds block 0 with UID + BCC + SAK + ATQA (or uses original block 0 from dump if available).</li>
  <li>Tries <strong>6 methods</strong> in sequence:
    <ol>
      <li>Encrypted Crypto1 write with default key FFFFFFFFFFFF.</li>
      <li>Gen1 magic backdoor (WUPC + 0x43).</li>
      <li>Gen2/CUID direct write (no auth, raw 0xA0 command).</li>
      <li>Auth then unencrypted write.</li>
      <li>Backdoor auth keys (0x64 auth byte) — 3 Fudan/Chinese clone keys.</li>
      <li>Gen4/GDM (0xCF + password + 0xCD) — 3 passwords tried.</li>
    </ol>
  </li>
  <li>Shows success with method used, or failure with suggestion to use Gen1a/UID card.</li>
</ul>

<hr/>

<h2>📁 SD Card</h2>
<pre>
/evil/nfc/
  tag_XXXXXXXX.txt      ← saved tag dumps (Read Tag)
  emv_XXXX.txt          ← EMV card data (EMV Reader)
  keys.txt              ← custom MIFARE key dictionary (one 12-char hex key per line)
  *.nfc / *.txt         ← dumps used by Write Clone / Write UID
</pre>

<h3>Saved tag format</h3>
<pre>
UID: XX XX XX XX
ATQA: XXXX
SAK: XX
Type: MIFARE Classic 1K
Block 0: XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX
Block 1: ...
</pre>

<h3>EMV save format</h3>
<pre>
Type: EMV
UID: XX XX XX XX
ATQA: XXXX
SAK: XX
App: Visa Credit
CardType: Visa
PAN: XXXX XXXX XXXX XXXX
Expiry: MM/YY
Holder: NAME/SURNAME
AID: A0000000031010
Country: France (0250)
Currency: Euro (0978)
Language: fr
Track2: ...
ATC: 123
PINtries: 3
Auth: PIN+Signature
Usage: Domestic+International
</pre>

<hr/>

<h2>⌨️ Controls</h2>

<h3>Sub-menu</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code></td><td>Move up (wrapping)</td></tr>
  <tr><td><code>.</code></td><td>Move down (wrapping)</td></tr>
  <tr><td><code>Enter</code></td><td>Select</td></tr>
  <tr><td><code>Backspace</code></td><td>Exit to main menu</td></tr>
</table>

<h3>Read Tag</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>Enter</code></td><td>Save tag to SD</td></tr>
  <tr><td><code>E</code></td><td>Emulate UID (120s timeout)</td></tr>
  <tr><td><code>Backspace</code></td><td>Rescan / return to menu</td></tr>
</table>

<h3>Saved Tags</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>Tab</code></td><td>Move up</td></tr>
  <tr><td><code>.</code> / <code>,</code></td><td>Move down</td></tr>
  <tr><td><code>Enter</code></td><td>View file detail</td></tr>
  <tr><td><code>D</code> / <code>Delete</code></td><td>Delete file (with confirmation)</td></tr>
  <tr><td><code>E</code></td><td>Emulate UID from file</td></tr>
  <tr><td><code>D</code> (detail view)</td><td>Show block data</td></tr>
  <tr><td><code>Backspace</code></td><td>Back to list / sub-menu</td></tr>
</table>

<h3>EMV Reader</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>Enter</code></td><td>Save EMV data to SD</td></tr>
  <tr><td><code>Backspace</code></td><td>Return to menu</td></tr>
</table>

<h3>Write NDEF</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>1</code></td><td>URL mode</td></tr>
  <tr><td><code>2</code></td><td>Text mode</td></tr>
  <tr><td>Printable keys</td><td>Type characters</td></tr>
  <tr><td><code>Enter</code></td><td>Write to tag</td></tr>
  <tr><td><code>Backspace</code></td><td>Delete char / cancel</td></tr>
</table>

<h3>Write Clone / Write UID</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Navigate files</td></tr>
  <tr><td><code>Enter</code></td><td>Select file and start write</td></tr>
  <tr><td><code>Backspace</code></td><td>Cancel</td></tr>
</table>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>NFC chip</td><td>ST25R3916 (Cap HAT)</td></tr>
  <tr><td>Interface</td><td>SPI Mode 1, 5 MHz</td></tr>
  <tr><td>CS pin</td><td>GPIO 6</td></tr>
  <tr><td>IRQ pin</td><td>GPIO 4</td></tr>
  <tr><td>Protocol</td><td>ISO14443A (NFC-A): WUPA, anticollision, SELECT (cascade 1–3)</td></tr>
  <tr><td>MIFARE Crypto1</td><td>Full software implementation (LFSR)</td></tr>
  <tr><td>Default keys</td><td>12 standard keys + custom from <code>/evil/nfc/keys.txt</code></td></tr>
  <tr><td>UID emulation</td><td>ST25R3916 target mode, 120s default timeout</td></tr>
  <tr><td>EMV transport</td><td>ISO-DEP (RATS), APDU I-block chaining</td></tr>
  <tr><td>NDEF support</td><td>URL and Text records, TLV wrapping, CC page config</td></tr>
  <tr><td>SPI bus sharing</td><td>Shared with CC1101 and SD card (different CS pins, mode switch)</td></tr>
  <tr><td>Antenna tuning</td><td>Registers 0x26/0x27 = 0x82</td></tr>
  <tr><td>TX driver</td><td>0xD0</td></tr>
</table>

<h3>Supported card types</h3>
<table>
  <tr><th>SAK</th><th>Type</th><th>Operations</th></tr>
  <tr><td>0x08</td><td>MIFARE Classic 1K</td><td>Read, save, clone, UID write, emulate</td></tr>
  <tr><td>0x18</td><td>MIFARE Classic 4K</td><td>Read, save, clone, UID write, emulate</td></tr>
  <tr><td>0x09</td><td>MIFARE Mini</td><td>Read, save, clone, UID write, emulate</td></tr>
  <tr><td>0x00</td><td>Ultralight/NTAG</td><td>Read, save, NDEF write, emulate</td></tr>
  <tr><td>0x20</td><td>ISO14443-4</td><td>EMV read, save</td></tr>
  <tr><td>0x28</td><td>JCOP/SmartMX</td><td>Identified (type display only)</td></tr>
</table>

<h3>Write Clone card support</h3>
<ul>
  <li>Magic Gen1/Gen1a (backdoor WUPC + 0x43)</li>
  <li>Standard MIFARE Classic (encrypted Crypto1 with default key)</li>
</ul>

<h3>Write UID card support (6 methods)</h3>
<ul>
  <li>Standard Crypto1 (default key FFFFFFFFFFFF)</li>
  <li>Gen1 magic backdoor</li>
  <li>Gen2/CUID direct write</li>
  <li>Unencrypted write after auth</li>
  <li>Fudan/Chinese clone backdoor auth (0x64)</li>
  <li>Gen4/GDM password protocol</li>
</ul>

<h3>EMV fallback AIDs</h3>
<ul>
  <li>Visa, Visa Electron</li>
  <li>Mastercard, MC Debit, Maestro</li>
  <li>CB (Carte Bancaire) — 4 variants</li>
</ul>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for authorized security testing and research.<br/>
Reading or cloning NFC cards without the owner's explicit authorization may be illegal.<br/>
EMV data extraction is for educational purposes — the extracted data alone cannot be used for transactions (CVC3/iCVV is session-specific).<br/>
Only clone or write to cards you own.
</p>
