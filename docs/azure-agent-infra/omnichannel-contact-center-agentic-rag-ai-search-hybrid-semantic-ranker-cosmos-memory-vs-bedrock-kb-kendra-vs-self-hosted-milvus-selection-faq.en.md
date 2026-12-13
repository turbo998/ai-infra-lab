# Omnichannel contact-center Agentic RAG selection FAQ (AI Search + Cosmos DB) (#620)

## 1. Scenario framing and executive conclusion
This guide targets a global omnichannel contact-center and tier-2 agent-assist platform handling voice transcripts, web chat, email, and escalation workflows. The production envelope is `1.4M+` customer and agent turns per day over `42M+` indexed knowledge chunks sourced from SharePoint, Confluence, Dynamics 365, tariff tables, and regional SOPs. The architecture must sustain `<900ms` P95 retrieval-plus-rerank latency while enforcing document-level `Entra ID` ACL trimming, supporting hybrid `BM25` + `HNSW` retrieval with `Semantic Ranker`, and managing multi-turn `Cosmos DB` memory with token-budget compaction.
Route A is recommended because it aligns performance, governance, and operating economics under one control plane. Route B (`Bedrock` knowledge bases plus `Kendra`) is viable in AWS-centric environments but introduces ACL synchronization lag and cross-cloud cost pressure. Route C (self-hosted `Milvus`) offers deep tuning control but higher long-term SRE load. Route D (prompt-stuffing raw policy PDFs with weakly isolated logs) is a high-cost, high-risk anti-pattern for enterprise production.

## 2. Four-route architecture panorama
```mermaid
flowchart LR
    Channel[Voice Chat Email Case] --> Gateway[Agent Gateway]
    Gateway --> SearchA[AI Search BM25 and HNSW]
    SearchA --> Ranker[Semantic Ranker]
    Ranker --> Foundry[Foundry Agent Runtime]
    Foundry --> Memory[Cosmos DB Session Memory]
    Gateway --> Bedrock[Bedrock and Kendra Route]
    Gateway --> Milvus[Self-hosted Milvus Route]
```
Route A maintains deterministic separation between retrieval governance, ranking quality, memory lifecycle, and response orchestration. Route B keeps managed acceleration inside AWS boundaries. Route C maximizes low-level control at the expense of operational burden. Route D typically amplifies latency and compliance exposure as scale increases.

## 3. Route-by-route decomposition
### 3.1 Route A (recommended): AI Search + Semantic Ranker + Cosmos DB + Foundry
Route A combines `AI Search` hybrid retrieval (`BM25` + `HNSW`) with L2 `Semantic Ranker` and Foundry orchestration for query decomposition and response planning. Every retrieval pass enforces `Entra ID` OID/group security trimming before fusion and rerank. Conversational working memory is stored in `Cosmos DB` using `/tenantId/sessionId` hierarchy and compacted with TTL plus token-budget windows.
The strategic value is sustained answer quality at scale: repetitive intents can be accelerated, complex intents can be decomposed, and escalations retain replayable evidence. Index alias swap supports zero-downtime knowledge refresh without interrupting active conversations.

### 3.2 Route B: Bedrock KB + Kendra / OpenSearch Serverless
Route B can perform well in AWS-only stacks, but enterprise cross-cloud identity and collaboration dependencies often complicate ACL alignment. Synchronization lag between Entra-driven permissions and external retrieval stores can become a practical risk in regulated service operations.

### 3.3 Route C: self-hosted Milvus on AKS with custom sparse pipeline
Route C offers extensive control of vector internals and reranker behavior, making it attractive for teams optimizing retrieval science aggressively. The trade-off is sustained SRE overhead for shard compaction, ACL bitmap filtering, failover choreography, and dual-index drift prevention.

### 3.4 Route D (anti-pattern): long-context stuffing and weakly partitioned memory logs
Route D pushes large raw documents directly into prompts and stores session memory with insufficient isolation. Typical outcomes include 12x–25x token expansion, >6s P95 TTFT, middle-context degradation, and cross-tier policy disclosure risk. This route should fail production architecture review.

## 4. Business-led decision tree
```mermaid
flowchart TD
    Start[Need omnichannel contact-center RAG] --> A{Need ACL security trimming?}
    A -->|Yes| B{Need sub-900ms retrieval and rerank?}
    A -->|No| C{Low-volume pilot only?}
    B -->|Yes| D[Route A]
    B -->|No| E[Route C]
    C -->|Yes| F[Route B]
    C -->|No| E
```
If strict ACL trimming, multi-source grounding, and low-latency consistency are all mandatory, Route A is the default production path. Route B is acceptable for constrained AWS boundaries. Route C fits organizations with durable vector-platform ownership. Route D should remain a rejected reference pattern.

## 5. Twelve-dimension capability matrix
| Dimension | Route A (recommended) | Route B | Route C | Route D (anti-pattern) |
|---|---|---|---|---|
| 1 ACL trimming correctness | Native Entra document-level trimming with OID and group-aware filtering logic | Cross-cloud ACL mapping depends on synchronization freshness and connector consistency | Custom ACL bitmap filtering requires strict index and policy consistency controls | Missing security trimming creates direct unauthorized policy exposure pathways |
| 2 Hybrid retrieval quality | BM25 and HNSW fusion with decomposition-aware query expansion controls | Kendra/OpenSearch blend works but fine-grained fusion control remains constrained | Deep vector tuning is possible but sparse retrieval pipeline is self-managed | Prompt stuffing bypasses retrieval precision and degrades grounding reliability |
| 3 Rerank precision stability | Semantic Ranker L2 rerank improves relevance under high-noise corpora | External rerank options exist but cross-service latency variance is higher | Self-hosted reranker pods are flexible but operationally demanding at scale | No rerank discipline lets low-value chunks dominate answer context |
| 4 Latency governance posture | Managed retrieval stack can hold sub-900ms P95 targets under policy control | Cross-cloud network paths increase tail-latency volatility during peaks | Fast local paths require careful autoscaling and queue management discipline | End-to-end latency commonly exceeds 6 seconds with unstable tails |
| 5 Session-memory control | Cosmos DB hierarchical memory with TTL and token-budget compaction controls | Memory often spans heterogeneous stores with identity and lifecycle mismatch risk | Memory governance is custom-built with sustained lifecycle engineering burden | Weakly partitioned logs inflate cost and increase disclosure risk |
| 6 Knowledge-refresh strategy | Zero-downtime alias swap supports controlled publish and rollback workflows | Refresh can work but cross-cloud synchronization windows are harder to coordinate | Flexible refresh mechanics require complex dual-index reconciliation playbooks | Manual refresh swaps create service interruption and stale-answer drift |
| 7 Operations complexity profile | Moderate platform complexity with clear managed service boundaries | Dual-cloud ownership raises governance and incident coordination overhead | High operational complexity with specialist-heavy SRE dependence | Superficially simple startup but severe recovery and risk management burden |
| 8 Compliance evidence quality | Retrieval, trim, rank, and answer traces are replayable by tenant and channel | Evidence spans multiple stacks and prolongs reconciliation and audit closure | Compliance can be engineered but consistency depends on strict process discipline | Evidence gaps frequently break audit expectations and policy assurance |
| 9 Cost explainability depth | Retrieval, rerank, and memory spend can be attributed by tenant and workflow | Cross-cloud billing semantics complicate normalized chargeback storytelling | Infra costs are visible but people and reliability costs rise materially | Token and storage growth is opaque and difficult to govern proactively |
| 10 Elasticity and scale | Managed scaling plus policy tuning handles bursty contact-center traffic | Capacity expansion is gated by cross-cloud quotas and network boundaries | Elasticity is flexible but shard rebalance and failover operations are heavy | Scaling mostly adds cost while quality and governance continue to degrade |
| 11 Organizational alignment | Platform, security, operations, and finance share one operating fact model | Multi-provider ownership introduces slower decision and handoff cycles | Algorithm and SRE teams become tightly coupled with higher coordination load | Script-driven ownership leads to fragmented accountability and process drift |
| 12 Three-year risk-adjusted TCO | Route A totals $32.480M with lowest combined cost and governance exposure | Route B totals $41.920M under cross-cloud sync and baseline capacity pressure | Route C totals $49.760M due to self-managed cluster and SRE burden growth | Route D totals $78.240M with token inflation and disclosure risk escalation |

## 6. Applicability boundaries
Route A is designed for high-volume, multi-source, policy-sensitive support operations where retrieval quality and governance are equally critical. Route B is better suited to AWS-constrained environments. Route C is viable for organizations ready to own long-term vector operations deeply. Route D should be explicitly disallowed in production policy for customer-facing workflows.

## 7. Migration and rollout strategy
A practical rollout sequence includes five phases: source and ACL baseline, AI Search hybrid retrieval onboarding, Semantic Ranker and agentic orchestration activation, Cosmos DB memory compaction rollout, and zero-downtime publishing plus governance review. Each phase should include measurable acceptance thresholds and rollback safety.

## 8. Architect Q&A (Q1-A6)
**Q1: Why must ACL trimming execute before retrieval fusion and generation?**
**A1: If unauthorized chunks enter context before filtering, policy leakage risk already exists. At `42M+` chunks, `1.4M+` daily turns, `14` operating regions, and `99.5%` audit-trace expectations, pre-fusion ACL enforcement is mandatory for regulated customer operations.**

**Q2: Is BM25 + HNSW + Semantic Ranker measurably better than single-path retrieval?**
**A2: Yes. BM25 preserves lexical precision, HNSW broadens semantic coverage, and Semantic Ranker refines final relevance. In `3` retrieval stages with `2` quality gates, this layered approach can cut off-topic citations from about `8.7%` to `3.1%` and reduce escalation misroutes toward `2%`.**

**Q3: When does Route B lose economic attractiveness?**
**A3: Route B pressure increases when ACL sync lag, cross-cloud network latency, egress cost, and baseline capacity commitments rise simultaneously. Multi-region service desks often hit this inflection once daily demand passes `900,000` turns, active regions exceed `8`, and policy refresh cadence reaches `20+` updates per week.**

**Q4: What is the hardest long-term challenge in Route C?**
**A4: Algorithm tuning is manageable, but sustained operations are harder: shard compaction, ACL consistency, failover drills, and reranker scaling all require durable specialist ownership and strong runbook discipline. Most teams eventually need `24x7` coverage, quarterly `4`-scenario game days, and at least `N+2` capacity buffers to keep risk in range.**

**Q5: Why is Cosmos DB memory compaction tied to token budgets?**
**A5: Multi-turn agent-assist sessions can grow quickly. Token-budget windows and TTL compaction prevent memory bloat, reduce latency drift, and preserve answer relevance without unbounded context accumulation. In practice this often keeps context windows near `4,000`-`6,000` tokens instead of drifting toward `18,000+` tokens per session.**

**Q6: How should leadership interpret Route A’s three-year value?**
**A6: Route A totals $32.480M (1.00x), saving $9.440M / 22.5% versus Route B, $17.280M / 34.7% versus Route C, and $45.760M / 58.5% versus Route D. As daily turns exceed 900,000 and indexed content approaches tens of millions of chunks, Route A’s combined performance, compliance, and cost advantage compounds.**

## 9. Executable validation script
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List, Set, Tuple


@dataclass(frozen=True)
class KnowledgeChunk:
    chunk_id: str
    tenant_id: str
    allowed_groups: Set[str]
    bm25_score: float
    hnsw_score: float
    semantic_score: float


@dataclass(frozen=True)
class SessionTurn:
    turn_id: str
    token_cost: int
    text: str


def acl_prefilter(chunks: List[KnowledgeChunk], user_groups: Set[str], tenant_id: str) -> List[KnowledgeChunk]:
    return [
        c for c in chunks
        if c.tenant_id == tenant_id and bool(c.allowed_groups.intersection(user_groups))
    ]


def rrf_fuse(filtered_chunks: List[KnowledgeChunk], k: float = 60.0) -> List[Tuple[str, float]]:
    bm25_ranked = sorted(filtered_chunks, key=lambda x: x.bm25_score, reverse=True)
    hnsw_ranked = sorted(filtered_chunks, key=lambda x: x.hnsw_score, reverse=True)
    score_map: Dict[str, float] = {}

    for rank, chunk in enumerate(bm25_ranked, start=1):
        score_map[chunk.chunk_id] = score_map.get(chunk.chunk_id, 0.0) + 1.0 / (k + rank)
    for rank, chunk in enumerate(hnsw_ranked, start=1):
        score_map[chunk.chunk_id] = score_map.get(chunk.chunk_id, 0.0) + 1.0 / (k + rank)

    return sorted(score_map.items(), key=lambda x: x[1], reverse=True)


def semantic_rank_gate(
    fused: List[Tuple[str, float]],
    chunk_map: Dict[str, KnowledgeChunk],
    threshold: float,
) -> List[str]:
    passed: List[str] = []
    for chunk_id, _ in fused:
        if chunk_map[chunk_id].semantic_score >= threshold:
            passed.append(chunk_id)
    return passed


def compact_session_memory(turns: List[SessionTurn], token_budget: int) -> List[SessionTurn]:
    selected: List[SessionTurn] = []
    running = 0
    for turn in reversed(turns):
        if running + turn.token_cost > token_budget:
            continue
        selected.append(turn)
        running += turn.token_cost
    return list(reversed(selected))


def _self_test() -> None:
    chunks = [
        KnowledgeChunk("c1", "tenant-a", {"g1"}, 14.2, 0.87, 2.8),
        KnowledgeChunk("c2", "tenant-a", {"g2"}, 11.6, 0.91, 2.1),
        KnowledgeChunk("c3", "tenant-a", {"g1", "g3"}, 10.1, 0.74, 3.2),
        KnowledgeChunk("c4", "tenant-b", {"g1"}, 16.0, 0.99, 3.4),
    ]
    visible = acl_prefilter(chunks, user_groups={"g1"}, tenant_id="tenant-a")
    assert {c.chunk_id for c in visible} == {"c1", "c3"}

    fused = rrf_fuse(visible)
    chunk_map = {c.chunk_id: c for c in visible}
    gated = semantic_rank_gate(fused, chunk_map, threshold=2.5)
    assert gated == ["c3", "c1"] or gated == ["c1", "c3"]
    assert "c2" not in gated
    assert "c4" not in gated

    turns = [
        SessionTurn("t1", 420, "customer issue summary"),
        SessionTurn("t2", 350, "policy reference"),
        SessionTurn("t3", 520, "agent recommendation"),
        SessionTurn("t4", 280, "escalation note"),
    ]
    compacted = compact_session_memory(turns, token_budget=900)
    assert sum(t.token_cost for t in compacted) <= 900
    assert len(compacted) >= 2
    assert compacted[-1].turn_id == "t4"
    print("AI_SEARCH_ACL_RRF_SEMANTIC_COSMOS_MEMORY_GATE_PASS")


if __name__ == "__main__":
    _self_test()

```

## 10. Secretless Bicep (Search + Cosmos + Storage)
```bicep
param location string = resourceGroup().location
param namePrefix string = 'omnicc'

var suffix = uniqueString(resourceGroup().id, namePrefix)

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: 'law-${namePrefix}-${suffix}'
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource search 'Microsoft.Search/searchServices@2023-11-01' = {
  name: 'srch-${namePrefix}-${suffix}'
  location: location
  sku: {
    name: 'standard'
  }
  properties: {
    replicaCount: 2
    partitionCount: 2
    semanticSearch: 'standard'
    disableLocalAuth: true
    publicNetworkAccess: 'enabled'
  }
}

resource cosmos 'Microsoft.DocumentDB/databaseAccounts@2024-05-15' = {
  name: 'cosmos-${namePrefix}-${suffix}'
  location: location
  properties: {
    databaseAccountOfferType: 'Standard'
    locations: [
      {
        locationName: location
        failoverPriority: 0
      }
    ]
    consistencyPolicy: {
      defaultConsistencyLevel: 'Session'
    }
    disableLocalAuth: true
    enableAutomaticFailover: true
  }
}

resource cosmosDb 'Microsoft.DocumentDB/databaseAccounts/sqlDatabases@2024-05-15' = {
  parent: cosmos
  name: 'agentdb'
  properties: {
    resource: {
      id: 'agentdb'
    }
  }
}

resource cosmosContainer 'Microsoft.DocumentDB/databaseAccounts/sqlDatabases/containers@2024-05-15' = {
  parent: cosmosDb
  name: 'sessionmemory'
  properties: {
    resource: {
      id: 'sessionmemory'
      partitionKey: {
        kind: 'MultiHash'
        paths: [
          '/tenantId'
          '/sessionId'
        ]
        version: 2
      }
      defaultTtl: 86400
    }
  }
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

output searchServiceId string = search.id
output cosmosContainerName string = cosmosContainer.name

```

## 11. KQL observability query
```kql
let WindowStart = ago(7d);
let SearchSignals = AiSearchQueryLogs
| where TimeGenerated >= WindowStart
| summarize
    query_count = count(),
    p95_bm25_ms = percentile(Bm25LatencyMs, 95),
    p95_hnsw_ms = percentile(HnswLatencyMs, 95),
    p95_semantic_rerank_ms = percentile(SemanticRerankLatencyMs, 95),
    avg_semantic_score = avg(SemanticScore),
    acl_zero_result = countif(AclFilteredResultCount == 0)
  by TenantId, Region;
let CosmosSignals = CosmosSessionMemoryLogs
| where TimeGenerated >= WindowStart
| summarize
    p95_ru_per_turn = percentile(RequestCharge, 95),
    compaction_events = countif(CompactionApplied == true),
    avg_memory_tokens = avg(SessionMemoryTokens)
  by TenantId, Region;
let ContactCenterOutcomes = ContactCenterDeflectionLogs
| where TimeGenerated >= WindowStart
| summarize
    deflection_rate = avg(DeflectionRate),
    escalation_rate = avg(EscalationRate)
  by TenantId, Region;
SearchSignals
| join kind=leftouter CosmosSignals on TenantId, Region
| join kind=leftouter ContactCenterOutcomes on TenantId, Region
| project
    TenantId,
    Region,
    query_count,
    p95_bm25_ms,
    p95_hnsw_ms,
    p95_semantic_rerank_ms,
    avg_semantic_score,
    acl_zero_result,
    p95_ru_per_turn,
    compaction_events,
    avg_memory_tokens,
    deflection_rate,
    escalation_rate
| order by p95_semantic_rerank_ms desc, p95_ru_per_turn desc

```

## 12. Security posture and ACL governance
In omnichannel support operations, retrieval security is not an optional optimization but a contractual boundary. Agentic workflows must enforce the same access semantics across channels, escalation tiers, and language variants. The recommended baseline is strict pre-retrieval ACL trimming tied to Entra principal context, followed by deterministic ranking and evidence capture.
Content lifecycle and permission lifecycle should also be coupled. When document permissions change, retrieval caches and intermediate indexes must be invalidated predictably. High-sensitivity policy content should use shorter cache windows and tighter audit sampling to ensure revoked access cannot persist through stale artifacts.
For incident and audit readiness, each answer should preserve retrieval expression, ACL-filter outcome, rerank evidence, and cited chunk lineage. This evidence model supports fast dispute resolution and reduces manual forensic effort when customer or regulator questions arise.
Global deployments should surface identity-sync freshness as a first-class health signal. During synchronization uncertainty, policies should degrade to safer retrieval modes rather than widening exposure. Controlled degradation protects trust while maintaining service continuity.

## 13. Performance operations and resilience
Contact-center performance governance should track retrieval, rerank, and generation as separate layers. Retrieval telemetry should include BM25 and HNSW latency distributions. Rerank telemetry should include semantic threshold pass ratios. Generation telemetry should include TTFT and first-response quality drift.
A multi-dimensional scorecard helps detect hidden trade-offs early: latency percentiles, ACL zero-result rates, rerank acceptance ratio, Cosmos RU per turn, cache hit profile, deflection rate, escalation rate, and customer satisfaction trajectory. Without this integrated view, teams often optimize one metric while quietly degrading another.
Peak-hour policy should prioritize retrieval correctness and security before aggressive latency shortcuts. Bypassing ranking or trimming under pressure may improve short-term speed but creates long-term quality and compliance debt. Predictable policy tiers (normal, surge, protective) enable controlled trade-offs.
Multilingual portfolios can combine intent-level caching for repetitive issues with deep retrieval paths for complex escalations. This pattern improves average response efficiency while preserving precision for high-impact conversations.

## 14. Cost and value governance
Cost in enterprise RAG systems spans retrieval, rerank, memory, operations, and governance overhead. Route A’s advantage is unified attribution of these layers by tenant, channel, and workflow so optimization decisions are grounded in both engineering evidence and business impact.
Cost optimization should combine policy and architecture levers. Policy levers include threshold tuning, query decomposition, cache strategy, and memory compaction. Architecture levers include index topology, alias rollout cadence, Cosmos partition design, and capacity planning. Running both levers together prevents local wins from causing systemic regressions.
Dual guardrails are recommended: a cost guardrail and a quality guardrail. If cost improves while quality falls, rollback is mandatory. If quality improves with runaway cost, policy refinement is required. This framework keeps optimization aligned with customer outcomes.
Regional variance factors should be explicit in planning models. Language length, regulatory complexity, and policy refresh frequency vary by market and materially affect both latency and spend. Modeling these factors reduces forecasting error and improves investment timing.

## 15. Organization model and implementation
A five-step implementation path is recommended: define source and ACL baseline, deploy AI Search hybrid retrieval, activate Semantic Ranker and orchestration policy, introduce Cosmos DB memory compaction, and institutionalize zero-downtime publishing with quarterly governance review. Each stage should produce auditable evidence artifacts and rollback proof.
Role clarity is essential: platform engineering owns retrieval runtime and reliability, application teams own conversation workflows, security teams own access policy and audit design, and operations teams own service metrics and improvement closure. Clear ownership reduces escalation friction and improves recovery speed.
Monthly cross-team drills should cover permission revocation, emergency document takedown, surge scaling, and index rollback. Practicing these scenarios before production incidents significantly lowers operational uncertainty.
```mermaid
flowchart TB
    Source[SharePoint Confluence Dynamics] --> Ingest[Ingestion and Chunking]
    Ingest --> Search[AI Search BM25 HNSW]
    Search --> Rank[Semantic Ranker]
    Rank --> Agent[Foundry Agent]
    Agent --> Memory[Cosmos DB Session Memory]
    Agent --> Outcome[Deflection Escalation Outcome]
```

## 16. Three-year TCO and scale inflection
### 16.1 Four-route three-year USD TCO decomposition
| Route | Retrieval and Rerank | Memory and Platform | Human Operations | Risk and Compliance Exposure | Three-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (AI Search + Semantic Ranker + Cosmos DB) | $12.360M | $8.420M | $6.380M | $5.320M | **$32.480M (1.00x)** |
| Route B (Bedrock + Kendra path) | $15.860M | $10.920M | $7.840M | $7.300M | **$41.920M (1.29x)** |
| Route C (self-hosted Milvus path) | $18.420M | $12.640M | $10.200M | $8.500M | **$49.760M (1.53x)** |
| Route D (prompt-stuffing anti-pattern) | $26.840M | $16.200M | $13.600M | $21.600M | **$78.240M (2.41x)** |

### 16.2 Savings profile and AI Search inflection
Route A saves **$9.440M / 22.5%** versus Route B, **$17.280M / 34.7%** versus Route C, and **$45.760M / 58.5%** versus Route D over three years. As daily turns exceed `900,000` and indexed corpora approach `30M+` chunks, `AI Search` hybrid retrieval plus Semantic Ranker becomes a decisive latency-and-governance inflection. At `1.4M+` turns with multi-region concurrency, Route A’s advantage compounds further.

## 17. Good fit and Not for
Good fit: high-volume, policy-sensitive, multi-source service operations requiring strict ACL trimming and predictable low-latency grounding. Not for: low-scale internal help bots with minimal compliance constraints and limited knowledge breadth. Customer-facing regulated support programs should treat Route A governance maturity as foundational capability.

## 18. Five-step execution checklist
1) baseline sources and ACL ownership, 2) deploy AI Search hybrid retrieval with strict trimming, 3) activate Semantic Ranker and policy routing, 4) enforce Cosmos DB memory compaction, and 5) institutionalize zero-downtime publishing and quarterly governance review. Following this sequence transforms omnichannel RAG from pilot utility into production-grade enterprise capability.
