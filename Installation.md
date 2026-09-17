<h2>🛠️ Installation</h2>

<p>
Evil-Cardputer can be installed using multiple methods depending on your workflow.
<strong>An SD card with the required files is mandatory in all cases.</strong>
</p>

<hr>


<h3>SD Card Requirement (Mandatory)</h3>

<p>
The M5burner/Launcher/Compile yourself only flashes the firmware.<br>
<strong>All runtime assets must still be present on the SD card.</strong>
</p>

You can download the zip folder directly with :
https://uberguidoz.github.io/DownGit/#/home?url=https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/SD-Card-File

<pre>
/SD
 └── evil/
     ├── IMG/
     ├── sites/
     ├── NTLM/
     ├── config/
     └── ...
</pre>

<p>
Without these files, many features (UI, portals, NTLM, logs, DeadDrop, etc.) will not work.
</p>


<h2>🌐 Installation via Web Flasher (easiest, no install)</h2>

<p>
Flash Evil directly from your browser with <strong>Web Serial</strong> — no M5Burner, no
esptool, nothing to install. This is the fastest way to get started.
</p>

<p>
👉 <strong><a href="https://7h30th3r0n3.github.io/Evil-Flasher/" target="_blank">Open the Evil-Flasher</a></strong>
</p>

<ol>
  <li>Prepare your SD card first (see the mandatory step above).</li>
  <li>Open the flasher in <strong>Chrome</strong> or <strong>Edge</strong> on a desktop
      (Windows / macOS / Linux). Firefox, Safari, iOS and Android are not supported.</li>
  <li>Connect your device over USB and select it in the list.</li>
  <li>Click <strong>Install</strong>, pick the serial port, and let it flash.</li>
</ol>

<p>
Supported devices: M5Cardputer, Cardputer ADV, M5AtomS3, CoreS3 / SE, Core2, Fire,
StickC Plus/Plus2, CYD (1×/2×USB), and the AWOK Dual ESP32 Mini v2 port.
The firmware is served straight from this repository's <code>binaries/</code> folder.
</p>

<hr>


<h2>🔥 Installation via M5Burner (Direct Flash)</h2>

<p>This is the classic and simplest method.</p>

<ol>
  <li>Connect your device to your computer.</li>

  <li>
    Download <strong>M5Burner</strong> from the official M5Stack website:<br>
    <a href="https://docs.m5stack.com/en/download" target="_blank">
      https://docs.m5stack.com/en/download
    </a>
  </li>

  <li>
    Prepare your SD card:
    <ul>
      <li>Copy all required files into an <code>evil/</code> folder at the SD root</li>
      <li><strong>This step is mandatory</strong></li>
    </ul>
  </li>

  <li>Insert the SD card into your device.</li>
  <li>Open M5Burner.</li>
  <li>Search for <code>evil-</code>.</li>
  <li>Select the firmware matching your device.</li>
  <li>Click <strong>Download</strong> and then <strong>Flash</strong>.</li>
</ol>

<hr>


<h2>🚀 Installation via Launcher </h2>

<p>
You can install Evil-Cardputer using the community <strong>Launcher</strong> by
<a href="https://github.com/bmorcelli/Launcher" target="_blank">bmorcelli</a>.
This launcher is also available directly inside <strong>M5Burner</strong>.
</p>

<p>
This method allows you to <strong>download and flash the Evil-Cardputer binary easily</strong>,
without compiling the project yourself and run multiple firmware without using a PC by switching between binaries.
</p>

<h3>Steps</h3>

<ol>
  <li>Connect your M5Stack device to your computer.</li>

  <li>
    Install the Launcher:
    <ul>
      <li>
        Either clone it from GitHub:<br>
        <a href="https://github.com/bmorcelli/Launcher" target="_blank">
          https://github.com/bmorcelli/Launcher
        </a>
      </li>
      <li>
        Or flash it directly from <strong>M5Burner</strong>
        (search for <code>Launcher</code>)
      </li>
    </ul>
  </li>

  <li>Start the Launcher on your device.</li>

  <li>
    Use the Launcher menu to download and flash the
    <strong>Evil-Cardputer binary</strong>.
  </li>

  <li>
    ⚠️ <strong>Important:</strong>  
    Even when using the Launcher, you <strong>MUST</strong> prepare the SD card manually.
  </li>
</ol>

<hr>
<h3>🧩 Compile Yourself</h3>

<ol>
  <li>Connect your device to your computer.</li>

  <li>Open the Arduino IDE and load the provided code.</li>

  <li>
    Ensure the Board tutorial from M5 and the following libraries are installed:
    <ul>
      <li><code>Adafruit_NeoPixel</code></li>
      <li><code>ArduinoJson</code></li>
      <li><code>ESPping</code></li>
      <li><code>IniFile</code></li>
      <li><code>M5GFX</code></li>
      <li><code>M5Unified</code></li>
      <li><code>TinyGPSPlus</code></li>
      <li><code>esp8266audio</code></li>
    </ul>
    Follow these official tutorials:
    <ul>
      <li>
        <a href="https://docs.m5stack.com/en/arduino/arduino_board" target="_blank">
          Arduino Board Setup
        </a>
      </li>
      <li>
        <a href="https://docs.m5stack.com/en/arduino/arduino_library" target="_blank">
          Arduino Library Installation
        </a>
      </li>
    </ul>
  </li>

  <li>
    Ensure the ESP32 and M5Stack board definitions are installed.<br>
    <strong>Note:</strong> Errors occur with ESP32 version
    <code>3.0.0-alpha3</code> for non-M5Stack devices.<br>
    Please use M5Stack boards with ESP32 version
    <strong>2.1.4 or below</strong>.
  </li>

  <li>
    Place the necessary SD file content at the root of the SD card.
    This is required to access the <code>IMG</code> startup and
    <code>sites</code> folders.<br><br>
    ⚠️ <strong>Important:</strong><br>
    The SD card files must now be placed inside a folder named
    <code>evil</code> at the root of the SD card.
  </li>

  <li>
    (Optional) Edit <code>theme.ini</code> on the SD card to customize
    your device color theme.<br>
    <em>Only supported for Cardputer for now. Other devices will be
    implemented later.</em>
  </li>

  <li>
    Ensure to run the script located in
    <code>utilities/deauth_prerequisites</code>
    to bypass the ESP32 firmware limitations.
  </li>

  <li>
    Add libraries required for BadUSB functionality.<br>
    See:
    <code>utilities/Bad_Usb_Lib/README.md</code>
  </li>

  <li>Ensure that the baud rate is set to <strong>115200</strong>.</li>

  <li>Ensure that <strong>PSRAM is disabled</strong> in the Tools menu.</li>

  <li>Upload the script to your <strong>M5Core2</strong> device.</li>

  <li>Restart the device if needed.</li>
</ol>

<hr>

<p>
⚠️ <strong>Warning (Cardputer only):</strong><br>
You must change:
</p>

<ul>
  <li>Flash size to <strong>8MB</strong></li>
  <li>
    Partition scheme to
    <code>8M with spiffs (3MB APP / 1.5MB SPIFFS)</code>
  </li>
</ul>

<p>
Otherwise, <strong>space errors may occur</strong>.
</p>

<hr>

<hr>

<h3>⌨️ Compile with arduino-cli</h3>

<p>If you prefer the command line over the Arduino IDE:</p>

<pre><code># Install M5Stack core if not already done
arduino-cli core install m5stack:esp32

# Compile
arduino-cli compile --fqbn m5stack:esp32:m5stack_cardputer \
  --build-property "build.partitions=huge_app" \
  --build-property "upload.maximum_size=3145728" \
  Evil-Cardputer-v1-5-4.ino

# Flash (replace COMXX with your port)
arduino-cli upload --fqbn m5stack:esp32:m5stack_cardputer --port COMXX \
  Evil-Cardputer-v1-5-4.ino
</code></pre>

<p>Find your port with <code>arduino-cli board list</code>.</p>

<p>
First time using Arduino IDE or something not working correctly?<br>
Check the video section or ask for help on the Discord!
</p>

<hr>

<h2>⚠️ Important Notes</h2>

<ul>
  <li>
    The <strong>Launcher does NOT replace the SD card</strong>.
  </li>
  <li>
    The SD card is required for:
    <ul>
      <li>Startup images</li>
      <li>Captive portals</li>
      <li>NTLM cracking</li>
      <li>DeadDrop</li>
      <li>Logs and configuration</li>
    </ul>
  </li>
  <li>
    Cardputer users must use:
    <ul>
      <li>Flash Size: <strong>8MB</strong></li>
      <li>Partition: <code>8M with spiffs (3MB APP / 1.5MB SPIFFS)</code></li>
    </ul>
  </li>
</ul>

<hr>

<h2>🆘 Need Help?</h2>

<p>
If something does not work:
</p>

<ul>
  <li>Check the Wiki</li>
  <li>Watch the video tutorials</li>
  <li>Ask for help on Discord</li>
</ul>

<p>
<strong>Happy hacking 🔥</strong>
</p>
