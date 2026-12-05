# Turbo Video Prompts, QC & Voice Over (15s) — <Nama Produk>

- **Slug Kampanye:** `<slug-produk>`
- **Mode:** `Turbo Affiliate Review v1.2` (`/turbo` — Sekali Jalan, `6–9` panel)
- **Acuan Storyboard:** `turbo-15s/turbo-brief-and-storyboard.md` & **1 lembar gambar** `turbo-15s/upload-assets/storyboard-1sheet.png`
- **Target Output Final:** `9:16` (`1080 × 1920 px`), tepat **`15` detik**
- **Aturan Generator Video:** Seluruh prompt memakai **detik bilangan bulat** tanpa koma/desimal, ringkas & tajam, tanpa prompt terpisah per panel.

---

## 5. Master Prompt Video (15 Detik Sekali Jalan)

### Mode A (Utama Sekali Jalan — `1×` Generasi Langsung `15` Seconds)

- **Durasi Generasi AI:** `15` seconds *(bilangan bulat tepat `15` detik sekali jalan)*
- **Gambar Referensi Wajib:** `01-product-review/references/...` *(Otoritas #1)*, `turbo-15s/upload-assets/storyboard-1sheet.png` *(1 lembar storyboard tunggal)*
- **Copy-Ready Master Prompt (English):**
```text
Duration: 15 seconds. Vertical 9:16 authentic everyday Indonesian home affiliate video following a clear problem -> demo -> proof -> hero CTA flow.

[PRODUCT IDENTITY LOCK]:
Strictly preserve the exact physical design, shape, proportions, colors, materials, textures, logo, and component count of the product from the attached original product reference photos across every shot.

[HAND & ENVIRONMENT LOCK]:
Maintain continuity across all shots: the exact same Indonesian adult hand (sawo matang skin, clean natural nails, consistent casual home sleeve, no face), ONE ordinary everyday Indonesian home room (plain painted wall, standard ceramic tile or simple wooden table, soft natural window daylight — authentic phone-shot realism, NOT a luxury apartment or studio), and keep the product centered in the middle zone.

[FIRST-FRAME ANCHOR (0s)]:
<Exact visual state of product, hand, camera angle, and ordinary home setting at 0s.>

[SHOT TIMELINE (0s–15s)]
- Shot 1 (0s–2s, Hook): Immediate relatable action/problem hook ...
- Shot 2 (2s–4s, Reveal): Product clearly shown in hand ...
- Shot 3 (4s–8s, Core Demo): Simple, steady AI-friendly product demonstration ...
- Shot 4 (8s–11s, Result Proof): Clear visual result in the same home setting ...
- Shot 5 (11s–13s, Detail/Proof): Close-up texture/material proof ...
- Final Shot (13s–15s, Hero + CTA): Clean, steady product hero showcase in the same ordinary home room held for 2 seconds, leaving the bottom 28% completely uncluttered for CTA overlay.

[LAST-FRAME ANCHOR (15s)]:
Clean centered hero framing in the 18%–68% upper-middle zone with uncluttered 28% bottom zone.

[CAMERA & TRANSITION STYLE]
Authentic handheld-steady phone-shot style combining close-ups, steady POV demo, and gentle push-in/tracking connected by clean cuts and natural action transitions.

[AUDIO]
Light, clean background music matched to the everyday home mood, crisp realistic product SFX synced to each action and cut, no audio clipping. No on-camera speaking, no lip-sync, no generated speech; leave clean audio space for an off-screen Indonesian voice-over added in editing.

[NEGATIVE / AVOID]
No product morphing or color shift, no missing or invented parts, no logo distortion, no extra fingers, no intricate unnatural finger gymnastics, no human face, no luxury studio or glossy CGI look, no arrows, no graphic lines, no burned-in text, no marketplace UI, no watermarks.
```

---

### Mode B (Cadangan — Segmentasi `2–3` Klip Bilangan Bulat `≤ 10` Detik)

> Dipakai hanya bila generator video belum mendukung `15` detik sekaligus. Contoh pola: **`8s + 7s = 15s`**, **`10s + 5s = 15s`**, atau **`5s + 5s + 5s = 15s`**. Baris pertama **Klip 02** (dan **Klip 03**) **wajib diawali tepat dengan `"Continue the video."`**.

#### Klip 01 — `<Babak Pembuka>` (`<X>` Seconds, mis. `8`s)
- **Gambar Referensi Wajib:** `01-product-review/references/...` *(Otoritas #1)*, `turbo-15s/upload-assets/storyboard-1sheet.png`
```text
Duration: <X> seconds. Vertical 9:16 authentic everyday Indonesian home affiliate video (Part 1).
[PRODUCT IDENTITY LOCK]: Strictly match exact shape, proportions, colors, materials, textures, logo, and component count from the attached original product reference photo across every shot.
[HAND & ENVIRONMENT LOCK]: Consistent Indonesian adult hand (casual home sleeve, no face), ONE ordinary everyday Indonesian home room, natural window daylight, product centered.
[FIRST-FRAME ANCHOR (0s)]: <Exact starting state at 0s.>
[SHOT TIMELINE (0s–<X>s)]
- Shot 1 (0s–2s, Hook): ...
- Shot 2 (2s–<X>s, Reveal & Demo): ...
[LAST-FRAME ANCHOR (<X>s)]: <Exact ending pose for seamless hand-off to Clip 02.>
[AUDIO]: Light everyday home BGM + crisp product SFX; no on-camera speaking, no lip-sync, no generated speech; leave clean space for off-screen VO.
[NEGATIVE / AVOID]: No product morphing, no extra fingers, no human face, no luxury studio look, no burned-in text, no watermarks.
```

#### Klip 02 — `<Babak Lanjutan>` (`<Y>` Seconds, mis. `7`s)
- **Gambar Referensi Wajib:** `01-product-review/references/...` *(Otoritas #1)*, **frame terakhir Klip 01**, `turbo-15s/upload-assets/storyboard-1sheet.png`
```text
Continue the video.
Duration: <Y> seconds. Vertical 9:16 authentic everyday Indonesian home affiliate video continuing seamlessly from Clip 01.
[PRODUCT IDENTITY LOCK]: Strictly match exact shape, proportions, colors, materials, textures, logo, and component count from Clip 01 and original product references.
[HAND & ENVIRONMENT LOCK]: Exact same Indonesian adult hand, casual home sleeve, ordinary home room, and natural window daylight as Clip 01.
[FIRST-FRAME ANCHOR (0s)]: Match the exact ending pose, angle, lighting, and product position of Clip 01.
[SHOT TIMELINE (0s–<Y>s)]
- Shot 1 (0s–3s, Result/Detail): ...
- Final Shot (3s–<Y>s, Hero + CTA): Steady product showcase in the same room, leaving the bottom 28% completely uncluttered for CTA.
[LAST-FRAME ANCHOR (<Y>s)]: Clean centered hero framing with uncluttered bottom 28%.
[AUDIO]: Continue the same light BGM + realistic product SFX; no on-camera speaking, no lip-sync, no generated speech; leave clean space for off-screen VO.
[NEGATIVE / AVOID]: No sudden lighting jump, no product morphing, no extra fingers, no human face, no luxury studio look, no burned-in text, no watermarks.
```

*(Tambahkan `#### Klip 03` dengan awalan `"Continue the video."` bila memakai pola `3` klip seperti `5+5+5`.)*

---

## 6. Editing & Final Assembly

1. **Susun Timeline (`CapCut` / NLE):**
   - **Jalur Mode A (`1` klip `15s`):** Impor klip `15` detik, pastikan durasi tepat **`15` detik** (`00:00–00:15`) tanpa frame hitam/jeda (jika sedikit berlebih, trim hanya di bagian akhir).
   - **Jalur Mode B (`2–3` klip `≤ 10s`):** Susun Klip `01`..`02/03` berurutan hingga total tepat **`15` detik**.
2. **Pengaturan Ekspor:** Rasio **`9:16`**, resolusi **`1080 × 1920 px`**, *frame rate* konsisten (`30 fps` atau `60 fps`).
3. **Sinkronisasi Audio, SFX & Voice Over (`## Voice Over`):**
   - Tambahkan BGM ringan rumahan dan selaraskan SFX nyata pada titik aksi/cut.
   - Tempatkan rekaman/TTS VO dari `## Voice Over` tepat pada rentang waktu segmen di `_vo-timing.md` (mis. `00:00–00:05`, `00:05–00:11`, `00:11–00:15`); atur VO di **`-6 dBFS`** dan turunkan BGM ke **`-22 dBFS`**. *(Lewati bila VO tidak digunakan.)*
4. **Penempatan Text Overlay & CTA (Maks. `2–3` Pergantian):** Teks manfaat singkat di zona `20%–32%` atau `60%–70%` dan CTA jujur di atas zona `28%` bawah layar (`"Cek detailnya di bawah ya!"` / `"Cek link produknya sekarang!"` — bebas `"keranjang kuning"` di VO).

---

## 7. Quality Control Checklist

**Duration & Prompt**
- [ ] Total durasi storyboard utama tepat `15` detik (`00:00–00:15`, penjumlahan: `<... = 15>` detik) dengan `6–9` panel memakai bilangan bulat (`≥ 1` detik).
- [ ] Mode A menyediakan `1` Master Prompt `15` seconds ringkas/tajam, dan Mode B (`2–3` klip `≤ 10s`) diawali `"Continue the video."` di Klip `02+` tanpa prompt per panel.

**Storytelling, Realism & Pacing**
- [ ] Hook langsung masuk ke masalah/aksi di `00:00–00:02`, Demo utama utuh `≥ 3` detik ramah-AI, dan Hero + CTA penutup ditahan `≥ 2` detik.
- [ ] Latar memakai rumah Indonesia biasa (kesan rekam HP natural, bukan studio mewah) dan pergantian teks overlay maksimal `2–3` kali.

**Visual & Continuity**
- [ ] Produk 100% konsisten dengan referensi asli, tanpa deformasi, dan storyboard disusun dalam `1` lembar tunggal.

**Audio & Output**
- [ ] Musik sesuai suasana rumahan, SFX nyata tersinkronisasi, bebas *audio clipping*; tidak ada tabel ringkasan terpisah; setiap panel tampil satu kali; urutan output tepat `1–8` dengan `## Voice Over` paling akhir.

**Voice Over**
- [ ] Hanya ada `1` versi VO terbaik `15` detik (atau dinyatakan tidak digunakan dengan alasan singkat), memakai hook non-brosur, kontras realita/dampak harian (bukan daftar fitur), CTA kontekstual bebas `"keranjang kuning"`, kalimat pendek `3–7` kata ramah TTS, angka huruf, tanpa klaim tak terverifikasi, dan `_vo-timing.md` lolos `dialogue_timing.py --max-duration 15` *(atau `N/A`)*.

---

## 8. Voice Over

**VOICE OVER — 15 DETIK**

```text
<Tulis satu naskah VO 15 detik terbaik lengkap dari awal sampai akhir — hook pengakuan/koreksi bukan tanya brosur, kontras realita + dampak harian bukan daftar fitur, CTA kontekstual tanpa "keranjang kuning", kalimat pendek 3–7 kata ramah TTS, angka ditulis huruf>
```

- **Voice character:** <karakter suara yang direkomendasikan>
- **Gender:** <pilihan gender suara bila relevan>
- **Delivery:** <gaya penyampaian dari hook hingga CTA>
- **Tone:** <emosi dan intonasi>
- **Speaking rate:** ± 5 suku kata/detik (`<N>` suku kata dalam 15 detik; `dialogue_timing.py`: LOLOS)

*(Jika HCE menilai VO tidak diperlukan, ganti blok di atas dengan `**VOICE OVER — TIDAK DIGUNAKAN**` dan 1–2 kalimat alasan singkat.)*
