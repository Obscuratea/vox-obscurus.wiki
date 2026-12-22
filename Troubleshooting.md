# Troubleshooting

## I can't hear anything

Follow the sound from left to right and find where the meters stop.

1. **The input doesn't move.** The program isn't playing into Vox. Check its output device, or turn on **Use Apps as the system output**.
2. **The input moves but A1 doesn't.** Turn on **A1** on that input's strip. Check for a lit **S** on another strip, since solo silences the rest.
3. **A1 moves but it's silent.** Click A1 and check that its device isn't "None" or "Not connected". Check your system volume too.
4. **Everything moves but it's quiet.** Look at the volume of *Vox Apps* in your desktop's volume control, since it also turns the Apps input down. Also check **Dim** on A1.

## People can't hear me

1. Is the button at the top right red? Click it.
2. Does your mic's meter move? If not, check its device, and lower the gate's **Opens above** or turn the gate off.
3. Does **B1** move? If not, turn on **B1** on your mic's strip and check whether **push to talk** is on.
4. Is the program using *Vox B1 (Mic)*? Click B1: the program should be under **Listening now**.

## People hear themselves

Voice chat is reaching a B bus, usually because **Apps** is sent to B1. See [Share music in a call without an echo](Recipes#share-music-in-a-call-without-an-echo).

## Crackling or dropouts

Set **Settings → Audio → Latency** to **Safe** and restart Vox. If that fixes it, try **Balanced** again with fewer effects or plugins. Running `pw-top` in a terminal shows which programs are struggling: watch the ERR column.

## A Vox device doesn't appear in a program

Vox has to be running. Many programs read the device list only when they start, so start Vox first and then restart the program. To check that the devices exist:

```sh
pactl list short sinks | grep vox
pactl list short sources | grep vox
```

## KDE's volume menu doesn't show Vox's devices

**Mark Vox devices as virtual** is on. Turn it off and restart Vox, or tick **Show virtual devices** in the volume menu.

## "Vox needs PipeWire" or "PipeWire is too old"

Your system uses PulseAudio, PipeWire isn't running, or it is older than 0.3.77. See [Requirements](Installation#requirements).

## "Lost the connection to PipeWire"

PipeWire restarted or stopped. Restart Vox.

## "Vox is already running"

Only one copy can run. It may be hidden in the tray. If you can't find it, run `pkill -x vox-obscurus`, or `pkill -x vox-pro`, and start it again.

## Shortcuts say "Need KDE Plasma"

Global shortcuts use a KDE service, so they aren't available on other desktops. The tray menu can still mute your mics and switch scenes.

## "No system tray found"

Your desktop has no tray. Some need an extension or a panel that provides one. Vox keeps looking and notices when one appears.

## The AppImage doesn't start at login

Turn off **Start with the computer** in Vox and add the AppImage file itself to your desktop's own autostart settings.

## Can't record

- **"Opus recording needs a 48 kHz mixer":** set the sample rate to 48k and restart Vox, or choose FLAC or WAV.
- **"can't make" or "can't write":** choose a folder you can write to in **Settings → Recording**.

## Couldn't update

Read the message under the title in **Settings → About**. An AppImage must be in a folder you can write to. You can always download the new version from the [Releases page](https://github.com/Obscuratea/vox-obscurus/releases).

## Plugins

See [When a plugin crashes](Vox-Pro-and-Plugins#when-a-plugin-crashes).

## Start over with default settings

Quit Vox, then move its settings aside:

```sh
mv ~/.config/vox-obscurus ~/.config/vox-obscurus.old
```

## Report a bug

Start Vox from a terminal (`vox-obscurus`, `vox-pro` or the AppImage file) and see if it prints an error. Then [open an issue](https://github.com/Obscuratea/vox-obscurus/issues) with:

- your distribution and desktop
- your Vox version, and how you installed it
- your PipeWire version (`pipewire --version`)
- what you did, what happened, and any error it printed
