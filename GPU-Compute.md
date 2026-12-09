# 🧮 GPU Compute

When your effect needs thousands of particles, cellular grids, or persistent fields updated every frame, Hyprimate's **portable GPU compute** runs simulation kernels right alongside your rendering passes—with no extra EGL context and no CPU readback.

The same kernel source runs on both:

* **Native GLES 3.2 compute shaders** when supported by your GPU/driver
* **Portable GLES 3.0 raster fallback (SLIBS)** automatically on GLES 3.0 drivers

---

## Try the Bundled Compute Examples

Hyprimate includes two ready-to-run GLSL-only compute packages in [`examples/shaders/`](https://github.com/JustinBacher/hyprimate/tree/main/examples/shaders):

* **`compute-stencil`** — 2D diffusion field (works for windows *and* continuous shader wallpapers)
* **`compute-particles`** — 16,384 seeded particles simulated on the GPU and rendered with instanced triangles

```lua
hl.config({
    plugin = {
        hyprimate = {
            window = {
                open  = { effect = "bundled:compute-stencil", effect_duration = 850, effect_parameters = '{"diffusion":0.20}' },
                close = { effect = "bundled:compute-particles", effect_duration = 850 },
            },
            -- Or run compute-stencil continuously as a live wallpaper:
            -- wallpaper = { effect = "bundled:compute-stencil", effect_duration = 0 },
        },
    },
})
```

---

## How Portable Compute Works

1. **Declare typed `fields`** in your `effect.json` (persistent or transient 2D buffers).
2. **Write `kernel` passes** using injected `hc_read_*` helpers to read input fields and write outputs. (Kernels cannot read and write the same side of a field at once, and GLSL preprocessor directives aren't allowed inside kernel sources.)
3. **Sample those fields** directly in your normal vertex or fragment shaders to draw particles, trails, ripples, or distortions.

---

## Full Specification & Examples

* **Complete Portable Compute ABI & Constraints:** [`docs/compute.md`](https://github.com/JustinBacher/hyprimate/blob/main/docs/compute.md)
* **Compute Examples:** [`examples/shaders/compute-stencil`](https://github.com/JustinBacher/hyprimate/tree/main/examples/shaders/compute-stencil), [`examples/shaders/compute-particles`](https://github.com/JustinBacher/hyprimate/tree/main/examples/shaders/compute-particles), and [`examples/shaders/wasm-compute`](https://github.com/JustinBacher/hyprimate/tree/main/examples/shaders/wasm-compute)
* **Combining with CPU logic:** See [WASM Effects](WASM-Effects).
