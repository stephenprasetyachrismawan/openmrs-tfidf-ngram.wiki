# Arsitektur & Algoritma

Bagaimana sistem ini bekerja, dari tabel OpenMRS sampai daftar hasil terurut.

---

## Gambaran besar

```mermaid
flowchart TD
    subgraph SUMBER["8 tabel OpenMRS"]
        T1[concept] & T2[drug] & T3[patient] & T4[form]
        T5[location] & T6[provider] & T7["obs<br/>hasil lab"] & T8[conditions]
    end

    SUMBER -->|"source/*.java"| DV["Dokumen virtual<br/>{entitas, id, judul, alias[], kode[], konteks}"]
    DV -->|SurfaceFormExtractor| SF["Surface form<br/>judul + tiap alias + tiap kode"]

    SF --> JK["Jalur kata<br/>token dipisah spasi"]
    SF --> JG["Jalur kepingan<br/>karakter 4-gram"]

    JK -->|TfIdfIndex ltc| IK["8 indeks kata"]
    JG -->|TfIdfIndex ltc| IG["8 indeks kepingan"]
    SF -->|gabungan semua entitas| GL["1 indeks global"]

    IK & IG --> F1["Fusi tingkat 1<br/>α·kata + (1−α)·kepingan<br/>α = 0,20"]
    GL --> BW["Bobot entitas<br/>w = ε + (1−ε)·g/Σg"]

    F1 --> F2["Fusi tingkat 2<br/>Weighted RRF<br/>w · 1/(k+r), k = 20"]
    BW --> F2

    F2 --> HAK["Saring privilese<br/>View Patients"]
    HAK --> OUT["Hasil terurut<br/>kunci: (−skor, entitas:id)"]
```

**Total indeks: 8 × 2 + 1 = 17.** Indeks global **hanya** dipakai menghitung
bobot entitas — jangan pernah dipakai memeringkat hasil.

---

## Tahap 1 — Proyeksi ke dokumen virtual

Delapan tabel diproyeksikan ke satu bentuk. Setelah tahap ini mesin peringkat
**tidak lagi tahu** dari tabel mana sebuah dokumen berasal.

```json
{
  "entitas": "konsep",
  "id": 5497,
  "judul": "Diabetes mellitus, type 2",
  "alias": ["Type 2 diabetes", "T2DM", "NIDDM"],
  "kode":  ["E11", "44054006"],
  "konteks": "Diagnosis",
  "tautan_konsep": null
}
```

Kunci unik lintas tabel = `entitas + ":" + id`, misalnya `konsep:5497`. **Jangan
pernah memakai `id` saja** — id bertabrakan antar tabel, dan kunci inilah yang
dipakai sebagai pemecah seri pengurutan.

> **`konteks` tidak diindeks.** Ia hanya ditampilkan. Memasukkannya akan
> mencemari IDF dengan kata umum seperti "tablet" dan "Diagnosis".

Kontrak lengkapnya wajib diikuti persis:
[`docs/kontrak-data.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/kontrak-data.md)

---

## Tahap 2 — Surface form

Setiap dokumen dipecah jadi beberapa unit pencarian terpisah:

```
judul               → 1 surface form
tiap elemen alias   → 1 surface form masing-masing
tiap elemen kode    → 1 surface form masing-masing
```

Contoh di atas menghasilkan **6 surface form**.

**Skor dokumen = skor tertinggi di antara surface form-nya** — bukan rata-rata,
bukan jumlah. Kalau dijumlahkan, dokumen dengan banyak sinonim akan menang hanya
karena jumlahnya.

---

## Tahap 3 — Dua cara memotong teks

Normalisasi lebih dulu: huruf kecil semua, setiap deret non-alfanumerik jadi satu
spasi.

### Token kata

```
"pulm edem"  →  ["pulm", "edem"]
```

### Kepingan karakter (n = 4)

Spasi diganti garis bawah, lalu jendela 4 huruf digeser satu per satu:

```
"pulm edem"  →  "pulm_edem"  →  [pulm, ulm_, lm_e, m_ed, _ede, edem]
```

Kalau teks lebih pendek dari 4 huruf, teks itu sendiri jadi satu kepingan —
jangan kembalikan senarai kosong, itu membuat entri pendek tak pernah ketemu.

> **Kenapa garis bawah?** Supaya batas kata ikut jadi sinyal. `_ede` (awal kata
> "edema") jadi berbeda dari `nede` (di tengah kata). Ini yang membuat kepingan
> tahan terhadap sisipan, penghapusan, dan transposisi tanpa menghitung jarak
> edit.

---

## Tahap 4 — Pembobotan TF-IDF skema `ltc`

Untuk term *t* pada surface form *d*, dari koleksi *N* surface form:

```
tf(t,d)  = 1 + log(frekuensi t pada d)
idf(t)   = log(N / df(t)) + 1
bobot    = tf · idf,  lalu dinormalisasi cosine
```

Vektor kueri dibangun dengan cara sama, memakai IDF dari indeks yang sedang
dipakai. Kemiripan = hasil kali titik dua vektor ternormalisasi (= cosine).

> Basis logaritma tidak memengaruhi peringkat asalkan konsisten. Dipakai
> **logaritma natural** supaya angka Python dan Java bisa dibandingkan langsung.

---

## Tahap 5 — Fusi tingkat 1 (dalam satu entitas)

```
skor(d) = α · cosine_kata(d) + (1 − α) · cosine_kepingan(d)      α = 0,20
```

**Urutan operasinya mengikat:** ambil maksimum atas surface form **di dalam
masing-masing jalur dulu**, baru gabungkan. Bukan sebaliknya.

Ini pernah dilakukan terbalik di Java, dan dampaknya diukur, bukan dikira:
**47,4% kueri berubah skornya, 17,8% berubah komposisi 10-besarnya.**

Dokumen dengan skor ≤ `1e-6` dibuang.

---

## Tahap 6 — Fusi tingkat 2 (antar entitas)

Skor cosine dari 8 entitas berukuran sangat berbeda **tidak sebanding langsung**.
RRF menggabungkan daftar peringkat tanpa perlu kalibrasi skor.

**Langkah 1** — skor mentah tiap entitas dari indeks global:

```
g[e] = skor tertinggi yang dicapai surface form milik entitas e
       pada indeks global, untuk kueri ini
```

**Langkah 2** — jadikan bobot:

```
total    = Σ g[e]
bobot[e] = ε + (1 − ε) · g[e] / total          ε = 0,05
kalau total == 0: bobot[e] = 1 untuk semua e
```

`ε` adalah **lantai**. Tanpa itu, entitas yang skor globalnya nol dapat bobot nol
dan hasilnya hilang sama sekali — padahal mungkin masih relevan.

**Langkah 3** — gabungkan:

```
untuk dokumen d pada entitas e dengan peringkat r (mulai 1):
    nilai(d) = bobot[e] · 1 / (k + r)          k = 20
urutkan menurun dengan kunci (−nilai, kunci_unik)
```

> **Peringkat `r` dihitung di dalam entitasnya sendiri**, bukan peringkat global.

### Kenapa pembobotan wajib

RRF tanpa bobot (varian E2) memberi entitas berisi 6 dokumen pengaruh setara
dengan entitas berisi 4.249 dokumen. Hasilnya: **nDCG −0,246, P@1 runtuh ke
0,108**. Pembobotan mengembalikan P@1 ke 0,681.

### Efek samping yang harus Anda tahu

Pada entitas dengan banyak dokumen berjudul identik, RRF justru **merugikan**.
Puluhan dokumen berskor sama diberi peringkat berurutan `r = 1, 2, …, 37`,
lalu `1/(k+r)` menurun tajam sehingga kandidat yang sama sahihnya terdorong
keluar dari 10 besar.

Terukur pada `hasillab`: **E1 0,650 → E3 0,399**.

---

## Mode yang didukung

Setiap komponen bisa dimatikan. Ini bukan fitur pengguna — ini syarat supaya
kontribusi tiap komponen bisa diukur ulang kapan saja.

| Mode | Jalur kata | Jalur kepingan | Penggabungan antar tabel |
|---|---|---|---|
| `b0` | — (heuristik awalan) | tidak | skor mentah |
| `b1` | ya | tidak | skor mentah |
| `e1` | ya | ya | skor mentah |
| **`e3`** | ya | ya | **Weighted RRF** — bawaan |

Varian `e2` (RRF tanpa bobot) dan `e4` (perluasan kueri) ada di kode Python untuk
keperluan ablasi, tetapi **tidak diizinkan** lewat REST.

---

## Baseline B0 — jangan diperlemah

B0 adalah pembanding pencocokan awalan bergaya kotak pencarian lawas. Dua tahap:

```
Tahap 1 — saring:
  surface form lolos hanya bila SETIAP kata kueri adalah awalan
  dari sekurang-kurangnya satu kata pada surface form itu

Tahap 2 — skor (hanya yang lolos):
  +1000  kalau cocok persis setelah normalisasi
  + 500  kalau surface form adalah judul
  + 200  tiap kata kueri yang muncul utuh
  + 100  tiap kecocokan awalan saja
  − 0,6 × panjang teks  (penalti panjang)
```

**B0 bukan sistem lemah.** Ia unggul pada 4 dari 5 jenis degradasi kueri, dan
pada kueri terpotong ia mengalahkan sistem usulan. Yang runtuh hanya kasus salah
ketik di tengah kata (nDCG 0,086) — karena penyaringan awalan membuang seluruh
kandidat begitu satu huruf salah.

Implementasikan apa adanya. Memperlemahnya membuat seluruh penelitian tidak sah.

---

## Jalur saran ketik (K2) — terpisah dari peringkat

Endpoint `GET /unifiedsearch/saran`. **Bukan salah satu mode.** Tidak menyentuh
nDCG.

```
bigram(s) = kepingan karakter n=2 dari norm(s), spasi → "_"
skor      = |bigram(q) ∩ bigram(f)| / |bigram(q) ∪ bigram(f)|     (Jaccard)
```

Gerbang: surface form diskor hanya bila `|irisan| ≥ 2`, kecuali bigram-nya
identik persis.

Urut akhir: `(−skor, via_judul dulu, kunci)`. Hasil `pasien`/`hasillab`/`kondisi`
disaring privilese `View Patients` sebelum dikembalikan.

> **Kenapa n=2, bukan 4?** Kueri sangat pendek tidak menghasilkan cukup 4-gram
> untuk dicocokkan.

Ini **Interactive Query Expansion** (Ruthven, SIGIR 2003): sistem menawarkan,
pengguna memutuskan. Berbeda dari perluasan kueri otomatis yang sudah diuji dua
kali dan gagal dua kali.

---

## Parameter resmi

| Parameter | Nilai | Letak di kode | Dasar |
|---|---|---|---|
| `ALPHA` | 0,20 | `AlphaConfig.GLOBAL_PROPERTY` | argmax sapuan dev 8 entitas |
| `NGRAM` | 4 | `IndexBuilder.NGRAM` | n=3 unggul +0,0071 tapi p=0,2806 (derau) |
| `K_RRF` | 20 | `IndexBuilder.K_RRF` | seluruh titik beda ≤0,0056 |
| `EPS` | 0,05 | `IndexBuilder.EPS` | seluruh titik beda ≤0,0021 |
| ambang skor | 1e-6 | `FusionSearch.SCORE_THRESHOLD` | nilai riset |
| `NGRAM` saran | 2 | `BigramJaccardSuggester.NGRAM` | jalur terpisah — jangan disamakan |

`ALPHA` bisa diubah tanpa build ulang lewat global property
`unifiedsearch.alpha` di halaman Administrasi.

> Keempat parameter pertama dikunci dari sapuan pada **100 kueri dev**, bukan
> himpunan uji. Kalau menyetel ulang, tetap di dev.

---

## Determinisme — sekali lagi

Pengurutan akhir memakai `(-skor, kunci_unik)`. Iterasi himpunan selalu diurutkan
dulu. Di Java: `TreeMap`/`TreeSet` atau `Comparator` majemuk eksplisit — jangan
mengandalkan urutan `HashMap`.

Waktu pemrosesan sengaja ditaruh di **header** `X-Unifiedsearch-Waktu-Ms`, bukan
badan JSON, supaya dua panggilan yang sama menghasilkan badan **identik pada
tingkat bita** — syarat pengujian determinisme.

Uji khusus: `WeightedRrfSeparateProcessDeterminismTest`.
