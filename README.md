# WiFi gate controller

A gate opened from a phone. This ESP-12E board sits next to the gate's control unit (a
CAME ZA3): it presses the "open/close" command with a relay, reads whether the gate is open and
measures the temperature. It runs ESPHome and is part of Home Assistant.

Built in spring 2021, redrawn in December 2026 (rev. 02).

![The rev. 02 board](v2/images/3d_front.png)

*The rev. 02 board (3D model).*

## How it works

```mermaid
flowchart LR
    HA[Home Assistant] <-- WiFi --> ESP[ESP-12E]
    ESP -- GPIO12 --> T[transistor] --> K1[relay K1] -- command --> GATE[CAME ZA3<br/>control unit]
    GATE -- status signal --> K2[relay K2] -- GPIO14 --> ESP
    TEMP[DS18B20] -- GPIO13 --> ESP
    GATE -- 24 VAC --> PSU[rectifier, 5 V and 3.3 V regulators] --> ESP
```

- **Command.** The board closes a relay contact for 750 ms, as a push button would. The gate unit
  decides what to do: open, stop or close.
- **Status.** The gate unit powers the coil of a second relay, so the board reads the state
  without sharing any signal with it.
- **Power.** Taken from the gate unit (24 VAC).
- **Network.** ESPHome firmware: encrypted Home Assistant API, password-protected OTA updates, a password-protected web page on the board,
  updates over WiFi.

## The board

![Rev. 02, numbered](images/board_numbered.jpg)

| # | Part | What it does |
|---|---|---|
| 1 | X1 terminal | 24 VAC from the gate unit (terminals 10-11) |
| 2 | bridge rectifier and capacitor | turn alternating current into DC |
| 3 | LM7805 and LD1117V33 regulators | make 5 V and 3.3 V |
| 4 | relay K1 (G5LE) | gives the command to the gate |
| 5 | transistor and diode | let the ESP drive the relay |
| 6 | X2 terminal | relay contacts to the gate unit (terminals 02-03) |
| 7 | relay K2 (G2R) | reads the gate status |
| 8 | X3 terminal | status signal from the gate unit |
| 9 | DS18B20 | temperature sensor |
| 10 | ESP-12E | WiFi module running the gate |

## The 2021 board

Designed in Eagle and etched at home, with SMD parts on the copper side. It is the one installed
on the gate. There is no photo of the assembled board.

![The etched board, April 2021](images/etched_2021.jpg)

Original files, drawings and earlier versions are in [`2021/`](2021/README.md).

## Rev. 02 (December 2026)

The same circuit, redrawn with through-hole parts, mounting holes and labelled terminals. It fixes
two errors found in the 2021 drawings.

| Schematic | Copper |
|---|---|
| ![Schematic](v2/images/schematic.png) | ![Copper layout](v2/images/board_copper.png) |

Gerber files, BOM, 3D model and the warnings to read before ordering are in [`v2/`](v2/README.md).

## Firmware

[`v2/esphome/`](v2/esphome/README.md): the ESPHome configuration running on the gate, without
passwords. It works with the 2021 board and with rev. 02 (same pins).

## What is in this repository

| Folder | Content |
|---|---|
| [`v2/`](v2/README.md) | rev. 02: schematic, board, Gerber, BOM, 3D model, firmware |
| [`2021/`](2021/README.md) | original design as it was: Eagle files, drawings, photos, earlier versions |
| `images/` | pictures used in this page |

## Status

The 2021 board is installed and working. **Rev. 02 has not been manufactured or tested.**

## Related

More devices of the same kind: [esphome-projects](https://github.com/Boogs77/esphome-projects).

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
