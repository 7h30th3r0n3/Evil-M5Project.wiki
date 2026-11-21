<div align="center">
  <h1>🔓 WEP Cracker</h1>
  <p>
    Detect WEP access points, capture their encrypted traffic, and <strong>recover the WEP key on the
    Cardputer itself</strong> - no laptop, no offline step. It runs the <strong>PTW attack</strong>
    (Klein vote tables + bounded key-ranking) with a definitive <strong>ICV/CRC32 check</strong>, shows
    the key in hex + ASCII on an M5GFX dashboard, and saves it to SD. An aircrack-compatible
    <code>.cap</code> is always written too, so a hard target can still be finished on a PC. Optional
    open-system <strong>fake-auth</strong> and <strong>ARP replay</strong> speed up IV collection.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This <b>breaks the encryption of a WiFi network</b>: it captures traffic, injects management and data
frames (fake-auth, ARP replay), and recovers the secret key. Only run it against a network you
<b>own or are explicitly authorized to audit</b>. WEP has been broken since 2001 - this tool exists to
<b>demonstrate why WEP must never be used</b>. It performs <b>no jamming</b>; every injected frame is a
legitimate 802.11 frame. The capture and the recovered key are sensitive: the <code>.cap</code> and
<code>wep-keys.txt</code> on your SD are effectively the network's password.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>None extra.</b> It uses the Cardputer's built-in WiFi radio in promiscuous mode plus raw 802.11
injection (<code>esp_wifi_80211_tx</code>). An SD card is recommended (for the <code>.cap</code> and the
saved key) but the live crack works without one. No HAT. BLE is left alone; the module tears the radio
down cleanly on exit so other features keep working.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  1. Scan        : list only WEP APs (WIFI_AUTH_WEP), pick a target (RSSI bars)
  2. Fake-auth   : open-system auth + assoc to the AP (best-effort, for client-less nets)
  3. Capture     : promiscuous on the target channel
                     - every WEP data frame  -> vote the first 4 key bytes (known SNAP header)
                     - ARP-sized frames (40B) -> vote all 13 key bytes + keep an ICV sample
                     - unique IVs only (Bloom dedup) -> no replay bias
  4. (optional) ENTER = ARP replay : re-inject a captured ARP so the AP floods fresh IVs
  5. Crack       : auto at vote milestones (silent), or C = deep crack (byte-pairs search)
                     PTW argmax -> key-ranking -> ICV/CRC32 verify on a real captured frame
  6. Result      : key shown (hex + ASCII) and appended to /evil/wep/wep-keys.txt
                     .cap written to /evil/wep/wep-N.cap for offline aircrack-ng as a fallback
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
WEP encrypts each frame with <b>RC4(IV || key)</b> and appends a CRC32 <b>ICV</b>. The 24-bit IV is sent
in clear, and the first plaintext bytes of every frame are a known <b>LLC/SNAP header</b>
(<code>AA AA 03 00 00 00</code>), so XORing cipher against known plaintext yields known
<b>keystream</b> bytes. The <b>PTW attack</b> (Tews-Weinmann-Pyshkin) turns those into per-byte
<b>vote tables</b>; the most-voted values, refined by a bounded <b>key-ranking</b> search, give the key.
</p>
<ul>
  <li><b>Two vote feeds.</b> The 6-byte SNAP header is known on <i>every</i> WEP frame, which is enough
      to vote the first 4 key bytes - so <b>40-bit keys crack from ordinary traffic</b> (web, pings),
      not just ARP. <b>ARP-sized frames</b> (encrypted length 40, a 16-byte known prefix) additionally
      vote all 13 bytes, which is what a <b>104-bit</b> key needs.</li>
  <li><b>Unique IVs only.</b> A 32&nbsp;KB Bloom filter dedupes IVs so a replayed packet (constant IV)
      cannot bias the votes; it stays reliable to roughly <b>80k</b> unique IVs.</li>
  <li><b>Definitive verification.</b> Candidate keys are not trusted on votes alone - each is used to
      RC4-decrypt a stored captured frame and checked against its <b>CRC32 ICV</b> (plus the SNAP
      header). A wrong key is rejected with ~2<sup>-32</sup> odds, so there are no false positives.</li>
  <li><b>Key-ranking.</b> When one or two bytes vote wrong, the search brute-forces those positions
      (full 0-255 sweep, then pairs) against the ICV check - the same idea as aircrack-ng's fudge
      factor. The light pass runs automatically at IV milestones; <code>C</code> runs the deep pass.</li>
  <li><b>ARP replay.</b> On a quiet network few IVs appear. Capture one encrypted ARP request and
      <code>ENTER</code> re-injects it; the AP re-broadcasts it with a <b>fresh IV each time</b>, so
      unique IVs pile up fast - the classic aireplay-ng acceleration.</li>
</ul>
<p>
The PTW/RC4 core was validated off-device against synthetic WEP frames with known keys (40-bit: 100%
at 40k IVs; 104-bit: ~95% at 80k, 100% at 160k - matching aircrack-ng), then end-to-end on a real
<code>hostapd</code> WEP access point with a live client.
</p>

<hr/>

<h2>📦 What It Recovers</h2>
<table>
  <tr><th>Key length</th><th>Votes used</th><th>Typical traffic needed</th></tr>
  <tr><td><b>40-bit (5-byte)</b></td><td>first 4 bytes from the SNAP header of any WEP frame, last byte brute-forced against the ICV</td><td>any traffic (IP or ARP); cracks early, often by ~15-40k frames</td></tr>
  <tr><td><b>104-bit (13-byte)</b></td><td>all 13 bytes, which require the 16-byte known prefix of ARP-sized frames</td><td>ARP volume - use ARP replay; needs ~80k+ ARP IVs</td></tr>
</table>
<p>
The cracker tries <b>40-bit first</b> (fast to rule in or out), then 104-bit. The recovered key is shown
in hex (<code>41:4C:46:41:31</code>) and ASCII (<code>ALFA1</code>) and appended to SD.
</p>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p><b>Target picker</b> (after the WEP scan):</p>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Move selection (RSSI bars per AP)</td></tr>
  <tr><td><code>ENTER</code></td><td>Start fake-auth + capture on the selected WEP AP</td></tr>
  <tr><td><code>BACKSPACE</code> (DEL)</td><td>Leave</td></tr>
</table>
<p><b>Capture dashboard:</b></p>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>ENTER</code></td><td>Toggle <b>ARP replay</b> (floods fresh IVs once an ARP is captured - the <code>ARP OK</code> chip)</td></tr>
  <tr><td><code>C</code></td><td><b>Deep crack</b> - the byte-pairs key-ranking pass (promiscuous is paused during it)</td></tr>
  <tr><td><code>R</code></td><td>Reset counters, votes and the Bloom filter (start a clean capture)</td></tr>
  <tr><td><code>BACKSPACE</code> (DEL)</td><td>Save the <code>.cap</code> and quit</td></tr>
</table>
<p>
The dashboard shows an <b>IV gauge</b>, the live <b>40b</b> (all traffic) and <b>104b</b> (ARP) vote
counts, chips for <code>ARP</code> / <code>REPLAY</code> / <code>ASSOC</code>, and on success a green
<b>KEY FOUND</b> card with the key in hex and ASCII. It is a flicker-free, in-place redraw (no full
screen clear per frame).
</p>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li>From the main menu open <b>WEP Cracker</b>. It scans and lists WEP APs only.</li>
  <li>Select the target AP and press <code>ENTER</code>. Fake-auth runs (it is fine if it reports
      "assoc failed" - capture continues), then the capture dashboard appears.</li>
  <li>Watch the <b>40b</b> vote counter climb from the network's traffic. For a <b>104-bit</b> key, wait
      for the <code>ARP OK</code> chip, then press <code>ENTER</code> to ARP-replay and fill the
      <b>104b</b> counter fast.</li>
  <li>The key usually drops automatically (green card). If it is stuck one or two bytes short, press
      <code>C</code> for the deep crack.</li>
  <li>Press <code>DEL</code> to save and exit. Read the key back later with the serial command
      <code>sd cat /evil/wep/wep-keys.txt</code>, or crack the <code>.cap</code> offline with
      <code>aircrack-ng /evil/wep/wep-N.cap</code>.</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Attack</td><td>PTW (Klein vote tables) + bounded key-ranking, verified by RC4 decrypt + CRC32 ICV</td></tr>
  <tr><td>Capture</td><td>Promiscuous on the target channel; FCS-aware frame sizing (the ESP32 includes the FCS in <code>sig_len</code>)</td></tr>
  <tr><td>Vote feeds</td><td>SNAP 6-byte prefix (4 key bytes, any frame) + ARP 16-byte prefix (13 key bytes)</td></tr>
  <tr><td>IV dedup</td><td>32 KB Bloom filter (262144 bits, k=4), reliable to ~80k unique IVs</td></tr>
  <tr><td>Injection</td><td><code>esp_wifi_80211_tx</code> - open-system auth/assoc (fake-auth) and ARP replay</td></tr>
  <tr><td>Auto-crack</td><td>Light pass (best guess + single-byte sweep) at vote milestones (+5000), silent, ~50 ms</td></tr>
  <tr><td>Deep crack</td><td>Byte-pairs search on the least-confident positions, promiscuous paused, watchdog-fed, progress bar</td></tr>
  <tr><td>Capture file</td><td><code>/evil/wep/wep-N.cap</code> - pcap link-type 105 (IEEE 802.11), aircrack-ng compatible</td></tr>
  <tr><td>Key file</td><td><code>/evil/wep/wep-keys.txt</code> - SSID, BSSID, channel, key hex + ASCII, bits, IV count</td></tr>
  <tr><td>Radio teardown</td><td>Promiscuous off, STA down, <code>esp_wifi_stop/deinit</code> on exit (clean for BLE coexistence)</td></tr>
  <tr><td>Serial log</td><td><code>[WEP]</code> prefix (cap file path, etc.)</td></tr>
  <tr><td>Scope</td><td>Owned or authorized networks only</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>40-bit cracks from any traffic; 104-bit wants ARP.</b> The SNAP feed only covers the first 4
      key bytes, so a 104-bit key needs ARP-sized frames in volume - capture one ARP and use
      <b>ARP replay</b>, or wait for real ARP.</li>
  <li><b>ARP replay needs a captured ARP first.</b> The <code>REPLAY</code> toggle does nothing until the
      <code>ARP OK</code> chip lights (an encrypted ARP from a real client has been seen). On a totally
      idle, client-less network there is nothing to replay.</li>
  <li><b>Fake-auth is open-system only.</b> It works against open-auth WEP APs (the common case). A
      shared-key WEP AP will not fake-auth here; capture still works if traffic exists.</li>
  <li><b>No client, no traffic, no crack.</b> A WEP AP with zero associated clients emits no data frames;
      passive capture and ARP replay both need at least one active client.</li>
  <li><b>The crack is memory-bounded.</b> The module allocates its ring buffer, Bloom filter and vote
      table on entry; if RAM is tight it shows "WEP: OOM" and backs out cleanly rather than crashing.</li>
  <li><b>The <code>.cap</code> is the fallback.</b> Even if the on-device crack does not land (a hard
      104-bit target, too few IVs), the saved <code>.cap</code> cracks offline with aircrack-ng.</li>
  <li><b>QoS and fragmentation.</b> QoS data frames (26-byte header) are handled; fragmented frames are
      not fed to the voter.</li>
</ul>
