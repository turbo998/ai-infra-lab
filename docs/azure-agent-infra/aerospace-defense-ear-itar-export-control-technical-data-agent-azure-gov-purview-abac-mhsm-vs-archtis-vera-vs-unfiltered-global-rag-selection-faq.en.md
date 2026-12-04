# Aerospace and defense export-control technical-data agent governance selection FAQ (ITAR / EAR / CMMC / Azure Government / Managed HSM / archTIS)

## 1) Executive summary

This guide covers a high-regulation engineering intelligence scenario: governing `2.4M` CAD and PLM engineering drawings, avionics test reports, and USML/ECCN technical-data packages for `18,500` cleared engineers across `14` sovereign and commercial enclaves. The mission is to prevent pre-context export-control violations while preserving engineering collaboration throughput.

Pattern A is the recommended architecture: run the agent inside `Azure Government`, enforce Purview USML/ECCN/CUI chunk markings, validate Entra ABAC claims for nationality/facility/license alignment, anchor sensitive operations to `Managed HSM` FIPS 140-3 Level 3 customer keys, and require Empowered Official review for cross-program TAA synthesis or ECCN reclassification exceptions.

The central principle is pre-retrieval compliance. In export-control environments, post-generation redaction cannot reliably remediate a context-loading violation. Governance must ensure technical data never enters an unauthorized runtime context.

## 2) Business scenario and boundary definition

Export-control engineering platforms operate under overlapping constraints: legal obligations (`ITAR`, `EAR`, `CMMC`), sovereignty obligations (hosting and operator jurisdiction), organizational obligations (program and license boundaries), and delivery obligations (engineering productivity). A single coarse ACL model cannot sustain these constraints at scale.

In practice, many incidents are accidental policy mismatches, not malicious abuse. A user may be platform-authorized but license-misaligned for a specific package. A document may be correctly marked while one retrieved chunk is not. A workload may run in the correct region while key-attestation and audit provenance are incomplete. These are control-plane gaps, not UI gaps.

A robust model should enforce six deterministic boundaries: labeling boundary, identity-claim boundary, license boundary, key-attestation boundary, context-injection boundary, and escalation boundary. If any boundary is soft, compliance consistency collapses under high-volume access.

Pressure periods (joint integration, test-campaign peaks, milestone reviews) intensify extraction bursts. Without deterministic hourly throttling and reason-coded outcomes, organizations can unintentionally weaken controls to preserve throughput.

## 3) Four enterprise implementation patterns

### 3.1 Pattern A (recommended): Azure Government sovereign enclave + Purview chunk labeling + Entra ABAC + Managed HSM + Empowered Official escalation

Pattern A enforces compliance before retrieval. The system first verifies sovereign enclave and HSM attestation, then verifies nationality/facility/license ABAC alignment, then validates chunk-level export-control labels and classification confidence, and only then permits context injection.

This path does not eliminate collaboration; it operationalizes safe collaboration. Compliant requests pass deterministically, invalid requests block with machine-readable causes, and high-consequence exception requests escalate to Empowered Official HITL.

Long-term, Pattern A creates auditable confidence. Each allow, block, throttle, and escalation can be replayed as a deterministic record of who requested what, from which enclave, under which license context, with which key and policy version.

### 3.2 Pattern B: document-centric DRM and ABAC overlays (archTIS NC Protect / Fortra VERA / Seclore)

Pattern B offers strong file-level controls and watermarking. `archTIS` style overlays can materially improve external sharing governance and viewing controls for protected files.

However, file-level governance does not automatically provide chunk-level RAG governance. If chunk-level context filtering is weak, document-level authorization can still leave residual risk in retrieval paths. Additional proxy layers may also increase latency and operational complexity.

At `18,500` engineers, per-seat costs and layered integration overhead become significant. These overlays can be valuable, but they still rely on a sovereign cloud and key-governance foundation to satisfy strict legal requirements.

### 3.3 Pattern C: air-gapped per-program VDI silos without unified ABAC RAG and automated ECCN lineage

Pattern C reduces some cloud exposure by isolating desktops per program, but usually sacrifices engineering reuse and creates repeated effort across dual-use component families.

Classification and labeling are often manual and periodic, reducing freshness and consistency. During audits, teams struggle to prove that every retrieval decision used current and valid classification evidence.

As collaboration requirements increase, silo-to-silo transfer workflows become slow, fragile, and difficult to govern with consistent semantics.

### 3.4 Pattern D (anti-pattern): indexing controlled data into global commercial RAG and relying on post-output regex redaction

Pattern D attempts to fix a pre-context violation with post-output filtering. Once controlled technical data enters a non-compliant context, legal exposure may already exist regardless of later masking.

It also fails against implicit leakage modes. Even if explicit identifiers are removed, geometry, tolerance, or process relationships can still reveal controlled information through inferred outputs.

In aerospace and defense contexts, this pattern is unacceptable from both legal and operational-risk standpoints and should be explicitly prohibited.

## 4) Reference architecture layering

A production architecture should separate eight layers: ingestion, labeling/classification, identity claims, license matching, key and attestation, retrieval execution, exception escalation, and audit/operations telemetry.

Ingestion normalizes CAD/PLM and report metadata. Labeling uses Purview for USML/ECCN/CUI tags. Identity claims come from Entra ABAC (citizenship/facility/program scope). License matching binds TAA/EAR rights. Key control uses `Managed HSM` FIPS 140-3 Level 3. Retrieval applies chunk-level trimming before prompt context injection. Escalation routes special cases to Empowered Official. Audit retains immutable evidence.

A canonical key such as `technical_data_package_id + program_license_id + policy_version` should flow through all layers to guarantee deterministic replay.

Add label-lineage versioning so every historical decision can be explained against the active classification model, human review revision, and policy window at decision time.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A (Azure Government + Purview + ABAC + Managed HSM) | Pattern B (archTIS/VERA style overlays) | Pattern C (air-gapped silos) | Pattern D (global commercial RAG + redaction) |
|---|---|---|---|---|
| 1. Regulatory-boundary consistency | `ITAR`/`EAR` controls are enforced pre-context | File controls are strong, chunk controls may be weaker | Boundaries are conservative but collaboration-fragmented | Pre-context boundary failure risk is high |
| 2. Identity-license precision | ABAC and license claims are tightly coupled | Identity controls exist, cross-layer coupling is heavy | Matching often depends on manual workflow | Controls are frequently post-hoc |
| 3. Chunk-level security trimming | Chunk admission is filtered before prompt context | Document-first controls can miss chunk semantics | Retrieval capability is limited and fragmented | Data can enter context before filtering |
| 4. Sovereignty and operator assurance | `Azure Government` provides attestable sovereign boundary | Requires sovereign foundation beneath overlays | Physical isolation can be strong but inflexible | Sovereign assurance often cannot be proven |
| 5. Key-governance confidence | `Managed HSM` L3 custody is auditable | Encryption can be layered, path complexity increases | Local key models vary by silo | Key and context boundaries are weakly coupled |
| 6. Classification quality and freshness | Label lineage can be continuously calibrated | Depends on external synchronization quality | Manual batch processes reduce freshness | Classification drift risk is high |
| 7. Burst extraction control | Deterministic `120`/hour throttle protects stability | Proxy layers may bottleneck unpredictably | Human throughput becomes limiting factor | Burst exfiltration risk is elevated |
| 8. Collaboration and reuse efficiency | Safe reuse inside governed pathways | Collaboration works with growing overhead | Reuse is weak and repetitive work rises | Short-term speed, long-term unsustainable |
| 9. Operational complexity | Moderate with explicit boundary ownership | Multi-product overlays raise complexity | Silo sprawl increases maintenance burden | Incident response complexity is maximal |
| 10. Audit replay confidence | End-to-end replay is deterministic | Cross-tool reconciliation is harder | Evidence is fragmented across silos | Replay narratives are difficult to defend |
| 11. Expansion adaptability | New programs onboard via policy-pack increments | Expansion constrained by integration and seat spend | Expansion is slow and expensive | Expansion multiplies legal exposure |
| 12. 3-year TCO resilience | Anchors at `$2.150M (1.00x)` | Overlay and licensing spend reach `$3.440M (1.60x)` | Duplicate effort and audit overhead reach `$3.225M (1.50x)` | Fine and remediation reserve reaches `$5.590M (2.60x)` |

## 6) Recommended conclusions and anti-pattern warnings

For export-controlled technical-data intelligence systems, Pattern A is the only approach that simultaneously delivers legal boundary integrity, engineering scalability, and auditable determinism.

Pattern B can strengthen file-distribution controls but should not replace chunk-level sovereign RAG governance. Pattern C can serve narrow high-isolation use cases but should not become the global collaboration backbone. Pattern D is an explicit anti-pattern and should be policy-blocked.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0 defines classification dictionaries, license mappings, ABAC claim contracts, and escalation ownership. Day 1 deploys sovereign retrieval with pre-context controls and key attestation checks. Day 2 institutionalizes weekly blocked/escalated replay, monthly label calibration, and quarterly compliance-efficiency balancing.

Use a dual-axis rollout: first low-risk engineering packages then high-risk USML packages; first single-program scope then controlled cross-program scope. Every expansion wave should include explicit technical, legal, and operational exit criteria.

Establish a dedicated export-control drill week to validate license mappings, surge throttling, cross-program approvals, and audit evidence recovery under pressure conditions.

## 8) Architecture decision Q&A (Q1–Q6)

Q1: Why is pre-retrieval ABAC and license validation mandatory?
A1: Because deemed-export risk can be triggered at context-load time. Post-output filtering cannot reliably remediate a pre-context statutory violation. At `2.4M` artifacts, one mistaken pass can propagate quickly through caching, collaboration threads, and derivative prompts, so a deterministic pre-admission gate is the only defensible baseline.

Q2: Why use a `0.95` classification-confidence floor?
A2: Below `0.95`, misclassification risk rises materially at USML/ECCN boundaries. Reject-and-review is safer than low-confidence pass-through in controlled environments. Operationally, low-confidence requests should auto-create remediation tickets with explicit SLAs so review velocity remains predictable without bypassing legal controls.

Q3: Why anchor primary governance in `Azure Government`?
A3: Sovereign boundary and operator assurances are legal primitives in this domain. Without them, downstream controls are weakened regardless of application logic quality. In a `14`-enclave operating model, loss of sovereign provenance in any one hop undermines key, logging, and approval evidence chains at audit time.

Q4: What does `Managed HSM` contribute beyond ordinary key management?
A4: It provides attestable, high-assurance key custody and auditability aligned with FIPS 140-3 Level 3 expectations, reducing uncertainty in cryptographic control narratives. It also standardizes key lifecycle events, revocation behavior, and dual-control evidence so cross-program approvals do not rely on inconsistent team-specific key practices.

Q5: Why throttle at `120` hourly extraction requests?
A5: It prevents high-speed bulk extraction from overwhelming control and audit pathways while preserving predictable throughput for compliant engineering workflows. Coupled with queue tiering, the cap helps isolate suspicious high-volume bursts from ordinary design queries without turning compliance into a blanket slowdown.

Q6: What demonstrates safe scale-out readiness?
A6: At `2.4M` documents, `18,500` users, and `14` enclaves, verify stability of `0.95` confidence gate outcomes, `120` throttle behavior, escalation closure latency, cross-enclave consistency, and FIPS `140-3` Level `3` attestation completeness before expansion. Require at least two consecutive release windows without high-priority compliance alerts before opening the next onboarding wave.

Additional guidance: divide each quarter into `3` phases of `4` weeks, monitor auto-pass precision, reject precision, escalation latency, and audit sample pass rates, and freeze expansion if any key metric degrades for `2` consecutive weeks.

Add a counterfactual review track: for every blocked request, record the legal impact if it had been allowed and the delivery impact if it was a false reject. This keeps leadership focused on both compliance exposure and engineering throughput, rather than optimizing only for pass-rate optics.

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


class AerospaceExportControlTechnicalDataAbacGuard:
    """Deterministic guard for aerospace/defense export-control technical data access."""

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

    def evaluate(
        self,
        *,
        sovereign_enclave_and_mhsm_fips140_3_verified: bool,
        citizenship_and_taa_license_abac_matched: bool,
        purview_usml_eccn_label_present: bool,
        eccn_usml_classification_confidence: float,
        hourly_plm_chunk_export_requests: int,
        cross_program_taa_synthesis_requested: bool,
        eccn_jurisdiction_reclassification_flag: bool,
        empowered_official_hitl_approved: bool,
    ) -> Decision:
        self._require_int("hourly_plm_chunk_export_requests", hourly_plm_chunk_export_requests)
        self._require_float("eccn_usml_classification_confidence", eccn_usml_classification_confidence)

        eccn_usml_classification_confidence = float(eccn_usml_classification_confidence)

        if empowered_official_hitl_approved and not (
            cross_program_taa_synthesis_requested or eccn_jurisdiction_reclassification_flag
        ):
            raise ValueError(
                "empowered_official_hitl_approved=True requires cross-program TAA synthesis or ECCN reclassification"
            )

        if (not sovereign_enclave_and_mhsm_fips140_3_verified) or (not citizenship_and_taa_license_abac_matched):
            return Decision(
                403,
                "BLOCK_DEEMED_EXPORT_CITIZENSHIP_ENCLAVE_OR_MHSM_VIOLATION",
                "Sovereign enclave or ABAC license/citizenship requirements are not satisfied.",
            )

        if (not purview_usml_eccn_label_present) or eccn_usml_classification_confidence < 0.95:
            return Decision(
                422,
                "REJECT_UNMARKED_TECHNICAL_DATA_OR_LOW_ECCN_CONFIDENCE",
                "Required export-control labels are missing or classification confidence is below threshold.",
            )

        if hourly_plm_chunk_export_requests > 120:
            return Decision(
                429,
                "THROTTLE_BULK_PLM_TECHNICAL_DATA_EXTRACTION_SURGE",
                "Bulk technical-data extraction exceeded hourly throttle cap.",
            )

        if (cross_program_taa_synthesis_requested or eccn_jurisdiction_reclassification_flag) and not empowered_official_hitl_approved:
            return Decision(
                202,
                "ESCALATE_TAA_CROSS_PROGRAM_OR_RECLASSIFICATION_EO_HITL",
                "Cross-program synthesis or ECCN reclassification requires Empowered Official HITL review.",
            )

        return Decision(
            200,
            "PERMIT_ABAC_TRIMMED_SOVEREIGN_ENCLAVE_RAG_RESPONSE",
            "Request passed ABAC, labeling, enclave, and throttling controls.",
        )


if __name__ == "__main__":
    guard = AerospaceExportControlTechnicalDataAbacGuard()

    f1 = guard.evaluate(
        sovereign_enclave_and_mhsm_fips140_3_verified=False,
        citizenship_and_taa_license_abac_matched=True,
        purview_usml_eccn_label_present=True,
        eccn_usml_classification_confidence=0.99,
        hourly_plm_chunk_export_requests=10,
        cross_program_taa_synthesis_requested=False,
        eccn_jurisdiction_reclassification_flag=False,
        empowered_official_hitl_approved=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        sovereign_enclave_and_mhsm_fips140_3_verified=True,
        citizenship_and_taa_license_abac_matched=True,
        purview_usml_eccn_label_present=False,
        eccn_usml_classification_confidence=0.99,
        hourly_plm_chunk_export_requests=10,
        cross_program_taa_synthesis_requested=False,
        eccn_jurisdiction_reclassification_flag=False,
        empowered_official_hitl_approved=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        sovereign_enclave_and_mhsm_fips140_3_verified=True,
        citizenship_and_taa_license_abac_matched=True,
        purview_usml_eccn_label_present=True,
        eccn_usml_classification_confidence=0.98,
        hourly_plm_chunk_export_requests=121,
        cross_program_taa_synthesis_requested=False,
        eccn_jurisdiction_reclassification_flag=False,
        empowered_official_hitl_approved=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        sovereign_enclave_and_mhsm_fips140_3_verified=True,
        citizenship_and_taa_license_abac_matched=True,
        purview_usml_eccn_label_present=True,
        eccn_usml_classification_confidence=0.98,
        hourly_plm_chunk_export_requests=40,
        cross_program_taa_synthesis_requested=True,
        eccn_jurisdiction_reclassification_flag=False,
        empowered_official_hitl_approved=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        sovereign_enclave_and_mhsm_fips140_3_verified=True,
        citizenship_and_taa_license_abac_matched=True,
        purview_usml_eccn_label_present=True,
        eccn_usml_classification_confidence=0.99,
        hourly_plm_chunk_export_requests=40,
        cross_program_taa_synthesis_requested=False,
        eccn_jurisdiction_reclassification_flag=False,
        empowered_official_hitl_approved=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            sovereign_enclave_and_mhsm_fips140_3_verified=True,
            citizenship_and_taa_license_abac_matched=True,
            purview_usml_eccn_label_present=True,
            eccn_usml_classification_confidence=0.99,
            hourly_plm_chunk_export_requests=True,
            cross_program_taa_synthesis_requested=False,
            eccn_jurisdiction_reclassification_flag=False,
            empowered_official_hitl_approved=False,
        )
        raise AssertionError("bool-int rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            sovereign_enclave_and_mhsm_fips140_3_verified=True,
            citizenship_and_taa_license_abac_matched=True,
            purview_usml_eccn_label_present=True,
            eccn_usml_classification_confidence=float("nan"),
            hourly_plm_chunk_export_requests=10,
            cross_program_taa_synthesis_requested=False,
            eccn_jurisdiction_reclassification_flag=False,
            empowered_official_hitl_approved=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            sovereign_enclave_and_mhsm_fips140_3_verified=True,
            citizenship_and_taa_license_abac_matched=True,
            purview_usml_eccn_label_present=True,
            eccn_usml_classification_confidence=0.99,
            hourly_plm_chunk_export_requests=10,
            cross_program_taa_synthesis_requested=False,
            eccn_jurisdiction_reclassification_flag=False,
            empowered_official_hitl_approved=True,
        )
        raise AssertionError("cross-field invariant not triggered")
    except ValueError:
        pass

    print("AerospaceExportControlTechnicalDataAbacGuard: all assertions passed.")
```

## 10) Policy input and decision output example (JSON)

```json
{
  "request_id": "export-control-technical-data-2026-12-05-01",
  "technical_data_package_id": "TDP-USML-AVIONICS-000241",
  "program_license_id": "TAA-2026-ALPHA-118",
  "document_volume": "2.4M",
  "engineer_population": 18500,
  "sovereign_enclaves": 14,
  "eccn_usml_classification_confidence": 0.97,
  "hourly_plm_chunk_export_requests": 84,
  "sovereign_enclave_and_mhsm_fips140_3_verified": true,
  "citizenship_and_taa_license_abac_matched": true,
  "purview_usml_eccn_label_present": true,
  "cross_program_taa_synthesis_requested": false,
  "eccn_jurisdiction_reclassification_flag": false,
  "required_action": "PERMIT_ABAC_TRIMMED_SOVEREIGN_ENCLAVE_RAG_RESPONSE"
}
```

## 11) Audit and observability query (KQL)

```kql
let horizon = 30d;
let guard = ExportControlAbacGuard_CL
| where TimeGenerated > ago(horizon)
| extend JoinTechnicalDataPackageId = tostring(technicalDataPackageId_s),
         JoinProgramLicenseId = tostring(programLicenseId_s),
         GuardDecision = tostring(decision_s),
         GuardStatus = toint(statusCode_d),
         Confidence = todouble(eccnUsmlClassificationConfidence_d),
         HourlyRequests = toint(hourlyPlmChunkExportRequests_d);
let audit = AzureGovPurviewMhsmAudit_CL
| where TimeGenerated > ago(horizon)
| extend JoinTechnicalDataPackageId = tostring(technicalDataPackageId_s),
         JoinProgramLicenseId = tostring(programLicenseId_s),
         LabelFamily = tostring(labelFamily_s),
         Enclave = tostring(enclave_s),
         Facility = tostring(facility_s);
guard
| join kind=leftouter (audit) on JoinTechnicalDataPackageId, JoinProgramLicenseId
| project-away JoinTechnicalDataPackageId1, JoinProgramLicenseId1
| summarize
    TotalRequests = count(),
    Blocked403 = countif(GuardStatus == 403),
    Rejected422 = countif(GuardStatus == 422),
    Throttled429 = countif(GuardStatus == 429),
    Escalated202 = countif(GuardStatus == 202),
    Approved200 = countif(GuardStatus == 200),
    AvgConfidence = round(avg(Confidence), 4),
    P95HourlyRequests = percentile(HourlyRequests, 95),
    DistinctPackages = dcount(JoinTechnicalDataPackageId),
    DistinctLicenses = dcount(JoinProgramLicenseId)
    by LabelFamily, Enclave, Facility
| extend
    BlockRate = round(100.0 * todouble(Blocked403) / todouble(coalesce(TotalRequests, 1)), 2),
    RejectRate = round(100.0 * todouble(Rejected422) / todouble(coalesce(TotalRequests, 1)), 2),
    EscalationRate = round(100.0 * todouble(Escalated202) / todouble(coalesce(TotalRequests, 1)), 2)
| order by TotalRequests desc
```

## 12) Mermaid: sovereign pre-retrieval gate flow

```mermaid
flowchart LR
    A[Engineer Query] --> B[Enclave and MHSM Attestation]
    B --> C[Citizenship and License ABAC Check]
    C --> D[Purview USML/ECCN Chunk Validation]
    D --> E[Deterministic Guard]
    E -->|200| F[Sovereign RAG Response]
    E -->|202| G[Empowered Official HITL]
    E -->|403 422| H[Block with Compliance Reason]
    E -->|429| I[Throttle Extraction Queue]
```

## 13) Mermaid: cross-program escalation chain

```mermaid
sequenceDiagram
    participant User as Cleared Engineer
    participant Guard as ABAC Guard
    participant EO as Empowered Official
    participant Vault as Managed HSM
    User->>Guard: Request cross-program synthesis
    Guard->>Vault: Verify enclave key attestation
    Guard-->>User: 202 escalation required
    Guard->>EO: Submit evidence package
    EO-->>Guard: Approve or reject
    Guard-->>User: Final decision and audit trail
```

## 14) Mermaid: bulk extraction throttling control

```mermaid
graph TD
    R[PLM Chunk Export Requests per Hour] --> T{Requests > 120?}
    T -->|No| P[Permit with ABAC-trimmed retrieval]
    T -->|Yes| Q[Throttle 429 and queue review]
    Q --> E[Export-Control Operations Review]
```

## 15) Decision tree and ROI framework

Start with three gating questions: must pre-context `ITAR` and `EAR` controls be guaranteed, must nationality and license claims map to chunk-level retrieval, and must sovereign enclave plus high-assurance key custody be attestable? If any answer is yes at scale, Pattern A should be the default architecture candidate.

ROI should be calculated across three dimensions: engineering productivity uplift, violation-risk reduction, and audit-evidence efficiency. Throughput-only ROI underestimates legal externalities and overestimates sustainable benefit.

Use sensitivity tiers for controlled data classes: high-sensitivity USML, controlled EAR, and civil/commercial classes. Tiered controls avoid applying low-assurance assumptions to high-consequence data.

Pattern B can strengthen document distribution governance. Pattern C can serve isolated pockets. Pattern D should remain an explicit prohibited route.

## 16) 3-year TCO and sensitivity analysis

### 16.1 3-year baseline TCO (USD)

| Pattern | Azure Government & Managed HSM Enclave Runtime | Purview USML/ECCN Tagging, Entra ABAC & SecOps | Third-Party DRM Suite & Duplicate VDI Silo Spend | Deemed-Export Fine, Debarment & Audit Remediation Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A (Recommended) | $0.680M | $0.790M | $0.360M | $0.320M | **$2.150M (1.00x)** |
| Pattern B (Overlay Suites) | $0.640M | $0.680M | $1.740M | $0.380M | **$3.440M (1.60x)** |
| Pattern C (Silo Isolation) | $0.520M | $0.910M | $1.180M | $0.615M | **$3.225M (1.50x)** |
| Pattern D (Post-filtering) | $0.310M | $0.540M | $0.290M | $4.450M | **$5.590M (2.60x)** |

### 16.2 Sensitivity analysis (classification and throttle thresholds)

Reducing confidence threshold from `0.95` to `0.90` can raise short-term pass rates while materially increasing misclassification and unauthorized-context risk. Raising hourly throttle from `120` to `180` can improve burst throughput while increasing extraction-exposure risk during pressure windows.

Governance should treat retrieval efficiency and legal boundary integrity as co-equal KPIs. When tradeoffs appear, preserve statutory controls first and optimize operational pathways second.

## 17) Five-step implementation guide

Step 1 establishes label and license dictionaries. Step 2 standardizes ABAC claim validation. Step 3 enforces sovereign enclave and key-attestation controls. Step 4 expands cautiously into cross-program scenarios. Step 5 institutionalizes weekly blocked/escalated replay and quarterly policy recalibration.

Each step requires explicit exit criteria: reject precision, escalation closure time, throttle quality, and audit sample pass rate. Expansion without exit criteria produces boundary drift.

Create a joint export-control operations review loop across legal, engineering, security, and compliance stakeholders so policy updates remain both legally grounded and operationally realistic.

## 18) Good fit vs Not for summary

Good fit: organizations that must preserve strict `ITAR`/`EAR`/`CMMC` boundaries while enabling high-volume engineering collaboration with sovereign hosting, key attestation, and replayable audit evidence.

Not for: teams that prioritize retrieval speed over pre-context legal controls, cannot maintain label lineage, or rely on post-generation filtering as a substitute for sovereign gatekeeping.

When `ITAR`, `EAR`, `CMMC`, `Azure Government`, `Managed HSM`, and `archTIS` overlay capabilities are aligned in one deterministic control plane, technical-data agents can support collaboration without sacrificing legal boundary integrity.
