# Enterprise contact-center post-call compliance QA and evidence-based review/appeal orchestration selection FAQ: Route A (Azure Speech + Foundry candidate discovery + versioned rubric + Durable/Logic Apps human review + controlled evidence store, recommended) vs Route B (Observe.AI / Cresta) vs Route C (self-hosted Whisper + rules engine + review workbench) vs Route D (keyword hit + sampled spreadsheet anti-pattern)

## 1) Executive summary
- If your objective is **post-call compliance QA with auditable evidence and appeal updates** (not real-time coaching), Route A is the recommended baseline:
  - Azure Speech for transcript + speaker timestamps;
  - Foundry for candidate findings only, never final adjudication;
  - Durable/Logic Apps for human review and appeal orchestration;
  - strict evidence binding to transcript/rubric versions with conflict/expiry blocking.
- Route B (Observe.AI / Cresta) can be attractive for speed-to-value, but deeper capability and pricing stay `unknown/RFI` in this document.
- Route C fits teams with strong platform engineering ownership and long-term maintenance capacity.
- Route D should remain temporary fallback only.

## 2) Scope boundary vs existing topics
- New decision problem here: **post-call QA adjudication evidence + appeal workflow orchestration**.
- Explicitly not a duplicate of:
  - `#355` acoustic-noise evaluation;
  - `#411` real-time whisper coach;
  - `#454` recording archive RAG;
  - `#620` retrieval governance.
- This is not a benchmark report; no model scorecard carousel is introduced.

## 3) Problem statement and non-goals
- Goals:
  1. Verify mandatory disclosure and forbidden-pattern compliance.
  2. Persist quote/span evidence with transcript version anchors.
  3. Allow follow-up appeal updates without being swallowed by coarse deduplication.
- Non-goals:
  - no automated HR liability determination;
  - no automated penalty execution;
  - no real customer data or production side effects.

## 4) Control-plane vs data-plane boundaries
- Control plane:
  - rubric versions, thresholds, critical-item registry;
  - review roles, appeal routing, SLA and policy.
- Data plane:
  - de-identified transcript fragments and speaker timestamps;
  - candidate findings, reviewer outcomes, and evidence spans.
- Governance rule:
  - model output is a candidate signal, not authoritative judgment.

## 5) 12-dimension route matrix
| Dimension | Route A (Speech+Foundry+Durable) | Route B (Observe.AI/Cresta) | Route C (Self-hosted Whisper+Rules) | Route D (Keyword+Spreadsheet) |
|---|---|---|---|---|
| 1. Governable finding quality | High | Medium (`unknown` details) | Medium | Low |
| 2. Evidence span traceability | High | Medium (`unknown`) | Medium | Low |
| 3. Rubric version binding | High | Medium (`unknown`) | Medium | Low |
| 4. Critical override over average score | High | Medium (`unknown`) | Medium | Low |
| 5. Appeal-update orchestration | High | Medium (`unknown`) | Medium | Low |
| 6. Audit readability | High | Medium | Medium | Low |
| 7. Adoption speed | Medium | High | Low-Medium | High |
| 8. Long-term controllability | High | Medium | High | Low |
| 9. Ops complexity | Medium | Low-Medium | High | Low |
| 10. Customization depth | High | Medium | High | Low |
| 11. Cost transparency | Medium | Low (pricing `unknown`) | Medium | High (but high risk) |
| 12. Compliance robustness | High | Medium (`unknown`) | Medium | Low |

## 6) Conditional fit guidance
- Pick Route A when:
  - you already run Azure governance and identity controls;
  - you need evidence-grade review and appeal orchestration;
  - you accept model-as-candidate, human-as-authority.
- Pick Route B when:
  - platform acceleration is primary;
  - RFI can close capability/pricing uncertainty.
- Pick Route C when:
  - you can sustain model/rule/platform evolution in-house.
- Avoid Route D as a production compliance backbone.

## 7) Core risk controls
1. Transcript reliability drift must be monitored.
2. Low speaker-attribution confidence must map to `unknown`.
3. quote/span to transcript-version mismatch must block adjudication.
4. Missing required rubric item must never be treated as pass.
5. Critical findings cannot be averaged away.

## 8) Route A production decomposition
- Ingestion: transcript and diarization batch pipelines.
- Discovery: Foundry produces candidate findings only.
- Orchestration: Durable/Logic Apps drive human-review and appeal queues.
- Evidence store: immutable or governed evidence package.
- Governance: version conflict, expiry blocking, role-based approval.

## 9) Competitive information boundaries
- Observe.AI and Cresta homepage-level positioning is readable.
- Deep feature parity and pricing are kept `unknown/RFI`.
- No fabricated ranking from unavailable data.

## 10) Mermaid: layered architecture
```mermaid
flowchart LR
  subgraph CP[Control Plane]
    R[Rubric Registry vN]
    P[Policy and Threshold]
    H[Human Reviewer Roles]
  end

  subgraph DP[Data Plane]
    A[Speech Transcript + Diarization]
    F[Foundry Candidate Discovery]
    O[Durable/Logic Apps Orchestration]
    E[Evidence Store]
    C[Case/Ticket Ledger]
  end

  A --> F
  F --> O
  O --> E
  O --> C
  R --> O
  P --> O
  H --> O
```

## 11) Mermaid: workflow with explicit unknown and appeal states
```mermaid
flowchart TD
  A[Event received] --> B[Validate transcript/rubric version]
  B -->|Conflict or expired| T1([Terminal: blocked_version_conflict])
  B -->|Pass| C[Check required rubric items]
  C -->|Missing| U1([unknown_requires_human_review])
  C -->|Complete| D[Check speaker-attribution confidence]
  D -->|Low| U2([unknown_speaker_attribution])
  D -->|Normal| E[Check quote/span against transcript version]
  E -->|Mismatch| U3([unknown_evidence_span_mismatch])
  E -->|Match| F{Any critical item flagged?}
  F -->|Yes| R1([critical_candidate_requires_human_review])
  F -->|No| G[Compute non-critical average score]
  G -->|Below threshold| R2([noncritical_candidate_requires_human_review])
  G -->|Above threshold| R3([compliant_candidate_pending_human_review])
  R1 --> H[Human review / appeal]
  R2 --> H
  R3 --> H
  H --> I[Appeal update event]
  I --> J([appeal_update_pending_human_review])
```

## 12) Quantitative Q&A #1: monthly review-hour reduction
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| CallsPerMonth | 42,000 | calls/month | synthetic |
| ManualReviewMinutesBaseline | 6.5 | min/call | synthetic |
| ManualReviewMinutesWithRouteA | 4.2 | min/call | synthetic |
- Formula:
  - `SavedHours = CallsPerMonth * (Baseline - RouteA) / 60`

## 13) Quantitative Q&A #2: critical-miss budget
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| CriticalClauseRecallTarget | 0.985 | ratio | synthetic |
| AllowedCriticalMissPerMonth | 35 | misses/month | synthetic |
| CallsPerMonth | 42,000 | calls/month | synthetic |
- Formula:
  - `MaxCriticalMissRate = AllowedCriticalMissPerMonth / CallsPerMonth`

## 14) Quantitative Q&A #3: unknown-case staffing
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| UnknownRate | 0.08 | ratio | synthetic |
| CallsPerMonth | 42,000 | calls/month | synthetic |
| AnalystCasesPerHour | 5.5 | cases/hour | synthetic |
| MonthlyWorkHoursPerAnalyst | 132 | hours/month | synthetic |
- Formula:
  - `UnknownCases = CallsPerMonth * UnknownRate`
  - `RequiredAnalysts = ceil(UnknownCases / AnalystCasesPerHour / MonthlyWorkHoursPerAnalyst)`

## 15) Quantitative Q&A #4: appeal handling capacity
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| AppealRate | 0.12 | ratio | synthetic |
| UnknownCases | 3,360 | cases/month | synthetic derived |
| AppealHandleMinutes | 11 | min/case | synthetic |
- Formula:
  - `AppealHours = UnknownCases * AppealRate * AppealHandleMinutes / 60`

## 16) Quantitative Q&A #5: evidence recheck workload
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| EvidenceMismatchRate | 0.015 | ratio | synthetic |
| CallsPerMonth | 42,000 | calls/month | synthetic |
| RecheckMinutes | 9 | min/case | synthetic |
- Formula:
  - `EvidenceRecheckHours = CallsPerMonth * EvidenceMismatchRate * RecheckMinutes / 60`

## 17) Three-year TCO planning placeholders
| Line item (independent synthetic placeholder) | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| Platform/runtime placeholder | 420,000 | `unknown` | 260,000 | 90,000 |
| Integration engineering placeholder | 360,000 | 220,000 | 610,000 | 120,000 |
| Ops/rule-evolution placeholder | 390,000 | 280,000 | 680,000 | 430,000 |
| Rework and correction placeholder | 210,000 | 240,000 | 310,000 | 760,000 |
| **3-year total** | **1,380,000** | **`unknown`** | **1,860,000** | **1,400,000** |
- Disclosure:
  - Route B remains `unknown` until contract-grade decomposition is available.
  - Placeholder economics are planning aids, not price commitments.

## 18) ROI boundary note
- Planning placeholders are not production telemetry.
- Candidate scores are not legal/HR enforcement decisions.
- Do not conflate synthetic scenarios with vendor commitments.

## 19) Business scenario A: insurance mandatory disclosure QA
- Need to verify mandatory statements at required call moments.
- Low speaker confidence or span mismatch routes to `unknown`.

## 20) Business scenario B: retail refund and complaint QA
- Need policy-consistent refund guidance and escalation traceability.
- Critical findings dominate average score when both exist.

## 21) Day-0 checklist
1. Define required and critical rubric items.
2. Bind transcript/rubric version contracts.
3. Define unknown-routing criteria.
4. Define human-review SLA and escalation policy.
5. Define appeal event identity model.
6. Define minimum evidence package fields.
7. Publish “model as candidate only” governance statement.
8. Rehearse critical-override behavior.

## 22) Day-2 operations checklist
1. Weekly unknown-rate trend review.
2. Weekly critical-candidate precision review.
3. Monthly evidence-span mismatch analysis.
4. Monthly appeal feedback consistency review.
5. Quarterly rubric-version replay on holdout sets.
6. Shadow verification before API/model upgrades.
7. Track `unknown -> reviewed` cycle time.
8. Validate audit-field completeness.

## 23) Offline bounded demo (unknown/critical/appeal/idempotency)
```python
from dataclasses import dataclass
from datetime import datetime, timedelta
from decimal import Decimal, ROUND_CEILING
from typing import Literal

ALLOWED_PHASES = {"initial", "appeal"}

@dataclass(frozen=True)
class ReviewPlan:
    tenant_id: str
    case_id: str
    rubric_version: str
    transcript_version: str
    required_items: tuple[str, ...]
    critical_items: tuple[str, ...]
    pass_threshold: Decimal
    approved_human: bool
    expires_at: datetime

@dataclass(frozen=True)
class QAEvent:
    tenant_id: str
    case_id: str
    event_id: str
    phase: Literal["initial", "appeal"]
    rubric_version: str
    transcript_version: str
    scores: dict[str, Decimal]
    evidence_spans: dict[str, tuple[int, int, str]]
    critical_flags: set[str]
    speaker_confidence: Decimal

class QAEngine:
    def __init__(self) -> None:
        self.plans: dict[tuple[str, str], ReviewPlan] = {}
        self.seen_events: set[tuple[str, str, str, str]] = set()
        self.tickets: dict[tuple[str, str], str] = {}
        self.case_status: dict[tuple[str, str], str] = {}
        self.ticket_seq = 0

    @staticmethod
    def _case_key(tenant_id: str, case_id: str) -> tuple[str, str]:
        return (tenant_id, case_id)

    def register_plan(self, plan: ReviewPlan) -> None:
        if not isinstance(plan.approved_human, bool):
            raise ValueError("invalid_approved_human_type")
        key = self._case_key(plan.tenant_id, plan.case_id)
        if key in self.plans and self.plans[key] != plan:
            raise ValueError("conflicting_plan_update_requires_manual_review")
        self.plans[key] = plan

    def _upsert_ticket(self, key: tuple[str, str]) -> str:
        if key not in self.tickets:
            self.ticket_seq += 1
            self.tickets[key] = f"T-{self.ticket_seq:04d}"
        return self.tickets[key]

    @staticmethod
    def _evidence_valid(e: QAEvent, required_items: tuple[str, ...]) -> bool:
        for item in required_items:
            span = e.evidence_spans.get(item)
            if span is None:
                return False
            s, t, quote = span
            if not (isinstance(s, int) and isinstance(t, int) and s >= 0 and t > s and isinstance(quote, str) and quote.strip()):
                return False
        return True

    def process(self, e: QAEvent, now: datetime) -> str:
        if e.phase not in ALLOWED_PHASES:
            return "invalid_phase"
        key = self._case_key(e.tenant_id, e.case_id)
        plan = self.plans.get(key)
        if plan is None or not plan.approved_human:
            return "blocked_unapproved_plan"
        if now >= plan.expires_at:
            return "blocked_expired_plan"
        if e.rubric_version != plan.rubric_version or e.transcript_version != plan.transcript_version:
            return "blocked_version_conflict"

        event_key = (e.tenant_id, e.case_id, e.event_id, e.phase)
        if event_key in self.seen_events:
            return "duplicate_event_replay_ignored"
        self.seen_events.add(event_key)

        missing = [i for i in plan.required_items if i not in e.scores]
        if missing:
            self._upsert_ticket(key)
            self.case_status[key] = "unknown_missing_required_item"
            return "unknown_missing_required_item"
        if e.speaker_confidence < Decimal("0.80"):
            self._upsert_ticket(key)
            self.case_status[key] = "unknown_speaker_attribution"
            return "unknown_speaker_attribution"
        if not self._evidence_valid(e, plan.required_items):
            self._upsert_ticket(key)
            self.case_status[key] = "unknown_evidence_span_mismatch"
            return "unknown_evidence_span_mismatch"

        critical_hit = any(item in e.critical_flags for item in plan.critical_items)
        avg = sum(e.scores.values()) / Decimal(len(e.scores))
        if critical_hit:
            result = "critical_candidate_requires_human_review"
        elif avg < plan.pass_threshold:
            result = "noncritical_candidate_requires_human_review"
        else:
            result = "compliant_candidate_pending_human_review"

        if e.phase == "appeal" and result in {"noncritical_candidate_requires_human_review", "compliant_candidate_pending_human_review"}:
            result = "appeal_update_pending_human_review"

        self._upsert_ticket(key)
        self.case_status[key] = result
        return result

if __name__ == "__main__":
    now = datetime(2026, 12, 22, 3, 30, 0)
    engine = QAEngine()
    plan = ReviewPlan("t1", "C-100", "rubric-v3", "tx-v8", ("disclosure", "refund_policy"), ("disclosure",), Decimal("0.82"), True, now + timedelta(hours=12))
    engine.register_plan(plan)

    normal = QAEvent("t1", "C-100", "e1", "initial", "rubric-v3", "tx-v8",
                     {"disclosure": Decimal("0.88"), "refund_policy": Decimal("0.84")},
                     {"disclosure": (10, 28, "mandatory disclosure"), "refund_policy": (40, 66, "refund policy")},
                     set(), Decimal("0.93"))
    assert engine.process(normal, now) == "compliant_candidate_pending_human_review"

    critical_high_avg = QAEvent("t1", "C-101", "e1", "initial", "rubric-v3", "tx-v8",
                                {"disclosure": Decimal("0.99"), "refund_policy": Decimal("0.95")},
                                {"disclosure": (10, 20, "span"), "refund_policy": (30, 44, "span")},
                                {"disclosure"}, Decimal("0.95"))
    engine.register_plan(ReviewPlan("t1", "C-101", "rubric-v3", "tx-v8", ("disclosure", "refund_policy"), ("disclosure",), Decimal("0.82"), True, now + timedelta(hours=12)))
    assert engine.process(critical_high_avg, now) == "critical_candidate_requires_human_review"

    missing_required = QAEvent("t1", "C-102", "e1", "initial", "rubric-v3", "tx-v8",
                               {"disclosure": Decimal("0.91")}, {"disclosure": (1, 8, "span")},
                               set(), Decimal("0.90"))
    engine.register_plan(ReviewPlan("t1", "C-102", "rubric-v3", "tx-v8", ("disclosure", "refund_policy"), ("disclosure",), Decimal("0.82"), True, now + timedelta(hours=12)))
    assert engine.process(missing_required, now) == "unknown_missing_required_item"

    bad_evidence = QAEvent("t1", "C-103", "e1", "initial", "rubric-v3", "tx-v8",
                           {"disclosure": Decimal("0.90"), "refund_policy": Decimal("0.90")},
                           {"disclosure": (1, 8, "ok"), "refund_policy": (50, 40, "reverse")},
                           set(), Decimal("0.95"))
    engine.register_plan(ReviewPlan("t1", "C-103", "rubric-v3", "tx-v8", ("disclosure", "refund_policy"), ("disclosure",), Decimal("0.82"), True, now + timedelta(hours=12)))
    assert engine.process(bad_evidence, now) == "unknown_evidence_span_mismatch"

    ticket_count_before = len(engine.tickets)
    assert engine.process(missing_required, now) == "duplicate_event_replay_ignored"
    assert len(engine.tickets) == ticket_count_before

    appeal = QAEvent("t1", "C-102", "e2", "appeal", "rubric-v3", "tx-v8",
                     {"disclosure": Decimal("0.90"), "refund_policy": Decimal("0.87")},
                     {"disclosure": (1, 8, "span"), "refund_policy": (12, 20, "span")},
                     set(), Decimal("0.92"))
    assert engine.process(appeal, now) == "appeal_update_pending_human_review"
    assert len(engine.tickets) == ticket_count_before

    calls = Decimal("42000")
    saved_hours = calls * (Decimal("6.5") - Decimal("4.2")) / Decimal("60")
    max_critical_miss_rate = Decimal("35") / calls
    unknown_cases = calls * Decimal("0.08")
    required_analysts = (unknown_cases / Decimal("5.5") / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)
    appeal_hours = unknown_cases * Decimal("0.12") * Decimal("11") / Decimal("60")
    evidence_recheck_hours = calls * Decimal("0.015") * Decimal("9") / Decimal("60")

    assert saved_hours == Decimal("1610")
    assert str(max_critical_miss_rate).startswith("0.000833")
    assert unknown_cases == Decimal("3360")
    assert int(required_analysts) == 5
    assert appeal_hours == Decimal("739.2")
    assert evidence_recheck_hours == Decimal("94.5")
```

## 24) SDK reference block (real binder + mock boundary)
```python
from dataclasses import dataclass
import json
from typing import Any, Protocol
from typing import Literal

@dataclass(frozen=True)
class QAReviewTask:
    tenant_id: str
    case_id: str
    event_id: str
    phase: Literal["initial", "appeal"]
    payload_json: str

class MessageFactory(Protocol):
    def __call__(self, *, body: str, message_id: str, session_id: str, application_properties: dict[str, str]) -> Any: ...

def bind_servicebus_message() -> MessageFactory:
    from azure.servicebus import ServiceBusMessage
    return ServiceBusMessage  # type: ignore[return-value]

def _stable_id(parts: list[str], label: str) -> str:
    value = json.dumps(parts, ensure_ascii=True, separators=(",", ":"))
    if len(value) > 128:
        raise ValueError(f"{label}_too_long")
    return value

def build_review_message(task: QAReviewTask, message_factory: MessageFactory | None = None) -> Any:
    message_factory = message_factory or bind_servicebus_message()
    message_id = _stable_id([task.tenant_id, task.case_id, task.event_id, task.phase, "qa-v1"], "message_id")
    session_id = _stable_id([task.tenant_id, task.case_id], "session_id")
    return message_factory(
        body=task.payload_json,
        message_id=message_id,
        session_id=session_id,
        application_properties={"workflow_key": json.dumps([task.tenant_id, task.case_id, task.phase], ensure_ascii=True, separators=(",", ":"))},
    )
```
- Note:
  - mock validates message contract only and is not cloud interoperability evidence;
  - including `phase` in message identity prevents appeal updates from being collapsed into initial-review dedup keys.

## 25) Source readability checks (fetched on 2026-12-22)
- Microsoft docs (readable):
  1. Azure Speech batch transcription overview  
     `https://learn.microsoft.com/en-us/azure/ai-services/speech-service/batch-transcription`
  2. Durable Functions overview  
     `https://learn.microsoft.com/en-us/azure/durable-task/durable-functions/durable-functions-overview`
  3. Azure Service Bus duplicate detection  
     `https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection`
- Microsoft docs (not readable at this path now):
  - Foundry evaluate-sdk path returned 404  
    `https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/evaluate-sdk`
- Commercial homepages readable, deep capability/pricing remains `unknown/RFI`:
  - Observe.AI: `https://www.observe.ai/`
  - Cresta: `https://cresta.com/`

## 26) Final recommendation
- For enterprise post-call compliance QA with appealable evidence trails, Route A is the safest default because it separates candidate detection from authoritative judgment, enforces version-bound evidence, and keeps unknown/critical decisions in explicit human-review gates.
