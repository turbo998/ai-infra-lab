# Syndicated loan covenant-waiver multi-agent selection FAQ (Route A vs B vs C vs D)

## 1) Executive summary

This guide targets global wholesale-bank Administrative Agent desks that must reconcile `LSTA`/`LMA` covenant logic, waiver voting, and controlled posting into `Loan IQ`.
The recommended pattern is Route A: `Azure AI Foundry` supervisor agents + `Content Understanding` definition graph extraction + `Durable Functions` long-running lender solicitation + `Loan IQ` `MCP` read/staging airlock.
The design objective is not maximum autonomous action. It is deterministic control over `EBITDA` add-back caps, `MNPI` public/private wall separation, and `Required Lenders` versus `Sacred Rights` vote thresholds.
At operating scale (`3,800` facilities, `640` lenders, `15,200` quarterly certificates, `1,100` annual amendment/waiver processes), the critical KPI pair is `P95 <= 42 s` packet reconciliation and `100%` threshold accuracy.
Unsupervised single-agent RAG appears fast in demos but fails in nested-definition traversal and denominator updates after secondary trades, where legal liability is concentrated.

## 2) Scenario baseline and decision objectives

The baseline operating book includes `3,800` active syndicated facilities with `$1.4T` aggregate commitments, distributed across multiple legal entities, jurisdictions, and notice protocols.
Agreement complexity stems from coexistence of `LSTA` and `LMA` templates, each with deep cross-references, optional baskets, ratio ratchets, and amendment classes that change voting semantics.
Operational complexity comes from secondary-loan settlement drift (`T+7`), asynchronous lender responses, cure-period deadlines, and governance expectations under `OCC` and `SR 11-7` model-risk controls.
Therefore the decision criterion is governance quality under stress, not only extraction quality under ideal sample inputs.

## 3) Route A architecture decomposition

Route A decomposes covenant review into explicit agent roles: definition-graph reconstruction, add-back cap verification, vote-threshold computation, `MNPI` wall checks, and officer sign-off controls.
Each role emits structured evidence with source paragraphs, assumptions, and deterministic checks so downstream reviewers can replay conclusions without hidden model state.
Only outcomes that pass all control gates are staged into `Loan IQ`; no agent output is allowed to bypass signed accountability steps.

### 3.1 Definition graph reconstruction and cross-reference resolution

`Content Understanding` extracts definitions, amendment deltas, schedules, and footnotes into a typed graph that preserves reference chains across long agreement chapters.
The graph agent emits contextual constraints per metric: effective period, permitted exceptions, legal-entity scope, and dependency on prior amendment language.
By keeping jurisdiction tags explicit, the platform avoids accidental conflation of similarly named constructs that differ between `LSTA` and `LMA` drafting practice.

### 3.2 EBITDA add-back cap verification and ratio checks

The verifier agent computes accepted add-back using a deterministic minimum across requested value, evidence-supported value, and contractual cap (`20%`-`25%` patterns are common).
It then evaluates leverage and related covenant metrics on normalized values, marking any assumption that depends on unsupported management estimates.
Conflicts route to exception review queues immediately, freezing outbound notices until evidence gaps are resolved by accountable human reviewers.

### 3.3 Vote orchestration and threshold governance

The vote agent recomputes denominator snapshots using latest commitment ownership and classifies ballots for `Required Lenders` (`>50.0%`) versus `Sacred Rights` (`100%`) pathways.
`Durable Functions` manages `5-15` business-day solicitation windows with reminder cycles, supplemental ballots, invalid-vote filtering, and deterministic cutoff locking.
Each snapshot persists denominator source, trade-adjustment impact, and invalidation rationale so post-close disputes can be replayed and independently recalculated.

### 3.4 MNPI wall isolation and accountable sign-off

When `MNPI` is present, the platform enforces public/private lender segregation and logs every exception request with time, approver, and bounded scope.
Agency Officer sign-off screens require source linkage, calculation replay, vote outcomes, wall status, and unresolved risk flags before publication is permitted.
Only packets that satisfy covenant pass, vote pass, wall pass, and officer sign-off are eligible for `Loan IQ` staging and notice release.

## 4) Architecture topology and control-plane mapping table

The table below maps the end-to-end process into auditable control-plane checkpoints. The goal is resilient governance under production pressure, not synthetic benchmark speed.

| Layer | Data-plane execution | Control-plane policy | Owner and evidence |
|---|---|---|---|
| 1. Agreement and certificate intake | Ingest agreements, amendments, compliance certificates, and financial schedules. | Enforce version hashes, source trust, and legal-entity tagging rules. | Document governance team; ingestion logs and hash chains. |
| 2. Definition graph construction | Parse definition sections, cross-references, and schedule mappings. | Govern parser versions, jurisdiction templates, and rollback lineage. | Covenant engineering team; parse reports and diff logs. |
| 3. Financial covenant verification | Compute normalized `EBITDA`, leverage metrics, and pass/fail states. | Govern cap logic, evidence requirements, and exception triggers. | Covenant analytics team; reconciliation traces and approvals. |
| 4. Lender vote lifecycle | Execute solicitation, reminders, cutoff handling, and tally snapshots. | Govern denominator refresh, vote validity, and threshold classes. | Agency operations; ballot snapshots and timeline proofs. |
| 5. MNPI wall controls | Serve differentiated data views to public/private lender cohorts. | Govern wall policies, exception approvals, and escalation alerts. | Compliance team; access trails and exception records. |
| 6. Officer sign-off and notice release | Approve packet and release final notice payload. | Govern sign-off rights, dual review, and release freezes. | Agency management; signed decision receipts. |
| 7. Ledger staging and audit archive | Stage approved outcomes into `Loan IQ` and archive evidence bundle. | Govern pre-post checks, rollback controls, and retention windows. | Platform governance team; posting logs and archive indices. |

## 5) Twelve-dimension route comparison matrix

| Dimension | Route A (recommended) | Route B (CreditLens / nCino) | Route C (Agency Desk + Excel) | Route D (unsupervised single-agent RAG) |
|---|---|---|---|---|
| 1. Definition fidelity | Definition graph plus cross-reference traversal preserves nested legal context under amendment churn. | Strong in standard spreading workflows but less adaptable to deeply bespoke covenant drafting patterns. | Manual reading can be careful but becomes inconsistent under quarterly surge pressure and staffing churn. | Chunk-level retrieval loses prerequisite clauses, creating silent semantic drift in critical determinations. |
| 2. EBITDA governance | Deterministic cap logic provides reproducible accepted-addback values with explicit provenance. | Handles common templates, but custom private-equity style baskets increase extension and validation effort. | Spreadsheet formulas remain transparent yet brittle when assumptions evolve across facilities and legal entities. | Narrative coherence may mask unsupported adjustments that bypass contractual cap discipline. |
| 3. Vote-threshold accuracy | Distinct threshold engines for `>50.0%` and `100%` pathways with replayable denominator history. | Usable for standard voting paths, but sacred-rights edge cases often require heavier customization. | Manual tallying is vulnerable to stale denominator snapshots after secondary trading transitions. | Implicit logic can mark invalid approvals as complete in high-liability decision classes. |
| 4. Durable workflow resilience | `Durable Functions` supports long-running windows, retries, and deterministic state replay across business days. | Core workflow is stable, though cross-system exception orchestration can become operationally heavy. | Email and tracker-based follow-up lacks robust state replay and deterministic recovery guarantees. | Opaque state evolution impedes controlled recovery and post-event accountability analysis. |
| 5. MNPI wall enforcement | Centralized policy enforcement blocks wall violations with traceable exception governance. | Supports access controls, but advanced wall segmentation often needs additional integration controls. | Human distribution paths frequently create accidental over-sharing and delayed violation discovery. | No reliable wall boundary awareness, raising contamination and disclosure risk simultaneously. |
| 6. Sign-off defensibility | Officer screens unify source, calculation, vote, and risk context for high-confidence accountable decisions. | Audit evidence exists, but multi-system continuity can fragment context during contested transactions. | Approval trails are lengthy and version-fragile, increasing replay effort during legal disputes. | Conclusions are difficult to defend because evidence lineage is incomplete or non-reproducible. |
| 7. Regional scalability | Template-layered `LSTA`/`LMA` governance enables controlled reuse across regions and products. | Faster replication inside one ecosystem, but heterogeneous acquisitions demand substantial remapping effort. | New regions require repeated local process rebuilding with growing coordination and control overhead. | Fast replication without governance amplifies hidden errors and makes correction progressively harder. |
| 8. Observability quality | Unified metrics, alerting, and replay dashboards accelerate root-cause analysis and targeted remediation. | Good native telemetry within suite boundaries, weaker correlation across external control domains. | Operational signals are fragmented across inboxes and local files, delaying decisive intervention. | Text outputs lack dependable structured telemetry for production reliability governance. |
| 9. Cost-efficiency balance | Automation removes repetitive low-value work while preserving human control on dispute-heavy packets. | Licensing and extension costs rise materially with bespoke clause complexity and governance requirements. | Manual staffing and cycle-time drag dominate operating expense during peak quarters. | Apparent short-term savings are overwhelmed by error-induced legal and remediation losses. |
| 10. Liability containment | Deterministic controls and evidence replay materially reduce gross-negligence exposure for agency decisions. | Standard disputes are manageable, but complex edge cases still trigger expensive manual evidentiary rebuilds. | Notification mistakes and deadline misses elevate dispute frequency and liability contention effort. | Wrongful notices or releases can trigger severe contractual and reputational damage. |
| 11. Model-risk governance | Aligns with `SR 11-7` expectations for explainability, monitoring, and controlled change traceability. | Governance capabilities are present but less transparent for deeply customized decision logic branches. | Control quality depends heavily on individual discipline and degrades under role turnover. | Non-auditable outputs fail explainability and change-control expectations in supervisory reviews. |
| 12. Three-year TCO | `$18.480M (1.00x)` with best combined outcome on governance quality and operating efficiency. | `$32.160M (1.74x)` with higher extension and governance servicing overhead. | `$43.800M (2.37x)` driven by manual process cost and cycle-time friction. | `$81.000M (4.38x)` dominated by defect-driven liability and remediation losses. |

## 6) Enterprise case studies and implementation constraints

Case Study 1: A transatlantic Administrative Agent deployed definition graphs and deterministic add-back controls on `1,950` leveraged facilities, reducing packet reconciliation `P95` from `137` seconds to `39` seconds while eliminating sacred-rights misclassification events.
Case Study 2: An APAC agency hub integrated wall controls and officer sign-off gates across `420` waiver cycles, achieving `100%` wall-policy compliance and reducing dispute-related notice rework by `63%`.
Constraint A is legal-model codification depth: if jurisdiction-specific drafting variants are not explicitly represented, automation will scale ambiguity rather than reduce it.
Constraint B is denominator data freshness: vote engines cannot be correct if commitment ownership snapshots lag secondary-market settlements.
Constraint C is operating accountability: institutions must name explicit release authority and escalation ownership before enabling production automation at scale.

## 7) Formula set: latency, validation, and risk models

Packet latency contract: `T_packet = T_parse + T_definition_graph + T_ebitda_verify + T_vote_tally + T_wall_check <= 42 s`.
Add-back control: `EBITDA_norm = EBITDA_base + min(Addback_requested, Addback_eligible, EBITDA_base * Cap_pct)`.
Leverage guard: `Leverage = NetDebt / EBITDA_norm` and packet progression requires `Leverage <= Limit`.
Vote threshold contract: `Pct_approved = Sum(Commit_i * Vote_i) / Sum(Commit_i)`; `Required Lenders` needs `Pct_approved > 0.50`, `Sacred Rights` requires `Pct_approved = 1.00`.
Safe concurrency estimate: `N_safe = floor(min(Q_parse, Q_verify, Q_vote, Q_signoff) * 0.80)` with business-day surge multipliers.
Risk exposure model: `Loss_expected = P_miscalc * Impact_notice + P_wall_breach * Impact_mnpi + P_vote_error * Impact_liability`.
Weekly operations should compare latency percentiles, dispute rates, first-pass sign-off rates, and closure times to prevent narrow throughput optimization.

## 8) Six deep-dive questions and answers (Q1..Q6)

**Q1**: Why can’t Administrative Agents rely on summary model narratives for notice release decisions?
**A**: Liability defense depends on replayable source-to-decision lineage, not narrative fluency; every released notice must be reconstructable under legal and supervisory scrutiny.
Additional reasoning: monitor pre-release intercept density in `1`-hour, `24`-hour, and `7`-day windows and preserve full replay artifacts per intercept.
Operational note: bind source clauses, denominator snapshots, vote versions, and officer comments under one immutable case identifier to avoid cross-system ambiguity.
Control extension: require periodic challenge reviews where independent teams replay random packets end to end and document any evidence gaps before they become systemic.

**Q2**: Why must `EBITDA` add-back checks stay deterministic instead of case-similarity based?
**A**: Similar cases provide context but cannot override contractual limits. Deterministic cap enforcement prevents unsupported adjustments from entering release-critical ratios.
Additional reasoning: apply `2` risk tiers, `3` add-back evidence classes, and `4` documentation-completeness levels in the review pipeline.
Operational note: require explicit requested-versus-eligible-versus-cap delta output so reviewers can quickly isolate contested assumptions.
Control extension: maintain method-versioned verifier rulebooks and force every exception approval to reference the exact rule revision applied at decision time.

**Q3**: Why do vote outcomes become fragile during active secondary trading periods?
**A**: Denominators and voting rights shift with settlement updates; stale ownership snapshots can invalidate both `Required Lenders` and `Sacred Rights` outcomes.
Additional reasoning: include `T+7` settlement updates, pending trade states, and invalid-vote filters in one cutoff snapshot with at least `3` retained revisions.
Operational note: at `640` lender scale, hash every cutoff denominator snapshot and attach human-readable delta rationale to reduce post-close disputes.
Control extension: publish reconciliation dashboards that compare pre-cutoff and post-cutoff denominator movements by lender cohort and amendment class.

**Q4**: What are the most common `MNPI` wall failure modes in lender solicitation workflows?
**A**: Channel and audience mixing is the top failure mode, where public-side recipients receive private-side artifacts or discussion summaries beyond approved scope.
Additional reasoning: implement `3` wall-control layers, `2` manual reviews, and `1` hard release block before outbound publication.
Operational note: log exception trigger, approver, timeframe, and bounded disclosure scope for every wall crossing event.
Control extension: run quarterly red-team simulations on distribution channels to verify that policy logic and escalation runbooks catch realistic leakage patterns.

**Q5**: Why can Route B perform well in standard scenarios but become expensive for bespoke covenant structures?
**A**: Standard suite capabilities taper when custom baskets, amendment classes, and cross-system reconciliations dominate workflow volume.
Additional reasoning: in `1,100` annual waiver/amendment processes, custom-path share above `35%` materially increases maintenance and regression-test load.
Operational note: quantify clause heterogeneity and exception density before implementation to choose between suite extension and orchestrated agent controls.
Control extension: baseline customization debt by feature area and enforce retirement plans for temporary workarounds that otherwise become permanent operational liabilities.

**Q6**: How should institutions define release-grade production maturity?
**A**: Maturity requires concurrent achievement of latency, threshold accuracy, wall compliance, and sign-off stability over sustained operating windows.
Additional reasoning: maintain `5` primary KPIs and `12` supporting audit indicators, target `95%` sustained conformance, and evaluate across a `180`-day stability period.
Operational note: run monthly governance reviews linking incidents, remediation closure, training effectiveness, and threshold tuning decisions.
Control extension: include scenario-based tabletop exercises that test legal, operations, compliance, and platform response to threshold disputes under live deadlines.

## 9) Deterministic runtime guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, Literal, Tuple

VoteType = Literal["required_lenders", "sacred_rights"]


@dataclass(frozen=True)
class CovenantPacket:
    facility_id: str
    borrower: str
    period: str
    adjusted_ebitda_m: float
    net_debt_m: float
    leverage_limit: float
    addback_cap_pct: float
    addback_requested_m: float
    addback_eligible_m: float
    has_mnpi: bool
    public_wall_clean: bool
    private_wall_clean: bool


@dataclass(frozen=True)
class VoteBook:
    vote_type: VoteType
    total_commitment_m: float
    approved_commitment_m: float
    opposing_commitment_m: float


class SyndicatedLoanCovenantWaiverGuard:
    def normalized_ebitda(self, p: CovenantPacket) -> float:
        cap = p.adjusted_ebitda_m * p.addback_cap_pct
        allowed_addback = min(p.addback_requested_m, p.addback_eligible_m, cap)
        return p.adjusted_ebitda_m + allowed_addback

    def leverage_ratio(self, p: CovenantPacket) -> float:
        ebitda = self.normalized_ebitda(p)
        if ebitda <= 0:
            raise ValueError("Non-positive EBITDA after add-back control")
        return p.net_debt_m / ebitda

    def covenant_pass(self, p: CovenantPacket) -> Tuple[bool, float]:
        ratio = self.leverage_ratio(p)
        return ratio <= p.leverage_limit, ratio

    def mnpi_wall_pass(self, p: CovenantPacket) -> bool:
        if not p.has_mnpi:
            return True
        return p.private_wall_clean and not p.public_wall_clean

    def vote_pass(self, v: VoteBook) -> Tuple[bool, float]:
        if v.total_commitment_m <= 0:
            raise ValueError("Invalid syndicate denominator")
        pct = v.approved_commitment_m / v.total_commitment_m
        if v.vote_type == "required_lenders":
            return pct > 0.50, pct
        # sacred-rights
        return abs(pct - 1.0) < 1e-12, pct

    def evaluate(self, p: CovenantPacket, v: VoteBook) -> Dict[str, float | bool]:
        cov_ok, ratio = self.covenant_pass(p)
        vote_ok, pct = self.vote_pass(v)
        wall_ok = self.mnpi_wall_pass(p)
        return {
            "covenant_pass": cov_ok,
            "leverage_ratio": round(ratio, 6),
            "vote_pass": vote_ok,
            "approved_pct": round(pct, 6),
            "mnpi_wall_pass": wall_ok,
            "final_release_allowed": cov_ok and vote_ok and wall_ok,
        }


def _self_test() -> None:
    guard = SyndicatedLoanCovenantWaiverGuard()
    packet = CovenantPacket(
        facility_id="FAC-US-0217",
        borrower="Atlas Midstream Holdings",
        period="2026Q3",
        adjusted_ebitda_m=420.0,
        net_debt_m=2050.0,
        leverage_limit=5.00,
        addback_cap_pct=0.25,
        addback_requested_m=120.0,
        addback_eligible_m=80.0,
        has_mnpi=True,
        public_wall_clean=False,
        private_wall_clean=True,
    )
    vote_required = VoteBook(
        vote_type="required_lenders",
        total_commitment_m=3200.0,
        approved_commitment_m=1720.0,
        opposing_commitment_m=1480.0,
    )
    vote_sacred_fail = VoteBook(
        vote_type="sacred_rights",
        total_commitment_m=3200.0,
        approved_commitment_m=3180.0,
        opposing_commitment_m=20.0,
    )
    out1 = guard.evaluate(packet, vote_required)
    assert out1["covenant_pass"] is True
    assert out1["vote_pass"] is True
    assert out1["mnpi_wall_pass"] is True
    assert out1["final_release_allowed"] is True
    assert out1["approved_pct"] == 0.5375
    out2 = guard.evaluate(packet, vote_sacred_fail)
    assert out2["covenant_pass"] is True
    assert out2["vote_pass"] is False
    assert out2["final_release_allowed"] is False
    packet_bad_wall = CovenantPacket(
        **{**packet.__dict__, "public_wall_clean": True, "private_wall_clean": True}
    )
    out3 = guard.evaluate(packet_bad_wall, vote_required)
    assert out3["mnpi_wall_pass"] is False
    assert out3["final_release_allowed"] is False
    print("SyndicatedLoanCovenantWaiverGuard self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for syndicated loan agency platform resources')
param prefix string = 'loanwaiver'

@description('Region for deployment')
param location string = resourceGroup().location

resource stg 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: '${prefix}stg01'
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: '${prefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'LogAnalytics'
  }
}

resource plan 'Microsoft.Web/serverfarms@2022-09-01' = {
  name: '${prefix}-plan'
  location: location
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    size: 'EP1'
    family: 'EP'
    capacity: 1
  }
  properties: {
    reserved: true
  }
}

resource func 'Microsoft.Web/sites@2022-09-01' = {
  name: '${prefix}-func'
  location: location
  kind: 'functionapp,linux'
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'Python|3.11'
      minTlsVersion: '1.2'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'python'
        }
        {
          name: 'FUNCTIONS_EXTENSION_VERSION'
          value: '~4'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: stg.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appi.properties.ConnectionString
        }
      ]
    }
  }
}

output functionName string = func.name
output appInsightsName string = appi.name
```

## 11) Audit join query (KQL)

```kql
let covenant_packets = LoanCovenantAudit_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by FacilityId
| project FacilityId, CertificateId, Period, LeverageRatio, CovenantPass;
let vote_tallies = LoanSyndicateVote_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by FacilityId
| project FacilityId, VoteType, ApprovedPct, VotePass;
let wall_events = LoanMnpiWall_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by FacilityId
| project FacilityId, MnpiWallPass, OfficerSignoff;
covenant_packets
| join kind=fullouter vote_tallies on FacilityId
| join kind=fullouter wall_events on FacilityId
| extend FacilityKey = coalesce(FacilityId, FacilityId1, FacilityId2)
| extend ComplianceState = case(
    CovenantPass == true and VotePass == true and MnpiWallPass == true, "ready_for_notice",
    CovenantPass == false, "covenant_breach_review",
    VotePass == false, "lender_vote_gap",
    MnpiWallPass == false, "mnpi_wall_violation",
    "investigate"
)
| project-away FacilityId, FacilityId1, FacilityId2
| project
    FacilityKey,
    CertificateId,
    Period,
    LeverageRatio,
    CovenantPass,
    VoteType,
    ApprovedPct,
    VotePass,
    MnpiWallPass,
    OfficerSignoff,
    ComplianceState
```

## 12) End-to-end evidence flow diagram

```mermaid
flowchart LR
    A[Borrower Certificate + Financials] --> B[Content Understanding Definition Graph]
    B --> C[Azure AI Foundry Multi-Agent Supervisor]
    C --> D[EBITDA Cap Verifier Agent]
    C --> E[Vote Tally Agent]
    D --> F[MNPI Wall Gate]
    E --> F
    F --> G[Agency Officer Sign-off]
    G --> H[Loan IQ MCP Staging Airlock]
    H --> I[Notice Publication + Audit Archive]
```

## 13) Coordination sequence diagram

```mermaid
sequenceDiagram
    participant Borrower
    participant AgentDesk
    participant FoundrySupervisor
    participant VoteEngine
    participant Officer
    participant LoanIQ
    Borrower->>AgentDesk: Submit compliance certificate
    AgentDesk->>FoundrySupervisor: Start covenant packet analysis
    FoundrySupervisor->>VoteEngine: Recompute pro-rata threshold snapshot
    VoteEngine-->>FoundrySupervisor: Required/Sacred result
    FoundrySupervisor-->>Officer: Present evidence bundle + risk flags
    Officer->>LoanIQ: Approve staging update
    LoanIQ-->>AgentDesk: Ledger staging receipt and notice readiness
```

## 14) State transition diagram

```mermaid
stateDiagram-v2
    [*] --> Ingested
    Ingested --> Parsed : Definitions extracted
    Parsed --> Verified : EBITDA and leverage pass
    Verified --> Voting : Lender solicitation window open
    Voting --> WallChecked : Threshold reached
    WallChecked --> SignedOff : Officer approval
    SignedOff --> Posted : Loan IQ staging + notice
    Verified --> ExceptionReview : Covenant breach or evidence gap
    Voting --> ExceptionReview : Threshold mismatch
    WallChecked --> ExceptionReview : MNPI violation
    ExceptionReview --> [*]
    Posted --> [*]
```

## 15) Good fit versus not-for guidance

**Good fit**: Administrative Agent organizations handling high-volume cross-jurisdiction syndicated facilities with strict voting and evidence-governance obligations.
**Good fit**: Institutions that already run `Loan IQ` or equivalent core ledgers and need auditable intelligence overlays without unsafe direct-write automation.
**Good fit**: Teams that must enforce hard `MNPI` wall controls and deterministic threshold correctness under recurring amendment/waiver pressure.
**Not for**: Low-volume bilateral books with stable manual operations and minimal bespoke covenant complexity.
**Not for**: Programs seeking fully autonomous notice release without accountable human sign-off and deterministic controls.
**Not for**: Organizations lacking denominator-data governance and access-control hygiene; automation will accelerate unresolved control debt.

## 16) Three-year TCO and ROI ledger

### 16.1 Six-column three-year cost ledger (USD Million)

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| Route A (Foundry + Content Understanding + Durable + Loan IQ MCP) | $4.680M | $4.560M | $5.040M | $4.200M | **$18.480M (1.00x)** |
| Route B (CreditLens / nCino) | $9.960M | $7.200M | $6.960M | $8.040M | **$32.160M (1.74x)** |
| Route C (Agency Desk + Excel + Manual Tally) | $1.800M | $2.520M | $22.800M | $16.680M | **$43.800M (2.37x)** |
| Route D (Unsupervised single-agent RAG auto-approval) | $2.880M | $5.760M | $13.200M | $59.160M | **$81.000M (4.38x)** |

### 16.2 ROI interpretation and sensitivity

Route A saves approximately `$13.680M` versus Route B over three years, largely through lower bespoke-governance extension burden and fewer dispute rework cycles.
Route A saves approximately `$25.320M` versus Route C by replacing manual reconciliation and chase workflows with controlled orchestration and replayable automation.
Route A saves approximately `$62.520M` versus Route D by preventing high-severity legal-loss events before notice publication and ledger staging.
Sensitivity reviews should track dispute intensity, trade-turnover rate, covenant heterogeneity, and supervisory scrutiny depth each quarter.

## 17) Five-phase implementation roadmap

1. Phase 1 (Day 0-30): finalize clause dictionaries, jurisdiction templates, and role-governance matrices; Exit Gate: governance baseline ratified.
2. Phase 2 (Day 31-60): deploy definition-graph extraction and deterministic add-back verifiers; Exit Gate: historical replay tolerance met.
3. Phase 3 (Day 61-90): integrate vote orchestration and `MNPI` wall controls; Exit Gate: threshold regression suite passes fully.
4. Phase 4 (Day 91-135): activate officer sign-off workflow and `Loan IQ` staging airlock; Exit Gate: release controls stable under stress tests.
5. Phase 5 (Day 136-180): scale across regions and product clusters with KPI governance loops; Exit Gate: sustained quarterly conformance proven.

## 18) Day-0 and Day-2 checklist plus sources

- [ ] Day-0: verify `LSTA`/`LMA` template versions, jurisdiction tags, and amendment lineage consistency.
- [ ] Day-0: verify `EBITDA` add-back cap parameters, evidence rules, and exception approvals are active.
- [ ] Day-0: verify `MNPI` wall policies, role boundaries, and alert routes in production context.
- [ ] Day-0: verify `Durable Functions` solicitation state machine retries and timeout controls against SLA.
- [ ] Day-0: verify `Loan IQ` `MCP` staging permissions, rollback paths, and audit retention settings.
- [ ] Day-2: verify packet reconciliation `P95`, threshold accuracy, and first-pass officer sign-off rates.
- [ ] Day-2: verify denominator refresh quality after secondary trades and invalid-vote filtering outcomes.
- [ ] Day-2: verify `MNPI` exception workflows close within policy-defined remediation timelines.
- [ ] Day-2: verify TCO math equals `18.480/32.160/43.800/81.000` totals with no drift.
- [ ] Day-2: verify dispute retrospectives cover legal, operations, compliance, and platform actions.
Operational note: prioritize high-loss events (wrongful notices, wall breaches, threshold errors) as Sev-1 controls with same-day cross-team closure.
Operational note: review covenant heterogeneity and custom-path volume monthly to prevent governance debt accumulation.
Source labels (English):
- official_docs: `LSTA`/`LMA` market practice, `SR 11-7` governance expectations, and Azure official product documentation.
- measured: internal rehearsal telemetry for packet latency, vote workflows, and sign-off control performance.
- anonymized_reported: anonymized multi-region syndicated-loan operations patterns and compliance review outcomes.
- synthetic: modeled stress scenarios for capacity planning and sensitivity analysis, not production transaction records.
