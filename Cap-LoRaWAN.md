<div align="center">
  <h1>🛰️ Cap LoRaWAN (SX1262)</h1>
  <p>
    A <strong>passive, receive-only</strong> LoRaWAN sniffer on the <strong>Semtech SX1262</strong> Cap HAT.<br/>
    Receives LoRa packets on the public LoRaWAN PHY and decodes the LoRaWAN MAC layer, no keys required.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
  Cap LoRa-1262 HAT (SX1262)
      |
      v
  1. LISTEN   on a LoRaWAN channel (EU868, BW125, sync word 0x34)
      |
      v
  2. DECODE   the MAC layer of each frame:
       - MHDR          message type + direction (uplink / downlink)
       - Join-request  JoinEUI / DevEUI / DevNonce
       - Data frame    DevAddr / FCtrl / FCnt / FPort / lengths / MIC
      |
      v
  3. SHOW     live on screen + log every frame to SD
</pre>
</div>

<p><i>In plain words: it quietly listens to the LoRa radio used by IoT sensors and reads the
"envelope" of each message (who sent it, counters, ports) without decrypting the contents. It only
receives, it never transmits.</i></p>

<hr/>

<h2>🎯 How It Works</h2>
<p>
<b>LoRaWAN</b> is the long-range, low-power protocol behind a huge number of IoT sensors (meters, trackers,
environmental probes). End devices transmit small <b>LoRa</b> packets that a gateway forwards to a network
server. Cap LoRaWAN turns the Cardputer into a <b>passive listener</b> on that radio: it configures the
SX1262 for the <b>public</b> LoRaWAN PHY (sync word <code>0x34</code>) on an EU868 channel and parses the
LoRaWAN MAC header of everything it hears.<br/><br/>
No session keys are needed for this: the <b>MAC-layer metadata</b> (who is talking, frame counters, ports,
direction) is sent in the clear, even though the application payload is encrypted. That metadata alone is
useful for presence detection, traffic analysis and inventorying the devices on <b>your own</b> network.
This is Phase 1 of the LoRaWAN roadmap: <b>receive and parse</b>. It does not join a network, decrypt
payloads, or transmit anything.
</p>

<blockquote>
<b>Receive only.</b> No transmit, no join, no jamming. Analyze your own devices / your own network only.
</blockquote>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
This module requires the <b>Cap LoRa-1262</b> HAT (Semtech <b>SX1262</b>) for the Cardputer. Without the HAT
the module fails fast on an SPI probe and returns to the menu.
</p>

<hr/>

<h2>📡 What It Decodes</h2>
<p>From each received <code>PHYPayload = MHDR | MACPayload | MIC</code>, passively:</p>
<table>
  <tr><th>Field</th><th>Meaning</th></tr>
  <tr><td><b>MHDR</b></td><td>Message type (Join-request / Join-accept, Unconfirmed / Confirmed Data Up / Down, Rejoin, Proprietary), LoRaWAN major version, inferred direction (uplink / downlink)</td></tr>
  <tr><td><b>Join-request</b></td><td>JoinEUI (AppEUI), DevEUI, DevNonce</td></tr>
  <tr><td><b>Join-accept</b></td><td>Flagged as encrypted (decryption needs the AppKey, which is a later phase)</td></tr>
  <tr><td><b>Data frame</b></td><td>DevAddr, FCtrl (ADR / ADRACKReq / ACK / ClassB-FPending bits), FCnt (16-bit on air), FOptsLen, FPort, FRMPayload length, MIC</td></tr>
  <tr><td><b>FPort == 0</b></td><td>Indicates the payload carries encrypted MAC commands</td></tr>
</table>

<hr/>

<h2>🎛️ Use</h2>
<ol>
  <li>Attach the <b>Cap LoRa-1262</b> HAT.</li>
  <li>Open <b>Cap LoRaWAN</b> from the menu.</li>
  <li>The radio starts listening; received frames are decoded and shown live.</li>
  <li>Captures are logged to the SD card for offline review.</li>
  <li><code>Backspace</code> exits (and frees the radio).</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Radio</td><td>Semtech SX1262 (Cap LoRa-1262), SPI + DIO1 IRQ, DIO2 RF switch, 3.0 V TCXO</td></tr>
  <tr><td>PHY</td><td>Public LoRaWAN, sync word <code>0x34</code>, BW 125 kHz</td></tr>
  <tr><td>Channel plan</td><td>EU868 default (868.1 / 868.3 / 868.5 join channels + CFList channels)</td></tr>
  <tr><td>Spec</td><td>LoRaWAN L2 1.0.x / 1.1 MAC parsing</td></tr>
  <tr><td>Scope</td><td>Receive only. No transmit, no join, no payload decryption (Phase 1)</td></tr>
  <tr><td>RAM</td><td>Nothing allocated at boot; radio objects created on start, freed on exit</td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Cap LoRaWAN is a <b>passive receiver</b>. It never transmits, joins a network, or jams. Even passive radio
reception may be regulated in your jurisdiction. Analyze only devices and networks you own or are
authorized to assess.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>Can it read my sensors' data?</b></h3>
<p>No. The application payload is encrypted with keys only the device and its network server hold. Cap
LoRaWAN decodes the clear-text MAC metadata (DevAddr, counters, ports, direction), not the payload.</p>

<h3><b>Does it catch every frame?</b></h3>
<p>It is a <b>single-channel</b> sniffer: it listens on one LoRaWAN channel at a time. Devices hop across
the channel plan, so you see the frames that land on the channel you are tuned to. It also only hears
traffic while it is in range of the transmitting device.</p>

<h3><b>Can it join a network or send uplinks?</b></h3>
<p>No. This is a receive-only recon module (Phase 1). Joining, decryption and any transmit are deliberately
out of scope.</p>

<h3><b>Nothing shows up.</b></h3>
<p>Confirm the Cap LoRa-1262 HAT is seated (the module fails fast if the SX1262 is not detected), that you
are within range of a LoRaWAN device, and that your region uses the EU868 plan this build listens on.</p>
