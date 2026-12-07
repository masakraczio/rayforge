# GRBL 1.1h XY.1

This variant is based on [gnea/grbl v1.1h.20190825][upstream]. It targets
an ATmega328P at 16 MHz with the standard Grbl AVR pin map. The CH340
USB interface alone does not identify the microcontroller or pin map.
Confirm both against the board before installing this image.

| Command | Behavior |
| --- | --- |
| `$H` (Candle Home) | Homes X, then Y |
| `$HX`, `$HY` (Rayforge Home XY) | Homes one axis at a time |
| `$HZ` | Rejected before homing starts |
| `$I` | Reports the XY.1 build and option `H` |

The homing cycles leave the Z position alone. They skip EEPROM startup
blocks at the end of homing so a stored block cannot move Z during Home.
The normal startup behavior at reset is unchanged. The build enables
hard-limit software debounce, matching the `S` flag reported by the
original controller.

## Building

Extract the upstream source and run the following from its root. Set
`PATCH_FILE` to the absolute path to the supplied `xy-homing.patch`.

```sh
git apply "$PATCH_FILE"
arduino-cli compile --fqbn arduino:avr:uno --library ./grbl \
  --output-dir ./dist ./grbl/examples/grblUpload
```

The application image is `dist/grblUpload.ino.hex`. The build was
compiled with Arduino AVR core 1.8.8 and has not been tested on the
VEVOR controller. Keep a copy of the original firmware and the
controller's `$$`, `$#` and `$N` reports before replacing it.

[upstream]: https://github.com/gnea/grbl/releases/tag/v1.1h.20190825
