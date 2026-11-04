# Statistika Matematis: terjemahan Bahasa Indonesia bab statistika matematis dari *Random* karya Kyle Siegrist

Terjemahan Bahasa Indonesia (`id-ID`) yang lengkap dari bab statistika matematis (bab 5–8) buku teks terbuka
*Random: Probability, Mathematical Statistics, and Stochastic Processes* karya Kyle Siegrist: 29 halaman, dari
`random/sample/index.html` sampai `random/hypothesis/ChiSquare.html`, sebagai pembaca web, pembaca HTML luring, dan
PDF.

## Cara pembuatan

Terjemahan dan penyuntingan edisi dikerjakan oleh AI: OpenAI Codex gpt-5.6-sol, Ultra. Formula, bukti, latihan,
rincian dan jawaban, struktur, ID sumber, tautan, aset, dan atribusi dipertahankan; koreksi sumber dicatat. Pemeriksaan:
29 dari 29 rute lulus QA peramban pada tampilan desktop (1280×900) dan seluler (390×844) tanpa gambar hilang, galat
MathJax, atau luapan halaman; seluruh 255 halaman PDF dirasterkan dan diperiksa.

## Status

Lengkap: 29 dari 29 halaman inti, dengan 760 unit instruksional dan 451 rincian atau jawaban. Masih mungkin ada
kesalahan.

## Isi dan cara memulai

- [Pembaca web](https://kokunoyumeto.github.io/mathematical-statistics-id/).
- [Rilis edisi lengkap](https://github.com/KokunoYumeto/mathematical-statistics-id/releases/tag/v2026.08.24.29):
  [PDF (255 halaman A4)](https://github.com/KokunoYumeto/mathematical-statistics-id/releases/download/v2026.08.24.29/statistika-matematis-id-reader.pdf).
- Repositori: pembaca HTML luring di `build/html-id/`, backend netral-lokal (6.567 entitas, 9.035 relasi) di
  `backend/`, sumber di `source/`, skrip di `scripts/`.

HTML adalah bentuk yang paling aksesibel; PDF gabungan mempertahankan teks, outline, tautan, dan rincian yang
diperluas, tetapi tidak bertag. Pembaca dan backend dapat diputar ulang dari akar repositori:

```text
python scripts/freeze_random_core.py --check-only
python scripts/freeze_component_assets.py --check-only
python scripts/generate_random_backend.py --check-only
python scripts/build_first_unit.py --check-only
python scripts/qa_first_unit.py --check-only
python scripts/build_pdf_reader.py --check-only
python scripts/qa_pdf_reader.py --manual-contact-sheets-reviewed --check-only
```

Build PDF memerlukan paket Python pada `requirements.txt`, Node.js, Playwright, dan Chrome/Chromium; jalur nonstandar
dapat diberikan melalui `O006_NODE`, `O006_PLAYWRIGHT_DIR`, dan `O006_CHROME`.

## Sumber dan atribusi

- Kyle Siegrist, *Random: Probability, Mathematical Statistics, and Stochastic Processes*,
  <https://www.randomservices.org/random/>.
- Edisi ini tidak didukung atau disahkan oleh Kyle Siegrist atau Random Services.

## Hak

Laman resmi *Random* menyebut lisensi Creative Commons Attribution 2.0, sedangkan laman `Credits.html` menautkan CC BY
1.0; materi sumber tetap tunduk pada pemberitahuan upstream yang berlaku. Kecuali dinyatakan lain untuk suatu komponen,
terjemahan dan materi edisi tersedia menurut CC BY 2.0; MathJax 3.1.2 menurut Apache License 2.0. Lihat
[LICENSE.md](LICENSE.md).
