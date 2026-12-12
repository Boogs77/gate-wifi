# WiFi gate controller

ESP-12E board that drives and monitors a CAME ZA3 gate control unit (spring 2021, schematic
updated in December 2021).

## Original design

- Power: 24 VAC from the gate unit, LM7805 and LD1117 (3.3 V) regulators.
- Gate command: relay K1 (G5LE) driven through a BC817 transistor, GPIO12.
- Gate status input: relay K2, GPIO14.
- Temperature sensor: DS18B20, GPIO13.
- PCB: home-etched, designed in Eagle.

## Files

| Folder | Content |
|---|---|
| `eagle/` | latest Eagle schematic and board |
| `pdf/` | schematic and copper layer (normal and mirrored) |
| `immagini/` | renders and photos of the etched board (22 April 2021) |

## Plan (decided 12 December 2026)

Redo the project instead of reusing the old board, keeping all the original material.

1. Publish what was done in 2021 as it is.
2. Redraw the schematic in Fusion 360, possibly keeping the same component positions.
3. Make the 3D model (board and real parts, measured first).
4. Build the new project and publish it on GitHub.

Status: 2021 material collected in this private repository; nothing redrawn yet.

## Notes

- The CAME ZA3 manual is kept out of the repository (copyright of the manufacturer).
- GPS data has been removed from the photos and the old local path from the drawings; check any
  file added later before making the repository public.
- No photo of the assembled board and no firmware source have been found yet.
