---

# LAPORAN RESMI PRAKTIKUM
## DevSecOps — Bab 8
*Docker Security: Hardening, Secrets, Trivy, dan Private Registry*
*Studi Kasus: pens-web — Non-root, Security Gate, dan Registry TLS*
**Nama : Fawwaz Mufid Wardaya**  
**Kelas : D4 Teknik Informatika B**  
**NRP : 3126640050**  
**Video : https://youtu.be/7AAxhcpKQ10**  
*PROGRAM STUDI TEKNIK INFORMATIKA*
*DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER*
*POLITEKNIK ELEKTRONIKA NEGERI SURABAYA*
*2026*

---

## Tautan Video

**YouTube:** https://youtu.be/7AAxhcpKQ10

- Visibility: Unlisted
- Durasi: 21:12
- Topik: seluruh langkah A–J, termasuk D (batas TLS) dan E (build/runtime)

---

## Pendahuluan

Keamanan container bukan satu flag, melainkan defense in depth pada build, image, runtime, registry, dan host. Container berbagi kernel; kesalahan konfigurasi seperti root, capability berlebih, secret di image, atau registry tanpa autentikasi dapat memperbesar blast radius. Praktikum ini membangun aplikasi Flask pens-web, menjalankan runtime terkeras, menguji kontrol dengan negative test, memindai image memakai Trivy, lalu mempromosikan image hanya jika security gate PASS ke registry privat TLS.

Rumusan masalah: (1) bagaimana menjalankan aplikasi sebagai non-root dengan filesystem read-only, capability kosong, seccomp, dan resource limit; (2) bagaimana menyediakan secret tanpa menanamkannya pada image; (3) bagaimana Trivy dan security gate menentukan kelayakan image; (4) bagaimana registry privat memvalidasi TLS, autentikasi, dan identitas image; (5) risiko residual apa yang tetap ada. Seluruh data sintetis; pengujian dilakukan pada Docker Desktop macOS, sehingga registry memakai port 5001 karena port 5000 dipakai AirPlay Receiver, dan perintah stat memakai format BSD `-f`.

## Pembahasan

### Dasar Teori

Least privilege diwujudkan berlapis: UID non-root mengurangi dampak exploit, `cap_drop: ALL` menghapus kemampuan kernel berlebih, `no-new-privileges` mencegah eskalasi, seccomp membatasi system call, dan rootfs read-only mengurangi persistence. tmpfs terbatas menyediakan satu-satunya jalur tulis yang memang dibutuhkan aplikasi. Limit CPU, memori, swap, dan PID membatasi denial-of-service. Secret tidak boleh berada di Dockerfile, layer, repository, atau log; pada Compose tanpa Swarm, secret berbentuk file di-bind-mount ke /run/secrets dan mode file di host terbawa apa adanya. Trivy mencocokkan paket dengan advisory dan dapat menghasilkan SBOM; gate HIGH/CRITICAL yang sudah memiliki perbaikan dipakai sebagai keputusan objektif, bukan angka mentah. Registry privat tidak otomatis tepercaya: TLS, autentikasi, otorisasi, dan keterikatan digest diperlukan agar artefak yang diuji identik dengan yang didistribusikan.

| Kontrol | Bukti sahih | Ambang PASS |
|---|---|---|
| Identitas proses | `id -u` dan respons aplikasi | UID 10001 |
| Filesystem | `touch /app/app.py` ditolak | Read-only file system |
| Capability / privilege | `CapEff`, `NoNewPrivs`, `Seccomp` | 0 / 1 / mode 2 |
| Secret | `test -r`, health, env | Terbaca UID 10001; bukan env |
| Resource limit | `docker inspect` HostConfig | Memory=Swap, CPU, PID > 0 |
| Supply chain | Trivy, SBOM, checksum, image ID | Gate PASS; ID sama saat push |
| Registry | curl +CA / tanpa CA, push/pull digest | 401 / exit 60 / digest sama |

*Tabel 1. Kontrol dan ambang PASS yang dipakai pada praktikum.*

### Praktikum 1 — Runtime Terkeras

```bash
./scripts/generate-registry-assets.sh   # secret 0444, direktori 0700, SAN localhost
docker compose build --pull app && docker compose up -d app registry
curl -fsS http://127.0.0.1:8088/ | python3 -m json.tool
```

Image dibangun multi-stage dari python:3.11.18-slim. Compose menjalankan aplikasi sebagai UID/GID 10001, rootfs read-only, `cap_drop: ALL`, `no-new-privileges`, seccomp default, pids_limit 100, CPU 0,50, memori dan swap 256 MB. Respons aplikasi menunjukkan `uid` dan `gid` 10001 serta `secret_mounted: true`, sehingga identitas proses dan pemasangan secret terbukti dari luar container.

![Gambar 1. Service sehat, port hanya loopback, dan respons aplikasi non-root dengan secret terpasang.](assets/01-gambar-1-service-sehat-port-hanya-loopback-dan-res.png)

*Gambar 1. Service sehat, port hanya loopback, dan respons aplikasi non-root dengan secret terpasang.*

### Praktikum 2 — Negative Test

Kontrol diuji dengan mencoba melanggarnya: menulis ke `/app/app.py` milik UID 10001, memeriksa CapEff dan NoNewPrivs pada `/proc/1/status`, memastikan seccomp mode filter, membaca secret sebagai UID aplikasi, memastikan tidak ada `APP_SECRET` di environment, memeriksa ketiadaan Docker socket, serta membaca limit resource dari `docker inspect`. Registry diuji tanpa login (harus 401) dan tanpa CA lab (harus exit 60). Hasil: 13/13 kontrol PASS.

![Gambar 2. verify-hardening.sh: seluruh negative test PASS.](assets/02-gambar-2-verify-hardening-sh-seluruh-negative-test.png)

*Gambar 2. verify-hardening.sh: seluruh negative test PASS.*

### Praktikum 3 — Trivy, SBOM, dan Security Gate

Trivy 0.74.0 memindai arsip image tanpa Docker socket, menghasilkan laporan vulnerability, secret, misconfiguration, dan SBOM CycloneDX. Gate hanya memblokir temuan HIGH/CRITICAL yang sudah memiliki perbaikan (`--ignore-unfixed`), tetapi seluruh temuan tetap tersimpan untuk triase. Image ID dicatat agar image yang di-push identik dengan yang dipindai; hasil akhir PASS dengan checksum 7 berkas valid.

![Gambar 3. Gate PASS, versi scanner, image ID, dan checksum terverifikasi.](assets/03-gambar-3-gate-pass-versi-scanner-image-id-dan-chec.png)

*Gambar 3. Gate PASS, versi scanner, image ID, dan checksum terverifikasi.*

### Praktikum 4 — Registry Privat TLS dan Distribusi

Registry 3.1.1 berjalan dengan TLS, `htpasswd` bcrypt, dan port loopback. Akses anonim menghasilkan 401; klien tanpa CA lab gagal dengan exit 60, sehingga validasi TLS dibuktikan oleh curl, bukan oleh push. Setelah gate PASS, script login, tag, push, menghapus tag lokal, lalu pull ulang. Digest hasil pull sama dengan image yang dipindai, dan katalog mencatat repositori `pens-web` tag `1.0`.

![Gambar 4. Autentikasi 401, push/pull, katalog, tag, dan digest yang identik.](assets/04-gambar-4-autentikasi-401-push-pull-katalog-tag-dan.png)

*Gambar 4. Autentikasi 401, push/pull, katalog, tag, dan digest yang identik.*

### Praktikum 5 — Secret Tidak Tertanam

Nilai secret aktif dicari pada `docker history` dan pada filesystem image. Pencarian di image dijalankan tanpa network, dengan nilai dikirim melalui stdin agar tidak muncul pada argumen proses. Keduanya PASS: nilai secret tidak ditemukan pada layer/history maupun direktori aplikasi. PASS ini tidak menjamin seluruh riwayat build bersih, sehingga audit build context dan laporan secret scanner tetap diperlukan.

![Gambar 5. Secret tidak ditemukan pada history maupun filesystem image.](assets/05-gambar-5-secret-tidak-ditemukan-pada-history-maupu.png)

*Gambar 5. Secret tidak ditemukan pada history maupun filesystem image.*

### Analisis Masalah

Masalah pertama: pemindaian gagal dengan `FATAL ... failed to download vulnerability DB: no space left on device`. Diagnosis: container Trivy memiliki tmpfs `/tmp` 64 MB, sedangkan database vulnerability berukuran ±137 MB. Perbaikan: tmpfs diperbesar menjadi 512 MB (tetap dibatasi, bukan disk host tanpa batas). Setelah itu pemindaian berjalan, tetapi gate justru BLOCKED karena temuan HIGH yang dapat diperbaiki.

Masalah kedua: gate memblokir paket OS (openssl, zlib, pcre2, apt) pada base image lama dan artefak packaging Python (setuptools, wheel, jaraco.context). Diagnosis dilakukan dari `reports/trivy-gate.txt` dan `trivy-image.json`, bukan menurunkan severity. Perbaikan: base image dinaikkan ke python:3.11.18-slim, kemudian artefak packaging yang tidak dipakai runtime dihapus. Ditemukan pula bahwa perintah pembersihan venv sempat diletakkan sebelum `COPY --from=builder /opt/venv`, sehingga pip kembali masuk; urutan diperbaiki. Setelah rebuild dan rescan, gate PASS. Satu temuan tersisa berasal dari manifes vendored pip (`vendor.txt`/`bom.cdx.json`) yang dibaca scanner sebagai paket terpasang; karena packaging memang tidak dibutuhkan runtime, artefak tersebut dihapus dan permukaan serangan ikut mengecil.

### Keamanan dan Residual Risk

Kontrol yang berhasil: non-root, read-only rootfs, capability nol, no-new-privileges, seccomp, secret file terbatas, tanpa Docker socket, resource limit, healthcheck, TLS dan autentikasi registry, serta keterikatan image ID/digest. Namun residual risk harus dinyatakan terbuka:

- Network aplikasi dan registry tidak `internal` agar port dapat dipublish; egress belum dibatasi.
- Secret 0444 dapat dibaca proses lain di host yang memiliki akses direktori 0700 atau root; mode ini kompromi agar UID 10001 dapat membacanya.
- Sertifikat self-signed hanya untuk lab; produksi memerlukan CA tepercaya dan rotasi.
- Registry memakai satu akun htpasswd tanpa otorisasi per-repositori; produksi memerlukan RBAC, signature (cosign), dan policy admission.
- Scanner dan database Trivy adalah dependency rantai pasok; versi dipin dan digest perlu diverifikasi.
*Tabel 2. Troubleshooting berdasarkan kejadian nyata.*

| Gejala | Penyebab | Tindakan |
|---|---|---|
| Scan FATAL no space left | DB Trivy ±137 MB > tmpfs 64 MB | Perbesar tmpfs ke 512 MB |
| Gate BLOCKED | Base image lama; artefak packaging Python | Patch base, hapus packaging runtime, rescan |
| Packaging muncul lagi | Cleanup sebelum COPY venv | Pindahkan RUN cleanup setelah COPY |
| Port registry gagal | Port 5000 dipakai AirPlay | Pakai 5001 dan sesuaikan REGISTRY_HOST |
| Secret unreadable | Mode 0600 pada file secret | 0444 di direktori 0700 |

## Evaluasi dan Kesimpulan

**1.** Root di container? UID 0 di container memetakan root host bila user namespace tidak aktif; ditambah capability dan mount, escape berdampak langsung ke host. Non-root memperkecil dampak.

**2.** Secret di environment? Mudah terlihat via inspect, log, child process, dan crash dump; sulit dirotasi dan diaudit. File secret/vault lebih terkendali.

**3.** Triage CVE? Pertimbangkan keterpaparan, reachability, exploit yang tersedia, perbaikan, compensating control, dan nilai aset; keputusan exception harus punya owner dan kedaluwarsa.

**4.** Registry vs gate? Registry biasa menyimpan/mendistribusikan; registry dengan policy gate menolak artefak yang tidak lolos scan/signature/provenance sebelum dipromosikan.

**5.** Docker socket? Socket memberi kendali penuh ke daemon: membuat container privileged, mount host, membaca image/secret; setara akses administratif host.

Kesimpulan: seluruh 16 kontrol pada tabel verifikasi berhasil dibuktikan dengan evidence yang dapat diulang: 13 negative test PASS, gate PASS dengan SBOM dan checksum, registry TLS/auth dengan digest identik, serta secret yang tidak tertanam pada image. Dua masalah nyata — tmpfs scanner dan gate BLOCKED — diselesaikan tanpa menurunkan standar keamanan. Rekomendasi production-like: secret manager, TLS CA nyata, RBAC registry, signature/provenance, pembatasan egress, dan rescan berkala terhadap base image.

Lampiran evidence: laporan lengkap pada `lab-bab-08/reports/` (trivy-image.json, trivy-gate.txt, pens-web-1.0.cdx.json, SHA256SUMS, registry-*.json, docker-history.txt) dan arsip `~/arsip-bab8/`. Keterbatasan: satu host Docker Desktop, tanpa beban paralel, tanpa TLS internal; hasil tidak digeneralisasi sebagai jaminan produksi. Video praktikum: https://youtu.be/7AAxhcpKQ10

## Lampiran — Rekapitulasi 16 Kontrol

*Tabel berikut merangkum seluruh kontrol pada Tabel Verifikasi PASS/FAIL beserta bukti yang tersimpan. Status PASS diambil dari verify-hardening.sh, laporan Trivy, dan pemeriksaan distribusi/secret.*

| No | Kontrol | Bukti / status |
|---|---|---|
| 1 | User non-root | id -u = 10001; respons aplikasi uid/gid 10001 — PASS |
| 2 | Read-only rootfs | touch /app/app.py → Read-only file system — PASS |
| 3 | Writable path | tmpfs /tmp dapat ditulis dan dihapus — PASS |
| 4 | Capability | CapEff = 0000000000000000 — PASS |
| 5 | Privilege escalation | NoNewPrivs = 1 — PASS |
| 6 | Seccomp | Seccomp mode 2 (filter) — PASS |
| 7 | Secret injection | test -r sukses; tidak ada APP_SECRET — PASS |
| 8 | Docker socket | Tidak tersedia di container — PASS |
| 9 | Resource limit | Memory=Swap 256 MB; CPU 0,5; PIDs 100 — PASS |
| 10 | Healthcheck | compose healthy; /health HTTP 200 — PASS |
| 11 | Scan lengkap | trivy-image.json, cdx.json, config, secret, versi, SHA256SUMS — PASS |
| 12 | Security gate | gate-status PASS; image ID sama saat push — PASS |
| 13 | TLS registry | curl +CA 401; tanpa CA exit 60 — PASS |
| 14 | Authentication | Akses anonim /v2/ → HTTP 401 — PASS |
| 15 | Distribusi | Push/pull digest sha256:a0f659… identik; katalog/tag tercatat — PASS |
| 16 | Secret tidak tertanam | History dan filesystem image: tidak ditemukan — PASS |

Seluruh evidence mentah berada pada lab-bab-08/reports/ dan arsip ~/arsip-bab8/reports/.

Lampiran — Perintah Reproduksi

```bash
./scripts/generate-registry-assets.sh
docker compose build --pull app && docker compose up -d app registry
./scripts/verify-hardening.sh
./scripts/scan-image.sh
./scripts/push-registry.sh
```

Registry menggunakan localhost:5001 (port 5000 dipakai AirPlay Receiver pada macOS); bila memakai Linux, kembalikan ke 5000 pada .env dan compose.yaml. Gunakan `stat -c '%a %n'` pada Linux, bukan `stat -f`.

## Daftar Pustaka

Materi Ajar DevOps (DevSecOps Terintegrasi) — Bab 8. Politeknik Elektronika Negeri Surabaya, 2026.

NIST. SP 800-190 — Application Container Security Guide, 2017.

Docker. Building best practices; Resource constraints; Seccomp profiles; Verify registry certificates. https://docs.docker.com/ (27 Nov 2026).

Trivy. Container image scanning dan exit code configuration. https://trivy.dev/docs/ (27 Nov 2026).

OWASP. Docker Security Cheat Sheet. https://cheatsheetseries.owasp.org/ (27 Nov 2026).
