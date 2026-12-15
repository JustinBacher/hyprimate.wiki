# 🧵 Cloth

> **Window style** · Open, move, and close

<!-- BEGIN GENERATED PERFORMANCE -->
<p align="center">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/previews/cloth.webp" width="420" height="236" alt="Cloth animation preview">&nbsp;&nbsp;<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/cloth-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/cloth-light.svg">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/cloth-light.svg" width="360" height="236" alt="Cloth performance profile at 1080p 60 Hz: CPU +5% frame budget (+10 MB RAM), GPU +3% frame budget (+50 MB VRAM). Conditions: Worker-threaded.">
</picture>
</p>
<p align="center"><sub>Avg. percent increase over base compositor. Only takes effect during animations. · <a href="Performance-Methodology">Methodology</a></sub></p>
<!-- END GENERATED PERFORMANCE -->

Windows hang from their top edge like soft fabric—unfurling into place when opened, draping and rippling through gusts as you drag them, and sweeping cleanly off the screen when closed.

---

## Quick Setup

```lua
hl.config({
    decoration = { wobble = { enabled = false } },
    plugin = {
        hyprimate = {
            window = {
                style = "cloth",
                options = {
                    cloth = {
                        strength = 0.9,
                        flutter = 0.7,
                        shading = 0.75,
                        shine = 0.2,
                    },
                },
            },
        },
    },
})
```

---

## Tips

* **Silk vs. heavy velvet:** Lower `gravity` and raise `flutter` + `shine` for light, airy silk; crank up `gravity` and `shading` with lower `flutter` for heavier, dramatic curtains.
* **Springy curtain rod:** Raise `springiness` (default `0`) to let the top edge gather and rebound horizontally while dragging.
* **Screen edge behavior:** Cloth opens in place while remembering the same opening edge logic as [Liquid](Liquid) (useful when `side = "origin"`). On close, it always travels past the real monitor boundary before disappearing, even when `edge_bounds = "work_area"`.
* **Per-phase overrides:** Tune open, close, or movement independently under `window.open.options.cloth`, `window.close.options.cloth`, or `window.movement.options.cloth`.

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Shared by moving, opening and closing: `window.options.cloth`. To change a value for one animation only, set it under `window.open.options.cloth`, `window.close.options.cloth` or `window.movement.options.cloth`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `strength` | `0.65` | 0–1.5 | **Moving:** Changes how much the window bends like cloth while moving. At zero it moves without bending. |
| `springiness` | `0` | 0–1 | **Moving:** Changes how much the curtain's top edge gathers and springs back horizontally while moving. Zero keeps the top stiff; the lower curtain remains free-flowing. |
| `gravity` | `1` | 0–3 | **Moving:** Changes how strongly the moving cloth falls. Zero turns gravity off, and lower values let it lift more easily; opening and closing are unaffected. |
| `flutter` | `0.5` | 0–1 | **Moving:** Changes the ripples caused by gusts in the cloth. Zero removes the gusts, but movement still bends the window.<br>**Opening and closing:** Changes the gusts that ripple the cloth. Zero removes flutter, but gravity still moves the window. |
| `shading` | `0.7` | 0–1 | Changes the light and shadow on the cloth folds. Zero removes the lighting. |
| `shine` | `0` | 0–1 | Changes the highlights on the cloth folds. Zero removes them. |
| `variation` | `0.5` | 0–1 | Changes how much the cloth motion varies between windows. Zero gives every window the same motion. |
| `duration` | opening `1000`, closing `900` | ≥ 0 | **Opening:** Changes how long the gathered curtain takes to spread from its top edge and settle flat, in milliseconds.<br>**Closing:** Changes how long the curtain's top edge takes to carry it beyond the selected screen edge, in milliseconds. |
| `default_animation_edge` | `"bottom"` | `bottom`, `top`, `left`, `right` | **Opening:** Chooses the opening edge remembered for the first window on a workspace when the closing `side` is `origin`. Later windows use their placement; the cloth itself still opens in place.<br>**Closing:** Chooses the preferred closing edge for the last window on a workspace when `side` is `auto`. If the chosen edge cannot be used, another valid edge is used. |
| `edge_bounds` | `"screen"` | `screen`, `work_area` | **Opening:** Chooses whether the remembered opening edge uses the screen or the work area, which is the screen minus bars and reserved areas.<br>**Closing:** Chooses whether the closing edge is selected from the screen or the work area, which is the screen minus bars and reserved areas. The cloth still travels beyond the screen before disappearing. |
| `side` | `"auto"` | `auto`, `nearest`, `origin`, `top`, `bottom`, `left`, `right` | **Closing:** Chooses where the window leaves: `auto` uses the side where it appeared, `nearest` the nearest valid edge, `origin` the edge it opened from, or a fixed edge. An unusable choice falls back to normal edge selection. |
<!-- END GENERATED OPTIONS -->
