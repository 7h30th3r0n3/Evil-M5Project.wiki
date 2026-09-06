<div align="center">
  <h1>📻 Cap Sub-GHz (CC1101)</h1>
  <p>
    Sub-GHz radio toolkit using the <strong>CC1101</strong> transceiver Cap HAT.<br/>
    Capture, decode, replay, and analyze signals from 300 MHz to 928 MHz.
  </p>
</div>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
CC1101 Cap HAT (SPI, 300–928 MHz)
         │
         ▼
[1] Read (decode) → multi-protocol decoder, 41 protocols
         │
         ▼
[2] Read RAW (capture) → waveform recording to SD
         │
         ▼
[3] Saved (replay .sub) → Flipper-compatible .sub files
         │
         ▼
[4] Freq Analyzer → 7-frequency RSSI bar chart
         │
         ▼
[5] Spectrum Analyzer → 240-point RF sweep
         │
         ▼
[6] Waterfall SDR → scrolling spectrogram
         │
         ▼
[7] Brute Force → exhaustive code transmission
</pre>

<hr/>

<h2>📦 Modules</h2>

<h3>1) Read (decode)</h3>
<ul>
  <li>Puts CC1101 in raw RX mode with GPIO ISR edge capture.</li>
  <li>Feeds captured edges into multi-protocol decoder (41 protocols).</li>
  <li>Displays: protocol name, key (hex), reversed key, bit count, timing element (TE), serial, button.</li>
  <li>Protocol-specific display: DIP switches (Ansonic, Doitrand, Linear), rolling code warning (KeeLoq, Faac SLH, Phoenix V2, Holtek), counter.</li>
  <li>Shows RSSI, edge/feed counters, current frequency and modulation preset.</li>
  <li>Can <strong>send</strong> decoded signal (<code>S</code> key) — re-encodes and transmits.</li>
  <li>Can <strong>save</strong> to SD (<code>Enter</code>) as <code>.sub</code> file (Flipper-compatible format).</li>
</ul>

<h3>2) Read RAW (capture)</h3>
<ul>
  <li>Raw RX with GPIO polling for timing accuracy.</li>
  <li>Streams pulses to SD card in real time (Flipper SubGhz RAW File format).</li>
  <li>Keeps last 2048 pulses in RAM (circular buffer) for replay without SD.</li>
  <li>Waveform visualization: green bars for HIGH, dark green for LOW.</li>
  <li>Shows pulse count, elapsed time, signal activity indicator, recording blinking red dot.</li>
  <li>After stopping: result screen with total pulses, RAM buffer count, SD filename.</li>
  <li>Can replay captured signal (<code>Enter</code> on result screen) — loads from SD for full replay, falls back to RAM buffer.</li>
</ul>

<h3>3) Saved (replay .sub)</h3>
<ul>
  <li>Lists up to 20 <code>.sub</code> files from <code>/evil/subghz/</code> directory.</li>
  <li>Scrollable file browser with filename display.</li>
  <li>Select a file → loads signal, sets frequency from file header, and transmits.</li>
  <li>Can delete files with confirmation dialog (<code>D</code> key).</li>
</ul>

<h3>4) Freq Analyzer</h3>
<ul>
  <li>Scans 7 fixed frequencies: 300, 315, 390, 433.920, 868.350, 868.950, 915 MHz.</li>
  <li>Displays bar chart with normalized RSSI, peak hold (red line).</li>
  <li>Strongest frequency highlighted at top.</li>
  <li>Reset peaks with <code>R</code>.</li>
</ul>

<h3>5) Spectrum Analyzer</h3>
<ul>
  <li>240-point sweep across configurable band.</li>
  <li>5 preset bands: 315 MHz (310–320), 433 MHz (425–445), 868 MHz (860–875), 915 MHz (905–925), Full (300–928).</li>
  <li>Color-coded bars: dark green (&lt;-70 dBm), green (-70 to -50), yellow (&gt;-50).</li>
  <li>Peak hold (red dots), cursor (white vertical line), peak frequency display.</li>
  <li>Zoom in with <code>Enter</code> (3× around cursor), pan with <code>,</code>/<code>/</code>.</li>
  <li>Grid lines at -90 and -60 dBm.</li>
</ul>

<h3>6) Waterfall SDR</h3>
<ul>
  <li>Scrolling spectrogram (newest at top) with SDR-style color gradient.</li>
  <li>Color scale: black → blue → cyan → green → yellow → red → white.</li>
  <li>Spectrum peaks curve drawn above the waterfall with gradient fill.</li>
  <li>6 preset bands: 315 MHz, 433 MHz, 433 Narrow (433–435), 868 MHz, 915 MHz, Full (300–928).</li>
  <li>Adaptive noise floor (adjustable with <code>+</code>/<code>-</code>).</li>
  <li>Peak hold dots (red) on spectrum curve.</li>
  <li>Zoom (<code>Enter</code>), pan (<code>,</code>/<code>/</code>), switch band (<code>Tab</code>), reset (<code>R</code>).</li>
</ul>

<h3>7) Brute Force</h3>
<ul>
  <li>Builds list of brute-forceable protocols (non-rolling, ≤16 bits) + BETT (18-bit).</li>
  <li>User selects protocol from scrollable list showing name, bit count, total codes.</li>
  <li>Transmits every code (0 to 2<sup>bits</sup>-1) with 3 repeats each.</li>
  <li>Progress display: current code (hex), progress bar, percentage, sent count, elapsed time, ETA.</li>
  <li>Direct GPIO bit-bang for maximum timing accuracy.</li>
</ul>

<hr/>

<h2>📡 Supported Protocols (41 total)</h2>

<h3>Table-driven decoders (36 protocols)</h3>
<table>
  <tr><th>Style</th><th>Protocols</th></tr>
  <tr>
    <td>CAME-style</td>
    <td>Holtek (40-bit, rolling), CAME (12-bit), Nice FLO (12-bit), Gate TX (24-bit), Ansonic (12-bit), Legrand (18-bit), Phoenix V2 (52-bit, rolling), Doitrand (37-bit)</td>
  </tr>
  <tr>
    <td>Princeton-style</td>
    <td>Princeton (24-bit), Faac SLH (64-bit, rolling), Linear (10-bit), Linear D3 (8-bit), Clemsa (18-bit), Dooya (40-bit), Marantec 24 (24-bit), Roger (28-bit), SMC5326 (25-bit), Elplast (18-bit), Feron (32-bit), GangQi (34-bit), Hay21 (21-bit), Hollarm (42-bit), iDo (48-bit), Keyfinder (24-bit), Magellan (32-bit), Mastercode (36-bit), Nero Radio (56-bit), Nero Sketch (40-bit), Nord Ice (33-bit), Treadmill37 (37-bit), Vauno 8822 (42-bit), X10 (32-bit), Firefly (18-bit), Honeywell WDB (48-bit)</td>
  </tr>
</table>

<h3>Custom decoders (5 protocols)</h3>
<ul>
  <li><strong>KeeLoq</strong> (64-bit, rolling code)</li>
  <li><strong>Hormann</strong> (44-bit)</li>
  <li><strong>BETT</strong> (18-bit)</li>
  <li><strong>Holtek HT12X</strong> (12-bit)</li>
  <li><strong>Chamberlain</strong> (unique 4-bit symbol encoding)</li>
</ul>

<hr/>

<h2>📁 SD Card</h2>
<pre>
/evil/subghz/
  *.sub          ← captured/decoded signals (Flipper-compatible)
</pre>

<p>Two file formats:</p>

<h3>RAW File (from Read RAW or decoded re-encoding)</h3>
<pre>
Filetype: Flipper SubGhz RAW File
Version: 1
Frequency: 433920000
Preset: FuriHalSubGhzPresetOOK650Async
Protocol: RAW
RAW_Data: 350 -700 350 -350 700 -350 ...
</pre>

<h3>Key File (from decoded protocol save)</h3>
<pre>
Filetype: Flipper SubGhz Key File
Version: 1
Frequency: 433920000
Preset: FuriHalSubGhzPresetOOK650Async
Protocol: Princeton
Bit: 24
Key: A1 B2 C3
TE: 390
</pre>

<p>Files named: <code>&lt;protocol&gt;_&lt;millis&gt;.sub</code> (decoded) or <code>raw_&lt;millis&gt;.sub</code> (raw capture).</p>

<hr/>

<h2>⌨️ Controls</h2>

<h3>Sub-menu</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code></td><td>Move up</td></tr>
  <tr><td><code>.</code></td><td>Move down</td></tr>
  <tr><td><code>Enter</code></td><td>Select</td></tr>
  <tr><td><code>Backspace</code></td><td>Exit to main menu</td></tr>
</table>

<h3>Read (decode)</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>+</code> / <code>=</code></td><td>Next frequency</td></tr>
  <tr><td><code>-</code> / <code>_</code></td><td>Previous frequency</td></tr>
  <tr><td><code>Tab</code></td><td>Cycle preset (AM650 → AM270 → FM238 → FM476)</td></tr>
  <tr><td><code>S</code></td><td>Send decoded signal</td></tr>
  <tr><td><code>Enter</code></td><td>Save to SD as .sub file</td></tr>
  <tr><td><code>Backspace</code></td><td>Return to sub-menu</td></tr>
</table>

<h3>Read RAW (capture)</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>Backspace</code></td><td>Stop recording</td></tr>
  <tr><td><code>Enter</code> (result)</td><td>Replay captured signal</td></tr>
  <tr><td><code>Backspace</code> (result)</td><td>Return to sub-menu</td></tr>
</table>

<h3>Saved (replay .sub)</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Navigate files</td></tr>
  <tr><td><code>Enter</code></td><td>Load and send selected file</td></tr>
  <tr><td><code>D</code> / <code>Delete</code></td><td>Delete file (with confirmation)</td></tr>
  <tr><td><code>Backspace</code></td><td>Return to sub-menu</td></tr>
</table>

<h3>Freq Analyzer</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>R</code></td><td>Reset peaks</td></tr>
  <tr><td><code>Backspace</code></td><td>Exit</td></tr>
</table>

<h3>Spectrum Analyzer</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>+</code> / <code>=</code></td><td>Cursor right</td></tr>
  <tr><td><code>-</code> / <code>_</code></td><td>Cursor left</td></tr>
  <tr><td><code>Tab</code></td><td>Switch band</td></tr>
  <tr><td><code>Enter</code></td><td>Zoom in (3× around cursor)</td></tr>
  <tr><td><code>,</code></td><td>Pan view left</td></tr>
  <tr><td><code>/</code></td><td>Pan view right</td></tr>
  <tr><td><code>R</code></td><td>Reset peaks</td></tr>
  <tr><td><code>Backspace</code></td><td>Exit</td></tr>
</table>

<h3>Waterfall SDR</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>Tab</code></td><td>Switch band</td></tr>
  <tr><td><code>Enter</code></td><td>Zoom in (3×)</td></tr>
  <tr><td><code>,</code></td><td>Pan left</td></tr>
  <tr><td><code>/</code></td><td>Pan right</td></tr>
  <tr><td><code>+</code> / <code>=</code></td><td>Raise noise floor</td></tr>
  <tr><td><code>-</code> / <code>_</code></td><td>Lower noise floor</td></tr>
  <tr><td><code>R</code></td><td>Reset waterfall</td></tr>
  <tr><td><code>Backspace</code></td><td>Exit</td></tr>
</table>

<h3>Brute Force</h3>
<table>
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>;</code> / <code>.</code></td><td>Navigate protocols</td></tr>
  <tr><td><code>Enter</code></td><td>Start brute force</td></tr>
  <tr><td><code>Backspace</code></td><td>Cancel / exit</td></tr>
</table>

<hr/>

<h2>🔧 Technical Details</h2>

<h3>Hardware (CC1101 Cap HAT)</h3>
<table>
  <tr><th>Pin</th><th>GPIO</th><th>Function</th></tr>
  <tr><td>CC_CS</td><td>5</td><td>SPI Chip Select</td></tr>
  <tr><td>CC_MOSI</td><td>14</td><td>SPI MOSI</td></tr>
  <tr><td>CC_MISO</td><td>39</td><td>SPI MISO</td></tr>
  <tr><td>CC_SCLK</td><td>40</td><td>SPI Clock</td></tr>
  <tr><td>CC_GDO0</td><td>15</td><td>Data I/O (RX edge capture / TX bitbang)</td></tr>
  <tr><td>CC_RFSW0</td><td>13</td><td>RF band switch (LOW &lt;350 MHz, HIGH ≥350 MHz)</td></tr>
</table>

<h3>Radio</h3>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Frequency range</td><td>300–928 MHz</td></tr>
  <tr><td>Crystal oscillator</td><td>26 MHz</td></tr>
  <tr><td>SPI</td><td>Mode 0, 500 kHz, MSB first</td></tr>
  <tr><td>Default frequency</td><td>433.920 MHz</td></tr>
  <tr><td>Preset frequencies</td><td>18 presets (300.000–925.000 MHz)</td></tr>
</table>

<h3>Modulation Presets</h3>
<table>
  <tr><th>Name</th><th>Type</th><th>Bandwidth</th></tr>
  <tr><td>AM650</td><td>OOK (AM)</td><td>650 kHz</td></tr>
  <tr><td>AM270</td><td>OOK (AM)</td><td>270 kHz</td></tr>
  <tr><td>FM238</td><td>2-FSK</td><td>2.38 kHz deviation</td></tr>
  <tr><td>FM476</td><td>2-FSK</td><td>47.6 kHz deviation</td></tr>
</table>

<p>
TX method: direct GPIO bitbang via <code>GPIO.out_w1ts</code>/<code>GPIO.out_w1tc</code> with <code>esp_timer_get_time()</code> for sub-microsecond timing accuracy. 10 repeats minimum per transmission.<br/>
ISR edge capture: ring buffer of 1024 edges, duration filter 80µs–200ms.<br/>
RAM replay buffer: 2048 pulses (circular).
</p>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for authorized security testing and research.<br/>
Transmission of radio signals may be regulated in your jurisdiction.<br/>
Only replay signals on devices you own or have explicit authorization to test.
</p>
