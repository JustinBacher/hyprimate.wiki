# 🔧 Troubleshooting

Most issues come down to plugin loading order, a Hyprland version mismatch, or Hyprland's built-in wobble fighting Hyprimate. Start with the quick table below.

> [!TIP]
> **First command to run when anything feels off:** `hyprctl configerrors` — it immediately reports typos, unregistered options, or out-of-range values.

## Common Issues

| Problem | How to fix it |
| --- | --- |
| **Nothing animates** | Run `hyprctl plugin list` and make sure `hyprimate` appears. If it's missing, run `hyprpm reload`. Also check that `window.enabled` isn't set to `false`. |
| **Plugin stopped loading after a Hyprland update** | Plugins must match your exact Hyprland build. Run `hyprpm update` to rebuild Hyprimate against the new version (or update/rebuild your Nix flake). |
| **"Unknown option" errors for `plugin:hyprimate:*` right after installing** | Hyprimate registers its config options when it loads. Load the plugin once (`hyprpm reload`), then reload your Hyprland config. |
| **Windows wobble twice or look distorted** | Disable Hyprland's built-in wobble: `decoration = { wobble = { enabled = false } }`. Hyprland's normal window and workspace animations can stay enabled. |
| **Workspace transitions don't play** | Workspace transitions are off by default. Enable them explicitly with `workspace = { enabled = true, style = "cube" }` (or `"rotation"`, `"planet_hop"`, `"lava"`). |
| **Animations feel way too fast (or instant) after upgrading** | Durations are in **milliseconds**, not seconds. If an older config used seconds (e.g. `0.6`), multiply by `1000` (`600`). Setting a duration to `0` skips Hyprimate's animation. |
| **Upgrading from `liquid-glass`** | The plugin was renamed to `hyprimate` and all keys moved under `plugin:hyprimate:*`. See [Upgrading](Configuration-Guide#upgrading). |
| **Hyprland crashes** | Disable the plugin right away with `hyprpm disable hyprimate`, then [open a bug report](https://github.com/JustinBacher/hyprimate/issues) with your Hyprland version and logs. |

---

## Useful Diagnostic Commands

Run these in a terminal to inspect Hyprimate's state:

```sh
# Confirm the plugin is loaded
hyprctl plugin list

# Check for invalid keys, typos, or out-of-range values
hyprctl configerrors

# Inspect the active value of any setting (Lua dots become colons)
hyprctl getoption plugin:hyprimate:window:style
hyprctl getoption plugin:hyprimate:workspace:enabled
```

---

## Still Stuck?

If none of the above solves it, [open an issue](https://github.com/JustinBacher/hyprimate/issues) and include:

* Your Hyprland version (`hyprctl version`)
* How you installed Hyprimate (`hyprpm`, Nix, or manual build)
* Your `plugin.hyprimate` config block
* Output of `hyprctl configerrors`
