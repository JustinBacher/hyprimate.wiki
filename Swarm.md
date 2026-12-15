# 🕷️ Swarm

> **Window style** · Open, move, and close

<!-- BEGIN GENERATED PERFORMANCE -->
<p align="center">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/previews/swarm.webp" width="420" height="236" alt="Swarm animation preview">&nbsp;&nbsp;<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/swarm-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/swarm-light.svg">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/swarm-light.svg" width="360" height="236" alt="Swarm performance profile at 1080p 60 Hz: CPU +15% frame budget (+4 MB RAM), GPU +3% frame budget (+95 MB VRAM). At 4K: CPU +22%, GPU +4% (+338 MB VRAM). Conditions: Resolution-sensitive, Quality-sensitive.">
</picture>
</p>
<p align="center"><sub>Avg. percent increase over base compositor. Only takes effect during animations. · <a href="Performance-Methodology">Methodology</a></sub></p>
<!-- END GENERATED PERFORMANCE -->

Hundreds of tiny creatures carry your window onto the screen piece by piece, break formation and scatter to follow you while dragging, and scurry off with the fragments when you close it.

---

## Quick Setup

Pick from the bundled sprites—`"spider"` (default), `"cat"`, or `"bird"`—or point `sprite` at your own custom PNG sprite sheet:

```lua
hl.config({
    decoration = { wobble = { enabled = false } },
    plugin = {
        hyprimate = {
            window = {
                style = "swarm",
                options = {
                    swarm = {
                        sprite = "cat",
                        count = 160,
                        speed = 1600,
                    },
                },
            },
        },
    },
})
```

---

## Tips

* **Bring your own creatures:** Pass any PNG file path to `sprite`. The image must be a **4-column × 2-row** sprite sheet with transparency shaping each frame.
* **Natural timing by default:** Leaving `duration` unset lets the creatures travel at their natural `speed`. Set `duration` (in milliseconds) to force a fixed open or close time.
* **Holding still while dragging:** Creatures keep milling about while you pause a drag; set `wander = 0` if you want them to hold steady until you move again.
* **Multi-edge arrivals:** A lone window on a workspace enters/leaves through `lone_window_sides` (a comma-separated list like `"top,left"`, or `"all"`). Tiled windows use free edges facing away from neighbors, and floating windows use the nearest monitor edge.
* **Fewer creatures = bigger pieces:** Lowering `count` makes each creature haul a visibly larger chunk of the window.

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Shared by moving, opening and closing: `window.options.swarm`. To change a value for one animation only, set it under `window.open.options.swarm`, `window.close.options.swarm` or `window.movement.options.swarm`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `duration` | automatic | ≥ 0 | **Opening:** Changes how long the swarm takes to arrive and form the window, in milliseconds.<br>**Closing:** Changes how long the swarm takes to break up and leave the window, in milliseconds. |
| `lone_window_sides` | `"all"` | comma-separated list of: `top`, `bottom`, `left`, `right`; `all` selects every one | **Opening:** Chooses the screen sides creatures enter from for the first window on a workspace. Later windows use the side where they appear.<br>**Closing:** Chooses the screen sides creatures leave through for the last window on a workspace. Other windows use the side where they sit. |
| `sprite` | `"spider"` | text | Changes the creatures that carry the window. Use a sprite name from the sprites directory, with or without .png, or a PNG path; the image must have four columns and two rows of frames, with transparency shaping each creature. |
| `count` | `250` | 1–400 | Changes how many creatures carry each window. Fewer creatures carry larger pieces. |
| `speed` | `1400` | 100–6000 | Changes how fast the creatures travel, in pixels per second. |
| `stagger` | `0.6` | 0–3 | Spreads the creatures' arrivals or departures over this many seconds in random order. Moving a window releases them over half that time; zero makes them move together. |
| `cohesion` | `0.5` | 0–1 | Changes how closely nearby creatures travel together. Zero lets each find its own way. |
| `separation` | `0.5` | 0–1 | Changes how much creatures avoid and bump into each other. Zero lets them pass through each other. |
| `agility` | `0.5` | 0–1 | Changes how quickly creatures accelerate and turn. Higher values keep them together during faster movement; lower values let them spread out and trail farther behind. |
| `settling` | `0.5` | 0–1 | Changes how quickly creatures regroup and merge back into the window. Lower values make them mill about longer. |
| `wander` | `0.5` | 0–1 | Changes how much creatures wander and hesitate on their way. Zero makes them follow their routes steadily. |
| `variation` | `0.5` | 0–1 | Changes how much creatures differ in speed, grip and curved paths. Zero makes them travel straight and alike. |
<!-- END GENERATED OPTIONS -->
