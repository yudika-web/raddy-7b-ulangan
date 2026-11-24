# Ruang Kuis — GitHub Pages

Folder ini hanya berisi antarmuka siswa. Soal dimuat melalui API Apps Script setelah PIN diverifikasi. Tidak ada kunci jawaban, bank soal, PIN, ID spreadsheet, atau hasil siswa pada file publik.

1. Guru memperbarui Apps Script dengan `Code.gs` versi API v2 dari paket privat.
2. Perbarui deployment yang sama (New version, Execute as Me, access Anyone). URL `/exec` lama sudah diisi di `config.js`; ganti hanya jika URL berubah.
3. Buat repository GitHub baru, misalnya `ruang-kuis-7b`, unggah `index.html`, `config.js`, dan `.nojekyll` langsung di root branch `main`.
4. Settings → Pages → Deploy from a branch → main → / (root) → Save. Buka alamat Pages yang tampil.
5. Uji dari HP memakai Chrome biasa. Login dengan PIN guru; jangan mengirim jawaban percobaan pada ujian nyata karena satu pengiriman per mapel.

Jika API tidak bisa dihubungi, pastikan URL `/exec` benar, deployment publik (Anyone, bukan Anyone with Google account), dan `Code.gs` baru sudah dideploy. Browser menggunakan POST tanpa kredensial Google dan menunggu konfirmasi server. Tidak menggunakan no-cors.
