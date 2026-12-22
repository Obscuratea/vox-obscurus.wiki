# Orbit and Lens

**Orbit** draws the mixer as a map: inputs on the left, busses on the right, and a beam for every route between them. Beams brighten as sound passes through. Switch to it with **Orbit** in the top bar. It isn't available in windows narrower than 640 pixels, which show rows instead.

![Orbit](https://raw.githubusercontent.com/Obscuratea/vox-obscurus/main/docs/screenshots/orbit.png)

## Mouse controls

| Do this | To |
| --- | --- |
| Drag from the **middle** of an input onto a bus | Connect them, or disconnect them if they already are |
| Drag on a **ring** | Change the level |
| Scroll over a channel | Change the level in 1 dB steps |
| Double-click | Set the level to 0 dB |
| Right-click | Mute or unmute |
| Click | Pick the channel and open its card |
| Click empty space | Pick nothing |

Click a group's title to fold it into a single node, and again to unfold it. **+** beside the title adds a channel.

## The card

The card on the right shows the picked channel's level, mute, solo or record, its effects, and where it goes. For a bus it shows which inputs reach it.

- Click an effect to switch it on or off. **Bass**, **Bright** and **Pitch** have no switch, so they open Lens instead.
- **Open lens** opens the channel up.
- **All settings** shows the full inspector.
- **Plugins** opens the rack *(Vox Pro)*.

## Lens

Lens fills the page with one channel: a large level dial, its routing, and its effects as tiles. Click a tile to see that effect's controls. Press the back button, **Field**, to return to Orbit.

![Lens on the mic](https://raw.githubusercontent.com/Obscuratea/vox-obscurus/main/docs/screenshots/lens.png)

The dial works like a ring in Orbit: drag or scroll for level, double-click for 0 dB, right-click to mute.
