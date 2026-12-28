{% raw %}
<h2 id="v0.20.0">0.20.0</h2>

**Workflow stages: board statuses mapped to agents.** Projects published before stages get
no work: pause them before the hosted platform is updated, then build them again in the
designer. This runner needs agent images from v0.11.0 on, and every runner must be
upgraded. No runner has to enroll again. Restart the runner service after upgrading.

### Added

- Workflow stages on Notion and Mahfouz boards. Each stage picks up tickets in one board
  status and runs one agent, with its own model, image, secrets, instructions and time
  limit. The agent reports an outcome, and Hatchward moves the ticket and posts the
  comments the outcome asks for.
- The workflow designer, which replaces the project wizard, and a read-only **Workflow**
  tab on each project. A draft that started from an older revision must be rebased or
  discarded before it can change.
- Outcomes and runner alerts can notify Slack, email or a signed webhook.
- **Maximum ticket age (days)** under a project's limits. Older tickets show "Older than N
  days" in Work, and no agent picks them up.
- The runner reports missing secrets and offers to trust images per stage, and turns down
  a stage whose image can't report outcomes without using a try.

### Changed

- **Breaking:** the runner refuses agent images older than v0.11.0 (contract 3), before any
  container starts and with a reason that names v0.11.0. It pulls
  `ghcr.io/hatchward/agent:claude` again by itself. A pinned `claude-vX.Y.Z` or a custom
  image must be moved or rebuilt by hand.
- **Breaking:** a runner older than v0.20.0 can't run v0.11.0 images or workflow stages.

### Removed

- **Breaking:** routing rules, filters and tracking-only projects. Stages are the only way
  tickets are picked up. Projects published before stages aren't migrated.

### Fixed

- The open row in the Work list is highlighted from edge to edge.

<h2 id="v0.19.0">0.19.0</h2>

**Agents ask questions on the board, and failing runners pause.** Agent questions need
agent image `claude-v0.9.0`, and on Notion the integration's **Read comments** and **Read
user information without email addresses** capabilities. `runner.yml` keys are
snake_case, and per-project commands name the project first. No runner has to enroll
again. Restart the runner service after upgrading.

### Added

- `hatchward project <slug|uuid> enable`, and turning a project on during `enroll`, now
  offer to trust each of the project's agent images this runner doesn't trust yet
  (`[y/N]`), writing a yes to `runtime.agent_images` in the same `runner.yml` update
  that turns the project on. A declined image, or any untrusted one under `--no-prompt`
  or without a terminal, gets the `hatchward image trust <image>` command to run later.
  Discovery carries the images only when asked, with `?include=images`
  (`RunnerProjectDiscoveryV1.agentImages`), so released runners see the response they
  always did; against an API from before it, `enable` offers nothing, as before.
- `hatchward project <slug|uuid> transcripts [on | off]` allows or stops a project's runs
  on this runner streaming an agent transcript, so operators no longer edit `transcripts`
  in `runner.yml` by hand. With neither argument it shows the current setting. A project
  named by its UUID works offline. `hatchward project list` shows the setting in its
  LOCAL column, for example `enabled (main, transcripts)`. This is the first command in
  the `hatchward <command> <item> <subcommand>` shape that per-project commands are
  moving to.
- The console now names that command wherever it tells an operator how to allow
  transcripts: the Runners card (with a Copy button), a runner's project row in Fleet,
  a run whose runner refused its transcript, and the transcript disclosure. A runner
  older than 0.19.0 still gets the `runner.yml` instruction.
- Agents can ask a person one question on a board item with `hatchward-ask` (agent image
  `claude-v0.9.0` or later). The service posts it as a comment and moves the item to the
  status the project picks under **Agent questions** on the Map tickets step. When a
  person moves the item back, the next run's manifest carries the question and up to 20
  replies from Notion workspace members or people with write access to the GitHub
  repository. The runner reports the `questions` feature, scrubs the answer of the run's
  secrets before the agent reads it, and fails a run whose image can't read answers.
  Notion boards need the integration's **Read comments** and **Read user information
  without email addresses** capabilities. Mahfouz boards don't support questions yet.
- The console shows agent questions on the run page, the Runs tab, Home, Work and setup,
  including items waiting for an answer and answers that can't be read.
- A runner whose runs fail on 3 different tickets in a row on a project pauses for that
  project until someone resumes it from the Runners card or Fleet. Each project can set
  the number (1 to 20) or turn the pause off. The runner logs when it is paused and
  resumed.
- A failed run is retried within the project's `policy.maxAttempts`, with its retry
  back-off, unless it already wrote to the board. Work rows show the tries used, the next
  retry and the last failure.
- The hosted API can connect a Trello account over OAuth 1.0a. Trello boards can't be
  read or scheduled yet.
- The runner reports its machine resource ceilings, and the console marks a project that
  asks for more as blocked ("Runner limits too low").

### Changed

- **`runner.yml` keys are snake_case.** For example, `workspaceRoots` is now
  `workspace_roots`, `resourceCeilings.memoryMiB` is now `resource_ceilings.memory_mib`,
  `runtime.agentImages` is now `runtime.agent_images` and `projects[].projectId` is now
  `projects[].project_id`. Pinned secret rules use `header_name`, `ssh_hosts` and
  `host_keys`, and providers use `credential_env`. Names you choose, such as workspace
  aliases, provider names and endpoint environment variables, are unchanged. The published
  `local-overrides.schema.json` (v1) now describes the snake_case keys. It was changed in
  place, so an editor that validates against it will flag a camelCase file.
- **Existing files migrate on their own.** The runner still reads a camelCase `runner.yml`.
  The first time the new runner starts, it rewrites the file in snake_case, keeping your
  comments. It saves the original as `runner.yml.pre-snake-case` and logs one line saying so.
  Until that restart, CLI commands write a camelCase file back in camelCase, so a runner
  still running the old version can keep reading it. If the runner can't rewrite the file,
  it logs why and runs from the file as it is.
- **Downgrading after the rewrite:** stop the runner, restore `runner.yml.pre-snake-case`
  as `runner.yml`, and start the older runner. Edits made since the rewrite are lost.
  v0.18.0 and earlier refuse a snake_case file.
- Runner messages that name `runner.yml` keys use the new spelling, for example
  `cpu_millis 2000 requested, machine resource_ceilings allows 1000`. The API sees a
  changed rejection reason once and restarts that offer's backoff.
- **Breaking:** the per-project commands now name the project first, then the command:
  `hatchward project <slug|uuid> enable`, `disable`, `remove`, `secrets`,
  `secret set <name>` and `secret source <name>`. The old forms, such as
  `hatchward project enable billing`, are gone, and running one prints the new form to
  use instead. Update any scripts that call them. Every other flag works as before.
- `--project-id` and `--project-slug` are gone. Name the project as the item, by its
  slug or its UUID. A UUID still works offline.
- `hatchward project <slug|uuid> enable` always needs the project named. It still asks
  for a one-time code when this runner isn't a member yet.
- Every message that suggests one of these commands now prints the new form.
- A failed run's reason now says why, for example `agent exited with code 1: <detail>`,
  scrubbed of the run's secrets and cut to 500 bytes. The console quotes it under **The
  run failed.**
- A refusal for a manifest over `runner.yml`'s resource ceilings names the limit, both
  values, and what to change.
- `hatchward service install` on a Homebrew install says to run
  `brew services start hatchward` when it refuses the binary (`ESVC002`).
- The runner keeps its session challenges to 5 in any 15 minutes, so a challenge that
  keeps failing can't use up the budget the CLI shares.
- The console's time limit per ticket is entered and shown as hours, minutes and seconds.
- Links between console pages are real links, so Cmd-click, middle-click and Copy link
  work.

### Fixed

- A project's runners list now names the features that raised its head revision's
  minimum runner version (`head.minimumRunnerReasons`), so the console's runner readiness
  panel can say why that version is needed. The field is left out when no feature raised it.
- A workspace root or mount target containing a NUL byte is now refused. Before, the check
  passed it, so the path checked was not the path the kernel used.
- A newly enrolled runner now allows 2048 MiB of memory per assignment, up from 1024 MiB,
  so it accepts the tasks of a project made in the console with default settings (which
  asks for 2048 MiB). Existing `runner.yml` files (`~/.hatchward/runner.yml` by default)
  are unchanged: if a runner turns down every assignment because its resource ceilings
  are too low, raise `resource_ceilings.memory_mib` (`resourceCeilings.memoryMiB` in a file
  not yet rewritten) to 2048 at the top level and under each project, then restart the runner.
- A project on an agent image that runs no agent — `ghcr.io/hatchward/agent:base`, or an
  image built from it that never set its own command — no longer has every run reported
  as succeeded. The image's command is a shell alone, which exits at once, so the runner
  now fails the run before starting a container and says to choose an image that runs an
  agent, such as `ghcr.io/hatchward/agent:claude`. Publishing such an image was already
  refused; this covers revisions published before that, and operators' own images.
- One stale assignment id in a runner's heartbeat cancels only that assignment. Before,
  the service rejected the whole heartbeat, and the runner cancelled all its work.
- A runner drops a spooled event for a deleted project (`410 PROJECT_DELETED`) instead
  of retrying it while it takes no new work for any project.
- A GitHub Projects item URL longer than 2,000 characters is refused instead of being
  stored cut short.
- A disconnected runner's session no longer re-arms a 1 ms alarm after its grace ends.
- On iOS and Android, the console's theme control sets Light and Dark.
- The runner accepts a discovery response with a project incompatibility code it doesn't
  know, instead of refusing the whole response.
- A `runner.yml` reload can no longer be overwritten by an older copy when a connection
  starts at the same moment.
- Publishing a Notion or Mahfouz project starts its import at once, and the project page
  says an import is running instead of calling the tickets stale.
- A GitHub connection follows an organization rename.
- Enroll and project-enable rate limits send `Retry-After`.
- Enrollment code replays keep their projects, in order, after a project is deleted.
- A project purge waits for runner releases still pending.
- A project's execution status stays active while a ticket runs mid-import.
- Updating a runner's projects with 100 ids answers 400, not 500. The limit is 99.
- The console no longer says every runner must trust Hatchward's own image, leaves the
  status field unset on a board with no select column, opens the ticket preview's ticket
  in a new tab, and fixes paging and search on Work pages that failed to load.

<h2 id="v0.18.0">0.18.0</h2>

**Leave a project, reset a machine, and manage agent-image trust from the CLI.** No
runner has to enroll again. Restart the runner service after upgrading. A
`runtime.agentImages` tag glob no longer matches a `@sha256:` digest reference.

### Added

- `hatchward project remove <slug>` leaves a project for good. It takes the runner out of
  the project in the console, deletes the project's `runner.yml` entry, and deletes its
  secrets unless `--keep-secrets` is passed. It confirms on a terminal (`--yes` skips the
  question), works offline with `--project-id`, clears projects the runner is no longer a
  member of, and refuses while the running runner has an assignment for the project
  (new error code `ERUN006`). `project disable` now points at it.
- Runners trust Hatchward's own agent image, `ghcr.io/hatchward/agent:claude` and its
  `:claude-vX.Y.Z` releases, without a `runtime.agentImages` entry. `:base`, other tags and
  digest references still need one. `runtime.trustCatalogImages: false` turns this off.
- `hatchward reset` returns a machine to a never-enrolled state. It revokes the runner in
  the console, takes it out of every project, stops the boot service, and deletes the
  runner's identity, configuration, secrets, caches and log (`--keep-log` keeps the log).
  It confirms on a terminal (`--yes` skips the question) and refuses while assignments
  are reserved or running, unless `--force`. Revoking needs the hosted API's runner
  self-revocation. Against an API without it, reset leaves each project instead and
  says to revoke the runner in the console. A revoked runner's log line now points at
  `hatchward reset`.
- `hatchward enroll` starts an installed boot service once the machine is enrolled, unless a
  runner is already running. After `hatchward reset`, enrolling again brings the runner back
  with no `hatchward service install`.
- The runner reports the agent images it trusts (`agentImages` in its readiness
  capabilities), and follows each trust change without a restart, so the console can warn
  before dispatch. A policy longer than the protocol carries is left out. It reads
  `RUNNER_IMAGE_UNTRUSTED` in its idle report and names `hatchward image trust`. The
  hosted API accepts `agentImages` from this release; an older API refuses the whole
  readiness index.
- `hatchward image trust|untrust|list` manages the agent images a runner trusts, so nobody
  edits `runtime.agentImages` by hand. It refuses a malformed reference without writing,
  warns about a `*` pattern, and says whether the running runner has picked the change up.
- The console returns tasks to the queue from their rows, one at a time or ticked
  together, and docks the task pane beside the list from 1024px on the Work screen and
  a project's Work tab.

### Changed

- The runner holds `~/.hatchward/run/runner.lock` while it runs, and records each
  `runner.yml` it has picked up in `~/.hatchward/run/config-applied`, so `project remove`
  can wait for a running runner to stop taking a project's work. Restart the runner
  service after upgrading.
- A `runtime.agentImages` tag glob no longer matches a reference with a `@sha256:`
  digest, which Docker pulls by the digest alone, and an entry can't combine `@` and `*`.
  The runner refuses a manifest whose agent image isn't a well-formed reference.
- An untrusted image's refusal names the image and the command the runner's operator can
  run to trust it. A launch recovered after a restart keeps the reason it was refused.
- `runtime.agentImages` and `runtime.trustCatalogImages` apply without a restart. Each
  assignment uses the trust in force when the runner took it on, and a launch recovered
  after a restart uses the trust in force then.
- `~/.hatchward/run/config-applied` now records only a `runner.yml` the runner has applied,
  never one it rejected, and names the sections it applies live.
- The API derives each published revision's minimum runner version from the features its
  setup uses, at publish and at rollback. The console no longer chooses it. A publish
  request's `minimumRunnerVersion` is optional and ignored, and the API no longer answers
  `RUNNER_VERSION_UNSUPPORTED`. Revisions name the features that raised their minimum in
  a new `minimumRunnerReasons` field. Every feature needs runner API 0.1.0 today, so no
  runner loses work.

### Fixed

- Pressing Save draft in the project wizard right after an autosave no longer reports
  that the draft changed elsewhere.

<h2 id="v0.17.0">0.17.0</h2>

**Runners take work promptly, agent board actions work, and agent transcripts.** No
runner has to enroll again. `runner.yml` gains an optional per-project `transcripts`
field. Homebrew users restart the service after upgrading.

### Added

- Agent transcripts, opt-in on both sides. The runner streams a run's transcript as
  AG-UI events, with broker secrets scrubbed, when its `runner.yml` project entry sets
  `transcripts: true` and the project has turned transcripts on. The service stores
  transcripts encrypted (migrations `0038` and `0039`), and the console shows the
  opt-in, its disclosure and each runner's setting.

### Changed

- The action socket takes the service's `BoardActionRequestV1` and returns its
  `ProviderOperationReceiptV1`. The unused `AssignmentAction*` contracts are removed.

### Fixed

- Agent board actions from the action socket succeed. The runner and the service had
  validated different request shapes.
- The runner scrubs the run's secrets from agent-written board actions on every run,
  not only on runs that stream a transcript.
- The hosted scheduler no longer holds back a runner's accept while its alarm runs,
  no longer resets a full runner's dispatch back-off on each heartbeat, acknowledges a
  repeated accept, and no longer stalls a reconnect on a lock cycle.
- Mahfouz errors in the console name their cause.

<h2 id="v0.16.1">0.16.1</h2>

**A runner with an unfinished accept takes work again.** No runner has to enroll again,
and no `runner.yml` field changed. Homebrew users restart the service after upgrading.

### Fixed

- A runner replaying a launch whose accept got no answer no longer times out on every
  reconnect. The replay now runs after the runner starts reading the connection, so it
  receives its acknowledgment.
- A replayed launch the service no longer has is released with a log line, and a failed
  replay reconnects with back-off instead of being reported as a session renewal.

<h2 id="v0.16.0">0.16.0</h2>

**Runners get work again, a Runs tab for every project, and a runner log that explains
itself.** No runner has to enroll again, and no `runner.yml` field changed. Homebrew
users restart the service after upgrading.

### Added

- The console's project page gains a Runs tab, and each run opens on its own page at
  `/projects/<id>/runs/<runId>` with its lifecycle as AG-UI events. New routes list
  assignments and page a run's history (migration `0037`).
- The runner page shows a Host card with the runner's reported host facts.
- The runner log is timestamped and reports connections, session renewals, each
  project's readiness, Docker reachability, and each assignment from offer to finish.
- An idle runner reports every 15 minutes why no work arrives, read from the new
  runner-authenticated `GET /v1/runners/status`.

### Changed

- Runners refresh their host facts every 30 minutes.
- An expired session's socket closes with `4001`, and a revoked runner's challenge gets
  `403 RUNNER_REVOKED`.

### Fixed

- Offers reach runners again. Every fresh offer was refused because its expiry and the
  reservation's were computed on different clocks.
- One invalid host fact no longer rejects a runner's whole readiness index.
- The Homebrew service's PATH now finds `docker`.

<h2 id="v0.15.0">0.15.0</h2>

**A page for each runner, runners that report their host, and `hatchward logs`.** No
runner has to enroll again, and no `runner.yml` field changed.

### Added

- The console opens a runner on its own page at `/fleet/<runnerId>`, with real links
  from every place that names a runner, and a "not seen lately" warning after 3 minutes.
- `hatchward logs` prints or follows (`-f`) the runner's log (new error code `ESVC008`).
- Runners report host facts (OS, CPU, memory, disk, Docker or Podman, tool versions)
  on every connection, returned by the runners API as `host` (migration `0036`).

### Changed

- Runners refresh their version and capabilities on every connection, not only at
  enrollment.
- `hatchward project enable` defaults `--workspace-root` to the only alias in
  `runner.yml`.
- Integrations splits Task boards from Source code. Toasts sit at the top of the
  window and dismiss themselves.

### Fixed

- A reconnecting runner no longer uses up its challenge budget and gets HTTP 429. The
  API sends `Retry-After`, and the runner honours it and logs each retry.
- Heartbeats refresh a runner's `lastSeenAt`, so an idle runner no longer looks stale.
- Stopping a runner while it connects no longer exits with a lock error.
- The runner page shows a runner revoked or removed elsewhere instead of asking you to
  reload.

<h2 id="v0.14.1">0.14.1</h2>

**The ssh-agent broker image is built from public source.** No commands, flags, config
keys or `runner.yml` fields changed, and no runner has to enroll again.

### Changed

- The runner pins the ssh-agent broker image to
  `ghcr.io/hatchward/companion-ssh-agent:v0.2.0`, built from the public
  hatchward/companion repository. The broker's helper and the companion contract for
  custom broker authors moved there too.

<h2 id="v0.14.0">0.14.0</h2>

**Projects declare the secrets their agents need, and the values stay on the runner. A
runner joins a project only when a member adds it or with a one-time code, and GitHub
App repositories get per-assignment tokens.** No runner has to enroll again. Upgrade
runners to use declared secrets; they also need hatchward/agent v0.7.0 or newer, and the
GitHub App's new `contents: write` permission approved.

### Added

- Projects declare secrets in a new `secrets` section, delivered as a header on pinned
  hosts, through the built-in `ssh-agent` broker, or through a custom broker. Publish
  checks each rule (`SECRET_*` issue codes) and stores a binding digest per secret
  (migration `0028`). The console's setup gains a Secrets step. It never shows or
  accepts a value.
- The runner pins each delivery rule in `runner.yml` under `projects[].secrets` and
  refuses an assignment whose rule changed. The egress proxy swaps a declared secret's
  sentinel for its value only on the pinned hosts, on port 443.
- Broker secrets run in a hardened per-assignment companion container. The `ssh-agent`
  broker signs only for pinned hosts and host keys. A custom broker image must be listed
  in `runtime.companionImages`. The ssh-agent broker image is pinned (#592).
- `hatchward project enable` asks for the project's secrets, pins the rules, and writes
  each value at mode 0600. New: `hatchward project secrets` (with `--confirm` and
  `--check`) and `hatchward project secret set`.
- Secret managers: `hatchward provider add` (presets `bws`, `op`, `vault`, `doppler`,
  `infisical`, or a hand-written `exec`) and `hatchward project secret source`. The
  runner fetches the value fresh for each assignment and keeps it in memory.
- The runner reports readiness: projects turned on, secrets held, misconfigured files,
  failing sources, and features. Admission returns `RUNNER_SECRETS_MISSING` for a runner
  that can't meet the revision (migrations `0026`, `0029`, `0030`). The console shows
  "Runners need secrets" and "Secret manager failing".
- Per-assignment GitHub App repository tokens, scoped to the routed repository. The
  runner uses only the App token by default and falls back to `github_token` when GitHub
  refuses it. `projects[].github.mixedCredentials` allows both. Migration `0033`. The
  console shows "New permissions awaiting approval in GitHub" until `contents: write` is
  approved.
- One-time project codes: a member issues one for a project and a runner, and
  `hatchward project enable` redeems it. A refused code is `ERUN005` on the CLI and
  `PROJECT_ENABLE_CODE_INVALID` on the API. Migration `0035`.
- A project picks its runners: a Runners card on the project page, a Runners section in
  setup, and `GET`/`POST`/`DELETE /v1/projects/:projectId/runners`. Migration `0027`
  stores runner connection state.
- Projects can declare `services`, and `POST /v1/projects/{projectId}/services/import-compose`
  imports a docker-compose subset. No runner runs services yet: admission refuses them
  with `RUNNER_SERVICES_UNSUPPORTED`.

### Changed

- `hatchward enroll` no longer turns projects on by itself. It asks about each project,
  and `--code-stdin` prints the `project enable` commands instead. Existing `runner.yml`
  entries are untouched.
- `hatchward project disable` writes `disabled: true` and keeps the project's settings,
  and also takes the runner off the project. `enable` and `disable` reach a running
  runner within about 20 seconds.
- A runner from before this release refuses to start with `disabled: true`,
  `projects[].secrets`, `providers` or `source` in `runner.yml`. Remove them before
  downgrading.
- `PUT /v1/runners/:runnerId/memberships` takes `expectedProjectIds` and answers 409
  `MEMBERSHIPS_CHANGED` when the set has moved.
- Map tickets checks matched tickets only when asked. The console restyles to match
  hatchward.dev.

### Fixed

- `POST /v1/runners/enroll` counts only failed guesses against the address's rate limit,
  so a fleet behind one NAT can enroll.
- The runner no longer cuts off the end of a short channel stream.
- Channel helpers back off only after a failure, not after every short stream.
- Publish refuses a secret env name that `services.agentEnvironment` also sets.

<h2 id="v0.13.0">0.13.0</h2>

**A runner that takes no work says why, a runner can enroll into a project by its slug,
and the console links each task to its ticket.** Enrolling now enables the code's
projects, so no further step is needed. No runner has to enroll again.

### Added

- `hatchward service restart` restarts the runner through whichever supervisor runs it:
  Homebrew, launchd or systemd. It refuses with `ESVC006` when no boot service is
  installed and `ESVC007` when both hatchward's own and Homebrew's are.
- The runner writes a project discovery report to its log on every connect: one line for
  each project that can't run here and why. `hatchward project list` shows the same
  reasons under each project, and `--local` prints the old offline output.
- The runner logs every offer it turns down and sends the full reason. The scheduler
  withdraws the offer, backs that runner off for the revision (1, 2, 4, 8, then every 10
  minutes), and the console shows the runner's reason as `RUNNER_REJECTED_OFFER`.
- Tasks carry a `ticketUrl`, served by `GET /v1/tasks`. Home's Live dispatch and the Work
  task pane link to the ticket. Migration `0025` adds the column.
- Work and a project's Work tab page through older work, 25 rows at a time.
- The setup wizard's Review names each problem and the step that fixes it, instead of a
  JSON path. The Repository step warns about a repository no healthy GitHub connection
  can reach and offers a repair.
- A project's Danger zone moves to a new Settings tab.

- `POST /v1/runners/enrollment-codes` accepts `projectSlugs` as an alternative to
  `projectIds`, never both. The slugs are resolved within the account and the response
  still returns `projectIds`. A slug that does not resolve gets the same
  `PROJECT_ACCESS_DENIED` as an id that is refused.
- `hatchward project enable` and `disable` take `--project-id <uuid>` or
  `--project-slug <slug>`. `--project-id` and the positional UUID still work offline;
  `--project-slug` asks the hosted API for the UUID.
- `hatchward project list` shows a SLUG column, with `-` where the API sends no slug.
- `GET /v1/runners/projects?include=slug` adds each project's `slug`. Without the
  parameter the response is unchanged, so released runners decode it as before.
- `hatchward enroll` (and first-run `hatchward`) enables every project the code was
  issued for in `runner.yml`, under a workspace folder it asks for (default
  `<runner home>/workspaces`, created if missing) as the alias `workspaces`. `--path`
  names the folder and skips the question; `--code-stdin` without `--path` uses the
  default. The folder is checked before the code is redeemed. If the projects cannot be
  fetched, enrollment still succeeds and says how to enable them by hand.

### Changed

- An enrollment-code request names at most 99 projects, down from 100. A request with
  100 failed with a 500, because D1 binds at most 100 parameters per query and the
  account id is one of them; it is now refused with `INVALID_REQUEST`.
- `GET /v1/runners/projects` no longer lists a deleted project. Its membership row
  outlives the delete, so released runners saw it, archived, until the purge.
- The project page, Plan & billing, Work, Integrations and the setup wizard use one
  shared card layout. The Projects list drops its View details drawer.

### Fixed

- `hatchward service status` recognises a runner started with `brew services`, instead
  of reporting `boot service: not installed`.
- `hatchward project enable` suggests `--path` when `--workspace-root` is given a
  directory.
- A chosen repository moves off a broken GitHub connection when a healthy organization
  lists it, so publish no longer fails.
- The project header's status chip lines up with its buttons.

<h2 id="v0.12.1">0.12.1</h2>

**Runners can take work for projects published through the console again.** No commands,
flags, config keys or `runner.yml` fields changed, and no runner has to enroll again.

### Fixed

- A project's minimum runner version is matched against a separate runner API version
  (`0.1.0`), which runners report at enrollment, instead of their release version. Every
  console-published project asked for 2.0.0, so no released runner could take its work.
  Runners from 0.12.0 and earlier are recorded as `0.1.0` and need no upgrade. Migration
  `0024` moves stored minimums to `0.1.0`.
- A deleted project no longer holds runner capacity forever: the runner's session
  abandons the project's reservations, cancels the work and frees the capacity.
- The setup wizard's Repositories step no longer lists revoked GitHub connections.

<h2 id="v0.12.0">0.12.0</h2>

**A project can route tickets across several repositories, a Mahfouz database can be a
board, and the console is redesigned.** The runner can clone the routed repository. No
commands, flags, config keys or `runner.yml` fields changed.

### Added

- Projects with several repositories: each ticket runs against the repository its routing
  rule names, or the project's default. Container runners clone it into an empty
  `/workspace`. A runner enrolled before 0.12.0 must be revoked and enrolled again to
  take this work.
- Agents & routing edits a list of routing rules, the Repositories step chooses up to 32
  repositories, and a project's Overview lists them.
- Mahfouz as a board provider: connect over OAuth, sync by polling, and write back
  comments, transitions, assignees, labels and content.
- Projects can be archived and permanently deleted from the console. A deleted project's
  slug is free at once, and a sweep purges its data afterwards.
- The project page can enroll a runner.
- Runner labels, which projects can require, and an agent catalog naming
  `ghcr.io/hatchward/agent`.
- Connections report required and missing permissions, and the sign-in code response says
  when the code expires.

### Changed

- The console is rebuilt on a new design: shell, setup wizard, projects, Fleet, Home and
  Work, Integrations, sign-in and billing.
- The setup wizard has separate Board and Repository steps. Map tickets opens with a live
  ticket preview and one "Pick up tickets in" control for every board.
- `DELETE /v1/projects/:projectId` deletes the project permanently instead of archiving
  it.
- Tickets on Notion and Mahfouz boards can start while a scan is in progress, once the
  scan has seen them.
- Console requests time out after 60 seconds, or 150 for calls that wait on a board
  provider.
- hatchward.dev's error reference, license and install script are published from
  `etc/site/` in this repository.
- Dependencies: `golang.org/x/term` 0.48.0, `modernc.org/sqlite` 1.62.0.

### Fixed

- Generating a runner enrollment code in production. The runner audience now comes from
  `HATCHWARD_API_ORIGIN`.
- A revoked GitHub connection can be reconnected.
- A wrong GitHub App ID is reported as Hatchward's fault, not as a connection to
  reconnect.
- Turning on Slack alerts no longer stops a project from being published.
- Publishing, rolling back or saving a draft no longer brings an archived project back.
- Mahfouz connects in production, and its board picker waits out a vault that is still
  being prepared.
- Enrollment, runner membership and revoke failures say what went wrong.

### Removed

- The staging environment. Production is the only deployed environment.
- `docs/` from this repository. hatchward.dev is served from `hatchward/docs`.
- `HATCHWARD_RUNNER_API_AUDIENCE`.

<h2 id="v0.11.0">0.11.0</h2>

**Operators can grant an account a complimentary plan, and queue health is measured with
heartbeats.** The CLI's behaviour is unchanged since 0.10.0.

### Added

- Complimentary plans: grants stored in `complimentary_grants` outrank the Stripe
  subscription wherever entitlement is decided.
- An operator API at `/v1/admin/complimentary-grants` to grant, revoke and list them,
  authenticated with `HATCHWARD_ADMIN_TOKEN_V1`.
- Plan & billing shows a complimentary plan, its end date, and no checkout.
- Queue heartbeats, with Datadog monitors for lag and unconsumed queues.

### Changed

- The API Worker no longer holds a Cloudflare API token.
- `CONTROL_DB` migrations are append-only, and the database is never dropped.
- The console's Expo dependency check runs offline against `bun.lock`.

### Fixed

- The Datadog Terraform key's documented scopes include `logs_read_data`.

<h2 id="v0.10.0">0.10.0</h2>

**Billing works on production, and the control plane's telemetry is in Datadog.** The
CLI's behaviour is unchanged since 0.9.1.

### Added

- `ops/terraform/plans.yaml` defines the plans, and Terraform applies the Stripe catalog
  in each environment.
- The API Worker's logs reach Datadog through Logpush, with monitors and dashboards
  managed in Terraform.
- Google Workspace DKIM for `hatchward.dev`.

### Changed

- Cloudflare Terraform state is split into per-environment workspaces.
- Staging deploys only when run by hand, not on every push to `develop`.
- Plans are listed cheapest first.

### Fixed

- Sign in with GitHub on production: the deploy syncs the OAuth App's secrets from
  Bitwarden, along with the GitHub App's and Stripe's.
- Plan Checkout on production: restricted `rk_` Stripe keys are accepted, and plan
  Products carry the tax code that Stripe Managed Payments requires.

<h2 id="v0.9.1">0.9.1</h2>

**The Homebrew formula and install docs use the `hatchward/homebrew-tap` name.** The CLI's
behaviour is unchanged since 0.9.0.

### Changed

- The formula downloads from `hatchward/homebrew-tap`, and the docs install from
  `hatchward/tap`. Existing `influpert/tap` taps keep working through GitHub's redirect.
- The Go module path is `github.com/hatchward/core/src/cli`.
- `hatchward.dev` DNS: the Google Workspace mail records and the DMARC policy are managed
  in Terraform, and DMARC is now `p=quarantine` with relaxed alignment and aggregate
  reports.

<h2 id="v0.9.0">0.9.0</h2>

**First signed and notarized macOS build, and the first release cut automatically on
merge to `main`.** The CLI's behaviour is unchanged since 0.8.0. 0.8.0 never reached the
Homebrew tap, so Homebrew users move from 0.7.0 straight to 0.9.0.

### Changed

- macOS binaries are codesigned and notarized; a release fails rather than ship them
  unsigned.
- A merge to `main` that adds a new `.github/releases/v<semver>.md` tags and publishes the
  release (`release-on-main.yml`).
- Hosted configuration owned by Hatchward is prefixed `HATCHWARD_`, and the API Worker's
  runtime secrets sync from Bitwarden on deploy.

<h2 id="v0.8.0">0.8.0</h2>

**First release from `hatchward/core`.** The repository moved from `influpert/hatchward`
and the tap from `influpert/homebrew-tap` to `hatchward/homebrew-tap`; old URLs redirect.
The CLI's behaviour is unchanged since 0.7.0.

### Changed

- Dependencies: `modernc.org/sqlite` 1.61.1, `golang.org/x/sys` 0.49.0,
  `golang.org/x/term` 0.47.0.
- Task contracts accept optional `waitingReason` and `attentionReason` fields, which the
  CLI does not use yet.
- `bin/release` and `release.yml` target `hatchward/core` and `hatchward/homebrew-tap`.

<h2 id="v0.7.0">0.7.0</h2>

**Hard cutover to the hosted runner.** Bare `hatchward` is now the whole operator loop:
enroll this machine to a hosted project with a one-time code, then run it. The
self-hosted product — the local `init` wizard, offline licensing, the embedded
control-plane server, leader election, and the local scheduler — is gone; see Removed
below. This release also promotes the current hosted platform and portable runner
changes from `develop` to `main` as a coordinated upgrade.

### Added

- Native macOS execution through Docker Desktop and contract-3 images, with
  bounded transport, enforced filesystem quotas, and completion/failure cleanup.
- Runner-hosted credential-injecting TLS proxy with per-assignment trust and
  hostname/private-address enforcement; real credentials never enter containers.
- Hosted Notion/GitHub Projects integration, unified email-code authentication,
  updated project/provider/billing console flows, catalog prices, Stripe plan
  infrastructure, and local seed/reset tooling.
- Coordinated `/v1/runners` API routes and API-origin configuration. Upgrade the
  hosted API and runner together; use the matching contract-3 agent image.

### Removed

- **The `hatchward init` wizard and its terminal frame** (`internal/tui`). Nothing in the
  surviving CLI writes `node.yml`/`config.yml`; a project is selected with
  `hatchward project enable`.
- **HW1 offline licensing** — Roughtime/signed-time floors, key ceremonies, and the
  `hatchward-sign`/`hatchward-timed` binaries. The CLI carries no license gate and no
  license state; a hosted project's entitlement lives in the control plane, not on the
  runner's disk.
- **The embedded control-plane server** (`hatchward controlplane serve`), leader
  election, the three `CoordinatorDriver` coordination modes, and the local
  scheduler/worker/ledger/audit stack that backed them. Coordination is the hosted
  control plane's job now.
- **`hatchward doctor` and `hatchward config`.** Hosted-runner equivalents are a
  follow-up; `hatchward` reports enrollment and project state on its own output today.
- **Every board/registry/logging driver** (GitHub, Notion, Slack, the local mock and
  file drivers) and the `hatchward agent`/`board`/`ask`/`page`/`release`/`fleet`/
  `dashboard`/`status`/`drain`/`pause`/`resume`/`logs`/`ledger`/`notify` command
  families that used them.
- **The Hatchward release signature, detached-key verification, and the
  control-plane Docker image.** All of `etc/keys/` (license, time, roughtime, and
  release anchors), `hatchward-sign`, `bin/verify-release-key`, the `Dockerfile`,
  and the `image` job in `release.yml` are gone. Releases are checksum-only now
  (`SHA256SUMS`, verified with `sha256sum -c`); Homebrew, Apple codesign/notarize,
  and Windows Authenticode are unaffected. This is a security regression on the
  Linux `curl | sh` path. `SHA256SUMS` is fetched
  from the same GitHub release as the tarball, so the checksum proves the two are
  self-consistent, not who produced either — `hatchward.dev`'s DNS is now the sole
  trust boundary for that install path (see
  architecture.md). Replacing this with
  `actions/attest-build-provenance` is a separate follow-up, not part of this PR.

### Changed

- **The `runner` command group is gone.** `runner run` is now the root: bare
  `hatchward` runs an enrolled machine, or joins one that isn't enrolled yet.
  `runner service` is now the top-level `service` group
  (`install`/`status`/`uninstall`); the installed boot-service unit invokes
  `hatchward --config <runner.yml>` directly.
- **`hatchward project enable` gained `--path <dir>`**, so a project can be enabled
  without hand-editing `runner.yml` first.

<h2 id="v0.6.0">0.6.0 (2026-08-17)</h2>

### Added
- `hatchward dashboard` — an interactive terminal view of the whole fleet: a persistent
  node list plus a reactive detail pane (live worker table + log tail locally, a
  read-only heartbeat mirror for a remote node)
- `hatchward fleet start/stop/status/install/uninstall` — run `hatchward run` in the
  background and install it as a boot service (launchd/systemd `--user`) that survives a
  reboot and restarts on crash
- `agent.role_agents` — a fleet role can resolve to an external agent invoked by name,
  not just a local `<role>.md` playbook file

### Changed
- `notify.driver`/`notify.target` moved from `node.yml` to `config.yml` — hard cutover,
  no back-compat shim
- Slack alerting and the local audit log unified into one `LogDriver` mechanism and one
  `config.yml` `logging:` list; `notify:` is gone in favor of `logging:` — hard cutover

### Fixed
- `hatchward init` refuses to write `config.yml` when a routed agent has no matching
  role file, instead of failing at `hatchward run` time
- The `init` wizard no longer asks for `agent.repo`/`agent.base_branch` under isolation
  modes that never use them
- `hatchward drain` and `registry list`/`upsert` no longer fail under leaderless
  coordination by opening `registry.fleet` unconditionally; drain no longer wipes
  `Role` or reports an empty build version

<h2 id="v0.5.1">0.5.1 (2026-08-17)</h2>

### Fixed
- `status`, `pause`, `drain`, `board`, `release`, `logs`, `notify`, `page`, `registry`,
  and `resume` now load `.env` before running; a secret written only to `~/.env` was
  previously invisible to all ten
- `agent.roles_dir` can now point outside the project checkout, via an absolute or
  `~`-prefixed path, matching `repo.path`'s existing override support
- Seven ordering and coverage gaps in the `hatchward init` wizard, including a new
  **Agent fleet** stage for isolation mode, capacity limits, and `roles_dir`

<h2 id="v0.5.0">0.5.0 (2026-08-16)</h2>

### Added
- A control plane started automatically by `hatchward init`, with `controlplane
  start/stop/status` verbs and `cp install` to survive a reboot (launchd on macOS,
  systemd `--user` on Linux), plus a Homebrew service block
- `hatchward ask` — a worker can park a task on a question for a human instead of
  guessing or burning an attempt; the answer is delivered automatically on the worker's
  next spawn, authenticated by a per-spawn token and fenced before it reaches the agent
- Board comment reading (`CommentReader`) across all four board drivers, and a `doctor`
  probe that verifies the token can actually read a reply, not just post a question
- A `github` board driver (GitHub Projects v2) and a release log over GitHub Releases

### Fixed
- Starter pipeline routing ignored the operator's actual status field name, silently
  matching no ticket on a board with a differently named column
- Attempt-capping and claim renewal were silent no-ops for every host-isolated worker
- A Notion-backed fleet instance dropped out of liveness after roughly eight finished
  worker runs; property and comment writes over Notion's per-run and per-page read
  limits are now bounded or refused instead of silently truncated on the next read
- `init`'s setup preamble and next-steps text assumed Notion and Slack regardless of the
  driver actually chosen
- `hatchward-timed` now refuses to start on a signing-key/id mismatch instead of
  silently mislabeling every response it signs
- Three licence-enforcement bugs: unbounded `issued_at`/`expires_at` could wrap
  `Remaining()` positive past ~292 years out, installing a new licence falsely reported
  the state file as tampered, and `license install` didn't warn when a
  higher-precedence environment variable would silently override it
- Pasting, escape sequences, and long values in the `init` setup frame — see Security
  below, several of these are also security fixes

### Security
- A forward-dated licence could permanently brick a machine's trust state, expiring
  every other licence on it with no recovery short of hand-deleting state files
- A key meant only for the always-online time server could be reused as the offline
  entitlement-signing key; keys are now rejected if the same material appears under two
  kinds
- A signing key can now be capped in what it's allowed to grant — mechanism only, no
  issued key uses it yet
- Signed-time verification could not run at all in any released binary through
  v0.3.1 — no time keys were ever embedded; CI now hard-fails a build with an empty
  anchor set
- A pasted credential could be written to `.resume/init-*.json` in plaintext and kept
  for 14 days, via a control-byte paste bug; a related bug let stray type-ahead leak
  onto a visible prompt
- The control-plane server was hardened ahead of being made default-on: request
  timeouts, a 64 KiB body cap, no error detail on the unauthenticated health route, and
  its database files narrowed to the owner
- Board comments are fenced (`internal/untrusted.Fence`) before reaching a worker's
  prompt, and the question a reply answers is authenticated by a per-spawn token rather
  than merely pattern-matched

### Changed
- A cleartext `base_url` is now refused and blocks startup. **May require action:** an
  existing driver pointed at a cleartext internal host or proxy will fail `doctor`
  fatally on its next restart
- Secret prompts show a fixed-width masked preview instead of nothing, so a silent
  paste failure is visible
- `controlplane serve` no longer needs an environment variable when a per-project token
  row exists

<h2 id="v0.3.1">0.3.1 (2026-08-11)</h2>

### Fixed
- The release workflow's `distribute` (Homebrew tap) and `image` (container) jobs were
  silently **skipped**, not failed, on every release once any earlier job in the chain
  skipped — GitHub Actions propagates a skip through an implicit `success()` check that
  a plain `if:` boolean doesn't suppress. `ghcr.io/influpert/hatchward:latest` had been
  stuck on v0.1.1 since v0.2.0, and the Homebrew tap had never received a formula at all
- The release workflow resolved secrets by project id, so `HOMEBREW_TAP_TOKEN` — filed
  in a different Bitwarden project than the one queried — was invisible and treated as
  unset; `distribute` quietly skipped with a green build. Secrets are now resolved by
  name across every project the CI token can read, and the tap token is now required
  rather than optional
- `init`: the pre-write review table could list secrets that the write would then
  silently drop; abandoned `.resume` answer files could survive a refused run; the
  resume sweep could be tricked into following a symlinked `.resume` and deleting
  through it; a connection probe's "already tested" state didn't invalidate when the
  operator went back and changed the answer it tested

### Security
- `bin/brew-formula` interpolated the release tag into a `sed` expression unescaped; a
  crafted tag could rewrite the generated formula's download host and pin an
  attacker-chosen checksum. Tag names are now allow-listed

<h2 id="v0.3.0">0.3.0 (2026-08-10)</h2>

### Added
- `hatchward init`'s setup wizard gained navigation: `back` to the previous or current
  stage, and a review hub that can jump directly to any stage and walks its dependents
  forward
- `init` can now resume an interrupted run from saved answers; credentials are
  deliberately never persisted to the resume file
- `init` now renders in a full-screen terminal frame (bubbletea v2) instead of
  scrolling line-by-line prompts
- A Homebrew tap (`influpert/tap`) plus a verified `install.sh` one-liner that
  checksum- and signature-verifies the download — works around macOS Gatekeeper
  silently killing browser-downloaded tarballs

### Fixed
- The `local` board/registry driver could create the instance home, lock files, and
  `state/` directories on disk before the operator confirmed the wizard's final write
  step, contradicting init's "nothing is written until you confirm" guarantee
- Error `EPOL003`'s published remediation text pointed at an internal-only doc; now
  points at the public `docs/multi-instance.md`

<h2 id="v0.2.0">0.2.0 (2026-08-08)</h2>

103 commits since v0.1.1; grouped by theme below.

### Added
- Content-publishing surface: `hatchward page create`/`page append` to publish
  Markdown as native Notion pages, `release create`/`release sync` for a release log
  (imports GitHub Releases), and generic `board next`/`board search` query verbs
- License-key enforcement, checked against a cryptographically verified time floor
  (Roughtime primary, HTTPS signed-time fallback) rather than the machine clock, so
  winding the clock back cannot extend a license
- Structured, stable error codes on every user-facing error, with generated reference
  docs (`docs/errors.md`)
- `hatchward init` interactive setup wizard, replacing hand-typed placeholder YAML with
  an eight-stage guided flow that reads menu options back from the board itself where
  possible
- `local` board and registry driver — a Markdown-file-backed board and fleet registry
  for running hatchward without a Notion workspace
- Board config reworked: split by owner into `node.yml` (per-machine) and `config.yml`
  (project, including the whole board); `board:` gained `filters`, an ordered
  `pipeline` replacing an implicit status column, a `started` verb, and
  `cache_ttl_seconds`
- Project docs published as the public hatchward.dev site

### Changed
- License changed from MIT to a proprietary license naming Influpert LLC as licensor,
  ahead of shipping license-key enforcement
- License and release signing key ceremonies run for real; released binaries now embed
  genuine trust anchors instead of empty placeholder directories

<h2 id="v0.1.1">0.1.1 (2026-07-26)</h2>

### Fixed
- Running `hatchward init` with no arguments printed cobra's generic
  `accepts 1 arg(s), received 0`; now names the missing argument and shows an example
- A brand-new `hatchward init` always failed with "doctor reported a fatal failure",
  because the freshly scaffolded template's placeholder values trip doctor's checks by
  design — init now recognizes that expected setup-pending state and succeeds with a
  "next steps" guidance block instead of exiting non-zero

<h2 id="v0.1.0">0.1.0 (2026-07-26)</h2>

First tagged release. Hatchward is a multi-instance agent-fleet orchestrator: it runs a
fleet of AI coding agents against a shared kanban board, vendor-neutral by construction,
with no long-running "manager LLM" — orchestration is a deterministic Go scheduler.

### Added
- Core orchestrator: deterministic scheduler (`hatchward run`), board-driven task
  assignment, and two pluggable coordination modes — leaderless via an embedded-DB
  control plane enforcing single assignment by compare-and-swap, and leaderful via
  best-effort bully election over the registry driver
- `hatchward agent` fleet command group (`start stop list logs watch shell prune doctor
  config provision run`), the Go port of the project's original bash worker-spawning
  tooling
- Operator CLI: `init`, `doctor`, `status`, `board`, `ledger`, `notify`,
  `pause`/`resume`, `drain`, `logs`
- Notion driver (board + registry), Slack driver (notify), and a local driver (logging)
- Safety rails: fleet-wide pause/resume kill switch, per-task attempt caps, per-role
  spawn cooldowns, orphan-assignment reclamation, and a full structured audit trail
- Platform support: macOS (arm64/x86_64) and Linux (x86_64); POSIX-only runtime,
  Windows unsupported
{% endraw %}
