# Settings

Changes apply straight away unless marked *next start*. For those, quit Vox and start it again.

![Settings](https://raw.githubusercontent.com/Obscuratea/vox-obscurus/main/docs/screenshots/settings.png)

## Layout

| Setting | Default | What it does |
| --- | --- | --- |
| Hardware inputs, Virtual inputs, A busses, B busses | | How many of each. **−** removes the last one. |
| Strip detail | Comfortable | Compact shows only the fader, meter and mute |
| Show hardware inputs, virtual inputs, busses | on | Same as the switches in the top bar |
| Fit detail to window size | on | Slims strips in a narrow window. Off keeps them full and scrolls. |
| Open the inspector on select | on | Clicking a strip opens the inspector |

## Appearance

| Setting | Default | What it does |
| --- | --- | --- |
| Theme | Night (Vox), Gold (Vox Pro) | Night, Glass, Light or Gold |
| Picture background | off | Uses your picture, and takes the accent colours from it except in Glass |
| Blur what is behind the window | on | For the Glass theme on KDE Plasma. Not in the AppImage. |
| Follow the system accent colour | off | Uses your desktop's accent colour |
| Meters | Gradient | Gradient, Segments or Solid |
| Peak hold | on | Keeps a mark at the loudest recent level |
| Animations | on | |

## Scenes

See [Scenes](Scenes).

## Shortcuts

See [Global shortcuts](Muting-Shortcuts-and-Tray#global-shortcuts).

## Behaviour

| Setting | Default | What it does |
| --- | --- | --- |
| Start with the computer | off | Starts Vox when you log in. [Using the AppImage?](Troubleshooting#the-appimage-doesnt-start-at-login) |
| Keep running in the tray | off | Closing the window hides it |
| Start hidden | off | Starts without the window |
| Restore the last scene | off | Loads the last scene you used at start |
| Check for updates | on | Asks GitHub for the newest version once at launch |
| Confirm before removing a channel | on | |

## Audio

| Setting | Default | What it does |
| --- | --- | --- |
| Sample rate *(next start)* | 48k | 44.1k, 48k or 96k |
| Latency *(next start)* | Balanced | See below |
| Use B1 as the system microphone | off | Makes your first B bus the default microphone at each start |
| Use Apps as the system output | off | Makes your first virtual input the default output at each start |
| Limiter on every output | off | Switches the limiter on all busses |
| Mute mics when the screen locks | off | See [Muting](Muting-Shortcuts-and-Tray#mute-when-the-screen-locks) |
| Mark Vox devices as virtual *(next start)* | off | For [whole-screen sharing in Vesktop](Recipes#share-a-whole-screen-with-sound-in-vesktop) |

### Latency

| Setting | One block at 48 kHz | Choose it when |
| --- | --- | --- |
| Low | 2.7 ms | You listen to yourself and your PC keeps up |
| Balanced | 5.3 ms | Most of the time |
| Safe | 21.3 ms | You hear crackling |

Vox *asks* PipeWire for this and for the sample rate. PipeWire may use something else if another program needs it. The status bar shows the block length in use.

## Recording

See [Recording](Recording).

## Plugins

*Vox Pro.* Shows how many plugins were found, with **Rescan**. See [Vox Pro and plugins](Vox-Pro-and-Plugins).

## About

The version, updates, and credits and licences.
