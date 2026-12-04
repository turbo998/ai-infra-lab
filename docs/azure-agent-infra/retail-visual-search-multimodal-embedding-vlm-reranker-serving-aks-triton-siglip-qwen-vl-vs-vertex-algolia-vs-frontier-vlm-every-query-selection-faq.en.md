# Retail Visual Search Multimodal Embedding and Tiered GPU Serving Selection FAQ (Triton · SigLIP · Qwen2.5-VL · Azure AI Search)

## 1) Executive summary

Global omnichannel retail has moved beyond keyword-only discovery into camera-first commerce. In a production environment with `80M+` active SKUs, peak `4,500 QPS`, and strict end-to-end `P95 < 180 ms`, the architectural challenge is not just model quality. The real challenge is balancing relevance fidelity, latency discipline, cost control, inventory correctness, and safety governance at the same time.

The recommended architecture is Pattern A: a tiered serving design on `AKS` where Stage-1 performs high-throughput multimodal retrieval using `Triton`, `TensorRT`, and `SigLIP`, backed by `Azure AI Search` HNSW vector index retrieval; only high-ambiguity requests are promoted to Stage-2 `Qwen2.5-VL` reranking. This strategy keeps the bulk of traffic on deterministic low-latency execution while preserving high-accuracy disambiguation for the minority of difficult queries.

Compared with commercial search SaaS, this design typically offers stronger control over retrieval/rerank logic and tighter latency integration with Azure-native inventory and commerce systems. Compared with offline caption/tag plus lexical search, it handles subtle visual differences more reliably. Compared with “frontier VLM on every query,” it avoids predictable latency violations and multimodal token-cost spikes.

## 2) Scenario and operating boundaries

The scenario is a global retail platform spanning fashion, home furnishing, and marketplace inventory, where users initiate “Snap-to-Shop” visual discovery from mobile clients and shopping assistants. The platform must resolve silhouette, texture, pattern, and color affinity while enforcing in-stock eligibility and filtering unsafe or counterfeit-risk content in real time.

Four boundaries are mandatory:  
1. **Safety boundary**: every visual query must pass content-safety checks.  
2. **Catalog trust boundary**: merchant and item risk policy must prevent counterfeit exposure.  
3. **Latency boundary**: estimated path latency must satisfy SLA budget before execution.  
4. **Governance boundary**: global ranking canary cutovers must require dual accountable approval.  

Without these boundaries, large-scale visual search can generate impressive demos but unstable commerce outcomes. With these boundaries, it becomes a reliable conversion engine.

## 3) Four enterprise implementation patterns

### 3.1 Pattern A (recommended): Stage-1 vector retrieval plus confidence-gated Stage-2 reranking

Pattern A allocates compute by uncertainty instead of by default. Stage-1 uses `Triton` and `TensorRT` accelerated `SigLIP` embeddings and HNSW retrieval in `Azure AI Search` to produce candidate pools quickly. Confidence and margin signals then decide whether a request needs Stage-2 `Qwen2.5-VL` reranking.

This architecture creates a practical operating envelope: high throughput and deterministic baseline latency for most queries, plus selective high-fidelity disambiguation for ambiguous visual cases. Because reranking is invoked only when needed, both cost and queue pressure remain controllable.

Operationally, the guard layer unifies safety, inventory, latency, and governance checks into deterministic outcomes, reducing ad-hoc release behavior.

### 3.2 Pattern B: commercial retail search SaaS (`Vertex` / `Algolia`)

Pattern B can speed up initial deployment with integrated merchandising controls and managed UX features. It is often attractive for teams optimizing for fast kickoff and minimal platform engineering.

At sustained high volume, however, per-query economics, catalog-sync overhead, and cross-system latency can become material constraints. Fine-grained control over visual weighting and enterprise-specific risk gating may also require additional integration layers.

For organizations with strict in-house SLA and risk-governance obligations, these trade-offs should be modeled explicitly rather than assumed away.

### 3.3 Pattern C: CPU batch captioning plus lexical BM25 retrieval

Pattern C emphasizes low operational complexity by generating offline tags and querying via lexical search. It can function for coarse catalog navigation and non-time-critical workflows.

Its limitations are structural: delayed index freshness, weak handling of subtle visual semantics, and inability to preserve quality under fast-moving assortments. New SKU onboarding and rapid inventory shifts often expose this architecture’s lag.

At scale, the cost of missed relevance and stale availability frequently outweighs the apparent compute savings.

### 3.4 Pattern D (anti-pattern): frontier VLM invoked on every query

Pattern D appears straightforward—use one powerful multimodal model for every request. In production, it is typically unsustainable at high QPS due to tail-latency inflation, queue contention, and runaway multimodal token cost.

When combined with weak inventory/safety gates, this pattern can return unavailable or policy-risk results, creating direct conversion loss and trust erosion.

## 4) Layered reference architecture

A resilient retail visual-search platform should separate six layers:  
1. **Ingestion layer**: image capture, preprocessing, dedupe, and session metadata controls.  
2. **Embedding layer**: `Triton` + `TensorRT` accelerated `SigLIP` inference services.  
3. **Retrieval layer**: `Azure AI Search` HNSW vector recall with shard-aware routing.  
4. **Rerank layer**: `Qwen2.5-VL` selective reranking for ambiguous candidate sets.  
5. **Policy gate layer**: safety, counterfeit risk, inventory, latency, and canary governance checks.  
6. **Observability layer**: percentile latency, rerank trigger ratio, stock-pass ratio, and cost telemetry.  

This decomposition avoids coupling the whole system to the slowest model path and supports independent scaling, rollback, and threshold tuning per layer.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A (tiered GPU serving + gated rerank) | Pattern B (Vertex / Algolia commercial path) | Pattern C (offline tag + lexical search) | Pattern D (every-query frontier VLM) |
|---|---|---|---|---|
| 1. End-to-end latency stability | Deterministic main path with bounded rerank share keeps tail latency controlled | Usable baseline but cross-system latency can vary with integration topology | Coarse retrieval can be fast but relevance retries increase user wait | High probability of multi-second tail latency at scale |
| 2. Fine-grained visual relevance | Two-stage design captures subtle texture, silhouette, and pattern distinctions | Visual quality can be strong but deep weighting customization may be constrained | Subtle visual nuance is frequently lost in tag abstractions | Model quality can be high but production consistency is fragile |
| 3. Cost predictability | Most traffic stays on low-cost retrieval, rerank spend is policy-bounded | Query and sync economics can rise steeply with peak traffic | Lower direct compute but higher opportunity loss from weak relevance | Token and GPU spend can escalate disproportionately |
| 4. Inventory correctness | Real-time inventory gates can block unavailable candidates before response | Inventory integration is possible but freshness enforcement varies | Batch-driven freshness lag causes stock mismatch exposure | Without strict gating, unavailable items appear in results |
| 5. Safety governance | Safety checks are front-loaded with deterministic block semantics | Safety features exist but policy depth depends on configuration surface | Real-time safety response is weak in batch-centric flows | Explainability and escalation control are weaker under saturation |
| 6. Counterfeit-risk control | Merchant risk filters can be enforced before final ranking output | Integrations are feasible but may add control-plane complexity | Static lists update too slowly for dynamic risk environments | Elevated probability of risky merchant exposure |
| 7. Peak concurrency resilience | Queue and rerank gates preserve throughput under burst conditions | Capacity can scale but costs and dependencies increase | CPU throughput can hold but quality degrades first | Congestion amplifies rapidly under peak burst load |
| 8. Tunability and experimentation | Margin gates, trigger thresholds, and rerank budget are controllable | Tunability is available but some internals remain opaque | Optimization room is narrow and iteration cycles are slow | Tuning cost is high and behavior can remain unstable |
| 9. Blue/green index migration safety | Controlled cutover and rollback can be linked to approval policy | Release controls exist but cross-platform rollback is harder | Migration validation is often manual and delayed | Rollback blast radius can be large if failures occur |
| 10. Multi-region expansion | Retrieval/rerank layers scale independently by region and shard | Expansion is possible with rising cost and coupling overhead | Region sync and freshness consistency become difficult | Regional scale multiplies latency and cost pressure |
| 11. Conversion explainability | Stage contribution is measurable for iterative relevance tuning | Explainability depends on platform transparency depth | Insights are mostly lexical and coarse-grained | Ranking rationale is harder to operationalize at scale |
| 12. Three-year total TCO | **$2.000M (1.00x)** with strongest quality-latency-cost balance | **$3.800M (1.90x)** with higher SaaS and integration overhead | **$4.200M (2.10x)** with accumulating quality and freshness losses | **$6.400M (3.20x)** with severe SLA and cost penalties |

## 6) Recommendation and anti-pattern warning

Pattern A is the preferred architecture for high-scale retail visual search because it aligns compute intensity with uncertainty rather than applying maximum model cost universally. It produces stronger relevance where ambiguity exists while preserving deterministic performance where ambiguity does not.

Anti-pattern warning: never default to heavy multimodal reranking for all traffic. In high-QPS commerce environments, this approach predictably violates latency budgets and erodes unit economics.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0: establish business KPIs, latency/cost safety rails, inventory freshness contract, and policy ownership model.  
Day 1: deploy Stage-1 embedding and vector recall path (`Triton`/`SigLIP` + `Azure AI Search`) with full observability.  
Day 2: enable confidence-gated Stage-2 `Qwen2.5-VL` reranking, inventory and safety gates, and governance-controlled canary release flow.  

During rollout, maintain four synchronized dashboards: relevance quality, latency percentiles, serving cost, and risk/safety outcomes. Optimization should only proceed when all four move in the intended direction.

## 8) Architecture decision Q&A (Q1-Q6)

Q1: Why must `image_content_safety_passed=False`, `merchant_counterfeit_ip_flagged=True`, or `catalog_embedding_space_aligned=False` produce `403`?  
A1: Because these are hard-stop risk conditions that invalidate trust or retrieval correctness before ranking can begin.

Q2: Why does `object_crop_confidence < 0.45` or `in_stock_candidate_count <= 0` produce `422`?  
A2: These indicate insufficient query quality or no purchasable candidates, so the system should not emit unstable or misleading results.

Q3: Why should `estimated_p95_latency_ms > 180.0` also return `422`?  
A3: The path is predicted to violate SLA and should be rejected or rerouted before customer-visible degradation occurs.

Q4: Why does high `vlm_reranker_kv_cache_util` or rerank inflight overflow return `429`?  
A4: Because rerank capacity is entering congestion conditions where unthrottled traffic can trigger cascading latency collapse.

Q5: Why does canary cutover without both approvals return `202`?  
A5: It indicates the release request is valid in principle but requires dual accountable authorization before execution.

Q6: How should teams use status-code distributions for continuous optimization?  
A6: Track weekly `403/422/429/202/200` mix, rerank trigger ratio, stock-pass ratio, safety intercept ratio, and conversion deltas. If `422` and `429` rise together for two consecutive weeks, pause expansion and remediate candidate quality and serving capacity before resuming.

Additional operating targets should include `P95 < 180 ms`, rerank trigger share `<18%`, out-of-stock exposure `<0.2%`, counterfeit-risk leakage `<0.05%`, and platform availability `>=99.95%`, validated over both `7` day and `30` day windows.

Teams should also add two governance indicators to the review packet: cross-team response time and root-cause completeness. When `429` and `422` rise in the same peak window, the on-call group should classify whether the primary driver is candidate quality drift, inventory freshness lag, reranker saturation, or safety-policy over-blocking, then attach a bounded remediation plan with measurable acceptance criteria. This converts observability signals into accountable operational action instead of leaving incidents as unowned dashboard noise.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math


@dataclass(frozen=True)
class Decision:
    status_code: int
    decision: str
    rationale: str


class RetailVisualSearchTieredServingGuard:
    """Deterministic guard for tiered multimodal retail visual-search serving."""

    @staticmethod
    def _require_bool(name: str, value: bool) -> None:
        if not isinstance(value, bool):
            raise TypeError(f"{name} must be bool")

    @staticmethod
    def _require_int(name: str, value: int) -> None:
        if isinstance(value, bool) or not isinstance(value, int):
            raise TypeError(f"{name} must be int")

    @staticmethod
    def _require_float(name: str, value: float) -> None:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise TypeError(f"{name} must be float")
        fv = float(value)
        if math.isnan(fv) or math.isinf(fv):
            raise ValueError(f"{name} must be finite")

    def evaluate(
        self,
        *,
        image_content_safety_passed: bool,
        merchant_counterfeit_ip_flagged: bool,
        catalog_embedding_space_aligned: bool,
        object_crop_confidence: float,
        in_stock_candidate_count: int,
        estimated_p95_latency_ms: float,
        max_sla_latency_ms: float = 180.0,
        vlm_reranker_kv_cache_util: float = 0.0,
        max_kv_cache_util: float = 0.88,
        inflight_vlm_rerank_requests: int = 0,
        max_inflight_reranks: int = 200,
        global_ranking_canary_cutover: bool = False,
        search_relevance_lead_approved: bool = False,
        merchandising_director_approved: bool = False,
        min_crop_confidence: float = 0.45,
    ) -> Decision:
        self._require_bool("image_content_safety_passed", image_content_safety_passed)
        self._require_bool("merchant_counterfeit_ip_flagged", merchant_counterfeit_ip_flagged)
        self._require_bool("catalog_embedding_space_aligned", catalog_embedding_space_aligned)
        self._require_float("object_crop_confidence", object_crop_confidence)
        self._require_int("in_stock_candidate_count", in_stock_candidate_count)
        self._require_float("estimated_p95_latency_ms", estimated_p95_latency_ms)
        self._require_float("max_sla_latency_ms", max_sla_latency_ms)
        self._require_float("vlm_reranker_kv_cache_util", vlm_reranker_kv_cache_util)
        self._require_float("max_kv_cache_util", max_kv_cache_util)
        self._require_int("inflight_vlm_rerank_requests", inflight_vlm_rerank_requests)
        self._require_int("max_inflight_reranks", max_inflight_reranks)
        self._require_bool("global_ranking_canary_cutover", global_ranking_canary_cutover)
        self._require_bool("search_relevance_lead_approved", search_relevance_lead_approved)
        self._require_bool("merchandising_director_approved", merchandising_director_approved)
        self._require_float("min_crop_confidence", min_crop_confidence)

        if global_ranking_canary_cutover and (
            search_relevance_lead_approved != merchandising_director_approved
        ):
            raise ValueError("global canary cutover requires dual-approval parity")

        if (
            (not image_content_safety_passed)
            or merchant_counterfeit_ip_flagged
            or (not catalog_embedding_space_aligned)
        ):
            return Decision(
                403,
                "BLOCK_UNSAFE_OR_MISALIGNED_QUERY",
                "Image safety failed, merchant counterfeit/IP risk flagged, or embedding space alignment is invalid.",
            )

        if (
            object_crop_confidence < min_crop_confidence
            or in_stock_candidate_count <= 0
            or estimated_p95_latency_ms > max_sla_latency_ms
        ):
            return Decision(
                422,
                "REJECT_LOW_CONFIDENCE_OR_NO_STOCK_OR_SLA_RISK",
                "Crop confidence too low, no in-stock candidates, or estimated latency exceeds SLA budget.",
            )

        if (
            vlm_reranker_kv_cache_util > max_kv_cache_util
            or inflight_vlm_rerank_requests > max_inflight_reranks
        ):
            return Decision(
                429,
                "THROTTLE_RERANKER_CAPACITY",
                "Reranker KV cache or inflight request pressure exceeded configured limits.",
            )

        if global_ranking_canary_cutover and not (
            search_relevance_lead_approved and merchandising_director_approved
        ):
            return Decision(
                202,
                "ESCALATE_DUAL_APPROVAL_REQUIRED",
                "Global ranking canary cutover requires dual approval from relevance and merchandising owners.",
            )

        return Decision(
            200,
            "APPROVE_TIERED_VISUAL_SEARCH_SERVING",
            "Stage-1 retrieval and selective Stage-2 reranking satisfy safety, SLA, capacity, and governance checks.",
        )


if __name__ == "__main__":
    guard = RetailVisualSearchTieredServingGuard()

    r1 = guard.evaluate(
        image_content_safety_passed=False,
        merchant_counterfeit_ip_flagged=False,
        catalog_embedding_space_aligned=True,
        object_crop_confidence=0.90,
        in_stock_candidate_count=120,
        estimated_p95_latency_ms=95.0,
    )
    assert r1.status_code == 403

    r2 = guard.evaluate(
        image_content_safety_passed=True,
        merchant_counterfeit_ip_flagged=False,
        catalog_embedding_space_aligned=True,
        object_crop_confidence=0.30,
        in_stock_candidate_count=120,
        estimated_p95_latency_ms=95.0,
    )
    assert r2.status_code == 422

    r3 = guard.evaluate(
        image_content_safety_passed=True,
        merchant_counterfeit_ip_flagged=False,
        catalog_embedding_space_aligned=True,
        object_crop_confidence=0.80,
        in_stock_candidate_count=80,
        estimated_p95_latency_ms=120.0,
        vlm_reranker_kv_cache_util=0.91,
        max_kv_cache_util=0.88,
    )
    assert r3.status_code == 429

    r4 = guard.evaluate(
        image_content_safety_passed=True,
        merchant_counterfeit_ip_flagged=False,
        catalog_embedding_space_aligned=True,
        object_crop_confidence=0.80,
        in_stock_candidate_count=80,
        estimated_p95_latency_ms=120.0,
        global_ranking_canary_cutover=True,
        search_relevance_lead_approved=False,
        merchandising_director_approved=False,
    )
    assert r4.status_code == 202

    r5 = guard.evaluate(
        image_content_safety_passed=True,
        merchant_counterfeit_ip_flagged=False,
        catalog_embedding_space_aligned=True,
        object_crop_confidence=0.80,
        in_stock_candidate_count=80,
        estimated_p95_latency_ms=120.0,
        vlm_reranker_kv_cache_util=0.65,
        inflight_vlm_rerank_requests=40,
        max_inflight_reranks=200,
    )
    assert r5.status_code == 200

    try:
        guard.evaluate(
            image_content_safety_passed=1,
            merchant_counterfeit_ip_flagged=False,
            catalog_embedding_space_aligned=True,
            object_crop_confidence=0.80,
            in_stock_candidate_count=80,
            estimated_p95_latency_ms=120.0,
        )
        raise AssertionError("strict bool check failed")
    except TypeError:
        pass

    try:
        guard.evaluate(
            image_content_safety_passed=True,
            merchant_counterfeit_ip_flagged=False,
            catalog_embedding_space_aligned=True,
            object_crop_confidence=float("nan"),
            in_stock_candidate_count=80,
            estimated_p95_latency_ms=120.0,
        )
        raise AssertionError("NaN check failed")
    except ValueError:
        pass

    try:
        guard.evaluate(
            image_content_safety_passed=True,
            merchant_counterfeit_ip_flagged=False,
            catalog_embedding_space_aligned=True,
            object_crop_confidence=0.80,
            in_stock_candidate_count=80,
            estimated_p95_latency_ms=120.0,
            global_ranking_canary_cutover=True,
            search_relevance_lead_approved=True,
            merchandising_director_approved=False,
        )
        raise AssertionError("dual-approval invariant failed")
    except ValueError:
        pass

    print("RetailVisualSearchTieredServingGuard: all assertions passed.")
```

## 10) Policy input and decision output sample (JSON)

```json
{
  "request_id": "snap-to-shop-2026-12-06-wave-01",
  "image_content_safety_passed": true,
  "merchant_counterfeit_ip_flagged": false,
  "catalog_embedding_space_aligned": true,
  "object_crop_confidence": 0.79,
  "in_stock_candidate_count": 96,
  "estimated_p95_latency_ms": 142.5,
  "max_sla_latency_ms": 180.0,
  "vlm_reranker_kv_cache_util": 0.62,
  "max_kv_cache_util": 0.88,
  "inflight_vlm_rerank_requests": 54,
  "max_inflight_reranks": 200,
  "global_ranking_canary_cutover": true,
  "search_relevance_lead_approved": true,
  "merchandising_director_approved": true,
  "min_crop_confidence": 0.45,
  "expected_status_code": 200,
  "expected_decision": "APPROVE_TIERED_VISUAL_SEARCH_SERVING"
}
```

## 11) Audit and observability query (KQL)

```kql
let lookback = 24h;
RetailVisualSearchServingGuard_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(VisualQueryId) and isnotempty(CatalogIndexShardId)
| project
    TimeGenerated,
    VisualQueryId = tostring(VisualQueryId),
    CatalogIndexShardId = tostring(CatalogIndexShardId),
    StatusCode,
    Decision,
    ObjectCropConfidence = todouble(ObjectCropConfidence),
    InStockCandidateCount = toint(InStockCandidateCount),
    EstimatedP95LatencyMs = todouble(EstimatedP95LatencyMs),
    VlmRerankerKvCacheUtil = todouble(VlmRerankerKvCacheUtil)
| join kind=fullouter (
    RetailVisualSearchRuntimeTelemetry_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(VisualQueryId) and isnotempty(CatalogIndexShardId)
    | project
        VisualQueryId = tostring(VisualQueryId),
        CatalogIndexShardId = tostring(CatalogIndexShardId),
        SafetyPassed = tobool(SafetyPassed),
        CounterfeitFlagged = tobool(CounterfeitFlagged),
        EmbeddingAligned = tobool(EmbeddingAligned),
        InventoryGatePass = tobool(InventoryGatePass),
        TelemetryTimeGenerated = TimeGenerated
) on VisualQueryId, CatalogIndexShardId
| project-away VisualQueryId1, CatalogIndexShardId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend SafetyState = coalesce(tostring(SafetyPassed), "UNKNOWN")
| summarize
    TotalEvaluations = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95CropConfidence = percentile(ObjectCropConfidence, 95),
    P95EstimatedLatencyMs = percentile(EstimatedP95LatencyMs, 95),
    P95KvCacheUtil = percentile(VlmRerankerKvCacheUtil, 95)
    by bin(TimeGenerated, 30m), DecisionText, SafetyState
| order by TimeGenerated desc
```

## 12) Mermaid: Stage-1 retrieval and Stage-2 gated reranking

```mermaid
flowchart LR
    A[Mobile Snap Query] --> B[Triton SigLIP Embedding]
    B --> C[Azure AI Search HNSW Recall]
    C --> D[Margin Confidence Gate]
    D -- Low Ambiguity --> E[Direct Ranked Results]
    D -- High Ambiguity --> F[Qwen2.5-VL Reranker]
    F --> G[Inventory and Safety Gate]
    G --> E
```

## 13) Mermaid: blue/green embedding index cutover and rollback

```mermaid
flowchart TD
    A[Build New Embedding Index] --> B[Offline Recall Validation]
    B --> C[Canary Traffic 5%]
    C --> D{SLA and Conversion Pass}
    D -- Yes --> E[Promote to 100%]
    D -- No --> F[Rollback to Previous Index]
    E --> G[Archive and Monitor]
```

## 14) Mermaid: safety, inventory, and merchant-risk gate chain

```mermaid
flowchart LR
    A[Incoming Image] --> B[Image Content Safety]
    B --> C[Counterfeit Merchant Filter]
    C --> D[Real-Time Inventory Gate]
    D --> E[Serving Guard Decision]
    E --> F[Response or Block]
```

## 15) Decision tree and ROI framework

The first decision branch is user experience commitment. If the business requires `P95 < 180 ms` at sustained high concurrency, default all-query heavy reranking should be excluded early. The second branch is catalog complexity. If assortments include subtle visual distinctions, selective high-fidelity reranking is required. The third branch is governance maturity. If inventory and risk controls must be real-time and accountable, release gating must be policy-driven rather than ad-hoc.

A practical ROI framework should include conversion lift benefit, serving-cost optimization, risk-avoidance benefit, and platform operating cost. Conversion lift comes from better relevance ranking and reduced false positives. Cost optimization comes from selective reranking and bounded heavy-model usage. Risk-avoidance benefit comes from suppressing unsafe and counterfeit exposures. Operating cost includes GPU compute, index refresh, observability, and governance workflows.

Model ROI across two regimes: steady-state traffic and campaign-peak traffic. Steady-state optimization focuses on per-query economics; peak optimization focuses on SLA breach probability and queue-protection effectiveness. Programs that optimize only one regime tend to fail when traffic shape changes.

## 16) Three-year TCO and sensitivity analysis

### 16.1 Three-year TCO baseline (USD)

| Pattern | Triton/SigLIP Tier-1 Embedding Serving & Azure AI Search Recall | Qwen2.5-VL Selective Reranker, Inventory Gate & Safety Orchestration | Commercial Search SaaS Fees (Vertex / Algolia) & Integration Operations | SLA Breach, Out-of-Stock Exposure & Risk Item Remediation Cost | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.760M | $0.580M | $0.420M | $0.240M | **$2.000M (1.00x)** |
| Pattern B | $0.340M | $0.460M | $2.580M | $0.420M | **$3.800M (1.90x)** |
| Pattern C | $0.320M | $0.740M | $0.540M | $2.600M | **$4.200M (2.10x)** |
| Pattern D | $2.840M | $0.620M | $0.340M | $2.600M | **$6.400M (3.20x)** |

### 16.2 Sensitivity analysis (rerank trigger ratio, KV cache pressure, and inventory freshness)

When rerank trigger ratio drifts above design limits, both cost and latency tails rise quickly.  
When KV cache utilization remains near threshold, rerank throughput stability degrades and queue pressure accelerates.  
When inventory freshness worsens, relevance quality alone cannot prevent “found but not purchasable” outcomes.  

Track trigger ratio, latency percentiles, stock-pass ratio, and risk intercept ratio over rolling `7` day windows. If two or more indicators rise for `2` consecutive windows, tighten gate thresholds and initiate capacity and policy review before reopening traffic growth.

## 17) Five-step implementation guide

Step 1: align business metrics and policy guardrails across relevance, latency, inventory, and safety stakeholders.  
Step 2: deploy Stage-1 `Triton`/`SigLIP` embedding serving and `Azure AI Search` vector recall.  
Step 3: enable confidence-gated Stage-2 `Qwen2.5-VL` reranking with explicit trigger and concurrency budgets.  
Step 4: enforce inventory, safety, and merchant-risk gates as deterministic pre-response controls.  
Step 5: operationalize blue/green index rollout with dual approval, rollback drills, and ongoing threshold calibration.  

Each step should define measurable acceptance criteria and named accountability. Sustainable retail visual search requires governed repeatability, not ad-hoc peak-time intervention.

## 18) Good fit vs Not for summary

**Good fit:** high-scale retail and marketplace platforms requiring low-latency visual discovery, subtle attribute discrimination, and strict inventory/safety enforcement; organizations that need controllable unit economics and explicit governance around ranking changes; teams operating continuous experimentation with accountable release controls.

**Not for:** low-frequency static catalogs without real-time inventory dependency; organizations lacking GPU serving and observability ownership; systems that treat heavy multimodal reranking as an unconditional default path without capacity gates.

Bottom line: the strongest production architecture is tiered retrieval plus selective reranking plus deterministic business guardrails. This combination protects customer experience, economics, and trust simultaneously.
