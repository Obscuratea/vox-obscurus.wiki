# FAQ

**Is it free?**
Yes, both Vox and Vox Pro, including for commercial use. You can support the project on [Ko-fi](https://ko-fi.com/obscuratea) or [Patreon](https://patreon.com/Obscuratea).

**Is it open source?**
No. You can read the source, build it for yourself and package the official releases, but not publish modified versions, fork it or sell it. The [licence](https://github.com/Obscuratea/vox-obscurus/blob/main/LICENSE) has the details.

**Is it related to Voicemeeter?**
It is made in the same spirit, but it is not affiliated with VB-Audio or Voicemeeter.

**Does it work with PulseAudio, JACK or Windows?**
Vox needs PipeWire, so it doesn't run on a PulseAudio system or on Windows. Programs made for PulseAudio work with Vox through PipeWire's own PulseAudio support, which most distributions set up.

**What is the difference between A and B?**
A is what **you** hear. B is what **others** hear.

**Why do the devices disappear when I close Vox?**
Vox creates them while it runs. When it closes, your sound goes back to its normal output. To keep them, let Vox run in the tray.

**Does Vox remember where I sent each program?**
Yes, if you moved it inside Vox. See [Programs and routing](Programs-and-Routing).

**Can I rename *Vox Apps* or *Vox B1 (Mic)*?**
You can rename the channel inside Vox. The name other programs see stays the same.

**Can I use Vox and Vox Pro together?**
Run one at a time. Each has its own settings.

**Does it remove background noise while I speak?**
Not by itself: the noise gate only silences the gaps. In Vox Pro you can add a noise suppression plugin.

**Can I see a plugin's own window?**
No. Vox Pro draws the controls itself.

**Does Vox connect to the internet?**
Only to GitHub, to check for updates once at launch and to download one when you ask. You can turn the check off in **Settings → Behaviour**.

**How is it made?**
[Obscuratea](https://github.com/Obscuratea) designs Vox, decides what it does and how it looks, and tests and publishes every release. The code is written with Claude Code and reviewed by a human. [TESTING.md](https://github.com/Obscuratea/vox-obscurus/blob/main/TESTING.md) says how it is tested.

**Can I contribute?**
Bug reports and ideas are welcome on the [Issues page](https://github.com/Obscuratea/vox-obscurus/issues). Code contributions are not accepted.

**Where can I talk to people about it?**
On [Discord](https://discord.gg/uqV26sCQFq).
