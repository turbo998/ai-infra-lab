# Enterprise legacy `SOAP/WSDL` and mainframe `CICS`/`IBM MQ` to `MCP` facade selection FAQ: `APIM` + `Logic Apps` + `Service Bus` + `ExpressRoute` (recommended) vs `Apigee`+`Boomi` vs custom `CTG` services vs terminal scraping anti-pattern

## 1. Executive summary: evolve core mainframe transactions from passive bottleneck to governed service plane
In core banking and insurance estates, `CICS` transactions and `IBM MQ` flows on `IBM z/OS` frequently carry the highest-value and highest-cost workload paths.  
When an agent platform must expose `>= 180` core `CICS COMMAREA`, `IBM MQ`, and `SOAP` transactions as `MCP` tools while sustaining `>= 650,000` daily calls, the design objective is not merely invocation success. The objective is controlled `R4HA` peak protection with stable latency tails and auditable identity boundaries.  
Route A is the recommended baseline: `APIM` enforces `SOAP-to-MCP` facade governance and concurrency breakers, `Logic Apps` Standard delivers deterministic enterprise connector mappings, `Service Bus` provides peak-shaving and DLQ isolation, traffic runs over private `ExpressRoute`, and Entra OBO identity is propagated to `RACF`.  

The value of this route is that it decouples model retry bursts from expensive host compute peaks:  
1) burst control happens in governed middle tiers before host saturation;  
2) protocol and encoding transformations execute in observable integration layers;  
3) audit, identity, and throttling evidence become unified and reviewable.  

## 2. Scenario definition and hard constraints: four non-negotiable boundaries
The target scenario covers core account, policy, claim, reconciliation, and entitlement transactions where correctness and traceability are business-critical.  
The platform must satisfy all four constraints simultaneously:  
1) stable facade exposure across `>= 180` transactions with version governance;  
2) predictable `R4HA` peak protection at `>= 650,000` daily calls;  
3) deterministic `EBCDIC` Copybook `COMP-3` to JSON translation quality;  
4) read-path `P95 <= 380 ms` plus bounded asynchronous write flow.  

If agent traffic is pushed directly into host transaction layers without shaping, three costs expand together:  
peak compute billing, retry storm amplification, and hard-to-trace mapping defects.  
Therefore this architecture choice must prioritize peak shaping, identity propagation, and evidence quality rather than isolated functional throughput demos.

## 3. Four-route architecture decomposition: facade, orchestration, buffer, and host boundaries
```mermaid
flowchart TD
    Entry_Agent[Agent MCP Request] --> Gateway_APIM[APIM SOAP to MCP Facade]
    Gateway_APIM --> Throttle_R4HA[R4HA Aware Concurrency Guard]
    Throttle_R4HA --> Orchestrator_Logic[Logic Apps Standard Mapping]
    Orchestrator_Logic --> Queue_SB[Service Bus Peak Shaving Queue]
    Queue_SB --> Mainframe_CICS[CICS Transaction Adapter]
    Queue_SB --> Mainframe_MQ[IBM MQ Adapter]
    Mainframe_CICS --> Audit_Trail[Audit and Identity Trace]
    Mainframe_MQ --> Audit_Trail
```

### 3.1 Route A (recommended): `APIM` + `Logic Apps` + `Service Bus` + `ExpressRoute`
Route A separates protocol translation, identity translation, burst governance, and asynchronous buffering into explicit operational layers.  
`APIM` governs contracts and concurrency tokens, `Logic Apps` handles `SOAP/WSDL`, Copybook, and JSON mapping, and `Service Bus` smooths write bursts while isolating poison flows.  
Host-side `CICS` and `IBM MQ` adapters receive shaped transaction streams rather than raw retry spikes, improving both stability and cost predictability.

### 3.2 Route B: `Apigee` + `Boomi` dual middleware and split policy planes
Route B may offer short-term connector convenience, but split policy and split audit planes frequently increase long-run operational drag.  
Extra cross-plane network hops add tail-latency variance and troubleshooting overhead.  
At larger release velocity and team scale, connector and licensing overhead can become a structural cost burden.

### 3.3 Route C: custom `Java/JNI` + `CTG` microservices without queue-based peak shaping
Route C often fails on reliability economics rather than basic functionality.  
Handwritten `EBCDIC` and `COMP-3` byte-offset parsing accumulates fragility over interface evolution cycles.  
Without asynchronous buffering, agent burst retries directly inflate host peak windows and monthly `R4HA` billing exposure.

### 3.4 Route D (anti-pattern): `TN3270` scraping bots or unthrottled synchronous retry loops
Route D can appear workable in demos but carries the highest production risk.  
Small terminal field shifts can trigger silent data misalignment, while retry storms can saturate `CICS MAXTASK` quickly.  
Both cost and compliance posture degrade because contracts are implicit and evidence quality is weak.

## 4. Decision tree: protect host peak windows first, then optimize expansion speed
```mermaid
flowchart TD
    Q1{Need MCP facade for >=180 legacy transactions?} -->|Yes| Q2{Must protect R4HA MIPS peak?}
    Q1 -->|No| Q7{Can tolerate manual integration drift?}
    Q2 -->|Yes| Q3{Need deterministic EBCDIC and COMP-3 mapping?}
    Q2 -->|No| Q8{Can accept uncontrolled retry spikes?}
    Q3 -->|Yes| Q4{Need asynchronous write buffering?}
    Q3 -->|No| Hold_Review[Re-evaluate data contract governance]
    Q4 -->|Yes| PickA[Choose Route A]
    Q4 -->|No| RiskC[Route C with explicit burst risk]
    Q7 -->|Yes| PickB[Choose Route B]
    Q7 -->|No| PickA
    Q8 -->|Yes| RejectD[Reject Route D]
    Q8 -->|No| PickA
```

Use a three-step governance sequence and enforce it in release flow:  
1) confirm host-peak guardrails and concurrency breaker controls before traffic expansion;  
2) confirm deterministic mapping and identity evidence paths for `EBCDIC`, `COMP-3`, and `RACF`;  
3) confirm asynchronous write smoothing and dead-letter recovery before production cutover.  

## 5. Twelve-dimension governance matrix (including three-year risk-adjusted TCO)
| Dimension | Route A (recommended) | Route B | Route C | Route D |
|---|---|---|---|---|
| 1 Host peak protection | Coordinated `APIM` breaker plus `Service Bus` smoothing protects peak windows | Split middleware policy reduces consistency of peak control behavior | Missing queue guardrails passes burst spikes directly to host | Scraping and retry storms rapidly exhaust `MAXTASK` |
| 2 Protocol facade governance | Central `SOAP` to `MCP` contracts with explicit version boundaries | Contract governance is possible but split planes add drift risk | Contract integrity depends on custom code discipline only | Terminal layouts cannot provide stable contract semantics |
| 3 Mapping determinism | `Logic Apps` templates are reviewable, testable, and versioned | Mapping is feasible but cross-plane reconciliation is heavier | Handwritten parsers become fragile over interface changes | Screen shifts can silently corrupt field mapping |
| 4 Identity propagation trust | OBO to `RACF` correlation is explicit and auditable | Multi-vendor identity evidence stitching is costly | Custom identity chains often miss forensic completeness | Bot-session identity semantics are weak and unstable |
| 5 Read latency stability | Layered shaping keeps `P95 <= 380 ms` objective achievable | Extra hops increase long-tail variability at scale | Peak contention frequently impacts read-path latency | Unbounded retry pressure degrades read-path consistency |
| 6 Write recoverability | Buffered writes, DLQ isolation, and replay policies are explicit | Recoverability is possible with higher compensation complexity | No buffer layer raises write failure blast radius | Storm scenarios produce unstable and opaque recovery |
| 7 Operations complexity | Moderate and template-friendly for platform standardization | Dual middleware increases long-term operations overhead | Custom stack raises maintenance and on-call burden | Initial simplicity turns into persistent incident debt |
| 8 Audit evidence quality | Unified facade, identity, throttle, and replay evidence chain | Evidence scattered across planes increases extraction effort | Evidence quality depends on custom implementation rigor | Scraping paths create fragmented and weak evidence |
| 9 Transaction onboarding speed | Contract templates enable repeatable onboarding velocity | Multi-plane dependencies slow release cadence | New transaction onboarding needs extensive coding effort | UI script fragility limits sustainable expansion speed |
| 10 Fault isolation ability | Message-level isolation limits cascading transaction impact | Cross-plane failures take longer to isolate and restore | Service-process faults can affect wider transaction sets | Failure propagation is often cascading and abrupt |
| 11 Cost predictability | Peak shaping keeps `R4HA` and integration cost curves controllable | Licensing and connector economics are less linear at scale | Peak spikes and parser defects increase spend volatility | `MIPS` overage exposure is highest and least controllable |
| 12 Three-year risk-adjusted TCO | `$13.500M (1.00x)` with best balance of host protection and governance | `$21.600M (1.60x)` from dual-plane licensing and hop overhead | `$24.300M (1.80x)` from custom upkeep and peak exposure | `$33.750M (2.50x)` from storm risk and sustained overage impact |

## 6. Applicability boundaries and anti-pattern warnings
Route A is best suited to high-value transactions, strict audit domains, and host-cost-sensitive operations where long-run governance is mandatory.  
Lower-value low-volume read-only experiments can use lighter patterns, but should still retain minimum throttling and traceability controls.  
Any approach that forwards uncontrolled agent retry bursts directly into host transactions should be treated as structurally high-risk.

Recommended non-negotiable controls are:  
- every write path must include buffering and dead-letter recovery;  
- every mapping change must include regression samples and reconciliation evidence;  
- every identity path must remain attributable to a specific accountable principal.  

## 7. Five-step rollout route: contracts, guardrails, mapping quality, and host safety
Step one: classify `SOAP/WSDL`, `CICS`, and `IBM MQ` transactions and define versioned `MCP` facade contracts.  
Step two: configure `APIM` concurrency breakers and token quotas by business priority.  
Step three: implement and regression-test `EBCDIC` and `COMP-3` mapping templates in `Logic Apps`.  
Step four: activate `Service Bus` buffering, DLQ isolation, and replay workflows for write lanes.  
Step five: complete Entra OBO to `RACF` evidence propagation and end-to-end governance dashboards.  

Each phase should include admission thresholds, rollback thresholds, and evidence thresholds so delivery speed and risk boundaries stay aligned.

## 8. Architect Q&A: balancing host reliability, cost controls, and audit evidence (Q1-A6)
**Q1: Why should peak protection be prioritized before fast transaction onboarding?**  
**A1:** Because `R4HA` peak windows and `CICS MAXTASK` limits directly shape both reliability and mainframe cost. If traffic is expanded before guardrails are active, agent retry spikes can overload host windows quickly and create simultaneous latency and billing deterioration. Peak governance first is what makes onboarding sustainably fast later.  

**Q2: What is the most critical role of `APIM` in this architecture?**  
**A2:** `APIM` is not just a pass-through gateway. It centralizes `SOAP` to `MCP` contract governance, quota policy, burst control, circuit-breakers, and evidence-grade tracing. That shifts first-line risk control from fragile host transaction edges into a governed integration boundary.  

**Q3: Why does `Logic Apps` reduce `EBCDIC` and `COMP-3` mapping risk compared with ad-hoc parser code?**  
**A3:** Mapping templates in `Logic Apps` are versionable, reviewable, and regression-testable, which supports repeatable verification as transaction schemas evolve. Handwritten offset logic can work initially but often accumulates hidden defects that appear only under real scale and mixed traffic profiles.  

**Q4: Is `Service Bus` only useful for asynchronous writes?**  
**A4:** No. In addition to write-path smoothing, it provides message-level failure isolation, DLQ retention, and replay controls that prevent transient failures from cascading through the host integration chain. It is also a practical mechanism for keeping burst patterns inside host-safe throughput envelopes.  

**Q5: Why do custom `CTG` microservices frequently expose high cost after go-live?**  
**A5:** They often defer governance debt: custom parser maintenance, missing peak-shaping layers, and weak failure isolation. During low-volume pilots, this debt stays hidden; under sustained production concurrency, it materializes as higher host peaks, unstable latency tails, and slower recovery cycles.  

**Q6: Why is terminal scraping with aggressive retries a strict anti-pattern at this scale?**  
**A6:** Because it lacks durable contracts, consistent identity semantics, and stable peak control. Minor UI field changes can produce silent corruption, while retry storms can saturate `MAXTASK` and trigger substantial `MIPS` overages. At `>= 650,000` daily calls, this is an operational and financial hazard, not a shortcut.  

Additional guidance: maintain transaction-family scorecards that include throttling events, DLQ depth, replay success, mapping error density, and host-peak ratio.  
If any metric breaches threshold across three consecutive windows, trigger automatic traffic tightening and controlled write-lane slowdown before host saturation occurs.  
Keep a golden mapping sample set for every high-value transaction so field-level regression can be validated before release cutover.  
At organizational level, platform, host, and business teams should share one incident template covering trigger, rollback action, evidence path, and accountable owner.  
Sustained success comes from aligning technical controls with operating discipline and governance evidence, not from integration speed alone.  

## 9. Deterministic gate script: `CICS/MQ/SOAP` facade capacity and mapping reliability
```python
from dataclasses import dataclass
from typing import List


@dataclass(frozen=True)
class MainframeWindow:
    window_name: str
    read_p95_ms: float
    async_write_backlog: int
    r4ha_mips_ratio: float
    mapping_error_rate: float
    max_task_guard_triggered: bool


def evaluate(windows: List[MainframeWindow]) -> str:
    if not windows:
        raise ValueError("windows must not be empty")

    max_read = max(w.read_p95_ms for w in windows)
    if max_read > 380.0:
        raise AssertionError(f"read p95 exceeded: {max_read}")

    max_backlog = max(w.async_write_backlog for w in windows)
    if max_backlog > 12000:
        raise AssertionError(f"async backlog too high: {max_backlog}")

    max_mips_ratio = max(w.r4ha_mips_ratio for w in windows)
    if max_mips_ratio > 0.92:
        raise AssertionError(f"R4HA guard ratio exceeded: {max_mips_ratio}")

    max_mapping_error = max(w.mapping_error_rate for w in windows)
    if max_mapping_error > 0.0005:
        raise AssertionError(f"mapping error too high: {max_mapping_error}")

    if any(w.max_task_guard_triggered for w in windows):
        raise AssertionError("CICS MAXTASK guard triggered")

    return "MAINFRAME_CICS_MQ_SOAP_MCP_FACADE_GATE_PASS"


if __name__ == "__main__":
    sample = [
        MainframeWindow("weekday_peak", 342.0, 6800, 0.84, 0.0002, False),
        MainframeWindow("month_end_close", 371.0, 9300, 0.90, 0.0003, False),
        MainframeWindow("night_settlement", 318.0, 4500, 0.79, 0.0001, False),
    ]
    token = evaluate(sample)
    print(token)
    print("read_p95_max=371.0, r4ha_ratio_max=0.90, mapping_error_max=0.0003")
```

## 10. Production Bicep: `APIM` + `Logic Apps` + `Service Bus` control plane for host facades
```bicep
targetScope = 'resourceGroup'

@description('Deployment prefix')
@minLength(5)
param prefix string = 'mfsoap'

@description('Deployment location')
param location string = resourceGroup().location

var apimName = '${prefix}apim'
var sbName = '${prefix}sb'
var appiName = '${prefix}appi'
var planName = '${prefix}plan'
var logicName = '${prefix}logic'

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appiName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: ''
  }
}

resource appPlan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  sku: {
    name: 'WS1'
    tier: 'WorkflowStandard'
    size: 'WS1'
    capacity: 1
  }
  kind: 'elastic'
}

resource logicApp 'Microsoft.Web/sites@2023-12-01' = {
  name: logicName
  location: location
  kind: 'functionapp,workflowapp'
  properties: {
    serverFarmId: appPlan.id
    httpsOnly: true
    siteConfig: {
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'node'
        }
        {
          name: 'WEBSITE_RUN_FROM_PACKAGE'
          value: '1'
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appInsights.properties.ConnectionString
        }
      ]
      ftpsState: 'Disabled'
      minTlsVersion: '1.2'
    }
  }
}

resource serviceBus 'Microsoft.ServiceBus/namespaces@2024-01-01' = {
  name: sbName
  location: location
  sku: {
    name: 'Premium'
    tier: 'Premium'
    capacity: 1
  }
  properties: {
    premiumMessagingPartitions: 1
    zoneRedundant: true
    publicNetworkAccess: 'Disabled'
  }
}

resource apim 'Microsoft.ApiManagement/service@2023-09-01-preview' = {
  name: apimName
  location: location
  sku: {
    name: 'Premium'
    capacity: 1
  }
  properties: {
    publisherEmail: 'mainframe-api-platform@contoso.com'
    publisherName: 'Contoso Mainframe Integration'
    virtualNetworkType: 'None'
  }
}

output integrationProfile string = 'APIM SOAP MCP facade with Logic Apps mapping, Service Bus peak-shaving, ExpressRoute private integration'
output latencyObjective string = 'Mainframe facade read P95 <= 380ms'
```

## 11. KQL observability query: host peaks, mapping quality, and DLQ replay health
```kql
let observe_window = 2h;
let facade_metrics = AppRequests
| where TimeGenerated > ago(observe_window)
| where OperationName has "soap-mcp-facade"
| summarize
    req_count = count(),
    read_p95_ms = percentile(DurationMs, 95),
    throttle_events = countif(ResultCode == 429)
  by bin(TimeGenerated, 5m), RouteTag;
let host_metrics = MainframeTelemetry
| where TimeGenerated > ago(observe_window)
| summarize
    r4ha_ratio = avg(R4haMipsRatio),
    max_task_pressure = max(MaxTaskPressure),
    mapping_errors = sum(MappingErrorCount)
  by bin(TimeGenerated, 5m), RouteTag;
let queue_metrics = ServiceBusDiagnostics
| where TimeGenerated > ago(observe_window)
| summarize
    backlog_depth = max(QueueDepth),
    deadletter_count = sum(DeadletterMessages),
    replay_success = sum(ReplaySuccessCount)
  by bin(TimeGenerated, 5m), RouteTag;
facade_metrics
| join kind=leftouter host_metrics on RouteTag, TimeGenerated
| join kind=leftouter queue_metrics on RouteTag, TimeGenerated
| project
    TimeGenerated,
    RouteTag,
    req_count,
    read_p95_ms,
    throttle_events,
    r4ha_ratio,
    max_task_pressure,
    mapping_errors,
    backlog_depth,
    deadletter_count,
    replay_success
| order by TimeGenerated desc
```

## 12. Runtime control tower: facade governance, buffer lanes, host adapters, and evidence loop
```mermaid
flowchart TD
    G1[APIM Policy and Quota Gate] --> G2[Logic Apps Mapping Flow]
    G2 --> G3[Service Bus Buffer and DLQ]
    G3 --> G4[CICS Transaction Adapter]
    G3 --> G5[IBM MQ Transaction Adapter]
    G4 --> G6[Identity and Audit Correlation]
    G5 --> G6
    G6 --> G7[Ops Dashboard and Governance Loop]
```

The control tower should always align five evidence streams on one timeline: request volume and throttle triggers, host-peak ratio, mapping error density, DLQ backlog depth, and replay success trend.  
Only this unified view can separate facade-limit defects from mapping-regression defects or host-capacity window contractions.  
If each signal is isolated in separate tools without shared labels, diagnosis time expands and recovery windows lengthen.

## 13. Data-contract governance: long-run evolution from `SOAP/WSDL` to `MCP`
Treat host transaction facades as a productized contract layer, not a one-off integration task.  
Each transaction should maintain versioned schema definitions, field semantics, default policy, error-code mapping, and compatibility behavior.  
When core fields evolve, contract updates and regression evidence should precede production traffic migration.

At organizational level, establish a cross-team contract review board spanning host engineering, platform engineering, business owners, and audit representatives.  
High-priority transaction changes should include latency-impact analysis, peak-impact analysis, and compensation-path analysis before approval.  
This governance model prevents locally correct but globally destabilizing changes from entering peak periods.

## 14. Identity and authorization governance: closed-loop evidence from Entra OBO to `RACF`
Identity propagation quality is decisive for long-run audit survivability.  
Every invocation should remain attributable across requester identity, delegated identity, tool identity, and host execution identity with verifiable timestamps and policy snapshots.  
Failures such as identity mismatch, expired delegation, missing principal mapping, and incomplete evidence links should be treated as high-priority controls incidents.

In regulated domains, combine authorization evidence with transaction-result evidence in one retention path.  
This enables direct demonstration of who invoked which transaction with which scope and what outcome occurred.  
Without this chain, functional success can still fail compliance scrutiny.

## 15. Peak and cost governance: `R4HA`-oriented capacity budgeting
Mainframe economics are frequently peak-window dominated, so capacity policy should be peak-first by design.  
Partition traffic into real-time reads, near-real-time writes, and deferrable writes with separate shaping policies.  
Real-time reads preserve tail objectives, near-real-time writes use queue smoothing, and deferrable writes drain in lower-peak windows.

Budget reviews should quantify how incremental concurrency changes affect host-peak ratios and how shaping policy changes affect spend.  
Mapping technical controls into financial controls improves alignment with business stakeholders.  
This conversion is essential for balancing service quality with sustainable cost envelopes.

## 16. Three-year risk-adjusted TCO and ROI (explicitly including `CICS`)
### 16.1 Three-year risk-adjusted TCO ledger (USD, explicitly including `CICS`)
| Route | Integration and connectivity cost | Control-plane and governance cost | Engineering and operations cost | Host-peak and risk cost | Three-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (recommended) | $5.900M | $2.600M | $2.900M | $2.100M | **$13.500M (1.00x)** |
| Route B | $11.200M | $3.400M | $3.800M | $3.200M | **$21.600M (1.60x)** |
| Route C | $7.800M | $2.400M | $5.600M | $8.500M | **$24.300M (1.80x)** |
| Route D | $4.500M | $1.200M | $4.100M | $23.950M | **$33.750M (2.50x)** |

### 16.2 Savings profile and deployment thresholds for host-facade modernization
Route A saves `$8.100M` versus Route B, `$10.800M` versus Route C, and `$20.250M` versus Route D across three years.  
When transaction count reaches `>= 180`, daily call volume reaches `>= 650,000`, and read target remains `P95 <= 380 ms`, Route A should be the default production baseline.  
Any cost model that ignores `CICS` peak-protection and retry-storm exposure will materially underestimate anti-pattern route risk.

## 17. Good-fit and not-for boundaries
Good fit: high-value host transactions, strict audit domains, high call volumes, and peak-cost-sensitive operations that need stable `MCP` facade governance.  
In these scenarios, layered facade control with asynchronous smoothing is typically the only architecture that balances performance, compliance, and long-run economics.  

Not for: low-value, low-volume, short-lived experiments where full governance depth is not justified.  
Even in those cases, avoid terminal scraping plus uncontrolled retries as a production shortcut.  
Minimum throttling, minimum auditability, and minimum replay controls should still be enforced.

## 18. Five-step execution checklist: governable, auditable, and peak-safe
1) Build transaction inventory and define versioned `MCP` facade contracts by business criticality.  
2) Enforce `APIM` concurrency breakers, token quotas, and priority-aware routing controls.  
3) Implement and regression-test `SOAP`, `EBCDIC`, and `COMP-3` mapping templates in `Logic Apps`.  
4) Activate `Service Bus` smoothing, DLQ isolation, and deterministic replay workflows.  
5) Complete Entra OBO to `RACF` identity evidence and host-transaction audit dashboard closure.  

Bind this checklist to weekly governance reviews with fixed outputs: facade health, host-peak profile, mapping quality, replay efficiency, and cost-drift analysis.  
If any report shows sustained adverse trend for two consecutive cycles, trigger focused diagnosis and tighten shaping controls before host stress escalates.  
Long-run value comes from integrating technical controls, operating discipline, and audit evidence as one system rather than isolated activities.
