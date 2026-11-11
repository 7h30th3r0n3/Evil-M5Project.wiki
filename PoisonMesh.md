<div align="center">
  <h1>🕸️ PoisonMesh</h1>
  <p>A Meshtastic LoRa pentest suite for Cardputer ADV + Cap LoRa-1262 (SX1262). It receives, pollutes and spoofs a Meshtastic mesh: phantom nodes, position poisoning, impersonation and PKI key wiping (CVE-2025-55293).</p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>Authorized and lab use only. PoisonMesh injects forged traffic into live Meshtastic networks: polluting a node database, relocating nodes, impersonating senders or wiping a node's public key will disrupt meshes you do not own, which is illegal in most places. Only run it against your own hardware or a network you have explicit written permission to test. This is a proof of concept by Teno.</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
SX1262 LoRa (Cap LoRa-1262 on Cardputer ADV)
         │
         ▼
[Setup LoRa (RF)]  pick region + modem preset
         │         (frequency derived, applied to SX1262)
         ▼
[Live Nodes]  passively discover the mesh (RX only)
         │
         ▼
[Attack mode]  flood / move / impersonate / PKI poison ...
         │
         ▼
Forged Meshtastic packets TX on the public channel
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>Meshtastic is a LoRa mesh protocol where nodes announce themselves (NodeInfo), share GPS position, and exchange text over a shared public channel protected only by a well-known default PSK. PoisonMesh encodes valid Meshtastic protobuf packets and transmits them on the SX1262 using the channel hash derived from the selected modem preset (for example LongFast = 0x08) and the default public key. Because the public channel's PSK is public, forged NodeInfo, Position and TextMessage packets are accepted by real nodes as genuine.</p>
<p>From there the suite pollutes the node database with phantom entries, relocates or renames existing nodes, impersonates senders, and abuses the key exchange. The PKI Poison mode exploits CVE-2025-55293: by wiping a target node's stored public key it breaks PKI for that node and opens the door to identity spoofing. The About screen also references CVE-2024-51500 (LoRa amplification / DoS). A lazy node database is allocated on entry and freed on exit so RAM is only used while the suite is open.</p>

<hr/>

<h2>🧩 Modes</h2>
<ul>
  <li><b>Live Nodes</b> - Passive real-time list of Meshtastic nodes heard on the mesh (name, RSSI, age, GPS flag). Receive only, no injection.</li>
  <li><b>Flood Nodes</b> - Mass injection of phantom nodes with random names and hardware ids to pollute the mesh node database.</li>
  <li><b>MeshGrow</b> - Periodic injection of nodes at random GPS positions. Toggle ON / OFF.</li>
  <li><b>Namechange</b> - Rename an existing node, choosing an arbitrary board / hardware model.</li>
  <li><b>Position Poison</b> - Relocate a target node to a preset destination (Malvinas, Egypt, Australia, Rome).</li>
  <li><b>Mesh Move</b> - Auto-relocate every discovered node, renaming each one as "Moved".</li>
  <li><b>Mesh Impersonator</b> - Impersonate a node to send text messages, with an optional repeat count.</li>
  <li><b>PKI Poison</b> - CVE-2025-55293: wipe a target node's stored public key, breaking PKI and enabling identity spoofing.</li>
  <li><b>ChattyMesh</b> - Continuous impersonation of random nodes with random text. Toggle ON / OFF, random 2-6 s delay between messages.</li>
  <li><b>GhostMesh</b> - Persistent phantom node (manual name + X25519 key derived from the node id) used to spoof messages for the whole session.</li>
  <li><b>Setup LoRa (RF)</b> - Select LoRa region and modem preset (see RF Config below).</li>
  <li><b>About PoisonMesh</b> - PoC credits, hardware, and the referenced CVEs.</li>
</ul>

<hr/>

<h2>📻 RF Config</h2>
<p>The <b>Setup LoRa (RF)</b> screen sets two fields, region and modem preset, plus a channel slot. The channel frequency is derived from region + preset (and slot) and applied to the SX1262; attacks are blocked until a preset is confirmed here.</p>
<p>Regions range from US (902-928 MHz) through EU_868, EU_433, ANZ, RU, KR, TW, IN, NZ_865, TH, UA_868, UA_433, MY_919, MY_433, SG_923 to JP, each with its own band and max power. Presets go from ShortTurbo (500 kHz BW, SF7) through MediumFast, LongFast (250 kHz, SF11, default) to VeryLongSlow (62.5 kHz, SF12), each setting bandwidth, spreading factor and coding rate. Each preset carries the matching Meshtastic channel hash (LongFast = 0x08) so forged packets land on the correct public channel. PoisonMesh transmits with LoRa sync word 0x2B. Hardware: Cardputer ADV + Cap LoRa-1262 (SX1262, 850-960 MHz).</p>


<hr/>

<h2>🙌 Credits</h2>
<p>
PoisonMesh and PoisonCore are the work of <a href="https://github.com/TenoTrash">TenoTrash</a>, contributed to Evil-M5Project via <a href="https://github.com/7h30th3r0n3/Evil-M5Project/pull/136">PR #136</a>. Original project: <a href="https://github.com/TenoTrash/PoisonMesh">TenoTrash/PoisonMesh</a>.
</p>
