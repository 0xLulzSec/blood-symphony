# symphony-asr

TinyASR speech-to-text in pure Blood, Linux CPU port.

Based on [mahimairaja/tinyasr.blood](https://github.com/mahimairaja/tinyasr.blood)
(Apache-2.0), itself a port of [TinyASR](https://github.com/dkaraush/tinyasr)
by dkaraush / TelegramMessenger (Apache-2.0). Model weights are unchanged
TinyASR packs, downloaded separately from Hugging Face
`TelegramMessenger/TinyASR`. See LICENSE and NOTICE.

## Linux CPU changes

- `--cpu` opens the CPU emulator device instead of Metal.
- `--cpu` decoding uses the pure-Blood greedy RNN-T decoder
  (`Rnnt.greedy`) instead of the Metal beam-search kernel, which
  returned empty transcripts under the emulator.
- Linux links `metal_stub.c`; no Metal/AVFoundation needed.
- `ta.transcribe_cpu(model_path, wav_path)` (cpu.blood) is the `--cpu`
  path as a library function — fbank -> encoder -> greedy RNN-T ->
  words, with no GPU device opened at all — so other packages
  (voice-music) can depend on this one. The program root therefore
  lives in `../symphony-asr-cli/` (entry `ta.main`, dispatch in
  `ta.cli`): a package listed in another member's deps may not
  provide `std.sys.Host` in its main.

## Use

```sh
curl -LO https://huggingface.co/TelegramMessenger/TinyASR/resolve/main/models/id-ms.tzf.gz
gunzip id-ms.tzf.gz
blood build --release symphony-asr-cli -o symphony-asr-bin   # from workspace root
./symphony-asr-bin transcribe id-ms.tzf speech-16k-mono.wav --cpu --time
```

Input: 16 kHz mono 16-bit WAV. Language is index 0 of the pack
(id for id-ms, en for en-es-it-pt).

Measured on the shared dev VM: 22.8 s English audio in 21.1 s
(~1.1x realtime), transcript near-exact; Indonesian word samples
transcribed recognizably.
