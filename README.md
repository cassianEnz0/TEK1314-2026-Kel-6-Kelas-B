# PBL Keamanan Siber - Kelompok 6 Kelas B

Proyek TEK1314 ini menguji dan memperbaiki replika backend IoT milik kelompok dalam lab terisolasi. Data uji bersifat dummy. Fase 1 memakai Metasploitable 2 untuk membangun topologi dan baseline. Fase 2 memakai replika Supabase self-hosted pada slot target yang sama, 172.16.6.10.

Kali Linux (10.6.6.10) berada di segmen attacker. Security Onion memiliki IP manajemen 192.168.6.10 dan antarmuka monitor tanpa IP. Router lab menyalin trafik ke antarmuka monitor. Detailnya ada di [topologi](docs/design/topology.png), [IP plan](docs/design/ip_plan.md), dan [deklarasi tech stack](docs/presentation-minggu9/tech_stack_declaration.md).

## Artefak per fase

- Fase 1: [laporan baseline](docs/phase-1-baseline/baseline-report.md), [pedoman lab](docs/phase-1-baseline/pedoman-command.md), dan [slide Minggu 9](docs/presentation-minggu9/slides.pdf).
- Fase 2: [rencana Red Team](docs/redteam/attack_plan.md), [rencana hardening](docs/blueteam/hardening_plan.md), [checklist hardening](docs/blueteam/hardening_checklist.md), [log Purple Team](docs/purple-team-log.md), dan [ringkasan verifikasi akhir](docs/blueteam/final-verification.md).
- Fase 3: [Incident Report final](docs/phase-3-incident/incident_report.pdf), [slide presentasi final](docs/phase-3-incident/slides.pdf), dan [video demo](docs/final/video_demo.mp4). Lihat [struktur artefak Fase 3](docs/phase-3-incident/README.md).
- Kegiatan kelompok: [LOGBOOK.md](LOGBOOK.md).

## Pembagian peran

- Mirza Zahran Rafif Yanuardi: Red Team.
- Kevin Dwira Al Fathan: Red Team.
- Razan Fajar Raspati: Lead Analyst.
- Duta Adithya Dewa: Blue Team.

Bukti kondisi awal Red Team ada di [docs/redteam/evidence](docs/redteam/evidence).
Bukti hardening dan verifikasi Blue Team ada di [docs/blueteam/evidence](docs/blueteam/evidence).

## Ringkasan akhir proyek

- S1: dari segmen attacker, port 22, 5432, dan 6543 berubah dari terbuka menjadi tersaring; gateway 8000 tetap terbuka.
- S2: permintaan anonim ke dua tabel dummy berubah dari HTTP 200 menjadi HTTP 401 setelah pembatasan akses. Setelah rotasi kunci, kunci demo lama juga ditolak gateway.
- S3: kredensial bawaan dashboard yang sebelumnya diterima ditolak HTTP 401. Uji lima kata sandi pada GoTrue tidak membuktikan adanya pembatasan laju login.
- S4: uji singkat tidak menunjukkan gangguan layanan di kedua kondisi. Alert jaringan muncul, tetapi kontrol DoS khusus belum terverifikasi.

Hasil ini berasal dari dokumentasi uji kelompok, bukan pengujian ulang layanan saat README ini disusun. Rincian bukti, batas kesimpulan, dan pekerjaan tersisa ada di [ringkasan verifikasi akhir](docs/blueteam/final-verification.md).

## Menjalankan lab

Definisi jaringan dan skrip lab ada di `scripts/`. `scripts/lab-up.sh` berasal dari Fase 1 dan menyalakan target Metasploitable 2. Untuk demo Fase 2, pilih VM replika Supabase sesuai [IP plan](docs/design/ip_plan.md) dan periksa status bridge serta mirror sebelum merekam. Jangan menjalankan kedua target dengan IP 172.16.6.10 secara bersamaan.
