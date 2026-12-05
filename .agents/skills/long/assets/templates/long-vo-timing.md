# Internal VO Timing (20s) — <Nama Produk>

> **Internal — tidak ditampilkan ke pengguna.** File ini dipakai untuk validasi otomatis oleh `.agents/skills/shared/scripts/dialogue_timing.py --max-duration 20`.

## Tabel Timing Dialog

| Adegan | Timestamp | Durasi (dtk) | Dialog (VO) | Suku kata | Estimasi (dtk) | Status |
|---|---|---|---|---|---|---|
| 1 | 00:00–00:04 | 4 | "<Hook masalah & produk masuk — angka ditulis huruf>" | 0 | 0.00 | CEK |
| 2 | 00:04–00:10 | 6 | "<Penjelasan demo utama>" | 0 | 0.00 | CEK |
| 3 | 00:10–00:14 | 4 | "<Bukti hasil nyata>" | 0 | 0.00 | CEK |
| 4 | 00:14–00:17 | 3 | "<Jawab keraguan pembeli / detail bahan>" | 0 | 0.00 | CEK |
| 5 | 00:17–00:20 | 3 | "Cek detail produknya di bawah ya!" | 10 | 2.00 | OK |

> **Aturan Validasi:** Timestamp harus berurutan bilangan bulat dari `00:00` hingga `00:20` tanpa celah/tumpang-tindih. Target laju **`5,0` suku kata/detik** (rentang nyaman `4,5–5,5`, batas keras `6,0`), kepadatan tiap baris **`60%–105%`**, dan gunakan `"[jeda]"` untuk segmen hening tanpa VO. Gabungan dialog baris non-`[jeda]` dipisahkan spasi wajib identik dengan blok `**VOICE OVER — 20 DETIK**`.
