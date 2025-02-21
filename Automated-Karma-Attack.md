Try Karma Attack by setting up an open network whenever a probe is received automatically. 
<br>

- Inspired by the Pwnagotchi project, this feature combines **Karma Attack** techniques with **Probe Request sniffing**.
- Automatically attempts to exploit the first probe request detected:
  - If no client connects within **15 seconds**, the device returns to **sniffing mode** to capture another probe and retries.
  - This process continues in a loop until stopped by the user.
- Can be used with or without a password:
  - A password can be set via the web interface.
  - If you have a password and don't know which AP it belongs to, the tool can test the password against different probe requests to identify the correct SSID.

## Workflow
1. **Sniffing Mode**  
   - The tool monitors probe requests from nearby devices.

2. **Karma Attack Attempt**  
   - Once a probe request is captured:
     - A spoofed Access Point is created with the SSID from the probe request.
     - If the original AP is open or the device is vulnerable, the target device should connect automatically.

3. **Client Connection Check**  
   - If a client connects within **15 seconds**:
     - The spoofed network remains active.
   - If no client connects:
     - The tool returns to sniffing mode and attempts the next captured probe request.

4. **Password Testing (Optional)**  
   - If a password is set via the web interface:
     - The tool uses the password during the Karma attack.
     - It can cycle through different probe requests to identify the correct SSID for the password.

5. **Continuous Operation**  
   - The cycle of sniffing, attempting connection, and returning to sniffing mode repeats until manually stopped by the user.

<div align="center">
<img src="https://7h30th3r0n3.fr/wp-content/uploads/2024/01/image.png" width="300">

More informations about karma attack and probes here :<br> https://7h30th3r0n3.fr/does-your-machine-have-a-good-or-bad-karma/

More informations about karma attack on evil here : <br>https://www.mobile-hacker.com/2025/02/05/hacking-on-the-go-wi-fi-karma-attacks-with-mobile-devices/

Big thx to mobile-hacker blog for the post ! 
</div>