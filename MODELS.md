# Models

The model bundled with the player, and the data it was trained on.

## v1-0-alpha2

`models/v1-0-alpha2.g2m`, the only bundled model and the default: the
second alpha, replacing `v1-0-alpha` (2026-11-22, still in the `v1.0-alpha`
release). Format version 6 (MPE heads: string, onset type and per-note
pitch bend; projected gated layers; float16 weights), 2.1 MB, 1.05 M
multiply-adds per block. Trained 2026-11-28 (the run `bends-real4-po05`;
the training code isn't public), with the decoder's legato threshold set
to 0.8.

Against `v1-0-alpha` it follows real bends much better: on GuitarSet's
real bends it misses 47 % of them (`v1-0-alpha` 63 %), reaches a median
54 % of each bend's peak (39 %) and bends 3.4 % of held unbent notes'
time (7.5 %). Held notes and chords on a DI guitar stay unbent. Note-on
F1 is about 0.01 lower (0.242 against 0.253 on validation). Subtle vibrato (under about
0.15 semitone) is mostly not sent, in favour of steady held notes.

Trained only on:

- **GuitarSet**: Q. Xi, R. Bittner, J. Pauwels, X. Ye and J. P. Bello,
  "GuitarSet: A Dataset for Guitar Transcription", ISMIR 2018.
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Its recordings
  were converted to training pairs (resampled to 48 kHz mono, with labels
  realigned to the note attacks); the recordings aren't distributed here.
- **Geoff's Guitar DI**, the author's own sampled electric guitar
  ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), playing MIDI
  made by the project's own generator.

Copyright (c) 2026 Geoffrey Waggott. Licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may share
and adapt it, also commercially, if you credit it (and, through it,
GuitarSet) and say what you changed. The player's code is under the
GPL (`LICENSE`); the model file isn't code and has its own licence.

Known weaknesses: some bends still come out as chromatic legato notes (a
run of new notes a semitone apart), and fast legato sometimes as small
false bends; subtle vibrato is mostly missed; low notes, note ends and
velocity are weaker than on the project's private models; and it has
heard only one electric guitar.
