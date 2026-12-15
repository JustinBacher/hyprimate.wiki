# 🪐 Planet Hop

> [!NOTE]
> **Work in progress** — Planet Hop is actively being developed; its visuals and settings may change.

<!-- BEGIN GENERATED PERFORMANCE -->
<p align="center">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/previews/planet-hop.webp" width="420" height="236" alt="Planet Hop animation preview">&nbsp;&nbsp;<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/planet-hop-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/planet-hop-light.svg">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/planet-hop-light.svg" width="360" height="236" alt="Planet Hop performance profile at 1080p 60 Hz: CPU +6% frame budget (&lt;1 MB RAM), GPU +3% frame budget (+119 MB VRAM). At 4K: CPU +14%, GPU +10% (+475 MB VRAM). Conditions: Resolution-sensitive, Quality-sensitive, Capture pass.">
</picture>
</p>
<p align="center"><sub>Avg. percent increase over base compositor. Only takes effect during animations. · <a href="Performance-Methodology">Methodology</a></sub></p>
<!-- END GENERATED PERFORMANCE -->

Every workspace wraps onto its own 3D planet—complete with drifting clouds, atmospheric glow, directional lighting, surface relief, and a starfield—and switching workspaces flies the camera from world to world before flattening seamlessly back into your desktop.

---

## Quick Setup

Load Hyprimate before setting plugin options. You can even declare a private spring curve for Planet Hop:

```lua
local planet_hop = hl.plugin.planet_hop
planet_hop.curve("orbit", { type = "spring", mass = 1, stiffness = 70, damping = 10 })

hl.config({
    plugin = {
        hyprimate = {
            workspace = {
                enabled = true,
                style = "planet_hop",
                options = {
                    planet_hop = {
                        duration = 800,
                        curve = "orbit",
                        window_mode = "surface",
                        overlay_mode = "fade",
                        planet_layout = "solar_system",
                    },
                },
            },
        },
    },
})
```

---

## Planet Layouts

Choose which workspaces populate the sky with `planet_layout`:

| Layout | What appears |
| --- | --- |
| `focused` *(default)* | Only the source and destination workspaces—a clean direct flight between two worlds |
| `monitor` | Every workspace on the current monitor, including inactive ones |
| `all` | Every workspace across all monitors, placed by logical monitor layout with depth separation |
| `solar_system` | Every workspace arranged on a 3D spiral with a sweeping curved camera flight |

Inactive worlds use lightweight GPU thumbnails rendered progressively so real workspaces (never empty placeholders) populate the sky.

---

## Tips

* **Floating windows & HUD bars:** Try `window_mode = "floating"` with `elevation` to hover windows above the planet surface, and `overlay_mode = "hud"` to keep Waybar/panels screen-aligned instead of fading or curving onto the planet.
* **Custom spring or Bézier curves:** `curve` accepts any `hl.curve` name (use `spring:name` to force a native spring) or a private spring declared via `hl.plugin.planet_hop.curve(...)`. Planet Hop fits the spring's rising response cleanly to your `duration` so the camera lands without bouncing past the destination.
* **Custom planetary terrain (`depth_source`):** Supply a path to a grayscale PNG (up to 4096×4096, 16 MiB) for real raised/recessed elevation on your planets—otherwise Hyprimate generates subtle procedural relief.
* **Performance knob:** Set `sampling_quality = 0` or `1` to reduce surface detail and sampling cost without turning off stars, clouds, lighting, or atmosphere. Each environmental effect can also be toggled individually.
* **Privacy & interruptions:** Reversing mid-flight preserves momentum smoothly, and jumping to a third workspace queues the next leg. Locked sessions and `no_screen_share` content stay under Hyprland's native control.
* **Migrating an older config:** Convert second-based durations to milliseconds (`0.8` → `800`), replace old `linear`/`dynamic` `planet_layout` values with `focused`, and remove `backend`, `skip_duration_mode`, `distance_scale`, `max_duration`, and `adaptive_boundary`.

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Lua table: `workspace.options.planet_hop`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `window_mode` | `"surface"` | `surface`, `floating`, `fade` | Changes how windows travel: `surface` places them on the planet, `floating` lifts them above it, and `fade` fades them during the hop. Floating windows are only supported with the `monitor`, `all`, and `solar_system` layouts. |
| `overlay_mode` | `"fade"` | `world`, `hud`, `fade` | Changes how bars and overlays appear: `world` places them in the scene, `hud` keeps them aligned with the screen, and `fade` fades them during the hop. |
| `planet_layout` | `"focused"` | `focused`, `monitor`, `all`, `solar_system` | Chooses which workspaces appear as planets: `focused` shows only the start and destination, `monitor` shows every workspace on this monitor, `all` shows every workspace on every monitor, and `solar_system` shows them all arranged like a solar system. |
| `duration` | `800` | ≥ 0 | Sets the total journey time in milliseconds, even when skipping workspaces. Zero skips the animation. |
| `curve` | `"linear"` | text | Changes the pace of the journey using an animation curve name, as defined with hl.curve, or a Planet Hop spring name. |
| `live_boundary` | `0.22` | 0.08–0.35 | Changes how much of the beginning and end of the journey shows refreshed workspace content. Higher values keep it live for longer near each endpoint. |
| `sampling_quality` | `2` | 0–2 | Changes the smoothness and detail of the planets. Lower values reduce rendering work without turning off the individual visual effects. |
| `planet_size` | `1` | 0.1–4 | Changes the apparent size of the planets. |
| `planet_separation` | `4` | 1–20 | Changes the distance between planets, measured in planet radii. |
| `solar_vertical_spread` | `0.65` | 0–2 | Changes how far apart the planets are spread vertically in the `solar_system` layout. |
| `solar_background_scale` | `0.75` | 0.25–1 | Changes the size of other workspace planets relative to the departure and destination planets in `monitor`, `all`, and `solar_system` layouts. |
| `planet_coverage` | `0.7` | 0.1–1 | Changes how much of the planet front is occupied by the center of the desktop. Higher values give the center more room while the desktop edges still reach the planet edge. |
| `indirect_brightness` | `0.18` | 0–1 | Changes the ambient brightness of the planet. |
| `elevation` | `0.2` | 0–1 | Changes how high floating windows and world overlays sit above the planet. |
| `fade` | `0.2` | 0–1 | Changes how much of the hop is spent fading windows and overlays when their fade modes are selected. |
| `rotation_enabled` | `true` | `true`, `false` | Turns planet rotation during the hop on or off. |
| `rotation_limit` | `0.35` | 0–3.14 | Limits how far the planet can rotate, in radians. |
| `stars_enabled` | `true` | `true`, `false` | Shows or hides the background stars. |
| `star_density` | `0.5` | 0–1 | Changes how many stars appear in the background. |
| `star_parallax` | `1` | 0–2 | Changes how much background stars appear to move as the viewpoint travels. |
| `atmosphere_enabled` | `true` | `true`, `false` | Shows or hides the glow around the planet. |
| `atmosphere_intensity` | `0.3` | 0–1 | Changes the brightness of the glow around the planet. |
| `atmosphere_thickness` | `0.035` | 0–1 | Changes the thickness of the glow around the planet relative to its radius. |
| `lighting_enabled` | `true` | `true`, `false` | Turns directional lighting on the planet on or off. |
| `light_direction_x` | `-0.6` | -1–1 | Changes the horizontal direction of the light shining on the planet. |
| `light_direction_y` | `-0.3` | -1–1 | Changes the vertical direction of the light shining on the planet. |
| `light_direction_z` | `1` | -1–1 | Changes the front-to-back direction of the light shining on the planet. |
| `night_brightness` | `0.45` | 0–1 | Changes the brightness of the unlit side of the planet. |
| `clouds_enabled` | `true` | `true`, `false` | Shows or hides clouds over the planet. |
| `cloud_coverage` | `0.45` | 0–1 | Changes how much of the planet is covered by clouds. |
| `cloud_opacity` | `0.18` | 0–1 | Changes how solid or transparent the clouds look. |
| `cloud_speed` | `0.025` | 0–1 | Changes the speed of cloud drift in radians per second. |
| `depth_enabled` | `true` | `true`, `false` | Turns the raised and recessed appearance of the planet surface on or off. |
| `depth_strength` | `0.018` | 0–0.5 | Changes how raised or recessed the planet surface looks, relative to the planet radius. At zero the surface has no relief. |
| `depth_source` | `""` | text | Selects a grayscale PNG image to give the planet surface raised and recessed areas. An empty path or unusable image uses generated relief; images are limited to 4096 pixels per side and 16 MiB. |
<!-- END GENERATED OPTIONS -->
