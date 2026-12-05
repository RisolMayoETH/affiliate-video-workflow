# Long Video Prompts, QC & Voice Over (20s = 2 × 10s) — <Nama Produk>

- **Slug Kampanye:** `<slug-produk>`
- **Mode:** `Long Affiliate Review v1.0` (`/long` — `6–8` panel)
- **Acuan Storyboard:** `long-20s/long-brief-and-storyboard.md`
- **Target Output Final:** `9:16` (`1080 × 1920 px`), tepat **`20` detik** (`Klip 1: 10s + Klip 2: 10s`)
- **Aturan Generator Video:** Tepat **2 Master Prompt berdurasi masing-masing `10 seconds`** yang ringkas & tajam, tanpa prompt terpisah per scene/panel.

---

## 5. Master Prompt Video (2 × 10 Detik = 20 Detik)

### Klip 1 (`00:00–00:10`, `10` Seconds — Hook, Produk Masuk & Demo Utama)

- **Durasi Generasi AI:** `10` seconds *(bilangan bulat tepat)*
- **Gambar Referensi Wajib:** `01-product-review/references/...` *(Otoritas #1)*, `<lembar storyboard tunggal>`
- **Copy-Ready Master Prompt Klip 1 (English):**
```text
Duration: 10 seconds. Vertical 9:16 authentic everyday Indonesian home affiliate video (Part 1 of 2: Hook, Reveal, and Core Demo).

[PRODUCT IDENTITY LOCK]:
Strictly preserve the exact physical design, shape, proportions, colors, materials, textures, logo, and component count of the product from the attached original product reference photos across every shot.

[HAND & ENVIRONMENT LOCK]:
Consistent Indonesian adult hand (sawo matang skin, clean natural nails, consistent casual home sleeve, no face), ONE ordinary everyday Indonesian home setting (plain painted wall, standard ceramic tile or simple wooden table, natural window daylight — authentic phone-shot realism, NOT a luxury apartment or studio), product centered in the middle zone.

[FIRST-FRAME ANCHOR (0s)]:
<Exact visual state at 0s: immediate relatable problem or action in the everyday Indonesian home.>

[SHOT TIMELINE (0s–10s)]
- Shot 1 (0s–2s, Hook): ...
- Shot 2 (2s–4s, Product Reveal): ...
- Shot 3 (4s–10s, Core Demo): Simple, steady AI-friendly product demonstration showing clear real-world use ...

[LAST-FRAME ANCHOR (10s)]:
<Exact steady ending pose of product, hand, angle, and lighting at 10s for seamless continuation into Clip 2.>

[CAMERA & TRANSITION STYLE]
Authentic handheld-steady phone-shot style combining close-ups, steady POV demo, and gentle push-in/tracking connected by clean cuts.

[AUDIO]
Light, clean background music matched to the everyday home mood, crisp realistic product SFX synced to each action, no audio clipping. No on-camera speaking, no lip-sync, no generated speech; leave clean audio space for an off-screen Indonesian voice-over added in editing.

[NEGATIVE / AVOID]
No product morphing or color shift, no missing or invented parts, no logo distortion, no extra fingers, no intricate unnatural finger gymnastics, no human face, no luxury studio or glossy CGI look, no erratic camera spin, no burned-in text, no watermarks.
```

---

### Klip 2 (`00:10–00:20`, `10` Seconds — Hasil Nyata, Jawab Ragu & Hero CTA)

- **Durasi Generasi AI:** `10` seconds *(bilangan bulat tepat)*
- **Gambar Referensi Wajib:** `01-product-review/references/...` *(Otoritas #1)*, **frame terakhir hasil render Klip 1**, `<lembar storyboard tunggal>`
- **Copy-Ready Master Prompt Klip 2 (English):**
```text
Continue the video.
Duration: 10 seconds. Vertical 9:16 authentic everyday Indonesian home affiliate video continuing seamlessly from Clip 1 (Part 2 of 2: Result Proof, Detail/Objection Answer, and Hero CTA).

[PRODUCT IDENTITY LOCK]:
Strictly preserve the exact same physical design, shape, proportions, colors, materials, textures, logo, and component count of the product from the attached original product reference photos and Clip 1 end frame across every shot.

[HAND & ENVIRONMENT LOCK]:
Exact same Indonesian adult hand, casual home sleeve, ordinary Indonesian home room, and natural window daylight as Clip 1 (no sudden lighting jump, no luxury studio shift), keeping the product centered in the middle zone.

[FIRST-FRAME ANCHOR (0s)]:
Match the exact ending pose, angle, lighting, and product position of Clip 1's last frame before transitioning smoothly into the result shot.

[SHOT TIMELINE (0s–10s, maps to 10s–20s)]
- Shot 1 (0s–3s, Result Proof): Clear visual result in the same home setting ...
- Shot 2 (3s–7s, Detail / Objection Answer): Steady close-up proving sturdiness, texture, or practical storage ...
- Final Shot (7s–10s, Hero + CTA): Clean, steady product hero showcase in the same ordinary home room held for 2-3 seconds, leaving the bottom 28% completely uncluttered for CTA overlay.

[CAMERA & TRANSITION STYLE]
Steady phone-shot realism with smooth macro/detail push-in and calm final hero settle, connected by clean natural cuts.

[AUDIO]
Continue the same light everyday background music and crisp realistic product SFX, no audio clipping. No on-camera speaking, no lip-sync, no generated speech; leave clean audio space for an off-screen Indonesian voice-over added in editing.

[NEGATIVE / AVOID]
No sudden lighting or room jump, no product morphing or color shift, no missing or invented parts, no logo distortion, no extra fingers, no human face, no luxury studio or glossy CGI look, no erratic camera spin, no burned-in text, no watermarks.
```

*(Sesuaikan jumlah baris `Shot` di Klip 1 dan Klip 2 agar memetakan `1:1` dengan `6–8` panel di `long-brief-and-storyboard.md`. Jika VO tidak digunakan, hapus kalimat tentang off-screen voice-over di `[AUDIO]` kedua klip.)*

---

## 6. Editing & Final Assembly

1. **Susun 2 Klip (`10s + 10s = 20s`):** Masukkan **Klip 1** (`00:00–00:10`) dan **Klip 2** (`00:10–00:20`) berurutan di editor (`CapCut` / NLE). Rapikan sambungan di titik `00:10` bila perlu dan pastikan durasi timeline tepat **`20` detik** (`00:00–00:20`) tanpa frame hitam/jeda.
2. **Pengaturan Ekspor:** Rasio **`9:16`**, resolusi **`1080 × 1920 px`**, *frame rate* konsisten (`30 fps` atau `60 fps`).
3. **Sinkronisasi Audio & SFX:** Tambahkan *BGM* ringan sesuai suasana rumahan, dan selaraskan *SFX* nyata tepat pada titik aksi dan pergantian shot.
4. **Penempatan Voice Over (`## Voice Over`):** Tempatkan rekaman/TTS VO tepat pada rentang waktu segmen yang tervalidasi di `_vo-timing.md` (mis. `00:00–00:04`, `00:04–00:10`, `00:10–00:14`, `00:14–00:17`, `00:17–00:20`); atur VO sekitar **`-6 dBFS`** dan turunkan BGM ke sekitar **`-22 dBFS`**. *(Lewati jika VO tidak digunakan.)*
5. **Penempatan Text Overlay & CTA (Maks. `3` Pergantian):**
   - Teks 1 (hook/masalah singkat) & Teks 2 (manfaat/bukti): zona aman `20%–32%` atau `60%–70%` tanpa menutupi produk.
   - CTA akhir (`00:17–00:20`, di atas zona `28%` bawah): kalimat singkat jujur (`"Cek detailnya di bawah ya!"` atau `"Cek link produknya sekarang!"` — bebas `"keranjang kuning"` di VO).

---

## 7. Quality Control Checklist

**Duration & 2-Clip Architecture**
- [ ] Total durasi storyboard utama tepat `20` detik (`00:00–00:20`, penjumlahan: `Klip 1: <...> = 10` dtk | `Klip 2: <...> = 10` dtk | `Total = 20` dtk) dengan `6–8` panel bilangan bulat (`≥ 1` detik).
- [ ] File `long-video-prompts.md` hanya berisi tepat `2` master prompt `10 seconds` (Klip 2 diawali `"Continue the video."`) tanpa prompt per scene/panel.

**Storytelling, Realism & Pacing**
- [ ] Klip 1 langsung masuk ke hook masalah/aksi di `00:00–00:02` dan Demo utama utuh `≥ 4` detik ramah-AI.
- [ ] Klip 2 memberi bukti hasil nyata, menjawab keraguan pembeli, dan ditutup Hero + CTA `≥ 2` detik ditahan.
- [ ] Latar memakai rumah Indonesia biasa (kesan rekam HP natural, bukan studio mewah) dan pergantian teks overlay maksimal `3` kali.

**Visual & Continuity**
- [ ] Produk 100% konsisten dengan referensi asli sepanjang Klip 1 dan Klip 2 tanpa deformasi di titik sambung `00:10`.
- [ ] Prompt gambar storyboard disusun dalam `1` lembar tunggal (`2×3` atau `2×4`).

**Audio & Output**
- [ ] Musik sesuai suasana rumahan, SFX nyata tersinkronisasi, tanpa *audio clipping*.
- [ ] Tidak ada tabel ringkasan terpisah; setiap panel tampil satu kali; urutan output tepat `1–8` dengan `## Voice Over` paling akhir.

**Voice Over**
- [ ] Hanya ada `1` versi VO terbaik `20` detik (atau dinyatakan tidak digunakan dengan alasan singkat), memakai hook non-brosur, kontras realita/dampak harian (bukan daftar fitur), CTA kontekstual bebas `"keranjang kuning"`, kalimat pendek `3–7` kata ramah TTS, angka huruf, tanpa klaim tak terverifikasi.
- [ ] File internal `_vo-timing.md` lolos validasi `dialogue_timing.py --max-duration 20` *(atau `N/A`)*.

---

## 8. Voice Over

**VOICE OVER — 20 DETIK**

```text
<Tulis satu naskah VO 20 detik terbaik lengkap dari awal sampai akhir — hook pengakuan/koreksi bukan tanya brosur, kontras realita + dampak harian bukan daftar fitur, CTA kontekstual tanpa "keranjang kuning", kalimat pendek 3–7 kata ramah TTS, angka ditulis huruf>
```

- **Voice character:** <karakter suara yang direkomendasikan>
- **Gender:** <pilihan gender suara bila relevan>
- **Delivery:** <gaya penyampaian dari hook hingga CTA>
- **Tone:** <emosi dan intonasi>
- **Speaking rate:** ± 5 suku kata/detik (`<N>` suku kata dalam 20 detik; `dialogue_timing.py`: LOLOS)

*(Jika HCE menilai VO tidak diperlukan, ganti blok di atas dengan `**VOICE OVER — TIDAK DIGUNAKAN**` dan 1–2 kalimat alasan singkat.)*
