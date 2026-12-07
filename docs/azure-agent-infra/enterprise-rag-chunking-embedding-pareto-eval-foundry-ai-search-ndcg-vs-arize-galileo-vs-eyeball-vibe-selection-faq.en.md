# Enterprise RAG chunking and embedding Pareto evaluation selection FAQ: Route A (Foundry + Azure AI Search + Bootstrap significance gate + APIM shadow replay, recommended) vs Route B (Arize / Galileo) vs Route C (ad-hoc notebook evaluation) vs Route D (eyeball vibe anti-pattern)

## 1) Executive summary

This guide addresses a production RAG decision that cannot be solved by intuition: selecting chunking, embedding, quantization, and reranking configurations across a three-dimensional Pareto frontier that jointly optimizes quality, latency, and cost.
At `48M` indexed chunks across `19` languages, `1.2B` annual hybrid retrieval queries, and `85` candidate configurations per quarter, any workflow based on tiny samples or subjective spot checks produces systematic decision risk.
Route A combines `Foundry` stratified evaluation, `Azure AI Search` `HNSW` quantization sweeps, and `APIM` shadow replay with alias blue/green cutover, allowing measurable quality gains while preserving release safety and cost discipline.
The objective is to guarantee that every release candidate clears statistical non-inferiority, runtime SLOs, and memory-budget constraints before it can touch production aliases.
This framing converts release decisions from personal judgment into repeatable engineering governance with traceable evidence and deterministic rollback readiness.

## 2) Scenario baseline and decision objectives

The platform baseline includes heterogeneous content types such as FAQs, architecture notes, tabular manuals, code snippets, change logs, and policy text, where chunk boundaries directly affect recall behavior and citation anchor stability.
Each quarter, `85` candidates span `256/512/1024` token chunking, `Matryoshka` dimensions (`3072 -> 1536 -> 1024 -> 512`), `HNSW` graph settings, scalar `int8` or binary quantization, `RRF` fusion, and second-stage reranking.
Release governance requires all candidates to be evaluated on `12,000` stratified multi-hop graded Q-Rels, then filtered by paired `Bootstrap` significance and non-inferiority constraints before any shadow traffic replay.
The product requirement is not merely high average quality; it is robust multilingual behavior, bounded tail latency, explainable cost curves, and alias-level reversibility under operational stress.
The FinOps requirement is explicit: vector RAM growth, search unit pressure, and per-million-query cost must be measured and controlled as first-class release gates.

## 3) Route A architecture decomposition

Route A separates policy governance from runtime execution: the control plane governs candidate lifecycle, significance criteria, release sequencing, and rollback policies, while the data plane runs ingestion, embedding, indexing, replay, and telemetry.
The architecture enforces an evidence-first rule: no candidate can be released without passing offline quality checks, significance tests, shadow traffic comparison, and alias cutover readiness checks.
To keep quarter-over-quarter comparability, golden-set versions, metrics definitions, and release thresholds are version-locked and auditable.
The data plane records chunk hashes, embedding dimensions, quantization modes, and index settings so runtime regressions can be traced to exact candidate lineage.
APIM shadow routing mirrors live traffic into candidate indexes without impacting the primary path, enabling realistic quality and latency comparison before production exposure.
This model minimizes silent regressions in tail languages, table-heavy queries, and citation anchoring while keeping rollout windows controlled and reversible.

### 3.1 Control-plane and data-plane boundaries

The control plane owns policy versions, non-inferiority gates, and accountable approvals, while the data plane executes retrieval chains and emits metric evidence keyed by candidate version.
Boundary discipline ensures every online decision can be traced back to offline proof, and every offline claim can be validated against runtime latency and cost signatures.

### 3.2 Candidate build and evaluation engine

The build engine materializes candidate matrices across chunking, `Matryoshka` dimensions, quantization, and reranking, then computes `nDCG@10`, `Recall@50`, and language-slice robustness on the same golden corpus.
If a candidate regresses on low-resource languages, table-heavy retrieval, or multi-hop reasoning, the release path is blocked and a remediation report is generated automatically.

### 3.3 Statistical gate and release orchestration

The gate uses paired `Bootstrap` (`B=10,000`) with non-inferiority `Delta_nDCG >= -0.005`, requiring statistical confidence and quality floor satisfaction at the same time.
Release orchestration chains shadow replay, latency guardrails, memory budget checks, and alias cutover into a transactional workflow with automatic rollback on failure.

### 3.4 Runtime observability and rollback closure

Runtime telemetry tracks `P95`, recall drift, citation-anchor integrity, and memory headroom to ensure quality improvements are not achieved by hidden operational debt transfer.
When drift exceeds thresholds, alias rollback can be triggered in sub-second time with complete evidence for post-incident analysis and policy refinement.

## 4) Architecture topology and control-plane mapping table

Production RAG governance succeeds only when candidate construction, statistical judgment, release switching, and rollback execution are treated as one continuous engineering system with explicit accountability and replayable evidence.
The control plane must define release authority and pass/fail gates, while the data plane must provide deterministic metric artifacts for each candidate state transition, so decisions remain reproducible under audit and incident pressure.

| Control Domain | Data-Plane Execution | Control-Plane Governance | Accountability and Evidence |
|---|---|---|---|
| 1. Stratified `12,000` Q-Rel golden-set governance | Maintains multilingual, multi-hop, and document-shape stratification with continuous tail-slice refresh cycles. | Locks corpus versioning, sampling contracts, and acceptance criteria to prevent evaluation drift. | Retrieval science lead + data governance owner; evidence includes version hashes, coverage reports, and stratification audits. |
| 2. Candidate chunking and `Matryoshka` embedding build pipeline | Builds `256/512/1024` chunk variants and `3072->1536->1024->512` embeddings with reproducible candidate metadata. | Governs parameter templates, naming contracts, and resource quotas for candidate batches. | Platform engineering lead + MLOps owner; evidence includes build manifests, parameter snapshots, and failure traces. |
| 3. Offline `nDCG@10` / `Recall@50` / `RRF` scoring | Executes unified scoring and language-slice breakdowns on identical Q-Rel baselines for all candidates. | Enforces minimum quality thresholds and requires explainable variance decomposition before approval. | Evaluation owner + domain experts; evidence includes scorecards, error analysis, and replay samples. |
| 4. Paired `Bootstrap` `B=10,000` non-inferiority gate | Computes confidence intervals for candidate deltas and flags statistically unstable improvements. | Applies `p < 0.01` and `Delta_nDCG >= -0.005` release policy as mandatory dual gate. | Statistical review board; evidence includes interval outputs, gate decisions, and signed approvals. |
| 5. Vector RAM and P95 concurrency Pareto filter | Measures memory curves and tail latency under realistic concurrency envelopes for each candidate. | Publishes Pareto filter policy to block high-cost low-yield candidates from release queues. | FinOps lead + SRE lead; evidence includes stress reports, cost curves, and threshold revision history. |
| 6. `APIM` shadow replay and `Azure AI Search` alias cutover | Replays mirrored traffic against candidate indexes and performs atomic blue/green alias swaps. | Governs release windows, rollback authority, and incident communication protocol. | Release manager + on-call reliability owner; evidence includes replay logs, swap audits, and rollback drill artifacts. |
| 7. Post-swap drift telemetry and sub-second alias rollback | Tracks quality, latency, citation stability, and cost drift after swap with continuous anomaly detection. | Maintains alert policy, SLO guards, and automatic rollback criteria with postmortem requirements. | Reliability manager + product owner; evidence includes drift alerts, rollback timelines, and corrective action plans. |

## 5) Twelve-dimension comparison matrix

| Dimension | Route A (Recommended) | Route B (Commercial LLMOps SaaS) | Route C (Small-Sample Notebook Evaluation) | Route D (Eyeball Vibe Anti-Pattern) |
|---|---|---|---|---|
| 1. Evaluation rigor | Stratified golden sets and significance gates produce replayable quality evidence for every release decision. | Strong dashboards and templates exist, but release gates still require substantial integration into platform-native workflows. | Small and unstratified samples generate unstable conclusions and high run-to-run variance. | Subjective spot checks cannot reveal systematic regression risk. |
| 2. Multilingual tail coverage | Tail-language behavior is explicitly measured and governed through language-slice scorecards. | Cross-language visibility is possible, but corpus governance still needs custom implementation discipline. | Main-language bias hides low-resource regressions until customer escalation occurs. | No structured multilingual governance exists before release. |
| 3. Candidate automation | Candidate matrices are built reproducibly with versioned lineage and deterministic parameter snapshots. | Workflow flexibility is high, yet index-build coupling requires additional custom engineering. | Manual scripts and ad-hoc notebooks reduce reproducibility and increase handoff failures. | Production configuration is overwritten directly without isolated candidate lifecycle controls. |
| 4. Statistical confidence | Paired `Bootstrap` and non-inferiority gates suppress false-positive improvements before rollout. | Evaluation support is strong but significance policy enforcement is usually externalized. | Confidence intervals are often absent, so noise is frequently misclassified as signal. | No statistical gate exists to prevent risky releases. |
| 5. Latency and concurrency stability | Offline and shadow replay jointly validate `P95` behavior under realistic load envelopes. | Monitoring quality is good, but multi-system control loops increase operational complexity. | Concurrency effects are weakly modeled and often diverge from production behavior. | Tail latency and timeout exposure remain unmeasured. |
| 6. Memory and cost governance | RAM and $/1M queries are first-class Pareto dimensions in release policy decisions. | Seat and trace pricing can rise rapidly at billion-query scale despite strong observability value. | Vector memory inflection points are usually discovered late after scaling incidents. | High-dimensional defaults create persistent `4x-8x` memory overspend. |
| 7. Release safety | `APIM` shadow replay, alias blue/green cutover, and rollback drills form an end-to-end safety envelope. | Workflow controls are mature, but execution coupling to platform-native cutover paths requires extra work. | Maintenance-window rebuilds and manual swaps introduce avoidable operational exposure. | In-place overwrite strategy creates irreversible release blast radius. |
| 8. Citation-anchor stability | Chunking and reranking are validated against citation-anchor consistency before release approval. | Anchor integrity can be observed, but policy enforcement still depends on team-authored controls. | Anchor regressions are rarely measured and often discovered through customer defects. | Citation integrity degrades silently without pre-release safeguards. |
| 9. Operational observability | Quality, latency, cost, and drift telemetry are linked in one release-governance control surface. | Observability depth is high, yet cross-plane correlation often requires custom data stitching. | Monitoring remains fragmented across scripts and spreadsheets with low diagnostic reliability. | Systematic observability is absent, hiding accumulation of operational risk. |
| 10. Organizational coordination | Evaluation, platform, product, and SRE teams align on shared pass/fail contracts and release authority. | Governance structures are clear, but cross-team execution overhead can remain significant. | Role ownership is diffuse, causing repeated misalignment between evaluation outcomes and release actions. | Decision flow depends on individual judgment rather than durable process. |
| 11. Audit and postmortem readiness | Every release step is evidence-backed and replayable by candidate version and telemetry lineage. | Audit narratives are rich, but closed-loop evidence across external systems may require extra reconciliation. | Postmortems rely on fragmented artifacts and weak causal traceability. | Evidence quality is too poor for defensible root-cause analysis. |
| 12. 3-Year TCO | `$16.380M (1.00x)` with best quality-cost-governance balance under sustained iteration pressure. | `$25.920M (1.58x)` with strong capabilities but materially higher subscription and integration burden. | `$31.440M (1.92x)` with labor drag and recurring correction overhead. | `$52.800M (3.22x)` dominated by outages, waste, and remediation losses. |

## 6) Enterprise case studies and practical constraints

Case study 1: a global semiconductor and industrial field-service copilot with `26M` datasheet and errata chunks compressed embeddings from `3072d float32` to `1024d int8` with `3x` oversampling in `Azure AI Search`, cutting vector RAM by `83.3%` while keeping `nDCG@10` from `0.842` to `0.839` within non-inferiority bounds.
Case study 2: a multinational tax and regulatory legal RAG stack over `22M` clauses in `19` languages used layout-aware table and clause chunking plus `RRF` and `Semantic Ranker`, and blocked a candidate chunker that reduced low-resource language recall by `6.8%` before release.
Both cases show that production value comes from governed iteration loops, not isolated benchmark peaks, because stable release quality depends on statistical confidence, tail-language robustness, and deterministic rollback capacity.
Case 1 emphasizes memory economics under extreme scale, while Case 2 emphasizes multilingual legal precision, yet both require the same control-plane discipline: evidence-first release, explicit risk thresholds, and replayable decision lineage.

## 7) Formula set, capacity model, and risk exposure

Ranking quality formulas: `DCG@10 = sum_{i=1}^{10} (2^{rel_i} - 1) / log2(i + 1)` and `nDCG@10 = DCG@10 / IDCG@10`, ensuring normalized comparability across candidate rankers.
Vector memory formula: `RAM_vec = N_chunks * (d * B_elem + M_hnsw * 8) * replicas`, used to detect capacity inflection points under dimensionality and graph-degree changes.
Pareto dominance predicate: candidate A dominates B when A is no worse on `nDCG@10`, `Recall@50`, `P95`, RAM, and query cost while being strictly better on at least one axis.
Paired `Bootstrap` confidence gate computes candidate deltas and enforces non-inferiority through interval logic plus policy thresholds (`B=10,000`, `p < 0.01`, `Delta_nDCG >= -0.005`).
Risk exposure modeling should combine quality drift probability, tail-latency breach rate, and rollback execution delay so release economics reflect real incident impact instead of static benchmark snapshots.
Capacity planning must include concurrency bursts, indexing windows, and multilingual traffic seasonality to avoid under-provisioned release decisions that look safe only under average load.

## 8) Six deep-dive questions and answers (Q1..Q6)

**Q1**: Why is stratified Q-Rel governance mandatory instead of optional for enterprise RAG release decisions?
**A**: Because `12,000` graded multi-hop Q-Rels expose language, intent, and document-shape heterogeneity that tiny samples miss; without stratification, a release can appear to improve average quality while quietly degrading tail-language retrieval and table-intensive evidence lookup in production-critical regions.
Operational note: teams should publish per-language and per-document-shape score deltas alongside global means so governance reviewers can detect hidden regressions before release approval.

**Q2**: Why must chunking and `Matryoshka` embedding decisions be evaluated with index and reranker settings together?
**A**: Chunk boundaries, embedding dimensionality, quantization, graph topology, and reranker behavior interact nonlinearly; isolated benchmarking of a single layer hides joint-system effects, so end-to-end candidate packs are required to prevent offline-online quality divergence.
Operational note: candidate reports should include interaction plots across chunk size, embedding dimension, and quantization mode to prevent false attribution of gains to one parameter.

**Q3**: What practical value does paired `Bootstrap` add beyond threshold-based pass/fail scoring?
**A**: It quantifies uncertainty under repeated sampling and separates true gains from noise; at high release cadence, this prevents unstable candidates from passing by chance and dramatically reduces expensive rollback churn and cross-team disputes, especially when 2 similar candidates differ by only 0.003 to 0.006 nDCG points.
Operational note: confidence-interval width should be tracked over time, because widening intervals often indicate sampling drift or unstable relevance labeling quality.

**Q4**: Why are `Arize` and `Galileo` valuable but insufficient as sole release governors in this scenario?
**A**: They provide excellent evaluation and observability layers, but enterprise release control still needs tight coupling to `Azure AI Search` capacity behavior, alias cutover mechanics, and `APIM` shadow routing to guarantee deterministic production safety at `1.2B` annual-query scale.
Operational note: many teams use these suites as supervisory overlays while retaining platform-native cutover controllers and rollback ownership in the core release pipeline.

**Q5**: How can teams reduce vector RAM while preserving ranking quality and operational latency?
**A**: By jointly optimizing dimensionality reduction, quantization, oversampling, and reranking under Pareto constraints, then validating each candidate against quality, latency, and memory budgets before alias activation; memory savings without controlled validation usually shift risk into retrieval quality regressions.
Operational note: RAM reduction targets should be paired with minimum recall and citation-anchor constraints so capacity wins never mask correctness degradation in regulated workflows.

**Q6**: Why is Route D especially dangerous despite appearing fast and lightweight at first glance?
**A**: Eyeball-only checks over `10-20` queries cannot represent multilingual and multi-hop production behavior; in-place overwrites remove rollback safety, causing silent recall drops, anchor breakage, memory bloat, and live outage risk that becomes visible only after customer impact, often within the first 24 to 48 hours after release.
Operational note: once in-place overwrite is used without alias isolation, forensic recovery time increases sharply because baseline and candidate evidence are no longer cleanly separable.

## 9) Deterministic runtime guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from math import log2


@dataclass(frozen=True)
class ParetoPoint:
    ndcg10: float
    recall50: float
    p95_ms: float
    ram_gb: float
    usd_per_million_queries: float


@dataclass(frozen=True)
class RagParetoEvalAliasReleaseGuard:
    min_recall50: float = 0.900
    max_p95_ms: float = 280.0
    max_ram_gb: float = 1400.0
    ndcg_non_inferiority_delta: float = -0.005
    bootstrap_p_limit: float = 0.01

    def dcg_at_10(self, rel: list[int]) -> float:
        rel10 = rel[:10]
        return sum(((2 ** r) - 1) / log2(i + 2) for i, r in enumerate(rel10))

    def ndcg_at_10(self, rel: list[int], ideal_rel: list[int]) -> float:
        dcg = self.dcg_at_10(rel)
        idcg = self.dcg_at_10(ideal_rel)
        if idcg == 0:
            raise AssertionError("IDCG@10 cannot be zero")
        return dcg / idcg

    def dominates(self, a: ParetoPoint, b: ParetoPoint) -> bool:
        better_or_equal = (
            a.ndcg10 >= b.ndcg10
            and a.recall50 >= b.recall50
            and a.p95_ms <= b.p95_ms
            and a.ram_gb <= b.ram_gb
            and a.usd_per_million_queries <= b.usd_per_million_queries
        )
        strictly_better = (
            a.ndcg10 > b.ndcg10
            or a.recall50 > b.recall50
            or a.p95_ms < b.p95_ms
            or a.ram_gb < b.ram_gb
            or a.usd_per_million_queries < b.usd_per_million_queries
        )
        return better_or_equal and strictly_better

    def assert_non_inferiority(self, delta_ndcg: float, bootstrap_p: float) -> None:
        if delta_ndcg < self.ndcg_non_inferiority_delta:
            raise AssertionError(f"nDCG non-inferiority violation: {delta_ndcg:.4f}")
        if bootstrap_p >= self.bootstrap_p_limit:
            raise AssertionError(f"Bootstrap p-value too high: {bootstrap_p:.4f}")

    def assert_operational_limits(self, candidate: ParetoPoint, alias_ready: bool) -> None:
        if candidate.recall50 < self.min_recall50:
            raise AssertionError(f"Recall@50 below minimum: {candidate.recall50:.4f}")
        if candidate.p95_ms > self.max_p95_ms:
            raise AssertionError(f"P95 latency exceeds ceiling: {candidate.p95_ms:.2f}ms")
        if candidate.ram_gb > self.max_ram_gb:
            raise AssertionError(f"Vector RAM exceeds budget: {candidate.ram_gb:.2f}GB")
        if not alias_ready:
            raise AssertionError("Azure AI Search alias cutover readiness is false")


def _run_self_test() -> None:
    guard = RagParetoEvalAliasReleaseGuard()
    baseline = ParetoPoint(ndcg10=0.842, recall50=0.924, p95_ms=236.0, ram_gb=1338.0, usd_per_million_queries=38.4)
    candidate = ParetoPoint(ndcg10=0.839, recall50=0.921, p95_ms=228.0, ram_gb=226.0, usd_per_million_queries=25.7)
    assert guard.dominates(candidate, ParetoPoint(ndcg10=0.830, recall50=0.910, p95_ms=248.0, ram_gb=410.0, usd_per_million_queries=32.1))
    guard.assert_non_inferiority(delta_ndcg=(candidate.ndcg10 - baseline.ndcg10), bootstrap_p=0.0039)
    guard.assert_operational_limits(candidate, alias_ready=True)
    print("RagParetoEvalAliasReleaseGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for RAG evaluation control-plane resources')
param prefix string = 'rag-pareto'

@description('Deployment region')
param location string = resourceGroup().location

@description('API Management service name')
param apimName string

@description('Storage account name for evaluation evidence')
param storageAccountName string

var lawName = '${prefix}-law'
var kvName = toLower(replace('${prefix}-kv-${uniqueString(resourceGroup().id)}', '_', '-'))

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 180
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource lawTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: '${law.name}/RagParetoAudit_CL'
  properties: {
    retentionInDays: 180
    totalRetentionInDays: 730
    schema: {
      name: 'RagParetoAudit_CL'
      columns: [
        { name: 'TimeGenerated', type: 'datetime' }
        { name: 'CandidateId_s', type: 'string' }
        { name: 'Ndcg10_d', type: 'real' }
        { name: 'Recall50_d', type: 'real' }
        { name: 'P95Ms_d', type: 'real' }
      ]
    }
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' existing = {
  name: apimName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output apimResourceId string = apim.id
output keyVaultUri string = keyVault.properties.vaultUri
output storageResourceId string = storage.id
```

## 11) Audit join query (KQL)

```kql
let offlineEval =
    RagOfflineEval_CL
    | where TimeGenerated > ago(14d)
    | project eval_candidate = tostring(CandidateId_s), eval_ndcg10 = todouble(Ndcg10_d), eval_recall50 = todouble(Recall50_d), eval_time = TimeGenerated;
let runtimeLatency =
    RagRuntimeLatency_CL
    | where TimeGenerated > ago(14d)
    | project run_candidate = tostring(CandidateId_s), run_p95 = todouble(P95Ms_d), run_ram = todouble(VectorRamGb_d), run_time = TimeGenerated;
offlineEval
| join kind=fullouter runtimeLatency on $left.eval_candidate == $right.run_candidate
| extend merged_candidate = coalesce(eval_candidate, run_candidate)
| extend merged_ndcg10 = coalesce(eval_ndcg10, 0.0)
| extend merged_recall50 = coalesce(eval_recall50, 0.0)
| extend merged_p95 = coalesce(run_p95, 0.0)
| extend merged_ram = coalesce(run_ram, 0.0)
| project-away run_candidate
| summarize
    latest_offline = max(eval_time),
    latest_runtime = max(run_time),
    best_ndcg10 = max(merged_ndcg10),
    avg_recall50 = avg(merged_recall50),
    avg_p95 = avg(merged_p95),
    max_ram = max(merged_ram)
  by merged_candidate
| order by best_ndcg10 desc, avg_p95 asc
```

## 12) Mermaid: control and data flow

```mermaid
flowchart TB
    A[Stratified golden set governance] --> B[Chunking and Matryoshka embedding build]
    B --> C[Offline nDCG@10 and Recall@50 scoring]
    C --> D[Bootstrap significance and Pareto filter]
    D --> E[APIM shadow replay and Azure AI Search alias cutover]
```

## 13) Mermaid: release sequence

```mermaid
sequenceDiagram
    participant PM as Search Platform PM
    participant Foundry as Foundry Eval Factory
    participant Search as Azure AI Search
    participant APIM as APIM Shadow Router
    participant SRE as Release SRE
    PM->>Foundry: Submit 85 candidate configs and golden Q-Rels
    Foundry->>Search: Run HNSW and quantization sweep
    Search-->>Foundry: Return nDCG@10, Recall@50, P95, RAM
    Foundry->>APIM: Approve candidates passing Bootstrap gate
    APIM->>SRE: Trigger alias blue/green swap with rollback guard
```

## 14) Mermaid: candidate lifecycle state machine

```mermaid
stateDiagram-v2
    [*] --> CandidateBuilt
    CandidateBuilt --> OfflineScored
    OfflineScored --> BootstrapPassed
    BootstrapPassed --> ShadowReplayed
    ShadowReplayed --> AliasReady
    AliasReady --> Released
    Released --> DriftMonitored
    DriftMonitored --> [*]
```

## 15) Decision tree (Good fit versus Not for)

The two case studies confirm that enterprise RAG success depends on governed iteration loops that optimize quality, latency, and cost together while preserving release reversibility and evidence traceability.
- Good fit: organizations running multilingual, high-volume retrieval where candidate updates are frequent and release mistakes carry broad customer impact.
- Good fit: teams adopting `Azure AI Search` with `Matryoshka`, `HNSW`, and quantization strategies that require repeatable cross-metric governance.
- Good fit: platforms that must combine statistical confidence, shadow replay, and alias rollback into one production release transaction.
- Not for: temporary prototype efforts that lack stable golden sets, sustained evaluation ownership, or release automation investment.
- Not for: teams that rely on maintenance-window rebuilds and cannot execute deterministic shadow validation before production swaps.
- Not for: operating models that accept subjective eyeball scoring as a substitute for significance-tested quality governance.
Governance boards should explicitly separate candidate quality eligibility from release readiness eligibility so strong offline metrics cannot bypass runtime safety checks.
Quarterly reviews should package quality deltas, capacity movement, blocked-candidate root causes, and rollback drill outcomes into one shared operating narrative.

## 16) Three-year TCO and ROI ledger

### 16.1 Six-column three-year cost ledger (USD Million)

| Route | Compute and Runtime | Platform and Ops | Manual and Governance Ops | Regression and Outage Rework Loss | Three-Year Total |
|---|---:|---:|---:|---:|---:|
| Route A (Foundry + Search + APIM) | `$5.400M` | `$3.780M` | `$3.420M` | `$3.780M` | **`$16.380M (1.00x)`** |
| Route B (Arize / Galileo SaaS) | `$8.640M` | `$5.520M` | `$5.040M` | `$6.720M` | **`$25.920M (1.58x)`** |
| Route C (Notebook plus small samples) | `$4.080M` | `$5.340M` | `$11.700M` | `$10.320M` | **`$31.440M (1.92x)`** |
| Route D (Eyeball plus in-place overwrite) | `$3.360M` | `$7.920M` | `$8.640M` | `$32.880M` | **`$52.800M (3.22x)`** |

### 16.2 ROI interpretation and sensitivity

Route A saves `$15.060M` versus Route C and `$36.420M` versus Route D over three years while materially reducing release incident tail risk.
As candidate volume, concurrency pressure, and multilingual coverage grow, routes without significance gates and deterministic rollback exhibit nonlinear rework cost expansion.
ROI analysis should therefore include confidence quality, release failure probability, rollback execution speed, and memory scaling behavior rather than relying on score-only narratives.

## 17) Five-phase execution roadmap

1. Phase 1: Day 0–30, establish `12,000` stratified golden-set governance, metric contracts, and candidate lineage identifiers; Exit Gate: audited baseline reproducibility.
2. Phase 2: Day 31–60, implement chunking, embedding, quantization, and indexing candidate build automation; Exit Gate: reproducible build success and deterministic snapshots.
3. Phase 3: Day 61–90, deploy paired `Bootstrap` significance and Pareto filtering policies; Exit Gate: statistical decision SLA and approval workflow validation.
4. Phase 4: Day 91–135, integrate `APIM` shadow replay with `Azure AI Search` alias blue/green cutover and rollback drills; Exit Gate: controlled swap and rollback timing compliance.
5. Phase 5: Day 136–180, operationalize drift governance, quarterly FinOps reviews, and blocked-candidate learning loops; Exit Gate: two consecutive release cycles without major regression.

## 18) Day-0 and Day-2 checklist plus sources

- [ ] Day-0: verify stratified corpus coverage, language balance, and multi-hop difficulty distribution against governance baseline.
- [ ] Day-0: verify candidate build manifests, parameter snapshots, and index lineage are fully replayable by candidate ID.
- [ ] Day-0: verify aligned collection windows for `nDCG@10`, `Recall@50`, `P95`, RAM, and query-cost observations.
- [ ] Day-0: verify paired `Bootstrap` outputs include `B=10,000`, confidence intervals, and non-inferiority decision artifacts.
- [ ] Day-2: verify APIM shadow replay coverage includes both head and tail-language traffic patterns without production side effects.
- [ ] Day-2: verify `Azure AI Search` alias swap and rollback can be executed in sub-second control-loop response time.
- [ ] Day-2: verify post-release drift alert thresholds, escalation routes, and on-call response contracts are active and tested.
- [ ] Day-2: verify cost ledger and capacity trajectories remain consistent with `16.380/25.920/31.440/52.800` totals.
- [ ] Day-2: verify blocked-candidate diagnostics include sampling context, parameter deltas, and concrete remediation actions.
- [ ] Day-2: verify cross-team retrospective outcomes are translated into next-cycle experimental design updates.
Source labels (English):
- official_docs: platform references for `Azure AI Search`, `Foundry`, `APIM`, vector retrieval, and `HNSW` operations.
- anonymized_reported: enterprise release and rollback governance patterns from large-scale knowledge retrieval programs.
- measured: local offline scoring, shadow replay, latency stress, and alias cutover rehearsal evidence.
- synthetic: sensitivity projections across dimensionality, quantization, concurrency, and cost envelopes.
