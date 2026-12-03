# Project Context Rules — edit-berkas

Setiap sesi AI/Antigravity baru yang membuka repositori **`edit-berkas`** wajib membaca dokumen konteks berikut terlebih dahulu sebelum membuat keputusan arsitektur atau perubahan kode besar:

1. `HANDOFF.md` — status terbaru project, keputusan arsitektur, WIP, langkah berikutnya, dan perintah build/run/test.
2. `docs/CONTEXT_INDEX.md` — tautan folder Google Drive `Antigravity-Context/edit-berkas/` (`1WzZrIdj0gjzQ8XEoaJdrfpT28VdoiY6p`) dan indeks seluruh file referensi PDF/Office.
3. `docs/context/` — ringkasan teks/Markdown/JSON dari dokumen referensi (baca dari sini terlebih dahulu sebelum mengunduh ulang PDF dari Drive).
4. `docs/plans/` — rencana implementasi dan desain fitur aktif.

## Aturan Hybrid Backup & Hygiene

- **GitHub vs Google Drive**: Simpan kode, rencana, dan ringkasan teks di Git; unggah file referensi PDF/Office berukuran besar (> 5 MB) ke Google Drive `Antigravity-Context/edit-berkas/`.
- **Folder Lokal Mentah**: Simpan salinan lokal file referensi mentah hanya di `context-local/` (diabaikan oleh `.gitignore`).
- **Larangan Secret**: Jangan pernah melakukan commit terhadap `.env`, kunci privat (`*.pem`, `*.key`), token, atau file kredensial (`*credentials*.json`, `*service-account*.json`).
- **Pembaruan Berkala**: Saat menyelesaikan milestone atau menyiapkan handoff akun/perangkat, perbarui `HANDOFF.md`, `docs/CONTEXT_INDEX.md`, dan ringkasan di `docs/context/` menggunakan skill `project-backup-handoff`.
