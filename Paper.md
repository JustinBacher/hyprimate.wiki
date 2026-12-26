# 📄 Paper

> **Window style** · Open, move, resize, and close

<!-- BEGIN GENERATED PERFORMANCE -->
<p align="center">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/previews/paper.webp" width="420" height="236" alt="Paper animation preview">&nbsp;&nbsp;<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/paper-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/paper-light.svg">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/paper-light.svg" width="360" height="236" alt="Paper performance profile at 1080p 60 Hz: CPU +5% frame budget (+3 MB RAM), GPU +2% frame budget (+14 MB VRAM). At 4K: CPU +11%, GPU +10% (+42 MB VRAM). Conditions: Resolution-sensitive, Quality-sensitive, Worker-threaded.">
</picture>
</p>
<p align="center"><sub>Avg. percent increase over base compositor. Only takes effect during animations. · <a href="Performance-Methodology">Methodology</a></sub></p>
<!-- END GENERATED PERFORMANCE -->

Windows unfold out of a creased paper ball when they open, crumple back up when you close them, buckle and curl as you resize them, and either **flutter** through the air or **glide** along the desktop when you drag them.

---

## Quick Setup

```lua
hl.config({
    decoration = { wobble = { enabled = false } },
    plugin = {
        hyprimate = {
            window = {
                style = "paper",
                options = {
                    paper = {
                        crumpliness = 0.7,
                        crumple_origin = "cursor",
                        move = { style = "flutter" },   -- or "glide"
                    },
                },
                close = {
                    options = { paper = { duration = 400 } },
                },
            },
        },
    },
})
```

---

## Tips

* **Flutter vs. Glide movement:** Set `move.style = "flutter"` (default) to lift and ripple the window like a sheet caught in air, or `"glide"` to keep it low against the desktop with subtle edge curl and shadow lift. Each has its own `move.flutter` and `move.glide` subtables, plus `resize` controls for buckling when resizing.
* **Crumple toward your cursor:** Set `crumple_origin = "cursor"` so closing windows crumple straight toward your pointer, or try `force_direction = "rotational"` for a twisted crunch.
* **Stiffness & settling precedence:** `stiffness`, `inertia`, and `settle_damping` shape live moving and resizing. Opening and closing keep their own defaults unless you set `paper_stiffness` / `settling`—and when both are set, `paper_stiffness` overrides `stiffness` and `settling` overrides `settle_damping`.
* **Adaptive performance:** `simulation_quality = "adaptive"` automatically scales fold detail with window size and current workload.

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Shared by moving, opening and closing: `window.options.paper`. To change a value for one animation only, set it under `window.open.options.paper`, `window.close.options.paper` or `window.movement.options.paper`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `weight` | `0.45` | 0–1 | **Moving:** Changes how heavy the paper feels while sliding. Lower values curl more easily; higher values behave like stiff cardstock. |
| `friction` | `0.55` | 0–1 | **Moving:** Changes how much table friction rotates the window while sliding. Zero prevents rotation; higher values swing more strongly. |
| `duration` | opening `600`, closing `500` | ≥ 0 | **Opening:** How long the paper ball takes to unfold into the window, in milliseconds.<br>**Closing:** How long the window takes to crumple into a paper ball and vanish, in milliseconds. |
| `crumpliness` | `0.6` | 0–1 | **Opening and closing:** How strongly the window is gathered and creased into a paper ball. |
| `shading` | `0.7` | 0–1 | **Opening and closing:** How strong the lighting and fold shadows appear on the paper. Zero leaves the folds unlit. |
| `variation` | `0.5` | 0–1 | **Opening and closing:** How much the position, strength and timing of the crumpling vary between animations. Even at zero, animations differ slightly. |
| `fold_density` | `0.55` | 0–1 | **Opening and closing:** How closely spaced the paper folds are. Lower values make broad folds; higher values make more closely spaced creases. |
| `paper_stiffness` | `0.72` | 0–1 | **Opening and closing:** How strongly the paper resists bending and forming creases. If set, this overrides the shared `stiffness` for this animation. |
| `crumple_size` | `0.18` | 0.1–0.45 | **Opening and closing:** How large the crumpled paper ball is relative to the window. Higher values make a larger ball. |
| `crumple_origin` | `"center"` | `center`, `random`, `cursor`, `left`, `right`, `top`, `bottom` | **Opening and closing:** Where the paper gathers into a ball. `cursor` uses the nearest point on the window to the pointer; `random` chooses a different position. |
| `force_direction` | `"inward"` | `inward`, `directional`, `rotational` | **Opening and closing:** How the paper gathers: `inward` pulls toward the chosen origin, `directional` favors one direction, and `rotational` adds twisting. |
| `rotation_intensity` | `0.22` | 0–1 | **Opening and closing:** How much the paper twists as it is crumpled. |
| `settling` | `0.45` | 0–1 | **Opening and closing:** How quickly paper motion settles and how much folded layers resist sliding. If set, this overrides the shared `settle_damping` for this animation. |
| `simulation_quality` | `"adaptive"` | `adaptive`, `low`, `medium`, `high` | **Opening and closing:** How much detail appears in the paper folds. `adaptive` uses the bundled paper package's default quality (Low) rather than choosing by window size or workload; `low`, `medium`, and `high` select that detail directly. Higher detail can cost more performance. |
| `stiffness` | `0.75` | 0–1 | How strongly the window resists bending while moving or resizing. If set, this also supplies opening and closing stiffness unless those settings override it. |
| `inertia` | `0.45` | 0–1 | How long bends keep moving after the window changes direction or size. Zero minimizes leftover motion; higher values make it linger longer. |
| `settle_damping` | `0.8` | 0–1 | How quickly bends settle after the window moves or resizes. If set, this also supplies opening and closing settling unless those settings override it. |
| `resize.fold_intensity` | `0.6` | 0–1 | How strongly the window buckles and folds as it is made smaller. Zero removes these folds. |
| `resize.curl_intensity` | `0.45` | 0–1 | How strongly the window edges curl as it is made larger. Zero removes these curls. |
| `resize.crease_density` | `0.5` | 0–1 | How close together folds appear when the window is made smaller. Lower values make broad folds; higher values make finer pleats. |

**Opening only** (`window.open.options.paper`)

| Setting | Default | Values | What it does |
|---|---|---|---|
| `unfold_tension` | `0.62` | 0–1 | How strongly the folded paper is pulled open as the window appears. |
| `crease_persistence` | `0.62` | 0–1 | How long creases remain visible as the paper unfolds. Higher values make them flatten more slowly. |
<!-- END GENERATED OPTIONS -->
