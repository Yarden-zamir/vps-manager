# KitSHn Architecture Plan

KitSHn is a small VPS deployment system for GitHub repos. It keeps each repo autonomous while still letting shared repos, such as dotfiles, restart or update the apps that consume them.

Core flow:

```text
repo changed -> CI SSHes to VPS -> kitshn deploy <recipe> -> affected deployments update
```

## Core Primitives

- **Recipe**: a GitHub repo and contract describing what can be deployed.
- **Environment**: a named target for a recipe, such as `production` or `preview/<name>`.
- **Deployment**: the concrete server-side instance of one recipe in one environment.
- **Service**: a Docker Compose service inside a recipe. A recipe may have zero, one, or many services.

Deployment identity:

```text
<environment>/<owner>/<repo>
```

Examples:

```text
production/Yarden-zamir/opencode
preview/test-ui/Yarden-zamir/my-app
```

## Goals

- A recipe repo owns its deployment definition and CI workflow.
- Docker Compose is the runtime source of truth.
- Local app images are built on the VPS from checked-out repos.
- External images are pulled normally.
- Shared file changes trigger affected deployments through bind mount scanning.
- Runtime dependencies are explicit through `kitshn.depends_on` labels.
- Public HTTP routing is Caddy-only. KitSHn does not manage DNS providers.
- Logs, secrets, persistent data, health checks, and routes follow one small contract.
- New recipes can be created from templates by a person, agent, or script.
- Bootstrap is simple enough to recreate a VPS from scratch.

## Recipe Contract

Every recipe should have a GitHub repo and should follow these conventions:

- Source checkout: `/srv/repos/<owner>/<repo>`.
- Data root: `/srv/data/<environment>/<owner>/<repo>`.
- Logs root: `/srv/logs/<environment>/<owner>/<repo>`.
- Secrets file: `/srv/secrets/<environment>/<owner>/<repo>.env` when secrets are needed.
- Runtime env includes `KITSHN_RECIPE=<owner/repo>`.
- Runtime env includes `KITSHN_ENVIRONMENT=<environment>`.
- Runtime env includes `KITSHN_DEPLOYMENT=<environment>/<owner>/<repo>`.
- Runtime env includes `KITSHN_DATA_DIR=/srv/data/<environment>/<owner>/<repo>`.
- Runtime env includes `KITSHN_LOG_DIR=/srv/logs/<environment>/<owner>/<repo>`.
- The app logs to stdout and writes file logs under `KITSHN_LOG_DIR` when it writes files.
- Persistent data is written under `KITSHN_DATA_DIR` unless an explicit bind mount says otherwise.
- Long-running HTTP apps expose `GET /health` when possible.
- Long-running non-HTTP services define a Docker healthcheck or documented health command.

Recommended repo files:

```text
compose.yml
Caddyfile
.kitshn/template.env
.kitshn/README.md
```

Only `compose.yml` is required for containerized recipes. `Caddyfile` is required only for public HTTP routes. `.kitshn/template.env` documents required env keys without storing secret values.

## Environment Rules

- `production` is deployed from `main` by default.
- `preview/<name>` is deployed from configured preview branches, such as `deploy/<name>`.
- Environment IDs must be sanitized before use in paths, Compose project names, or generated Caddyfile names.
- Production and preview environments have separate data, logs, secrets, Compose project names, and generated Caddyfiles.
- Preview deployments must not reuse production secrets unless explicitly configured.
- Deleting a preview branch should stop and remove that preview deployment without touching production.

## VPS Layout

```text
/srv/kitshn/
  state/
    recipes.json
    deployments.json
  caddy/
    apps/

/srv/repos/<owner>/<repo>
/srv/data/<environment>/<owner>/<repo>
/srv/logs/<environment>/<owner>/<repo>
/srv/secrets/<environment>/<owner>/<repo>.env
```

KitSHn creates this convenience symlink:

```text
/srv/repos/<owner>/<repo>/logs/<environment> -> /srv/logs/<environment>/<owner>/<repo>
```

## Compose Contract

KitSHn renders Compose before inspecting it:

```bash
docker compose config --format json
```

KitSHn reads services, bind mounts, labels, build contexts, images, and pull policies.

Local-build service:

```yaml
services:
  app:
    image: my-app:local
    build:
      context: .
    pull_policy: build
```

External-image service:

```yaml
services:
  database:
    image: postgres:16
    pull_policy: always
```

Standard runtime env shape:

```yaml
services:
  app:
    env_file:
      - /srv/secrets/production/Yarden-zamir/app.env
    environment:
      KITSHN_RECIPE: Yarden-zamir/app
      KITSHN_ENVIRONMENT: production
      KITSHN_DEPLOYMENT: production/Yarden-zamir/app
      KITSHN_DATA_DIR: /srv/data/production/Yarden-zamir/app
      KITSHN_LOG_DIR: /srv/logs/production/Yarden-zamir/app
    volumes:
      - /srv/data/production/Yarden-zamir/app:/srv/data/production/Yarden-zamir/app
      - /srv/logs/production/Yarden-zamir/app:/srv/logs/production/Yarden-zamir/app
```

Healthcheck example:

```yaml
services:
  app:
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:8080/health"]
      interval: 10s
      timeout: 3s
      retries: 6
```

## Dependency Detection

KitSHn has two dependency sources:

- Bind mounts for file dependencies.
- `kitshn.depends_on` labels for explicit runtime dependencies.

Runtime dependency label:

```yaml
services:
  bot:
    labels:
      kitshn.depends_on: "Yarden-zamir/opencode,Yarden-zamir/dotfiles"
```

Rules:

- `kitshn.depends_on` is comma-separated `owner/repo` IDs.
- Whitespace around values is trimmed.
- Matching is exact and case-sensitive.
- V1 does not support service-level dependency targets.
- Shared Docker networks do not imply dependencies.
- Do not add labels for files already represented by bind mounts.
- Prefer narrow bind mounts. Avoid broad mounts like `/srv:/srv`.

Cascade behavior:

```text
dotfiles changed
-> opencode mounts /srv/repos/Yarden-zamir/dotfiles/opencode
-> opencode is recreated
-> recipes depending on Yarden-zamir/opencode are recreated
```

## Caddy Ingress

Caddy is a normal recipe repo and the only ingress layer KitSHn manages. DNS is handled outside KitSHn with normal A/AAAA records pointing to the VPS.

Base Caddyfile in the Caddy recipe:

```caddyfile
{
	email dev@yarden-zamir.com
}

import /etc/caddy/apps/*.caddy
```

Recipe repos declare public routes with a root `Caddyfile` by default:

```caddyfile
app.yarden-zamir.com {
	reverse_proxy app:8080
}
```

If needed, a Compose label can point to another repo-relative Caddyfile:

```yaml
services:
  app:
    labels:
      kitshn.caddyfile: ".kitshn/caddy/Caddyfile"
```

Rules:

- Root `Caddyfile` is used automatically when present.
- `kitshn.caddyfile` wins when both root `Caddyfile` and pointer label exist.
- Inline Caddy config labels are not supported.
- App Caddyfiles can use normal Caddyfile features: site blocks, routes, matchers, snippets, `reverse_proxy` options, redirects, auth, headers, and static files.
- Apps with public routes must be reachable by Caddy through an edge network such as `kitshn-edge`.
- KitSHn stages generated Caddyfiles under `/srv/kitshn/caddy/apps`.
- KitSHn validates once and reloads Caddy once per deploy transaction if generated Caddyfiles changed.
- If validation fails, KitSHn keeps the previous generated Caddyfiles active and fails the deploy.
- Caddy `/data` and `/config` must be persistent.
- Caddy admin API must not be exposed publicly.

Validation and reload:

```bash
docker exec caddy caddy validate --config /etc/caddy/Caddyfile
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

## Deploy Flow

One deploy operation does this:

1. Acquire the server-side deploy lock.
2. Pull `/srv/repos/<owner>/<repo>` to the requested ref.
3. Compute changed files from the previous deployed SHA.
4. Ensure data, logs, secrets parent dirs, and log symlinks exist for the environment.
5. Pull external images and build local images before stopping existing containers.
6. Run Compose for the recipe if it has `compose.yml` or `docker-compose.yml`.
7. Recreate changed services and services affected by bind mounts or `kitshn.depends_on`.
8. Wait for health checks when they exist.
9. Regenerate imported Caddyfiles from recipe Caddyfiles.
10. Validate and reload Caddy once if generated Caddyfiles changed.
11. Store the new deployment SHA, ref, and environment.

V1 accepts short restart windows for single-container apps. Apps that need stricter zero-downtime can implement that inside their own Compose file later.

## Push To Deploy

Push-to-deploy is explicit. A repo auto-deploys only when it opts in with the GitHub topic:

```text
kitshn-deploy
```

Rules:

- Push to `main` deploys `production`.
- Push to `deploy/<name>` deploys `preview/<name>`.
- Untagged repos do not deploy automatically.
- Preview deployments use isolated Compose project names and generated Caddyfile names.
- Deleting `deploy/<name>` should stop and remove `preview/<name>`.

GitHub Actions shape:

```yaml
name: Deploy

on:
  push:
    branches:
      - main
      - deploy/**

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy on VPS
        run: |
          environment="production"
          if [[ "$GITHUB_REF_NAME" == deploy/* ]]; then
            environment="preview/${GITHUB_REF_NAME#deploy/}"
          fi

          ssh "$KITSHN_DEPLOY_HOST" '
            uvx --from git+https://github.com/Yarden-zamir/kitshn-cli.git@v0.1.0 kitshn deploy '${{ github.repository }}' --ref '${{ github.ref_name }}' --environment '"$environment"'
          '
        env:
          KITSHN_DEPLOY_HOST: ${{ secrets.KITSHN_DEPLOY_HOST }}
```

## Logs And Secrets

Logs:

- Docker stdout/stderr is read with `docker compose logs`.
- File logs live under `/srv/logs/<environment>/<owner>/<repo>`.
- `kitshn logs <owner/repo> [service] --environment <name>` reads both where useful.
- A small read-only logs UI can be its own recipe in V1.
- The logs UI must be protected by Caddy auth or network access rules.

Secrets:

- Secrets are deployed to the VPS, not committed to recipe repos.
- Each recipe environment can have `/srv/secrets/<environment>/<owner>/<repo>.env`.
- Compose references secrets through `env_file`.
- GitHub Actions can write env files over SSH from encrypted GitHub secrets.
- `kitshn secret put <owner/repo> <env-file> --environment <name>` can be a convenience command.
- KitSHn sets restrictive permissions on `/srv/secrets` and secret files.

## Bootstrap And Templates

Bootstrap commands:

```bash
kitshn bootstrap
kitshn bootstrap-remote <ssh-target>
```

Bootstrap responsibilities:

- Install or verify Docker, Docker Compose plugin, Git, and uv.
- Create the deployment user if needed.
- Create `/srv/repos`, `/srv/data`, `/srv/logs`, `/srv/secrets`, `/srv/kitshn/state`, and `/srv/kitshn/caddy/apps`.
- Create shared Docker networks such as `kitshn-edge`.
- Install SSH deploy keys or validate GitHub access.
- Clone registered recipe repos.
- Write initial KitSHn state.
- Set restrictive permissions for `/srv/secrets`.
- Optionally deploy registered production recipes.

New recipe command:

```bash
kitshn init Yarden-zamir/new-app --template node-service
```

Suggested templates:

- `node-service`: Dockerized Node app with logs, data dir, health endpoint, Caddyfile, and GitHub Actions workflow.
- `static-site`: static site served by Caddy.
- `worker`: long-running worker with stdout/file logs and Docker healthcheck.
- `settings-repo`: repo with no containers that triggers dependents through bind mounts.
- `caddy-edge`: Caddy edge recipe with base Caddyfile and persistent `/data` and `/config` mounts.

## CLI Surface

Minimum useful commands:

```bash
kitshn bootstrap
kitshn bootstrap-remote <ssh-target>
kitshn init <owner/repo> --template <template>
kitshn deploy <owner/repo> [--ref <ref>] [--environment <name>]
kitshn start <owner/repo> [--environment <name>]
kitshn stop <owner/repo> [--environment <name>]
kitshn restart <owner/repo> [--environment <name>]
kitshn logs <owner/repo> [service] [--environment <name>] [--follow] [--files]
kitshn secret put <owner/repo> <env-file> [--environment <name>]
kitshn scan
kitshn affected <owner/repo> [--from <sha>] [--to <sha>]
kitshn status [owner/repo] [--environment <name>]
```

## State

State can start as JSON files. Do not add a database until there is a real need.

```json
{
  "recipes": {
    "Yarden-zamir/opencode": {
      "path": "/srv/repos/Yarden-zamir/opencode",
      "remote": "git@github.com:Yarden-zamir/opencode.git"
    }
  },
  "deployments": {
    "production/Yarden-zamir/opencode": {
      "recipe": "Yarden-zamir/opencode",
      "environment": "production",
      "ref": "main",
      "deployedSha": "def456"
    }
  }
}
```

## Non-Goals For V1

- Kubernetes.
- A central deployment control UI.
- A database.
- DNS provider automation.
- Full blue-green orchestration for every app.
- Automatic runtime dependency inference from Docker networks.
- Service-level dependency targets in `kitshn.depends_on`.
- Cross-host orchestration.
