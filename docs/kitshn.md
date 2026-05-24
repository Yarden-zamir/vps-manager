# KitSHn Architecture Plan

KitSHn is a small VPS deployment system built around three primitives:

```text
repo changed -> CI SSHes to VPS -> kitshn-cli deploys that repo -> affected dependent apps are updated
```

The goal is to keep each recipe repo autonomous while still allowing shared repos, like dotfiles, to trigger safe restarts of applications that consume their files.

## Goals

- Each recipe repo owns its deployment recipe and can produce one or more deployments.
- Recipe repos stay separate from shared/config repos.
- Docker Compose files remain the source of truth for runtime dependencies.
- The VPS builds local application images when relevant, avoiding registry push/pull for private app builds.
- External images are pulled normally.
- Shared file dependency changes, such as dotfiles updates, restart affected apps automatically by scanning Compose bind mounts and `kitshn.depends_on` labels.
- Cascading updates are supported without hardcoded per-repo special cases.
- Bootstrap is simple enough to rebuild a VPS from scratch.
- Creating a new recipe is simple enough for a person, agent, or script to do from a template.
- Push-to-deploy works for explicitly opted-in repositories and deployment branches.
- Logs, secrets, persistent data, health checks, and public routes follow a small common contract.

## Terminology

KitSHn has three main primitives:

- **Recipe**: the GitHub repo and contract that describe what can be deployed.
- **Environment**: a named target for a recipe, such as `production` or a preview branch environment.
- **Deployment**: the concrete server-side instance of a recipe in one environment.

A recipe may be:

- A long-running app with containers.
- A worker or bot.
- A static site.
- A settings repo, such as `dotfiles`, that affects other recipes through mounted files.
- An edge repo, such as `caddy`.

Use **service** only for a Docker Compose service inside a recipe. A recipe may contain zero, one, or many services. A deployment may run zero, one, or many services depending on the recipe and environment.

## Recipe Contract

Every recipe should have a GitHub repo and a predictable server layout.

Required conventions:

- Source checkout: `/srv/repos/<owner>/<repo>`.
- Production environment name: `production`.
- Preview environment names: `preview/<name>` conceptually, stored with a filesystem-safe environment ID.
- Persistent data root: `/srv/data/<environment>/<owner>/<repo>`.
- Logs root: `/srv/logs/<environment>/<owner>/<repo>`.
- Secrets file, when needed: `/srv/secrets/<environment>/<owner>/<repo>.env`.
- Runtime env includes `KITSHN_RECIPE=owner/repo`.
- Runtime env includes `KITSHN_ENVIRONMENT=<environment>`.
- Runtime env includes `KITSHN_DEPLOYMENT=<environment>/<owner>/<repo>`.
- Runtime env includes `KITSHN_DATA_DIR=/srv/data/<environment>/<owner>/<repo>`.
- Runtime env includes `KITSHN_LOG_DIR=/srv/logs/<environment>/<owner>/<repo>`.
- The app writes logs to stdout and, when it writes files, under `KITSHN_LOG_DIR`.
- Long-running HTTP apps expose a health endpoint, preferably `GET /health`.
- Long-running non-HTTP services define a Docker healthcheck or a documented health command.
- Persistent data is written only under `KITSHN_DATA_DIR` or explicitly declared bind mounts.

Recommended repo files:

```text
compose.yml
Caddyfile
.kitshn/template.env
.kitshn/README.md
```

Only `compose.yml` is required for containerized recipes. `Caddyfile` is required only for public HTTP routes. `.kitshn/template.env` documents required secrets and non-secret env values without storing secret values.

## Environment Contract

An environment is a named target for a recipe.

Initial environments:

- `production`: deployed from `main` by default.
- `preview/<name>`: deployed from configured preview branches, such as `deploy/<name>`.

Rules:

- Environment IDs must be filesystem-safe before being used in paths, Compose project names, or generated Caddyfile names.
- Production and preview environments must have separate data, logs, secrets, Compose project names, and Caddy generated files.
- Preview environments must not reuse production secrets unless explicitly configured.
- Deleting a preview branch should stop and remove that preview deployment without touching production.

## Deployment Contract

A deployment is the server-side instance of one recipe in one environment.

Deployment identity:

```text
<environment>/<owner>/<repo>
```

Deployment-owned paths:

```text
/srv/data/<environment>/<owner>/<repo>
/srv/logs/<environment>/<owner>/<repo>
/srv/secrets/<environment>/<owner>/<repo>.env
```

KitSHn should derive Docker Compose project names, generated Caddyfile names, log symlinks, state entries, and health checks from this identity.

## Repositories

### `kitshn-cli`

The deployment CLI repo.

Responsibilities:

- Pull or clone recipe repos on the VPS.
- Run Docker Compose operations for a repo.
- Parse deployed recipe Compose files to discover bind-mounted dependencies.
- Parse `kitshn.depends_on` Compose labels to discover explicit runtime dependencies.
- Detect which services depend on changed repos.
- Recreate affected services.
- Cascade dependency updates when a redeployed service changes files that other services depend on.
- Store deployment state, such as last deployed Git SHA per repo.
- Provide bootstrap commands for VPS setup.
- Use JSON structured logs.
- Provide project templates for new recipes.
- Provide lifecycle commands for deploy, start, stop, restart, status, and logs.
- Manage server-side secret files without storing secrets in Git.

Expected usage from CI:

```bash
uvx --from git+https://github.com/Yarden-zamir/kitshn-cli.git@v0.1.0 kitshn deploy Yarden-zamir/opencode-telegram-bot --environment production
```

### Recipe Repos

A recipe repo is any repo with CI that can deploy itself through KitSHn.

Examples:

- `opencode`
- `opencode-telegram-bot`
- any future recipe repo

Responsibilities:

- Own its Docker Compose file when it has containers to run.
- Own its CI workflow and recipe/environment secrets.
- Call `kitshn-cli` on the VPS over SSH after changes land on the deployment branch.
- Define file dependencies through Compose bind mounts.
- Define runtime/network dependencies through `kitshn.depends_on` Compose labels.
- Follow the recipe contract for logs, data, secrets, and health checks.

### Settings Repos

A settings repo is a repo that does not necessarily run containers but affects applications through mounted files.

Example:

- `dotfiles`

Responsibilities:

- Own shared config files, skills, agents, commands, and settings.
- Use the same CI primitive as recipe repos.
- Call `kitshn-cli deploy Yarden-zamir/dotfiles` after changes land.

It does not need to know which apps consume it. KitSHn infers that from deployed recipe Compose files.

## VPS Layout

Suggested layout:

```text
/srv/kitshn/
  state/
    recipes.json
    deployments.json
  caddy/
    apps/

/srv/repos/
  Yarden-zamir/
    dotfiles/
    opencode/
    opencode-telegram-bot/

/srv/data/
  production/
    Yarden-zamir/
      opencode/
      opencode-telegram-bot/

/srv/logs/
  production/
    Yarden-zamir/
      opencode/
      opencode-telegram-bot/

/srv/secrets/
  production/
    Yarden-zamir/
      opencode.env
      opencode-telegram-bot.env
```

Conventions:

- Repos live under `/srv/repos/<owner>/<repo>`.
- Persistent app data lives under `/srv/data/<environment>/<owner>/<repo>`.
- Logs live under `/srv/logs/<environment>/<owner>/<repo>`.
- Secret env files live under `/srv/secrets/<environment>/<owner>/<repo>.env`.
- Compose files live inside their owning repo.
- Shared files are mounted with narrow bind mounts.
- For convenience, KitSHn creates `/srv/repos/<owner>/<repo>/logs/<environment>` as a symlink to `/srv/logs/<environment>/<owner>/<repo>`.

## Compose As Source Of Truth

KitSHn should inspect rendered Compose config instead of inventing a second dependency declaration format.

Use:

```bash
docker compose config --format json
```

KitSHn reads:

- services
- bind mounts
- labels
- build contexts
- images
- pull policies

### Local Build Service

For services built from the recipe repo on the VPS:

```yaml
services:
  bot:
    image: opencode-telegram-bot:local
    build:
      context: .
    pull_policy: build
```

Behavior:

- CI does not build or push this image.
- CI SSHes to the VPS.
- KitSHn pulls the repo on the VPS.
- Docker Compose builds the image locally on the VPS.
- Docker Compose recreates the service.

### External Image Service

For services built by others:

```yaml
services:
  database:
    image: postgres:16
    pull_policy: always
```

Behavior:

- KitSHn pulls the latest allowed image for that tag.
- Docker Compose recreates the service if needed.

### Mixed Compose File

A repo may define both local-build and external-image services:

```yaml
services:
  app:
    image: my-app:local
    build:
      context: .
    pull_policy: build

  database:
    image: postgres:16
    pull_policy: always
```

KitSHn uses the same procedure for both cases:

```bash
docker compose pull --ignore-buildable
docker compose up -d --build
```

The exact commands can be refined, but the principle is one deployment path for local builds and external images.

### Standard Runtime Environment

KitSHn injects or documents the same base environment for every service it starts:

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

Rules:

- Secrets are read from `/srv/secrets/<environment>/<owner>/<repo>.env` through `env_file`.
- Apps must write persistent data under `KITSHN_DATA_DIR` unless a narrower explicit bind mount is documented.
- Apps must write file logs under `KITSHN_LOG_DIR` and also log to stdout.
- Compose service names should be stable because Caddyfiles and other services may route to them by Docker DNS name.

### Health Checks

Long-running recipes should define a health signal.

Preferred HTTP app shape:

```yaml
services:
  app:
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:8080/health"]
      interval: 10s
      timeout: 3s
      retries: 6
```

Rules:

- HTTP apps should expose `GET /health`.
- Non-HTTP long-running services should define a Docker `healthcheck`.
- One-shot recipes and settings repos do not need health checks.
- `kitshn deploy` should wait for updated services to become healthy when a healthcheck exists.

### Lifecycle Operations

KitSHn should provide simple lifecycle commands around Compose:

```bash
kitshn start <owner/repo> [--environment <name>]
kitshn stop <owner/repo> [--environment <name>]
kitshn restart <owner/repo> [--environment <name>]
kitshn deploy <owner/repo> [--environment <name>]
kitshn status <owner/repo> [--environment <name>]
kitshn logs <owner/repo> [service] [--environment <name>]
```

Semantics:

- `start` runs the selected deployment's Compose project without pulling or rebuilding unless needed.
- `stop` stops the selected deployment's Compose project but keeps data, logs, secrets, and repo checkout.
- `restart` recreates services without changing Git revision.
- `deploy` updates the repo, rebuilds or pulls images, recreates changed services, waits for health, and updates dependency state.
- `logs` reads Docker stdout logs and files under `/srv/logs/<environment>/<owner>/<repo>`.

### Minimal Downtime Updates

V1 should optimize for safe, boring updates instead of full blue-green orchestration.

Update rules:

- Build images before stopping the existing container when using local builds.
- Pull external images before recreating containers.
- Recreate only services that changed or are affected by dependency rules.
- Wait for health checks after recreation when available.
- Validate and reload Caddy after generated Caddyfiles are staged.
- Keep previous generated Caddyfiles active if validation fails.

For a single-container app, Docker Compose may still cause a short restart window. That is acceptable for V1. Apps that need stricter zero-downtime can implement it inside their own Compose file later.

### Logs

Logs have two paths:

- Docker stdout/stderr, accessible through `docker compose logs`.
- App file logs under `/srv/logs/<environment>/<owner>/<repo>`.

KitSHn creates this symlink for convenience:

```text
/srv/repos/<owner>/<repo>/logs/<environment> -> /srv/logs/<environment>/<owner>/<repo>
```

CLI behavior:

```bash
kitshn logs Yarden-zamir/opencode-telegram-bot --environment production
kitshn logs Yarden-zamir/opencode-telegram-bot bot --environment production --follow
kitshn logs Yarden-zamir/opencode-telegram-bot --environment production --files
```

Log UI:

- V1 can expose a small read-only logs UI as its own recipe.
- The logs UI reads only from `/srv/logs` and Docker logs.
- It should be protected by Caddy auth or network access rules.
- It is not a full deployment control panel.

### Secrets

Secrets are deployed to the VPS, not committed to recipe repos.

V1 secret model:

- Each recipe environment can have `/srv/secrets/<environment>/<owner>/<repo>.env`.
- GitHub Actions can write or update that file over SSH from encrypted GitHub secrets.
- `kitshn secret put <owner/repo> <local-env-file> --environment <name>` can be added as a convenience command.
- KitSHn sets restrictive permissions on `/srv/secrets` and secret files.
- Compose files reference secrets through `env_file`.

Example CI secret upload:

```bash
printf '%s' "$KITSHN_APP_ENV" | ssh "$KITSHN_DEPLOY_HOST" 'mkdir -p /srv/secrets/production/Yarden-zamir && cat > /srv/secrets/production/Yarden-zamir/app.env'
```

The source repo should keep only `.kitshn/template.env`, with keys and comments but no secret values.

## Dependency Detection

KitSHn uses two dependency sources from Compose:

- Bind mounts for file dependencies.
- `kitshn.depends_on` labels for explicit runtime/network dependencies.

### File Dependencies

File dependency detection is based on Compose bind mounts.

Example OpenCode Compose file:

```yaml
services:
  opencode:
    image: opencode:local
    build:
      context: .
    command: ["opencode", "serve", "--hostname", "0.0.0.0", "--port", "4096"]
    volumes:
      - type: bind
        source: /srv/repos/Yarden-zamir/dotfiles/opencode
        target: /home/opencode/.config/opencode
        read_only: true
      - type: bind
        source: /srv/projects
        target: /workspace
    ports:
      - "4096:4096"
    networks:
      opencode-net:
        aliases:
          - opencode

networks:
  opencode-net:
    external: true
```

If `dotfiles` changes this file:

```text
/srv/repos/Yarden-zamir/dotfiles/opencode/skills/review.md
```

KitSHn sees that this path is under:

```text
/srv/repos/Yarden-zamir/dotfiles/opencode
```

So it recreates the `opencode` service.

### Good Mounts

Prefer narrow mounts:

```yaml
volumes:
  - /srv/repos/Yarden-zamir/dotfiles/opencode:/home/opencode/.config/opencode:ro
```

Avoid broad mounts:

```yaml
volumes:
  - /srv:/srv
```

Broad mounts cause too many false-positive restarts.

### Runtime Dependencies

Network membership alone is not a dependency. Two services sharing a Docker network only means they can communicate; it does not mean one should restart when the other deploys.

Runtime dependencies must be declared explicitly with a Compose label:

```yaml
services:
  bot:
    labels:
      kitshn.depends_on: "Yarden-zamir/opencode,Yarden-zamir/dotfiles"
```

Rules:

- Label name: `kitshn.depends_on`.
- Value format: comma-separated repo IDs.
- Repo ID format: fully qualified GitHub owner/repo, for example `Yarden-zamir/opencode`.
- Whitespace around values is trimmed.
- Empty values are ignored.
- Matching is exact and case-sensitive.
- V1 does not support service-level dependency targets.

Semantics:

```text
If any repo listed in kitshn.depends_on is deployed or causes affected services to be recreated, recreate this service too.
```

Use labels for runtime relationships such as:

- A bot that connects to an OpenCode server over a Docker network.
- A web service that needs to reload when an upstream application is redeployed.
- A service whose startup depends on generated runtime files from another repo.

Do not use labels for files already represented by bind mounts. Bind mounts are inferred automatically.

## Caddy Ingress

Caddy should be a normal recipe repo, but it should not need to be edited every time a new app is exposed.

Use Caddy as a stable edge service and let recipe repos declare their own ingress with real Caddyfiles. KitSHn collects those Caddyfiles into a generated import directory, validates the full Caddy config, and reloads Caddy when needed.

KitSHn does not manage DNS records. DNS should be simple A/AAAA records pointing domains at the VPS. Caddy is the only routing layer KitSHn manages: once a hostname resolves to the VPS, app-owned Caddyfiles decide `url -> app` routing.

Base Caddyfile in the Caddy repo:

```caddyfile
{
	email dev@yarden-zamir.com
}

import /etc/caddy/apps/*.caddy
```

Caddy Compose file:

```yaml
services:
  caddy:
    image: caddy:2
    pull_policy: always
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - /srv/kitshn/caddy/apps:/etc/caddy/apps:ro
      - /srv/data/caddy/data:/data
      - /srv/data/caddy/config:/config
    networks:
      - kitshn-edge

networks:
  kitshn-edge:
    external: true
```

Recipe repos declare public routes with a `Caddyfile` at the repo root by default:

```text
/srv/repos/app/Caddyfile
```

Example app `Caddyfile`:

```caddyfile
app.yarden-zamir.com {
	reverse_proxy app:8080
}
```

If a repo needs to keep its Caddy config somewhere else, it can point to the file with a Compose label:

```yaml
services:
  app:
    labels:
      kitshn.caddyfile: ".kitshn/caddy/Caddyfile"
    networks:
      kitshn-edge:
        aliases:
          - app
```

The pointed file path is relative to the repo root.

KitSHn copies or renders the app Caddyfile into the generated import directory.

Suggested generated path:

```text
/srv/kitshn/caddy/apps/Yarden-zamir__app.caddy
```

This preserves normal Caddyfile authoring. Apps can use Caddy site blocks, routes, matchers, snippets, `reverse_proxy` options, redirects, auth directives, headers, static file serving, and other site-level Caddyfile features without KitSHn inventing a Caddy DSL.

Example with a richer app Caddyfile:

```caddyfile
app.yarden-zamir.com {
	encode zstd gzip

	@api path /api/*
	reverse_proxy @api app:8080 {
		lb_try_duration 10s
	}

	file_server
}
```

Rules:

- A repo root `Caddyfile` is used automatically when present.
- `kitshn.caddyfile` optionally points to a repo-relative Caddyfile path.
- If both exist, `kitshn.caddyfile` wins.
- Inline Caddy config labels are not supported.
- App Caddyfiles should define site-level config, snippets, named routes, and route behavior.
- The Caddy repo owns global options such as `email`, storage, logging, trusted proxies, and admin API settings.
- Apps that define public routes must be attached to `kitshn-edge` or another edge network Caddy can reach.
- Caddy `/data` and `/config` must be persistent to keep TLS certificates and avoid unnecessary ACME re-issuance.
- Caddy's admin API must not be exposed publicly.
- No DNS provider integration is required for V1.

KitSHn applies Caddy changes with validation and zero-downtime reload:

```bash
docker exec caddy caddy validate --config /etc/caddy/Caddyfile
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

Do not use `caddy run --watch` for production. Caddy documents it as a local-development feature. KitSHn should explicitly validate and reload instead.

### Caddy Reload Batching

Caddy reloads are normal, but KitSHn should avoid redundant reloads inside one deployment transaction.

During a single `kitshn deploy <owner/repo>` run:

```text
1. Pull changed repo.
2. Deploy affected Docker Compose services.
3. Rescan all repo Caddyfiles and `kitshn.caddyfile` labels.
4. Generate all imported Caddyfiles.
5. Validate the final Caddyfile once.
6. Reload Caddy once if generated Caddyfiles changed.
```

Do not reload after each individual app Caddyfile write.

Bad:

```text
write app-a Caddyfile -> reload Caddy
write app-b Caddyfile -> reload Caddy
write app-c Caddyfile -> reload Caddy
```

Good:

```text
write all generated Caddyfiles -> validate once -> reload Caddy once
```

Generated Caddyfiles should be staged and validated before replacing the active import set. If validation fails, keep the previous generated files and fail the deploy with a clear error.

If separate repositories deploy at separate times, each deploy may cause one Caddy reload. That is acceptable.

KitSHn should also use a server-side deploy lock so concurrent CI jobs do not mutate generated Caddyfiles at the same time:

```text
Only one kitshn deploy operation may pull repos, update services, regenerate Caddyfiles, or reload Caddy at a time.
```

## Cascading Updates

KitSHn should support cascading because one repo update can affect another service indirectly.

Example:

```text
dotfiles changed
  -> opencode depends on /srv/repos/Yarden-zamir/dotfiles/opencode
  -> opencode is recreated
  -> services with kitshn.depends_on containing Yarden-zamir/opencode are recreated
```

Initial cascade rules should stay conservative:

1. File changes trigger services with matching bind mounts.
2. Repos with Compose changes redeploy their own services.
3. Services with `kitshn.depends_on` containing an affected repo are recreated.
4. After any repo pull, KitSHn rescans all Compose files so dependency changes take effect immediately.
5. KitSHn regenerates imported app Caddyfiles after affected services are updated.
6. KitSHn reloads Caddy at most once per deploy transaction if generated Caddyfiles changed.
7. KitSHn keeps a visited set to avoid infinite loops.

Do not infer runtime dependencies from shared networks. Use `kitshn.depends_on` for that.

## Deploy Flow

For any repo:

```text
1. CI runs on merge to main.
2. CI SSHes into VPS.
3. CI runs kitshn deploy <owner/repo>.
4. KitSHn fetches and resets /srv/repos/<owner>/<repo> to the requested ref.
5. KitSHn computes changed files since last deployed SHA.
6. If the repo has Compose, KitSHn deploys its own Compose project.
7. KitSHn scans all deployed Compose projects for bind mounts affected by changed files.
8. KitSHn scans `kitshn.depends_on` labels for services depending on affected repos.
9. KitSHn recreates affected services.
10. KitSHn regenerates imported app Caddyfiles from repo-root `Caddyfile` files and `kitshn.caddyfile` labels.
11. KitSHn validates and reloads Caddy once if generated Caddyfiles changed.
12. KitSHn stores the new deployed SHA.
```

Example CI command:

```bash
ssh "$KITSHN_DEPLOY_HOST" '
  uvx --from git+https://github.com/Yarden-zamir/kitshn-cli.git@v0.1.0 kitshn deploy Yarden-zamir/opencode-telegram-bot
'
```

### Push To Deploy

Push-to-deploy should be explicit. A repo is a recipe only when it opts in with a GitHub repository topic, for example:

```text
kitshn-deploy
```

Default branch rule:

```text
push to main of a repo with GitHub topic kitshn-deploy -> deploy production
```

Preview branch rule:

```text
push to deploy/<name> of a repo with GitHub topic kitshn-deploy -> deploy branch environment
```

Rules:

- Untagged repos do not deploy automatically.
- `main` deploys the production instance.
- Branches with the configured deploy prefix, default `deploy/`, may deploy non-production branch instances.
- Branch instances use isolated Compose project names and generated Caddyfile names.
- Branch instances must not reuse production secrets unless explicitly configured.
- Deleting a deploy branch should stop and remove that branch instance while preserving production.
- All repo matching uses exact case-sensitive `owner/repo` IDs.

Suggested branch deploy command:

```bash
kitshn deploy Yarden-zamir/app --ref "$GITHUB_REF_NAME" --environment preview
```

## GitHub Actions Pattern

Each repo has the same shape:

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

The repo secret owns access to the VPS. The repo does not need to know about other repos. The workflow can additionally check the repository topic before deploying if GitHub Actions is shared across repos.

## Creating A New Recipe

Creating a new recipe should be a short checklist:

1. Create a GitHub repo from a KitSHn template.
2. Add the `kitshn-deploy` GitHub topic when it should auto-deploy.
3. Fill in `compose.yml`.
4. Add a root `Caddyfile` if it has public HTTP routes.
5. Add `.kitshn/template.env` for required secret names.
6. Add GitHub Actions deploy workflow.
7. Add required secrets in GitHub or upload `/srv/secrets/<environment>/<owner>/<repo>.env` manually.
8. Push to `main`.

Template command:

```bash
kitshn init Yarden-zamir/new-app --template node-service
```

Suggested templates:

- `node-service`: Dockerized Node app with logs, data dir, health endpoint, Caddyfile, and GitHub Actions workflow.
- `static-site`: Static site served by Caddy.
- `worker`: Long-running worker with stdout/file logs and Docker healthcheck.
- `settings-repo`: Repo with no containers that can trigger dependents through bind mounts.
- `caddy-edge`: Caddy edge repo with base Caddyfile and persistent `/data` and `/config` mounts.

Template output should stay boring and editable. The goal is not a framework; it is a small set of files that follows the recipe contract.

## OpenCode And Bot Example

OpenCode repo:

```yaml
services:
  opencode:
    image: opencode:local
    build:
      context: .
    pull_policy: build
    command: ["opencode", "serve", "--hostname", "0.0.0.0", "--port", "4096"]
    volumes:
      - /srv/repos/Yarden-zamir/dotfiles/opencode:/home/opencode/.config/opencode:ro
      - /srv/projects:/workspace
    ports:
      - "4096:4096"
    networks:
      opencode-net:
        aliases:
          - opencode

networks:
  opencode-net:
    external: true
```

Bot repo:

```yaml
services:
  bot:
    image: opencode-telegram-bot:local
    build:
      context: .
    pull_policy: build
    environment:
      OPENCODE_API_URL: http://opencode:4096
      OPENCODE_AUTO_RESTART_ENABLED: "false"
    labels:
      kitshn.depends_on: "Yarden-zamir/opencode"
    networks:
      - opencode-net

networks:
  opencode-net:
    external: true
```

Communication:

- OpenCode listens on `0.0.0.0:4096` inside its container.
- The bot connects to `http://opencode:4096` over the shared Docker network.
- The OpenCode web interface is exposed through `ports: ["4096:4096"]` or another reverse proxy repo.
- The bot declares `kitshn.depends_on: "Yarden-zamir/opencode"` because its runtime depends on the OpenCode service.

## Bootstrap

KitSHn bootstrap prepares a VPS for deployments.

Local command on the VPS:

```bash
uvx --from git+https://github.com/Yarden-zamir/kitshn-cli.git@v0.1.0 kitshn bootstrap
```

Remote bootstrap command from a laptop or CI runner:

```bash
uvx --from git+https://github.com/Yarden-zamir/kitshn-cli.git@v0.1.0 kitshn bootstrap-remote root@vps.example.com
```

Remote bootstrap should copy or run the bootstrap script over SSH, create the deploy user, install required packages, and leave the server ready for future `kitshn deploy` SSH calls.

Bootstrap responsibilities:

- Install or verify required system tools:
  - Docker
  - Docker Compose plugin
  - Git
  - uv
- Create the deployment user if needed.
- Create `/srv/repos`, `/srv/data`, `/srv/logs`, `/srv/secrets`, `/srv/kitshn/state`, and `/srv/kitshn/caddy/apps`.
- Create shared Docker networks, such as `opencode-net` and `kitshn-edge`.
- Install SSH deploy keys or validate that GitHub access works.
- Clone registered repos into `/srv/repos`.
- Write initial KitSHn state.
- Optionally run initial `kitshn deploy <owner/repo>` for each registered repo.
- Set restrictive permissions for `/srv/secrets`.
- Create log symlinks inside repo directories for registered recipes.

Bootstrap should be idempotent. Running it twice should be safe.

## State

KitSHn needs small local state on the VPS.

Example:

```json
{
  "recipes": {
    "Yarden-zamir/dotfiles": {
      "path": "/srv/repos/Yarden-zamir/dotfiles",
      "remote": "git@github.com:Yarden-zamir/dotfiles.git"
    },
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

State can start as JSON files. Do not add a database until there is a real need.

## Initial `kitshn-cli` Commands

Minimum useful command set:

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

Command meanings:

- `bootstrap`: prepare the VPS.
- `bootstrap-remote`: prepare a remote VPS over SSH.
- `init`: create a new recipe from a template.
- `deploy`: pull recipe repo, deploy its Compose if present, update dependents.
- `start`: start a deployment without changing Git revision.
- `stop`: stop a deployment without deleting data, logs, secrets, or checkout.
- `restart`: recreate a deployment without changing Git revision.
- `logs`: read Docker logs and file logs.
- `secret put`: upload or replace the server-side env file for a recipe environment.
- `scan`: render all Compose files and print inferred dependencies.
- `affected <owner/repo>`: print services affected by repo changes without applying changes.
- `status`: print recipes, environments, deployments, SHAs, Compose projects, and services.

## Non-Goals For V1

- Kubernetes.
- A central deployment control UI.
- A database.
- Dotfiles packaged as a Docker image.
- Special CI per dependency pair.
- Automatic runtime dependency inference from Docker networks.
- Service-level dependency targets in `kitshn.depends_on`.
- DNS provider automation.
- Full blue-green orchestration for every app.
- Cross-host orchestration.

## Recommended V1 Implementation

Build the first version as a simple Python CLI package runnable with `uvx`.

V1 behavior:

1. `kitshn deploy <owner/repo>` pulls `/srv/repos/<owner>/<repo>` at the requested ref.
2. It computes changed files from stored SHA to new SHA.
3. It ensures `/srv/data`, `/srv/logs`, `/srv/secrets`, and repo log symlinks exist for the recipe and environment.
4. If the repo has `compose.yml` or `docker-compose.yml`, it runs Compose for that repo.
5. It renders every known Compose file with `docker compose config --format json`.
6. It finds bind mounts whose source contains changed files.
7. It finds services with `kitshn.depends_on` labels that reference affected repos.
8. It recreates only affected services.
9. It waits for health checks on recreated services when available.
10. It regenerates imported app Caddyfiles from repo-root `Caddyfile` files and `kitshn.caddyfile` labels.
11. It validates and reloads Caddy once if generated Caddyfiles changed.
12. It stores the new SHA and ref.

This keeps KitSHn small while solving the main problem: shared files update the applications that actually mount them.
