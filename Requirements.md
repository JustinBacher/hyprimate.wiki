# 📦 Requirements

Source builds require at least one supported compositor with its development dependencies. CMake detects available backends automatically; Hyprland is the only supported backend today.

**Common source-build requirements:**

* A **C++26-capable compiler** (GCC 16+ or Clang 19+)
* CMake, Ninja, pkg-config, and development headers for `libpng` and `nlohmann-json` (3.11+)
* The WASI SDK and Wasmtime C API SDK described below

**Hyprland backend requirements:**

* **Hyprland 0.57+** (with the Lua configuration API), its development headers and matching `Hyprland` executable
* Lua 5.5 development files
* EGL and OpenGL ES 3.0 development files and drivers

Hyprland plugins must match the installed Hyprland build. Hyprland packages generally pull in OpenGL ES, EGL, Cairo, and (except on openSUSE) Lua 5.5, so those aren't repeated below.

---

## Packages by Distro

| Distro | What to install |
| --- | --- |
| **Arch**, Manjaro, EndeavourOS, CachyOS | `sudo pacman -S --needed hyprpm git ninja pkgconf gcc libpng nlohmann-json` |
| **Debian** unstable / testing | `sudo apt install hyprland-dev git cmake meson cpio ninja-build pkg-config g++ libpng-dev nlohmann-json3-dev` |
| **openSUSE** Tumbleweed | `sudo zypper install hyprland-devel git cmake ninja gcc-c++ pkgconf-pkg-config libpng16-devel nlohmann_json-devel lua55-devel`<br>openSUSE does not package `hyprpm`, so use [Build from Source](Getting-Started#option-3-build-from-source). |
| **NixOS** | Nothing extra needed—use the [Nix flake](Getting-Started#option-2-install-with-nix). |
| **Fedora, Ubuntu, Alpine, others** | Current stable releases ship a Hyprland older than 0.57. Install Hyprland 0.57+ first (for example via [Hyprland's Nix setup](https://wiki.hypr.land/nix/hyprland-on-any-distro-using-nix)), then install the generic dependencies below. |

> [!NOTE]
> Debian and openSUSE package lists are taken from those distros' package indexes and haven't been verified on every fresh install. If a package name has changed, please [open an issue](https://github.com/JustinBacher/hyprimate/issues).

---

## Any Other Distro

Install:

* **For `hyprpm`:** `git`, `cmake`, `meson`, `cpio`
* **For building Hyprimate:** the common source-build requirements and development files for a supported compositor, as listed above. For Hyprland, install its headers and executable, Lua 5.5, EGL and OpenGL ES 3.0 development files if they are not already present.

### WebAssembly Runtime Dependencies (Source Builds)

When building from source with WASM package support (always on), the build also needs a WASI SDK and the Wasmtime 51 C API SDK. On Linux x86_64/aarch64, CMake downloads pinned, hash-checked copies automatically on first configure when usable ones are not found (network required; reused on later configures and by `hyprpm update`) — nothing extra to install. To provide your own instead, install them and set `WASI_SDK_PATH` / `WASMTIME_ROOT`, or pass `-DHYPRIMATE_FETCH_WASM_SDKS=OFF` to require manual setup.

See [WASM Effects](WASM-Effects) for exact versions.

---

## Portable GLES 2.0 Runtime Compatibility

Hyprland 0.57+ requires **OpenGL ES 3.0+**, so running Hyprimate as a Hyprland plugin always uses the GLES 3.0+ path. The optional GLES 2.0 compatibility backend applies to the **compositor-independent shader and compute runtime** when an embedding host supplies a live OpenGL ES 2.0 context.

### Hardware & Precision Floor

* **`GL_FRAGMENT_PRECISION_HIGH` (required for admission):** The GLES 2.0 runtime requires fragment `highp float` support (`GL_FRAGMENT_PRECISION_HIGH`). Fragment-`mediump`-only GPUs (such as Mali-400 or VideoCore IV) are cleanly declined at admission time so the caller falls back to ordinary presentation without GL errors.
* **`highp` range/precision gate (for 32-bit `uint` emulation & packed compute):** Stages that use emulated 32-bit `uint` arithmetic or packed `uint32` compute fields additionally require queried `highp` float precision of at least 23 bits (`range >= [16, 32]`) and `highp` int range `>= [31, 30]`. Ordinary raster effects (for example, `fade`) only require `GL_FRAGMENT_PRECISION_HIGH`.

### Optional Sidecar Build & Install Flags

GLES 2.0 shader translation lives in the optional `libhyprimate-gles2-compat.so` sidecar so `hyprimate.so` carries zero `glslang` or `SPIRV-Cross` symbols. **GLES 3.0+ paths never load `libhyprimate-gles2-compat.so`.**

* Pass `-DHYPRIMATE_INSTALL_GLES2_COMPAT=ON` at configure time to install `libhyprimate-gles2-compat.so` alongside the library (and `-DHYPRIMATE_BUILD_GLES2_COMPILER=ON` if an existing build tree cached it `OFF`).

### Supported GLES 2.0 Subset & Known Boundaries

**Supported on GLES 2.0:**
* Ordered multi-pass raster pipelines (including persistent/ping-pong `initialize`, `update`, and `render` phases)
* Native (`GL_EXT_draw_buffers`) and automatically split multi-render-target (MRT) passes
* Immutable R8 3D volume textures lowered to 2D tile atlases
* Static `gl_VertexID` meshes and `GL_DEPTH_COMPONENT16` depth testing (single-pass and shared multi-pass)
* Byte-exact packed `uint32` GPU compute (`RGBA8` packing) and raster `Program::bind_field` sampling (`texelFetch` / `hc_read_*`)

**Explicitly excluded on GLES 2.0 (declined cleanly):**
* Floating-point compute fields
* Dynamic VBOs / UBOs, indexed/instanced meshes
* WASM-driven effects (`wasm-*`)
* Environment and workspace capture
* Transform feedback

---

Ready to install? Head to [Getting Started](Getting-Started).
