# Deploy

Runs on h64 as app `id-card`, behind Traefik.

- Hostname: `dp-id.bzr.lt`
- Deploy: `ssh h64 'cd ~/srv && scripts/up.sh id-card'`

## Secrets (set with `scripts/bao.sh secret set id-card NAME`)

- `POSTGRES_PASSWORD` — password for the `idci` Postgres role/database (the app's `DATABASE_URL` is
  built from this inside `compose.yml`: `postgresql://idci:${POSTGRES_PASSWORD}@db:5432/idci`).
- Optional (not set on web6 today, so the features below are off; the app runs without them):
- `GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_PRIVATE_KEY` — service-account credentials used by
  `src/lib/server/db/sheets.ts` to export submissions to Google Sheets.
- `CRON_SECRET_KEY` — shared secret checked by `src/routes/api/submitter/+server.ts` for the cron
  trigger endpoint. Unset means the endpoint answers 403.

## Database

`compose.yml` runs a `db` service (`postgres:16-alpine`, named volume `db-data`, not exposed on any
host port) alongside the app. Database name and user are both `idci`.

This app is being migrated from an existing deployment whose ~8 MB `idci` database will be restored
from a `pg_dump` into the `db` service's volume. **After that restore, no migration step should be
needed** — the schema in the dump already matches `src/lib/server/db/schema.ts`.

If the schema ever needs to be (re)applied from scratch, or the dump doesn't match current migrations,
run drizzle inside the app container against the compose network:

```sh
docker compose run --rm web sh -c "DATABASE_URL=postgresql://idci:\$POSTGRES_PASSWORD@db:5432/idci pnpm drizzle-kit push"
```

(`drizzle-kit` is a devDependency, so this requires either installing it in the runtime image
temporarily or running it from a checkout with `pnpm install` + `DATABASE_URL` pointed at the `db`
service — this repo's `drizzle-kit migrate`/`db:push` scripts are the same commands used in local dev.)

## Notes

- `deploy.sh` is the old manual pre-deploy checklist (npm audit, lint, build, `db:push`, a local
  preview smoke test, optional tarball packaging). It doesn't use PM2 or ssh anything, so it was left
  in place, but it's superseded by `scripts/up.sh id-card` for actual deploys on h64.
- The app reads `DATABASE_URL`, `GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_PRIVATE_KEY` and
  `CRON_SECRET_KEY` via `$env/dynamic/private`, so they're read at request time, not baked into the
  build. The Dockerfile's build stage does set a **dummy, non-secret** `DATABASE_URL` only because
  SvelteKit's build-time route analysis imports `src/lib/server/db/index.ts`, which throws if
  `DATABASE_URL` is unset — that value is never used to actually connect to anything.
