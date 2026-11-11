<div align="center">
  <h1>📺 IR Remote</h1>
  <p>
    A <strong>transmit-only</strong> infrared remote built on the Cardputer's onboard IR LED
    (<strong>GPIO 44</strong>). It encodes the common consumer protocols from their real mark/space
    timing, plays Flipper <code>.ir</code> files off the SD card, runs a TV-B-Gone style power blast,
    and can flood the band with a continuous carrier.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
IR is short-range and line-of-sight, but a power blast or the Dazzler flood will switch off or disrupt
<b>every</b> IR receiver in front of the device, not just the one you mean to drive. Point the top edge at
<b>your own</b> gear. Do not blast power codes or run the Dazzler against equipment you do not own, or in
places where a screen suddenly going dark could cause a problem (waiting rooms, shops, control rooms).
This module is best thought of as a universal remote for kit you control.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>None extra.</b> It drives the Cardputer's <b>built-in IR LED on GPIO 44</b>. There is <b>no IR
receiver</b> on the board, so this is transmit-only: capture / learn is not possible here (that would need
an external IR demodulator wired to a Grove pin, which is deliberately left out).
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  Built-in IR LED (GPIO 44)   -   38 kHz default carrier
          |
          v
  Pick a source:
     - a protocol you type  (NEC / NECext / Samsung32 / SIRC / RC5)
     - a Flipper .ir file on SD           (/evil/ir/*.ir)
     - TV-B-Gone                          (/evil/ir/tvbgone.ir, every code back-to-back)
     - Dazzler                            (continuous 38 kHz flood)
          |
          v
  Encode mark/space timing for that protocol (carrier chosen per protocol)
          |
          v
  Key GPIO 44 directly (out1 register bit-bang) to switch the IR carrier on/off
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Every protocol is built from its real <b>mark/space timing</b>. A <b>mark</b> keys the IR carrier on for a
number of microseconds; a <b>space</b> holds the LED low for a number of microseconds. The carrier is
<b>38 kHz</b> by default, <b>40 kHz</b> for Sony SIRC and Pioneer, and <b>36 kHz</b> for RC5 / RC5X / RC6 -
the emitter selects the carrier per protocol automatically.
</p>
<p>
<b>Critical hardware detail - the carrier is a direct GPIO register bit-bang, not LEDC.</b> On the Cardputer
the ESP32 hardware PWM (LEDC) does <b>not</b> reliably radiate this particular IR LED. So the carrier is
generated the same way the TagTinker ESL code proved works: GPIO 44 lives in the ESP32-S3 <code>out1</code>
bank (bit <code>1 &lt;&lt; (44 - 32)</code>), and a mark toggles it high/low at the carrier rate in a tight
<code>delayMicroseconds</code> loop using the <code>GPIO.out1_w1ts</code> / <code>GPIO.out1_w1tc</code>
set/clear registers; a space just idles the pin low. The half-period is <code>500000 / hz</code> µs
(~13 µs at 38 kHz), and <code>ir_set_freq()</code> clamps the carrier to the 30 - 56 kHz range.
</p>
<p>
Each protocol encoder lays down its own frame. NEC sends a 9 ms lead mark + 4.5 ms space, 32 data bits
LSB-first (560 µs mark, then 560 µs space for a 0 or 1690 µs for a 1), and a trailing mark. Samsung32 uses a
4.5 / 4.5 ms lead. Sony SIRC is a 2400 µs lead with 1200/600 µs bit marks, LSB-first, in 12 / 15 / 20-bit
variants. RC5 is 14-bit Manchester at 889 µs half-bits. The file player additionally understands NEC42,
Pioneer, Kaseikyo (Panasonic), RCA, RC5X and RC6.
</p>

<hr/>

<h2>📡 Protocols</h2>
<p>From the on-device <b>Type &amp; send</b> screen you can enter and transmit:</p>
<table>
  <tr><th>Protocol</th><th>Carrier</th><th>Frame</th></tr>
  <tr><td><code>NEC</code></td><td>38 kHz</td><td>Classic 8-bit NEC: addr, ~addr, cmd, ~cmd (32 bits)</td></tr>
  <tr><td><code>NECext</code></td><td>38 kHz</td><td>NEC extended: 16-bit address, cmd + ~cmd</td></tr>
  <tr><td><code>Samsung32</code></td><td>38 kHz</td><td>4.5/4.5 ms lead, addr, addr, cmd, ~cmd</td></tr>
  <tr><td><code>SIRC</code></td><td>40 kHz</td><td>Sony, 12-bit (serial command also does 15 / 20)</td></tr>
  <tr><td><code>RC5</code></td><td>36 kHz</td><td>Philips, 14-bit Manchester</td></tr>
</table>
<p>
Flipper <code>.ir</code> files (and the <code>ir file</code> serial command) go through the centralized
<code>parsed</code> emitter, which understands the wider set: <code>NEC</code>, <code>NECext</code>,
<code>NEC42</code>, <code>Pioneer</code>, <code>Samsung32</code>, <code>SIRC</code> / <code>SIRC15</code> /
<code>SIRC20</code>, <code>RC5</code> / <code>RC5X</code>, <code>RC6</code>, <code>Kaseikyo</code>
(Panasonic) and <code>RCA</code>, plus <code>type: raw</code> (a frequency and a microsecond timing list).
Any protocol the emitter does not recognize is simply not sent.
</p>

<hr/>

<h2>📂 Flipper <code>.ir</code> Files</h2>
<p>
Files live in <code>/evil/ir</code> on the SD card (both folders are auto-created on first use). Two Flipper
formats are supported:
</p>
<ul>
  <li><b><code>type: raw</code></b> - a <code>frequency:</code> and a <code>data:</code> list of microsecond
      mark/space values (up to 512 edges per signal are read into a local buffer).</li>
  <li><b><code>type: parsed</code></b> - a <code>protocol:</code> plus <code>address:</code> and
      <code>command:</code> (hex, read little-endian from the first two bytes of each field).</li>
</ul>
<p>
<b>Browse .ir files</b> lists the <code>.ir</code> files, then the named signals (<code>name:</code> lines,
up to 64) inside the file you pick, and sends the one you choose. Each <code>ENTER</code> fires it once and a
counter shows how many times you have sent it.
</p>

<hr/>

<h2>🎛️ On-device Menu</h2>
<p>The <b>IR Remote</b> menu has five entries:</p>
<table>
  <tr><th>Entry</th><th>What it does</th></tr>
  <tr><td><code>Browse .ir files</code></td><td>Pick a <code>.ir</code> file from <code>/evil/ir</code>, then a named signal, then an <code>IR Send</code> screen that fires it once per <code>ENTER</code> and counts sends</td></tr>
  <tr><td><code>Type &amp; send</code></td><td>Choose NEC / NECext / Samsung32 / SIRC / RC5, type the address and command in hex on the Cardputer keyboard, then send - <b>3 bursts per press</b> (40 ms apart)</td></tr>
  <tr><td><code>TV-B-Gone</code></td><td>Plays <b>every</b> signal in <code>/evil/ir/tvbgone.ir</code> back-to-back with a live progress bar ("point the top edge at the TV")</td></tr>
  <tr><td><code>Dazzler (10s)</code></td><td>A continuous 38 kHz flood (600 µs mark / 600 µs space, ~833 Hz envelope) for 10 seconds - disrupts IR receivers in range</td></tr>
  <tr><td><code>About</code></td><td>Reminder: 38 kHz TX on GPIO 44, TX only (no RX hardware)</td></tr>
</table>
<p>Navigation: <code>;</code> up, <code>.</code> down, <code>ENTER</code> select / send, <code>BACKSPACE</code> back / exit.</p>
<p>
<b>Note on the two "power" paths:</b> the <b>TV-B-Gone</b> menu entry plays the <code>tvbgone.ir</code>
<i>file</i> from SD (so you control the code set), whereas the serial <code>ir power</code> command fires a
small <b>embedded</b> code table compiled into the firmware (a handful of common NEC, Samsung and Sony power
codes). They are two different sources.
</p>

<hr/>

<h2>🖥️ Serial Commands</h2>
<p>All under the <code>ir</code> prefix (type <code>ir help</code> for the list):</p>
<table>
  <tr><th>Command</th><th>Action</th></tr>
  <tr><td><code>ir nec &lt;addrHex&gt; &lt;cmdHex&gt;</code></td><td>Send classic 8-bit NEC (38 kHz)</td></tr>
  <tr><td><code>ir necext &lt;addr&gt; &lt;cmd&gt;</code></td><td>Send NEC extended (38 kHz)</td></tr>
  <tr><td><code>ir samsung &lt;addr&gt; &lt;cmd&gt;</code></td><td>Send Samsung32 (38 kHz)</td></tr>
  <tr><td><code>ir sirc &lt;cmd&gt; &lt;addr&gt; [12|15|20]</code></td><td>Send Sony SIRC at 40 kHz - note <b>command comes first</b>, default 12-bit</td></tr>
  <tr><td><code>ir rc5 &lt;addr&gt; &lt;cmd&gt;</code></td><td>Send RC5 (36 kHz)</td></tr>
  <tr><td><code>ir raw &lt;us&gt; &lt;us&gt; ...</code></td><td>Send a raw mark/space list in microseconds (up to 512 edges) at the current <code>ir freq</code></td></tr>
  <tr><td><code>ir freq &lt;hz&gt;</code></td><td>Set the carrier used by <code>ir raw</code></td></tr>
  <tr><td><code>ir file &lt;path&gt; [index]</code></td><td>List the signals in a <code>.ir</code> file, or send signal <code>index</code></td></tr>
  <tr><td><code>ir power</code></td><td>Fire the <b>embedded</b> TV-B-Gone-style power-code table (NEC + Samsung + Sony)</td></tr>
  <tr><td><code>ir dazzle &lt;ms&gt;</code></td><td>Run the 38 kHz Dazzler flood for <code>ms</code> milliseconds (defaults to 5000 if 0)</td></tr>
  <tr><td><code>ir ls</code></td><td>List the <code>.ir</code> files in <code>/evil/ir</code> with sizes</td></tr>
  <tr><td><code>ir add &lt;name&gt;</code></td><td>Receive a <code>.ir</code> file over serial into <code>/evil/ir/&lt;name&gt;.ir</code> - send the lines, finish with a line that is just <code>EOF</code> (15 s idle timeout)</td></tr>
  <tr><td><code>ir help</code></td><td>Print the command list</td></tr>
</table>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li><b>Drive your own TV off the keyboard:</b> open <code>Type &amp; send</code>, pick <code>Samsung32</code>,
      type the address and command, aim the top edge at the set, press <code>ENTER</code> (3 bursts go out).</li>
  <li><b>Load a Flipper dump:</b> over serial run <code>ir add mytv</code>, paste the lines of a Flipper
      <code>.ir</code> export, then a line with only <code>EOF</code>. It lands as <code>/evil/ir/mytv.ir</code>.
      Now <code>Browse .ir files</code> &rarr; <code>mytv.ir</code> &rarr; pick a signal and fire it.</li>
  <li><b>TV-B-Gone:</b> drop a <code>tvbgone.ir</code> into <code>/evil/ir</code> (or push it with <code>ir add
      tvbgone</code>), then run the <code>TV-B-Gone</code> menu entry to blast every code with a progress bar.</li>
  <li><b>Quick one-shot from a console:</b> <code>ir nec 00 0C</code> or <code>ir sirc 15 01 12</code> or
      <code>ir raw 9000 4500 560 560 560 1690 ...</code>.</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>LED pin</td><td>GPIO 44 (Cardputer built-in IR LED), in the ESP32-S3 <code>out1</code> register bank</td></tr>
  <tr><td>Carrier</td><td>38 kHz default, 40 kHz for SIRC / Pioneer, 36 kHz for RC5 / RC5X / RC6 (clamped 30 - 56 kHz)</td></tr>
  <tr><td>Keying</td><td>Direct <code>GPIO.out1_w1ts</code> / <code>out1_w1tc</code> register bit-bang (LEDC does not reliably radiate this LED)</td></tr>
  <tr><td>Half-period</td><td><code>500000 / hz</code> µs (~13 µs at 38 kHz)</td></tr>
  <tr><td>Type &amp; send</td><td>3 bursts per press, 40 ms apart</td></tr>
  <tr><td>Raw buffer</td><td>Up to 512 mark/space edges per signal</td></tr>
  <tr><td>Files</td><td>Flipper <code>.ir</code> in <code>/evil/ir</code>; TV-B-Gone reads <code>/evil/ir/tvbgone.ir</code></td></tr>
  <tr><td>Direction</td><td>Transmit only - no IR receiver hardware, so no capture / learn</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>TX only.</b> There is no learn/capture - import codes as Flipper <code>.ir</code> files or type them.</li>
  <li><b><code>ir sirc</code> takes the command first</b> (<code>ir sirc &lt;cmd&gt; &lt;addr&gt;</code>), unlike
      the NEC-family commands which take the address first.</li>
  <li><b>TV-B-Gone plays a file, <code>ir power</code> plays an embedded table.</b> If the <code>TV-B-Gone</code>
      menu entry reports "no tvbgone.ir on SD", push one with <code>ir add tvbgone</code>.</li>
  <li><b><code>ir freq</code> only affects <code>ir raw</code></b> - the named protocol encoders set their own
      carrier each time they run.</li>
  <li><b>Range is modest</b> (a single onboard LED). Aim the <b>top edge</b> of the Cardputer at the receiver and
      get reasonably close.</li>
  <li>The Dazzler and power blast are indiscriminate - they hit anything in the beam.</li>
</ul>
