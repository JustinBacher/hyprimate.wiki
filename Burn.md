# 🔥 Burn

> [!NOTE]
> **Work in progress** — Burn is actively being developed; its visuals and settings may change. *Preview coming soon.*

<!-- BEGIN GENERATED PERFORMANCE -->
<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/burn-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/burn-light.svg">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/burn-light.svg" width="360" height="236" alt="Burn performance profile at 1080p 60 Hz: CPU +4% frame budget (+10 MB RAM), GPU +1% frame budget (+70 MB VRAM). At 4K: CPU +9%, GPU +4% (+173 MB VRAM). Conditions: Resolution-sensitive, Quality-sensitive, Window-size-sensitive.">
</picture>
</p>
<p align="center"><sub>Avg. percent increase over base compositor. Only takes effect during animations. · <a href="Performance-Methodology">Methodology</a></sub></p>
<!-- END GENERATED PERFORMANCE -->

Windows burn into view through a scorching opening in your wallpaper, leave a smoldering trail of singed, peeling paper behind them as you drag them across the desktop (which cools and heals itself without touching your wallpaper file), and ignite, curl, and crumble into glowing embers and falling ash when closed.

---

## Quick Setup

Burn a window in place while wind carries detached ash and embers toward the upper right:

```lua
hl.config({
    decoration = { wobble = { enabled = false } },
    plugin = {
        hyprimate = {
            window = {
                style = "burn",
                options = {
                    burn = {
                        wind_direction = 315,
                        wind_strength = 240,
                    },
                },
                close = {
                    options = {
                        burn = {
                            closing_style = "consume",
                            debris_direction = "wind",
                            duration = 1600,
                        },
                    },
                },
            },
        },
    },
})
```

---

## How Burn Works & Tips

* **Consume vs. Curl on close:** Under `window.close.options.burn`, `closing_style = "consume"` burns the window away in place, while `"curl"` (default) locally bends and curls the burning edges along the fire front (controlled by `curl_intensity`).
* **Wind & debris:** `wind_direction` (degrees clockwise from right: `90` = down, `270` = up) and `wind_strength` steer detached ash and embers—never where the fire ignites. Set `debris_direction` to `"natural"`, `"fall"`, `"rise"`, or `"wind"`.
* **Self-healing wallpaper scorches:** Dragging a window leaves charred, peeling holes in the rendered wallpaper underneath windows (your actual wallpaper file is never modified). `scorch_lifetime` controls how long fresh scorches cool before healing begins, and `healing_duration` controls how long recovery takes. Neither prolongs the window's lifetime.
* **Paper-only look while moving:** Set `window.movement.options.burn.smoke_density = 0` and `window.options.burn.ember_density = 0` to see just the singed tearing paper and flakes.
* **Privacy & compatibility:** Fullscreen windows and fadeouts Hyprland cannot supply cleanly (such as backdrop-blurred fadeouts) remain on Hyprland's native path. Detached closing debris stays clipped to its originating monitor.

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Shared by moving, opening and closing: `window.options.burn`. To change a value for one animation only, set it under `window.open.options.burn` or `window.close.options.burn`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `duration` | opening `1000`, closing `1500` | ≥ 0 | **Opening:** Sets how long the opening takes to burn a hole that reveals the window, in milliseconds. Zero skips the plugin transition.<br>**Closing:** Sets how long the closing window takes to burn away, in milliseconds. Detached pieces cool separately; zero skips the plugin transition. |
| `version` | `1` | 1–2 | Selects the Burn effect: 1 is the original, and 2 is the newer version, which simulates the fire, torn paper and debris on the GPU. |
| `fire.color` | `0x00000000` | `0xAARRGGBB` | Tints Burn flames, embers and the wallpaper trail. Use #0088ff for blue. Alpha controls tint strength; zero keeps the original orange fire. |
| `fire.distance` | `0` | 0–4000 | Sets how far behind a moving window its fire lasts, in pixels. The char and embers end with it. Zero lets the fire burn out by itself. Burn version 2 only. |
| `fire.size` | `1` | 0–3 | Changes how high the flames plume and how many embers they throw. Zero removes both. Burn version 2 only. |
| `fire.lifetime` | `0` | 0–5 | Sets the burn duration in seconds for the paper edge left by a move or resize. Zero uses automatic timing. Fire distance still limits the visible trail. Burn version 2 only. |
| `finish` | `"ember"` | `ember`, `scorch`, `erradicate` | Sets how the wallpaper is left after the window burns: ember leaves char and cracks, scorch preserves the print, and erradicate leaves literal black holes. |
| `char.color` | `0x00000000` | `0xAARRGGBB` | Tints the burnt, charred surface the fire leaves. Alpha controls tint strength; zero keeps the original brown and gray. Burn version 2 only. |
| `char.opacity` | `1` | 0–1 | Changes how solid the burnt, charred surface looks. Zero hides it and leaves only the flames, embers and flying pieces. Burn version 2 only. |
| `char.lifetime` | `0` | 0–5 | Sets how long the char stays visible after the burning ends, including its fade, in seconds. Zero keeps the automatic timing. Burn version 2 only. |
| `variation` | `0.7` | 0–1 | Changes how unevenly the fire spreads across the window. |
| `fragment_density` | `0.55` | 0–1 | Changes how many pieces break away from the burning window or wallpaper. Zero stops the pieces. |
| `ember_density` | `0.65` | 0–1 | Changes how many glowing embers appear. Zero turns them off. |
| `wind_direction` | `0` | 0–360 | Changes the direction wind carries ash and debris, in degrees clockwise from the right. 90 points down and 270 points up; wind does not steer the fire. |
| `wind_strength` | `100` | 0–1000 | Changes wind speed in pixels per second, affecting ash and debris but not the fire's path. Light ash follows the wind more readily than paper; zero stops the wind. |
| `gravity_strength` | `300` | 0–1800 | Changes how quickly debris accelerates downward, in pixels per second squared. At zero, gravity does not pull it down. |
| `scorch_lifetime` | `1.4` | 0–10 | Sets how long a fresh scorch on the wallpaper cools before it begins to heal, in seconds. |
| `healing_duration` | `1.8` | 0.1–10 | Sets how long the scorched wallpaper takes to recover after cooling, in seconds. The wallpaper file is not changed. |

**Closing only** (`window.close.options.burn`)

| Setting | Default | Values | What it does |
|---|---|---|---|
| `closing_style` | `"curl"` | `consume`, `curl` | Changes how the closing window burns: `consume` burns it in place, while `curl` also bends its edges and exposed paper. |
| `debris_direction` | `"natural"` | `natural`, `fall`, `rise`, `wind` | Changes where closing debris travels: `natural` follows forces on each piece, `fall` goes down, `rise` goes up, and `wind` follows the wind. This does not steer the fire. |
| `curl_intensity` | `0.8` | 0–1 | Changes how strongly the burning edges bend when the closing style is `curl`. |

**While moving only** (`window.movement.options.burn`)

| Setting | Default | Values | What it does |
|---|---|---|---|
| `smoke_density` | `0.22` | 0–1 | Changes how much smoke rises from wallpaper newly scorched by a moving window. Zero removes the smoke but leaves the damage and falling pieces visible. |
<!-- END GENERATED OPTIONS -->
