
<div align="center">
  
  # Evil-M5Project Wiki

  <img src="https://github.com/7h30th3r0n3/Evil-M5Core2/blob/main/SD-Card-File/img/startup.jpg" width="300" />

Welcome to the **Evil-M5Project Wiki**, your go-to source for everything you need to know about Evil-M5Project for ethical WiFi network exploration and penetration testing.

  > <i>Disclaimer</i>: The creator of Evil-M5Core2 is not responsible for any misuse of this tool. It is intended solely for ethical and educational purposes. Users are reminded to comply with all applicable laws and regulations in their jurisdiction. All files provided with Evil-M5Core2 are designed to be used in a controlled environment and must be used in compliance with all applicable laws and regulations. Misuse or illegal use of this tool is strictly prohibited and not supported by the creator.

</div>

---

## Introduction

Evil-M5Project is a feature-rich framework designed to aid in understanding network security and identifying vulnerabilities. With its ethical and educational focus, this project is perfect for network administrators, security researchers, and penetration testers and make it a really affordable hardware plateform to learn about WiFi, Bluetooth and networking.

---

## All Evil-M5Project Features 

- **Scan WiFi Network**: Identify and display nearby WiFi networks.
- **Select WiFi Network**: Select the wifi network you want to target.
- **Network Cloning**: Check information and replicate networks for deploying html portal page.
- **Captive Portal Management**: Create and operate a captive portal to prompt users with a page upon connection.
- **Check Credential**: Check captured credentials.
- **Probes Attack**: Send random or customized probes to counter Sniffer.
- **Sniffing Probes**: Sniff and store nearby probes on an SD card.
- **Karma Attack**: Try a simple Karma Attack on a captured probe.
- **Automated Karma Attack**: Try Karma Attack on nearby probes automatically.
- **Karma Spear**: Try Karma Attack on captured open network during wardriving session.
- **Bluetooth Serial Control**: You can control it with Bluetooth.
- **Wardriving**: Wardriving with Wigle format output on SD.
- **Wardriving Master**: Perform Wardriving with multiple esp32 wardriving slave to map networks in a defined area, analyzing signals and identifying access points.
- **Beacon Spam**: Generate multiple SSIDs around you.
- **Deauther**: Send deauthentication frames and sniff 4-Way handshakes and PMKID in parrallel.
- **Handshake Master**: Capture and analyze WPA/WPA2 handshakes with multiple ESP32 Sniffer Slave on hopping or static channel.
- **WiFi Raw Sniffing**: Conduct raw packet captures in a pcap on static channel for in-depth analysis of exchanged WiFi network data.
- **Sniff Raw Client**: Capture traffic from connected clients to analyze communications and detect potential vulnerabilities and information leaks.
- **Wifi Channel Visualizer**: Check AP distribution across 14 channels and print results with graph dynamically.
- **Client Sniff And Deauth**: Sniff clients connected to AP near you and auto deauth while sniffing EAPOL.
- **EAPOL/Deauth detection**: Detect deauthentication packets, 4-Way handshakes, PMKID, and pwnagotchi near you.
- **Wall Of Flipper**: Detect and save Flipper Zero with Bluetooth enabled near you and detect BLE SPAM.
- **Send Tesla code with RFunit**: Use RFunit to send Tesla codes, mimicking Flipper Zero capabilities.
- **SSH Shell**: Connect to SSH servers directly from the device, allowing command execution via an on-device shell.
- **Scan Network and Port**: Perform network and port scans to discover devices and services, checking hosts' status.
- **Full Network Scan**: Conduct a full network scan to identify connected devices, open ports, and running services.
- **Web Crawler**: Crawl websites to extract information, ensuring authorization to crawl before use.
- **PwnGridSpam**: Spam face and message on pwnagotchi devices nearby, causing a Denial of Screen PWND.
- **Skimmer Detector**: Detect potential Bluetooth skimmers using HC-03, HC-05, and HC-06 modules.
- **BadUSB**: BadUSB attacks by emulating keyboard/mouse inputs to execute predefined scripts or commands with provided script.
- **Bluetooth Keyboard**: Simple bluetooth keyboard.
- **Reverse TCP Tunnel**: Implant and control the device remotely using a Command & Control (C2) Python server.Execute network scans, capture credentials, and run BadUSB scripts remotely.
- **DHCP Starvation Attack**: Execute DHCP Starvation Attack to exhaust DHCP pool and disrupt network IP allocation.
- **Rogue DHCP Server**: Set up a Rogue DHCP Server for malicious configuration and DNS redirection.
- **Switch DNS**: Change IP of DNS spoofing to redirect HTTP requests to a captive portal on local network.
- **Network Hijacking**: Perform the entire process interactively with automated guidance.
- **Printer Attack**: Detect printers with open port 9100 on the connected network.Print files stored on the SD card to detected printers. Check printer status using SNMP for toner levels, paper status, and device errors.
- **EvilChatMesh**: Offline, ESP-NOW based IRC-style chat between Cardputers with presence and command support.
- **AutoDeauther**: Automatically detect EAPOL handshakes and send targeted deauth packets with passive beacon association.
- **Evil Twin Attack**: Clone a target SSID, create a captive portal, and force clients onto it using continuous deauth.
- **Mouse Jiggler**: Simulate USB mouse movement to prevent screen lock or idle timeout with cute bunny animation.


- **Remote Web Server**: Monitor the device remotely via a simple web interface. Check credentials, download/upload/edit files on sdcard, Setup portal, Run BadUSBScript remotly, Scan local network and monitor status.
- **Customing Theming**: Customize the tool’s interface and themes to tailor the appearance for specific preferences or mission needs.

---

## Compatible Hardware
<h2>🧱 M5Stack Devices</h2>
<table>
  <tr>
    <th>Device</th>
    <th>Links to buy</th>
  </tr>
  <tr>
    <td>M5Stack Core2</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-core2-esp32-iot-development-kit-v1-1?ref=7h30th3r0n3">M5Stack</a> / <a href="https://s.click.aliexpress.com/e/_DBIMh8l">AliExpress</a></td>
  </tr>
  <tr>
    <td>M5Cardputer</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-cardputer-kit-w-m5stamps3?ref=7h30th3r0n3">M5Stack</a> / <a href="https://s.click.aliexpress.com/e/_DBzWP6B">AliExpress</a></td>
  </tr>
  <tr>
    <td>M5Stack Fire</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-fire-iot-development-kit-psram-v2-7?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td>M5Stack Core1</td>
    <td><a href="https://shop.m5stack.com/products/atoms3-dev-kit-w-0-85-inch-screen?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td>M5Stack AWS</td>
    <td><a href="https://shop.m5stack.com/products/atoms3-dev-kit-w-0-85-inch-screen?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td>M5Stack CoreS3</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-cores3-esp32s3-lotdevelopment-kit?ref=7h30th3r0n3">M5Stack</a> / <a href="https://s.click.aliexpress.com/e/_DlFvqIT">AliExpress</a></td>
  </tr>
  <tr>
    <td>M5Stack CoreS3 SE</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-cores3-se-iot-controller-w-o-battery-bottom?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td>M5AtomS3 (GPS needed)</td>
    <td><a href="https://shop.m5stack.com/products/atoms3-dev-kit-w-0-85-inch-screen?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td>↳ GPS Module</td>
    <td><a href="https://shop.m5stack.com/products/atomic-gps-base-m8030-kt?ref=7h30th3r0n3">M5Stack</a></td>
  </tr>
  <tr>
    <td>LLM Module</td>
    <td><a href="https://shop.m5stack.com/products/m5stack-llm-large-language-model-module-kit-ax630c?ref=7h30th3r0n3">M5Stack</a> / <a href="https://s.click.aliexpress.com/e/_omg0Ezb">AliExpress</a></td>
  </tr>
</table>

<h2>🧪 In Beta</h2>
<table>
  <tr>
    <th>Device</th>
    <th>Links</th>
  </tr>
  <tr>
    <td>CYD2USB</td>
    <td><a href="https://s.click.aliexpress.com/e/_oCIMyQN">AliExpress</a></td>
  </tr>
  <tr>
    <td>CYD1USB</td>
    <td><em>(No link yet)</em></td>
  </tr>
  <tr>
    <td>M5Stick v1.1</td>
    <td><a href="https://s.click.aliexpress.com/e/_olZdFPx">AliExpress</a></td>
  </tr>
  <tr>
    <td>M5Stick v2</td>
    <td><a href="https://s.click.aliexpress.com/e/_oBAJVn3">AliExpress</a></td>
  </tr>
</table>
</div>
<h2>📦 Required Extras</h2>
<ul>
  <li><strong>SD Card</strong> (FAT32, SDHC, max 16Go – 8Go is already enough)</li>
  <li><strong>GPS Module</strong>: 
    <a href="https://shop.m5stack.com/products/gps-bds-unit-with-sma-antenna-at6668">M5Stack</a> / 
    <a href="https://s.click.aliexpress.com/e/_oB7Yknf">DIY</a>
  </li>
</ul>
---

## Join the Community

Stay updated and connect with other users:
- **Discord**: [Join the Evil-M5 Discord](https://discord.com/invite/qbwAJch25S)
- **GitHub**: [Project Repository](https://github.com/7h30th3r0n3/Evil-M5Core2)
- **Ko-fi**: [Support the Project](https://ko-fi.com/7h30th3r0n3)

--- 

Explore the tabs to dive deeper into each topic and unlock the full potential of Evil-M5Project!

# UNDER CONSTRUCTION ! 