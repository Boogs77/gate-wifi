# WiFi gate controller

ESP-12E board that opens/closes a gate through a CAME ZA3 control unit, reads the gate status and
measures the temperature. Built in spring 2021, redrawn in December 2026. It runs ESPHome and is
integrated in Home Assistant.

![3D view of the rev. 02 board](v2/images/3d_front.png)

## Contents

| Folder | Content |
|---|---|
| [`v2/`](v2/README.md) | **rev. 02 (2026)**: schematic, board, Gerber, BOM, 3D model, firmware |
| [`2021/`](2021/README.md) | original design as it was: Eagle files, drawings, photos, earlier versions |

## What the board does

| Function | Parts | ESP pin |
|---|---|---|
| Gate command (750 ms pulse) | relay K1 (G5LE) with transistor driver | GPIO12 |
| Gate status input | relay K2 (G2R), coil fed by the gate unit | GPIO14 |
| Temperature | DS18B20 | GPIO13 |
| Supply | 24 VAC, bridge rectifier, LM7805, LD1117V33 | |

## Status (December 2026)

- The 2021 board is installed and working.
- Rev. 02 is a redrawn design that has **not been manufactured or tested** yet.
  Read the [warnings](v2/README.md#before-ordering) before ordering it.

## Notes

- The CAME ZA3 manual is kept out of the repository (copyright of the manufacturer).
- GPS data has been removed from the photos and local paths from the drawings. Check any file
  added later: the repository is public.

## License

Copyright (c) 2021-2026 Boogs77

| What | License |
|---|---|
| Hardware: schematics, boards, Gerber, BOM, 3D model, drawings, photos (and the documentation) | [CERN-OHL-P-2.0](LICENSE) |
| Firmware configuration and `dark.js` in `v2/esphome/` | [MIT](v2/esphome/LICENSE) |
