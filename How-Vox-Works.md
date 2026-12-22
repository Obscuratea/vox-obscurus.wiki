# How Vox works

Sound comes in on **inputs**, goes through each input's effects, and is sent to any number of **busses**. Each bus mixes what it receives and passes it on.

```mermaid
flowchart LR
  mic[Microphone] --> IN1[IN1 hardware input]
  prog[Programs] --> V1[V1 virtual input]
  IN1 --> B1[B1 bus]
  V1 --> A1[A1 bus]
  V1 -.-> B1
  A1 --> hp[Headphones]
  B1 --> dc[Discord, OBS]
```

## The four kinds of channel

| Tag | Name | What it is |
| --- | --- | --- |
| IN1, IN2… | Hardware input | A microphone or other sound source you pick |
| V1, V2… | Virtual input | A device Vox makes, such as *Vox Apps*, that programs play into |
| A1, A2… | A busses | Real outputs: your headphones or speakers. **What you hear.** |
| B1, B2… | B busses | Virtual microphones, such as *Vox B1 (Mic)*. **What others hear.** |

Any input can go to any bus, and to several at once. There is always at least one channel of each kind.

## The order sound passes through

**An input:**

1. Noise gate *(hardware inputs)*
2. Bass, then Brightness *(hardware inputs)*
3. Parametric EQ
4. Compressor
5. Plugins *(Vox Pro)*
6. Pitch *(hardware inputs)*
7. Fader and mute

**A bus:**

1. Mix of every input routed to it, with auto-duck, push to talk and solo applied
2. Plugins *(Vox Pro)*
3. Parametric EQ
4. Mono *(A busses)*
5. Fader, mute and Dim *(Dim on A busses)*
6. Limiter
7. Recording

Two results of that order are useful to know:

- A recording holds exactly what leaves the bus. If the bus is muted, the recording is silent.
- The gate runs before the EQ and compressor, so changing those doesn't change when the gate opens.

## While Vox is closed

Vox's devices disappear when it quits, and your sound goes back to its normal output. A program that was set to a specific Vox device may not switch back on its own. When Vox starts again, programs you moved inside Vox are sent back to their inputs.

## Latency

Vox passes sound along in small blocks. The status bar shows the sample rate and the length of one block, for example `48 kHz · 5.3 ms`. You can change it in [Settings → Audio](Settings#audio). Pitch is the one effect that adds a noticeable delay, about 80 ms.
