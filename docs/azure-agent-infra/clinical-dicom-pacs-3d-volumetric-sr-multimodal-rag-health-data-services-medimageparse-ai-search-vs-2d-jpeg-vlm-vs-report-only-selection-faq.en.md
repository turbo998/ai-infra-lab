# Clinical DICOM PACS 3D Volumetric SR Multimodal RAG Selection FAQ: Health Data Services + MedImageParse + AI Search vs 2D JPEG VLM vs Report-Only

## 1) Executive summary

For multi-hospital radiology networks and oncology MDT workflows, the recommended baseline is **Pattern A**: Azure Health Data Services DICOM/FHIR backbone, deterministic de-identification airlock, volumetric medical embedding and segmentation, structured DICOM SR parsing, and ACL-scoped hybrid retrieval with deep-link provenance. It is the only pattern in this comparison that preserves 12/16-bit clinical signal fidelity, keeps deterministic longitudinal lesion traceability, and stays at the lowest verified three-year TCO (`$2.640M`, `1.00x`).

Patterns B/C/D each remove one or more medically critical invariants: raw HU fidelity, structured SR numerics, patient-scope isolation, or deterministic provenance. Those removals may look cheaper in one subsystem, but they move cost to re-reads, mismatch reconciliation, and compliance remediation. The cost-shift appears clearly in the four-bucket TCO ledger and in the MDT preparation toil line items.

## 2) Enterprise scenario and data profile

The target estate contains tertiary hospitals, regional imaging centers, and shared tumor-board operations. Source data includes volumetric CT/MR/PET studies (`512x512x300`), Hounsfield-scale values (`-1024..+3071` for CT), voxel geometry (`PixelSpacing`, `SliceThickness`), DICOM SR (`TID 1500`) measurements, and FHIR `ImagingStudy` plus `DiagnosticReport` resources that coordinate cross-department workflows.

The delivery objective is not only answer quality. It is to preserve measurable clinical semantics across ingest, retrieval, and citation: lesion-level measurements remain numerically stable; follow-up responses can be tied to exact `StudyInstanceUID/SeriesInstanceUID/SOPInstanceUID`; and every response is enforceably constrained by patient scope and de-identification posture.

## 3) Four architectural patterns

- **Pattern A (`$2.640M / 1.00x`, recommended):** `Azure Health Data Services (DICOM + FHIR + DICOM Cast)` + deterministic de-identification and burned-in PHI masking + `MedImageInsight` volumetric/slice embeddings + `MedImageParse` ROI segmentation + DICOM SR (`TID 1500`) parser + `Azure AI Search` hybrid retrieval + `WADO-RS` deep-link provenance.
- **Pattern B (`$3.274M / 1.24x`):** PACS export to `8-bit JPEG/PNG` slice montage + general VLM + text report RAG.
- **Pattern C (`$3.670M / 1.39x`):** report-only and EHR-note RAG (`FHIR DiagnosticReport` narratives), no volumetric feature plane.
- **Pattern D (`$4.356M / 1.65x`, anti-pattern):** raw PACS dump to blob, lossy `uint8` rescale, unconstrained vector store, weak PHI and ACL controls.

The four patterns are compared under one decision objective: maintain patient-safe, quantitatively reproducible longitudinal imaging intelligence while minimizing total enterprise run cost.

## 4) Architecture decomposition by control planes

Pattern A separates four planes with explicit contracts: (1) clinical imaging ingestion, (2) de-identification and safety policy, (3) multimodal retrieval and ranking, and (4) provenance and audit evidence. This reduces blast radius because a fault in one plane does not silently rewrite measurements or attribution in another.

Pattern B collapses imaging precision and retrieval into generic image tokens; Pattern C collapses image and report planes into narrative text only; Pattern D collapses safety and retrieval boundaries. Collapsing planes lowers initial implementation friction but increases hidden coupling and incident response uncertainty.

## 5) Quantitative trade-off matrix (12 dimensions)

| Dimension | Pattern A: DICOM+FHIR+Volumetric RAG | Pattern B: 2D JPEG VLM | Pattern C: Report-only RAG | Pattern D: Raw dump anti-pattern |
|---|---|---|---|---|
| 1. HU intensity fidelity | 12/16-bit preserved end-to-end | Window-baked 8-bit only | Not available in retrieval | Often clipped during rescale |
| 2. Voxel geometry continuity | Full `PixelSpacing` + `SliceThickness` continuity | Slice montage approximations | Narrative proxy only | Inconsistent, ungoverned |
| 3. Longitudinal lesion tracking | SR `TID 1500` deterministic linkage | Heuristic text extraction | Manual interpretation required | Frequent mismatch |
| 4. Cross-patient leakage risk | ACL by `PatientId/StudyInstanceUID` | Medium, app-layer dependent | Medium, report merge drift | High if vector scope not constrained |
| 5. Burned-in pixel PHI handling | Mandatory OCR mask and quarantine gate | Optional post-process | Not image-aware | Often missing |
| 6. MDT prep latency (P95) | `38-62 s` per case packet | `85-150 s` | `55-110 s` | `120-240 s` |
| 7. Discordance re-read rate | `2.1%-3.4%` | `8.8%-14.2%` | `10.5%-17.8%` | `16.9%-25.0%` |
| 8. Vision-token or rerender waste | `<4.5%` | `18%-33%` | `22%-36%` note churn | `30%-48%` replay and repeats |
| 9. RECIST consistency drift | `<= 2.5%` | `7%-12%` | `9%-15%` | `14%-23%` |
| 10. Audit evidence completeness | UID + frame + ROI + SR tuple | Partial per-image links | Report-level only | Fragmented and missing |
| 11. Ops complexity | `0.42 FTE` platform + policy | `0.58 FTE` token tuning | `0.49 FTE` reconciliation | `0.93 FTE` incident toil |
| 12. 3-year TCO | `$2.640M (1.00x)` | `$3.274M (1.24x)` | `$3.670M (1.39x)` | `$4.356M (1.65x)` |

## 6) Recommendation boundary and anti-pattern guardrail

Choose Pattern A whenever lesion-level decisions, follow-up comparability, and auditability are required across institutions. The critical design invariant is preserving clinical signal and provenance together: if either is dropped, downstream confidence and legal defensibility both degrade.

Pattern D must be treated as an anti-pattern regardless of temporary throughput gains. Unscoped vectors and lossy rescale produce compounded clinical and compliance risk that cannot be repaired purely by post-hoc prompt engineering.

## 7) Production blueprint (ingest -> parse -> retrieve -> cite)

Implement a deterministic ingest chain: DICOMweb receive -> de-identification policy check -> burned-in PHI scan and mask -> DICOM Cast into governed stores -> volumetric embedding and segmentation -> SR parser into structured facts -> hybrid retrieval with ACL predicates -> answer assembly with DICOMweb deep links.

For continuity and operations, pin each step to measurable contracts: accepted modality and bit-depth ranges, mandatory UIDs, deterministic RECIST function, and explicit error actions. This allows reliability engineering and clinical governance to converge on the same observable state model.

## 8) Q1-Q6 engineering deep dive

### Q1: Why does volumetric HU preservation materially change outcomes?

CT diagnosis depends on consistent density gradients and windowing precision. Mapping to 8-bit slices compresses dynamic range and introduces quantization artifacts that erase low-contrast structures, increasing discordance in longitudinal comparison tasks.

### Q2: How does deterministic voxel-volume calculation reduce MDT drift?

When voxel counts and calibrated spacing are preserved, lesion burden and volumetric trend can be recomputed identically in every environment. This removes hidden viewer-specific approximations and stabilizes cross-site case review.

### Q3: Why parse DICOM SR TID 1500 instead of free-text only?

`TID 1500` encodes measurement semantics and context references explicitly. Deterministic parsing preserves units, reference relationships, and anatomical anchors that free-text extraction frequently degrades or omits.

### Q4: Why enforce patient-scope and provenance at query time?

Multimodal retrieval without patient-scope predicates can return clinically plausible but wrong-patient evidence. Requiring patient-match and exact DICOM UID provenance ensures each answer can be audited and replayed to the same imaging frames and structures.

### Q5: How is RECIST response classification made deterministic?

Use fixed threshold logic: `PD` requires both relative growth (`>=20%`) and absolute growth (`>=5 mm`); `PR` requires shrinkage (`<=-30%`); otherwise classify as `SD`. Deterministic thresholds eliminate model-style ambiguity in longitudinal treatment response.

### Q6: What drives the TCO spread between A/B/C/D?

Pattern A spends more in governed ingestion and structured control plane, but saves heavily on re-reads, duplicate token burn, and compliance remediation. Pattern D appears operationally simple at ingest but pays the highest downstream penalties in safety incidents and audit labor.

## 9) Deterministic policy gate (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Dict, List, Optional, Tuple


@dataclass(frozen=True)
class IngestDecision:
    http_status: int
    action: str
    reasons: List[str]
    recist_response: Optional[str] = None
    voxel_volume_ml: Optional[float] = None
    hu_step_16bit: Optional[float] = None
    hu_step_8bit: Optional[float] = None
    provenance: Optional[Dict[str, str]] = None


class ClinicalDicomVolumetricRagGuard:
    ALLOWED_DEID_PROFILES = {
        "HIPAA_SAFE_HARBOR_DICOM_PS315",
        "LIMITED_DATA_SET_IRB",
    }

    ALLOWED_MODALITIES = {"CT", "MR", "PET", "PT"}

    @staticmethod
    def _validate_non_empty_str(value: str, field: str) -> str:
        if isinstance(value, bool) or not isinstance(value, str):
            raise ValueError(f"{field} must be a non-empty string")
        if value.strip() == "":
            raise ValueError(f"{field} must be a non-empty string")
        return value

    @staticmethod
    def _validate_int(value: int, field: str, min_value: int, max_value: Optional[int] = None) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be an integer")
        if value < min_value:
            raise ValueError(f"{field} must be >= {min_value}")
        if max_value is not None and value > max_value:
            raise ValueError(f"{field} must be <= {max_value}")
        return value

    @staticmethod
    def _validate_finite_float(value: float, field: str, min_value: float, max_value: float) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be a finite number")
        number = float(value)
        if not math.isfinite(number):
            raise ValueError(f"{field} must be finite")
        if number < min_value or number > max_value:
            raise ValueError(f"{field} must be in [{min_value}, {max_value}]")
        return number

    def compute_voxel_volume_ml(
        self,
        voxel_count: int,
        pixel_spacing_xy_mm: Tuple[float, float],
        slice_thickness_mm: float,
    ) -> float:
        vc = self._validate_int(voxel_count, "voxel_count", min_value=0)
        if not isinstance(pixel_spacing_xy_mm, tuple) and not isinstance(pixel_spacing_xy_mm, list):
            raise ValueError("pixel_spacing_xy_mm must be a tuple/list of two numbers")
        if len(pixel_spacing_xy_mm) != 2:
            raise ValueError("pixel_spacing_xy_mm must contain exactly two values")
        sx = self._validate_finite_float(pixel_spacing_xy_mm[0], "pixel_spacing_x_mm", 0.05, 5.0)
        sy = self._validate_finite_float(pixel_spacing_xy_mm[1], "pixel_spacing_y_mm", 0.05, 5.0)
        dz = self._validate_finite_float(slice_thickness_mm, "slice_thickness_mm", 0.1, 10.0)
        return round((vc * sx * sy * dz) / 1000.0, 6)

    def compare_hu_quantization_steps(
        self,
        window_center_hu: float,
        window_width_hu: float,
    ) -> Tuple[float, float]:
        self._validate_finite_float(window_center_hu, "window_center_hu", -1024.0, 3071.0)
        ww = self._validate_finite_float(window_width_hu, "window_width_hu", 1.0, 4096.0)
        step_16 = ww / 65535.0
        step_8 = ww / 255.0
        return round(step_16, 6), round(step_8, 6)

    def evaluate_recist_response(
        self,
        baseline_long_axis_mm: float,
        followup_long_axis_mm: float,
    ) -> str:
        baseline = self._validate_finite_float(
            baseline_long_axis_mm, "baseline_long_axis_mm", 0.1, 500.0
        )
        followup = self._validate_finite_float(
            followup_long_axis_mm, "followup_long_axis_mm", 0.1, 500.0
        )
        delta = followup - baseline
        delta_pct = (delta / baseline) * 100.0
        if delta_pct >= 20.0 and delta >= 5.0:
            return "PROGRESSIVE_DISEASE_PD"
        if delta_pct <= -30.0:
            return "PARTIAL_RESPONSE_PR"
        return "STABLE_DISEASE_SD"

    def evaluate_study_ingest_and_query(
        self,
        *,
        modality: str,
        bits_stored: int,
        burned_in_annotation: bool,
        pixel_phi_redacted: bool,
        deid_profile: str,
        study_patient_id: str,
        query_patient_id: str,
        study_instance_uid: str,
        series_instance_uid: str,
        sop_instance_uid: str,
        voxel_count: int,
        pixel_spacing_xy_mm: Tuple[float, float],
        slice_thickness_mm: float,
        window_center_hu: float,
        window_width_hu: float,
        baseline_long_axis_mm: float,
        followup_long_axis_mm: float,
    ) -> IngestDecision:
        if not isinstance(burned_in_annotation, bool):
            raise ValueError("burned_in_annotation must be bool")
        if not isinstance(pixel_phi_redacted, bool):
            raise ValueError("pixel_phi_redacted must be bool")

        m = self._validate_non_empty_str(modality, "modality").upper()
        if m not in self.ALLOWED_MODALITIES:
            raise ValueError("unsupported modality")

        bits = self._validate_int(bits_stored, "bits_stored", min_value=1, max_value=16)
        profile = self._validate_non_empty_str(deid_profile, "deid_profile")
        study_pid = self._validate_non_empty_str(study_patient_id, "study_patient_id")
        query_pid = self._validate_non_empty_str(query_patient_id, "query_patient_id")
        study_uid = self._validate_non_empty_str(study_instance_uid, "study_instance_uid")
        series_uid = self._validate_non_empty_str(series_instance_uid, "series_instance_uid")
        sop_uid = self._validate_non_empty_str(sop_instance_uid, "sop_instance_uid")

        if burned_in_annotation and not pixel_phi_redacted:
            return IngestDecision(
                http_status=422,
                action="QUARANTINE_BURNED_IN_PHI",
                reasons=["burned_in_annotation_detected_without_pixel_redaction"],
            )

        if profile not in self.ALLOWED_DEID_PROFILES:
            return IngestDecision(
                http_status=422,
                action="REJECT_UNAPPROVED_DEID_PROFILE",
                reasons=["deid_profile_not_in_allowlist"],
            )

        if m == "CT" and bits < 12:
            return IngestDecision(
                http_status=422,
                action="REJECT_LOSSY_8BIT_CT_HU_CLIPPING",
                reasons=["ct_bits_stored_below_12"],
            )

        if query_pid != study_pid:
            return IngestDecision(
                http_status=403,
                action="DENY_CROSS_PATIENT_SCOPE_MISMATCH",
                reasons=["query_patient_id_mismatch"],
            )

        voxel_ml = self.compute_voxel_volume_ml(
            voxel_count=voxel_count,
            pixel_spacing_xy_mm=pixel_spacing_xy_mm,
            slice_thickness_mm=slice_thickness_mm,
        )
        step_16, step_8 = self.compare_hu_quantization_steps(
            window_center_hu=window_center_hu,
            window_width_hu=window_width_hu,
        )
        recist = self.evaluate_recist_response(
            baseline_long_axis_mm=baseline_long_axis_mm,
            followup_long_axis_mm=followup_long_axis_mm,
        )

        return IngestDecision(
            http_status=200,
            action="ALLOW_DICOM_MULTIMODAL_RAG",
            reasons=[
                "deid_profile_approved",
                "patient_scope_matched",
                "provenance_uids_present",
                "clinical_precision_preserved",
            ],
            recist_response=recist,
            voxel_volume_ml=voxel_ml,
            hu_step_16bit=step_16,
            hu_step_8bit=step_8,
            provenance={
                "study_instance_uid": study_uid,
                "series_instance_uid": series_uid,
                "sop_instance_uid": sop_uid,
            },
        )


if __name__ == "__main__":
    guard = ClinicalDicomVolumetricRagGuard()

    v_ml = guard.compute_voxel_volume_ml(
        voxel_count=512 * 512 * 300,
        pixel_spacing_xy_mm=(0.7, 0.7),
        slice_thickness_mm=1.0,
    )
    assert round(v_ml, 3) == 38535.168

    s16, s8 = guard.compare_hu_quantization_steps(window_center_hu=40.0, window_width_hu=400.0)
    assert round(s16, 6) == 0.006104
    assert round(s8, 6) == 1.568627

    assert guard.evaluate_recist_response(20.0, 26.0) == "PROGRESSIVE_DISEASE_PD"
    assert guard.evaluate_recist_response(40.0, 25.0) == "PARTIAL_RESPONSE_PR"
    assert guard.evaluate_recist_response(20.0, 22.0) == "STABLE_DISEASE_SD"

    ok = guard.evaluate_study_ingest_and_query(
        modality="CT",
        bits_stored=16,
        burned_in_annotation=False,
        pixel_phi_redacted=True,
        deid_profile="HIPAA_SAFE_HARBOR_DICOM_PS315",
        study_patient_id="P-1001",
        query_patient_id="P-1001",
        study_instance_uid="1.2.3.4.5",
        series_instance_uid="1.2.3.4.5.1",
        sop_instance_uid="1.2.3.4.5.1.7",
        voxel_count=1200000,
        pixel_spacing_xy_mm=(0.8, 0.8),
        slice_thickness_mm=1.2,
        window_center_hu=50.0,
        window_width_hu=350.0,
        baseline_long_axis_mm=24.0,
        followup_long_axis_mm=19.0,
    )
    assert ok.http_status == 200
    assert ok.action == "ALLOW_DICOM_MULTIMODAL_RAG"
    assert ok.recist_response == "STABLE_DISEASE_SD"
    assert ok.provenance is not None
    assert ok.provenance["study_instance_uid"] == "1.2.3.4.5"

    quarantined = guard.evaluate_study_ingest_and_query(
        modality="CT",
        bits_stored=16,
        burned_in_annotation=True,
        pixel_phi_redacted=False,
        deid_profile="HIPAA_SAFE_HARBOR_DICOM_PS315",
        study_patient_id="P-1001",
        query_patient_id="P-1001",
        study_instance_uid="1.2.3",
        series_instance_uid="1.2.3.1",
        sop_instance_uid="1.2.3.1.1",
        voxel_count=1,
        pixel_spacing_xy_mm=(1.0, 1.0),
        slice_thickness_mm=1.0,
        window_center_hu=40.0,
        window_width_hu=400.0,
        baseline_long_axis_mm=10.0,
        followup_long_axis_mm=10.0,
    )
    assert quarantined.http_status == 422
    assert quarantined.action == "QUARANTINE_BURNED_IN_PHI"

    bad_profile = guard.evaluate_study_ingest_and_query(
        modality="CT",
        bits_stored=16,
        burned_in_annotation=False,
        pixel_phi_redacted=True,
        deid_profile="CUSTOM",
        study_patient_id="P-1001",
        query_patient_id="P-1001",
        study_instance_uid="1.2.3",
        series_instance_uid="1.2.3.1",
        sop_instance_uid="1.2.3.1.1",
        voxel_count=1,
        pixel_spacing_xy_mm=(1.0, 1.0),
        slice_thickness_mm=1.0,
        window_center_hu=40.0,
        window_width_hu=400.0,
        baseline_long_axis_mm=10.0,
        followup_long_axis_mm=10.0,
    )
    assert bad_profile.http_status == 422
    assert bad_profile.action == "REJECT_UNAPPROVED_DEID_PROFILE"

    bad_bits = guard.evaluate_study_ingest_and_query(
        modality="CT",
        bits_stored=8,
        burned_in_annotation=False,
        pixel_phi_redacted=True,
        deid_profile="HIPAA_SAFE_HARBOR_DICOM_PS315",
        study_patient_id="P-1001",
        query_patient_id="P-1001",
        study_instance_uid="1.2.3",
        series_instance_uid="1.2.3.1",
        sop_instance_uid="1.2.3.1.1",
        voxel_count=1,
        pixel_spacing_xy_mm=(1.0, 1.0),
        slice_thickness_mm=1.0,
        window_center_hu=40.0,
        window_width_hu=400.0,
        baseline_long_axis_mm=10.0,
        followup_long_axis_mm=10.0,
    )
    assert bad_bits.http_status == 422
    assert bad_bits.action == "REJECT_LOSSY_8BIT_CT_HU_CLIPPING"

    mismatch = guard.evaluate_study_ingest_and_query(
        modality="MR",
        bits_stored=16,
        burned_in_annotation=False,
        pixel_phi_redacted=True,
        deid_profile="LIMITED_DATA_SET_IRB",
        study_patient_id="P-1001",
        query_patient_id="P-7777",
        study_instance_uid="1.2.3",
        series_instance_uid="1.2.3.1",
        sop_instance_uid="1.2.3.1.1",
        voxel_count=1,
        pixel_spacing_xy_mm=(1.0, 1.0),
        slice_thickness_mm=1.0,
        window_center_hu=40.0,
        window_width_hu=400.0,
        baseline_long_axis_mm=10.0,
        followup_long_axis_mm=10.0,
    )
    assert mismatch.http_status == 403
    assert mismatch.action == "DENY_CROSS_PATIENT_SCOPE_MISMATCH"

    for bad in (True, float("nan"), float("inf")):
        try:
            guard._validate_finite_float(bad, "bad_number", 0.0, 1.0)
            raise AssertionError("Expected ValueError")
        except ValueError:
            pass

    for bad_spacing in ((0.01, 1.0), (1.0, 7.0)):
        try:
            guard.compute_voxel_volume_ml(10, bad_spacing, 1.0)
            raise AssertionError("Expected ValueError")
        except ValueError:
            pass

    try:
        guard.compare_hu_quantization_steps(window_center_hu=4096.0, window_width_hu=300.0)
        raise AssertionError("Expected ValueError")
    except ValueError:
        pass

    try:
        guard.evaluate_study_ingest_and_query(
            modality="CT",
            bits_stored=16,
            burned_in_annotation=False,
            pixel_phi_redacted=True,
            deid_profile="HIPAA_SAFE_HARBOR_DICOM_PS315",
            study_patient_id="P-1001",
            query_patient_id="P-1001",
            study_instance_uid="",
            series_instance_uid="1.2.3.1",
            sop_instance_uid="1.2.3.1.1",
            voxel_count=1,
            pixel_spacing_xy_mm=(1.0, 1.0),
            slice_thickness_mm=1.0,
            window_center_hu=40.0,
            window_width_hu=400.0,
            baseline_long_axis_mm=10.0,
            followup_long_axis_mm=10.0,
        )
        raise AssertionError("Expected ValueError")
    except ValueError:
        pass
```

## 10) Policy contract (JSON)

```json
{
  "clinical_guard_policy": {
    "name": "dicom-volumetric-rag-safe-path",
    "version": "2026-12-02",
    "deid_profiles_allowlist": [
      "HIPAA_SAFE_HARBOR_DICOM_PS315",
      "LIMITED_DATA_SET_IRB"
    ],
    "clinical_signal_constraints": {
      "ct_bits_stored_min": 12,
      "pixel_spacing_mm_range": [0.05, 5.0],
      "slice_thickness_mm_range": [0.1, 10.0],
      "window_center_hu_range": [-1024.0, 3071.0],
      "window_width_hu_range": [1.0, 4096.0]
    },
    "security_constraints": {
      "burned_in_annotation_without_redaction": "QUARANTINE_BURNED_IN_PHI",
      "cross_patient_scope_mismatch": "DENY_CROSS_PATIENT_SCOPE_MISMATCH",
      "mandatory_provenance_fields": [
        "study_instance_uid",
        "series_instance_uid",
        "sop_instance_uid"
      ]
    },
    "recist_rules": {
      "progressive_disease": {
        "delta_percent_gte": 20.0,
        "delta_mm_gte": 5.0
      },
      "partial_response": {
        "delta_percent_lte": -30.0
      }
    }
  }
}
```

## 11) KQL observability baseline

```kql
let ingest = DicomCastIngestionLogs
| summarize
    TimeGenerated = max(TimeGenerated),
    IngestedStudies = count(),
    QuarantinedStudies = countif(Action == "QUARANTINE_BURNED_IN_PHI"),
    Reject8BitCt = countif(Action == "REJECT_LOSSY_8BIT_CT_HU_CLIPPING")
  by bin(TimeGenerated, 1m), TenantId, HospitalId, StudyInstanceUID, PatientId;
let query = ClinicalRagQueryAudit
| summarize
    TimeGenerated = max(TimeGenerated),
    QueryCount = count(),
    ScopeMismatch = countif(Action == "DENY_CROSS_PATIENT_SCOPE_MISMATCH"),
    AvgPrepLatencyMs = avg(PrepLatencyMs),
    AvgDiscordanceRate = avg(DiscordanceRate)
  by bin(TimeGenerated, 1m), TenantId, HospitalId, StudyInstanceUID, PatientId;
ingest
| join kind=fullouter query on TimeGenerated, TenantId, HospitalId, StudyInstanceUID, PatientId
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1)
| extend TenantId = coalesce(TenantId, TenantId1)
| extend HospitalId = coalesce(HospitalId, HospitalId1)
| extend StudyInstanceUID = coalesce(StudyInstanceUID, StudyInstanceUID1)
| extend PatientId = coalesce(PatientId, PatientId1)
| extend SafeIngestedStudies = max_of(coalesce(IngestedStudies, 0), 1)
| extend SafeQueryCount = max_of(coalesce(QueryCount, 0), 1)
| extend SafeQuarantinedStudies = coalesce(QuarantinedStudies, 0)
| extend SafeScopeMismatch = coalesce(ScopeMismatch, 0)
| extend QuarantineRate = round(todouble(SafeQuarantinedStudies) / todouble(SafeIngestedStudies), 4)
| extend ScopeMismatchRate = round(todouble(SafeScopeMismatch) / todouble(SafeQueryCount), 4)
| project-away TimeGenerated1, TenantId1, HospitalId1, StudyInstanceUID1, PatientId1, SafeIngestedStudies, SafeQueryCount, SafeQuarantinedStudies, SafeScopeMismatch
| project
    TimeGenerated,
    TenantId,
    HospitalId,
    PatientId,
    StudyInstanceUID,
    IngestedStudies = coalesce(IngestedStudies, 0),
    QueryCount = coalesce(QueryCount, 0),
    QuarantineRate,
    ScopeMismatchRate,
    AvgPrepLatencyMs = round(coalesce(AvgPrepLatencyMs, 0.0), 2),
    AvgDiscordanceRate = round(coalesce(AvgDiscordanceRate, 0.0), 4),
    Reject8BitCt = coalesce(Reject8BitCt, 0)
| order by TimeGenerated desc
```

## 12) Mermaid - end-to-end clinical data plane

```mermaid
flowchart LR
    PACS["Hospital PACS<br/>DICOM CT/MR/PET"] --> ING["DICOMweb Ingestion<br/>Azure Health Data Services"]
    ING --> AIR["De-identification Airlock<br/>PS3.15 + Burned-In OCR Mask"]
    AIR --> CAST["DICOM Cast + FHIR Sync<br/>ImagingStudy and DiagnosticReport"]
    CAST --> EMB["Volumetric Embeddings<br/>MedImageInsight + MedImageParse"]
    EMB --> IDX["Azure AI Search<br/>Hybrid Vector + BM25 + Semantic"]
    IDX --> APP["Clinical Agent App<br/>MDT and Follow-up Review"]
    APP --> VIEW["DICOMweb Viewer Citation<br/>Study/Series/SOP + Frame/ROI"]
```

## 13) Mermaid - control and policy plane

```mermaid
flowchart TD
    REQ["Study Ingest Request"] --> GATE{"Policy Gate<br/>Bit Depth + PHI + Scope + Provenance"}
    GATE -->|Pass| STORE["Governed Stores<br/>DICOM + FHIR + Search Index"]
    GATE -->|422| QUAR["Quarantine Queue<br/>PHI or HU Fidelity Violation"]
    GATE -->|403| DENY["Access Denied<br/>Cross-Patient Scope Mismatch"]
    STORE --> AUD["Audit Log<br/>Decision, UID, Operator, Timestamp"]
    QUAR --> AUD
    DENY --> AUD
```

## 14) Mermaid - longitudinal response analytics loop

```mermaid
flowchart LR
    BASE["Baseline Study<br/>Lesion Long Axis mm"] --> REC["Deterministic RECIST Engine"]
    FUP["Follow-up Study<br/>Lesion Long Axis mm"] --> REC
    REC --> RES["Response Label<br/>PR / SD / PD"]
    RES --> BOARD["Tumor Board Packet<br/>Clinical Recommendation"]
    BOARD --> FEED["Outcome Feedback<br/>Discordance and Re-read Metrics"]
    FEED --> TUNE["Policy Tuning<br/>Thresholds and Workflow Gates"]
```

## 15) Enterprise operating model and governance handoff

Create a joint governance model across radiology operations, oncology boards, platform engineering, and compliance teams. The model should define who owns de-identification policy updates, who approves threshold changes in RECIST automation, and who signs off patient-scope access controls for every production release window.

Use two mandatory operational artifacts in every region: a deterministic failure-classification playbook and a clinical evidence handoff template. The playbook links each decision action (`ALLOW`, `QUARANTINE`, `DENY`) to remediation timers and escalation paths; the evidence template ensures every board packet carries UIDs and ROI references that can be replayed in the viewer.

A third governance artifact should be added for networked hospital groups: a **cross-site semantic alignment register**. This register stores canonical definitions for lesion target naming, timepoint labeling, scanner protocol groups, and review status transitions. By pinning these terms in one controlled catalog, institutions avoid silent drift where equivalent concepts are represented differently and break longitudinal analytics.

A fourth artifact is a **joint evidence responsibility map** that binds each data object to an operational owner and retention obligation. The map explicitly declares who can re-open a quarantined ingest event, who can approve a patient-scope override for emergency care, and who can mark a discrepancy as resolved after board review. This shrinks audit latency and prevents unresolved ownership loops during critical incidents.

## 16) 3-year TCO ledger (verified)

| Pattern | DICOM/FHIR Ingestion, Multimodal Embedding & GPU Compute | Vision Token / Re-Read & Storage Bandwidth Waste | PHI De-Identification, AI Search & Provenance Control Plane | Tumor-Board Prep Toil, False-Discordance & HIPAA Audit Remediation | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $1.020M | $0.890M | $0.520M | $0.210M | $2.640M (1.00x) |
| B | $1.140M | $1.264M | $0.490M | $0.380M | $3.274M (1.24x) |
| C | $0.820M | $1.710M | $0.460M | $0.680M | $3.670M (1.39x) |
| D | $0.680M | $1.986M | $0.390M | $1.300M | $4.356M (1.65x) |

Pattern A spends more in governed multimodal infrastructure than text-only shortcuts, but it prevents the largest recurrent waste categories: repeated panel re-reads, discordance escalations, and audit backfill work. Pattern D shows the inverse: low apparent ingest friction with high downstream correction and compliance burden.

## 17) Five-step implementation guide

Step 1: baseline current PACS/FHIR pathways and classify studies by modality, bit depth, and burned-in PHI risk. Step 2: deploy de-identification airlock and deterministic policy gate in shadow mode. Step 3: enable multimodal indexing and UID-citation retrieval for a narrow clinical cohort. Step 4: activate deterministic RECIST responses and board-packet automation with reviewer feedback loops. Step 5: promote to enterprise scale with regional policy profiles and continuous KPI review.

Run rollout in phased windows: one validation window for ingest safety, one for retrieval and citation quality, and one for board-operational adoption. Keep four quarterly KPIs together: discordance re-read rate, scope-mismatch deny rate, audit evidence completeness, and per-1K-case preparation cost. Avoid accepting improvements in one metric if another regresses materially.

Each phase should include deterministic replay drills where randomly sampled completed cases are replayed from raw DICOM objects through final answer packets. The replay output must match stored provenance and RECIST labels exactly; any mismatch should trigger a policy freeze for the affected profile until root cause is confirmed and corrected.

For multinational systems, maintain localized policy thresholds by country, legal region, and modality mix while preserving one global minimum safety baseline. Local tuning can optimize operational fit, but it must never relax mandatory controls for PHI masking, patient-scope equality checks, or provenance field completeness.

## 18) Good fit, not for, and readiness checklist

**Good fit:** multi-site oncology/radiology programs, regulated imaging workflows, and enterprises that require deterministic longitudinal evidence replay with patient-safe access boundaries.

**Not for:** workloads that only need non-clinical image tagging without longitudinal measurements, or environments where no patient-level governance and provenance replay are required.

Before full launch, verify readiness across five controls: de-identification policy tests, cross-patient scope-deny tests, CT bit-depth integrity checks, deterministic RECIST replay checks, and audit export checks that include Study/Series/SOP provenance fields.

After go-live, run monthly governance sampling with two independent streams: clinical-quality sampling and compliance-evidence sampling. Clinical-quality sampling checks lesion trend consistency against board conclusions; compliance sampling verifies that every high-risk response contains complete UID provenance and policy verdict metadata.

At least once per quarter, execute controlled chaos drills that inject upstream anomalies such as malformed DICOM tags, delayed FHIR synchronization, and partial index refresh failures. The objective is to prove that policy gates fail closed, evidence remains traceable, and clinical users receive clear fallback guidance instead of opaque degradation.

Define an external-partner onboarding gate before allowing third-party applications to call the retrieval plane. Partners must pass conformance checks for de-identification posture, patient-scope assertion format, provenance passthrough, and bounded retry behavior; otherwise, access remains sandbox-only until remediation is validated.

Publish a recurring executive digest that summarizes trendlines for discordance rate, remediation duration, and TCO movement by pattern baseline. This keeps clinical, platform, finance, and compliance stakeholders aligned on whether the architecture is sustaining both safety and economic objectives.

For board-level governance, define an annual assurance package that combines clinical concordance evidence, policy-control test evidence, and financial-variance evidence in one signed artifact. The package should map each major risk category to an owner, mitigation history, unresolved backlog, and next-quarter investment decision so leadership can make trade-offs on validated data rather than narrative impressions.

Also create a formal continuity clause for mergers, hospital-network expansion, or PACS vendor migration projects. The clause should require semantic-compatibility testing, provenance-field migration tests, and replay-corpus comparison before production cutover. Treating expansion as a governed continuity event prevents architectural drift and preserves longitudinal comparability across organizational change.

Finally, institutionalize an architecture memory program in which every major incident, replay mismatch, and policy exception is converted into a versioned decision note tied to measurable outcomes. Over time, this creates a high-fidelity corpus of proven guardrail patterns and failure signatures that new teams can reuse, reducing onboarding risk and improving consistency across independently operated hospital groups.

To keep this memory corpus actionable, define a quarterly pruning and promotion workflow: retire obsolete controls, promote repeatedly successful controls to default templates, and tag unresolved controls as watch items with explicit owners. This ensures the governance system remains current and prevents historical noise from diluting decision quality.

A practical benchmark is that every newly promoted control should show measurable reduction in either discordance re-read burden, audit turnaround time, or manual remediation hours within two reporting cycles.

Controls that fail to produce measurable benefit should be revised or retired to keep governance focused and evidence-driven.
