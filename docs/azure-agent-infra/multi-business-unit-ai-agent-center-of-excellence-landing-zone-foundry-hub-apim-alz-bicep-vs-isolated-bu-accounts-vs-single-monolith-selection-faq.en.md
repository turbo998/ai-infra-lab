# Multi-Business-Unit AI Agent CoE Landing-Zone Selection FAQ

## 1) Executive summary

This guide targets a federated enterprise platform scenario with `14` autonomous business units onboarding `120+` production agents across `6` Azure regions. The objective is not only to host models, but to establish a repeatable CoE operating model with deterministic governance, chargeback clarity, and hard isolation boundaries that prevent cross-BU data bleed.

Recommended Pattern A: `Azure Landing Zones Hub-and-Spoke + Central APIM AI Gateway + Shared PTU Pool + Federated BU Foundry Projects + GitHub/Bicep Golden Templates`, with a three-year TCO of **`$0.820M + $0.690M + $0.420M + $0.170M = $2.100M (1.00x)`**.  
Comparator totals: Pattern B **`$2.583M (1.23x)`**, Pattern C **`$2.919M (1.39x)`**, Pattern D **`$3.486M (1.66x)`**. The material difference comes from governance automation and isolation quality, not from first-year procurement line items alone.

Key finding: at multi-BU scale, missing central gateway controls and template gates creates compounding risk in auditability, capacity fairness, and financial reconciliation.

## 2) Scenario and boundary conditions

At federated enterprise scale, four fractures are common:  
- **Governance fracture**: each BU defines controls and tooling independently, breaking enterprise visibility;  
- **Isolation fracture**: inconsistent identity/network/data boundaries create hidden trust paths;  
- **Capacity fracture**: shared PTU contention without quota and spillover controls degrades critical workloads;  
- **Finance fracture**: inconsistent cost tags and allocation rules prevent credible chargeback.

The platform must balance BU autonomy with enterprise guardrails: central hard boundaries plus BU self-service inside those boundaries.

Tier-1 external-facing agents require stricter release posture than internal tools. The review requirement must be encoded in the release state machine, not left as a manual convention.

Operationally, the CoE needs recurring mechanisms for template upgrades, policy drift handling, and exception workflows. Without systemized loops, governance debt grows faster than business value.

## 3) Four enterprise architecture patterns

### 3.1 Pattern A (recommended): ALZ Hub-and-Spoke + Central APIM AI Gateway + Shared PTU Pool + Federated BU Foundry projects

This pattern combines unified control-plane governance with strict data-plane BU isolation. The Hub centralizes gateway, policy, template, audit, and capacity controls, while each BU operates independently within governed Spokes.

### 3.2 Pattern B: Siloed per-BU subscriptions with independent vendor stacks

This model appears flexible early on but creates long-run fragmentation in policy versions, observability semantics, and audit evidence quality.

### 3.3 Pattern C: Single shared monolith workspace without BU network/RBAC isolation

This model optimizes for initial simplicity but degrades rapidly under multi-BU concurrency: conflicts, noisy-neighbor contention, and unclear accountability become systemic.

### 3.4 Pattern D (anti-pattern): Closed single-vendor proprietary agent PaaS lock-in across all BUs

This model can accelerate initial rollout, but usually weakens negotiation leverage, architecture optionality, and long-term governance transparency.

## 4) End-to-end reference architecture layers

Use a six-layer decomposition:
1. **Ingress and gateway layer**: mandatory central APIM AI Gateway for auth, routing, quota, and audit entry;
2. **Platform control layer**: CoE-managed ALZ baseline, AVM/Bicep golden templates, and policy lifecycle;
3. **Capacity coordination layer**: shared PTU pool with BU quota and spillover budget gates;
4. **BU execution layer**: isolated Spoke Foundry projects and BU delivery pipelines;
5. **Governance and finance layer**: policy compliance, chargeback, exception handling, and accountability records;
6. **Operating feedback layer**: weekly intake replay, monthly capacity rebalance, quarterly architecture review.

Standardize `request_id + bu_id + policy_version` across all records to guarantee deterministic replay.

Model template-compliance signals and runtime-capacity signals separately: one controls admission, the other controls scaling.

Package private networking, endpoint policies, DNS boundaries, and region topology as one governed release unit to keep self-service safe at scale.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A: ALZ Hub-Spoke + Central Gateway + Shared PTU | Pattern B: Siloed Per-BU Subscriptions & Vendor Stacks | Pattern C: Single Monolith Workspace without BU Isolation | Pattern D: Closed Single-Vendor Agent PaaS Lock-In |
|---|---|---|---|---|
| 1) Isolation boundary integrity | High | Medium | Low | Medium-low |
| 2) Unified gateway governance | High | Medium-low | Low | Medium |
| 3) Template compliance repeatability | High | Medium | Low | Low |
| 4) PTU sharing fairness | High | Medium-low | Low | Medium |
| 5) Cross-BU accountability traceability | High | Medium | Low | Low |
| 6) Tier-1 external release auditability | High | Medium | Low | Low |
| 7) Scale-out and spillover control | High | Medium | Medium-low | Low |
| 8) Policy drift observability | High | Medium | Low | Low |
| 9) Day-2 operations load | `1.50 FTE` | `1.95 FTE` | `2.20 FTE` | `2.45 FTE` |
| 10) Governance conflict risk | Low | Medium-high | High | High |
| 11) Budget misallocation risk | Low | Medium-high | High | Very high |
| 12) 3-Year TCO | `$0.820M + $0.690M + $0.420M + $0.170M = $2.100M (1.00x)` | `$1.000M + $0.860M + $0.413M + $0.310M = $2.583M (1.23x)` | `$0.770M + $1.130M + $0.399M + $0.620M = $2.919M (1.39x)` | `$0.640M + $1.350M + $0.316M + $1.180M = $3.486M (1.66x)` |

Interpretation: Pattern A minimizes enterprise-scale tail risk by combining automation, isolation, and chargeback transparency.

## 6) Recommendation and anti-pattern warnings

Recommendations:
- Make central gateway routing non-optional for all BU onboarding requests;
- Require golden-template and cost-tag compliance before provisioning;
- Encode PTU quota and spillover gates as deterministic controls;
- Require ARB security signoff for external tier-1 agent releases.

Anti-patterns:
- Independent BU gateways with fragmented identity paths;
- One shared production workspace for all BUs;
- Post-hoc manual financial reconciliation for missing tags;
- Capacity conflicts solved by ad-hoc human escalation;
- Tier-1 releases treated as ordinary low-impact changes.

## 7) Delivery blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (baseline definition)**: freeze ALZ controls, gateway policy, template versioning, tag dictionary, and onboarding SLA.  
**Day 1 (federated self-service)**: launch intake workflow, template validation, PTU quota controls, and spillover budget gates.  
**Day 2 (operating model)**: weekly intake replay, monthly capacity rebalance, quarterly governance calibration.

Use a recurring replay drill from request intake to final provisioning evidence. Any non-replayable step is a release blocker.

## 8) Architect decision FAQ (Q1-Q6)

Q1: Why force central gateway routing? It is the only stable convergence point for policy, audit, and capacity controls.  
Q2: Why make golden templates hard gates? Repeatability without template enforcement is an illusion.  
Q3: Why combine PTU quota with spillover budgets? Quota alone protects fairness but may hurt continuity; both are needed.  
Q4: Why require ARB review for external tier-1 agents? Their impact radius exceeds one BU and requires enterprise accountability.  
Q5: How to keep governance from slowing delivery? Convert approvals into machine-verifiable controls and pre-approved templates.  
Q6: How to measure CoE success? Track onboarding lead time, policy violation rate, budget variance, and replay quality together.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class FederatedAgentCoeDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    bu_id: str


class FederatedAgentCoeLandingZoneGuard:
    MAX_BU_PTU_SHARE_PCT = 85.0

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
    def evaluate_request(
        cls,
        *,
        request_id: object,
        bu_id: object,
        routed_via_central_apim_gateway: object,
        cross_bu_data_access_detected: object,
        private_spoke_vnet_peered: object,
        avm_bicep_golden_template_verified: object,
        finops_cost_center_tags_complete: object,
        bu_ptu_utilization_pct: object,
        paygo_spillover_budget_exhausted: object,
        external_customer_facing_tier1: object,
        arb_security_signoff_required: object,
        arb_security_signoff_verified: object,
        monthly_provisioning_requests: object,
        provisioning_readiness_score: object,
    ) -> FederatedAgentCoeDecision:
        rid = cls._validate_non_empty_str(request_id, "request_id")
        bid = cls._validate_non_empty_str(bu_id, "bu_id")

        routed_gateway = cls._validate_bool(routed_via_central_apim_gateway, "routed_via_central_apim_gateway")
        cross_bu_access = cls._validate_bool(cross_bu_data_access_detected, "cross_bu_data_access_detected")
        vnet_peered = cls._validate_bool(private_spoke_vnet_peered, "private_spoke_vnet_peered")
        golden_template_ok = cls._validate_bool(avm_bicep_golden_template_verified, "avm_bicep_golden_template_verified")
        cost_tags_ok = cls._validate_bool(finops_cost_center_tags_complete, "finops_cost_center_tags_complete")
        spillover_exhausted = cls._validate_bool(paygo_spillover_budget_exhausted, "paygo_spillover_budget_exhausted")
        tier1_external = cls._validate_bool(external_customer_facing_tier1, "external_customer_facing_tier1")
        arb_required = cls._validate_bool(arb_security_signoff_required, "arb_security_signoff_required")
        arb_verified = cls._validate_bool(arb_security_signoff_verified, "arb_security_signoff_verified")

        ptu_utilization = cls._validate_float(bu_ptu_utilization_pct, "bu_ptu_utilization_pct", minimum=0.0, maximum=100.0)
        _ = cls._validate_int(monthly_provisioning_requests, "monthly_provisioning_requests", minimum=0, maximum=1000000)
        _ = cls._validate_float(provisioning_readiness_score, "provisioning_readiness_score", minimum=0.0, maximum=1.0)

        if arb_verified and (not arb_required):
            raise ValueError("arb_security_signoff_verified requires arb_security_signoff_required=True")
        if tier1_external and (not arb_required):
            raise ValueError("external_customer_facing_tier1 requires arb_security_signoff_required=True")

        # F1
        if (not routed_gateway) or cross_bu_access or (not vnet_peered):
            return FederatedAgentCoeDecision(
                http_status=403,
                action="BLOCK_BYPASSED_CENTRAL_AI_GATEWAY_OR_CROSS_BU_DATA_BLEED",
                reasons=("gateway_or_isolation_violation",),
                request_id=rid,
                bu_id=bid,
            )

        # F2
        if (not golden_template_ok) or (not cost_tags_ok):
            return FederatedAgentCoeDecision(
                http_status=422,
                action="REJECT_NON_COMPLIANT_GOLDEN_TEMPLATE_OR_MISSING_COST_TAGGING",
                reasons=("template_or_tagging_non_compliance",),
                request_id=rid,
                bu_id=bid,
            )

        # F3
        if (ptu_utilization > cls.MAX_BU_PTU_SHARE_PCT) or spillover_exhausted:
            return FederatedAgentCoeDecision(
                http_status=429,
                action="THROTTLE_BU_PTU_QUOTA_CEILING_EXCEEDED_SPILLOVER_GATE",
                reasons=("ptu_or_spillover_capacity_guard",),
                request_id=rid,
                bu_id=bid,
            )

        # F4
        if tier1_external and (not arb_verified):
            return FederatedAgentCoeDecision(
                http_status=202,
                action="ESCALATE_TIER1_EXTERNAL_AGENT_ARB_SECURITY_REVIEW",
                reasons=("arb_security_review_required",),
                request_id=rid,
                bu_id=bid,
            )

        # F5
        return FederatedAgentCoeDecision(
            http_status=200,
            action="PROVISION_GOVERNED_FEDERATED_BU_SPOKE_PROJECT",
            reasons=("all_controls_satisfied",),
            request_id=rid,
            bu_id=bid,
        )


if __name__ == "__main__":
    ok = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-200",
        bu_id="BU-01",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=62.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=120,
        provisioning_readiness_score=0.92,
    )
    assert ok.http_status == 200 and ok.action == "PROVISION_GOVERNED_FEDERATED_BU_SPOKE_PROJECT"

    f4 = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-202",
        bu_id="BU-02",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=64.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=True,
        arb_security_signoff_required=True,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=95,
        provisioning_readiness_score=0.88,
    )
    assert f4.http_status == 202 and f4.action == "ESCALATE_TIER1_EXTERNAL_AGENT_ARB_SECURITY_REVIEW"

    f3a = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-429A",
        bu_id="BU-03",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=91.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=410,
        provisioning_readiness_score=0.81,
    )
    assert f3a.http_status == 429

    f3b = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-429B",
        bu_id="BU-04",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=55.0,
        paygo_spillover_budget_exhausted=True,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=350,
        provisioning_readiness_score=0.86,
    )
    assert f3b.http_status == 429

    f2a = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-422A",
        bu_id="BU-05",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=False,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=52.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=140,
        provisioning_readiness_score=0.77,
    )
    assert f2a.http_status == 422

    f2b = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-422B",
        bu_id="BU-06",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=False,
        bu_ptu_utilization_pct=57.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=175,
        provisioning_readiness_score=0.79,
    )
    assert f2b.http_status == 422

    f1a = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-403A",
        bu_id="BU-07",
        routed_via_central_apim_gateway=False,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=42.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=130,
        provisioning_readiness_score=0.84,
    )
    assert f1a.http_status == 403

    f1b = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-403B",
        bu_id="BU-08",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=True,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=48.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=200,
        provisioning_readiness_score=0.83,
    )
    assert f1b.http_status == 403

    precedence = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-PREC",
        bu_id="BU-09",
        routed_via_central_apim_gateway=False,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=False,
        finops_cost_center_tags_complete=False,
        bu_ptu_utilization_pct=99.0,
        paygo_spillover_budget_exhausted=True,
        external_customer_facing_tier1=True,
        arb_security_signoff_required=True,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=900,
        provisioning_readiness_score=0.31,
    )
    assert precedence.http_status == 403

    try:
        FederatedAgentCoeLandingZoneGuard.evaluate_request(
            request_id="REQ-ERR-BOOL-INT",
            bu_id="BU-10",
            routed_via_central_apim_gateway=True,
            cross_bu_data_access_detected=False,
            private_spoke_vnet_peered=True,
            avm_bicep_golden_template_verified=True,
            finops_cost_center_tags_complete=True,
            bu_ptu_utilization_pct=60.0,
            paygo_spillover_budget_exhausted=False,
            external_customer_facing_tier1=False,
            arb_security_signoff_required=False,
            arb_security_signoff_verified=False,
            monthly_provisioning_requests=True,
            provisioning_readiness_score=0.93,
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        FederatedAgentCoeLandingZoneGuard.evaluate_request(
            request_id="REQ-ERR-BOOL-FLOAT",
            bu_id="BU-11",
            routed_via_central_apim_gateway=True,
            cross_bu_data_access_detected=False,
            private_spoke_vnet_peered=True,
            avm_bicep_golden_template_verified=True,
            finops_cost_center_tags_complete=True,
            bu_ptu_utilization_pct=True,
            paygo_spillover_budget_exhausted=False,
            external_customer_facing_tier1=False,
            arb_security_signoff_required=False,
            arb_security_signoff_verified=False,
            monthly_provisioning_requests=210,
            provisioning_readiness_score=0.90,
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        FederatedAgentCoeLandingZoneGuard.evaluate_request(
            request_id="REQ-ERR-NAN",
            bu_id="BU-12",
            routed_via_central_apim_gateway=True,
            cross_bu_data_access_detected=False,
            private_spoke_vnet_peered=True,
            avm_bicep_golden_template_verified=True,
            finops_cost_center_tags_complete=True,
            bu_ptu_utilization_pct=float('nan'),
            paygo_spillover_budget_exhausted=False,
            external_customer_facing_tier1=False,
            arb_security_signoff_required=False,
            arb_security_signoff_verified=False,
            monthly_provisioning_requests=220,
            provisioning_readiness_score=0.89,
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        FederatedAgentCoeLandingZoneGuard.evaluate_request(
            request_id="REQ-ERR-INVAR",
            bu_id="BU-13",
            routed_via_central_apim_gateway=True,
            cross_bu_data_access_detected=False,
            private_spoke_vnet_peered=True,
            avm_bicep_golden_template_verified=True,
            finops_cost_center_tags_complete=True,
            bu_ptu_utilization_pct=61.0,
            paygo_spillover_budget_exhausted=False,
            external_customer_facing_tier1=False,
            arb_security_signoff_required=False,
            arb_security_signoff_verified=True,
            monthly_provisioning_requests=230,
            provisioning_readiness_score=0.91,
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("FederatedAgentCoeLandingZoneGuard: all assertions passed.")
```

## 10) Policy baseline (JSON)

```json
{
  "policy_id": "federated-agent-coe-landing-zone-v1",
  "description": "Deterministic control chain for federated BU onboarding in a central CoE landing-zone model",
  "constants": {
    "MAX_BU_PTU_SHARE_PCT": 85.0,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "request_id": "string/non-empty",
    "bu_id": "string/non-empty",
    "routed_via_central_apim_gateway": "bool",
    "cross_bu_data_access_detected": "bool",
    "private_spoke_vnet_peered": "bool",
    "avm_bicep_golden_template_verified": "bool",
    "finops_cost_center_tags_complete": "bool",
    "bu_ptu_utilization_pct": "float/finite/0..100",
    "paygo_spillover_budget_exhausted": "bool",
    "external_customer_facing_tier1": "bool",
    "arb_security_signoff_required": "bool",
    "arb_security_signoff_verified": "bool",
    "monthly_provisioning_requests": "int/0..1000000",
    "provisioning_readiness_score": "float/finite/0..1"
  },
  "cross_field_invariants": [
    "arb_security_signoff_verified => arb_security_signoff_required",
    "external_customer_facing_tier1 => arb_security_signoff_required"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_BYPASSED_CENTRAL_AI_GATEWAY_OR_CROSS_BU_DATA_BLEED",
      "when": [
        "!routed_via_central_apim_gateway",
        "cross_bu_data_access_detected",
        "!private_spoke_vnet_peered"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_NON_COMPLIANT_GOLDEN_TEMPLATE_OR_MISSING_COST_TAGGING",
      "when": [
        "!avm_bicep_golden_template_verified",
        "!finops_cost_center_tags_complete"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_BU_PTU_QUOTA_CEILING_EXCEEDED_SPILLOVER_GATE",
      "when": [
        "bu_ptu_utilization_pct > MAX_BU_PTU_SHARE_PCT",
        "paygo_spillover_budget_exhausted"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_TIER1_EXTERNAL_AGENT_ARB_SECURITY_REVIEW",
      "when": [
        "external_customer_facing_tier1 && !arb_security_signoff_verified"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "PROVISION_GOVERNED_FEDERATED_BU_SPOKE_PROJECT",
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
let Gateway = AgentGatewayAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRequestId=tostring(RequestId_g), JoinBuId=tostring(BusinessUnitId_g),
          RoutedViaGateway=tobool(RoutedViaCentralApimGateway_b),
          CrossBuBleed=tobool(CrossBuDataAccessDetected_b),
          SpokePeered=tobool(PrivateSpokeVnetPeered_b),
          ExternalTier1=tobool(ExternalCustomerFacingTier1_b),
          ArbRequired=tobool(ArbSecuritySignoffRequired_b),
          ArbVerified=tobool(ArbSecuritySignoffVerified_b),
          PtuSharePct=todouble(BuPtuUtilizationPct_d),
          SpilloverBudgetExhausted=tobool(PaygoSpilloverBudgetExhausted_b),
          GoldenTemplateOk=tobool(AvmBicepGoldenTemplateVerified_b),
          CostTagsOk=tobool(FinopsCostCenterTagsComplete_b),
          ReadinessScore=todouble(ProvisioningReadinessScore_d);
let Provisioning = AgentProvisioningAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRequestId=tostring(RequestId_g), JoinBuId=tostring(BusinessUnitId_g),
          ProvisioningStatus=tostring(ProvisioningStatus_s),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d),
          MonthlyRequests=toint(MonthlyProvisioningRequests_d);
Gateway
| join kind=leftouter Provisioning on JoinRequestId, JoinBuId
| project-away JoinRequestId1, JoinBuId1
| extend ProvisioningStatus = coalesce(ProvisioningStatus, "MissingProvisioningRecord"),
         GuardAction = coalesce(GuardAction, "MissingGuardAction"),
         HttpStatus = coalesce(HttpStatus, -1),
         MonthlyRequests = coalesce(MonthlyRequests, 0)
| summarize
    Requests=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Provisioned200=countif(HttpStatus == 200),
    AvgPtuSharePct=avg(PtuSharePct),
    SpilloverHits=countif(SpilloverBudgetExhausted),
    CrossBuBleedHits=countif(CrossBuBleed)
  by JoinBuId
| order by Provisioned200 desc, Requests desc
```

## 12) End-to-end architecture diagram (Mermaid)

```mermaid
flowchart TB
    A[BU Agent Request] --> B[Central APIM AI Gateway]
    B --> C[Hub Governance Plane]
    C --> D[Shared PTU Capacity Pool]
    C --> E[Federated BU Spoke Foundry Projects]
    E --> F[Private VNet + Policy Guardrails]
    F --> G[Telemetry + Chargeback + Audit Ledger]
    G --> H[Architecture Review Board Tier1 Review Queue]
```

## 13) Guard decision chain (Mermaid)

```mermaid
flowchart LR
    F1[F1 403 Block Gateway Bypass or Cross-BU Bleed] --> F2[F2 422 Reject Non-Golden Template or Missing Cost Tags]
    F2 --> F3[F3 429 Throttle PTU Share or Spillover Budget Exhausted]
    F3 --> F4[F4 202 Escalate Tier1 External Agent ARB Review]
    F4 --> F5[F5 200 Provision Governed Federated BU Spoke Project]
```

## 14) Weekly governance loop (Mermaid)

```mermaid
flowchart LR
    W1[Monday: BU Onboarding Intake and Template Validation] --> W2[Tuesday: Gateway Routing and Network Isolation Review]
    W2 --> W3[Wednesday: PTU Share and Spillover Budget Calibration]
    W3 --> W4[Thursday: Chargeback Reconciliation and Policy Drift Check]
    W4 --> W5[Friday: ARB Tier1 Decision and Provisioning Release]
    W5 --> W6[Monthly: CoE Portfolio Rebalance and Capacity Planning]
```

## 15) Enterprise operating model and ownership

Use a four-party model: Platform CoE, BU delivery teams, security/architecture governance, and finance/FinOps.

Every provisioning decision should carry six anchors: template version, policy version, network boundary proof, cost-tag completeness, budget owner, and review evidence.

Define RACI ownership and SLA-bound escalation paths to prevent latent onboarding queues.

## 16) Three-year TCO ledger and inflection points

### 16.1 Three-year TCO breakdown (aligned with matrix row 12)

| Pattern | Hub Gateway & Shared PTU Runtime | Platform CoE & Bicep Vending Ops | Chargeback FinOps & Policy Governance | Shadow-AI & Isolation Risk Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | `$0.820M` | `$0.690M` | `$0.420M` | `$0.170M` | **`$2.100M (1.00x)`** |
| Pattern B | `$1.000M` | `$0.860M` | `$0.413M` | `$0.310M` | **`$2.583M (1.23x)`** |
| Pattern C | `$0.770M` | `$1.130M` | `$0.399M` | `$0.620M` | **`$2.919M (1.39x)`** |
| Pattern D | `$0.640M` | `$1.350M` | `$0.316M` | `$1.180M` | **`$3.486M (1.66x)`** |

### 16.2 Cost inflections and governance implications

Three inflections dominate:
1. **Reuse inflection**: once template + gateway controls stabilize, BU onboarding marginal cost drops materially;
2. **Capacity conflict inflection**: absent quota/spillover controls, local peaks become enterprise outages;
3. **Lock-in inflection**: reduced architecture optionality amplifies migration and redesign costs over time.

Pattern A converts late-stage firefighting into early deterministic controls, reducing variance in enterprise risk outcomes.

## 17) Five-step implementation path

1. Define a normalized onboarding contract with evidence fields;
2. Enforce template, policy, and tag gates in automation;
3. Operationalize PTU quota and spillover governance;
4. Integrate tier-1 ARB review into release state transitions;
5. Institutionalize weekly/monthly/quarterly operating cadences.

Each step requires measurable acceptance criteria before scale expansion.

## 18) Good fit / Not for / RAG readiness checklist

**Good fit**:
- Multiple autonomous BUs with parallel agent roadmaps;
- Need for shared capacity plus strict BU isolation;
- Requirement to operationalize governance as code.

**Not for**:
- Single-team exploration without federated governance needs;
- No enterprise identity/network governance baseline;
- No cost tagging or chargeback discipline.

**RAG readiness checklist**:
- Unified ingress and policy-version traceability in place;
- Automated template/tag/quota/review gates in place;
- Cross-BU isolation and accountability proof in place;
- Capacity conflict alerting and spillover controls in place;
- Quarterly architecture replay and governance improvement loop in place.
