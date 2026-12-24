# HAT / CAP Configuration

Every HAT and Cap that Evil-M5Project-V2 supports, and the exact settings to make it work.

Pin numbers are GPIO numbers. Nothing here needs a reflash: all of it is set either from the on-device **Settings** menu or from one file on the SD card.

## How configuration works

There are three places config lives, in priority order:

1. **Settings menu / `config` file** (`/evil/config` on the SD card, also reachable with the serial `cfg <key> <value>` command). Keys like `gps_rx`, `baudrate_gps`, `c5_rx`, `c5_uart_ward`. A cfg value always wins over a board default.
2. **`/evil/evilpins.conf`** (SD card, LittleFS fallback on SD-less boards). JSON, for the SPI radios only (CC1101, LoRa, nRF24). Format aligned with Bruce's `brucePins.conf`. Missing file, block or key keeps the firmware default, so stock boards are untouched.
3. **Board defaults** baked into the firmware, used when you set nothing.

Resolution order for GPS pins: cfg `gps_rx`/`gps_tx` first, then the board's declared pins, then the fallback pin mode.
Resolution order for the C5 UART: Grove default, then board HAT pins, then board C5 pins, then cfg `c5_rx`/`c5_tx` (highest).

`evilpins.conf` is keyed at the top level by the device WiFi MAC (uppercase `AA:BB:CC:DD:EE:FF`), or by `"*"` for any device, or flat with the groups at the root.

---

## GPS units and GNSS HATs

The M5 GPS unit plugs into Port A (the red Grove) on M5 devices. Onboard-GNSS boards carry it on a fixed UART. Pick the right pins and baud, or just run **Settings > GPS Diagnostics**, which sweeps the pin and baud matrix and saves what locks.

| Board / unit | `gps_rx` | `gps_tx` | `baudrate_gps` |
|---|---|---|---|
| Cardputer-ADV onboard GNSS / PINGEQUA Scout Cap GNSS | 15 | 13 | 115200 |
| Cardputer plain Grove | 1 | (none) | 115200 |
| Core2 / StickC-Plus / StickC-Plus2 Port A | 32 | 33 | 9600 |
| CoreS3 Port A | 2 | 1 | 9600 |
| Core Fire Port A | 21 | 22 | 9600 |
| StickS3 Grove | 9 | 10 | 9600 |
| Tab5 Port A (HY2.0 Grove) | 54 | 53 | 115200 |
| CYD (2432S028R) external UART header | 22 | 27 | 9600 |
| LilyGo T-Deck / T-Deck Plus | 44 | 43 | 38400 |
| LilyGo T-LoRa Pager (u-blox M10) | 12 | 4 | 9600 |
| AWOK Dual ESP32 Mini v2 | 21 | 22 | 9600 |
| AWOK Dual ESP32 Touch v2 | 4 | 13 | 115200 |
| AWOK Dual C5 Mini / Touch | 14 | 13 | 115200 |

The boards with an onboard GNSS already declare these pins, so you normally set nothing. Set the cfg keys only to override, or when the unit is on a board that does not know it.

---

## ESP32-C5 (5 GHz) over UART

Two products put an ESP32-C5 next to the host chip and talk to it over UART: the **PINGEQUA Scout Cap** (Cardputer-ADV) and the AWOK C5 boards (where the C5 is the host itself, so there is no UART slave to configure here).

The C5 link is always 115200 8N1. The **ESP32C5 Serial** module drives the slave for deauth, wardriving, sniff and scans. The optional `c5_uart_ward` flag lets the normal **Wardriving** module (and the WiFi-list scans) pull the C5's 5 GHz APs into the same CSV and network store as the host 2.4 GHz scan.

### PINGEQUA Scout Cap (Cardputer-ADV)

The Scout Cap carries both a GNSS (see the GPS table, 15/13 @ 115200) and a C5 on a dedicated UART. The Cardputer-ADV ships with the C5 pins unset, so you set them once:

| cfg key | value | meaning |
|---|---|---|
| `c5_rx` | 6 | S3 input, wired to C5 TX |
| `c5_tx` | 5 | S3 output, wired to C5 RX |
| `c5_rst` | 4 | open-drain reset line |
| `c5_rst_hi` | 1 | Scout Cap only: G4 is an active-HIGH MOSFET reset |
| `c5_uart_ward` | 1 | optional: merge the C5 5 GHz stream into Wardriving |

All five are in **Settings** (C5 UART RX pin, C5 UART TX pin, C5 reset pin, Enable C5 reset active-HIGH, Enable C5 5GHz Wardriving).

If you leave `c5_rx` unset, the ESP32C5 Serial module auto-probes the pairs G6/G5, G13/G15 and G15/G13 and adopts the first that answers, so it can self-find the Scout Cap wiring. The reset pin and its polarity (`c5_rst` / `c5_rst_hi`) are not auto-detected, so set those by hand.

### AWOK C5 Mini / Touch

The C5 is the SoC, so 5 GHz is native and there is no C5 UART to set. Only the onboard GNSS matters: `gps_rx=14`, `gps_tx=13`, `baudrate_gps=115200`.

---

## Sub-GHz CC1101 (M5 CC1101 Cap, PINGEQUA Hydra RF)

The CC1101 Cap gives OOK/FSK sub-GHz. On the Cardputer-ADV it shares the SPI bus with the SD card. Module: **Cap Sub-GHz**.

With no `evilpins.conf` the firmware auto-detects the stock M5 Cap: it probes CS=13 then CS=5, so the official Cap works with no config. Use the file to pin a non-stock board.

Default pins (M5 Cap on Cardputer-ADV):

```json
"*": {
  "CC1101_Pins": { "sck": 40, "miso": 39, "mosi": 14, "cs": 5, "io0": 15, "rfsw": 13 }
}
```

`io0` is the CC1101 GDO0 (the key `gdo0` also works). `rfsw` is an Evil extension for the Cap's RF switch GPIO. `io0` must be a pin usable for bit-bang TX (GPIO 0-48 on the S3).

The default sub-GHz band is set from the in-module `B` band picker and stored in `subghz_band` (433 / 868 / 915, or ALL).

**PINGEQUA Hydra RF** uses a different CC1101 mapping than the M5 Cap (CS and GDO0 are swapped). Fill the exact pins from the Hydra RF pin reference, keyed by your device MAC:

```json
"AA:BB:CC:DD:EE:FF": {
  "CC1101_Pins": { "sck": 40, "miso": 39, "mosi": 14, "cs": 13, "io0": 5, "rfsw": -1 }
}
```

Those CC1101 values are a template, not a guarantee. Confirm them against your Hydra RF board. `rfsw: -1` disables RF-switch control.

---

## nRF24L01+ (PINGEQUA Hydra RF)

The nRF24 on the Hydra RF is receive-only, a 2.4 GHz activity scanner. It never transmits. Module: **nRF24 Scanner**.

Default pins (built into the driver, so a stock Hydra RF works with no file):

```json
"*": {
  "NRF24_Pins": { "sck": 40, "miso": 39, "mosi": 14, "cs": 6, "io0": 4 }
}
```

`cs` is CSN, `io0` is CE (the key `ce` also works). SCK/MISO/MOSI ride the shared SPI bus. The block is needed only to remap.

---

## LoRa SX1262 (LoRa-1262 Cap, onboard SX1262 on T-Deck / T-Pager)

Module: **Cap LoRaWAN** sniffer, plus the PoisonMesh / Totem Compass LoRa paths.

Default pins (LoRa-1262 Cap on Cardputer-ADV):

```json
"*": {
  "LoRa_Pins": { "cs": 5, "io0": 4, "rst": 3, "busy": 6 }
}
```

`cs` is NSS, `io0` is DIO1/IRQ. `rst` and `busy` are Evil extensions (Bruce's six-key struct has neither). SPI data pins stay on the shared bus.

The onboard-SX1262 boards (T-Deck, T-Deck Plus, T-Pager) set their LoRa pins at build time, so they need no `evilpins.conf`.

---

## Ready-to-copy `/evil/evilpins.conf`

Cardputer-ADV defaults for all three SPI radios. Copy to the SD card as `/evil/evilpins.conf`. Delete the file to go back to defaults.

```json
{
  "*": {
    "CC1101_Pins": { "sck": 40, "miso": 39, "mosi": 14, "cs": 5, "io0": 15, "rfsw": 13 },
    "LoRa_Pins":   { "cs": 5, "io0": 4, "rst": 3, "busy": 6 },
    "NRF24_Pins":  { "sck": 40, "miso": 39, "mosi": 14, "cs": 6, "io0": 4 }
  }
}
```

Only one radio module is live at a time, selected by its chip select, so the shared bus is fine.

---

## What you must set by hand

Everything else runs on a default or auto-detect. These do not:

- **Scout Cap C5 reset**: `c5_rst=4` and `c5_rst_hi=1`. The pins `c5_rx`/`c5_tx` can be auto-found (G6/G5), the reset polarity cannot.
- **`c5_uart_ward=1`**: off by default. Turn it on (Settings > Enable C5 5GHz Wardriving) to merge a wired C5's 5 GHz APs into Wardriving.
- **Hydra RF CC1101 pins**: the shipped example is a placeholder. Fill the real pins if your board differs from the M5 Cap.
