# Building from source

You may build Vox for your own use, or to package it unchanged. Please read the [licence](https://github.com/Obscuratea/vox-obscurus/blob/main/LICENSE) before sharing a build.

## What you need

Rust, clang, cmake, Qt 6 (base, declarative, widgets), KWindowSystem, PipeWire and SoundTouch. Vox Pro also needs lilv.

On Arch:

```sh
sudo pacman -S --needed base-devel git rust clang cmake pipewire wireplumber \
  qt6-base qt6-declarative kwindowsystem soundtouch libnotify curl lilv
```

## Build and run

```sh
git clone https://github.com/Obscuratea/vox-obscurus
cd vox-obscurus
cargo run --release                   # Vox
cargo run --release --features pro    # Vox Pro
```

A build uses the same settings as an installed Vox, and only one of them can run at a time.

## Packages

- **Arch:** run `makepkg` in `packaging/`, or in `pro/packaging/` for Vox Pro.
- **Nix:** `nix build .#vox` or `nix build .#vox-pro`.
- **AppImage:** built by `Scripts/appimage.sh` in an Ubuntu 22.04 container. The [workflow](https://github.com/Obscuratea/vox-obscurus/blob/main/.github/workflows/appimage.yml) shows how.

| Variable at build time | What it does |
| --- | --- |
| `VOX_NIX=1` | For Nix builds: leaves updating to Nix, and looks for plugins in Nix profiles |
| `VOX_NO_KWINDOWSYSTEM=1` | Builds without KWindowSystem, so without blur behind the Glass theme |

## Tests

```sh
Scripts/test.sh          # Vox
Scripts/test.sh --pro    # Vox Pro
```

The recording tests also use `flac` and `ffmpeg`. [TESTING.md](https://github.com/Obscuratea/vox-obscurus/blob/main/TESTING.md) lists what is covered.

## Where things are

| Path | What it holds |
| --- | --- |
| `src/engine/` | PipeWire: streams, devices, programs and the mixer itself |
| `src/dsp.rs`, `src/peq.rs` | Gate, tone, compressor, pitch and parametric EQ |
| `src/recorder.rs` | WAV, FLAC and Opus |
| `src/plugins.rs`, `src/plug_*.rs` | Plugin hosting (Vox Pro) |
| `src/edition.rs` | Everything that differs between Vox and Vox Pro |
| `src/settings.rs` | The settings file and its limits |
| `src/bridge.rs` | Connects the interface to the engine |
| `qml/` | The interface |

Code contributions are not accepted, but [bug reports and ideas](https://github.com/Obscuratea/vox-obscurus/issues) are welcome.
