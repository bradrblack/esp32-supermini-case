# ESP32 SuperMini case

A small snap-together 3D-printed case for a bare **ESP32-C3 SuperMini** or
**ESP32-C6 SuperMini**. It has no screws and no glue, and you can still press RESET
through the lid.

![Closed case](images/closed.png)

| Exploded, ESP32-C3 lid | Exploded, ESP32-C6 lid |
|---|---|
| ![Exploded view with the C3 lid](images/exploded-c3.png) | ![Exploded view with the C6 lid](images/exploded-c6.png) |

## Features

- **One tray for both boards.** The C3 lid has a block that fills the 2.8 mm behind the
  shorter C3; the C6 lid doesn't.
- **Tilt-in snap fit.** Push the USB-C into the end-wall hole first, then press the
  rear of the board down past the bumps on two flexing side ribs. Floor rails run
  inboard of the pin rows, with gutters under the pins, so solder joints touch nothing.
- **RESET through the lid**: a flex tab with a plunger over the button.
- **LED window**: the lid is thinned to 0.6 mm over the RGB LED, so it glows through
  a translucent lid.
- **Optional magnet mount**: two 10 x 3 mm neodymium discs press into pockets in the
  floor, with 0.6 mm of plastic between the magnets and the steel.
- **Snap-on lid**: a wedge on each lid skirt clicks into a divot in the tray wall.
  The 8 x 1 mm pry slot above the USB port takes a small screwdriver to pop it off.
- **Easy board removal**: an 8 mm notch in the rear wall (filled by a plug on the lid)
  lets a fingernail under the board's rear edge.

![Rear notch for lifting the board out](images/removal-notch.png)

## What to print

| Part | File | Notes |
|---|---|---|
| Tray | `stl/tray.stl` | or `stl/tray_magnets.stl` for the magnet mount |
| Lid for an ESP32-C3 | `stl/lid_c3.stl` | has the block behind the board |
| Lid for an ESP32-C6 | `stl/lid_c6.stl` | |

The tray and lid are **30 x 25.8 x 14 mm** together (15.8 mm tall with the magnet tray).

For a C3-only case that's 2.8 mm shorter (**27.2 x 25.7 x 14 mm**), use the matching set in
`stl/c3-only/`: `tray.stl` (or `tray_magnets.stl`) and `lid.stl`. Don't mix those with the
files above.

**Printing**: PLA, 0.2 mm layers, no supports. Print the tray open side up and the lid
top face down (the STL is already oriented that way). A translucent lid shows the LED.

## Assembly

1. Magnet tray only: press the two magnets into their pockets first.
2. Hold the board USB-C first, with its rear end tilted up. Push the USB-C into the
   end-wall hole, then press the rear down until it clicks past the bumps.
3. Push the lid straight down until the four wedges click.

To take the board out, pry the lid off at the slot above the USB port. Then put a
fingernail or a small flat screwdriver in the rear notch, under the board's edge, and
lift.

## Board dimensions

| Board | Size used | Source |
|---|---|---|
| ESP32-C3 SuperMini | 22.7 x 17.7 mm, RESET 8.8 mm from the USB end, 5.9 mm from the edge | measured |
| ESP32-C6 SuperMini | 25.5 x 17.9 mm | nominal (25.5 x 18); RESET and LED positions assumed the same as the C3 |

**Check a C6 before printing its lid**: if its RESET button isn't 8.8 mm from the USB
end, change `btn_from_front` / `btn_from_edge` in the source and re-export.

## Source

`src/supermini_case.scad` (OpenSCAD) builds every part. The settings at the top hold
the board sizes, the clearances and the `magnets` option. `board` is `"both"` (the
default), `"c3"` or `"c6"`, and `fit_board` picks which lid the `"both"` tray gets. The
render commands are in the file header, for example:

```sh
cd src
openscad -o ../stl/lid_c6.stl -D 'part="lid"' -D 'fit_board="c6"' supermini_case.scad
./check_case.sh supermini_case.scad    # clash check: every line must say ok
```

`check_case.sh` needs `openscad` and `python3`.

Derived from the slide-in case in [device-monitor](https://github.com/bradrblack/device-monitor).
