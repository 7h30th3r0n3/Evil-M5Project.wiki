<div align="center">
  <h1>🔑 Aircrack</h1>
  <p>
    An <strong>on-device WPA2 handshake cracker</strong>. It reads captured <code>.pcap</code> handshakes and a
    wordlist off the SD card and brute-forces the passphrase directly on the Cardputer - dual-core, with a
    hand-rolled IRAM SHA1, reaching roughly <strong>13 passwords/second</strong> on the ESP32-S3.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This recovers Wi-Fi passphrases from captured <b>4-way handshakes</b>. Only run it against handshakes from
networks you <b>own or are explicitly authorized to assess</b>. Cracking a passphrase you are not authorized
to recover is illegal in most jurisdictions.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>None extra</b> - it runs entirely on the Cardputer's <b>built-in</b> CPU and SD card. There is no radio
work here: Aircrack is the <b>offline</b> step. It needs a <b>captured handshake already on the SD card</b>
(a <code>.pcap</code> under <code>/evil/handshakes</code>) and a wordlist (<code>.txt</code> under
<code>/evil</code>). Capture the handshake first with the sniffing / deauth modules.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  SD card
   /evil/handshakes/*.pcap   (captured 4-way handshakes, multi-AP OK)
   /evil/*.txt               (wordlists)
          |
          v
  1. SELECT   one PCAP  (or [ALL] to test every PCAP) + a wordlist
          |
          v
  2. PARSE    the PCAP for every AP that has a paired handshake + a known SSID
          |
          v
  3. CRACK    for each candidate (8-63 chars):
                 PBKDF2-HMAC-SHA1 (4096 iters, SSID = salt) -> PMK
                 PRF-512 -> PTK, then verify the EAPOL MIC
              dual-core producer/consumer, CPU boosted to 240 MHz
          |
          v
  4. SAVE     on a hit, append "SSID:password" to /evil/cracked.txt
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Aircrack does not capture anything itself - it is the <b>offline cracker</b>. It reads <code>.pcap</code>
handshake captures from <code>/evil/handshakes</code> (the ones produced by the project's handshake / sniffing
modules) and wordlists (<code>.txt</code>) from <code>/evil</code>. You pick one PCAP (or <b>[ALL]</b> to run
through every PCAP in the folder) and a wordlist.
</p>
<p>
Each PCAP is parsed for <b>every access point that has a paired handshake and a known SSID</b> (up to 12 APs
per file), so a single capture with several networks is cracked AP by AP; when there are several, a submenu
lets you pick one or crack them all. For the chosen AP the firmware extracts <b>M1</b> (the AP's ANonce) and
<b>M2</b> (the client's SNonce, the captured EAPOL frame and its MIC), filtered by the target BSSID and
matched on the EAPOL replay counter, and builds the canonical PRF data (MAC and nonce pairs sorted into
lexicographic order, exactly as WPA2 specifies).
</p>
<p>
For each candidate passphrase (filtered to the valid WPA2 length of <b>8 - 63 characters</b>; other lines are
skipped) it runs <b>PBKDF2-HMAC-SHA1 with 4096 iterations</b> using the <b>SSID as the salt</b> to derive the
32-byte <b>PMK</b>, expands it with <b>PRF-512</b> ("Pairwise key expansion") to the <b>PTK</b>, then recomputes
the EAPOL <b>MIC</b> (HMAC-SHA1 over the EAPOL frame with the MIC field zeroed) and compares it to the captured
MIC. A match is the passphrase.
</p>
<p>
<b>Why it is fast for an ESP32.</b> The expensive part is the 2 x 4096 SHA1 compressions per password. The
module ships a <b>custom software SHA1 pinned in IRAM</b>, compiled <code>-O3</code>, with the 80 rounds fully
unrolled - because the <b>hardware</b> SHA peripheral serializes across cores behind a mutex, the software
path is actually ~1.8x faster on dual-core. On top of that: the HMAC inner/outer pads are <b>pre-computed</b>
once per password, and the PBKDF2 inner loop uses a <b>specialized 20-byte / 20-word SHA1</b> path (every
iteration after the first hashes exactly 20 bytes), avoiding all the generic buffering. It runs a
<b>dual-core producer / consumer</b>: a worker task cracks on core 0 while the producer on core 1 feeds the
queue <i>and</i> cracks whenever the queue is full, and the CPU is boosted to <b>240 MHz</b> for the duration.
This reaches roughly <b>13 passwords/second</b> (versus about 2 pwd/s with mbedtls). A small 2 ms per-attempt
yield keeps the chip thermally sane (each ms costs ~1.4% speed). A hit is appended as <code>SSID:password</code>
to <code>/evil/cracked.txt</code>.
</p>

<hr/>

<h2>📂 Inputs &amp; Outputs</h2>
<table>
  <tr><th>Path</th><th>Role</th></tr>
  <tr><td><code>/evil/handshakes/*.pcap</code></td><td>Input - captured 4-way handshakes (multi-AP per file supported, up to 12)</td></tr>
  <tr><td><code>/evil/*.txt</code></td><td>Input - wordlist(s) to try (one candidate per line)</td></tr>
  <tr><td><code>/evil/cracked.txt</code></td><td>Output - appended <code>SSID:password</code> for every network cracked</td></tr>
</table>

<hr/>

<h2>🎛️ Controls</h2>
<ol>
  <li>Open <b>Aircrack</b> from the menu.</li>
  <li>Select a PCAP, or <code>[ALL] Test all PCAPs</code>.</li>
  <li>Select a wordlist from <code>/evil</code>.</li>
  <li>If a PCAP holds several APs, pick one or <code>[ALL] Crack all APs</code> (a <code>4W</code> tag marks APs
      that also captured M3 + M4).</li>
  <li>The attack runs; the screen shows the SSID, the current candidate, the attempt count and the live speed
      (pwd/s). A found password is shown on a green screen for several seconds.</li>
  <li><code>BACKSPACE</code> aborts the run.</li>
</ol>
<p>Navigation in the lists: <code>;</code> / <code>.</code> to move, <code>ENTER</code> to select.</p>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li><b>Capture first.</b> Use <a href="Handshake-Master">Handshake Master</a> or
      <a href="Client-Sniff-And-Deauth">Client Sniff And Deauth</a> to grab a 4-way handshake; it lands in
      <code>/evil/handshakes/*.pcap</code>.</li>
  <li><b>Put a wordlist on the card.</b> Copy a <code>.txt</code> wordlist into <code>/evil/</code> (SRAM-bound,
      so a targeted list beats a giant dump).</li>
  <li><b>Run Aircrack.</b> Pick the PCAP (or <code>[ALL]</code>), pick the wordlist, and wait. On the ~13 pwd/s
      ceiling, a few-thousand-word list is minutes; a large general list is not realistic on-device.</li>
  <li><b>Collect.</b> Every hit is appended to <code>/evil/cracked.txt</code> as <code>SSID:password</code>.</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Handshake</td><td>M1 (ANonce) + M2 (SNonce, EAPOL, MIC), filtered by target BSSID, matched on the EAPOL replay counter</td></tr>
  <tr><td>KDF</td><td>PBKDF2-HMAC-SHA1, 4096 iterations, SSID as salt &rarr; 32-byte PMK (standard WPA2)</td></tr>
  <tr><td>Verification</td><td>PRF-512 ("Pairwise key expansion") &rarr; PTK, then EAPOL MIC = HMAC-SHA1 over the frame with the MIC field zeroed</td></tr>
  <tr><td>SHA1</td><td>Custom software SHA1 in IRAM, <code>-O3</code>, 80 rounds unrolled + pre-computed HMAC pads + 20-byte fast path (faster than the mutex-serialized hardware SHA)</td></tr>
  <tr><td>Threading</td><td>Dual-core FreeRTOS producer/consumer (worker on core 0, producer also cracks on core 1); 8-deep queue; CPU boosted to 240 MHz during the run</td></tr>
  <tr><td>Throughput</td><td>~13 passwords/second on ESP32-S3 (vs ~2 pwd/s with mbedtls); 2 ms per-attempt thermal yield</td></tr>
  <tr><td>Passphrase filter</td><td>8 - 63 characters (WPA2 range); other lines are skipped</td></tr>
  <tr><td>Wordlist reader</td><td>Buffered 4 KB SRAM reader (no PSRAM on the Cardputer), handles CR/LF</td></tr>
  <tr><td>Capacity</td><td>Up to 12 APs per PCAP; [ALL] mode counts total valid APs across every PCAP first, then cracks them in sequence</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>You need a valid handshake first.</b> Aircrack never touches the radio - it only reads PCAPs. An AP with
      no paired M1/M2 or no recovered SSID is skipped.</li>
  <li><b>It is CPU-bound and PSRAM-free.</b> ~13 pwd/s is the hard ceiling, and the wordlist is read through a
      4 KB SRAM buffer. Use <b>targeted</b> wordlists (SSID-derived, common patterns), not multi-gigabyte dumps.</li>
  <li><b>The SSID is the salt.</b> Two networks with the same passphrase but different SSIDs produce different
      PMKs - there is no cross-network PMK reuse.</li>
  <li><b>WPA2 length filter.</b> Candidates shorter than 8 or longer than 63 characters are silently skipped
      (they cannot be valid WPA2 passphrases).</li>
  <li><b>Hits accumulate.</b> <code>/evil/cracked.txt</code> is appended to, never overwritten, so repeated runs
      keep history.</li>
  <li><b>Off-device alternative.</b> The same PCAPs work with desktop <code>hashcat -m 22000</code> / aircrack-ng
      if you want to throw real horsepower at a big list.</li>
</ul>

<hr/>

<h2>🔗 Related</h2>
<ul>
  <li><a href="Handshake-Master">Handshake Master</a> - capture the 4-way handshake this module cracks.</li>
  <li><a href="Client-Sniff-And-Deauth">Client Sniff And Deauth</a> - force a reconnect to capture a handshake.</li>
</ul>
