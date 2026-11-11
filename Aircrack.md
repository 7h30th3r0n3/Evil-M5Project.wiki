<div align="center">
  <h1>🔑 Aircrack</h1>
  <p>
    An <strong>on-device WPA2 handshake cracker</strong>: it reads captured <code>.pcap</code> handshakes
    and a wordlist from the SD card and brute-forces the passphrase directly on the Cardputer, dual-core.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This recovers Wi-Fi passphrases from captured 4-way handshakes. Only run it against handshakes from
networks you own or are explicitly authorized to assess. Cracking a passphrase you are not authorized to
recover is illegal in most jurisdictions.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  SD card
   /evil/handshakes/*.pcap   (captured 4-way handshakes)
   /evil/*.txt               (wordlists)
          |
          v
  1. SELECT   a PCAP (or [ALL] to test every PCAP) + a wordlist
          |
          v
  2. PARSE    the PCAP for every AP with a paired handshake + SSID
          |
          v
  3. CRACK    PBKDF2-HMAC-SHA1 (4096 iter) -> PMK, verify against the
              captured EAPOL - dual-core producer/consumer, CPU at 240 MHz
          |
          v
  4. SAVE     "SSID:password" to /evil/cracked.txt on a hit
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Aircrack does not capture anything itself: it is the <b>offline cracker</b>. It reads <code>.pcap</code>
handshake captures from <code>/evil/handshakes</code> (the kind produced by the project's handshake / sniffing
modules) and wordlists (<code>.txt</code>) from <code>/evil</code>. You pick one PCAP (or <b>[ALL]</b> to run
through every PCAP in the folder) and a wordlist.
</p>
<p>
Each PCAP is parsed for <b>every access point that has a paired handshake and a known SSID</b>, so a single
capture with several networks is cracked AP by AP. For each candidate passphrase (filtered to the valid WPA2
length of 8-63 characters) it runs <b>PBKDF2-HMAC-SHA1 with 4096 iterations</b> using the SSID as salt to
derive the PMK, then checks it against the captured EAPOL exchange.
</p>
<p>
To make this bearable on an ESP32-S3 the module uses a <b>custom software SHA1 in IRAM</b> (the hardware SHA
peripheral serializes across cores through a mutex), pre-computed HMAC pads, and a specialized 20-byte SHA1
path for the hot PBKDF2 inner loop. It runs a <b>dual-core producer / consumer</b>: a worker task cracks on
core 0 while the producer feeds and also cracks on core 1, and the CPU is boosted to <b>240 MHz</b> for the
run. This reaches roughly <b>13 passwords/second</b> (versus about 2 pwd/s with mbedtls). A hit is appended as
<code>SSID:password</code> to <code>/evil/cracked.txt</code>.
</p>

<hr/>

<h2>📂 Inputs &amp; Outputs</h2>
<table>
  <tr><th>Path</th><th>Role</th></tr>
  <tr><td><code>/evil/handshakes/*.pcap</code></td><td>Input - captured 4-way handshakes (multi-AP supported)</td></tr>
  <tr><td><code>/evil/*.txt</code></td><td>Input - wordlist(s) to try</td></tr>
  <tr><td><code>/evil/cracked.txt</code></td><td>Output - appended <code>SSID:password</code> for every network cracked</td></tr>
</table>

<hr/>

<h2>🎛️ Controls</h2>
<ol>
  <li>Open <b>Aircrack</b> from the menu.</li>
  <li>Select a PCAP, or <code>[ALL] Test all PCAPs</code>.</li>
  <li>Select a wordlist from <code>/evil</code>.</li>
  <li>The attack runs; the screen shows the SSID, the current candidate, the attempt count and the speed (pwd/s).</li>
  <li><code>BACKSPACE</code> aborts the run.</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>KDF</td><td>PBKDF2-HMAC-SHA1, 4096 iterations, SSID as salt (standard WPA2 PMK)</td></tr>
  <tr><td>SHA1</td><td>Custom software SHA1 in IRAM + pre-computed HMAC pads + 20-byte fast path</td></tr>
  <tr><td>Threading</td><td>Dual-core FreeRTOS producer/consumer; CPU boosted to 240 MHz during the run</td></tr>
  <tr><td>Throughput</td><td>~13 passwords/second on ESP32-S3</td></tr>
  <tr><td>Passphrase filter</td><td>8-63 characters (WPA2 range); other lines are skipped</td></tr>
  <tr><td>Wordlist reader</td><td>Buffered 4 KB SRAM reader (no PSRAM on the Cardputer)</td></tr>
</table>
