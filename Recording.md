# Recording

Vox records **busses**. Press **●** on a bus, or **Record** in its inspector, and press it again to stop. You can record several busses at once, each to its own file.

While recording, the status bar shows `REC` with the time, and the tray icon changes to a red dot. You can turn the dot off in **Settings → Recording**.

## What gets recorded

Exactly what leaves the bus, after its effects, fader, mute and limiter. To record only your voice, send only your mic to a spare B bus and record that one.

## Formats

Choose one in **Settings → Recording**. A change applies to the next recording.

| Format | Quality | Size per hour at 48 kHz |
| --- | --- | --- |
| FLAC (default) | 24-bit, lossless | about 0.5 GB |
| WAV | 32-bit float, lossless | about 1.4 GB |
| Opus | 128 kbps | about 55 MB |

- **Opus needs a 48 kHz sample rate.** At 44.1 or 96 kHz, Vox says it can't record.
- **A WAV file stops growing at 4 GB**, close to 3 hours at 48 kHz or about 1½ hours at 96 kHz. Sound after that isn't saved, so use FLAC for long sessions.
- **FLAC clips above 0 dB.** Turn on the bus's limiter, or use WAV, which keeps louder peaks.

## Where files go

`~/Music/Vox`, or `~/Music/Vox Pro` for Vox Pro. Files are named after the bus and the time, for example `B1-20261219-201500.flac`. Change the folder in **Settings → Recording**.

Files are kept playable while they are being written, so a crash should cost you only the last few seconds.
