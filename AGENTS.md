# AGENTS.md — Mustache Bash development environment

Guidance for AI coding agents (and humans) working in this repo. This file is
provider-agnostic; tool-specific files such as `CLAUDE.md` point here.

## Instruction scope

This file covers the development environment and cross-repository workflow.
Before modifying a submodule, read its `AGENTS.md` and any instructions in
directories that apply to the files you're changing, where present. Follow
the app's guidance for architecture, coding conventions, dependency management
and validation.

## What this repo is

`development` is the local development root for the Mustache Bash ticketing
platform. It holds no application code of its own. It pulls the apps in as git
submodules and runs them together with Docker Compose behind an HTTPS nginx
proxy, plus the local Postgres schema and a few dev-only tools.

Anything in this repo is for local development only. Production deploys come
from each app's own repo.

```
development/
├── api/                # submodule: mustachebash/api (Koa/Node REST API, port 4000)
├── admin/              # submodule: mustachebash/admin (React admin SPA, port 8080)
├── mustachebash.com/   # submodule: mustachebash/mustachebash.com (Astro site, port 4321)
├── schema/             # Postgres DDL used to seed the local database
├── scripts/            # dev bootstrap (local HTTPS certs)
├── workers/            # standalone one-off batch scripts
├── bruno/              # Bruno API collection for the API
├── secrets/            # gitignored: .env and local certs
├── postgres-data/      # gitignored: local Postgres data
├── docker-compose.yml  # the whole local stack
└── nginx-dev.conf      # HTTPS reverse proxy for the three apps
```

## Submodules: the pointer rule

Each submodule is its own repo with its own branches, PRs, reviews and
releases. They advance independently. **The pointers in this repo are allowed
to be out of date, and that is expected.**

When a task is a change to an app (`api/`, `admin/`, `mustachebash.com/`):

- Work, commit, push and open the PR **inside the submodule**, against that
  submodule's own repo. `cd` into it first; its git remote is the app's repo,
  not this one.
- **Do not** stage, commit or push the submodule pointer in `development` as
  part of that feature or PR. No `git add api` (or `admin` /
  `mustachebash.com`) from the root, and no "update pointer" commit on the
  feature branch.
- **Do not** open a follow-up PR on `development` just to bump a pointer.
  The maintainer updates pointers separately, in a dedicated PR, when they
  choose to.
- Before committing anything in the root, run `git status` and make sure no
  submodule shows up as modified in what you stage. Leave a moved pointer
  unstaged.

Only update pointers when you are explicitly asked to. When you are, do it as
its own PR with nothing else in it.

Changes that belong to `development` itself (compose, nginx, schema, scripts,
workers, Bruno, docs) go in a normal PR on this repo, without pointer changes
mixed in.

### Working with submodules locally

```bash
# First clone (submodule URLs use SSH: git@github.com:mustachebash/*.git)
git clone --recurse-submodules git@github.com:mustachebash/development.git

# Or, in an existing clone
git submodule update --init

# To work on an app, move its submodule to the latest main (every repo here uses main)
cd api && git checkout main && git pull
```

A checked-out submodule that sits on a newer commit than the recorded pointer
will show as modified in `git status` at the root. That is fine; leave it.

## Running the stack

First-time setup generates local HTTPS certs with mkcert into `secrets/`:

```bash
./scripts/bootstrap.sh
```

The API also needs `secrets/.env` with its keys (Mailgun, Mailchimp,
Braintree). It is gitignored. Never commit it or print its values.

Start everything:

```bash
docker compose up
```

This starts `postgres`, `nginx`, `api`, `admin` and `web`. Each app has an
`*-installer` service that installs dependencies and clears old build output
before the app starts; that is intentional.

Local URLs:

| App | URL |
|-----|-----|
| API | `https://api-mustachebash.local.mrstache.io` |
| Website | `https://mustachebash.local.mrstache.io` |
| Admin | `https://admin-mustachebash.local.mrstache.io` |

The same apps also answer on `*.mustachebash.localhost`
(`api.`, `admin.` and bare `mustachebash.localhost`).

## Validation

- Follow each affected submodule's testing and validation instructions.
- For Compose changes, run `docker compose config --quiet`.
- For nginx changes, run `docker compose exec nginx nginx -t` when the stack
  is running.
- For changes spanning multiple apps, verify the affected workflow through
  the local HTTPS endpoints.
- Mailgun and Mailchimp use **production API keys**. Use only
  `joe@mustachebash.com` as the recipient or contact for all tests with
  either service. Never send to a mailing list or modify other contacts.
- Report what you tested, the results and any checks you couldn't run.

## Database

- Postgres 15.5 in Docker on `localhost:5432`, user `postgres` / password
  `postgres`, database `mustachebash`.
- `schema/v1schema.sql` is the DDL the local database is created from. Postgres
  only runs it when `postgres-data/` is empty, so a schema change needs a fresh
  local database to take effect.
- If an app change needs a schema change for local dev, that schema change is
  a separate PR on this repo. It still does not include a pointer bump.
- `schema/migrate-v1postgres.mjs` is the one-time migration script from the
  old RethinkDB data. Treat it as historical.

## Other folders

- `workers/` holds standalone Node scripts for one-off batch jobs (refunds,
  voids, Mailchimp imports and tagging). They are not part of Compose and are
  written against the old RethinkDB setup. Don't run them unless asked; some
  touch live payment and email services.
- `bruno/` is a Bruno collection for the API, with `Local` and `Production`
  environments. Copy `.env.example` for local values; never commit real tokens.

## Conventions

- `.editorconfig` applies: tabs (width 4) by default, 2 spaces for YAML and
  `package.json`, LF endings, final newline.
- Branches use short prefixes, such as `feature/…`, `fix/…`, `update/…`.
- Releases and version tags live in each submodule's repo, not here.
- Never commit anything under `secrets/` or `postgres-data/` beyond the
  `.gitkeep` files.
