# Cheatsheet Interview Ujian Praktik DevSecOps — Bab 6 & Bab 7

Rujukan cepat demonstrasi, penjelasan inti, dan jawaban pertanyaan lanjutan untuk 25 soal ujian praktik (Bab 6: Centralized Logging, Bab 7: Monitoring, dan Studi Kasus Portal PMB).

> **Catatan:** Evidence harus berasal dari terminal/UI lab Anda sendiri saat sesi berlangsung.

---

## Ringkasan Paket Soal

| Paket | Bab 6 | Bab 7 | Skenario PMB |
|---|---|---|---|
| **A** | 1, 5 | 13, 17 | 21 |
| **B** | 2, 6 | 11, 16 | 22 |
| **C** | 3, 8 | 14, 18 | 23 |
| **D** | 4, 9 | 12, 15 | 24 |
| **E** | 7, 10 | 19, 20 | 25 |

---

## Bab 6 — Centralized Logging (Fluent Bit & PostgreSQL)

### 1. Alur log end-to-end
- **Demonstrasi:**
  ```bash
  cd ~/docker-lab/bab-6
  docker compose ps --all
  ```
- **Penjelasan inti:**
  1. Container generator (`generator-auth`, `generator-api`, `generator-worker`) menulis JSON ke `stdout`.
  2. **Docker Engine** (bukan container) menjalankan logging driver `fluentd` dan mengirim event via Forward protocol ke `127.0.0.1:24224` (`fluentd-async: "true"`).
  3. **Fluent Bit** menerima di `[INPUT] forward` (buffer memori `Mem_Buf_Limit 10M` + filesystem `/var/log/flb-storage`), lalu mem-flush tiap `1s` melalui jaringan internal `logging-net` ke `[OUTPUT] pgsql` (`postgres-db:5432`).
  4. **PostgreSQL** menyimpan record ke tabel `logs.fluentbit` (`tag`, `time`, `data` bertipe `JSONB`).
- **Pertanyaan lanjutan:** *Apa yang terjadi jika `fluentd-address` diganti menjadi `fluent-bit:24224`?*
  - **Gagal terhubung.** Logging driver dijalankan oleh **Docker Engine di host**, bukan di dalam jaringan internal `logging-net`, sehingga host tidak bisa me-resolve nama service Compose `fluent-bit`. Karena `fluentd-async: "true"`, container tetap start, tetapi log tidak pernah sampai ke Fluent Bit.

### 2. Verifikasi record dan JSONB
- **Demonstrasi:**
  ```bash
  set -a; source .env; set +a
  docker compose exec -T postgres-db psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "
  SELECT tag, count(*) AS total FROM logs.fluentbit GROUP BY tag ORDER BY total DESC, tag;
  SELECT pg_typeof(data), count(*) FROM logs.fluentbit GROUP BY pg_typeof(data);"
  ```
- **Penjelasan inti:**
  - `container_name` dan `source` adalah metadata Docker logging driver yang disimpan sebagai key tingkat atas di kolom `data` (`JSONB`): `data ->> 'container_name'`, `data ->> 'source'`.
  - Isi log aplikasi disimpan sebagai string JSON mentah di key `data ->> 'log'`.
- **Pertanyaan lanjutan:** *Bagaimana membuat `severity` bisa di-query sebagai field tersendiri?*
  - Tambahkan `[FILTER] parser` di `fluent-bit.conf` dengan `Key_Name log` dan parser `Format json` (`Reserve_Data On`), atau di PostgreSQL gunakan operator JSONB/generated column setelah `data ->> 'log'` di-cast ke `jsonb`: `(data ->> 'log')::jsonb ->> 'severity'`.

### 3. Konfigurasi output PostgreSQL
- **Demonstrasi:**
  ```bash
  cat fluent-bit/fluent-bit.conf
  docker compose exec -T postgres-db psql -U "$FLUENTBIT_DB_USER" -d "$POSTGRES_DB" -c "SHOW search_path;"
  ```
- **Penjelasan inti:**
  - Plugin `out_pgsql` Fluent Bit 4.2 tidak mendukung opsi `Schema` maupun `Timestamp_Key`; ia hanya menulis ke `Table fluentbit` pada schema aktif.
  - Di `init/01-init-logging.sh`, role `fluentbit_user` diatur `ALTER ROLE fluentbit_user IN DATABASE labdb SET search_path TO logs, public;`, sehingga tabel `fluentbit` otomatis mengarah ke `logs.fluentbit`.
- **Pertanyaan lanjutan:** *Muncul galat `relation fluentbit does not exist`. Apa saja yang Anda periksa?*
  1. `SHOW search_path;` sebagai `fluentbit_user` (harus memuat `logs`).
  2. `\dt logs.*` untuk memastikan tabel `logs.fluentbit` sudah dibuat.
  3. Apakah `init/01-init-logging.sh` sempat berjalan (PostgreSQL hanya menjalankan `/docker-entrypoint-initdb.d/` saat volume `pg-data` masih kosong).
  4. Privilege `USAGE` pada schema `logs` dan `INSERT` pada `logs.fluentbit`.

### 4. Least privilege akun ingest
- **Demonstrasi:**
  ```bash
  docker compose exec -T postgres-db psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "\dp logs.fluentbit" -c "\dn+ logs"
  ```
- **Penjelasan inti:**
  - `fluentbit_user` bukan superuser; hanya memiliki `USAGE, CREATE` pada schema `logs`, `SELECT, INSERT` pada `logs.fluentbit`, dan `SELECT` pada view `logs.recent_logs`.
  - Tidak punya hak `UPDATE`, `DELETE`, atau `DROP` pada data log, serta tidak bisa mengakses database/schema lain. *(Catatan: `CREATE` di schema `logs` hanya untuk bootstrap tabel plugin; di produksi idealnya dicabut setelah tabel stabil.)*
- **Pertanyaan lanjutan:** *Apa beda dampaknya bila kredensial `fluentbit_user` bocor dibanding kredensial admin (`labadmin`)?*
  - **`fluentbit_user` bocor:** penyerang hanya bisa membaca/menyisipkan log palsu ke `logs.fluentbit` (tidak bisa menghapus jejak log lama via `DELETE`/`DROP` atau mengambil alih database lain).
  - **Admin bocor:** penyerang menguasai seluruh cluster DB (bisa `DROP TABLE`, menghapus bukti/log, mengubah role, membaca seluruh data sensitif).

### 5. Buffering saat backend mati
- **Demonstrasi:**
  ```bash
  ./scripts/test-buffering.sh
  # Di terminal lain saat PostgreSQL stop:
  docker compose logs --tail 200 fluent-bit
  ```
- **Penjelasan inti:**
  - Saat `postgres-db` berhenti, log Fluent Bit menampilkan error koneksi/retry (`cannot connect` / `retry`), namun container `fluent-bit` tetap `Up`.
  - **Buffer yang bekerja:** buffer **filesystem** Fluent Bit (`storage.type filesystem` di `/var/log/flb-storage`, batas `storage.total_limit_size 256M`) menahan chunk yang gagal dikirim hingga `postgres-db` kembali `healthy`, lalu melakukan flush ulang.
- **Pertanyaan lanjutan:** *Mengapa kriteria PASS pengujian ini bukan "tidak ada pesan galat"?*
  - Karena kegagalan koneksi ke PostgreSQL yang sengaja dimatikan **memang harus terlihat** sebagai pesan galat/retry di log collector. Kriteria PASS adalah sistem **tetap bertahan** (tidak crash), menahan backlog, dan **jumlah record di DB bertambah** setelah backend pulih.

### 6. Monitoring collector
- **Demonstrasi:**
  ```bash
  curl -fsS http://127.0.0.1:2020/api/v1/health
  curl -fsS http://127.0.0.1:2020/api/v1/metrics
  ```
- **Penjelasan inti:**
  - `/api/v1/health` memastikan HTTP server internal Fluent Bit aktif.
  - `/api/v1/metrics` menampilkan metrik per plugin: `records` & `bytes` yang masuk di `input` (`forward`), serta `proc_records`, `retried_records`, `retries_failed`, dan `errors` di `output` (`pgsql` & `stdout`).
- **Pertanyaan lanjutan:** *Health OK tetapi tabel tidak bertambah. Metric mana yang Anda lihat pertama kali?*
  - Cek **`input.records`** (untuk memastikan log dari Docker benar-benar masuk ke Fluent Bit) lalu **`output.pgsql.errors` / `retried_records` / `proc_records`** (untuk membedakan apakah macet di input/generator atau gagal kirim ke PostgreSQL).

### 7. Rekonsiliasi kelengkapan event
- **Demonstrasi:**
  ```bash
  docker compose exec -T postgres-db psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "
  SELECT tag, count(*) FROM logs.fluentbit GROUP BY tag ORDER BY tag;"
  curl -fsS http://127.0.0.1:2020/api/v1/metrics
  ```
- **Penjelasan inti:**
  - Tiap run menghasilkan 3 × 20 = 60 event dari generator. Bandingkan total per `tag` di PostgreSQL dengan metrik input/output Fluent Bit.
  - **Selisih kurang (`DB < 60`):** startup race (`fluentd-async: "true"` membuang log awal saat collector belum siap) atau event masih di buffer belum ter-flush.
  - **Selisih lebih (`DB > 60`):** pengiriman bersifat *at-least-once*; retry saat gangguan dapat menyebabkan record ganda.
- **Pertanyaan lanjutan:** *Bagaimana mendeteksi dan mencegah record ganda?*
  - **Deteksi:** cari duplikasi kombinasi `(tag, data ->> 'log')` atau `request_id` + `sequence` yang muncul >1 kali (`GROUP BY ... HAVING count(*) > 1`).
  - **Pencegahan:** sertakan `event_id` (UUID) di level aplikasi dan buat `UNIQUE INDEX` atau mekanisme deduplikasi saat ingest.

### 8. Redaction dengan nilai canary
- **Demonstrasi:**
  - Tambahkan `"token":"TOK_CANARY_99999"` pada generator, pasang `[FILTER] modify` (atau `lua`) di `fluent-bit.conf` sebelum `[OUTPUT]`, jalankan `./scripts/generate-logs.sh`, lalu uji:
  ```bash
  docker compose exec -T postgres-db psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "
  SELECT count(*) FROM logs.fluentbit WHERE data::text ILIKE '%TOK_CANARY_%';"
  ```
  - Hasil harus `0`.
- **Pertanyaan lanjutan:** *Selain PostgreSQL, ke mana lagi canary itu bisa bocor?*
  1. **`stdout` Docker container generator** (masih terbaca lewat `docker logs` sebelum/tanpa driver, atau jika driver hanya forward tetap ada di buffer daemon sementara).
  2. **Output `stdout` Fluent Bit** jika `[OUTPUT] stdout` tidak ikut terkena filter atau berada sebelum filter (filter harus di atas semua output).
  3. **Filesystem buffer** (`/var/log/flb-storage`) jika chunk ditulis sebelum filter atau inspeksi disk host.

### 9. Kebijakan retensi
- **Demonstrasi:**
  ```bash
  sed -n '405,408p' queries/analysis.sql
  ```
  - Rancangan retensi 7 hari tanpa lock berat: lakukan batch delete terjadwal (mis. `LIMIT 5000` per iterasi berdasarkan `ctid`) lalu `VACUUM (ANALYZE) logs.fluentbit;`, atau gunakan table partitioning harian (`PARTITION BY RANGE (time)`) lalu `DROP TABLE` partisi >7 hari.
- **Pertanyaan lanjutan:** *Kolom `time` bertipe `TIMESTAMP WITHOUT TIME ZONE`. Apa risikonya untuk retensi dan korelasi waktu?*
  - Tidak menyimpan offset zona waktu (UTC vs WIB/lokal). Jika host, container, atau klien berada di timezone berbeda, query retensi bisa menghapus data terlalu cepat/lambat, dan korelasi kronologi insiden antar-service bisa meleset beberapa jam.

### 10. Ekspor log sebagai evidence
- **Demonstrasi:**
  ```bash
  mkdir -p reports
  docker compose exec -T postgres-db psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "
  \copy (SELECT time, tag, data FROM logs.fluentbit WHERE time >= NOW() - INTERVAL '1 hour' ORDER BY time ASC) TO STDOUT WITH CSV HEADER" > reports/evidence-log.csv
  sha256sum reports/evidence-log.csv > reports/evidence-log.csv.sha256
  ```
- **Penjelasan inti:**
  - Informasi wajib yang menyertai ekspor: rentang waktu & zona waktu query, filter yang dipakai, waktu pengambilan evidence, nama database/tabel sumber, serta hash SHA-256 untuk menjamin integritas (chain of custody).
- **Pertanyaan lanjutan:** *Kapan PostgreSQL tidak lagi cocok sebagai backend log utama?*
  - Saat volume ingest sangat tinggi (ribuan–puluhan ribu event/detik), retensi panjang (ratusan GB–TB), dan butuh full-text search cepat. Overhead WAL, MVCC, update indeks GIN, serta kompresi JSONB yang boros membuat backend khusus seperti Loki, ClickHouse, atau OpenSearch jauh lebih efisien.

---

## Bab 7 — Monitoring (Prometheus, cAdvisor, Node Exporter, Grafana)

### 11. Arsitektur dan exposure stack
- **Demonstrasi:**
  ```bash
  cd ~/docker-lab/bab-7
  docker compose ps
  ss -lntp | grep -E '9090|3000|9100|8080'
  ```
- **Penjelasan inti:**
  - Hanya `prometheus` (`127.0.0.1:9090`) dan `grafana` (`127.0.0.1:3000`) yang dipublikasikan ke loopback host.
  - `node-exporter` (`:9100`) dan `cadvisor` (`:8080`) **tidak** dipublikasikan ke host; Prometheus melakukan scrape melalui jaringan internal Docker `bab7-monitoring-net` menggunakan DNS service (`node-exporter:9100`, `cadvisor:8080`).
- **Pertanyaan lanjutan:** *Mengapa `cadvisor` memakai `privileged: true`, dan di mesin seperti apa itu tidak boleh dijalankan?*
  - cAdvisor membutuhkan akses penuh ke `/sys`, `/rootfs`, `/var/run`, dan cgroup/namespace host untuk membaca metrik seluruh container.
  - **Tidak boleh dijalankan** di mesin produksi multi-tenant, host yang menyimpan data sensitif/rahasia tanpa isolasi, atau lingkungan dengan kebijakan least-privilege ketat karena `privileged: true` setara akses root ke host.

### 12. Validasi rule sebelum dijalankan
- **Demonstrasi:**
  ```bash
  docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
  docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus test rules /etc/prometheus/tests/rules.test.yml
  ```
- **Penjelasan inti:**
  - `check config` membuktikan sintaks YAML dan struktur konfigurasi Prometheus valid, tetapi tidak membuktikan target dapat dijangkau di jaringan.
  - `test rules` membuktikan logika ekspresi PromQL, durasi `for`, label, dan anotasi pada kondisi sintetis deterministik, tetapi tidak membuktikan exporter hidup, jaringan lancar, atau Alertmanager/notifikasi terkirim.
- **Pertanyaan lanjutan:** *Ubah `eval_time` pada `rules.test.yml` menjadi `1m`. Apakah test masih lulus, dan mengapa?*
  - **Gagal.** Series `up` bernilai `1` di `t=0m`, lalu `0` di `t=1m, 2m, 3m`. Alert `TargetDown` memiliki `for: 1m`. Pada `eval_time: 1m`, kondisi `up == 0` baru saja mulai (durasi 0 menit), sehingga statusnya masih **PENDING**, belum **FIRING**. Baru di `t=2m` alert masuk status firing.

### 13. Status target dan makna `up`
- **Demonstrasi:**
  ```bash
  curl -fsS http://127.0.0.1:9090/api/v1/targets | grep -E '"job"|"health"'
  ./scripts/verify-stack.sh
  ```
- **Penjelasan inti:**
  - `up = 1` hanya berarti Prometheus berhasil melakukan HTTP scrape ke endpoint `/metrics` target pada interval terakhir dan mendapat respons valid.
- **Pertanyaan lanjutan:** *Sebutkan satu kondisi ketika semua target UP tetapi pengguna terdampak, dan metric apa yang akan menunjukkannya.*
  - Contoh: Aplikasi mengalami **HTTP 500 massal / latency sangat tinggi / DB connection pool habis** padahal proses container hidup dan exporter tetap bisa di-scrape (`up = 1`).
  - Metric yang menunjukkannya: **SLI aplikasi** seperti rasio error `http_requests_total{status=~"5.."}` atau latency p95/p99 `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))`.

### 14. Counter dan `rate()`
- **Demonstrasi (Prometheus Graph):**
  - Jalankan `node_cpu_seconds_total` (grafik terus naik monoton seperti tangga).
  - Jalankan `rate(node_cpu_seconds_total[5m])` (grafik menunjukkan laju perubahan per detik, turun-naik sesuai beban).
- **Penjelasan inti:**
  - `node_cpu_seconds_total` adalah tipe **Counter** (akumulatif sejak boot, hanya naik atau reset ke 0 saat restart). `rate()` menghitung rata-rata kenaikan per detik dalam jendela `[5m]` dan otomatis menangani counter reset.
- **Pertanyaan lanjutan:** *Sesaat setelah stack dinyalakan, query `rate(...[5m])` kosong. Mengapa?*
  - Karena `rate()` membutuhkan **minimal dua sampel** dalam jendela waktu untuk menghitung selisih (`delta / dt`). Saat baru menyala (0–15 detik pertama), baru ada 0 atau 1 sampel di TSDB.

### 15. Recording rule CPU host
- **Demonstrasi:**
  - Tunjukkan `instance:node_cpu_utilisation:ratio_rate5m` di `prometheus/rules/recording-rules.yml`, lalu bandingkan di Prometheus Graph dengan:
    ```promql
    100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100
    ```
    vs `instance:node_cpu_utilisation:ratio_rate5m * 100`.
- **Pertanyaan lanjutan:** *Jika hasil manual dan rule berbeda sedikit, apa saja penyebab yang mungkin?*
  1. **Perbedaan timestamp evaluasi:** recording rule dievaluasi berkala tiap `evaluation_interval` (`15s`), sedangkan query manual dievaluasi pada timestamp tepat saat tombol Execute ditekan (sampel terbaru bisa berbeda 1 scrape).
  2. **Align/step pada range graph:** perbedaan pembulatan jendela `[5m]` terhadap grid evaluasi.

### 16. Load test dan denominator CPU
- **Demonstrasi:**
  ```bash
  docker compose --profile load up -d load-generator
  # Amati selama 2 menit di Prometheus:
  # container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
  # instance:node_cpu_utilisation:ratio_rate5m * 100
  docker compose --profile load stop load-generator && docker compose --profile load rm -f load-generator
  ```
- **Penjelasan inti:**
  - `load-generator` dibatasi `cpus: 0.50`, sehingga `container:cpu_usage_cores:rate1m` mentok di ~`0.5` core.
  - Persentase CPU host tampak kecil karena denominatornya adalah **total seluruh core host** (mis. 0.5 core pada host 8 core hanya ~6.25%).
- **Pertanyaan lanjutan:** *Bagaimana Anda membuktikan kenaikan CPU host berasal dari load generator, bukan proses lain?*
  - Bandingkan waktu mulai/berhenti lonjakan pada `instance:node_cpu_utilisation:ratio_rate5m` dengan grafik per-container `topk(5, container:cpu_usage_cores:rate1m)`, dan cek bahwa hanya `load-generator` yang naik ke ~0.5 core tepat saat container dijalankan lalu turun kembali ke 0 saat dihentikan.

### 17. Negative test `TargetDown`
- **Demonstrasi:**
  ```bash
  docker compose stop node-exporter
  # Cek ALERTS{alertname="TargetDown"} sebelum 60s (pending) dan sesudah 75s (firing)
  docker compose start node-exporter
  ```
- **Penjelasan inti:**
  - Setelah `node-exporter` dimatikan, `up` menjadi `0`. Alert `TargetDown` masuk status `pending` selama `for: 1m`, lalu berubah menjadi `firing` setelah 1 menit (`>75s` agar melewati interval evaluasi). Saat dinyalakan kembali, `up` menjadi `1` dan alert hilang.
- **Pertanyaan lanjutan:** *Bagian mana dari alerting yang belum terbukti oleh pengujian ini?*
  - **Pengiriman notifikasi (Alertmanager → email/Slack/webhook)**, routing severity, deduplikasi/silencing, serta respons tim/runbook karena di lab ini belum ada Alertmanager atau receiver notifikasi eksternal.

### 18. Provisioning dan akses Grafana
- **Demonstrasi:**
  - Tunjukkan `grafana/provisioning/datasources/datasources.yml` (`editable: false`) dan `grafana/provisioning/dashboards/provider.yml` (`allowUiUpdates: false`), serta `compose.yaml` (`GF_USERS_ALLOW_SIGN_UP: "false"`, `GF_AUTH_ANONYMOUS_ENABLED: "false"`).
  - Coba edit panel di UI: tombol Save tidak bisa menimpa dashboard terprovisi (hanya bisa *Save as copy* atau ditolak) agar konfigurasi tetap dikontrol sebagai kode (Git/IaC).
- **Pertanyaan lanjutan:** *Panel menampilkan `No data` padahal query yang sama jalan di Prometheus. Apa urutan diagnosis Anda?*
  1. Periksa **rentang waktu (time picker)** dan timezone di kanan atas Grafana.
  2. Periksa **UID datasource** di JSON panel (`prometheus-bab7`) apakah cocok dengan `datasources.yml`.
  3. Uji koneksi datasource (*Save & Test* atau **Grafana Explore**).
  4. Periksa variabel/templating, legend/transformasi panel, atau `min step` pada panel.

### 19. Cardinality dan storage TSDB
- **Demonstrasi:**
  ```bash
  curl -fsS http://127.0.0.1:9090/api/v1/status/tsdb
  ```
  - Tunjukkan bagian `seriesCountByMetricName` (umumnya metrik `container_*` dari cAdvisor mendominasi jumlah series).
- **Pertanyaan lanjutan:** *Label cAdvisor mana yang layak dipertahankan, dan mana yang sebaiknya dibuang?*
  - **Pertahankan:** `name` atau label service Compose yang stabil (jumlahnya terbatas dan diperlukan untuk filter/agregasi per service).
  - **Buang / pindahkan ke log:** `id` (berisi path cgroup + container hash unik yang berubah setiap `recreate`), serta `container_label_*` yang berisi metadata dinamis (commit hash, build timestamp) karena memicu *high cardinality* dan membengkakkan TSDB.

### 20. Integrasi log Bab 6 ke Grafana
- **Demonstrasi:**
  ```bash
  ./scripts/connect-bab6.sh
  ```
  - Di Grafana Explore (datasource **PostgreSQL Logs Bab 6**), jalankan:
    ```sql
    SELECT time AS "time", tag, replace(data ->> 'container_name', '/', '') AS container_name, data ->> 'log' AS log_message
    FROM logs.fluentbit
    WHERE $__timeFilter(time)
    ORDER BY time DESC
    LIMIT 200;
    ```
- **Penjelasan inti:**
  - `connect-bab6.sh` menyambungkan container `postgres-db` Bab 6 ke network `bab7-monitoring-net`, membuat role read-only `grafana_reader` (`USAGE` schema `logs`, `SELECT` tabel), lalu me-restart Grafana.
- **Pertanyaan lanjutan:** *Script gagal dengan pesan `"Network Bab 7 belum tersedia"`. Apa artinya, dan bagaimana memperbaikinya?*
  - Artinya stack Bab 7 belum dijalankan sehingga bridge network `bab7-monitoring-net` belum dibuat oleh Docker. Perbaikannya: jalankan `docker compose up -d` di `~/docker-lab/bab-7`, baru ulangi `./scripts/connect-bab6.sh`.

---

## Studi Kasus Portal PMB

### 21. Tahap A — Baseline transaksi normal
- **Demonstrasi:**
  - Kirim pendaftaran pada mode `none`, catat `request_id` dan timestamp.
  - Telusuri kronologi event di `logs.fluentbit`:
    ```sql
    SELECT time, tag, data ->> 'log' AS log_message
    FROM logs.fluentbit
    WHERE data ->> 'log' ILIKE '%<request_id>%'
    ORDER BY time ASC;
    ```
  - Cek status akhir `VERIFIED` di database transaksi.
- **Pertanyaan lanjutan:** *Apa beda event time, waktu penerimaan collector, dan waktu penyimpanan database? Mana yang Anda pakai untuk kronologi?*
  - **Event time:** waktu saat aplikasi menghasilkan event (di dalam payload `log`).
  - **Collector time:** waktu saat Fluent Bit menerima/memproses record (kolom `time` di `logs.fluentbit`).
  - **DB storage time:** waktu saat row ditulis ke tabel transaksi/log.
  - **Untuk kronologi:** gunakan **event time** (bila sinkron/NTP baik) karena mencerminkan urutan kejadian sebenarnya di aplikasi, bukan keterlambatan jaringan atau buffering collector.

### 22. Tahap B — Failure injection mode `timeout`
- **Demonstrasi:**
  - Aktifkan mode `timeout`, kirim pendaftaran baru.
  - Query log error/warn tanpa membuka kode:
    ```sql
    SELECT time, replace(data ->> 'container_name', '/', '') AS service, data ->> 'log'
    FROM logs.fluentbit
    WHERE (data ->> 'log' ILIKE '%WARN%' OR data ->> 'log' ILIKE '%ERROR%')
      AND data ->> 'log' ILIKE '%<request_id>%'
    ORDER BY time ASC;
    ```
  - Rekonstruksi urutan `verification_started` → `verification_retry` → `dependency_timeout`, lalu verifikasi dampaknya pada database transaksi (status tertahan `PROCESSING` atau berakhir `FAILED`).
- **Pertanyaan lanjutan:** *Mengapa status container `Up` tidak membuktikan fungsi bisnis sehat?*
  - Karena container `Up` hanya menandakan proses OS/PID utama masih berjalan. Aplikasi bisa tetap hidup namun gagal memproses transaksi akibat dependency eksternal timeout, deadlock, bug logika, atau koneksi DB habis.

### 23. Tahap C — Recovery dan transaksi yang gagal
- **Demonstrasi:**
  - Kembalikan mode ke `none`, kirim transaksi baru → transaksi baru menjadi `VERIFIED`, sedangkan transaksi saat insiden tetap `FAILED`.
  - **Mengapa:** sistem tidak otomatis memutar ulang transaksi historis yang sudah berstatus terminal `FAILED` tanpa mekanisme replay/worker khusus.
  - **Strategi:** gunakan **retry terkontrol** (exponential backoff + batas maksimum percobaan) dan kirim transaksi yang tetap gagal ke **Dead-Letter Queue (DLQ)** untuk inspeksi/replay manual.
- **Pertanyaan lanjutan:** *Apa risikonya jika transaksi `FAILED` diproses ulang otomatis tanpa idempotensi?*
  - Terjadi **efek samping ganda** (duplikasi data pendaftaran, tagihan/pembayaran ganda, pengiriman notifikasi berulang, atau korupsi state transaksi).

### 24. Tahap D — Resilience logging saat `log-db` mati
- **Demonstrasi:**
  - Hentikan `log-db` (`docker compose stop log-db`), kirim transaksi baru, amati log retry & penggunaan `/var/log/flb-storage` di Fluent Bit (`docker compose logs --tail 200 fluent-bit`), jalankan lagi `log-db`, buktikan jumlah record bertambah.
  - Deteksi record ganda:
    ```sql
    SELECT tag, data ->> 'log' AS log_msg, count(*)
    FROM logs.fluentbit
    GROUP BY tag, data ->> 'log'
    HAVING count(*) > 1;
    ```
- **Pertanyaan lanjutan:** *Apa yang terjadi bila buffer Fluent Bit mencapai batas 256 MB?*
  - Input `forward` berhenti menerima chunk baru (*backpressure* ke Docker logging driver), buffer driver Docker penuh, dan **log baru mulai dibuang/hilang** (*log drop*) hingga `log-db` pulih atau ruang buffer kosong kembali.

### 25. Privasi, kepercayaan, dan kesiapan produksi
- **Demonstrasi:**
  - Periksa tidak adanya PII/secret di log:
    ```sql
    SELECT count(*) FROM logs.fluentbit
    WHERE data::text ~* '(password|secret|token|@|nik|email)';
    ```
  - Buat checksum konfigurasi pengujian:
    ```bash
    sha256sum compose.yaml fluent-bit/fluent-bit.conf
    ```
  - **Alasan nama & email tidak masuk structured log:** melanggar prinsip minimisasi data & privasi (UU PDP/GDPR); log sering diakses lebih luas dan sulit dihapus selektif, serta berisiko membocorkan PII jika pipeline/DB log berkompromi.
  - **Perlakuan `request_id` dari client:** anggap **untrusted input**—validasi format/panjang (mis. regex UUID alfanumerik) sebelum dicatat/dipakai untuk mencegah *log injection* (CRLF) atau spoofing korelasi, atau generate ulang di edge/API gateway.
- **Pertanyaan lanjutan:** *Kontrol apa yang harus ditambahkan sebelum arsitektur serupa dipakai di produksi?*
  1. **TLS/mTLS** untuk koneksi Forward Fluent Bit, koneksi ke PostgreSQL (`sslmode=verify-full`), serta HTTPS di Grafana/Prometheus.
  2. **Secret Manager** (Vault/AWS Secrets Manager/Docker Secrets), bukan file `.env` plaintext.
  3. **Autentikasi & otorisasi** pada endpoint monitoring (`/api/v1/metrics`, Prometheus) dan Alertmanager dengan notifikasi aktif.
  4. **Pencabutan hak DDL (`CREATE`)** dari akun ingest log dan implementasi **retensi/partitioning** otomatis.
  5. **Dedup/idempotensi** dan **DLQ** untuk transaksi gagal, serta **log redaction** otomatis untuk PII/secret.
