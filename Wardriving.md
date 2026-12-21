<div align="center">
  <h1>🛰️ Wardriving</h1>
  <p>Scan Wi-Fi networks around you, geo-tag them in WiGLE format, upload for points and generate a KML for Google Earth.</p>
</div>

<hr/>

<h2>🆕 V2: 2.4 + 5 GHz &amp; easy GPS</h2>
<ul>
  <li><b>Dual-band (2.4 + 5 GHz)</b> on Cardputer ADV with the <b>PINGEQUA Scout Cap</b> (ESP32-C5 + GNSS). Set <code>c5_uart_ward=1</code> (plus <code>c5_rx=6</code> / <code>c5_tx=5</code>) in <code>/evil/config/config.txt</code> and wardriving collects through the C5 across 2.4 GHz and 5 GHz (channels 36–165, best 36–112). See <a href="ESP32C5-Serial">ESP32C5 Serial</a>.</li>
  <li><b>No recompile for GPS:</b> pick your GPS pins in <b>Settings → Set GPS Port</b> (named presets per device, e.g. "ADV/PINGEQUA 15/13", "AWOK …"). The old "change the baudrate in the code" step is gone.</li>
  <li>Works with the on-board GNSS of the Scout Cap / LoRa-1262 cap, or any external GPS module.</li>
  <li>Multi-ESP32 rig still supported (one slave per channel, ESP-NOW); ESP32-C5 slaves add 5 GHz. See <a href="Slave">Slave</a> and <a href="esp32-rig-tutorial">ESP32 RIG Tutorial</a>.</li>
</ul>

<hr/>

<h2>ℹ️ Overview (classic)</h2>
Scan wifi network around and link it to position in Wigle format, you can upload it to wigle to earn point and generate KLM file for Google earth.<br>
<br>
more informations about wigle and wardriving here :<br>
https://wigle.net/faq
<br>
<br>
You can also use Pygle in utilities to visualize data offline :<br>
https://github.com/7h30th3r0n3/Evil-M5Core2/tree/main/utilities/Pygle

You need a GPS for this. You probably need to check the baudrate of your gps and change it on the code while compiling from source.

Tested device working on Core2/Fire/AtomS3 :
- ATOMIC GPS Base [link M5Stack](https://shop.m5stack.com/products/atomic-gps-base-m8030-kt?ref=7h30th3r0n3) [link AliExpress](https://s.click.aliexpress.com/e/_DnqzH61)

Tested device working on Core2/Fire:
- GPS Module with Internal & External Antenna [link M5Stack](https://shop.m5stack.com/products/gps-module?ref=7h30th3r0n3)

Tested device working on Core2/Fire/CoreS3/Cardputer :
- Mini GPS/BDS Unit [link M5Stack](https://shop.m5stack.com/products/mini-gps-bds-unit?ref=7h30th3r0n3)

PIN : 
- PIN for Core2 : 
use RX2/TX2 | GND | 5v or 3.3v

GPIO 13

GPIO 14

- PIN for Fire on C-PORT :

GPIO 16

GPIO 17

<hr/>
<h2>❓ FAQ</h2>

<h3>❔ What CSV format is generated?</h3>
<p>Wigle-compatible CSV with header <code>WigleWifi-1.4</code>. Each row contains SSID, BSSID, channel, signal strength, GPS coordinates (latitude, longitude, altitude), and timestamp. Upload directly to <a href="https://wigle.net">wigle.net</a>.</p>

<h3>❔ How does the GPS integration work?</h3>
<p>The Cardputer reads GPS data via a serial GPS module. It associates each detected AP with the current GPS coordinates. Slave devices send AP data via ESP-NOW and the master adds the GPS position.</p>

<h3>❔ How many slaves can I use?</h3>
<p>There is no hard limit. Each slave monitors specific channels and sends data via ESP-NOW. With 14 slaves on static channels, you can cover all 2.4 GHz WiFi channels simultaneously without hopping. ESP32-C5 slaves add 5 GHz coverage.</p>
