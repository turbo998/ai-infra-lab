# Enterprise RPA-to-Agentic Automation Runtime Selection FAQ

## 1) Executive Summary

Global shared-services and back-office organizations are modernizing `350+` brittle legacy RPA workflows with `1.8M+` monthly runs across ERP portals, customs portals, payer/claims portals, and supplier portals. In this reality, roughly `70%` of steps can execute through APIs and MCP tools, while `~30%` still require authenticated web UI interactions. If teams keep relying on persistent shared browser sessions and plaintext credentials, they inherit systemic risks: cross-run state bleed, secret sprawl, non-auditable commits, and compounding rework cost.

Recommended Pattern A is `Azure AI Foundry Agent Service + API-First MCP Routing + Ephemeral ACA Dynamic Sessions / AKS Isolated Playwright Sandbox (with Zero-Secret Credential Proxy)`, with three-year TCO **`$1.020M + $0.880M + $0.510M + $0.190M = $2.600M (1.00x)`**.  
Pattern B: **`$1.180M + $1.120M + $0.504M + $0.420M = $3.224M (1.24x)`**; Pattern C: **`$0.940M + $1.420M + $0.480M + $0.800M = $3.640M (1.40x)`**; Pattern D: **`$0.780M + $1.680M + $0.360M + $1.548M = $4.368M (1.68x)`**.

Conclusion: in hybrid automation programs, browser execution must be treated as a governed fallback channel rather than the primary execution path. Ephemeral isolation, zero-secret credential proxying, DOM-plus-vision grounding, and supervisor HITL approval before irreversible commits are the minimum production baseline.

## 2) Business Scenario and Boundary Conditions

The modernization challenge is no longer “can the bot click.” It is “can the platform click safely at scale with deterministic accountability.” Legacy RPA patterns were designed around long-lived desktop sessions, durable credentials, and selector scripts. Once organizations exceed hundreds of workflows and strict audit requirements, that operating model becomes unstable.

In this scenario, `70%` of work can run through API/MCP routes with lower latency and higher determinism, while `30%` requires browser interaction. Without API-first routing boundaries, teams incorrectly push API-capable work into browser channels, creating avoidable latency, higher failure rates, and a wider credential exposure surface. At the same time, irreversible submissions (for example accounting confirmations, customs filings, and claims finalization) require explicit human signoff to control legal and financial impact.

Required boundaries:
- default to `API_MCP_DIRECT` whenever APIs are healthy;
- use browser execution only under governed fallback conditions;
- disallow raw secrets in browser environments;
- reject low-confidence DOM/vision grounding actions;
- require supervisor HITL approval before irreversible high-risk portal commits.

## 3) Four Mainstream Enterprise Architecture Patterns

### 3.1 Pattern A (Recommended): Foundry Agent + API-First MCP + Ephemeral Browser Sandbox + Zero-Secret Proxy

This architecture encodes “API when available, browser only when necessary” as a deterministic route policy. API channels handle the high-volume stable path; browser channels handle constrained fallback steps in per-run isolated sandboxes. Coupled with zero-secret proxying and policy gates, this pattern reduces cross-run contamination risk while preserving throughput.

### 3.2 Pattern B: Power Automate Hosted RPA Bots + Copilot Studio Computer Use

This pattern is strong for citizen-developer governance and Windows thick-client compatibility. In high-concurrency web/API hybrid workloads, however, hosted desktop startup behavior and concurrency licensing can raise unit economics.

### 3.3 Pattern C: UiPath Cloud Robots / Automation Anywhere Enterprise Agentic RPA

This pattern is mature for unattended queueing and enterprise robot operations. When API coverage becomes dominant, a UI-first operating model can retain unnecessary selector-maintenance and licensing overhead.

### 3.4 Pattern D (Anti-Pattern): Persistent Shared VM Bots with Plaintext Credentials

This anti-pattern appears fast to start, but accumulates structural risk: session bleed, secret exposure, zombie browser memory leaks, brittle XPath drift, and high rework rates.

## 4) End-to-End Reference Layering

Recommended six-layer decomposition:
1. **Process orchestration layer**: workflow semantics, idempotency keys, retry windows, and human intervention markers;
2. **API-first routing layer**: deterministic API-first dispatch and fallback reason logging;
3. **Browser execution layer**: ephemeral Playwright sessions in per-run isolated sandboxes;
4. **Identity and credential layer**: short-lived token proxying and least-privilege enforcement;
5. **Policy guard layer**: F1-F5 decisions with auditable action codes;
6. **Telemetry and audit layer**: KQL analytics, replay evidence, and unit-cost attribution.

This layering transforms script-centric automation into policy-driven enterprise autonomy.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: Foundry + API-First MCP + Ephemeral Browser Sandbox | Pattern B: Power Automate Hosted RPA + Copilot Studio CUA | Pattern C: UiPath/Automation Anywhere Cloud Robots | Pattern D: Shared Persistent VM Bots with Plaintext Credentials |
|---|---|---|---|---|
| 1) API-first coverage | `75%–90%` | `45%–70%` | `40%–65%` | `10%–30%` |
| 2) Browser session isolation strength | High (per-run) | Medium-high | Medium-high | Low |
| 3) Raw-secret exposure surface | Very low | Medium | Medium | High |
| 4) DOM+vision explainability | High | Medium | Medium | Low |
| 5) Irreversible-commit governability | High | Medium-high | Medium-high | Low |
| 6) Concurrency elasticity | `95%–99%` | `80%–92%` | `82%–93%` | `55%–78%` |
| 7) Replay and forensics quality | High | Medium-high | Medium-high | Low |
| 8) Policy-gate automation depth | High | Medium | Medium | Low |
| 9) Day-2 operations burden | `1.20 FTE` | `1.60 FTE` | `1.85 FTE` | `2.80 FTE` |
| 10) Mean change-to-live latency | `5m–25m` | `20m–90m` | `30m–120m` | `15m–60m` |
| 11) Monthly rework ratio | `3%–7%` | `8%–14%` | `9%–16%` | `18%+` |
| 12) 3-Year TCO | `$1.020M + $0.880M + $0.510M + $0.190M = $2.600M (1.00x)` | `$1.180M + $1.120M + $0.504M + $0.420M = $3.224M (1.24x)` | `$0.940M + $1.420M + $0.480M + $0.800M = $3.640M (1.40x)` | `$0.780M + $1.680M + $0.360M + $1.548M = $4.368M (1.68x)` |

## 6) Recommendation and Anti-Pattern Warnings

Recommendations:
- **Recommendation 1**: enforce API-first routing as the default execution strategy;
- **Recommendation 2**: isolate browser fallback with ephemeral sessions and zero-secret proxying;
- **Recommendation 3**: require supervisor HITL before irreversible portal commits.

Anti-pattern warnings:
- shared persistent browser profiles across tasks or tenants;
- raw credentials injected into browser execution environments;
- forcing browser execution while API endpoints remain healthy;
- executing low-confidence grounding actions;
- irreversible commits without explicit supervisor verification.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (baseline modeling)**: classify API-capable steps, browser-required steps, irreversible actions, and approval ownership.  
**Day 1 (policy gates)**: deploy F1-F5 guardrails, zero-secret proxy, and DOM+vision thresholds.  
**Day 2 (operationalization)**: run weekly governance, replay drills, exception runbooks, and cost tracking.

Before each scale increase, pass four gate groups: API-first conformance, browser isolation integrity, irreversible-commit approval integrity, and rollback executability.

## 8) Architect Decision FAQs (Q1-Q6)

Q1: Why API-first? Because APIs are lower-latency, easier to observe, and easier to make idempotent.  
Q2: When should browser fallback run? Only when APIs are unavailable or formally degraded.  
Q3: Why ban shared persistent browser profiles? They break isolation and audit confidence through cross-run state bleed.  
Q4: Why require DOM+vision grounding confidence gates? They convert subjective UI confidence into deterministic policy conditions.  
Q5: Why require HITL for irreversible commits? Financial and legal impact should not depend on probabilistic model behavior.  
Q6: How do we balance speed and control? Automate low-risk volume and concentrate human oversight on high-risk boundaries.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class HybridAutomationDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    execution_channel: str


class HybridApiBrowserAutomationGuard:
    MIN_DOM_GROUNDING_CONFIDENCE = 0.90
    SUPPORTED_EXECUTION_CHANNELS = {
        "API_MCP_DIRECT",
        "EPHEMERAL_BROWSER_SANDBOX",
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
    def evaluate_automation_step(
        cls,
        *,
        request_id: object,
        tenant_id: object,
        region: object,
        workflow_id: object,
        execution_channel: object,
        raw_credential_in_browser_env: object,
        portal_domain_allowlisted: object,
        shared_persistent_browser_profile: object,
        api_endpoint_available: object,
        api_degraded_fallback: object,
        dom_grounding_confidence: object,
        warm_sandbox_slots_available: object,
        target_portal_rate_limited: object,
        transaction_value_usd: object,
        max_auto_commit_usd: object,
        irreversible_portal_commit: object,
        ops_supervisor_required: object,
        ops_supervisor_verified: object,
    ) -> HybridAutomationDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(region, "region")
        _ = cls._validate_non_empty_str(workflow_id, "workflow_id")
        channel = cls._validate_non_empty_str(execution_channel, "execution_channel")

        raw_secret = cls._validate_bool(raw_credential_in_browser_env, "raw_credential_in_browser_env")
        allowlisted = cls._validate_bool(portal_domain_allowlisted, "portal_domain_allowlisted")
        shared_profile = cls._validate_bool(shared_persistent_browser_profile, "shared_persistent_browser_profile")
        api_available = cls._validate_bool(api_endpoint_available, "api_endpoint_available")
        degraded_fallback = cls._validate_bool(api_degraded_fallback, "api_degraded_fallback")
        portal_rate_limited = cls._validate_bool(target_portal_rate_limited, "target_portal_rate_limited")
        irreversible_commit = cls._validate_bool(irreversible_portal_commit, "irreversible_portal_commit")
        supervisor_required = cls._validate_bool(ops_supervisor_required, "ops_supervisor_required")
        supervisor_verified = cls._validate_bool(ops_supervisor_verified, "ops_supervisor_verified")

        dom_conf = cls._validate_float(dom_grounding_confidence, "dom_grounding_confidence", minimum=0.0, maximum=1.0)
        warm_slots = cls._validate_int(warm_sandbox_slots_available, "warm_sandbox_slots_available", minimum=-10**9, maximum=10**9)
        txn_value = cls._validate_float(transaction_value_usd, "transaction_value_usd", minimum=0.0, maximum=10**12)
        max_auto_value = cls._validate_float(max_auto_commit_usd, "max_auto_commit_usd", minimum=0.0, maximum=10**12)

        if channel not in cls.SUPPORTED_EXECUTION_CHANNELS:
            raise ValueError("execution_channel not supported")
        if supervisor_verified and (not supervisor_required):
            raise ValueError("ops_supervisor_verified requires ops_supervisor_required=True")
        if irreversible_commit and (not supervisor_required):
            raise ValueError("irreversible_portal_commit requires ops_supervisor_required=True")

        # F1
        if raw_secret or (not allowlisted) or shared_profile:
            return HybridAutomationDecision(
                http_status=403,
                action="BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST",
                reasons=("secret_or_host_or_profile_violation",),
                request_id=req_id,
                execution_channel=channel,
            )

        # F2
        if (api_available and channel == "EPHEMERAL_BROWSER_SANDBOX" and (not degraded_fallback)) or (
            dom_conf < cls.MIN_DOM_GROUNDING_CONFIDENCE
        ):
            return HybridAutomationDecision(
                http_status=422,
                action="REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR",
                reasons=("api_first_or_dom_grounding_violation",),
                request_id=req_id,
                execution_channel=channel,
            )

        # F3
        if (warm_slots <= 0) or portal_rate_limited:
            return HybridAutomationDecision(
                http_status=429,
                action="THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT",
                reasons=("capacity_or_rate_limit_pressure",),
                request_id=req_id,
                execution_channel=channel,
            )

        # F4
        if (txn_value > max_auto_value) or (supervisor_required and (not supervisor_verified)):
            return HybridAutomationDecision(
                http_status=202,
                action="ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW",
                reasons=("high_value_or_supervisor_pending",),
                request_id=req_id,
                execution_channel=channel,
            )

        # F5
        return HybridAutomationDecision(
            http_status=200,
            action="EXECUTE_GOVERNED_HYBRID_AUTOMATION_STEP",
            reasons=("all_controls_satisfied",),
            request_id=req_id,
            execution_channel=channel,
        )


if __name__ == "__main__":
    base = dict(
        request_id="hybrid-001",
        tenant_id="contoso",
        region="eastus2",
        workflow_id="invoice-submit-2026-12",
        execution_channel="API_MCP_DIRECT",
        raw_credential_in_browser_env=False,
        portal_domain_allowlisted=True,
        shared_persistent_browser_profile=False,
        api_endpoint_available=True,
        api_degraded_fallback=False,
        dom_grounding_confidence=0.97,
        warm_sandbox_slots_available=24,
        target_portal_rate_limited=False,
        transaction_value_usd=2400.0,
        max_auto_commit_usd=10000.0,
        irreversible_portal_commit=False,
        ops_supervisor_required=False,
        ops_supervisor_verified=False,
    )

    ok = HybridApiBrowserAutomationGuard.evaluate_automation_step(**base)
    assert ok.http_status == 200 and ok.action == "EXECUTE_GOVERNED_HYBRID_AUTOMATION_STEP"

    f4_value = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "transaction_value_usd": 25000.0}
    )
    assert f4_value.http_status == 202 and f4_value.action == "ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW"

    f4_signoff = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "ops_supervisor_required": True, "ops_supervisor_verified": False}
    )
    assert f4_signoff.http_status == 202 and f4_signoff.action == "ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW"

    f3_slots = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "warm_sandbox_slots_available": 0}
    )
    assert f3_slots.http_status == 429 and f3_slots.action == "THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT"

    f3_rate = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "target_portal_rate_limited": True}
    )
    assert f3_rate.http_status == 429 and f3_rate.action == "THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT"

    f2_bypass = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{
            **base,
            "execution_channel": "EPHEMERAL_BROWSER_SANDBOX",
            "api_endpoint_available": True,
            "api_degraded_fallback": False,
        }
    )
    assert f2_bypass.http_status == 422 and f2_bypass.action == "REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR"

    f2_dom = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "dom_grounding_confidence": 0.70}
    )
    assert f2_dom.http_status == 422 and f2_dom.action == "REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR"

    f1 = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "raw_credential_in_browser_env": True}
    )
    assert f1.http_status == 403 and f1.action == "BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST"

    f1_precedence = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{
            **base,
            "raw_credential_in_browser_env": True,
            "dom_grounding_confidence": 0.20,
            "warm_sandbox_slots_available": 0,
            "transaction_value_usd": 999999.0,
        }
    )
    assert f1_precedence.http_status == 403 and f1_precedence.action == "BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST"

    try:
        HybridApiBrowserAutomationGuard.evaluate_automation_step(**{**base, "warm_sandbox_slots_available": True})
        raise AssertionError("expected bool-as-int ValueError")
    except ValueError:
        pass

    try:
        HybridApiBrowserAutomationGuard.evaluate_automation_step(**{**base, "transaction_value_usd": float("nan")})
        raise AssertionError("expected NaN ValueError")
    except ValueError:
        pass

    try:
        HybridApiBrowserAutomationGuard.evaluate_automation_step(
            **{**base, "irreversible_portal_commit": True, "ops_supervisor_required": False}
        )
        raise AssertionError("expected irreversible_portal_commit invariant ValueError")
    except ValueError:
        pass

    try:
        HybridApiBrowserAutomationGuard.evaluate_automation_step(
            **{**base, "ops_supervisor_required": False, "ops_supervisor_verified": True}
        )
        raise AssertionError("expected supervisor invariant ValueError")
    except ValueError:
        pass

```

## 10) Policy Baseline (JSON)

```json
{
  "policy_name": "hybrid_api_browser_automation_policy",
  "version": "2026-12-02",
  "mode": "enforced",
  "controls": {
    "f1": {
      "action": "BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST",
      "checks": [
        "raw_credential_in_browser_env",
        "portal_domain_allowlisted",
        "shared_persistent_browser_profile"
      ]
    },
    "f2": {
      "action": "REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR",
      "checks": [
        "api_first_route_honored_or_degraded_fallback",
        "dom_grounding_confidence_gte_floor"
      ]
    },
    "f3": {
      "action": "THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT",
      "checks": [
        "warm_sandbox_slots_available_gt_zero",
        "target_portal_rate_limited"
      ]
    },
    "f4": {
      "action": "ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW",
      "checks": [
        "transaction_value_usd_lte_max_auto_commit_usd",
        "ops_supervisor_required_with_verified"
      ]
    },
    "f5": {
      "action": "EXECUTE_GOVERNED_HYBRID_AUTOMATION_STEP"
    }
  },
  "supported_execution_channel": [
    "API_MCP_DIRECT",
    "EPHEMERAL_BROWSER_SANDBOX"
  ]
}
```

## 11) Observability and Audit Correlation (KQL)

```kql
let guard = HybridAutomationGuardDecisions
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, WorkflowId, RequestId, ExecutionChannel, GuardAction, DomGroundingConfidence, WarmSandboxSlotsAvailable
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinWorkflowId = tostring(WorkflowId)
| extend JoinExecutionChannel = tostring(ExecutionChannel);
let runtime = HybridAutomationRuntimeMetrics
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, WorkflowId, RequestId, PortalRateLimited, ApiFallbackTriggered, CommitBlockedBySupervisor, TransactionValueUsd
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinWorkflowId = tostring(WorkflowId)
| extend JoinExecutionChannel = tostring("MIXED");
guard
| join kind=fullouter runtime on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinWorkflowId
| extend EffectiveTimeGenerated = coalesce(JoinTimeGenerated, JoinTimeGenerated1)
| extend EffectiveTenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend EffectiveRegion = coalesce(JoinRegion, JoinRegion1)
| extend EffectiveWorkflowId = coalesce(JoinWorkflowId, JoinWorkflowId1)
| extend UnifiedRequestId = coalesce(RequestId, RequestId1)
| extend UnifiedGuardAction = coalesce(GuardAction, "UNKNOWN")
| extend UnifiedExecutionChannel = coalesce(ExecutionChannel, "UNKNOWN")
| extend UnifiedDomGroundingConfidence = todouble(coalesce(DomGroundingConfidence, real(null)))
| extend UnifiedWarmSandboxSlots = toint(coalesce(WarmSandboxSlotsAvailable, int(null)))
| extend UnifiedPortalRateLimited = tobool(coalesce(PortalRateLimited, bool(false)))
| extend UnifiedApiFallbackTriggered = tobool(coalesce(ApiFallbackTriggered, bool(false)))
| extend UnifiedTransactionValueUsd = todouble(coalesce(TransactionValueUsd, real(null)))
| project-away JoinTimeGenerated, JoinTenantId, JoinRegion, JoinWorkflowId, JoinExecutionChannel, JoinTimeGenerated1, JoinTenantId1, JoinRegion1, JoinWorkflowId1, JoinExecutionChannel1, TimeGenerated1, TenantId1, Region1, WorkflowId1, RequestId1
| summarize
    total_requests = count(),
    blocked_f1 = countif(UnifiedGuardAction == "BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST"),
    rejected_f2 = countif(UnifiedGuardAction == "REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR"),
    throttled_f3 = countif(UnifiedGuardAction == "THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT"),
    escalated_f4 = countif(UnifiedGuardAction == "ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW"),
    executed_f5 = countif(UnifiedGuardAction == "EXECUTE_GOVERNED_HYBRID_AUTOMATION_STEP"),
    p95_dom_grounding_confidence = percentile(UnifiedDomGroundingConfidence, 95),
    p95_transaction_value_usd = percentile(UnifiedTransactionValueUsd, 95),
    p95_warm_sandbox_slots = percentile(UnifiedWarmSandboxSlots, 95),
    portal_rate_limited_count = countif(UnifiedPortalRateLimited == true)
  by EffectiveTimeGenerated, EffectiveTenantId, EffectiveRegion, EffectiveWorkflowId
| extend f1_block_rate = blocked_f1 * 1.0 / max_of(total_requests, 1)
| extend f2_reject_rate = rejected_f2 * 1.0 / max_of(total_requests, 1)
| extend f3_throttle_rate = throttled_f3 * 1.0 / max_of(total_requests, 1)
| extend f4_escalation_rate = escalated_f4 * 1.0 / max_of(total_requests, 1)
| extend f5_execute_rate = executed_f5 * 1.0 / max_of(total_requests, 1)
| extend portal_rate_limited_rate = portal_rate_limited_count * 1.0 / max_of(total_requests, 1)
| order by EffectiveTimeGenerated desc
```

## 12) End-to-End Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    A["Business task ingress<br/>Invoice, customs, claims, supplier portal jobs"] --> B["API-first MCP router<br/>Prefer enterprise APIs and governed connectors"]
    B --> C{"API available and healthy?"}
    C -- "Yes" --> D["API_MCP_DIRECT execution<br/>Low latency, auditable, idempotent-first"]
    C -- "No" --> E["EPHEMERAL_BROWSER_SANDBOX<br/>ACA Dynamic Sessions or AKS Isolated Playwright"]
    E --> F["Zero-secret credential proxy<br/>Short-lived tokens only, no raw secret persistence"]
    F --> G["DOM + vision grounding gate<br/>Validate semantic target before action"]
    D --> H["Policy guard + HITL gate<br/>Supervisor signoff before irreversible commit"]
    G --> H
    H --> I["Audit and telemetry plane<br/>KQL tracing, replay, forensics, and cost attribution"]
```

## 13) Decision Guard Chain (Mermaid)

```mermaid
flowchart TD
    S["Start automation request"] --> F1{"F1 Secret/host/profile checks pass?"}
    F1 -- "No" --> B1["403<br/>BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST"]
    F1 -- "Yes" --> F2{"F2 API-first/grounding checks pass?"}
    F2 -- "No" --> B2["422<br/>REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR"]
    F2 -- "Yes" --> F3{"F3 Capacity/rate-limit checks pass?"}
    F3 -- "No" --> B3["429<br/>THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT"]
    F3 -- "Yes" --> F4{"F4 Value/signoff checks pass?"}
    F4 -- "No" --> B4["202<br/>ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW"]
    F4 -- "Yes" --> F5["200<br/>EXECUTE_GOVERNED_HYBRID_AUTOMATION_STEP"]
```

## 14) Weekly Governance Feedback Loop (Mermaid)

```mermaid
flowchart LR
    A["Weekly operating governance review<br/>Operations, platform, security, and compliance"] --> B["Metric rollup<br/>F1-F5 hit rates, success rate, rollback rate, unit cost"]
    B --> C["Variance analysis<br/>By business domain, portal host, and execution channel"]
    C --> D["Policy tuning<br/>Thresholds, allowlists, fallback conditions, signoff rules"]
    D --> E["Canary replay drills<br/>API healthy, API degraded, browser fallback tri-state"]
    E --> F["Audit archive<br/>Approval chain, evidence package, postmortem actions"]
    F --> A
```

## 15) Enterprise Operating Model and Ownership

RPA-to-agentic modernization is an operating-model redesign, not only a tooling migration. Platform teams should own route policy, isolation controls, and telemetry contracts; operations teams should own process semantics, exception triage, and approval service levels; security and compliance teams should own secret lifecycle policy, evidence retention, and audit traceability. Without a shared metric model, each function optimizes locally and the system degrades globally.

Recommended metric groups:
- **stability**: success rate, timeout rate, portal rate-limit hit rate, rollback success;
- **governance**: F1/F2/F3/F4 distributions, signoff completion rate, repeat policy violations;
- **efficiency**: end-to-end latency, human intervention ratio, exception resolution time;
- **cost**: cost per thousand runs, rework cost, on-call labor cost, audit handling cost.

Maintain three linked ledgers: execution evidence, exception replay, and policy-version ledger. Execution evidence captures gate inputs and outcomes; exception replay captures snapshots and remediation paths; policy-version ledger captures threshold changes, rationale, approval, and rollback conditions. This enables deterministic traceability from business incident to exact run, policy version, and approval chain.

Human-in-the-loop placement should be policy-derived, not ad hoc. A practical risk stratification can combine transaction value, legal impact, process criticality, and portal trust posture. Low-risk actions stay fully automated, medium risk requires additional confirmation, and high risk enforces supervisor signoff.

For multinational operations, keep one control plane with regional policy parameters instead of script forks. Regional thresholds, retention windows, and approval chains can vary without fragmenting the architecture.

## 16) 3-Year TCO Ledger and Crossover Interpretation

### 16.1 Cost Breakdown and Verification Table

| Pattern | Platform / Runtime / Orchestration | Licensing / Execution Processing | Governance / Security / Audit | Incident Rework / Ops Toil | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A: Foundry + API-First MCP + Ephemeral Sandbox | `$1.020M` | `$0.880M` | `$0.510M` | `$0.190M` | `$1.020M + $0.880M + $0.510M + $0.190M = $2.600M (1.00x)` |
| B: Power Automate Hosted RPA + Copilot Studio CUA | `$1.180M` | `$1.120M` | `$0.504M` | `$0.420M` | `$1.180M + $1.120M + $0.504M + $0.420M = $3.224M (1.24x)` |
| C: UiPath/Automation Anywhere Cloud Robots | `$0.940M` | `$1.420M` | `$0.480M` | `$0.800M` | `$0.940M + $1.420M + $0.480M + $0.800M = $3.640M (1.40x)` |
| D: Shared Persistent VM Bot Anti-Pattern | `$0.780M` | `$1.680M` | `$0.360M` | `$1.548M` | `$0.780M + $1.680M + $0.360M + $1.548M = $4.368M (1.68x)` |

### 16.2 Scale Crossover and Selection Logic

Once API-reachable coverage exceeds roughly `60%`, UI-first execution creates avoidable latency and rework. Past `1M` monthly run scale, the cost of weak route governance, secret sprawl, and insufficient approval discipline rises sharply. Pattern A gains by converting high-variance failure cost into deterministic pre-execution policy gates.

Pattern B and C remain valid for specific organizational baselines, but need continuous reassessment of licensing economics, startup behavior, and operations staffing assumptions. Pattern D should remain an explicit anti-pattern due to structural exposure and unstable long-term economics.

Add a quarterly “risk cost per run” metric: expected failure probability multiplied by expected loss per run. If that metric worsens while throughput rises, architecture and governance are out of balance and require structural adjustment.

## 17) Five-Step Rollout Guide

Step 1, **process inventory and risk grading**: classify API-capable and browser-required segments.  
Step 2, **policy guard deployment**: wire F1-F5, audit fields, and replay hooks.  
Step 3, **isolation and credential refactor**: move to ephemeral sandboxes and zero-secret token proxying.  
Step 4, **HITL calibration**: define irreversible-commit thresholds and supervisor SLA.  
Step 5, **scale replication**: templatize successful controls across domains and regions.

Each step should preserve explicit rollback and accountability pathways.

## 18) Good Fit / Not for / RAG Readiness Checklist

**Good fit**  
- API coverage is already material and growing;  
- organization requires auditable controls at high run volume;  
- cross-functional governance can enforce policy-driven execution;  
- browser execution is treated as fallback, not default.

**Not for**  
- one-off scripts with no governance budget or ownership model;  
- no secret proxy or least-privilege baseline;  
- irreversible submissions still rely on verbal approvals;  
- no replay-grade observability foundation.

**RAG readiness**  
- route policies, domain allowlists, and thresholds are versioned;  
- approval and execution evidence is searchable and replayable;  
- exception samples are converted into automated regression checks;  
- policy changes include rationale, approval, and rollback records.

Before production rollout, run a one-week hybrid-channel stress drill across API-healthy, API-degraded, and browser-fallback modes. Validate F1-F5 precedence, HITL chain integrity, rollback behavior, and cost attribution. If critical transitions still rely on ad hoc verbal coordination rather than system signals, the platform is not yet production-ready.
