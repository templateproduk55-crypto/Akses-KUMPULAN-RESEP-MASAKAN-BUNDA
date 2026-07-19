# Kumpulan Resep Masakan Bunda

Halaman statis (HTML/CSS/JS murni, tanpa build tool) berisi 84 e-book resep masakan, kue, MPASI, dan minuman, tampil dalam kartu bergaya emas-hijau lengkap dengan fitur pencarian judul. Desain mengikuti template yang sama dengan situs "Kumpulan E-Book Self Improvement & Panduan Bisnis".

## Isi folder ini

- `index.html` → halaman utamanya (satu file saja, semua CSS & JS sudah menyatu di dalamnya).
- `.nojekyll` → file kosong wajib ada, supaya GitHub Pages **tidak** memproses situs lewat Jekyll (kalau file ini tidak ada, yang muncul cuma judul repo + garis polos, bukan halaman aslinya).

## Cara upload ke GitHub Pages

1. Buka atau buat repository GitHub untuk situs ini.
2. Klik **Add file → Upload files**.
3. Upload **kedua file ini sekaligus**: `index.html` dan `.nojekyll`, pastikan keduanya masuk ke **root** repo (bukan di dalam folder apa pun).
4. Klik **Commit changes**.
5. Buka **Settings → Pages**.
6. Di **Build and deployment → Source**, pilih **Deploy from a branch**.
7. Pilih branch `main` (atau `master`) dan folder `/ (root)`, lalu **Save**.
8. Tunggu 1-2 menit, buka URL situsnya (`https://username.github.io/nama-repo/`) dan lakukan hard refresh (Ctrl+Shift+R di desktop / tutup-buka tab di HP) supaya tidak kena cache versi lama.

## Catatan

- Nama file harus persis `index.html` (huruf kecil semua).
- Kalau mau menambah/mengubah daftar resep, edit ulang bagian data di `index.html`, lalu upload lagi menimpa file lama.
- Item terakhir ("Bonus meal prepare") mengarah ke folder Google Drive, bukan file tunggal — tombolnya tetap berfungsi membuka folder tersebut di tab baru.
