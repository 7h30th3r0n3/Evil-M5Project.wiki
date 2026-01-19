<div align="center">
  <h1>📡 IMSI Catcher – EAP-SIM Monitor (Wi-Fi)</h1>
  <p>
    Passive monitoring of <strong>EAP-SIM identity exchanges</strong> to detect potential <strong>IMSI leaks</strong> over Wi-Fi.<br/>
    Built for research, awareness, and <strong>authorized</strong> security testing on the M5Stack Cardputer (ESP32-S3).
  </p>
</div>

<hr/>

<h2>🧠 What is this?</h2>
<p>
This module puts the Cardputer into <strong>Wi-Fi monitor mode</strong> and listens for <strong>EAPOL/EAP</strong> traffic.
When a device performs <strong>EAP-SIM authentication</strong>, the first identity exchange may contain a permanent identifier.
In misconfigured or legacy deployments, this identity can expose the subscriber’s <strong>IMSI</strong> in clear text.
</p>

<p>
The Cardputer displays detected identities live (dashboard) and logs <strong>unique IMSI</strong> entries to the SD card.
This is a <strong>passive monitor</strong>: it does not associate to APs, does not inject frames, and does not modify networks.
</p>

<hr/>
<div align="center">
<h2>🚀 Workflow</h2>
<pre>
Wi-Fi Channel(s)
      │
      ▼
[1] Monitor Mode (Promiscuous Sniffer)
      │
      ▼
[2] Detect EAPOL (802.1X) Frames
      │
      ▼
[3] Identify EAP-Response/Identity (EAP Type: Identity)
      │
      ▼
[4] Extract IMSI-like Identity (when present)
      │
      ▼
[5] Live Dashboard + SD Log (unique only)
</pre>
</div>
<hr/>

<h2>🧪 What you can observe</h2>
<ul>
  <li><strong>Unique IMSI</strong>: how many distinct identities were found (de-duplicated)</li>
  <li><strong>Total IMSI</strong>: how many identity frames were observed overall (can include repeats)</li>
  <li><strong>Channel</strong>: current Wi-Fi channel (manual or auto hopping)</li>
  <li><strong>Last seen</strong>: most recent MAC + identity captured</li>
  <li><strong>Scroll list</strong>: recent unique identities (MAC + IMSI)</li>
</ul>

<p>
When no identity is captured yet, the module shows a small idle animation to confirm it’s running.
</p>

<hr/>

<h2>⌨️ Controls</h2>
<ul>
  <li><strong>,</strong> → Previous channel</li>
  <li><strong>/</strong> → Next channel</li>
  <li><strong>o</strong> → Toggle automatic channel hopping (fast scan across channels 1–13)</li>
  <li><strong>;</strong> → Scroll up</li>
  <li><strong>.</strong> → Scroll down</li>
  <li><strong>BACKSPACE</strong> → Exit (return to menu)</li>
</ul>

<hr/>

<h2>📁 Output Files</h2>
<p>
Unique identities are logged to:
</p>

<pre>
/evil/IMSI-catched.txt
</pre>

<p>
Format:
</p>
<ul>
  <li><strong>MAC SRC</strong> – device that sent the identity</li>
  <li><strong>MAC DST</strong> – destination MAC (802.11 aware parsing)</li>
  <li><strong>IMSI</strong> – extracted identity string (truncated safely when needed)</li>
</ul>

<p>
<strong>Note:</strong> this file may contain sensitive identifiers. Handle it like confidential data.
</p>

<hr/>

<h2>🧬 Technical Background (FreeWifi_secure case study)</h2>
<p>
This module was inspired by the real-world discovery that helped explain why <strong>FreeWifi_secure</strong> became a privacy liability.
FreeWifi_secure used <strong>EAP-SIM</strong> so Free Mobile subscribers could authenticate automatically using their SIM card.
</p>

<p>
The core issue: during the first step of EAP-SIM, the client answers an <strong>EAP-Request/Identity</strong> with an
<strong>EAP-Response/Identity</strong>. In the affected scenario, devices replied with a <strong>permanent identity</strong>
(the IMSI) in clear text, <em>before</em> any protected tunnel exists.
This makes passive capture possible by anyone in Wi-Fi range.
</p>

<p>
In practice, the identity often looks like an IMSI followed by a 3GPP NAI domain, for example:
</p>

<pre>
20815XXXXXXXXXX@wlan.mnc015.mcc208.3gppnetwork.org
</pre>

<p>
If a deployment does not implement protected identities (pseudonyms/temporary identities),
a phone can effectively “announce” a stable identifier every time it reconnects.
</p>

<hr/>

<h2>🛡️ Mitigations & Safety Notes</h2>
<ul>
  <li><strong>Users:</strong> remove/forget legacy SIM-based Wi-Fi SSIDs that auto-connect.</li>
  <li><strong>Operators / Deployments:</strong> enforce protected identities (pseudonyms) and treat identity exposure as a privacy issue.</li>
  <li><strong>Security teams:</strong> consider EAP identity traffic as sensitive and monitor legacy SSIDs still broadcasting SIM-based auth.</li>
</ul>

<hr/>

<h2>❓ FAQ</h2>

<h3>Is this a cellular IMSI catcher (fake base station)?</h3>
<p>
No. This is a <strong>Wi-Fi sniffer</strong> that passively observes EAP identity exchanges.
It does not emulate cell towers and does not interact with mobile radio protocols.
</p>

<h3>Does it decrypt Wi-Fi traffic?</h3>
<p>
No. It only reads identity information when it appears in clear text during the EAP identity phase.
</p>

<h3>Why does it sometimes show nothing?</h3>
<p>
Most networks do not use EAP-SIM, and properly configured deployments do not expose permanent identities.
You will only see results if EAP identity frames are present on the channel and contain an extractable identity.
</p>

<hr/>

<h2>📚 Reference Article (full technical write-up)</h2>
<p>
Full disclosure, packet-level details, impact discussion, and mitigations:
</p>

<p>
👉 <a href="https://7h30th3r0n3.fr/the-vulnerability-that-killed-freewifi_secure/" target="_blank">
The vulnerability that killed FreeWifi_secure
</a>
</p>

<hr/>

<p style="border:2px solid #ff003c; padding:12px; background:#12000a;">
  ⚠️🚨 <strong>LEGAL & AUTHORIZATION WARNING</strong> 🚨⚠️<br/><br/>
  This module captures sensitive authentication identifiers. You <strong>MUST</strong> use it only on networks you own
  or where you have <u>explicit written authorization</u> to test.<br/><br/>
  Unauthorized interception of authentication traffic may be illegal and may violate privacy regulations.
</p>
