# 🫧 Bubble

> **Window style** · Open, move, and close

<!-- BEGIN GENERATED PERFORMANCE -->
<p align="center">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/previews/bubble.webp" width="420" height="236" alt="Bubble animation preview">&nbsp;&nbsp;<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/bubble-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/bubble-light.svg">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/bubble-light.svg" width="360" height="236" alt="Bubble performance profile at 1080p 60 Hz: CPU +12% frame budget (+7 MB RAM), GPU +5% frame budget (+62 MB VRAM). At 4K: CPU +23%, GPU +17% (+172 MB VRAM). Conditions: Resolution-sensitive, Quality-sensitive, Window-size-sensitive.">
</picture>
</p>
<p align="center"><sub>Avg. percent increase over base compositor. Only takes effect during animations. · <a href="Performance-Methodology">Methodology</a></sub></p>
<!-- END GENERATED PERFORMANCE -->

Windows wear a shimmering, iridescent soap film—inflating out of a lively foam of tiny bubbles when opened, morphing into glossy translucent bubbles with trailing microbubbles as you drag them, and thinning into strands and droplets before popping when closed.[^screen-capture]

Bubble uses its bundled portable effect automatically. During a quick interrupted Close, the film transitions to compositor-owned blur when that window already admits blur; otherwise it fades without a backdrop. The film, rupture and particles remain animated.

This intentionally avoids retaining an old refracted scene across Close. Safely restoring that exact refraction would need Hyprland scene-validation and capture-exclusion support; Hyprimate’s receipt contract alone cannot supply those host guarantees. This is a documented stock behavior, not an unfinished native-to-package cutover.

---

## Quick Setup

```lua
hl.config({
    decoration = { wobble = { enabled = false } },
    plugin = {
        hyprimate = {
            window = {
                style = "bubble",
                options = {
                    bubble = {
                        shape = "ellipse",       -- "pillow", "ellipse", or "circle"
                        transparency = 0.85,
                        microbubbles = 0.6,
                    },
                },
                open = {
                    options = {
                        bubble = { count = 120, buoyancy = 1.2 },
                    },
                },
            },
        },
    },
})
```

---

## Tips

* **Pick your bubble shape while dragging:** `shape = "pillow"` (default) rounds corners while keeping straight edges, `"ellipse"` keeps the window's aspect ratio, and `"circle"` pulls it into a round soap orb as your drag speed approaches `shape_speed`.
* **Keep contents readable while dragging:** Lower `transparency` (down to `0` for fully opaque contents) if you want the glossy soap sheen without seeing through the window.
* **Tune the opening foam:** Everything under `window.open.options.bubble` (`count`, `birth_rate`, `buoyancy`, `interaction`, `linger`, etc.) exclusively shapes the small foam bubbles during opening. Set `count = 0` to inflate the window bubble cleanly with no surrounding foam.

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Shared by moving, opening and closing: `window.options.bubble`. To change a value for one animation only, set it under `window.open.options.bubble`, `window.close.options.bubble` or `window.movement.options.bubble`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `strength` | `0.65` | 0–1.5 | **Moving:** How much the moving window's bubble film lags, ripples and overshoots. At zero the window moves without deforming. |
| `microbubbles` | `0.5` | 0–1 | **Moving:** How often small bubbles form along the moving window, especially behind it and during acceleration. They can join the trail, sink back or pop; zero forms none. |
| `trail` | `0.5` | 0–1 | **Moving:** How much soap film trails behind a fast-moving window before breaking apart. Zero leaves no trail. |
| `shape` | `"pillow"` | `pillow`, `ellipse`, `circle` | **Moving:** The shape the moving window pulls toward: `pillow` keeps straight sides with rounded corners, `ellipse` preserves the window's proportions, and `circle` makes a round disc. |
| `roundness` | `1` | 0–1 | **Moving:** How much the moving window changes toward its bubble shape at `shape_speed`. Zero keeps it rectangular; it returns to a rectangle when stopped. |
| `shape_speed` | `1200` | 100–6000 | **Moving:** The window speed in pixels per second at which the bubble shape reaches its full amount. Slower movement produces less change in shape. |
| `transparency` | `0.88` | 0–1 | **Moving:** How transparent the window becomes in bubble form. At zero its contents stay opaque; at one only the distorted desktop and bubble highlights and colors remain visible. The window returns to normal when movement settles. |
| `duration` | opening `1000`, closing `420` | ≥ 0 | **Opening:** How long the opening takes, in milliseconds. Small bubbles appear first, then the window bubble grows and settles into the window shape.<br>**Closing:** How long the bubble takes to thin, tear into strands and droplets, and disappear, in milliseconds. |

**Opening only** (`window.open.options.bubble`)

| Setting | Default | Values | What it does |
|---|---|---|---|
| `count` | `140` | 0–160 | The maximum number of small bubbles visible at once while the window opens. As bubbles merge or pop, new ones can appear; zero forms the window bubble without them. |
| `birth_rate` | `1` | 0.25–2 | How quickly small bubbles appear while the window opens. Higher values make the foam busier within the `count` limit. |
| `size_variation` | `0.75` | 0–1 | How much the starting sizes of small bubbles differ. Even at zero, bubbles can grow larger by merging. |
| `growth_variation` | `0.6` | 0–1 | How much small bubbles differ in how quickly they appear and grow. Even at zero, merging and pressure can make their growth speeds differ. |
| `interaction` | `1` | 0.25–2 | How strongly small bubbles push against and stick to each other and the growing window bubble. |
| `damping` | `1` | 0.5–2 | How quickly the small bubbles slow down. Higher values calm the foam sooner; lower values let bubbles keep moving longer. |
| `buoyancy` | `1` | 0–2 | How strongly small bubbles drift upward. Zero removes upward drift, but bubbles can still move with the liquid or when they touch. |
| `linger` | `0.5` | 0–1 | How long small bubbles last before popping. Higher values leave them around the opened window longer, but all pop within the animation duration. |
<!-- END GENERATED OPTIONS -->

[^screen-capture]: **Screen-sharing warning (stock Hyprland):** Bubble can refract pixels from behind the animated window. A screen recorder or mirror may copy a frame after the effect is already drawn; Bubble cannot guarantee that Hyprland's screen-sharing exclusion also removes those refracted pixels. Disable Bubble before sharing sensitive content.
