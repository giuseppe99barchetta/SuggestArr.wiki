# Installation

Docker Compose is the recommended install. Images are on Docker Hub (`ciuse99/suggestarr`) and GitHub Container Registry (`ghcr.io/giuseppe99barchetta/suggestarr`).

You need a [TMDb API key](https://www.themoviedb.org/settings/api), one media server (Plex, Jellyfin or Emby), and Seer (or Radarr v5+ and Sonarr v4+ for direct requests).

## Quick start

```bash
mkdir suggestarr && cd suggestarr && mkdir config_files
```

`docker-compose.yml`:

```yaml
services:
  suggestarr:
    image: ciuse99/suggestarr:latest
    container_name: suggestarr
    restart: unless-stopped
    ports:
      - "5000:5000"
    volumes:
      - ./config_files:/app/config/config_files
    environment:
      - SUGGESTARR_PORT=5000
      - TZ=Europe/Rome
```

```bash
docker compose up -d
```

Open `http://localhost:5000`, create the first admin account and follow the setup wizard.

- Keep `config_files` backed up and mounted: it holds `config.yaml`, the SQLite database and `secret.key`.
- From inside the container, `localhost` is the container itself. Use the Compose service name or the host's LAN IP for your media server and Seer.
- Update with `docker compose pull && docker compose up -d`.

## Other platforms and details

TrueNAS SCALE, Unraid, source install, external database, reverse proxy, authentication, backup/restore and troubleshooting are covered in the [Installation Guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/INSTALLATION.md).
