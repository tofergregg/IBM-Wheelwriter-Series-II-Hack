# Wheelwriter Interface firmware

Firmware for the interface board's RP2350B (Waveshare RP2350B-Plus-W), the
8088 option module it serves to the typewriter, and the host-side tools.

```
firmware/
  rp2350/                RP2350 firmware (Pico SDK, C)
    CMakeLists.txt
    boards/              board header for the Waveshare RP2350B-Plus-W
    src/
      main.c             USB serial command interface, heartbeat, watchdog
      ww_bus.pio         PIO state machines for the 8088 bus
      ww_bus.c/.h        tables, DMA, write capture, resynchronization
      ww_rpc.c/.h        remote calls, printing, keystroke reports, USB keyboard mode
      ww_usbkbd.c/.h     USB keyboard (HID) transport
      ww_usb_descriptors.c, tusb_config.h   USB composite device: console + keyboard
      ww_lpt.c/.h        interrupt line and IBM-card port emulation (0x330/0x331)
      ww_dump.c/.h       receiver for the memory-dump module
      ww_module.c/.h     option-module helpers
      ww_pins.h          GPIO map (the same on Rev B and Rev C)
    tools/
      bin2c.py           embeds the module image at build time
      bus_sim.py         cycle-level simulation of the bus state machines
  module8088/            code that runs on the typewriter's 8088
    rpc.asm / rpc.bin    the normal module: remote calls and keyboard hook
    dump.asm / dump.bin  memory-dump module
    wwmod.py             pads a module and sets the boot ROM's checksum
  tools/                 host tools (Python 3, pyserial)
    wwterm.py            terminal that survives board reboots
    wwprint.py           print a text file
    wwraster.py          print an image, one period per pixel
    wwdump.py            receive a memory dump
    test/                emulator tests for both 8088 modules
```

## Current state

**Working** on a Wheelwriter 30 Series II and a Wheelwriter 1500, with Rev B
(bodged) and Rev C boards:

- Serving the option module at boot; the typewriter boots normally with the
  board fitted.
- Remote calls into the typewriter's firmware from USB (`call`), which is how
  everything below works.
- Printing: text in EBCDIC through the print engine (INT 6Bh), exact carrier
  and paper moves, bidirectional lines, line spacing, image rasters.
- Keystroke capture through a hook on the keyboard service (INT 4Ah), in full
  or half duplex.
- USB keyboard mode: Code+3 or Code+2 on the typewriter makes it type into
  the computer as a USB keyboard (see below). New, not yet tested on hardware.
- Memory dumps (dump module), the IBM card emulation (with your own copy of
  its ROM), and diagnostics: heartbeat, bus statistics, `trace`.

**Known issues**

- **USB drops for a few seconds when the typewriter is switched on or off**,
  while the board keeps running. The typewriter's ground jumps relative to the
  computer at power transitions. A USB isolator (ADuM3160/4160 class, full
  speed) between the computer and the board fixes it; so does a second ground
  connection between them. The board reboots itself when the bus stops, and
  the host tools reconnect.
- The state machines that answer bus reads can be put out of step by noise on
  a floating bus (typewriter off, board on USB). The firmware restarts them
  whenever the bus starts and whenever it detects they have slipped; Rev C's
  pull-downs keep the lines quiet in the first place.
- With the IBM card's ROM (emulation mode), each print job starts by moving the
  carrier to the middle and printing the first line right to left. The rpc
  module does not have this quirk.
- The Wheelwriter 15 is untested (the test machine does not boot even without
  the board); `trace` is there to diagnose it.

## Building

Needs the Pico SDK (tested with 2.3.1), CMake and the Arm GNU toolchain; the
Raspberry Pi Pico VS Code extension installs all three. From `firmware/rp2350`:

```
cmake -S . -B build-rpc -DWW_ROM_IMAGE=rpc -DWW_IRQ_PIN=26
cmake --build build-rpc -j
```

Hold BOOT while plugging in USB (or while pressing RESET), then copy
`build-rpc/wheelwriter_interface.uf2` to the drive that appears.

No button needed once the board is running this firmware: opening its
serial port at 1200 baud reboots it into the bootloader, and the drive
appears. Close `wwterm` (or anything else using the port) first:

```
stty -f /dev/cu.usbmodem* 1200        # macOS
stty -F /dev/ttyACM0 1200             # Linux
```

`picotool load -f -x wheelwriter_interface.uf2` does the same in one step
(reboot, flash, run). The BOOT button is only needed for a board with no
firmware, or one that has crashed so badly USB no longer answers.

Build options:

| Option | Meaning |
|---|---|
| `-DWW_ROM_IMAGE=rpc` | serve `module8088/rpc.bin`: the normal build |
| `-DWW_ROM_IMAGE=` (empty, the default) | serve the dump module |
| `-DWW_ROM_IMAGE=/path/to/rom.bin` | serve any image, such as your own copy of the IBM card's ROM |
| `-DWW_ROM_IMAGE=none` | serve nothing (the window reads FFh) |
| `-DWW_IRQ_PIN=26` | GPIO for the interrupt driver (26 on Rev C and the Rev B bodge; -1 = none) |
| `-DWW_LISTEN_ONLY=ON` | never drive the bus; only watch it |

The 8088 modules are prebuilt. To rebuild one (needs `nasm`):

```
cd module8088
nasm -f bin -o rpc.raw rpc.asm && python3 wwmod.py rpc.raw rpc.bin
python3 ../tools/test/test_rpc.py rpc.bin       # emulator test (pip install unicorn)
```

## Using it

The board appears as a USB serial port (`/dev/cu.usbmodem*` on a Mac). Use
`tools/wwterm.py` rather than `screen`: the board reboots whenever the
typewriter is switched off, and `wwterm` reconnects by itself. Only one
program may have the port open at a time.

```
pip install pyserial pillow
python3 tools/wwterm.py -q                 # type commands; -q hides heartbeats
python3 tools/wwprint.py --bidi letter.txt
python3 tools/wwraster.py picture.png --native --preview p.png   # then without --preview
```

### Commands

| Command | What it does |
|---|---|
| `print TEXT` | print text (no line end) |
| `println TEXT` | print text, then return and line feed |
| `nl` | return and line feed |
| `lf [N]` | show or set the line feed in vertical units (32 = single spacing, 48 = 1½, 64 = double) |
| `bidi on\|off` | alternate print direction line by line |
| `pitch N` | character width in 1/120 inch for bidirectional lines (10 = 12 pitch, 12 = 10 pitch) |
| `rtladj N` | shift right-to-left lines by N units |
| `ms N` | move the carrier N units (1/120 inch; negative = left) |
| `call INT AX [BX CX DX SI DI ES DS]` | run a software interrupt on the typewriter (hex); the reply is a `#C` line |
| `halfduplex on\|off` | swallow keys (still reported) so the typewriter does not act on them |
| `usbkbd [off\|full\|half]` | USB keyboard mode (as Code+3 / Code+2); alone, reports the mode |
| `usbkbd code cmd\|ctrl` | in keyboard mode, Code+key sends Command+key (default) or Control+key |
| `trace` | sample bus addresses and list the busiest (for a machine stuck in a loop) |
| `resync` | restart the bus state machines |
| `status`, `lpt`, `irq on\|off`, `init`, `type TEXT`, `send HEX…` | IBM-card emulation and interrupt diagnostics |
| `regions SSSS:PPPP,…` | dump module: choose the regions to dump |

Output lines from the board:

| Prefix | Meaning |
|---|---|
| `#OK`, `#ERR` | command results |
| `#C n AX=… BX=…` | the registers returned by remote call n |
| `#K char a`, `#K key return`, `#K code+h fn=88` | a key read by the typewriter |
| `#H …`, `#X …` | heartbeat and diagnostics, every 2 s |
| `#P …` | bus started or stopped |
| `#M usbkbd full\|half\|off`, `#M usbkbd next: …` | USB keyboard mode changed; one-shot modifiers waiting for the next key |
| `#T …` | `trace` results |
| `log mem …`, `log out …` | writes the typewriter made to the window or ports 0x330/0x331 |

### USB keyboard mode

The board is a composite USB device: the serial console plus a "Wheelwriter
Keyboard" (a standard boot keyboard, no driver needed). With the rpc module,
the typewriter can type into the computer:

| On the typewriter | Mode |
|---|---|
| Code+3 | full duplex: the typewriter prints and the computer gets the keys |
| Code+2 | half duplex: only the computer gets the keys |
| the same combination again | back to normal |

Code+3 and Code+2 also switch directly between the two, and turning the mode
off restores the `halfduplex` setting. The rpc module always swallows these
two combinations (a hotkey table the board writes at `8000:7E71`), so the
typewriter never acts on them itself. `#K` lines are still printed.

Code+1 is left to the typewriter: it turns its own Spell Check on and off.
Spell Check beeps at misspelled words in full duplex, because the typewriter
sees the keys; turn it off with Code+1 before Code+3, or use half duplex.
(In keyboard mode Code+1 goes to the computer as Command+1.)

Keys map to a US layout. Characters go through as typed (Shift applied by
the typewriter); Return = Enter, Tab = Tab, Correct and Backspace =
Backspace, arrows = arrows.

The typewriter lacks nine ASCII characters and has nine of its own, so its
own stand in for them, paired on one key the way they are on a Mac keyboard:

| Typewriter key (plain / Shift) | Types |
|---|---|
| ½ / ¼ | `{` / `}` |
| ² / ³ | `<` / `>` |
| § / ¶ | `\` / `\|` |
| ± / ° | `` ` `` / `~` |
| ¢ (Shift+6) | `^` |

In keyboard mode the Code key belongs to the computer (the rpc module
swallows every Code combination, so the typewriter runs none of its own Code
functions):

| On the typewriter | Sends |
|---|---|
| Code+letter or other key | Command+key (Shift too if held). `usbkbd code ctrl` makes it Control+key (Linux, Windows, terminals); `usbkbd code cmd` switches back |
| Code+7, Code+8, Code+9 | Control, Option, Command for the next key; they stack, and pressing one again cancels it |
| Code+0, then 1-9, 0, -, = | F1-F12 |
| Code+Correct | Escape |
| Code+Backspace | forward Delete |
| Code+Left, Right, Up, Down | Home, End, Page Up, Page Down |

Each latch change is reported as `#M usbkbd next: option command` (or
`(none)`). A Mac's fn key is handled inside the keyboard, so instead of fn
the board sends the keys fn would produce.

- macOS may open Keyboard Setup Assistant the first time; choose ANSI or
  close it.
- Don't turn on Wheelwriter Writer's "Typewriter keys" capture while using
  this mode with that app, or each key arrives twice.
- Bluetooth is a possible next step: the RP2350B-Plus-W's CYW43439 radio
  (GPIO36-39) is clear of the bus pins, and the keyboard transport
  (`src/ww_usbkbd.c`) is separate from the key mapping (`src/ww_rpc.c`).

## Units and character codes

- Carrier: 1/120 inch per unit (a 12-pitch wheel advances 10 per character).
- Paper: about 1/192 inch per unit; single spacing is 32.
- The print engine takes EBCDIC (code page 500); the firmware and tools
  convert from ASCII.
- `docs/INT6B-map.md` describes the typewriter services used here.

## How the bus engine works

The 8088 runs whatever it reads from the 32 KB window at `0x80000`. The RP2350
only has to put the right byte on AD0-7 in time, which PIO and DMA do without
the ARM cores:

| State machine | Where | Job |
|---|---|---|
| `ww_lookup` | PIO2 SM0 | At every ALE fall, turns A0-A14 into a pointer into the ROM table (memory cycles) or the port table (I/O cycles) and pushes it to DMA. |
| DMA "addr" channel | | Copies each pointer into the "data" channel's READ_ADDR trigger. |
| DMA "data" channel | | Copies the 16-bit table entry into `ww_drive`'s TX FIFO. |
| `ww_drive` | PIO0 SM0 | Decodes the cycle (A15-A19, IO/M, the entry's "ours" bit), waits a fixed time, checks /WR, and on a read of ours drives AD0-7. |
| `ww_xcvr` | PIO1 SM0 | Owns the 74LVC4245's DIR pin (GPIO40) and turns it around on request from `ww_drive`. |
| `ww_write` | PIO2 SM1 | Captures writes to the window and to I/O ports below 0x8000 into a DMA ring buffer. |

Measured on a Wheelwriter 30: 800 ns bus cycles with no wait states. The board
drives AD0-7 from about 250 ns to 500 ns after ALE falls; the 8088 samples at
about 450 ns. The timing constants are at the top of `ww_bus.pio`.
`rp2350/tools/bus_sim.py` checks the state machines cycle by cycle:
`python3 tools/bus_sim.py build-rpc/ww_bus.pio.h --cycles 20000`.

## Dumping memory

Build with the dump module (`-DWW_ROM_IMAGE=`), then:

```
python3 tools/wwdump.py              # all 1 MB except our window
```

Start the tool, then switch the typewriter on. The image is written to
`dump/memory.bin` (load it in Ghidra as x86 real mode, 16-bit, at 0000:0000).
