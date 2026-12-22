# Programs and routing

There are two separate questions: which **input** a program plays into, and which **busses** that input goes to.

## Send every program to Vox

Turn on **Settings → Audio → Use Apps as the system output**. Vox then makes its first virtual input the default output each time it starts.

To do it just once, open a virtual input's inspector and press **Use as the system output**.

## Send one program somewhere else

1. In the Classic look, click the virtual input the program is playing into. It is listed under **Playing here**. A program that plays straight to a sound card is under **Playing elsewhere**.
2. Drag the program onto another virtual input's strip.

![Programs in the inspector](https://raw.githubusercontent.com/Obscuratea/vox-obscurus/main/docs/screenshots/programs.png)

Vox remembers the move by the program's name, so its new streams go there too, even after a restart.

To undo it, press the **back arrow** beside the program, or drag it out of the list and let go away from any strip. Vox forgets the move and the program goes back to its usual output.

You can also pick a Vox device, such as *Vox Media*, in the program's own sound settings or in your desktop's volume control.

A program appears in the lists only while it is playing.

## Mute one program

Press **Mute** beside the program in the inspector. Everything else on that input keeps playing.

## Route inputs to busses

Use the A and B buttons on a strip, the inspector, a drag in [Orbit](Orbit-and-Lens), or the **Routing** page, which shows every input and bus in one grid.

![Routing](https://raw.githubusercontent.com/Obscuratea/vox-obscurus/main/docs/screenshots/routing.png)

## See who is using a virtual mic

Click a B bus. **Listening now** lists the programs recording it.
