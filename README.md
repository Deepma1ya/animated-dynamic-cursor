# Animated Dynamic Cursor

A [Windhawk](https://windhawk.net) mod that turns the Windows mouse pointer into a physically simulated, animated cursor — it swings, wobbles, squashes, stretches, and bounces around its own hotspot while staying **100% accurate for clicking, dragging, and precision work**.

The tip (hotspot) of the cursor is always locked 1:1 to the real cursor position. Only the body of the cursor moves.

| | |
|---|---|
| **Mod ID** | `animated-dynamic-cursor` |
| **Version** | 1.9.1 |
| **Author** | [Deepma1ya](https://github.com/Deepma1ya) |
| **Target** | `windhawk.exe` (tool mod) + `explorer.exe` (band window host) — Windows 10 / 11 |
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
- **Flicker-free with apps that swap cursors** — the mirrored cursor is identified by its pixels, not its handle, and debounced. Apps such as Paint that re-create or briefly flip the cursor while you draw no longer make it flicker, and brief hidden / blank / covered moments never flash the native cursor.
- **Shake to find** (off by default) — wiggle the mouse quickly back and forth and the cursor springs up to a big size so you can spot it, then eases back down. The hotspot never moves, and the gesture is ignored while any mouse button is held.
- **Jelly stop** — stopping abruptly after a fast flick makes the cursor squash along its direction of travel and wobble back like jelly.
- **Press depth & double-click pulse** — the cursor sinks slightly while a button is held and springs back on release; a quick second click adds an extra punch.
- **Smooth shape transitions** — changing cursor shapes cross-fades the old picture into the new one instead of swapping instantly.
- **Appear animation** — when the cursor comes back after being hidden (for example while typing) or when the mod starts, it pops in with a soft fade and a small bounce.
- **Low-power idle** — while the cursor is perfectly still the render loop blocks on an event and wakes instantly on any mouse input. A slow timeout (about 7 checks per second) only catches cursor shape changes that happen without movement.
- **Isolated from Explorer** — the physics, drawing, and hooks run in a dedicated `windhawk.exe` tool process, so a fault in the mod cannot take `explorer.exe` down with it.
- **Fullscreen aware** — the overlay hides and the native cursor returns while a fullscreen game, video, or presentation is active.
- **Native cursor fallback** — over higher-privilege or opaque windows (Task Manager, UAC, elevated overlays) the mod restores the native cursor so it never vanishes.

## Requirements

- Windows 10 or Windows 11 (64-bit)
- [Windhawk](https://windhawk.net) 1.6.1 or newer — the oldest version the Windhawk catalog compiles against, and the one that ships the tool-mod callbacks this mod uses
- Any GPU/DWM-composited desktop (DWM is used for frame pacing)

No external dependencies, no DLLs to drop anywhere — the whole mod is a single C++ source file compiled by Windhawk into its own tool process.

## Installation

This mod is source-only, so it is compiled locally by Windhawk:

1. Install **Windhawk** from <https://windhawk.net> and let it finish its first-run setup.
2. Open Windhawk → **Home** → **Create new mod**.
3. In the **Mod source** tab, replace the template with the entire contents of [`Animated Dynamic Cursor.cpp`](Animated%20Dynamic%20Cursor.cpp).
4. Click **Compile mod**. The header block (`@id`, `@name`, `@include windhawk.exe`, `@include explorer.exe`, `@compilerOptions`) is picked up automatically — no manual linker or process configuration is needed.
5. Go to **Mods**, find **Animated Dynamic Cursor**, and enable it.
6. Move the mouse. The pointer should now swing and squash. Tune the sliders under the mod's **Settings** tab.

To update later, paste the new source into the same mod and recompile — settings are preserved by name.

## Settings

| Setting | Default | What it does |
|---|---|---|
| Physics strength (%) | `100` | How strongly mouse movement and acceleration swing the cursor body. `0` disables swinging. |
| Inertia / mass (%) | `400` | Moment of inertia of the cursor body. Higher feels heavier and lazier, lower feels snappier. |
| Spring stiffness (%) | `150` | How fast the cursor snaps back upright. |
| Damping (%) | `55` | Damping ratio. `10` is very bouncy, `100` is critically damped (smooth, no wobble). |
| Maximum swing angle (degrees) | `180` | Clamps the swing angle. `180` or more allows the cursor to spin freely. |
| Screen edge bounce intensity (%) | `50` | Strength of the rebound bump, squash, and scrape effects at monitor edges. `0` disables them. |
| Click recoil intensity (%) | `100` | Strength of the squash and kick on mouse clicks. `0` disables it. |
| Squash and stretch amount (%) | `100` | Velocity-based stretching along the movement direction. `0` disables it. |
| Scroll wheel nudge (%) | `150` | Strength of the wobble when the mouse wheel is turned. `0` disables it. |
| Motion blur | `on` | Adds smooth directional and rotational motion blur when the cursor moves or spins quickly. |
| Motion blur intensity (%) | `100` | Length and strength of the motion blur trail (`0`–`300`). |
| Target FPS (`0` = match display refresh) | `0` | `0` syncs to the display refresh rate through DWM. Otherwise a fixed rate from 30 to 360. |
| Pause in fullscreen apps and games | `on` | Hides the overlay and shows the native cursor while a fullscreen game, video, or presentation is active. |
| Special cursor animations | `on` | Unique animations for resize arrows, hand pointers, crosshairs, forbidden cursors, and cursor switches. |
| Busy cursor spin effect | `off` | Nudges and spins the cursor like a fidget spinner when Windows is busy (Wait / AppStarting). Off by default. |
| Cursor switch pop & stretch intensity (%) | `50` | Strength of the floaty, stretchy pop when the cursor changes shape (`0`–`300`). `0` disables it. |
| Cursor switch float height (%) | `100` | How much the cursor floats upward when switching shapes (`0`–`300`). `0` keeps it flat. |
| Cursor switch animation speed (%) | `100` | How fast the switch animation plays (`30`–`250`). Lower is slower and floatier, higher is snappier. |
| Smooth shape transitions | `on` | Cross-fades the old cursor picture into the new one when the shape changes instead of swapping instantly. |
| Appear animation | `on` | The cursor pops in with a soft fade and a small bounce when it comes back after being hidden (for example while typing) and when the mod starts. |
| Press depth (%) | `100` | How much the cursor sinks while a mouse button is held, springing back on release. `0` disables it. |
| Jelly stop (%) | `100` | Elastic squash-and-wobble when you stop the cursor abruptly after a fast flick (`0`–`300`). `0` disables it. |
| Shake to find | `off` | Quickly wiggling the mouse back and forth temporarily enlarges the cursor so it is easy to spot. The hotspot never moves. |
| Shake to find size (%) | `250` | How large the cursor grows while shaking (`150`–`400`). Very large cursors are limited automatically to fit the overlay. |
| Subtle mode for text and resize cursors | `off` | Reduces physics and animations on I-beam and resize cursors so text selection and window resizing feel calm. |
| Subtle mode animation reduction (%) | `90` | How much to reduce animations in subtle mode (`0`–`100`). `100` stops them completely. |
| Stabilize flickering cursors | `on` | Ignores cursor changes shorter than a couple of frames (apps like Paint swap cursors rapidly while drawing) and keeps the overlay steady through brief hidden, blank or covered moments instead of flashing the native cursor. Turn off to follow every change instantly. |
| Low-power idle mode | `on` | While the cursor is perfectly still the render loop sleeps until mouse input arrives (with a slow timeout to catch shape changes). Any mouse movement, click or scroll wakes it instantly. |

## How it works

The mod is a Windhawk **tool mod**. Almost everything runs in a dedicated
`windhawk.exe` process — the low-level mouse hook, Raw Input, the Magnification
API, and the physics / drawing loop — so nothing in the mod can hang or crash
`explorer.exe`. The only job left to `explorer.exe` is creating a window inside
the UIAccess band (above Start, Search and the notification center), because that
band is only reachable from a process that already runs there.

**Inside `explorer.exe`** the mod creates one `WS_EX_LAYERED | WS_EX_TRANSPARENT`
window with `CreateWindowInBand`, in the highest band that accepts it, and pumps
its messages. It never draws. The tool process finds that window by class name,
posts its own process id to it, and the band window then watches that process so
it disappears when the tool process does. If the window is missing — the band
call was refused, or the tool process started first — the tool process falls back
to its own topmost layered popup.

**Inside the tool process** there are two threads:

- **Input thread** — installs a `WH_MOUSE_LL` hook *and* registers Raw Input (`RIDEV_INPUTSINK`) on a hidden message window. Both sources feed a lock-free SPSC ring buffer of button/wheel events, with a 35 ms deduplication window so a single physical click never fires twice. If the low-level hook is silently dropped by the system (it can be), the Raw Input path detects the miss and reinstalls the hook automatically. Power resume and WTS session unlock also re-arm both. The first event after an idle period signals the render thread's wake event.
- **Render thread** — owns the drawing surface and a `MagInitialize` / `MagShowSystemCursor(FALSE)` pair that hides the native pointer while the overlay is live.

Each frame the engine:

1. Reads the real cursor position with `GetCursorPos`, computes velocity and acceleration, and drives a fixed-step (480 Hz) spring–damper integrator for the swing angle, click squash, wall squash, edge bump, and cursor-switch pop.
2. Identifies the current cursor by hashing its pixels and hotspot, not its handle, so apps that re-create the same cursor every frame do not cause flicker. New cursors are captured by drawing the icon twice — once over black, once over white — with `DrawIconEx`; the per-pixel difference reconstructs the alpha channel, and inverted (XOR) cursor regions are detected and outlined. Cursors that don't survive that path are captured directly from the `ICONINFO` color and mask bitmaps. Animated cursors (`.ani`) are captured frame by frame, capped at 15 ms so switching never hitches.
3. Rasterizes the transformed sprite with bilinear sampling of premultiplied ARGB, optionally accumulating up to 64 motion-blur sub-samples along the frame's motion arc.
4. Blits to a 32-bit DIB section and presents it with `UpdateLayeredWindow` at the exact hotspot offset, then waits on `DwmFlush` (or a high-resolution waitable timer when a fixed FPS is set).

When the cursor is perfectly still the loop blocks on `MsgWaitForMultipleObjectsEx`
against a stop event and the wake event, with a 150 ms timeout so a shape change
that happens without movement is still picked up. That is the low-power idle
path — no polling, no raised timer resolution.

A watchdog covers the failure modes: if the overlay stops presenting, the cursor goes blank, or the native cursor is restored underneath, the engine enters a short cooldown, restores the system cursor, and re-initializes. On unload the tool process signals its stop event, restores the native cursor, and joins both threads with `INFINITE` — there is no terminate-and-pray path, and no timer-resolution change is left behind.

## Troubleshooting

- **Cursor reverts to native over Task Manager or elevated overlays** — expected. If a higher-privilege opaque window sits above the overlay band, the mod restores the native cursor while hovering it so your cursor never vanishes.
- **Animation stops after the mod's process was ended** — the mod runs in its own `windhawk.exe -tool-mod` process. If that process is crashed or ended from Task Manager, Windows gives you the normal pointer back, but nothing restarts the animation. Disable and re-enable the mod in Windhawk to start it again.
- **Other cursor mods** — this mod includes its own motion blur and shake-to-find. Do not run it together with Cursor Motion Blur, Pointer Afterimage Motion Blur, Shake to Find Cursor or the macOS magnifying cursor mod: two mods hiding the native pointer and drawing their own will fight each other.
- **Cursor hides behind Start, Search or the notification center** — the UIAccess band window could not be created in `explorer.exe` (it is refused if Explorer started before Windhawk injected, or if the mod was enabled after boot). The mod falls back to its own topmost window, which sits below those surfaces. Log out and back in to get the band window back.
- **Mod doesn't appear to do anything** — make sure it is enabled in Windhawk and that Windhawk itself is running. The mod is a tool mod, so it needs a `windhawk.exe` process of its own; if you enabled it right after boot, log out and back in so both the tool process and the Explorer-side band window come up together.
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
