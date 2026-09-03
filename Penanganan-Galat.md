# Penanganan Galat

Kegagalan yang **benar-benar pernah terjadi** pada proyek ini, beserta diagnosis
dan perbaikannya. Bukan daftar spekulatif.

---

## Halaman "Apache2 Ubuntu Default Page" muncul

**Gejala:** membuka `/openmrs/...` malah dapat halaman bawaan Apache, atau 404.

**Sebab:** Anda membuka `localhost`, bukan `127.0.0.1`. Windows meresolusi
`localhost` ke IPv6 `::1` lebih dulu, dan ada server lain di sana (sering Apache
di WSL).

**Terbukti:**

```
http://localhost/openmrs/ws/rest/v1/session   -> 404  (server lain)
http://127.0.0.1/openmrs/ws/rest/v1/session   -> 200  (OpenMRS)
```

**Perbaikan:** ganti alamat ke `http://127.0.0.1/...`. Atau hentikan server itu
(`sudo service apache2 stop` di WSL) — periksa dulu, mungkin dipakai proyek lain.

---

## Seluruh endpoint REST balas `500` (`ClassNotFoundException`)

Kegagalan paling mahal dalam proyek ini. Sempat dianggap "masalah terbuka tanpa
perbaikan" selama berhari-hari sebelum akar masalahnya ditemukan.

**Gejala:** `/openmrs/ws/rest/v1/session` balas HTTP 500 dengan halaman galat
Tomcat. Seluruh REST OpenMRS mati, bukan hanya endpoint modul ini.

### Diagnosis — tiga langkah, jangan menebak

```powershell
# 1. Kelas apa yang tidak ditemukan?
docker logs --tail 200 openmrs-distro-referenceapplication-backend-1 |
  Select-String -Pattern "ClassNotFoundException|Cannot find class"

# 2. Apakah OpenMRS gagal menghapus cache-nya?
docker logs openmrs-distro-referenceapplication-backend-1 |
  Select-String -Pattern "could not remove directory" | Select-Object -First 3

# 3. Apakah cache bisa ditulis Tomcat?
docker exec openmrs-distro-referenceapplication-backend-1 sh -c `
  "id; ls -ld /openmrs/data/.openmrs-lib-cache; touch /openmrs/data/.openmrs-lib-cache/.uji 2>&1"
```

**Petunjuk yang sempat terlewat:** kelas yang hilang **bukan hanya milik
`webservices.rest`**. Log yang sama juga memuat `patientflags` dan `initializer`.
Pola lintas-modul itulah tanda masalahnya sistemik, bukan pada satu modul.

### Akar masalah

Kalau langkah 3 menjawab `Permission denied`:

| # | Fakta |
|---|---|
| 1 | Tomcat berjalan sebagai `uid=1001, gid=0` |
| 2 | `.openmrs-lib-cache` milik `root:root` mode `0750` → uid 1001 hanya dapat `r-x` |
| 3 | Tulis ke cache **ditolak** |
| 4 | Cache beku di versi lama, `.omod` sudah lebih baru |
| 5 | Kelas yang berubah **memang tidak ada** di cache |

Rantainya: OpenMRS menghapus lalu membangun ulang `.openmrs-lib-cache` setiap
start. Karena tak bisa ditulis, penghapusan gagal (ratusan baris
`could not remove directory` yang selama ini terbaca sebagai derau — itu
sebenarnya pesan kegagalannya), cache tetap versi lama, kelas yang berubah tidak
ditemukan, konteks Spring batal, seluruh REST 500.

**Kenapa cache jadi milik root:** `docker cp` dan `docker exec` berjalan sebagai
**root** secara bawaan.

### Perbaikan — perbaiki kepemilikan, jangan hapus cache

```powershell
docker exec -u root openmrs-distro-referenceapplication-backend-1 sh -c `
  "own=$(stat -c '%u:%g' /openmrs/data/modules); chown -R \$own /openmrs/data/.openmrs-lib-cache /openmrs/data/modules"
docker restart openmrs-distro-referenceapplication-backend-1
```

Kalau cache telanjur rusak (bukan sekadar salah pemilik), sisihkan supaya
dibangun ulang. Cache **dibangkitkan dari berkas `.omod`**, jadi menyisihkannya
tidak menghilangkan data:

```powershell
docker exec -u root openmrs-distro-referenceapplication-backend-1 sh -c `
  "mv /openmrs/data/.openmrs-lib-cache /openmrs/data/.openmrs-lib-cache.lama"
docker restart openmrs-distro-referenceapplication-backend-1
# setelah terbukti pulih (± 320 MB):
docker exec -u root openmrs-distro-referenceapplication-backend-1 sh -c `
  "rm -rf /openmrs/data/.openmrs-lib-cache.lama"
```

### Pencegahan

`scripts/pasang-modul.ps1` kini menyamakan kepemilikan `.omod` sesudah
`docker cp` dan memeriksa apakah lib-cache masih bisa ditulis — kalau tidak,
diperbaiki otomatis sebelum restart. **Selama pemasangan lewat skrip itu, masalah
ini tidak berulang.**

> Halaman antarmuka lama (`/openmrs/module/unifiedsearch/pencarianTerpadu.form`)
> **tidak** melewati lapisan REST, jadi biasanya masih bisa dipakai saat REST
> mati.

---

## Kontainer `backend-1` tidak pernah jadi `healthy`

**Sebab tersering:** migrasi Liquibase pertama kali belum selesai.

**Perbaikan:** tunggu sampai 10 menit sambil memantau:

```powershell
docker compose logs -f backend
```

Kalau lebih dari itu: periksa RAM Docker Desktop (butuh ≥ 6 GB) dan cari `ERROR`
pada log.

---

## `docker compose up` gagal — port 80 dipakai

Lihat [Menjalankan dari Nol → Langkah 0](Menjalankan-dari-Nol).

**Jangan mengubah port di `docker-compose.yml`** — seluruh skrip, dokumen, dan
uji mengasumsikan port 80.

---

## Muncul stack Docker kedua

**Gejala:** `docker ps` menunjukkan lebih dari empat kontainer OpenMRS dengan
awalan nama berbeda.

**Sebab:** `docker compose up -p <nama-lain>` pernah dijalankan.

**Perbaikan:**

```powershell
docker compose -p <nama-yang-salah> down
```

Jangan pakai `-v` kecuali memang ingin menghapus datanya.

---

## Menu ESM tidak muncul di App Menu

**Sebab:** entri `importmap.json` tidak tersisip, atau peramban menyajikan versi
lama dari cache.

```powershell
# periksa entri importmap
docker exec openmrs-distro-referenceapplication-frontend-1 `
  sh -c "grep unified-search /usr/share/nginx/html/importmap.json"

# pasang ulang, lalu muat ulang keras di peramban (Ctrl+Shift+R)
.\scripts\pasang-esm.ps1
```

> Nama direktori pemasangan **harus baru** setiap kali. Kalau dipakai ulang,
> peramban menyajikan versi lama dari cache selama satu tahun. Skrip sudah
> menambahkan tanggal-jam.

---

## `npm ci` gagal

Hapus `node_modules/` dan coba lagi:

```powershell
Remove-Item -Recurse -Force frontend\esm-unified-search\node_modules
```

Peringatan `EBADENGINE` boleh diabaikan — yang menghentikan build hanya baris
`npm error`.

---

## Pencarian tidak menemukan data yang baru ditambahkan

**Bukan galat.** Indeks dibangun sekali saat modul mulai dan tidak diperbarui
otomatis.

```powershell
cd openmrs-distro-referenceapplication
docker compose restart backend
```

---

## Angka evaluasi berbeda dari yang tertulis

Periksa dulu **angka mana** yang Anda bandingkan:

| Angka | Cakupan |
|---|---|
| nDCG@10 `e3` ≈ **0,737** | 100 kueri dev — yang dijalankan panel `/eval` |
| nDCG@10 `e3` = **0,670** | 260 kueri uji — yang dilaporkan di naskah |
| nDCG@10 `e3` = **0,788** | 34 kueri konsep — eksperimen B0′ |

Ketiganya benar dan tidak boleh dicampur.

Angka lama **0,846 / 0,815** berasal dari korpus 6 entitas yang sudah tidak
dipakai — lihat `docs/keputusan.md` entri **F2**.

Kalau tetap berbeda jauh: pastikan `gold_sha256` pada jawaban `/eval` sama dengan
`sha256_sumber` di `gold-dev-100.json`. Kalau berbeda, kedua sisi memakai standar
emas berbeda.

---

## Peringkat berubah antar-proses

**Sebab:** ada pengurutan yang memakai skor saja tanpa pemecah seri, atau ada
iterasi `HashMap`/`HashSet` tanpa diurutkan dulu.

**Perbaikan:** lihat
[Panduan Pengembangan → Menjaga determinisme](Panduan-Pengembangan#menjaga-determinisme).

**Uji:** `WeightedRrfSeparateProcessDeterminismTest`.

---

## Eksperimen B0′ mengembalikan hasil aneh

**Gejala:** setiap kueri mengembalikan daftar tetap yang sama dan tidak
berkaitan — "kidney" pun memberi `ATT DEFAULT ATTACHMENT`, `Heparins`, dst.

**Sebab:** parameter `&locale=en` ditambahkan pada URL endpoint konsep OpenMRS.
Parameter itu **merusak pencarian**.

**Perbaikan:** buang parameter itu. Locale dipatok lewat **sesi**
(`GET /ws/rest/v1/session` → `"locale":"en"`), dikonfirmasi tiap skrip jalan.
Skrip sudah menegakkan ini lewat `assert`.

---

## Masih buntu?

1. Baca [`docs/keputusan.md`](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/blob/main/docs/keputusan.md)
   — memuat setiap kekeliruan yang pernah dibuat beserta cara memperbaikinya,
   kronologis.
2. Jalankan `.\scripts\verify-openmrs.ps1` untuk mempersempit lapisan mana yang
   bermasalah.
3. Buka [issue](https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram/issues)
   dengan menyertakan keluaran ketiga perintah diagnosis di bagian REST 500 di
   atas.
