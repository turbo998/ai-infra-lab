# Enterprise IT Helpdesk & JML Onboarding Agent Selection FAQ (Foundry + APIM MCP + Entra IGA vs Copilot Studio vs ITSM Native AI)

## 1) Executive Summary

For global enterprises running `35,000` monthly L1/L2 tickets across identity, device, and SaaS onboarding/offboarding, the architecture decision is no longer a chatbot UX choice. It is an operating-model decision about identity delegation, approval control points, ticket throughput predictability, and auditable fulfillment boundaries across ServiceNow, Jira Service Management, Entra ID, Intune, and Teams.

Pattern A is recommended: Azure AI Foundry Agent Service + APIM MCP Gateway + Logic Apps Standard connectors + Entra ID Governance access packages with OBO and JIT TTL controls. It delivers the strongest balance of cross-system coverage, least-privilege fulfillment, and three-year economics at `$1.800M`, while preserving portable policy control at gateway and identity planes.

## 2) Enterprise Scenario & Risk Profile

The target enterprise has `25,000` employees with globally distributed support desks and mixed ITSM estates (ServiceNow plus Jira Service Management in regional subsidiaries). Monthly ticket mix includes password reset, MFA reset, endpoint/VPN triage, SaaS license requests, and contractor Joiner-Mover-Leaver flows. Success requires high auto-resolution for low-risk requests and deterministic human controls for privileged or high-cost entitlements.

Core risks are not only latency risks. They include shared-credential abuse, SoD violations, replayed tickets, duplicate webhook storms, and approval bypass under high-volume peaks. Therefore, architecture quality depends on deterministic decision order, explicit escalation policy, and full replayable evidence from request intake through entitlement issuance and CMDB audit closure.

## 3) Four Candidate Patterns

**Pattern A (recommended, `$1.800M / 1.00x`)**: Foundry Agent Service + APIM MCP Gateway + Logic Apps Standard connectors (`ServiceNow/Jira`) + Entra IGA access packages with OBO identity and manager-approved JIT entitlements.  
**Pattern B (`$2.250M / 1.25x`)**: Copilot Studio + Power Platform managed connectors + Teams self-service. Fast low-code rollout but message-pack and premium connector cost acceleration above complex-ticket crossover zones.  
**Pattern C (`$2.610M / 1.45x`)**: ITSM-native commercial AI suites (`ServiceNow Now Assist Pro Plus` / `Atlassian Rovo for JSM`). Strong native ITSM coupling but higher fulfiller-seat uplift and weaker cross-platform governance outside ITSM boundaries.  
**Pattern D (`$3.060M / 1.70x`, anti-pattern)**: custom open-source point-to-point bots with shared admin service principals, producing identity ambiguity, SoD audit gaps, brittle retries, and elevated incident rework.

## 4) Control Plane and Fulfillment Plane Decomposition

Control plane responsibilities: requester identity binding (OBO), system allowlists, SoD and requester-status checks, idempotency/rate-budget protection, HITL approval routing, JIT entitlement TTL limits, and immutable audit stitching. These must remain centralized and policy-driven.

Fulfillment plane responsibilities: orchestrated actions against ITSM records, directory groups, SaaS entitlements, endpoint controls, and notification channels. Fulfillment must consume signed/typed decisions from the control plane, not recompute risk locally.

This decomposition prevents hidden divergence between product teams. It also keeps policy evolution independent from business workflow implementation cadence.

## 5) 12-Dimension Quantitative Trade-Off Matrix

| Dimension | Pattern A: Foundry + APIM MCP + Entra IGA | Pattern B: Copilot Studio + Power Platform | Pattern C: ITSM Native AI Suite | Pattern D: Custom OSS Bot + Shared Admin |
|---|---|---|---|---|
| 1) L1/L2 Auto-Resolution Deflection Rate | `58%–68%` | `42%–52%` | `45%–55%` | `24%–35%` |
| 2) Cross-System Fulfillment Coverage (ITSM + Entra + Intune + SaaS) | `88%–96%` | `70%–84%` | `62%–78%` | `48%–66%` |
| 3) OBO Least-Privilege & SoD Enforcement Strength | Deterministic OBO + IGA gate | Connector-dependent mixed | ITSM-centric partial | Weak, shared admin exposure |
| 4) Time to First Production Rollout | `8–12 weeks` | `4–8 weeks` | `10–14 weeks` | `12–20 weeks` |
| 5) P95 End-to-End Resolution Latency (standard L1 catalog) | `4.5–8.0 min` | `6.0–11.5 min` | `5.5–10.0 min` | `9.0–18.0 min` |
| 6) Monthly Ticket Crossover vs Seat-Dominant Cost Regime | `~22k` mixed tickets | `~18k` complex tickets | `~14k` fulfiller-heavy loads | `~9k` before ops rework surge |
| 7) Audit Replayability (identity -> approval -> action -> CMDB) | Full-chain, high fidelity | Medium, fragmented by connector | Medium-high in ITSM, lower outside | Low, manual stitching required |
| 8) Vendor Lock-In Pressure | Medium-low | Medium | High | Medium |
| 9) Day-2 Operational Staffing Burden | `0.85 FTE` | `1.10 FTE` | `1.25 FTE` | `2.05 FTE` |
| 10) Escalation Leakage to Human L2/L3 | `18%–28%` | `26%–38%` | `22%–34%` | `40%–58%` |
| 11) Policy Drift / Approval Bypass Risk | Low with central guardrails | Medium | Medium | High |
| 12) 3-Year TCO | `$1.800M (1.00x)` | `$2.250M (1.25x)` | `$2.610M (1.45x)` | `$3.060M (1.70x)` |

Pattern A wins because it combines governance-grade identity controls with broad automation coverage and stable cost behavior under sustained ticket volume growth.

## 6) Recommended Boundaries and Anti-Pattern Warnings

Boundary 1: requester identity must be bound with delegated OBO tokens for all privileged and entitlement-altering operations. Boundary 2: shared admin credentials cannot be accepted for autonomous fulfillment. Boundary 3: high-risk and high-cost entitlements always traverse approval and TTL gates. Boundary 4: idempotency and tenant-budget guards must run before execution.

Anti-pattern warning: high apparent automation speed with weak identity binding usually converts into delayed audit and incident burden. Shortcutting these controls may improve short-term closure rates but increases long-term recovery and compliance cost.

Keep all risk decisions in one deterministic policy guard and keep business playbooks modular behind that guard.

## 7) Production Rollout Blueprint

Phase 1 (foundations): identity, SoD, idempotency, and approval guardrails under shadow mode; no autonomous privileged fulfillment. Phase 2 (controlled automation): standard catalog automation with measurable fallback and escalation lanes. Phase 3 (scale and optimize): multi-region balancing, connector optimization, and crossover-cost governance.

Exit gates per phase should include deflection rate, approval SLA, replay completeness, duplicate-ticket suppression quality, and per-ticket cost variance. Rollout should stop at any gate breach and run replay-based root-cause review before progression.

## 8) Architect Deep-Dive FAQ

### Q1: Why does OBO identity binding matter more than connector count?

Because connector breadth without per-request identity lineage produces unverifiable actions and weak accountability. OBO binding preserves who requested what, who approved it, and how it was fulfilled.

### Q2: Why is shared admin credential automation unsafe even if it is faster?

It collapses separation of duties and erases requester-level provenance. This undermines both compliance and incident isolation when privileged operations go wrong.

### Q3: Where is the practical crossover between low-code and architecture-driven control?

Low-code is efficient for moderate complexity and lower ticket entropy. Above roughly `18,000` complex multi-turn tickets per month, governance overhead and connector economics often favor a stronger control-plane architecture.

### Q4: Should all high-risk entitlements be blocked by default?

Not blocked, but routed to deterministic HITL approval with explicit TTL controls. This preserves delivery while keeping high-impact operations auditable.

### Q5: How should ServiceNow and Jira dual-estate coexist in one operating model?

Use one gateway and one policy guard, then route to system-specific fulfillment adapters. Keep policy centralized and connectors replaceable.

### Q6: What makes this architecture resilient during ticket storms?

Early idempotency collision handling, tenant-budget throttling, and controlled escalation lanes prevent cascading duplicate actions and human-queue collapse.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class EntitlementDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    target_system: str


class ItHelpdeskOnboardingEntitlementGuard:
    MAX_AUTO_TICKET_COST_USD = 25.0
    APPROVED_TARGET_SYSTEMS = {
        "SERVICENOW",
        "JIRA_SERVICE_MANAGEMENT",
        "ENTRA_ID",
        "INTUNE",
        "M365_TEAMS",
    }
    REQUESTER_STATUSES = {"ACTIVE", "SUSPENDED", "TERMINATED"}
    RISK_TIERS = {"STANDARD", "HIGH_COST_SAAS", "PRIVILEGED_ADMIN"}
    ACTION_TYPES = {
        "PASSWORD_RESET",
        "MFA_RESET",
        "SAAS_LICENSE_REQUEST",
        "VPN_TRIAGE",
        "DEVICE_TRIAGE",
        "JOINER_ONBOARD",
        "MOVER_CHANGE",
        "OFFBOARD_REVOKE",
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
    def evaluate_entitlement_request(
        cls,
        *,
        request_id: object,
        requester_object_id: object,
        target_system: object,
        action_type: object,
        risk_tier: object,
        requester_status: object,
        delegated_obo_token_present: object,
        shared_admin_credential_used: object,
        catalog_auto_approvable: object,
        manager_approval_required: object,
        manager_approval_verified: object,
        sod_conflict_detected: object,
        tenant_rate_budget_remaining: object,
        ticket_idempotency_key_collision: object,
        ticket_auto_cost_usd: object,
        entitlement_ttl_hours: object,
        max_jit_ttl_hours: object,
    ) -> EntitlementDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(requester_object_id, "requester_object_id")
        tgt = cls._validate_non_empty_str(target_system, "target_system")
        act = cls._validate_non_empty_str(action_type, "action_type")
        risk = cls._validate_non_empty_str(risk_tier, "risk_tier")
        status = cls._validate_non_empty_str(requester_status, "requester_status")

        delegated = cls._validate_bool(delegated_obo_token_present, "delegated_obo_token_present")
        shared_admin = cls._validate_bool(shared_admin_credential_used, "shared_admin_credential_used")
        auto_approvable = cls._validate_bool(catalog_auto_approvable, "catalog_auto_approvable")
        approval_required = cls._validate_bool(manager_approval_required, "manager_approval_required")
        approval_verified = cls._validate_bool(manager_approval_verified, "manager_approval_verified")
        sod_conflict = cls._validate_bool(sod_conflict_detected, "sod_conflict_detected")
        rate_budget = cls._validate_int(tenant_rate_budget_remaining, "tenant_rate_budget_remaining", minimum=0, maximum=10_000_000)
        idempotency_collision = cls._validate_bool(ticket_idempotency_key_collision, "ticket_idempotency_key_collision")
        auto_cost_usd = cls._validate_float(ticket_auto_cost_usd, "ticket_auto_cost_usd", minimum=0.0, maximum=100000.0)
        ttl_hours = cls._validate_int(entitlement_ttl_hours, "entitlement_ttl_hours", minimum=1, maximum=720)
        max_ttl = cls._validate_int(max_jit_ttl_hours, "max_jit_ttl_hours", minimum=1, maximum=720)

        if risk not in cls.RISK_TIERS:
            raise ValueError("risk_tier not supported")
        if status not in cls.REQUESTER_STATUSES:
            raise ValueError("requester_status not supported")
        if act not in cls.ACTION_TYPES:
            raise ValueError("action_type not supported")
        if risk == "PRIVILEGED_ADMIN" and auto_approvable:
            raise ValueError("PRIVILEGED_ADMIN cannot be catalog_auto_approvable")
        if (not auto_approvable) and (not approval_required):
            raise ValueError("non-auto-approvable catalog item must require manager approval")
        if approval_verified and (not approval_required):
            raise ValueError("manager_approval_verified requires manager_approval_required=True")
        if (not delegated) and (not shared_admin):
            raise ValueError("missing delegated identity cannot proceed without explicit shared_admin flag")

        # F1
        if shared_admin or (not delegated) or (tgt not in cls.APPROVED_TARGET_SYSTEMS):
            return EntitlementDecision(
                http_status=403,
                action="BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY",
                reasons=("identity_binding_or_target_system_violation",),
                request_id=req_id,
                target_system=tgt,
            )

        # F2
        inactive_requester_violation = status in {"SUSPENDED", "TERMINATED"} and act != "OFFBOARD_REVOKE"
        if sod_conflict or inactive_requester_violation:
            return EntitlementDecision(
                http_status=422,
                action="REJECT_SOD_CONFLICT_OR_INACTIVE_REQUESTER",
                reasons=("sod_or_requester_status_policy_violation",),
                request_id=req_id,
                target_system=tgt,
            )

        # F3
        if rate_budget <= 0 or idempotency_collision:
            return EntitlementDecision(
                http_status=429,
                action="THROTTLE_OR_DEDUPLICATE_TICKET_STORM",
                reasons=("tenant_budget_or_duplicate_ticket_guard",),
                request_id=req_id,
                target_system=tgt,
            )

        # F4
        is_high_risk = risk in {"PRIVILEGED_ADMIN", "HIGH_COST_SAAS"}
        ttl_exceeded = ttl_hours > max_ttl
        cost_exceeded = auto_cost_usd > cls.MAX_AUTO_TICKET_COST_USD
        needs_manager_hitl = approval_required and (not approval_verified)
        if is_high_risk or ttl_exceeded or cost_exceeded or (not auto_approvable) or needs_manager_hitl:
            return EntitlementDecision(
                http_status=202,
                action="ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL",
                reasons=("high_risk_or_cost_or_ttl_or_approval_gate",),
                request_id=req_id,
                target_system=tgt,
            )

        # F5
        return EntitlementDecision(
            http_status=200,
            action="EXECUTE_AUTO_FULFILLMENT_WITH_CMDB_AUDIT",
            reasons=("standard_catalog_auto_fulfillment_path",),
            request_id=req_id,
            target_system=tgt,
        )


if __name__ == "__main__":
    guard = ItHelpdeskOnboardingEntitlementGuard()

    f5_allow = guard.evaluate_entitlement_request(
        request_id="REQ-1001",
        requester_object_id="user-001",
        target_system="SERVICENOW",
        action_type="PASSWORD_RESET",
        risk_tier="STANDARD",
        requester_status="ACTIVE",
        delegated_obo_token_present=True,
        shared_admin_credential_used=False,
        catalog_auto_approvable=True,
        manager_approval_required=False,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=120,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=3.2,
        entitlement_ttl_hours=4,
        max_jit_ttl_hours=8,
    )
    assert f5_allow.http_status == 200
    assert f5_allow.action == "EXECUTE_AUTO_FULFILLMENT_WITH_CMDB_AUDIT"

    f4_hitl = guard.evaluate_entitlement_request(
        request_id="REQ-1002",
        requester_object_id="user-002",
        target_system="ENTRA_ID",
        action_type="SAAS_LICENSE_REQUEST",
        risk_tier="HIGH_COST_SAAS",
        requester_status="ACTIVE",
        delegated_obo_token_present=True,
        shared_admin_credential_used=False,
        catalog_auto_approvable=False,
        manager_approval_required=True,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=150,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=42.5,
        entitlement_ttl_hours=12,
        max_jit_ttl_hours=8,
    )
    assert f4_hitl.http_status == 202
    assert f4_hitl.action == "ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL"

    f3_throttle = guard.evaluate_entitlement_request(
        request_id="REQ-1003",
        requester_object_id="user-003",
        target_system="JIRA_SERVICE_MANAGEMENT",
        action_type="MFA_RESET",
        risk_tier="STANDARD",
        requester_status="ACTIVE",
        delegated_obo_token_present=True,
        shared_admin_credential_used=False,
        catalog_auto_approvable=True,
        manager_approval_required=False,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=0,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=2.1,
        entitlement_ttl_hours=2,
        max_jit_ttl_hours=8,
    )
    assert f3_throttle.http_status == 429
    assert f3_throttle.action == "THROTTLE_OR_DEDUPLICATE_TICKET_STORM"

    f2_reject = guard.evaluate_entitlement_request(
        request_id="REQ-1004",
        requester_object_id="user-004",
        target_system="INTUNE",
        action_type="DEVICE_TRIAGE",
        risk_tier="STANDARD",
        requester_status="SUSPENDED",
        delegated_obo_token_present=True,
        shared_admin_credential_used=False,
        catalog_auto_approvable=True,
        manager_approval_required=False,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=40,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=7.6,
        entitlement_ttl_hours=2,
        max_jit_ttl_hours=8,
    )
    assert f2_reject.http_status == 422
    assert f2_reject.action == "REJECT_SOD_CONFLICT_OR_INACTIVE_REQUESTER"

    f1_block = guard.evaluate_entitlement_request(
        request_id="REQ-1005",
        requester_object_id="user-005",
        target_system="SERVICENOW",
        action_type="PASSWORD_RESET",
        risk_tier="STANDARD",
        requester_status="ACTIVE",
        delegated_obo_token_present=True,
        shared_admin_credential_used=True,
        catalog_auto_approvable=True,
        manager_approval_required=False,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=90,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=1.8,
        entitlement_ttl_hours=1,
        max_jit_ttl_hours=8,
    )
    assert f1_block.http_status == 403
    assert f1_block.action == "BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY"

    f1_precedence = guard.evaluate_entitlement_request(
        request_id="REQ-1006",
        requester_object_id="user-006",
        target_system="UNAPPROVED_TARGET",
        action_type="MFA_RESET",
        risk_tier="HIGH_COST_SAAS",
        requester_status="SUSPENDED",
        delegated_obo_token_present=True,
        shared_admin_credential_used=True,
        catalog_auto_approvable=False,
        manager_approval_required=True,
        manager_approval_verified=False,
        sod_conflict_detected=True,
        tenant_rate_budget_remaining=0,
        ticket_idempotency_key_collision=True,
        ticket_auto_cost_usd=88.0,
        entitlement_ttl_hours=24,
        max_jit_ttl_hours=8,
    )
    assert f1_precedence.http_status == 403
    assert f1_precedence.action == "BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY"

    f4_cost_guard = guard.evaluate_entitlement_request(
        request_id="REQ-1007",
        requester_object_id="user-007",
        target_system="SERVICENOW",
        action_type="SAAS_LICENSE_REQUEST",
        risk_tier="STANDARD",
        requester_status="ACTIVE",
        delegated_obo_token_present=True,
        shared_admin_credential_used=False,
        catalog_auto_approvable=True,
        manager_approval_required=False,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=100,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=30.0,
        entitlement_ttl_hours=4,
        max_jit_ttl_hours=8,
    )
    assert f4_cost_guard.http_status == 202
    assert f4_cost_guard.action == "ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL"

    try:
        guard.evaluate_entitlement_request(
            request_id="REQ-1008",
            requester_object_id="user-007",
            target_system="SERVICENOW",
            action_type="PASSWORD_RESET",
            risk_tier="STANDARD",
            requester_status="ACTIVE",
            delegated_obo_token_present=True,
            shared_admin_credential_used=False,
            catalog_auto_approvable=True,
            manager_approval_required=False,
            manager_approval_verified=False,
            sod_conflict_detected=False,
            tenant_rate_budget_remaining=100,
            ticket_idempotency_key_collision=False,
            ticket_auto_cost_usd=4.2,
            entitlement_ttl_hours=True,
            max_jit_ttl_hours=8,
        )
        raise AssertionError("expected ValueError for bool entitlement_ttl_hours")
    except ValueError:
        pass

    try:
        guard.evaluate_entitlement_request(
            request_id="REQ-1009",
            requester_object_id="user-008",
            target_system="SERVICENOW",
            action_type="PASSWORD_RESET",
            risk_tier="STANDARD",
            requester_status="ACTIVE",
            delegated_obo_token_present=True,
            shared_admin_credential_used=False,
            catalog_auto_approvable=True,
            manager_approval_required=False,
            manager_approval_verified=False,
            sod_conflict_detected=False,
            tenant_rate_budget_remaining=100,
            ticket_idempotency_key_collision=False,
            ticket_auto_cost_usd=float("nan"),
            entitlement_ttl_hours=2,
            max_jit_ttl_hours=8,
        )
        raise AssertionError("expected ValueError for NaN ticket_auto_cost_usd")
    except ValueError:
        pass

    try:
        guard.evaluate_entitlement_request(
            request_id="REQ-1010",
            requester_object_id="user-009",
            target_system="ENTRA_ID",
            action_type="JOINER_ONBOARD",
            risk_tier="PRIVILEGED_ADMIN",
            requester_status="ACTIVE",
            delegated_obo_token_present=True,
            shared_admin_credential_used=False,
            catalog_auto_approvable=True,
            manager_approval_required=True,
            manager_approval_verified=False,
            sod_conflict_detected=False,
            tenant_rate_budget_remaining=100,
            ticket_idempotency_key_collision=False,
            ticket_auto_cost_usd=55.0,
            entitlement_ttl_hours=4,
            max_jit_ttl_hours=8,
        )
        raise AssertionError("expected ValueError for privileged auto-approvable combination")
    except ValueError:
        pass

    try:
        guard.evaluate_entitlement_request(
            request_id="REQ-1011",
            requester_object_id="user-010",
            target_system="SERVICENOW",
            action_type="PASSWORD_RESET",
            risk_tier="STANDARD",
            requester_status="ACTIVE",
            delegated_obo_token_present=True,
            shared_admin_credential_used=False,
            catalog_auto_approvable=False,
            manager_approval_required=False,
            manager_approval_verified=False,
            sod_conflict_detected=False,
            tenant_rate_budget_remaining=100,
            ticket_idempotency_key_collision=False,
            ticket_auto_cost_usd=5.0,
            entitlement_ttl_hours=2,
            max_jit_ttl_hours=8,
        )
        raise AssertionError("expected ValueError for non-auto-approvable without manager approval")
    except ValueError:
        pass

    try:
        guard.evaluate_entitlement_request(
            request_id="REQ-1012",
            requester_object_id="user-010",
            target_system="JIRA_SERVICE_MANAGEMENT",
            action_type="MFA_RESET",
            risk_tier="STANDARD",
            requester_status="ACTIVE",
            delegated_obo_token_present=False,
            shared_admin_credential_used=False,
            catalog_auto_approvable=True,
            manager_approval_required=False,
            manager_approval_verified=False,
            sod_conflict_detected=False,
            tenant_rate_budget_remaining=50,
            ticket_idempotency_key_collision=False,
            ticket_auto_cost_usd=2.0,
            entitlement_ttl_hours=2,
            max_jit_ttl_hours=8,
        )
        raise AssertionError("expected ValueError for invalid identity combination")
    except ValueError:
        pass
```

## 10) Policy Baseline (JSON)

```json
{
  "policy_id": "it-helpdesk-onboarding-entitlement-guard-2026-12-02",
  "approved_target_systems": [
    "SERVICENOW",
    "JIRA_SERVICE_MANAGEMENT",
    "ENTRA_ID",
    "INTUNE",
    "M365_TEAMS"
  ],
  "risk_tiers": [
    "STANDARD",
    "HIGH_COST_SAAS",
    "PRIVILEGED_ADMIN"
  ],
  "controls": {
    "require_delegated_obo_identity": true,
    "block_shared_admin_credentials": true,
    "enforce_sod_checks": true,
    "enforce_ticket_idempotency": true,
    "enforce_tenant_rate_budget": true,
    "jit_ttl_hours_default": 8,
    "manager_hitl_required_for_high_risk": true
  },
  "actions": {
    "f1": "BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY",
    "f2": "REJECT_SOD_CONFLICT_OR_INACTIVE_REQUESTER",
    "f3": "THROTTLE_OR_DEDUPLICATE_TICKET_STORM",
    "f4": "ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL",
    "f5": "EXECUTE_AUTO_FULFILLMENT_WITH_CMDB_AUDIT"
  }
}
```

## 11) Observability Baseline (KQL)

```kql
let fulfill = ItHelpdeskAgentFulfillmentLogs
| summarize
    TimeGenerated = max(TimeGenerated),
    RequestCount = count(),
    F1BlockCount = countif(Action == "BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY"),
    F2RejectCount = countif(Action == "REJECT_SOD_CONFLICT_OR_INACTIVE_REQUESTER"),
    F3ThrottleCount = countif(Action == "THROTTLE_OR_DEDUPLICATE_TICKET_STORM"),
    F4EscalateCount = countif(Action == "ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL"),
    F5AutoCount = countif(Action == "EXECUTE_AUTO_FULFILLMENT_WITH_CMDB_AUDIT"),
    P95ResolutionMinutes = percentile(ResolutionMinutes, 95)
  by bin(TimeGenerated, 5m), TenantId, Region, TicketPlatform, CatalogAction
| extend
    JoinTimeGenerated = TimeGenerated,
    JoinTenantId = coalesce(TenantId, "__NULL_TENANT__"),
    JoinRegion = coalesce(Region, "__NULL_REGION__"),
    JoinTicketPlatform = coalesce(TicketPlatform, "__NULL_PLATFORM__"),
    JoinCatalogAction = coalesce(CatalogAction, "__NULL_ACTION__");
let iga = EntraIgaAccessPackageAudit
| summarize
    TimeGenerated = max(TimeGenerated),
    ApprovalCount = count(),
    ApprovalGrantedCount = countif(Decision == "APPROVED"),
    ApprovalDeniedCount = countif(Decision == "DENIED"),
    AvgApprovalMinutes = avg(ApprovalMinutes)
  by bin(TimeGenerated, 5m), TenantId, Region, TicketPlatform, CatalogAction
| extend
    JoinTimeGenerated = TimeGenerated,
    JoinTenantId = coalesce(TenantId, "__NULL_TENANT__"),
    JoinRegion = coalesce(Region, "__NULL_REGION__"),
    JoinTicketPlatform = coalesce(TicketPlatform, "__NULL_PLATFORM__"),
    JoinCatalogAction = coalesce(CatalogAction, "__NULL_ACTION__");
fulfill
| join kind=fullouter iga on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinTicketPlatform, JoinCatalogAction
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1, JoinTimeGenerated)
| extend TenantId = coalesce(TenantId, TenantId1, JoinTenantId)
| extend Region = coalesce(Region, Region1, JoinRegion)
| extend TicketPlatform = coalesce(TicketPlatform, TicketPlatform1, JoinTicketPlatform)
| extend CatalogAction = coalesce(CatalogAction, CatalogAction1, JoinCatalogAction)
| extend SafeRequestCount = max_of(coalesce(RequestCount, 0), 1)
| extend SafeApprovalCount = max_of(coalesce(ApprovalCount, 0), 1)
| extend AutoFulfillmentRate = round(todouble(coalesce(F5AutoCount, 0)) / todouble(SafeRequestCount), 4)
| extend EscalationRate = round(todouble(coalesce(F4EscalateCount, 0)) / todouble(SafeRequestCount), 4)
| extend BlockRate = round(todouble(coalesce(F1BlockCount, 0)) / todouble(SafeRequestCount), 4)
| extend RejectionRate = round(todouble(coalesce(F2RejectCount, 0)) / todouble(SafeRequestCount), 4)
| extend ThrottleRate = round(todouble(coalesce(F3ThrottleCount, 0)) / todouble(SafeRequestCount), 4)
| extend ApprovalGrantRate = round(todouble(coalesce(ApprovalGrantedCount, 0)) / todouble(SafeApprovalCount), 4)
| project-away TimeGenerated1, TenantId1, Region1, TicketPlatform1, CatalogAction1, JoinTimeGenerated, JoinTenantId, JoinRegion, JoinTicketPlatform, JoinCatalogAction, SafeRequestCount, SafeApprovalCount
| project
    TimeGenerated,
    TenantId,
    Region,
    TicketPlatform,
    CatalogAction,
    RequestCount = coalesce(RequestCount, 0),
    F1BlockCount = coalesce(F1BlockCount, 0),
    F2RejectCount = coalesce(F2RejectCount, 0),
    F3ThrottleCount = coalesce(F3ThrottleCount, 0),
    F4EscalateCount = coalesce(F4EscalateCount, 0),
    F5AutoCount = coalesce(F5AutoCount, 0),
    ApprovalCount = coalesce(ApprovalCount, 0),
    ApprovalGrantedCount = coalesce(ApprovalGrantedCount, 0),
    ApprovalDeniedCount = coalesce(ApprovalDeniedCount, 0),
    AutoFulfillmentRate,
    EscalationRate,
    BlockRate,
    RejectionRate,
    ThrottleRate,
    ApprovalGrantRate,
    P95ResolutionMinutes = round(coalesce(P95ResolutionMinutes, 0.0), 2),
    AvgApprovalMinutes = round(coalesce(AvgApprovalMinutes, 0.0), 2)
| order by TimeGenerated desc
```

## 12) Mermaid: End-to-End Enterprise Fulfillment Architecture

```mermaid
flowchart LR
    USER["Employee or Contractor<br/>Teams or Portal Request"] --> AGENT["Foundry Agent Service<br/>Ticket Classification and Policy Context"]
    AGENT --> GATE["APIM MCP Gateway<br/>Policy and Budget Enforcement"]
    GATE --> ORCH["Logic Apps Standard<br/>Workflow Orchestration"]
    ORCH --> SN["ServiceNow ITSM"]
    ORCH --> JIRA["Jira Service Management"]
    ORCH --> ENTRA["Entra ID Governance<br/>Access Package and Approval"]
    ORCH --> INTUNE["Intune Device Policy"]
    ORCH --> CMDB["Audit and CMDB Trail"]
```

## 13) Mermaid: F1 to F5 Decision Chain

```mermaid
flowchart TD
    REQ["IT Helpdesk or JML Request"] --> F1{"F1 Shared Admin or Missing OBO or Unapproved Target ?"}
    F1 -->|Yes| R1["403 BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY"]
    F1 -->|No| F2{"F2 SoD Conflict or Inactive Requester ?"}
    F2 -->|Yes| R2["422 REJECT_SOD_CONFLICT_OR_INACTIVE_REQUESTER"]
    F2 -->|No| F3{"F3 Tenant Budget Exhausted or Duplicate Ticket ?"}
    F3 -->|Yes| R3["429 THROTTLE_OR_DEDUPLICATE_TICKET_STORM"]
    F3 -->|No| F4{"F4 High Risk or Cost or TTL Exceeded or Approval Missing ?"}
    F4 -->|Yes| R4["202 ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL"]
    F4 -->|No| F5{"F5 Standard Catalog Path Valid ?"}
    F5 -->|Yes| R5["200 EXECUTE_AUTO_FULFILLMENT_WITH_CMDB_AUDIT"]
```

## 14) Mermaid: Weekly Deflection and TCO Governance Loop

```mermaid
flowchart LR
    OPS["Ticket and Fulfillment Telemetry<br/>Deflection and Escalation"] --> KPI["Weekly KPI Review<br/>Cost, Latency, Approval SLA"]
    KPI --> POLICY["Policy Tuning<br/>SoD, TTL, Rate Budget, Idempotency"]
    POLICY --> CAPACITY["Capacity and Connector Plan<br/>Seat and Ticket Crossover Tracking"]
    CAPACITY --> RELEASE["Release and Runbook Update<br/>Replay and Audit Evidence"]
    RELEASE --> OPS
```

## 15) Enterprise Operating Model and Governance Handoff

Define four ownership lanes: helpdesk operations, identity governance, platform engineering, and service integration engineering. Helpdesk owns service outcomes, identity governance owns approval policy and SoD integrity, platform engineering owns reliability and cost controls, and integration engineering owns connector contracts and retry semantics.

Operating committees should meet on a fixed weekly cadence with one shared evidence packet. Required evidence includes policy-hit distributions (F1-F5), approval SLA percentiles, duplicate suppression quality, and exception queue aging by ticket class.

Escalation policy must be explicit. A ticket can transition from automation to HITL, but cannot bypass identity or SoD boundaries due to queue pressure. This protects both compliance posture and long-term trust in automation outcomes.

Governance should separate policy exceptions from platform defects. Exceptions represent intentional business decisions; defects represent engineering failures. Treating them differently improves remediation speed and audit clarity.

Adopt a replay-first incident model. Every high-impact incident should be reproducible with immutable request and decision context. Replayability is critical for reducing time-to-explain to both auditors and executives.

Keep connector-level changes behind contract tests and rollout windows. Frequent unmanaged connector drift creates hidden breakage and inflated escalation loads.

For global enterprises, enforce region-specific legal and approval overlays while keeping core guardrail logic centralized. This balances local regulation with platform consistency.

Establish a quarterly control-efficacy review: measure whether policies reduce risk without suppressing acceptable automation volume, then tune thresholds with documented rationale.

Introduce an operating budget for policy debt. If deferred guardrail improvements exceed the budget ceiling, freeze scope expansion until debt is reduced.

Make architecture and operations accountable to one objective scorecard so cost, risk, and delivery speed are optimized together rather than traded off invisibly.

Add identity-trust KPIs to frontline operations reporting, such as OBO propagation integrity, approval-chain closure rate, and unauthorized-request block ratio. When these are reviewed alongside ticket closure time, teams are less likely to sacrifice compliance controls during peak load.

Create a cross-system fulfillment consistency audit: the same ticket should converge across ITSM, directory, endpoint management, and audit records within a defined window. Persistent divergence should automatically trigger fulfillment freeze and manual review to avoid silent entitlement drift.

Before regional rollout, run shift-based exercises instead of daytime-only drills. Include night operations, cross-time-zone approvals, regional failover, and connector throttling so policy behavior remains stable and explainable under worst-case conditions.

## 16) Verified 3-Year TCO Ledger

| Pattern | Platform, Inference, and Connector Plane | SaaS Licensing and Ticket Processing | Identity Governance, Approval, and Audit Plane | L2 Escalation and Ops Toil | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $0.680M | $0.560M | $0.410M | $0.150M | $1.800M (1.00x) |
| B | $0.890M | $0.720M | $0.400M | $0.240M | $2.250M (1.25x) |
| C | $1.190M | $0.690M | $0.390M | $0.340M | $2.610M (1.45x) |
| D | $0.540M | $1.180M | $0.290M | $1.050M | $3.060M (1.70x) |

Ticket and seat crossover interpretation: Pattern B remains attractive for rapid launch and moderate complexity, but above about `18,000` complex multi-turn tickets per month, connector and message economics compress its advantage. Pattern C can fit organizations deeply standardized on one ITSM stack, but fulfiller-seat uplift and cross-platform orchestration gaps increase long-term cost. Pattern D appears cheaper in platform line items but loses heavily in escalation and rework.

Finance reviews should include counterfactual lines for blocked incidents, bypassed approvals, and duplicate-ticket storms avoided by policy controls. This prevents undercounting of risk-adjusted savings.

Keep all TCO assumptions versioned and linked to observed monthly metrics so procurement and architecture decisions can be recalibrated with evidence rather than static estimates.

Institutionalize hidden-cost visualization: quantify blocked duplicate executions, prevented privilege abuses, and preempted ticket storms each month, then map them to avoided business loss. This helps leadership treat the control plane as a risk-reduction engine rather than a pure overhead center.

Define explicit architecture migration triggers. When approval backlog, escalation ratio, or unit ticket cost breaches thresholds for multiple cycles, the platform should enter formal re-evaluation automatically rather than waiting for ad hoc discussion.

## 17) Five-Step Rollout Guide

Step 1: establish deterministic policy and identity guardrails with shadow decisions and no autonomous privileged fulfillment.  
Step 2: onboard standard low-risk catalog actions with strict idempotency and budget controls.  
Step 3: activate approval-integrated high-risk workflows with explicit SLA and fallback lanes.  
Step 4: optimize cross-system orchestration, replay diagnostics, and deflection economics.  
Step 5: scale to regional operating units with policy overlays and shared governance scorecards.

Each step should have hard promotion gates for deflection quality, approval integrity, and replay completeness. Teams should not advance purely on throughput improvements.

Define rollback artifacts for every step: policy snapshot, connector version map, replay fixtures, and on-call response updates. Recovery speed depends on pre-committed rollback clarity.

Use monthly drift reviews to detect contract and workflow divergence before it manifests as escalations. Small drift corrections are cheaper than periodic large rewrites.

Keep backlog prioritization tied to quantified operating pain (escalation minutes, duplicate suppression failures, approval aging) rather than anecdotal urgency.

Adopt explicit change windows for ticket-schema and connector modifications to reduce cross-team blast radius.

Create a standing readiness gate for expansion: no new domain rollout if unresolved policy debt exceeds an agreed threshold.

Require post-release reconciliations within seven days to map forecast variance into policy, capacity, and process adjustments.

Bind the five-step rollout to organizational readiness gates: role training completion, on-call runbook refresh, incident drills, and replay quality checks. Feature expansion without capability readiness usually converts directly into uncontrolled manual load during peaks.

Maintain an automation fallback map that classifies actions into auto-revert, manual-revert, and dual-approval revert categories. Clear rollback semantics materially improve both recovery speed and stakeholder confidence during incident windows.

## 18) Good Fit, Not For, and Readiness Checklist

**Good fit:** enterprises with mixed ITSM estates, strict identity governance requirements, and sustained ticket volume where both cost and audit integrity matter.  
**Not for:** small teams with low ticket entropy and no regulatory pressure on delegated identity and approval evidence.

Readiness should be evaluated on four dimensions: identity binding quality, policy determinism, orchestration resilience, and financial observability. Weakness in any one dimension can invalidate scale assumptions.

Before go-live, verify that privileged and high-cost requests cannot bypass HITL approval even under surge conditions.

Ensure every autonomous fulfillment action is traceable to requester identity, policy version, approval state, and final system mutation.

Validate that duplicate suppression and tenant-budget throttling are measured and alertable, not only configured.

Document explicit break-glass paths with strict time limits and post-incident review obligations.

Maintain regional legal overlays as configuration, not hard-coded forks, to preserve maintainability.

Track lock-in pressure continuously and protect portability boundaries at gateway and workflow layers.

Use red/amber/green scorecards with named owners and closure timelines for every readiness item.

Require quarterly executive review of cost crossover movement and policy efficacy trends to keep architecture direction aligned with business risk appetite.

Link readiness checkpoints to vendor contract terms, including audit data retention windows, approval evidence exportability, connector support windows, and cross-region resilience commitments. Architecture intent must be enforceable in commercial and compliance governance artifacts.

Adopt a recurring exit-drill program: at least twice per year, validate time-to-migrate to fallback patterns, data reconciliation steps, and temporary risk windows. Regular drills reduce lock-in negotiation pressure and improve emergency switching confidence.
