# Immich with Machine Learning for railway.app

![Template Header](./template-header.svg)

Deploy [Immich](https://immich.app) – the self-hosted Google Photos alternative – on Railway, **including the machine learning service** for smart search (CLIP), face detection and recognition.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/immich-with-ml?referralCode=2_sIT9&utm_medium=integration&utm_source=template&utm_campaign=generic)

# Deploy and Host Immich with Machine Learning

This template deploys four services that are already connected over Railway's private network:
**immich-server** (API, web UI and background jobs, public HTTPS domain), **immich-machine-learning**
(CPU inference for smart search, faces and OCR), **Postgres 14 with VectorChord** and **Valkey** as job queue.

## About Hosting Immich with Machine Learning

Each component runs as its own service. The photo library (`/data`), the ML model cache (`/cache`) and the
database live on persistent volumes, image versions are pinned to the official Immich release, and the database
password is generated for you. Only immich-server is public; Postgres, Valkey and the ML service stay private.

**Resource need:** plan with **about 4 GB RAM in total (roughly 40 USD/month at 10 USD per GB-month)** plus
storage for your photo library. Volumes are billed by used size.

## Why Deploy Immich with Machine Learning on Railway

* Machine learning included: CLIP smart search, face detection/recognition and OCR – unlike existing Immich templates without ML or stuck on 1.106.x
* The database image Immich officially requires (VectorChord), pinned to the release's docker-compose
* No inputs needed: generated database password, private networking, public domain
* Server and ML always run the same release, kept up to date by Renovate as one grouped pull request

## Common Use Cases

* A private Google Photos replacement for family photos and videos, with the Immich mobile apps
* Search your library by description ("dog on the beach") instead of file names
* Automatic grouping of people by face
* Self-hosted photo backup with full control over your data

## Dependencies for Immich with Machine Learning

| Service | Source | Volume |
| --- | --- | --- |
| immich-server | `server/` → `ghcr.io/immich-app/immich-server:v3.4.2` | `/data` |
| immich-machine-learning | `machine-learning/` → `ghcr.io/immich-app/immich-machine-learning:v3.4.2` | `/cache` |
| Postgres | `postgres/` → `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0` | `/var/lib/postgresql/data` |
| Valkey | `valkey/` → `valkey/valkey:9` | – |

### Deployment Dependencies

* [Immich](https://immich.app) and the [Immich documentation](https://docs.immich.app)
* [VectorChord](https://github.com/tensorchord/VectorChord)
* [Valkey](https://valkey.io)

## ✨ Features

* Immich **v3.4.2** (server + web UI) and **immich-machine-learning** (CPU) on the same pinned release
* Postgres 14 with **VectorChord** – the database image Immich officially requires (`ghcr.io/immich-app/postgres`)
* Valkey (Redis compatible) job queue, same image as the official compose file
* Generated database password, private networking between all services
* Persistent volumes for the photo library, the ML model cache and the database
* Public HTTPS domain for the web UI and the mobile apps
* Versions pinned to the official `docker-compose.yml` of the release, kept up to date by Renovate (server and ML update together)

## 🏗️ Architecture

```mermaid
flowchart LR
    Client(["🌐 Browser / Immich app"]) -->|HTTPS| Domain["Railway Public Domain"]
    Domain -->|"$PORT (2283)"| Server["immich-server"]
    Server --> Library[("Volume /data\nphoto library")]
    Server -->|"private :3003"| ML["immich-machine-learning\n(CPU)"]
    ML --> Cache[("Volume /cache\nmodels")]
    Server -->|"private :5432"| DB[("Postgres 14 + VectorChord")]
    DB --> PGVol[("Volume\n/var/lib/postgresql/data")]
    Server -->|"private :6379"| Valkey["Valkey"]
```

| Service | Image | Volume |
|---|---|---|
| `immich-server` | `ghcr.io/immich-app/immich-server:v3.4.2` | `/data` (uploads, thumbnails, encoded videos) |
| `immich-machine-learning` | `ghcr.io/immich-app/immich-machine-learning:v3.4.2` | `/cache` (downloaded models) |
| `Postgres` | `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0` | `/var/lib/postgresql/data` |
| `Valkey` | `docker.io/valkey/valkey:9` | – (queue only) |

## 🐍 How to Deploy

1. Click **Deploy on Railway**. No input is required – the database password is generated for you.
2. Wait until all four services are green. The first start of the server runs the database migrations (1–3 minutes).
3. Open the public domain of `immich-server` and create the **admin account** (the first user that signs up becomes admin).
4. Install the Immich app on your phone and use the same URL as server endpoint.

The first time a photo is processed, the machine learning service downloads its models (≈ 1 GB for the default CLIP and face models) into the `/cache` volume. Smart search and face recognition therefore start a few minutes after the first upload.

## 💸 Resources and storage costs

Immich keeps **all original photos and videos plus generated thumbnails and transcoded videos** on the `/data` volume. Railway bills volumes by size used (currently **$0.15 per GB and month**), so a 100 GB library costs about $15/month for storage alone – on top of RAM and CPU.

Measured on Railway (test deploy of v3.4.2, 12 Dec 2026, two test photos):

| Service | RAM after start | RAM peak (first ML run) |
|---|---|---|
| immich-server | ~ 0.85–0.95 GB | ~ 1.7 GB |
| immich-machine-learning | ~ 0.2 GB before first job | ~ 2–2.8 GB (CLIP, face and OCR models loaded) |
| Postgres (VectorChord) | ~ 0.9–1.0 GB | ~ 1.0 GB |
| Valkey | ~ 10 MB | ~ 25 MB |

Plan with **about 4 GB RAM in total (≈ $40/month at $10 per GB-month) plus storage**. The ML model cache needs ~ 2.2 GB on its volume, Postgres starts at ~ 0.5 GB.

Tips to keep the bill low:

* The ML service unloads models after 5 minutes of inactivity (`MACHINE_LEARNING_MODEL_TTL`, default 300 s).
* Disable video transcoding or lower the target resolution in *Administration → Video Transcoding*.
* Check the volume size of `immich-server` regularly and grow it in the Railway volume settings when needed.

## ⚙️ Configuration

All settings from the [Immich environment variables](https://docs.immich.app/install/environment-variables) can be added as Railway variables. Important ones:

| Variable | Service | Default |
|---|---|---|
| `TZ` | server | `Etc/UTC` |
| `DB_PASSWORD` | server | reference to `Postgres.POSTGRES_PASSWORD` |
| `IMMICH_MACHINE_LEARNING_URL` | server | `http://immich-machine-learning.railway.internal:3003` |
| `MACHINE_LEARNING_MODEL_TTL` | machine-learning | `300` |
| `MACHINE_LEARNING_WORKERS` | machine-learning | `1` |

Most other settings (OAuth, storage template, ML models, transcoding) are configured in the Immich web UI under *Administration*.

## Production recommendations (Railway)

* Keep secrets in Railway Variables, never commit them to `.env`
* Back up the Postgres volume **and** the `/data` volume – Immich needs both to restore a library ([backup guide](https://docs.immich.app/administration/backup-and-restore))
* Read the [Immich release notes](https://github.com/immich-app/immich/releases) before applying an update; server and ML must always run the same version
* Do not expose Postgres, Valkey or the ML service publicly – they only need private networking

## 🔄 Updates

[Renovate](https://docs.renovatebot.com/) watches the Dockerfiles in this repository:

* `server/` and `machine-learning/` are grouped into **one** pull request so both always run the same Immich release. Major versions wait for approval on the dependency dashboard.
* `postgres/` is only updated together with the official Immich `docker-compose.yml` (approval required).

Releases of this template are created with [release-please](https://github.com/googleapis/release-please).

## 🧪 Local test

```bash
DB_PASSWORD=change-me docker compose up --build
# open http://localhost:2283
```

## 📄 License

MIT – see [LICENSE](./LICENSE). Immich itself is licensed under AGPL-3.0 by its authors.
