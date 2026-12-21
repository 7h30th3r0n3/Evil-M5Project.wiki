Set up a Rogue DHCP Server for malicious configuration and DNS redirection.

**Rogue DHCP Server**:
   - Takes over DHCP requests after starvation, responding with malicious configurations.
   - Redirects DNS queries to the Evil-Cardputer IP, when the portal is ON the DNS is spoofed so any http request without HSTS should redirect to portal page.
   - It can be used without DHCP starvation if the DHCP is slow to anwser.
  
<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/NetworkHijacking2.jpg" alt="Network Hijacking Process" width="600"/>
</div>
