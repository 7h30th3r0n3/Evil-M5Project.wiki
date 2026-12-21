<div align="center">
  <h2>🛡️ /evil-menu - Admin WebUI</h2>
  <p>
    Web dashboard to operate the captive portal, manage SD storage, and monitor device status.<br/>
    <strong>HTTP Basic Auth protected</strong>.
  </p>

  <p style="border:2px solid #ff003c; padding:12px; background:#12000a; display:inline-block; max-width:860px;">
    ⚠️ <strong>AUTHORIZED USE ONLY</strong><br/>
    This interface controls portal deployment, SD file operations, and operational actions (scan / scripts).<br/>
    Use only with <u>explicit written authorization</u> and within your approved rules of engagement before deploying Evil.
  </p>
</div>

---

## 🔗 Access

- Main: `http://192.168.4.1/evil-menu`
- Legacy: `http://192.168.4.1/evil-m5core2-menu` → redirects to `/evil-menu`

**Note:** Any other non-admin paths (and any domain/path not covered by HSTS) should be redirected to the **selected captive portal page**.

---

## 🔐 Default Credentials

- **User:** `evil`
- **Password:** `7h30th3r0n3`
- Change via: `config.txt` with `webpassword=`

---
<div align="center">

## 🧭 Menu

<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Core2/main/Github-Img/SpecialPages.png" />
</div>

---

## 📌 Categories

### 🔑 Credentials
Lists captured portal submissions in a structured view.

<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Core2/main/Github-Img/credentials.png" />
</div>

---

### 📤 Upload to SD
Uploads files to the SD card (drag & drop / multi-file), with directory selection.

<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Core2/main/Github-Img/upload-to-sd.png" />
</div>

---

### 🗂️ Browse SD
Browse SD contents and perform file operations: **list, view, download, edit, delete**.

<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Core2/main/Github-Img/browse-sd.png" />
</div>

---

### 🛜 Setup Portal
Configure portal/AP settings: **SSID**, optional **WPA2 password** (empty = open), and the **HTML portal page**.

<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Core2/main/Github-Img/setup-portal.png" />
</div>

---

### ⌨️ Run Script
List available scripts and execute them remotely by clicking the entry.

<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Core2/main/Github-Img/run-script.png" />
</div>

---

### 🧪 Scan Network
Triggers full network scan routine. UI indicates progress and returns when completed.

<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Core2/main/Github-Img/scan-network.png" />
</div>

---

### 📡 Monitor Status
Live operational telemetry (SSID, portal state, IP, clients, credentials count, stack/RAM, battery, uptime).

<div align="center">
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Core2/main/Github-Img/monitor-status.png" />
</div>

---

## 🌐 Remote Access (Optional)

The admin console can be exposed remotely using **Reverse TCP tunneling** or **UPnP NAT** (only in authorized lab/engagement conditions).
