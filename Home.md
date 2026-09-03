# Pencarian Terpadu Tahan Salah Ketik untuk OpenMRS

Modul OpenMRS (`.omod`) yang menambahkan pencarian tahan salah ketik ke **8 jenis
data sekaligus** — konsep, obat, pasien, formulir, lokasi, penyedia layanan,
hasil laboratorium, dan kondisi — dengan TF-IDF pada **dua unit sekaligus**:
token kata dan kepingan karakter 4 huruf.

Tanpa Lucene. Tanpa server indeks terpisah. Tanpa GPU. Tanpa sambungan internet.

```
Ketik:  "diabete melitus"   →  Diabetes mellitus         (peringkat 1)
Ketik:  "pulm edem"         →  Pulmonary edema           (peringkat 1)
Ketik:  "amoxicilin"        →  Amoxicillin 500mg tablet  (peringkat 1)
```

---

## 📖 Mulai dari sini

### **[→ Documentation](Documentation)**

Pusat rujukan. Kalau Anda pengembang baru yang akan melanjutkan proyek ini,
**buka halaman itu dulu** — di sana ada urutan baca yang disarankan, keadaan
proyek saat ini, dan daftar hal yang sudah dicoba dan gagal.

---

## Peta halaman

| Halaman | Untuk apa |
|---|---|
| **[Documentation](Documentation)** | pusat rujukan — mulai dari sini |
| [Menjalankan dari Nol](Menjalankan-dari-Nol) | Docker, build, pasang, sampai terbuka di peramban |
| [Arsitektur & Algoritma](Arsitektur-dan-Algoritma) | cara kerja sistem, rumus lengkap, alur data |
| [Peta Kode](Peta-Kode) | berkas per berkas — di mana letak setiap komponen |
| [Panduan Pengembangan](Panduan-Pengembangan) | menambah entitas, mengubah parameter, aturan mengikat |
| [Eksperimen & Hasil](Eksperimen-dan-Hasil) | angka resmi, cara mengulang, keterbatasan |
| [Penanganan Galat](Penanganan-Galat) | kegagalan nyata dan cara memperbaikinya |

---

## Angka ringkas

| | |
|---|---|
| **Yang terbukti** | kueri tanpa hasil **15,4% → 0,0%**; ketahanan salah ketik naik ~8× (nDCG typo 0,086 → 0,713) |
| **Yang tidak terbukti** | keunggulan nDCG@10 atas baseline: +0,039, **p = 0,079 — tidak signifikan** |
| **Korpus** | 8.045 dokumen · 35.914 surface form · 17 indeks |
| **Pembangunan indeks** | 2,08 detik saat modul start |
| **Latensi kueri** | p95 50 ms setelah JVM hangat |
| **Uji** | 47/47 lulus · Java ↔ Python cocok persis pada mode `b0` dan `e3` |

> Naskah penelitian lengkap 18 halaman:
> [`article/main.pdf`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/article/main.pdf)

---

## Temuan yang paling menentukan

Manfaat kepingan karakter **berbalik tanda menurut sifat entitas**:

```
POSITIF (entitas berciri kamus)      NEGATIF (instans per-pasien)
  form      +0,333                      kondisi    −0,053
  obat      +0,232                      hasil lab  −0,180
  konsep    +0,171                      pasien     −0,242
  lokasi    +0,058
```

Sebabnya struktural: 2.018 hasil laboratorium hanya memuat 203 judul unik.
Satu kueri tidak punya satu jawaban benar, melainkan puluhan yang sama sahihnya.

**Arah lanjutan yang paling menjanjikan** karena itu bukan menyetel parameter,
melainkan memisahkan strategi peringkat menurut sifat entitas.

---

## Penulis

| Nama | NIM | GitHub |
|---|---|---|
| Stephen Prasetya Chrismawan | 25/563032/PPA/07093 | [@stephenprasetyachrismawan](https://github.com/stephenprasetyachrismawan) |
| M. Syarif Hidayatullah | 25/567018/PPA/07143 | [@syarifmuhammad](https://github.com/syarifmuhammad) |
| Sampurno Aji | 25/568826/PPA/07155 | [@sampurnoaji-cpu](https://github.com/sampurnoaji-cpu) |
| Reza Purwantara Firdaus | 25/565168/PPA/07125 | [@rezapurwantara](https://github.com/rezapurwantara) |
