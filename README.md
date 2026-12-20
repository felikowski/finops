# finops

FinOps workspace with a NestJS backend and Angular frontend.

## Getting started

```bash
pnpm install
pnpm start
```

## Fully isolated local stack

Docker Compose runs the backend and the nginx-served frontend without using the
host's Node.js installation. The backend reads its Infisical bootstrap
credentials from `backend/.env`, then loads the PostgreSQL connection and other
managed values from Infisical:

```bash
pnpm docker:up
```

Open http://localhost:4200. The backend and its database-aware health check are
available at http://localhost:3000 and http://localhost:3000/health.

Stop the stack with `pnpm docker:down`.

## Database migrations

The backend uses TypeORM migrations, not schema auto-sync — `synchronize: false` in
`backend/src/app.module.ts`. Schema changes are committed as migration files under
`backend/src/migrations/` and applied explicitly.

A fresh database needs its schema built from migrations before (or via) starting the
backend:

```bash
pnpm --filter backend migration:run          # local DB (reads backend/.env directly)
pnpm --filter backend migration:run:remote   # SECRETS_SOURCE=infisical, e.g. a deployed DB
```

`migrationsRun: true` also means a normal backend boot applies any pending migrations
itself, so `migration:run` is mainly useful to apply/verify migrations without starting
the server (e.g. in CI/CD before a rollout).

Other commands, all run from `backend/`:

```bash
pnpm run migration:revert          # undo the last migration (local DB)
pnpm run migration:revert:remote   # undo the last migration (SECRETS_SOURCE=infisical)
pnpm run migration:generate src/migrations/<Name>   # diff entities vs. a local DB, local only
```

`migration:generate` needs a synchronously-configured `DataSource` (`backend/src/data-source.ts`),
which only reads plain env vars — it doesn't support `SECRETS_SOURCE=infisical`. Generate new
migrations against a local Postgres, commit the result, then apply it anywhere with
`migration:run` / `migration:run:remote`.

## Dev fixture data

`pnpm --filter backend seed:dev` (or `seed:dev:remote` for a Infisical-backed DB) inserts a single
`billing_accounts` fixture row, so you can exercise the accounts list / pull UI without
registering a real account by hand first. It's idempotent — running it again is a no-op if the
fixture already exists.

**Dev/local only.** Unlike migrations, this is never run automatically. Real billing accounts are
tenant configuration entered through the app itself (`POST /billing-accounts`), not deploy-time
fixtures — don't run this against prod.

## Authentication (Auth0)

The app requires a logged-in user (issue #20) — the frontend redirects to login before showing
the billing-accounts UI, and the backend rejects unauthenticated requests to `/billing-accounts`
with 401. Both sides talk to the IdP through standard OIDC only (a generic OIDC client library
on the frontend, JWT/JWKS validation on the backend) — no Auth0-specific SDK or package — so
swapping the IdP later is a configuration change, not a rewrite. See
[ADR-0010](docs/adr/0010-auth0-oidc-provider.md) for the provider decision and
[issue #20](https://github.com/felikowski/finops/issues/20) for the full rationale/AC.

**One-time Auth0 dashboard setup** (per environment — dev/staging/prod each get their own tenant
or at least their own Application/API):

1. Create an Auth0 tenant if you don't have one yet.
2. **Application** → create a **Single Page Application**:
   - Allowed Callback URLs: `http://localhost:4200` (add your deployed frontend origin later)
   - Allowed Logout URLs: `http://localhost:4200`
   - Allowed Web Origins: `http://localhost:4200`
3. **APIs** → create an API (this becomes the `audience`), e.g. identifier `https://finops.api`.
   Signing algorithm RS256 (default).

**Environment variables** (`backend/.env` locally, `SECRETS_SOURCE=local`; see `.env.example`):

```
AUTH0_DOMAIN=your-tenant.eu.auth0.com   # no https://, no trailing slash
AUTH0_CLIENT_ID=<the SPA application's Client ID>
AUTH0_AUDIENCE=<the API identifier from step 3>
```

With `SECRETS_SOURCE=infisical`, these come from Infisical instead — `domain`/`client_id`/
`audience` at `/auth0` (see `backend/docs/infisical.md`), same pattern as the Postgres values.

The frontend never reads these directly — it fetches them at runtime from the backend's
`GET /config.json` (the same mechanism `apiBaseUrl` already uses), so there's nothing to bake
into the frontend image at build time.

## Continuous integration

Every pull request and every push to `main` runs the [`Pull request checks`](.github/workflows/ci.yml)
workflow, which builds the backend and frontend, runs the frontend test suite,
validates the Docker Compose configuration, and builds both container images —
all without any Infisical, database, or AWS credentials.

To block merges on a red or pending build, configure these as required status
checks under **Settings → Branches → Branch protection rules** for `main`:

- `Backend build and unit tests`
- `Frontend build and unit tests`
- `Compose config and container image builds`

## Container images

Images are **built once on `main` and promoted, never rebuilt** for a release. Three workflows
cover this:

- [`Publish container images`](.github/workflows/publish-images.yml) — every push to `main`
  builds both images and publishes them to GitHub Container Registry:
  - `ghcr.io/felikowski/finops-backend`
  - `ghcr.io/felikowski/finops-frontend`
- [`Cut a release`](.github/workflows/release.yml) — manual (`workflow_dispatch`, under the
  Actions tab). Give it a plain version like `1.4.0`; it tags `main`'s current tip as `v1.4.0`
  and pushes the tag. Because it's a normal git tag on the mainline, it already covers every
  commit merged before it — there's nothing else to "include".
- [`Promote release images`](.github/workflows/promote-release.yml) — reacts to the `v*` tag
  push above and copies the image already published for that commit's SHA to the release tags,
  via `docker buildx imagetools create` (a manifest copy, not a rebuild). Fails loudly if that
  commit's SHA was never built and published from `main` in the first place.

Pull requests build the same images (see [Continuous integration](#continuous-integration)) but
never push — publishing only happens on trusted `push`/tag events, so a fork's pull request can
never publish a package.

**Tags:**

- `sha-<full commit sha>` — immutable, published for every build from `main`
- `main` — always the latest build from the default branch
- `latest` — alias for the latest default-branch build
- `<semver>` / `<major>.<minor>` — published only by the release/promote flow above, pointing at
  the exact same image bytes as that commit's `sha-` tag

```bash
docker pull ghcr.io/felikowski/finops-backend:latest
docker run --rm -p 3000:3000 --env-file backend/.env ghcr.io/felikowski/finops-backend:latest
```

Both images are multi-arch (`linux/amd64`, `linux/arm64`) and ship an SBOM and build provenance
attestation, generated once at build time and attached to the image digest — release tags point
at that same digest, so they carry the same SBOM/provenance without a second build. Old/
unreferenced package versions are pruned per [#38](https://github.com/felikowski/finops/issues/38).

## Deployment (staging)

Every successful run of [`Publish container images`](.github/workflows/publish-images.yml) on
`main` triggers [`Deploy to staging`](.github/workflows/deploy-staging.yml), which SSHes into the
Hostinger VPS and runs:

1. `scp` [`deploy/staging/docker-compose.yml`](deploy/staging/docker-compose.yml) to
   `/docker/finops/docker-compose.yml` on the server — the compose file itself lives in this repo
   and is synced on every deploy, so it can never drift from what's reviewed here. Only that one
   file is touched, never the directory, so it can't affect anything else provisioned there by
   hand (see point 2).
2. `docker compose pull && docker compose up -d` against that file, which picks up the `main`
   image tag just published.

The staging stack references published images only (`image:`, never `build:` — the VPS never
checks out application source) and is publicly reachable at
`https://finops-staging.srv1115517.hstgr.cloud`, fronted by the shared Traefik instance on the
VPS. The deploy job runs under the GitHub `staging`
[Environment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment),
so the repo's Deployments tab always reflects what's currently live.

Production deployment is a separate, manually-triggered promotion of a released version — see
[Deployment (production)](#deployment-production).

**One-time setup** (not automated by the workflow):

1. Create the `staging` Environment under **Settings → Environments**.
2. Generate a dedicated CI-only keypair (do **not** reuse a personal debug key — smaller blast
   radius if the GitHub secret is ever compromised) and authorize its public half on the VPS:
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/finops_ci_deploy -N ""
   # append the resulting .pub file's contents to
   # root@<vps-host>:~/.ssh/authorized_keys
   ```
3. Set these four secrets on the `staging` Environment (run locally — the private key should
   never be pasted into a chat or ticket):
   ```bash
   gh secret set STAGING_SSH_HOST --env staging --body <vps-host>
   gh secret set STAGING_SSH_USER --env staging --body root
   gh secret set STAGING_SSH_PRIVATE_KEY --env staging < ~/.ssh/finops_ci_deploy
   # Host keys, read on the VPS itself (not via ssh-keyscan, which trusts whatever answers):
   ssh root@<vps-host> 'for f in /etc/ssh/ssh_host_{ed25519,ecdsa,rsa}_key.pub; do echo "<vps-host>,<vps-ipv4>,<vps-ipv6> $(cut -d" " -f1,2 $f)"; done' > /tmp/finops_known_hosts
   gh secret set STAGING_SSH_KNOWN_HOSTS --env staging < /tmp/finops_known_hosts
   ```
4. Add `https://finops-staging.srv1115517.hstgr.cloud` to the Auth0 SPA application's Allowed
   Callback/Logout/Web Origins (alongside the existing `localhost:4200` entries) — without this,
   staging login fails even though the deploy itself succeeds.

On the VPS, the stack expects `/etc/finops/staging/infisical.env` (the Infisical "secret zero"
bootstrap file, `0600` root-owned — see [Authentication (Auth0)](#authentication-auth0) and
`backend/docs/infisical.md`) to already exist outside `/docker/finops/`; it's provisioned by hand
once and never touched by CI/CD.

## Deployment (production)

Unlike staging, prod is never deployed automatically. [`Promote release to
production`](.github/workflows/deploy-prod.yml) is triggered by hand (`workflow_dispatch`, under
the Actions tab) with the plain version of an already-cut release (e.g. `0.1.0` — see [Container
images](#container-images) for how a version gets tagged in the first place). The workflow:

1. Verifies both `ghcr.io/felikowski/finops-backend:<version>` and `finops-frontend:<version>`
   actually exist in GHCR, failing loudly if that version was never released — this is what stops
   an arbitrary commit or typo from reaching prod.
2. `scp`s [`deploy/prod/docker-compose.yml`](deploy/prod/docker-compose.yml) to
   `/docker/finops-prod/docker-compose.yml` on the VPS (only that one file, same drift-proofing
   as staging).
3. SSHes in and runs `docker compose pull && docker compose up -d` with `IMAGE_TAG=<version>`
   exported, so the stack comes up pinned to that exact release — never `main`, never `latest`.

The prod stack is publicly reachable at `https://finops.srv1115517.hstgr.cloud`, fronted by the
same shared Traefik instance as staging, and runs as its own `docker compose` project
(`/docker/finops-prod/`) alongside — not instead of — the staging stack on the same VPS. The
deploy job runs under the GitHub `production`
[Environment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment).

**One-time setup** (not automated by the workflow):

1. Create the `production` Environment under **Settings → Environments**. Add at least one
   required reviewer on it — this is what makes a prod promotion an actual manual gate rather
   than just a differently-named automatic deploy.
2. Generate a **second**, prod-only CI keypair (do not reuse the staging deploy key — smaller
   blast radius per environment) and authorize its public half on the VPS:
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/finops_ci_deploy_prod -N ""
   # append the resulting .pub file's contents to
   # root@<vps-host>:~/.ssh/authorized_keys
   ```
3. Set these four secrets on the `production` Environment:
   ```bash
   gh secret set PROD_SSH_HOST --env production --body <vps-host>
   gh secret set PROD_SSH_USER --env production --body root
   gh secret set PROD_SSH_PRIVATE_KEY --env production < ~/.ssh/finops_ci_deploy_prod
   # Host keys, read on the VPS itself (not via ssh-keyscan, which trusts whatever answers):
   ssh root@<vps-host> 'for f in /etc/ssh/ssh_host_{ed25519,ecdsa,rsa}_key.pub; do echo "<vps-host>,<vps-ipv4>,<vps-ipv6> $(cut -d" " -f1,2 $f)"; done' > /tmp/finops_known_hosts
   gh secret set PROD_SSH_KNOWN_HOSTS --env production < /tmp/finops_known_hosts
   ```
4. Add `https://finops.srv1115517.hstgr.cloud` to the Auth0 SPA application's Allowed
   Callback/Logout/Web Origins.
5. On the VPS, create `/etc/finops/prod/infisical.env` (the Infisical "secret zero" bootstrap
   file, `0600` root-owned, same pattern as staging's — see
   [Authentication (Auth0)](#authentication-auth0) and `backend/docs/infisical.md`) before the
   first promotion; it's provisioned by hand and never touched by CI/CD.
