<div align="center">
  <h1>🕵️ MITM Proxy</h1>
  <p>
    A userspace <strong>rogue AP + uplink relay</strong>: victims join the Cardputer's AP, the Cardputer
    forwards their traffic to a real network over its STA link, and inspects / logs everything that passes.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This is an active man-in-the-middle. It runs a rogue access point, answers <b>every</b> DNS query with its
own IP, and reads the clear-text of the HTTP traffic it relays (hosts, request lines, cookies, Basic-Auth
credentials). Only use it on a network and against devices you own or are explicitly authorized to test.
The on-device menu itself says "lab / authorized use only".
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  victim  --(rogue AP, e.g. "Evil-Guest")-->  Cardputer  --(STA uplink)-->  real AP / internet
                                                  |
                                                  v
  1. AP+STA : softAP for victims + STA joined to a real uplink network
  2. DNS :53 : answer EVERY query with the AP IP (redirect-all), log the QNAME
  3. Relay :80 / :443 :
       - read the HTTP Host  (port 80)  or the TLS SNI (port 443)
       - open the real host through the STA uplink
       - relay bytes both ways, logging as it goes
  4. Optional: write a Wireshark-readable PCAP + a full session log to SD
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
The prebuilt Arduino lwIP has IP forwarding / NAPT compiled out, so the Cardputer cannot act as a kernel NAT
router. Instead it bridges at the <b>application layer</b>. It brings up a <b>softAP</b> (the rogue SSID) for
victims and at the same time keeps a <b>STA</b> link to a real uplink network. A victim's packets terminate on
the Cardputer, which then opens the matching outbound connection itself and copies bytes between the two.
</p>
<p>
A tiny DNS server on port 53 answers <b>every</b> query with the AP's own IP (192.168.4.1), so all hostnames
resolve back to the Cardputer, and each queried name is logged. Victims then connect to the Cardputer on
port 80 or 443:
</p>
<ul>
  <li><b>HTTP (port 80)</b> - the relay reads the <code>Host:</code> header and the request line, so it has
      full visibility. An <code>Authorization:</code> header is flagged in the log as <code>AUTH</code>.</li>
  <li><b>HTTPS (port 443)</b> - the relay parses the TLS ClientHello for the <b>SNI</b> host, then opens a
      blind TCP tunnel to the real server. The victim keeps a working HTTPS session against the real
      certificate, so the Cardputer sees the SNI / host and byte sizes, <b>not</b> the plaintext.</li>
</ul>
<p>
For each host it resolves the real IP through the STA uplink (with a small cached-DNS table to skip repeat
lookups) and relays in both directions. Concurrency is handled by a small pool of FreeRTOS relay tasks (up
to 5), with heap safety valves that drop a relay rather than starve WiFi / lwIP. The uplink is
auto-configured: if the Cardputer is already on a WiFi with internet it reuses it, otherwise it falls back
to the saved network credentials.
</p>

<hr/>

<h2>📦 What It Captures</h2>
<table>
  <tr><th>Source</th><th>What is logged / captured</th></tr>
  <tr><td>DNS :53</td><td>Every queried hostname (QNAME)</td></tr>
  <tr><td>HTTP :80</td><td>Host + request line in clear; <code>Authorization:</code> flagged as AUTH</td></tr>
  <tr><td>HTTPS :443</td><td>TLS SNI / host and byte sizes only (ciphertext tunnel, real cert)</td></tr>
  <tr><td>PCAP (opt-in)</td><td>Synthetic Ethernet/IPv4/TCP + UDP framing around relayed bytes, so Wireshark reassembles each victim&lt;-&gt;host stream (HTTP in clear, TLS as ciphertext + SNI)</td></tr>
</table>

<hr/>

<h2>💾 Outputs (SD)</h2>
<ul>
  <li><code>/evil/mitm/cap_&lt;ms&gt;.pcap</code> - the optional live PCAP (asked for at start: "Capture to PCAP?")</li>
  <li><code>/evil/mitm/session.log</code> - the full session log, streamed line by line (the on-screen view is only the last 40 lines)</li>
</ul>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p>The <b>MITM Proxy</b> menu has five entries:</p>
<ul>
  <li><code>Set uplink SSID</code> - the real network to relay through (auto-filled if already connected)</li>
  <li><code>Set uplink pass</code> - uplink password</li>
  <li><code>Set rogue SSID</code> - the AP victims see (default <code>Evil-Guest</code>)</li>
  <li><code>Set rogue pass</code> - WPA2 if 8+ characters, open if left empty</li>
  <li><code>Start MITM proxy</code> - brings up AP+STA, DNS and the relays; asks whether to capture a PCAP first</li>
</ul>
<p>
Menu navigation: <code>;</code> up, <code>.</code> down, <code>ENTER</code> select, <code>BACKSPACE</code>
back. While running, the screen shows uplink state, AP client count, DNS / relay counters, PCB pool and heap
stats, and the last log lines. <code>BACKSPACE</code> stops the proxy and tears everything down cleanly.
</p>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Mode</td><td>WIFI_AP_STA - rogue softAP + STA uplink, single radio (AP realigned to the STA channel)</td></tr>
  <tr><td>AP IP</td><td>192.168.4.1</td></tr>
  <tr><td>Services</td><td>DNS :53 (redirect-all), HTTP relay :80, HTTPS relay :443</td></tr>
  <tr><td>Concurrency</td><td>Up to 5 relay tasks (one FreeRTOS task per victim connection), with heap guards</td></tr>
  <tr><td>HTTPS</td><td>SNI-aware blind TCP tunnel - no interception of the plaintext</td></tr>
  <tr><td>Scope</td><td>Lab / authorized use only</td></tr>
</table>
