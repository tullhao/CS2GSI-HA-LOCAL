## CS2 Local Claude 2.1 – Multi-language

The app now speaks **English, Português (Brasil) and Deutsch**. English is the default, and on first start the tool asks which language you want.

**One file, double-click, done.** Download `CS2LocalClaude.exe`, run it, confirm the Windows prompt.
Nothing needs to be installed or downloaded. No Python and no OpenRGB required.

### New in 2.1
- **English by default** – the whole interface is now in English out of the box
- **Language picker on first start**: English, Português (Brasil), Deutsch
- change the language any time in ⚙ Settings (takes effect after a restart)
- everything is translated: setup, devices, effects, the live view, all 22 situation names and descriptions, device types, dialogs and error messages

### What the tool does for you
- finds Counter-Strike 2 and writes the Game State Integration config automatically
- starts the built-in RGB engine invisibly and detects every RGB device (motherboard, ARGB headers, RAM, GPU, Logitech, Corsair, Razer …)
- checks for the PawnIO driver needed for RGB RAM and installs it after your approval (bundled in the EXE)
- detects programs such as Logitech G HUB or Gigabyte RGB Fusion that block detection and closes them for the session if you want
- restores your previous colors on exit and remembers your settings

### Situations
- 22 fully configurable situations: color or team color, effect, speed, duration, brightness, priority, preview
- states include Kill, Headshot, Reload, Low ammo, Round lost, Warmup and **Bomb would be lethal** (new CS2 field `health_c4_preview`)
- default colors as before: CT blue, T green, bomb blinks faster and faster, flash white, explosion red until the next round

### Notes
- Home Assistant keeps working independently: CS2 feeds several configs at the same time.
- Windows SmartScreen may warn about new, unsigned EXE files: "More info" → "Run anyway".
- Bundles OpenRGB 1.1 (GPL-2.0) and the PawnIO setup unchanged. Sources in `licenses/SOURCES.txt`.
