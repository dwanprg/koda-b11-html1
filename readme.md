## MINITASK CSS

Merubah inline css menjadi external css

### Tag HTML yang Dipakai

- `<!doctype html>` : Menandakan dokumen HTML5.
- `<html>` : Tag utama pembungkus halaman (`lang="id"`).
- `<head>` : Bagian informasi halaman.
- `<meta>` : Pengaturan karakter (`UTF-8`), layar responsif (`viewport`), dan deskripsi halaman.
- `<link>` : Menghubungkan ikon tab browser (favicon) dan file CSS eksternal (`style/style.css`).
- `<title>` : Judul di tab browser.
- `<body>` : Isi utama halaman yang tampil.
- `<div>` : Pembungkus elemen untuk diberi kelas CSS (seperti `.post` pada subjudul).
- `<h1>` : Judul utama artikel dan judul halaman KBBI.
- `<h2>` : Subjudul bagian artikel.
- `<p>` : Paragraf isi artikel dan penjelasan KBBI.
- `<img>` : Menampilkan gambar artikel dan gambar di halaman KBBI.
- `<a>` : Membuat tautan/link ke halaman KBBI, sumber luar (`target="_blank"`), atau kembali ke `../index.html`.
- `<br>` : Memindah baris teks (ganti baris) di halaman KBBI.
- `<i>` : Teks miring untuk istilah asing serta pelafalan/contoh kalimat di KBBI.
- `<b>` : Teks tebal untuk bagian penting, huruf pertama paragraf, kata yang dijelaskan, dan judul poin.
- `<ol>` & `<li>` : Daftar bernomor untuk poin peran teknologi dalam bisnis.

### Selektor & Properti CSS (`style/style.css`)

- `body` : Mengatur jarak tepi (`margin: 50px`), latar belakang (`background-color: black`), dan warna teks (`color: whitesmoke`).
- `h1` & `h1:hover` : Meratakan judul utama kiri-kanan (`text-align: justify`) dan mengubah warnanya menjadi merah (`color: red`) saat kursor diarahkan ke atasnya.
- `.post` : Mengatur teks pada tanggal posting dan subjudul pertama menjadi rata kiri-kanan berwarna merah.
- `.span:hover` : Membesarkan huruf pertama paragraf (`font-size: 50px`) dan mengubah warnanya menjadi `maroon` saat diarahkan kursor.
- `p` : Meratakan semua paragraf kiri-kanan (`text-align: justify`).
- `img` : Mengatur lebar gambar (`width: 500px`) dan memosisikannya di tengah (`display: block; margin: 0 auto`).
- `a` : Mengatur warna tautan/link menjadi hijau terang (`color: chartreuse`).

### Hasil Tampilan Artikel

<p align="center">
  <img src="./images/article.jpeg" alt="Tampilan Artikel" width="350">
</p>

### Hasil Tampilan Teknologi

<p align="center">
  <img src="./images/teknologi.jpeg" alt="Tampilan Teknologi" width="350">
</p>

### Hasil Tampilan Digital

<p align="center">
  <img src="./images/digital.jpeg" alt="Tampilan Digital" width="350">
</p>

### Hasil Tampilan Bisnis

<p align="center">
  <img src="./images/bisnis.jpeg" alt="Tampilan Bisnis" width="350">
</p>
