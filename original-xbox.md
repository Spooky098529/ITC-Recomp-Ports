# Original Xbox port: the plan and its state

**State (2026-12-29): it runs on a real Xbox with 64 MB, with sound.** Menus, shops and races, with a
controller. In the last drives whose log was read, races ran at 28 to 29.6 frames a
second on average, with at least 6.8 MB free ([real-hardware.md](original-xbox/real-hardware.md)). The
release's zip has been made and tried from start to end on a PC, not on a console yet
([xbox-packer.md](original-xbox/xbox-packer.md)). The branch is `original-xbox`; it stays separate from
`main`, so PC-only code can be cut here and the PC builds don't have to keep working.

**What's left:**

- **The release:** its program on a real console, the builder on a real Windows PC, and the first tag's
  workflow ([xbox-packer.md](original-xbox/xbox-packer.md), "To check").
- **Speed:** the moments below 30 frames a second ([real-hardware.md](original-xbox/real-hardware.md),
  "Speed"; [speed-ideas.md](original-xbox/speed-ideas.md)).
- **Left out so far:** the roadworks, movies, the lamps' light on the course
  ([renderer.md](original-xbox/renderer.md)), skid marks, sparks and tire smoke
  ([effects.md](original-xbox/effects.md)).

**Goal:** the game on a retail Xbox: 64 MB of memory shared by the CPU and the GPU, a
733 MHz Pentium III class CPU (SSE1, no SSE2), a DirectX 8 class GPU (NV2A), 640x480.
A 128 MB Xbox was the first milestone (in xemu), 64 MB the second; both are reached.

| Part | Doc |
|---|---|
| **Building it with nxdk and running it in xemu** | [original-xbox/nxdk-build.md](original-xbox/nxdk-build.md) |
| **On a real console: every test, the issues found, what is open** | [original-xbox/real-hardware.md](original-xbox/real-hardware.md) |
| **How it draws:** the game writes the GPU's commands itself | [original-xbox/direct-drawing.md](original-xbox/direct-drawing.md) |
| The picture: screen effects, its shape and size, the course's lights | [original-xbox/renderer.md](original-xbox/renderer.md) |
| The cars' lights, reflections and shadows, and the shaders' lengths | [original-xbox/xbox-shaders.md](original-xbox/xbox-shaders.md) |
| The drawing path before that one, replaced | [original-xbox/drawing.md](original-xbox/drawing.md) |
| Where the game's own code could be faster | [original-xbox/speed-ideas.md](original-xbox/speed-ideas.md) |
| Code size, the CPU, the toolchain | [original-xbox/code.md](original-xbox/code.md) |
| Textures | [original-xbox/textures.md](original-xbox/textures.md) |
| Meshes | [original-xbox/meshes.md](original-xbox/meshes.md) |
| The cars' effects: ours, what is left out, and the plan for it | [original-xbox/effects.md](original-xbox/effects.md) |
| The game's own memory | [original-xbox/heap.md](original-xbox/heap.md) |
| Replays, on the hard disk | [original-xbox/replays.md](original-xbox/replays.md) |
| Saves, and the Xbox's own save menu | [original-xbox/saves.md](original-xbox/saves.md) |
| Multiplayer: the plan and its state | [original-xbox/xbox-multiplayer.md](original-xbox/xbox-multiplayer.md) |
| Audio and movies | [original-xbox/audio.md](original-xbox/audio.md) |
| What each cut saved | [original-xbox/gains.md](original-xbox/gains.md) |
| The player's builder and releases | [original-xbox/xbox-packer.md](original-xbox/xbox-packer.md) |
| Where memory and time go to waste, on the PC too | [RAM-Wastage.md](RAM-Wastage.md) |

## Decided

- The base was the 32-bit Windows (XP) build and the `dx9_ff` renderer (`vs_1_1` and
  `ps_1_1`; [dx9-ff-backend.md](dx9-ff-backend.md)). The Xbox has its own drawing code since
  2026-12-28.
- One script of ours, `itc_recomp/tools/xbox/convert.py`, makes all the Xbox's data from the
  player's own game folder: a step for each kind of data. `build.py` runs it, and it's the player's
  builder too.
- The game's data is converted offline on a PC. The Xbox loads files that are ready to
  use: nothing is converted, decimated or compressed there.
- **It's a retail game played from a DVD** (2026-12-27), with the hard disk as its cache. The code
  has one path for that, and never looks at how it's run (from a hard disk, on a modded console).
- **The Xbox has file handling of its own** (2026-12-27). Whatever needs shrinking gets a
  file of ours, made by `convert.py`, and a loader of its own, as the roadworks have; the
  game's formats, archives and whole-file loads aren't kept for it ("Our files", below).
- Textures: DXT1 for anything solid, a format with alpha for the rest (sprites, UI).
- Meshes are decimated, the course's first.
- FFmpeg goes entirely.
- The toolchain is nxdk ([original-xbox/code.md](original-xbox/code.md)).

## The budget

**This is the budget from before anything ran on the machine**, kept for its targets. What a race
used later is in [heap.md](original-xbox/heap.md), [gains.md](original-xbox/gains.md) and
[real-hardware.md](original-xbox/real-hardware.md).

Measured in an attract race (AI cars) on the XP build, `dx9_ff` or `d3d9` under
wined3d, 640x480, `texture_quality = "low"`. The targets are estimates.

| What | Then | Target | Doc |
|---|---|---|---|
| Code | 56 MB | 11 MB | code |
| Meshes (GPU buffers) | 53-58 MB | 14 MB | meshes |
| Textures | 23-28 MB | 12 MB | textures |
| Texture upload buffers | 65 MB | 0 | textures |
| Render targets | 21-27 MB | 4 MB | below |
| The game's heap and physical memory, less the two rows below | 52-64 MB | 8 MB | below |
| The course file while it loads | 102.5 MB | 0 | below |
| The shared load buffer | 12.5 MB | 2 MB | below |
| The image's data | 6-8 MB | 5 MB | code |
| Sound data and buffers | in the heap | 3 MB | audio |
| The system, stacks, drivers | not measured | 4 MB | |
| **Total** | **about 300 MB in a race, 400 MB while loading** | **63 MB** | |

Caveats:

- 63 of 64 MB leaves no room. Every target has to be met, or another beaten.
- The menus, the garage and a player's race haven't been measured.
- The heap's 138 MB is what stays resident. The course file (102.5 MB of it) is freed
  after it's parsed (`CourseSetOnLoaded`, `course_scenery.cpp`), but its pages aren't
  given back, so the live heap is much smaller than the resident one.
- The course file and load buffer were traced on the Linux build; the heap's size is
  the same on both.

## Memory that belongs to no other doc

**As it was on the PC, before the Xbox's version** ([heap.md](original-xbox/heap.md) has what became of
the load buffer, [renderer.md](original-xbox/renderer.md) of the targets). The course file has no
textures or roadworks left in it on the Xbox's disc, and the buildings are a file of ours.

**The course file.** Three courses (assets 374, 747 and 1120 of `BUILD_CRS`), 102 to
105 MB each, loaded whole at a race's start and then copied out. Asset 1120:

| Entry | Size | What |
|---|---|---|
| 0 | 85.6 MB | The course's shared textures (one XPR, 867 textures) |
| 2 | 5.4 MB | A list of models |
| 5 | 11.1 MB | A list of models |
| The rest | 0.4 MB | A model, smaller lists |

It can't be loaded whole on an Xbox. It's to be split: textures into packs by where on
the course they're used, models into pieces by area. The course's other models already stream by
area as the camera moves (`SceneryList::Stream`, `ReleaseUnused`): that choice of what's
near stays, and what it loads becomes files of ours.

**The load buffer.** 12.5 MB, one asset at a time (`Archive::Init`). Files in small
pieces, read straight to where they're used, need about 2 MB.

**Loaded files kept after use.** To find: log the live blocks by caller in a race, then
free or shrink the largest. The decal images are one (a 1024x1024 sheet is made from
4 MB images).

**Render targets.** At 640x480: front and back buffers and depth, 1.2 MB each at 32
bits (0.6 at 16), about 3.6 MB; the rest is one small reflection or shadow target.

## The build

**`tools/xbox/build.py`** builds it with nxdk, from the files in `tools/xbox/sources.txt`
([nxdk-build.md](original-xbox/nxdk-build.md)). `src/retro/` holds its code, `src/retro/xbox/` what is
for the machine itself, and `src/gpu/xbox/` the drawing. In shared files, what's the Xbox's is under
`#if defined(ITC_RETRO)`.

**The PC's retro build is no longer kept up.** The preset `retro-cross-release`, a 32-bit Windows program,
was for trying the cuts on a PC before the Xbox ran. Its source list still names
`src/retro/textures.cpp`, which is gone, and the cars and the course are drawn by code for the Xbox's GPU
alone since 2026-12-28. Older measurements in these docs name it.

## Our files

The pattern, from the roadworks (`src/retro/roadworks.cpp`): a step of `convert.py`
writes a file, and the game reads it at the point where it would have made the original's
objects.

So that they help the loading as well as the race:

- **No copies.** A file holds its data as the GPU and the code take it (byte order,
  alignment, swizzled textures), read once, straight to where it stays.
- **Small pieces.** What's needed at different times is in different files or at offsets
  of its own, so nothing is read to be thrown away. A small header says what's where.
- **Nothing read whole to use a part.** The textures are in a file of their own, read one at a time
  ([textures.md](original-xbox/textures.md)). The course file is still opened, but `archives.py` leaves
  out its two large lists (the roadworks and the buildings), and its textures' pixels are gone: about
  0.5 MB is left.

## Order of work

The order planned at first. All of it is done but fewer triangles for the course, which it fits without;
what's left now is at the top.

1. **Log what's live.** The heap's live blocks by caller, beside `--log_memory_use`.
2. **Code size test.** The XP build for size, SSE1, without what the Xbox won't use. If
   it stays far from 11 MB, 64 MB is out until the lifted code shrinks
   ([code.md](original-xbox/code.md)).
3. **The converter's report**, then textures, then the course's meshes. Each is checked
   on the PC with `dx9_ff`: how it looks and what it saves.
4. **The rest of the course file as files of ours**, streamed, and the file itself no
   longer opened.
5. **Audio**: converted sounds, FFmpeg out.

The build for the machine itself went on beside them: [nxdk-build.md](original-xbox/nxdk-build.md).

## The first open questions, answered

- **Movies:** left out ([audio.md](original-xbox/audio.md)).
- **Is the CPU fast enough?** Nearly: races run at 28 to 29.6 frames a second on average on a console,
  and drop when many cars are close ([real-hardware.md](original-xbox/real-hardware.md), "Speed").
- **Where it runs from:** a DVD, with the hard disk as its cache ("Decided", above). The converted files
  are about 2.1 GB.
