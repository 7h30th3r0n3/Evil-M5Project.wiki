<div align="center">
  <h1>🛰️ ESP32-C5 Serial</h1>
  <p>
    UART link from the host (Cardputer / Cardputer ADV) to a companion <b>ESP32-C5</b> co-processor, adding native <b>2.4 + 5 GHz</b> Wi-Fi.<br/>
    Used by the <b>PINGEQUA Scout Cap</b> (C5 + GNSS) for dual-band wardriving and on-board GPS.
  </p>
</div>

<hr/>

<h2>💡 What It Does</h2>
<ul>
  <li>Drives an ESP32-C5 as a UART slave: scan / wardriving / sniff / deauth / LED, mirroring the slave's real state and parsing its AP dump (up to 50 entries).</li>
  <li>Unlocks <b>5 GHz</b> (channels 36–165) in addition to 2.4 GHz — the host ESP32-S3 cannot do 5 GHz alone.</li>
  <li>Auto-detects the wiring if you do not pin it down.</li>
</ul>

<hr/>

<h2>🧰 Hardware &amp; Pins</h2>
<ul>
  <li>UART @ <code>115200</code>. On a plain Cardputer the Grove UART is <code>RX G1 / TX G2</code>; the PINGEQUA Scout Cap on <b>Cardputer ADV</b> uses <code>RX G6 / TX G5</code>.</li>
  <li><b>Auto-detect</b>: when no <code>c5_rx</code> is forced, it sweeps the known wired pairs <code>{6,5}</code>, <code>{13,15}</code>, <code>{15,13}</code>.</li>
  <li>Pin it down in <code>/evil/config/config.txt</code>:
    <pre>c5_rx=6
c5_tx=5
c5_rst=4   (optional, left released)</pre>
  </li>
</ul>

<hr/>

<h2>🚀 Quick Start</h2>
<ol>
  <li>Seat the Scout Cap (C5 + GNSS) on the Cardputer ADV.</li>
  <li>Open <b>ESP32C5 Serial</b>; it checks the C5 (STOP / HELP, 3 tries) and mirrors its state.</li>
  <li>Pick a mode (Wardriving / Scan / …) and Start.</li>
  <li>For <b>5 GHz geolocated wardriving</b> through the main Wardriving module, add <code>c5_uart_ward=1</code> to the config so it collects via the C5.</li>
</ol>

<hr/>

<h2>📡 5 GHz note</h2>
<p>The C5 receives 5 GHz best on channels <code>36–112</code> (chip AGC limit); above that it is unreliable. This is a hardware limit, not a firmware one.</p>
