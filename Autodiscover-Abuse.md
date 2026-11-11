<div align="center">
  <h1>📧 Autodiscover Abuse</h1>
  <p>
    A rogue-AP <strong>Microsoft Autodiscover credential harvester</strong>. It poses as the Autodiscover
    endpoint Outlook and other mail clients look for, offers both Basic and NTLM auth, and captures either
    <strong>plaintext Basic-Auth logins</strong> or <strong>NTLMv2 hashes</strong> - always returning a valid
    Autodiscover XML so the client believes autoconfiguration succeeded.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This impersonates an email autoconfiguration service to trick Outlook / mail clients into sending their
credentials. It harvests <b>plaintext passwords</b> and <b>NTLMv2 hashes</b>. Only run it on networks and
against devices you <b>own or are explicitly authorized to test</b>. Capturing other people's credentials is
illegal in most jurisdictions.
</p>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
<b>None extra.</b> It uses the Cardputer's <b>built-in WiFi radio</b> to run a softAP + wildcard DNS + a raw
HTTP server on port 80. No HAT, no SD-card prerequisite (but captures are written to SD, so a card is needed
to keep them).
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  Rogue AP  (clonedSSID or "Evil-Cardputer", 192.168.4.1, optional captive-portal pass)
          |
          v
  DNS wildcard "*"  ->  every name resolves to the AP
          |
          v
  Raw HTTP server :80
     - connectivity probes (wpad.dat=DIRECT, NCSI, generate_204, Apple, ...) -> keep clients happy / stealthy
     - non-Autodiscover URIs                                                  -> 404 (stay quiet)
     - /autodiscover... with no auth  -> 401 offering BOTH Basic + NTLM (Basic listed first)
     - /autodiscover... with Basic    -> base64 decode user:pass             (PLAINTEXT, best case)
     - /autodiscover... with NTLM T1  -> Type2 challenge -> capture Type3     -> NTLMv2 hash (crackable)
          |
          v
  Reply with a valid Autodiscover XML (camouflage) so Outlook sees "success"
          |
          v
  Save creds / hashes to SD, flash the LED + beep, update the capture screen
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Microsoft Outlook finds its mail settings through the <b>Autodiscover</b> protocol, probing a series of
predictable URLs (<code>autodiscover.&lt;domain&gt;/autodiscover/autodiscover.xml</code> and similar) and
authenticating along the way. This module stands up a rogue AP (using <code>clonedSSID</code>, or
<code>Evil-Cardputer</code> if none is set, with the captive-portal password if one is configured, otherwise
open), a <b>wildcard DNS</b> server that points every name at <code>192.168.4.1</code>, and a raw HTTP server
on port 80 (the shared <code>proxy</code> <code>WiFiServer</code>).
</p>
<p>
To stay stealthy it answers the usual OS <b>connectivity probes</b> with the expected replies so devices show
"Connected" and Outlook proceeds: <code>/wpad.dat</code> returns a <code>DIRECT</code> PAC (so Windows stops
looping on proxy config), Windows NCSI (<code>/connecttest.txt</code>, <code>/ncsi.txt</code>, <code>/fwlink</code>),
Android (<code>/generate_204</code>, <code>/gen_204</code>), Apple (<code>/hotspot-detect.html</code>,
<code>/library/test/success.html</code>) and Chrome / misc (<code>/success.txt</code>,
<code>/check_network_status.txt</code>). An <code>HTTPS CONNECT</code> (from Teams and the like) is cleanly
refused with a 400 - there is no TLS MitM. Anything else that is not an Autodiscover path gets a plain
<code>404</code>.
</p>
<p>
When a request hits an <code>/autodiscover</code> path with <b>no credentials yet</b>, the server replies
<b>401</b> offering <b>both</b> schemes - <code>WWW-Authenticate: Basic</code> <i>and</i>
<code>WWW-Authenticate: NTLM</code>, with <b>Basic listed first</b> so older/misconfigured clients (roughly
Outlook 2010 - 2019 era) pick it and send plaintext immediately. The connection closes, and Outlook reconnects
on a fresh TCP connection carrying an <code>Authorization</code> header:
</p>
<ul>
  <li><b>Basic Auth (best case)</b> - the server base64-decodes <code>user:password</code> and captures the
      <b>plaintext</b> credentials. The email address comes from the POST body's
      <code>&lt;EMailAddress&gt;</code> tag, or is rebuilt from the username and the <code>Host</code>-derived
      domain (<code>autodiscover.domain.com</code> &rarr; <code>domain.com</code>).</li>
  <li><b>NTLM (fallback)</b> - on an NTLM <b>Type 1</b> it replies <code>401</code> with a
      <code>WWW-Authenticate: NTLM</code> <b>Type 2</b> challenge and keeps the connection alive, reads the
      <b>Type 3</b> response on the same socket, and extracts the <b>NTLMv2 hash</b> (user, domain, server
      challenge, NT-proof + blob) in hashcat format. A rare direct Type 3 is also handled.</li>
</ul>
<p>
In every case it then returns a <b>valid Autodiscover XML response</b> (a plausible EXCH account pointing at
<code>mail.&lt;domain&gt;</code>) so the client believes autoconfiguration succeeded and nothing looks wrong.
Each capture triggers an LED flash (<b>blue</b> for Basic, <b>purple</b> for NTLM) and a beep, and the
on-screen UI switches from a "waiting" radar animation to a capture view with running Basic / NTLMv2 counts
and the last user seen.
</p>

<hr/>

<h2>📦 What It Captures</h2>
<table>
  <tr><th>Auth path</th><th>Result</th></tr>
  <tr><td>Basic Auth</td><td>Plaintext <code>user</code> + <code>password</code>, plus email and domain (best case)</td></tr>
  <tr><td>NTLM Type1 &rarr; Type2 &rarr; Type3</td><td>NTLMv2 hash in hashcat format (<code>-m 5600</code>), with user + domain</td></tr>
</table>

<hr/>

<h2>💾 Outputs (SD)</h2>
<ul>
  <li><code>/evil/autodiscover_creds.txt</code> - human-readable blocks for <b>both</b> Basic-Auth plaintext
      (timestamp, email, user, password, domain, client IP) and NTLMv2 capture notes (with the hashcat crack
      hint).</li>
  <li><code>/evil/NTLM/ntlm_hashes.txt</code> - the NTLMv2 hashes in <b>hashcat format</b>, one per line
      (<code>user::domain:serverChallenge:NTproof:blob</code>), ready for <code>hashcat -m 5600</code>. This is
      the same shared store the project's Responder-style capture uses.</li>
  <li>Basic-Auth creds are <b>also</b> stored through the shared credential store (<code>saveCredentials</code>,
      tagged <code>Autodiscover-Basic</code>).</li>
</ul>

<hr/>

<h2>🎛️ Controls</h2>
<ol>
  <li>Open <b>Autodiscover Abuse</b> from the menu - it brings up the AP, the wildcard DNS and the HTTP server.</li>
  <li>Wait for a client to join and for Outlook / a mail client to run Autodiscover.</li>
  <li>The screen shows a waiting animation, then a capture view (last user, type, Basic / NTLMv2 counts),
      updated every ~500 ms.</li>
  <li><code>BACKSPACE</code> stops it and prints a summary (Basic plaintext total + NTLMv2 hash total, and that
      captures were saved to SD).</li>
</ol>

<hr/>

<h2>🛠️ Usage Walkthrough</h2>
<ol>
  <li>(Optional) Clone a believable SSID first so the rogue AP looks like the target's network; otherwise it
      broadcasts as <code>Evil-Cardputer</code>. Set a captive-portal password if you want the AP to be WPA2.</li>
  <li>Launch <b>Autodiscover Abuse</b> and get a test machine to join the AP.</li>
  <li>Trigger an Outlook profile add / autoconfig (or just let a client that already uses Autodiscover retry).
      Watch the LED: <b>blue</b> = a plaintext Basic login landed, <b>purple</b> = an NTLMv2 hash landed.</li>
  <li>Stop with <code>BACKSPACE</code>. Read <code>/evil/autodiscover_creds.txt</code> for the plaintext, and
      feed <code>/evil/NTLM/ntlm_hashes.txt</code> to <code>hashcat -m 5600</code> (or the on-device
      <a href="crackntlmv2">Crack NTLMv2</a> module).</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>AP</td><td>softAP on 192.168.4.1, SSID = <code>clonedSSID</code> or <code>Evil-Cardputer</code>, channel 1, up to 10 clients, optional captive-portal password (WPA2 if set, else open)</td></tr>
  <tr><td>DNS</td><td>Wildcard <code>*</code> &rarr; AP IP (every hostname)</td></tr>
  <tr><td>HTTP</td><td>Raw server on port 80 (shared <code>proxy</code> WiFiServer)</td></tr>
  <tr><td>No-auth path</td><td>401 offering <b>both</b> Basic + NTLM, <b>Basic first</b>; <code>Connection: close</code> so the client reconnects with an Authorization header</td></tr>
  <tr><td>Basic Auth</td><td>base64-decoded to plaintext <code>user:password</code>; email from POST body <code>&lt;EMailAddress&gt;</code> or rebuilt from user + Host domain</td></tr>
  <tr><td>NTLM</td><td>Type1 &rarr; Type2 challenge (connection kept alive) &rarr; Type3 on the same socket; direct Type3 also handled; NTLMv2 saved in hashcat 5600 format</td></tr>
  <tr><td>Camouflage</td><td>Valid Autodiscover XML (EXCH account at <code>mail.&lt;domain&gt;</code>) returned on success; connectivity probes answered; CONNECT &rarr; 400; everything else 404</td></tr>
  <tr><td>Feedback</td><td>LED blue (Basic) / purple (NTLM) + beep per capture; live on-screen Basic / NTLMv2 counts</td></tr>
  <tr><td>Scope</td><td>Authorized testing only</td></tr>
</table>

<hr/>

<h2>📝 Gotchas &amp; Notes</h2>
<ul>
  <li><b>Basic plaintext is the jackpot</b>, and it depends on the client choosing Basic. The 401 lists Basic
      <i>before</i> NTLM precisely so legacy/misconfigured Outlook profiles send plaintext; hardened/modern
      clients fall back to NTLM and you get a (crackable) hash instead.</li>
  <li><b>No TLS interception.</b> <code>CONNECT</code> is refused with a 400 - this is a plaintext-HTTP /
      challenge trick, not an HTTPS MitM.</li>
  <li><b>Connectivity probes are answered on purpose.</b> Returning <code>DIRECT</code> for <code>wpad.dat</code>
      and the expected NCSI / generate_204 / Apple replies stops the OS from looping and keeps the device on the
      AP so Autodiscover actually runs.</li>
  <li><b>The XML is deliberately valid</b> so Outlook reports success and the victim sees nothing wrong after the
      credentials are taken.</li>
  <li><b>NTLMv2, not NTLMv1</b> - the hashes go out as <code>hashcat -m 5600</code>. Pair with a wordlist that
      fits the target.</li>
  <li>The rogue SSID looks more convincing if you clone the target's network name first.</li>
</ul>

<hr/>

<h2>🔗 Related</h2>
<ul>
  <li><a href="Responder">Responder</a> - the LLMNR / NBT-NS / WPAD-style forced-auth capture these NTLMv2
      hashes also come from.</li>
  <li><a href="crackntlmv2">Crack NTLMv2</a> - crack the captured <code>ntlm_hashes.txt</code> on-device.</li>
</ul>
