<div align="center">
  <h1>🎮 Controls</h1>
  <p>Evil runs the <b>same universal navigation model</b> on every board. Only the physical input changes per device, this page maps it.</p>
</div>

<hr/>

<h2>🧭 The universal model</h2>

Every screen is driven by six actions, plus text entry:

| Action | Role |
|---|---|
| **UP / DOWN** | Move the selection (auto-repeat when held) |
| **LEFT / RIGHT** | Change page or adjust a value (on screens that use them) |
| **SELECT** | Confirm / open |
| **BACK** | Go back / cancel |
| **Text** | Type SSIDs, passwords, filenames, etc. |
| **Shortcut picker** | One-shot key pick (y / n / r / s …) on keyboard-less boards, raised by a long-press |

<hr/>

<h2>🎛️ Controls per device</h2>

<h3>⌨️ Cardputer / Cardputer ADV <sub>(full keyboard)</sub></h3>

| Action | Key |
|---|---|
| UP / DOWN / LEFT / RIGHT | <code>;</code> / <code>.</code> / <code>,</code> / <code>/</code> (arrow cluster) |
| SELECT | <code>Enter</code> |
| BACK | <code>Del</code> (nav) or <code>`</code> / <code>ESC</code> (cancel a field) |
| Text | any printable key; in a text field the arrow cluster types too, and <code>Del</code> = backspace |
| Modifiers | <code>Fn</code>, <code>Ctrl</code> (used by some modules) |

<h3>🖐️ Core2 / CoreS3 / CoreS3 SE <sub>(touch + 3 buttons)</sub></h3>

- **Buttons:** <code>BtnA</code> = UP (hold to repeat), <code>BtnC</code> = DOWN, <code>BtnB</code> click = SELECT, <code>BtnB</code> hold = BACK.
- **Touch:** tap = SELECT, swipe up/down = UP/DOWN, swipe left/right = page LEFT/RIGHT.
- **Text:** on-screen keyboard (<code>BtnA</code> previous glyph, <code>BtnC</code> next glyph, <code>BtnB</code> type).

<h3>🔘 Fire <sub>(3 buttons, no touch)</sub></h3>

Same 3-button scheme as Core2 (<code>BtnA</code> = UP, <code>BtnC</code> = DOWN, <code>BtnB</code> click = SELECT, hold = BACK). Text via the button cursor keyboard.

<h3>📍 StickC Plus / Plus2 / StickS3 / AtomS3R <sub>(buttons only)</sub></h3>

The few buttons map to UP / DOWN / SELECT / BACK (the smallest boards fall back to a 2-3 button floor).
- Short press = navigate / SELECT, hold = BACK.
- Text and shortcuts via the button cursor keyboard and the long-press shortcut picker.

<h3>⌨️ Tab5 <sub>(external keyboard + touch)</sub></h3>

With the A164 QWERTY keyboard: <code>Enter</code> = SELECT, <code>Esc</code> = BACK, <code>Backspace</code> = erase, arrow keys move, any key types. Without the keyboard, the touchscreen + on-screen keyboard drive everything.

<h3>👆 CYD / AWOK Touch <sub>(touchscreen)</sub></h3>

Tap the nav zones (top = UP, bottom = DOWN, centre = SELECT, with left/right zones for pages); on-screen keyboard for text.

<h3>🔲 AWOK Mini <sub>(buttons)</sub></h3>

Button navigation like the Stick family (UP / DOWN / SELECT / BACK + button cursor keyboard).

<h3>🖱️ LilyGo T-Deck <sub>(trackball + keyboard)</sub></h3>

- **Trackball:** roll = UP / DOWN / LEFT / RIGHT, centre click = SELECT.
- **BlackBerry keyboard:** <code>Enter</code> = SELECT, <code>Esc</code> / <code>Backspace</code> = BACK, <code>,</code> = LEFT and <code>.</code> = RIGHT in nav mode, any key types.

<h3>🎡 LilyGo T-LoRa Pager <sub>(rotary + keyboard)</sub></h3>

- **Rotary wheel:** turn = UP / DOWN, click = SELECT, long-press = BACK (no rotary LEFT/RIGHT, use the keyboard <code>,</code> / <code>.</code> for those).
- **TCA8418 QWERTY keyboard** for text.
