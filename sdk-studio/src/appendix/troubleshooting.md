# Appendix F: Troubleshooting

Problems you are likely to meet, what causes them, and what to do. A
message in `code` style is what the SDK prints; the code after `error` or
`warning` is the diagnostic's code.

## Installing

**`clementina doctor` warns that a tool is missing.** Open a new terminal
so it picks up the `PATH` that `clementina install` set, or run
`clementina install` again.

**The emulator has no sound on Linux.** Install the ALSA library
(`libasound2` on Debian, Ubuntu and Raspberry Pi OS).

**`clementina run` can't find the emulator.** Put `clementina-automation`
on the `PATH`, set `CLEMENTINA_EMULATOR` to its path, or pass `--emulator`.

## Validating and building

**`project.program`.** The project has neither a BASIC program
(`program.entry`) nor `build.assembly`. It needs at least one.

**`project.build.basic`.** `program.entry` and `build.basic` go together:
add the one that's missing.

**`project.build.assets.assembly`.** `build.assets` needs
`build.assembly`, because the Clementina library is assembly code. A BASIC-only
program gets its palettes and tilesets from `build.video`, and the rest
through BASIC's own statements.

**`build.layout.overlap`.** Two parts of the project, or a part and one of
the machine's own areas, share memory. `build/memory-layout.json` shows
where each one is. It is only a warning: if you meant it, such as a
program that overwrites BASIC, ignore it.

**`assembler.image.placement: Segment CODE starts at $1800, but binary
offset $0 requires $1900`.** `build.assembly.loadAddress` and the linker
configuration disagree about where the program starts. Make them the same.

**`assembler.entry-symbol: Symbol … is absent from ld65 debug data`.** The
entry symbol isn't exported. Add `.export game_start` (or your symbol's
name) to the source that defines it.

**ca65: `Range error (… not in [-128..127])`** on a branch after a library
macro. The macros assemble to many bytes, and a branch reaches only 127.
Jump instead: `bcc :+` then `jmp fail` ([The Clementina
library](../building/runtime.md#walker) has an `Ok` macro for it).

**`build.assets.slot.size`.** An asset is bigger than its slot. Make the
slot bigger, or give the asset its own. Only a background may be bigger than
its slot (`build.assets.slot.partial`, a warning), and then only partial
loads can use it.

**`build.assets.song.bank`.** A song's default slot is in a CPU bank. The
sequencer reads only MIA RAM: `Relocate` the song into MIA RAM before
`PlaySong`, or give it a MIA slot.

**`load.mia.reserved`.** A `build.video` load lands on `$13000-$13BFF`, where
MIA keeps the SD card's own state. Something else in the plan has gone wrong;
check the tileset banks.

**VS Code says `ca65 was not found`, and assembly errors don't show as you
type.** The extension looks for the ca65 that `clementina install`
installed, then for one on the `PATH`. Run `clementina install cc65`, or
set **Clementina › Assembly: Ca65 Path** to your ca65. Hover, completion and
go to definition work without it.

**VS Code shows `Cannot open include file 'assets.inc'`.** The asset build
writes `assets.inc` into the output directory. Run `clementina build` once,
and the error goes away.

## Running

**The video client's window stays black.**

- Is the interactive emulator running? `clementina run`, the debugger and
  the workflow scripts use the headless one, which has no picture.
- Do the client's `--server` and the emulator's `--video-udp` agree? Both
  default to `127.0.0.1:6502`.
- On another computer, the emulator must listen on `0.0.0.0`, not
  `127.0.0.1`.

**Keys do nothing.** Click the video client's window. If it is in control
mode, Ctrl+M or F1 goes back to normal mode.

**`?FILE NOT FOUND` (or a load fails) in the emulator on Linux.** File names
on the emulated card are case-sensitive. Type them as they are on disk:
`RUN "BOOT.BAS"`, not `RUN "boot.bas"`.

**`THIS NEEDS NEWER MIA FIRMWARE.` when the game starts.** The game has
songs or sounds made for MIA's audio layout 3, and the board's (or the
emulator's) firmware is older. Flash the current MIA firmware, or update the
emulator. `PlaySong` and `PlaySound` fail with `cl_error` 7 for the same
reason.

**The game's assets fail to load (`cl_error` 3).** The library loads from
the current folder. Start the game from its own folder (`--sd build/sd` in the
emulator), and copy the contents of `build/sd`, not the folder, to the card.

**An assembly program crashes when it ends.** A program at `$1800` has
overwritten BASIC, so it can't return to it with `RTS` or
`KERN_WARMSTART`. End in a loop, and reset to get BASIC back.

**Variables have random values at the start.** `BRUN` doesn't clear `BSS`.
Clear it first ([Programming in assembly with the
SDK](../building/assembly.md#a-program-that-owns-the-machine)).

**The program misbehaves after a few runs, or the cursor freezes.** The game
uses zero page from `$E0`, which is the system's. Keep it below `$E0`.

**Nothing is drawn, or the wrong tiles are.**

- `cl_error` 1: drawing an asset that isn't loaded. Load it first.
- The layer is off: `SetLayers` bit 0 for the background, 1 for the overlay,
  2 for sprites.
- The layer reads another CHR bank: `SetChrBanks`.
- The colors are wrong: the palette config isn't loaded into `palettes`, or
  `UsePalettes` wasn't called.

**Sprites don't appear.** Check the sprite layer is on (`SetLayers`), the
sprites' CHR bank (`SetChrBanks`), and that the animation was started.

**A frame is skipped and `cl_error` is 5.** A shape the animation uses isn't
loaded. `LoadAnimationShapes` loads them.

**BASIC's text is garbage after a game ran.** The game loaded tiles into
CHR banks 0 or 1, where the console font lives. Reset to get it back.

**No sound in the emulator on Linux.** Install the ALSA runtime library
(`libasound2` on Debian, Ubuntu and Raspberry Pi OS), then restart it.

**Timing differs between computers, or from Studio's preview.** The game
counts loops or cycles. Time it with MIA's clock (`KERN_RDTIM`), and tick
animations and sounds 60 times a second.

## Debugging

**A breakpoint is grey with a message.** Its line made no code (a comment,
a label alone, a constant, `.res`). Move it to a line with an instruction.

**Clicking the margin of a `.s` file sets no breakpoint.** Turn on VS Code's
`debug.allowBreakpointsEverywhere` setting.

**A BASIC breakpoint never stops, and VS Code warned about the ROM.** The
emulator runs another ROM than the one the debugger is made for. Update
whichever is older: `clementina install emulator --force`, or a newer SDK
([Debugging](../running/debugging.md#in-basic)).

**The program waits for a key and the session can't give one.** The headless
emulator has no window. Give the launch configuration a fixed `port` and
send the key to the endpoint ([Debugging without a
screen](../running/debugging.md#debugging-without-a-screen)).

**Step Over goes into a subroutine.** Only `JSR` counts as a call. A
subroutine reached by `JMP`, or an interrupt, is stepped into.
