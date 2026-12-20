# Features

What SuggestArr does and how each part behaves. Setup is in [Getting Started](Getting-Started); every settings page is in [Configuration](Configuration). The repository's [Feature Guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/FEATURES.md) goes deeper on edge cases.

- [Requests and approval](#requests-and-approval)
- [Jobs and recommendations](#jobs-and-recommendations)
- [AI recommendations](#ai-recommendations)
- [AI Search](#ai-search)
- [Public list import](#public-list-import)
- [Trakt and Simkl](#trakt-and-simkl)
- [Pausing jobs](#pausing-jobs)
- [Auto-decline and replacements](#auto-decline-and-replacements)
- [Next-season follow-up](#next-season-follow-up)
- [Cleanup](#cleanup)
- [Notifications, ratings and recaps](#notifications-ratings-and-recaps)
- [Public API](#public-api)

## Requests and approval

By default, suggestions are sent as soon as a job finds them. Turn on **Require approval before delivery** on the [Approvals](Configuration#approvals) page to hold them in SuggestArr first. Each job can follow that global setting or override it to always approve or always send.

Held suggestions appear on **Home** (**Waiting for your approval**) and on the **Requests** page under **Needs approval**. The job owner or an admin can **send** a suggestion to Seer, **reject** it, or **blacklist** it globally. **Approve all** and **Reject all** act on every waiting suggestion that matches the current filters (up to 1000 at a time).

![Requests page](images/requests.png)

- Tabs: **Needs approval**, **All requests**, **By watched title** (grouped by the title that triggered the suggestion), and **AI Search**. Filter by search text, sort, type, account, progress and status. **Select several** acts on many cards.
- Every suggestion can show a short reason, such as *Because sam watched Mr. Robot*.
- Cards show regional streaming providers from TMDb; providers you already subscribe to get an **On yours** badge so you can spot titles you can already stream.
- **My feedback** on a suggestion marks it interesting, not interesting, already seen, watching elsewhere, too similar, or save for later. It is personal to your account and media profile and does not blacklist the title for others. Negative feedback excludes it from future automated jobs for you; positive feedback moves similar candidates earlier.
- With request visibility **own**, each media user gets their own suggestion of a title; it is still requested only once. See [Who sees what](Configuration#who-sees-what).

### Which Seer user makes the request

You can make requests as one fixed Seer user (set it on the Seer card in Connections), or use **Mapped Seer user (fallback to technical)** in a job: SuggestArr matches the person whose history is processed to their Seer account and requests as them, falling back to the configured user if no match is found.

### Radarr and Sonarr instead of Seer

With **Radarr & Sonarr** delivery, titles are added straight to Radarr or Sonarr, tagged `suggestarr` (optionally also tagged with who it was suggested for). A job can override the quality profile, root folder and tags. Availability badges come from Radarr and Sonarr. Auto-decline of pending requests is the one feature that still needs Seer.

## Jobs and recommendations

A job runs on a schedule, or on demand with **Run now**. **Preview** shows what a job would request without requesting anything.

| Job type | What it does |
| --- | --- |
| **Recommendation** | Takes each selected user's recent watches (plus linked Trakt and Simkl history) and asks TMDb, or an AI model, for similar titles |
| **Discover** | Finds titles with TMDb filters, independent of anyone's history |
| **Trakt Recommendations** | Personalised lists from linked Trakt accounts |
| **Import list** | Imports missing titles from a public MDBList or Trakt list |

Before requesting, SuggestArr skips titles already in the library, already requested, blocked by feedback, or failing your filters (rating, genres, language, countries of origin, keywords, streaming services you already have, runtime, release dates). A job's request limit counts new requests only: Discover and Trakt jobs keep looking past titles you already have, up to 100 candidates per run.

Optional limits keep automation calm: **Automatic requests per user** (a rolling window; manual requests are not affected) and **Pending per user** (a cap on suggestions awaiting approval).

## AI recommendations

Optional. Configure an [AI provider](Configuration#ai-provider) and tick **Use AI suggestion algorithm**, then enable **Use AI recommendations** on a recommendation job. The model sees a user's recent watches as neutral context (not proof they liked them) and the media type and genres when TMDb has them, and returns candidates with a one-line reason for each.

- **Taste context** (up to 2000 characters): describe in your own words what to look for, such as directors you like, tone, or things to avoid. It only applies in AI mode, and the job's filters still decide what is requested.
- **Rotate watch history** (on by default for new AI jobs): each run draws up to 20 watched titles at random from the whole history, favouring what was rated highest, so consecutive runs do not repeat themselves.
- If the AI provider is not configured, the job falls back to the TMDb algorithm. If a configured provider times out or fails, that user and media type get no AI suggestions in that run and the error is logged.
- Supported providers include OpenAI, Ollama, OpenRouter, LiteLLM Proxy and any OpenAI-compatible API. Advanced settings cover temperature, reasoning effort and the job timeout (default 120 seconds).

## AI Search

Describe what you feel like watching, in plain language. The AI turns your text into TMDb filters (genres, era, language, minimum rating), ranks results and explains why each one fits. Results can be requested in one click.

![AI Search results](images/ai-search.png)

Examples: *"A psychological thriller from the 90s with a twist ending"*, *"Feel-good anime with strong friendships"*, *"80s sci-fi movies with practical effects"*.

- **Search options** lets you pick the original language (**From prompt**, **Any language**, or a specific one).
- It uses your own viewing history when your media account is linked and verified, and hides titles you have watched, dismissed or marked as seen.
- **Search for several people**: pick yourself and up to three others (type `@` to mention someone). The AI looks for titles all of them would enjoy. People can opt out in their Profile (**Allow others to include me in AI Search**). Selected people's names and watched titles are sent to your AI provider.
- **Search starters** and **Recent searches** help you begin; **Query interpretation** shows how the AI read your request.
- AI Search needs an AI provider but is independent of scheduled jobs.

An admin can let an individual account use its own AI provider (**Users → Role & permissions**); group searches and scheduled jobs always use the shared provider.

## Public list import

Create an **Import list** job to request missing titles from one public **MDBList** or **Trakt** list (including public Trakt Smart Lists). Configure an MDBList API key or the Trakt Client ID in [Connections](Configuration#connections) first.

- Paste a list URL such as `https://mdblist.com/lists/<user>/<list>` or `https://trakt.tv/users/<user>/lists/<list>`, then **Verify list**. Private lists, watchlists, seasons, episodes and people are not supported.
- **Preview list** checks up to 100 entries at a time without creating requests.
- **Import list once** processes the whole list in the background without creating a job; progress stays visible in Jobs and can be resumed.
- A scheduled import creates up to 20 new requests per run by default and resumes where it stopped next time.

## Trakt and Simkl

Both are optional and add each user's own watch history to recommendation jobs. Media-server history works without them.

1. The admin creates an app and stores its **Client ID** in [Connections](Configuration#connections):
   - **Trakt**: create an app at <https://developer.trakt.tv/apps/new> with the redirect URI `urn:ietf:wg:oauth:2.0:oob` (Trakt warns it is not HTTPS; that is expected). Newer Trakt apps have no Client Secret; older ones may keep theirs.
   - **Simkl**: create an **AUTH V2** app at <https://simkl.com/settings/developer/> and choose **TV, devices & command line**. No secret is needed.
2. Each user first links their media-server account in **Profile**, then clicks **Link Trakt** or **Link Simkl** and enters the shown code on the provider's page. Passwords never go through SuggestArr.
3. **Recent Trakt Preview** and **Recent Simkl Preview** in Profile show what is being read.
4. In a recommendation job, choose whether to use these services as seeds or to exclude what is already watched. Trakt ratings can also steer suggestions.

With **Send "Seen it" to Trakt** (Connections, Trakt card) a "Seen it" answer can rate or mark the title in the user's own Trakt account.

## Pausing jobs

Each job can pause itself so automation does not pile up:

- **Pause while Seer requests are pending**: the job is skipped while Seer still has requests awaiting approval. With Radarr & Sonarr delivery it waits for downloads in their queues instead.
- **Pause if suggestions remain unwatched**: the next run waits until people watched what was suggested (tracked per user for movies and TV).
- **Pause jobs while approvals are pending** (global, Approvals page): wait until the SuggestArr queue is reviewed.

Paused runs are logged as skipped with the reason. **Run now** explains the pause and offers **Run anyway** for that run only. A job never runs twice at once.

## Auto-decline and replacements

- **Auto-decline** (Seer only) expires Seer requests that stay pending for the set number of days. It starts in preview mode; media files are never touched.
- **Replace rejected requests** offers one alternative title, from the same job, user and media type, when a tracked request is declined. Each rejection produces at most one alternative.

Both are on the [Approvals](Configuration#approvals) page.

## Next-season follow-up

Optional and off by default. Every 6 hours SuggestArr reads the episode history of **all accounts** on your Plex, Jellyfin or Emby server and requests season N+1 of a show when someone gets within **Episodes before the end** (default 2; `0` waits for the finale) of the end of season N. Shows not watched for **Ignore shows not watched for** days (default 180) are ignored. **Only shows SuggestArr requested** limits it to your own requests, and **Skip series with this Sonarr tag** lets you exclude shows by tagging them in Sonarr. It only uses media-server history and does not cover movies.

## Cleanup

Removes old SuggestArr requests, and their files, that nobody favorited. It runs in dry-run mode first and is described in [Configuration → Cleanup](Configuration#cleanup). Titles watched by the person who requested them within the grace period are also kept.

## Notifications, ratings and recaps

- **Webhooks**: Discord, Telegram, ntfy and signed JSON events ([Configuration → Webhooks](Configuration#webhooks)). Each user can also set a personal notification channel in Profile.
- **Rating prompts**: a Telegram or Discord message a while after you finish a title, with buttons 1 to 10; one tap saves the rating. Setup is in [Rating prompts](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/RATING_PROMPTS.md).
- **Recaps and milestones**: badges, a hit rate of watched suggestions, and a shareable year recap shown on Home from December 15 to January 31. See [Recaps](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/RECAP.md).
- **Imported history**: CSV or manual titles with ratings, see [Watch history import](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/WATCH_HISTORY_IMPORT.md).

## Public API

A stable REST API lives under `/api/v1` with Swagger UI at `/docs`. Create a named API key in **Profile → API keys** and send it as `X-API-Key`. It covers service status, jobs and previews, job runs, suggestions and requests, and exposes Prometheus metrics for admins. Endpoints under `/api/*` (without `v1`) are internal and may change. See the [API guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/API.md).
