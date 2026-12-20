# Configuration

Everything is configured in the web UI; the setup wizard covers the essentials on first run. Settings are saved to `config.yaml` in your `config_files` volume. The UI areas below follow the [Installation Guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/INSTALLATION.md#configuration-screenshots).

| Area | What you set |
| --- | --- |
| **Services** | TMDb key, optional OMDb and MDBList keys, media server (Plex, Jellyfin or Emby), Seer, and the shared Trakt / Simkl app credentials |
| **Users / Profile** | Admins manage local accounts; each user links their own media-server account, then optionally their own Trakt and Simkl accounts |
| **Jobs** | Automated recommendation, discover and list-import jobs: schedule (preset or cron), filters, limits, preview and run now |
| **Database** | SQLite (default) or PostgreSQL / MySQL / MariaDB |
| **Advanced** | AI provider, log level, caching, API timeouts, reverse-proxy subpath, registration, authentication, Cleanup Automation |

Where requests go (**Connections → Where requests go**): **Seer** (default), **Radarr & Sonarr**, or **Both**.

Defaults worth keeping: authentication on, SQLite for home installs, daily or every-12-hours jobs, and dry-run before aggressive automation or Cleanup Automation.

## More

- [Feature Guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/FEATURES.md): request approval, list import, Trakt, cleanup, AI recommendations and AI Search
- [Best configuration](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/INSTALLATION.md#best-configuration): recommended filter values and job practices
- [Reverse proxy](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/INSTALLATION.md#reverse-proxy), [authentication](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/INSTALLATION.md#authentication), [external database](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/INSTALLATION.md#external-database)
