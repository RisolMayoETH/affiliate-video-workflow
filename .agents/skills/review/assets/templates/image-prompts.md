# Image Generation Prompts — <Nama Produk>

> **Aturan Otoritas:** Seluruh prompt di bawah harus melampirkan foto referensi produk asli dari `01-product-review/references/` sebagai sumber kebenaran nomor satu. Simpan hasil generate ke subdirektori target di `02-generated-assets/` (format `.png` atau `.jpg` keduanya diterima).

## Ringkasan Aset yang Dibutuhkan

| ID | Jenis Foto | Kategori Otoritas | Target Simpan | Referensi Wajib Dilampirkan | Rasio |
|---|---|---|---|---|---|
| `IMG-01` | Hero Product Shot | `generated-lifestyle` | `02-generated-assets/hero/hero-01.png` | Foto referensi asli | `9:16` |
| `IMG-02` | Macro Detail Shot | `generated-lifestyle` | `02-generated-assets/detail/detail-01.png` | Foto referensi asli | `9:16` |
| `IMG-03` | Hands-On Demonstration | `product-demonstration` | `02-generated-assets/demonstration/demo-01.png` | Foto referensi asli | `9:16` |
| `IMG-04` | Lifestyle / Environment | `generated-lifestyle` | `02-generated-assets/lifestyle/lifestyle-01.png` | Foto referensi asli | `9:16` |

---

## IMG-01 — Product Hero Shot
- **Kategori:** `generated-lifestyle`
- **Target Simpan:** `02-generated-assets/hero/hero-01.png`
- **Referensi Wajib:** `01-product-review/references/...`
- **Rasio:** `9:16`

**Copy-Ready Prompt (English):**
```text
[PRODUCT IDENTITY LOCK: exact shape, colors, textures, materials, proportions, and details matching the attached original product reference photo.]
Commercial 9:16 vertical hero photography of <product> in an ordinary everyday Indonesian home setting (plain painted wall, standard ceramic tile or simple wooden table, authentic natural phone-shot realism, not a luxury studio or glossy CGI). Clean composition centered in the 20%-68% vertical safe zone. Soft natural window daylight, crisp realistic textures, shallow depth of field, no text overlay, no watermark.
Negative / Avoid: altered product shape, wrong color, deformed mechanism, extra parts, floating text, watermark, logo distortion, plastic CGI look, human face.
```

---

## IMG-02 — Product Macro Detail Shot
- **Kategori:** `generated-lifestyle`
- **Target Simpan:** `02-generated-assets/detail/detail-01.png`
- **Referensi Wajib:** `01-product-review/references/...`
- **Rasio:** `9:16`

**Copy-Ready Prompt (English):**
```text
[PRODUCT IDENTITY LOCK: exact close-up fidelity matching the attached original product reference photo.]
Vertical 9:16 macro commercial photograph focusing on <key mechanical/material detail>. Natural sidelight revealing realistic texture, crisp focus on product craft, softly blurred background.
Negative / Avoid: blurry texture, melted details, altered hardware, text artifacts, watermark.
```

---

## IMG-03 — Hands-On Demonstration Shot
- **Kategori:** `product-demonstration`
- **Target Simpan:** `02-generated-assets/demonstration/demo-01.png`
- **Referensi Wajib:** `01-product-review/references/...`
- **Rasio:** `9:16`

**Copy-Ready Prompt (English):**
```text
[PRODUCT IDENTITY LOCK: exact match to original product reference.]
[HAND/CHARACTER LOCK: natural Indonesian adult hand, clean nails, consistent light neutral cotton sleeve, no visible face.]
First-person POV 9:16 vertical shot showing hand naturally performing <specific physical interaction with product> inside <environment>. Realistic grip physics, accurate scale, soft daylight, no text.
Negative / Avoid: extra fingers, deformed hand, floating grip, face visible, wrong product scale, text overlay, watermark.
```

---

## IMG-04 — Lifestyle & Environment Reference
- **Kategori:** `generated-lifestyle`
- **Target Simpan:** `02-generated-assets/lifestyle/lifestyle-01.png` *(atau `environment/env-01.png`)*
- **Referensi Wajib:** `01-product-review/references/...`
- **Rasio:** `9:16`

**Copy-Ready Prompt (English):**
```text
[PRODUCT IDENTITY LOCK: exact match to original product reference.]
Vertical 9:16 realistic everyday Indonesian home shot showing <product> ready for use in context (ordinary wooden table or standard tiled corner, plain painted wall, authentic phone-shot feel, not a luxury studio). Warm natural daylight, uncluttered background, realistic household textures, 9:16 vertical safe framing.
Negative / Avoid: cluttered background, surreal lighting, altered product geometry, text, watermark, human face.
```
