# Rapid Affiliate Review (10 Detik) — <Nama Produk>

- **Slug Kampanye:** `<slug-produk>`
- **Mode:** `Rapid Affiliate Review v1.3` (`/fast` — Fokus Jelas)
- **Total Durasi Final:** `10` detik (`00:00–00:10`, wajib tepat `10` detik dengan **bilangan bulat**)
- **Jumlah Panel:** `<N>` panel *(`4–6` panel, ideal `5` panel)*
- **Rasio & Resolusi Target:** `9:16` (`1080 × 1920`)
- **Referensi Sumber (Otoritas #1):** `01-product-review/references/...`

---

## 1. Analisis Produk & Selling Point

> *1 kalimat ringkas per sel disertai status fakta (`[TERVERIFIKASI]` / `[ASUMSI]` / `[PERLU DICEK]`).*

| Aspek Analisis | Hasil Analisis & Status Fakta |
|---|---|
| **1. Kategori Produk** | ... |
| **2. Fungsi Utama** | ... |
| **3. Keunggulan Produk** | ... |
| **4. Target Konsumen** | ... *(tandai `[ASUMSI]` jika hipotesis kategori)* |
| **5. Masalah yang Diselesaikan** | ... |
| **6. Cara Penggunaan** | ... |
| **7. Detail Visual Menarik** | ... |
| **8. Potensi Demonstrasi** | ... |
| **9. Selling Point Terkuat** | ... |

---

## 2. Konsep Video

- **Selling Point Utama:** `<1 keunggulan utama yang paling jelas dibuktikan dalam 10 detik>`
- **Alur 4 Babak (`10` Detik):** `Hook (1 dtk) → Demo (≥ 2 dtk utuh: ...) → Hasil/Manfaat (...) → Hero + CTA (≥ 2 dtk ditahan: ...)`
- **Product Identity Lock:** `<Bentuk, proporsi, warna, material, tekstur, logo, jumlah komponen dari Otoritas #1>`
- **Continuity Anchors (Rumah Indonesia Biasa):** `<Tangan/lengan baju rumahan yang sama, satu ruangan rumah Indonesia biasa (dinding cat polos, meja kayu/keramik standar), cahaya jendela siang/lampu rumah biasa, produk selalu di zona tengah layar>`
- **Arahan BGM & SFX:** `<Musik latar ringan + SFX nyata sinkron gerakan; tanpa naskah VO di bagian ini>`
- **Rencana Overlay & CTA (Maks. `2` Pergantian):** `<Teks 1 manfaat utama di zona aman + Teks 2 CTA jujur sesuai platform>`

---

## 3. Storyboard Utama

> *Tampilkan setiap panel **1 kali saja** (`4–6` panel) dengan detik bilangan bulat (`≥ 1` dtk), aksi sederhana ramah-AI, `Demo ≥ 2` dtk, `Hero + CTA ≥ 2` dtk, total tepat `10` dtk.*

**PANEL 01 · `00:00–00:01` · 1 dtk · Hook**
- **Visual:** `<Langsung aksi/masalah di rumah Indonesia biasa, produk di zona tengah layar>`
- **Kamera:** `<Sudut kamera>` • `<Gerakan kamera sederhana>` • **Cahaya:** `<Cahaya jendela/lampu rumah biasa>`
- **Aksi:** `<Gerakan tangan/produk sederhana ramah-AI>` • **Transisi:** `<Transisi ke panel berikutnya>`
- **Tujuan:** `<Tujuan pemasaran panel ini>` • **SFX:** `<Musik/SFX nyata tersinkronisasi>`

*(Ulangi blok ringkas di atas untuk `PANEL 02` s.d. `PANEL <N>` hingga total tepat `10` detik — tanpa tabel ringkasan babak & durasi terpisah dan tanpa pengulangan detail.)*

---

## 4. Prompt Gambar Storyboard

> Tata letak **1 lembar tunggal**: grid **`2×3`** *(untuk `5–6` panel)* atau **`2×2` / `1×4`** *(untuk `4` panel)*.

```text
Create a clean single-sheet <N>-panel vertical UGC-style storyboard (<grid: 2x3 for 5-6 panels, 2x2 or 1x4 for 4 panels>, each panel in 9:16 portrait proportion) for <product>.
[PRODUCT IDENTITY LOCK]: Strictly match exact shape, proportions, colors, materials, textures, logos, and component count from the attached original product reference photo. Zero marketplace UI or watermarks.
[CONTINUITY ANCHORS]: Keep the exact same Indonesian adult hand/casual home sleeve, ONE ordinary everyday Indonesian home room (plain painted wall, standard ceramic tile or simple wooden table, NOT a luxury apartment or white studio), soft natural window daylight, and keep the product centered in the middle zone across every panel.
PANEL 01 (00:00–00:01): ...
...
Style: Realistic authentic Indonesian everyday home phone-shot storyboard frames, sharp focus, natural indoor daylight, tiny clean panel numbers (1..<N>) in top-left corners only, minimal directional arrows, no speech bubbles, no text clutter, no luxury studio look.
```
