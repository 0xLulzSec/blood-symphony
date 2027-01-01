# Changelog

## Unreleased

Post-v0.1.0 development. Changes after the v0.1.0 release are
listed here until the next release is tagged.

## v0.1.1 — 2027-01-01

- Upgraded to Blood 0.0.29 (workspace pin, package lock).
- Packages declare version `0.1.1`.

## v0.1.0 — 2026-12-31

First tagged release, published 2026-12-31. The `v0.1.0` tag
points at commit `a429ecac8726833505db78f2e482a9bb62c46441`, and
the GitHub release was published from that tag. Packages declare
version `0.1.0`.

### Included

- Core synthesis library (`symphony/`): oscillators, ADSR, drum
  synth, scales/chords, 16th-note sequencer, filters, delay/reverb,
  stereo mixing/normalize, 16-bit stereo WAV output.
- Clone: WAV analysis (FFT, melody/onset/tempo/chord) and
  resynthesis, with MIDI export/import.
- Instruments: piano, Karplus-Strong guitar, bass synth, chorus.
- Voice to music: CPU speech-to-text (separate `.tzf` model pack,
  downloaded separately) mapped deterministically to a rendered
  song.
- Live web package: upload page and voice-music API.
- 25 tests across the synthesis library and web package
  (`blood test`).

### Tests

- `BLOOD_NO_VERDICT_CACHE=1 blood test` passes 25/25
  (executed=25, passed=25, failed=0).

### Release checklist

- [x] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes 25/25.
- [x] README claims match the tree (no stale counts or names).
- [x] No `.tzf` model packs or rendered `.wav` files committed
      (both gitignored).
- [x] Tag `v0.1.0` created on the release commit
      (`a429ecac8726833505db78f2e482a9bb62c46441`).
- [x] GitHub release published from that tag on 2026-12-31,
      using the "Included" list above as the release notes.
