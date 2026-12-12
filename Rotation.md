# 🎡 Rotation

> [!TIP]
> Workspace transitions are off by default—enable them with `workspace = { enabled = true, style = "rotation" }`.

<!-- BEGIN GENERATED PERFORMANCE -->
<p align="center">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/previews/rotation.webp" width="420" height="236" alt="Rotation animation preview">&nbsp;&nbsp;<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/rotation-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/rotation-light.svg">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/rotation-light.svg" width="360" height="236" alt="Rotation performance profile at 1080p 60 Hz: CPU +7% frame budget (&lt;1 MB RAM), GPU +4% frame budget (+87 MB VRAM). At 4K: CPU +22%, GPU +18% (+348 MB VRAM). Conditions: Resolution-sensitive, Quality-sensitive, Capture pass.">
</picture>
</p>
<p align="center"><sub>Avg. percent increase over base compositor. Only takes effect during animations. · <a href="Performance-Methodology">Methodology</a></sub></p>
<!-- END GENERATED PERFORMANCE -->

Workspaces pivot smoothly across your monitor like the spokes of a giant wheel—with customizable gap filling behind the turning corners and an option to keep your status bars locked in place.

Rotation uses the bundled effect package. Keep your existing Rotation tuning
and remove `workspace.options.rotation.backend` if you set it. If the package
is missing or the scene cannot be captured safely, Hyprland handles the switch
without a replacement Rotation effect.

---

## Quick Setup

Workspace transitions are disabled by default. Enable Rotation like this:

```lua
hl.config({
    plugin = {
        hyprimate = {
            workspace = {
                enabled = true,
                style = "rotation",
                options = {
                    rotation = {
                        duration = 600,
                        gap_fill_style = "still",
                        keep_overlays_static = true,
                    },
                },
            },
        },
    },
})
```

---

## Tips

* **Choose how corners are filled (`gap_fill_style`):**
  * `"still"` *(default)* — keeps your outgoing wallpaper fixed behind the turn (if the incoming workspace has a different wallpaper, it rotates in with its windows).
  * `"wallpaper"` — blends enlarged wallpaper copies behind the gap (add `gap_fill_blur` up to `64` px for a dreamy backdrop).
  * `"morph"` — stretches the incoming wallpaper seamlessly into the corners.
  * `"background"` — fills gaps with a solid color controlled by `gap_fill_color` (`0xAARRGGBB`).
* **Keep Waybar / panels steady:** Set `keep_overlays_static = true` so bars, docks, and popups stay anchored while the workspace turns behind them.
* **Custom easing curves:** Set `curve` to any curve name you defined with `hl.curve`.

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Lua table: `workspace.options.rotation`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `duration` | `600` | ≥ 0 | Sets how long the workspace rotation takes in milliseconds. |
| `curve` | `"default"` | text | Changes the pace of rotation using an animation curve name, as defined with hl.curve. Unknown names leave the previous valid curve in place, and overshoot is limited to the rotation range. |
| `gap_fill_style` | `"still"` | `morph`, `background`, `wallpaper`, `still` | Fills the gaps during rotation: `morph` stretches the incoming wallpaper, `background` uses a solid color, `wallpaper` blends enlarged wallpaper copies, and `still` keeps the outgoing wallpaper fixed. In `still`, a different incoming wallpaper rotates in with its windows. |
| `gap_fill_color` | `0xff000000` | `0xAARRGGBB` | Sets the color filling gaps when the `background` gap style is selected. |
| `gap_fill_blur` | `0` | 0–64 | Blurs the enlarged wallpaper copies used to fill gaps in `wallpaper` mode. The radius is in pixels; zero disables the blur. |
| `keep_overlays_static` | `false` | `true`, `false` | Keeps bars, overlays, and their popups still on screen instead of rotating with the workspace. |
<!-- END GENERATED OPTIONS -->
