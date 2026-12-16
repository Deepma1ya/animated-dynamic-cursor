# Animated Dynamic Cursor

A [Windhawk](https://windhawk.net) mod that turns the Windows mouse pointer into a physically simulated, animated cursor — it swings, wobbles, squashes, stretches, and bounces around its own hotspot while staying **100% accurate for clicking, dragging, and precision work**.

The tip (hotspot) of the cursor is always locked 1:1 to the real cursor position. Only the body of the cursor moves.

| | |
|---|---|
| **Mod ID** | `animated-dynamic-cursor` |
| **Version** | 1.6.3 |
| **Author** | [Deepma1ya](https://github.com/Deepma1ya) |
| **Target** | `explorer.exe` (Windows 10 / 11) |
| **Source** | [`Animated Dynamic Cursor.cpp`](Animated%20Dynamic%20Cursor.cpp) |

## Demo

![Animated Dynamic Cursor in Notepad](assets/demo.gif)

The full clip is in [`assets/demo.mp4`](assets/demo.mp4) (22 s). The GIF is the whole clip: the arrow glides across the desktop with its pendulum trail, opens `hello.txt`, and types — the I-beam squash-stretches while moving and settles back to rest.

The recording is a raw screen capture, not a render — the cursor you see is the real one, captured by the mod and redrawn by it. The desktop wallpaper is black, so the cursor body is the only lit thing on screen.

## Features

- **Mirrored live cursor** — whatever cursor Windows is currently showing (arrow, hand, busy ring, I-beam, resize, custom themes) is captured, cached, and animated. Nothing is redrawn from scratch; the real cursor art is used.
- **Pendulum swing & trail** — quick starts make the tail lag behind, gliding adds subtle aerodynamic sway, and sudden stops whip the body forward with momentum before settling with an elastic wobble.
- **Floaty stretchy morphs** — changing cursor shapes (normal → I-beam, hand, resize) triggers an elastic squash-and-stretch pop with a gentle buoyant float. Intensity, float height, and speed are all adjustable.
- **Motion blur** — optional directional and rotational blur streaks behind fast flicks, edge rebounds, and wheel spins, while keeping the cursor tip readable.
- **Screen edge bump & squash** — hitting a monitor edge physically bounces the cursor inward with a springy wall bonk and squash; dragging along an edge tilts it. Works across multi-monitor layouts.
- **Special cursor personalities** — resize arrows stretch like an elastic accordion, link hands poke and pop, busy rings optionally spin like a fidget spinner, crosshairs focus when held, and forbidden cursors shake "no" on click.
- **Click recoil & scroll nudge** — left / right / middle clicks squash and kick the cursor; the scroll wheel gives any cursor a playful rotational nudge and spin around the hotspot, backed by both a self-healing mouse hook and Raw Input.
- **Squash and stretch** — fast flicks stretch the cursor along the direction of movement.
- **Fullscreen aware** — the overlay hides and the native cursor returns while a fullscreen game, video, or presentation is active.
- **Native cursor fallback** — over higher-privilege or opaque windows (Task Manager, UAC, elevated overlays) the mod restores the native cursor so it never vanishes.

## Requirements

- Windows 10 or Windows 11 (64-bit)
- [Windhawk](https://windhawk.net) 1.5 or newer
- Any GPU/DWM-composited desktop (DWM is used for frame pacing)

No external dependencies, no DLLs to drop anywhere — the whole mod is a single C++ source file compiled and injected by Windhawk.

## Installation

This mod is source-only, so it is compiled locally by Windhawk:

1. Install **Windhawk** from <https://windhawk.net> and let it finish its first-run setup.
2. Open Windhawk → **Home** → **Create new mod**.
3. In the **Mod source** tab, replace the template with the entire contents of [`Animated Dynamic Cursor.cpp`](Animated%20Dynamic%20Cursor.cpp).
4. Click **Compile mod**. The header block (`@id`, `@name`, `@include explorer.exe`, `@compilerOptions`) is picked up automatically — no manual linker or process configuration is needed.
5. Go to **Mods**, find **Animated Dynamic Cursor**, and enable it.
6. Move the mouse. The pointer should now swing and squash. Tune the sliders under the mod's **Settings** tab.

To update later, paste the new source into the same mod and recompile — settings are preserved by name.

## Settings

| Setting | Default | What it does |
|---|---|---|
| Physics strength (%) | `100` | How strongly mouse movement and acceleration swing the cursor body. `0` disables swinging. |
| Inertia / mass (%) | `400` | Moment of inertia of the cursor body. Higher feels heavier and lazier, lower feels snappier. |
| Spring stiffness (%) | `120` | How fast the cursor snaps back upright. |
| Damping (%) | `16` | Damping ratio. `10` is very bouncy, `100` is critically damped (smooth, no wobble). |
| Maximum swing angle (degrees) | `180` | Clamps the swing angle. `180` or more allows the cursor to spin freely. |
| Screen edge bounce intensity (%) | `50` | Strength of the rebound bump, squash, and scrape effects at monitor edges. `0` disables them. |
| Click recoil intensity (%) | `100` | Strength of the squash and kick on mouse clicks. `0` disables it. |
| Squash and stretch amount (%) | `100` | Velocity-based stretching along the movement direction. `0` disables it. |
| Scroll wheel nudge (%) | `200` | Strength of the wobble when the mouse wheel is turned. `0` disables it. |
| Motion blur | `on` | Adds smooth directional and rotational motion blur when the cursor moves or spins quickly. |
| Motion blur intensity (%) | `100` | Length and strength of the motion blur trail (`0`–`300`). |
| Target FPS (`0` = match display refresh) | `0` | `0` syncs to the display refresh rate through DWM. Otherwise a fixed rate from 30 to 360. |
| Pause in fullscreen apps and games | `on` | Hides the overlay and shows the native cursor while a fullscreen game, video, or presentation is active. |
| Special cursor animations | `on` | Unique animations for resize arrows, hand pointers, crosshairs, forbidden cursors, and cursor switches. |
| Busy cursor spin effect | `off` | Nudges and spins the cursor like a fidget spinner when Windows is busy (Wait / AppStarting). Off by default. |
| Cursor switch pop & stretch intensity (%) | `50` | Strength of the floaty, stretchy pop when the cursor changes shape (`0`–`300`). `0` disables it. |
| Cursor switch float height (%) | `100` | How much the cursor floats upward when switching shapes (`0`–`300`). `0` keeps it flat. |
| Cursor switch animation speed (%) | `100` | How fast the switch animation plays (`30`–`250`). Lower is slower and floatier, higher is snappier. |
| Subtle mode for text and resize cursors | `off` | Reduces physics and animations on I-beam and resize cursors so text selection and window resizing feel calm. |
| Subtle mode animation reduction (%) | `90` | How much to reduce animations in subtle mode (`0`–`100`). `100` stops them completely. |

## How it works

The mod runs inside `explorer.exe` and spawns two threads:

- **Input thread** — installs a `WH_MOUSE_LL` hook *and* registers Raw Input (`RIDEV_INPUTSINK`) on a hidden message window. Both sources feed a lock-free SPSC ring buffer of button/wheel events, with a 35 ms deduplication window so a single physical click never fires twice. If the low-level hook is silently dropped by the system (it can be), the Raw Input path detects the miss and reinstalls the hook automatically. Power resume and WTS session unlock also re-arm both.
- **Render thread** — owns an overlay window created with `CreateWindowInBand` in the highest band that will accept it (falling back to a normal topmost layered popup), plus a `MagInitialize` / `MagShowSystemCursor(FALSE)` pair to hide the native pointer while the overlay is live.

Each frame the engine:

1. Reads the real cursor position with `GetCursorPos`, computes velocity and acceleration, and drives a fixed-step (480 Hz) spring–damper integrator for the swing angle, click squash, wall squash, edge bump, and cursor-switch pop.
2. Identifies the current cursor via `GetCursorInfo` and looks it up in a per-`HCURSOR` image cache. New cursors are captured by drawing the icon twice — once over black, once over white — with `DrawIconEx`; the per-pixel difference reconstructs the alpha channel, and inverted (XOR) cursor regions are detected and outlined. Cursors that don't survive that path are captured directly from the `ICONINFO` color and mask bitmaps. Animated cursors (`.ani`) are captured frame by frame, capped at 15 ms so switching never hitches.
3. Rasterizes the transformed sprite with bilinear sampling of premultiplied ARGB, optionally accumulating up to 64 motion-blur sub-samples along the frame's motion arc.
4. Blits to a 32-bit DIB section and presents it with `UpdateLayeredWindow` at the exact hotspot offset, then waits on `DwmFlush` (or a high-resolution waitable timer when a fixed FPS is set).

A watchdog covers the failure modes: if the overlay stops presenting, the cursor goes blank, or the native cursor is restored underneath, the engine enters a short cooldown, restores the system cursor, and re-initializes. On unload the native cursor is always restored, including from an emergency path if the render thread refuses to stop.

## Troubleshooting

- **Cursor reverts to native over Task Manager or elevated overlays** — expected. If a higher-privilege opaque window sits above the overlay band, the mod restores the native cursor while hovering it so your cursor never vanishes.
- **No cursor after an unexpected crash** — disable and re-enable the mod, or restart `explorer.exe`. The native cursor is always restored on unload/exit.
- **Mod doesn't appear to do anything** — make sure it is enabled in Windhawk and that Windhawk itself is running; the mod targets `explorer.exe`, so log out/in (or restart Explorer) if it was enabled after boot.
- **Fullscreen games** — keep *Pause in fullscreen apps and games* enabled; exclusive-fullscreen and anti-cheat protected games are not a supported overlay target.
- **Cursor feels sluggish** — lower *Inertia / mass* and raise *Spring stiffness*, or lower *Physics strength*.

## Repository layout

```
Animated Dynamic Cursor.cpp   # the entire mod (Windhawk header, settings, readme, code)
README.md                     # this file
LICENSE                       # MIT
assets/demo.gif               # catalog demo (trimmed)
assets/demo.mp4               # full demo clip
```

## Credits

Written by [Deepma1ya](https://github.com/Deepma1ya), with AI assistance from
Claude (Anthropic), Gemini (Google) and DeepSeek. The same disclosure is filled
in on the Windhawk catalog pull request.

The demo recording uses the [Windows 11 Tail Cursor
Concept](https://www.deviantart.com/jepricreations/art/Windows-11-Tail-Cursor-Concept-Free-962242647)
by [jepriCreations](https://www.deviantart.com/jepricreations), licensed
[CC BY-NC-ND 3.0](https://creativecommons.org/licenses/by-nc-nd/3.0/). The
cursor art is not bundled with the mod — the mod mirrors whatever cursor Windows
is currently showing, so it works with any cursor set.

## License

MIT — see [LICENSE](LICENSE).
