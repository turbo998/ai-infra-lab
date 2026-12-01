# Enterprise AP Three-Way Match and Order-to-Cash Finance Operations Agent Selection FAQ (Foundry + CU + Durable + ERP MCP)

## 1) Executive Summary

In enterprise finance shared services, `accounts payable three-way matching (PO + goods receipt + supplier invoice)` and `order-to-cash cash application` are not simple extraction tasks. They are coupled control systems that must align business policy, fraud prevention, identity boundaries, deterministic ERP write behavior, and audit-grade evidence replay. Many programs show fast pilot gains, then fail under scale with duplicate vouchers, reconciliation drift, unverified bank-account changes, approval bypasses, and retry-induced posting conflicts.

The recommended baseline is **Pattern A (`$1.900M / 1.00x`)**: `Azure AI Foundry + Azure AI Content Understanding + Durable Functions + APIM ERP MCP`. This architecture keeps extraction, matching, decisioning, execution, and audit in one governable chain. Compared with agentic RPA-heavy paths, broad low-code expansion, or stateless script posting, Pattern A provides better long-run operating stability and finance control integrity.

## 2) Business Scenario and Boundary Conditions

Target environment: `25,000+` employees, `15` legal entities, `8` major settlement currencies, annual invoice volume `500k+`, and mixed ERP landscape across `SAP S/4HANA`, `Dynamics 365 F&O`, and `Oracle ERP / NetSuite`.  
Target outcome: increase auto-post rates, shorten invoice-to-voucher cycle time, reduce fraud/rework losses, and preserve SOX-compliant traceability.

Critical boundaries include:
- heterogeneous supplier layouts and field conventions;
- delayed goods-receipt updates across regions;
- price/quantity/tax tolerances that require segmented policies;
- elevated BEC risk during vendor bank-account changes;
- month-end ERP API pressure and retry storms.

Without explicit deterministic guard priority, teams frequently oscillate between throughput goals and control goals, producing unpredictable runtime behavior and weak audit defensibility.

## 3) Four Mainstream Architecture Patterns

### 3.1 Pattern A (Recommended): Azure AI Foundry + Azure AI Content Understanding + Durable Functions + APIM ERP MCP

Pattern A enforces an API-first control plane with saga state, idempotency ledger behavior, and explainable policy transitions. Content Understanding provides field outputs and confidence, Foundry Agent orchestrates matching logic, Durable Functions handles retry and compensation state, and APIM ERP MCP centralizes delegated identity, quota, and evidence controls. It is the strongest fit for long-lived cross-ERP finance platforms.

### 3.2 Pattern B: UiPath/Automation Anywhere Agentic RPA

Pattern B is practical when legacy ERP flows are still GUI-centric or API coverage is incomplete. It can reduce manual effort quickly, but scaling introduces rising license cost, selector drift maintenance, and exception fragility. As invoice volume and branch complexity grow, TCO can exceed API-first alternatives.

### 3.3 Pattern C: Power Automate + AI Builder + Copilot for Finance

Pattern C enables fast analyst-facing rollout in Outlook/Excel-centered workflows with low initial change friction. Under sustained high volume, AI Builder unit economics and multi-entity custom governance complexity become material constraints. Without strong idempotency and replay controls, accountability remains highly manual.

### 3.4 Pattern D (Anti-Pattern): Stateless OCR/VLM Scripts with Direct ERP Writes

Pattern D appears low-cost initially, but critical controls are fragmented across scripts: no saga state, no deterministic idempotency protection, no unified approval gate, and no consistent evidence model. Under retries, concurrency, and master-data changes, this pattern commonly causes duplicate postings, fraud exposure, and audit failures.

## 4) End-to-End Reference Layering

Recommended six-layer decomposition:
1. **Intake Layer**: shared mailbox, supplier portal, EDI;
2. **Document Intelligence Layer**: invoice/PO/receipt extraction plus confidence;
3. **Policy Decision Layer**: three-way match, tolerance evaluation, approval routing;
4. **Execution Control Layer**: ERP API calls, idempotency lock, retries, compensation;
5. **Identity and Risk Layer**: delegated principal enforcement, SoD checks, IBAN verification;
6. **Observability and Audit Layer**: metrics, logs, evidence, replay, postmortems.

This model binds automation speed to control integrity. Every posted voucher can be traced through source fields, decision branch, approval context, API response summary, and final ERP posting artifact.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: Foundry + CU + Durable + APIM MCP | Pattern B: UiPath/Automation Anywhere Agentic RPA | Pattern C: Power Automate + AI Builder + Copilot for Finance | Pattern D: Stateless Script Bot (Anti-Pattern) |
|---|---|---|---|---|
| 1) Three-way-match auto-processing rate (L1/L2) | `61%–72%` | `52%–63%` | `48%–60%` | `26%–38%` |
| 2) Invoice extraction confidence stability (P95) | `0.90–0.97` | `0.84–0.94` | `0.82–0.93` | `0.68–0.88` |
| 3) Duplicate-posting prevention rate | `98.5%–99.6%` | `95.0%–98.0%` | `94.0%–97.5%` | `70.0%–88.0%` |
| 4) Bank-account-change fraud blocking coverage | `96%–99%` | `88%–95%` | `84%–93%` | `42%–70%` |
| 5) Variance-escalation precision | `93%–98%` | `86%–94%` | `82%–92%` | `55%–80%` |
| 6) ERP idempotent write consistency (after retries) | `99.5%+` | `97.0%–99.0%` | `96.0%–98.5%` | `88.0%–95.0%` |
| 7) Finance audit replay completeness | `95%–99%` | `85%–94%` | `82%–92%` | `50%–75%` |
| 8) Month-end API elasticity governance | High | Medium | Medium | Low |
| 9) Day-2 platform operations burden | `1.10 FTE` | `1.70 FTE` | `1.55 FTE` | `2.90 FTE` |
| 10) Time to stable production | `10–14 weeks` | `8–12 weeks` | `6–10 weeks` | `4–8 weeks (high rework)` |
| 11) Cost volatility under invoice growth | Low | Medium-high | High | Very high |
| 12) 3-Year TCO | `$1.900M (1.00x)` | `$2.375M (1.25x)` | `$2.660M (1.40x)` | `$3.230M (1.70x)` |

Pattern B and Pattern C can accelerate early rollout in constrained contexts, but as enterprises expand across entities and controls, Pattern A usually delivers stronger long-run governance economics. Pattern D remains the highest-risk choice over time.

## 6) Recommendation and Anti-Pattern Warnings

Recommendations:
- **Recommendation 1**: keep identity, fraud, idempotency, and audit in the main automation path;
- **Recommendation 2**: make matching and posting decisions replayable and explainable;
- **Recommendation 3**: require out-of-band treasury verification for bank-account changes.

Anti-pattern warnings:
- shared high-privilege ERP credentials for direct posting;
- tolerance changes without version control and rollback windows;
- retry loops without idempotency locks;
- detached approval state from posting execution;
- exception handling only through manual email forwarding.

These approaches may improve superficial throughput briefly, but they create material control and audit risk.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (governance first)**: finalize SoD mapping, approval matrix, tolerance policy, IBAN-change process, ERP permission boundaries, and posting field lineage.  
**Day 1 (controlled automation)**: deploy extraction-to-posting closed loop with idempotency lock, compensation, and baseline metrics.  
**Day 2 (scaled operations)**: expand by entity and supplier risk tier with weekly policy review and monthly audit regression.

Each phase should have hard promotion gates: auto-post rate, escalation rate, duplicate rate, fraud-block rate, and evidence completeness. Expansion should pause when any gate fails.

## 8) Architect Decision FAQs (Q1-Q6)

Q1: Why keep matching decisions and posting execution in one chain? Split control creates state divergence under retries and concurrency.

Q2: When is agentic RPA the right choice? When critical ERP actions are still UI-bound and API coverage is not yet available.

Q3: How should tolerance thresholds be tuned? Segment by vendor quality, material class, currency volatility, and historical variance; start conservative and tune incrementally.

Q4: Why require out-of-band verification for IBAN changes? BEC patterns can mimic trusted channels; independent treasury confirmation is required.

Q5: Does controller approval hurt throughput? It adds selective latency, but threshold-based routing and batching can preserve throughput while lowering high-impact loss risk.

Q6: How to balance confidence and automation rate? Route low-confidence extraction to HITL rather than forcing full auto-post behavior.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class ApPostingDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    erp_system: str


class ApThreeWayMatchPostingGuard:
    MIN_EXTRACTION_CONFIDENCE = 0.88
    APPROVED_ERP_SYSTEMS = {
        "SAP_S4HANA",
        "DYNAMICS365_FO",
        "ORACLE_ERP",
        "NETSUITE",
    }
    APPROVED_INVOICE_CHANNELS = {
        "EMAIL_PDF",
        "EDI",
        "SUPPLIER_PORTAL",
        "SHARED_SERVICE_SCAN",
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
    def evaluate_ap_posting(
        cls,
        *,
        request_id: object,
        tenant_id: object,
        region: object,
        erp_system: object,
        invoice_channel: object,
        delegated_erp_principal_present: object,
        sod_maker_checker_conflict: object,
        vendor_bank_iban_changed: object,
        out_of_band_treasury_verified: object,
        duplicate_invoice_hash_detected: object,
        fiscal_period_open: object,
        po_and_goods_receipt_matched: object,
        erp_api_quota_remaining: object,
        saga_idempotency_lock_active: object,
        price_variance_pct: object,
        max_tolerance_pct: object,
        invoice_amount_usd: object,
        max_auto_post_usd: object,
        field_extraction_confidence: object,
        controller_approval_required: object,
        controller_approval_verified: object,
    ) -> ApPostingDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(region, "region")
        erp = cls._validate_non_empty_str(erp_system, "erp_system")
        ch = cls._validate_non_empty_str(invoice_channel, "invoice_channel")

        principal_present = cls._validate_bool(delegated_erp_principal_present, "delegated_erp_principal_present")
        sod_conflict = cls._validate_bool(sod_maker_checker_conflict, "sod_maker_checker_conflict")
        iban_changed = cls._validate_bool(vendor_bank_iban_changed, "vendor_bank_iban_changed")
        treasury_verified = cls._validate_bool(out_of_band_treasury_verified, "out_of_band_treasury_verified")
        duplicate_hash = cls._validate_bool(duplicate_invoice_hash_detected, "duplicate_invoice_hash_detected")
        period_open = cls._validate_bool(fiscal_period_open, "fiscal_period_open")
        gr_matched = cls._validate_bool(po_and_goods_receipt_matched, "po_and_goods_receipt_matched")
        saga_lock = cls._validate_bool(saga_idempotency_lock_active, "saga_idempotency_lock_active")
        approval_required = cls._validate_bool(controller_approval_required, "controller_approval_required")
        approval_verified = cls._validate_bool(controller_approval_verified, "controller_approval_verified")

        quota_remaining = cls._validate_int(erp_api_quota_remaining, "erp_api_quota_remaining", minimum=0, maximum=1000000)
        variance_pct = cls._validate_float(price_variance_pct, "price_variance_pct", minimum=0.0, maximum=100.0)
        tolerance_pct = cls._validate_float(max_tolerance_pct, "max_tolerance_pct", minimum=0.0, maximum=100.0)
        amount_usd = cls._validate_float(invoice_amount_usd, "invoice_amount_usd", minimum=0.0, maximum=1000000000.0)
        max_auto_post = cls._validate_float(max_auto_post_usd, "max_auto_post_usd", minimum=0.0, maximum=1000000000.0)
        extraction_confidence = cls._validate_float(field_extraction_confidence, "field_extraction_confidence", minimum=0.0, maximum=1.0)

        if approval_verified and (not approval_required):
            raise ValueError("controller_approval_verified requires controller_approval_required=True")
        if treasury_verified and (not iban_changed):
            raise ValueError("out_of_band_treasury_verified requires vendor_bank_iban_changed=True")
        if erp not in cls.APPROVED_ERP_SYSTEMS:
            raise ValueError("erp_system not supported")
        if ch not in cls.APPROVED_INVOICE_CHANNELS:
            raise ValueError("invoice_channel not supported")

        # F1
        if (
            (not principal_present)
            or sod_conflict
            or (iban_changed and (not treasury_verified))
            or (erp not in cls.APPROVED_ERP_SYSTEMS)
        ):
            return ApPostingDecision(
                http_status=403,
                action="BLOCK_UNVERIFIED_IBAN_CHANGE_OR_SOD_VIOLATION",
                reasons=("identity_or_sod_or_iban_guard_violation",),
                request_id=req_id,
                erp_system=erp,
            )

        # F2
        if duplicate_hash or (not period_open) or (not gr_matched):
            return ApPostingDecision(
                http_status=422,
                action="REJECT_DUPLICATE_INVOICE_OR_UNMATCHED_RECEIPT",
                reasons=("duplicate_or_period_or_three_way_match_violation",),
                request_id=req_id,
                erp_system=erp,
            )

        # F3
        if (quota_remaining <= 0) or saga_lock:
            return ApPostingDecision(
                http_status=429,
                action="THROTTLE_ERP_API_QUOTA_OR_ACTIVE_SAGA_LOCK",
                reasons=("quota_or_idempotency_lock_guard",),
                request_id=req_id,
                erp_system=erp,
            )

        # F4
        variance_exceeded = variance_pct > tolerance_pct
        amount_exceeded = amount_usd > max_auto_post
        confidence_low = extraction_confidence < cls.MIN_EXTRACTION_CONFIDENCE
        approval_missing = approval_required and (not approval_verified)
        if variance_exceeded or amount_exceeded or confidence_low or approval_missing:
            return ApPostingDecision(
                http_status=202,
                action="ESCALATE_CONTROLLER_HITL_VARIANCE_REVIEW",
                reasons=("variance_or_amount_or_confidence_or_approval_gate",),
                request_id=req_id,
                erp_system=erp,
            )

        # F5
        return ApPostingDecision(
            http_status=200,
            action="POST_IDEMPOTENT_ERP_VOUCHER_WITH_AUDIT_TRAIL",
            reasons=("all_controls_satisfied",),
            request_id=req_id,
            erp_system=erp,
        )


if __name__ == "__main__":
    base = dict(
        request_id="ap-req-001",
        tenant_id="contoso",
        region="eastus2",
        erp_system="SAP_S4HANA",
        invoice_channel="EMAIL_PDF",
        delegated_erp_principal_present=True,
        sod_maker_checker_conflict=False,
        vendor_bank_iban_changed=False,
        out_of_band_treasury_verified=False,
        duplicate_invoice_hash_detected=False,
        fiscal_period_open=True,
        po_and_goods_receipt_matched=True,
        erp_api_quota_remaining=20,
        saga_idempotency_lock_active=False,
        price_variance_pct=1.8,
        max_tolerance_pct=2.5,
        invoice_amount_usd=45000.0,
        max_auto_post_usd=100000.0,
        field_extraction_confidence=0.96,
        controller_approval_required=False,
        controller_approval_verified=False,
    )

    ok = ApThreeWayMatchPostingGuard.evaluate_ap_posting(**base)
    assert ok.http_status == 200 and ok.action == "POST_IDEMPOTENT_ERP_VOUCHER_WITH_AUDIT_TRAIL"

    f4_variance = ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "price_variance_pct": 3.2})
    assert f4_variance.http_status == 202 and f4_variance.action == "ESCALATE_CONTROLLER_HITL_VARIANCE_REVIEW"

    f4_amount = ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "invoice_amount_usd": 250000.0, "max_auto_post_usd": 100000.0})
    assert f4_amount.http_status == 202 and f4_amount.action == "ESCALATE_CONTROLLER_HITL_VARIANCE_REVIEW"

    f4_confidence = ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "field_extraction_confidence": 0.72})
    assert f4_confidence.http_status == 202 and f4_confidence.action == "ESCALATE_CONTROLLER_HITL_VARIANCE_REVIEW"

    f4_approval = ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "controller_approval_required": True, "controller_approval_verified": False})
    assert f4_approval.http_status == 202 and f4_approval.action == "ESCALATE_CONTROLLER_HITL_VARIANCE_REVIEW"

    f3 = ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "erp_api_quota_remaining": 0})
    assert f3.http_status == 429 and f3.action == "THROTTLE_ERP_API_QUOTA_OR_ACTIVE_SAGA_LOCK"

    f2 = ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "duplicate_invoice_hash_detected": True})
    assert f2.http_status == 422 and f2.action == "REJECT_DUPLICATE_INVOICE_OR_UNMATCHED_RECEIPT"

    f1_iban = ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "vendor_bank_iban_changed": True, "out_of_band_treasury_verified": False})
    assert f1_iban.http_status == 403 and f1_iban.action == "BLOCK_UNVERIFIED_IBAN_CHANGE_OR_SOD_VIOLATION"

    f1_precedence = ApThreeWayMatchPostingGuard.evaluate_ap_posting(
        **{
            **base,
            "delegated_erp_principal_present": False,
            "duplicate_invoice_hash_detected": True,
            "erp_api_quota_remaining": 0,
            "price_variance_pct": 5.0,
        }
    )
    assert f1_precedence.http_status == 403 and f1_precedence.action == "BLOCK_UNVERIFIED_IBAN_CHANGE_OR_SOD_VIOLATION"

    try:
        ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "erp_api_quota_remaining": True})
        raise AssertionError("expected bool-as-int ValueError")
    except ValueError:
        pass

    try:
        ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "price_variance_pct": float("nan")})
        raise AssertionError("expected NaN ValueError")
    except ValueError:
        pass

    try:
        ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "controller_approval_required": False, "controller_approval_verified": True})
        raise AssertionError("expected approval invariant ValueError")
    except ValueError:
        pass

    try:
        ApThreeWayMatchPostingGuard.evaluate_ap_posting(**{**base, "vendor_bank_iban_changed": False, "out_of_band_treasury_verified": True})
        raise AssertionError("expected treasury invariant ValueError")
    except ValueError:
        pass
```

## 10) Policy Baseline (JSON)

```json
{
  "policy_name": "ap_three_way_match_finance_posting_policy",
  "version": "2026-12-02",
  "mode": "enforced",
  "tenant_scope": "finance_shared_services",
  "controls": {
    "identity": {
      "delegated_erp_principal_required": true,
      "sod_maker_checker_conflict_block": true,
      "approved_erp_systems": [
        "SAP_S4HANA",
        "DYNAMICS365_FO",
        "ORACLE_ERP",
        "NETSUITE"
      ]
    },
    "fraud_prevention": {
      "vendor_bank_iban_change_requires_out_of_band_treasury_verification": true,
      "controller_approval_required_when_auto_post_threshold_exceeded": true
    },
    "matching": {
      "three_way_match_required": true,
      "duplicate_invoice_hash_block": true,
      "fiscal_period_open_required": true,
      "max_tolerance_pct": 2.5,
      "max_auto_post_usd": 100000.0,
      "min_extraction_confidence": 0.88
    },
    "runtime": {
      "erp_api_quota_guard_enabled": true,
      "saga_idempotency_lock_enabled": true,
      "decision_chain": ["F1", "F2", "F3", "F4", "F5"]
    }
  },
  "actions": {
    "F1": "BLOCK_UNVERIFIED_IBAN_CHANGE_OR_SOD_VIOLATION",
    "F2": "REJECT_DUPLICATE_INVOICE_OR_UNMATCHED_RECEIPT",
    "F3": "THROTTLE_ERP_API_QUOTA_OR_ACTIVE_SAGA_LOCK",
    "F4": "ESCALATE_CONTROLLER_HITL_VARIANCE_REVIEW",
    "F5": "POST_IDEMPOTENT_ERP_VOUCHER_WITH_AUDIT_TRAIL"
  }
}
```

## 11) Observability and Audit Correlation (KQL)

```kql
let posting = ItFinanceApPostingLogs
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, ErpSystem, InvoiceChannel, RequestId, GuardAction, HttpStatus, PriceVariancePct, FieldExtractionConfidence, InvoiceAmountUsd
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinErpSystem = tostring(ErpSystem)
| extend JoinInvoiceChannel = tostring(InvoiceChannel);
let audit = ErpVoucherAuditTrail
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, ErpSystem, InvoiceChannel, RequestId, VoucherId, ReplayDetected, PostingResult
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinErpSystem = tostring(ErpSystem)
| extend JoinInvoiceChannel = tostring(InvoiceChannel);
posting
| join kind=fullouter audit on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinErpSystem, JoinInvoiceChannel
| extend EffectiveTimeGenerated = coalesce(JoinTimeGenerated, JoinTimeGenerated1)
| extend EffectiveTenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend EffectiveRegion = coalesce(JoinRegion, JoinRegion1)
| extend EffectiveErpSystem = coalesce(JoinErpSystem, JoinErpSystem1)
| extend EffectiveInvoiceChannel = coalesce(JoinInvoiceChannel, JoinInvoiceChannel1)
| extend UnifiedRequestId = coalesce(RequestId, RequestId1)
| extend UnifiedGuardAction = coalesce(GuardAction, "UNKNOWN")
| extend UnifiedHttpStatus = toint(coalesce(HttpStatus, int(null)))
| extend UnifiedPriceVariancePct = todouble(coalesce(PriceVariancePct, real(null)))
| extend UnifiedFieldExtractionConfidence = todouble(coalesce(FieldExtractionConfidence, real(null)))
| extend UnifiedInvoiceAmountUsd = todouble(coalesce(InvoiceAmountUsd, real(null)))
| project-away JoinTimeGenerated, JoinTenantId, JoinRegion, JoinErpSystem, JoinInvoiceChannel, JoinTimeGenerated1, JoinTenantId1, JoinRegion1, JoinErpSystem1, JoinInvoiceChannel1, RequestId1, TimeGenerated1, TenantId1, Region1, ErpSystem1, InvoiceChannel1
| summarize
    total_requests = count(),
    blocked_f1 = countif(UnifiedGuardAction == "BLOCK_UNVERIFIED_IBAN_CHANGE_OR_SOD_VIOLATION"),
    rejected_f2 = countif(UnifiedGuardAction == "REJECT_DUPLICATE_INVOICE_OR_UNMATCHED_RECEIPT"),
    throttled_f3 = countif(UnifiedGuardAction == "THROTTLE_ERP_API_QUOTA_OR_ACTIVE_SAGA_LOCK"),
    escalated_f4 = countif(UnifiedGuardAction == "ESCALATE_CONTROLLER_HITL_VARIANCE_REVIEW"),
    auto_posted_f5 = countif(UnifiedGuardAction == "POST_IDEMPOTENT_ERP_VOUCHER_WITH_AUDIT_TRAIL"),
    p95_variance_pct = percentile(UnifiedPriceVariancePct, 95),
    avg_extraction_confidence = avg(UnifiedFieldExtractionConfidence),
    avg_invoice_amount_usd = avg(UnifiedInvoiceAmountUsd),
    replay_detected = countif(ReplayDetected == true),
    voucher_posted = countif(isnotempty(VoucherId)),
    failed_posting = countif(PostingResult == "FAILED")
  by EffectiveTimeGenerated, EffectiveTenantId, EffectiveRegion, EffectiveErpSystem, EffectiveInvoiceChannel
| extend f1_block_rate = blocked_f1 * 1.0 / max_of(total_requests, 1)
| extend f2_reject_rate = rejected_f2 * 1.0 / max_of(total_requests, 1)
| extend f3_throttle_rate = throttled_f3 * 1.0 / max_of(total_requests, 1)
| extend f4_escalation_rate = escalated_f4 * 1.0 / max_of(total_requests, 1)
| extend f5_auto_post_rate = auto_posted_f5 * 1.0 / max_of(total_requests, 1)
| extend replay_rate = replay_detected * 1.0 / max_of(total_requests, 1)
| extend voucher_post_success_rate = voucher_posted * 1.0 / max_of(total_requests, 1)
| order by EffectiveTimeGenerated desc
```

## 12) End-to-End Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    A["Business intake<br/>Shared-service mailbox / supplier portal / EDI"] --> B["Azure AI Content Understanding<br/>Invoice and PO extraction with confidence"]
    B --> C["Azure AI Foundry Agent<br/>3-way matching orchestration and explainable decisions"]
    C --> D["Durable Functions Saga<br/>State machine, retry compensation, idempotency lock"]
    D --> E["APIM ERP MCP Gateway<br/>Unified policy, quota, and audit controls"]
    E --> F["ERP systems<br/>SAP S/4HANA / Dynamics 365 F&O / Oracle ERP / NetSuite"]
    C --> G["Entra ID + SoD policy<br/>Delegated identity and maker-checker controls"]
    C --> H["Treasury verification service<br/>Out-of-band IBAN change verification"]
    D --> I["Finance audit lakehouse<br/>Voucher replay and compliance evidence"]
```

## 13) Decision Guard Chain (Mermaid)

```mermaid
flowchart TD
    S["Start AP/O2C request"] --> F1{"F1 Identity/SoD/IBAN guard pass?"}
    F1 -- "No" --> B1["403<br/>BLOCK_UNVERIFIED_IBAN_CHANGE_OR_SOD_VIOLATION"]
    F1 -- "Yes" --> F2{"F2 Duplicate/period/receipt match pass?"}
    F2 -- "No" --> B2["422<br/>REJECT_DUPLICATE_INVOICE_OR_UNMATCHED_RECEIPT"]
    F2 -- "Yes" --> F3{"F3 ERP quota/idempotency lock pass?"}
    F3 -- "No" --> B3["429<br/>THROTTLE_ERP_API_QUOTA_OR_ACTIVE_SAGA_LOCK"]
    F3 -- "Yes" --> F4{"F4 Variance/amount/confidence/controller approval pass?"}
    F4 -- "No" --> B4["202<br/>ESCALATE_CONTROLLER_HITL_VARIANCE_REVIEW"]
    F4 -- "Yes" --> F5["200<br/>POST_IDEMPOTENT_ERP_VOUCHER_WITH_AUDIT_TRAIL"]
```

## 14) Weekly Governance Feedback Loop (Mermaid)

```mermaid
flowchart LR
    A["Monday baseline review<br/>Finance shared service + platform team"] --> B["Metric collection<br/>Auto-post rate, escalation rate, duplicate rate, fraud-block rate"]
    B --> C["Variance analysis<br/>Segment by vendor, legal entity, region, and currency"]
    C --> D["Policy tuning<br/>Tolerance thresholds, auto-post cap, approval routing"]
    D --> E["Canary rollout<br/>Start at 10% invoice volume and expand gradually"]
    E --> F["Audit replay<br/>SOX evidence and failed-case postmortem"]
    F --> A
```

## 15) Enterprise Operating Model and Ownership

Production success depends on operational discipline rather than one-time launch speed. A three-tier model is recommended: finance shared services own policy semantics and exceptions; platform engineering owns runtime integrity and observability; internal control and audit own evidence quality and remediation governance.

Operational metrics should be balanced across four domains:  
**Efficiency** (cycle time, auto-post rate, escalation turnaround),  
**Quality** (error rate, rollback rate, duplicate rate),  
**Risk** (IBAN-change block rate, SoD block rate, high-risk escalation coverage),  
**Cost** (unit processing cost, manual review cost, platform run cost).  
Weekly governance must review all four domains together to prevent KPI-driven risk transfer.

Maintain three linked ledgers: policy version ledger, exception approval ledger, and incident replay ledger. This structure makes policy changes attributable, temporary overrides bounded, and failures explainable through a single evidence model.

## 16) 3-Year TCO Ledger and Crossover Interpretation

### 16.1 Cost Breakdown and Verification Table

| Pattern | Platform / Inference / Orchestration | SaaS Licensing / Bot / Processing | Governance / Approval / Audit | Incident Rework / Ops Toil | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A: Foundry + CU + Durable + APIM MCP | `$0.720M` | `$0.610M` | `$0.420M` | `$0.150M` | `$1.900M (1.00x)` |
| B: UiPath/Automation Anywhere Agentic RPA | `$1.080M` | `$0.675M` | `$0.400M` | `$0.220M` | `$2.375M (1.25x)` |
| C: Power Automate + AI Builder + Copilot for Finance | `$0.920M` | `$0.890M` | `$0.410M` | `$0.440M` | `$2.660M (1.40x)` |
| D: Stateless Script Bot Anti-Pattern | `$0.560M` | `$1.240M` | `$0.300M` | `$1.130M` | `$3.230M (1.70x)` |

### 16.2 Scale Crossover and Selection Logic

At lower volume with simple legal structures, Pattern C can accelerate adoption; where APIs are unavailable, Pattern B can be a valid transitional choice. Once annual volume exceeds `500k` invoices and multi-entity complexity rises, cost centers shift from build speed to governance and rework. At that inflection point, Pattern A usually outperforms through deterministic control flow, idempotent execution, and integrated evidence management.

Pattern D tends to become the most expensive option over three years due to incident rework, audit remediation, and fraud exposure.

## 17) Five-Step Rollout Guide

Step 1, **control baseline**: define SoD, IBAN verification, approval matrices, and threshold policy.  
Step 2, **minimum closed loop**: pilot a single legal entity with extraction-to-posting replayability.  
Step 3, **progressive expansion**: scale by legal entity and supplier risk tier only after control metrics pass.  
Step 4, **operational tuning**: institutionalize weekly policy tuning and monthly audit drills.  
Step 5, **platform replication**: reuse hardened controls for adjacent finance workflows.

The goal is controlled scale, not maximum short-term automation rate. Every phase should preserve rollback and accountability paths.

## 18) Good Fit / Not For / RAG Readiness Checklist

**Good fit**  
- Standardized AP/O2C process definitions and clear approval ownership.  
- Available ERP APIs with delegated identity support.  
- Joint operating ownership across finance and platform teams.  
- Acceptance of risk-tiered automation with mandatory escalation gates.

**Not for**  
- One-off project mindset without long-term operations ownership.  
- Poor supplier/master-data governance and no remediation capacity.  
- Requirement for zero human approval under all conditions.  
- Throughput-only optimization without audit and recovery planning.

**RAG readiness for finance policy assistance**  
- Structured, versioned finance policy and control corpus.  
- Machine-readable exception and approval taxonomy.  
- Role-based access trimming for knowledge retrieval.  
- Linked outputs across explanation, evidence references, and action logs.
