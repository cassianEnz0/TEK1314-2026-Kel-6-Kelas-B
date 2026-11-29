# Verifikasi akhir hardening dan bukti video

Ringkasan ini menyatukan hasil dari dokumentasi pengujian 29 November 2026 di paket lokal `dokumentasi-hardening-lengkap`. Paket mentah tidak disalin ke Git karena berisi nilai kredensial pada beberapa transkrip dan tangkapan layar. Angka dan status di bawah adalah hasil yang dicatat tim, bukan hasil uji ulang saat dokumen ini disusun.

## Hasil skenario

- S1, reconnaissance: dokumentasi uji dari Kali mencatat port 22, 5432, dan 6543 terbuka pada target rentan, lalu tersaring dari segmen attacker pada target hardened. Port 8000 tetap terbuka. Security Onion mencatat signature scan PostgreSQL dan SSH pada kedua kondisi.
- S2, akses data anonim: pada target rentan, dua tabel dummy merespons HTTP 200 (10 baris sensor dan 3 profil). Sesudah C1 dan C3, keduanya merespons HTTP 401 tanpa baris data. Sesudah C2, kunci demo lama ditolak HTTP 401 di gateway. Alert `curl User-Agent to Dotted Quad` menunjukkan trafik HTTP, bukan bukti spesifik bahwa isi data bocor.
- S3, kredensial dashboard: login bawaan pada kondisi rentan menghasilkan HTTP 307 ke dashboard; setelah perubahan kredensial, HTTP 401. Signature Basic Auth dan Hydra terlihat pada sensor. Lima percobaan kata sandi GoTrue menghasilkan HTTP 400 pada kedua kondisi. Ini tidak menguji efektivitas rate limit GoTrue.
- S4, ketersediaan: burst 10 detik tercatat pada dua kondisi. Gateway tetap merespons setelah burst; tidak ada bukti bahwa layanan sempat down. Alert yang dilaporkan banyak berupa kecocokan daftar blokir IP sumber acak, sehingga tidak boleh dianggap sebagai deteksi khusus SYN flood atau bukti mitigasi DoS.

## Status kontrol

- A1-A4: konfigurasi SSH, fail2ban SSH, dan perubahan kredensial dashboard dicatat telah diverifikasi. A2 sempat gagal efektif karena urutan berkas cloud-init; dokumentasi tindak lanjut mencatat `sshd -T` akhirnya menunjukkan `passwordauthentication no` dan koneksi kunci tetap berhasil.
- B1, B2, B4: pembatasan jaringan, pengikatan pooler ke loopback, dan penonaktifan layanan yang tidak dipakai tercatat telah diverifikasi.
- B3: paket OS diperbarui dan VM direboot; dokumentasi mencatat sembilan layanan sehat sesudahnya. Image Docker tetap dipin ke versi lama, sehingga pembaruan image belum selesai.
- C1: RLS dan pembatasan hak anonim tercatat aktif. C2: secret utama dirotasi dan kunci demo lama tidak berlaku, tetapi kredensial tenant pooler dalam cache belum diperbarui. C3: role `app_rest` dibuat dan hak PUBLIC dikurangi, tetapi PostgREST belum dialihkan ke role itu. C4: log koneksi database muncul secara lokal; pengiriman log host/database ke Security Onion belum selesai.

## Peta bukti

- Bukti Fase 2 yang sudah ada: [evidence/](evidence/), termasuk hasil sebelum dan sesudah S1-S3 serta satu tangkapan layar Security Onion.
- Foto uji tambahan yang telah dipilih: [foto-verifikasi/](foto-verifikasi/). Foto yang menampilkan atau berpotensi menampilkan kredensial tidak dimasukkan.
- Video demo lokal: `../../docs/final/video_demo.mp4`. Durasi dan format diperiksa; isi visual lengkap perlu ditinjau oleh kelompok sebelum diunggah unlisted.
- Sumber acuan: `Panduan PBL Minggu14-15 Final_Presentation.pdf` Bagian V-IX; dokumentasi lokal `LAPORAN-hardening-lengkap.md` dan `PERBAIKAN-hardening-tindak-lanjut.md` bertanggal 29 November 2026.
