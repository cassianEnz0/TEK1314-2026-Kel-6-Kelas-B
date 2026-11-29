# Bukti Red Team

Folder ini berisi bukti kondisi awal untuk tiga skenario Red Team yang wajib
ditampilkan pada Purple Team Loop.

- [S1: Nmap sebelum hardening](s1-nmap-before.txt)
- [S2: Respons REST API sebelum hardening](s2-exfil-before.json)
- [S3: Kredensial dashboard sebelum hardening](s3-brute-before.txt)

Screenshot pendukung ada di [evidence/screenshots](screenshots):

- S1: Nmap vulnerable dan hardened.
- S2: sensor_readings dan profiles vulnerable dan hardened.
- S3: kredensial dashboard vulnerable dan hardened.
- S4: hasil uji SYN flood vulnerable dan hardened.

Bukti ini berasal dari sesi pengujian yang sama dengan artefak di
docs/blueteam/evidence. Salinan dipisahkan agar peran Red Team memiliki folder
bukti sendiri. Bukti sesudah mitigasi tetap berada di folder Blue Team karena
menjadi tanggung jawab verifikasi pertahanan.

Foto dokumentasi kondisi sesudah dan tangkapan Security Onion berada di
docs/blueteam/foto-verifikasi dan docs/blueteam/evidence. File tersebut tidak
dinyatakan sebagai bukti serangan Red Team. Screenshot rotasi secret dan
konfigurasi sensitif dari folder sumber tidak disalin. Screenshot kredensial
default S3 hanya berisi data dummy lab untuk membuktikan temuan tersebut.
