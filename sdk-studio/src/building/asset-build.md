# The asset build

An asset build puts levels, sprites, music and other assets on the SD card.
It also gives the program a descriptor for each file: its size, default
place in memory and any parts the program can load separately.

This chapter covers `build.assets` and its output. [The Clementina
library](runtime.md) covers the routines that load and use those files.

## An example

The examples in this chapter and the next come from *Walker*, a small game:
a level, a player that walks, background music and a jump sound. The
whole project is in the SDK, in
[`examples/walker`](https://github.com/fran150/clementina-sdk/tree/main/examples/walker)
([Worked examples](../examples/examples.md#assets-music-and-sound-from-assembly)).
Its manifest lists the assets as usual, and adds:

```yaml
build:
  outputDirectory: build
  assembly:
    sources:
      - src/main.s
    linkerConfig: link.cfg
    outputName: walker
    loadAddress: $1800
    entrySymbol: game_start
  assets:
    slots:
      - {name: level,   mia: $14000, size: $1000}
      - {name: actors,  mia: $15000, size: $0400}
      - {name: effects, mia: $15400, size: $0400}
      - {name: music,   mia: $15800, size: $0800}
    include:
      - {kind: paletteConfig, id: palette-config:main, slot: palettes}
      - {kind: tileset, id: tileset:player, slot: chr2}
      - {kind: background, id: background:level1, slot: level}
      - {kind: sprites, id: tileset:player, slot: actors}
      - {kind: song, id: e4f5a6b7-c8d9-4e0f-9a1b-2c3d4e5f6a7b, slot: music}
      - {kind: sound, id: c2a9f1e0-1b2c-4d3e-8f40-516273849abc, slot: effects}
```

`slots` names places in memory; `include` says which assets go on the card
and where each one loads by default.

## Slots

A *slot* is a named range of memory: a place an asset can load to.

**Built-in slots** are the places in MIA RAM the hardware reads directly.
Every build has them:

| Slot | MIA RAM | Holds |
| --- | --- | --- |
| `palettes` | `$00100`, 256 bytes | palette RAM: a palette config |
| `chr0` … `chr7` | `$00200` up, 6,144 bytes each | the eight CHR banks: a tileset each |
| `overlay` | `$10080`, 2,000 bytes | the overlay's tiles and attributes |

Loading a palette config into `palettes` puts the colors on screen at once;
loading a tileset into `chr2` makes it CHR bank 2. Remember that BASIC's
font is in `chr0` and `chr1`: a game that prints with the kernel keeps them.

**Your slots** are ranges you name, either in MIA RAM or in CPU banks:

```yaml
slots:
  - {name: maps,   mia: $14000, size: $8000}           # MIA RAM
  - {name: actors, bank: 1, address: $8000, size: $4000} # CPU bank 1
  - {name: world,  bank: 2, address: $8000, size: $10000} # banks 2 to 5
```

- A MIA slot lies in `$14000-$3FFFF`, the 176 KiB of MIA RAM that belongs to
  programs ([Free MIA RAM](../../../mapping/src/mia/free-ram.md)). Below
  `$14000` is the firmware's.
- A bank slot names a bank from 1 to 31 and an address in `$8000-$BFFF`. It
  may run on through the following banks, up to bank 31; the library
  switches banks as it reads.
- Names start with a letter and hold letters, digits and `_`, are unique
  ignoring case, and can't be a built-in slot's name. Each becomes a
  `SLOT_NAME` constant.
- You can define up to 64 slots. The build warns if two overlap; loading
  both at once would overwrite data.

### Several assets in one slot

Assets that name the same slot are **alternatives**. For example, two level
maps can both use `maps` if the game loads one at a time. Make the slot large
enough for the biggest map; the program loads whichever level it needs.

### Where to put what

| Memory | Good for |
| --- | --- |
| MIA RAM | Assets used every frame, especially backgrounds and songs. The sequencer reads songs only from MIA RAM. |
| CPU banks | Large or less frequently used data, such as a world map. Copies from a bank pass through the CPU. |
| The SD card | Assets loaded between levels or streamed before they are needed. |

Drawing a background from MIA RAM takes about 4,400 CPU cycles regardless
of map size. A copy from a CPU bank costs about 26 cycles per byte. Card
loads into MIA RAM run while the CPU is free; card loads into CPU banks pass
every byte through the CPU.

## Included assets

Each `include` entry puts one asset on the card:

| Field | Meaning |
| --- | --- |
| `kind` | `paletteConfig`, `tileset`, `background`, `overlay`, `sprites`, `song`, `sound` or `data`. |
| `id` | The asset's id. For `sprites`, the id of a **tileset**: see below. |
| `slot` | Its default slot. |
| `file` | Optional: the file's name on the card. |

**Sprites** are packed per tileset. A `sprites` entry names a tileset, and
its file holds every shape that uses that tileset, followed by every
animation made of those shapes. Each shape and animation gets a number in
the file. The game can load the whole file or single shapes and animations
from it.

Palettes and instruments are never included on their own: a palette reaches
the card inside a palette config, an instrument inside the songs that use
it.

A **data** asset's file is its bytes as they are; `Load` puts them in the
slot, and the game reads them there.

**File names** come from the asset's name, as 8.3 names: `Level1` becomes
`LEVEL1.BG`. The extensions are `.PAL`, `.CHR`, `.BG`, `.OVL`, `.SPR`,
`.SNG`, `.SFX` and `.BIN`. When two names would clash, the build numbers them
(`LEVEL01.BG`). `file` overrides the name; MIA's file system takes long
names too. Names must be unique ignoring case.

One more field of `build.assets`:

| Field | Default | Meaning |
| --- | --- | --- |
| `folder` | `ASSETS` | The folder on the card the files go in. |

## What the build checks

These problems stop the build:

- A slot that overlaps reserved memory or lies outside programs' memory.
- An asset bigger than its slot, except a background (below).
- An unknown slot or asset, or an asset included twice.
- Two files with the same name.
- A song whose voices don't fit the library's 16-bit offsets.

These produce warnings:

- **Two slots overlap.** The program must avoid loading conflicting assets
  at the same time.
- **A background bigger than its slot.** Only part of it fits, and only the
  partial loads (`LoadRows`, `LoadColumns`, `LoadRect`) can use the slot. A
  scrolling level is often exactly that.
- **A song in a bank slot.** The sequencer reads only MIA RAM, so the game
  must copy the song into MIA RAM (`Relocate`) before playing it.
- **An asset in a built-in slot of another kind**, such as a background in
  `chr3`.

## What the build makes

The card folder `build/sd` contains the program and its assets:

| File | Contents |
| --- | --- |
| `BOOT.BAS` | Tokenized BASIC that starts the game. |
| `WALKER.PRG` | The game. |
| `ASSETS/` | One file per included asset. |

The asset files have no headers. They are the bytes the hardware or the
library uses, so a file that matches a hardware layout loads straight into
it:

| Asset | File contents | Size |
| --- | --- | --- |
| Palette config | 16 banks × 8 colors, RGB565, little-endian | 256 bytes |
| Tileset | The CHR bank exactly as MIA stores it | 6,144 bytes |
| Overlay | 1,000 tile numbers, then 1,000 attribute bytes | 2,000 bytes |
| Background | Width × height tile numbers row by row, then the same number of attribute bytes | 2 × width × height |
| Sprites | The tileset's shapes, then its animations | varies |
| Song | Each voice's sequencer track, back to back | varies |
| Sound | Each frame's register writes | varies |

Keeping tiles and attributes in two halves lets each half copy into its own
table with the same shape. A band of rows of a map is then one run of bytes
per half.

In `build/`, for the game's code:

| File | Contents |
| --- | --- |
| `assets.inc` | Constants for the assets. It includes `clementina-lib.inc`, so `.include` it instead. |
| `assets.s` | One descriptor per asset, assembled and linked with the game. |
| `memory-report.json` | Every slot, how full it is, and what is in it. |

### `assets.inc`

```asm
; Slots: a location (a MIA address, or $80 | bank and a CPU address), and a size.
SLOT_PALETTES = $000100
SLOT_PALETTES_SIZE = 256
SLOT_CHR0 = $000200
...
SLOT_LEVEL = $014000
SLOT_LEVEL_SIZE = 4096

; Assets. Their descriptors are in assets.s.
.global PAL_MAIN, CHR_PLAYER, BG_LEVEL1, SPR_PLAYER, SONG_THEME, SFX_JUMP
BG_LEVEL1_SIZE = 2000
BG_LEVEL1_WIDTH = 40
BG_LEVEL1_HEIGHT = 25
SONG_THEME_VOICES = %0011
SFX_JUMP_FRAMES = 3

; Shapes and animations: their number in their sprite file, and where they are in it.
SHAPE_PLAYER_IDLE = 0
ANIM_PLAYER_IDLE = 0
```

- **Labels.** Each asset's label is a prefix and its name: `PAL_`, `CHR_`,
  `BG_`, `OVL_`, `SPR_` (named after the tileset), `SONG_`, `SFX_`. Shapes and
  animations are `SHAPE_` and `ANIM_` numbers, and an overlay's placeholders
  are `OVL_HUD_SCORE` with `_COL`, `_ROW`, `_WIDTH` and `_HEIGHT`.
- `SONG_THEME_VOICES` is a mask of the voices the song uses, so the game
  knows which are free for sound effects.

### `assets.s` and descriptors

A *descriptor* is a small record for one asset in the `DATA` segment. The
library reads and updates it. It holds the asset's kind, file path, size,
default slot and current location.

Some assets add more detail: a tileset's 1 bpp flag, a background's size and
loaded area, a song's track offsets, or a sprite file's shapes and
animations.

The game passes the descriptor's label to every library call: `Load
BG_LEVEL1`. A location is three bytes: `$000000-$03FFFF` is an address in
MIA RAM, `$80 | bank` in the top byte means a CPU bank with the address in
the low two bytes, and `$FFFFFF` means not loaded.

## Linking the library

The build assembles `assets.s` with the game's sources and links them with
[the Clementina library](runtime.md), as it does for any project with
assembly. ld65 takes only the routines the game calls, and the routines they
call. The library uses four segments, so the linker configuration needs them
all; the `link.cfg` that `clementina new` writes already has them:

```text
MEMORY {
  ZP:  start=$98,   size=$48,   type=rw;
  RAM: start=$1800, size=$6800, type=rw, file=%O;
}
SEGMENTS {
  ZEROPAGE: load=ZP,  type=zp;
  CODE:     load=RAM, type=ro;
  RODATA:   load=RAM, type=ro;
  DATA:     load=RAM, type=rw;
  BSS:      load=RAM, type=bss, define=yes;
}
```

The library takes 42 bytes of zero page. Keep zero page below `$E0`.
