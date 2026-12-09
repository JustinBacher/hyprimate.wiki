# 💨 Smoke

> **Window style** · Open, move, and close

<p align="center">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/previews/smoke.webp" width="520" alt="Smoke style: windows turn into drifting smoke and re-form">
</p>

Windows condense out of swirling, turbulent smoke when they open, unravel into drifting window-colored wisps that trail behind your cursor when moved, and dissolve back into smoke as they close.

---

## Quick Setup

```lua
hl.config({
    decoration = { wobble = { enabled = false } },
    plugin = {
        hyprimate = {
            window = {
                style = "smoke",
                options = {
                    smoke = {
                        density = 1.2,
                        turbulence = 0.7,
                        -- Optional color tint (alpha controls tint strength, 0 = window colors):
                        color = 0x997aa2f7,
                    },
                },
            },
        },
    },
})
```

---

## Tips

* **Window-colored by default:** With the default `color = 0x00000000`, smoke automatically picks up the actual colors of the window. Giving `color` a non-zero alpha (`0xAARRGGBB`) tints the smoke toward that hue—the alpha channel controls **tint strength**, not transparency.
* **Choose where smoke comes from and goes:** Set `direction` under `window.open.options.smoke` or `window.close.options.smoke` to `"inside"` (gathers/condenses inside the window) or a screen edge (`"top"`, `"bottom"`, `"left"`, `"right"`).
* **Tighter vs. dreamier drag trails:** Under `window.movement.options.smoke`, increase `drag_follow` (up to `1`) for instant cursor tracking, shrink `mass` for a denser drifting core, or tune `trail_length`, `trail_lifetime`, and `reform` to control how long wisps linger after you drop the window.

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Shared by moving, opening and closing: `window.options.smoke`. To change a value for one animation only, set it under `window.open.options.smoke`, `window.close.options.smoke` or `window.movement.options.smoke`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `backend` | `"native"` | `native`, `package` | **Moving:** Chooses whether movement uses the native smoke renderer (`native`, the default) or its bundled effect package (`package`). A missing or faulting package falls back to the native renderer for this case only.<br>**Opening:** Chooses whether opening uses the native smoke renderer (`native`, the default) or its bundled effect package (`package`). A missing or faulting package falls back to the native renderer for this case only.<br>**Closing:** Chooses whether closing uses the native smoke renderer (`native`, the default) or its bundled effect package (`package`). A missing or faulting package falls back to the native renderer for this case only. |
| `strength` | `0.85` | 0–1.5 | **Moving:** Changes how readily a moving window unravels into smoke. At zero, movement does not transform the window; opening and closing are unaffected. |
| `turbulence` | `0.65` | 0–1 | Changes the strength of rolling folds and curling wisps in the smoke. |
| `trail` | `0.65` | 0–1 | **Moving:** Changes how much window-colored smoke a moving window leaves behind. Zero stops new smoke from appearing in the trail; existing wisps still fade naturally. |
| `duration` | opening `1400`, closing `1600` | ≥ 0 | **Opening:** Sets how long smoke takes to gather and form the opening window, in milliseconds.<br>**Closing:** Sets how long the closing window takes to gather into smoke and leave, in milliseconds. Trailing wisps can fade briefly afterward. |
| `direction` | opening `"inside"`, closing `"bottom"` | `inside`, `top`, `bottom`, `left`, `right` | **Opening:** Chooses where opening smoke comes from: `inside` starts at a random point inside the window, while an edge streams smoke from that screen edge. An edge the window does not face uses liquid's opening-edge choice instead.<br>**Closing:** Chooses where closing smoke goes: `inside` gathers it at a random point in the window; an edge draws it toward that screen edge. An edge the window does not face uses liquid's closing-edge choice instead. |
| `color` | `0x00000000` | `0xAARRGGBB` | Tints the smoke body and wisps while retaining some window color. The color's alpha controls tint strength rather than smoke opacity; zero alpha uses the window's colors. |
| `density` | `1` | 0.25–2 | Changes how thick and layered the smoke looks. Lower values make the body lighter and wispier; thin outer smoke remains translucent. |
| `variation` | `0.5` | 0–1 | Changes how much the smoke's shape, movement, density and wisps vary between windows and animations. Zero makes animations alike while keeping natural motion and respecting the chosen directions. |

**While moving only** (`window.movement.options.smoke`)

| Setting | Default | Values | What it does |
|---|---|---|---|
| `drag_follow` | `0` | 0–1 | Changes how closely the main smoke body follows the pointer while dragging. At zero it lags and coasts; at 1 it follows exactly, while the loose tail remains unaffected. |
| `trail_length` | `0` | 0–2400 | Limits how far the smoke trail can extend beyond the main body, in pixels. Zero chooses the distance automatically. |
| `trail_lifetime` | `0` | 0–4000 | Sets how long trail smoke lasts, in milliseconds. Zero chooses a lifetime based on the trail amount; positive values below 100 milliseconds are treated as 100. |
| `trail_thickness` | `1` | 0.25–2.5 | Changes the width of the smoke trail without changing the main smoke body. |
| `reform` | `0.48` | 0.15–1.5 | Changes how long moving smoke takes to condense back into the window after movement stops, in seconds. |
| `settle_speed` | `1` | 0.1–2 | Changes how quickly the smoke body expands and reforms after moving or resizing stops. Higher values reform faster; opening and closing times stay the same. |
| `mass` | `0.45` | 0.15–1 | Changes the moving smoke body's size relative to the window. Smaller values make it contract into a denser mass that expands again when movement stops. |
| `roundness` | `0.7` | 0–1 | Changes the shape of the moving smoke body without changing its size. Zero keeps the window's rectangular proportions; higher values make it rounder. |
<!-- END GENERATED OPTIONS -->
