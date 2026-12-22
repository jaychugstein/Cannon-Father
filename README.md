# Cannon Father

![Cannon Father](images/banner.png)

Father is a priest with a cannon and a mission from the Pope: the flock has
wandered far, and the bus isn't coming. Fire him as far as you can, bounce off
everything in sight, and spread the good word along the way.

By **Jay Chugstein** (jaychugstein) · MIT License · Arduboy FX / FX-C (uses the FX flash chip).

## Get it

- **In your browser:** [play it now](https://jaychugstein.github.io/Cannon-Father/) (works on phones too)
- **On your Arduboy, the easy way:** [open this page and click once](https://jaychugstein.github.io/Arduboy-Collection/). It puts all 15 of my games on an FX or FX-C, this one included, and replaces what's on there now
- **Just this game, on an Arduboy FX-C** (USB-C socket): [download CannonFather-FX-C.arduboy](https://github.com/jaychugstein/Cannon-Father/raw/main/release/CannonFather-FX-C.arduboy)
- **Just this game, on an Arduboy FX** (micro USB socket): get CannonFather.arduboy from [Releases](https://github.com/jaychugstein/Cannon-Father/releases/latest)
- To put a download on, open the [Arduboy Web Flasher](https://bateske.github.io/ArduboyWebFlasher/) in Chrome or Edge and pick the file
- **On your POOM:** [install it from this page](https://jaychugstein.github.io/POOM-Apps/#arduboy)
- **All 15 of my games together:** [The Jay Chugstein Collection](https://github.com/jaychugstein/Arduboy-Collection)

![](images/screenshot4.png) ![](images/screenshot5.png)

## Controls

B (the outer button) is the main button.

| Button | What it does |
|---|---|
| Up / Left | Raise the cannon |
| Down / Right | Lower the cannon |
| B (outer) | Start, set the aim, fire (hit the top of the power bar for a PERFECT shot) |
| A (inner) | Hold in the air to glide (Father spreads his cassock) |

One launch per round, then a Flight Report and back to the start.

## Sound

After the title, a church bell asks whether you want sound: arrows switch it ON or OFF
(it rings DING... DONG, or hangs still: SHHH...), A or B carries on. **Joyful, Joyful,
We Adore Thee** (Beethoven's Ode to Joy, public domain) plays on the menus and while you
aim. In the air, everything he hits makes its own sound: boing, sproing, BOOM, whoosh,
splat, pop, coo, DING, a hallelujah for the angel wings, a chime for every soul saved.

## What's out there

**On the ground:** trampolines, springs, bombs, 30° ramps, ground cannons that
relaunch him, updraft fans, mud, hay bales and cactuses.

**In the air:** stars, balloons, doves, church bells and angel wings.

Every hit knocks bibles loose. A bible that lands in a crowd **saves** them.
Everything is placed randomly for each launch.

The Flight Report shows distance, top speed, max height, air time, flips,
bounces, bibles dropped, souls saved, your total and your rank — from
**Altar Boy** all the way up to **Saint**.

## Install

Load `release/CannonFather.arduboy` (FX) or `release/CannonFather-FX-C.arduboy` (FX-C) with any FX-aware uploader (for example the
Arduboy Web Flasher or the Arduboy-Python-Utilities), or the `.hex` together
with `release/CannonFather-fxdata.bin` (these loose files are for the FX).

The game is built with `ARDUBOY_NO_USB` to save space, like most cart games:
to upload something else afterwards, press reset when the uploader asks.

## Building from source

The sketch is in `CannonFather/` (game code in `game.cpp`) and needs the
**Arduboy2**, **ArduboyFX** and **ArduboyTones** libraries.

* **Arduino IDE:** open `CannonFather/CannonFather.ino`, pick an Arduboy board,
  compile, then upload `CannonFather/fxdata/fxdata.bin` as the FX data.
* **Command line:** `./build.sh` (edit the paths at the top) → `build/CannonFather.hex`.

All the art (sprites, the animated home screen, the controls screen) is drawn
by Python scripts in `art/` and packed into the FX data:

```
cd art && python3 gen2.py      # needs Pillow; rewrites CannonFather/fxdata/ and the headers
```

## Browser version

`docs/` is a small web page that runs the real game file in the
[Ardens](https://github.com/tiberiusbrown/Ardens) emulator (MIT, by Peter Brown).
It's served by GitHub Pages from the `docs` folder.

## Credits

Made by Jay Chugstein (jaychugstein). I didn't make the parts below. These people did, and I'm grateful to every one of them.

| What | Who | Licence |
| --- | --- | --- |
| [Arduboy2](https://github.com/MLXXXp/Arduboy2), including its small letters | Scott Allen, from the [Arduboy library](https://github.com/Arduboy/Arduboy) by Kevin Bates and others | BSD-3-Clause |
| [ArduboyFX](https://github.com/MrBlinky/ArduboyFX) | Mr.Blinky | CC0 |
| [ArduboyTones](https://github.com/MLXXXp/ArduboyTones) | Scott Allen | MIT |
| [Arduino AVR core](https://github.com/arduino/ArduinoCore-avr) | Arduino and its contributors | LGPL-2.1 |
| [Ardens](https://github.com/tiberiusbrown/Ardens), the emulator that runs the browser version | Peter Brown | [MIT](docs/ARDENS_LICENSE.txt) |

**Music**, in the public domain: Joyful, Joyful, We Adore Thee, which is Beethoven's Ode to Joy.

The [Arduboy](https://www.arduboy.com) was created by Kevin Bates. This is a fan-made game. It isn't made, approved or supported by Arduboy.

## License

MIT. See [LICENSE](LICENSE).
