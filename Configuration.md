# Configuration

Everything is configured in the web UI. Settings are saved to `config.yaml` in your `config_files` volume (integration credentials and per-user data live in the database). This page follows the sidebar of SuggestArr v3.8.

| Sidebar page | Who | What it is for |
| --- | --- | --- |
| [Home](#home-requests-and-ai-search) | everyone | Stats, suggestions waiting for approval, recap |
| [Requests](#home-requests-and-ai-search) | everyone | Approve suggestions and follow what was sent |
| [AI Search](#home-requests-and-ai-search) | everyone | Find titles with a plain-language description |
| [Ratings](#ratings) | everyone | Your own ratings |
| [Jobs](#jobs) | everyone (admins can hide pages per user) | Scheduled and one-off automation |
| [Connections](#connections) | admin | TMDb, media server, Seer, Radarr and Sonarr, extras |
| [AI provider](#ai-provider) | admin | The language model behind AI features |
| [Approvals](#approvals) | admin | Approval flow, expiry, replacement, next season, **Who sees what** |
| [Users](#users) | admin | Accounts, roles, page access, sign-ups |
| [Profile](#profile) | everyone | Your account, linked services, notifications, API keys |
| [Webhooks](#webhooks) | admin | Notifications and signed events |
| [Cleanup](#cleanup) | admin | Remove old unwanted SuggestArr requests |
| [Database](#database) | admin | SQLite, PostgreSQL or MySQL/MariaDB |
| [System](#system) | admin | Logging, cache, sign-in mode, subpath, backup |
| [Logs](#logs) | admin | Live application log |

Good defaults: authentication on, SQLite for home installs, daily or every-12-hours jobs, and dry-run before aggressive automation or Cleanup.

## Connections

The services SuggestArr reads from and sends requests to. Working services are folded; open one with **Edit**, test it, then save.

![Connections page](images/services.png)

**Where requests go** (top of the page) chooses how approved suggestions are delivered:

- **Seer** (default): requests go through Jellyseerr/Overseerr, using its users and approvals.
- **Radarr & Sonarr**: titles are added straight to Radarr (movies, v5+) and Sonarr (TV, v4+) and searched for. No Seer needed. Every title SuggestArr adds is tagged `suggestarr`.
- **Both**: Seer handles the requests; Radarr and Sonarr are only read to skip titles you already own.

Switching never reroutes requests already queued: each is delivered by the backend it was queued for. If the backend is unreachable, requests stay queued and are retried every 5 minutes; after 7 days of continuous unavailability they fail.

**Required**

- **Media server**: Jellyfin, Plex or Emby; URL and token, then the libraries and users SuggestArr reads. Use **Test & load** to fetch them. Plex also offers **Sign in with Plex**. An optional **External URL** is the address your browser uses for links when the main URL is internal.
- **Jellyseerr / Overseerr** (Seer): URL and API token. **Delay between requests** (default 2 seconds, 0 to 60) spaces the requests jobs queue so a large batch does not make Seer skip notifications. You can also choose a specific Seer user for requests.
- **TMDB**: your API key. It powers recommendations, posters and metadata.

**Optional extras**: Radarr and Sonarr (URL, API key, default quality profile and root folder), OMDb (IMDb ratings for filters), MDBList (public list import), Trakt and Simkl (shared app Client ID; see [Trakt and Simkl](Features#trakt-and-simkl)) and Floppy (URL; each user adds their own token in Profile).

![Media server card, expanded](images/services-media.png)

Use full HTTP/HTTPS base URLs without embedded credentials. Integrations do not follow redirects, so enter the final URL. Changing an existing URL requires entering the token again.

## AI provider

The language model behind **AI Search** and AI recommendations. Any OpenAI-compatible API works: OpenAI, Ollama, LM Studio, OpenRouter, LiteLLM and others.

![AI provider page](images/ai-provider.png)

| Field | Notes |
| --- | --- |
| **Use AI suggestion algorithm** | Lets recommendation jobs use the AI. Without a provider, jobs fall back to the TMDb algorithm |
| **API key** | Required for OpenAI and hosted providers. Local providers accept any placeholder (for example `sk-local`) |
| **Model** | For example `gpt-4o-mini`, or the Ollama model tag |
| **Base URL** | Blank for OpenAI. `http://localhost:11434/v1` for Ollama, `http://localhost:1234/v1` for LM Studio |
| **Advanced AI settings** | Temperature, reasoning effort, job timeout, web search context |

Use **Test connection** after changes. The **i** button in the card header opens an in-app setup guide. From a container, replace `localhost` with the service name or the host IP.

## Approvals

How suggestions are reviewed before they reach Seer (or Radarr and Sonarr).

![Approvals page](images/approvals.png)

- **Approval flow**: **Require approval before delivery** holds every new suggestion in SuggestArr until someone approves it. **Pause jobs while approvals are pending** waits for the queue to be reviewed before the next run. **Auto-reject after** drops suggestions left unreviewed for the set number of days (`0` keeps them forever). New jobs follow this global setting; each job can override it.
- **Seerr pending requests** (Seer only): **Auto-decline after** expires requests still waiting in Seer. `0` disables it. Keep **Preview only (dry-run)** on, use **Preview now**, and read the activity log before allowing real declines. Runs daily at 04:30 server time. Only requests SuggestArr delivered after upgrading are tracked, and the Seer key needs `MANAGE_REQUESTS` or `ADMIN` permissions.
- **Replace rejected requests**: **Generate an alternative after rejection** tries one new title when a tracked request is declined (checked every 15 minutes). With Radarr & Sonarr delivery it reacts to rejecting a suggestion in SuggestArr.
- **Next-season follow-up**: **Request the next season automatically** asks for season N+1 when people near the end of season N. Off by default; reads the history of all accounts on the media server. See [Features](Features#next-season-follow-up).

### Who sees what

At the bottom of Approvals. **Request visibility**:

| Option | Effect |
| --- | --- |
| **Everyone sees everything** | Every user sees every request |
| **Users see their own** | Users see requests for their linked accounts; admins still see all |
| **Everyone sees their own** | Admins are limited to their linked accounts too |

A suggestion belongs to whoever is linked to the media account it was made for; suggestions without an owner stay with the admins. With **own** or **own all**, each media user gets their own suggestion of a title, so one person's rejection no longer hides it from the others. The title is still requested only once. **Default title language** is used for everyone who has not picked one in their profile.

![Who sees what](images/approvals-visibility.png)

## Users

SuggestArr accounts, their roles, and who can sign up. Your own settings are under [Profile](#profile).

![Users page](images/users.png)

- The counters at the top show accounts, enabled sign-ins, administrators and accounts linked to the selected media server. Search by account or linked username and filter by role.
- Each card shows page access, membership dates, the linked media account and the Seer identity used for requests. **Enabled** means the account can sign in, not that the person is online.
- **New User** creates a local account. **Role & permissions** sets the role, which pages the user can open, and whether they may use their own AI provider.
- **Link Jellyfin** (or Plex, Emby) assigns a media-server account to a SuggestArr account; users can also do it themselves in Profile.
- **Self-Registration** (**Allow sign-ups**) is off by default. When on, you choose which pages a self-registered account sees (default: Requests, Jobs, Profile).

## Profile

Everything personal: **Account** (name, password), **Appearance** (System, Light or Dark), **Notifications** (Discord, Telegram or ntfy), **Rate what you watch** (rating prompts), **Requests** preferences, and **API keys** for external integrations (the full key is shown once). It is also where each person links their media-server account and, optionally, Trakt, Simkl and Floppy, and manages their recommendation history (CSV import or manual titles). See [Features](Features).

## Jobs

Jobs are the automation: what to look for, with which filters, how often, and how requests are delivered.

![Jobs page](images/jobs.png)

The **New job** dialog has four sections:

1. **What to look for**: job type (**Discover**, **Recommendation**, **Trakt Recommendations**, **Import list**), media type (Movies or TV) and a name.
2. **Filters**: rating source (TMDb, IMDb through OMDb, or both), minimum rating and votes, genres to include and exclude, release dates, runtime, language, countries of origin, TMDb keywords to exclude, streaming services to exclude, and for recommendation jobs a **Taste context** and watch-history options.
3. **Schedule**: **Daily**, **Weekly**, **Every 12h**, **Every 6h** or a custom cron expression. Numeric weekdays follow standard cron (`0` and `7` are Sunday). **Pause if suggestions remain unwatched** and a pause while approvals or Seer requests are pending are also set here.
4. **Requests**: delivery (global default, always approve, or send automatically), who the request is made as, quality profile, root folder and tags for Radarr and Sonarr, request limits per run and per user, and **Pending per user** (cap on suggestions awaiting approval).

![New job dialog](images/job-new.png)

On each job card: **Preview** (shows what would be requested, creates nothing), **Run now**, and a **⋯** menu with pause, edit, duplicate and delete. **Import list once** imports a public MDBList or Trakt list without creating a job. Run history is kept per job.

Good practice: one focused movie job and one focused TV job instead of one broad job; preview first; keep result counts low for frequent jobs. Starting values that work well: similar titles per movie 5 and per show 2, TMDb rating 6.5 or higher, at least 100 votes, **first season only** for TV if you want requests kept small.

## Webhooks

Notifications and signed events for other tools. **Add destination** creates one for Discord, Telegram or ntfy, or a generic signed JSON receiver (Home Assistant, n8n, any automation).

![Webhooks page](images/webhooks.png)

- Choose the events a destination receives: suggestions (`suggestion.created`, `.awaiting_approval`, `.approved`, `.rejected`), requests (`request.submitted`, `.failed`, `.available`) and automation (`run.failed`, `job.completed`, `job.skipped`).
- JSON destinations need a secret of 16 or more characters and are signed with HMAC-SHA256.
- Deliveries are queued and retried automatically; **Recent deliveries** shows status and errors and lets you requeue one.
- **Allowed hostnames** restricts delivery to listed hosts. Destinations on private networks are rejected unless explicitly allowed.

Details and signature verification: [API guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/API.md#outbound-webhooks).

## Cleanup

Deletes SuggestArr requests, and their media files, when nobody favorited the title in your media server within a grace period. **Off by default and destructive in real mode.**

![Cleanup page](images/cleanup.png)

- **Enable cleanup automation**: runs daily at 04:15 server time.
- **Dry-run mode** (on by default): logs what would be deleted without touching files.
- **Grace period (days)**: how long after the request before a title becomes a candidate.
- **Run now (dry-run)** and **Run now (real)**, plus an **Audit log**.

Plex keeps titles you rated 10 with the account behind the Plex token; Jellyfin and Emby keep favorites of the users selected in Connections. A run that would delete too many titles stops and asks for confirmation (**Run anyway**). With Radarr & Sonarr delivery only titles tagged `suggestarr` are ever deleted. Recommended: keep dry-run on, set 14 or 30 days, and review the audit log over several cycles.

## Database

![Database page](images/database.png)

Choose **SQLite** (default: a single file next to the config, nothing to set up; back up `requests.db`), **PostgreSQL** or **MySQL / MariaDB** (host, port, name, user, password). Switching engines does not move existing data.

Once a day (05:00) SuggestArr deletes what nothing reads any more: expired sessions, delivered or permanently failed webhook deliveries after 30 days, Cleanup audit rows after 90 days. Requests, suggestions and run history are kept.

## System

![System page](images/system.png)

- **Debug & appearance**: **Log level** (Error, Warning, Info, Debug), **Debug mode**, **Performance monitoring**, background options for setup and sign-in screens.
- **Cache**: TMDb response cache lifetime (1 to 168 hours), maximum size (10 to 1024 MB), **Clear cache**.
- **Access & routing**: **Authentication mode** (see [Installation](Installation#authentication-modes)) and **Subpath** for reverse proxies.
- **Configuration management**: **Export** a backup, **Import** one, or **Reset** SuggestArr (discards your configuration). See [Upgrading → Backup](Upgrading#backup-and-restore).

## Logs

Live application log with filter by message and by severity (All, Debug, Info, Warning, Error). **Live** keeps refreshing.

![Logs page](images/logs.png)

## Ratings

Rate the titles you watched, or keep some out of your suggestions. High ratings steer suggestions; low ratings are never used as a starting point. Ratings belong to your account and media profile.

## Home, Requests and AI Search

These are day-to-day pages, described in [Features](Features): **Home** shows stats and suggestions waiting for you, **Requests** lists everything (tabs **Needs approval**, **All requests**, **By watched title**, **AI Search**), and **AI Search** finds titles from a description.
