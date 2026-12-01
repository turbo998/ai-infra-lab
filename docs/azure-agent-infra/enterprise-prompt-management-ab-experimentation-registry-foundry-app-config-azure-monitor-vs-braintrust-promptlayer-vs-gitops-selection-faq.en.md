# Enterprise Prompt Management and A/B Experimentation Release Selection FAQ (Foundry Prompt Catalog + App Configuration)

## 1) Executive Summary

In multi-team enterprise AI CoE operations running `180+` production agents and LLM workflows with `60M+` monthly invocations, prompt/system-instruction changes are production-critical assets, not simple text edits. They directly affect safety behavior, tool contract compatibility, latency, cost, and business quality. Without centralized version registry, progressive rollout control (`1% -> 10% -> 50% -> 100%`), online A/B gates, golden-dataset validation, and sub-30-second rollback, small prompt changes can trigger large incidents.

Recommended Pattern A is `Azure AI Foundry Prompt Catalog + Azure App Configuration Feature Manager + Foundry Evaluation + Application Insights Online Experimentation Gate` with **`$1.600M (1.00x)`** three-year TCO.  
Alternatives: Pattern B (`Braintrust/PromptLayer/Humanloop`) at **`$2.000M (1.25x)`**, Pattern C (`GitOps + Promptfoo/DeepEval + full redeploy`) at **`$2.240M (1.40x)`**, and Pattern D (`hardcoded prompts / unreviewed production DB edits`) at **`$2.720M (1.70x)`**.  
For large-scale production release governance, Pattern A provides the strongest combined outcome.

## 2) Business Scenario and Boundary Conditions

Enterprise reality is multi-model, multi-team, multi-tenant, and multi-channel. Prompt changes affect not only response text quality but also function-call argument structure, tool routing, token consumption, and latency profile.  

Critical boundaries:
- central prompt/system instruction lineage and version integrity;
- progressive canary release with deterministic cohort targeting;
- feature-flag rollback under 30 seconds without container rebuild;
- online A/B metrics tied to runtime cohorts and business outcomes;
- golden-eval gate as hard release control rather than post hoc reporting.

Teams relying only on Git merge or manual DB edits often suffer from weak lineage, delayed rollback, and poor cost-quality attribution.

## 3) Four Mainstream Architecture Patterns

### 3.1 Pattern A (Recommended): Foundry Prompt Catalog + App Configuration Feature Manager + Foundry Eval + App Insights

Pattern A treats prompt artifacts as governed release units with signed lineage, runtime targeting, progressive rollout, evaluation gating, and online telemetry feedback. It supports fast rollback and deterministic auditability across teams and workloads.

### 3.2 Pattern B: Braintrust / PromptLayer / Humanloop Commercial PromptOps

Pattern B offers strong collaboration UX, experimentation workflow tooling, and managed evaluation experience. At high monthly span volume, external control-plane dependency, data-residency review effort, and seat/trace overage economics can increase enterprise TCO.

### 3.3 Pattern C: Pure GitOps + Promptfoo/DeepEval OSS + Full Container Redeploy

Pattern C provides strong Git lineage and low SaaS lock-in. Trade-offs are slower release response (often 15–45 minutes for redeploy), weaker native runtime cohort splitting, and higher self-managed operational burden for evaluation data stores and pipeline infrastructure.

### 3.4 Pattern D (Anti-Pattern): Hardcoded Prompt Strings / Unreviewed Production DB Prompt Edits

Pattern D creates silent contract drift, safety regressions, uncontrolled token expansion, and broken trace-to-version lineage. It is the most failure-prone and least auditable pattern.

## 4) End-to-End Reference Layering

Recommended six-layer decomposition:
1. **Prompt Asset Layer**: version registry, signed digest, change audit;
2. **Release Control Layer**: staged rollout and targeting policy;
3. **Evaluation Gate Layer**: golden pass-rate, schema compatibility, cost/latency thresholds;
4. **Runtime Observability Layer**: traces, spans, quality and cost telemetry;
5. **Risk Approval Layer**: AI CoE signoff and escalation;
6. **Rollback Response Layer**: kill-switch, rapid rollback, replay diagnostics.

This architecture aligns release velocity with production reliability and governance.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: Foundry + App Config + Eval + App Insights | Pattern B: Braintrust/PromptLayer/Humanloop | Pattern C: GitOps + OSS Eval + Full Redeploy | Pattern D: Hardcoded/DB Hot Edit Anti-Pattern |
|---|---|---|---|---|
| 1) Prompt lineage coverage | `98%–100%` | `94%–99%` | `90%–98%` | `20%–55%` |
| 2) Runtime rollout controllability | `95%–99%` | `88%–96%` | `65%–85%` | `10%–40%` |
| 3) Sub-30s rollback success rate | `96%–99%` | `85%–95%` | `40%–70%` | `5%–25%` |
| 4) Golden-eval gate hit reliability | `93%–98%` | `90%–96%` | `80%–92%` | `15%–45%` |
| 5) Tool-schema drift block rate | `94%–99%` | `88%–95%` | `78%–90%` | `25%–55%` |
| 6) Online A/B explainability | High | Medium-high | Medium | Low |
| 7) Token-cost anomaly detection timeliness | `95%–99%` | `88%–95%` | `70%–88%` | `20%–50%` |
| 8) P95 latency regression observability | High | Medium-high | Medium | Low |
| 9) Day-2 operations burden | `1.05 FTE` | `1.30 FTE` | `1.80 FTE` | `2.70 FTE` |
| 10) Change-to-live latency | `20s–2m` | `1m–5m` | `15m–45m` | `seconds but unsafe` |
| 11) Cross-team release consistency | High | High | Medium | Low |
| 12) 3-Year TCO | `$1.600M (1.00x)` | `$2.000M (1.25x)` | `$2.240M (1.40x)` | `$2.720M (1.70x)` |

Pattern B is strong for collaborative prompt UX, Pattern C for pure engineering lineage, but Pattern A best combines release speed, deterministic controls, and risk-adjusted economics at enterprise scale.

## 6) Recommendation and Anti-Pattern Warnings

Recommendations:
- **Recommendation 1**: enforce prompt artifacts as signed, versioned release units.
- **Recommendation 2**: require runtime staged rollout and rapid rollback controls.
- **Recommendation 3**: gate promotion on golden eval, contract compatibility, and cost/latency boundaries.

Anti-pattern warnings:
- hardcoded prompts bypassing registry and review;
- direct production DB edits without approvals;
- no schema compatibility checks for tool contracts;
- full rollout without online cohort validation;
- rollback dependent on long CI/CD redeploy chains.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (asset governance)**: define prompt taxonomy, versioning, digest signing, approval ownership.  
**Day 1 (release gates)**: deploy staged rollout, golden evaluation checks, schema compatibility checks, and telemetry collection.  
**Day 2 (operationalization)**: establish weekly experiment review, monthly threshold recalibration, quarterly governance regression.

Promotion criteria should include eval pass rate, schema compatibility, rollback reliability, token cost delta, and latency delta.

## 8) Architect Decision FAQs (Q1-Q6)

Q1: Why treat prompt changes as production releases? Because they directly alter model/tool behavior and production outcomes.

Q2: When is commercial PromptOps ideal? When collaboration velocity is top priority and external-control-plane constraints are acceptable.

Q3: Why is pure GitOps insufficient alone? It provides lineage but not native runtime targeting and rapid rollback control.

Q4: Why require JSON tool-schema checks? Prompt updates can silently break function-call payloads.

Q5: When is owner signoff mandatory? At full rollout and whenever risk signals approach threshold limits.

Q6: How to balance speed and stability? Use progressive canary rollout with deterministic rollback and hard evaluation gates.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class PromptReleaseDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    rollout_stage: str


class PromptCanaryRegressionReleaseGuard:
    MIN_GOLDEN_EVAL_PASS_RATE = 0.95
    SUPPORTED_ROLLOUT_STAGES = {
        "CANARY_1PCT",
        "CANARY_10PCT",
        "CANARY_50PCT",
        "FULL_100PCT",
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
    def evaluate_prompt_release(
        cls,
        *,
        request_id: object,
        tenant_id: object,
        region: object,
        agent_family: object,
        prompt_version: object,
        rollout_stage: object,
        signed_prompt_digest_verified: object,
        safety_jailbreak_regression_detected: object,
        unapproved_prod_hot_edit: object,
        json_tool_schema_compatible: object,
        golden_eval_pass_rate: object,
        canary_sample_count: object,
        min_canary_samples: object,
        eval_runner_quota_remaining: object,
        concurrent_canary_lock_active: object,
        token_cost_delta_pct: object,
        max_token_cost_delta_pct: object,
        p95_latency_delta_pct: object,
        max_latency_delta_pct: object,
        release_owner_signoff_required: object,
        release_owner_signoff_verified: object,
    ) -> PromptReleaseDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(region, "region")
        _ = cls._validate_non_empty_str(agent_family, "agent_family")
        _ = cls._validate_non_empty_str(prompt_version, "prompt_version")
        stage = cls._validate_non_empty_str(rollout_stage, "rollout_stage")

        signed_digest_ok = cls._validate_bool(signed_prompt_digest_verified, "signed_prompt_digest_verified")
        jailbreak_regression = cls._validate_bool(safety_jailbreak_regression_detected, "safety_jailbreak_regression_detected")
        prod_hot_edit = cls._validate_bool(unapproved_prod_hot_edit, "unapproved_prod_hot_edit")
        schema_ok = cls._validate_bool(json_tool_schema_compatible, "json_tool_schema_compatible")
        canary_lock = cls._validate_bool(concurrent_canary_lock_active, "concurrent_canary_lock_active")
        signoff_required = cls._validate_bool(release_owner_signoff_required, "release_owner_signoff_required")
        signoff_verified = cls._validate_bool(release_owner_signoff_verified, "release_owner_signoff_verified")

        eval_pass_rate = cls._validate_float(golden_eval_pass_rate, "golden_eval_pass_rate", minimum=0.0, maximum=1.0)
        token_delta = cls._validate_float(token_cost_delta_pct, "token_cost_delta_pct", minimum=0.0, maximum=1000.0)
        max_token_delta = cls._validate_float(max_token_cost_delta_pct, "max_token_cost_delta_pct", minimum=0.0, maximum=1000.0)
        latency_delta = cls._validate_float(p95_latency_delta_pct, "p95_latency_delta_pct", minimum=0.0, maximum=1000.0)
        max_latency_delta = cls._validate_float(max_latency_delta_pct, "max_latency_delta_pct", minimum=0.0, maximum=1000.0)
        sample_count = cls._validate_int(canary_sample_count, "canary_sample_count", minimum=0, maximum=100000000)
        min_samples = cls._validate_int(min_canary_samples, "min_canary_samples", minimum=1, maximum=100000000)
        quota_remaining = cls._validate_int(eval_runner_quota_remaining, "eval_runner_quota_remaining", minimum=0, maximum=100000000)

        if stage not in cls.SUPPORTED_ROLLOUT_STAGES:
            raise ValueError("rollout_stage not supported")
        if signoff_verified and (not signoff_required):
            raise ValueError("release_owner_signoff_verified requires release_owner_signoff_required=True")
        if stage == "FULL_100PCT" and (not signoff_required):
            raise ValueError("FULL_100PCT requires release_owner_signoff_required=True")

        # F1
        if (not signed_digest_ok) or jailbreak_regression or prod_hot_edit:
            return PromptReleaseDecision(
                http_status=403,
                action="BLOCK_UNSIGNED_PROMPT_ARTIFACT_OR_SAFETY_JAILBREAK_REGRESSION",
                reasons=("unsigned_or_jailbreak_or_hot_edit_violation",),
                request_id=req_id,
                rollout_stage=stage,
            )

        # F2
        if (not schema_ok) or (eval_pass_rate < cls.MIN_GOLDEN_EVAL_PASS_RATE) or (sample_count < min_samples):
            return PromptReleaseDecision(
                http_status=422,
                action="REJECT_SCHEMA_CONTRACT_DRIFT_OR_GOLDEN_EVAL_FAILURE",
                reasons=("schema_or_eval_or_sample_violation",),
                request_id=req_id,
                rollout_stage=stage,
            )

        # F3
        if (quota_remaining <= 0) or canary_lock:
            return PromptReleaseDecision(
                http_status=429,
                action="THROTTLE_EXPERIMENT_CONCURRENCY_OR_EVAL_QUOTA_LOCK",
                reasons=("quota_or_lock_violation",),
                request_id=req_id,
                rollout_stage=stage,
            )

        # F4
        if (token_delta > max_token_delta) or (latency_delta > max_latency_delta) or (signoff_required and (not signoff_verified)):
            return PromptReleaseDecision(
                http_status=202,
                action="ESCALATE_AI_COE_HITL_CANARY_REGRESSION_REVIEW",
                reasons=("cost_or_latency_or_signoff_violation",),
                request_id=req_id,
                rollout_stage=stage,
            )

        # F5
        return PromptReleaseDecision(
            http_status=200,
            action="PROMOTE_APP_CONFIG_PROMPT_VARIANT_WITH_AUDIT_TRAIL",
            reasons=("all_controls_satisfied",),
            request_id=req_id,
            rollout_stage=stage,
        )


if __name__ == "__main__":
    base = dict(
        request_id="prompt-rel-001",
        tenant_id="contoso",
        region="eastus2",
        agent_family="customer_support",
        prompt_version="v2026.12.02.1",
        rollout_stage="CANARY_10PCT",
        signed_prompt_digest_verified=True,
        safety_jailbreak_regression_detected=False,
        unapproved_prod_hot_edit=False,
        json_tool_schema_compatible=True,
        golden_eval_pass_rate=0.98,
        canary_sample_count=2400,
        min_canary_samples=1000,
        eval_runner_quota_remaining=500,
        concurrent_canary_lock_active=False,
        token_cost_delta_pct=8.0,
        max_token_cost_delta_pct=15.0,
        p95_latency_delta_pct=6.0,
        max_latency_delta_pct=12.0,
        release_owner_signoff_required=False,
        release_owner_signoff_verified=False,
    )

    ok = PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**base)
    assert ok.http_status == 200 and ok.action == "PROMOTE_APP_CONFIG_PROMPT_VARIANT_WITH_AUDIT_TRAIL"

    f4_cost = PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**{**base, "token_cost_delta_pct": 20.0})
    assert f4_cost.http_status == 202 and f4_cost.action == "ESCALATE_AI_COE_HITL_CANARY_REGRESSION_REVIEW"

    f4_latency = PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**{**base, "p95_latency_delta_pct": 20.0})
    assert f4_latency.http_status == 202 and f4_latency.action == "ESCALATE_AI_COE_HITL_CANARY_REGRESSION_REVIEW"

    f4_signoff = PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**{**base, "release_owner_signoff_required": True, "release_owner_signoff_verified": False})
    assert f4_signoff.http_status == 202 and f4_signoff.action == "ESCALATE_AI_COE_HITL_CANARY_REGRESSION_REVIEW"

    f3 = PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**{**base, "eval_runner_quota_remaining": 0})
    assert f3.http_status == 429 and f3.action == "THROTTLE_EXPERIMENT_CONCURRENCY_OR_EVAL_QUOTA_LOCK"

    f2 = PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**{**base, "json_tool_schema_compatible": False})
    assert f2.http_status == 422 and f2.action == "REJECT_SCHEMA_CONTRACT_DRIFT_OR_GOLDEN_EVAL_FAILURE"

    f1 = PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**{**base, "signed_prompt_digest_verified": False})
    assert f1.http_status == 403 and f1.action == "BLOCK_UNSIGNED_PROMPT_ARTIFACT_OR_SAFETY_JAILBREAK_REGRESSION"

    f1_precedence = PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(
        **{
            **base,
            "signed_prompt_digest_verified": False,
            "json_tool_schema_compatible": False,
            "eval_runner_quota_remaining": 0,
            "token_cost_delta_pct": 99.0,
        }
    )
    assert f1_precedence.http_status == 403 and f1_precedence.action == "BLOCK_UNSIGNED_PROMPT_ARTIFACT_OR_SAFETY_JAILBREAK_REGRESSION"

    try:
        PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**{**base, "canary_sample_count": True})
        raise AssertionError("expected bool-as-int ValueError")
    except ValueError:
        pass

    try:
        PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**{**base, "golden_eval_pass_rate": float("nan")})
        raise AssertionError("expected NaN ValueError")
    except ValueError:
        pass

    try:
        PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**{**base, "rollout_stage": "FULL_100PCT", "release_owner_signoff_required": False})
        raise AssertionError("expected FULL_100PCT invariant ValueError")
    except ValueError:
        pass

    try:
        PromptCanaryRegressionReleaseGuard.evaluate_prompt_release(**{**base, "release_owner_signoff_required": False, "release_owner_signoff_verified": True})
        raise AssertionError("expected signoff invariant ValueError")
    except ValueError:
        pass
```

## 10) Policy Baseline (JSON)

```json
{
  "policy_name": "prompt_canary_regression_release_policy",
  "version": "2026-12-02",
  "mode": "enforced",
  "controls": {
    "f1": {
      "action": "BLOCK_UNSIGNED_PROMPT_ARTIFACT_OR_SAFETY_JAILBREAK_REGRESSION",
      "checks": [
        "signed_prompt_digest_verified",
        "safety_jailbreak_regression_detected",
        "unapproved_prod_hot_edit"
      ]
    },
    "f2": {
      "action": "REJECT_SCHEMA_CONTRACT_DRIFT_OR_GOLDEN_EVAL_FAILURE",
      "checks": [
        "json_tool_schema_compatible",
        "golden_eval_pass_rate_gte_0_95",
        "canary_sample_count_gte_min_canary_samples"
      ]
    },
    "f3": {
      "action": "THROTTLE_EXPERIMENT_CONCURRENCY_OR_EVAL_QUOTA_LOCK",
      "checks": [
        "eval_runner_quota_remaining",
        "concurrent_canary_lock_active"
      ]
    },
    "f4": {
      "action": "ESCALATE_AI_COE_HITL_CANARY_REGRESSION_REVIEW",
      "checks": [
        "token_cost_delta_pct_lte_max_token_cost_delta_pct",
        "p95_latency_delta_pct_lte_max_latency_delta_pct",
        "release_owner_signoff_required_with_verified"
      ]
    },
    "f5": {
      "action": "PROMOTE_APP_CONFIG_PROMPT_VARIANT_WITH_AUDIT_TRAIL"
    }
  },
  "supported_rollout_stage": [
    "CANARY_1PCT",
    "CANARY_10PCT",
    "CANARY_50PCT",
    "FULL_100PCT"
  ]
}
```

## 11) Observability and Audit Correlation (KQL)

```kql
let rollout = PromptCanaryReleaseLogs
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, RolloutStage, PromptVersion, RequestId, GuardAction, GoldenEvalPassRate, TokenCostDeltaPct, P95LatencyDeltaPct
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinRolloutStage = tostring(RolloutStage)
| extend JoinPromptVersion = tostring(PromptVersion);
let trace = PromptExperimentTraceSummary
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, RolloutStage, PromptVersion, RequestId, VariantName, RollbackTriggered, CostGuardTriggered
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinRolloutStage = tostring(RolloutStage)
| extend JoinPromptVersion = tostring(PromptVersion);
rollout
| join kind=fullouter trace on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinRolloutStage, JoinPromptVersion
| extend EffectiveTimeGenerated = coalesce(JoinTimeGenerated, JoinTimeGenerated1)
| extend EffectiveTenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend EffectiveRegion = coalesce(JoinRegion, JoinRegion1)
| extend EffectiveRolloutStage = coalesce(JoinRolloutStage, JoinRolloutStage1)
| extend EffectivePromptVersion = coalesce(JoinPromptVersion, JoinPromptVersion1)
| extend UnifiedRequestId = coalesce(RequestId, RequestId1)
| extend UnifiedGuardAction = coalesce(GuardAction, "UNKNOWN")
| extend UnifiedGoldenEvalPassRate = todouble(coalesce(GoldenEvalPassRate, real(null)))
| extend UnifiedTokenCostDeltaPct = todouble(coalesce(TokenCostDeltaPct, real(null)))
| extend UnifiedP95LatencyDeltaPct = todouble(coalesce(P95LatencyDeltaPct, real(null)))
| project-away JoinTimeGenerated, JoinTenantId, JoinRegion, JoinRolloutStage, JoinPromptVersion, JoinTimeGenerated1, JoinTenantId1, JoinRegion1, JoinRolloutStage1, JoinPromptVersion1, RequestId1, TimeGenerated1, TenantId1, Region1, RolloutStage1, PromptVersion1
| summarize
    total_requests = count(),
    blocked_f1 = countif(UnifiedGuardAction == "BLOCK_UNSIGNED_PROMPT_ARTIFACT_OR_SAFETY_JAILBREAK_REGRESSION"),
    rejected_f2 = countif(UnifiedGuardAction == "REJECT_SCHEMA_CONTRACT_DRIFT_OR_GOLDEN_EVAL_FAILURE"),
    throttled_f3 = countif(UnifiedGuardAction == "THROTTLE_EXPERIMENT_CONCURRENCY_OR_EVAL_QUOTA_LOCK"),
    escalated_f4 = countif(UnifiedGuardAction == "ESCALATE_AI_COE_HITL_CANARY_REGRESSION_REVIEW"),
    promoted_f5 = countif(UnifiedGuardAction == "PROMOTE_APP_CONFIG_PROMPT_VARIANT_WITH_AUDIT_TRAIL"),
    avg_eval_pass_rate = avg(UnifiedGoldenEvalPassRate),
    p95_token_delta = percentile(UnifiedTokenCostDeltaPct, 95),
    p95_latency_delta = percentile(UnifiedP95LatencyDeltaPct, 95),
    rollback_triggered = countif(RollbackTriggered == true),
    cost_guard_triggered = countif(CostGuardTriggered == true)
  by EffectiveTimeGenerated, EffectiveTenantId, EffectiveRegion, EffectiveRolloutStage, EffectivePromptVersion
| extend f1_block_rate = blocked_f1 * 1.0 / max_of(total_requests, 1)
| extend f2_reject_rate = rejected_f2 * 1.0 / max_of(total_requests, 1)
| extend f3_throttle_rate = throttled_f3 * 1.0 / max_of(total_requests, 1)
| extend f4_escalation_rate = escalated_f4 * 1.0 / max_of(total_requests, 1)
| extend f5_promote_rate = promoted_f5 * 1.0 / max_of(total_requests, 1)
| extend rollback_rate = rollback_triggered * 1.0 / max_of(total_requests, 1)
| extend cost_guard_rate = cost_guard_triggered * 1.0 / max_of(total_requests, 1)
| order by EffectiveTimeGenerated desc
```

## 12) End-to-End Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    A["Prompt Catalog Registry<br/>Version lineage and signed digests"] --> B["Foundry Runtime Routing<br/>Prompt variant selection by tenant/cohort"]
    B --> C["App Configuration Feature Manager<br/>1% -> 10% -> 50% -> 100% rollout stages"]
    C --> D["Online Experiment Gate<br/>A/B metrics and golden-eval controls"]
    D --> E["Application Insights / Monitor<br/>Cost, latency, and quality observability"]
    D --> F["AI CoE HITL Review<br/>High-risk regression escalation"]
    E --> G["Sub-30s Rollback Switch<br/>Rapid fallback without container rebuild"]
```

## 13) Decision Guard Chain (Mermaid)

```mermaid
flowchart TD
    S["Start prompt release request"] --> F1{"F1 Signed digest / jailbreak / hot edit pass?"}
    F1 -- "No" --> B1["403<br/>BLOCK_UNSIGNED_PROMPT_ARTIFACT_OR_SAFETY_JAILBREAK_REGRESSION"]
    F1 -- "Yes" --> F2{"F2 Schema / eval pass rate / sample size pass?"}
    F2 -- "No" --> B2["422<br/>REJECT_SCHEMA_CONTRACT_DRIFT_OR_GOLDEN_EVAL_FAILURE"]
    F2 -- "Yes" --> F3{"F3 Experiment quota / concurrency lock pass?"}
    F3 -- "No" --> B3["429<br/>THROTTLE_EXPERIMENT_CONCURRENCY_OR_EVAL_QUOTA_LOCK"]
    F3 -- "Yes" --> F4{"F4 Cost/latency delta and signoff pass?"}
    F4 -- "No" --> B4["202<br/>ESCALATE_AI_COE_HITL_CANARY_REGRESSION_REVIEW"]
    F4 -- "Yes" --> F5["200<br/>PROMOTE_APP_CONFIG_PROMPT_VARIANT_WITH_AUDIT_TRAIL"]
```

## 14) Weekly Governance Feedback Loop (Mermaid)

```mermaid
flowchart LR
    A["Weekly release governance review<br/>AI CoE + platform + domain teams"] --> B["Metric rollup<br/>pass rate, rollback rate, cost drift, latency drift"]
    B --> C["Variance analysis<br/>by tenant, use case, model family, prompt version"]
    C --> D["Policy tuning<br/>rollout ratios, thresholds, signoff rules"]
    D --> E["Low-traffic replay validation<br/>stage from 1% before expansion"]
    E --> F["Audit archival<br/>version, approval, rollback evidence"]
    F --> A
```

## 15) Enterprise Operating Model and Ownership

PromptOps success depends on clear accountability. AI CoE should own policy model and release standards, platform engineering should own rollout mechanics and observability reliability, and domain teams should own business KPI interpretation and acceptance thresholds. All three groups should make release decisions against one shared scorecard.

Recommended metric domains:  
**Quality** (golden pass-rate, business KPI lift),  
**Risk** (safety regressions blocked, schema drift blocked),  
**Efficiency** (change-to-live latency, rollback latency),  
**Cost** (token cost per request, regression rework cost).  
Optimizing one domain in isolation usually creates hidden debt in another.

Maintain three linked ledgers: prompt version ledger, experiment cohort ledger, and incident replay ledger. This provides deterministic lineage from runtime behavior to artifact version and approval context.

## 16) 3-Year TCO Ledger and Crossover Interpretation

### 16.1 Cost Breakdown and Verification Table

| Pattern | Platform / Inference / Orchestration | SaaS Licensing / Experiment / Processing | Governance / Approval / Audit | Incident Rework / Ops Toil | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A: Foundry Prompt Catalog + App Config + Monitor | `$0.590M` | `$0.510M` | `$0.370M` | `$0.130M` | `$1.600M (1.00x)` |
| B: Braintrust / PromptLayer / Humanloop | `$0.880M` | `$0.560M` | `$0.350M` | `$0.210M` | `$2.000M (1.25x)` |
| C: GitOps + OSS Eval + Full Redeploy | `$0.680M` | `$0.860M` | `$0.340M` | `$0.360M` | `$2.240M (1.40x)` |
| D: Hardcoded / DB Hot Edit Anti-Pattern | `$0.460M` | `$1.040M` | `$0.260M` | `$0.960M` | `$2.720M (1.70x)` |

### 16.2 Scale Crossover and Selection Logic

Pattern C is often sufficient at low scale with slower release cadence, while Pattern B can improve collaboration speed in early phases. As invocation volume and release frequency rise, deterministic runtime control and rapid rollback become first-order requirements. At that inflection point, Pattern A tends to provide the best reliability-cost profile. Pattern D remains structurally high risk and high cost over time.

## 17) Five-Step Rollout Guide

Step 1, **prompt asset baseline**: define version, digest, approval, and archival rules.  
Step 2, **release control activation**: enable staged targeting and rollback switch.  
Step 3, **evaluation gate integration**: enforce golden, schema, cost, and latency checks.  
Step 4, **experiment operations**: run cohorted A/B with weekly governance review.  
Step 5, **platform replication**: apply the same governance fabric across more agent families.

Each phase should preserve rollback and accountability before scaling traffic.

## 18) Good Fit / Not For / RAG Readiness Checklist

**Good fit**  
- Multi-team production agent environment requiring centralized prompt governance.  
- Need for sub-30-second rollback under high invocation volume.  
- Organizational readiness for staged rollout and signoff accountability.  
- Existing telemetry discipline for online experiment analysis.

**Not for**  
- Prompt treated as ad hoc text with no artifact governance.  
- No release approval model.  
- Requirement for immediate full rollout without canary controls.  
- No rollback path except full redeploy.

**RAG readiness**  
- Prompt-contract documents versioned and searchable.  
- Golden dataset and acceptance criteria machine-executable.  
- Runtime metrics linked to prompt lineage.  
- Failure replay mapped back to exact release artifact.
