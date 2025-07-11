<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
</head>
<body>
  <h1>File Manager</h1>


  <h2 id="general">General Overview</h2>
  <p>
    <strong>File Manager</strong> is a lightweight SD-card browser for the
    M5Stack Cardputer.<br> It lets you navigate directories, preview text files,
    and delete files directly from the built-in keyboard and IPS display.<br>
    Smooth vertical scrolling and a nine-line viewport make browsing fast,
    while single-key commands keep file operations snappy.<br>
  </p>




  <h2 id="browse">Directory Browsing</h2>
  <p>
    The file list is rebuilt every time you enter a directory. Folders are
    shown in cyan and suffixed with “/”. If you go above the ninth line the
    viewport scrolls automatically.
  </p>

  <h2 id="keys">Keyboard Cheat Sheet</h2>
  <table>
    <thead><tr><th>Key</th><th>Context</th><th>Function</th></tr></thead>
    <tbody>
      <tr><td><kbd>;</kbd></td><td>List / Preview</td><td>Scroll ↑</td></tr>
      <tr><td><kbd>.</kbd></td><td>List / Preview</td><td>Scroll ↓</td></tr>
      <tr><td><kbd>,</kbd></td><td>Preview</td><td>Scroll ←</td></tr>
      <tr><td><kbd>/</kbd></td><td>Preview</td><td>Scroll →</td></tr>
      <tr><td><kbd>Enter</kbd></td><td>List</td><td>Open on serial</td></tr>
      <tr><td><kbd>p</kbd></td><td>List</td><td>Preview text file</td></tr>
      <tr><td><kbd>d</kbd></td><td>List</td><td>Delete file (with confirm)</td></tr>
      <tr><td><kbd>`</kbd></td><td>Preview</td><td>Exit preview</td></tr>
      <tr><td><kbd>Backspace</kbd></td><td>List</td><td>Return to main menu</td></tr>
    </tbody>
  </table>


  <h2 id="preview">Text-File Preview</h2>
  <p>
    Press <kbd>p</kbd> on any regular file to open a read-only preview.
    The header line shows the filename; the body shows up to nine lines at
    once. Horizontal scroll uses “,” (left) and “/” (right); vertical scroll
    uses the same <kbd>;</kbd>/<kbd>.</kbd> keys as the browser.
  </p>

  <h2 id="delete">File Deletion</h2>
  <p>
    Hitting <kbd>d</kbd> on a regular file pops up a confirmation dialog
    (<em>confirmPopup()</em>). If confirmed, <code>SD.remove()</code> erases
    the file and the list refreshes automatically.
  </p>

  <h2 id="scan">File Scan (open)</h2>
  <p>
    Pressing <kbd>Enter</kbd> on a file streams its contents to the USB-serial
    console via <code>scanFileManager()</code>. Handy for quick hex-dumps or
    log checks without leaving the Cardputer.
  </p>

</body>
</html>
