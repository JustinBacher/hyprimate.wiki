# ⚡ Custom Effects

Don't see the animation you're picturing? **You can build your own.**

Hyprimate has a declarative effect package system that lets you author custom animations for:

* **Window events:** `window.open.effect`, `window.close.effect`, `window.move.effect`, `window.resize.effect`
* **Workspace transitions:** `workspace.effect`
* **Live shader wallpapers:** `wallpaper.effect`

> [!WARNING]
> Effect packages are **trusted code** that executes directly on your GPU and is not sandboxed. Only run packages you wrote or trust.

---

## Three Ways to Build

Start as simple as a single fragment shader, and layer on GPU compute or WebAssembly only when your effect needs it:

| Building block | Best for | Guide |
| --- | --- | --- |
| **GLSL ES 3.00 Shaders** | Fades, warps, distortion, lighting, refractive glass, custom blends | [Shader Effects](Shader-Effects) |
| **Portable GPU Compute** | Particle systems, fluid/diffusion grids, persistent per-cell simulations | [GPU Compute](GPU-Compute) |
| **WebAssembly (WASM)** | Stateful physics, procedural meshes, custom geometry, off-thread workers | [WASM Effects](WASM-Effects) |

One package can freely combine all three—for example, a WASM module steering physics, a compute kernel advancing thousands of particles, and a GLSL pass drawing the final frame.

---

## Try Bundled Examples Right Away

When installed with `cmake --install` (including via `hyprpm` or the Nix flake), Hyprimate ships ready-to-try example packages under the `bundled:` prefix:

```lua
hl.config({
    plugin = {
        hyprimate = {
            window = {
                open  = { effect = "bundled:fade", effect_duration = 500, effect_parameters = '{"tint":[0.7,0.9,1.0]}' },
                close = { effect = "bundled:fade", effect_duration = 400 },
            },
            -- workspace = { enabled = true, effect = "bundled:rotation" },
            -- wallpaper = { effect = "bundled:wallpaper", effect_duration = 0 },
        },
    },
})
```

You can also point any `.effect` setting directly at a local `effect.json` path (absolute, relative, or `~/`).

Browse all checked-in examples in [`examples/shaders/`](https://github.com/JustinBacher/hyprimate/tree/main/examples/shaders) on GitHub—including `fade`, `motion`, `refraction`, `diffusion`, `particles`, `compute-stencil`, `compute-particles`, `reactive-burn`, `reactive-water`, `wasm-compute`, and more!

---

## Authoring Guides & Canonical Specs

* **[Shader Effects](Shader-Effects)** — Build your first `effect.json` + GLSL package *(full spec: [`docs/shaders.md`](https://github.com/JustinBacher/hyprimate/blob/main/docs/shaders.md))*
* **[GPU Compute](GPU-Compute)** — Write portable compute kernels that run on both GLES 3.2 compute and GLES 3.0 raster *(full spec: [`docs/compute.md`](https://github.com/JustinBacher/hyprimate/blob/main/docs/compute.md))*
* **[WASM Effects](WASM-Effects)** — Add stateful CPU logic and use the standalone Package Author SDK *(full specs: [`docs/wasm-effects.md`](https://github.com/JustinBacher/hyprimate/blob/main/docs/wasm-effects.md) & [`sdk/README.md`](https://github.com/JustinBacher/hyprimate/blob/main/sdk/README.md))*
