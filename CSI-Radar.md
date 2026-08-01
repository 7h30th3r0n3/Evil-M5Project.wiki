# CSI Radar

CSI Radar uses **WiFi Channel State Information** to detect human presence and motion without cameras. The ESP32-S3 captures CSI data from WiFi frames and analyzes subcarrier amplitude variations caused by human body reflections.

Based on the [ESPectre](https://github.com/francescopace/espectre) algorithm and [Espressif's esp-csi](https://github.com/espressif/esp-csi) reference implementation.

## How It Works

WiFi signals travel between a transmitter and receiver. When a person stands or moves between them, their body reflects and absorbs the signal, changing the **Channel State Information** (amplitude and phase of each OFDM subcarrier). The CSI Radar detects these changes in real-time.

## Modes

### Mode 1: Single Beacon (Recommended)

The Cardputer connects to a **CSI-Beacon** ESP32 access point and captures CSI from the direct link.

- Best signal quality (dedicated link, no noise)
- Requires 1 external ESP32 (C3 recommended) flashed with CSI-Beacon firmware
- Place the beacon 2-5 meters from the Cardputer

### Mode 2: Multi Beacon

Uses **ESP-NOW** to receive packets from multiple CSI-Beacon devices simultaneously via promiscuous mode.

- Better coverage with multiple beacons around a room
- Requires 2+ ESP32 devices with CSI-Beacon firmware
- Each beacon must have a unique ID (`beacon id N` via serial)

## CSI-Beacon Firmware

A standalone firmware for any ESP32 (C3, C6, S3, classic). Located at:
Available in the [CSI-Beacon repository](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/CSI-Beacon) or in the `CSI-Beacon/` folder of the project.

### Flashing

Flash with Arduino IDE or arduino-cli:
```
arduino-cli compile --fqbn esp32:esp32:esp32c3 CSI-Beacon.ino
arduino-cli upload --fqbn esp32:esp32:esp32c3 --port COMXX CSI-Beacon.ino
```

Replace `esp32c3` with `esp32c6`, `esp32s3`, etc. for other chips.

### Beacon Serial Commands

```
beacon id N        Set beacon ID (1-8), changes MAC to 1A:00:00:00:00:N
beacon channel N   WiFi channel (1-13, default 11)
beacon status      Show current config
beacon restart     Restart
beacon help        Show commands
```

### Beacon Specs

- Runs in **APSTA mode**: creates AP "CSI-Beacon-N" AND sends ESP-NOW broadcasts
- Fixed MAC per Espressif convention: `1A:00:00:00:00:ID`
- ESP-NOW broadcast at **100Hz** with HT40 bandwidth, MCS0 rate
- Compatible with both Single and Multi mode on the Cardputer

### Hardware Recommendation

**ESP32-C3 is the best beacon**. The ESP32-C6 has a [confirmed CSI bug](https://github.com/espressif/esp-idf/issues/14271) (missing L-LTF data, wrong subcarrier order). Use C3 for reliable CSI.

## Detection Algorithm (ESPectre)

The CSI Radar implements the full ESPectre pipeline:

1. **NBVI Subcarrier Selection**: Only 12 of 64 subcarriers are used (`{12,14,16,18,20,24,28,36,40,44,48,52}`), selected for stability (guard bands and DC excluded)
2. **CV-Normalized Turbulence**: `stddev / mean` of amplitudes across selected subcarriers (gain-invariant)
3. **Hampel Filter**: MAD-based outlier removal (window=7, threshold=5.0, scale=1.4826)
4. **Butterworth Lowpass IIR**: 1st-order, 11Hz cutoff at 100Hz sample rate
5. **Moving Variance**: Sliding window of 50 samples (~0.5s)
6. **Adaptive Threshold**: P95 percentile of calibration values x 1.1

### Detection States

| State | Meaning |
|-------|---------|
| **CALIBRATING** | Collecting baseline (200 frames, ~2s). Stay still. |
| **IDLE** | No presence detected |
| **MOTION** | Movement detected (variance > threshold) |
| **PRESENCE** | Strong presence (variance > 3x threshold) |

## Breathing Detection (BPM)

When the subject is **stationary** for ~5 seconds, the CSI Radar can detect breathing rate:

- **Bandpass filter**: 2nd-order Butterworth IIR, 0.1-0.5 Hz (6-30 BPM range)
- **Autocorrelation**: Finds the dominant periodic signal in the filtered data
- **Display**: BPM value in cyan + mini waveform in top-right corner

Requirements:
- Subject must be still (sitting/lying) at 1-3 meters from the beacon link
- Works best with Single Beacon mode (cleaner signal)
- Accuracy: ~85-90% vs medical sensors in optimal conditions

## Display

Oscilloscope-style display on the Cardputer's 240x135 screen:

- **Left**: Scrolling turbulence waveform (green = normal, yellow = motion, red = presence)
- **Right**: Vertical bar meter (green-yellow-red gradient)
- **Top**: Mode label, frame count, breathing waveform (when active)
- **Bottom**: Status (IDLE/MOTION/PRESENCE), turbulence value, sensitivity, BPM
- **Red dotted line**: Detection threshold

## Controls

| Key | Action |
|-----|--------|
| `+` / `-` | Adjust sensitivity (debounce 200ms) |
| `R` | Recalibrate baseline |
| `Backspace` | Exit to menu |

## Placement

### Single Beacon

```
                    2-5 meters
   [Beacon] ======================== [Cardputer]
               |  detection  |
               |    zone     |
               |  _ _ _ _ _  |
               | |  person | |
               | |_ _ _ _ _| |
```

Place the beacon and Cardputer facing each other, 2-5 meters apart. The detection zone is the space between them. A person walking through or standing in this zone disturbs the WiFi signal.

### Multi Beacon (2+)

```
              [Beacon 1]
                  |
                  |
   [Beacon 2] ----.---- [Cardputer]
                  |
                  |
              [Beacon 3]
```

Spread beacons around the area to cover more angles. Each beacon creates an independent detection link with the Cardputer.

### Tips

- **Height**: table level (~80cm), not on the floor
- **Line of sight**: avoid large metal objects directly between devices
- **Calibration**: leave the room or stay still during "CALIBRATING" (~2s)
- **Sensitivity**: use +/- keys to find the right level for your environment
- **Distance**: too close (<1m) = oversaturated, too far (>5m) = weak signal
- **Breathing detection**: subject must be still, 1-3m from the beacon link

<hr/>
<h2>❓ FAQ</h2>

<h3>❔ How many frames are needed for calibration?</h3>
<p>200 frames (defined as <code>CSI_CAL_FRAMES</code>). At 100Hz from a beacon, calibration takes about 2 seconds. Stay still during this phase so the baseline reflects an empty room.</p>

<h3>❔ Which subcarriers are used for detection?</h3>
<p>12 out of 64 OFDM subcarriers are selected: <code>{12, 14, 16, 18, 20, 24, 28, 36, 40, 44, 48, 52}</code>. These are stable, non-adjacent subcarriers with guard bands and DC subcarrier excluded. This is the ESPectre NBVI default set.</p>

<h3>❔ What is the valid BPM range for breathing detection?</h3>
<p>6 to 30 BPM. Values outside this range are discarded as invalid. The bandpass filter isolates 0.1-0.5 Hz (matching normal human respiratory rate). The subject must remain still for at least 5 seconds for detection to activate.</p>

<h3>❔ Does CSI work through walls?</h3>
<p>WiFi signals pass through most walls, so CSI can detect presence in adjacent rooms. However, signal attenuation through walls reduces sensitivity. Best results are achieved with line-of-sight between beacon and Cardputer at 2-5 meters.</p>
