# Praktikum Bab 9 — IAM Keycloak + OIDC/PKCE + RBAC

Salinan hasil praktikum dari `~/docker-lab/bab-09` pada mesin praktikum.
Laporan lengkap: [`../../laporan-prak-bab-9.md`](../../laporan-prak-bab-9.md).

## Isi

```text
bab-9/
├── compose.yaml                  # db + keycloak + app
├── .env.example                  # dokumentasi variabel (bukan kredensial)
├── .gitignore
├── .dockerignore
├── app/
│   ├── Dockerfile                # multi-stage, non-root UID 10001
│   ├── app.py                    # Flask + Authlib OIDC, RBAC decorator
│   └── requirements.txt
├── realm/
│   └── devsecops-lab-realm.json   # realm, client, role, user, role mapper
└── scripts/
    ├── generate-env.sh
    ├── validate-lab.sh
    ├── negative-tests.sh
    └── collect-evidence.sh
```

## Menjalankan

```bash
mkdir -p ~/docker-lab/bab-09 && cd ~/docker-lab/bab-09
# salin isi direktori ini, lalu:
chmod +x scripts/*.sh
./scripts/generate-env.sh          # membuat .env acak, mode 600
./scripts/validate-lab.sh
docker compose build app
docker compose up -d
until curl -fsS http://localhost:9000/health/ready; do sleep 3; done
curl -fsS http://localhost:5000/healthz
```

Buka `http://localhost:5000`, login dengan `mahasiswa1` atau `adminlab`
(password ada di `.env`). Endpoint: `/viewer`, `/admin`, `/logout`, `/logout-sso`.

## Catatan penyimpangan dari cheatsheet (dan alasannya)

| Perubahan | Alasan |
| --- | --- |
| `requests==2.32.4` ditambahkan ke `requirements.txt` | Integrasi Flask Authlib mengimpor `requests`; tanpa ini container crash. |
| Network `edge` (non-internal) ditambahkan untuk Keycloak dan app | Pada Docker 29.10.2 + nftables, port `-p` tidak dibuat bila container hanya berada di network `internal: true`. `iam-net` tetap internal untuk database. |
| Protocol mapper `realm-roles-to-id-token` pada client | `realm_access.roles` tidak ada di userinfo/ID token secara default, sehingga RBAC selalu 403. |
| `ENV HOME=/tmp` pada image runtime | Gunicorn 26 mencoba membuat control socket di home yang read-only. |
| Uji "tanpa PKCE" mengharapkan 302, bukan 400 | Keycloak 26.7.2 menegakkan PKCE di token endpoint (`invalid_grant`), bukan di authorization endpoint. |

## Evidence

Teks evidence ada di [`reports/`](reports/). Screenshot nanti ditaruh di
`praktikum/assets/bab-9/`. File `.env`,
cookie, dan token **tidak** disalin ke repo.

## Cleanup

```bash
docker compose down --remove-orphans      # volume dipertahankan
docker compose down -v --remove-orphans   # hapus database lab (setelah evidence aman)
docker image rm devsecops-bab09-flask:1.0
```
