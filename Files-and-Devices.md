# Files and devices

For Vox Pro, use `vox-pro` in place of `vox-obscurus`.

## Files

| Path | What it is |
| --- | --- |
| `~/.config/vox-obscurus/settings.json` | Everything: channels, effects, scenes, presets and settings |
| `~/.config/vox-obscurus/settings.json.bak` | Copy of the settings from the last good start |
| `~/.config/vox-obscurus/settings.json.broken` | Settings Vox couldn't read, kept so nothing is lost |
| `~/.config/vox-obscurus/app-routes.json` | Which program goes to which input |
| `~/.config/autostart/vox-obscurus.desktop` | Made by **Start with the computer** |
| `~/.cache/vox-obscurus/update/` | Used while updating |
| `~/.cache/vox-pro/plugin-blacklist` | Plugins left out after a crash *(Vox Pro)* |
| `~/Music/Vox/` | Recordings |

If you set `XDG_CONFIG_HOME` or `XDG_CACHE_HOME`, Vox uses those instead of `~/.config` and `~/.cache`.

**Back up or move your setup:** quit Vox and copy the `~/.config/vox-obscurus` folder. On another computer you will have to pick your hardware devices again.

**Editing by hand:** quit Vox first, because it writes its own copy when it closes. Values out of range are corrected at the next start.

## Device names

Programs show the name on the left. Command-line tools and config files use the one on the right.

| Shown as | PipeWire name (Vox) | PipeWire name (Vox Pro) |
| --- | --- | --- |
| Vox Apps | `vox_obscurus_apps` | `vox_pro_apps` |
| Vox Media | `vox_obscurus_media` | `vox_pro_media` |
| Vox B1 (Mic) | `vox_obscurus_b1` | `vox_pro_b1` |

The others follow the same pattern. In Vox Pro the shown names start with *Vox Pro*.

For example, to start one program on Media, if it plays through PulseAudio:

```sh
PULSE_SINK=vox_obscurus_media firefox
```

You may also see `vox_obscurus_in1` or `vox_obscurus_out_a1` in tools such as `pw-top`. Those are Vox's own connections, not devices to use.
