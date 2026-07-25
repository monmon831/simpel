# SIMPEL — Sistem Input Media Publikasi Elektronik Lapas

Aplikasi web sederhana untuk membantu petugas humas Lapas Kelas IIB Pasir
Pangarayan mencatat publikasi media sosial harian, menyimpannya otomatis ke
Google Sheets, dan menghasilkan laporan harian (.docx) melalui Google Docs —
tanpa rekap manual.

Dikembangkan sebagai proyek inovasi peserta MagangHub Kemnaker,
Divisi Pengelola Fasilitas Umum, Lapas Kelas IIB Pasir Pangarayan (2025/2026).

## Arsitektur

| Komponen | Fungsi |
|---|---|
| `web/index.html` | Form input (HTML/CSS/JS) yang dibuka petugas di browser |
| `apps-script/Code.gs` | Backend (Google Apps Script) — proses data, upload gambar, generate laporan |
| Google Sheets | Basis data rekap publikasi harian |
| Google Docs | Template laporan harian |
| Google Drive | Penyimpanan gambar dokumentasi & file laporan `.docx` |

Alur: **Form web → HTTP POST (JSON) → Apps Script → Sheets + Drive + Docs → respons ke user**.

## Setup

### 1. Backend (Google Apps Script)
1. Buat Google Sheet, Google Docs template (berisi placeholder `{{TANGGAL}}`,
   `{{HARI}}`, `{{ISI_LAPORAN}}`, dan bagian berjudul `DOKUMENTASI`), dan
   Folder Drive tujuan.
2. Buka [script.google.com](https://script.google.com), buat proyek baru,
   tempel isi `apps-script/Code.gs`.
3. Buka **Project Settings → Script Properties**, tambahkan:
   - `SPREADSHEET_ID`
   - `TEMPLATE_ID`
   - `FOLDER_ID`
   - `SHEET_NAME` (contoh: `LP Pasir Pangarayan`)
   - `SHARED_SECRET` (string acak, bisa generate lewat `Utilities.getUuid()`
     di editor Apps Script, jalankan sekali lalu salin hasilnya dari log)
4. **Deploy → New deployment → Web app**, akses "Anyone", salin URL yang
   dihasilkan.

### 2. Frontend (form)
1. Masuk ke folder `web/`.
2. Copy `config.example.js` menjadi `config.js`.
3. Isi `config.js` dengan URL deployment dan `SHARED_SECRET` dari langkah di atas.
4. Buka `index.html` di browser, atau host lewat GitHub Pages / hosting statis lain.

> `config.js` sengaja tidak ikut ter-commit (lihat `.gitignore`) supaya
> URL deployment dan secret milikmu tidak ikut terupload ke repo publik.

## Catatan Keamanan

- Semua ID (Spreadsheet, Template, Folder) diambil dari **Script Properties**,
  bukan hardcode di kode sumber.
- Endpoint `doPost` memvalidasi `SHARED_SECRET` sebelum memproses data, agar
  endpoint tidak bisa disalahgunakan orang lain meskipun URL-nya diketahui.
- Jangan commit file `config.js`, kredensial akun Google, atau dokumen
  internal yang memuat data pribadi (NIP, tanda tangan, dsb.) ke repository publik.

## Lisensi

Lihat [LICENSE](LICENSE).
