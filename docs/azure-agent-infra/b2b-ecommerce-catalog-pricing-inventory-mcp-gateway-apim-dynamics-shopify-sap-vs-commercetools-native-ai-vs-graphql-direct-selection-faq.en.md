# B2B eCommerce Catalog Pricing Inventory MCP Gateway Selection FAQ

## 1) Executive summary

This guide covers global B2B guided-buying architecture with `14,000` distributor accounts, `480,000` SKUs, contract-tier pricing and rebates in SAP S/4HANA / Dynamics 365, and composable storefront checkout on Shopify Plus.

Recommended Pattern A is claim-bound APIM MCP gateway plus deterministic live ERP pricing/ATP and quote-lock controls. Three-year TCO is **`$0.810M + $0.670M + $0.420M + $0.200M = $2.100M (1.00x)`**, versus Pattern B **`$2.772M (1.32x)`**, Pattern C **`$3.087M (1.47x)`**, and Pattern D **`$3.570M (1.70x)`**.

Key finding: scalable B2B conversational quoting requires identity-bound policy enforcement, live ATP validation, margin-floor governance, and auditable escalation controls.

## 2) Scenario and boundary conditions

B2B quote flows combine account-specific pricing, rebate logic, payment terms, and multi-DC inventory commitments. Without a deterministic control layer, direct LLM tool execution can trigger authorization drift, stale commitments, or backend saturation.

High-volume BOM quoting amplifies these risks: cross-account leakage, stale inventory commitments, or below-floor deals can quickly become margin and trust incidents.

Authoritative sources are distributed across systems: storefront UX, ERP pricing, ATP services, and approval workflows. Architecture must enforce source-of-truth boundaries before any quote is committed.

This guide therefore emphasizes gateway-first controls and policy-first execution paths over direct model-driven mutation routes.

## 3) Four enterprise architecture patterns

### 3.1 Pattern A (recommended): claim-bound APIM MCP gateway with deterministic ERP contract pricing and live ATP

APIM MCP enforces Entra B2B claim binding, bulk-BOM protection, idempotency, and full audit trails; quote outputs are committed only after authoritative pricing and ATP checks.

### 3.2 Pattern B: composable commerce suite native AI (commercetools / Salesforce B2B)

Strong storefront acceleration with mature SaaS tooling, but deep ERP authority integration still requires substantial custom governance glue.

### 3.3 Pattern C: direct storefront/admin GraphQL BFF exposure to agent

Fast initial integration, but fragmented policy controls and high risk of backend call storms under large BOM loads.

### 3.4 Pattern D (anti-pattern): cached vector-index price/stock lookup with unverified auto-checkout

Snapshot-based quoting without live authority checks increases oversell, leakage, and dispute risk under real business volatility.

## 4) End-to-end reference architecture layers

Suggested six-layer decomposition:
1. interaction and orchestration layer;
2. APIM MCP policy and protection layer;
3. authoritative contract-pricing layer;
4. live ATP reservation layer;
5. approval and governance layer;
6. operating and financial feedback layer.

Standardize `quote_id + account_id + policy_version` for deterministic replay and evidence-grade auditability.

Enforce rate controls and idempotency at the gateway boundary, not in dispersed client adapters.

Treat business correctness and system availability as co-equal production objectives.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A: Claim-Bound APIM MCP + Live ERP Price/ATP | Pattern B: Native AI Commerce Suite | Pattern C: Direct GraphQL/BFF Exposure | Pattern D: Cached Vector Price/Stock |
|---|---|---|---|---|
| 1) Cross-account price isolation | High | Medium-high | Medium | Low |
| 2) Real-time ATP trust level | High | Medium-high | Medium | Low |
| 3) Margin-floor governance | High | Medium | Low | Low |
| 4) Bulk-BOM peak resilience | High | Medium | Low | Medium |
| 5) Authoritative traceability | High | Medium-high | Medium | Low |
| 6) Connector openness | High | Medium | Medium-high | Medium |
| 7) Gateway policy consistency | High | Medium | Low | Low |
| 8) Audit and dispute evidence | High | Medium-high | Medium | Low |
| 9) Day-2 operations load | `1.55 FTE` | `1.75 FTE` | `2.20 FTE` | `2.35 FTE` |
| 10) Margin leakage and dispute tail risk | Low | Medium | Medium-high | Very high |
| 11) Oversell and fulfillment risk | Low | Medium | Medium-high | High |
| 12) 3-Year TCO | `$0.810M + $0.670M + $0.420M + $0.200M = $2.100M (1.00x)` | `$0.880M + $0.580M + $1.070M + $0.242M = $2.772M (1.32x)` | `$0.760M + $1.120M + $0.410M + $0.797M = $3.087M (1.47x)` | `$0.540M + $0.860M + $0.370M + $1.800M = $3.570M (1.70x)` |

## 6) Recommendation and anti-pattern warnings

Recommendations:
- enforce claim-bound tenant isolation and authoritative price source checks;
- require live ATP freshness and deterministic reservation verification;
- throttle large BOM requests under backend stress;
- escalate below-floor discount overrides to Deal-Desk HITL.

Anti-patterns:
- vector-snapshot quoting without live authority checks;
- direct high-privilege calls bypassing gateway policy chains;
- unmanaged BOM fan-out to ERP pricing services;
- manual, non-systematic exception approvals.

## 7) Delivery blueprint (Day 0 / Day 1 / Day 2)

**Day 0**: freeze identity, pricing authority, ATP freshness, and approval boundaries.  
**Day 1**: activate APIM MCP policy chain, live ERP checks, and quote-lock tokens.  
**Day 2**: run weekly dispute replay, monthly threshold tuning, and quarterly TCO calibration.

Build a dispute-evidence loop that binds each incident to claims, policy version, authority timestamps, and approval traces.

For multi-region rollout, use policy templates with regional extension points for tax, logistics, and inventory nuances.

## 8) Architect decision FAQ (Q1-Q6)

Q1: Why claim binding first? Account-tier pricing is a confidential asset boundary.  
Q2: Why ATP freshness hard limits? Stale commitments drive oversell and penalty exposure.  
Q3: Why gateway BOM throttling? Backend call amplification is predictable and preventable.  
Q4: Why systematic discount approval? Margin-floor breaches compound silently at scale.  
Q5: How to balance speed and control? Automate low-risk paths, escalate high-impact exceptions.  
Q6: How to measure success? Track disputes, leakage, oversell, and conversion quality together.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class B2bCommercePricingInventoryDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    quote_id: str
    account_id: str


class B2bCommercePricingInventoryMcpGuard:
    MAX_ATP_STALENESS_SECONDS = 30
    MIN_MARGIN_PCT = 8.0
    MAX_BOM_LINE_ITEMS = 250
    MAX_ERP_BACKEND_UTILIZATION_PCT = 82.0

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
    def evaluate_quote(
        cls,
        *,
        quote_id: object,
        account_id: object,
        entra_b2b_account_claim_bound: object,
        cross_distributor_price_book_access_detected: object,
        vector_only_unverified_price_source_used: object,
        live_erp_atp_reservation_verified: object,
        atp_staleness_seconds: object,
        custom_discount_override_requested: object,
        gross_margin_after_rebate_pct: object,
        requested_bom_line_items: object,
        erp_pricing_backend_utilization_pct: object,
        deal_desk_floor_override_approved: object,
    ) -> B2bCommercePricingInventoryDecision:
        qid = cls._validate_non_empty_str(quote_id, "quote_id")
        aid = cls._validate_non_empty_str(account_id, "account_id")

        claim_bound = cls._validate_bool(entra_b2b_account_claim_bound, "entra_b2b_account_claim_bound")
        cross_pricebook = cls._validate_bool(
            cross_distributor_price_book_access_detected, "cross_distributor_price_book_access_detected"
        )
        vector_only = cls._validate_bool(
            vector_only_unverified_price_source_used, "vector_only_unverified_price_source_used"
        )
        live_atp = cls._validate_bool(live_erp_atp_reservation_verified, "live_erp_atp_reservation_verified")
        discount_override = cls._validate_bool(
            custom_discount_override_requested, "custom_discount_override_requested"
        )
        deal_desk_approved = cls._validate_bool(
            deal_desk_floor_override_approved, "deal_desk_floor_override_approved"
        )

        atp_staleness = cls._validate_int(
            atp_staleness_seconds, "atp_staleness_seconds", minimum=0, maximum=86400
        )
        requested_lines = cls._validate_int(
            requested_bom_line_items, "requested_bom_line_items", minimum=1, maximum=5000
        )
        margin_pct = cls._validate_float(
            gross_margin_after_rebate_pct, "gross_margin_after_rebate_pct", minimum=-100.0, maximum=100.0
        )
        backend_util = cls._validate_float(
            erp_pricing_backend_utilization_pct,
            "erp_pricing_backend_utilization_pct",
            minimum=0.0,
            maximum=100.0,
        )

        if deal_desk_approved and (not discount_override):
            raise ValueError(
                "deal_desk_floor_override_approved=True requires custom_discount_override_requested=True"
            )

        # F1
        if (not claim_bound) or cross_pricebook or vector_only:
            return B2bCommercePricingInventoryDecision(
                http_status=403,
                action="BLOCK_CROSS_ACCOUNT_PRICE_BOOK_LEAK_OR_UNVERIFIED_VECTOR_PRICE",
                reasons=("identity_or_price_source_violation",),
                quote_id=qid,
                account_id=aid,
            )

        # F2
        if (not live_atp) or (atp_staleness > cls.MAX_ATP_STALENESS_SECONDS) or (
            (not discount_override) and (margin_pct < cls.MIN_MARGIN_PCT)
        ):
            return B2bCommercePricingInventoryDecision(
                http_status=422,
                action="REJECT_STALE_OR_INSUFFICIENT_LIVE_ATP_OR_MARGIN_FLOOR_BREACH",
                reasons=("atp_or_margin_guard_failed",),
                quote_id=qid,
                account_id=aid,
            )

        # F3
        if (requested_lines > cls.MAX_BOM_LINE_ITEMS) and (
            backend_util > cls.MAX_ERP_BACKEND_UTILIZATION_PCT
        ):
            return B2bCommercePricingInventoryDecision(
                http_status=429,
                action="THROTTLE_BULK_BOM_ERP_PRICING_BACKEND_SATURATION",
                reasons=("erp_capacity_guard_triggered",),
                quote_id=qid,
                account_id=aid,
            )

        # F4
        if discount_override and (not deal_desk_approved):
            return B2bCommercePricingInventoryDecision(
                http_status=202,
                action="ESCALATE_BELOW_FLOOR_CONTRACT_DISCOUNT_DEAL_DESK_HITL",
                reasons=("deal_desk_human_approval_required",),
                quote_id=qid,
                account_id=aid,
            )

        # F5
        return B2bCommercePricingInventoryDecision(
            http_status=200,
            action="COMMIT_GOVERNED_B2B_CONTRACT_QUOTE_AND_ATP_RESERVATION",
            reasons=("all_controls_satisfied",),
            quote_id=qid,
            account_id=aid,
        )


if __name__ == "__main__":
    base = dict(
        quote_id="Q-200",
        account_id="DIST-NA-1407",
        entra_b2b_account_claim_bound=True,
        cross_distributor_price_book_access_detected=False,
        vector_only_unverified_price_source_used=False,
        live_erp_atp_reservation_verified=True,
        atp_staleness_seconds=7,
        custom_discount_override_requested=False,
        gross_margin_after_rebate_pct=13.2,
        requested_bom_line_items=42,
        erp_pricing_backend_utilization_pct=54.0,
        deal_desk_floor_override_approved=False,
    )

    ok = B2bCommercePricingInventoryMcpGuard.evaluate_quote(**base)
    assert ok.http_status == 200 and ok.action == "COMMIT_GOVERNED_B2B_CONTRACT_QUOTE_AND_ATP_RESERVATION"

    f4 = B2bCommercePricingInventoryMcpGuard.evaluate_quote(
        **{**base, "quote_id": "Q-202", "custom_discount_override_requested": True}
    )
    assert f4.http_status == 202

    f3 = B2bCommercePricingInventoryMcpGuard.evaluate_quote(
        **{
            **base,
            "quote_id": "Q-429",
            "requested_bom_line_items": 340,
            "erp_pricing_backend_utilization_pct": 90.0,
        }
    )
    assert f3.http_status == 429

    f2 = B2bCommercePricingInventoryMcpGuard.evaluate_quote(
        **{**base, "quote_id": "Q-422", "atp_staleness_seconds": 44}
    )
    assert f2.http_status == 422

    f1 = B2bCommercePricingInventoryMcpGuard.evaluate_quote(
        **{**base, "quote_id": "Q-403", "vector_only_unverified_price_source_used": True}
    )
    assert f1.http_status == 403

    precedence = B2bCommercePricingInventoryMcpGuard.evaluate_quote(
        **{
            **base,
            "quote_id": "Q-PREC",
            "entra_b2b_account_claim_bound": False,
            "atp_staleness_seconds": 120,
            "requested_bom_line_items": 900,
            "erp_pricing_backend_utilization_pct": 98.0,
            "custom_discount_override_requested": True,
            "deal_desk_floor_override_approved": False,
        }
    )
    assert precedence.http_status == 403

    try:
        B2bCommercePricingInventoryMcpGuard.evaluate_quote(
            **{**base, "quote_id": "Q-ERR-BOOL-INT", "requested_bom_line_items": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        B2bCommercePricingInventoryMcpGuard.evaluate_quote(
            **{**base, "quote_id": "Q-ERR-BOOL-FLOAT", "gross_margin_after_rebate_pct": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        B2bCommercePricingInventoryMcpGuard.evaluate_quote(
            **{**base, "quote_id": "Q-ERR-NAN", "erp_pricing_backend_utilization_pct": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        B2bCommercePricingInventoryMcpGuard.evaluate_quote(
            **{
                **base,
                "quote_id": "Q-ERR-INVAR",
                "custom_discount_override_requested": False,
                "deal_desk_floor_override_approved": True,
            }
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("B2bCommercePricingInventoryMcpGuard: all assertions passed.")

```

## 10) Policy baseline (JSON)

```json
{
  "policy_id": "b2b-commerce-pricing-inventory-mcp-v1",
  "description": "Deterministic policy chain for B2B contract pricing and live ATP reservations behind APIM MCP gateway",
  "constants": {
    "MAX_ATP_STALENESS_SECONDS": 30,
    "MIN_MARGIN_PCT": 8.0,
    "MAX_BOM_LINE_ITEMS": 250,
    "MAX_ERP_BACKEND_UTILIZATION_PCT": 82.0,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "quote_id": "string/non-empty",
    "account_id": "string/non-empty",
    "entra_b2b_account_claim_bound": "bool",
    "cross_distributor_price_book_access_detected": "bool",
    "vector_only_unverified_price_source_used": "bool",
    "live_erp_atp_reservation_verified": "bool",
    "atp_staleness_seconds": "int/0..86400",
    "custom_discount_override_requested": "bool",
    "gross_margin_after_rebate_pct": "float/finite/-100..100",
    "requested_bom_line_items": "int/1..5000",
    "erp_pricing_backend_utilization_pct": "float/finite/0..100",
    "deal_desk_floor_override_approved": "bool"
  },
  "cross_field_invariants": [
    "deal_desk_floor_override_approved => custom_discount_override_requested"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_CROSS_ACCOUNT_PRICE_BOOK_LEAK_OR_UNVERIFIED_VECTOR_PRICE",
      "when": [
        "!entra_b2b_account_claim_bound",
        "cross_distributor_price_book_access_detected",
        "vector_only_unverified_price_source_used"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_STALE_OR_INSUFFICIENT_LIVE_ATP_OR_MARGIN_FLOOR_BREACH",
      "when": [
        "!live_erp_atp_reservation_verified",
        "atp_staleness_seconds > MAX_ATP_STALENESS_SECONDS",
        "!custom_discount_override_requested && gross_margin_after_rebate_pct < MIN_MARGIN_PCT"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_BULK_BOM_ERP_PRICING_BACKEND_SATURATION",
      "when": [
        "requested_bom_line_items > MAX_BOM_LINE_ITEMS && erp_pricing_backend_utilization_pct > MAX_ERP_BACKEND_UTILIZATION_PCT"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_BELOW_FLOOR_CONTRACT_DISCOUNT_DEAL_DESK_HITL",
      "when": [
        "custom_discount_override_requested && !deal_desk_floor_override_approved"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "COMMIT_GOVERNED_B2B_CONTRACT_QUOTE_AND_ATP_RESERVATION",
      "when": [
        "all_controls_satisfied"
      ]
    }
  ]
}
```

## 11) Observability and audit correlation (KQL)

```kql
let Horizon = 14d;
let Gateway = B2bMcpQuoteGatewayAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinQuoteId=tostring(QuoteId_g), JoinAccountId=tostring(AccountId_g),
          ClaimBound=tobool(EntraB2bAccountClaimBound_b),
          CrossAccountLeak=tobool(CrossDistributorPriceBookAccessDetected_b),
          VectorOnlyPrice=tobool(VectorOnlyUnverifiedPriceSourceUsed_b),
          MarginPct=todouble(GrossMarginAfterRebatePct_d),
          BomLines=toint(RequestedBomLineItems_d),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d);
let ErpAtp = ErpAtpReservationTelemetry_CL
| where TimeGenerated >= ago(Horizon)
| project JoinQuoteId=tostring(QuoteId_g), JoinAccountId=tostring(AccountId_g),
          LiveAtp=tobool(LiveErpAtpReservationVerified_b),
          AtpStalenessSeconds=toint(AtpStalenessSeconds_d),
          ErpUtilizationPct=todouble(ErpPricingBackendUtilizationPct_d),
          DealDeskApproved=tobool(DealDeskFloorOverrideApproved_b),
          QueueLatencyMs=toint(QueueLatencyMs_d);
Gateway
| join kind=leftouter ErpAtp on JoinQuoteId, JoinAccountId
| project-away JoinQuoteId1, JoinAccountId1
| extend LiveAtp = coalesce(LiveAtp, false),
         AtpStalenessSeconds = coalesce(AtpStalenessSeconds, -1),
         ErpUtilizationPct = coalesce(ErpUtilizationPct, 0.0),
         DealDeskApproved = coalesce(DealDeskApproved, false),
         QueueLatencyMs = coalesce(QueueLatencyMs, 0)
| summarize
    Quotes=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Committed200=countif(HttpStatus == 200),
    AvgAtpStalenessSeconds=avg(AtpStalenessSeconds),
    AvgErpUtilizationPct=avg(ErpUtilizationPct),
    AvgQueueLatencyMs=avg(QueueLatencyMs)
  by JoinAccountId
| order by Quotes desc, AvgQueueLatencyMs desc
```

## 12) Request flow topology (Mermaid)

```mermaid
flowchart LR
    Buyer[B2B Buyer Request]
    Agent[Foundry Agent Service]
    APIM[APIM MCP Gateway]
    ERP[SAP/Dynamics Contract Pricing + ATP]
    QuoteLock[Idempotent Quote-Lock Token]
    DealDesk[Deal-Desk HITL]
    Checkout[Shopify Plus Checkout]

    Buyer --> Agent --> APIM --> ERP --> QuoteLock --> Checkout
    QuoteLock --> DealDesk --> Checkout

```

## 13) Policy state machine (Mermaid)

```mermaid
flowchart TD
    F1[F1 403 Identity/Price Source Block]
    F2[F2 422 ATP or Margin Reject]
    F3[F3 429 Backend Saturation Throttle]
    F4[F4 202 Deal-Desk Escalation]
    F5[F5 200 Commit Quote + ATP]

    Start([Quote Request]) --> F1 -->|pass| F2 -->|pass| F3 -->|pass| F4 -->|pass| F5

```

## 14) Operating-finance loop (Mermaid)

```mermaid
flowchart LR
    GatewayAudit[Quote Gateway Audit]
    ErpTelemetry[ERP ATP Telemetry]
    KqlJoin[KQL Join + Coalesce]
    MarginKpi[Margin + ATP KPI]
    Finops[Dispute & Leakage Reserve]

    GatewayAudit --> KqlJoin
    ErpTelemetry --> KqlJoin
    KqlJoin --> MarginKpi --> Finops

```

## 15) Business fit boundaries

Fit guidance:
- high-SKU, high-account B2B environments with strict contract controls;
- organizations needing both quoting efficiency and governance evidence;
- teams operating under dispute, margin, and fulfillment accountability.

Non-fit warning:
- missing authoritative pricing/inventory data governance;
- unclear approval ownership and escalation accountability;
- no structured incident replay discipline.

## 16) Three-year TCO and financial attribution

### 16.1 Four-pattern cost decomposition (USD millions)

| Pattern | APIM MCP Gateway & Agent Runtime | Commerce ERP/ATP Connector Engineering | Identity, Price-Book Governance & SaaS Licensing | Margin Leakage, Stockout Penalty & Dispute Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.810M | $0.670M | $0.420M | $0.200M | **$2.100M (1.00x)** |
| Pattern B | $0.880M | $0.580M | $1.070M | $0.242M | **$2.772M (1.32x)** |
| Pattern C | $0.760M | $1.120M | $0.410M | $0.797M | **$3.087M (1.47x)** |
| Pattern D | $0.540M | $0.860M | $0.370M | $1.800M | **$3.570M (1.70x)** |

### 16.2 Cost-structure interpretation and ROI watchpoints

Pattern A gains are dominated by lower leakage/dispute reserves rather than raw runtime savings.

ROI should be tracked across three curves together: quote velocity, dispute/oversell reduction, and margin stability.

## 17) Implementation path and governance checklist

Recommended five steps:
1. boundary definition;
2. gateway chain activation;
3. authoritative ERP/ATP integration;
4. replay-driven operating calibration;
5. quarterly finance-governance alignment.

Checklist minimum: claim checks, rate controls, idempotency keys, approval paths, evidence retention, regional templates, and rollback plans.

## 18) Final take: Good fit / Not for / readiness

Pattern A is the strongest option when conversational quoting scale must coexist with contract confidentiality, ATP certainty, and margin governance.

If identity governance, authoritative data paths, and approval accountability are not mature yet, complete those foundations before broad autonomous execution rollout.
