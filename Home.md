# ✨ Welcome to the Hyprimate Wiki

Hyprimate brings tactile, GPU-rendered physics and expressive motion to [Hyprland](https://hyprland.org/)—making windows flow, drape, crumple, burst, scatter, and burn, and turning workspace switches into 3D cubes, spinning wheels, planetary flights, and molten terrain.

> [!TIP]
> New to Hyprimate? Start with **[Getting Started](Getting-Started)**, then jump to the **[Configuration Guide](Configuration-Guide)** to switch styles in 30 seconds.

---

## 🧭 Where do you want to start?

| Goal | Go here |
| --- | --- |
| 🚀 **Install Hyprimate** with `hyprpm`, Nix, or from source | [Getting Started](Getting-Started) · [Requirements](Requirements) |
| 🎨 **Switch styles & tweak settings** without memorizing keys | [Configuration Guide](Configuration-Guide) |
| 📖 **Look up a specific option**, default, or range | [Configuration Reference](Configuration-Reference) |
| ⚡ **Create your own animations** with GLSL, GPU compute, or WASM | [Custom Effects](Custom-Effects) |
| 🔧 **Fix a quirk** or check why something isn't animating | [Troubleshooting](Troubleshooting) |

---

## 🪟 Window Animations

Pick one style and your windows use it when they **open**, **move**, and **close** (each can be enabled or tuned independently).

| Style | Vibe | Status |
| --- | --- | --- |
| [**💧 Liquid**](Liquid) | Viscous stretches, edge pop-outs, and draining splashes | Default |
| [**🧵 Cloth**](Cloth) | Soft curtains that drape, sway, and ripple in the breeze | Ready |
| [**📄 Paper**](Paper) | Origami-style unfolding, crumpling, fluttering, and gliding | Ready |
| [**🕷️ Swarm**](Swarm) | Hundreds of tiny creatures carrying your windows around | Ready |
| [**🫧 Bubble**](Bubble) | Shimmering iridescent soap film that inflates and pops | Ready |
| [**💨 Smoke**](Smoke) | Window-tinted wisps that unravel, trail, and condense back | Ready |
| [**🏗️ Construction**](Construction) | A tiny crew building, hauling, craning, and clearing windows | Experimental |
| [**🔥 Burn**](Burn) | Igniting pages with embers, falling ash, and scorched wallpaper | Work in progress |

## 🌌 Workspace Transitions

Off by default—enable with `workspace = { enabled = true, style = "..." }`.

| Transition | Vibe | Status |
| --- | --- | --- |
| [**🎡 Rotation**](Rotation) | Workspaces turn smoothly like the spokes of a wheel | Ready |
| [**🧊 Cube**](Cube) | Workspaces wrap onto a 3D cube or the inside walls of a room | Ready |
| [**🪐 Planet Hop**](Planet-Hop) | Every workspace becomes a planet and the camera flies between worlds | Work in progress |
| [**🌋 Lava**](Lava) | The desktop superheats into flowing magma, cracks, and drifting plates | Work in progress |

---

## ⚡ Build Your Own

Don't see the animation you're imagining? Author custom window, workspace, and live shader wallpaper effects using **GLSL ES 3.00**, **portable GPU compute**, and **WebAssembly**.

> [!NOTE]
> Ready to experiment? Head to **[Custom Effects](Custom-Effects)** to try bundled packages or build your first shader.
