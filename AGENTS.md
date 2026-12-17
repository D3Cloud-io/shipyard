# AGENTS.md — Shipyard

Instructions for coding agents working in this repo. Humans: start with `README.md`.

## What this is

One deploy button for a Docker Compose host — for a person on a phone and for coding-agent
sessions over MCP. Replaces the hand-typed SSH + `sed` + `pull` + `up` ritual. A portless agent on
the host re-verifies every request against GitHub and GHCR before it touches anything.

TypeScript pnpm monorepo: Express + Prisma/PostgreSQL 16 server, Docker-facing agent, React 19
console, Vitest, Playwright. License Apache-2.0.

**Status: development has stopped** (README, "Development has stopped"). Issues and PRs are not
answered and no new images are published. Do not start feature work unless the user asks for it.

## The shape (SHP-ADR-002)

- **`apps/server`** (`shipyard-server`) — internet-facing. Express + Prisma/PostgreSQL 16, dual login
  (app-native password + TOTP **and** Sign in with D3 Auth), REST under `/api`, MCP at `/mcp`, SSE,
  outbox to Foreman. **Never touches Docker.**
- **`apps/agent`** (`shipyard-agent`) — touches Docker, faces nothing. **No listening port.** Signed
  (Ed25519) long-poll to the server. Re-verifies every request with GitHub and GHCR itself.
- **`packages/sequence`** (`@shipyard/sequence`) — the deploy engine (gates, state machine, image-line
  rewrite, steps, journal, ledger, rollback). Used by the agent **and** by `apps/cli`; no deploy logic
  anywhere else.
- **`packages/schema`** (`@shipyard/schema`) — Zod: manifest, API, MCP tools, agent protocol, error
  catalogue. One source for validation, types and OpenAPI.
- **`apps/cli`** (`shipyard-cli`) — host CLI over the same engine.
- **`apps/web`** (`shipyard-web`) — React 19 on `@d3cloud/ui`, **phone-first** (375 px).
- **`e2e/`** — Docker-in-Docker + `registry:2` + fake GitHub + a toy app with failure modes
  (`e2e/harness/README.md`).
- **`console-e2e/`** — Playwright against the real built server serving the built console
  (`console-e2e/README.md`).
- **Builds** (SHP-REQ-117, `build: shipyard` opt-in per app, `docs/runbooks/build.md`) — the agent
  fetches a GitHub push-verified commit, tests it, builds it with rootless BuildKit in a firewalled
  build network, and pushes it to GHCR, gated on the same fail-closed rules as a deploy. Shipyard's
  own manifest stays `build: github` permanently (SHP-REQ-136).

## Setup

Prerequisites: Node `22.13.0` (`.nvmrc`; engines `>=22.13.0`), pnpm 10 (`packageManager: pnpm@10.34.5`).
Integration tests also need PostgreSQL 16; `pnpm e2e` and `scripts/secret-scan.sh` need Docker
(Engine + Compose v5 for e2e).

```bash
pnpm install --frozen-lockfile   # as CI; server postinstall runs `prisma generate`
pnpm lint && pnpm typecheck && pnpm test   # verify: no database, no Docker needed
```

Local dev servers (no root `dev` script; per package):

```bash
pnpm --filter shipyard-server dev   # builds @shipyard/schema, then tsx watch; reads env from the process (no .env loading)
pnpm --filter shipyard-web dev      # Vite; proxies /api, /mcp, /health to http://127.0.0.1:3300
pnpm --filter shipyard-server db:deploy   # prisma migrate deploy against DATABASE_URL — local dev DB only
```

## Environment

Names only; never write values. Parsed at startup by `apps/server/src/config.ts` (Zod, fails fast) and
`apps/agent/src/config.ts`. A blank value means unset. Real examples: `docs/install/server.env.example`,
`docs/install/agent.env.example` (see Gotchas about the root `.env.example`). Ask the user for every
token/secret; never invent or reuse one.

Server:
- `DATABASE_URL` — **required**. Postgres 16.
- `PUBLIC_URL` — origin; session cookie is `Secure` only when it starts with `https://`. Needed for D3 Auth.
- `SESSION_SECRET` — 32 random bytes. Optional to start, but without it settings secrets can't be stored
  (key is random per process). Changing it makes stored secrets undecryptable.
- `PORT` (default 3300), `LOG_LEVEL` (info), `SHIPYARD_VERSION` (dev), `CONSOLE_DIST` (built console; unset in dev).
- `TRUST_PROXY_HOPS` — proxy hops in front (a tunnel is 1); unset behind a proxy breaks per-IP throttling.
- `D3AUTH_ISSUER`, `D3AUTH_CLIENT_ID`, `D3AUTH_CLIENT_SECRET` — optional Sign in with D3 Auth; when set they
  win over Settings.
- `FOREMAN_URL`, `FOREMAN_TOKEN` — optional, record deploys in Foreman.
- `GITHUB_TOKEN_SERVER` — read-only PAT (changelogs). `GITHUB_TOKEN_STATUS` — separate write-scoped PAT for
  commit statuses; never fall back from one to the other.
- `GITHUB_WEBHOOK_SECRET` (≥ 20 chars; unset → webhook 503s), `BUILD_RECONCILE_INTERVAL_SECONDS` (300).
- `MAIL_RELAY_URL`, `MAIL_RELAY_TOKEN`, `ALERT_TO` — optional alert email; win over Settings when set.
- `HEARTBEAT_STALE_MINUTES` (5), `BACKUP_DIR` (/backups), `BACKUP_RETENTION_DAYS` (14),
  `NIGHTLY_BACKUP_HOUR` (3), `SELF_APP` (shipyard).
- `RELAY_ALLOW_LOOPBACK_HTTP=1` — CI's mock push relay only.
- `SHIPYARD_REVISION` — revision shown in `/.well-known/d3-app.json`.

Agent: `SHIPYARD_SERVER_URL` and `SHIPYARD_DATA_ROOT` **required**; optional `GITHUB_TOKEN_AGENT` (separate
from the server's, so verification stays independent), `SHIPYARD_AGENT_VERSION`, `SHIPYARD_SELF_CONTAINER_ID`,
`DOCKER_HOST`, `DOCKER_CONFIG`, `BUILDKIT_ADDR` (unset = builds disabled), `BUILDKIT_CONTAINER`,
`BUILD_DOCKER_CONFIG`, `BUILD_TMP_DIR`, `SHIPYARD_BACKUP_ROOT`.

Tests: `DATABASE_URL` must name a database ending in `_test`; `SHADOW_DATABASE_URL` for the migration drift
check; console-e2e reads `SHIPYARD_PORT` (3462), `SHIPYARD_URL`, `CONSOLE_E2E_SKIP_BUILD=1`.

## Commands

Root scripts run every package (`pnpm -r --if-present`):

```bash
pnpm lint               # eslint, strict type-checked, every package
pnpm typecheck          # tsc --noEmit, every package
pnpm test               # unit tests, every package except e2e/console-e2e — no database, safe in parallel
pnpm test:integration   # server integration tests — needs DATABASE_URL to a PG16 *_test database
pnpm e2e                # Docker-in-Docker harness — needs Docker
pnpm build              # every package
pnpm --filter e2e test:unit        # fake GitHub logic only, no Docker
pnpm --filter console-e2e test     # Playwright; WIPES the DATABASE_URL database
```

Migration drift check, exactly as CI (from `apps/server`, with `DATABASE_URL` and `SHADOW_DATABASE_URL`):

```bash
pnpm exec prisma migrate diff --from-migrations prisma/migrations --to-schema prisma/schema.prisma --exit-code
```

Single test (derived from each package's `vitest run` script; not a repo script):

```bash
pnpm --filter shipyard-server exec vitest run --project unit test/unit/config.test.ts
pnpm --filter shipyard-web exec vitest run test/home.test.tsx
```

Before building server/cli/sequence in isolation, build `@shipyard/schema` (their `build` scripts do it).
console-e2e in CI builds schema → sequence → server → web, then runs with `CONSOLE_E2E_SKIP_BUILD=1`.

## Definition of done

Mirror `.github/workflows/ci.yml` (`on: pull_request` and push to `main`):
1. `lint` job: `pnpm lint`, `pnpm typecheck`.
2. `unit`: `pnpm test`.
3. `integration`: migration drift check, then `pnpm test:integration` (PG16 service).
4. `e2e`: `pnpm e2e` (pulls `docker:29-dind`, `registry:2`, `node:22-alpine`, `busybox:1.37` and the
   buildkit image pinned in `docs/install/buildkit.compose.yml`).
5. `console-e2e`: axe on every screen in both themes, every screen's states, phone rules.
6. `conformance`: D3 App contract suite — skipped (never green) when its image can't be pulled.
7. `public-release-checks`: `bash scripts/secret-scan.sh` (gitleaks via Docker) and
   `bash scripts/no-telemetry.sh` (after building schema and web).

Locally, at minimum `pnpm lint && pnpm typecheck && pnpm test`; add `pnpm test:integration` for server/DB
changes. Every mutation is audited; a schema change ships with a migration that passes the drift check.

## Layout

```
packages/schema     shared Zod: manifests, API, MCP tools, agent protocol, errors
packages/sequence   the deploy engine; src/build/ is SOURCE (SHP-P-7), not output
apps/server         API, console host, MCP; prisma/schema.prisma + prisma/migrations/<YYYYMMDDHHMMSS>_<name>/
apps/agent          Docker-facing, no port
apps/cli            host CLI over the engine
apps/web            phone-first console
e2e/                DinD harness, fake GitHub, toy-app/ (its .dockerignore is an allow-list)
console-e2e/        Playwright harness + specs
docs/install        compose + env examples for a host install
docs/manifests      record of host manifests (the copy on the host is the one that counts)
docs/runbooks       install, onboard-app, adopt-stack, build, host, incidents, upgrade-agent, volumes
docs/claude         deploy snippet + deploy skill for managed repos
scripts/            shipyard-labels.sh, secret-scan.sh, no-telemetry.sh, clean-install-check.sh
```

Never hand-edit: `apps/server/src/generated/` (Prisma client), `dist/`, `pnpm-lock.yaml` (use pnpm),
existing migration directories.

## Non-negotiables — a change that breaks one is wrong

1. **No endpoint, tool or manifest field accepts a command string.** Steps are argv arrays in a named
   compose service (SHP-D-055, SHP-D-044).
2. The only request data that reaches the host is an **app or stack name a host-local manifest defines,
   a verb from a fixed enum, a compose service name, a 40-hex SHA and, for logs, a container ID**
   (SHP-ADR-008; a registry digest joins them with SHP-P-16). The agent re-checks each against its
   manifests and the Engine.
3. The agent opens no port; the server never calls the agent.
4. A step is **journaled locally before it runs** (SHP-D-029, SHP-D-081).
5. Success = running digest **and** `org.opencontainers.image.revision` **and** `/health` schema match,
   then soak (SHP-D-022).
6. Auto-rollback is **image-only**. A release labelled `dev.d3cloud.shipyard.migration=contract` is never
   auto-rolled back; data restore is always a confirmed human act.
7. Rollback/restore targets come only from the **agent's own ledger** (SHP-D-080).
8. **Nothing in core knows about ZimaOS** (SHP-D-037). The host is "Docker Engine + Compose v5 + a data root".
9. Forward gates **fail closed** when GitHub/GHCR is unreachable; there is no override.
10. No telemetry; no stored app secrets; step output redacted, backup/restore output never stored.

## Tiers (SHP-ADR-008)

Every container on the host is **Deployed** (a D3 app, `apps/*.yml`; the API value is `shipped`),
**Operated** (a third-party stack adopted with `stacks/*.yml`, `docs/runbooks/adopt-stack.md`) or
**Observed** (seen only). The console never says "Ship" (SHP-REQ-165). Lifecycle verbs need Deployed or
Operated; logs work for any container and are redacted on the host and never stored (SHP-ADR-011).

## Conventions

- TypeScript strict (`tsconfig.base.json`: `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`,
  `verbatimModuleSyntax`), ESM/NodeNext. ESLint `strictTypeChecked`, `eqeqeq`, no empty catch, unused args `_`-prefixed.
- Compose operations go through the pinned `docker compose` v5 CLI with explicit `-f` and `-p`;
  dockerode is for inspect/network/events only.
- Every refusal is `{ code, gate, message, fix }`.
- PostgreSQL client tools pinned to 16 (a newer `pg_dump` writes dumps 16 cannot restore).
- Audit every mutation. pino JSON logs with the deploy ID on every deploy line.
- Console: `@shipyard/schema` is imported type-only; the one runtime import is
  `@shipyard/schema/incident-render`. Keep zod out of the console bundle.
- Tests: unit tests next to each package in `test/`; server splits `test/unit` and `test/integration`
  (one file at a time, shared DB).
- Commits: `SHP-T-<phase>.<task>: <plain sentence>` (e.g. `SHP-T-20.3: …`); work lands via PRs from
  `fleet/shp-p-<NN>` branches. **No Co-Authored-By lines in commits.** No time estimates anywhere.
- A commit that changes the schema carries a `Shipyard-Migration: expand|contract|none` trailer (default
  `none`); `scripts/shipyard-labels.sh` turns it into the image label.
- Supply chain (`pnpm-workspace.yaml`): nothing published in the last seven days, no provenance downgrades,
  no exotic transitive sources; install scripts only for `argon2`, `esbuild`, `@prisma/engines`. A new
  exception is a recorded decision with a comment — don't add one silently.

## The native app contract (SHP-P-10)

D3 Constellation reaches Shipyard through the D3 App contract (`D3Cloud-io/d3-app-contract`, CON-ADR-003).

- `GET /.well-known/d3-app.json` (`src/routes/wellknown.ts`) — endpoints on `PUBLIC_URL`; `d3auth` and `link` only while Sign in with D3 Auth is configured.
- `/api/auth/native/{signin,refresh,revoke,link}` (in `src/auth/index.ts`, sharing the password sign-in's throttles and TOTP replay guard) and `src/auth/native-sessions.ts`. **A native session is a `session` row** with `native = true` and a device name; its Bearer access token is the row's `token_hash`, fifteen minutes, never slid; refresh rotates through `native_refresh`, and a replayed token ends the session. A cookie only resolves a browser row and a Bearer token only a native one.
- **`Authorization: Bearer shp_…` is still an API token**; any other Bearer is a native session or a D3 Auth token (`src/auth/d3auth-bearer.ts`: issuer's JWKS, `aud` = this origin, mapped by `(iss, sub)`, materialised as a row keyed by the token's hash and never listed). Unknown → 401, never anonymous.
- **Approve, deny and rollback from a native session need `POST /api/auth/step-up {code}` from the last ten minutes** (`staleStepUp`); console sessions and API tokens are unchanged, and a token still never approves.
- Refusals to a native client (non-`shp_` Bearer, `Accept: application/problem+json`, or `/api/auth/native/*`) are problem+json carrying Shipyard's `code`, `gate` and `fix` (`src/errors.ts`).
- `GET /api/auth/sessions` and `POST /api/auth/sessions/:id/revoke` back Account › Signed in.
- **Push** (SHP-T-11.4/11.5, `src/push/`): `POST /api/push/native/register` takes the device's P-256 key and its relay registration (send key sealed with the settings key); it belongs to the native session, or for a D3 Auth token to the identity, and a 410 from the relay forgets it. A deploy held for approval pushes `shipyard.approval` to every enabled admin/operator/deployer who registered for it. Only https relays, except `RELAY_ALLOW_LOOPBACK_HTTP=1` for CI's mock relay.
- **Invites and account deletion** (SHP-T-11.2/11.3, SHP-ADR-004): `POST /api/auth/native/invite` is the console's accept and confirm in the contract's shape (in `src/users/index.ts`, sharing `writePendingAccount` / `consumeInvite`) — the invite is spent only when the first code proves the authenticator, then a native session. `POST /api/auth/native/delete-account {confirmation: <host>, totp}` (native session or D3 Auth token only) refuses the last admin (`last_owner`), disables the account with `delete_after` a week out, deletes its sessions and revokes its API tokens at once; re-enabling it cancels; the hourly purge (`src/users/deletion.ts`) clears password, authenticator, identities and email and keeps the row and name for the audit trail.
- **"Open in D3 Constellation"** (SHP-T-11.1): `components/OpenInConstellation.tsx` on the app and deploy screens, Apple devices only — `d3constellation://<host>/shipyard/app/<name>[/deploy/<id>]`.
- CI's `conformance` job runs the suite against `test/conformance-server.ts` (its only admin, an invite and a disposable account); the image is public and pulled with no token; when it cannot be pulled, `contract-suite` writes the reason to its summary and `conformance` is skipped, never green (CON-T-002).

## Rules / never do

- **Never deploy by hand.** Shipyard deploys itself through Shipyard (`https://shipyard.d3cloud.io`,
  MCP at `/mcp`): no SSH, no `sed` on a compose file, no `docker compose pull/up` on the host. A hand
  deploy is drift and Shipyard refuses the next one until someone resolves it.
- Only a SHA on the default branch, ahead of live, with a green image workflow is deployable. A refusal
  names the gate and the fix — read it, don't retry the same call. `locked` means wait; Shipyard never queues.
- Every deploy request names its requester: `requester: { label: "claude: <repo> <what>", repo, branch }`
  (use your own agent name in place of `claude`). The label is what someone locked out will see.
- A `contract` release is never auto-rolled back; a restore is a person's decision in the console, never yours.
- Never put a token in a file in this repo. Never commit `.env`/`.env.*` (only `.env.example`), keys,
  dumps, or agent state (key, journal, ledger).
- CI uses **GitHub-hosted runners only** — this repo is public; never the Zima's self-hosted runner.
- Don't edit or reorder existing migrations; add a new one. Never point integration or console-e2e tests at
  a database whose name doesn't end in `_test` (they truncate/wipe it).
- Don't add a network destination to runtime code or the console without updating the allowlist in
  `scripts/no-telemetry.sh` deliberately — CI fails on any new literal host.
- Don't push to `main`. Images `ghcr.io/d3cloud-io/shipyard/{server,agent}:sha-<40hex>` come from `main` only,
  with OCI labels (`images` job, then `clean-install`); that publishes but does not deploy by itself.

## Gotchas

- Packages export `dist/`; tests alias `@shipyard/schema` (and `@shipyard/sequence/github` for the server)
  to source, but running/building the server needs `@shipyard/schema` built first (`dev`/`build` do it).
- Integration global setup creates the `_test` database if absent and runs `prisma migrate deploy` itself.
- `.gitignore` ignores only root `/build/`; `packages/sequence/src/build/` is source.
- The root `.env.example` and `docker-compose.yml` are older skeletons: `.env.example` lists
  `MAIL_ADAPTER`/`MAIL_TO`, which `config.ts` does not read (it reads `MAIL_RELAY_URL`, `MAIL_RELAY_TOKEN`,
  `ALERT_TO`), and the compose file names `ghcr.io/matdemers1/shipyard/*`. Use `docs/install/*` for an install.
- A local tunnel-free try needs `PUBLIC_URL=http://…`, not `https://`, or the browser never returns the cookie.
- Compose files on a host pin **literal** image tags, not `${...}` — some host dashboards refuse interpolation.
- e2e on Docker Desktop: images reach the registry through dind, not the host daemon; `/health` is fetched
  from inside dind (`e2e/harness/README.md`).
- `scripts/secret-scan.sh` needs Docker; allowlisted fixtures live in `.gitleaks.toml`, each with a reason.
- `prisma@7.10.0` is excused from the provenance policy in `pnpm-workspace.yaml`; remove it with the next Prisma upgrade.

## Related

- Foreman project code **`SHP`** (source of truth). Documents: Overview, Architecture, Data Model, API
  Contract, UX Flows & Screen Inventory, Test Strategy, Research Notes, Discovery & Requirements, Discovery
  Roadmap, Feature Ideas & Future Development. ADRs SHP-ADR-001…012, decisions SHP-D-001…087, risks
  SHP-R-001…010.
- `D3Cloud-io/d3-app-contract` (conformance suite), `@d3cloud/ui` (design system, pinned release tarball in
  `apps/web/package.json`), `@d3cloudio/auth-client` (first-party D3 Auth client, `apps/server`).
- `docs/claude/deploy-snippet.md` and `docs/claude/skill/SKILL.md` — what managed repos paste to deploy via Shipyard.
