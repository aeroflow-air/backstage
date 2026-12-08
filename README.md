# AeroFlow Air developer portal

The [Backstage](https://backstage.io) instance for the `aeroflow-air` GitHub
organisation. Its service catalogue is discovered from the `catalog-info.yaml`
in each repository, and its teams and people are imported from the GitHub org.

AeroFlow Air is a fictional company: this organisation is a platform
engineering portfolio piece, and nothing here serves real traffic.

The decision behind it, including what was rejected, is
[ADR-0024: Backstage service catalogue](https://github.com/aeroflow-air/platform-handbook/pull/123)
(draft, in review in `platform-handbook`).

- Backstage release: **1.57.0** (see `backstage.json`), scaffolded with
  `@backstage/create-app` 0.9.4.
- Node **24** (`.nvmrc`; `package.json` engines allow `^24.15.0 || ^26.13.0`).
- Yarn 4, pinned in `.yarn/releases` and run through Corepack.

## Run it locally

```sh
nvm install && nvm use          # Node 24 from .nvmrc
corepack enable
yarn install
cp .env.example .env            # then put a token in GITHUB_TOKEN
set -a && . ./.env && set +a    # Backstage does not read .env itself
yarn start                      # frontend http://localhost:3000, backend :7007
```

Sign in as **guest**. Guest sign-in is enabled for local development only and
must be replaced with a real provider (GitHub, or Entra ID per ADR-0018) before
this is hosted anywhere shared.

By default the backend uses in-memory SQLite (`better-sqlite3`), so the
catalogue is rebuilt from GitHub every start. `app-config.production.yaml`
switches to Postgres using `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`,
`POSTGRES_PASSWORD` and `POSTGRES_DB` (one database, a schema per plugin):

For a local run against Postgres (dev servers on :3000 and :7007 as usual),
layer `app-config.postgres.yaml`, which holds only that database block:

```sh
yarn start --config ../../app-config.yaml --config ../../app-config.postgres.yaml
```

The `../../` is because `yarn start` resolves `--config` paths from each
package directory (`packages/app`, `packages/backend`), not the repo root.

The [aeroflow-local](https://github.com/aeroflow-air/aeroflow-local) Aspire
AppHost can run this repo against a local Postgres container for you.

### The GitHub token

The token is read from `GITHUB_TOKEN` in the environment and never committed.
It only needs read access. With a classic PAT that means `public_repo`,
`read:org`, `read:user` and `user:email`. The last two matter: the org import
queries member email addresses and GitHub rejects the whole query without
them, while repository discovery keeps working. Without a token at all the
backend still starts; both providers log a warning or error and the catalogue
stays empty.

## How entities get in

There are no static locations and no example data. Two providers in the
backend (`packages/backend/src/index.ts`, configured under
`catalog.providers` in `app-config.yaml`) do all of it:

| Provider    | Package                                               | What it does                                                                           | Schedule     |
| ----------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------- | ------------ |
| `github`    | `@backstage/plugin-catalog-backend-module-github`     | Finds `/catalog-info.yaml` on `main` in every repo of `${GITHUB_ORG}` and registers it | every 30 min |
| `githubOrg` | `@backstage/plugin-catalog-backend-module-github-org` | Imports org teams as `Group` and members as `User`                                     | hourly       |

So `owner: group:platform` in a `catalog-info.yaml` resolves to the GitHub
team `platform`. Domains, Systems and shared Resources are declared once in
`platform-handbook/catalog/` (see ADR-0024). To add a repo to the catalogue,
commit a `catalog-info.yaml` at its root; nothing here changes.

## TechDocs

Docs are built on demand by the backend (`builder: local`) and published to
local disk (`publisher: local`). The generator runs in Docker
(`runIn: docker`), so nobody needs a Python/MkDocs install; Docker is already
needed for the Aspire stack. If you have `mkdocs-techdocs-core` installed and
no Docker, put `techdocs.generator.runIn: local` in an untracked
`app-config.local.yaml`.

## Hosting and cost

Zero extra cost. It runs on a laptop or in a Codespace on the free personal
allowance. CI uses GitHub-hosted runners only. Hosting it in Azure (for
example as a Container App through `workload.yaml`) is a future decision for
Tony, with its spend quoted from published pricing at that point; nothing in
this repo assumes it.

## Deliberately not included

- **Kubernetes plugin**: removed from the scaffold; the platform excludes
  Kubernetes (platform-handbook `CLAUDE.md`).
- **Example entities, example template and example org** from `create-app`.
- **AeroFlow software templates**: the scaffolder is installed, but wiring
  `template-dotnet-service` in as a template is a follow-up.
- **Custom plugins, branding or theming**: upstream Backstage only.
- **Real authentication, permission policy** (the scaffold's allow-all policy
  stays) and **search on Postgres** (falls back to the in-memory engine).

## Upgrading

```sh
yarn backstage-cli versions:bump
```

Upgrade one Backstage release at a time, then run `yarn install` and check
that `yarn tsc`, `yarn test` and `yarn build:backend` pass before opening a
pull request.

Dependabot covers GitHub Actions and the npm packages that Backstage does not
pin. In `.github/dependabot.yml` it ignores:

- every version of `@backstage/*`, because those packages must move together;
- major versions of `react`, `react-dom`, `@types/react`, `@types/react-dom`,
  `react-router`, `react-router-dom`, `typescript`, `prettier` and
  `@testing-library/*`, because Backstage pins the versions it supports and a
  major bump to one of them on its own breaks the app. React 19 fails
  `yarn test`, and Prettier 3 reformats files so `yarn prettier:check` fails.
  Major versions of these libraries arrive through `versions:bump` instead;
  their minor and patch updates are still proposed.

The remaining npm minor and patch updates are grouped into one weekly pull
request.
