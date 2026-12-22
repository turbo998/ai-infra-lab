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
  U[Operator or policy engine] --> C1[Cancel Intent API]
  C1 --> R[(Trusted Attempt Registry)]
  C1 --> O[(Outbox: cancel-intent)]
  O --> A1[Runtime Adapter: AKS/ACA/E2B]
  A1 --> E1[Stop Observation Receipt]
  A1 --> E2[Cleanup Observation Receipt]
  A1 --> E3[Quota Observation Receipt]
  A1 --> E4[Billing Observation Receipt]
  E1 --> V[Evidence Verifier]
  E2 --> V
  E3 --> V
  E4 --> V
  V --> D[Deterministic Closure Engine]
  D --> H[Human Review Queue]
  D --> S[(Attempt Status Ledger)]
```

## 6) Evidence-chain workflow and terminal states
```mermaid
flowchart TD
  A[Cancel intent received] --> B{Input shape valid?}
  B -->|No| T0([invalid_input_rejected_no_side_effect])
  B -->|Yes| C{Duplicate intent replay?}
  C -->|Same request + same payload| T1([duplicate_cancel_intent_replay_ignored])
  C -->|Same key + different request/payload| T2([cancel_identity_conflict_requires_human_review])
  C -->|No| D[Persist cancel intent only]
  D --> E{Stop receipt verified?}
  E -->|No/Unknown/Partial| T3([stop_not_confirmed_requires_human_review])
  E -->|Yes| F{Cleanup receipt verified?}
  F -->|Failed/Unknown| T4([cleanup_not_complete_requires_human_review])
  F -->|Yes| G{Quota return verified?}
  G -->|No/Delayed unknown| T5([quota_not_returned_requires_human_review])
  G -->|Yes| H{Billing observation converged?}
  H -->|No/Unknown| T6([billing_not_converged_requires_human_review])
  H -->|Yes| T7([cancellation_fully_closed])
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
- Route A has higher engineering entry cost but lower long-tail rework.
- Route D appears cheap initially but most expensive once false-closure incidents accumulate.

## 18) 12-dimension selection matrix (capability + responsibility + evidence boundary)
| Dimension | Route A | Route B | Route C | Route D |
|---|---|---|---|---|
| Attempt identity strictness | Adapter-enforced `tenant/run/attempt/resource_uid` binding | Session-level identity plus adapter-normalized attempt key | Provider identity plus adapter-mapped attempt key | Usually mutable names only |
| Cancel intent idempotency | Contracted replay semantics and conflict gates | Same as Route A, but mapped from session APIs | Depends on provider event identity depth (`unknown/RFI` if undocumented) | Often absent |
| Stop proof quality | Independent stop receipts bound to UID and revision | Session-state receipts mapped to stop-proof taxonomy | Provider receipts when exposed; else `unknown/RFI` | Log text / connection break only |
| Cleanup proof separation | Explicit cleanup gate independent from stop | Same gate model, adapter-owned | Possible if provider exposes cleanup receipts | Collapsed into one coarse status |
| Quota return visibility | Adapter-managed quota-return receipt | Adapter-managed quota-return receipt from session capacity APIs | Provider dependent (`unknown/RFI` when not documented) | Not modeled |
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
- reject NaN/Infinity for confidence fields;
- reject unknown phase values and malformed proof payloads before side effects;
- persist delivery/revision conflicts as manual-review blockers that prevent later `finalize`.

## 23) Offline deterministic demo (core contract, no cloud side effects)
```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from decimal import Decimal, ROUND_CEILING
from typing import Dict, Optional, Tuple, Set


@dataclass(frozen=True)
class AttemptKey:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str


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
    STOP_PROOF_KINDS = frozenset({"runtime_state", "control_plane_receipt", "observer_probe"})
    STOP_POLICY_SECONDS = 120
    MAX_RECEIPT_AGE_HOURS = 24

    def __init__(self) -> None:
        self.intents: Dict[AttemptKey, CancelIntent] = {}
        self.stop_receipts: Dict[AttemptKey, StopReceipt] = {}
        self.cleanup_receipts: Dict[AttemptKey, CleanupReceipt] = {}
        self.quota_receipts: Dict[AttemptKey, QuotaReceipt] = {}
        self.billing_receipts: Dict[AttemptKey, BillingReceipt] = {}
        self.delivery_records: Dict[Tuple[AttemptKey, str, str], Tuple[int, Tuple[object, ...]]] = {}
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

    def _reset_epoch_evidence(self, key: AttemptKey) -> None:
        self.stop_receipts.pop(key, None)
        self.cleanup_receipts.pop(key, None)
        self.quota_receipts.pop(key, None)
        self.billing_receipts.pop(key, None)
        self.manual_review_reasons.pop(key, None)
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
    ) -> Tuple[Optional[str], Optional[CancelIntent]]:
        intent = self.intents.get(key)
        if intent is None:
            return missing_state, None
        if cancel_request_id != intent.cancel_request_id:
            self._mark_manual(key, "cancel_request_id_conflict")
            return "cancel_identity_conflict_requires_human_review", None
        if revision_seq != intent.revision_seq:
            self._mark_manual(key, "stale_or_mismatched_revision")
            return "stale_or_mismatched_revision_requires_human_review", None
        if (
            observed_at_utc < intent.requested_at_utc - timedelta(minutes=5)
            or observed_at_utc > intent.requested_at_utc + timedelta(hours=self.MAX_RECEIPT_AGE_HOURS)
        ):
            self._mark_manual(key, "receipt_time_out_of_policy_window")
            return "receipt_time_out_of_policy_window_requires_human_review", None
        return None, intent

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
        if not self._valid_positive_int(intent.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(intent.requested_at_utc):
            return "invalid_input_rejected_no_side_effect"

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
            self.intents[intent.key] = intent
            self._reset_epoch_evidence(intent.key)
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

        err, intent = self._check_intent_and_revision(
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
        if (receipt.observed_at_utc - intent.requested_at_utc).total_seconds() > self.STOP_POLICY_SECONDS:
            self._mark_manual(receipt.key, "stop_receipt_beyond_policy_window")
            return "stop_not_confirmed_requires_human_review"

        self.stop_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "stop_receipt_recorded"))
        return "stop_receipt_recorded"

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
        err, _ = self._check_intent_and_revision(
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
        err, _ = self._check_intent_and_revision(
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
        err, _ = self._check_intent_and_revision(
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
        stop = self.stop_receipts.get(key)
        if stop is not None and stop.stopped and completed_at_utc >= stop.observed_at_utc:
            self._mark_manual(key, "late_completion_after_stop")
            return "late_completion_after_stop_requires_human_review"
        return "completion_recorded_without_stop_conflict"

    def finalize(self, key: AttemptKey) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        if self.manual_review_reasons.get(key):
            return "manual_review_required_before_closure"
        intent = self.intents.get(key)
        if intent is None:
            return "stop_not_confirmed_requires_human_review"

        stop = self.stop_receipts.get(key)
        cleanup = self.cleanup_receipts.get(key)
        quota = self.quota_receipts.get(key)
        billing = self.billing_receipts.get(key)

        if (
            stop is None
            or not stop.stopped
            or stop.revision_seq != intent.revision_seq
            or stop.cancel_request_id != intent.cancel_request_id
            or stop.proof not in self.STOP_PROOF_KINDS
            or (stop.observed_at_utc - intent.requested_at_utc).total_seconds() > self.STOP_POLICY_SECONDS
        ):
            return "stop_not_confirmed_requires_human_review"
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

    engine = CancelClosureEngine()
    key_a1 = AttemptKey("tenant-a", "run-100", "attempt-1", "uid-aaa")
    key_a2 = AttemptKey("tenant-a", "run-100", "attempt-2", "uid-bbb")
    key_b1 = AttemptKey("tenant-b", "run-100", "attempt-1", "uid-aaa")

    bad_before = len(engine.state_log)
    bad_intent = CancelIntent(None, "cancel-1", 1, datetime(2026, 12, 23, 1, 0), "bad tz")  # type: ignore[arg-type]
    assert engine.submit_cancel_intent(bad_intent) == "invalid_input_rejected_no_side_effect"
    assert len(engine.state_log) == bad_before

    intent_a1 = CancelIntent(key_a1, "cancel-1", 10, now, "user cancelled task")
    assert engine.submit_cancel_intent(intent_a1) == "cancel_requested_recorded"
    assert engine.submit_cancel_intent(intent_a1) == "duplicate_cancel_intent_replay_ignored"

    # stale revision receipts must not close new cancel epoch
    stale_stop = StopReceipt(key_a1, "cancel-1", 1, "delivery-stop-stale", True, now + timedelta(seconds=20), "runtime_state")
    assert engine.submit_stop_receipt(stale_stop) == "stale_or_mismatched_revision_requires_human_review"
    assert engine.finalize(key_a1) == "manual_review_required_before_closure"

    # advance epoch and reset evidence
    intent_a1_rev11 = CancelIntent(key_a1, "cancel-1", 11, now + timedelta(seconds=1), "user cancelled task")
    assert engine.submit_cancel_intent(intent_a1_rev11) == "cancel_epoch_advanced_requires_new_receipts"

    # delivery replay conflict must become manual blocker
    stop_a1 = StopReceipt(key_a1, "cancel-1", 11, "delivery-stop-1", True, now + timedelta(seconds=20), "runtime_state")
    assert engine.submit_stop_receipt(stop_a1) == "stop_receipt_recorded"
    stop_replay_same = StopReceipt(key_a1, "cancel-1", 11, "delivery-stop-1", True, now + timedelta(seconds=20), "runtime_state")
    assert engine.submit_stop_receipt(stop_replay_same) == "duplicate_stop_delivery_replay_ignored"
    stop_replay_conflict = StopReceipt(key_a1, "cancel-1", 11, "delivery-stop-1", True, now + timedelta(seconds=21), "observer_probe")
    assert engine.submit_stop_receipt(stop_replay_conflict) == "delivery_identity_conflict_requires_human_review"
    assert engine.finalize(key_a1) == "manual_review_required_before_closure"

    # refresh epoch again after conflict
    intent_a1_rev12 = CancelIntent(key_a1, "cancel-1", 12, now + timedelta(seconds=2), "user cancelled task")
    assert engine.submit_cancel_intent(intent_a1_rev12) == "cancel_epoch_advanced_requires_new_receipts"

    # stop proof gate: empty proof or out-of-window proof must not close
    empty_proof = StopReceipt(key_a1, "cancel-1", 12, "delivery-stop-empty", True, now + timedelta(seconds=15), "")
    assert engine.submit_stop_receipt(empty_proof) == "invalid_input_rejected_no_side_effect"
    late_stop = StopReceipt(key_a1, "cancel-1", 12, "delivery-stop-late", True, now + timedelta(seconds=168), "runtime_state")
    assert engine.submit_stop_receipt(late_stop) == "stop_not_confirmed_requires_human_review"
    assert engine.finalize(key_a1) == "manual_review_required_before_closure"

    # reset epoch and close with valid receipts
    intent_a1_rev13 = CancelIntent(key_a1, "cancel-1", 13, now + timedelta(seconds=3), "user cancelled task")
    assert engine.submit_cancel_intent(intent_a1_rev13) == "cancel_epoch_advanced_requires_new_receipts"
    stop_a1_ok = StopReceipt(key_a1, "cancel-1", 13, "delivery-stop-ok", True, now + timedelta(seconds=30), "runtime_state")
    assert engine.submit_stop_receipt(stop_a1_ok) == "stop_receipt_recorded"
    assert engine.submit_cleanup_receipt(CleanupReceipt(key_a1, "cancel-1", 13, "delivery-cleanup-1", True, now + timedelta(seconds=45))) == "cleanup_receipt_recorded"
    assert engine.submit_quota_receipt(QuotaReceipt(key_a1, "cancel-1", 13, "delivery-quota-1", True, now + timedelta(seconds=55))) == "quota_receipt_recorded"
    assert engine.submit_billing_receipt(BillingReceipt(key_a1, "cancel-1", 13, "delivery-billing-1", True, now + timedelta(seconds=75))) == "billing_receipt_recorded"
    assert engine.finalize(key_a1) == "cancellation_fully_closed"

    # same run/attempt fields with another tenant must stay isolated
    intent_b1 = CancelIntent(key_b1, "cancel-b", 1, now + timedelta(seconds=5), "tenant-b cancel")
    assert engine.submit_cancel_intent(intent_b1) == "cancel_requested_recorded"

    # false stop then true stop in same epoch cannot auto-close due manual blocker
    stop_b1_false = StopReceipt(key_b1, "cancel-b", 1, "delivery-stop-b", False, now + timedelta(seconds=8), "runtime_state")
    assert engine.submit_stop_receipt(stop_b1_false) == "stop_not_confirmed_requires_human_review"
    stop_b1_true = StopReceipt(key_b1, "cancel-b", 1, "delivery-stop-b2", True, now + timedelta(seconds=9), "runtime_state")
    assert engine.submit_stop_receipt(stop_b1_true) == "stop_receipt_recorded"
    assert engine.finalize(key_b1) == "manual_review_required_before_closure"

    # strict input shape: bad revision types and bool/int confusion are rejected with no side effects
    before_quota = len(engine.state_log)
    bad_cleanup_revision = CleanupReceipt(key_a2, "cancel-2a", "bogus", "delivery-cleanup-bad", True, now + timedelta(seconds=12))  # type: ignore[arg-type]
    assert engine.submit_cleanup_receipt(bad_cleanup_revision) == "invalid_input_rejected_no_side_effect"
    bad_quota_revision_bool = QuotaReceipt(key_a2, "cancel-2a", True, "delivery-quota-bad", True, now + timedelta(seconds=12))  # type: ignore[arg-type]
    assert engine.submit_quota_receipt(bad_quota_revision_bool) == "invalid_input_rejected_no_side_effect"
    bad_billing_value = BillingReceipt(key_a2, "cancel-2a", 1, "delivery-billing-bad", -1, now + timedelta(seconds=12))  # type: ignore[arg-type]
    assert engine.submit_billing_receipt(bad_billing_value) == "invalid_input_rejected_no_side_effect"
    assert len(engine.state_log) == before_quota

    # runtime completion race must persist and block closure
    intent_a2 = CancelIntent(key_a2, "cancel-2a", 1, now + timedelta(seconds=5), "new attempt")
    assert engine.submit_cancel_intent(intent_a2) == "cancel_requested_recorded"
    stop_a2 = StopReceipt(key_a2, "cancel-2a", 1, "delivery-stop-2", True, now + timedelta(seconds=25), "runtime_state")
    assert engine.submit_stop_receipt(stop_a2) == "stop_receipt_recorded"
    assert engine.submit_cleanup_receipt(CleanupReceipt(key_a2, "cancel-2a", 1, "delivery-cleanup-2", True, now + timedelta(seconds=40))) == "cleanup_receipt_recorded"
    assert engine.submit_quota_receipt(QuotaReceipt(key_a2, "cancel-2a", 1, "delivery-quota-2", True, now + timedelta(seconds=45))) == "quota_receipt_recorded"
    assert engine.submit_billing_receipt(BillingReceipt(key_a2, "cancel-2a", 1, "delivery-billing-2", True, now + timedelta(seconds=55))) == "billing_receipt_recorded"
    assert engine.record_runtime_completion(key_a2, now + timedelta(seconds=80)) == "late_completion_after_stop_requires_human_review"
    assert engine.finalize(key_a2) == "manual_review_required_before_closure"

    conflict_intent = CancelIntent(key_a1, "cancel-2", 13, now, "different id same attempt")
    assert engine.submit_cancel_intent(conflict_intent) == "cancel_identity_conflict_requires_human_review"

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
from typing import Callable, Optional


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


class KubernetesDeleteWithUidTask:
    ALLOWED_PHASES = frozenset({"cancel_requested", "stop_verification", "cleanup_verification", "quota_verification", "billing_verification"})

    def __init__(self, binder: Optional[Callable[[], Callable[[dict], dict]]] = None) -> None:
        self._binder = binder or self._default_binder
        self._sender: Optional[Callable[[dict], dict]] = None

    @staticmethod
    def _default_binder() -> Callable[[dict], dict]:
        def _send(payload: dict) -> dict:
            raise RuntimeError("kubernetes_sdk_binder_not_configured")
        return _send

    @staticmethod
    def _valid_id(v: object) -> bool:
        return type(v) is str and 1 <= len(v) <= 128 and bool(v.strip())

    @staticmethod
    def _valid_k8s_dns_label(v: object) -> bool:
        if type(v) is not str:
            return False
        return re.fullmatch(r"[a-z0-9]([-a-z0-9]*[a-z0-9])?", v) is not None

    def _validate(self, i: DeleteAttemptInput) -> Optional[str]:
        for field in (i.tenant_id, i.run_id, i.attempt_id, i.resource_uid):
            if not self._valid_id(field):
                return "invalid_identity_field"
        if type(i.phase) is not str or i.phase not in self.ALLOWED_PHASES:
            return "invalid_phase"
        if not self._valid_k8s_dns_label(i.namespace) or not self._valid_k8s_dns_label(i.pod_name):
            return "invalid_k8s_name"
        if type(i.cancellation_reason) is not str or len(i.cancellation_reason.strip()) == 0:
            return "invalid_cancellation_reason"
        return None

    def _sender_bound(self) -> Callable[[dict], dict]:
        if self._sender is None:
            self._sender = self._binder()
        return self._sender

    def execute(self, i: DeleteAttemptInput) -> str:
        err = self._validate(i)
        if err:
            return err
        payload = {
            "api": "core/v1",
            "operation": "delete_namespaced_pod",
            "tenant_id": i.tenant_id,
            "run_id": i.run_id,
            "attempt_id": i.attempt_id,
            "resource_uid": i.resource_uid,
            "phase": i.phase,
            "namespace": i.namespace,
            "pod_name": i.pod_name,
            "cancellation_reason": i.cancellation_reason,
            "delete_options": {"preconditions": {"uid": i.resource_uid}},
        }
        try:
            response = self._sender_bound()(payload)
        except RuntimeError as ex:
            if str(ex) == "kubernetes_sdk_binder_not_configured":
                return "sdk_binder_not_configured"
            raise
        if type(response) is not dict:
            return "delete_request_failed"
        accepted = response.get("status_code") in (200, 202) and response.get("accepted") is True
        return "delete_request_submitted_requires_stop_receipts" if accepted else "delete_request_failed"


if __name__ == "__main__":
    binder_calls = {"count": 0}
    sent_payloads: list[dict] = []

    def binder_spy() -> Callable[[dict], dict]:
        binder_calls["count"] += 1
        def _send(payload: dict) -> dict:
            sent_payloads.append(payload)
            return {"status_code": 202, "accepted": True, "payload": payload}
        return _send

    task = KubernetesDeleteWithUidTask(binder=binder_spy)

    bad_phase = DeleteAttemptInput("t", "run", "attempt", "uid", "INVALID", "ns", "pod-1", "cancel")
    assert task.execute(bad_phase) == "invalid_phase"
    assert binder_calls["count"] == 0
    assert len(sent_payloads) == 0

    bad_name = DeleteAttemptInput("t", "run", "attempt", "uid", "cancel_requested", "UPPER", "pod-1", "cancel")
    assert task.execute(bad_name) == "invalid_k8s_name"
    assert binder_calls["count"] == 0
    assert len(sent_payloads) == 0

    ok_128 = DeleteAttemptInput("t", "r", "a", "u" * 128, "cancel_requested", "ns", "pod-1", "cancel by policy")
    assert task.execute(ok_128) == "delete_request_submitted_requires_stop_receipts"
    assert binder_calls["count"] == 1
    assert sent_payloads[-1]["resource_uid"] == "u" * 128

    bad_129 = DeleteAttemptInput("t", "r", "a", "u" * 129, "cancel_requested", "ns", "pod-2", "cancel by policy")
    assert task.execute(bad_129) == "invalid_identity_field"
    assert binder_calls["count"] == 1
    assert len(sent_payloads) == 1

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
Adopt **Route A** when compliance or auditability matters: keep cancellation as a **multi-gate evidence closure problem** with explicit unknown/manual states. Use Route B/C where organizational constraints require them, but preserve Route A’s identity and evidence invariants. Reject Route D for production-critical workloads.
