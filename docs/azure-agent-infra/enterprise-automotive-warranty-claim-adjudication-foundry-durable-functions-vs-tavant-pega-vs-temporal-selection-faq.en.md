# Enterprise Automotive Warranty-Claim Adjudication Agent Selection FAQ: Route A (`Microsoft Foundry Agent Service` + `Durable Functions` + `Service Bus` + `Azure SQL/Cosmos DB` + `APIM` + `Entra ID` + `Teams`) vs Route B (`Tavant Warranty` / `Pega`) vs Route C (`Temporal + LangGraph`) vs Route D (Email/Spreadsheet/RPA Chain)

> 🌐 **Language / 语言切换**: **[🇬🇧 English (current)](enterprise-automotive-warranty-claim-adjudication-foundry-durable-functions-vs-tavant-pega-vs-temporal-selection-faq.en.md)** | **[🇨🇳 中文版](enterprise-automotive-warranty-claim-adjudication-foundry-durable-functions-vs-tavant-pega-vs-temporal-selection-faq.md)** | **[📚 Back to catalog](README.en.md)**

## 1) Executive summary
- This guide targets enterprise automotive warranty claim adjudication where evidence is incomplete, approvals are asynchronous, and payout authorization must be idempotent and auditable.
- **Recommended baseline** in this synthetic planning envelope: **Route A** (`Microsoft Foundry Agent Service` + `Durable Functions`) for organizations that already operate Azure identity, policy, and observability at scale.
- **Route B** (`Tavant Warranty` / `Pega`) stays viable when the business prefers packaged process accelerators, but pricing granularity and some capability-depth details remain vendor-specific and should be validated through RFI.
- **Route C** (`Temporal + LangGraph`) is strong for teams with mature platform engineering and polyglot workflow ownership.
- **Route D** (email + spreadsheet + RPA chaining) is intentionally listed as an anti-pattern for high-volume or regulated flows.

## 2) Scope and hard boundaries
- This FAQ covers **operational claim lifecycle orchestration**, not vehicle safety diagnosis.
- Agent outputs can summarize evidence and propose routing, but cannot independently approve irreversible payments.
- Final payment release requires server-validated approval records and business-state checks.
- All numeric examples are tagged below as:
  - `synthetic`: formula-based planning assumptions.
  - `not_measured`: no production benchmark exists in this document.
  - `unknown`: vendor quote or proprietary metric not publicly disclosed.

## 3) Canonical claim lifecycle (reference process)
1. Claim intake and identity validation.
2. VIN, warranty contract, and repair-order evidence normalization.
3. Deterministic rule execution (coverage, exclusions, labor-time caps, parts matrix).
4. Exception branch: missing evidence request loop.
5. Suspicion branch: fraud/abuse triage and human escalation.
6. Human approval stage (maker-checker or delegated authority bands).
7. Idempotent payout authorization write to authoritative ledger.
8. Settlement reconciliation, dispute handling, and reversal/adjustment handling.

## 4) End-to-end architecture responsibilities
- **Control plane**:
  - Identity and policy (`Entra ID`, RBAC/ABAC, environment policy).
  - API exposure, throttling, and token governance (`APIM`).
  - Release governance and rollback controls.
- **Runtime data plane**:
  - Workflow state machine and timers (`Durable Functions` or `Temporal`).
  - Event transport (`Service Bus` sessions for ordered claim events).
  - Authoritative claim and authorization ledger (`Azure SQL` and/or `Cosmos DB`).
  - Evidence retrieval (`AI Search` optional read-only grounding lane).
- **Human-in-loop plane**:
  - Approval UI and notifications (`Teams` cards, internal case console).
  - Escalation policies and timeout policies.

## 5) 12-dimension route comparison matrix
| Dimension | Route A: Foundry + Durable + SB + SQL/Cosmos | Route B: Tavant/Pega | Route C: Temporal + LangGraph | Route D: Email/Spreadsheet/RPA |
|---|---|---|---|---|
| 1. Workflow determinism | Strong with explicit orchestration code | Medium, product-config dependent | Strong with workflow history | Weak, fragmented |
| 2. Approval governance | Strong with explicit maker-checker gates | Medium-strong, product features vary | Strong but custom-built | Weak/manual |
| 3. Idempotent payout control | Strong via service-side ledger keys | Medium, implementation dependent | Strong if engineered | Weak, high duplicate risk |
| 4. Replay and audit timeline | Strong with orchestration history | Medium, product report model | Strong with event history | Weak cross-tool stitching |
| 5. Document request loops | Strong via timers and wait states | Medium-strong | Strong | Weak/manual chasing |
| 6. Fraud escalation branching | Strong explicit branch graph | Medium, depends on extensions | Strong custom branching | Weak and inconsistent |
| 7. Ops complexity | Medium | Low-medium | High | Medium-high hidden toil |
| 8. Multi-region portability | Medium-strong | Unknown/vendor-specific | Strong with platform effort | Weak |
| 9. Integration flexibility | Strong API/event contracts | Medium-vendor-bounded | Strong | Medium-fragile |
| 10. Cost transparency | High for cloud resources | `unknown` quote-driven | Medium-high if self-metered | Low, labor-heavy |
| 11. Time-to-first-value | Medium | High for packaged flows | Medium-low | Medium (but low quality) |
| 12. Best fit | Enterprises with Azure governance | Teams preferring packaged suite | Platform-heavy engineering orgs | Avoid for critical finance controls |

## 6) Route A reference profile (recommended in this synthetic envelope)
- Components:
  - `Microsoft Foundry Agent Service` for evidence summarization and policy-guided assistant behaviors.
  - `Durable Functions` for long-running deterministic workflow and timers.
  - `Service Bus` sessions for ordered claim events and duplicate-safe retry semantics.
  - `Azure SQL` or `Cosmos DB` as authoritative authorization ledger.
  - `APIM` for caller throttling, policy checks, and tenant boundary controls.
  - `Entra ID` for service-to-service and human approver identities.
- Why it fits this use case:
  - Explicit state transitions for claim lifecycle accountability.
  - Durable wait states for asynchronous document collection.
  - Structured human checkpoints before financial actions.

## 7) Route B reference profile (commercial warranty platforms)
- Representative products:
  - `Tavant Warranty` (warranty lifecycle business platform positioning in public product materials).
  - `Pega` manufacturing/process automation portfolio with automotive references.
- Selection caution:
  - Packaging may accelerate go-live.
  - Detailed capability mapping for this exact lifecycle (idempotent payout ledger semantics, replay granularity, custom fraud branch design) must be validated contractually.
  - Pricing and implementation boundaries are often quote/RFI based (`unknown` until verified).

## 8) Route C reference profile (self-managed orchestration)
- Typical shape:
  - `Temporal` as durable orchestration runtime.
  - `LangGraph` for agent/tool graph control.
  - Managed database and event bus chosen by platform team.
- Strength:
  - Strong control over workflow semantics and polyglot worker design.
- Tradeoff:
  - Higher Day-2 ownership burden (upgrades, failure mode tuning, observability plumbing, and policy-hardening lifecycle).

## 9) Route D anti-pattern profile
- Common pattern:
  - Email submission + spreadsheet case tracker + RPA macro payout handoff.
- Failure classes:
  - No single authoritative state machine.
  - Duplicate processing from retries or thread ambiguity.
  - Manual exception routing that bypasses auditable approval boundaries.
- Recommendation:
  - Use only as temporary bridge, with explicit retirement date and control remediation plan.

## 10) Mermaid architecture (control/data/human boundary)
```mermaid
flowchart LR
  subgraph CP[Control Plane]
    APIM[APIM policy gateway]
    ENTRA[Entra ID / RBAC]
    POL[Policy and release gates]
  end

  subgraph DP[Runtime Data Plane]
    ORCH[Durable Functions orchestrator]
    BUS[Service Bus sessions]
    LEDGER[SQL or Cosmos authorization ledger]
    AGENT[Foundry Agent Service]
    SEARCH[AI Search evidence index (optional)]
  end

  subgraph HP[Human Approval Plane]
    TEAM[Teams approval cards]
    DESK[Claim operations desk]
  end

  APIM --> ORCH
  ENTRA --> APIM
  ORCH --> BUS
  BUS --> ORCH
  ORCH --> LEDGER
  ORCH --> AGENT
  AGENT --> SEARCH
  ORCH --> TEAM
  TEAM --> ORCH
  DESK --> ORCH
```

## 11) Mermaid workflow (approve/reject/timeout/compensation)
```mermaid
sequenceDiagram
  participant C as Claim Intake
  participant O as Orchestrator
  participant R as Rules Engine
  participant H as Human Approver
  participant L as Authorization Ledger
  participant S as Settlement

  C->>O: Submit claim with VIN and documents
  O->>R: Run deterministic eligibility rules
  alt missing evidence
    O-->>C: Request additional documents
    O->>O: Wait with timer
  end
  alt suspicious signals
    O->>H: Route to fraud/manual desk
  end
  H-->>O: approve or reject
  alt approved and reservation valid
    O->>L: write idempotent authorization
    O->>S: submit settlement instruction
  else rejected or timeout or expired
    O->>O: release reservation and mark compensated
    O->>H: manual takeover queue
  end
```

## 12) Quantitative Q&A #1: What monthly case volume justifies orchestration investment?
- Formula:
  - `MonthlyAvoidedReworkHours = Cases * DuplicateRateReduction * ReworkMinutes / 60`
  - `MonthlyLaborSavings = MonthlyAvoidedReworkHours * LoadedRatePerHour`
- Synthetic example:
  - `Cases = 42,000`
  - `DuplicateRateReduction = 0.18`
  - `ReworkMinutes = 11`
  - `LoadedRatePerHour = 52`
  - `MonthlyLaborSavings = 42,000 * 0.18 * 11 / 60 * 52 = 72,072 USD`
- Boundary:
  - If duplicate reduction stays below 6%, the automation ROI window extends materially.

## 13) Quantitative Q&A #2: How many approval seats are needed for SLA?
- Formula:
  - `RequiredSeats = ceil((Cases * ApprovalTouchRate * AvgReviewMinutes) / (WorkingDays * MinutesPerSeatPerDay * TargetUtilization))`
- Synthetic example:
  - `Cases=42,000`
  - `ApprovalTouchRate=0.22`
  - `AvgReviewMinutes=4.8`
  - `WorkingDays=22`
  - `MinutesPerSeatPerDay=390`
  - `TargetUtilization=0.78`
  - `RequiredSeats = 14`
- Boundary:
  - Above 0.85 utilization, timeout escalations tend to rise sharply.

## 14) Quantitative Q&A #3: How should fraud escalation thresholds be tuned?
- Formula:
  - `EscalatedCases = Cases * SuspicionRate`
  - `FalsePositiveCost = EscalatedCases * FPShare * ExtraReviewMinutes / 60 * LoadedRate`
- Synthetic example:
  - `Cases=42,000`
  - `SuspicionRate=0.09`
  - `FPShare=0.37`
  - `ExtraReviewMinutes=7`
  - `LoadedRate=52`
  - `FalsePositiveCost ≈ 8,471 USD/month`
- Boundary:
  - Tune for bounded false positive workload, not maximum alert volume.

## 15) Quantitative Q&A #4: How much duplicate payout risk is reduced by idempotent ledger keys?
- Formula:
  - `ExpectedDuplicateAttempts = Cases * RetryCollisionRate`
  - `BlockedDuplicatePayoutValue = ExpectedDuplicateAttempts * AvgPayout * BlockRate`
- Synthetic example:
  - `Cases=42,000`
  - `RetryCollisionRate=0.012`
  - `AvgPayout=480`
  - `BlockRate=0.995`
  - `BlockedDuplicatePayoutValue ≈ 240,883 USD/month`
- Boundary:
  - Without strict key design, retries can still produce parallel accepted writes.

## 16) Quantitative Q&A #5: How to model reconciliation uncertainty backlog?
- Formula:
  - `UncertainSettlementBacklog = Cases * ReconciliationUncertaintyRate`
  - `ManualReconHours = UncertainSettlementBacklog * MinutesPerCase / 60`
- Synthetic example:
  - `Cases=42,000`
  - `ReconciliationUncertaintyRate=0.015`
  - `MinutesPerCase=12`
  - `ManualReconHours=126`
- Boundary:
  - Any increase above 2.5% uncertainty rate should trigger immediate runbook review.

## 17) Three-year TCO model (synthetic planning envelope)
| Cost line item | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| Platform/runtime subscription | 420,000 | `unknown` | 280,000 | 95,000 |
| Integration and engineering labor | 360,000 | 210,000 | 520,000 | 340,000 |
| Ops and support labor | 390,000 | 270,000 | 510,000 | 620,000 |
| Incident and rework burden | 180,000 | 230,000 | 240,000 | 760,000 |
| **3-year total** | **1,350,000** | **`unknown`** | **1,550,000** | **1,815,000** |
- Notes:
  - Route B remains `unknown` without quote and implementation scope decomposition.
  - Route D appears cheaper in license terms but expensive in labor and incident burden.

## 18) Break-even framing (non-dogmatic)
- Route A is **not always best**.
- Route A commonly wins when:
  - strict replay and approval controls are mandatory,
  - case volume is high enough to amortize integration effort,
  - platform governance already uses Azure-native control planes.
- Route B/C may be preferable when:
  - enterprise policy favors packaged suite procurement (Route B),
  - engineering standard is already Temporal-centric at scale (Route C).

## 19) Enterprise scenario A: global OEM dealer warranty network
- Characteristics:
  - Multi-country dealer submissions.
  - Incomplete evidence at first contact.
  - High pressure on SLA for customer callbacks.
- Recommended emphasis:
  - Durable wait states for document loops.
  - Region-aware approval routing.
  - Ledger-first idempotent authorization.

## 20) Enterprise scenario B: captive finance and extended-warranty claims
- Characteristics:
  - Joint handling between OEM and finance partner.
  - Additional audit obligations for payout release.
  - Frequent reversal and adjustment events.
- Recommended emphasis:
  - Explicit maker-checker policy bands.
  - Reconciliation and reversal workflow as first-class branches.
  - Segregated approval authority by claim amount and contract type.

## 21) Day-0 checklist (implementation launch)
1. Define canonical claim-state machine and immutable transition IDs.
2. Define idempotency key schema for authorization writes.
3. Configure approval SLA timers (reminder and escalation).
4. Define document-request retry and expiry policy.
5. Define fraud escalation entry/exit conditions.
6. Map identity roles (agent service, adjudicator, approver, reconciler).
7. Configure API and event contracts with versioning policy.
8. Set minimum observability fields for every transition.
9. Run replay and duplicate-event fault injection tests.
10. Document explicit “no autonomous payout” control statement.

## 22) Day-2 checklist (operations and governance)
1. Review timeout and escalation distributions weekly.
2. Audit duplicate-event suppression effectiveness monthly.
3. Rebalance approval queues by entity/country.
4. Review fraud branch false-positive workload impact.
5. Recompute TCO and labor assumptions quarterly.
6. Validate rule-version migration against in-flight cases.
7. Track reconciliation uncertainty trend and root causes.
8. Verify audit timeline completeness before compliance windows.
9. Re-run compensation and reversal chaos drills.
10. Update policy gates when business authority matrix changes.

## 23) Offline dry-run demo (standard library only, no cloud call)
```python
from dataclasses import dataclass
from datetime import datetime, timedelta

@dataclass(frozen=True)
class ClaimEvent:
    event_id: str
    claim_id: str
    action: str
    amount: float
    approval_expiry: datetime
    approved: bool | None
    settlement_ack: str | None

class ClaimEngine:
    def __init__(self) -> None:
        self.authorization_ledger = set()
        self.audit = []

    def handle(self, event: ClaimEvent, now: datetime) -> str:
        key = f"{event.claim_id}:{event.event_id}"
        if key in self.authorization_ledger:
            self.audit.append((event.claim_id, "duplicate_event_blocked"))
            return "duplicate_event_blocked"
        if event.approved is False:
            self.audit.append((event.claim_id, "rejected_manual_followup"))
            return "rejected_manual_followup"
        if now > event.approval_expiry:
            self.audit.append((event.claim_id, "approval_expired_release_reservation"))
            return "approval_expired_release_reservation"
        if event.approved is True:
            self.authorization_ledger.add(key)
            if event.settlement_ack == "uncertain":
                self.audit.append((event.claim_id, "authorized_but_reconcile_manually"))
                return "authorized_but_reconcile_manually"
            self.audit.append((event.claim_id, "authorized_and_settled"))
            return "authorized_and_settled"
        self.audit.append((event.claim_id, "pending_human_approval"))
        return "pending_human_approval"

if __name__ == "__main__":
    engine = ClaimEngine()
    now = datetime(2026, 12, 21, 22, 30, 0)
    sample = [
        ClaimEvent("evt-1", "CLM-1001", "authorize", 540.0, now + timedelta(hours=4), True, "ok"),
        ClaimEvent("evt-2", "CLM-1002", "authorize", 780.0, now + timedelta(hours=1), False, None),
        ClaimEvent("evt-3", "CLM-1003", "authorize", 620.0, now - timedelta(minutes=5), True, None),
        ClaimEvent("evt-1", "CLM-1001", "authorize", 540.0, now + timedelta(hours=4), True, "ok"),
        ClaimEvent("evt-4", "CLM-1004", "authorize", 910.0, now + timedelta(hours=2), True, "uncertain"),
    ]
    for e in sample:
        print(e.claim_id, engine.handle(e, now))
    print("ledger_size", len(engine.authorization_ledger))
    print("audit_rows", len(engine.audit))
```
- Expected dry-run coverage:
  - approved claim,
  - rejected claim,
  - expired approval,
  - duplicate event block,
  - reconciliation-uncertain branch requiring manual follow-up.

## 24) Learning entry (existing H5 workbench reuse)
- Reuse existing workbench entry for interactive learning and parameter walkthrough:
  - `../../workshops/azure-agent-infra/selector.html`
- This avoids creating new nightly duplicate artifacts while preserving the existing navigation and study flow.

## 25) Source references and verification boundaries
- Checked on **2026-12-21 (BJT)** via `web_fetch` and public documentation pages:
  1. Microsoft Foundry Agent Service overview  
     `https://learn.microsoft.com/en-us/azure/foundry/agents/overview`  
     (redirect observed from legacy `ai-foundry` path; page metadata updated 2026-12-18)
  2. Durable Functions overview  
     `https://learn.microsoft.com/en-us/azure/durable-task/durable-functions/durable-functions-overview`  
     (metadata updated 2026-11-29)
  3. Service Bus duplicate detection  
     `https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection`  
     (metadata updated 2026-10-13)
  4. Azure AI Search RBAC model  
     `https://learn.microsoft.com/en-us/azure/search/search-security-rbac`  
     (metadata updated 2026-12-05)
  5. AI Gateway product overview and APIM relationship boundary  
     `https://learn.microsoft.com/en-us/azure/ai-gateway/overview`  
     `https://learn.microsoft.com/en-us/azure/ai-gateway/compare-api-management-service`
  6. APIM private networking concepts and private endpoint scope  
     `https://learn.microsoft.com/en-us/azure/api-management/virtual-network-concepts`
  7. Temporal platform page (public product page, non-Microsoft)  
     `https://temporal.io/platform` (404 observed during fetch; treat as unresolved for this run)
  8. Tavant and Pega public pages  
     `https://www.tavant.com/industries/manufacturing/warranty/`  
     `https://www.pega.com/industries/manufacturing`
- Boundary statements:
  - This document is **planning guidance**, not deployment validation.
  - No cloud resources were provisioned in this cycle.
  - No real claim or payout transactions were executed.
  - No performance benchmark in this document should be interpreted as measured production telemetry.
