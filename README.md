# Koreksi LJK

Aplikasi web untuk mengoreksi Lembar Jawaban Komputer (LJK) lewat foto HP. Guru memotret LJK, aplikasi membaca huruf di 40 kotak jawaban pilihan ganda, mencocokkannya dengan kunci, lalu menghitung nilai. Semua proses berjalan di browser HP tanpa AI dan tanpa server. Foto tidak dikirim ke mana pun.

Dibuat untuk LJK SMK Diponegoro Tumpang: 40 kotak jawaban (8 kolom x 5 baris) yang diisi huruf A sampai E, ditambah bagian essay bertitik-titik.

## Fitur

- Memotret atau memilih banyak foto sekaligus dari galeri.
- Mendeteksi 40 kotak jawaban walaupun foto miring, terkena bayangan, atau terputar.
- Membaca huruf besar maupun kecil sebagai huruf yang sama.
- Menandai jawaban yang diragukan dengan `?`. Guru mengeceknya satu per satu lewat tombol "Cek jawaban yang ragu".
- Belajar dari koreksi guru: huruf yang diperbaiki dipakai untuk mengenali tulisan yang sama berikutnya.
- Bagian essay: potongan foto ditampilkan dan bisa diperbesar, guru memberi skor.
- Bobot pilihan ganda dan essay bisa diatur (misalnya 60:40).
- Rekap kelas: nilai tiap siswa, rata-rata, tertinggi, terendah, dan soal yang paling banyak salah.
- Salin rekap ke Excel atau Google Sheets, atau kirim otomatis ke Google Sheets (opsional).

## Cara memakai

1. **Kunci.** Ketik kunci jawaban berurutan (contoh `CADBEBDAEC...`) atau ketuk kotak satu per satu. Isi jumlah soal pilihan ganda (LJK berisi 40 kotak, isi sesuai jumlah soal yang dipakai), jumlah essay, skor maksimal tiap essay, dan bobot.
2. **Pindai.** Foto LJK dari atas dengan cahaya merata, atau pilih beberapa foto dari galeri. Seluruh 40 kotak harus masuk foto.
3. **Koreksi.** Periksa jawaban bertanda `?`, isi nama dan nomor peserta, beri skor essay, lalu tekan "Selesai, simpan".
4. **Rekap.** Lihat hasil kelas, salin ke Excel, atau kirim ke Google Sheets.

### Tips foto yang baik

- Letakkan LJK di meja rata. Foto dari atas, dengan tulisan JAWABAN di bagian atas foto.
- Hindari bayangan tangan atau HP di atas kotak.
- Satu foto untuk satu LJK, halaman yang berisi kotak jawaban.
- Siswa menulis huruf kapital, satu huruf per kotak, tidak menyentuh garis kotak. Kalau mengganti jawaban, coret total lalu tulis ulang.

## Memasang di GitHub Pages

1. Buat repository baru di GitHub, misalnya `koreksi-ljk` (public).
2. Unggah `index.html` ke repository itu.
3. Buka Settings, lalu Pages. Source: Deploy from a branch. Branch: `main`, folder `/ (root)`. Simpan.
4. Tunggu 1 sampai 2 menit. Alamatnya: `https://NAMAUSER.github.io/koreksi-ljk/`

Aplikasi ini satu berkas HTML. Tidak ada proses build atau dependensi yang perlu dipasang.

## Menyambungkan ke Google Sheets (opsional)

1. Buat Google Sheet baru.
2. Extensions, lalu Apps Script. Tempel isi `Code.gs`, lalu ganti `GANTI-KATA-SANDI` di baris pertama dengan kata sandi pilihan Anda.
3. Deploy, lalu New deployment, tipe Web app. Execute as: **Me**. Who has access: **Anyone**. Izinkan akses saat diminta.
4. Salin Web app URL (berakhiran `/exec`).
5. Di aplikasi, tab Kunci, bagian Google Sheets: tempel URL dan isi kata sandi yang sama, lalu tekan "Tes sambungan".

Setiap kali guru menekan "Selesai, simpan", satu baris masuk ke sheet `Hasil` (nama, nomor peserta, benar, salah, kosong, nilai PG, nilai essay, nilai akhir, skor tiap essay, jawaban 1 sampai 40). Kunci jawaban masuk ke sheet `Kunci`. Mengirim ulang LJK yang sama memperbarui barisnya, tidak menggandakan. Tombol "Kirim ke Sheet" di tab Rekap mengirim ulang LJK yang gagal terkirim karena sinyal.

Jika `Code.gs` diubah, buat New deployment lagi supaya perubahan berlaku.

## Akurasi dan batasan

- Pengenal huruf adalah model kecil (SVM) yang dilatih dari 224 huruf tulisan tangan siswa. Diuji pada tulisan yang tidak ikut melatih, akurasinya sekitar 90 sampai 92%. Sekitar 23% huruf ditandai `?`, dan sekitar 94% kesalahan ikut tertandai. Sekitar 1 dari 200 huruf salah lolos tanpa tanda.
- Kesalahan paling sering: huruf E yang ditulis seperti "Є" terbaca C, dan B terbaca D.
- Untuk ujian resmi, cek jawaban bertanda `?` dan simpan LJK fisik sampai nilai final.
- Essay tidak dibaca otomatis. Tulisan tangan panjang tidak bisa dibaca dengan andal tanpa AI, jadi guru memberi skor sambil melihat potongan foto.
- Nama dan nomor peserta tidak dibaca otomatis. Guru mengetiknya.
- Dibuat untuk tata letak LJK SMK Diponegoro Tumpang. LJK dengan tata letak lain perlu penyesuaian.
- Belum diuji luas di berbagai HP. Uji dulu dengan beberapa LJK sebelum dipakai satu kelas.

## Privasi

- Foto diproses di browser dan tidak diunggah. Foto tidak disimpan setelah halaman ditutup.
- Pengaturan, kunci jawaban, dan rekap tersimpan di browser (localStorage) perangkat itu saja.
- Jika Google Sheets dipakai, hanya teks hasil (nama, nomor peserta, jawaban, nilai) yang dikirim ke Sheet milik Anda.
- Siapa pun yang tahu URL Web app dan kata sandinya bisa menulis ke Sheet Anda. Jangan menaruh keduanya di dalam berkas yang diunggah ke GitHub.

## Cara kerja singkat

1. Foto diperkecil dan diubah ke hitam-putih adaptif.
2. Bingkai kotak dicari lewat analisis komponen terhubung, lalu 8 kolom x 5 baris disusun dan dipetakan dengan transformasi perspektif. Foto yang terbalik atau terputar diperbaiki otomatis.
3. Tiap kotak dipotong, garis bingkai dibuang, lalu bentuk hurufnya dikenali dengan PCA dan SVM.
4. Huruf yang kurang meyakinkan ditandai untuk dicek guru.

## Berkas

| Berkas | Fungsi |
| --- | --- |
| `index.html` | Seluruh aplikasi (HTML, CSS, JavaScript, dan model huruf) |
| `Code.gs` | Skrip Google Apps Script untuk menerima data ke Google Sheets |
| `PANDUAN.md` | Panduan pemasangan singkat |
