WHEELWRITER INTERFACE REV C - ROUTED TWO-LAYER BOARD
2026-12-15

Open Wheelwriter-Interface.kicad_pro. Keep the complete project folder together.
The files use KiCad8 formats and include local symbol/footprint libraries.

Routing is complete. ERC=0 errors/0 warnings. Full PCB DRC=0 violations,
0 unconnected items and0 schematic-parity issues. See reports/DRC.json,
reports/ERC.rpt and VALIDATION.txt for the checks and software version.

Final configuration:
- Two copper layers,90x116mm,1.6mm FR4; use1oz copper.
- Top view: J1/JP1 RIGHT, J2/JP2 LEFT; both face the bottom short edge.
- J3 and J4 are omitted, as authorized. There is no stacking pass-through.
- J1/J2 contact assignments are unchanged: physical c=typewriter pin23-c.
- All resistors/capacitors are1206; U2-U5 are wide SOIC,1.27mm pin pitch.
- Socketed Waveshare; J7 accepts the optional underside-wire harness.
- Default interrupt needs the GPIO26 wire to J7-1 with no J6 shunt; pins5/6 are hardwired.
  Typewriter power sense additionally needs GPIO35 wired to J7-10.
- DNP: U6,C9,C10,D2,R29. Fit R3-R6 and R10 as0ohms. Other J6 positions stay open.

Ordering files (ZIPs beside this project folder):
- Wheelwriter-Interface-RevC-PCB-upload.zip: ONLY the seven board/drill files.
  Upload this ZIP for PCB fabrication. Select TWO layers,1.6mm FR4,1oz copper.
- Wheelwriter-Interface-RevC-stencil.zip: top paste + board outline only.
  It has167 openings for the default populated SMD parts; DNP parts omitted.
- Wheelwriter-Interface-RevC.zip: the complete editable project and reports.
  Do not upload this full project ZIP as the PCB manufacturing archive.

Previews include the routed PCB, schematic and full-size mechanical template.
Print the mechanical template at100% and check its50mm calibration bar.
Before ordering, check the real same-side cable orientation against
Connector-contact-map.csv. The table is by TYPEWRITER pin number; the
square copper pad identifies physical Molex contact1, not typewriter pin1.

BOM.csv includes MPNs and DNP status. Reuse the Waveshare and male headers
already owned where suitable. The two module sockets are separate BOM rows.
DESIGN-NOTES.txt records assumptions, routing changes and bring-up checks.
