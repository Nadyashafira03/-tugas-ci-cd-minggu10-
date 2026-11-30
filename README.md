# Tugas Minggu 11: CI untuk Repo Compose

![CI](https://github.com/Nadyashafira03/-tugas-ci-cd-minggu10-/actions/workflows/compose-check.yml/badge.svg)

**Nama:** Nadya Shafira Maulidya  
**NIM:** 202557201001  
**Mata kuliah:** Teknologi Open Source

## Deskripsi
Workflow ini memeriksa otomatis bahwa file docker-compose.yml (stack WordPress + MariaDB) valid. Ia berjalan setiap ada push ke branch main dan setiap ada Pull Request.

## Isi repositori
- .github/workflows/compose-check.yml : workflow CI
- docker-compose.yml : stack WordPress + MariaDB
- .env.example : contoh variabel lingkungan tanpa rahasia asli
- .gitignore : mengabaikan .env

## Cara kerja workflow
Workflow dipicu oleh push ke main dan oleh pull_request. Di dalamnya ada satu job bernama validate yang berjalan di runner ubuntu-latest. Job ini punya tiga step: (1) actions/checkout mengambil kode repo ke runner, (2) cp .env.example .env membuat file .env karena .env asli sengaja tidak ada di repo, (3) docker compose config -q memeriksa sintaks file Compose tanpa menjalankan container.

## Bukti
1. Run hijau di tab Actions
![Run hijau](bukti/1-run-hijau.png)
2. Pull Request dengan check gagal (merah)
![PR merah](bukti/2-pr-merah.png)
3. Badge status di README
![Badge](bukti/3-badge.png)

Tautan Pull Request (sudah hijau dan di-merge): https://github.com/Nadyashafira03/-tugas-ci-cd-minggu10-/pull/1

## Kendala dan cara mengatasinya
1. Push pertama ditolak dengan pesan "Password authentication is not supported for Git operations" karena saya memakai password akun. Saya mengganti dengan Personal Access Token dan push berhasil.
2. Run pertama di main merah dengan pesan "yaml: while parsing a block mapping at line 18, column 2: did not find expected key". Penyebabnya indentasi wordpress: dan environment: di docker-compose.yml salah. Saya memperbaiki indentasinya, push ulang, dan run berubah hijau.
3. Pada PR uji-gagal, check sengaja dibuat merah dengan merusak indentasi baris image:. Setelah indentasi dikembalikan, check hijau dan PR di-merge.
4. Nama file screenshot sempat berakhiran .png.png karena Windows menyembunyikan ekstensi. Saya mengganti namanya dengan perintah mv.

## Refleksi singkat
CI membuat kesalahan pada file Compose ketahuan beberapa menit setelah push, sebelum digabung ke main. Pengecekan berjalan otomatis sehingga tidak bergantung pada ingatan saya.
