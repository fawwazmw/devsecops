# Runbook Demo Paket D — 25 Menit

**Fawwaz Mufid Wardaya · 3126640050 · Paket D**

Tujuan: demonstrasi langsung 5 soal Paket D di lab sendiri, dengan bukti output
nyata. Urutan di bawah sudah diuji dan totalnya ± 23–27 menit.

| Waktu | Bagian |
|---|---|
| 0–2' | Pembuka + cek kesiapan |
| 2–6' | Bab 6 Q4 — least privilege |
| 6–10' | Bab 6 Q9 — retensi |
| 10–15' | Bab 7 Q12 — promtool |
| 15–20' | Bab 7 Q15 — CPU rule |
| 20–26' | PMB Q24 — resilience |
| 26–27' | Penutup |

---

## 0. Sebelum mulai (2 menit)

Buka dua terminal atau satu terminal dengan urutan `cd`.

```bash
# Terminal 1 — Bab 6
cd ~/Developer/PENS/Devsecops/pmb-devsecops-lab
docker compose up -d
docker compose ps

# Terminal 2 — Bab 7
cd ~/Developer/PENS/Devsecops/lab-bab-07
docker compose up -d
docker compose ps
```

Cek cepat:

```bash
curl -fsS http://127.0.0.1:8080/healthz; echo
curl -fsS http://127.0.0.1:9090/-/ready; echo
curl -fsS http://127.0.0.1:3001/api/health; echo
```

Pastikan mode insiden `none`:

```bash
cd ~/Developer/PENS/Devsecops/pmb-devsecops-lab
bash -c 'source scripts/lib.sh; load_env; ./scripts/set-incident.sh none'
```

**Ucapkan:** “Saya mendemonstrasikan Paket D: dua soal Bab 6, dua soal Bab 7, dan satu skenario PMB. Semua bukti diambil dari lab yang berjalan, bukan dari cheatsheet.”

> Jika port 3000/9090/8088 bentrok: Grafana Bab 7 memakai **3001**; hentikan stack lain yang memakai port tersebut.

---

## 1. Bab 6 Q4 — Least privilege akun ingest (4 menit)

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

**Tunjukkan:**
- tabel: `fluentbit_writer=ar` → INSERT + SELECT.
- schema: `fluentbit_writer=UC` → USAGE + CREATE.
- role tanpa atribut superuser.

**Ucapkan:**
> “Akun ingest hanya perlu INSERT dan USAGE schema. SELECT dipakai untuk verifikasi. CREATE sebenarnya berlebih dan sebaiknya dicabut, karena writer tidak perlu membuat objek di schema logs.”

**Pertanyaan lanjutan — jawab singkat:**
> “Kalau writer bocor: penyerang bisa menyisipkan log palsu, membaca log, dan dengan CREATE membuat objek di schema — integritas log terancam, tetapi tidak bisa menghapus tabel. Kalau admin bocor: kendali penuh database, superuser, bisa COPY PROGRAM, dampaknya jauh lebih besar.”

**Perbaikan yang bisa ditunjukkan (opsional):**

```sql
REVOKE CREATE ON SCHEMA logs FROM fluentbit_writer;
GRANT USAGE ON SCHEMA logs TO fluentbit_writer;
```

---

## 2. Bab 6 Q9 — Kebijakan retensi (4 menit)

```bash
sed -n '77,83p' queries/incident-analysis.sql

source .env
docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c '\d logs.fluentbit'

docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c 'SHOW timezone;' \
  -c "SELECT count(*) AS older_than_7d FROM logs.fluentbit
      WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';"
```

**Tunjukkan:** `time` bertipe `timestamp without time zone`; timezone UTC; jumlah kandidat.

**Ucapkan:**
> “Query retensi sudah didokumentasikan, tetapi masih dikomentari. Kebijakan 7 hari harus preview, ekspor evidence, hapus bertahap, lalu verifikasi.”

**Query retensi yang benar (tunjukkan):**

```sql
SELECT count(*) FROM logs.fluentbit
WHERE time < (CURRENT_TIMESTAMP AT TIME ZONE 'UTC') - INTERVAL '7 days';

DELETE FROM logs.fluentbit
WHERE time < (CURRENT_TIMESTAMP AT TIME ZONE 'UTC') - INTERVAL '7 days'
  AND time >= (CURRENT_TIMESTAMP AT TIME ZONE 'UTC') - INTERVAL '8 days';
```

**Pertanyaan lanjutan — jawab:**
> “Karena `timestamp without time zone` tidak menyimpan offset. Jika collector menulis waktu lokal tetapi database membandingkan UTC, retensi bisa bergeser 7 jam; DST dan perubahan timezone juga menggeser batas. Solusinya `timestamptz` atau kontrak UTC eksplisit dengan `AT TIME ZONE 'UTC'`.”

---

## 3. Bab 7 Q12 — Validasi rule (5 menit)

```bash
cd ~/Developer/PENS/Devsecops/lab-bab-07

docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml

docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus test rules /etc/prometheus/tests/rules.test.yml
```

**Tunjukkan:** `SUCCESS: 2 rule files found`, 3 rules per file, dan `SUCCESS` pada test.

**Ucapkan:**
> “`check config` membuktikan YAML dan sintaks PromQL valid, path rule ditemukan. Tetapi ia tidak membuktikan alert firing. `test rules` menjalankan series sintetis dan memeriksa logika alert, `for`, label, dan annotation. Keduanya tidak menggantikan uji runtime dan notifikasi.”

**Ubah eval_time menjadi 1m:**

```bash
cp prometheus/tests/rules.test.yml /tmp/rules.test.yml.bak
sed -i '' 's/eval_time: 2m/eval_time: 1m/' prometheus/tests/rules.test.yml
docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus test rules /etc/prometheus/tests/rules.test.yml
cp /tmp/rules.test.yml.bak prometheus/tests/rules.test.yml
```

**Tunjukkan:** `FAILED ... time: 1m ... got:[]`.

**Jelaskan:**
> “`up` baru 0 pada menit pertama. Alert punya `for: 1m`, jadi pada eval_time 1m masih pending, belum firing. Butuh eval_time 2m. Ini membuktikan unit test benar-benar mengevaluasi `for`, bukan hanya ekspresi.”

---

## 4. Bab 7 Q15 — Recording rule CPU (5 menit)

```bash
grep -A6 'node_cpu_utilisation' prometheus/rules/recording-rules.yml

curl -fsS --get \
  --data-urlencode 'query=instance:node_cpu_utilisation:ratio_rate5m * 100' \
  http://127.0.0.1:9090/api/v1/query | python3 -m json.tool

curl -fsS --get \
  --data-urlencode 'query=100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100' \
  http://127.0.0.1:9090/api/v1/query | python3 -m json.tool
```

**Tunjukkan nilai:** rule ±80,18% vs manual ±79,12% (selisih ±1,06 pp; angka berubah sesuai beban).

**Ucapkan:**
> “Rule menyimpan rasio 0–1, jadi dikali 100 untuk persen. Selisih kecil wajar karena rule adalah snapshot evaluasi 15 detik, sedangkan query manual dihitung saat diminta. Selain itu ada perbedaan alignment scrape, ekstrapolasi rate, dan agregasi label.”

**Pertanyaan lanjutan — sebutkan 3–4 penyebab:**
1. waktu evaluasi/refresh berbeda;
2. sampel scrape tiba pada waktu berbeda (jitter/staleness);
3. `rate()` mengekstrapolasi di tepi window 5 menit;
4. agregasi `avg by(instance)` vs `avg`;
5. startup/partial series atau counter reset.

**Cara membandingkan adil:**
> “Samakan unit (`rule*100`), timestamp, window `[5m]`, dan agregasi `avg by(instance)`.”

---

## 5. PMB Q24 — Resilience logging (6 menit)

```bash
cd ~/Developer/PENS/Devsecops/pmb-devsecops-lab
source .env

# baseline
docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c 'SELECT count(*) FROM logs.fluentbit;'

# matikan backend log
docker compose stop log-db

# transaksi baru saat backend mati
bash -c 'source scripts/lib.sh; load_env; submit_application PAKETD-DEMO'
# catat X-Request-ID yang tercetak

# retry terlihat
docker compose logs --since 20s fluent-bit | grep -iE 'retry|refused|error'

# hidupkan kembali
docker compose start log-db

# buktikan backlog
docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c 'SELECT count(*) FROM logs.fluentbit;'
```

**Tunjukkan:** jumlah record naik setelah restart; event request muncul.

**Query event + duplikasi:**

```sql
WITH e AS (
  SELECT time, (data->>'log')::jsonb j
  FROM logs.fluentbit
  WHERE tag LIKE 'pmb.%'
    AND left(ltrim(data->>'log'), 1) = '{'
)
SELECT time, j->>'service' service, j->>'event' event, j->>'severity' sev
FROM e
WHERE j->>'request_id' = 'REQ-GANTI-DENGAN-ID'
ORDER BY time;

WITH e AS (
  SELECT (data->>'log')::jsonb j
  FROM logs.fluentbit
  WHERE tag LIKE 'pmb.%'
    AND left(ltrim(data->>'log'), 1) = '{'
)
SELECT j->>'request_id', j->>'event', count(*) n
FROM e
WHERE j->>'request_id' = 'REQ-GANTI-DENGAN-ID'
GROUP BY 1,2 ORDER BY 1,2;
```

**Ucapkan:**
> “Saat log-db mati, Fluent Bit melakukan retry. Setelah hidup, backlog terkirim; jumlah record naik dan event request lengkap. Deteksi duplikat dilakukan dengan GROUP BY request_id, event dan membandingkan count; pada uji ini semua 1, tetapi retry tetap bisa menduplikasi.”

**Pertanyaan lanjutan — buffer 256 MB:**
> “Saat buffer mencapai batas, terjadi backpressure; chunk lama/drop, metrik `dropped_records` dan `retries_failed` naik. Dengan async driver, log bisa hilang. Mitigasi: filesystem storage, disk cukup, alert pada metrik drop, backend HA, dan uji beban.”

---

## 6. Penutup (1 menit)

> “Paket D selesai: Q4 least privilege, Q9 retensi, Q12 promtool, Q15 recording rule, dan Q24 resilience. Bukti tersimpan di `paket-D/evidence`, `lab-bab-07/reports`, dan `reports/` Bab 6.”

---

## Jika ada masalah saat demo

| Gejala | Perbaikan cepat |
|---|---|
| `log-db` tidak start | `docker compose ps`; `docker compose logs log-db`; pastikan `.env` ada |
| Event Q24 tidak muncul | Outage terlalu lama/buffer penuh; ulangi dengan stop <5 detik; jelaskan metrik drop |
| Grafana 3000 bentrok | Sudah dipetakan ke **3001**; cek `docker compose ps` |
| Prometheus target down | `curl 127.0.0.1:9090/api/v1/targets`; pastikan node-exporter up |
| `promtool` tidak ada | Jalankan lewat container `prom/prometheus` (bukan host) |
| Q15 belum ada data | Tunggu 30–60 detik setelah stack hidup agar `rate[5m]` punya cukup sampel |
| Q12 test 1m “gagal” | Itu memang hasil yang diharapkan; jelaskan `for: 1m` |
