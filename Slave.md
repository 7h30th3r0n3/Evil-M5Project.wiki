<!-- Evil-M5Project Wiki: ESP32 Slaves (Generic & ESP32-C5) -->
<h1 id="title">ESP32 Slaves — Generic ESP32 & ESP32-C5 (Dual-Band)</h1>

<p>This page consolidates the two READMEs (<em>ESP32 Slave and Standalone</em> and <em>ESP32-C5 — Slave &amp; Stand-Alone</em>) into a single, GitHub-compatible HTML reference for the Evil-M5Project wiki.</p>

<hr>

<h2 id="toc">Table of Contents</h2>
<ul>
  <li><a href="#overview">Overview</a></li>
  <li><a href="#firmware-matrix">Firmware Matrix</a></li>
  <li><a href="#installation">Installation (Arduino IDE 1.x)</a></li>
  <li><a href="#how-it-works">How It Works</a></li>
  <li><a href="#hardware">Tested Hardware &amp; Requirements</a></li>
  <li><a href="#tips">Notes &amp; Tips</a></li>
  <li><a href="#disclaimer">Disclaimer</a></li>
</ul>

<hr>

<h2 id="overview">Overview</h2>
<p>
  These firmwares run on ESP32 devices to operate as <strong>slaves</strong> or as <strong>stand-alone</strong> tools alongside the Evil-M5Project.
</p>
<ul>
  <li><strong>Wardriving Slave</strong> — scan APs (SSIDs), static channel or channel-hopping (2.4&nbsp;GHz and/or 5.8&nbsp;GHz on ESP32-C5).</li>
  <li><strong>Sniffer Slave</strong> — capture EAPOL handshakes (static channel or hopping) and forward to the master.</li>
  <li><strong>Evil Twin (stand-alone)</strong> — captive portal with deauth (ESP32-C5 supports 2.4/5.8&nbsp;GHz).</li>
  <li><strong>Auto-Deauther (stand-alone)</strong> — continuous deauth; can be paired with a Sniffer Slave to stimulate EAPOL.</li>
  <li><strong>EvilChatMesh Relay</strong> — ESP-NOW repeater to extend the offline chat mesh.</li>
</ul>
<p>
  Deploying multiple nodes increases coverage and reliability. A <em>static</em> slave locked to one channel prevents packet loss that can occur during hopping. Devices with <strong>external antennas</strong> generally outperform stock modules.
</p>

<hr>

<h2 id="firmware-matrix">Firmware Matrix</h2>

<table>
<thead>
<tr>
  <th>Sketch / Path</th>
  <th>Target MCU</th>
  <th>Role</th>
  <th>Band</th>
  <th>Paired With</th>
  <th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
  <td><code>slave/C5-Slave/Evil-Twin-C5.ino</code></td>
  <td>ESP32-C5</td>
  <td>Stand-alone Evil Twin</td>
  <td>2.4 &amp; 5.8&nbsp;GHz</td>
  <td>—</td>
  <td>Web UI configurable captive portal + deauth.</td>
</tr>
<tr>
  <td><code>slave/C5-Slave/slave_deauther_C5.ino</code></td>
  <td>ESP32-C5</td>
  <td>Stand-alone Auto-Deauther</td>
  <td>2.4 &amp; 5.8&nbsp;GHz</td>
  <td>Optional Sniffer Slave</td>
  <td>Static channel deauth; can trigger EAPOL captures.</td>
</tr>
<tr>
  <td><code>slave/C5-Slave/slave_gps_channel_multi_C5_5GHz.ino</code></td>
  <td>ESP32-C5</td>
  <td>Wardriving Slave</td>
  <td>2.4 &amp; 5.8&nbsp;GHz</td>
  <td>Wardriving Master</td>
  <td>Logs GPS while sweeping predefined channels.</td>
</tr>
<tr>
  <td><code>slave/C5-Slave/slave_multi_C5.ino</code></td>
  <td>ESP32-C5</td>
  <td>Multi (scan/deauth/sniff)</td>
  <td>2.4 &amp; 5.8&nbsp;GHz</td>
  <td>Master (<em>evil</em>)</td>
  <td>Scans, deauths, sniffs EAPOL and forwards to master to save as PCAP.</td>
</tr>
<tr>
  <td><code>slave/C5-Slave/slave_sniffer_channel_hopping_c5.ino</code></td>
  <td>ESP32-C5</td>
  <td>Sniffer Slave (hopping)</td>
  <td>2.4 &amp; 5.8&nbsp;GHz</td>
  <td>Handshake Master</td>
  <td>Passive EAPOL capture across predefined channels.</td>
</tr>
<tr>
  <td><code>slave/slave_deauth_hopping.ino</code></td>
  <td>ESP32 (C3/AtomS3)</td>
  <td>Stand-alone Auto-Deauther (hopping)</td>
  <td>2.4&nbsp;GHz</td>
  <td>—</td>
  <td>AtomS3 variants display status on screen.</td>
</tr>
<tr>
  <td><code>slave/slave_deauth_static.ino</code></td>
  <td>ESP32</td>
  <td>Stand-alone Auto-Deauther (static)</td>
  <td>2.4&nbsp;GHz</td>
  <td>—</td>
  <td>Fixed channel deauth.</td>
</tr>
<tr>
  <td><code>slave/slave_gps_channel_static.ino</code></td>
  <td>ESP32</td>
  <td>Wardriving Slave (static)</td>
  <td>2.4&nbsp;GHz</td>
  <td>Wardriving Master</td>
  <td>Static-channel AP scan + GPS linkage via master.</td>
</tr>
<tr>
  <td><code>slave/slave_gps_hopping.ino</code></td>
  <td>ESP32</td>
  <td>Wardriving Slave (hopping)</td>
  <td>2.4&nbsp;GHz</td>
  <td>Wardriving Master</td>
  <td>Hops across configured channels; AtomS3 can print status.</td>
</tr>
<tr>
  <td><code>slave/slave_sniffer_channel_static.ino</code></td>
  <td>ESP32</td>
  <td>Sniffer Slave (static)</td>
  <td>2.4&nbsp;GHz</td>
  <td>Handshake Master</td>
  <td>Captures EAPOL on one channel; forwards to Cardputer.</td>
</tr>
<tr>
  <td><code>slave/EvilChatMesh-relay.ino</code></td>
  <td>ESP32</td>
  <td>EvilChatMesh relay</td>
  <td>2.4&nbsp;GHz</td>
  <td>EvilChatMesh</td>
  <td>ESP-NOW repeater; AtomS3 can display info.</td>
</tr>
<tr>
  <td><code>slave/slave_portal.ino</code></td>
  <td>ESP32</td>
  <td>Stand-alone Portal</td>
  <td>2.4&nbsp;GHz</td>
  <td>—</td>
  <td>SPIFFS + Web UI for configuration and file upload.</td>
</tr>
</tbody>
</table>

<hr>

<h2 id="installation">Installation (Arduino IDE 1.x)</h2>
<p><strong>Tested with Arduino IDE 1.8.19</strong> and the official Espressif cores.</p>

<ol>
  <li><strong>Install / Update Arduino IDE 1.x</strong><br>
      <a href="https://www.arduino.cc/en/software">Download here</a></li>
  <li><strong>Add the ESP32 core</strong><br>
      Add this URL in File → Preferences → Additional Boards Manager URLs:<br>
      <pre><code>https://espressif.github.io/arduino-esp32/package_esp32_dev_index.json</code></pre>
  </li>
  <li><strong>Select the board</strong><br>
      ESP32C5 Dev Module for C5 sketches; or the appropriate ESP32 board for generic ones.
  </li>
  <li><strong>Install required libraries</strong><br>
      Install <em>Adafruit NeoPixel</em> via Library Manager.
  </li>
  <li><strong>Patch ESP32 dependencies</strong><br>
      See: <a href="https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/utilities/deauth_prerequisites">deauth_prerequisites</a>
  </li>
  <li><strong>Get the firmware</strong><br>
      Clone repo or download ZIP and open the desired <code>.ino</code>.
  </li>
  <li><strong>Compile &amp; Flash</strong><br>
      Connect via USB, select port, then click <em>Upload</em>. Use Serial Monitor at 115200 baud.
  </li>
</ol>
<hr>

<h2 id="how-it-works">How It Works</h2>
<ol>
  <li>Deploy one or more ESP32 devices as slaves (static or hopping).</li>
  <li>Each device scans APs or sniffs EAPOL on assigned channels.</li>
  <li>Wardriving Master aggregates AP data + GPS → CSV (Wigle-compatible).</li>
  <li>Handshake Master aggregates EAPOL captures → <code>.pcap</code>.</li>
</ol>

<hr>

<h2 id="hardware">Tested Hardware &amp; Requirements</h2>
<ul>
  <li>Cardputer (latest version)</li>
  <li>ESP32 devices:
    <ul>
      <li>AtomS3 — <a href="https://s.click.aliexpress.com/e/_DnDXSKJ">Buy</a></li>
      <li>AtomS3 Lite — <a href="https://s.click.aliexpress.com/e/_Dm0e95D">Buy</a></li>
      <li>ESP32-C3 (with external antenna) — <a href="https://s.click.aliexpress.com/e/_DD1yibp">Buy</a></li>
      <li>WEMOS D1 Mini — <a href="https://s.click.aliexpress.com/e/_DEWPrnz">Buy</a></li>
      <li>ESP32-C5 (dual-band)</li>
    </ul>
  </li>
  <li>Optional: external antennas for better performance.</li>
</ul>

<hr>

<h2 id="tips">Notes &amp; Tips</h2>
<ul>
  <li>Use multiple slaves locked on static channels + one hopper to cover all bands.</li>
  <li>Channel availability depends on local regulations (2.4/5&nbsp;GHz).</li>
  <li>AtomS3 builds can display scan status directly.</li>
</ul>

<hr>

<h2 id="disclaimer">Disclaimer</h2>
<blockquote>
This code is for educational and research purposes only.<br>
Using sniffing, deauthentication, or Evil-Twin tools on networks without the owner’s permission is illegal.<br>
<strong>No liability is assumed</strong> for misuse.
</blockquote>
