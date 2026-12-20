# Troubleshooting & FAQ

## Quick checks

- **Container up?** `docker ps`, then `docker logs suggestarr`.
- **Port mapped?** `ports: ["5000:5000"]`, and the same number as `SUGGESTARR_PORT`.
- **Logs page.** Open **Logs** in the sidebar and filter by **Warning** or **Error**.
- **More detail.** Set **System → Debug & appearance → Log level** to `Debug`, reproduce the problem, then return it to `Info`. The `LOG_LEVEL` container variable is **not** applied to the application logger; the saved setting wins.
- `app.log` is in `config_files`.

## Connections and login

**SuggestArr cannot reach my media server or Seer.**
Inside the container `localhost` means the container itself. Use the Compose service name when both share a network (`http://jellyfin:8096`, `http://jellyseerr:5055`) or the host's LAN IP (`http://192.168.1.10:8096`). Use **Test connection** on the card in **Connections**. Enter the final URL: integrations do not follow redirects, so http versus https matters.

**I changed a service URL and now saving fails or asks for the token.**
Changing an existing URL requires entering its token again; a hidden (`***`) token cannot be carried over to a new address.

**I am signed out after every restart.**
`config_files/secret.key` is not persisted. If the key changes, every session becomes invalid. Mount the folder correctly.

**My configuration resets after an update.**
The volume is wrong. The host folder must be mounted at `/app/config/config_files`.

**The login page says it cannot check accounts (503).**
SuggestArr could not reach its database to see whether accounts exist, so it refuses to start setup. Restore database access, then retry.

**Sign-in through my reverse proxy fails with `trusted_header`.**
List the proxy's own address in the trusted range (for example `10.0.20.11/32`). While the range is left at the wide default, the header is only believed from localhost. Password sign-in keeps working meanwhile.

## Requests and jobs

**A job ran but requested nothing.**
Use **Preview** on the job. Common reasons: titles are already in the library or requested, filters are strict (rating, votes, language, streaming services), the job paused itself (see below), or its limit counts new requests only. Run history shows skipped runs and the reason.

**A job says it was paused.**
Pause options skip a run while Seer has requests pending, while SuggestArr approvals wait, or while earlier suggestions are unwatched. Review the pending items, or use **Run now → Run anyway** for one run. See [Pausing jobs](Features#pausing-jobs).

**Suggestions are not reaching Seer.**
Check whether **Require approval before delivery** is on (they wait in **Requests → Needs approval**), then check the Seer URL and API token in Connections. If Seer is unreachable the requests stay queued and are retried every 5 minutes.

**Do I need Seer?**
No. Choose **Radarr & Sonarr** under **Where requests go** (Radarr v5+, Sonarr v4+). Only auto-decline of pending requests still needs Seer.

**Jellyfin: collection movies are not recognised as owned.**
Matching needs TMDb provider IDs on the movies in Jellyfin.

**A user sees no suggestions or requests.**
Make sure they linked their media account in **Profile** (or an admin assigned one in **Users**), and check **Who sees what** on the Approvals page.

## Accounts, Trakt and Simkl

**Link Trakt says to link the media server first.**
Trakt and Simkl links attach to a media-server profile. Link Plex, Jellyfin or Emby in **Profile** first.

**Recent Trakt or Simkl Preview is empty.**
Check that the account has watch history, the media account is linked, and the Client ID is saved in **Connections**. After linking Simkl, the first sync runs in the background and may take a moment. Check **Logs** for provider errors.

**Simkl shows "Re-link required".**
Both tokens were rejected, for example because the app was removed at Simkl. The user links again from Profile.

**Profile pictures.**
SuggestArr uses the avatar of the assigned Seer account, then the verified linked media account. Otherwise it picks a local avatar that stays the same for the account.

## AI

**My AI provider fails.**
Check that the Base URL ends with `/v1` for local OpenAI-compatible providers, the model exists (pulled, for Ollama), the container can reach the provider, and the API key is valid when one is required. Use **Test connection** on the AI provider page. Slow local models may need a longer job timeout in **Advanced AI settings**.

**AI Search is inactive.**
It needs an AI provider. Configure one under **AI provider**.

## Misc

**Which media servers are supported?** Plex, Jellyfin and Emby.

**How do I run behind a reverse proxy or under a subpath?** See [Installation → Reverse proxy](Installation#reverse-proxy).

**Can I use the API?** Yes: `/api/v1` with Swagger UI at `/docs`, using an API key from Profile. See the [API guide](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/docs/API.md).

**Optional web context for AI.** Set a **SearXNG Base URL** in the advanced AI settings (for example `http://searxng:8080`) to give AI Search and recommendations up to three web results as untrusted context. Slow or failed requests are ignored after five seconds.

**Where do I ask for help?** [Discord](https://discord.gg/JXwFd3PnXY) or a [GitHub issue](https://github.com/giuseppe99barchetta/SuggestArr/issues). Include your version and relevant log lines, with tokens and private URLs removed.
