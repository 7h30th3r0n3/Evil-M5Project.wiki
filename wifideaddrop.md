<div align="center">
  <h1>📦 WiFi Dead Drop</h1>
  <p>
    Anonymous file & message drop over Wi-Fi using a captive portal.<br/>
    Turn your Evil-Cardputer into a temporary, offline, wireless dead drop.
  </p>
</div>

<hr/>

<h2>🧠 Concept</h2>
<p>
A <strong>Dead Drop</strong> is a classic intelligence and underground technique used to
exchange information <em>without direct contact</em>.
</p>

<p>
The <strong>WiFi Dead Drop</strong> module recreates this idea digitally:
a temporary Wi-Fi access point exposing a captive portal where anyone nearby
can <strong>upload files</strong>, <strong>download deposits</strong>, or <strong>leave notes</strong>
without authentication or prior setup.
</p>

<p>
Everything happens locally, offline, and disappears as soon as the device is stopped.
</p>

<hr/>
<div align="center">
<h2>🚀 Workflow</h2>

<pre>
[1] Evil-Cardputer starts a Wi-Fi Access Point
           │
           ▼
[2] Captive Portal Triggered (Android / iOS / Windows)
           │
           ▼
[3] Landing Page
    - Upload files
    - Leave text notes
           │
           ▼
[4] Files stored on SD card
    /evil/deaddrop/
           │
           ▼
[5] Other clients can browse and download deposits
           │
           ▼
[6] Live Dashboard on device
    - Clients
    - Uploads / Downloads
    - Files
    - Throughput
</pre>
</div>
<hr/>

<h2>📡 Features</h2>
<ul>
  <li>📶 Wi-Fi Access Point with cloned SSID</li>
  <li>🌐 Captive portal compatible with Android, iOS and Windows</li>
  <li>📤 Anonymous file uploads (any type)</li>
  <li>📥 Public "View Deposits" page: lists uploaded files to download <b>and renders the notes</b> left by visitors</li>
  <li>📝 Anonymous text notes (append-only), shown right in the Deposits page</li>
  <li>📎 Upload page shows the selected file name and size before sending</li>
  <li>📊 Real-time on-device dashboard</li>
  <li>📈 Live throughput graphs (upload / download)</li>
  <li>💾 SD card storage</li>
  <li>🧹 Graceful shutdown (waits for active transfers)</li>
</ul>

<hr/>

<h2>🖥️ On-Device Dashboard</h2>
<p>
While the Dead Drop is active, the Cardputer displays a live dashboard:
</p>

<ul>
  <li><strong>Clients</strong>: number of connected devices</li>
  <li><strong>Uploads</strong>: total completed uploads</li>
  <li><strong>Downloads</strong>: number of file downloads served</li>
  <li><strong>Files</strong>: uploaded files on the card (the <code>notes.txt</code> store is not counted)</li>
  <li><strong>IO Throughput</strong>: KB/s upload & download</li>
</ul>

<p>
Small sparklines show activity evolution over time for:
</p>
<ul>
  <li>Connected clients</li>
  <li>Upload bandwidth</li>
  <li>Download bandwidth</li>
</ul>

<hr/>

<h2>📁 Storage Layout</h2>
<p>
All content is stored on the SD card:
</p>

<pre>
/evil/deaddrop/
 ├── file1.bin
 ├── picture.jpg
 ├── document.pdf
 └── notes.txt
</pre>

<ul>
  <li><code>notes.txt</code> contains all submitted text notes (append-only); they are rendered in the "View Deposits" page, not listed as a downloadable file</li>
  <li>Files are saved with sanitized filenames to prevent path traversal</li>
</ul>

<hr/>

<h2>🌍 Captive Portal Behavior</h2>
<p>
The module answers common OS connectivity checks to force captive portal display:
</p>

<ul>
  <li><strong>Android</strong>: <code>/generate_204</code>, <code>/gen_204</code></li>
  <li><strong>iOS</strong>: <code>/hotspot-detect.html</code></li>
  <li><strong>Windows</strong>: <code>/ncsi.txt</code>, <code>/connecttest.txt</code></li>
</ul>

<p>
Any unknown request is redirected to the landing page.
</p>

<hr/>

<h2>🔐 Security Model</h2>
<p>
This module is intentionally minimal and anonymous:
</p>

<ul>
  <li>No authentication</li>
  <li>No encryption at application level</li>
  <li>No logging of client identities</li>
  <li>No IP storage</li>
</ul>

<p>
It is designed for:
</p>
<ul>
  <li>Demonstrations</li>
  <li>Training labs</li>
  <li>Field experiments</li>
  <li>Awareness of captive portal abuse patterns</li>
</ul>

<hr/>

<h2>❓ FAQ</h2>

<h3>❔ Is this persistent?</h3>
<p>
No. The Dead Drop exists only while the module is running.
Stopping it shuts down the access point and server.
</p>

<h3>❔ Is encryption used?</h3>
<p>
No. Traffic is plain HTTP over Wi-Fi.
This is intentional to keep the setup simple and compatible with captive portals.
</p>

<h3>❔ Can uploads be interrupted?</h3>
<p>
Yes. The system tracks active transfers and performs a graceful shutdown,
allowing in-flight uploads/downloads to complete when exiting.
</p>

<h3>❔ Is this exploiting anything?</h3>
<p>
No. This module does not exploit vulnerabilities.
It demonstrates how captive portals can be used as anonymous exchange points.
</p>

<hr/>

<p><em>
WiFi Dead Drop is a practical illustration of how simple wireless infrastructure
can be repurposed for anonymous data exchange.
</em></p>
