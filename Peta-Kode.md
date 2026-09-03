# Peta Kode

Berkas per berkas — di mana letak setiap komponen, dan apa perannya.

---

## Struktur repositori

```
openmrs-tfidf-ngram/
├── README.md              tutorial lengkap dari nol
├── CLAUDE.md              aturan proyek yang mengikat
│
├── backend/openmrs-module-tfidf-search/     modul Java (.omod)
├── frontend/esm-unified-search/             microfrontend RefApp 3
├── riset/                                   eksperimen Python
├── docs/                                    dokumentasi
├── scripts/                                 otomasi pemasangan (PowerShell)
├── article/                                 naskah penelitian (LaTeX + PDF)
└── tugas/                                   14 berkas tugas berurutan
```

---

## Modul backend — algoritma inti

`backend/openmrs-module-tfidf-search/api/src/main/java/org/openmrs/module/unifiedsearch/`

| Berkas | Peran | Baca kalau… |
|---|---|---|
| `TextNormalizer.java` | huruf kecil, non-alfanumerik → spasi | mengubah aturan normalisasi |
| `Tokenizer.java` | token kata + kepingan karakter n=4 | mengubah cara memotong teks |
| `SurfaceFormExtractor.java` | dokumen → daftar surface form | menambah sumber teks yang diindeks |
| `TfIdfIndex.java` | indeks terbalik, pembobotan `ltc`, cosine | menyentuh rumus pembobotan |
| `GlobalIndex.java` | indeks global — **hanya** untuk bobot entitas | mengubah cara bobot dihitung |
| `FusionSearch.java` | fusi tingkat 1: `α·kata + (1−α)·kepingan` | mengubah penggabungan dua jalur |
| `WeightedRrf.java` | fusi tingkat 2 antar-entitas | **contoh pola pengurutan deterministik** |
| `OpenMrsHeuristic.java` | baseline B0 (pencocokan awalan) | **jangan ubah** tanpa alasan kuat |
| `BigramJaccardSuggester.java` | jalur saran ketik — terpisah dari peringkat | menggarap fitur "Maksud Anda" |
| `RankingEngine.java` | pemilih mode `b0`/`b1`/`e1`/`e3` | **menambah mode baru** |
| `IndexBuilder.java` | membangun 17 indeks saat modul mulai | mengubah `NGRAM`, `K_RRF`, `EPS` |
| `UnifiedSearchService.java` | layanan + **penyaringan hak akses pasien** | menambah entitas berisi data pasien |
| `EvalService.java` | evaluasi + validasi mode | menambah mode ke daftar yang diizinkan |
| `EvalMetrics.java` | P@1, P@5, R@10, MRR, MAP, nDCG@10 | mengubah definisi metrik |
| `AlphaConfig.java` | baca global property `unifiedsearch.alpha` | — |
| `UnifiedSearchConstants.java` | `MODULE_ID` saja | — |

### Sumber data

`.../unifiedsearch/source/`

| Berkas | Tabel OpenMRS |
|---|---|
| `DocumentRepository.java` | **daftar `ENTITAS` — sumber kebenaran cakupan** |
| `SqlDocumentSource.java` | kelas induk semua sumber |
| `ConceptSource.java` | `concept` |
| `DrugSource.java` | `drug` |
| `PatientSource.java` | `patient` |
| `FormSource.java` | `form` |
| `LocationSource.java` | `location` |
| `ProviderSource.java` | `provider` |
| `HasilLabSource.java` | `obs` (hasil laboratorium) |
| `ConditionSource.java` | `conditions` |
| `VirtualDocumentList.java` | wadah hasil proyeksi |

> `DocumentRepository.ENTITAS` adalah **patokan cakupan seluruh proyek**.
> Pipeline Python (`eksperimen2.py`) mengikutinya, bukan sebaliknya.

### Sumber daya & lapisan web

| Berkas | Isi |
|---|---|
| `api/src/main/resources/gold-dev-100.json` | standar emas 100 kueri dev + `sha256_sumber` |
| `omod/.../web/UnifiedSearchRestController.java` | 3 endpoint REST |
| `omod/.../web/UnifiedSearchPageController.java` | halaman JSP antarmuka lama |

### Uji unit — 47 berkas

`api/src/test/java/.../unifiedsearch/`

| Uji | Menjaga apa |
|---|---|
| `TfIdfIndexTest` | pembobotan `ltc` dan cosine |
| `TokenizerCharGramsTest` | pembentukan kepingan, termasuk teks pendek |
| `CharGramsSilangPythonTest` | **kesetaraan numerik dengan pipeline Python** |
| `FusionSearchTest` | urutan operasi fusi (maksimum dulu, baru gabung) |
| `WeightedRrfTest` | rumus bobot entitas dan lantai `EPS` |
| `WeightedRrfSeparateProcessDeterminismTest` | **determinisme lintas-proses** |
| `OpenMrsHeuristicTest` | baseline B0 tidak berubah diam-diam |
| `BigramJaccardSuggesterTest` | jalur saran ketik |
| `TextNormalizerTest`, `SurfaceFormExtractorTest`, `AlphaConfigTest`, … | dasar |

---

## Antarmuka frontend

`frontend/esm-unified-search/src/`

| Berkas | Peran |
|---|---|
| `root.component.tsx` | halaman **Pencarian Terpadu** |
| `comparison.component.tsx` | halaman **Perbandingan Pencarian** (3 kolom) |
| `ablation.component.tsx` | halaman **Pengujian Ablasi** |
| `eval-panel.component.tsx` | panel evaluasi |
| `nav-search-form.component.tsx` | kotak saran di bilah atas |
| `search-results.component.tsx` | daftar hasil + lencana entitas |
| `highlight.tsx` | penebalan bagian yang cocok |
| `use-unified-search.ts` | hook pemanggilan endpoint pencarian |
| `use-saran.ts` | hook pemanggilan endpoint saran |
| `routes.json` | pendaftaran halaman + extension slot |

Rute terdaftar: `unified-search`, `perbandingan-pencarian`, `pengujian-ablasi`.

---

## Eksperimen Python

`riset/`

| Berkas | Menghasilkan |
|---|---|
| `eksperimen2.py` | **pipeline utama** — sistem B0–E4, himpunan uji → `hasil6/` |
| `eval_dev8.py` | evaluasi **dev-only** (aman diulang) → `hasil6/dev8.json` |
| `eksperimen3_baseline_asli.py` | baseline B0′ dari endpoint OpenMRS → `hasil4/` |
| `eksperimen_k2.py` | jalur saran ketik → `hasil5/` |
| `sapuan_dev.py` | sapuan `NGRAM`/`K_RRF`/`EPS` → `hasil6/` |
| `sapuan_alpha_dev.py` | sapuan `ALPHA` → `hasil6/` |
| `ekspor_gold_dev.py` | tulis `gold-dev-100.json` untuk Java |
| `cek_determinisme_k2.py` | bukti hasil identik di 3 proses |
| `cek_cross_k2.py` | cross-check saran Python vs endpoint Java **(siap, belum dijalankan)** |
| `data/*.jsonl` | korpus hasil ekspor (8 berkas) |
| `ekspor_*.sql` | kueri SQL pembangkit korpus |

### Berkas hasil

| Folder | Isi |
|---|---|
| `hasil4/` | B0′ — 34 kueri konsep dev |
| `hasil5/` | jalur saran ketik — 214 kueri |
| `hasil6/` | **K1 resmi** — 260 kueri uji + 100 dev + sapuan |

Masing-masing berisi `hasil.json`, `per_query.json`, `ringkasan.csv`, dan
sebagian `laporan.md`.

---

## Dokumentasi

`docs/`

| Berkas | Isi |
|---|---|
| `algoritma.md` | spesifikasi K1–K6 + B0 + K2, cukup rinci untuk diimplementasikan ulang |
| `kontrak-data.md` | bentuk dokumen virtual — **wajib diikuti persis** |
| `keputusan.md` | seluruh keputusan & temuan, kronologis — **rujukan utama** |
| `lingkungan.md` | versi terverifikasi, alamat, kredensial, jebakan |
| `reproduksi.md` | 9 langkah mengulang hasil |
| `panduan-pengguna.md` | panduan pengguna akhir |
| `ringkasan-hasil.md` | ringkasan satu halaman + keterbatasan |
| `proposal.html` | proposal + mockup interaktif |

> `keputusan.md` panjang tapi berharga. Ia memuat setiap kekeliruan yang pernah
> dibuat beserta cara memperbaikinya — termasuk yang memakan waktu berhari-hari.

---

## Skrip otomasi

`scripts/`

| Berkas | Melakukan |
|---|---|
| `pasang-modul.ps1` | build `.omod` → salin → **chown** → **cek lib-cache** → restart → tunggu sehat |
| `pasang-esm.ps1` | build ESM → sisipkan ke `importmap.json` |
| `verify-openmrs.ps1` | pemeriksaan kesehatan menyeluruh + uji determinisme |

Parameter: `pasang-modul.ps1 -SkipBuild -TimeoutSeconds N`,
`pasang-esm.ps1 -SkipInstall -SkipBuild`.

---

## Naskah penelitian

`article/`

| Berkas | Isi |
|---|---|
| `main.tex` | naskah utama, bibliografi manual di dalamnya |
| `lampiran.tex` | Lampiran A–F, di-`\input` dari `main.tex` |
| `referensi.bib` | 39 rujukan versi BibTeX (pelengkap) |
| `gambar/buat_gambar.py` | **membangun 5 gambar langsung dari berkas hasil** |
| `ieeecolor.cls`, `generic.sty`, `logo.eps` | kelas IEEE Transactions |
| `main.pdf` | hasil kompilasi, 18 halaman |

Build: `pdflatex main.tex` dua kali. Tidak perlu BibTeX.

> Tidak ada angka yang diketik ulang di dalam gambar — kalau eksperimen
> dijalankan ulang dan angkanya berubah, gambarnya ikut berubah.
