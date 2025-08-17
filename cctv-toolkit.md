<div align="center">
  <h1>📹 CCTV Toolkit </h1>
  <p>
    A pentest toolkit for Discover, fingerprint, and sanity-check IP cameras (HTTP/HTTPS, RTSP, ONVIF, RTMP).<br/>
  </p>

<hr/>

<h2>🚀 Workflow</h2>
<pre>
Targets (LAN / Single IP / File)
           │
           ▼
[1] Port Scan → 80/443/8080–8099/8443 · 554/8554 · 1935–1939 · 3702
           │
           ▼
[2] Camera Heuristics → HTTP Server/body + RTSP Server/Public
           │
           ▼
[3] Brand Fingerprint → Hikvision / Dahua / Axis / CP Plus / Generic
           │
           ▼
[4] CVE Hints (internal DB) → NVD links in serial logs
           │
           ▼
[5] Login Pages → common paths (/, /login, /admin, …)
           │
           ▼
[6] Default Creds → only where auth is required (401/403/WWW-Auth)
           │
           ▼
[7] Streams → RTSP DESCRIBE (SDP), HTTP MJPEG/snapshots, RTMP hint
           │
           ▼
[8] Report → /evil/CCTV/CCTV_scan.txt (SD)
</pre>
</div>
<hr/>

<h2>📦 Modules</h2>

<h3>1) Scan Local (LAN)</h3>
<ul>
  <li>ARP sweep → full pipeline per host.</li>
  <li>Output: TFT status + per-host summary in <code>CCTV_scan.txt</code>.</li>
  <li>Use: quick mapping of camera services on a flat LAN.</li>
</ul>

<h3>2) Scan Unique IP (online or LAN)</h3>
<ul>
  <li>Target: one IPv4 (public or private).</li>
  <li>Public IP → adds GeoIP info via ipinfo.</li>
  <li>Runs full pipeline like LAN mode.</li>
</ul>

<h3>3) Scan from FILE</h3>
<ul>
  <li>Reads targets from <code>/evil/CCTV/CCTV_IP.txt</code> (one IP per line).</li>
  <li>Batch mode → pipeline for each entry.</li>
  <li>Pass trough all the IP and report on SD.</li>
</ul>

<h3>4) MJPEG Live Viewer</h3>
<ul>
  <li>Plays MJPEG feeds from <code>CCTV_live.txt</code>:
    <pre>Name | http://ip:port/mjpg/video.mjpg</pre>
  </li>
  <li>Detected endpoint /mjpg/video.mjpg is logged when found on scan</code>:
  </li>
  <li>Top bar: stream name, resolution, compression, FPS.</li>
  <li>Controls:
    <ul>
      <li><code>,</code> / <code>/</code> → prev/next stream</li>
      <li><code>r</code> → toggle resolution</li>
      <li><code>;</code> / <code>.</code> → compression ±</li>
      <li><code>Backspace</code> → exit viewer</li>
    </ul>
  </li>
</ul>

<h3>5) Spycam Detector (Wi-Fi)</h3>
<ul>
  <li>Passive scan for SSIDs (IPCAM, IPC-, PV-, P2P_, HDCAM, …) and OUIs (Bilian, AI-Link, High-Flying…)</li>
  <li>RSSI heuristic → “NEAR” if strong (≥ −40 dBm).</li>
  <li>Beep + LED blink on probable hits.</li>
</ul>

<hr/>

<h2>📁 SD Card Layout</h2>
<pre>
/evil/CCTV/
  CCTV_scan.txt          ← cumulative reports
  CCTV_IP.txt            ← input list (IPs)
  CCTV_credentials.txt   ← default creds (user:pass)
  CCTV_live.txt          ← MJPEG feeds for viewer
</pre>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Context</th><th>Keys</th><th>Action</th></tr>
  <tr><td>Global</td><td>Backspace</td><td>Abort / return</td></tr>
  <tr><td>Menus</td><td>; / .</td><td>Up / Down</td></tr>
  <tr><td>Menus</td><td>Enter</td><td>Select</td></tr>
  <tr><td>MJPEG Viewer</td><td>, / /</td><td>Prev / Next stream</td></tr>
  <tr><td>MJPEG Viewer</td><td>r</td><td>Toggle resolution</td></tr>
  <tr><td>MJPEG Viewer</td><td>; / .</td><td>Compression ±</td></tr>
  <tr><td>Spycam</td><td>Enter / Backspace</td><td>Stop scanning</td></tr>
</table>

<hr/>

<h2>📑 Example Report</h2>
<pre>
----------------------------------------------------------------
Target: 192.168.1.23
Geo: City, CC
Ports: 80,443,554,8554,8080
Brand: Hikvision
Known CVEs: 12
[SERVER] HTTP 192.168.1.23:80 App-Webs/1.0
[RTSP] service: 192.168.1.23:554
rtsp://192.168.1.23:554/Streaming/Channels/101 -> 200
Login pages: 2
Default creds: FOUND
  http://192.168.1.23:80/login  admin:12345
RTSP accessible paths:
  - rtsp://192.168.1.23:554/Streaming/Channels/101
RTSP protected (auth required):
  - rtsp://192.168.1.23:554/Streaming/Channels/1  [401]
</pre>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for authorized audits.<br/>
Short timeouts + auth-gated default-cred checks reduce noise.<br/>
Segmented or TLS-only networks will naturally limit results.
</p>
