# Project: block shape tool for a voxel game (Godot 4). Exports `.glb` block shapes

**What this is.** A voxel editor for authoring **block shapes** — solid cells and 45° prism cells on a
32³ grid — and exporting them as clean, low-poly `.glb` meshes. Fourteen shapes make up the library
(`scripts/shape_builder.gd`); `README.md` lists them and what each one costs in triangles.

**Who reads the output.** The game, `github.com/ninthfreak/ActionAdventureVoxel`, reads these meshes
from its `blocks/` folder, by file name. The game is switching to this repo's **v2 format**.

**It is a shape tool, not a texture tool.** A model is pure geometry, and the exported mesh carries
positions and flat normals and nothing else. Texturing is the consumer's job: it computes UVs
in-shader from world position, so anything the file said about color or materials would be discarded.
Texture import, atlases and the Texture Editor were removed on purpose; do not bring them back.

**Character editing was removed on purpose.** This repo makes block shapes only. Characters belong to
`VoxelCharacterMaker`. Do not add character, body, head or wardrobe features here.

## The export contract is the game's interface

`README.md` holds the export contract, and the game is built against it. So:

- **A change to the contract, or to the shape names, is written in `README.md` first** — in the same
  commit at the latest, never left to be written up afterward. The contract and the shape list in the
  README are what the game depends on; code that disagrees with them is the bug, not the README.
- Shape ids use underscores in the builders (`slab_quarter`, `stairs_4`) and are converted to hyphens
  at export (`slab-quarter.glb`, `stairs-4.glb`). The exported name is the game's lookup key, so
  renaming a shape renames a file the game asks for: that is a contract change, not a rename.
- **`stairs-2` and `opening` were retired on purpose**, because they did not work well. Do not bring
  them back. If the game mentions either one, the game is out of date, not this library.
- The rules live in one place, `scripts/glb_validator.gd`, shared by the exporter and the CLI so the
  two can never disagree. The exporter checks the bytes it is about to write and refuses to write a
  file that fails, naming the rule that broke. Keep it that way: a silently non-compliant export is
  the failure this version exists to remove.
- Flat per-face normals are load-bearing rather than stylistic: the consumer picks a texture
  projection plane from the normal, so a normal shared across a face boundary flips the projection
  mid-face and leaves a visible seam.

## Checks

The tool cannot be eyeballed for correctness — a hole, a sliver or a zero-area triangle all look fine
in a viewport. `README.md`'s **Verification** section lists the five headless checks. Run all of them
before calling a geometry change done, and read `shape_fingerprint.gd`'s output after any refactor:
passing validation is not evidence that the geometry survived, because a builder that quietly places
different cells produces a different-but-consistent model that every other check agrees with.

## Working with the owner
- They assess risk and tradeoffs themselves. Give accurate feasibility reads, keep uncertainty visible, rate
  difficulty and confidence explicitly, and state recommendations as recommendations, never as decisions.
- Ask when a choice is genuinely theirs (style, look, scope). Make the call on routine engineering.
- When an answer is needed, ask it as one clearly marked question at the very end of the message. A question inside a
  report gets missed. One question at a time.
- They are red/green color blind, dyslexic and have ADHD: no red-vs-green-only signals in UI or debug views, short
  clear labels, readable text, summaries before detail.
- Show visual results (screenshots/renders) for anything that changes how characters look.
- **American spelling, everywhere**: color, gray, armor, center, and so on, in the editor's text, the docs, code,
  comments and commit messages. The owner is American and says so plainly ("I also very much support Webster's
  improvements like dropping extra u's"). The British spellings this project was full of ("colour", "armour",
  "grey", "centre") came from an early Claude session and were copied ever since; they were never the owner's. They
  were converted in 2026-12 (docs/NOTES.md 4zu); wardrobe files written before then still open.
- **Words for color** (owner, 2026-12). The game's **colors** are one fixed list of 64 (Resurrect 64;
  `core/game_colors.gd`), each with a name ("blue 1"); nothing adds one, removes one or mixes one, and a file never
  holds a color's value. A **palette** is one of an item's sets of colors: a color for each of its **color roles**.
  Do not call the list of colors "the palette" (it was called that before), and do not bring back "colorway".
- **What belongs to the person is chosen for the person**: skin, hair color, eye color are the character's, each a
  short list of natural colors or any of the 64. A part never carries one (a hair style had hair colors until
  2026-12; the owner: "That was a terrible way to implement"). Before giving a part a property, ask whose it is.
- **A few values on the character beat a maker.** Facial hair is four lengths on the character (mustache,
  sideburns, goatee, cheeks), not an item made on a page of its own (it was, until 2026-12; the owner: "you made
  a beard maker which is unnecessary when each character can just have those values"). Hair is the same since
  2026-12: a length for each of four areas of the scalp, a front, a back and something on top, with stock styles
  that are nothing but named sets of those values (it was an item made on a Hair tab by painting the head's
  regions, and every style came out a helmet). Only clothes and held items are made in the editor. Before building
  a page that makes a kind of thing, ask how many of them there will ever be, and whether a handful of values on
  the character says the same.
- **Nothing comes and goes.** A control that does not apply now is grayed out where it stands, and says why; it is
  not hidden. A choice made on one tab is still made after a visit to another.
- Anything the owner edits must be edited by hand: click, drag, handles in the view. Number boxes are for fine work
  and exact places only, never the main way in (owner, on the first Items tab: "I'm not a machine like you").
- Use the conventions every program uses before borrowing one tool's own: Ctrl+C / Ctrl+V / Ctrl+X, Ctrl+Z, Delete.
  (Ctrl+D for "duplicate", taken from a CAD tool, was rightly thrown out.)
- Keep tools small. Items are a handful of parts and small in the game; fine detail is not worth controls. One way
  to do each thing, no modes or options for precision nobody will see, and no control that does nothing yet.
- Check the editor the way a person meets it before calling it done: start it as the app starts (its own window
  size, no file), go through the pages, and do the job with real mouse events. A test that calls a panel's method
  passes while the button for it is two screens down. The rules that came out of doing this are in SPEC.md
  section 8 ("How the tabs are laid out"): a page starts with its job; no list that scrolls inside a page that
  scrolls; a note is one line; a click acts and a drag turns the view; a color is a square of it beside its name.

## Conventions
- Engine: Godot 4.7, GDScript. The renderer is **GL Compatibility** (`gl_compatibility`), not
  VoxelCharacterMaker's Forward+; leave it as it is unless the owner asks for a change.
- Checks run headless, and every check that can be automated should be.
- Working models are Godot resources (`VoxelDefinition`); `.glb` is export only, never a source file.
