# Paket D — Ujian Praktik DevSecOps Bab 6–7

**Fawwaz Mufid Wardaya · 3126640050 · D4 Teknik Informatika B**

Materi lengkap untuk Paket D:

| Berkas | Isi |
|---|---|
| [JAWABAN-PAKET-D.md](JAWABAN-PAKET-D.md) | Jawaban lengkap 5 soal + pertanyaan lanjutan, dengan output nyata |
| [RUNBOOK-DEMO-PAKET-D.md](RUNBOOK-DEMO-PAKET-D.md) | Urutan demo 25 menit, perintah, narasi, dan fallback |
| `evidence/` | Output mentah Q4, Q9, Q12, Q15, Q24 |

## Paket D

| Bagian | Nomor | Topik | Bukti |
|---|---|---|---|
| Bab 6 | 4 | Least privilege akun ingest | `q4-*.txt` |
| Bab 6 | 9 | Kebijakan retensi | `q9-*.txt` |
| Bab 7 | 12 | Validasi rule | `q12-*.txt` |
| Bab 7 | 15 | Recording rule CPU | `q15-*.json`, `q15-summary.txt` |
| PMB | 24 | Resilience logging | `q24-*.txt` |

## Hasil kunci

- **Q4:** `fluentbit_writer=ar` (INSERT+SELECT) pada tabel, `UC` (USAGE+CREATE) pada schema.
  `CREATE` berlebih dan direkomendasikan dicabut.
- **Q9:** `time` bertipe `timestamp without time zone`; server UTC; 6716 record
  lebih tua dari 7 hari saat pengujian.
- **Q12:** `promtool check config` SUCCESS; `test rules` eval_time **2m SUCCESS**;
  eval_time **1m FAILED** (`got:[]`) karena `for: 1m`.
- **Q15:** recording rule **80,18%** vs manual **79,12%** (selisih 1,06 pp);
  dijelaskan oleh waktu evaluasi, scrape alignment, ekstrapolasi rate, dan agregasi.
- **Q24:** outage 5 detik; 18 baris retry; record **6766 → 6803**; 4/4 event
  terkirim; 0 duplikat.

## Lab yang dipakai

| Lab | Lokasi | Peran |
|---|---|---|
| Bab 6 | `pmb-devsecops-lab/` | Q4, Q9, Q24 |
| Bab 7 | `lab-bab-07/` | Q12, Q15 |

## Catatan lingkungan

- Docker Desktop macOS.
- Grafana Bab 7 memakai **127.0.0.1:3001** (port 3000 dipakai proses lain).
- Node Exporter tidak memakai propagasi mount `rslave` karena Docker Desktop
  tidak mendukungnya; ini adaptasi lingkungan, bukan perubahan logika.
- Stack Bab 6 dan Bab 7 sedang berjalan saat bukti diambil.
