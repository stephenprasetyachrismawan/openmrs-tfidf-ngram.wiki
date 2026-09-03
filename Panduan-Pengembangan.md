# Panduan Pengembangan

Cara melanjutkan proyek ini tanpa merusak yang sudah bekerja.

---

## Siklus kerja normal

Setelah stack berjalan ([Menjalankan dari Nol](Menjalankan-dari-Nol)):

```powershell
# Ubah kode Java → uji → pasang → periksa di peramban
cd backend\openmrs-module-tfidf-search
..\..\tools\apache-maven-3.9.16\bin\mvn.cmd test     # cepat, ± 10 detik
cd ..\..
.\scripts\pasang-modul.ps1                           # ± 1–2 menit + restart
```

Untuk frontend, siklusnya jauh lebih cepat:

```powershell
cd frontend\esm-unified-search
npm run build ; cd ..\.. ; .\scripts\pasang-esm.ps1 -SkipInstall -SkipBuild
```

---

## Menambah jenis data (entitas) baru

Contoh nyata: `hasillab` dan `kondisi` ditambahkan setelah enam entitas awal.
Ikuti pola yang sama.

### 1. Baca kontraknya dulu

[`docs/kontrak-data.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/kontrak-data.md).
Struktur dokumen virtual **tidak boleh diubah**.

### 2. Buat kelas sumber

Di `api/src/main/java/.../source/`, turunan dari `SqlDocumentSource`. Petakan
tabel Anda ke medan `entitas`, `id`, `judul`, `alias`, `kode`, `konteks`.

| Medan | Isi |
|---|---|
| `judul` | nama utama yang ditampilkan |
| `alias` | sinonim, nama lain, nama dagang |
| `kode` | identifier, kode terminologi, nomor rekam medis |
| `konteks` | **tidak diindeks** — hanya ditampilkan |

> Jangan memasukkan teks panjang ke `judul` atau `alias` untuk "menambah
> sinyal". Itu mencemari IDF dan menurunkan mutu seluruh entitas.

### 3. Daftarkan ke `DocumentRepository.ENTITAS`

Ini sumber kebenaran cakupan seluruh proyek.

### 4. Kalau berisi data pasien — WAJIB

Tambahkan nama entitasnya ke pemeriksaan `isDataPasien` di
`UnifiedSearchService`, supaya ikut disaring privilese `View Patients`.

**Ini bukan opsional.** Endpoint yang mengembalikan data pasien harus memeriksa
privilese pemanggil, bahkan di lingkungan uji.

### 5. Selaraskan pipeline Python

`riset/eksperimen2.py`:
- tambahkan ke `ENT` (urutannya harus sama dengan Java)
- muat berkas datanya di `muat()`
- tambahkan kuota di `rencana` pada `bangun_query()`
- **kalau judulnya berulang lintas baris**, tangani di `gold()` seperti
  `hasillab`/`kondisi` — beri kredit grade-1 pada dokumen berjudul sama

### 6. Tulis uji unit dan jalankan ulang eksperimen

Angka akan berubah. Itu wajar — laporkan, jangan sesuaikan dokumennya.

> **Peringatan dari pengalaman:** entitas yang berisi **instans per-pasien**
> (judul berulang puluhan kali) menurunkan mutu peringkat keseluruhan. Lihat
> [Eksperimen & Hasil](Eksperimen-dan-Hasil). Pertimbangkan apakah entitas itu
> memang cocok dilayani fungsi peringkat yang sama.

---

## Menambah mode pencarian baru

1. Tambahkan cabang di `RankingEngine.search()`
2. Tambahkan namanya ke `EvalService.REST_MODES`
3. Tambahkan pilihannya di pemilih mode pada antarmuka ESM
4. Tulis uji unit yang membandingkan hasilnya dengan mode yang sudah ada

> **Setiap komponen wajib punya sakelar.** Ini bukan fitur pengguna — ini syarat
> supaya kontribusi tiap komponen tetap bisa diukur ulang.

---

## Mengubah parameter algoritma

| Parameter | Nilai | Letak |
|---|---|---|
| `ALPHA` | 0,20 | global property `unifiedsearch.alpha` |
| `NGRAM` | 4 | `IndexBuilder.NGRAM` |
| `K_RRF` | 20 | `IndexBuilder.K_RRF` |
| `EPS` | 0,05 | `IndexBuilder.EPS` |
| ambang skor | 1e-6 | `FusionSearch.SCORE_THRESHOLD` |
| `NGRAM` saran | 2 | `BigramJaccardSuggester.NGRAM` |

`ALPHA` bisa diubah **tanpa build ulang** lewat Administrasi → Settings.

> **Setel hanya pada 100 kueri dev.** Himpunan uji (260 kueri) sudah dijalankan
> satu kali dan tidak boleh dilihat lagi sambil menyetel — begitu dilihat
> berulang, ia berhenti jadi ukuran independen.
>
> Pakai `riset/eval_dev8.py`, yang punya `del test` eksplisit di dalamnya.

---

## Menjaga determinisme

Aturan yang paling sering dilanggar, dan paling mahal untuk dilacak.

### Pola yang benar

Dari `WeightedRrf.java` — salin ini, jangan mengarang varian:

```java
Collections.sort(hasil, new Comparator<RankedDocument>() {
    @Override
    public int compare(RankedDocument a, RankedDocument b) {
        int byScore = Double.compare(b.getSkor(), a.getSkor());
        return byScore != 0
            ? byScore
            : a.getDokumen().getKunci().compareTo(b.getDokumen().getKunci());
    }
});
```

### Yang salah

```java
// Saat skor seri, urutannya berubah antar-proses
return Double.compare(b.getSkor(), a.getSkor());
```

### Aturan turunan

- Jangan pernah mengiterasi `HashSet`/`HashMap` tanpa mengurutkannya dulu.
  Pakai `TreeMap`/`TreeSet` atau `sorted()`.
- Jangan menaruh nilai berubah-ubah (waktu, angka acak) di **badan** jawaban
  REST. Waktu sudah ditaruh di header `X-Unifiedsearch-Waktu-Ms` justru karena
  ini.

### Cara mengujinya

Jalankan evaluasi dua kali pada dua proses berbeda. Angkanya harus identik
sampai digit terakhir. Uji khusus:
`WeightedRrfSeparateProcessDeterminismTest`.

---

## Verifikasi silang Java ↔ Python

Implementasi Java harus mereproduksi pipeline Python secara numerik. Kalau
mengubah algoritma, verifikasi ulang:

```powershell
# 1. Acuan dari Python (dev, aman diulang)
python riset\eval_dev8.py

# 2. Angka dari Java yang berjalan
curl.exe -s -u admin:Admin123 `
  "http://127.0.0.1/openmrs/ws/rest/v1/unifiedsearch/eval?mode=e3"
```

`gold_sha256` pada jawaban endpoint **harus sama** dengan `sha256_sumber` di
`gold-dev-100.json`. Kalau berbeda, kedua sisi memakai standar emas berbeda dan
angkanya tidak sebanding.

### Angka acuan saat ini (dev, 8 entitas)

| Mode | Java live | Python | Selisih |
|---|---|---|---|
| `b0` | 0,5613 | 0,5613 | 0,0000 |
| `b1` | 0,5546 | 0,5534 | 0,0012 |
| `e1` | 0,7383 | 0,7371 | 0,0012 |
| `e3` | 0,7368 | 0,7368 | 0,0000 |

> Selisih 0,0012 pada `b1`/`e1` (≈1 kueri) berasal dari pembalikan pasangan seri:
> keduanya memeringkat menurut skor cosine mentah, dan pada korpus dengan
> puluhan dokumen berjudul identik banyak skor bernilai **persis sama**, sehingga
> selisih pembulatan floating-point sangat kecil bisa membalik urutan. `e3`
> memeringkat menurut peringkat bilangan bulat sehingga kebal.

### Jebakan yang pernah memakan waktu berjam-jam

Jangan membangkitkan ulang kueri di Java dengan `java.util.Random(42)` untuk
meniru `random.Random(42)` Python. `java.util.Random` adalah LCG 48-bit, Python
memakai Mersenne Twister — **seed sama, urutan berbeda total**.

Standar emas **diekspor** dari Python ke JSON, tidak dibangkitkan ulang.

---

## Membangun ulang korpus dari instalasi OpenMRS lain

```bash
cd riset
# jalankan tiap ekspor_*.sql terhadap basis data OpenMRS Anda,
# simpan keluarannya sebagai data/*.jsonl
python eksperimen2.py
```

Berkas SQL: `ekspor_konsep.sql`, `ekspor_obat.sql`, `ekspor_pasien.sql`,
`ekspor_lain.sql`, `ekspor_hasillab.sql`, `ekspor_kondisi.sql`.

---

## Yang sebaiknya ditanyakan dulu sebelum dikerjakan

- **Mengganti mesin peringkat dengan pustaka lain** (Lucene, Elasticsearch).
  Seluruh premis penelitian ini adalah implementasi eksplisit; menggantinya
  membatalkan dasar ilmiahnya.
- **Menambah panggilan jaringan keluar.** Tidak ada embedding, tidak ada LLM,
  tidak ada API pihak ketiga — premisnya "cukup ringan untuk puskesmas tanpa GPU
  dan tanpa internet".
- **Menghidupkan kembali perluasan kueri otomatis.** Sudah diuji dua kali, gagal
  dua kali (nDCG −0,164, latensi 7× lipat).

---

## Sebelum menyatakan selesai

Daftar periksa yang dipakai proyek ini:

- [ ] `mvn test` — 47/47 lulus
- [ ] `.\scripts\verify-openmrs.ps1` — semua HTTP 200, determinisme OK
- [ ] Endpoint `/eval` cocok dengan `eval_dev8.py` untuk mode yang disentuh
- [ ] `gold_sha256` cocok dengan `sha256_sumber`
- [ ] Kalau angka berubah: dicatat di `docs/keputusan.md`, **bukan** dokumen yang
      disesuaikan
- [ ] Kalau menyentuh peringkat: uji determinisme lintas-proses lulus
- [ ] Naskah dikompilasi ulang kalau angkanya berubah
      (`python article/gambar/buat_gambar.py` lalu `pdflatex` dua kali)
