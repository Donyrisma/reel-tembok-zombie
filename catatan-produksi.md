# Catatan Produksi — "Tembok Pengaman Rumah: Dari Kayu ke Beton"

Channel: Semua Tentang Dunia · Format: reel vertikal 1080×1920 · 24 fps · durasi 59,7 dtk

## Disclaimer konten
- **Segmen zombie adalah FIKSI/HIBURAN**, bukan panduan konstruksi nyata dan bukan prediksi
  bencana. Serangan zombie tidak ada di dunia nyata.
- Yang tetap dijaga benar: prinsip fisika sederhana yang kualitatif — beton kuat menahan
  **tekan** (kompresi), baja tulangan kuat menahan **tarik** (tensile), dan kombinasi
  keduanya (beton bertulang) jauh lebih kaku/kuat daripada material tunggal. Ini pengetahuan
  teknik sipil standar; reel sengaja **tidak menyebut angka** (MPa dsb.) karena kualitatif
  cukup untuk konten hiburan.
- Perilaku zombie (ngepang, tangga manusia) murni komedi kartun.

## Gaya visual: diorama low-poly
- Empat kotak diorama kayu di "panggung museum": (1) rumah + papan dipaku, (2) palisade,
  (3) dinding bata, (4) tembok beton bertulang + balok contoh tulangan.
- Kamera dolly antar kotak dengan sway mengitari (orbit halus per kotak), tanpa hard cut.
- Climax: orbit 360° penuh mengelilingi kotak beton sambil zombie menyerah; ditutup vista
  pull-back + end card.
- Scene ringan (~240 mesh three.js flat shading) sehingga dirender **native 1080×1920**
  (tanpa trik upscale), Chromium headless + ffmpeg.

## Audio
- VO: edge-tts `id-ID-ArdiNeural`, rate +15%, trim senyap -38 dB (kepala 0,05 dtk / ekor 0,15 dtk).
- Musik: bed loop orisinal dibuat sendiri (numpy: Am–F–C–G, 104 BPM), volume 0,17,
  fade-in 1,5 dtk, duck otomatis saat VO.
- SFX: paket orisinal skill (whoosh, dentum, impact, pop, notif-sukses).
- Target loudness ±-13 LUFS, TP ≤ -1,0 dBTP.

## Beat timing (hasil final)
- Hook VO mulai 0,30 dtk; kartu FOLLOW pop 30,85 dtk (±52% durasi — sedikit di luar
  beat brand 45–50% karena durasi VO generasi 1–3; dikompromikan agar narasi tak terpotong).
- Chip fakta "BETON KUAT TEKAN + BAJA KUAT TARIK" 39,8–43,5 dtk.
- End card "SIAP DIKEPUNG!" 52,7 dtk + CTA komentar + 3 bubble contoh komentar 55,2–56,5 dtk.

## Catatan jujur
- Emoji dihilangkan dari chip/bubble karena font emoji tidak tersedia di Chromium headless.
- Orbit 360° dibuat mulus tanpa hard cut dengan menyambung sudut kamera dolly terakhir
  ke sudut awal orbit.
- Segmen zombie fiksi; tidak ada klaim kuantitatif tanpa sumber di dalam video.
