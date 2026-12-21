
<div align="center">

# LLLMNR/NBNS Poisoning & SMB/NTLMv2 sniffing

A simple responder like, that answers NBNS/LLMNR and SMB discovery requests, captures NTLMv2 hashes, and logs them.

  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Project/main/Github-Img/LLMNR-NBNS-SMB-NTLM.jpg" width="600" />

## 🚀 Main Features

| Feature             | Description                                                                    |
|---------------------|--------------------------------------------------------------------------------|
| **LLLMNR/NBNS Spoofing**| Automatically replies to all NBNS and LLMNR name lookups with its IP address.|
| **SMBv1 & SMBv2**   | Supports both SMBv1 and SMBv2 to encourage client authentication.              |
| **NTLMv2 Challenge**| Sends a challenge that forces clients to reveal their NTLMv2 hash.             |
| **Hash Logging**    | Counts captures, displays last user/domain, saves `ntlm_hashes.txt` to SD card.|
| **Visual Dashboard**| Radar-style animation for requests and a stats panel on the Cardputer screen.  |

</div>

## <summary>📚 How It Works</summary>

1. Listens for NBNS & LLMNR queries and responds instantly.  
2. Waits for SMB connection attempts (v1 or v2).  
3. Sends an NTLMv2 challenge when authentication is attempted.  
4. Captures the NTLMv2 hash from the client response.  
5. Updates on-screen dashboard and logs details to SD card.  


## <summary>⚙️ Usage</summary>

1. Connect to Wi-Fi and start Responder.  
2. From another computer, trigger a name lookup with `\\evil` in a folder path.  
3. Observe the radar printout on the Cardputer that feedback answered LLMNR/NBNS.  
4. If cached credentials exist, the NTLMv2 hash is sent automatically and/or a pop-up asks for credentials.  
5. When an NTLMv2 hash is received, the display switches from **Big radar** to **info screen** and shows:  
   - Total NTLM captures  
   - Last detected username & domain  
   - Client device name or IP  
   - Mini radar feedback  
6. Use hashcat to crack the password

## 📂 Outputs

- **`ntlm_hashes.txt`** on the SD card (Hashcat format, one line per capture with device hostname).  
- **Serial log** detailing events and errors.

---

> **Disclaimer:**  
> For authorized security testing only. Use on networks you own or have permission to assess. Unauthorized use is prohibited.


<hr/>
<h2>❓ FAQ</h2>

<h3>❔ What protocols does the responder capture?</h3>
<p>LLMNR (port 5355) and NBNS/NBT-NS (port 137). When a device on the network queries a name that doesn't resolve via DNS, the responder answers and captures NTLMv2 authentication hashes.</p>

<h3>❔ Where are captured hashes stored?</h3>
<p>Hashes are saved to <code>/evil/NTLM/ntlm_hashes.txt</code> on the SD card. The format is compatible with hashcat (mode 5600) for offline cracking. You can also crack them directly on the Cardputer via the Crack NTLMv2 menu item.</p>
