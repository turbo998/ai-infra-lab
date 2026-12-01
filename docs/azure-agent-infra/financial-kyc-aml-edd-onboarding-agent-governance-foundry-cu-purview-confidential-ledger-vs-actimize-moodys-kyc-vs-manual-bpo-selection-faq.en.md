# Enterprise Financial KYC AML EDD Onboarding Agent Governance Selection FAQ

## 1) Executive Summary

This guide targets global corporate and institutional banking onboarding: `65K` annual onboarding and periodic-refresh cases across `22` jurisdictions, with strict requirements for UBO chain resolution, OFAC/EU/UN sanctions screening, adverse-media verification, high-risk jurisdiction handling, and MLRO four-eyes accountability. The central objective is not generic text generation; it is regulator-grade replayability of every decision path, evidence reference, and escalation action.

Recommended Pattern A is `Azure AI Foundry Agent Service + Content Understanding (registry and charter extraction) + AI Search (sanctions and entity graph) + Purview + Azure Confidential Ledger`, with three-year TCO **`$0.870M + $0.720M + $0.430M + $0.180M = $2.200M (1.00x)`**.  
Pattern B: **`$1.020M + $0.900M + $0.436M + $0.350M = $2.706M (1.23x)`**; Pattern C: **`$0.800M + $1.150M + $0.408M + $0.700M = $3.058M (1.39x)`**; Pattern D: **`$0.660M + $1.260M + $0.312M + $1.420M = $3.652M (1.66x)`**.

Key conclusion: production KYC governance must enforce deterministic action ordering (F1→F2→F3→F4→F5), with sanctions/source controls first and four-eyes signoff plus immutable evidence anchoring before success recording.

## 2) Business Scenario and Boundary Conditions

Corporate KYC onboarding is inherently multi-system and multi-role. Inputs include registry certificates, charters, ownership filings, board resolutions, sanctions entities, and adverse-media references. Outputs must be replayable, attributable, and regulator-ready across policy, risk, and operations teams.

Four hard boundaries define architecture quality:
- **Authenticity boundary**: unattested registry sources cannot support release decisions.
- **Completeness boundary**: unresolved UBO chains or stale filings must block progression.
- **Capacity boundary**: registry API quotas and EDD analyst queues can saturate simultaneously.
- **Accountability boundary**: PEP or high-risk jurisdiction cases require MLRO four-eyes controls.

Prompt-only policy descriptions are insufficient. Controls need explicit action codes, state transitions, and audit fields to avoid cross-team interpretation drift.

## 3) Four Mainstream Enterprise Architecture Patterns

### 3.1 Pattern A (Recommended): Foundry + Content Understanding + AI Search + Purview + Confidential Ledger

Pattern A unifies extraction, entity resolution, sanctions correlation, deterministic policy guards, and immutable evidence anchoring in one operating model. It provides the strongest regulator replay posture and the most stable three-year cost profile under sustained growth.

### 3.2 Pattern B: NICE Actimize / Moody's KYC Monolithic Commercial CLM Suite

Commercial CLM suites accelerate initial rollout, but deep multi-jurisdiction policy tailoring, data-sovereignty controls, and fine-grained explainability can introduce significant long-tail expansion cost.

### 3.3 Pattern C: Offshore BPO KYC Factory + Legacy OCR and Rule Scripts

Pattern C often appears economical early, but OPEX grows quickly with case complexity. Process consistency, explainability, and throughput ceilings become persistent constraints in steady-state operations.

### 3.4 Pattern D (Anti-Pattern): Public Web-Search LLM KYC Summary Without Authoritative Verification

The anti-pattern is structurally non-defensible: non-authoritative sources are treated as compliance evidence, and release actions cannot be justified under formal supervision.

## 4) End-to-End Reference Layering

Recommended six-layer decomposition:
1. **Case ingress**: onboarding requests, refresh triggers, external event ingestion.
2. **Document and entity parsing**: certificate extraction, entity normalization, UBO graph assembly.
3. **Risk and evidence**: sanctions matching, adverse-media scoring, evidence tagging.
4. **Policy guardrail layer**: F1-F5 ordering and deterministic control gating.
5. **Execution and collaboration**: Foundry orchestration, APIM tool governance, MLRO escalation queues.
6. **Governance and audit**: Purview policy observability, Ledger anchoring, regulator export packs.

This separation lets data, policy, execution, and audit evolve independently without destabilizing the full pipeline.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: Foundry + CU + AI Search + Purview + Ledger | Pattern B: Actimize / Moody's CLM SaaS | Pattern C: BPO + OCR + Legacy Rules | Pattern D: Public Web LLM Summary Anti-Pattern |
|---|---|---|---|---|
| 1) Authoritative registry verifiability | High | Medium-high | Medium | Low |
| 2) UBO chain completeness consistency | High | Medium-high | Medium | Low |
| 3) Sanctions interception reliability | High | Medium-high | Medium | Low |
| 4) Four-eyes governability | High | Medium | Medium-low | Low |
| 5) Cross-jurisdiction adaptability | High | Medium | Medium-low | Low |
| 6) Immutable audit evidence capability | High | Medium | Low | Low |
| 7) Peak quota and queue stability | High | Medium-high | Medium | Low |
| 8) Regulator replay readiness | High | Medium-high | Medium | Low |
| 9) Day-2 operations burden | `1.55 FTE` | `1.85 FTE` | `2.25 FTE` | `2.60 FTE` |
| 10) Regulatory exposure probability | Low | Medium | Medium-high | High |
| 11) Human rework pressure | Low | Medium | High | Very high |
| 12) 3-Year TCO | `$0.870M + $0.720M + $0.430M + $0.180M = $2.200M (1.00x)` | `$1.020M + $0.900M + $0.436M + $0.350M = $2.706M (1.23x)` | `$0.800M + $1.150M + $0.408M + $0.700M = $3.058M (1.39x)` | `$0.660M + $1.260M + $0.312M + $1.420M = $3.652M (1.66x)` |

## 6) Recommendation and Anti-Pattern Warnings

Recommendations:
- **Recommendation 1**: enforce source attestation and sanctions hard-gates as non-bypass controls.
- **Recommendation 2**: encode UBO completeness and filing freshness as deterministic thresholds.
- **Recommendation 3**: model MLRO four-eyes escalation as a first-class state transition.

Anti-pattern warnings:
- replacing authoritative registries with public web narratives;
- progressing with unresolved UBO ownership chains;
- silent retries or dropped cases under quota saturation;
- bypassing four-eyes checks for PEP/high-risk cases;
- treating generated summaries as regulator-grade evidence.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (policy and data baseline)**: define canonical keys, source catalog, sanctions refresh SLAs, UBO and freshness thresholds.  
**Day 1 (guardrails and orchestration)**: deploy F1-F5 policies, APIM tool governance, and MLRO escalation queues.  
**Day 2 (operational governance)**: run weekly exception replay, monthly threshold tuning, and quarterly regulator simulation drills.

A fixed replay drill cadence is essential to ensure control quality does not erode as volume and jurisdiction complexity grow.

## 8) Architect Decision FAQs (Q1-Q6)

Q1: Why is source attestation the first gate? Without trusted source provenance, downstream extraction and scoring cannot be defended.  
Q2: Why hard-code UBO and filing thresholds? They define minimum due-diligence sufficiency and prevent cross-team policy drift.  
Q3: Why are sanctions and shell-bank flags hard blocks? They represent high-consequence compliance signals where deferred handling is unacceptable.  
Q4: Why jointly throttle registry quota and analyst queues? Peak incidents commonly involve both constraints, and split handling amplifies retry storms.  
Q5: When is MLRO four-eyes mandatory? PEP/high-risk jurisdiction and policy-marked sensitive cases must escalate by design.  
Q6: How to balance pass-through speed and governance quality? Optimize latency, false-reject/false-accept metrics, replay pass rate, and unit-case cost together.

Bind Q1-Q6 to release controls so each policy change carries sample evidence, threshold rationale, impacted jurisdiction scope, and rollback design.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class KycUboDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    case_id: str
    tenant_id: str


class KycUboSanctionsFourEyesGuard:
    MIN_UBO_RESOLVED_PCT = 75.0
    MAX_FILING_AGE_DAYS = 30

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
        legal_entity_id: object,
        authoritative_registry_source_attested: object,
        confirmed_sanctions_hit: object,
        prohibited_shell_bank_flag: object,
        ubo_ownership_resolved_pct: object,
        registry_filing_age_days: object,
        registry_api_quota_exhausted: object,
        edd_analyst_queue_saturated: object,
        pep_or_high_risk_jurisdiction: object,
        mlro_four_eyes_required: object,
        mlro_four_eyes_verified: object,
        composite_risk_score: object,
    ) -> KycUboDecision:
        cid = cls._validate_non_empty_str(case_id, "case_id")
        tid = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(legal_entity_id, "legal_entity_id")

        registry_attested = cls._validate_bool(authoritative_registry_source_attested, "authoritative_registry_source_attested")
        sanctions_hit = cls._validate_bool(confirmed_sanctions_hit, "confirmed_sanctions_hit")
        shell_bank = cls._validate_bool(prohibited_shell_bank_flag, "prohibited_shell_bank_flag")
        registry_quota_exhausted = cls._validate_bool(registry_api_quota_exhausted, "registry_api_quota_exhausted")
        analyst_queue_saturated = cls._validate_bool(edd_analyst_queue_saturated, "edd_analyst_queue_saturated")
        pep_or_high_risk = cls._validate_bool(pep_or_high_risk_jurisdiction, "pep_or_high_risk_jurisdiction")
        four_eyes_required = cls._validate_bool(mlro_four_eyes_required, "mlro_four_eyes_required")
        four_eyes_verified = cls._validate_bool(mlro_four_eyes_verified, "mlro_four_eyes_verified")

        ubo_resolved_pct = cls._validate_float(ubo_ownership_resolved_pct, "ubo_ownership_resolved_pct", minimum=0.0, maximum=100.0)
        filing_age_days = cls._validate_int(registry_filing_age_days, "registry_filing_age_days", minimum=0, maximum=3650)
        _ = cls._validate_float(composite_risk_score, "composite_risk_score", minimum=0.0, maximum=100.0)

        if four_eyes_verified and (not four_eyes_required):
            raise ValueError("mlro_four_eyes_verified requires mlro_four_eyes_required=True")
        if pep_or_high_risk and (not four_eyes_required):
            raise ValueError("pep_or_high_risk_jurisdiction requires mlro_four_eyes_required=True")

        # F1
        if sanctions_hit or (not registry_attested) or shell_bank:
            return KycUboDecision(
                http_status=403,
                action="BLOCK_SANCTIONS_MATCH_BYPASS_OR_UNATTESTED_REGISTRY_SOURCE",
                reasons=("sanctions_or_registry_attestation_violation",),
                case_id=cid,
                tenant_id=tid,
            )

        # F2
        if (ubo_resolved_pct < cls.MIN_UBO_RESOLVED_PCT) or (filing_age_days > cls.MAX_FILING_AGE_DAYS):
            return KycUboDecision(
                http_status=422,
                action="REJECT_INCOMPLETE_UBO_OWNERSHIP_CHAIN_OR_EXPIRED_FILING",
                reasons=("ubo_chain_or_filing_age_violation",),
                case_id=cid,
                tenant_id=tid,
            )

        # F3
        if registry_quota_exhausted or analyst_queue_saturated:
            return KycUboDecision(
                http_status=429,
                action="THROTTLE_REGISTRY_API_QUOTA_OR_EDD_ANALYST_QUEUE_OVERFLOW",
                reasons=("registry_quota_or_edd_queue_saturation",),
                case_id=cid,
                tenant_id=tid,
            )

        # F4
        if pep_or_high_risk or (four_eyes_required and (not four_eyes_verified)):
            return KycUboDecision(
                http_status=202,
                action="ESCALATE_PEP_HIGH_RISK_JURISDICTION_COMPLIANCE_FOUR_EYES",
                reasons=("mlro_four_eyes_escalation_required",),
                case_id=cid,
                tenant_id=tid,
            )

        # F5
        return KycUboDecision(
            http_status=200,
            action="RECORD_GOVERNED_KYC_PACK_WITH_LEDGER_PROOF",
            reasons=("all_controls_satisfied",),
            case_id=cid,
            tenant_id=tid,
        )


if __name__ == "__main__":
    base = dict(
        case_id="CASE-001",
        tenant_id="TENANT-A",
        legal_entity_id="LE-8891",
        authoritative_registry_source_attested=True,
        confirmed_sanctions_hit=False,
        prohibited_shell_bank_flag=False,
        ubo_ownership_resolved_pct=86.0,
        registry_filing_age_days=7,
        registry_api_quota_exhausted=False,
        edd_analyst_queue_saturated=False,
        pep_or_high_risk_jurisdiction=False,
        mlro_four_eyes_required=True,
        mlro_four_eyes_verified=True,
        composite_risk_score=42.5,
    )

    ok = KycUboSanctionsFourEyesGuard.evaluate_case(**base)
    assert ok.http_status == 200 and ok.action == "RECORD_GOVERNED_KYC_PACK_WITH_LEDGER_PROOF"

    f202_pep = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "pep_or_high_risk_jurisdiction": True}
    )
    assert f202_pep.http_status == 202

    f202_signoff = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "mlro_four_eyes_verified": False}
    )
    assert f202_signoff.http_status == 202

    f429_quota = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "registry_api_quota_exhausted": True}
    )
    assert f429_quota.http_status == 429

    f429_queue = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "edd_analyst_queue_saturated": True}
    )
    assert f429_queue.http_status == 429

    f422_ubo = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "ubo_ownership_resolved_pct": 70.0}
    )
    assert f422_ubo.http_status == 422

    f422_filing = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "registry_filing_age_days": 45}
    )
    assert f422_filing.http_status == 422

    f403_sanctions = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "confirmed_sanctions_hit": True}
    )
    assert f403_sanctions.http_status == 403

    f403_registry = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "authoritative_registry_source_attested": False}
    )
    assert f403_registry.http_status == 403

    f403_shell = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "prohibited_shell_bank_flag": True}
    )
    assert f403_shell.http_status == 403

    precedence = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{
            **base,
            "confirmed_sanctions_hit": True,
            "ubo_ownership_resolved_pct": 60.0,
            "registry_api_quota_exhausted": True,
            "mlro_four_eyes_verified": False,
        }
    )
    assert precedence.http_status == 403

    try:
        KycUboSanctionsFourEyesGuard.evaluate_case(
            **{**base, "registry_filing_age_days": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        KycUboSanctionsFourEyesGuard.evaluate_case(
            **{**base, "ubo_ownership_resolved_pct": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        KycUboSanctionsFourEyesGuard.evaluate_case(
            **{**base, "composite_risk_score": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        KycUboSanctionsFourEyesGuard.evaluate_case(
            **{**base, "mlro_four_eyes_required": False, "mlro_four_eyes_verified": True}
        )
        raise AssertionError("Expected ValueError for four-eyes invariant")
    except ValueError:
        pass

    try:
        KycUboSanctionsFourEyesGuard.evaluate_case(
            **{**base, "pep_or_high_risk_jurisdiction": True, "mlro_four_eyes_required": False}
        )
        raise AssertionError("Expected ValueError for pep invariant")
    except ValueError:
        pass

    print("KycUboSanctionsFourEyesGuard: all assertions passed.")
```

## 10) Policy Baseline (JSON)

```json
{
  "policy_id": "kyc-ubo-sanctions-four-eyes-v1",
  "description": "Deterministic guardrail policy for corporate KYC, UBO chain quality, sanctions control, and MLRO four-eyes governance.",
  "f1_block_conditions": {
    "action": "BLOCK_SANCTIONS_MATCH_BYPASS_OR_UNATTESTED_REGISTRY_SOURCE",
    "http_status": 403,
    "rules": [
      "confirmed_sanctions_hit == true",
      "authoritative_registry_source_attested == false",
      "prohibited_shell_bank_flag == true"
    ]
  },
  "f2_reject_conditions": {
    "action": "REJECT_INCOMPLETE_UBO_OWNERSHIP_CHAIN_OR_EXPIRED_FILING",
    "http_status": 422,
    "rules": [
      "ubo_ownership_resolved_pct < 75.0",
      "registry_filing_age_days > 30"
    ]
  },
  "f3_throttle_conditions": {
    "action": "THROTTLE_REGISTRY_API_QUOTA_OR_EDD_ANALYST_QUEUE_OVERFLOW",
    "http_status": 429,
    "rules": [
      "registry_api_quota_exhausted == true",
      "edd_analyst_queue_saturated == true"
    ]
  },
  "f4_escalation_conditions": {
    "action": "ESCALATE_PEP_HIGH_RISK_JURISDICTION_COMPLIANCE_FOUR_EYES",
    "http_status": 202,
    "rules": [
      "pep_or_high_risk_jurisdiction == true",
      "mlro_four_eyes_required == true && mlro_four_eyes_verified == false"
    ]
  },
  "f5_success_conditions": {
    "action": "RECORD_GOVERNED_KYC_PACK_WITH_LEDGER_PROOF",
    "http_status": 200,
    "rules": [
      "all_guard_conditions_pass"
    ]
  },
  "invariants": [
    "mlro_four_eyes_verified implies mlro_four_eyes_required",
    "pep_or_high_risk_jurisdiction implies mlro_four_eyes_required"
  ]
}
```

## 11) Observability and Audit Correlation (KQL)

```kql
let PolicyEvents =
    KycPolicyDecision_CL
    | where TimeGenerated > ago(7d)
    | extend JoinCaseId = tostring(case_id_s), JoinTenantId = tostring(tenant_id_s)
    | project
        policy_ts = TimeGenerated,
        JoinCaseId,
        JoinTenantId,
        policy_action = tostring(action_s),
        policy_http_status = toint(http_status_d),
        ubo_resolved_pct = todouble(ubo_ownership_resolved_pct_d),
        filing_age_days = toint(registry_filing_age_days_d),
        sanctions_flag = tobool(confirmed_sanctions_hit_b),
        registry_attested = tobool(authoritative_registry_source_attested_b);
let QueueSignals =
    EddQueueSignal_CL
    | where TimeGenerated > ago(7d)
    | extend JoinCaseId = tostring(case_id_s), JoinTenantId = tostring(tenant_id_s)
    | project
        queue_ts = TimeGenerated,
        JoinCaseId,
        JoinTenantId,
        queue_state = tostring(queue_state_s),
        analyst_queue_saturated = tobool(edd_analyst_queue_saturated_b),
        registry_quota_exhausted = tobool(registry_api_quota_exhausted_b);
PolicyEvents
| join kind=fullouter QueueSignals on JoinCaseId, JoinTenantId
| extend
    CaseId = coalesce(JoinCaseId, JoinCaseId1),
    TenantId = coalesce(JoinTenantId, JoinTenantId1),
    Action = coalesce(policy_action, "NO_POLICY_ACTION"),
    HttpStatus = coalesce(policy_http_status, -1),
    QueueState = coalesce(queue_state, "NO_QUEUE_SIGNAL"),
    UboResolvedPct = coalesce(ubo_resolved_pct, -1.0),
    FilingAgeDays = coalesce(filing_age_days, -1),
    SanctionsFlag = coalesce(sanctions_flag, false),
    RegistryAttested = coalesce(registry_attested, false),
    AnalystQueueSaturated = coalesce(analyst_queue_saturated, false),
    RegistryQuotaExhausted = coalesce(registry_quota_exhausted, false)
| project
    Timestamp = coalesce(policy_ts, queue_ts),
    TenantId,
    CaseId,
    Action,
    HttpStatus,
    QueueState,
    UboResolvedPct,
    FilingAgeDays,
    SanctionsFlag,
    RegistryAttested,
    AnalystQueueSaturated,
    RegistryQuotaExhausted
| project-away JoinCaseId, JoinTenantId, JoinCaseId1, JoinTenantId1
| order by Timestamp desc
```

## 12) End-to-End Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    A[Corporate Onboarding Request] --> B[Content Understanding: Registry and Charter Extraction]
    B --> C[Entity Resolution and UBO Graph]
    C --> D[AI Search: Sanctions and Adverse Media Index]
    D --> E[KycUboSanctionsFourEyesGuard]
    E --> F[Foundry Agent Service Orchestrator]
    F --> G[APIM Gateway for Registry and Case Tools]
    G --> H[Case Workbench and MLRO Review Queue]
    E --> I[Purview Policy and Data Governance]
    E --> J[Azure Confidential Ledger Evidence Anchoring]
```

## 13) Decision Guard Chain (Mermaid)

```mermaid
flowchart TD
    S[Start Case Packet] --> F1{F1 Sanctions or Registry or Shell-Bank}
    F1 -- hit --> B403[403 BLOCK_SANCTIONS_MATCH_BYPASS_OR_UNATTESTED_REGISTRY_SOURCE]
    F1 -- pass --> F2{F2 UBO Resolution and Filing Age}
    F2 -- fail --> B422[422 REJECT_INCOMPLETE_UBO_OWNERSHIP_CHAIN_OR_EXPIRED_FILING]
    F2 -- pass --> F3{F3 Registry Quota or EDD Queue}
    F3 -- hit --> B429[429 THROTTLE_REGISTRY_API_QUOTA_OR_EDD_ANALYST_QUEUE_OVERFLOW]
    F3 -- pass --> F4{F4 PEP or Four-Eyes Pending}
    F4 -- escalate --> B202[202 ESCALATE_PEP_HIGH_RISK_JURISDICTION_COMPLIANCE_FOUR_EYES]
    F4 -- pass --> B200[200 RECORD_GOVERNED_KYC_PACK_WITH_LEDGER_PROOF]
```

## 14) Weekly Governance Feedback Loop (Mermaid)

```mermaid
flowchart LR
    M1[Monday: Policy Drift Review] --> M2[Tuesday: UBO Chain Quality Audit]
    M2 --> M3[Wednesday: Sanctions False-Positive Calibration]
    M3 --> M4[Thursday: Queue Saturation and Quota Tuning]
    M4 --> M5[Friday: MLRO Four-Eyes Sampling and Signoff Replay]
    M5 --> M6[Monthly: Regulator Evidence Export and Control Refresh]
```

## 15) Enterprise Operating Model and Ownership

Use a three-line model:
- **Line 1 operations**: intake, customer coordination, and SLA management.
- **Line 2 compliance and risk**: threshold approval, exception review, and four-eyes signoff.
- **Line 3 platform and data engineering**: policy runtime, gateway controls, audit foundation, and cost optimization.

Ownership should be machine-verifiable: who approved what, when, and under which evidence packet.

## 16) Three-Year TCO Ledger and Inflection Analysis

### 16.1 Three-Year TCO Breakdown (aligned with Matrix Row 12)

| Pattern | Platform & AI Runtime | Compliance Engineering & Analyst Ops | Registry/Sanctions Data & Governance | Regulatory Rework & Risk Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | `$0.870M` | `$0.720M` | `$0.430M` | `$0.180M` | **`$2.200M (1.00x)`** |
| Pattern B | `$1.020M` | `$0.900M` | `$0.436M` | `$0.350M` | **`$2.706M (1.23x)`** |
| Pattern C | `$0.800M` | `$1.150M` | `$0.408M` | `$0.700M` | **`$3.058M (1.39x)`** |
| Pattern D | `$0.660M` | `$1.260M` | `$0.312M` | `$1.420M` | **`$3.652M (1.66x)`** |

### 16.2 Cost Inflection Points

Three major inflection drivers dominate total cost:
1. **Case complexity growth**: deeper ownership graphs and cross-jurisdiction overlap increase manual rework if controls are not automated.
2. **Regulatory intensity growth**: higher replay and sampling frequency rapidly penalizes weak evidence architectures.
3. **Peak throughput shocks**: absent quota/queue coordination, timeout and retry cascades inflate unit-case cost.

Pattern A shifts uncertain compliance loss into predictable engineered controls.

## 17) Five-Step Rollout Guide

1. **Standardize control semantics**: action codes, state transitions, error taxonomy, and audit fields.  
2. **Build authoritative source foundation**: registry, sanctions, and media source SLAs.  
3. **Deploy F1-F5 guard sequence**: hard block, quality reject, capacity throttle, four-eyes escalation, governed success.  
4. **Anchor evidence immutably**: bind MLRO actions and evidence summaries to ledger records.  
5. **Institutionalize continuous tuning**: weekly replay, monthly calibration, quarterly regulator simulation.

## 18) Good Fit / Not for / RAG Readiness Checklist

**Good fit**:
- sustained corporate onboarding and periodic refresh volume;
- explicit MLRO accountability and replay obligations;
- requirement to scale throughput without losing audit defensibility.

**Not for**:
- one-time static diligence without ongoing operations;
- no authoritative source or sanctions refresh capability;
- refusal to fund four-eyes and evidence controls.

**RAG readiness checklist**:
- source catalog and update SLA verified;
- thresholds unified for UBO, filing age, sanctions, queue, and escalation;
- cross-system keys and idempotent write contract implemented;
- Purview governance and Confidential Ledger anchoring enabled;
- quarterly replay drill and remediation loop operational.
