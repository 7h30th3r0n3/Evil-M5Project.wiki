<div align="center">
  <h1>📡 nRF24 Scanner</h1>
  <p>
    Passive 2.4 GHz spectrum visualizer built on the <b>nRF24L01+</b> radio (PINGEQUA Hydra RF cap).<br/>
    Sweeps the band and draws live per-channel energy. <b>Receive only — no transmit, no jamming.</b>
  </p>
</div>

<hr/>

<h2>💡 What It Does</h2>
<ul>
  <li>Sweeps nRF24 channels <code>0–79</code> (2400–2479 MHz), covering the 2.4 GHz Wi-Fi / BLE band.</li>
  <li>Reads the chip's Received Power Detector (RPD) on each channel and draws a live spectrum / waterfall.</li>
  <li>Shows busy vs clear channels and nearby 2.4 GHz activity at a glance.</li>
  <li><b>RX only</b>: it never transmits a single frame.</li>
</ul>

<hr/>

<h2>🧰 Hardware</h2>
<ul>
  <li>Needs an <b>nRF24L01+</b> on the Cap SPI bus, e.g. the <b>PINGEQUA Hydra RF</b> cap for Cardputer ADV (CC1101 + nRF24).</li>
  <li>Default pins: <code>CSN = G6</code>, <code>CE = G4</code>.</li>
  <li>Override the pins without reflashing via <code>/evil/evilpins.conf</code> → <code>NRF24_Pins</code> (Bruce-style keys: <code>cs</code> = CSN, <code>io0</code> = CE).</li>
</ul>

<hr/>

<h2>🚀 Quick Start</h2>
<ol>
  <li>Seat the Hydra RF / nRF24 cap.</li>
  <li>Open <b>nRF24 Scanner</b> from the menu.</li>
  <li>Watch the live per-channel energy; press <code>BACK</code> to exit.</li>
</ol>

<hr/>

<h2>❓ FAQ</h2>
<h3>❔ "No nRF24 found"?</h3>
<p>Seat the cap and set <code>/evil/evilpins.conf</code> <code>NRF24_Pins</code> (<code>cs = 6</code>, <code>io0 = 4</code>). The module is receive-only.</p>
<h3>❔ Does it transmit or jam?</h3>
<p>No. It only reads the per-channel RPD. No transmit, no jamming.</p>
