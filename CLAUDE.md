@AGENTS.md

# CLAUDE.md — Shipyard (Claude Code specifics)

Everything tool-agnostic (shape, setup, commands, non-negotiables, conventions, rules) is in
`AGENTS.md`, imported above. This file keeps only what is specific to Claude Code.

## Foreman

**Foreman code: `SHP`.** Foreman is the source of truth — start every session with
`/start-development shipyard` (one `foreman_brief SHP`). Documents, ADRs, decisions and risks are
listed in `AGENTS.md` › Related.

## Skills

- `.claude/skills/deploy/SKILL.md` — deploy this repo's app through Shipyard's MCP server (check,
  dry run, deploy, follow, report, roll back). Use it when asked to deploy, ship, release or roll back.

## Deploying — through Shipyard, never by hand

This app is deployed by **Shipyard** (`https://shipyard.d3cloud.io`). Deploy through its MCP server,
never over SSH: no `sed` on a compose file, no `docker compose pull/up` on the host. A deploy done by
hand is drift, and Shipyard refuses the next one until someone resolves it.

- **Connect once:** remote MCP server `https://shipyard.d3cloud.io/mcp`, header
  `Authorization: Bearer <token>`. A token is scoped to the apps and adopted stacks it names; make one on the
  console's **Connect Claude** page (`https://shipyard.d3cloud.io/connect`), which also gives the exact
  `claude mcp add` command and confirms the connection. Never paste a token into a file in this repo.
- **What exists:** `shipyard_status` (live release, commits waiting, CI) · `shipyard_dry_run` ·
  `shipyard_deploy` (an `app`, or a `group`, and a 40-hex `sha`) · `shipyard_deploy_status` ·
  `shipyard_rollback` (to an earlier successful deploy, from the agent's own ledger) ·
  `shipyard_build` (queue a build for a `build: shipyard` app and SHA) · `shipyard_build_status`
  (poll it; see `docs/runbooks/build.md`) · `shipyard_host` (read-only inventory of everything on the
  host: containers with their tier, volumes, images, disk; takes no input and works for any token) ·
  `shipyard_action` (start, restart or recreate an app or adopted stack; stop is console-only) ·
  `shipyard_logs` (a redacted tail; the token needs logs allowed and reads only containers of the apps
  and stacks it is scoped to, never Observed ones) ·
  `shipyard_incident` (one container's incident bundle: facts, redacted logs since the first error, inspect
  state, last change; same token and scope rule as `shipyard_logs`; built on request, never stored; clients
  connected before it existed must reconnect to see it) ·
  `shipyard_stack_update` (queue an update of an adopted `updates: digest` stack to its reported candidates;
  a token's update is held for a deployer's approval in the console unless the stack's policy is `never`) ·
  `shipyard_stack_update_status` (poll it; the token must be scoped to the stack) ·
  `shipyard_volume_backup` (queue a backup of a named volume of a Deployed app or Operated stack; the
  token must be scoped to the owner; restoring or deleting a volume is console-only and has no tool) ·
  `shipyard_prune` (a dry run by default that lists dangling and old unused images and old build cache;
  `dryRun: false` with `fromDryRunId` removes exactly that list; volumes are never pruned; any token) ·
  `shipyard_maintenance_status` (poll a backup or prune that was still running).
- **What you can deploy:** only a SHA on the default branch that is ahead of what is live and whose
  images are proven: the image workflow is green, or, for a `build: shipyard` app, Shipyard's own
  build of that SHA succeeded and its digests still match GHCR (`build_not_green` /
  `build_digest_mismatch` otherwise). Shipyard re-checks all of it on the host; a refusal names the gate and
  the fix — read it, don't retry the same call.
- **Every deploy request names you:** `requester: { label: "claude: <repo> <what>", repo, branch }`.
  The label is what someone locked out will see.
- **Shipyard never queues.** `locked` means someone else is deploying: wait for their deploy to
  finish (`shipyard_deploy_status`), then ask again.
- **Approval-required apps** (d3auth) wait for a deployer to approve in the console; say so and stop
  there rather than polling for an hour.
- **Migrations:** put a `Shipyard-Migration: expand|contract|none` trailer on the commit that
  changes the schema (default `none`). A `contract` release is never auto-rolled back — if it fails,
  Shipyard stops it on the new image, and a restore is a person's decision in the console.
- **When it finishes, report** the deploy ID, the final state, the commit SHA **per image**, and the
  schema revision `/health` reports — `shipyard_deploy_status` returns all of them. On a
  `rolled_back` or `failed`, report the refusal's message and fix verbatim.
