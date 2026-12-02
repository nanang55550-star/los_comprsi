# TikTok Compression Patcher Pro (v3.0.0)
Anti-Compression HD Re-encoder & ISOBMFF Binary Container Patcher untuk TikTok & Reels (Alight Motion / CapCut / AMV / Jedag-Jedug)

---

## 🌟 Yang Baru di Versi Upgrade (v3.0.0)

### 1. 🧬 Binary ISOBMFF MP4 Container Patcher (Inti Anti-Kompresi)
- **FastStart Two-Pass Relocation (`ftyp ➔ moov ➔ free ➔ mdat`)**: Memindahkan atom indeks `moov` ke awal file dan menghitung ulang seluruh offset chunk (`stco` / `co64`) secara presisi agar server TikTok langsung membaca struktur stream tanpa memicu *timeout* transcoding.
- **Zeroing Jejak Encoder (`stsd` / `avc1` / `hvc1`)**: Menimpa 32-byte field `compressorname` dengan byte nol (`0x00`) untuk menghapus bersih sisa string `Lavc` / `x264` milik FFmpeg yang tidak terhapus oleh `-map_metadata -1`.
- **Zeroing Timestamps & QuickTime Master Tag**: Mengosongkan timestamp pembuatan (`mvhd`, `tkhd`, `mdhd` = `0`) serta menyuntikkan atom metadata QuickTime (`udta ➔ meta ➔ ilst ➔ ©too` = `"QuickTime Master"`).
- **Penyeragaman Timescale & Audio Sample Rate**: Mengunci *movie/track timescale* ke `1000` dan audio ke `48kHz` guna mencegah desinkronisasi durasi kontainer pada video 60fps maupun rasio non-9:16.

### 2. ⚡ Mode Container Patch Kilat Tanpa Re-encode (`-m container`)
- Khusus untuk file ekspor mentah ber-bitrate tinggi (misal hasil render Alight Motion 30–60 Mbps) yang tidak ingin di-encode ulang.
- Memproses video dalam hitungan detik menggunakan stream copy (`-c copy`) yang dipadukan langsung dengan **ISOBMFF Binary Patcher**, menjaga kualitas gambar & suara asli tetap 100% *bit-exact* (`patched_<nama_file>.mp4`).

### 3. ⚙️ Konfigurasi Terpisah & Tersimpan Permanen (`config.py` & `config.json`)
- **Tersimpan Otomatis**: Setiap kali kamu mengubah bitrate, preset, framerate, atau fitur lainnya di menu, pengaturannya otomatis tersimpan ke `config.json`.
- **Tidak Hilang Saat Keluar**: Ketika skrip ditutup atau terminal di-restart, konfigurasi yang kamu atur tetap tersimpan.
- **Preset Kustom**: Kamu bisa menyimpan preset racikan sendiri (misal: *"Preset Jedag Jedug 60fps"*, *"Preset Anime Anti-Blur"*) dan memuatnya kapan saja melalui menu **[8]**.
- **Folder Pusat Fleksibel**: Kamu bisa mengubah folder penyimpanan video sesuai keinginan tanpa harus mengedit kode.

### 4. 📦 Mode Pemrosesan Batch (Multi-Video Sekaligus)
- Mendukung pemrosesan banyak video sekaligus baik untuk mode *Re-encode + Binary Patch*, *Container Patch Kilat*, maupun *Crop*:
  - Pilih satu video: `1`
  - Pilih beberapa video: `1, 3, 5` atau `1 3 5`
  - Pilih rentang video: `1-4`
  - Pilih SEMUA video sekaligus: ketik `all` atau `a`
  - Drag-and-drop / paste path video eksternal langsung ke terminal.

### 5. ✨ Filter Smart Sharpen & Audio Loudness Normalization
- **Smart Sharpening (Unsharp Mask)**: Meningkatkan ketajaman *micro-contrast* pada garis objek agar tetap tajam (*ultra-crisp*) setelah dikompresi TikTok (rekomendasi kekuatan `0.35`–`0.45` untuk konten anime/2D).
- **Audio Loudness Normalization (EBU R128)**: Menormalkan audio video ke standar TikTok (`-14 LUFS`, `True Peak -1.5 dB`, `48kHz`) agar volume konsisten dan tidak ditekan paksa oleh limiter server.

### 6. 🎯 Paksa 60 FPS & Deteksi Hardware Acceleration
- Opsi memaksa framerate ke `60 FPS` atau mempertahankan framerate asli sumber (`0`).
- Otomatis mendeteksi encoder GPU/Hardware yang tersedia di perangkat: `libx264` (CPU), `h264_nvenc` (NVIDIA), `h264_qsv` (Intel QuickSync), `h264_videotoolbox` (Apple), `h264_vaapi` (Linux), dan `h264_mediacodec` (Android).

### 7. 🔍 Video Inspector & Verifikasi FastStart
- Menu **[7]** menampilkan detail spesifikasi teknis video: resolusi asli, rasio aspek, durasi, framerate (FPS), codec video & audio, bitrate, status posisi atom **FastStart (`moov`)**, serta **Encoder Tag** aktif.

---

## 📂 Struktur File

| File | Deskripsi |
|---|---|
| `tools.py` | Program utama dengan CLI, mesin FFmpeg, ISOBMFF Binary MP4 Patcher, dan menu interaktif. |
| `config.py` | Modul pengelola konfigurasi (`ConfigManager`), schema, dan handler I/O. |
| `config.json` | File konfigurasi format JSON tempat semua pengaturan dan preset kustom tersimpan permanen. |

---

## 🚀 Cara Menjalankan

### Mode Menu Interaktif
```bash
python tools.py