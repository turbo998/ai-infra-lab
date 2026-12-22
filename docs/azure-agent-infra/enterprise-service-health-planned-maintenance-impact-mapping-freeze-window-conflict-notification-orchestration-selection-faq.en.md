# Enterprise Azure Service Health planned-maintenance impact mapping, freeze-window conflict evaluation, and cross-team notification orchestration selection FAQ (Route A `Service Health + Activity Log Alerts + Action Groups + Resource Graph/CMDB + Logic Apps/Durable + Foundry summary-only` vs Route B `ServiceNow ITOM/CMDB+Change` vs Route C `PagerDuty/Event Collaboration + custom impact graph` vs Route D email/portal forwarding anti-pattern)

> **Scope boundary (new in #649):** this topic is **notice-to-business-impact decision orchestration** (revision/cancel handling, freeze-window conflict checks, and human-reviewed notification drafts).  
> It is not a replay of incident response / RCA / auto-remediation topics in #77, #78, #441, #418, or #473.

## 1) Decision question and non-goals
- Decision question:
  - how to transform cloud-provider maintenance notices into trusted impact hypotheses and governed notification drafts;
  - how to reject stale revisions, preserve cancellation updates, and keep human approval authority explicit.
- Non-goals:
  - no direct production outage remediation in this design;
  - no autonomous change approval, no autonomous email blast, and no operator-punishment decisioning.

## 2) Executive summary
- Recommended baseline is Route A when your enterprise already operates Azure governance controls and needs deterministic revision handling.
- Route B and Route C can be strong alternatives, but deep capability/pricing details remain `unknown/RFI` unless contract evidence is available.
- Route D should remain an anti-pattern for regulated operations because it cannot reliably prove revision/cancel lineage and freeze-window conflicts.

## 3) Authority boundaries: Service Health vs Resource Health vs Azure Monitor
- **Service Health**: subscription-scoped service issues, advisories, and planned maintenance notices (provider-origin event authority).
- **Resource Health**: per-resource health status and history (resource-condition authority).
- **Azure Monitor telemetry**: application/platform signals from your workloads (operational symptom authority), not provider maintenance authority by itself.
- **Adapter contract note**: this guide's `revision_seq` is a trusted adapter-normalized integer for workflow ordering. Raw provider fields (`eventDataId`, `trackingId`, `communicationId`, `properties.version`) are preserved for audit but are not assumed to be a globally monotonic business revision without adapter proof.
- **Trusted mapping note**: mapping confidence must come from authorized Resource Graph/CMDB adapters; Foundry-generated text does not promote confidence or approval authority.
- Governance rule:
  - a Service Health notice is not proof of business impact;
  - no notice is not proof of business health;
  - planned window is not enterprise-approved change.

## 4) Route options
- Route A (`Service Health + Activity Log alerts + Action Groups + Resource Graph/CMDB + Logic Apps/Durable + Foundry summary-only`):
  - strengths: explicit revision timeline, governed orchestration, human approval queue.
- Route B (`ServiceNow ITOM/CMDB+Change`):
  - strengths: mature enterprise change process integration;
  - caveat: deep connector behavior and pricing decomposition are `unknown/RFI` here.
- Route C (`PagerDuty/Event collaboration + custom impact mapping/window policy`):
  - strengths: collaboration speed and incident-room muscle;
  - caveat: impact-map trust and revision ordering are your implementation burden.
- Route D (manual email/portal forwarding):
  - anti-pattern: fragile dedupe, weak revision/cancel tracking, and low auditability.

## 5) 12-dimension route matrix (capability responsibility + evidence boundary; no unsupported scoring)
| Dimension | Route A (`Service Health` + governed orchestration) | Route B (`ServiceNow ITOM/CMDB+Change`) | Route C (`PagerDuty + custom mapping`) | Route D (manual forwarding) |
|---|---|---|---|---|
| 1. Notice authority ingestion | Uses provider-origin notices plus activity-log alert triggers | `unknown/RFI` connector parity details | Must build ingestion contract and provenance checks | Copy-paste forwarding only |
| 2. Revision/cancel ordering | Explicit version gate and stale-revision rejection in workflow | `unknown/RFI` | Must self-build event ordering and replay policy | Commonly lost in mail threads |
| 3. Impact-map trust boundary | Resource Graph/CMDB confidence gates before drafting | `unknown/RFI` | Must own trust scoring model | Usually implicit and undocumented |
| 4. Freeze-window conflict gate | Deterministic conflict check with human change-board routing | `unknown/RFI` | Must implement custom policy and exception path | Usually ad-hoc |
| 5. Unknown routing | Explicit unknown queue, no silent pass | `unknown/RFI` | Must enforce queue discipline in-house | Often dropped or delayed |
| 6. Human approval authority | Foundry output constrained to summary/draft only | `unknown/RFI` | Depends on process rigor | Easy to bypass |
| 7. Integration speed | Medium (governed wiring and contracts) | Potentially faster in ITSM-heavy estates, details `unknown/RFI` | Medium-fast for collaboration, slower for trustable mapping | Fast setup, high downstream toil |
| 8. Long-term controllability | High via owned policies and contract tests | Vendor-flow bounded (`unknown/RFI` depth) | High but engineering-heavy | Low |
| 9. Ops complexity | Medium | `unknown/RFI` | Medium-high | Low initial, high hidden risk |
| 10. Customization depth | High in orchestration and policy layers | `unknown/RFI` | High if team sustains platform code | Low |
| 11. Cost transparency | Layered accounting possible by stage and queue | Pricing decomposition `unknown/RFI` | Requires custom cost model instrumentation | Superficially low, rework cost opaque |
| 12. Compliance resilience | Strong if revision, freeze, unknown, and approval gates are enforced | `unknown/RFI` | Depends on control quality | Weak |

## 6) Conditional recommendation
- Pick Route A when:
  - provider-notice lineage and revision correctness are mandatory;
  - freeze-window conflict governance must be deterministic and auditable;
  - organization accepts model-as-draft and human-as-authority.
- Pick Route B when:
  - enterprise change process is centered on ServiceNow and connector behavior is contract-verified.
- Pick Route C when:
  - you already run event-collaboration workflows and can own impact-map correctness engineering.
- Avoid Route D for regulated or multi-team environments.

## 7) Key risk controls
1. Treat notice updates and cancellation notices as first-class events with ordering gates.
2. Block stale revisions; never allow replay to reopen canceled decisions without override workflow.
3. Keep mapping confidence and required-asset coverage explicit.
4. Route unknown and schema-invalid events to accountable human queues.
5. Keep Foundry outputs to summary/draft content, not authority escalation.

## 8) Route A production decomposition
- Ingestion plane:
  - Service Health notices through alerting entrypoints (activity-log/service-health alerts);
  - Action Groups trigger governed orchestrator entry.
- Mapping plane:
  - Resource Graph / CMDB lookup and confidence scoring;
  - required business-asset coverage check.
- Orchestration plane:
  - Logic Apps or Durable Functions for version gate, freeze conflict check, and queue routing.
- Drafting plane:
  - Foundry constrained to summarize notice and propose draft notification text.
- Governance plane:
  - revision ledger, approval audit trail, and exception ticketing.

## 9) Competitive boundary notes
- Route B/Route C deep feature mappings and pricing are intentionally `unknown/RFI` in this FAQ.
- This document avoids unsupported parity claims between a single Azure service and an end-to-end third-party suite.

## 10) Mermaid: layered architecture (authority separation)
```mermaid
flowchart LR
  subgraph AP[Authority Plane]
    SH[Azure Service Health Notice]
    RH[Azure Resource Health Signals]
    AM[Azure Monitor Telemetry]
  end

  subgraph MP[Mapping Plane]
    RG[Azure Resource Graph]
    CM[CMDB Trusted Assets]
    MS[Mapping Confidence Scorer]
  end

  subgraph OP[Orchestration Plane]
    AL[Activity Log or Service Health Alert Rule]
    AG[Action Groups]
    ORCH[Logic Apps or Durable Orchestrator]
    HRQ[Human Review Queues]
  end

  subgraph DP[Drafting Plane]
    FD[Foundry Summary and Draft Assistant]
  end

  SH --> AL
  RH --> ORCH
  AM --> ORCH
  AL --> AG
  AG --> ORCH
  RG --> MS
  CM --> MS
  MS --> ORCH
  ORCH --> FD
  FD --> HRQ
  ORCH --> HRQ
```

## 11) Mermaid: notice revision and conflict workflow (explicit unknown/reject ownership)
```mermaid
flowchart TD
  A[Notice event received] --> B[Validate payload shape and timezone fields]
  B -->|invalid| T1([Terminal: invalid_input_no_side_effect])
  B -->|valid| C[Load trusted plan and advisory identity]
  C -->|missing plan| T2([Terminal: blocked_no_plan_registered])
  C -->|plan loaded| D[Revision ordering gate per advisory identity]
  D -->|stale revision| T3([Terminal: blocked_notice_revision_regression])
  D -->|delivery identity reused with different content| T6([delivery_identity_conflict_requires_manual_review])
  D -->|same revision + semantic mismatch| T4([conflicting_same_revision_requires_manual_review])
  D -->|same revision + semantic replay| T5([duplicate_revision_semantic_replay_ignored])
  D -->|pass| E{phase == cancel?}
  E -->|yes| F{cancel payload coherent?}
  F -->|no| R0([cancel_payload_conflict_requires_human_review])
  F -->|yes| R3([notice_canceled_notify_and_close_pending_human_review])
  E -->|no| G[Mapping confidence and asset coverage check]
  G -->|insufficient| U1([impact_unknown_requires_human_mapping_review])
  G -->|sufficient| H[Freeze-window conflict evaluation]
  H -->|conflict| R1([freeze_window_conflict_requires_change_board_review])
  H -->|no conflict| R2([maintenance_notice_draft_pending_human_review])
  T6 --> HR
  T4 --> HR
  U1 --> HR[Human responsibility queue]
  R0 --> HR
  R1 --> HR
  R2 --> HR
  R3 --> HR
  T1 --> OPS[Schema-remediation responsibility queue]
```
- Responsibility note:
  - `impact_unknown_*` and `*_pending_human_review` must route to accountable human queues;
  - invalid payload rejection must create remediation work items, not silent discard;
  - `duplicate_revision_semantic_replay_ignored` is a no-side-effect idempotency outcome, while same-revision semantic conflicts must enter human review.

## 12) Quantitative Q&A #1: monthly triage-hour reduction
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| NoticesPerMonth | 4,200 | notices/month | synthetic |
| ManualTriageMinutesBaseline | 18 | min/notice | synthetic |
| ManualTriageMinutesWithRouteA | 11 | min/notice | synthetic |
- Formula:
  - `SavedHours = NoticesPerMonth * (Baseline - RouteA) / 60`
- Result:
  - `SavedHours = 490 hours/month`

## 13) Quantitative Q&A #2: revision-ordering miss budget
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| UpdateEventsPerMonth | 1,800 | update-events/month | synthetic |
| AllowedStaleAcceptancePerMonth | 45 | events/month | synthetic |
| OrderingSuccessTarget | 0.97 | ratio | synthetic |
- Formula:
  - `MaxStaleAcceptanceRate = AllowedStaleAcceptancePerMonth / UpdateEventsPerMonth`
  - `RequiredOrderingSuccess = 1 - AllowedStaleAcceptancePerMonth / UpdateEventsPerMonth`
- Result and interpretation:
  - `MaxStaleAcceptanceRate = 45 / 1,800 = 0.025`;
  - `RequiredOrderingSuccess = 0.975`;
  - therefore a 97% ordering target is insufficient if the hard cap is 45/1,800.

## 14) Quantitative Q&A #3: unknown-impact staffing
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| UnknownImpactRate | 0.24 | ratio | synthetic |
| NoticesPerMonth | 4,200 | notices/month | synthetic |
| AnalystCasesPerHour | 4.5 | cases/hour | synthetic |
| MonthlyWorkHoursPerAnalyst | 132 | hours/month | synthetic |
- Formula:
  - `UnknownCases = NoticesPerMonth * UnknownImpactRate`
  - `RequiredAnalysts = ceil(UnknownCases / AnalystCasesPerHour / MonthlyWorkHoursPerAnalyst)`
- Result:
  - `UnknownCases = 1,008 cases/month`
  - `RequiredAnalysts = 2 analysts`

## 15) Quantitative Q&A #4: freeze-conflict review capacity
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| FreezeConflictRate | 0.12 | ratio | synthetic |
| NoticesPerMonth | 4,200 | notices/month | synthetic |
| ConflictReviewMinutes | 14 | min/case | synthetic |
- Formula:
  - `ConflictReviewHours = NoticesPerMonth * FreezeConflictRate * ConflictReviewMinutes / 60`
- Result:
  - `ConflictReviewHours = 117.6 hours/month`

## 16) Quantitative Q&A #5: cancellation-update handling budget
| Parameter | Value | Unit | Label |
|---|---:|---|---|
| CancellationUpdateRate | 0.08 | ratio | synthetic |
| NoticesPerMonth | 4,200 | notices/month | synthetic |
| CancelVerificationMinutes | 9 | min/case | synthetic |
- Formula:
  - `CancelVerificationHours = NoticesPerMonth * CancellationUpdateRate * CancelVerificationMinutes / 60`
- Result:
  - `CancelVerificationHours = 50.4 hours/month`

## 17) Three-year TCO planning placeholders (synthetic, USD, 3-year)
| Line Item (independent synthetic placeholder; USD, 3-year) | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| Ingestion and alerting layer | 210,000 | `unknown` | 180,000 | 55,000 |
| Mapping and confidence controls | 290,000 | `unknown` | 360,000 | 70,000 |
| Orchestration and governance workflows | 340,000 | `unknown` | 310,000 | 95,000 |
| Rework and correction overhead | 130,000 | `unknown` | 210,000 | 520,000 |
| **3-year total** | **970,000** | **`unknown`** | **1,060,000** | **740,000** |
- Disclosure:
  - Route B remains `unknown` until contract-grade pricing and connector semantics are verified;
  - Route D appears cheaper in platform cost but carries the highest correction-risk burden.

## 18) ROI boundary note
- All numbers are planning placeholders (`synthetic`) and not production telemetry.
- This FAQ defines decision contracts and queueing responsibilities; it does not grant approval rights.

## 19) Business scenario A: finance close freeze-window governance
- During month-end close, planned maintenance notices touching settlement assets require deterministic freeze conflict routing.
- Unknown mapping confidence must route to human review before any notification finalization.

## 20) Business scenario B: cross-region retail promotion coordination
- Promotional windows across regions require revision-aware notice handling and cancellation propagation.
- New notice revisions should update prior drafts, while stale revisions must be rejected.

## 21) Day-0 checklist
1. Register required business assets and confidence thresholds per event scope.
2. Define revision ordering and stale rejection policy.
3. Define freeze-window calendar authority and timezone normalization.
4. Define unknown-routing SLA and ownership group.
5. Define draft-notification approval boundary and escalation matrix.
6. Define cancellation handling and reopen override controls.
7. Publish “Foundry summary-only, no approval authority” policy.
8. Rehearse replay/idempotency and stale-version rejection tests.

## 22) Day-2 operations checklist and reference IaC fragment
1. Weekly review of unknown-impact rates by scope and ownership team.
2. Weekly stale-revision rejection audit and false-reject check.
3. Monthly freeze-window conflict trend and business-outcome review.
4. Monthly cancellation-update propagation lag review.
5. Quarterly dry-run of notice revision regression scenarios.
6. Validate queue backlog SLA and escalation timeliness.
7. Validate action-group destination ownership and on-call drift.
8. Revalidate mapping confidence thresholds against incident retrospectives.

```bicep
resource serviceHealthActionGroup 'Microsoft.Insights/actionGroups@2023-01-01' = {
  name: 'ag-servicehealth-governed'
  location: 'global'
  properties: {
    groupShortName: 'shgov'
    enabled: true
    emailReceivers: [
      {
        name: 'ops-governance-mailbox'
        emailAddress: 'ops-governance@example.com'
      }
    ]
  }
}
```
- Boundary note:
  - this fragment is a minimal contract example only;
  - real deployment must use enterprise identity, approval, and environment policies.

## 23) Offline bounded demo (advisory identity, revision sequencing, cancel handling, unknown routing, idempotency)
```python
from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from decimal import Decimal, ROUND_CEILING, InvalidOperation
from typing import Literal

@dataclass(frozen=True)
class NoticePlan:
    tenant_id: str
    business_scope_id: str
    advisory_id: str
    required_assets: tuple[str, ...]
    freeze_windows_utc: tuple[tuple[datetime, datetime], ...]
    min_mapping_confidence: Decimal
    timezone_name: str
    valid_until: datetime

@dataclass(frozen=True)
class MaintenanceNoticeEvent:
    tenant_id: str
    business_scope_id: str
    advisory_id: str
    delivery_event_id: str
    revision_seq: int
    phase: Literal["initial", "update", "cancel"]
    notice_status: Literal["active", "canceled"]
    affected_assets: tuple[str, ...]
    mapping_confidence: Decimal
    window_start_utc: datetime
    window_end_utc: datetime
    summary: str
    draft_confidence: Decimal

class NoticeDecisionEngine:
    def __init__(self) -> None:
        self.plan_index: dict[tuple[str, str, str], NoticePlan] = {}
        self.case_status: dict[tuple[str, str, str], str] = {}
        self.latest_revision: dict[tuple[str, str, str], int] = {}
        self.delivery_records: dict[tuple[str, str, str, str], tuple[int, tuple[object, ...]]] = {}
        self.semantic_by_revision: dict[tuple[str, str, str, int], tuple[object, ...]] = {}
        self.state_transitions: list[tuple[str, str, str, str, int, str, str]] = []
        self.outbox: list[tuple[str, str, str, str, int, str, str]] = []

    def register_plan(self, plan: NoticePlan) -> None:
        validation_err = self._validate_plan(plan)
        if validation_err:
            raise ValueError(validation_err)
        key = (plan.tenant_id, plan.business_scope_id, plan.advisory_id)
        if key in self.plan_index and self.plan_index[key] != plan:
            raise ValueError("conflicting_plan_update_requires_manual_review")
        self.plan_index[key] = plan

    @staticmethod
    def _decimal_01(value: Decimal, label: str) -> str | None:
        try:
            if not value.is_finite():
                return f"invalid_{label}_value"
        except InvalidOperation:
            return f"invalid_{label}_value"
        if value < Decimal("0") or value > Decimal("1"):
            return f"invalid_{label}_range"
        return None

    @staticmethod
    def _validate_nonempty_string(value: object, label: str) -> str | None:
        if type(value) is not str:
            return f"invalid_{label}_type"
        if not value.strip():
            return f"invalid_{label}"
        return None

    def _validate_plan(self, plan: NoticePlan) -> str | None:
        for field_name, field_value in (
            ("tenant_id", plan.tenant_id),
            ("business_scope_id", plan.business_scope_id),
            ("advisory_id", plan.advisory_id),
            ("timezone_name", plan.timezone_name),
        ):
            err = self._validate_nonempty_string(field_value, field_name)
            if err:
                return err

        if type(plan.required_assets) is not tuple or not plan.required_assets:
            return "invalid_required_assets"
        if not all(type(asset) is str and asset.strip() for asset in plan.required_assets):
            return "invalid_required_assets"

        if type(plan.min_mapping_confidence) is not Decimal:
            return "invalid_min_mapping_confidence_type"
        conf_err = self._decimal_01(plan.min_mapping_confidence, "min_mapping_confidence")
        if conf_err:
            return conf_err

        if type(plan.valid_until) is not datetime or plan.valid_until.tzinfo is None:
            return "invalid_valid_until_timezone"

        if type(plan.freeze_windows_utc) is not tuple:
            return "invalid_freeze_windows_shape"
        for window in plan.freeze_windows_utc:
            if type(window) is not tuple or len(window) != 2:
                return "invalid_freeze_windows_shape"
            start, end = window
            if type(start) is not datetime or type(end) is not datetime:
                return "invalid_freeze_window_type"
            if start.tzinfo is None or end.tzinfo is None:
                return "invalid_freeze_window_timezone"
            if start >= end:
                return "invalid_freeze_window_range"

        return None

    def _validate_event(self, event: MaintenanceNoticeEvent) -> str | None:
        for field_name, field_value in (
            ("tenant_id", event.tenant_id),
            ("business_scope_id", event.business_scope_id),
            ("advisory_id", event.advisory_id),
            ("delivery_event_id", event.delivery_event_id),
            ("summary", event.summary),
        ):
            err = self._validate_nonempty_string(field_value, field_name)
            if err:
                return err

        if type(event.revision_seq) is not int or event.revision_seq <= 0:
            return "invalid_revision_seq"

        if type(event.phase) is not str:
            return "invalid_phase_type"
        if event.phase not in {"initial", "update", "cancel"}:
            return "invalid_phase"

        if type(event.notice_status) is not str:
            return "invalid_notice_status_type"
        if event.notice_status not in {"active", "canceled"}:
            return "invalid_notice_status"

        if type(event.affected_assets) is not tuple:
            return "invalid_affected_assets_type"
        if not event.affected_assets:
            return "invalid_affected_assets"
        if not all(type(asset) is str and asset.strip() for asset in event.affected_assets):
            return "invalid_affected_assets"

        if type(event.window_start_utc) is not datetime or type(event.window_end_utc) is not datetime:
            return "invalid_window_type"
        if event.window_start_utc.tzinfo is None or event.window_end_utc.tzinfo is None:
            return "invalid_window_timezone"
        if event.window_start_utc >= event.window_end_utc:
            return "invalid_window_range"

        if type(event.mapping_confidence) is not Decimal:
            return "invalid_mapping_confidence_type"
        mapping_err = self._decimal_01(event.mapping_confidence, "mapping_confidence")
        if mapping_err:
            return mapping_err

        if type(event.draft_confidence) is not Decimal:
            return "invalid_draft_confidence_type"
        draft_err = self._decimal_01(event.draft_confidence, "draft_confidence")
        if draft_err:
            return draft_err
        return None

    @staticmethod
    def _validate_now(now_utc: datetime) -> str | None:
        if type(now_utc) is not datetime or now_utc.tzinfo is None:
            return "invalid_now_timezone"
        return None

    @staticmethod
    def _has_window_conflict(event: MaintenanceNoticeEvent, plan: NoticePlan) -> bool:
        for freeze_start, freeze_end in plan.freeze_windows_utc:
            if event.window_start_utc < freeze_end and freeze_start < event.window_end_utc:
                return True
        return False

    @staticmethod
    def _covers_required_assets(event: MaintenanceNoticeEvent, plan: NoticePlan) -> bool:
        return set(plan.required_assets).issubset(set(event.affected_assets))

    @staticmethod
    def _semantic_fingerprint(event: MaintenanceNoticeEvent) -> tuple[object, ...]:
        return (
            event.phase,
            event.notice_status,
            event.affected_assets,
            event.mapping_confidence,
            event.window_start_utc,
            event.window_end_utc,
            event.summary,
            event.draft_confidence,
        )

    def process(self, event: MaintenanceNoticeEvent, now_utc: datetime) -> str:
        validation_err = self._validate_event(event)
        if validation_err:
            return validation_err
        now_err = self._validate_now(now_utc)
        if now_err:
            return now_err

        key = (event.tenant_id, event.business_scope_id, event.advisory_id)
        plan = self.plan_index.get(key)
        if not plan:
            return "blocked_no_plan_registered"
        if now_utc > plan.valid_until:
            return "blocked_plan_expired"

        current_version = self.latest_revision.get(key, 0)
        if event.revision_seq < current_version:
            return "blocked_notice_revision_regression"

        semantic_key = (event.tenant_id, event.business_scope_id, event.advisory_id, event.revision_seq)
        fingerprint = self._semantic_fingerprint(event)

        delivery_key = (event.tenant_id, event.business_scope_id, event.advisory_id, event.delivery_event_id)
        known_delivery = self.delivery_records.get(delivery_key)
        if known_delivery is not None:
            known_revision, known_fingerprint = known_delivery
            if known_revision == event.revision_seq and known_fingerprint == fingerprint:
                return "duplicate_delivery_event_replay_ignored"
            return "delivery_identity_conflict_requires_manual_review"

        known_fingerprint = self.semantic_by_revision.get(semantic_key)
        if known_fingerprint is not None and known_fingerprint != fingerprint:
            return "conflicting_same_revision_requires_manual_review"
        if known_fingerprint is not None and known_fingerprint == fingerprint:
            return "duplicate_revision_semantic_replay_ignored"

        if event.phase == "cancel":
            if event.notice_status != "canceled":
                decision = "cancel_payload_conflict_requires_human_review"
            else:
                decision = "notice_canceled_notify_and_close_pending_human_review"
        elif event.notice_status == "canceled":
            decision = "status_phase_conflict_requires_human_review"
        elif not self._covers_required_assets(event, plan) or event.mapping_confidence < plan.min_mapping_confidence:
            decision = "impact_unknown_requires_human_mapping_review"
        elif self._has_window_conflict(event, plan):
            decision = "freeze_window_conflict_requires_change_board_review"
        else:
            decision = "maintenance_notice_draft_pending_human_review"

        self.delivery_records[delivery_key] = (event.revision_seq, fingerprint)
        self.latest_revision[key] = max(current_version, event.revision_seq)
        self.semantic_by_revision[semantic_key] = fingerprint
        self.case_status[key] = decision
        route_record = (
            event.tenant_id,
            event.business_scope_id,
            event.advisory_id,
            event.delivery_event_id,
            event.revision_seq,
            event.phase,
            decision,
        )
        self.state_transitions.append(route_record)
        self.outbox.append(route_record)
        return decision

if __name__ == "__main__":
    utc = timezone.utc
    now = datetime(2026, 12, 22, 14, 0, tzinfo=utc)
    freeze_start = datetime(2026, 12, 29, 0, 0, tzinfo=utc)
    freeze_end = datetime(2027, 1, 3, 0, 0, tzinfo=utc)

    engine = NoticeDecisionEngine()

    try:
        engine.register_plan(
            NoticePlan(
                tenant_id="t1",
                business_scope_id="settlement-core",
                advisory_id="adv-invalid",
                required_assets=("sql-ledger",),
                freeze_windows_utc=((datetime(2026, 12, 26, 0, 0), datetime(2026, 12, 26, 2, 0, tzinfo=utc)),),
                min_mapping_confidence=Decimal("0.80"),
                timezone_name="Asia/Shanghai",
                valid_until=now + timedelta(days=14),
            )
        )
        raise AssertionError("expected freeze-window timezone validation")
    except ValueError as ex:
        assert str(ex) == "invalid_freeze_window_timezone"
    assert len(engine.plan_index) == 0

    try:
        engine.register_plan(
            NoticePlan(
                tenant_id="t1",
                business_scope_id="settlement-core",
                advisory_id="adv-invalid-threshold",
                required_assets=("sql-ledger",),
                freeze_windows_utc=(),
                min_mapping_confidence=0.80,  # type: ignore[arg-type]
                timezone_name="Asia/Shanghai",
                valid_until=now + timedelta(days=14),
            )
        )
        raise AssertionError("expected min-mapping-confidence type validation")
    except ValueError as ex:
        assert str(ex) == "invalid_min_mapping_confidence_type"
    assert len(engine.plan_index) == 0

    plan_a = NoticePlan(
        tenant_id="t1",
        business_scope_id="settlement-core",
        advisory_id="adv-a",
        required_assets=("sql-ledger", "payments-api"),
        freeze_windows_utc=((freeze_start, freeze_end),),
        min_mapping_confidence=Decimal("0.80"),
        timezone_name="Asia/Shanghai",
        valid_until=now + timedelta(days=14),
    )
    plan_b = NoticePlan(
        tenant_id="t1",
        business_scope_id="settlement-core",
        advisory_id="adv-b",
        required_assets=("sql-ledger", "payments-api"),
        freeze_windows_utc=((freeze_start, freeze_end),),
        min_mapping_confidence=Decimal("0.80"),
        timezone_name="Asia/Shanghai",
        valid_until=now + timedelta(days=14),
    )
    plan_c = NoticePlan(
        tenant_id="t1",
        business_scope_id="settlement-core",
        advisory_id="adv-c",
        required_assets=("sql-ledger", "payments-api"),
        freeze_windows_utc=((freeze_start, freeze_end),),
        min_mapping_confidence=Decimal("0.80"),
        timezone_name="Asia/Shanghai",
        valid_until=now + timedelta(days=14),
    )
    engine.register_plan(plan_a)
    engine.register_plan(plan_b)
    engine.register_plan(plan_c)

    def state_size() -> tuple[int, int, int, int]:
        return (
            len(engine.state_transitions),
            len(engine.outbox),
            len(engine.delivery_records),
            len(engine.semantic_by_revision),
        )

    a_rev1 = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-1",
        1,
        "initial",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.90"),
        datetime(2026, 12, 28, 4, 0, tzinfo=utc),
        datetime(2026, 12, 28, 8, 0, tzinfo=utc),
        "Planned host update notice",
        Decimal("0.91"),
    )
    assert engine.process(a_rev1, now) == "maintenance_notice_draft_pending_human_review"
    assert engine.outbox[-1] == (
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-1",
        1,
        "initial",
        "maintenance_notice_draft_pending_human_review",
    )

    a_rev2_cancel = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-2",
        2,
        "cancel",
        "canceled",
        ("sql-ledger", "payments-api"),
        Decimal("0.20"),
        datetime(2027, 1, 7, 2, 0, tzinfo=utc),
        datetime(2027, 1, 7, 3, 0, tzinfo=utc),
        "Provider cancellation notice",
        Decimal("0.92"),
    )
    assert engine.process(a_rev2_cancel, now) == "notice_canceled_notify_and_close_pending_human_review"

    replay_same_semantics = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-2b",
        2,
        "cancel",
        "canceled",
        ("sql-ledger", "payments-api"),
        Decimal("0.20"),
        datetime(2027, 1, 7, 2, 0, tzinfo=utc),
        datetime(2027, 1, 7, 3, 0, tzinfo=utc),
        "Provider cancellation notice",
        Decimal("0.92"),
    )
    before = state_size()
    assert engine.process(replay_same_semantics, now) == "duplicate_revision_semantic_replay_ignored"
    assert state_size() == before

    same_revision_conflict = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-2c",
        2,
        "cancel",
        "canceled",
        ("sql-ledger", "payments-api"),
        Decimal("0.20"),
        datetime(2027, 1, 7, 2, 0, tzinfo=utc),
        datetime(2027, 1, 7, 3, 0, tzinfo=utc),
        "Provider cancellation notice changed wording",
        Decimal("0.92"),
    )
    before = state_size()
    assert engine.process(same_revision_conflict, now) == "conflicting_same_revision_requires_manual_review"
    assert state_size() == before

    a_pipe_rev1 = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-c",
        "evt-pipe-1",
        1,
        "initial",
        "active",
        ("a", "b"),
        Decimal("0.90"),
        datetime(2027, 1, 7, 2, 0, tzinfo=utc),
        datetime(2027, 1, 7, 3, 0, tzinfo=utc),
        "Pipe-safe semantic fingerprint baseline",
        Decimal("0.80"),
    )
    assert engine.process(a_pipe_rev1, now) == "impact_unknown_requires_human_mapping_review"

    a_pipe_same_revision_conflict = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-c",
        "evt-pipe-2",
        1,
        "initial",
        "active",
        ("a|b",),
        Decimal("0.90"),
        datetime(2027, 1, 7, 2, 0, tzinfo=utc),
        datetime(2027, 1, 7, 3, 0, tzinfo=utc),
        "Would collide with join-based fingerprint",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(a_pipe_same_revision_conflict, now) == "conflicting_same_revision_requires_manual_review"
    assert state_size() == before

    delivery_identity_conflict = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-2",  # reused delivery identity
        3,
        "update",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.95"),
        datetime(2027, 1, 8, 2, 0, tzinfo=utc),
        datetime(2027, 1, 8, 3, 0, tzinfo=utc),
        "Reused delivery id with new revision",
        Decimal("0.93"),
    )
    before = state_size()
    assert engine.process(delivery_identity_conflict, now) == "delivery_identity_conflict_requires_manual_review"
    assert state_size() == before

    b_rev1 = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-b",
        "evt-b-1",
        1,
        "initial",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.90"),
        datetime(2027, 1, 4, 2, 0, tzinfo=utc),
        datetime(2027, 1, 4, 6, 0, tzinfo=utc),
        "Independent advisory initial notice",
        Decimal("0.87"),
    )
    assert engine.process(b_rev1, now) == "maintenance_notice_draft_pending_human_review"

    stale_a = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-stale",
        1,
        "update",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.92"),
        datetime(2027, 1, 6, 2, 0, tzinfo=utc),
        datetime(2027, 1, 6, 5, 0, tzinfo=utc),
        "Stale advisory-A revision",
        Decimal("0.90"),
    )
    before = state_size()
    assert engine.process(stale_a, now) == "blocked_notice_revision_regression"
    assert state_size() == before

    bad_phase_type = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-bad-phase",
        3,
        [],  # type: ignore[arg-type]
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.90"),
        datetime(2027, 1, 10, 2, 0, tzinfo=utc),
        datetime(2027, 1, 10, 3, 0, tzinfo=utc),
        "Invalid phase type",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(bad_phase_type, now) == "invalid_phase_type"
    assert state_size() == before

    bad_mapping_type = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-bad-mapping",
        3,
        "initial",
        "active",
        ("sql-ledger", "payments-api"),
        0.90,  # type: ignore[arg-type]
        datetime(2027, 1, 10, 2, 0, tzinfo=utc),
        datetime(2027, 1, 10, 3, 0, tzinfo=utc),
        "Invalid mapping type",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(bad_mapping_type, now) == "invalid_mapping_confidence_type"
    assert state_size() == before

    bad_delivery_id = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        None,  # type: ignore[arg-type]
        3,
        "initial",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.90"),
        datetime(2027, 1, 10, 2, 0, tzinfo=utc),
        datetime(2027, 1, 10, 3, 0, tzinfo=utc),
        "Invalid delivery id",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(bad_delivery_id, now) == "invalid_delivery_event_id_type"
    assert state_size() == before

    bad_tenant = MaintenanceNoticeEvent(
        [],  # type: ignore[arg-type]
        "settlement-core",
        "adv-a",
        "evt-bad-tenant",
        3,
        "initial",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.90"),
        datetime(2027, 1, 10, 2, 0, tzinfo=utc),
        datetime(2027, 1, 10, 3, 0, tzinfo=utc),
        "Invalid tenant type",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(bad_tenant, now) == "invalid_tenant_id_type"
    assert state_size() == before

    bad_assets_shape = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-bad-assets",
        3,
        "initial",
        "active",
        "sql-ledger",  # type: ignore[arg-type]
        Decimal("0.90"),
        datetime(2027, 1, 10, 2, 0, tzinfo=utc),
        datetime(2027, 1, 10, 3, 0, tzinfo=utc),
        "Invalid assets shape",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(bad_assets_shape, now) == "invalid_affected_assets_type"
    assert state_size() == before

    cancel_conflict = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-b",
        "evt-b-cancel-conflict",
        2,
        "cancel",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.95"),
        datetime(2027, 1, 11, 2, 0, tzinfo=utc),
        datetime(2027, 1, 11, 3, 0, tzinfo=utc),
        "Cancel payload missing canceled status",
        Decimal("0.93"),
    )
    assert engine.process(cancel_conflict, now) == "cancel_payload_conflict_requires_human_review"

    assert engine.latest_revision[("t1", "settlement-core", "adv-a")] == 2
    assert engine.latest_revision[("t1", "settlement-core", "adv-b")] == 2

    # Five synthetic planning assertions
    notices_per_month = Decimal("4200")
    saved_hours = notices_per_month * (Decimal("18") - Decimal("11")) / Decimal("60")
    updates_per_month = Decimal("1800")
    max_stale_accept_rate = Decimal("45") / updates_per_month
    required_ordering_success = Decimal("1") - max_stale_accept_rate
    unknown_cases = notices_per_month * Decimal("0.24")
    required_analysts = (unknown_cases / Decimal("4.5") / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)
    conflict_review_hours = notices_per_month * Decimal("0.12") * Decimal("14") / Decimal("60")
    cancel_verification_hours = notices_per_month * Decimal("0.08") * Decimal("9") / Decimal("60")

    assert saved_hours == Decimal("490")
    assert max_stale_accept_rate == Decimal("0.025")
    assert required_ordering_success == Decimal("0.975")
    assert required_ordering_success > Decimal("0.97")
    assert unknown_cases == Decimal("1008.00")
    assert int(required_analysts) == 2
    assert conflict_review_hours == Decimal("117.6")
    assert cancel_verification_hours == Decimal("50.4")
```

## 24) SDK reference block (lazy binder + runnable mock boundary)
```python
from dataclasses import dataclass
import json
from typing import Any, Callable, Protocol
from typing import Literal

@dataclass(frozen=True)
class NoticeDispatchTask:
    tenant_id: str
    business_scope_id: str
    advisory_id: str
    delivery_event_id: str
    revision_seq: int
    phase: Literal["initial", "update", "cancel"]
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

def build_notice_message(
    task: NoticeDispatchTask,
    message_factory: MessageFactory | None = None,
    binder: Callable[[], MessageFactory] | None = None,
) -> Any:
    for label, value in (
        ("tenant_id", task.tenant_id),
        ("business_scope_id", task.business_scope_id),
        ("advisory_id", task.advisory_id),
        ("delivery_event_id", task.delivery_event_id),
    ):
        if type(value) is not str or not value.strip():
            raise ValueError(f"invalid_{label}")
    if type(task.revision_seq) is not int or task.revision_seq <= 0:
        raise ValueError("invalid_revision_seq")
    if type(task.phase) is not str:
        raise ValueError("invalid_phase_type")
    if task.phase not in {"initial", "update", "cancel"}:
        raise ValueError("invalid_phase")
    message_id = _stable_id(
        [
            task.tenant_id,
            task.business_scope_id,
            task.advisory_id,
            task.delivery_event_id,
            str(task.revision_seq),
            task.phase,
            "notice-v2",
        ],
        "message_id",
    )
    session_id = _stable_id([task.tenant_id, task.business_scope_id, task.advisory_id], "session_id")
    factory = message_factory
    if factory is None:
        resolve_binder = binder or bind_servicebus_message
        factory = resolve_binder()
    return factory(
        body=task.payload_json,
        message_id=message_id,
        session_id=session_id,
        application_properties={
            "workflow_key": json.dumps(
                [task.tenant_id, task.business_scope_id, task.advisory_id, task.phase, str(task.revision_seq)],
                ensure_ascii=True,
                separators=(",", ":"),
            )
        },
    )

if __name__ == "__main__":
    factory_calls: list[dict[str, Any]] = []
    default_bind_calls = {"count": 0}
    default_factory_calls: list[dict[str, Any]] = []

    def fake_factory(**kwargs: Any) -> dict[str, Any]:
        factory_calls.append(kwargs)
        return kwargs

    base = NoticeDispatchTask("tenant-a", "scope-1", "adv-1", "evt-1", 1, "initial", '{"tenant":"a"}')
    update = NoticeDispatchTask("tenant-a", "scope-1", "adv-1", "evt-1", 1, "update", '{"tenant":"a"}')
    tenant_b = NoticeDispatchTask("tenant-b", "scope-1", "adv-1", "evt-1", 1, "initial", '{"tenant":"b"}')

    msg1 = build_notice_message(base, fake_factory)
    msg2 = build_notice_message(base, fake_factory)
    msg_update = build_notice_message(update, fake_factory)
    msg_b = build_notice_message(tenant_b, fake_factory)

    assert msg1["message_id"] == msg2["message_id"]
    assert msg1["message_id"] != msg_update["message_id"]  # phase separation
    assert msg1["message_id"] != msg_b["message_id"]       # tenant separation
    assert msg1["body"] == base.payload_json
    assert len(factory_calls) == 4

    def default_factory(**kwargs: Any) -> dict[str, Any]:
        default_factory_calls.append(kwargs)
        return kwargs

    def binder_spy() -> MessageFactory:
        default_bind_calls["count"] += 1
        return default_factory

    ok_default = NoticeDispatchTask("tenant-a", "scope-2", "adv-2", "evt-2", 2, "update", '{"ok":1}')
    default_msg = build_notice_message(ok_default, binder=binder_spy)
    assert default_bind_calls["count"] == 1
    assert len(default_factory_calls) == 1
    assert default_msg["body"] == ok_default.payload_json

    def advisory_for_session_len(target: int) -> str:
        n = 1
        while True:
            candidate = "a" * n
            size = len(json.dumps(["t", "scope", candidate], ensure_ascii=True, separators=(",", ":")))
            if size == target:
                return candidate
            if size > target:
                raise AssertionError("unreachable session length target")
            n += 1

    def delivery_for_message_len(target: int, phase: str = "initial") -> str:
        n = 1
        while True:
            candidate = "d" * n
            size = len(
                json.dumps(
                    ["t", "scope", "adv", candidate, "1", phase, "notice-v2"],
                    ensure_ascii=True,
                    separators=(",", ":"),
                )
            )
            if size == target:
                return candidate
            if size > target:
                raise AssertionError("unreachable message length target")
            n += 1

    advisory_128 = advisory_for_session_len(128)
    advisory_129 = advisory_for_session_len(129)
    assert len(_stable_id(["t", "scope", advisory_128], "session_id")) == 128
    try:
        _stable_id(["t", "scope", advisory_129], "session_id")
        raise AssertionError("expected session_id too long")
    except ValueError as ex:
        assert str(ex) == "session_id_too_long"

    delivery_128 = delivery_for_message_len(128)
    delivery_129 = delivery_for_message_len(129)
    assert len(_stable_id(["t", "scope", "adv", delivery_128, "1", "initial", "notice-v2"], "message_id")) == 128
    try:
        _stable_id(["t", "scope", "adv", delivery_129, "1", "initial", "notice-v2"], "message_id")
        raise AssertionError("expected message_id too long")
    except ValueError as ex:
        assert str(ex) == "message_id_too_long"

    before_bind = default_bind_calls["count"]
    before_default_factory = len(default_factory_calls)
    try:
        too_long_default = NoticeDispatchTask("t", "scope", "adv", delivery_129, 1, "initial", '{"bad":1}')
        build_notice_message(too_long_default, binder=binder_spy)
        raise AssertionError("expected message_id too long")
    except ValueError as ex:
        assert str(ex) == "message_id_too_long"
    assert default_bind_calls["count"] == before_bind
    assert len(default_factory_calls) == before_default_factory

    before_explicit = len(factory_calls)
    try:
        too_long_explicit = NoticeDispatchTask("tenant-a", "scope-3", "adv", delivery_129, 1, "cancel", '{"bad":1}')
        build_notice_message(too_long_explicit, fake_factory)
        raise AssertionError("expected id too long")
    except ValueError as ex:
        assert str(ex) in {"message_id_too_long", "session_id_too_long"}
    assert len(factory_calls) == before_explicit

    before_bind = default_bind_calls["count"]
    before_default_factory = len(default_factory_calls)
    try:
        invalid_phase_default = NoticeDispatchTask("tenant-a", "scope-4", "adv-4", "evt-4", 1, "INVALID", '{"bad":2}')  # type: ignore[arg-type]
        build_notice_message(invalid_phase_default, binder=binder_spy)
        raise AssertionError("expected invalid phase")
    except ValueError as ex:
        assert str(ex) == "invalid_phase"
    assert default_bind_calls["count"] == before_bind
    assert len(default_factory_calls) == before_default_factory
```
- Boundary note:
  - mock validates contract-shape and idempotent key behavior only;
  - it does not claim live SDK interoperability or cloud connectivity verification.

## 25) Source readability checks (fetched on 2026-12-22)
- Microsoft official docs (readable):
  1. Azure Service Health overview  
     `https://learn.microsoft.com/en-us/azure/service-health/overview`
  2. Azure Service Health notification properties  
     `https://learn.microsoft.com/en-us/azure/service-health/service-health-notifications-properties`
  3. Azure Resource Health overview  
     `https://learn.microsoft.com/en-us/azure/service-health/resource-health-overview`
  4. Create activity log / service health / resource health alert rule  
     `https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-activity-log-alert-rule`
  5. Action Groups in Azure Monitor  
     `https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups`
  6. Azure Resource Graph overview  
     `https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview`
  7. Azure Activity Log event schema  
     `https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log-schema`
- Readability boundary:
  - `https://learn.microsoft.com/en-us/azure/service-health/service-notifications` returned 404 during this run; this FAQ uses `service-health-notifications-properties` and monitor alert-rule docs as authoritative path references instead.

## 26) Conclusion
- This guide is about **planned-maintenance notice governance**: authority separation, trusted impact mapping, revision/cancel correctness, freeze-window conflict routing, and human-approved communication drafts.
- Route A is preferred when deterministic governance is mandatory, but Route B/Route C remain valid with explicit `unknown/RFI` boundaries and contract evidence.
- The architecture explicitly avoids autonomous approval authority: Foundry can draft and summarize, while humans own final change and notification decisions.
