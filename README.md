# Buku Tamu Kampus

## Identitas
Nama dan NIM: Keza UgraShena / A12.2025.07307
Tema: Buku Tamu

## Tujuan dan batas
Menerima tiga input (nama, email, pesan) melalui form HTML, membacanya dengan PHP lewat metode POST, lalu menampilkan respons.
Belum menyimpan data permanen, belum ada validasi isi lengkap (minggu 12), dan tidak mengirim email.

## Cara menjalankan
Kebutuhan: XAMPP, Apache, PHP 8.x.
Folder: `htdocs/buku-tamu`
URL: http://localhost/minggu10/index.php

## Berkas
- `index.php`: form dengan tiga kolom (`nama`, `email`, `pesan`), `action="proses.php"`, `method="post"`
- `style.css`: tampilan form dan respons
- `proses.php`: menerima POST, memeriksa metode dan bentuk input, `trim`, menampilkan data dengan `htmlspecialchars`
- `latihan.php`: latihan variabel, `echo`, dan `if` (minggu 10)

## Hasil uji aktual
Status: L = lulus, G = gagal. Isi sesuai hasil yang benar-benar kamu amati.

| ID uji | Input / tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W9-01 | Nama kosong, kolom lain valid, tekan Kirim | Browser menahan submit | | |
| W9-02 | Email diisi `rani`, tekan Kirim | Browser menahan karena format email | | |
| W9-03 | Klik label Nama, Email, Pesan | Fokus pindah ke kolom yang sesuai | | |
| W9-04 | Tab sampai tombol Kirim | Urutan fokus wajar dan terlihat | | |
| W9-05 | Viewport sekitar 360 px | Tidak ada gulir horizontal | | |
| W10-01 | `latihan.php` jumlah 1, status aktif | Jumlah pesan: 1; Form siap | | |
| W10-02 | Ubah jumlah menjadi 3 | Jumlah pesan: 3; Form siap | | |
| W10-03 | Jumlah 3, status `tutup` | Jumlah pesan: 3; Form ditutup | | |
| W11-01 | Nama `Rani`, kolom lain valid | Nama: Rani | | |
| W11-02 | Nama `  Rani  ` (spasi tepi) | Spasi tepi hilang; Nama: Rani | | |
| W11-03 | Buka `proses.php` lewat address bar | Ditolak; status 405 | | |
| W11-04 | Ubah `name="nama"` jadi `nama_lengkap`, kirim | Nama kosong (lalu pulihkan) | | |
| W11-05 | Pesan `Halo kampus` | Tiga nilai tampil sesuai isian | | |
| W11-06 | Pesan `<b>Halo</b>` | Tag tampil sebagai teks, tidak tebal | | |
| W11-07 | Pesan dua baris | Baris baru tetap terlihat | | |
| W11-08 | Buka ulang `proses.php` lewat address bar | GET tetap ditolak | | |

## Perbaikan
Gejala: -
Dugaan penyebab: -
Pemeriksaan: -
Perubahan perbaikan: -
Hasil uji ulang: -

## Luaran akhir
Tautan repository: (isi tautan GitHub)