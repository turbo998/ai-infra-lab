# Enterprise industrial historian `AVEVA PI` plus `OPC UA` and shift-log diagnostic RAG selection FAQ: `Azure IoT Operations` + `Microsoft Fabric Eventhouse` + `AI Search` + `Microsoft Foundry` (recommended) vs `Cognite`/`Seeq` vs self-hosted time-series stack vs raw CSV anti-pattern

## 1. Executive summary: transform industrial signal floods from prompt burden into a governed data plane
In refining and battery manufacturing operations, root-cause speed depends on reliable correlation between high-frequency telemetry and operator narrative logs.  
When an enterprise runs `450,000` active `AVEVA PI` tags, `320,000` `OPC UA` streams, and `85,000` shift handoff records, injecting raw floating-point arrays into model context creates simultaneous latency, cost, and consistency failures.  
The recommended Route A uses `Azure IoT Operations` for edge collection and DMZ resilience, `Microsoft Fabric Eventhouse` for downsampling and anomaly decomposition, `AI Search` for governed evidence retrieval, and `Microsoft Foundry` for parameterized read-only diagnostic tooling.

This route succeeds because it enforces four explicit contracts instead of relying on larger prompts:  
1. collection and buffering layers protect ingress reliability without semantic overreach.  
2. time-series compute layers emit aligned window metrics rather than unbounded waveform payloads.  
3. retrieval layers return asset-scoped evidence slices with policy filtering.  
4. diagnostic layers synthesize conclusions without writing back into process control paths.

## 2. Scenario definition and hard constraints: one architecture for two heavy industries
Scenario one is a global refining and petrochemical network with `18` process units, `1,200` operators and reliability engineers, and `1 Hz` to `10 Hz` tag rates where surge and flooding triage must stay below `25s` at `P95`.  
Scenario two is a gigafactory battery environment with `320,000` `OPC UA` streams and cross-shift defect investigation against handoff text, maintenance notes, and quality records.  
Both scenarios share four non-negotiable constraints:
- asset scope enforcement must reach unit, line, and shift boundaries.  
- telemetry and text evidence must align on deterministic event windows.  
- engineering unit conversion must remain replayable and auditable, including `psig->bar` and `degF->degC`.  
- historian archive RPC resources must be protected during alarm floods.

## 3. Four-route architecture decomposition: explicit boundaries across collection, compute, retrieval, and diagnosis
```mermaid
flowchart TD
    PlantEdge[PlantEdgeOPCUA] --> IoTOpsBroker[AzureIoTOperationsBroker]
    PIStream[AVEVAPIAdapter] --> IoTOpsBroker
    IoTOpsBroker --> EventHubIngress[EventHubIngress]
    EventHubIngress --> EventhouseCompute[FabricEventhouseKQL]
    EventhouseCompute --> SearchGrounding[AISearchGrounding]
    ShiftLogRepo[ShiftLogRepository] --> SearchGrounding
    SearchGrounding --> FoundryAgent[MicrosoftFoundryAgent]
    FoundryAgent --> OperatorDesk[OperatorDecisionDesk]
```

### 3.1 Route A (recommended): `Azure IoT Operations` + `Eventhouse` + `AI Search` + `Microsoft Foundry`
Route A delivers governed diagnostics by forcing layer-specific accountability.  
`Azure IoT Operations` handles resilient `OPC UA` collection and store-and-forward behavior at the Purdue `L3.5` boundary, `Eventhouse` standardizes windows and anomaly scores, `AI Search` enforces hybrid retrieval with semantic ranking and asset filters, and `Microsoft Foundry` agents execute read-only parameterized `KQL` actions.  
The model receives compact metric summaries plus curated evidence, not uncontrolled waveform dumps.

### 3.2 Route B: external industrial DataOps SaaS (`Cognite` / `Seeq`)
Route B offers mature industrial templates and rapid pilot speed.  
However, dual-plane governance, data replication egress, and subscription coupling often increase long-run TCO when enterprises must retain strict IT/OT sovereignty and unified audit posture.  
Identity and policy controls can become fragmented across organizational boundaries.

### 3.3 Route C: self-hosted `InfluxDB` / `TimescaleDB` + `Qdrant` on AKS
Route C provides maximum customization but introduces sustained day-two operations burden.  
Teams must continuously tune high-cardinality compaction, timestamp consistency, replay order, and reconnect state across DMZ boundaries.  
Without disciplined guardrails, alarm storms can convert into cascading queue and query instability.

### 3.4 Route D (anti-pattern): synchronous direct historian reads plus raw `CSV` waveform prompt stuffing
Route D usually appears fast to start but fails under production stress.  
Sending `10,000+` samples per request inflates context noise, increases unit conversion errors, and destabilizes response consistency.  
Direct scan bursts against historian RPC pools also compete with real control-room diagnostics at exactly the wrong moment.

## 4. Decision tree: protect live systems first, then optimize diagnostic intelligence
```mermaid
flowchart TD
    NeedHist{Need historian plus shift log diagnosis?} -->|Yes| NeedDmz{Need Purdue L35 isolation?}
    NeedHist -->|No| UseLight[Use simpler analytics path]
    NeedDmz -->|Yes| NeedWindow{Need deterministic window KQL?}
    NeedDmz -->|No| RiskEdge[Recheck OT governance]
    NeedWindow -->|Yes| NeedScope{Need AssetHierarchyPath scope filter?}
    NeedWindow -->|No| FixModel[Fix metric contract first]
    NeedScope -->|Yes| PickA[Choose RouteA]
    NeedScope -->|No| PilotB[Limited RouteB pilot]
```

A practical release sequence should stay deterministic and auditable:  
1. first validate OT boundary controls and historian protection thresholds.  
2. then validate `Eventhouse` metric contracts, unit contracts, and retrieval scope contracts.  
3. finally validate that the diagnostic agent consumes window summaries and evidence slices only.

## 5. Twelve-dimension governance matrix (including three-year risk-adjusted TCO)
| Dimension | Route A (recommended) | Route B | Route C | Route D |
|---|---|---|---|---|
| 1 Isolation and collection resilience | `Azure IoT Operations` sustains DMZ-safe ingest with ordered replay under link churn | External platform ingest works but cross-domain boundary alignment is operationally heavier | Self-hosted ingest can work but reconnect and ordering logic is expensive to maintain | Direct synchronous historian pressure amplifies thread contention during alarm floods |
| 2 Deterministic time-window analytics | `Eventhouse` native `KQL` windows and anomaly decomposition remain versionable and reviewable | Rich SaaS analytics exist but cross-platform formula parity verification is costly | Custom analytics are flexible but drift risk across engines remains persistent | Flat CSV prompt packing has no deterministic window contract |
| 3 Unit normalization integrity | `psig->bar` and `degF->degC` conversions are versioned with replay evidence | Conversion support exists but evidence paths are split across planes | Conversion logic is possible but consistency depends on engineering discipline | Inline model arithmetic lacks deterministic replay guarantees |
| 4 Evidence retrieval fidelity | `AI Search` hybrid retrieval plus semantic ranking and asset scoping improve precision | Retrieval quality can be strong but identity and evidence controls are split | Self-hosted retrieval is flexible yet index governance is labor-intensive | Raw waveform context crowds out high-value textual evidence |
| 5 Latency stability | Window summaries constrain prompt size and keep `P95` latency predictable | Cross-plane dependencies increase tail variability at peak | Compaction and query contention can destabilize tails | Large raw payload prompts create severe latency and spend spikes |
| 6 Historian protection effectiveness | Parameterized read-only queries constrain fan-out and protect archive RPC pools | Protection is available but local policy coupling can be complex | Teams must build and tune throttling and fallback manually | Unbounded scans directly degrade historian service quality |
| 7 Operations complexity | Layer ownership is clear and repeatable across plants | Vendor split increases policy and runbook complexity | Sustained SRE burden across storage, indexing, and replay pipelines | Initial simplicity turns into chronic incident response overhead |
| 8 Security and audit evidence | End-to-end evidence exists across ingest, compute, retrieval, and diagnosis | Compliance controls exist but cross-plane audit stitching is expensive | Auditing is possible yet quality depends on custom implementation rigor | Evidence quality is fragmented and weak for regulated review |
| 9 Multi-site rollout efficiency | Template reuse enables faster plant-to-plant adoption cycles | Mature templates help pilots but licensing coupling slows fleet expansion | Expansion requires repeated engineering effort per site | Manual CSV workflows do not scale across operations footprints |
| 10 Cost predictability | Layered budgets keep compute, retrieval, and model spend controllable | Subscription and replication coupling increase long-run uncertainty | Infrastructure plus staffing cost curves rise with complexity | Historian overload and token bloat create highly volatile spend |
| 11 Fault isolation and recovery | Layered isolation limits blast radius and accelerates guided replay recovery | Multi-plane dependencies extend root-cause and restoration cycles | Recovery often depends on specialized maintainers and tribal knowledge | Failures propagate across layers with little deterministic containment |
| 12 Three-year risk-adjusted TCO | `$12.500M`, balancing ingest governance, compute governance, retrieval governance, and diagnosis governance | `$20.000M`, with replication and subscription coupling as major long-run drivers | `$22.500M`, combining high operations effort with architecture complexity burden | `$31.250M`, combining historian risk exposure and runaway prompt-token consumption |

## 6. Fit boundaries and anti-pattern warnings: where to standardize and where to limit pilots
Route A should be the default for enterprises requiring cross-plant governance, strict asset scoping, and stable alarm-period diagnostics.  
Route B can remain useful for constrained pilots when template speed is critical and contractual boundaries are explicit.  
Route C should be chosen only by organizations with strong long-term time-series platform teams and budget discipline. Route D should not be approved for production.

Three policy red lines should be enforced in release governance:
- never inject unsampled high-frequency arrays directly into model context.  
- never allow unbounded synchronous historian scans during alarm windows.  
- never bypass asset-scope filtering before diagnostic evidence is rendered.

## 7. Five-step rollout route: executable blueprint from OT ingest to closed-loop diagnostics
Step one: define asset hierarchy and tag families, including sampling cadence and retention objectives.  
Step two: deploy `Azure IoT Operations` collection and replay controls, validating ordering and reconnect behavior.  
Step three: standardize `Eventhouse` query templates for downsampling, anomaly decomposition, unit normalization, and event-window alignment.  
Step four: index shift logs and manuals in `AI Search` with strict `AssetHierarchyPath` filters and recall checks.  
Step five: assemble `Microsoft Foundry` diagnostic agents that can call only parameterized read-only tools.

Each step should include admission thresholds, rollback thresholds, and evidence thresholds so delivery speed never exceeds governance readiness.  
Process engineers and platform engineers should co-own approval gates to preserve semantic correctness of diagnostics.  
For multi-plant expansion, release by regional wave and promote templates only after stable local telemetry behavior is proven.

## 8. Architect Q&A (Q1-A6): practical decisions for historian plus shift-log diagnostics
**Q1:** With `450,000` tags and `1,200` operators, why should teams avoid bulk waveform prompt stuffing from `PI` archives?  
**A1:** Raw arrays consume extreme token volume while adding weak semantic signal for causal diagnosis. Deterministic `Eventhouse` windows provide stronger features such as trend slope, anomaly score, and threshold deviation, while preserving historian RPC headroom during peak alarms. This approach improves explainability and keeps response latency controllable under real operations load.

**Q2:** What is the most critical contribution of `Azure IoT Operations` in this architecture?  
**A2:** The core contribution is resilient edge collection with ordered replay under unstable plant-network conditions. During maintenance windows, gateway restarts, or transient DMZ disruptions, it preserves event sequence integrity and prevents synthetic anomalies caused by data gaps. Night operations teams gain a trustworthy timeline instead of post-hoc manual reconstruction.

**Q3:** Why place `AI Search` between logs/manuals and the model instead of concatenating all text directly?  
**A3:** `AI Search` provides hybrid retrieval, semantic reranking, and explicit `AssetHierarchyPath` filtering before model invocation. This sharply reduces irrelevant context, limits cross-asset contamination, and preserves evidence traceability. Auditors can then map each conclusion to specific indexed artifacts and query versions.

**Q4:** When can Route B with `Cognite` and `Seeq` still be justified?  
**A4:** Route B is reasonable for bounded pilots when enterprises need rapid template onboarding and lack immediate internal time-series platform depth. The decision must still include an explicit exit strategy, policy harmonization plan, and long-run replication cost model. Without those controls, pilot convenience often converts into durable platform lock-in.

**Q5:** How should teams verify that unit conversion and window aggregation are not introducing hidden engineering bias?  
**A5:** Maintain a regression gold set spanning `psig`, `bar`, `degF`, and `degC` with known expected outputs across multiple window widths. Every template revision should record boundary conditions, thresholds, and maximum tolerated conversion drift. If drift exceeds `0.02`, the pipeline should auto-downgrade to observation mode and require human review.

**Q6:** If triage must remain below `25s` at `P95`, how do we balance speed and reliability?  
**A6:** Prioritize pre-grouped critical tags, staged query windows, and scope-filtered evidence retrieval so first-pass results arrive quickly with bounded uncertainty. Output should include metric provenance, evidence provenance, and confidence context in one operator view. This allows rapid action while preserving audit and recovery quality.

Suggested control thresholds can be governed with explicit numeric bands: `5`, `10`, `15`, `20`, `25`, `30`, `45`, `60`, `90`, `120`, `180`, `240`, `300`, `450`, `600`, and `900`.  
For each threshold band, teams should persist alarm counts, callback delay, false-positive rate, remediation duration, and shift-level context so tuning decisions remain evidence-based instead of anecdotal.  
If one unit exceeds `120` anomaly windows in `3` consecutive shifts, enforce protected mode with dual-operator confirmation and mandatory replay review before normal throughput is restored.  

Additional guidance one: persist each shift diagnosis, corrective action, and retrospective outcome into a shared evidence knowledge base for continuous learning.  
Additional guidance two: tier the `18` process units by criticality so the most sensitive units receive stricter query and concurrency budgets.  
Additional guidance three: standardize terminology across `85,000` handoff logs to reduce retrieval variance from synonym drift.  
Additional guidance four: enforce a cross-role retrospective format spanning process, equipment, automation, and platform accountability.  
Additional guidance five: tie quarterly cost reviews to reliability retrospectives so optimization decisions remain grounded in operational evidence.

## 9. Deterministic gate script: telemetry sampling, window analytics, and historian protection checks
```python
from dataclasses import dataclass
from typing import List


@dataclass(frozen=True)
class HistorianWindow:
    window_name: str
    tag_rate_per_second: int
    downsample_ratio: float
    eventhouse_query_p95_seconds: float
    unit_parity_delta: float
    archive_rpc_guard_triggered: bool


def evaluate(windows: List[HistorianWindow]) -> str:
    if not windows:
        raise ValueError("windows must not be empty")

    peak_tag_rate = max(w.tag_rate_per_second for w in windows)
    if peak_tag_rate > 4500000:
        raise AssertionError(f"tag rate overflow: {peak_tag_rate}")

    min_ratio = min(w.downsample_ratio for w in windows)
    if min_ratio < 8.0:
        raise AssertionError(f"downsample ratio too small: {min_ratio}")

    max_query = max(w.eventhouse_query_p95_seconds for w in windows)
    if max_query > 25.0:
        raise AssertionError(f"query p95 too high: {max_query}")

    max_unit_delta = max(w.unit_parity_delta for w in windows)
    if max_unit_delta > 0.02:
        raise AssertionError(f"unit conversion parity drift: {max_unit_delta}")

    if any(w.archive_rpc_guard_triggered for w in windows):
        raise AssertionError("historian archive rpc guard triggered")

    return "INDUSTRIAL_HISTORIAN_PI_EVENTHOUSE_RAG_GATE_PASS"


if __name__ == "__main__":
    sample = [
        HistorianWindow("normal_shift", 2900000, 12.0, 8.4, 0.004, False),
        HistorianWindow("alarm_flood", 4100000, 10.0, 18.9, 0.007, False),
        HistorianWindow("maintenance_restart", 2500000, 14.0, 7.2, 0.003, False),
    ]
    token = evaluate(sample)
    print(token)
    print("peak_tag_rate=4100000, min_downsample=10.0, query_p95=18.9, unit_delta=0.007")
```

## 10. Production Bicep: industrial diagnostic control plane with private networking, RBAC, and observability
```bicep
targetScope = 'resourceGroup'

@description('Deployment prefix')
@minLength(5)
param prefix string = 'histai'

@description('Deployment location')
param location string = resourceGroup().location

@description('Subnet resource ID for private endpoints')
param privateEndpointSubnetId string

var logName = '${prefix}log'
var appiName = '${prefix}appi'
var identityName = '${prefix}id'
var planName = '${prefix}plan'
var appName = '${prefix}app'
var eventHubNsName = '${prefix}ehns'
var eventHubName = '${prefix}ingest'
var searchName = '${prefix}srch'
var kvName = '${prefix}kv'

resource workspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: logName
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

resource identity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: identityName
  location: location
}

resource appPlan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  sku: {
    name: 'P1v3'
    tier: 'PremiumV3'
    size: 'P1v3'
    capacity: 1
  }
  kind: 'linux'
  properties: {
    reserved: true
  }
}

resource webApp 'Microsoft.Web/sites@2023-12-01' = {
  name: appName
  location: location
  kind: 'app,linux'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${identity.id}': {}
    }
  }
  properties: {
    serverFarmId: appPlan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'DOTNETCORE|8.0'
      minTlsVersion: '1.2'
      ftpsState: 'Disabled'
      appSettings: [
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appInsights.properties.ConnectionString
        }
        {
          name: 'EVENTHUB_NAMESPACE'
          value: eventHubNsName
        }
      ]
    }
  }
}

resource eventHubNs 'Microsoft.EventHub/namespaces@2024-01-01' = {
  name: eventHubNsName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
    capacity: 2
  }
  properties: {
    publicNetworkAccess: 'Disabled'
    zoneRedundant: true
  }
}

resource eventHub 'Microsoft.EventHub/namespaces/eventhubs@2024-01-01' = {
  parent: eventHubNs
  name: eventHubName
  properties: {
    messageRetentionInDays: 3
    partitionCount: 8
    status: 'Active'
  }
}

resource search 'Microsoft.Search/searchServices@2023-11-01' = {
  name: searchName
  location: location
  sku: {
    name: 'standard'
  }
  properties: {
    publicNetworkAccess: 'disabled'
    replicaCount: 2
    partitionCount: 2
    hostingMode: 'default'
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    enabledForDeployment: false
    enabledForDiskEncryption: false
    enabledForTemplateDeployment: false
    softDeleteRetentionInDays: 90
  }
}

resource eventHubPe 'Microsoft.Network/privateEndpoints@2023-09-01' = {
  name: '${prefix}ehpe'
  location: location
  properties: {
    subnet: {
      id: privateEndpointSubnetId
    }
    privateLinkServiceConnections: [
      {
        name: 'eventhub-namespace-connection'
        properties: {
          privateLinkServiceId: eventHubNs.id
          groupIds: [
            'namespace'
          ]
        }
      }
    ]
  }
}

resource dataSenderRole 'Microsoft.Authorization/roleDefinitions@2022-04-01' existing = {
  scope: resourceGroup()
  name: '2b629674-e913-4c01-ae53-ef4638d8f975'
}

resource eventHubSenderAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, identity.id, eventHubNs.id, 'hist-sender-role')
  scope: eventHubNs
  properties: {
    principalId: identity.properties.principalId
    roleDefinitionId: dataSenderRole.id
    principalType: 'ServicePrincipal'
  }
}

output appIdentityPrincipalId string = identity.properties.principalId
output eventHubNamespaceResourceId string = eventHubNs.id
output eventHubName string = eventHub.name
output aiSearchServiceName string = search.name
output keyVaultUri string = keyVault.properties.vaultUri
```

## 11. Production KQL: anomaly-window and shift-log correlation query
```kql
let WindowStart = ago(2h);
let WindowEnd = now();
let TagsRaw = HistorianTelemetry
| where Timestamp between (WindowStart .. WindowEnd)
| where AssetId in ('CrackerA', 'DistillationB', 'CoaterLineC')
| summarize AvgValue = avg(Value), MaxValue = max(Value), SampleCount = count() by bin(Timestamp, 10s), AssetId, TagName, Unit;
let TagsNormalized = TagsRaw
| extend NormalizedValue = case(Unit == 'psig', (AvgValue + 1.01325) * 0.0689476, Unit == 'degF', (AvgValue - 32.0) * 0.5555556, AvgValue)
| summarize AvgNorm = avg(NormalizedValue), MaxNorm = max(NormalizedValue), Samples = sum(SampleCount) by bin(Timestamp, 30s), AssetId, TagName;
let AnomalySeries = TagsNormalized
| make-series Metric = avg(AvgNorm) on Timestamp from WindowStart to WindowEnd step 30s by AssetId, TagName
| extend (AnomalyFlags, AnomalyScore, Baseline) = series_decompose_anomalies(Metric, 2.2, -1, 'linefit')
| mv-expand Timestamp to typeof(datetime), Metric to typeof(real), AnomalyFlags to typeof(long), AnomalyScore to typeof(real), Baseline to typeof(real)
| where AnomalyFlags != 0;
let ShiftLog = ShiftHandoffLog
| where LogTime between (WindowStart .. WindowEnd)
| project ShiftId, OperatorId, AssetId, LogTime, LogSummary;
AnomalySeries
| join kind=leftouter ShiftLog on AssetId
| where LogTime between (Timestamp - 15m .. Timestamp + 15m) or isempty(LogTime)
| summarize Alerts = count(), PeakScore = max(AnomalyScore), LastMetric = arg_max(Timestamp, Metric), RelatedLogs = dcountif(ShiftId, isnotempty(ShiftId)) by AssetId, TagName
| order by PeakScore desc, Alerts desc
```

## 12. Critical SLO and capacity boundaries: protect diagnostic stability with data-plane budgets
```mermaid
flowchart TD
    SampleBudget[TagSamplingBudget] --> WindowBudget[WindowAggregationBudget]
    WindowBudget --> QueryBudget[EventhouseQueryBudget]
    QueryBudget --> RetrievalBudget[AISearchRetrievalBudget]
    RetrievalBudget --> TokenBudget[FoundryTokenBudget]
    TokenBudget --> SLOBoard[SLOAndCostBoard]
```

Use five explicit budget domains: sampling budget, window budget, query budget, retrieval budget, and token budget.  
In refining operations, alarm bursts should be tracked with rolling `5` minute windows that auto-tighten query concurrency when thresholds are crossed.  
In battery manufacturing, coating and formation lines should use line-specific templates to prevent cross-process signal dilution.  
Every budget change should be parameterized and auditable.

## 13. Security and governance: minimum privilege and evidence closure across IT and OT
Collection layers need least privilege at site, line, and equipment scope, while retrieval layers must enforce least visibility at asset hierarchy scope.  
Diagnostic outputs must include evidence citations and time-window context, never opaque conclusions.  
Short-lived tokens, suspicious-query detection, and anomaly-rate alerts should be centralized into one governed security telemetry path.  
Regional resilience plans should prevent a single region incident from becoming fleet-wide diagnostic outage.

## 14. Operations model: optimize by day, protect production by night
Day shifts should refine templates, improve ranking logic, and maintain terminology dictionaries.  
Night shifts should enforce historian guard thresholds, replay readiness, and deterministic degradation paths.  
A dual-track duty model is effective: platform duty protects data-plane health while process duty validates engineering semantics.  
When these tracks conflict, production safety and bounded-risk policy should take precedence before deeper optimization.

## 15. ROI and organizational execution: scale from single site gains to fleet reuse
Single-site isolated diagnostic systems rarely compound learning effectively.  
Route A enables reusable query templates, retrieval policies, and diagnostic prompts that reduce incremental rollout cost for additional plants.  
At group level, shared architecture review and release governance can compress onboarding from quarterly cycles to monthly waves.  
ROI should include downtime avoidance, false-alert reduction, operator productivity gains, and compliance-audit labor savings.

## 16. Three-year risk-adjusted TCO: include `AVEVA PI` protection economics explicitly
### 16.1 Cost and risk assumptions
This model combines four cost streams: historian protection, time-series compute, retrieval governance, and diagnostic operations.  
Risk factors include alarm-flood stress, cross-domain replication coupling, operations staffing volatility, and misdiagnosis-induced production impact.  
All routes are compared against one workload baseline to keep trade-off analysis consistent.

### 16.2 Route-level three-year TCO comparison (USD)
| Route | Three-year risk-adjusted total cost (USD) | Relative multiple |
|---|---:|---:|
| Route A (recommended) | `$3.800M` + `$4.100M` + `$2.900M` + `$1.700M` = **`$12.500M (1.00x)`** | `1.00x` |
| Route B | `$7.400M` + `$5.600M` + `$3.500M` + `$3.500M` = **`$20.000M (1.60x)`** | `1.60x` |
| Route C | `$4.900M` + `$5.200M` + `$7.100M` + `$5.300M` = **`$22.500M (1.80x)`** | `1.80x` |
| Route D | `$3.200M` + `$9.800M` + `$5.500M` + `$12.750M` = **`$31.250M (2.50x)`** | `2.50x` |

## 17. Release checklist: mandatory pass conditions before production
- validate `Azure IoT Operations` reconnect replay ordering and bounded backlog behavior.  
- validate `Eventhouse` window contracts, unit contracts, and scope contracts.  
- validate `AI Search` filtering against asset hierarchy boundaries.  
- validate `Microsoft Foundry` agents invoke parameterized read-only tools only.  
- validate automatic degradation and human takeover when historian guard thresholds trigger.

## 18. Conclusion: industrial agent advantage comes from data-plane governance, not prompt length
For historian-plus-shift-log diagnostics, architecture priority should always be stable governance first and model intelligence second.  
Route A aligns availability, explainability, auditability, and scalability inside one repeatable engineering loop.  
With deterministic windows, evidence-grounded retrieval, and minimum-privilege controls, enterprises can improve diagnostic speed while keeping cost and risk within controllable limits.
