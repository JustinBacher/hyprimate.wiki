# 🎡 Rotation

> [!TIP]
> Workspace transitions are off by default—enable them with `workspace = { enabled = true, style = "rotation" }`.

<p align="center">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/previews/rotation.webp" width="520" alt="Rotation transition: workspaces turn like a wheel">
</p>

Workspaces pivot smoothly across your monitor like the spokes of a giant wheel—with customizable gap filling behind the turning corners and an option to keep your status bars locked in place.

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
| `backend` | `"native"` | `native`, `package` | Chooses whether the rotation workspace transition uses the native renderer (`native`, the default) or its bundled effect package (`package`). A missing or faulting package falls back to the native transition. |
| `duration` | `600` | ≥ 0 | Sets how long the workspace rotation takes in milliseconds. |
| `curve` | `"default"` | text | Changes the pace of rotation using an animation curve name, as defined with hl.curve. Unknown names leave the previous valid curve in place, and overshoot is limited to the rotation range. |
| `gap_fill_style` | `"still"` | `morph`, `background`, `wallpaper`, `still` | Fills the gaps during rotation: `morph` stretches the incoming wallpaper, `background` uses a solid color, `wallpaper` blends enlarged wallpaper copies, and `still` keeps the outgoing wallpaper fixed. In `still`, a different incoming wallpaper rotates in with its windows. |
| `gap_fill_color` | `0xff000000` | `0xAARRGGBB` | Sets the color filling gaps when the `background` gap style is selected. |
| `gap_fill_blur` | `0` | 0–64 | Blurs the enlarged wallpaper copies used to fill gaps in `wallpaper` mode. The radius is in pixels; zero disables the blur. |
| `keep_overlays_static` | `false` | `true`, `false` | Keeps bars, overlays, and their popups still on screen instead of rotating with the workspace. |
<!-- END GENERATED OPTIONS -->
