<div align="center">
  <h1>💳 Cap NFC (ST25R3916)</h1>
  <p>
    NFC reader, writer, and emulator toolkit using the <strong>ST25R3916</strong> Cap HAT.<br/>
    Read, clone, emulate, and write MIFARE Classic, Ultralight/NTAG, and EMV contactless cards.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
ST25R3916 Cap HAT (SPI, ISO14443A)
         │
         ▼
[1] Read Tag → identify, dump sectors, parse NDEF
         │
         ▼
[2] Saved Tags → browse, view, emulate saved dumps
         │
         ▼
[3] EMV Reader → read contactless payment card info
         │
         ▼
[4] Write NDEF → write URL or text to NTAG/Ultralight
         │
         ▼
[5] Write Clone → clone full dump to Magic cards
         │
         ▼
[6] Write UID → write UID to blank cards (6 methods)
</pre>
</div>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The ST25R3916 is a <b>high-performance NFC reader/writer</b> supporting the ISO14443A protocol. It can interact with most common NFC cards: MIFARE Classic (access badges, transport cards), NTAG/Ultralight (NFC stickers, smart posters), and ISO14443-4 (contactless payment cards).<br/><br/>
The <b>Read Tag</b> module identifies the card type, dumps its memory contents, and can parse NDEF records (URLs, text). For MIFARE Classic cards, the firmware tries <b>12 default keys plus a custom dictionary</b> to read all sectors — this works on most factory-configured cards.<br/><br/>
Once read, you can <b>save</b> the dump to SD card, <b>emulate</b> the card's UID (the Cardputer pretends to be that card), or <b>clone</b> the full dump onto a writable "Magic" card. The <b>EMV Reader</b> extracts information from contactless payment cards (PAN, expiry, cardholder name) for educational analysis.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
This module requires the <b>Cap CC1101/NFC</b> HAT:
</p>
<p>
👉 <a href="https://shop.m5stack.com/products/cap-cc1101-nfc-for-cardputer?ref=7h30th3r0n3" target="_blank"><b>Cap CC1101 + NFC for Cardputer (CC1101 + ST25R3916)</b></a>
</p>
<p>
The Cap includes both the ST25R3916 NFC reader and the CC1101 sub-GHz radio on a single board. Place the card flat on the Cap HAT for best read performance.
</p>

<hr/>

<h2>📦 Modules</h2>

<h3>1) Read Tag</h3>
<p>Place a card on the reader — the firmware identifies it and dumps its contents.</p>
<ul>
  <li>Detects card type automatically by SAK byte:
    <table>
      <tr><th>SAK</th><th>Type</th></tr>
      <tr><td>0x08</td><td>MIFARE Classic 1K (16 sectors, 64 blocks)</td></tr>
      <tr><td>0x18</td><td>MIFARE Classic 4K (40 sectors)</td></tr>
      <tr><td>0x09</td><td>MIFARE Mini (5 sectors)</td></tr>
      <tr><td>0x00</td><td>Ultralight / NTAG (pages, NDEF support)</td></tr>
      <tr><td>0x20</td><td>ISO14443-4 (EMV payment cards)</td></tr>
      <tr><td>0x28</td><td>JCOP / SmartMX (identified only)</td></tr>
    </table>
  </li>
  <li><b>Ultralight/NTAG</b>: reads up to 64 pages, parses NDEF records (URL or text)</li>
  <li><b>MIFARE Classic</b>: brute-forces all sectors with 12 default keys + custom dictionary from <code>/evil/nfc/keys.txt</code>. Shows real-time progress</li>
  <li>Analysis screen: UID, ATQA, SAK, card type, NDEF content, sectors read count</li>
  <li><code>Enter</code> = save to SD &nbsp; <code>E</code> = emulate UID (120s) &nbsp; <code>Backspace</code> = rescan</li>
</ul>

<h3>2) Saved Tags</h3>
<p>Browse, inspect, and emulate previously saved card dumps.</p>
<ul>
  <li>Lists up to 20 files from <code>/evil/nfc/</code></li>
  <li>Scrollable file list (7 visible at a time)</li>
  <li>Two-page viewer:
    <ul>
      <li><b>Page 1</b>: card info (UID, ATQA, SAK, Type, EMV fields) — scrollable</li>
      <li><b>Page 2</b>: block data (<code>D</code> key) — scrollable in pages of 8 blocks</li>
    </ul>
  </li>
  <li><code>E</code> = emulate UID from saved file (120s timeout)</li>
  <li><code>Delete</code> / <code>d</code> = delete file (with confirmation dialog)</li>
</ul>

<h3>3) EMV Reader</h3>
<p>Read information from contactless payment cards (Visa, Mastercard, CB, etc.).</p>
<ul>
  <li>Polls for ISO14443-4 cards (SAK &amp; 0x20), establishes ISO-DEP transport via RATS</li>
  <li>Selects PPSE (2PAY.SYS.DDF01) to enumerate payment applications</li>
  <li>If PPSE fails, tries 9 fallback AIDs: Visa, Mastercard, CB (×4), Visa Electron, MC Debit, Maestro</li>
  <li>For each AID: SELECT → GET PROCESSING OPTIONS → READ RECORD across SFIs</li>
  <li>Extracts: <b>PAN</b> (card number), <b>expiry</b>, <b>cardholder name</b>, AID, country, currency, language, Track2, ATC, PIN tries left, auth methods, usage restrictions</li>
  <li><code>Enter</code> = save to SD &nbsp; <code>Backspace</code> = return to menu</li>
</ul>

<h3>4) Write NDEF</h3>
<p>Write a URL or text record to an NTAG/Ultralight tag — turn any blank NFC sticker into a smart tag.</p>
<ul>
  <li>Select mode: <code>1</code> = URL, <code>2</code> = Text</li>
  <li>Type content via keyboard (URL pre-filled with <code>https://</code>)</li>
  <li>Writes CC (Capability Container) at page 3, then NDEF data starting at page 4</li>
  <li>Target: NTAG/Ultralight tags only (SAK 0x00 or 0x04)</li>
</ul>

<h3>5) Write Clone</h3>
<p>Clone a full card dump onto a writable "Magic" card.</p>
<ul>
  <li>Select a saved dump from <code>/evil/nfc/</code></li>
  <li>15-second timeout for card placement</li>
  <li>Tries Magic Gen1 backdoor first (WUPC + 0x43), falls back to encrypted Crypto1 write with default key</li>
  <li>Skips sector trailers (block % 4 == 3)</li>
  <li>Progress bar with OK/Fail counts — aborts after 3 consecutive "no card" errors</li>
</ul>

<h3>6) Write UID</h3>
<p>Write just the UID (block 0) to a blank card. Supports the widest range of card types through 6 sequential methods.</p>
<ul>
  <li>Select a saved dump — the UID and block 0 are extracted</li>
  <li>Tries <b>6 methods</b> automatically until one succeeds:
    <ol>
      <li><b>Crypto1</b> — encrypted write with default key FFFFFFFFFFFF</li>
      <li><b>Gen1 magic</b> — backdoor (WUPC + 0x43)</li>
      <li><b>Gen2/CUID</b> — direct write (no auth, raw 0xA0 command)</li>
      <li><b>Unencrypted</b> — auth then unencrypted write</li>
      <li><b>Fudan/Chinese</b> — backdoor auth (0x64) with 3 known keys</li>
      <li><b>Gen4/GDM</b> — password protocol (0xCF + password + 0xCD) with 3 passwords</li>
    </ol>
  </li>
  <li>Shows success with method used, or suggests using a Gen1a/UID card if all fail</li>
</ul>

<hr/>

<h2>📁 SD Card</h2>
<pre>
/evil/nfc/
  tag_XXXXXXXX.txt      ← saved tag dumps (from Read Tag)
  emv_XXXX.txt          ← EMV card data (from EMV Reader)
  keys.txt              ← custom MIFARE key dictionary (one hex key per line)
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
PAN: XXXX XXXX XXXX XXXX
Expiry: MM/YY
Holder: NAME/SURNAME
AID: A0000000031010
Country: France (0250)
Currency: Euro (0978)
</pre>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Context</th><th>Keys</th><th>Action</th></tr>
  <tr><td>Sub-menu</td><td><code>;</code> / <code>.</code></td><td>Navigate up / down</td></tr>
  <tr><td>Sub-menu</td><td><code>Enter</code></td><td>Select</td></tr>
  <tr><td>Sub-menu</td><td><code>Backspace</code></td><td>Exit to main menu</td></tr>
  <tr><td>Read Tag</td><td><code>Enter</code></td><td>Save tag to SD</td></tr>
  <tr><td>Read Tag</td><td><code>E</code></td><td>Emulate UID (120s)</td></tr>
  <tr><td>Saved Tags</td><td><code>;</code> / <code>.</code></td><td>Navigate files</td></tr>
  <tr><td>Saved Tags</td><td><code>Enter</code></td><td>View file detail</td></tr>
  <tr><td>Saved Tags</td><td><code>E</code></td><td>Emulate UID from file</td></tr>
  <tr><td>Saved Tags</td><td><code>D</code></td><td>Show block data / delete file</td></tr>
  <tr><td>EMV Reader</td><td><code>Enter</code></td><td>Save EMV data to SD</td></tr>
  <tr><td>Write NDEF</td><td><code>1</code> / <code>2</code></td><td>URL mode / Text mode</td></tr>
  <tr><td>Write NDEF</td><td><code>Enter</code></td><td>Write to tag</td></tr>
  <tr><td>Write Clone/UID</td><td><code>;</code> / <code>.</code></td><td>Navigate files</td></tr>
  <tr><td>Write Clone/UID</td><td><code>Enter</code></td><td>Select and start write</td></tr>
  <tr><td>All modes</td><td><code>Backspace</code></td><td>Go back</td></tr>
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
  <tr><td>MIFARE Crypto1</td><td>Full software LFSR implementation</td></tr>
  <tr><td>Default keys</td><td>12 standard + custom from <code>/evil/nfc/keys.txt</code></td></tr>
  <tr><td>UID emulation</td><td>ST25R3916 target mode, 120s timeout</td></tr>
  <tr><td>EMV transport</td><td>ISO-DEP (RATS), APDU I-block chaining</td></tr>
  <tr><td>SPI bus sharing</td><td>Shared with CC1101 and SD card (different CS pins)</td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for <b>authorized security testing and research</b>.<br/>
Reading or cloning NFC cards without the owner's explicit authorization may be illegal.<br/>
EMV data extraction is for educational purposes — the extracted data alone cannot be used for transactions (CVC3/iCVV is session-specific and never exposed).<br/>
Only clone or write to cards you own.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>Can I clone any NFC card?</b></h3>
<p>
It depends on the card type. <b>MIFARE Classic</b> cards can be fully cloned if the keys are found (the firmware tries 12 default keys + your custom dictionary). You need a <b>writable "Magic" card</b> (Gen1, Gen2/CUID, Gen4/GDM) as the target — regular cards have a locked UID.
</p>

<h3><b>What is a "Magic" card?</b></h3>
<p>
Magic cards are special MIFARE Classic cards with an <b>unlocked block 0</b> — they let you write the UID and manufacturer data. They come in several generations: <b>Gen1</b> (backdoor commands), <b>Gen2/CUID</b> (direct write), <b>Gen4/GDM</b> (password-protected). The firmware tries all methods automatically.
</p>

<h3><b>Can I use extracted EMV data for payments?</b></h3>
<p>
No. The data extracted (PAN, expiry, name) is the same information printed on the card itself. The critical <b>cryptographic keys and dynamic CVV</b> needed for transactions are never exposed — they stay inside the card's secure element. This tool is for <b>educational and security awareness</b> purposes.
</p>

<h3><b>What does "Emulate UID" do exactly?</b></h3>
<p>
The Cardputer puts the ST25R3916 in <b>target mode</b> and responds to NFC readers as if it were a card with the saved UID. This works for systems that only check the UID (basic access control). It does <b>not</b> emulate the full card memory or crypto — it won't work on systems that authenticate sectors.
</p>

<h3><b>Why can't the reader dump all sectors of my card?</b></h3>
<p>
MIFARE Classic sectors are protected by <b>Crypto1 keys</b>. The firmware tries 12 common default keys (FFFFFFFFFFFF, A0A1A2A3A4A5, etc.) plus any custom keys in <code>/evil/nfc/keys.txt</code>. If the card uses custom keys, those sectors will show as failed. You can add known keys to <code>keys.txt</code> (one 12-char hex key per line).
</p>

<h3><b>What NDEF record types can I write?</b></h3>
<p>
Currently <b>URL</b> and <b>Text</b> records. The URL mode uses NDEF URI encoding with standard prefixes. Both are written to NTAG/Ultralight tags only (SAK 0x00 or 0x04).
</p>
