# Wheelwriter Writer

A small TextEdit-style editor for the Wheelwriter: what you see is what the
typewriter prints. It talks to the RP2350 interface board over USB.

## Build and run (on the Mac)

    cd software/mac/WheelwriterWriter
    swift run                 # quick test run from the terminal
    ./make_app.sh             # or build WheelwriterWriter.app to double-click

Needs the Xcode command-line tools (`xcode-select --install`) and macOS 12 or
later. The board must run the rpc firmware (`-DWW_ROM_IMAGE=rpc
-DWW_IRQ_PIN=26`), the typewriter must have booted with it, and no other
program (screen, wwterm, wwprint) may have the board's port open.

### Screen fonts (replaceable)

The real printwheel faces are rarely installed on a Mac, so each wheel is
shown on screen in a stand-in font. Any of them can be replaced: put an
`.otf` or `.ttf` file in a folder named `Fonts` next to `Package.swift` (the
app loads it from there under `swift run`, and `make_app.sh` copies it into
the app), then add the font's PostScript name to the front of that wheel's
list in `fontCandidates` in `Sources/WheelwriterWriter/Wheels.swift`.

Monospaced typewriter fonts work best, but any font will do: the app forces
every screen font to the wheel's exact character width, so lines still wrap
as they will print. Only the screen changes; the printout always comes from
the wheel on the typewriter.

## Using it

- **Printwheel** (toolbar or Format menu): Prestige Elite 12P, Courier 12 12P,
  Courier 10, Courier 10 DP PC, OCR-A (10 pitch), Script 12P. Applies to the
  selection or to what you type next. The screen
  fonts are stand-ins (Script uses a handwriting font such as Noteworthy) and
  can be replaced (see above). Every screen font is forced to the wheel's
  exact character width, so lines wrap exactly as they will print.
- **Bold** (Cmd-B): printed as a second strike 1/120 inch to the right.
- **Underline** (Cmd-U): an underscore struck under each character, spaces included.
- **Insert Image** (Shift-Cmd-I): each pixel prints as one period, 1/40 inch
  apart, black where the pixel is darker than 50% grey; transparency is paper.
  The text area is 6.5 inches, 260 image pixels.
- **Page Width** (Format menu): the width of the typing area, 1 to 13 inches
  (default 6.5, which fits 8.5-inch paper with 1-inch margins). Text rewraps
  to match; each document saves its own width, and new documents use the
  width you set last.
- **Save/Open**: `.wwdoc` files (JSON, images kept as their original files);
  plain text opens in the current style.
- **Typewriter keys** (toolbar: Off / Full / Half): type on the Wheelwriter
  into the document at the cursor, in the current wheel and style.
  - Full: the typewriter types as usual and the text also lands in the document.
  - Half: the typewriter stays silent (the board's half-duplex mode); keys go
    only to the document.
  - Space, Tab and Return insert themselves; Correct and Backspace delete the
    previous character; the arrow keys move the cursor; Code combinations are
    ignored. The Mac keyboard keeps working too.
  - Reconnects by itself when the board reboots (the typewriter switched off);
    pauses while the app prints; turning it Off or quitting puts the typewriter
    back to full duplex.
- **Print on Wheelwriter** (Cmd-P): confirm which wheel is on the typewriter and
  the lines per sheet, put the paper in with the first line at the printing
  point, and print.
  - On each sheet, everything for one wheel is printed first; then the paper
    rolls back and the app asks you to change wheels, so each wheel is fitted at
    most once per sheet.
  - Image dots print with whichever wheel is on first.
  - After the set number of lines, it asks for the next sheet.

## Icon

`AppIcon.png` (1024 x 1024) is the app icon: `make_app.sh` turns it into
`AppIcon.icns` inside the app, and `swift run` shows it in the Dock.

## Geometry

- Text area: 6.5 inches wide by default (78 characters at 12 pitch; see Page Width); lines 1/6 inch apart.
- Carrier units are 1/120 inch; paper-feed units about 1/192 inch (32 per line).
- Printing starts with the carrier at position 0 (its left margin at power-on).
- 12-pitch wheels advance 10 units per character, 10-pitch wheels (Courier 10,
  Courier 10 DP PC, OCR-A) 12 units. To add a wheel, add a case to `Wheel` in
  `Wheels.swift` with its pitch and screen fonts.

## Files

- `Planner.swift`: strikes to typewriter calls (wheel grouping, paper moves,
  escapements). Foundation only.
- `Board.swift`: serial link to the board and the print runner.
- `TypewriterLayout.swift`: reads the editor's layout into strikes.
- `Wheels.swift`, `DotImage.swift`, `EditorController.swift`, `main.swift`: the app.
