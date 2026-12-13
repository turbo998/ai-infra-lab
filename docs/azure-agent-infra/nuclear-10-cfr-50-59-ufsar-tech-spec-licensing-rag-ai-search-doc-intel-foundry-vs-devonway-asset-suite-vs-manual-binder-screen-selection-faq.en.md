# Nuclear 10 CFR 50.59 / UFSAR / Tech Spec licensing selection FAQ (#612)

## 1. Problem framing and decision boundaries
This guide addresses production licensing workflows for commercial nuclear generation, where automation must improve throughput without weakening regulatory safety boundaries. A typical two-unit PWR station maintains a living `UFSAR` corpus, `LCO` action hierarchies, historical `NRC` `SER` records, and a large annual queue of `ECP` engineering changes. In this environment, architectural failure is rarely a model hallucination in isolation; it is usually a governance failure where effective and superseded revisions are mixed in downstream reasoning.

The decision boundary is governed by four hard constraints. First, every recommendation must be citation-grounded to clause-level evidence. Second, retrieval must be filtered by unit and effective revision status before ranking, not corrected after generation. Third, autonomous screening can propose outcomes, but final approval must enforce dual human sign-off by a qualified licensing engineer and an SRO. Fourth, evidence packages must be immutable and replayable under `10 CFR 50.71(e)` and `ASME NQA-1` quality record expectations.

## 2. Enterprise scenario and route comparison
The target fleet is a two-unit PWR station with more than `32,000` pages of active `UFSAR` material, handling around `1,800` annual `ECP` screenings and two `28-day` refueling outages. Every package must evaluate `10 CFR 50.59(c)(2)` criteria `(i)` through `(viii)` and determine whether escalation to `10 CFR 50.90` `LAR` is required. Throughput pressure peaks during outage windows, regulator response windows, and high-impact retrofit periods.

Route A (recommended) combines `Document Intelligence`, `AI Search`, `Microsoft Foundry`, immutable dossier archiving, and mandatory dual sign-off controls. Route B relies on `DevonWay` or `Asset Suite` native workflow search. Route C remains manual with senior licensing engineers reviewing controlled binders and PDFs. Route D uses revision-blind fixed-token vector chunking and is explicitly disallowed because it can merge superseded design-basis limits with effective limits.

## 3. Layered reference architecture
### 3.1 Structured ingestion and clause fidelity
The ingestion plane uses `Document Intelligence` `prebuilt-layout` to extract `UFSAR` section hierarchy, revision bars, table integrity, and clause context while preserving immutable metadata fields: `amendment_rev`, `revision_status`, `effective_status`, and `unit_id`. For thermal-hydraulic limits, DNBR values, and peak-cladding-temperature tables, extraction must preserve row-level structure. The output is not plain text chunks; it is licensing-aware evidence units.

### 3.2 Retrieval gate and query-time policy
The retrieval plane uses `AI Search` hybrid BM25 + vector + semantic ranking, but every request is pre-filtered with OData scope: `unit_id eq '...' and revision_status eq 'EFFECTIVE'`. This filter is mandatory and non-bypassable. Ranking prioritizes active clauses and current `LCO` linkage. If retrieved evidence contains status conflict or missing revision tags, the system rejects autonomous disposition and routes to human review.

### 3.3 50.59 decision engine and dual sign-off
The reasoning plane runs a `Foundry` `10 CFR 50.59(c)(2)` screening agent aligned with `NEI 96-07` Rev. 1 interpretation. The agent must emit criterion-by-criterion evidence and counter-evidence, not a single summary verdict. Any trigger in criteria `(i)` to `(viii)` is routed to screened-in review and potential `LAR` preparation. Final disposition requires dual sign-off before the package can proceed in `ECP` workflow.

### 3.4 End-to-end licensing topology
```mermaid
flowchart LR
    IngestDoc[Intake Dossier] --> DocIntelParse[DocumentIntelligenceParse]
    DocIntelParse --> RevisionGate[EffectiveRevisionGate]
    RevisionGate --> AISearch[AISearchHybridRetrieval]
    AISearch --> FoundryScreening[Foundry5059ScreeningAgent]
    FoundryScreening --> DualSignoff[LicensingEngineerAndSROSignoff]
    DualSignoff --> WormLedger[ImmutableWormDossierLedger]
    FoundryScreening --> HumanReview[HumanReviewQueue]
    HumanReview --> FoundryScreening
```

## 4. Route positioning and recommendation
Route A is recommended because it unifies document structure fidelity, retrieval gate discipline, criterion-level reasoning, and immutable evidence governance in one coherent control plane. The objective is not maximum model novelty; the objective is deterministic regulatory defensibility under operating pressure.

Route B is strong for integrated workflow adoption, yet can be constrained by proprietary document segmentation and module licensing dynamics for deep clause-level review. Route C preserves conservative human control but scales poorly during outage-driven load spikes. Route D is unacceptable because revision-blind chunking can produce technically plausible but legally invalid recommendations when superseded limits are merged with effective limits.

## 5. Twelve-dimension route matrix
| Evaluation dimension | Route A (Document Intelligence + AI Search + Foundry) | Route B (DevonWay / Asset Suite) | Route C (manual controlled-binder and PDF review) | Route D (revision-blind fixed chunk RAG) |
|---|---|---|---|---|
| 1 Clause traceability | Clause, revision, and evidence are replayable end-to-end | Workflow trace exists but clause granularity can be coarse | Traceable but highly dependent on manual log discipline | Trace chain is fragmented with revision collisions |
| 2 Revision-state consistency | Query-time effective-state gate is deterministic | State handling depends on vendor configuration depth | Manual filtering is error-prone during surge periods | Effective and superseded limits are blended |
| 3 Table semantics fidelity | Complex limits tables remain structurally intact | Attachment parsing depth depends on module capability | Manual extraction introduces transcription drift | Fixed chunks fracture table semantics |
| 4 50.59 criterion coverage | Criteria i-viii are explicitly evaluated with evidence | Process stages exist but criterion mapping may need customization | Coverage possible but cycle time is high | Criterion omission risk is structurally elevated |
| 5 Human-machine control boundary | Agent suggestion plus dual sign-off boundary is explicit | Collaboration configurable but approval flexibility varies | Full human control with low throughput | Autonomous overreach risk is high |
| 6 Audit response efficiency | Dossiers are rapidly retrievable and replayable | Audit packets available with limited field depth | Packet assembly is manual and slower | Evidence sets are often incomplete |
| 7 Outage-window throughput | Parallel screening scales with bounded governance | Moderate throughput tied to licensed modules | Queue congestion dominates at peak load | Throughput degrades with unstable quality |
| 8 Knowledge retention | Rules and cases become reusable policy assets | Platform retention is moderate | Strongly person-dependent continuity | Durable knowledge retention is weak |
| 9 Integration complexity | API and event contracts are governable and standard | Fast integration with limited deep extensibility | Minimal integration with limited automation | Fast start with high downstream debt |
| 10 Long-term resilience | Version and evidence governance are both mature | Roadmap dependency affects pacing | Staffing variance heavily impacts quality | Risk grows nonlinearly with scale |
| 11 Security and least privilege | Role boundaries and approvals are enforceable | Permission model exists with added tuning effort | Boundaries rely on procedural discipline | Privilege sprawl risk is high |
| 12 Three-year TCO profile | $18.000M balanced governance-centered investment | $32.400M module and seat economics are heavier | $45.000M labor and outage-delay costs dominate | $81.000M rework and regulatory exposure escalate |

## 6. Route A deep design
Route A separates five responsibilities and links them with deterministic contracts: document parsing, retrieval gate, criterion reasoning, dual approval, and immutable dossier archive. This decomposition enables safe local evolution; one layer can be tuned without silently weakening another layer's compliance guarantees.

Performance architecture should classify requests by criticality class: baseline screening, outage-critical packages, and regulator-response packages. Outage-critical queues prioritize bounded latency and deterministic retries, while regulator-response queues prioritize citation completeness and replay integrity. This avoids single-metric optimization that can harm safety assurance.

## 7. Route B/C/D failure modes
Route B often fails when workflow completeness masks evidence precision gaps. In high-scrutiny reviews, clause-level context is the deciding factor, and coarse attachment retrieval can increase manual backtracking.

Route C fails through human throughput saturation. Under sustained multi-package reviews, reviewer fatigue increases omission probability and extends cycle time, especially when cross-chapter references must be reconciled repeatedly.

Route D fails at first principles. If revision integrity is probabilistic instead of deterministic, recommendation correctness becomes non-auditable even when language quality appears strong. In nuclear licensing, that is an unacceptable control posture.

## 8. Quantified FAQ (Q1-A1 through Q6-A6)
**Q1: Why is pre-query OData filtering mandatory for unit and revision status?**  
**A1:** If each unit has `16,000+` pages and average historical depth is `5` revisions, an unfiltered retrieval pool can be roughly `5x` larger than effective-state scope. That directly increases superseded-hit probability. Enforcing `unit_id + EFFECTIVE` pre-filtering removes invalid evidence before ranking and preserves deterministic screening boundaries.  

**Q2: How are `10 CFR 50.59(c)(2)` criteria encoded as deterministic controls?**  
**A2:** Criteria `(i)` to `(viii)` are modeled as eight explicit boolean triggers. The agent must emit supporting and opposing evidence per trigger. Any true trigger sets `SCREEN_IN_REVIEW_REQUIRED`, preventing automatic screen-out. This preserves criterion completeness and makes decision paths auditable.  

**Q3: How should `LCO` margin movement be guarded?**  
**A3:** A deterministic floor such as `lco_margin_delta_pct >= -0.5` can block optimistic auto-disposition in boundary conditions. Exceeding that threshold routes to human review even when other signals appear nominal. The guard does not replace engineering judgment; it prevents automation drift under uncertainty.  

**Q4: How can outage-window savings be estimated?**  
**A4:** If manual review averages `30` hours per package and governed automation reduces it to `9` hours, `1,800` packages imply about `37,800` engineering hours saved annually. If critical-path delay exposure is `$4,200` per hour, reducing just `120` outage-delay hours recovers roughly `$0.504M` direct impact.  

**Q5: When must `10 CFR 50.90` `LAR` candidacy be raised?**  
**A5:** Raise candidacy whenever any of the eight criteria is triggered, or when evidence conflict, missing mandatory citation, or absent dual sign-off is detected. The system should fail safe: uncertain states route to review, not automatic screen-out.  

**Q6: What is the three-year ROI crossover?**  
**A6:** At annual throughput above `1,200` packages with average citation depth above `25` clauses per package, deterministic revision governance generates compounding returns. Relative to Route C, Route A saves `$27.000M`; relative to Route D, Route A reduces exposure by `$63.000M` over three years. Scale amplifies the value of governed evidence flow.

## 9. Python 50.59 gate self-test
```python
from dataclasses import dataclass
from typing import Dict, List


CRITERIA_ORDER = [
    "c2_i_frequency_increase",
    "c2_ii_malfunction_likelihood_increase",
    "c2_iii_ssc_function_reduction",
    "c2_iv_design_basis_limit_exceeded",
    "c2_v_fsar_method_invalidated",
    "c2_vi_accident_type_new",
    "c2_vii_malfunction_type_new",
    "c2_viii_margin_of_safety_reduction",
]


@dataclass(frozen=True)
class ScreeningPayload:
    unit_id: str
    revision_status: str
    amendment_rev: int
    effective_rev: int
    lco_margin_delta_pct: float
    dual_signoff_complete: bool
    criterion_flags: Dict[str, bool]


def _validate_payload(payload: ScreeningPayload) -> None:
    if payload.revision_status != "EFFECTIVE":
        raise ValueError("revision_status must be EFFECTIVE")
    if payload.amendment_rev != payload.effective_rev:
        raise ValueError("amendment_rev must equal effective_rev")
    if payload.lco_margin_delta_pct < -0.5:
        raise ValueError("lco_margin_delta_pct violates deterministic floor")
    if not payload.dual_signoff_complete:
        raise ValueError("dual sign-off is mandatory")
    missing = [k for k in CRITERIA_ORDER if k not in payload.criterion_flags]
    if missing:
        raise ValueError(f"missing criteria flags: {missing}")


def _criterion_bitmask(payload: ScreeningPayload) -> int:
    bitmask = 0
    for idx, key in enumerate(CRITERIA_ORDER):
        if payload.criterion_flags.get(key, False):
            bitmask |= 1 << idx
    return bitmask


def evaluate_5059(payload: ScreeningPayload) -> Dict[str, object]:
    _validate_payload(payload)
    bitmask = _criterion_bitmask(payload)
    triggered: List[str] = [
        key for idx, key in enumerate(CRITERIA_ORDER) if bitmask & (1 << idx)
    ]
    requires_lar = bitmask != 0
    return {
        "unit_id": payload.unit_id,
        "triggered_count": len(triggered),
        "triggered_criteria": triggered,
        "requires_lar": requires_lar,
        "disposition": "SCREEN_IN_REVIEW_REQUIRED" if requires_lar else "SCREEN_OUT_WITH_RECORD",
    }


def _self_test() -> None:
    baseline = ScreeningPayload(
        unit_id="UNIT1",
        revision_status="EFFECTIVE",
        amendment_rev=33,
        effective_rev=33,
        lco_margin_delta_pct=0.2,
        dual_signoff_complete=True,
        criterion_flags={k: False for k in CRITERIA_ORDER},
    )
    ok = evaluate_5059(baseline)
    assert ok["requires_lar"] is False
    assert ok["triggered_count"] == 0

    lar_flags = {k: False for k in CRITERIA_ORDER}
    lar_flags["c2_iv_design_basis_limit_exceeded"] = True
    lar_case = ScreeningPayload(
        unit_id="UNIT2",
        revision_status="EFFECTIVE",
        amendment_rev=34,
        effective_rev=34,
        lco_margin_delta_pct=0.0,
        dual_signoff_complete=True,
        criterion_flags=lar_flags,
    )
    lar = evaluate_5059(lar_case)
    assert lar["requires_lar"] is True
    assert lar["triggered_count"] == 1

    try:
        bad = ScreeningPayload(
            unit_id="UNIT2",
            revision_status="SUPERSEDED",
            amendment_rev=34,
            effective_rev=34,
            lco_margin_delta_pct=0.0,
            dual_signoff_complete=True,
            criterion_flags={k: False for k in CRITERIA_ORDER},
        )
        evaluate_5059(bad)
        raise AssertionError("expected revision_status validation failure")
    except ValueError as ex:
        assert "EFFECTIVE" in str(ex)


if __name__ == "__main__":
    _self_test()
```

## 10. Secretless Azure Bicep reference
```bicep
targetScope = 'resourceGroup'

@description('Primary deployment region for the 50.59 screening control plane.')
param location string = resourceGroup().location

@description('Prefix used by all resources in this deployment.')
param prefix string = 'nuke59gate'


var suffix = uniqueString(resourceGroup().id, prefix)
var storageName = toLower(take('${prefix}${suffix}st', 24))
var queueName = 'licensing-screening-queue'
var sbNamespaceName = toLower(take('${prefix}${suffix}sb', 50))
var keyVaultName = toLower(take('${prefix}${suffix}kv', 24))
var identityName = '${prefix}-${suffix}-uami'
var lawName = '${prefix}-${suffix}-law'
var appiName = '${prefix}-${suffix}-appi'
var envName = '${prefix}-${suffix}-cae'
var appName = '${prefix}-decision-gate'

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleServiceBusDataSender = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')
var roleServiceBusDataReceiver = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4f6d3b9b-0f47-4f4a-b1c9-64db13f4f958')

resource evidenceStorage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
  properties: {
    isHnsEnabled: true
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    publicNetworkAccess: 'Disabled'
  }
}

resource evidenceBlobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: evidenceStorage
  name: 'default'
}

resource evidenceContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: evidenceBlobService
  name: 'ufsar-effective-dossier'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource screeningBus 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: sbNamespaceName
  location: location
  sku: {
    name: 'Premium'
    tier: 'Premium'
    capacity: 1
  }
  properties: {
    publicNetworkAccess: 'Disabled'
    minimumTlsVersion: '1.2'
    zoneRedundant: true
  }
}

resource screeningQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  parent: screeningBus
  name: queueName
  properties: {
    requiresSession: true
    lockDuration: 'PT5M'
    maxDeliveryCount: 8
    deadLetteringOnMessageExpiration: true
    defaultMessageTimeToLive: 'P7D'
  }
}

resource securityVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    softDeleteRetentionInDays: 90
  }
}

resource workspace 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appiName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: workspace.id
  }
}

resource screeningIdentity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: identityName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {
    appLogsConfiguration: {
      destination: 'azure-monitor'
    }
  }
}

resource decisionApp 'Microsoft.App/containerApps@2024-03-01' = {
  name: appName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${screeningIdentity.id}': {}
    }
  }
  properties: {
    managedEnvironmentId: managedEnv.id
    configuration: {
      ingress: {
        external: false
        targetPort: 8080
        transport: 'http'
      }
    }
    template: {
      containers: [
        {
          name: 'decision-gate'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'SERVICEBUS_NAMESPACE'
              value: screeningBus.name
            }
            {
              name: 'SERVICEBUS_QUEUE'
              value: screeningQueue.name
            }
            {
              name: 'DOSSIER_CONTAINER'
              value: evidenceContainer.name
            }
          ]
          resources: {
            cpu: json('1.0')
            memory: '2Gi'
          }
        }
      ]
      scale: {
        minReplicas: 2
        maxReplicas: 15
      }
    }
  }
}

resource storageRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(evidenceStorage.id, screeningIdentity.id, roleStorageBlobDataContributor)
  scope: evidenceStorage
  properties: {
    roleDefinitionId: roleStorageBlobDataContributor
    principalId: screeningIdentity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource sbSendRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(screeningBus.id, screeningIdentity.id, roleServiceBusDataSender)
  scope: screeningBus
  properties: {
    roleDefinitionId: roleServiceBusDataSender
    principalId: screeningIdentity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource sbReceiveRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(screeningQueue.id, screeningIdentity.id, roleServiceBusDataReceiver)
  scope: screeningBus
  properties: {
    roleDefinitionId: roleServiceBusDataReceiver
    principalId: screeningIdentity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output queueSessionMode string = 'requiresSession=true'
output dossierContainer string = evidenceContainer.name
output appIdentityPrincipalId string = screeningIdentity.properties.principalId
```

## 11. Azure Monitor / ADX KQL audit correlation
```kql
let lookback = 14d;
let Screening = Cfr5059DecisionAudit
| where TimeGenerated >= ago(lookback)
| extend RevisionIsEffective = iff(RevisionStatus =~ 'EFFECTIVE', 1, 0)
| summarize
    TotalPackages = count(),
    TriggeredPackages = countif(TriggeredCriteriaCount > 0),
    EffectiveRevisionRate = 100.0 * avg(todouble(RevisionIsEffective)),
    P50DecisionLatencyMs = percentile(DecisionLatencyMs, 50),
    P95DecisionLatencyMs = percentile(DecisionLatencyMs, 95)
  by bin(TimeGenerated, 1h), UnitId;
let Signoff = Cfr5059SignoffAudit
| where TimeGenerated >= ago(lookback)
| summarize
    DualSignCompleted = countif(SignoffState =~ 'DUAL_COMPLETE'),
    DualSignTimeout = countif(SignoffState =~ 'TIMEOUT')
  by bin(TimeGenerated, 1h), UnitId;
let Dossier = Cfr5059DossierArchiveAudit
| where TimeGenerated >= ago(lookback)
| summarize
    ImmutableWriteSuccess = countif(ArchiveResult =~ 'SUCCESS'),
    ImmutableWriteFailed = countif(ArchiveResult =~ 'FAILED')
  by bin(TimeGenerated, 1h), UnitId;
Screening
| join kind=leftouter Signoff on TimeGenerated, UnitId
| join kind=leftouter Dossier on TimeGenerated, UnitId
| extend DualSignCompleted = coalesce(DualSignCompleted, 0)
| extend DualSignTimeout = coalesce(DualSignTimeout, 0)
| extend ImmutableWriteSuccess = coalesce(ImmutableWriteSuccess, 0)
| extend ImmutableWriteFailed = coalesce(ImmutableWriteFailed, 0)
| extend TriggerRate = iff(TotalPackages == 0, 0.0, 100.0 * todouble(TriggeredPackages) / todouble(TotalPackages))
| project TimeGenerated, UnitId, TotalPackages, TriggeredPackages, TriggerRate, EffectiveRevisionRate, P50DecisionLatencyMs, P95DecisionLatencyMs, DualSignCompleted, DualSignTimeout, ImmutableWriteSuccess, ImmutableWriteFailed
| order by TimeGenerated desc, UnitId asc
```

## 12. Phased rollout blueprint
Phase 1 establishes revision governance integrity: normalize metadata, validate extraction quality, and enforce effective-state indexes. Phase 2 operationalizes criterion screening with conflict-aware rejection and dual sign-off boundaries. Phase 3 scales observability and governance economics so licensing operations remain predictable under outage peaks.

To prevent a common failure mode where teams ship features without governance closure, each phase should have explicit readiness gates. Phase 1 should include statistically meaningful sampling across high-risk chapters (reactor coolant system, emergency core cooling, containment pressure-temperature limits, and design-basis accident analyses) with documented extraction error ledgers. Phase 2 should validate refusal behavior under conflicting evidence, not just happy-path answer quality. Phase 3 should institutionalize replayability KPIs such as audit packet completeness, replay cycle time, and dual-sign timeliness so executive governance can continuously verify control effectiveness.

Station-level variability must also shape rollout sequencing. Two units at the same plant rarely have identical documentation lineage, modification history, or review culture. A practical path is to begin with one high-volume package category on one unit, then expand by discipline and by unit after measured stabilization. Shared policy assets should be branch-versioned with explicit activation windows; they should never be auto-cloned across units merely because naming conventions look similar. This reduces early false-screening risk and keeps training cadence aligned with policy cadence.

From a platform-engineering perspective, delivery should be decomposed into four independently releasable pipelines: ingestion and structure extraction, index and state-gate enforcement, criterion reasoning with evidence citation, and immutable dossier replay controls. Each pipeline needs rollback contracts and test gates. This decomposition is essential for outage periods, because localized rollback can preserve service continuity while isolating a single failing control surface.

```mermaid
flowchart LR
    BacklogIntake[BacklogIntake] --> RevisionModel[RevisionModeling]
    RevisionModel --> CriteriaEngine[CriteriaEngine]
    CriteriaEngine --> DualApproval[DualApproval]
    DualApproval --> DossierArchive[DossierArchive]
    CriteriaEngine --> EscalationQueue[EscalationQueue]
    EscalationQueue --> RevisionModel
```

## 13. Operating model and accountability
A practical model uses three accountable domains: licensing engineering, operations control, and platform engineering. Licensing owns interpretation quality and criterion mapping. Operations owns queue discipline and response commitments. Platform owns retrieval, reasoning, and archive controls. Changes are accepted only with rationale, impact scope, rollback criteria, and measurable acceptance checks.

In day-to-day execution, this model should be hardened with explicit RACI mapping. Licensing leads are Responsible for criterion interpretation, outage operations managers are Responsible for cycle-time SLA, nuclear governance board members are Accountable for high-risk policy acceptance, platform architects are Consulted on implementation impact, and internal audit plus regulatory liaison teams are Informed on every control-change release. When high-risk criteria trigger, the workflow should auto-escalate to cross-role co-sign, preventing irreversible single-role decisions under schedule pressure.

Cadence discipline matters as much as technical correctness. A weekly rule-review forum should address drift and newly observed edge cases; a monthly performance and quality review should examine throughput, rework, and mis-screen patterns; a quarterly compliance rehearsal should validate inspection readiness and cross-unit consistency. Each forum should produce explicit action items, owners, due dates, and measurable closure evidence in a searchable governance repository.

## 14. Risk and resilience loop
Risk should be tracked across revision integrity, evidence completeness, process congestion, and access control. Each risk class needs deterministic indicators and bounded response windows so escalation is policy-driven rather than ad hoc.

```mermaid
flowchart LR
    DetectAnomaly[DetectAnomaly] --> ClassifyRisk[ClassifyRisk]
    ClassifyRisk --> ContainImpact[ContainImpact]
    ContainImpact --> RecoverFlow[RecoverFlow]
    RecoverFlow --> ReplayEvidence[ReplayEvidence]
    ReplayEvidence --> TunePolicy[TunePolicy]
    TunePolicy --> DetectAnomaly
```

## 15. Governance cadence
Weekly governance should resolve drift signals and disputed samples. Monthly governance should reconcile throughput, cost, and quality movement. Quarterly governance should reassess rule fitness, staffing readiness, and audit evidence quality. Any unresolved ambiguity on revision correctness, dual sign-off integrity, or replayability is treated as a governance defect.

A durable governance scorecard should track a compact but complete metric set: screening cycle-time `P50/P95`, conflict-refusal ratio, human-review precision, `LAR` candidate recall, first-pass dossier acceptance, audit replay time, dual-sign timeout rate, outage-peak queue depth, policy rollback count, and rollback success rate. These metrics collectively cover timeliness, quality, compliance, resilience, and cost. Thresholds should be tied directly to response runbooks so operational reaction is policy-driven instead of personality-driven.

Governance cadence should also be synchronized with training cadence. Every policy revision should ship with change notes, worked examples, anti-pattern examples, and short verification drills. New team members should follow a staged capability path: first the `10 CFR 50.59` criterion model, then `UFSAR` and `LCO` evidence mapping, and only then operational tool execution and exception handling. This lowers dependency on individual experts and improves continuity under staffing changes.

## 16. Three-year TCO and scale crossover
### 16.1 Three-year six-column USD TCO table
| Route | Core platform and retrieval foundation | Clause structuring and gate engineering | 24x7 licensing operations | Residual rework and regulatory exposure | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $7.200M | $4.100M | $3.900M | $2.800M | **$18.000M (1.00x)** |
| Route B | $15.300M | $4.600M | $5.200M | $7.300M | **$32.400M (1.80x)** |
| Route C | $6.000M | $3.500M | $18.900M | $16.600M | **$45.000M (2.50x)** |
| Route D | $4.200M | $1.900M | $14.700M | $60.200M | **$81.000M (4.50x)** |

### 16.2 Savings and UFSAR scale breakpoint
Route A saves **$14.400M / 44.4%** versus Route B, **$27.000M / 60.0%** versus Route C, and **$63.000M / 77.8%** versus Route D. When active `UFSAR` page count exceeds `25,000` with annual package volume above `1,200`, deterministic revision gating and immutable dossier governance become the dominant value drivers.

## 17. Good fit vs Not for
✅ Good fit: nuclear operators with formal licensing governance, strict audit obligations, and outage-window throughput pressure.  
⛔ Not for: teams without dual-sign approval boundaries, without sustained evidence-governance ownership, or without willingness to enforce deterministic revision controls.

In this domain, architecture quality is measured by replayable correctness under scrutiny, not by free-form response fluency.

## 18. Day-0 / Day-2 execution checklist
- Day-0: normalize `UFSAR` metadata and mark effective revision boundaries.
- Day-0: validate `Document Intelligence` extraction against representative limit tables.
- Day-0: enforce query-time `unit_id + EFFECTIVE` filters in `AI Search`.
- Day-0: deploy criterion templates for `10 CFR 50.59(c)(2)` `(i)` through `(viii)`.
- Day-0: activate dual sign-off gate for licensing engineer and SRO approval.
- Day-2: stress-test outage-window queues and deterministic retry controls.
- Day-2: rehearse regulator-response packet generation and replay evidence flow.
- Day-2: verify rollback path when revision conflicts are detected.
- Day-2: review reject taxonomy, latency distribution, and workload economics.
- Day-2: publish governance retrospective and update next-cycle rule baseline.

At the end of Day-2, add a formal governance-readiness sign-off step: licensing lead, platform lead, and audit representative jointly confirm that this cycle is production-ready. The sign-off package should include policy revision IDs, dossier template version, exception-handling runbook version, rollback rehearsal records, and current KPI snapshots. This separates technical completion from governance completion and prevents premature scaling without institutional controls.

For expansion, apply a three-step sequence: deepen one-unit coverage, broaden to dual-unit coverage, then replicate to additional stations. Each step should require stress rehearsal and audit rehearsal before progression. Over time, this sequence minimizes rework and lowers outage-window execution risk while preserving regulatory confidence as scale increases.
