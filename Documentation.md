# Documentation

Dokumentasi teknis modul **Pencarian Terpadu OpenMRS** — mesin pencarian tahan
salah ketik lintas 8 entitas, berbasis TF-IDF kata + kepingan karakter.

Halaman ini adalah **pusat rujukan**. Kalau Anda pengembang baru yang akan
melanjutkan proyek ini, baca bagian [Mulai dari mana](#mulai-dari-mana) di bawah
lebih dulu — jangan langsung menyelam ke kode.

---

## Daftar isi

| Halaman | Untuk apa |
|---|---|
| **[Menjalankan dari Nol](Menjalankan-dari-Nol)** | Docker, build, pasang, sampai halaman terbuka di peramban |
| **[Arsitektur & Algoritma](Arsitektur-dan-Algoritma)** | Bagaimana sistem bekerja, rumus lengkap, alur data |
| **[Peta Kode](Peta-Kode)** | Berkas per berkas — di mana letak setiap komponen |
| **[Panduan Pengembangan](Panduan-Pengembangan)** | Menambah entitas, mengubah parameter, aturan yang mengikat |
| **[Eksperimen & Hasil](Eksperimen-dan-Hasil)** | Angka resmi, cara mengulang, keterbatasan yang jujur |
| **[Penanganan Galat](Penanganan-Galat)** | Kegagalan yang pernah terjadi dan cara memperbaikinya |

---

## Apa ini, dalam satu tarikan napas

OpenMRS punya kotak pencarian terpisah untuk setiap jenis data, dan **hanya
entitas konsep** yang tahan salah ketik. Ketik `amoxicilin` (satu huruf kurang):
konsepnya ketemu, sediaan obatnya tidak — padahal itu yang dibutuhkan untuk
menulis resep.

Modul ini memproyeksikan **8 tabel OpenMRS** ke satu ruang dokumen, mengindeksnya
**dua kali** (token kata dan kepingan karakter 4 huruf), lalu menyatukan
peringkatnya. Tanpa Lucene, tanpa server indeks terpisah, tanpa GPU, tanpa
internet — karena sasarannya puskesmas dengan perangkat keras seadanya.

```
Ketik:  "diabete melitus"   →  Diabetes mellitus         (peringkat 1)
Ketik:  "pulm edem"         →  Pulmonary edema           (peringkat 1)
Ketik:  "amoxicilin"        →  Amoxicillin 500mg tablet  (peringkat 1)
```

---

## Keadaan proyek saat ini — baca ini sebelum apa pun

Bagian ini ada supaya Anda tidak membangun di atas asumsi yang salah.

### Yang sudah selesai dan terverifikasi

- Modul `.omod` terpasang, 17 indeks dibangun **2,08 detik** saat start.
- Tiga endpoint REST: pencarian, saran ketik, evaluasi. Latensi p95 **50 ms**.
- Tiga antarmuka: halaman JSP legacy, ESM "Pencarian Terpadu", ESM
  "Perbandingan Pencarian".
- 47 uji unit lulus. Implementasi Java mereproduksi pipeline Python
  (mode `b0` dan `e3` cocok **persis**).
- Naskah penelitian lengkap 18 halaman, 39 rujukan terverifikasi.

### Yang TIDAK terbukti — jangan diklaim

Ini penting, dan sering disalahpahami dari judul proyeknya.

> Pada korpus penuh 8 entitas, keunggulan nDCG@10 sistem usulan atas baseline
> pencocokan awalan adalah **+0,039 dengan p = 0,079** — **tidak signifikan**.
> Terhadap pencarian konsep OpenMRS yang sesungguhnya, **+0,055 dengan
> p = 0,269** — juga tidak signifikan.

Yang **bertahan** dan boleh diklaim:

| Klaim | Angka |
|---|---|
| Kueri tanpa hasil hilang | 15,4% → **0,0%** |
| Ketahanan salah ketik naik ~8× | nDCG typo 0,086 → **0,713** |
| Recall naik | R@10 0,594 → **0,743** |
| Kepingan karakter menyumbang | +0,114 nDCG (p<0,001) di atas TF-IDF kata |

Rinciannya di **[Eksperimen & Hasil](Eksperimen-dan-Hasil)**.

### Temuan yang paling menentukan arah lanjutan

Manfaat kepingan karakter **berbalik tanda menurut sifat entitas**:

```
POSITIF (entitas berciri kamus)          NEGATIF (instans per-pasien)
  form      +0,333                          kondisi    −0,053
  obat      +0,232                          hasil lab  −0,180
  konsep    +0,171                          pasien     −0,242
  lokasi    +0,058
```

Sebabnya struktural: 2.018 hasil laboratorium hanya memuat **203 judul unik**
("Haemoglobin" muncul 37 kali). Satu kueri tidak punya satu jawaban benar,
melainkan puluhan yang sama sahihnya — dan tugasnya berubah dari *menemukan
entri* menjadi *memilih instans*, yang tidak bisa diselesaikan pencocokan teks.

**Implikasi untuk Anda:** kalau melanjutkan proyek ini, arah paling menjanjikan
adalah memisahkan strategi peringkat menurut sifat entitas — bukan menyetel
parameter lebih jauh.

---

## Mulai dari mana

Urutan yang disarankan untuk pengembang baru:

```mermaid
flowchart TD
    A["1. Jalankan dulu<br/>Menjalankan dari Nol"] --> B["2. Coba di peramban<br/>ketik 'diabete melitus'<br/>bandingkan mode b0 vs e3"]
    B --> C["3. Baca alur datanya<br/>Arsitektur & Algoritma"]
    C --> D["4. Telusuri kodenya<br/>Peta Kode"]
    D --> E["5. Pahami batasnya<br/>Eksperimen & Hasil"]
    E --> F["6. Baru ubah kode<br/>Panduan Pengembangan"]
```

**Jangan lewati langkah 5.** Sebagian besar kesalahan pada proyek ini bermula
dari mengklaim sesuatu yang datanya tidak mendukung.

---

## Tiga aturan yang mengikat siapa pun yang menyentuh kode

Ketiganya pernah dilanggar dalam proyek ini sendiri, dan ketiganya memakan waktu
berjam-jam sampai berhari-hari untuk dipulihkan.

### 1. Determinisme wajib

Pengurutan akhir **harus** memakai kunci majemuk `(-skor, kunci unik)`, bukan
skor saja. RRF menghasilkan banyak nilai yang persis sama; tanpa pemecah seri
yang stabil, hasil berubah antar-proses.

```java
// BENAR — pola yang dipakai di WeightedRrf.java
int byScore = Double.compare(b.getSkor(), a.getSkor());
return byScore != 0
    ? byScore
    : a.getDokumen().getKunci().compareTo(b.getDokumen().getKunci());
```

Jangan pernah mengiterasi `HashMap`/`HashSet` tanpa mengurutkannya dulu.

### 2. Himpunan uji hanya dijalankan sekali

Kueri dibagi `dev, test = qs[:100], qs[100:]` (100 dev / 260 uji). Bagian `test`
sudah dijalankan **satu kali** setelah parameter dikunci. Setiap skrip lain yang
membaca `qs[100:]` adalah bug — termasuk "cuma mengecek".

Untuk mengukur apa pun, pakai `riset/eval_dev8.py` yang hanya menyentuh dev.

### 3. Jangan menyesuaikan angka dokumen ke implementasi

Kalau implementasi memberi angka berbeda dari yang tercatat, **itu temuan yang
harus dilaporkan** — bukan angka dokumen yang diubah. Seluruh riwayat temuan
semacam ini ada di
[`docs/keputusan.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/keputusan.md).

---

## Dua jebakan lingkungan yang paling sering menjebak

### `127.0.0.1`, jangan `localhost`

Windows meresolusi `localhost` ke IPv6 `::1` lebih dulu. Kalau ada server lain di
sana (sering: Apache di WSL), seluruh permintaan `/openmrs/...` balas **404**
sementara modulnya baik-baik saja.

```
http://localhost/openmrs/ws/rest/v1/session   -> 404  (server lain)
http://127.0.0.1/openmrs/ws/rest/v1/session   -> 200  (OpenMRS)
```

Kalau muncul halaman bawaan Apache — Anda menatap server yang salah.

### Satu stack Docker saja

Jangan pernah menjalankan `docker compose up -p <nama-lain>`. Itu membuat stack
duplikat yang memakan port dan RAM tanpa kelihatan. Nama project diambil dari
nama folder, dan itu memang yang benar.

---

## Yang sudah dicoba dan GAGAL — jangan diulang

Menghemat waktu Anda:

| Yang dicoba | Hasil | Status |
|---|---|---|
| **RRF tanpa bobot** (E2) | −0,246 nDCG, P@1 runtuh ke 0,108 | dibuang |
| **Perluasan kueri otomatis / PRF** (E4) | −0,164 nDCG, latensi 7× lipat | dibuang, diuji 2× |
| **BM25 sebagai pengganti TF-IDF** (B2) | −0,130 nDCG di bawah baseline | dibuang |
| **Meniru query generator Python di Java** | Mustahil — `java.util.Random` LCG 48-bit vs Mersenne Twister | gold di-ekspor ke JSON |
| **Parameter `&locale=en` pada endpoint konsep OpenMRS** | Merusak pencarian — daftar tetap tak berkaitan untuk semua kueri | locale dipatok lewat sesi |

---

## Pekerjaan lanjutan yang sudah teridentifikasi

Diurutkan menurut nilai, menurut penilaian dari data yang ada:

1. **Pisahkan strategi peringkat menurut sifat entitas** — kepingan karakter
   untuk entitas kamus, pencocokan awalan berpenyaring terstruktur untuk entitas
   instans. Ini langsung menjawab temuan utama.
2. **Perlakukan dokumen berjudul sama sebagai satu satuan peringkat** dengan
   daftar instans di dalamnya, bukan puluhan dokumen yang bersaing.
3. **Pembaruan indeks inkremental** — indeks dibangun sekali saat start;
   untuk data pasien ini prasyarat pemakaian nyata.
4. **Studi pengguna dengan klinisi** — metrik korpus jelas tidak menangkap nilai
   hilangnya layar kosong.
5. **Uji pada kamus CIEL penuh** (~50.000 konsep) untuk perilaku memori dan
   latensi pada skala produksi.
6. **Uji instalasi bersih** (`docker compose down -v`) — belum pernah dilakukan.
7. **Uji di luar Windows** — skrip `scripts/*.ps1` belum diverifikasi pada
   PowerShell Core.

---

## Berkas rujukan di repositori

| Berkas | Isi |
|---|---|
| [`README.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/README.md) | tutorial lengkap dari nol + panduan pengembangan |
| [`CLAUDE.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/CLAUDE.md) | aturan proyek yang mengikat |
| [`docs/algoritma.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/algoritma.md) | spesifikasi K1–K6 + B0 + K2 |
| [`docs/kontrak-data.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/kontrak-data.md) | bentuk dokumen virtual — wajib diikuti persis |
| [`docs/keputusan.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/keputusan.md) | seluruh keputusan & temuan, kronologis |
| [`docs/lingkungan.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/lingkungan.md) | versi terverifikasi, alamat, kredensial |
| [`docs/reproduksi.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/reproduksi.md) | 9 langkah mengulang hasil |
| [`docs/panduan-pengguna.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/panduan-pengguna.md) | panduan pengguna akhir |
| [`article/main.pdf`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/article/main.pdf) | naskah penelitian, 18 halaman |

---

## Penulis

| Nama | NIM | GitHub |
|---|---|---|
| Stephen Prasetya Chrismawan | 25/563032/PPA/07093 | [@stephenprasetyachrismawan](https://github.com/stephenprasetyachrismawan) |
| M. Syarif Hidayatullah | 25/567018/PPA/07143 | [@syarifmuhammad](https://github.com/syarifmuhammad) |
| Sampurno Aji | 25/568826/PPA/07155 | [@sampurnoaji-cpu](https://github.com/sampurnoaji-cpu) |
| Reza Purwantara Firdaus | 25/565168/PPA/07125 | [@rezapurwantara](https://github.com/rezapurwantara) |
