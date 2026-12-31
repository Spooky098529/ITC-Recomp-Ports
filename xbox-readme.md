# Import Tuner Challenge for the original Xbox

<img width="2045" height="1634" alt="Screenshot_20261231_162953" src="https://github.com/user-attachments/assets/8027b9f5-d9ea-421b-81db-682e2cccc29f" />

[Latest Release](https://github.com/Spooky098529/ITC-Recomp-Ports/releases/tag/xbox-v0.9.0)

## Install

1. Extract everything in the release's zip, `itc-xbox-<version>.zip`, beside the game's `DATA` folder.
2. Run `build_itc_xbox.exe` on Windows, or `./build_itc_xbox` in a terminal on Linux
3. The result is in the folder `xboxresult`: `itc.iso`, a disc image. For the files themselves, to copy to
   the Xbox's hard disk, run it with `--loose` and copy `xboxresult/loose`.

`build_itc_xbox --help` lists every option. The most useful ones:

| Option | What |
|---|---|
| `--hud-scale`, `--ui-scale`, `--logo-scale` | The size of the race HUD's, the menus' and the rivals' logos' pictures: smaller takes less memory |
| `--traffic-level`, `--opponent-level`, `--opponent-body-level`, `--garage-level` | How simplified the cars are |
| `--screen-16` | A 16-bit screen, which takes less memory |
| `--720p` | 1280x720, for consoles with more memory and development kits. Slower, and not tried on a console |

## Multiplayer

Give the builder a server and a name:

```
build_itc_xbox --server example.com --player-name YourName
```

Add `--player-flag US` (or another country's code) to show a flag. You can play against the PC version on
the same server.

## Picture

- 640x480 at 30 frames a second. It drops, to about 25 in some places 
- Widescreen or 4:3, widescreen is recommended 

## Saves

The career and replays are saved on the Xbox's hard disk, and are listed in the dashboard's memory screen. Saves from the PC build are compatible.

## Limitations

**Missing effects:**

- Skid marks, sparks and tire smoke. 
- The rear-view mirror.
- Color filters and light bloom.
- Street lamps' light on the road and walls: they light only the cars.
- Glass shaders are broken

**Simpler than the original's:** the red trails and the exhaust's smoke (neither in split screen), the
motion blur, the cars' shadows and reflections (traffic has no reflections), most textures, and all cars
but the one you race in. Less of the course is loaded at once, so buildings can appear in the distance.

## Known bugs

- **Crashes.** No crash that's known is left, but it has been tested on one console only, and mostly in
  races, so expect some. Save often.
- **A frozen picture**, with no message, when a file can't be read.

If the game stops, holding both triggers, Back and Start for half a second usually restarts the Xbox.

A release writes no log. To report a bug, say what you were doing, which car and course, and what
you saw.
