# Enterprise Agent cancellation stop-confirmation, residual isolation, and resource reclamation evidence-chain selection FAQ (Route A `AKS UID-bound evidence chain` vs Route B `ACA Dynamic Sessions lifecycle adapter` vs Route C `third-party sandbox broker adapter` vs Route D `Future.cancel()/stream-break only anti-pattern`)

> **Scope boundary (new in #650):** this topic focuses on **post-cancel stop confirmation and evidence-chain closure** for a specific `tenant/run/attempt/resource_uid`. It does **not** claim cloud-runtime execution success, real vendor billing proof, or production stop/delete outcomes.
>
> **De-dup boundary:** this guide does not repeat #289 (async MCP/SSE cancellation propagation), #285 (release drain), #310 (warm-pool 1:1 claim), or #332 (idle reaper). It only addresses **what evidence is sufficient to conclude an attempt is truly stopped and reclaimed**.

## 1) Executive summary
- **Recommendation (Route A):** Keep cancellation intent, stop observation, cleanup result, quota-return signal, and billing-observation as **separate verifiable artifacts** under one attempt identity; close only when all required artifacts are present and non-conflicting.
- **Why:** API accept (`202`) or channel break does not prove process stop; process stop does not prove wipe; wipe does not prove quota/accounting release.
- **Decision policy:** unknown/missing/conflicting evidence must route to human review, never synthetic success.

## 2) Decision question and acceptance boundary
This FAQ answers:
1. What identity model prevents old ACKs from closing new attempts with the same resource name?
2. Which evidence proves **attempt-level stop**, not only cancellation intent acceptance?
3. How do we keep cleanup/quota/billing as independent closure dimensions?

Accepted in this artifact:
- static architecture guidance;
- offline deterministic contract and mock validation;
- Mermaid syntax-valid workflow/architecture diagrams.

Not accepted in this artifact:
- real cloud stop/delete execution evidence;
- real SDK interop proof against live clusters;
- production billing correctness certification.

## 3) Domain assumptions and non-goals
Assumptions:
- tenant isolation is already defined by platform identity and policy.
- trusted adapter can map raw provider receipts into normalized contract fields.
- event timestamps are timezone-aware UTC.

Non-goals:
- generic incident orchestration replacement;
- broad async protocol retry patterns (#289);
- cluster-wide maintenance drains (#285);
- warm-pool placement logic (#310);
- idle-only garbage collection strategy (#332).

## 4) Route comparison at a glance
| Route | Core stack | Best fit | Key risk |
|---|---|---|---|
| **Route A (recommended)** | AKS workload adapter + UID-bound stop/cleanup/quota/billing receipts + deterministic closure gates | Teams needing strongest attempt-level runtime evidence and fail-closed routing | Higher adapter and policy engineering cost |
| Route B | ACA Dynamic Sessions lifecycle adapter + session status receipts + same deterministic closure gates | Managed-session-first teams that want less runtime plumbing | Session-level lifecycle still needs explicit evidence normalization for closure |
| Route C | Third-party sandbox broker adapter + provider receipt normalization + deterministic closure gates | Organizations already standardized on one external sandbox provider | Provider API gaps may remain `unknown/RFI`; governance ownership must stay explicit |
| Route D (anti-pattern) | Future.cancel, stream close, log text only | None (except throwaway dev experiments) | False closure; no deterministic stop/reclaim proof |

## 5) Layered reference architecture (production-decoupled)
```mermaid
flowchart LR
  U[Operator or policy engine] --> APIM[Azure APIM Cancel Endpoint]

  subgraph CP[Control Plane]
    APIM --> R[(Trusted Attempt Registry<br/>Cosmos DB/SQL)]
    APIM --> P[(Supersession Authorization<br/>Entra/PIM or approved ticket)]
    APIM --> O[(Delivery and Observation Channel<br/>Service Bus/Event Hub<br/>not DB outbox transaction)]
  end

  subgraph EP[Execution Plane]
    O --> AKS[AKS Runtime Adapter]
    O --> ACA[ACA Dynamic Sessions Adapter]
    O --> BRK[Third-party Sandbox Adapter]
  end

  subgraph OP[Observation Plane]
    AKS --> K8SOBS[Kubernetes UID-bound Stop/Cleanup Observer]
    ACA --> ACAOBS[Session Stop/Cleanup Observer]
    BRK --> BRKOBS[Broker Receipt Normalizer]
    K8SOBS --> QOBS[Quota/Billing Observation Adapter]
    ACAOBS --> QOBS
    BRKOBS --> QOBS
  end

  K8SOBS --> V[Evidence Verifier]
  ACAOBS --> V
  BRKOBS --> V
  QOBS --> V
  R --> V
  P --> V
  V --> D[Deterministic Closure Engine]
  D --> H[Human Review Queue]
  D --> S[(Attempt Status Ledger)]
```

## 6) Evidence-chain workflow and terminal states
```mermaid
flowchart TD
  A[Cancel intent received] --> C{Input shape valid?}
  C -->|No| T1([invalid_input_rejected_no_side_effect])
  C -->|Yes| B{Attempt pre-registered in trusted registry?}
  B -->|No| T0([trusted_attempt_not_registered_requires_human_review])
  B -->|Yes| D{Duplicate replay?}
  D -->|Same request + same payload| T2([duplicate_cancel_intent_replay_ignored])
  D -->|Conflict at same revision| T3([cancel_identity_conflict_requires_human_review])
  D -->|Higher revision| E{Manual blocker exists?}
  E -->|Yes and no authorized supersession| T4([manual_supersession_authorization_required])
  E -->|No or explicitly authorized| F[Advance cancel epoch and clear epoch evidence]
  D -->|First record| F
  F --> G{Runtime stop proof valid?}
  G -->|No/Unknown/Stale| T5([stop_not_confirmed_requires_human_review])
  G -->|Yes| H{Independent observer proof valid?}
  H -->|No/Unknown/Stale| T6([stop_not_confirmed_requires_human_review])
  H -->|Yes| I{Cleanup receipt valid?}
  I -->|No/Unknown| T7([cleanup_not_complete_requires_human_review])
  I -->|Yes| J{Quota receipt valid?}
  J -->|No/Unknown| T8([quota_not_returned_requires_human_review])
  J -->|Yes| K{Billing receipt valid?}
  K -->|No/Unknown| T9([billing_not_converged_requires_human_review])
  K -->|Yes| L{Completion race/manual blocker present?}
  L -->|Yes| T10([manual_review_required_before_closure])
  L -->|No| T11([cancellation_fully_closed])
```

## 7) Identity contract (critical)
Use these fields as the minimum trusted identity:
- `tenant_id`
- `run_id`
- `attempt_id`
- `resource_uid` (provider-level unique UID, not mutable display name)
- `cancel_request_id`
- `revision_seq` (adapter-normalized monotonic sequence for this attempt)

Why:
- same resource name can be reused by new attempts;
- old receipts must not close new attempts;
- cross-tenant/cross-attempt collisions must fail closed to manual review.

## 8) Why `accepted` is not `stopped`
`cancel accepted` proves only intent ingress. It does **not** prove:
- workload process termination;
- volume/session cleanup success;
- quota release completion;
- billing meter convergence.

Treat these as independent closure dimensions.

## 9) Stop proof taxonomy
Valid stop proof must be bound to attempt identity and timestamped:
- **Runtime-state proof:** explicit terminated/not-running state for the target UID.
- **Control-plane proof:** provider receipt referencing exact UID and revision.
- **Observer proof:** independent read path confirms no active process for that UID.

If any proof is missing or contradictory, route to human review.

## 10) Cleanup, quota, billing are independent gates
- **Cleanup gate:** workspace/session/ephemeral artifacts marked cleaned (or explicit failure).
- **Quota gate:** allocatable units returned (or delayed unknown).
- **Billing gate:** meter snapshot/reconciliation for the attempt converges.

Do not compress these into one generic `completed`.

## 11) Competitor and platform boundary notes
This guide compares selection patterns, not vendor marketing claims:
- AKS path: strongest control over attempt-level UID identity binding and receipt normalization when teams own adapter contracts.
- ACA Dynamic Sessions path: managed lifecycle helps session orchestration, but closure truth still depends on adapter-normalized stop/cleanup/quota/billing evidence.
- Third-party sandbox path: can be production-worthy if provider receipts are complete and conflict-safe; undocumented fields stay `unknown/RFI`.
- Ticketing/collaboration systems (ServiceNow/PagerDuty) can orchestrate approvals, but they are not runtime stop truth sources.

Unknown or undocumented capabilities must remain `unsupported` / `unknown/RFI`.

## 12) Quantitative Q&A #1: stale-stop false closure budget
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| MonthlyCancelIntents | 6,000 | intents/month | synthetic |
| AllowedFalseClosures | 30 | closures/month | synthetic |
- Formula:
  - `MaxFalseClosureRate = AllowedFalseClosures / MonthlyCancelIntents`
- Result:
  - `MaxFalseClosureRate = 30 / 6,000 = 0.005`.

## 13) Quantitative Q&A #2: stop observation latency SLO
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| P95StopObservationTarget | 120 | seconds | synthetic |
| CurrentP95 | 168 | seconds | synthetic |
- Formula:
  - `Gap = CurrentP95 - P95StopObservationTarget`
- Result:
  - `Gap = 48s`; keep closure state as pending-human if stop proof arrives beyond policy window.

## 14) Quantitative Q&A #3: cleanup queue staffing
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| CleanupUnknownRate | 0.12 | ratio | synthetic |
| MonthlyCancelIntents | 6,000 | intents/month | synthetic |
| AnalystCasesPerHour | 5 | cases/hour | synthetic |
| AnalystHoursPerMonth | 132 | hours/month | synthetic |
- Formula:
  - `UnknownCleanupCases = MonthlyCancelIntents * CleanupUnknownRate`
  - `RequiredAnalysts = ceil(UnknownCleanupCases / AnalystCasesPerHour / AnalystHoursPerMonth)`
- Result:
  - `UnknownCleanupCases = 720`; `RequiredAnalysts = 2`.

## 15) Quantitative Q&A #4: quota return lag exposure
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| ReservedGpuEquivalentPerAttempt | 0.35 | GPU-equivalent unit | synthetic |
| MonthlyCancelIntents | 6,000 | intents/month | synthetic |
| DelayedQuotaRate | 0.08 | ratio | synthetic |
| AvgQuotaReturnLagHours | 1.0 | hour | synthetic |
- Formula:
  - `DelayedAttempts = MonthlyCancelIntents * DelayedQuotaRate`
  - `ExposureGpuUnitHours = ReservedGpuEquivalentPerAttempt * DelayedAttempts * AvgQuotaReturnLagHours`
- Result:
  - `DelayedAttempts = 480`; `ExposureGpuUnitHours = 168 GPU-equivalent-unit-hours/month`.

## 16) Quantitative Q&A #5: billing reconciliation window
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| MonthlyCancelIntents | 6,000 | intents/month | synthetic |
| BillingUnknownRate | 0.06 | ratio | synthetic |
| AnalystMinutesPerBillingCase | 14 | min/case | synthetic |
- Formula:
  - `BillingUnknownCases = MonthlyCancelIntents * BillingUnknownRate`
  - `AnalystHours = BillingUnknownCases * AnalystMinutesPerBillingCase / 60`
- Result:
  - `BillingUnknownCases = 360`; `AnalystHours = 84`.

## 17) Three-year synthetic TCO (USD, synthetic, non-quote)
| Cost component (36 months) | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| Platform integration + adapter hardening | 420,000 | 310,000 | 260,000 | 120,000 |
| Human-review operations | 280,000 | 420,000 | 390,000 | 760,000 |
| Incident/rework from false closure | 190,000 | 330,000 | 360,000 | 1,180,000 |
| **3-year total (USD)** | **890,000** | **1,060,000** | **1,010,000** | **2,060,000** |

Interpretation:
- This table is **synthetic planning input**, not measured cloud billing or vendor pricing.
- Route recommendations require observed queue/incident metrics and adapter ownership assumptions in your environment.

## 18) 12-dimension selection matrix (capability + responsibility + evidence boundary)
| Dimension | Route A | Route B | Route C | Route D |
|---|---|---|---|---|
| Attempt identity strictness | Adapter-enforced `tenant/run/attempt/resource_uid` binding | Session-level identity plus adapter-normalized attempt key | Provider identity plus adapter-mapped attempt key | Usually mutable names only |
| Cancel intent idempotency | Contracted replay semantics and conflict gates | Same as Route A, but mapped from session APIs | Depends on provider event identity depth (`unknown/RFI` if undocumented) | Often absent |
| Stop proof quality | Independent stop receipts bound to UID and revision | Session-state receipts mapped to stop-proof taxonomy | Provider receipts when exposed; else `unknown/RFI` | Log text / connection break only |
| Cleanup proof separation | Explicit cleanup gate independent from stop | Same gate model, adapter-owned | Possible if provider exposes cleanup receipts | Collapsed into one coarse status |
| Quota return visibility | Adapter-managed quota-return receipt | `unknown/RFI` unless attempt-level quota-return fields are exposed and documented | Provider dependent (`unknown/RFI` when not documented) | Not modeled |
| Billing convergence observability | Independent billing gate and lag budget | Independent billing gate and lag budget | Usually partial (`unknown/RFI`) | Not modeled |
| Conflict detection (delivery/revision) | Deterministic per-phase delivery fingerprint and stale-revision reject | Same deterministic rules with session adapters | Provider identity quality dependent | Frequently swallowed as duplicate |
| Human review routing clarity | Fail-closed unknown/conflict queue is mandatory | Same fail-closed queue | Must be added by adapter; otherwise weak | Usually implicit or missing |
| Multi-tenant accountability | Tenant-scope evidence ledger with attempt lineage | Tenant-scope ledger via session adapter | Provider tenancy model + adapter bridge | Weak/implicit |
| Operational complexity ownership | Platform team owns adapters and contract tests | Platform team owns adapter mapping; less runtime plumbing | Shared with provider and integration team | Low effort, high incident risk |
| Unit economics observability | Directly measurable by closure-stage work queues | Measurable by closure-stage work queues | Partial, often provider-limited | Opaque |
| Audit defensibility | Strong when receipts and conflict logs are immutable | Strong if adapter preserves immutable evidence | Mixed (`unknown/RFI` where receipts are incomplete) | Weak |

`unknown/RFI` means no verified source in this artifact; keep explicit instead of forced scoring.

## 19) Route A implementation sketch (day-0/day-2)
Day-0:
1. Define normalized attempt identity contract and event schemas.
2. Build adapter mappings for AKS/ACA/E2B receipts into normalized fields.
3. Implement closure engine with fail-closed unknown handling.

Day-2:
1. Add conflict dashboards by `tenant/run/attempt`.
2. Track unknown ratios and manual queue load.
3. Tune evidence deadlines without changing fail-closed semantics.

## 20) Two concrete enterprise workflow scenarios
1. **Financial close freeze window:** A cancellation is requested for a trading-risk batch attempt during close freeze. Route A/B/C must still keep stop, cleanup, quota, and billing as separate receipts; if any gate is unknown, the closure remains human-routed and cannot auto-close.
2. **Retail campaign launch window:** A browser-automation attempt is cancelled during a regional launch. Late stop receipt after deadline or delivery identity conflicts must move the attempt to manual review; the old completion event cannot overrule the cancellation epoch.

**Good fit:**
- regulated SaaS, financial controls, high audit pressure;
- shared infrastructure where false closure is expensive;
- teams requiring deterministic replay and evidence lineage.

**Not for:**
- throwaway sandbox demos with no compliance obligations;
- teams that accept best-effort cancellation without identity-bound proof;
- environments lacking any trusted adapter layer.

## 21) Key anti-patterns to avoid
1. treating API `202` as closure success;
2. using mutable resource name instead of provider UID;
3. merging cleanup/quota/billing into one coarse status;
4. swallowing delivery identity conflicts as duplicates;
5. allowing bad-shape input to mutate state before rejection.

## 22) Minimal deterministic data contract
- enforce type checks (`str` ids, timezone-aware datetime, bounded enums);
- reject `bool` disguised as integer-like values where not intended (`revision_seq` must be strict `int`);
- reject unknown phase values and malformed proof payloads before side effects;
- persist delivery/revision conflicts as manual-review blockers that prevent later `finalize`.

## 23) Offline deterministic demo (core contract, no cloud side effects)
```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from decimal import Decimal, ROUND_CEILING
from typing import Callable, Dict, Optional, Tuple, Set


@dataclass(frozen=True)
class AttemptKey:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str


@dataclass(frozen=True)
class AttemptPolicy:
    key: AttemptKey
    stop_timeout_seconds: int
    max_receipt_age_seconds: int
    max_past_skew_seconds: int
    require_runtime_state_proof: bool
    require_observer_probe: bool


@dataclass(frozen=True)
class CancelIntent:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    requested_at_utc: datetime
    reason: str


@dataclass(frozen=True)
class StopReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    stopped: bool
    observed_at_utc: datetime
    proof: str


@dataclass(frozen=True)
class ObserverReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    runtime_absent: bool
    observed_at_utc: datetime
    proof_kind: str


@dataclass(frozen=True)
class CleanupReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    cleaned: bool
    observed_at_utc: datetime


@dataclass(frozen=True)
class QuotaReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    quota_returned: bool
    observed_at_utc: datetime


@dataclass(frozen=True)
class BillingReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    billing_converged: bool
    observed_at_utc: datetime


class CancelClosureEngine:
    STOP_PROOF_KINDS = frozenset({"runtime_state", "control_plane_receipt"})
    OBSERVER_PROOF_KINDS = frozenset({"observer_probe"})

    def __init__(self, clock: Optional[Callable[[], datetime]] = None) -> None:
        self._clock = clock or (lambda: datetime.now(timezone.utc))
        self.policies: Dict[AttemptKey, AttemptPolicy] = {}
        self.intents: Dict[AttemptKey, CancelIntent] = {}
        self.stop_receipts: Dict[AttemptKey, StopReceipt] = {}
        self.observer_receipts: Dict[AttemptKey, ObserverReceipt] = {}
        self.cleanup_receipts: Dict[AttemptKey, CleanupReceipt] = {}
        self.quota_receipts: Dict[AttemptKey, QuotaReceipt] = {}
        self.billing_receipts: Dict[AttemptKey, BillingReceipt] = {}
        self.delivery_records: Dict[Tuple[AttemptKey, str, str], Tuple[int, Tuple[object, ...]]] = {}
        self.completion_events: Dict[AttemptKey, datetime] = {}
        self.manual_review_reasons: Dict[AttemptKey, Set[str]] = {}
        self.state_log: list[Tuple[AttemptKey, str]] = []

    @staticmethod
    def _valid_nonempty_str(value: object) -> bool:
        return type(value) is str and bool(value.strip())

    @staticmethod
    def _valid_positive_int(value: object) -> bool:
        return type(value) is int and value > 0

    @staticmethod
    def _valid_aware_datetime(value: object) -> bool:
        return type(value) is datetime and value.tzinfo is not None

    def _trusted_now_utc(self) -> datetime:
        now = self._clock()
        if not self._valid_aware_datetime(now):
            raise RuntimeError("trusted_clock_must_return_aware_datetime")
        return now

    def _validate_attempt_key(self, key: object) -> Optional[str]:
        if type(key) is not AttemptKey:
            return "invalid_attempt_identity"
        for field in (key.tenant_id, key.run_id, key.attempt_id, key.resource_uid):
            if not (type(field) is str and field.strip()):
                return "invalid_attempt_identity"
        return None

    def _mark_manual(self, key: AttemptKey, reason: str) -> None:
        self.manual_review_reasons.setdefault(key, set()).add(reason)
        self.state_log.append((key, f"manual_review:{reason}"))

    def register_attempt_policy(self, policy: AttemptPolicy) -> str:
        if self._validate_attempt_key(policy.key):
            return "invalid_policy_attempt_identity"
        if not self._valid_positive_int(policy.stop_timeout_seconds):
            return "invalid_policy_stop_timeout"
        if not self._valid_positive_int(policy.max_receipt_age_seconds):
            return "invalid_policy_max_receipt_age"
        if type(policy.max_past_skew_seconds) is not int or policy.max_past_skew_seconds < 0:
            return "invalid_policy_max_past_skew"
        if type(policy.require_runtime_state_proof) is not bool or type(policy.require_observer_probe) is not bool:
            return "invalid_policy_boolean"
        self.policies[policy.key] = policy
        self.state_log.append((policy.key, "attempt_policy_registered"))
        return "attempt_policy_registered"

    def authorize_supersession(self, key: AttemptKey, approval_ticket: str) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(approval_ticket):
            return "invalid_input_rejected_no_side_effect"
        if key not in self.manual_review_reasons:
            return "no_manual_blocker_to_clear"
        self.manual_review_reasons.pop(key, None)
        self._clear_epoch_evidence(key)
        self.state_log.append((key, f"supersession_authorized:{approval_ticket}"))
        return "manual_supersession_authorized"

    def _clear_epoch_evidence(self, key: AttemptKey) -> None:
        self.stop_receipts.pop(key, None)
        self.observer_receipts.pop(key, None)
        self.cleanup_receipts.pop(key, None)
        self.quota_receipts.pop(key, None)
        self.billing_receipts.pop(key, None)
        to_remove = [d for d in self.delivery_records if d[0] == key]
        for d in to_remove:
            self.delivery_records.pop(d, None)

    def _check_intent_and_revision(
        self,
        key: AttemptKey,
        cancel_request_id: str,
        revision_seq: int,
        observed_at_utc: datetime,
        missing_state: str,
    ) -> Tuple[Optional[str], Optional[CancelIntent], Optional[AttemptPolicy]]:
        intent = self.intents.get(key)
        if intent is None:
            return missing_state, None, None
        policy = self.policies.get(key)
        if policy is None:
            self._mark_manual(key, "trusted_registration_missing")
            return "trusted_attempt_not_registered_requires_human_review", None, None
        if cancel_request_id != intent.cancel_request_id:
            self._mark_manual(key, "cancel_request_id_conflict")
            return "cancel_identity_conflict_requires_human_review", None, None
        if revision_seq != intent.revision_seq:
            self._mark_manual(key, "stale_or_mismatched_revision")
            return "stale_or_mismatched_revision_requires_human_review", None, None
        trusted_now = self._trusted_now_utc()
        if observed_at_utc > trusted_now:
            self._mark_manual(key, "receipt_time_not_arrived")
            return "receipt_time_not_arrived_requires_human_review", None, None
        if (
            observed_at_utc < intent.requested_at_utc - timedelta(seconds=policy.max_past_skew_seconds)
            or observed_at_utc > intent.requested_at_utc + timedelta(seconds=policy.max_receipt_age_seconds)
        ):
            self._mark_manual(key, "receipt_time_out_of_policy_window")
            return "receipt_time_out_of_policy_window_requires_human_review", None, None
        return None, intent, policy

    def _check_delivery_conflict(
        self,
        key: AttemptKey,
        phase: str,
        delivery_event_id: str,
        revision_seq: int,
        semantic_fingerprint: Tuple[object, ...],
    ) -> Optional[str]:
        delivery_key = (key, phase, delivery_event_id)
        known = self.delivery_records.get(delivery_key)
        if known is None:
            self.delivery_records[delivery_key] = (revision_seq, semantic_fingerprint)
            return None
        if known == (revision_seq, semantic_fingerprint):
            return f"duplicate_{phase}_delivery_replay_ignored"
        self._mark_manual(key, f"{phase}_delivery_identity_conflict")
        return "delivery_identity_conflict_requires_human_review"

    def submit_cancel_intent(self, intent: CancelIntent) -> str:
        if self._validate_attempt_key(intent.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(intent.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(intent.reason):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(intent.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(intent.requested_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if intent.key not in self.policies:
            self._mark_manual(intent.key, "trusted_registration_missing")
            return "trusted_attempt_not_registered_requires_human_review"

        known = self.intents.get(intent.key)
        if known is None:
            self.intents[intent.key] = intent
            self.state_log.append((intent.key, "cancel_requested"))
            return "cancel_requested_recorded"

        if (
            known.cancel_request_id == intent.cancel_request_id
            and known.revision_seq == intent.revision_seq
            and known.reason == intent.reason
            and known.requested_at_utc == intent.requested_at_utc
        ):
            return "duplicate_cancel_intent_replay_ignored"

        if intent.revision_seq > known.revision_seq:
            if self.manual_review_reasons.get(intent.key):
                return "manual_supersession_authorization_required"
            self.intents[intent.key] = intent
            self._clear_epoch_evidence(intent.key)
            self.state_log.append((intent.key, "cancel_epoch_advanced"))
            return "cancel_epoch_advanced_requires_new_receipts"

        if intent.revision_seq < known.revision_seq:
            self._mark_manual(intent.key, "stale_cancel_intent_replay")
            return "stale_or_mismatched_revision_requires_human_review"

        self._mark_manual(intent.key, "cancel_identity_conflict")
        return "cancel_identity_conflict_requires_human_review"

    def submit_stop_receipt(self, receipt: StopReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.stopped) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.proof) or receipt.proof not in self.STOP_PROOF_KINDS:
            return "invalid_input_rejected_no_side_effect"

        err, intent, policy = self._check_intent_and_revision(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            receipt.observed_at_utc,
            "stop_not_confirmed_requires_human_review",
        )
        if err:
            return err
        conflict = self._check_delivery_conflict(
            receipt.key,
            "stop",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.stopped, receipt.proof, receipt.observed_at_utc.isoformat()),
        )
        if conflict:
            return conflict
        if not receipt.stopped:
            self._mark_manual(receipt.key, "stop_receipt_negative")
            return "stop_not_confirmed_requires_human_review"
        if policy is not None and policy.require_runtime_state_proof and receipt.proof != "runtime_state":
            self._mark_manual(receipt.key, "runtime_state_proof_missing")
            return "stop_not_confirmed_requires_human_review"
        completion_at = self.completion_events.get(receipt.key)
        if completion_at is not None and completion_at >= receipt.observed_at_utc:
            self._mark_manual(receipt.key, "completion_stop_race")
            return "completion_stop_race_requires_human_review"
        if policy is not None and (receipt.observed_at_utc - intent.requested_at_utc).total_seconds() > policy.stop_timeout_seconds:
            self._mark_manual(receipt.key, "stop_receipt_beyond_policy_window")
            return "stop_not_confirmed_requires_human_review"

        self.stop_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "stop_receipt_recorded"))
        return "stop_receipt_recorded"

    def submit_observer_receipt(self, receipt: ObserverReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.runtime_absent) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.proof_kind) or receipt.proof_kind not in self.OBSERVER_PROOF_KINDS:
            return "invalid_input_rejected_no_side_effect"

        err, _, policy = self._check_intent_and_revision(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            receipt.observed_at_utc,
            "stop_not_confirmed_requires_human_review",
        )
        if err:
            return err
        conflict = self._check_delivery_conflict(
            receipt.key,
            "observer",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.runtime_absent, receipt.proof_kind, receipt.observed_at_utc.isoformat()),
        )
        if conflict:
            return conflict
        if not receipt.runtime_absent:
            self._mark_manual(receipt.key, "observer_runtime_present")
            return "stop_not_confirmed_requires_human_review"
        if policy is not None and policy.require_observer_probe and receipt.proof_kind != "observer_probe":
            self._mark_manual(receipt.key, "observer_probe_missing")
            return "stop_not_confirmed_requires_human_review"

        self.observer_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "observer_receipt_recorded"))
        return "observer_receipt_recorded"

    def submit_cleanup_receipt(self, receipt: CleanupReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.cleaned) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        err, _, _ = self._check_intent_and_revision(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            receipt.observed_at_utc,
            "cleanup_not_complete_requires_human_review",
        )
        if err:
            return err
        conflict = self._check_delivery_conflict(
            receipt.key,
            "cleanup",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.cleaned, receipt.observed_at_utc.isoformat()),
        )
        if conflict:
            return conflict
        if not receipt.cleaned:
            self._mark_manual(receipt.key, "cleanup_receipt_negative")
            return "cleanup_not_complete_requires_human_review"
        self.cleanup_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "cleanup_receipt_recorded"))
        return "cleanup_receipt_recorded"

    def submit_quota_receipt(self, receipt: QuotaReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.quota_returned) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        err, _, _ = self._check_intent_and_revision(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            receipt.observed_at_utc,
            "quota_not_returned_requires_human_review",
        )
        if err:
            return err
        conflict = self._check_delivery_conflict(
            receipt.key,
            "quota",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.quota_returned, receipt.observed_at_utc.isoformat()),
        )
        if conflict:
            return conflict
        if not receipt.quota_returned:
            self._mark_manual(receipt.key, "quota_receipt_negative")
            return "quota_not_returned_requires_human_review"
        self.quota_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "quota_receipt_recorded"))
        return "quota_receipt_recorded"

    def submit_billing_receipt(self, receipt: BillingReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.billing_converged) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        err, _, _ = self._check_intent_and_revision(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            receipt.observed_at_utc,
            "billing_not_converged_requires_human_review",
        )
        if err:
            return err
        conflict = self._check_delivery_conflict(
            receipt.key,
            "billing",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.billing_converged, receipt.observed_at_utc.isoformat()),
        )
        if conflict:
            return conflict
        if not receipt.billing_converged:
            self._mark_manual(receipt.key, "billing_receipt_negative")
            return "billing_not_converged_requires_human_review"
        self.billing_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "billing_receipt_recorded"))
        return "billing_receipt_recorded"

    def record_runtime_completion(self, key: AttemptKey, completed_at_utc: datetime) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(completed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        known_completion = self.completion_events.get(key)
        if known_completion is None or completed_at_utc > known_completion:
            self.completion_events[key] = completed_at_utc
        elif completed_at_utc < known_completion:
            self.state_log.append((key, "completion_stale_ignored"))
        stop = self.stop_receipts.get(key)
        effective_completion = self.completion_events.get(key)
        if stop is not None and stop.stopped and effective_completion is not None and effective_completion >= stop.observed_at_utc:
            self._mark_manual(key, "late_completion_after_stop")
            return "late_completion_after_stop_requires_human_review"
        return "completion_recorded_without_stop_conflict"

    def finalize(self, key: AttemptKey) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        if self.manual_review_reasons.get(key):
            return "manual_review_required_before_closure"
        policy = self.policies.get(key)
        if policy is None:
            return "trusted_attempt_not_registered_requires_human_review"
        intent = self.intents.get(key)
        if intent is None:
            return "stop_not_confirmed_requires_human_review"

        stop = self.stop_receipts.get(key)
        observer = self.observer_receipts.get(key)
        cleanup = self.cleanup_receipts.get(key)
        quota = self.quota_receipts.get(key)
        billing = self.billing_receipts.get(key)

        if (
            stop is None
            or not stop.stopped
            or stop.revision_seq != intent.revision_seq
            or stop.cancel_request_id != intent.cancel_request_id
            or stop.proof not in self.STOP_PROOF_KINDS
            or (policy.require_runtime_state_proof and stop.proof != "runtime_state")
            or (stop.observed_at_utc - intent.requested_at_utc).total_seconds() > policy.stop_timeout_seconds
        ):
            return "stop_not_confirmed_requires_human_review"
        if (
            observer is None
            or not observer.runtime_absent
            or observer.revision_seq != intent.revision_seq
            or observer.cancel_request_id != intent.cancel_request_id
            or observer.proof_kind not in self.OBSERVER_PROOF_KINDS
            or (policy.require_observer_probe and observer.proof_kind != "observer_probe")
        ):
            return "stop_not_confirmed_requires_human_review"
        completion_at = self.completion_events.get(key)
        if completion_at is not None and completion_at >= stop.observed_at_utc:
            self._mark_manual(key, "completion_stop_race")
            return "manual_review_required_before_closure"
        if (
            cleanup is None
            or not cleanup.cleaned
            or cleanup.revision_seq != intent.revision_seq
            or cleanup.cancel_request_id != intent.cancel_request_id
        ):
            return "cleanup_not_complete_requires_human_review"
        if (
            quota is None
            or not quota.quota_returned
            or quota.revision_seq != intent.revision_seq
            or quota.cancel_request_id != intent.cancel_request_id
        ):
            return "quota_not_returned_requires_human_review"
        if (
            billing is None
            or not billing.billing_converged
            or billing.revision_seq != intent.revision_seq
            or billing.cancel_request_id != intent.cancel_request_id
        ):
            return "billing_not_converged_requires_human_review"
        return "cancellation_fully_closed"


if __name__ == "__main__":
    utc = timezone.utc
    now = datetime(2026, 12, 23, 1, 0, tzinfo=utc)
    clock_now = {"value": now + timedelta(seconds=300)}

    engine = CancelClosureEngine(clock=lambda: clock_now["value"])
    key_a1 = AttemptKey("tenant-a", "run-100", "attempt-1", "uid-aaa")
    key_a2 = AttemptKey("tenant-a", "run-100", "attempt-2", "uid-bbb")
    key_epoch = AttemptKey("tenant-a", "run-100", "attempt-epoch", "uid-epoch")
    key_order1 = AttemptKey("tenant-a", "run-100", "attempt-order-1", "uid-order-1")
    key_order2 = AttemptKey("tenant-a", "run-100", "attempt-order-2", "uid-order-2")
    key_retain = AttemptKey("tenant-a", "run-100", "attempt-retain", "uid-retain")
    key_epoch_fact = AttemptKey("tenant-a", "run-100", "attempt-epoch-fact", "uid-epoch-fact")
    key_future = AttemptKey("tenant-a", "run-100", "attempt-future", "uid-future")
    key_unreg = AttemptKey("tenant-z", "run-z", "attempt-z", "uid-z")

    def register_default_policy(key: AttemptKey) -> None:
        policy = AttemptPolicy(
            key=key,
            stop_timeout_seconds=120,
            max_receipt_age_seconds=3600,
            max_past_skew_seconds=0,
            require_runtime_state_proof=True,
            require_observer_probe=True,
        )
        assert engine.register_attempt_policy(policy) == "attempt_policy_registered"

    register_default_policy(key_a1)
    register_default_policy(key_a2)
    register_default_policy(key_epoch)
    register_default_policy(key_order1)
    register_default_policy(key_order2)
    register_default_policy(key_retain)
    register_default_policy(key_epoch_fact)
    register_default_policy(key_future)

    # trusted registration boundary
    unreg_intent = CancelIntent(key_unreg, "cancel-z", 1, now, "cancel unregistered")
    assert engine.submit_cancel_intent(unreg_intent) == "trusted_attempt_not_registered_requires_human_review"

    # complete input validation (including reason type)
    bad_before = len(engine.state_log)
    bad_intent = CancelIntent(None, "cancel-1", 1, datetime(2026, 12, 23, 1, 0), "bad tz")  # type: ignore[arg-type]
    assert engine.submit_cancel_intent(bad_intent) == "invalid_input_rejected_no_side_effect"
    bad_reason_intent = CancelIntent(key_a1, "cancel-1", 1, now, [])  # type: ignore[arg-type]
    assert engine.submit_cancel_intent(bad_reason_intent) == "invalid_input_rejected_no_side_effect"
    assert len(engine.state_log) == bad_before

    # proof composition gate: control-plane-only stop proof cannot close
    intent_a1 = CancelIntent(key_a1, "cancel-1", 1, now, "user cancelled task")
    assert engine.submit_cancel_intent(intent_a1) == "cancel_requested_recorded"
    stop_cp_only = StopReceipt(key_a1, "cancel-1", 1, "delivery-stop-cp", True, now + timedelta(seconds=20), "control_plane_receipt")
    assert engine.submit_stop_receipt(stop_cp_only) == "stop_not_confirmed_requires_human_review"
    assert engine.finalize(key_a1) == "manual_review_required_before_closure"

    # old snapshots before cancel time are rejected
    old_stop = StopReceipt(key_a1, "cancel-1", 1, "delivery-stop-old", True, now - timedelta(minutes=4), "runtime_state")
    assert engine.submit_stop_receipt(old_stop) == "receipt_time_out_of_policy_window_requires_human_review"

    # clear blockers with explicit authorized supersession, then continue with next epoch
    assert engine.submit_cancel_intent(CancelIntent(key_a1, "cancel-1", 2, now + timedelta(seconds=2), "epoch bump")) == "manual_supersession_authorization_required"
    assert engine.authorize_supersession(key_a1, "ticket-123") == "manual_supersession_authorized"
    assert engine.submit_cancel_intent(CancelIntent(key_a1, "cancel-1", 2, now + timedelta(seconds=2), "epoch bump")) == "cancel_epoch_advanced_requires_new_receipts"

    # completion race must be detected in both arrival orders
    intent_order1 = CancelIntent(key_order1, "cancel-order-1", 1, now + timedelta(seconds=5), "order-1")
    assert engine.submit_cancel_intent(intent_order1) == "cancel_requested_recorded"
    assert engine.record_runtime_completion(key_order1, now + timedelta(seconds=80)) == "completion_recorded_without_stop_conflict"
    stop_order1 = StopReceipt(key_order1, "cancel-order-1", 1, "delivery-stop-order1", True, now + timedelta(seconds=30), "runtime_state")
    assert engine.submit_stop_receipt(stop_order1) == "completion_stop_race_requires_human_review"
    assert engine.finalize(key_order1) == "manual_review_required_before_closure"

    intent_order2 = CancelIntent(key_order2, "cancel-order-2", 1, now + timedelta(seconds=5), "order-2")
    assert engine.submit_cancel_intent(intent_order2) == "cancel_requested_recorded"
    stop_order2 = StopReceipt(key_order2, "cancel-order-2", 1, "delivery-stop-order2", True, now + timedelta(seconds=30), "runtime_state")
    assert engine.submit_stop_receipt(stop_order2) == "stop_receipt_recorded"
    assert engine.submit_observer_receipt(ObserverReceipt(key_order2, "cancel-order-2", 1, "delivery-obs-order2", True, now + timedelta(seconds=31), "observer_probe")) == "observer_receipt_recorded"
    assert engine.record_runtime_completion(key_order2, now + timedelta(seconds=80)) == "late_completion_after_stop_requires_human_review"
    assert engine.finalize(key_order2) == "manual_review_required_before_closure"

    # completion fact must not regress due to older completion replay
    intent_retain = CancelIntent(key_retain, "cancel-retain", 1, now + timedelta(seconds=5), "retain completion fact")
    assert engine.submit_cancel_intent(intent_retain) == "cancel_requested_recorded"
    assert engine.record_runtime_completion(key_retain, now + timedelta(seconds=80)) == "completion_recorded_without_stop_conflict"
    assert engine.record_runtime_completion(key_retain, now + timedelta(seconds=10)) == "completion_recorded_without_stop_conflict"
    stop_retain = StopReceipt(key_retain, "cancel-retain", 1, "delivery-stop-retain", True, now + timedelta(seconds=30), "runtime_state")
    assert engine.submit_stop_receipt(stop_retain) == "completion_stop_race_requires_human_review"
    assert engine.finalize(key_retain) == "manual_review_required_before_closure"

    # completion fact is attempt-scoped and must survive ordinary epoch advance
    intent_epoch_fact_1 = CancelIntent(key_epoch_fact, "cancel-epoch-fact", 1, now + timedelta(seconds=5), "epoch fact baseline")
    assert engine.submit_cancel_intent(intent_epoch_fact_1) == "cancel_requested_recorded"
    assert engine.record_runtime_completion(key_epoch_fact, now + timedelta(seconds=120)) == "completion_recorded_without_stop_conflict"
    assert engine.submit_cancel_intent(CancelIntent(key_epoch_fact, "cancel-epoch-fact", 2, now + timedelta(seconds=81), "epoch fact advance")) == "cancel_epoch_advanced_requires_new_receipts"
    stop_epoch_fact_2 = StopReceipt(key_epoch_fact, "cancel-epoch-fact", 2, "delivery-stop-epoch-fact-2", True, now + timedelta(seconds=90), "runtime_state")
    assert engine.submit_stop_receipt(stop_epoch_fact_2) == "completion_stop_race_requires_human_review"
    assert engine.finalize(key_epoch_fact) == "manual_review_required_before_closure"

    # trusted inbound time gate: future observed_at cannot close before trusted clock reaches it
    intent_future = CancelIntent(key_future, "cancel-future", 1, now + timedelta(seconds=5), "future receipt test")
    assert engine.submit_cancel_intent(intent_future) == "cancel_requested_recorded"
    clock_now["value"] = now + timedelta(seconds=10)
    stop_future = StopReceipt(key_future, "cancel-future", 1, "delivery-stop-future", True, now + timedelta(seconds=60), "runtime_state")
    assert engine.submit_stop_receipt(stop_future) == "receipt_time_not_arrived_requires_human_review"
    clock_now["value"] = now + timedelta(seconds=300)

    # normal successful closure with runtime + observer proof + independent gates
    intent_a2 = CancelIntent(key_a2, "cancel-2a", 1, now + timedelta(seconds=5), "new attempt")
    assert engine.submit_cancel_intent(intent_a2) == "cancel_requested_recorded"
    stop_a2 = StopReceipt(key_a2, "cancel-2a", 1, "delivery-stop-2", True, now + timedelta(seconds=25), "runtime_state")
    assert engine.submit_stop_receipt(stop_a2) == "stop_receipt_recorded"
    assert engine.submit_observer_receipt(ObserverReceipt(key_a2, "cancel-2a", 1, "delivery-obs-2", True, now + timedelta(seconds=26), "observer_probe")) == "observer_receipt_recorded"
    assert engine.submit_cleanup_receipt(CleanupReceipt(key_a2, "cancel-2a", 1, "delivery-cleanup-2", True, now + timedelta(seconds=40))) == "cleanup_receipt_recorded"
    assert engine.submit_quota_receipt(QuotaReceipt(key_a2, "cancel-2a", 1, "delivery-quota-2", True, now + timedelta(seconds=45))) == "quota_receipt_recorded"
    assert engine.submit_billing_receipt(BillingReceipt(key_a2, "cancel-2a", 1, "delivery-billing-2", True, now + timedelta(seconds=55))) == "billing_receipt_recorded"
    assert engine.finalize(key_a2) == "cancellation_fully_closed"

    # epoch bump cannot clear manual blockers without authorization
    intent_epoch = CancelIntent(key_epoch, "cancel-epoch", 1, now + timedelta(seconds=3), "epoch baseline")
    assert engine.submit_cancel_intent(intent_epoch) == "cancel_requested_recorded"
    assert engine.submit_stop_receipt(StopReceipt(key_epoch, "cancel-epoch", 1, "delivery-stop-epoch", True, now + timedelta(seconds=20), "runtime_state")) == "stop_receipt_recorded"
    assert engine.submit_observer_receipt(ObserverReceipt(key_epoch, "cancel-epoch", 1, "delivery-obs-epoch", True, now + timedelta(seconds=21), "observer_probe")) == "observer_receipt_recorded"
    assert engine.record_runtime_completion(key_epoch, now + timedelta(seconds=80)) == "late_completion_after_stop_requires_human_review"
    assert engine.submit_cancel_intent(CancelIntent(key_epoch, "cancel-epoch", 2, now + timedelta(seconds=81), "epoch advance")) == "manual_supersession_authorization_required"
    assert engine.authorize_supersession(key_epoch, "ticket-epoch-1") == "manual_supersession_authorized"
    assert engine.submit_cancel_intent(CancelIntent(key_epoch, "cancel-epoch", 2, now + timedelta(seconds=81), "epoch advance")) == "cancel_epoch_advanced_requires_new_receipts"
    assert engine.submit_stop_receipt(StopReceipt(key_epoch, "cancel-epoch", 2, "delivery-stop-epoch-2", True, now + timedelta(seconds=90), "runtime_state")) == "stop_receipt_recorded"
    assert engine.submit_observer_receipt(ObserverReceipt(key_epoch, "cancel-epoch", 2, "delivery-obs-epoch-2", True, now + timedelta(seconds=91), "observer_probe")) == "observer_receipt_recorded"
    assert engine.submit_cleanup_receipt(CleanupReceipt(key_epoch, "cancel-epoch", 2, "delivery-cleanup-epoch-2", True, now + timedelta(seconds=100))) == "cleanup_receipt_recorded"
    assert engine.submit_quota_receipt(QuotaReceipt(key_epoch, "cancel-epoch", 2, "delivery-quota-epoch-2", True, now + timedelta(seconds=105))) == "quota_receipt_recorded"
    assert engine.submit_billing_receipt(BillingReceipt(key_epoch, "cancel-epoch", 2, "delivery-billing-epoch-2", True, now + timedelta(seconds=110))) == "billing_receipt_recorded"
    assert engine.finalize(key_epoch) == "cancellation_fully_closed"

    # synthetic planning assertions
    monthly_cancel_intents = Decimal("6000")
    allowed_false_closures = Decimal("30")
    max_false_closure_rate = allowed_false_closures / monthly_cancel_intents
    unknown_cleanup_cases = monthly_cancel_intents * Decimal("0.12")
    required_analysts = (unknown_cleanup_cases / Decimal("5") / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)
    delayed_attempts = monthly_cancel_intents * Decimal("0.08")
    delayed_gpu_unit_hour_exposure = Decimal("0.35") * delayed_attempts * Decimal("1.0")
    billing_unknown_cases = monthly_cancel_intents * Decimal("0.06")
    billing_analyst_hours = billing_unknown_cases * Decimal("14") / Decimal("60")

    assert max_false_closure_rate == Decimal("0.005")
    assert required_analysts == Decimal("2")
    assert delayed_attempts == Decimal("480.00")
    assert delayed_gpu_unit_hour_exposure == Decimal("168.000")
    assert billing_unknown_cases == Decimal("360.00")
    assert billing_analyst_hours == Decimal("84.00")
```

## 24) SDK contract wrapper example (lazy binder + pre-bind validation)
```python
from dataclasses import dataclass
import re
from typing import Callable, Optional, Protocol


@dataclass(frozen=True)
class DeleteAttemptInput:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str
    phase: str
    namespace: str
    pod_name: str
    cancellation_reason: str


@dataclass(frozen=True)
class V1Preconditions:
    uid: str


@dataclass(frozen=True)
class V1DeleteOptions:
    preconditions: V1Preconditions


class CoreV1ApiProtocol(Protocol):
    def delete_namespaced_pod(
        self,
        name: str,
        namespace: str,
        body: V1DeleteOptions,
        async_req: bool = False,
        grace_period_seconds: int = 0,
    ) -> object:
        ...


class FakeCoreV1Api:
    def __init__(self, sink: list[dict]) -> None:
        self.sink = sink

    def delete_namespaced_pod(
        self,
        name: str,
        namespace: str,
        body: V1DeleteOptions,
        async_req: bool = False,
        grace_period_seconds: int = 0,
    ) -> object:
        self.sink.append(
            {
                "name": name,
                "namespace": namespace,
                "uid": body.preconditions.uid,
                "async_req": async_req,
                "grace_period_seconds": grace_period_seconds,
            }
        )
        return {"kind": "V1Pod"}


class KubernetesDeleteWithUidTask:
    ALLOWED_PHASES = frozenset({"cancel_requested", "stop_verification", "cleanup_verification", "quota_verification", "billing_verification"})

    def __init__(self, client_factory: Optional[Callable[[], CoreV1ApiProtocol]] = None) -> None:
        self._client_factory = client_factory or self._default_client_factory
        self._client: Optional[CoreV1ApiProtocol] = None

    @staticmethod
    def _default_client_factory() -> CoreV1ApiProtocol:
        raise RuntimeError("kubernetes_sdk_binder_not_configured")

    @staticmethod
    def _valid_id(v: object) -> bool:
        return type(v) is str and 1 <= len(v) <= 128 and bool(v.strip())

    @staticmethod
    def _valid_k8s_dns_label(v: object) -> bool:
        if type(v) is not str:
            return False
        return len(v) <= 63 and re.fullmatch(r"[a-z0-9]([-a-z0-9]*[a-z0-9])?", v) is not None

    @staticmethod
    def _valid_k8s_dns_subdomain(v: object) -> bool:
        if type(v) is not str:
            return False
        if len(v) > 253:
            return False
        label = r"[a-z0-9]([-a-z0-9]*[a-z0-9])?"
        return re.fullmatch(rf"{label}(\.{label})*", v) is not None

    def _validate(self, i: DeleteAttemptInput) -> Optional[str]:
        for field in (i.tenant_id, i.run_id, i.attempt_id, i.resource_uid):
            if not self._valid_id(field):
                return "invalid_identity_field"
        if type(i.phase) is not str or i.phase not in self.ALLOWED_PHASES:
            return "invalid_phase"
        if not self._valid_k8s_dns_label(i.namespace):
            return "invalid_k8s_namespace"
        if not self._valid_k8s_dns_subdomain(i.pod_name):
            return "invalid_k8s_pod_name"
        if type(i.cancellation_reason) is not str or len(i.cancellation_reason.strip()) == 0:
            return "invalid_cancellation_reason"
        return None

    def _client_bound(self) -> CoreV1ApiProtocol:
        if self._client is None:
            self._client = self._client_factory()
        return self._client

    def execute(self, i: DeleteAttemptInput) -> str:
        err = self._validate(i)
        if err:
            return err
        try:
            response = self._client_bound().delete_namespaced_pod(
                name=i.pod_name,
                namespace=i.namespace,
                body=V1DeleteOptions(preconditions=V1Preconditions(uid=i.resource_uid)),
                async_req=False,
                grace_period_seconds=0,
            )
        except RuntimeError as ex:
            if str(ex) == "kubernetes_sdk_binder_not_configured":
                return "sdk_binder_not_configured"
            raise
        if response is None:
            return "delete_request_failed"
        return "delete_request_submitted_requires_stop_receipts"


if __name__ == "__main__":
    binder_calls = {"count": 0}
    sent_requests: list[dict] = []

    def client_factory_spy() -> CoreV1ApiProtocol:
        binder_calls["count"] += 1
        return FakeCoreV1Api(sent_requests)

    task = KubernetesDeleteWithUidTask(client_factory=client_factory_spy)

    bad_phase = DeleteAttemptInput("t", "run", "attempt", "uid", "INVALID", "ns", "pod-1", "cancel")
    assert task.execute(bad_phase) == "invalid_phase"
    assert binder_calls["count"] == 0
    assert len(sent_requests) == 0

    bad_ns_64 = DeleteAttemptInput("t", "run", "attempt", "uid", "cancel_requested", "n" * 64, "pod-1", "cancel")
    assert task.execute(bad_ns_64) == "invalid_k8s_namespace"
    assert binder_calls["count"] == 0
    assert len(sent_requests) == 0

    bad_pod_254 = DeleteAttemptInput("t", "run", "attempt", "uid", "cancel_requested", "ns", "a" * 254, "cancel")
    assert task.execute(bad_pod_254) == "invalid_k8s_pod_name"
    assert binder_calls["count"] == 0
    assert len(sent_requests) == 0

    ok_128 = DeleteAttemptInput("t", "r", "a", "u" * 128, "cancel_requested", "ns", "job.worker-1", "cancel by policy")
    assert task.execute(ok_128) == "delete_request_submitted_requires_stop_receipts"
    assert binder_calls["count"] == 1
    assert sent_requests[-1]["uid"] == "u" * 128
    assert sent_requests[-1]["name"] == "job.worker-1"

    bad_129 = DeleteAttemptInput("t", "r", "a", "u" * 129, "cancel_requested", "ns", "pod-2", "cancel by policy")
    assert task.execute(bad_129) == "invalid_identity_field"
    assert binder_calls["count"] == 1
    assert len(sent_requests) == 1

    class SdkLikeV1Pod:
        pass

    class SdkLikeCoreV1Api:
        def delete_namespaced_pod(
            self,
            name: str,
            namespace: str,
            body: V1DeleteOptions,
            async_req: bool = False,
            grace_period_seconds: int = 0,
        ) -> object:
            return SdkLikeV1Pod()

    sdk_like_task = KubernetesDeleteWithUidTask(client_factory=lambda: SdkLikeCoreV1Api())
    assert sdk_like_task.execute(ok_128) == "delete_request_submitted_requires_stop_receipts"

    default_task = KubernetesDeleteWithUidTask()
    assert default_task.execute(DeleteAttemptInput("t", "r", "a", "uid-x", "cancel_requested", "ns", "pod-2", "cancel")) == "sdk_binder_not_configured"
```

## 25) Source and authority notes (readable at authoring time)
- Kubernetes Pod lifecycle: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
- Kubernetes Pod termination and deletion semantics: https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/
- Kubernetes object names and IDs (identity boundary): https://kubernetes.io/docs/concepts/overview/working-with-objects/names/
- Kubernetes API `DeleteOptions` (UID preconditions contract): https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.30/#deleteoptions-v1-meta
- Azure Container Apps Dynamic Sessions: https://learn.microsoft.com/en-us/azure/container-apps/sessions

## 26) Explicit capability boundaries
- This FAQ provides architecture and contract patterns, not production stop/delete proof.
- Mock receipts demonstrate deterministic handling, not cloud runtime behavior.
- If provider fields are undocumented, label as `unknown/RFI` instead of assigning synthetic certainty.

## 27) Five-step rollout checklist
1. freeze identity schema and adapter mapping contract;
2. enforce fail-closed validator before state mutation;
3. separate closure gates (stop/cleanup/quota/billing);
4. add conflict dashboards and queue SLOs;
5. audit replay/idempotency and retain immutable evidence ledger.

## 28) Final recommendation
Adopt **Route A** when compliance or auditability matters **and** you can operate trusted registration, adapter-owned evidence normalization, and human-review queues. Route B/C are valid when those same closure invariants are preserved; keep unsupported fields as `unknown/RFI`. Route D should remain out of production-critical workloads.
