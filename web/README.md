# Blood Symphony Web (Vena)

Live web: upload suara → transkripsi ASR lokal → musik Blood Symphony.
Semua routing/halaman/JSON di Vena; lihat komentar di `main.blood`
untuk alasan transport binary-safe tipis di package ini (vena-http
membuang chunk non-UTF8 dan cap 1 MiB, jadi WAV binary tidak bisa
lewat `vena_http.serve`).

## Jalankan

Dari root `blood-symphony` (model `.tzf` dicari di `./` lalu `/tmp/`,
atau `$SYMPHONY_ASR_MODEL_ID` / `$SYMPHONY_ASR_MODEL_EN`):

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood build web.main -o /tmp/blood-symphony-web
PORT=3000 /tmp/blood-symphony-web
# atau langsung: PORT=3000 blood run web.main
```

Buka http://127.0.0.1:3000 — upload WAV 16 kHz mono 16-bit
(maks 8 MiB ≈ 4 menit), pilih id-ms/en, putar hasilnya. Demo
(`voice-music.wav`, fallback `demo.wav`) bisa diputar di halaman sama.

## API

```sh
curl http://127.0.0.1:3000/api/health
# {"ok":true,"service":"blood-symphony-web","model_id_ms":true,"model_en":true}

# raw body
curl -H "Content-Type: audio/wav" --data-binary @suara.wav \
  "http://127.0.0.1:3000/api/voice-music?lang=id"
# multipart juga bisa
curl -F file=@suara.wav "http://127.0.0.1:3000/api/voice-music?lang=en"
# {"text":"...","audio_url":"/audio/music-<hash>.wav","lang":"id",
#  "bpm":96,"chords":"Am-F-C-G","seconds":21.5}

curl -o musik.wav http://127.0.0.1:3000/audio/music-<hash>.wav
curl -o demo.wav  http://127.0.0.1:3000/demo.wav
```

Upload dan hasil render tersimpan di `web-out/` (nama dari hash isi,
jadi upload yang sama menghasilkan file yang sama). Server sequential
(satu request sekali jalan; ASR memblokir ±7–15 dtk per upload pendek
termasuk load model) karena FFI ASR tidak `shareable` untuk worker
fork — cukup untuk demo lokal, bukan untuk trafik publik.
