# Changelog

All notable changes to this project will be documented in this file.

## [2.5.0] - 2026-12-15

### Changed

- Ailloy 5.0.1. `rigg ai config` asks plain questions, one line at a time, instead of opening a
  full-screen dashboard
- Minimum supported Rust version is 1.89 (was 1.88), as Ailloy requires

## [2.4.0] - 2026-10-08

### Changed

- **XDG paths on macOS too:** the update-check cache now lives in `$XDG_CACHE_HOME/rigg` (default
  `~/.cache/rigg`) on macOS as well as Linux, the same layout as Ailloy and every MKLab tool;
  `$XDG_*` variables count only when they are absolute paths. Windows keeps `%LOCALAPPDATA%`.
  The new `rigg_core::paths` module is the single place that decides (config and cache). No
  migration: the old `~/Library/Caches/rigg` file is simply no longer read (it only held the
  last update check) and can be deleted.

## [2.3.1] - 2026-10-07

### Changed

- **YAML library:** `serde_yaml_ng` replaced by `serde_norway` 0.9, the maintained drop-in fork of
  the deprecated `serde_yaml`, now used across all MKLab tools. No format change and no migration:
  a new golden test pins the exact bytes rigg writes for `rigg.yaml`, captured on the old library
  and passing unchanged on the new one.
- `ailloy` 3.0.1 (it moved to `serde_norway` too), so a single YAML stack is left in the build:
  the deprecated `serde_yaml` and `unsafe-libyaml` are gone from the dependency tree.
- **No more em-dashes:** the docs, CHANGELOG, CLI help, error and status messages, code comments
  and tests are free of em-dashes. Wording in a few messages changed accordingly (for example
  `Access denied (403 Forbidden): <service>. <Azure's message>`), and "none" cells in the generated
  reference tables now read `n/a`. The header comment `rigg init` writes into `rigg.yaml` (and
  that `rigg env` edits regenerate) now ends ``(see `rigg new project`).``; nothing else in the
  file changes.

### CI

- The Check job fails on any em-dash in the repository (`git grep -nIP '\x{2014}'`).
- All workflows already run on `ubuntu-latest`; no runner pins to remove.

## [2.3.0] - 2026-10-07

### Changed

- `ailloy` upgraded 2.2 to 3.0 (the AI hub's new major, which adds the `eval` capability and the
  `typesafe` provider). rigg only uses chat, so its AI features behave as before; `rigg ai config`
  and `rigg ai status` still list only the chat capability, not `eval`. No source changes were
  needed: rigg has no exhaustive matches on ailloy's enums.
- **Shared AI config:** once any ailloy 3 tool writes a `typesafe` node, the `eval` capability or a
  `defaults.eval` entry to `~/.config/ailloy/config.yaml`, tools built on ailloy 2.x (including
  rigg 2.2 and earlier) can no longer read that file. Upgrade every tool sharing the config together.
- `rmcp` requirement bumped 3.4 to 3.5 (3.5.1), plus a `cargo update` refresh of transitive
  dependencies (tokio 1.53.2, termimad 0.35.5, thiserror 2.0.21 and others). No behaviour changes.
- `rigg-client` keeps lockstep versioning: its public API (`ai::generate_text`,
  `generate_text_with_limit`, `is_configured`) exposes no ailloy types, so the ailloy major is not
  a breaking change for it.
- MSRV stays at Rust 1.88 (the highest `rust-version` among direct dependencies, `ailloy` 3.0 and
  `rmcp` 3.5).

### CI

- `ci.yml` and `release.yml` already match the template (auditable binaries, per-target CycloneDX
  SBOMs, Node 24 action majors); no workflow changes were needed.

## [2.2.0] - 2026-09-22

### Changed

- `reqwest` upgraded 0.12 → 0.13: the `rustls-tls-native-roots` feature is renamed `rustls`, and
  moves to `rustls-platform-verifier` (validates against the live OS trust store instead of a
  bundled CA list) with `aws-lc-rs` as the crypto provider (was `ring`). No API or behavior change
  for rigg's own surface.
- `ailloy` dependency requirement bumped 2.1 → 2.2 in lockstep with the reqwest upgrade, so both
  crates resolve to the same reqwest/TLS stack instead of pulling in both `aws-lc-rs` and `ring`.
- Building from source on Windows now needs [NASM](https://www.nasm.us/) and
  [CMake](https://cmake.org/) on `PATH` to compile `aws-lc-rs`'s optimized assembly routines; macOS
  and Linux need nothing extra. `cargo binstall` and Homebrew are unaffected (pre-built binaries).
  The release workflow's Windows build installs NASM via `ilammy/setup-nasm@v1`.

## [2.1.1] - 2026-09-22

### Changed

- Dependencies refreshed to current versions: `ailloy` 2.1.2 (lockfile-only
  patch of the AI hub, no API change) plus 15 transitive patch bumps. Every
  root dependency's version requirement already covered the latest release,
  so this is a lockfile-only refresh: no manifest changes, no behaviour
  changes. MSRV stays at Rust 1.88. `cargo audit` reports no advisories.

### Docs

- Filled in gaps between the release skill and the current template: a note
  to re-run clippy after `cargo fmt` fixes formatting, an INSTALL.md review
  step, and fuller post-release verification (archive/SBOM count, crates.io,
  Homebrew formula). `ci.yml` and `release.yml` already matched the template
  (action majors, per-target SBOMs): no workflow changes were needed.

## [2.1.0] - 2026-09-16

### Changed

- Dependencies refreshed to current versions: `ailloy` 2.1.1 (lockfile-only
  patch of the AI hub, no API change), `rmcp` 3.4 (was 3.2; the MCP server
  now builds its `ServerConfig` instead of the deprecated `ServerInfo` alias)
  and `shlex` 2 (was 1; only the deprecated quoting helpers were removed, and
  `rigg dev docs-check` uses `split` alone). MSRV stays at Rust 1.88, which
  `rmcp` and `ailloy` both require. No behaviour changes.

### Docs

- README gained a "Releasing" section pointing at the release skill, the
  release workflow and the per-target SBOMs shipped with every GitHub Release.

## [2.0.1] - 2026-09-11

### Docs

- Readability pass over every user-facing page. Tutorials open with an
  at-a-glance table (time, cost, what you need, what you get) and follow one
  fixed shape per step: intent, command, trimmed output, why it matters;
  long asides became callouts or links. Reference pages gained a contents
  list, short table cells with the explanations moved into prose under the
  table, and error messages in their own blocks. README, CONCEPTS, MCP and
  the narrative page were rewrapped into short paragraphs with bold
  lead-ins. No command, flag, output or claim changed; the docs guards and
  `rigg dev docs-check` stay green.

## [2.0.0] - 2026-09-10

rigg 2.0 narrows to the Agentic RAG stack it does best (Microsoft Foundry
agents grounded on Azure AI Search, fed from Azure Blob Storage, enriched by
Azure Functions) and rebuilds environments, promotion and authentication
around that. No compatibility with 1.x workspaces.

### Changed (breaking)

- **Blob Storage is the only data source** (`azureblob`, `adlsgen2`). Cosmos
  DB, Azure SQL, OneLake, SharePoint, MySQL, Table and Files support is removed,
  including the Cosmos client and the `cosmos-sql-patterns` sample.
- **Every Azure API version now lives in the registry provider table** and is
  the newest available: Search data plane 2026-04-01 / 2026-08-01-preview,
  Microsoft.CognitiveServices 2026-05-01 (the newest version Azure registers
  for project connections; 2026-07-01 changed nothing rigg uses and is
  tracked as a documented hold by `rigg dev api-check`), Microsoft.Search
  2025-05-01, Microsoft.Storage 2026-06-01, Microsoft.Web 2026-07-15. Search
  list operations follow `@odata.nextLink`. Knowledge-base MCP endpoints are
  written in the documented `knowledgebases/<kb>/mcp?api-version=2026-08-01-preview`
  form.
- Storage account `listKeys` is no longer called anywhere.
- **The protected-environment gate now exits 6, not 2.** A mutation against
  `policy: { protected: true }` with no confirmation prints a `needs-input`
  document naming the `confirm.protected.<env>` question instead of failing
  as a usage error. `--confirm-env <env>` still works (it answers that
  question); a *wrong* `--confirm-env` value remains a usage error (exit 2).
- **`--output json` implies non-interactive**, and interactive mode now
  additionally requires stdin to be a TTY (stdout alone is not enough).
  Either way an unanswered question becomes a `needs-input` document plus
  exit 6 rather than a prompt nobody can see.
- **`push` and `delete` prose goes to stderr under `--output json`** (the
  plan, the target banner, progress), so stdout carries only JSON documents.
  `rigg az` commands print their target banner in every output mode, on
  stderr in json mode, where json mode previously suppressed it.
- **New environment variable `RIGG_NON_INTERACTIVE`**: set it to `1` (any
  non-empty value other than `0`/`false`) to force non-interactive behaviour
  on a terminal, equivalent to `--non-interactive`.
- **One Search service and one Foundry account/project per environment.**
  The 1.x multi-connection lists (`ConnectionList`) are removed; two Search
  services are now two environments, not one environment with a list.
- **`project.yaml` no longer pins connections.** The `search-connection`/
  `foundry-connection` fields are gone: a project's environment is chosen by
  `-e/--env`, not recorded per project.
- **`defaults.identity` is removed from `rigg.yaml`**, replaced by `identity`
  bindings in an environment's `dependencies:`.
- **Protected environments are strict about bindings by default.**
  `policy.strict-bindings` defaults to the value of `protected`, so in a
  protected environment an infrastructure reference that no binding covers
  (`Unbound`, or an unmatched external `api` URL) fails `validate` *and*
  `push` with exit 3 instead of warning. Set `strict-bindings: false`
  explicitly to keep the old warning-only behaviour there.
- **A leaked infrastructure reference is an error even with no
  `dependencies` declared.** An environment's `search` service and `foundry`
  account are bindings in their own right, so a file that points at another
  environment's service or account is a leak, always an error, in every
  environment, whether or not anything is declared under `dependencies:`.
  `push` runs the same classification as a preflight and refuses before any
  mutation.
- **`RIGG_ACCESS_TOKEN` is now honoured for every audience**, not just the
  Search and Foundry data planes: one static token covers ARM (binding
  resolution, discovery, RBAC reads), Cognitive Services, Key Vault,
  Microsoft Graph and the `rigg az` commands (intended for CI and tests).
- **Service-principal environment variables mint their own tokens.**
  `AZURE_CLIENT_ID` and `AZURE_TENANT_ID` plus either `AZURE_CLIENT_SECRET`
  or `AZURE_FEDERATED_TOKEN_FILE` (OIDC) now go straight to Entra ID's
  `oauth2/v2.0/token` endpoint per audience: the Azure CLI no longer has to
  be installed in CI. Tokens are cached for five minutes per
  `(tenant, audience)`; the Azure CLI login remains the fallback, and an
  environment naming a `tenant` you are not signed in to says so and prints
  the `az login --tenant <t>` that fixes it.
- **`rigg.yaml` environments gain `tenant`, `subscription`, `dependencies`,
  and `policy.strict-bindings`.** `tenant`/`subscription` scope ARM discovery
  and token acquisition (optional; default is the Azure CLI's tenant and
  every subscription visible in it); `strict-bindings` defaults to the value
  of `protected`.
- **`rigg promote` no longer pins fields by kind.** The 1.x
  `registry::env_pinned`/`env_pinned_extra` merge engine is gone; resources
  new in the target are **translated**, not copied verbatim, using the same
  infrastructure- and sibling-translation rules as existing resources.
  `x-rigg-pin` remains the per-file escape hatch for anything that still
  needs to be kept from the target.
- **The Storage Blob Data Reader role GUID is corrected.** In 1.x the
  constant labelled "Storage Blob Data Reader" carried the GUID of Storage
  Blob Data **Contributor** (`ba92f5b4-…`), so every blob data source
  `rigg auth doctor --fix` repaired was granted *write* access to the storage
  account. Reader is `2a2b9908-6ea1-4ae2-8e65-a410df84e7d1`, and that is what
  rigg now recommends and grants for a read-only blob connection
  (Contributor is still used where it is genuinely needed: a knowledge
  source's `assetStore` and a skillset's knowledge store). **If you ran 1.x's
  `--fix`, you have an over-broad assignment to clean up**: `rigg auth roles
  list -e <env>` shows the assignments rigg created, `rigg auth roles remove
  -e <env>` removes them, and `rigg auth doctor -e <env> --fix` then grants
  Reader instead.
- **`rigg auth doctor`'s exit code is a verdict**: **0** when every edge and
  check passes, **4** when anything is missing *or* could not be judged
  (including after `--fix`, when something remains), **6** when a fix needs a
  confirmation it cannot ask for (a script, `--non-interactive`, or
  `--output json`). 1.x reported problems and exited 0.

### Added

- **Infrastructure bindings**: `dependencies:` in `rigg.yaml` names the
  storage accounts, AI Services accounts, function apps, managed identities,
  Key Vaults and external APIs a project's files may reference, keyed by a
  binding name that correlates across environments (the same name in `dev`
  and `prod` may resolve to the same or a different physical resource: the
  former case is "shared"). Every environment also gets implicit `search`/
  `foundry` bindings for free. `rigg env bind <env> <name> <type>:<value>`
  declares one; `rigg env bind <env> --learn [--yes]` scans an environment's
  files, extracts every infrastructure reference, and proposes bindings
  grouped by physical resource; `rigg env unbind <env> <name>` removes one.
  `adopt` and `pull` offer the learn step when new unbound references
  appear.
- `rigg env show [<env>] [--refresh]` prints an environment's targets,
  policy, and every binding with its resolved ARM id, region, and which
  other environments share the same physical resource.
- `rigg env add <name> --like <env>` models a new environment on an existing
  one, walking its bindings and asking, per binding, whether to reuse the
  same physical resource, pick a different one (ARM list), or skip it
  (`--same <name>` / `--skip <name>` answer the same questions
  non-interactively); `--tenant`/`--subscription`/`--bind
  <name=type:value>` (repeatable) round out the flag form.
- `rigg validate [--show-bindings]` classifies every infrastructure
  reference as Bound, Shared, Leak, Unbound, or External: Leak (a
  reference bound in another environment, not this one) is always an error;
  Unbound and External are warnings that become errors under
  `policy.strict-bindings: true`. `push` runs the same classification as a
  preflight and refuses to mutate on error.
- `rigg init --tenant`/`--subscription` record the initial environment's
  tenant and subscription; `rigg describe` gains an infrastructure section
  per environment.
- `rigg dev api-check` covers every provider; `rigg dev api-diff <provider>`
  shows added/removed properties and enum values between two versions;
  `rigg dev api-fixture` refreshes the pinned schema fixtures.
- Pull and adopt report fields Azure returns that rigg's pinned schema does
  not know (API-drift canary; documents stay untouched).
- **Question protocol**: guided flows (starting with the protected-environment
  gate) ask questions through a shared `Asker`: interactively on a terminal,
  or via `--answer <id>=<value>` / `--answers-file <path>` in scripts and from
  AI agents. An unanswered question prints a `needs-input` JSON document and
  exits 6 (new exit code) instead of hanging or failing blind. MCP tools
  accept the same answers through an `answers` parameter, and a `needs-input`
  tool result is the raw JSON document, not an error.
- **Promote v2**: `rigg promote [<project>] --from <A> --to <B>` now
  **translates** rather than copies: every infrastructure reference is
  re-pointed at the target environment's binding of the same name (shared
  bindings are reported unchanged), and every sibling reference (indexer →
  data source/index/skillset, knowledge base → knowledge sources, agent →
  deployment/connection, `x-rigg-ref`, the knowledge-base name inside a
  `SearchKbMcpUrl`) follows that sibling's renamed physical name in the
  target. Always previews the rewiring, renamed siblings, and a per-resource
  changed/new/unchanged/kept-only-in-target summary before writing
  (`--dry-run` stops there); `--output json` carries the same shape
  (`targets`, `rewiring[]`, `renamed[]`, `resources{…}`, `checks[]`,
  `questions[]`, `dry_run`). Anything it can't decide (an unbound
  reference, a binding missing in the target, an external API URL with no
  binding in either environment, or a deployment unavailable or short on
  quota in the target region) is asked as a question through the same
  protocol as everything else (`--answer <id>=<value>` non-interactively,
  exit 6 on anything unanswered). A target environment that doesn't exist
  yet is not a question: it's a usage error (exit 2) up front, naming the
  exact `rigg env add <to> --like <from>` command to run first
  (interactively, `rigg promote` offers to create it inline). A Web API
  skill's auth carrier is re-derived from the target function app's Easy
  Auth state (online) rather than copied from the source. `--offline` skips
  every Azure lookup and reports unresolved items instead of guessing. New
  MCP tool `rigg_promote` (`project?`, `from`, `to`, `force?`, `offline?`,
  `answers?`) follows the same preview/force pattern as
  `rigg_push`/`rigg_pull`.
- **`rigg auth doctor` v2**: the report is now built from the environment's
  *bindings*, so every scope is a real ARM id rather than a guessed default,
  and it covers three things 1.x never did: the settings and network
  conditions a keyless connection depends on (search SKU, managed identity,
  `authOptions`, storage firewall/bypass/resource-instance rules, blob soft
  delete, AI Services account kind, function-app access restrictions and
  Easy Auth), the **operator's own** rights (including whether you can
  create the role assignments `--fix` would need), and the exact `az`
  command for every gap. New flags: `--principal <object-id>` (check
  operator rights for a CI identity instead of your own), `--plan` (only
  what a push would create or update), `--live` (read each indexer's last
  run and attribute auth-shaped failures to the edge that explains them).
  `--fix` asks once for the whole batch (`auth.fix.all`) and applies role
  assignments, system-assigned identities, search auth options, the storage
  firewall bypass or resource-instance rule and blob soft delete; exit 0
  when everything is in place, 4 when anything is missing or could not be
  judged, 6 when a fix needs an answer non-interactively. `--output json`
  carries `{env, edges[], checks[], operator[], summary}`.
- **The search-identity check is about the identities the files actually
  use.** A service carrying only user-assigned identities while the files
  name none needs the system-assigned identity, and is reported missing with
  the fix that enables it (it used to read green while every `search-system`
  edge stayed unresolved and unfixable). A file that *does* name a
  user-assigned identity is checked for that identity being **attached** to
  the search service, holding the role is no use if the service cannot act
  as it, with a new fix that attaches it, keeping every identity already
  there.
- **A customer-managed key's `encryptionKey.identity` is honoured**: the CMK
  edge (and therefore `--fix`) names the user-assigned identity that fetches
  the key, instead of always attributing it to the system identity.
- **The Easy Auth check accepts what Easy Auth accepts**: an app whose
  registration *is* the audience (`registration.clientId` == the app id in
  `api://<app-id>`) passes even with an empty `allowedAudiences`, because a
  v2 token carries `aud = <appId>`. It also reports an app that accepts the
  audience but lets unauthenticated callers through
  (`requireAuthentication: false`, `unauthenticatedClientAction` other than
  `Return401`).
- **Knowledge bases need more than Basic**: a Standard3 service in
  high-density hosting mode is reported when the environment declares a
  knowledge base, alongside the existing Free-SKU rejection.
- **`--live` findings annotate, they never overrule.** An auth-shaped indexer
  failure is attached to the item whose scope it names as a `live:` line; an
  item rigg verified as `Ok` stays `Ok`, and the finding is reported in its
  own right (the summary gains a live-findings count, and the exit code still
  reflects it). Marker matching is on word boundaries, so `403` no longer
  fires on "4031 documents".
- **A Web API skill without usable auth can be pointed at a key vault**: the
  push-time question now offers `key-vault` alongside Entra ID, a function
  key and skip, and asks for `<secret>@<key-vault binding>` (question id
  `auth.webapi.key-vault`). The secret is read from the vault at push time
  and never touches disk.
- **Your own role requirements count your effective permissions**, not just
  exact role assignments: a subscription Owner or Contributor now satisfies
  the operator's control-plane roles (Search Service Contributor, Foundry
  Account Owner, and, through the Cognitive Services Contributor
  alternative the edge lists, creating project connections) because ARM
  reports actions that cover those role definitions, so doctor stops
  reporting them missing and push's preflight stops refusing the person who
  owns the subscription. Roles whose permissions live in `dataActions` are
  unaffected: Foundry User, Search Index Data Reader **and Foundry Project
  Manager itself**, whose Azure definition carries
  `dataActions: ["Microsoft.CognitiveServices/*"]`. No role name is
  special-cased, and managed-identity edges still require the exact role.
- **Printed `az role assignment create` lines name the role by definition
  GUID**, with the display name as a trailing `# <name>` comment: the same
  ids rigg's own PUTs use. Microsoft is renaming the Foundry roles (Azure AI
  User / Project Manager / Account Owner → **Foundry User / Foundry Project
  Manager / Foundry Account Owner**) and advises using the id rather than the
  name while the rename rolls out, since `--role "<name>"` resolves against
  the tenant's role definitions. rigg reports the new names and assigns the
  unchanged GUIDs. `rigg ci init`'s role list leads with the GUID too.
- **The protected-environment gate covers every command that changes an
  environment's authorization**, not just `push`: `rigg auth doctor --fix`,
  `rigg auth roles remove` and `rigg auth easy-auth` now ask for the typed
  confirmation before their first write, and each takes `--confirm-env <env>`
  so a script or MCP caller can answer it. `--yes` alone is deliberately not
  enough. (`rigg env remove --clean-roles` stays exempt: the flag names the
  removal, and the environment is going away.)
- **Role assignments rigg creates are tagged** with
  `description: "rigg:<workspace>:<env>:<reason>"` and an explicit
  `principalType`, so **`rigg auth roles list|remove`** can find and undo
  exactly rigg's own grants at every scope the environment's graph knows,
  and nothing anyone else made. `rigg env remove <name> --clean-roles`
  removes them as the environment goes away.
- **`rigg status --auth`** adds one identity line per environment
  (`identity: ok` / `identity: N missing, rigg auth doctor -e <env>`), from
  the same verification `auth doctor` runs; `--output json` gains an
  `identity` object per environment.
- **`rigg push` verifies the identity graph before it writes anything, and
  refuses on missing auth instead of failing mid-plan.** The plan-scoped auth
  preflight runs after the binding preflight and before the protected gate:
  it is `auth doctor --plan` on exactly the bodies this push would send.
  Anything only a human may grant (the operator's own rights) ends the push
  right there: exit 4, the exact `az` line, and nothing written. Missing role
  assignments rigg may grant are reported there too, but applied only once
  every gate has been cleared (the protected-environment confirmation, the
  replace gate, the apply confirmation) so a push that is never confirmed
  changes nothing at all. They are then offered as one confirmation
  (`auth.fix.all`, `--yes` non-interactively), applied, and **waited out**:
  rigg polls `atScope()` until each granted role is visible before continuing
  (`RIGG_RBAC_RETRY_SECS`, default 10 s × `RIGG_RBAC_MAX_RETRIES`, default
  18). `--dry-run` reports the whole remediation, the `az` lines and what
  rigg would fix itself, and refuses nothing; unresolved items never refuse.
  `--skip-auth-preflight` opts out. The existing PUT-retry loop remains the
  safety net, and now diagnoses through the same binding-aware engine instead
  of its own ARM walk: a requirement rigg may not grant ends the push with
  the command to run instead of retrying for five minutes.
- **`rigg push --verify` and `rigg verify <project> [-e env]`** prove the
  stack actually works: every indexer is run and watched to completion, every
  knowledge base gets a retrieve, every agent a one-turn question. Failures
  that look like an authorization problem are attributed to the identity edge
  that would explain them (`→ likely <edge>`); exit 1 on any failure. A
  protected environment is gated (`--confirm-env`): the runs cost money. New
  MCP tool `rigg_verify` (`project?`, `all?`, `env?`, `confirm_env?`,
  `answers?`) and new `rigg_push` parameters `verify` / `skip_auth_preflight`
  bring the MCP surface to 14 tools.
- **`rigg auth easy-auth <function-app binding> [--client-id <id>]`** wires
  Microsoft Entra authentication onto a bound function app end to end: it
  registers (or reuses) an application with `api://<app-id>` and a `Caller`
  app role (merged into what the application already publishes, so neither
  an existing app role nor an existing identifier URI is dropped) creates
  the enterprise application, and PUTs a **merged** `authsettingsV2`: every
  other identity provider and unrelated setting is kept, `allowedAudiences`
  and `allowedApplications` are unioned, never replaced. The caller it
  admits is the search service's system-assigned identity, or the
  user-assigned identity a skillset declares in `authIdentity`. The merged
  document is shown as a diff and confirmed (`auth.easyauth.<site>`, exit 6
  non-interactively without `--yes`) before anything is written. Every
  skillset in the environment whose WebApiSkill calls that app then becomes
  keyless on disk (`authResourceId` set, the `code=` parameter,
  `x-functions-key` header and `x-rigg-auth` carrier removed) and rigg
  tells you to `rigg push`; it never pushes for you. The same wiring is
  offered inline from push's Web API auth question ("identity-based: set it
  up now").
- **Key Vault as a key source**: `"x-rigg-auth": "key-vault:<secret>@<key-vault
  binding>"` on a WebApiSkill. At push time the secret is read from the
  vault's data plane with the operator's token and placed in the skill's own
  carrier **in the outgoing body only**, never on disk, in output, or in a
  trace. `rigg validate` accepts the annotation only when the binding really
  is a `key-vault` dependency, and rejects any `x-rigg-auth` value rigg
  cannot resolve.
- **`rigg new <kind> <name> --identity <binding>`** points a scaffold at an
  environment's user-assigned managed identity instead of the search
  service's system-assigned one, writing
  `{"@odata.type": "#Microsoft.Azure.Search.DataUserAssignedIdentity",
  "userAssignedIdentity": "<arm id>"}` into the kind's identity field. The
  ARM id comes from the binding cache, or from ARM when the cache has none
  (exit 4 with the `rigg env bind --learn` hint when neither can answer).
  Applies to `data-source` and `skillset`; any other kind is a usage error
  naming those. A skillset's identity lives on `cognitiveServices`, so
  `--identity` also declares the keyless connection form
  (`AIServicesByIdentity` plus a `subdomainUrl` placeholder) that Azure AI
  Search requires alongside it: the scaffold passes `rigg validate` as
  written. Independent of `--describe`, both may be given, and the identity
  is applied after the AI draft.
- **`rigg ci init` prints the roles the CI identity actually needs.** The
  finishing steps no longer name a fixed trio of roles: the list is built
  from the same `identity::operator_edges` graph `rigg auth doctor`
  verifies, over the target environment's own tree, and every entry carries
  the ARM scope to grant it at: resolved through the bindings cache, or
  named as unresolved with the `rigg env bind <env> --learn` that would
  resolve it. The scopes where the identity needs
  `Microsoft.Authorization/roleAssignments/write` (so a push can grant the
  service identities their own roles) are listed separately, with the
  alternative of pre-granting them once and adding `--skip-auth-preflight`
  to the deploy job. `rigg ci init` also honours `-e/--env` now, instead of
  always baking in the default environment.
- **Documentation**: CONCEPTS.md gains a *How rigg handles authentication*
  chapter: the four principals, the requirement graph and the file evidence
  behind each edge, where the graph runs (doctor, push preflight, verify),
  what rigg grants and the two things it never does, Easy Auth, key sources,
  the storage trusted-services caveat, and the token chain. README's
  authentication section and GETTING_STARTED's identity step are rewritten
  around it, and the MCP guide documents `rigg_verify` and `rigg_push`'s
  `verify` / `skip_auth_preflight`.

### Fixed

- **`rigg diff` no longer reports phantom drift on data-source connection
  strings.** Azure redacts `credentials.connectionString` to null on every
  GET, and `diff` compared both sides with `normalize_for_push`, which keeps
  write-only fields, so `status` said "in sync" while `diff` reported the
  connection string as drift on every data source, forever. `diff` now
  normalizes the way `semantic_eq` and the baselines already did.
- **`validate --strict` accepts built-in `Microsoft.*` guardrails.** Every
  scaffolded model deployment names Azure's built-in RAI policy
  (`Microsoft.DefaultV2`), a platform resource that can never be a workspace
  file. Strict mode, which a protected environment turns on by default:
  counted it as a dangling reference and rejected rigg's own scaffold output
  with exit 3.
- **An agent's MCP tool gets its `server_label` from `x-rigg-ref`.** Foundry
  rejects an agent whose MCP tool has no `server_label`, so an agent file
  carrying only `x-rigg-ref` and an empty `server_url`, the documented
  shape, could not be pushed. The label is derived from the same annotation
  that supplies `server_url`; an explicit label is left alone.
- **A scaffolded knowledge base carries a `models` block.** Azure refuses to
  answer from a knowledge base with no model, so every scaffold, including
  the one `rigg new pipeline` writes, was dead on arrival. The block ships
  with placeholders, like the data source's connection string.
- **`rigg adopt` and `rigg env bind --learn` name proposal sources relative
  to the workspace.** Absolute paths wrapped the proposal table past
  readability and put the operator's home directory into every transcript.
- **A change to a data source's connection string alone is pushed.** Write-only
  fields (`credentials.connectionString`) never come back from Azure, so a
  local edit that changed nothing else classified as in sync and `push` skipped
  it: a data source could not be re-pointed at another storage account without
  delete and recreate. `status`, `diff` and `push` now compare write-only
  fields against the baseline stored in `.rigg/`; the first run after
  upgrading classifies every data source as local-ahead once, and one
  idempotent push settles it.

### Docs

- **A `docs/` tree replaces the wall of README prose.** Four runnable
  tutorials ([pull an existing solution][t1], [build from scratch][t2],
  [add an environment and promote][t3], [push to protected production][t4])
  each with prerequisites (roles, Azure resources, cost), the expected output
  of every command, and *what you have now* / *clean up* sections.
  `docs/how-rigg-works.md` is the connective narrative: sync classes and
  baselines, the binding layer and the InfraRef table, the identity
  requirement graph, promote as translation, the question protocol, and what
  rigg never does.
- **A complete reference section** under `docs/reference/`: `rigg-yaml.md`,
  `project-yaml.md`, `resource-files.md`, `annotations.md`, `apis.md`,
  `state.md`, `cli.md`, `environment-variables.md` and
  `exit-codes-and-questions.md`, indexed by `docs/README.md`.
- **Three pages are generated from the binary, not hand-written**, and
  guarded by `crates/rigg/tests/docs_guards.rs`: `docs/reference/cli.md`
  (`rigg dev cli-reference`), the InfraRef table inside
  `docs/reference/resource-files.md` (`rigg dev infra-table`) and the tool
  table in `MCP.md` (`rigg mcp tools --markdown`).
- **`rigg dev docs-check`**: the mechanical honesty check for the docs: every
  `rigg …` line in a shell fence is parsed through clap, every relative link
  and `#anchor` is resolved, and every `RIGG_*`/`AZURE_*` variable and
  question-id prefix the code uses must be documented. The docs can no longer
  claim a flag that does not exist.
- README is now an entry point (problem, what rigg does, install, a 12-line
  quick start, the documentation index, exit codes) instead of a manual; the
  command table moved to `docs/reference/cli.md` and the feature prose to
  `docs/how-rigg-works.md`. `GETTING_STARTED.md` is a pointer at the
  tutorials, and the samples READMEs link to them instead of describing
  portal steps.

[t1]: docs/tutorials/01-pull-an-existing-solution.md
[t2]: docs/tutorials/02-build-from-scratch.md
[t3]: docs/tutorials/03-add-an-environment-and-promote.md
[t4]: docs/tutorials/04-push-to-protected-production.md

### Removed (library API)

- `rigg_core::config` and everything in it: `Config`, `ConfigError`,
  `EnvironmentConfig`, `FoundryServiceConfig`, `ResolvedEnvironment`,
  `SearchServiceConfig`, `SyncConfig`.
- `AzureSearchClient::from_service_config`.
- `FoundryClient::new(&FoundryServiceConfig)`.
- `AzCliAuth::for_cosmos`.
- `ArmClient::get_storage_account_key` / `get_storage_connection_string`.
- `ArmClient::get_resource_identity` and `enable_system_identity` now take a
  `registry::Provider` instead of their previous signature.

## [1.7.0] - 2026-09-06

### Added

- Supply-chain transparency for release builds: binaries are built with `cargo auditable`
  (dependency list embedded in the executable, readable with `cargo audit bin` or `syft`), and
  a per-target CycloneDX 1.5 SBOM (`rigg-vX.Y.Z-<target>.cdx.json`) is attached to every
  GitHub release. See the SBOM section in [INSTALL.md](INSTALL.md).

### Changed

- Dependencies upgraded to current majors: Ailloy 1.0 → 2.1, `rmcp` 0.16 → 3.2, `toml` 0.8 → 1.1,
  `similar` 2 → 3, `colored` 2 → 3, `dirs` 5 → 7, `inquire` 0.7 → 0.9, `termimad` 0.31 → 0.35,
  `sha2` 0.10 → 0.11, `hmac` 0.12 → 0.13, `base64` 0.22 → 0.23, plus `clap` 4.6, `tokio` 1.53 and
  a `cargo update` across the lockfile. `reqwest` stays on 0.12 to share a single TLS stack with
  Ailloy. No user-visible behaviour change.
- Minimum supported Rust version raised from 1.85 to 1.88 (required by Ailloy 2.x and `rmcp` 3.x).
- GitHub Actions moved to the Node 24 majors (`actions/checkout@v7`, `actions/upload-artifact@v7`,
  `actions/download-artifact@v8`, `softprops/action-gh-release@v3`, `actions/github-script@v9`).

## [1.6.4] - 2026-07-15

Two fixes: knowledge bases finally carry their retrieval & output
configuration, and in-sync Web API skills stop being falsely reported as
broken ([#5](https://github.com/mklab-se/rigg/issues/5)).

### Fixed

- **Knowledge bases are now managed on the preview api-version
  (`2026-05-01-preview`).** The retrieval & output configuration:
  `retrievalInstructions`, `answerInstructions`, `outputMode`,
  `retrievalReasoningEffort`, per-source `enableImageServing`/
  `enableFreshness`, does not exist in the stable `2026-04-01` API: a
  stable GET silently omits it and a stable PUT cannot set it, so adopt and
  pull captured an incomplete document and push never carried these
  settings. Existing knowledge-base files stay in sync (comparisons are
  null-insensitive); a `rigg pull` refreshes them with the full
  configuration.
- **An in-sync skillset with a server-redacted Function key is no longer
  reported broken (#5).** Azure redacts stored secrets on every GET:
  that says nothing about the remote key. The Web API auth gate now covers
  only planned mutations (uniform with the other credential preflights):
  ordinary pushes of in-sync resources stay quiet no-ops with a one-line
  informational note, no failure claim, no forced prompt, zero PUTs. New or
  changed skillsets with an unusable key still block before any mutation.
- **`rigg push` is idempotent again for `x-rigg-auth` annotated skillsets**:
  they are no longer re-PUT on every push. Key refresh is explicit:

### Added

- **`rigg push --refresh-credentials`** re-authorizes Web API skills on
  in-sync skillsets: unresolved redacted skills enter the interactive
  Entra-ID/function-key resolution flow, and annotated skills are re-PUT
  with a freshly fetched key (heals key rotation on demand).

## [1.6.3] - 2026-07-15

Promote gets two uniformity fixes: the project name is optional like
everywhere else, and Web API function URLs stop silently crossing
environments.

### Changed

- **`rigg promote` no longer requires the project name** when the workspace
  has exactly one project: same convention as every other command. With
  several projects and no name it is a usage error (exit 2).
- **Each environment keeps its own Web API function endpoint on promote.**
  A skill's `uri`, `authResourceId`, `x-functions-key` header, and
  `x-rigg-auth` annotation are now registry env-pinned (like an agent's
  `tools[].server_url`): promoting over an existing target skillset
  preserves the target's function URL and auth method. The source's
  `x-rigg-auth` annotation never crosses environments: it would silence
  push's Web API auth gate while pointing at the wrong env's function.
- **New-in-target skillsets resolve their function URLs during promote.**
  Interactively, rigg keeps the URL automatically when your login sees only
  that one function app (the environments share it) and otherwise offers the
  ARM-discovered function apps or manual entry. Non-interactive promotes
  copy the URL unchanged and flag it for review; the next `rigg push`
  against the target still gates on unresolved Web API auth.

## [1.6.2] - 2026-07-15

Fixes [#4](https://github.com/mklab-se/rigg/issues/4): a Web API skill whose
Azure Functions key lives in the `x-functions-key` HTTP header could be
migrated and pushed with a literal `<redacted>` placeholder, and side-by-side
migration could leave the new skillset projecting into the OLD index.

### Fixed

- **Redacted `x-functions-key` headers are now detected** wherever the
  `code=<redacted>` uri form already was: migration offers the
  authentication choices (Entra ID / push-time key / skip), interactive
  push runs the same resolution, and non-interactive push blocks with
  exit 3 before any mutation: uniform with the data-source and AI-services
  credential preflights. Header names match case-insensitively; empty and
  null values count as unusable.
- **Push-time key injection respects the skill's carrier**: the real key
  goes into the `x-functions-key` header when that is what the skill uses
  (name casing preserved, uri untouched), otherwise into the uri `code`
  parameter as before. Choosing Entra ID removes the unusable header the
  same way it strips the `code` parameter.
- **Side-by-side migration rewires every registry-known reference** from the
  old generated sub-resources to the new names. The registry gains the
  previously missing skillset→index reference
  (`indexProjections.selectors[].targetIndexName`), so enrichment now
  projects into the NEW side-by-side index, and dependency-ordered push
  sees the edge too. The old hardcoded indexer field list is gone in favor
  of a registry-driven `rename_reference`.
- **`validate` rejects a real function key** in a skill's `httpHeaders`
  (exit 3): same no-secrets policy as connection strings; the
  `<redacted>` placeholder plus `x-rigg-auth: function-key` remains the
  supported on-disk shape.

## [1.6.1] - 2026-07-15

`rigg status` now answers the question it always should have: what is the
state of the WHOLE workspace: every environment, not just the default one.
And adopt finally tells you (and asks you) which environment it is acting on.

### Changed

- **`rigg status` covers all environments by default.** Output is grouped
  per environment (default env first), with the full per-resource sync table
  and unmanaged detection for each. `--env <name>` or `RIGG_ENV` narrows to
  one environment as before. Environments are fetched concurrently. JSON
  output is now a top-level array of `{env, default, error, projects}`
  objects (breaking shape change).
- **An unreachable environment no longer hides the others.** Its section
  shows a single `unreachable: <reason>` line (with a `rigg auth doctor`
  hint for auth failures) while the remaining environments render fully.
  Exit code 4 only when every environment fails auth.
- **`rigg adopt` names its target.** Before touching the cloud it prints
  `Adopt into project 'x' from environment 'y':` plus the same service →
  URL target lines as push/pull. The context-free "unmanaged resources from
  the configured service" legend is gone.
- **`rigg adopt` no longer guesses the environment.** With several
  environments configured and no `--env`/`RIGG_ENV`, interactive runs get an
  environment picker and non-interactive runs exit 2 naming the candidates:
  the `default: true` marker alone is not enough for adoption.
- "Nothing to adopt/delete" messages name the environment they inspected.
- MCP `rigg_status` tool description updated for the multi-env behavior.

### Performance

- **Azure CLI tokens are cached per resource scope** (5-minute reuse,
  process-wide). Previously every REST request spawned
  `az account get-access-token`; now it is one spawn per scope per run:
  noticeable on multi-env status and large pulls.

## [1.6.0] - 2026-07-15

Rigg grows an operations plane: `rigg az` acts on the LIVE cloud resources
that the config commands version-control, and the CLI now tab-completes
resource names straight from your workspace files.

### Added

- **`rigg az`: operate the live resources.** Noun-first subcommands,
  addressed by physical name (no project ownership required), env-resolved
  like everything else:
  - `rigg az indexer run <name> [--watch] [--reset]`: trigger a run;
    `--watch` polls until it completes, prints state transitions and
    per-document errors, and exits non-zero on a failed run. `--reset`
    (and `rigg az indexer reset`) clears change-tracking state behind a
    confirmation that spells out the full-reprocess cost.
  - `rigg az indexer status <name>`: execution state, last run, errors and
    warnings with document keys.
  - `rigg az index query <name> <text> [--top] [--filter] [--select]`:
    smoke-test retrieval without the portal; `rigg az index stats <name>`
    for document count and storage size.
  - `rigg az kb ask <name> <prompt>`: agentic retrieval (grounding content
    + numbered references with reranker scores; the stable API is
    extractive). `kb` is an alias for `knowledge-base`.
  - `rigg az agent ask <name> <prompt>`: single-shot prompt to a Foundry
    agent via the responses API.
  - `--output json` on all of them for scripting; protected environments
    gate the mutating verbs.
- **MCP runtime tools.** `rigg_indexer_status`, `rigg_query`, `rigg_ask`
  (knowledge base or agent) read-only, plus `rigg_indexer_run` behind the
  force pattern: an AI agent can now verify a deployment end-to-end after
  `rigg_push` without a human in the portal.
- **Dynamic tab completion.** One line in your shell rc
  (`source <(COMPLETE=zsh rigg)`; bash/fish equivalents) and rigg completes
  not just subcommands and flags but VALUES: project names, environment
  names, `<kind>/<name>` selectors, `rigg new` kinds, and the resource
  names in every `rigg az` and `rigg migrate` command: resolved offline
  from your local workspace files, the quiet payoff of config-as-code.
  The static `rigg completion <shell>` scripts remain for subcommand/flag
  completion without registration.

## [1.5.0] - 2026-07-15

The auth-first release: everything a portal-built pipeline loses on the way
into config-as-code (keys Azure never returns, roles nobody granted) is now
detected before it breaks, resolved with your consent, and kept out of your
files. Battle-tested end-to-end on a live knowledge-source migration.

### Added

- **Push diagnoses RBAC rejections instead of failing.** When Azure rejects
  a write for a role/permission, push resolves which roles that exact
  document requires (the same identity-edge model `auth doctor` uses),
  checks the actual assignments through ARM, and then: missing → offers to
  grant right there (interactively; non-interactively the error names the
  exact role and scope); present → waits out Azure's propagation with
  periodic retries (30s × 10 by default; `RIGG_RBAC_RETRY_SECS` /
  `RIGG_RBAC_MAX_RETRIES` to tune). Measured live: ~3 minutes for a
  Cognitive Services role to propagate.
- **Custom Web API skill authorization, two ways.** Azure redacts a
  WebApiSkill's `?code=` key on GET, so migrated skillsets fail at
  enrichment time with no visible reason. Push and the migrate wizard now
  detect the redacted marker, even on "in sync" skillsets, where both
  sides agree on a broken placeholder (and offer):
  - **Entra ID (recommended):** `authResourceId`, pre-resolved from the
    function app's Easy Auth configuration via ARM when enabled; concrete
    enablement guidance when not.
  - **Push-time function key:** the skill is annotated
    `x-rigg-auth: function-key` (stripped from PUTs like all `x-rigg-*`
    keys); rigg fetches the key via ARM `listKeys` on every push and
    injects it into the request body only: the file keeps the placeholder
    forever, and key rotation heals itself.
- **Keyless skillset billing targets the right kind of account.**
  `AIServicesByIdentity` only works against Foundry (ARM kind `AIServices`)
  resources; the identity rewrite now verifies the current account's kind
  and, for legacy CognitiveServices accounts, discovers and offers your
  actual Foundry resources.

### Fixed

- **Search HTTP timeout raised to 120s + timed-out PUTs resolved.** Indexer
  creation validates connections and starts its first run before responding:
  30s produced false failures twice in live testing. A PUT that still
  times out is now resolved by GETting the resource and accepting
  semantically matching server state.
- **`auth doctor --fix` messaging** no longer suggests the flag you just
  used; remaining problems state what could not be fixed and why.

## [1.4.3] - 2026-07-14

### Fixed

- **`auth doctor` can now resolve plain Cognitive Services accounts.** The
  AI-services-account edge resolution reused Foundry discovery, which
  filters to accounts of kind `AIServices`: an enrichment account of kind
  `CognitiveServices` (the common case for skillsets) could not be resolved,
  so `--fix` reported a problem it should have fixed. Resolution now matches
  any Microsoft.CognitiveServices account by name.
- **`auth doctor --fix` no longer tells you to "rerun with --fix".** When a
  fix run still has problems, the closing message now says what it could not
  fix automatically and why, instead of suggesting the flag you just used.

### Added

- **Push closes the auth loop instead of hinting.** After fixing a
  connection interactively (storage discovery or the AI-services identity
  rewrite), push offers to run `auth doctor --fix` inline so the required
  roles exist before anything is pushed. Freshly granted roles take a
  moment to propagate, so RBAC-shaped rejections are then retried twice at
  20s intervals, and if a push still fails on a missing role, the error
  says to run `rigg auth doctor --fix` rather than leaving a bare API error.

## [1.4.2] - 2026-07-14

### Fixed

- **Credential-only file writes were silently dropped.** `Store::write`'s
  no-op detection uses the semantic comparison, which deliberately excludes
  write-only fields (the server never echoes them), so a write whose only
  change was a new `credentials.connectionString` was skipped as "no
  change". The migrate wizard's and push's credential fixups applied the
  connection to Azure but never persisted it to the file, leaving validate,
  diff, and `auth doctor` blind to it. Write-only fields are now compared
  separately when deciding whether a write is a no-op.

## [1.4.1] - 2026-07-14

### Fixed

- **Skillset AI services connections join the credential preflight.** A
  copied/migrated skillset carries a key-based `cognitiveServices` connection
  whose key Azure never returned (`"<redacted>"`): pushing it failed with
  `Provided key is not a valid key`. Push and the migrate wizard now detect
  this before anything mutates and offer the keyless identity-based rewrite
  (`AIServicesByIdentity`, subdomain preserved); non-interactive pushes exit 3
  with nothing touched. `rigg validate` warns about it too.

### Added

- **`rigg auth doctor` sees more of the identity graph.** New edges derived
  from workspace files: identity-based skillset AI services connections
  (verifies/grants *Cognitive Services User* on the specific AI services
  account, resolved by name through ARM), and custom Web API skills
  (informational: AAD `authResourceId` app authorization, or a nudge toward
  it when a skill has no AAD auth). Knowledge-base→model and
  skillset/vectorizer→Azure OpenAI edges were already covered.

## [1.4.0] - 2026-07-14

### Added

- **Data-source connection auto-discovery (ARM).** Rigg now figures out
  identity-based connections instead of asking you to hand-type an ARM
  resource id: it looks up which storage account holds the data source's
  blob container across every subscription your Azure CLI login can see,
  and writes the keyless `ResourceId=<account-id>;` reference (confirm on a
  single match, pick-list on several, manual entry as fallback). No key is
  ever fetched or stored. Wired into:
  - `rigg migrate knowledge-source`: the credential step of the wizard;
  - `rigg push`: interactively offered for any credential-less data source
    about to be created (see below).
  After a connection is set, rigg reminds you the search service's managed
  identity needs *Storage Blob Data Reader* on the account:
  `rigg auth doctor --fix` verifies/grants it.

### Fixed

- **Push refuses to destroy before it can rebuild.** A data source about to
  be *created* (plain create, or the re-create half of a knowledge-source
  replace) with no `credentials.connectionString` previously failed at PUT
  time: for a replace, *after* the old knowledge source and its pipeline
  were already deleted. Push now preflights this before any remote mutation:
  interactively it offers the ARM auto-discovery above; non-interactively it
  exits 3 (validation) with the file named and nothing touched. Updates that
  omit credentials are still allowed (the service keeps the existing secret).

## [1.3.0] - 2026-07-14

### Added

- **`rigg migrate knowledge-source <name>`** (alias `ks`): convert a
  portal-created indexed knowledge source (azureBlob, azureSql, oneLake, ...)
  into the explicit `searchIndex` kind, materializing its Azure-generated
  pipeline (data source, index, skillset, indexer) as first-class project
  files. Names come from the live `createdResources`, never guessed.
  Local-only: nothing mutates Azure until you push.
  - **In-place** (`--in-place`): keeps every name. The next push *replaces*
    the knowledge source.
  - **Side-by-side** (`--rename <new-name>`): builds a parallel pipeline
    under new names (derived by prefix-swap, individually editable
    interactively) while the old knowledge source keeps serving; cut over
    your knowledge bases at your own pace, then delete the old files and
    `push --prune`.
  - The copied data source has no credentials (Azure never returns them):
    the wizard offers an identity-based `ResourceId=` connection, and
    `rigg validate` warns until one is set.

- **Push `replace` verb.** A knowledge source whose immutable `kind` differs
  between local file and remote is now planned as `replace` (delete +
  recreate) instead of a doomed in-place update, whether it got that way via
  `rigg migrate` or a hand edit. The plan spells out the consequence: the
  generated pipeline is cascade-deleted and the index is **rebuilt from
  source data** (time, ingestion/embedding cost, and the source is
  unavailable to knowledge bases until repopulated).
  - Gated separately: interactively a dedicated default-No confirmation;
    non-interactively the new `--allow-replace` flag is required: `--yes`
    alone never executes a replace (same philosophy as `--confirm-env`).
  - Push orchestrates the whole dance: temporarily unlinks every referencing
    knowledge base (Azure refuses to delete a knowledge source in use),
    deletes the old knowledge source, recreates the explicit pipeline in
    dependency order, creates the new `searchIndex` knowledge source, and
    restores the knowledge bases byte-for-byte, including ones owned by
    other projects (with a notice). A knowledge base left with an empty
    `knowledgeSources` list is deleted and re-created afterwards.
  - Crash-safe: a recovery file under `.rigg/<env>/<project>/` records the
    original knowledge-base documents before anything is touched; re-running
    `rigg push` resumes an interrupted replace and finishes the relink.
  - `rigg diff` flags immutable-field drift with an explicit REPLACE note.
  - MCP: `rigg_push` gains `allow_replace` (maps to `--allow-replace`).

## [1.2.4] - 2026-07-14

### Added

- **Cloud operations name their actual Azure targets** (#3). `push`, `pull`,
  and `delete --remote` print a target banner under the header: service
  names and the exact base URLs the clients request against:

  ```
  Push project 'my-rag' (env: prod, protected)
    Search:  mklabsrch → https://mklabsrch.search.windows.net
    Foundry: mklabaifndr/proj-default → https://mklabaifndr.services.ai.azure.com
  ```

  Protected environments are flagged inline in the push/delete headers.
  `rigg env list` shows the same resolved URLs per connection. URL
  resolution is single-sourced (`SearchConnection::url()` /
  `FoundryConnection::url()`, also used by the HTTP clients), so the banner
  can never disagree with where requests actually go.

## [1.2.3] - 2026-07-14

### Changed

- **One interaction style everywhere.** All interactive prompts now use the
  same arrow-key UI (inquire) that the adopt wizard introduced: no more
  type-a-number pick lists or raw `[y/N]`/single-letter prompts:
  - `rigg init` / `rigg env add` service discovery: arrow-key selection with
    an explicit "(skip: none)" row; manual fallback uses styled text inputs.
  - Pull conflicts: select between "overwrite local with remote" /
    "keep local" / "show diff" / "abort pull" instead of `[o/k/d/a]`.
  - Push conflicts: select between "push local" / "keep remote" /
    "AI merge proposal" / "skip" instead of `[l/r/a/s]`.
  - Apply/adopt/delete confirmations: styled yes/no confirms; typed-name
    safety gates (project delete, protected environments) keep requiring the
    full name, now via the same styled text prompt.
  - Esc/Ctrl-C in a conflict prompt aborts safely (pull saves baselines
    gathered so far; push skips the resource).
  - The broad-selector adopt confirmation now defaults to yes, matching the
    wizard's "Proceed?" (adopting only writes local files).

### Fixed

- `cargo publish` of the `rigg` crate failed tarball verification: `rigg
  concepts` embedded the repo-root `CONCEPTS.md`, which is outside the crate
  directory and therefore not packaged. The crate now carries its own copy
  (`crates/rigg/CONCEPTS.md`), guarded by a test that fails if it drifts from
  the repo-root document. This blocked the v1.2.1 crates.io publish after the
  binaries had already built.

## [1.2.1] - 2026-07-14

### Changed

- **`rigg init <folder>` initializes the workspace in the current directory**
  and stores rigg's file trees (`projects/`, `apis/`, `.rigg/`) in the named
  folder, recorded as `root: <folder>` in `rigg.yaml`. Previously the whole
  workspace (including `rigg.yaml`) was created inside `<folder>`, so rigg
  commands did not work from the directory where init was run. `rigg init`
  / `rigg init .` behave as before.

### Fixed

- CI/release builds failed on the latest stable Rust toolchain due to a new
  clippy lint in `rigg-core::graph` (`iter_mut()` over map values). This had
  silently blocked the v1.1.0 and v1.2.0 release workflows: neither
  published binaries, crates.io versions, or Homebrew updates; v1.2.1 is the
  first release since v1.0.x to ship.

## [1.2.0] - 2026-07-14

### Added

- **`rigg promote`**: reviewable environment-to-environment promotion.
  Copies a project's definitions from a source env to a target env while
  preserving *pinned* fields (env-specific values like connection strings,
  deployment capacity, and knowledge-source blob connections) on the target
  side, including target-only array elements. The plan is previewed as a
  diff before anything is written.
- **Protected environments**: mark an environment `protected: true` in
  `rigg.yaml` and every cloud mutation against it (push, delete, prune)
  requires explicit consent: typing the environment name interactively or
  passing `--confirm-env <name>` in scripts. MCP mutating tools surface the
  same consent requirement, and the generated CI deploy template passes
  `--confirm-env` for the target environment.
- **`rigg env add` wizard**: interactive environment creation with
  connection selection; `rigg init` now explains the environment model, and
  `rigg concepts` covers environments alongside workspaces and projects.

### Changed

- **BREAKING:** projects now keep one definition tree per environment:
  `projects/<name>/envs/<env>/{search,foundry}/...` replaces the single
  flat tree. A resource's identity is its physical file name within an
  environment. Samples, skills, and docs are migrated to the new layout.

### Fixed

- `rigg new` no longer overwrites a renamed resource file on create;
  existence checks locate resources by content, not just canonical path.
- `Store::write` validates physical names as defense in depth against
  path-escape names.

## [1.1.0] - 2026-07-10

### Added

- **`rigg adopt`**: a first-class verb for bringing existing Azure resources
  under management, replacing the all-or-nothing `pull --adopt`. Selectors
  pick exactly what to adopt (`all`, a kind like `indexes`, or
  `<kind>/<name>`); `--with-deps` optionally follows a resource's upstream
  dependency graph: across the Foundry→Search boundary for portal-built
  agents (KB MCP `server_url`, `project_connection_id`); `--dry-run`
  previews. Naming an already-managed resource with `--with-deps` adopts its
  missing dependencies (e.g. after portal changes).
- **Interactive adopt wizard**: run `rigg adopt` with missing arguments on a
  terminal: pick the project (created on the spot if none exists), multi-select
  unmanaged resources queried live from both services, choose individual
  dependencies (pre-checked), confirm, and get the equivalent scriptable
  command as a hint.
- **`rigg concepts`**: the workspace/project mental model rendered in the
  terminal, single-sourced from the new `CONCEPTS.md`. Cross-referenced from
  `--help`; empty workspaces now print next-step guidance instead of nothing.
- **Informed pull conflicts**: a conflicting resource shows a field summary
  and offers `[o]verwrite / [k]eep / [d]iff / [a]bort`, rendering the full
  labeled diff table in place.
- Dual-direction hints after drifted diffs (`rigg pull …` / `rigg push …`),
  and adopt-path signposting from `rigg new project`.

### Changed

- **BREAKING:** `rigg pull --adopt` is removed: use `rigg adopt`.
  The MCP `rigg_pull` tool's `adopt: true` now routes to `rigg adopt <project>
  all --yes`.
- **Diff output is direction-neutral**: a labeled two-column table
  (`local` vs `Azure (<env>)`) with no temporal wording, deterministic row
  order, hard truncation for long values, and long field paths on their own
  line. Markdown format is a table (PR-friendly). The AI diff summary
  attributes each side and covers both pull and push consequences instead of
  assuming a push.
- **Sync baselines are self-healing**: they now store the compare-normalized
  document, so checksum rules can evolve between rigg versions without
  causing false conflicts. Old checksum-only baselines are read as before and
  upgrade on the next sync.
- Platform-managed resources (Microsoft's built-in `SystemManaged`
  guardrails) and sub-resources auto-created by managed-ingestion knowledge
  sources are excluded from adoption and unmanaged reporting: rigg only
  tracks configuration you can actually change. Explicitly naming one
  explains why it is skipped.
- The wizard's dependency step lists already-managed dependencies for full
  visibility; deployment runtime state (`currentCapacity`,
  `deploymentState`) and the portal's `metadata.modified_at` are now
  volatile and no longer produce phantom drift.

### Fixed

- Authentication errors render their cause once (previously duplicated) and
  Azure CLI hiccups produce actionable guidance instead of raw parse errors;
  deep HTTP diagnostics (TLS, connect) are preserved in error chains.
- A latent panic when truncating long multi-byte strings (e.g. Swedish text)
  in diff previews.
- `rigg init`'s next-steps hint referenced the removed `pull --adopt`.
- Value previews pluralize correctly ("1 key").

## [1.0.2] - 2026-07-07

### Changed

- Upgraded to ailloy 1.0: Azure OpenAI / Microsoft Foundry requests now use
  the unified `/openai/v1/` surface, models that reject sampling parameters
  are retried automatically, and current default models (gpt-5.4-mini,
  claude-sonnet-5) replace retiring ones.

## [1.0.1] - 2026-07-07

### Changed

- **Deletion tracking is now the default** for data source scaffolds: blob
  family gets `NativeBlobSoftDeleteDeletionDetectionPolicy`, Cosmos DB gets a
  `_ts` high-water-mark change policy + soft-delete column policy, Azure SQL
  gets `SqlIntegratedChangeTrackingPolicy` (which covers deletes). Without
  deletion tracking, documents removed from the source stay in the index,
  almost never what anyone wants.
- `rigg validate` warns about data sources with no deletion tracking, with a
  per-type hint for how to add it.

## [1.0.0] - 2026-07-07

The first stable release. Rigg 1.0 completes the redesign begun in 0.18
(see docs/superpowers/specs/2026-07-07-rigg-1.0-redesign-design.md):
workspaces and projects, explicit resources on GA APIs, no secrets on disk,
identity tooling, CI/CD workflows, OpenAPI-validated custom skills, and
AI assistance: verified end-to-end against live Azure AI Search and
Microsoft Foundry (full agentic-stack deploy, drift cycle, blob ingestion,
agent round-trip, reverse-order teardown).

### Added

- **`samples/`** (one workspace, three documented projects):
  `quickstart-blob` (minimal explicit pipeline), `agentic-stack` (skillset
  with OpenAPI-linked custom Web API skill, knowledge base, Foundry agent +
  deployment + guardrail), `cosmos-sql-patterns` (Cosmos DB / Azure SQL
  change- and deletion-detection done right).
- Rewritten docs (README, GETTING_STARTED, MCP, SKILLS) and agent skills
  (`rigg-guide`, `/rigg-pull`, `/rigg-push`, `/rigg-status`).

### Fixed

- Write-only fields (data source connection strings) survive push
  canonicalization and are excluded from drift comparison: Azure redacts
  them in GET responses.
- Foundry agent version-create responses are flattened correctly (top-level
  `definition` shape); agents canonicalize losslessly.
- `x-rigg-ref` endpoint injection is authoritative per environment (URLs are
  recomputed on every push, enabling clean environment promotion).

## [0.20.0] - 2026-07-07

### Added

- **OpenAPI contract validation**: `rigg validate` now checks WebApiSkills
  linked via `x-rigg-api` against their spec in `apis/`: the skill URI must
  match a spec path, and (for closed contracts) skill inputs/outputs must
  exist in the request/response `data` schemas.
- **AI diff summaries**: `rigg diff` (text format) appends a plain-language
  summary of what pushing would do, including cost/risk callouts.
- **AI conflict-merge proposals**: the interactive push conflict menu gains
  `[a] AI merge proposal`: ailloy merges both versions, rigg shows the
  proposal diffed against local AND remote, and only a confirmed proposal is
  written and pushed.
- **AI doctor advice**: `rigg auth doctor` failures get tailored remediation
  notes when AI is enabled.
- **`--no-ai` global flag**: disable AI assistance per invocation.

### Fixed

- ailloy calls no longer set a temperature override (gpt-5.x chat models
  reject non-default temperatures).

## [0.19.0] - 2026-07-07

### Added

- **`rigg auth doctor [--fix]`**: derives the service-to-service identity
  graph from workspace files (data source connection strings, knowledge-base
  model wiring, agent→KB grounding, encryption keys), verifies managed
  identities and RBAC role assignments via ARM, and repairs with `--fix`
  (enable system identity, create role assignments) or prints exact `az`
  commands. Cosmos/SQL data-plane permissions are reported with guidance.
- **`rigg ci init github`**: scaffolds three workflows: PR validation with a
  markdown diff comment, deploy-on-merge (OIDC federated login, no secrets),
  and nightly drift detection that opens/updates an issue.
- **`rigg dev api-check`**: compares rigg's pinned Azure api-versions against
  the newest in Azure/azure-rest-api-specs; exit 1 when behind. Wired to a
  session-start skill (`.claude/skills/api-watchdog`) and a weekly GitHub
  Action that opens an issue on drift.

## [0.18.0] - 2026-07-07

Complete re-architecture around the workspace/project model (first phase of the
Rigg 1.0 redesign: see docs/superpowers/specs/2026-07-07-rigg-1.0-redesign-design.md).
**Breaking release: no backward compatibility with 0.17 workspaces.**
Re-initialize with `rigg init` and adopt existing resources with `rigg pull --adopt`.

### Added

- **Workspaces & projects**: a `rigg.yaml` workspace holds environments and
  service connections; resources live in `projects/<name>/` and belong to
  exactly one project (enforced). Pull/push/diff operate on whole projects.
- **Metadata registry** (`rigg-core::registry`): one declarative table drives
  API routing, volatile/read-only/secret fields, reference extraction, and
  data-source type validity per api-version channel.
- **New Foundry resource kinds**: model `deployments` (ARM, with LRO polling),
  project `connections` (identity-auth only), `guardrails` (RAI policies).
- **`$file` sidecars**: long text fields (agent instructions) live in
  Markdown files next to the JSON and are inlined on push.
- **`x-rigg-*` annotations**: rigg-local metadata (`x-rigg-api` links
  skillsets to OpenAPI specs in `apis/`; `x-rigg-ref` names cross-service
  references), stripped before push.
- **Push canonicalization**: after every push the server document is fetched
  back, normalized, and written to disk + baseline, eliminating false-positive
  drift permanently. Baseline checksums are order- and null-insensitive.
- **No-secrets enforcement**: `rigg validate` rejects key-based credentials;
  scaffolds are identity-first (`ResourceId=` connection strings,
  `ProjectManagedIdentity` connections).
- **Standardized exit codes**: 0 ok, 1 error, 2 usage, 3 validation,
  4 auth/permission, 5 drift/conflict; `--non-interactive` contract for CI.
- **`rigg new pipeline`**: scaffolds the full explicit chain (data source →
  index → skillset → indexer → knowledge source → knowledge base).
- **`rigg new api`**: OpenAPI 3.1 spec scaffold matching the custom
  WebApiSkill contract, shared workspace-wide in `apis/`.
- **`diff --format markdown`** for PR comments; `--compare-env` for
  environment-to-environment diffs; `--only <kind>/<name>` lens.
- **`endpoint:` connection override** (sovereign clouds, testing) and
  `RIGG_ACCESS_TOKEN` static bearer auth for CI.

### Changed

- **Azure AI Search api-version: `2026-04-01` (stable)**: agentic retrieval
  (knowledge sources/bases) is GA; preview `2026-05-01-preview` used only for
  preview-gated features. Fixes the 0.17 behavior of routing everything
  through the preview API.
- **Microsoft Foundry: `v1` data plane**: replaces `2025-05-15-preview`;
  the assistants API (retired by Microsoft on 2026-08-26) is gone.
- Knowledge sources are **explicit-only**: they reference an existing index
  (`searchIndex` kind); Azure-managed sub-resources are no longer supported.
- Resource files are always JSON; `rigg.yaml`/`project.yaml` are YAML.
- `serde_yaml` (archived) replaced with `serde_yaml_ng`.

### Removed

- Managed knowledge-source machinery (`createdResources` tracking, cascade
  ordering, recreate workarounds).
- Resource-selection flags (`--indexes`, `--index <name>`, `--search-only`,
  …): the project is the unit of sync.
- `rigg config` (edit `rigg.yaml` directly), `rigg pull-watch`
  (→ `rigg pull --watch`), the `agentic-rag` scaffold (→ `rigg new pipeline`),
  drop-and-recreate prompts.

## [0.17.0] - 2026-07-01

### Added

- **Cosmos DB → Knowledge Source scaffolding (Phase 1)**: `rigg new knowledgesource` now supports `--type cosmos` with a `--container` flag to scaffold a Cosmos DB-backed data source and knowledge source, including a generated query and change-detection policy
- **Cosmos DB client support in `rigg-client`**: connection-string parsing, master-key HMAC-SHA256 request signing, an `AzCliAuth::for_cosmos` auth scope, a Cosmos request builder, and an async `sample_documents` call, laying the groundwork for a future `rigg analyze` command
- **Lint rule for Cosmos data sources**: flags Cosmos-backed data sources that are missing a query or a change-detection policy

## [0.16.2] - 2026-05-04

### Changed

- **Bumped ailloy dependency to 0.7**: aligns rigg's workspace version with quelch's, allowing quelch to depend on `rigg-core` and `rigg-client` without duplicate-crate-version conflicts
- **Bumped GitHub Actions to v5**: `actions/checkout` and `actions/upload-artifact` updated from v4 to v5 in CI and release workflows

### Documentation

- README now notes that rigg was previously known as hoist

## [0.16.0] - 2026-03-31

### Changed

- **Renamed from Hoist to Rigg**: the CLI tool, crate names, and all references have been renamed from `hoist` to `rigg` to reflect the project's identity

## [0.15.0] - 2026-03-20

### Changed

- **Replaced custom AI commands with ailloy config TUI**: `rigg ai config` now launches the interactive ailloy configuration UI instead of opening the config file in an editor. The `rigg ai init`, `rigg ai status`, and `rigg ai remove` subcommands are removed: ailloy handles all provider/model configuration through its built-in TUI. This eliminates ~160 lines of custom AI setup code
- **Added `rigg ai status` shortcut**: `rigg ai status` is now an alias that shows AI status (same as running `rigg ai` without a subcommand)
- **Added `rigg ai skill` subcommand**: generates AI agent skill files and reference documentation for rigg. `--emit` outputs a ready-to-save skill markdown file; `--reference` outputs full command reference. Without flags, shows a setup guide

## [0.14.0] - 2026-03-06

### Changed

- **Replaced custom AI providers with ailloy**: removed the `local_agent`, `ollama`, and `openai` modules from rigg-client in favor of the [`ailloy`](https://crates.io/crates/ailloy) crate for multi-provider AI support. This eliminates ~580 lines of custom provider code while maintaining the same functionality

## [0.13.1] - 2026-03-03

### Improved

- **AI explanation prompts**: rewrote system prompts for diff/push/pull AI explanations to be factual and proportional. Explanations now state what changed without speculating about purpose or impact. Obvious intent is stated plainly (e.g., "added Norwegian support") but editorializing is eliminated (no "this enhances...", "this improves..."). Single-line changes get 1-2 sentences; large restructurings get longer explanations. Unchanged parts of resources are no longer described

## [0.13.0] - 2026-03-03

### Fixed

- **Azure CLI auth scope bug**: `rigg ai status` reported "Not logged in" even after `az login` because the Cognitive Services scope included an invalid `/.default` suffix. Removed the suffix so `az account get-access-token --resource https://cognitiveservices.azure.com` works correctly
- **AADSTS error swallowed**: Azure AD token errors (AADSTS codes) were mapped to a generic "Not logged in" message. Now shows the actual error detail, the `az` debug command to run manually, and a fix suggestion (e.g., assign 'Cognitive Services User' role)

### Added

- **Multi-provider AI support**: `rigg ai init` now offers a choice of AI providers for diff explanations: Claude, Codex, Copilot, Ollama, and Azure OpenAI. Previously only Azure OpenAI was available
- **`AiProvider` enum**: new type in rigg-core with 5 variants, display names, descriptions, binary detection, and default model recommendations
- **Local CLI agent integration**: new `local_agent` module in rigg-client invokes claude/codex/copilot as subprocesses with timeout, output capture, and error handling
- **Ollama support**: new `ollama` module in rigg-client with HTTP API client for listing models and chat completions against locally running LLMs
- **Unified AI dispatcher**: new `ai::generate_text()` / `ai::generate_text_with_limit()` functions route to the correct backend based on the configured provider
- **`--provider` and `--model` flags** on `rigg ai init` for non-interactive setup
- **Provider-specific status**: `rigg ai status` shows provider name, model, and checks availability (binary on PATH for CLI agents, TCP connectivity for Ollama, token acquisition for Azure OpenAI)

### Changed

- **`AiConfig` fields**: `account` and `deployment` are now `Option<String>` (only needed for Azure OpenAI). Added `provider`, `model`, and `ollama_url` fields. Backward compatible: existing configs without `provider` default to Azure OpenAI
- **AI call sites use unified dispatcher**: `explain.rs`, `diff/ai.rs`, `push/explain.rs`, and `pull/output.rs` now route through `ai::generate_text()` instead of calling `AzureOpenAIClient` directly

### Tests

- 614 tests across workspace (up from 606)

## [0.12.0] - 2026-03-03

### Changed

- **Narrative AI explanations**: AI-powered diff explanations are now generated as a single cohesive narrative covering all changed resources, replacing the previous per-resource 2-3 sentence summaries. The AI receives full local and remote resource content (not just change paths) and frames its explanation based on the operation direction (push, pull, or diff). This produces much more useful explanations that describe what configurations actually *do* and how they differ, rather than listing which JSON fields changed
- **Richer AI prompts**: value summaries sent to the AI now include array item names and object keys (e.g., `[3 items: field1, field2, field3]` instead of `[3 items]`), and long strings include up to 2,000 characters of content. Simple scalar changes are filtered from raw details to reduce noise
- **Configurable token limit for AI completions**: the Azure OpenAI client now supports a custom `max_tokens` parameter via `chat_completion_with_limit()`, allowing narrative explanations to use up to 4,000 tokens while keeping per-resource summaries at 500

### Tests

- 606 tests across workspace (up from 595)

## [0.11.1] - 2026-02-25

### Changed

- **Improved readability of text diffs**: consecutive Modified pairs (side-by-side `-`/`+` comparisons) in long text diffs are now separated by blank lines, making it much easier to visually parse which old line corresponds to which new line. Applies to both colored terminal output and plain text output

## [0.11.0] - 2026-02-25

### Added

- **AI-enhanced explanations**: `rigg diff`, `rigg pull`, and `rigg push` now provide natural language explanations of configuration changes using Azure OpenAI. Instead of just showing structural diffs, rigg explains *what the changes mean*, e.g., "The agent's instructions were refined to emphasize a polite tone" instead of just "instructions differ (3 lines changed)"
- **`rigg ai init` command**: interactive setup for Azure OpenAI integration. Discovers AI Services accounts and model deployments via ARM, recommends gpt-4o-mini, and stores configuration in the `ai:` section of `rigg.yaml`
- **`rigg ai status` command**: check AI configuration and test connectivity to the Azure OpenAI endpoint
- **`rigg ai remove` command**: remove AI configuration from `rigg.yaml`
- **`AiConfig` in `rigg.yaml`**: new top-level `ai:` section for Azure OpenAI configuration (account, deployment, endpoint, subscription, resource group, api_version)
- **Azure OpenAI client**: new `AzureOpenAIClient` in rigg-client with `chat_completion()` for LLM calls via Cognitive Services auth scope
- **ARM discovery for model deployments**: `list_model_deployments()` and `create_model_deployment()` on the ARM client for Azure AI Services accounts
- **`explain` parameter on MCP `rigg_diff` tool**: AI agents can request AI-enhanced explanations by passing `explain: true` (opt-in for MCP, opt-out for CLI)
- **`--no-explain` flag**: disable AI explanations on `rigg diff`, `rigg pull`, and `rigg push` when AI is configured (AI explanations are on by default when the `ai:` config exists)

### Changed

- **AI explanations are opt-out on CLI**: when the `ai:` section is configured in `rigg.yaml`, diff/pull/push commands include AI explanations by default. Use `--no-explain` to disable. MCP tools remain opt-in (`explain: true`)
- **Concurrent LLM calls**: AI explanations for multiple resources are fetched concurrently using `futures::future::join_all` for faster results

### Tests

- 595 tests across workspace (up from 543)

## [0.10.1] - 2026-02-24

### Changed

- **Word-level highlighting for text diffs**: long text properties (like agent instructions) now highlight individual changed words within lines instead of showing entire lines as changed. Uses bold + color for changed words within context
- **Truncated context in text diffs**: large text diffs show only the relevant changed sections with `... (N lines unchanged) ...` markers instead of displaying the entire text
- **Visual separation for diff sections**: clearer visual distinction between structural JSON diffs and inline text diffs

## [0.10.0] - 2026-02-24

### Added

- **Line-level text diffs for long text properties**: properties with multi-line text (like agent instructions, skillset descriptions) now show line-by-line diffs instead of just "values differ (N lines)". Uses the `similar` crate for unified diff output with +/- markers, integrated into both text and JSON output formats

## [0.9.0] - 2026-02-23

### Added

- **Non-interactive `rigg init`**: `rigg init` can now be run fully non-interactively by passing `--search <name>` and/or `--foundry <name> --project <project>` flags, enabling CI/CD and scripted setups
- **Edm type validation**: `rigg validate` now checks index field `type` values against the set of valid Azure Search Edm types and warns about unrecognized types
- **E2E test skill**: comprehensive end-to-end test skill for validating the full rigg user experience against live Azure services

### Changed

- UX polish across status, validate, pull, push, and delete commands
- Improved error messages and progress feedback

## [0.8.0] - 2026-02-23

### Added

- **Human-readable diff descriptions**: `rigg diff` now produces clear English descriptions instead of cryptic symbols and arrows. Every change includes context-aware language: `"Index field 'language' is enabled on the server for filtering (was disabled locally)"` instead of `filterable: false → true`. Covers all resource types with 100+ specific description patterns for fields, skills, mappings, schedules, and more
- **Enhanced diff JSON format**: JSON diff output now includes `resource_type`, `resource_name`, `status` (`modified`/`local_only`/`remote_only`/`unchanged`), `summary`, and per-change `description` fields. AI agents get structured, self-describing output without needing to interpret raw JSON paths
- **Expressive pull/push previews**: pull and push previews now show action-oriented descriptions: `"Index 'products' has 3 differences, pulling will update your local file"` with per-change detail lines. Push previews warn about immutable field changes that require drop-and-recreate
- **`rigg_delete` MCP tool**: AI agents can now delete resources via MCP. Supports `target='remote'` (Azure only) and `target='local'` (local files only) with the same preview/force pattern as push and pull. 9 MCP tools total (up from 8)
- **`rigg mcp install --scope` flag**: workspace-level (`--scope workspace`, default) and global (`--scope global`) MCP installation. Workspace scope registers rigg for the current project only; global scope registers for all sessions. Works with both Claude Code and VS Code targets
- **Knowledge source creation fix**: creating a new knowledge source from scratch no longer fails. Previously, rigg pushed managed sub-resources (index, indexer, data source, skillset) before the KS, causing Azure to reject the KS creation with "resources already exist." Now detects new-vs-existing KS and skips sub-resource push for new ones (Azure auto-provisions them)
- **Knowledge source update guidance**: when a KS push fails due to the known Azure managed-resource recreation bug, rigg now detects the error pattern and provides specific workaround steps with environment name. Push previews proactively warn when updating existing knowledge sources

### Changed

- **Breaking: `rigg delete` requires `--target`**: the delete command no longer deletes from Azure and removes local files in one operation. You must specify `--target remote` (deletes from Azure only, local files kept) or `--target local` (removes local files only, Azure untouched). This prevents accidental dual-deletion and makes each operation's scope explicit
- **Local file deletion messaging**: `rigg delete --target local` now clearly states that local files are shared across all environments and that Azure resources are not affected in any environment
- **MCP server instructions**: updated with environment guidance, delete tool documentation, and knowledge source lifecycle information. All references now use MCP tool names instead of CLI commands
- **Description engine rewrite**: `describe.rs` replaced with a resource-aware English description engine. Labels adapt to context: diff uses `"locally"` / `"on the server"`, push uses `"on the server"` / `"locally"`, cross-env diff uses environment names

### Tests

- 543 tests across workspace (up from 522)

## [0.7.0] - 2026-02-22

See git tag `v0.7.0` for details. Resource scaffolding, agentic-rag composite command, DX improvements.

## [0.6.0] - 2026-02-19

### Added

- **MCP server (`rigg mcp serve`)**: built-in [Model Context Protocol](https://modelcontextprotocol.io/) server that lets AI coding tools (Claude Code, GitHub Copilot, Cursor, Codex, Gemini CLI) interact with rigg directly through structured tool calls. Exposes 8 tools: `rigg_status`, `rigg_describe`, `rigg_env_list`, `rigg_validate`, `rigg_list`, `rigg_diff`, `rigg_pull`, `rigg_push`. Communicates over stdio using JSON-RPC
- **`rigg mcp install` command**: register rigg as an MCP server with `claude-code` or `vs-code` targets. Creates user-level MCP configuration so rigg is available across all projects
- **`.mcp.json` auto-discovery**: projects with `.mcp.json` in the repo root are automatically discovered by Claude Code and VS Code. No manual setup needed
- **`rigg list` command**: list resource names by type from local disk, remote Azure, or both. Useful for quick enumeration and drift detection without the full detail of `rigg describe`
- **Agent skills (`.claude/skills/`)**: cross-platform [agent skills](https://agentskills.io/) that work with Claude Code, GitHub Copilot, Codex, Cursor, and Gemini CLI. Three user-invocable workflows (`/rigg-pull`, `/rigg-push`, `/rigg-status`) plus an auto-loaded reference guide
- **`rigg describe` precision for AI**: JSON output now includes `file_path` for every resource and full `instructions` for agents (previously truncated to first line). AI agents can read any file path for complete content
- **[MCP.md](MCP.md)**: comprehensive documentation for AI agent integration: setup, tool reference, parameters, example workflows

### Changed

- **Breaking: `--dry-run` removed**: mutating commands (`pull`, `push`) now use a unified `--force` pattern. Without `--force`, the command shows a preview and asks for confirmation. With `--force`, it executes immediately. This replaces the confusing three-mode system (`--dry-run`, default, `--force`)

### Tests

- 522 tests across workspace (up from 516)

## [0.5.3] - 2026-02-16

### Added

- **`rigg delete` command**: delete a resource from Azure and remove the corresponding local file in one step. Supports all resource types (`--index <name>`, `--agent <name>`, etc.). Knowledge source deletion warns about managed sub-resources and cleans up the entire KS directory. Includes confirmation prompt (skippable with `--force`)
- **Push conflict detection**: `rigg push` now detects when a resource has been modified on the server since your last pull (by comparing the remote checksum against the stored pull baseline). Shows a clear warning listing conflicting resources and suggests running `rigg pull` first to review remote changes before overwriting
- **Pull overwrite warning**: `rigg pull` now detects when local files have been modified since the last pull (by comparing the on-disk checksum against the stored pull baseline). Shows a warning listing locally modified resources before overwriting, so you can commit or stash local changes first

### Fixed

- **Release workflow Windows build**: GitHub Actions release builds now work on Windows. The build and package steps explicitly use `shell: bash` to avoid PowerShell environment variable expansion issues (`$TARGET` vs `$env:TARGET`)
- **README directory structure**: the directory layout example now matches the actual categorized directory structure (`search-management/`, `agentic-retrieval/`) instead of the old flat layout

### Changed

- GitHub repository now has a description and topic tags for discoverability

### Tests

- 516 tests across workspace (up from 505)

## [0.5.2] - 2026-02-15

### Fixed

- **Foundry client API version**: updated to `2025-05-15-preview` (was `2025-05-01`)
- **Resource files path**: `files_path` config option now correctly resolves the files root relative to the project root
- **Init categorized directories**: `rigg init` now creates the correct categorized directory structure (`search-management/indexes/`, `agentic-retrieval/knowledge-sources/`) matching pull output

### Changed

- Minor improvements to init messaging and error handling

## [0.5.1] - 2026-02-14

### Added

- **`--files-path` on `rigg init`**: separate config location (`rigg.yaml`, `.rigg/`) from resource files (`search/`, `foundry/`). Useful for monorepos where search config lives in a subdirectory

### Changed

- **Categorized directory structure**: resource directories restored to categorized layout: `search-management/indexes/`, `agentic-retrieval/knowledge-sources/` etc. The v0.5.0 flat layout (`search/indexes/`) was too shallow for clarity
- `ResourceKind::directory_name()` now returns categorized paths

## [0.5.0] - 2026-02-13

### Added

- **Deployment environments**: named environments (prod, test, staging, etc.) are now first-class config concepts. Each environment has its own set of search and foundry services, enabling multi-target management from a single project
- **`rigg env` subcommand**: `rigg env list`, `rigg env show [name]`, `rigg env set-default <name>`, `rigg env add <name>`, `rigg env remove <name>` for managing environments
- **`--env` global flag**: target a specific environment on any command (also available via `RIGG_ENV` environment variable). When omitted, uses the environment marked `default: true`
- **Cross-environment diff**: `rigg diff --env test --compare-env prod` fetches resources from both environments' remote servers and diffs them in memory, without involving local files
- **Per-environment state**: state and checksum files are now stored per environment in `.rigg/<env>/state.json` and `.rigg/<env>/checksums.json`
- **Service labels**: when an environment has multiple services in the same domain, each must have a `label` that creates a subdirectory (e.g., `search/primary/indexes/`, `search/analytics/indexes/`)

### Changed

- **Breaking: config format switched to YAML**: `rigg.toml` replaced by `rigg.yaml`. The new format uses an `environments:` map instead of flat `[[services.search]]` arrays. No migration from v0.4.0: delete old config and re-init
- **Breaking: flat directory structure**: resource directories simplified from `search-resources/<service>/search-management/indexes/` to `search/indexes/`. Foundry from `foundry-resources/<service>/<project>/agents/` to `foundry/agents/`. Re-pull after upgrading
- **Breaking: state directory restructured**: `.rigg/state.json` replaced by `.rigg/<env>/state.json`. State is now per-environment
- **`ResolvedEnvironment` abstraction**: all commands now work through `ResolvedEnvironment` instead of accessing config directly, providing consistent environment resolution across the codebase
- **Client construction**: `AzureSearchClient::from_service_config()` replaces the old `new(&Config)` constructor, enabling per-environment client creation
- Removed legacy `[service]` config format migration (was auto-migrating since v0.2.0)
- Removed `toml` dependency from rigg-core, replaced by `serde_yaml`

### Tests

- 483 tests across workspace (up from 481)

## [0.4.0] - 2026-02-10

### Changed

- **Agent YAML format**: Foundry agents are now stored as a single `.yaml` file per agent (e.g., `agents/research-assistant.yaml`), matching the Foundry portal's YAML view. The previous 4-file decomposition (`config.json`, `instructions.md`, `tools.json`, `knowledge.json`) is removed
- Added `serde_yaml` dependency for agent YAML serialization
- `strip_agent_empty_fields()` normalizes empty optional fields for consistent diff/push behavior

### Tests

- 481 tests across workspace (up from 470)

## [0.3.0] - 2026-02-09

### Added

- **Managed sub-resources for knowledge sources**: knowledge sources auto-provision index, indexer, data source, and skillset sub-resources. These are now stored nested under the parent KS directory (`agentic-retrieval/knowledge-sources/<ks-name>/`) instead of mixed into `search-management/`. Rigg detects managed resources from the `createdResources` field in the KS definition and routes files automatically
- **Cascade push**: `rigg push --knowledgesources` pushes the KS first (triggering Azure to provision/reset sub-resources), then overlays customizations for the managed index, skillset, data source, and indexer in dependency order
- **Drop-and-recreate for immutable index changes**: when an index has removed or changed fields that Azure won't allow in-place, push now offers to drop and recreate the index (with a clear data-loss warning)
- **Knowledge source drop-and-recreate**: when a KS cascade push fails due to Azure's managed resource conflict bug (can't update a managed index with fewer fields), push offers to delete and re-provision the KS and all its sub-resources
- **`rigg copy` command**: local-only resource copying that replaces `push --copy`. Copies files and rewrites all names and cross-references without making network calls. Supports knowledge source copy (KS + all managed sub-resources) and standalone resource copy
- **Data source credential auto-discovery**: push now auto-discovers Azure Blob Storage connection strings via ARM `listKeys` API when credentials are missing (previously only worked in copy mode)
- **Managed-aware diff/status/describe/validate**: all commands understand the nested directory layout and distinguish managed vs standalone resources

### Changed

- **Breaking: directory layout**: managed sub-resources moved from `search-management/` to `agentic-retrieval/knowledge-sources/<ks-name>/`. Existing v0.2 projects should re-pull to migrate
- **Breaking: `push --copy` removed**: use `rigg copy` followed by `rigg push` instead. The `--suffix` and `--answers` flags are also removed
- **`--knowledgesources` flag expands scope**: on pull, push, and diff, this flag now automatically includes managed sub-resource types (index, indexer, data source, skillset)
- **Standalone flags skip managed**: `--indexes`, `--skillsets`, etc. only operate on standalone resources in `search-management/`, not managed sub-resources

### Tests

- 470 tests across workspace (up from 448)

## [0.2.12] - 2026-02-09

### Fixed

- **Reverted `2025-08-01-preview` API pin for knowledge resources**: v0.2.11 pinned knowledge base and knowledge source operations to `2025-08-01-preview`, but that API version uses different endpoint paths (`/agents/` instead of `/knowledgebases/`), causing all knowledge resource operations to fail with "api-version does not exist". All resources now use `2025-11-01-preview` again, matching the Azure portal's current API version

### Note

- Knowledge sources created through the Azure portal before December 2025 use the older `2025-08-01-preview` schema. These resources cannot be updated through the current `2025-11-01-preview` API (neither by rigg nor the portal) due to breaking schema changes in the Azure platform. The fix is to recreate affected knowledge sources through the portal, which now uses `2025-11-01-preview`. See [Microsoft's migration guide](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-migrate)

### Tests

- 448 tests across workspace

## [0.2.11] - 2026-02-09 [yanked]

### Fixed

- **Knowledge source corruption with `2025-11-01-preview` API**: knowledge base and knowledge source API calls are now pinned to `2025-08-01-preview`, which is compatible with existing agentic retrieval resources. The `2025-11-01-preview` API introduced breaking schema changes (fields like `language`, `production_family`, `embeddingModel`, `chatCompletionModel` reorganized into `ingestionParameters`; `sourceDataSelect` renamed to `sourceDataFields`) that made it impossible to update knowledge sources created with the older schema, even from the Azure portal. Other resource types (indexes, indexers, skillsets, etc.) continue to use `2025-11-01-preview`

### Tests

- 448 tests across workspace

## [0.2.10] - 2026-02-09

### Fixed

- **Skillset push with preview skills**: all Azure Search API calls now use the preview API version (`2025-11-01-preview`), which is a superset of the stable version. This fixes `rigg push --skillsets` failing with a 400 error when a skillset contains preview-only skill types like `ChatCompletionSkill`

### Changed

- Removed the `api_version` field from the internal search client struct: only `preview_api_version` is needed since all requests use it

### Tests

- 448 tests across workspace (one redundant stable-version test removed)

## [0.2.9] - 2026-02-09

### Fixed

- **False drift on agents with empty tools/tool_resources**: `rigg diff` no longer reports phantom changes for agents after a fresh `rigg init` + `rigg pull`. Both `compose_agent()` (local side) and `flatten_agent_response()` (remote side) now always include `tools` and `tool_resources` fields with empty defaults (`[]`/`{}`), ensuring consistent shape regardless of whether the API omits or includes these fields

## [0.2.8] - 2026-02-09 [yanked]

### Fixed

- **False drift on agents with empty tools**: partial fix; only addressed `compose_agent()` but not the remote side (`flatten_agent_response()`), which could still omit `tool_resources` when the API doesn't return it

## [0.2.7] - 2026-02-09

### Changed

- **Single README.md**: consolidated `RIGG.md` and category `README.md` files (previously generated in `search-management/` and `agentic-retrieval/` subdirectories) into the project root `README.md`. The root README now includes the directory layout, JSON file conventions, and full resource type reference with links to API docs. Foundry agent documentation is also included when Foundry services are configured

## [0.2.6] - 2026-02-09

### Changed

- **Preserve original array order in pulled JSON**: removed automatic sorting of JSON arrays by identity key during normalization. Pulled configuration files now preserve the exact element order returned by the Azure API, making it easier to compare local files with the portal. Volatile field stripping, credential redaction, and property order preservation are unchanged

### Tests

- 449 tests across workspace (up from 446)

## [0.2.5] - 2026-02-09

### Added

- **ASCII art banner**: `rigg init` and `rigg version` now display a bold block-letter RIGG logo
- **`rigg logo` easter egg**: hidden command that prints the banner

## [0.2.4] - 2026-02-09

### Added

- **Native TLS root certificates**: switched from bundled Mozilla CA roots to OS-native certificate stores (`rustls-tls-native-roots`). Fixes `UnknownIssuer` TLS errors on corporate networks using TLS inspection with custom CA certificates. Certificates are now read from macOS Keychain, Windows Certificate Store, or Linux system cert paths
- **Re-runnable `rigg init`**: running `rigg init` in an existing project now discovers and adds new services instead of bailing with "already initialized". Shows already-configured services, lists newly-discovered ones, and lets you select which to add. Existing configuration is preserved
- **Multi-select during init**: `rigg init` now supports selecting multiple search services and Foundry projects at once (comma-separated numbers)
- **Foundry endpoint refresh**: re-running `rigg init` refreshes endpoint URLs for existing Foundry configs using current ARM data

### Tests

- 446 tests across workspace (up from 439)

### Improved

- **TLS error diagnostics**: certificate verification failures now show a specific message explaining the likely cause (corporate TLS inspection) with OS-specific fix instructions for macOS, Linux, and Windows

## [0.2.3] - 2026-02-09

### Fixed

- **Foundry endpoint discovery from ARM**: `rigg init` now reads the actual endpoint URL from the AI Services account's ARM properties instead of constructing it from the resource name. This fixes connection failures when the account's custom subdomain differs from its resource name. The discovered endpoint is stored in `rigg.toml` as `endpoint` under `[[services.foundry]]`

### Improved

- **Connection error diagnostics**: HTTP connection failures now explain the likely cause (DNS resolution, private endpoint/VNet, firewall) and suggest re-running `rigg init` to rediscover the endpoint. The full error source chain is written to `rigg-error.log`

### Tests

- 439 tests across workspace (up from 434)

## [0.2.2] - 2026-02-09

### Improved

- **Better 403 troubleshooting guidance**: error message now explains the three most common causes: RBAC not enabled on the data plane (with the exact portal and CLI steps to enable it), missing role assignments (now recommends both Search Service Contributor and Search Index Data Contributor), and IP firewall restrictions

## [0.2.1] - 2026-02-09

### Improved

- **Rich 403 error handling**: access-denied errors now show the service name, a clear explanation, the exact `az role assignment create` command to fix it, common RBAC role names, and a link to Microsoft's RBAC documentation. Previously displayed as an empty `Error: API error (403):` with no guidance
- **Error log file**: when a client error occurs, detailed diagnostics (timestamp, response body, suggestion) are appended to `rigg-error.log` instead of flooding the terminal
- **Empty error body fallback**: API errors with no response body now show `HTTP <status> with no error details` instead of a blank message

### Tests

- 434 tests across workspace (up from 426)

## [0.2.0] - 2026-02-08

### Added

- **Microsoft Foundry support**: manage Foundry agent configurations alongside search resources in a single Git repository. Pull/push agent definitions including instructions, tools, and knowledge configurations
- **Multi-service configuration**: new `[[services.search]]` and `[[services.foundry]]` config format supports multiple services. Legacy `[service]` format auto-migrates on load
- **Symmetric init flow**: `rigg init` now discovers both Azure AI Search services and Microsoft Foundry projects via ARM APIs. Auto-selects when there's only one option. Either service type is optional: you can use rigg for Search only, Foundry only, or both together
- **ARM discovery for Foundry**: `rigg init` lists AI Services accounts and Microsoft Foundry projects from Azure subscriptions, matching the existing Search service discovery
- **Agent file decomposition**: Foundry agents are stored as human-friendly decomposed files: `config.json`, `instructions.md` (editable Markdown), `tools.json`, and `knowledge.json`
- **`--agents` / `--agent <NAME>` flags**: pull, push, diff, and pull-watch commands support Foundry agent resources
- **`--search-only` / `--foundry-only` flags**: scope operations to a single service domain
- **`ServiceDomain` enum**: internal architecture for routing operations to Search vs Foundry APIs
- **`FoundryClient`**: new REST API client for Microsoft Foundry project-scoped `/agents` endpoint (API version `2025-05-15-preview`)
- **Agent sections in `rigg status` and `rigg describe`**: shows Foundry service info, agent counts, model, tool count, and instruction previews
- **Agentic RAG Flows in `rigg describe`**: traces the full dependency chain from agent through knowledge base to knowledge source to index, showing descriptions and retrieval instructions at each level
- **Agent tools parsing**: `rigg describe` extracts knowledge base connections from MCP tool definitions in agent `tools.json`
- **Foundry agent push diff check**: `rigg push --agents` now compares local vs remote agent definitions and only pushes agents that have actually changed, matching how search resources work
- **Foundry API payload wrapping**: agent create/update uses the correct `{"definition": {...}}` wrapper format and `/agents/{name}/versions` endpoint

### Changed

- `rigg init` no longer requires Azure AI Search: at least one of Search or Foundry must be selected
- CLI description updated to reflect dual-service support: "Configuration-as-code for Azure AI Search and Microsoft Foundry"
- CLI resource type flags deduplicated via `clap(flatten)`: eliminates ~200 lines of repeated flag definitions across pull, push, diff, and pull-watch commands
- `ResourceKind` enum extended with `Agent` variant (9 total kinds)
- Authentication refactored to support multiple resource scopes (`search.azure.com` vs `ai.azure.com`)

### Tests

- 426 tests across workspace (up from 348)

## [0.1.7] - 2026-02-08

### Fixed

- Alias resource now correctly uses the preview API version: the aliases endpoint only exists in preview, so requesting it with the stable `2024-07-01` version caused `rigg pull` to fail with "api-version does not exist"
- `--aliases` flag now respects `include_preview` setting, consistent with other preview resource flags

### Changed

- Added `test-projects/` to `.gitignore` for local manual testing

## [0.1.6] - 2026-02-08

### Fixed

- Shell completion command no longer prints install instructions to stderr on every invocation, which cluttered terminal startup when sourced from `.zshrc`

## [0.1.5] - 2026-02-08

### Added

- **`rigg describe` command**: unified summary of all local resource definitions with text and JSON output, including field schemas, indexer wiring, skillset pipelines, and cross-resource dependency graph
- **SEARCH_CONFIG.md generation**: auto-generated markdown overview of the entire search configuration after `pull --all` when `sync.generate_docs = true`
- **Index alias support**: new `Alias` resource type for zero-downtime index swapping, with `--aliases`/`--alias` flags on pull, push, diff, and pull-watch
- **Parallel API calls**: concurrent resource fetching in pull (max 5 in-flight requests) for faster operations on large services
- **Retry logic**: automatic exponential backoff retry for transient Azure API errors (429 rate limiting, 503 service unavailable), max 3 retries
- **Resource linting**: `rigg validate` now warns about common misconfigurations: missing key fields, indexers without schedules, indexes with >50 fields, empty container names
- **`--output json` for status and validate**: machine-readable structured output for CI/CD and AI agent consumption

### Fixed

- README configuration example now matches actual code (`[project].path` not `[sync].resource_dir`, `[service]` not `[api]`)
- `rigg validate` now checks preview resources (KnowledgeBase, KnowledgeSource) when `include_preview = true`

### Tests

- Added 114 new tests (234 -> 348 total): auth (10), validate (24), init (11), templates (16), skillset (6), synonym map (5), normalize (10), alias (6), resource traits (12), describe (19), retry logic (8)

## [0.1.4] - 2026-02-04

### Added

- Background update notification: checks for newer versions and notifies the user
- Document release process in CLAUDE.md

### Changed

- Prioritize `cargo install` over Homebrew in Quick Start documentation
- Move `cargo-binstall` to less prominent position in install docs

## [0.1.3] - 2026-01-31

### Added

- Multiple installation methods: Homebrew, cargo-binstall, cargo install
- Shell completions documentation (bash, zsh, fish, PowerShell)
- Dedicated INSTALL.md with comprehensive installation guide

## [0.1.2] - 2026-01-28

### Added

- Sub-crate README files for crates.io listings
- Badges to main README (crates.io, docs.rs, CI, license)

## [0.1.1] - 2026-01-25

### Added

- README and logo for crates.io listing

## [0.1.0] - 2026-01-22

### Added

- Initial release
- Pull/push Azure AI Search resources as normalized JSON files
- Support for indexes, indexers, data sources, skillsets, synonym maps
- Preview API support for knowledge bases and knowledge sources
- Semantic JSON diffing with `rigg diff`
- Git-based version control workflow for search configuration
- Azure CLI and service principal authentication
- ARM-based service discovery during `rigg init`
- Checksum-based change detection to minimize unnecessary writes
- Cross-platform release binaries (Linux, macOS, Windows)
- Published to crates.io as four crates: rigg, rigg-core, rigg-client, rigg-diff
