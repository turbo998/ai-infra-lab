# Third-Party Vendor Risk (TPRM) Security Questionnaire Agent Selection FAQ (Foundry + Purview + Entra B2B)

## 1) Executive Summary

When enterprise InfoSec, GRC, and Procurement teams manage `1,200+` third-party SaaS/AI vendors and answer `2,500+` inbound customer security questionnaires per year (`SIG`, `CAIQ`, `HECVAT`, `SOC 2 Type II`, `ISO 27001`, `DORA`, `EU AI Act`), the core challenge is not text generation speed. The challenge is **evidence traceability, controlled external release, deterministic attestation quality, and auditable approval accountability**. If the architecture cannot enforce NDA/B2B release controls, evidence freshness gates, sensitivity policy, and legal escalation in one chain, large programs drift into expired evidence reuse, unauthorized disclosure, and liability over-commitment.

Recommended Pattern A is `Azure AI Foundry Agent + Azure AI Search Citation-Grounded Evidence Vault + Microsoft Purview Sensitivity Label & Dynamic Watermark Gate + Entra B2B External Trust Portal` at **`$1.700M (1.00x)`** over three years.  
Alternatives: Pattern B (`OneTrust/Whistic/SecurityScorecard`) at **`$2.125M (1.25x)`**, Pattern C (`M365 Copilot + SharePoint + Purview DLP`) at **`$2.380M (1.40x)`**, and Pattern D (`shared-prompt unwatermarked spreadsheet emailing`) at **`$2.890M (1.70x)`**.  
Conclusion: Pattern A provides the strongest long-run balance among governance depth, release safety, and cost control.

## 2) Business Scenario and Boundary Conditions

Typical enterprise reality includes multi-entity legal structure, cross-region regulation, mixed customer industries, and concurrent compliance frameworks. The same vendor may be assessed under different customer obligations and release constraints within overlapping time windows. A large portion of questionnaire responses are not static facts; they depend on scope qualification, evidence version validity, legal wording, remediation status, and approval lineage.

Critical boundaries include:
- one response packet can map to multiple frameworks simultaneously;
- disclosure depth varies by customer contract and legal basis;
- evidence packs can have superseded, revoked, or expiring versions;
- custom indemnity wording can trigger legal escalation;
- long collaboration chains create attribution ambiguity without strict controls.

Therefore, the objective is not only better drafting but reliable proof of *why* a claim is valid, *when* it expires, and *who* approved external release.

## 3) Four Mainstream Architecture Patterns

### 3.1 Pattern A (Recommended): Foundry Agent + AI Search Evidence Vault + Purview Label/Watermark Gate + Entra B2B Trust Portal

Pattern A enforces an auditable release chain: generated responses must bind to evidence citations, external release must pass B2B identity and NDA checks, and output is automatically protected with sensitivity labeling and watermark controls. High-risk legal or security claims route to CISO/Legal HITL. This integrated governance model is designed for sustained enterprise-scale operations.

### 3.2 Pattern B: OneTrust / Whistic / SecurityScorecard Commercial TPRM SaaS

Pattern B offers mature exchange ecosystems and turnkey SIG/CAIQ templates with fast onboarding benefits. Constraints emerge at scale when per-vendor/per-questionnaire licensing rises, and deep custom integration with internal Purview/Entra policy controls can be less programmable than a cloud-native control plane.

### 3.3 Pattern C: M365 Copilot + SharePoint Compliance Library + Purview DLP

Pattern C is strong for internal analyst productivity and document collaboration workflows. It is weaker for deterministic external B2B release gates, strict attestation-expiration rejection, and high-volume programmatic verification across large question sets.

### 3.4 Pattern D (Anti-Pattern): Unisolated Shared-Prompt LLM and Unwatermarked Spreadsheet Emailing

Pattern D lacks tenant isolation, release controls, evidence freshness enforcement, and deterministic attestation checks. It can leak internal sensitive details, hallucinate contractual commitments, and propagate stale evidence, creating high legal and compliance exposure.

## 4) End-to-End Reference Layering

Recommended six-layer architecture:
1. **Intake Layer**: customer questionnaire channels, trust portal ingress, ticketing;
2. **Evidence Layer**: indexed control evidence, version state, citation anchors;
3. **Agentic Orchestration Layer**: question classification, framework mapping, response drafting;
4. **Release Control Layer**: NDA gate, B2B verification, sensitivity/watermark enforcement;
5. **Risk Approval Layer**: CISO/Legal escalation and signoff handling;
6. **Observability & Audit Layer**: telemetry, replay, release ledger, accountability timeline.

This decomposition aligns productivity with governance by design. Every released packet can be traced to source evidence, policy branch, approver, release channel, and timestamped audit trail.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: Foundry + AI Search + Purview + Entra B2B | Pattern B: OneTrust/Whistic/SecurityScorecard | Pattern C: M365 Copilot + SharePoint + Purview DLP | Pattern D: Shared Prompt + Spreadsheet Email (Anti-Pattern) |
|---|---|---|---|---|
| 1) First-draft usable response coverage | `68%–79%` | `61%–73%` | `52%–66%` | `35%–52%` |
| 2) Evidence citation traceability rate | `96%–99%` | `90%–96%` | `82%–92%` | `45%–70%` |
| 3) Expired evidence rejection rate | `97%–99%` | `90%–96%` | `78%–90%` | `30%–60%` |
| 4) Unauthorized NDA/B2B release block rate | `98%–99.5%` | `89%–95%` | `70%–85%` | `20%–45%` |
| 5) High-risk clause escalation precision | `92%–97%` | `85%–93%` | `74%–88%` | `40%–68%` |
| 6) Deterministic 300-question consistency pass rate | `94%–98%` | `86%–94%` | `72%–88%` | `38%–62%` |
| 7) Audit replay completeness | `95%–99%` | `87%–94%` | `76%–89%` | `35%–58%` |
| 8) Cross-entity regulatory consistency | High | Medium-high | Medium | Low |
| 9) Day-2 operations burden | `1.00 FTE` | `1.35 FTE` | `1.55 FTE` | `2.60 FTE` |
| 10) License/consumption volatility sensitivity | Low | Medium-high | High | Very high |
| 11) Multi-framework extensibility maintainability | High | Medium-high | Medium | Low |
| 12) 3-Year TCO | `$1.700M (1.00x)` | `$2.125M (1.25x)` | `$2.380M (1.40x)` | `$2.890M (1.70x)` |

Pattern B can win on exchange/network convenience in early rollout. Under high-volume, high-regulation operation, Pattern A usually outperforms on deterministic control quality and risk-adjusted economics. Pattern D remains structurally high risk.

## 6) Recommendation and Anti-Pattern Warnings

Recommendations:
- **Recommendation 1**: enforce response-evidence-approval-release binding as a single control unit.
- **Recommendation 2**: treat external release gates (B2B/NDA/sensitivity) as hard controls, not advisory workflow steps.
- **Recommendation 3**: automate freshness, scope, and legal-clause validation with auditable escalation.

Anti-pattern warnings:
- shared prompt spaces without isolation;
- unwatermarked external evidence sharing;
- no expiration/revocation gate on evidence;
- custom liability clauses released without legal review;
- bulk response generation without deterministic consistency checks.

These shortcuts trade short-term speed for long-term compliance and contractual risk.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (governance modeling)**: map framework controls, evidence classification, external release policy, B2B/NDA gate logic, and approval accountability.  
**Day 1 (closed-loop implementation)**: deploy citation-grounded drafting, risk gates, approval flow, and release-audit linkage.  
**Day 2 (scaled operations)**: expand by customer segment and framework class with weekly policy review and quarterly regulatory regression checks.

Promotion gates per phase: citation traceability, expired-evidence rejection, unauthorized-release blocking, high-risk escalation precision, and replay completeness.

## 8) Architect Decision FAQs (Q1-Q6)

Q1: Why bind questionnaire claims to evidence anchors? Because regulated customers evaluate verifiability, not prose quality.

Q2: When is commercial TPRM SaaS preferred? When rapid exchange-network onboarding is the top priority and deep internal policy orchestration is secondary.

Q3: Why is M365 Copilot not equivalent to an external trust-release platform? It is optimized for internal collaboration, not deterministic external release governance.

Q4: Why require Purview sensitivity plus watermark controls? Visibility and releasability are different permissions; watermark and label controls reduce secondary distribution risk.

Q5: When must CISO/Legal review be mandatory? For low-confidence grounding, custom indemnity clauses, and high-impact attestation claims.

Q6: How to balance speed and compliance? Automate low-risk standardized responses while deterministically escalating high-risk disclosures.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class VendorRiskDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    framework: str


class VendorRiskEvidenceAttestationGuard:
    MIN_GROUNDING_CONFIDENCE = 0.90
    SUPPORTED_FRAMEWORKS = {
        "SOC2_TYPE2",
        "ISO_27001",
        "SIG_CORE",
        "CAIQ_V4",
        "DORA_ICT",
        "EU_AI_ACT",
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
    def evaluate_vendor_attestation(
        cls,
        *,
        request_id: object,
        tenant_id: object,
        region: object,
        framework: object,
        vendor_id: object,
        questionnaire_channel: object,
        entra_b2b_principal_verified: object,
        external_b2b_release: object,
        mutual_nda_verified: object,
        purview_internal_only_restricted: object,
        evidence_age_days: object,
        max_evidence_age_days: object,
        citation_span_verified: object,
        control_scope_matched: object,
        batch_quota_remaining: object,
        evidence_pack_lock_active: object,
        grounding_confidence: object,
        custom_indemnity_clause_detected: object,
        ciso_signoff_required: object,
        ciso_signoff_verified: object,
    ) -> VendorRiskDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(region, "region")
        frm = cls._validate_non_empty_str(framework, "framework")
        _ = cls._validate_non_empty_str(vendor_id, "vendor_id")
        _ = cls._validate_non_empty_str(questionnaire_channel, "questionnaire_channel")

        principal_ok = cls._validate_bool(entra_b2b_principal_verified, "entra_b2b_principal_verified")
        external_release = cls._validate_bool(external_b2b_release, "external_b2b_release")
        nda_ok = cls._validate_bool(mutual_nda_verified, "mutual_nda_verified")
        purview_internal_only = cls._validate_bool(purview_internal_only_restricted, "purview_internal_only_restricted")
        citation_ok = cls._validate_bool(citation_span_verified, "citation_span_verified")
        scope_ok = cls._validate_bool(control_scope_matched, "control_scope_matched")
        evidence_lock = cls._validate_bool(evidence_pack_lock_active, "evidence_pack_lock_active")
        custom_clause = cls._validate_bool(custom_indemnity_clause_detected, "custom_indemnity_clause_detected")
        signoff_required = cls._validate_bool(ciso_signoff_required, "ciso_signoff_required")
        signoff_verified = cls._validate_bool(ciso_signoff_verified, "ciso_signoff_verified")

        age_days = cls._validate_int(evidence_age_days, "evidence_age_days", minimum=0, maximum=3650)
        max_age_days = cls._validate_int(max_evidence_age_days, "max_evidence_age_days", minimum=1, maximum=3650)
        batch_quota = cls._validate_int(batch_quota_remaining, "batch_quota_remaining", minimum=0, maximum=1000000)
        confidence = cls._validate_float(grounding_confidence, "grounding_confidence", minimum=0.0, maximum=1.0)

        if frm not in cls.SUPPORTED_FRAMEWORKS:
            raise ValueError("framework not supported")
        if signoff_verified and (not signoff_required):
            raise ValueError("ciso_signoff_verified requires ciso_signoff_required=True")
        if nda_ok and (not external_release):
            raise ValueError("mutual_nda_verified requires external_b2b_release=True")

        # F1
        if (not principal_ok) or (external_release and (not nda_ok)) or purview_internal_only:
            return VendorRiskDecision(
                http_status=403,
                action="BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK",
                reasons=("b2b_identity_or_nda_or_purview_release_violation",),
                request_id=req_id,
                framework=frm,
            )

        # F2
        if (age_days > max_age_days) or (not citation_ok) or (not scope_ok):
            return VendorRiskDecision(
                http_status=422,
                action="REJECT_EXPIRED_ATTESTATION_OR_UNGROUNDED_CLAIM",
                reasons=("evidence_age_or_citation_or_scope_violation",),
                request_id=req_id,
                framework=frm,
            )

        # F3
        if (batch_quota <= 0) or evidence_lock:
            return VendorRiskDecision(
                http_status=429,
                action="THROTTLE_QUESTIONNAIRE_BATCH_QUOTA_OR_EVIDENCE_LOCK",
                reasons=("batch_quota_or_evidence_lock_violation",),
                request_id=req_id,
                framework=frm,
            )

        # F4
        if (confidence < cls.MIN_GROUNDING_CONFIDENCE) or custom_clause or (signoff_required and (not signoff_verified)):
            return VendorRiskDecision(
                http_status=202,
                action="ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW",
                reasons=("confidence_or_custom_clause_or_signoff_violation",),
                request_id=req_id,
                framework=frm,
            )

        # F5
        return VendorRiskDecision(
            http_status=200,
            action="RELEASE_WATERMARKED_EVIDENCE_ATTESTATION_WITH_AUDIT_TRAIL",
            reasons=("all_controls_satisfied",),
            request_id=req_id,
            framework=frm,
        )


if __name__ == "__main__":
    base = dict(
        request_id="tprm-req-001",
        tenant_id="contoso",
        region="westeurope",
        framework="SOC2_TYPE2",
        vendor_id="vendor-123",
        questionnaire_channel="TRUST_PORTAL",
        entra_b2b_principal_verified=True,
        external_b2b_release=False,
        mutual_nda_verified=False,
        purview_internal_only_restricted=False,
        evidence_age_days=25,
        max_evidence_age_days=180,
        citation_span_verified=True,
        control_scope_matched=True,
        batch_quota_remaining=200,
        evidence_pack_lock_active=False,
        grounding_confidence=0.97,
        custom_indemnity_clause_detected=False,
        ciso_signoff_required=False,
        ciso_signoff_verified=False,
    )

    ok = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**base)
    assert ok.http_status == 200 and ok.action == "RELEASE_WATERMARKED_EVIDENCE_ATTESTATION_WITH_AUDIT_TRAIL"

    f4_confidence = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "grounding_confidence": 0.85})
    assert f4_confidence.http_status == 202 and f4_confidence.action == "ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW"

    f4_clause = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "custom_indemnity_clause_detected": True})
    assert f4_clause.http_status == 202 and f4_clause.action == "ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW"

    f4_signoff = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "ciso_signoff_required": True, "ciso_signoff_verified": False})
    assert f4_signoff.http_status == 202 and f4_signoff.action == "ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW"

    f3 = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "batch_quota_remaining": 0})
    assert f3.http_status == 429 and f3.action == "THROTTLE_QUESTIONNAIRE_BATCH_QUOTA_OR_EVIDENCE_LOCK"

    f2 = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "evidence_age_days": 365})
    assert f2.http_status == 422 and f2.action == "REJECT_EXPIRED_ATTESTATION_OR_UNGROUNDED_CLAIM"

    f1 = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "entra_b2b_principal_verified": False})
    assert f1.http_status == 403 and f1.action == "BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK"

    f1_precedence = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(
        **{
            **base,
            "entra_b2b_principal_verified": False,
            "evidence_age_days": 999,
            "batch_quota_remaining": 0,
            "grounding_confidence": 0.10,
        }
    )
    assert f1_precedence.http_status == 403 and f1_precedence.action == "BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK"

    try:
        VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "batch_quota_remaining": True})
        raise AssertionError("expected bool-as-int ValueError")
    except ValueError:
        pass

    try:
        VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "grounding_confidence": float("nan")})
        raise AssertionError("expected NaN ValueError")
    except ValueError:
        pass

    try:
        VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "ciso_signoff_required": False, "ciso_signoff_verified": True})
        raise AssertionError("expected ciso invariant ValueError")
    except ValueError:
        pass

    try:
        VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "external_b2b_release": False, "mutual_nda_verified": True})
        raise AssertionError("expected nda invariant ValueError")
    except ValueError:
        pass
```

## 10) Policy Baseline (JSON)

```json
{
  "policy_name": "vendor_risk_evidence_attestation_policy",
  "version": "2026-12-02",
  "mode": "enforced",
  "controls": {
    "f1": {
      "action": "BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK",
      "checks": [
        "entra_b2b_principal_verified",
        "external_b2b_release_requires_mutual_nda_verified",
        "purview_internal_only_restricted"
      ]
    },
    "f2": {
      "action": "REJECT_EXPIRED_ATTESTATION_OR_UNGROUNDED_CLAIM",
      "checks": [
        "evidence_age_days_lte_max_evidence_age_days",
        "citation_span_verified",
        "control_scope_matched"
      ]
    },
    "f3": {
      "action": "THROTTLE_QUESTIONNAIRE_BATCH_QUOTA_OR_EVIDENCE_LOCK",
      "checks": [
        "batch_quota_remaining",
        "evidence_pack_lock_active"
      ]
    },
    "f4": {
      "action": "ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW",
      "checks": [
        "grounding_confidence_gte_0_90",
        "custom_indemnity_clause_detected",
        "ciso_signoff_required_with_verified"
      ]
    },
    "f5": {
      "action": "RELEASE_WATERMARKED_EVIDENCE_ATTESTATION_WITH_AUDIT_TRAIL"
    }
  },
  "supported_frameworks": [
    "SOC2_TYPE2",
    "ISO_27001",
    "SIG_CORE",
    "CAIQ_V4",
    "DORA_ICT",
    "EU_AI_ACT"
  ]
}
```

## 11) Observability and Audit Correlation (KQL)

```kql
let responses = TprmQuestionnaireResponseLogs
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, Framework, VendorId, RequestId, GuardAction, HttpStatus, GroundingConfidence, EvidenceAgeDays
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinFramework = tostring(Framework)
| extend JoinVendorId = tostring(VendorId);
let audit = TprmEvidenceReleaseAudit
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, Framework, VendorId, RequestId, WatermarkApplied, NdaReleaseId, EscalationOwner
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinFramework = tostring(Framework)
| extend JoinVendorId = tostring(VendorId);
responses
| join kind=fullouter audit on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinFramework, JoinVendorId
| extend EffectiveTimeGenerated = coalesce(JoinTimeGenerated, JoinTimeGenerated1)
| extend EffectiveTenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend EffectiveRegion = coalesce(JoinRegion, JoinRegion1)
| extend EffectiveFramework = coalesce(JoinFramework, JoinFramework1)
| extend EffectiveVendorId = coalesce(JoinVendorId, JoinVendorId1)
| extend UnifiedRequestId = coalesce(RequestId, RequestId1)
| extend UnifiedGuardAction = coalesce(GuardAction, "UNKNOWN")
| extend UnifiedGroundingConfidence = todouble(coalesce(GroundingConfidence, real(null)))
| extend UnifiedEvidenceAgeDays = toint(coalesce(EvidenceAgeDays, int(null)))
| project-away JoinTimeGenerated, JoinTenantId, JoinRegion, JoinFramework, JoinVendorId, JoinTimeGenerated1, JoinTenantId1, JoinRegion1, JoinFramework1, JoinVendorId1, RequestId1, TimeGenerated1, TenantId1, Region1, Framework1, VendorId1
| summarize
    total_requests = count(),
    blocked_f1 = countif(UnifiedGuardAction == "BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK"),
    rejected_f2 = countif(UnifiedGuardAction == "REJECT_EXPIRED_ATTESTATION_OR_UNGROUNDED_CLAIM"),
    throttled_f3 = countif(UnifiedGuardAction == "THROTTLE_QUESTIONNAIRE_BATCH_QUOTA_OR_EVIDENCE_LOCK"),
    escalated_f4 = countif(UnifiedGuardAction == "ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW"),
    released_f5 = countif(UnifiedGuardAction == "RELEASE_WATERMARKED_EVIDENCE_ATTESTATION_WITH_AUDIT_TRAIL"),
    avg_grounding_confidence = avg(UnifiedGroundingConfidence),
    p95_evidence_age_days = percentile(UnifiedEvidenceAgeDays, 95),
    watermark_applied = countif(WatermarkApplied == true),
    nda_release_bound = countif(isnotempty(NdaReleaseId))
  by EffectiveTimeGenerated, EffectiveTenantId, EffectiveRegion, EffectiveFramework, EffectiveVendorId
| extend f1_block_rate = blocked_f1 * 1.0 / max_of(total_requests, 1)
| extend f2_reject_rate = rejected_f2 * 1.0 / max_of(total_requests, 1)
| extend f3_throttle_rate = throttled_f3 * 1.0 / max_of(total_requests, 1)
| extend f4_escalation_rate = escalated_f4 * 1.0 / max_of(total_requests, 1)
| extend f5_release_rate = released_f5 * 1.0 / max_of(total_requests, 1)
| extend watermark_rate = watermark_applied * 1.0 / max_of(total_requests, 1)
| extend nda_binding_rate = nda_release_bound * 1.0 / max_of(total_requests, 1)
| order by EffectiveTimeGenerated desc
```

## 12) End-to-End Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    A["Questionnaire intake<br/>SIG / CAIQ / HECVAT / SOC2 / ISO / DORA / EU AI Act"] --> B["Foundry TPRM Agent<br/>Question classification + control mapping + drafting"]
    B --> C["AI Search Evidence Vault<br/>Evidence retrieval + citation span anchors"]
    C --> D["Purview Label + Dynamic Watermark Gate<br/>Sensitivity enforcement + release watermarking"]
    D --> E["Entra B2B Trust Portal<br/>External identity verification + NDA-bound release"]
    B --> F["Legal/CISO HITL Review<br/>High-risk clause escalation"]
    E --> G["External customer delivery<br/>Auditable attestation response pack"]
```

## 13) Decision Guard Chain (Mermaid)

```mermaid
flowchart TD
    S["Start vendor questionnaire request"] --> F1{"F1 B2B / NDA / Purview guard pass?"}
    F1 -- "No" --> B1["403<br/>BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK"]
    F1 -- "Yes" --> F2{"F2 Evidence age / citation / scope pass?"}
    F2 -- "No" --> B2["422<br/>REJECT_EXPIRED_ATTESTATION_OR_UNGROUNDED_CLAIM"]
    F2 -- "Yes" --> F3{"F3 Batch quota / evidence lock pass?"}
    F3 -- "No" --> B3["429<br/>THROTTLE_QUESTIONNAIRE_BATCH_QUOTA_OR_EVIDENCE_LOCK"]
    F3 -- "Yes" --> F4{"F4 Confidence / custom clause / CISO signoff pass?"}
    F4 -- "No" --> B4["202<br/>ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW"]
    F4 -- "Yes" --> F5["200<br/>RELEASE_WATERMARKED_EVIDENCE_ATTESTATION_WITH_AUDIT_TRAIL"]
```

## 14) Weekly Governance Feedback Loop (Mermaid)

```mermaid
flowchart LR
    A["Weekly operations review<br/>InfoSec + GRC + Procurement"] --> B["Metric rollup<br/>citation rate / expiry blocks / escalation / release success"]
    B --> C["Variance analysis<br/>by customer segment, framework, entity, and vendor tier"]
    C --> D["Policy tuning<br/>freshness thresholds, approval routes, release templates"]
    D --> E["Canary rollout<br/>small customer batch before broad release"]
    E --> F["Audit replay<br/>release logs, NDA binding, watermark verification"]
    F --> A
```

## 15) Enterprise Operating Model and Ownership

After go-live, the bottleneck is usually cross-team governance, not model generation. A three-tier ownership model is recommended: InfoSec/GRC own control semantics and regulatory interpretation, Procurement/Vendor Management own business context and vendor workflow pacing, and platform engineering owns gate enforcement, evidence system integrity, release controls, and observability.

Use balanced governance metrics across four domains:  
**Efficiency** (cycle time, first-pass usable draft rate),  
**Quality** (citation precision, rejection/rework rate),  
**Risk** (unauthorized release block rate, expired evidence block rate, high-risk escalation coverage),  
**Cost** (unit questionnaire cost, review labor, platform run-rate).  
Review all domains together weekly to avoid single-metric optimization that shifts risk elsewhere.

Maintain three linked ledgers: policy version ledger, external release approval ledger, and incident replay ledger. This provides deterministic accountability for who approved what, when, under which policy version, and with which evidence set.

## 16) 3-Year TCO Ledger and Crossover Interpretation

### 16.1 Cost Breakdown and Verification Table

| Pattern | Platform / Inference / Orchestration | SaaS Licensing / Exchange / Processing | Governance / Approval / Audit | Incident Rework / Ops Toil | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A: Foundry + AI Search + Purview + Entra B2B | `$0.640M` | `$0.540M` | `$0.380M` | `$0.140M` | `$1.700M (1.00x)` |
| B: OneTrust / Whistic / SecurityScorecard | `$0.960M` | `$0.585M` | `$0.360M` | `$0.220M` | `$2.125M (1.25x)` |
| C: M365 Copilot + SharePoint + Purview DLP | `$0.810M` | `$0.790M` | `$0.370M` | `$0.410M` | `$2.380M (1.40x)` |
| D: Shared Prompt + Spreadsheet Email Anti-Pattern | `$0.490M` | `$0.980M` | `$0.270M` | `$1.150M` | `$2.890M (1.70x)` |

### 16.2 Scale Crossover and Selection Logic

Pattern B can be attractive early for template and network convenience, and Pattern C can accelerate internal drafting workflows. Beyond roughly `400+` actively assessed vendors per year with rising regulatory heterogeneity, cost and risk are dominated by release governance depth and evidence quality management rather than drafting speed alone. Pattern A usually wins at that stage due to deterministic release controls and policy-evidence coupling. Pattern D remains structurally expensive because incidents and remediation overshadow initial tool savings.

## 17) Five-Step Rollout Guide

Step 1, **control dictionary baseline**: unify mapping across SIG/CAIQ/SOC2/ISO/DORA/EU AI Act.  
Step 2, **evidence vault and citation constraints**: enforce traceable answer-evidence linkage.  
Step 3, **release control activation**: enable B2B identity, NDA, sensitivity label, watermark, and approval gates.  
Step 4, **segmented canary expansion**: scale by customer risk tier and framework class.  
Step 5, **operations institutionalization**: weekly policy tuning, monthly audit replay, quarterly regulatory regression.

Each phase must preserve rollback and accountability paths before advancing scale.

## 18) Good Fit / Not For / RAG Readiness Checklist

**Good fit**  
- Mature TPRM process and cross-team operating model.  
- Structured evidence lifecycle with version and freshness governance.  
- Acceptance of mandatory CISO/Legal escalation for high-risk claims.  
- Digitalized B2B identity and NDA release workflows.

**Not for**  
- Fragmented evidence assets with no authoritative lifecycle source.  
- Requirement for unconditional instant auto-release.  
- No approval accountability discipline.  
- Persistent dependency on manual attachment emailing without governance investment.

**RAG readiness**  
- Searchable, versioned control evidence corpus.  
- Machine-actionable framework and clause mappings.  
- Policy-linked sensitivity, identity, and NDA release controls.  
- Linked output across response text, citations, approvals, and release logs.
