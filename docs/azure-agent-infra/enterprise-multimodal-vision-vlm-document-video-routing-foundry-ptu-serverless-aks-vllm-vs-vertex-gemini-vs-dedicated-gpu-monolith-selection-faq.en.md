# Enterprise Multimodal Vision Agent Selection FAQ (Foundry PTU + AKS vLLM Cascade) (#626)

## 1. Scenario definition and executive conclusion
This guide targets regulated insurance claims, retail loss-prevention, and manufacturing quality-engineering programs that must process `>= 1.2M` high-DPI (`300 DPI`) scanned pages and `>= 45,000` hours of `1080p` operational video every day. The architecture must sustain visual grounding quality while meeting strict `P95 <= 4.0s` latency commitments, deterministic visual-token controls, and zero cross-cloud PII egress posture.
The core challenge is not model availability; it is production governance. Sending every page and frame to the most expensive frontier endpoint produces uncontrolled cost volatility and queueing collapse, while forcing all workloads through a small model degrades cross-page and multi-frame reasoning quality. Route A solves this by combining `AKS` `vLLM` serving for `Phi-4-multimodal` pre-filtering with `PTU`-backed `GPT-4o` deep reasoning and Serverless burst spillover.
The recommended strategy is therefore a governed multimodal cascade, not a single-model decision. Token budgets, PII controls, route-level SLOs, and FinOps attribution must be treated as first-class architecture contracts. Under sustained enterprise growth, Route A is the only route that keeps quality, cost, and compliance in a stable operating envelope.

## 2. Four-route topology
```mermaid
flowchart LR
    Ingest[300 DPI Scans and 1080p Video Streams] --> Dedup[Phi-4-multimodal Keyframe and Tile Dedup]
    Dedup --> Router[APIM Visual-Token Budget Router]
    Router --> VLLM[AKS vLLM Tier on NC H100]
    VLLM --> PTU[Microsoft Foundry PTU GPT-4o]
    PTU --> Burst[Foundry Serverless Burst Spillover]
    Burst --> Results[Grounding Decisions and Action Plans]
    Results --> Audit[PII Redaction and Audit Ledger]
    Audit --> SRE[SRE and FinOps Control Board]
```

Route A links pre-filtering, tiered routing, inference, and audit into one observable execution plane so cost and latency anomalies can be explained with evidence.
Route B enables fast startup through cross-cloud managed services but increases governance friction around residency, evidence extraction, and incident choreography.
Route C centralizes execution in a dedicated monolithic GPU stack, which looks simple initially but becomes rigid and expensive in Day-2 operations.
Route D removes keyframe and tile controls and should be treated as a prohibited anti-pattern.

## 3. Route decomposition and trade-offs
### 3.1 Route A (Recommended): Azure-native tiered multimodal cascade
Route A uses document tiling, keyframe deduplication, and OCR-confidence triage to keep high-volume routine workloads on `Phi-4-multimodal` hosted through `AKS` `vLLM`, while promoting complex cross-page or multi-frame reasoning cases to `GPT-4o` protected by `PTU` baseline capacity. This is not a generic load-balancer pattern; it is a quality-aware and cost-aware decision fabric.
APIM visual-token budget routing is a mandatory release gate in this route. Budgets are assigned per business unit, workflow class, and risk tier. When budget deviation exceeds threshold, the platform can automatically downshift resolution tiers or sampling posture before SLA collapse propagates.

### 3.2 Route B: Cross-cloud multimodal SaaS with Vertex AI Gemini
Route B adopts `Vertex AI` `Gemini` managed multimodal services and can accelerate pilot readiness. It is often attractive when organizations already operate cross-cloud procurement models and prefer vendor-managed rollout velocity.
In regulated production, however, cross-boundary telemetry retention, legal evidence traceability, and residency controls become persistent operating costs. At multimodal scale, these costs frequently overshadow initial onboarding convenience.

### 3.3 Route C: Dedicated GPU monolith
Route C routes all pages and frames through a single large VLM plane on dedicated `ND H100 v5` capacity. The model path is straightforward, but the platform loses workload discrimination: light tasks and heavy tasks contend for the same expensive queue.
The monolithic architecture also expands deployment blast radius. Weight updates, runtime changes, and dependency upgrades affect the entire path at once, making rollback coarse-grained and release confidence lower under rapid change.

### 3.4 Route D (Anti-pattern): Raw high-resolution token flooding
Route D forwards unfiltered `300 DPI` pages and `30 fps` video frames directly to frontier PAYGO endpoints with no keyframe filtering, no tile gating, and no budget enforcement.
This pattern creates simultaneous latency spikes, token runaway, and quality drift under burst load. Human review queues saturate quickly, and SLA breaches become routine rather than exceptional.

## 4. Selection decision tree
```mermaid
flowchart TD
    Start[Need multimodal claims and video grounding platform] --> A{Daily 300 DPI pages >= 1.2M?}
    A -->|Yes| B{Daily 1080p video hours >= 45000?}
    A -->|No| C{Only short pilot and no strict P95 target?}
    B -->|Yes| D{Need P95 <= 4.0s and zero cross-cloud PII egress?}
    B -->|No| E[Route C]
    C -->|Yes| F[Route C]
    C -->|No| G[Route B]
    D -->|Yes| H[Route A]
    D -->|No| E
```

When production already exceeds high-scale multimodal thresholds, Route A should be selected with mandatory budget, latency, and data-governance guardrails.
Route C can be tolerated only as a temporary bridge with explicit migration deadlines and objective exit criteria.
Route B is viable only when cross-cloud governance, legal review, and evidence lifecycle automation are already mature.
Route D should never be admitted to production.

## 5. Twelve-dimension capability matrix
| Dimension | Route A (Recommended) | Route B | Route C | Route D (Anti-pattern) |
|---|---|---|---|---|
| 1 Visual routing precision | `Phi-4-multimodal` and `GPT-4o` tiering aligns workload complexity with fit-for-purpose inference paths | Managed routing is available but constrained by external service controls | Monolith serves every workload uniformly and wastes high-end GPU cycles | No routing discipline, so expensive endpoints receive indiscriminate traffic |
| 2 P95 latency control | `AKS` `vLLM` absorbs routine volume and stabilizes tail latency before deep-reasoning escalation | Cross-cloud transit introduces variable queue and network behavior | Shared monolith queue suffers contention during peak windows | Tail latency grows nonlinearly under token flooding |
| 3 Visual-token governance | APIM budget controls enforce deterministic per-unit token policies | Billing transparency exists, but cross-cloud transfer and call economics add volatility | Constant high-spec GPU residency raises baseline spend regardless of mix | Token consumption has no deterministic cap and overruns quickly |
| 4 Complex reasoning coverage | `PTU`-backed `GPT-4o` handles hard cross-page and cross-frame reasoning with predictable capacity | `Gemini` capability is strong but governance coupling is heavier | Strong model capability exists but without tiering efficiency | Quality collapses under noisy inputs and unmanaged backlog pressure |
| 5 PII egress control | Zero cross-cloud egress policy can be enforced and audited centrally | Cross-boundary execution increases sovereignty and legal coordination overhead | Localized deployment is possible but governance engineering is heavy | Anti-pattern commonly allows uncontrolled sensitive data propagation |
| 6 Release-gate enforceability | Budget, latency, drift, and residency gates can be enforced as one contract | Gate execution depends on external and internal system choreography | Gates rely on custom scripts and are less deterministic | Release readiness becomes subjective and person-dependent |
| 7 Elastic scaling behavior | `AKS` and `PTU` split steady-state and burst behavior cleanly | Elasticity exists but is constrained by vendor regional limits | Scaling cadence is slower and tightly coupled to monolith economics | Scaling by brute-force concurrency amplifies failure modes |
| 8 Observability consistency | Unified telemetry enables route-level cost, latency, and quality attribution | Metrics require reconciliation across clouds and tools | Single-stack observability exists but lacks rich route-level decomposition | Telemetry is fragmented and weak for root-cause analysis |
| 9 Day-2 operational burden | Initial design effort is higher but steady-state operations are controlled | Hosted operations are lighter, yet governance overhead is persistent | Self-managed monolith requires sustained SRE and GPU platform effort | Operational debt appears quickly despite low entry friction |
| 10 Regression blast radius | Tiered rollout and route-scoped rollback limit regression scope | Provider-driven change cadence can constrain enterprise rollback timing | Monolithic change impacts all workload classes simultaneously | No guardrails means regressions propagate broadly |
| 11 Audit evidence quality | Route decisions and model transitions are replayable and attributable | Cross-boundary evidence extraction introduces lifecycle complexity | Evidence can be retained but upkeep burden is high | Audit evidence is insufficient for regulated review |
| 12 Three-year risk-adjusted total cost | Route A three-year total is $24.000M with strongest control over token exhaustion and SLA risk | Route B three-year total is $40.000M due to cross-cloud spend and governance friction | Route C three-year total is $48.000M due to monolith residency and maintenance load | Route D three-year total is $60.000M due to runaway tokens and breach penalties |

## 6. Fit boundaries and anti-pattern warnings
Route A is the best fit for enterprises that require high-scale multimodal processing, strict sovereignty controls, and deterministic latency commitments at the same time. It is especially effective when multiple business units need one shared governance model without sacrificing workload-specific optimization.
Route B can fit organizations with mature cross-cloud operations and legal/compliance teams that can sustain continuous boundary governance.
Route C can serve as a migration bridge for existing dedicated GPU investments but should not remain the default route once workload diversity increases.
Route D should be explicitly classified as decommission-only architecture debt.
To preserve execution quality, architecture reviews should combine technical scoring, governance scoring, and operating-model scoring. Scale-up should proceed only when all three scores pass threshold.

## 7. Five-step rollout and ownership model
Step one profiles multimodal workload classes and defines route contracts for `Phi-4-multimodal` versus `GPT-4o`. Step two deploys APIM token-budget routing with deterministic overrun actions. Step three operationalizes `AKS` `vLLM` baseline capacity and `PTU`-guarded deep-reasoning throughput with Serverless overflow thresholds. Step four activates multi-window SLO and drift alerts. Step five runs weekly joint FinOps and quality review loops.
Ownership should follow a dual-track model: platform engineering owns runtime and cost controls, application AI teams own quality labels and acceptance thresholds, and security/compliance teams own PII controls plus evidence lifecycle checks.

## 8. Architect Q and A (Q1-A6)
**Q1: Why should we avoid sending every visual workload directly to the most capable frontier endpoint?**
**A1: At `>= 1.2M` document pages and `>= 45,000` video hours per day, brute-force frontier routing creates simultaneous cost and latency instability. A governed cascade preserves quality while protecting budget and queue health, because adaptive tile budgets on `300 DPI` claims packets and perceptual keyframe deduplication on `1080p` streams remove redundant visual tokens before expensive reasoning starts.**

**Q2: How should responsibilities be split between `Phi-4-multimodal` and `GPT-4o`?**
**A2: Place high-frequency pre-filtering, keyframe deduplication, and OCR triage on `Phi-4-multimodal`; route cross-page conflict resolution and multi-frame evidence synthesis to `GPT-4o` protected by `PTU` capacity. Add confidence-threshold bands per workflow so routine packets remain on the fast path while ambiguous visual clusters escalate deterministically instead of oscillating between tiers.**

**Q3: What is the most underestimated long-term cost in Route B with `Vertex AI` `Gemini`?**
**A3: The largest hidden cost is governance choreography: cross-cloud evidence reconciliation, residency validation, legal alignment, and incident response synchronization at sustained scale. Teams frequently underestimate how much engineering time is consumed by proving where frame-level intermediates were stored, how long they persisted, and which tenant policies governed each export path.**

**Q4: Why does Route C remain expensive over a three-year horizon?**
**A4: Monolithic dedicated GPU architecture forces mixed-complexity workloads into one queue, inflating idle burn, upgrade risk, and release friction while reducing adaptation speed. It also removes practical route-level rollback granularity, so a single model or runtime regression can degrade claims extraction, store-camera triage, and quality inspection simultaneously.**

**Q5: How can we prove token-budget controls are truly enforceable in production?**
**A5: Record per-unit budgets, route hit rates, spillover ratios, downgrade actions, and recovery times; wire these into automated release blocks whenever thresholds are exceeded. Include PTU spillover hysteresis windows to prevent burst noise from flipping routes every minute, which otherwise causes avoidable latency jitter and token overshoot.**

**Q6: How should leadership interpret the three-year route economics?**
**A6: Route A totals $24.000M (1.00x), Route B totals $40.000M (1.67x), Route C totals $48.000M (2.00x), and Route D totals $60.000M (2.50x). Route A saves $16.000M / 40.0% versus Route B, $24.000M / 50.0% versus Route C, and $36.000M / 60.0% versus Route D.**

## 9. Deterministic Multimodal Cascade Gate Script
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class VisionShard:
    shard_id: str
    dpi: int
    frames: int
    phi4_tokens: int
    gpt4o_tokens: int
    p95_latency_ms: int
    pii_egress_blocked: bool


def cascade_hit_rate(shards: List[VisionShard]) -> float:
    if not shards:
        return 0.0
    phi4_only = [s for s in shards if s.gpt4o_tokens == 0]
    return round(len(phi4_only) / len(shards), 4)


def token_budget_guard(shards: List[VisionShard], limits: Dict[str, int]) -> Dict[str, float]:
    total_phi4 = sum(s.phi4_tokens for s in shards)
    total_gpt4o = sum(s.gpt4o_tokens for s in shards)
    total = max(total_phi4 + total_gpt4o, 1)
    gpt4o_ratio = round(total_gpt4o / total, 4)
    p95_latency = sorted(s.p95_latency_ms for s in shards)[int(max(len(shards) - 1, 0) * 0.95)]
    return {
        "gpt4o_ratio": gpt4o_ratio,
        "p95_latency_ms": p95_latency,
        "phi4_budget_ok": total_phi4 <= limits["phi4_tokens"],
        "gpt4o_budget_ok": total_gpt4o <= limits["gpt4o_tokens"],
    }


def release_gate(shards: List[VisionShard], limits: Dict[str, int]) -> Dict[str, object]:
    guard = token_budget_guard(shards, limits)
    hit = cascade_hit_rate(shards)
    pii_ok = all(s.pii_egress_blocked for s in shards)
    blocked = (
        (not guard["phi4_budget_ok"])
        or (not guard["gpt4o_budget_ok"])
        or guard["p95_latency_ms"] > 4000
        or guard["gpt4o_ratio"] > 0.38
        or hit < 0.55
        or (not pii_ok)
    )
    return {
        "cascade_hit_rate": hit,
        "gpt4o_ratio": guard["gpt4o_ratio"],
        "p95_latency_ms": guard["p95_latency_ms"],
        "phi4_budget_ok": guard["phi4_budget_ok"],
        "gpt4o_budget_ok": guard["gpt4o_budget_ok"],
        "pii_egress_blocked": pii_ok,
        "release_blocked": blocked,
    }


def _self_test() -> None:
    healthy = [
        VisionShard("a1", 300, 240, 18000, 3200, 3320, True),
        VisionShard("a2", 300, 180, 16000, 0, 3410, True),
        VisionShard("a3", 300, 360, 22000, 0, 2980, True),
        VisionShard("a4", 300, 420, 25000, 0, 3090, True),
    ]
    ok = release_gate(healthy, {"phi4_tokens": 120000, "gpt4o_tokens": 20000})
    assert ok["release_blocked"] is False
    assert ok["p95_latency_ms"] <= 4000

    risky = healthy + [VisionShard("r1", 300, 900, 60000, 42000, 4620, False)]
    bad = release_gate(risky, {"phi4_tokens": 120000, "gpt4o_tokens": 20000})
    assert bad["release_blocked"] is True
    assert bad["gpt4o_budget_ok"] is False
    assert bad["pii_egress_blocked"] is False


if __name__ == "__main__":
    _self_test()
    print("MULTIMODAL_VLM_CASCADE_PTU_VLLM_GATE_PASS")

```

## 10. Secretless Bicep Reference
```bicep
param namePrefix string = 'mm626'
param location string = resourceGroup().location
param aksClusterName string = 'prod-vision-aks'
param foundryAccountName string = 'prod-foundry-account'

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

resource aksCluster 'Microsoft.ContainerService/managedClusters@2024-02-01' existing = {
  name: aksClusterName
}

resource foundryAccount 'Microsoft.CognitiveServices/accounts@2023-05-01' existing = {
  name: foundryAccountName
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
output aksResourceId string = aksCluster.id
output foundryResourceId string = foundryAccount.id

```

## 11. KQL Correlation Query
```kql
let vision = MultimodalInferenceTelemetry
| where TimeGenerated > ago(24h)
| summarize
    phi4_tokens = sum(Phi4Tokens),
    gpt4o_tokens = sum(Gpt4oTokens),
    p95_grounding_ms = percentile(GroundingLatencyMs, 95),
    pages = sum(ScannedPages),
    video_hours = sum(VideoHours)
  by bin(TimeGenerated, 30m), BusinessUnit;
let spillover = FoundryPtuSpilloverTelemetry
| where TimeGenerated > ago(24h)
| summarize ptu_calls = sum(PtuCalls), serverless_calls = sum(ServerlessCalls) by bin(TimeGenerated, 30m), BusinessUnit;
let quality = VisualGroundingQuality
| where TimeGenerated > ago(24h)
| summarize cascade_hit_rate = avg(Phi4CascadeHitRate), wrong_frame_rate = avg(WrongFrameRate) by bin(TimeGenerated, 30m), BusinessUnit;
vision
| join kind=inner spillover on TimeGenerated, BusinessUnit
| join kind=inner quality on TimeGenerated, BusinessUnit
| extend total_calls = ptu_calls + serverless_calls
| extend spillover_ratio = iff(total_calls == 0, 0.0, todouble(serverless_calls) / todouble(total_calls))
| project TimeGenerated, BusinessUnit, pages, video_hours, phi4_tokens, gpt4o_tokens, p95_grounding_ms, cascade_hit_rate, spillover_ratio, wrong_frame_rate
| summarize
    p95_of_p95_grounding_ms = percentile(p95_grounding_ms, 95),
    avg_spillover_ratio = avg(spillover_ratio),
    avg_cascade_hit_rate = avg(cascade_hit_rate),
    total_pages = sum(pages),
    total_video_hours = sum(video_hours)
  by BusinessUnit
| order by p95_of_p95_grounding_ms desc

```

## 12. Platform operating model and cadence
```mermaid
flowchart LR
    Intake[Workload Profiling] --> Tiering[Phi-4-multimodal Cascade Tiering]
    Tiering --> Budget[PTU and Serverless Budget Guard]
    Budget --> Observe[Latency and Grounding SLO Analytics]
    Observe --> Govern[PII and Compliance Governance]
    Govern --> Improve[Weekly FinOps and Model Tuning Loop]
```

Production governance should run on daily checks, weekly optimization cycles, and monthly audit reviews. Token utilization, cascade hit rate, P95 latency, PII egress controls, and human-review load must be monitored on a single board to keep decisions coherent across stakeholders.
Before each model or routing change, run dual-track validation: one track verifies quality and explainability, the other verifies budget and latency envelopes. Expansion should proceed only when both tracks are green.

## 13. Compliance, audit, and forensic chain design
Multimodal compliance is not only text redaction; visual content carries latent sensitive patterns that require layered controls across ingestion, intermediate artifacts, and outputs. A continuous redaction chain is mandatory.
Audit design should make every route decision attributable to policy version, budget policy, model version, and human approval context. This enables defensible explanations during regulator review and customer disputes.
Teams should maintain an evidence integrity score covering traceability, consistency, replayability, and minimum-disclosure fidelity. Persistently low scores should trigger governance refactoring before additional scale expansion.
Policy strictness should also map to workload sensitivity tiers: high-sensitivity flows require full evidence capture, while lower-risk flows may adopt controlled sampling under explicit policy.

## 14. Performance, availability, and resilience metrics
A practical metric stack should cover five layers: intake volume and resolution profile, route behavior and spillover ratios, inference latency distribution, grounding quality drift, and governance adherence. Shared tags and synchronized windows are required for reliable cross-layer attribution.
Resilience testing should include compound-failure drills that combine traffic spikes, model degradation, regional disturbances, and audit pressure. Passing isolated tests is insufficient for enterprise readiness.
Alerting should use multi-window burn-rate logic: 5-minute windows for abrupt failures, 1-hour windows for persistent degradation, and 24-hour windows for systemic drift signals.

## 15. Milestones and migration pacing
Recommended pacing follows `0-30`, `31-90`, and `91-180` day phases. Phase one builds workload taxonomy, cascade rules, and budget policy. Phase two migrates core business units with full audit closure. Phase three scales cross-region operations and institutionalizes resilience drills plus cost optimization.
Every phase needs explicit exit criteria covering latency, quality, budget variance, and evidence completeness. No expansion should proceed when any critical gate remains red.
Adopt shadow-run plus dual-read comparisons during migration so new and legacy routes can be contrasted before final traffic shifts. This reduces rollback risk during high-impact transitions.
Frontline operations should be supported by structured runbooks for visual noise spikes, frame desynchronization, OCR drift, budget surges, and queue oscillation scenarios.

## 16. Three-year risk-adjusted TCO and ROI
### 16.1 Three-year risk-adjusted TCO ledger (USD)
| Route | Multimodal GPU & PTU Serving | Keyframe & Tile Pre-Filter Pipeline | Platform & FinOps Governance Ops | Token Exhaustion & SLA Breach Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $10.200M | $3.800M | $5.400M | $4.600M | **$24.000M (1.00x)** |
| Route B (Vertex AI Gemini Cross-Cloud) | $18.500M | $3.100M | $6.800M | $11.600M | **$40.000M (1.67x)** |
| Route C (Dedicated ND H100 Monolith) | $24.400M | $2.600M | $12.200M | $8.800M | **$48.000M (2.00x)** |
| Route D (Raw High-Res Token Flooding Anti-Pattern) | $28.600M | $1.200M | $6.200M | $24.000M | **$60.000M (2.50x)** |

### 16.2 Savings, inflection thresholds, and deployment guidance
Route A combines `Phi-4-multimodal` pre-cascade absorption with `PTU`-stabilized `GPT-4o` reasoning capacity to keep quality and economics aligned. It saves `$16.000M / 40.0%` versus Route B, `$24.000M / 50.0%` versus Route C, and `$36.000M / 60.0%` versus Route D.
When production reaches `>= 1.2M` high-DPI pages per day, `>= 45,000` video hours per day, and a committed `P95 <= 4.0s` visual grounding target, cascade hit rate, token variance, PTU spillover ratio, and cross-cloud PII egress controls must become hard release gates.

## 17. Good-fit and not-for boundaries
Good-fit scenarios include enterprises operating high-scale multimodal workloads under strict sovereignty controls, deterministic latency SLOs, and long-horizon cost accountability. The route is particularly strong for federated organizations serving claims, store operations, and manufacturing quality flows under one policy system.
Not-for scenarios include one-off demos with no operating team, temporary experiments without governance ownership, and organizations unwilling to enforce budget or audit gates. These conditions usually produce unstable production outcomes.
A quarterly architecture council spanning platform, business, risk, and finance should review route metrics and authorize scaling decisions to prevent local optimization from undermining system resilience.

## 18. Five-step execution checklist
Step one defines multimodal workload classes and sensitivity labels. Step two deploys `AKS` `vLLM` baseline routing and validates `Phi-4-multimodal` hit rates. Step three configures `PTU` capacity plus Serverless spillover and APIM token-governance logic. Step four enables end-to-end observability and replay-grade audit evidence. Step five runs weekly SLO and FinOps retrospectives to iteratively tune route economics and quality.
To prevent policy drift, every routing or budget-rule change should be versioned with rationale, impact assessment, rollback plan, and verification outputs. Versioned governance preserves cross-region consistency as the platform evolves.
