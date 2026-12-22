# Vox

Vox is an audio mixer and router for Linux, built on PipeWire. It takes your microphones and your programs, lets you shape and mix them, and sends the result to your headphones, to virtual microphones that Discord or OBS can record, or to a file.

![Vox mixer](https://raw.githubusercontent.com/Obscuratea/vox-obscurus/main/docs/screenshots/mixer.png)

*Some screenshots in this wiki are from an older version. The layout is the same, but "Listen" and "Send" are now called "A busses" and "B busses".*

## Start here

1. [Installation](Installation): AppImage, Arch package or NixOS flake
2. [Quick start](Quick-Start): your mic in Discord and your programs in your headphones
3. [How Vox works](How-Vox-Works): inputs, busses and the order sound passes through them

## Find what you need

| I want to… | Page |
| --- | --- |
| Set up Discord, OBS, music or whole-screen sharing | [Recipes](Recipes) |
| Send one program somewhere else | [Programs and routing](Programs-and-Routing) |
| Make my mic sound better | [Effects](Effects), [Parametric EQ](Parametric-EQ) |
| Switch between setups | [Scenes](Scenes) |
| Use push to talk or a mute key | [Muting, shortcuts and tray](Muting-Shortcuts-and-Tray) |
| Record | [Recording](Recording) |
| Know what a setting does | [Settings](Settings) |
| Use LV2, CLAP or VST3 plugins | [Vox Pro and plugins](Vox-Pro-and-Plugins) |
| Fix a problem | [Troubleshooting](Troubleshooting), [FAQ](FAQ) |

## Vox and Vox Pro

Both are free, built from the same code and released together. Vox Pro has more channels and a plugin rack.

| | Vox | Vox Pro |
| --- | --- | --- |
| Hardware inputs | up to 5 | up to 6 |
| Virtual inputs | up to 6 | up to 8 |
| A busses (headphones, speakers) | up to 5 | up to 6 |
| B busses (virtual mics) | up to 3 | up to 4 |
| Plugins (LV2, CLAP, VST3) | no | up to 6 per channel |
| Starting theme | Night | Gold |

Everything else in this wiki applies to both. Run one or the other, not both at once.

This wiki describes version 0.6.3.
