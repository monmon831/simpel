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

## Cara Kerja Sistem

1. Pengguna mengisi formulir laporan.
2. Data dikirim ke Google Apps Script.
3. Sistem akan:
   - Mengunggah gambar ke Google Drive.
   - Menyimpan data ke Google Sheets.
   - Membuat atau memperbarui dokumen laporan harian di Google Docs.
4. Pengguna dapat mengunduh laporan dalam format Microsoft Word (.docx).

---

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
4. **Deploy → New deployment → Web app**, akses "Anyone", salin URL yang
   dihasilkan.

### 2. Frontend (form)
```javascript
const APPS_SCRIPT_URL = "YOUR_APPS_SCRIPT_URL";
```

Isi dengan URL Web App Google Apps Script yang telah dideploy.

---

## Catatan Keamanan

Repository ini tidak menyertakan informasi sensitif seperti:

- ID Google Spreadsheet
- ID Google Drive Folder
- ID Template Google Docs
- URL Deployment Google Apps Script
- API Key
- Token maupun kredensial lainnya

Seluruh konfigurasi tersebut telah diganti menggunakan placeholder.

---

## Tampilan SIstem
<img width="403" height="773" alt="image" src="https://github.com/user-attachments/assets/6d1846ea-bb13-4763-a9a5-696e5b99eff5" />

---

## Lisensi

Lihat [LICENSE](LICENSE).
