# Effects

Open these in the [inspector](The-Mixer#inspector) or in [Lens](Orbit-and-Lens#lens). For the order they run in, see [How Vox works](How-Vox-Works#the-order-sound-passes-through).

| Effect | Hardware inputs | Virtual inputs | A busses | B busses |
| --- | :---: | :---: | :---: | :---: |
| Noise gate, Tone, Auto-duck | ✓ | | | |
| [Parametric EQ](Parametric-EQ) | ✓ | ✓ | ✓ | ✓ |
| Compressor | ✓ | ✓ | | |
| Limiter | | | ✓ | ✓ |
| Mono, Dim | | | ✓ | |

## Noise gate

Silences the mic when you aren't speaking.

- **Opens above** (−80 to 0 dB, default −45): the level that opens the gate.

To set it, stay quiet and raise the value until the background noise disappears. Then speak softly. If the starts of words are cut off, lower it a little. A gate only works between words: it doesn't remove noise while you speak.

## Tone

- **Bass** (±12 dB): below about 150 Hz.
- **Brightness** (±12 dB): above about 4.5 kHz.
- **Pitch** (±12 semitones): adds about 80 ms of delay while it isn't at zero.
- **Hear my natural voice:** the A busses play your voice without the pitch or its delay, while the B busses still carry the pitched voice.

## Auto-duck

Turns down **all virtual inputs** while you speak, so people hear you over your music or game.

- **When louder than** (−80 to −6 dB, default −40): how loud you have to be to trigger it.
- **Lower by** (−30 to 0 dB, default −10): how far the other sound drops.
- **On B mics** (on by default): duck what others hear.
- **On A** (off by default): duck what you hear too.

The sound stays down for a little under a second after you stop, then eases back. The trigger is measured after the fader and mute, so a muted mic doesn't duck anything.

## Compressor

Turns loud parts down so your level stays even.

| Control | Range | Default | What it does |
| --- | --- | --- | --- |
| Threshold | −60 to 0 dB | −18 dB | Level where it starts working |
| Ratio | 1:1 to 20:1 | 3:1 | How strongly it turns down |
| Attack | 0.5 to 200 ms | 10 ms | How quickly it reacts |
| Release | 10 to 1000 ms | 120 ms | How quickly it lets go |
| Make-up gain | 0 to 24 dB | 0 dB | Turns the result back up |

For speech, keep the defaults and lower the threshold until **Turning down** shows roughly 3 to 6 dB on louder words. Then add about that much make-up gain.

## Limiter

Stops a bus from going over its **Ceiling** (−24 to 0 dB, default −1). It is a good safety net on any bus, especially ones you record or stream. **Settings → Audio → Limiter on every output** switches them all at once.

If **Limiting** is moving all the time, turn down the inputs instead.

## Mono and Dim

- **Mono:** both sides play the same mix. Useful with one earbud.
- **Dim:** turns the bus down by 20 dB without moving its fader.

## A starting point for a voice

1. Set the mic's level so normal speech is healthy on the meter and never clips.
2. Turn on the **gate** and set it as above.
3. Pick the **Voice clarity** preset in the [EQ](Parametric-EQ).
4. Turn on the **compressor**.
5. Turn on the **limiter** on the B bus.

Change one thing at a time. Recording B1 for a few seconds and playing it back tells you more than listening live.
