WHEELWRITER INTERFACE REV D

Open Wheelwriter-Interface.kicad_pro with the complete folder together.
Local symbol/footprint libraries are included in KiCad8 file formats.

This is the working Rev C circuit with the approved Rev D connector fit:
-97x136mm bounding envelope; TWO copper layers,1.6mm FR4,1oz copper.
-J1 RIGHT / J2 LEFT in top view; cable openings face the bottom short edge.
-J1 contact1(61.50,131.80), J2 contact1(23.75,131.80)mm; rotations0.
-Corresponding-pin spacing37.75mm; all44 per-contact assignments retained.
-H1 is4mm diameter, center(7.80,4.00)mm from Rev D upper-left.
-Antenna and USB access cutouts are retained within the larger envelope.
-The approved board extends16.60mm below the original card's bottom.
-Use50mm same-side TypeA cables. Rev C's old178mm purchase list is omitted.
-R10 fitted0ohms; IRQ5_N hardwired to Q1 through R10. No J6 IRQ shunt.
-R13/R16 remain100ohms; J6 pins5/6 are IRQ probe/jumper points.
-Underside GPIO26 -> J7-1 is needed for IRQ; GPIO35 -> J7-10 for power sense.
-DNP:U6,C9,C10,D2,R29. R3-R6 and R10 fitted0ohms. All R/C1206.
-U2-U5 are wide SOIC. J3/J4 remain omitted.

Manufacturing ZIPs beside this folder:
-Wheelwriter-Interface-RevD-PCB-upload.zip: only six Gerbers + plated drill.
-Wheelwriter-Interface-RevD-stencil.zip: top paste + board outline.
-Wheelwriter-Interface-RevD.zip: complete editable project; not a PCB upload.

See VALIDATION.txt and reports for ERC/DRC and export verification.
BOM.csv contains board components and DNP status; reuse owned parts.
J6-jumper-map.csv and Connector-contact-map.csv give the final mappings.
The references folder includes the approved full-scale mechanical template.

CPL.csv:44 fitted SMT placements for assembly, matching the current Gerbers.
See assembly/README.txt for origin, rotation and exclusion details.
JLCPCB-BOM.csv:11 part rows /44 SMT placements, matching CPL.csv exactly.
