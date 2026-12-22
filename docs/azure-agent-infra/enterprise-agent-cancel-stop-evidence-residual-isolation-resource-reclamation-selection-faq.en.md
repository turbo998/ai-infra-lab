# Enterprise Agent cancellation stop-confirmation, residual isolation, and resource reclamation evidence-chain selection FAQ (Route A `AKS UID-bound evidence chain` + `ACA sessions lifecycle` + adapter-governed external sandbox receipts vs Route B `ServiceNow workflow-first` vs Route C `third-party sandbox broker` vs Route D `Future.cancel()/stream-break only anti-pattern`)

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
| **Route A (recommended)** | AKS/ACA/E2B adapter + identity-bound evidence chain + explicit closure gates | Regulated multi-tenant SaaS needing deterministic stop/reclaim audit | Higher upfront contract discipline |
| Route B | ServiceNow-centric workflow first, runtime receipts later | Org already centralized in ITSM approval flows | Runtime proof often delayed/flattened into ticket status |
| Route C | Third-party sandbox broker lifecycle webhook mapping | Fast bootstrap for homogeneous sandbox provider | Provider capability gaps may remain unknown/RFI |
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
- AKS path: strong UID lifecycle semantics when adapter enforces UID binding and verifies receipts.
- ACA Dynamic Sessions: managed lifecycle can simplify stop evidence collection, but boundary details still depend on adapter contracts.
- E2B-like services: useful receipts when exposed; unsupported fields remain `unknown/RFI`.
- ServiceNow/PagerDuty: orchestration strong, runtime stop truth still depends on runtime adapter evidence.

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
| AvgQuotaPerAttempt | 0.35 | GPU-hour equivalent | synthetic |
| MonthlyCancelIntents | 6,000 | intents/month | synthetic |
| DelayedQuotaRate | 0.08 | ratio | synthetic |
- Formula:
  - `DelayedQuota = AvgQuotaPerAttempt * MonthlyCancelIntents * DelayedQuotaRate`
- Result:
  - `DelayedQuota = 168 GPU-hour equivalent/month`.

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
| Attempt identity strictness | **High** (UID-bound) | Medium | Medium | Low |
| Cancel intent idempotency | **High** | Medium | Medium | Low |
| Stop proof quality | **High** (multi-receipt) | Medium | Medium/unknown | Low |
| Cleanup proof separation | **High** | Medium | Medium | Low |
| Quota return visibility | High | Medium | unknown/RFI | Low |
| Billing convergence observability | High | Medium | unknown/RFI | Low |
| Conflict detection (delivery/revision) | **High** | Medium | Medium | Low |
| Human review routing clarity | **High** | High | Medium | Low |
| Multi-tenant isolation accountability | **High** | Medium | Medium/unknown | Low |
| Operational complexity | Medium | Medium | Medium | Low |
| Unit economics at scale | **High** | Medium | Medium | Low |
| Audit defensibility | **High** | Medium | Medium/unknown | Low |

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

## 20) Good fit vs not-for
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
- reject `bool` disguised as integer-like values where not intended;
- reject NaN/Infinity for confidence fields;
- reject malformed spans or unknown phase values before side effects.

## 23) Offline deterministic demo (core contract, no cloud side effects)
```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from decimal import Decimal, ROUND_CEILING
import math
from typing import Dict, Optional, Tuple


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
    cleaned: bool
    observed_at_utc: datetime


@dataclass(frozen=True)
class QuotaReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    quota_returned: bool
    observed_at_utc: datetime


@dataclass(frozen=True)
class BillingReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    billing_converged: bool
    observed_at_utc: datetime


class CancelClosureEngine:
    def __init__(self) -> None:
        self.intents: Dict[AttemptKey, CancelIntent] = {}
        self.stop_receipts: Dict[AttemptKey, StopReceipt] = {}
        self.cleanup_receipts: Dict[AttemptKey, CleanupReceipt] = {}
        self.quota_receipts: Dict[AttemptKey, QuotaReceipt] = {}
        self.billing_receipts: Dict[AttemptKey, BillingReceipt] = {}
        self.delivery_records: Dict[Tuple[AttemptKey, str], Tuple[int, bool, str]] = {}
        self.state_log: list[Tuple[AttemptKey, str]] = []

    @staticmethod
    def _valid_nonempty_str(value: object) -> bool:
        return type(value) is str and bool(value.strip())

    @staticmethod
    def _validate_attempt_key(key: AttemptKey) -> Optional[str]:
        for field in (key.tenant_id, key.run_id, key.attempt_id, key.resource_uid):
            if not (type(field) is str and field.strip()):
                return "invalid_attempt_identity"
        return None

    def submit_cancel_intent(self, intent: CancelIntent) -> str:
        if self._validate_attempt_key(intent.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(intent.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if type(intent.revision_seq) is not int or intent.revision_seq <= 0:
            return "invalid_input_rejected_no_side_effect"
        if type(intent.requested_at_utc) is not datetime or intent.requested_at_utc.tzinfo is None:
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
        ):
            return "duplicate_cancel_intent_replay_ignored"

        return "cancel_identity_conflict_requires_human_review"

    def submit_stop_receipt(self, receipt: StopReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.revision_seq) is not int or receipt.revision_seq <= 0:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.stopped) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.observed_at_utc) is not datetime or receipt.observed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"

        intent = self.intents.get(receipt.key)
        if intent is None:
            return "stop_not_confirmed_requires_human_review"
        if receipt.cancel_request_id != intent.cancel_request_id:
            return "cancel_identity_conflict_requires_human_review"

        delivery_key = (receipt.key, receipt.delivery_event_id)
        known_delivery = self.delivery_records.get(delivery_key)
        if known_delivery is not None:
            k_revision, k_stopped, k_cancel = known_delivery
            if k_revision == receipt.revision_seq and k_stopped == receipt.stopped and k_cancel == receipt.cancel_request_id:
                return "duplicate_stop_delivery_replay_ignored"
            return "delivery_identity_conflict_requires_human_review"

        self.delivery_records[delivery_key] = (receipt.revision_seq, receipt.stopped, receipt.cancel_request_id)
        self.stop_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "stop_receipt_recorded"))
        return "stop_receipt_recorded"

    def submit_cleanup_receipt(self, receipt: CleanupReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.cleaned) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.observed_at_utc) is not datetime or receipt.observed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        intent = self.intents.get(receipt.key)
        if intent is None or receipt.cancel_request_id != intent.cancel_request_id:
            return "cleanup_not_complete_requires_human_review"
        self.cleanup_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "cleanup_receipt_recorded"))
        return "cleanup_receipt_recorded"

    def submit_quota_receipt(self, receipt: QuotaReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.quota_returned) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.observed_at_utc) is not datetime or receipt.observed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        intent = self.intents.get(receipt.key)
        if intent is None or receipt.cancel_request_id != intent.cancel_request_id:
            return "quota_not_returned_requires_human_review"
        self.quota_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "quota_receipt_recorded"))
        return "quota_receipt_recorded"

    def submit_billing_receipt(self, receipt: BillingReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.billing_converged) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.observed_at_utc) is not datetime or receipt.observed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        intent = self.intents.get(receipt.key)
        if intent is None or receipt.cancel_request_id != intent.cancel_request_id:
            return "billing_not_converged_requires_human_review"
        self.billing_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "billing_receipt_recorded"))
        return "billing_receipt_recorded"

    def record_runtime_completion(self, key: AttemptKey, completed_at_utc: datetime) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        if type(completed_at_utc) is not datetime or completed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        if key in self.stop_receipts and self.stop_receipts[key].stopped:
            return "late_completion_after_stop_requires_human_review"
        return "completion_recorded_without_stop_conflict"

    def finalize(self, key: AttemptKey) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        stop = self.stop_receipts.get(key)
        cleanup = self.cleanup_receipts.get(key)
        quota = self.quota_receipts.get(key)
        billing = self.billing_receipts.get(key)

        if stop is None or not stop.stopped:
            return "stop_not_confirmed_requires_human_review"
        if cleanup is None or not cleanup.cleaned:
            return "cleanup_not_complete_requires_human_review"
        if quota is None or not quota.quota_returned:
            return "quota_not_returned_requires_human_review"
        if billing is None or not billing.billing_converged:
            return "billing_not_converged_requires_human_review"
        return "cancellation_fully_closed"


if __name__ == "__main__":
    utc = timezone.utc
    now = datetime(2026, 12, 23, 1, 0, tzinfo=utc)

    engine = CancelClosureEngine()
    key_a1 = AttemptKey("tenant-a", "run-100", "attempt-1", "uid-aaa")
    key_a2 = AttemptKey("tenant-a", "run-100", "attempt-2", "uid-bbb")

    bad_before = len(engine.state_log)
    bad_intent = CancelIntent(key_a1, "cancel-1", 1, datetime(2026, 12, 23, 1, 0), "bad tz")
    assert engine.submit_cancel_intent(bad_intent) == "invalid_input_rejected_no_side_effect"
    assert len(engine.state_log) == bad_before

    intent_a1 = CancelIntent(key_a1, "cancel-1", 1, now, "user cancelled task")
    assert engine.submit_cancel_intent(intent_a1) == "cancel_requested_recorded"
    assert engine.submit_cancel_intent(intent_a1) == "duplicate_cancel_intent_replay_ignored"

    conflict_intent = CancelIntent(key_a1, "cancel-2", 1, now, "different id same attempt")
    assert engine.submit_cancel_intent(conflict_intent) == "cancel_identity_conflict_requires_human_review"

    stop_a1 = StopReceipt(key_a1, "cancel-1", 1, "delivery-stop-1", True, now + timedelta(seconds=20), "runtime_state")
    assert engine.submit_stop_receipt(stop_a1) == "stop_receipt_recorded"
    assert engine.submit_stop_receipt(stop_a1) == "duplicate_stop_delivery_replay_ignored"

    stop_delivery_conflict = StopReceipt(
        key_a1, "cancel-1", 2, "delivery-stop-1", True, now + timedelta(seconds=35), "runtime_state"
    )
    assert engine.submit_stop_receipt(stop_delivery_conflict) == "delivery_identity_conflict_requires_human_review"

    # same run with a new attempt must not be closed by old ACK
    intent_a2 = CancelIntent(key_a2, "cancel-2a", 1, now + timedelta(seconds=5), "new attempt")
    assert engine.submit_cancel_intent(intent_a2) == "cancel_requested_recorded"
    wrong_stop_for_a2 = StopReceipt(key_a2, "cancel-1", 1, "delivery-stop-2", True, now + timedelta(seconds=50), "runtime_state")
    assert engine.submit_stop_receipt(wrong_stop_for_a2) == "cancel_identity_conflict_requires_human_review"

    # partial closure dimensions remain pending
    assert engine.finalize(key_a1) == "cleanup_not_complete_requires_human_review"
    assert engine.submit_cleanup_receipt(CleanupReceipt(key_a1, "cancel-1", 1, True, now + timedelta(seconds=40))) == "cleanup_receipt_recorded"
    assert engine.finalize(key_a1) == "quota_not_returned_requires_human_review"
    assert engine.submit_quota_receipt(QuotaReceipt(key_a1, "cancel-1", 1, True, now + timedelta(seconds=55))) == "quota_receipt_recorded"
    assert engine.finalize(key_a1) == "billing_not_converged_requires_human_review"
    assert engine.submit_billing_receipt(BillingReceipt(key_a1, "cancel-1", 1, True, now + timedelta(seconds=75))) == "billing_receipt_recorded"
    assert engine.finalize(key_a1) == "cancellation_fully_closed"

    # late completion race stays human-routed
    assert engine.record_runtime_completion(key_a1, now + timedelta(seconds=80)) == "late_completion_after_stop_requires_human_review"

    # synthetic planning assertions
    monthly_cancel_intents = Decimal("6000")
    allowed_false_closures = Decimal("30")
    max_false_closure_rate = allowed_false_closures / monthly_cancel_intents
    unknown_cleanup_cases = monthly_cancel_intents * Decimal("0.12")
    required_analysts = (unknown_cleanup_cases / Decimal("5") / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)
    delayed_quota = Decimal("0.35") * monthly_cancel_intents * Decimal("0.08")
    billing_unknown_cases = monthly_cancel_intents * Decimal("0.06")
    billing_analyst_hours = billing_unknown_cases * Decimal("14") / Decimal("60")

    assert max_false_closure_rate == Decimal("0.005")
    assert required_analysts == Decimal("2")
    assert delayed_quota == Decimal("168.000")
    assert billing_unknown_cases == Decimal("360.00")
    assert billing_analyst_hours == Decimal("84.00")
```

## 24) SDK contract wrapper example (lazy binder + pre-bind validation)
```python
from dataclasses import dataclass
from typing import Callable, Optional


@dataclass(frozen=True)
class DeleteAttemptInput:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str
    namespace: str
    pod_name: str
    cancellation_reason: str


class KubernetesDeleteWithUidTask:
    def __init__(self, binder: Optional[Callable[[], Callable[[dict], dict]]] = None) -> None:
        self._binder = binder or self._default_binder
        self._sender: Optional[Callable[[dict], dict]] = None

    @staticmethod
    def _default_binder() -> Callable[[dict], dict]:
        def _send(payload: dict) -> dict:
            return {"status": "accepted", "payload": payload}
        return _send

    @staticmethod
    def _valid_id(v: object) -> bool:
        return type(v) is str and 1 <= len(v) <= 128 and bool(v.strip())

    def _validate(self, i: DeleteAttemptInput) -> Optional[str]:
        for field in (i.tenant_id, i.run_id, i.attempt_id, i.resource_uid, i.namespace, i.pod_name):
            if not self._valid_id(field):
                return "invalid_identity_field"
        if type(i.cancellation_reason) is not str or len(i.cancellation_reason.strip()) == 0:
            return "invalid_cancellation_reason"
        if i.pod_name == "INVALID":
            return "invalid_pod_name_enum"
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
            "tenant_id": i.tenant_id,
            "run_id": i.run_id,
            "attempt_id": i.attempt_id,
            "resource_uid": i.resource_uid,
            "namespace": i.namespace,
            "pod_name": i.pod_name,
            "cancellation_reason": i.cancellation_reason,
            "delete_options": {"preconditions": {"uid": i.resource_uid}},
        }
        response = self._sender_bound()(payload)
        return "delete_request_accepted" if response.get("status") == "accepted" else "delete_request_failed"


if __name__ == "__main__":
    binder_calls = {"count": 0}
    sent_payloads: list[dict] = []

    def binder_spy() -> Callable[[dict], dict]:
        binder_calls["count"] += 1
        def _send(payload: dict) -> dict:
            sent_payloads.append(payload)
            return {"status": "accepted", "payload": payload}
        return _send

    task = KubernetesDeleteWithUidTask(binder=binder_spy)

    bad = DeleteAttemptInput("t", "run", "attempt", "uid", "ns", "INVALID", "cancel")
    assert task.execute(bad) == "invalid_pod_name_enum"
    assert binder_calls["count"] == 0
    assert len(sent_payloads) == 0

    ok_128 = DeleteAttemptInput("t", "r", "a", "u" * 128, "ns", "pod-1", "cancel by policy")
    assert task.execute(ok_128) == "delete_request_accepted"
    assert binder_calls["count"] == 1
    assert sent_payloads[-1]["resource_uid"] == "u" * 128

    bad_129 = DeleteAttemptInput("t", "r", "a", "u" * 129, "ns", "pod-2", "cancel by policy")
    assert task.execute(bad_129) == "invalid_identity_field"
    assert binder_calls["count"] == 1
    assert len(sent_payloads) == 1
```

## 25) Source and authority notes (readable at authoring time)
- Azure Service Health overview: https://learn.microsoft.com/en-us/azure/service-health/overview
- Service Health notification properties (subscription-scoped metadata): https://learn.microsoft.com/en-us/azure/service-health/service-health-notifications-properties
- Resource Health overview: https://learn.microsoft.com/en-us/azure/service-health/resource-health-overview
- Activity log alert rules: https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-activity-log-alert-rule
- Action Groups: https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups
- Azure Resource Graph overview: https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview
- Kubernetes object deletion / preconditions (conceptual contract reference): https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/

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
