# 🚀 Getting Started

Hyprimate supports **Hyprland 0.57+** (using the Lua config). If you're missing build dependencies on your distro, check [Requirements](Requirements) first.

> [!IMPORTANT]
> Hyprland plugins must match your exact Hyprland build. Whenever Hyprland updates, run `hyprpm update` (or rebuild your Nix flake / manual build) so Hyprimate stays in sync.

---

## Option 1: Install with `hyprpm`

1. **Add, enable, and load Hyprimate:**

   ```sh
   hyprpm update
   hyprpm add https://github.com/JustinBacher/hyprimate
   hyprpm enable hyprimate
   hyprpm reload
   ```

2. **Load it automatically on login** by adding this to your Hyprland Lua config:

   ```lua
   hl.on("hyprland.start", function()
       hl.exec_cmd("hyprpm reload -n")
   end)
   ```

   If you use Hyprland's permission system, also grant `hyprpm` permission to load plugins:

   ```lua
   hl.permission("/usr/(bin|local/bin)/hyprpm", "plugin", "allow")
   ```

---

## Option 2: Install with Nix

Add Hyprimate as a flake input and make it follow your Hyprland input so versions always match:

```nix
inputs = {
  hyprland.url = "github:hyprwm/Hyprland/v0.57.2";
  hyprimate = {
    url = "github:JustinBacher/hyprimate";
    inputs.hyprland.follows = "hyprland";
  };
};
```

Then add the package to your Hyprland plugins in Home Manager:

```nix
wayland.windowManager.hyprland.plugins = [
  inputs.hyprimate.packages.${pkgs.stdenv.hostPlatform.system}.hyprimate
];
```

The `hyprimate` package remains available for existing configurations. For a deterministic Hyprland-only choice, use `hyprimate-hyprland` instead. The default package includes all packaged compositor backends for the system (currently just Hyprland), so `nix build` needs no compositor selection.

---

## Option 3: Build from Source

Direct CMake builds automatically select all supported compositor backends whose development requirements are available. At least one must be available; Hyprland is the only backend today. To require Hyprland explicitly instead, add `-DHYPRIMATE_COMPOSITORS=hyprland` to the configure command.

```sh
git clone https://github.com/JustinBacher/hyprimate && cd hyprimate
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo -DBUILD_TESTING=OFF
cmake --build build --target hyprimate-distribution
hyprctl plugin load "$PWD/build/hyprimate.so"
```

To load your manual build automatically from your Hyprland Lua config:

```lua
hl.plugin.load("/absolute/path/to/hyprimate/build/hyprimate.so")
```

> [!TIP]
> If you also want to install the bundled shader packages and sprites into a prefix, pass `-DCMAKE_INSTALL_PREFIX="$HOME/.local"` at configure time and run `cmake --install build`.

---

## First-Time Setup & Verification

1. **Load the plugin before adding `plugin.hyprimate` options** to your Lua config—Hyprimate registers its settings when it loads.
2. **Disable Hyprland's built-in wobble** so the two don't fight each other:

   ```lua
   hl.config({
       decoration = { wobble = { enabled = false } },
       plugin = {
           hyprimate = {
               window = { style = "cloth" },
           },
       },
   })
   ```

3. **Verify everything loaded cleanly:**

   ```sh
   hyprctl plugin list
   hyprctl configerrors
   hyprctl getoption plugin:hyprimate:window:style
   ```

---

## Next Steps

* Browse styles in the sidebar or jump straight into the [Configuration Guide](Configuration-Guide).
* Turn on 3D [Cube](Cube) or [Rotation](Rotation) workspace transitions.
* Hit a snag? Check [Troubleshooting](Troubleshooting).
