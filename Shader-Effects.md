# 🌈 Shader Effects (GLSL)

The fastest way to create a custom animation is a **GLSL ES 3.00 shader package**: a folder containing an `effect.json` manifest and a fragment (and optionally vertex) shader.

> [!NOTE]
> Hyprimate runs pure **OpenGL ES 3.0 / GLSL ES 3.00** shaders. There is no Burn My Windows compatibility layer or JavaScript runtime—ported shaders need to adapt to Hyprimate's uniforms and helper functions.

---

## Minimal Example: Tinted Fade

Create a folder (for example `~/.config/hypr/effects/my-fade/`) with two files:

**`effect.json`**

```json
{
  "version": 1,
  "events": ["open", "close"],
  "blur_mask": true,
  "parameters": {
    "tint": {
      "type": "vec3",
      "default": [1, 1, 1],
      "min": 0,
      "max": 1
    }
  },
  "fragment": "fade.frag"
}
```

**`fade.frag`** *(omit `#version`—Hyprimate injects the header, common uniforms, and helpers)*

```glsl
layout(location = 0) out vec4 color;

void main() {
    float coverage = hypr_event == 0 ? hypr_progress : 1.0 - hypr_progress;
    vec4 source = hypr_sample_source(hypr_window_uv());
    if (hypr_blur_mask) {
        float weight = source.r * coverage;
        color = vec4(weight);
        return;
    }
    color = vec4(source.rgb * tint, source.a) * coverage;
}
```

Then wire it into your Hyprland Lua config:

```lua
hl.config({
    plugin = {
        hyprimate = {
            window = {
                open = {
                    effect = "~/.config/hypr/effects/my-fade/effect.json",
                    effect_duration = 550,
                    effect_parameters = '{"tint":[0.75,0.9,1.0]}',
                },
            },
        },
    },
})
```

---

## Useful Things You Can Do in Shader Packages

* **Declare user-tweakable parameters** (`float`, `int`, `bool`, `vec2`, `vec3`, `vec4`) that users override via JSON in `effect_parameters`.
* **Chain multiple passes** with offscreen render targets, ping-pong feedback textures, custom vertex meshes, and depth testing (manifest `version: 2`).
* **Target any slot:** window `open`, `close`, `move`, `resize`, `workspace`, or continuous `wallpaper` shaders (`wallpaper.effect_duration = 0`).
* **Use `bundled:<name>` selectors** for any installed first-party example (`bundled:fade`, `bundled:wallpaper`, `bundled:refraction`, `bundled:diffusion`, `bundled:particles`, `bundled:reactive-water`, `bundled:reactive-burn`, and more).

---

## Full Specification & Examples

* **Complete Shader Manifest & GLSL ABI Reference:** [`docs/shaders.md`](https://github.com/JustinBacher/hyprimate/blob/main/docs/shaders.md)
* **Checked-in Example Packages:** [`examples/shaders/`](https://github.com/JustinBacher/hyprimate/tree/main/examples/shaders)
* **Next steps:** Add parallel simulations with [GPU Compute](GPU-Compute) or CPU state with [WASM Effects](WASM-Effects).
