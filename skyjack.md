<div align="center">
  <h1>🛩️ SkyJack - Parrot AR.Drone Takeover</h1>
  <p>
    Reimplementation of the original <strong>SkyJack</strong> attack by Samy Kamkar.<br/>
    Demonstrates Wi-Fi control takeover of legacy Parrot AR.Drone platforms.
  </p>
</div>

<hr/>

<h2>📜 Historical Context</h2>
<p>
In 2013, security researcher <strong>Samy Kamkar</strong> released
<strong>SkyJack</strong>, a proof-of-concept attack demonstrating how
<strong>Parrot AR.Drone</strong> devices could be taken over wirelessly.
</p>

<p>
The drones exposed an <strong>open Wi-Fi access point</strong> with
<strong>no authentication</strong> and accepted plaintext control commands
over UDP/TCP.
</p>

<p>
SkyJack showed that:
</p>
<ul>
  <li>Drones could be forcibly disconnected from their controller</li>
  <li>An attacker could reconnect faster than the legitimate pilot</li>
  <li>Flight control commands could be injected remotely</li>
</ul>

<p>
This module is a modern ESP32-based educational reimplementation of that concept.
</p>

<hr/>

<h2>🎯 Target Devices</h2>
<ul>
  <li>Parrot AR.Drone 1.0</li>
  <li>Parrot AR.Drone 2.0</li>
</ul>

<p>
These models expose:
</p>
<ul>
  <li>Open Wi-Fi network (no encryption)</li>
  <li>Static IP gateway (<code>192.168.1.1</code>)</li>
  <li>AT command interface on port <code>5556</code></li>
</ul>

<hr/>
<div align="center">
<h2>🚀 Attack Workflow</h2>

<pre>
[1] Channel-by-channel Wi-Fi scan
           │
           ▼
[2] Detect Parrot AR.Drone SSID/BSSID
           │
           ▼
[3] Send targeted 802.11 deauthentication frames
           │
           ▼
[4] Force disconnect of legitimate controller
           │
           ▼
[5] Connect to drone open Wi-Fi
           │
           ▼
[6] Send AT commands (EMERGENCY / LAND)
           │
           ▼
[7] Release control and exit
</pre>
</div>
<hr/>

<h2>🧠 Technical Overview (High-Level)</h2>

<ul>
  <li><strong>Wi-Fi scanning</strong>: brute-force scan across channels 1–13</li>
  <li><strong>Vendor detection</strong>: BSSID prefix matching (Parrot OUIs)</li>
  <li><strong>Deauthentication</strong>: raw 802.11 management frames</li>
  <li><strong>Fast reconnection</strong>: ESP32 STA connects before pilot</li>
  <li><strong>AT commands</strong>: plaintext flight control protocol</li>
</ul>

<p>
The goal is not long-term hijacking but <strong>demonstrating loss of control</strong>
on insecure wireless systems.
</p>

<hr/>

<h2>🖥️ User Interface</h2>
<p>
The Cardputer displays a live scrolling console:
</p>

<ul>
  <li>Channel scan progress</li>
  <li>Drone detection (SSID / BSSID / channel)</li>
  <li>Deauthentication status</li>
  <li>Connection attempts</li>
  <li>Command injection feedback</li>
</ul>

<p>
All actions are also logged to the serial console.
</p>

<hr/>

<h2>📡 Commands Sent</h2>
<p>
Once connected, the module sends:
</p>

<ul>
  <li><strong>EMERGENCY</strong>: immediately stops motors</li>
  <li><strong>LAND</strong>: forces landing sequence</li>
</ul>

<p>
These commands are sent multiple times to ensure reception.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3>❔ Is this still exploitable today?</h3>
<p>
No. Modern drones use encrypted links, authentication, and signed firmware.
This attack applies only to <strong>legacy Parrot AR.Drone models</strong>.
</p>

<h3>❔ Does this permanently hijack the drone?</h3>
<p>
No. Control is temporary and ends when the module disconnects.
</p>

<h3>❔ Is this exploiting a vulnerability?</h3>
<p>
Yes — a <strong>design-level vulnerability</strong>:
lack of authentication and trust in Wi-Fi connectivity.
</p>

<h3>❔ Why include this module?</h3>
<p>
This feature is included for:
</p>
<ul>
  <li>Security education</li>
  <li>Historical research</li>
  <li>Demonstrating why authentication matters</li>
  <li>Wireless attack surface awareness</li>
</ul>

<hr/>

<h2>⚠️ Legal & Safety Warning</h2>

<div style="border:2px solid #ff4444;padding:14px;background:#220000;color:#ffcccc">
  <strong>⚠️ WARNING</strong><br/><br/>
  This module interacts with airborne devices.<br/>
  <br/>
  <strong>Do NOT use near people, animals, or property.</strong><br/>
  <br/>
  Use this feature <strong>only</strong> on devices you own or have
  explicit written authorization to test.<br/>
  <br/>
  Unauthorized interference with drones may be illegal and dangerous.
</div>

<hr/>

<h2>📚 References</h2>
<ul>
  <li>
    Samy Kamkar — <em>SkyJack: Autonomous Drone Hijacking</em><br/>
    <a href="https://samy.pl/skyjack/" target="_blank">https://samy.pl/skyjack/</a>
  </li>
  <li>
    DEF CON 21 — SkyJack Presentation
  </li>
  <li>
    Parrot AR.Drone Developer Documentation (legacy)
  </li>
</ul>

<hr/>

<p><em>
SkyJack remains a landmark demonstration of how convenience-first design
can completely undermine security.
</em></p>
