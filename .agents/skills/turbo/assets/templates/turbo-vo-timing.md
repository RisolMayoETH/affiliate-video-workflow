# Internal VO Timing (15s) — <Nama Produk>

> **Internal — tidak ditampilkan ke pengguna.** File ini dipakai untuk validasi otomatis oleh `.agents/skills/shared/scripts/dialogue_timing.py --max-duration 15`.

## Tabel Timing Dialog

| Adegan | Timestamp | Durasi (dtk) | Dialog (VO) | Suku kata | Estimasi (dtk) | Status |
|---|---|---|---|---|---|---|
| 1 | 00:00–00:05 | 5 | "<Hook masalah & produk masuk — angka ditulis huruf>" | 0 | 0.00 | CEK |
| 2 | 00:05–00:11 | 6 | "<Demo utama & bukti hasil/detail>" | 0 | 0.00 | CEK |
| 3 | 00:11–00:15 | 4 | "<Penutup & ajakan cek produk di bawah — dilarang menyebut keranjang kuning>" | 0 | 0.00 | CEK |

> **Aturan Validasi:** Timestamp harus berurutan bilangan bulat dari `00:00` hingga `00:15` tanpa celah/tumpang-tindih. Target laju **`5,0` suku kata/detik** (rentang nyaman `4,5–5,5`, batas keras `6,0`), kepadatan tiap baris **`60%–105%`**, dan gunakan `"[jeda]"` untuk segmen hening tanpa VO. Gabungan dialog baris non-`[jeda]` dipisahkan spasi wajib identik dengan blok `**VOICE OVER — 15 DETIK**`.
