# Recipes

These start from the [quick start](Quick-Start) setup: your headphones on A1, your mic on B1.

## Discord and other voice chat

In Discord, go to **User Settings → Voice & Video**:

- **Input device:** *Vox B1 (Mic)*
- **Output device:** *Default*, or a Vox input of its own as in the next recipe

If your voice sounds thin or cuts out, try turning off Discord's noise suppression and automatic gain, since they work on top of Vox's gate and compressor.

## Share music in a call without an echo

If you send **Apps** to B1, your friends' voices go back to them, because the call plays through Apps too. Keep the two apart:

1. Send only **Media** to B1, and leave **Apps** on A1 only.
2. [Drag your music player](Programs-and-Routing#send-one-program-somewhere-else) onto **Media**.
3. Turn on **Duck** on your mic so the music dips while you speak.

You still hear everything, and the call hears you and your music.

## Give voice chat its own fader

1. Press **+** beside **Virtual inputs** twice. The first adds **Game**, the second **Chat**. Remove Game if you don't want it.
2. Set Discord's output device to *Vox Chat*.
3. Leave Chat on A1 only.

You can now turn voices up or down apart from the game.

## OBS: separate tracks

1. Send your mic to **B1**, and your game or music to **B2**.
2. In OBS, add two **Audio Input Capture** sources, one for *Vox B1 (Mic)* and one for *Vox B2 (Mic)*.
3. Turn off OBS's **Desktop Audio**, or everything is heard twice.

You can then balance the two in OBS or put them on separate recording tracks.

## Mute yourself but keep the music on stream

Turn on **Mute group** in your mic's inspector. The **Mics live** button now mutes only your mic, and the music on the same B bus carries on.

## Hear yourself

Turn on **A1** on your mic's strip. If the delay bothers you, set **Latency** to Low. If you use Pitch, turn on **Hear my natural voice**.

## Headphones and speakers

Pick your headphones on **A1** and your speakers on **A2**, then turn on both A1 and A2 on the inputs you want. Use the mutes on A1 and A2 to switch, or save a [scene](Scenes) for each.

## Share a whole screen with sound in Vesktop

Sharing **one program** works as it is. For a **whole screen**, Vesktop normally takes only programs that play straight to a sound card, so with Vox it shares no sound. In the share window, open the sound settings (the cog) and choose one:

**Only what is on Apps**

- *Only Speakers*: **off**
- *Only Default Speakers*: **on**

**Every program, on any input**

1. In Vox, turn on **Settings → Audio → Mark Vox devices as virtual** and restart Vox.
2. In Vesktop, set *Only Speakers* **off**, *Only Default Speakers* **off** and *Ignore Virtual* **on**.

With that setting on, KDE Plasma's volume menu hides Vox's devices. Tick **Show virtual devices** in its menu to see them again.
