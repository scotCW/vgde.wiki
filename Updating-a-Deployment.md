# Updating a deployment

How to pull in new changes for an instance you already have running,
using one of the [deploy guides](Home)' `docker-compose.yml` — where
`app.build` points straight at `https://github.com/scotCW/vgde.git`
instead of a local clone.

## The short version

```bash
docker compose build --no-cache app
docker compose up -d
```

That's it for most updates. Migrations and the question-bank seed run
automatically on container startup — nothing to run by hand.

## Why `--no-cache`

`build:` pointing at a bare git URL always does a fresh clone of the
current default-branch `HEAD` when you rebuild — it's not reusing an old
checkout. But Docker's *layer* cache can still short-circuit that: if
BuildKit thinks nothing upstream of a layer changed, it'll reuse the
cached layer instead of re-running it, which can mean you rebuild
against source that looks newer than what actually lands in the image.
`--no-cache` forces every layer to actually re-run, so what you get is
guaranteed to match the commit you just fetched. A plain `docker compose
up -d --build` (no `--no-cache`) will often *also* pick up the change
correctly, but `--no-cache` is the one you can trust without checking.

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
  redeploying the older image.
- **Check what actually changed.** There's no CHANGELOG file — look at
  [recent commits](https://github.com/scotCW/vgde/commits/master) or
  [releases](https://github.com/scotCW/vgde/releases) on GitHub. If
  you're mid-game when you update, finish or abandon it first — the app
  isn't designed to handle a schema change landing under an in-progress
  session.

## Pinning to a specific version instead of always tracking `master`

By default `build: https://github.com/scotCW/vgde.git` always builds
whatever's on the default branch. If you'd rather update on your own
schedule instead of picking up every push, point it at a tag or commit
instead:

```yaml
build: https://github.com/scotCW/vgde.git#v1.2.0
```

(or a commit SHA in place of the tag). Then "updating" becomes
deliberately bumping that ref and rebuilding, rather than always
fetching `HEAD`.

## Expected downtime

`docker compose up -d` only recreates `app` (its build changed); `db`
is untouched and stays up unless its own service definition changed.
The brief gap while `app` restarts and runs migrations is normal —
nothing else to do.
