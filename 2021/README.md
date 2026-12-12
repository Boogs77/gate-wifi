# Original design (2021)

The board as designed in Eagle in spring 2021 (schematic updated in December 2021), about
78 x 72 mm, home-etched, with SMD parts on the copper side. Files are unchanged.

| Folder | Content |
|---|---|
| `eagle/` | latest schematic and board |
| `pdf/` | schematic and copper layer (normal and mirrored) |
| `immagini/` | renders and photos of the etched board (22 April 2021) |
| `history/` | earlier and test versions: `eagle/`, `pdf/`, `images/` |

## Known errors in the drawings

Found while redrawing the board in 2026 and fixed in [rev. 02](../v2/README.md):

- C1 (main electrolytic capacitor) is drawn with reversed polarity, `+` on GND.
- The ESP-12E `CH_PD`/`EN` pin is not connected; it needs a pull-up to 3.3 V.

The installed board works, so these were presumably corrected by hand during assembly; the
drawings do not record it.

There is no photo of the assembled board.

Licensed under [CERN-OHL-P-2.0](../LICENSE).

These files were first published in [esp-wifi-gate](https://github.com/Boogs77/esp-wifi-gate) (2023), now archived.
