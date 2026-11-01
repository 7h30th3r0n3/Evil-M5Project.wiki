<div align="center">
  <h1>🛰️ Cap LoRaWAN</h1>
  <p>
    Passive <strong>LoRaWAN</strong> sniffer on the <strong>SX1262</strong> Cap HAT.<br/>
    Receives LoRa uplinks, parses the LoRaWAN MAC layer, and logs frames.
  </p>
</div>

<hr/>

<h2>🚀 What it does</h2>

- **Receive-only** capture of LoRa packets on the configured region frequency (e.g. EU868).
- Parses the **LoRaWAN** MAC header: message type (join / unconfirmed / confirmed up), **DevAddr**, FCnt, FPort, FCtrl.
- Displays and logs received frames to SD for later analysis.

<h2>🎛️ Use</h2>

1. Attach the **SX1262** Cap HAT.
2. Open **Cap LoRaWAN** from the menu.
3. Received frames appear live; captures are written to SD.
4. `DEL` / back to exit.

<h2>📝 Notes</h2>

- This is a **sniffer** - it does not join a network or transmit.
- Payloads of other networks stay encrypted (AppSKey/NwkSKey not known); what you get is the clear MAC-layer metadata (DevAddr, counters, ports), useful for presence/traffic analysis of your own devices.

<hr/>

<div align="center">
  <sub>Receive-only. Capture of networks you own or are authorized to analyze.</sub>
</div>
