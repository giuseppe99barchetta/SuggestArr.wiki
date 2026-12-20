# Installation

Docker Compose is the recommended install: one container holds the Python backend, the built web UI and the scheduler. Images are on Docker Hub (`ciuse99/suggestarr`) and GitHub Container Registry (`ghcr.io/giuseppe99barchetta/suggestarr`); both are built for `linux/amd64` and `linux/arm64`.

The step-by-step first setup is in [Getting Started](Getting-Started). This page covers the platforms and deployment details.

## Docker Compose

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

If you change `SUGGESTARR_PORT`, change the mapped port to match.

### What lives in `config_files`

| File | Purpose |
| --- | --- |
| `config.yaml` | App settings and integration values |
| `requests.db` | SQLite database (default mode) |
| `secret.key` | JWT signing key. Losing it signs everyone out |
| `app.log` | Rotating application log |

## TrueNAS SCALE

SuggestArr is in the TrueNAS **community** catalog ([catalog page](https://apps.truenas.com/catalog/suggestarr_community/)).

1. Open **Apps → Discover Apps** and search for *SuggestArr*.
2. Click **Install** and set the time zone.
3. Keep the default **WebUI Port** (`30566`) or choose another free port.
4. For **Config Storage**, keep *ixVolume* or choose a *Host Path*. A host path must be writable by the `apps` user (UID/GID 568), which the app runs as.
5. Save, wait until the app is **Running**, open the Web UI from the app page and follow the setup wizard.

Image updates reach the catalog automatically; update the app from the **Installed** apps page.

## Unraid

SuggestArr is listed in **Community Applications**.

1. Open the **Apps** tab and search for *SuggestArr*.
2. Click **Install**, check the **Config** path (default `/mnt/user/appdata/suggestarr`) and the Web UI port, then apply.
3. Open the Web UI from the Docker tab and follow the setup wizard.

The repository also ships an official template, [`unraid/template.xml`](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/unraid/template.xml) (bridge networking, port `5000`, `TZ` and `LOG_LEVEL`). The container runs on Alpine: open its console with `sh`, not `bash`.

## From source

Useful for development; Docker is better for normal use. You need Python 3.13 and Node.js 22.

Linux or macOS, from the repository root:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r api_service/requirements.txt

cd client && npm ci && npm run build && cd ..
mkdir -p static && cp -R client/dist/* static/

export SUGGESTARR_PORT=5000
python -m api_service.app
```

On Windows PowerShell the steps are the same (activate with `.\.venv\Scripts\Activate.ps1`, copy with `Copy-Item -Path client\dist\* -Destination static -Recurse -Force`, set the port with `$env:SUGGESTARR_PORT = "5000"`). The full commands are in the [Installation Guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/INSTALLATION.md#source-install).

## External database

SQLite is the default and the right choice for most home installs. Use PostgreSQL or MySQL/MariaDB for many users, many jobs, or central backups. Choose the engine under **Database** (see [Configuration → Database](Configuration#database)), or set it in `config.yaml`:

```yaml
DB_TYPE: postgres        # or mysql (also used for MariaDB)
DB_HOST: postgres
DB_PORT: 5432            # 3306 for MySQL/MariaDB
DB_USER: suggestarr
DB_PASSWORD: change-me
DB_NAME: suggestarr
```

With Docker Compose, put the database and SuggestArr on the same Compose network and use the database service name as host. Switching engines does **not** move existing data.

## Reverse proxy

SuggestArr can run behind a reverse proxy.

- Keep SuggestArr listening internally on port `5000` and terminate HTTPS at the proxy.
- Forward `X-Forwarded-For`, `X-Forwarded-Proto` and `Host`.
- Set `SUGGESTARR_ALLOWED_ORIGINS` if the frontend is served from a different origin.
- Set `SUBPATH` only when hosting under a path such as `/suggestarr` (also available as **Subpath** under **System → Access & routing**).

```yaml
environment:
  - SUGGESTARR_PORT=5000
  - SUGGESTARR_ALLOWED_ORIGINS=https://suggestarr.example.com
```

Subpath example: `SUBPATH=suggestarr`, then proxy `https://example.com/suggestarr`.

## Authentication modes

Authentication is on by default and should stay on. The mode is set under **System → Access & routing → Authentication mode**.

| Mode | Behaviour |
| --- | --- |
| **Require Login** (`enabled`) | Normal sign-in. Default |
| **Allow Local Network Without Login** (`local_bypass`) | Clients in the trusted networks (`AUTH_TRUSTED_CIDRS`) skip sign-in |
| **Sign In Through Reverse Proxy (SSO)** (`trusted_header`) | Your proxy (Authelia, Authentik, oauth2-proxy, Traefik forward-auth) signs people in and passes the username in a header |
| **Disable Authentication** (`disabled`) | No sign-in at all. Isolated testing only |

![System page, with Access & routing](images/system.png)

For `trusted_header`, list **only your proxy's address** as trusted (for example `AUTH_TRUSTED_CIDRS=10.0.20.11/32`): anyone who can reach SuggestArr directly from a trusted range can pick any identity. While the trusted range is left at its wide default, the header is believed only from localhost. For `local_bypass` behind a proxy, also list each proxy in `AUTH_TRUSTED_PROXY_CIDRS`.

Self-registration is off by default (`ALLOW_REGISTRATION=false`); only admins create accounts. Never expose SuggestArr publicly with authentication disabled or local bypass enabled unless another trusted layer protects it. Full details, including the SSO example, are in the [Installation Guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/INSTALLATION.md#authentication).

## Ollama (local AI)

To run a local model next to SuggestArr, add an `ollama` service to the same Compose file:

```yaml
  ollama:
    image: ollama/ollama
    container_name: ollama
    restart: unless-stopped
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama

volumes:
  ollama_data:
```

Pull a model (`docker exec -it ollama ollama pull mistral`), then set **AI provider → Base URL** to `http://ollama:11434/v1`, **Model** to `mistral`, and leave the API key empty (or enter any placeholder). See [Configuration → AI provider](Configuration#ai-provider).
