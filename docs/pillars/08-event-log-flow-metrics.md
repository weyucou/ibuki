# Pillar 8 — Event Log + Flow Metrics

Locked design for the append-only event log and the flow metrics computed from it. Every proposal verdict, spec lock, release cut and task change is a row in one `events.Event` table, and current state is a projection of those rows, written in the same transaction. The LLM judge never edits a proposal: its verdict is a `proposal_judged` event whose actor is the model, and only the proposer's response adopts a counter draft. Cycle time, lead time and throughput come from task events, defined as `kicore/flow_metrics.py` reports them today, and `ibuki.flow_metrics` serves them over MCP. The pillar replaces `weyucou/issue-tracker` and the GitHub collector behind the `ellen-flow-metrics-daily` cron ([Parity and retirement](#parity-and-retirement)).

Sourced from [issue #26](https://github.com/weyucou/ibuki/issues/26), its resolved answers, and the research entries [`agent-task-tracker-design.md`](https://github.com/weyucou/research-playbook/blob/main/software-engineering/agent-task-tracker-design.md) ([research-playbook#92](https://github.com/weyucou/research-playbook/issues/92)) and [`requirements-spec-traceability-for-agents.md`](https://github.com/weyucou/research-playbook/blob/main/software-engineering/requirements-spec-traceability-for-agents.md). Grounded against `weyucou/ibuki-backend@main` (`f777794`): `proposals/{models,states,engine,escalation}.py`, `proposals/judge/{client,schema}.py`, `specs/models.py`, `releases/{models,manifest}.py`, `tenants/models.py`, `mcp_server/{tools,context,auth}.py` and `conformance/models.py`. Also against `weyucou/ellen-core@main` (`3357cbf`): [`kicore/flow_metrics.py`](https://github.com/weyucou/ellen-core/blob/main/kicore/flow_metrics.py), `kicore/retro_metrics.py` and `kicore/cron/defaults.py`; pillar 7's [design doc](07-task-orchestration.md) (merged in [#28](https://github.com/weyucou/ibuki/pull/28) at `fb88f2c`); and Django 5.2.14. The trigger, the constraints and the metrics query below were run on Postgres 17.8, and the [worked example](#worked-example) was checked against kicore's `compute_issue_metrics`.

## Status

| Item | State |
|---|---|
| Resolved answers 1–7, below | locked: the answer window closed 2026-12-06 03:45 UTC with no reply |
| [Event envelope](#event-envelope) | locked here. Pillar 7 ([§ Events](07-task-orchestration.md#events-pillar-8-contract)) left it provisional and defers to it; its two additions are `actor_kind=llm` and `correlation_id` |
| [Task events](#task-events) | pillar 7's nine types, plus one payload field: a `task_created` in `done` carries `resolution`. Applied to pillar 7's [§ Events](07-task-orchestration.md#events-pillar-8-contract) payload table and fold |
| [Proposal event mapping](#proposal-events) | locked against the shipped state machine. Pillar 3 has no design doc yet ([#9](https://github.com/weyucou/ibuki/issues/9)): [open item 1](#open-items) |
| [D1–D4](#decisions) | defaults stand unless a `**DECISION**` comment on #26 overrides them |
| `BEFORE TRUNCATE` trigger and DB grants | deferred to [ibuki-backend#14](https://github.com/weyucou/ibuki-backend/issues/14), see [Storage and immutability](#storage-and-immutability) |
| [Child issues](#child-issue-split) | filed in `backlog` without `action:plan`: A–D and F in ibuki-backend, E in ellen-core |

The envelope, storage, immutability, projections, idempotency, metric definitions and the `ibuki.flow_metrics` contract are **locked**. The [child issue split](#child-issue-split) lists what each child depends on.

Resolved answers ([#26](https://github.com/weyucou/ibuki/issues/26)):

1. A check is an event only inside a proposal, as `proposal_rule_checked`. An ad-hoc `ibuki.check` is a read and writes nothing.
2. Projections are synchronous, in the same Postgres transaction as the append. Rebuild is a full replay per stream. A projection moves to async only when its rebuild cost shows up.
3. Metrics use kicore's definitions; "started" is the first transition to `in-progress`. One 30-day window runs side by side: throughput matches exactly, medians within 5 %, every difference explained.
4. No backfill. The log starts at cutover, and `issue-tracker/metrics/` stays readable as the archive.
5. Payloads carry references (ids, versions, content hashes), never spec text. Actors are opaque ids. No redaction path; crypto-shredding is out of scope.
6. No partitions or snapshots. `(stream, stream_version)` is indexed; revisit at ~1 M events or a replay over 1 s.
7. This issue writes the plan only. Children follow once the doc merges: Ellen repoints `ellen-flow-metrics-daily` in ellen-core, and a human org admin archives `weyucou/issue-tracker`.

## What grounding changed

1. **Events are per-domain today.** `proposals.ProposalEvent(proposal, from_state, to_state, created_at)` is the only event table. It is append-only in the application layer: `save()` on an existing row, queryset `update()` and `delete()` raise `AppendOnlyEventError`. It has no actor, payload or idempotency key, and creating a proposal writes no event.
2. **Every proposal state change goes through `Proposal.transition_to()`**: a compare-and-swap on `version` plus a `ProposalEvent` insert, in one `transaction.atomic()`. `version` defaults to 0, and each transition adds 1. That method is where the log plugs in. `submit_proposal`, `_resubmit`, `_judge_round`, `escalation.escalate()` and the three respond actions (`accept_verdict`, `reject_verdict`, `counter`) all call it.
3. **A verdict overwrites a column.** `_judge_round` writes each verdict to `Proposal.judge_verdict`, over the previous round's. An earlier verdict survives in the `ProposalResponse` row that answered it.
4. **The judge's model is resolved per call.** `JudgeOutcome.model` is `Tenant.judge_model`, else `IBUKI_JUDGE_MODEL`, else `claude-sonnet-5` (`judge.client.resolve_model`). `Tenant.judge_model` is blank unless a tenant opts up, so the actor reads `JudgeOutcome.model`.
5. **Locks and releases write no event.** `Release` and `ReleaseItem` are insert-only (`ReleaseImmutableError`), and `SpecVersion.lock()` sets `locked_at` one-way. Pillar 4 children 3 and 4 (`cut_release` and the real `ibuki.lock`) are not filed yet, so their event writes go into them.
6. **Each MCP call already has an id.** `mcp_server/auth.py` binds a `uuid4().hex` per request (`mcp_server.context.current_request_id()`), and every log record carries it as `request_id`. `correlation_id` is that id.
7. **No deployment exists** ([ibuki-backend#14](https://github.com/weyucou/ibuki-backend/issues/14)), so replacing `ProposalEvent` migrates dev and test data only. DB role grants stay with #14, as `proposals/models.py` and [pillar 4](04-release-management.md#immutability-and-retention) record.
8. **Django flushes with `TRUNCATE`.** A `TransactionTestCase` tears down through `flush`, which Django 5.2 runs as one `TRUNCATE` over every table, and pillars 4 and 7 run their two-connection tests as `TransactionTestCase`s. On Postgres, `Now()` renders `STATEMENT_TIMESTAMP()`.
9. **kicore's definitions, read from the code.** Cycle time runs from the first `in-progress` status to the last `done` status, falling back to `closed_at`. Lead time runs from the first status change to the same end. Throughput counts closed non-PR issues. Both times are `statistics.median` in hours, over `--days 30`. **Quirk:** `get_closed_issues` passes `since`, which filters on `updated_at`, so an issue closed before the window and touched inside it is counted.
10. **The collector has two readers.** `ellen-flow-metrics-daily` (`builtin-flow-metrics-daily`) runs `uv run python -m kicore.flow_metrics --days 30` daily at 06:00 JST and commits `metrics/<YYYY-MM>.md` to `main` of a local `issue-tracker` checkout. `ellen-weekly-summary` step 4 runs `kicore.retro_metrics --days 7`, which calls the same `collect_metrics()` for its median cycle time. Nothing else writes to `issue-tracker`.
11. **The SOP has its own report.** sops [`procedures/continuous-improvement.md` → Flow Metrics](https://github.com/weyucou/sops/blob/main/procedures/continuous-improvement.md#flow-metrics) is produced by `sops-flow`, which starts lead time at issue creation, and rules "No median without its coverage".
12. **Pillar 7's import writes an issue's first board status into `task_created`**: its `occurred_at` and its `state`. Only later status changes become `task_transitioned` (pillar 7 [§ GitHub import](07-task-orchestration.md#github-import)). That first status can be `in-progress` or `done`, and kicore counts `transitions[0]` for both its start and its end. A native `create_task` starts in `backlog` or `planned`.

Changes from the issue's implementation plan (2026-12-07):

| Plan | Locked | Where |
|---|---|---|
| `actor=llm:<Tenant.judge_model>` | `llm:<JudgeOutcome.model>`: the model that ran (fact 4) | [Actors](#actors) |
| `judge_verdict` is a projection field | a content column checked by `verdict_hash`: reasoning and a counter draft are text about the spec (answer 5) | [Projections](#projections) |
| `correlation_id`: a new UUID per call | the MCP `request_id`, so events and log records join on one id (fact 6) | [Event envelope](#event-envelope) |
| `proposal_escalated` covers judge escalation and the round limit | the round limit only. The judge never escalates; `escalate()` takes `round_limit`, `reject_after_accept` or `reject_after_counter`, and the last two are `proposal_responded` | [Proposal events](#proposal-events) |
| R2 imports into a scratch project; child D depends on #14 | R2 runs in a disposable database: events cannot be deleted, so scratch data would stay in the dev database for good. D drops #14, which gates R3 instead | [Parity run](#parity-run-r2) |
| R3 repoints `ellen-flow-metrics-daily` | also `kicore.retro_metrics`, the collector's second reader (fact 10). Child E becomes `medium` | [Parity and retirement](#parity-and-retirement) |
| `--closed-since` imports closed issues | also gives a closed issue whose last column is not `done` a closing transition at `closedAt`: kicore's `closed_at` fallback. Without it throughput cannot match | [Parity run](#parity-run-r2) |
| response `{window, throughput, …}` | adds `projects` (D4's footer) and `cycle_time_count` (the SOP's coverage rule, fact 11) | [Flow metrics tool](#flow-metrics-tool) |
| pillar 7's "ten types" | nine: pillar 7 dropped `lease_renewed` | [Task events](#task-events) |
| cycle time and throughput read `task_transitioned` only | a `task_created` is a move too, into its `state`: pillar 7's import writes the first board status there, and kicore counts `transitions[0]` (fact 12; PR #29 review) | [Definitions](#definitions), [Query](#query) |
| children filed after the doc merges (step 6) | filed before the merge, in `backlog` without `action:plan`, as #27 did for #24: AC 5 needs them before #26 closes (PR #29 review) | [Child issue split](#child-issue-split) |

## Architecture decisions

| Concern | Decision | Rationale |
|---|---|---|
| Module home | `backend/events/` Django app in `weyucou/ibuki-backend` | One app per pillar, as `proposals`, `releases` and `tasks` |
| One log | One `events.Event` table for every aggregate; `stream` keeps them apart (D1) | Metrics, audit and a future outbox read one place. A table per domain repeats the envelope, the trigger and the key space |
| Projection | Inline: each event and its projection row share one `transaction.atomic()` (answer 2) | An MCP read sees its own write, and no worker runs |
| Rebuild | Full replay of one stream | A stream holds tens of events |
| Immutability | Application guard plus a Postgres row trigger; grants are #14's | The guard fails fast in Python. The trigger also stops raw SQL, cascades and the table owner |
| Corrections | Compensating events | An event is never edited |
| Payload content | References: ids, versions, state names, SHA-256 hashes (answer 5) | Spec text stays in its content columns, so the log holds no spec content to redact |
| Hashing | `releases.manifest.sha256_hex`: SHA-256 over canonical JSON | One hash across manifests, release items and events |
| Ordering | Each writer serialises on its aggregate, then appends at `expected_version + 1`; `UNIQUE(stream, stream_version)` is the backstop | A skipped lock fails as an `IntegrityError` instead of forking a stream |
| Clock | `occurred_at` and `recorded_at` default to the database's statement time | One clock for every native event. A `respond` that holds its transaction across the judge call still stamps each event when it is written |
| Snapshots, partitions | None (answer 6) | Revisit at ~1 M events or a replay over 1 s |
| Admin | Read-only | An admin edit would bypass the log |
| Wire contract | pydantic in `events/schemas.py`; `MetricsErrorCode` is a `StrEnum` with SCREAMING values | As `ReleaseErrorCode`, `CheckErrorCode` and `TaskErrorCode` |
| Tool sync/async | `ibuki.flow_metrics` is `async`, and its query runs under `sync_to_async(..., thread_sensitive=True)` | FastMCP runs sync tools in the event loop (`SynchronousOnlyOperation`) |

## Event envelope

`backend/events/models.py`

```python
class ActorKind(models.TextChoices):
    AGENT = "agent"
    HUMAN = "human"
    LLM = "llm"
    SYSTEM = "system"
    GITHUB = "github"


class Event(models.Model):
    id = BigAutoField(primary_key=True)                         # insert order only; never a checkpoint
    event_id = UUIDField(default=uuid4, unique=True, editable=False)
    tenant = FK(Tenant, on_delete=PROTECT, related_name="+")
    project = FK(Project, on_delete=PROTECT, related_name="+")
    stream = CharField(max_length=64)                           # "<aggregate>:<id>", see Streams
    stream_version = PositiveIntegerField()                     # 1, 2, 3 … gapless per stream
    type = CharField(max_length=48)                             # see Event type catalogue
    schema_version = PositiveSmallIntegerField(default=1)       # payload version; 0 = copied ProposalEvent
    actor = CharField(max_length=128)
    actor_kind = CharField(max_length=8, choices=ActorKind.choices)
    correlation_id = UUIDField()
    occurred_at = DateTimeField(db_default=Now())               # a write may pass its own time
    recorded_at = DateTimeField(db_default=Now())
    idempotency_key = CharField(max_length=255, null=True)
    request_fingerprint = CharField(max_length=64, blank=True)  # SHA-256 hex; blank without a key
    payload = JSONField()

    objects = EventQuerySet.as_manager()                        # update() and delete() raise
    # UniqueConstraint(stream, stream_version)   events_unique_stream_version
    # UniqueConstraint(tenant, idempotency_key)  events_unique_idempotency_key; NULL keys never collide
    # CheckConstraint(stream_version >= 1); Index(tenant, type)
```

| Field | Notes |
|---|---|
| `id` | An identity value, assigned at insert. Transactions commit out of insert order, so a reader polling `id > checkpoint` can skip rows; nothing uses `id` as a checkpoint |
| `event_id` | The public id: replays return it and logs carry it |
| `tenant`, `project` | `PROTECT`, as `Release.project` ([pillar 2](02-mcp-server-tenant-auth.md#uniqueness-keys)): a tenant or project with events cannot be deleted. The trigger would reject the cascade anyway; `PROTECT` refuses it first with a `ProtectedError` |
| `stream` | `<aggregate>:<id>`: the issue's `aggregate_type` and `aggregate_id` in one column ([Streams](#streams)) |
| `stream_version` | Gapless per stream. `UNIQUE(stream, stream_version)` is answer 6's `(aggregate_id, sequence)` index and the stale-append guard |
| `type` | Snake case, past tense ([catalogue](#event-type-catalogue)) |
| `schema_version` | The version of `payload` for its `type`. A reader upcasts an old version; nothing rewrites it. `0` marks the copied `ProposalEvent` rows |
| `actor`, `actor_kind` | [Actors](#actors) |
| `correlation_id` | Shared by every event one call writes: the MCP `request_id` (fact 6). `submit` writes up to three |
| `occurred_at` | When it happened; metrics read it. The database clock, unless the write passes a time its row already carries (`locked_at`, `cut_at`) or an import passes the source's |
| `recorded_at` | The database clock at insert |
| `idempotency_key` | The caller's key, on the first event its call writes ([Idempotency](#idempotency)) |
| `request_fingerprint` | SHA-256 of the tool name and its canonical arguments, the key excluded |
| `payload` | A JSON object, validated per type ([The append service](#the-append-service)) |

Against pillar 7's provisional envelope:

- `actor_kind` gains `llm`, for `proposal_judged`.
- `correlation_id` is new.
- `id`, the column limits and the `occurred_at` default are added. Pillar 7's fields keep their names and meanings.
- `causation_id` stays out: inside a stream, `stream_version` orders cause before effect, and `correlation_id` ties a call's events together.

### Streams

| Aggregate | `stream` | Written by |
|---|---|---|
| Proposal | `proposal:<Proposal.pk>`, the `proposal_id` that `ibuki.respond` takes | `proposals.engine`, through `Proposal.transition_to()` |
| Spec | `spec:<Spec.pk>`, the `spec_id` that `ibuki.get_spec` takes | `ibuki.lock` |
| Release | `release:<Release.release_id>` | `cut_release`. A release never changes, so its stream holds one event |
| Task | `task:<Task.task_id>` | pillar 7 |

Every id is a global pk or a UUID, so no two tenants share a stream.

### Actors

| `actor` | `actor_kind` | Written for |
|---|---|---|
| `token:<ApiToken.pk>` | `agent` or `human`: the token's `principal_kind` at write time ([ibuki-backend#59](https://github.com/weyucou/ibuki-backend/issues/59)) | every MCP write |
| `llm:<JudgeOutcome.model>` | `llm` | `proposal_judged` |
| `system:<component>` | `system` | the rule engine (`system:rules`), the round limit (`system:round_limit`), the GitHub import (`system:import_github_issues`), the parity import (`system:flow_metrics_parity`), the `ProposalEvent` copy (`system:migration`) |
| `github:<login>` | `github` | imported GitHub history (pillar 7) |

An actor is text, never an FK, so a revoked token, a retired model and a GitHub login all stay readable. No actor carries token material.

## Event type catalogue

### Proposal events

Stream `proposal:<pk>`. Every payload carries `from`, `to` and `round` (the round after the event), so replay reads the same three fields from every type. `from` is `null` on creation.

| Type | Actor | Payload, beyond `from`, `to`, `round` |
|---|---|---|
| `proposal_submitted` | the token | `feature_id`, `schema_version`, `payload_hash` |
| `proposal_rule_checked` | `system:rules` | `violations`: `[{rule, code}]`, empty on a pass. Codes only: a violation's `message` can quote the payload |
| `proposal_judged` | `llm:<model>` | `verdict` (`accept` \| `reject` \| `counter_propose`), `confidence`, `prompt_version`, `verdict_hash`; a counter adds `counter_payload_hash` |
| `proposal_responded` | the token | `action`; `payload_hash` when the payload changed; `reason` when `to=escalated` |
| `proposal_escalated` | `system:round_limit` | `reason` (`round_limit`) |

- `payload_hash` is `sha256_hex` of the stored `Proposal.payload`: the submission, a counter's revision, or the counter draft that `accept_verdict` adopts.
- `verdict_hash` is `sha256_hex` of the verdict as stored in `Proposal.judge_verdict`. `counter_payload_hash` hashes the merged draft, `CounterProposal.merge_into(payload)`.
- The judge never writes `Proposal.payload`. Only a proposer's `accept_verdict` adopts a counter draft, as a `proposal_responded` with the new `payload_hash`.

Every `ALLOWED_TRANSITIONS` edge maps to exactly one type, so the type is a function of the edge:

| Edge | Engine path | Type |
|---|---|---|
| (none) → `submitted` | `submit_proposal` creates the row | `proposal_submitted` |
| `submitted` → `rule_failed` | a rule fails | `proposal_rule_checked` |
| `submitted` → `rule_passed` | every rule passes | `proposal_rule_checked` |
| `rule_passed` → `rule_passed` | `_resubmit` adopts a stranded row and its rules pass | `proposal_submitted` |
| `rule_passed` → `judged_accept`, `judged_reject`, `judged_counter` | `_judge_round` gets a verdict | `proposal_judged` |
| `rule_passed` → `escalated` | `_judge_round` finds `round > round_limit` | `proposal_escalated` |
| `judged_accept` → `accepted` | `accept_verdict` | `proposal_responded` |
| `judged_reject` → `rejected` | `accept_verdict` | `proposal_responded` |
| `judged_counter` → `accepted` | `accept_verdict`, adopting the counter draft | `proposal_responded` |
| `judged_reject` → `rule_passed` | `counter` | `proposal_responded` |
| `judged_counter` → `rule_passed` | `counter` | `proposal_responded` |
| `judged_accept` → `escalated` | `reject_verdict` (`reject_after_accept`) | `proposal_responded` |
| `judged_counter` → `escalated` | `reject_verdict` (`reject_after_counter`) | `proposal_responded` |

`proposal_rule_checked` is the first submission's check. A revision's passing check belongs to the event that moves the row: `proposal_responded` for a counter, `proposal_submitted` for a resubmission. Nothing else writes a proposal event:

- A counter or resubmission whose revision fails the rules leaves the row where it was. The call returns its violations and writes nothing, so `respond`'s key stays free for the corrected retry, as today.
- `judge_unavailable` leaves the row in `rule_passed` and writes nothing.
- A refusal (`project_not_found`, `tenant_mismatch`, `illegal_action`, `version_conflict`, `idempotency_key_conflict`) writes nothing.
- `ConformanceCheckCache` stays a cache (answer 1).

One `submit` writes up to three events: `proposal_submitted`, `proposal_rule_checked`, then `proposal_judged` or `proposal_escalated`. Each lands in its own transaction, as each transition does today, and `correlation_id` ties them. One `respond` writes one or two, in the transaction that also writes its `ProposalResponse`.

### Spec and release events

| Type | Stream | Written by | Payload |
|---|---|---|---|
| `spec_version_locked` | `spec:<spec_id>` | `ibuki.lock` (pillar 4 child 4) | `version`, `proposal_id`, `content_hash` |
| `release_cut` | `release:<release_id>` | `cut_release` (pillar 4 child 3) | `version`, `scheme`, `manifest_hash`, `predecessor_release_id`, `item_count` |

- `content_hash` is `sha256_hex(SpecVersion.content)`, the value pillar 4 already stores in `ReleaseItem.content_hash`.
- A lock's `occurred_at` is its `locked_at`, and a cut's is its `cut_at`: one timestamp per row and event.
- `SpecVersion` and `Release` stay the record of content. The events put locks and cuts in the one log, ordered, attributed and correlated.
- `ibuki.lock` locks the `Spec` row (`select_for_update()`) before it appends. `cut_release` already holds the project row, and its stream is new.

### Task events

Pillar 7's nine types, by name: `task_created`, `task_updated`, `task_retargeted`, `task_claimed`, `task_released`, `lease_broken`, `task_transitioned`, `task_commented`, `task_imported`. Their writers, payloads and fold are pillar 7's ([§ Events (pillar 8 contract)](07-task-orchestration.md#events-pillar-8-contract)), and task semantics stay in [#25](https://github.com/weyucou/ibuki/issues/25). One task call writes at most one event, so that event carries the call's key.

One addition to pillar 7's payloads: a `task_created` whose `state` is `done` carries `resolution`. Only an import writes one (fact 12). Pillar 7 imports an open issue in `done` as `completed`, and the [parity run](#parity-run-r2) takes a closed issue's `stateReason`. Without the field, the fold and the metrics would see a `done` task with no resolution.

Flow metrics read two of them: `task_created` (`state`, `resolution`, `occurred_at`) and `task_transitioned` (`to`, `resolution`, `occurred_at`).

### Legacy type

`proposal_transitioned`, `schema_version` 0: a `ProposalEvent` row copied at migration ([Migration from `ProposalEvent`](#migration-from-proposalevent)). Payload `from`, `to`. No code writes it.

## Storage and immutability

1. **Application guard.** `events/models.py` takes the `AppendOnlyEventError` pattern from `proposals/models.py`: `Event.save()` on an existing row, `EventQuerySet.update()` (and through it `bulk_update()`) and every `delete()` raise.
2. **Row trigger.** Migration `events/0002_append_only_trigger` is a `RunSQL` whose reverse drops both objects:

   ```sql
   CREATE FUNCTION events_reject_change() RETURNS trigger
   LANGUAGE plpgsql AS $$
   BEGIN
       RAISE EXCEPTION '% on % rejected: the event log is append-only', TG_OP, TG_TABLE_NAME
           USING ERRCODE = 'insufficient_privilege';
   END;
   $$;

   CREATE TRIGGER events_event_append_only
       BEFORE UPDATE OR DELETE ON events_event
       FOR EACH ROW EXECUTE FUNCTION events_reject_change();
   ```

   It stops raw SQL, cascades and the table owner, which is the role tests run as. SQLSTATE `42501` reaches Django as `ProgrammingError`, the class #14's revoked grants raise, so tests written now still hold after #14. One trigger needs no new dependency such as django-pgtrigger.
3. **Grants**, with #14: the runtime role gets `SELECT, INSERT` on `events_event` and does not own it, because an owner can disable triggers. `ProposalEvent` and the releases carry the same deferral.

**No `BEFORE TRUNCATE` trigger.** The research entry adds one, since `TRUNCATE` skips row triggers. It would fail every `TransactionTestCase` teardown: `flush` truncates every table (fact 8), and pillars 4 and 7 depend on those tests. #14's grants close `TRUNCATE` for the runtime role. [research-playbook#104](https://github.com/weyucou/research-playbook/pull/104) adds this caveat to the entry.

**Schema evolution.** A new envelope column is nullable or has a `db_default`. A payload change bumps `schema_version`, and readers upcast. No migration backfills an event.

**Corrections are compensating events.** The aggregate's own next move undoes a wrong one: a task reopens (`done → backlog`), and a mistaken accept is superseded by a new proposal (`supersedes`). v1 has no generic void event.

**Retention.** `PROTECT` keeps a tenant or project with events. [Pillar 2](02-mcp-server-tenant-auth.md#uniqueness-keys) gives specs and proposals `RESTRICT` so that a tenant delete can cascade through them; once a tenant has events, which every proposal writes, that delete is refused.

### The append service

```python
def append(
    *, tenant: Tenant, project: Project, stream: str, expected_version: int,
    type: EventType, payload: dict[str, Any], actor: str, actor_kind: ActorKind,
    idempotency_key: str | None = None, request_fingerprint: str = "",
    occurred_at: datetime | None = None, schema_version: int = 1,
) -> Event: ...
```

- It refuses to run outside `transaction.atomic()`: the event and its projection commit together or not at all.
- It inserts `stream_version = expected_version + 1`. The caller has already serialised on the aggregate: the proposal compare-and-swap, the task row lock (pillar 7), the `Spec` row lock in `ibuki.lock`. A stale append raises `StreamConflictError`, translated from the `IntegrityError`.
- It reads `correlation_id` from a contextvar. `mcp_server.context.tenant_context()` binds the request id, and a management command or migration binds one per run. Unbound, `append()` refuses.
- It validates `payload` against the type's pydantic model in `events/types.py` (`extra="forbid"`), so no payload grows a free-text field by accident.

## Projections

| Aggregate | Rebuilt from events | Content, checked by hash |
|---|---|---|
| Proposal | `state`, `round`, `version`, `escalation_reason` | `payload` (`payload_hash`), `judge_verdict` (`verdict_hash`) |
| Spec version | `locked_at` | `content` (`content_hash`) |
| Release | nothing: `Release` and `ReleaseItem` are the immutable record | `manifest_json` (`manifest_hash`) |
| Task | `Task`, `TaskRelation`, the lease's `holder` and `epoch` (pillar 7) | none: task events carry their own text |

- **Proposal fold** (`proposals/projection.py`). Start at `state=submitted`, `round=1`, `escalation_reason=""`. Each event sets `state = to`, `round` from its payload, and `version = stream_version`. An event with `to=escalated` sets `escalation_reason` from `reason`. `Proposal.version` becomes the `stream_version` of the last event applied, as `Task.version` is: a new proposal starts at 1 with its `proposal_submitted`, so the compare-and-swap and the stream agree on one number. The field defaults to 0 today (fact 2), so child B changes the default to 1 ([Migration](#migration-from-proposalevent), step 2).
- **Payload-derived columns** (`feature_id`, `schema_version`, `scope_in`, `supersedes`) follow `payload`, as `_payload_fields()` writes them today.
- **`judge_verdict` is content.** A verdict's reasoning and counter draft are text about the spec, so the event holds the decision, its confidence, the model and `verdict_hash` (answer 5). No verdict is lost: the latest sits in `Proposal.judge_verdict`, and each earlier one in the `ProposalResponse` that answered it. The judge writes only to a row in `rule_passed`, and a row gets there by a first submission, with no verdict yet, or by a `counter`, which stores the verdict it answers.
- **Drift test, per aggregate:** replay equals the stored fields, and each hash equals `sha256_hex` of its content column. A copied stream (`schema_version` 0) cannot rebuild `round`, so the proposal test skips it; such streams exist only in dev databases (fact 7).
- **Rebuild** replays one stream through its fold. v1 runs folds in the drift tests only; a repair command waits for a real drift ([Out of scope](#out-of-scope-v1)).
- **Not projections:** `ProposalResponse` (respond's ledger and its stored results), `ConformanceCheckCache`, `TaskLease.expires_at` (renewals are not logged, per pillar 7) and the proposal's `created_at` and `updated_at`.

## Idempotency

| Write | Key | Stored on |
|---|---|---|
| `ibuki.respond` | `client_request_id` (shipped) | `proposal_responded`. `ProposalResponse` stays the replay ledger |
| pillar 7's task writes, `renew_lease` aside | `idempotency_key` | the call's one event |
| pillar 7's GitHub import | `import:github:<node_id>` | each imported event |
| `ibuki.submit`, `ibuki.lock`, `ibuki.cut_release` | none in v1 | — |

A duplicate of a keyed task write, as pillar 7 sets out:

1. **Same key, same fingerprint:** the stored result, rebuilt from its event, with `replayed: true`. Nothing is written.
2. **Same key, other arguments:** `IDEMPOTENCY_KEY_REUSED`. Nothing is written.
3. **Concurrent duplicates** both pass the lookup. The second insert fails `UNIQUE(tenant, idempotency_key)`, rolls back with its projection write, and is answered from the winner's event, as in 1 or 2.
4. **A refused call** writes no event, so its key stays free for the corrected retry.
5. **Keys never expire.** A key lives as long as its event.

`ibuki.respond` keeps its shipped answers: a replay returns `ProposalResponse.result` verbatim, and a reused or raced key returns `idempotency_key_conflict`. The `proposal_responded` insert joins the transaction that writes `ProposalResponse`, so a key raced on the event takes the same `IntegrityError` path. The import skips an existing key whatever its fingerprint (pillar 7).

One key space per tenant serves every tool, because a key names one request: a key reused in another tool is refused, as `IDEMPOTENCY_KEY_REUSED` or, from `respond`, `idempotency_key_conflict`.

Keyless writes stay safe to retry. A retried `submit` adopts its stranded row or fails `duplicate_feature_id` against the first submission, so one `feature_id` never has two live proposals. A retried `cut_release` bundles only what was locked after the first cut, so an immediate retry gets `EMPTY_RELEASE` (pillar 4). A retried `ibuki.lock` is [open item 2](#open-items).

## Migration from `ProposalEvent`

Child B, in order. Migration numbers are set at merge time.

1. A `RunPython` migration in `proposals` copies each `ProposalEvent`, per proposal in `(created_at, pk)` order, to a `proposal_transitioned` event: `schema_version=0`, `stream_version` 1, 2, …, `actor=system:migration`, `actor_kind=system`, `occurred_at=created_at`, payload `{from, to}`, one `correlation_id` for the run. A proposal whose event count differs from its `version` stops the migration. It has no reverse, because events cannot be deleted.
2. The code moves: `Proposal.transition_to()` appends through `events.append()`, and creating a proposal appends `proposal_submitted` in the insert's transaction. The `Proposal.version` default changes from 0 to 1, so a new row starts at its first event's `stream_version` and the first compare-and-swap expects 1. Existing rows keep the `version` that step 1 checked.
3. A second migration deletes `ProposalEvent` and its guard.

Dev and test data only (fact 7).

## Flow metrics

### Definitions

| Metric | kicore (`compute_issue_metrics`) | ibuki (`events/metrics.py`) |
|---|---|---|
| Cycle time | first `in-progress` status → last `done` status, else `closed_at`. None if never `in-progress` | first move to `in-progress` → last move to `done`. None if never `in-progress` |
| Lead time | first status change → the same end | `task_created.occurred_at` → the same end. On import, that is the first board status change (pillar 7) |
| Throughput | closed issues, PRs excluded, any close reason | tasks whose latest move is to `done` and whose last `done` falls in the window, any `resolution` |
| Throughput, completed | — | the same with `resolution='completed'`: new, beside the parity number |
| Median | `statistics.median` of the non-null values, in hours | `percentile_cont(0.5)`, which skips NULLs and interpolates an even count the same way, in hours |
| Coverage | — | `cycle_time_count`, the tasks behind the cycle-time median. The SOP: "No median without its coverage" |
| Window | the last `--days` (30), by `updated_at` (fact 9) | last `done` in `[now − days, now)`, as the SOP's throughput counts |

A **move** is a `task_transitioned`, into its `to`, or a `task_created`, into its `state`. kicore's moves are an issue's board status changes from `transitions[0]` on. Pillar 7's import writes the first of those as `task_created` and only the later ones as `task_transitioned` (fact 12). An imported task that entered the board in `in-progress` therefore starts its cycle at `task_created`. One whose first and only status is `done` is done there, with a lead time of 0. A native task starts in `backlog` or `planned`, so only its `task_transitioned` events reach `in-progress` or `done`.

Lead time reads `task_created.occurred_at`, not the stream's earliest `occurred_at`: an imported comment can carry a GitHub time from before the first status change.

### Worked example

A report run at 2026-12-07 06:00 JST with `days=30` covers `[2026-11-06T21:00Z, 2026-12-06T21:00Z)`. Seven task streams in project `ibuki`, showing the events that decide each result (gaps in `v` are other events). `#31` and `#32` were imported, so their `task_created` holds their first board status (fact 12):

| Task | `v` | Event | `occurred_at` (UTC) |
|---|---|---|---|
| `#12` | 1 | `task_created` in `backlog` | 11-10 09:00 |
| | 4 | → `in-progress` | 11-12 08:05 |
| | 5 | → `in-review` | 11-13 12:00 |
| | 7 | → `in-progress` (rework) | 11-13 15:00 |
| | 8 | → `in-review` | 11-14 09:00 |
| | 9 | → `done`, `completed` | 11-14 17:05 |
| `#15` | 1 | `task_created` in `planned` | 11-01 00:00 |
| | 3 | → `in-progress` | 11-02 00:00 |
| | 5 | → `done`, `completed` | 11-04 00:00 |
| | 6 | → `backlog` (reopened) | 11-20 00:00 |
| | 9 | → `in-progress` | 11-21 00:00 |
| | 11 | → `done`, `completed` | 11-22 00:00 |
| `#20` | 1 | `task_created` in `backlog` | 11-25 10:00 |
| | 2 | → `done`, `not_planned` | 11-26 10:00 |
| `#9` | 3 | → `done`, `completed` | 10-30 00:00 |
| `#21` | 2 | → `done`, `completed` | 11-16 00:00 |
| | 3 | → `backlog` (reopened) | 11-18 00:00 |
| `#31` | 1 | `task_created` in `in-progress` (imported) | 11-20 09:00 |
| | 5 | → `done`, `completed` | 11-21 21:00 |
| `#32` | 1 | `task_created` in `done`, `completed` (imported: its only status) | 11-27 12:00 |

| Task | Cycle time | Lead time | Counted |
|---|---|---|---|
| `#12` | 11-12 08:05 → 11-14 17:05 = 57.0 h | 11-10 09:00 → 11-14 17:05 = 104.1 h | yes |
| `#15` | 11-02 → 11-22 = 480.0 h, including the 16 days in `done` before the reopen: kicore's span | 11-01 → 11-22 = 504.0 h | yes, by its last `done` |
| `#20` | none: never `in-progress` | 24.0 h | yes, in `throughput` only |
| `#9` | — | — | no: done before the window |
| `#21` | — | — | no: reopened and open |
| `#31` | 11-20 09:00 → 11-21 21:00 = 36.0 h, from `task_created` | 36.0 h | yes |
| `#32` | none: never `in-progress` | 0.0 h: created in `done` | yes, done at `task_created` |

The result is `throughput` 5, `throughput_completed` 4, `median_cycle_time_hours` 57.0 (the middle of 36.0, 57.0 and 480.0) over `cycle_time_count` 3, and `median_lead_time_hours` 36.0 (the middle of 0.0, 24.0, 36.0, 104.1 and 504.0). kicore's `compute_issue_metrics` returns the same per-issue numbers from the matching board history. There, `#20` is closed as not planned from `backlog` and takes the `closed_at` fallback, and `#31` and `#32` enter the board in `in-progress` and `done`. `statistics.median` gives the same medians. Read from `task_transitioned` alone, `#31` would have no cycle time and `#32` would not count: `throughput` 4 and a median cycle time of 268.5.

### Query

`events/metrics.py`, with the tenant, the project (null for the whole tenant) and the window as parameters:

```sql
WITH move AS (
    SELECT stream, project_id, type, stream_version, occurred_at,
           CASE type WHEN 'task_created' THEN payload->>'state'
                     ELSE payload->>'to' END AS to_state,
           payload->>'resolution'            AS resolution
      FROM events_event
     WHERE tenant_id = %(tenant)s
       AND (%(project)s::bigint IS NULL OR project_id = %(project)s)
       AND type IN ('task_created', 'task_transitioned')
), task AS (
    SELECT stream, project_id,
           min(occurred_at) FILTER (WHERE type = 'task_created')    AS created_at,
           min(occurred_at) FILTER (WHERE to_state = 'in-progress') AS started_at,
           max(occurred_at) FILTER (WHERE to_state = 'done')        AS done_at,
           (array_agg(to_state ORDER BY stream_version DESC))[1]   AS last_state,
           (array_agg(resolution ORDER BY stream_version DESC))[1] AS resolution
      FROM move
     GROUP BY stream, project_id
), done AS (
    SELECT stream, project_id, done_at, resolution,
           extract(epoch FROM done_at - started_at) / 3600 AS cycle_time_hours,
           extract(epoch FROM done_at - created_at) / 3600 AS lead_time_hours
      FROM task
     WHERE last_state = 'done'
       AND done_at >= %(start)s AND done_at < %(end)s
)
SELECT count(*)                                                      AS throughput,
       count(*) FILTER (WHERE resolution = 'completed')              AS throughput_completed,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY cycle_time_hours) AS median_cycle_time_hours,
       count(cycle_time_hours)                                       AS cycle_time_count,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY lead_time_hours)  AS median_lead_time_hours
  FROM done;
```

`move` reads a `task_created` as the move into its `state` ([Definitions](#definitions)). `group_by=project` groups the last select by `project_id`, and `include_items` returns the `done` rows. There is no metrics table: the query scans the tenant's task events through `Index(tenant, type)`, well inside answer 6's threshold.

### Deviations from kicore

1. **Window (D3).** kicore's `since` filters on `updated_at`, so it also counts an issue closed before the window and touched inside it. ibuki counts a task by its last `done`. On one history kicore reads at or above ibuki.
2. **Done is the close.** kicore counts closed issues; an open issue sitting in the `done` column is not one. In ibuki, `done` is the close. Pillar 7 imports an open issue in `done` as `done`, and it counts.
3. **No `closed_at` fallback.** Every ibuki close is a `done` event. The parity import adds a closing `done` for a closed issue whose last column is something else ([Parity run](#parity-run-r2)). kicore ends such an issue at its last earlier `done`, if it has one, even though the issue left `done` before it closed. The closing transition ends it at `closedAt` instead, so its times differ, and the R2 report names it.
4. **Every task has a lead time.** kicore has none for a closed issue that never changed status, yet counts it in throughput. Every ibuki task starts with `task_created`, so the lead-time median can have more samples than kicore's.
5. **Scope.** kicore reads every closed issue of each repo with an item on one of the org's first 20 boards, boarded or not. ibuki reads one project or all of the tenant's (D2, D4).
6. **One state machine.** kicore merges status changes from every board an issue sits on and matches the strings `in-progress` and `done`, so a renamed column yields `N/A`. ibuki's states are an enum.
7. **Reopen.** Both measure from the first `in-progress` to the last `done`, including time spent in `done` before a reopen. Time in state is out of scope.
8. **Rounding.** kicore prints hours to 0.1. `ibuki.flow_metrics` returns unrounded floats, and the caller rounds.
9. **The SOP's lead time** (fact 11) starts at issue creation. For a native task, creation and board entry are one event, so the two agree. For an imported task, `task_created.payload.source_created_at` keeps the issue's creation time.

## Flow metrics tool

`ibuki.flow_metrics`, in `mcp_server/tools.py`:

| | |
|---|---|
| Input | `project` (optional, D2), `days` (1–365, default 30), `group_by` (`none` \| `project`, default `none`), `include_items` (default `false`) |
| Output | the object below |
| Errors | `MetricsErrorCode`: `PROJECT_NOT_FOUND`, and `INVALID_ARGUMENTS` for a value outside those ranges. Transport as pillar 7: `isError: true`, with `{"error": {code, message}}` in `structuredContent` |
| Annotations | `readOnlyHint: true`. The description says "work item", as pillar 7's do |
| Logging | `tool.invoked` only, as every read; it carries `project_id` when `project` is given |

```jsonc
{
  "window": {"start": "2026-11-06T21:00:00Z", "end": "2026-12-06T21:00:00Z", "days": 30},
  "projects": ["ibuki"],               // every project the numbers cover: D4's footer
  "throughput": 5,
  "throughput_completed": 4,
  "median_cycle_time_hours": 57.0,     // null when no counted task has a cycle time
  "cycle_time_count": 3,
  "median_lead_time_hours": 36.0,
  "groups": null,                      // group_by=project: one entry per project, the fields above
  "items": null                        // include_items: [{task_id, project, number, done_at, resolution,
                                       //   cycle_time_hours, lead_time_hours}], newest done_at first
}
```

- The tenant comes from the token. An unknown project and another tenant's are the same `PROJECT_NOT_FOUND`.
- Without `project`, the numbers cover every project in the token's tenant, as kicore's report covers the org (D2).
- `end` is the database clock at the call, and `start = end − days`.
- Items carry no titles: the metrics read `Event` alone, and `ibuki.get_task` serves a title.
- `groups` lists every covered project, zero throughput included.

## Parity and retirement

| # | Step | Owner | Gate |
|---|---|---|---|
| R1 | Children A–C merge | ibuki-backend: [#69](https://github.com/weyucou/ibuki-backend/issues/69), [#70](https://github.com/weyucou/ibuki-backend/issues/70), [#71](https://github.com/weyucou/ibuki-backend/issues/71) | — |
| R2 | [Parity run](#parity-run-r2): one 30-day window, ibuki beside kicore; the report goes on #26 | child D, [ibuki-backend#72](https://github.com/weyucou/ibuki-backend/issues/72) | throughput equal; each median within 5 %; every difference explained |
| R3 | Repoint ellen-core. `ellen-flow-metrics-daily` calls `ibuki.flow_metrics` (`days=30`) and posts the summary to Slack; `kicore.retro_metrics` reads `median_cycle_time_hours` from `ibuki.flow_metrics` (`days=7`). Delete the GitHub collector, its tests and the `issue-tracker` commit step | child E, [ellen-core#405](https://github.com/weyucou/ellen-core/issues/405) (Ellen) | R2 passed; [ibuki-backend#14](https://github.com/weyucou/ibuki-backend/issues/14) deployed; an `agent` token for tenant `weyucou` in Ellen's environment |
| R4 | Freeze `weyucou/issue-tracker`: close issue #7 and PRs #6 and #8 as superseded, then commit a README that points to ibuki. `metrics/2026-04.md` to `2026-12.md` stay readable | child F, [ibuki-backend#73](https://github.com/weyucou/ibuki-backend/issues/73): Ellen in an attended session (F is `ellen:manual-only`) | R3 merged; one green daily run |
| R5 | Archive `weyucou/issue-tracker` | child F: a human org admin | R4 |

After R3 the daily report lives in Slack. The log keeps every window recomputable, so no report file is kept. Projects not yet in ibuki drop out of the report, and its footer names the projects it covers (D4).

### Parity run (R2)

`manage.py flow_metrics_parity --repo <owner/name> [--repo …] --days 30 --kicore-report <file>`, from child D:

1. **A disposable database.** Events cannot be deleted, so the run writes a scratch tenant into a throwaway Postgres, never the dev database.
2. **Import.** Each repo's issues closed in the window go into their own scratch project, through [ibuki-backend#64](https://github.com/weyucou/ibuki-backend/issues/64)'s importer and the `--closed-since` option child D adds; pillar 7 imports open issues only. A closed issue whose last column is not `done` gets a closing `task_transitioned` to `done` at `closedAt`, with `resolution` from `stateReason` and actor `system:flow_metrics_parity`: kicore's `closed_at` fallback. An issue whose last column is `done` needs none, because its last move is already into `done`. When `done` was its only status, that move is its `task_created`, with `resolution` from `stateReason` ([Task events](#task-events)).
3. **kicore.** `uv run python -m kicore.flow_metrics --dry-run --days 30`, run at the same time, writes the report the command reads. A kicore issue missing from the import closed before the window (D3): the report lists it and leaves it out of the comparison.
4. **Compare** throughput, both medians, and each issue's cycle and lead time.

The gate: throughput equal, except an issue moved to `done` and closed on opposite sides of the window start, which the report names; each median within 5 % of kicore's; every per-issue difference named with its cause.

## Logging contract

Per the [Logging Standard](https://github.com/weyucou/sops/blob/main/standards/logging.md), beside `tool.invoked` and each pillar's own records. These records carry no payload and no idempotency key. Every record already carries `request_id`, which is the `correlation_id` (fact 6).

| Event | Level | Fields |
|---|---|---|
| `event.appended` | DEBUG | `event_id`, `type`, `stream`, `stream_version`, `actor_kind` |
| `event.idempotent_replay` | INFO | `event_id`, `type`, `stream` |
| `event.stream_conflict` | WARNING | `stream`, `stream_version`: a stale append, so a writer skipped its aggregate lock |
| `event.duplicate_write_failed` | WARNING | `error`, `event_id`: a duplicate's write failed, and the call was answered from the stored event. `error` is the class name of the failure only, because Postgres quotes the key in the text of a unique violation |

`event.appended` is DEBUG because each write's own INFO record (`proposal.responded`, `task.transitioned`, …) already says what happened.

## Module layout

```
weyucou/ibuki-backend/
├── backend/
│   ├── events/                             # NEW Django app
│   │   ├── models.py                       # Event, ActorKind, EventQuerySet (application guard)
│   │   ├── service.py                      # append(), the key lookup, request_fingerprint()
│   │   ├── context.py                      # the correlation_id contextvar
│   │   ├── types.py                        # EventType and one pydantic payload model per type
│   │   ├── metrics.py                      # the flow-metrics query
│   │   ├── schemas.py                      # FlowMetrics wire contract, MetricsErrorCode
│   │   ├── errors.py                       # AppendOnlyEventError, StreamConflictError, IdempotencyKeyReusedError
│   │   ├── admin.py                        # read-only
│   │   ├── management/commands/flow_metrics_parity.py
│   │   ├── migrations/{0001_initial,0002_append_only_trigger}.py
│   │   └── tests/
│   ├── proposals/
│   │   ├── models.py                       # EXISTING: transition_to() → events.append(); ProposalEvent removed
│   │   ├── engine.py                       # EXISTING: actors and payloads per event
│   │   └── projection.py                   # NEW: replay(), the fold the drift test compares
│   └── mcp_server/
│       ├── tools.py                        # EXISTING: ibuki.flow_metrics
│       └── context.py                      # EXISTING: tenant_context() binds the correlation id
└── docs/event-log.md
```

## Child issue split

Filed before this doc merged, in `backlog` without `action:plan`, as #27 filed #24's children: A–D and F in `weyucou/ibuki-backend` (Ibuki board), E in `weyucou/ellen-core` (General Tasks board). Each carries `blocked` until its dependencies close, and F also carries `ellen:manual-only`. Once unblocked, a child moves to `planned` with `action:plan`. All share the DoD: gitleaks, ruff, pyright, pytest, security checklist.

| # | Issue | Child | Complexity | Depends on |
|---|---|---|---|---|
| A | [ibuki-backend#69](https://github.com/weyucou/ibuki-backend/issues/69) | `events` app: `Event` and the envelope, `append()` and the correlation context, application guard and trigger, idempotency and fingerprint, read-only admin | medium | [#59](https://github.com/weyucou/ibuki-backend/issues/59) (`current_token()`, `principal_kind`) |
| B | [ibuki-backend#70](https://github.com/weyucou/ibuki-backend/issues/70) | Proposal events: `transition_to()` → `append()`, the `Proposal.version` default 0 → 1, the five types with the LLM actor, the `ProposalEvent` copy and removal, the proposal fold and drift test | medium | A |
| C | [ibuki-backend#71](https://github.com/weyucou/ibuki-backend/issues/71) | `events/metrics.py`, `ibuki.flow_metrics`, the kicore-oracle test | medium | A, [#61](https://github.com/weyucou/ibuki-backend/issues/61), [#52](https://github.com/weyucou/ibuki-backend/issues/52) |
| D | [ibuki-backend#72](https://github.com/weyucou/ibuki-backend/issues/72) | `flow_metrics_parity`, the importer's `--closed-since` with closing transitions, the R2 report on #26 | simple | C, [#64](https://github.com/weyucou/ibuki-backend/issues/64) |
| E | [ellen-core#405](https://github.com/weyucou/ellen-core/issues/405) | Repoint `ellen-flow-metrics-daily` and `kicore.retro_metrics` to `ibuki.flow_metrics`, post to Slack, delete the GitHub collector and the `issue-tracker` commit | medium | D passed, [#14](https://github.com/weyucou/ibuki-backend/issues/14) |
| F | [ibuki-backend#73](https://github.com/weyucou/ibuki-backend/issues/73) | Retire `weyucou/issue-tracker`: freeze, then archive (`ellen:manual-only`) | simple | E |

- Lock and release events go into pillar 4 children 3 and 4 ([pillar 4 → Child issue split](04-release-management.md#child-issue-split)), which depend on A.
- [ibuki-backend#61](https://github.com/weyucou/ibuki-backend/issues/61) (task events) depends on A, which replaced its "#26's event-store child (not filed yet)".
- E adds ellen-core's first MCP client: its dependencies are `croniter`, `flask`, `boto3`, `pydantic`, `jinja2` and `pyyaml`. A `claude` cron job with ibuki's MCP server configured is the alternative; E chooses.

## Testing strategy

| Behaviour | Test |
|---|---|
| The trigger rejects UPDATE and DELETE from the table owner | `events/tests/test_immutability.py::test_trigger_rejects_update`, `::test_trigger_rejects_delete` (raw SQL; `ProgrammingError`, SQLSTATE `42501`) |
| The application guard | `test_immutability.py::test_save_existing_rejected`, `::test_queryset_update_rejected`, `::test_bulk_update_rejected`, `::test_delete_rejected` |
| `flush` still truncates | `test_immutability.py::test_transaction_test_case_flush_succeeds` (`TransactionTestCase`) |
| A tenant or project with events is kept | `test_models.py::test_tenant_with_events_protected`, `::test_project_with_events_protected` |
| A stale append fails | `test_service.py::test_stale_expected_version_raises_stream_conflict` |
| `append()` needs a transaction and a correlation id | `test_service.py::test_append_outside_atomic_refused`, `::test_append_without_correlation_refused` |
| Payloads are closed per type | `test_types.py::test_payload_extra_field_refused` (parametrised over the catalogue) |
| Idempotency | `test_service.py::test_repeated_key_returns_stored_event`, `::test_reused_key_other_fingerprint_refused`, `::test_concurrent_duplicate_one_wins` (two connections, `TransactionTestCase`) |
| Every edge has one type | `proposals/tests/test_events.py::test_every_allowed_edge_has_one_type` (parametrised over `ALLOWED_TRANSITIONS`) |
| A new proposal starts at version 1 | `test_events.py::test_submit_version_equals_stream_version` |
| The verdict event | `test_events.py::test_judged_actor_is_model_that_ran`, `::test_judged_payload_holds_hash_not_reasoning` |
| A failed revision writes nothing | `test_events.py::test_counter_failing_rules_writes_no_event` |
| One call, one correlation id | `test_events.py::test_submit_events_share_correlation_id` |
| Proposal row equals replay | `proposals/tests/test_projection.py::test_row_equals_replay` (`hypothesis` stateful test over submit and respond, stub judge) |
| The `ProposalEvent` copy | `proposals/tests/test_migrations.py::test_events_copied_as_legacy` |
| Lock and cut each append one event | pillar 4 child 4 `test_tools.py::test_lock_appends_spec_version_locked`; child 3 `test_cut_release.py::test_cut_appends_release_cut` |
| Metrics equal kicore's | `events/tests/test_metrics.py::test_matches_kicore_oracle`: the same transitions through kicore's `compute_issue_metrics`, vendored from ellen-core `3357cbf` as the oracle, and through the query. Includes an import whose first status is `in-progress` and one whose first and only status is `done` |
| Medians | `test_metrics.py::test_median_matches_statistics_median` (`hypothesis`, even and odd counts) |
| The worked example | `test_metrics.py::test_worked_example` (the seven streams above) |
| Tool contract | `mcp_server/tests/test_flow_metrics_tool.py::test_project_optional_covers_tenant`, `::test_unknown_project_not_found`, `::test_other_tenant_project_not_found`, `::test_group_by_project_lists_every_project`, `::test_items_carry_no_titles`, `::test_days_out_of_range_invalid_arguments` |
| Parity import | `events/tests/test_parity.py::test_closed_issue_without_done_column_gets_closing_transition`, `::test_kicore_issue_closed_before_window_reported`, `::test_first_status_in_progress_keeps_cycle_time`, `::test_only_status_done_counted_without_closing_transition` |

Two-connection tests are `TransactionTestCase`s on Postgres in CI. No test reaches GitHub or Anthropic.

## Out of scope (v1)

- Cross-tenant analytics
- Snapshots and partitions (answer 6)
- Async projectors and outbox consumers. A poller must not checkpoint on `id`
- WIP, work-item age and time in state
- Backfilling closed GitHub history (answer 4): `issue-tracker/metrics/` is the archive
- Redaction and crypto-shredding (answer 5; [open item 3](#open-items))
- A projection repair command, until a deployed database drifts
- The `BEFORE TRUNCATE` trigger and DB grants: [ibuki-backend#14](https://github.com/weyucou/ibuki-backend/issues/14)
- Idempotency keys on `submit`, `lock` and `cut_release`
- `causation_id`
- Changing `sops-flow`, the SOP's own report

## Decisions

Defaults stand unless a `**DECISION**` comment on [#26](https://github.com/weyucou/ibuki/issues/26) overrides them.

1. **D1 — one table for every aggregate.** **Default:** one `events.Event`. Metrics, audit and a future outbox read one place, and `stream` keeps aggregates apart. A table per domain would repeat the envelope, the trigger and the key space.
2. **D2 — `ibuki.flow_metrics` without `project`.** Pillar 2 has a list call name its project, and kicore's report is org-wide. **Default:** `project` is optional, and omitting it covers every project in the token's tenant. [Pillar 2 → Project selection](02-mcp-server-tenant-auth.md#project-selection) records the exception.
3. **D3 — kicore's `since` quirk.** **Default:** kicore stays as it is. The parity run drops kicore's issues closed before the window and lists them. A fix to a tool being retired is not worth its review.
4. **D4 — repos not in ibuki after R3.** **Default:** they drop out of the daily report, whose footer lists the projects it covers. v1 is done when ibuki itself runs without GitHub issues, and a GitHub-sourced report would keep the collector, and with it `issue-tracker`, alive.

## Open items

1. **Pillar 3's design doc** ([#9](https://github.com/weyucou/ibuki/issues/9)). The proposal mapping is locked against the shipped engine. When #9's doc lands, check that it names the same edges; a new edge needs a type here.
2. **A repeated `ibuki.lock`** (pillar 4 child 4). `ibuki.lock` calls `add_version()` and then `lock()`, and nothing links a proposal to the version it locked, so a retried lock would lock a second copy. Recommended: under the `Spec` row lock, look for the proposal's `spec_version_locked` (payload `proposal_id`) in the spec stream, and return it with `replayed: true`.
3. **Task text in the log.** Answer 5 keeps spec text out. Pillar 7's task events carry titles, bodies and comments, because `Task` is rebuilt from them, so personal data in task text has no redaction path in v1. The first redaction request reopens crypto-shredding.
