# Enterprise GraphRAG Knowledge Graph Selection FAQ (AI Search + Cosmos DB Gremlin + OneLake) (#628)

## 1. Scenario definition and executive conclusion
This guide targets global supply-chain analytics, M&A ownership tracing, and regulatory investigation programs that require multi-hop reasoning at enterprise scale. The platform must operate over `>= 45M` entities, `>= 280M` directed edges, and `>= 650K` daily analyst and agent queries while maintaining `P95 <= 1.4s` interactive traversal-plus-grounding latency.
At this scale, architecture failure usually comes from governance mismatch rather than retrieval model weakness. Teams can achieve acceptable vector recall for local passages, yet still fail transitive questions spanning suppliers, subtiers, components, plants, SKUs, ownership chains, and sanctions exposure when graph semantics are not first-class.
Route A combines `OneLake` ingestion and entity resolution, `GraphRAG` community summarization, `AI Search` hybrid retrieval with `Semantic Ranker`, and `Cosmos DB` `Gremlin` bounded-hop traversal under one ACL-aware orchestration plane. This unifies reasoning quality, policy enforcement, and cost control into one production contract.

## 2. Four-route topology
```mermaid
flowchart LR
    Ingest[OneLake Delta Parquet Ingestion] --> Entity[GraphRAG Entity Resolution and Leiden Community Summaries]
    Entity --> Search[AI Search BM25 + HNSW + Semantic Ranker]
    Entity --> Graph[Cosmos DB Gremlin 2-3 Hop Traversal]
    Search --> Router[Query Orchestrator]
    Graph --> Router
    Router --> Local[Local GraphRAG Answer with Provenance]
    Router --> Global[Global and DRIFT Community Synthesis]
    Router --> ACL[Entra Group SID ACL Trimming]
    ACL --> Analyst[Analyst and Agent Response]

```

Route A fuses text retrieval, graph traversal, and community synthesis in one orchestrated path with shared ACL semantics.
Route B offers external graph SaaS productivity but introduces split-plane governance and synchronization overhead.
Route C avoids SaaS lock-in but materially increases stateful operations and lifecycle complexity.
Route D relies on flat chunk retrieval and cannot reliably answer high-order relationship questions.

## 3. Route decomposition and trade-offs
### 3.1 Route A (Recommended): Unified Azure hybrid GraphRAG data plane
Route A uses `OneLake` as the governed storage substrate for normalized Delta assets, entity dictionaries, relationship edges, and lineage metadata. `GraphRAG` entity disambiguation and Leiden hierarchy generation produce multi-level community summaries that are indexed into `AI Search` alongside source chunks.
Query orchestration then selects local or global execution plans: local plans anchor on entities and bounded `Gremlin` neighborhood traversals, while global plans aggregate community summaries through map-reduce style synthesis. ACL trimming is evaluated across both planes before answer composition.

### 3.2 Route B: External Neo4j Aura split-plane model
Route B provides rich graph developer ergonomics and mature Cypher tooling, which can accelerate specialist graph workflows. However, documents and vectors often remain in a separate enterprise data/search plane, creating dual-governance overhead.
As edge and query scale increase, consistency lag, cross-boundary policy alignment, and cost volatility become significant operational risks, especially for regulated workloads requiring strict provenance and ACL parity.

### 3.3 Route C: Self-hosted distributed graph cluster on Kubernetes
Route C gives architectural control and can be tuned for specific graph workloads, but the platform team inherits all stateful concerns: metadata quorum operations, compaction spikes, re-clustering orchestration, and ACL synchronization maintenance.
When business units demand frequent schema and policy evolution, self-hosted graph operations can become the pacing bottleneck for release velocity.

### 3.4 Route D (Anti-pattern): Naive flat chunk vector RAG
Route D uses fixed-size chunking and top-k cosine retrieval without graph semantics or community synthesis. It appears efficient for narrow factoid prompts but degrades on transitive dependency analysis and corpus-wide synthesis questions.
Without graph-aware ACL enforcement on derived summaries, Route D also increases cross-document leakage risk in regulated environments.

## 4. Selection decision tree
```mermaid
flowchart TD
    Start[Need enterprise GraphRAG for multi-hop reasoning] --> A{Entities >= 45M and edges >= 280M?}
    A -->|Yes| B{Daily multi-hop queries >= 650K?}
    A -->|No| C{Only small pilot without strict ACL provenance?}
    B -->|Yes| D{Need P95 <= 1.4s and ACL parity across graph and chunks?}
    B -->|No| E[Route C]
    C -->|Yes| F[Route C]
    C -->|No| G[Route B]
    D -->|Yes| H[Route A]
    D -->|No| E

```

When graph cardinality and query demand exceed enterprise thresholds, Route A should be selected with mandatory graph-search ACL parity gates.
Route C may be used for bounded transition windows only when formal decommission milestones are defined.
Route B can fit organizations that accept split-plane governance trade-offs and external control-plane dependencies.
Route D should be excluded from production roadmaps.

## 5. Twelve-dimension capability matrix
| Dimension | Route A (Recommended) | Route B | Route C | Route D (Anti-pattern) |
|---|---|---|---|---|
| 1 Multi-hop reasoning integrity | `GraphRAG` plus bounded `Gremlin` traversal supports explainable 2-3 hop answers | Strong graph querying, but split-plane evidence assembly is heavier | Multi-hop is feasible but operationally expensive | No graph semantics, weak transitive reasoning |
| 2 Text-graph fusion quality | `AI Search` and graph neighborhoods are orchestrated in one ranking flow | Fusion requires extra cross-plane stitching | Fusion is custom and regression-prone | Retrieval-only approach lacks graph reinforcement |
| 3 ACL parity enforcement | Shared SID logic applies to chunks, edges, and summaries | ACL mapping across planes can drift | ACL sync burden is high | Derived content often lacks strict ACL parity |
| 4 Latency controllability | Route orchestration can sustain `P95 <= 1.4s` with bounded-hop plans | Network and sync variability raise tail risk | Stateful jitter and maintenance windows affect tails | Complex questions need iterative retries |
| 5 Scale resilience | Unified data plane enables controlled growth and clear chargeback | SaaS scaling is easy but cost tiers rise sharply | Scaling works but Day-2 toil rises rapidly | Apparent simplicity hides quality collapse risk |
| 6 Community synthesis trust | Leiden summaries remain linked to source graph and chunks | Summary lineage often crosses governance boundaries | Summary lifecycle is custom and brittle | Summary quality degrades without graph context |
| 7 Operational complexity | Higher design rigor early, lower entropy in steady state | Lighter infra ops with persistent governance friction | Highest sustained SRE overhead | Low setup, high downstream incident cost |
| 8 Cost predictability | Compute, retrieval, traversal, and governance can be modeled together | External tiers and transfer paths increase variance | Personnel and platform costs fluctuate widely | Hidden remediation and leakage costs dominate |
| 9 Release-gate automation | Recall, ACL, RU, and latency gates can be enforced in one policy plane | Gates split across systems and teams | Gates are fragmented into custom scripts | Gates are weak or non-deterministic |
| 10 Evidence-chain completeness | Answers can be traced to chunks, edges, and communities | Cross-plane evidence joins are slower | Evidence exists but normalization is costly | Evidence chain is often incomplete |
| 11 Compliance review efficiency | Single-plane telemetry accelerates regulated audit workflows | Audit requires dual-plane stitching and reconciliation | Self-hosted audit tooling must be maintained | Compliance defensibility is weakest |
| 12 Three-year risk-adjusted total cost | Route A three-year total is $16.000M with strongest control over blind spots and leakage | Route B three-year total is $25.000M from split-plane overheads | Route C three-year total is $32.000M from SRE and lifecycle debt | Route D three-year total is $40.000M from reasoning failures and leak risk |

## 6. Fit boundaries and anti-pattern warnings
Route A is the right fit when organizations need consistent multi-hop reasoning, strict authorization parity, and replayable provenance under high query concurrency.
Route B can fit teams prioritizing graph-native developer velocity while accepting external governance coupling.
Route C can serve controlled transition periods but should include explicit maturity gates and exit triggers.
Route D should be treated as a prohibited production anti-pattern for high-stakes reasoning workloads.
Architecture reviews should score reasoning completeness, ACL parity, and provenance integrity together to avoid single-metric optimization failures.

## 7. Five-step rollout and ownership model
Step one defines entity, relationship, and authorization dictionaries. Step two builds `OneLake`-to-`GraphRAG` pipelines with versioned community summaries. Step three deploys `AI Search` plus `Gremlin` orchestration with RU and latency budgets. Step four activates ACL parity checks and leakage alarms. Step five runs weekly quality, cost, and governance optimization cycles.
Data platform teams should own ingestion and index lifecycle, application teams should own orchestration and prompt contracts, and security/compliance teams should own authorization evidence quality.

## 8. Architect Q and A (Q1-A6)
**Q1: Why does flat vector retrieval break for transitive supply-chain and ownership questions?**
**A1: Transitive questions often require `2`-to-`3` hop traversal across `5`, `6`, or `7` entity classes, where passage-level similarity alone is insufficient. Even with local recall near `0.85`, answers can fail when relationship edges are absent from scoring context. `GraphRAG` preserves edge semantics, community context, and source lineage so analysts can validate each inference step rather than trusting isolated chunk matches.**

**Q2: How should `AI Search` and `Gremlin` be orchestrated to satisfy `P95 <= 1.4s` while keeping quality high?**
**A2: Split requests into entity-anchored, community-aggregate, and mixed classes. Entity-anchored requests can prioritize `Gremlin` neighborhoods and then rerank with `Semantic Ranker`; community-aggregate requests can prioritize summary retrieval first. Mixed requests should run parallel branches with soft thresholds at `650ms` and `950ms`, then enforce a hard `1400ms` release guard with controlled fallback templates instead of unbounded waits.**

**Q3: What is the most common ACL parity failure between retrieval and graph planes?**
**A3: A frequent failure is allowing document-level filters to pass while traversal-generated nodes or synthesized summaries retain edges not authorized for the same SID group. The fix is to apply identical group-SID policy logic at chunk filtering, edge expansion, and summary assembly stages, and to emit parity hashes for every answer so security teams can verify that no cross-plane mismatch occurred.**

**Q4: Why does Route B cost accelerate once the graph reaches `>= 280M` edges and query volume exceeds `>= 650K` per day?**
**A4: At that scale, managed graph memory tiers and throughput plans become materially more expensive, while document and vector governance often remain in separate enterprise systems. Teams then pay for dual synchronization, dual observability, and dual authorization reconciliation. The combined technical and organizational overhead frequently exceeds initial licensing assumptions, especially under regulated evidence retention requirements.**

**Q5: What hidden reliability debt appears in self-hosted Route C over time?**
**A5: The debt is primarily operational: compaction-induced tail spikes, metadata quorum maintenance, index rebuild windows, and re-clustering jobs contending with online traffic. If ACL synchronization and lineage capture are not continuously maintained, correctness drifts quietly before incidents become visible. Without sustained SRE capacity and disciplined release engineering, reliability degrades in year two despite acceptable pilot performance in year one.**

**Q6: How should leadership interpret the three-year route economics?**
**A6: Route A totals $16.000M (1.00x), Route B totals $25.000M (1.56x), Route C totals $32.000M (2.00x), and Route D totals $40.000M (2.50x). Route A saves $9.000M / 36.0% versus Route B, $16.000M / 50.0% versus Route C, and $24.000M / 60.0% versus Route D, while materially reducing multi-hop blindness and cross-document leakage exposure.**

## 9. Deterministic GraphRAG Release Gate Script
```python
from __future__ import annotations

from dataclasses import dataclass
from statistics import median
from typing import Dict, List


@dataclass(frozen=True)
class GraphQuery:
    query_id: str
    hops: int
    gremlin_ru: int
    latency_ms: int
    recall_score: float
    acl_leak: bool


def p95_latency_ms(rows: List[GraphQuery]) -> int:
    ordered = sorted(r.latency_ms for r in rows)
    if not ordered:
        return 0
    return ordered[int((len(ordered) - 1) * 0.95)]


def recall_ok(rows: List[GraphQuery], min_recall: float) -> bool:
    if not rows:
        return False
    return median(r.recall_score for r in rows) >= min_recall


def ru_budget_ok(rows: List[GraphQuery], max_ru: int) -> bool:
    return sum(r.gremlin_ru for r in rows) <= max_ru


def acl_gate_ok(rows: List[GraphQuery]) -> bool:
    return all(not r.acl_leak for r in rows)


def release_gate(rows: List[GraphQuery], max_ru: int, min_recall: float) -> Dict[str, object]:
    p95 = p95_latency_ms(rows)
    ru_ok = ru_budget_ok(rows, max_ru)
    rec_ok = recall_ok(rows, min_recall)
    acl_ok = acl_gate_ok(rows)
    blocked = (p95 > 1400) or (not ru_ok) or (not rec_ok) or (not acl_ok)
    return {
        "p95_latency_ms": p95,
        "ru_budget_ok": ru_ok,
        "recall_ok": rec_ok,
        "acl_gate_ok": acl_ok,
        "release_blocked": blocked,
    }


def _self_test() -> None:
    healthy = [
        GraphQuery("q1", 2, 120, 780, 0.89, False),
        GraphQuery("q2", 3, 160, 910, 0.86, False),
        GraphQuery("q3", 2, 140, 990, 0.88, False),
        GraphQuery("q4", 3, 170, 1180, 0.85, False),
    ]
    ok = release_gate(healthy, max_ru=900, min_recall=0.82)
    assert ok["release_blocked"] is False
    assert ok["p95_latency_ms"] <= 1400

    risky = healthy + [GraphQuery("q5", 3, 520, 1860, 0.71, True)]
    bad = release_gate(risky, max_ru=900, min_recall=0.82)
    assert bad["release_blocked"] is True
    assert bad["ru_budget_ok"] is False
    assert bad["acl_gate_ok"] is False


if __name__ == "__main__":
    _self_test()
    print("GRAPHRAG_GREMLIN_AI_SEARCH_ACL_GATE_PASS")

```

## 10. Secretless Bicep Reference
```bicep
param namePrefix string = 'kg628'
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
    isHnsEnabled: true
    accessTier: 'Hot'
  }
}

resource search 'Microsoft.Search/searchServices@2023-11-01' = {
  name: '${namePrefix}-search'
  location: location
  sku: {
    name: 'standard'
  }
  properties: {
    partitionCount: 1
    replicaCount: 1
    hostingMode: 'default'
    publicNetworkAccess: 'disabled'
  }
}

resource cosmos 'Microsoft.DocumentDB/databaseAccounts@2024-08-15' = {
  name: '${namePrefix}-cosmos'
  location: location
  kind: 'GlobalDocumentDB'
  properties: {
    databaseAccountOfferType: 'Standard'
    publicNetworkAccess: 'Disabled'
    disableLocalAuth: true
    minimalTlsVersion: 'Tls12'
    enableAutomaticFailover: false
    locations: [
      {
        locationName: location
        failoverPriority: 0
        isZoneRedundant: false
      }
    ]
    capabilities: [
      {
        name: 'EnableGremlin'
      }
    ]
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

output appInsightsConnectionString string = appInsights.properties.ConnectionString
output sampleAppSetting array = [
  {
    name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
    value: appInsights.properties.ConnectionString
  }
]
output searchServiceName string = search.name
output cosmosAccountName string = cosmos.name

```

## 11. KQL Correlation Query
```kql
let ranker = AiSearchHybridRankerTelemetry
| where TimeGenerated > ago(24h)
| summarize p95_search_ms = percentile(LatencyMs, 95), semantic_hits = countif(RankStage == "SemanticRanker"), vector_hits = countif(RankStage == "HNSW"), bm25_hits = countif(RankStage == "BM25"), search_calls = count() by bin(TimeGenerated, 30m), BusinessUnit;
let gremlin = CosmosGremlinTraversalTelemetry
| where TimeGenerated > ago(24h)
| summarize p95_gremlin_ms = percentile(LatencyMs, 95), ru_total = sum(RequestUnits), hop3_calls = countif(HopDepth == 3), traversals = count() by bin(TimeGenerated, 30m), BusinessUnit;
let acl = GraphAclFilterTelemetry
| where TimeGenerated > ago(24h)
| summarize acl_denies = countif(Decision == "Deny"), leak_alerts = countif(LeakSignal == true), acl_checks = count() by bin(TimeGenerated, 30m), BusinessUnit;
ranker
| join kind=inner gremlin on TimeGenerated, BusinessUnit
| join kind=leftouter acl on TimeGenerated, BusinessUnit
| extend total_calls = search_calls + traversals
| extend deny_rate = iff(acl_checks == 0, 0.0, todouble(acl_denies) / todouble(acl_checks))
| summarize p95_dual_plane_ms = percentile(max_of(p95_search_ms, p95_gremlin_ms), 95), total_ru = sum(ru_total), total_calls = sum(total_calls), total_hop3 = sum(hop3_calls), total_leak_alerts = sum(leak_alerts), avg_deny_rate = avg(deny_rate) by BusinessUnit
| order by p95_dual_plane_ms desc

```

## 12. Platform operating model and cadence
```mermaid
flowchart LR
    Capture[OneLake Capture and Normalization] --> Build[GraphRAG Entity and Community Build]
    Build --> Index[AI Search and Gremlin Index Refresh]
    Index --> Guard[ACL and Lineage Guardrail Verification]
    Guard --> Observe[P95 and RU SLO Observation]
    Observe --> Tune[Weekly FinOps and Quality Tuning]

```

Run daily health checks, weekly optimization cycles, and monthly audit sampling on one integrated GraphRAG dashboard. Retrieval quality, traversal RU consumption, ACL deny rates, and summary drift should be interpreted as one control system.
Every index, clustering, or authorization change should include impact analysis, rollback criteria, and side-by-side replay samples before full rollout.

## 13. Compliance, audit, and forensic chain design
GraphRAG compliance requires proving that derived summaries inherit source permissions. Record source-node sets, source-document sets, ACL outcomes, and trimming actions for every synthesized answer.
Use one SID policy definition across retrieval and traversal layers to prevent semantic divergence. Divergence should trigger immediate governance alerts.
Introduce daily cross-plane parity sampling to compare retrieval-visible and graph-visible answer sets for representative high-risk question classes.
For regulatory scenarios, freeze critical answer evidence snapshots with version metadata so findings remain reproducible across review cycles.

## 14. Performance, availability, and resilience metrics
A practical metric stack should track ingestion growth, clustering runtime, hybrid retrieval behavior, traversal RU pressure, ACL denials, and business-level answer completeness outcomes. Shared labeling and synchronized windows are mandatory for trustworthy root-cause analysis.
Resilience drills should combine index rebuild windows, graph hotspot conditions, ACL policy changes, and query surges to validate compound-failure behavior.
Alerting should use multi-window burn-rate thresholds to distinguish burst failures, sustained regressions, and structural drift.
Capacity plans should also include a business-severity weighting model. High-risk regulatory and cross-entity investigative questions need priority budgets during congestion windows, so the platform preserves critical answer quality rather than applying uniform degradation to all traffic classes.
Introduce latency profiling buckets at `200ms`, `500ms`, `900ms`, and `1400ms`, then map each bucket to likely bottleneck domains: network path, retrieval path, traversal path, and synthesis path. This decomposition improves triage speed and reduces false attribution during incident response.
Finally, pair latency trend reviews with ACL and leakage trend reviews. A release that improves median latency but worsens parity or leakage posture should be treated as a quality regression and paused for remediation.

## 15. Milestones and migration pacing
Use `0-30`, `31-90`, and `91-180` day phases. Phase one establishes dictionaries and policy baselines. Phase two delivers dual-plane orchestration and release gates. Phase three scales globally with FinOps stabilization and operational hardening.
Each phase should enforce gates for `P95 <= 1.4s`, ACL parity, multi-hop answer quality, and RU variance bounds.
Adopt shadow-query and consistency-compare workflows during cutovers so route changes are measured before traffic expansion.
Maintain cross-role incident playbooks that define data, platform, and security responsibilities under degraded conditions.
For multi-region organizations, add a partition-alignment workstream after phase two: normalize entity identifiers, relationship identifiers, and authorization identifiers across regions before high-scale federation. This avoids late-stage merge failures and reduces downstream reconciliation debt.
Add a replay corpus of high-risk investigative questions with expected evidence graphs. Every indexing, clustering, or policy release should run pre/post replay comparisons so semantic drift is caught before user-facing impact.

## 16. Three-year risk-adjusted TCO and ROI
### 16.1 Three-year risk-adjusted TCO ledger (USD)
| Route | Graph, Search & OneLake Indexing Compute | Subgraph ACL Security & Lineage Governance | Graph Schema, Re-Clustering & SRE Ops | Multi-Hop Blindness & Cross-Doc Leak Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $5.400M | $3.000M | $4.100M | $3.500M | **$16.000M (1.00x)** |
| Route B (Neo4j Aura SaaS Split-Plane) | $11.800M | $3.700M | $4.400M | $5.100M | **$25.000M (1.56x)** |
| Route C (Self-Hosted Graph on K8s) | $7.600M | $3.500M | $12.800M | $8.100M | **$32.000M (2.00x)** |
| Route D (Flat Chunk Vector RAG Anti-Pattern) | $2.900M | $1.400M | $6.700M | $29.000M | **$40.000M (2.50x)** |

### 16.2 Savings, inflection thresholds, and deployment guidance
Route A aligns `OneLake`, `AI Search`, `Cosmos DB` `Gremlin`, and ACL parity enforcement into one governed GraphRAG data plane. It saves `$9.000M / 36.0%` versus Route B, `$16.000M / 50.0%` versus Route C, and `$24.000M / 60.0%` versus Route D.
When scale exceeds `>= 45M` entities, `>= 280M` edges, `>= 650K` daily multi-hop queries, and a committed `P95 <= 1.4s` interactive SLA, `Gremlin` RU budgets, ACL parity rates, summary drift thresholds, and dual-plane latency gates must be treated as hard release controls.

## 17. Good-fit and not-for boundaries
Good-fit scenarios include regulated enterprises needing explainable multi-hop reasoning with strict ACL controls and reproducible evidence trails.
Not-for scenarios include one-off demos, teams without governance ownership, and environments unwilling to enforce cross-plane authorization parity.
A quarterly architecture council spanning data, platform, security, and business stakeholders should validate scale decisions against shared quality and governance metrics.
For teams operating under a “ship now, govern later” mindset, define three non-negotiable guardrails: never disable ACL parity sampling, never suppress leakage alerts, and never waive evidence-chain checks for latency-only wins. Violating any guardrail should trigger immediate release rollback or read-only containment.
For mature programs in year two and beyond, run a semiannual graph-semantic health review to detect entity alias collisions, edge-direction drift, summary distortion, and missing cross-document linkage evidence.

## 18. Five-step execution checklist
Step one freezes entity, relationship, and authorization dictionaries. Step two builds governed `OneLake` to `GraphRAG` pipelines. Step three deploys `AI Search` plus `Gremlin` orchestration with RU and latency controls. Step four enforces ACL parity checks and leakage alarms. Step five runs weekly quality-cost-governance retrospectives for continuous hardening.
To prevent semantic drift, every policy or routing change should be versioned with rationale, impact scope, rollback plan, verification evidence, and accountable owner approval.
Operationally, require architecture, data, security, and business sign-off in one release checklist, then complete a cross-role replay audit within `24` hours after each production deployment. Expansion to broader business units should proceed only after all four sign-off tracks are closed.
If the organization plans more autonomous agent actions, validate that each action remains constrained by graph-backed evidence and policy checks. Actions that cannot be evidence-constrained should stay in a human-confirmation lane.
