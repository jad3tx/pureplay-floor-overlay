# Pureplay Floor Overlay

A floor-projector overlay for golf simulators running **Pureplay Golf**, shown through **OBS Studio**.
Point a projector at the floor of your hitting bay and get:

- **Shot numbers**: carry, total, offline, ball/club speed, smash, launch, spin, spin axis, apex, descent, club path, plus hole info, player, club, wind and lie.
- **Every number is its own tile.** Drag it anywhere, resize it, turn it 90° at a time to face the golfer, the chairs or the screen, and switch its label on or off.
- **Launch monitor blackout**: a box that is always projected pure black, so no light or numbers land on your launch monitor.
- **Hitting zone**: shows where the ball should sit. Its outline glows green when the game is ready for a shot, amber while the ball is in flight and red if the launch monitor goes offline. You can fill it with white or any colour, and turn the crosshair on or off.
- **Alignment guides**: a target line with arrows square to your launch monitor, a ball-position line and a foot line.
- **Celebrations** for birdie, eagle, albatross and hole in one: flashes, rings, confetti, fireworks and rainbow text. Flashes are kept under 3 per second.
- A **calibration page** where you set all of this up live while looking at the floor.

No install and no server: two HTML files that OBS loads as a Browser Source.

## Screenshots

**The calibration page:** drag tiles, turn them, toggle labels, and place the launch monitor box, hitting zone and guides while watching the floor.

![Calibration page](docs/images/calibrate.png)

**What goes on the floor** (portrait, as projected; sample data):

<table>
  <tr>
    <td align="center"><img src="docs/images/floor-numbers.png" width="200" alt="Shot numbers on the floor"><br><sub>Shot numbers and guides</sub></td>
    <td align="center"><img src="docs/images/celebration-birdie.png" width="200" alt="Birdie celebration"><br><sub>Birdie</sub></td>
    <td align="center"><img src="docs/images/celebration-eagle.png" width="200" alt="Eagle celebration"><br><sub>Eagle</sub></td>
    <td align="center"><img src="docs/images/celebration-ace.png" width="200" alt="Hole-in-one celebration"><br><sub>Hole in one</sub></td>
  </tr>
</table>

Celebrations are animated; these are single frames. The black rectangle is the launch monitor blackout box.

## Requirements

- Windows PC with **Pureplay Golf** and **OBS Studio 30+** (obs-websocket 5 is built in).
- The **OBS Pureplay plugin** (`obs-pureplay`) installed, with Pureplay's accessory access enabled so the plugin receives game events.
- A projector on the floor connected as an extra display.

**GSPro** has no event feed for OBS, so it works differently: GSPro's own on-screen numbers are cropped out of a screen capture and laid under the guides. See [Using it with GSPro](#using-it-with-gspro).

## Setup

1. **Download** this repository (Code → Download ZIP) and unzip it somewhere permanent, for example `Documents\Pureplay Floor Overlay`.
2. **Turn on obs-websocket**: in OBS, open *Tools → WebSocket Server Settings*. Tick *Enable WebSocket server*, then click *Show Connect Info* and copy the password.
3. **Add the overlay:**
   1. Create a scene, for example `Floor Projector`, and add a **Browser** source.
   2. Tick **Local file** off and set **URL** to the file URL with your password appended:
      ```
      file:///C:/Users/YOU/Documents/Pureplay%20Floor%20Overlay/floor.html?pw=YOUR_PASSWORD
      ```
      Spaces in the path become `%20`. If the password contains symbols, URL-encode it.
   3. Set **Width/Height** to your projector's resolution (default `720` × `1280`). For any other size, add `&w=WIDTH&h=HEIGHT` to the URL, for example `&w=1920&h=1080`.
   4. Set **Custom CSS** to `body { background: #000; margin: 0; }`.
4. **Show it on the floor**: right-click the browser source → *Open Source Projector* → choose the floor projector display. To have OBS reopen it on startup, turn on *Settings → General → Save projectors on exit*.
5. **Calibrate**: open `calibrate.html` in Edge or Chrome on your main monitor, using the same password, plus the same `w`/`h` if you set them:
   ```
   file:///C:/Users/YOU/Documents/Pureplay%20Floor%20Overlay/calibrate.html?pw=YOUR_PASSWORD
   ```
   While you look at the floor:
   1. Drag the **red box** over your launch monitor and the **green box** to where the ball sits.
   2. Set the **target direction** so the line is square to the launch monitor.
   3. Arrange the **number tiles**. *Auto-arrange* places them in the free space for you.
   4. Press **Save layout**. The layout is stored in your OBS profile and loads every time OBS starts.

> **Keep your password private.** It sits in the URLs above. Don't post screenshots of those URLs or commit shortcuts that contain them (`.gitignore` excludes `*.url` and `*.lnk`).

## Using it with GSPro

GSPro doesn't send shot events to OBS. Its Open Connect API only takes shots *from* the launch monitor. So for GSPro the numbers come from GSPro's own HUD, captured in OBS and cropped into pieces. The floor tool supplies everything around them: launch monitor blackout, hitting zone and alignment lines, all from the same calibration page and saved layout.

**Scene setup.** Make a scene, for example `GSPro Floor`, with these sources from bottom to top:

| Order | Source | Settings |
|---|---|---|
| bottom | Browser: `Floor Guides` | `floor.html?pw=…&bg=transparent&numbers=0&layer=guides&zone=green`, 720×1280, scaled to fit the floor area, CSS `body { background: transparent; margin: 0; }` |
| middle | Game Capture of the `GSPro.exe` window, added **once per number** | each copy cropped (Alt+drag the edges, or *Edit Transform → Crop*) to one HUD panel, then moved, sized and rotated wherever you want it on the floor |
| top | Browser: `Floor Top` | `floor.html?pw=…&bg=transparent&numbers=0&layer=top`, same size and position as the guides source |

- **Floor Guides** draws the lines and hitting zone *under* the GSPro numbers, so a number never has a line through it.
- **Floor Top** keeps the launch monitor box solid black *above* everything.
- `zone=green` keeps the hitting zone green, because GSPro sends no ready or in-flight state.

**Starting crop positions.** These were measured on a 2880 × 2160 (4:3) GSPro window at default HUD scale and are given as a percentage of the capture's width and height. Treat them as a starting point and adjust by eye, especially on 16:9 screens.

| HUD panel | Left | Top | Right | Bottom |
|---|---|---|---|---|
| Hole, par and yards (top right) | 84.0% | 1.8% | 98.6% | 6.8% |
| Wind (top centre) | 43.7% | 0% | 56.3% | 3.4% |
| Data tile 1 (Carry, game) | 91.4% | 7.1% | 98.6% | 11.9% |
| Each following data tile | same | +4.9% | same | +4.9% |
| Player and score (top left) | 1.7% | 1.4% | 28.9% | 6.9% |

GSPro's data tiles are, from the top: Carry (game), Carry (raw), Total Length, Ball Speed, Spin Axis, Total Spin. Which tiles appear depends on your GSPro HUD settings.

**Showing it on the floor.** OBS's canvas is landscape and most floor projectors are portrait, so:
1. Lay the floor out in the left 607.5 × 1080 of the canvas: 720 × 1280 at 0.84375 scale.
2. Add a **Crop/Pad** filter to the scene that crops the right side by 1312 px.
3. Right-click the scene → *Open Source Projector* → your floor projector.

To switch between Pureplay and GSPro, put both floors in one projected scene and toggle the eye icon on each.

**Limits:**
- No birdie or eagle celebrations for GSPro, because GSPro doesn't report hole results to OBS.
- Crops break if GSPro's window size or HUD layout changes.
- GSPro's menu screens are partly see-through, so the guide lines can show through crops while you're in a menu. In a round they sit cleanly under the numbers.

## URL options

| Option | Page | Meaning |
|---|---|---|
| `pw=…` | both | obs-websocket password |
| `port=4455` | both | obs-websocket port |
| `w=720&h=1280` | both | floor size in pixels; must match the Browser Source size |
| `units=imperial` / `metric` | both | yards, mph and feet, or metres, km/h and metres |
| `rotate=180` | floor | flip the whole image (projector mounted the other way round) |
| `mirror=1` | floor | mirror the image (rear-projection or mirrored mounts) |
| `bg=transparent` | floor | see-through background, for layering over other sources (the launch monitor box stays black) |
| `numbers=0` | floor | hide the number tiles |
| `layer=guides` / `top` | floor | only the lines and hitting zone / only the launch monitor blackout and celebrations |
| `zone=green` | floor | hitting zone always green, for when no game events arrive (GSPro) |
| `demo=1` | floor | play fake shots and celebrations, no OBS needed |
| `offline=1` | both | don't connect to OBS (preview only) |

## Calibration page tips

- Arrow keys nudge the selected item; hold **Shift** to move 10 px at a time.
- Press **R** to turn the selected number 90°.
- A ⚠ next to a number means it overlaps the launch monitor, the ball zone or the stance area.
- **Words on guides** hides FEET, LAUNCH MONITOR and HITTING ZONE text.
- The celebration buttons play a birdie, eagle or hole in one on the floor straight away.
- The grid shows on the floor only while the calibration page is open.

## Optional: Pureplay plugin macros

[`examples/pureplay-macros.json`](examples/pureplay-macros.json) has the macros used with this overlay:
- Switch to a camera scene and start the replay buffer when a round starts.
- Save a replay clip about 1.5 s after every full swing (putts skipped).
- Play Windows sounds on a birdie, an eagle or better, and a hole in one.

To use them:
1. Close OBS. The plugin rewrites its config while OBS is running.
2. Open `%APPDATA%\obs-studio\plugin_config\obs-pureplay\config.json`.
3. Paste the entries into the `"macros"` array.
4. Rename `Simulator Camera` to one of your own scene names.

To save clips, the replay buffer must be on: *Settings → Output → Replay Buffer*. To hear the sounds, set the plugin's audio source to *Monitor and Output* under *Edit → Advanced Audio Properties*.

The birdie, eagle and hole-in-one conditions match the `holeResult` values the plugin documents (`Birdie`, `Eagle`, `HoleInOne`). Check them against your own events if a sound doesn't play.

## How it works

The `obs-pureplay` plugin forwards Pureplay game events as obs-websocket `VendorEvent`s (vendor `pureplay`). `floor.html` connects to obs-websocket on `127.0.0.1` and reads these events:
- `shot.launched` and `shot.completed` for the numbers
- `shot.ready_changed` and `phase.changed` for the ready banner and zone colour
- `score.updated` for celebrations

`calibrate.html` embeds `floor.html` as a live preview. It sends layout changes to the floor with `BroadcastCustomEvent` and saves them with `SetPersistentData`, in the profile slot `ppFloorLayout`.

Nothing leaves your PC: both pages only talk to OBS on `127.0.0.1`.

## License

MIT. See [LICENSE](LICENSE).
