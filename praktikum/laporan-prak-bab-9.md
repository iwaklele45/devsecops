# Laporan Praktikum Bab 9

**Identity and Access Management (IAM) dengan Keycloak, OIDC + PKCE, dan RBAC**

![Logo PENS](./assets/bab-9/image1.png)

## Verifikasi dan Skenario Pengujian

[ ] Keycloak dan PostgreSQL berjalan dengan volume persisten.

![Screenshot image2](./assets/bab-9/image2.png)

[ ] Realm, client, user, dan role berhasil dibuat.

![Screenshot image3](./assets/bab-9/image3.png)

[ ] Aplikasi dapat redirect ke Keycloak dan menerima callback.

![Screenshot image4](./assets/bab-9/image4.png)

![Screenshot image5](./assets/bab-9/image5.png)

[ ] JWT berhasil divalidasi dan role dapat dibaca.

![Screenshot image6](./assets/bab-9/image6.png)

![Screenshot image7](./assets/bab-9/image7.png)

[ ] Endpoint admin ditolak untuk user tanpa role admin.

![Screenshot image8](./assets/bab-9/image8.png)

![Screenshot image9](./assets/bab-9/image9.png)

![Screenshot image10](./assets/bab-9/image10.png)

## Evaluasi dan Latihan Mandiri

**Apa perbedaan autentikasi dan otorisasi?**

Autentikasi membuktikan siapa user (login, verifikasi kredensial, penerbitan token). Otorisasi menentukan apa yang boleh dilakukan user terhadap resource tertentu. Keycloak menangani autentikasi dan menerbitkan claim role, tetapi keputusan otorisasi tetap harus ditegakkan di resource server (Flask) pada setiap request. Menyembunyikan menu Admin di UI bukan kontrol otorisasi.

**Mengapa Authorization Code Flow lebih aman daripada meminta password langsung ke aplikasi?**

Dengan Authorization Code Flow, password hanya diberikan kepada identity provider, tidak pernah kepada aplikasi. Aplikasi menerima authorization code sekali pakai melalui back channel dan menukarnya menjadi token. Kombinasi PKCE mengikat code pada pembuat request sehingga code yang dicuri tidak dapat ditukar tanpa code_verifier. Flow ini juga memungkinkan SSO, consent, MFA, dan pencabutan sesi terpusat, yang tidak mungkin jika aplikasi menyimpan password pengguna.

**Apa yang harus dicek ketika memvalidasi JWT?**

- Signature dengan public key dari JWKS (bukan sekadar decode base64).
- iss sesuai issuer yang diharapkan.
- aud sesuai client/resource yang dituju.
- exp/nbf/iat dengan toleransi clock skew yang kecil.
- Algoritma dibatasi oleh policy lokal (tolak none atau algoritma tak diizinkan).
- state dan nonce pada flow OIDC.
- Claim otorisasi (role/scope) diambil hanya dari token yang sudah lolos validasi.

**Bagaimana SSO mengurangi beban user tetapi juga menambah risiko konsentrasi identitas?**

SSO mengurangi jumlah password dan login berulang karena satu sesi berlaku untuk banyak aplikasi. Namun satu kredensial yang dicuri atau sesi yang dibajak membuka akses lintas aplikasi, dan gangguan pada identity provider berdampak ke semua relying party. Mitigasinya: MFA, token berumur pendek, refresh rotation, revocation, audit terpusat, dan desain fail closed untuk endpoint terlindungi.

**Apa strategi logout yang benar pada aplikasi berbasis token?**

Bedakan tiga lapisan:

- (a) hapus sesi lokal aplikasi (cookie Flask),
- (b) akhiri sesi SSO Keycloak melalui RP-Initiated Logout, dan
- (c) cabut/anggap token tetap valid sampai expiry bila tidak ada introspection atau revocation.

Strategi yang benar: hapus cookie dengan atribut tepat, arahkan ke end_session_endpoint, sampaikan kepada pengguna bahwa access token yang sudah diterbitkan dapat tetap valid sampai kedaluwarsa, dan gunakan access token berumur pendek untuk mempersempit jendela risiko.

## Bukti minimum

- Screenshot docker compose ps atau docker ps yang menunjukkan service berjalan.

![Screenshot image11](./assets/bab-9/image11.png)

- Screenshot hasil curl/browser/API/dashboard sesuai target bab.

![Screenshot image12](./assets/bab-9/image12.png)

- Cuplikan log atau query yang membuktikan sistem bekerja.

![Screenshot image13](./assets/bab-9/image13.png)

## Analisis wajib

**Jelaskan satu masalah yang muncul dan cara Anda mendiagnosisnya.**

Aplikasi crash ModuleNotFoundError: No module named 'requests'.

Gejala: container app berstatus Restarting. docker compose logs app menunjukkan stack trace dari authlib.integrations.flask_client. requirements.txt cheatsheet tidak mencantumkan requests, padahal integrasi Flask Authlib mengimpornya. Perbaikan: tambahkan requests==2.32.4, rebuild image.

![Screenshot image14](./assets/bab-9/image14.png)

**Jelaskan risiko keamanan atau operasional yang relevan pada bab ini.**

- start-dev dan HTTP sengaja tidak aman untuk produksi: tanpa TLS, hostname dinamis, dan admin console terbuka pada loopback. Siapa pun yang memiliki akses ke host dapat mencoba kredensial admin.
- Secret di .env berada pada disk lokal tanpa secret manager; file juga bisa tersalin ke backup atau shell history.
- Logout bukan revocation. /logout hanya menghapus cookie Flask; access token tetap valid sampai exp. Sesi SSO Keycloak juga tetap hidup sampai logout SSO atau timeout.
- Realm import bersifat IGNORE_EXISTING. Perubahan JSON tidak otomatis diterapkan setelah realm ada; terjadi configuration drift tanpa peringatan.
- Cookie Secure + SameSite=None pada HTTP. Keycloak menandai cookie lintas-site sebagai Secure. Browser modern menganggap *.localhost sebagai origin tepercaya, tetapi klien non-browser (curl) menolaknya; ini menyulitkan pengujian otomatis.
- Single instance tanpa uji restore. Database adalah state kritis: kehilangan volume berarti kehilangan seluruh user, realm, dan sesi.
- Brute force dan MFA. bruteForceProtected aktif, tetapi admin belum diwajibkan MFA; recovery akun belum diuji.

**Berikan rekomendasi perbaikan bila lab ini akan dibawa ke production-like environment.**

1. Jalankan Keycloak dengan start (bukan start-dev), TLS di reverse proxy, KC_HOSTNAME dan proxy-headers yang tepat, serta jangan publikasikan port manajemen 9000.
2. Simpan seluruh secret di secret manager; rotasi FLASK_CLIENT_SECRET, password database, dan kredensial admin; hapus .env setelah selesai.
3. Aktifkan MFA untuk administrator, password policy yang kuat, pembatasan network pada admin console, dan uji prosedur recovery.
4. Perpendek access token dan aktifkan refresh token rotation; gunakan introspection atau revocation bila logout harus segera berlaku.
5. Backup database terenkripsi + uji restore versi-kompatibel; dokumentasikan prosedur upgrade Keycloak.
6. Untuk ketersediaan, jalankan minimal dua instance Keycloak di belakang load balancer dengan database bersama, readiness probe, metrics, dan alert.
7. Kirim audit event (login, gagal login, perubahan role, tindakan admin) ke log terpusat; korelasikan dengan log aplikasi tanpa merekam token.
8. Pertahankan hardening: non-root, read_only, cap_drop: ALL, limit PID/memori, no-new-privileges, dan network terpisah antara database dan edge.
9. Tambahkan pipeline CI: validate-lab.sh, uji negatif, matriks RBAC, image scan (Trivy/Grype), SBOM, dan pin image berdasarkan digest.
10. Lakukan access review berkala (joiner/mover/leaver) serta pisahkan role aplikasi dari role administrator identity provider.
