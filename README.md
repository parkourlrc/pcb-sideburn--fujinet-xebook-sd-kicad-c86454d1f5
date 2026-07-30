# FN32ROV XEBook SD Board

A small daughter board carrying a full-size, push-push SD card socket for the
[FN32ROV-XEBook-KiCad](../FN32ROV-XEBook-KiCad) main board, which mounts the FujiNet
FN32ROV WiFi/SIO adapter permanently inside an XEBook laptop build.

The main board already has an onboard microSD socket (SD1, Hirose DM3D-SF), soldered
directly to the board. This daughter board relocates card access to a side-mounted slot
elsewhere in the XEBook case — full-size SD, push-push (insert to lock, push again to
eject), MacBook Pro-style — wired in parallel to the same SPI bus over a JST pigtail (see
the main board's `CLAUDE.md`, "External SD card board interface (J_SD1)"). Only one card
should be inserted at a time; both sockets share one SPI bus.

## What's on it

- **SD1** — Hirose `DM1AA-SF-PEJ(82)` (JLCPCB/LCSC `C506790`). Full-size SD, push-push,
  right-angle side-entry SMT, shielded, built-in card-detect switch. Same Hirose "DM"
  connector family as the onboard microSD. Wired for **SPI mode only** — `CLK`, `CMD`
  (MOSI), `DAT0` (MISO), `CD/DAT3` (CS), matching how the main board's onboard SD1 also
  leaves `DAT1`/`DAT2` unconnected (not the 4-bit SD bus). `WP` (write-protect) is also
  unconnected — the 7-pin JST pigtail has no line for it.
- **J1** — 7-pin JST PH, horizontal/right-angle
  (`Connector_JST:JST_PH_S7B-PH-K_1x07_P2.00mm_Horizontal`), through-hole. Same footprint
  as `J_SD1` on the main board, for a low-profile, straight pin-for-pin pigtail (not
  crossed): 1=3V3, 2=GND, 3=SPI_CLK, 4=SPI_MOSI, 5=SPI_MISO, 6=SPI_CS, 7=SD_CD
  (card-detect, active low).
- **C1** — 100nF ceramic bypass cap at SD1's VDD. Not present on the main board's onboard
  SD1 (which sits right next to the regulator), but added here since this board sits at
  the end of a cable run.

Pull-up resistors for the SPI lines and the card-detect line are **not** on this board —
they live on the main board (R17/R18/R19/R23). This board is wired straight through, pin
for pin, same pattern as the LED board's current-limiting resistors living on the main
board rather than the daughter board.

## Mechanical

- Board outline: 38mm x 49mm — sized around SD1's footprint, which is the size floor here
  (a full-size SD push-push socket is inherently about 32mm x 32mm; the board can't get
  much smaller than that plus edge margin).
- SD1 sits at the **front** of the board (large-Y end), centered in X, with its courtyard
  edge flush with the board's front edge — the connector's plastic card-slot guide
  overhangs about 5.5mm past the board edge into open space, which is intentional: that
  overhang is meant to poke through the case wall's opening so the card slot lines up
  with the exterior.
- J1 sits at the **back** of the board (small-Y end), rotated 180 degrees from its
  default orientation so its cable exits toward the back edge, off-board, running back to
  the main board.
- Two M2 clearance holes (`MountingHole_2.2mm_M2`) flank J1 at the back, 6mm in from the
  back edge, well clear of J1's footprint — for screwing the board down once it's slid
  into place.
- Side margins: about 3mm of clear board on each side of SD1's footprint (the tightest
  point), opening up to about 10.5mm on each side of J1 near the back — meant to leave
  room for a slot/channel guide in the case to grip the board's edges as it slides in from
  the side, then get secured with the M2 screws at the back. The 3mm figure at the SD1 end
  is the hard floor for how thin a channel rail can be there; if the case's channel design
  needs more clearance than that, the board will need to grow in width.
- Board thickness: 1.6mm (JLCPCB/industry standard, matches the main board).

## Status

Schematic hand-authored, ERC clean (`kicad-cli sch erc`, 0 violations). PCB routed by hand
in the KiCad GUI; DRC and schematic-parity clean (`kicad-cli pcb drc --schematic-parity`,
0 violations, 0 unrouted items, only the expected "extra footprint" warnings for the two
mounting holes, which have no schematic counterpart). Board outline finalized at
38mm x 47mm. Fab outputs generated in `Fab/` (Gerbers, PTH/NPTH drill + maps, gbrjob,
BOM, CPL, and both JLCPCB-formatted and JLCPCB-assembly-formatted BOM/CPL variants, plus
a zipped `-Fab-1.0.zip` bundle for direct board ordering). J1 is excluded from the
assembly-variant BOM/CPL since it's through-hole and hand-soldered, same as the LED
board's connector. Not yet ordered — case mechanical fit (wall thickness, card-slot
cutout) is still being worked out against the XEBook case CAD model.

## Tooling

Built with KiCad 9. `kicad-cli sch erc` / `kicad-cli pcb drc --schematic-parity` are used
to verify the design as it's built.

## License

[CERN Open Hardware Licence Version 2 - Strongly Reciprocal](LICENSE)
(CERN-OHL-S-2.0), matching the main board.
