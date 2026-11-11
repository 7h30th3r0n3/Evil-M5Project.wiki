<div align="center">
  <h1>🕸️ PoisonMesh</h1>
  <p>
    A <strong>Meshtastic</strong> LoRa pentest suite for the <strong>Cardputer ADV + Cap LoRa-1262 (Semtech SX1262)</strong>.
    It receives, pollutes and spoofs a live Meshtastic mesh: phantom nodes, GPS poisoning,
    impersonation, text injection and PKI key wiping. Because the public LongFast channel is
    protected only by a <em>well-known</em> PSK, forged NodeInfo / Position / Text packets are
    accepted by real nodes as genuine.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
Cap LoRa-1262 (SX1262) on Cardputer ADV
         │   sync word 0x2B, AES-128-CTR, Meshtastic public PSK
         ▼
[Setup LoRa (RF)]  pick Region + modem Preset (+ channel Slot)
         │         freq = freqStart + BW·(slot-0.5), applied to SX1262
         ▼
[Live Nodes]  passively discover the mesh - RX only, builds NodeDB
         │
         ▼
[Attack mode]  flood / grow / rename / move / impersonate / PKI poison
         │
         ▼
Forged Meshtastic protobuf packets TX on the public channel hash
</pre>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
<b>Authorized and lab use only.</b> PoisonMesh is an <b>active LoRa attack</b> tool: it transmits
forged traffic into live Meshtastic networks. Polluting a node database, relocating or renaming
nodes, impersonating senders, injecting text or wiping a node's public key will disrupt meshes you
do not own, which is illegal in most jurisdictions, and LoRa transmission itself is regulated. Run
it <b>only</b> against your own hardware or a network you have explicit written permission to test.
This is a proof of concept by Teno. Every mode here is a deliberate injection - there is no jamming.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
This module needs the <b>Cap LoRa-1262</b> HAT (Semtech <b>SX1262</b>) on a <b>Cardputer ADV</b>.
The SX1262 is driven through RadioLib over SPI; the built-in Cardputer Wi-Fi radio is not used.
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
PoisonMesh transmits with LoRa <b>sync word 0x2B</b> (the Meshtastic sync word). The radio layer is
shared with <a href="PoisonCore">PoisonCore</a>, which uses the private sync word <b>0x12</b> instead,
so the two suites never talk to each other's mesh. On entry the firmware does a fast register probe
of the SX1262 (reading the LoRaSyncWord register) so a missing HAT is detected instantly instead of
hanging on a 5-10 s RadioLib reset timeout. The SX1262 object is created on entering the menu and
released on exit, so it never clashes with the other LoRa layer that shares the same pins.
</p>

<hr/>

<h2>🎯 How It Works</h2>
<p>
<b>Meshtastic</b> is a LoRa mesh messaging protocol. Nodes announce themselves (<b>NodeInfo</b>),
share GPS <b>Position</b>, and exchange <b>Text</b> over channels. The default public channel
("LongFast") is "encrypted" with a <b>PSK that ships in the source and is identical on every device
worldwide</b>. PoisonMesh hard-codes that key and rebuilds the Meshtastic wire format by hand:
</p>
<ul>
  <li>a <b>16-byte packet header</b> (little-endian): <code>to</code>, <code>from</code>,
      <code>id</code>, <code>flags</code> (hop limit + want-ack), <code>channel</code> hash,
      <code>next_hop</code>, <code>relay_node</code>;</li>
  <li>a <b>manual protobuf</b> Data message carrying a <code>portnum</code> and the encrypted payload
      (NodeInfo = 4, Position = 3, Text = 1, Waypoint = 250);</li>
  <li>the payload is encrypted with <b>AES-128-CTR</b> under the public PSK, with the nonce built from
      the packet <code>id</code> and the <code>from</code> node id - exactly as a genuine node does.</li>
</ul>
<p>
The <b>channel hash</b> byte must match what receivers expect for the selected modem preset, so each
preset carries its verified hash (LongFast = <code>0x08</code>). Because the PSK is public and the
hash is reproduced, forged NodeInfo, Position and Text packets decrypt cleanly on real nodes and are
accepted as authentic. From there the suite pollutes the node database with phantoms, relocates and
renames existing nodes, injects chat as any sender, and abuses the key exchange.
</p>
<p>
The <b>PKI Poison</b> mode exploits <b>CVE-2025-55293</b>: Meshtastic trusts the public key carried in
a NodeInfo, so re-broadcasting a target's NodeInfo with an <b>all-zero 32-byte public key</b>
overwrites the stored key, breaking PKI (encrypted DMs / signatures) for that node and opening the
door to identity spoofing. The suite also carries the amplification primitive behind
<b>CVE-2024-51500</b> (a broadcast text packet forged from the broadcast address with a maxed hop
limit, which real nodes re-flood) - this is referenced on the About screen as the LoRa
amplification / DoS class. A lazy 32-slot node database is allocated on entry and freed on exit, so
the suite uses zero RAM while it is closed.
</p>

<hr/>

<h2>🧩 Modes</h2>

<h3>📡 Live Nodes (RX only)</h3>
<p>
Passive, real-time list of every Meshtastic node heard on the mesh. For each node it decrypts and
parses NodeInfo / Position and shows the long name, RSSI, age in seconds, and a <code>G</code> flag
when a GPS position has been seen. Pure receive - no injection. Scroll with <code>;</code>/<code>.</code>,
leave with <code>Enter</code> or <code>Backspace</code>. Up to 32 nodes are tracked (oldest evicted).
</p>

<h3>🌊 Flood Nodes</h3>
<p>
Mass injection of <b>phantom nodes</b> to pollute the mesh node database. Each packet is a fresh
NodeInfo with a random id, a <code>Node-XXXX</code> name, a random hardware model and a random GPS
position. You pick a <b>node count</b> (default 50, range 1-1000) and a <b>duration</b> in seconds
(a minimum is computed from the preset's air time, up to 600 s). Inter-packet delay scales with the
modem preset (400 ms for the fast presets up to 1500 ms for VeryLongSlow). A live counter shows
<code>Sent: n / total</code>; <code>Backspace</code> stops.
</p>

<h3>🌱 MeshGrow (toggle)</h3>
<p>
Slow, continuous version of Flood Nodes. Toggle ON/OFF with <code>Enter</code>; while active it
injects <b>one new phantom node every 10 seconds</b> - a NodeInfo plus a matching Position at a random
worldwide GPS coordinate. A running <code>Nodes</code> count is shown. Designed to make a mesh database
quietly swell over time rather than flood it in a burst.
</p>

<h3>✏️ Namechange</h3>
<p>
Rename an existing node. You select a target from the live NodeDB, type a new <b>long name</b> and
<b>short name</b>, choose a <b>board / hardware model</b> (from the 12 known Meshtastic HW ids, or
random), and set a <b>duration</b> (default 30 s, 5-300). The suite then repeatedly re-broadcasts a
NodeInfo under the <b>target's own node id</b> with your chosen name and board, so the forged identity
overwrites the real one in every receiver's database.
</p>

<h3>🌍 Position Poison</h3>
<p>
Relocate a target node to a preset destination. Select the target, then pick a destination from four
built-in coordinates - <b>Islas Malvinas</b>, <b>Egipto</b>, <b>Australia</b> or <b>Roma</b> - and a
duration (default 30 s, 5-300). Position packets forged under the target's id continuously report the
fake GPS fix, moving the node's pin on every other operator's map.
</p>

<h3>🧭 Mesh Move (toggle)</h3>
<p>
Automated, mesh-wide Position Poison. Toggle ON with <code>Enter</code>; it waits <b>60 s</b> to let
the NodeDB fill, then every <b>30 s</b> relocates <b>each discovered node in turn</b>, renaming every
one to "Moved" / "MOV" and cycling it through the four destination coordinates. The display shows the
current node and a running attack counter.
</p>

<h3>💬 Mesh Impersonator</h3>
<p>
Impersonate one node to inject chat. Select a target, type a <b>message</b> (up to 200 chars) and a
<b>repeat count</b> (1-100). Each repeat is a Text packet forged under the target's node id, spaced
about 500 ms apart, so the message appears in the mesh as if that node sent it. <code>Backspace</code>
aborts mid-run.
</p>

<h3>🔑 PKI Poison - CVE-2025-55293</h3>
<p>
Wipe a target node's stored public key. Select the target and a duration (default 30 s, 5-300); the
suite repeatedly re-broadcasts the target's NodeInfo with an <b>all-zero 32-byte public key</b>. On
receivers that trust the advertised key, this clears the node's PKI material, breaking encrypted
direct messages and signature verification for that node and enabling downstream identity spoofing.
</p>

<h3>🗣️ ChattyMesh (toggle)</h3>
<p>
Continuous random impersonation. Toggle ON/OFF; while active it picks a <b>random node</b> from the
NodeDB every <b>2-6 seconds</b> and sends a random text string (8-64 characters) forged under that
node's id. It needs at least one discovered node to fire. Useful for sustained background chatter
that looks like it comes from many different real participants.
</p>

<h3>👻 GhostMesh</h3>
<p>
A <b>persistent phantom identity</b> for the whole session. On first entry it mints an <b>X25519
keypair</b>, derives the node id from a CRC-32 of the public key, and lets you name it (long + short).
That identity is kept for the rest of the session, so from a small menu you can <b>Send message</b>
(Text packet from the ghost) or <b>Re-announce node</b> (NodeInfo with the ghost's real public key, so
it looks like a legitimate PKI-capable node). Unlike the other impersonation modes, GhostMesh spoofs
<em>as itself</em>, a stable fake node rather than a hijacked real one.
</p>

<h3>📻 Setup LoRa (RF)</h3>
<p>
Region + modem preset + channel slot selector (see <b>RF Config</b> below). <b>Attacks are blocked
until a preset is confirmed here</b> with <code>Enter</code>, which derives the frequency, applies it
to the SX1262 and marks the session configured.
</p>

<h3>ℹ️ About PoisonMesh</h3>
<p>
Proof-of-concept credits, hardware (Cardputer ADV + Cap LoRa-1262, SX1262, 850-960 MHz) and the
referenced advisories: <b>CVE-2024-51500</b> (LoRa amplification / DoS) and <b>CVE-2025-55293</b>
(PKI key poisoning).
</p>

<hr/>

<h2>📻 RF Config</h2>
<p>
The <b>Setup LoRa (RF)</b> screen edits three fields with <code>;</code>/<code>.</code> to move and
<code>,</code>/<code>/</code> to change value: <b>Region</b>, <b>Preset</b> and channel <b>Slot</b>.
The transmit frequency is computed from them as
<code>freqStart + BW·(slot - 0.5)</code>, exactly matching how a Meshtastic node picks its slot inside
the regional band, and the derived frequency + SF + BW + CR + TX power are shown live before you
confirm. Default on entry is Region <b>US</b>, Preset <b>LongFast</b>, Slot <b>20</b>.
</p>

<h3>Modem presets (9)</h3>
<table>
  <tr><th>Preset</th><th>BW</th><th>SF</th><th>CR</th><th>Channel hash</th></tr>
  <tr><td>ShortTurbo</td><td>500 kHz</td><td>SF7</td><td>4/5</td><td>0x0E</td></tr>
  <tr><td>ShortFast</td><td>250 kHz</td><td>SF7</td><td>4/5</td><td>0x70</td></tr>
  <tr><td>ShortSlow</td><td>250 kHz</td><td>SF8</td><td>4/6</td><td>0x77</td></tr>
  <tr><td>MediumFast</td><td>250 kHz</td><td>SF9</td><td>4/7</td><td>0x1F</td></tr>
  <tr><td>MediumSlow</td><td>250 kHz</td><td>SF10</td><td>4/7</td><td>0x18</td></tr>
  <tr><td><b>LongFast (default)</b></td><td>250 kHz</td><td>SF11</td><td>4/8</td><td>0x08</td></tr>
  <tr><td>LongModerate</td><td>125 kHz</td><td>SF11</td><td>4/8</td><td>0x09</td></tr>
  <tr><td>LongSlow</td><td>125 kHz</td><td>SF12</td><td>4/8</td><td>0x0F</td></tr>
  <tr><td>VeryLongSlow</td><td>62.5 kHz</td><td>SF12</td><td>4/8</td><td>0x37</td></tr>
</table>

<h3>Regions (16)</h3>
<table>
  <tr><th>Region</th><th>Band</th><th>Max TX</th></tr>
  <tr><td>US</td><td>902 - 928 MHz</td><td>30 dBm</td></tr>
  <tr><td>EU_868</td><td>869.4 - 869.65 MHz</td><td>16 dBm</td></tr>
  <tr><td>EU_433</td><td>433 - 434 MHz</td><td>12 dBm</td></tr>
  <tr><td>ANZ</td><td>915 - 928 MHz</td><td>30 dBm</td></tr>
  <tr><td>RU</td><td>868.7 - 869.2 MHz</td><td>20 dBm</td></tr>
  <tr><td>KR</td><td>920 - 923 MHz</td><td>23 dBm</td></tr>
  <tr><td>TW</td><td>920 - 925 MHz</td><td>30 dBm</td></tr>
  <tr><td>IN</td><td>865 - 867 MHz</td><td>30 dBm</td></tr>
  <tr><td>NZ_865</td><td>864 - 868 MHz</td><td>36 dBm</td></tr>
  <tr><td>TH</td><td>920 - 925 MHz</td><td>16 dBm</td></tr>
  <tr><td>UA_868</td><td>868 - 868.6 MHz</td><td>14 dBm</td></tr>
  <tr><td>UA_433</td><td>433 - 434 MHz</td><td>12 dBm</td></tr>
  <tr><td>MY_919</td><td>919 - 924 MHz</td><td>20 dBm</td></tr>
  <tr><td>MY_433</td><td>433 - 434 MHz</td><td>12 dBm</td></tr>
  <tr><td>SG_923</td><td>917 - 925 MHz</td><td>16 dBm</td></tr>
  <tr><td>JP</td><td>920.8 - 927.8 MHz</td><td>16 dBm</td></tr>
</table>
<p>
The region's max power is the TX power applied to the SX1262, clamped to the chip ceiling of
<b>22 dBm</b>. Fixed radio parameters: preamble 16 symbols, TCXO 1.6 V, CRC enabled, DIO2 as RF
switch, current limit 140 mA.
</p>

<hr/>

<h2>⌨️ On-device Controls</h2>
<table>
  <tr><th>Context</th><th>Keys</th><th>Action</th></tr>
  <tr><td>Catalog</td><td><code>;</code> / <code>.</code></td><td>Move selection</td></tr>
  <tr><td>Catalog</td><td><code>Enter</code></td><td>Open mode / detail card</td></tr>
  <tr><td>Catalog</td><td><code>Backspace</code></td><td>Exit PoisonMesh (releases the SX1262)</td></tr>
  <tr><td>Setup LoRa (RF)</td><td><code>;</code> / <code>.</code></td><td>Move field (Region / Preset / Slot)</td></tr>
  <tr><td>Setup LoRa (RF)</td><td><code>,</code> / <code>/</code></td><td>Change value</td></tr>
  <tr><td>Setup LoRa (RF)</td><td><code>Enter</code></td><td>Save + apply (unlocks attacks)</td></tr>
  <tr><td>Node / dest / board picker</td><td><code>;</code> / <code>.</code></td><td>Scroll list</td></tr>
  <tr><td>Node / dest / board picker</td><td><code>Enter</code></td><td>Select</td></tr>
  <tr><td>Number input</td><td><code>;</code> / <code>.</code></td><td>+1 / -1</td></tr>
  <tr><td>Number input</td><td><code>,</code> / <code>/</code></td><td>-10 / +10</td></tr>
  <tr><td>Number input</td><td><code>Enter</code> / <code>Backspace</code></td><td>Confirm / cancel</td></tr>
  <tr><td>Text input</td><td>keyboard</td><td>Type; <code>Backspace</code> deletes, empty = cancel; <code>Enter</code> OK</td></tr>
  <tr><td>Toggle modes</td><td><code>Enter</code></td><td>Start / stop (MeshGrow, Mesh Move, ChattyMesh)</td></tr>
  <tr><td>Any attack</td><td><code>Backspace</code></td><td>Stop / back</td></tr>
  <tr><td>Live Nodes</td><td><code>;</code> / <code>.</code></td><td>Scroll; <code>Enter</code>/<code>Backspace</code> exit</td></tr>
</table>
<p>PoisonMesh is driven entirely on-device - there is no serial / console command set for this module.</p>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>Configure RF first.</b> Every attack is gated behind a confirmed preset in Setup LoRa (RF);
      until then you get "Configure Setup LoRa (RF) first".</li>
  <li><b>Live Nodes / recon is receive-only.</b> It never transmits. All the other modes inject forged
      packets - that is the active attack half of the suite.</li>
  <li><b>Target modes need discovered nodes.</b> Namechange, Position Poison, Mesh Move, Mesh
      Impersonator, PKI Poison and ChattyMesh operate on the NodeDB, so let Live Nodes populate it
      first. The picker keeps listening while open.</li>
  <li><b>Channel hash must match the preset.</b> Forged packets only land on the public channel that
      corresponds to the selected modem preset (LongFast = 0x08); a mismatched preset means receivers
      silently drop your traffic.</li>
  <li><b>Public PSK only.</b> The suite operates on the default public channel. Private channels with a
      custom PSK are not targeted - their key is not public.</li>
  <li><b>No jamming.</b> Everything is a legitimate-looking injection; there is no RF jamming or
      denial by interference.</li>
  <li><b>RAM is lazy.</b> The 32-node database is allocated on entering the menu and freed on exit.</li>
</ul>

<hr/>

<h2>🔗 Related</h2>
<p>
Sibling suite: <a href="PoisonCore">PoisonCore</a> (MeshCore / Ed25519). For LoRaWAN rather than mesh
protocols, see <a href="Cap-LoRaWAN">Cap LoRaWAN</a>.
</p>

<hr/>

<h2>🙌 Credits</h2>
<p>
PoisonMesh and PoisonCore are the work of <a href="https://github.com/TenoTrash">TenoTrash</a>, contributed to Evil-M5Project via <a href="https://github.com/7h30th3r0n3/Evil-M5Project/pull/136">PR #136</a>. Original project: <a href="https://github.com/TenoTrash/PoisonMesh">TenoTrash/PoisonMesh</a>.
</p>
