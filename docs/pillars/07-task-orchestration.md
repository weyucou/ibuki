# Pillar 7 — Task Orchestration

Locked design for ibuki-native tasks: issue-like work items that belong to a project and cite the locked spec version and `requirements[]` they implement. Humans and agents create, claim, transition and comment on tasks over MCP. A claim is a lease. Every change is a pillar 8 event, and the `Task` row is a projection of those events.

Sourced from [issue #25](https://github.com/weyucou/ibuki/issues/25), its working answers, and the research entries [`agent-task-tracker-design.md`](https://github.com/weyucou/research-playbook/blob/main/software-engineering/agent-task-tracker-design.md) ([research-playbook#92](https://github.com/weyucou/research-playbook/issues/92)) and [`requirements-spec-traceability-for-agents.md`](https://github.com/weyucou/research-playbook/blob/main/software-engineering/requirements-spec-traceability-for-agents.md). Grounded against `weyucou/ibuki-backend@main` (`ca48e0d`), the `Project` PR [ibuki-backend#55](https://github.com/weyucou/ibuki-backend/pull/55) (merged 2026-12-07 as `f777794`), `mcp` 1.27.1, `asgiref` 3.11.1, [`kicore/flow_metrics.py`](https://github.com/weyucou/ellen-core/blob/main/kicore/flow_metrics.py), sops [`procedures/issue-lifecycle.md`](https://github.com/weyucou/sops/blob/main/procedures/issue-lifecycle.md), and the live `weyucou/task-management` repo on 2026-12-05.

## Status

| Item | State |
|---|---|
| Working answers 1–7, below | locked: the answer window closed 2026-12-04 22:00 UTC with no reply |
| [Event envelope](#events-pillar-8-contract) | locked in [pillar 8 § Event envelope](08-event-log-flow-metrics.md#event-envelope), which wins on conflict (answer 5) |
| [D1](#decisions) — imported tasks may be unlinked | default stands unless a `**DECISION**` comment on #25 overrides it |
| [D2](#decisions) — an agent's `done` is verified through GitHub REST | default stands, as D1 |
| [D3](#decisions) — `in-client-review` is always available | default stands, as D1 |

Data model, states, leases, event types and MCP contracts are **locked**. The envelope fields around the events are #26's. The [child issue split](#child-issue-split) lists what each child depends on.

Working answers ([#25](https://github.com/weyucou/ibuki/issues/25)):

1. Every `task` cites ≥1 requirement. A `chore` (dependency bumps, CI, housekeeping) may cite none, and coverage lists it apart.
2. A lease lasts 30 minutes, and any write by its holder renews it. An expired lease makes the task claimable. Before expiry only a human breaks a lease, which records `lease_broken`.
3. A newer spec version that drops a cited requirement flags the task. Nothing closes or re-points it automatically.
4. Agents stop at `in-review`. `done` takes a human, or a merged PR on record.
5. #25 and #26 are drafted together. #26 owns the event envelope and locks first on conflict.
6. The GitHub import takes open issues only.
7. Relations in v1 are `blocks` / `blocked_by` and `parent` / `child`.

## What grounding changed

1. **`ApiToken` has no user and no role.** `tenants/models.py` ships `ApiToken(tenant, token_hash, is_active, created_at, revoked_at)`; pillar 2's `Token(user, role)` was never built. Answers 2 and 4 tell a human from an agent, so `ApiToken` gains `principal_kind` (`agent` | `human`, default `agent`), set in Django admin or by `issue_token --principal-kind`.
2. **The actor is the token.** `actor = token:<ApiToken.pk>`, the form of pillar 4's `cut_by`. `mcp_server/auth.py` resolves the `ApiToken` but binds only its tenant, so `mcp_server/context.py` gains `current_token()`. Pillar 4 child 4 needs the same function: whichever child lands first adds it, and the other reuses it.
3. **Requirements are `{source, id}` pairs** ([`docs/schema.md`](../schema.md#field-reference)), not bare ids. A task cites a subset of the `requirements[]` in its locked `SpecVersion.content`.
4. **Events are per-domain tables today.** `ProposalEvent` is append-only at the application layer only, and #26 has no doc yet. This doc names the task event types and payloads inside a provisional envelope.
5. **The backend has no GitHub API client.** `conformance/code_loader.py` runs `git clone`. The D2 merged-PR check and the import add the first client.
6. **No `TenantScopedManager` exists**, on `main` before or after #51's PR merged (`f777794`). Isolation follows the shipped pattern: every query filters on `tenant=current_tenant()`, and `save()` calls #51's `assert_project_in_tenant`.
7. **GitHub history breaks the state machine.** `task-management#3` went `backlog → in-progress`; `#66`–`#68` went `planned → in-review`. kicore starts lead time at the first board status change: `#64` was created 2026-06-16 and first got a status on 2026-07-29. The import therefore replays column history as it happened, with GitHub's times.

Changes from the issue's implementation plan (2026-12-05):

| Plan | Locked | Where |
|---|---|---|
| a `lease_renewed` event | renewals write no event: one per heartbeat floods the stream (research → Pitfalls) | [Leases](#leases) |
| `createdAt` → `task_created`; first status change → `task_transitioned` | first status change → `task_created`, with `createdAt` in its payload: kicore's lead-time start | [GitHub import](#github-import) |
| drop every `ellen:*` and `action:*` label | drop the four labels that restate a column or a claim; keep stop labels such as `ellen:manual-only` | [GitHub import](#github-import) |
| cutover gated on `#66`–`#68`, on the premise that archiving freezes their PRs | their PRs live in the `cookiecutter-smb-*` repos. The gate is `task-management`'s own open PRs, #31 and #40 | [First import](#first-import-weyucoutask-management) |
| backward move `in-review → in-progress` only | adds the SOP rejects `in-review → planned` and `in-client-review → planned` | [States](#states-and-transitions) |
| no tool writes `task_updated` or `task_retargeted` | adds `ibuki.update_task` and `ibuki.retarget_task` | [MCP](#mcp-tool-contracts) |
| `task_coverage(project, spec_version)` | `task_coverage(spec_id, version?)`: a by-id call takes no `project` | [MCP](#mcp-tool-contracts) |
| `Task.spec_version` `PROTECT` | `RESTRICT`, so a tenant delete still cascades until a task has events; pillar 8's `PROTECT` on `Event.tenant`/`project` then blocks it ([pillar 8 § Event envelope](08-event-log-flow-metrics.md#event-envelope)) | [Data model](#data-model) |
| conditional upsert on `TaskLease` | a `Task` row lock opens every write | [Leases](#leases) |
| `TenantScopedManager` | explicit `tenant=` filters (fact 6) | [Data model](#data-model) |

## Architecture decisions

| Concern | Decision | Rationale |
|---|---|---|
| Module home | `backend/tasks/` Django app in `weyucou/ibuki-backend` | One app per pillar, as `proposals`, `conformance` and `releases` |
| Public identifier | `Task.task_id` is a UUID generated in Python before insert. `<project>#<number>` is the display handle | The stream id must exist before its first event. A UUID leaks no other tenant's volume |
| Projection | Inline: each event and its `Task` row update share one `transaction.atomic()` | Claims and transitions read consistent state, and the log stays the source of truth (research → Event Sourcing) |
| Lease storage | `TaskLease` is coordination state beside the log. The log records claims, releases and breaks; a renewal moves `expires_at` only | An event per heartbeat floods the stream |
| Concurrency | Every write opens with `Task.objects.select_for_update().get(...)` | One lock per task serialises its writes: a claim race has one winner, and a fenced write cannot interleave with a takeover. Writes to different tasks never contend |
| Clock | Lease expiry compares with the database clock, `django.db.models.functions.Now()` | Agent and app-server clocks drift |
| Numbering | `TaskCounter(project, last_number)`, locked inside the create transaction | A `Project` field would contend with pillar 4's `select_for_update(nowait=True)` on the project row and fail cuts with `CONCURRENT_CUT` |
| Idempotency | Every write tool except `renew_lease` takes `idempotency_key`, unique per tenant and stored on its event | MCP re-issues a lost call under a new request id, so only an argument detects a duplicate |
| Error transport | A refusal is a result with `isError: true`, and `{"error": {code, message}}` in `structuredContent` | MCP tool-execution errors are results a model can act on. `error` is the key the shipped tools use |
| Tool sync/async | ORM-touching tools are `async`; the transactional service runs under `sync_to_async(..., thread_sensitive=True)`. The D2 GitHub call runs before it, off that thread | FastMCP runs sync tools in the event loop (`SynchronousOnlyOperation`). The `/mcp` mount bypasses Django's `ASGIHandler`, so no MCP request opens a `ThreadSensitiveContext`: every `thread_sensitive=True` call in the process shares one thread, and a network call inside it stalls every MCP request's ORM calls |
| Admin | Read-only for every `tasks` model | An admin edit changes a row without an event: drift |
| Wire contract | pydantic models in `tasks/schemas.py`; `TaskErrorCode` is a `StrEnum` with SCREAMING values | Matches `ReleaseErrorCode` and `CheckErrorCode` |

## Data model

`backend/tasks/models.py`

```python
class Task(models.Model):
    task_id = UUIDField(default=uuid4, editable=False, unique=True)  # public; the event stream id
    tenant = FK(Tenant, on_delete=CASCADE, related_name="tasks")
    project = FK(Project, on_delete=RESTRICT, related_name="tasks")
    number = PositiveIntegerField()                                   # per project, from TaskCounter
    kind = CharField(max_length=16, choices=TaskKind.choices)         # task | chore
    title = CharField(max_length=256)
    body = TextField(blank=True)                                      # ≤ 65,536 chars, validated in schemas.py
    state = CharField(max_length=24, choices=TaskState.choices)       # see States and transitions
    resolution = CharField(max_length=16, choices=Resolution.choices, blank=True)  # completed | not_planned | duplicate; done only
    spec_version = FK(SpecVersion, null=True, on_delete=RESTRICT)     # null only for a chore, or D1
    requirements = JSONField(default=list)                            # [{source, id}] ⊆ spec_version's requirements[]
    parent = FK("self", null=True, on_delete=RESTRICT, related_name="children")
    duplicate_of = FK("self", null=True, on_delete=RESTRICT, related_name="duplicates")
    labels = ArrayField(CharField(max_length=50), default=list)
    pr_url = URLField(blank=True)                                     # https://github.com/<owner>/<repo>/pull/<n>
    origin = CharField(max_length=16, choices=TaskOrigin.choices)     # native | github_import
    version = PositiveIntegerField()                                  # stream_version of the last event applied
    created_at = DateTimeField()                                      # task_created.occurred_at
    updated_at = DateTimeField()                                      # last event's recorded_at
    # UniqueConstraint(project, number); Index(project, state); GinIndex(requirements)

class TaskLease(models.Model):        # coordination state; see Leases
    task = OneToOneField(Task, primary_key=True, on_delete=CASCADE, related_name="lease")
    holder = CharField(max_length=64, null=True)   # token:<pk>; null = free
    epoch = PositiveBigIntegerField(default=0)     # fencing token; never reset
    expires_at = DateTimeField(null=True)          # null while held = a human's lease, no expiry

class TaskRelation(models.Model):     # answer 7: blocks is the one stored type
    tenant = FK(Tenant, on_delete=CASCADE)
    from_task = FK(Task, on_delete=CASCADE, related_name="blocking")
    to_task = FK(Task, on_delete=CASCADE, related_name="blocked_by")
    type = CharField(max_length=16, default="blocks")
    # UniqueConstraint(from_task, to_task, type)

class TaskExternalRef(models.Model):  # backs the idempotent import
    tenant = FK(Tenant, on_delete=CASCADE)
    task = FK(Task, on_delete=CASCADE, related_name="external_refs")
    source = CharField(max_length=16)              # github
    external_id = CharField(max_length=64)         # the issue's GraphQL node id
    url = URLField()
    # UniqueConstraint(tenant, source, external_id)

class TaskCounter(models.Model):      # per-project number allocator
    project = OneToOneField(Project, primary_key=True, on_delete=CASCADE)
    last_number = PositiveIntegerField(default=0)
```

- `blocked_by` is the reverse read of `blocks`, and `child` of `parent`. Both ends of a relation, a `parent` and a `duplicate_of` are in one project. A self-block and a `parent` cycle are refused. A `parent` change also locks the project's `TaskCounter` row, so two concurrent re-parentings cannot close a cycle between them.
- A `kind=task` row has a `spec_version` and ≥1 requirement (answer 1). A `chore` may have neither; a chore that cites a spec passes the same checks. D1 extends the exemption to `origin=github_import`.
- `spec_version` is locked and belongs to the task's project. Each cited requirement appears in its `content["requirements"]`. A version without `requirements[]` (schema v0.1.0, or v0.2.0 with none) cannot anchor a `task`: file a `chore`, or re-propose the spec with requirements.
- `RESTRICT` on `project` and `spec_version`: a project or spec version that a task cites cannot be deleted, yet a tenant delete cascades through, because the same cascade deletes the tasks. That holds only until a task has events: `Event.tenant` and `Event.project` are `PROTECT` ([pillar 8 § Event envelope](08-event-log-flow-metrics.md#event-envelope)), so a tenant or project with task events cannot be deleted. `RESTRICT` stays, since the event FKs are what block the delete. [Pillar 2](02-mcp-server-tenant-auth.md#uniqueness-keys) gives `Spec.project` the same reasoning.
- `Task.save()` calls `assert_project_in_tenant(self.project, self.tenant_id)` from #51. The guard compares the row with itself, so it holds in the admin and in the import command, where no request tenant is bound.
- Every MCP query filters on `tenant=current_tenant()`.

## States and transitions

States: `backlog`, `planned`, `in-progress`, `in-review`, `in-client-review` (the SOP's optional column, D3), `done`. `done` means completed or no longer requiring action, as in the SOP; `resolution` says which.

Lease column: *holder* = the caller passes the `lease_epoch` of the live lease it holds. *free* = refused with `LEASE_HELD` while another principal holds a live lease, for a human as for an agent.

| From → To | Actor | Lease | Notes |
|---|---|---|---|
| `backlog` → `planned` | any | free | |
| `planned` → `backlog` | any | free | |
| `planned` → `in-progress` | any | holder | claim first |
| `in-progress` → `in-review` | any | holder | records `pr_url` when given; ends the lease (hand-off to the reviewer) |
| `in-progress` → `planned` | any | holder, or free | SOP "return": give the task up |
| `in-review` → `in-progress` | any | holder | rework: claim first |
| `in-review` → `planned` | any | free | SOP "reject" |
| `in-review` → `in-client-review` | human | free | D3 |
| `in-client-review` → `planned` | human | free | SOP client reject |
| `in-review`, `in-client-review` → `done` (`completed`) | human | free | |
| `in-review` → `done` (`completed`) | agent | free | needs a verified merged `pr_url` (D2) |
| any open state → `done` (`not_planned` \| `duplicate`) | human | free | `duplicate` needs `duplicate_of` |
| `done` → `backlog` | human | free | reopen; clears `resolution` and `duplicate_of` |

- Every transition is compare-and-set on `from`. A task no longer in `from` returns `STATE_CONFLICT` with its current state.
- Entering `in-progress` keeps the lease. Every other transition ends it in the same transaction, with no separate event. The lease it ends is the caller's own or an expired one: another principal's live lease refuses the transition, and a human [breaks it](#leases) first.
- `resolution` is required with `to=done` (`RESOLUTION_REQUIRED`) and refused otherwise. `duplicate` also needs `duplicate_of`: another task in the same project. `pr_url` is accepted on `→ in-review` only.
- An edge missing from the table returns `INVALID_TRANSITION`. An agent on a human edge gets `HUMAN_REQUIRED`.
- On a `done` task only comments, `update_task` and the human reopen apply. `claim_task` and `retarget_task` return `TASK_DONE`.
- The transition does not run `ibuki.check`: an LLM call inside it breaks the README's no-LLM-in-the-write-path rule. The reviewer runs `ibuki.check` against the task's `spec_version`.
- The table governs MCP writes. Imported history is recorded as it happened ([GitHub import](#github-import)).

## Leases

Answer 2, with the research entry's fencing model.

- **Live.** A lease is live while `holder` is set and `expires_at` is null or later than the database's `Now()`. Otherwise it is free.
- **Claim.** `claim_task` takes a free lease: `epoch += 1`, `holder = token:<pk>`, and `expires_at = Now() + 30 min` for an agent or `null` for a human, who sends no heartbeats. It records `task_claimed`. A claim does not change state. A live lease held by another principal returns `LEASE_HELD` with `holder` and `expires_at`. A repeat claim by the live holder returns the same epoch with a renewed `expires_at`, writing no event.
- **Renewal (heartbeat).** `renew_lease`, and every write that carries the live lease's `lease_epoch`, set `expires_at = Now() + 30 min`. Renewals write no event. Renew every 10 minutes (TTL / 3) to survive one lost heartbeat. A human's lease has nothing to renew.
- **Fencing.** A write that carries `lease_epoch` applies only when the caller holds the live lease at that epoch; otherwise `LEASE_LOST`, and the caller stops work. A stale epoch gets `LEASE_LOST` even under another principal's lease. *holder* edges require `lease_epoch`. A comment is fenced only when it carries one: `comment_task` with a stale `lease_epoch` returns `LEASE_LOST`, and without one no lease refuses it. The epoch never resets, so a holder from an earlier claim cannot write after a release and a new claim. `release_task` by a human is the one exception, below.
- **Another principal's lease.** While another principal holds a live lease, every transition returns `LEASE_HELD`, a human's included: a *free* edge would end that lease silently, and a *holder* edge needs the caller's own. An agent's `update_task` and `retarget_task` are refused the same way. A human ends the lease explicitly first: `release_task` records `lease_broken`, and the transition then applies, after a `claim_task` on a *holder* edge. A human's `update_task` and `retarget_task` leave the lease in place, so they are not refused. Neither is a comment without `lease_epoch`.
- **Expiry and takeover.** Expiry writes no event: it is derived from time. The next `claim_task` takes the task over, and its `task_claimed` names the `previous_holder`.
- **Release and break.** `release_task(lease_epoch)` ends the live lease at that epoch. By its holder it records `task_released`. By a human who does not hold it, it records `lease_broken`: before expiry only a human breaks a lease, and passing the epoch `get_task` showed breaks exactly the lease the human inspected. By an agent that does not hold it: `LEASE_HELD`. An epoch that is not the live lease's: `LEASE_LOST`. The state stays either way, and another principal may claim and continue. To give a task back instead, transition `in-progress → planned`.
- **Atomic claim.** Every write opens `transaction.atomic()`, locks the task row with `select_for_update()`, then checks state and lease, appends the event and updates the projection. Two racing claims serialise on that lock: the second sees a live lease and gets `LEASE_HELD`. A fenced write and a takeover serialise the same way, which closes the zombie-write race the research reproduced. `UNIQUE(stream, stream_version)` is the backstop.
- **Identity.** One token is one holder. Two processes sharing a token share its leases and can overwrite each other's work; issue one token per agent. A different agent identity is a different token, so it gets `LEASE_HELD` like any other principal.
- **Beyond the database.** Fencing stops at ibuki: a zombie can still push to its branch. Review checks that the PR came from the current claim.
- `claim_next` (`FOR UPDATE SKIP LOCKED`) is out of v1. An agent lists `claimable=true` tasks and claims one; the loser of a race picks another.

## Events (pillar 8 contract)

The envelope below is the provisional draft. [Pillar 8 § Event envelope](08-event-log-flow-metrics.md#event-envelope) locks it and wins on conflict (answer 5).

| Field | Type | Notes |
|---|---|---|
| `id` | bigint identity | insert order only; transactions commit out of insert order, so nothing uses it as a checkpoint |
| `event_id` | UUID | |
| `tenant`, `project` | FK | `PROTECT`: a tenant or project with events cannot be deleted |
| `stream` | text | `task:<task_id>` |
| `stream_version` | int | gapless per stream; `UNIQUE(stream, stream_version)` |
| `type` | text | below |
| `schema_version` | int | payload version. Upcast on read; never edit an event |
| `actor` | text | `token:<pk>`; on import `github:<login>` or `system:import_github_issues` |
| `actor_kind` | text | `agent` \| `human` (the token's `principal_kind` at write time) \| `github` \| `system` \| `llm` (pillar 8's `proposal_judged` only; task events never use it) |
| `correlation_id` | UUID | the MCP `request_id`; shared by every event one call writes |
| `occurred_at` | timestamptz | when it happened; defaults to the database clock (`Now()`), and only the import passes its own, GitHub's time. Metrics read it |
| `recorded_at` | timestamptz | database clock at insert (`Now()`) |
| `idempotency_key` | text | `UNIQUE(tenant, idempotency_key)`; `import:github:<node_id>` on import |
| `request_fingerprint` | text | SHA-256 of the tool name and canonical arguments, key excluded |
| `payload` | jsonb | below |

One tool call writes at most one event. Unset optional fields are omitted from the payload.

| Type | Written by | Payload |
|---|---|---|
| `task_created` | `create_task`, import | `number`, `kind`, `title`, `body`, `state`, `spec_version` (`{spec_id, version}` \| null), `requirements`, `parent`, `labels`, `origin`; import adds `source_created_at`, and `resolution` when `state` is `done` ([pillar 8 § Task events](08-event-log-flow-metrics.md#task-events)) |
| `task_updated` | `update_task`, import (relations) | the changed fields only: `title`, `body`, `labels`, `parent`, `blocks_added`, `blocks_removed` |
| `task_retargeted` | `retarget_task` | `from_spec_version`, `spec_version`, `requirements` |
| `task_claimed` | `claim_task` | `epoch`, `expires_at` (null for a human), `previous_holder` (takeover only) |
| `task_released` | `release_task` by the holder | `epoch`, `comment` |
| `lease_broken` | `release_task` by a human | `epoch`, `previous_holder`, `comment` |
| `task_transitioned` | `transition_task`, import | `from`, `to`, `resolution`, `duplicate_of`, `pr_url`, `comment`, `pr_verification` (`{merged_at, checked_at}`, D2) |
| `task_commented` | `comment_task`, import | `body` |
| `task_imported` | import | `url`, `node_id`, `dropped_labels`, `unmapped` |

**Task state is a projection.** Replay folds one stream in `stream_version` order:

- `task_created` starts the row, always as `stream_version` 1. One in `done` also sets `resolution`. `task_updated` and `task_retargeted` overwrite the fields they name; `blocks_added` and `blocks_removed` edit `TaskRelation`.
- `task_transitioned` sets `state`. Entering `done` sets `resolution` and `duplicate_of`; leaving it clears both. `pr_url` is set when present. Every `to` except `in-progress` clears the lease holder.
- `task_claimed` sets the lease holder (the actor) and epoch. `task_released` and `lease_broken` clear the holder.
- `task_commented` and `task_imported` change nothing but `version`.
- Every event sets `version = stream_version`. `created_at` is `task_created.occurred_at`; `updated_at` is the last event's `recorded_at`.

The drift test asserts that replay equals the stored `Task` row, its `TaskRelation` rows, and the lease's `holder` and `epoch`. `expires_at` is outside the comparison because renewals are not logged.

#26's flow metrics read `task_created` (`state`, `resolution`, `occurred_at`) and `task_transitioned` (`to`, `resolution`, `occurred_at`); a `task_created` is the move into its `state` ([pillar 8 § Definitions](08-event-log-flow-metrics.md#definitions)): cycle time runs from the first `in-progress` to the last `done`, lead time from `task_created.occurred_at` to the last `done`, as `kicore/flow_metrics.py` defines them.

## MCP tool contracts

Shared shapes, pydantic in `tasks/schemas.py` (`extra="forbid"`):

```python
class SpecVersionRef(BaseModel): spec_id: int; version: PositiveInt
class Requirement(BaseModel):    source: Literal["mther", "github", "manual"]; id: str  # 1–200 chars, as docs/schema.md
class Lease(BaseModel):          holder: str; epoch: PositiveInt; expires_at: datetime | None  # None: a human's lease
class Comment(BaseModel):        event_id: UUID; actor: str; body: str; occurred_at: datetime
class AllowedTransition(BaseModel): to: TaskState; needs: list[Literal["free_lease", "lease", "merged_pr"]]

class TaskSummary(BaseModel):
    task_id: UUID; project: str; number: int; kind: TaskKind; title: str
    state: TaskState; resolution: Resolution | None; labels: list[str]
    spec_version: SpecVersionRef | None; lease: Lease | None       # lease: live leases only
    flags: list[Literal["requirement_removed", "spec_superseded"]]; updated_at: datetime

class TaskDetail(TaskSummary):
    body: str; requirements: list[Requirement]; parent: UUID | None; children: list[UUID]
    blocks: list[UUID]; blocked_by: list[UUID]; duplicate_of: UUID | None; pr_url: str | None
    origin: TaskOrigin; version: int; created_at: datetime
    comments: list[Comment]                                        # all of them, oldest first
    allowed_transitions: list[AllowedTransition]
```

Limits: `title` 1–256 characters; `body` and `comment` ≤ 65,536 (GitHub's limits, so an import fits); ≤ 100 `labels` of ≤ 50 characters; ≤ 100 `requirements`, the schema's cap; `idempotency_key` 16–255 characters, not starting with `import:`. The [GitHub import](#github-import) reserves that prefix, so no MCP write can take an import's key.

The tenant comes from the token, and no tool takes `tenant`. A tool that addresses a task by `task_id` takes no `project` ([pillar 2 → Project selection](02-mcp-server-tenant-auth.md#project-selection)).

| Tool | Required | Optional | Returns |
|---|---|---|---|
| `ibuki.create_task` | `project`, `title`, `idempotency_key` | `body`, `kind` (default `task`), `spec_version`, `requirements`, `parent`, `labels`, `state` (`backlog` default \| `planned`) | `task_id`, `number`, `version`, `replayed` |
| `ibuki.get_task` | `task_id`, **or** `project` + `number` | — | `TaskDetail` |
| `ibuki.list_tasks` | `project` | `state[]`, `assignee`, `requirement`, `spec_version`, `claimable`, `flag`, `cursor`, `limit` (1–100, default 50) | `tasks: TaskSummary[]`, `next_cursor` |
| `ibuki.claim_task` | `task_id`, `idempotency_key` | — | `lease_epoch`, `expires_at`, `version`, `replayed` |
| `ibuki.renew_lease` | `task_id`, `lease_epoch` | — | `expires_at` |
| `ibuki.release_task` | `task_id`, `lease_epoch`, `idempotency_key` | `comment` | `version`, `replayed` |
| `ibuki.transition_task` | `task_id`, `from`, `to`, `idempotency_key` | `lease_epoch`, `resolution`, `duplicate_of`, `pr_url`, `comment` | `state`, `version`, `replayed` |
| `ibuki.comment_task` | `task_id`, `body`, `idempotency_key` | `lease_epoch` | `version`, `replayed` |
| `ibuki.update_task` | `task_id`, `idempotency_key` | `lease_epoch`, `title`, `body`, `labels` (replaces the list), `parent` (null clears), `add_blocks[]`, `remove_blocks[]` | `version`, `replayed` |
| `ibuki.retarget_task` | `task_id`, `spec_version`, `requirements`, `idempotency_key` | `lease_epoch` | `version`, `flags`, `replayed` |
| `ibuki.task_coverage` | `spec_id` | `version` (default: the latest locked) | [coverage report](#coverage-report) |

`list_tasks` filters combine with AND:

- `state[]`: any of the six states.
- `assignee`: the live lease holder, `token:<pk>`, or `me` for the caller.
- `requirement`: one `{source, id}`, matched by JSON containment on the GIN index.
- `spec_version`: `{spec_id, version}`. A spec of another project or tenant matches nothing.
- `claimable=true`: not `done`, and no live lease.
- `flag`: `requirement_removed` or `spec_superseded`.
- Results run in `number` order; `cursor` is opaque, and `next_cursor` is null on the last page.

`get_task.allowed_transitions` lists the edges the caller's principal kind may take from the current state; `needs` names what is still missing (`free_lease`: another principal holds a live lease, so wait for its expiry or, as a human, break it; `lease`: claim first; `merged_pr`: an agent's `done`). An agent reads what it may do instead of probing `transition_task`.

**Idempotency.** A repeated key with the same fingerprint returns the stored result, rebuilt from its event, with `replayed: true`. The same key with other arguments returns `IDEMPOTENCY_KEY_REUSED`. A refused call writes no event and leaves its key free for the corrected retry, as `ibuki.respond` does. A concurrent duplicate fails `UNIQUE(tenant, idempotency_key)`, rolls back, and is answered from the winner's event. `transition_task`'s `from` makes a retry safe even without the key.

**Errors.** `TaskErrorCode`:

| Code | When |
|---|---|
| `PROJECT_NOT_FOUND` | `project` names no project in the caller's tenant |
| `TASK_NOT_FOUND` | no task at that address in the caller's tenant |
| `INVALID_ARGUMENTS` | neither or both `get_task` address forms; `resolution` or `pr_url` on the wrong move; an `update_task` that changes nothing; a value outside the limits above, such as an `idempotency_key` starting with `import:` |
| `SPEC_VERSION_NOT_FOUND` | the spec or the version does not exist in the caller's tenant. On `create_task` and `retarget_task`, also a version of a spec in another project |
| `SPEC_VERSION_NOT_LOCKED` | the version exists but is not locked. On `task_coverage` without `version`, the spec has no locked version |
| `UNKNOWN_REQUIREMENT` | a cited `{source, id}` is absent from the version's `requirements[]` |
| `REQUIREMENTS_REQUIRED` | a `task` without a `spec_version` and ≥1 requirement |
| `INVALID_RELATION` | self-block, `parent` cycle, a target in another project, a bad `duplicate_of` |
| `LEASE_HELD` | another principal's live lease; carries `holder` and `expires_at` |
| `LEASE_LOST` | `lease_epoch` is stale, expired or not the caller's |
| `STATE_CONFLICT` | the task is no longer in `from`; carries `state` |
| `INVALID_TRANSITION` | the edge is not in the table |
| `HUMAN_REQUIRED` | an agent on a human edge |
| `RESOLUTION_REQUIRED` | `done` without `resolution`, or `duplicate` without `duplicate_of` |
| `PR_NOT_MERGED` | an agent's `done` with no `pr_url`, a repo outside `AllowedRepository`, an unmerged PR, or GitHub unreachable; the message says which |
| `TASK_DONE` | `claim_task` or `retarget_task` on a `done` task |
| `IDEMPOTENCY_KEY_REUSED` | the key was used with other arguments |

Another tenant's `task_id` returns `TASK_NOT_FOUND`, and another tenant's `spec_id` returns `SPEC_VERSION_NOT_FOUND`; both log `tool.tenant_mismatch`, as `get_spec` does. An unknown project and another tenant's project are the same `PROJECT_NOT_FOUND`, so no response confirms that a row exists.

**Transport.** Every task tool returns a `CallToolResult`. A success carries its result in `structuredContent` and as JSON text. A refusal sets `isError: true` and carries `{"error": {"code", "message", …details}}` the same two ways. `mcp` 1.27.1 refuses `CallToolResult` inside a `Union` return annotation and validates `structuredContent` against any declared output model, refusals included. The tools therefore annotate `-> CallToolResult` and build every result through one helper. Argument errors keep their code the same way: the handler checks the limits against `schemas.py`, and the tool signature does not type them. FastMCP refuses a failed signature constraint before the handler runs, as text with no `structuredContent` and so no code. The shipped `get_spec` types `role` as `str` for this reason.

Descriptions say "work item": MCP's own "tasks" are handles for long-running requests. Annotations: `get_task`, `list_tasks` and `task_coverage` are `readOnlyHint: true`. Every write is `destructiveHint: false`, because the log only grows, and `idempotentHint: true`, except `renew_lease` (`false`: each call moves the expiry).

## Spec-change behaviour

Answer 3. Flags are computed when read, so pillar 4's lock path is unchanged. For an open task citing version *v* of a spec whose latest locked version is *w* > *v*:

- `requirement_removed`: a cited `{source, id}` is absent from *w*.
- `spec_superseded`: informational; every cited requirement is still in *w*.

The task keeps *v*. Nothing closes or re-points it. `retarget_task` moves it to *w*, which clears both flags. `get_task`, `list_tasks(flag=…)` and the coverage report surface them. A `done` task carries no flag: it stays the record of work done against *v*.

## Coverage report

`ibuki.task_coverage(spec_id, version?)` reports one locked version *V*:

```jsonc
{
  "spec": {"spec_id": 42, "name": "feature-7-task-orchestration", "version": 3, "project": "ibuki"},
  "summary": {"requirements": 5, "done": 2, "in_progress": 1, "planned": 1, "uncovered": 1},
  "requirements": [
    {"source": "github", "id": "weyucou/ibuki#25", "status": "done",
     "tasks": [{"task_id": "…", "number": 12, "state": "done", "resolution": "completed", "spec_version": 2, "flags": []}]}
  ],
  "unlinked": [{"task_id": "…", "number": 3, "kind": "chore", "origin": "native", "state": "planned"}]
}
```

- A requirement *r* of *V* counts each task that cites *r* at *V*, or at an earlier version of the same spec that also contains *r*. `not_planned` and `duplicate` tasks never count.
- Status, first match wins:
  - `done`: a counted task is `done` with `completed`.
  - `in_progress`: a counted task is `in-progress`, `in-review` or `in-client-review`.
  - `planned`: every counted task is `backlog` or `planned`.
  - `uncovered`: no counted task.
- **Covered** means any status except `uncovered`. **Done** means status `done`.
- `unlinked` lists the project's open tasks that cite no spec version: chores, and imported tasks until someone retargets them (D1).
- An unknown `spec_id` or `version`, another tenant's included, is `SPEC_VERSION_NOT_FOUND`. An unlocked `version` is `SPEC_VERSION_NOT_LOCKED`, and so is an omitted `version` on a spec with no locked version.
- Release gating on coverage stays a reference to [#10](https://github.com/weyucou/ibuki/issues/10), out of v1.

## GitHub import

Answer 6: open issues only. It needs a GitHub token and runs as an admin, so it is a management command, not an MCP tool:

```bash
manage.py import_github_issues --tenant weyucou --project task-management \
    --repo weyucou/task-management --board weyucou/1 [--dry-run]
```

`--board` names the org project whose `Status` field maps to `state`; an issue can sit on several boards. `--dry-run` prints the report and writes nothing. `tasks/github.py` reads issues, labels, comments, sub-issue and dependency links, and the `ProjectV2ItemStatusChangedEvent` timeline over GraphQL.

| GitHub | ibuki | Notes |
|---|---|---|
| issue number | `number` | kept: `task-management#3` stays `#3`, and `TaskCounter` moves past it. A number already taken in the project stops the run before any write |
| `title` | `title` | |
| `body` | `body` | appends `Imported from <url>` and the unmapped-data appendix |
| author | `task_created.actor = github:<login>` | text; no identity mapping |
| first status change | `task_created.occurred_at` and `state` | kicore's lead-time start. No status history: `createdAt` and `backlog` |
| `createdAt` | `task_created.payload.source_created_at` | |
| each later status change | one `task_transitioned`, `occurred_at` = GitHub time, `actor = github:<login>` | history as it happened; the transition table does not apply |
| `Status` column, case-folded | `state` | `backlog`, `planned`, `in-progress`, `in-review`, `in-client-review`, `done`. Not on the board: `backlog`. Unknown column: `backlog`, reported. An open issue in `done`: `done` with `completed`, reported |
| labels | `labels`, verbatim | except the four below |
| `action:*`, `ellen:processing`, `ellen:awaiting-merge`, `needs:client-acceptance` | dropped, reported | they restate a column or a claim, which `state` and the lease replace |
| comments | one `task_commented` each, `actor = github:<login>`, `occurred_at` = GitHub time | |
| sub-issue parent, `blockedBy` | `parent`, and `blocks` on the blocking task | when both ends are in the run; otherwise reported |
| assignees, milestone, issue type, reactions, linked PRs, `## Dependencies` text | body appendix and report | unmappable in v1 |

- Every imported task is `kind=task`, `origin=github_import`, with no `spec_version` (D1). `task_imported`, written by `system:import_github_issues`, closes the issue's imported history.
- Stop labels (`ellen:manual-only`, `blocked`, `needs:decision`) stay as data. ibuki does not enforce them in v1; an agent's preflight reads them as it reads GitHub labels today.
- An issue's events are appended in one transaction per issue: `task_created` first, as `stream_version` 1, then its status changes and comments in `occurred_at` order. A comment older than the first status change still follows `task_created`, which starts the row. Relations follow in a second pass, once every issue in the run has a task: one `task_updated` per task that gains a `parent` or `blocks`.
- **Idempotency.** Each imported event's key is `import:github:<node_id>` of its GitHub source: the issue for `task_created`, the status-change item, the comment. `task_imported` takes `import:github:<issue node_id>:imported`, and the relations `task_updated` takes `import:github:<issue node_id>:relations`. `TaskExternalRef(tenant, "github", <issue node_id>)` maps the issue to its task. A re-run creates nothing twice: for an imported issue it appends only comments it has not seen. An existing key is skipped whatever its fingerprint, so an edited GitHub comment is not re-imported. MCP refuses the `import:` prefix ([limits](#mcp-tool-contracts)), so only the import writes these keys. A re-run never mirrors later GitHub changes to title, labels or column: ibuki is the system of record once a task exists.
- **Report.** One entry per issue: task number, events written, dropped labels, unmapped fields. Printed to stdout; `--dry-run` prints the same report. Number collisions abort the run.
- **Token.** The import and D2 share one read-only GitHub token (issues, pull requests, organisation projects). It is read at call time from `GITHUB_TOKEN`, else from Secrets Manager `IBUKI_GITHUB_TOKEN_SECRET_ID` (default `ibuki/github_token`): the pattern of the shipped Anthropic key.

## First import: `weyucou/task-management`

On 2026-12-05 the repo has eight open issues, all on the org board "General Tasks" (`weyucou/1`, columns `backlog | planned | in-progress | in-review | done`). The target is project `task-management` in tenant `weyucou`: one repo, one project.

| Issue | Column | Labels kept | Labels dropped | Comments |
|---|---|---|---|---|
| #3 Voice-first Linux OS distribution | `in-progress` | `blocked`, `complexity:complex` | `action:develop` | 7 |
| #5 Meeting monitor and goal identifier | `backlog` | `blocked` | — | 1 |
| #47 AI conversation design: news deep-dive | `backlog` | `complexity:complex` | — | 5 |
| #64 Templatize SMB solutions | `planned` | `complexity:complex` | — | 7 |
| #66 `cookiecutter-smb-billing` template | `in-review` | `enhancement`, `complexity:medium` | `action:review`, `ellen:awaiting-merge` | 4 |
| #67 `cookiecutter-smb-scheduling` template | `in-review` | `enhancement`, `complexity:medium` | `action:review`, `ellen:awaiting-merge` | 2 |
| #68 `cookiecutter-smb-crm` template | `in-review` | `enhancement`, `complexity:medium` | `action:review`, `ellen:awaiting-merge` | 2 |
| #70 Sev2: GitHub Actions minutes exhausted | `backlog` | `bug`, `priority:high`, `ellen:manual-only` | — | 1 |

Expected on that day's data: 8 tasks; 10 `task_transitioned` (#3: 3, #64: 1, #66–#68: 2 each); 29 `task_commented`. None has a sub-issue or dependency link.

Cutover:

1. **Gate:** merge or close `task-management`'s own open PRs, [#31](https://github.com/weyucou/task-management/pull/31) and [#40](https://github.com/weyucou/task-management/pull/40) (`ellen:awaiting-merge`). Archiving makes them read-only.
2. `#66`–`#68` need no gate. Their PRs are [`cookiecutter-smb-billing#1`](https://github.com/weyucou/cookiecutter-smb-billing/pull/1), [`cookiecutter-smb-scheduling#1`](https://github.com/weyucou/cookiecutter-smb-scheduling/pull/1) and [`cookiecutter-smb-crm#1`](https://github.com/weyucou/cookiecutter-smb-crm/pull/1), which the archive does not touch. The tasks import as `in-review` without a `pr_url` (a cross-reference is not mapped), so a human moves each to `done` once its PR merges.
3. Create project `task-management` in Django admin.
4. Dry-run. Check the report against the table above.
5. Import.
6. Verify in ibuki: task count, each task's state, labels and comment count.
7. Archive `weyucou/task-management`. Closed history stays readable there.

## Logging contract

Every MCP write except `renew_lease` emits one INFO record when it succeeds, a replay included, per the [Logging Standard](https://github.com/weyucou/sops/blob/main/standards/logging.md) and on top of `tool.invoked`. The import emits one `task.imported` per issue instead of a record per event. Records carry identifiers, counts and field names only: never a title, body, comment or label text.

| Event | Emitted by | Required extra fields |
|---|---|---|
| `task.created` | `create_task` | `task_id`, `project_id`, `number`, `kind`, `origin`, `replayed` |
| `task.updated` | `update_task` | `task_id`, `fields` (the names of the changed fields), `replayed` |
| `task.retargeted` | `retarget_task` | `task_id`, `from_spec_version`, `spec_version`, `requirement_count`, `replayed` |
| `task.claimed` | `claim_task` | `task_id`, `epoch`, `takeover`, `replayed` |
| `task.released` | `release_task` by the holder | `task_id`, `epoch`, `replayed` |
| `task.lease_broken` | `release_task` by a human | `task_id`, `epoch`, `previous_holder`, `replayed` |
| `task.transitioned` | `transition_task` | `task_id`, `from`, `to`, `resolution`, `actor_kind`, `pr_verified`, `replayed` |
| `task.commented` | `comment_task` | `task_id`, `replayed` |
| `task.lease_refused` | any write refused with `LEASE_HELD` or `LEASE_LOST`, `renew_lease` included | `task_id`, `reason` (`held` \| `lost`) |
| `task.imported` | the import, once per issue | `task_id`, `repo`, `issue_number`, `events_written`, `dropped_label_count` |

`renew_lease` emits `tool.invoked` only, on purpose: a record per heartbeat, one every 10 minutes for each held task, adds volume and no information. A refused renewal still emits `task.lease_refused`, and that is the signal that matters: the holder has lost its claim. Reads (`get_task`, `list_tasks`, `task_coverage`) emit `tool.invoked` only.

`holder` and `previous_holder` carry `token:<pk>`, so no token material reaches a log record.

## Module layout

```
weyucou/ibuki-backend/
├── backend/
│   ├── tasks/                          # NEW Django app
│   │   ├── models.py                   # Task, TaskLease, TaskRelation, TaskExternalRef, TaskCounter
│   │   ├── states.py                   # TaskState, Resolution, the transition table, allowed_transitions()
│   │   ├── leases.py                   # claim, renew, release, break; the fencing check
│   │   ├── service.py                  # every write: row lock → checks → event → projection
│   │   ├── projection.py               # replay(), the fold the drift test compares
│   │   ├── coverage.py                 # coverage report + spec-change flags
│   │   ├── github.py                   # the first GitHub client: token, PR lookup (D2), issue GraphQL
│   │   ├── importers/github.py         # field mapping, history ordering, report
│   │   ├── schemas.py                  # pydantic wire contract + TaskErrorCode
│   │   ├── errors.py                   # TaskError hierarchy
│   │   ├── admin.py                    # read-only admin
│   │   ├── management/commands/import_github_issues.py
│   │   ├── migrations/0001_initial.py
│   │   └── tests/
│   ├── tenants/migrations/00NN_apitoken_principal_kind.py   # numbered at merge time
│   └── mcp_server/
│       ├── tools.py                    # EXISTING: the eleven task tools
│       ├── context.py                  # EXISTING: add current_token()
│       └── auth.py                     # EXISTING: bind the ApiToken, not only its tenant
└── docs/task-orchestration.md
```

## Child issue split

The epic stays in `weyucou/ibuki`; seven children land in `weyucou/ibuki-backend`, filed with this doc, as pillar 4 did. All share the DoD: gitleaks, ruff, pyright, pytest, security checklist.

| # | Issue | Child | Complexity | Depends on |
|---|---|---|---|---|
| A | [ibuki-backend#59](https://github.com/weyucou/ibuki-backend/issues/59) | `ApiToken.principal_kind` + `current_token()` | simple | — (pillar 4 child 4 also adds `current_token()`: the first to land adds it) |
| B | [ibuki-backend#60](https://github.com/weyucou/ibuki-backend/issues/60) | `tasks` app scaffold: models, per-project numbering, isolation guard, read-only admin | medium | [ibuki-backend#51](https://github.com/weyucou/ibuki-backend/issues/51) |
| C | [ibuki-backend#61](https://github.com/weyucou/ibuki-backend/issues/61) | Task events + inline projection: state machine, leases and fencing, idempotency, drift test | medium | B; [ibuki-backend#69](https://github.com/weyucou/ibuki-backend/issues/69) (#26's event store) |
| D | [ibuki-backend#62](https://github.com/weyucou/ibuki-backend/issues/62) | MCP task tools: create, get, list, claim, renew, release, transition, comment, update, retarget | medium | A, C, [ibuki-backend#52](https://github.com/weyucou/ibuki-backend/issues/52) |
| E | [ibuki-backend#63](https://github.com/weyucou/ibuki-backend/issues/63) | Coverage report, spec-change flags, `ibuki.task_coverage` | medium | C, D |
| F | [ibuki-backend#64](https://github.com/weyucou/ibuki-backend/issues/64) | GitHub client, D2 merged-PR verifier, import command | medium | C |
| G | [ibuki-backend#65](https://github.com/weyucou/ibuki-backend/issues/65) | Cutover: import `weyucou/task-management`, then archive it (`ellen:manual-only`) | simple | D, F, [ibuki-backend#14](https://github.com/weyucou/ibuki-backend/issues/14) |

Until F lands, an agent's `→ done` returns `PR_NOT_MERGED`, and a human closes the task.

## Testing strategy

| Behaviour | Test |
|---|---|
| Per-project numbering | `tasks/tests/test_models.py::test_number_is_per_project` |
| Cross-tenant project refused on save | `test_models.py::test_save_rejects_other_tenants_project` |
| A `task` needs a locked version and ≥1 requirement | `test_service.py::test_create_task_requires_requirements`, `::test_create_task_rejects_unlocked_version`, `::test_create_task_rejects_unknown_requirement` |
| A `chore` may be unlinked | `test_service.py::test_create_chore_without_spec_version` |
| `update_task` and `retarget_task` | `test_service.py::test_update_task_writes_changed_fields_only`, `::test_update_task_edits_blocks`, `::test_retarget_task_validates_requirements` |
| Transition table, every edge × principal kind | `test_states.py::test_transition_table` (parametrised) |
| Backward moves | `test_service.py::test_rework_and_reject_edges` |
| Compare-and-set on `from` | `test_service.py::test_stale_from_returns_state_conflict` |
| An agent's `done` needs a merged PR | `test_service.py::test_agent_done_requires_verified_pr` |
| Human-only edges | `test_service.py::test_agent_not_planned_returns_human_required` |
| A `done` task refuses a claim and a retarget | `test_service.py::test_done_task_returns_task_done` (parametrised: `claim_task`, `retarget_task`) |
| `in-review` ends the lease | `test_leases.py::test_in_review_ends_lease` |
| Racing claims: one winner | `test_leases.py::test_concurrent_claims_one_wins` (two connections, `TransactionTestCase`) |
| Expired-lease takeover | `test_leases.py::test_takeover_records_previous_holder` |
| A stale epoch is fenced | `test_leases.py::test_stale_epoch_write_returns_lease_lost` (two connections, `TransactionTestCase`) |
| A comment is fenced only by its own epoch | `test_leases.py::test_comment_with_stale_epoch_returns_lease_lost`, `::test_comment_without_epoch_never_refused` |
| A holder's write renews | `test_leases.py::test_holder_write_renews_lease` |
| Only a human breaks a lease | `test_leases.py::test_human_release_breaks_lease`, `::test_agent_release_of_other_lease_refused` |
| No transition ends another principal's live lease | `test_leases.py::test_transition_on_other_live_lease_refused` (parametrised: edge × principal kind), `::test_human_breaks_lease_then_transitions` |
| `allowed_transitions` names what is missing | `test_states.py::test_allowed_transitions_needs` (parametrised: `free_lease`, `lease`, `merged_pr`) |
| Idempotent replay; key reuse refused | `test_service.py::test_repeated_key_replays`, `::test_reused_key_with_other_arguments_refused` |
| The `import:` key prefix is reserved | `test_schemas.py::test_import_key_prefix_refused` |
| Row equals replay | `test_projection.py::test_row_equals_replay` (`hypothesis` stateful test over random command sequences) |
| Spec-change flags | `test_coverage.py::test_requirement_removed_flag`, `::test_spec_superseded_flag`, `::test_retarget_clears_both_flags` |
| Coverage counting and status | `test_coverage.py::test_status_precedence`, `::test_not_planned_never_counts`, `::test_earlier_version_carries_forward` |
| `task_coverage` refusals | `test_tools.py::test_task_coverage_unknown_spec_not_found` (another tenant's `spec_id` included), `::test_task_coverage_without_locked_version` |
| Tenant isolation | `test_tools.py::test_get_task_other_tenant_not_found`, `::test_list_tasks_excludes_other_tenant` |
| Project isolation | `test_tools.py::test_list_tasks_excludes_other_project`, `test_service.py::test_relation_across_projects_refused` |
| `list_tasks` filters and pagination | `test_tools.py::test_list_tasks_filters` (parametrised: `state[]`, `assignee=me`, `requirement`, `spec_version`, `claimable`, `flag`), `::test_list_tasks_cursor_pages` |
| Import field mapping | `test_import_github.py::test_field_mapping` (recorded GraphQL fixture) |
| Board column → state | `test_import_github.py::test_column_maps_to_state` (parametrised: the six columns, `in-client-review` included; an unknown column; an open issue in `done`, whose `task_created.resolution` is `completed` when `done` is its only status) |
| Import keeps history and kicore lead time | `test_import_github.py::test_history_bypasses_transition_table`, `::test_created_at_is_first_status_change`, `::test_task_created_first_despite_older_comment` |
| Import re-runs | `test_import_github.py::test_rerun_writes_nothing_twice`, `::test_rerun_appends_new_comments_only` |
| A number collision aborts the import | `test_import_github.py::test_number_collision_aborts_before_any_write` |
| State labels dropped and reported | `test_import_github.py::test_state_labels_dropped_and_reported` |
| D2 verifier | `test_github.py::test_merged_pr_verified`, `::test_unmerged_pr_refused`, `::test_repo_not_allowed_refused` |
| One record per write; `tool.invoked` only for `renew_lease` | `test_logging.py::test_one_record_per_write` (parametrised over the write tools), `::test_renew_lease_emits_tool_invoked_only` |
| Logs carry identifiers only | `test_logging.py::test_task_logs_carry_no_text` |

The concurrency tests need two real connections, so they are `TransactionTestCase`s on Postgres in CI. No test reaches GitHub: the client takes a stubbed transport.

## Out of scope (v1)

- Human UI and REST API: v2 ([#6](https://github.com/weyucou/ibuki/issues/6))
- Git and PR hosting (Non-goal 1)
- `claim_next` (`FOR UPDATE SKIP LOCKED`)
- Cross-project relations, `relates_to`, moving a task between projects
- Identity mapping for imported authors: `github:<login>` stays text
- Closed-issue import (answer 6)
- Release gating on coverage ([#10](https://github.com/weyucou/ibuki/issues/10))
- Role-sliced `get_task`: pillar 6 slices spec fields, and `get_spec` already serves the cited spec's slice
- Comment edit, delete and pagination
- Running `ibuki.check` inside a transition: no LLM in the write path
- Server-side enforcement of stop labels
- A per-project `in-client-review` toggle (D3)
- Flags across specs (a proposal's `supersedes`): flags compare versions of one spec
- Append-only enforcement on the event table: the `BEFORE UPDATE OR DELETE … FOR EACH ROW` trigger ships in pillar 8 child A ([ibuki-backend#69](https://github.com/weyucou/ibuki-backend/issues/69)); its SQLSTATE 42501 reaches Django as `ProgrammingError`. There is deliberately no `BEFORE TRUNCATE` trigger, because Django's `flush` truncates and this pillar's `TransactionTestCase`s rely on it. DB grants stay with [ibuki-backend#14](https://github.com/weyucou/ibuki-backend/issues/14) ([pillar 8 § Storage and immutability](08-event-log-flow-metrics.md#storage-and-immutability))

## Decisions

Defaults stand unless a `**DECISION**` comment on [#25](https://github.com/weyucou/ibuki/issues/25) overrides them.

1. **D1 — imported tasks and the requirement rule.** Answer 1 exempts only `chore`, and no open `task-management` issue has an ibuki spec. **Default:** an `origin=github_import` task may have `spec_version=null, requirements=[]`, and coverage lists it under `unlinked` until someone retargets it. A native `task` still needs ≥1 requirement. Importing them as `chore` instead would misstate the work.
2. **D2 — how the merged-PR artifact is verified for an agent's `done`.** **Default:** the server reads `GET /repos/{owner}/{repo}/pulls/{n}` for the task's stored `pr_url` and requires `merged: true`. The repo must be in the tenant's `AllowedRepository`, and the call uses the [GitHub token](#github-import). Anything unverifiable is `PR_NOT_MERGED`. Rejected: recording the agent's claim unverified, which lets any agent close work.
3. **D3 — `in-client-review`.** **Default:** in the enum and always available, with no per-project toggle in v1. The SOP column exists, and the import has to map it.
