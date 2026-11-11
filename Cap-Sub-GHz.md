<div align="center">
  <h1>📻 Cap Sub-GHz (CC1101)</h1>
  <p>
    Sub-GHz radio toolkit using the <strong>CC1101</strong> transceiver Cap HAT.<br/>
    Capture, decode, replay, and analyze wireless signals from 300 MHz to 928 MHz.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
CC1101 Cap HAT (SPI, 300–928 MHz)
         │
         ▼
[1] Read (decode) → auto-detect protocol from 41 decoders
         │
         ▼
[2] Read RAW (capture) → record any signal to SD
         │
         ▼
[3] Saved (replay .sub) → replay Flipper-compatible files
         │
         ▼
[4] Freq Analyzer → find active frequencies
         │
         ▼
[5] Spectrum Analyzer → 240-point RF sweep
         │
         ▼
[6] Waterfall SDR → scrolling spectrogram
         │
         ▼
[7] Brute Force → exhaustive code transmission
         │
         ▼
[8] Analyze → decode a saved RAW .sub offline through all decoders
         │
         ▼
[9] TPMS Scan → decode tire-pressure sensors (+ spoof your own)
         │
         ▼
[10] ProtoPirate → car-key decoders (PSA / Renault crack, resend)
         │
         ▼
[11] Gates → rolling gate/shutter remotes (read-only identify)
         │
         ▼
[12] OpenSesame → brute-force fixed-code garage remotes (your own)
</pre>
</div>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The CC1101 is a <b>sub-GHz radio transceiver</b> that covers the most common remote control and IoT frequencies (300–928 MHz). Many devices like garage doors, gate openers, car remotes, doorbells, and sensors use simple <b>OOK (On-Off Keying)</b> or <b>FSK</b> modulation on these frequencies.<br/><br/>
The Cardputer captures the raw radio signal, feeds it through <b>41 protocol decoders</b> to identify the protocol and extract the key, then lets you <b>replay</b> it. You can also capture unknown signals in <b>RAW mode</b> for later analysis or replay.<br/><br/>
For RF exploration, the <b>Spectrum Analyzer</b> and <b>Waterfall SDR</b> let you visualize radio activity across the entire band — useful for finding unknown transmitters or checking for interference. The <b>Brute Force</b> mode can test all possible codes for simple fixed-code protocols.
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
The Cap includes both the CC1101 sub-GHz radio and the ST25R3916 NFC chip on a single board, sharing the SPI bus.
</p>

<hr/>

<h2>📦 Modules</h2>

<h3>1) Read (decode)</h3>
<p>Listens for radio signals and automatically identifies the protocol. This is the main tool for intercepting known remote controls.</p>
<ul>
  <li>Captures radio edges via GPIO ISR and feeds them through <b>41 protocol decoders</b></li>
  <li>Displays: protocol name, key (hex), reversed key, bit count, timing element (TE)</li>
  <li>Protocol-specific info: DIP switch position (Ansonic, Doitrand, Linear), serial number, button ID</li>
  <li><b>Rolling code warning</b> for KeeLoq, Faac SLH, Phoenix V2, Holtek — these cannot be replayed</li>
  <li>Change frequency with <code>+</code>/<code>-</code> (18 presets from 300 to 925 MHz)</li>
  <li>Change modulation with <code>Tab</code> (AM650 → AM270 → FM238 → FM476)</li>
  <li><code>S</code> = send (replay) the decoded signal</li>
  <li><code>Enter</code> = save to SD as <code>.sub</code> file (Flipper-compatible)</li>
</ul>

<h3>2) Read RAW (capture)</h3>
<p>Records any radio signal — no protocol detection needed. Use this when Read (decode) doesn't recognize the signal.</p>
<ul>
  <li>Records raw pulse timings via GPIO polling for maximum accuracy</li>
  <li>Streams to SD card in real time (Flipper SubGhz RAW File format)</li>
  <li>Keeps last 2048 pulses in RAM as fallback if no SD card</li>
  <li>Live waveform visualization on screen (green bars = HIGH, dark green = LOW)</li>
  <li>Shows: pulse count, elapsed time, signal activity indicator, red recording dot</li>
  <li>After stopping: result screen with total pulses, RAM buffer count, SD filename</li>
  <li><code>Enter</code> on result screen = replay captured signal</li>
</ul>

<h3>3) Saved (replay .sub)</h3>
<p>Browse and replay previously saved signals from the SD card, now organized in folders.</p>
<ul>
  <li>Lists <b>every</b> <code>.sub</code> file under <code>/evil/subghz/</code> with <b>no limit</b> (the old 20-file cap is gone - saves were never limited, only the browser was)</li>
  <li><b>Folders</b>: subdirectories show as <code>[name]</code> so you can organize captures however you like (e.g. <code>/evil/subghz/cars/</code>, <code>/portals/</code>). <code>Enter</code> on a folder opens it, <code>[..]</code> or <code>BACK</code> goes up one level (<code>BACK</code> at the root exits)</li>
  <li><code>N</code> = create a new folder in the current directory (type the name on-device)</li>
  <li>Scrollable browser - select a file and press <code>Enter</code> for its details, then replay</li>
  <li>Automatically sets frequency from the file header</li>
  <li><b>Flipper Zero compatible</b>: copy <code>.sub</code> files between devices, folder layout included</li>
  <li><code>D</code> = delete the selected file (with confirmation; folders are left untouched)</li>
</ul>

<h3>4) Freq Analyzer</h3>
<p>Quickly find which frequency a remote control uses.</p>
<ul>
  <li>Scans 7 common frequencies: 300, 315, 390, 433.920, 868.350, 868.950, 915 MHz</li>
  <li>Bar chart display with normalized RSSI and peak hold (red line)</li>
  <li>Strongest frequency highlighted at top — press the remote and see which bar spikes</li>
  <li><code>R</code> = reset peaks</li>
</ul>

<h3>5) Spectrum Analyzer</h3>
<p>Visualize radio activity across a frequency band — like a portable RF spectrum analyzer.</p>
<ul>
  <li>240-point sweep with color-coded signal strength (dark green → green → yellow)</li>
  <li>5 preset bands: 315 MHz, 433 MHz, 868 MHz, 915 MHz, Full (300–928 MHz)</li>
  <li>Peak hold (red dots), movable cursor, grid lines at -90 and -60 dBm</li>
  <li>Zoom in with <code>Enter</code> (3× around cursor), pan with <code>,</code>/<code>/</code></li>
  <li>Switch band with <code>Tab</code></li>
</ul>

<h3>6) Waterfall SDR</h3>
<p>A scrolling spectrogram showing signal activity over time — the SDR view.</p>
<ul>
  <li>Color gradient: black → blue → cyan → green → yellow → red → white</li>
  <li>Spectrum peaks curve drawn above the waterfall with gradient fill</li>
  <li>6 preset bands: 315 MHz, 433 MHz, 433 Narrow (433–435), 868 MHz, 915 MHz, Full (300–928)</li>
  <li>Adaptive noise floor (adjustable with <code>+</code>/<code>-</code>)</li>
  <li>Zoom (<code>Enter</code>), pan (<code>,</code>/<code>/</code>), switch band (<code>Tab</code>), reset (<code>R</code>)</li>
</ul>

<h3>7) Brute Force</h3>
<p>Test every possible code for simple fixed-code protocols. Only works for protocols with short keys (≤16 bits) and no rolling code.</p>
<ul>
  <li>Selectable protocol list showing name, bit count, and total codes to try</li>
  <li>Transmits each code with 3 repeats, direct GPIO bitbang for precise timing</li>
  <li>Progress display: current code (hex), progress bar, percentage, ETA</li>
  <li>Includes BETT (18-bit) as a special case</li>
</ul>

<h3>8) Analyze</h3>
<p>Run the full decoder stack over a <b>saved RAW capture</b> - the offline version of Read (decode). Use it when a signal was captured with Read RAW but not identified live.</p>
<ul>
  <li>Lists up to 40 <code>.sub</code> files from <code>/evil/subghz/</code></li>
  <li>Replays the RAW pulses from the file through all protocol decoders</li>
  <li>Shows the decoded protocol / key / bit count, like a live decode</li>
  <li>Lets you re-send or re-save the recognized signal</li>
</ul>

<h3>9) TPMS Scan</h3>
<p>Decode <b>TPMS</b> (Tire Pressure Monitoring System) sensors - the little transmitters inside car wheels that broadcast pressure and temperature.</p>
<ul>
  <li>Multi-protocol decoder across the common TPMS bands (315 / 433 MHz, OOK &amp; FSK)</li>
  <li>Navigable live list of detected sensors; detail view per sensor</li>
  <li>Decodes: <b>serial</b>, <b>pressure</b> (bar / PSI / kPa), <b>temperature</b>, battery/flags, counter, bit count, TE, band, RSSI, hit count, age</li>
  <li><b>Spoof</b> (<code>E</code>): transmit a chosen pressure / temperature / repeat count under a captured sensor ID - for testing <b>your own</b> vehicle's dashboard warning</li>
</ul>

<h3>10) ProtoPirate</h3>
<p>Car-key sub-GHz decoders ported from the <b>ProtoPirate</b> project (GPLv3). Identifies automotive remotes and, for a couple of schemes, demonstrates the published key-recovery.</p>
<ul>
  <li>Navigable list + per-remote detail view</li>
  <li><code>K</code> = <b>crack</b> where supported: <b>PSA</b> (TEA brute-force) and <b>Renault V1</b> (HITAG2)</li>
  <li><code>S</code> = <b>Send / Resend</b> page - a recognized or cracked frame can be re-emitted (shown as "PSA (crack)" / "Renault V1 (crack)")</li>
  <li>Encrypted PSA / Renault V1 frames that have <b>not</b> been cracked are <b>refused</b> for transmission (no blind replay)</li>
  <li>Rolling-code schemes are decode/identify only - replaying an old code does not open anything</li>
</ul>

<h3>11) Gates</h3>
<p>Read-only identifier for <b>rolling-code gate and shutter remotes</b> (Somfy, Nice, Security+, Hormann, CAME...). These cannot be replayed - this module recognizes and catalogs them.</p>
<ul>
  <li>Defaults to AM270 (the preset the gate decoders expect); change with <code>C</code> = config</li>
  <li>Navigable live list + detail (protocol, serial, button, counter, TE)</li>
  <li>De-duplicated with a seen-count; logs hits to SD</li>
  <li><b>Rolling code = read-only.</b> It tells you what the remote is; it does not let you clone it</li>
</ul>

<h3>12) OpenSesame</h3>
<p>Brute-force every <b>fixed</b> code of a simple garage remote, on <b>your own</b> door. For short fixed-code / DIP-switch protocols only.</p>
<ul>
  <li>Pick a protocol from the built-in garage list, then configure (<code>Enter</code>)</li>
  <li>Two strategies: <b>De Bruijn</b> sequence (fastest - one continuous stream covers every n-bit code) or <b>DIP sequential</b> (each code sent as its own frame)</li>
  <li>Live progress: pass count / code / percentage, <code>Backspace</code> to stop</li>
  <li><b>No jamming</b> - it only transmits codes, exactly like pressing a remote many times</li>
</ul>

<hr/>

<h2>📡 Supported Protocols (41 total)</h2>

<h3>Table-driven decoders (36 protocols)</h3>
<table>
  <tr><th>Style</th><th>Protocols</th></tr>
  <tr>
    <td>CAME-style</td>
    <td>Holtek* (40-bit), CAME (12-bit), Nice FLO (12-bit), Gate TX (24-bit), Ansonic (12-bit), Legrand (18-bit), Phoenix V2* (52-bit), Doitrand (37-bit)</td>
  </tr>
  <tr>
    <td>Princeton-style</td>
    <td>Princeton (24-bit), Faac SLH* (64-bit), Linear (10-bit), Linear D3 (8-bit), Clemsa (18-bit), Dooya (40-bit), Marantec 24 (24-bit), Roger (28-bit), SMC5326 (25-bit), Elplast (18-bit), Feron (32-bit), GangQi (34-bit), Hay21 (21-bit), Hollarm (42-bit), iDo (48-bit), Keyfinder (24-bit), Magellan (32-bit), Mastercode (36-bit), Nero Radio (56-bit), Nero Sketch (40-bit), Nord Ice (33-bit), Treadmill37 (37-bit), Vauno 8822 (42-bit), X10 (32-bit), Firefly (18-bit), Honeywell WDB (48-bit)</td>
  </tr>
</table>
<p><i>* = rolling code (decode only, replay will not work)</i></p>

<h3>Custom decoders (5 protocols)</h3>
<ul>
  <li><b>KeeLoq</b> (64-bit, rolling code*)</li>
  <li><b>Hormann</b> (44-bit)</li>
  <li><b>BETT</b> (18-bit)</li>
  <li><b>Holtek HT12X</b> (12-bit)</li>
  <li><b>Chamberlain</b> (unique 4-bit symbol encoding)</li>
</ul>

<hr/>

<h2>📁 SD Card</h2>
<pre>
/evil/subghz/
  *.sub          ← captured/decoded signals (Flipper-compatible)
</pre>

<p>Two file formats are used:</p>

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

<p>Files are named: <code>&lt;protocol&gt;_&lt;millis&gt;.sub</code> (decoded) or <code>raw_&lt;millis&gt;.sub</code> (raw capture). Directory is auto-created on first save.</p>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Context</th><th>Keys</th><th>Action</th></tr>
  <tr><td>Sub-menu</td><td><code>;</code> / <code>.</code></td><td>Navigate up / down</td></tr>
  <tr><td>Sub-menu</td><td><code>Enter</code></td><td>Select</td></tr>
  <tr><td>Sub-menu</td><td><code>Backspace</code></td><td>Exit to main menu</td></tr>
  <tr><td>Read (decode)</td><td><code>+</code> / <code>-</code></td><td>Next / previous frequency</td></tr>
  <tr><td>Read (decode)</td><td><code>Tab</code></td><td>Cycle modulation (AM650→AM270→FM238→FM476)</td></tr>
  <tr><td>Read (decode)</td><td><code>S</code></td><td>Send (replay) decoded signal</td></tr>
  <tr><td>Read (decode)</td><td><code>Enter</code></td><td>Save to SD as .sub</td></tr>
  <tr><td>Read RAW</td><td><code>Backspace</code></td><td>Stop recording</td></tr>
  <tr><td>Read RAW (result)</td><td><code>Enter</code></td><td>Replay captured signal</td></tr>
  <tr><td>Saved</td><td><code>;</code> / <code>.</code></td><td>Navigate files</td></tr>
  <tr><td>Saved</td><td><code>Enter</code></td><td>Load and send file</td></tr>
  <tr><td>Saved</td><td><code>D</code></td><td>Delete file (with confirmation)</td></tr>
  <tr><td>Freq Analyzer</td><td><code>R</code></td><td>Reset peaks</td></tr>
  <tr><td>Spectrum</td><td><code>+</code> / <code>-</code></td><td>Move cursor right / left</td></tr>
  <tr><td>Spectrum</td><td><code>Tab</code></td><td>Switch band</td></tr>
  <tr><td>Spectrum</td><td><code>Enter</code></td><td>Zoom in (3×)</td></tr>
  <tr><td>Spectrum</td><td><code>,</code> / <code>/</code></td><td>Pan left / right</td></tr>
  <tr><td>Waterfall</td><td><code>Tab</code></td><td>Switch band</td></tr>
  <tr><td>Waterfall</td><td><code>+</code> / <code>-</code></td><td>Adjust noise floor</td></tr>
  <tr><td>Waterfall</td><td><code>R</code></td><td>Reset waterfall</td></tr>
  <tr><td>Brute Force</td><td><code>;</code> / <code>.</code></td><td>Select protocol</td></tr>
  <tr><td>Brute Force</td><td><code>Enter</code></td><td>Start</td></tr>
  <tr><td>Analyze</td><td><code>;</code> / <code>.</code></td><td>Select .sub file</td></tr>
  <tr><td>Analyze</td><td><code>Enter</code></td><td>Decode file through all decoders</td></tr>
  <tr><td>TPMS Scan</td><td><code>;</code> / <code>.</code></td><td>Scroll detail / <code>,</code> <code>/</code> change sensor</td></tr>
  <tr><td>TPMS Scan</td><td><code>E</code></td><td>Spoof page (pressure / temp / repeat) for your own car</td></tr>
  <tr><td>ProtoPirate</td><td><code>;</code> / <code>.</code></td><td>Navigate list &nbsp; <code>Enter</code> = detail</td></tr>
  <tr><td>ProtoPirate</td><td><code>K</code> / <code>S</code></td><td>Crack (PSA/Renault) / Send-Resend page</td></tr>
  <tr><td>Gates</td><td><code>;</code> / <code>.</code></td><td>Navigate &nbsp; <code>Enter</code> = detail &nbsp; <code>C</code> = config</td></tr>
  <tr><td>OpenSesame</td><td><code>;</code> / <code>.</code> + <code>Enter</code></td><td>Pick protocol, then configure and run</td></tr>
  <tr><td>All modes</td><td><code>Backspace</code></td><td>Go back</td></tr>
</table>

<hr/>

<h2>🔧 Technical Details</h2>

<h3>Hardware Pinout (CC1101 Cap HAT)</h3>
<table>
  <tr><th>Pin</th><th>GPIO</th><th>Function</th></tr>
  <tr><td>CC_CS</td><td>5</td><td>SPI Chip Select</td></tr>
  <tr><td>CC_MOSI</td><td>14</td><td>SPI MOSI</td></tr>
  <tr><td>CC_MISO</td><td>39</td><td>SPI MISO</td></tr>
  <tr><td>CC_SCLK</td><td>40</td><td>SPI Clock</td></tr>
  <tr><td>CC_GDO0</td><td>15</td><td>Data I/O (RX edge capture / TX bitbang)</td></tr>
  <tr><td>CC_RFSW0</td><td>13</td><td>RF band switch (LOW &lt;350 MHz, HIGH ≥350 MHz)</td></tr>
</table>

<h3>Radio Parameters</h3>
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Frequency range</td><td>300–928 MHz</td></tr>
  <tr><td>Crystal</td><td>26 MHz</td></tr>
  <tr><td>SPI</td><td>Mode 0, 500 kHz, MSB first</td></tr>
  <tr><td>Default frequency</td><td>433.920 MHz</td></tr>
  <tr><td>Preset frequencies</td><td>18 (300.000–925.000 MHz)</td></tr>
  <tr><td>TX method</td><td>Direct GPIO bitbang, sub-µs timing</td></tr>
  <tr><td>TX repeats</td><td>10 minimum per transmission</td></tr>
  <tr><td>ISR buffer</td><td>1024 edges, filter 80µs–200ms</td></tr>
  <tr><td>RAM replay buffer</td><td>2048 pulses (circular)</td></tr>
</table>

<h3>Modulation Presets</h3>
<table>
  <tr><th>Name</th><th>Type</th><th>Bandwidth</th></tr>
  <tr><td>AM650</td><td>OOK (AM)</td><td>650 kHz</td></tr>
  <tr><td>AM270</td><td>OOK (AM)</td><td>270 kHz</td></tr>
  <tr><td>FM238</td><td>2-FSK</td><td>2.38 kHz deviation</td></tr>
  <tr><td>FM476</td><td>2-FSK</td><td>47.6 kHz deviation</td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for <b>authorized security testing and research</b>.<br/>
Transmission of radio signals may be regulated in your jurisdiction.<br/>
Only replay signals on devices you own or have explicit authorization to test.<br/>
Rolling code protocols (KeeLoq, Faac SLH, etc.) cannot be replayed — interception is for analysis only.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>What's the difference between Read (decode) and Read RAW?</b></h3>
<p>
<b>Read (decode)</b> identifies the protocol and extracts the key — you see "Princeton, key A1B2C3, 24-bit". It only works for the 41 supported protocols.<br/>
<b>Read RAW</b> records the exact pulse timings without trying to decode. Use it when Read doesn't recognize the signal, or when you want a perfect capture for later analysis.
</p>

<h3><b>Can I replay rolling code remotes (KeeLoq, car keys)?</b></h3>
<p>
No. Rolling code protocols generate a new key for each press. The firmware <b>detects and warns</b> you when a rolling code is captured, but replaying the same code won't work — the receiver has already moved to the next code.
</p>

<h3><b>Are the saved files compatible with Flipper Zero?</b></h3>
<p>
Yes. Both RAW and Key file formats use the <b>Flipper SubGhz file format</b>. You can copy <code>.sub</code> files between devices via SD card.
</p>

<h3><b>Which frequency should I use?</b></h3>
<p>
Most garage doors and remotes in Europe use <b>433.920 MHz</b> or <b>868 MHz</b>. In North America, <b>315 MHz</b> and <b>390 MHz</b> are common. Use the <b>Freq Analyzer</b> to find out: press the remote and see which frequency bar lights up.
</p>

<h3><b>What modulation preset should I choose?</b></h3>
<p>
Start with <b>AM650</b> (OOK, wide bandwidth) — it works for most garage/gate remotes. If you get too much noise, try <b>AM270</b> (narrower). <b>FM238</b> and <b>FM476</b> are for FSK devices (less common, mostly sensors and meters).
</p>

<h3><b>How does Brute Force work?</b></h3>
<p>
It transmits every possible code (0 to 2<sup>bits</sup>-1) for a selected protocol with 3 repeats each. Only works for simple fixed-code protocols with ≤16 bits. For example, a 10-bit Linear remote has 1024 possible codes. The firmware shows a progress bar with ETA.
</p>

<h3><b>What is the difference between Brute Force and OpenSesame?</b></h3>
<p>
Both transmit every fixed code, but <b>OpenSesame</b> targets garage remotes specifically and adds the <b>De Bruijn</b> strategy - one continuous stream that contains every n-bit code as a sliding window, so it is dramatically faster than sending each code as a separate frame. Use OpenSesame for garage doors, Brute Force for the generic protocol list. Neither does any jamming.
</p>

<h3><b>Can ProtoPirate open my car?</b></h3>
<p>
ProtoPirate <b>identifies</b> car-key signals and, for <b>PSA</b> and <b>Renault V1</b>, demonstrates the published key recovery so a decrypted frame can be resent. Modern rolling-code keys change on every press, so a captured code is stale immediately - the module refuses to blind-replay an encrypted frame it has not cracked. Test only vehicles you own.
</p>

<h3><b>Is the TPMS spoof dangerous?</b></h3>
<p>
It transmits a chosen pressure/temperature under a sensor ID so you can see your own dashboard react - useful for research and for checking a replacement sensor. Use it only on your own vehicle; broadcasting false readings at other cars is illegal and unsafe.
</p>

<h3><b>Why can I read my gate remote in Gates but not replay it?</b></h3>
<p>
Modern gates (Somfy, Nice, Security+, Hormann...) use <b>rolling codes</b>: each press is a fresh, one-time value. Gates decodes and catalogs the remote (protocol, serial, counter), but the receiver has already advanced past any code you captured, so a replay does nothing. This is interception for analysis only.
</p>

<h3><b>Does Evil-M5 do RollJam / jamming?</b></h3>
<p>
No. Signal jamming and capture-and-replay-while-jamming (RollJam / RollBack) are deliberately <b>not implemented</b>. Every TX mode here only transmits codes, the same as pressing a remote.
</p>
