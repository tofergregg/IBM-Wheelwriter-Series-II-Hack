REV D PICK-AND-PLACE / CPL

Upload ../CPL.csv as the placement file for the current Rev D Gerbers.
44 default-fitted surface-mount parts, all on Top:
C1-C8; D1; Q1-Q3; R1-R28; U2-U5.

DNP U6,C9,C10,D2,R29 are omitted. Through-hole connectors, module/socket,
headers, test points and fabricated board features are omitted.

CPL columns: Designator, Mid X, Mid Y, Layer, Rotation.
Coordinates are millimetres and use the same absolute coordinate frame
as the existing PCB Gerbers. Negative Y values are intentional: the native
KiCad Cartesian export flips board-editor Y, just as the Gerber export does.
No board-relative offset, mirroring or independent origin shift was applied.

Angles retain the KiCad footprint orientation, normalized to0..360 degrees.
JLCPCB's library models may use different zero-angle conventions; confirm
pin1/polarity and rotations in its assembly preview after component matching.
No supplier-library-specific rotation compensation has been applied.

KiCad-positions.csv is the native placement export with values and packages.
Use the separate BOM for part selection; CPL does not specify inventory codes.

Format reference:
https://jlcpcb.com/help/article/how-to-generate-the-bom-and-centroid-file-from-kicad

JLCPCB ASSEMBLY BOM
Upload ../JLCPCB-BOM.csv together with ../CPL.csv.
11 grouped part rows /44 placements, exactly matching every CPL reference.
Exact manufacturer part numbers retained from the approved Rev D BOM.
JLCPCB Part # is intentionally blank: no unverified LCSC/JLC inventory codes
or stock claims have been supplied. Match by manufacturer part number in
JLCPCB's upload flow and verify package, specification and availability.
CRCW1206100RFKEAHP on R13/R16 is the specified high-power resistor; retain
its rating if considering an alternate. R10 remains fitted0ohms.
Through-hole parts, module, test features and DNP options are excluded.
BOM format: https://jlcpcb.com/help/article/bill-of-materials-for-pcb-assembly
