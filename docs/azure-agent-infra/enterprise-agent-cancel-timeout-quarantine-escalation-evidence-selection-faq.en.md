# Enterprise agent cancellation-timeout quarantine and escalation evidence-chain selection FAQ (Route A `attempt-bound timeout + quarantine gate + independent stop receipts` vs Route B `ticket timeout only` vs Route C `sandbox-provider native timeout` vs Route D `silent retry/ignore timeout anti-pattern`)

> **Scope boundary (new in #651):** this topic focuses on **what to do when post-cancel stop evidence does not arrive before SLA timeout**.  
> It does not claim cloud-runtime stop success, real provider billing truth, or production deletion verification.

## 1) Executive summary
- **Recommendation (Route A):** tie each cancellation to an attempt-level timeout deadline; if verified stop evidence is missing at deadline, transition to **quarantine-required** and enforce human escalation.
- **Reason:** cancel accepted and retry loops cannot prove process stop under node loss, delayed control-plane events, or adapter lag.
- **Policy:** timeout expiration without stop proof is not success; it is an explicit risk state.

## 2) Decision question
The decision is not “can we call cancel?” but “when no stop receipt arrives, what evidence and control actions are required before closure?”

Required distinctions:
1. cancel intent accepted;
2. stop proof verified;
3. quarantine enforced;
4. cleanup/quota/billing closure;
5. unresolved timeout escalated.

## 3) Fit with prior topics
This guide is adjacent but non-duplicate:
- #289 discussed async cancellation propagation mechanics;
- #332 discussed idle resource reaper;
- #650 discussed normal stop-confirmation closure.

This #651 guide focuses on **timeout/no-proof branch** and quarantine escalation evidence.

## 4) Route comparison
| Route | Core idea | Strength | Risk |
|---|---|---|---|
| **Route A (recommended)** | Attempt-bound deadline + quarantine + explicit escalation ledger | Deterministic fail-closed behavior | More governance complexity |
| Route B | Ticket timeout + manual SLA queues | Easy ITSM integration | Timeout may become spreadsheet status without runtime control |
| Route C | Provider-native timeout handling + adapter bridge | Fast bootstrap where provider contract is strong | Capability unknown/RFI across providers |
| Route D (anti-pattern) | Retry and hope / ignore timeout | Low initial cost | Silent failure, no auditable risk state |

## 5) Layered architecture for timeout branch
```mermaid
flowchart LR
  I[Cancel intent API] --> R[(Attempt Registry)]
  R --> D[Timeout Deadline Scheduler]
  D -->|deadline reached, no stop proof| Q[Quarantine Enforcer]
  Q --> E[Escalation Queue]
  A[Runtime Adapter] --> S[Stop Receipt Verifier]
  S --> C[Closure Engine]
  Q --> C
  C --> L[(Immutable Status Ledger)]
  C --> H[Human Review Board]
```

## 6) Timeout decision workflow
```mermaid
flowchart TD
  A[Cancel intent persisted] --> B{Stop receipt before deadline?}
  B -->|Yes verified| C[Normal closure gates]
  B -->|No| D[Enter quarantine_required]
  D --> E{Quarantine control evidence present?}
  E -->|No| T1([quarantine_enforcement_missing_requires_human_review])
  E -->|Yes| F{Late stop receipt arrives?}
  F -->|No| T2([timeout_escalated_pending_human_review])
  F -->|Yes verified| G[Re-evaluate cleanup quota billing]
  G --> H{All closure gates passed?}
  H -->|Yes| T3([cancellation_fully_closed_after_quarantine])
  H -->|No| T4([partial_closure_requires_human_review])
```

## 7) Identity and timeout contract
Minimum identity:
- `tenant_id`, `run_id`, `attempt_id`, `resource_uid`
- `cancel_request_id`
- `deadline_utc`
- `revision_seq`

Timeout contract rules:
1. exactly one active deadline per attempt identity;
2. deadline update requires monotonic revision and explicit reason;
3. stale deadline events are rejected, not merged.

## 8) Why timeout must be explicit in ledger
Without explicit timeout state:
- operations cannot distinguish slow receipt vs missing receipt;
- escalation work mixes with successful closures;
- auditors cannot prove risk windows and intervention timing.

Recommended explicit states:
- `cancel_requested`
- `stop_confirmed`
- `quarantine_required`
- `quarantine_enforced`
- `timeout_escalated`
- `closed_after_quarantine`

## 9) Quarantine evidence requirements
At least one authoritative quarantine proof should be recorded:
- egress/network isolation policy attached to attempt identity;
- sandbox access revoked for that attempt/session;
- runtime adapter confirms no further tool execution accepted.

If quarantine proof missing or ambiguous: route to human review.

## 10) Late-stop race policy
Late stop receipts after timeout are allowed to reduce risk, but not to erase history.
- Keep original timeout + quarantine events immutable.
- Evaluate late stop into a new transition (`closed_after_quarantine`).
- Never rewrite old state as if timeout never happened.

## 11) Platform responsibility boundaries
- **AKS path:** adapter can use UID-bound observation and quarantine policy evidence; node/network partitions still require explicit unknown handling.
- **ACA sessions:** managed lifecycle can simplify control path, but timeout and quarantine semantics still need app-level contract.
- **Third-party sandbox:** accept only documented fields; unknown fields remain unknown/RFI.

## 12) Quantitative Q&A #1: timeout branch volume
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| MonthlyCancelIntents | 6,500 | intents/month | synthetic |
| TimeoutBranchRate | 0.09 | ratio | synthetic |
- Formula: `TimeoutBranchCases = MonthlyCancelIntents * TimeoutBranchRate`
- Result: `TimeoutBranchCases = 585`.

## 13) Quantitative Q&A #2: quarantine enforcement capacity
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| TimeoutBranchCases | 585 | cases/month | synthetic |
| QuarantineAutomationRate | 0.82 | ratio | synthetic |
- Formula: `ManualQuarantineCases = TimeoutBranchCases * (1 - QuarantineAutomationRate)`
- Result: `ManualQuarantineCases = 105.3`.

## 14) Quantitative Q&A #3: escalation analyst load
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| ManualQuarantineCases | 105.3 | cases/month | synthetic |
| AnalystMinutesPerCase | 18 | min/case | synthetic |
- Formula: `AnalystHours = ManualQuarantineCases * AnalystMinutesPerCase / 60`
- Result: `AnalystHours = 31.59`.

## 15) Quantitative Q&A #4: delayed-closure exposure
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| TimeoutBranchCases | 585 | cases/month | synthetic |
| AvgExtraHoldingHours | 3.2 | hours/case | synthetic |
- Formula: `HoldingHours = TimeoutBranchCases * AvgExtraHoldingHours`
- Result: `HoldingHours = 1,872.0`.

## 16) Quantitative Q&A #5: false-safe budget
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| TimeoutBranchCases | 585 | cases/month | synthetic |
| AllowedFalseSafe | 5 | cases/month | synthetic |
- Formula: `MaxFalseSafeRate = AllowedFalseSafe / TimeoutBranchCases`
- Result: `MaxFalseSafeRate ≈ 0.0085470085`.

## 17) Three-year synthetic TCO (USD, synthetic, non-quote)
| Cost component (36 months) | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| Timeout/quarantine control engineering | 360,000 | 220,000 | 250,000 | 70,000 |
| Escalation operations | 210,000 | 360,000 | 320,000 | 620,000 |
| Incident/recovery from silent timeout failures | 160,000 | 320,000 | 300,000 | 1,120,000 |
| **3-year total (USD)** | **730,000** | **900,000** | **870,000** | **1,810,000** |

## 18) 12-dimension selection matrix
| Dimension | Route A | Route B | Route C | Route D |
|---|---|---|---|---|
| Timeout determinism | **High** | Medium | Medium | Low |
| Quarantine evidence quality | **High** | Medium | Medium/unknown | Low |
| Late-stop race handling | **High** | Medium | Medium | Low |
| Identity isolation (tenant/run/attempt/uid) | **High** | Medium | Medium | Low |
| Escalation auditability | **High** | Medium | Medium | Low |
| Unknown routing discipline | **High** | Medium | Medium | Low |
| Adapter contract burden | Medium | Medium | Medium | Low |
| Operational cost predictability | High | Medium | Medium | Low |
| Cross-provider portability | Medium | Medium | Medium/unknown | Low |
| Human queue pressure | Medium | Medium | Medium | Low |
| False-safe resistance | **High** | Medium | Medium | Low |
| Compliance defensibility | **High** | Medium | Medium | Low |

## 19) Day-0 and day-2 rollout
Day-0:
1. implement attempt-level deadline scheduler;
2. define quarantine evidence schema;
3. wire fail-closed timeout transitions.

Day-2:
1. monitor timeout-branch rates and manual burden;
2. tune deadlines by workload class;
3. retain immutable timeline for timeout-to-closure transitions.

## 20) Good fit vs not-for
**Good fit:** regulated workloads, strict SLOs, multi-tenant risk isolation.

**Not for:** disposable internal demos with no audit requirements.

## 21) Anti-patterns
1. timeout equals success;
2. silent retries with no escalation record;
3. deleting/overwriting timeout history on late receipt;
4. quarantine action without attempt identity binding;
5. merging timeout/quarantine into generic “done”.

## 22) Minimum schema guards
- type-checked IDs;
- timezone-aware deadline and observation times;
- monotonic revisions;
- no state mutation on invalid shape or unknown identity.

## 23) Offline deterministic demo (timeout + quarantine escalation branch)
```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from decimal import Decimal, ROUND_CEILING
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
    deadline_utc: datetime


@dataclass(frozen=True)
class StopReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    stopped: bool
    observed_at_utc: datetime


@dataclass(frozen=True)
class QuarantineReceipt:
    key: AttemptKey
    cancel_request_id: str
    enforced: bool
    observed_at_utc: datetime
    method: str


class TimeoutQuarantineEngine:
    def __init__(self) -> None:
        self.intents: Dict[AttemptKey, CancelIntent] = {}
        self.stop_receipts: Dict[AttemptKey, StopReceipt] = {}
        self.quarantine_receipts: Dict[AttemptKey, QuarantineReceipt] = {}
        self.delivery_records: Dict[Tuple[AttemptKey, str], Tuple[int, bool, str]] = {}
        self.state_log: list[Tuple[AttemptKey, str]] = []

    @staticmethod
    def _valid_nonempty_str(v: object) -> bool:
        return type(v) is str and bool(v.strip())

    @staticmethod
    def _validate_key(key: AttemptKey) -> Optional[str]:
        for field in (key.tenant_id, key.run_id, key.attempt_id, key.resource_uid):
            if not (type(field) is str and field.strip()):
                return "invalid_attempt_identity"
        return None

    def submit_intent(self, intent: CancelIntent) -> str:
        if self._validate_key(intent.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(intent.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if type(intent.revision_seq) is not int or intent.revision_seq <= 0:
            return "invalid_input_rejected_no_side_effect"
        if type(intent.requested_at_utc) is not datetime or intent.requested_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        if type(intent.deadline_utc) is not datetime or intent.deadline_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        if intent.deadline_utc <= intent.requested_at_utc:
            return "invalid_deadline_window"

        known = self.intents.get(intent.key)
        if known is None:
            self.intents[intent.key] = intent
            self.state_log.append((intent.key, "cancel_requested"))
            return "cancel_requested_recorded"
        if (
            known.cancel_request_id == intent.cancel_request_id
            and known.revision_seq == intent.revision_seq
            and known.deadline_utc == intent.deadline_utc
        ):
            return "duplicate_cancel_intent_replay_ignored"
        return "cancel_identity_conflict_requires_human_review"

    def submit_stop(self, receipt: StopReceipt) -> str:
        if self._validate_key(receipt.key):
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
            return "timeout_escalated_pending_human_review"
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

    def submit_quarantine(self, receipt: QuarantineReceipt) -> str:
        if self._validate_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.enforced) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.observed_at_utc) is not datetime or receipt.observed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.method):
            return "invalid_input_rejected_no_side_effect"

        intent = self.intents.get(receipt.key)
        if intent is None or receipt.cancel_request_id != intent.cancel_request_id:
            return "quarantine_enforcement_missing_requires_human_review"
        self.quarantine_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "quarantine_receipt_recorded"))
        return "quarantine_receipt_recorded"

    def evaluate_timeout(self, key: AttemptKey, now_utc: datetime) -> str:
        if self._validate_key(key):
            return "invalid_input_rejected_no_side_effect"
        if type(now_utc) is not datetime or now_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        intent = self.intents.get(key)
        if intent is None:
            return "timeout_escalated_pending_human_review"
        stop = self.stop_receipts.get(key)
        quarantine = self.quarantine_receipts.get(key)

        if stop is not None and stop.stopped:
            return "stop_confirmed_before_timeout_or_late"
        if now_utc <= intent.deadline_utc:
            return "waiting_stop_proof_before_deadline"
        if quarantine is None or not quarantine.enforced:
            return "quarantine_enforcement_missing_requires_human_review"
        return "timeout_escalated_pending_human_review"

    def finalize(self, key: AttemptKey) -> str:
        intent = self.intents.get(key)
        stop = self.stop_receipts.get(key)
        quarantine = self.quarantine_receipts.get(key)
        if intent is None:
            return "timeout_escalated_pending_human_review"
        if stop is None or not stop.stopped:
            if quarantine is not None and quarantine.enforced:
                return "timeout_escalated_pending_human_review"
            return "quarantine_enforcement_missing_requires_human_review"
        if stop.observed_at_utc > intent.deadline_utc:
            if quarantine is None or not quarantine.enforced:
                return "partial_closure_requires_human_review"
            return "cancellation_fully_closed_after_quarantine"
        return "cancellation_fully_closed"


if __name__ == "__main__":
    utc = timezone.utc
    now = datetime(2026, 12, 23, 2, 0, tzinfo=utc)
    engine = TimeoutQuarantineEngine()

    key_a1 = AttemptKey("tenant-a", "run-200", "attempt-1", "uid-aaa")
    key_a2 = AttemptKey("tenant-a", "run-200", "attempt-2", "uid-bbb")

    bad_before = len(engine.state_log)
    bad_intent = CancelIntent(key_a1, "cancel-1", 1, datetime(2026, 12, 23, 2, 0), now + timedelta(minutes=5))
    assert engine.submit_intent(bad_intent) == "invalid_input_rejected_no_side_effect"
    assert len(engine.state_log) == bad_before

    intent_a1 = CancelIntent(key_a1, "cancel-1", 1, now, now + timedelta(minutes=5))
    assert engine.submit_intent(intent_a1) == "cancel_requested_recorded"
    assert engine.submit_intent(intent_a1) == "duplicate_cancel_intent_replay_ignored"

    conflict_intent = CancelIntent(key_a1, "cancel-2", 1, now, now + timedelta(minutes=5))
    assert engine.submit_intent(conflict_intent) == "cancel_identity_conflict_requires_human_review"

    # before deadline and no stop yet
    assert engine.evaluate_timeout(key_a1, now + timedelta(minutes=3)) == "waiting_stop_proof_before_deadline"

    # after deadline with no quarantine proof
    assert engine.evaluate_timeout(key_a1, now + timedelta(minutes=7)) == "quarantine_enforcement_missing_requires_human_review"

    # quarantine enforced
    q_a1 = QuarantineReceipt(key_a1, "cancel-1", True, now + timedelta(minutes=7), "network_isolation_policy")
    assert engine.submit_quarantine(q_a1) == "quarantine_receipt_recorded"
    assert engine.evaluate_timeout(key_a1, now + timedelta(minutes=8)) == "timeout_escalated_pending_human_review"

    # late stop receipt after timeout + quarantine -> close after quarantine
    late_stop = StopReceipt(key_a1, "cancel-1", 2, "delivery-stop-1", True, now + timedelta(minutes=9))
    assert engine.submit_stop(late_stop) == "stop_receipt_recorded"
    assert engine.finalize(key_a1) == "cancellation_fully_closed_after_quarantine"

    # same run new attempt must not be closed by old cancel id
    intent_a2 = CancelIntent(key_a2, "cancel-2a", 1, now + timedelta(minutes=1), now + timedelta(minutes=6))
    assert engine.submit_intent(intent_a2) == "cancel_requested_recorded"
    wrong_stop_a2 = StopReceipt(key_a2, "cancel-1", 1, "delivery-stop-2", True, now + timedelta(minutes=2))
    assert engine.submit_stop(wrong_stop_a2) == "cancel_identity_conflict_requires_human_review"

    # delivery identity conflict
    stop_a2 = StopReceipt(key_a2, "cancel-2a", 1, "delivery-stop-3", True, now + timedelta(minutes=2))
    assert engine.submit_stop(stop_a2) == "stop_receipt_recorded"
    conflict_delivery = StopReceipt(key_a2, "cancel-2a", 2, "delivery-stop-3", True, now + timedelta(minutes=3))
    assert engine.submit_stop(conflict_delivery) == "delivery_identity_conflict_requires_human_review"

    # synthetic planning assertions
    monthly_cancel_intents = Decimal("6500")
    timeout_branch_cases = monthly_cancel_intents * Decimal("0.09")
    manual_quarantine_cases = timeout_branch_cases * (Decimal("1") - Decimal("0.82"))
    analyst_hours = manual_quarantine_cases * Decimal("18") / Decimal("60")
    max_false_safe_rate = Decimal("5") / timeout_branch_cases
    required_analysts = (analyst_hours / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)

    assert timeout_branch_cases == Decimal("585.00")
    assert manual_quarantine_cases == Decimal("105.3000")
    assert analyst_hours == Decimal("31.59000")
    assert max_false_safe_rate == Decimal("0.008547008547008547008547008547")
    assert required_analysts == Decimal("1")
```

## 24) SDK wrapper example (lazy binder + pre-bind validation for quarantine action)
```python
from dataclasses import dataclass
from typing import Callable, Optional


@dataclass(frozen=True)
class QuarantineInput:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str
    policy_id: str
    reason: str


class QuarantineEnforceTask:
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

    def _validate(self, i: QuarantineInput) -> Optional[str]:
        for field in (i.tenant_id, i.run_id, i.attempt_id, i.resource_uid, i.policy_id):
            if not self._valid_id(field):
                return "invalid_identity_field"
        if type(i.reason) is not str or len(i.reason.strip()) == 0:
            return "invalid_reason"
        if i.policy_id == "INVALID":
            return "invalid_policy_id_enum"
        return None

    def _sender_bound(self) -> Callable[[dict], dict]:
        if self._sender is None:
            self._sender = self._binder()
        return self._sender

    def execute(self, i: QuarantineInput) -> str:
        err = self._validate(i)
        if err:
            return err
        payload = {
            "tenant_id": i.tenant_id,
            "run_id": i.run_id,
            "attempt_id": i.attempt_id,
            "resource_uid": i.resource_uid,
            "policy_id": i.policy_id,
            "reason": i.reason,
        }
        response = self._sender_bound()(payload)
        return "quarantine_request_accepted" if response.get("status") == "accepted" else "quarantine_request_failed"


if __name__ == "__main__":
    binder_calls = {"count": 0}
    sent_payloads: list[dict] = []

    def binder_spy() -> Callable[[dict], dict]:
        binder_calls["count"] += 1
        def _send(payload: dict) -> dict:
            sent_payloads.append(payload)
            return {"status": "accepted", "payload": payload}
        return _send

    task = QuarantineEnforceTask(binder=binder_spy)

    bad = QuarantineInput("t", "run", "attempt", "uid", "INVALID", "timeout")
    assert task.execute(bad) == "invalid_policy_id_enum"
    assert binder_calls["count"] == 0
    assert len(sent_payloads) == 0

    ok_128 = QuarantineInput("t", "r", "a", "u" * 128, "policy-1", "timeout quarantine")
    assert task.execute(ok_128) == "quarantine_request_accepted"
    assert binder_calls["count"] == 1
    assert sent_payloads[-1]["resource_uid"] == "u" * 128

    bad_129 = QuarantineInput("t", "r", "a", "u" * 129, "policy-2", "timeout quarantine")
    assert task.execute(bad_129) == "invalid_identity_field"
    assert binder_calls["count"] == 1
    assert len(sent_payloads) == 1
```

## 25) Source and authority notes
- Azure Service Health overview: https://learn.microsoft.com/en-us/azure/service-health/overview
- Resource Health overview: https://learn.microsoft.com/en-us/azure/service-health/resource-health-overview
- Action Groups: https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups
- Azure Resource Graph overview: https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview
- AKS node and workload operations reference (conceptual): https://learn.microsoft.com/en-us/azure/aks/

## 26) Explicit boundaries
- Timeout escalation logic here is deterministic contract guidance, not cloud stop proof.
- Mock SDK wrappers validate input/ordering behavior only.
- Unknown provider semantics remain unknown/RFI unless documented.

## 27) Five-step implementation checklist
1. define timeout SLA by workload class;
2. enforce immutable timeout/quarantine transitions;
3. require quarantine evidence before timeout closure state;
4. preserve late-stop history and re-evaluate explicitly;
5. measure timeout-branch cost and analyst capacity monthly.

## 28) Final recommendation
Adopt Route A for enterprise production: convert timeout uncertainty into explicit quarantine+escalation evidence states. Avoid silent retry patterns that erase risk visibility.
