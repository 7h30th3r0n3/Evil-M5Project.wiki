<div align="center">
  <h1>🌐 UPnP NAT</h1>
  <p>
    A full-featured module for automatic UPnP NAT mapping on local networks.<br/>
    Detects LAN hosts, discovers Internet Gateway Devices, and exposes internal services to the WAN.
  </p>

<hr/>
<div align="center">
<h2>🚀 Workflow</h2>
<pre>
Wi-Fi Connected
        │
        ▼
[1] ARP Discovery → Detect all LAN devices
        │
        ▼
[2] Host Identification → IP + NetBIOS / “Evil” label for self
        │
        ▼
[3] Target Selection → single host or ALL HOSTS + ALL PORTS
        │
        ▼
[4] Port Selection → choose internal port (or proxy → 80)
        │
        ▼
[5] IGD Discovery → detect router supporting UPnP
        │
        ▼
[6] NAT Mapping → external port ► internal service
        │
        ▼
[7] WAN Exposure → show public IP + mapped port

</pre>
</div></div>

<hr/>

<h2>📦 Modes</h2>

<h3>1) Targeted NAT (Manual)</h3>
<ul>
  <li>Scans LAN for active hosts and displays a selectable list.</li>
  <li>Each host shows its IP and optional NetBIOS name.</li>
  <li>Select a host:
    <ul>
      <li><b>Self (Evil-Cardputer)</b> → use port 80 directly or via local proxy (e.g., 8080→80).</li>
      <li><b>Remote host</b> → scans for open services (HTTP, SSH, RTSP, etc.).</li>
    </ul>
  </li>
  <li>Prompts for an external WAN port to expose the selected service.</li>
  <li>Displays public WAN IP and final mapped endpoint on success.</li>
</ul>

<h3>2) Full Auto NAT</h3>
<ul>
  <li>Enumerates all active LAN devices.</li>
  <li>Tests a predefined list of common ports (HTTP, HTTPS, RTSP, SSH, RDP, P2P...).</li>
  <li>Automatically maps every reachable service to consecutive external ports (starting at 50001).</li>
  <li>Shows mapping results in real time on-screen (OK / FAIL).</li>
  <li>Ends with WAN IP and total mapped ports summary.</li>
</ul>

<hr/>

<h2>📡 Internal Proxy</h2>
<ul>
  <li>Creates a local TCP relay from any port (e.g., 81 or 8080) to the internal web service on port 80.</li>
  <li>Useful when exposing the Cardputer’s own web interface through custom external ports.</li>
  <li>Traffic is mirrored both ways in real time.</li>
</ul>

<pre>
Client ──► Cardputer:8080 → (proxy) → Cardputer:80
</pre>

<hr/>

<h2>📁 Display Flow</h2>
<pre>
[ARP] Found: 192.168.1.10
[ARP] Found: 192.168.1.23
[UPnP] Router detected
[MAP] 192.168.1.23:80 → 203.0.113.7:50080 [OK]
</pre>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Context</th><th>Keys</th><th>Action</th></tr>
  <tr><td>Global</td><td>Backspace</td><td>Abort / return</td></tr>
  <tr><td>Menus</td><td>; / .</td><td>Up / Down</td></tr>
  <tr><td>Menus</td><td>Enter</td><td>Select</td></tr>
  <tr><td>Auto NAT</td><td>Backspace</td><td>Stop mapping</td></tr>
</table>

<hr/>

<h2>📑 Example Output</h2>
<pre>
------------------------------------------------------------
LAN Host: 192.168.1.50 - Evil
Internal Port: 80
External Port: 50080
Mapping: SUCCESS
WAN IP: 203.0.113.7
→ Exposed service: http://203.0.113.7:50080/
------------------------------------------------------------
</pre>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for authorized network audits and red team assessments.<br/>
This module relies on UPnP-enabled routers, hardened or filtered gateways will block mapping attempts or demand that not provided by original host.<br/>
Use responsibly automated exposure can significantly increase network attack surface.
</p>


<hr/>

<h2>❓ FAQ</h2>

<h3><b>Why does NAT mapping fail on some routers?</b></h3>
<p>
Several Internet Gateway Devices implement restrictive UPnP security rules. Common causes include:
<ul>
  <li><b>Strict UPnP filtering</b>: some routers only allow port mappings if the SOAP request originates from the same internal host being mapped.</li>
  <li><b>IP consistency checks</b>: the IGD compares the source IP of the request with the InternalClient parameter. If they differ, the action is rejected.</li>
  <li><b>Partial UPnP disablement</b>: many routers allow SSDP discovery but block WANIPConnection actions.</li>
  <li><b>Third-party host refusal</b>: on most consumer routers, only the device initiating the request may map its own internal ports, preventing NAT exposure of other LAN devices.</li>
</ul>
In these scenarios, the module can only create mappings for the <b>Cardputer itself</b>.  
To expose a Cardputer service cleanly, you may need to use the <b>internal proxy</b> (e.g., 8080→80) to provide a sanitized and accepted internal port for the IGD.
</p>

<h3><b>Why can the Cardputer map its own ports but not other LAN devices?</b></h3>
<p>
Most routers enforce a rule requiring the internal IP of the mapped service to match the IP of the device issuing the UPnP request.  
When the Cardputer attempts to expose a remote host (e.g., 192.168.1.23), the IGD typically rejects the call with an error such as:
<pre>[UPnP] Action Failed - ConflictInMappingEntry</pre>
However, when exposing a service <b>hosted by the Cardputer itself</b>, all parameters are consistent, and the mapping succeeds.
</p>

<h3><b>When should the internal proxy be used?</b></h3>
<p>
The internal proxy is recommended when:
<ul>
  <li>the Cardputer’s web interface runs on a non-standard port;</li>
  <li>the router refuses port 80 or considers it reserved/conflicting;</li>
  <li>you must relay an arbitrary local port (e.g., 81 or 8080) to 80 to satisfy IGD restrictions.</li>
</ul>
This approach bypasses local port limitations and allows the UPnP module to present a clean, compliant internal service to the router.
</p>

<h3><b>How does the UPnP NAT module work internally?</b></h3>
<p>
The module follows the standardized UPnP IGD workflow:
<ol>
  <li><b>SSDP discovery</b> → detect routers exposing WANIPConnection services.</li>
  <li><b>IGD parsing</b> → download and parse the device description XML to extract SOAP control URLs.</li>
  <li><b>AddPortMapping()</b> → send a SOAP action containing:
    <pre>
InternalClient = 192.168.X.X
InternalPort   = Internal service port
ExternalPort   = Chosen WAN port
Protocol       = TCP
Enabled        = 1
    </pre>
  </li>
  <li><b>IGD validation</b> → router checks for conflicts, IP consistency, and allowed ranges.</li>
  <li><b>GetExternalIPAddress()</b> → retrieve WAN IP to produce the final accessible endpoint.</li>
</ol>
Once accepted, the mapping becomes immediately available from the public WAN interface.
</p>
