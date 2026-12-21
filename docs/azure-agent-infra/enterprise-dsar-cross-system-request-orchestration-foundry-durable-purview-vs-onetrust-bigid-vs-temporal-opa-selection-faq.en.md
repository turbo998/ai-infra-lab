# Enterprise DSAR cross-system request orchestration selection FAQ: Route A (`Foundry` read-only evidence summarization + `Durable Functions`/`Logic Apps` orchestration + `Entra ID` requester binding + replaceable metadata discovery adapter + source-specific executors) vs Route B (`OneTrust`/`BigID`) vs Route C (`Temporal` + `OPA` + custom connectors) vs Route D (email/spreadsheet relay)

> 🌐 **Language / 语言切换**: **[🇬🇧 English (current)](enterprise-dsar-cross-system-request-orchestration-foundry-durable-purview-vs-onetrust-bigid-vs-temporal-opa-selection-faq.en.md)** | **[🇨🇳 中文版](enterprise-dsar-cross-system-request-orchestration-foundry-durable-purview-vs-onetrust-bigid-vs-temporal-opa-selection-faq.md)** | **[📚 Back to catalog](README.en.md)**

## 1) Executive summary
- This guide targets enterprise **data subject rights request** orchestration (`access export`, `delete`, and `rectification support`) across CRM, support, employee, and SaaS sources.
- Core constraint: this is **not** an autonomous delete engine. Legal/privacy decisions and hold conflicts require explicit human/legal approval gates.
- In this synthetic planning envelope, Route A is often a practical baseline when Azure identity, eventing, and governance are already standardized.
- Route B (`OneTrust`/`BigID`) can be strong for packaged privacy workflows, but capability depth and pricing details remain `unknown` until RFI/POC and contract scope mapping.
- Route C (`Temporal + OPA + custom connectors`) is suitable for organizations with mature platform engineering and long-term connector ownership.
- Route D (email+spreadsheet forwarding) is an interim anti-pattern for regulated workloads.

## 2) Scope and hard boundaries
- This FAQ covers request lifecycle orchestration, state tracking, and source-by-source execution evidence.
- The model does **not** decide legal basis by itself and does **not** execute irreversible deletion without policy/human gates.
- Requester identity and request purpose binding must be validated before any sensitive-source read.
- Legal hold or retention conflicts must block deletion and move to legal/privacy review.
- Access export and erase are separate tracks and can complete independently per source.
- `partial`, `timeout`, and `unknown` source outcomes must not be collapsed into full request completion.
- Jurisdiction timelines are policy inputs confirmed by legal teams; this guide does not encode one global statutory number.

## 3) Canonical DSAR lifecycle
1. Intake request and normalize request intent (`access`, `delete`, `correct`).
2. Verify requester identity and bind approved purpose/context.
3. Check legal hold and retention policy conflicts.
4. Discover relevant sources and map source-specific actions.
5. Execute source actions per connector (`export`, `delete`, `no-action`, `manual`).
6. Collect per-source receipts and evidence timeline.
7. Evaluate aggregate state (`completed`, `partial_completed`, `blocked`, `expired`).
8. Produce auditable response package for privacy/legal closure.

## 4) Control-plane vs data-plane boundaries
- **Control plane**:
  - Identity and requester verification policy (`Entra ID`, step-up auth context).
  - Policy definitions (hold precedence, retention exceptions, approval authority bands).
  - Release/version governance for orchestration definitions and connector contracts.
- **Runtime data plane**:
  - Request orchestrator (`Durable Functions`/`Logic Apps`/`Temporal`).
  - Event transport and retries (`Service Bus` or equivalent).
  - Authoritative DSAR request state store and evidence ledger.
  - Source executors and API adapters (CRM/helpdesk/HRIS/SaaS-specific actions).
  - Metadata discovery adapter (using available Purview security/compliance and existing catalog sources) as discovery support, not universal delete execution.
- **Human/legal plane**:
  - Privacy/legal approval and conflict resolution queue.
  - Manual adjudication for hold conflicts and unverified identity.

## 5) 12-dimension route comparison matrix
- **Commercial-platform evidence boundary (unverified until RFI/POC)**: Route B descriptors below are design-time assumptions and public-positioning summaries, not product-proof claims for this exact cross-source DSAR lifecycle.

| Dimension | Route A: Foundry + Durable/Logic + Entra + metadata discovery adapter + source executors | Route B: OneTrust/BigID | Route C: Temporal + OPA + custom connectors | Route D: email/spreadsheet relay |
|---|---|---|---|---|
| 1. Identity-before-data guard | Strong, explicit orchestration gate | Medium-strong, workflow-template dependent | Strong if engineered | Weak/manual |
| 2. Hold/retention conflict handling | Strong explicit branch + legal queue | Medium-strong, product policy model dependent | Strong with policy engine | Weak |
| 3. Per-source receipt tracking | Strong event/state model | Medium, product reporting-depth dependent | Strong if connector contracts are strict | Weak, fragmented |
| 4. Partial completion semantics | Strong with explicit aggregate states | Medium | Strong | Weak |
| 5. Retry/idempotency controls | Strong with deterministic keys | Medium, implementation dependent | Strong if implemented | Weak |
| 6. Cross-source extensibility | Strong adapter pattern | Medium-vendor-bounded | Strong | Weak |
| 7. Legal/audit traceability | Strong timeline and immutable state events | Medium-strong | Strong | Weak |
| 8. Ops complexity | Medium | Low-medium | High | Medium-high hidden toil |
| 9. Cost transparency | High cloud-metered | `unknown` quote-driven | Medium-high self-metered | Low labor-heavy |
| 10. Time-to-first-value | Medium | High for packaged starts | Medium-low | Medium but low control quality |
| 11. Regulatory adaptability | Strong with explicit policy versioning | Medium-strong | Strong with governance effort | Weak |
| 12. Best fit | Azure-governed enterprises needing explicit lifecycle control | Teams preferring packaged privacy workflows | Platform-heavy teams with connector ownership | Temporary bridge only |

## 6) Route A reference profile
- Foundry usage is constrained to read-only classification/evidence summarization and operator assist text.
- Durable workflow enforces terminal states and legal/privacy review checkpoints.
- Entra identity binding gates sensitive source access.
- The metadata discovery adapter supports source discovery/classification; greenfield deployment does not require creating new Purview Data Map accounts, and existing Data Map usage is transitional within migration windows; source actions still run in source-specific systems/connectors.
- Benefits:
  - Deterministic lifecycle and per-source evidence.
  - Explicit branch handling for hold conflicts and partial outcomes.
  - Strong fit for organizations already operating Azure policy and identity governance.

## 7) Route B reference profile (commercial privacy workflow suites)
- Public positioning indicates strong DSR workflow orientation and governance dashboards.
- Unknowns that usually require RFI/POC:
  - Connector-depth for all required systems.
  - Delete-action semantics and failure compensations per source.
  - Contracted pricing decomposition for volume tiers and custom integrations.
- Recommendation:
  - Keep capability claims `unknown` when not contractually verified.
  - Avoid ranking solely from marketing positioning.

## 8) Route C reference profile (self-managed orchestration + policy engine)
- `Temporal` for durable orchestration and replayable state transitions.
- `OPA` for policy decisions around hold precedence and delete eligibility.
- Custom connectors for each source action.
- Tradeoff:
  - Maximum control and portability.
  - Highest sustained engineering and connector maintenance burden.

## 9) Route D anti-pattern profile
- Email chains and spreadsheets as request trackers create weak provenance and inconsistent branch handling.
- Common failure modes:
  - Identity checks not consistently enforced before source lookups.
  - Hold conflicts handled ad hoc.
  - Partial source failures accidentally marked completed.

## 10) Mermaid architecture (server-side request plan before any source action)
```mermaid
flowchart LR
  subgraph CP[Control plane]
    P[Policy registry: hold, retention, approval matrix]
    RP[Server request-plan store: identity, purpose, operation, policy version, expected sources]
    V[Workflow and connector version governance]
  end

  subgraph DP[Runtime data plane]
    G[Ingress gateway and request normalization]
    H[Server gate: identity, purpose, approval, version, hold]
    O[Durable/Logic orchestration runtime]
    S[Per-source state ledger + evidence ledger]
    D[Metadata discovery adapter]
    W[Source-action worker-side gate: identity, purpose, approval, revocation, hold]
    X[Source action executors: CRM, support, HRIS, SaaS]
    R[Per-source receipt aggregator]
    E[Controlled staging for access-export package]
    A["Foundry assistant (read-only summary)"]
  end

  subgraph HP[Human/legal plane]
    L[Legal approval queue]
    PR[Privacy operations approval queue]
  end

  P --> H
  RP --> H
  V --> O
  G --> H
  H -->|Pass| O
  H -->|Reject| S
  O --> D
  O --> W
  W --> X
  X --> R
  R --> S
  O --> S
  O --> E
  O --> L
  O --> PR
  A --> O
```

## 11) Mermaid workflow (terminal/wait states aligned with final state model)
```mermaid
flowchart TD
  A[Request received] --> B[Load server request plan and validate identity, purpose, approvals]
  B -->|Missing plan or approval| T1([Terminal: blocked_unapproved_plan])
  B -->|Pass| C[Validate revocation, expiry, policy version]
  C -->|Fail| T2([Terminal: revoked_or_policy_mismatch_or_expired])
  C -->|Pass| D{Operation type}
  D -->|erase| E[Pre-dispatch hold and retention gate]
  E -->|Conflict| T3([Terminal: blocked_legal_hold_conflict])
  E -->|Pass| F[Dispatch source-action commands from expected_sources]
  D -->|access_export| F
  F --> G[Receive per-source receipts and update state ledger]
  G --> H{All expected_sources are ok?}
  H -->|No| W[[Wait for trusted follow-up receipts]]
  W --> G
  H -->|Yes + access_export| J[Move to ready_for_delivery and stage export package]
  J --> K{Delivery re-validation pass?}
  K -->|Pass| T4([Terminal: completed_access_export])
  K -->|Fail| T7([Terminal: delivery_blocked_*_manual_review])
  H -->|Yes + erase| T5([Terminal: completed_erase])
  W -->|Request revoked| T6([Terminal: revoked_after_partial])
  T6 -.note.-> N[Already-effective actions are not auto-reversible]
```

## 12) Quantitative Q&A #1: what request volume supports dedicated orchestration lanes?
| Parameter | Value | Unit | Type |
|---|---:|---|---|
| RequestsPerMonth | 18,000 | requests/month | synthetic |
| ManualMinutesSavedPerRequest | 7.5 | minutes/request | synthetic |
| LoadedRatePerHour | 58 | USD/hour | synthetic |
| MonthlyProgramIncrement | 82,000 | USD/month | synthetic sensitivity input |

- Equations:
  - `SavingsPerRequest = ManualMinutesSavedPerRequest / 60 * LoadedRatePerHour = 7.25 USD`
  - `MonthlySavings = RequestsPerMonth * SavingsPerRequest = 130,500 USD`
  - `BreakEvenRequests = ceil(MonthlyProgramIncrement / SavingsPerRequest) = 11,311 requests/month`
- Interpretation:
  - With these synthetic inputs, `18,000` exceeds break-even volume.
  - `MonthlyProgramIncrement` is a sensitivity assumption and not a direct derivation from Section 17 route totals.

## 13) Quantitative Q&A #2: how many privacy-ops review seats are needed?
- Formula:
  - `RequiredSeats = ceil((RequestsPerMonth * HumanTouchRate * AvgReviewMinutes) / (WorkingDays * MinutesPerSeatPerDay * UtilizationCap))`
- Synthetic example:
  - `RequestsPerMonth=18,000`
  - `HumanTouchRate=0.28`
  - `AvgReviewMinutes=6.2`
  - `WorkingDays=22`
  - `MinutesPerSeatPerDay=390`
  - `UtilizationCap=0.78`
  - `RequiredSeats = ceil(18000*0.28*6.2/(22*390*0.78)) = ceil(4.669176976869...) = 5`

## 14) Quantitative Q&A #3: what is legal-hold conflict handling workload?
- Formula:
  - `HoldConflictCases = RequestsPerMonth * HoldConflictRate`
  - `HoldReviewHours = HoldConflictCases * HoldReviewMinutes / 60`
- Synthetic example:
  - `RequestsPerMonth=18,000`
  - `HoldConflictRate=0.11`
  - `HoldReviewMinutes=14`
  - `HoldReviewHours = 18,000 * 0.11 * 14 / 60 = 462.0 hours/month`

## 15) Quantitative Q&A #4: how much partial completion is expected under source instability?
- Formula:
  - `PartialRequests = RequestsPerMonth * PartialRate`
  - `FollowupHours = PartialRequests * FollowupMinutes / 60`
- Synthetic example:
  - `RequestsPerMonth=18,000`
  - `PartialRate=0.09`
  - `FollowupMinutes=11`
  - `FollowupHours = 18,000 * 0.09 * 11 / 60 = 297.0 hours/month`

## 16) Quantitative Q&A #5: what duplicate suppression value comes from idempotency keys?
- Formula:
  - `DuplicateAttempts = RequestsPerMonth * ReplayCollisionRate`
  - `BlockedDuplicateActions = DuplicateAttempts * BlockRate`
- Synthetic example:
  - `RequestsPerMonth=18,000`
  - `ReplayCollisionRate=0.017`
  - `BlockRate=0.996`
  - `BlockedDuplicateActions = 18,000 * 0.017 * 0.996 = 304.776 actions/month`

## 17) Three-year TCO planning table (independent synthetic placeholders)
- Values are synthetic planning placeholders, not provider quotes and not measured production telemetry.

| Line item (independent synthetic placeholder) | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| Platform/runtime budget placeholder | 510,000 | `unknown` | 360,000 | 120,000 |
| Integration labor placeholder | 420,000 | 260,000 | 610,000 | 410,000 |
| Ops labor placeholder | 450,000 | 320,000 | 640,000 | 790,000 |
| Incident/rework placeholder | 210,000 | 280,000 | 310,000 | 980,000 |
| **3-year total** | **1,590,000** | **`unknown`** | **1,920,000** | **2,300,000** |

- Disclosure:
  - Route B remains `unknown` without contract-grade pricing decomposition.
  - These placeholders alone do not prove universal vendor superiority.

## 18) Assumption-boundary note for ROI and cost comparisons
- Keep scenario assumptions explicitly separated:
  - Section 12 uses `MonthlyProgramIncrement` as a sensitivity variable.
  - Section 17 provides independent planning placeholders.
- Do not merge these into one implicit cost model unless legal/finance-approved baselines are aligned.

## 19) Enterprise scenario A: B2C marketplace customer-rights requests
- Characteristics:
  - High request volume across CRM, ticketing, and marketing systems.
  - Frequent identity mismatch attempts.
  - Regulatory scrutiny on request timelines and proof packages.
- Emphasis:
  - Strong requester verification before any source lookup.
  - Source-by-source receipts and partial-state transparency.

## 20) Enterprise scenario B: employee and contractor records across HRIS and ITSM
- Characteristics:
  - Overlapping identities across HRIS, ITSM, and collaboration tools.
  - Retention/legal hold conflicts are common.
  - Access export and delete have different legal paths.
- Emphasis:
  - Hold-conflict branch with legal queue and terminal blocked states.
  - Distinct lifecycle tracks for export vs erase actions.

## 21) Day-0 implementation checklist
1. Define canonical request states and terminal conditions.
2. Define requester identity verification evidence model.
3. Define hold precedence and retention conflict policy gates.
4. Define per-source action contracts and receipt schema.
5. Define idempotency keys (`tenant`, `request`, `source`, `policy_version`).
6. Define revocation and policy-version change revalidation steps.
7. Define partial-completion response packaging.
8. Define mandatory observability fields per state transition.
9. Run replay and duplicate-event fault injection in offline simulation.
10. Publish explicit “no autonomous irreversible delete” policy statement.

## 22) Day-2 operations checklist
1. Review unverified-identity rejection trends weekly.
2. Review hold-conflict backlog and SLA risk weekly.
3. Audit partial completion root causes by source monthly.
4. Verify idempotency suppression effectiveness monthly.
5. Recompute synthetic assumptions and compare to observed telemetry quarterly.
6. Revalidate connector contracts when source APIs change.
7. Re-run revocation/policy-change drill scenarios.
8. Validate legal evidence package completeness before closure.
9. Review timeout thresholds and retry budgets.
10. Update authority matrix after policy/legal updates.

## 23) Offline dry-run demo (minimal trusted request plan + per-source state machine + formula assertions)
```python
from dataclasses import dataclass
from datetime import datetime, timedelta
from decimal import Decimal, ROUND_CEILING, getcontext
import json
from typing import Literal

getcontext().prec = 50
ALLOWED_OPERATIONS = {"access_export", "erase"}
ALLOWED_RECEIPT_STATUS = {"ok", "timeout", "failed", "unknown"}

@dataclass(frozen=True)
class RequestPlan:
    tenant_id: str
    request_id: str
    operation: str
    approved_policy_version: str
    expected_sources: tuple[str, ...]
    identity_verified: bool
    purpose_bound: bool
    legal_privacy_approved: bool
    legal_hold_conflict: bool
    revoked: bool
    expires_at: datetime

@dataclass(frozen=True)
class DSAREvent:
    tenant_id: str
    request_id: str
    event_id: str
    operation: str
    policy_version: str
    source_receipts: dict[str, str]

class DSAREngine:
    def __init__(self) -> None:
        self.plans: dict[tuple[str, str, str], RequestPlan] = {}
        self.source_state: dict[tuple[str, str, str], dict[str, str]] = {}
        self.ready_for_delivery: set[tuple[str, str, str]] = set()
        self.completed_requests: set[tuple[str, str, str]] = set()
        self.seen_events: set[tuple[str, str]] = set()
        self.dispatched_commands: set[str] = set()
        self.audit: list[tuple[str, str]] = []
        self.outbox: list[tuple[str, str, str, str]] = []
        self.queued_command_count = 0

    @staticmethod
    def _request_key(tenant_id: str, request_id: str, operation: str) -> tuple[str, str, str]:
        return (tenant_id, request_id, operation)

    @staticmethod
    def _is_strict_bool(value: object) -> bool:
        return type(value) is bool

    def register_plan(self, plan: RequestPlan) -> None:
        if plan.operation not in ALLOWED_OPERATIONS:
            raise ValueError("invalid_plan_operation")
        for field_name in ("identity_verified", "purpose_bound", "legal_privacy_approved", "legal_hold_conflict", "revoked"):
            if not self._is_strict_bool(getattr(plan, field_name)):
                raise ValueError(f"invalid_{field_name}_type")
        if not plan.expected_sources or any((not isinstance(s, str) or not s.strip()) for s in plan.expected_sources):
            raise ValueError("invalid_expected_sources")

        key = self._request_key(plan.tenant_id, plan.request_id, plan.operation)
        existing = self.plans.get(key)
        if existing is None:
            self.plans[key] = plan
            self.source_state[key] = {source: "pending" for source in plan.expected_sources}
            return
        if existing == plan:
            return
        raise ValueError("conflicting_plan_update_requires_manual_review")

    def _validate_event_shape(self, e: DSAREvent) -> str | None:
        if not isinstance(e.operation, str):
            return "invalid_operation_type"
        if e.operation not in ALLOWED_OPERATIONS:
            return "invalid_operation"
        if not isinstance(e.event_id, str) or not e.event_id.strip():
            return "invalid_event_id_type"
        if not isinstance(e.policy_version, str) or not e.policy_version.strip():
            return "invalid_policy_version_type"
        if not isinstance(e.source_receipts, dict):
            return "invalid_source_receipts_shape"
        for source, status in e.source_receipts.items():
            if not isinstance(source, str) or not source.strip():
                return "invalid_source_key"
            if not isinstance(status, str):
                return "invalid_receipt_status_type"
            if status not in ALLOWED_RECEIPT_STATUS:
                return "invalid_receipt_status"
        return None

    @staticmethod
    def _command_id(tenant_id: str, request_id: str, operation: str, source: str) -> str:
        value = json.dumps([tenant_id, request_id, source, operation, "cmd-v1"], ensure_ascii=True, separators=(",", ":"))
        if len(value) > 128:
            raise ValueError("command_id_too_long")
        return value

    @staticmethod
    def _worker_gate(plan: RequestPlan, now: datetime) -> str | None:
        if now >= plan.expires_at:
            return "worker_gate_expired_request"
        if plan.revoked:
            return "worker_gate_revoked_request"
        if not plan.identity_verified or not plan.purpose_bound or not plan.legal_privacy_approved:
            return "worker_gate_blocked_unapproved_plan"
        if plan.operation == "erase" and plan.legal_hold_conflict:
            return "worker_gate_blocked_legal_hold_conflict"
        return None

    def _prevalidate_fanout_command_ids(self, plan: RequestPlan) -> list[tuple[str, str]]:
        return [
            (source, self._command_id(plan.tenant_id, plan.request_id, plan.operation, source))
            for source in plan.expected_sources
        ]

    def _dispatch_once(self, plan: RequestPlan, command_pairs: list[tuple[str, str]]) -> None:
        for source, command_id in command_pairs:
            if command_id in self.dispatched_commands:
                continue
            self.dispatched_commands.add(command_id)
            self.outbox.append((plan.tenant_id, plan.request_id, source, command_id))
            self.queued_command_count += 1

    def process(self, e: DSAREvent, now: datetime) -> str:
        shape_error = self._validate_event_shape(e)
        if shape_error:
            self.audit.append((e.request_id, shape_error))
            return shape_error

        key = self._request_key(e.tenant_id, e.request_id, e.operation)
        plan = self.plans.get(key)
        if plan is None:
            other_ops = [k for k in self.plans.keys() if k[0] == e.tenant_id and k[1] == e.request_id and k[2] != e.operation]
            reason = "operation_conflict" if other_ops else "blocked_unapproved_plan"
            self.audit.append((e.request_id, reason))
            return reason
        if key in self.completed_requests:
            self.audit.append((e.request_id, "request_already_completed"))
            return "request_already_completed"

        if e.policy_version != plan.approved_policy_version:
            self.audit.append((e.request_id, "policy_version_conflict"))
            return "policy_version_conflict"
        if now >= plan.expires_at:
            self.audit.append((e.request_id, "expired_request"))
            return "expired_request"
        if plan.revoked:
            self.audit.append((e.request_id, "revoked_request"))
            return "revoked_request"
        if not plan.identity_verified or not plan.purpose_bound or not plan.legal_privacy_approved:
            self.audit.append((e.request_id, "blocked_unapproved_plan"))
            return "blocked_unapproved_plan"
        if plan.operation == "erase" and plan.legal_hold_conflict:
            self.audit.append((e.request_id, "blocked_legal_hold_conflict"))
            return "blocked_legal_hold_conflict"

        state = self.source_state[key]
        for source in e.source_receipts.keys():
            if source not in state:
                self.audit.append((e.request_id, "invalid_receipt_source_scope"))
                return "invalid_receipt_source_scope"

        try:
            command_pairs = self._prevalidate_fanout_command_ids(plan)
        except ValueError as ex:
            self.audit.append((e.request_id, str(ex)))
            return str(ex)

        tenant_event = (e.tenant_id, e.event_id)
        if tenant_event in self.seen_events:
            self.audit.append((e.request_id, "duplicate_event_replay_ignored"))
            return "duplicate_event_replay_ignored"
        self.seen_events.add(tenant_event)

        worker_gate_error = self._worker_gate(plan, now)
        if worker_gate_error:
            self.audit.append((e.request_id, worker_gate_error))
            return worker_gate_error

        self._dispatch_once(plan, command_pairs)

        for source, status in e.source_receipts.items():
            if state[source] == "ok":
                continue
            state[source] = status

        all_ok = all(status == "ok" for status in state.values())
        if all_ok:
            if plan.operation == "access_export":
                self.ready_for_delivery.add(key)
                result = "ready_for_delivery_access_export"
            else:
                result = "completed_erase"
                self.completed_requests.add(key)
            self.audit.append((e.request_id, result))
            return result
        self.audit.append((e.request_id, "partial_completed"))
        return "partial_completed"

    def deliver_export(self, tenant_id: str, request_id: str, policy_version: str, now: datetime) -> str:
        key = self._request_key(tenant_id, request_id, "access_export")
        plan = self.plans.get(key)
        if plan is None:
            return "delivery_plan_not_found"
        if key not in self.ready_for_delivery:
            return "delivery_not_ready"
        if policy_version != plan.approved_policy_version:
            return "delivery_blocked_policy_version_conflict"
        worker_gate_error = self._worker_gate(plan, now)
        if worker_gate_error:
            return f"delivery_blocked_{worker_gate_error}"

        self.ready_for_delivery.remove(key)
        self.completed_requests.add(key)
        self.audit.append((request_id, "completed_access_export"))
        return "completed_access_export"

if __name__ == "__main__":
    now = datetime(2026, 12, 22, 2, 0, 0)
    engine = DSAREngine()
    engine.register_plan(RequestPlan("t1", "REQ-1", "access_export", "v3", ("crm",), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-2", "erase", "v3", ("crm",), True, True, True, True, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-3", "access_export", "v3", ("crm", "itsm"), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t2", "REQ-9", "access_export", "v3", ("crm",), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-5", "access_export", "v3", ("crm",), True, True, True, False, False, now))
    engine.register_plan(RequestPlan("t1", "REQ-6", "erase", "v3", ("crm",), True, True, True, False, True, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-7", "access_export", "v3", ("crm", "itsm"), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-10", "access_export", "v3", ("crm", "itsm"), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-11", "access_export", "v3", ("crm",), True, True, True, False, False, now + timedelta(hours=8)))

    cases = [
        ("hold_blocks_erase", DSAREvent("t1", "REQ-2", "e2", "erase", "v3", {"crm": "ok"}), "blocked_legal_hold_conflict"),
        ("partial_source_failure", DSAREvent("t1", "REQ-3", "e3", "access_export", "v3", {"crm": "ok", "itsm": "failed"}), "partial_completed"),
        ("partial_followup_to_ready", DSAREvent("t1", "REQ-3", "e4", "access_export", "v3", {"itsm": "ok"}), "ready_for_delivery_access_export"),
        ("same_event_replay", DSAREvent("t1", "REQ-3", "e4", "access_export", "v3", {"itsm": "ok"}), "duplicate_event_replay_ignored"),
        ("same_event_cross_tenant_ok", DSAREvent("t2", "REQ-9", "e4", "access_export", "v3", {"crm": "ok"}), "ready_for_delivery_access_export"),
        ("expired_request", DSAREvent("t1", "REQ-5", "e5", "access_export", "v3", {"crm": "ok"}), "expired_request"),
        ("revoked_request", DSAREvent("t1", "REQ-6", "e6", "erase", "v3", {"crm": "ok"}), "revoked_request"),
        ("operation_conflict", DSAREvent("t1", "REQ-7", "e7", "erase", "v3", {"crm": "ok"}), "operation_conflict"),
        ("unknown_or_missing_source_keeps_partial", DSAREvent("t1", "REQ-10", "e10", "access_export", "v3", {"crm": "ok"}), "partial_completed"),
        ("policy_version_conflict", DSAREvent("t1", "REQ-10", "e11", "access_export", "v2", {"itsm": "ok"}), "policy_version_conflict"),
        ("invalid_operation_delete", DSAREvent("t1", "REQ-11", "e12", "delete", "v3", {"crm": "ok"}), "invalid_operation"),
        ("invalid_receipt_status_type", DSAREvent("t1", "REQ-11", "e13", "access_export", "v3", {"crm": []}), "invalid_receipt_status_type"),  # type: ignore[dict-item]
        ("invalid_receipt_source_scope", DSAREvent("t1", "REQ-11", "e14", "access_export", "v3", {"erp": "ok"}), "invalid_receipt_source_scope"),
    ]

    for label, event, expected in cases:
        got = engine.process(event, now)
        print(label, got)
        assert got == expected, f"{label}: expected {expected}, got {got}"

    # strict bool guard at trusted plan registration
    try:
        engine.register_plan(RequestPlan("tX", "REQ-X", "access_export", "v3", ("crm",), "false", True, True, False, False, now + timedelta(hours=8)))  # type: ignore[arg-type]
        raise AssertionError("invalid identity_verified type not rejected")
    except ValueError as ex:
        assert str(ex) == "invalid_identity_verified_type"

    # plan replay remains idempotent; conflicting update is explicitly rejected
    req3_key = ("t1", "REQ-3", "access_export")
    req3_state_before = dict(engine.source_state[req3_key])
    engine.register_plan(RequestPlan("t1", "REQ-3", "access_export", "v3", ("crm", "itsm"), True, True, True, False, False, now + timedelta(hours=8)))
    assert engine.source_state[req3_key] == req3_state_before
    try:
        engine.register_plan(RequestPlan("t1", "REQ-3", "access_export", "v4", ("crm", "itsm"), True, True, True, False, False, now + timedelta(hours=8)))
        raise AssertionError("conflicting plan update not rejected")
    except ValueError as ex:
        assert str(ex) == "conflicting_plan_update_requires_manual_review"
    assert engine.source_state[req3_key] == req3_state_before

    # access_export separates ready_for_delivery and final delivery gate completion
    assert engine.deliver_export("t1", "REQ-3", "v3", now) == "completed_access_export"
    assert engine.process(DSAREvent("t1", "REQ-3", "e4b", "access_export", "v3", {}), now) == "request_already_completed"
    assert engine.deliver_export("t1", "REQ-3", "v3", now) == "delivery_not_ready"
    assert engine.deliver_export("t2", "REQ-9", "v2", now) == "delivery_blocked_policy_version_conflict"

    # command_id ambiguity guard for delimiter-like tenant/request values
    engine.register_plan(RequestPlan("a|b", "c", "access_export", "v3", ("crm",), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("a", "b|c", "access_export", "v3", ("crm",), True, True, True, False, False, now + timedelta(hours=8)))
    assert engine.process(DSAREvent("a|b", "c", "pipe-1", "access_export", "v3", {"crm": "ok"}), now) == "ready_for_delivery_access_export"
    assert engine.process(DSAREvent("a", "b|c", "pipe-2", "access_export", "v3", {"crm": "ok"}), now) == "ready_for_delivery_access_export"
    pipe_ids = [cmd for (t, r, s, cmd) in engine.outbox if (t, r, s) in {("a|b", "c", "crm"), ("a", "b|c", "crm")}]
    assert len(pipe_ids) == 2 and len(set(pipe_ids)) == 2

    # fan-out prevalidation: one oversized source command_id must not cause partial dispatch or seen_event writes
    before_outbox = len(engine.outbox)
    before_queued = engine.queued_command_count
    before_seen = len(engine.seen_events)
    engine.register_plan(RequestPlan("t-long", "REQ-LONG", "access_export", "v3", ("crm", "x" * 130), True, True, True, False, False, now + timedelta(hours=8)))
    long_event = DSAREvent("t-long", "REQ-LONG", "e-long", "access_export", "v3", {"crm": "ok"})
    assert engine.process(long_event, now) == "command_id_too_long"
    assert engine.process(long_event, now) == "command_id_too_long"
    assert len(engine.outbox) == before_outbox
    assert engine.queued_command_count == before_queued
    assert len(engine.seen_events) == before_seen

    # executable assertions for the 5 quantitative Q&As (synthetic)
    req = Decimal("18000")
    savings_per_request = Decimal("7.5") / Decimal("60") * Decimal("58")
    monthly_savings = req * savings_per_request
    break_even = int((Decimal("82000") / savings_per_request).to_integral_value(rounding=ROUND_CEILING))
    seats_ratio = (req * Decimal("0.28") * Decimal("6.2")) / (Decimal("22") * Decimal("390") * Decimal("0.78"))
    required_seats = int(seats_ratio.to_integral_value(rounding=ROUND_CEILING))
    hold_review_hours = req * Decimal("0.11") * Decimal("14") / Decimal("60")
    followup_hours = req * Decimal("0.09") * Decimal("11") / Decimal("60")
    blocked_duplicate_actions = req * Decimal("0.017") * Decimal("0.996")

    assert savings_per_request == Decimal("7.25")
    assert monthly_savings == Decimal("130500.00")
    assert break_even == 11311
    assert str(seats_ratio).startswith("4.669176976869")
    assert required_seats == 5
    assert hold_review_hours == Decimal("462")
    assert followup_hours == Decimal("297")
    assert blocked_duplicate_actions == Decimal("304.776")

    # no re-dispatch for already-successful source actions; no dispatch on policy conflict/shape errors
    assert engine.queued_command_count == 7, f"expected 7 queued commands, got {engine.queued_command_count}"
    assert len({cmd for (_, _, _, cmd) in engine.outbox}) == engine.queued_command_count
    print("queued_command_count", engine.queued_command_count)
    print("audit_rows", len(engine.audit))
    print("formula_assertions_ok", seats_ratio)
```
- Boundary:
  - Pure in-memory demo only.
  - No cloud calls.
  - No real personal data actions.
  - No irreversible delete execution.
  - Counter represents queued source-action commands only; it is not external side-effect completion count.
  - Production source workers must re-check identity, purpose, approval, revocation, and hold before side effects.
  - Revocation blocks future actions only and does not auto-reverse already effective deletion.

## 24) SDK adapter example (lazy binding + stable command IDs for multi-source fan-out)
```python
from dataclasses import dataclass
import json
from typing import Any, Protocol
from typing import Literal

@dataclass(frozen=True)
class SourceActionRecord:
    tenant_id: str
    request_id: str
    source_id: str
    event_id: str
    operation: Literal["access_export", "erase"]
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

def build_source_action_message(rec: SourceActionRecord, message_factory: MessageFactory | None = None) -> Any:
    message_factory = message_factory or bind_servicebus_message()
    message_id = _stable_id([rec.tenant_id, rec.request_id, rec.source_id, rec.operation, "cmd-v1"], "message_id")
    session_id = _stable_id([rec.tenant_id, rec.request_id, rec.operation], "session_id")
    return message_factory(
        body=rec.payload_json,
        message_id=message_id,
        session_id=session_id,
        application_properties={"business_key": json.dumps([rec.tenant_id, rec.request_id, rec.operation], ensure_ascii=True, separators=(",", ":"))},
    )

if __name__ == "__main__":
    captured: dict[str, Any] = {}
    calls = {"n": 0}
    def fake_factory(**kwargs: Any) -> dict[str, Any]:
        calls["n"] += 1
        captured.update(kwargs)
        return {"mock": True, **kwargs}

    crm = SourceActionRecord("tenant-a", "REQ-22", "crm", "ingress-e", "access_export", "{\"operation\":\"access_export\"}")
    itsm = SourceActionRecord("tenant-a", "REQ-22", "itsm", "ingress-e", "access_export", "{\"operation\":\"access_export\"}")
    msg1 = build_source_action_message(crm, fake_factory)
    msg2 = build_source_action_message(itsm, fake_factory)
    msg1_retry = build_source_action_message(crm, fake_factory)

    assert msg1["message_id"] != msg2["message_id"]  # no collision between source actions
    assert msg1["message_id"] == msg1_retry["message_id"]  # stable on retry
    assert msg1["session_id"] == msg2["session_id"]
    assert captured["body"] == "{\"operation\":\"access_export\"}"
    assert calls["n"] == 3

    before_errors = calls["n"]
    try:
        build_source_action_message(SourceActionRecord("t"*60, "r"*60, "s"*20, "evt", "erase", "{\"operation\":\"erase\"}"), fake_factory)
        raise AssertionError("expected message_id/session_id length rejection")
    except ValueError as ex:
        assert str(ex) in {"message_id_too_long", "session_id_too_long"}
    assert calls["n"] == before_errors  # no factory side effect on reject
    print("sdk_adapter_mock_call_ok")
```
- Notes:
  - `message_id` is transport command identity per source action, not business authorization identity.
  - `session_id` only guarantees in-session ordering, not global cross-service dedup.
  - This validates the mock contract only; it does not claim real cloud SDK integration execution.

## 25) Learning entry and references
- H5 workbench link (clickable): [Selector workbench](../../workshops/azure-agent-infra/selector.html)
- This is a general architecture-learning entry and does not yet provide DSAR-specific interactive controls.

- Checked on **2026-12-22 (BJT)** with per-link status:
  1. Foundry Agent Service overview (readable)  
     `https://learn.microsoft.com/en-us/azure/foundry/agents/overview`
  2. Durable Functions overview (readable)  
     `https://learn.microsoft.com/en-us/azure/durable-task/durable-functions/durable-functions-overview`
  3. Service Bus duplicate detection scope (readable)  
     `https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection`
  4. Microsoft Purview overview (readable)  
     `https://learn.microsoft.com/en-us/purview/purview`
  5. Purview Data Map overview (readable; explicitly states no new data-governance accounts can be created, existing capability maintenance through 2027-11-12, and Purview security/compliance is not retired)  
     `https://learn.microsoft.com/en-us/purview/data-map`
  6. Entra identity governance references (readable)  
     `https://learn.microsoft.com/en-us/entra/id-governance/`
  7. OneTrust product URL (failed: redirected 404, marked unverified)  
     `https://www.onetrust.com/products/privacy-automation/`
  8. OneTrust homepage positioning (readable, not deep product proof)  
     `https://www.onetrust.com/`
  9. BigID docs entry (readable)  
     `https://docs.bigid.com/`
  10. BigID platform URL (failed 403, marked unverified)  
      `https://bigid.com/platform/`
  11. Temporal workflow execution docs (readable)  
      `https://docs.temporal.io/workflow-execution`

- Scope boundary:
  - No cloud deployment validation in this cycle.
  - No real SDK-bound cloud operation executed.
  - OneTrust/BigID capability depth and pricing remain `unknown`/RFI (failed-access links are not treated as verified).
  - Performance metrics in this guide are synthetic planning assumptions, not measured production telemetry.

