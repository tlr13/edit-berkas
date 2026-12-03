# Context Index — edit-berkas

Dokumen ini mencatat lokasi folder dan daftar dokumen referensi (PDF/Office/biner besar) milik project **`edit-berkas`** yang disimpan di Google Drive, beserta tautan ke ringkasan teks ringannya di `docs/context/`.

## Lokasi Folder Google Drive

| Level | Nama Folder | Google Drive Folder ID | URL |
| :--- | :--- | :--- | :--- |
| Root | `Antigravity-Context` | `1EhXWBt35Zj_XA_t1HlVfU96jJbVlHBC-` | https://drive.google.com/drive/folders/1EhXWBt35Zj_XA_t1HlVfU96jJbVlHBC- |
| Project | `Antigravity-Context/edit-berkas` | `1WzZrIdj0gjzQ8XEoaJdrfpT28VdoiY6p` | https://drive.google.com/drive/folders/1WzZrIdj0gjzQ8XEoaJdrfpT28VdoiY6p |

---

## Daftar File Referensi (PDF / Office)

*Belum ada file referensi yang diunggah ke folder `Antigravity-Context/edit-berkas/`.*

| Nama File | Tipe | Google Drive File ID | Google Drive URL | Ringkasan Lokal (`docs/context/`) | Peran / Ringkasan Singkat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *(kosong)* | — | — | — | — | Tambahkan baris baru setiap kali mengunggah dokumen referensi ke folder Drive di atas. |

---

## Aturan Pengelolaan Dokumen Referensi

1. **Jangan commit PDF/Office besar (> 5 MB) ke Git.** Simpan salinan kerja lokal sementara di folder `context-local/` (sudah diabaikan oleh `.gitignore`).
2. **Unggah file referensi baru** ke folder Google Drive `Antigravity-Context/edit-berkas/` (`1WzZrIdj0gjzQ8XEoaJdrfpT28VdoiY6p`).
3. **Catat metadata** (nama file, tipe, Drive File ID, URL, dan peran) pada tabel di atas.
4. **Simpan ringkasan teks/Markdown/JSON** berisi aturan kunci, skema, atau spesifikasi penting ke direktori `docs/context/` agar sesi Antigravity berikutnya dapat langsung membacanya dari Git.
5. **Berbagi saat pindah akun**: Jangan memperluas izin folder menjadi publik (`--type anyone`). Jika berpindah akun Antigravity, bagikan folder `Antigravity-Context` secara eksplisit hanya ke alamat email akun tujuan.
