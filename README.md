# Quick Count Pilkades Serentak

Tampilan di GitHub Pages, data di Google Spreadsheet (Apps Script).

## Foto calon
Diunggah oleh Admin Kecamatan di menu **Calon Kades** (otomatis dipotong 4:5 dan diperkecil).

## Layar penuh
- HP: Chrome > menu > **Tambahkan ke Layar utama** > Instal, lalu buka dari ikonnya.
- Komputer/TV: tekan **F11**, atau jalankan `chrome --kiosk <alamat-dashboard>`.
- Di browser biasa: ketuk atau klik layar satu kali.

## Aturan
- PIN disimpan dalam bentuk hash; 5 kali salah diblokir 15 menit.
- Satu petugas untuk satu TPS. Total suara tidak boleh melebihi DPT.
- Daftar calon terkunci setelah ada suara masuk di desa itu.
- Setiap perubahan tercatat di sheet `Log`.
- Jangan bagikan Spreadsheet ke orang yang tidak berwenang.

## Sebelum hari pemilihan
Lakukan simulasi dengan jumlah petugas mendekati kondisi nyata. Apps Script
memiliki batas eksekusi serentak, sehingga kiriman bisa gagal saat sangat ramai.
