# WiFi gate controller, rev. 02 (2026)

The 2021 circuit redrawn to current standards: same schematic, components placed roughly where
they were, through-hole parts only, all on the top side.

| Top | Side |
|---|---|
| ![Top view](images/3d_top.png) | ![Side view](images/3d_side.png) |

![Schematic](images/schematic.png)

![Copper layout](images/board_copper.png)

## Files

| Path | Content |
|---|---|
| `eagle/` | schematic and board (Eagle 9.6 format, open in Fusion 360 Electronics) |
| `gerber/` | Gerber layers and drill file, also zipped for the PCB manufacturer |
| `docs/BOM.csv` | bill of materials (all through-hole, no pick-and-place file) |
| `3d/gate_wifi_v2.step` | 3D model of the assembled board |
| `images/` | views exported from Fusion 360 |
| [`esphome/`](esphome/README.md) | firmware configuration |

## Board data

- 88 x 76 mm (the 2021 board is about 78 x 72 mm), 2 layers, ground plane on the bottom.
- 4 mounting holes, 2.8 mm, at 81 x 69 mm centres.
- Track width: 0.4 mm signals, 0.6 mm 3.3 V, 0.8 mm ground, 1.5 mm relay contacts.
- Copper-free area under the ESP-12E antenna.

| Terminal | Label | Use |
|---|---|---|
| X1 | POWER 24VAC | supply from the gate unit (terminals 10-11) |
| X2 | GATE NC COM NO | relay contacts, command to the gate unit (terminals 02-03) |
| X3 | GATE STATUS | status signal, drives relay K2 |

## Changes from 2021

- **Fixed:** C1 polarity.
- **Fixed:** added R8 (10k) from `CH_PD` to 3.3 V.
- SMD parts replaced with through-hole: transistor BC817 to BC337, regulator SOT-223 to TO-220
  (LD1117V33), diode to DO-41 (1N4007), 0805 resistors and capacitors to axial/radial parts.
- Larger board, mounting holes, terminal labels and part references on the silkscreen.

## Before ordering

- **Not manufactured or tested.** Checks done: no opens or shorts in the Gerber files against
  the schematic, 0.25 mm minimum clearance, Fusion 360 design rule check without errors.
- **LM7805 is close to its limits.** 24 VAC rectified gives about 32-34 V (maximum input 35 V)
  and the regulator dissipates a few watts (estimate, not measured). Fit a heatsink, or use a
  switching regulator module with enough input margin instead (for example Recom
  R-78HB5.0-0.5, up to 72 V); check its pinout and size against the board.
- **No programming header** (TX/RX are not connected): flash the ESP-12E before soldering it,
  then update over WiFi.
- **Check the K2 coil voltage** against the status signal of your gate unit before buying it.
- The 3D component bodies use nominal datasheet sizes, not measured parts.

## License

Hardware: [CERN-OHL-P-2.0](../LICENSE). Firmware in `esphome/`: [MIT](esphome/LICENSE).
