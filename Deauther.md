Send deauthentication frames and sniff 4-Way handshakes and PMKID in parrallel.
### !! Warning !! You need to bypass the esp32 firmware with scripts in utilities before compiling or deauth is not working due to restrictions on ESP32 firmware
 
Based on an original idea from spacehuhn the deauther 

You absolutely must see the original project here from which I took inspiration:

[https://github.com/SpacehuhnTech/esp8266_deauther](https://github.com/SpacehuhnTech/esp8266_deauther)

Evil-M5Project is now able to send deauthentification frames and you can sniff the EPAOL and PMKID in same time.

Just select the network and go to deauther, answer asked question, and start to deauth and sniff at same time !

Special thanks to Aro2142 and n0xa for the help and work. 