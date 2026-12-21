## This page brings together all the rig master esp32 assemblies made by the community.

- [PierreAdams](#pierreadams)  
- [Nefast](#nefast)  
- [hosseios](#hosseios)  

# @PierreAdams
______
Tutorial and pictures made by @PierreAdams, Thx a lot to him ! 

I'm a fan of the projects led by 7h30th3r0n3, and when I came across his Evil M5 Project, I instantly fell for it and bought one.  
A few weeks later, after thoroughly playing around with the Evil, I came across this page on his wiki:  
https://github.com/7h30th3r0n3/Evil-M5Project/wiki/Wardriving-Master  and  
https://github.com/7h30th3r0n3/Evil-M5Project/wiki/Handshake-Master

The project looked crazy, but it was still very lightly documented. 
After having some good discussions with him about what the tool was capable of, I was inspired to build my own homemade Handshake Master.  
At the time, I had no idea of all the adventures that would follow...  

____

## Hardware

- [Power Bank](https://www.amazon.fr/Batterie-Externe-Intelligent-Selecline-Smartphone/dp/B0743GLZR4?th=1)
- [PCB Board kit ](https://s.click.aliexpress.com/e/_olRuPTQ)
- [ESP32 nano C3 with antena](https://s.click.aliexpress.com/e/_olc0VAk) (Beware to choose with antenna)

## Assembly / Soldering

I received the equipment, so I can get started :  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/IMG_9706 1.jpg" width="700px" />
</p>

Soldering the mounts to hold the ESP32:  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/img15 1.jpg" width="700px" />
</p>

In order to power all the ESP32s simultaneously using a single power source, you need to connect all the 5V pins together and all the grounds together like this:  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/Pasted image 20250521151428.png" width="700px" />
</p>

It’s a bit unclean but functional :  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/img22 1.jpg" width="700px" />
</p>

Important : Make sure to test continuity with a multimeter at each step (to avoid having to redo everything at the end).  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/img13 1.jpg" width="700px" />
</p>

Once that’s done, we can start soldering our ESP32s onto the board. We will solder them on the power/ground side, as shown in this diagram:  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/Pasted image 20250521152717.png" width="700px" />
</p>

Soldering the ESPs onto their mounts:  
<p align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/PierreAdams/image4.jpg" width="700px" />
</p>

<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/image13 2.jpg" width="700px" />
</p>

Here’s the work once finished (relatively straight)  
<p align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/PierreAdams/image21.jpg" width="700px" />
</p>

Power test to check if all the ESPs are properly powered:  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/IMG_9882 2.jpg" width="700px" />
</p>

Its Works!!!  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/image13 1.jpg" width="700px" />
</p>

## 3D printing 
Now let's move on to 3D printing to make sure our toy is stable during use.  
These are the STL files I use :  
- [Deauther-1 STL](https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/Deauther-1.stl)  
- [Deauther-2 STL](https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/Deauther-2.stl)

I didn’t take many photos of the 3D printing process itself, but here’s what I managed to capture :  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/IMG_9902 1.jpg" width="700px" />
</p>

<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/IMG_9901 1.jpg" width="700px" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/PierreAdams/IMG_9904.jpg" width="700px" />
</p>

<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/IMG_9906 1.jpg" width="700px" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/PierreAdams/IMG_9909.jpg" width="700px" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/PierreAdams/IMG_9912.jpg" width="700px" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/PierreAdams/IMG_9915.jpg" width="700px" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/PierreAdams/IMG_9914.jpg" width="700px" />
</p>

## Code, Détail & Explanation 

For the code, here’s how I proceeded:
- 7 ESP sniffers on the 2.4 GHz band (each on different channels) capturing all EAPOL frames
    - Specifically, each ESP listens on its channel and waits for 4 EAPOL frames plus a beacon frame, then switches to channel 1 to send the data via ESPNow to the Cardputer.
- 1 ESP that deauthenticates all clients on the Wi-Fi channels it scans.

ESP 1 => Sniffer canal 1  
ESP 2 => Sniffer canal 3  
ESP 3 => Sniffer canal 6  
ESP 4 => Sniffer canal 9  
ESP 5 => Sniffer canal 11  
ESP 6 => Sniffer canal 13  
ESP 7 => Sniffer canal hopping (canal 2, 4, 5, 7, 8, 10, 12, 14)  
ESP 8 => Deauther  

The LEDs on the sniffers blink when sending frames to the Cardputer and stay off once they have sent their packets.  
For the deauther, each blink corresponds to a packet being sent.

Operational analysis:

If we open our Wireshark with this filter:  


```
(wlan.fc.type == 0)&&(wlan.fc.type_subtype == 0x0c)
```

We can see the ESP spoofing the MAC address of the AP to disconnect devices using FF:FF:FF:FF:FF:FF :  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/Pasted image 20250522193537.png" width="700px" />
</p>

To view EAPOL frames during reconnections :  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/Pasted image 20250522194425.png" width="700px" />
</p>

## Cracking offline

Best part, is now : transferring the file(s) to my machine to start the brute-force.  
in SD card go to handshake :  
<p align="center">
  <img src="https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/PierreAdams/Pasted image 20250524205459.png" width="700px" />
</p>

And run this script in same repo where located your pcap file(s) to extract hccapx :  
https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/utilities/pcap2hccapx

```
python pcap2hccapx.py 
cd hccapx
cat *.hccapx > all.hccapx
hashcat -m 22000 all.hccapx wordlist.txt 
# or :
hashcat -m 22000 all.hccapx -r rules/best64.rule wordlist.txt
```
And now, wait for the magic to happen...


-------


# @Nefast 
## Pictures 

Big Thx to @Nefast for STL files and pictures ! 

<table style="width:100%; border-collapse: collapse;">
  <tr>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-1.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-2.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-3.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-4.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-5.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-6.jpg" width="200px" />
    </td>
  </tr>
  <tr>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-7.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-8.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-9.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-10.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-11.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-12.jpg" width="200px" />
    </td>
  </tr>
  <tr>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-13.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-14.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-15.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-16.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-17.jpg" width="200px" />
    </td>
    <td style="border:1px solid #ccc; padding:5px; text-align:center;">
      <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Nefast/nefast-rig-18.jpg" width="200px" />
    </td>
  </tr>
</table>


## STL File for @Nefast Rig

- [EVIL-M5STACK-Slave-bottomBOX.stl](https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/Nefast/EVIL-M5STACK-Slave-bottomBOX.stl)
- [EVIL-M5STACK-Slave-bottomESP.stl](https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/Nefast/EVIL-M5STACK-Slave-bottomESP.stl)
- [EVIL-M5STACK-Slave-GPSatom.stl](https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/Nefast/EVIL-M5STACK-Slave-GPSatom.stl)
- [EVIL-M5STACK-Slave-Lego Pin .stl](https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/Nefast/EVIL-M5STACK-Slave-Lego%20Pin%20.stl)
- [EVIL-M5STACK-Slave-topBOX.stl](https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/Nefast/EVIL-M5STACK-Slave-topBOX.stl)
- [EVIL-M5STACK-Slave-TopESP.stl](https://github.com/7h30th3r0n3/Evil-M5Project/blob/main/Github-Img/esp32rig/Nefast/EVIL-M5STACK-Slave-TopESP.stl)


-------


# @hosseios
## Pictures 

Big Thx to @hosseios for pictures ! 
<p align="center">

  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Hosseios/hosseios-1.jpg" width="400px" />
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/esp32rig/Hosseios/hosseios-2.jpg" width="400px" />
</p>

# UNDER CONSTRUCTION
