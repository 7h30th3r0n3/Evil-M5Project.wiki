<div align="center">
  <h1>📡 PoisonCore</h1>
  <p>
    A <strong>MeshCore</strong> LoRa pentest suite for the <strong>Cardputer ADV + Cap LoRa-1262
    (Semtech SX1262)</strong>, the sibling of <a href="PoisonMesh">PoisonMesh</a>. It floods signed
    adverts, spins up unlimited Ed25519 Sybil identities, spoofs any sender name on the Public channel,
    DMs sniffed nodes and replays captured messages. Built on a MeshCore stack reimplemented with
    Ed25519 + AES-128 + HMAC-SHA256 over mbedtls.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
Cap LoRa-1262 (SX1262) on Cardputer ADV
         │   sync word 0x12 (private), Ed25519 ident, AES-128-ECB + HMAC
         ▼
[Config RF]  confirm Preset / Freq / BW / SF / CR / TxPwr
         │
         ▼
[Recon / Sniffer]  passively map adverts + nodes (RX only)
         │
         ▼
[Attack mode]  advert flood / channel+DM spoof / Sybil swarm / replay
         │
         ▼
Forged MeshCore packets TX on the Public channel
</pre>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
<b>Authorized and lab use only.</b> PoisonCore is an <b>active LoRa attack</b> tool: advert floods,
spoofed Public-channel messages, Sybil swarms and message replay inject forged MeshCore traffic and
will disrupt meshes you do not own, which is illegal in most jurisdictions, and LoRa transmission
itself is regulated. Run it <b>only</b> against your own hardware or a network you have explicit
written permission to test. This is a proof of concept by Teno. Recon / Sniffer is the only
receive-only mode; everything else transmits.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
This module needs the <b>Cap LoRa-1262</b> HAT (Semtech <b>SX1262</b>) on a <b>Cardputer ADV</b>,
driven through RadioLib over SPI. Same pinout as its sibling:
</p>
<table>
  <tr><th>Signal</th><th>GPIO</th><th>Function</th></tr>
  <tr><td>SCK</td><td>40</td><td>SPI clock</td></tr>
  <tr><td>MOSI</td><td>14</td><td>SPI MOSI</td></tr>
  <tr><td>MISO</td><td>39</td><td>SPI MISO</td></tr>
  <tr><td>NSS</td><td>5</td><td>SPI chip select</td></tr>
  <tr><td>RST</td><td>3</td><td>Reset</td></tr>
  <tr><td>IRQ / DIO1</td><td>4</td><td>RX/TX done interrupt</td></tr>
  <tr><td>BUSY</td><td>6</td><td>SX1262 busy line</td></tr>
</table>
<p>
PoisonCore transmits with the LoRa <b>private sync word 0x12</b> (RadioLib's
<code>SX126X_SYNC_WORD_PRIVATE</code>), the sync word MeshCore uses - which is why
<a href="PoisonMesh">PoisonMesh</a> (sync word <b>0x2B</b>, Meshtastic) and PoisonCore address
different meshes on the same radio. On entry a fast SX1262 register probe detects a missing HAT
instantly instead of hanging on a RadioLib reset timeout, and the radio object is created / released
around the menu so it does not clash with the other LoRa layer sharing the same pins.
</p>

<hr/>

<h2>🎯 How It Works</h2>
<p>
<b>MeshCore</b> is a LoRa mesh protocol built around <b>signed adverts</b> (node announcements) and a
shared <b>Public channel</b> for group text (<code>GRP_TXT</code>) and direct messages. Identities are
<b>Ed25519</b> keypairs; channel traffic is encrypted with <b>AES-128-ECB</b> and authenticated with a
truncated <b>HMAC-SHA256</b> tag (encrypt-then-MAC). The firmware reproduces the full framing by hand:
</p>
<ul>
  <li>a 1-byte header = <code>(payload_type &lt;&lt; 2) | route_type</code> - ADVERT (0x04),
      GRP_TXT (0x05) or TXT_MSG / DM (0x02), flooded;</li>
  <li><b>Adverts</b> carry the 32-byte public key, a timestamp, a 64-byte Ed25519 signature over the
      key + timestamp + app data, then the app data itself (type flags, optional lat/lon, name);</li>
  <li><b>Group text</b> is <code>channel_hash || HMAC || AES(timestamp + "sender: text")</code> under
      the channel key derived from the Public PSK;</li>
  <li><b>DMs</b> derive a shared secret via Ed25519 key-exchange with the destination's public key, then
      encrypt-then-MAC the body.</li>
</ul>
<p>
The core weakness PoisonCore abuses is that the <b>sender name inside a GRP_TXT message is an
unauthenticated string</b> - nothing cryptographically binds "sender" to the signing identity, so any
name can be spoofed on the Public channel (the Public PSK is a well-known shared value). On top of
that, minting a fresh Ed25519 identity is free, so unlimited <b>Sybil</b> identities can be generated,
and the <b>replay</b> protection is weak: re-sending a captured message with a fresh timestamp slips
past the dedup check. The About screen frames this as a <b>GHSA draft</b> covering unauthenticated
sender identity plus weak replay (<b>CWE-345 / CWE-290 / CWE-294</b>).
</p>
<p>
To make replay and timestamps realistic, PoisonCore keeps a <b>mesh-derived clock</b>: it observes the
timestamps on sniffed adverts and messages and tracks the highest plausible epoch, so forged packets
carry a believable "now". A lazy 32-slot node table and a ~200-entry DM ring buffer are allocated on
entry and freed on exit, keeping ~30 KB out of boot RAM while the suite is closed.
</p>

<hr/>

<h2>🧩 Modes</h2>

<h3>📣 Announce Flood</h3>
<p>
Flood MeshCore adverts at roughly 2 per second (<code>Enter</code> start/stop). Toggle between two
sub-modes with <code>,</code>/<code>/</code> while stopped:
</p>
<ul>
  <li><b>Refresh</b> - re-announce your <em>own</em> identity with an incrementing timestamp, as if one
      node were beaconing hard.</li>
  <li><b>Sybil</b> - mint a <b>brand-new Ed25519 identity for every advert</b>, flooding the mesh with
      unique phantom nodes. This is the cheap-identity abuse that makes MeshCore node lists explode.</li>
</ul>

<h3>💬 Channel / DM Spoof</h3>
<p>
Inject messages two ways (<code>;</code>/<code>.</code> switches target):
</p>
<ul>
  <li><b>Public Channel</b> - post a group-text message as your current node name (the spoofable
      unauthenticated sender string).</li>
  <li><b>DM</b> - pick a sniffed node with <code>,</code>/<code>/</code> and send it an encrypted direct
      message, using an Ed25519 shared secret derived against that node's public key.</li>
</ul>
<p>Press <code>Enter</code> to type and send. DM requires at least one sniffed node (run Recon first).</p>

<h3>🎭 CoreImpersonator</h3>
<p>
Two-phase sender spoofing on the Public channel. <b>Phase 1:</b> choose a sender name, either from the
list of sniffed node names or <code>[ type name manually ]</code>. <b>Phase 2:</b> type the message.
The message is posted as a Public-channel GRP_TXT carrying that spoofed sender string - the cleanest
demonstration of the unauthenticated-identity flaw.
</p>

<h3>🌫️ GhostSwarm (auto)</h3>
<p>
Hands-off <b>identity churn</b>. Toggle ON; each cycle it generates a fresh Ed25519 identity with a
random <code>Node-XXXX</code> name, sends <b>2 adverts</b> (1.5 s apart), then posts <b>2 Public-channel
messages</b> drawn from a small chatter pool at random 5-20 s gaps, then <b>regenerates the identity</b>
and repeats. The screen tracks cycles, adverts sent and messages sent. The result is a mesh that
appears full of short-lived, chatty strangers.
</p>

<h3>🪞 DarkMirror (auto)</h3>
<p>
Automated <b>capture-and-replay</b> of Public-channel traffic. It alternates two 30 s phases:
<b>listen</b> (decrypt and buffer every GRP_TXT it hears into a ring of up to 200 messages) and
<b>replay</b> (re-send buffered messages at random, each with a <b>fresh live timestamp</b> every 5 s).
The new timestamp defeats MeshCore's dedup, so genuine past messages reappear on the channel as if
sent again. Toggle with <code>Enter</code>; the display shows the phase, buffer fill and replay count.
</p>

<h3>♻️ Regen Identity</h3>
<p>
Generate a fresh <b>Ed25519 keypair</b> and node name on demand, resetting the suite's current
identity. Because key generation is free, this is the manual building block behind cost-free Sybil
identities; the resulting public-key prefix is shown.
</p>

<h3>🔍 Recon / Sniffer (RX only)</h3>
<p>
Passive, real-time receive. It parses incoming adverts and lists every node heard: public-key
<b>prefix</b> (first byte), <b>type</b> letter (<code>C</code> chat / <code>R</code> repeater /
<code>M</code> room), <b>name</b>, <b>RSSI</b> and <b>age</b> in seconds. Scroll with
<code>;</code>/<code>.</code>. Up to 32 nodes tracked (least-recently-seen evicted). This is the only
mode that never transmits, and it feeds the target lists of every other mode.
</p>

<h3>📻 Config RF</h3>
<p>
Six-field radio editor that must be confirmed before any TX (see <b>RF Config</b> below).
</p>

<h3>ℹ️ About PoisonCore</h3>
<p>
Proof-of-concept credits, hardware (Cardputer ADV + Cap LoRa-1262, SX1262), the <b>sync word 0x12</b>,
and the GHSA draft / CWE references (unauthenticated sender identity + weak replay,
CWE-345 / 290 / 294).
</p>

<hr/>

<h2>📻 RF Config</h2>
<p>
The <b>Config RF</b> screen exposes <b>six editable fields</b> - <b>Preset</b>, <b>Freq</b>, <b>BW</b>,
<b>SF</b>, <b>CR</b> and <b>TxPwr</b> - and <b>attacks are blocked until it is confirmed</b> with
<code>Enter</code> (which applies the settings and marks the session configured). Move between fields
with <code>;</code>/<code>.</code> and change the highlighted value with <code>,</code>/<code>/</code>.
Choosing a preset loads its frequency, bandwidth, SF and CR, and each field can then be tuned by hand.
</p>

<h3>Built-in presets</h3>
<table>
  <tr><th>Preset</th><th>Freq</th><th>BW</th><th>SF</th><th>CR</th></tr>
  <tr><td><b>AU 915 (default)</b></td><td>915.8 MHz</td><td>250 kHz</td><td>SF10</td><td>4/5</td></tr>
  <tr><td>EU 869</td><td>869.618 MHz</td><td>62.5 kHz</td><td>SF8</td><td>4/5</td></tr>
  <tr><td>US 906</td><td>906.875 MHz</td><td>250 kHz</td><td>SF10</td><td>4/5</td></tr>
  <tr><td>Custom</td><td>starts from AU 915</td><td>-</td><td>-</td><td>-</td></tr>
</table>

<h3>Manual ranges</h3>
<table>
  <tr><th>Field</th><th>Step / range</th></tr>
  <tr><td>Freq</td><td>0.1 MHz steps, clamped 150 - 960 MHz</td></tr>
  <tr><td>BW</td><td>cycles 62.5 / 125 / 250 / 500 kHz</td></tr>
  <tr><td>SF</td><td>SF7 - SF12</td></tr>
  <tr><td>CR</td><td>4/5 - 4/8</td></tr>
  <tr><td>TxPwr</td><td>-9 to +22 dBm (SX1262 ceiling)</td></tr>
</table>
<p>
Fixed radio parameters: sync word <b>0x12</b>, preamble 16 symbols, TCXO 1.6 V, CRC enabled, DIO2 as
RF switch, current limit 140 mA. The Public channel key is derived from the MeshCore Public group PSK
(a well-known base64 value) and its channel hash is taken from SHA-256 of that key.
</p>

<hr/>

<h2>⌨️ On-device Controls</h2>
<table>
  <tr><th>Context</th><th>Keys</th><th>Action</th></tr>
  <tr><td>Catalog</td><td><code>;</code> / <code>.</code></td><td>Move selection</td></tr>
  <tr><td>Catalog</td><td><code>Enter</code></td><td>Open mode / detail card</td></tr>
  <tr><td>Catalog</td><td><code>Backspace</code></td><td>Exit PoisonCore (releases the SX1262)</td></tr>
  <tr><td>Config RF</td><td><code>;</code> / <code>.</code></td><td>Move field</td></tr>
  <tr><td>Config RF</td><td><code>,</code> / <code>/</code></td><td>Change value</td></tr>
  <tr><td>Config RF</td><td><code>Enter</code></td><td>Apply + confirm (unlocks attacks)</td></tr>
  <tr><td>Announce Flood</td><td><code>Enter</code></td><td>Start / stop</td></tr>
  <tr><td>Announce Flood</td><td><code>,</code> / <code>/</code></td><td>Toggle Refresh / Sybil (while stopped)</td></tr>
  <tr><td>Channel / DM Spoof</td><td><code>;</code> / <code>.</code></td><td>Target: Public / DM</td></tr>
  <tr><td>Channel / DM Spoof</td><td><code>,</code> / <code>/</code></td><td>Pick DM victim</td></tr>
  <tr><td>Channel / DM Spoof</td><td><code>Enter</code></td><td>Write + send message</td></tr>
  <tr><td>CoreImpersonator</td><td><code>;</code> / <code>.</code></td><td>Pick sniffed name or "type manually"</td></tr>
  <tr><td>GhostSwarm / DarkMirror</td><td><code>Enter</code></td><td>Start / stop the auto cycle</td></tr>
  <tr><td>Recon / Sniffer</td><td><code>;</code> / <code>.</code></td><td>Scroll node list</td></tr>
  <tr><td>Number input</td><td><code>;</code> <code>.</code> / <code>,</code> <code>/</code></td><td>+1 -1 / -10 +10</td></tr>
  <tr><td>Text input</td><td>keyboard</td><td>Type; <code>Backspace</code> deletes, empty = cancel; <code>Enter</code> OK</td></tr>
  <tr><td>Any mode</td><td><code>Backspace</code></td><td>Stop / back</td></tr>
</table>
<p>PoisonCore is driven entirely on-device - there is no serial / console command set for this module.</p>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>Confirm Config RF first.</b> All attacks are gated behind a confirmed preset; until then you
      get "Configure Config RF first".</li>
  <li><b>Recon is the only receive-only mode.</b> Announce Flood, the spoof modes, GhostSwarm and
      DarkMirror all transmit forged packets.</li>
  <li><b>Sender names are the whole exploit.</b> The Public channel accepts any sender string, so
      CoreImpersonator and Channel Spoof do not need to break any key - they just lie in a field nothing
      verifies.</li>
  <li><b>Identities are free.</b> Regen Identity, Sybil-mode Announce Flood and GhostSwarm all exploit
      that minting an Ed25519 keypair costs nothing, so node lists can be swamped with throwaways.</li>
  <li><b>DarkMirror beats dedup with a fresh timestamp.</b> It replays genuine captured messages with a
      live mesh-clock timestamp, which is exactly why the weak replay protection lets them through.</li>
  <li><b>DM needs a sniffed target.</b> Direct messages derive a shared secret from the victim's public
      key, so you must have seen that node's advert in Recon first.</li>
  <li><b>No jamming.</b> Everything is a legitimate-looking injection; there is no RF jamming.</li>
  <li><b>RAM is lazy.</b> The node table and DM ring buffer are allocated on entry and freed on exit.</li>
</ul>

<hr/>

<h2>🔗 Related</h2>
<p>
Sibling suite: <a href="PoisonMesh">PoisonMesh</a> (Meshtastic, AES-CTR public PSK, CVE-2024-51500 /
CVE-2025-55293). For LoRaWAN rather than mesh protocols, see <a href="Cap-LoRaWAN">Cap LoRaWAN</a>.
</p>

<hr/>

<h2>🙌 Credits</h2>
<p>
PoisonMesh and PoisonCore are the work of <a href="https://github.com/TenoTrash">TenoTrash</a>, contributed to Evil-M5Project via <a href="https://github.com/7h30th3r0n3/Evil-M5Project/pull/136">PR #136</a>. Original project: <a href="https://github.com/TenoTrash/PoisonMesh">TenoTrash/PoisonMesh</a>.
</p>
