<div align="center">
  <h1>📡 WiFi Radar</h1>
  <p>
    A passive 802.11 + BLE activity radar.<br/>
    Sweeps the air in promiscuous mode and plots nearby RF activity as a live radar scope.
  </p>
</div>

<hr/>

<h2>🚀 What it does</h2>

- **Passive only** - listens in promiscuous mode, transmits nothing.
- Classifies 802.11 traffic (management / control / data) and counts activity per channel.
- Scans BLE advertisements alongside WiFi.
- Draws a live **radar scope** with blips for activity and a running histogram, plus deauth-burst detection.

<h2>🎛️ Use</h2>

1. Open **WiFi Radar** from the menu.
2. The scope starts sweeping immediately; blips grow with nearby activity.
3. `DEL` / back to exit.

<h2>🧪 Wireshark bridge (optional)</h2>

The capture can be streamed to **Wireshark** on a computer via the extcap helper shipped in the repo (`tools/evil-wifi-radar-extcap.py`, see `tools/WIRESHARK-CARDPUTER.md`), so you can inspect frames live on the desktop.

<hr/>

<div align="center">
  <sub>Receive-only. No injection, no deauth, no jamming.</sub>
</div>
