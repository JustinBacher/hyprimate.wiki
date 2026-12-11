# 💧 Liquid

> [!NOTE]
> **Default window style** · Open, move, and close

<!-- BEGIN GENERATED PERFORMANCE -->
<p align="center">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/previews/liquid.webp" width="420" height="236" alt="Liquid animation preview">&nbsp;&nbsp;<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/liquid-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/liquid-light.svg">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/liquid-light.svg" width="360" height="236" alt="Liquid performance profile at 1080p 60 Hz: CPU +4% frame budget (+2 MB RAM), GPU +1% frame budget (+6 MB VRAM). Conditions: Window-size-sensitive.">
</picture>
</p>
<p align="center"><sub>Avg. percent increase over base compositor. Only takes effect during animations. · <a href="Performance-Methodology">Methodology</a></sub></p>
<!-- END GENERATED PERFORMANCE -->

Windows feel fluid, elastic, and alive—stretching and bending as you drag them across the desktop, popping out from a screen edge when they open, and draining back into an edge with a small splash when they close.

---

## Quick Setup

Liquid is Hyprimate's default window style. Here's an example with slightly snappier elasticity and edge alignment inside your status bar (`work_area`):

```lua
hl.config({
    decoration = { wobble = { enabled = false } },
    plugin = {
        hyprimate = {
            window = {
                style = "liquid",
                options = {
                    liquid = {
                        strength = 0.75,
                        elasticity = 0.65,
                        edge_bounds = "work_area",
                    },
                },
            },
        },
    },
})
```

---

## Tips

* **Natural timing by default:** Leaving `duration` unset preserves Liquid's physics-driven timing. Set `duration` in milliseconds only when you want a fixed pop-out or drain length.
* **Screen edge behavior:** The first window on a workspace opens from `default_animation_edge`. Later tiled windows use the screen edge on the side where they appear; floating windows use the nearest valid edge. On close, `side` lets you choose `"auto"`, `"nearest"`, `"origin"`, or a fixed edge (`"top"`, `"bottom"`, `"left"`, `"right"`).
* **Hide the edge liquid:** Set `color = 0x00000000` (fully transparent) or `splash = false` for a cleaner drain without the edge pool.
* **Per-phase overrides:** Set values under `window.open.options.liquid`, `window.close.options.liquid`, or `window.movement.options.liquid` to customize just one phase. See [Configuration Guide](Configuration-Guide#how-shared-vs-per-animation-settings-work).

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Shared by moving, opening and closing: `window.options.liquid`. To change a value for one animation only, set it under `window.open.options.liquid`, `window.close.options.liquid` or `window.movement.options.liquid`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `backend` | `"package"` | `native`, `package` | **Moving:** Uses the bundled Liquid package by default for translated movement, not resize alone. Choose `native` to use built-in Liquid, which is also used when the package is unavailable.<br>**Opening:** Uses the bundled Liquid package by default for opening with the standard screen edge rule. Custom edge rules and unavailable packages use built-in Liquid; choose `native` to use it for all openings.<br>**Closing:** Uses the bundled Liquid package by default for fixed closing with the standard screen edge rule. Recentered packages, custom edge rules, and unavailable packages use built-in Liquid; choose `native` to use it for all closings. |
| `strength` | `0.65` | 0–1.5 | **Moving:** Changes how much the window bends like liquid while moving. At zero it moves without bending.<br>**Opening:** Changes the size and bending of the liquid pop-out. Zero removes the pop-out.<br>**Closing:** Changes how much the window bends as it drains away. At zero it closes without the liquid animation. |
| `viscosity` | `0.75` | 0–1 | **Moving:** Changes how thick and cohesive the liquid looks as the window moves. Higher values make it resist flowing more. |
| `elasticity` | `0.5` | 0–1 | Changes how quickly the liquid window snaps back into shape. Higher values make it recover faster. |
| `momentum` | `0.5` | 0–1 | **Moving and opening:** Changes how much the liquid window keeps moving after movement stops. At zero it settles without overshooting.<br>**Closing:** Changes how quickly the window dives toward the edge as it closes. Higher values make the dive advance faster. |
| `variation` | `0.5` | 0–1 | **Moving:** Changes how much the liquid motion varies between windows and movements. Zero makes the motion identical. |
| `duration` | automatic | ≥ 0 | **Opening:** Changes how long the liquid pop-out takes, in milliseconds.<br>**Closing:** Changes how long the window takes to drain to the screen edge, in milliseconds. |
| `color` | `0xff000000` | `0xAARRGGBB` | **Opening and closing:** Changes the color of the liquid at the edge. A fully transparent color hides the liquid. |
| `default_animation_edge` | `"bottom"` | `bottom`, `top`, `left`, `right` | **Opening:** Chooses the preferred opening edge for the first window on a workspace. Later windows use their placement; if the chosen edge cannot be used, another valid edge is used.<br>**Closing:** Chooses the preferred closing edge for the last window on a workspace when `side` is `auto`. Other windows use their placement; if the chosen edge cannot be used, another valid edge is used. |
| `edge_bounds` | `"screen"` | `screen`, `work_area` | **Opening and closing:** Chooses whether the liquid uses the screen edges or the edges of the work area, which is the screen minus bars and reserved areas. |
| `emerge_drag` | `0.5` | 0–1 | **Opening:** Changes how much the opening liquid pulls the window as it pops out. Zero makes the pop-out rigid. |
| `side` | `"auto"` | `auto`, `nearest`, `origin`, `top`, `bottom`, `left`, `right` | **Closing:** Chooses where the window drains away: `auto` uses the side where it appeared, `nearest` the nearest valid edge, `origin` the edge it opened from, or a fixed edge. An unusable choice falls back to normal edge selection. |
| `splash` | `true` | `true`, `false` | **Closing:** Shows a small splash at the edge where the window closes. Turning this off removes the closing liquid. |
<!-- END GENERATED OPTIONS -->
