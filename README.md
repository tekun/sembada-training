# Sembada Training (web dummy training provider Jogja)

Situs satu halaman untuk penyedia pelatihan dan sertifikasi kerja berbasis Yogyakarta.
"Sembada Training" hanya nama contoh, ganti sebelum tayang.

## Isi halaman
- Beranda dengan pencarian program dan pintasan kategori.
- 6 layanan: kelas publik, in-house, online, sertifikasi K3 Kemnaker, sertifikasi BNSP, analisis kebutuhan pelatihan.
- Katalog 35 program (K3, operator dan SIO, mekanik alat berat, korporat, mahasiswa) dengan filter kategori, format, pencarian, urutan harga, dan jendela detail (materi, syarat, sertifikat, jadwal).
- Akademi alat berat: 3 jalur (pemula, lulusan SMA/SMK, berpengalaman) dan materi inti mekanik.
- Jadwal publik dengan filter bulan dan format (tanggal masih contoh).
- Formulir penawaran in-house dengan hitungan pembanding biaya kelas publik.
- Tentang, legalitas (status "dalam proses" dan "menyusul"), galeri, kemitraan dengan formulir mitra, FAQ, formulir pendaftaran.

## Mengganti isi
- Data program ada di array `P` dan jadwal di array `J` dalam `index.html`.
- Foto galeri: taruh `img/galeri-1.jpg` sampai `img/galeri-4.jpg` (rasio 4:3), otomatis tampil.
- Alamat, WhatsApp, email, nama mitra PJK3 dan LSP masih "menyusul".
- Semua formulir belum terhubung ke mana pun. Saat ini hanya menampilkan ringkasan yang bisa disalin.
- Saat siap tayang, hapus `<meta name="robots" content="noindex">`, teks "Halaman pratinjau" di bar atas dan footer, dan status "Contoh" di jadwal.

## Dasar harga (dibaca 8 Desember 2026)
- AK3U Kemnaker Rp4,5 jt perorangan / Rp6 jt perusahaan: lembaga di Jogja Rp4,1 jt sampai Rp5 jt perorangan, Rp6 jt sampai Rp6,5 jt perusahaan.
- K3 lain, SIO forklift, crane, scaffolding, boiler, welder, TOT: harga katalog Wahana Totalita.
- SIO excavator Rp5,5 jt: "mulai Rp5,5 jt" PROGRES (Agustus 2026); Centra Safety Jogja Rp6 jt.
- Hiperkes: Cahaya K3 Jogja.
- BMC reguler Rp6,5 jt: pesaing Rp5,5 jt (BMC Yogyakarta, dengan mess), Rp6,999 jt (IPTTI Jogja), sekitar Rp8 jt (HEA Bekasi).
- Mekanik mahir dengan magang Rp10 jt: IPTTI Jogja Rp9,999 jt.
- Korporat (leadership, ISO, PPh 21, ABK, PDP): HRD Spot.
- Digital marketing BNSP Rp3,5 jt (Training Jogja), administrasi perkantoran BNSP Rp5 jt (HRD Spot), Brevet mulai Rp2 jt (Cermati 2024), desain Rp350 rb dan Office Rp600 rb (Jogja Training Center).
- Operator excavator pemula, BMC online, dan junior web developer BNSP: belum ada data harga, tertulis "Harga menyusul".
- Durasi selain AK3U, AK3U BNSP, SIO excavator, BMC, dan mekanik mahir adalah perkiraan umum. Cek ke PJK3 atau LSP mitra.
