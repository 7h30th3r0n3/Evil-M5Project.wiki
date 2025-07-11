<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
</head>
<body>
  <h1>UART AutoShell</h1>
  <p><em>Last updated: 11 July 2025</em></p>

  <p>
    <strong>UART AutoShell</strong> is a mini console application for the
    <a href="https://m5stack.com/products/cardputer">M5Stack Cardputer</a> that lets you
    monitor and control any TTL-level serial device directly from the Cardputer’s built-in
    keyboard and IPS display. It automatically detects the target device’s baudrate or lets
    you pick one manually via a keyboard-navigated menu.
  </p>

  <h2 id="features">Features</h2>
  <ul>
    <li>Automatic baud-rate scan across 300 – 115 200 bps</li>
    <li>Manual baud-rate selection menu</li>
    <li>Non-blocking, per-character echo to both UART and display</li>
    <li>Smooth line-by-line scrolling on the 240 × 135 px screen</li>
    <li>One-keystroke exit (<kbd>`</kbd>) back to the main menu</li>
  </ul>

  <h2 id="hardware">Hardware & Library Requirements</h2>
  <ul>
    <li>M5Stack Cardputer (ESP32-S3)</li>
    <li>UART1 on <code>GPIO1</code> (RX) and <code>GPIO2</code> (TX)</li>
    <li><a href="https://github.com/m5stack/M5Cardputer">M5Cardputer Arduino library</a> ≥ 1.1.0</li>
  </ul>

  <h2 id="file-structure">File structure</h2>
  <pre><code>src/
 └── AutoShell.ino   ← this file (see repository)
</code></pre>

  <h2 id="usage">Usage</h2>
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

</html>
