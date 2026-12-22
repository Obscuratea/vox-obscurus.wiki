# Muting, shortcuts and tray

## The Mics button

The button at the top right is green (**Mics live**) or red (**Mics muted**). What it mutes is up to you:

- **By default** it mutes every B bus. Nothing reaches a call or stream, including music.
- **With a mute group** it mutes only the inputs in the group. To add an input, turn on **Mute group** in its inspector. Use this to mute your voice while your music keeps playing.

The tray menu, the mute shortcut and the screen lock option do the same thing as this button.

## Mute when the screen locks

Turn on **Settings → Audio → Mute mics when the screen locks**. They come back when you unlock, unless they were already muted. This needs a desktop that announces the lock through the standard screen saver service. KDE and GNOME both offer it.

## Global shortcuts

Shortcuts work from any program. They need **KDE Plasma**, whose shortcut service they use.

Set them in **Settings → Shortcuts**: click **Set a key** and press the combination. **Esc** cancels. They also appear in KDE's System Settings.

| Shortcut | What it does |
| --- | --- |
| Push to talk | Hold to speak |
| Mute all mics | Same as the Mics button |
| Next scene | Loads the next scene, then starts again from the first |
| Show or hide Vox | Shows or hides the window |

If Vox says a key is already used, another shortcut has it. Pick a different one or free it in System Settings.

## Push to talk

Set a key first, then turn on **Push to talk**. Your hardware inputs now reach the B busses only while you hold the key. Virtual inputs aren't affected, and neither is what you hear on the A busses.

## Tray icon

Click the icon to show or hide the window. Its menu has mute, scenes and quit.

- **Keep running in the tray:** closing the window hides it instead of quitting Vox.
- **Start hidden:** Vox starts without its window.

Both are in **Settings → Behaviour** and need a system tray. Some desktops need an extension or a panel that provides one.
