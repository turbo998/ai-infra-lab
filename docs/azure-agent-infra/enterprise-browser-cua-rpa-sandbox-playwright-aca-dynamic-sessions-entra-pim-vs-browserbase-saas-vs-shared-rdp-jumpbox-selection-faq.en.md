# Enterprise Browser/CUA Sandbox Selection FAQ (ACA Dynamic Sessions + Playwright) (#625)

## 1. Scenario definition and executive conclusion
This guide targets regulated financial and healthcare enterprises automating `>= 180K` authenticated browser and Computer-Use Agent tasks per day across `>= 40` legacy internal portals that expose no APIs. The architecture must guarantee `Hyper-V` session-level isolation, zero cross-task cookie persistence, deterministic DOM indirect-injection defense, and explicit `Azure Firewall` FQDN egress control while sustaining production throughput.
We compare four routes: Route A combines `ACA Dynamic Sessions`, custom `Playwright` containers, short-lived token brokering backed by `Key Vault`, FQDN-restricted egress, and WORM-grade session recording; Route B uses external multi-tenant cloud browser SaaS such as `Browserbase`; Route C runs persistent desktop-style RPA agents on VDI farms; Route D relies on shared `RDP` `Jumpbox` hosts with long-lived privileged browser profiles.
For long-term production, Route A is recommended because it aligns runtime isolation, identity minimization, audit replay, and cost control into one enforceable operating contract instead of treating them as separate projects.

## 2. Four-route topology
```mermaid
flowchart LR
    Task[Authenticated Browser Task] --> Broker[Token Broker + Key Vault]
    Broker --> SessionPool[ACA Dynamic Sessions Hyper-V Pool]
    SessionPool --> PlaywrightWorker[Playwright Browser Worker]
    PlaywrightWorker --> LegacyPortal[Legacy Internal Portals]
    PlaywrightWorker --> DomGuard[DOM Prompt Injection Detector]
    PlaywrightWorker --> CookieVault[Ephemeral Cookie Store]
    SessionPool --> FqdnGate[Azure Firewall FQDN Allowlist]
    FqdnGate --> ApprovedSaaS[Approved Enterprise SaaS]
    SessionPool --> WormAudit[WORM Session Recording Audit]
    WormAudit --> SocDesk[SOC and Compliance Desk]
```

Route A unifies isolation, credential brokering, DOM guardrails, egress policy, and immutable audit evidence so platform and security teams can execute from one source of truth.
Route B accelerates pilot onboarding but introduces external multi-tenant governance and cross-boundary evidence coordination overhead.
Route C can reuse existing desktop operations, yet persistent session state and OS maintenance burden grow rapidly at scale.
Route D is a high-risk anti-pattern because shared host profiles collapse task isolation and amplify lateral movement exposure.

## 3. Route decomposition and trade-offs
### 3.1 Route A (Recommended): ACA Dynamic Sessions with Playwright pool isolation
Route A provisions ephemeral `ACA Dynamic Sessions` with `Hyper-V` backed session boundaries, ensuring each browser workflow runs in an isolated runtime and is destroyed after completion. Standardized `Playwright` images enforce deterministic browser versioning, extension policy, instrumentation, and security hooks.
Credentials stay outside model context by design: primary secrets remain in `Key Vault`, while runtime workers receive short-lived scoped tokens through a controlled broker. This design materially reduces replayable credential leakage and supports auditable least-privilege enforcement.

### 3.2 Route B: External cloud browser SaaS model
Route B typically uses managed browser fleets with reverse connectivity into corporate environments. It can reduce early engineering setup and provide fast experimentation for non-critical workloads.
At enterprise scale, however, cross-boundary telemetry, residency controls, and incident-response choreography become persistent operating concerns. As task volume approaches `180K` daily sessions, governance overhead often shifts from implementation to sustained compliance operations.

### 3.3 Route C: Persistent VDI desktop farm
Route C leverages AVD or Citrix style desktop pools to host long-lived RPA execution contexts. It may ease migration for teams with existing desktop automation experience.
The downside is sustained Day-2 toil: patching cadence, browser profile hygiene, state bleed control, and idle compute waste all compound with volume growth. Persistent state also increases recovery complexity during incidents.

### 3.4 Route D (Anti-pattern): Shared RDP Jumpbox
Route D shares one or a few privileged Windows hosts among many automation flows, often retaining cached profiles and broad outbound internet access.
This pattern fails deterministic security objectives: cookie theft and DOM-based prompt injection can laterally impact unrelated tasks, and forensic attribution becomes unreliable under shared-state execution.

## 4. Selection decision tree
```mermaid
flowchart TD
    Start[Need enterprise browser automation platform] --> A{Daily sessions >= 180K?}
    A -->|Yes| B{Legacy portals >= 40 and no API?}
    A -->|No| C{Short pilot with low compliance pressure?}
    B -->|Yes| D{Need per-session hardware isolation and zero cookie carryover?}
    B -->|No| E[Route C]
    C -->|Yes| F[Route C]
    C -->|No| G[Route B]
    D -->|Yes| H[Route A]
    D -->|No| E
```

When workload scale exceeds `>= 180K` daily sessions and `>= 40` legacy portals, Route A should be selected as the production baseline and enforced through platform guardrails.
Route C can be tolerated only as a transition bridge with explicit migration gates and sunset dates.
Route B is acceptable when the organization can absorb external boundary governance and formalize incident and audit integration.
Route D should be excluded from production and near-production environments.

## 5. Twelve-dimension capability matrix
| Dimension | Route A (Recommended) | Route B | Route C | Route D (Anti-pattern) |
|---|---|---|---|---|
| 1 Session isolation boundary | `Hyper-V` task isolation enforces deterministic runtime separation and state teardown per execution | Multi-tenant SaaS isolation exists but enterprise-side boundary visibility is limited | Desktop-level controls exist but persistent sessions weaken strict per-task boundaries | Shared `Jumpbox` execution provides minimal practical isolation |
| 2 Credential exposure surface | `Key Vault` plus short-lived brokered tokens minimize reusable secret exposure | External pathing increases credential-governance coordination complexity | Long-lived desktop contexts raise residual credential persistence risk | Shared privileged profiles maximize credential spread potential |
| 3 Cookie persistence control | Ephemeral session teardown removes cross-task browser residue by default | Cookie policy depends on vendor control and enterprise integration depth | Persistent profiles require intensive hygiene automation to avoid bleed | Shared profile reuse makes cookie bleed highly probable |
| 4 DOM injection defense | Runtime and policy guards can block suspicious DOM action chains deterministically | Detection options exist but enterprise policy coupling is constrained | Controls can be added but consistency varies by desktop image state | No coherent guard chain across shared task contexts |
| 5 Egress boundary enforcement | `Azure Firewall` FQDN allowlists enforce least-egress posture with clear audit outcomes | Egress behavior depends on vendor and tunnel policy negotiation | Egress can be controlled but often relaxed for compatibility | Open internet egress remains common and high risk |
| 6 Audit replay quality | WORM session recording and metadata lineage provide reliable forensic replay | Evidence is split across enterprise and provider systems | Evidence can exist but quality depends on desktop operations discipline | Shared logs and state hinder task-level attribution integrity |
| 7 Day-2 operational complexity | Standardized pools and image controls reduce repetitive repair toil | Hosted operations are lighter but governance overhead remains continuous | Patch management and image drift create sustained maintenance pressure | Operational debt accumulates fastest despite low initial setup |
| 8 Cost transparency and control | Session-pool economics map cleanly to workload and business-unit ownership | Billing granularity depends on vendor pricing and overage behavior | Idle desktop capacity inflates spend outside peak windows | Low base spend masks outsized incident and remediation losses |
| 9 Scale elasticity | Ephemeral session pools adapt to burst and trough demand without state carryover | Vendor capacity and region strategy constrain scaling behavior | Scale-out is slower and constrained by desktop resource planning | Scaling depends on risky manual host expansion practices |
| 10 Blast-radius containment | Per-task isolation and least privilege materially shrink lateral impact | External boundaries require additional compensating governance | Persistent accounts and shared desktop controls widen impact risk | Shared privileged runtime creates maximal blast radius |
| 11 Release-gate enforceability | Isolation, identity, egress, and audit gates can be enforced as one contract | Gate execution is split across external and internal systems | Gates are fragmented across scripts and desktop policy stacks | Release gates become ad hoc and person-dependent |
| 12 Three-year risk-adjusted total cost | Route A three-year total is $20.000M with strongest leakage and lateral-risk control | Route B three-year total is $34.000M driven by boundary and governance overhead | Route C three-year total is $38.000M due to persistent maintenance burden | Route D three-year total is $52.000M dominated by breach and incident costs |

## 6. Fit boundaries and anti-pattern warnings
Route A is the best fit for enterprises requiring high-frequency authenticated browser automation with strict isolation, replayable evidence, and controlled egress posture. It is especially valuable when platform and security teams need deterministic controls that scale with workload growth.
Route B can work for rapid pilots where external multi-tenant boundaries are acceptable and governance processes can absorb provider coordination.
Route C is useful as a bounded transition strategy but should not remain the long-term default at high volume.
Route D should be treated as retire-only technical debt.

## 7. Five-step rollout and ownership model
Step one establishes isolation and identity contracts with explicit accountability across platform, security, and business teams. Step two builds `ACA Dynamic Sessions` pools with standardized `Playwright` images and deterministic instrumentation. Step three implements `Key Vault` token brokering and `Azure Firewall` egress controls. Step four operationalizes DOM guardrails, cookie teardown validation, and WORM evidence pipelines. Step five drives weekly risk and capacity reviews with monthly architecture recalibration.
Clear ownership boundaries are critical: platform engineering owns runtime and scale posture, security owns identity and egress policy contracts, and application teams own workflow quality and exception handling.

## 8. Architect Q and A (Q1-A6)
**Q1: Why is session-level hardware isolation required for browser automation at this scale?**
**A1: At `>= 180K` daily sessions, even low-probability state bleed becomes operationally material. `Hyper-V` session isolation keeps failure and compromise scope bounded to single-task execution contexts.**

**Q2: How can credential leakage be prevented when automation interacts with authenticated portals?**
**A2: Keep root secrets in `Key Vault`, mint short-lived scoped tokens per task, and enforce token lifecycle telemetry. This design limits reusable secret exposure and supports deterministic revocation workflows.**

**Q3: What is the most underestimated risk in Route B with Browserbase-like services?**
**A3: Cross-boundary incident forensics and governance synchronization are often underestimated. As portal and session counts increase, evidence normalization and response choreography can dominate operational effort.**

**Q4: Why does Route C become expensive over time despite familiar tooling?**
**A4: Persistent desktop fleets carry compounding patch, profile-hygiene, and idle-capacity costs. The operational burden grows with workload cardinality and change frequency.**

**Q5: How should teams validate that egress policy enforcement is not merely declarative?**
**A5: Require per-task FQDN decision logs, deny-reason telemetry, and replay checks tied to immutable audit identifiers. Any unauthorized destination hit should trigger release freeze and policy regression checks.**

**Q6: How should leadership interpret the three-year risk-adjusted route economics?**
**A6: Route A totals $20.000M (1.00x), Route B totals $34.000M (1.70x), Route C totals $38.000M (1.90x), and Route D totals $52.000M (2.60x). Route A saves $14.000M / 41.2% versus Route B, $18.000M / 47.4% versus Route C, and $32.000M / 61.5% versus Route D while materially reducing credential and lateral movement risk.**

## 9. Deterministic Browser Sandbox Gate Script
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class BrowserSession:
    session_id: str
    hyperv_isolated: bool
    cookie_persisted: bool
    dom_injection_detected: bool
    fqdn_allowed: bool


def isolation_compliance(sessions: List[BrowserSession]) -> float:
    if not sessions:
        return 0.0
    good = [s for s in sessions if s.hyperv_isolated and (not s.cookie_persisted)]
    return round(len(good) / len(sessions), 4)


def risk_gate(windows: Dict[str, Dict[str, int]]) -> Dict[str, float]:
    result: Dict[str, float] = {}
    for win, metric in windows.items():
        total = metric["total"]
        blocked = metric["blocked"]
        result[win] = round((blocked / total) if total else 0.0, 4)
    return result


def evaluate_release(sessions: List[BrowserSession], windows: Dict[str, Dict[str, int]]) -> Dict[str, object]:
    compliance = isolation_compliance(sessions)
    block_rate = risk_gate(windows)
    fqdn_ok = all(s.fqdn_allowed for s in sessions)
    dom_ok = all(not s.dom_injection_detected for s in sessions)
    release_blocked = compliance < 1.0 or block_rate["5m"] > 0.02 or (not fqdn_ok) or (not dom_ok)
    return {
        "compliance": compliance,
        "block_rate_5m": block_rate["5m"],
        "block_rate_1h": block_rate["1h"],
        "block_rate_24h": block_rate["24h"],
        "fqdn_ok": fqdn_ok,
        "dom_ok": dom_ok,
        "release_blocked": release_blocked,
    }


def _self_test() -> None:
    healthy = [
        BrowserSession("s1", True, False, False, True),
        BrowserSession("s2", True, False, False, True),
        BrowserSession("s3", True, False, False, True),
    ]
    healthy_windows = {
        "5m": {"total": 12000, "blocked": 120},
        "1h": {"total": 140000, "blocked": 900},
        "24h": {"total": 180000, "blocked": 1200},
    }
    ok = evaluate_release(healthy, healthy_windows)
    assert ok["compliance"] == 1.0
    assert ok["release_blocked"] is False

    risky = healthy + [BrowserSession("s4", True, True, True, False)]
    risky_windows = {
        "5m": {"total": 9000, "blocked": 350},
        "1h": {"total": 110000, "blocked": 4200},
        "24h": {"total": 180000, "blocked": 6400},
    }
    bad = evaluate_release(risky, risky_windows)
    assert bad["compliance"] < 1.0
    assert bad["block_rate_5m"] > 0.02
    assert bad["release_blocked"] is True


if __name__ == "__main__":
    _self_test()
    print("BROWSER_CUA_DYNAMIC_SESSIONS_SANDBOX_GATE_PASS")
```

## 10. Secretless Bicep Reference
```bicep
param namePrefix string = 'browser625'
param location string = resourceGroup().location

var suffix = toLower(uniqueString(resourceGroup().id, namePrefix))
var storageName = 'st${substring(suffix, 0, 13)}'
var keyVaultSecretsUserRoleId = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4633458b-17de-408a-b874-0445c86b69e6')

resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: '${namePrefix}-law'
  location: location
  properties: {
    retentionInDays: 30
    features: {
      searchVersion: 1
    }
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: '${namePrefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: logAnalytics.id
    IngestionMode: 'LogAnalytics'
  }
}

resource uai 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: '${namePrefix}-uai'
  location: location
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: '${namePrefix}-kv'
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      name: 'standard'
      family: 'A'
    }
    accessPolicies: []
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    enabledForTemplateDeployment: false
    enabledForDiskEncryption: false
    enabledForDeployment: false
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
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    supportsHttpsTrafficOnly: true
    publicNetworkAccess: 'Disabled'
    accessTier: 'Hot'
  }
}

resource acaEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: '${namePrefix}-acaenv'
  location: location
  properties: {
    appLogsConfiguration: {
      destination: 'azure-monitor'
    }
    zoneRedundant: true
  }
}

resource kvRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  scope: keyVault
  name: guid(keyVault.id, uai.id, 'kv-secrets-user')
  properties: {
    roleDefinitionId: keyVaultSecretsUserRoleId
    principalId: uai.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

var appSettings = [
  {
    name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
    value: appInsights.properties.ConnectionString
  }
]

output appInsightsConnectionString string = appInsights.properties.ConnectionString
output keyVaultUri string = keyVault.properties.vaultUri
output sampleAppSetting array = appSettings
```

## 11. KQL Correlation Query
```kql
let sessions = BrowserSessionTelemetry
| where TimeGenerated > ago(24h)
| summarize total_sessions = count(), hyperv_miss = countif(HyperVIsolated == false), cookie_bleed = countif(CookiePersisted == true) by bin(TimeGenerated, 15m), BusinessUnit;
let dom = DomInjectionSignals
| where TimeGenerated > ago(24h)
| summarize dom_alerts = countif(Severity in ("High","Critical")), blocked_actions = countif(Action == "Blocked") by bin(TimeGenerated, 15m), BusinessUnit;
let egress = FirewallEgressAudit
| where TimeGenerated > ago(24h)
| summarize fqdn_denied = countif(Decision == "Deny"), p95_egress_ms = percentile(EgressLatencyMs, 95) by bin(TimeGenerated, 15m), BusinessUnit;
sessions
| join kind=inner dom on BusinessUnit, TimeGenerated
| join kind=leftouter egress on BusinessUnit, TimeGenerated
| project TimeGenerated, BusinessUnit, total_sessions, hyperv_miss, cookie_bleed, dom_alerts, blocked_actions, fqdn_denied, p95_egress_ms
| order by TimeGenerated desc
```


## 12. Platform operating model and cadence
```mermaid
flowchart LR
    Baseline[Isolation and Identity Baseline] --> Pool[Dynamic Session Pooling]
    Pool --> Guard[Egress and DOM Guard Policies]
    Guard --> Replay[WORM Replay and Audit Evidence]
    Replay --> Review[Weekly Risk and Cost Review]
    Review --> Optimize[Capacity and Route Optimization]
```

Platform teams should couple session-pool scaling and security controls in one operating rhythm so throughput optimization never undermines isolation quality. A layered cadence of daily hygiene checks, weekly risk reviews, and monthly governance recalibration keeps controls effective under change.
Every change should produce task-level evidence records including session identity, token source, egress decisions, and replay markers. This evidence-first operating model shortens incident localization and supports accountable remediation.

## 13. Compliance, audit, and forensic architecture
A complete compliance chain should capture identity grant, session creation, script execution, egress actions, recording storage, and exception handling with consistent linkage keys. High-risk flows should require dual approval and automatic expiration controls.
Audit participation should start during architecture design, not after deployment. Early alignment reduces late-stage rework and improves regulator confidence in control effectiveness.

## 14. Performance, availability, and resilience metrics
Track four metric families: session capacity health, isolation integrity, security-interception effectiveness, and operational efficiency. Each family should define `P50`, `P95`, and hard-threshold actions tied to specific owners.
Before demand peaks, run combined load and control-plane regression tests to verify DOM defense, cookie teardown, and FQDN policy behavior under concurrency stress. If two consecutive cycles regress, throttle risky releases until control posture is restored.

## 15. Milestones and migration rhythm
Adopt a three-wave timeline: day `0-30` for baseline contracts, day `31-90` for core portal onboarding and evidence closure, and day `91-180` for cross-business-unit hardening and optimization.
Each milestone should include rollback criteria, evidence quality gates, and explicit readiness definitions. Expansion should proceed only when isolation, audit, and throughput targets remain green together.

## 16. Three-year risk-adjusted TCO and ROI
### 16.1 Three-year TCO ledger (USD, risk-adjusted)
| Route | Sandbox Compute & Session Pool | Identity, Proxy & Egress Security | Platform & Bot Maintenance Ops | Credential Leak & Lateral Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $6.900M | $4.300M | $4.800M | $4.000M | **$20.000M (1.00x)** |
| Route B (Browserbase SaaS) | $12.600M | $6.400M | $5.800M | $9.200M | **$34.000M (1.70x)** |
| Route C (Persistent VDI Farm) | $15.200M | $5.100M | $11.300M | $6.400M | **$38.000M (1.90x)** |
| Route D (Shared RDP Jumpbox Anti-Pattern) | $4.100M | $2.200M | $9.700M | $36.000M | **$52.000M (2.60x)** |

### 16.2 Savings, thresholds, and rollout guidance
Route A uses `ACA Dynamic Sessions` to maintain session isolation and control posture while reducing downstream incident drag. Relative to Route B, Route A saves `$14.000M / 41.2%`; relative to Route C, it saves `$18.000M / 47.4%`; relative to Route D, it saves `$32.000M / 61.5%`.
When production reaches `>= 180K` daily browser sessions and sustained coverage of `>= 40` internal portals, enforce isolation, brokered credential, FQDN egress, and recording controls as mandatory release gates. Past that threshold, `ACA Dynamic Sessions` operating elasticity generally returns more value than it costs.

## 17. Good fit versus not-for guidance
Good fit: regulated enterprises with high-volume authenticated browser automation, strict session isolation requirements, replayable audit obligations, and bounded egress mandates. Also suited for platform teams that need unified governance across many business units.
Not for: one-off prototypes with no long-term operations, teams unwilling to maintain evidence and hygiene cadence, or environments expecting enterprise continuity while keeping shared privileged jump hosts.

## 18. Five-step execution checklist
Step 1: ratify isolation and identity boundaries with signed accountability. Step 2: deploy `ACA Dynamic Sessions` pools and standardized `Playwright` images. Step 3: enforce `Key Vault` token brokering and `Azure Firewall` FQDN allowlists.
Step 4: operationalize DOM defense, cookie teardown validation, and WORM recording with replay checks. Step 5: run monthly governance boards to balance risk, cost, and delivery throughput.
