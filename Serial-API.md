# Serial API

Evil-Cardputer (and the other supported boards) expose a line based command API over the **USB serial (USB-CDC)** link. You can drive the whole UI, launch features and read data back from a computer or a companion host (a Raspberry Pi hub, a script, etc.).

## Connection
- Port: the board's USB serial port (115200 baud; the native USB-CDC ignores the baud rate).
- Protocol: one command per line, terminated by a newline. The device answers with plain text, or structured JSON when `json on` is set.
- Discovery: type `help` for the full list, or `version` to identify the firmware.

```
help           # full command list
version        # firmware version
json on        # structured JSON output (json off to revert)
```

## Control / navigation (drive the on-screen UI)
| Command | Effect |
|---|---|
| `up` `down` `left` `right` | move the cursor / page |
| `ok` / `enter` | validate |
| `back` | go back |
| `key <1-255>` | inject one ASCII / key code |
| `menu` | list menu functions (index + current cursor) |
| `run <index>` | run a menu function by index |
| `run <name>` | run a menu function by its exact name |
| `search <q>` / `search_clear` | filter the menu, then `up`/`down`/`run` |

## System and state
| Command | Effect |
|---|---|
| `ping` | `pong` (link check) |
| `version` | firmware version |
| `sysinfo` | board / heap / PSRAM / uptime / WiFi |
| `state` | inMenu / operation / cursor / name |
| `json on` / `json off` | structured JSON output |
| `brightness set <0-255>` | screen brightness |
| `reboot` | restart the device |

## Attacks (launch by name)
`crack_ntlm` `deauth` `beacon_spam` `handshake` `evil_twin` `responder` `cctv_scan` `scan_hosts` `scan_full` `wardrive` `karma_auto`

## WiFi and captive portal
`scan_wifi` `scan_results` `select_network <i>` `detail_ssid <i>` `clone_ssid` `change_ssid <name>` `start_portal` `stop_portal` `list_portal` `change_portal` `set_portal_password <pw>` `set_portal_open` `check_credentials`
`wifi_connect <ssid> [pw]` `wifi_status` `wifi_disconnect`
`gps_status` `list_handshakes` `arp_dump`

## Monitor / probes / karma
`monitor_status` `probe_attack` `stop_probe_attack` `probe_sniffing` `stop_probe_sniffing` `list_probes` `select_probes <i>` `karma_auto`

## Config
`config_get [key]` `config_set <key> <value>` `set_ssid <name>` `set_password <pw>` `set_mac <mac>`

## SMB Explorer (paths use `\` separators)
`smb_discover` `smb_test [ip] [guest]` `smb_ls <ip> <share> [path]` `smb_get <ip> <share> <path>`
`smb_login <ip> <share> <user> <pass> [path]` `smb_pth <ip> <user> <nthash32> [share]`
`smb_spray <ip> [share]` `smb_enum <ip> [user] [pass]` `smb_seed [force]`
`smb_report [ip]` `smb_write <ip> <share> [path]` `smb_spider <ip> <share> [path]` `smb_mirror <ip> <share> [path]`

## SD and media
`sd_head <path> [n]` (hexdump) · `sd_rm <path>` · `mjpeg_list` · `mjpeg <idx>`

## GPIO / hardware
`led <...>` · `gpio <...>` · `adc <...>` · `pwm <...>` (Grove pins only: G1=GPIO1, G2=GPIO2)

## Relay / emulation
`relayb` (start relay) · `relaystop` · `relaylog [clear]` · `vcard[profile]`

## TagTinker ESL
`tag blink|blink_alert|debug|page <N>` · `tag led <BARCODE> [s]` · `tag text <BARCODE> <msg>` · `tag rawsend N HH HH..` · `tag help`

## CIW Zeroclick
`ciw_start` · `ciw_stop` · `ciw_status`

---

# NFC / BLE consoles

These are sub-consoles: type the prefix followed by a subcommand (e.g. `nfc search`). Each one accepts `help`. They need the Cap NFC HAT (ST25R3916) for NFC, and BLE for Chameleon.

## `nfc <cmd>` (mini-PM3 HF, multi-protocol A/B/F)
`search` · `read` · `mfc` (MIFARE Classic dump) · `emv` (bank card) · `ul` (Ultralight/NTAG) · `desfire` · `dump` / `dump sd` · `st25tb` / `sri` (read-only; see `st25`) · `apdu a|b <hex>` · `raw ...` · `reg ...` · `field on|off` · `getchallenge` · `session` · `keyscan` · `sv`

## `nfcb <cmd>` (Calypso / ISO-14443-B layer-4 debug)
no argument runs the probe strategies; `dump` · `decode` · `scan` · `apdu <hex>` · `reg` · `raw <hex>`

## `chameleon <cmd>` (ChameleonUltra over BLE)
`pin <code>` · `connect [secs]` · `disconnect` · `status` · `version` · `chipid` · `batt` · `mode r|t` · `modeget` · `slot <0-7>` · `slotget` · `slotinfo` · `scan` (HF-14A) · `dump` (MIFARE) · `checkkeys` · `em410x` · `lfclone` · `lfemu [10hex]` · `settype <slot> <type>` · `save` · `mfkey` · `raw14 <opt> <hex>` · `cmd <hhhh> [hex]`

The Chameleon's BLE link is encrypted (LE Secure Connections + bonding). Set the bind password with `pin` (default `123456`) before `connect`.

## `st25 <cmd>` (ST25TB / SRI / SRIX, Type B' memory tags)
`read` · `save` (dump to `/evil/nfc/st25tb_<uid>.nfc`) · `write <blk> <8hex>` (with read-back verify) · `restore <path> [from to]` · `tear <blk> [from to step tries]` (anti-tearing glitch) · `help`

> Note: the Chameleon, ST25TB and `version` / `run <name>` commands require the latest firmware build.

---

## Example (companion host)
```
version
json on
sysinfo
scan_wifi
scan_results
nfc search
st25 read
```
