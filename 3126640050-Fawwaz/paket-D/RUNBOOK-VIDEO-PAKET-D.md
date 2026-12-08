# Runbook Video Paket D — 12–15 Menit

**Fawwaz Mufid Wardaya · 3126640050 · Paket D**

Dokumen ini adalah versi **untuk direkam**, bukan interview. Isi soal sama dengan
`RUNBOOK-DEMO-PAKET-D.md`, tetapi lebih ringkas, ada urutan take, dan tidak
menampilkan langkah setup yang membosankan.

Target: **12–15 menit**, 1080p, Unlisted.

| Waktu | Scene |
|---|---|
| 0:00–0:40 | Pembuka |
| 0:40–3:10 | Q4 — least privilege |
| 3:10–5:30 | Q9 — retensi |
| 5:30–8:00 | Q12 — promtool |
| 8:00–10:40 | Q15 — recording rule |
| 10:40–14:00 | Q24 — resilience |
| 14:00–14:40 | Penutup |

---

## Sebelum merekam (jangan direkam)

```bash
# Bab 6
cd ~/Developer/PENS/Devsecops/pmb-devsecops-lab
docker compose up -d
docker compose ps
bash -c 'source scripts/lib.sh; load_env; ./scripts/set-incident.sh none'

# Bab 7
cd ~/Developer/PENS/Devsecops/lab-bab-07
docker compose up -d
docker compose ps
```

Cek:

```bash
curl -fsS http://127.0.0.1:8080/healthz; echo
curl -fsS http://127.0.0.1:9090/-/ready; echo
curl -fsS http://127.0.0.1:3001/api/health; echo
```

Tunggu **60 detik** agar `rate[5m]` punya cukup sampel.

Siapkan terminal:
- font 16–18 pt, jendela lebar;
- `clear` di awal setiap scene;
- jangan pernah `cat .env` atau `cat secrets/app_secret.txt`;
- tutup notifikasi.

---

## Scene 1 — Pembuka (0:00–0:40)

Tampilkan prompt bersih.

**Ucapkan:**

> “Saya Fawwaz Mufid Wardaya, NRP 3126640050, Paket D. Video ini mendemonstrasikan lima soal: least privilege akun ingest dan retensi dari Bab 6, validasi rule dan recording rule CPU dari Bab 7, serta resilience logging Portal PMB. Semua output diambil dari lab yang berjalan.”

Jangan tunjukkan Bab 8. Ini video terpisah.

---

## Scene 2 — Q4 Least privilege (0:40–3:10)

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

**Tunjuk:** `fluentbit_writer=ar` dan `=UC`.

**Ucapkan:**

> “Writer hanya punya INSERT dan SELECT pada tabel, serta USAGE dan CREATE pada schema. Tidak ada UPDATE, DELETE, atau TRUNCATE. CREATE sebenarnya berlebih; writer tidak perlu membuat objek. Rekomendasinya cabut CREATE, sisakan USAGE dan INSERT.”

**Follow-up (singkat):**

> “Kalau writer bocor, penyerang bisa menyisipkan log palsu dan membaca log. Kalau admin bocor, itu superuser — bisa mengubah seluruh database dan menjalankan COPY PROGRAM. Dampaknya jauh lebih besar.”

**Opsional, tunjukkan perbaikan:**

```sql
REVOKE CREATE ON SCHEMA logs FROM fluentbit_writer;
GRANT USAGE ON SCHEMA logs TO fluentbit_writer;
```

---

## Scene 3 — Q9 Retensi (3:10–5:30)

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

**Tunjuk:** `timestamp without time zone`, `UTC`, jumlah kandidat.

**Ucapkan:**

> “Query retensi sudah ada tetapi masih dikomentari. Kebijakan 7 hari harus preview, ekspor evidence, hapus bertahap, verifikasi. Karena kolom time tidak menyimpan zona waktu, retensi bisa bergeser jika collector menulis waktu lokal sementara database memakai UTC. Solusinya timestamptz atau kontrak UTC eksplisit.”

Tunjukkan query yang benar (tidak perlu dieksekusi):

```sql
DELETE FROM logs.fluentbit
WHERE time < (CURRENT_TIMESTAMP AT TIME ZONE 'UTC') - INTERVAL '7 days'
  AND time >= (CURRENT_TIMESTAMP AT TIME ZONE 'UTC') - INTERVAL '8 days';
```

---

## Scene 4 — Q12 promtool (5:30–8:00)

```bash
cd ~/Developer/PENS/Devsecops/lab-bab-07

docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml

docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus test rules /etc/prometheus/tests/rules.test.yml
```

**Tunjuk:** `SUCCESS` config dan test.

**Ucapkan:**

> “check config membuktikan YAML, path rule, dan sintaks PromQL valid. test rules membuktikan logika alert terhadap series sintetis: ekspresi, for, label, annotation. Keduanya tidak membuktikan target hidup atau notifikasi terkirim.”

**Uji 1m:**

```bash
cp prometheus/tests/rules.test.yml /tmp/rules.test.yml.bak
sed -i '' 's/eval_time: 2m/eval_time: 1m/' prometheus/tests/rules.test.yml
docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus test rules /etc/prometheus/tests/rules.test.yml
cp /tmp/rules.test.yml.bak prometheus/tests/rules.test.yml
```

**Tunjuk:** `FAILED ... got:[]`.

**Ucapkan:**

> “Gagal karena up baru 0 pada menit pertama, sedangkan alert punya for 1m. Pada eval_time 1m masih pending. Butuh 2m. Ini membuktikan unit test benar-benar menguji durasi for.”

---

## Scene 5 — Q15 CPU rule (8:00–10:40)

```bash
grep -A6 'node_cpu_utilisation' prometheus/rules/recording-rules.yml

curl -fsS --get \
  --data-urlencode 'query=instance:node_cpu_utilisation:ratio_rate5m * 100' \
  http://127.0.0.1:9090/api/v1/query | python3 -m json.tool

curl -fsS --get \
  --data-urlencode 'query=100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100' \
  http://127.0.0.1:9090/api/v1/query | python3 -m json.tool
```

**Tunjuk:** dua nilai persen dan selisihnya (angka berubah sesuai beban).

**Ucapkan:**

> “Rule menyimpan rasio 0 sampai 1, jadi dikali 100. Selisih kecil wajar: rule adalah snapshot evaluasi 15 detik, query manual dihitung saat diminta. Penyebab lain: alignment scrape, ekstrapolasi rate di tepi window, agregasi avg by instance versus avg, dan partial series saat startup.”

**Follow-up:**

> “Cara membandingkan adil: unit sama, timestamp sama, window 5 menit sama, agregasi sama.”

---

## Scene 6 — Q24 Resilience (10:40–14:00)

```bash
cd ~/Developer/PENS/Devsecops/pmb-devsecops-lab
source .env

before=$(docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" -tAc 'SELECT count(*) FROM logs.fluentbit;')
echo "rows before: $before"

docker compose stop log-db

rid=$(bash -c 'source scripts/lib.sh; load_env; submit_application PAKETD-VIDEO' | tail -1)
echo "request: $rid"

docker compose logs --since 20s fluent-bit | grep -iE 'retry|refused|error' | head -5

docker compose start log-db
sleep 10

docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c 'SELECT count(*) FROM logs.fluentbit;'

docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" \
  -c "WITH e AS (SELECT time,(data->>'log')::jsonb j FROM logs.fluentbit WHERE tag LIKE 'pmb.%' AND left(ltrim(data->>'log'),1)='{') SELECT time,j->>'service' service,j->>'event' event,j->>'severity' sev FROM e WHERE j->>'request_id'='$rid' ORDER BY time;"
```

**Tunjuk:** jumlah record naik, 4 event muncul.

**Ucapkan:**

> “Saat log-db mati, Fluent Bit retry. Setelah hidup, backlog terkirim. Saya deteksi duplikat dengan GROUP BY request_id dan event; pada uji ini semua satu, tetapi retry tetap bisa menduplikasi. Kalau buffer 256 MB penuh, terjadi backpressure dan record bisa drop; metrik dropped_records dan retries_failed harus dipantau.”

**Follow-up:** sebut mitigasi: filesystem storage, disk, alert, backend HA.

---

## Scene 7 — Penutup (14:00–14:40)

> “Paket D selesai: Q4 least privilege, Q9 retensi, Q12 promtool, Q15 recording rule, Q24 resilience. Bukti ada di paket-D/evidence. Terima kasih.”

---

## Editing

- Rekam per scene; gabungkan, potong jeda.
- Jangan potong bagian `FAILED ... got:[]` (itu bukti Q12).
- Jangan potong output 4 event Q24.
- Tambahkan judul di awal:

  **“Ujian Praktik DevSecOps Bab 6–7 — Paket D — 3126640050”**

## Upload

- Judul: **Ujian Praktik DevSecOps Bab 6–7 — Paket D — Fawwaz Mufid Wardaya**
- Visibility: **Unlisted**
- Deskripsi: daftar 5 soal + timestamp scene.
- Jangan masukkan password/secret ke deskripsi.
- Setelah upload, kirim link ke dosen.

## Checklist

- [ ] Q4 menunjukkan `\dp`, `\dn+`, `\du`.
- [ ] Q9 menunjukkan tipe `timestamp without time zone` dan query retensi.
- [ ] Q12 menunjukkan SUCCESS 2m dan FAILED 1m.
- [ ] Q15 menunjukkan dua nilai CPU + penjelasan selisih.
- [ ] Q24 menunjukkan stop, retry, start, kenaikan count, 4 event.
- [ ] Tidak ada secret terlihat.
- [ ] Durasi 12–15 menit.
