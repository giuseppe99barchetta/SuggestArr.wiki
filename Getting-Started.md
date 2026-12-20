# Getting Started

From nothing to a first batch of suggestions. Allow about 15 minutes.

## 1. What you need

- **Docker and Docker Compose** (other ways to run it are in [Installation](Installation)).
- A **[TMDb API key](https://www.themoviedb.org/settings/api)**.
- One media server: **Jellyfin, Plex or Emby**, with at least one user who has watch history.
- One way to deliver requests: **Seer** (Jellyseerr/Overseerr), or **Radarr v5+ and Sonarr v4+** for direct delivery.
- SuggestArr must be able to reach TMDb, your media server and Seer (or Radarr and Sonarr) over the network.

Optional: an OMDb or MDBList key, an OpenAI-compatible AI provider, Trakt or Simkl apps. They can be added later.

## 2. Start the container

```bash
mkdir suggestarr && cd suggestarr
mkdir config_files
```

Create `docker-compose.yml`:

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

Set `TZ` to your own time zone, then start it:

```bash
docker compose up -d
```

> **Keep the `config_files` volume.** It holds `config.yaml`, the SQLite database (`requests.db`), `secret.key` and `app.log`. Without it, every update starts from scratch.

## 3. Create the admin account

Open `http://localhost:5000` (or `http://<host-ip>:5000` from another machine). On first run SuggestArr asks you to create the admin account.

![Create Admin Account screen](images/first-run-admin.png)

## 4. Run the setup wizard

After you sign in, the wizard guides you through the required steps. Optional steps can be done later from the dashboard. You can also restore an exported configuration with **Import Configuration**.

![Setup wizard welcome screen](images/setup-wizard.png)

![Setup wizard, step 1: media service](images/setup-step.png)

The steps, in order:

| Step | Required | What to enter |
| --- | --- | --- |
| Media Service | yes | Jellyfin, Plex or Emby, its URL and token (Plex also offers **Sign in with Plex**), then the libraries and users to read |
| TMDB | yes | Your TMDb API key |
| Request backend | yes | **Seer**, **Radarr & Sonarr**, or **Both** |
| Seer, or Radarr & Sonarr | yes | URL and API key of the service(s) that receive requests |
| Trakt, Simkl | optional | Shared app Client ID (users link their own accounts later) |
| Schedule | yes | How often SuggestArr looks for new titles |
| OMDb | optional | Key for IMDb-rating filters |
| Database | optional | Only if you do not want the default SQLite |
| Content Filters | optional | Genres, ratings, regions |

**Addresses between containers.** Inside the SuggestArr container `localhost` means the container itself. Use the Compose service name when everything shares a Compose network, for example `http://jellyfin:8096` and `http://jellyseerr:5055`. If a service runs on the Docker host, use the host's LAN IP, for example `http://192.168.1.10:8096`.

Use **Test connection** (or **Test & load** for the media server) on each card before you continue.

## 5. Check your connections

Everything the wizard asked can be changed later under **Connections**. Working services are folded; open one with **Edit**.

![Connections page](images/services.png)

## 6. Let people link their accounts

Suggestions are made per media-server user. Each person opens **Profile** and links their Plex, Jellyfin or Emby account. After that they can optionally link their own Trakt or Simkl account. Admins can also assign accounts from **Users**. See [Configuration → Users](Configuration#users).

## 7. Create and preview your first job

Open **Jobs** and press **New job**.

![New job dialog](images/job-new.png)

A job has four parts, shown on the left of the dialog: **What to look for**, **Filters**, **Schedule** and **Requests**. Job types:

- **Discover**: finds content using TMDb filters, independent of watch history.
- **Recommendation**: suggestions based on each user's watch history.
- **Trakt Recommendations**: personalised lists from Trakt (needs the Trakt app configured in Connections).
- **Import list**: imports missing titles from a public MDBList or Trakt list.

For a first job, a **Recommendation** job for movies with the default schedule is enough (choose which users it reads history from). Then:

1. Save the job.
2. Press **Preview** on its card. It shows what the job would request, without requesting anything.
3. Press **Run now** when the result looks right.

![Jobs page](images/jobs.png)

> **Start safe.** Turn on **Require approval before delivery** (**Approvals** page) so you review suggestions before anything is requested. Start with a daily or every-12-hours schedule and raise the frequency only when requests look good.

## 8. Review what was suggested

With approval on, suggestions appear on **Home** and under **Requests → Needs approval**. On Home you can focus a card and press **A** to approve, **R** to reject or **S** if you have already seen it. The **Requests** page lists everything sent so far.

![Requests page](images/requests.png)

Approved titles are sent to Seer (or Radarr and Sonarr). Seer's own approval rules still apply after that.

## What next?

- Add an AI provider for AI recommendations and AI Search: [Configuration → AI provider](Configuration#ai-provider).
- Tune filters and limits: [Configuration → Jobs](Configuration#jobs).
- Put it behind HTTPS: [Installation → Reverse proxy](Installation#reverse-proxy).
- Something not connecting? [Troubleshooting & FAQ](FAQ).
