# Blood Symphony

Pure [Blood](https://blood-lang.org) music synthesis. No external
dependencies, no FFI, no samples — every sample is computed from
oscillators, envelopes, filters and effects in Blood itself, and
rendered to 16-bit stereo WAV by one native binary.

## Quick start

```sh
blood test                 # 7/7 tests
blood run demo.main        # renders demo.wav (18.6s demo song)
blood run demo.main -- out.wav
blood run clone.main -- input.wav output.wav   # analyze + resynthesize
```

The demo song is an 8-bar Am–F–C–G loop at 112 BPM: pad chords,
saw bass, synthesized kick/snare/hat, a sine melody, dotted-eighth
delay and reverb.

## Features

- **Oscillators** — sine, square, saw, triangle, deterministic noise
- **ADSR envelopes** — attack/decay/sustain/release per voice
- **Drum synth** — kick (pitch-drop sine), snare (noise + body tone),
  hat (high-passed noise)
- **Music helpers** — `note_freq`, `note_midi("F#3")`, scales
  (major/minor/pentatonic/blues), chords (maj/min/maj7/min7/dom7/sus4/dim)
- **Sequencer** — step patterns at any BPM, 16th-note grid:
  `seq_notes(mix, "A4 . C5 . E5 . D5 C5", bpm, ...)` and
  `seq_drums(mix, "x . . . x . . .", bpm, ..., "kick", ...)`
- **Filters** — one-pole lowpass/highpass
- **Effects** — feedback delay, Schroeder-style multi-tap reverb
- **Mixing** — stereo pan per voice, peak detection, normalize to
  -0.3 dBFS so renders never clip
- **Output** — 16-bit stereo PCM WAV at any sample rate
- **Clone (analysis + resynthesis)** — reads 16-bit PCM WAV, radix-2
  FFT per frame, dominant melody note per frame (harmonic-scored,
  high-passed, mode-smoothed), onset/tempo estimate, chord root from
  bass-range chroma, transcription to a 16th-note sequencer pattern,
  then resynthesis with Blood Symphony oscillators/envelopes/drums.
  This clones melody and structure, not a singer's voice or the
  original timbre; dense mixes interleave some chord tones

## Example

```blood
namespace my_song

pub fn main() fails { std.sys.IoError } {
    provide { std.sys.Host } {
        let bpm: f64 = 120.0
        let mix = symphony.mix_new(8.0, 44100)
        let pluck = symphony.Adsr {
            attack: 0.005, decay: 0.18, sustain: 0.35, release: 0.25,
        }
        // Chords
        symphony.add_chord(mut mix, 57, "min", 0.0, 2.0, 0.16, .Triangle, pluck.clone())
        symphony.add_chord(mut mix, 53, "maj", 2.0, 2.0, 0.16, .Triangle, pluck.clone())
        // Melody + drums on a 16th-note grid
        symphony.seq_notes(mut mix, "A4 . C5 . E5 . D5 C5 . A4 . G4 . A4 . .",
            bpm, 0.0, 0.34, .Sine, pluck.clone(), 0.0)
        symphony.seq_drums(mut mix, "x . . . x . . . x . . . x . . .",
            bpm, 0.0, "kick", 0.85)
        symphony.seq_drums(mut mix, ". . . . x . . . . . . . x . . .",
            bpm, 0.0, "snare", 0.55)
        // Space + safety
        symphony.delay(mut mix, 0.375, 0.35, 0.22)
        symphony.reverb(mut mix, 0.16)
        symphony.normalize(mut mix)
        symphony.write_wav("song.wav", mix)
    }
}
```

## Layout

```
workspace.blood     Blood 0.0.28 workspace
symphony/           the synthesis library (namespace symphony)
  lib.blood         oscillators, ADSR, drums, filters, effects,
                    sequencer, WAV renderer
  lib_tests.blood   frequency/envelope/WAV/clipping tests
  clone.blood       WAV reader, FFT, note/onset/tempo/chord analysis,
                    transcription, resynthesis
  clone_tests.blood FFT/dominant-note/analyze-resynthesize tests
demo/               demo song CLI (namespace demo)
clone/              clone CLI (namespace clone)
clone.wav           resynthesis of demo.wav (regenerate with clone.main)
demo.wav            rendered demo (regenerate with blood run demo.main)
```

## Roadmap

- FM synthesis and wavetable oscillators
- Biquad filters with resonance, chorus/flanger
- MIDI file import/export
- Live playback via FFI audio backend
- Web studio on Vena (piano roll in the browser, Blood renders)

## License

MIT. Blood and the Blood logo are trademarks of their respective
owners; this is an independent project.
