<div align="center">
  <h1>📡 Probe Attack</h1>
  <p>
    Send randomized or custom-crafted Wi-Fi probe requests to confuse sniffers, bait karma auto attack, or test probe-handling behavior.<br/>
    Uses SD-backed <code>probes.txt</code> in config folder or custom <code>config.txt</code> entries for flexible control.
  </p>

<hr/>

<h2>🎥 Demo</h2>

<a href="https://www.youtube.com/shorts/HxjIs7i9Hjk">
    <img alt="probe attack demo" src="https://img.youtube.com/vi/HxjIs7i9Hjk/0.jpg" width="33%" height="33%"/>
</a>
</div>
<h2>⚠️ Legal & Safety</h2>
<p>
This feature transmits forged probe requests and can disrupt wireless monitoring tools.  
Use <b>only in controlled environments</b> where you have explicit authorization.  
The purpose is education, testing, and red-team demos — not unauthorized attacks.
</p>

<hr/>

<h2>💡 What It Does</h2>
<ul>
  <li>Broadcasts fake Wi-Fi <code>Probe Requests</code> with names from:
    <ul>
      <li><code>/evil/config/config.txt</code> → key <code>CustomProbes</code>, separated by commas</li>
    </ul>
  </li>
  <li>Confuses sniffers by flooding random SSID names.</li>
  <li>Can be stopped anytime via menu (<b>Backspace</b>) or serial command.</li>
</ul>

<hr/>

<h2>🚀 Quick Start</h2>
<ol>
  <li>Edit <code>/evil/config/config.txt (optional) </code>:
    <br/><code>CustomProbes=Never,Gonna,Give,You,Up,Let,You,Down</code></li>
  <li>On device menu → <b>Probe Attack</b>.</li>
  <li>Watch console/logs for probe flood activity.</li>
  <li>Stop with <b>Backspace</b> or serial: <code>stop_probe_attack</code></li>
</ol>

<hr/>

<h2>🖥️ Serial Commands</h2>
<ul>
  <li><code>probe_attack</code> → Start probe flooding</li>
  <li><code>stop_probe_attack</code> → Stop probe flooding</li>
  <li><code>list_probes</code> → Show available probes from <code>probes.txt</code></li>
  <li><code>select_probes &lt;index&gt;</code> → Use specific probe</li>
</ul>

<hr/>

<h2>🗂️ SD Card Layout</h2>
<pre>
/evil/config/config.txt     ← holds CustomProbes=... entry
</pre>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Do not use on networks without explicit permission. The authors and maintainers are not responsible for misuse or damage.
</p>
