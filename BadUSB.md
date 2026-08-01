BadUSB attacks by emulating keyboard/mouse inputs to execute predefined scripts or commands with provided script.

It can be triggered by the portal ! 

[BadUsbScript](https://github.com/7h30th3r0n3/Evil-M5Project/tree/main/SD-Card-File/BadUsbScript)
<hr/>
<h2>❓ FAQ</h2>

<h3>❔ What script format is supported?</h3>
<p>DuckyScript-compatible syntax. Scripts are <code>.txt</code> files placed in <code>/evil/BadUsbScript/</code> on the SD card. About 57 commands are supported including STRING, DELAY, ENTER, GUI, ALT, CTRL, SHIFT, arrow keys, function keys, and modifier combos (CTRL-ALT, CTRL-SHIFT, etc.).</p>

<h3>❔ Can scripts be run from the WebUI?</h3>
<p>Yes. The Admin WebUI at <code>/list-badusb-scripts</code> lists all scripts from the SD card and lets you run them with one click.</p>

<h3>❔ What operating systems are compatible?</h3>
<p>The Cardputer emulates a standard USB HID keyboard, so it works with any OS that supports USB keyboards (Windows, macOS, Linux). Scripts should be adapted for the target OS (e.g., GUI r for Windows Run dialog, GUI+Space for macOS Spotlight).</p>
