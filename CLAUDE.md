# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## What this repository is

A small KiCad 9 daughter board carrying a full-size push-push SD card socket for the
[FN32ROV-XEBook-KiCad](../FN32ROV-XEBook-KiCad) main board. The main board already has an
onboard microSD socket (SD1, Hirose DM3D-SF); this board relocates card access to a
side-mounted, user-accessible slot (MacBook-style side-entry push-push) elsewhere in the
XEBook case, wired in parallel to the same SPI bus via a JST pigtail. See `README.md` for
the full description.

Status: **shipped** — rev 1.0 fabricated at **JLCPCB** (not PCBWay; the main board went to
PCBWay under order `T-1D22W845207A`, this one and the LED board were ordered separately at
JLCPCB) and already shipped as of 2026-08-01. Schematic hand-authored and ERC clean
(`kicad-cli sch erc`, 0 violations); PCB routed by hand in the KiCad GUI, 0 unrouted items.
Board outline 38mm x 47mm.

**Rev 1.0 is past the point of any file revision.** The 1.1 package below is for a *future*
order only — do not attempt to send it to JLCPCB against the shipped order. The boards in
transit get the manual GND bridge described further down instead.

The shipped boards **work as-is**; the bridge is an EMI improvement, not a repair. Verified
2026-08-02 against the as-built state: **0 unconnected items**, all **9 GND pads** joined by
**31 track/via segments**. GND was fully routed in copper precisely *because* the pour
carried no net, so nothing depended on it. Same conclusion as the main board.

`Fab/` was restructured 2026-08-01: the as-sent package now lives frozen in
`Fab/as-built-1.0-JLCPCB/`, with the new revision alongside it in
`Fab/Gerbers-FN32ROV-XEBook-SD-1.1/` + `FN32ROV-XEBook-SD-KiCad-Fab-1.1.zip`. BOM/CPL copied
verbatim, not regenerated — footprint positions have never moved, so they stay valid.

**1.1 vs 1.0 (regenerated 2026-08-02, after the B.SilkS logo import):**

| Layer | Result |
|---|---|
| F.Cu / B.Cu | **differ** — grounded pour, island removal, +53 vias, 10 vias relocated |
| PTH drill | **differ** — 13 → 66 hits (+53) |
| B.Silkscreen | **differs** — `SD Card Breakout / ©2026 Sideburn Studios` converted from `gr_text` to 64 `gr_poly` outlines |
| F.Silkscreen, F/B Mask, F/B Paste, NPTH, Edge.Cuts | byte-identical |

⚠️ The earlier claim that "silkscreen is byte-identical" was true only before the logo
import. Re-verify with the strip-timestamps-and-`cmp` method rather than trusting this
table after any edit — `%TF.CreationDate`, the `; DRILL file` header and the `.gbrjob`
`CreationDate` change on every export and will otherwise mask what really moved.

⚠️ When re-exporting this board, do **not** pass `--subtract-soldermask` — the SD board's
1.0 gerbers were exported without it (`%LPC`=0 in F_Silkscreen), unlike the main board,
which requires it. See the main board's `CLAUDE.md`, "Export settings", for the full recipe
and the verification method.

Two things found by the post-order audit and since changed in source (so the files no
longer match the as-ordered `Fab/` package — that package is the as-built record and must
not be regenerated):

- The copper pour was on **no net** — a floating 1400mm² F.Cu / 1605mm² B.Cu plane, not
  ground. Now assigned to `/GND` and refilled. The ordered boards get a manual rework
  instead: the GND via at **(15.90, 9.59)**, between MH1 and J1 near the back edge, sits
  0.80mm from the pour edge on **both** layers — bridge it there. See the main board's
  `CLAUDE.md`, "Design review", for the full context.

  **Completed in source 2026-08-01** — this board is now **DRC-clean (0 violations, 0
  unconnected)**. 53 stitching vias added on a 4mm grid (GND vias **1 → 59**; 4mm is ample
  here since this board carries only SPI, no radio), `island_removal_mode` set to "Always",
  and `min_resolved_spokes` lowered 2 → 1 in `.kicad_pro` to clear the single
  `starved_thermal` on `J1` pad 2 (it read `actual 1` — connected, just one spoke). Pour is
  1490mm² F.Cu / 1610mm² B.Cu. Nothing moved: all 5 footprint positions identical, 70 → 70
  track segments, outline 38.150 × 47.150mm unchanged. See the main board's `CLAUDE.md` for
  the via-placement method and the in-place-DRC caveat.
- The DAT1/DAT2 pull-up discrepancy described under "Interface contract" below.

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

SD1 pins 8/9 (DAT1/DAT2) and WP are **not connected** (SPI mode only, not the 4-bit SD
bus). The 7-pin JST budget has no line for WP either.

⚠️ **Correction (2026-07-31 audit):** this used to claim the main board's onboard SD1 also
leaves DAT1/DAT2 unconnected. It does not — the original FN32ROV-1.7.1 and our main board
both pull them up: `SD1.8 (DAT1) → R27 → 3V3` and `SD1.1 (DAT2) → R28 → 3V3`. Those
resistors connect **only to the onboard socket**; J_SD1 is 7-pin and carries no DAT1/DAT2
line, so a card in *this* board runs with DAT1/DAT2 floating, unlike the original design.

Usually tolerated in SPI mode, and the boards are already fabricated, so don't
pre-emptively rework. If cards enumerate unreliably or draw odd current, add two 10kΩ from
SD1 pins 8 and 9 to 3V3 — the contact row is 2.5mm pitch, workable by hand. Add them in
copper on the next spin.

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

## Fab package 1.2 (2026-10-15)

`Fab/Gerbers-FN32ROV-XEBook-SD-1.2/` + `FN32ROV-XEBook-SD-KiCad-Fab-1.2.zip`. Adds the J1
pin-1 silkscreen marker. Generated with `kicad-cli` 9.0.7. DRC clean.

**The B.SilkS logo also moved** in the same edit — 5.03mm left and 3.22mm down (pure
translation of all 64 `gr_poly`, no scale or rotation). Reviewed and kept. It now sits 1.13mm
from the bottom board edge, down from 4.35mm, which is still inside the outline but noticeably
tighter; worth a look if the logo ever needs repositioning.

Copper, paste, mask, drill and outline unchanged. BOM and CPL carried over byte-identical.
