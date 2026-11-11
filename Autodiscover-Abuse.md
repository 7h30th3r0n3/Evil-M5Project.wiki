<div align="center">
  <h1>📧 Autodiscover Abuse</h1>
  <p>
    A rogue-AP <strong>Microsoft Autodiscover credential harvester</strong>: it poses as the Autodiscover
    endpoint Outlook looks for and captures plaintext Basic-Auth logins or NTLMv2 hashes from clients.
  </p>
</div>

<hr/>

<h2>⚠️ Legal &amp; Safety</h2>
<p>
This impersonates an email autoconfiguration service to trick Outlook / mail clients into sending their
credentials. It harvests plaintext passwords and NTLMv2 hashes. Only run it on networks and against devices
you own or are explicitly authorized to test. Capturing other people's credentials is illegal in most
jurisdictions.
</p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
  Rogue AP (clonedSSID or "Evil-Cardputer", 192.168.4.1)
          |
          v
  DNS wildcard "*"  ->  all names resolve to the AP
          |
          v
  Raw HTTP server :80
     - connectivity checks (wpad.dat=DIRECT, NCSI, generate_204, Apple, ...) -> keep clients happy / stealthy
     - non-Autodiscover URIs -> 404 (stay quiet)
     - /autodiscover... -> harvest:
          Basic Auth  -> decode base64 user:pass   (plaintext, best case)
          NTLM Type1  -> send Type2 challenge -> capture Type3 -> NTLMv2 hash (crackable)
          |
          v
  Reply with a valid Autodiscover XML (camouflage) so Outlook sees "success"
          |
          v
  Save creds / hashes to SD, flash LED + beep
</pre>

<hr/>

<h2>🎯 How It Works</h2>
<p>
Microsoft Outlook finds its mail settings through the <b>Autodiscover</b> protocol, probing a series of
predictable URLs (<code>autodiscover.&lt;domain&gt;/autodiscover/autodiscover.xml</code> and similar) and
authenticating along the way. This module stands up a rogue AP (using <code>clonedSSID</code>, or
<code>Evil-Cardputer</code> if none, with the captive-portal password if one is set), a <b>wildcard DNS</b>
server that points every name at the AP, and a raw HTTP server on port 80.
</p>
<p>
To stay stealthy it answers the usual OS connectivity probes with the expected replies: <code>/wpad.dat</code>
returns <code>DIRECT</code> (so Windows stops looping on proxy config), plus Windows NCSI
(<code>/connecttest.txt</code>, <code>/ncsi.txt</code>), Android (<code>/generate_204</code>), Apple
(<code>/hotspot-detect.html</code>) and Chrome checks. Anything that is not an Autodiscover path gets a plain
<code>404</code>.
</p>
<p>When a request does hit an <code>/autodiscover</code> path it looks at the <code>Authorization</code> header:</p>
<ul>
  <li><b>Basic Auth (best case)</b> - it base64-decodes the <code>user:password</code> and captures the
      <b>plaintext</b> credentials. The email comes from the POST body (<code>&lt;EMailAddress&gt;</code>) or
      is rebuilt from the user and the Host-derived domain.</li>
  <li><b>NTLM (fallback)</b> - on an NTLM Type 1 it replies <code>401</code> with a <code>WWW-Authenticate:
      NTLM</code> Type 2 challenge, keeps the connection alive, reads the Type 3 response and extracts the
      <b>NTLMv2 hash</b> (crackable offline).</li>
</ul>
<p>
In both cases it then returns a <b>valid Autodiscover XML response</b> so the client believes autoconfiguration
succeeded and nothing looks wrong. Captures trigger an LED flash (blue for Basic, purple for NTLM) and a beep,
and the on-screen UI switches from a "waiting" view to a capture view with running counts.
</p>

<hr/>

<h2>📦 What It Captures</h2>
<table>
  <tr><th>Path</th><th>Result</th></tr>
  <tr><td>Basic Auth</td><td>Plaintext <code>user</code> + <code>password</code>, email and domain</td></tr>
  <tr><td>NTLM Type1 -&gt; Type3</td><td>NTLMv2 hash (hashcat mode 5600), with user + domain</td></tr>
</table>

<hr/>

<h2>💾 Outputs (SD)</h2>
<ul>
  <li><code>/evil/autodiscover_creds.txt</code> - both Basic-Auth plaintext blocks and NTLMv2 capture notes</li>
  <li><code>/evil/NTLM/ntlm_hashes.txt</code> - the NTLMv2 hashes in hashcat format (<code>hashcat -m 5600</code>)</li>
  <li>Basic-Auth creds are also stored through the shared credential store (<code>saveCredentials</code>)</li>
</ul>

<hr/>

<h2>🎛️ Controls</h2>
<ol>
  <li>Open <b>Autodiscover Abuse</b> from the menu (it brings up the AP, wildcard DNS and HTTP server).</li>
  <li>Wait for a client to join and for Outlook / a mail client to run Autodiscover.</li>
  <li>The screen shows a waiting animation, then capture stats (last user, type, Basic / NTLMv2 counts).</li>
  <li><code>BACKSPACE</code> stops it and prints a summary (Basic + NTLMv2 totals).</li>
</ol>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>AP</td><td>softAP on 192.168.4.1, SSID = <code>clonedSSID</code> or <code>Evil-Cardputer</code>, optional captive-portal password</td></tr>
  <tr><td>DNS</td><td>Wildcard <code>*</code> -&gt; AP IP</td></tr>
  <tr><td>HTTP</td><td>Raw server on port 80 (shared <code>proxy</code> WiFiServer)</td></tr>
  <tr><td>Basic Auth</td><td>base64-decoded to plaintext <code>user:password</code></td></tr>
  <tr><td>NTLM</td><td>Type1 -&gt; Type2 challenge -&gt; Type3, NTLMv2 hash saved in hashcat 5600 format</td></tr>
  <tr><td>Camouflage</td><td>Valid Autodiscover XML returned on success; connectivity probes answered; everything else 404</td></tr>
  <tr><td>Scope</td><td>Authorized testing only</td></tr>
</table>
