<div align="center">
  <h1>📡 Wall of AirTags</h1>
  <p>
    A way to know if you are pisted by a Airtag/FindMy/Openhaystack devices!<br/>
    A real‑time Apple FindMy / AirTag scanner and visualizer for Cardputer/M5Stack.<br/>
    Displays discovered trackers, RSSI, trend, distance estimation, payloads, UUIDs,<br/>
    and GAP names when available. Includes scrollable UI, spam frame viewer,<br/>
    SD logging, and BLE event queue isolation for stability.
  </p>
</div>

<hr/>

## 💡 What It Does
<ul>
  <li>Scans BLE traffic and identifies Apple FindMy‑type frames via Manufacturer Data.</li>
  <li>Maintains a table of up to 24 simultaneous AirTags / FindMy beacons.</li>
  <li>Per‑device tracking:
    <ul>
      <li>MAC address</li>
      <li>RSSI (dBm)</li>
      <li>Distance estimation</li>
      <li>Trend (Stable / Closer / Farther)</li>
      <li>Payload (hex) & UUID fallback</li>
      <li>Name (if GAP name present)</li>
      <li>Last‑seen timestamp</li>
    </ul>
  </li>
  <li>Displays:
    <ul>
      <li>Scrollable device list</li>
      <li>Header with total devices</li>
      <li>Spam box showing last raw BLE frame</li>
    </ul>
  </li>
  <li>Persists unique MACs to <code>/evil/airtags.txt</code> on the SD card.</li>
  <li>Uses a FreeRTOS queue to safely process BLE events outside the BLE task.</li>
</ul>

<hr/>

## 🚀 Quick Start (Device UI Flow)
<ol>
  <li><b>Startup</b>
    <ul>
      <li>Initializes BLE scan & event queue</li>
      <li>Loads previous SD logs if present</li>
      <li>Draws header, list area, and spam box</li>
    </ul>
  </li>

  <li><b>Main Screen</b> shows:
    <ul>
      <li><b>MAC / Name</b></li>
      <li><b>RSSI</b></li>
      <li><b>Trend</b></li>
      <li><b>Distance</b></li>
      <li><b>Raw frame (bottom spam box)</b></li>
    </ul>
  </li>

  <li><b>Key Bindings</b>
    <table>
      <tr><th>Key</th><th>Action</th></tr>
      <tr><td><code>;</code></td><td>Scroll up</td></tr>
      <tr><td><code>.</code></td><td>Scroll down</td></tr>
      <tr><td><code>i</code></td><td>Show details of selected AirTag</td></tr>
      <tr><td><b>Backspace</b></td><td>Exit</td></tr>
      <tr><td><b>Enter</b></td><td>Exit</td></tr>
    </table>
  </li>

  <li><b>Detail Screen</b>
    <ul>
      <li>MAC</li>
      <li>RSSI</li>
      <li>Trend</li>
      <li>Distance (meters)</li>
      <li>Name (trimmed)</li>
      <li>UUID (trimmed)</li>
      <li><b>Backspace</b> → return</li>
    </ul>
  </li>
</ol>

<hr/>

## 🧩 Apple FindMy Detection
Detection is performed by parsing BLE Manufacturer Data:

<pre><code>
Vendor ID: 0x4C 0x00 (Apple)
FindMy Frame: 0x12 0x19
Payload must not be blank
</code></pre>

If matched, the device is considered part of the FindMy ecosystem (AirTag, AirPods, accessories, etc.).

<hr/>

## 🗂️ SD Card Layout
<pre>
/evil/airtags.txt
</pre>

<ul>
  <li>Each unique MAC is appended once.</li>
  <li>Format: <code>MAC - RSSI: - Name: - UUID:</code> (when available)</li>
  <li>Useful for tracking audits or forensic work.</li>
</ul>

<hr/>

## 🖥️ On‑Device UI
### List Area
- Shows up to <b>AT_VISIBLE</b> entries at once  
- Auto‑purges items unseen for >7.5 seconds  
- Colors reflect trend:
  - <span style="color:red">Closer</span>
  - <span style="color:green">Stable</span>
  - <span style="color:blue">Farther</span>

### Spam Frame Box
Displays the most recent BLE Manufacturer Data frame in HEX.

### Header
Shows total devices and static title <b>“Wall of AirTags”</b>.

<hr/>

## ⚖️ Disclaimer
This tool does not bypass Apple security, does not decode encrypted FindMy payloads,  
and does not identify owners. It only reveals broadcast metadata already public in BLE advertisements.  
Use responsibly, legally, and ethically.
