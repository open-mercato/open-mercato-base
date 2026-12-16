# Open Mercato Base

The smallest Open Mercato app that is ready to build on: users and roles, organizations, custom fields, dashboards, search, an audit log and notifications, and nothing else. Open Mercato Builder starts an empty project from this repository. Use it when you want to build your own app or module instead of adapting a ready one.

It was created with `create-mercato-app@0.10.1 --preset empty`, with the generator's setup for coding agents. It differs from the stock preset only in this README, the licence and the package metadata.

Looking for a ready CRM instead? See [open-mercato-crm](https://github.com/open-mercato/open-mercato-crm), which is this app plus the customer side.

## Open Mercato version

Open Mercato 0.10.1. Every `@open-mercato/*` package in `package.json` is pinned to `0.10.1`. Node 24 or newer and Yarn 4 are required.

## What is inside

Modules enabled in `src/modules.ts`:

| Area | Modules |
| --- | --- |
| Accounts | `auth`, `directory`, `api_keys` |
| Data | `entities`, `query_index`, `attachments`, `configs` |
| Tools | `dashboards`, `search`, `notifications`, `audit_logs`, `events`, `api_docs` |

The app also ships the source of four example modules in `src/modules/` (`example`, `example_customers_sync`, `ratelimit_probe`, `agent_examples`). None of them is enabled. They are there to read: each shows how a module of your own is laid out.

Five modules of `@open-mercato/enterprise` (`record_locks`, `system_status_overlays`, `sso`, `security`, `agent_orchestrator`) turn on only with the `OM_ENABLE_ENTERPRISE_MODULES` flags in `.env`. They need an Enterprise licence.

## Demo data

`yarn initialize` creates one organization and three demo accounts: `superadmin@acme.com`, `admin@acme.com` and `employee@acme.com`. There are no business records: the app starts empty.

## Start a project from it

In Open Mercato Builder, choose the empty project.

On GitHub, choose **Use this template** to get a repository of your own, or clone this one:

```bash
git clone https://github.com/open-mercato/open-mercato-base.git my-app
```

## Run it

The app needs PostgreSQL. `docker-compose.yml` starts PostgreSQL and the other local services.

```bash
yarn setup
```

`yarn setup` copies `.env.example` to `.env` if needed, starts the services, installs dependencies, migrates, initializes and starts the dev server.

Step by step, with your own PostgreSQL:

```bash
cp .env.example .env
# In .env: point DATABASE_URL at your database, and set
# TENANT_DATA_ENCRYPTION_FALLBACK_KEY to the output of `openssl rand -hex 32`.
yarn install
yarn generate
yarn db:migrate
yarn initialize
yarn dev
```

Set the encryption key before `yarn initialize`. Tenant data is encrypted by default, and the app refuses to start on a database that was initialized without a key. `yarn setup` creates the key for you.

The app listens on http://localhost:3000. Its start page lists the demo accounts and how to sign in.

## Working with a coding agent

The repository is prepared for coding agents:

- `AGENTS.md` holds the rules of the app and tells the agent which guide to read for a task.
- `.ai/guides/` describes the framework at exactly this Open Mercato version, module by module.
- `.ai/skills/` holds the step-by-step skills, for example for a new module, a data model or a backend screen.

After you clone the repository, install the skills for your agent:

```bash
yarn install-skills
```

## Licence

MIT. See [LICENSE](LICENSE).
