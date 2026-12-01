# Enterprise Model-Tier Cascading and Frugal Routing Selection FAQ

## 1) Executive Summary

A global enterprise AI platform serving `45M+` monthly agentic and enterprise Copilot requests across `28` business lines faces a split profile: `~68%` routine classification/extraction/summarization/structured tool-parameter tasks and `~32%` complex legal-financial multi-hop reasoning plus code/policy verification. A single-tier model strategy cannot optimize cost, latency, quality, and compliance simultaneously. Production-grade routing requires calibrated confidence, schema validation, and explicit escalation logic.

Recommended Pattern A is `Azure AI Foundry Model Router + Fine-Tuned Phi-4 / GPT-4.1-mini Fast Tier + Shared PTU GPT-4.1 / o4-mini Frontier Escalation Cascade (Behind APIM AI Gateway)`, with three-year TCO **`$1.280M + $0.980M + $0.540M + $0.200M = $3.000M (1.00x)`**.  
Pattern B: **`$1.520M + $1.240M + $0.520M + $0.380M = $3.660M (1.22x)`**; Pattern C: **`$1.740M + $1.460M + $0.490M + $0.480M = $4.170M (1.39x)`**; Pattern D: **`$1.420M + $2.180M + $0.390M + $0.930M = $4.920M (1.64x)`**.

Conclusion: quality-preserving frugal routing requires fast-tier containment for routine requests, deterministic escalation for low-confidence or high-stakes requests, and dual-verification controls for regulated decisions.

## 2) Business Scenario and Boundary Conditions

The routing challenge is not simply “send traffic to cheaper models.” The real challenge is preserving decision quality while keeping most low-risk volume in lower-cost tiers. Many enterprises unlock early savings with mini models, then lose those gains at scale due to weak confidence calibration, broken schema contracts, and under-specified escalation policy.

In this scenario, `68%` routine requests can remain in the fast tier and `32%` require frontier reasoning. The hard boundaries are: when to escalate, when geo spillover is allowed, and when dual verification is mandatory. Without explicit boundaries, routing quality oscillates between over-escalation (cost spikes) and under-escalation (silent quality regressions and downstream rework).

Required guardrails:
- fast-tier responses must pass structured schema validation;
- low-confidence fast-tier decisions must escalate;
- cross-geo spillover is blocked when residency is locked;
- PTU saturation handling must honor budget and spillover governance;
- regulated high-stakes decisions require dual verification.

## 3) Four Mainstream Enterprise Architecture Patterns

### 3.1 Pattern A (Recommended): Foundry Router + Fast SFT/Mini + Frontier PTU Cascade

This architecture executes routine traffic on fast SFT/mini models and escalates low-confidence or high-risk requests to frontier PTU models. Combined with schema contracts and verification workflows, it protects quality while materially reducing token cost and routine P95 latency.

### 3.2 Pattern B: RouteLLM + AKS Multi-Pool vLLM Self-Hosted Routing

This design offers deep model-weight control and custom classifier flexibility. At enterprise scale, however, multi-pool GPU fragmentation, idle off-peak utilization, and specialized SRE demand increase total ownership cost.

### 3.3 Pattern C: 100% Frontier Direct Routing on PAYGO or Single-Tier PTU

This design minimizes router complexity and preserves top-tier reasoning quality. It is structurally expensive because routine turns consume frontier tokens and often incur significantly higher latency.

### 3.4 Pattern D (Anti-Pattern): Static Prompt-Length/Regex Small-Model Routing

This design lacks calibrated confidence and schema-aware escalation, allowing high-stakes requests to remain trapped on under-capable tiers. Failures are often silent until business outcomes degrade.

## 4) End-to-End Reference Layering

Recommended six-layer decomposition:
1. **Ingress governance layer**: tenant quotas, residency constraints, sensitivity tags;
2. **Routing policy layer**: confidence calibration and escalation decisioning;
3. **Model execution layer**: fast tier plus frontier PTU/PAYGO cascade;
4. **Structured validation layer**: schema guards and tool-parameter integrity checks;
5. **High-stakes verification layer**: dual-verification and adjudication workflow;
6. **Observability and audit layer**: KQL tracing, cost attribution, policy-version lineage.

This decomposition turns model invocation from ad hoc dispatch into a governed production control plane.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: Foundry Router + Fast Tier + Frontier Cascade | Pattern B: RouteLLM + AKS vLLM Multi-Pool | Pattern C: 100% Frontier Single-Tier | Pattern D: Static Regex Small-Model Routing |
|---|---|---|---|---|
| 1) Routine traffic retained in low-cost tier | `62%–78%` | `55%–72%` | `0%` | `70%+` but high misrouting risk |
| 2) High-stakes escalation hit rate | `93%–98%` | `88%–95%` | `100%` | `40%–70%` |
| 3) Structured tool-parameter success rate | `97%–99%` | `94%–98%` | `96%–99%` | `75%–90%` |
| 4) Routine-path TTFT P95 | `0.6s–1.4s` | `0.8s–1.8s` | `1.8s–3.5s` | `0.5s–1.2s` |
| 5) Complex-path TTFT P95 | `1.8s–3.2s` | `2.0s–3.8s` | `1.9s–3.4s` | `0.9s–2.1s` with quality trade-off |
| 6) Token-cost efficiency | High | Medium-high | Low | Medium-low |
| 7) Residency-safe governance depth | High | Medium-high | Medium | Low |
| 8) Policy auditability | High | Medium-high | Medium | Low |
| 9) Day-2 operations burden | `1.30 FTE` | `2.10 FTE` | `1.10 FTE` | `1.60 FTE` |
| 10) Quality-regression detectability | High | Medium-high | High | Low |
| 11) Downstream rework exposure | Low | Medium | Medium-low | High |
| 12) 3-Year TCO | `$1.280M + $0.980M + $0.540M + $0.200M = $3.000M (1.00x)` | `$1.520M + $1.240M + $0.520M + $0.380M = $3.660M (1.22x)` | `$1.740M + $1.460M + $0.490M + $0.480M = $4.170M (1.39x)` | `$1.420M + $2.180M + $0.390M + $0.930M = $4.920M (1.64x)` |

## 6) Recommendation and Anti-Pattern Warnings

Recommendations:
- **Recommendation 1**: use fast-tier containment for routine volume and frontier escalation for complexity/risk;
- **Recommendation 2**: require confidence-plus-schema gates before accepting fast-tier completion;
- **Recommendation 3**: enforce dual verification for regulated high-stakes decisions.

Anti-pattern warnings:
- ungoverned cross-geo spillover under residency lock;
- no PTU saturation/backpressure strategy;
- low-confidence fast-tier decisions without escalation;
- schema failures ignored during tool dispatch;
- high-stakes outcomes without verification evidence.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (policy modeling)**: define request classes, quality thresholds, and escalation boundaries.  
**Day 1 (guard enforcement)**: deploy F1-F5 controls, schema guards, and budget/throughput gates.  
**Day 2 (operationalization)**: run threshold governance, cost-quality review, and regulated-case replay drills.

Add a drift monitor in Day 2: if class-level escalation rates deviate materially for three consecutive weeks, trigger policy recalibration before quality debt compounds.

## 8) Architect Decision FAQs (Q1-Q6)

Q1: Why not route everything to frontier models? At this scale, direct frontier routing typically drives `3x–8x` token-cost inflation for routine turns. It also increases queue pressure and can degrade TTFT P95 during peak windows.  
Q2: How does fast-tier routing preserve quality? Fast-tier acceptance is conditional on both schema validity and calibrated confidence above threshold. Any schema break or low-confidence outcome escalates deterministically to frontier tier.  
Q3: When should PAYGO spillover be allowed? Only when PTU pressure exceeds threshold, tenant budget remains available, and residency policy permits spillover. If budget or residency policy blocks spillover, throttling is safer than uncontrolled cross-tier expansion.  
Q4: Why require dual verification for regulated decisions? In legal and financial workflows, wrong answers have asymmetric downside far beyond token spend. Dual verification materially lowers severe-decision error exposure and improves defensibility in audit reviews.  
Q5: Which metrics prove routing effectiveness? Track escalation hit rate, schema failure rate, per-request cost, and downstream rework together rather than in isolation. If cost drops while rework rises, routing policy is likely over-optimizing cheap-tier retention.  
Q6: How do we balance residency compliance with availability? Use residency labels, spillover approval scopes, and bounded quotas instead of open-ended geo failover. This preserves sovereign controls while still handling regional capacity shocks in a governed way.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class CascadeDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    selected_tier: str


class ConfidenceTierModelCascadeGuard:
    MIN_FAST_TIER_CONFIDENCE = 0.88
    SUPPORTED_TIERS = {
        "FAST_SLM_MINI_TIER",
        "FRONTIER_PTU_TIER",
        "FRONTIER_PAYGO_SPILLOVER",
    }

    @staticmethod
    def _validate_non_empty_str(value: object, field: str) -> str:
        if not isinstance(value, str) or not value.strip():
            raise ValueError(f"{field} must be non-empty str")
        return value.strip()

    @staticmethod
    def _validate_bool(value: object, field: str) -> bool:
        if not isinstance(value, bool):
            raise ValueError(f"{field} must be bool")
        return value

    @staticmethod
    def _validate_int(value: object, field: str, minimum: int, maximum: int) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be int")
        if value < minimum or value > maximum:
            raise ValueError(f"{field} must be in [{minimum}, {maximum}]")
        return value

    @staticmethod
    def _validate_float(value: object, field: str, minimum: float, maximum: float) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be float")
        fv = float(value)
        if not math.isfinite(fv):
            raise ValueError(f"{field} must be finite")
        if fv < minimum or fv > maximum:
            raise ValueError(f"{field} must be in [{minimum}, {maximum}]")
        return fv

    @classmethod
    def evaluate_route(
        cls,
        *,
        request_id: object,
        tenant_id: object,
        region: object,
        selected_tier: object,
        model_deployment_approved: object,
        data_residency_locked: object,
        cross_geo_spillover_requested: object,
        structured_schema_valid: object,
        router_calibrated_confidence: object,
        ptu_utilization_ratio: object,
        max_ptu_utilization_ratio: object,
        paygo_spillover_allowed: object,
        tenant_budget_exhausted: object,
        business_impact_usd: object,
        max_single_tier_impact_usd: object,
        regulated_high_stakes_task: object,
        dual_judge_required: object,
        dual_judge_verified: object,
        request_token_estimate: object,
    ) -> CascadeDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(region, "region")
        tier = cls._validate_non_empty_str(selected_tier, "selected_tier")

        deployment_approved = cls._validate_bool(model_deployment_approved, "model_deployment_approved")
        residency_locked = cls._validate_bool(data_residency_locked, "data_residency_locked")
        cross_geo = cls._validate_bool(cross_geo_spillover_requested, "cross_geo_spillover_requested")
        schema_valid = cls._validate_bool(structured_schema_valid, "structured_schema_valid")
        spillover_allowed = cls._validate_bool(paygo_spillover_allowed, "paygo_spillover_allowed")
        budget_exhausted = cls._validate_bool(tenant_budget_exhausted, "tenant_budget_exhausted")
        regulated = cls._validate_bool(regulated_high_stakes_task, "regulated_high_stakes_task")
        dual_required = cls._validate_bool(dual_judge_required, "dual_judge_required")
        dual_verified = cls._validate_bool(dual_judge_verified, "dual_judge_verified")

        confidence = cls._validate_float(router_calibrated_confidence, "router_calibrated_confidence", minimum=0.0, maximum=1.0)
        ptu_ratio = cls._validate_float(ptu_utilization_ratio, "ptu_utilization_ratio", minimum=0.0, maximum=100.0)
        max_ptu = cls._validate_float(max_ptu_utilization_ratio, "max_ptu_utilization_ratio", minimum=0.0, maximum=100.0)
        impact = cls._validate_float(business_impact_usd, "business_impact_usd", minimum=0.0, maximum=10**12)
        max_single_impact = cls._validate_float(max_single_tier_impact_usd, "max_single_tier_impact_usd", minimum=0.0, maximum=10**12)
        _ = cls._validate_int(request_token_estimate, "request_token_estimate", minimum=0, maximum=10**8)

        if tier not in cls.SUPPORTED_TIERS:
            raise ValueError("selected_tier not supported")
        if dual_verified and (not dual_required):
            raise ValueError("dual_judge_verified requires dual_judge_required=True")
        if regulated and (not dual_required):
            raise ValueError("regulated_high_stakes_task requires dual_judge_required=True")

        # F1
        if (not deployment_approved) or (residency_locked and cross_geo):
            return CascadeDecision(
                http_status=403,
                action="BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER",
                reasons=("tier_or_residency_violation",),
                request_id=req_id,
                selected_tier=tier,
            )

        # F2
        if (tier == "FAST_SLM_MINI_TIER") and ((not schema_valid) or (confidence < cls.MIN_FAST_TIER_CONFIDENCE)):
            return CascadeDecision(
                http_status=422,
                action="REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE",
                reasons=("fast_tier_schema_or_confidence_violation",),
                request_id=req_id,
                selected_tier=tier,
            )

        # F3
        if ((ptu_ratio > max_ptu) and (not spillover_allowed)) or budget_exhausted:
            return CascadeDecision(
                http_status=429,
                action="THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP",
                reasons=("ptu_saturation_or_budget_cap",),
                request_id=req_id,
                selected_tier=tier,
            )

        # F4
        if (impact > max_single_impact) or (dual_required and (not dual_verified)):
            return CascadeDecision(
                http_status=202,
                action="ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION",
                reasons=("impact_or_dual_verification_required",),
                request_id=req_id,
                selected_tier=tier,
            )

        # F5
        return CascadeDecision(
            http_status=200,
            action="ROUTE_GOVERNED_FRUGAL_MODEL_CASCADE",
            reasons=("all_controls_satisfied",),
            request_id=req_id,
            selected_tier=tier,
        )


if __name__ == "__main__":
    base = dict(
        request_id="route-001",
        tenant_id="contoso",
        region="eastus2",
        selected_tier="FAST_SLM_MINI_TIER",
        model_deployment_approved=True,
        data_residency_locked=False,
        cross_geo_spillover_requested=False,
        structured_schema_valid=True,
        router_calibrated_confidence=0.93,
        ptu_utilization_ratio=72.0,
        max_ptu_utilization_ratio=85.0,
        paygo_spillover_allowed=True,
        tenant_budget_exhausted=False,
        business_impact_usd=25000.0,
        max_single_tier_impact_usd=500000.0,
        regulated_high_stakes_task=False,
        dual_judge_required=False,
        dual_judge_verified=False,
        request_token_estimate=4200,
    )

    ok = ConfidenceTierModelCascadeGuard.evaluate_route(**base)
    assert ok.http_status == 200 and ok.action == "ROUTE_GOVERNED_FRUGAL_MODEL_CASCADE"

    f4_impact = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "business_impact_usd": 900000.0}
    )
    assert f4_impact.http_status == 202 and f4_impact.action == "ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION"

    f4_dual = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "dual_judge_required": True, "dual_judge_verified": False}
    )
    assert f4_dual.http_status == 202 and f4_dual.action == "ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION"

    f3_ptu = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "ptu_utilization_ratio": 92.0, "max_ptu_utilization_ratio": 85.0, "paygo_spillover_allowed": False}
    )
    assert f3_ptu.http_status == 429 and f3_ptu.action == "THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP"

    f3_budget = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "tenant_budget_exhausted": True}
    )
    assert f3_budget.http_status == 429 and f3_budget.action == "THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP"

    f2_schema = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "structured_schema_valid": False}
    )
    assert f2_schema.http_status == 422 and f2_schema.action == "REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE"

    f2_conf = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "router_calibrated_confidence": 0.70}
    )
    assert f2_conf.http_status == 422 and f2_conf.action == "REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE"

    f1 = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "model_deployment_approved": False}
    )
    assert f1.http_status == 403 and f1.action == "BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER"

    f1_precedence = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{
            **base,
            "model_deployment_approved": False,
            "structured_schema_valid": False,
            "ptu_utilization_ratio": 99.0,
            "paygo_spillover_allowed": False,
            "business_impact_usd": 9999999.0,
        }
    )
    assert f1_precedence.http_status == 403 and f1_precedence.action == "BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER"

    try:
        ConfidenceTierModelCascadeGuard.evaluate_route(**{**base, "request_token_estimate": True})
        raise AssertionError("expected bool-as-int ValueError")
    except ValueError:
        pass

    try:
        ConfidenceTierModelCascadeGuard.evaluate_route(**{**base, "ptu_utilization_ratio": True})
        raise AssertionError("expected bool-as-float ValueError")
    except ValueError:
        pass

    try:
        ConfidenceTierModelCascadeGuard.evaluate_route(**{**base, "router_calibrated_confidence": float("nan")})
        raise AssertionError("expected NaN ValueError")
    except ValueError:
        pass

    try:
        ConfidenceTierModelCascadeGuard.evaluate_route(
            **{**base, "regulated_high_stakes_task": True, "dual_judge_required": False}
        )
        raise AssertionError("expected regulated_high_stakes_task invariant ValueError")
    except ValueError:
        pass

    try:
        ConfidenceTierModelCascadeGuard.evaluate_route(
            **{**base, "dual_judge_required": False, "dual_judge_verified": True}
        )
        raise AssertionError("expected dual judge invariant ValueError")
    except ValueError:
        pass

```

## 10) Policy Baseline (JSON)

```json
{
  "policy_name": "confidence_tier_model_cascade_policy",
  "version": "2026-12-02",
  "mode": "enforced",
  "controls": {
    "f1": {
      "action": "BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER",
      "checks": [
        "model_deployment_approved",
        "data_residency_locked_with_cross_geo_spillover_requested"
      ]
    },
    "f2": {
      "action": "REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE",
      "checks": [
        "structured_schema_valid_on_fast_tier",
        "router_calibrated_confidence_gte_fast_tier_floor"
      ]
    },
    "f3": {
      "action": "THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP",
      "checks": [
        "ptu_utilization_ratio_lte_max_or_paygo_spillover_allowed",
        "tenant_budget_exhausted"
      ]
    },
    "f4": {
      "action": "ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION",
      "checks": [
        "business_impact_usd_lte_max_single_tier_impact_usd",
        "dual_judge_required_with_verified"
      ]
    },
    "f5": {
      "action": "ROUTE_GOVERNED_FRUGAL_MODEL_CASCADE"
    }
  },
  "supported_selected_tier": [
    "FAST_SLM_MINI_TIER",
    "FRONTIER_PTU_TIER",
    "FRONTIER_PAYGO_SPILLOVER"
  ]
}
```

## 11) Observability and Audit Correlation (KQL)

```kql
let routing = ModelCascadeGuardDecisions
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, RequestId, SelectedTier, GuardAction, RouterCalibratedConfidence, PtuUtilizationRatio, TenantBudgetExhausted
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinSelectedTier = tostring(SelectedTier);
let runtime = ModelCascadeRuntimeMetrics
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, RequestId, SelectedTier, FrontierTokens, FastTierTokens, JsonSchemaFailureCount, DualVerificationPendingCount
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinSelectedTier = tostring(SelectedTier);
routing
| join kind=fullouter runtime on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinSelectedTier
| extend EffectiveTimeGenerated = coalesce(JoinTimeGenerated, JoinTimeGenerated1)
| extend EffectiveTenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend EffectiveRegion = coalesce(JoinRegion, JoinRegion1)
| extend EffectiveSelectedTier = coalesce(JoinSelectedTier, JoinSelectedTier1)
| extend UnifiedRequestId = coalesce(RequestId, RequestId1)
| extend UnifiedGuardAction = coalesce(GuardAction, "UNKNOWN")
| extend UnifiedRouterConfidence = todouble(coalesce(RouterCalibratedConfidence, real(null)))
| extend UnifiedPtuUtilizationRatio = todouble(coalesce(PtuUtilizationRatio, real(null)))
| extend UnifiedTenantBudgetExhausted = tobool(coalesce(TenantBudgetExhausted, bool(false)))
| extend UnifiedFrontierTokens = tolong(coalesce(FrontierTokens, long(0)))
| extend UnifiedFastTierTokens = tolong(coalesce(FastTierTokens, long(0)))
| extend UnifiedSchemaFailureCount = tolong(coalesce(JsonSchemaFailureCount, long(0)))
| extend UnifiedDualVerificationPendingCount = tolong(coalesce(DualVerificationPendingCount, long(0)))
| project-away JoinTimeGenerated, JoinTenantId, JoinRegion, JoinSelectedTier, JoinTimeGenerated1, JoinTenantId1, JoinRegion1, JoinSelectedTier1, TimeGenerated1, TenantId1, Region1, RequestId1, SelectedTier1
| summarize
    total_requests = count(),
    blocked_f1 = countif(UnifiedGuardAction == "BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER"),
    rejected_f2 = countif(UnifiedGuardAction == "REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE"),
    throttled_f3 = countif(UnifiedGuardAction == "THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP"),
    escalated_f4 = countif(UnifiedGuardAction == "ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION"),
    routed_f5 = countif(UnifiedGuardAction == "ROUTE_GOVERNED_FRUGAL_MODEL_CASCADE"),
    p95_router_confidence = percentile(UnifiedRouterConfidence, 95),
    p95_ptu_utilization = percentile(UnifiedPtuUtilizationRatio, 95),
    total_frontier_tokens = sum(UnifiedFrontierTokens),
    total_fast_tier_tokens = sum(UnifiedFastTierTokens),
    schema_failures = sum(UnifiedSchemaFailureCount),
    dual_verification_pending = sum(UnifiedDualVerificationPendingCount)
  by EffectiveTimeGenerated, EffectiveTenantId, EffectiveRegion, EffectiveSelectedTier
| extend f1_block_rate = blocked_f1 * 1.0 / max_of(total_requests, 1)
| extend f2_reject_rate = rejected_f2 * 1.0 / max_of(total_requests, 1)
| extend f3_throttle_rate = throttled_f3 * 1.0 / max_of(total_requests, 1)
| extend f4_escalation_rate = escalated_f4 * 1.0 / max_of(total_requests, 1)
| extend f5_route_rate = routed_f5 * 1.0 / max_of(total_requests, 1)
| order by EffectiveTimeGenerated desc
```

## 12) End-to-End Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    A["Enterprise Request Ingress<br/>45M+ monthly requests across 28 business lines"] --> B["Foundry Model Router<br/>Frugal tiering + confidence calibration"]
    B --> C["Fast SFT/Mini Tier<br/>Phi-4 or GPT-4.1-mini routine path"]
    C --> D["Schema + Confidence Gate<br/>JSON contract and threshold checks"]
    D --> E{"Escalation required?"}
    E -- "Yes" --> F["Frontier PTU Tier<br/>GPT-4.1 or o4-mini high-complexity reasoning"]
    E -- "No" --> G["Fast Tier Return<br/>Low latency structured output"]
    F --> H["Dual Verification Gate<br/>Regulated high-stakes decision review"]
    G --> I["APIM AI Gateway Audit Plane<br/>Cost, quality, policy telemetry"]
    H --> I
```

## 13) Decision Guard Chain (Mermaid)

```mermaid
flowchart TD
    S["Start model routing request"] --> F1{"F1 Approved deployment and residency checks pass?"}
    F1 -- "No" --> B1["403<br/>BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER"]
    F1 -- "Yes" --> F2{"F2 Fast-tier schema and confidence checks pass?"}
    F2 -- "No" --> B2["422<br/>REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE"]
    F2 -- "Yes" --> F3{"F3 PTU saturation and budget checks pass?"}
    F3 -- "No" --> B3["429<br/>THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP"]
    F3 -- "Yes" --> F4{"F4 Impact and dual-verification checks pass?"}
    F4 -- "No" --> B4["202<br/>ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION"]
    F4 -- "Yes" --> F5["200<br/>ROUTE_GOVERNED_FRUGAL_MODEL_CASCADE"]
```

## 14) Weekly Governance Feedback Loop (Mermaid)

```mermaid
flowchart LR
    A["Weekly routing governance review<br/>Platform, risk, and business owners"] --> B["Metric rollup<br/>Escalation rate, schema failure, PTU saturation, unit cost"]
    B --> C["Variance analysis<br/>By tenant, region, request class, selected tier"]
    C --> D["Policy tuning<br/>Confidence floor, spillover quota, verification thresholds"]
    D --> E["Replay drills<br/>Routine path, complex path, regulated path revalidation"]
    E --> F["Audit archive<br/>Decision evidence, approvals, and remediation actions"]
    F --> A
```

## 15) Enterprise Operating Model and Ownership

The operational question in model cascading is accountability for over-escalation and under-escalation. Platform teams own routing policy and capacity governance; business teams own request taxonomy and consequence calibration; risk/compliance teams own regulated-class definitions and verification controls. A shared metric framework is mandatory to prevent conflicting local optimizations.

Use four metric groups: stability (latency, timeout, saturation), quality (escalation precision, schema failure, rework), economics (unit cost, frontier token share), and compliance (verification completion, residency-policy adherence). These groups should be reviewed together; cost-only optimization can hide quality debt.

Maintain policy-version, decision-evidence, and incident-replay ledgers. Together they provide traceability from business outcome back to route decision, policy revision, and verification state.

## 16) 3-Year TCO Ledger and Crossover Interpretation

### 16.1 Cost Breakdown and Verification Table

| Pattern | Platform / Runtime / Orchestration | Model / Token / Processing | Governance / Verification / Audit | Incident Rework / Ops Toil | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A: Foundry Router + Fast Tier + Frontier PTU Cascade | `$1.280M` | `$0.980M` | `$0.540M` | `$0.200M` | `$1.280M + $0.980M + $0.540M + $0.200M = $3.000M (1.00x)` |
| B: RouteLLM + AKS vLLM Multi-Pool | `$1.520M` | `$1.240M` | `$0.520M` | `$0.380M` | `$1.520M + $1.240M + $0.520M + $0.380M = $3.660M (1.22x)` |
| C: 100% Frontier Direct Routing | `$1.740M` | `$1.460M` | `$0.490M` | `$0.480M` | `$1.740M + $1.460M + $0.490M + $0.480M = $4.170M (1.39x)` |
| D: Static Regex Small-Model Routing Anti-Pattern | `$1.420M` | `$2.180M` | `$0.390M` | `$0.930M` | `$1.420M + $2.180M + $0.390M + $0.930M = $4.920M (1.64x)` |

### 16.2 Scale Crossover and Selection Logic

At tens of millions of requests per month, route-policy quality often dominates pure model-price differences. Over-conservative escalation inflates frontier cost; under-escalation increases downstream rework and regulated-risk exposure. Sustainable operation requires coordinated tuning of confidence floors, schema contracts, spillover controls, and verification triggers.

A practical approach is to maintain an “escalation value curve” that compares marginal cost increase versus marginal quality/risk reduction for each escalation-rate increment. Regulated request classes should be modeled separately from routine classes so safety-critical behavior is not diluted by aggregate averages.

Also track error-cost monetization (rework labor, customer remediation, legal/compliance handling, and delay opportunity loss) in parallel with token spend. Many organizations underestimate this layer and overestimate the value of simplistic low-tier routing.

## 17) Five-Step Rollout Guide

Step 1, **request taxonomy and risk grading**: define routine versus complex versus regulated classes.  
Step 2, **guard policy deployment**: wire F1-F5 and decision evidence capture.  
Step 3, **capacity and budget governance**: configure PTU saturation thresholds and spillover quotas.  
Step 4, **dual-verification operations**: enforce high-stakes review workflow and SLA.  
Step 5, **continuous optimization loop**: periodic tuning, replay drills, and compliance audits.

## 18) Good Fit / Not for / RAG Readiness Checklist

**Good fit**  
- high request volume with clear complexity segmentation;  
- need to optimize cost without sacrificing decision quality;  
- governance maturity for policy-driven routing and audits;  
- willingness to enforce verification for regulated outcomes.

**Not for**  
- low-volume homogeneous workloads;  
- no structured output contracts or quality feedback loop;  
- no cross-functional governance ownership model;  
- no meaningful risk differentiation across request classes.

**RAG readiness**  
- versioned routing policy and confidence thresholds;  
- searchable decision evidence and replay artifacts;  
- regression datasets derived from failure cases;  
- audit traceability from outcome to route decision.
