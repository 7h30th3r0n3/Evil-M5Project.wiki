<div align="center">
  <h1>📶 Beacon Attack</h1>
  <p>
    Generate multiple fake Wi-Fi SSIDs around you to confuse scanners, demo rogue AP behavior, or stress-test wireless tools.<br/>
    Uses <code>CustomBeacons</code> entries from <code>config.txt</code> for flexible control.
  </p>
</div>

<hr/>

<h2>⚠️ Legal & Safety</h2>
<p>
This feature transmits forged beacon frames that appear as Wi-Fi networks.  
Use <b>only in controlled environments</b> where you have explicit authorization.  
It is intended for education, red-team demos, and protocol testing — not unauthorized disruption.
</p>

<hr/>

<h2>💡 What It Does</h2>
<ul>
  <li>Broadcasts fake SSIDs by sending Wi-Fi <code>Beacon Frames</code>.</li>
  <li>SSID names are configured in:
    <ul>
      <li><code>/evil/config/config.txt</code> → key <code>CustomBeacons</code>, separated by commas</li>
    </ul>
  </li>
  <li>Nearby devices will see dozens of “phantom” networks in their Wi-Fi scan list.</li>
</ul>

<hr/>

<h2>🚀 Quick Start</h2>
<ol>
  <li>Edit <code>/evil/config/config.txt</code>:
    <br/><code>CustomBeacons=Never,Gonna,Give,You,Up,Let,You,Down</code></li>
  <li>On device menu → <b>Beacon Attack</b>.</li>
  <li>Stop with <b>Backspace</b> or serial command <code>stop_beacon_attack</code>.</li>
</ol>

<hr/>

<h2>🖥️ Serial Commands</h2>
<ul>
  <li><code>beacon_attack</code> → Start SSID flooding</li>
  <li><code>stop_beacon_attack</code> → Stop SSID flooding</li>
  <li><code>list_beacons</code> → Show currently loaded beacon names from config</li>
  <li><code>select_beacons &lt;index&gt;</code> → Use a specific SSID</li>
</ul>

<hr/>

<h2>🗂️ SD Card Layout</h2>
<pre>
/evil/config/config.txt     ← holds CustomBeacons=... entry
</pre>

<hr/>

<h2>📌 Notes</h2>
<ul>
  <li>Default entry in <code>config.txt</code> is a “Rickroll” string:</li>
</ul>

<pre>
CustomBeacons=Never,Gonna,Give,You,Up,never,gonna,Let,you:,Down,never:,gonna:,Run,Around,And,Desert,you!,never!,gonna!,Make,you-,Cry,never-,gonna-,Say,Goodbye,never<,gonna<,Tell,A,Lie,and<,Hurt,you<
</pre>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Do not use on networks without explicit permission. The authors and maintainers are not responsible for misuse or damage.
</p>
