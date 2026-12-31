# Changelog

## v0.1.0 — unreleased (tag pending)

First tagged release, once the `v0.1.0` tag is created on the
release commit. Packages already declare version `0.1.0`.

### Included

- Core synthesis library (`symphony/`): oscillators, ADSR, drum
  synth, scales/chords, 16th-note sequencer, filters, delay/reverb,
  stereo mixing/normalize, 16-bit stereo WAV output.
- Clone: WAV analysis (FFT, melody/onset/tempo/chord) and
  resynthesis, with MIDI export/import.
- Instruments: piano, Karplus-Strong guitar, bass synth, chorus.
- Voice to music: CPU speech-to-text (separate `.tzf` model pack,
  not included) mapped deterministically to a rendered song.
- Live web package: upload page and voice-music API.
- 25 tests across the synthesis library and web package
  (`blood test`).

### Release checklist

- [x] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes 25/25.
- [x] README claims match the tree (no stale counts or names).
- [x] No `.tzf` model packs or rendered `.wav` files committed
      (both gitignored).
- [ ] Create annotated tag `v0.1.0` on the release commit and push
      it, or create the tag from the GitHub Releases page:
      `git tag -a v0.1.0 -m "Blood Symphony v0.1.0" && git push origin v0.1.0`
- [ ] Publish the GitHub release from that tag using the
      "Included" list above as the release notes.
