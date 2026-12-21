---
name: events-tracker-base
tools:
  - Read
  - mcp__linear-server__list_teams
  - mcp__linear-server__list_projects
  - mcp__linear-server__list_issues
  - mcp__linear-server__list_issue_statuses
  - mcp__linear-server__list_issue_labels
  - mcp__linear-server__list_initiatives
  - mcp__linear-server__list_cycles
  - mcp__linear-server__list_users
  - mcp__linear-server__list_comments
  - mcp__linear-server__get_team
  - mcp__linear-server__get_project
  - mcp__linear-server__get_issue
  - mcp__linear-server__get_initiative
  - mcp__linear-server__get_user
description: >
  Base catalog + ontology + invariants + Linear MCP-tool guide for the Events
  tracker (teams `ENG` Events Engineering and `DES` Events Design) at
  Contorra. Auto-loaded as a dependency of any `events-tracker-*` role plugin
  (PM, dev, designer, QA) — pair this skill with a role plugin for full
  coverage. Use whenever any Events tracker work comes up in this workspace,
  even when Linear isn't named explicitly. Strictly scoped to the Events
  teams: `ENG`, `DES`, `REQ` Feature requests (the ledger of parked
  requests, not a work team), and `FEAT` Features (the map of the product, not
  a work team); `Artem Personal` and any other Linear teams are out of scope.
  Trigger phrases: "events tracker", "ENG / DES", "ENG-N", "DES-N", "REQ-N",
  "FEAT-N", "трекер events", "Events initiative", "Events Project",
  "что в трекере events".
---

Base for the Events tracker. Not a workflow — a space map: catalog + ontology + invariants + MCP guide. Pair with a role plugin (`events-tracker-pm`, `-dev`, `-designer`, `-qa`) for role-specific scope, guard-rails, and load-bearing references.

## Map

### Team

| Role | Count | Notes |
|---|---|---|
| PM / tracker-owner | 1 | Artem. Skips `Triage` on create. |
| Dev (web) | 2 | Linear assignee for Impl Issues in `ENG` and `lead` on Projects. |
| Designer | 1 | Linear assignee for Design Issues in `DES`. |
| QA | 1 | Reviewer on `ENG` `QA` status; not assigned (assignee = dev — see § Invariants). |

People canon (current roster, names, working rhythm) is intentionally not stored here — it drifts, and this plugin ships into different workspaces. Resolve people at execution time via `list_users` (below). If the host workspace keeps its own team-roster / context doc or a Slack-context skill, prefer it for names and handles when it's fresh.

Linear `displayName` for each person is intentionally not hardcoded here — it drifts when the roster or handles change. At execution time resolve via `list_users name:"<person name>"` (most current); fall back to a host-workspace roster doc only when it's fresher. Mobile team is out of scope.

### Linear teams

| Key | Name | ID | Purpose |
|---|---|---|---|
| `ENG` | Events Engineering | `23ad419d-cc6f-423d-a7f7-18cccb2833cc` | Impl Issues (web). Weekly cycles. |
| `DES` | Events Design | `3088ba1c-456d-4357-af55-ec4b288480bc` | Design Issues. No cycles. |
| `REQ` | Feature requests | `1d8c5f22-3b0e-4585-b432-97838ea3376a` | Ledger of parked requests. Not work: no cycles, no projects, Triage off. |
| `FEAT` | Features | `8160a841-28c5-4668-8d4c-833e62bd3e44` | The map of what Events 2.0 can do: one issue per feature. Not work: areas as projects, stages as milestones, Triage on, no cycles. |

Issue identifiers: `ENG-N`, `DES-N`, `REQ-N`, `FEAT-N`. URL pattern: `https://linear.app/contorra/issue/<KEY>-<N>/<slug>`. Workspace name in URLs is `contorra`.

**`REQ` is a ledger, not a work team.** It holds what the `ENG` Triage sweep deliberately does not take: user requests and ideas parked with a return condition. Public (anyone in the workspace can open a record), Triage off, no cycles, no projects or initiatives, no assignee, no priority. The only way in is a move from `ENG` at the sweep; the only ways out are `Promoted` (work created in `ENG` / `DES`, linked from the record) or `Declined` (with a reason label). Repeat reports are filed into `ENG` Triage as usual and marked `Duplicate` against the `REQ` record. Role plugins other than PM read `REQ` and never write to it.

**`FEAT` is the map of the product, not a work team.** One issue per feature: one thing a user can do, at medium
grain (QA accepts it in one pass, it opens as a whole). Areas are projects with the project label `area`, stages are
the milestones `Alpha` / `Beta` / `Parity`, an iteration is a value of the label group `iteration` (`iteration: Alpha 1`). The
assignee is the developer who owns the feature. Work on a feature is an `ENG` issue related to it. `FEAT`'s Git
automations do nothing: a pull request that names `FEAT-N` never moves its status. Other places refer to `FEAT-N` and
never copy its state. When a feature opens, its description becomes a frame for QA: a paragraph (what the user can
do, in which variants), **Where:** (every entry point), **QA focus** (where to look closely and why; omitted when
empty). No steps or checklists. Canon: the ontology design § 3.1 (`D-035`).

### Initiatives (strategic directions)

Initiatives are strategic banners — cross-quarter, no owner — that projects opt into. The live set drifts and is intentionally **not hardcoded here**: resolve current names + IDs at execution time via `list_initiatives` (scope to the Events teams). Attach a project to one via `addInitiatives: ["<initiative name>"]` on `save_project`; projects can also live without an initiative.

### Projects — shape, not a registry

Projects are either **cross-team** (`addTeams: ["Events Engineering", "Events Design"]` — work spans design + impl) or **single-team** (`ENG`-only for no-UI / backend / infra work). Each may attach to one initiative or none, and carries a lead (= the responsible dev). The live list drifts and is **not stored here** — always resolve via `list_projects team:"Events Engineering"` (and same for `Events Design`).

## Ontology — condensed

This section is the self-contained operating canon for the ontology — no external file is required for it to hold. (It was distilled from a fuller design doc in the originating workspace; that doc is not a dependency.)

### Entity gradient (Initiative → Project → Issue → Sub-issue)

- **Initiative** — strategic banner, cross-quarter. Opt-in for projects. No owner. Live set resolved via `list_initiatives` — not hardcoded.
- **Project** — time-bounded deliverable. **Cross-team container** — attach `ENG` + `DES` when the work spans design + impl. Threshold from Issue: work spans weeks and naturally splits across roles. Lead = the responsible dev (= future Impl Issue assignee). Description required (one paragraph max).
- **Issue** — single assignee, discrete unit.
  - *Inside Project:* role-split into Design Issue (`DES`, assignee = designer) + Impl Issue (`ENG`, assignee = dev). Description minimal or skipped — context lives in Project description.
  - *Outside Project:* ad-hoc (bug / chore / polish). **Description required** — no Project context to lean on. Default for small / one-off work.
- **Sub-issue** — extreme cases only; default: not used. Three valid uses: (a) rare in-scope review gap that must be its own tracked item while still blocking the parent (parent stays in review until sub-issue → `Done`) — **not** the default review outcome, which is checklist comment + bounce (in-scope) or a new standalone `Triage` issue (out-of-scope); (b) explicit blocker ("waiting on X to do Y"; owner = the person being waited on); (c) rare size-split.

### Statuses

**`ENG`**: 11-status set. `ENG` carries issues for both systems (the `System` label, § Labels), and the two walk it differently: see § ENG flow on 2.0 below the table. Where a meaning differs, the row says which system.

| Name | Type | Meaning |
|---|---|---|
| `Triage` | triage | Incoming from non-PM. Sweep needed (§ Invariants). |
| `Backlog` | backlog | Accepted; not scheduled into a cycle. |
| `Todo` | unstarted | Committed in current cycle; not started. |
| `In Progress` | started | Branch / draft PR open, dev working. |
| `In Review` | started | PR open, awaiting code review. On 2.0, set by Linear's GitHub integration when the PR opens. |
| `In Staging` | started | 1.0: merged; deployed to staging. Awaiting designer / QA. Not used on 2.0. |
| `Design Review` | started | 1.0: designer reviewing impl on staging. Not used on 2.0. |
| `QA` | started | 1.0: QA testing impl on staging. 2.0: merged (set by the integration); QA checks it on test once a test build carries it. |
| `Done` | completed | 1.0: released to prod. 2.0: QA checked it on test. What is on prod is read from `FEAT` `Released` and the release tags `prod/v2.<stage>.<build>`, not from `Done`. |
| `Canceled` | canceled | Won't ship. |
| `Duplicate` | duplicate | Same as another issue. |

On 1.0, as these plugins describe it, transitions are manual: the dev walks `In Progress` → `In Review` → `In Staging` and hands off to `Design Review` or `QA` by hand.

#### ENG flow on 2.0

One flow for every `2.0` issue. Linear's GitHub integration is connected to the 2.0 repositories (Core, Surfaces, Proto) and moves the issue; nobody else does, and no agent does:

| Step | Status | Moved by |
|---|---|---|
| Work starts | `Todo` → `In Progress` | the dev |
| A PR that names the issue opens | → `In Review` | Linear's GitHub integration |
| That PR merges | → `QA` | Linear's GitHub integration |
| A test build carries the merge; QA checks it on test | `QA` → `Done` | QA, by hand, after checking |
| QA finds an in-scope problem | `QA` → `In Progress` | QA; the fix's PR then moves it forward again through the integration |

- **A PR names its `ENG-N`** (branch name, title or description) so the integration can find the issue. A PR that names none moves nothing.
- **No agent moves `In Review` or `QA` on a 2.0 issue**, and no agent moves a 2.0 issue to `Done` on its own judgement. If an issue did not move (the PR did not name it, or the integration is not connected for that repository yet), say so to the issue's owner; do not move it by hand in its place.
- **`QA` is a queue, not "on the stand".** Test builds are cut deliberately, not on every merge, so a merged issue waits in `QA` until a build carries it. The build's QA post names the version and the issues now in `QA`; that is when QA picks them up.
- **`Done` is not a release.** A 2.0 release is a test build QA has checked, promoted unchanged; it is recorded on the `FEAT` features (`Released`) and in the release tags `prod/v2.<stage>.<build>` on Core and Surfaces. A `v2.<stage>.<build>` tag alone is a test build, not a release. Linear Releases are not used (they need the Business plan).
- **No `In Staging`, no `Design Review` on 2.0.** The design review of 2.0 screens lives in the repository, not in `ENG` (`D-035`); the `UI` label routes nothing on a 2.0 issue.
- Linear's settings (the integration, its rules) are the tracker owner's to change.

**`DES`** — 7-status set (no `Triage`, no PR / staging / QA gates):

| Name | Type | Meaning |
|---|---|---|
| `Backlog` | backlog | Accepted; designer hasn't picked up. |
| `Todo` | unstarted | Designer self-assigned, ready to start. |
| `In Progress` | started | Designer working on macro. |
| `In Dev Review` | started | Macro ready; dev signing off on implementability. |
| `Done` | completed | Dev approved; `blocks` releases the dependent Impl Issue. |
| `Canceled` | canceled | Won't ship. |
| `Duplicate` | duplicate | Same as another issue. |

**`REQ`** — 5-status set (one per Linear category, each meaningful; no `Triage`):

| Name | Type | Meaning |
|---|---|---|
| `Parked` | backlog | Default on arrival from `ENG`. Return condition in a comment (a date is also set as due date). |
| `Up for review` | unstarted | Raised for the next review: a duplicate landed, or the return condition came due. |
| `Promoted` | started | Work exists in `ENG` / `DES` and the record links it. Open until that work ships. |
| `Delivered` | completed | The linked work reached users. |
| `Declined` | canceled | Not doing it; exactly one decline-reason label. |
| `Duplicate` | duplicate | Same as another record. |

**`FEAT`**: 9 statuses plus Linear's `Duplicate`; the started ones run from development through acceptance.

| Name | Type | Meaning | Moved by |
|---|---|---|---|
| `Triage` | triage | not used since 2026-11-11: findings on 2.0 go to `ENG` `Triage` as `2.0` bugs related to the feature (D-043) | — |
| `Unstaged` | backlog | no stage decided | the seeding; Artem for a new feature |
| `Planned` | unstarted | in a stage, nothing built | Artem, when he gives it a stage |
| `In development` | started | some mark has left `none` / `no` | the seeding, then the registry sync |
| `Ready for QA` | started | opened: the test stand runs a build that shows it | `cutting-a-test-build` (`events-release` plugin), after a green build: a feature open on the test stand that QA has not been given yet (the build opens it on test, or an earlier red build did) and its verdict shows green, and a `QA failed` feature whose fix the build carries |
| `QA failed` | started | QA found an in-scope problem, written in a comment | QA |
| `QA passed` | started | QA accepted it | QA |
| `Released` | completed | open in production | the `releasing` skill (`events-release` plugin), right after the prod apply of the build that opens it on prod, the whole scope (invitations move nothing; a feature open on test only is not in scope) |
| `Not porting` | canceled | a 1.0 behaviour 2.0 does not carry; the reason in the description | Artem |
| `Duplicate` | duplicate | Linear's own: same as another feature | anyone |

### Labels

**`ENG`:**

| Label | Casing | Set by | When |
|---|---|---|---|
| `bug` / `feature` / `chore` / `tech-debt` | lowercase | PM — at create (own issues) or at Triage sweep (incoming) | Mandatory exactly-one. Linear **label group** `Type` enforces mutual exclusion natively. |
| `1.0` / `2.0` | as written | Reporter if they know it, else PM at Triage sweep; PM at create | Mandatory exactly-one, label group `System`: which Events system the issue is about (1.0, the current Firebase product; 2.0, the new system). An issue touching both takes the system where it is fixed. Linear cannot require a label; the sweep does not let an issue leave `Triage` without `System` and `Type` (D-043). |
| `UI` | all caps | PM at create | Impl Issue changes the UI and needs a `Design Review` pass (1.0; on 2.0 it routes nothing, § ENG flow on 2.0). Assignee can dispute via comment + label removal. |
| `Design approved` | Title case | Designer | Set on `Design Review` → `QA` approve (1.0). Survives bounces: a later QA reject doesn't undo it. |
| `QA approved` | Title case | QA | Set on `QA` → `Done` approve. Survives bounces. |

Area labels are **not pre-created**. Add organically if filtering pressure shows up.

**`DES`:**

| Label | Casing | Set by | When |
|---|---|---|---|
| `Dev approved` | Title case | Dev | Set on `In Dev Review` → `Done` approve. Marks design as implementation-ready. |

No Type group on `DES`. No `UI` (design issues are by definition UI).

**`REQ`:** decline reasons only, set with `Declined`: `no demand`, `outside product`, `no capacity`, `answered by 2.0`. No Type group, no area labels.

**`FEAT`:** five single-select groups, derived from the code and never set by hand: `core` (yes / no), `ui` (none /
partial / yes), `wired` (none / partial / yes), `tests` (green / red / none), `design` (approved / pending / none, from the screens' design review). A feature with no console element has
no `ui` or `wired`. One mark has a fixed point where it is set: `tests`, from a test build's verdict, by
`cutting-a-test-build` on a feature it moves to `Ready for QA` for the first time. No tool derives the others yet, so
they can lag the code: read them as of their last update, and report one that contradicts a build instead of setting it. A sixth group, `iteration` (`iteration: Alpha 1`, ...), names the iteration that opened the
feature; `cutting-a-test-build` sets it on the features a test build opens (such a build starts an iteration, numbered
within its stage), never a role plugin and never by asking for a name. Project label `area` marks the area projects.

### Priority

Linear native 0–4: `0` None / `1` Urgent / `2` High / `3` Medium / `4` Low. Real field, **not** encoded in backlog order.

- **Project priority** — coarse, intuition-based dashboard signal.
- **Issue priority** — default `Medium`. Extremes (`Urgent`, `Low`) for actual edge cases.

### Blocking relations

- **Design Issue → `blocks` → Impl Issue.** PM sets at create time when making a Project pair. Design must reach `Done` for the relation to release Impl from being blocked.
- **Sub-issue bugs from review** (extreme case — see § Entity gradient) implicitly block their parent (parent stays in review status until all sub-issues close).
- `blockedBy` / `blocks` on `save_issue` are **append-only** — to remove a relation use `removeBlockedBy` / `removeBlocks`. See § MCP-tool guide.

### Saved views (human entry points)

The team's curated Linear views (per ontology canon § 7): **Triage**, **My active** (assignee = me, active statuses), **Current cycle**, **By Project**, **In flight** (`In Review` / `In Staging` / `Design Review` / `QA`). These are human board entry points — agents reconstruct the same slices with `list_issues` filters and don't depend on the views existing.

### Issue titles — verb-led imperatives

Every Issue title is an imperative naming its own deliverable, standalone-readable. The verb carries the role: Design Issues start with a design verb (`Design`, `Prototype`, `Explore`) + design scope; Impl and ad-hoc issues start with a build verb (`Add`, `Build`, `Support`, `Fix`, `Migrate`) + the shippable behaviour. No ` — design` / ` — impl` suffixes, no duplicating the Project name across a pair. E.g. `Design team rename flow & settings UI` / `Add custom team names to event settings`.

### Brevity rule (descriptions)

One paragraph at most on Project and on out-of-Project Issues. **In-Project Issues:** description minimal or skipped — context lives in the Project description. Detail belongs in linked design docs, PR descriptions, or comments, not in the canonical entity body. Never edit a description to reflect status (status lives in state + comments).

## Invariants

These hold across the entire tracker. Violations break downstream conventions.

1. **No reassignment on review handoff.** Assignee = owner (the actor who carries the issue to `Done`), never the reviewer. Design Issue assignee = designer all the way; Impl Issue assignee = dev all the way. Reviewers communicate via comment + @-mention; status transitions are made by whoever's call it is (owner moves work into a review state; reviewer approves / rejects). Rationale: "what am I on the hook for" dashboards must answer *who delivers*, not *who looked at it most recently*.
2. **Triage routing: `ENG`, and `FEAT` apart.** All non-PM-created `ENG` issues land in `Triage`. PM sweep (daily or as items arrive) sets priority, type label, `System` label, project, assignee, then transitions to `Backlog` (or `Todo` + cycle if pre-committed). PM-created issues skip `Triage`. `DES` has no `Triage` — ad-hoc design requests come via Slack and the PM creates the issue directly in `Backlog`. A Triage item the team deliberately does not take is **moved to `REQ` as `Parked`** with a return condition; it is never left in `ENG` `Backlog`, which holds only work the team intends to do. `ENG` `Triage` is the one way in for both systems: a finding on 2.0 is an `ENG` issue labelled `2.0` and related to its `FEAT-N`; `FEAT` holds features only and its `Triage` is not used (D-043).
3. **`UI` label semantics.** PM sets `UI` at creation when the Impl Issue changes the user interface and needs a `Design Review` pass. The assignee (dev) can dispute via comment + label removal; PM should not silently re-set it. Lives outside the `Type` group.
4. **Marker labels persist across bounces.** `Design approved`, `QA approved`, `Dev approved` survive when an issue bounces back to `In Progress` from a later review. On 1.0 the next `In Staging` skips the already-cleared phase unless the relevant surface actually changed again. Re-entry doesn't redo passed gates.
5. **Tracker language is English.** All tracker content — titles, descriptions, comments — is written in English, regardless of the conversation language around it. The tracker is the English-language canonical record; Slack and meetings can be Russian. Items that arrive in Russian (e.g., Triage submissions) get translated when processed.
6. **`FEAT` statuses have owners.** QA moves `Ready for QA` to `QA passed` or `QA failed` and files findings into `ENG` `Triage`; Artem
   sets `Unstaged` and `Planned` (the stage), `Not porting`, and closes an opened feature back to `In development`;
   `In development`, `Ready for QA` and `Released`, the `iteration` label and every mark are an agent's at a sync
   point or in the iteration and release procedures (`Ready for QA` and the `tests` mark that goes with a first
   opening: `cutting-a-test-build`, after a green build; `Released`: the `releasing` skill, after the prod apply);
   `Duplicate` is anyone's. A role plugin never sets a mark by hand.
7. **2.0 statuses on `ENG` follow the code.** Linear's GitHub integration moves a `2.0` issue to `In Review` and
   `QA`; QA moves it to `Done` after checking it on test. No agent makes the integration's moves in its place
   (§ ENG flow on 2.0).

## MCP-tool guide

### Always scope by team

Pass `team: "Events Engineering"`, `team: "Events Design"`, `team: "Feature requests"` or `team: "Features"` (or the team UUID — see § Map) on every list / get tool that accepts it. Without it, queries pull workspace-wide, including `Artem Personal` and any other private teams. Moving an issue between teams is `save_issue` with `id` plus the target `team` and an explicit `state` (e.g. `team: "Feature requests", state: "Parked"`); the identifier changes and the old one redirects.

### `list_issues`

- `state` accepts type or name: by type `state: "started"` covers `In Progress` + `In Review` + `In Staging` + `Design Review` + `QA` (5 statuses) on `ENG`; by name use the exact status string (`"Design Review"`, `"In Staging"`).
- `assignee` — pass the `displayName`, name, email, or UUID (resolve via § Map → Team or `list_users`). `"me"` also valid.
- `priority`: `1` Urgent, `2` High, `3` Medium, `4` Low.
- `cycle` — by name, number, or ID. For "current cycle on ENG" first fetch via `list_cycles teamId:<UUID> type:"current"` (see gotcha below).
- `label` — bare label name (`"bug"`, `"UI"`, `"Design approved"`).
- `project` — by name, ID, or slug.
- `query` — searches title + description.

### `save_issue` — create

Required for create: `team`, `title`. Common pattern:

- `team: "Events Engineering"` or `team: "Events Design"`.
- `title`, `description` (one paragraph for in-Project; fuller for out-of-Project).
- `state: "Backlog"` (PM-created skips Triage). For an immediate cycle commit, use `state: "Todo"` + `cycle: "<n>"`.
- `priority: 3` (Medium default).
- `assignee: "<displayName>"` — resolve from § Map → Team or `list_users`. **Not** `assigneeId`.
- `project: "<name>"` when inside a Project.
- `labels: ["bug", "2.0"]` on `ENG`: one `Type` (`bug` / `feature` / `chore` / `tech-debt`) and one `System` (`1.0` / `2.0`). Bare label names, no `Type/` or `System/` prefix even though Linear renders the groups.
- Add `"UI"` to the labels array when the Impl Issue changes the UI.
- `blocks: ["ENG-12"]` / `blockedBy: ["DES-7"]` for cross-team dependency.

### `save_issue` — update

- Pass `id` (e.g. `"ENG-3"`). Omitting `id` creates a new issue.
- **Status transitions go through `state`** — `state: "Done"` / `"In Progress"` / `"Design Review"` etc. Accepts state type (`"completed"`), name, or ID.
- `labels` is **replace-semantics** — passing `labels` overwrites the issue's whole label set. Re-send the existing labels plus your addition (e.g. existing + `"Design approved"`), or you'll silently wipe the `Type` label / `UI` / earlier markers.
- `blockedBy` / `blocks` / `relatedTo` are **append-only** (contrast `labels` above) — passing them again does **not** replace the set. Use `removeBlockedBy` / `removeBlocks` / `removeRelatedTo` to remove. This avoids silently wiping someone else's added relation.

### `save_project`

- Create: `name` + at least one of `addTeams` / `setTeams`. For cross-team Projects: `addTeams: ["Events Engineering", "Events Design"]`.
- `lead: "<displayName>"` — the responsible dev (= future Impl Issue assignee).
- `addInitiatives: ["<initiative name>"]` to attach to an initiative (resolve the name via `list_initiatives`). Projects can also live without an initiative.
- `description` — one paragraph (brevity rule).
- `priority: 0–4` — coarse, intuition-based.

### `save_comment`

- `issueId: "ENG-12"` + `body` for a top-level thread.
- `parentId: "<comment-id>"` for a reply.
- `@-mention` syntax: `@displayName` (e.g. `@<dev displayName>`). Resolve `displayName` per § Map → Team or `list_users`.

### `list_cycles` gotcha

`list_cycles` requires `teamId` (UUID), **not** the team key or name. Pass the UUID from the Map section:

- `ENG`: `23ad419d-cc6f-423d-a7f7-18cccb2833cc`
- `DES`: `3088ba1c-456d-4357-af55-ec4b288480bc` (cycles not used on `DES`; expected to return `[]`).

`type: "current"` returns the active cycle; `"next"` and `"previous"` exist too. Omit `type` for the whole list.

### Initiative deletion gotcha

There is **no `delete_initiative`** MCP tool. Initiative deletion is UI-only in Linear; don't try to delete one via MCP.

### String encoding

Per the linear-server MCP server instruction: pass content with **literal newlines and special characters**, not escape sequences (e.g. write real newlines in a markdown body, not `\n`). Applies to `description` and `body`.

## Provenance

This skill is self-contained: the catalog, ontology, and invariants above are the operating canon, with no external file dependency — it behaves the same in any workspace where it's installed. It was originally distilled from design docs in the tracker-owner's workspace (an events-tracker ontology design and an events delivery-flow design). If the host workspace still carries those and they conflict with this skill, treat the fuller doc as authoritative and patch the skill; otherwise this skill is the reference. Flag any discrepancy in chat when surfaced.
