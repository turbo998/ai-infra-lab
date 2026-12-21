# Enterprise DSAR cross-system request orchestration selection FAQ: Route A (`Foundry` read-only evidence summarization + `Durable Functions`/`Logic Apps` orchestration + `Entra ID` requester binding + `Purview` discovery + source-specific executors) vs Route B (`OneTrust`/`BigID`) vs Route C (`Temporal` + `OPA` + custom connectors) vs Route D (email/spreadsheet relay)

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
  - Metadata discovery (`Purview` catalog/classification) as discovery support, not universal delete execution.
- **Human/legal plane**:
  - Privacy/legal approval and conflict resolution queue.
  - Manual adjudication for hold conflicts and unverified identity.

## 5) 12-dimension route comparison matrix
- **Commercial-platform evidence boundary (unverified until RFI/POC)**: Route B descriptors below are design-time assumptions and public-positioning summaries, not product-proof claims for this exact cross-source DSAR lifecycle.

| Dimension | Route A: Foundry + Durable/Logic + Entra + Purview + source executors | Route B: OneTrust/BigID | Route C: Temporal + OPA + custom connectors | Route D: email/spreadsheet relay |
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
- Purview aids source discovery/classification; source actions still run in source-specific systems/connectors.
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

## 10) Mermaid architecture (boundaries and responsibilities)
```mermaid
flowchart LR
  subgraph CP[Control plane]
    P[Policy registry: legal hold, retention, authority]
    I[Identity policy and requester binding rules]
    V[Workflow/connector version governance]
  end

  subgraph DP[Runtime data plane]
    G[Ingress gateway and request normalization]
    O[Durable/Logic orchestration runtime]
    S[Request state + evidence ledger]
    D[Purview discovery/classification metadata]
    X[Source executors: CRM, support, HRIS, SaaS]
    R[Per-source receipt collector]
    A["Foundry assistant (read-only classification summary)"]
  end

  subgraph HP[Human/legal plane]
    L[Legal review queue]
    PR[Privacy operations desk]
  end

  P --> O
  I --> G
  V --> O
  G --> O
  O --> D
  O --> X
  X --> R
  R --> S
  O --> S
  O --> L
  O --> PR
  A --> O
```

## 11) Mermaid workflow (terminal/wait states explicit)
```mermaid
flowchart TD
  A[Request received] --> B[Verify requester identity and purpose binding]
  B -->|Unverified| T1([Terminal: blocked_unverified_identity])
  B -->|Verified| C[Evaluate legal hold and retention policy]
  C -->|Delete conflicts with hold/retention| T2([Terminal: blocked_legal_hold_conflict])
  C -->|Pass| D[Discover affected sources]
  D --> E[Execute per-source action plan]
  E --> F{Per-source outcomes}
  F -->|All success| T3([Terminal: completed])
  F -->|Any timeout/unknown/failure| G[Mark partial and queue follow-up]
  G --> T4([Terminal: partial_completed])
  E -->|Request revoked or policy version changed| H[Re-validate identity and policy]
  H -->|Fails| T5([Terminal: revoked_or_policy_mismatch])
  H -->|Passes| E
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
  - `RequiredSeats = ceil(18000*0.28*6.2/(22*390*0.78)) = ceil(4.675) = 5`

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

## 23) Offline dry-run demo (identity gate, hold conflict, per-source partial states)
```python
from dataclasses import dataclass
from datetime import datetime, timedelta
from typing import Literal

@dataclass(frozen=True)
class DSAREvent:
    tenant_id: str
    request_id: str
    policy_version: str
    event_id: str
    operation: Literal["access_export", "erase"]
    identity_verified: bool
    legal_hold_conflict: bool
    revoked: bool
    expired_at: datetime
    source_outcomes: dict[str, Literal["ok", "timeout", "failed", "unknown"]]

class DSAREngine:
    def __init__(self) -> None:
        self.seen_events: set[tuple[str, str]] = set()
        self.executed_business: set[tuple[str, str, str]] = set()
        self.audit: list[tuple[str, str]] = []
        self.execution_count = 0

    @staticmethod
    def _business_key(e: DSAREvent) -> tuple[str, str, str]:
        return (e.tenant_id, e.request_id, e.policy_version)

    def process(self, e: DSAREvent, now: datetime) -> str:
        tenant_event = (e.tenant_id, e.event_id)
        if tenant_event in self.seen_events:
            self.audit.append((e.request_id, "duplicate_event_replay_ignored"))
            return "duplicate_event_replay_ignored"
        self.seen_events.add(tenant_event)

        if not e.identity_verified:
            self.audit.append((e.request_id, "blocked_unverified_identity"))
            return "blocked_unverified_identity"
        if e.legal_hold_conflict and e.operation == "erase":
            self.audit.append((e.request_id, "blocked_legal_hold_conflict"))
            return "blocked_legal_hold_conflict"
        if e.revoked:
            self.audit.append((e.request_id, "revoked_request"))
            return "revoked_request"
        if now >= e.expired_at:
            self.audit.append((e.request_id, "expired_request"))
            return "expired_request"

        key = self._business_key(e)
        if key in self.executed_business:
            self.audit.append((e.request_id, "duplicate_business_execution_blocked"))
            return "duplicate_business_execution_blocked"
        self.executed_business.add(key)
        self.execution_count += 1

        values = set(e.source_outcomes.values())
        if values == {"ok"}:
            self.audit.append((e.request_id, "completed"))
            return "completed"
        self.audit.append((e.request_id, "partial_completed"))
        return "partial_completed"

if __name__ == "__main__":
    now = datetime(2026, 12, 22, 2, 0, 0)
    engine = DSAREngine()
    base = dict(policy_version="v3")

    cases = [
        ("identity_unverified", DSAREvent(tenant_id="t1", request_id="REQ-1", event_id="e1", operation="access_export", identity_verified=False, legal_hold_conflict=False, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok"}, **base), "blocked_unverified_identity"),
        ("hold_blocks_erase", DSAREvent(tenant_id="t1", request_id="REQ-2", event_id="e2", operation="erase", identity_verified=True, legal_hold_conflict=True, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok"}, **base), "blocked_legal_hold_conflict"),
        ("partial_source_failure", DSAREvent(tenant_id="t1", request_id="REQ-3", event_id="e3", operation="access_export", identity_verified=True, legal_hold_conflict=False, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok","itsm":"failed"}, **base), "partial_completed"),
        ("same_business_new_event", DSAREvent(tenant_id="t1", request_id="REQ-3", event_id="e4", operation="access_export", identity_verified=True, legal_hold_conflict=False, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok","itsm":"ok"}, **base), "duplicate_business_execution_blocked"),
        ("same_event_cross_tenant_ok", DSAREvent(tenant_id="t2", request_id="REQ-9", event_id="e4", operation="access_export", identity_verified=True, legal_hold_conflict=False, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok"}, **base), "completed"),
        ("expired_request", DSAREvent(tenant_id="t1", request_id="REQ-5", event_id="e5", operation="access_export", identity_verified=True, legal_hold_conflict=False, revoked=False, expired_at=now, source_outcomes={"crm":"ok"}, **base), "expired_request"),
        ("revoked_request", DSAREvent(tenant_id="t1", request_id="REQ-6", event_id="e6", operation="erase", identity_verified=True, legal_hold_conflict=False, revoked=True, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok"}, **base), "revoked_request"),
        ("legal_completion", DSAREvent(tenant_id="t1", request_id="REQ-7", event_id="e7", operation="access_export", identity_verified=True, legal_hold_conflict=False, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok","itsm":"ok"}, **base), "completed"),
    ]

    for label, event, expected in cases:
        got = engine.process(event, now)
        print(label, got)
        assert got == expected, f"{label}: expected {expected}, got {got}"

    assert engine.execution_count == 3, f"expected 3 executions, got {engine.execution_count}"
    print("execution_count", engine.execution_count)
    print("audit_rows", len(engine.audit))
```
- Boundary:
  - Pure in-memory demo only.
  - No cloud calls.
  - No real personal data actions.
  - No irreversible delete execution.

## 24) SDK adapter example (mock-injectable, no cloud send)
```python
from dataclasses import dataclass
import json
from typing import Any, Protocol

@dataclass(frozen=True)
class SourceActionRecord:
    tenant_id: str
    request_id: str
    source_id: str
    event_id: str
    payload_json: str

class MessageFactory(Protocol):
    def __call__(self, *, body: str, message_id: str, session_id: str, application_properties: dict[str, str]) -> Any: ...

def build_source_action_message(rec: SourceActionRecord, message_factory: MessageFactory) -> Any:
    message_id = json.dumps([rec.tenant_id, rec.event_id], ensure_ascii=True, separators=(",", ":"))
    session_id = json.dumps([rec.tenant_id, rec.request_id, rec.source_id], ensure_ascii=True, separators=(",", ":"))
    if len(message_id) > 128:
        raise ValueError("message_id_too_long")
    if len(session_id) > 128:
        raise ValueError("session_id_too_long")
    return message_factory(
        body=rec.payload_json,
        message_id=message_id,
        session_id=session_id,
        application_properties={"business_id": session_id},
    )

if __name__ == "__main__":
    captured: dict[str, Any] = {}
    calls = {"n": 0}
    def fake_factory(**kwargs: Any) -> dict[str, Any]:
        calls["n"] += 1
        captured.update(kwargs)
        return {"mock": True, **kwargs}

    msg = build_source_action_message(SourceActionRecord("tenant-a", "REQ-22", "crm", "evt-11", "{\"op\":\"access\"}"), fake_factory)
    assert msg["message_id"] == "[\"tenant-a\",\"evt-11\"]"
    assert msg["session_id"] == "[\"tenant-a\",\"REQ-22\",\"crm\"]"
    assert captured["body"] == "{\"op\":\"access\"}"
    print("sdk_adapter_mock_call_ok")
```
- Session ordering applies within one `session_id` only; it is not legal decision logic and not business-key idempotency by itself.

## 25) Learning entry and references
- H5 workbench link (clickable): [Selector workbench](../../workshops/azure-agent-infra/selector.html)
- This is a general architecture-learning entry and does not yet provide DSAR-specific interactive controls.

- Checked on **2026-12-22 (BJT)** via public documentation:
  1. Foundry Agent Service overview  
     `https://learn.microsoft.com/en-us/azure/foundry/agents/overview`
  2. Durable Functions overview  
     `https://learn.microsoft.com/en-us/azure/durable-task/durable-functions/durable-functions-overview`
  3. Service Bus duplicate detection scope  
     `https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection`
  4. Purview data catalog positioning  
     `https://learn.microsoft.com/en-us/purview/catalog-overview`
  5. Entra identity governance references  
     `https://learn.microsoft.com/en-us/entra/id-governance/`
  6. OneTrust platform overview (public positioning)  
     `https://www.onetrust.com/products/privacy-automation/`
  7. BigID platform overview (public positioning)  
     `https://bigid.com/platform/`
  8. Temporal workflow execution docs  
     `https://docs.temporal.io/workflow-execution`

- Scope boundary:
  - No cloud deployment validation in this cycle.
  - No real SDK-bound cloud operation executed.
  - Commercial capability depth and pricing remain `unknown`/RFI until contract-grade validation.
  - Performance metrics in this guide are synthetic planning assumptions, not measured production telemetry.

