<div align="center">
  <h2>⚙️ Settings — Configuration Reference</h2>
  <p>
    Complete mapping of the on-device <strong>Settings</strong> menu to persistent values stored in
    <code>/evil/config/config.txt</code>.<br/>
    Each entry below documents the menu label, config key, accepted values, default, and the runtime effect.
  </p>

  <p style="border:2px solid #ff003c; padding:12px; background:#12000a; display:inline-block; max-width:860px;">
    ⚠️ <strong>OPERATIONAL NOTE</strong><br/>
    Editing <code>config.txt</code> impacts boot-time behavior (brightness, sound, GPS, startup media, portal defaults).<br/>
    Use controlled changes and keep a backup to recover quickly if a value prevents expected startup behavior.
  </p>
</div>

---

## 📁 Storage

- Config folder: `/evil/config`
- Config file: `/evil/config/config.txt`
- Format: one setting per line → `key=value`

---

## 🧭 Settings Menu (Screenshot)

<div align="center">
  <!-- Replace with your real file when available -->
  <img src="https://raw.githubusercontent.com/7h30th3r0n3/Evil-M5Core2/main/Github-Img/settings.png" />
</div>

---

## 🧾 Settings Reference (Menu ↔ config.txt)

### 🔆 Screen Brightness
- **Menu:** `Brightness`
- **Key:** `brightness`
- **Values:** integer `1..255`
- **Default:** ~35% (`255 * 0.35` ≈ `89`)
- **Effect:** Sets LCD brightness immediately and persists across reboots.

---

### 🔊 Sound Toggle
- **Menu:** `Enable Sound` / `Disable Sound`
- **Key:** `soundOn`
- **Values:** boolean `0|1`
- **Default:** `0` (off)
- **Effect:** Enables or mutes startup/UI sounds (does not change `volume`).

---

### 💡 LED Toggle
- **Menu:** `Enable LED` / `Disable LED`
- **Key:** `ledOn`
- **Values:** boolean `0|1`
- **Default:** `0` (off)
- **Effect:** Enables/disables NeoPixel feedback (startup blinks, action feedback).

---

### 🛰️ GPS Pins Mapping
- **Menu:** `Switch GPS Pins to: ...`
- **Key:** `gps_pins_mode`
- **Values:**
  - `1` → RX/TX = `15/13` (Cardputer-ADV)
  - `0` → RX/TX = `1/-1` (standard Cardputer; TX unused)
  - `-1` → auto by board (applied when key is absent)
- **Default:** `-1` (auto detection at boot)
- **Effect:** Applies UART pin mapping for the GPS module and re-initializes GPS.

---

### 📡 GPS Baudrate
- **Menu:** `Set GPS Baudrate`
- **Key:** `baudrate_gps`
- **Values:** `9600` | `19200` | `115200`
- **Default:** `115200`
- **Effect:** Sets GPS UART speed and restarts GPS serial.

### 🛰️ GPS Diagnostics
- **Menu:** `GPS Diagnostics`
- **Keys written:** `baudrate_gps`, `gps_pins_mode` (persists the detected combo)
- **Effect:** Troubleshooting tool for "GPS not detected". It auto-sweeps the plausible RX/TX pin pairs (ADV `15/13`, Cardputer `1/-1`, Grove `1/2`, swapped) across the common baudrates (`9600` to `115200`), locks onto and saves the first combo that produces valid NMEA, then shows a live view: raw NMEA sentences, satellite count, fix status, lat/lon, and the active pins/baud.
- **Reading it:** `NO DATA` after the sweep points to a wiring / antenna / hardware problem (no combo produced data). `DATA` with `fix no` means everything is wired right and the receiver just needs a clear sky view and cold-start warmup time.
- Press `BACK` to abort the sweep or exit the live view.

---

### 🖼️ Startup Image
- **Menu:** `Set Startup Image`
- **Key:** `startupImage`
- **Values:** path to a JPG under `/evil/img/`  
  Example: `/evil/img/startup-cardputer.jpg`
- **Default:** `/evil/img/startup-cardputer.jpg`
- **Effect:** Boot image when `randomOn=0`. Picker browses `/evil/img`.

---

### 🎵 Startup Sound
- **Menu:** `Set Startup Sound`
- **Key:** `startupSound`
- **Values:** path to an MP3 under `/evil/audio/`  
  Example: `/evil/audio/sample.mp3`
- **Default:** `/evil/audio/sample.mp3`
- **Effect:** Boot sound when `soundOn=1` and `randomOn=0`. Picker browses `/evil/audio` (preview supported).

---

### 🔉 Startup Volume
- **Menu:** `Set Startup Volume`
- **Key:** `volume`
- **Values:** integer `0..255`
- **Default:** `180`
- **Effect:** Persists speaker volume used by UI/startup sounds (subject to `soundOn`).

---

### 🎲 Random Startup (Image/Sound)
- **Menu:** `Enable Random startup` / `Disable Random startup`
- **Key:** `randomOn`
- **Values:** boolean `0|1`
- **Default:** `0` (off)
- **Effect:** When enabled, selects a random JPG from `/evil/img` and a random MP3 from `/evil/audio` at boot.

---

### 🛜 Save Current Portal & SSID
- **Menu:** `Save current Portal & SSID`
- **Keys written:**
  - `portal_file` → current portal page (ex: `/evil/sites/normal.html`)
  - `cloned_ssid` → current SSID
  - `portal_password` → captive portal password (empty = open AP)
- **Defaults if missing:**
  - `portal_file`: `/evil/sites/normal.html`
  - `cloned_ssid`: `Evil-Cardputer`
  - `portal_password`: empty
- **Effect:** Persists portal/SSID/password used by Captive Portal and related flows.

---

### ▶️ Auto-Start At Boot
- **Menu:** `Enable Auto at boot` / `Disable Auto at boot`
- **Key:** `startatboot`
- **Values:** boolean `0|1`
- **Default:** `0` (off)
- **Effect:** Auto-launches a selected function at boot after a countdown.

---

### 🎯 Auto-Start: Menu Entry
- **Menu:** `Set Auto Function`
- **Key:** `casetostartatboot`
- **Values:** integer index into `menuItems[]`
- **Default:** `-1` (none)
- **Effect:** Selects which feature auto-launches when `startatboot=1`.

---

### ⏳ Auto-Start: Countdown
- **Menu:** `Set Auto Countdown`
- **Key:** `boot_countdown`
- **Values:** integer seconds (`0..10` in UI; loader clamps `0..30`)
- **Default:** `3`
- **Effect:** Delay before the selected auto-start function launches.

---

### ⚡ CPU Frequency
- **Menu:** `Set CPU Frequency`
- **Key:** `cpu_freq`
- **Values:** `80` | `160` | `240` (MHz)
- **Default:** not overridden unless set (device keeps current clock)
- **Effect:** Changes ESP32 clock via `setCpuFrequencyMhz()` and persists selection.

---

### 🌐 Captive Portal IP
- **Menu:** `Change Portal IP`
- **Key:** `portal_ip_sel`
- **Values:**
  - `0` → `192.168.4.1` (default)
  - `1` → `172.0.0.1`
- **Default:** `0`
- **Effect:** Selects AP IP for Captive Portal and affects portal host/IP rewriting.

### 🔋 Power Save (menu idle)
Dims the screen then light-sleeps the device after inactivity **in the menu only** (never during an active attack or capture). Any keyboard key wakes it instantly and restores brightness.
- **Menu:** `Power: Dim after (Xs)` / `Power: Dim level (Y%)` / `Power: Sleep after (Zs)`
- **Keys:** `dim_after`, `dim_level`, `sleep_after`
- **Values:** seconds for the delays (`0` = disabled); percent `0-100` for the dim level
- **Default:** `0` / `20` / `0` (disabled)
- **Effect:** After `dim_after` seconds idle in the menu, brightness drops to `dim_level`% (same scale as the Brightness setting). After a further `sleep_after` seconds it enters light sleep (fast wake, state preserved). Pressing any key resets the timer and restores full brightness.

---

## 🧠 Where Values Are Applied

At boot, the firmware loads settings from `/evil/config/config.txt` and applies them in order (theme/brightness/sound/GPS/startup media/portal defaults).  
When `randomOn=1`, startup image and sound are selected randomly regardless of `startupImage` and `startupSound`.

---

## ✍️ Editing by Hand (Advanced)

`config.txt` is a simple `key=value` list (one per line).  
- Booleans: `0/1`
- Unknown keys: ignored
- Missing keys: defaults apply

---

## 📝 Notes

- **GPS auto mode:** when `gps_pins_mode` is missing or `-1`, pins are derived from detected board (Cardputer vs Cardputer-ADV).
- **Startup media folders:** JPG → `/evil/img`, MP3 → `/evil/audio`.
- **Portal persistence:** use “Save current Portal & SSID” after changing portal page/SSID/password elsewhere so it survives reboot.
