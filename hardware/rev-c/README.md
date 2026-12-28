# Wheelwriter Interface, Rev C board

KiCad 8 project for the interface board: a socketed Waveshare RP2350B-Plus-W
module on a two-layer 90 x 116 mm carrier that replaces the IBM printer option
card.

> **Known issue: the cable connectors do not line up.** On the built Rev C
> boards, J1 and J2 (the two Molex 22-way connectors) are about 1 cm away from
> where they need to be to meet the typewriter's cables directly. The board
> works electrically (tested on a Wheelwriter 30 Series II; Rev B also ran a
> Wheelwriter 1500), but you need cable slack to reach it. A corrected layout is planned;
> check the mechanical template (`previews/RevC-Mechanical-Review.pdf`, printed
> at 100%) against your typewriter before ordering.

## Designed for hand assembly

- **All resistors and capacitors are 1206**, and the logic ICs are wide SOIC
  (1.27 mm pitch): large enough to solder and inspect with an ordinary iron.
  (Rev B used 0603 parts and TSSOP ICs; three of its faults were open TSSOP
  joints.) A later revision may move to 0805 for machine assembly.
- 65 parts in all. Allow an afternoon.

## Files

| File | What it is |
|---|---|
| `Wheelwriter-Interface.kicad_pro` | open this in KiCad 8 (keep the folder together: it uses the local libraries here) |
| `BOM.csv`, `Mouser-BOM.csv` | bill of materials (the Mouser list is for ordering) |
| `fabrication/pcb/` | Gerbers and drill file: zip these seven files for the PCB maker |
| `fabrication/stencil/` | top paste layer, for an optional SMD stencil |
| `previews/` | schematic and board PDFs, and the 1:1 mechanical template |
| `GPIO-and-connector-map.csv` | every pin and GPIO assignment |
| `Connector-contact-map.csv` | J1/J2 contact-to-typewriter-pin table |
| `J6-jumper-map.csv` | the spare-line jumper block |
| `DESIGN-NOTES.txt`, `README.txt`, `VALIDATION.txt`, `reports/` | the designer's notes and ERC/DRC results |
| `references/` | the design brief and change requests (vendor datasheets not included; see `sources.csv`) |

Order the PCB as **two layers, 1.6 mm FR4, 1 oz copper**.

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
  side** at both ends (Type A), like the IBM card's. Board contact *c* carries
  typewriter pin 23 − *c*. J1 (JP1) is on the right, J2 (JP2) on the left.
- Before the first power-on, check that typewriter JP2-2 and JP2-6 (+5 V) reach
  J2 contacts 21 and 17, and that nothing on J1 connects to +5 V.

## What is on the board

- U2 (SN74LVC4245A): bidirectional level shifter for AD0-7; U3, U4
  (SN74LVC245A): address and strobes in; U5: the spare lines in.
- Q1: open-drain driver for the typewriter's interrupt line 5 (JP1-8).
- J5: 2x17 logic-analyzer header (GPIO0-22, DIR, OE_N, BUSCLK, 8 grounds).
- J6: 2x10 jumper block for the ten spare/unknown typewriter lines, which are
  deliberately left unconnected by default.
- J7: header for wires from the module's underside GPIO pads.
- 100 kΩ pull-downs on ALE, IO/M, /WR and BUSCLK (they float while the
  typewriter is off), and test points on the transceiver controls and strobes.
- Power comes only from typewriter JP2-2/6 through D1; USB powers the module
  on its own.

## History

Rev A was a breakout board, Rev B the first carrier (see
`docs/RevB-Bring-Up-Report.txt`). Rev C fixed Rev B's power-pin fault, moved
to hand-solderable packages, added the interrupt driver, test access and the
spare-line block, and moved the connectors to the short edge. It worked first
time.
