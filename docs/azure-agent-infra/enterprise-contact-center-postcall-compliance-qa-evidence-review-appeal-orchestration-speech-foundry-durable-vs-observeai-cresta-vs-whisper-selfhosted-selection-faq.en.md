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

## 5) 12-dimension route matrix (capability responsibility + evidence boundary; no unsupported scoring)
| Dimension | Route A (Speech+Foundry+Durable) | Route B (Observe.AI/Cresta) | Route C (Self-hosted Whisper+Rules) | Route D (Keyword+Spreadsheet) |
|---|---|---|---|---|
| 1. Candidate-finding governance | This doc shows model-as-candidate and human-as-authority separation | `unknown/RFI` (vendor proof required) | Must build own quality gates and reviewer workflow | Rule hit only, weak context governance |
| 2. Evidence span traceability | Offline demo enforces `quote == transcript_snapshot[span]` | `unknown/RFI` | Must build snapshot/span/slice consistency checks | Commonly unavailable |
| 3. Transcript/rubric version binding | Offline demo enforces version conflict blocking | `unknown/RFI` | Must build own version registry and conflict policy | Commonly unavailable |
| 4. Critical-rule priority | Trusted rubric critical floor; not dependent on model flags | `unknown/RFI` | Must build own critical threshold + tests | Commonly diluted by averaging |
| 5. Appeal-update orchestration | Offline demo supports appeal updates with phase-order gate | `unknown/RFI` | Must build own appeal event model and ordering controls | Mostly manual spreadsheet handoff |
| 6. Audit readability | Append-only status transitions can be logged consistently | `unknown/RFI` | Depends on in-house audit design | Audit fields are often incomplete |
| 7. Delivery speed | Requires platform integration and governance modeling | Usually faster, but detailed capability remains RFI | Depends on internal engineering bandwidth | Fast at first, high rework later |
| 8. Long-term controllability | Governable via owned orchestration and policy layers | Constrained by vendor platform boundary | High control, high maintenance burden | Weak control |
| 9. Ops complexity | Medium (governance + operations in parallel) | `unknown/RFI` | High (rules/model/platform all self-managed) | Low (with higher QA/compliance risk) |
| 10. Customization flexibility | Extensible via process and policy layers | `unknown/RFI` | High (deep customization possible) | Low |
| 11. Cost transparency | Layered accounting possible (platform/orchestration/rework) | Pricing decomposition `unknown/RFI` | Accountable but engineering-heavy | Looks low; rework cost opaque |
| 12. Compliance resilience | Depends on version binding, evidence checks, and human gates | `unknown/RFI` | Depends on strength of internal controls | Fragile |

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

## 11) Mermaid: QA workflow with explicit unknown/blocking and phase-order gate
```mermaid
flowchart TD
  A[Event received] --> B[Validate transcript/rubric version]
  B -->|Conflict or expired| T1([Terminal: blocked_version_conflict])
  B -->|Pass| C[Check phase-order gate]
  C -->|initial overrides appeal| T2([Terminal: blocked_phase_regression_no_override])
  C -->|Pass| D[Validate shape: phase/scores/span/confidence]
  D -->|Fail| T3([Terminal: invalid_input_no_side_effect])
  D -->|Pass| E[Validate authoritative transcript snapshot slice]
  E -->|Mismatch| U1([unknown_evidence_span_mismatch])
  E -->|Match| F[Check speaker-attribution confidence]
  F -->|Low| U2([unknown_speaker_attribution])
  F -->|Normal| G{Any critical score below trusted floor?}
  G -->|Yes| R1([critical_candidate_requires_human_review])
  G -->|No| H1[Compute non-critical average score]
  H1 -->|Below threshold| R2([noncritical_candidate_requires_human_review])
  H1 -->|Above threshold| R3([compliant_candidate_pending_human_review])
  U1 --> HR[Human review responsibility queue]
  U2 --> HR
  R1 --> HR
  R2 --> HR
  R3 --> HR
  HR --> I[Appeal update event]
  I --> J([appeal_update_pending_human_review])
  T3 --> OPS[Schema-remediation responsibility queue]
```
- Orchestration responsibility:
  - `unknown_*` and `*_requires_human_review` must be routed to a human queue;
  - `invalid_input_no_side_effect` should create a remediation ticket, not silent drop.

## 12) Quantitative Q&A #1: monthly review-hour reduction
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| CallsPerMonth | 42,000 | calls/month | synthetic |
| ManualReviewMinutesBaseline | 6.5 | min/call | synthetic |
| ManualReviewMinutesWithRouteA | 4.2 | min/call | synthetic |
- Formula:
  - `SavedHours = CallsPerMonth * (Baseline - RouteA) / 60`
- Result:
  - `SavedHours = 1,610 hours/month`

## 13) Quantitative Q&A #2: critical-item coverage constraints
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| CriticalClauseRecallTarget | 0.985 | ratio | synthetic |
| AllowedCriticalMissPerMonth | 35 | misses/month | synthetic |
| CallsPerMonth | 42,000 | calls/month | synthetic |
| CriticalPositiveCallsPerMonth | 2,400 | calls/month (critical-positive denominator) | synthetic |
- Formula:
  - `MaxCriticalMissRate = AllowedCriticalMissPerMonth / CallsPerMonth`
  - `RecallMissBudgetByPositiveCalls = CriticalPositiveCallsPerMonth * (1 - CriticalClauseRecallTarget)`
- Result and interpretation:
  - `MaxCriticalMissRate = 35 / 42,000 = 0.000833...` (global miss-cap denominator);
  - `RecallMissBudgetByPositiveCalls = 2,400 * (1 - 0.985) = 36` (critical-positive denominator);
  - these are independent thresholds; satisfying both at once requires  
    `Recall >= 1 - 35 / 2,400 = 0.985416666...`, so `98.5%` alone does not satisfy the 35-cap simultaneously.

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
- Result:
  - `UnknownCases = 3,360 cases/month`
  - `RequiredAnalysts = 5 analysts`

## 15) Quantitative Q&A #4: appeal handling capacity
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| AppealRate | 0.12 | ratio | synthetic |
| UnknownCases | 3,360 | cases/month | synthetic derived |
| AppealHandleMinutes | 11 | min/case | synthetic |
- Formula:
  - `AppealHours = UnknownCases * AppealRate * AppealHandleMinutes / 60`
- Result:
  - `AppealHours = 73.92 hours/month`

## 16) Quantitative Q&A #5: evidence recheck workload
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| EvidenceMismatchRate | 0.015 | ratio | synthetic |
| CallsPerMonth | 42,000 | calls/month | synthetic |
| RecheckMinutes | 9 | min/case | synthetic |
- Formula:
  - `EvidenceRecheckHours = CallsPerMonth * EvidenceMismatchRate * RecheckMinutes / 60`
- Result:
  - `EvidenceRecheckHours = 94.5 hours/month`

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
from decimal import Decimal, ROUND_CEILING, InvalidOperation
from typing import Any, Literal

ALLOWED_PHASES = {"initial", "appeal"}
PHASE_ORDER = {"initial": 0, "appeal": 1}

@dataclass(frozen=True)
class ReviewPlan:
    tenant_id: str
    case_id: str
    rubric_version: str
    transcript_version: str
    required_items: tuple[str, ...]
    critical_items: tuple[str, ...]
    pass_threshold: Decimal
    critical_floor: Decimal
    approved_human: bool
    expires_at: datetime
    transcript_snapshot: str
    span_unit: Literal["char_index"]

@dataclass(frozen=True)
class QAEvent:
    tenant_id: str
    case_id: str
    event_id: str
    phase: Any
    rubric_version: str
    transcript_version: str
    scores: Any
    evidence_spans: Any
    speaker_confidence: Any

class QAEngine:
    def __init__(self) -> None:
        self.plans: dict[tuple[str, str], ReviewPlan] = {}
        self.seen_events: set[tuple[str, str, str, str]] = set()
        self.tickets: dict[tuple[str, str], str] = {}
        self.case_status: dict[tuple[str, str], str] = {}
        self.case_phase_status: dict[tuple[str, str], str] = {}
        self.transition_log: list[tuple[str, str, str, str, str]] = []
        self.ticket_seq = 0

    @staticmethod
    def _case_key(tenant_id: str, case_id: str) -> tuple[str, str]:
        return (tenant_id, case_id)

    def register_plan(self, plan: ReviewPlan) -> None:
        if not isinstance(plan.approved_human, bool):
            raise ValueError("invalid_approved_human_type")
        if not isinstance(plan.transcript_snapshot, str) or not plan.transcript_snapshot:
            raise ValueError("invalid_transcript_snapshot")
        if plan.span_unit != "char_index":
            raise ValueError("invalid_span_unit")
        if not set(plan.critical_items).issubset(set(plan.required_items)):
            raise ValueError("critical_not_subset_of_required")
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
    def _is_int_index(value: Any) -> bool:
        return type(value) is int and value >= 0

    @staticmethod
    def _parse_score(value: Any) -> Decimal | None:
        try:
            score = Decimal(str(value))
        except (InvalidOperation, ValueError):
            return None
        if not score.is_finite():
            return None
        if score < Decimal("0") or score > Decimal("1"):
            return None
        return score

    def _validate_payload(
        self, e: QAEvent, plan: ReviewPlan
    ) -> tuple[str, dict[str, Decimal] | None, Decimal | None]:
        if not isinstance(e.phase, str):
            return "invalid_phase_type", None, None
        if e.phase not in ALLOWED_PHASES:
            return "invalid_phase", None, None

        if not isinstance(e.scores, dict):
            return "invalid_scores_shape", None, None
        required_set = set(plan.required_items)
        if set(e.scores.keys()) != required_set:
            return "invalid_score_item_set", None, None

        normalized_scores: dict[str, Decimal] = {}
        for item, raw_score in e.scores.items():
            if not isinstance(item, str) or not item:
                return "invalid_score_item_name", None, None
            score = self._parse_score(raw_score)
            if score is None:
                return "invalid_score_value", None, None
            normalized_scores[item] = score

        if not isinstance(e.evidence_spans, dict):
            return "invalid_evidence_spans_shape", None, None
        if set(e.evidence_spans.keys()) != required_set:
            return "invalid_span_item_set", None, None

        snapshot = plan.transcript_snapshot
        for item in plan.required_items:
            span = e.evidence_spans.get(item)
            if not (isinstance(span, tuple) and len(span) == 3):
                return "invalid_span_shape", None, None
            s, t, quote = span
            if not (self._is_int_index(s) and self._is_int_index(t) and t > s):
                return "invalid_span_index", None, None
            if t > len(snapshot):
                return "invalid_span_out_of_range", None, None
            if not (isinstance(quote, str) and quote.strip()):
                return "invalid_span_quote", None, None
            if snapshot[s:t] != quote:
                return "unknown_evidence_span_mismatch", None, None

        confidence = self._parse_score(e.speaker_confidence)
        if confidence is None:
            return "invalid_speaker_confidence", None, None
        return "", normalized_scores, confidence

    def _record_transition(self, key: tuple[str, str], e: QAEvent, result: str) -> None:
        self._upsert_ticket(key)
        self.case_status[key] = result
        prev_phase = self.case_phase_status.get(key)
        if prev_phase is None or PHASE_ORDER[e.phase] >= PHASE_ORDER[prev_phase]:
            self.case_phase_status[key] = e.phase
        self.transition_log.append((e.tenant_id, e.case_id, e.event_id, e.phase, result))

    def process(self, e: QAEvent, now: datetime) -> str:
        key = self._case_key(e.tenant_id, e.case_id)
        plan = self.plans.get(key)
        if plan is None or not plan.approved_human:
            return "blocked_unapproved_plan"
        if now >= plan.expires_at:
            return "blocked_expired_plan"
        if e.rubric_version != plan.rubric_version or e.transcript_version != plan.transcript_version:
            return "blocked_version_conflict"

        if isinstance(e.phase, str) and e.phase in PHASE_ORDER:
            prev_phase = self.case_phase_status.get(key)
            if prev_phase is not None and PHASE_ORDER[e.phase] < PHASE_ORDER[prev_phase]:
                return "blocked_phase_regression_no_override"

        invalid, scores, confidence = self._validate_payload(e, plan)
        if invalid:
            return invalid

        event_key = (e.tenant_id, e.case_id, e.event_id, e.phase)
        if event_key in self.seen_events:
            return "duplicate_event_replay_ignored"

        if confidence < Decimal("0.80"):
            result = "unknown_speaker_attribution"
        else:
            critical_fail = any(scores[item] < plan.critical_floor for item in plan.critical_items)
            noncritical_items = [i for i in plan.required_items if i not in plan.critical_items]
            avg_noncritical = (
                sum(scores[i] for i in noncritical_items) / Decimal(len(noncritical_items))
                if noncritical_items
                else Decimal("1")
            )
            if critical_fail:
                result = "critical_candidate_requires_human_review"
            elif avg_noncritical < plan.pass_threshold:
                result = "noncritical_candidate_requires_human_review"
            else:
                result = "compliant_candidate_pending_human_review"

        if e.phase == "appeal" and result in {
            "noncritical_candidate_requires_human_review",
            "compliant_candidate_pending_human_review",
        }:
            result = "appeal_update_pending_human_review"

        self.seen_events.add(event_key)
        self._record_transition(key, e, result)
        return result

if __name__ == "__main__":
    now = datetime(2026, 12, 22, 23, 30, 0)
    engine = QAEngine()

    transcript = "Hello customer, mandatory disclosure was stated and refund policy was explained."
    disclosure_q = "mandatory disclosure was stated"
    refund_q = "refund policy was explained"

    def span_of(quote: str) -> tuple[int, int, str]:
        start = transcript.index(quote)
        end = start + len(quote)
        return (start, end, quote)

    def state_size() -> tuple[int, int, int, int]:
        return (len(engine.seen_events), len(engine.tickets), len(engine.case_status), len(engine.transition_log))

    base_plan = ReviewPlan(
        tenant_id="t1",
        case_id="C-100",
        rubric_version="rubric-v3",
        transcript_version="tx-v8",
        required_items=("disclosure", "refund_policy"),
        critical_items=("disclosure",),
        pass_threshold=Decimal("0.82"),
        critical_floor=Decimal("0.95"),
        approved_human=True,
        expires_at=now + timedelta(hours=12),
        transcript_snapshot=transcript,
        span_unit="char_index",
    )
    engine.register_plan(base_plan)
    engine.register_plan(base_plan)  # replaying identical plan does not clear history

    normal = QAEvent(
        "t1",
        "C-100",
        "e1",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.96"), "refund_policy": Decimal("0.84")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.93"),
    )
    assert engine.process(normal, now) == "compliant_candidate_pending_human_review"

    # low critical score cannot be diluted by junk fields; extra items are rejected
    engine.register_plan(
        ReviewPlan(
            "t1",
            "C-101",
            "rubric-v3",
            "tx-v8",
            ("disclosure", "refund_policy"),
            ("disclosure",),
            Decimal("0.82"),
            Decimal("0.95"),
            True,
            now + timedelta(hours=12),
            transcript,
            "char_index",
        )
    )
    bad_extra = QAEvent(
        "t1",
        "C-101",
        "e-extra",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.40"), "refund_policy": Decimal("0.99"), "junk": Decimal("1")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.95"),
    )
    before = state_size()
    assert engine.process(bad_extra, now) == "invalid_score_item_set"
    assert state_size() == before

    critical_low = QAEvent(
        "t1",
        "C-101",
        "e1",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.40"), "refund_policy": Decimal("0.99")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.95"),
    )
    assert engine.process(critical_low, now) == "critical_candidate_requires_human_review"

    # out-of-range span must be blocked and must not fall through to compliant
    engine.register_plan(
        ReviewPlan(
            "t1",
            "C-103",
            "rubric-v3",
            "tx-v8",
            ("disclosure", "refund_policy"),
            ("disclosure",),
            Decimal("0.82"),
            Decimal("0.95"),
            True,
            now + timedelta(hours=12),
            transcript,
            "char_index",
        )
    )
    out_of_range = QAEvent(
        "t1",
        "C-103",
        "e1",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.96"), "refund_policy": Decimal("0.90")},
        {"disclosure": span_of(disclosure_q), "refund_policy": (999999, 1000000, "nonexistent")},
        Decimal("0.95"),
    )
    before = state_size()
    assert engine.process(out_of_range, now) == "invalid_span_out_of_range"
    assert state_size() == before

    mismatch_quote = QAEvent(
        "t1",
        "C-103",
        "e2",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.96"), "refund_policy": Decimal("0.90")},
        {
            "disclosure": span_of(disclosure_q),
            "refund_policy": (span_of(refund_q)[0], span_of(refund_q)[1], "mismatched quote"),
        },
        Decimal("0.95"),
    )
    assert engine.process(mismatch_quote, now) == "unknown_evidence_span_mismatch"

    # shape guards: explicit reject and no business side effects
    bad_phase_type = QAEvent("t1", "C-100", "e-bad-phase", [], "rubric-v3", "tx-v8", normal.scores, normal.evidence_spans, Decimal("0.9"))
    before = state_size()
    assert engine.process(bad_phase_type, now) == "invalid_phase_type"
    assert state_size() == before

    non_dict_scores = QAEvent("t1", "C-100", "e-bad-score-shape", "initial", "rubric-v3", "tx-v8", ["x"], normal.evidence_spans, Decimal("0.9"))
    before = state_size()
    assert engine.process(non_dict_scores, now) == "invalid_scores_shape"
    assert state_size() == before

    bool_index_span = QAEvent(
        "t1",
        "C-100",
        "e-bool-index",
        "initial",
        "rubric-v3",
        "tx-v8",
        normal.scores,
        {"disclosure": (True, 5, "x"), "refund_policy": span_of(refund_q)},
        Decimal("0.9"),
    )
    before = state_size()
    assert engine.process(bool_index_span, now) == "invalid_span_index"
    assert state_size() == before

    nan_score = QAEvent(
        "t1",
        "C-100",
        "e-nan",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("NaN"), "refund_policy": Decimal("0.9")},
        normal.evidence_spans,
        Decimal("0.9"),
    )
    before = state_size()
    assert engine.process(nan_score, now) == "invalid_score_value"
    assert state_size() == before

    inf_score = QAEvent(
        "t1",
        "C-100",
        "e-inf",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("Infinity"), "refund_policy": Decimal("0.9")},
        normal.evidence_spans,
        Decimal("0.9"),
    )
    before = state_size()
    assert engine.process(inf_score, now) == "invalid_score_value"
    assert state_size() == before

    # idempotency + appeal update + phase-order gate
    engine.register_plan(
        ReviewPlan(
            "t1",
            "C-102",
            "rubric-v3",
            "tx-v8",
            ("disclosure", "refund_policy"),
            ("disclosure",),
            Decimal("0.82"),
            Decimal("0.95"),
            True,
            now + timedelta(hours=12),
            transcript,
            "char_index",
        )
    )
    initial_c102 = QAEvent(
        "t1",
        "C-102",
        "e1",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.98"), "refund_policy": Decimal("0.88")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.91"),
    )
    assert engine.process(initial_c102, now) == "compliant_candidate_pending_human_review"

    appeal_c102 = QAEvent(
        "t1",
        "C-102",
        "e2",
        "appeal",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.98"), "refund_policy": Decimal("0.90")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.92"),
    )
    assert engine.process(appeal_c102, now) == "appeal_update_pending_human_review"
    replay_before = state_size()
    assert engine.process(appeal_c102, now) == "duplicate_event_replay_ignored"
    assert state_size() == replay_before

    stale_initial = QAEvent(
        "t1",
        "C-102",
        "e3",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.99"), "refund_policy": Decimal("0.95")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.95"),
    )
    before = state_size()
    assert engine.process(stale_initial, now) == "blocked_phase_regression_no_override"
    assert state_size() == before
    assert engine.case_status[("t1", "C-102")] == "appeal_update_pending_human_review"

    # conflicting plan update is rejected without clearing history
    try:
        engine.register_plan(
            ReviewPlan(
                "t1",
                "C-102",
                "rubric-v3",
                "tx-v8",
                ("disclosure", "refund_policy"),
                ("disclosure",),
                Decimal("0.70"),
                Decimal("0.95"),
                True,
                now + timedelta(hours=12),
                transcript,
                "char_index",
            )
        )
        raise AssertionError("expected conflict")
    except ValueError as ex:
        assert str(ex) == "conflicting_plan_update_requires_manual_review"
    assert engine.case_status[("t1", "C-102")] == "appeal_update_pending_human_review"

    # five planning checks (synthetic)
    calls = Decimal("42000")
    saved_hours = calls * (Decimal("6.5") - Decimal("4.2")) / Decimal("60")
    max_critical_miss_rate = Decimal("35") / calls
    critical_positive_calls = Decimal("2400")
    recall_miss_budget_positive = critical_positive_calls * (Decimal("1") - Decimal("0.985"))
    required_recall_for_35_cap = Decimal("1") - (Decimal("35") / critical_positive_calls)
    unknown_cases = calls * Decimal("0.08")
    required_analysts = (unknown_cases / Decimal("5.5") / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)
    appeal_hours = unknown_cases * Decimal("0.12") * Decimal("11") / Decimal("60")
    evidence_recheck_hours = calls * Decimal("0.015") * Decimal("9") / Decimal("60")

    assert saved_hours == Decimal("1610")
    assert str(max_critical_miss_rate).startswith("0.000833")
    assert recall_miss_budget_positive == Decimal("36.000")
    assert required_recall_for_35_cap == Decimal("0.9854166666666666666666666667")
    assert required_recall_for_35_cap > Decimal("0.985")
    assert unknown_cases == Decimal("3360")
    assert int(required_analysts) == 5
    assert appeal_hours == Decimal("73.92")
    assert evidence_recheck_hours == Decimal("94.5")
```

## 24) SDK reference block (real binder + mock boundary)
```python
from dataclasses import dataclass
import json
from typing import Any, Callable, Protocol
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

def build_review_message(
    task: QAReviewTask,
    message_factory: MessageFactory | None = None,
    binder: Callable[[], MessageFactory] | None = None,
) -> Any:
    message_id = _stable_id([task.tenant_id, task.case_id, task.event_id, task.phase, "qa-v2"], "message_id")
    session_id = _stable_id([task.tenant_id, task.case_id], "session_id")
    factory = message_factory
    if factory is None:
        resolve_binder = binder or bind_servicebus_message
        factory = resolve_binder()
    return factory(
        body=task.payload_json,
        message_id=message_id,
        session_id=session_id,
        application_properties={"workflow_key": json.dumps([task.tenant_id, task.case_id, task.phase], ensure_ascii=True, separators=(",", ":"))},
    )

if __name__ == "__main__":
    factory_calls: list[dict[str, Any]] = []
    default_bind_calls = {"count": 0}
    default_factory_calls: list[dict[str, Any]] = []

    def fake_factory(**kwargs: Any) -> dict[str, Any]:
        factory_calls.append(kwargs)
        return kwargs

    task_a = QAReviewTask("tenant-a", "case-1", "evt-1", "initial", '{"tenant":"a"}')
    task_a_appeal = QAReviewTask("tenant-a", "case-1", "evt-1", "appeal", '{"tenant":"a"}')
    task_b = QAReviewTask("tenant-b", "case-1", "evt-1", "initial", '{"tenant":"b"}')
    msg_a1 = build_review_message(task_a, fake_factory)
    msg_a2 = build_review_message(task_a, fake_factory)
    msg_a_appeal = build_review_message(task_a_appeal, fake_factory)
    msg_b = build_review_message(task_b, fake_factory)

    assert msg_a1["message_id"] == msg_a2["message_id"]  # stable for same task
    assert msg_a1["message_id"] != msg_a_appeal["message_id"]  # same event, different phase must diverge
    assert msg_a1["message_id"] != msg_b["message_id"]   # tenant isolation
    assert msg_a1["body"] == task_a.payload_json         # body unchanged
    assert len(factory_calls) == 4

    def default_factory(**kwargs: Any) -> dict[str, Any]:
        default_factory_calls.append(kwargs)
        return kwargs

    def binder_spy() -> MessageFactory:
        default_bind_calls["count"] += 1
        return default_factory

    ok_default_task = QAReviewTask("tenant-a", "case-2", "evt-2", "appeal", '{"ok":1}')
    default_msg = build_review_message(ok_default_task, binder=binder_spy)
    assert default_bind_calls["count"] == 1
    assert len(default_factory_calls) == 1
    assert default_msg["body"] == ok_default_task.payload_json

    def case_for_session_len(target: int) -> str:
        n = 1
        while True:
            candidate = "c" * n
            size = len(json.dumps(["t", candidate], ensure_ascii=True, separators=(",", ":")))
            if size == target:
                return candidate
            if size > target:
                raise AssertionError("unreachable session length target")
            n += 1

    def case_for_message_len(target: int, phase: str = "initial") -> str:
        n = 1
        while True:
            candidate = "m" * n
            size = len(json.dumps(["t", candidate, "e", phase, "qa-v2"], ensure_ascii=True, separators=(",", ":")))
            if size == target:
                return candidate
            if size > target:
                raise AssertionError("unreachable message length target")
            n += 1

    case_session_128 = case_for_session_len(128)
    case_session_129 = case_for_session_len(129)
    assert len(_stable_id(["t", case_session_128], "session_id")) == 128
    try:
        _stable_id(["t", case_session_129], "session_id")
        raise AssertionError("expected session_id too long")
    except ValueError as ex:
        assert str(ex) == "session_id_too_long"

    case_message_128 = case_for_message_len(128)
    case_message_129 = case_for_message_len(129)
    assert len(_stable_id(["t", case_message_128, "e", "initial", "qa-v2"], "message_id")) == 128
    try:
        _stable_id(["t", case_message_129, "e", "initial", "qa-v2"], "message_id")
        raise AssertionError("expected message_id too long")
    except ValueError as ex:
        assert str(ex) == "message_id_too_long"

    before_bind = default_bind_calls["count"]
    before_default_factory = len(default_factory_calls)
    try:
        too_long_default_task = QAReviewTask("t", case_message_129, "e", "initial", '{"bad":1}')
        build_review_message(too_long_default_task, binder=binder_spy)
        raise AssertionError("expected message_id too long")
    except ValueError as ex:
        assert str(ex) == "message_id_too_long"
    assert default_bind_calls["count"] == before_bind  # no default binder call on invalid ids
    assert len(default_factory_calls) == before_default_factory  # no default factory dispatch

    before_fail_calls = len(factory_calls)
    try:
        too_long_task = QAReviewTask("tenant-a", case_message_129, "evt-3", "appeal", '{"bad":1}')
        build_review_message(too_long_task, fake_factory)
        raise AssertionError("expected id too long")
    except ValueError as ex:
        assert str(ex) in {"message_id_too_long", "session_id_too_long"}
    assert len(factory_calls) == before_fail_calls  # no explicit-factory dispatch on invalid ids
```
- Note:
  - mock checks only packaging contracts, not real SDK interoperability;
  - `phase` is part of `message_id` so appeal updates are not collapsed into initial-review dedupe keys;
  - input validation runs before dispatch and must not produce partial side effects.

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

## 26) Conclusion
- This topic is **post-call compliance QA with evidence-backed review and appeal orchestration**, which is distinct from real-time coaching, acoustic-noise benchmarking, or archive retrieval.
- Route recommendations should remain conditional:
  1. Route A when you need version-bound evidence, explicit unknown/critical human gates, and appeal state progression;
  2. Route B only after RFI closes feature and pricing unknowns;
  3. Route C when you can sustain long-term in-house platform and governance ownership.
- Do not rank unknown vendor capabilities as established facts. Keep unknowns explicit and route unresolved cases to human governance, not model-only terminal decisions.
