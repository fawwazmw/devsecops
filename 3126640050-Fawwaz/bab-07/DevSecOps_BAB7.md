---

# LAPORAN RESMI PRAKTIKUM
## DevSecOps — Bab 7
*Monitoring Resource dengan Prometheus, Node Exporter, dan Grafana*
*Studi Kasus: Validasi Rule dan Recording Rule CPU Host*

**Nama : Fawwaz Mufid Wardaya**  
**Kelas : D4 Teknik Informatika B**  
**NRP : 3126640050**  
*PROGRAM STUDI TEKNIK INFORMATIKA*
*DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER*
*POLITEKNIK ELEKTRONIKA NEGERI SURABAYA*
*2026*

---

## Pendahuluan

### Latar Belakang

Logging menjawab “mengapa” melalui event, sedangkan monitoring menjawab “apa yang
sedang terjadi” melalui time-series. Pada lingkungan container, metrik host dan
container berubah cepat; tanpa pengukuran periodik, tim operasi hanya dapat
menyimpulkan keadaan dari status container yang sering menyesatkan. Prometheus
mengumpulkan metrik dengan model pull, menyimpannya sebagai time-series, dan
menyediakan PromQL untuk agregasi. Grafana memvisualisasikan data tersebut, tetapi
tidak memperbaiki data yang salah atau tidak lengkap.

Praktikum ini membangun stack Prometheus + Node Exporter + Grafana, memvalidasi
rule sebelum dijalankan, membandingkan recording rule CPU dengan perhitungan
manual, dan menguji alert `TargetDown` secara runtime.

### Rumusan Masalah

1. Bagaimana memastikan target Prometheus benar-benar discrape dan sehat?
2. Apa yang dibuktikan `promtool check config` dan `promtool test rules`, serta apa yang tidak?
3. Mengapa hasil recording rule CPU dapat berbeda sedikit dari perhitungan manual?
4. Bagaimana membuktikan alert benar-benar berubah state, bukan hanya ada di file?
5. Risiko apa yang tetap ada pada stack monitoring laboratorium?

### Batasan

Pengujian dilakukan pada Docker Desktop macOS. Grafana dipetakan ke
`127.0.0.1:3001` karena port 3000 sudah dipakai proses lain. Node Exporter
tidak memakai propagasi mount `rslave` karena Docker Desktop tidak mendukungnya.
Stack inti yang dijalankan: Prometheus, Node Exporter, dan Grafana; cAdvisor
tidak diaktifkan pada eksekusi ini karena membutuhkan `privileged: true` dan
tidak diperlukan untuk soal yang diuji.

---

## Pembahasan

### Dasar Teori

Prometheus melakukan **scrape** endpoint `/metrics` secara periodik. Setiap
time-series dibentuk oleh nama metrik dan label; label berdimensi tinggi
(request ID, user ID) meningkatkan cardinality dan biaya query. Counter hanya
bertambah sehingga harus dibaca dengan `rate()`, bukan nilai mentah. Gauge naik
dan turun; histogram memungkinkan estimasi quantile.

**Recording rule** membuat time-series turunan agar query dashboard konsisten dan
tidak diulang. **Alert rule** mengevaluasi ekspresi dan berubah state
`inactive → pending → firing` setelah kondisi bertahan selama `for`. `up = 1`
hanya membuktikan endpoint berhasil discrape, bukan bahwa fungsi bisnis sehat.
`promtool check config` memvalidasi konfigurasi dan sintaks; `promtool test rules`
menguji logika alert terhadap series sintetis. Keduanya tidak menggantikan uji
runtime, jaringan, dan notifikasi.

### Praktikum 1 — Stack dan Target

```bash
cd lab-bab-07
docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:9090/-/ready
curl -fsS http://127.0.0.1:3001/api/health
```

Hasil: tiga service berjalan; Prometheus `127.0.0.1:9090`, Grafana
`127.0.0.1:3001`, Node Exporter hanya di jaringan internal. Dua target
(`prometheus`, `node-exporter`) berstatus **up**.

![Stack dan target Prometheus](assets/bab7-ps-targets.png)

*Gambar 1. Stack monitoring berjalan dan kedua target berstatus up.*

### Praktikum 2 — PromQL dan Recording Rule CPU

Recording rule:

```yaml
- record: instance:node_cpu_utilisation:ratio_rate5m
  expr: |
    1 - avg by (instance) (
      rate(node_cpu_seconds_total{mode="idle"}[5m])
    )
```

Query pembanding:

```promql
instance:node_cpu_utilisation:ratio_rate5m * 100
```

```promql
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100
```

Hasil nyata pada satu waktu pengamatan:

| Sumber | Nilai |
|---|---:|
| Recording rule × 100 | **80,1796 %** |
| Hitung manual | **79,1210 %** |
| Selisih | **1,059 poin persen** |

![Recording rule vs manual](assets/bab7-q15.png)

*Gambar 2. Nilai recording rule dan perhitungan manual berbeda tipis.*

Penyebab perbedaan: rule adalah **snapshot** evaluasi 15 detik; query manual
dihitung saat diminta. Selain itu ada perbedaan alignment scrape, ekstrapolasi
`rate()` di tepi window 5 menit, agregasi `avg by(instance)` vs `avg`, serta
kemungkinan partial series saat startup. Perbandingan yang adil harus menyamakan
timestamp, window, agregasi, dan unit.

### Praktikum 3 — Validasi Rule dengan promtool

```bash
docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml

docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus test rules /etc/prometheus/tests/rules.test.yml
```

`check config` → **SUCCESS** (2 rule files, 3 rule per file). `test rules`
dengan `eval_time: 2m` → **SUCCESS**.

![promtool check dan test](assets/bab7-promtool.png)

*Gambar 3. Validasi konfigurasi dan unit test alert.*

Setelah `eval_time` diubah menjadi **1m**, hasilnya **FAILED** dengan `got:[]`.
Penyebabnya: `up` baru bernilai 0 pada menit pertama, sedangkan alert memiliki
`for: 1m`; pada `eval_time: 1m` alert masih **pending**, belum firing. Ini
membuktikan unit test benar-benar mengevaluasi durasi `for`, bukan hanya ekspresi.

### Praktikum 4 — Alert TargetDown Runtime

```bash
docker compose stop node-exporter
# tunggu ±80 detik
curl -fsS http://127.0.0.1:9090/api/v1/alerts
docker compose start node-exporter
```

Hasil: alert `TargetDown` berubah menjadi **firing** dengan label
`job=node-exporter`, `instance=node-exporter:9100`; setelah Node Exporter hidup
kembali, kedua target kembali **up**.

![Alert TargetDown](assets/bab7-alert.png)

*Gambar 4. Alert firing saat target mati dan pulih setelah target hidup.*

Unit test membuktikan logika; runtime test membuktikan target, jaringan, dan
evaluasi nyata. Notifikasi ke Alertmanager tidak diuji pada lab ini dan dicatat
sebagai residual risk.

### Keamanan dan Residual Risk

- Endpoint exporter tidak dipublikasikan ke host; hanya Prometheus dan Grafana
  yang dapat diakses dari loopback.
- Grafana memakai admin credential dari `.env` dan sign-up/anonim dimatikan;
  credential masih file-based, belum secret manager.
- `TargetDown` mengandalkan `up`; aplikasi bisa tetap “up” tetapi gagal secara
  bisnis. Diperlukan metrik aplikasi/SLO.
- cAdvisor tidak dijalankan; metrik container belum tersedia pada demo ini.
- Cardinality perlu dikendalikan; label request ID/user ID tidak boleh masuk metrik.
- Notifikasi, TLS, RBAC, dan retensi Prometheus belum diuji.

---

## Evaluasi dan Kesimpulan

1. **Metrics vs logs?** Metrics berupa angka time-series untuk tren/alert;
   logs berupa event detail untuk penyebab. Keduanya saling melengkapi.
2. **Counter vs rate?** Counter hanya naik dan dapat reset; `rate()` menghitung
   laju per detik pada window, sehingga lebih bermakna daripada nilai mentah.
3. **Arti `up=1`?** Scrape berhasil, bukan bukti aplikasi memenuhi fungsi bisnis.
   Target bisa up tetapi error rate tinggi atau dependency gagal.
4. **Risiko cardinality?** Label berdimensi tinggi (user/request ID) memperbanyak
   series, memori, storage, dan biaya query; gunakan log/trace untuk dimensi itu.
5. **Akses aman?** Batasi endpoint ke network internal, autentikasi/TLS untuk UI,
   secret manager untuk credential, dan audit akses.

**Kesimpulan:** stack monitoring berhasil dijalankan; kedua target up; recording
rule CPU tervalidasi dengan selisih ±1,06 pp dari hitungan manual yang dijelaskan;
`promtool check config` dan `test rules` membuktikan validitas statis dan logika
alert; `TargetDown` terbukti firing dan pulih secara runtime. Validasi statis
tidak menggantikan uji runtime, dan monitoring tetap memerlukan metrik aplikasi
serta kontrol akses yang memadai.

## Daftar Pustaka

1. Materi Ajar DevOps (DevSecOps Terintegrasi) — Bab 7. Politeknik Elektronika Negeri Surabaya, 2026.
2. Cheatsheet Bab 7 — Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana, 2026.
3. Prometheus. Documentation — PromQL, recording rules, alerting, promtool. https://prometheus.io/docs/ (1 Desember 2026).
4. Grafana Labs. Provisioning datasources dan dashboards. https://grafana.com/docs/ (1 Desember 2026).
5. Docker. Compose Specification. https://docs.docker.com/compose/ (1 Desember 2026).
