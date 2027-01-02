# Blood Symphony

Pure [Blood](https://blood-lang.org) music synthesis. The core
`symphony` library has no external dependencies, no FFI and no
samples — every sample is computed from oscillators, envelopes,
filters and effects in Blood itself, and rendered to 16-bit stereo
WAV. The optional speech-to-text and web packages are separate:
speech recognition needs a separately downloaded `.tzf` model pack
(not included in this repository), and the web package pulls a
pinned git dependency.

**Release:** v0.1.0, published 2026-12-31 (tag `v0.1.0`).
See [CHANGELOG.md](CHANGELOG.md) for what is included and for
post-release changes under Unreleased.

## Quick start

```sh
blood test                 # 30/30 tests
blood run demo.main        # renders demo.wav (18.6s demo song)
blood run demo.main -- out.wav
blood run clone.main -- input.wav output.wav   # analyze + resynthesize
blood run voice_music.main -- speech.wav song.wav   # voice -> music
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
  (major/minor/pentatonic/minor_pentatonic/blues), chords (maj/min/maj7/min7/dom7/sus4/dim)
- **Sequencer** — step patterns at any BPM, 16th-note grid:
  `seq_notes(mix, "A4 . C5 . E5 . D5 C5", bpm, ...)` and
  `seq_drums(mix, "x . . . x . . .", bpm, ..., "kick", ...)`
- **Filters** — one-pole lowpass/highpass, plus RBJ biquads
  (`biquad_new`/`biquad_process`/`biquad_apply`/`biquad_mix`:
  lowpass/highpass/bandpass/notch/peaking with resonance Q)
- **FM synthesis** — two-operator phase modulation
  (`add_fm`, `add_fm_patch`, presets bell/epiano/brass/bass):
  ratio, decaying modulation index, modulator self-feedback
- **Wavetable synthesis** — single-cycle tables
  (`wavetable`: sine/saw/square/triangle/pulse, peak-normalised),
  interpolated playback (`add_wavetable`) and morph sweeps
  between two tables over a note (`add_wavetable_sweep`)
- **Effects** — feedback delay, Schroeder-style multi-tap reverb,
  chorus, and a feedback flanger (`flanger`: sub-10 ms swept
  delay, stereo-inverted LFO)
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
- **Voice to music** — speech -> transcript -> deterministic song
  (see below)

## Voice to music

Speech in, song out, all in Blood: the speech-to-text port in
`symphony-asr/` transcribes a 16 kHz mono 16-bit WAV on the CPU
(`ta.transcribe_cpu` — fbank, encoder, greedy RNN-T, no Metal/GPU),
and `symphony/text_music.blood` maps the transcript deterministically
to a 4–8 bar song rendered to 44.1 kHz stereo WAV. Same voice, same
song, byte for byte, every run.

```sh
# model: a .tzf speech model pack (see symphony-asr/README.md)
blood run voice_music.main -- speech.wav song.wav --model id-ms.tzf
blood run voice_music.main -- speech.wav song.wav
#   model search: $SYMPHONY_ASR_MODEL, then ./id-ms.tzf, then /tmp/id-ms.tzf
```

It prints the transcript, BPM, chord progression and the melody /
bass / kick / snare / hat patterns (16th-note tokens: note name,
`-` sustain, `.` rest, `x` drum hit), then writes the WAV.

The mapping is a pure function of the text (`text_hash`,
`text_music_plan`, `text_pattern`, `render_text_music` in
`symphony/text_music.blood`):

- **Hash** — FNV-1a 64 over the normalized text (lowercase words,
  punctuation dropped) drives everything below.
- **BPM** — 90–120 from the hash.
- **Chords** — one of four A-minor progressions chosen by hash bits
  (Am–F–C–G, Am–G–F–G, Dm–Am–F–G, Am–Em–F–G), one chord per bar,
  pad + bass on the chord root.
- **Melody** — A minor pentatonic, one note per vowel; the letters
  around the vowel walk the scale degree, and note length grows
  with word length (long words, long notes). The phrase repeats
  degree-shifted or truncates to fill 4–8 bars.
- **Drums** — kick template and hat density from hash bits, snare
  backbeat with a ghost note, hat accents where words start, and a
  snare fill in the last bar.

Example (Indonesian sample, `id-ms.tzf`): transcript
"Meng mengatakan suaraku memb memb membeli......." renders at
119 BPM over Am–F–C–G to a 9.6 s `voice-music.wav`.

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
workspace.blood     Blood 0.0.30 workspace
symphony/           the synthesis library (namespace symphony)
  lib.blood         oscillators, ADSR, drums, filters, effects,
                    sequencer, WAV renderer
  lib_tests.blood   frequency/envelope/WAV/clipping tests
  clone.blood       WAV reader, FFT, note/onset/tempo/chord analysis,
                    transcription, resynthesis
  clone_tests.blood FFT/dominant-note/analyze-resynthesize tests
  text_music.blood  deterministic text -> song mapping + renderer
  text_music_tests.blood determinism/clipping/duration tests
  midi.blood        SMF format 0/1 export, 0/1/2 import
  midi_tests.blood  MIDI roundtrip/running-status tests
  instruments.blood piano, guitar, bass synth, chorus
  instruments_tests.blood instrument decay/pitch/chorus tests
  synth.blood       biquad filters, flanger, FM, wavetable
  synth_tests.blood filter/flanger/FM/wavetable tests
demo/               demo song CLI (namespace demo)
clone/              clone CLI (namespace clone)
symphony-asr/       speech-to-text library (namespace ta);
                    transcribe_cpu is the pure-CPU path
symphony-asr-cli/   speech-to-text program root (entry ta.main)
voice-music/        voice -> music CLI (namespace voice_music)
web/                live web upload page + voice-music API
                    (see web/README.md)
*.wav               local renders (demo/clone/voice-music; gitignored,
                    regenerate with the commands above)
```

## Also included

- **Voice → text → music** — `voice-music/` transcribes speech with
  `symphony-asr` (Linux CPU port, id-ms/en model packs) and maps
  the text deterministically to melody/chords/drums.
- **Live web** — `web/` serves an upload page; POST a 16 kHz
  mono WAV to `/api/voice-music?lang=id|en`, get `{text, audio_url}`
  and play the rendered music. See `web/README.md`.
- **MIDI** — SMF format 0/1 export and 0/1/2 import in pure Blood
  (`symphony/midi.blood`); clone CLI writes `.mid`, imports `.mid` to WAV.
- **Instruments** — piano (inharmonic partials), guitar
  (Karplus-Strong pluck), bass synth, chorus (`symphony/instruments.blood`).
- **Clone accuracy** — autocorrelation tempo (demo detected 112.25 BPM
  vs 112 true) and melody separation via harmonic masking + Viterbi
  (precision 0.79, recall 0.86 on the demo ground truth).
- **ASR CPU tuning** — SIMD f32x8 FMA encoder (measured 3.8x faster
  encoder and 2.27x realtime end-to-end on the development VM, with
  identical transcripts; absolute speed depends on the machine).

## Roadmap

- Live playback via FFI audio backend
- Piano-roll web studio (browser editor, Blood renders)

## License

MIT. Blood and the Blood logo are trademarks of their respective
owners; this is an independent project.
