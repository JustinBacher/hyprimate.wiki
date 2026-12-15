# 🌋 Lava

> [!NOTE]
> **Work in progress** — Lava is actively being developed; its visuals and settings may change. *Preview coming soon.*

<!-- BEGIN GENERATED PERFORMANCE -->
<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/lava-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/lava-light.svg">
  <img src="https://raw.githubusercontent.com/JustinBacher/hyprimate/main/docs/media/perf/lava-light.svg" width="360" height="236" alt="Lava performance profile at 1080p 60 Hz: CPU +6% frame budget (&lt;1 MB RAM), GPU +5% frame budget (+32 MB VRAM). At 4K: CPU +20%, GPU +19% (+127 MB VRAM). Conditions: Resolution-sensitive, Quality-sensitive, Capture pass.">
</picture>
</p>
<p align="center"><sub>Avg. percent increase over base compositor. Only takes effect during animations. · <a href="Performance-Methodology">Methodology</a></sub></p>
<!-- END GENERATED PERFORMANCE -->

Your entire desktop superheats and buckles into a flowing slab of molten rock—streaming right on a forward switch and left on a backward switch—before cooling and hardening seamlessly into the destination workspace.

---

## Quick Setup

Enable Lava with glowing tectonic plate seams and outgoing windows burning away as the desktop melts:

```lua
hl.config({
    plugin = {
        hyprimate = {
            workspace = {
                enabled = true,
                style = "lava",
                options = {
                    lava = {
                        variant = "crust_plates",
                        window_behavior = "burn_up",
                        detail_preservation = 0.90,
                        crust_plates = { seam_glow = 0.80 },
                    },
                },
            },
        },
    },
})
```

---

## Four Geological Variants

Pick one surface material with `variant`, then tune its matching subtable (other variant subtables are ignored until selected):

| Variant | Look & feel |
| --- | --- |
| `crust_plates` *(default)* | Breaks the desktop into rigid drifting plates separated by glowing molten seams |
| `cooling_flow` | A continuous, viscous molten sheet whose leading edge swells and trailing side stretches |
| `basalt_flow` | Dense, dark volcanic rock cracked open by glowing fissures and embers |
| `pahoehoe` | Rolls the desktop into smooth, rope-like ridges with ripples traveling along the folds |

---

## Window Behavior

Set `workspace.options.lava.window_behavior` alongside `variant`:

* **`melt_with_workspace` *(default)*:** Windows, wallpaper, and shell deform together as one unified molten surface.
* **`burn_up`:** Outgoing app windows burn away from the slab while incoming windows emerge as the destination cools, while wallpaper and shell still flow. Opaque bars above a window shield that region from the burn. *(Special workspaces and protected content stay on Hyprland's native transition.)*

---

## Tips

* **Timing follows Hyprland:** Lava inherits your native Hyprland `workspacesIn` animation timing (both Bézier and spring curves) rather than defining its own duration setting. All numeric options under `workspace.options.lava` range from `0` to `1` and shape the material look.
* **Keep text legible:** Raise `detail_preservation` (up to `1`) and lower `trail_smear` if you want desktop content to stay readable throughout the melt.
* **Privacy:** Cursor, lock screens, special workspaces (in `burn_up`), and `no_screen_share` content stay safely under Hyprland's native control.
* **Migrating an older config:** Remove `backend`. Lava always uses its bundled effect package; if that package is missing or faults, the switch uses ordinary Hyprland presentation.

---

## Configuration Options

<!-- BEGIN GENERATED OPTIONS -->
Lua table: `workspace.options.lava`.

| Setting | Default | Values | What it does |
|---|---|---|---|
| `variant` | `"crust_plates"` | `cooling_flow`, `basalt_flow`, `pahoehoe`, `crust_plates` | Chooses the lava appearance: `cooling_flow` flows and hardens, `basalt_flow` forms dark cracked rock, `pahoehoe` makes rolling folds, and `crust_plates` makes drifting plates. Only the selected variant's settings apply. |
| `window_behavior` | `"melt_with_workspace"` | `melt_with_workspace`, `burn_up` | Changes how windows melt: `melt_with_workspace` carries them with the desktop, while `burn_up` burns away outgoing windows as the rest of the desktop melts. |
| `viscosity` | `0.72` | 0–1 | Makes the flowing desktop look thicker and hold together more. |
| `cooling_rate` | `0.8` | 0–1 | Changes how early the lava cools during the transition. Higher values cool it sooner. |
| `crust_amount` | `0.68` | 0–1 | Changes how much cooled crust covers the glowing lava. |
| `glow_intensity` | `0.55` | 0–1 | Changes the brightness of hot lava between cooler areas. |
| `detail_preservation` | `0.75` | 0–1 | Keeps more desktop detail recognizable through the molten lava at higher values. |
| `trail_smear` | `0.35` | 0–1 | Stretches desktop details into longer streaks behind the flowing lava. |
| `edge_drip` | `0.15` | 0–1 | Makes the molten edge sag and drip more at higher values. |
| `ash_amount` | `0.08` | 0–1 | Adds more dark ash flecks to the cooling lava at higher values. |
| `cooling_flow.leading_bulge` | `0.45` | 0–1 | Makes the front of the flowing lava more rounded at higher values. |
| `cooling_flow.trailing_stretch` | `0.4` | 0–1 | Pulls the back of the flowing lava into a longer tail at higher values. |
| `cooling_flow.molten_turbulence` | `0.3` | 0–1 | Adds more warping within the flowing lava at higher values. |
| `basalt_flow.crust_thickness` | `0.75` | 0–1 | Makes the dark rock around the cracks thicker at higher values. |
| `basalt_flow.fissure_width` | `0.28` | 0–1 | Makes cracks in the cooled rock wider at higher values. |
| `basalt_flow.ember_visibility` | `0.12` | 0–1 | Makes hot embers in the cooled rock more visible at higher values. |
| `basalt_flow.mass_density` | `0.8` | 0–1 | Makes the flowing rock look denser and heavier at higher values. |
| `pahoehoe.rope_strength` | `0.65` | 0–1 | Makes the rope-like ridges in the lava more pronounced. At zero they are not emphasized. |
| `pahoehoe.fold_scale` | `0.5` | 0–1 | Changes the size of the rope-like lava folds. |
| `pahoehoe.ripple_speed` | `0.4` | 0–1 | Makes ripples travel farther along the folds during the same transition at higher values. |
| `pahoehoe.surface_roll` | `0.55` | 0–1 | Makes the folded lava roll more at higher values. |
| `crust_plates.plate_size` | `0.55` | 0–1 | Changes the size of the individual cooled lava plates. |
| `crust_plates.plate_rigidity` | `0.7` | 0–1 | Keeps the desktop image on each moving plate more rigid at higher values. |
| `crust_plates.seam_glow` | `0.6` | 0–1 | Makes the hot seams between plates brighter at higher values. |
| `crust_plates.plate_drift` | `0.35` | 0–1 | Lets neighboring plates move farther apart relative to each other at higher values. |
| `crust_plates.plate_compression` | `0.25` | 0–1 | Presses the plates more tightly together during the flow at higher values. |
| `crust_plates.submelt_visibility` | `0.45` | 0–1 | Reveals more of the molten lava beneath the plates at higher values. |
<!-- END GENERATED OPTIONS -->
