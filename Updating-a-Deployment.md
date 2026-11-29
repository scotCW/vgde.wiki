# Updating a deployment

How to pull in new changes for an instance you already have running,
using one of the [deploy guides](Home)' `docker-compose.yml` — where
`app.image` points at `ghcr.io/scotcw/vgde:latest`, a prebuilt image
published by GitHub Actions on every push to `master`, rather than
building from source on your own host.

## The short version

```bash
docker compose pull app
docker compose up -d
```

That's it for most updates. Migrations and the question-bank seed run
automatically on container startup — nothing to run by hand.

## How the image gets built

A [GitHub Actions workflow](https://github.com/scotCW/vgde/actions/workflows/docker-publish.yml)
builds the image once, in CI, and pushes it to GHCR — not on your
server. Every push to `master` updates the `latest` tag (plus a tag
matching the commit SHA, always, for traceability), and pushing a `v*`
git tag additionally publishes that exact version number as its own
tag. `docker compose pull` just fetches whatever `latest` currently
points at; there's no build step, no compiler, no `npm install` running
on the machine hosting your game — which also means no risk of a build
filling up disk on a small VPS mid-update, unlike building from source
locally.

## Migrations run themselves

The container's entrypoint runs `prisma migrate deploy` against
whatever schema changes shipped since your last update, then the
idempotent question-bank seed, *before* the app starts serving traffic.
This is a real migration history (committed migration files, not
`prisma db push`), so it only ever applies forward — there's no
automatic rollback if a migration turns out to be wrong for your data.

## Before updating, especially across a schema change

- **Back up the Postgres volume.** A quick `pg_dump` is enough for most
  setups:
  ```bash
  docker compose exec db pg_dump -U voting_game voting_game > backup-$(date +%F).sql
  ```
  Restoring it (`docker compose exec -T db psql -U voting_game voting_game < backup-2026-01-01.sql`)
  is your rollback path if a migration does something you don't want —
  there's no "undo migration" command, only restore-from-backup plus
  rolling the image tag back to the previous version.
- **Check what actually changed.** There's no CHANGELOG file — look at
  [recent commits](https://github.com/scotCW/vgde/commits/master) or
  [releases](https://github.com/scotCW/vgde/releases) on GitHub. If
  you're mid-game when you update, finish or abandon it first — the app
  isn't designed to handle a schema change landing under an in-progress
  session.

## Pinning to a specific version instead of always tracking `latest`

By default `image: ghcr.io/scotcw/vgde:latest` always resolves to
whatever's newest on `master`. If you'd rather update on your own
schedule instead of picking up every push, point it at an immutable tag
instead:

```yaml
image: ghcr.io/scotcw/vgde:v1.2.0
```

(a released version tag) or `ghcr.io/scotcw/vgde:sha-<short-sha>` to
pin an exact commit that never had its own version tag. Every image
published carries a SHA tag regardless — see the
[package's tagged versions](https://github.com/scotCW/vgde/pkgs/container/vgde)
for what's available. "Updating" then becomes deliberately bumping that
tag and running `docker compose pull app && docker compose up -d`,
rather than always tracking `latest`.

## Upgrading Postgres to a new major version (e.g. 16 → 18)

The deploy guides use `postgres:18-alpine`. If your instance was set up
on an older one (`postgres:16-alpine`), don't just change the tag. Each
major version stores data in its own format, and the 18 image also
expects its volume at `/var/lib/postgresql` instead of
`/var/lib/postgresql/data`. Pointing 18 at your old volume, at either
path, makes it refuse to start. Your data is safe, but you need to
dump and restore it:

1. Finish or abandon any game in progress, then stop the app and dump
   the database:
   ```bash
   docker compose stop app
   docker compose exec db pg_dump -U voting_game voting_game > vgde-backup.sql
   ```
   Check `vgde-backup.sql` isn't empty before going further.
2. `docker compose down` (no `-v`, so the old volume is kept for
   rollback).
3. In `docker-compose.yml`, change the `db` service to
   `image: postgres:18-alpine` and its volume line to
   `- db-data-18:/var/lib/postgresql`, and add `db-data-18:` under
   the top-level `volumes:` (leave `db-data:` there for now).
4. Start only the database and wait for its first-time setup to finish.
   On a new volume, Postgres reports healthy while setup is still
   running, then restarts, so a restore started straight away can fail
   to connect. Wait for `PostgreSQL init process complete` in the log:
   ```bash
   docker compose up -d db
   docker compose logs -f db   # Ctrl+C once you see "PostgreSQL init process complete" and then "ready to accept connections"
   ```
   Then restore into it **before** the app starts, so the app doesn't
   create empty tables first:
   ```bash
   docker compose exec -T db psql -U voting_game -d voting_game -v ON_ERROR_STOP=1 < vgde-backup.sql
   ```
   If the restore fails to connect anyway, nothing was written, so it's
   safe to run it again.
5. `docker compose up -d`, then sign in and check **My games** still
   lists your games.
6. Once you're happy, remove the old volume (`docker volume ls` shows
   its full name, e.g. `vgde_db-data`) and the `db-data:` line, and
   delete `vgde-backup.sql`.

To roll back, switch the `db` service back to the old image, volume
name and mount path. The old volume is untouched until step 6.

## Expected downtime

`docker compose up -d` only recreates `app` (its image changed); `db`
is untouched and stays up unless its own service definition changed.
The brief gap while `app` restarts and runs migrations is normal —
nothing else to do.
