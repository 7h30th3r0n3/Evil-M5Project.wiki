<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
</head>
<body>
  <h1>UART AutoShell</h1>
<p>
  <strong>UART AutoShell</strong> is a lightweight serial console that lets you
  interface with any TTL-level device directly from the Cardputer’s built-in
  keyboard and IPS display. Ideal for debugging or gaining root shell access on
  embedded targets like routers or IP cameras, it can auto-detect the baudrate
  or let you pick one manually from a keyboard-driven menu.
</p>


  <h2 id="features">Features</h2>
  <ul>
    <li>Automatic baud-rate scan across 300 – 115 200 bps</li>
    <li>Manual baud-rate selection menu</li>
    <li>Non-blocking, per-character echo to both UART and display</li>
    <li>Smooth line-by-line scrolling on the 240 × 135 px screen</li>
    <li>One-keystroke exit (<kbd>`</kbd>) back to the main menu</li>
  </ul>

  <h2 id="usage">Usage</h2>
First you need to connect to an equipment with UART using pin : G1/RX // G2/TX // GND.<br>
Connect the device with cross RX/TX : Cardputer RX go to TX device and Cardputer TX go to RX device.<br><br>

  <ol>
    <li>Flash the firmware to your Cardputer.</li>
    <li>Boot the device and open the main menu.</li>
    <li>Select <strong>UART AutoShell</strong>. The baud-rate picker appears.</li>
    <li>Navigate with <kbd>;</kbd> (up) and <kbd>.</kbd> (down). Press <kbd>Enter</kbd> to select.</li>
    <li>Choose “Auto-detect” or a fixed rate. During auto-detect a spinner shows progress.</li>
    <li>The GPS on UART2 is released and UART1 starts at the selected speed.</li>
    <li>Type commands – each character is echoed; press <kbd>`</kbd> to quit.</li>
  </ol>

  <h2 id="key-bindings">Key bindings</h2>
  <table>
    <thead><tr><th>Key</th><th>Function</th></tr></thead>
    <tbody>
      <tr><td><kbd>Enter</kbd></td><td>Send CRLF and begin a new prompt</td></tr>
      <tr><td><kbd>Del</kbd></td><td>Send backspace (0x08)</td></tr>
      <tr><td><kbd>`</kbd></td><td>Quit AutoShell</td></tr>
      <tr><td><kbd>;</kbd></td><td>Menu up (baud picker)</td></tr>
      <tr><td><kbd>.</kbd></td><td>Menu down (baud picker)</td></tr>
    </tbody>
  </table>

  <h2 id="auto-detection">Auto-detection heuristic</h2>
  <p>
    Each candidate baud-rate is tested for <strong>1.2 s</strong>. The scan accepts a rate when
    <ul>
      <li>≥ 30 bytes are received, and</li>
      <li>printable bytes ≥ 60 % of the total.</li>
    </ul>
    A rotating spinner shows progress during the scan.
  </p>

  <h2 id="scrolling">Scrolling implementation</h2>
  <p>
    Whenever the cursor would move below <code>height – LINE_H</code>, the display is
    scrolled up by one text line using <code>scroll(0, -LINE_H)</code> and the cursor is
    repositioned. This avoids frame-buffer copies and keeps scrolling smooth.
  </p>

  <h2 id="ressources">Ressources</h2>
<ul>
  <li><a href="https://riverloopsecurity.com/blog/2020/01/hw-101-uart/"
         target="_blank">Hardware Hacking 101 – Getting a root shell via UART (Riverloop Security)</a></li>
  <li><a href="https://www.instructables.com/How-to-use-serial-console-recovery-for-OpenWRT/"
         target="_blank">How to Use Serial Console Recovery for OpenWrt (Instructables)</a></li>
  <li><a href="https://openwrt.org/docs/guide-user/troubleshooting/failsafe_and_factory_reset"
         target="_blank">Failsafe Mode &amp; Factory Reset (OpenWrt Wiki)</a></li>
  <li><a href="https://openwrt.org/docs/techref/hardware/port.serial"
         target="_blank">Serial Console / port.serial (OpenWrt Wiki)</a></li>
</ul>

<h3>Cameras & IoT</h3>
<ul>
  <li><a href="https://medium.com/@horrow49/exploiting-uart-to-gain-shell-access-on-a-security-camera-05592eac627a"
         target="_blank">Exploiting UART to Gain Shell Access on a Security Camera (Medium)</a></li>
  <li><a href="https://www.dontpanicblog.co.uk/2025/01/03/shell-access-over-uart/"
         target="_blank">Shell access over UART – Teardown D-Link DCS-932L (Don’t Panic! blog)</a></li>
  <li><a href="https://www.cyberark.com/resources/threat-research-blog/accessing-and-dumping-firmware-through-uart"
         target="_blank">Accessing &amp; Dumping Firmware Through UART (CyberArk Labs)</a></li>
</ul>

<h3>Videos</h3>
<ul>
  <li><a href="https://www.youtube.com/watch?v=HWJddAd2T5Q"
         target="_blank">Finding UART &amp; Getting a Root Shell on a Linux Router</a></li>
  <li><a href="https://www.youtube.com/watch?v=01mw0oTHwxg"
         target="_blank">Hacker’s Guide to UART Root Shells (IoT devices)</a></li>
</ul>
</html>
