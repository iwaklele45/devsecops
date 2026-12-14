# Laporan Praktikum Bab 8

**Docker Security: Hardening Container, Secrets, Trivy, dan Private Registry**

> **Lampiran Dokumen PDF:** [LAPORAN DevSecOps BAB-8.pdf](./docker-lab/bab-8/LAPORAN%20DevSecOps%20BAB-8.pdf)

<object data="./docker-lab/bab-8/LAPORAN%20DevSecOps%20BAB-8.pdf" type="application/pdf" width="100%" height="600px">
  <p>Pratinjau PDF tidak didukung oleh viewer. Buka tautan file: <a href="./docker-lab/bab-8/LAPORAN%20DevSecOps%20BAB-8.pdf">LAPORAN DevSecOps BAB-8.pdf</a>.</p>
</object>

Praktikum menggunakan cheatsheet Bab 8 revisi November 2026 pada Ubuntu lokal, bukan VM kelompok. Docker Engine 29.8.0, Docker Compose 5.5.1, aplikasi Flask `pens-web:1.0`, Trivy 0.74.0 dan Registry 3.1.1 digunakan untuk menguji keamanan container.

**Catatan implementasi:** dokumentasi ini merekam hasil praktikum lokal 14 Desember 2026. Konfigurasi lokal menggunakan Python `3.11.18-slim`, tmpfs Trivy 2 GiB, serta remediasi paket OS dan setuptools. Konfigurasi tersebut berbeda dari source code yang telah ada pada folder `docker-lab/bab-8/` dan `docker-lab/bab-8-patch/`. Kedua folder kode kelompok dipertahankan; laporan ini tidak mengklaim bahwa versi kode kelompok menghasilkan seluruh bukti pengujian lokal yang sama.

## Arsitektur dan Pipeline

![Arsitektur dan pipeline Bab 8](./assets/bab-8/image1.png)

Alur: konfigurasi → build image → hardening runtime → scan Trivy → security gate. Gate BLOCKED mengharuskan remediasi, rebuild dan scan ulang. Image yang lulus dipromosikan ke registry melalui TLS dan autentikasi. Identitas image, SBOM, checksum, serta bukti pengujian didokumentasikan pada setiap tahap.

| Tahapan | Artefak aktual lokal | Bukti |
|---|---|---|
| A dan Script 1–12 | app.py, requirements.txt, Dockerfile, compose.yaml, template secret, empat script | 01–13C |
| B–D | Validasi sintaks, permission, sertifikat, konfigurasi TLS | 14–17 |
| E–F | Image pens-web:1.0, response aplikasi, app-hostconfig.json, app-image-config.json | 18–21 |
| G | trivy-image.json, trivy-config.txt, trivy-secret.txt, SBOM CycloneDX, gate-status.txt, SHA256SUMS, before-fix/ | 22–24 |
| H | registry-catalog.json, registry-tags.json, registry-digests.json | 25–26 |
| I–J | docker-history.txt, hasil pencarian secret, cleanup tanpa penghapusan volume | 27–28 |

Artefak keamanan mentah, credential dan arsip image disimpan lokal, bukan diunggah ke repository.

## Verifikasi dan Skenario Pengujian

- [x] Image aplikasi berjalan sebagai user non-root.

![Screenshot response aplikasi](./assets/bab-8/image27.png)

**Penjelasan:** UID/GID 10001 dan `secret_ready: true` menunjukkan aplikasi non-root berhasil membaca secret yang dipasang.

- [x] Trivy scan dijalankan dan hasilnya dianalisis, bukan hanya dilampirkan.

![Screenshot gate sebelum remediasi](./assets/bab-8/image30.png)

![Screenshot gate setelah remediasi](./assets/bab-8/image31.png)

**Penjelasan:** 13 temuan HIGH yang dapat diperbaiki memblokir gate awal; setelah remediasi dan scan ulang gate PASS, dengan tujuh checksum valid. Gate menggunakan `--ignore-unfixed` sehingga PASS tidak berarti bebas seluruh kerentanan.

- [x] Container memiliki batas CPU/memory dan filesystem read-only.

![Screenshot negative test hardening](./assets/bab-8/image28.png)

**Penjelasan:** 13/13 kontrol lulus, termasuk rootfs read-only, tmpfs, Linux capabilities, seccomp, PID, CPU, memory dan swap.

- [x] Private registry dapat menerima push dan melayani pull image.

![Screenshot push dan pull registry](./assets/bab-8/image34.png)

**Penjelasan:** login berhasil, repository dan tag tersedia; image hasil pull identik dengan image yang dipindai.

- [x] Bahaya mount Docker socket dijelaskan.

**Penjelasan:** socket memberi akses kuat ke daemon Docker, sehingga dapat digunakan untuk menjalankan container berprivilege atau memasang direktori host. Scanner menggunakan arsip image, bukan socket. Bukti 20 menunjukkan socket tidak tersedia pada aplikasi.

## Evaluasi dan Latihan Mandiri

1. **Mengapa root di container tetap berbahaya?** Container berbagi kernel host; root meningkatkan dampak eksploitasi, akses mount dan potensi escape. Non-root, capability drop dan seccomp mengurangi risiko.

2. **Apa kelemahan secret pada environment variable?** Dapat muncul pada inspect, dump proses, log atau child process. Gunakan file secret/secret manager dengan akses minimum.

3. **Bagaimana menentukan prioritas CVE?** Pertimbangkan severity, exploitability, exposure, aset terdampak dan ketersediaan fix. Temuan yang belum bisa diperbaiki memerlukan mitigasi, owner, persetujuan, dan batas waktu.

4. **Registry biasa vs scanning gate?** Registry biasa menyimpan/distribusi image; gate menolak promosi image yang tidak memenuhi policy dan memeriksa identitas image yang dipindai.

5. **Mengapa Docker socket setara akses administratif?** Akses daemon dapat membuat container, memasang direktori host atau menjalankan workload berprivilege. Karena itu socket tidak dipasang ke aplikasi/scanner.

### Latihan Mandiri Tambahan (Cheatsheet)

Latihan 4 terdokumentasi berdasarkan log asli; latihan 5 selesai sebagai rancangan. Latihan lainnya berisi prosedur dan analisis, bukan klaim hasil pengujian aktual. Tidak ada script atau source code baru yang diunggah bersama dokumentasi ini.

#### 1. Negative test pids_limit
Status: MENUNGGU UJI LOKAL

Container uji memakai batas 100 PID, RAM 256 MiB, CPU 0,5, network none, capability drop, dan maksimum 110 percobaan membuat proses sleep. Seluruh proses anak dihentikan ketika selesai. Tidak mengubah container utama.

Analisis: target penolakan EAGAIN ketika cgroup mencapai batas. Python sendiri menggunakan PID, sehingga jumlah child process yang berhasil tidak harus tepat 100. Kontrol membatasi dampak fork bomb, bukan jaminan host kebal DoS.

Artefak yang direncanakan: 01-pids.txt dan screenshot penolakan serta jumlah proses aktual.

#### 2. Trivy dengan dan tanpa --ignore-unfixed
Status: MENUNGGU UJI LOKAL

Gunakan arsip image dan cache database yang sama, scanner dipin, severity HIGH/CRITICAL, serta --skip-db-update. Lakukan dua pemindaian JSON dan bandingkan jumlah temuan. Jangan mengubah gate-status.txt.

Analisis: gate setelah remediasi sudah PASS untuk temuan yang dapat diperbaiki. Tanpa --ignore-unfixed, CVE yang tidak memiliki fix bisa tetap terdeteksi; jumlah selisih belum diketahui. Triage berdasarkan severity, exposure, exploitability dan mitigasi, bukan mengabaikan risiko tanpa persetujuan.

Artefak yang direncanakan: 02-fixed.json, 02-all.json, 02-perbandingan.txt.

#### 3. Dependency lock dengan hash
Status: MENUNGGU UJI LOKAL

Download wheel Flask, Gunicorn dan dependensi transitif menggunakan base image dari log build. Buat requirements.lock berisi versi eksak dan SHA-256 setiap wheel. Lakukan dua instalasi dalam virtual environment terpisah, tanpa jaringan, dengan --require-hashes, pip check dan perbandingan daftar versi.

Analisis: target dua instalasi lolos verifikasi hash dan menghasilkan daftar versi identik. Lock berlaku untuk platform dan wheel yang dipilih. Ini mengukur reproduktibilitas dependency, bukan menjamin digest image atau timestamp build sama. Jangan mengubah image utama sebelum rescan.

Artefak yang direncanakan: 03-lock/requirements.lock, install-1.txt, install-2.txt, 03-reproducibility.txt.

#### 4. Digest base image dan image aplikasi
Status: TERDOKUMENTASI — BUKTI ASLI

Log build 14 Desember 2026 mencatat base python:3.11.18-slim dengan digest berikut:

```text
sha256:7032841967d07aa3353905945dc186901c89b6b319c61425f4439f677a4a8a34
```

Image ID aplikasi final dari laporan scan dan bukti push/pull (Bukti 23, 26):

```text
sha256:8f9ed635f669b167d9a43c6b42b7b77e30dfca7e91fad4e10cee1e6a9e3dd639
```

Analisis: tag dapat berubah; digest mengacu pada konten tertentu. Docker lab menampilkan ID yang sama dengan digest registry dalam kasus ini, namun image ID dan manifest digest bukan konsep yang selalu identik. Pin digest untuk reproducibility dan scan ulang ketika image berubah.

Artefak aktual lokal: log build lama, scanned-image-id.txt, registry-digests.json, Bukti 23 dan 26. ID dan digest scanner dapat diperiksa dengan docker image inspect.

#### 5. Rancangan rotasi password dan sertifikat
Status: RANCANGAN SELESAI — BELUM DIEKSEKUSI

1. Jadwalkan maintenance dan hentikan push. Catat katalog, tag, digest. Backup volume registry-data dan aset lama pada lokasi privat. Jangan menggunakan down --volumes.

2. Buat password acak baru, htpasswd bcrypt, sertifikat baru dengan SAN localhost dan 127.0.0.1. Validasi pasangan cert/key, masa berlaku, permission dan credential pada staging.

3. Siapkan .env baru mode 0600; direktori 0700, key/htpasswd 0444, cert 0644. Hentikan registry saja, pasang aset baru, recreate registry menggunakan docker compose up -d --no-deps --force-recreate registry. Bind mount per file membutuhkan recreate agar file baru terlihat.

4. Uji dengan CA baru: akses anonim 401, login baru sukses, tag/digest lama tidak berubah, pull berhasil, credential lama ditolak. Logout credential lama; cabut CA lama dari trust store jika pernah dipasang. Jika gagal, pulihkan aset dan .env lama, recreate registry, verifikasi ulang. Pertahankan volume selama seluruh proses.

Analisis: kredensial dan TLS terpisah dari storage image. Rotasi harus menguji integritas serta rollback. Rancangan memenuhi soal; hasil rotasi aktual tidak diklaim.

Artefak rancangan: daftar backup, SAN/tanggal, mode, HTTP 401/200, digest sebelum/sesudah, dan langkah rollback.

#### 6. Akun registry kedua
Status: MENUNGGU UJI LOKAL

Salin htpasswd ke lokasi privat sementara, tambahkan labreader dengan bcrypt dan password acak melalui stdin. Jalankan registry uji pada port loopback dinamis dan volume terpisah. Push image PASS ke registry uji, bandingkan akses tags/list akun utama dan akun kedua. Hapus container, volume dan tag uji setelah selesai.

Analisis: kedua akun dapat mengakses repository yang sama jika autentikasi berhasil. Basic auth hanya membuktikan identitas, bukan otorisasi repository granular; nama labreader tidak otomatis memberi hak read-only. Production membutuhkan token auth/RBAC dan scope repository.

Artefak yang direncanakan: 06-dua-akun.txt, 06-primary.json, 06-second.json. Jangan tampilkan password/hash.

#### 7. Docker Bench for Security
Status: MENUNGGU AUDIT HOST MANUAL

Gunakan sumber resmi docker/docker-bench-security, rilis v1.6.0 sebagai versi tetap. Commit rilis: b7a5284ce47cfa0a23c1704d86060a8ec7c8e88b. Cocokkan commit dengan rilis resmi dan tinjau script/tests sebelum memberikan sudo. Jalankan hanya pada host lab yang diizinkan, karena audit dapat membaca konfigurasi host/daemon dan workload lain.

```bash
mkdir -p ~/docker-lab/audit-bab8
cd ~/docker-lab/audit-bab8
git clone --branch v1.6.0 --depth 1 \
  https://github.com/docker/docker-bench-security.git
cd docker-bench-security
git remote -v; git rev-parse HEAD
# Cocokkan SHA dan tinjau seluruh script terkait.
# Setelah verifikasi, jalankan audit pada host lab:
mkdir -p ~/docker-lab/bab-8/reports/latihan
(umask 077; sudo sh docker-bench-security.sh | \
  tee ~/docker-lab/bab-8/reports/latihan/07-bench.txt)
```

Analisis: pisahkan kategori 1 (host), 2–3 (daemon), 4 (image), 5 (runtime). Triage WARN berdasarkan evidence dan relevansi, bukan otomatis menerapkan semua remediasi. Jangan menghentikan container lain. Belum ada hasil aktual.

Artefak yang direncanakan: 07-bench.txt dan ringkasan empat kategori. Sumber resmi: https://github.com/docker/docker-bench-security/releases/tag/v1.6.0

#### 8. Draft exception CVE tanpa perbaikan
Status: DRAFT — MENUNGGU DATA DAN PERSETUJUAN

Pilih CVE dari trivy-image.json yang FixedVersion-nya kosong, mengutamakan severity. Jika tidak ada kandidat, catat hasil tersebut dan minta persetujuan skenario lain; jangan membuat CVE fiktif. Verifikasi advisory vendor dan exposure sebelum menerima risiko.

Analisis: dokumen exception memuat ID CVE, paket/versi/target, severity, alasan, dampak, owner yang ditunjuk kelompok (belum dikonfirmasi), mitigasi sementara, tanggal mulai, kedaluwarsa 30 hari atau segera setelah fix tersedia, bukti scan dan bukti persetujuan. Status DRAFT sampai approver, tanggal dan tiket/tautan keputusan nyata tersedia. Gate asli tidak diubah.

Artefak yang direncanakan: 08-exception.md (draft berdasarkan laporan aktual setelah laporan ditelaah).

#### 9. Pengujian internal network
Status: MENUNGGU UJI LOKAL

Gunakan proyek Compose sementara dengan override app-net internal: false, lalu internal: true. Image dan secret tetap sama; gunakan port loopback 8088:8080 setelah cleanup proyek utama. Periksa inspect, docker compose port dan curl endpoint /. Proyek serta konfigurasi utama tidak diubah.

Analisis: cheatsheet mengharapkan internal-only network tidak memasang port publish. Catat hasil Docker Engine aktual, termasuk kemungkinan port tertera tetapi tidak dapat diakses atau startup ditolak. Solusi egress: bridge non-internal dengan bind 127.0.0.1 dan allowlist tujuan pada host/platform; uji DNS, tujuan diizinkan/ditolak dan akses aplikasi.

Artefak yang direncanakan: 09-normal.txt, 09-internal.txt dan screenshot perbandingan.

#### 10. Pengujian mode secret 0600
Status: MENUNGGU UJI LOKAL

Buat salinan secret milik UID host mode 0600, jalankan Compose project sementara dengan override secret dan UID 10001, setelah port 8088 kosong. Periksa /health dengan curl dan Flask test client, lalu verify-hardening.sh. Ubah salinan ke 0444, recreate app uji dan periksa health lagi. Secret asli tidak disentuh.

Analisis: pada Linux native, is_file() dapat true walau file tidak terbaca. Health diharapkan HTTP 503 secret_unavailable dan verify-hardening gagal pada pemeriksaan secret. Setelah mode 0444 dalam direktori 0700, target HTTP 200. Mapping UID rootless/platform dapat menghasilkan perilaku berbeda; catat aktual.

Artefak yang direncanakan: 10-mode0600.txt, 10-mode0444.txt. Screenshot status dan hasil pengujian tanpa nilai secret.

Rujukan: bab-08-cs.md revisi November 2026; log build asli, Bukti 23 dan 26; Docker Bench for Security v1.6.0, sumber resmi di atas.

## Bukti minimum

- Screenshot `docker compose ps` menunjukkan service berjalan.

![Screenshot docker compose ps](./assets/bab-8/image26.png)

Aplikasi healthy dan registry aktif pada port loopback.

- Screenshot hasil curl/API sesuai target bab: respons `/` terdapat pada bagian verifikasi non-root (Bukti 19).

- Cuplikan log yang membuktikan sistem bekerja (14 Desember 2026, UTC, ditranskripsikan dari log aktual):

```text
06:51:42 [ERROR] Control server error: [Errno 30] Read-only file system: /home/appuser
06:51:44 GET /health HTTP/1.1 200
```

Endpoint utama tetap berfungsi; error control server dicatat sebagai masalah residual, bukan diabaikan.

## Analisis wajib

**Jelaskan satu masalah yang muncul dan cara Anda mendiagnosisnya.**

Saat database Trivy sekitar 147,66 MiB diunduh, tmpfs 64 MiB habis. Pemeriksaan log scanner dan Compose menunjukkan keterbatasan penyimpanan sementara. Tmpfs Trivy dinaikkan menjadi 2 GiB; tmpfs app tetap 64 MiB dan registry 32 MiB. Pemindaian kemudian berhasil. Gate pertama BLOCKED karena 13 HIGH yang dapat diperbaiki (9 OS dan 4 Python vendored, CRITICAL 0). Dockerfile diremediasi dengan upgrade libc, OpenSSL dan libzstd, penghapusan setuptools runtime yang tidak diperlukan, serta `pip check`. Rebuild, verifikasi dan scan ulang menghasilkan PASS. Laporan sebelum perbaikan dipertahankan pada `reports/before-fix/`.

**Jelaskan risiko keamanan atau operasional yang relevan pada bab ini.**

Temuan tanpa fix tetap perlu ditriase dari laporan lengkap. Network non-internal memungkinkan egress. Registry loopback dapat mengabaikan validasi sertifikat pada Docker Engine; bukti validasi TLS adalah curl menggunakan CA lab dan penolakan tanpa CA. Secret, hash dan private key di host harus dilindungi. Gunicorn mencatat error control server pada rootfs read-only, walaupun health endpoint tetap HTTP 200. Uji secret terbatas pada history dan direktori yang dapat diperiksa, bukan seluruh riwayat build.

**Berikan rekomendasi perbaikan bila lab dibawa ke production-like environment.**

Pin digest base image dan scanner terverifikasi, gunakan dependency lock dengan hash, scan berkala dan exception CVE berjangka. Gunakan CA tepercaya, RBAC registry, credential helper, secret manager, rotasi, pembatasan egress dan penyimpanan evidence privat. Jangan mount Docker socket. Sesuaikan jalur tulis control server Gunicorn secara sempit, uji ulang dan rescan sebelum promosi.

## Dokumentasi Praktikum Lengkap

### Kotak Perintah A — Menyiapkan Direktori Bab 8

Struktur proyek memisahkan source, secret, registry, script dan laporan. Folder before-fix serta file cadangan merupakan artefak remediasi.

![Bukti 01: Persiapan direktori](./assets/bab-8/image2.png)

*Bukti 01. Persiapan direktori.*

### Kotak Script 1–4 — Konfigurasi dan Dependency

Template .env.example menyimpan nilai contoh; .gitignore dan .dockerignore mencegah data sensitif masuk Git/build context. Flask dan Gunicorn dipin.

![Bukti 02: Template .env.example](./assets/bab-8/image3.png)

*Bukti 02. Template .env.example.*

![Bukti 03: .gitignore](./assets/bab-8/image4.png)

*Bukti 03. .gitignore.*

![Bukti 04: .dockerignore](./assets/bab-8/image5.png)

*Bukti 04. .dockerignore.*

![Bukti 05: requirements.txt](./assets/bab-8/image6.png)

*Bukti 05. requirements.txt.*

### Kotak Script 5 — app/app.py

Aplikasi Flask menyediakan endpoint / dan /health. Health check memerlukan secret yang dapat dibaca dengan panjang minimal 32 byte.

![Bukti 06: app.py](./assets/bab-8/image7.png)

*Bukti 06. app.py.*

### Kotak Script 6 — Dockerfile

Multi-stage build menggunakan Python 3.11.18-slim; virtual environment disalin ke runtime dan user numerik 10001 dibuat.

![Bukti 07A: Dockerfile: builder dan runtime](./assets/bab-8/image8.png)

*Bukti 07A. Dockerfile: builder dan runtime.*

### Kotak Script 6 — Dockerfile (lanjutan)

Remediasi paket OS dan setuptools dilakukan sebelum USER 10001:10001. Health check dan Gunicorn tetap dipertahankan.

![Bukti 07B: Dockerfile: remediasi dan health check](./assets/bab-8/image9.png)

*Bukti 07B. Dockerfile: remediasi dan health check.*

### Kotak Script 7–8 — Secret dan Compose

Template secret tidak memuat nilai aktif. Compose menetapkan read-only rootfs, tmpfs, capability drop, limits, secret mount dan port loopback.

![Bukti 08: Template secret](./assets/bab-8/image10.png)

*Bukti 08. Template secret.*

![Bukti 09A: Compose: aplikasi dan registry](./assets/bab-8/image11.png)

*Bukti 09A. Compose: aplikasi dan registry.*

### Kotak Script 8 — Compose (lanjutan)

Registry memakai TLS/htpasswd, network terpisah, dan volume persisten. Tmpfs Trivy ditingkatkan ke 2 GiB untuk database scanner.

![Bukti 09B: Compose: registry, Trivy dan network](./assets/bab-8/image12.png)

*Bukti 09B. Compose: registry, Trivy dan network.*

### Kotak Script 9 — Generate Registry Assets

Script membuat sertifikat self-signed RSA 3072 dengan SAN localhost dan 127.0.0.1 serta akun bcrypt.

![Bukti 10A: Pembuatan aset registry (1)](./assets/bab-8/image13.png)

*Bukti 10A. Pembuatan aset registry (1).*

### Kotak Script 9 — Generate Registry Assets (lanjutan)

Validasi bcrypt dan mode file diterapkan untuk akses terbatas pada host dan keterbacaan oleh container.

![Bukti 10B: Pembuatan aset registry (2)](./assets/bab-8/image14.png)

*Bukti 10B. Pembuatan aset registry (2).*

### Kotak Script 10 — Scan Image

Image ID dicatat sebelum image disimpan sebagai arsip. Scanner berjalan tanpa Docker socket; hasil JSON, CycloneDX dan config scan dihasilkan.

![Bukti 11A: Trivy scanning (1)](./assets/bab-8/image15.png)

*Bukti 11A. Trivy scanning (1).*

### Kotak Script 10 — Scan Image (lanjutan)

Gate memblokir HIGH/CRITICAL yang mempunyai fix; jika lulus, tujuh laporan diperiksa dengan SHA-256.

![Bukti 11B: Trivy scanning (2)](./assets/bab-8/image16.png)

*Bukti 11B. Trivy scanning (2).*

### Kotak Script 11 — Push Registry

Script menolak image yang belum PASS atau telah berubah sejak scanning. Login memakai password melalui stdin.

![Bukti 12A: Push registry (1)](./assets/bab-8/image17.png)

*Bukti 12A. Push registry (1).*

### Kotak Script 11 — Push Registry (lanjutan)

Push, penghapusan tag lokal, pull ulang, pemeriksaan ID, katalog, tag dan digest; logout dilakukan melalui trap.

![Bukti 12B: Push registry (2)](./assets/bab-8/image18.png)

*Bukti 12B. Push registry (2).*

### Kotak Script 12 — Verify Hardening

Negative test UID, rootfs read-only, tmpfs, Linux capabilities dan NoNewPrivs.

![Bukti 13A: Verifikasi hardening (1)](./assets/bab-8/image19.png)

*Bukti 13A. Verifikasi hardening (1).*

### Kotak Script 12 — Verify Hardening (lanjutan)

Seccomp, secret injection, ketiadaan Docker socket, batas resource dan health check.

![Bukti 13B: Verifikasi hardening (2)](./assets/bab-8/image20.png)

*Bukti 13B. Verifikasi hardening (2).*

### Kotak Script 12 — Verify Hardening (akhir)

Autentikasi dan verifikasi TLS dengan/ tanpa CA lab; jumlah kontrol dicatat.

![Bukti 13C: Verifikasi hardening (3)](./assets/bab-8/image21.png)

*Bukti 13C. Verifikasi hardening (3).*

### Kotak Perintah B–D — Validasi, Secret dan TLS

Validasi statis tidak menampilkan error. Mode direktori 0700, file 0444/0644; sertifikat 14 Desember 2026–14 Desember 2027. Loopback tercatat sebagai insecure registry bawaan.

![Bukti 14: Validasi statis](./assets/bab-8/image22.png)

*Bukti 14. Validasi statis.*

![Bukti 15: Permission secret dan registry](./assets/bab-8/image23.png)

*Bukti 15. Permission secret dan registry.*

![Bukti 16: Sertifikat TLS](./assets/bab-8/image24.png)

*Bukti 16. Sertifikat TLS.*

![Bukti 17: Insecure registry CIDR](./assets/bab-8/image25.png)

*Bukti 17. Insecure registry CIDR.*

### Kotak Perintah E — Build dan Runtime

Build awal dan rebuild remediasi berhasil menurut log terminal. Screenshot ulang membuktikan app healthy, registry aktif dan response UID/GID 10001 serta secret_ready=true.

![Bukti 18: Runtime aplikasi dan registry](./assets/bab-8/image26.png)

*Bukti 18. Runtime aplikasi dan registry.*

![Bukti 19: Response aplikasi](./assets/bab-8/image27.png)

*Bukti 19. Response aplikasi.*

### Kotak Perintah F — Negative Test dan Inspect

13 kontrol PASS; konfigurasi runtime dan image disimpan dalam dua file JSON.

![Bukti 20: 13 kontrol hardening PASS](./assets/bab-8/image28.png)

*Bukti 20. 13 kontrol hardening PASS.*

![Bukti 21: Artefak runtime inspect](./assets/bab-8/image29.png)

*Bukti 21. Artefak runtime inspect.*

### Kotak Perintah G — Trivy, SBOM dan Gate

Gate awal BLOCKED (13 HIGH fixable); setelah remediasi gate PASS, tujuh checksum OK, artefak scan dan SBOM tersedia.

![Bukti 22: Gate sebelum remediasi: BLOCKED](./assets/bab-8/image30.png)

*Bukti 22. Gate sebelum remediasi: BLOCKED.*

![Bukti 23: Gate setelah remediasi: PASS dan checksum](./assets/bab-8/image31.png)

*Bukti 23. Gate setelah remediasi: PASS dan checksum.*

![Bukti 24: Artefak scanning dan SBOM](./assets/bab-8/image32.png)

*Bukti 24. Artefak scanning dan SBOM.*

### Kotak Perintah H — Registry

Akses anonim HTTP 401; login, push, pull dan verifikasi identitas image berhasil. Warning penyimpanan credential lokal dicatat, logout otomatis diatur oleh script.

![Bukti 25: HTTP 401 tanpa autentikasi](./assets/bab-8/image33.png)

*Bukti 25. HTTP 401 tanpa autentikasi.*

![Bukti 26: Push dan pull registry](./assets/bab-8/image34.png)

*Bukti 26. Push dan pull registry.*

### Kotak Perintah I dan J — Verifikasi Secret dan Cleanup

Secret tidak ditemukan pada history dan filesystem yang diperiksa. Cleanup dilakukan tanpa --volumes sehingga volume dan laporan dipertahankan.

![Bukti 27: Verifikasi secret pada image](./assets/bab-8/image35.png)

*Bukti 27. Verifikasi secret pada image.*

![Bukti 28: Cleanup tanpa penghapusan volume](./assets/bab-8/image36.png)

*Bukti 28. Cleanup tanpa penghapusan volume.*

### Tabel Verifikasi PASS/FAIL

| No. | Kontrol | Bukti | Hasil | Status |
|---|---|---|---|---|
| 1 | Non-root | 19, 20 | UID/GID 10001 | PASS |
| 2 | Read-only rootfs | 20 | Penulisan rootfs ditolak | PASS |
| 3 | Writable path | 20 | /tmp dapat ditulis | PASS |
| 4 | Capability | 20 | CapEff nol | PASS |
| 5 | Privilege escalation | 20 | NoNewPrivs aktif | PASS |
| 6 | Seccomp | 20 | Mode filter | PASS |
| 7 | Secret injection | 19, 20 | Terbaca, bukan APP_SECRET | PASS |
| 8 | Docker socket | 20 | Tidak tersedia | PASS |
| 9 | Resource limit | 20, 21 | Memory, swap, CPU, PID | PASS |
| 10 | Healthcheck | 18, 20 | healthy; health sukses | PASS |
| 11 | Scan lengkap | 23, 24 | 7 checksum OK | PASS |
| 12 | Security gate | 22, 23, 26 | BLOCKED → PASS; ID cocok | PASS |
| 13 | TLS registry | 16, 20, 25 | CA benar; tanpa CA ditolak | PASS |
| 14 | Authentication | 25 | HTTP 401 anonim | PASS |
| 15 | Distribusi | 26 | Push/pull, katalog/tag/digest | PASS |
| 16 | Secret tidak tertanam | 27 | Tidak ditemukan pada scope uji | PASS |

## Kesimpulan

Praktikum utama selesai dengan 13 pengujian hardening PASS dan 16 kontrol pada tabel verifikasi sesuai scope uji. Security gate awal BLOCKED menjadi PASS setelah remediasi. Push/pull terverifikasi dan cleanup mempertahankan volume. Sepuluh latihan mandiri dibahas di atas dengan status aktual masing-masing; pengujian tambahan dan persetujuan exception belum seluruhnya tersedia.

## Rujukan

- [Bab 8](../bab-08.md) dan [Cheatsheet Bab 8](../cheatsheets/bab-08-cs.md) revisi November 2026.
- Instruksi grup kelas, 24 November 2026: diagram pipeline setiap tahap dan dokumentasi artefak.
- [NIST SP 800-190](https://csrc.nist.gov/pubs/sp/800/190/final), [Docker documentation](https://docs.docker.com/), dan [Trivy documentation](https://trivy.dev/).
