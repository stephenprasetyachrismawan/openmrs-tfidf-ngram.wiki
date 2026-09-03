# Eksperimen & Hasil

Angka resmi, cara mengulangnya, dan keterbatasan yang jujur.

Seluruh angka berasal dari korpus **8 entitas** — sama persis dengan cakupan
modul yang dipasang.

---

## Korpus

| Entitas | Dokumen | Catatan |
|---|---:|---|
| konsep | 4.249 | |
| hasil laboratorium | 2.018 | **hanya 203 judul unik** |
| kondisi | 1.279 | 386 judul unik |
| obat | 322 | |
| pasien | 100 | |
| lokasi | 61 | |
| formulir | 10 | |
| penyedia layanan | 6 | |
| **total** | **8.045** | 35.914 surface form · 17 indeks |

Sumber: demo data resmi OpenMRS Reference Application. Bukan data pasien nyata.

---

## Sistem yang dibandingkan

| Kode | Deskripsi |
|---|---|
| `B0` | pencocokan awalan bergaya antarmuka lawas |
| `B0′` | **endpoint pencarian konsep OpenMRS asli** (fuzzy Lucene) |
| `B1` | TF-IDF token kata |
| `B2` | BM25 token kata |
| `E1` | TF-IDF hibrida kata + kepingan |
| `E2` | E1 + RRF baku (tanpa bobot) |
| **`E3`** | **E1 + Weighted RRF — sistem usulan** |
| `E4` | E3 + perluasan kueri otomatis (PRF) |

---

## Hasil utama — himpunan uji 260 kueri, sekali jalan

| Sistem | nDCG@10 | P@1 | R@10 | MRR | % 0-hasil |
|---|---|---|---|---|---|
| B0 | 0,631 | 0,662 | 0,594 | 0,725 | **15,4%** |
| B1 | 0,568 | 0,492 | 0,600 | 0,612 | 8,8% |
| B2 | 0,501 | 0,404 | 0,542 | 0,528 | 8,8% |
| E2 | 0,385 | 0,108 | 0,638 | 0,376 | 0,0% |
| E4 | 0,467 | 0,315 | 0,687 | 0,483 | 0,0% |
| **E1** | **0,681** | 0,623 | 0,712 | 0,737 | **0,0%** |
| **E3** | 0,670 | **0,681** | **0,743** | **0,780** | **0,0%** |

---

## Ablasi — apa yang sebenarnya bekerja

| Perbandingan | ΔnDCG | CI 95% | p | Bacaan |
|---|---|---|---|---|
| **E1 vs B1** (+ kepingan) | **+0,114** | [+0,073; +0,153] | **<0,001** | satu-satunya perolehan besar |
| E1 vs B0 | +0,050 | [+0,000; +0,097] | 0,045 | signifikan nominal |
| **E3 vs B0** (sistem penuh) | **+0,039** | [−0,004; +0,082] | **0,079** | **TIDAK signifikan** |
| E3 vs E1 (+ Weighted RRF) | −0,011 | [−0,037; +0,014] | 0,406 | tidak menyumbang nDCG |
| B1 vs B0 (TF-IDF kata saja) | −0,064 | [−0,117; −0,011] | 0,021 | **lebih buruk** dari B0 |
| B2 vs B0 (BM25) | −0,130 | [−0,188; −0,075] | <0,001 | merugikan |
| E2 vs B0 (RRF tanpa bobot) | −0,246 | [−0,288; −0,205] | <0,001 | merugikan |
| E4 vs B0 (perluasan kueri) | −0,164 | [−0,218; −0,112] | <0,001 | merugikan, dibuang |

*Paired bootstrap, 5.000 resampel, seed=7, tanpa koreksi perbandingan berganda.*

### Bacaan yang jujur

Mengganti pencocokan awalan dengan TF-IDF token kata saja **memburukkan** hasil.
Penambahan kepingan karakter menyumbang +0,114 — perolehan besar dan meyakinkan
— tetapi karena titik awalnya sendiri di bawah B0, sistem hibrida hanya berhasil
**menyusul dan sedikit melampaui** baseline, dengan selisih yang tidak mencapai
signifikansi.

Weighted RRF tidak menyumbang nDCG. Pada dev, polanya terukur lebih rinci:
**MRR naik bermakna** (+0,059; p=0,0016) sementara **MAP turun bermakna**
(−0,059; p=0,0082). Ia mengangkat hasil relevan pertama tapi memperburuk sisa
daftar; kedua efek saling meniadakan pada nDCG@10.

---

## Per jenis degradasi kueri

| Sistem | persis | hilang kata | urut balik | trunkasi | typo |
|---|---|---|---|---|---|
| B0 | **0,762** | **0,657** | **0,760** | **0,818** | 0,086 |
| B1 | 0,690 | 0,626 | 0,693 | 0,266 | 0,544 |
| E1 | 0,690 | 0,636 | 0,707 | 0,671 | **0,713** |
| E3 | 0,711 | 0,600 | 0,687 | 0,695 | 0,668 |

**Inilah struktur yang menjelaskan angka agregat.** B0 unggul di **empat dari
lima** jenis degradasi, dan runtuh total hanya pada satu: kesalahan ketik di
tengah kata (0,086 — praktis nol, karena penyaringan awalan membuang seluruh
kandidat begitu satu huruf salah).

Keunggulan sistem usulan terkonsentrasi pada satu jenis kesalahan itu. Pada empat
jenis lain ia membayar harga. Rata-ratanya menghasilkan selisih kecil yang tidak
signifikan.

---

## Per entitas — temuan utama

| Sistem | form | obat | konsep | lokasi | prov. | kondisi | hasil lab | pasien |
|---|---|---|---|---|---|---|---|---|
| B0 | 0,667 | 0,568 | 0,600 | 0,727 | **1,000** | **0,685** | **0,579** | **0,710** |
| B1 | 0,772 | 0,614 | 0,602 | 0,603 | **1,000** | 0,581 | 0,587 | 0,391 |
| E1 | **1,000** | **0,800** | 0,723 | 0,718 | **1,000** | **0,741** | 0,650 | 0,399 |
| E3 | **1,000** | **0,800** | **0,771** | **0,785** | **1,000** | 0,632 | 0,399 | 0,468 |
| **E3 − B0** | **+0,333** | **+0,232** | **+0,171** | **+0,058** | 0,000 | −0,053 | **−0,180** | **−0,242** |

Manfaat sistem usulan **tidak merata dan berbalik tanda**:

- **Entitas berciri kamus** (formulir, obat, konsep, lokasi) — E3 unggul jelas.
  Setiap dokumen punya judul unik dan bermakna, sering disertai sinonim dan kode.
- **Entitas instans per-pasien** (kondisi, hasil laboratorium, pasien) — E3
  **kalah**. Judul berulang lintas ratusan baris, sehingga kueri tidak lagi punya
  satu jawaban benar melainkan puluhan yang sama sahihnya.

### Kenapa RRF memperburuk hasil laboratorium secara khusus

E1 mencapai 0,650 sedangkan E3 hanya 0,399. Mekanismenya:

```
2.018 dokumen, 203 judul unik → puluhan dokumen berskor cosine IDENTIK

E1 (skor mentah)  : seluruhnya bertahan pada tingkat skor yang sama
E3 (Weighted RRF) : diberi peringkat berurutan r = 1, 2, …, 37
                    lalu 1/(k+r) menurun tajam
                    → sebagian besar terdorong keluar dari 10 besar
```

---

## Terhadap OpenMRS yang sesungguhnya

34 kueri konsep pengembangan. Endpoint `GET /ws/rest/v1/concept?searchType=fuzzy`
dipanggil langsung.

| Sistem | P@1 | nDCG@10 | % 0-hasil |
|---|---|---|---|
| B0 (tiruan awalan) | 0,588 | 0,499 | 29,4 |
| B1 (TF-IDF kata) | 0,559 | 0,527 | 20,6 |
| **B0′ (OpenMRS asli)** | **0,912** | 0,733 | 8,8 |
| E1 (+ kepingan) | 0,824 | 0,739 | **2,9** |
| **E3 (usulan)** | 0,794 | **0,788** | **2,9** |

| Uji | Δ | CI 95% | p |
|---|---|---|---|
| **E3 vs B0′** | **+0,055** | [−0,043; +0,153] | **0,269** — tidak signifikan |
| E3 vs B0 | +0,290 | [+0,164; +0,417] | <0,001 |
| B0′ vs B0 | +0,235 | [+0,119; +0,359] | 0,0006 |

### Pelajaran metodologis

**Baseline buatan sendiri meremehkan sistem yang hendak dibandingkan.** B0
dibangun sebagai tiruan "pencarian bawaan OpenMRS", tetapi endpoint yang
sesungguhnya mengalahkannya +0,235. Satu asumsi yang tidak diuji — bahwa
pencarian OpenMRS bekerja dengan pencocokan awalan, padahal pencarian konsepnya
memakai fuzzy Lucene — melipatkan besaran klaim beberapa kali.

Yang bertahan: keunggulan **cakupan**. B0′ meninggalkan 8,8% kueri tanpa hasil,
sistem usulan 2,9%.

---

## Sapuan parameter (dev 100 kueri)

| Parameter | Titik yang disapu | Dipilih | Catatan |
|---|---|---|---|
| `ALPHA` | 0,00 … 1,00 | **0,20** | **argmax tepat di 0,20** |
| `NGRAM` | 2, 3, 4, 5, 6 | **4** | n=3 unggul +0,0071 tapi p=0,2806 |
| `K_RRF` | 5, 10, 20, 60 | **20** | rentang 0,7340–0,7396 (derau) |
| `EPS` | 0; 0,05; 0,15; 0,30 | **0,05** | rentang 0,7366–0,7387 (derau) |

Kedua ujung sapuan ALPHA informatif: `α = 1` (hanya jalur kata) memberi 0,570,
`α = 0` (hanya jalur kepingan) memberi 0,728. **Jalur kepingan sendirian
mengungguli jalur kata sendirian dengan selisih besar.**

---

## Jalur saran ketik (K2)

214 kueri. Metrik **interaksi**, bukan nDCG — jalur ini tidak menyentuh peringkat.

| Jenis | n | hit@1 | hit@3 | hit@6 | MRR@6 |
|---|---|---|---|---|---|
| persis | 52 | 0,962 | 1,000 | 1,000 | 0,981 |
| typo | 66 | 0,864 | 0,985 | 0,985 | 0,924 |
| trunkasi | 46 | 0,609 | 0,870 | 0,913 | 0,734 |
| trunkasi_pendek | 26 | 0,308 | 0,462 | 0,692 | 0,426 |
| typo_pendek | 24 | 0,125 | 0,208 | 0,375 | 0,192 |
| **keseluruhan** | **214** | **0,682** | **0,813** | **0,869** | **0,754** |

Kuat pada salah ketik kata utuh, **lemah pada kueri sangat pendek**. Penyebabnya
struktural: Jaccard menghukum kecocokan parsial lewat penyebut gabungan, sehingga
prefiks 4–6 huruf dari frasa panjang punya himpunan gabungan besar dan kalah dari
kata pendek acak yang kebetulan berbagi 2–3 bigram.

Penyelamatan kueri buntu: 15,8%. Kueri 0-hasil **3,7% → 0,0%** setelah satu klik.

---

## Cara mengulang seluruh eksperimen

```bash
cd riset

python eval_dev8.py                  # seluruh sistem, 100 dev   → hasil6/  ← AMAN DIULANG
python eksperimen2.py                # sistem B0–E4, 260 uji     → hasil6/  ← SEKALI JALAN
python eksperimen3_baseline_asli.py  # baseline B0′ (butuh stack)→ hasil4/
python eksperimen_k2.py              # jalur saran ketik         → hasil5/
python sapuan_dev.py                 # sapuan NGRAM/K_RRF/EPS    → hasil6/
python sapuan_alpha_dev.py           # sapuan ALPHA              → hasil6/

cd ../article
python gambar/buat_gambar.py         # bangun ulang gambar naskah
pdflatex main.tex && pdflatex main.tex
```

> **Peringatan `eksperimen3_baseline_asli.py`:** jangan menambahkan parameter
> `&locale=en` pada URL endpoint konsep OpenMRS. Parameter itu **merusak
> pencarian** — endpoint mengembalikan daftar tetap tak berkaitan untuk setiap
> kueri. Locale dipatok lewat sesi.

Skrip gambar membaca berkas hasil langsung — tidak ada angka yang diketik ulang.

---

## Keterbatasan — dibaca sebelum mengutip angka mana pun

- **Kueri sintetis**, bukan log klinisi. Sistem unggul hanya pada **1 dari 5**
  jenis degradasi, sehingga hasil agregat sangat peka terhadap asumsi distribusi
  kesalahan.
- **Dua model relevansi dalam satu metrik** — tautan struktural untuk enam
  entitas, kesamaan judul untuk dua entitas lain. Menggabungkannya dalam satu
  angka nDCG melemahkan ketertafsirannya.
- **Kueri pasien & hasil lab tidak realistis.** Pada praktik nyata selalu
  disertai penyaring terstruktur (identitas, tanggal, jenis pemeriksaan);
  eksperimen ini memperlakukannya sebagai teks bebas murni.
- **B0′ hanya 34 kueri konsep** — daya uji rendah. Ketiadaan signifikansi
  **bukan** bukti ketiadaan perbedaan.
- **Skala korpus** belum diuji pada CIEL penuh (~50.000 konsep). Indeks kepingan
  3–5× ukuran indeks kata.
- **Indeks statis** — dibangun sekali saat modul mulai.
- **Belum ada validasi klinis.** Tidak ada studi pengguna, tidak ada pengukuran
  waktu penyelesaian tugas.

---

## Catatan sejarah

Versi awal penelitian ini mengevaluasi **6 entitas** dan melaporkan E3 unggul
+0,187 nDCG (p<0,001). Pada korpus penuh 8 entitas angka yang sama menjadi
+0,039 (p=0,079).

Penyusutan itu **bukan akibat perubahan algoritma** — parameternya identik,
kodenya sama — melainkan akibat masuknya dua entitas yang sifatnya berbeda secara
mendasar.

Versi 8 entitas dinilai yang benar dengan alasan sederhana: **itulah cakupan yang
benar-benar diindeks oleh modul yang dipasang pengguna.** Melaporkan angka 6
entitas berarti melaporkan sistem yang tidak dijalankan siapa pun.

Riwayat lengkapnya: [`docs/keputusan.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/keputusan.md)
entri **F2**.
