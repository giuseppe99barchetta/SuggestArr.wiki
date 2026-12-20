# SuggestArr

SuggestArr turns what you watch into what you get next. It reads watch history from **Jellyfin**, **Plex** or **Emby**, finds similar titles through **TMDb** (or an OpenAI-compatible AI model), and requests them through **Seer** or straight to **Radarr** and **Sonarr**. It runs in Docker, has a web UI, and stores its data in SQLite, PostgreSQL or MySQL/MariaDB.

![SuggestArr home: request stats and suggestions waiting for approval](images/home.png)

## How it works

```
 Jellyfin / Plex / Emby          Trakt / Simkl / Floppy (optional)
        │  what each person watched       │
        └──────────────┬──────────────────┘
                       ▼
                  SuggestArr  ◄── TMDb (similar titles, posters, ratings)
        jobs on a schedule      ◄── AI model (optional, picks and explains)
                       │
          filters: rating, genre, language, country, streaming…
                       │
            ┌──────────┴───────────┐
            ▼                      ▼
   approval queue (optional)   sent right away
            └──────────┬───────────┘
                       ▼
           Seer   or   Radarr + Sonarr
                       ▼
        download → shows up in your media server
```

1. **Watch.** People use the media server as usual.
2. **Find.** A *job* runs on a schedule (or when you press **Run now**). It takes recent watches as seeds and looks for similar titles, then drops what is already in your library, already requested, or filtered out.
3. **Review (optional).** With approval turned on, suggestions wait in SuggestArr until the owner or an admin approves, rejects or blacklists them.
4. **Request.** Approved suggestions go to Seer, or directly to Radarr and Sonarr.

## Where to go next

| I want to… | Read |
| --- | --- |
| Install and get a first suggestion | [Getting Started](Getting-Started) |
| Run it on TrueNAS, Unraid, behind a proxy, or with PostgreSQL | [Installation](Installation) |
| Understand every settings page | [Configuration](Configuration) |
| See what SuggestArr can do (approval, AI Search, Trakt, cleanup…) | [Features](Features) |
| Fix a connection or login problem | [Troubleshooting & FAQ](FAQ) |
| Update safely, back up, restore | [Upgrading](Upgrading) |
| Help with the code or docs | [Contributing](Contributing) |

## Links

- [GitHub repository](https://github.com/giuseppe99barchetta/SuggestArr) and [releases](https://github.com/giuseppe99barchetta/SuggestArr/releases)
- [Docs site](https://giuseppe99barchetta.github.io/SuggestArr/)
- [Discord](https://discord.gg/JXwFd3PnXY) for questions and help

> The screenshots in this wiki use fictional users. Titles, posters and ratings in the Home, Requests, Jobs and AI Search screenshots come from [TMDb](https://www.themoviedb.org/); this product uses the TMDb API but is not endorsed or certified by TMDb.
