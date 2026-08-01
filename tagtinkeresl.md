# TagTinker ESL

TagTinker is a built-in tool for controlling **Electronic Shelf Labels (ESL)** via infrared. It allows sending images, text, LED commands, and broadcasts to SmartTAG displays using the IR LED on the Cardputer (GPIO 44).

Based on ESL protocol research by [furrtek](https://github.com/furrtek) ([PrecIR](https://github.com/furrtek/PrecIR) | [Blog](https://www.furrtek.org/?a=esl)).

## Features

- **Broadcast commands**: Blink, Alert, Debug screen, Page flip
- **Targeted commands**: LED control, Text push, Image push, Draw
- **Image processing**: Dithering (Floyd-Steinberg, Atkinson, Ordered), contrast, brightness, gamma, sharpness, rotation, flip, edge detection
- **PP16 protocol**: 4x faster IR transmission (toggle in settings)
- **RLE compression**: Automatic compression for large tags, reduces transmission time
- **Color support**: RED/BWR dual-plane for color tags (SmartTag HD S Red, HD L Red, HD150 Red, etc.)
- **Pre-packed 1-bit format**: Memory-optimized rendering for tags up to 648x480 on devices without PSRAM
- **Web UI**: Full-featured web interface at `http://192.168.4.1/tt` when AP is active
- **Serial commands**: Complete control via serial terminal
- **NFC decoder**: Convert ESL NFC tag URLs to barcodes
- **Tag profiles**: Automatic detection of 40+ tag models with correct resolution and color mode

## Accessing TagTinker

Select **TagTinker ESL** from the main menu. The Cardputer will start a WiFi AP and open the IR interface.

### Web UI

Connect to the Cardputer's WiFi AP and navigate to `http://192.168.4.1/tt`. The Web UI provides:

| Tab | Function |
|-----|----------|
| **Image** | Upload, crop, dither and send images to a tag |
| **Draw** | Freehand drawing tool with shapes and text |
| **Text** | Push text with font/size selection and preview |
| **Broadcast** | LED blink, debug screen, page flip (all tags) |
| **LED** | Targeted LED control (on/off/forever/blink) |
| **Tags** | Manage saved tags (add, rename, delete) |
| **Online** | Push online content (crypto, weather, clock, ISS, quotes) |
| **Tools** | Tag info lookup, NFC decoder, raw frame sender, settings |

### Serial Commands

```
tag blink              broadcast LED blink 1s
tag blink_alert        broadcast slow blink 5s
tag debug              broadcast debug screen
tag page N             broadcast page flip to N
tag ping BARCODE       wake/ping a tag
tag led BARCODE [DUR]  LED on targeted tag for DUR seconds
tag text BARCODE msg   push text to tag
tag testimg BARCODE    send an all-black test image
tag rawsend HH ...     send raw hex bytes [reps N]
tag list               list saved tags
tag add BARCODE [NAME] add a tag
tag delete BARCODE     delete a tag
tag rename BARCODE NAME rename a tag
tag nfc CODE           decode NFC code to barcode
tag pp16               toggle PP4/PP16 mode
tag help               show all commands
```

## Tag Barcode Format

ESL barcodes are 17 characters: `N4124194252913397`

- Position 0: Letter prefix (encodes first 2 digits)
- Positions 1-11: PLID (Physical Label ID) encoding
- Positions 12-15: Type code (tag model)
- Position 16: Check digit

### Known Tag Types

| Type Code | Model | Resolution | Color |
|-----------|-------|-----------|-------|
| 1314 / 3145 | SmartTag HD110 | 400x300 | Mono |
| 1315 / 6275 | SmartTag HD L | 296x128 | Mono |
| 1317 / 1322 | SmartTag HD S | 152x152 | Mono |
| 1318 | SmartTag HD M | 208x112 | Mono |
| 1319 | SmartTag HD200 | 800x480 | Mono |
| 1327 | SmartTag HD M Red | 208x112 | Red |
| 1328 / 1370 / 1627 | SmartTag HD L Red | 296x128 | Red |
| 1336 | SmartTag HD110 Red | 400x300 | Red |
| 1339 / 1639 | SmartTag HD S Red | 152x152 | Red |
| 1351 | SmartTag HD150 | 648x480 | Mono |
| 1353 / 3547 | SmartTag HD150 Red | 648x480 | Red |
| 1344 | SmartTag HD L Yellow | 296x128 | Yellow |

## PP16 Protocol

PP16 is a 4x faster IR modulation mode discovered through protocol analysis. Each byte is encoded as 2 symbols (4 bits each) instead of 4 symbols (2 bits each).

- **PP4** (default): Standard modulation, compatible with all tags
- **PP16**: 4x faster, requires `[00 00 00 40]` preamble prepended to each frame

Toggle via serial (`tag pp16`) or Web UI settings. PP16 is used for image/text data frames only; broadcasts and LED commands always use PP4.

## RLE Compression

Large tags (648x480 = 38KB+ per image) benefit from RLE (Run-Length Encoding) compression. The firmware automatically compresses image data when RLE produces a smaller payload than raw.

Compression modes (configurable in settings):
- **Auto**: Use RLE if smaller than raw (default)
- **Raw**: No compression
- **RLE**: Force RLE compression

Typical compression ratios: 50-95% reduction for text/simple graphics, minimal reduction for photos.

## Color (RED/BWR) Tags

Red and Yellow tags require **dual-plane** data:
- **Primary plane**: Black/White pixel data
- **Secondary plane**: Color layer (where red/yellow pixels appear)

For B/W content on a color tag, the secondary plane is set to all-white (color clear). The firmware handles this automatically when the tag profile indicates a color model.

## Settings

Accessible via Web UI (`/tt/api/settings`) or serial:

| Setting | Default | Description |
|---------|---------|-------------|
| Compression | Auto | Raw / RLE / Auto |
| Data Repeats | 1 | Repetitions per data frame |
| Wake Repeats | 250 | Ping repetitions to wake tag |
| Page | 1 | Target page slot (0-7) |
| PP16 | On | Enable PP16 fast mode |

## Hardware Notes

- **IR LED**: GPIO 44 (built-in on Cardputer)
- **Carrier frequency**: ~1.25 MHz (generated via LEDC PWM)
- **Range**: 1-3 meters line-of-sight, depending on tag sensitivity
- **Timing**: Uses `portDISABLE_INTERRUPTS` for precise bit-bang timing (ESP32-S3 dual-core allows this safely)

<hr/>
<h2>❓ FAQ</h2>

<h3>❔ What IR pin and carrier frequency are used?</h3>
<p>GPIO 44 (built-in IR LED on Cardputer). The carrier is generated via LEDC PWM at 1,250,000 Hz (1.25 MHz) with 1-bit resolution on LEDC channel 7.</p>

<h3>❔ How many tag models are supported?</h3>
<p>45 tag profiles are defined in the firmware, covering SmartTag HD S/M/L/T/HD110/HD150/HD200 in Mono, Red and Yellow variants, plus DM and Continuum segment models.</p>

<h3>❔ Is PP16 always better than PP4?</h3>
<p>PP16 is 4x faster (2 symbols per byte instead of 4) but is only used for image and text data frames. Broadcasts and LED commands always use PP4 for compatibility. PP16 requires a <code>[00 00 00 40]</code> preamble prepended to each frame.</p>

<h3>❔ What are the compression options?</h3>
<p>Three modes: Auto (use RLE if it produces a smaller payload than raw), Raw (no compression), and RLE (force Run-Length Encoding). Auto is the default. RLE typically saves 50-95% on text and simple graphics.</p>
