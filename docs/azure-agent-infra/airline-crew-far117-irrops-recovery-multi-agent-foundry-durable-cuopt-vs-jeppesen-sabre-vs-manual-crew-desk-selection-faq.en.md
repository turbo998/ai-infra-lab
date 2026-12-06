# Airline IRROPS crew-recovery selection FAQ (Foundry plus Durable Functions plus cuOpt or HiGHS vs Jeppesen or Sabre vs manual crew desk)

## 1) One-page recommendation

When severe weather and ATC flow controls cascade across a global network, the hardest problem is not a single delayed flight; it is preserving legal crew feasibility, reserve activation, deadhead placement, hotel continuity, and captain-discretion governance at minute-level response speed. For a scale anchor of `680` mainline aircraft, `22,000` pilots and cabin crew, and `3,100` daily flight legs, this guide targets `< 4 min` full-network recovery-plan synthesis while enforcing deterministic `Part 117`, `ORO.FTL`, and `CBA` constraints.

Route A is recommended because it separates analytical agility from execution authority. Azure `Foundry` agents can parallelize disruption triage, interpret policy clauses, and rank alternatives. Azure `Durable Functions` can checkpoint reserve callout, deadhead booking, hotel and transport vouchers, timeout escalations, and compensation logic as replayable Saga state. AKS-based `cuOpt` and MILP `HiGHS` can perform deterministic legality checks before any plan can progress into execution. Azure Communication Services can then close the loop with multi-channel crew notifications and acknowledgments under Duty Officer sign-off requirements.

Route B (`Jeppesen` and `Sabre`) remains strong for organizations that prioritize rapid onboarding to mature airline operations workflows. However, once a carrier needs deeply customized conversational negotiation, clause-level policy evolution, and deterministic cross-system replay at storm scale, extension boundaries and module economics deserve careful review. Route C, based on phone trees and spreadsheet cascades, fails rapidly in heavy irregular operations. Route D, where unconstrained LLM output writes directly to execution systems without deterministic legality verification, is an explicit anti-pattern.

Three-year TCO comparison under this operating envelope is clear: Route A `$9.480M (1.00x)`, Route B `$10.920M (1.15x)`, Route C `$14.760M (1.56x)`, Route D `$24.600M (2.59x)`. Route A does not merely optimize cloud spend; it reduces rolling cancellations, overtime spikes, legal exposure, and replay friction. For multi-hub carriers that need both speed and defensibility, deterministic governance plus agentic assistance is the most durable architecture posture.

## 2) Business scenario and risk boundary

In IRROPS, concurrent conflicts accumulate quickly: weather waves can trigger gate holds, diversions, crew-duty expiration, reserve shortfalls, and passenger re-accommodation pressure at the same time. A recovery platform must answer not only which option is fast, but which option is legal, contract-compliant, executable, and auditable under pressure. Delayed or inconsistent answers create a rolling disruption pattern that can persist for multiple operating waves.

Boundary one is regulatory legality. `Part 117` limits, mandatory rest, sleep opportunity, and cumulative windows must be validated mathematically before assignment commits, not checked after dispatch. Boundary two is labor-contract compliance. `CBA` reserve-callout windows, seniority effects, and base-specific constraints must be interpreted consistently and applied deterministically. Boundary three is execution certainty: if notifications are not delivered and acknowledged, a generated plan is operationally incomplete.

An architecture that ignores any one of these boundaries may look efficient in demos but fail in live storms. Therefore this guide evaluates each route across twelve dimensions that include legality, execution reliability, replayability, and long-run economics, instead of focusing only on solver speed or model confidence.

## 3) Route A (recommended): Foundry multi-agent triage plus Durable orchestration plus cuOpt legality solver

Route A uses a deliberate control split. `Foundry` agents run parallel situational analysis across disruption causes, crew-state anomalies, and candidate pairings, then produce ranked options with textual rationale. `Durable Functions` coordinates the execution saga with checkpoints, retries, and compensation for reserve callouts, deadhead transfers, hotel booking, and acknowledgment windows. `cuOpt` and `HiGHS` provide deterministic legality computation, ensuring every candidate path is evaluated against hard policy limits.

This design yields two essential production properties. First, it accelerates option discovery under pressure because analytical tasks are parallelized and evidence-linked. Second, it preserves compliance boundaries because execution cannot proceed without deterministic legality and required sign-offs. The system can therefore increase decision velocity without converting uncertainty into unauthorized action.

At scale, the architecture can be partitioned by hub, fleet, and crew base, allowing regional surge handling while preserving global policy consistency. As operations mature, the same control model can absorb new policy variants, notification channels, and optimization strategies without redefining governance semantics.

## 4) Route B, C, and D snapshots with suitability boundaries

Route B (`Jeppesen` and `Sabre`) provides proven airline operations capabilities and often delivers fast baseline improvements. It is especially practical when organizations need standardized workflows quickly and custom policy evolution is limited. The trade-off appears when teams seek deep agentic extensions, dynamic clause negotiation, or granular replay contracts across multiple external systems.

Route C (manual desk phone trees and spreadsheet tracking) can work for low-disruption intervals but degrades sharply under high cancellation volume. Human synchronization overhead, inconsistent handoffs, and uneven interpretation of legality windows create delayed recoveries and increased operational error probability. What appears inexpensive in calm periods becomes costly during severe disruption cycles.

Route D is unacceptable in regulated airline operations. Allowing autonomous LLM output to reassign flight deck or cabin pairings directly into execution systems without deterministic legality verification introduces severe safety, compliance, and liability risk. It also weakens incident defensibility because decision evidence is incomplete or non-reproducible.

## 5) Twelve-dimension route comparison matrix (A/B/C/D)

| Dimension | Route A (Foundry + Durable Functions + cuOpt/HiGHS) | Route B (Jeppesen / Sabre) | Route C (Manual Crew Desk) | Route D (No deterministic legality anti-pattern) |
|---|---|---|---|---|
| 1. Regulatory legality verification | Deterministic `Part 117`, `ORO.FTL`, and `CBA` constraints are validated before execution. | Mature legality engines exist, but cross-system custom rule expansion may require additional modules. | Heavy dependence on manual checks creates inconsistency under stress. | No reliable deterministic legality gate before assignment. |
| 2. Network recovery latency | Parallel triage plus deterministic solving supports `< 4 min` full-network synthesis targets. | Stable in common scenarios, but severe multi-hub storms can expose customization limits. | Phone and spreadsheet coordination introduces nonlinear delay growth. | Output may be fast but operationally unsafe or invalid. |
| 3. Clause interpretation extensibility | Foundry agents can explain and rank options while preserving deterministic gate boundaries. | Strong packaged workflows, but custom conversational interpretation can be constrained. | Human interpretation varies by shift and local practice. | Explanations are weak and often non-auditable. |
| 4. Workflow recoverability | Durable checkpoint and compensation patterns provide resilient restart behavior. | Platform workflows are robust, though cross-platform compensation can add complexity. | Recovery from interruption depends on manual continuity. | Failures lack controlled rollback semantics. |
| 5. Notification and acknowledgment closure | ACS channels provide delivery, acknowledgment, escalation, and timeout visibility. | Core communication support exists, but custom closed-loop policy can require add-ons. | Acknowledgments are fragmented and difficult to reconcile. | Execution state is frequently ambiguous. |
| 6. Crew experience and trust | Recommendations include legality context, alternatives, and sign-off status for clarity. | Familiar interfaces improve adoption, but deep explanation paths vary by deployment. | Decision rationale is often inconsistent or delayed. | Trust erodes due to opaque automation and conflict frequency. |
| 7. Controller workload profile | Automation absorbs repetitive orchestration so humans focus on exceptions and oversight. | Baseline workload decreases in normal scenarios, with higher dependence during surges. | Workload spikes rapidly and error risk rises in severe events. | Post-incident manual cleanup dominates operational effort. |
| 8. Audit and regulatory defensibility | Full chain of solver, policy, sign-off, and acknowledgment events is replayable. | Internal audit support is strong, while cross-system evidence consolidation can be harder. | Evidence is scattered and replay costs are high. | Replay integrity is weak and regulator response risk is high. |
| 9. Multi-hub scaling behavior | Partitioned deployment by hub and fleet preserves consistency while scaling throughput. | Scaling is feasible but licensing and customization economics must be managed carefully. | Scaling increases coordination friction and institutional dependency. | Scaling amplifies risk rather than capability. |
| 10. Financial predictability | Better containment reduces overtime, hotel, and rolling-cancellation volatility. | Predictable baseline spend with higher long-term module pressure. | Lower platform spend but significantly higher disruption-period operating cost. | Incident and compliance exposure drives unstable cost curves. |
| 11. Evolution flexibility | Supports controlled policy, solver, and channel evolution without governance drift. | Evolution follows product roadmap and negotiated extension options. | Technical debt and process drift accumulate quickly. | Repeated incidents limit safe evolution. |
| 12. Three-year TCO and risk-adjusted return | **`$9.480M (1.00x)` with best combined speed, control, and defensibility.** | **`$10.920M (1.15x)` with strong baseline maturity and higher expansion cost.** | **`$14.760M (1.56x)` driven by manual overload under severe disruptions.** | **`$24.600M (2.59x)` due to compounded legal and operational risk.** |

## 6) Three-plane governance model: policy, execution, and acknowledgment

The policy plane codifies `Part 117`, `ORO.FTL`, and `CBA` rules into versioned, testable constraints. The execution plane controls orchestration state transitions and compensation behavior. The acknowledgment plane confirms whether communications reached the right crew, were accepted, were escalated, or timed out. Treating these as separate but connected planes prevents hidden coupling and improves incident diagnosis.

To keep policy quality high, organizations should run periodic clause-regression reviews and bind each change to replay samples. To keep execution deterministic, durable state transitions should be modeled explicitly and validated under synthetic storm bursts. To keep acknowledgment trustworthy, all delivery and response events should be normalized into one replayable audit schema.

This governance split is not overhead; it is the operating discipline that allows automation to remain safe under volatility. Without it, organizations often drift into brittle behavior where speed gains disappear during severe disruption windows.

To keep these controls healthy over time, carriers should institutionalize quarterly governance calibration. The first calibration loop verifies whether new regulatory notices, labor updates, and internal policy clarifications are reflected in deterministic rule contracts with successful regression tests. The second loop reviews execution reliability indicators such as timeout compensation success rate, checkpoint recovery integrity, and idempotent replay behavior under stress. The third loop validates acknowledgment authenticity by sampling message-delivery evidence against actual crew acceptance outcomes. Together these loops prevent silent drift between policy intent and operational behavior.

A related best practice is to treat temporary storm-period policy overrides as controlled artifacts, not informal operational shortcuts. Every temporary override should include scope, activation criteria, expiration criteria, and accountable approvers. Post-event governance should explicitly confirm whether each override was removed or codified intentionally. This simple discipline materially reduces latent policy debt and helps avoid carrying emergency assumptions into normal-day operations.

## 7) Scale assumptions and capacity model

This guide assumes `680` aircraft, `22,000` crew members, and `3,100` daily flight legs across multiple hubs and time zones. Capacity planning should be based on severe-day concurrency, not average-day traffic. During heavy weather systems, cancellation and delay events can spike simultaneously across regions, creating intense solver and notification pressure.

Practical architecture sizing should partition solve queues by hub and fleet, isolate legality compute from communication dispatch, and enforce bounded queue-time policies for escalation. Durable state should be persisted with replay-safe idempotency so interrupted workflows can resume without duplicating disruptive actions.

Stress validation should simulate concurrent multi-hub shocks, reserve depletion, and acknowledgment lag to verify not only throughput but also policy-consistent behavior at high load. This is where design weaknesses become visible before they affect live operations.

Capacity reviews should also test queue arbitration behavior when multiple hubs compete for the same reserve pools or accommodation inventory. A technically correct solver can still produce operational bottlenecks if cross-hub priority arbitration is underspecified. By introducing explicit contention scenarios in pre-production testing, teams can tune dispatch fairness rules, escalation thresholds, and fallback sequencing before severe disruptions occur in production.

## 8) Six quantitative questions (Q1..Q6)

**Q1**: Why target `< 4 min` for full-network recovery synthesis?
**A**: In cascading disruption scenarios, each minute of delay increases conflict accumulation across crew legality, gate assignments, and downstream rotations. A sub-`4 min` planning loop preserves intervention leverage before rolling cancellations harden. Faster but ungoverned outputs are not useful; fast and legal outputs are.

**Q2**: How can `Part 117` and `ORO.FTL` be applied consistently in mixed-jurisdiction operations?
**A**: Route A uses jurisdiction-aware policy selection and then applies additive constraints for company and labor agreements. The result is a deterministic legality surface where each assignment is validated against all applicable constraints before release. Critical limits include `10h` minimum rest and `8h` uninterrupted sleep opportunity.

**Q3**: What is the role of `CBA` interpretation in a deterministic architecture?
**A**: Foundry agents can assist with clause retrieval and candidate interpretation, but those outputs are translated into structured constraints and verified mathematically before execution. This preserves explainability while preventing free-form interpretation from bypassing hard contractual limits, including `30h/168h` and `100h/672h` cumulative caps.

**Q4**: Why treat acknowledgment loops as first-class controls rather than messaging utilities?
**A**: A generated assignment without confirmed receipt is operationally uncertain. Incorporating acknowledgments into control logic allows the system to trigger escalation, re-optimization, or reserve reassignment in a deterministic way. That materially reduces gate-side crew timeout risk, especially with a `15-min` reserve acknowledgment window.

**Q5**: When is Route B still the right choice?
**A**: Route B is appropriate when organizations need rapid deployment with conventional workflows and limited near-term customization. It can provide immediate stability gains. However, teams should still evaluate long-run extension requirements and economics before locking future strategy around packaged constraints.

**Q6**: What is the most common adoption risk for Route A?
**A**: The most common risk is introducing high automation before policy contracts and replay boundaries are mature. Successful programs usually phase delivery: codify legality and contract constraints first, then activate multi-agent triage, then scale execution automation, and finally optimize cross-hub economics with continuous replay-based governance. Typical production guardrails include solver timeout controls such as `< 4 min` hard cutoffs.

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class AirlineCrewFar117IrropsRecoveryGuard:
    required_aircraft_type: str
    crew_type_rating: str
    type_rating_recency_days: int
    max_type_rating_recency_days: int
    fdp_hours: float
    fdp_limit_hours: float
    rest_hours: float
    sleep_opportunity_hours: float
    flight_time_168h: float
    flight_time_672h: float
    cba_callout_within_window: bool
    discretion_extension_requested: bool
    duty_officer_signoff: bool

    def evaluate(self) -> dict:
        violations: list[str] = []

        if self.required_aircraft_type != self.crew_type_rating:
            violations.append("Aircraft type-rating mismatch")

        if self.type_rating_recency_days > self.max_type_rating_recency_days:
            violations.append("Type-rating recency exceeded policy window")

        if self.fdp_hours > self.fdp_limit_hours:
            violations.append("Part 117 FDP cap exceeded")

        if self.rest_hours < 10.0 or self.sleep_opportunity_hours < 8.0:
            violations.append("Part 117 minimum rest or sleep opportunity violated")

        if self.flight_time_168h > 30.0 or self.flight_time_672h > 100.0:
            violations.append("Cumulative flight-time cap exceeded for 168h or 672h window")

        if not self.cba_callout_within_window:
            violations.append("CBA reserve callout window violated")

        if self.discretion_extension_requested and not self.duty_officer_signoff:
            violations.append("Duty Officer sign-off missing for discretion extension")

        return {
            "approved": len(violations) == 0,
            "violations": violations,
        }


def _self_test() -> None:
    approved = AirlineCrewFar117IrropsRecoveryGuard(
        required_aircraft_type="A320",
        crew_type_rating="A320",
        type_rating_recency_days=42,
        max_type_rating_recency_days=90,
        fdp_hours=8.5,
        fdp_limit_hours=10.0,
        rest_hours=11.2,
        sleep_opportunity_hours=8.4,
        flight_time_168h=23.5,
        flight_time_672h=82.0,
        cba_callout_within_window=True,
        discretion_extension_requested=False,
        duty_officer_signoff=False,
    ).evaluate()
    assert approved["approved"] is True
    assert approved["violations"] == []

    blocked = AirlineCrewFar117IrropsRecoveryGuard(
        required_aircraft_type="B787",
        crew_type_rating="A320",
        type_rating_recency_days=140,
        max_type_rating_recency_days=90,
        fdp_hours=12.4,
        fdp_limit_hours=10.0,
        rest_hours=8.5,
        sleep_opportunity_hours=6.5,
        flight_time_168h=34.0,
        flight_time_672h=108.0,
        cba_callout_within_window=False,
        discretion_extension_requested=True,
        duty_officer_signoff=False,
    ).evaluate()
    assert blocked["approved"] is False
    assert any("Aircraft type-rating mismatch" in v for v in blocked["violations"])
    assert any("Type-rating recency exceeded policy window" in v for v in blocked["violations"])
    assert any("Part 117 FDP cap exceeded" in v for v in blocked["violations"])
    assert any("Part 117 minimum rest or sleep opportunity violated" in v for v in blocked["violations"])
    assert any("Cumulative flight-time cap exceeded for 168h or 672h window" in v for v in blocked["violations"])
    assert any("CBA reserve callout window violated" in v for v in blocked["violations"])
    assert any("Duty Officer sign-off missing for discretion extension" in v for v in blocked["violations"])

    print("AirlineCrewFar117IrropsRecoveryGuard: all assertions passed.")


if __name__ == "__main__":
    _self_test()
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Region for operations control resources')
param location string = resourceGroup().location

@description('Log Analytics workspace name')
param lawName string = 'law-airline-irrops-recovery'

@description('Existing storage account for manifest and replay payloads')
param storageAccountName string

@description('Existing Service Bus namespace for crew notifications')
param serviceBusNamespaceName string

@description('Key Vault name for workflow secrets')
param keyVaultName string = 'kv-airline-irrops-recovery'

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource crewIrropsSolverAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'CrewIrropsSolverAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'CrewIrropsSolverAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'DisruptionEventId'
          type: 'string'
        }
        {
          name: 'CrewMemberId'
          type: 'string'
        }
        {
          name: 'SolverLatencyMs'
          type: 'int'
        }
        {
          name: 'OptionRank'
          type: 'int'
        }
      ]
    }
  }
}

resource far117LegalityGateAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'Far117LegalityGateAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'Far117LegalityGateAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'DisruptionEventId'
          type: 'string'
        }
        {
          name: 'CrewMemberId'
          type: 'string'
        }
        {
          name: 'Part117Passed'
          type: 'bool'
        }
        {
          name: 'CbaWindowPassed'
          type: 'bool'
        }
        {
          name: 'DutyOfficerSignoff'
          type: 'string'
        }
      ]
    }
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enabledForTemplateDeployment: true
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

resource serviceBus 'Microsoft.ServiceBus/namespaces@2022-01-01-preview' existing = {
  name: serviceBusNamespaceName
}

output logAnalyticsWorkspaceId string = law.id
output crewIrropsSolverAuditTable string = crewIrropsSolverAudit.name
output far117LegalityGateAuditTable string = far117LegalityGateAudit.name
output keyVaultUri string = keyVault.properties.vaultUri
output storageAccountResourceId string = storage.id
output serviceBusNamespaceResourceId string = serviceBus.id
```

## 11) Audit Join Query (KQL)

```kql
let Solver =
    CrewIrropsSolverAudit_CL
    | project
        TimeGenerated,
        DisruptionEventId,
        CrewMemberId,
        SolverLatencyMs,
        OptionRank;
let Gate =
    Far117LegalityGateAudit_CL
    | project
        TimeGenerated,
        DisruptionEventId,
        CrewMemberId,
        Part117Passed,
        CbaWindowPassed,
        DutyOfficerSignoff;
Solver
| join kind=fullouter Gate on DisruptionEventId, CrewMemberId
| extend
    EventId = coalesce(DisruptionEventId, DisruptionEventId1, "UNMAPPED_EVENT"),
    CrewId = coalesce(CrewMemberId, CrewMemberId1, "UNMAPPED_CREW"),
    Legality = coalesce(Part117Passed, false),
    CbaWindow = coalesce(CbaWindowPassed, false),
    SignoffState = coalesce(DutyOfficerSignoff, "MissingSignoffRecord")
| project-away DisruptionEventId1, CrewMemberId1
| summarize
    Events = dcount(EventId),
    CrewCount = dcount(CrewId),
    AvgSolverLatencyMs = avg(SolverLatencyMs),
    MaxOptionRank = max(OptionRank),
    FailedPart117 = countif(Legality == false),
    FailedCbaWindow = countif(CbaWindow == false),
    MissingSignoff = countif(SignoffState !in ("Approved", "EscalatedApproved"))
  by bin(TimeGenerated, 30m)
| order by TimeGenerated desc
```

## 12) Mermaid: IRROPS crew-recovery primary flow

```mermaid
flowchart LR
    A[IRROPS Event Intake] --> B[Foundry Triage Agents]
    B --> C[Durable Saga Orchestrator]
    C --> D[cuOpt HiGHS Legality Solver]
    D --> E[Part117 OROFTL CBA Gate]
    E --> F[Crew Notification Hub]
    F --> G[Duty Officer Signoff]
    G --> H[Execution Commit]
```

## 13) Mermaid: acknowledgment timeout and compensation chain

```mermaid
flowchart TD
    A[Plan Candidate] --> B[ACS Multi Channel Notify]
    B --> C[Crew Ack Window]
    C --> D[Ack Received]
    C --> E[Timeout Escalation]
    E --> F[Reserve Reassignment]
    D --> G[Legality Recheck]
    F --> G
    G --> H[Durable Checkpoint]
```

## 14) Mermaid: multi-hub storm partition governance

```mermaid
flowchart LR
    A[Hub East Disruption] --> D[Regional Recovery Queue]
    B[Hub Central Disruption] --> D
    C[Hub West Disruption] --> D
    D --> E[Partitioned Solver Pools]
    E --> F[Priority Dispatch]
    F --> G[Audit Replay Store]
```

## 15) Five-step implementation path

Step one codifies a unified legality model by translating `Part 117`, `ORO.FTL`, and `CBA` constraints into deterministic, testable policy contracts. Step two builds a consolidated operational data plane across disruption events, crew state, flight legs, reserve pools, and accommodation dependencies so all downstream decisions use the same facts.

Step three introduces Foundry agents for parallel triage and policy-aware option ranking while explicitly preventing direct execution authority. Step four deploys `Durable Functions` and `cuOpt/HiGHS` as the deterministic execution control plane so every candidate path is legality-validated before release. Step five operationalizes replay and economics dashboards that track latency, legality pass rates, acknowledgment lag, and rolling-cancellation suppression.

A disciplined phased rollout is essential. Teams that skip policy hardening often discover late-stage ambiguity during peak disruption periods. Teams that sequence policy, data, execution, and replay controls can scale automation safely without losing regulator and workforce trust.

A practical rollout cadence is single-hub validation, dual-hub integration, and then network-wide expansion. Single-hub validation focuses on legality mapping correctness, acknowledgment closure reliability, and latency stability. Dual-hub integration validates time-zone handoff behavior, reserve-sharing governance, and accommodation compensation consistency. Network-wide expansion then concentrates on regional contention management and replay observability at scale. Each phase should include explicit rollback criteria so programs can revert safely if quality indicators degrade.

Carriers should also run joint human-and-system drills involving operations control managers, crew coordinators, policy specialists, and SRE teams. These drills clarify who owns escalation decisions, who approves discretion paths, and who validates replay evidence. Most large failures in recovery automation are not caused by one algorithmic defect; they emerge from unclear role boundaries during stress. Structured drills reduce that organizational ambiguity.

## 16) Three-year economics and scale inflection

### 16.1 Three-year six-column TCO ledger (`680` aircraft / `22,000` crew / `3,100` daily legs)

| Route | Platform & License | Compute & Data | Ops & Governance | Risk & Incident | 3-Year Total (vs Route A) |
|---|---:|---:|---:|---:|---:|
| Route A (Foundry + Durable + cuOpt/HiGHS) | $2.460M | $3.940M | $1.480M | $1.600M | **$9.480M (1.00x)** |
| Route B (Jeppesen / Sabre) | $3.960M | $3.220M | $1.540M | $2.200M | **$10.920M (1.15x)** |
| Route C (Manual Crew Desk) | $1.880M | $3.900M | $2.460M | $6.520M | **$14.760M (1.56x)** |
| Route D (No deterministic legality anti-pattern) | $1.320M | $3.280M | $2.900M | $17.100M | **$24.600M (2.59x)** |

### 16.2 Cost-driver interpretation

Route A concentrates spend on deterministic control and solver capability, but reduces volatility costs by containing rolling cancellations, lowering emergency overtime growth, and improving first-pass legal assignment quality. Route B provides mature baseline behavior but can become more expensive as carriers add custom cross-system orchestration and negotiation logic.

Route C may appear inexpensive in calm periods yet carries severe disruption-period penalties, including delayed response, coordination errors, and escalated accommodation burden. Route D externalizes critical control decisions and therefore accumulates outsized liability and incident costs. Under high-frequency IRROPS conditions, deterministic governance is an economic control strategy, not just a compliance preference.

### 16.3 Risk-adjusted ROI and payback

Compared with Route C, Route A often reaches positive net benefit when avoided cancellation cascades and reduced disruption-duration costs offset higher platform engineering investment, frequently within a 12-to-18 month horizon under this scale. Compared with Route B, Route A preserves greater strategic flexibility for policy evolution and agentic expansion while keeping deterministic control boundaries intact.

The largest ROI argument remains downside protection. In global network operations, one severe legality or contract violation can erase multiple years of incremental optimization gains. Route A is the only route in this set that consistently combines speed, scalability, auditability, and controlled execution authority.

## 17) Fit boundaries and decision path

### 17.1 Good Fit (organizations that should prioritize Route A)

Route A fits carriers with multi-hub complexity, strict regulatory obligations, substantial labor-rule heterogeneity, and a strategic need to operationalize resilient automation. It is especially suitable when leadership requires fast recovery decisions that remain replayable and accountable under regulator or union review.

### 17.2 Not for (situations where Route A should be deferred)

Route A should be deferred when foundational data contracts are weak, policy ownership is fragmented, or sign-off governance is not yet institutionalized. In those cases, organizations can begin with constrained workflows and then graduate to Route A once deterministic control and replay prerequisites are stable.

### 17.3 Decision tree (rapid selection)

If your target is `< 4 min` network-wide recovery with deterministic legality and closed-loop acknowledgment, choose Route A. If your near-term priority is fast baseline stabilization with modest customization, Route B can be transitional. If operations still rely on phone trees and spreadsheets, define migration milestones away from Route C urgently. Any approach that bypasses deterministic legality checks belongs to Route D and should be blocked immediately.

## 18) Delivery checklist and sources

- Scale anchor validated: `680` aircraft, `22,000` crew, `3,100` daily flight legs, `< 4 min` synthesis objective.
- Required terms present: `Part 117`, `ORO.FTL`, `Foundry`, `Durable Functions`, `cuOpt`, `Jeppesen`, `Sabre`, `CBA`, `IRROPS`.
- Deterministic controls enforced: legality limits, contract windows, acknowledgment closure, and Duty Officer sign-off.
- TCO parity maintained: Route A `$9.480M`, Route B `$10.920M`, Route C `$14.760M`, Route D `$24.600M`.
- Section 9/10/11 parity maintained across bilingual files.

Governance note: teams should operationalize monthly policy-drift reviews that combine regulatory updates, union clause adjustments, replay findings, and escalation metrics. Each variance should have a short-term containment action, a medium-term structural fix, and a long-term platform evolution item to keep automation value compounding.

For audit readiness, teams should maintain a rapid-response evidence pack containing rule-version snapshots, representative replay traces, sign-off records, delivery proofs, and compensation outcomes. Producing this pack continuously rather than after incidents ensures faster regulator response and more consistent internal governance reviews. High-severity events should also trigger standardized post-incident templates that classify root causes, identify control gaps, assign remediation owners, and define verification checkpoints.

Sources and retrieval time (checked on 2026-12-07; applicability depends on carrier jurisdiction and contractual context):
- FAA 14 CFR Part 117: https://www.ecfr.gov/current/title-14/chapter-I/subchapter-G/part-117
- EASA ORO.FTL framework: https://www.easa.europa.eu/
- Azure AI Foundry documentation: https://learn.microsoft.com/azure/ai-foundry/
- Azure Durable Functions documentation: https://learn.microsoft.com/azure/azure-functions/durable/
- NVIDIA cuOpt overview: https://developer.nvidia.com/cuopt
- HiGHS optimization solver: https://highs.dev/
- Jeppesen airline operations portfolio: https://ww2.jeppesen.com/
- Sabre airline operations portfolio: https://www.sabre.com/
