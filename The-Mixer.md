# The mixer

The **Mixer** page has two looks, switched in the top bar: **Classic**, described here, and [Orbit](Orbit-and-Lens). Both control the same settings.

![The mixer](https://raw.githubusercontent.com/Obscuratea/vox-obscurus/main/docs/screenshots/mixer.png)

## Top bar

- **Scenes:** click one to load it, or **+** to save the mixer as it is now. See [Scenes](Scenes).
- **Inputs, Virtual, Busses:** show or hide a whole group. Hidden channels keep working.
- **Classic / Orbit:** the look of the mixer page.
- **Slim strips:** show only the fader, meter and mute.
- **Inspector:** open or close the panel on the right.
- **Mics live / Mics muted:** see [Muting](Muting-Shortcuts-and-Tray).

## Strips

| Control | On | What it does |
| --- | --- | --- |
| Fader | all | Level, from −60 to +12 dB |
| Gate, Duck | hardware inputs | Switch the noise gate and auto-duck |
| EQ | all | Switch the parametric EQ |
| Comp | inputs | Switch the compressor |
| Lim | busses | Switch the limiter |
| FX | all, Vox Pro | Switch the plugin chain, or open the rack if it is empty |
| A1, B1… | inputs | Send this input to that bus |
| M | all | Mute |
| S | inputs | Solo |
| ● | busses | Record this bus |

**Solo** changes only what you hear: the A busses play just the soloed inputs, and the B busses carry on as normal. Solo is never saved, so Vox always starts with nothing soloed.

A **⚠** on Apps means it is being sent to a B bus. Voice chat playing through Apps would go into your mic too, so people may hear themselves. [Here is how to avoid that](Recipes#share-music-in-a-call-without-an-echo).

## Mouse controls

| | Fader | Slider in a panel |
| --- | --- | --- |
| Drag | Moves it from where it is | Same |
| Scroll | 1 dB steps | Hold **Shift** or **Alt** and scroll, if the panel itself scrolls |
| Double-click | Back to 0 dB | Back to its default |

## Meters

Meters run from −60 to 0 dB. The clip light comes on when sound reaches full scale and stays on until you click it.

## Inspector

Click a strip to open everything about that channel: name, device, effects, routing, the programs using it, and recording. A name can be up to 18 characters. It changes only what Vox shows: the device other programs see keeps its name.

![The inspector](https://raw.githubusercontent.com/Obscuratea/vox-obscurus/main/docs/screenshots/inspector.png)

An unplugged device stays selected as "Not connected" and starts working again when you plug it back in.

## Adding and removing channels

Press **+** beside a group's title to add a channel. Remove one at the bottom of its inspector, or use the counters in **Settings → Layout**. Removing a channel deletes its settings, and programs using a removed virtual input or mic lose it.

Virtual inputs are added in a fixed order: Apps, Media, Game, Chat, Browser, Aux. In Vox Pro it is Apps, Media, Game, Chat, Browser, Music, Stream, Aux. A new virtual input is sent to your first A bus so you can hear it. A new hardware input goes nowhere until you route it.

## Small windows

Strips slim down as the window gets narrower. Below 1100 pixels the inspector slides over the mixer, and below 640 pixels each channel becomes a row. The smallest window is 360 × 480.
