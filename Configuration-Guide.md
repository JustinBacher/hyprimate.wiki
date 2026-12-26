# 🎨 Configuration Guide

Every setting in Hyprimate has a sensible default, so you only need to configure the things you want to change. This guide walks through the essentials without dumping hundreds of knobs on you at once.

> [!TIP]
> Looking for a specific key, exact range, or the complete default config? Jump to the **[Configuration Reference](Configuration-Reference)** or pick an animation from the index below.

---

## ⚡ The 30-Second Version

Settings live inside your Hyprland Lua config under `plugin.hyprimate`:

```lua
hl.config({
    decoration = { wobble = { enabled = false } },  -- keep Hyprland's wobble from clashing
    plugin = {
        hyprimate = {
            window    = { style = "cloth" },
            workspace = { enabled = true, style = "cube" },
        },
    },
})
```

> [!IMPORTANT]
> Hyprimate registers its config keys when the plugin loads. If you just installed it, run `hyprpm reload` once before adding `plugin.hyprimate` settings, then reload your config.

Everything falls into three top-level tables:

| Table | Controls |
| --- | --- |
| `window` | Opening, closing, moving, and resizing animations |
| `workspace` | Workspace transitions (off by default) |
| `wallpaper` | Custom live shader wallpapers |

---

## Browse Styles & Their Settings

<details>
<summary><b>Animation Index</b> — jump straight to any animation's guide & options</summary>

### Window Animations (`window.style`)

No style is selected by default, so windows keep Hyprland's own animations until you choose one.

| Style | Value | Highlights |
| --- | --- | --- |
| [**Liquid**](Liquid) | `"liquid"` | Viscous dragging, edge pop-outs, and draining splashes |
| [**Cloth**](Cloth) | `"cloth"` | Curtain drape, wind flutter, shading, and specular sheen |
| [**Paper**](Paper) | `"paper"` | Unfolding opens, crumpled ball closes, flutter or glide movement |
| [**Swarm**](Swarm) | `"swarm"` | Spiders, cats, birds, or custom sprite sheets carrying windows |
| [**Bubble**](Bubble) | `"bubble"` | Iridescent soap film, foam births, and bursting droplets |
| [**Smoke**](Smoke) | `"smoke"` | Window-colored (or custom-tinted) rolling wisps and trails |
| [**Burn**](Burn) *(WIP)* | `"burn"` | Consuming fire, curling edges, wind-blown embers, healing scorch |
| [**Construction**](Construction) *(experimental)* | `"construction"` | Miniature crew carrying, craning, or hauling pieces |

### Workspace Transitions (`workspace.style`)

| Transition | Value | Highlights |
| --- | --- | --- |
| [**Rotation**](Rotation) | `"rotation"` | Wheel-spoke turns with customizable gap fills and static bars |
| [**Cube**](Cube) | `"cube"` | Classic 3D exterior cube or `inside_out` room walls |
| [**Planet Hop**](Planet-Hop) *(WIP)* | `"planet_hop"` | 3D planetary worlds, solar-system flights, clouds, stars, depth maps |
| [**Lava**](Lava) *(WIP)* | `"lava"` | Superheated molten rock in 4 geological styles, optional window burn-up |

</details>

---

## Common Tweaks & Recipes

Expand any recipe below and drop it into `plugin.hyprimate`:

<details>
<summary><b>Turn off open, close, or movement animations individually</b></summary>

Each lifecycle event can be toggled on its own without affecting the others:

```lua
window = {
    open     = { enabled = false },  -- windows appear normally
    close    = { enabled = true },
    movement = { enabled = false },  -- dragging/tiling stays normal
},
-- To disable all window animations while keeping workspace transitions:
-- window = { enabled = false },
```

To show window animations even during workspace switches (off by default):

```lua
window = { during_workspace_switch = true },
```

</details>

<details>
<summary><b>Make animations faster or slower</b> (durations are in milliseconds)</summary>

Set a style's `duration` once to affect everything, or override just `open` or `close`:

```lua
window = {
    style = "paper",
    options = { paper = { duration = 800 } },                 -- opening and closing
    close   = { options = { paper = { duration = 300 } } },   -- snap shut faster
},
```

* `1000` = 1 second.
* `0` skips Hyprimate's transition and leaves Hyprland's own animation in place.
* For **Liquid** and **Swarm**, leaving `duration` unset preserves their natural physics timing.

</details>

<details>
<summary><b>Change the Swarm creature (or bring your own)</b></summary>

Built-in sprites are `"spider"` (default), `"cat"`, and `"bird"`—or pass a path to your own 4×2 sprite sheet PNG:

```lua
window = {
    style = "swarm",
    options = { swarm = { sprite = "cat", count = 120 } },
},
```

See [Swarm](Swarm) for all flocking and sprite options.

</details>

<details>
<summary><b>Tint Smoke to match your rice</b></summary>

Smoke inherits colors from the window by default. Give `color` a non-zero alpha (`0xAARRGGBB`) to tint it—the alpha byte controls tint strength rather than opacity:

```lua
window = {
    style = "smoke",
    options = { smoke = { color = 0xff7aa2f7, density = 1.4 } },
},
```

</details>

<details>
<summary><b>Make Paper glide smoothly instead of fluttering</b></summary>

```lua
window = {
    style = "paper",
    options = { paper = { move = { style = "glide" } } },
},
```

</details>

<details>
<summary><b>Turn on 3D workspace transitions</b></summary>

Workspace transitions are off by default so you can opt in when ready:

```lua
workspace = {
    enabled = true,
    style = "cube",
    options = { cube = { variant = "inside_out", duration = 650 } },
},
```

Or try a solar-system flight with [Planet Hop](Planet-Hop):

```lua
workspace = {
    enabled = true,
    style = "planet_hop",
    options = { planet_hop = { planet_layout = "solar_system" } },
},
```

</details>

<details>
<summary><b>Plug in a custom shader effect for just one action</b></summary>

You can keep a built-in style for everything else and swap in a custom effect package for just `open`, `close`, `move`, `resize`, `workspace`, or `wallpaper`:

```lua
window = {
    style = "cloth",
    close = {
        effect = "bundled:fade",
        effect_duration = 500,
        effect_parameters = '{"tint":[0.6,0.8,1.0]}',
    },
},
```

See [Custom Effects](Custom-Effects) to explore bundled packages and build your own.

</details>

---

## How Shared vs. Per-Animation Settings Work

Every window style has a **shared** table (`window.options.<style>`) that applies across opening, closing, and moving. Whenever you want one phase to behave differently, put that single setting under its specific table instead:

| Scope | Lua table |
| --- | --- |
| **Shared** (all phases) | `window.options.<style>` |
| **Opening only** | `window.open.options.<style>` |
| **Closing only** | `window.close.options.<style>` |
| **Moving only** | `window.movement.options.<style>` |

```lua
window = {
    style = "bubble",
    options = { bubble = { duration = 800 } },                 -- applies to all Bubble animations
    close   = { options = { bubble = { duration = 300 } } },   -- overrides closing only
}
```

* If you leave a shared setting unset, each phase keeps its own built-in default (which is why some reference tables list separate opening and closing defaults).
* A few options only exist for a single phase (such as Bubble's opening foam or Construction's movement variant). Each animation page clearly calls those out under **Opening only**, **Closing only**, or **While moving only**.

---

## Value Types at a Glance

| Type | Format | Example |
| --- | --- | --- |
| **Duration** | Milliseconds (`≥ 0`) | `600` (0.6 s); `0` falls back to Hyprland |
| **Amount / Strength** | Number (usually `0`–`1`, strengths up to `1.5`) | `0.65` (`0` disables that sub-effect) |
| **Color** | `0xAARRGGBB` (alpha first) | `0xff000000` (opaque black), `0x00000000` (transparent) |
| **Choice** | Quoted string | `"bottom"`, `"inside_out"` |
| **Switch** | Boolean | `true`, `false` |

---

## Choosing Screen Edges

**Liquid**, **Cloth**, and **Swarm** can enter and exit through monitor edges:

* **Liquid & Cloth:** The first window on a workspace opens from `default_animation_edge`. Later tiled windows use the edge on the side where they appear; floating windows use the nearest valid edge. On close, `side` chooses `"auto"`, `"nearest"`, `"origin"`, or a fixed edge (`"top"`, `"bottom"`, `"left"`, `"right"`). Set `edge_bounds = "work_area"` to align with the space inside your status bars instead of the full monitor. *(Cloth always opens in place, remembers its opening edge for `side = "origin"`, and travels past the real screen edge when closing.)*
* **Swarm:** Creatures can stream in from multiple edges at once. A lone window on a workspace uses `lone_window_sides` (a comma-separated list like `"top,left"`, or `"all"`); tiled windows use free edges facing away from neighbors, and floating windows use the nearest edge.

---

## Verifying Your Config

Hyprland translates nested Lua tables into colon-separated keys for `hyprctl` (`window.options.cloth.strength` → `plugin:hyprimate:window:options:cloth:strength`):

```sh
hyprctl configerrors
hyprctl getoption plugin:hyprimate:window:style
```

---

## Upgrading

* **From `liquid-glass`:** The plugin is now `hyprimate`. Update your `hyprpm` repository and move all settings under `plugin.hyprimate` (`plugin:hyprimate:*`); the old keys are no longer registered.
* **Swarm option renames:** `creature` is now `sprite`, and `responsiveness` is now `agility` (in both shared and per-animation tables).
* **Seconds → Milliseconds:** All durations are now in milliseconds with no upper cap. If an older config still uses seconds, multiply by `1000` (e.g., `0.6` → `600`, `0.8` → `800`).
* **Planet Hop layout cleanup:** Replace old `linear`/`dynamic` `planet_layout` values with `focused`, and remove removed keys (`skip_duration_mode`, `distance_scale`, `max_duration`, `adaptive_boundary`).
