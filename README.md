# Wheelwriter Series II Hack

[![Watch the video](https://img.youtube.com/vi/RtRyDacl7ms/hqdefault.jpg)](https://youtu.be/RtRyDacl7ms)

This project provides a replacement for the IBM printer option card in IBM/Lexmark Wheelwriter
Series II typewriters. An RP2350 board sits on the typewriter's internal 8088
option bus, serves its own option ROM to the typewriter, and lets a computer
drive the typewriter over USB: print text and images with exact
microspacing, and capture what is typed on the keyboard.

I have tested the card on a Wheelwriter 30 Series II and a Wheelwriter 1500, and it should work with other Series II and Series 1000 models.

```
hardware/rev-c/     KiCad project, BOM and fabrication files for the Rev C board
hardware/rev-d/     Rev D: the Rev C circuit with the connectors in the right place (not yet built)
firmware/           RP2350 firmware, the 8088 option module, and host tools
software/mac/       Wheelwriter Writer, a small WYSIWYG editor for macOS
software/windows/   (to do)
software/linux/     (to do)
docs/               reverse-engineering notes and the Rev B bring-up report
```

## What it can do

- **Print** text in any printwheel, with bold (double strike), underline,
  bidirectional printing, and exact horizontal (1/120 inch) and vertical
  (about 1/192 inch) positioning.
- **Print images**, one period per pixel (`firmware/tools/wwraster.py`, or
  inline in Wheelwriter Writer).
- **Capture keystrokes**: in full duplex the typewriter types as usual and
  every key is also reported over USB; in half duplex the typewriter stays
  silent and the computer gets the keys.
- **Run any typewriter firmware service** from the computer (remote calls of
  the typewriter's own INT 6Bh print engine and INT 4Ah keyboard services).
- **Dump the typewriter's memory** (1 MB address space) for reverse engineering.

## How it works

The typewriter's boot code scans the option bus window at `0x80000` for an
option-ROM module. The board answers those bus reads from RAM, so the 8088
boots our module (`firmware/module8088/rpc.asm`). The module hooks two
interrupts: one the board raises to request a remote call (it runs the
requested software interrupt with the registers the board supplies and
writes the results back into the window), and the keyboard service, so every
key the typewriter reads is reported. The RP2350 does all the bus timing in
PIO state machines and DMA. See `firmware/README.md` and `docs/`.

## Getting started

1. Build a Rev C board (`hardware/rev-c/README.md`). Note its open issue: the
   cable connectors are about 1 cm out of position. If you end up with the 7in (178mm) cables from the BOM, they will work fine, though you will want to tape them down so the print head does not hit them on the way past.
   Rev D (`hardware/rev-d/README.md`) fixes the connector positions for short
   cables, but has not been built yet.
2. Build and flash the firmware (`firmware/README.md`).
3. Plug the board into the typewriter's option connectors with same-side
   (Type A) 22-way 1.25 mm flat cables, switch on, and print:
   `python3 firmware/tools/wwprint.py --bidi letter.txt`, or use Wheelwriter
   Writer on a Mac (`software/mac/WheelwriterWriter/README.md`).

## Not included

- **IBM's printer option ROM** and the typewriter ROMs are copyrighted and are
  not in this repository. They are not needed: the board serves its own module.
  (The firmware can serve the IBM card's ROM, if you have your own copy, to
  emulate the original card.)
- **Printwheel fonts.** Wheelwriter Writer shows each wheel in a stand-in
  screen font; you can replace any of them with a font of your own (see its
  README).

## License

MIT (see `LICENSE`), covering the firmware, software, hardware design files
and documentation in this repository. It does not cover the IBM, Lexmark or
vendor material mentioned above, none of which is included.

## Status

This works, but it still a relatively new project. I welcome issues and pull requests, but can't guarantee I will look at them quickly.

