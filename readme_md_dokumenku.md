# DokumenKu — Tema Hijau Metalik

Aplikasi web manajemen dan editor dokumen modern bertema **Hijau Metalik (Metallic Green)** yang ringan, responsif, dan berjalan langsung di browser tanpa memerlukan server backend.

* **Live Demo:** [https://zlametmaulana.github.io/maulana/](https://zlametmaulana.github.io/maulana/)
* **Repositori GitHub:** [https://github.com/zlametmaulana/maulana.git](https://github.com/zlametmaulana/maulana.git)

## ✨ Fitur Utama

* **Manajemen Dokumen Lengkap**: Mendukung tampilan **Grid** dan **Daftar (List)**, pencarian *real-time*, filter kategori/folder (`Umum`, `Pekerjaan`, `Proyek`, `Panduan`), penanda **Favorit**, duplikat dokumen, dan tempat **Sampah** (pulihkan atau hapus permanen).
* **Editor Teks Kaya (*Rich Text*)**: Dilengkapi toolbar pemformatan lengkap (Undo/Redo, Bold, Italic, Underline, H1/H2/P, Kutipan, Daftar Berpoin/Bernomor, Perataan Teks, serta Hapus Format) dan penghitung kata & karakter *real-time*.
* **Penyimpanan Otomatis (`localStorage`)**: Seluruh perubahan dokumen tersimpan secara otomatis di browser pengguna tanpa perlu database eksternal.
* **Unggah File (*Drag & Drop*)**:
  * Membaca isi file teks secara otomatis (`.txt`, `.md`, `.html`, `.htm`, `.csv`, `.json`) langsung ke dalam editor.
  * Membuat kartu metadata lampiran untuk file biner (`.pdf`, `.doc`, `.docx`).
* **Ekspor & Bagikan ke GitHub**:
  * Ekspor dokumen ke format **Markdown (`.md`)**, **HTML (`.html`)**, **Teks (`.txt`)**, atau cetak langsung (*Print*).
  * Salin isi dokumen sebagai **Markdown** dalam satu klik untuk langsung ditempel ke **GitHub Gist** atau repositori GitHub.

## 🚀 Cara Menjalankan secara Lokal

1. Unduh atau *clone* repositori ini:
   ```bash
   git clone https://github.com/zlametmaulana/maulana.git
   ```
2. Masuk ke folder proyek:
   ```bash
   cd maulana
   ```
3. Buka file **`index.html`** langsung menggunakan browser favorit Anda (Chrome, Edge, Firefox, atau Safari).

## 🌐 Cara Deploy ke GitHub Pages

Jalankan perintah Git berikut dari folder proyek Anda:

```bash
git init
git add index.html README.md
git commit -m "Rilis DokumenKu - Tema Hijau Metalik"
git branch -M main
git remote add origin https://github.com/zlametmaulana/maulana.git
git push -u origin main
```

Setelah kode berhasil diunggah:
1. Buka repositori di [github.com/zlametmaulana/maulana](https://github.com/zlametmaulana/maulana).
2. Masuk ke tab **Settings** → menu **Pages**.
3. Pada bagian **Build and deployment → Source**, pilih **Deploy from a branch**.
4. Pilih branch **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
5. Tunggu 1–2 menit hingga aplikasi aktif di [https://zlametmaulana.github.io/maulana/](https://zlametmaulana.github.io/maulana/).

## 🛠️ Teknologi yang Digunakan

* **HTML5 & JavaScript (Vanilla ES6+)**
* **Tailwind CSS** (via CDN)
* **Lucide Icons**
* **Google Fonts** (`Plus Jakarta Sans` & `Inter`)
* **Web Storage API (`localStorage`)** & **FileReader API**

---
*Dibuat dengan tema Hijau Metalik.*