<div align="center">
  <h1>📡 PoisonCore</h1>
  <p>A MeshCore LoRa pentest suite for Cardputer ADV + Cap LoRa-1262 (SX1262), sibling of PoisonMesh. It floods adverts, spins up Sybil identities, spoofs senders on the Public channel and replays messages (GHSA draft: unauthenticated sender identity + weak replay).</p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>Authorized and lab use only. PoisonCore injects forged MeshCore traffic: advert floods, spoofed Public channel messages, Sybil swarms and message replay will disrupt meshes you do not own, which is illegal in most places. Only run it against your own hardware or a network you have explicit written permission to test. This is a proof of concept by Teno.</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
SX1262 LoRa (Cap LoRa-1262 on Cardputer ADV)
         │
         ▼
[Config RF]  confirm preset / freq / BW / SF / CR / TxPwr
         │
         ▼
[Recon / Sniffer]  passively map adverts and nodes (RX only)
         │
         ▼
[Attack mode]  advert flood / spoof / swarm / replay ...
         │
         ▼
Forged MeshCore packets TX on the Public channel
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>MeshCore is a LoRa mesh protocol built around signed adverts (node announcements) and a shared Public channel for group text (GRP_TXT) and direct messages. Identities are Ed25519 keypairs, and channel traffic is protected with AES-128-ECB plus an HMAC-SHA256 tag (here ported to mbedtls). The weakness PoisonCore abuses is that the sender name carried in a GRP_TXT message is an unauthenticated string: nothing binds it to the signing identity, so any sender name can be spoofed on the Public channel.</p>
<p>On top of that, generating a fresh Ed25519 keypair is free, so an attacker can mint unlimited Sybil identities, and the replay protection is weak enough that re-sending a captured message with a fresh timestamp slips past the dedup check. The About screen frames this as a GHSA draft covering unauthenticated sender identity plus weak replay (CWE-345 / 290 / 294). A lazy node table and DM ring buffer are allocated on entry and freed on exit.</p>

<hr/>

<h2>🧩 Modes</h2>
<ul>
  <li><b>Announce Flood</b> - Flood MeshCore adverts, either in Refresh mode (own identity, incrementing timestamp) or Sybil mode (a new identity per advert).</li>
  <li><b>Channel / DM Spoof</b> - Post on the Public channel as any spoofed sender name, or DM a sniffed node, abusing the unauthenticated GRP_TXT sender string.</li>
  <li><b>CoreImpersonator</b> - Spoof a sender name on the Public channel, taken from a sniffed node or typed by hand.</li>
  <li><b>GhostSwarm (auto)</b> - Churn of ephemeral identities: announce plus a few channel messages, then regenerate the identity and repeat.</li>
  <li><b>DarkMirror (auto)</b> - Listen for Public channel GRP_TXT messages, then replay them with a live timestamp (skips MeshCore dedup).</li>
  <li><b>Regen Identity</b> - Generate a fresh Ed25519 keypair and name (reset) for cost-free Sybil identities.</li>
  <li><b>Recon / Sniffer</b> - Passive real-time RX: list every advert / node heard (prefix, type C/R/M, name, RSSI, age). Scroll with ; and . Receive only.</li>
  <li><b>Config RF</b> - Review and edit the radio parameters before any TX (see RF Config below).</li>
  <li><b>About PoisonCore</b> - PoC credits, hardware, sync word and the GHSA draft / CWE references.</li>
</ul>

<hr/>

<h2>📻 RF Config</h2>
<p>The <b>Config RF</b> screen exposes six editable fields: Preset, Freq, BW, SF, CR and TxPwr, which must be reviewed before any transmission (attacks are blocked until a preset is confirmed). Choosing a preset loads its frequency, bandwidth, spreading factor and coding rate, and each field can then be tuned by hand.</p>
<p>Built-in presets are AU 915 (915.8 MHz, 250 kHz BW, SF10, CR5), EU 869 (869.618 MHz, 62.5 kHz, SF8, CR5), US 906 (906.875 MHz, 250 kHz, SF10, CR5) and Custom (starts from AU 915). Frequency steps in 0.1 MHz, bandwidth cycles through 62.5 / 125 / 250 / 500 kHz, SF ranges 7-12 and CR ranges 5-8. PoisonCore transmits with LoRa sync word 0x12. Hardware: Cardputer ADV + Cap LoRa-1262 (SX1262).</p>


<hr/>

<h2>🙌 Credits</h2>
<p>
PoisonMesh and PoisonCore are the work of <a href="https://github.com/TenoTrash">TenoTrash</a>, contributed to Evil-M5Project via <a href="https://github.com/7h30th3r0n3/Evil-M5Project/pull/136">PR #136</a>. Original project: <a href="https://github.com/TenoTrash/PoisonMesh">TenoTrash/PoisonMesh</a>.
</p>
