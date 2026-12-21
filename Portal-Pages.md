<h1>🔐 Captive Portal pages</h1>

<p>
Evil ships a set of ready-made captive-portal pages. They live in <code>SD-Card-File/sites/</code> in
the repo and must be copied to <code>/evil/sites/</code> on the SD card. In the <strong>Portal</strong>
menu, "Change Portal" lists every <code>.html</code> in that folder; the one you pick is served to any
client that joins the AP. The default page is <code>normal.html</code>.
</p>

<p>
Captured credentials are appended to <code>/evil/credentials.txt</code> and the device flashes its LED on
each capture. See <a href="Captive-Portal-Tutorial">Build your own portal</a> for how the capture works and
how to write your own page.
</p>

<blockquote>
⚠️ <strong>Authorized use only.</strong> These pages demonstrate phishing and client-side techniques for
training and sanctioned assessments. Several of the "dropper" pages are <strong>templates</strong>: they
carry a placeholder payload you replace with your own. Use them only on your own targets or with explicit
written permission.
</blockquote>

<hr>

<h2>🪪 Credential clones (capture email + password)</h2>

<p>These imitate a known login. The victim types an email/username and a password; both are sent to the
device and written to <code>/evil/credentials.txt</code>.</p>

<table>
<tr><th>File</th><th>Impersonates</th></tr>
<tr><td><code>normal.html</code></td><td>Generic ISP / "login to continue" page (the default portal)</td></tr>
<tr><td><code>Evil-M5Project.html</code></td><td>Evil-M5Project branded login</td></tr>
<tr><td><code>FR-Amazon.html</code></td><td>Amazon sign-in (French)</td></tr>
<tr><td><code>FR-Facebook.html</code></td><td>Facebook login (French)</td></tr>
<tr><td><code>FR-Instagram.html</code></td><td>Instagram login (French)</td></tr>
<tr><td><code>FR-Microsoft.html</code> / <code>US-Microsoft.html</code></td><td>Microsoft account sign-in (FR / EN)</td></tr>
<tr><td><code>FR-Netflix.html</code></td><td>Netflix login (French)</td></tr>
<tr><td><code>FR-New-google.html</code> / <code>US-New-google.html</code></td><td>Google account sign-in (FR / EN)</td></tr>
<tr><td><code>FR-Twitch.html</code></td><td>Twitch login (French)</td></tr>
<tr><td><code>FR-WhatsApp.html</code></td><td>WhatsApp Web login (French)</td></tr>
<tr><td><code>FR-X.html</code></td><td>X / Twitter login (French)</td></tr>
<tr><td><code>FR-YouTube.html</code></td><td>YouTube login (French)</td></tr>
<tr><td><code>US-Starbucks.html</code></td><td>Starbucks account sign-in (EN)</td></tr>
</table>

<hr>

<h2>🕵️ Info and cookie stealers</h2>

<table>
<tr><th>File</th><th>What it does</th></tr>
<tr>
  <td><code>FR-AutoInfoStealer.html</code><br><code>US-AutoInfoStealer.html</code></td>
  <td>Poses as a "general knowledge quiz". While the victim plays, it silently collects a browser
      fingerprint (user agent, platform, language, CPU cores, device memory, network type, screen size,
      battery, and a geolocation prompt) and exfiltrates it to the device packed into the credential
      fields. No password is phished; the capture channel is reused to log device info.</td>
</tr>
<tr>
  <td><code>FR-WebSiphonCookie.html</code><br><code>US-WebSiphonCookie.html</code></td>
  <td>Fake "connecting to the internet" loader. In the background it loads hidden iframes toward a long
      list of popular sites so cookies for those domains hit the device (which intercepts the domains via
      the portal DNS). Reports to the device as <code>?cookies=...&amp;domain=...</code>. See
      <a href="Web-Siphoning-Cookie">Web Siphoning Cookie</a>.</td>
</tr>
</table>

<hr>

<h2>📋 Clipboard-execution lures (ClickFix family)</h2>

<p>These do not phish a password. They trick the victim into running a command themselves by pasting it
from the clipboard. Both ship a <strong>harmless demo payload</strong> you swap for your own.</p>

<table>
<tr><th>File</th><th>Technique</th></tr>
<tr>
  <td><code>ClickFix.html</code></td>
  <td>Fake reCAPTCHA "verification steps". On click it writes a command to the clipboard and instructs the
      victim to press <code>Win</code>+<code>R</code>, <code>Ctrl</code>+<code>V</code>, <code>Enter</code>.
      Demo payload is harmless: <code>curl ascii.live/rick</code>.</td>
</tr>
<tr>
  <td><code>FileFix.html</code></td>
  <td>Fake "HR document access" portal. "Copy Document Path" writes a disguised PowerShell command (padded
      with spaces and a <code>#</code> comment hiding a fake <code>.docx</code> path) to the clipboard; the
      victim pastes it into the File Explorer address bar (<code>Ctrl</code>+<code>L</code>). Demo payload is
      harmless: <code>Start-Process calc.exe</code>.</td>
</tr>
</table>

<hr>

<h2>📦 File droppers</h2>

<p>Each uses a "install this to get WiFi access" lure and serves a file via an in-browser download (Blob),
with no internet needed. The embedded payload is a <strong>placeholder / template</strong>: replace it with
your own before any authorized test.</p>

<table>
<tr><th>File</th><th>Delivers</th></tr>
<tr><td><code>Dropper-apk.html</code></td><td>Lure "install the Wifi-Access app". Serves an Android <strong>APK</strong> (<code>application/vnd.android.package-archive</code>).</td></tr>
<tr><td><code>Dropper-ps1-lolbas.html</code></td><td>Lure "run ConnectWifi.ps1". Downloads a <strong>PowerShell script</strong> (<code>ConnectWifi.ps1</code>), LOLBAS style.</td></tr>
<tr><td><code>Dropper-ClipboardS.html</code></td><td>Lure "run Wifi-Access.bat". Drops a file that launches a <strong>hidden PowerShell</strong> (<code>-WindowStyle Hidden</code>).</td></tr>
<tr><td><code>Dropper-SCStealer.html</code></td><td>Same "Wifi-Access.bat" lure, runs a <strong>Base64-encoded PowerShell</strong>. Built as a template: the page itself explains to paste your own Base64 <code>.ps1</code>.</td></tr>
<tr><td><code>Dropper-CVE-2025-24054.html</code></td><td>Drops a <strong><code>.library-ms</code></strong> file. Opening or extracting it makes Explorer authenticate to an attacker SMB share (<strong>CVE-2025-24054</strong>), leaking the victim's NetNTLM hash. Pairs with the NTLM sniffer / Responder slave.</td></tr>
</table>

<hr>

<h2>🎭 Awareness, fun and filler</h2>

<table>
<tr><th>File</th><th>What it is</th></tr>
<tr><td><code>FR-Holy-Portal.html</code><br><code>US-Holy-Portal.html</code></td><td>Security-awareness page ("do not click!"). A contact form still captures email + password, to show the visitor how easily it happens.</td></tr>
<tr><td><code>US-RickRoll.html</code></td><td>Captures email + password, then rickrolls the visitor (large page with embedded media).</td></tr>
<tr><td><code>snake.html</code></td><td>A playable Snake game. Decoy / filler, captures nothing.</td></tr>
<tr><td><code>WebForkBomb.html</code></td><td>Browser denial-of-service. On load it recursively opens new windows of itself (<code>window.open</code> bomb) behind an "allow pop-ups to connect" message, overwhelming the victim's browser.</td></tr>
</table>

<hr>

<p align="center"><sub>Want to build your own? See <a href="Captive-Portal-Tutorial">Build your own portal</a>.</sub></p>
