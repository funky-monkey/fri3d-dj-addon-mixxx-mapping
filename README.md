# Fri3d DJ Add-on — Mixxx Mapping

A complete [Mixxx](https://mixxx.org) controller mapping for the **Fri3d DJ Add-on** hardware. Plug in your add-on over USB and get full two-deck DJ control with scratch encoders, 3-band EQ, hot cues, and LED feedback — no configuration required.

---

## What's Included

| File | Purpose |
|---|---|
| `Fri3d-DJ-Addon.midi.xml` | Controller preset — maps every knob, fader, button, and encoder |
| `Fri3d-DJ-Addon.js` | Companion script — scratch encoder logic, play toggle, LED helpers |

---

## Hardware Overview

The Fri3d DJ Add-on is an open hardware controller built around the Fri3d Badge ecosystem. It connects to your computer via USB and presents itself as a standard USB MIDI device.

```
LEFT DECK                          RIGHT DECK
┌──────────────────────────────────────────────┐
│ [EQ Hi] [EQ Mid] [EQ Lo]   [EQ Hi] [EQ Mid] [EQ Lo] │
│ [Fader L]    [Crossfader]       [Fader R]    │
│ [Encoder L]                     [Encoder R]  │
│ [Play] [Cue]               [Play] [Cue]      │
│ [Hot1] [Hot2]              [Hot1] [Hot2]     │
└──────────────────────────────────────────────┘
```

---

## Control Reference

### Left Deck

| Hardware | Mixxx Function |
|---|---|
| Top knob | EQ High |
| Middle knob | EQ Mid |
| Bottom knob | EQ Low |
| Left fader | Volume |
| Left encoder | Scratch / jog wheel |
| Button 1 | Play / Pause (toggle) |
| Button 2 | Cue (hold = cue, release = resume) |
| Button 3 | Hot Cue 1 (press = jump or set; hold = preview) |
| Button 4 | Hot Cue 2 |

### Right Deck

| Hardware | Mixxx Function |
|---|---|
| Top knob | EQ High |
| Middle knob | EQ Mid |
| Bottom knob | EQ Low |
| Right fader | Volume |
| Right encoder | Scratch / jog wheel |
| Button 5 | Play / Pause (toggle) |
| Button 6 | Cue |
| Button 7 | Hot Cue 1 |
| Button 8 | Hot Cue 2 |

### Global

| Hardware | Mixxx Function |
|---|---|
| Bottom fader | Crossfader |

### LED Feedback

| LED | Lights up when… |
|---|---|
| LED 1 / 5 (below Play) | Deck is playing — **green** |
| LED 2 / 6 (below Cue) | At the cue point — **orange-red** |
| LED 3 / 7 (below Hot1) | Hot cue 1 is set — **blue** |
| LED 4 / 8 (below Hot2) | Hot cue 2 is set — **teal** |

---

## Installation

### Find your Mixxx user mappings folder

| Platform | Path |
|---|---|
| **macOS** | `~/Library/Application Support/Mixxx/controllers/` |
| **Windows** | `%LOCALAPPDATA%\Mixxx\controllers\` |
| **Linux** | `~/.mixxx/controllers/` |

> **Tip:** You can open the folder directly from Mixxx: go to **Preferences → Controllers** and click **Open User Mapping Folder**.

### Copy the files

Copy **both** files into the controllers folder:

```
Fri3d-DJ-Addon.midi.xml
Fri3d-DJ-Addon.js
```

Both files must be in the **same folder** — the XML references the JS file by name.

### Enable the mapping in Mixxx

1. Connect the Fri3d DJ Add-on via USB.
2. Open Mixxx and go to **Preferences → Controllers**.
3. Select **Fri3d Badge DJ Addon MIDI 1** from the device list.
4. Set **Mapping** to **Fri3d DJ Add-on**.
5. Click **Apply** and close Preferences.

The LEDs on the controller will go dark for a moment and then reflect the current deck state — that means it's working.

---

## Scratch Behaviour

The encoders behave as vinyl scratch wheels at **33⅓ RPM**. They are always in scratch mode — spin them to scratch and stop spinning to let the track resume at normal speed (with a natural ramp-down, like releasing a vinyl record).

If the scratch feels too sensitive or sluggish, you can tune it by editing `Fri3d-DJ-Addon.js` and changing the parameters in `engine.scratchEnable()`:

```js
engine.scratchEnable(
    1,          // deck number
    128,        // intervals per revolution (encoder resolution)
    33.333,     // RPM (try 45 for faster response)
    0.125,      // alpha — higher = more responsive, less smooth
    0.00390625, // beta  — alpha / 32
    true        // ramp on release
);
```

---

## Full RGB LEDs via SysEx

The default mapping uses the hardware's 9-colour preset palette (controlled via simple CC messages). The hardware also supports full 24-bit RGB colour via MIDI SysEx. The helper function `FriDJ.setLedRGB(index, r, g, b)` is available in the script if you want to extend the mapping with custom colours:

```js
// Example: set LED 0 to a custom purple
FriDJ.setLedRGB(0, 128, 0, 200);
```

SysEx format: `F0 13 37 <led> <r>>1> <g>>1> <b>>1> F7`
(RGB values are shifted right by 1 bit to fit MIDI's 7-bit SysEx data bytes.)

---

## Updating the Firmware

If knobs or buttons don't respond, the add-on firmware may need updating. Use the [Fri3d Web Flasher](https://fri3d.be) to update directly from your browser.

---

## Compatibility

Tested with **Mixxx 2.4** and **Mixxx 2.5**. Should work with any Mixxx version that supports MIDI scripting (2.1+).

---

## License

This mapping is released under the [MIT License](LICENSE). The Fri3d DJ Add-on hardware is an open hardware project by [Fri3dCamp](https://fri3d.be).
