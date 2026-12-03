# HANDOFF — edit-berkas

## Metadata

| Field | Value |
| :--- | :--- |
| **Project Name** | `edit-berkas` |
| **Repository** | `https://github.com/tlr13/edit-berkas` |
| **Last Updated (UTC)** | `2026-12-03T07:31:30Z` |
| **Active Branch** | `main` |
| **Latest Verified Base Commit** | `f72d3fe` (`Initial commit`) |
| **Google Drive Context Folder** | [Antigravity-Context/edit-berkas](https://drive.google.com/drive/folders/1WzZrIdj0gjzQ8XEoaJdrfpT28VdoiY6p) (`1WzZrIdj0gjzQ8XEoaJdrfpT28VdoiY6p`) |

---

## Ringkasan Project & Tujuan Saat Ini

Repositori `edit-berkas` berada pada tahap awal inisialisasi. Tujuan saat ini adalah menyiapkan fondasi **hybrid backup & account handoff** (GitHub + Google Drive) agar seluruh kode, dokumentasi konteks, rencana implementasi, serta file referensi PDF/Office dapat disimpan dengan rapi, aman, dan mudah dilanjutkan dari akun atau perangkat Antigravity lainnya tanpa bergantung pada riwayat chat.

---

## Status Terakhir & Fitur yang Sudah Selesai

- [x] Inisialisasi repositori GitHub `tlr13/edit-berkas` pada branch `main` (`f72d3fe`).
- [x] Pembuatan folder Google Drive `Antigravity-Context/edit-berkas/` (ID: `1WzZrIdj0gjzQ8XEoaJdrfpT28VdoiY6p`) di dalam root folder `Antigravity-Context/` (ID: `1EhXWBt35Zj_XA_t1HlVfU96jJbVlHBC-`).
- [x] Pembuatan struktur hybrid backup & AI context:
  - `.gitignore` (blokir `.env`, kunci privat, file kredensial, dan `context-local/`).
  - `HANDOFF.md` (dokumen handoff utama).
  - `docs/CONTEXT_INDEX.md` (indeks folder & file referensi Google Drive).
  - `docs/context/` (wadah ringkasan teks/Markdown/JSON dari dokumen referensi).
  - `docs/plans/` (wadah rencana implementasi).
  - `.agent/rules/project-context.md` (aturan onboarding otomatis untuk sesi AI berikutnya).

---

## Keputusan Arsitektur & Konteks Penting

1. **Arsitektur Hybrid Backup**:
   - **GitHub (`tlr13/edit-berkas`)**: Menyimpan source code, konfigurasi non-rahasia, rencana implementasi (`docs/plans/`), ringkasan teks ringan (`docs/context/`), indeks referensi (`docs/CONTEXT_INDEX.md`), aturan agent (`.agent/rules/`), dan `HANDOFF.md`.
   - **Google Drive (`Antigravity-Context/edit-berkas/`)**: Menyimpan file referensi PDF/Office atau file biner berukuran besar (> 5 MB) agar repositori Git tetap ringan dan cepat.
2. **Keamanan & Secret Hygiene**:
   - File rahasia (`.env`, `*.pem`, `*.key`, `*credentials*.json`, `*service-account*.json`, dll.) serta salinan mentah lokal di `context-local/` diblokir oleh `.gitignore` dan tidak boleh pernah di-commit ke Git.
   - **Catatan Visibilitas Repositori**: Saat setup ini dibuat, repositori `tlr13/edit-berkas` di GitHub berstatus **Public**. Jika project akan menyimpan informasi internal atau rahasia, ubah visibilitas repositori menjadi **Private** terlebih dahulu.

---

## Pekerjaan Sedang Berjalan (WIP) & Masalah Terbuka

- **WIP**: Belum ada implementasi kode aplikasi; baru tahap bootstrap struktur hybrid backup.
- **File Referensi**: Belum ada dokumen PDF/Office yang diunggah ke folder Google Drive `Antigravity-Context/edit-berkas/`.
- **Masalah Terbuka / Catatan**:
  - Tech stack, fitur utama, dan spesifikasi teknis `edit-berkas` belum didefinisikan.
  - Visibilitas repositori GitHub saat ini `Public` — perlu konfirmasi pengguna apakah ingin diubah menjadi `Private`.

---

## Langkah Berikutnya (Next Steps)

1. Definisikan ruang lingkup fitur, kebutuhan teknis, dan tech stack `edit-berkas`, lalu dokumentasikan rencana implementasinya di `docs/plans/`.
2. Jika terdapat dokumen referensi (PDF, DOCX, XLSX, dll.), unggah ke folder Google Drive `Antigravity-Context/edit-berkas/`, catat ID/URL-nya di `docs/CONTEXT_INDEX.md`, dan buat ringkasan teks di `docs/context/`.
3. Tinjau visibilitas repositori GitHub (`Public` vs `Private`) sesuai kebutuhan keamanan project.
4. Mulai scaffolding & implementasi kode, lalu lengkapi bagian **Cara Menjalankan & Menguji** di `HANDOFF.md`.
5. Jalankan kembali skill `project-backup-handoff` secara berkala setiap selesai milestone atau sebelum berpindah akun/perangkat.

---

## Cara Menjalankan & Menguji

Belum ada aplikasi, build script, atau test suite yang terpasang pada repositori ini.

Perintah verifikasi dasar repositori saat ini:

```bash
git status --short --branch
git log -n 5 --oneline
```

*(Perbarui bagian ini dengan perintah install, dev, build, lint, dan test setelah tech stack project diinisialisasi.)*

---

## Referensi File Kunci

- `README.md` — informasi dasar repositori.
- `HANDOFF.md` — ringkasan status, arsitektur, dan panduan melanjutkan pekerjaan (dokumen ini).
- `docs/CONTEXT_INDEX.md` — katalog folder dan dokumen referensi di Google Drive.
- `docs/context/` — ringkasan teks/Markdown/JSON dari file referensi agar sesi AI tidak perlu mengunduh ulang PDF besar.
- `docs/plans/` — dokumen rencana implementasi dan desain fitur.
- `.agent/rules/project-context.md` — aturan konteks wajib bagi setiap sesi AI baru.
- `.gitignore` — aturan pencegahan commit secret dan file biner lokal (`context-local/`).
