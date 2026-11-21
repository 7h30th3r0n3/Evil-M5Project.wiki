<div align="center">
  <h1>🔱 BitChat Poison</h1>
  <p>
    A full <strong>BitChat BLE-mesh client and a protocol-level injection toolbox</strong> in one module. It
    speaks BitChat's binary protocol correctly (14-byte v1 header, 517-byte MTU, Ed25519-signed packets, mesh
    clock sync), so it can sit on a mesh as a real participant - a clean chat tab with scrollback and a peer
    roster, plus a raw debug/monitor tab - and, on the same link, inject public-channel traffic: spam signed
    messages from fresh phantom identities, flood phantom peers, and push images or files from the SD card over
    BitChat's file-transfer protocol. No jamming - injection only, and only on the clear-text public channel.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This is an <b>active protocol injector</b> on a live BLE mesh. It transmits over BLE and is <b>disruptive by
design</b>: it writes signed packets into a peer's GATT characteristic, spoofs phantom senders, and floods the
public channel. The on-device menu is labelled <code>bitchat mesh + poison [authorized]</code>. Only run it on
<b>your own mesh / hardware or with explicit authorization</b>. There is <b>no jamming / RF interference</b> -
this is injection at the protocol layer only, and only on the <b>public (clear-text) channel</b>. BitChat's
private DMs are Noise-XX encrypted and are <b>out of scope</b> (never touched).
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>None extra.</b> It uses the Cardputer's <b>built-in BLE radio</b> (Bluedroid stack). An <b>SD card</b> is
required for the list-driven and file-sending attacks (nick / message lists and images live on it). WiFi is
only used briefly at entry to sync the clock (see below); no HAT.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  Cardputer  &lt;--BLE GATT (service F47B5E2D..., char A1B2C3D4...)--&gt;  BitChat peer (phone / node)

  0. ENTRY    : WiFi up (saved creds) -&gt; NTP sync clock -&gt; WiFi OFF -&gt; BLE init (0 RAM at boot)
                (a valid epoch clock is mandatory: BitChat drops packets older than ~15 min)
  1. SCAN     : active BLE scan for peers advertising the BitChat service UUID
  2. RESOLVE  : briefly connect each peer, trade announces, read its nickname (TLV) for the list
  3a PARTICIPATE (Chat / Node / Monitor):
       Chat   -&gt; join a peer as central, announce a stable identity, send/receive public messages
       Node   -&gt; advertise the service + serve GATT: the phone connects to US
       Monitor-&gt; raw decode of every packet ([PEER]/[MSG]/[RAW]) + optional relay (TTL--)
  3b INJECT (Public Spam / IMG Spam / Send SD file / Image bomb / Grow mesh):
       connect target -&gt; sync clock from its traffic -&gt; announce a FRESH phantom -&gt; transmit
       (each spammed item = a new Ed25519 identity, so the phone sees many senders, not one flooder)
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
BitChat is a BLE mesh: every node both advertises a <b>service</b> (<code>F47B5E2D-4A9E-4C5A-9B3F-8E1D2C3A4B5C</code>,
mainnet) and exposes one read/write/notify <b>characteristic</b> (<code>A1B2C3D4-E5F6-4A5B-8C9D-0E1F2A3B4C5D</code>)
over which it exchanges <b>v1 binary packets</b>. The module negotiates a <b>517-byte MTU</b> on every
connection (the default 23-byte ATT MTU truncates notifies / writes to ~20 bytes and corrupts every packet), then
builds and parses those packets itself.
</p>
<p>
<b>Packet format.</b> A 14-byte big-endian header - <code>version(1)=1 | type(1) | ttl(1) | timestamp(8, epoch
ms) | flags(1) | payloadLen(2)</code> - followed by <code>senderID(8)</code>, an optional <code>recipientID(8)</code>
(flag <code>0x01</code>), the payload, and an optional <code>signature(64)</code> (flag <code>0x02</code>).
Default TTL is <b>7</b>. Signing follows BitChat exactly: the signature is computed over the packet with the
<b>TTL byte zeroed and the signature flag cleared</b> (so relays can decrement TTL without invalidating it),
PKCS#7-padded to the next <b>256 / 512 / 1024 / 2048</b> block; the transmitted packet is sent <b>unpadded</b>
(the receiver re-pads on decode). Large payloads (images) are signed in place to avoid an OOM copy.
</p>
<p>
<b>Phantom identity.</b> Each injected sender is a fresh identity: an <b>Ed25519 signing keypair</b>, a 32-byte
<b>Noise static key</b>, and a <b>senderID = SHA256(noisePublicKey)[:8]</b> (how BitChat derives the peerID). An
<b>announce</b> packet carries a TLV payload - <code>nickname=0x01</code>, <code>noisePublicKey=0x02</code>,
<code>signingPublicKey=0x03</code>, <code>capabilities=0x05</code> - so the peer registers the phantom as a real
node before any message from it is accepted.
</p>
<p>
<b>Clock sync is the keystone.</b> BitChat rejects any packet whose timestamp is stale (&gt; ~15 min), so without
a valid epoch clock <b>every</b> injected packet is silently dropped and the phantom "cardputer" peer never
appears. On menu entry the module brings WiFi up from the saved credentials, runs NTP
(<code>pool.ntp.org</code> / <code>time.google.com</code>), then turns WiFi <b>off</b> and initialises BLE. It
also <b>learns the time from the mesh</b>: it reads the timestamp field out of any received packet and
<code>settimeofday()</code>s to it, so once a peer transmits (someone talks in the app) the clock is set even
with no WiFi. The active-injection paths listen for the target's own traffic to sync before transmitting.
</p>
<p>
<b>Zero RAM at boot.</b> BLE (Bluedroid) needs ~60 KB of heap, which the firmware does not have while WiFi is
up, so <code>BLEDevice::init</code> runs <b>only</b> on entering this menu and is <code>deinit</code>'d on exit;
scan results, clients, servers and message buffers are allocated at runtime and freed on the way out (the Node
mode's advertising / GATT server is explicitly stopped so other BLE modules can start afterwards).
</p>

<hr/>

<h2>📦 What It Does / Attacks</h2>
<p>The menu mixes <b>participation</b> (real client) and <b>injection</b> (poison) modes:</p>
<table>
  <tr><th>Mode</th><th>What it does</th></tr>
  <tr><td><code>Chat (join peer)</code></td><td>Real chat client. Joins a peer as central under a stable identity + chosen nick, announces presence every 20 s (keepalive), shows a clean <code>nick: message</code> view with <b>scrollback</b> (HISTO marker), a <b>peer roster</b>, and sends a LEAVE on exit so you disappear cleanly</td></tr>
  <tr><td><code>Node (discoverable)</code></td><td>Peripheral role: advertises the BitChat service and serves the GATT characteristic, so the <b>phone connects to the Cardputer</b> (no peer to pick). Same chat UI, re-advertises on disconnect</td></tr>
  <tr><td><code>Monitor live</code></td><td>Raw debug tab: decodes every packet to tagged lines (<code>[PEER]</code> announces, <code>[MSG]</code> messages, <code>[RAW]</code> + hex for unknown types) with an rx counter; <code>s</code> sends a public message</td></tr>
  <tr><td><code>Monitor + relay</code></td><td>Same monitor, but <b>relays</b> received packets back out with TTL decremented (mesh forwarding); <code>r</code> toggles relay live</td></tr>
  <tr><td><code>Scan BitChat</code></td><td>Passive recon: active-scans for devices advertising the service UUID and lists them, resolving each real nickname via a brief announce exchange</td></tr>
  <tr><td><code>Public Spam</code></td><td><b>Injection.</b> Floods the public channel with signed messages, a <b>fresh phantom identity per message</b> (announce + message from it), so the phone sees many distinct senders and no anti-flood triggers. Nick and message come from SD <code>.txt</code> lists or single keyboard values; default 50, runs continuously until BKSP</td></tr>
  <tr><td><code>IMG Spam</code></td><td><b>Injection.</b> Loops over a folder of memes/images on the SD card (<code>/evil/bitchat/img</code>, jpg/png/gif, &le; 8 KB) and sends each via BitChat <b>file transfer</b> (type <code>0x22</code>), fresh phantom per image. Sender nick = SD nick list, or a keyboard <b>base</b> name (fixed, or <code>base+random</code> 4-hex suffix per send)</td></tr>
  <tr><td><code>Send SD file</code></td><td><b>Injection.</b> Navigable SD file browser; sends one image/sound file (&le; 8 KB) via file transfer (type <code>0x22</code>), announcing a <code>ghost</code> phantom first. One BLE write if the packet &le; 480 B, else BitChat fragmentation (type <code>0x20</code>)</td></tr>
  <tr><td><code>Image bomb</code></td><td><b>Crash (DoS).</b> Sends a built-in <b>PNG decompression bomb</b>: a 6000&times;6000 1-bit image only ~4.5 KB on the wire that decodes to a <b>144 MB</b> ARGB_8888 bitmap, above Android's 100 MB RecordingCanvas limit. The receiving client decodes it without downscaling and does not catch <code>OutOfMemoryError</code>, so the app crashes. Sent via file transfer (type <code>0x22</code>, fragmented) under a fresh phantom. Payload is baked into the firmware (no SD needed); it stops as soon as the target drops after a send (the crash) and shows "Target crashed"</td></tr>
  <tr><td><code>Grow mesh</code></td><td><b>Injection.</b> Announce-flood: injects phantom <b>peers</b> only (announce, <b>no message</b>), a fresh identity per announce, to populate the target's roster with fake nodes. Names from an SD list or a keyboard base; default 20, continuous until BKSP</td></tr>
</table>
<p>
<b>Note on anti-flood.</b> The spam / grow modes deliberately mint a <b>new identity per item</b> and hold a
single connection (reconnecting only on real failure). This is what defeats BitChat's rate-limiting: the peer
sees a stream of different senders rather than one flooder. Public-channel traffic only - DMs (Noise-XX) are
never attacked.
</p>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p>SD lists are auto-seeded on first run (editable afterwards). The module creates and seeds:</p>
<table>
  <tr><th>Path</th><th>Purpose</th></tr>
  <tr><td><code>/evil/bitchat/nicks/*.txt</code></td><td>Nick / node-name lists (one per line, <code>#</code> = comment). Seeds <code>hackers.txt</code>. Used by Public Spam, IMG Spam, Grow mesh</td></tr>
  <tr><td><code>/evil/bitchat/messages/*.txt</code></td><td>Message lists. Seeds <code>quotes.txt</code>. Used by Public Spam</td></tr>
  <tr><td><code>/evil/bitchat/img/</code></td><td>Images to spam (jpg / png / gif, &le; 8 KB recommended). Used by IMG Spam</td></tr>
</table>
<p>Controls (menu and modes):</p>
<table>
  <tr><th>Context</th><th>Keys</th></tr>
  <tr><td>Menu / lists</td><td><code>;</code> up, <code>.</code> down, <code>ENTER</code> select, <code>DEL</code> / <code>`</code> back</td></tr>
  <tr><td>Chat / Node</td><td><code>ENTER</code> write a message, <code>;</code>/<code>.</code> scroll history (HISTO), <code>,</code> open peer roster, <code>DEL</code> quit</td></tr>
  <tr><td>Monitor</td><td><code>s</code> send a public message, <code>r</code> toggle relay (Monitor+relay), <code>DEL</code> quit</td></tr>
  <tr><td>Spam / Grow / file loops</td><td><code>BACKSPACE</code> / <code>`</code> stop; name/message prompts default to the shown value if left empty</td></tr>
  <tr><td>Name resolution</td><td><code>DEL</code> skips resolving remaining peers (falls back to MAC)</td></tr>
</table>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li>Make sure the device has saved WiFi credentials (used once at entry to NTP-sync the clock). Open
      <b>BitchatPoison</b> from the menu. Watch for <code>Clock set</code>; a red <code>CLOCK NOT SYNCED</code>
      means your packets will be rejected until a peer transmits.</li>
  <li>To just participate: pick <code>Chat (join peer)</code> (choose a nick, pick a peer, type messages;
      <code>,</code> for the roster) or <code>Node (discoverable)</code> so the phone connects to you. Use
      <code>Monitor live</code> to watch raw mesh traffic.</li>
  <li>To inject: pick <code>Public Spam</code> / <code>IMG Spam</code> / <code>Send SD file</code> /
      <code>Image bomb</code> (crash) / <code>Grow mesh</code>. It re-scans,
      you <code>Choose target</code>, it connects and waits to <b>sync the clock from the target's traffic</b>
      (talk in the app, or <code>`</code> to skip - packets may then be rejected).</li>
  <li>Answer the prompts: message count, and whether to use a <b>custom SD nick / message list</b> (else a
      single keyboard value). For IMG Spam, drop images in <code>/evil/bitchat/img</code> first. The status line
      shows <code>sender: n/count</code>; press <code>BACKSPACE</code> to stop early.</li>
  <li>Watch the target app: Public Spam fills the public channel with distinct spoofed senders, Grow mesh fills
      the peer list with phantom nodes, IMG Spam / Send SD file pushes images. On exit the module stops
      advertising and deinits BLE so the next BLE feature can start.</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Service UUID (mainnet)</td><td><code>F47B5E2D-4A9E-4C5A-9B3F-8E1D2C3A4B5C</code></td></tr>
  <tr><td>Characteristic UUID</td><td><code>A1B2C3D4-E5F6-4A5B-8C9D-0E1F2A3B4C5D</code> (read / write / write-NR / notify)</td></tr>
  <tr><td>MTU</td><td>517 negotiated on every connection (default 23 corrupts packets)</td></tr>
  <tr><td>Packet v1 header</td><td>14 B big-endian: version=1, type, ttl, timestamp(8, epoch ms), flags, payloadLen(2); then senderID(8), [recipientID(8)], payload, [signature(64)]</td></tr>
  <tr><td>Flags</td><td>hasRecipient <code>0x01</code>, hasSignature <code>0x02</code>, isCompressed <code>0x04</code></td></tr>
  <tr><td>TTL</td><td>Default 7; signature excludes TTL (signed with TTL=0)</td></tr>
  <tr><td>Signing</td><td>Ed25519 over the packet with TTL=0 + HASSIG cleared, PKCS#7-padded to 256/512/1024/2048; sent unpadded</td></tr>
  <tr><td>Message types</td><td>ANNOUNCE <code>0x01</code>, MESSAGE <code>0x02</code>, LEAVE <code>0x03</code>, FRAGMENT <code>0x20</code>, FILE transfer <code>0x22</code> (external enum values are canonical defaults, modifiable - see Gotchas)</td></tr>
  <tr><td>Announce TLV</td><td>nickname <code>0x01</code>, noisePK <code>0x02</code>, signingPK <code>0x03</code>, directNeighbors <code>0x04</code>, capabilities <code>0x05</code></td></tr>
  <tr><td>Identity</td><td>Ed25519 keypair + 32 B Noise static; senderID = SHA256(noisePK)[:8]</td></tr>
  <tr><td>File transfer</td><td>Type <code>0x22</code>, TLV: fileName <code>0x01</code>, fileSize <code>0x02</code>, mimeType <code>0x03</code>, content <code>0x04</code>; &le; 8 KB; single write if &le; 480 B, else fragments (type <code>0x20</code>, 400 B chunks, &le; 256 frags)</td></tr>
  <tr><td>Clock</td><td>NTP at entry (WiFi then off) + settimeofday() from any received packet's timestamp; required or packets are stale/rejected</td></tr>
  <tr><td>Boot cost</td><td>0 RAM at boot - BLE init on menu entry, deinit on exit</td></tr>
  <tr><td>Scope</td><td>Public (clear-text) channel only; DMs (Noise-XX) out of scope; no jamming</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>No valid clock = nothing lands.</b> BitChat drops packets older than ~15 min, so without an NTP sync at
      entry <b>or</b> a transmitting peer to learn the time from, every injected packet is silently rejected and
      the phantom peer never shows. "Public Spam / file don't work" almost always means the clock is not set -
      talk in the target app so a packet arrives, or connect WiFi first.</li>
  <li><b>MTU matters.</b> The 517-byte MTU is negotiated on every link; the default 23-byte ATT MTU truncates
      writes to ~20 bytes and corrupts BitChat packets (this is why the attacks, not just chat, force the
      negotiation).</li>
  <li><b>Fresh identity per item is the anti-flood trick.</b> Spam / Grow mint a new Ed25519 identity for each
      message / announce and hold one connection; the peer sees many senders, not one flooder.</li>
  <li><b>Some attacks were removed.</b> The author's note states that Announce-Flood, Impersonate, Mega Sybil
      and Ghost Broadcast were pulled: BitChat's 1:1 BLE rebind-and-retire link, its "sender must be an
      announced/verified peer" rule, and unconditional signature verification on Android neutralise them. Only
      the primitives that actually land remain (Public Spam, IMG Spam, Send SD file, Grow mesh), each announcing
      its phantom peer first.</li>
  <li><b>DMs are safe.</b> Only the public channel is injectable. Private messages are Noise-XX encrypted and
      are never touched.</li>
  <li><b>File size cap.</b> Files / images are capped at 8 KB; &le; 480 B go in a single write, larger ones use
      BitChat's own fragmentation (type <code>0x20</code>). Oversized or low-heap items are skipped cleanly.</li>
  <li><b>Image bomb is a real crash exploit.</b> It makes the target app <b>crash</b> (OOM), not just display spam -
      only use it where you are authorized to cause a denial of service. It is currently a <b>broadcast</b> (any
      client that renders the message in range crashes); the persisted <b>DM</b> variant (crash on every open of the
      conversation) is not yet implemented. The firmware builds the packet once (the PNG is constant) and stops the
      moment the link drops after a send, so it no longer spins reconnecting to a target it just crashed.</li>
  <li><b>Type-byte values are best-effort.</b> The external MessageType enum was not fully located in the
      sources; the type bytes above are canonical defaults from historic BitChat releases and are parameterised
      in code - verify against the target (the passive Monitor is there to read the real values). The exact
      announce TLV length encoding and public-message payload format are likewise minimal/best-effort.</li>
  <li><b>Clean BLE teardown.</b> Node mode leaves advertising + a GATT server running; the menu explicitly stops
      advertising and deinits BLE on exit, otherwise other BLE modules (ledbgone, chameleon, drone, radar...)
      will not start.</li>
  <li><b>Serial echo.</b> Chat and monitor lines are mirrored to serial (<code>[BCCHAT]</code> /
      <code>[BCMON]</code>), so an attached agent / host can read the live mesh feed.</li>
</ul>
