<div align="center">
  <h1>📡 Client Sniff &amp; Deauth</h1>
  <p>
    Scan for access points that actually have <strong>clients connected</strong>, deauthenticate
    those clients, and capture the resulting <strong>WPA/WPA2 EAPOL handshake</strong> at the same
    time - with a live <strong>crackable</strong> indicator so you know on the spot whether what
    landed on the SD card is enough to recover the passphrase.
  </p>
  <p><em>Inspired by evilsocket's <a href="https://github.com/evilsocket/pwnagotchi">pwnagotchi</a>.</em></p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This forcibly disconnects devices from their Wi-Fi networks. Use <b>only</b> on networks you own or
are explicitly authorized to test. Deauthenticating devices you do not manage is illegal in most
jurisdictions.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Built-in WiFi radio (no HAT needed)
         │
         ▼
Channel-hop + sniff  →  find APs that HAVE clients (only these are shown)
         │
         ▼
Pick an AP  →  see its client list (MAC + RSSI + last-seen + handshake state)
         │
         ▼
Deauth  →  target one client, or every client of the AP (broadcast disassoc from the AP)
         │
         ▼
Capture EAPOL during the reconnect  →  classify M1/M2/M3/M4 + PMKID
         │
         ▼
Crackable indicator  →  PMKID, or M2 + (M1 or M3)  =  enough to crack offline
         │
         ▼
Captures page  →  per-AP detail of everything captured, saved as .pcap on SD
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The module runs the WiFi radio in <b>promiscuous mode</b> and hops channels, parsing management
and data frames. Instead of listing every AP around you, it only surfaces the ones that have at
least one <b>associated client</b> - the only targets where a deauth will actually trigger a
handshake. The display uses a flicker-free line cache (each row is redrawn only when it changes),
so the list stays readable even under a heavy probe/beacon flood.
</p>
<p>
When you deauth, the firmware <b>spoofs the source address</b> to match your selection: targeting a
single client sends deauth/disassoc as that client and the AP; targeting the whole AP additionally
sends a <b>broadcast disassociation</b> (<code>FF:FF:FF:FF:FF:FF</code>) spoofing the AP, which
kicks everyone at once. The broadcast frame is sent <b>only</b> in whole-AP / ALL mode, never when
you single out one client.
</p>
<p>
While the clients reconnect, the sniffer captures the <b>4-way handshake</b>. It reads the EAPOL-Key
<b>Key Information</b> bits to label each message <b>M1 / M2 / M3 / M4</b>, and looks for a
<b>PMKID</b> KDE (<code>00:0F:AC:04</code>) in M1. From that it computes a live <b>crackable</b>
verdict: you can crack offline if you captured a <b>PMKID</b>, or <b>M2</b> together with
<b>M1 or M3</b> (the pairing hashcat mode <code>22000</code> / aircrack-ng need). Anything less is
saved but flagged as not-yet-crackable, so you know to keep going.
</p>

<hr/>

<h2>🧭 Three Views</h2>
<ul>
  <li><b>AP list</b> - access points that currently have clients, with channel and signal. Only
    networks with clients appear here.</li>
  <li><b>Clients view</b> - for the selected AP: each station's MAC, RSSI, last-seen, and its
    handshake progress (which of M1-M4 / PMKID have been seen, and whether it is crackable).</li>
  <li><b>Captures page</b> (<code>h</code>) - a per-AP summary of everything captured across the
    session: EAPOL messages, PMKID, and the crackable flag, so you can review all results in one
    place.</li>
</ul>

<hr/>

<h2>⚡ FAST vs DEEP scan</h2>
<p>
Two scan modes control how the channel hopping spends its time:
</p>
<ul>
  <li><b>FAST</b> - short, even dwell on every channel. Good for a quick sweep of what is around.</li>
  <li><b>DEEP</b> - <b>adaptive per-channel dwell</b>: the scanner stays longer on channels that show
    a spike in packets-per-second (where the clients and handshakes actually are), so it catches more
    of the 4-way exchange instead of hopping away mid-handshake.</li>
</ul>

<hr/>

<h2>🖥️ On-Screen Header</h2>
<ul>
  <li><b>AP</b> - number of APs with clients detected</li>
  <li><b>C</b> - current channel</li>
  <li><b>H</b> - new PCAPs created (at least one EAPOL + beacon)</li>
  <li><b>E</b> - EAPOL packets captured</li>
  <li><b>D</b> - deauth state (0 = sniffing only, 1 = active deauth)</li>
  <li><b>mode</b> - FAST or DEEP</li>
</ul>

<h3>Controls (Cardputer)</h3>
<ul>
  <li><code>;</code> / <code>.</code> - move selection</li>
  <li><code>Enter</code> - open the selected AP's clients, or target a single client</li>
  <li><code>a</code> - target <b>all</b> clients of the AP</li>
  <li><code>d</code> - toggle deauth ON/OFF</li>
  <li><code>h</code> - open the captures page</li>
  <li><code>f</code> - toggle FAST / DEEP</li>
  <li><code>Backspace</code> - back / exit to menu</li>
</ul>

<hr/>

<h2>🎛️ Serial Control</h2>
<p>
The whole module is drivable over the USB serial console (see the <a href="Serial-API">Serial API</a>):
</p>
<ul>
  <li><code>aps</code> - list APs that have clients</li>
  <li><code>clients</code> - list clients of the selected AP</li>
  <li><code>caps</code> - list captures (EAPOL / PMKID / crackable state)</li>
  <li><code>ap &lt;n&gt;</code> - select an AP</li>
  <li><code>client &lt;n&gt;</code> - target a single client</li>
  <li><code>all</code> - target every client of the AP</li>
  <li><code>fast</code> / <code>deep</code> - switch scan mode</li>
  <li><code>status</code> - print current state</li>
  <li><code>stop</code> - stop deauth</li>
  <li><code>exit</code> - leave the module</li>
</ul>

<hr/>

<h2>📁 Output</h2>
<p>
Handshakes are written to the SD card as standard <code>.pcap</code> under
<code>/evil/handshakes/</code>, ready to convert and crack offline with
<code>hcxpcapngtool</code> + <code>hashcat -m 22000</code>, or with <code>aircrack-ng</code>.
</p>

<hr/>

<h2>🧠 Memory</h2>
<p>
The large AP/client/capture tables are allocated on the heap only while the module runs and freed on
exit, so the feature does not permanently reserve RAM when you are elsewhere in the menu.
</p>
