# MVP: Metro One

## Goal

Deliver the smallest useful metronome: configure tempo and time signature, start or stop playback, hear measure-start and beat samples, and see the current beat clearly.

## Included

- Tempo input in BPM.
- Time-signature top-number input accepting integers `1–12`.
- Time-signature bottom-number input accepting `2`, `4`, `8`, or `16`.
- Start and Stop controls; Stop resets playback and visualisation to beat 1.
- Separate measure-start and beat samples.
- A full-screen `Flash` visualisation divided into the beats in the measure:
  - current beat: white;
  - previous beats: gray;
  - upcoming beats: black;
  - beat number centred in its space, using the largest practical bold red font.

## Explicitly Later

Saved setups, enhanced tempo controls, pause and elapsed/bar counters, subdivisions, tempo changes, muting, additional visualisation modes, sample management/recording, pattern mode, and song mode.

## Open Detail

Define whether the measure-start sample replaces or accompanies the ordinary beat sample on beat 1. Validate colour contrast and accessibility during implementation.
