# Industrial Vision Defect Inspection VLM Edge-Cloud Serving Selection FAQ

## 1) Executive summary

This guide addresses high-speed manufacturing AOI architecture selection for `24` precision electronics and EV battery lines with `60 fps` 12MP feeds, requiring deterministic `<25 ms` P99 PLC reject actuation while escalating uncertain defects to cloud VLMs for root-cause taxonomy and MES disposition.

Recommended Pattern A: two-tier deterministic edge reflex plus async cloud VLM escalation. Three-year TCO is **`$0.840M + $0.660M + $0.410M + $0.240M = $2.150M (1.00x)`**. Comparator totals are Pattern B **`$2.775M (1.29x)`**, Pattern C **`$3.225M (1.50x)`**, Pattern D **`$3.655M (1.70x)`**.

Key finding: keep deterministic motion-critical actions at the edge, reserve cloud VLMs for uncertainty handling, and enforce human governance for high-impact line-stop or recipe-override operations.

## 2) Scenario and boundary conditions

AOI in high-tact manufacturing is not only a vision task; it is a production-control function where latency, quality, safety, and cost are tightly coupled. Any late decision increases leak risk or false reject risk. Any governance gap scales into audit and reliability risk under multi-line rollout.

The architecture must resolve three tensions simultaneously: deterministic edge timing, cloud semantic depth, and accountable action governance. Designs that optimize only one axis usually fail under real production variability.

Factory environments are non-stationary by nature: lighting drift, vibration, lens contamination, material lots, and fixture wear continuously change image distributions. The platform therefore needs built-in drift handling, replayability, and controlled threshold updates.

From a business perspective, the largest costs are composite: false scrap, escaped defects, and unnecessary line-stops. Model serving cost alone is not a sufficient decision signal.

## 3) Four enterprise architecture patterns

### 3.1 Pattern A (recommended): two-tier deterministic edge reflex plus async cloud VLM escalation

Edge IPC nodes execute signed ONNX/TensorRT models with deterministic PLC interlocks, while only uncertain or novel defects are escalated through bounded cloud lanes.

### 3.2 Pattern B: proprietary enterprise machine-vision suite (Cognex / LandingAI)

Turnkey tooling is strong, but scaling flexibility and open orchestration can be constrained by licensing and ecosystem coupling.

### 3.3 Pattern C: 100% cloud frontier VLM frame streaming

This model is sensitive to WAN jitter and outages, making strict sub-25ms deterministic control difficult for high-speed lines.

### 3.4 Pattern D (anti-pattern): static pixel thresholds plus unchecked cloud-to-PLC line-stop

Static rules degrade under drift, and unchecked direct cloud actuation introduces avoidable safety and operational risk.

## 4) End-to-end reference architecture layers

Suggested six-layer decomposition:
1. capture and actuation layer (camera, industrial network, PLC, IPC);
2. deterministic edge inference layer;
3. uncertainty buffering and escalation layer;
4. cloud semantic triage layer;
5. governance and approval layer;
6. operating and financial feedback layer.

Standardize `frame_id + line_id + policy_version` for deterministic replay and accountability.

Separate safety-interlock controls from quality-threshold controls so safety boundaries are never diluted by model-tuning cycles.

Use template-based multi-site rollout packages with signed artifacts and rollback evidence.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A: Edge Reflex + Async Cloud VLM Escalation | Pattern B: Proprietary Machine Vision Suite | Pattern C: 100% Cloud Frontier VLM Streaming | Pattern D: Static Pixel Rules + Direct Cloud PLC Stop |
|---|---|---|---|---|
| 1) Deterministic edge latency | High | Medium-high | Low | Medium |
| 2) Offline survivability | High | Medium | Low | Medium |
| 3) Safety interlock trust | High | Medium-high | Medium | Low |
| 4) Defect semantic depth | High | Medium-high | High | Low |
| 5) WAN jitter resilience | High | Medium | Low | Medium |
| 6) Integration openness | High | Medium | Medium | Low |
| 7) Multi-site scalability | High | Medium | Medium-low | Low |
| 8) Audit replay completeness | High | Medium-high | Medium | Low |
| 9) Day-2 operations load | `1.60 FTE` | `1.75 FTE` | `2.20 FTE` | `2.45 FTE` |
| 10) False-scrap and line-stop tail risk | Low | Medium | Medium-high | Very high |
| 11) Escape-recall risk | Low | Medium | Medium-high | High |
| 12) 3-Year TCO | `$0.840M + $0.660M + $0.410M + $0.240M = $2.150M (1.00x)` | `$0.790M + $0.520M + $1.210M + $0.255M = $2.775M (1.29x)` | `$1.480M + $0.710M + $0.390M + $0.645M = $3.225M (1.50x)` | `$0.510M + $0.890M + $0.360M + $1.895M = $3.655M (1.70x)` |

## 6) Recommendation and anti-pattern warnings

Recommendations:
- hard-block safety bypass, unsigned models, and direct cloud-to-PLC write paths;
- reject calibration drift, latency SLA breaches, and motion-blur violations early;
- throttle escalation when cloud uplift and WAN saturation rise together;
- require quality-engineer signoff before line-stop or recipe-override actions.

Anti-patterns:
- cloud-first control loops for millisecond edge decisions;
- operating with unsigned edge artifacts;
- static-threshold-only operation under high drift;
- ungoverned direct actuator changes from remote inference outputs.

## 7) Delivery blueprint (Day 0 / Day 1 / Day 2)

**Day 0**: freeze policy boundaries, SLAs, and accountability matrix.  
**Day 1**: activate edge fast-path, cloud slow-path, telemetry, and replay chain.  
**Day 2**: run weekly failure replay, monthly threshold/capacity tuning, and quarterly TCO/risk recalibration.

Run shift-level replay loops to correlate rejected frames, escalated frames, and final MES outcomes.

Anchor governance to cross-functional review with explicit rollback criteria and observation windows.

## 8) Architect decision FAQ (Q1-Q6)

Q1: Why edge-first deterministic reflex? Because line tact-time is a hard real-time boundary.  
Q2: Why cloud for uncertainty only? Because semantic depth is valuable but not suitable for hard timing loops.  
Q3: Why joint escalation and WAN throttling? Because queue collapse is a coupled-system problem.  
Q4: Why signoff for line-stop actions? Because high-impact controls require accountable authorization.  
Q5: How to balance quality and continuity? Use layered controls with bounded escalation.  
Q6: How to measure success? Track false rejects, escapes, stop duration, rework cost, and audit stability together.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class IndustrialVisionEdgeCloudServingDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    frame_id: str
    line_id: str


class IndustrialVisionEdgeCloudServingGuard:
    MAX_EDGE_INFERENCE_P99_MS = 25.0
    MAX_FRAME_MOTION_BLUR_RATIO = 0.35
    MAX_CLOUD_VLM_ESCALATION_RATE_PCT = 15.0
    MAX_FACTORY_WAN_UPLINK_UTILIZATION_PCT = 80.0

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
    def evaluate_frame(
        cls,
        *,
        frame_id: object,
        line_id: object,
        plc_safety_interlock_bypass_detected: object,
        signed_edge_onnx_digest_verified: object,
        direct_cloud_to_plc_write_attempted: object,
        camera_flatfield_calibration_valid: object,
        edge_inference_p99_ms: object,
        frame_motion_blur_ratio: object,
        cloud_vlm_escalation_rate_pct: object,
        factory_wan_uplink_utilization_pct: object,
        plc_line_stop_or_recipe_override_requested: object,
        quality_engineer_line_stop_signoff: object,
        edge_defect_confidence: object,
        uncertain_defect_cluster_detected: object,
    ) -> IndustrialVisionEdgeCloudServingDecision:
        fid = cls._validate_non_empty_str(frame_id, "frame_id")
        lid = cls._validate_non_empty_str(line_id, "line_id")

        bypass = cls._validate_bool(plc_safety_interlock_bypass_detected, "plc_safety_interlock_bypass_detected")
        signed_model = cls._validate_bool(signed_edge_onnx_digest_verified, "signed_edge_onnx_digest_verified")
        direct_cloud_plc = cls._validate_bool(direct_cloud_to_plc_write_attempted, "direct_cloud_to_plc_write_attempted")
        flatfield_valid = cls._validate_bool(camera_flatfield_calibration_valid, "camera_flatfield_calibration_valid")
        line_stop_requested = cls._validate_bool(
            plc_line_stop_or_recipe_override_requested, "plc_line_stop_or_recipe_override_requested"
        )
        line_stop_signoff = cls._validate_bool(
            quality_engineer_line_stop_signoff, "quality_engineer_line_stop_signoff"
        )
        uncertain_cluster = cls._validate_bool(
            uncertain_defect_cluster_detected, "uncertain_defect_cluster_detected"
        )

        p99_ms = cls._validate_float(edge_inference_p99_ms, "edge_inference_p99_ms", minimum=0.0, maximum=100000.0)
        blur_ratio = cls._validate_float(frame_motion_blur_ratio, "frame_motion_blur_ratio", minimum=0.0, maximum=1.0)
        escalation_rate = cls._validate_float(
            cloud_vlm_escalation_rate_pct, "cloud_vlm_escalation_rate_pct", minimum=0.0, maximum=100.0
        )
        wan_util = cls._validate_float(
            factory_wan_uplink_utilization_pct, "factory_wan_uplink_utilization_pct", minimum=0.0, maximum=100.0
        )
        confidence = cls._validate_float(edge_defect_confidence, "edge_defect_confidence", minimum=0.0, maximum=1.0)
        _ = cls._validate_int(24, "line_count_reference", minimum=1, maximum=10000)

        if line_stop_signoff and (not line_stop_requested):
            raise ValueError(
                "quality_engineer_line_stop_signoff=True requires plc_line_stop_or_recipe_override_requested=True"
            )

        # F1
        if bypass or (not signed_model) or direct_cloud_plc:
            return IndustrialVisionEdgeCloudServingDecision(
                http_status=403,
                action="BLOCK_PLC_SAFETY_INTERLOCK_BYPASS_OR_UNSIGNED_EDGE_MODEL",
                reasons=("safety_or_supply_chain_violation",),
                frame_id=fid,
                line_id=lid,
            )

        # F2
        if (not flatfield_valid) or (p99_ms > cls.MAX_EDGE_INFERENCE_P99_MS) or (blur_ratio > cls.MAX_FRAME_MOTION_BLUR_RATIO):
            return IndustrialVisionEdgeCloudServingDecision(
                http_status=422,
                action="REJECT_OPTICAL_CALIBRATION_DRIFT_OR_EDGE_LATENCY_SLA_BREACH",
                reasons=("edge_quality_sla_failed",),
                frame_id=fid,
                line_id=lid,
            )

        # F3
        if (escalation_rate > cls.MAX_CLOUD_VLM_ESCALATION_RATE_PCT) and (
            wan_util > cls.MAX_FACTORY_WAN_UPLINK_UTILIZATION_PCT
        ):
            return IndustrialVisionEdgeCloudServingDecision(
                http_status=429,
                action="THROTTLE_CLOUD_VLM_ESCALATION_BUFFER_SATURATION",
                reasons=("uplink_and_escalation_saturated",),
                frame_id=fid,
                line_id=lid,
            )

        # F4
        if (line_stop_requested and (not line_stop_signoff)) or (0.45 <= confidence < 0.82) or uncertain_cluster:
            return IndustrialVisionEdgeCloudServingDecision(
                http_status=202,
                action="ESCALATE_UNCERTAIN_DEFECT_OR_LINE_STOP_QUALITY_HITL",
                reasons=("quality_human_review_required",),
                frame_id=fid,
                line_id=lid,
            )

        # F5
        return IndustrialVisionEdgeCloudServingDecision(
            http_status=200,
            action="EXECUTE_DETERMINISTIC_EDGE_AOI_AND_GOVERNED_MES_DISPOSITION",
            reasons=("all_controls_satisfied",),
            frame_id=fid,
            line_id=lid,
        )


if __name__ == "__main__":
    base = dict(
        frame_id="FRAME-200",
        line_id="LINE-07",
        plc_safety_interlock_bypass_detected=False,
        signed_edge_onnx_digest_verified=True,
        direct_cloud_to_plc_write_attempted=False,
        camera_flatfield_calibration_valid=True,
        edge_inference_p99_ms=11.6,
        frame_motion_blur_ratio=0.14,
        cloud_vlm_escalation_rate_pct=6.0,
        factory_wan_uplink_utilization_pct=52.0,
        plc_line_stop_or_recipe_override_requested=False,
        quality_engineer_line_stop_signoff=False,
        edge_defect_confidence=0.90,
        uncertain_defect_cluster_detected=False,
    )

    ok = IndustrialVisionEdgeCloudServingGuard.evaluate_frame(**base)
    assert ok.http_status == 200 and ok.action == "EXECUTE_DETERMINISTIC_EDGE_AOI_AND_GOVERNED_MES_DISPOSITION"

    f4_signoff = IndustrialVisionEdgeCloudServingGuard.evaluate_frame(
        **{**base, "frame_id": "FRAME-202A", "plc_line_stop_or_recipe_override_requested": True}
    )
    assert f4_signoff.http_status == 202

    f4_uncertain = IndustrialVisionEdgeCloudServingGuard.evaluate_frame(
        **{**base, "frame_id": "FRAME-202B", "edge_defect_confidence": 0.61}
    )
    assert f4_uncertain.http_status == 202

    f3 = IndustrialVisionEdgeCloudServingGuard.evaluate_frame(
        **{
            **base,
            "frame_id": "FRAME-429",
            "cloud_vlm_escalation_rate_pct": 22.0,
            "factory_wan_uplink_utilization_pct": 88.0,
        }
    )
    assert f3.http_status == 429

    f2 = IndustrialVisionEdgeCloudServingGuard.evaluate_frame(
        **{**base, "frame_id": "FRAME-422", "edge_inference_p99_ms": 29.8}
    )
    assert f2.http_status == 422

    f1 = IndustrialVisionEdgeCloudServingGuard.evaluate_frame(
        **{**base, "frame_id": "FRAME-403", "direct_cloud_to_plc_write_attempted": True}
    )
    assert f1.http_status == 403

    precedence = IndustrialVisionEdgeCloudServingGuard.evaluate_frame(
        **{
            **base,
            "frame_id": "FRAME-PREC",
            "plc_safety_interlock_bypass_detected": True,
            "edge_inference_p99_ms": 31.0,
            "cloud_vlm_escalation_rate_pct": 34.0,
            "factory_wan_uplink_utilization_pct": 93.0,
            "plc_line_stop_or_recipe_override_requested": True,
            "quality_engineer_line_stop_signoff": False,
            "edge_defect_confidence": 0.50,
        }
    )
    assert precedence.http_status == 403

    try:
        IndustrialVisionEdgeCloudServingGuard.evaluate_frame(
            **{**base, "frame_id": "FRAME-ERR-BOOL-INT", "line_id": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int path")
    except ValueError:
        pass

    try:
        IndustrialVisionEdgeCloudServingGuard.evaluate_frame(
            **{**base, "frame_id": "FRAME-ERR-BOOL-FLOAT", "edge_inference_p99_ms": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        IndustrialVisionEdgeCloudServingGuard.evaluate_frame(
            **{**base, "frame_id": "FRAME-ERR-NAN", "edge_defect_confidence": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        IndustrialVisionEdgeCloudServingGuard.evaluate_frame(
            **{
                **base,
                "frame_id": "FRAME-ERR-INVAR",
                "plc_line_stop_or_recipe_override_requested": False,
                "quality_engineer_line_stop_signoff": True,
            }
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("IndustrialVisionEdgeCloudServingGuard: all assertions passed.")

```

## 10) Policy baseline (JSON)

```json
{
  "policy_id": "industrial-vision-edge-cloud-serving-v1",
  "description": "Deterministic policy chain for edge AOI reflex and governed cloud VLM escalation",
  "constants": {
    "MAX_EDGE_INFERENCE_P99_MS": 25.0,
    "MAX_FRAME_MOTION_BLUR_RATIO": 0.35,
    "MAX_CLOUD_VLM_ESCALATION_RATE_PCT": 15.0,
    "MAX_FACTORY_WAN_UPLINK_UTILIZATION_PCT": 80.0,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "frame_id": "string/non-empty",
    "line_id": "string/non-empty",
    "plc_safety_interlock_bypass_detected": "bool",
    "signed_edge_onnx_digest_verified": "bool",
    "direct_cloud_to_plc_write_attempted": "bool",
    "camera_flatfield_calibration_valid": "bool",
    "edge_inference_p99_ms": "float/finite/0..100000",
    "frame_motion_blur_ratio": "float/finite/0..1",
    "cloud_vlm_escalation_rate_pct": "float/finite/0..100",
    "factory_wan_uplink_utilization_pct": "float/finite/0..100",
    "plc_line_stop_or_recipe_override_requested": "bool",
    "quality_engineer_line_stop_signoff": "bool",
    "edge_defect_confidence": "float/finite/0..1",
    "uncertain_defect_cluster_detected": "bool"
  },
  "cross_field_invariants": [
    "quality_engineer_line_stop_signoff => plc_line_stop_or_recipe_override_requested"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_PLC_SAFETY_INTERLOCK_BYPASS_OR_UNSIGNED_EDGE_MODEL",
      "when": [
        "plc_safety_interlock_bypass_detected",
        "!signed_edge_onnx_digest_verified",
        "direct_cloud_to_plc_write_attempted"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_OPTICAL_CALIBRATION_DRIFT_OR_EDGE_LATENCY_SLA_BREACH",
      "when": [
        "!camera_flatfield_calibration_valid",
        "edge_inference_p99_ms > MAX_EDGE_INFERENCE_P99_MS",
        "frame_motion_blur_ratio > MAX_FRAME_MOTION_BLUR_RATIO"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_CLOUD_VLM_ESCALATION_BUFFER_SATURATION",
      "when": [
        "cloud_vlm_escalation_rate_pct > MAX_CLOUD_VLM_ESCALATION_RATE_PCT && factory_wan_uplink_utilization_pct > MAX_FACTORY_WAN_UPLINK_UTILIZATION_PCT"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_UNCERTAIN_DEFECT_OR_LINE_STOP_QUALITY_HITL",
      "when": [
        "plc_line_stop_or_recipe_override_requested && !quality_engineer_line_stop_signoff",
        "0.45 <= edge_defect_confidence < 0.82",
        "uncertain_defect_cluster_detected"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "EXECUTE_DETERMINISTIC_EDGE_AOI_AND_GOVERNED_MES_DISPOSITION",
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
let EdgeAoi = EdgeAoiInferenceTelemetry_CL
| where TimeGenerated >= ago(Horizon)
| project JoinFrameId=tostring(FrameId_g), JoinLineId=tostring(LineId_g),
          InterlockBypass=tobool(PlcSafetyInterlockBypassDetected_b),
          SignedModel=tobool(SignedEdgeOnnxDigestVerified_b),
          CloudWriteAttempt=tobool(DirectCloudToPlcWriteAttempted_b),
          FlatfieldValid=tobool(CameraFlatfieldCalibrationValid_b),
          EdgeP99Ms=todouble(EdgeInferenceP99Ms_d),
          MotionBlurRatio=todouble(FrameMotionBlurRatio_d),
          DefectConfidence=todouble(EdgeDefectConfidence_d),
          StopRequested=tobool(PlcLineStopOrRecipeOverrideRequested_b),
          StopSignoff=tobool(QualityEngineerLineStopSignoff_b);
let CloudVlm = CloudVlmDefectTriage_CL
| where TimeGenerated >= ago(Horizon)
| project JoinFrameId=tostring(FrameId_g), JoinLineId=tostring(LineId_g),
          EscalationRatePct=todouble(CloudVlmEscalationRatePct_d),
          WanUplinkPct=todouble(FactoryWanUplinkUtilizationPct_d),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d),
          QueueLagMs=toint(QueueLagMs_d);
EdgeAoi
| join kind=leftouter CloudVlm on JoinFrameId, JoinLineId
| project-away JoinFrameId1, JoinLineId1
| extend GuardAction = coalesce(GuardAction, "MissingGuardAction"),
         HttpStatus = coalesce(HttpStatus, -1),
         EscalationRatePct = coalesce(EscalationRatePct, 0.0),
         WanUplinkPct = coalesce(WanUplinkPct, 0.0),
         QueueLagMs = coalesce(QueueLagMs, 0)
| summarize
    Frames=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Executed200=countif(HttpStatus == 200),
    AvgEscalationRatePct=avg(EscalationRatePct),
    AvgWanUplinkPct=avg(WanUplinkPct),
    AvgQueueLagMs=avg(QueueLagMs)
  by JoinLineId
| order by Frames desc, AvgQueueLagMs desc
```

## 12) Edge-cloud collaboration topology (Mermaid)

```mermaid
flowchart LR
    Camera[12MP 60fps Camera]
    IPC[Arc-enabled Industrial IPC]
    EdgeModel[ONNX Runtime TensorRT INT8/FP16]
    PLC[PLC Reject Actuation]
    Buffer[Uncertainty Ring Buffer]
    CloudVLM[Foundry Fine-Tuned VLM PTU]
    QA[Quality Engineer HITL]
    MES[MES Rework Disposition]

    Camera --> IPC --> EdgeModel --> PLC
    EdgeModel --> Buffer --> CloudVLM --> QA --> MES

```

## 13) Policy state machine (Mermaid)

```mermaid
flowchart TD
    F1[F1 403 Safety/Supply Chain Block]
    F2[F2 422 Optical/Latency Reject]
    F3[F3 429 Escalation Saturation Throttle]
    F4[F4 202 Human Escalation]
    F5[F5 200 Deterministic Execute]

    Start([Frame Input]) --> F1 -->|pass| F2 -->|pass| F3 -->|pass| F4 -->|pass| F5

```

## 14) Operations feedback loop (Mermaid)

```mermaid
flowchart LR
    EdgeTelemetry[Edge AOI Telemetry]
    CloudTelemetry[Cloud VLM Triage Telemetry]
    KQL[KQL Correlation & Coalesce]
    KPI[Latency, Escalation, False Scrap KPI]
    FinOps[TCO and Reserve Calibration]

    EdgeTelemetry --> KQL
    CloudTelemetry --> KQL
    KQL --> KPI --> FinOps

```

## 15) Business fit boundaries

### 15.1 Good fit

- high-speed lines needing deterministic local control and bounded escalation;
- multi-site factories requiring replayable governance and site-to-site policy consistency;
- organizations that need quality, safety, and finance signals on a single operating surface.

**15.2 Not for**

- low-tact workflows where manual review latency is acceptable;
- pilots without OT safety baselines or release-signing discipline;
- teams optimizing only offline accuracy without production continuity ownership.

## 16) Three-year TCO and financial attribution

### 16.1 Four-pattern cost decomposition (USD millions)

| Pattern | Edge/Cloud Vision Runtime & WAN | Vision ML & Edge MLOps Engineering | Factory MES Integration, Safety & Licensing | False-Scrap, Escape Recall & Line-Stop Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A (Recommended) | $0.840M | $0.660M | $0.410M | $0.240M | **$2.150M (1.00x)** |
| Pattern B | $0.790M | $0.520M | $1.210M | $0.255M | **$2.775M (1.29x)** |
| Pattern C | $1.480M | $0.710M | $0.390M | $0.645M | **$3.225M (1.50x)** |
| Pattern D (Anti-Pattern) | $0.510M | $0.890M | $0.360M | $1.895M | **$3.655M (1.70x)** |

## 17) Implementation path and governance checklist

Use a five-step rollout: boundary definition, dual-lane activation, evidence closure, operating calibration, and quarterly financial rebalance.

Governance should include signed releases, canary controls, rollback switches, site allowlists, retention rules, replay drills, and cross-team runbooks.

## 18) Final take: Good fit / Not for / readiness

Pattern A is the strongest fit when deterministic edge action, cloud semantic reasoning, and accountable governance must coexist under hard production constraints.

If OT safety baselines and signed-release processes are not yet mature, prioritize those prerequisites before broad automation scaling.
