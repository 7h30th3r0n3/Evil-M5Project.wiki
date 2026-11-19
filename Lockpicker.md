<div align="center">
  <h1>🔓 Lockpicker (NTLM-over-USB)</h1>
  <p>
    Plug the Cardputer into a PC and it becomes a <strong>rogue USB network card</strong>. A trapped DHCP
    server, a WPAD/PAC proxy and an LLMNR/NBT-NS + SMB responder coax the host into authenticating to the
    Cardputer, which captures the <strong>NetNTLMv2</strong> hash of the logged-in user - <strong>even on a
    locked machine</strong> - straight to SD in hashcat format. Capture only; crack offline.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This is an <b>active credential-capture</b> attack. It emulates a USB Ethernet adapter, hands out a trapped
DHCP lease, poisons name resolution and answers SMB/HTTP so the target auto-authenticates with the current
user's credentials. Only use it on machines you <b>own or are explicitly authorized to test</b>. Capturing
someone else's hash is illegal in most jurisdictions. The on-device menu is labelled for lab / authorized use;
the gadget only runs when you explicitly <b>arm</b> it.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>None extra.</b> It uses the Cardputer's ESP32-S3 native USB in gadget mode (RNDIS network class). A single
USB-C cable to the target PC is all you need - the Cardputer presents itself as a USB NIC named
<code>Evil-Cardputer NIC</code> (<code>303a:1001</code>).
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  Cardputer (USB-C) --RNDIS gadget--> target PC
        192.168.7.1                     192.168.7.2 (trapped DHCP lease)

  1. Arm the gadget (menu) -> reboot. An early boot-hook takes over BEFORE WiFi,
     brings up the RNDIS NIC, and never returns to the normal firmware.
  2. DHCP :67  -> lease 192.168.7.2, gateway/DNS = self (.7.1), WPAD option 252,
                  classless routes (opt 121) so traffic is pulled to us.
  3. Poison    -> NBT-NS :137 and LLMNR :5355 answer every name query with .7.1.
  4. Capture   -> the PC connects to us and authenticates:
        SMB :445   -> SMB1 or SMB2 responder, NTLMSSP Type1->Type2->Type3
        HTTP :80 / proxy :3128 -> WPAD PAC then a 407 NTLM challenge
  5. The NetNTLMv2 (or NetNTLMv1) hash is written to SD in hashcat format.
  6. BACKSPACE disarms + reboots back to the normal firmware.
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
When you arm the attack, a flag is stored in NVS and the device reboots. A <b>boot-hook runs as the very first
thing in <code>setup()</code></b>, before any WiFi, so it can own the USB stack: it initialises lwIP
(<code>esp_netif_init()</code>), brings up the RNDIS interface and its lwIP netif (<code>192.168.7.1/24</code>)
<b>before</b> <code>USB.begin()</code>, then starts its servers and never returns. The flag is cleared at the
start of the hook, so a crash during bring-up simply falls back to the normal firmware (no boot-loop).
</p>
<p>
On the host side the Cardputer enumerates as a USB Ethernet adapter. Because a freshly-plugged network
interface comes up with its own gateway, the OS - <b>even while the screen is locked</b> - sends background
traffic (name lookups, proxy auto-detection, reconnecting shares) that carries the logged-in user's NTLM
authentication. The Cardputer answers it.
</p>
<p>
<b>Name-resolution poisoning.</b> A trapped DHCP server (raw lwIP, replies on the gadget netif) leases
<code>192.168.7.2</code> with gateway and DNS set to itself, a WPAD option (252) and classless static routes
(option 121). An <b>NBT-NS responder (UDP 137)</b> and an <b>LLMNR responder (UDP 5355)</b> answer every name
query with <code>192.168.7.1</code>, so when the host resolves any name it is pointed at us.
</p>
<p>
<b>Two capture paths.</b> Once the host is pointed at the Cardputer it authenticates over one of two channels:
</p>
<ul>
  <li><b>SMB (port 445)</b> - the host connects and negotiates. The responder speaks both <b>SMB1</b> (legacy)
      and <b>SMB2</b>: it answers <code>NEGOTIATE</code>, then a <code>SESSION_SETUP</code> with an NTLMSSP
      <b>Type-2</b> challenge wrapped in SPNEGO (<code>STATUS_MORE_PROCESSING_REQUIRED</code>), reads the
      client's <b>Type-3</b> and returns <code>LOGON_FAILURE</code>. The Type-3 is parsed into a hashcat line.
      An SMB1 negotiate that advertises <code>SMB 2.???</code> is upgraded to SMB2.</li>
  <li><b>WPAD / HTTP proxy (port 3128, WPAD on :80)</b> - the host fetches <code>wpad.dat</code>, gets a PAC
      pointing at the Cardputer proxy, then the proxy replies <code>407 Proxy Authentication Required</code>
      with an NTLM challenge and captures the Type-3 from the <code>Proxy-Authorization</code> header.</li>
</ul>
<p>
<b>Why SMB2 matters.</b> Windows 10/11 ship with the <b>SMB1 client removed</b>, so a modern target negotiates
SMB2 and an SMB1-only responder would capture nothing. The WPAD/407 path has also been largely neutered since
<b>MS16-077</b> (the PAC download no longer auto-sends domain credentials to an NTLM challenge). In practice,
against a modern patched host the reliable channel is <b>LLMNR/NBT-NS poisoning → SMB2</b> - which is exactly
what this responder covers.
</p>

<hr/>

<h2>📦 What It Captures</h2>
<table>
  <tr><th>Channel</th><th>What is captured</th></tr>
  <tr><td>SMB2 :445</td><td>NTLMSSP Type-3 → <code>NetNTLMv2</code> (hashcat <code>-m 5600</code>). The responder validates end to end against real SMB2 clients.</td></tr>
  <tr><td>SMB1 :445</td><td>Legacy clients that still speak SMB1 - same Type-3 parse.</td></tr>
  <tr><td>Proxy :3128 (WPAD)</td><td>NTLM from a <code>407</code> challenge. Modern clients may send <code>NetNTLMv1</code> (hashcat <code>-m 5500</code>); a real Windows host sends v2.</td></tr>
  <tr><td>Victim identity</td><td><code>domain \ user @ machine</code>, decoded from the Type-3 UserName / DomainName / Workstation fields and shown on screen.</td></tr>
</table>

<hr/>

<h2>💾 Outputs (SD)</h2>
<ul>
  <li><code>/evil/lockpicker/ntlm.txt</code> - every captured hash, one hashcat line per capture
      (<code>user::domain:serverChallenge:NTProof:blob</code> for v2, the v1 layout for 24-byte responses).</li>
  <li><code>/evil/lockpicker/boot.log</code> - a staged boot marker log (0 → 8) written during gadget bring-up;
      the last line is the last call reached, which pinpoints a failing stage if the gadget ever doesn't come
      up.</li>
</ul>
<p>Crack them offline, e.g. <code>hashcat -m 5600 ntlm.txt wordlist.txt</code> (or <code>-m 5500</code> for v1). See also the <a href="crackntlmv2">Crack NTLMv2</a> page.</p>

<hr/>

<h2>🎛️ Setup &amp; Controls</h2>
<p>The <b>Lockpicker</b> menu:</p>
<table>
  <tr><th>Entry</th><th>Purpose</th></tr>
  <tr><td><code>ARM gadget + reboot</code></td><td>Stores the arm flag and reboots into gadget mode (confirm with <code>ENTER</code>, cancel with <code>`</code>)</td></tr>
  <tr><td><code>View captured hashes</code></td><td>Reads back <code>/evil/lockpicker/ntlm.txt</code> on screen</td></tr>
  <tr><td><code>Clear captures</code></td><td>Deletes the capture file</td></tr>
  <tr><td><code>Back</code></td><td>Return to the main menu</td></tr>
</table>
<p>
While armed, the gadget screen is a live <b>M5GFX dashboard</b>: a top bar, counter chips
(<code>DHCP</code> leases, <code>HTTP</code>, <code>407</code>, <code>SMB</code>, <code>NTLM</code> totals),
and a list of victims as <code>domain\user @ machine</code> (newest highlighted). On <b>every capture</b> a
blinking red/orange <b>WARN banner</b> pops up for ~4.5 s showing who was just grabbed. <code>BACKSPACE</code>
disarms and reboots back to the normal firmware.
</p>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li>Open <b>Lockpicker</b> → <code>ARM gadget + reboot</code> → <code>ENTER</code>. The device reboots and
      re-enumerates on the PC as <code>Evil-Cardputer NIC</code>.</li>
  <li>Plug (or keep) the Cardputer in the target's USB port. On a locked, logged-in machine the OS brings the
      NIC up on its own and background auth starts flowing.</li>
  <li>Watch the screen: <code>DHCP</code> leases appear, then the <code>SMB</code> / <code>NTLM</code> chips
      climb and the <b>WARN banner</b> flashes <code>domain\user @ machine</code> as hashes land.</li>
  <li><code>BACKSPACE</code> to disarm + reboot to normal. Pull <code>/evil/lockpicker/ntlm.txt</code> and crack
      it offline with hashcat (<code>-m 5600</code>).</li>
</ol>
<p>
<b>Testing without a Windows box.</b> Any SMB2 client triggers a capture. From Linux:
<code>smbclient -L //192.168.7.1 -U 'DOMAIN\user%password' -m SMB3</code> returns
<code>NT_STATUS_LOGON_FAILURE</code> (expected - we only capture) and drops a crackable hash in
<code>ntlm.txt</code>.
</p>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>USB</td><td>ESP32-S3 native USB, RNDIS network gadget (<code>303a:1001</code>, "Evil-Cardputer NIC")</td></tr>
  <tr><td>Self IP</td><td>192.168.7.1 / 255.255.255.0 (raw lwIP netif, default route realigned to WiFi STA when present)</td></tr>
  <tr><td>DHCP</td><td>Raw lwIP server on the gadget netif: lease .7.2, gw/DNS = .7.1, opt 252 WPAD, opt 121 routes</td></tr>
  <tr><td>Poisoners</td><td>NBT-NS :137 + LLMNR :5355 (multicast 224.0.0.252) → every name answered with .7.1</td></tr>
  <tr><td>SMB</td><td>SMB1 + SMB2 responder on :445; SMB2 NEGOTIATE (dialect 2.1) + SESSION_SETUP, SPNEGO-wrapped NTLMSSP Type-2, Type-3 → hashcat line</td></tr>
  <tr><td>Proxy</td><td>WPAD PAC on :80, HTTP proxy :3128 → <code>407</code> NTLM</td></tr>
  <tr><td>Output format</td><td>NetNTLMv2 (<code>-m 5600</code>) or NetNTLMv1 (<code>-m 5500</code>) depending on the client's response length</td></tr>
  <tr><td>Boot model</td><td>Armed via NVS flag; early boot-hook owns USB before WiFi; flag cleared first (crash-safe, no boot-loop)</td></tr>
  <tr><td>Scope</td><td>Lab / authorized use only; capture only (no on-device cracking or auto-type)</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>It works on a locked machine</b> because a logged-in session's background processes authenticate for
      you - the power is in capturing without any user interaction.</li>
  <li><b>Modern targets = SMB2.</b> SMB1 is removed from default Windows 10/11, so the SMB2 responder is what
      makes the attack viable today; the WPAD/407 path is largely dead since MS16-077.</li>
  <li><b>You capture NetNTLMv2, not an NT hash.</b> It must be cracked offline (hashcat 5600); it cannot be
      pass-the-hash'd, and this build does not relay it.</li>
  <li><b>It depends on the target playing along.</b> A hardened host with LLMNR + NBT-NS disabled by GPO, WPAD
      off and DNS-only will yield little or nothing. The gadget only runs while armed on the target.</li>
  <li><b>While armed, the USB serial console is gone</b> - the port is the RNDIS NIC, not the debug serial.
      Disarm (BACKSPACE → reboot normal) to get the serial console back.</li>
  <li><b>Host-side routing:</b> the trapped DHCP can capture the host's default route; on a Linux test box set
      the wired profile to <code>ipv4.never-default yes</code> + <code>ipv4.ignore-auto-dns yes</code> to keep
      its own internet while testing.</li>
</ul>
