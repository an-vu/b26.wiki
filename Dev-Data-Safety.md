# Database, migrations, and backups

**The application now uses PostgreSQL.** The old `~/.b26/b26-dev.mv.db` and `B26_DATA_DIR` instructions described the previous H2 workflow. They do not describe the current app or backup scripts.

## Where local data lives

The optional PostgreSQL Compose service uses the named volume `b26-local-postgres` (with a Compose project prefix in Docker). Normal container restarts and `docker compose down` preserve it. `down -v` deletes it.

A hosted database stores data with its provider. Check the active datasource settings before running a backup or restore.

## Migrations

- New empty databases use **`B21__fresh_install.sql`**, then later versioned migrations.
- Existing databases with V1–V21 history keep those migrations/checksums and apply **V22 onward**.
- V22 removes the obsolete required signup-route column.
- Hibernate validates the migrated schema; it does not create the normal application schema.
- The baseline is not a repair for a partially migrated existing database.

Do not edit already-applied migrations or run Flyway repair merely to silence an error. Add a new migration for a new schema change and test both fresh installation and upgrades.

## Backup using host tools

Requires PostgreSQL client tools (`pg_dump`, `pg_restore`) compatible with the server, plus npm for these wrapper commands.

From the repo root:

```bash
npm run db:backup
```

This produces a custom-format `.dump` archive in `backups/`. The scripts read `backend/.env.dev`; explicit PostgreSQL `PG*` connection variables can select a different target.

If `.env.dev` uses the Docker-only hostname `postgres`, override the connection for tools running on your computer:

```bash
PGDATABASE='postgresql://localhost:5432/b26' PGUSER=b26 PGPASSWORD=b26-local-only npm run db:backup
```

## Backup without host PostgreSQL tools

For the supplied local Docker database, run in the repo root:

```bash
mkdir -p backups
docker compose -f docker-compose.yml -f docker-compose.db.yml exec -T postgres \
  pg_dump -U b26 -d b26 --format=custom --no-owner --no-privileges \
  > "backups/b26-$(date +%Y%m%d-%H%M%S).dump"
```

Check the command succeeded; a failed shell redirection can leave an empty or partial file. This command targets only the supplied local database, not a hosted service.

## Restore

Restore replaces objects in the selected target database. Stop the application first, back up the current target, and verify which database the connection selects.

With host client tools:

```bash
npm run db:restore -- backups/<file>.dump --confirm
```

For the supplied Docker database without host tools:

```bash
docker compose -f docker-compose.yml -f docker-compose.db.yml stop backend frontend
docker compose -f docker-compose.yml -f docker-compose.db.yml exec -T postgres \
  pg_restore -U b26 -d b26 --clean --if-exists --no-owner --no-privileges --single-transaction \
  < backups/<file>.dump
```

Replace `<file>` with the actual archive name. Once restore succeeds, start the app again using the [Docker guide](Docker). The host scripts also perform restore in a single transaction.

Old H2 `.tgz` backups are not PostgreSQL archives and cannot be restored by these commands. Treat any H2-to-PostgreSQL data transfer as a separate migration task.
