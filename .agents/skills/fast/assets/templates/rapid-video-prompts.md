# Rapid Video Prompt, QC & Voice Over (10s) — <Nama Produk>

- **Slug Kampanye:** `<slug-produk>`
- **Mode:** `Rapid Affiliate Review v1.4` (`/fast` — `4–6` panel, Conversion-First)
- **Acuan Storyboard:** `rapid-10s/rapid-brief-and-storyboard.md`
- **Target Output Final:** `9:16` (`1080 × 1920 px`), tepat **`10` detik**
- **Aturan Generator Video:** Hanya **1 Master Prompt berdurasi bilangan bulat tepat `10 seconds`** yang ringkas & tajam, tanpa prompt terpisah per scene/panel.

---

## 6. Master Prompt Video (10 Detik)

> **Catatan:** Mode `/fast` hanya menyediakan **1 Master Prompt** agar seluruh timeline `10` detik digenerasi dalam satu alur yang konsisten. Jika generator video belum mendukung durasi `10` detik sekaligus, gunakan generator yang mendukung generasi `10` detik dalam satu kali proses (jangan memecah prompt per scene).

- **Durasi Generasi AI:** `10` seconds *(bilangan bulat tepat)*
- **Gambar Referensi Wajib:** `01-product-review/references/...` *(Otoritas #1)*, `<lembar storyboard tunggal / aset jangkar bila tersedia>`
- **Copy-Ready Master Prompt (English):**
```text
Duration: 10 seconds. Vertical 9:16 authentic everyday Indonesian home affiliate video following the chosen conversion-first creative route.

[PRODUCT IDENTITY LOCK]:
Strictly preserve the exact physical design, shape, proportions, colors, materials, textures, logo, and component count of the product from the attached original product reference photos across every shot.

[HAND & ENVIRONMENT LOCK]:
Maintain continuity across all shots where relevant: the exact same Indonesian adult hand (sawo matang skin, clean natural nails, consistent casual home sleeve, no face), ONE ordinary everyday Indonesian home setting (plain painted wall, standard ceramic tile or simple wooden table, soft natural window daylight — authentic phone-shot realism, NOT a luxury apartment or studio), placing the product and key visual proof cleanly inside legible 9:16 safe zones.

[SHOT TIMELINE (0s–10s)]
- Shot 1 (<adaptive integer span>, Hook): Immediate relatable hook matching target buyer ...
- Shot 2 (<adaptive integer span>, Core Mechanism & Proof): Simple, steady AI-friendly product demonstration showing start -> mechanism -> real result ...
- Shot 3 (<adaptive integer span>, Proof / Objection Answer): Clear visual proof answering buyer hesitation ...
- Final Shot (<adaptive integer span>, Closing / CTA Safe Space): Clean, steady product showcase in the same ordinary home room leaving the bottom 28% safe zone completely unobstructed for CTA overlay.

[CAMERA & TRANSITION STYLE]
Authentic handheld-steady phone-shot commercial style combining close-ups, steady POV demonstrations, and gentle push-in/tracking movements connected by clean cuts and natural action transitions. Attention-grabbing opening, uninterrupted proof action long enough to understand, and a CTA hold only as long as needed for legibility.

[AUDIO]
Light, clean background music matched to the everyday home mood, crisp realistic product SFX synced to each action and cut, no audio clipping. No on-camera speaking, no lip-sync, no generated speech; leave clean audio space for an off-screen Indonesian voice-over added in editing.

[NEGATIVE / AVOID]
No product morphing or color shift, no missing or invented parts, no logo distortion, no extra fingers, no intricate unnatural finger gymnastics, no human face, no luxury studio or glossy CGI look, no erratic camera spin, no burned-in text, no watermarks.
```

*(Sesuaikan jumlah baris `Shot 1` s.d. `Final Shot` pada `[SHOT TIMELINE (0s–10s)]` agar memetakan `1:1` terhadap `4–6` panel bilangan bulat di `rapid-brief-and-storyboard.md`. Jika VO tidak digunakan, hapus kalimat tentang off-screen voice-over di `[AUDIO]`.)*

---

## 7. Editing & Final Assembly

1. **Impor 1 Klip & Verifikasi Durasi:** Masukkan klip hasil generasi `10` detik ke editor (`CapCut` / NLE). Pastikan durasi timeline tepat **`10` detik** (`00:00–00:10`). Jika klip sedikit lebih panjang dari `10` detik, lakukan *trim* **hanya di bagian akhir** (tanpa pemotongan antar-panel).
2. **Pengaturan Ekspor:** Rasio **`9:16`**, resolusi **`1080 × 1920 px`**, *frame rate* konsisten (`30 fps` atau `60 fps`), tanpa jeda kosong atau frame hitam.
3. **Sinkronisasi Audio & SFX:** Tambahkan *BGM* ringan sesuai suasana rumahan, dan selaraskan *SFX* nyata tepat pada titik aksi dan pergantian shot di storyboard utama.
4. **Penempatan Voice Over (`## 9. Voice Over`):** Tempatkan rekaman/TTS VO tepat pada rentang waktu segmen yang tervalidasi di `_vo-timing.md` (mis. `00:00–00:04`, `00:04–00:08`, `00:08–00:10`) agar tidak menabrak transisi visual; atur VO sekitar **`-6 dBFS`** dan turunkan BGM ke sekitar **`-22 dBFS`**. *(Lewati jika VO tidak digunakan.)*
5. **Penempatan Text Overlay & CTA (Maks. `2` Pergantian):**
   - Teks singkat manfaat utama (`1` kali tampil): zona aman `20%–32%` atau `60%–70%` tinggi layar tanpa menutupi bukti penting.
   - CTA akhir (mengikuti timestamp storyboard, di atas zona `28%` bawah layar): gunakan CTA kontekstual yang jujur (`"Kalau masih pakai yang lama, intip di bawah."` / `"Biar nggak makan waktu, cek variannya di bawah ya."` — bebas `"keranjang kuning"` di VO) tanpa klaim kelangkaan/diskon palsu.

---

## 8. Quality Control Checklist

**Duration & Prompt**
- [ ] Total durasi storyboard utama tepat `10` detik (`00:00–00:10`, penjumlahan: `<... = 10>` detik) dengan `4–6` panel memakai bilangan bulat (`≥ 1` detik).
- [ ] File `rapid-video-prompts.md` hanya berisi `1` master prompt `10` detik yang ringkas/tajam tanpa prompt per scene/panel.

**Conversion-First, Realism & Pacing**
- [ ] Satu target pembeli primer, satu keberatan utama, dan satu proposisi utama telah ditentukan.
- [ ] Creative route dipilih berdasarkan kebutuhan pembeli dan bukti; setiap klaim utama memiliki bukti visual atau dihapus.
- [ ] Demo memperlihatkan **awal → mekanisme → hasil** lewat aksi sederhana ramah-AI tanpa terpotong sebelum dapat dipahami.
- [ ] Latar memakai rumah Indonesia biasa (kesan rekam HP natural, bukan studio mewah) dan komposisi menonjolkan bukti utama di area aman UI.
- [ ] CTA menyambung dengan manfaat yang dibuktikan, bebas urgensi palsu, dan pergantian teks overlay maksimal `2` kali.

**Visual & Continuity**
- [ ] Produk 100% konsisten dengan referensi asli, tanpa deformasi; continuity terjaga saat dibutuhkan dan storyboard disusun dalam `1` lembar tunggal.

**Audio & Output**
- [ ] Musik sesuai suasana rumahan, SFX nyata tersinkronisasi, tanpa *audio clipping*.
- [ ] Tidak ada tabel ringkasan babak & durasi terpisah; setiap panel hanya tampil satu kali; urutan output tepat `1–9` dengan `## 9. Voice Over` paling akhir.

**Voice Over**
- [ ] Hanya ada `1` versi VO terbaik (atau dinyatakan tidak digunakan dengan alasan singkat), memakai hook non-brosur, kontras realita/dampak harian (bukan daftar fitur), CTA kontekstual bebas `"keranjang kuning"`, kalimat pendek `3–7` kata ramah TTS, angka ditulis huruf, tanpa klaim tak terverifikasi, dan `_vo-timing.md` lolos `dialogue_timing.py` *(atau `N/A`)*.

### Conversion Review Gate

- **Buyer Clarity:** `<skor 1–5 dan alasan; minimal 4>`
- **Proof Strength:** `<skor 1–5 dan alasan; minimal 4>`
- **AI Producibility:** `<skor 1–5 dan alasan; minimal 4>`
- **Status:** `<LULUS / REVISI>`

*(Jangan menyatakan hasil conversion rate dari penilaian editorial ini.)*

---

## 9. Voice Over

**VOICE OVER — 10 DETIK**

```text
<Tulis satu naskah VO terbaik lengkap dari awal sampai akhir — hook pengakuan/koreksi bukan tanya brosur, kontras realita + dampak harian bukan daftar fitur, CTA kontekstual tanpa "keranjang kuning", kalimat pendek 3–7 kata ramah TTS, angka ditulis huruf>
```

- **Voice character:** <karakter suara yang direkomendasikan>
- **Gender:** <pilihan gender suara bila relevan>
- **Delivery:** <gaya penyampaian per bagian>
- **Tone:** <emosi dan intonasi>
- **Speaking rate:** ± 5 suku kata/detik (`<N>` suku kata dalam 10 detik; `dialogue_timing.py`: LOLOS)

*(Jika HCE menilai VO tidak diperlukan, ganti blok di atas dengan `**VOICE OVER — TIDAK DIGUNAKAN**` dan 1–2 kalimat alasan singkat.)*
