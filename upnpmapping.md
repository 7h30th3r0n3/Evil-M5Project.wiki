
<div align="center">

# 🌐 UPnP Mapping

A security auditing module designed to **enumerate all UPnP NAT port mappings** configured on the network gateway. The system queries the Internet Gateway Device (IGD), retrieves each NAT entry, and displays the full exposure surface of the LAN.

---

## 🚀 Workflow

  <h2>UPnP Port Mapping Enumeration</h2>


<pre>
Wi-Fi Connected
        │
        ▼
[1] IGD Discovery → locate UPnP-enabled gateway
        │
        ▼
[2] Mapping Enumeration → iterate index 0,1,2... until exhaustion
        │
        ▼
[3] Extraction → ExternalPort > InternalHost:InternalPort
        │
        ▼
[4] Live Display → rendered on Cardputer + serial logs

</pre>
</div>

---

## 📦 General Behavior

### 1) UPnP Router Discovery

The module automatically identifies the gateway using SSDP, retrieves the WANIPConnection control endpoint, and prepares communication for NAT table extraction.

### 2) Sequential NAT Entry Retrieval

UPnP NAT tables are indexed. The system:

* queries entry `0`,
* then `1`,
* then `2`,
* continues incrementally.

Retrieval ends only when the gateway indicates that the index no longer exists.

### 3) Error Handling

If the SOAP response includes a UPnP-specific error code:

* **713 : NoSuchEntryInArray** → End of list.
* Any other error → shown to the user and enumeration stops.

### 4) Data Extraction & Display

Every valid port mapping is displayed as:

```
ExternalPort > InternalClient:InternalPort
```

Example:

```
50080 > 192.168.1.23:80
```

Mappings are shown in real time on the device display and logged over serial.

### 5) User Controls

* BACKSPACE → aborts enumeration and returns to main menu.

---

## 📑 Example Output

```
Listing UPnP
---------------------
50080 > 192.168.1.23:80
50081 > 192.168.1.50:8080
32400 > 192.168.1.40:32400
...
End of list
```

---

## ⚖️ Disclaimer

This feature must only be used **in authorized penetration tests or controlled environments**. UPnP can expose internal services to the internet; enumerating these mappings is critical during network security assessments.
