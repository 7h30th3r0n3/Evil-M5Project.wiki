Based on an original idea from evilsocket the pwnagotchi 

You absolutely must see the original project here from which I took inspiration:

[https://github.com/evilsocket/pwnagotchi](https://github.com/evilsocket/pwnagotchi)


## On screen:
- AP: Number of APs near you 
- C : Current Channel
- H : Numbers of new PCAP created ( at least one EAPOL and beacon frame)
- E : Numbers of EAPOL packets captures
- D : 0 = no deauth only sniffing / 1 = active deauth
- DF: Fast Mode 

## Control:
M5Core2 :<br>
Left Button : ON/OFF deauth <br>
middle : back to menu <br>
right Button : Fast/slow mode <br>

Cardputer:<br>
D : ON/OFF deauth <br>
Backspace: back to menu <br>
F : Fast/slow mode <br>

## So what it does ? 
Cycle trough :
- Scan for near AP
- Sniff if client is connected
- Send broadcast deauth frame to each AP which have client
- Send spoofed deauth frame for each client
- Sniff EAPOL at same time
- Loop at Scan near AP