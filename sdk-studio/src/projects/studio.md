# Making assets in Studio

Clementina Studio is a desktop editor for every kind of asset in the
previous chapter. It previews everything the way MIA draws and plays it.
This chapter shows how Studio works with an SDK project, then walks through
its editors.

## Studio and the project folder

Studio can keep a project in two kinds of file:

- **A project folder**: an SDK project's `clementina.yaml` and its asset
  files. This is the one the rest of the book uses.
- **A `.cstudio` file**: Studio's own single-file format, holding every
  asset in one JSON document. It suits sketching before there is a project.

To work on an SDK project, make the project with the SDK first (`clementina new`,
as in Part I), then open it in Studio:

1. **File ▸ Open Project…** (Ctrl/Cmd+O) and choose the project's
   `clementina.yaml`.
2. Studio loads every asset the manifest lists into its editors. The
   window's title names the project.
3. Edit, add and delete assets.
4. **File ▸ Save Project** (Ctrl/Cmd+S) writes them back into the folder.

Before saving, Studio validates the project. If validation fails, it does
not write the changes. A successful save writes existing assets to their
listed paths and new ones to `assets/<kind>/<id>.json`. It updates the
manifest's asset lists too.

Your source files and the manifest's `program` and `build` settings stay as
they were.

Two things to know about saving:

- **Studio writes only the assets it holds.** If the manifest lists an asset
  Studio doesn't have (you deleted it in Studio, or added it to the folder
  while Studio was open), saving asks before taking it out of
  `clementina.yaml`. Cancel is the default. The file itself stays in the
  folder either way.
- **Studio changes only what changed in the manifest**, so your comments and
  hex addresses stay ([The project folder](project-folder.md#editing-the-manifest)).

**Save Project As…** always writes a `.cstudio` file, and the window stops
being connected to the folder. **New Project** starts an empty `.cstudio`
project.

To turn a `.cstudio` sketch into a project folder, import it with the SDK:

```sh
clementina project import sketch.cstudio my-game --name "My Game"
```

This writes a new project with assembly: each asset in its own file under
`assets/`, the session's Builder settings as `build.assets`, and a starter
`src/main.s` and `link.cfg`. It never overwrites a file. The name defaults to
the session file's name. Open the new `clementina.yaml` in Studio as above.

If Studio quits without saving, it keeps a recovery snapshot, and offers to
recover the unsaved work the next time it starts.

## The layout

The tabs along the top open the editors: Palettes, Drawings, Tile banks,
Shapes, Animations, Backgrounds, Overlays, Sounds, Music and Builder.
Ctrl/Cmd+1 to 8 open the first eight and Ctrl/Cmd+9 the last, Builder; Music
has no number.

Beside them, the **Config picker** chooses the palette config used for
preview. Switching it recolors the previews without changing the project.

Every editor is laid out the same way:

- **A left rail** of panel toggles and tools, with Copy, Paste, Undo and
  Redo at the bottom.
- **Left docks** with what you pick from: the asset library, a tile picker.
- **The canvas** in the middle.
- **A right rail** with the selection's transforms (flips, rotation,
  priority, arrangement, delete) and the toggle for its panel.
- **A right dock** with the selection's properties.

Docks sit beside the canvas and never cover it. An editor with nothing to
edit says what is missing and offers the button that makes it.

### Navigating a canvas

| Action | How |
| --- | --- |
| Pan | the wheel or a two-finger swipe; Shift+wheel sideways; Space-drag, the middle button, or the Pan tool (H) |
| Zoom around the pointer | a pinch, or Ctrl/Cmd+wheel |
| Zoom in, out, to fit, to 100% | Ctrl/Cmd+=, Ctrl/Cmd+−, Ctrl/Cmd+0, Ctrl/Cmd+Alt+0, or the cluster at the top of the canvas |

Zoom steps are whole numbers above 1× (1, 2, 3, 4, 6, 8, 12, 16, 24, 32),
so every art pixel stays the same size on screen.

### Tools and keys

Painting tools have the same letter in every editor:

| Key | Tool |
| --- | --- |
| B | pencil |
| E | eraser |
| G | fill |
| I | pick (eyedropper) |
| R | rectangle |
| S | select |
| H | pan |
| L | line (drawings, sounds) |
| O | ellipse (drawings) |
| M | move the reference image (drawings) |
| V | select and move (shapes) |

With a painting tool, the right button paints color 0, which erases. With
another tool, it opens the edit menu. Shift+H and Shift+V flip the selection.

Ctrl/Cmd+C, X and V copy, cut and paste. The clipboard holds one kind of
item at a time, such as pixels, cells, sprites, frames or notes. Paste is
available where that item fits. Ctrl/Cmd+D duplicates sprites and frames.

One undo history covers the whole project. Ctrl/Cmd+Z and Ctrl/Cmd+Shift+Z
(or Ctrl/Cmd+Y) step through edits across all editors. The Undo and Redo
buttons show the name of the next step. You can undo deletions.

**?**, Ctrl/Cmd+/ or **Help ▸ Keyboard Shortcuts** lists every key that
works everywhere and in the editor on screen.

## Palettes

The palette library is on the left, the selected palette's eight colors in
the middle, and palette configs on the right. Each config shows its sixteen
banks with a palette picker for each one.

If you delete a palette used by a config, Studio asks which palette should
replace it in those banks. You can also leave the banks empty.

Make one config for every palette RAM layout the game loads, and pick the
one to preview with in the Config picker.

## Drawings

All the art is drawn here: pictures of any size up to the screen, with
frames for a character's poses, drawn pixel by pixel in any palette bank.
The 8×8 tile lines show as a guide, and reuse marks (T) show the cells that
are the same tile, mirrored or not. The frames run along the bottom; add,
duplicate, reorder and delete them there, and step through them with , and .

The tools are select, pencil, eraser, fill, line, rectangle and ellipse
(Shift draws a square or a circle) and pick color (I, or Alt+click with any
tool). Right-drag erases. Shift+H and Shift+V flip the selection and Shift+R
rotates it; Shift+arrows move the whole frame a pixel.

- **Reference image**: a PNG, GIF, JPEG or WebP to draw over, a frame each;
  the Move reference tool (M) and the panel place and size it. A GIF can
  give each following frame its next frame.
- **Pose**: a sketch layer under the art (P switches to it; 1, 2 and 3 pick
  the front, center and back depth) for planning a character's poses. It is
  never packed.
- **Size and tile lines**: the drawing's size, and where the tile lines start.
- **Tiles**: the tile bank the drawing packs into, and whether its frames
  stay in blocks of tiles: frame *f*'s cells, in reading order, are one run
  of tiles after the frames before it, from a first tile you choose, for a
  game that copies a frame's tiles into place in one piece.

A drawing used as a sprite (**Use as a sprite** in its Sprite panel) also
carries its origin, collision boxes and named animations, such as `1-4, R2
mirrored, 4:30 held 30 ticks`. Studio makes a shape for every frame
(`bear_1`, `bear_2`…) and an animation for every sequence from the packed
tiles each time it packs; they show in the Shapes and Animations editors but
change only through the drawing. A map object whose type names a sprite
(`icicle` shows `icicle_1`) shows it on the map.

## Tile banks

What the machine loads, made from the drawings. Each bank lists its 256
tiles and, on the right, the drawings that pack into it: tick a drawing to
pack it into this bank (a drawing packs into one bank). Hover a tile to see
which drawings use it; click it to open the drawing.

Studio packs every bank whenever the project is saved or built. A cell that
matches a tile already packed reuses it, and tile 0 stays blank. Each cell
keeps the tile it packed to, so an edited cell keeps its number, and the
shapes, maps and stamps using it show the change. Which drawings share a
bank is your call: what is on screen together comes from the banks loaded
together.

## Overlays

The overlay editor shows the fixed 40×25 grid and its primary and alternate
tilesets. The tile picker on the left shows either tileset. Click a tile to
make it the stamp, or drag to select a rectangle of tiles. The **Drawings**
list under it holds the drawings packed into that tileset: click one to
paint it whole, each tile flipped and in the bank it was drawn in. Cells the
drawing leaves blank keep what is under them.

The pencil places the stamp. Fill, rectangle and eraser work one tile at a
time. The palette dock chooses the stamp's bank.

Use the **Placeholder** tool to draw a placeholder. The Placeholders panel
lists them by name; the panel on the right edits the selected one's position
and size. Placeholders cannot overlap or leave the grid. Their dashed
outlines do not block painting.

## Backgrounds

Like the overlay editor, on a map of any size. **Resize** keeps the cells
anchored at the top left.

A map also has its game layers ([The asset model](asset-model.md#backgrounds)),
each with a tool:

- **Stamp**: places the stamp picked in the Stamps panel, its cells and its
  collision boxes. To make a stamp, select cells with Select (S) and make
  them a stamp in the Stamps panel; it takes the boxes inside them.
- **Collision box**: drag over cells. The box takes the hit type set in the
  **Map layers** panel.
- **Object**: click the cell above where the object stands; it takes the
  type set in Map layers. The panel sets its exact pixels and the value the
  game reads.
- **Region**: drag out a named rectangle: a room, camera bounds, a goal.

The Map layers panel lists everything on the map and edits the selected
item.

Two rectangles over the map preview the hardware, each with its own handle:

- **White**: the plane of the chosen `BGMODE`, what would be loaded into the
  background tables.
- **Yellow**: the 320×200 screen, placed in the plane by the scroll
  position. It wraps at the plane's edges, as the hardware does.

The **Status** panel explains the rectangles and shows `BGMODE`, `BGSET`,
the plane's origin, `SCROLL_X`, `SCROLL_Y` and the tables touched by the
screen. Use it to plan a scrolling level.

**Toggle overlay** draws an overlay over the screen rectangle so you can
check the level with its HUD. These preview settings are not saved in the
background.

## Shapes

A sprite drawing makes its own shapes. To build one by hand, create a shape
and choose its tileset. Pick tiles from the map, or a drawing from the
**Drawings** list to place it whole, then place them around the origin with
the Place tiles tool. Drag sprites to move them, or use the
arrow keys to nudge them one pixel. The **Hitboxes** panel holds up to
eight boxes, in pixels from the origin, each with a hit type.

The right rail flips and reorders selected sprites. You can move them one
OAM record at a time or send them to the front or back. Later sprites in
the list draw on top.

Each sprite's palette bank starts as its tile's bank; change it per sprite.
A shape's tileset can be switched at any time; the sprites keep their tile
numbers and show those tiles of the new tileset.

## Animations

A sprite drawing makes its own animations. To build one by hand, select
shapes in the library with Ctrl/Cmd-click or Shift-click, then append
them as frames. The editor offers only shapes on the animation's tileset.

Drag frames in the strip to reorder them, or use Alt+←/→. The Frame panel
edits a frame's shape, duration and offset. You can also drag the preview
to move the pose. Shift+H and Shift+V flip it; ↔ and ↕ mark flipped frames.

Space plays and pauses, the arrows step frames. The preview is the native
320×200 screen at 60 ticks a second, and it loops.

## Sounds

A library of sound effects on the left. The frames run across five lanes:
pitch (on a log scale that snaps to semitones while Snap is on), volume,
pulse width (dimmed on frames without a pulse wave), waveform and gate. The
waveform lane has a row for each waveform: sine, triangle, sawtooth, pulse
and noise.

The pencil (B) draws values. The line tool (L) makes an even ramp, such as a
pitch sweep or fade. The eraser (E) writes 0. In the waveform lane, drawing
on a row adds that waveform to the frame's others, which combine, and
erasing it takes just that one out. Select (S) picks frames to
copy, cut, paste, duplicate or delete.

The right rail can reverse frames (Shift+H), invert pitch (Shift+V), or
transpose with ↑ and ↓ (hold Shift for an octave). These actions work on the
selection or the whole sound.

The **Sound** panel holds the envelope with its curve, the pan, the length,
and the **Generate** buttons: blip, coin, jump, laser, explosion, hit,
power-up and random. Each click is a new take.

## Music

Songs and instruments are libraries on the left. The main area holds a voice
strip (pick the voice to draw on, 1 to 4, and mute voices in the preview), a
piano roll where the other voices show dimmed, and a transport.

The pencil adds a note of the last length; drag to size it. Drag a note to
move it, or drag its end to resize it. Right-click erases. Placing a note
over another on the same voice cuts the existing note, since a voice plays
one at a time.

With Select (S), ← and → move notes by a step, and ↑ and ↓ transpose them
(hold Shift for an octave). Shift+H reverses time, Shift+V inverts pitch, and
L makes notes legato. Click an instrument to assign it to selected notes.

The ruler sets where playing and pasting start. Right-click it to play from
that position or set the loop.

The **cutoff lane** under the roll sweeps the song's filter as it plays:
click to add a point, drag to move it, right-click to remove it. The cutoff
holds the filter's own value until the first point, glides from point to
point, and holds the last.

The **Song** panel holds the tempo, steps per beat, meter, length, loop, the
filter (cutoff in Hz, resonance and low-, band- and high-pass) and pan for
each voice. It also shows how much MIA RAM each voice's track uses.
The **Instrument** panel holds the waveform (a checkbox for each; check
several to combine them), pulse width, volume, **Sync**, **Ring** and
**Filter**, the start frames and the envelope.

- **Sync** and **Ring** take the previous voice's oscillator (voice 3 for
  voice 0): sync gives a hard, hollow tone at that voice's pitch, and ring
  modulation turns a triangle metallic.
- **Filter** sends the voice through the song's filter.
- **Start frames**, up to 8, play at the start of each note for 1/60 s each
  before the instrument's own waveform: each has a waveform and a pitch, in
  semitones from the note or, with **Fixed**, a note of its own. A new
  project's Kick is a click of noise and then a triangle falling to the note;
  its Snare a triangle knock and then noise.

Click the piano roll's keyboard to hear the instrument, its start frames and
the song's filter included.

Space plays and stops when tapped, and pans while held.

## Assist: an AI agent on the project

While a project is open, Studio serves it to an AI agent you run, such as
Claude Code, Claude Desktop or any MCP client. The **Assist** drawer
(Ctrl/Cmd+Alt+A, or the pencil button at the top right) shows the address,
the token and the command that adds Studio to Claude Code.

The agent reads and changes every asset on the open project, live: each
change shows at once and is one undo step, named with the agent's own
summary, with a banner offering Undo. Before a change lands, Studio checks
the whole project with the SDK's rules, so the agent can't leave anything
Studio couldn't save. Tiles come only from drawings, and a shape you lock
in the drawer stays as it is.

## How faithful the previews are

- **Graphics** are drawn the way the video client draws them: the same layer
  order, color 0 transparent on sprites and the overlay and a real color on
  the background, and palettes from the active config.
- **Sound** uses the same audio samples as MIA's firmware. The board's output
  stage can change how they sound through speakers or headphones.

Studio previews each asset. To see a background, sprites and an overlay
together, including their priority, run the project in the emulator.
