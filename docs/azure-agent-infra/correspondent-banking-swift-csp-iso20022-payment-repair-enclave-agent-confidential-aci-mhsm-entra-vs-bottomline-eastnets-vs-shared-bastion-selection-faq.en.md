# Correspondent Banking SWIFT CSCF and ISO 20022 Payment-Repair Confidential Enclave Agent Selection FAQ (Managed HSM / Entra Four-Eyes Approval)

## 1) Executive summary

In correspondent-banking payment repair, the key success factor is not whether a model can suggest a plausible fix. The real success factor is whether every repair action is bounded by verifiable controls before settlement release. This environment processes about `$42B` in daily wholesale settlement, `165,000` `ISO 20022` messages (`pacs.008` and `pacs.009`) per day, `280` Nostro/Vostro accounts, and roughly `6,930` non-STP repair tasks. Under Fedwire, `TARGET2`, and `CHAPS` cutoff windows below `15` minutes, one mis-repaired field can trigger broad delay, claim, and compliance exposure.

The recommended posture is Pattern A: deploy `Azure Confidential Computing` (Confidential ACI) with SEV-SNP attestation inside the air-gapped `SWIFT` Customer Security Controls Framework (CSCF) secure zone; use `Azure Key Vault Managed HSM` for `HMAC-SHA256` LAU (Local Authentication) signing; freeze `InstructedAmount` and `CreditorAccount` IBAN as immutable high-risk fields; run `OFAC` rescreening; and require `Microsoft Entra ID` FIDO2 dual-operator four-eyes approval before release.

Compared with managed bureau options such as `Bottomline` and `EastNets`, this path gives stronger data-sovereignty and audit-depth control. Compared with shared-bastion manual queues, it gives better throughput and consistency. Compared with public multi-tenant LLM direct payload rewrite, it blocks risk before settlement impact.

## 2) Scenario and boundary conditions

This scenario combines short operational windows, high-value transactions, and strict regulation. Teams must enrich and validate structured `PostalAddress` fields (`TownName`, `Country`), resolve `LEI` and `BIC` lookups, normalize purpose-code mappings, and disambiguate `OFAC` and EU sanctions false positives. All of this must complete before settlement cutoffs.

The architecture must absorb bursty exception flows without violating control integrity. That requires deterministic transitions between “parse,” “repair proposal,” “policy evaluation,” “approval,” and “release staging.” If those transitions are weakly defined, throughput pressure turns small defects into systemic events.

Boundary conditions are therefore explicit and non-negotiable: attested execution, hardware-protected signing, immutable high-risk-field freeze, threshold-driven policy guard outcomes, and accountable approval gates for high-value or high-risk corridors.

## 3) Four enterprise implementation patterns

### 3.1 Pattern A (recommended): confidential enclave + `Managed HSM` + deterministic guard + four-eyes approval

Pattern A enforces “smart assistance, deterministic control.” Agents can generate ranked repair candidates, but irreversible transitions are governed by a strict policy guard and approval workflow. This keeps model utility while preventing uncontrolled settlement-impacting actions.

Operationally, each repair request is keyed by `UetrId` and `SwiftSessionId`, enabling replayable state transitions. `SWIFT` secure-zone isolation handles network boundaries, Confidential ACI handles attested runtime, `Managed HSM` handles LAU cryptographic controls, and `OFAC` rescreening plus FIDO2 approval handles final release accountability.

At volume, Pattern A uses dual lanes: low-risk repairs auto-progress under deterministic checks; high-risk repairs pause for accountable sign-off. This protects both throughput and control quality under cutoff pressure.

### 3.2 Pattern B: managed bureau platform (`Bottomline` / `EastNets`)

Pattern B accelerates initial deployment through mature templates, packaged operations, and broad corridor support. It is useful when organizations need fast baseline capability.

Its limitations emerge in deep enterprise control mapping. Cross-platform evidence stitching, policy customization lead times, and vendor-governed change cadence can increase long-run control friction and cost at scale.

### 3.3 Pattern C: shared bastion manual repair queues with scripts

Pattern C can provide tactical coverage but scales poorly in consistency and forensic quality. Under burst conditions, queueing delays and operator variance become common.

Evidence quality is often uneven because tools, scripts, and notes are fragmented. This slows incident resolution and weakens accountability in high-impact post-event reviews.

### 3.4 Pattern D (anti-pattern): public multi-tenant LLM direct rewrite of sensitive payment fields

Pattern D links uncertain inference directly to sensitive field mutation. Even if average output quality looks high, tail-risk events can be severe.

It also breaks explainability and governance discipline: policy updates, prompt edits, and model changes become difficult to separate, review, and roll back.

## 4) Layered reference architecture

Use six decoupled layers: message ingress, semantic repair, deterministic policy guard, cryptographic signing, approval governance, and audit replay. Ingress normalizes `SWIFT` and `ISO 20022` payloads. Semantic repair proposes structured corrections. The deterministic guard converts risk signals into explicit status outcomes (`403`, `422`, `429`, `202`, `200`). Cryptographic signing enforces LAU policy via `Managed HSM`. Governance applies FIDO2 four-eyes approval where required. Audit replay preserves complete evidence.

Each decision path must preserve immutable correlation data so that any settlement-impacting action can be reconstructed quickly and credibly.

Concurrency policy should combine capacity thresholds and risk thresholds. Capacity protects stability; risk thresholds protect control quality. Together they prevent lock-window throughput pressure from collapsing governance.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A (Confidential Enclave + Managed HSM + ISO 20022 repair engine) | Pattern B (Bottomline / EastNets managed platform) | Pattern C (shared bastion manual repair + scripts) | Pattern D (multi-tenant public LLM direct payload rewrite) |
|---|---|---|---|---|
| 1. SWIFT CSCF secure-zone isolation strength | Layered network isolation plus attestation evidence remains continuously auditable | Managed isolation is stable but enterprise-side visibility can be constrained | Bastion controls exist yet lateral containment depth is uneven | Multi-tenant sharing weakens hard isolation confidence substantially |
| 2. InstructedAmount and IBAN anti-tamper control | Immutable-field freeze plus signature validation blocks unauthorized rewrites consistently | Anti-tamper controls exist but granular policy consistency can vary by tenant | Manual review can miss subtle unauthorized field drift under pressure | Direct rewrite flows can bypass freeze semantics in hidden paths |
| 3. ISO 20022 structured address and BIC repair precision | Dictionary-backed structure checks keep correction quality stable across shifts | Template quality is strong though local edge-case adaptation may lag | Script fragmentation causes inconsistent repair outcomes between operators | Low-confidence semantic guesses increase unresolved correction ambiguity risk |
| 4. Managed HSM LAU signature integrity | HSM-contained signing avoids key exposure and supports audited rotation discipline | Managed signing is available but detailed evidence depth depends on provider | Scripted integrations often provide weaker signature-trace consistency guarantees | Unmanaged key paths weaken signature provenance and trust guarantees |
| 5. OFAC rescreening closure capability | Rescreen outputs are bound to decisions and escalation timelines end-to-end | Rescreening is present but cross-platform evidence stitching is labor intensive | Manual rescreen records are fragmented and escalation timing is inconsistent | Weak closure handling expands pre-release sanctions compliance blind spots |
| 6. High-value four-eyes approval enforcement | FIDO2 dual-operator workflow enforces accountable release authorization rigor | Approval exists but cross-tenant accountability mapping can become complex | Email or verbal confirmations rarely meet strong evidentiary standards | Missing strong approval controls enables unsafe single-operator release events |
| 7. Cutoff-window throughput resilience | Priority queues and throttling sustain stable output near hard cutoffs | Throughput is solid yet burst elasticity follows vendor allocation constraints | Human queues frequently congest during synchronized corridor peak windows | Non-deterministic retries amplify congestion and cascade failure likelihood |
| 8. Nostro/Vostro multi-currency routing fitness | Versioned routing policies support replayable corridor-specific adaptation decisions | Standard routing breadth is good though special corridor changes can be slower | Manual mapping upkeep is expensive and cross-team consistency remains difficult | Weak routing discipline materially increases cross-currency failure probability |
| 9. Cryptographic forensics and replay auditability | Every repair links to signature evidence and full replayable decision lineage | Baseline logs are available but end-to-end forensic chain depth can vary | Dispersed logs make replay and accountability investigations slow and complex | Missing trusted cryptographic evidence reduces post-incident credibility materially |
| 10. Third-party lock-in and data sovereignty balance | Enterprise-owned controls reduce lock-in and strengthen sovereignty governance | Vendor dependence grows over time and migration cost compounds materially | Tool sprawl undermines repeatable sovereignty control execution consistency | Public-model dependency increases lock-in and weakens sovereignty boundaries |
| 11. Change governance and key rotation discipline | Policy releases and key rotation follow reviewed rollback-capable workflows | Provider-driven windows can limit immediate enterprise change responsiveness | Frequent ad hoc script updates reduce rotation discipline and reliability | Minimal review discipline allows risk accumulation across successive updates |
| 12. Three-year total TCO | **$2.300M (1.00x)** with balanced control spend | **$4.140M (1.80x)** with high externalized fees | **$5.060M (2.20x)** with retro/rework drag | **$6.440M (2.80x)** with severe penalty exposure |

## 6) Recommended posture and anti-pattern warning

Pattern A is the strongest long-run option because it combines deterministic verification, cryptographic controls, and accountable approval transitions. The value comes from constrained automation, not unconstrained automation.

Anti-pattern warning is strict: no unconstrained model output should directly mutate settlement-critical fields. Deterministic guards and approval boundaries must remain mandatory.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0: establish immutable identifiers (`UetrId`, `SwiftSessionId`), sensitive-field freeze policy, and guard-threshold baseline.  
Day 1: activate Secure Zone + Confidential ACI + `Managed HSM`, connect `SWIFT` and `ISO 20022` streams, and enable `OFAC` rescreening plus deterministic policy evaluation.  
Day 2: enable FIDO2 four-eyes approval for high-value and high-risk cases, deploy replay dashboards, and run weekly evidence-quality reviews.  

Engineering focus should include idempotent transitions, reason-code normalization, and cutoff-priority queue policy. Governance focus should include escalation ownership, approval SLA, and tested rollback procedures.

Operational cadence should be explicit and enforced: weekly control tuning, monthly key-rotation rehearsal, quarterly stress drills with simulated corridor spikes and attestation disruptions.

## 8) Architecture decision Q&A (Q1-Q6)

Q1: Why does the guard return `403` when `sev_snp_enclave_attestation_and_lau_verified=False` or `creditor_iban_or_amount_mutation_attempted=True`?  
A1: Because those conditions violate foundational trust and anti-tamper guarantees. The only safe action is immediate block, not degraded continuation.

Q2: Why does `iso20022_structured_address_bic_confidence < 0.97` produce `422`?  
A2: Scores below `0.97` indicate insufficient confidence for structured repair integrity, so evidence enrichment is required before progression.

Q3: Why does `ofac_sanctions_rescreen_clean_score < 0.99` also produce `422`?  
A3: Sanctions decisions require near-certain clarity. Sub-`0.99` confidence must be held for additional verification and supervised review.

Q4: Why does `swift_secure_zone_inflight_repairs > 180` produce `429`?  
A4: The threshold protects cutoff-window stability. Above `180`, controlled throttling is safer than unbounded concurrency expansion.

Q5: Why does the guard return `202` for high notional or high-risk corridors without FIDO2 signature?  
A5: Cases with `wire_settlement_notional_usd > 5000000.0` or `correspondent_high_risk_corridor_hit=True` require dual-operator accountability before release.

Q6: How should operators use status-code distribution for governance?  
A6: Track weekly trend lines of `403/422/429/202/200`, approval latency, and replay completeness. If `422` and `202` rise together for two weeks, pause expansion and recalibrate controls.

Recommended operating model: run monthly combined stress drills with concurrent high-value traffic, high-risk corridor injections, and synthetic attestation interruptions to verify policy resilience under realistic pressure.

Also maintain a standing cutoff-war-room checklist that defines priority order, owner escalation, and evidence handoff rules for each status-code surge pattern. This keeps cross-team decisions consistent when concurrent alert streams compete for limited operational attention.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math


@dataclass(frozen=True)
class Decision:
    status_code: int
    decision: str
    rationale: str


class CorrespondentSwiftIso20022EnclaveRepairGuard:
    """Deterministic guard for SWIFT/ISO 20022 enclave repair governance."""

    @staticmethod
    def _require_int(name: str, value: int) -> None:
        if isinstance(value, bool) or not isinstance(value, int):
            raise TypeError(f"{name} must be int")

    @staticmethod
    def _require_float(name: str, value: float) -> None:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise TypeError(f"{name} must be float")
        value = float(value)
        if math.isnan(value) or math.isinf(value):
            raise ValueError(f"{name} must be finite")

    @staticmethod
    def _require_bool(name: str, value: bool) -> None:
        if not isinstance(value, bool):
            raise TypeError(f"{name} must be bool")

    def evaluate(
        self,
        *,
        sev_snp_enclave_attestation_and_lau_verified: bool,
        creditor_iban_or_amount_mutation_attempted: bool,
        iso20022_structured_address_bic_confidence: float,
        ofac_sanctions_rescreen_clean_score: float,
        swift_secure_zone_inflight_repairs: int,
        wire_settlement_notional_usd: float,
        correspondent_high_risk_corridor_hit: bool,
        dual_operator_fido2_four_eyes_signed: bool,
    ) -> Decision:
        self._require_bool(
            "sev_snp_enclave_attestation_and_lau_verified",
            sev_snp_enclave_attestation_and_lau_verified,
        )
        self._require_bool(
            "creditor_iban_or_amount_mutation_attempted",
            creditor_iban_or_amount_mutation_attempted,
        )
        self._require_bool(
            "correspondent_high_risk_corridor_hit",
            correspondent_high_risk_corridor_hit,
        )
        self._require_bool(
            "dual_operator_fido2_four_eyes_signed",
            dual_operator_fido2_four_eyes_signed,
        )
        self._require_float(
            "iso20022_structured_address_bic_confidence",
            iso20022_structured_address_bic_confidence,
        )
        self._require_float(
            "ofac_sanctions_rescreen_clean_score",
            ofac_sanctions_rescreen_clean_score,
        )
        self._require_int(
            "swift_secure_zone_inflight_repairs",
            swift_secure_zone_inflight_repairs,
        )
        self._require_float(
            "wire_settlement_notional_usd",
            wire_settlement_notional_usd,
        )

        if dual_operator_fido2_four_eyes_signed and not (
            correspondent_high_risk_corridor_hit
            or wire_settlement_notional_usd > 5000000.0
        ):
            raise ValueError(
                "Four-eyes signature requires high-risk corridor hit or high settlement notional"
            )

        if (
            not sev_snp_enclave_attestation_and_lau_verified
            or creditor_iban_or_amount_mutation_attempted
        ):
            return Decision(
                403,
                "BLOCK_UNATTESTED_OR_MUTATION_ATTEMPT",
                "SEV-SNP enclave/LAU attestation failed or creditor IBAN/amount mutation was attempted.",
            )

        if (
            iso20022_structured_address_bic_confidence < 0.97
            or ofac_sanctions_rescreen_clean_score < 0.99
        ):
            return Decision(
                422,
                "REJECT_LOW_ISO_OR_OFAC_CONFIDENCE",
                "ISO 20022 structured repair confidence or OFAC rescreen clean score fell below policy thresholds.",
            )

        if swift_secure_zone_inflight_repairs > 180:
            return Decision(
                429,
                "THROTTLE_SWIFT_SECURE_ZONE_REPAIR_SURGE",
                "In-flight SWIFT secure-zone repair count exceeded safe operational capacity.",
            )

        if (
            wire_settlement_notional_usd > 5000000.0
            or correspondent_high_risk_corridor_hit
        ) and not dual_operator_fido2_four_eyes_signed:
            return Decision(
                202,
                "ESCALATE_DUAL_OPERATOR_FOUR_EYES",
                "High-risk corridor or high-notional payment repair requires dual-operator FIDO2 four-eyes approval.",
            )

        return Decision(
            200,
            "APPROVE_SWIFT_REPAIR_RELEASE",
            "SWIFT/ISO 20022 enclave repair passed attestation, confidence, throughput, and approval controls.",
        )


if __name__ == "__main__":
    guard = CorrespondentSwiftIso20022EnclaveRepairGuard()

    f1 = guard.evaluate(
        sev_snp_enclave_attestation_and_lau_verified=False,
        creditor_iban_or_amount_mutation_attempted=False,
        iso20022_structured_address_bic_confidence=0.99,
        ofac_sanctions_rescreen_clean_score=0.999,
        swift_secure_zone_inflight_repairs=24,
        wire_settlement_notional_usd=1800000.0,
        correspondent_high_risk_corridor_hit=False,
        dual_operator_fido2_four_eyes_signed=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        sev_snp_enclave_attestation_and_lau_verified=True,
        creditor_iban_or_amount_mutation_attempted=False,
        iso20022_structured_address_bic_confidence=0.96,
        ofac_sanctions_rescreen_clean_score=0.999,
        swift_secure_zone_inflight_repairs=24,
        wire_settlement_notional_usd=1800000.0,
        correspondent_high_risk_corridor_hit=False,
        dual_operator_fido2_four_eyes_signed=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        sev_snp_enclave_attestation_and_lau_verified=True,
        creditor_iban_or_amount_mutation_attempted=False,
        iso20022_structured_address_bic_confidence=0.99,
        ofac_sanctions_rescreen_clean_score=0.999,
        swift_secure_zone_inflight_repairs=181,
        wire_settlement_notional_usd=1800000.0,
        correspondent_high_risk_corridor_hit=False,
        dual_operator_fido2_four_eyes_signed=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        sev_snp_enclave_attestation_and_lau_verified=True,
        creditor_iban_or_amount_mutation_attempted=False,
        iso20022_structured_address_bic_confidence=0.99,
        ofac_sanctions_rescreen_clean_score=0.999,
        swift_secure_zone_inflight_repairs=42,
        wire_settlement_notional_usd=6200000.0,
        correspondent_high_risk_corridor_hit=False,
        dual_operator_fido2_four_eyes_signed=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        sev_snp_enclave_attestation_and_lau_verified=True,
        creditor_iban_or_amount_mutation_attempted=False,
        iso20022_structured_address_bic_confidence=0.99,
        ofac_sanctions_rescreen_clean_score=0.999,
        swift_secure_zone_inflight_repairs=42,
        wire_settlement_notional_usd=1800000.0,
        correspondent_high_risk_corridor_hit=False,
        dual_operator_fido2_four_eyes_signed=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            sev_snp_enclave_attestation_and_lau_verified=True,
            creditor_iban_or_amount_mutation_attempted=False,
            iso20022_structured_address_bic_confidence=True,
            ofac_sanctions_rescreen_clean_score=0.999,
            swift_secure_zone_inflight_repairs=42,
            wire_settlement_notional_usd=1800000.0,
            correspondent_high_risk_corridor_hit=False,
            dual_operator_fido2_four_eyes_signed=False,
        )
        raise AssertionError("bool-int/float rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            sev_snp_enclave_attestation_and_lau_verified=True,
            creditor_iban_or_amount_mutation_attempted=False,
            iso20022_structured_address_bic_confidence=float("nan"),
            ofac_sanctions_rescreen_clean_score=0.999,
            swift_secure_zone_inflight_repairs=42,
            wire_settlement_notional_usd=1800000.0,
            correspondent_high_risk_corridor_hit=False,
            dual_operator_fido2_four_eyes_signed=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            sev_snp_enclave_attestation_and_lau_verified=True,
            creditor_iban_or_amount_mutation_attempted=False,
            iso20022_structured_address_bic_confidence=0.99,
            ofac_sanctions_rescreen_clean_score=0.999,
            swift_secure_zone_inflight_repairs=42,
            wire_settlement_notional_usd=1800000.0,
            correspondent_high_risk_corridor_hit=False,
            dual_operator_fido2_four_eyes_signed=True,
        )
        raise AssertionError("cross-field invariant not triggered")
    except ValueError:
        pass

    print("CorrespondentSwiftIso20022EnclaveRepairGuard: all assertions passed.")
```

## 10) Policy input and decision output sample (JSON)

```json
{
  "request_id": "swift-repair-cycle-2026-12-05-01",
  "sev_snp_enclave_attestation_and_lau_verified": true,
  "creditor_iban_or_amount_mutation_attempted": false,
  "iso20022_structured_address_bic_confidence": 0.982,
  "ofac_sanctions_rescreen_clean_score": 0.995,
  "swift_secure_zone_inflight_repairs": 96,
  "wire_settlement_notional_usd": 6800000.0,
  "correspondent_high_risk_corridor_hit": true,
  "dual_operator_fido2_four_eyes_signed": false,
  "expected_status_code": 202,
  "expected_decision": "ESCALATE_DUAL_OPERATOR_FOUR_EYES"
}
```

## 11) Audit and observability query (KQL)

```kql
let lookback = 24h;
SwiftEnclaveRepairGuard_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(UetrId) and isnotempty(SwiftSessionId)
| project
    TimeGenerated,
    UetrId = tostring(UetrId),
    SwiftSessionId = tostring(SwiftSessionId),
    StatusCode,
    Decision,
    Iso20022StructuredAddressBicConfidence,
    OfacSanctionsRescreenCleanScore,
    SwiftSecureZoneInflightRepairs,
    WireSettlementNotionalUsd,
    CorrespondentHighRiskCorridorHit
| join kind=inner (
    SwiftSecureZoneLauTelemetry_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(UetrId) and isnotempty(SwiftSessionId)
    | project
        UetrId = tostring(UetrId),
        SwiftSessionId = tostring(SwiftSessionId),
        LauKeyVersion = tostring(LauKeyVersion),
        EnclaveAttestationState = tostring(EnclaveAttestationState),
        Fido2ApprovalState = tostring(Fido2ApprovalState),
        BatchTelemetryTimeGenerated = TimeGenerated
) on UetrId, SwiftSessionId
| project-away UetrId1, SwiftSessionId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend IsoConfidence = todouble(Iso20022StructuredAddressBicConfidence)
| extend OfacConfidence = todouble(OfacSanctionsRescreenCleanScore)
| extend InflightRepairs = toint(SwiftSecureZoneInflightRepairs)
| extend SettlementNotionalUsd = todouble(WireSettlementNotionalUsd)
| extend HighRiskCorridorFlag = tobool(CorrespondentHighRiskCorridorHit)
| extend EffectiveLauKeyVersion = coalesce(LauKeyVersion, "UNSET")
| extend EffectiveAttestationState = coalesce(EnclaveAttestationState, "UNKNOWN")
| extend EffectiveFido2ApprovalState = coalesce(Fido2ApprovalState, "UNKNOWN")
| summarize
    TotalRepairs = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95IsoConfidence = percentile(IsoConfidence, 95),
    P95OfacConfidence = percentile(OfacConfidence, 95),
    P95InflightRepairs = percentile(InflightRepairs, 95),
    P95SettlementNotionalUsd = percentile(SettlementNotionalUsd, 95),
    HighRiskCorridorCount = countif(HighRiskCorridorFlag),
    DistinctLauKeyVersions = dcount(EffectiveLauKeyVersion)
    by bin(TimeGenerated, 30m), DecisionText, EffectiveAttestationState, EffectiveFido2ApprovalState
| order by TimeGenerated desc
```

## 12) Mermaid: correspondent banking payment repair pre-lock flow

```mermaid
flowchart LR
    A[SWIFT Secure Zone Ingress] --> B[ISO 20022 pacs.008 or pacs.009 Parse]
    B --> C[Confidential ACI SEV-SNP Enclave]
    C --> D[PostalAddress LEI BIC Purpose Repair Proposal]
    D --> E[Managed HSM LAU Signing Policy Check]
    E --> F[CorrespondentSwiftIso20022EnclaveRepairGuard]
    F --> G{Status Code}
    G -- 200 --> H[Release to Settlement Queue]
    G -- 202 --> I[FIDO2 Dual-Operator Four-Eyes Approval]
    G -- 403 or 422 or 429 --> J[Block, Correct, or Throttle]
    I --> H
```

## 13) Mermaid: anomaly routing and approval closure

```mermaid
flowchart TD
    A[Attestation and Mutation Validation] --> B{403 Condition Hit}
    B -- Yes --> C[Immediate Reject and Incident Ticket]
    B -- No --> D{422 Condition Hit}
    D -- Yes --> E[Request Evidence Enrichment]
    D -- No --> F{429 Condition Hit}
    F -- Yes --> G[Apply Concurrency Throttle]
    F -- No --> H{202 Condition Hit}
    H -- Yes --> I[Wait for FIDO2 Four-Eyes Signature]
    H -- No --> J[Approve 200 and Emit Audit Record]
    I --> J
```

## 14) Mermaid: multi-country rollout cadence

```mermaid
flowchart LR
    A[Pilot Corridor Set] --> B[Baseline Threshold Telemetry]
    B --> C[Key Rotation and LAU Drill]
    C --> D[High-Value Four-Eyes Simulation]
    D --> E{All Controls Pass}
    E -- Yes --> F[Expand Corridor Coverage]
    E -- No --> G[Freeze Expansion and Replay Evidence]
    G --> B
```

## 15) Decision tree and ROI framework

Decision stage one evaluates isolation trust: does the design provide secure-zone segmentation with attested enclave execution. If not, prioritize that foundation first. Stage two evaluates sensitive-field control: can `InstructedAmount` and `CreditorAccount` IBAN be protected by immutable policy and signature checks. If not, stop before expansion. Stage three evaluates approval accountability: are high-value and high-risk corridor events blocked until dual-operator authorization is present.

ROI should combine three gain channels and four cost channels. Gain channels are cutoff reliability improvement, sanctions and claim risk reduction, and audit-effort reduction. Cost channels are platform run cost, key-governance operations, approval operations, and resilience drills. A model that excludes any of these categories produces misleading conclusions.

Add explainability capacity as a primary KPI: can material decisions be replayed, justified, and approved within SLA without cross-team escalation loops. Higher explainability capacity lowers expansion friction and increases regulator confidence.

## 16) Three-year TCO and sensitivity analysis

### 16.1 Three-year TCO baseline (USD)

| Pattern | Confidential Enclave, Managed HSM & ISO 20022 Repair Engine | SWIFT CSCF Secure-Zone Networking, LAU & FIDO2 Governance SRE | Third-Party SWIFT Bureau Fees (Bottomline / EastNets) & Manual Repair Ops | Cutoff Failure Claims, Non-STP Charges & OFAC / CSCF Audit Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.780M | $0.760M | $0.440M | $0.320M | **$2.300M (1.00x)** |
| Pattern B | $0.380M | $0.580M | $2.760M | $0.420M | **$4.140M (1.80x)** |
| Pattern C | $0.260M | $1.040M | $2.180M | $1.580M | **$5.060M (2.20x)** |
| Pattern D | $0.410M | $0.350M | $0.310M | $5.370M | **$6.440M (2.80x)** |

### 16.2 Sensitivity analysis (repair confidence, sanctions confidence, and inflight repairs)

Sensitivity control should map directly to policy thresholds:  
1. If `iso20022_structured_address_bic_confidence < 0.97`, `422` usually rises because structured repair evidence is insufficient.  
2. If `ofac_sanctions_rescreen_clean_score < 0.99`, `422` rises further and sanctions verification must be strengthened immediately.  
3. If `swift_secure_zone_inflight_repairs > 180`, `429` increases and queue strategy plus capacity allocation must be adjusted.  
4. If `wire_settlement_notional_usd > 5000000.0` or `correspondent_high_risk_corridor_hit=True` without dual-operator signature, `202` rises and approval latency becomes the bottleneck.  

Expansion governance should monitor status-code composition, not throughput alone. If `422` and `202` trend up together for two consecutive weeks, pause expansion, recalibrate controls, and replay evidence before resuming.

## 17) Five-step implementation guide

Step 1: standardize `UetrId` / `SwiftSessionId` lineage and immutable sensitive-field policies.  
Step 2: deploy Secure Zone + Confidential ACI + `Managed HSM` baseline controls.  
Step 3: activate `CorrespondentSwiftIso20022EnclaveRepairGuard` and `OFAC` rescreen integration.  
Step 4: enable FIDO2 dual-operator approval and replay-grade observability dashboards.  
Step 5: expand corridor coverage in controlled waves with monthly key-rotation rehearsal and quarterly stress drills.  

Production readiness means reproducible governance under pressure, not merely automated flow under nominal conditions.

## 18) Good fit vs Not for summary

**Good fit:** institutions with high correspondent-payment exception volume, strict cutoff windows, and strong regulatory audit expectations; organizations that must jointly govern `SWIFT`, `ISO 20022`, `Managed HSM`, `OFAC`, and dual-operator controls in one deterministic model.  

**Not for:** programs seeking rapid output without governance investment; environments unwilling to enforce attestation, key-governance, and approval boundaries; models that allow unconstrained generation to mutate sensitive settlement fields.  

Bottom line: when comparing `Bottomline`, `EastNets`, and enterprise-controlled architectures, the durable choice is the one that integrates confidential execution, cryptographic signing, threshold guards, accountable approvals, and replayable evidence as a single operational system.
