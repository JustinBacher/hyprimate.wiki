# 📦 Requirements

Because Hyprimate compiles locally against your installed Hyprland headers, you need:

* **Hyprland 0.57+** (with the Lua configuration API)
* A **C++26-capable compiler** (GCC 16+ or Clang 19+, matching Hyprland itself)
* Standard OpenGL ES 3.0+ / EGL drivers (already required by Hyprland)

Hyprland's own packages pull in OpenGL ES, EGL, Cairo, and (except on openSUSE) Lua 5.5, so those aren't repeated below.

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
* **For building Hyprimate:** `ninja`, `pkg-config`, and development headers for `libpng`, `nlohmann-json` (3.11+), Hyprland itself, and Lua 5.5 (if Hyprland's dev package doesn't pull it in).

### WebAssembly Runtime Dependencies (Source Builds)

The Nix flake handles Wasmtime and the WASI SDK automatically. When building from source with WASM package support (`HYPRIMATE_ENABLE_WASM=ON`, used by `hyprpm.toml` and `wasm-swarm`), the build also requires:

* **Wasmtime 51 C API SDK** (`WASMTIME_ROOT`)
* **WASI SDK** (`WASI_SDK_PATH`)

See [WASM Effects](WASM-Effects) for exact setup details.

---

Ready to install? Head to [Getting Started](Getting-Started).
