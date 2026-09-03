# Menjalankan dari Nol

Dari mesin kosong sampai halaman pencarian terbuka di peramban.

Setiap langkah punya **cara memastikan berhasil**. Jangan lanjut sebelum langkah
sebelumnya lulus — itu menghemat waktu, bukan memperlambat.

---

## Prasyarat

| Alat | Minimum | Diuji dengan | Untuk apa |
|---|---|---|---|
| Docker Desktop | `docker compose` v2 | — | stack OpenMRS |
| Git | 2.45+ | 2.45 | klon repo |
| JDK | 17 | Oracle JDK 17.0.17 | build modul |
| Node.js | 20+ | v26.7.0 | build antarmuka ESM |
| npm | 10+ | 11.11.0 | idem (**bukan** yarn) |
| Python | 3.9+ | 3.14.3 | menjalankan eksperimen |
| PowerShell | 5.1 bawaan Windows | 5.1 | skrip `scripts/*.ps1` |
| Maven | 3.9.x | 3.9.16 portabel | opsional |

**Maven tidak perlu dipasang.** Salinan portabel diletakkan di
`tools/apache-maven-3.9.16/` (di-gitignore, tiap pengembang menyalin sendiri).

**Sumber daya:** RAM bebas ≥ 6 GB, disk ≥ 10 GB, **port 80 harus bebas**.

> Skrip `scripts/*.ps1` ditulis untuk PowerShell 5.1 Windows dan **belum
> diverifikasi** pada PowerShell Core di Linux/macOS. Langkah Docker dan
> Maven-nya sendiri lintas-platform.

---

## Langkah 0 — Pastikan port 80 bebas

Penyebab kegagalan nomor satu, dan paling membingungkan kalau tidak diperiksa
lebih dulu.

```powershell
netstat -ano | Select-String ":80\s"
```

Tidak boleh ada `LISTENING` selain milik Docker. Kalau ada (sering: Apache di
WSL, IIS, Skype), hentikan:

```bash
sudo service apache2 stop
```

> **Aturan proyek: selalu `http://127.0.0.1`, jangan pernah `localhost`.**
> Windows meresolusi `localhost` ke IPv6 `::1` lebih dulu; kalau ada server lain
> di sana, seluruh `/openmrs/...` balas 404 sementara modulnya baik-baik saja.

---

## Langkah 1 — Klon repositori penelitian

```bash
git clone https://github.com/stephenprasetyachrismawan/openmrs-tfidf-ngram.git
cd openmrs-tfidf-ngram
```

**Berhasil kalau:** `ls` menunjukkan `backend/`, `frontend/`, `riset/`, `docs/`,
`scripts/`, `article/`, `tugas/`, dan `CLAUDE.md`.

---

## Langkah 2 — Klon stack Docker OpenMRS

Stack OpenMRS **bukan bagian repo ini** — ia klon hulu dengan `.git` sendiri,
sengaja di-gitignore.

```bash
git clone https://github.com/openmrs/openmrs-distro-referenceapplication.git
cd openmrs-distro-referenceapplication
git checkout a09ff7a0136dee61f3d2281e8a7bd26b175858c9
cd ..
```

Commit itu versi yang sudah diverifikasi jalan untuk proyek ini.

**Dua syarat yang tidak boleh dilanggar:**

1. Nama folder **persis** `openmrs-distro-referenceapplication` — Docker Compose
   mengambil nama project dari nama folder.
2. Sejajar dengan repo ini:

```
C:\src\
  +-- openmrs-tfidf-ngram\                    <- repo ini
  +-- openmrs-distro-referenceapplication\    <- stack Docker
```

**Berhasil kalau:** folder itu berisi `docker-compose.yml` dan
`docker-compose.override.yml`.

---

## Langkah 3 — Nyalakan stack

```powershell
cd openmrs-distro-referenceapplication
docker compose up -d
cd ..
```

> **JANGAN pakai `-p <nama-lain>`.** Itu membuat stack duplikat kedua yang
> memakan port dan RAM tanpa kelihatan.

**Berhasil kalau:**

```powershell
docker ps --format "{{.Names}} | {{.Status}}"
```

menunjukkan **empat** kontainer `Up`:

```
openmrs-distro-referenceapplication-gateway-1   | Up
openmrs-distro-referenceapplication-frontend-1  | Up (healthy)
openmrs-distro-referenceapplication-backend-1   | Up (healthy)
openmrs-distro-referenceapplication-db-1        | Up (healthy)
```

**Berapa lama?** Penyalaan pertama menjalankan migrasi Liquibase dari database
kosong: **5–10 menit**. Berikutnya 1–2 menit. Status `health: starting` itu
normal — tunggu.

Pantau:

```powershell
docker compose logs -f backend
```

Siap kalau ini balas `200`:

```powershell
curl.exe -s -o NUL -w "%{http_code}" http://127.0.0.1/openmrs/ws/rest/v1/session
```

Buka `http://127.0.0.1/openmrs/` — kredensial demo `admin` / `Admin123`.

---

## Langkah 4 — Bangun modul backend

```powershell
cd backend\openmrs-module-tfidf-search
..\..\tools\apache-maven-3.9.16\bin\mvn.cmd clean package
cd ..\..
```

**Berhasil kalau:**
- diakhiri `BUILD SUCCESS`
- `Tests run: 47, Failures: 0, Errors: 0, Skipped: 0`
- `omod/target/unifiedsearch-omod-1.0.0-SNAPSHOT.omod` ada (± 94 KB)

**Berapa lama?** ± 13–15 detik setelah dependensi terunduh. Unduhan pertama bisa
beberapa menit.

> **Jangan naikkan target bytecode.** Modul dikompilasi JDK 17 tapi menargetkan
> bytecode Java 8 lewat `--release 8`, dijalankan di JRE 21 dalam kontainer.
> Ketiganya kompatibel; menaikkan target merusaknya.

---

## Langkah 5 — Pasang modul backend

```powershell
.\scripts\pasang-modul.ps1
```

Skrip ini: build `.omod` → salin ke kontainer → **samakan kepemilikan berkas** →
**periksa lib-cache bisa ditulis** → restart backend → tunggu sehat.

Kalau sudah build di langkah 4:

```powershell
.\scripts\pasang-modul.ps1 -SkipBuild -TimeoutSeconds 300
```

**Berhasil kalau:**

1. Skrip mencetak `==> Selesai`
2. Di `http://127.0.0.1/openmrs/admin/modules/module.list` ada **"Pencarian
   Terpadu"** berstatus *started*
3. Baris pembangunan indeks muncul:

```powershell
docker exec openmrs-distro-referenceapplication-backend-1 `
  sh -c "grep -i 'unified search index' /openmrs/data/openmrs.log"
```

```
WARN - IndexBuilder.build(151) |...| Unified search index build finished in
2076 ms (8045 documents, 35914 surface forms, 17 indices)
```

> Baris ini sengaja pada level `WARN`, bukan `INFO` — konfigurasi log distro
> mengunci `org.openmrs` ke `WARN`, jadi pada `INFO` baris ini tak akan terlihat.

---

## Langkah 6 — Bangun & pasang antarmuka ESM

```powershell
.\scripts\pasang-esm.ps1
```

Skrip ini: `npm ci` → `npm run build` → salin ke kontainer frontend →
**menyisipkan satu kunci** ke `importmap.json` yang sudah ada (bukan menimpanya).

**Berapa lama?**

| Tahap | Waktu |
|---|---|
| `npm ci` dari kosong (1.505 paket) | ± 2 menit |
| `npm run build` pertama | ± 48 detik |
| `npm run build` berikutnya (cache rspack) | ± 10 detik |

**Berhasil kalau:** `dist/openmrs-esm-unified-search-app.js` dan
`dist/routes.json` ada, dan skrip mencetak entri importmap dengan nama direktori
**bertanggal-jam baru**.

> Peringatan `EBADENGINE`, `deprecated`, dan ukuran aset >244 KiB itu **jinak** —
> sudah diverifikasi berkali-kali tidak menghalangi build.

> **Nama direktori harus baru setiap pemasangan.** Kalau dipakai ulang, peramban
> menyajikan versi lama dari cache selama satu tahun. Skrip sudah menanganinya.

---

## Langkah 7 — Verifikasi menyeluruh

```powershell
.\scripts\verify-openmrs.ps1
```

**Berhasil kalau** semua baris `HTTP 200`, ditutup
`Determinisme C2: OK (badan identik, SHA-256 ...)` dan baris latensi.

---

## Langkah 8 — Buka di peramban

Semua alamat `http://127.0.0.1`, bukan `localhost`.

| Halaman | Alamat |
|---|---|
| Pencarian Terpadu (ESM) | `/openmrs/spa/unified-search` |
| Perbandingan Pencarian | `/openmrs/spa/perbandingan-pencarian` |
| Pengujian Ablasi | `/openmrs/spa/pengujian-ablasi` |
| Antarmuka lama (JSP) | `/openmrs/module/unifiedsearch/pencarianTerpadu.form` |

Ketiga halaman ESM juga muncul di **App Menu** pada bilah atas.

### Uji terima

Ketik `diabete melitus` di halaman Pencarian Terpadu, mode `e3`. **Diabetes
mellitus** harus muncul di peringkat 1.

Lalu coba yang ini — ia memperlihatkan seluruh inti penelitiannya dalam satu
layar:

| Kueri | `b0` | `b1` | `e1` | `e3` |
|---|---|---|---|---|
| `Diabetes mellitus` (ejaan benar) | ✅ | ✅ | ✅ | ✅ |
| `diabete melitus` (salah ketik) | ❌ kosong | ❌ kosong | ✅ | ✅ |

---

## Antarmuka REST

Basis: `http://127.0.0.1/openmrs/ws/rest/v1/unifiedsearch`

### `GET /unifiedsearch` — pencarian

| Parameter | Wajib | Bawaan | Keterangan |
|---|---|---|---|
| `q` | ya | — | teks yang dicari |
| `mode` | tidak | `e3` | `b0`, `b1`, `e1`, `e3` |
| `limit` | tidak | `10` | jumlah hasil maksimum |
| `entitas` | tidak | semua | batasi ke satu jenis data |

```bash
curl -u admin:Admin123 \
  "http://127.0.0.1/openmrs/ws/rest/v1/unifiedsearch?q=diabete%20melitus&mode=e3"
```

### `GET /unifiedsearch/saran` — saran ketik

| Parameter | Wajib | Bawaan |
|---|---|---|
| `q` | ya | — |
| `limit` | tidak | `6` |

Hasil `pasien`/`hasillab`/`kondisi` disaring privilese `View Patients`.

### `GET /unifiedsearch/eval` — evaluasi

| Parameter | Wajib | Bawaan |
|---|---|---|
| `mode` | tidak | `e3` |

Menjalankan evaluasi atas 100 kueri dev, mengembalikan P@1, P@5, R@10, MRR, MAP,
nDCG@10, dan proporsi kueri tanpa hasil — plus `gold_sha256` supaya standar emas
bisa dicocokkan.

**Angka rujukan** (8 entitas): `e3` ≈ 0,737 · `e1` ≈ 0,738 · `b0` ≈ 0,561

---

## Perintah harian

```powershell
# --- Stack ---------------------------------------------------------------
cd openmrs-distro-referenceapplication
docker compose up -d                  # nyalakan
docker compose ps                     # status
docker compose logs -f backend        # pantau log
docker compose restart backend        # muat ulang indeks
docker compose down                   # matikan (data TETAP ada)
# docker compose down -v              # HAPUS DATA — jangan, kecuali sengaja
cd ..

# --- Modul backend -------------------------------------------------------
cd backend\openmrs-module-tfidf-search
..\..\tools\apache-maven-3.9.16\bin\mvn.cmd test    # 47 uji, ± 10 detik
cd ..\..
.\scripts\pasang-modul.ps1                          # build + pasang + restart

# --- Antarmuka ESM -------------------------------------------------------
cd frontend\esm-unified-search
npm run build ; npm run lint ; npm run typescript ; npm test
cd ..\..
.\scripts\pasang-esm.ps1 -SkipInstall -SkipBuild

# --- Verifikasi ----------------------------------------------------------
.\scripts\verify-openmrs.ps1
```

### Akses basis data

```
host       127.0.0.1  (dari dalam jaringan Docker: db)
database   openmrs
pengguna   openmrs / openmrs
root       root / openmrs
```

Port 3306 **tidak** dipetakan ke host — akses lewat `docker exec`:

```powershell
docker exec openmrs-distro-referenceapplication-db-1 `
  mysql -uroot -popenmrs -N -B -e "SELECT COUNT(*) FROM openmrs.concept;"
```

---

Kalau ada yang gagal, lanjut ke **[Penanganan Galat](Penanganan-Galat)**.
