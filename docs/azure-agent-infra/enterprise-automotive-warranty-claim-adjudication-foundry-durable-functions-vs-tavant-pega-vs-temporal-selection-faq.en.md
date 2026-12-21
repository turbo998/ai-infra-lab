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
  - API policy configuration, policy versioning, and governance metadata (`APIM` policy/control configuration).
  - Release governance and rollback controls.
- **Runtime data plane**:
  - APIM runtime request processing (authn/authz checks, throttling enforcement, routing).
  - Workflow state machine and timers (`Durable Functions` or `Temporal`).
  - Event transport (`Service Bus` sessions for ordered claim events).
  - Authoritative claim and authorization ledger (`Azure SQL` and/or `Cosmos DB`).
  - Evidence retrieval (`AI Search` optional read-only grounding lane).
- **Human-in-loop plane**:
  - Approval UI and notifications (`Teams` cards, internal case console).
  - Escalation policies and timeout policies.

## 5) 12-dimension route comparison matrix
- **Commercial-platform evidence boundary (unverified until RFI/POC)**: Route B descriptors in this matrix are design-time assumptions and positioning-only summaries, not verified product-proof claims for this exact payout-idempotency scenario.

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

## 10) Mermaid architecture (control-plane governance vs runtime data-plane execution)
```mermaid
flowchart LR
  subgraph CP[Platform control plane]
    CFG[Policy/config repo]
    AUTHZ[Entra role and approval policy]
    REL[Release/version gates]
  end

  subgraph DP[Runtime data plane]
    APIMRT[APIM runtime gateway]
    ORCH[Durable orchestrator]
    RULES[Deterministic rules evaluator]
    BUS[Service Bus sessions]
    LEDGER[SQL/Cosmos authorization ledger]
    OUTBOX[Outbox for settlement dispatch]
    SETTLE[Settlement adapter]
    RECON[Reconciliation handler]
    AGENT["Foundry assistant (evidence interpretation only)"]
  end

  subgraph HP[Human plane]
    OPS[Claim operations desk]
    APPROVER[Approver task queue]
    FRAUD[Fraud review desk]
  end

  CFG --> APIMRT
  AUTHZ --> APIMRT
  REL --> APIMRT
  APIMRT --> ORCH
  ORCH --> RULES
  ORCH --> BUS
  BUS --> ORCH
  ORCH --> APPROVER
  ORCH --> FRAUD
  ORCH --> LEDGER
  LEDGER --> OUTBOX
  OUTBOX --> SETTLE
  SETTLE --> RECON
  AGENT --> ORCH
  OPS --> ORCH
```
- Boundary clarification:
  - APIM request processing is runtime data plane.
  - Policy/version/authorization governance for APIM is control plane.
  - `Service Bus` duplicate detection window and `MessageId` are transport-level protections only; business payout idempotency must be enforced by the authorization ledger key.

## 11) Mermaid workflow (document loop, fraud branch, approval gate, settlement ack)
```mermaid
flowchart TD
  A[Claim received] --> B[Run eligibility and amount rules]
  B -->|Missing evidence| C[Request documents and wait until deadline]
  C -->|Documents arrived| D[Re-run rules]
  D -->|Still missing or failed| T1([Terminal: manual follow-up, no authorization])
  C -->|Timeout| T1
  B -->|Rules pass| E{Fraud signal?}
  D -->|Rules pass| E
  E -->|Deny| T2([Terminal: fraud denied, no authorization])
  E -->|Clear| F[Create approval task with claim/version/amount/expiry]
  F --> G{Approval decision}
  G -->|Reject| T3([Terminal: rejected, no authorization])
  G -->|Expired at decision time| T4([Terminal: approval expired, no authorization])
  G -->|Approve + within expiry| H{Authorization gate}
  H -->|Business-key duplicate or conflict| T5([Terminal: manual review, no new authorization])
  H -->|New authorization committed| I[Emit one settlement outbox event]
  I --> J{Settlement ack}
  J -->|ack=ok| T6([Terminal: settled])
  J -->|ack=uncertain or none| T7([Terminal: pending reconciliation])
```

## 12) Quantitative Q&A #1: What case volume reaches break-even?
- Parameter table (`synthetic`, USD unless noted):

| Parameter | Value | Unit | Purpose |
|---|---:|---|---|
| Cases | 42,000 | cases/month | planning throughput |
| DuplicateRateReduction | 0.18 | ratio | rework reduction assumption |
| ReworkMinutes | 11 | minutes/case | avoidable manual rework |
| LoadedRatePerHour | 52 | USD/hour | blended labor rate |
| MonthlyIncrementalInvestment | 70,000 | USD/month | sensitivity-scenario input; independent from Section 17 route totals |

- Equations:
  - `SavingsPerCase = DuplicateRateReduction * ReworkMinutes / 60 * LoadedRatePerHour = 1.716 USD/case`
  - `MonthlyLaborSavings = Cases * SavingsPerCase = 72,072 USD/month`
  - `BreakEvenCases = ceil(MonthlyIncrementalInvestment / SavingsPerCase) = 40,793 cases/month`
- Interpretation:
  - With the current synthetic assumptions, `42,000 > 40,793`, so monthly savings exceed monthly incremental investment.
  - This is a standalone sensitivity scenario and not a direct derivation from Section 17 route totals.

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
  - `RequiredSeats = ceil(42000*0.22*4.8/(22*390*0.78)) = ceil(6.6272189) = 7`
- Planning note:
  - A utilization ceiling such as `0.85` is a planning hypothesis; queueing simulation and production telemetry are required before treating it as an SLO boundary.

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
  - `FalsePositiveCost = 42000*0.09*0.37*7/60*52 = 8,484.84 USD/month`
- Boundary:
  - Optimize for bounded false-positive workload, not maximum escalation volume.

## 15) Quantitative Q&A #4: How much duplicate payout risk is reduced by business idempotency keys?
- Formula:
  - `ExpectedDuplicateAttempts = Cases * RetryCollisionRate`
  - `BlockedDuplicatePayoutValue = ExpectedDuplicateAttempts * AvgPayout * BlockRate`
- Synthetic example:
  - `Cases=42,000`
  - `RetryCollisionRate=0.012`
  - `AvgPayout=480`
  - `BlockRate=0.995`
  - `BlockedDuplicatePayoutValue = 42000*0.012*480*0.995 = 240,710.40 USD/month`
- Boundary:
  - Transport-level duplicate filtering is not sufficient for payout safety; business idempotency key validation is mandatory.

## 16) Quantitative Q&A #5: How to model reconciliation uncertainty backlog?
- Formula:
  - `UncertainSettlementBacklog = Cases * ReconciliationUncertaintyRate`
  - `ManualReconHours = UncertainSettlementBacklog * MinutesPerCase / 60`
- Synthetic example:
  - `Cases=42,000`
  - `ReconciliationUncertaintyRate=0.015`
  - `MinutesPerCase=12`
  - `ManualReconHours = 126 hours/month`
- Boundary:
  - Above `2.5%` uncertainty rate, trigger runbook and integration fault analysis.

## 17) Three-year TCO planning table (independent synthetic placeholders)
- TCO values below are **sealed synthetic planning inputs**, not vendor quotes and not measured performance.

| Line item (independent synthetic placeholder) | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| Platform/runtime budget placeholder | 420,000 | `unknown` | 280,000 | 95,000 |
| Integration labor placeholder | 360,000 | 210,000 | 520,000 | 340,000 |
| Ops labor placeholder | 390,000 | 270,000 | 510,000 | 620,000 |
| Incident/rework placeholder | 180,000 | 230,000 | 240,000 | 760,000 |
| **3-year total** | **1,350,000** | **`unknown`** | **1,550,000** | **1,815,000** |

- Disclosure:
  - These line items are independent planning placeholders, not a fully reconciled provider-price model in this document.
  - They cannot be used alone to claim vendor superiority.
- Route B disclosure:
  - `known_subtotal = 210,000 + 270,000 + 230,000 = 710,000`
  - final total remains `unknown` until vendor quote and scope decomposition are confirmed.
- Comparison labels for commercial platforms in this document are design-time assumptions and must be validated by RFI/POC evidence.

## 18) Break-even sensitivity scenario (vendor-agnostic assumption)
- Reusing Section 12 assumptions:
  - `SavingsPerCase = 1.716 USD/case`
  - `MonthlyIncrementalInvestment = 70,000 USD/month`
  - `BreakEvenCases = 40,793 cases/month`
- Boundary:
  - `MonthlyIncrementalInvestment = 70,000` is a standalone sensitivity assumption and is not directly derived from Section 17 route totals.
  - It should not be used by itself to claim that one vendor route is universally superior.
- Planning interpretation:
  - Below this case volume, rollout should usually be phased or narrower in scope.
  - Above this case volume, the sampled sensitivity math indicates governance investment may be easier to absorb.
- This section is a planning estimate only and does not claim measured queueing or live SLA behavior.

## 19) Enterprise scenario A: global OEM dealer warranty network
- Characteristics:
  - Multi-country dealer submissions.
  - Incomplete evidence at first contact.
  - High pressure on SLA for customer callbacks.
- Recommended emphasis:
  - Durable wait states for document loops.
  - Region-aware approval routing.
  - Ledger-first business idempotency authorization.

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
2. Define business idempotency key schema (`tenant_id`, `claim_id`, `authorization_version`) and transport replay key (`event_id`).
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

## 23) Offline dry-run demo with business-idempotency and behavior assertions (standard library only)
```python
from dataclasses import dataclass
from datetime import datetime, timedelta
from typing import Literal

@dataclass(frozen=True)
class ClaimEvent:
    tenant_id: str
    claim_id: str
    authorization_version: str
    contract_id: str
    rule_version: str
    event_id: str
    action: str
    amount_cents: int
    approval_expiry: datetime
    approved: bool | None
    settlement_ack: str | None

class ClaimEngine:
    def __init__(self) -> None:
        self.seen_events: set[tuple[str, str]] = set()
        self.business_auth: dict[tuple[str, str, str], dict[str, object]] = {}
        self.audit: list[tuple[str, str]] = []
        self.outbox_dispatch_count = 0

    @staticmethod
    def _business_key(e: ClaimEvent) -> tuple[str, str, str]:
        return (e.tenant_id, e.claim_id, e.authorization_version)

    @staticmethod
    def _fingerprint(e: ClaimEvent) -> tuple[str, int, str]:
        return (e.contract_id, e.amount_cents, e.rule_version)

    def handle(self, e: ClaimEvent, now: datetime) -> str:
        if e.action != "authorize":
            self.audit.append((e.claim_id, "invalid_action"))
            return "invalid_action"
        if isinstance(e.amount_cents, bool) or not isinstance(e.amount_cents, int):
            self.audit.append((e.claim_id, "invalid_amount_type"))
            return "invalid_amount_type"
        if e.amount_cents <= 0:
            self.audit.append((e.claim_id, "invalid_amount_value"))
            return "invalid_amount_value"
        if e.approved is not None and type(e.approved) is not bool:
            self.audit.append((e.claim_id, "invalid_approved_type"))
            return "invalid_approved_type"
        tenant_event_key = (e.tenant_id, e.event_id)
        if tenant_event_key in self.seen_events:
            self.audit.append((e.claim_id, "duplicate_event_replay_ignored"))
            return "duplicate_event_replay_ignored"
        self.seen_events.add(tenant_event_key)
        if e.settlement_ack not in {None, "ok", "uncertain"}:
            self.audit.append((e.claim_id, "invalid_settlement_ack"))
            return "invalid_settlement_ack"

        key = self._business_key(e)
        fp = self._fingerprint(e)
        existing = self.business_auth.get(key)
        if existing is not None:
            old_fp = existing["fingerprint"]
            old_status = existing["status"]
            if old_fp != fp:
                self.audit.append((e.claim_id, "business_conflict_manual_review"))
                return "business_conflict_manual_review"
            if old_status == "authorized_pending_reconciliation" and e.settlement_ack == "ok":
                existing["status"] = "authorized_and_settled"
                self.audit.append((e.claim_id, "reconciliation_confirmed_settled"))
                return "reconciliation_confirmed_settled"
            if old_status == "authorized_pending_reconciliation" and e.settlement_ack in {None, "uncertain"}:
                self.audit.append((e.claim_id, "reconciliation_still_pending_manual"))
                return "reconciliation_still_pending_manual"
            self.audit.append((e.claim_id, "duplicate_business_authorization_blocked"))
            return "duplicate_business_authorization_blocked"

        if e.approved is False:
            self.audit.append((e.claim_id, "rejected_manual_followup"))
            return "rejected_manual_followup"
        if e.approved is None:
            self.audit.append((e.claim_id, "pending_human_approval"))
            return "pending_human_approval"
        if now >= e.approval_expiry:
            self.audit.append((e.claim_id, "approval_expired_manual_followup"))
            return "approval_expired_manual_followup"

        status: Literal["authorized_and_settled", "authorized_pending_reconciliation"]
        if e.settlement_ack == "ok":
            status = "authorized_and_settled"
        else:
            status = "authorized_pending_reconciliation"
        self.business_auth[key] = {"fingerprint": fp, "status": status, "authorization_count": 1}
        self.outbox_dispatch_count += 1
        if status == "authorized_and_settled":
            self.audit.append((e.claim_id, "authorized_and_settled"))
            return "authorized_and_settled"
        self.audit.append((e.claim_id, "authorized_pending_reconciliation"))
        return "authorized_pending_reconciliation"

if __name__ == "__main__":
    now = datetime(2026, 12, 22, 1, 0, 0)
    engine = ClaimEngine()
    base = dict(contract_id="CTR-1", rule_version="r5")

    cases = [
        ("approved_ok", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TEST", authorization_version="v1", event_id="evt-a", action="authorize", amount_cents=54000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "authorized_and_settled"),
        ("cross_tenant_same_event_id", ClaimEvent(tenant_id="tenant-b", **base, claim_id="CLM-B-1", authorization_version="v1", event_id="evt-a", action="authorize", amount_cents=45000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "authorized_and_settled"),
        ("rejected", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-REJ", authorization_version="v1", event_id="evt-b", action="authorize", amount_cents=78000, approval_expiry=now + timedelta(minutes=10), approved=False, settlement_ack=None), "rejected_manual_followup"),
        ("expired_at_now", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-EXP", authorization_version="v1", event_id="evt-c", action="authorize", amount_cents=62000, approval_expiry=now, approved=True, settlement_ack="ok"), "approval_expired_manual_followup"),
        ("same_event_replay", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TEST", authorization_version="v1", event_id="evt-a", action="authorize", amount_cents=54000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "duplicate_event_replay_ignored"),
        ("same_business_new_event", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TEST", authorization_version="v1", event_id="evt-d", action="authorize", amount_cents=54000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "duplicate_business_authorization_blocked"),
        ("business_conflict_amount", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TEST", authorization_version="v1", event_id="evt-e", action="authorize", amount_cents=54100, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "business_conflict_manual_review"),
        ("no_ack", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-NACK", authorization_version="v2", event_id="evt-f", action="authorize", amount_cents=91000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack=None), "authorized_pending_reconciliation"),
        ("uncertain_ack", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-UNS", authorization_version="v3", event_id="evt-g", action="authorize", amount_cents=93000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="uncertain"), "authorized_pending_reconciliation"),
        ("pending_uncertain_followup", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-NACK", authorization_version="v2", event_id="evt-j", action="authorize", amount_cents=91000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="uncertain"), "reconciliation_still_pending_manual"),
        ("pending_to_settled_ack_update_after_expiry", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-NACK", authorization_version="v2", event_id="evt-i", action="authorize", amount_cents=91000, approval_expiry=now - timedelta(minutes=1), approved=True, settlement_ack="ok"), "reconciliation_confirmed_settled"),
        ("post_settled_followup", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-NACK", authorization_version="v2", event_id="evt-m", action="authorize", amount_cents=91000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="uncertain"), "duplicate_business_authorization_blocked"),
        ("invalid_action", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-BAD", authorization_version="v4", event_id="evt-h", action="noop", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "invalid_action"),
        ("invalid_approved_type", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TYPE", authorization_version="v5", event_id="evt-k", action="authorize", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved="false", settlement_ack="ok"), "invalid_approved_type"),
        ("invalid_approved_int_zero", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TYPE2", authorization_version="v5", event_id="evt-k2", action="authorize", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved=0, settlement_ack="ok"), "invalid_approved_type"),
        ("invalid_approved_int_one", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TYPE3", authorization_version="v5", event_id="evt-k3", action="authorize", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved=1, settlement_ack="ok"), "invalid_approved_type"),
        ("invalid_approved_float_zero", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TYPE4", authorization_version="v5", event_id="evt-k4", action="authorize", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved=0.0, settlement_ack="ok"), "invalid_approved_type"),
        ("invalid_approved_float_one", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TYPE5", authorization_version="v5", event_id="evt-k5", action="authorize", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved=1.0, settlement_ack="ok"), "invalid_approved_type"),
        ("invalid_amount_type", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-AMT", authorization_version="v6", event_id="evt-l", action="authorize", amount_cents=0.1, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "invalid_amount_type"),
    ]

    for label, event, expected in cases:
        result = engine.handle(event, now)
        print(label, result)
        assert result == expected, f"{label}: expected {expected}, got {result}"

    assert len(engine.business_auth) == 4, f"expected 4 business authorizations, got {len(engine.business_auth)}"
    assert engine.outbox_dispatch_count == 4, f"expected 4 outbox dispatches, got {engine.outbox_dispatch_count}"
    nack_key = ("tenant-a", "CLM-NACK", "v2")
    assert engine.business_auth[nack_key]["status"] == "authorized_and_settled"
    print("business_authorizations", len(engine.business_auth))
    print("outbox_dispatch_count", engine.outbox_dispatch_count)
    print("audit_rows", len(engine.audit))
```
- Engineering boundary notes:
  - In-memory sets/dicts are only for offline demonstration and are not crash durable or concurrency atomic.
  - Production-grade payout safety requires persistent unique constraints, transactional outbox, downstream business-idempotency, and reconciliation controls.
  - This demo executes no real payment and no cloud call.

## 24) Service Bus SDK-adapter boundary example (offline mockable, no real send)
```python
from dataclasses import dataclass
import json
from typing import Any, Protocol

@dataclass(frozen=True)
class OutboxRecord:
    tenant_id: str
    claim_id: str
    authorization_version: str
    event_id: str
    payload_json: str

class MessageFactory(Protocol):
    def __call__(self, *, body: str, message_id: str, session_id: str, application_properties: dict[str, str]) -> Any: ...

def bind_azure_service_bus_message_factory() -> MessageFactory:
    from azure.servicebus import ServiceBusMessage
    return ServiceBusMessage

def _compact_id(parts: list[str]) -> str:
    return json.dumps(parts, ensure_ascii=True, separators=(",", ":"))

def build_service_bus_message(rec: OutboxRecord, message_factory: MessageFactory) -> Any:
    transport_message_id = _compact_id([rec.tenant_id, rec.event_id])
    session_id = _compact_id([rec.tenant_id, rec.claim_id, rec.authorization_version])
    if len(transport_message_id) > 128:
        raise ValueError("message_id_too_long")
    if len(session_id) > 128:
        raise ValueError("session_id_too_long")
    return message_factory(
        body=rec.payload_json,
        message_id=transport_message_id,           # transport replay identity (tenant-qualified, collision-safe)
        session_id=session_id,                     # ordering key only within this session id
        application_properties={"business_id": session_id},
    )

if __name__ == "__main__":
    captured: dict[str, Any] = {}
    call_count = {"n": 0}
    def fake_factory(**kwargs: Any) -> dict[str, Any]:
        call_count["n"] += 1
        captured.update(kwargs)
        return {"mock": True, **kwargs}

    record = OutboxRecord("tenant-a", "CLM-100", "v3", "evt-900", "{\"amount\":54000}")
    _msg = build_service_bus_message(record, fake_factory)
    assert captured["message_id"] == "[\"tenant-a\",\"evt-900\"]"
    assert captured["session_id"] == "[\"tenant-a\",\"CLM-100\",\"v3\"]"
    assert captured["application_properties"]["business_id"] == "[\"tenant-a\",\"CLM-100\",\"v3\"]"
    assert captured["body"] == "{\"amount\":54000}"
    same_tenant_same_event = build_service_bus_message(OutboxRecord("tenant-a", "CLM-200", "v1", "evt-900", "{\"amount\":1}"), fake_factory)["message_id"]
    other_tenant_same_event = build_service_bus_message(OutboxRecord("tenant-b", "CLM-200", "v1", "evt-900", "{\"amount\":1}"), fake_factory)["message_id"]
    assert same_tenant_same_event == "[\"tenant-a\",\"evt-900\"]"
    assert other_tenant_same_event == "[\"tenant-b\",\"evt-900\"]"
    assert same_tenant_same_event != other_tenant_same_event

    collision_a = build_service_bus_message(OutboxRecord("a:b", "CLM-X", "v1", "d", "{\"amount\":1}"), fake_factory)["message_id"]
    collision_b = build_service_bus_message(OutboxRecord("a", "CLM-X", "v1", "b:d", "{\"amount\":1}"), fake_factory)["message_id"]
    assert collision_a != collision_b

    before_invalid = call_count["n"]
    try:
        build_service_bus_message(OutboxRecord("t"*100, "CLM-L", "v1", "e"*100, "{\"amount\":1}"), fake_factory)
        raise AssertionError("expected message_id_too_long")
    except ValueError as ex:
        assert str(ex) == "message_id_too_long"
    assert call_count["n"] == before_invalid

    before_invalid = call_count["n"]
    try:
        build_service_bus_message(OutboxRecord("tenant-a", "C"*120, "V"*20, "evt-z", "{\"amount\":1}"), fake_factory)
        raise AssertionError("expected session_id_too_long")
    except ValueError as ex:
        assert str(ex) == "session_id_too_long"
    assert call_count["n"] == before_invalid
    print("sdk_adapter_mock_call_ok")

# Session ordering applies within one session_id only; it is not cross-service or cross-version business idempotency.
# bind_azure_service_bus_message_factory is intentionally not called in this offline snippet; no cloud sends are executed.
```

## 25) Learning entry and references
- H5 workbench link (clickable): [Selector workbench](../../workshops/azure-agent-infra/selector.html)
- This is a general architecture-learning entry and does not yet provide warranty-specific interactive parameters.

- Checked on **2026-12-22 (BJT)** via public documentation:
  1. Microsoft Foundry Agent Service overview  
     `https://learn.microsoft.com/en-us/azure/foundry/agents/overview`
  2. Durable Functions overview  
     `https://learn.microsoft.com/en-us/azure/durable-task/durable-functions/durable-functions-overview`
  3. Service Bus duplicate detection  
     `https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection`
  4. Azure AI Search RBAC model  
     `https://learn.microsoft.com/en-us/azure/search/search-security-rbac`
  5. AI Gateway product overview and APIM service relationship boundary  
     `https://learn.microsoft.com/en-us/azure/ai-gateway/overview`  
     `https://learn.microsoft.com/en-us/azure/ai-gateway/compare-api-management-service`
  6. APIM networking and private endpoint scope  
     `https://learn.microsoft.com/en-us/azure/api-management/virtual-network-concepts`  
     `https://learn.microsoft.com/en-us/azure/api-management/private-endpoint`
  7. Temporal workflow execution docs (durability/replay/activities/signals)  
     `https://docs.temporal.io/workflow-execution`
  8. Tavant warranty URL redirect target  
     `https://tavant.com/wp-content/uploads/2023/12/Tavant_Aftermarket_TU_Automotive_Warranty_4.0-1.pdf`  
     (raw PDF bytes were retrievable in this run, but text-level capability extraction was not completed; keep as unverified for detailed feature mapping)
  9. Pega automotive page  
     `https://www.pega.com/industries/manufacturing/automotive`  
     (supports positioning for manufacturing/automotive/aftermarket workflows only; does not by itself prove payout-idempotency or replay semantics)

- Scope boundary:
  - This document is planning guidance, not deployment validation.
  - No cloud resources were provisioned in this cycle.
  - No real claim or payout transactions were executed.
  - No benchmark number here should be interpreted as measured production telemetry.
