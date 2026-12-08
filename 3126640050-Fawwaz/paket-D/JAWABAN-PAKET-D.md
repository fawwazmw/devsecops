# Jawaban Paket D — Ujian Praktik DevSecOps Bab 6–7

**Fawwaz Mufid Wardaya · 3126640050 · D4 Teknik Informatika B**

Paket D terdiri dari:

| Bagian | Nomor | Topik |
|---|---|---|
| Bab 6 | 4 | Least privilege akun ingest |
| Bab 6 | 9 | Kebijakan retensi |
| Bab 7 | 12 | Validasi rule sebelum dijalankan |
| Bab 7 | 15 | Recording rule CPU host |
| Skenario PMB | 24 | Resilience logging saat `log-db` mati |

Semua perintah di bawah dijalankan di lab sendiri. Bukti mentah ada di
`paket-D/evidence/`, `lab-bab-07/reports/`, dan `lab-bab-08/reports/`.

---

## Bab 6 — Soal 4: Least privilege akun ingest

### Demonstrasi

```bash
cd ~/Developer/PENS/Devsecops/pmb-devsecops-lab
source .env

docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c '\dp logs.fluentbit'

docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c '\dn+ logs'

docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c '\du fluentbit_writer'
```

### Hasil nyata

```text
 Schema |   Name    | Type  |       Access privileges
--------+-----------+-------+-------------------------------
 logs   | fluentbit | table | log_admin=arwdDxt/log_admin  +
        |           |       | fluentbit_writer=ar/log_admin
```

```text
 Name |  Owner   |   Access privileges
------+----------+------------------------
 logs | log_admin| log_admin=UC/log_admin +
      |          | fluentbit_writer=UC/log_admin
```

```text
    Role name     | Attributes
------------------+------------
 fluentbit_writer |
```

### Arti hak akses

- `fluentbit_writer=ar` pada tabel:
  - `a` = **INSERT** — menulis record log baru.
  - `r` = **SELECT** — membaca record (dipakai untuk verifikasi/health, bukan kebutuhan inti ingest).
- `fluentbit_writer=UC` pada schema `logs`:
  - `U` = **USAGE** — boleh mengakses objek di schema.
  - `C` = **CREATE** — boleh membuat objek baru di schema.
- `fluentbit_writer` **bukan** superuser dan tidak punya `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, atau `TRIGGER` pada tabel.
- `log_admin` memiliki `arwdDxt` (INSERT, SELECT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER) dan merupakan **superuser** container.

### Mengapa demikian

Tujuan akun ingest hanya **menulis** event; ia tidak perlu mengubah atau menghapus evidence. Karena itu `INSERT` adalah hak minimum, ditambah `USAGE` schema. `SELECT` bisa dipertahankan untuk kebutuhan operasional (verifikasi/health), tetapi bukan syarat mutlak. **`CREATE` sebaiknya dicabut** karena writer tidak perlu membuat tabel/objek di schema `logs`; ini over-privilege pada laboratorium.

### Perbaikan least privilege (rekomendasi)

```sql
REVOKE CREATE ON SCHEMA logs FROM fluentbit_writer;
GRANT USAGE ON SCHEMA logs TO fluentbit_writer;
GRANT INSERT ON logs.fluentbit TO fluentbit_writer;
-- SELECT hanya jika benar-benar dipakai untuk health/verifikasi:
-- GRANT SELECT ON logs.fluentbit TO fluentbit_writer;
```

Verifikasi:

```sql
\dp logs.fluentbit
\dn+ logs
```

### Pertanyaan lanjutan: dampak jika kredensial `fluentbit_user` bocor vs admin

**Jika `fluentbit_writer` bocor:**

- Penyerang dapat **menyisipkan log palsu** (log injection/forgery): membuat event `INFO` palsu, menghapus jejak dengan menutupi event asli, atau mengacaukan analisis.
- Dapat **membaca seluruh log** jika `SELECT` masih diberikan: request ID, `user_ref`, program studi, status verifikasi. Tidak ada nama/email di log, tetapi metadata tetap sensitif.
- Dengan `CREATE` (kondisi saat ini), penyerang dapat membuat tabel/fungsi di schema `logs`, memicu **persistence** atau **DoS** (mengisi disk).
- Tidak dapat `UPDATE`/`DELETE`/`TRUNCATE` tabel `fluentbit`, tidak dapat mengubah schema aplikasi, dan tidak dapat membuat role.
- Dampak terbatas pada **kerahasiaan/integritas log**, bukan seluruh database.

**Jika kredensial admin (`log_admin`) bocor:**

- Kendali penuh atas database log: baca/ubah/hapus semua schema dan tabel, buat/ubah role, ubah konfigurasi.
- Karena `log_admin` adalah `POSTGRES_USER` container (superuser), ia dapat membaca semua database di instance, menjalankan `COPY ... PROGRAM` (eksekusi perintah di container), dan mengakses file yang dapat dibaca proses PostgreSQL.
- Dampak jauh lebih besar: **seluruh integritas dan kerahasiaan database**, potensi eskalasi ke container/host.

**Kesimpulan:** credential writer yang bocor adalah insiden integritas log; credential admin yang bocor adalah kompromi database. Pisahkan role, cabut `CREATE`, batasi jaringan, rotasi credential, dan audit akses.

---

## Bab 6 — Soal 9: Kebijakan retensi

### Demonstrasi

Tampilkan query retensi yang sudah didokumentasikan:

```bash
cd ~/Developer/PENS/Devsecops/pmb-devsecops-lab
sed -n '77,83p' queries/incident-analysis.sql
```

Isi query:

```sql
-- 7. Preview data sebelum retensi. Jangan hapus tanpa review.
SELECT count(*) AS candidate_for_deletion
FROM logs.fluentbit
WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';

-- DELETE FROM logs.fluentbit
-- WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';
```

Cek tipe kolom dan kandidat:

```bash
source .env
docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c '\d logs.fluentbit'
docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c 'SHOW timezone;' \
  -c "SELECT count(*) AS older_than_7d FROM logs.fluentbit
      WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';"
```

### Hasil nyata

```text
 time | timestamp without time zone | not null
```

```text
 TimeZone
----------
 UTC

 older_than_7d
---------------
          6716
```

### Desain retensi 7 hari

Kebijakan harus eksplisit: **preview → amankan evidence → hapus bertahap → verifikasi**.

```sql
-- 1) Ukur dampak sebelum menghapus
SELECT count(*) AS kandidat,
       min(time) AS paling_lama,
       max(time) AS paling_baru
FROM logs.fluentbit
WHERE time < (CURRENT_TIMESTAMP AT TIME ZONE 'UTC') - INTERVAL '7 days';

-- 2) Ekspor kandidat ke file (evidence) sebelum dihapus
\copy (SELECT * FROM logs.fluentbit
       WHERE time < (CURRENT_TIMESTAMP AT TIME ZONE 'UTC') - INTERVAL '7 days')
TO '/tmp/fluentbit-retention-7d.csv' CSV HEADER;

-- 3) Hapus bertahap agar tidak mengunci tabel lama
DELETE FROM logs.fluentbit
WHERE time < (CURRENT_TIMESTAMP AT TIME ZONE 'UTC') - INTERVAL '7 days'
  AND time >= (CURRENT_TIMESTAMP AT TIME ZONE 'UTC') - INTERVAL '8 days';

-- 4) Verifikasi
SELECT count(*) FROM logs.fluentbit
WHERE time < (CURRENT_TIMESTAMP AT TIME ZONE 'UTC') - INTERVAL '7 days';
```

Jalankan harian (cron/Job), simpan log eksekusi, dan alarm jika jumlah kandidat tiba-tiba besar. Untuk volume besar, gunakan **partisi harian** dan `DROP PARTITION` (lebih murah daripada `DELETE` massal).

### Pertanyaan lanjutan: risiko `TIMESTAMP WITHOUT TIME ZONE`

`time` menyimpan **wall-clock tanpa offset**. Database saat ini `TimeZone = UTC`, sehingga `CURRENT_TIMESTAMP - INTERVAL '7 days'` dibandingkan sebagai timestamp UTC. Risiko:

1. **Salah zona waktu** — jika collector/host mengirim waktu lokal (mis. WIB UTC+7) tetapi database membandingkan dengan UTC, retensi bisa salah 7 jam: data dihapus terlalu cepat atau terlalu lama disimpan.
2. **Perubahan zona waktu / DST** — server atau session berubah zona, perbandingan bergeser; `TIMESTAMP WITHOUT TIME ZONE` tidak menyimpan konteks.
3. **Korelasi audit** — timestamp aplikasi memakai ISO-8601 UTC (`...Z`), sedangkan kolom `time` tidak menyimpan offset. Tanpa konvensi UTC eksplisit, urutan kejadian lintas service bisa menyesatkan.
4. **Ambigu saat investigasi** — dua event dengan wall-clock sama dari zona berbeda tidak dapat dibedakan.

Perbaikan:

- Simpan sebagai `TIMESTAMPTZ` (dengan offset), atau
- Tetapkan kontrak “semua waktu UTC” dan selalu tulis/query dengan `AT TIME ZONE 'UTC'`, serta dokumentasikan di schema.
- Untuk migrasi: `ALTER TABLE ... ALTER COLUMN time TYPE timestamptz USING time AT TIME ZONE 'UTC';`

---

## Bab 7 — Soal 12: Validasi rule sebelum dijalankan

### Demonstrasi

```bash
cd ~/Developer/PENS/Devsecops/lab-bab-07

# 1) Validasi konfigurasi + rule files
docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml

# 2) Unit test alert
docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus test rules /etc/prometheus/tests/rules.test.yml
```

### Hasil nyata

`check config`:

```text
Checking /etc/prometheus/prometheus.yml
  SUCCESS: 2 rule files found
 SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax

Checking /etc/prometheus/rules/recording-rules.yml
  SUCCESS: 3 rules found
Checking /etc/prometheus/rules/alert-rules.yml
  SUCCESS: 3 rules found
```

`test rules` (eval_time 2m):

```text
SUCCESS
```

### Apa yang dibuktikan masing-masing

| Perintah | Dibuktikan | **Tidak** dibuktikan |
|---|---|---|
| `promtool check config` | YAML valid; path `rule_files` ditemukan; sintaks PromQL dapat diparse; struktur rule valid | Rule benar-benar firing; target hidup; notifikasi terkirim |
| `promtool test rules` | Logika alert terhadap **series sintetis**: ekspresi, `for`, label, annotation, waktu evaluasi | Scrape nyata, jaringan, DNS, credential, Alertmanager, notifikasi |

`check config` adalah **validasi statis**; `test rules` adalah **unit test deterministik**. Keduanya tidak menggantikan runtime test (`up`, alert state, notifikasi) dan review manusia.

### Pertanyaan lanjutan: ubah `eval_time: 2m` menjadi `1m`

Ubah sementara:

```bash
cp prometheus/tests/rules.test.yml /tmp/rules.test.yml.bak
sed -i '' 's/eval_time: 2m/eval_time: 1m/' prometheus/tests/rules.test.yml  # macOS
docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus test rules /etc/prometheus/tests/rules.test.yml
cp /tmp/rules.test.yml.bak prometheus/tests/rules.test.yml
```

Hasil nyata:

```text
FAILED:
  alertname: TargetDown, time: 1m,
      exp:[...]
      got:[]
```

**Mengapa gagal:** `input_series` bernilai `'1 0 0 0'` pada interval 1 menit. `up` baru menjadi `0` pada `t=1m`. Alert memiliki `for: 1m`, sehingga pada `eval_time: 1m` alert masih **pending**, belum **firing**. Pada `eval_time: 2m`, kondisi sudah bertahan satu menit penuh → firing. Jadi test 1m gagal karena **waktu belum cukup untuk `for`**, bukan karena ekspresi salah. Jika `for: 0m`, eval_time 1m akan firing.

---

## Bab 7 — Soal 15: Recording rule CPU host

### Demonstrasi

Tampilkan rule:

```bash
grep -A6 'node_cpu_utilisation' prometheus/rules/recording-rules.yml
```

Query Prometheus:

```bash
curl -fsS --get \
  --data-urlencode 'query=instance:node_cpu_utilisation:ratio_rate5m * 100' \
  http://127.0.0.1:9090/api/v1/query | python3 -m json.tool

curl -fsS --get \
  --data-urlencode 'query=100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100' \
  http://127.0.0.1:9090/api/v1/query | python3 -m json.tool
```

### Hasil nyata

```text
recording rule : 80.17960331851856 %  (sample @ 1796129627.777)
manual query   : 79.12103321481486 %
selisih        : 1.059 poin persen
```

### Mengapa hasil bisa berbeda sedikit

1. **Waktu evaluasi berbeda.** Recording rule dievaluasi periodik (15 detik) dan nilainya adalah **snapshot**; query manual dihitung saat diminta. CPU berubah setiap saat.
2. **Alignmentscrape dan staleness.** Sampel dari node-exporter tiba setiap 15 detik; rule dan query dapat memakai titik awal/akhir window 5 menit yang tidak persis sama.
3. **Ekstrapolasi `rate()`.** Prometheus mengekstrapolasi rate di tepi window berdasarkan sampel yang tersedia; jumlah sampel di tepi dapat berbeda.
4. **Agregasi/label.** Rule memakai `avg by(instance)`; query manual memakai `avg` tanpa `by`. Pada satu instance hasilnya sama, tetapi pada banyak instance akan berbeda.
5. **Startup/partial series.** Saat node-exporter baru hidup, sebagian series CPU belum lengkap; rata-rata atas 8 vs 10 core dapat berbeda.
6. **Counter reset/restart.** Jika exporter restart, `rate()` menangani reset; timing dapat memengaruhi nilai awal.
7. **Pembulatan/unit.** Rule menghasilkan **rasio 0–1**; manual langsung dikali 100 menjadi persen. Selalu samakan unit sebelum membandingkan.

Cara membandingkan adil: gunakan timestamp yang sama, window yang sama (`[5m]`), agregasi yang sama (`avg by(instance)`), dan unit yang sama (`rule * 100`). Selisih kecil bukan otomatis bug; dokumentasikan resolusi scrape dan waktu observasi.

---

## Skenario PMB — Soal 24: Resilience logging saat `log-db` mati

### Demonstrasi (berhasil)

```bash
cd ~/Developer/PENS/Devsecops/pmb-devsecops-lab
source .env

# 1) Baseline
docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c 'SELECT count(*) FROM logs.fluentbit;'

# 2) Matikan backend log
docker compose stop log-db

# 3) Kirim transaksi baru saat log-db mati
bash -c 'source scripts/lib.sh; load_env; submit_application PAKETD-OUTAGE'
# catat X-Request-ID -> REQ-f56998e49a4c49d48e0b5ddf7c744fbe

# 4) Amati retry Fluent Bit
docker compose logs --since 20s fluent-bit | grep -iE 'retry|refused|error'

# 5) Hidupkan lagi
docker compose start log-db

# 6) Buktikan backlog terkirim
docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c 'SELECT count(*) FROM logs.fluentbit;'
```

### Hasil nyata

```text
rows before: 6766
fluent-bit retry/error lines: 18
rows after:  6803
```

Event untuk request outage:

```text
2026-12-01 12:56:16  registration-api     registration_submitted  INFO
2026-12-01 12:56:16  registration-api     http_request            INFO
2026-12-01 12:56:17  verification-worker  verification_started    INFO
2026-12-01 12:56:18  verification-worker  verification_completed  INFO
```

Semua 4 event yang dihasilkan saat `log-db` mati **berhasil terkirim** setelah `log-db` hidup. Ini membuktikan buffering + retry bekerja untuk outage singkat.

### Deteksi record ganda

```sql
WITH e AS (
  SELECT (data->>'log')::jsonb j
  FROM logs.fluentbit
  WHERE tag LIKE 'pmb.%'
    AND left(ltrim(data->>'log'), 1) = '{'
)
SELECT j->>'request_id' AS request_id,
       j->>'event' AS event,
       count(*) AS n
FROM e
WHERE j->>'request_id' = 'REQ-f56998e49a4c49d48e0b5ddf7c744fbe'
GROUP BY 1,2
ORDER BY 1,2;
```

Hasil: setiap event `n=1` → **tidak ada duplikasi** pada pengujian ini.

Cara lain: bandingkan jumlah event per `request_id` dengan jumlah event yang diharapkan (login, submit, started, completed), atau buat unique index pada fingerprint event:

```sql
CREATE UNIQUE INDEX CONCURRENTLY IF NOT EXISTS ux_fluentbit_event
ON logs.fluentbit ((data->>'log'), time, tag);
```

> Catatan: retry **dapat** menghasilkan duplikasi. Keberhasilan sekali uji tidak membuktikan exactly-once.

### Pertanyaan lanjutan: buffer Fluent Bit mencapai 256 MB

- Fluent Bit memiliki **memory buffer** dan (jika diaktifkan) **filesystem storage**. Saat batas tercapai, ia menerapkan **backpressure**: input dapat ditahan, chunk lama dibuang, atau record ditolak.
- Dengan `storage.total_limit_size 256M`, chunk yang melebihi batas akan **drop** (biasanya chunk tertua) dan metric `dropped_records`/`retries_failed` naik.
- Jika Docker logging driver bersifat **blocking**, container produsen dapat tertahan; dengan `fluentd-async: true`, log dapat dibuang saat buffer driver penuh.
- Dampak: **kehilangan evidence**, bukan hanya keterlambatan.
- Mitigasi: filesystem storage + kapasitas disk, alert pada `fluentbit_output_dropped_records_total` dan `fluentbit_output_retries_failed_total`, backend log HA, rate limit, dan pengujian beban.

---

## Ringkasan skor kesiapan

| Soal | Status | Bukti |
|---|---|---|
| Bab 6 Q4 | Siap | `\dp`, `\dn+`, `\du` + analisis over-privilege `CREATE` |
| Bab 6 Q9 | Siap | query retensi, tipe `timestamp without time zone`, 6716 kandidat |
| Bab 7 Q12 | Siap | check config SUCCESS; test 2m SUCCESS; 1m FAILED |
| Bab 7 Q15 | Siap | rule 80.18% vs manual 79.12%; analisis selisih |
| PMB Q24 | Siap | outage 5 dtk, 18 retry, 6766→6803, 4/4 event, 0 duplikat |

**Catatan lingkungan:** Docker Desktop macOS; Grafana memakai port **3001** karena 3000 dipakai proses lain; node-exporter tidak memakai propagasi `rslave` karena tidak didukung Docker Desktop. Keduanya dicatat sebagai adaptasi lingkungan, bukan perubahan logika.
