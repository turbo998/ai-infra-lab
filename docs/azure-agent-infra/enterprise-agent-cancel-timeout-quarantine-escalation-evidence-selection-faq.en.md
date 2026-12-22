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
  I[Cancel intent API via APIM] --> R[(Attempt Registry<br/>Cosmos DB/SQL)]
  R --> D[Timeout Deadline Scheduler]
  D -->|deadline reached or reached-equal| E[Escalation Queue]

  subgraph EP[Execution Plane]
    AKS[AKS Workload Adapter]
    ACA[ACA Sessions Adapter]
    SBX[Third-party Sandbox Adapter]
  end

  subgraph OP[Observation Plane]
    S[Stop Receipt Verifier]
    Q[Quarantine Evidence Verifier]
    M[Monitor and Log Analytics Timeline]
  end

  D --> Q
  AKS --> S
  ACA --> S
  SBX --> S
  AKS --> Q
  ACA --> Q
  SBX --> Q
  S --> C[Timeout Branch Engine]
  Q --> C
  E --> C
  C --> M
  C --> H[Human Review Board]
  C --> L[(Append-only Timeout Ledger)]
```

## 6) Timeout decision workflow
```mermaid
flowchart TD
  A[Cancel intent persisted] --> B{Input shape and trusted identity valid?}
  B -->|No| T0([invalid_input_rejected_no_side_effect])
  B -->|Yes| C{Stop receipt before deadline?}
  C -->|Yes verified| T1([handoff_to_r650_closure_required])
  C -->|No| D[Enter timeout branch at deadline reached or reached-equal]
  D --> E{Quarantine evidence meets trusted policy?}
  E -->|No or Unknown| T2([quarantine_enforcement_missing_requires_human_review])
  E -->|Yes| F{Late stop arrives after timeout checkpoint?}
  F -->|No| T3([timeout_escalated_pending_human_review])
  F -->|Yes| G[Record late-stop transition and keep timeout history]
  G --> T4([handoff_to_r650_closure_required])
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
| Timeout determinism | Deadline-equal timeout + trusted clock + append-only events | Human queue timestamps often become source of truth | Depends on provider event contract (`unknown/RFI` if undocumented) | Usually implicit and lossy |
| Quarantine evidence quality | Policy-defined method/source/scope + observer confirmation | Ticket updates may lack runtime-bound proof | Provider dependent; often partial (`unknown/RFI`) | Rarely explicit |
| Identity binding (tenant/run/attempt/uid/cancel/revision) | Strict contract and stale/negative conflict persistence | Often weaker unless custom adapter added | Varies by provider identity fields | Frequently coarse |
| Late-receipt risk handling | Preserve timeout history; late receipts add transitions | Can be overwritten by ticket edits | Provider semantics vary | Usually hidden |
| Deadline history audibility | Append-only timeout checkpoint and escalation trace | Process audit depends on manual discipline | Partial and vendor-specific | Weak |
| Unknown routing discipline | Fail-closed to human review | Case-by-case | Contract-dependent | Often fail-open |
| Quarantine control scope clarity | Explicit method/scope/time window in policy | May only capture workflow status | Contract-dependent (`unknown/RFI`) | Usually absent |
| Adapter implementation burden | Medium-high | Medium | Medium | Low |
| Cross-provider portability | Medium with normalized contract | Medium | Medium-low | Low |
| Human queue pressure | Medium, measurable | Medium-high | Medium | Low (but risky) |
| False-safe resistance | High under strict policy gates | Medium | Medium/unknown | Low |
| Compliance defensibility | High with immutable timeline + policy evidence | Medium | Medium/unknown | Low |

`unknown/RFI` means no verified published contract in this artifact.

## 19) Day-0 and day-2 rollout
Day-0:
1. implement attempt-level deadline scheduler;
2. define quarantine evidence schema;
3. wire fail-closed timeout transitions.

Day-2:
1. monitor timeout-branch rates and manual burden;
2. tune deadlines by workload class;
3. retain immutable timeline for timeout-to-closure transitions.

## 20) Two concrete enterprise timeout workflows
1. **Financial close freeze window:** cancellation misses stop proof at deadline during close freeze. Route A records timeout at the exact deadline checkpoint, requires quarantine evidence bound to the same attempt identity, and routes to human review or R650 handoff without rewriting timeout history.
2. **Retail campaign launch window:** browser/CUA workload cancellation times out during peak launch. Late stop receipt can reduce current risk but must remain a new transition on top of timeout history; closure still hands off to R650-equivalent full gates for cleanup/quota/billing.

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
from typing import Callable, Dict, Optional, Set, Tuple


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
    received_at_utc: datetime
    source: str


@dataclass(frozen=True)
class QuarantineReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    enforced: bool
    observed_at_utc: datetime
    received_at_utc: datetime
    method: str
    scope: str
    evidence_source: str


@dataclass(frozen=True)
class AttemptPolicy:
    key: AttemptKey
    max_receipt_age_seconds: int
    max_past_skew_seconds: int
    allowed_quarantine_methods: Tuple[str, ...]


class TimeoutQuarantineEngine:
    def __init__(self, clock: Optional[Callable[[], datetime]] = None) -> None:
        self._clock = clock or (lambda: datetime.now(timezone.utc))
        self.policies: Dict[AttemptKey, AttemptPolicy] = {}
        self.intents: Dict[AttemptKey, CancelIntent] = {}
        self.stop_receipts: Dict[AttemptKey, StopReceipt] = {}
        self.quarantine_receipts: Dict[AttemptKey, QuarantineReceipt] = {}
        self.delivery_records: Dict[Tuple[AttemptKey, str, str], Tuple[int, Tuple[object, ...]]] = {}
        self.blockers: Dict[AttemptKey, Set[str]] = {}
        self.timeout_markers: Dict[AttemptKey, int] = {}
        self.late_stop_markers: Dict[AttemptKey, int] = {}
        self.state_log: list[Tuple[AttemptKey, str]] = []

    @staticmethod
    def _valid_nonempty_str(v: object) -> bool:
        return type(v) is str and bool(v.strip())

    @staticmethod
    def _valid_positive_int(v: object) -> bool:
        return type(v) is int and v > 0

    @staticmethod
    def _valid_aware_datetime(v: object) -> bool:
        return type(v) is datetime and v.tzinfo is not None

    def _trusted_now_utc(self) -> datetime:
        now = self._clock()
        if not self._valid_aware_datetime(now):
            raise RuntimeError("trusted_clock_must_return_aware_datetime")
        return now

    @staticmethod
    def _validate_key(key: object) -> Optional[str]:
        if type(key) is not AttemptKey:
            return "invalid_attempt_identity"
        for field in (key.tenant_id, key.run_id, key.attempt_id, key.resource_uid):
            if not (type(field) is str and field.strip()):
                return "invalid_attempt_identity"
        return None

    def _mark_blocker(self, key: AttemptKey, reason: str) -> None:
        self.blockers.setdefault(key, set()).add(reason)
        self.state_log.append((key, f"blocker:{reason}"))

    def register_policy(self, policy: AttemptPolicy) -> str:
        if self._validate_key(policy.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(policy.max_receipt_age_seconds):
            return "invalid_input_rejected_no_side_effect"
        if type(policy.max_past_skew_seconds) is not int or policy.max_past_skew_seconds < 0:
            return "invalid_input_rejected_no_side_effect"
        if len(policy.allowed_quarantine_methods) == 0:
            return "invalid_input_rejected_no_side_effect"
        if any(not self._valid_nonempty_str(m) for m in policy.allowed_quarantine_methods):
            return "invalid_input_rejected_no_side_effect"
        self.policies[policy.key] = policy
        self.state_log.append((policy.key, "policy_registered"))
        return "policy_registered"

    def submit_intent(self, intent: CancelIntent) -> str:
        if self._validate_key(intent.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(intent.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(intent.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(intent.requested_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(intent.deadline_utc):
            return "invalid_input_rejected_no_side_effect"
        if intent.deadline_utc <= intent.requested_at_utc:
            return "invalid_deadline_window"
        if intent.key not in self.policies:
            self._mark_blocker(intent.key, "trusted_policy_missing")
            return "trusted_attempt_not_registered_requires_human_review"

        known = self.intents.get(intent.key)
        if known is None:
            self.intents[intent.key] = intent
            self.state_log.append((intent.key, "cancel_requested"))
            return "cancel_requested_recorded"

        if known.revision_seq == intent.revision_seq:
            if (
                known.cancel_request_id == intent.cancel_request_id
                and known.requested_at_utc == intent.requested_at_utc
                and known.deadline_utc == intent.deadline_utc
            ):
                return "duplicate_cancel_intent_replay_ignored"
            self._mark_blocker(intent.key, "cancel_identity_conflict")
            return "cancel_identity_conflict_requires_human_review"

        if intent.revision_seq < known.revision_seq:
            self._mark_blocker(intent.key, "stale_cancel_intent_replay")
            return "stale_or_mismatched_revision_requires_human_review"

        if intent.cancel_request_id != known.cancel_request_id:
            self._mark_blocker(intent.key, "cancel_identity_conflict")
            return "cancel_identity_conflict_requires_human_review"

        self.intents[intent.key] = intent
        self.stop_receipts.pop(intent.key, None)
        self.quarantine_receipts.pop(intent.key, None)
        for d in [k for k in self.delivery_records if k[0] == intent.key]:
            self.delivery_records.pop(d, None)
        self.state_log.append((intent.key, "cancel_revision_advanced"))
        return "cancel_revision_advanced_requires_new_receipts"

    def _check_intent_binding(
        self,
        key: AttemptKey,
        cancel_request_id: str,
        revision_seq: int,
        missing_state: str,
    ) -> Tuple[Optional[str], Optional[CancelIntent], Optional[AttemptPolicy]]:
        intent = self.intents.get(key)
        if intent is None:
            return missing_state, None, None
        policy = self.policies.get(key)
        if policy is None:
            self._mark_blocker(key, "trusted_policy_missing")
            return "trusted_attempt_not_registered_requires_human_review", None, None
        if cancel_request_id != intent.cancel_request_id:
            self._mark_blocker(key, "cancel_identity_conflict")
            return "cancel_identity_conflict_requires_human_review", None, None
        if revision_seq != intent.revision_seq:
            self._mark_blocker(key, "stale_or_mismatched_revision")
            return "stale_or_mismatched_revision_requires_human_review", None, None
        return None, intent, policy

    def _check_time_window(
        self,
        key: AttemptKey,
        observed_at_utc: datetime,
        received_at_utc: datetime,
        intent: CancelIntent,
        policy: AttemptPolicy,
    ) -> Optional[str]:
        trusted_now = self._trusted_now_utc()
        if received_at_utc > trusted_now:
            self._mark_blocker(key, "receipt_time_not_arrived")
            return "receipt_time_not_arrived_requires_human_review"
        if observed_at_utc > received_at_utc:
            self._mark_blocker(key, "receipt_observed_after_received")
            return "receipt_time_order_invalid_requires_human_review"
        if (
            observed_at_utc < intent.requested_at_utc - timedelta(seconds=policy.max_past_skew_seconds)
            or observed_at_utc > intent.requested_at_utc + timedelta(seconds=policy.max_receipt_age_seconds)
            or received_at_utc > intent.requested_at_utc + timedelta(seconds=policy.max_receipt_age_seconds)
        ):
            self._mark_blocker(key, "receipt_time_out_of_policy_window")
            return "receipt_time_out_of_policy_window_requires_human_review"
        return None

    def _check_delivery_conflict(
        self,
        key: AttemptKey,
        phase: str,
        delivery_event_id: str,
        revision_seq: int,
        semantic_fingerprint: Tuple[object, ...],
    ) -> Optional[str]:
        dkey = (key, phase, delivery_event_id)
        known = self.delivery_records.get(dkey)
        if known is None:
            self.delivery_records[dkey] = (revision_seq, semantic_fingerprint)
            return None
        if known == (revision_seq, semantic_fingerprint):
            return f"duplicate_{phase}_delivery_replay_ignored"
        self._mark_blocker(key, f"{phase}_delivery_identity_conflict")
        return "delivery_identity_conflict_requires_human_review"

    def submit_stop(self, receipt: StopReceipt) -> str:
        if self._validate_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.stopped) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc) or not self._valid_aware_datetime(receipt.received_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.source):
            return "invalid_input_rejected_no_side_effect"

        err, intent, policy = self._check_intent_binding(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            "timeout_escalated_pending_human_review",
        )
        if err:
            return err
        assert intent is not None and policy is not None
        t_err = self._check_time_window(receipt.key, receipt.observed_at_utc, receipt.received_at_utc, intent, policy)
        if t_err:
            return t_err
        d_err = self._check_delivery_conflict(
            receipt.key,
            "stop",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.stopped, receipt.observed_at_utc.isoformat(), receipt.received_at_utc.isoformat(), receipt.source),
        )
        if d_err:
            return d_err
        if not receipt.stopped:
            self._mark_blocker(receipt.key, "stop_negative")
            return "stop_not_confirmed_requires_human_review"

        self.stop_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "stop_receipt_recorded"))
        return "stop_receipt_recorded"

    def submit_quarantine(self, receipt: QuarantineReceipt) -> str:
        if self._validate_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.enforced) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc) or not self._valid_aware_datetime(receipt.received_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.method):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.scope):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.evidence_source):
            return "invalid_input_rejected_no_side_effect"

        err, intent, policy = self._check_intent_binding(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            "quarantine_enforcement_missing_requires_human_review",
        )
        if err:
            return err
        assert intent is not None and policy is not None
        t_err = self._check_time_window(receipt.key, receipt.observed_at_utc, receipt.received_at_utc, intent, policy)
        if t_err:
            return t_err
        d_err = self._check_delivery_conflict(
            receipt.key,
            "quarantine",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.enforced, receipt.method, receipt.scope, receipt.evidence_source, receipt.observed_at_utc.isoformat(), receipt.received_at_utc.isoformat()),
        )
        if d_err:
            return d_err
        if receipt.method not in policy.allowed_quarantine_methods:
            self._mark_blocker(receipt.key, "quarantine_method_unknown")
            return "quarantine_method_unknown_requires_human_review"
        if not receipt.enforced:
            self._mark_blocker(receipt.key, "quarantine_negative")
            return "quarantine_enforcement_missing_requires_human_review"
        self.quarantine_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "quarantine_receipt_recorded"))
        return "quarantine_receipt_recorded"

    def evaluate_timeout(self, key: AttemptKey) -> str:
        if self._validate_key(key):
            return "invalid_input_rejected_no_side_effect"
        intent = self.intents.get(key)
        if intent is None:
            return "timeout_escalated_pending_human_review"
        now_utc = self._trusted_now_utc()
        stop = self.stop_receipts.get(key)
        quarantine = self.quarantine_receipts.get(key)

        if now_utc < intent.deadline_utc:
            return "waiting_stop_proof_before_deadline"
        if self.timeout_markers.get(key) != intent.revision_seq:
            self.timeout_markers[key] = intent.revision_seq
            self.state_log.append((key, "timeout_deadline_reached"))
        if quarantine is None or not quarantine.enforced:
            self._mark_blocker(key, "quarantine_missing_after_timeout")
            return "quarantine_enforcement_missing_requires_human_review"
        if stop is None or not stop.stopped:
            return "timeout_escalated_pending_human_review"
        if stop.observed_at_utc <= intent.deadline_utc and self.late_stop_markers.get(key) != intent.revision_seq:
            self.late_stop_markers[key] = intent.revision_seq
            self.state_log.append((key, "late_stop_observed_before_deadline_after_timeout"))
        return "timeout_escalated_pending_human_review"

    def finalize(self, key: AttemptKey) -> str:
        if self._validate_key(key):
            return "invalid_input_rejected_no_side_effect"
        if self.blockers.get(key):
            return "manual_review_required_before_closure"
        intent = self.intents.get(key)
        stop = self.stop_receipts.get(key)
        quarantine = self.quarantine_receipts.get(key)
        if intent is None:
            return "timeout_escalated_pending_human_review"
        if stop is None or not stop.stopped:
            return "quarantine_enforcement_missing_requires_human_review"
        if quarantine is None or not quarantine.enforced:
            return "quarantine_enforcement_missing_requires_human_review"
        return "handoff_to_r650_closure_required"


if __name__ == "__main__":
    utc = timezone.utc
    now = datetime(2026, 12, 23, 2, 0, tzinfo=utc)
    clock_now = {"value": now + timedelta(minutes=30)}
    engine = TimeoutQuarantineEngine(clock=lambda: clock_now["value"])

    key_a1 = AttemptKey("tenant-a", "run-200", "attempt-1", "uid-aaa")
    key_a2 = AttemptKey("tenant-a", "run-200", "attempt-2", "uid-bbb")
    assert engine.register_policy(AttemptPolicy(key_a1, 3600, 0, ("network_policy_enforced", "sandbox_access_revoked", "credential_scope_revoked"))) == "policy_registered"
    assert engine.register_policy(AttemptPolicy(key_a2, 3600, 0, ("network_policy_enforced", "sandbox_access_revoked", "credential_scope_revoked"))) == "policy_registered"

    # bad shape must not produce side effects
    bad_before = len(engine.state_log)
    bad_intent = CancelIntent(None, "cancel-1", 1, now, now + timedelta(minutes=5))  # type: ignore[arg-type]
    assert engine.submit_intent(bad_intent) == "invalid_input_rejected_no_side_effect"
    assert len(engine.state_log) == bad_before

    intent_a1_rev10 = CancelIntent(key_a1, "cancel-1", 10, now, now + timedelta(minutes=5))
    assert engine.submit_intent(intent_a1_rev10) == "cancel_requested_recorded"

    stale_stop = StopReceipt(key_a1, "cancel-1", 1, "delivery-stop-stale", True, now + timedelta(minutes=1), now + timedelta(minutes=1), "runtime_probe")
    assert engine.submit_stop(stale_stop) == "stale_or_mismatched_revision_requires_human_review"

    changed_same_rev = CancelIntent(key_a1, "cancel-1", 10, now + timedelta(seconds=1), now + timedelta(minutes=5, seconds=1))
    assert engine.submit_intent(changed_same_rev) == "cancel_identity_conflict_requires_human_review"

    intent_a1_rev11 = CancelIntent(key_a1, "cancel-1", 11, now + timedelta(seconds=1), now + timedelta(minutes=5, seconds=1))
    assert engine.submit_intent(intent_a1_rev11) == "cancel_revision_advanced_requires_new_receipts"

    # deadline equality is timeout branch, not waiting
    clock_now["value"] = intent_a1_rev11.deadline_utc
    assert engine.evaluate_timeout(key_a1) == "quarantine_enforcement_missing_requires_human_review"

    old_stop = StopReceipt(key_a1, "cancel-1", 11, "delivery-stop-old", True, now - timedelta(days=365), now - timedelta(days=365), "runtime_probe")
    assert engine.submit_stop(old_stop) == "receipt_time_out_of_policy_window_requires_human_review"

    clock_now["value"] = now + timedelta(minutes=2)
    future_stop = StopReceipt(key_a1, "cancel-1", 11, "delivery-stop-future", True, now + timedelta(minutes=2), now + timedelta(minutes=3), "runtime_probe")
    assert engine.submit_stop(future_stop) == "receipt_time_not_arrived_requires_human_review"

    clock_now["value"] = now + timedelta(minutes=4)
    bad_quarantine = QuarantineReceipt(key_a1, "cancel-1", 11, "delivery-quarantine-bad", True, now + timedelta(minutes=4), now + timedelta(minutes=4), "banana", "network_egress_only", "adapter_event")
    assert engine.submit_quarantine(bad_quarantine) == "quarantine_method_unknown_requires_human_review"

    clock_now["value"] = now + timedelta(minutes=6)
    stop_a1 = StopReceipt(key_a1, "cancel-1", 11, "delivery-stop-1", True, now + timedelta(minutes=4), now + timedelta(minutes=6), "runtime_probe")
    assert engine.submit_stop(stop_a1) == "stop_receipt_recorded"

    q_a1 = QuarantineReceipt(key_a1, "cancel-1", 11, "delivery-quarantine-1", True, now + timedelta(minutes=6), now + timedelta(minutes=6), "network_policy_enforced", "namespace_selector", "network_observer")
    assert engine.submit_quarantine(q_a1) == "quarantine_receipt_recorded"

    clock_now["value"] = now + timedelta(minutes=8)
    assert engine.evaluate_timeout(key_a1) == "timeout_escalated_pending_human_review"
    assert engine.finalize(key_a1) == "manual_review_required_before_closure"

    intent_a2 = CancelIntent(key_a2, "cancel-2a", 1, now + timedelta(minutes=1), now + timedelta(minutes=6))
    assert engine.submit_intent(intent_a2) == "cancel_requested_recorded"
    stop_a2 = StopReceipt(key_a2, "cancel-2a", 1, "delivery-stop-2", True, now + timedelta(minutes=2), now + timedelta(minutes=2), "runtime_probe")
    assert engine.submit_stop(stop_a2) == "stop_receipt_recorded"
    quarantine_a2 = QuarantineReceipt(key_a2, "cancel-2a", 1, "delivery-quarantine-2", True, now + timedelta(minutes=2), now + timedelta(minutes=2), "sandbox_access_revoked", "attempt_scope", "sandbox_api")
    assert engine.submit_quarantine(quarantine_a2) == "quarantine_receipt_recorded"
    assert engine.finalize(key_a2) == "handoff_to_r650_closure_required"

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
import re
from typing import Callable, Optional, Protocol


@dataclass(frozen=True)
class QuarantinePolicyRequest:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str
    namespace: str
    network_policy_name: str
    pod_selector_label: str
    reason: str


class NetworkingV1ApiProtocol(Protocol):
    def patch_namespaced_network_policy(
        self,
        name: str,
        namespace: str,
        body: dict,
        field_manager: str = "",
        force: bool = False,
    ) -> object:
        ...


class QuarantineNetworkPolicyTask:
    def __init__(self, client_factory: Optional[Callable[[], NetworkingV1ApiProtocol]] = None) -> None:
        self._client_factory = client_factory or self._default_client_factory
        self._client: Optional[NetworkingV1ApiProtocol] = None

    @staticmethod
    def _default_client_factory() -> NetworkingV1ApiProtocol:
        raise RuntimeError("kubernetes_sdk_binder_not_configured")

    @staticmethod
    def _valid_id(v: object) -> bool:
        return type(v) is str and 1 <= len(v) <= 128 and bool(v.strip())

    @staticmethod
    def _valid_dns_label(v: object) -> bool:
        if type(v) is not str:
            return False
        return len(v) <= 63 and re.fullmatch(r"[a-z0-9]([-a-z0-9]*[a-z0-9])?", v) is not None

    @staticmethod
    def _valid_dns_subdomain(v: object) -> bool:
        if type(v) is not str:
            return False
        if len(v) > 253:
            return False
        label = r"[a-z0-9]([-a-z0-9]*[a-z0-9])?"
        return re.fullmatch(rf"{label}(\.{label})*", v) is not None

    def _validate(self, i: QuarantinePolicyRequest) -> Optional[str]:
        for field in (i.tenant_id, i.run_id, i.attempt_id, i.resource_uid):
            if not self._valid_id(field):
                return "invalid_identity_field"
        if not self._valid_dns_label(i.namespace):
            return "invalid_namespace"
        if not self._valid_dns_subdomain(i.network_policy_name):
            return "invalid_network_policy_name"
        if not self._valid_dns_label(i.pod_selector_label):
            return "invalid_pod_selector_label"
        if type(i.reason) is not str or len(i.reason.strip()) == 0:
            return "invalid_reason"
        return None

    def _client_bound(self) -> NetworkingV1ApiProtocol:
        if self._client is None:
            self._client = self._client_factory()
        return self._client

    def execute(self, i: QuarantinePolicyRequest) -> str:
        err = self._validate(i)
        if err:
            return err

        body = {
            "apiVersion": "networking.k8s.io/v1",
            "kind": "NetworkPolicy",
            "metadata": {"name": i.network_policy_name, "namespace": i.namespace},
            "spec": {
                "podSelector": {"matchLabels": {"app": i.pod_selector_label}},
                "policyTypes": ["Ingress", "Egress"],
                "ingress": [],
                "egress": [],
            },
        }

        try:
            response = self._client_bound().patch_namespaced_network_policy(
                name=i.network_policy_name,
                namespace=i.namespace,
                body=body,
                field_manager="agent-timeout-quarantine",
                force=False,
            )
        except RuntimeError as ex:
            if str(ex) == "kubernetes_sdk_binder_not_configured":
                return "sdk_binder_not_configured"
            raise
        except Exception:
            return "quarantine_request_failed"

        if response is None:
            return "quarantine_request_failed"
        return "quarantine_request_submitted_requires_observer_proof"


if __name__ == "__main__":
    binder_calls = {"count": 0}
    sent_payloads: list[dict] = []

    class SdkLikeV1NetworkPolicy:
        pass

    class FakeNetworkingV1Api:
        def __init__(self, sink: list[dict]) -> None:
            self.sink = sink

        def patch_namespaced_network_policy(
            self,
            name: str,
            namespace: str,
            body: dict,
            field_manager: str = "",
            force: bool = False,
        ) -> object:
            self.sink.append(
                {
                    "name": name,
                    "namespace": namespace,
                    "body": body,
                    "field_manager": field_manager,
                    "force": force,
                }
            )
            return SdkLikeV1NetworkPolicy()

    def factory_spy() -> NetworkingV1ApiProtocol:
        binder_calls["count"] += 1
        return FakeNetworkingV1Api(sent_payloads)

    task = QuarantineNetworkPolicyTask(client_factory=factory_spy)

    bad_ns = QuarantinePolicyRequest("t", "run", "attempt", "uid", "UPPER", "np-1", "app", "timeout")
    assert task.execute(bad_ns) == "invalid_namespace"
    assert binder_calls["count"] == 0

    bad_name = QuarantinePolicyRequest("t", "run", "attempt", "uid", "ns", "a" * 254, "app", "timeout")
    assert task.execute(bad_name) == "invalid_network_policy_name"
    assert binder_calls["count"] == 0

    ok_128 = QuarantinePolicyRequest("t", "r", "a", "u" * 128, "ns", "np-quarantine-1", "worker", "timeout quarantine")
    assert task.execute(ok_128) == "quarantine_request_submitted_requires_observer_proof"
    assert binder_calls["count"] == 1
    assert sent_payloads[-1]["name"] == "np-quarantine-1"

    bad_129 = QuarantinePolicyRequest("t", "r", "a", "u" * 129, "ns", "np-2", "worker", "timeout quarantine")
    assert task.execute(bad_129) == "invalid_identity_field"
    assert binder_calls["count"] == 1

    default_task = QuarantineNetworkPolicyTask()
    assert default_task.execute(QuarantinePolicyRequest("t", "r", "a", "uid-x", "ns", "np-3", "worker", "timeout")) == "sdk_binder_not_configured"
```

## 25) Source and authority notes
- Kubernetes NetworkPolicy concepts and behavior boundaries: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- Kubernetes object names and IDs: https://kubernetes.io/docs/concepts/overview/working-with-objects/names/
- Kubernetes labels and selectors semantics: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/
- AKS network policy options and support scope: https://learn.microsoft.com/en-us/azure/aks/use-network-policies
- Azure Container Apps Dynamic Sessions: https://learn.microsoft.com/en-us/azure/container-apps/sessions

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
