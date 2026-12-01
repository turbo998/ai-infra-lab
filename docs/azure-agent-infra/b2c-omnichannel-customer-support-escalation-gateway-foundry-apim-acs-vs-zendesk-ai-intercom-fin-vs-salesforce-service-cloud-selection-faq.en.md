# B2C Omnichannel Customer Support Escalation Gateway Selection FAQ

## 1) Executive Summary

This guide targets global B2C retail and e-commerce operations handling `2.4M+` monthly omnichannel support interactions across web/app chat, WhatsApp/SMS, voice, and email, covering `14` country storefronts and workloads such as WISMO tracking, RMA authorization, automated refund or store-credit issuance, carrier loss claims, and live-agent escalation. The architectural objective is not generic chatbot quality; it is deterministic control of identity-order binding, refund policy enforcement, fraud throttling, and warm human handoff.

Recommended Pattern A is `Azure AI Foundry Agent Service + APIM Order/OMS/Refund MCP Gateway + Azure Communication Services (ACS) + Bidirectional Existing Helpdesk Sync`, with three-year TCO **`$0.720M + $0.610M + $0.380M + $0.140M = $1.850M (1.00x)`**.  
Pattern B: **`$0.880M + $0.790M + $0.374M + $0.250M = $2.294M (1.24x)`**; Pattern C: **`$0.960M + $0.940M + $0.360M + $0.330M = $2.590M (1.40x)`**; Pattern D: **`$0.640M + $1.420M + $0.285M + $0.800M = $3.145M (1.70x)`**.

Conclusion: sustainable customer-support automation requires hard identity controls, deterministic policy guards, measurable abuse-throttling, and structured warm handoff into human operations.

## 2) Business Scenario and Boundary Conditions

In multi-country support operations, customer interactions are transaction-bearing operations rather than pure text Q&A. Once refunds, return windows, non-returnable SKUs, claim disputes, and account-level data are involved, every response becomes a policy decision with financial and compliance impact. If identity and order ownership are not hard-gated, common failure modes include cross-account order exposure and social-engineering refund abuse.

Roughly `70%` of interactions can complete through API/MCP execution paths, while `30%` enter higher-risk branches such as high-value refunds, legal-threat escalations, repeat dispute loops, and queue-pressure escalation events. The architecture must emit deterministic action codes and evidence records at each step instead of relying on probabilistic prompt behavior.

Required hard boundaries:
- customer session must be authenticated and order ownership must be verified;
- expired return windows or non-returnable SKUs must be deterministically rejected;
- excessive refund claim velocity must be throttled;
- high-value or legal-risk cases must route through supervisor handoff;
- human escalation must include a structured context pack.

These boundaries must be machine-enforced, not documentation-only. Every decision path should produce status code, action name, reason, and key signal snapshot for forensic replay and dispute handling.

## 3) Four Mainstream Enterprise Architecture Patterns

### 3.1 Pattern A (Recommended): Foundry Agent + APIM MCP Gateway + ACS + Bidirectional Helpdesk Sync

This architecture separates conversational reasoning from transactional execution. Foundry coordinates policy-aware reasoning, APIM enforces identity and quota governance, MCP tools execute order/refund operations, ACS handles messaging/voice channels, and the existing helpdesk remains the primary human workspace.

### 3.2 Pattern B: Zendesk AI / Intercom Fin Per-Resolution Commercial SaaS

This path offers rapid time-to-value and fast initial deflection setup. At `1M+` monthly resolved tickets, per-resolution pricing can scale super-linearly and custom multi-ERP/OMS transactional write-back is often constrained by platform boundaries.

### 3.3 Pattern C: Salesforce Service Cloud + Agentforce Full CRM Migration

This path can deliver a unified workspace in Salesforce-centric estates. In heterogeneous support stacks, enterprise seat licensing plus multi-quarter migration effort can inflate three-year TCO relative to a governed synchronization strategy.

### 3.4 Pattern D (Anti-Pattern): Ungrounded Prompt-Only Bot with Unauthenticated Order Access

This path typically skips identity controls, policy gates, and abuse throttling in favor of superficial launch speed. The result is accumulated fraud exposure, cross-account leakage risk, policy-violating refunds, and brittle cold handoffs to human agents.

## 4) End-to-End Reference Layering

Recommended six-layer decomposition:
1. **Ingress and identity layer**: channel intake, session security, customer authentication;
2. **Transaction-binding layer**: order ownership checks and storefront policy loading;
3. **Policy-guard layer**: deterministic F1-F5 decision controls;
4. **Execution orchestration layer**: Foundry agent routing, MCP transactions, ACS channel actions;
5. **Human-collaboration layer**: structured context pack, supervisor routing, helpdesk synchronization;
6. **Observability and audit layer**: KQL tracing, fraud metrics, queue pressure, and cost attribution.

This layering localizes risk controls in policy gates while preserving channel responsiveness and human-operations continuity.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: Foundry + APIM + ACS + Existing Helpdesk Sync | Pattern B: Zendesk AI / Intercom Fin | Pattern C: Salesforce Service Cloud + Agentforce | Pattern D: Ungrounded Prompt-Only Bot |
|---|---|---|---|---|
| 1) Identity and order-binding integrity | `99%+` | `95%–98%` | `97%–99%` | `<85%` |
| 2) Return-policy consistency | High | Medium-high | High | Low |
| 3) Refund-abuse suppression | High | Medium | Medium-high | Low |
| 4) First-response P95 | `0.8s–1.6s` | `0.9s–1.8s` | `1.1s–2.2s` | `0.7s–1.3s` |
| 5) Human-handoff context completeness | `96%–99%` | `88%–95%` | `92%–97%` | `<70%` |
| 6) Multi-system transactional write-back capability | High | Medium | Medium-high | Low |
| 7) Channel extensibility | High | Medium | Medium | Low |
| 8) Audit traceability | High | Medium-high | High | Low |
| 9) Day-2 operations burden | `1.40 FTE` | `1.10 FTE` | `1.60 FTE` | `1.80 FTE` |
| 10) Escalation-path stability | High | Medium-high | High | Low |
| 11) Compliance-incident exposure | Low | Medium | Medium-low | High |
| 12) 3-Year TCO | `$0.720M + $0.610M + $0.380M + $0.140M = $1.850M (1.00x)` | `$0.880M + $0.790M + $0.374M + $0.250M = $2.294M (1.24x)` | `$0.960M + $0.940M + $0.360M + $0.330M = $2.590M (1.40x)` | `$0.640M + $1.420M + $0.285M + $0.800M = $3.145M (1.70x)` |

## 6) Recommendation and Anti-Pattern Warnings

Recommendations:
- **Recommendation 1**: enforce identity-authentication and order-ownership gates before any transaction action.
- **Recommendation 2**: treat refund and return operations as governed transactions, not free-form text generation.
- **Recommendation 3**: require structured warm handoff for high-risk and high-value cases.

Anti-pattern warnings:
- unauthenticated order lookups;
- policy-bypassing automatic refunds;
- queue-pressure bypass of guard controls;
- legal-risk cases without supervisor signoff;
- audit based only on chat text without tool-call evidence.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (policy modeling)**: codify storefront policy, SKU return restrictions, and refund thresholds into a shared baseline.  
**Day 1 (guard enforcement)**: deploy F1-F5, integrate OMS/Refund MCP flows, and activate context-pack handoff.  
**Day 2 (operationalization)**: run weekly abuse reviews, monthly refund-funnel reviews, and quarterly compliance sampling.

Add a cross-channel consistency replay program in Day 2 to verify policy parity and handoff quality across channels for the same customer journey.

## 8) Architect Decision FAQs (Q1-Q6)

Q1: Why is identity-order binding the first gate? Cross-account order exposure is a financial and privacy incident, not a cosmetic support error. The downstream remediation cost is typically orders of magnitude larger than the original interaction cost.  
Q2: Why hard-reject expired return windows and non-returnable SKUs? These are deterministic business constraints and should not be delegated to probabilistic generation. Policy hard-gates reduce unauthorized refunds and prevent manual clawback overhead.  
Q3: How should refund-velocity thresholds be set? Start from 90-day claim distribution, apply conservative initial thresholds such as `3`, then calibrate with false-positive and false-negative outcomes. This should be treated as ongoing operations policy, not one-time tuning.  
Q4: Why require supervisor handoff for high-value refunds? High-value errors carry asymmetric financial and legal downside. Structured handoff evidence improves both decision quality and post-event defensibility.  
Q5: Under live-queue saturation, what should remain non-negotiable first? Keep F1 identity and order-ownership gates plus F2 policy hard-reject controls enforced ahead of any speed optimization. After those controls are preserved, apply tiered queueing and deferred callback paths instead of bypassing pre-gates under load.  
Q6: How do we balance automation throughput and human safety net? Keep low-risk low-value flows automated while routing high-risk cases through supervised escalation with full context. This preserves scale economics without compromising incident resilience.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class OmnichannelDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    case_id: str
    channel_type: str


class OmnichannelRefundEscalationGuard:
    MAX_REFUND_CLAIMS_90D = 3
    SUPPORTED_CHANNEL_TYPES = {
        "WEB_APP_CHAT",
        "MESSAGING_WHATSAPP_SMS",
        "VOICE_ACS_PSTN",
        "EMAIL_ASYNC",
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
    def evaluate_case(
        cls,
        *,
        case_id: object,
        tenant_id: object,
        customer_id: object,
        order_id: object,
        channel_type: object,
        customer_session_authenticated: object,
        order_belongs_to_customer: object,
        return_window_expired: object,
        sku_non_returnable_hazard_or_final_sale: object,
        customer_refund_claims_90d: object,
        live_handoff_queue_saturated: object,
        refund_amount_usd: object,
        max_auto_refund_usd: object,
        supervisor_handoff_required: object,
        supervisor_handoff_verified: object,
        vip_or_legal_threat_flag: object,
        context_pack_complete: object,
    ) -> OmnichannelDecision:
        cid = cls._validate_non_empty_str(case_id, "case_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(customer_id, "customer_id")
        _ = cls._validate_non_empty_str(order_id, "order_id")
        channel = cls._validate_non_empty_str(channel_type, "channel_type")

        authed = cls._validate_bool(customer_session_authenticated, "customer_session_authenticated")
        own_order = cls._validate_bool(order_belongs_to_customer, "order_belongs_to_customer")
        window_expired = cls._validate_bool(return_window_expired, "return_window_expired")
        sku_blocked = cls._validate_bool(sku_non_returnable_hazard_or_final_sale, "sku_non_returnable_hazard_or_final_sale")
        queue_saturated = cls._validate_bool(live_handoff_queue_saturated, "live_handoff_queue_saturated")
        supervisor_required = cls._validate_bool(supervisor_handoff_required, "supervisor_handoff_required")
        supervisor_verified = cls._validate_bool(supervisor_handoff_verified, "supervisor_handoff_verified")
        vip_or_legal = cls._validate_bool(vip_or_legal_threat_flag, "vip_or_legal_threat_flag")
        context_pack_ok = cls._validate_bool(context_pack_complete, "context_pack_complete")

        claims_90d = cls._validate_int(customer_refund_claims_90d, "customer_refund_claims_90d", minimum=0, maximum=1000)
        amount = cls._validate_float(refund_amount_usd, "refund_amount_usd", minimum=0.0, maximum=10**9)
        max_auto = cls._validate_float(max_auto_refund_usd, "max_auto_refund_usd", minimum=0.0, maximum=10**9)

        if channel not in cls.SUPPORTED_CHANNEL_TYPES:
            raise ValueError("channel_type not supported")
        if supervisor_verified and (not supervisor_required):
            raise ValueError("supervisor_handoff_verified requires supervisor_handoff_required=True")
        if vip_or_legal and (not supervisor_required):
            raise ValueError("vip_or_legal_threat_flag requires supervisor_handoff_required=True")

        # F1
        if (not authed) or (not own_order):
            return OmnichannelDecision(
                http_status=403,
                action="BLOCK_UNVERIFIED_CUSTOMER_SESSION_OR_CROSS_ACCOUNT_ORDER_ACCESS",
                reasons=("identity_or_order_binding_violation",),
                case_id=cid,
                channel_type=channel,
            )

        # F2
        if window_expired or sku_blocked:
            return OmnichannelDecision(
                http_status=422,
                action="REJECT_RETURN_WINDOW_EXPIRED_OR_NON_RETURNABLE_SKU_POLICY",
                reasons=("refund_policy_violation",),
                case_id=cid,
                channel_type=channel,
            )

        # F3
        if (claims_90d > cls.MAX_REFUND_CLAIMS_90D) or queue_saturated:
            return OmnichannelDecision(
                http_status=429,
                action="THROTTLE_REFUND_VELOCITY_ABUSE_OR_LIVE_QUEUE_BACKPRESSURE",
                reasons=("abuse_or_queue_backpressure",),
                case_id=cid,
                channel_type=channel,
            )

        # F4
        if (amount > max_auto) or (supervisor_required and (not supervisor_verified)):
            reason = "amount_above_limit" if amount > max_auto else "supervisor_handoff_pending"
            if not context_pack_ok:
                reason = reason + "+context_pack_incomplete"
            return OmnichannelDecision(
                http_status=202,
                action="ESCALATE_LIVE_SUPERVISOR_WARM_HANDOFF_WITH_CONTEXT_PACK",
                reasons=(reason,),
                case_id=cid,
                channel_type=channel,
            )

        # F5
        return OmnichannelDecision(
            http_status=200,
            action="EXECUTE_GOVERNED_OMNICHANNEL_SUPPORT_RESOLUTION",
            reasons=("all_controls_satisfied",),
            case_id=cid,
            channel_type=channel,
        )


def _base_kwargs() -> dict:
    return {
        "case_id": "case-1001",
        "tenant_id": "tenant-retail-global",
        "customer_id": "cust-7788",
        "order_id": "ord-9001",
        "channel_type": "WEB_APP_CHAT",
        "customer_session_authenticated": True,
        "order_belongs_to_customer": True,
        "return_window_expired": False,
        "sku_non_returnable_hazard_or_final_sale": False,
        "customer_refund_claims_90d": 1,
        "live_handoff_queue_saturated": False,
        "refund_amount_usd": 38.5,
        "max_auto_refund_usd": 50.0,
        "supervisor_handoff_required": False,
        "supervisor_handoff_verified": False,
        "vip_or_legal_threat_flag": False,
        "context_pack_complete": True,
    }


def _assert_action(expected_status: int, expected_action: str, **overrides: object) -> None:
    payload = _base_kwargs()
    payload.update(overrides)
    decision = OmnichannelRefundEscalationGuard.evaluate_case(**payload)
    assert decision.http_status == expected_status, decision
    assert decision.action == expected_action, decision


if __name__ == "__main__":
    # 200
    _assert_action(200, "EXECUTE_GOVERNED_OMNICHANNEL_SUPPORT_RESOLUTION")

    # 202 sub-reasons
    _assert_action(
        202,
        "ESCALATE_LIVE_SUPERVISOR_WARM_HANDOFF_WITH_CONTEXT_PACK",
        refund_amount_usd=120.0,
    )
    _assert_action(
        202,
        "ESCALATE_LIVE_SUPERVISOR_WARM_HANDOFF_WITH_CONTEXT_PACK",
        supervisor_handoff_required=True,
        supervisor_handoff_verified=False,
    )

    # 429 sub-reasons
    _assert_action(
        429,
        "THROTTLE_REFUND_VELOCITY_ABUSE_OR_LIVE_QUEUE_BACKPRESSURE",
        customer_refund_claims_90d=4,
    )
    _assert_action(
        429,
        "THROTTLE_REFUND_VELOCITY_ABUSE_OR_LIVE_QUEUE_BACKPRESSURE",
        live_handoff_queue_saturated=True,
    )

    # 422 sub-reasons
    _assert_action(
        422,
        "REJECT_RETURN_WINDOW_EXPIRED_OR_NON_RETURNABLE_SKU_POLICY",
        return_window_expired=True,
    )
    _assert_action(
        422,
        "REJECT_RETURN_WINDOW_EXPIRED_OR_NON_RETURNABLE_SKU_POLICY",
        sku_non_returnable_hazard_or_final_sale=True,
    )

    # 403
    _assert_action(
        403,
        "BLOCK_UNVERIFIED_CUSTOMER_SESSION_OR_CROSS_ACCOUNT_ORDER_ACCESS",
        customer_session_authenticated=False,
    )

    # precedence: 403 beats 422/429/202
    _assert_action(
        403,
        "BLOCK_UNVERIFIED_CUSTOMER_SESSION_OR_CROSS_ACCOUNT_ORDER_ACCESS",
        customer_session_authenticated=False,
        return_window_expired=True,
        customer_refund_claims_90d=9,
        refund_amount_usd=500.0,
        supervisor_handoff_required=True,
    )

    # bool-as-int/float ValueError
    try:
        OmnichannelRefundEscalationGuard.evaluate_case(**{**_base_kwargs(), "customer_refund_claims_90d": True})
        raise AssertionError("expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        OmnichannelRefundEscalationGuard.evaluate_case(**{**_base_kwargs(), "refund_amount_usd": False})
        raise AssertionError("expected ValueError for bool-as-float")
    except ValueError:
        pass

    # NaN ValueError
    try:
        OmnichannelRefundEscalationGuard.evaluate_case(**{**_base_kwargs(), "refund_amount_usd": float("nan")})
        raise AssertionError("expected ValueError for NaN")
    except ValueError:
        pass

    # cross-field invariants
    try:
        OmnichannelRefundEscalationGuard.evaluate_case(**{**_base_kwargs(), "supervisor_handoff_required": False, "supervisor_handoff_verified": True})
        raise AssertionError("expected ValueError for verified without required")
    except ValueError:
        pass

    try:
        OmnichannelRefundEscalationGuard.evaluate_case(**{**_base_kwargs(), "vip_or_legal_threat_flag": True, "supervisor_handoff_required": False})
        raise AssertionError("expected ValueError for vip_or_legal without required")
    except ValueError:
        pass
```

## 10) Policy Baseline (JSON)

```json
{
  "policy_id": "omnichannel-refund-escalation-v1",
  "description": "B2C omnichannel support guardrail policy with authenticated order binding, refund policy checks, abuse throttling, and supervised warm handoff.",
  "constants": {
    "MAX_REFUND_CLAIMS_90D": 3,
    "supported_channel_type": [
      "WEB_APP_CHAT",
      "MESSAGING_WHATSAPP_SMS",
      "VOICE_ACS_PSTN",
      "EMAIL_ASYNC"
    ]
  },
  "inputs": {
    "case_id": "string",
    "tenant_id": "string",
    "customer_id": "string",
    "order_id": "string",
    "channel_type": "string",
    "customer_session_authenticated": "bool",
    "order_belongs_to_customer": "bool",
    "return_window_expired": "bool",
    "sku_non_returnable_hazard_or_final_sale": "bool",
    "customer_refund_claims_90d": "int",
    "live_handoff_queue_saturated": "bool",
    "refund_amount_usd": "float",
    "max_auto_refund_usd": "float",
    "supervisor_handoff_required": "bool",
    "supervisor_handoff_verified": "bool",
    "vip_or_legal_threat_flag": "bool",
    "context_pack_complete": "bool"
  },
  "flow": [
    {
      "step": "F1",
      "if": "(not customer_session_authenticated) or (not order_belongs_to_customer)",
      "then": {
        "http_status": 403,
        "action": "BLOCK_UNVERIFIED_CUSTOMER_SESSION_OR_CROSS_ACCOUNT_ORDER_ACCESS"
      }
    },
    {
      "step": "F2",
      "if": "return_window_expired or sku_non_returnable_hazard_or_final_sale",
      "then": {
        "http_status": 422,
        "action": "REJECT_RETURN_WINDOW_EXPIRED_OR_NON_RETURNABLE_SKU_POLICY"
      }
    },
    {
      "step": "F3",
      "if": "(customer_refund_claims_90d > MAX_REFUND_CLAIMS_90D) or live_handoff_queue_saturated",
      "then": {
        "http_status": 429,
        "action": "THROTTLE_REFUND_VELOCITY_ABUSE_OR_LIVE_QUEUE_BACKPRESSURE"
      }
    },
    {
      "step": "F4",
      "if": "(refund_amount_usd > max_auto_refund_usd) or (supervisor_handoff_required and not supervisor_handoff_verified)",
      "then": {
        "http_status": 202,
        "action": "ESCALATE_LIVE_SUPERVISOR_WARM_HANDOFF_WITH_CONTEXT_PACK"
      }
    },
    {
      "step": "F5",
      "if": "otherwise",
      "then": {
        "http_status": 200,
        "action": "EXECUTE_GOVERNED_OMNICHANNEL_SUPPORT_RESOLUTION"
      }
    }
  ]
}
```

## 11) Observability and Audit Correlation (KQL)

```kql
let Decisions = datatable(
    JoinCaseId:string,
    JoinTenantId:string,
    DecisionTs:datetime,
    HttpStatus:int,
    Action:string,
    Reasons:string
)
[
    "case-1001", "tenant-retail-global", now(-20m), 200, "EXECUTE_GOVERNED_OMNICHANNEL_SUPPORT_RESOLUTION", "all_controls_satisfied",
    "case-1002", "tenant-retail-global", now(-18m), 403, "BLOCK_UNVERIFIED_CUSTOMER_SESSION_OR_CROSS_ACCOUNT_ORDER_ACCESS", "identity_or_order_binding_violation",
    "case-1003", "tenant-retail-global", now(-16m), 422, "REJECT_RETURN_WINDOW_EXPIRED_OR_NON_RETURNABLE_SKU_POLICY", "refund_policy_violation",
    "case-1004", "tenant-retail-global", now(-14m), 429, "THROTTLE_REFUND_VELOCITY_ABUSE_OR_LIVE_QUEUE_BACKPRESSURE", "abuse_or_queue_backpressure",
    "case-1005", "tenant-retail-global", now(-12m), 202, "ESCALATE_LIVE_SUPERVISOR_WARM_HANDOFF_WITH_CONTEXT_PACK", "supervisor_handoff_pending"
];
let Signals = datatable(
    JoinCaseId:string,
    JoinTenantId:string,
    ChannelType:string,
    CustomerSessionAuthenticated:bool,
    OrderBelongsToCustomer:bool,
    ReturnWindowExpired:bool,
    SkuNonReturnable:bool,
    RefundClaims90d:int,
    LiveQueueSaturated:bool,
    RefundAmountUsd:real,
    MaxAutoRefundUsd:real,
    SupervisorRequired:bool,
    SupervisorVerified:bool
)
[
    "case-1001", "tenant-retail-global", "WEB_APP_CHAT", true, true, false, false, 1, false, 38.5, 50.0, false, false,
    "case-1002", "tenant-retail-global", "VOICE_ACS_PSTN", false, true, false, false, 0, false, 15.0, 50.0, false, false,
    "case-1003", "tenant-retail-global", "MESSAGING_WHATSAPP_SMS", true, true, true, false, 1, false, 20.0, 50.0, false, false,
    "case-1004", "tenant-retail-global", "EMAIL_ASYNC", true, true, false, false, 6, true, 28.0, 50.0, false, false,
    "case-1005", "tenant-retail-global", "WEB_APP_CHAT", true, true, false, false, 2, false, 180.0, 50.0, true, false
];
Decisions
| join kind=fullouter Signals on JoinCaseId, JoinTenantId
| extend CaseId = coalesce(JoinCaseId, JoinCaseId1)
| extend TenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend Decision = coalesce(Action, "MISSING_DECISION")
| extend StatusCode = coalesce(HttpStatus, -1)
| extend Channel = coalesce(ChannelType, "UNKNOWN")
| project-away JoinCaseId1, JoinTenantId1
| order by DecisionTs desc nulls last
| summarize
    TotalCases = count(),
    Blocked403 = countif(StatusCode == 403),
    Rejected422 = countif(StatusCode == 422),
    Throttled429 = countif(StatusCode == 429),
    Escalated202 = countif(StatusCode == 202),
    Executed200 = countif(StatusCode == 200),
    AvgRefundAmount = avg(RefundAmountUsd),
    QueuePressureRate = 100.0 * countif(LiveQueueSaturated) / countif(isnotnull(LiveQueueSaturated))
  by TenantId, Channel
| order by TenantId asc, Channel asc
```

## 12) End-to-End Architecture Diagram (Mermaid)

```mermaid
flowchart TD
    A[Customer Channels Web App Chat WhatsApp SMS Voice Email] --> B[APIM Omnichannel Gateway]
    B --> C[Identity and Order Binding Guard]
    C --> D[Foundry Agent Service]
    D --> E[OMS and Refund MCP Tools]
    D --> F[Policy Engine Return Window and SKU Rules]
    D --> G[Fraud Velocity and Queue Telemetry]
    D --> H[ACS Voice and Messaging Orchestration]
    H --> I[Existing Helpdesk Bi-directional Sync]
    D --> J[Warm Context Pack Builder]
    J --> I
    I --> K[Live Supervisor and Human Agent]
    D --> L[Audit and FinOps Ledger]
```

## 13) Decision Guard Chain (Mermaid)

```mermaid
flowchart TD
    S[Start Evaluate Support Case] --> F1{F1 Session Auth and Order Ownership}
    F1 -- Fail --> A403[403 BLOCK_UNVERIFIED_CUSTOMER_SESSION_OR_CROSS_ACCOUNT_ORDER_ACCESS]
    F1 -- Pass --> F2{F2 Return Window and SKU Policy}
    F2 -- Fail --> A422[422 REJECT_RETURN_WINDOW_EXPIRED_OR_NON_RETURNABLE_SKU_POLICY]
    F2 -- Pass --> F3{F3 Refund Velocity and Queue Saturation}
    F3 -- Fail --> A429[429 THROTTLE_REFUND_VELOCITY_ABUSE_OR_LIVE_QUEUE_BACKPRESSURE]
    F3 -- Pass --> F4{F4 Amount and Supervisor Handoff Gate}
    F4 -- Escalate --> A202[202 ESCALATE_LIVE_SUPERVISOR_WARM_HANDOFF_WITH_CONTEXT_PACK]
    F4 -- Pass --> A200[200 EXECUTE_GOVERNED_OMNICHANNEL_SUPPORT_RESOLUTION]
```

## 14) Weekly Governance Feedback Loop (Mermaid)

```mermaid
flowchart LR
    P1[Weekly Policy Review]
    P2[Shadow Replay and Drift Detection]
    P3[Threshold Recalibration]
    P4[Cost and Fraud Loss Review]
    P5[Helpdesk Handoff Quality Audit]
    P6[Release Gate Approval]
    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P1
```

## 15) Enterprise Operating Model and Ownership

Use a four-party governance model: platform engineering owns guard implementation and release gates, business policy owners maintain return/refund policy definitions, risk teams calibrate abuse controls, and support operations own handoff quality. Clear accountability boundaries prevent escalation ambiguity during incident windows.

Maintain three linked ledgers: policy-version ledger, decision-event ledger, and financial-impact ledger. Combined, these transform support-agent outcomes from anecdotal sentiment into measurable operating discipline.

## 16) Three-Year TCO Ledger and Inflection Analysis

### 16.1 Cost Breakdown and Validation Table

| Pattern | Platform & Runtime | Operations & Support | Risk & Compliance | Rework & Incident | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A | `$0.720M` | `$0.610M` | `$0.380M` | `$0.140M` | `$1.850M (1.00x)` |
| B | `$0.880M` | `$0.790M` | `$0.374M` | `$0.250M` | `$2.294M (1.24x)` |
| C | `$0.960M` | `$0.940M` | `$0.360M` | `$0.330M` | `$2.590M (1.40x)` |
| D | `$0.640M` | `$1.420M` | `$0.285M` | `$0.800M` | `$3.145M (1.70x)` |

### 16.2 Scale Inflection and Selection Logic

At `1M+` monthly resolved cases, per-resolution SaaS pricing and constrained transactional write-backs tend to drive escalating marginal cost in Pattern B. Pattern C shifts burden into migration and licensing overhead when existing systems are heterogeneous.

Pattern A preserves incumbent helpdesk investment while centralizing governance at gateway and guard layers, yielding lower long-horizon incident and rework exposure. Pattern D appears inexpensive initially but typically externalizes cost into fraud payouts, remediation labor, and compliance corrective action.

## 17) Five-Step Rollout Guide

1. Define storefront policy dictionary, SKU return constraints, and refund-threshold baseline.  
2. Deploy F1-F5 in sequence, starting with identity and order-ownership gates.  
3. Integrate OMS/Refund MCP paths with bidirectional helpdesk synchronization and context packs.  
4. Run weekly abuse and escalation reviews plus monthly cost-quality calibration.  
5. Execute shadow drills for high-risk scenarios and promote evidence-backed policy updates.

## 18) Good Fit / Not for / RAG Readiness Checklist

**Good fit**: multi-country support operations with heterogeneous OMS/helpdesk systems, policy-heavy refund workflows, and strict auditability requirements.  
**Not for**: single-channel FAQ-only bots with no transaction write-back and no compliance exposure.  
**RAG readiness checklist**: versioned policy sources, structured refund constraints, traceable session logs, normalized handoff schema, and approved policy-change workflow.
