# Enterprise Dual-CRM Agent Integration Selection FAQ (Dynamics 365 + Salesforce MCP Gateway) (#627)

## 1. Scenario definition and executive conclusion
This guide addresses global B2B and financial enterprises that must operate both `Dynamics 365`/`Dataverse` and `Salesforce` after mergers, serving `>= 42,000` sellers and service representatives while executing `>= 320K` bidirectional CRM tool calls per day. Workloads include `Opportunity`, `Quote`, `Case`, and entitlement mutations with strict interactive read-triage SLA of `P95 <= 650ms`.
The dominant architecture risk is not API connectivity; it is governance consistency under scale. Without a unified control plane, OBO identity propagation, field-level security parity, idempotent retries, and governor-limit protection diverge across tool chains. That divergence quickly causes duplicate mutations, authorization drift, and avoidable `REQUEST_LIMIT_EXCEEDED` incidents during peak cycles.
Route A consolidates `APIM`, OBO token exchange, `Event Grid`, and `Service Bus` idempotent outbox controls into one operational contract. The design makes identity correctness and transactional consistency release-time gates rather than post-incident detective controls.

## 2. Four-route topology
```mermaid
flowchart LR
    Agent[Sales and Service Agents] --> APIM[APIM MCP Gateway]
    APIM --> OBO[Entra OAuth OBO Token Exchange]
    OBO --> DV[Dataverse Tools]
    OBO --> SF[Salesforce Tools]
    DV --> EG[Event Grid Domain Events]
    SF --> EG
    APIM --> SB[Service Bus Idempotent Outbox]
    SB --> Workers[Mutation Workers with Circuit Breaker]
    Workers --> DV
    Workers --> SF
    APIM --> Audit[Unified Trace and FLS Audit]

```

Route A standardizes dual-CRM execution semantics and gives platform, security, and business teams one shared governance surface.
Route B can accelerate single-cloud delivery but cannot natively enforce unified controls across `Dynamics 365` and `Dataverse`.
Route C enables bespoke flexibility yet accumulates schema-drift and OAuth-refresh operations debt.
Route D trades short-term speed for long-term outage and compliance risk.

## 3. Route decomposition and trade-offs
### 3.1 Route A (Recommended): Unified Azure CRM MCP gateway plane
Route A places `APIM` in front of all CRM tools so request contracts, policy checks, and telemetry schemas are normalized before execution. Entra OBO exchange preserves caller identity and allows row-level and field-level authorization parity across `Dataverse` and `Salesforce`.
Mutations are committed through `Service Bus` outbox semantics, where idempotency keys, dedup windows, and retry budgets are centrally enforced. `Event Grid` then distributes consistent change events to downstream analytics, process automation, and compliance consumers without polling fan-out.

### 3.2 Route B: Native CRM silo with Agentforce
Route B focuses on `Agentforce` and adjacent ecosystem services, often improving time-to-demo for organizations prioritizing one CRM domain. The limitation appears when teams need one governance language across `Dynamics 365` and `Dataverse` as well.
At scale, separate control planes for identity, quotas, and audit evidence force expensive coordination overhead. Engineering effort shifts from feature delivery to policy reconciliation.

### 3.3 Route C: Custom BFF and polling synchronization middleware
Route C provides maximum code-level freedom and can patch niche object mappings quickly. However, that freedom creates persistent operational burden as object models evolve and OAuth token lifecycles diverge.
As volume rises, polling windows, retry loops, and manual schema adapters become major latency and reliability bottlenecks, especially in globally distributed sales organizations.

### 3.4 Route D (Anti-pattern): Shared-admin direct REST with unthrottled webhooks
Route D uses privileged integration users and direct REST scripts with broad retry behavior. It appears fast during early setup, but bypasses OBO semantics and field-level controls.
Under burst traffic, unthrottled retries can duplicate opportunities and quotes, exhaust governor budgets, and create reconciliation backlogs that degrade frontline productivity.

## 4. Selection decision tree
```mermaid
flowchart TD
    Start[Need enterprise dual-CRM agent integration] --> A{Daily bidirectional calls >= 320K?}
    A -->|Yes| B{Active CRM seats >= 42000?}
    A -->|No| C{Only isolated pilot and no strict FLS governance?}
    B -->|Yes| D{Need P95 <= 650ms and OBO row FLS parity?}
    B -->|No| E[Route C]
    C -->|Yes| F[Route C]
    C -->|No| G[Route B]
    D -->|Yes| H[Route A]
    D -->|No| E

```

If dual-CRM call volume and seat count exceed enterprise thresholds, Route A should be selected with mandatory OBO, FLS, idempotency, and governor gates.
Route C can be used as a temporary bridge only when explicit migration deadlines and exit criteria are documented.
Route B is viable for single-CRM concentration, not for unified dual-CRM governance.
Route D should be explicitly denied for production expansion.

## 5. Twelve-dimension capability matrix
| Dimension | Route A (Recommended) | Route B | Route C | Route D (Anti-pattern) |
|---|---|---|---|---|
| 1 Cross-CRM contract consistency | `APIM` normalizes `Dataverse` and `Salesforce` tool contracts with deterministic policy hooks | Strong inside one ecosystem but weak for dual-plane governance | Fully customizable but expensive to keep version-consistent | Contract drift is unmanaged and script-dependent |
| 2 OBO and FLS parity | OBO propagation keeps row/FLS semantics aligned across both CRM systems | Identity chain is coherent in one cloud but incomplete cross-platform | Identity stitching is bespoke and fragile under change | Shared admin credentials bypass row/FLS controls |
| 3 Idempotent transaction integrity | `Service Bus` outbox enforces dedup and retry discipline on mutation paths | Partial controls exist but cross-platform boundaries are uneven | Retry safety depends on custom logic and manual audits | Duplicate writes are common during retry storms |
| 4 Governor-limit resilience | Gateway-level throttling and circuit breaks protect API budgets per tenant and operation | Native controls help locally but not in full dual-CRM scope | Polling and fan-out jobs can unintentionally amplify API pressure | No deterministic throttling; outages are frequent |
| 5 Event-driven change propagation | `Event Grid` delivers standardized mutation events with low coupling | Eventing exists but inter-platform mapping remains manual | Event semantics are fragmented across services | Webhook sprawl causes inconsistent propagation |
| 6 Interactive latency control | Unified gateway and local dedup paths help maintain `P95 <= 650ms` | Single-domain optimization may not hold for dual writes | Middleware depth raises tail-latency volatility | Retry cascades destabilize latency quickly |
| 7 Day-2 operating complexity | Higher design rigor early, lower governance entropy later | Managed convenience plus long-term cross-platform friction | Highest sustained maintenance burden from bespoke adapters | Superficially simple but hardest to recover safely |
| 8 Audit evidence quality | Identity, authorization, dedup, and write outcomes are traceable end-to-end | Evidence is rich inside one domain but fragmented overall | Evidence exists but normalization overhead is high | Forensic attribution is unreliable |
| 9 Schema-drift tolerance | Gateway abstraction isolates downstream schema evolution | Tolerance is bounded by vendor-specific tooling | Drift remediation is continuous manual engineering | Drift often causes production-impacting failures |
| 10 Release-gate automation | OBO/FLS/limit/idempotency gates can block unsafe releases automatically | Gate quality depends on silo scope | Rules are spread across scripts and jobs | Gates are inconsistent or absent |
| 11 FinOps chargeback fidelity | Unified telemetry enables tenant and workload-level cost attribution | Chargeback across split ecosystems is difficult | Attribution requires extensive custom instrumentation | Spend spikes are hard to explain and control |
| 12 Three-year risk-adjusted total cost | Route A three-year total is $18.000M with strongest protection against leaks and limit outages | Route B three-year total is $30.000M due to silo and credit overheads | Route C three-year total is $36.000M due to integration engineering drag | Route D three-year total is $45.000M due to outages and data integrity incidents |

## 6. Fit boundaries and anti-pattern warnings
Route A is the best fit for enterprises requiring unified governance across dual CRM estates, strict delegated identity enforcement, and deterministic mutation safety.
Route B is suitable where one CRM domain dominates and cross-platform parity is not a primary objective.
Route C can support interim transitions but should not become permanent architecture without clear decommission milestones.
Route D should be treated as high-risk debt and actively retired.
A practical review model should include three hard scores: identity parity, transactional integrity, and governor resilience. Production expansion should require all three scores to pass.

## 7. Five-step rollout and ownership model
Step one catalogs dual-CRM tool contracts and marks OBO/FLS policy requirements by operation. Step two deploys `APIM` policy enforcement and validates delegated identity propagation. Step three implements `Service Bus` idempotent outbox semantics and dedup controls. Step four introduces `Event Grid` event domains and downstream subscription governance. Step five runs weekly latency, limit, and consistency optimization cycles.
Platform engineering should own gateway and messaging controls, business integration teams should own object mapping quality, and security/compliance should own authorization evidence and exception governance.

## 8. Architect Q and A (Q1-A6)
**Q1: Why does a dual-CRM enterprise need a unified MCP gateway instead of direct API wiring?**
**A1: At `>= 320K` daily bidirectional calls, direct wiring fragments policy enforcement across connectors and scripts. A unified gateway enforces OBO identity validation, operation-scoped throttles, and consistent contract metadata at ingress, so every `Dataverse` and `Salesforce` call carries auditable context before execution. It also simplifies rollback because policy changes are centralized instead of scattered across middleware jobs.**

**Q2: What is the practical governance benefit of combining OBO and FLS checks in one decision path?**
**A2: Combining OBO and FLS in one decision path prevents identity-authorization drift where a user is authenticated but over-privileged for specific fields. The gateway can emit normalized deny codes and policy references, allowing sales ops, compliance, and engineering to review one canonical reason record instead of reconciling multiple logs from disconnected systems. This materially shortens incident triage and audit preparation cycles.**

**Q3: Why is `Service Bus` outbox idempotency superior to naive retry loops for quote and case mutations?**
**A3: Outbox idempotency binds mutation intent and delivery state under deterministic dedup keys, so network retries cannot multiply side effects. Naive loops often replay the same `Opportunity` or `Quote` patch with slight timing offsets, creating semantic duplicates that require costly reconciliation. With governed outbox retry windows, teams distinguish business retrials from integration faults and can automate correction paths safely.**

**Q4: How does `Event Grid` improve dual-CRM reliability beyond basic webhook fan-out?**
**A4: `Event Grid` gives typed event contracts, subscriber isolation, and replay-friendly routing for downstream processors. That means a downstream failure in analytics or enrichment does not force synchronous CRM mutation retries. It decouples mutation commit from non-critical consumers and reduces blast radius during partial outages, while keeping timeline ordering and traceability visible to operations and governance teams.**

**Q5: What controls most effectively prevent `REQUEST_LIMIT_EXCEEDED` from degrading frontline seller workflows?**
**A5: Use operation-tiered budgets, tenant-level quotas, and governor-headroom alerts enforced at the gateway, then route low-priority writes into delayed queues when pressure rises. Combine this with circuit breakers that preserve high-priority read and service-triage paths. Without staged throttling and outbox backpressure, background sync jobs can starve interactive paths and violate `P95 <= 650ms` commitments.**

**Q6: How should leadership interpret the three-year route economics?**
**A6: Route A totals $18.000M (1.00x), Route B totals $30.000M (1.67x), Route C totals $36.000M (2.00x), and Route D totals $45.000M (2.50x). Route A saves $12.000M / 40.0% versus Route B, $18.000M / 50.0% versus Route C, and $27.000M / 60.0% versus Route D, while materially lowering identity-drift and governor-outage exposure.**

## 9. Deterministic CRM MCP Gate Script
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List, Set


@dataclass(frozen=True)
class CrmToolCall:
    call_id: str
    crm: str
    operation: str
    obo_subject: str
    fls_allowed: bool
    latency_ms: int
    api_units: int
    idempotency_key: str


def dedup_hits(calls: List[CrmToolCall]) -> int:
    seen: Set[str] = set()
    dup = 0
    for c in calls:
        if c.idempotency_key in seen:
            dup += 1
        else:
            seen.add(c.idempotency_key)
    return dup


def p95_latency(calls: List[CrmToolCall]) -> int:
    ordered = sorted(c.latency_ms for c in calls)
    if not ordered:
        return 0
    idx = int((len(ordered) - 1) * 0.95)
    return ordered[idx]


def governor_budget_ok(calls: List[CrmToolCall], max_units: int) -> bool:
    return sum(c.api_units for c in calls) <= max_units


def fls_gate_ok(calls: List[CrmToolCall]) -> bool:
    return all(c.fls_allowed for c in calls)


def release_gate(calls: List[CrmToolCall], max_units: int) -> Dict[str, object]:
    dedup = dedup_hits(calls)
    p95 = p95_latency(calls)
    gov_ok = governor_budget_ok(calls, max_units)
    fls_ok = fls_gate_ok(calls)
    blocked = (p95 > 650) or (not gov_ok) or (not fls_ok)
    return {
        "p95_latency_ms": p95,
        "governor_budget_ok": gov_ok,
        "fls_gate_ok": fls_ok,
        "dedup_hits": dedup,
        "release_blocked": blocked,
    }


def _self_test() -> None:
    healthy = [
        CrmToolCall("c1", "Dataverse", "OpportunityRead", "u1", True, 440, 8, "k-001"),
        CrmToolCall("c2", "Salesforce", "QuotePatch", "u1", True, 520, 12, "k-002"),
        CrmToolCall("c3", "Dataverse", "CaseRead", "u2", True, 610, 6, "k-003"),
        CrmToolCall("c4", "Salesforce", "CaseRead", "u2", True, 590, 9, "k-004"),
    ]
    ok = release_gate(healthy, max_units=120)
    assert ok["release_blocked"] is False
    assert ok["p95_latency_ms"] <= 650

    risky = healthy + [
        CrmToolCall("c5", "Salesforce", "QuotePatch", "u3", False, 880, 140, "k-003")
    ]
    bad = release_gate(risky, max_units=120)
    assert bad["release_blocked"] is True
    assert bad["governor_budget_ok"] is False
    assert bad["fls_gate_ok"] is False


if __name__ == "__main__":
    _self_test()
    print("CRM_DYNAMICS_SALESFORCE_MCP_GATEWAY_PASS")

```

## 10. Secretless Bicep Reference
```bicep
param namePrefix string = 'crm627'
param location string = resourceGroup().location
param apimName string = 'enterprise-apim'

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

resource serviceBus 'Microsoft.ServiceBus/namespaces@2024-01-01' = {
  name: '${namePrefix}-sb'
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
  }
  properties: {
    publicNetworkAccess: 'Disabled'
    disableLocalAuth: true
    minimumTlsVersion: '1.2'
  }
}

resource eventGridTopic 'Microsoft.EventGrid/topics@2023-06-01-preview' = {
  name: '${namePrefix}-eg'
  location: location
  properties: {
    inputSchema: 'EventGridSchema'
    publicNetworkAccess: 'Disabled'
  }
}

resource apim 'Microsoft.ApiManagement/service@2023-05-01-preview' existing = {
  name: apimName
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

output appInsightsConnectionString string = appInsights.properties.ConnectionString
output sampleAppSetting array = [
  {
    name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
    value: appInsights.properties.ConnectionString
  }
]
output serviceBusNamespace string = serviceBus.name
output eventGridTopicName string = eventGridTopic.name
output apimResourceId string = apim.id

```

## 11. KQL Correlation Query
```kql
let dv = DataverseMcpToolTelemetry
| where TimeGenerated > ago(24h)
| summarize dv_calls = count(), dv_p95_ms = percentile(LatencyMs, 95), dv_fls_deny = countif(FlsDecision == "Deny"), dv_dedup = countif(IdempotencyDedupHit == true), dv_units = sum(ApiUnits) by bin(TimeGenerated, 30m), BusinessUnit;
let sf = SalesforceMcpToolTelemetry
| where TimeGenerated > ago(24h)
| summarize sf_calls = count(), sf_p95_ms = percentile(LatencyMs, 95), sf_fls_deny = countif(FlsDecision == "Deny"), sf_dedup = countif(IdempotencyDedupHit == true), sf_units = sum(ApiUnits), sf_headroom = avg(GovernorLimitHeadroomPct) by bin(TimeGenerated, 30m), BusinessUnit;
let outbox = CrmMutationOutbox
| where TimeGenerated > ago(24h)
| summarize pending = countif(Status == "Pending"), retries = countif(RetryCount > 0) by bin(TimeGenerated, 30m), BusinessUnit;
dv
| join kind=inner sf on TimeGenerated, BusinessUnit
| join kind=leftouter outbox on TimeGenerated, BusinessUnit
| extend combined_calls = dv_calls + sf_calls, combined_units = dv_units + sf_units, combined_deny = dv_fls_deny + sf_fls_deny, combined_dedup = dv_dedup + sf_dedup
| summarize p95_dual_crm_ms = percentile(max_of(dv_p95_ms, sf_p95_ms), 95), avg_governor_headroom = avg(sf_headroom), total_calls = sum(combined_calls), total_units = sum(combined_units), total_fls_deny = sum(combined_deny), total_dedup_hits = sum(combined_dedup), total_outbox_retries = sum(retries) by BusinessUnit
| order by p95_dual_crm_ms desc

```

## 12. Platform operating model and cadence
```mermaid
flowchart LR
    Intake[Contract and Schema Intake] --> Identity[OBO and FLS Policy Validation]
    Identity --> Outbox[Service Bus Idempotent Outbox]
    Outbox --> Observe[Latency and Governor Headroom Analytics]
    Observe --> Audit[Dataverse and Salesforce Audit Review]
    Audit --> Tune[Weekly FinOps and Reliability Tuning]

```

Operate daily runtime checks, weekly governance optimization, and monthly audit sampling on one shared dashboard. Metrics for latency, dedup hits, FLS denies, governor headroom, and queue backlog should be interpreted together, not in isolated tools.
Every contract or policy change should include impact analysis, rollback criteria, and denial-sample verification before full rollout.

## 13. Compliance, audit, and forensic chain design
Dual-CRM compliance risk often comes from semantic mismatch, not missing controls. Map subject identity, field policy, and deny reasons into versioned records so both `Dataverse` and `Salesforce` decisions can be reconciled deterministically.
Forensic chains should include request intent, OBO identity map, FLS decision payload, idempotency verdict, and final write outcome. Missing any segment weakens regulatory defensibility.
Introduce a permissions-drift radar that continuously compares role-field visibility parity across both CRM systems and escalates threshold breaches for human approval.
Move critical audit checks from quarterly-only cadence to weekly targeted sampling so policy regressions are caught before business impact compounds.

## 14. Performance, availability, and resilience metrics
A robust metric stack should cover ingress volume, identity failures, dedup effectiveness, queue pressure, latency percentiles, and business outcome integrity. All layers need aligned tags and windows to support credible root-cause analysis.
Resilience drills should simulate compound failures such as simultaneous schema updates, governor pressure spikes, token refresh degradation, and queue retries.
Alerting should use multi-window burn-rate logic to distinguish sudden incidents from persistent degradation and structural drift.

## 15. Milestones and migration pacing
Use `0-30`, `31-90`, and `91-180` day phases. Phase one establishes contracts and delegated identity controls. Phase two migrates core mutation flows with idempotent outbox coverage. Phase three scales globally with FinOps stabilization and reliability hardening.
Each phase needs explicit pass gates for `P95 <= 650ms`, explainable FLS denies, duplicate mutation containment, and governor-limit safety margin.
Adopt shadow-write and consistency-compare patterns during migration to preserve rollback options and avoid silent data divergence.
Document cross-role incident playbooks so business, platform, and security teams execute coordinated recovery under stress.

## 16. Three-year risk-adjusted TCO and ROI
### 16.1 Three-year risk-adjusted TCO ledger (USD)
| Route | Gateway, Messaging & Connector Runtime | Identity OBO & FLS Policy Controls | Schema Drift & Integration Engineering Ops | API Governor Outage & Data Leak Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $5.400M | $3.600M | $4.800M | $4.200M | **$18.000M (1.00x)** |
| Route B (Salesforce Agentforce Silo) | $14.200M | $4.100M | $5.300M | $6.400M | **$30.000M (1.67x)** |
| Route C (Custom BFF & Polling Middleware) | $7.800M | $3.900M | $14.700M | $9.600M | **$36.000M (2.00x)** |
| Route D (Shared-Admin Direct REST Anti-Pattern) | $3.200M | $1.500M | $8.300M | $32.000M | **$45.000M (2.50x)** |

### 16.2 Savings, inflection thresholds, and deployment guidance
Route A unifies `APIM` entry governance, delegated identity enforcement, `Service Bus` idempotent outbox execution, and `Event Grid` event distribution to reduce dual-CRM integration entropy. It saves `$12.000M / 40.0%` versus Route B, `$18.000M / 50.0%` versus Route C, and `$27.000M / 60.0%` versus Route D.
When operations exceed `>= 320K` bidirectional CRM tool calls per day, `>= 42,000` active CRM seats, and a committed `P95 <= 650ms` interactive SLA, `Dataverse` and `Salesforce` OBO/FLS deny rates, idempotency hit rates, governor headroom, and retry backlog thresholds must become hard release gates.

## 17. Good-fit and not-for boundaries
Good-fit scenarios include enterprises running dual CRM estates with strict delegated-access controls, high mutation integrity requirements, and explainable FinOps governance.
Not-for scenarios include one-off prototypes, teams without governance ownership, and environments unwilling to enforce idempotency plus throttling gates.
A quarterly architecture council spanning platform, sales operations, security, and finance should approve scaling decisions against shared metrics.

## 18. Five-step execution checklist
Step one freezes dual-CRM contract and permission maps. Step two deploys `APIM` and OBO policy enforcement with field-level validation. Step three enables `Service Bus` outbox idempotency and retry governance. Step four activates `Event Grid` event domains and traceable audit projections. Step five runs weekly SLA, limit, and consistency retrospectives to continuously tighten reliability and cost posture.
To prevent long-term drift, every policy change should be versioned with rationale, impact scope, rollback plan, verification evidence, and accountable owner sign-off.
