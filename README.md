# Sistem Informasi Administrasi Kepegawaian & Proyeksi BUP ASN DISPERINDAG ESDM Kabupaten Garut

Aplikasi web full-stack untuk administrasi kepegawaian dan proyeksi Batas Usia Pensiun (BUP) ASN di Dinas Perindustrian, Perdagangan, Energi dan Sumber Daya Mineral Kabupaten Garut.

## Fitur

- Dashboard total pegawai dan komposisi status (PNS, PPPK Penuh Waktu, PPPK Paruh Waktu)
- Data pegawai dengan pencarian dan filter Bidang/UPT, Status, Golongan, Eselon, Pendidikan
- Proyeksi BUP berdasarkan PP No. 17 Tahun 2020 (58/60/65 tahun) dengan filter per tahun TMT pensiun
- Login admin sungguhan (Supabase Auth); admin dapat menambah, mengubah, menghapus, dan mengimpor data pegawai dari Excel/CSV
- Unduhan XLSX, CSV, dan PDF bergaris kotak mengikuti filter yang aktif (khusus admin)

## Teknologi

- Halaman statis (index.html) diterbitkan lewat GitHub Pages
- Database dan autentikasi: Supabase (PostgreSQL + Row Level Security)
- Publik hanya dapat membaca data; perubahan data hanya oleh admin yang login

Data per 11 Desember 2026: 300 pegawai (115 PNS, 26 PPPK Penuh Waktu, 159 PPPK Paruh Waktu).
