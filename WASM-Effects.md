# 🧩 WASM Effects

Need complex CPU-side state, custom physics solvers, procedural meshes, or off-thread simulation? Manifest **version 2** lets an effect package embed a **WebAssembly (`wasm32`)** module alongside its GLSL shaders and GPU compute passes.

WASM modules run via Wasmtime without direct access to Hyprland or OpenGL—instead, they exchange structured frame/geometry buffers with Hyprimate through a clean C ABI.

---

## What a WASM Manifest Looks Like

```json
{
  "version": 2,
  "events": ["open", "close"],
  "wasm": { "path": "simulation.wasm", "abi": 1 },
  "passes": [
    { "name": "start", "phase": "initialize", "cpu": "start" },
    { "name": "simulate", "phase": "update", "cpu": "step" },
    { "name": "draw", "fragment": "render.frag", "outputs": ["output"] }
  ]
}
```

---

## Compiling a Standalone WASM Module

Any toolchain that emits freestanding core `wasm32` (no WASI host imports or libc calls) works. With Clang and LLD:

```sh
clang --target=wasm32 -O2 -ffreestanding -I /path/to/hyprimate/examples/shaders \
  -c simulation.c -o simulation.o
wasm-ld --no-entry --export-memory simulation.o -o simulation.wasm
```

Distribute the manifest, `.wasm`, shaders, and assets together—end users don't need Clang or the SDK to run your package.

---

## Building Hyprimate with WASM Support

If you install via the Nix flake, Wasmtime 51 and the WASI SDK are wired up automatically. For manual CMake builds:

```sh
WASI_SDK_PATH=/opt/wasi-sdk cmake -S . -B build-wasm -G Ninja \
  -DHYPRIMATE_ENABLE_WASM=ON -DWASMTIME_ROOT=/path/to/wasmtime-c-api \
  -DBUILD_TESTING=ON
cmake --build build-wasm --target hyprimate
```

Make sure Wasmtime's shared library is discoverable by the dynamic loader when Hyprland loads the plugin.

---

## Package Author SDK & Full ABI Reference

Authors who want to build and validate packages outside the Hyprimate source tree can use the **Package Author SDK**, which bundles the C headers, build helper, and `hyprimate-validate` offscreen validator.

* **Complete WASM ABI v1, Pre-Paint & Worker Profiles:** [`docs/wasm-effects.md`](https://github.com/JustinBacher/hyprimate/blob/main/docs/wasm-effects.md)
* **Package Author SDK Guide:** [`sdk/README.md`](https://github.com/JustinBacher/hyprimate/blob/main/sdk/README.md)
* **Example WASM Packages:** [`examples/shaders/wasm-compute`](https://github.com/JustinBacher/hyprimate/tree/main/examples/shaders/wasm-compute), [`examples/shaders/wasm-mesh`](https://github.com/JustinBacher/hyprimate/tree/main/examples/shaders/wasm-mesh), [`examples/shaders/wasm-indexed`](https://github.com/JustinBacher/hyprimate/tree/main/examples/shaders/wasm-indexed)
