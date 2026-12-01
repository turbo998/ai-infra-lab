# Enterprise Customer 360 Personalization Agent Data Plane Selection FAQ

## 1) Executive Summary

This guide targets global multi-brand retail and loyalty operations serving `45M` active customer profiles and `180M` monthly real-time personalization and Next-Best-Action interactions across mobile concierge, web checkout assistant, in-store clienteling tablets, and opted-in loyalty outreach. The architecture challenge is not response fluency; it is deterministic control of profile freshness, consent suppression, inventory gating, contact-fatigue limits, and VIP retention approval.

Recommended Pattern A is `Microsoft Fabric OneLake Zero-Copy Shortcuts + Azure Cosmos DB (DiskANN Operational Profile & Real-Time State) + Azure AI Search Catalog Hybrid RAG + Foundry Agent Service`, with three-year TCO **`$1.080M + $0.890M + $0.520M + $0.210M = $2.700M (1.00x)`**.  
Pattern B: **`$1.240M + $1.180M + $0.491M + $0.410M = $3.321M (1.23x)`**; Pattern C: **`$0.880M + $1.620M + $0.463M + $0.790M = $3.753M (1.39x)`**; Pattern D: **`$0.720M + $1.980M + $0.378M + $1.350M = $4.428M (1.64x)`**.

Conclusion: Customer 360 personalization at scale requires a governed data plane that enforces consent, freshness, stock validity, fatigue suppression, and human approval for high-value retention offers.

## 2) Business Scenario and Boundary Conditions

At this scale, each personalization decision can trigger real business actions such as incentives, retention offers, product recommendations, and outbound outreach. If profile updates lag, consent flags drift, or inventory states are stale, the system can recommend unavailable products, message revoked users, or over-contact customers, creating direct compliance and brand risk.

The platform must support sub-second operational freshness while enforcing GDPR/CCPA consent governance and sensitive-trait inference suppression. It must also apply contact-fatigue limits and route high-value churn-retention concessions into human approval paths. Without deterministic policy gates, growth optimization quickly degrades into compliance exposure.

Required hard boundaries:
- consent revocation must block channel activation immediately;
- stale profiles and out-of-stock candidates must be rejected before activation;
- seven-day channel fatigue caps must be enforced as hard controls;
- high-value VIP concessions above policy threshold require supervisor approval;
- sensitive-trait inference detection must hard-block activation and trigger audit flow.

## 3) Four Mainstream Enterprise Architecture Patterns

### 3.1 Pattern A (Recommended): OneLake Zero-Copy + Cosmos DiskANN Real-Time Profile + AI Search + Foundry Agent

This design combines a unified lakehouse data plane with operational real-time state and governed agent execution. It minimizes data duplication while preserving low-latency activation and centralized consent/fatigue governance.

### 3.2 Pattern B: Salesforce Data Cloud + Marketing Cloud Personalization Suite

This path accelerates CRM-native activation, but high-frequency streaming ingestion, identity resolution, and activation credit usage can scale steeply at `45M` profile volume. Duplicate enterprise data domains are also common.

### 3.3 Pattern C: Composable Segment CDP + Warehouse + Standalone Vector DB

This path is flexible for multi-destination routing, but profile and consent propagation often traverses multiple sync hops. The result can be `15–60 min` freshness lag and fragmented privacy governance across multiple control planes.

### 3.4 Pattern D (Anti-Pattern): Nightly Batch CSV Sync with Unchecked Prompt Personalization

This path appears simple but fails under real-time personalization requirements. Common outcomes include revoked-consent outreach, stale-inventory recommendations, sensitive-inference violations, and unthrottled channel fatigue.

## 4) End-to-End Reference Layering

Recommended six-layer decomposition:
1. **Data ingress layer**: OneLake shortcuts, event ingestion, customer identity mapping;
2. **Operational profile layer**: Cosmos DiskANN real-time profile, preference, and fatigue state;
3. **Knowledge and retrieval layer**: AI Search catalog and policy hybrid retrieval;
4. **Policy-guard layer**: consent, suppression, freshness, inventory, and fatigue hard gates;
5. **Agent execution layer**: Foundry agent orchestration and channel activation routing;
6. **Audit and FinOps layer**: KQL for action traceability, compliance events, and cost-to-outcome.

This layering keeps policy risk isolated in deterministic guards while preserving low-latency personalization delivery.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: Fabric + Cosmos + AI Search + Foundry Agent | Pattern B: Salesforce Data Cloud + MC Personalization | Pattern C: Segment + Warehouse + Vector DB | Pattern D: Nightly Batch CSV + Prompt-only |
|---|---|---|---|---|
| 1) Operational profile freshness | `<1s` | `2s–10s` | `15m–60m` | `T+1` |
| 2) Consent suppression enforcement | High | Medium-high | Medium | Low |
| 3) Sensitive-trait suppression robustness | High | Medium-high | Medium | Low |
| 4) In-stock recommendation reliability | High | Medium | Medium | Low |
| 5) Contact-fatigue cap precision | High | Medium-high | Medium | Low |
| 6) Cross-brand governance consistency | High | Medium-high | Medium | Low |
| 7) Audit traceability depth | High | Medium | Medium | Low |
| 8) Data duplication risk | Low | Medium | High | High |
| 9) Day-2 operations burden | `1.50 FTE` | `1.70 FTE` | `2.30 FTE` | `2.10 FTE` |
| 10) Compliance readiness | High | Medium-high | Medium | Low |
| 11) Personalization consistency | High | Medium-high | Medium | Low |
| 12) 3-Year TCO | `$1.080M + $0.890M + $0.520M + $0.210M = $2.700M (1.00x)` | `$1.240M + $1.180M + $0.491M + $0.410M = $3.321M (1.23x)` | `$0.880M + $1.620M + $0.463M + $0.790M = $3.753M (1.39x)` | `$0.720M + $1.980M + $0.378M + $1.350M = $4.428M (1.64x)` |

## 6) Recommendation and Anti-Pattern Warnings

Recommendations:
- **Recommendation 1**: enforce consent suppression and sensitive-inference blocking as first-class policy controls.
- **Recommendation 2**: enforce freshness and inventory gates before activation decisions.
- **Recommendation 3**: require human approval for high-value VIP retention concessions.

Anti-pattern warnings:
- stale batch-driven personalization with delayed consent sync;
- inventory-unaware recommendations;
- no channel fatigue cap;
- unmanaged sensitive-segment inference;
- high-value concessions without approval evidence.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (data baseline)**: establish customer key model, consent taxonomy, suppression semantics, and inventory signal contract.  
**Day 1 (guard enforcement)**: deploy F1-F5 controls, wire Cosmos operational profile, AI Search catalog retrieval, and channel activation router.  
**Day 2 (operationalization)**: run weekly fatigue-and-consent reviews, monthly compliance replay, and quarterly conversion-versus-risk calibration.

Add a consent-revocation stress drill in Day 2 to validate minute-level suppression propagation across all channels.

## 8) Architect Decision FAQs (Q1-Q6)

Q1: Why is sub-second operational freshness mandatory in Customer 360 personalization? Recommendations tied to outdated profile state can immediately suggest already purchased or unavailable items. At `180M` monthly interactions, small freshness lag multiplies into large conversion and trust impact.  
Q2: Why must consent revocation be a first-order gate? Post-revocation outreach is a direct compliance risk under GDPR/CCPA and can trigger immediate complaint escalation. Hard pre-activation gating is materially safer than downstream cleanup.  
Q3: How should fatigue caps be initialized? Start with conservative seven-day caps such as `MAX_TOUCHES_7D=4`, then tune by channel-level response and unsubscribe curves. Treat cap governance as an ongoing policy loop rather than one-time configuration.  
Q4: Why require human approval for high-value VIP retention concessions? These offers carry asymmetric margin and fairness risk that automated flows may misprice. Human approval adds business-judgment control where downside is disproportionate.  
Q5: Under RU saturation or peak activation pressure, what must remain non-negotiable? Keep F1 consent/suppression and F2 freshness/inventory gates enforced before throughput optimization. After those controls are preserved, apply staged queueing and deferred activation callbacks instead of bypassing hard gates.  
Q6: How do we balance conversion lift with customer fatigue? Optimize conversion, unsubscribe, and complaint rates as a joint objective rather than maximizing sends. Sustainable personalization requires explicit experience-cost constraints in the activation policy.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class Customer360Decision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    profile_id: str
    activation_channel: str


class Customer360ConsentSuppressionGuard:
    MAX_PROFILE_STALENESS_SEC = 300
    MAX_TOUCHES_7D = 4
    MAX_AUTO_CONCESSION_USD = 75.0
    SUPPORTED_CHANNELS = {
        "IN_APP_CONCIERGE",
        "WEB_CHECKOUT_AGENT",
        "CLIENTELING_TABLET",
        "OPTED_IN_CRM_MESSAGE",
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
    def evaluate_activation(
        cls,
        *,
        profile_id: object,
        tenant_id: object,
        brand_id: object,
        activation_channel: object,
        channel_consent_granted: object,
        global_suppression_listed: object,
        sensitive_trait_inference_detected: object,
        profile_staleness_seconds: object,
        candidate_sku_in_stock: object,
        outbound_touches_7d: object,
        cosmos_partition_ru_saturated: object,
        vip_churn_concession_usd: object,
        retention_supervisor_required: object,
        retention_supervisor_verified: object,
    ) -> Customer360Decision:
        pid = cls._validate_non_empty_str(profile_id, "profile_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(brand_id, "brand_id")
        channel = cls._validate_non_empty_str(activation_channel, "activation_channel")

        consent_granted = cls._validate_bool(channel_consent_granted, "channel_consent_granted")
        suppressed = cls._validate_bool(global_suppression_listed, "global_suppression_listed")
        sensitive_inference = cls._validate_bool(sensitive_trait_inference_detected, "sensitive_trait_inference_detected")
        in_stock = cls._validate_bool(candidate_sku_in_stock, "candidate_sku_in_stock")
        ru_saturated = cls._validate_bool(cosmos_partition_ru_saturated, "cosmos_partition_ru_saturated")
        supervisor_required = cls._validate_bool(retention_supervisor_required, "retention_supervisor_required")
        supervisor_verified = cls._validate_bool(retention_supervisor_verified, "retention_supervisor_verified")

        staleness_sec = cls._validate_int(profile_staleness_seconds, "profile_staleness_seconds", minimum=0, maximum=10**7)
        touches_7d = cls._validate_int(outbound_touches_7d, "outbound_touches_7d", minimum=0, maximum=1000)
        concession_usd = cls._validate_float(vip_churn_concession_usd, "vip_churn_concession_usd", minimum=0.0, maximum=10**7)

        if channel not in cls.SUPPORTED_CHANNELS:
            raise ValueError("activation_channel not supported")
        if supervisor_verified and (not supervisor_required):
            raise ValueError("retention_supervisor_verified requires retention_supervisor_required=True")
        if concession_usd > cls.MAX_AUTO_CONCESSION_USD and (not supervisor_required):
            raise ValueError("vip_churn_concession_usd above cap requires retention_supervisor_required=True")

        # F1
        if (not consent_granted) or suppressed or sensitive_inference:
            return Customer360Decision(
                http_status=403,
                action="BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE",
                reasons=("consent_or_sensitive_violation",),
                profile_id=pid,
                activation_channel=channel,
            )

        # F2
        if (staleness_sec > cls.MAX_PROFILE_STALENESS_SEC) or (not in_stock):
            return Customer360Decision(
                http_status=422,
                action="REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION",
                reasons=("freshness_or_inventory_violation",),
                profile_id=pid,
                activation_channel=channel,
            )

        # F3
        if (touches_7d >= cls.MAX_TOUCHES_7D) or ru_saturated:
            return Customer360Decision(
                http_status=429,
                action="THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU",
                reasons=("fatigue_or_partition_ru",),
                profile_id=pid,
                activation_channel=channel,
            )

        # F4
        if (concession_usd > cls.MAX_AUTO_CONCESSION_USD) or (supervisor_required and (not supervisor_verified)):
            return Customer360Decision(
                http_status=202,
                action="ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL",
                reasons=("retention_human_approval_required",),
                profile_id=pid,
                activation_channel=channel,
            )

        # F5
        return Customer360Decision(
            http_status=200,
            action="SERVE_GOVERNED_REALTIME_NEXT_BEST_ACTION",
            reasons=("all_controls_satisfied",),
            profile_id=pid,
            activation_channel=channel,
        )


def _base_kwargs() -> dict:
    return {
        "profile_id": "profile-1001",
        "tenant_id": "tenant-retail-global",
        "brand_id": "brand-a",
        "activation_channel": "IN_APP_CONCIERGE",
        "channel_consent_granted": True,
        "global_suppression_listed": False,
        "sensitive_trait_inference_detected": False,
        "profile_staleness_seconds": 30,
        "candidate_sku_in_stock": True,
        "outbound_touches_7d": 1,
        "cosmos_partition_ru_saturated": False,
        "vip_churn_concession_usd": 20.0,
        "retention_supervisor_required": False,
        "retention_supervisor_verified": False,
    }


def _assert_action(expected_status: int, expected_action: str, **overrides: object) -> None:
    payload = _base_kwargs()
    payload.update(overrides)
    decision = Customer360ConsentSuppressionGuard.evaluate_activation(**payload)
    assert decision.http_status == expected_status, decision
    assert decision.action == expected_action, decision


if __name__ == "__main__":
    # 200
    _assert_action(200, "SERVE_GOVERNED_REALTIME_NEXT_BEST_ACTION")

    # 202
    _assert_action(202, "ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL", vip_churn_concession_usd=120.0, retention_supervisor_required=True)
    _assert_action(202, "ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL", retention_supervisor_required=True, retention_supervisor_verified=False)

    # 429 sub-reasons
    _assert_action(429, "THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU", outbound_touches_7d=4)
    _assert_action(429, "THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU", cosmos_partition_ru_saturated=True)

    # 422 sub-reasons
    _assert_action(422, "REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION", profile_staleness_seconds=600)
    _assert_action(422, "REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION", candidate_sku_in_stock=False)

    # 403 sub-reasons
    _assert_action(403, "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE", channel_consent_granted=False)
    _assert_action(403, "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE", global_suppression_listed=True)
    _assert_action(403, "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE", sensitive_trait_inference_detected=True)

    # precedence: 403 beats 422/429/202
    _assert_action(
        403,
        "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE",
        channel_consent_granted=False,
        profile_staleness_seconds=999,
        outbound_touches_7d=9,
        vip_churn_concession_usd=500.0,
        retention_supervisor_required=True,
    )

    # bool-as-int/float ValueError
    try:
        Customer360ConsentSuppressionGuard.evaluate_activation(**{**_base_kwargs(), "outbound_touches_7d": True})
        raise AssertionError("expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        Customer360ConsentSuppressionGuard.evaluate_activation(**{**_base_kwargs(), "vip_churn_concession_usd": False})
        raise AssertionError("expected ValueError for bool-as-float")
    except ValueError:
        pass

    # NaN ValueError
    try:
        Customer360ConsentSuppressionGuard.evaluate_activation(**{**_base_kwargs(), "vip_churn_concession_usd": float("nan")})
        raise AssertionError("expected ValueError for NaN")
    except ValueError:
        pass

    # cross-field invariants
    try:
        Customer360ConsentSuppressionGuard.evaluate_activation(**{**_base_kwargs(), "retention_supervisor_required": False, "retention_supervisor_verified": True})
        raise AssertionError("expected ValueError for verified without required")
    except ValueError:
        pass

    try:
        Customer360ConsentSuppressionGuard.evaluate_activation(**{**_base_kwargs(), "vip_churn_concession_usd": 200.0, "retention_supervisor_required": False})
        raise AssertionError("expected ValueError for high concession without required")
    except ValueError:
        pass
```

## 10) Policy Baseline (JSON)

```json
{
  "policy_id": "customer360-consent-suppression-v1",
  "description": "Customer 360 personalization guardrail policy with consent suppression checks, freshness and inventory gates, frequency-cap control, and VIP retention human approval.",
  "constants": {
    "MAX_PROFILE_STALENESS_SEC": 300,
    "MAX_TOUCHES_7D": 4,
    "MAX_AUTO_CONCESSION_USD": 75.0,
    "supported_activation_channel": [
      "IN_APP_CONCIERGE",
      "WEB_CHECKOUT_AGENT",
      "CLIENTELING_TABLET",
      "OPTED_IN_CRM_MESSAGE"
    ]
  },
  "inputs": {
    "profile_id": "string",
    "tenant_id": "string",
    "brand_id": "string",
    "activation_channel": "string",
    "channel_consent_granted": "bool",
    "global_suppression_listed": "bool",
    "sensitive_trait_inference_detected": "bool",
    "profile_staleness_seconds": "int",
    "candidate_sku_in_stock": "bool",
    "outbound_touches_7d": "int",
    "cosmos_partition_ru_saturated": "bool",
    "vip_churn_concession_usd": "float",
    "retention_supervisor_required": "bool",
    "retention_supervisor_verified": "bool"
  },
  "flow": [
    {
      "step": "F1",
      "if": "(not channel_consent_granted) or global_suppression_listed or sensitive_trait_inference_detected",
      "then": {
        "http_status": 403,
        "action": "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE"
      }
    },
    {
      "step": "F2",
      "if": "(profile_staleness_seconds > MAX_PROFILE_STALENESS_SEC) or (not candidate_sku_in_stock)",
      "then": {
        "http_status": 422,
        "action": "REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION"
      }
    },
    {
      "step": "F3",
      "if": "(outbound_touches_7d >= MAX_TOUCHES_7D) or cosmos_partition_ru_saturated",
      "then": {
        "http_status": 429,
        "action": "THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU"
      }
    },
    {
      "step": "F4",
      "if": "(vip_churn_concession_usd > MAX_AUTO_CONCESSION_USD) or (retention_supervisor_required and not retention_supervisor_verified)",
      "then": {
        "http_status": 202,
        "action": "ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL"
      }
    },
    {
      "step": "F5",
      "if": "otherwise",
      "then": {
        "http_status": 200,
        "action": "SERVE_GOVERNED_REALTIME_NEXT_BEST_ACTION"
      }
    }
  ]
}
```

## 11) Observability and Audit Correlation (KQL)

```kql
let Decisions = datatable(
    JoinProfileId:string,
    JoinTenantId:string,
    DecisionTs:datetime,
    HttpStatus:int,
    Action:string,
    Reasons:string
)
[
    "profile-1001", "tenant-retail-global", now(-20m), 200, "SERVE_GOVERNED_REALTIME_NEXT_BEST_ACTION", "all_controls_satisfied",
    "profile-1002", "tenant-retail-global", now(-18m), 403, "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE", "consent_or_sensitive_violation",
    "profile-1003", "tenant-retail-global", now(-16m), 422, "REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION", "freshness_or_inventory_violation",
    "profile-1004", "tenant-retail-global", now(-14m), 429, "THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU", "fatigue_or_partition_ru",
    "profile-1005", "tenant-retail-global", now(-12m), 202, "ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL", "retention_human_approval_required"
];
let Signals = datatable(
    JoinProfileId:string,
    JoinTenantId:string,
    ActivationChannel:string,
    ChannelConsentGranted:bool,
    GlobalSuppressionListed:bool,
    SensitiveTraitInferenceDetected:bool,
    ProfileStalenessSeconds:int,
    CandidateSkuInStock:bool,
    OutboundTouches7d:int,
    CosmosPartitionRuSaturated:bool,
    VipChurnConcessionUsd:real,
    RetentionSupervisorRequired:bool,
    RetentionSupervisorVerified:bool
)
[
    "profile-1001", "tenant-retail-global", "IN_APP_CONCIERGE", true, false, false, 30, true, 1, false, 20.0, false, false,
    "profile-1002", "tenant-retail-global", "OPTED_IN_CRM_MESSAGE", false, false, false, 40, true, 1, false, 15.0, false, false,
    "profile-1003", "tenant-retail-global", "WEB_CHECKOUT_AGENT", true, false, false, 600, true, 2, false, 10.0, false, false,
    "profile-1004", "tenant-retail-global", "CLIENTELING_TABLET", true, false, false, 35, true, 5, true, 25.0, false, false,
    "profile-1005", "tenant-retail-global", "IN_APP_CONCIERGE", true, false, false, 25, true, 1, false, 120.0, true, false
];
Decisions
| join kind=fullouter Signals on JoinProfileId, JoinTenantId
| extend ProfileId = coalesce(JoinProfileId, JoinProfileId1)
| extend TenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend Decision = coalesce(Action, "MISSING_DECISION")
| extend StatusCode = coalesce(HttpStatus, -1)
| extend Channel = coalesce(ActivationChannel, "UNKNOWN")
| project-away JoinProfileId1, JoinTenantId1
| order by DecisionTs desc nulls last
| summarize
    TotalProfiles = count(),
    Blocked403 = countif(StatusCode == 403),
    Rejected422 = countif(StatusCode == 422),
    Throttled429 = countif(StatusCode == 429),
    Escalated202 = countif(StatusCode == 202),
    Executed200 = countif(StatusCode == 200),
    AvgConcession = avg(VipChurnConcessionUsd),
    PartitionPressureRate = 100.0 * countif(CosmosPartitionRuSaturated) / countif(isnotnull(CosmosPartitionRuSaturated))
  by TenantId, Channel
| order by TenantId asc, Channel asc
```

## 12) End-to-End Architecture Diagram (Mermaid)

```mermaid
flowchart TD
    A[Customer Events Mobile Web Store CRM] --> B[Fabric OneLake Zero-Copy Shortcuts]
    B --> C[Cosmos DB DiskANN Operational Profile]
    C --> D[Consent and Suppression Guard]
    D --> E[Foundry Agent Service]
    E --> F[AI Search Catalog Hybrid RAG]
    E --> G[Inventory and Pricing MCP Tools]
    E --> H[Frequency Cap and Fatigue Gate]
    H --> I[Channel Activation Router]
    I --> J[In-App Web Tablet CRM Channels]
    E --> K[VIP Retention Human Approval Queue]
    E --> L[Audit and FinOps Ledger]
```

## 13) Decision Guard Chain (Mermaid)

```mermaid
flowchart TD
    S[Start Evaluate Personalization Activation] --> F1{F1 Consent Suppression Sensitive Inference}
    F1 -- Fail --> A403[403 BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE]
    F1 -- Pass --> F2{F2 Freshness and Inventory Gate}
    F2 -- Fail --> A422[422 REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION]
    F2 -- Pass --> F3{F3 Fatigue Cap and Partition RU}
    F3 -- Fail --> A429[429 THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU]
    F3 -- Pass --> F4{F4 VIP Concession Human Approval}
    F4 -- Escalate --> A202[202 ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL]
    F4 -- Pass --> A200[200 SERVE_GOVERNED_REALTIME_NEXT_BEST_ACTION]
```

## 14) Weekly Governance Feedback Loop (Mermaid)

```mermaid
flowchart LR
    P1[Weekly Consent and Suppression Audit]
    P2[Shadow Replay and Freshness Drift Detection]
    P3[Frequency Cap and RU Threshold Recalibration]
    P4[Cost and Conversion Trade-off Review]
    P5[Inventory Recommendation Integrity Audit]
    P6[Release Gate Approval]
    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P1
```

## 15) Enterprise Operating Model and Ownership

Use a four-party governance model across data platform, personalization strategy, compliance and risk, and growth operations. Data platform teams own OneLake/Cosmos/AI Search reliability and latency targets; strategy teams own NBA policy, fatigue controls, and inventory thresholds; compliance teams own consent governance and sensitive-inference suppression; growth operations own activation performance and customer-experience outcomes.

Operate with three linked ledgers: policy-version ledger, decision-event ledger, and financial-impact ledger. When these ledgers are correlated, personalization quality can be managed as a conversion-experience-compliance operating system rather than a single-metric campaign engine.

Run a weekly governance review on `403/422/429/202` ratios to determine whether policy is over-restrictive (growth drag) or under-restrictive (risk leakage). This review cadence is the practical control loop that stabilizes scaled personalization systems.

## 16) Three-Year TCO Ledger and Inflection Analysis

### 16.1 Cost Breakdown and Validation Table

| Pattern | Platform & Runtime | Operations & Support | Risk & Compliance | Rework & Incident | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A | `$1.080M` | `$0.890M` | `$0.520M` | `$0.210M` | `$2.700M (1.00x)` |
| B | `$1.240M` | `$1.180M` | `$0.491M` | `$0.410M` | `$3.321M (1.23x)` |
| C | `$0.880M` | `$1.620M` | `$0.463M` | `$0.790M` | `$3.753M (1.39x)` |
| D | `$0.720M` | `$1.980M` | `$0.378M` | `$1.350M` | `$4.428M (1.64x)` |

### 16.2 Scale Inflection and Selection Logic

At `45M` active profiles and `180M` monthly interactions, data duplication, consent synchronization, and cross-channel activation overhead become the dominant cost inflection points. Pattern B tends to accumulate high data-service and duplicated-data costs, while Pattern C accumulates multi-plane synchronization and operational coordination overhead.

Pattern A keeps costs stable by combining zero-copy lakehouse sharing, sub-second operational state, and centralized policy gates for consent, inventory, and fatigue. Pattern D may look inexpensive early but externalizes costs into complaints, penalties, and remediation rework once personalization volume scales.

Map cost volatility directly to guard nodes (F1 consent/suppression, F2 freshness/inventory, F3 fatigue/RU, F4 human approval). This node-level attribution prevents broad trial-and-error tuning and supports evidence-prioritized optimization.

## 17) Five-Step Rollout Guide

1. Standardize Customer 360 identity keys and consent fields across OneLake and operational state.  
2. Deploy F1-F5 guard chain with consent suppression, freshness, and inventory as first-priority gates.  
3. Integrate Cosmos operational state with AI Search catalog retrieval for low-latency activation loops.  
4. Establish weekly fatigue reviews and monthly compliance reviews to recalibrate thresholds continuously.  
5. Run shadow drills and sample audits for VIP retention and high-risk recommendation paths.

## 18) Good Fit / Not for / RAG Readiness Checklist

**Good fit**: multi-brand retail and loyalty organizations running high-frequency cross-channel personalization with strict consent governance, inventory sensitivity, and VIP retention approval controls.  
**Not for**: low-frequency static campaigns without real-time inventory coupling, personalization feedback loops, or strong compliance requirements.  
**RAG readiness checklist**: versioned customer-profile schema, real-time consent and suppression labels, queryable catalog and inventory sources, replayable channel activation logs, and approved policy-change workflows.
