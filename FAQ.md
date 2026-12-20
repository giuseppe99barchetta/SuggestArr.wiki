# FAQ

Answers come from the [Installation Guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/INSTALLATION.md); see its Troubleshooting section for more.

**Which media servers are supported?**
Plex, Jellyfin and Emby.

**Do I need Seer?**
No. Set **Connections → Where requests go** to **Radarr & Sonarr** (Radarr v5+, Sonarr v4+) to deliver requests directly. Auto-decline of pending requests still needs Seer.

**SuggestArr cannot reach my media server or Seer.**
Inside the container `localhost` is the container itself. Use the Compose service name (e.g. `http://jellyfin:8096`) or the host's LAN IP.

**My configuration resets after an update.**
The volume is probably wrong. The host folder must be mounted at `/app/config/config_files`.

**I am logged out after every restart.**
Make sure `config_files/secret.key` persists. If it changes, all sessions become invalid.

**How do I see more logs?**
Set **Log level** to `DEBUG` in Settings → Advanced, reproduce the issue, then set it back to `INFO`. The `LOG_LEVEL` container variable is not applied to the application logger. `app.log` is in `config_files`, and `docker logs suggestarr` works too.

**My AI provider fails.**
Check that the base URL includes `/v1` for local OpenAI-compatible providers, that the model exists (pulled, for Ollama), and that the container can reach the provider.

**How do I run behind a reverse proxy or under a subpath?**
See [Reverse Proxy](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/INSTALLATION.md#reverse-proxy) (`SUBPATH`, `SUGGESTARR_ALLOWED_ORIGINS`).

**Can I use the API?**
Yes, the stable API is under `/api/v1`, with Swagger UI at `/docs`. See the [API guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/API.md). Endpoints under `/api/*` are internal.

**Where do I ask for help?**
[Discord](https://discord.gg/JXwFd3PnXY) or a [GitHub issue](https://github.com/giuseppe99barchetta/SuggestArr/issues).
