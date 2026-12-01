---

# LAPORAN RESMI PRAKTIKUM
## DevSecOps — Bab 6
*Centralized Logging dengan Fluent Bit dan PostgreSQL*
*Studi Kasus: Skenario Logging Aplikasi PMB*
**Nama : Fawwaz Mufid Wardaya**  
**Kelas : D4 Teknik Informatika B**  
**NRP : 3126640050**  
*PROGRAM STUDI TEKNIK INFORMATIKA*
*DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER*
*POLITEKNIK ELEKTRONIKA NEGERI SURABAYA*
*2026*

---

## Pendahuluan

Container bersifat ephemeral sehingga log yang hanya tersimpan lokal ikut hilang saat container dibuat ulang. Aplikasi PMB melibatkan registration-api, auth-service, verification-worker, serta dua database; kegagalan satu transaksi tidak dapat dijelaskan dari status container semata. Centralized logging memindahkan log stdout/stderr ke penyimpanan terpusat, mempertahankan struktur event, dan mengorelasikan lintas service melalui request_id. Rumusan masalah: (1) bagaimana membangun pipeline log container → Fluent Bit → PostgreSQL JSONB; (2) bagaimana merekonstruksi kronologi transaksi berhasil dan gagal dari log; (3) bagaimana membuktikan sumber kegagalan saat semua container sehat; (4) apa yang terjadi bila backend log tidak tersedia; (5) kontrol keamanan apa yang mencegah kebocoran data pribadi dan credential. Seluruh data bersifat sintetis dan pengujian dilakukan pada satu host Docker Desktop (macOS).

## Pembahasan

### Dasar Teori dan Arsitektur

Fluent Bit membaca input (forward, port 24224) yang diisi Docker fluentd logging driver, melakukan parsing/filtering, lalu menulis ke PostgreSQL melalui plugin pgsql ke tabel logs.fluentbit (tag, time, data JSONB) dengan indeks waktu, tag, dan GIN. Structured logging memakai field konsisten: timestamp UTC, service, severity, event, request_id, ditambah konteks user_ref, registration_id, attempt, dan error_code. Correlation ID dibuat pada trust boundary dan divalidasi dengan regex; redaction diterapkan di producer untuk kunci yang mengandung password, token, secret, cookie, session, atau authorization. PostgreSQL dipilih karena mudah dipelajari (schema, query, indeks, retensi), namun bukan backend optimal untuk volume log sangat besar.

Enam service dijalankan: app-db, log-db (PostgreSQL 16), fluent-bit, registration-api (127.0.0.1:8080), auth-service, verification-worker. Hanya API dan Fluent Bit (24224, 2020) yang terekspos ke host; database dan service internal tidak dipublikasikan. app-net dan logging-net bersifat internal; network edge non-internal hanya memuat dua service ber-port.

| Field | Makna / contoh |
|---|---|
| timestamp, service, severity, event | 2026-10-27T11:47:41Z; registration-api; INFO; registration_submitted |
| request_id | REQ-<hex32>; dibuat/diregenerasi di API, bukan nilai bebas klien |
| user_ref, registration_id | USR-LAB-001; UUID publik pendaftaran (tanpa nama/email) |
| attempt, error_code | 1–3; VERIFY-TIMEOUT |
| container_name, source | Metadata Docker fluentd driver (stdout/stderr) |

*Tabel 1. Kontrak event log; nama, email, password, cookie, dan token tidak masuk log.*

### Praktikum 1 — Deploy dan Bukti Pipeline

```bash
./scripts/setup.sh && ./scripts/validate.sh && docker compose up -d --build
docker compose ps && curl -fsS http://127.0.0.1:8080/healthz
curl -fsS http://127.0.0.1:2020/api/v1/health
```

Keenam service berjalan dan empat di antaranya healthy. Fluent Bit menerima record dari tiga tag service aplikasi (registration-api, auth-service, verification-worker), sehingga pipeline terbukti bekerja, bukan hanya container hidup. Setiap respons portal membawa X-Request-ID yang juga disimpan pada transaksi.

![Gambar 1. Enam service berjalan; port API dan Fluent Bit hanya pada loopback.](assets/01-gambar-1-enam-service-berjalan-port-api-dan-fluent.png)

*Gambar 1. Enam service berjalan; port API dan Fluent Bit hanya pada loopback.*

### Praktikum 2 — Baseline Normal

Pendaftaran normal (login, CSRF, kirim formulir) menghasilkan REQ-cb432e1d71b0450e946ff65a635a6ddc dengan status VERIFIED attempt 1. Kronologi log: registration_submitted 11:47:32 → verification_started 11:47:33 → verification_completed 11:47:34. Baseline ini menjadi pembanding untuk menilai anomali pada insiden.

![Gambar 2. Status portal: VERIFIED dan FAILED beserta request ID serta kode kegagalan.](assets/02-gambar-2-status-portal-verified-dan-failed-beserta.png)

*Gambar 2. Status portal: VERIFIED dan FAILED beserta request ID serta kode kegagalan.*

### Praktikum 3 — Insiden Dependency Timeout

Mode timeout diaktifkan lalu transaksi baru dikirim: REQ-8d2d430b010342d6bdf73a5d88ecac8c berakhir FAILED, attempt 3, VERIFY-TIMEOUT, sementara seluruh container tetap Up dan healthy. Hanya centralized log yang menunjukkan sumber masalah dan urutan retry:

```bash
verification_started (INFO) 11:47:42
verification_retry (WARN) 11:47:42/43/44 attempt=1..3 dependency=document-verifier
dependency_timeout (ERROR) 11:47:45 attempt=3 error_code=VERIFY-TIMEOUT
```

![Gambar 3. Kronologi baseline dan insiden terkorelasi melalui request_id yang sama pada API dan worker.](assets/03-gambar-3-kronologi-baseline-dan-insiden-terkorelas.png)

*Gambar 3. Kronologi baseline dan insiden terkorelasi melalui request_id yang sama pada API dan worker.*

Status di app-db konsisten dengan event terakhir, sehingga dampak bisnis dapat dibuktikan, bukan diasumsikan. Temuan ini menjawab mengapa status container sehat tidak menjamin fungsi bisnis sehat.

### Praktikum 4 — Recovery dan Batas Retry

Setelah mode dikembalikan ke none, transaksi baru REQ-bdc131bb6bb145499ff29f9bf57024d8 berhasil VERIFIED attempt 1. Transaksi lama tetap FAILED karena worker hanya meng-claim record berstatus SUBMITTED — keputusan yang mencegah loop retry tak terbatas, tetapi memerlukan jalur pemulihan eksplisit (dead-letter queue, replay manual teraudit, dan alarm ambang FAILED).

### Praktikum 5 — Resilience dan Kehilangan Log

log-db dihentikan, lalu transaksi REQ-e6b56ef602484fe9a2427d2705184ed9 dikirim. Worker tetap memproses (status VERIFIED di app-db), tetapi Fluent Bit gagal menulis: retry/error tercatat dan metrik pgsql naik (retries 8→11, retries_failed 2→8, dropped_records 3→19). Setelah log-db hidup, total record bertambah 123→132 karena sebagian backlog terkirim, namun event milik transaksi tersebut berjumlah nol. Kehilangan log terbukti terjadi.

![Gambar 4. Retry, buffer, dropped_records saat backend log mati; event transaksi uji tidak ditemukan setelah pemulihan.](assets/04-gambar-4-retry-buffer-dropped-records-saat-backend.png)

*Gambar 4. Retry, buffer, dropped_records saat backend log mati; event transaksi uji tidak ditemukan setelah pemulihan.*

Penyebab: kombinasi fluentd-async=true, buffer logging driver kecil (4 KB/container), dan output pgsql tanpa filesystem storage. Buffer memori hilang saat backend tidak tersedia dan retry yang gagal berujung drop. Hasil ini tidak membuktikan exactly-once delivery: retry dapat menduplikasi dan buffer penuh dapat menghilangkan event. Perbaikan: storage.type filesystem pada output, buffer lebih besar, alert dropped_records/retries_failed, serta backend log tanpa single point of failure. Bahaya tambahan: karena transaksi tetap VERIFIED, tim dapat menyimpulkan tidak ada masalah bila hanya melihat aplikasi — log adalah evidence yang kelengkapannya harus diuji.

### Keamanan

Uji unit membuktikan request ID valid dipertahankan, request ID tidak valid diganti, dan field sensitif disensor; pemeriksaan seluruh payload log menghasilkan nol temuan pola password/authorization/bearer/cookie/session secret/API key. Nama dan email tidak dicatat; API hanya mengirim user_ref dan registration_id. Role fluentbit_writer hanya memiliki INSERT/SELECT pada schema logs, aplikasi memakai role terbatas, container memakai read_only root filesystem, tmpfs, no-new-privileges, dan database tidak dipublikasikan.

- Redaksi di producer diverifikasi ulang di collector; log uji tidak memuat credential.
- Keterbatasan: credential database masih melalui environment Compose, komunikasi internal belum TLS, dan SESSION_COOKIE_SECURE=false pada HTTP localhost; production-like memerlukan secret manager/rotasi, TLS, secure cookie, RBAC analis, serta audit akses log.
![Gambar 5. Uji redaksi/request ID, pemeriksaan secret (0 temuan), dan verify.sh PASS.](assets/05-gambar-5-uji-redaksi-request-id-pemeriksaan-secret.png)

*Gambar 5. Uji redaksi/request ID, pemeriksaan secret (0 temuan), dan verify.sh PASS.*

### Analisis Masalah dan Troubleshooting

Masalah nyata pertama: seluruh container Up/healthy tetapi curl ke 127.0.0.1:8080 dan :2020 gagal. docker inspect menunjukkan HostConfig.PortBindings terisi, namun NetworkSettings.Ports kosong karena kedua service hanya berada pada network internal dan Docker Desktop tidak dapat mempublikasikan port dari network internal. Perbaikan: menambah network edge non-internal khusus dua service ber-port; app-net dan logging-net tetap internal. Masalah kedua: setup.sh memakai sed -i gaya GNU yang gagal pada BSD sed macOS, dan lib.sh memakai BASH_SOURCE sehingga tidak dapat di-source dari zsh; solusinya .env dibuat via Python (acak, chmod 600) dan skrip dijalankan dengan bash -c.

| Gejala | Penyebab | Tindakan |
|---|---|---|
| curl 8080/2020 refused meski Up | Port publish pada network internal (Docker Desktop) | Edge network; cek PortBindings vs NetworkSettings.Ports |
| setup.sh: sed invalid command code | BSD sed vs GNU sed | .env via Python/openssl; chmod 600 |
| lib.sh: BASH_SOURCE not set | Di-source dari zsh | Jalankan bash -c |
| Event hilang setelah log-db down | Buffer async kecil; output buffer memori | Filesystem storage, buffer besar, alert dropped |
| Transaksi FAILED tidak berubah | Worker hanya claim SUBMITTED | Transaksi baru; DLQ/replay |

*Tabel 2. Troubleshooting berdasarkan kejadian nyata selama praktikum.*

## Evaluasi dan Kesimpulan

**1. Container Up?** Status Up hanya membuktikan proses dan healthcheck dasar; pada insiden semua container sehat tetapi transaksi FAILED, sehingga kebenaran bisnis harus dibuktikan dari event log dan status transaksi.

**2. Tiga waktu?** Event time berasal dari aplikasi (UTC), waktu terima collector saat Fluent Bit menerima record, dan waktu simpan saat row masuk PostgreSQL; buffering/retry membuat ketiganya berbeda, sehingga korelasi memakai timestamp aplikasi.

**3. Data pribadi?** Nama/email tidak diperlukan untuk debugging; user_ref cukup untuk korelasi dan mengurangi dampak kebocoran serta beban retensi.

**4. request_id klien?** Nilai klien dapat dipalsukan untuk mengacaukan audit; validasi regex dan regenerasi di trust boundary mencegah penyalahgunaan.

**5. Buffer penuh / duplikasi?** Saat buffer penuh terjadi backpressure, retry gagal, dan record dapat di-drop; duplikasi dideteksi dengan membandingkan jumlah/checksum event per request_id dan GROUP BY request_id, event, attempt.

Kesimpulan: pipeline centralized logging PMB berhasil dibangun dan membuktikan kronologi transaksi normal (VERIFIED ±2 detik) maupun insiden (3 retry → VERIFY-TIMEOUT), serta recovery transaksi baru setelah mode normal. Pengujian resilience menunjukkan batas penting: async logging tanpa buffer filesystem dapat kehilangan event (dropped_records 3→19) meski aplikasi tetap VERIFIED, sehingga hasil ini belum memberikan jaminan exactly-once. Redaksi dan pemeriksaan secret berhasil menjaga data pribadi/credential keluar dari log. Rekomendasi: buffer filesystem, alert metrik, DLQ/replay, dan secret manager sebelum production-like.

Lampiran — Evidence

| Transaksi | Request ID | Status akhir |
|---|---|---|
| Baseline | REQ-cb432e1d71b0450e946ff65a635a6ddc | VERIFIED, attempt 1 |
| Insiden timeout | REQ-8d2d430b010342d6bdf73a5d88ecac8c | FAILED, attempt 3, VERIFY-TIMEOUT |
| Recovery | REQ-bdc131bb6bb145499ff29f9bf57024d8 | VERIFIED, attempt 1 |
| Resilience | REQ-e6b56ef602484fe9a2427d2705184ed9 | VERIFIED di app-db; 0 event di log-db |

*Tabel 3. Evidence utama. Berkas mentah: reports/ (compose-ps, metrics, registration-status, incident-analysis, config-sha256) dan evidence/ (screenshot terminal, portal, kronologi SQL). Keterbatasan: satu host, tanpa beban paralel, tanpa TLS internal, dan mode insiden deterministik — hasil tidak dapat digeneralisasi sebagai jaminan keandalan produksi.*

Query Investigasi yang Digunakan

```bash
WITH events AS (SELECT time, (data->>'log')::jsonb e FROM logs.fluentbit
  WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{')
SELECT time, e->>'service' service, e->>'event' event, e->>'severity' sev,
       e->>'attempt' attempt, e->>'error_code' code
FROM events WHERE e->>'request_id' = :'id' ORDER BY time;
-- id diambil dari header X-Request-ID atau kolom registrations.request_id
```

## Daftar Pustaka

Materi Ajar DevOps (DevSecOps Terintegrasi) — Bab 6. Politeknik Elektronika Negeri Surabaya, 2026.

Docker Inc. Fluentd logging driver. https://docs.docker.com/engine/logging/drivers/fluentd/ (27 Okt 2026).

Fluent Bit 4.2. PostgreSQL output plugin. https://docs.fluentbit.io/manual/4.2/data-pipeline/outputs/postgresql (27 Okt 2026).

PostgreSQL 16 Documentation — JSON Types and Indexes. https://www.postgresql.org/docs/16/ (27 Okt 2026).

PMB DevSecOps Laboratory v1.0.0 — README.md, docs/SCENARIO.md, docs/SOURCES.md, 2026.
