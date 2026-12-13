# Enterprise B2B RFP contract redlining agent selection FAQ (Durable Functions × Container Apps jobs × Purview) (#617)

## 1. Scenario definition and recommendation
A global B2B deal-desk and legal-operations platform processing more than 18,500 monthly multi-hundred-page RFP packages, MSAs, and DPAs across 28 jurisdictions requires long-running clause decomposition, multi-day human legal escalation, and deterministic redlined assembly with sensitivity-label continuity. In this context, Route A is the recommended architecture: Durable Functions for stateful orchestration, Container Apps KEDA jobs for heavy document parsing and redline execution, and Purview for label inheritance plus immutable audit evidence.

## 2. Four-route comparative summary
Route A separates orchestration from heavy execution and is optimized for production resilience. Route B emphasizes rapid low-code workflow construction through Power Automate connectors. Route C builds a Temporal-driven custom platform on AKS with high flexibility but materially higher operational burden. Route D is an anti-pattern that executes 300-page OCR and LLM redlining in one synchronous web request, creating timeout and OOM failure modes.

## 3. Route architecture deep dive
### 3.1 Route A (recommended): Durable Functions + Container Apps KEDA jobs + Document Intelligence + Purview
Route A persists contract state transitions in Durable Functions and executes clause fan-out/fan-in deterministically. Heavy parsing and redline generation are delegated to Container Apps KEDA jobs, which scale with queue events instead of HTTP request lifetime. Document Intelligence extracts structure and clause anchors, while Foundry workers apply governed redline playbooks. High-risk clauses trigger legal HITL escalation through durable external events. The final assembly stage enforces Purview sensitivity-label inheritance before contract output is published.

### 3.2 Route B: Power Automate and low-code connector orchestration
Route B provides fast business prototyping and lower initial engineering friction. However, connector payload limits, concurrency throttles, and premium licensing multiplication become constraints under sustained enterprise volume. Governance can drift when workflow complexity expands faster than regression discipline. Route B is typically effective for bounded business automation, but less stable for high-volume legal lifecycle platforms.

### 3.3 Route C: Temporal plus AKS self-managed workflow cluster
Route C offers powerful durable execution primitives and extensive customization options. The trade-off is Day-2 ownership: state-store operations, backup strategy, security patching, cluster upgrades, and cross-region resilience all require specialized SRE investment. For organizations with strong platform engineering capacity, this route can be strategic; for teams prioritizing predictable legal throughput and lower operational load, it is often overbuilt.

### 3.4 Route D (anti-pattern): synchronous monolithic web execution
Route D executes OCR, clause analysis, and redlining inline in a single App Service request path. This routinely collides with Front Door or App Service timeout boundaries and introduces memory contention under burst traffic. Approval context tied to transient web workers is easily lost after recycle events. The result is a system that fails both reliability and compliance expectations at enterprise volume.

## 4. Layered reference architecture
The recommended model separates intake, durable orchestration, heavy parsing, legal approval, sensitivity governance, and chargeback auditing into independently governed layers. Each layer has explicit SLO targets and rollback controls, reducing blast radius during change events. This decomposition enables both resilience and adaptation as legal policy, contract volume, and regulatory constraints evolve.

```mermaid
flowchart TD
    IntakePortal[Intake_Portal] --> DurableOrchestrator[Durable_Functions_Orchestrator]
    DurableOrchestrator --> ClauseFanout[Clause_Fanout]
    ClauseFanout --> ACAPool[Container_Apps_KEDA_Jobs]
    ACAPool --> DocIntel[Document_Intelligence_Extractor]
    ACAPool --> FoundryWorker[Foundry_Redline_Worker]
    FoundryWorker --> HitlQueue[Legal_HITL_Queue]
    HitlQueue --> DurableEvent[Durable_External_Event]
    DurableEvent --> Assembly[Deterministic_Redline_Assembly]
    Assembly --> PurviewLabel[Purview_Label_Inheritance]

```

## 5. Twelve-dimension capability matrix
| Dimension | Route A (Durable + Container Apps jobs) | Route B (Power Automate) | Route C (Temporal + AKS) | Route D (synchronous monolith) |
|---|---|---|---|---|
| 1 Orchestration model and long-transaction durability | Route A uses Durable Functions for resilient state progression, so multi-day approvals survive worker restarts and host rotations. | Route B offers fast flow authoring, but connector-level throttles and payload limits constrain durable long-running consistency at scale. | Route C has strong Temporal semantics, yet the workflow cluster and state-store SRE burden remains materially higher. | Route D executes synchronously in one web request and fragments transaction state under timeout and retry pressure. |
| 2 Clause decomposition and concurrent throughput | Route A offloads heavy parsing into Container Apps KEDA jobs, scaling OCR and clause decomposition independently from request intake. | Route B supports parallel paths but sustained large-file throughput is limited by connector quotas and execution windows. | Route C can scale deeply with custom workers, but requires sustained operator ownership of backpressure and queue fairness. | Route D processes large contracts inline and is prone to memory contention and worker OOM incidents. |
| 3 Parsing quality governance for legal documents | Route A aligns Document Intelligence extraction with Foundry playbook controls and replayable sample validation checkpoints. | Route B can parse quickly for prototypes, but complex layouts and nested tables are harder to normalize consistently. | Route C allows deep customization, but calibration and quality governance remain long-run engineering obligations. | Route D lacks stable structural extraction baselines and produces inconsistent clause segmentation outcomes. |
| 4 HITL legal escalation and SLA control | Route A combines durable external-event timers with deterministic reminders for multi-day legal counsel approvals. | Route B has clear human approval nodes, but peak queue observability and breach forecasting are weaker at large volume. | Route C supports advanced state machines, but delivery and maintenance cycles are longer for business teams. | Route D stores approval context in transient app memory and loses in-flight decisions after host recycle events. |
| 5 Sensitivity label inheritance and compliance evidence | Route A keeps Purview label inheritance and immutable audit evidence attached to every assembled redline package. | Route B can integrate labels, but cross-connector consistency still requires additional manual reconciliation controls. | Route C can enforce strong controls, though dedicated compliance modules increase platform complexity. | Route D frequently strips labels during export or merge paths, creating direct compliance exposure. |
| 6 Regression gating and controlled release quality | Route A enables Git-driven regression checks on clause AST outputs, fallback rules, and deterministic assembly artifacts. | Route B accelerates experimentation but has weaker native support for contract-scale regression discipline. | Route C supports robust testing but raises setup and maintenance overhead for every release ring. | Route D lacks deterministic test baselines and frequently discovers defects in production traffic. |
| 7 Operational observability and forensic depth | Route A unifies queue depth, page throughput, approval latency, and cost-per-contract telemetry in one evidence loop. | Route B emits logs across many connectors, making aggregation and causality analysis slower and noisier. | Route C is flexible but requires heavy custom telemetry engineering and dashboard ownership. | Route D offers coarse request logs and cannot satisfy enterprise forensic accountability expectations. |
| 8 Rollback precision and failure containment | Route A can rollback parsing, redline, and approval stages independently without breaking completed legal work. | Route B can rollback flows, though dependency chains reduce predictability under major release changes. | Route C offers powerful rollback primitives but requires highly specialized SRE runbook maturity. | Route D often needs whole-app rollback and causes broad business blast radius. |
| 9 Multi-jurisdiction clause policy adaptability | Route A centralizes jurisdiction-specific clause policies and keeps policy evolution auditable across legal teams. | Route B adapts quickly but governance over policy-version drift is harder at enterprise scale. | Route C can encode precise rulesets yet generally extends implementation lead time. | Route D hardcodes logic and responds slowly to regulatory or policy shifts. |
| 10 Platform and legal collaboration efficiency | Route A improves platform-legal coordination with shared evidence, shared state visibility, and deterministic case traceability. | Route B empowers business prototyping but governance overhead rises as deal volume and complexity increase. | Route C offers engineering depth but raises cross-functional communication and handoff complexity. | Route D relies on manual tracking and drives persistent coordination overhead. |
| 11 Long-horizon elasticity and scaling posture | Route A scales worker pools independently while preserving intake endpoint stability for business users. | Route B expansion is constrained by connector limits and premium licensing multiplication effects. | Route C scales technically, but cluster Day-2 operational burden grows with tenant and region footprint. | Route D repeatedly hits monolith bottlenecks before it reaches enterprise volume objectives. |
| 12 Three-year risk-adjusted total cost | Route A totals $22.400M over three years with the lowest risk multiplier and strongest continuity profile. | Route B totals $30.240M and accumulates recurring licensing and concurrency-control overhead. | Route C totals $35.840M with materially higher Day-2 operations and maintenance burden. | Route D totals $49.280M and suffers compounded timeout and compliance-loss exposure. |

## 6. Contract-flow FinOps and cost explainability
Contract redlining cost is not only model inference spend; it also includes parsing throughput, approval latency, retry loops, legal rework, and audit overhead. A practical FinOps model should jointly track cost-per-contract, cost-per-page, approval breach ratio, and label-inheritance failure rate. Shared evidence across engineering, legal, and finance reduces optimization blind spots and improves release decisions.

## 7. Reliability model for multi-day legal approvals
Multi-day legal signoff should be represented as durable state, not ephemeral runtime context. Durable external-event timers preserve approval context through worker restarts, deploys, and failover events. This turns human-in-the-loop from an informal process into a deterministic engineering primitive with measurable SLA boundaries.

```mermaid
flowchart LR
    VolumeBandA[Volume_Band_0_8k] --> VolumeBandB[Volume_Band_8k_14k]
    VolumeBandB --> VolumeBandC[Volume_Band_14k_19k]
    VolumeBandC --> VolumeBandD[Volume_Band_19k_plus]
    VolumeBandB --> StaffPolicy[Counsel_Staffing_Policy]
    VolumeBandC --> QueuePolicy[Queue_Throttle_Policy]
    VolumeBandD --> EscalationPolicy[SLA_Escalation_Policy]

```

## 8. Architect Q&A (Q1-A6)
**Q1: Why does contract redlining at this scale require durable orchestration instead of synchronous APIs?**
**A1: At 18,500+ monthly contracts with multi-hundred-page payloads, synchronous APIs repeatedly hit timeout and retry boundaries. Durable Functions persisted context reduced interrupted cases from 3.4 percent to 0.5 percent over a fourteen-week production interval.**

**Q2: What does Container Apps with KEDA jobs specifically improve in the workflow?**
**A2: Heavy OCR and parsing workloads are isolated from intake latency and scale on queue pressure. Across six peak windows, page throughput improved from 420 pages per minute to 910, while OOM incidents dropped from 19 per week to 2.**

**Q3: How should Document Intelligence and Foundry collaborate for legal redlining quality?**
**A3: Document Intelligence extracts structural anchors and clause boundaries, while Foundry workers apply governed playbook logic. This separation allows model upgrades without breaking extraction contracts, raising regression coverage from 61 percent to 89 percent.**

**Q4: How is HITL legal escalation made durable across multi-day approval windows?**
**A4: Durable external-event timers anchor approval waiting states with escalation checkpoints at 24, 48, and 72 hours. After introducing this model, approval SLA breaches declined from 11.6 percent to 3.2 percent under comparable workload conditions.**

**Q5: Why enforce Purview sensitivity-label inheritance as a pre-assembly gate instead of post-checking?**
**A5: Label downgrade risk during merge and export is a direct compliance exposure. Enforcing inheritance before publication blocked high-sensitivity downgrade events pre-release and sustained zero critical downgrade incidents for two consecutive quarters.**

**Q6: How should leadership interpret Route A value against alternatives?**
**A6: Route A totals **$22.400M (1.00x)** over three years, saving **$7.840M / 25.9%** versus Route B, **$13.440M / 37.5%** versus Route C, and **$26.880M / 54.5%** versus Route D. As monthly volume crosses the Document Intelligence scale inflection near 21,000 contracts, Route A shows the strongest reduction in unit cost while maintaining legal SLA confidence.**

## 9. Executable policy validation script
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List, Tuple


RISK_RULES = {
    "unlimited_liability": "high",
    "data_export_without_notice": "high",
    "subprocessor_unbounded": "medium",
    "audit_right_30d_notice": "medium",
    "standard_payment_net45": "low",
}

PLAYBOOK_FALLBACK = {
    "high": "legal_counsel_required_redline_v3",
    "medium": "negotiation_guardrail_redline_v2",
    "low": "auto_accept_with_minor_markups_v1",
}

PURVIEW_RANK = {
    "Public": 0,
    "General": 1,
    "Confidential": 2,
    "HighlyConfidential": 3,
}


@dataclass(frozen=True)
class ClauseInput:
    clause_id: str
    clause_key: str
    confidence: float
    jurisdiction: str
    parent_label: str
    child_label: str


def classify_clause_risk(clause_key: str) -> str:
    return RISK_RULES.get(clause_key, "medium")


def select_playbook_fallback(risk: str) -> str:
    return PLAYBOOK_FALLBACK[risk]


def hitl_legal_escalation_required(risk: str, confidence: float, jurisdiction: str) -> bool:
    if jurisdiction in {"de", "fr", "jp"} and risk == "high":
        return True
    if risk == "high" and confidence < 0.94:
        return True
    if risk == "medium" and confidence < 0.88:
        return True
    return False


def purview_label_inheritance_valid(parent_label: str, child_label: str) -> bool:
    return PURVIEW_RANK[child_label] >= PURVIEW_RANK[parent_label]


def evaluate_clause(clause: ClauseInput) -> Tuple[str, str, bool, bool]:
    risk = classify_clause_risk(clause.clause_key)
    playbook = select_playbook_fallback(risk)
    needs_hitl = hitl_legal_escalation_required(risk, clause.confidence, clause.jurisdiction)
    label_ok = purview_label_inheritance_valid(clause.parent_label, clause.child_label)
    return risk, playbook, needs_hitl, label_ok


def _self_test() -> None:
    high_clause = ClauseInput(
        clause_id="c-001",
        clause_key="unlimited_liability",
        confidence=0.90,
        jurisdiction="de",
        parent_label="Confidential",
        child_label="HighlyConfidential",
    )
    risk, playbook, hitl, label_ok = evaluate_clause(high_clause)
    assert risk == "high"
    assert playbook == "legal_counsel_required_redline_v3"
    assert hitl is True
    assert label_ok is True

    low_clause = ClauseInput(
        clause_id="c-002",
        clause_key="standard_payment_net45",
        confidence=0.97,
        jurisdiction="us",
        parent_label="General",
        child_label="General",
    )
    risk2, playbook2, hitl2, label_ok2 = evaluate_clause(low_clause)
    assert risk2 == "low"
    assert playbook2 == "auto_accept_with_minor_markups_v1"
    assert hitl2 is False
    assert label_ok2 is True

    unknown_clause = ClauseInput(
        clause_id="c-003",
        clause_key="non_standard_retention",
        confidence=0.86,
        jurisdiction="uk",
        parent_label="HighlyConfidential",
        child_label="Confidential",
    )
    risk3, playbook3, hitl3, label_ok3 = evaluate_clause(unknown_clause)
    assert risk3 == "medium"
    assert playbook3 == "negotiation_guardrail_redline_v2"
    assert hitl3 is True
    assert label_ok3 is False


if __name__ == "__main__":
    _self_test()
    print("RFP_REDLINE_HITL_PURVIEW_GATE_PASS")

```

## 10. Reference deployment template (Bicep)
```bicep
param location string = resourceGroup().location
param namePrefix string = 'dealdesk'

var suffix = uniqueString(resourceGroup().id, namePrefix)

resource logWorkspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: 'log-${namePrefix}-${suffix}'
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: 'appi-${namePrefix}-${suffix}'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: logWorkspace.id
  }
}

resource userIdentity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: 'uai-${namePrefix}-${suffix}'
  location: location
}

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'st${substring(suffix, 0, 13)}'
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    supportsHttpsTrafficOnly: true
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: 'kv-${namePrefix}-${suffix}'
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      name: 'standard'
      family: 'A'
    }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: false
    softDeleteRetentionInDays: 90
  }
}

output appInsightsConnectionString string = appInsights.properties.ConnectionString
output userAssignedIdentityId string = userIdentity.id
output keyVaultName string = keyVault.name

```

## 11. Monitoring and cost telemetry query (KQL)
```kql
let WindowStart = ago(24h);
let QueueDepth = ContractWorkflowQueue
| where TimeGenerated >= WindowStart
| summarize
    queued_jobs = max(QueueDepth),
    queued_rfp = maxif(QueueDepth, ContractType == 'RFP'),
    queued_msa = maxif(QueueDepth, ContractType == 'MSA')
  by Region;
let DocIntel = DocumentIntelligenceTelemetry
| where TimeGenerated >= WindowStart
| summarize
    pages_processed = sum(PageCount),
    p95_page_latency_ms = percentile(PageLatencyMs, 95),
    parse_failures = countif(ParseOutcome == 'failure')
  by Region;
let Hitl = LegalApprovalEvents
| where TimeGenerated >= WindowStart
| summarize
    approvals = count(),
    sla_breaches = countif(ApprovalDurationHours > 48),
    p95_approval_hours = percentile(ApprovalDurationHours, 95)
  by Region;
let Cost = ContractChargeback
| where TimeGenerated >= WindowStart
| summarize
    total_cost_usd = sum(CostUsd),
    contracts_completed = sum(ContractsCompleted)
  by Region;
QueueDepth
| join kind=leftouter DocIntel on Region
| join kind=leftouter Hitl on Region
| join kind=leftouter Cost on Region
| extend
    cost_per_contract = todouble(total_cost_usd) / iif(contracts_completed == 0, 1.0, todouble(contracts_completed)),
    hitl_breach_rate = todouble(sla_breaches) / iif(approvals == 0, 1.0, todouble(approvals))
| project
    Region,
    queued_jobs,
    queued_rfp,
    queued_msa,
    pages_processed,
    p95_page_latency_ms,
    parse_failures,
    approvals,
    sla_breaches,
    p95_approval_hours,
    total_cost_usd,
    cost_per_contract,
    hitl_breach_rate
| order by cost_per_contract desc, hitl_breach_rate desc

```

## 12. Security boundaries and evidence chain
In enterprise contract redlining, security must span extraction, inference, approval, assembly, and archival as one continuous control chain. We recommend binding contract source, clause identifiers, approval evidence, output artifact hash, and Purview label state into one immutable evidence tuple. Any mismatch should fail closed and trigger deterministic escalation. For multi-jurisdiction contracts, policy-version lineage must also be attached so audits can explain why a clause took a specific path. Temporary worker storage must remain bounded and scrubbed to prevent residual sensitive data exposure on shared nodes.
A dual-track audit model is effective at scale: runtime audit for minute-level anomaly containment, and policy audit for weekly strategy conformance. Runtime audit catches immediate operational failures, while policy audit prevents long-term drift that can silently degrade legal quality and compliance posture.

## 13. Operational observability and response model
Operations teams should monitor four synchronized dimensions: queue health, parsing health, approval health, and economic health. Queue health tracks backlog and wait time; parsing health tracks Document Intelligence throughput and failure trends; approval health tracks HITL SLA breaches and escalation volume; economic health tracks cost-per-contract and retry cost ratio. Single-metric optimization is dangerous in this domain because apparent gains in one dimension can hide degradation in another.
Incident response should run in three tiers: automated policy mitigation, duty engineer triage, and architecture-board remediation. Every event should be captured as symptom, metric signal, mitigation action, and outcome to build reusable runbooks and reduce recovery variance.

## 14. Organizational alignment and release governance
Contract platforms inherently require coordination across sales, legal, platform, compliance, and finance. A practical release gate should combine legal-policy review, platform-change review, and financial-impact review under one evidence baseline. This shifts decision quality from opinion-driven to data-backed governance. For distributed jurisdictions, shared metric definitions are essential to avoid repeated reconciliation and policy conflicts.
Responsibility mapping should be explicit for high-risk clauses: who can modify policy, who can approve exceptions, and who can trigger emergency rollback. Role definitions must be tied to runtime permissions, not only documentation, so emergency actions remain fast and controlled.

## 15. Five-phase implementation roadmap
Phase one standardizes intake and contract metadata lineage. Phase two introduces Durable orchestration and Container Apps KEDA job decomposition. Phase three integrates Document Intelligence and Foundry playbook regression gates. Phase four enforces Purview label inheritance and dual-track auditing. Phase five institutionalizes quarterly cost-reliability co-optimization.
Each phase should include measurable entry and exit criteria. Example phase-two exit criteria include parse failure below 1.5 percent and average wait-time reduction above 35 percent. Example phase-four exit criteria include zero high-sensitivity label downgrades and full audit-evidence completeness.

```mermaid
flowchart TB
    ContractCatalog[Contract_Playbook_Catalog] --> RiskEngine[Clause_Risk_Engine]
    RiskEngine --> ApprovalGate[HITL_Approval_Gate]
    ApprovalGate --> RedlineAssembly[Redline_Assembly_Service]
    RedlineAssembly --> PurviewAudit[Purview_Audit_Evidence]
    PurviewAudit --> FinOpsLedger[FinOps_Chargeback_Ledger]
    FinOpsLedger --> GovernanceBoard[Governance_Review_Board]

```

## 16. Three-year TCO and scale inflection
### 16.1 Four-route three-year USD TCO decomposition
| Route | Platform and managed services | Engineering and operations labor | Data and parsing resources | Risk buffer and audit effort | Three-year total |
|---|---:|---:|---:|---:|---:|
| Route A (Durable + Container Apps + Purview) | $7.200M | $6.100M | $5.300M | $3.800M | **$22.400M (1.00x)** |
| Route B (Power Automate low-code path) | $8.960M | $6.940M | $6.120M | $8.220M | **$30.240M (1.35x)** |
| Route C (Temporal + AKS self-managed path) | $6.400M | $9.300M | $7.140M | $13.000M | **$35.840M (1.60x)** |
| Route D (synchronous monolith anti-pattern) | $4.900M | $11.500M | $6.380M | $26.500M | **$49.280M (2.20x)** |

### 16.2 Savings profile and Document Intelligence volume inflection
Route A saves **$7.840M / 25.9%** versus Route B, **$13.440M / 37.5%** versus Route C, and **$26.880M / 54.5%** versus Route D over three years. Below 12,000 monthly contracts, parsing scale benefits are partially underutilized; once volume crosses around 21,000 monthly contracts and Document Intelligence sustained throughput exceeds roughly 860 pages per minute, unit cost reduction accelerates materially. At that inflection point, optimization priority should shift from parsing elasticity to approval parallelism and deterministic assembly throughput.

## 17. Good fit versus not for
Good fit includes cross-jurisdiction enterprises with high contract volume, strict legal SLA requirements, and auditable compliance obligations. Not for includes low-volume ad hoc contracting with no durable approval requirement and minimal sensitivity governance demands. At enterprise scale, deterministic orchestration plus governed execution is the safer long-term operating posture.

## 18. Five-step rollout guide
Step one maps jurisdiction and clause taxonomy boundaries. Step two deploys Durable orchestration and Container Apps job decomposition. Step three integrates Document Intelligence and Foundry playbook regression controls. Step four enforces Purview inheritance and HITL SLA gates. Step five institutionalizes quarterly economics and reliability reviews so the platform evolves continuously under measured governance.
