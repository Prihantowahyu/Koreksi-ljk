# Koreksi LJK: pasang di GitHub dan sambungkan ke Google Sheets

## A. Pasang aplikasi di GitHub Pages
1. Buat repository baru di GitHub, misalnya `koreksi-ljk` (public).
2. Klik Add file, lalu Upload files, unggah `index.html`, lalu Commit.
3. Buka Settings, lalu Pages. Source: Deploy from a branch. Branch: `main`, folder `/ (root)`. Save.
4. Tunggu 1-2 menit. Alamat aplikasi: `https://NAMAUSER.github.io/koreksi-ljk/`
5. Buka alamat itu di HP guru. Kamera berfungsi karena GitHub Pages memakai HTTPS.

## B. Sambungkan ke Google Sheets (opsional)
1. Buat Google Sheet baru (sheets.new).
2. Menu Extensions, lalu Apps Script. Hapus isi `Code.gs`, tempel isi berkas `Code.gs` dari paket ini.
3. Ganti `GANTI-KATA-SANDI` di baris pertama dengan kata sandi pilihan Anda. Simpan (ikon disket).
4. Klik Deploy, lalu New deployment. Klik ikon roda gigi dan pilih Web app.
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Klik Deploy dan izinkan akses saat diminta (Advanced, lalu Go to project, lalu Allow).
6. Salin **Web app URL** (berakhiran `/exec`).
7. Di aplikasi, tab 1 Kunci, bagian Google Sheets: tempel URL dan isi kata sandi yang sama. Tekan **Tes sambungan**. Harus muncul "Tersambung".

Setelah itu, setiap tombol "Selesai, simpan" di tab Koreksi mengirim satu baris ke sheet `Hasil`. Kunci jawaban masuk ke sheet `Kunci`. Di tab Rekap, tombol "Kirim ke Sheet" mengirim LJK yang tadi gagal terkirim karena sinyal. Mengirim ulang LJK yang sama memperbarui barisnya, tidak menggandakan.

Jika skrip diubah, buat New deployment lagi (atau Manage deployments, lalu Edit, lalu New version) supaya perubahan berlaku.

## Catatan keamanan
- Nama dan nilai siswa tersimpan di Google Sheet milik Anda. Bagikan sheet hanya ke guru yang berhak.
- Siapa pun yang tahu URL Web app **dan** kata sandi bisa menulis ke sheet. Jangan unggah URL dan kata sandi ke GitHub. Isi keduanya hanya di aplikasi di HP guru.
- Foto LJK tidak pernah dikirim ke mana pun. Hanya teks hasil (nama, jawaban, nilai) yang dikirim.
