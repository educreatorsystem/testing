# Dashboard Digital SK Sungai Tiram 2027 — PWA Demo

Versi PWA berasaskan **data dummy**, disediakan daripada konsep dashboard HTML asal. Aplikasi ini *tidak* memerlukan React, CDN, pangkalan data, atau pelayan backend. Kesemua 14 modul mempunyai halaman sendiri dan tersedia untuk demonstrasi. **Jangan gunakan rekod individu sebenar pada penerbitan GitHub awam.**

## Fail yang perlu dimuat naik ke GitHub

Muat naik semua kandungan folder ini ke **root** repositori (jangan masukkan zip sahaja):

```text
index.html
styles.css
app.js
seed.json
manifest.webmanifest
sw.js
.nojekyll
assets/
  icon-192.png
  icon-512.png
  icon-maskable-512.png
  apple-touch-icon.png
```

`README.md` boleh turut dimuat naik; `make_seed.py`, `_seed_object.js` dan `seed-source.json` ialah fail kerja pembangunan sahaja, **tidak perlu dimuat naik**.

## Cara terbitkan di GitHub Pages

1. Log masuk GitHub > **New repository**. Contoh nama: `skst-dashboard-2027`. Pilih public jika mahu akses umum (hanya data dummy).
2. Pilih **Add file > Upload files**, seret **semua fail dan folder** daripada pakej ini (kecuali fail kerja pembangunan), kemudian **Commit changes**. Pastikan `index.html` berada pada root repo.
3. Buka **Settings > Pages**. Dalam **Build and deployment**, pilih **Deploy from a branch**, **Branch: main**, **Folder: /(root)** dan **Save**.
4. Setelah GitHub Pages berjaya diterbitkan, buka: `https://NAMA-USERNAME.github.io/NAMA-REPOSITORI/`.
5. Pada Chrome/Android, pilih **Install app** / **Add to Home screen**. Pada iPhone, gunakan Safari > Share > **Add to Home Screen**. Pada komputer Chrome, klik ikon install di bar alamat jika tersedia.
6. Untuk menguji offline, buka aplikasi **sekali ketika online**, kemudian matikan internet, muat semula dan cuba modul. Cache PWA dan `localStorage` berfungsi pada origin/scope GitHub Pages yang sama.

> Nota: PWA memerlukan HTTPS (`github.io` sudah menyediakan HTTPS) atau `localhost`. Membuka fail HTML terus melalui `file://` tidak menyokong `fetch()` seed data atau service worker. Penggunaan GitHub Pages adalah kaedah yang disyorkan.

## Kandungan demonstrasi

- **642 murid dummy**, **48 guru dummy**, **24 kelas**. Sepuluh nama murid dan lapan nama guru dikekalkan daripada data contoh dalam fail asal; selebihnya ialah label `MURID DEMO` / `GURU DEMO`.
- Dashboard statistik dikira daripada rekod yang boleh diedit; graf kehadiran bulanan dan peratus mata pelajaran kekal berasaskan siri contoh.
- Murid: tambah/edit/padam/cari/tapis/eksport CSV.
- Guru: tambah/edit/padam/cari/tapis/eksport CSV.
- Akademik: analisis subjek contoh yang boleh dipinda.
- HEM: tukar status hadir/tidak hadir dan lihat peratus kelas.
- Kokurikulum: tambah/edit/padam komponen dan kadar kehadiran contoh.
- PBD: ubah tahap penguasaan TP1–TP6 per murid dan pantau graf.
- PAJSK: markah simulasi per murid dan kategori **bukan rasmi**.
- Analisis: graf kehadiran, PAJSK, PBD dan mata pelajaran contoh.
- Takwim: tambah/edit/padam aktiviti, butiran dan eksport CSV.
- Pengumuman: tambah/edit/padam hebahan contoh.
- Pusat Dokumen & Pautan Sistem: simpan, buka dan padam pautan (bukan muat naik fail sebenar).
- Tetapan: tema, bunyi, backup JSON, import JSON, reset data dummy.
- Carousel 3D dan paparan 14 kad, carian menu, sokongan telefon dan skrin besar, mod offline.

## Perkara yang perlu difahami

- **Tiada Google Sheets atau Google Apps Script** disambungkan lagi. `localStorage` ialah simpanan setempat dalam pelayar/peranti pengguna. Pengubahsuaian pada telefon A **tidak** dipaparkan pada telefon B.
- Semua rekod adalah **simulasi**. Takwim, guru, murid, kehadiran, markah PAJSK dan PBD bukan data rasmi sekolah.
- Tiada log masuk, kawalan akses, penyimpanan awan atau kaunter pelawat berpusat.
- Mengosongkan data pelayar, menggunakan mod Incognito atau menukar domain boleh menghilangkan pindaan. Gunakan **Eksport Sandaran JSON** untuk menyimpan perubahan, kemudian **Import** apabila perlu.
- Fail PWA tersedia offline selepas semua fail aplikasi berjaya dicache. Pautan luar (Google Drive / portal KPM / sistem sekolah) tetap memerlukan internet.
- Ikon aplikasi dalam folder `assets` ialah ikon **SKST Digital** tersuai, bukan lambang rasmi sekolah. Jika mahu gunakan lencana sekolah rasmi sebagai ikon, gantikan fail ikon tersebut dengan imej yang sesuai dengan saiz yang sama.
- Jika mengubah JS/CSS untuk diterbitkan semula, **naikkan versi `CACHE` dalam `sw.js`** bagi mengemas kini cache pada peranti yang sudah memasang PWA.

## Ujian sebelum digunakan

1. Buka `Dashboard Utama` — sepatutnya terdapat 642 murid dan 48 guru.
2. Buka `Pengurusan Murid`, cari `MURID DEMO`, tambah satu murid, edit murid, dan cuba eksport CSV.
3. Buka `HEM`, ubah satu status kehadiran; bilangan hadir dan peratus perlu berubah.
4. Buka `PBD`, edit TP murid; graf taburan berubah.
5. Buka `Takwim`, tambah aktiviti; kembali ke dashboard dan perhatikan senarai aktiviti.
6. Buka `Tetapan`, eksport JSON, muat semula halaman, kemudian import fail sandaran.
7. Uji dari menu **Pasang PWA** dan mod luar talian.

## Uji secara tempatan

Jalankan di folder pakej:

```bash
python -m http.server 8000
```

Kemudian buka `http://localhost:8000/` dalam Chrome.

**Dibangunkan untuk demonstrasi Educreator System — SK Sungai Tiram, 2027.**
