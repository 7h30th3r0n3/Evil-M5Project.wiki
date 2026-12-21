# Adding a feature (module) to Evil-M5Project V2

This guide explains how to add a new feature to Evil V2: the module skeleton, where it
appears in the menu, how to give it an icon, and how to make it work on every supported
board from one source file. It uses the real "Scan WiFi Deep" module as a worked example.

> V2 is one firmware that runs on many boards (Cardputer, Core2, CoreS3, Stick family,
> T-Deck, T-Pager, CYD, and more). A feature is written once, against abstract interfaces,
> and the kernel adapts it to each panel and input scheme. You never touch board code to
> add a feature.

---

## 1. The big picture

- A feature is a **Module**: a small C++ class in `src/modules/<area>/<name>.h`.
- The kernel owns the lifecycle. Your module gets `enter()` once, `loop()` every frame,
  and `exit()` once. You draw through the abstract `Display`, read input through `Context`,
  and request radios through the arbiter. You never call `M5.*` or touch GPIO directly.
- You register the module once in `src/registry.cpp`. That is what puts it in the menu and
  gives it a category.
- The board is only ever visible to you as a **capability bitmask** (`CAP_WIFI`, `CAP_SD`...).
  The kernel hides any module whose required caps the current board does not have.

---

## 2. Minimal skeleton

Create `src/modules/<area>/my_feature.h`:

```cpp
#pragma once
#include <Arduino.h>
#include "../../core/module.h"
#include "../../core/theme.h"
#include "../../core/layout.h"

namespace evil {

class MyFeatureModule : public Module {
 public:
  const char* name() const override { return "My Feature"; }   // menu label + launch-by-name key
  uint32_t    caps() const override { return CAP_WIFI; }        // required board capabilities (OR them)
  uint16_t    heapBudgetK() const override { return 20; }       // peak KB this module needs

  bool enter(Context& ctx) override {
    (void)ctx;
    // acquire buffers/radios here. Return false to abort cleanly (exit() will NOT be called).
    return true;
  }

  Tick loop(Context& ctx) override {
    if (ctx.nav == Nav::BACK) return Tick::DONE;   // leave the module
    // ... one frame of work; draw via ctx.display ...
    draw(ctx);
    return Tick::CONTINUE;                          // Tick::DONE returns to the menu
  }

  void exit(Context& ctx) override {
    (void)ctx;
    // release EVERYTHING acquired in enter(). Always called after a successful enter().
  }

 private:
  void draw(Context& ctx) {
    Display& d = ctx.display;
    int y = lay::header(d, "My Feature");           // responsive title bar, returns body-start y
    d.setText(theme().menuTextUnfoc, color::Black, lay::body(d));
    d.text(lay::px(d, 6), y, "Hello from every board");
    d.flush();
  }
};

}  // namespace evil
```

### Lifecycle contract

- `enter()` -> `loop()` (repeatedly) -> `exit()`. If `enter()` returns `false`, `exit()` is
  not called, so do not leave anything half-acquired on the false path.
- `loop()` runs one frame. Return `Tick::CONTINUE` to keep running, `Tick::DONE` to go back
  to the menu. Do not block for long inside one `loop()` call: keep frames short so the UI
  stays responsive and `BACK` always works. For long work (a scan, a download), do a slice
  per frame and track state in members.
- `exit()` must release every radio, buffer, socket, or file you acquired.

### `Context` (what each frame gives you)

| field          | meaning                                                             |
|----------------|---------------------------------------------------------------------|
| `ctx.display`  | the abstract screen. Draw here, never `M5.Display`.                 |
| `ctx.nav`      | the logical action this frame (`Nav::UP/DOWN/LEFT/RIGHT/SELECT/BACK`, or `Nav::NONE`). |
| `ctx.key`      | raw typed char this frame (`0` if none / no keyboard).              |
| `ctx.boardCaps`| the active board's capability bitmask.                              |
| `ctx.fn`, `ctx.ctrl` | modifier keys held (false on boards without them).            |

---

## 3. Placement: register the module

Everything about where a feature shows up lives in `src/registry.cpp`. Two arrays must stay
**1:1 aligned** (same length, same order, same `#ifndef EVIL_LITE` guards):

1. `s_modules[]` (the factory list) decides the order in the menu.
2. `s_cats[]` gives each module its category.

To add a module:

```cpp
// (a) include it at the top of registry.cpp
#include "modules/wifi/my_feature.h"

// (b) add it to s_modules[] where you want it in the menu order
    MKF(WifiScanModule),        // 1  Scan WiFi
    MKF(MyFeatureModule),       // <- new; everything below shifts down by one
    MKF(WifiScanDeepModule),    // ...

// (c) add the SAME-position category to s_cats[] (keep the two arrays aligned!)
  CAT_WIFI, CAT_WIFI, CAT_WIFI, CAT_WIFI,   // one CAT_ per module, matching order
```

Notes:

- Inserting in the middle shifts the numeric index of every later module. That only affects
  index-based references (the auto-launch position in settings, `run <N>` on serial); launch
  by name is unaffected. Appending at the end avoids the shift but, in the categorized menu,
  the item lands at the bottom of its category instead of next to a sibling.
- The categorized menu (default) groups by category, so an item's **neighbours** come from its
  `CAT_`, and its order within the category follows `s_modules[]` order.

### Settings-only / hidden modules

If a feature should be reachable but **not** listed in the main menu (like "Download /evil
Files", which lives under Settings), override:

```cpp
bool menuHidden() const override { return true; }
```

The kernel appends hidden-but-runnable modules after the visible count, so launch-by-name
(`kernelRequestModule("My Feature")`, e.g. from a Settings action) and `runModule()` still
reach them while the menu never shows them.

---

## 4. Category and icon

### Category

Pick a `CAT_` from `src/registry.h` (`enum`). It sets the menu grouping, the accent colour,
and the default icon:

| category     | colour      | typical features                       |
|--------------|-------------|----------------------------------------|
| `CAT_WIFI`   | blue        | scans, deauth, karma, probe            |
| `CAT_PORTAL` | purple      | captive portal, credentials            |
| `CAT_BLE`    | cyan        | BLE scan/spam/sniff                    |
| `CAT_NFC`    | orange      | NFC/HAT tag work                       |
| `CAT_SUBGHZ` | pink        | sub-GHz / CC1101 HAT                    |
| `CAT_NET`    | green       | network tools, servers, downloader     |
| `CAT_HID`    | teal        | USB HID / BadUSB / lockpicker          |
| `CAT_GPS`    | lime        | GPS, wardriving, geofences             |
| `CAT_IR`     | red         | infrared                               |
| `CAT_MESH`   | violet      | mesh (bitchat...)                      |
| `CAT_UART`   | chartreuse  | serial / shells                        |
| `CAT_SYS`    | grey        | settings, system, file manager         |

### Icon

Icons are 24x24 Material glyphs in `src/core/material_icons.h`, drawn vectorially (they scale
to any panel). A module with no entry falls back to its category icon.

To give a module its own icon, add one row to `kModMatIcon[]`, keyed by the exact module
`name()`:

```cpp
static const MatIcon kModMatIcon[] = {
  { "Scan WiFi", kMI_0 },
  { "Scan WiFi Deep", kMI_83 },   // reuse an existing glyph (here: radar) ...
  // ... or define a new 24-entry bitmap (bit23 = leftmost column) and point to it.
};
```

Reuse an existing `kMI_*` bitmap when a suitable glyph exists; only add a new array when you
need a genuinely new glyph.

---

## 5. Multi-device support (the important part)

One source file must work on a 240x135 Cardputer, a 320x240 Core2, a 480x222 T-Pager, and
3-button Sticks. Four things make that happen.

### 5.1 Capabilities gate what runs where

Return the caps your feature truly needs from `caps()`. The kernel computes
`(caps() & ~boardCaps)` and **hides** the module on any board that lacks one, so it never
shows up where it cannot work.

| capability     | present when...                                  |
|----------------|--------------------------------------------------|
| `CAP_WIFI`     | the board has WiFi (all current boards)          |
| `CAP_BLE`      | BLE controller available                         |
| `CAP_SD`       | an SD slot (SD-less boards run on internal FS)   |
| `CAP_KEYBOARD` | a physical keyboard (Cardputer, T-Deck, T-Pager) |
| `CAP_IMU`      | accelerometer/IMU                                |
| `CAP_TOUCH`    | touch screen                                     |
| `CAP_HAT_BUS`  | the M5 HAT bus (CC1101/NFC HATs)                 |
| `CAP_IR`       | IR LED                                           |
| `CAP_USB_HOST` | USB host (BadUSB)                                |
| `CAP_PSRAM`    | PSRAM present                                    |
| `CAP_SPEAKER`  | a speaker                                        |
| `CAP_LORA`     | SX1262 LoRa (HAT, or onboard T-Deck/T-Pager)     |

Request only what you need. A feature that works on all boards needs just `CAP_WIFI` (or
`CAP_NONE`). Do not require `CAP_KEYBOARD` unless the feature is unusable without one.

### 5.2 Responsive drawing

Never hardcode pixel coordinates for a 240x135 screen. Use the `lay::` helpers in
`src/core/layout.h`, which scale from a factor derived from screen height (1.0 on the
Cardputer's 135px, ~1.78 on a 240px panel):

```cpp
lay::scale(d)         // the raw factor
lay::body(d)          // body text size      lay::title(d) / lay::hint(d)
lay::px(d, 10)        // 10 Cardputer px, scaled to this panel
lay::header(d, "Title")   // draws the top bar, returns the body-start y
lay::footer(d, "SEL ok  BACK")
lay::rowH(d)          // one list-row height
```

Lay things out from `d.width()` / `d.height()` and `lay::px()`, never from magic numbers.
This is why the same screen reads correctly from a Stick up to a T-Pager.

### 5.3 Input works on every control scheme

Read `ctx.nav` for logical actions, not raw keys. The kernel already maps each board's
controls to the same `Nav` set:

- Cardputer / T-Deck keyboard arrows, Core2/CoreS3 three buttons, the Stick family's limited
  buttons, and the T-Pager rotary + keyboard all produce `Nav::UP/DOWN/LEFT/RIGHT/SELECT/BACK`.
- Some boards cannot produce `LEFT`/`RIGHT` easily (the T-Pager rotary is one axis; its
  keyboard maps `,` and `.` to LEFT/RIGHT instead). **Design so the feature is usable without
  LEFT/RIGHT**: for a value you adjust with LEFT/RIGHT, also let `SELECT` step it forward, so
  a three-button board can still reach every value. Scan WiFi Deep does exactly this in its
  config screen.
- Use `ctx.key` only for genuinely keyboard-centric extras (typing a name, letter shortcuts),
  and always keep a `Nav`-only path for boards with no keyboard.

### 5.4 Heap budget

`heapBudgetK()` is your peak RAM estimate in KB. The kernel refuses to launch a module when
free heap is below it (and shows a clear message) rather than letting it crash. Set it to the
real peak (TLS sockets need ~40K, a full-screen canvas is width*height*2 bytes). Too low and
the board OOM-crashes mid-feature; too high and it needlessly blocks on small-RAM boards.

---

## 6. Shared services

- `radio()` arbiter: `radio().acquire(Radio::WIFI | BLE | ...)` in `enter()`, `radio().release()`
  in `exit()`. Only one owner of a radio at a time.
- `storage()`: config (`cfgStr/cfgInt`), text files, `/evil` paths on SD or internal FS.
- `netStore()`: the shared scanned-network list (scans fill it; Select Network / Clone read it).
- `theme()`: colours (`taskbarBg`, `menuTextUnfoc`, ...). Use these, not raw literals, so the
  user's theme applies and colours render true on 8bpp canvases.

---

## 7. Test without the hardware menu

The serial console (115200) drives the kernel headlessly:

| command            | effect                                             |
|--------------------|----------------------------------------------------|
| `menudump`         | list the visible menu (confirm placement / hiding) |
| `run <name>`       | launch a module by exact `name()` (hidden ones too)|
| `run <N>`          | launch visible menu index N                         |
| `up/down/left/right/ok/back` | inject a nav action                       |
| `shot`             | dump the current screen (decode to PNG offline)    |
| `state`            | current menu/module + cursor                        |

Build for a target with `tools/build.sh <target>` (for example `cardputer`, `core2`,
`generic-tpager`). A clean build of `cardputer` plus one small screen (240x135) and one large
(T-Pager 480x222) is a good quick cross-device check.

---

## 8. Checklist

- [ ] Module in `src/modules/<area>/<name>.h`, `name()` / `caps()` / `heapBudgetK()` set.
- [ ] `enter()`/`loop()`/`exit()` balanced; no blocking frames; `BACK` exits.
- [ ] Registered in `s_modules[]` **and** `s_cats[]` at the same position (arrays stay aligned).
- [ ] Category chosen; custom icon added to `kModMatIcon[]` if wanted.
- [ ] Drawing uses `lay::` + `d.width()/height()`, no hardcoded 135px coordinates.
- [ ] Input reads `ctx.nav`; a `SELECT`-only path exists where LEFT/RIGHT is used.
- [ ] `caps()` requires only what is genuinely needed (so it shows on the right boards).
- [ ] Builds clean on at least one small and one large panel; `menudump` / `run <name>` verified.
