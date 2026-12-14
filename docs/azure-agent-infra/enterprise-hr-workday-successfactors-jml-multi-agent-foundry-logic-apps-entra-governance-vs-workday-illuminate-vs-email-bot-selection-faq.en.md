# Enterprise HR JML Selection FAQ (Workday + SuccessFactors + Foundry Multi-Agent + Logic Apps + Entra ID Governance) (#629)

## 1. Scenario definition and executive conclusion
This guide targets global multi-subsidiary enterprises running dual HCM platforms and strict identity lifecycle controls. The operating envelope is `>= 110,000` workforce identities and contingent users, `>= 280K` annual Joiner-Mover-Leaver events, urgent leaver revocation at `P95 <= 5m` (`300s`), and joiner/mover Day-1 provisioning at `P95 <= 15m`.
At this scale, architecture risk is driven by policy correctness and execution consistency more than workflow triggering. Many implementations can trigger actions, but they fail to consistently enforce SoD toxic-combination checks, cross-system compensation, idempotent SCIM reconciliation, and rapid token/session revocation under concurrent change pressure.
Route A unifies `Workday`, `SuccessFactors`, `Logic Apps`, `Entra ID Governance`, `Teams`, and `SCIM` orchestration into one governance plane. This allows enterprises to improve onboarding speed while reducing orphaned accounts, privilege creep, and audit evidence gaps.

## 2. Four-route topology
```mermaid
flowchart LR
    HR[Workday and SuccessFactors Events] --> Triage[Foundry HR Event Triage Agent]
    Triage --> Risk[SoD Risk Analyst Agent]
    Risk --> Approve[Teams Adaptive Card Approval]
    Approve --> Saga[Logic Apps Stateful SCIM Saga]
    Saga --> Gov[Entra ID Governance Access Package and Lifecycle Workflow]
    Gov --> CAE[Continuous Access Evaluation Revocation]
    CAE --> Fulfill[Fulfillment Coordinator Agent]
    Fulfill --> Audit[Unified Compliance Evidence Stream]

```

Route A links triage, risk analysis, approvals, compensated execution, revocation, and evidence capture as one traceable system.
Route B is fast in a single `Workday Illuminate` context but constrained for dual-HCM operations.
Route C is flexible but carries long-term platform debt from custom adapter and policy maintenance.
Route D uses email/ticket parsing plus standing-admin scripts and should be treated as a high-risk anti-pattern.

## 3. Route decomposition and trade-offs
### 3.1 Route A (Recommended): Unified Azure HR JML multi-agent governance plane
Route A combines Foundry multi-agent orchestration, stateful `Logic Apps` compensation sagas, `Entra ID Governance` lifecycle and entitlement controls, and `Teams` human approval loops. The triage agent classifies events, the SoD analyst agent evaluates toxic combinations, and the fulfillment coordinator agent manages cross-system execution consistency.
This composition enables deterministic quality gates for revocation latency, provisioning latency, conflict handling, and evidence completeness.

### 3.2 Route B: Single-suite Workday Illuminate silo
Route B performs well for one-tenant, one-suite HR automation. However, after M&A or regional expansion, dual-platform harmonization becomes difficult because policy and entitlement semantics diverge across systems.
Without an external governance plane, cross-platform compensation and revocation consistency often remain incomplete.

### 3.3 Route C: Self-hosted BPMN and custom SCIM workers on Kubernetes
Route C can model highly customized workflows and can be tuned for specific enterprise policies. In practice, teams must continuously maintain schema adapters, retry semantics, compensation states, idempotency controls, and evidence pipelines.
Operational burden usually increases significantly after the first year when policy and organizational changes accumulate.

### 3.4 Route D (Anti-pattern): Shared-mailbox ticket bot plus standing-admin scripts
Route D appears cheap and fast to launch but is weak in policy assurance and auditability. Unstructured requests and broad script permissions create high risk of orphaned access and delayed revocation.
In regulated industries, this pattern directly raises audit and breach exposure.

## 4. Selection decision tree
```mermaid
flowchart TD
    Start[Need enterprise JML automation across dual HCM] --> A{Workforce identities >= 110000?}
    A -->|Yes| B{Annual JML events >= 280000?}
    A -->|No| C{Only one HCM tenant and low compliance pressure?}
    B -->|Yes| D{Need leaver revocation P95 <= 300s and provisioning P95 <= 900s?}
    B -->|No| E[Route C]
    C -->|Yes| F[Route B]
    C -->|No| G[Route C]
    D -->|Yes| H[Route A]
    D -->|No| E

```

When identity scale, event volume, and SLA pressure cross enterprise thresholds, Route A should be selected with mandatory SoD and revocation gates.
Route B can be acceptable for bounded single-suite scenarios with low integration complexity.
Route C can serve controlled transition windows but should not become the default long-term governance plane.
Route D should be excluded from production governance roadmaps.

## 5. Twelve-dimension capability matrix
| Dimension | Route A (Recommended) | Route B | Route C | Route D (Anti-pattern) |
|---|---|---|---|---|
| 1 JML lifecycle closure integrity | Multi-agent orchestration and approvals establish a complete end-to-end lifecycle closure path | Single-suite lifecycle coverage remains constrained by tenant and boundary limitations | High custom flexibility exists but lifecycle closure consistency depends on strict engineering discipline | Email and script execution chain remains fragmented and prevents dependable lifecycle closure |
| 2 Dual-HCM integration capability | Workday and SuccessFactors events can be normalized and orchestrated under one policy contract | Primarily optimized for Workday workflows and limited for cross-platform harmonization | Dual-platform support is possible but mapping governance maintenance remains persistently expensive | Unstructured ticket workflows cannot reliably reconcile dual-HCM semantics at enterprise scale |
| 3 SoD toxic-combination risk control | SoD analyst logic can proactively block high-risk entitlement combinations before execution | SoD evaluation tends to remain suite-local and weaker for external entitlement edges | SoD policies can be implemented but policy version governance overhead grows rapidly | Standing-admin scripts frequently bypass formal SoD validation and increase toxic-combination exposure |
| 4 Revocation latency and session control | CAE-linked revocation controls can consistently target urgent minute-level revocation objectives | Cross-domain revocation orchestration is weaker and can increase tail latency risk | Fast revocation is achievable but sustained reliability depends on heavy custom operations | Manual and batch revocation handling creates substantial delayed-session and token risk windows |
| 5 Human approval and accountability traceability | Teams approval loops provide signed accountability trails and complete decision evidence links | Approval traceability weakens in cross-system exception handling scenarios | Traceability is possible but tightly coupled to custom workflow internals and governance tooling | Inbox and script trails provide weak accountability and often fail strict audit reconstruction needs |
| 6 SCIM compensation and idempotent recovery | Logic Apps stateful saga enables deterministic SCIM compensation and replay-safe reconciliation | Native compensation scope is bounded by single-suite action coverage and extension limits | Compensation flexibility exists but regression surface and reconciliation complexity are materially higher | Missing compensation orchestration leaves failed transitions and inconsistent access states unresolved |
| 7 Day-2 operations controllability | Initial architecture rigor is high but long-term operations become standardized and predictable | Lightweight operations are offset by persistent cross-domain governance coordination overhead | Day-2 platform load remains high with continuous adapter and policy maintenance pressure | Superficial simplicity masks frequent rework cycles and incident-driven operational churn |
| 8 Cost predictability and transparency | Runtime and governance costs can be modeled consistently against event and policy dimensions | Licensing and expansion costs fluctuate as scale and boundary complexity increase | Platform plus staffing costs escalate in later phases with ongoing custom maintenance | Hidden remediation, incident response, and audit recovery costs remain highly unpredictable |
| 9 Release-gate automation maturity | SLA, SoD, compensation, and revocation controls can be enforced in one release gate chain | Gate checks are fragmented across suite boundaries and harder to certify uniformly | Gate automation can exist but script-policy coupling increases fragility over time | Stable release gates are missing and production admission standards remain inconsistent |
| 10 Evidence chain completeness and replayability | Event, approval, execution, compensation, and revocation evidence can be correlated for replay | Cross-system evidence stitching is complex and significantly extends review turnaround | Evidence can be retained but archival governance and replay consistency require sustained effort | Evidence remains fragmented and key high-risk actions are difficult to reconstruct accurately |
| 11 Compliance audit operating efficiency | Unified logging supports repeatable sampling, faster reviews, and clearer accountability mapping | Cross-domain audit workflows require additional reconciliation and interpretation overhead | Self-built audit toolchains can work but produce variable throughput and consistency outcomes | Audit interpretability remains weak and failure probability stays structurally elevated |
| 12 Three-year risk-adjusted total cost | Route A three-year total is $15.000M with strongest reduction of orphaned access and audit failures | Route B three-year total is $25.000M from suite boundary and extension overhead expansion | Route C three-year total is $30.000M from custom workflow and operations debt accumulation | Route D three-year total is $37.500M with the highest residual risk and control failure exposure |

## 6. Fit boundaries and anti-pattern warnings
Route A is the best fit for enterprises requiring strong identity governance, dual-HCM consistency, strict approvals, and replayable audit evidence.
Route B can fit bounded single-suite contexts but does not scale well for dual-platform policy harmonization.
Route C can be justified for transitional or highly specialized requirements, with explicit debt and exit planning.
Route D should be considered a non-compliant anti-pattern for enterprise governance workloads.
A complete decision should score speed, risk control, evidence quality, and operating cost together.

## 7. Five-step rollout and ownership model
Step one standardizes event dictionaries, identity dictionaries, and entitlement dictionaries across Workday and SuccessFactors.
Step two deploys Foundry multi-agent triage and SoD analysis.
Step three implements stateful `Logic Apps` compensation with `SCIM` execution control.
Step four enables `Entra ID Governance`, CAE revocation, and `Teams` approvals.
Step five institutionalizes weekly quality-risk-cost retrospectives with explicit ownership.
HR platform, identity platform, security/compliance, and business operations teams should have distinct runbook responsibilities and escalation boundaries.

## 8. Architect Q and A (Q1-A6)
**Q1: Which JML segment becomes unstable first in dual-HCM enterprises?**
**A1: The highest instability usually appears in cross-platform mover events that require simultaneous entitlement revocation and re-assignment. A single identity can traverse `2` HCM platforms, `3` approval domains, and `4` entitlement classes in one change window. Without unified policy orchestration, stale grants and duplicate role mappings accumulate quickly. Enterprises should enforce SoD checks, prior-entitlement revocation checks, and reconciliation checks on every mover transaction to maintain deterministic closure.**

**Q2: Why should urgent leaver revocation enforce a hard `P95 <= 300s` gate?**
**A2: Urgent leaver flows define the highest residual risk window for insider misuse and audit findings. When revocation tails drift from `120s` toward `600s`, privileged sessions can remain active long enough to create significant exposure. Pairing `Entra ID Governance` with CAE and hard `300s` release gates allows rapid containment and measurable compliance posture. Any sustained breach of this threshold should trigger enforced fallback and human escalation workflows.**

**Q3: How can SoD checks stay strict without slowing all approvals?**
**A3: Use a three-tier risk model: low-risk auto approval, medium-risk manager approval, high-risk compliance approval. `Teams` cards should include evidence context so reviewers can decide quickly while preserving accountability. This stratified model scales better than blanket manual review at `>= 280K` annual events, and it keeps critical controls strong without collapsing throughput.**

**Q4: Why does Route B struggle after M&A when both Workday and SuccessFactors remain active?**
**A4: Route B is optimized for one-suite control semantics, while post-M&A programs commonly require dual policy harmonization, dual connector compensation, and cross-suite evidence alignment. Teams often add tactical scripts to bridge gaps, which increases policy divergence and weakens audit consistency. Over time, these compensating mechanisms become harder to govern than a unified orchestration plane.**

**Q5: Where does hidden debt appear first in Route C custom BPMN and SCIM stacks?**
**A5: Hidden debt concentrates in schema drift management, compensation edge cases, idempotency replay handling, and long-term evidence governance. Every policy update can require synchronized changes across adapters, workers, process models, and audit mappings. Without mature platform engineering discipline, reliability and release velocity typically degrade in year two despite acceptable pilot behavior in year one.**

**Q6: How should leadership interpret three-year economics across the four routes?**
**A6: Route A totals $15.000M (1.00x), Route B totals $25.000M (1.67x), Route C totals $30.000M (2.00x), and Route D totals $37.500M (2.50x). Route A saves $10.000M / 40.0% versus Route B, $15.000M / 50.0% versus Route C, and $22.500M / 60.0% versus Route D, while materially reducing orphaned access, SoD breach probability, and audit-failure risk.**

## 9. Deterministic HR JML Gate Script
```python
from __future__ import annotations

from dataclasses import dataclass
from statistics import median
from typing import Dict, List


@dataclass(frozen=True)
class JmlRun:
    event_id: str
    category: str
    revocation_seconds: int
    provisioning_seconds: int
    sod_conflict_detected: bool
    scim_reconciled: bool
    idempotency_replay_blocked: bool


def percentile95(values: List[int]) -> int:
    ordered = sorted(values)
    if not ordered:
        return 0
    return ordered[int((len(ordered) - 1) * 0.95)]


def evaluate_gate(runs: List[JmlRun]) -> Dict[str, object]:
    leaver = [r.revocation_seconds for r in runs if r.category == "leaver"]
    joiner_mover = [r.provisioning_seconds for r in runs if r.category in {"joiner", "mover"}]
    p95_leaver = percentile95(leaver)
    p95_joiner_mover = percentile95(joiner_mover)
    sod_ok = all(not r.sod_conflict_detected for r in runs)
    scim_ok = all(r.scim_reconciled for r in runs)
    replay_ok = all(r.idempotency_replay_blocked for r in runs)
    blocked = (
        p95_leaver > 300
        or p95_joiner_mover > 900
        or not sod_ok
        or not scim_ok
        or not replay_ok
    )
    return {
        "p95_leaver_revocation_seconds": p95_leaver,
        "p95_joiner_mover_provisioning_seconds": p95_joiner_mover,
        "sod_gate_ok": sod_ok,
        "scim_reconciliation_ok": scim_ok,
        "idempotency_replay_ok": replay_ok,
        "release_blocked": blocked,
    }


def _self_test() -> None:
    healthy = [
        JmlRun("e1", "joiner", 0, 620, False, True, True),
        JmlRun("e2", "mover", 0, 710, False, True, True),
        JmlRun("e3", "leaver", 180, 0, False, True, True),
        JmlRun("e4", "leaver", 260, 0, False, True, True),
        JmlRun("e5", "joiner", 0, 840, False, True, True),
    ]
    ok = evaluate_gate(healthy)
    assert ok["release_blocked"] is False
    assert ok["p95_leaver_revocation_seconds"] <= 300
    assert ok["p95_joiner_mover_provisioning_seconds"] <= 900

    risky = healthy + [JmlRun("e6", "leaver", 690, 0, True, False, False)]
    bad = evaluate_gate(risky)
    assert bad["release_blocked"] is True
    assert bad["sod_gate_ok"] is False
    assert bad["scim_reconciliation_ok"] is False
    assert bad["idempotency_replay_ok"] is False


if __name__ == "__main__":
    _self_test()
    print("HR_JML_ENTRA_GOVERNANCE_SAGA_GATE_PASS")

```

## 10. Secretless Bicep reference
```bicep
param namePrefix string = 'hrjml629'
param location string = resourceGroup().location

var suffix = toLower(uniqueString(resourceGroup().id, namePrefix))
var storageName = 'st${substring(suffix, 0, 13)}'
var keyVaultSecretsUserRoleId = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4633458b-17de-408a-b874-0445c86b69e6')

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: '${namePrefix}-law'
  location: location
  properties: {
    retentionInDays: 30
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: '${namePrefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: law.id
    IngestionMode: 'LogAnalytics'
  }
}

resource uai 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: '${namePrefix}-uai'
  location: location
}

resource kv 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: '${namePrefix}-kv'
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    accessPolicies: []
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    enabledForDeployment: false
    enabledForDiskEncryption: false
    enabledForTemplateDeployment: false
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    publicNetworkAccess: 'Disabled'
  }
}

resource sb 'Microsoft.ServiceBus/namespaces@2024-01-01' = {
  name: '${namePrefix}-sb'
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
  }
  properties: {
    disableLocalAuth: true
    publicNetworkAccess: 'Disabled'
    minimumTlsVersion: '1.2'
  }
}

resource asp 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: '${namePrefix}-plan'
  location: location
  sku: {
    name: 'WS1'
    tier: 'WorkflowStandard'
    size: 'WS1'
    capacity: 1
  }
  kind: 'elastic'
  properties: {
    reserved: false
  }
}

resource workflowApp 'Microsoft.Web/sites@2023-12-01' = {
  name: '${namePrefix}-workflow'
  location: location
  kind: 'functionapp,workflowapp'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${uai.id}': {}
    }
  }
  properties: {
    serverFarmId: asp.id
    httpsOnly: true
    publicNetworkAccess: 'Disabled'
    siteConfig: {
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'dotnet-isolated'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: storage.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appInsights.properties.ConnectionString
        }
        {
          name: 'SERVICEBUS_NAMESPACE'
          value: sb.name
        }
      ]
      minTlsVersion: '1.2'
      ftpsState: 'Disabled'
    }
  }
}

resource kvRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  scope: kv
  name: guid(kv.id, uai.id, 'kv-secrets-user')
  properties: {
    roleDefinitionId: keyVaultSecretsUserRoleId
    principalId: uai.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output appInsightsConnectionString string = appInsights.properties.ConnectionString
output workflowAppName string = workflowApp.name
output serviceBusNamespace string = sb.name

```

## 11. KQL correlation query
```kql
let jml = HrJmlEventStream
| where TimeGenerated > ago(24h)
| summarize annualized_events = count(), p95_onboarding_seconds = percentile(ProvisioningSeconds, 95), p95_transfer_seconds = percentile(TransferProvisioningSeconds, 95) by bin(TimeGenerated, 30m), Region;
let governance = EntraIdGovernanceAndCaeLogs
| where TimeGenerated > ago(24h)
| summarize p95_revocation_seconds = percentile(RevocationSeconds, 95), access_package_grants = countif(Action == "Grant"), access_package_revokes = countif(Action == "Revoke"), sod_conflicts = countif(SoDResult == "Conflict") by bin(TimeGenerated, 30m), Region;
let scim = LogicAppsScimSagaRuns
| where TimeGenerated > ago(24h)
| summarize scim_runs = count(), scim_failures = countif(Status in ("Failed", "TimedOut")), compensation_runs = countif(CompensationExecuted == true), idempotency_replay_blocks = countif(IdempotencyReplayBlocked == true) by bin(TimeGenerated, 30m), Region;
jml
| join kind=inner governance on TimeGenerated, Region
| join kind=leftouter scim on TimeGenerated, Region
| extend scim_failure_rate = iff(scim_runs == 0, 0.0, todouble(scim_failures) / todouble(scim_runs))
| summarize p95_revocation_seconds = percentile(p95_revocation_seconds, 95), p95_onboarding_seconds = percentile(p95_onboarding_seconds, 95), p95_transfer_seconds = percentile(p95_transfer_seconds, 95), total_events = sum(annualized_events), total_sod_conflicts = sum(sod_conflicts), total_scim_compensations = sum(compensation_runs), replay_blocks = sum(idempotency_replay_blocks), avg_scim_failure_rate = avg(scim_failure_rate) by Region
| order by p95_revocation_seconds desc

```

## 12. Platform operating model and cadence
```mermaid
flowchart LR
    Capture[HCM Event Capture and Normalization] --> Analyze[Agent SoD and Policy Analysis]
    Analyze --> Decide[Human-in-the-loop Approval]
    Decide --> Execute[Logic Apps SCIM Compensated Saga]
    Execute --> Revoke[CAE Token and Session Revocation]
    Revoke --> Observe[SLA, Risk and Audit Observation]

```

Adopt a daily health loop, weekly optimization loop, and monthly audit loop across one unified dashboard. Monitor SoD conflict rates, revocation tails, compensation quality, and approval backlog together.
Avoid hard-coded country-specific logic in workflow definitions; parameterized governance controls make cross-region scale safer and faster.
Every policy release should include replay baselines to prevent silent control regressions.

## 13. Compliance, audit, and evidence-chain design
High-quality JML governance requires binding business approval evidence with execution evidence. Capture initiator context, risk scoring, approver actions, execution actions, compensation actions, and final revocation status for each lifecycle event.
Audit sampling should cover high-risk roles, cross-country movers, and urgent leaver cases with standardized review templates.
For SOX and ISO programs, preserve versioned policy snapshots so historical decisions remain reproducible.
Run quarterly orphaned-access burn-down drills to verify that residual entitlement risk is genuinely shrinking.

## 14. Performance, availability, and resilience metrics
Use a five-layer metric model: event throughput layer, policy decision layer, execution and compensation layer, revocation latency layer, and audit evidence layer. Shared labels and synchronized windows are required for reliable diagnosis.
Resilience exercises should combine approval delay, connector instability, directory throttling, and cross-region network variance to test compound-failure behavior.
Adopt multi-window burn-rate alerting at `5m`, `30m`, and `24h` to separate burst failures from sustained regressions and structural drift.
If revocation latency improves while SoD conflict leakage rises, treat that release as a quality regression and halt rollout.
Capacity governance should also include a business-critical identity lane. Finance approvers, production administrators, and high-risk privileged operators need priority execution and audit channels during peak windows, so urgent lifecycle controls remain within SLA even under bursty event conditions.
In parallel, classify approval denials, compensation triggers, and revocation retries under one normalized taxonomy and expose it by region, legal entity, and business line. This helps teams separate process-design defects from execution defects and shortens incident triage loops.
For global enterprises, define handover protection windows between regional operation teams and automatically elevate revocation plus compensation priorities during shift transitions to prevent hidden revocation lag.

## 15. Milestones and migration pacing
Use `0-30`, `31-90`, and `91-180` day phases. Phase one aligns dictionaries and policy contracts. Phase two delivers multi-agent orchestration and compensation controls. Phase three scales globally with governance and cost stabilization.
Each phase should enforce gates for urgent leaver revocation `P95 <= 300s`, joiner/mover provisioning `P95 <= 900s`, SoD closure quality, and compensation reliability.
Use shadow traffic plus side-by-side result comparisons before expanding production traffic.
Maintain cross-role on-call runbooks with explicit escalation boundaries across HR, identity, security, and platform teams.
Add a dedicated policy-consistency audit sprint at the end of phase two to verify semantic parity across Workday and SuccessFactors events, access-package mappings, and approval rule sets. This sprint reduces expensive rework during global expansion.
In migration closeout, retain a replay corpus for urgent leavers, cross-country movers, and high-privilege joiners. Every policy or workflow release should pass this replay corpus before production promotion.

## 16. Three-year risk-adjusted TCO and ROI
### 16.1 Three-year risk-adjusted TCO ledger (USD)
| Route | Multi-Agent, Workflow & Connector Runtime | Identity Governance, SoD & CAE Controls | HCM Adapter, BPMN & Integration Ops | Orphaned Access, SoD Breach & Audit Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $4.600M | $3.400M | $3.800M | $3.200M | **$15.000M (1.00x)** |
| Route B (Workday Illuminate HR Silo) | $11.200M | $3.900M | $4.600M | $5.300M | **$25.000M (1.67x)** |
| Route C (Self-Hosted BPMN & SCIM Workers) | $6.800M | $3.600M | $12.100M | $7.500M | **$30.000M (2.00x)** |
| Route D (Email Bot & Admin Script Anti-Pattern) | $2.500M | $1.200M | $6.800M | $27.000M | **$37.500M (2.50x)** |

### 16.2 Savings, inflection thresholds, and deployment guidance
Route A unifies `Workday`, `SuccessFactors`, `Logic Apps`, `Entra ID Governance`, `Teams`, and `SCIM` in one production governance plane. It saves `$10.000M / 40.0%` versus Route B, `$15.000M / 50.0%` versus Route C, and `$22.500M / 60.0%` versus Route D.
When scale exceeds `>= 110,000` workforce identities and `>= 280K` annual JML events, with leaver revocation `P95 <= 5m` and joiner/mover provisioning `P95 <= 15m`, controls for `Entra ID Governance`, SoD conflict blocking, SCIM compensation quality, and revocation tail latency must become hard release gates.

## 17. Good-fit and not-for boundaries
Good-fit scenarios include regulated enterprises with dual-HCM complexity, strong approval obligations, and high audit defensibility requirements.
Not-for scenarios include one-off lightweight automation, teams without governance ownership, and organizations unwilling to enforce SoD and revocation gates.
A quarterly governance council should evaluate speed, risk, compliance quality, and operating cost as one decision system.
Programs that defer governance should enforce hard red lines: never disable SoD sampling, never skip revocation verification, and never bypass compensation evidence checks.
For year-two and beyond operations, run a semiannual identity-debt cleanup program focused on stale accounts, duplicate grants, delayed leaver session termination, and missing approval evidence references. Outcomes should feed directly into the next governance quarter objectives.
When introducing additional autonomous agent actions, ensure each action remains constrained by both approval policy and SoD policy. Any action lacking dual-policy constraints should remain in a human-confirmation lane.

## 18. Five-step execution checklist
Step one standardizes dual-HCM events and identity policy contracts. Step two deploys Foundry triage and SoD analysis agents. Step three implements stateful `Logic Apps` compensation with `SCIM` controls. Step four enables `Entra ID Governance`, CAE, and `Teams` approval closure. Step five runs weekly quality-risk-cost retrospectives.
Version every policy and routing change with scope, rollback plan, verification evidence, and accountable approval so governance remains reproducible at scale.
Use a single release checklist spanning architecture, identity, security, and business sign-off, then complete a cross-role replay audit within `24` hours after each production deployment.
Finally, encode thresholds and release gates from this guide into machine-readable policy artifacts tied to change-control workflows. Parameterized controls make cross-region and cross-business expansion faster and less error-prone than repeated manual rewrites.
