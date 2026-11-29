# Purple Team Loop Log - Retake (Kelompok 6, Kelas B)

**Mata Kuliah:** TEK1314 - Keamanan Siber
**Kelompok:** 6, Kelas B
**Tanggal eksekusi:** 28 November 2026
**Target:** replika self-hosted Supabase di lab (lihat `docs/redteam/attack_plan.md` dan `docs/blueteam/hardening_plan.md`)

Log ini mencatat retake satu siklus Purple Team Loop untuk tiga skenario wajib pada `attack_plan.md`: S1 (reconnaissance), S2 (data exfiltration lewat REST API), dan S3 (kredensial default dashboard). Tiap skenario melewati lima tahap: Serang, Deteksi, Analisis, Mitigasi, Verifikasi.

## Lingkungan

| Komponen | Keterangan |
| --- | --- |
| Attacker Node (Red Team) | `10.6.6.10`, Kali Linux |
| Target Node (replika Supabase self-hosted) | `172.16.6.10`, Ubuntu 24.04 + Docker |
| Monitoring Node (Blue/Purple Team) | `192.168.6.10`, Security Onion |
| Batasan | Seluruh pengujian pada replika lab, data dummy, bukan Supabase Cloud milik Mitra |

---

## Skenario 1 - Reconnaissance dan enumerasi layanan

**Kategori:** Reconnaissance
**Perkakas:** Nmap 7.991

### Tahap 1 - Serang (baseline)

```bash
nmap -Pn -sT -sV --version-light -T3 -p 22,3000,5432,6543,8000,8443,9999 172.16.6.10
```

Dijalankan 28 November 2026, sekitar 15:13 UTC.

| Port | State | Service |
| --- | --- | --- |
| 22/tcp | open | ssh (OpenSSH 9.6p1 Ubuntu) |
| 3000/tcp | closed | - |
| 5432/tcp | open | postgresql (Supavisor) |
| 6543/tcp | open | mythtv? (Supavisor, transaction pooler) |
| 8000/tcp | open | http-alt (Envoy) |
| 8443/tcp | closed | - |
| 9999/tcp | closed | - |

Port 5432 dan 6543 (pooler Supavisor) terbuka ke jaringan Attacker, sesuai celah yang ditarget `attack_plan.md` untuk S1.

### Tahap 2 - Deteksi

Diperiksa di Security Onion, menu Alerts, rentang waktu yang mencakup pengujian di atas.

| Signature | Event |
| --- | --- |
| ET SCAN Suspicious inbound to PostgreSQL port 5432 | 14 |
| ET SCAN Potential SSH Scan | 1 |
| ET SCAN Potential SSH Scan OUTBOUND | 1 |

**Status:** terdeteksi. Scan ke port 5432 memicu signature khusus untuk port tersebut, dan scan ke port 22 memicu dua signature SSH scan.

### Tahap 3 - Analisis

**Klasifikasi:** Reconnaissance.
**Akar masalah:** publikasi port Docker untuk Supavisor memakai `0.0.0.0`, jadi terbuka ke semua interface jaringan tanpa firewall yang membatasinya. Gateway di port 8000 memang satu-satunya pintu masuk API yang resmi, tapi pooler Postgres di 5432/6543 menambah permukaan serang yang tidak perlu.

### Tahap 4 - Mitigasi

Kontrol yang diterapkan: bind publikasi port Supavisor ke `127.0.0.1` di `docker-compose.yml` (kontrol B2 pada `hardening_plan.md`), backup `docker-compose.yml` dilakukan sebelum file diubah.

```yaml
# sebelum
- ${POSTGRES_PORT}:5432
- ${POOLER_PROXY_PORT_TRANSACTION}:6543
# sesudah
- 127.0.0.1:${POSTGRES_PORT}:5432
- 127.0.0.1:${POOLER_PROXY_PORT_TRANSACTION}:6543
```

**Status:** diterapkan dan terverifikasi. Bukti diambil dari VM `supabase-hardened` (konfigurasi hardened yang sama, dipisah dari `supabase-vulnerable` karena keduanya berbagi alamat IP dan hanya bisa menyala bergantian), 29 November 2026:

```
$ sudo ss -tlnp | grep -E '6543|5432'
LISTEN 0 4096 127.0.0.1:6543 0.0.0.0:* users:(("docker-proxy",pid=5023,fd=7))
LISTEN 0 4096 127.0.0.1:5432 0.0.0.0:* users:(("docker-proxy",pid=5008,fd=7))
```

Kedua port listen hanya di `127.0.0.1`, bukan `0.0.0.0`.

### Tahap 5 - Verifikasi

```bash
nmap -Pn -sT -sV --version-light -T3 -p 22,3000,5432,6543,8000,8443,9999 172.16.6.10
```

**Kriteria lulus:** 5432 dan 6543 tidak lagi berstatus `open`, 8000 tetap terbuka.

**Hasil:** dijalankan dari Kali ke `supabase-hardened`, 29 November 2026, 17:04 WIB.

| Port | State | Service |
| --- | --- | --- |
| 22/tcp | filtered | ssh |
| 3000/tcp | filtered | ppp |
| 5432/tcp | filtered | postgresql |
| 6543/tcp | filtered | mythtv |
| 8000/tcp | open | http-alt? |
| 8443/tcp | filtered | https-alt |
| 9999/tcp | filtered | abyss |

5432 dan 6543 berubah dari `open` menjadi `filtered`, sesuai kriteria. Port 22 ikut `filtered` karena UFW pada kontrol B1 hanya mengizinkan SSH dari segmen manajemen (`192.168.6.0/24`), bukan dari segmen Attacker tempat Kali berada; ini efek tambahan dari kontrol B1, bukan bagian dari target celah S1.

---

## Skenario 2 - Data exfiltration lewat REST API

**Kategori:** Web/API
**Perkakas:** curl

### Tahap 1 - Serang (baseline)

```bash
curl -s "http://172.16.6.10:8000/rest/v1/sensor_readings?select=id,suhu,kelembapan&order=id.asc&limit=1" \
  -H "apikey: $ANON_KEY" -H "Authorization: Bearer $ANON_KEY"
```

Dijalankan 28 November 2026, 15:13:56 UTC. Respons:

```
HTTP/1.1 200 OK
...
[{"id":1,"suhu":29.60,"kelembapan":78.90}]
```

Anon key (tanpa login pengguna) berhasil membaca satu baris data dummy dari tabel `sensor_readings`.

### Tahap 2 - Deteksi

| Signature | Event |
| --- | --- |
| ET HUNTING curl User-Agent to Dotted Quad | 8 |

Signature ini menangkap semua request `curl` yang menuju IP langsung (bukan hostname), jadi mencakup trafik S2 dan S3 sekaligus. IP dan port saja tidak cukup untuk membedakan dua skenario itu dari alert ini; pembeda yang lebih jelas ada di Tahap 2 Skenario 3.

**Status:** visibilitas jaringan terbukti (request tercatat), tapi tidak ada signature khusus yang membedakan akses REST tanpa otorisasi dari request `curl` lain ke gateway yang sama.

### Tahap 3 - Analisis

**Klasifikasi:** Data exfiltration / broken access control.
**Akar masalah:** Row Level Security (RLS) belum aktif pada tabel `sensor_readings`, dan anon key bersifat publik, sehingga PostgREST mengizinkan siapa saja membaca seluruh isi tabel tanpa otorisasi.

### Tahap 4 - Mitigasi

Kontrol C1 pada `hardening_plan.md`: aktifkan RLS, buat policy baca berdasarkan pemilik data, cabut hak akses `anon`.

```sql
SELECT relname, relrowsecurity, relforcerowsecurity
FROM pg_class WHERE oid = 'public.sensor_readings'::regclass;
```

Hasil sebelum mitigasi:

| relname | relrowsecurity | relforcerowsecurity |
| --- | --- | --- |
| sensor_readings | f | f |

```sql
BEGIN;
ALTER TABLE public.sensor_readings ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.sensor_readings FORCE ROW LEVEL SECURITY;
CREATE POLICY "pbl_video_read_own_sensor" ON public.sensor_readings
  FOR SELECT TO authenticated USING (owner_id = auth.uid());
REVOKE ALL PRIVILEGES ON TABLE public.sensor_readings FROM anon;
COMMIT;
```

Hasil setelah mitigasi:

| relname | relrowsecurity | relforcerowsecurity |
| --- | --- | --- |
| sensor_readings | t | t |

```sql
SELECT has_table_privilege('anon', 'public.sensor_readings', 'SELECT') AS anon_can_select;
```

| anon_can_select |
| --- |
| f |

**Status:** diterapkan dan terverifikasi di level database. RLS aktif, di-force, dan hak akses `anon` ke tabel itu sudah dicabut.

### Tahap 5 - Verifikasi

```bash
curl -s "http://172.16.6.10:8000/rest/v1/sensor_readings?select=id,suhu,kelembapan&order=id.asc&limit=1" \
  -H "apikey: $ANON_KEY" -H "Authorization: Bearer $ANON_KEY"
```

**Kriteria lulus:** request yang sama dengan Tahap 1 dibalas `401` dengan pesan `permission denied for table sensor_readings`, bukan data.

**Hasil:** dijalankan dari Kali ke `supabase-hardened`, 29 November 2026, 10:09:55 GMT:

```
HTTP/1.1 401 Unauthorized
proxy-status: PostgREST; error=42501
www-authenticate: Bearer

{"code":"42501","details":null,"hint":"Grant the required privileges to the current role with: GRANT SELECT ON public.sensor_readings TO anon;","message":"permission denied for table sensor_readings"}
```

Request yang sama persis dengan Tahap 1 kini ditolak karena izin tabel, sesuai kriteria. Ini mengonfirmasi dari sisi jaringan Attacker apa yang sudah dibuktikan di level database pada Tahap 4.

---

## Skenario 3 - Kredensial default dashboard

**Kategori:** Exploitation / Akses
**Perkakas:** curl, Hydra

### Tahap 1 - Serang (baseline)

Cek dulu gateway memakai HTTP Basic Auth:

```bash
curl -i "http://172.16.6.10:8000/"
```

Respons:

```
HTTP/1.1 401 Unauthorized
www-authenticate: Basic realm="http://172.16.6.10:8000/"
```

Coba kredensial default dashboard:

```bash
curl -u "supabase:this_password_is_insecure_and_should_be_updated" \
  -o /dev/null -w "HTTP %{http_code}\n" "http://172.16.6.10:8000/"
```

**Hasil:** `HTTP 307`, bukan `401`. Kredensial default diterima dan di-redirect.

### Tahap 2 - Deteksi

| Signature | Event |
| --- | --- |
| ET INFO Outgoing Basic Auth Base64 HTTP Password detected unencrypted | 2 |

Signature ini spesifik untuk request yang membawa header Basic Auth, jadi tidak tumpang tindih dengan trafik S2 (yang memakai header `apikey`/`Bearer`, bukan Basic Auth). Ini pembeda yang tidak didapat dari alert pada Skenario 2.

**Status:** terdeteksi dan spesifik ke skenario ini.

### Tahap 3 - Analisis

**Klasifikasi:** Exploitation, kredensial default.
**Akar masalah:** dashboard Studio masih memakai username dan password bawaan yang dipublikasikan di dokumentasi Supabase, dan gateway tidak membatasi jumlah percobaan login.

### Tahap 4 - Mitigasi

Kontrol A4 pada `hardening_plan.md`: ganti `DASHBOARD_PASSWORD` di `.env` ke password baru, verifikasi akses dengan kredensial baru sebagai kontrol positif.

**Status:** diterapkan dan terverifikasi. Bukti diambil dari VM `supabase-hardened`, 29 November 2026:

```
$ sudo grep -E 'DASHBOARD_USERNAME|DASHBOARD_PASSWORD' /opt/supabase/docker/.env
DASHBOARD_USERNAME=supabase
DASHBOARD_PASSWORD=<diganti ke string acak, tidak ditampilkan di log ini>
```

Password sudah bukan lagi default `this_password_is_insecure_and_should_be_updated`.

### Tahap 5 - Verifikasi

```bash
curl -i -u "supabase:this_password_is_insecure_and_should_be_updated" "http://172.16.6.10:8000/"
```

**Kriteria lulus:** kredensial lama dibalas `401`, bukan `307`.

**Hasil:** dijalankan dari Kali ke `supabase-hardened`, 29 November 2026, 10:06:27 GMT:

```
HTTP/1.1 401 Unauthorized
www-authenticate: Basic realm="http://172.16.6.10:8000/"

User authentication failed. Invalid username/password combination.
```

Kredensial default yang sama persis dengan Tahap 1 kini ditolak dengan `401`, bukan diterima dengan `307`. Catatan metode: verifikasi ini memakai curl satu kredensial, bukan Hydra; pengujian Hydra terhadap kondisi hardened belum punya bukti terdokumentasi terpisah.

---

## Ringkasan

| Skenario | Serang | Deteksi | Mitigasi | Verifikasi |
| --- | --- | --- | --- | --- |
| S1 Recon | Terbukti (5432, 6543 open) | Terdeteksi (signature PostgreSQL + SSH scan) | Diterapkan (pooler bind ke 127.0.0.1, dikonfirmasi lewat `ss -tlnp`) | Terbukti (5432, 6543 jadi filtered, 8000 tetap open) |
| S2 Data exfiltration | Terbukti (200, data terbaca) | Visibilitas jaringan terbukti, tidak ada signature khusus | Diterapkan dan terverifikasi di database (RLS aktif, anon dicabut) | Terbukti (401, permission denied for table) |
| S3 Kredensial default | Terbukti (307, bukan 401) | Terdeteksi (signature Basic Auth, spesifik) | Diterapkan (password dashboard diganti dari default) | Terbukti via curl (401, bukan 307); Hydra belum terdokumentasi terpisah |
