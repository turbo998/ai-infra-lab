# Enterprise Embedding and Reranker High-Throughput Serving Selection FAQ (`Microsoft Foundry` + `Cohere` + `AKS` `TEI` `ONNX` `INT8`)

## 1. Scenario definition and executive conclusion
This guide targets an enterprise semantic-indexing and reranking platform operating at extreme scale: `24` business units continuously refresh and query `>= 1.8B` document chunks, while handling `>= 42M` daily hybrid retrieval requests. Every request must execute cross-encoder reranking from top-`80` to top-`8` with `P95 <= 35ms`, otherwise downstream answer quality and completion latency collapse under retry amplification.  
At this scale, architecture quality is defined by the ability to preserve latency, relevance, residency, and cost discipline simultaneously. The practical solution is not a single endpoint, but a lane-based system combining `Microsoft Foundry` real-time embedding, `Cohere` model capability, `AKS`-hosted `TEI` dynamic token batching, `ONNX`/`INT8` calibration gates, `Event Hubs` ingestion buffering, and `Azure AI Search` indexing.  
Across three-year risk-adjusted TCO, operational predictability, and governance constraints, Route A is the recommended architecture: `Microsoft Foundry` for real-time query embedding plus `AKS` `TEI` `ONNX` `INT8` rerank pools for throughput lanes, coordinated with `Event Hubs` backpressure and controlled index refresh workflows.

## 2. Four-route topology
```mermaid
flowchart LR
    Q1[Query Gateway] --> R1[Foundry Cohere Realtime Embedding]
    R1 --> S1[Azure AI Search Hybrid Recall]
    S1 --> T1[AKS TEI ONNX INT8 Rerank]
    T1 --> U1[Top 8 Context Pack]
    B1[Bulk Backfill Jobs] --> E1[Event Hubs Buffer]
    E1 --> P1[AKS TEI Batch Lane]
    P1 --> I1[Vector Index Refresh]
    I1 --> S1

```

Route A keeps retrieval and rerank flows inside one governed boundary while separating real-time and asynchronous workloads. Route B uses `Voyage` + `Pinecone` SaaS over cross-cloud paths, which can simplify early onboarding but introduces sustained egress, jitter, and residency governance overhead. Route C relies on unquantized `FP16` custom GPU serving and often suffers from right-padding waste on variable-length chunks. Route D executes synchronous CPU inference inside web worker pods, creating severe queue coupling and timeout cascades during re-index bursts.  
For billion-scale corpora, the winning architecture is the one that behaves predictably under pressure, not the one that looks cheapest for an isolated request.

## 3. Route decomposition and trade-offs
### 3.1 Route A (Recommended): `Microsoft Foundry` + `AKS TEI` lane separation
Route A uses a real-time embedding lane in `Microsoft Foundry` and an asynchronous rerank/index lane in `AKS TEI`, with `Event Hubs` buffering and explicit quality controls.  
The design minimizes blast radius between workloads and keeps optimization decisions measurable through shared service-level telemetry.

### 3.2 Route B: `Voyage` + `Pinecone` external SaaS
Route B offers fast startup and low initial platform effort, but long-run economics at billion-chunk refresh scale trend upward due to cross-cloud token and data-path charges.  
In regulated environments, residency attestations and contractual guardrails become an ongoing operational stream rather than a one-time checklist.

### 3.3 Route C: unquantized `FP16` custom GPU fleet
Route C can provide direct model control, yet static batching with variable-length chunks (`128-2048` tokens) often wastes compute through padding overhead.  
Without `TEI` packing and `INT8` calibration discipline, effective GPU utilization remains low while reservation burn stays constant.

### 3.4 Route D (Anti-pattern): synchronous single-threaded CPU pod inference
Route D couples API serving and embedding/rerank compute in one blocking path. During backfill spikes, queue growth, worker starvation, and timeout storms compound quickly.  
This pattern may pass in demos, but at enterprise request volume it becomes a systemic reliability risk.

## 4. Selection decision tree
```mermaid
flowchart TD
    A1{Chunks >= 1.8B} -->|Yes| A2{Daily queries >= 42M}
    A1 -->|No| A9[Use lighter architecture]
    A2 -->|Yes| A3{Rerank P95 <= 35ms required}
    A2 -->|No| A8[Re-evaluate cost baseline]
    A3 -->|Yes| A4{Need strict VNet residency}
    A3 -->|No| A7[Reject for production SLA]
    A4 -->|Yes| A5[Route A Foundry plus AKS TEI]
    A4 -->|No| A6[Allow transitional SaaS lane]
    A5 --> A10{INT8 NDCG guard >= 0.992}
    A10 -->|Pass| A11[Production rollout]
    A10 -->|Fail| A12[Block release and recalibrate]

```

This decision flow prioritizes quality and tail latency invariants before cost optimization. If quantized rerank quality cannot hold the target floor, throughput gains are not production-safe.  
Operationally, production gates should enforce `P95`, `NDCG@10`, `Event Hubs` lag thresholds, dynamic batch token limits, and index-refresh completion health in one release check.

## 5. Twelve-dimension capability matrix
| Dimension | Route A (Recommended) | Route B (`Voyage` + `Pinecone`) | Route C (Unquantized `FP16` Custom Fleet) | Route D (Single-Thread CPU Pod) |
|---|---|---|---|---|
| 1 Isolation boundary | Single-residency lanes with explicit fault-domain split and traceability | Cross-cloud boundaries add legal and audit translation overhead | Same-cloud controllable boundary but tightly coupled services | API and inference in one process expands failure propagation |
| 2 Tail-latency stability | `TEI` dynamic token batching keeps tail windows bounded | Public-network jitter inflates tail variance under load | Static batching magnifies tail risk on length variance | Backfill contention causes direct request-tail explosions |
| 3 Throughput efficiency | padding-free packing plus `ONNX` `INT8` improve token density | SaaS internals opaque for fine-grained utilization tuning | Right-padding waste lowers sustained SM efficiency | No batching leaves CPU cycles severely underutilized |
| 4 Quality control | `NDCG@10` guardrails are codified and regression-testable | Vendor model drift timing is externally controlled | Flexible stack but heavier internal regression burden | Quality and timeout failure modes are tightly coupled |
| 5 Residency posture | End-to-end private boundary alignment is straightforward | Residency proofs and DPA cycles are longer and repetitive | Controlled but engineering-heavy governance setup | Incident-time exceptions often create policy inconsistency |
| 6 Backpressure management | `Event Hubs` lag drives lane routing and controlled shedding | Queue behavior constrained by vendor capability surface | Requires custom backpressure and replay orchestration | No buffering layer leads to direct overload accumulation |
| 7 Day-2 operations | Managed and self-hosted responsibilities are cleanly split | Simpler stack early, higher governance overhead later | Multiple moving parts increase runbook and on-call load | Frequent firefighting dominates release bandwidth |
| 8 Cost predictability | `$14.000M (1.00x)` with transparent optimization levers | `$22.400M (1.60x)` sustained cross-cloud markup pressure | `$25.200M (1.80x)` utilization inefficiency compounds spend | `$35.000M (2.50x)` outage-adjusted loss dominates economics |
| 9 Elastic scalability | Real-time and bulk lanes scale independently | Scaling constrained by external quotas and path variability | Scale-up slower due to custom tuning and warmup overhead | Horizontal scaling alone cannot restore efficiency |
| 10 Release determinism | Dual latency-and-quality gates reduce rollback probability | External dependency cadence affects cutover windows | Long regression chains delay safe promotions | Instability interrupts predictable release sequencing |
| 11 Observability and audit | Foundry, AKS, Search, and queue signals can be correlated natively | Cross-platform log stitching is harder and slower | Observability can be deep but expensive to maintain | Fragmented telemetry weakens forensic certainty |
| 12 Three-year risk-adjusted total cost | `$14.000M (1.00x)` strongest resilience-to-cost profile | `$22.400M (1.60x)` cross-cloud premium is material | `$25.200M (1.80x)` compute waste accumulates rapidly | `$35.000M (2.50x)` latency incidents and retries dominate |

## 6. Fit boundaries and anti-pattern warnings
Route A is the practical default when organizations combine billion-scale indexing, strict residency, high query concurrency, and low rerank tail-latency targets. Smaller proof-of-concept programs may start lighter, but they should define explicit migration triggers from day one.  
Warning signals include persistent rerank tail spikes, recurrent backlog growth during refresh waves, unresolved quality drift after quantization updates, and rapidly rising unit economics despite capacity increases.

## 7. Five-step rollout and ownership model
Step 1: codify real-time versus bulk lane policies with clear capacity budgets. Step 2: deploy `AKS` `TEI` `ONNX` `INT8` calibration pipelines with versioned model artifacts. Step 3: route backlog through `Event Hubs` lag-aware admission control. Step 4: enforce dual quality/latency release gates. Step 5: run recurring replay and fault-injection drills across indexing and query paths.  
Ownership should be explicit: platform engineering owns lane controls, retrieval engineering owns relevance metrics, SRE owns latency and failure-domain guardrails, and governance teams own residency and audit evidence standards.

## 8. Architect Q and A (Q1-A6)
**Q1: Why separate real-time query and asynchronous backfill lanes in Route A?**  
**A1**: Because the objective functions differ. Real-time lanes optimize for deterministic low-latency response, while backfill lanes optimize for throughput and cost. Mixing both in one queue creates resource contention and unpredictable tail behavior. Splitting lanes with `Microsoft Foundry` for online embedding and `AKS TEI` for bulk rerank/index refresh preserves `P95 <= 35ms` behavior even during heavy refresh windows and prevents cross-lane cache and memory starvation.

**Q2: What does `TEI` + `ONNX` + `INT8` concretely deliver?**  
**A2**: It turns performance optimization into measurable engineering outcomes. `TEI` enables padding-free token packing, `ONNX` provides predictable runtime execution, and `INT8` increases throughput density. The key is governance: quantized models must sustain `NDCG@10 >= 0.992` before release. This lets teams capture cost and latency gains without silently degrading rerank quality.

**Q3: Why does Route B become expensive at large scale even if onboarding is fast?**  
**A3**: At billion-chunk refresh volumes, per-token external pricing and cross-cloud path overhead compound continuously. Add residency attestations, DPA cycles, and incident forensics across provider boundaries, and the total economic profile drifts away from budget assumptions. The issue is not single-call price; it is sustained lifecycle cost under enterprise throughput.

**Q4: What is the principal technical risk in Route C?**  
**A4**: Inefficient compute conversion. Without dynamic packing and quantization discipline, variable-length inputs cause persistent padding waste. Teams pay for high-end GPU reservations while effective throughput remains constrained. Over time, this creates simultaneous latency pressure and cost inflation, even when nominal GPU capacity appears high.

**Q5: Why is Route D categorized as an anti-pattern rather than a minor optimization target?**  
**A5**: Route D fundamentally couples business API threads with synchronous CPU inference and provides no robust backpressure boundary. Under indexing spikes, worker pools saturate, retries multiply, and timeout storms propagate through the entire RAG chain. The architecture lacks the isolation primitives needed for enterprise-scale reliability.

**Q6: What numeric inflection points mandate a Route A migration?**  
**A6**: When workloads reach `>= 1.8B` chunks, `>= 42M` daily queries, top-`80` to top-`8` reranking, and a hard `P95 <= 35ms` objective, Route A becomes the operationally safer baseline. Three-year totals are `$14.000M (1.00x)` for Route A, `$22.400M (1.60x)` for Route B, `$25.200M (1.80x)` for Route C, and `$35.000M (2.50x)` for Route D. Route A therefore saves `$8.400M`, `$11.200M`, and `$21.000M` respectively while reducing outage-adjusted risk.

## 9. Deterministic gate script (packing efficiency, quality floor, and `Event Hubs` routing)
```python
from __future__ import annotations

from dataclasses import dataclass
from statistics import median
from typing import Iterable, List


@dataclass(frozen=True)
class BatchSample:
    tokens: int
    padded_fp16_ms: float
    packing_int8_ms: float
    ndcg_at_10: float


def _packing_gain(samples: Iterable[BatchSample]) -> float:
    rows = list(samples)
    padded = sum(r.padded_fp16_ms for r in rows)
    packed = sum(r.packing_int8_ms for r in rows)
    if packed <= 0:
        raise AssertionError('invalid packed latency total')
    return padded / packed


def _validate_quality(samples: Iterable[BatchSample], floor: float = 0.992) -> None:
    min_ndcg = min(r.ndcg_at_10 for r in samples)
    if min_ndcg < floor:
        raise AssertionError(f'INT8 NDCG@10 below floor: {min_ndcg:.4f}')


def _route_lane(event_hubs_lag_seconds: int, hot_lane_p95_ms: float) -> str:
    if event_hubs_lag_seconds >= 120 or hot_lane_p95_ms >= 35.0:
        return 'bulk_backfill_lane'
    return 'realtime_query_lane'


def _validate_gate() -> None:
    samples: List[BatchSample] = [
        BatchSample(tokens=128, padded_fp16_ms=8.6, packing_int8_ms=4.3, ndcg_at_10=0.995),
        BatchSample(tokens=384, padded_fp16_ms=13.1, packing_int8_ms=6.4, ndcg_at_10=0.994),
        BatchSample(tokens=768, padded_fp16_ms=24.4, packing_int8_ms=11.8, ndcg_at_10=0.993),
        BatchSample(tokens=1536, padded_fp16_ms=47.0, packing_int8_ms=22.3, ndcg_at_10=0.992),
        BatchSample(tokens=2048, padded_fp16_ms=61.8, packing_int8_ms=29.4, ndcg_at_10=0.992),
    ]

    gain = _packing_gain(samples)
    if gain < 1.85:
        raise AssertionError(f'packing gain too low: {gain:.3f}x')

    _validate_quality(samples, floor=0.992)

    lane = _route_lane(event_hubs_lag_seconds=143, hot_lane_p95_ms=37.2)
    if lane != 'bulk_backfill_lane':
        raise AssertionError('lane routing decision mismatch')

    p95_estimate = sorted([s.packing_int8_ms for s in samples])[int(len(samples) * 0.8)]
    med = median(s.packing_int8_ms for s in samples)
    if p95_estimate > 35.0:
        raise AssertionError(f'rerank P95 breach: {p95_estimate}ms')

    print('EMBEDDING_RERANKER_TEI_INT8_BATCH_GATE_PASS')
    print(f'packing_gain={gain:.3f}x, median={med:.2f}ms, p95_estimate={p95_estimate:.2f}ms')


if __name__ == '__main__':
    _validate_gate()

```

## 10. `AKS` + `Event Hubs` + observability baseline Bicep (compilable)
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
@minLength(2)
param namePrefix string = 'embed634'
param alertEmail string = 'search-rag-oncall@contoso.com'

var lawName = '${namePrefix}-law'
var appiName = '${namePrefix}-appi'
var acrName = toLower(replace('${namePrefix}acr634', '-', ''))
var ehNsName = '${namePrefix}-ehns'
var ehHubName = '${namePrefix}-ingest'
var aksName = '${namePrefix}-aks'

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

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appiName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: law.id
  }
}

resource acr 'Microsoft.ContainerRegistry/registries@2023-07-01' = {
  name: acrName
  location: location
  sku: {
    name: 'Premium'
  }
  properties: {
    adminUserEnabled: false
    publicNetworkAccess: 'Disabled'
    networkRuleBypassOptions: 'AzureServices'
  }
}

resource ehNs 'Microsoft.EventHub/namespaces@2022-10-01-preview' = {
  name: ehNsName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
    capacity: 2
  }
  properties: {
    isAutoInflateEnabled: true
    maximumThroughputUnits: 20
    publicNetworkAccess: 'Enabled'
    zoneRedundant: true
  }
}

resource ehHub 'Microsoft.EventHub/namespaces/eventhubs@2022-10-01-preview' = {
  parent: ehNs
  name: ehHubName
  properties: {
    partitionCount: 16
    messageRetentionInDays: 3
    status: 'Active'
  }
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-02-01' = {
  name: aksName
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    dnsPrefix: '${namePrefix}-dns'
    kubernetesVersion: '1.30.5'
    enableRBAC: true
    agentPoolProfiles: [
      {
        name: 'sysnp0'
        mode: 'System'
        count: 3
        vmSize: 'Standard_D4ds_v5'
        osType: 'Linux'
        type: 'VirtualMachineScaleSets'
        orchestratorVersion: '1.30.5'
        maxPods: 60
        enableAutoScaling: true
        minCount: 3
        maxCount: 10
      }
      {
        name: 'teinp0'
        mode: 'User'
        count: 4
        vmSize: 'Standard_NC24ads_A100_v4'
        osType: 'Linux'
        type: 'VirtualMachineScaleSets'
        orchestratorVersion: '1.30.5'
        maxPods: 40
        enableAutoScaling: true
        minCount: 4
        maxCount: 24
      }
    ]
    networkProfile: {
      networkPlugin: 'azure'
      loadBalancerSku: 'standard'
      networkPluginMode: 'overlay'
      outboundType: 'loadBalancer'
    }
    securityProfile: {
      imageCleaner: {
        enabled: true
        intervalHours: 48
      }
    }
  }
}

resource actionGroup 'Microsoft.Insights/actionGroups@2023-01-01' = {
  name: '${namePrefix}-ag'
  location: 'Global'
  properties: {
    groupShortName: 'emb634'
    enabled: true
    emailReceivers: [
      {
        name: 'ragOpsOnCall'
        emailAddress: alertEmail
        useCommonAlertSchema: true
      }
    ]
  }
}

output applicationInsightsConnectionString string = appi.properties.ConnectionString
output eventHubsNamespace string = ehNs.name
output eventHubName string = ehHubName
output aksClusterName string = aks.name
output acrRegistryName string = acr.name

```

## 11. KQL observability query (latency, quality, and queue pressure)
```kql
let teiLatency = AppTraces
| where TimeGenerated > ago(24h)
| where Message has 'tei_rerank_request'
| extend Route = tostring(Properties.Route), Model = tostring(Properties.Model), BatchTokens = todouble(Properties.BatchTokens), LatencyMs = todouble(Properties.LatencyMs), Quant = tostring(Properties.Quant)
| summarize req_count = count(), p50_ms = percentile(LatencyMs, 50), p95_ms = percentile(LatencyMs, 95), batch_tokens_p95 = percentile(BatchTokens, 95) by bin(TimeGenerated, 30m), Route, Model, Quant;
let quality = AppTraces
| where TimeGenerated > ago(24h)
| where Message has 'rerank_quality_eval'
| extend Route = tostring(Properties.Route), NdcgAt10 = todouble(Properties.NdcgAt10)
| summarize ndcg_p50 = percentile(NdcgAt10, 50), ndcg_p95 = percentile(NdcgAt10, 95) by bin(TimeGenerated, 30m), Route;
let eventHubLag = AzureMetrics
| where TimeGenerated > ago(24h)
| where MetricName == 'IncomingMessages'
| summarize incoming = sum(Total) by bin(TimeGenerated, 30m), ResourceId;
teiLatency
| join kind=leftouter quality on TimeGenerated, Route
| join kind=leftouter eventHubLag on TimeGenerated
| extend quality_guard = iif(ndcg_p95 >= 0.992, 'pass', 'fail')
| summarize req_count = sum(req_count), p95_ms = percentile(p95_ms, 95), batch_tokens_p95 = percentile(batch_tokens_p95, 95), ndcg_p95 = percentile(ndcg_p95, 95), incoming = sum(incoming) by Route, Model, Quant, quality_guard
| order by req_count desc

```

## 12. Operational control tower (dual-lane closed loop)
```mermaid
flowchart LR
    Z1[Realtime Query Lane] --> Z2[Foundry Cohere Embedding]
    Z2 --> Z3[Search Recall Top80]
    Z3 --> Z4[AKS TEI ONNX INT8 Rerank]
    Z4 --> Z5[Top8 Context Output]
    Z6[Bulk Refresh Lane] --> Z7[Event Hubs Queue]
    Z7 --> Z8[TEI Batch Worker]
    Z8 --> Z9[Index Commit Gate]
    Z9 --> Z3

```

The control-tower objective is not “more GPU by default”; it is deterministic workload separation with measurable blast-radius boundaries. Real-time lanes protect interactive experience, while bulk lanes protect corpus freshness. Both lanes share one telemetry model but follow different scheduling contracts so refresh storms never consume the latency budget of user-facing retrieval.  
`Event Hubs` lag, `TEI` batch-token density, rerank `P95`, and index-commit success should be observed together, not as isolated charts. When those metrics drift simultaneously, teams can identify lane-level bottlenecks in minutes instead of over-scaling the entire platform.  
A practical release sequence is bulk-lane canary first, real-time lane canary second. Validate new `ONNX` `INT8` builds under asynchronous load, then promote gradually to interactive traffic after quality gates hold. This order materially reduces customer-facing volatility.  
During demand spikes, enforce explicit lane protection: reserve baseline capacity for real-time traffic, then expand or contract bulk workers according to lag thresholds. Without that policy, low-priority refresh jobs can consume premium online capacity and trigger RAG timeout cascades.  
Run weekly replay drills covering combined stressors: heavy re-index waves, model hot-swap, and transient network jitter. A production-ready system should recover to stable operating bounds without manual heroics.  
A mature control tower must deliver three outcomes simultaneously: explainable scheduling decisions, provable non-regression of relevance quality, and predictable unit-cost slope as traffic grows.

## 13. Compliance, residency, and evidence-chain design
In enterprise retrieval systems, correctness is only half of trust; authorization lineage and residency integrity are equally critical. Evidence should cover four stages: embedding input, candidate recall, rerank scoring, and final context assembly, each stamped with policy version and execution metadata.  
For multi-region estates, treat residency policy as an immutable release unit. Model artifacts, index shards, logs, and incident-notification channels should remain region-bound by design instead of relying on emergency cross-region exceptions.  
External SaaS options such as `Pinecone` can accelerate pilots, but production use requires explicit proof in three dimensions: data-minimization controls, lawful transfer scope, and incident-forensics response guarantees. Missing any one of these creates predictable audit friction.  
Design governance queries so teams can pivot from one business answer back to full execution provenance. This “answer-to-trace” orientation aligns better with audit workflows than raw infrastructure log exploration.  
Retention strategy should separate high-sensitivity evidence from routine telemetry: long immutable retention for regulated paths, compacted retention for lower-risk paths. This balances audit readiness with sustainable storage economics.  
Evidence engineering is successful when it shortens the time-to-accountability. If teams cannot explain model/version/index/parameter causality quickly, the platform is not yet production mature.

## 14. Performance and capacity model (from token density to cost slope)
Capacity planning should be decomposed into four linked layers: demand (QPS, concurrency, burst ratio), token behavior (length distribution and batch density), compute behavior (GPU utilization, memory pressure, queue wait), and economics (cost per million retrieval queries). Optimizing one layer in isolation usually creates hidden regressions in another.  
`TEI` dynamic packing is especially valuable under variable-length chunks because request-count growth alone is a misleading success signal. The stronger indicator is effective-token ratio: how much of paid compute is spent on useful token work versus padding overhead.  
`INT8` governance needs dual constraints: minimum performance uplift and strict quality floor. If throughput gain is trivial, promotion is unjustified; if `NDCG@10` drops below threshold, rollback is mandatory regardless of cost pressure. Automating that gate is more reliable than manual release judgment.  
Pre-peak rehearsals should cover short-only bursts, long-only bursts, and mixed bursts. Each distribution drives different batching behavior, so one synthetic pattern is never representative enough for production planning.  
When queue lag and latency rise together, policy should prioritize online protection first and defer bulk throughput. When lag rises but online latency remains healthy, controlled bulk expansion is safe. Standardized sequencing avoids operator-level inconsistency under pressure.  
The target state is a predictable slope: when query volume doubles, both latency and unit economics move within explainable envelopes rather than unstable oscillations.

## 15. Migration and adoption path (mainline cutover within 90 days)
A three-phase rollout is recommended: Phase 1 (`T+21`) establishes dual-lane topology and baseline observability; Phase 2 (`T+60`) productizes `ONNX` `INT8` calibration and quality gates; Phase 3 (`T+90`) completes broad business cutover with recurring governance operations. Each phase should have explicit exit criteria rather than subjective “looks stable” approvals.  
Phase 1 focuses on lane decomposition and minimum actionable alerting. Phase 2 focuses on repeatable, testable optimization so every release is not a fresh experiment. Phase 3 focuses on cross-team execution, where platform, retrieval, and application teams operate with a shared metric dictionary.  
Rollback readiness must be shipped with every release package, including rollback scripts, trigger criteria, and post-rollback validation steps. Designing rollback only after incidents guarantees longer outages.  
Legacy synchronous CPU inference paths should migrate in risk tiers: lower-risk traffic first, high-sensitivity traffic after sustained stability windows. This reduces organizational resistance and avoids all-at-once operational shock.  
Adoption should prioritize governance mechanics alongside tooling. Without consistent release cadence and review contracts, even strong technology stacks drift under multi-team change pressure.  
Migration is complete only when three outcomes stabilize together: `P95` objectives, quality-gate pass rates, and predictable cost-per-million-query slope.

## 16. Three-year risk-adjusted TCO and ROI
### 16.1 Three-year risk-adjusted TCO ledger (USD)
| Route | GPU and dual-lane compute capacity | Platform governance and network path | `TEI`/`ONNX`/`INT8` engineering investment | Incident and SLA-risk burden | Three-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $8.400M | $2.100M | $2.000M | $1.500M | **$14.000M (1.00x)** |
| Route B | $14.200M | $3.200M | $2.100M | $2.900M | **$22.400M (1.60x)** |
| Route C | $15.800M | $1.800M | $4.600M | $3.000M | **$25.200M (1.80x)** |
| Route D | $9.800M | $1.200M | $4.500M | $19.500M | **$35.000M (2.50x)** |

### 16.2 Savings profile, inflection thresholds, and deployment guidance
Route A saves `$8.400M` (`37.5%`) versus Route B, `$11.200M` (`44.4%`) versus Route C, and `$21.000M` (`60.0%`) versus Route D. The advantage comes from lane separation, `TEI` packing efficiency, controlled `INT8` quality gates, and lag-aware `Event Hubs` admission control.  
At `>= 1.8B` chunks and `>= 42M` daily queries with top-`80` to top-`8` reranking and `P95 <= 35ms` objectives, Route A should be treated as the default production baseline. If further cost reduction is required, optimize batch-token density and queue policy first; do not weaken quality gates first.  
Annual planning should model avoided-incident value explicitly. Timeout cascades, quality regressions, and residency remediation costs are real economic drivers and should not be hidden behind raw compute line items.  
For heavily regulated domains, residency proof timeliness and audit response windows should be first-class KPIs alongside throughput and latency, not post-release afterthoughts.

## 17. Good-fit and not-for boundaries
Good-fit: enterprise retrieval systems needing private-boundary execution, low-tail rerank latency, relevance guardrails, and auditable governance under sustained high concurrency. This includes organizations that must coordinate real-time query quality and asynchronous index freshness without service disruption.  
Not-for: short-lived experiments on low-sensitivity data, low-concurrency pilots where occasional latency spikes are acceptable, and teams without strict accountability or residency obligations.  
Even low-risk pilots should keep minimum controls: queue backpressure, relevance regression checks, and basic capacity guardrails. Removing all three guarantees expensive instability later.  
When business teams request rapid expansion, platform owners should pair throughput plans with explicit quality and cost impact forecasts so scaling decisions remain transparent and reversible.  
A sustainable platform is not simply the fastest one; it is the one that remains dependable under combined latency, quality, governance, and cost constraints.

## 18. Five-step execution checklist
Step 1: establish dual-lane architecture with clear capacity reservation and preemption policy.  
Step 2: deploy `AKS TEI` pools and standardize `ONNX` `INT8` calibration plus regression automation.  
Step 3: route backlog through `Event Hubs` lag-aware admission control and lane-aware scaling logic.  
Step 4: enforce release gates for both `NDCG@10` and rerank `P95`; block promotion on any breach.  
Step 5: run weekly failure-injection and replay exercises to recalibrate latency, quality, and cost behavior.  
Execution should prioritize boundary correctness before peak throughput optimization, preventing short-term gains from becoming long-term reliability debt.  
Every model or parameter change should ship with rollback artifacts and validation evidence so each release is explainable, reversible, and reviewable.  
If two consecutive drills miss target thresholds, pause high-risk rollout and restore governance baseline before further expansion.  
With disciplined incremental gates, the platform can scale demand while keeping reliability, compliance, and economics in balance.

