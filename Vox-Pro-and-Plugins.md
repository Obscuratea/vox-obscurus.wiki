# Vox Pro and plugins

Vox Pro is Vox with more channels and a plugin rack. It is free, comes from the same code and is in the same releases, as the files that start with `vox-pro`. See the [comparison](Home#vox-and-vox-pro).

It keeps its own settings in `~/.config/vox-pro`, and its devices are called *Vox Pro Apps*, *Vox Pro B1 (Mic)* and so on. Run Vox or Vox Pro, not both at once.

![The plugin rack](https://raw.githubusercontent.com/Obscuratea/vox-obscurus/main/pro/docs/screenshots/rack.png)

## Getting plugins

Vox Pro runs **Linux** plugins in LV2, CLAP and VST3 format. None are included. On Arch, for example:

```sh
sudo pacman -S lsp-plugins calf x42-plugins dragonfly-reverb
```

Then press **Rescan** in the rack or in **Settings → Plugins**.

You can also drop a `.clap`, `.vst3` or `.lv2` onto the open rack. Vox Pro copies it into your own plugin folder. Drop a `.vst3` or `.lv2` folder whole.

## Using the rack

1. Press **FX** on a strip with no plugins, or **Open the rack** in the inspector.
2. Search or pick a category, then click a plugin to add it.
3. Click a plugin in the chain to see its controls.

Each channel holds up to six plugins, and they run from top to bottom. The **⋮** menu moves or removes one. Each plugin has its own switch, and the **FX** switch bypasses the whole chain.

Vox Pro draws the controls itself, so a plugin's own window isn't shown. **Defaults** resets the selected plugin.

## Plugins that aren't listed

- Windows plugins
- Instruments, generators, analysers and MIDI plugins
- Plugins that aren't mono or stereo effects, such as surround ones

## Where it looks

| Format | Folders |
| --- | --- |
| LV2 | `~/.lv2`, and `lv2` in `/usr/lib`, `/usr/lib64`, `/usr/local/lib`, `/usr/local/lib64` and `/usr/lib/x86_64-linux-gnu` |
| CLAP | `~/.clap`, and `clap` in `/usr/lib`, `/usr/lib64` and `/usr/local/lib` |
| VST3 | `~/.vst3`, and `vst3` in `/usr/lib`, `/usr/lib64` and `/usr/local/lib` |

The NixOS build also looks in your Nix profiles.

To add folders, set these before starting Vox Pro, separated by colons:

- `VOX_PLUGIN_PATH` or `CLAP_PATH` for CLAP, `VOX_PLUGIN_PATH` for VST3
- `LV2_PATH` for LV2. This one **replaces** the default folders, so include those you still need.

## When a plugin crashes

Plugins run inside Vox Pro, so a bad one can take it down.

- **It crashed while loading:** the next start comes up with all plugins off. Remove the one you added last, then click **Plugins are off after a crash · switch on** in the status bar. Your other plugins keep their settings.
- **It crashed while being scanned:** Vox Pro leaves that file out from then on. To try it again, for example after updating the plugin, delete its line from `~/.cache/vox-pro/plugin-blacklist` and press **Rescan**.

If you remove a plugin from your system, its place in the chain and its settings are kept in case it comes back.
