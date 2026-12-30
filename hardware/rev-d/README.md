# Wheelwriter Interface, Rev D board

KiCad 8 project for the interface board: a socketed Waveshare RP2350B-Plus-W
module on a two-layer 97 x 136 mm carrier that replaces the IBM printer option
card.

Rev D is the working Rev C circuit with the cable connectors moved to where
the typewriter's cables actually are. The circuit is unchanged (same parts,
footprints and nets); every other part keeps its place relative to the
mounting hole.

> **Not yet built.** Rev D's layout has been checked (ERC/DRC, an independent
> netlist and copper check against Rev C, and the manufacturing files), but no
> board has been made yet. Before ordering, print
> `references/Approved-RevD-Connector-Fit-Template.pdf` at 100% and check it in
> your typewriter: the connector positions, the bend of the short cables, and
> the board's extra 16.6 mm below the original card's bottom edge.

## What changed from Rev C

- Board 97 x 136 mm (Rev C: 90 x 116), keeping the antenna and USB cutouts.
- J1 and J2 moved down and closer together: matching pins 37.75 mm apart
  (Rev C: 45 mm), cable openings flush with the bottom edge.
- Designed for **short (about 50 mm) same-side cables** instead of 178 mm.
- Connector routing and ground pours redone for the new positions.
- See `CHANGES.txt` for the details.

## Designed for hand assembly

- **All resistors and capacitors are 1206**, and the logic ICs are wide SOIC
  (1.27 mm pitch): large enough to solder and inspect with an ordinary iron.
- 65 parts in all. Allow an afternoon, or have the board maker fit the 44
  surface-mount parts (below).

## Files

| File | What it is |
|---|---|
| `Wheelwriter-Interface.kicad_pro` | open this in KiCad 8 (keep the folder together: it uses the local libraries here) |
| `BOM.csv`, `Mouser-BOM.csv` | bill of materials (the Mouser list is for ordering) |
| `JLCPCB-BOM.csv`, `CPL.csv` | JLCPCB assembly of the 44 surface-mount parts: parts list and placement file (see `assembly/README.txt`) |
| `Through-Hole-BOM.csv` | everything JLCPCB does not fit: connectors, headers, module sockets, the module, cables |
| `fabrication/pcb/` | Gerbers and drill file: zip these seven files for the PCB maker |
| `fabrication/stencil/` | top paste layer, for an optional SMD stencil |
| `previews/` | schematic and board PDFs |
| `GPIO-and-connector-map.csv` | every pin and GPIO assignment |
| `Connector-contact-map.csv`, `Connector-placement-map.csv` | J1/J2 contact-to-typewriter-pin table and positions |
| `J6-jumper-map.csv` | the spare-line jumper block |
| `DESIGN-NOTES.txt`, `README.txt`, `VALIDATION.txt`, `reports/` | the designer's notes and ERC/DRC results |
| `references/` | the design brief, change requests and the approved 1:1 connector-fit template (vendor datasheets not included; see `sources.csv`) |

Order the PCB as **two layers, 1.6 mm FR4, 1 oz copper**.

For JLCPCB assembly, upload `JLCPCB-BOM.csv` and `CPL.csv` with the Gerbers.
The JLCPCB part-number column is blank: pick parts by manufacturer part
number in their upload flow, and check rotations and pin 1 (D1's stripe,
U2-U5, Q1-Q3) in their placement preview.

## Assembly notes

- **Do not fit** U6, C9, C10, D2, R29 (optional footprints).
- **Fit R3, R4, R5, R6 and R10 as 0 Ω.**
- **D1 (SS14):** the stripe (cathode) goes toward the module's VSYS: on the left
  as seen with the mounting hole at the top left and the connectors at the bottom.
- **Q2, Q3 and R11-R16 are optional** spare open-drain drivers for experiments.
- **The interrupt needs one wire:** solder a short wire from the module's
  underside GPIO26 pad (Waveshare pad P5) to **J7-1** (a female 0.1 inch
  contact on J7 lets the module unplug). The interrupt line JP1-8 is hardwired
  to its driver Q1; no jumper is needed. Optionally wire GPIO35 (pad P8) to
  J7-10 for typewriter power sense.
- **Cables:** two 22-way, 1.25 mm pitch flat cables with contacts on the **same
  side** at both ends (Type A), about 50 mm long. Board contact *c* carries
  typewriter pin 23 − *c*; "TW1" on the silkscreen marks typewriter pin 1.
  J1 (JP1) is on the right, J2 (JP2) on the left.
- Before the first power-on, check that typewriter JP2-2 and JP2-6 (+5 V) reach
  J2 contacts 21 and 17, and that nothing on J1 connects to +5 V.

## What is on the board

The same as Rev C (see `../rev-c/README.md`): U2 (SN74LVC4245A) level shifter
for AD0-7, U3-U5 (SN74LVC245A) inputs, Q1 interrupt driver, J5 logic-analyzer
header, J6 spare-line jumper block, J7 for the module's underside pads, bus
pull-downs and test points. Power comes only from typewriter JP2-2/6 through
D1; USB powers the module on its own.
