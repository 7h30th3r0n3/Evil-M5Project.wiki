<div align="center">
  <h1>👾 Handshake Master</h1>
  <p>
    Perform large-scale WPA handshake capturing with multiple ESP32 sniffing slaves controlled by the <b>Cardputer</b>.<br/><br/>
    By deploying multiple ESP32 devices, you can monitor all 14 Wi-Fi channels simultaneously, avoiding channel hopping and maximizing handshake capture. <br/> <h2>It's compatible with the esp32-C5 with dual band 2.4Ghz and 5.8Ghz.</h2>

  </p>
</div>

<hr/>

<h2>⚠️ Legal & Safety</h2>
<p>
This tool captures Wi-Fi EAPOL handshakes, which can be used for offline password cracking.  
Use <b>only in authorized penetration testing</b> or lab environments.  
Unauthorized use against networks you do not own or control is illegal.
</p>

<hr/>

<h2>💡 What It Does</h2>
<ul>
  <li>Deploy multiple ESP32 devices as <b>sniffing slaves</b> across channels.</li>
  <li>Each slave captures <b>Probe Requests</b>, <b>Beacon Frames</b>, and <b>EAPOL Handshakes</b>.</li>
  <li>The <b>Cardputer Master</b> aggregates all data.</li>
  <li>Captured handshakes are saved to <code>/evil/handshakes/</code> as PCAP files.</li>
  <li>Compatible with <code>aircrack-ng</code>, <code>hashcat</code>, and other WPA cracking tools.</li>
</ul>

<hr/>

<h2>🚀 How it Works</h2>
<ol>
  <li>Deploy one or more ESP32 devices in slave sniffing mode.</li>
  <li>Each device is assigned a static channel or set to hop between channels.</li>
  <li>The Cardputer collects EAPOL handshakes and saves them to SD card.</li>
  <li>Export the PCAP files for offline password analysis.</li>
</ol>

<hr/>

<h2>📡 Example Deployment</h2>
<p>
With 8 ESP32-C3 devices, you can cover critical Wi-Fi channels:<br/>
6 devices set to static channels (<code>1, 3, 6, 9, 11, 13</code>) and 2 devices set to hop remaining channels (<code>2,4,5,7</code> and <code>8,10,12,14</code>).<br/>
You could add a esp32-C5 to have all the 2.4/5.8Ghz band !
</p>

<div align="center">
<img src="https://github.com/7h30th3r0n3/Evil-M5Core2/blob/main/Github-Img/slavemonster1.jpg" width="300" /> 
<img src="https://github.com/7h30th3r0n3/Evil-M5Core2/blob/main/Github-Img/slavemonster2.jpg" width="300" />
</div>

<hr/>

<h2>🗂️ File Layout</h2>
<pre>
/evil/handshakes/        ← captured handshakes (.pcap)
/evil/config/config.txt  ← optional capture settings
</pre>

<hr/>

<h2>🧠 Internals</h2>
<ul>
  <li><b>Master</b> (Cardputer):
    <ul>
      <li>Collects handshake data</li>
      <li>Saves results as PCAP</li>
    </ul>
  </li>
  <li><b>Slaves</b> (ESP32):
    <ul>
      <li>Operate in monitor mode</li>
      <li>Listen for <code>EAPOL</code> (EtherType 0x888E)</li>
      <li>Send raw frames to the Master</li>
    </ul>
  </li>
</ul>

<hr/>

<h2>⚙️ Hardware Requirements</h2>
<ul>
  <li><b>Cardputer</b> with v1.3.0+</li>
  <li>One or more ESP32 devices:
    <ul>
      <li>AtomS3 / AtomS3 Lite</li>
      <li>ESP32-C3 (with external antenna for better range)</li>
      <li>WEMOS D1 Mini</li>
      <li>ESP32-C5</li>
    </ul>
  </li>
</ul>

<hr/>

<h2>⭐ Advantages</h2>
<ul>
  <li><b>Multi-Device Coverage</b>: Simultaneous capture across all Wi-Fi channels.</li>
  <li><b>No Channel Hopping</b>: Avoids missed packets and handshakes.</li>
  <li><b>Master-Slave Architecture</b>: Cardputer aggregates all slave data in real time.</li>
  <li><b>Handshake Capture</b>: Automatically identifies and stores WPA/WPA2 EAPOL sequences.</li>
  <li><b>Offline Cracking Ready</b>: Export captured handshakes directly for tools like hashcat.</li>
</ul>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Do not use on networks without explicit permission. The authors and maintainers are not responsible for misuse or damage.
</p>
