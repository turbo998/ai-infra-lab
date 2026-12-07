# Clinical Trial ICH E6(R3) RBQM and SDV Multi-Agent Selection FAQ: Route A (Azure AI Foundry + Durable Functions + Medidata Rave + Veeva Vault, recommended) vs Route B (IQVIA / Clario) vs Route C (on-site CRA full monitoring) vs Route D (unvalidated LLM auto-closure anti-pattern)

## 1) Executive summary

This guide addresses the core tension in modern Phase III operations under `ICH E6(R3)`: organizations must accelerate `RBQM` detection and remediation while preserving blinding integrity, inspection-grade evidence continuity, and cross-region execution consistency.
At a baseline of `18` concurrent studies, `1,450` sites, `42,000` participants, `6.8M` annual eCRF events, and `1.9M` annual ePRO events, any automation path without deterministic gates can convert local quality drift into portfolio-scale operational risk.
Route A combines `Azure AI Foundry`, `Durable Functions`, `Medidata Rave`, `Veeva Vault`, and `21 CFR Part 11` aligned audit controls to deliver explainable decisions with bounded remediation latency and predictable economics.

## 2) Workload baseline and decision objective

The ingestion boundary uses `Medidata Rave Web Services (RWS)` and `Clinical Views` with `ODM v1.3.2` incremental extraction, applying idempotent upserts by subject, visit, and form-change watermark so replay behavior remains deterministic.
Operational traceability binds `Veeva Vault CTMS` Monitoring Event records with `eTMF` artifacts under the `TMF Reference Model`, ensuring every closure action can be linked to monitoring context, CAPA rationale, and controlled evidence references.
Lineage requirements explicitly follow `CDISC SDTM IG v3.4` domains `DM`, `AE`, `EX`, `DS`, `LB`, and `QS`, so sponsors can reproduce source-to-analysis transformations with field-level provenance during inspection challenge workflows.
The statistical layer applies `Mahalanobis distance D_M^2` multivariate outlier detection to surface digit-preference and vital-sign rounding fabrication patterns that often evade univariate monitoring thresholds.
For low-enrollment sites (`<8` subjects/site), `Poisson-Gamma` empirical Bayes shrinkage is used to stabilize event-rate inference and reduce noisy over-escalation that can otherwise consume monitor bandwidth without quality benefit.
A deterministic temporal guard enforces `ICF signature timestamp <= first study procedure timestamp`; any violation remains blocked from auto-closure until dual-signoff and documented adjudication are complete.

## 3) Route A architecture decomposition

Route A separates gateway policy control, durable escalation state, deterministic statistical adjudication, human signoff, and immutable audit persistence so model interpretation does not weaken compliance execution boundaries.
`APIM` governs identity, protocol, and quota controls at ingress, `Durable Functions` persists state transitions and compensation logic, and `Azure AI Foundry` provides structured rationale payloads that can be inspected and challenged.

### 3.1 Control-plane and data-plane boundary model

The control plane owns policy versions, accountability routing, budget guardrails, and audit anchors, while the data plane handles event ingestion, feature derivation, scoring execution, and replay packaging for downstream review teams.
This split allows policy evolution without breaking extraction contracts, and it lets sponsor and CRO teams run differentiated workflows inside one governed architecture.

### 3.2 Deterministic RBQM and QTL enforcement engine

The adjudication graph evaluates `D_M^2` outlier vectors, `Poisson-Gamma` shrunk event rates, informed-consent timing constraints, query-age thresholds, and SDV backlog limits with versioned rule metadata.
When QTL thresholds are breached, the workflow deterministically enters a mandatory dual-signoff branch and prevents high-impact closure until accountable reviewers complete traceable adjudication.

### 3.3 Blinding firewall and dual-signoff closure protocol

Blinded and unblinded channels are separated by role scope, tenant scope, and policy scope, and every cross-scope access attempt is blocked, alerted, and auditable by design rather than by prompt convention.
Lead CRA and Medical Monitor approvals are both required before closure writeback, and the final record stores approver identity, decision rationale, and immutable evidence pointers.

### 3.4 Operational resilience and observability contract

Durable checkpoints and compensating actions maintain escalation continuity during upstream jitter, queue pressure, and regional failover, avoiding opaque half-committed closure states.
The observability contract tracks QTL breach rate, KRI trigger rate, dual-signoff latency, blinding interception ratio, and replay success so optimization remains evidence-driven.

## 4) Flagship SVG and interactive workbench assets

The flagship swimlane diagram and both H5 artifacts share the same formulas and ledger values so architecture review, simulation review, and signoff review remain numerically consistent.
![Clinical Trial ICH E6(R3) RBQM Multi-Agent Selection Architecture](assets/11-clinical-trial-ich-e6r3-rbqm-multi-agent-selection.svg)
- Flagship architecture SVG: `docs/azure-agent-infra/assets/11-clinical-trial-ich-e6r3-rbqm-multi-agent-selection.svg`
- Interactive workbench H5: `workshops/azure-agent-infra/h5/guide-573-rbqm-workbench.html`
- 7-card benchmark deck H5: `workshops/azure-agent-infra/h5/guide-573-benchmark-cards.html`

## 5) Twelve-dimension comparison matrix

| Dimension | Route A (Recommended) | Route B (Commercial Vertical Suites) | Route C (Traditional On-Site Monitoring) | Route D (Anti-Pattern) |
|---|---|---|---|---|
| 1. Regulatory defensibility | Deterministic rule traces and signed approvals produce replayable inspection evidence for every closure decision. | Mature templates improve startup speed, but black-box scoring and export limits reduce sponsor explanatory control. | Evidence assembly remains manual and fragmented across trackers, producing inconsistency under concurrent global studies. | Unvalidated closure automation creates critical inspection failure exposure and delayed corrective action cycles. |
| 2. Blinding segregation | Role-scoped tenancy and policy gates enforce strict separation before retrieval and before decision writeback. | Segregation controls exist, yet cross-system harmonization often requires additional governance and expensive integration work. | Segregation depends on human discipline and process handoffs, so accidental boundary violations increase. | Unvalidated joins can expose randomization content and invalidate confirmatory statistical assumptions. |
| 3. Detection and escalation speed | KRI and QTL signals escalate through durable workflows with deterministic SLA tracking and bounded retries. | Templates can trigger quickly, but advanced custom thresholds increase configuration drift and testing burden. | Signal detection depends on delayed visits and retrospective spreadsheets, producing long intervention lag. | Signal quality remains unverified, false positives and false negatives accumulate, and escalation reliability stays weak. |
| 4. SDV efficiency profile | Targeted SDV is risk-tiered and concentrates effort on high-impact protocol and safety variance. | Strategy tooling exists, but per-trial commercial pricing creates steeper long-term operating curves. | Default full SDV consumes high travel and labor budgets with limited incremental quality gain. | Auto-close behavior can hide unresolved anomalies and amplify downstream medical review liability. |
| 5. CDISC lineage continuity | Each transformation stores source, mapping version, and target context for reproducible ODM and SDTM audits. | Core lineage support is available, but deep custom extraction often depends on vendor-controlled interfaces. | Lineage is scattered across local files and manual logs, reducing reconstruction reliability. | Lineage gaps prevent consistent regulator reconstruction and sponsor root-cause verification. |
| 6. Accountability clarity | Dual signoff by Lead CRA and Medical Monitor is mandatory and immutable for high-severity quality events. | Role templates are mature, but sponsor-specific accountability mapping often needs additional process overlays. | Responsibility boundaries drift through email threads, creating slow dispute resolution and weak closure ownership. | No durable accountability anchor is enforced, so dispute handling remains subjective. |
| 7. Integration portability | APIM MCP abstraction decouples source systems and preserves migration options as trial portfolios evolve. | Vertical integration can be efficient, yet interoperability flexibility narrows as bespoke modules accumulate. | Manual bridges require repeated rebuilds during expansion and increase operational fragility. | Short-term convenience produces long-term lock and disruption risk because controls are undocumented. |
| 8. Performance resilience | Stateful retries and compensation flows preserve continuity during bursts and maintain bounded latency. | Baseline stability is acceptable, but deep exception observability can remain vendor constrained. | Throughput depends on staffing rhythm and travel cadence, causing large planning variance. | Failure handling lacks controlled recovery states, so incident blast radius and remediation time both expand. |
| 9. Decision transparency | Rule thresholds and model features are sponsor-auditable and can be tuned through explicit governance. | Scoring utility is strong, but rationale transparency can be insufficient for strict forensic challenges. | Human interpretation dominates and causes cross-trial inconsistency in rationale quality. | Decision rationale is non-verifiable and non-repeatable, making regulatory defense materially weak. |
| 10. Global rollout fitness | Policy templates and audit controls are parameterized for multi-region deployment with local overlays. | Regional enablement is possible, but legal adaptation often adds subscription and services burden. | Regional rollout is people-dependent and replicates variance-prone manual procedures. | Cross-region scaling amplifies compliance divergence because entry controls are not enforced. |
| 11. Operating sustainability | Automation and governance standards reduce attrition impact and preserve continuity of monitoring quality outcomes. | Continuity can be good, but budget elasticity and roadmap control remain constrained by commercial terms. | Travel-heavy operations drive burnout and turnover, reducing institutional memory and quality consistency. | Sustainability is low because the model depends on ad hoc scripts and individual heroics. |
| 12. Three-year TCO | `$12.360M (1.00x)` with best combined performance on control, speed, and explainability. | `$19.440M (1.57x)` with faster startup but higher long-term commercial and explainability burden. | `$24.960M (2.02x)` where labor and travel drag compound while detection lag remains high. | `$41.280M (3.34x)` where compliance rework and unblinding incidents dominate total loss exposure. |

## 6) Regulatory mapping and compliance control model

Case archetype 1 (Global Oncology Phase III): `780` sites with RECIST 1.1 central imaging and SAE `24h` pharmacovigilance alignment require closure evidence that can be replayed quickly under sponsor and regulator challenge.
Case archetype 2 (Rare-Disease and Immunology decentralized hybrid): `670` EU/US/APAC sites combining ePRO and home-nursing workflows under `ICH E6(R3)` Annex 2 demand equivalent blinding controls and signature integrity even for remote interactions.
Across both archetypes, compliance strategy requires deterministic replay of source events, mapping versions, threshold states, approver identity, and timestamped decision payloads for every high-severity pathway.
If any branch cannot satisfy `21 CFR Part 11` signature binding, `CDISC` lineage replayability, or blinding-domain separation, the system must fail closed into controlled human review rather than auto-close.

## 7) Cost assumptions, formulas, and simulation envelope

The travel anchor formula is `VisitSpend_3yr = N_sites * Visits_per_site_yr * $3,400 * 3`, with `N_sites = 1,450`, Route C baseline density at `6.4` visits/site/year, and Route A targeted SDV operating point at `2.6` visits/site/year.
Using this anchor, travel-only gross difference is `Delta_Travel = 1,450 * (6.4 - 2.6) * $3,400 * 3`, then net economics are reconciled with platform spend, adjudication labor, and compliance-preparation offsets.
Compute sizing is modeled as `TokenCompute_yr = Events_yr * AvgTokens_event / EffectiveTokensPerSecond`, with risk-tiered routing so high-severity events receive deeper interpretation budgets while low-severity events use lightweight paths.
Regulatory slip exposure is modeled as `LockSlipExposure = Delay_days * $480K/day`, where `$480K/day` represents the blended loss anchor for FDA BIMO Form `483` follow-on delay and database-lock slippage.
All ledger assumptions in this section are synchronized to the H5 workbench and card deck to prevent narrative-versus-visual arithmetic drift.

## 8) Six deep-dive questions and answers (Q1..Q6)

**Q1**: Why should RBQM and SDV escalation run in one durable workflow instead of disconnected scripts and ticket queues?
**A**: At `18` studies and `1,450` sites, disconnected tooling introduces state drift between trigger detection, human review, and closure writeback. `Durable Functions` keeps deterministic replay and bounded retries so high-severity actions close within a defendable `72`-hour governance envelope.

**Q2**: Why is dual signoff by Lead CRA and Medical Monitor a hard policy requirement instead of a best-practice suggestion?
**A**: At `42,000` participants, one role can miss context that another role can catch. Dual signoff separates operational feasibility from medical risk accountability and improves `21 CFR Part 11` attribution fidelity for inspection readiness.

**Q3**: How can Medidata Rave and Veeva Vault integration preserve CDISC consistency without creating lineage ambiguity at scale?
**A**: The control plane should bind each field to source system, mapping version, target domain, and processing timestamp, then persist lineage checkpoints for every transformation stage. This supports deterministic replay across `6.8M` annual eCRF records.

**Q4**: Why is Route B not recommended when IQVIA and Clario provide mature templates and fast deployment paths?
**A**: Route B can reduce startup lead time, but sponsor-level explanatory control over scoring internals and cross-system evidence extraction often remains constrained. As data volume and protocol complexity increase, governance overhead rises materially.

**Q5**: Does Route C still have value in a modern architecture, and if so, where should it be used without becoming the default bottleneck?
**A**: Route C remains useful for exceptional forensic follow-up and targeted remediation visits, but as a primary model it introduces `6` to `10` week detection lag that expands protocol-deviation accumulation and closure backlog risk.

**Q6**: Why is Route D considered a prohibited anti-pattern instead of an aggressive automation strategy for faster throughput?
**A**: Unvalidated LLM auto-closure over raw exports can cross blinding boundaries, invalidate `ICH E9` assumptions, and fail `21 CFR Part 11` auditability. The resulting Form `483` exposure and lock-delay rework costs outweigh short-term throughput gains.

## 9) Deterministic runtime guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Sequence


@dataclass(frozen=True)
class TrialSignalRecord:
    trial_id: str
    site_id: str
    role_scope: str
    is_unblinded_dataset: bool
    has_medical_monitor_signoff: bool
    has_lead_cra_signoff: bool
    qtl_breach_score: float
    kpi_icf_to_procedure_hours: float
    kpi_query_age_hours: float
    kpi_sdv_backlog_ratio: float
    kris: tuple[float, ...]


@dataclass(frozen=True)
class ClinicalRbqmIchE6r3Guard:
    qtl_threshold: float = 1.0
    max_icf_to_procedure_hours: float = 24.0
    max_query_age_hours: float = 72.0
    max_sdv_backlog_ratio: float = 0.18

    def assert_blinding_firewall(self, records: Sequence[TrialSignalRecord]) -> None:
        for rec in records:
            if rec.role_scope == "BLINDED" and rec.is_unblinded_dataset:
                raise AssertionError(f"{rec.trial_id}/{rec.site_id}: blinded role cannot read unblinded dataset")

    def assert_dual_signoff_before_query_close(self, records: Sequence[TrialSignalRecord]) -> None:
        for rec in records:
            if rec.qtl_breach_score >= self.qtl_threshold:
                if not (rec.has_medical_monitor_signoff and rec.has_lead_cra_signoff):
                    raise AssertionError(
                        f"{rec.trial_id}/{rec.site_id}: qtl breach requires medical monitor and lead cra signoff"
                    )

    def assert_kri_and_qtl_guards(self, records: Sequence[TrialSignalRecord]) -> None:
        for rec in records:
            if rec.kpi_icf_to_procedure_hours > self.max_icf_to_procedure_hours:
                raise AssertionError(f"{rec.trial_id}/{rec.site_id}: icf-procedure lag exceeds guardrail")
            if rec.kpi_query_age_hours > self.max_query_age_hours:
                raise AssertionError(f"{rec.trial_id}/{rec.site_id}: query age exceeds guardrail")
            if rec.kpi_sdv_backlog_ratio > self.max_sdv_backlog_ratio:
                raise AssertionError(f"{rec.trial_id}/{rec.site_id}: sdv backlog exceeds guardrail")
            if not rec.kris:
                raise AssertionError(f"{rec.trial_id}/{rec.site_id}: at least one kri score is required")


def _sample_records() -> list[TrialSignalRecord]:
    return [
        TrialSignalRecord(
            trial_id="PH3-ONC-018",
            site_id="US-1042",
            role_scope="BLINDED",
            is_unblinded_dataset=False,
            has_medical_monitor_signoff=True,
            has_lead_cra_signoff=True,
            qtl_breach_score=0.82,
            kpi_icf_to_procedure_hours=6.5,
            kpi_query_age_hours=18.0,
            kpi_sdv_backlog_ratio=0.09,
            kris=(0.12, 0.18, 0.21),
        ),
        TrialSignalRecord(
            trial_id="PH3-IMM-007",
            site_id="DE-2207",
            role_scope="BLINDED",
            is_unblinded_dataset=False,
            has_medical_monitor_signoff=True,
            has_lead_cra_signoff=True,
            qtl_breach_score=1.08,
            kpi_icf_to_procedure_hours=9.0,
            kpi_query_age_hours=35.0,
            kpi_sdv_backlog_ratio=0.14,
            kris=(0.27, 0.31, 0.29),
        ),
    ]


def _run_self_test() -> None:
    guard = ClinicalRbqmIchE6r3Guard()
    records = _sample_records()
    guard.assert_blinding_firewall(records)
    guard.assert_dual_signoff_before_query_close(records)
    guard.assert_kri_and_qtl_guards(records)
    print("ClinicalRbqmIchE6r3Guard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for clinical rbqm resources')
param prefix string = 'rbqm-ph3'

@description('Deployment region')
param location string = resourceGroup().location

@description('API Management service name')
param apimName string

@description('Storage account name for cdisc and audit exports')
param storageAccountName string

var lawName = '${prefix}-law'
var kvName = toLower(replace('${prefix}-kv-${uniqueString(resourceGroup().id)}', '_', '-'))

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 90
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource lawTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: '${law.name}/ClinicalRbqmAudit_CL'
  properties: {
    retentionInDays: 90
    totalRetentionInDays: 365
    schema: {
      name: 'ClinicalRbqmAudit_CL'
      columns: [
        { name: 'TimeGenerated', type: 'datetime' }
        { name: 'TrialId_s', type: 'string' }
        { name: 'SiteId_s', type: 'string' }
        { name: 'QtlScore_d', type: 'real' }
        { name: 'Decision_s', type: 'string' }
      ]
    }
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' existing = {
  name: apimName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output apimResourceId string = apim.id
output keyVaultUri string = keyVault.properties.vaultUri
output storageResourceId string = storage.id
```

## 11) Audit join query (KQL)

```kql
let rbqmSignals =
    ClinicalRbqmSignals_CL
    | where TimeGenerated > ago(14d)
    | project signal_trial_id = tostring(TrialId_s), signal_site_id = tostring(SiteId_s), qtl_score = todouble(QtlScore_d), kri_score = todouble(KriScore_d), signal_time = TimeGenerated;
let workflowAudit =
    ClinicalRbqmWorkflow_CL
    | where TimeGenerated > ago(14d)
    | project audit_trial_id = tostring(TrialId_s), audit_site_id = tostring(SiteId_s), decision = tostring(Decision_s), role_scope = tostring(RoleScope_s), audit_time = TimeGenerated;
rbqmSignals
| join kind=fullouter workflowAudit on $left.signal_trial_id == $right.audit_trial_id and $left.signal_site_id == $right.audit_site_id
| extend merged_trial_id = coalesce(signal_trial_id, audit_trial_id)
| extend merged_site_id = coalesce(signal_site_id, audit_site_id)
| extend merged_qtl_score = coalesce(qtl_score, 0.0)
| extend merged_kri_score = coalesce(kri_score, 0.0)
| extend merged_decision = coalesce(decision, 'UNREVIEWED')
| extend merged_role_scope = coalesce(role_scope, 'UNKNOWN')
| project-away audit_trial_id, audit_site_id
| summarize
    latest_signal_time = max(signal_time),
    latest_audit_time = max(audit_time),
    max_qtl_score = max(merged_qtl_score),
    avg_kri_score = avg(merged_kri_score),
    reviewed_sites = dcountif(merged_site_id, merged_decision != 'UNREVIEWED'),
    potential_unblinding_events = countif(merged_role_scope == 'BLINDED' and merged_decision == 'UNBLINDED_DATA_ACCESS')
  by merged_trial_id, merged_site_id
| order by max_qtl_score desc, avg_kri_score desc
```

## 12) Mermaid: control and data flow

```mermaid
flowchart TB
    A[Site EDC and ePRO ingest via APIM MCP gateway] --> B[Deterministic RBQM engine in Durable Functions]
    B --> C[QTL and KRI breach classification]
    C --> D[Blinding firewall and role scope partition]
    D --> E[Lead CRA and Medical Monitor dual signoff]
    E --> F[EDC query closure and audit write to Confidential Ledger]
```

## 13) Mermaid: escalation sequence

```mermaid
sequenceDiagram
    participant Site as Investigator Site
    participant APIM as APIM MCP Gateway
    participant Engine as Durable RBQM Engine
    participant CRA as Lead CRA
    participant MM as Medical Monitor
    participant Ledger as Confidential Ledger
    Site->>APIM: Submit SDV variance and protocol event bundle
    APIM->>Engine: Forward normalized CDISC payload with role scope
    Engine->>Engine: Evaluate Mahalanobis and Poisson-Gamma risk
    Engine-->>CRA: Request blinded review package and severity rationale
    CRA-->>MM: Escalate QTL breach with deterministic evidence
    MM-->>Engine: Approve or reject closure decision
    Engine->>Ledger: Persist signed decision and immutable audit trail
```

## 14) Mermaid: lifecycle state machine

```mermaid
stateDiagram-v2
    [*] --> Ingesting
    Ingesting --> RiskScoring
    RiskScoring --> BlindingFirewall
    BlindingFirewall --> AwaitingDualSignoff
    AwaitingDualSignoff --> QueryClosureApproved
    AwaitingDualSignoff --> QueryClosureRejected
    QueryClosureApproved --> AuditFinalized
    QueryClosureRejected --> CorrectiveActionOpen
    AuditFinalized --> [*]
    CorrectiveActionOpen --> RiskScoring
```

## 15) Decision tree (Good fit versus Not for)

Case archetype 1 (`780` oncology sites with RECIST and SAE coupling) and Case archetype 2 (`670` decentralized rare-disease and immunology sites) both show that regulated portfolios must prioritize blinding integrity and evidence replay over ungated automation speed.
- Good fit: sponsor or CRO programs requiring `ICH E6(R3)` and `21 CFR Part 11` defensibility with deterministic closure controls and domain-level lineage replay.
- Good fit: organizations shifting from blanket on-site SDV to risk-tiered targeted SDV while preserving explainable escalation and accountable signoff under audit pressure.
- Good fit: portfolios integrating `Medidata Rave`, `Veeva Vault`, central monitoring analytics, and immutable decision evidence in one governed control plane.
- Not for: teams optimizing only for shortest initial launch time without investing in policy governance, replay engineering, and inspection rehearsal discipline.
- Not for: environments that tolerate blinding boundary crossover, opaque scoring with weak evidence export, or closure actions without dual-signoff accountability.
- Not for: operating models that place unvalidated LLM auto-closure directly in high-impact regulated pathways.

## 16) Three-year TCO and ROI ledger

### 16.1 Six-column three-year cost ledger (USD Million)

| Route | Compute and Runtime | Platform and Ops | Manual and Compliance Ops | Incident and Regulatory Rework Loss | Three-Year Total |
|---|---:|---:|---:|---:|---:|
| Route A (Foundry + Durable + deterministic RBQM) | `$3.240M` | `$3.120M` | `$2.880M` | `$3.120M` | **`$12.360M (1.00x)`** |
| Route B (IQVIA / Clario vertical suites) | `$10.080M` | `$2.760M` | `$2.880M` | `$3.720M` | **`$19.440M (1.57x)`** |
| Route C (traditional on-site CRA model) | `$2.160M` | `$3.360M` | `$12.000M` | `$7.440M` | **`$24.960M (2.02x)`** |
| Route D (unvalidated frontier LLM auto-closure) | `$1.920M` | `$2.640M` | `$6.000M` | `$30.720M` | **`$41.280M (3.34x)`** |

### 16.2 ROI interpretation and sensitivity

From sealed ledger values, Route A saves `$12.600M` versus Route C, equivalent to `50.5%`, and saves `$28.920M` versus Route D, equivalent to `70.1%`, while also reducing exposure to catastrophic compliance rework.
Sensitivity analysis shows that rising QTL breach rates, signoff latency drift, and site-volume growth disproportionately penalize Route C and Route D because rework and lock-slip losses scale nonlinearly.
Therefore ROI governance should evaluate platform spend together with travel reduction, closure-quality uplift, inspection-preparation compression, and lock-delay risk containment rather than treating infrastructure cost in isolation.

## 17) Implementation roadmap and operating model

1. Phase 1: Day 0–30, finalize `RWS/Clinical Views` incremental extraction contracts, `Veeva Vault` event bindings, and `CDISC` lineage schemas; Exit Gate: deterministic replay for sampled site-level ingestion chains.
2. Phase 2: Day 31–60, implement `D_M^2` outlier logic, `Poisson-Gamma` shrinkage, ICF temporal hard gate, and QTL escalation state machine; Exit Gate: high-severity events enter governed escalation within the `72h` objective.
3. Phase 3: Day 61–90, activate dual-signoff closure workflow, blinding-domain policy firewall, and immutable audit writeback; Exit Gate: sampled high-risk closures return complete approver and evidence packages.
4. Phase 4: Day 91–135, harden multi-region resilience drills, observability dashboards, and monthly cost attribution loops; Exit Gate: replay continuity remains intact during failover and stress scenarios.
5. Phase 5: Day 136–180, execute mock inspections, freeze regression baselines for rule changes, and institutionalize governance runbooks; Exit Gate: any closure can be reconstructed in minutes with policy and evidence provenance.

## 18) Delivery checklist and sources

Day-0 / Day-2 Go-Live Verification Checklist (go-live and steady-state verification):

- [ ] Day-0: verify blinding penetration controls and confirm that DMC unblinded enclaves cannot be queried from blinded reviewer scopes.
- [ ] Day-0: verify `21 CFR Part 11` signature binding by sampling identity, timestamp, rationale, and immutable writeback integrity for closure records.
- [ ] Day-0: verify `CDISC SDTM IG v3.4` lineage replay hashes for `DM`, `AE`, `EX`, `DS`, `LB`, and `QS` transformation pathways.
- [ ] Day-0: freeze QTL threshold versions and confirm change-control policy blocks unapproved production overrides.
- [ ] Day-0: verify deterministic enforcement of `ICF signature timestamp <= first study procedure timestamp` on seeded exception cases.
- [ ] Day-2: validate `Mahalanobis D_M^2` outlier precision against adjudicated digit-preference and rounding-fabrication scenarios.
- [ ] Day-2: validate `Poisson-Gamma` shrinkage stability for low-enrollment sites (`<8` subjects/site) and ensure escalation noise remains bounded.
- [ ] Day-2: validate dual-signoff closure gating and confirm unsigned records cannot bypass state transitions.
- [ ] Day-2: validate cost and capacity dashboards and confirm `$12.360M/$19.440M/$24.960M/$41.280M` parity across guide, workbench, and benchmark cards.

Source labels (English):
- official_docs: Azure AI Foundry, Durable Functions, API Management, Confidential Ledger, Medidata Rave, and Veeva Vault published capability documentation.
- anonymized_reported: ICH E6(R3), ICH E9, 21 CFR Part 11, EU Annex 11, and CDISC SDTM IG v3.4 regulatory and standards references.
- measured: local rehearsal evidence for state-transition latency, signoff integrity, and replay success outcomes.
- synthetic: controlled scenario projections for scale sensitivity, breach-rate variation, and lock-delay cost amplification.
