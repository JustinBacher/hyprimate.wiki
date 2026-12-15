# 🧊 Cube

> [!TIP]
> Workspace transitions are off by default—enable them with `workspace = { enabled = true, style = "cube" }`.

<!-- BEGIN GENERATED PERFORMANCE -->
<p align="center">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/previews/cube.webp" width="420" height="236" alt="Cube animation preview">&nbsp;&nbsp;<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/cube-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/cube-light.svg">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/cube-light.svg" width="360" height="236" alt="Cube performance profile at 1080p 60 Hz: CPU +1% frame budget (&lt;1 MB RAM), GPU &lt;1% frame budget (+32 MB VRAM). At 4K: CPU +4%, GPU +3% (+127 MB VRAM). Conditions: Resolution-sensitive, Capture pass.">
</picture>
</p>
<p align="center"><sub>Avg. percent increase over base compositor. Only takes effect during animations. · <a href="Performance-Methodology">Methodology</a></sub></p>
<!-- END GENERATED PERFORMANCE -->

The iconic 3D desktop cube, reimagined for Hyprland. Put your workspaces on the outside faces of a rotating **3D cube**, or step inside and spin around the walls of a **room** with `inside_out`.

Both variants use the bundled Cube effect by default. Remove the old `workspace.options.cube.backend` setting if present; there is no native Cube fallback. If the bundle is missing or fails, Hyprland shows the ordinary workspace presentation. Custom workspace effects can still be selected independently.

---

## Quick Setup

```lua
hl.config({
    plugin = {
        hyprimate = {
            workspace = {
                enabled = true,
                style = "cube",
                options = {
                    cube = {
                        variant = "solid",   -- "solid" (outside cube) or "inside_out" (room walls)
                        duration = 600,
                        solid = {
                            cube_tilt = 8,
                            zoom = 0.3,
                        },
                    },
                },
            },
        },
    },
})
```

---

## Solid vs. Inside Out

* **`solid` *(default)*:** Places workspaces on the exterior faces of a 3D cube. Tune `solid.cube_tilt` (`-20°` to `20°`) to tip the cube mid-spin and `solid.zoom` to pull the camera back for more depth.
* **`inside_out`:** Places you *inside* the cube so workspaces turn like the walls of a room around you. Tune `inside_out.cube_tilt` and `inside_out.zoom` independently.

---

## Tips

* **Custom pacing:** Point `curve` at any Hyprland curve defined via `hl.curve`, and adjust `duration` in milliseconds (`0` skips the transition).
* **Subtle vs. dramatic tilt:** Even a gentle `cube_tilt = 6` gives the turn a crisp 3D sense of weight without feeling dizzying.

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Lua table: `workspace.options.cube`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `variant` | `"solid"` | `solid`, `inside_out` | Changes where workspaces appear: `solid` uses the outside faces of a cube, while `inside_out` uses the walls of a room. |
| `duration` | `600` | ≥ 0 | Sets how long the cube turn takes in milliseconds. Zero skips the transition. |
| `curve` | `"default"` | text | Changes the pace of the turn using an animation curve name, as defined with hl.curve. An unknown name keeps the previous valid curve, or uses the default if none was valid. |
| `solid.cube_tilt` | `0` | -20–20 | Tilts the cube halfway through the turn, in degrees. Positive values tip the workspace face up; zero keeps it level. |
| `solid.zoom` | `0.25` | 0–1 | Pulls the viewpoint back during the middle of the turn, measured in workspace widths. |
| `inside_out.cube_tilt` | `0` | -20–20 | Tilts the room halfway through the turn, in degrees. Positive values tip the workspace face up; zero keeps it level. |
| `inside_out.zoom` | `0.45` | 0–1 | Pulls the viewpoint back inside the room during the middle of the turn. Higher values move it closer to the maximum safe distance. |
<!-- END GENERATED OPTIONS -->
