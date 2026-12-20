# Upgrading

## Before you upgrade

1. **Back up.** Either export your configuration (see [Backup and restore](#backup-and-restore)) or copy the whole `config_files` folder. With PostgreSQL or MySQL/MariaDB, also dump the database with its own tool.
2. Read the release notes on the [releases page](https://github.com/giuseppe99barchetta/SuggestArr/releases) for the version you are moving to.
3. Note which version you run now. The version is shown at the bottom of the sidebar.

## Upgrade with Docker Compose

```bash
docker compose pull
docker compose up -d
docker logs -f suggestarr
```

Watch the log on the first start: database migrations run automatically at startup (the v3.8 one logs `Migrating pending_requests to one suggestion per title and media user...`). Keep the same `config_files` volume; the configuration and database are upgraded in place.

TrueNAS: update the app from the **Installed** apps page.

From source:

```bash
git pull
python -m pip install -r api_service/requirements.txt
cd client && npm ci && npm run build && cd ..
cp -R client/dist/* static/
python -m api_service.app
```

## Upgrading to v3.8: database migration

> **Read this before moving from v3.7 or earlier to v3.8.** There is a one-way database migration.

v3.8 changes the `pending_requests` table (the queue of suggestions) so that suggestions are tracked **per title and per media user** instead of per title. It adds a `user_key` column and replaces the unique key on `(tmdb_id, media_type)` with one on `(tmdb_id, media_type, user_key)`.

What to know:

- **It runs automatically at startup** and is safe to resume: if it is interrupted, the next start continues where it stopped. Existing ids and indexes are kept.
- **You cannot go back afterwards.** After the migration an older version can no longer queue suggestions on PostgreSQL, and downgrading is not supported on any database. Take a backup first; to return to an older version you must restore that backup.
- **Old duplicates are merged, not lost.** If an old table held several rows for one title, SuggestArr keeps one row per title and media user (preferring delivered, then awaiting approval, then failed, then rejected, then the oldest) and copies the others into a table named `pending_requests_duplicates_backup` before deleting them. A failed migration is logged and no longer stops the app from starting.
- **The per-user behaviour only applies with request visibility `own` or `own all`.** With **Everyone sees everything** nothing changes. See [Who sees what](Configuration#who-sees-what).
- v3.8 also adds a table for Floppy account links and a per-job setting for the cap of suggestions awaiting approval (`0` means unlimited). Nothing to do for those.

If you run PostgreSQL or MySQL/MariaDB, make the database backup before you pull the new image.

## Backup and restore

SuggestArr has two backup methods.

**1. Configuration export (JSON).** Best for moving to a new instance.

- In **System → Configuration management**, press **Export** under **Export a backup**. Tick **Include secrets** for a full backup.
- To restore, press **Import** under **Restore a backup** (or **Import Configuration** on the setup wizard of a fresh install) and choose the file.

![System page, Configuration management](images/system.png)

An export contains integrations (URLs, keys), settings, and media user identities with Trakt and Simkl link metadata.

- **Without secrets** (default) keys, tokens and passwords are replaced by `***`. It is safe for troubleshooting, but a restore needs credentials re-entered and Trakt and Simkl accounts linked again.
- **With secrets** the file contains live credentials and tokens. Treat it like a password file and never attach it to an issue or chat.
- Importing merges into the running instance. `***` values never overwrite existing secrets.

**2. Filesystem backup of `config_files`.** Best for full disaster recovery, especially with SQLite. For the cleanest copy, stop the container first:

```bash
docker compose down
cp -R config_files config_files.backup
docker compose up -d
```

To restore, replace `config_files` with the backup and start SuggestArr again. Keep `secret.key` with it, or everyone is signed out.

## Moving to a new host

1. Export a full backup (with secrets), or copy `config_files`.
2. Start SuggestArr on the new host with the same volume layout.
3. Create the admin account if asked, then **Import** the JSON file (skip this when you copied `config_files`).
4. Check [Connections](Configuration#connections): URLs that changed with the host need updating.

## Something went wrong

Check `docker logs suggestarr` and the **Logs** page first. See [Troubleshooting & FAQ](FAQ), or ask on [Discord](https://discord.gg/JXwFd3PnXY) with your version and the relevant log lines (remove tokens and private URLs first).
