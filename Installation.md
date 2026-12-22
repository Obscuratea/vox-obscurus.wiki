# Installation

## Requirements

- **PipeWire 0.3.77 or newer**, with WirePlumber. To check, run `pactl info | grep "Server Name"`: the answer should mention PipeWire.
- A 64-bit x86 PC. ARM is not supported yet.
- Graphics with OpenGL 2.1 or newer, and about 300 MB of free memory.

| Works | Too old, or uses PulseAudio |
| --- | --- |
| Arch, CachyOS, Fedora, Bazzite, SteamOS, Ubuntu 24.04+, Linux Mint 22+, Debian 13, openSUSE Tumbleweed | Ubuntu 22.04, Linux Mint 21, Debian 12 |

[TESTING.md](https://github.com/Obscuratea/vox-obscurus/blob/main/TESTING.md#other-distributions) lists the systems the AppImage was tested on.

## Which file?

Everything is on the [Releases page](https://github.com/Obscuratea/vox-obscurus/releases). Each release has both editions: `vox-obscurus-…` files are Vox and `vox-pro-…` files are Vox Pro.

## AppImage (any distribution)

```sh
chmod +x vox-obscurus-*-x86_64.AppImage
./vox-obscurus-*-x86_64.AppImage
```

Keep the file somewhere permanent that you can write to, such as `~/Applications`, because the updater replaces it in place. To add it to your app menu, use [Gear Lever](https://flathub.org/apps/it.mijorus.gearlever) or your desktop's own AppImage support.

The AppImage can't blur the desktop behind the Glass theme on KDE Plasma. The window is still see-through.

## Arch, CachyOS, EndeavourOS, Manjaro

```sh
sudo pacman -U vox-obscurus-*-x86_64.pkg.tar.zst
```

## NixOS

Try it without installing:

```sh
nix run github:Obscuratea/vox-obscurus/stable            # Vox
nix run github:Obscuratea/vox-obscurus/stable#vox-pro    # Vox Pro
```

To install it, add the flake to your system flake's inputs and the package to your packages:

```nix
inputs.vox.url = "github:Obscuratea/vox-obscurus/stable";
environment.systemPackages = [ vox.packages.x86_64-linux.vox ];   # or vox-pro
```

The `stable` branch follows the newest release. **Start with the computer** needs Vox installed this way, not just run with `nix run`.

## Check a download

Each file has a matching `.sha256` file. With both in the same folder:

```sh
sha256sum -c vox-obscurus-*.sha256
```

## Updating

Vox looks for a new version once at launch and puts a dot on the Settings button when there is one. Go to **Settings → About** and press **Update**. The download is checked against its checksum before it is installed, and your settings are not touched.

| Installed as | What happens |
| --- | --- |
| AppImage | The file is replaced in place. No password needed. |
| Arch package | Your desktop asks for your password, then pacman installs it. |
| NixOS | Vox only tells you. Run `nix flake update vox` and rebuild. |

To stop the check at launch, turn off **Settings → Behaviour → Check for updates**.

## Uninstalling

1. Turn off **Settings → Behaviour → Start with the computer**, then quit Vox.
2. Delete the AppImage, run `sudo pacman -R vox-obscurus`, or remove the package from your Nix configuration.
3. To delete your settings as well, remove `~/.config/vox-obscurus`.

For Vox Pro, use `vox-pro` in place of `vox-obscurus`.

**Next:** [Quick start](Quick-Start)
