<div align="center">
  <h1>🕵️ MITM Proxy</h1>
  <p>
    A userspace <strong>rogue AP + uplink relay</strong>. Victims join the Cardputer's access point, the
    Cardputer forwards their traffic to a real network over its own STA link, and inspects and logs everything
    that passes - HTTP in the clear, HTTPS as an SNI-aware blind tunnel - with an optional Wireshark-readable
    PCAP written to SD.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This is an <b>active man-in-the-middle</b>. It stands up a rogue access point, answers <b>every</b> DNS query
with its own IP, and reads the clear-text of the HTTP traffic it relays (hosts, request lines, cookies,
Authorization headers). Only run it on a network and against devices you <b>own or are explicitly authorized
to test</b>. The on-device menu itself is labelled "lab / authorized use only". Intercepting other people's
traffic is illegal in most jurisdictions.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>None extra.</b> It uses the Cardputer's <b>built-in WiFi radio</b> in combined AP+STA mode (one radio runs
both the rogue softAP and the uplink station, so the AP is realigned to the uplink's channel). No HAT.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  victim  --(rogue AP, e.g. "Evil-Guest")-->  Cardputer  --(STA uplink)-->  real AP / internet
                                                  |
                                                  v
  1. AP+STA   : softAP for victims + STA joined to a real uplink network (single radio)
  2. DNS :53  : answer EVERY query with the AP IP (192.168.4.1), log the QNAME
  3. Relay    :
       :80    -> read the HTTP Host + request line (full visibility), flag Authorization as AUTH
       :443   -> parse the TLS ClientHello SNI, then open a BLIND tunnel to the real server
       (resolve the real host via STA, relay bytes both ways, up to 5 concurrent tasks)
  4. Optional : write a synthetic PCAP + a streamed session.log to SD
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The prebuilt Arduino lwIP has IP forwarding / NAPT <b>compiled out</b>, so the Cardputer cannot act as a
kernel NAT router. Instead it bridges at the <b>application layer</b>. It brings up a <b>softAP</b> (the rogue
SSID) for victims and at the same time keeps a <b>STA</b> link to a real uplink network. A victim's packets
terminate on the Cardputer, which then opens the matching outbound connection itself and copies bytes between
the two sides. Both run on one radio, so the softAP is created on the uplink's channel, and if the STA
reassociates onto a new channel the AP is re-created to follow it (otherwise victims lose the AP).
</p>
<p>
A tiny <b>DNS server on port 53</b> answers every <b>A</b> (and ANY) query with the AP's own IP
(<code>192.168.4.1</code>, 60 s TTL), so every hostname resolves back to the Cardputer, and each queried name
is logged. <b>AAAA</b> (IPv6) and <b>HTTPS/SVCB</b> (type 65) queries get an authoritative <b>empty NOERROR</b>
answer, so a dual-stack client falls back cleanly to IPv4 (and routes through the relay) instead of stalling on
a bogus A-for-AAAA reply or jumping to QUIC/HTTP3 that would bypass the TCP relay. Victims then connect to the
Cardputer on port 80 or 443:
</p>
<ul>
  <li><b>HTTP (port 80)</b> - the relay buffers the request head, reads the <code>Host:</code> header and the
      first request line, so it has full visibility. An <code>Authorization:</code> header is flagged in the log
      as <code>AUTH</code>. The host (and any <code>:port</code> suffix) decides the outbound target.</li>
  <li><b>HTTPS (port 443)</b> - the relay reads the whole TLS ClientHello record (held in a 1600-byte head
      buffer, enough for TLS 1.3 hellos where the SNI can sit after key_share / ALPN), walks the extensions to
      the <b>server_name (SNI)</b>, then opens a <b>blind TCP tunnel</b> to the real server. The victim keeps a
      working HTTPS session against the real certificate, so the Cardputer sees the SNI / host and the byte
      sizes - <b>not</b> the plaintext.</li>
</ul>
<p>
For each host it resolves the real IPv4 through the STA uplink, with a small <b>16-entry cached-DNS table</b>
(2 min TTL) so repeat hosts skip the blocking lookup, and then relays in both directions through a 1460-byte
buffer. The uplink is <b>auto-configured</b>: if the Cardputer is already on a WiFi with internet it reuses
that link (and its saved password); otherwise it falls back to the stored network credentials.
</p>
<p>
<b>Concurrency and stability.</b> Each victim connection is handled by its own FreeRTOS task, up to
<b>5 concurrent relays</b> (<code>MITM_MAX</code>), each pinned to core 1. The whole design is built around the
tiny ~16-PCB lwIP pool: idle relays are dropped after 2 s so slots turn over fast for page fan-out; TCP PCBs
stuck in <code>TIME_WAIT</code> are reaped from the tcpip thread every 1.5 s (and half-closed PCBs only under
real pressure, to avoid resetting keep-alives a browser was about to reuse); and heap safety valves drop a
relay rather than starve WiFi / lwIP (reject new conns below ~45 KB free, abort an in-flight relay below
~16 KB). A live PCB census is printed to serial for diagnostics.
</p>

<hr/>

<h2>📦 What It Captures</h2>
<table>
  <tr><th>Source</th><th>What is logged / captured</th></tr>
  <tr><td>DNS :53</td><td>Every queried hostname (QNAME), logged as <code>DNS &lt;name&gt;</code></td></tr>
  <tr><td>HTTP :80</td><td><code>Host</code> + first request line in clear (<code>HTTP &lt;host&gt; &lt;req&gt;</code>); an <code>Authorization:</code> header adds a <code>AUTH &lt;host&gt;</code> line</td></tr>
  <tr><td>HTTPS :443</td><td>TLS SNI / host only (<code>TLS &lt;host&gt;</code>) - ciphertext tunnel against the real cert, no plaintext</td></tr>
  <tr><td>PCAP (opt-in)</td><td>Synthetic Ethernet / IPv4 / TCP (and UDP for DNS) framing rebuilt around the relayed bytes - complete with SYN / SYN-ACK / ACK / data / FIN segments and synthetic sequence numbers - so Wireshark reassembles each victim&lt;-&gt;host stream (HTTP in clear, TLS as ciphertext + SNI)</td></tr>
</table>
<p>
The PCAP is <b>not</b> an L2 sniff: the Cardputer rebuilds plausible headers around the bytes it actually
relayed. It still reassembles cleanly in Wireshark and carries the real payloads it saw.
</p>

<hr/>

<h2>💾 Outputs (SD)</h2>
<ul>
  <li><code>/evil/mitm/cap_&lt;ms&gt;.pcap</code> - the optional live PCAP (you are asked "Capture to PCAP?" at
      start). A global PCAP header (LINKTYPE_ETHERNET, snaplen 65535) is written up front and the file is
      flushed every ~1.5 s.</li>
  <li><code>/evil/mitm/session.log</code> - the <b>full</b> session log, appended and streamed line by line. The
      on-screen view only shows the last 40 lines; the file keeps everything, with a <code>=== MITM session
      &lt;ms&gt; ===</code> banner per run.</li>
</ul>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p>The <b>MITM Proxy</b> menu has six entries (the current uplink SSID, rogue SSID, and rogue-pass mode are shown inline):</p>
<table>
  <tr><th>Entry</th><th>Purpose</th></tr>
  <tr><td><code>Set uplink SSID</code></td><td>The real network to relay through (auto-filled if the device is already connected)</td></tr>
  <tr><td><code>Set uplink pass</code></td><td>Uplink password (masked entry)</td></tr>
  <tr><td><code>Set rogue SSID</code></td><td>The AP victims see - default <code>Evil-Guest</code></td></tr>
  <tr><td><code>Set rogue pass</code></td><td>WPA2 if 8+ characters, <b>open</b> if left empty (the menu shows <code>:WPA2</code> or <code>:open</code>)</td></tr>
  <tr><td><code>Start MITM proxy</code></td><td>Brings up AP+STA, DNS and the relays - asks "Capture to PCAP?" first</td></tr>
  <tr><td><code>USB MITM (gadget) + reboot</code></td><td>Arms the USB RNDIS gadget variant and reboots - victims arrive over <b>USB</b> instead of the rogue AP (see <b>USB Gadget Mode</b> below)</td></tr>
</table>
<p>
Menu navigation: <code>;</code> up, <code>.</code> down, <code>ENTER</code> select, <code>BACKSPACE</code>
back. While running, the status screen shows uplink state and IP, AP client count, DNS / relay counters, the
active-task count (<code>act:n/5</code>), a live PCB breakdown (<code>P</code> active, <code>fw</code>
FIN-wait, <code>cw</code> CLOSE_WAIT, <code>tw</code> TIME_WAIT), free heap, a red <code>R&lt;n&gt;KB</code>
when PCAP is recording, and the last 5 log lines. <code>BACKSPACE</code> stops the proxy, lets in-flight
relays exit, closes the capture, and tears everything down cleanly.
</p>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li>From a WiFi you are authorized to test, let the Cardputer connect to it (or set <code>Set uplink SSID</code>
      / <code>Set uplink pass</code> manually).</li>
  <li>Set a believable <code>Set rogue SSID</code> (e.g. <code>Guest-WiFi</code>). Leave the rogue pass empty for
      an open network, or set 8+ chars for WPA2.</li>
  <li><code>Start MITM proxy</code>, answer "Capture to PCAP?" (yes if you want a Wireshark file).</li>
  <li>Join the rogue AP from a test device and browse. Watch the status screen: <code>DNS</code> counts climb,
      <code>HTTP</code>/<code>TLS</code> lines scroll, <code>AUTH</code> lines mark requests carrying an
      <code>Authorization</code> header.</li>
  <li><code>BACKSPACE</code> to stop. Pull <code>/evil/mitm/session.log</code> for the full log and
      <code>cap_*.pcap</code> into Wireshark for the reassembled streams.</li>
</ol>

<hr/>

<h2>📡 USB Gadget Mode (no WiFi AP)</h2>
<p>
The same relay engine can take its victim over <b>USB instead of a rogue WiFi AP</b>. The
<code>USB MITM (gadget) + reboot</code> entry arms an <b>RNDIS USB network gadget</b> and reboots; an early
boot-hook brings the gadget up before the normal firmware. The victim PC gets a trapped DHCP lease on
<code>192.168.7.2</code> (gateway and DNS set to the Cardputer at <code>192.168.7.1</code>), while the
Cardputer's <b>WiFi STA link provides the real uplink</b>. The DNS redirect and the :80 / :443 relays work
exactly as in AP mode, and the PCAP + session log are written to SD under <code>/evil/mitm/</code>.
</p>
<ul>
  <li><b>Victim side:</b> USB only - the host sees a USB Ethernet adapter, no WiFi needed. Traffic is relayed
      out over the Cardputer's WiFi uplink.</li>
  <li><b>Diagnostics:</b> <code>/evil/mitm/usbmitm.log</code> records the WiFi status and IP, the default netif,
      the STA DNS server, DHCP leases and the live relay counters.</li>
  <li><b>Host routing note:</b> as with any trapped DHCP, a Linux wired profile may need
      <code>ipv4.never-default</code> / <code>ipv4.ignore-auto-dns</code> set appropriately so the box keeps a
      usable configuration while the test runs.</li>
  <li>While the gadget is armed the USB <b>serial console is replaced by the RNDIS NIC</b>; quit the gadget to
      get the serial console back.</li>
</ul>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Mode</td><td><code>WIFI_AP_STA</code> - rogue softAP + STA uplink on a single radio (AP realigned to the STA channel)</td></tr>
  <tr><td>AP IP</td><td>192.168.4.1 / 255.255.255.0</td></tr>
  <tr><td>Services</td><td>DNS :53 (redirect-all, 60 s TTL), HTTP relay :80, HTTPS relay :443</td></tr>
  <tr><td>Concurrency</td><td>Up to 5 relay tasks (one FreeRTOS task per victim connection, pinned to core 1)</td></tr>
  <tr><td>Head buffer</td><td>1600 bytes (holds a full TLS 1.3 ClientHello so the SNI is always captured)</td></tr>
  <tr><td>DNS cache</td><td>16 entries, 2 min TTL (skip the blocking per-connection lookup on repeat hosts)</td></tr>
  <tr><td>Idle drop</td><td>Relay dropped after 2 s idle; TIME_WAIT PCBs reaped every 1.5 s</td></tr>
  <tr><td>Heap guards</td><td>Reject new conn &lt; ~45 KB free; abort in-flight relay &lt; ~16 KB free</td></tr>
  <tr><td>HTTPS</td><td>SNI-aware blind TCP tunnel - no interception of the plaintext (real certificate preserved)</td></tr>
  <tr><td>Uplink</td><td>Reuses an existing internet link, else falls back to saved credentials; modem-sleep disabled</td></tr>
  <tr><td>Scope</td><td>Lab / authorized use only</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>HTTPS stays private.</b> Modern sites are HTTPS, so for most traffic you get the <b>SNI host and byte
      sizes, not the content</b>. There is no TLS interception (no rogue CA), by design.</li>
  <li><b>The CONNECT method and TLS cannot be MitM'd</b> without a trusted certificate - 443 is always a blind
      tunnel.</li>
  <li><b>Throughput is bounded.</b> The userspace relay plus the tiny lwIP PCB pool cap practical throughput
      (roughly tens of KB/s); heavy pages fan out many connections and some get dropped and retried. This is a
      deliberate trade-off against softAP stability on the stock core.</li>
  <li><b>Open rogue AP = easiest to join.</b> Leave the rogue pass empty for an open "Guest" network; set 8+
      chars only if the test calls for WPA2.</li>
  <li><b>PCAP framing is synthetic</b> (rebuilt around relayed bytes), not a raw radio capture - it still
      reassembles in Wireshark and carries the real payloads.</li>
  <li>The full log is always on SD (<code>session.log</code>); the screen only shows the tail.</li>
</ul>
