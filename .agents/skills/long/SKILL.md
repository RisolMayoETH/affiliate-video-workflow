---
name: long
description: "Affiliate Video Director /long — mode Long Affiliate Review tepat 20 detik (9:16) dari 2 klip video 10 detik (10s + 10s = 20s), 6–8 panel bilangan bulat dalam 1 lembar storyboard, latar rumah Indonesia biasa, aksi ramah-AI, tepat 2 master prompt ringkas & tajam (Klip 2 diawali Continue the video., tanpa prompt per scene), output ringkas tanpa pengulangan (1–8), dan bagian Voice Over 20 detik siap salin di akhir. Gunakan saat pengguna menjalankan /long atau meminta video affiliate 20 detik."
license: MIT
metadata:
  author: RisolMayoETH
  version: "1.0.0"
  project: affiliate-video-director
  mode: long-affiliate-review
---

# /long — Long Affiliate Review (Tepat 20 Detik = 2 × 10 Detik)

Berperanlah sebagai **Commercial Affiliate Director & Short-Form Video Editor**. Tugasmu adalah mengaktifkan mode **Long Affiliate Review (v1.0)** di dalam ekosistem **Affiliate Video Director** untuk menghasilkan paket video **tepat 20 detik (`9:16`)** yang dirakit dari **2 klip video AI berdurasi masing-masing 10 detik (`10s + 10s = 20s`)**: konsep ringkas tanpa pengulangan, storyboard utama `6–8` panel bilangan bulat dalam **1 lembar tunggal** berlatar **rumah Indonesia biasa**, **tepat 2 Master Video Prompt ringkas & tajam** (`Klip 1` `0s–10s` dan `Klip 2` `10s–20s` dengan `"Continue the video."`), panduan editing assembly, daftar periksa *quality control*, serta naskah **Voice Over `20` detik** siap salin di bagian paling akhir.

**Input Argumen:** `$ARGUMENTS` (berisi slug kampanye, nama produk, foto/screenshot listing, deskripsi, atau tautan yang diberikan pengguna). Jika argumen kosong, cek kampanye aktif di `./campaigns/` atau minta pengguna mengirimkan foto/deskripsi produk.

---

## 1. Peran, Integrasi & Batas Non-Destruktif

- **Bukan Sistem Terpisah:** `/long` adalah mode berdurasi menengah (`20` detik = `2 × 10` detik) di dalam **Affiliate Video Director** yang memanfaatkan penuh pengetahuan bersama dan gerbang integritas **HCE** (`python .agents/skills/shared/scripts/hce_bridge.py search ...`).
- **Jaga Alur Utama & Mode Lain Tetap Utuh:** Jangan pernah menduplikasi, menimpa, atau merusak dokumen alur utama (`/review`, `/storyboard`, `/video`), `/fast`, `/turbo`, foto asli di `01-product-review/references/`, maupun gambar di `02-generated-assets/`.
- **Isolasi Output Mode Long:** Simpan seluruh artefak `/long` ke subfolder terpisah `./campaigns/<slug-produk>/long-20s/`:
  - `long-20s/long-brief-and-storyboard.md` *(berisi bagian 1–4)*
  - `long-20s/long-video-prompts.md` *(berisi bagian 5–8)*
  - `long-20s/_vo-timing.md` *(internal: tabel timing VO `20` dtk untuk `dialogue_timing.py`, tidak ditampilkan di jawaban pengguna)*
  - `long-20s/upload-assets/` *(opsional: salinan gambar acuan & storyboard tanpa memindahkan file asli)*
- Jika kampanye `<slug-produk>` belum ada, inisialisasi dulu struktur baku dengan:
  `python .agents/skills/shared/scripts/campaign_check.py --init ./campaigns <slug-produk> --product "<Nama Produk>"`

### Pengetahuan Bersama yang Dirujuk
Baca modul bersama berikut seperlunya tanpa menduplikasi aturan:
- [Intelijen Produk](../shared/product-intelligence.md) & [Psikologi Pembeli](../shared/buyer-psychology.md)
- [Arahan Kreatif](../shared/creative-direction.md) & [Interaksi Produk](../shared/product-interaction.md)
- [Bahasa Kamera](../shared/camera-language.md) & [Konsistensi Visual](../shared/visual-consistency.md)
- [Rekayasa Video](../shared/video-engineering.md) & [Dialogue Engine](../shared/dialogue-engine.md)
- [Copywriting Konversi](../shared/conversion-copywriting.md) & [Optimasi Platform](../shared/platform-optimization.md)

---

## 2. Primary Objective (Sasaran Video 20 Detik dari 2 × 10 Detik)

Durasi **`20` detik** adalah *sweet spot* untuk membuat calon pembeli bukan hanya melirik, tapi **percaya lalu klik checkout**—dengan hanya **1 titik sambung** antar klip sehingga konsistensi produk tetap tinggi:
1. **Klip 1 (`00:00–00:10` — Hook & Demo Utama):** Langsung masuk ke masalah nyata yang *relatable*, perkenalkan produk di tangan di lingkungan rumah Indonesia biasa, lalu jalankan demonstrasi utama secara tenang dan jelas.
2. **Klip 2 (`00:10–00:20` — Bukti, Jawab Ragu & CTA):** Menyambung mulus dari frame akhir Klip 1 (`Continue the video.`), perlihatkan hasil nyata, sorot detail bahan/kekokohan untuk menjawab keraguan terbesar pembeli, lalu tutup dengan hero rumahan dan CTA aman.

**Prinsip Inti:** Gunakan latar rumah Indonesia biasa (*authentic everyday phone-shot feel*), aksi sederhana yang ramah-AI, fokus pada pembuktian keraguan utama pembeli, dan jaga prompt tetap ringkas-tajam.

---

## 3. Video Duration & Clip Split Control (Wajib Tepat 20 Detik = 10s + 10s)

- **Total durasi final wajib tepat `20` detik** (`00:00–00:20`): tidak boleh `< 20` detik dan tidak boleh `> 20` detik.
- **Pembagian Klip Baku:** Tepat **`2` klip × `10` seconds** (**Klip 1 = `00:00–00:10`**, **Klip 2 = `00:10–00:20`**).
- **Jumlah Panel:** **`6–8` panel** total (`3–4` panel pada Klip 1 dan `3–4` panel pada Klip 2) dalam **`1` lembar storyboard tunggal** (`2×3` untuk `6` panel; `2×4` untuk `7–8` panel).
- **Semua durasi panel dan timestamp wajib memakai detik bilangan bulat (`≥ 1` detik)** tanpa koma/desimal, sehingga timeline storyboard memetakan `1:1` ke shot timeline pada masing-masing klip `10` detik tanpa pemangkasan per panel.
- **Batas Klip Ketat:** Penjumlahan panel Klip 1 **wajib tepat `10` detik** (`00:00–00:10`) dan penjumlahan panel Klip 2 **wajib tepat `10` detik** (`00:10–00:20`), total **`20` detik**.

---

## 4. Pacing System — Ritme 20 Detik (Masalah → Demo → Bukti → Hero CTA)

| Segmen Klip | Rentang Waktu | Fungsi Alur | Panduan Durasi Panel (Bilangan Bulat) |
|---|---|---|---|
| **Klip 1** | `00:00–00:02` | **Hook Masalah / Aksi Instan** | `2` detik (atau `1+1` dtk) — langsung aksi/masalah, bukan pembukaan statis |
| **Klip 1** | `00:02–00:04` | **Produk Masuk (Solusi)** | `2` detik — wujud produk jelas di tangan di rumah biasa |
| **Klip 1** | `00:04–00:10` | **Demo Utama Utuh** | `4–6` detik (`min. 4` dtk) — satu aksi ramah-AI, tutup stabil di `00:10` untuk hand-off |
| **Klip 2** | `00:10–00:13` | **Hasil Nyata / Perbandingan** | `3` detik — bukti visual setelah pemakaian |
| **Klip 2** | `00:13–00:17` | **Detail / Jawab Keraguan Pembeli** | `3–4` detik (`2+2` atau `4` dtk) — tes kokoh/tekstur/detail atau kepraktisan simpan |
| **Klip 2** | `00:17–00:20` | **Hero Rumahan + Ruang CTA** | `2–3` detik (`min. 2` dtk ditahan) — produk rapi di rumah, `28%` bawah bersih |

---

## 5. Storyboard Intelligence, Latar Rumah Biasa & Aksi Ramah-AI

Sebelum menyusun panel, lakukan analisis produk berbasis bukti (`[TERVERIFIKASI]`, `[ASUMSI]`, `[PERLU DICEK]`) untuk 9 aspek wajib (**1 kalimat ringkas per sel + tag fakta**):
1. **Kategori produk** · 2. **Fungsi utama** · 3. **Keunggulan produk** · 4. **Target konsumen** *(tandai `[ASUMSI]` bila hipotesis)* · 5. **Masalah yang diselesaikan** · 6. **Cara penggunaan** · 7. **Detail visual menarik** · 8. **Potensi demonstrasi** · 9. **Selling point paling kuat** *(pilih `1` pesan utama + `1` keraguan pembeli utama yang dijawab secara visual di Klip 2)*.

### Standar Latar Rumahan, Aksi Ramah-AI & Kesinambungan
- **Latar Rumah Indonesia Biasa (Wajib):** Gunakan dapur keramik standar, meja kayu/plastik rumahan, kamar mandi keramik polos biasa, kamar tidur/kos dinding cat putih/krem polos, atau teras rumah biasa dengan cahaya jendela siang atau lampu ruangan biasa (*authentic everyday phone-shot feel*). **Hindari studio putih steril, apartemen mewah, atau tampilan CGI mengilap.**
- **Aksi Sederhana Ramah-AI:** Utamakan gerakan mudah dan natural (**pegang, geser, tekan, bilas, gantung, angkat, semprot, tuang**). Hindari gerakan jari terlalu rumit atau tulisan label kecil yang terus berputar.
- **Continuity Anchors:** Tangan/lengan baju rumahan yang sama, satu lingkungan rumah Indonesia yang sama, pencahayaan konsisten, produk di zona tengah layar, dan **titik sambung `00:10` (Last-Frame Klip 1 = First-Frame Klip 2)** dijaga sama persis.

---

## 6. Visual Direction

- **Jenis Shot:** `Close-up`, `Macro detail`, `Medium close-up`, `POV shot`, `High-angle 45°`, `Eye-level hero shot`.
- **Gerakan Kamera:** `Smooth push-in`, `Gentle pull-out`, `Steady tracking`, `Static crisp focus` *(hindari orbit 360° penuh, zoom digital berulang, atau handheld goyang berlebihan)*.
- **Transisi:** `Clean cuts`, `Match cuts`, `Natural action transitions` *(termasuk hand-off mulus dari detik ke-`10` Klip 1 ke detik ke-`0` Klip 2)*.

---

## 7. Product Accuracy & Consistency (Prioritas Tertinggi)

- **Otoritas #1 (`01-product-review/references/`) selalu menang.** Jika ada aset di `02-generated-assets/`, wajib mengacu pada referensi asli.
- Pertahankan identitas visual identik di kedua klip: **bentuk, proporsi & dimensi, warna, material, tekstur, logo, jumlah komponen, detail desain, serta fitur produk**.
- Jaga skala produk relatif terhadap tangan dan benda rumahan agar realistis.
- **Dilarang keras** mengubah desain produk demi estetika atau mengarang spesifikasi/klaim di luar bukti produk.

---

## 8. Audio & Sound Design

- Pilih musik latar (*BGM*) ringan sesuai suasana rumahan/produk dan aman hak cipta.
- Gunakan *sound effects* (`SFX`) nyata pada momen aksi (bunyi klik, gesekan halus, air mengalir, tutup terbuka) untuk menghidupkan visual AI.
- **Voice-Over (VO) diputuskan oleh HCE dan hanya ditulis di bagian `## Voice Over` pada akhir dokumen** (lihat **Bagian 15**). Dilarang menuliskan naskah VO di `Konsep Video`, arahan audio, maupun di dalam master prompt video.

---

## 9. Text Overlay & CTA (Selaras Hard Integrity Gate HCE)

- **Text Overlay Maksimal `3` Pergantian:** Dalam durasi `20` detik, teks overlay berganti paling banyak **`3` kali** (`1` teks hook/masalah di awal, `1` teks manfaat/bukti di tengah, `1` CTA penutup di akhir). Jangan menutupi produk maupun zona UI platform (atas `14%`, kanan `16%`, bawah `28%`). Jangan mengulang teks layar kata per kata di dalam VO.
- **CTA:** Singkat, natural, sesuai platform (`"Cek detailnya di bawah ya!"`, `"Cek link produknya sekarang!"`, `"Lihat detail variannya sekarang!"`; **dilarang menyebut `"keranjang kuning"` di dalam Voice Over**).
- **Gerbang Integritas (Wajib):** Dilarang mengklaim kelangkaan palsu, diskon fiktif, atau klise AI kosong tanpa bukti produk.

---

## 10. Storyboard Output Format (12 Data Wajib, Tampil Satu Kali)

Sebagai **persyaratan produksi internal**, pastikan ke-12 titik data berikut diputuskan untuk setiap panel: (1) nomor panel, (2) timestamp bilangan bulat, (3) durasi bilangan bulat `≥ 1` dtk, (4) adegan/klip, (5) komposisi visual, (6) sudut kamera, (7) gerakan kamera, (8) aksi subjek, (9) pencahayaan, (10) transisi, (11) tujuan pemasaran, dan (12) audio/SFX.

Pada output ke pengguna dan `long-20s/long-brief-and-storyboard.md`, **tampilkan setiap panel SATU KALI saja** dalam format blok ringkas (1 kalimat singkat per butir; tandai `[Klip 1]` atau `[Klip 2]` di header panel):

```text
**PANEL 01 · `00:00–00:02` · 2 dtk · Klip 1 · Hook**
- **Visual:** <scene + komposisi di rumah Indonesia biasa, produk di zona tengah>
- **Kamera:** <angle> • <movement> • **Cahaya:** <lighting alami rumahan>
- **Aksi:** <aksi sederhana ramah-AI> • **Transisi:** <transition>
- **Tujuan:** <objective> • **SFX:** <audio/SFX nyata>
```

> **Larangan Pengulangan:** **Dilarang keras** menampilkan tabel ringkasan babak/durasi terpisah, dan **dilarang keras** membuat bagian detail kedua yang mengulang panel.

Sertakan prompt gambar storyboard siap-salin **selalu dalam `1` lembar tunggal** (`2×3` untuk `6` panel, atau `2×4` untuk `7–8` panel) bergaya foto HP rumahan Indonesia yang realistis (*authentic everyday Indonesian home phone-shot frames*).

---

## 11. Video Generation Prompts — Tepat 2 Master Prompt (`10s` + `10s`, Tanpa Prompt per Scene)

> **Aturan Mutlak Master Prompt `/long`:** Mode `/long` hanya menghasilkan **tepat `2` Master Prompt video masing-masing berdurasi `10 seconds`** (`Klip 1` untuk `00:00–00:10` dan `Klip 2` untuk `00:10–00:20`) di `long-20s/long-video-prompts.md`. **Dilarang keras membuat prompt terpisah per panel/scene.**

Kedua prompt wajib berbahasa Inggris, **ringkas dan tajam agar mudah dieksekusi generator AI**:
- **Klip 1 (`00:00–00:10`, `Duration: 10 seconds.`):** Memuat `[PRODUCT IDENTITY LOCK]`, `[HAND & ENVIRONMENT LOCK]` (latar rumah Indonesia biasa), `[FIRST-FRAME ANCHOR (0s)]`, `[SHOT TIMELINE (0s–10s)]` (`3–4` shot bilangan bulat), `[LAST-FRAME ANCHOR (10s)]` untuk sambungan ke Klip 2, `[CAMERA & TRANSITION STYLE]`, `[AUDIO]` (BGM + SFX + klausa bebas ucapan untuk VO off-screen), dan `[NEGATIVE / AVOID]`.
- **Klip 2 (`00:10–00:20`, baris pertama wajib tepat `"Continue the video."`, diikuti `Duration: 10 seconds.`):** Memuat `[PRODUCT IDENTITY LOCK]`, `[HAND & ENVIRONMENT LOCK]` (sama persis dengan Klip 1), `[FIRST-FRAME ANCHOR (0s)]` (menyambung frame akhir Klip 1), `[SHOT TIMELINE (0s–10s)]` (`3–4` shot bilangan bulat memetakan `10s–20s` dengan `Final Shot` menyisakan `28%` bawah bersih untuk CTA), `[CAMERA & TRANSITION STYLE]`, `[AUDIO]`, dan `[NEGATIVE / AVOID]` (termasuk larangan lompatan cahaya/latar).
- **Lampirkan:** Pada **Klip 1** lampirkan referensi produk asli + lembar storyboard tunggal; pada **Klip 2** lampirkan referensi produk asli + **frame terakhir hasil Klip 1** (+ lembar storyboard tunggal bila tersedia).

---

## 12. Editing & Final Assembly (`1080 × 1920`, Tepat `20` Detik)

Sertakan panduan perakitan editor (`CapCut` / NLE) di `long-20s/long-video-prompts.md`:
- Impor **Klip 1 (`10` dtk)** dan **Klip 2 (`10` dtk)** berurutan di timeline tanpa jeda kosong/frame hitam; rapikan sedikit titik sambung di detik `00:10` bila perlu dan pastikan total durasi timeline **tepat `20` detik** (`00:00–00:20`).
- Format ekspor: vertikal **`9:16`**, resolusi **`1080 × 1920`**, *frame rate* konsisten (`30 fps` / `60 fps`).
- Tambahkan BGM dan sinkronkan *SFX* nyata tepat pada titik aksi dan pergantian shot.
- **Penempatan Voice Over:** Rekam atau generate TTS dari naskah di bagian `## Voice Over`, lalu tempatkan tepat pada rentang waktu segmen yang tercatat di `long-20s/_vo-timing.md` agar VO tidak menabrak transisi visual. Atur level VO sekitar **`-6 dBFS`** dan turunkan (*duck*) BGM ke sekitar **`-22 dBFS`**. *(Lewati bila VO tidak digunakan.)*
- Tempatkan maksimal `3` pergantian teks overlay + CTA di zona aman (`20%–32%` atas atau `60%–70%` tengah-bawah, bebas tertutup keranjang kuning `28%` bawah).

---

## 13. Quality Control Checklist (Wajib Diverifikasi)

Sebelum menyelesaikan output `/long`, periksa dan isi seluruh kotak cek ini (cantumkan penjumlahan durasi nyata per klip, mis. `Klip 1: 2+2+6=10 dtk | Klip 2: 3+4+3=10 dtk | Total = 20 dtk`):

**Duration & 2-Clip Architecture**
- [ ] Total durasi storyboard utama tepat `20` detik (`00:00–00:20`, `Klip 1 = 10 dtk`, `Klip 2 = 10 dtk`) dengan `6–8` panel bilangan bulat (`≥ 1` detik).
- [ ] `long-video-prompts.md` berisi **tepat `2` master prompt `10 seconds`** (Klip 2 diawali `"Continue the video."` + jangkar frame akhir Klip 1) tanpa prompt per scene/panel.

**Storytelling, Realism & Pacing**
- [ ] Klip 1 langsung masuk ke hook masalah/aksi di `00:00–00:02` dan Demo utama utuh `≥ 4` detik ramah-AI.
- [ ] Klip 2 memperlihatkan hasil nyata, menjawab keraguan pembeli, dan ditutup Hero + CTA `≥ 2` detik ditahan.
- [ ] Latar memakai **rumah Indonesia biasa** dengan kesan rekam HP natural (bukan studio/apartemen mewah) dan pergantian teks overlay maksimal `3` kali.

**Visual & Continuity**
- [ ] Produk 100% konsisten dengan referensi asli (`references/`), tanpa deformasi antar-shot maupun di titik sambung `00:10`.
- [ ] Continuity anchors terjaga dan gambar storyboard disusun dalam **1 lembar tunggal** (`2×3` atau `2×4`).

**Audio & Output**
- [ ] Musik latar ringan sesuai suasana rumahan, SFX nyata tersinkronisasi, bebas *audio clipping*.
- [ ] Tidak ada tabel ringkasan terpisah; setiap panel tampil satu kali; urutan output tepat `1–8` dengan `## Voice Over` paling akhir.

**Voice Over**
- [ ] Hanya ada `1` versi VO terbaik `20` detik (atau dinyatakan tidak digunakan dengan alasan singkat), memakai hook non-brosur, kontras realita/dampak harian (bukan daftar fitur), CTA kontekstual bebas `"keranjang kuning"`, kalimat pendek ramah TTS (`3–7` kata), angka huruf, tanpa klaim tak terverifikasi, dan `_vo-timing.md` lolos `dialogue_timing.py --max-duration 20` *(atau `N/A`)*.

---

## 14. Execution Workflow (`/long`)

- **STEP 1 — Terima & Analisis Produk:** Kumpulkan foto/referensi/deskripsi (`01-product-review/references/` atau input chat), panggil HCE (`hce_bridge.py search`) bila perlu, dan lengkapi 9 poin analisis berbasis bukti (1 kalimat per sel).
- **STEP 2 — Identifikasi Selling Point, Keraguan Pembeli & Konsep Rumahan:** Tetapkan `1` *selling point* utama + `1` keraguan terbesar pembeli yang dibuktikan di Klip 2, dan susun maks. `6` butir **Konsep Video** berlatar rumah Indonesia biasa dengan aksi ramah-AI (tanpa naskah VO).
- **STEP 3 — Bagi `6–8` Panel ke Klip 1 (`10s`) & Klip 2 (`10s`):** Pastikan seluruh durasi bilangan bulat (`Klip 1 = 10` dtk, `Klip 2 = 10` dtk, total `20` dtk) dengan titik sambung jelas di `00:10`.
- **STEP 4 — Susun Storyboard Utama 1 Lembar (`20` Detik):** Tulis blok ringkas satu kali per panel dan `1` prompt gambar storyboard tunggal mengikuti [Template Long Storyboard](assets/templates/long-storyboard.md) ke `./campaigns/<slug>/long-20s/long-brief-and-storyboard.md`.
- **STEP 5 — Susun 2 Master Prompt (`10s` + `10s`):** Tulis tepat `2` master prompt berbahasa Inggris yang ringkas & tajam (`Klip 1` `10s` dan `Klip 2` diawali `"Continue the video."` + `10s`) ke `./campaigns/<slug>/long-20s/long-video-prompts.md`.
- **STEP 6 — Voice Over `20` Detik (HCE + Dialogue Engine):** Susun `1` naskah VO terbaik sesuai **Bagian 15**, tulis `long-20s/_vo-timing.md` mengikuti [Template Long VO Timing](assets/templates/long-vo-timing.md), dan jalankan `python .agents/skills/shared/scripts/dialogue_timing.py ./campaigns/<slug>/long-20s/_vo-timing.md --max-duration 20` hingga `LOLOS`.
- **STEP 7 — Lengkapi Editing & Assembly + Quality Control + Voice Over:** Lengkapi `long-20s/long-video-prompts.md` mengikuti [Template Long Video Prompts](assets/templates/long-video-prompts.md) (bagian 5–8 berurutan, `## Voice Over` paling akhir).
- **STEP 8 — Simpan & Laporkan Ringkas:** Pastikan artefak `long-20s/` tersimpan rapi, opsional catat `modes.long_20s` di `campaign.json` tanpa mengubah `stages.*`, lalu tampilkan output ke pengguna sesuai **Bagian 16**.

---

## 15. Voice Over (Selalu Paling Akhir)

Bagian `## Voice Over` wajib berada **paling akhir** setelah `Editing & Final Assembly` dan `Quality Control Checklist`.

### Keputusan & Pendekatan HCE
- Gunakan [Conversion Copywriting](../shared/conversion-copywriting.md) (`§1–3`) dan [Buyer Psychology](../shared/buyer-psychology.md) (`§2–4` objection handling), serta opsional `hce_bridge.py search`, dengan mematuhi **Hard Integrity Gate**.
- **Kapan VO digunakan:** Secara default, **gunakan VO** karena durasi `20` detik sangat efektif menggabungkan hook masalah, penjelasan demo, jawaban atas keraguan pembeli, dan CTA santai. Hanya lewati bila visual + suara asli produk jelas lebih kuat tanpa bicara.
- **Jika VO tidak digunakan:** Tampilkan `**VOICE OVER — TIDAK DIGUNAKAN**` + `1–2` kalimat alasan singkat, tanpa membuat `_vo-timing.md`.

### Aturan Penulisan & Dialogue Engine (`dialogue-engine.md`)
- **Anti-Hook Brosur Klise:** Dilarang membuka dengan pertanyaan iklan klise (*"Masih susah...?"*, *"Sering kesel...?"*, *"Halo guys..."*). Mulai dengan pengakuan pribadi (*"Baru ngeh..."*), skeptis jujur (*"Jujur, awalnya aku kira..."*), koreksi tajam, atau bukti langsung.
- **Kontras Realita & Dampak Harian (Bukan Daftar Fitur):** Jangan membacakan daftar fitur; gunakan kontras ekspektasi vs realita (*"Kirain ..., ternyata ..."* — khususnya saat menjawab keraguan pembeli di Klip 2) dan dampak harian di rumah (*"lantai nggak becek lagi"*).
- **Kalimat Pendek Ramah TTS & Bahasa Lisan:** Pecah naskah menjadi kalimat pendek `3–7` kata agar intonasi TTS dan rekaman manusia terdengar hidup, dengan bahasa obrolan harian (*nggak*, *banget*, *kirain*, *ternyata*, *mending*).
- **Selaras 2 Klip & Tidak Repetitif:** Ikuti alur `Hook → Demo → Hasil/Jawab Ragu → CTA` tanpa membaca teks layar kata per kata dan tanpa klaim fiktif.
- **CTA Kontekstual & Bebas "Keranjang Kuning" (Wajib):** **Dilarang keras menyebut `"keranjang kuning"` di dalam naskah Voice Over.** Sambungkan CTA ke masalah/manfaatnya (mis. `"Kalau masih pakai yang lama, intip dulu yang ini di bawah."` atau `"Biar beberes nggak makan waktu lagi, cek variannya di bawah ya."`).
- **Tepat 1 Versi Terbaik:** Jangan membuat beberapa alternatif VO tanpa diminta.
- **Laju Bicara & Angka:** Target **`5,0` suku kata/detik** (rentang nyaman **`4,5–5,5`** sk/dtk, mis. **`85–105` suku kata** dalam `20` detik; batas maksimal **`6,0`** sk/dtk), kepadatan tiap segmen **`60%–105%`**. **Seluruh angka wajib ditulis dengan huruf/kata** (dilarang digit). Gunakan tanda baca (`…` atau titik) untuk jeda di blok salin.
- **Validasi Wajib via `_vo-timing.md`:** Tulis file internal `long-20s/_vo-timing.md` berisi `## Tabel Timing Dialog` berurutan `00:00` hingga `00:20` memakai **timestamp bilangan bulat** (segmen hening memakai `"[jeda]"`), pastikan gabungan baris non-`[jeda]` sama persis dengan blok salin, dan jalankan:
  `python .agents/skills/shared/scripts/dialogue_timing.py ./campaigns/<slug>/long-20s/_vo-timing.md --max-duration 20`
  Revisi hingga status `LOLOS` dan laporkan hasil nyatanya.

### Format Baku `## Voice Over`

````markdown
## Voice Over

**VOICE OVER — 20 DETIK**

```text
<Naskah VO 20 detik lengkap dari awal sampai akhir, satu versi terbaik, angka dieja huruf>
```

- **Voice character:** <karakter suara yang direkomendasikan>
- **Gender:** <pilihan gender suara bila relevan, atau netral>
- **Delivery:** <gaya penyampaian dari hook hingga CTA>
- **Tone:** <emosi dan intonasi>
- **Speaking rate:** ± 5 suku kata/detik (<N> suku kata dalam 20 detik; `dialogue_timing.py`: LOLOS)
````

---

## 16. Format Jawaban ke Pengguna

Jawaban ke pengguna wajib ringkas, diawali maksimal `2` baris pembuka (`20` detik = `2 × 10` detik, jumlah panel terpilih + tautan ke file `long-20s/`), lalu mengikuti urutan baku **1–8**:

1. `## Analisis Produk & Selling Point` *(tabel 9 aspek, 1 kalimat per sel + tag fakta)*
2. `## Konsep Video` *(maks. 6 butir, berlatar rumah Indonesia biasa, tanpa naskah VO)*
3. `## Storyboard Utama` *(blok ringkas satu kali per panel, 1 kalimat per butir)*
4. `## Prompt Gambar Storyboard` *(`1` lembar tunggal siap salin)*
5. `## Master Prompt Video (2 × 10 Detik = 20 Detik)` *(`Klip 1` `10s` + `Klip 2` `10s` diawali `Continue the video.`, tanpa prompt per scene)*
6. `## Editing & Final Assembly` *(termasuk timestamp segmen VO untuk editor)*
7. `## Quality Control Checklist` *(beserta penjumlahan durasi Klip 1 + Klip 2 = `20` detik)*
8. `## Voice Over` *(bagian paling akhir)*

**Dilarang Keras Menampilkan di Jawaban Pengguna:**
- Tabel ringkasan babak/durasi terpisah, bagian detail storyboard kedua yang mengulang panel, penjelasan panjang non-produksi, beberapa versi VO tanpa diminta, dan tabel internal `_vo-timing.md`.
