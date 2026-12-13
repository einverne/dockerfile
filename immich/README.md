# Immich

Self-hosted photo and video backup, based on the official compose of v3.4.2.

## Deploy

```bash
cp env .env   # change DB_PASSWORD (A-Za-z0-9 only)
mkdir -p ~/immich/{library,postgres,model-cache}
docker compose up -d
```

## Data

All data lives under `~/immich`:

- `library/` uploaded photos, thumbnails, encoded videos, and automatic DB dumps (`library/backups/`)
- `postgres/` PostgreSQL data, do not back up while running, use a dump instead
- `model-cache/` machine learning models, can be re-downloaded

## Access

The web UI binds to `127.0.0.1:2283` only and is exposed via Cloudflare Tunnel.

## Upgrade

Read the release notes, update `IMMICH_VERSION` in `.env`, then `docker compose pull && docker compose up -d`.
