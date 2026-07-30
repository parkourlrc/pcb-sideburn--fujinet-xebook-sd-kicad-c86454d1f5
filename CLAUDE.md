# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## What this repository is

A small KiCad 9 daughter board carrying a full-size push-push SD card socket for the
[FN32ROV-XEBook-KiCad](../FN32ROV-XEBook-KiCad) main board. The main board already has an
onboard microSD socket (SD1, Hirose DM3D-SF); this board relocates card access to a
side-mounted, user-accessible slot (MacBook-style side-entry push-push) elsewhere in the
XEBook case, wired in parallel to the same SPI bus via a JST pigtail. See `README.md` for
the full description.

Status: schematic hand-authored and ERC clean (`kicad-cli sch erc`, 0 violations). PCB
routed by hand in the KiCad GUI, DRC/schematic-parity clean (0 violations, 0 unrouted
items). Board outline finalized at 38mm x 47mm. Fab package generated in `Fab/`
(Gerbers/drill/BOM/CPL, JLCPCB-formatted variants, zipped bundle) via `kicad-cli`. Not yet
ordered — case mechanical fit is still being worked out separately.

## Interface contract with the main board

This board's J1 mates via a 7-pin JST PH pigtail to J_SD1 on FN32ROV-XEBook-KiCad,
pin-for-pin (straight-through cable, not crossed). Both connectors use the same
**horizontal (right-angle) JST PH footprint** (`Connector_JST:JST_PH_S7B-PH-K_1x07_P2.00mm_Horizontal`)
for a low-profile cable exit — matches J_SD1 and the board's own mounting against the case
wall.

| Pin | Net | Role on this board |
|---|---|---|
| 1 | 3V3 | SD1 VDD (pin 4), C1 bypass cap |
| 2 | GND | SD1 VSS (pins 3 & 6), CP (card-detect common), SH (shield tabs), C1 bypass cap |
| 3 | SPI_CLK | SD1 CLK (pin 5) |
| 4 | SPI_MOSI | SD1 CMD (pin 2) |
| 5 | SPI_MISO | SD1 DAT0 (pin 7) |
| 6 | SPI_CS | SD1 CD/DAT3 (pin 1) |
| 7 | SD_CD | SD1 SW (other card-detect switch terminal) |

Pull-up resistors for the SPI lines and the card-detect line live on the **main** board
(R17/R18/R19/R23), not here — same pattern as the LED board's current-limiting resistors.
This board is wired straight through, pin-for-pin, no pull-ups.

SD1 pins 8/9 (DAT1/DAT2) and WP are **not connected** — matching how the onboard SD1 on
the main board also leaves DAT1/DAT2 unconnected (SPI mode only, not the 4-bit SD bus).
The 7-pin JST budget has no line for WP either.

J1 is wired in parallel to the onboard microSD socket on the main board, not through a
mux/switch — only one card should be inserted at a time (inserting cards in both sockets
simultaneously would short the SPI bus between two cards). See the main board's
`CLAUDE.md`, "External SD card board interface (J_SD1)", for the authoritative contract —
if it changes there, it must change here too.

## Connector

**SD1**: Hirose `DM1AA-SF-PEJ(82)`, JLCPCB/LCSC part `C506790`. Full-size SD, push-push,
right-angle side-entry SMT (card inserts parallel to the board edge, MacBook-style),
shielded, built-in card-detect switch. Same Hirose "DM" connector family as the onboard
microSD (`DM3D-SF`). Uses KiCad's stock footprint
(`Connector_Card:SD_Hirose_DM1AA_SF_PEJ82`), but there was no matching stock **symbol** —
the stock `Connector:SD_Card_Receptacle` symbol uses numeric pin numbers 10-13 for
detect/write-protect/shield, which don't textually match this footprint's pad names (`CP`,
`SW`, `WP`, `SH`). A custom symbol was hand-authored instead: `libraries/HiroseCard.kicad_sym`,
symbol `Hirose_DM1AA_SF_PEJ82`, with pin numbers set to exactly match the footprint's pad
names (`1`-`9`, `CP`, `SW`, `WP`, `SH`) so `pcb drc --schematic-parity` matches cleanly.
The `CP`/`SW` card-detect pair is exposed raw (not pre-wired), same pattern as the onboard
`SD1`'s `Micro_SD_Card_Det2` symbol (`DET_A`/`DET_B`) — `CP` ties to GND, `SW` carries the
card-detect signal out to J1 pin 7.

## Working conventions

Same as the main board and LED board:

- The user does manual placement/routing/symbol cleanup themselves in the KiCad GUI;
  prioritize correctness over polish when editing files directly.
- KiCad ref/value labels for R/C (and other 2-pin parts) go beside the body, not
  above/below. Net-label stub length should scale with the label's name length (this
  schematic uses 2.54mm stubs for short names like `GND`/`3V3`, up to 6.35mm for
  `SPI_MOSI`/`SPI_MISO`).
- Verification is two-tier and both are required before calling the board correct:
  1. `kicad-cli sch erc` on the schematic.
  2. `kicad-cli pcb drc --schematic-parity` — PCB vs. schematic (references, footprints,
     net connectivity must match).
- This board has no "original design" netlist to diff against (unlike the main board,
  which is a rebuild of an existing FujiNet design) — its ground truth is the interface
  contract table above, which comes from the main board's J_SD1 documentation.
- The schematic (`.kicad_sch`) was hand-authored as an s-expression file, generated via a
  small Python script (not committed) that emitted wire/label/no_connect/symbol blocks
  from a UUID pool — not hand-typed line by line, to avoid transcription errors across
  ~1400 lines. Prefer the same approach (script-generate, then verify with `sch erc`) for
  further bulk schematic edits.
- All symbol placements are on the 1.27mm schematic grid (component `at` coordinates are
  multiples of 2.54mm here). Off-grid placement doesn't break correctness but trips the
  `endpoint_off_grid` ERC warning on every pin/wire — keep placements grid-aligned to avoid
  a wall of spurious warnings obscuring real ones.
- A `.kicad_sch`'s cached `lib_symbols` entries must use the fully-qualified name (e.g.
  `"Connector_Generic:Conn_01x07"`, `"HiroseCard:Hirose_DM1AA_SF_PEJ82"`), not the bare
  name from the raw library file — but the nested sub-unit symbols inside (e.g.
  `"Conn_01x07_1_1"`) stay bare. A mismatch on the top-level name doesn't error —
  `kicad-cli sch erc` segfaults instead, with no useful message (see the LED board's
  `CLAUDE.md` for how this was first diagnosed).
- For a symbol placed at rotation 0 (no mirror), pin Y is negated relative to the
  placement point: local pin `(at x y 0)` maps to global `(symbol_x + x, symbol_y - y)`.
  Verified empirically here by cross-checking computed pin coordinates against the LED
  board's known-good wire endpoints before trusting the formula for this board's from-
  scratch layout.
- PCB for a new board is built via KiCad's bundled `pcbnew` Python scripting
  (`/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/3.9/bin/python3.9`,
  which has a working `pcbnew` module, unlike the system `python3`) rather than
  hand-written, per the main/LED board pattern.
