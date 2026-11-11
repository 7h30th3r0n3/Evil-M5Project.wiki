<div align="center">
  <h1>💥 Deauther + EAPOL Capture</h1>
  <p>
    Send Wi-Fi deauthentication frames to disconnect clients and capture the resulting WPA/WPA2 handshake (EAPOL packets).<br/>
    Handshakes can later be used for offline password auditing with tools such as <code>hashcat</code> or <code>aircrack-ng</code>.
  </p>
</div>
<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/Deauth_SniffEAPOL.jpg" width="600" />
</div>

<hr/>

<h2>⚠️ Legal & Safety</h2>
<p>
This attack forcibly disconnects devices from their Wi-Fi networks.  
Use <b>only</b> in isolated, authorized test environments.  
Performing this on networks you do not own or manage is illegal.
</p>

<hr/>

<h2>💡 What It Does</h2>
<ul>
  <li>Sends forged <code>Deauthentication</code> frames to a target BSSID (AP) or client (station).</li>
  <li>Forces the client to reconnect, triggering a WPA handshake (EAPOL exchange).</li>
  <li>Sniffer captures the <code>4-way handshake</code> and saves it to SD card.</li>
  <li>Handshakes can be exported and cracked offline.</li>
</ul>

<hr/>

<h2>🚀 Quick Start</h2>
<ol>
  <li>Select <b>Deauther</b> from the device menu. It now <b>scans and shows the network list right away</b> (the same picker as "Select Network", with signal bars and lock icons), so you choose the target on the spot - no need to run "Select Network" first.</li>
  <li>Pick the target AP with <code>;</code> / <code>.</code> and <code>Enter</code>, confirm the attack, then choose whether to also sniff the EAPOL handshake.</li>
  <li>Attack begins → deauth flood + sniffing active.</li>
  <li>Captured handshakes are saved as:
    <pre>/evil/handshakes/&lt;BSSID&gt;.pcap</pre>
  </li>
  <li>Stop with <b>Backspace</b> or serial command <code>stop_deauth</code>.</li>
</ol>

<hr/>

<h2>🖥️ Serial Commands</h2>
<ul>
  <li><code>start_deauth &lt;bssid&gt;</code> → Begin deauth against AP</li>
  <li><code>stop_deauth</code> → Stop deauth attack</li>
  <li><code>list_clients</code> → Show associated clients for chosen AP</li>
  <li><code>capture_eapol &lt;bssid&gt;</code> → Capture WPA handshake</li>
</ul>

<hr/>

<h2>🗂️ SD Card Layout</h2>
<pre>
/evil/handshakes/        ← captured handshakes (.pcap files)
/evil/config/config.txt  ← optional attack parameters
</pre>

<hr/>

<h2>🧠 Internals</h2>
<ul>
  <li>Attack triggered via <code>deauthAttack()</code> (menu).</li>
  <li>Uses raw 802.11 management frame injection (subtype 0x0C for deauth).</li>
  <li>Handshake capture:
    <ul>
      <li>Listens for <code>EAPOL-Key</code> frames (EtherType 0x888E).</li>
      <li>Stores frames until full 4-way exchange is detected.</li>
      <li>Saves result as PCAP for external cracking tools.</li>
    </ul>
  </li>
</ul>

<hr/>

<h2>🧪 Wireshark Tips</h2>
<ul>
  <li>Capture filter: <code>wlan subtype deauth || eapol</code></li>
  <li>Display filters:
    <ul>
      <li>Only deauth frames: <code>wlan.fc.type_subtype == 0x0C</code></li>
      <li>Only handshake: <code>eapol</code></li>
    </ul>
  </li>
  <li>Look for 4 sequential <code>EAPOL-Key</code> messages = full WPA handshake.</li>
</ul>

<hr/>

<h2>📌 Notes</h2>
<ul>
  <li>Not all clients reconnect immediately — patience or multiple deauth bursts may be needed.</li>
  <li>Handshakes are compatible with <code>aircrack-ng</code>, <code>hashcat</code>, and similar tools.</li>
  <li>For best results, target specific client stations (STA) rather than entire AP broadcast.</li>
</ul>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Do not use on networks without explicit permission. The authors and maintainers are not responsible for misuse or damage.
</p>

<hr/>
<h2>❓ FAQ</h2>

<h3>❔ Does the deauther work on 5 GHz?</h3>
<p>No. The ESP32-S3 in the Cardputer only supports 2.4 GHz. For 5 GHz deauthentication, use an ESP32-C5 slave connected via the ESP32-C5 Serial Toolkit menu item.</p>

<h3>❔ Is deauthentication detectable?</h3>
<p>Yes. Deauth frames are unencrypted 802.11 management frames. WIDS/WIPS systems and some modern routers can detect and log deauth floods. Protected Management Frames (802.11w/PMF) on WPA3 networks make deauth attacks ineffective.</p>
