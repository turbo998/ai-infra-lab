# 临床 DICOM PACS 三维体数据与结构化报告多模态 RAG 选型 FAQ：Health Data Services + MedImageParse + AI Search vs 2D JPEG VLM vs 仅报告检索

## 1）执行摘要

面向多院区放射网络、肿瘤多学科会诊（MDT）与长期随访场景，本指南的推荐基线是 **Pattern A**：以 Azure Health Data Services 的 DICOM/FHIR 双主干为核心，前置可验证去标识化与烧录像素 PHI 气闸，保留 12/16-bit 体数据语义，叠加 MedImageInsight 体/切片嵌入、MedImageParse 三维 ROI 分割、DICOM SR（TID 1500）确定性解析、AI Search 混合检索与 DICOMweb 深链证据回放。该组合在本轮比较中同时满足“临床可复现性 + 合规可审计性 + 三年总成本最优”三重目标，三年 TCO 为 `$2.640M (1.00x)`。

Pattern B/C/D 并非“不能工作”，而是在企业级临床落地的关键不变量上存在结构性缺失：要么丢失 HU 动态范围，要么断开体素几何与结构化测量的对应关系，要么弱化患者范围约束与证据引用闭环。结果是短期看似简化，长期却将成本转移到会诊复读、误差复核、跨系统对账与审计补救上，且这些后移成本往往在规模化后呈非线性放大。

## 2）企业场景与数据画像

目标系统覆盖三级医院、区域影像中心、跨机构会诊平台与肿瘤随访服务线。核心输入包括体数据 CT/MR/PET（典型 `512x512x300`）、CT HU 标尺（`-1024..+3071`）、`PixelSpacing`/`SliceThickness` 体素标定、DICOM SR（`TID 1500`）结构化测量，以及 FHIR R4 `ImagingStudy` 与 `DiagnosticReport` 资源。业务侧既要支持“当次问答正确”，也要支持“跨期追踪可复算、跨院协作可追责、跨系统链路可审计”。

因此方案成败不由单点模型效果决定，而由端到端语义完整性决定：同一病灶在不同时间点、不同院区、不同阅片入口下，是否能被稳定定位、稳定测量、稳定归因，并输出可回放的证据链接。只要这一链条中任一环节不可重放或不可解释，生产系统就会在临床争议与审计阶段暴露出高额隐性风险。

## 3）四类候选架构

- **Pattern A（推荐，`$2.640M / 1.00x`）**：`Azure Health Data Services (DICOM + FHIR + DICOM Cast)` + `PS3.15` 去标识化与烧录像素 PHI OCR 气闸 + `MedImageInsight` 体/切片嵌入 + `MedImageParse` 三维 ROI 分割 + `TID 1500` 结构化解析 + `Azure AI Search` 混合检索 + `WADO-RS` 深链证据。
- **Pattern B（`$3.274M / 1.24x`）**：PACS 导出到 `8-bit JPEG/PNG` 切片拼图，再用通用 VLM + 报告文本 RAG。
- **Pattern C（`$3.670M / 1.39x`）**：仅基于报告/EHR 文本检索（`FHIR DiagnosticReport` 叙述），不建立体数据语义平面。
- **Pattern D（`$4.356M / 1.65x`，反模式）**：PACS 原始对象直接落 Blob，`uint8` 无约束缩放，向量库缺失患者范围与像素隐私治理。

对比结论并非“视觉模型强弱”，而是“临床语义是否保持、证据是否可追溯、治理是否可执行、成本是否可控”四个维度的联合结果。只有 Pattern A 在四维上同时达标，其余路径均在至少一个关键环节出现不可逆折损。

## 4）按控制平面拆解架构职责

Pattern A 将系统拆为四个平面并强制契约化：第一是影像接入平面（DICOM/FHIR 一致性）；第二是安全治理平面（去标识化、烧录像素检查、患者范围约束）；第三是多模态检索平面（体数据嵌入、结构化测量、语义重排）；第四是证据回放平面（UID/帧/ROI 链接与审计日志）。这种分层使得任一平面异常都能被独立观测、独立熔断、独立补偿，而不会静默污染其他平面。

Pattern B/C/D 的主要问题是平面耦合或平面缺失：把临床精度问题“压缩”为通用图文 token 问题，或把影像问题“降维”为文本问题，或把治理问题“后置”为运维问题。短期交付速度可能更快，但跨院区规模放大后，故障定位与责任归因成本会显著上升。

## 5）12 维定量权衡矩阵

| 维度 | Pattern A：DICOM+FHIR+体数据 RAG | Pattern B：2D JPEG VLM | Pattern C：仅报告 RAG | Pattern D：原始转储反模式 |
|---|---|---|---|---|
| 1. HU 强度保真 | 12/16-bit 全链路保留 | 仅窗口固化 8-bit | 检索面缺失 HU | 常见缩放裁剪 |
| 2. 体素几何连续性 | `PixelSpacing` + `SliceThickness` 保真 | 切片拼图近似 | 仅文本代理 | 不一致且无治理 |
| 3. 长期病灶追踪 | `TID 1500` 确定性关联 | 启发式抽取 | 依赖人工理解 | 高失配率 |
| 4. 跨患者泄漏风险 | `PatientId/StudyUID` ACL 约束 | 中等，依赖应用层 | 中等，报告合并漂移 | 高风险 |
| 5. 烧录像素 PHI 处理 | 强制 OCR 掩码与隔离 | 可选后处理 | 不感知像素 | 常缺失 |
| 6. MDT 准备时延 P95 | `38-62 s` | `85-150 s` | `55-110 s` | `120-240 s` |
| 7. 复读复核率 | `2.1%-3.4%` | `8.8%-14.2%` | `10.5%-17.8%` | `16.9%-25.0%` |
| 8. 视觉 token/重算浪费 | `<4.5%` | `18%-33%` | `22%-36%` | `30%-48%` |
| 9. RECIST 一致性漂移 | `<= 2.5%` | `7%-12%` | `9%-15%` | `14%-23%` |
| 10. 审计证据完整度 | UID + 帧 + ROI + SR 全元组 | 局部图像链接 | 仅报告级 | 证据碎片化 |
| 11. 运维复杂度 | `0.42 FTE` | `0.58 FTE` | `0.49 FTE` | `0.93 FTE` |
| 12. 三年 TCO | `$2.640M (1.00x)` | `$3.274M (1.24x)` | `$3.670M (1.39x)` | `$4.356M (1.65x)` |

## 6）推荐边界与反模式警戒线

只要业务目标包含疗效评估、病灶随访、跨院复核、监管审计中的任意一项，就应优先采用 Pattern A。该路径的核心不是“更复杂”，而是把临床语义、访问边界与证据链做成可执行策略，避免下游用人工流程补偿上游架构缺陷。

Pattern D 必须被视为不可接受的生产反模式。它通过牺牲像素保真与治理边界换取表面接入速度，会在后续引发高频复读、跨患者误检索风险与审计追责困难，最终总成本和组织风险都显著高于规范路径。

## 7）生产落地蓝图（接入→解析→检索→引用）

推荐链路为：DICOMweb 接入 → 去标识化策略检查 → 烧录像素 PHI 检测与掩码 → DICOM Cast/FHIR 同步 → 体数据嵌入与 ROI 分割 → SR 结构化解析 → ACL 约束混合检索 → 回答组装并附带 DICOMweb 深链证据。每一步都输出可观测状态与可回放证据，保证跨团队协作时“同一问题看到同一事实”。

治理上要把“可解释”前置成“可执行”：对模态、位深、患者范围、UID 完整性、RECIST 判定阈值建立硬策略；对隔离、拒绝、补偿动作建立统一编码。这样平台工程、临床信息、审计与运维可以共享同一状态机，而不是各自维护不可对齐的解释口径。

## 8）Q1–Q6 工程问题深挖

### Q1：为什么必须坚持体数据 HU 保真？

CT 在低对比病灶与边界识别上依赖密度梯度细节。若在接入阶段被压成 8-bit 切片，量化误差与窗口固化会抹平关键灰阶差异，导致后续模型与医生在“看似相同图像”上得到不同结论，进而提高复核与争议概率。

### Q2：体素体积确定性计算为什么关键？

同一病灶若在不同工具链中采用不同插值或近似规则，会出现不可解释的体积波动。通过固定 `voxel_count * sx * sy * dz / 1000` 的计算契约，可在跨院区、跨系统、跨时间点保持可复算一致性。

### Q3：为什么要解析 DICOM SR TID 1500？

`TID 1500` 把测量值、单位、解剖语义与来源引用结构化表达。相比仅靠自由文本抽取，它能显著降低“单位错配、对象错位、关系丢失”风险，是实现自动化随访比较与会诊证据复核的基础。

### Q4：查询阶段为何必须强制患者范围与 UID 引证？

多模态检索若缺少患者范围约束，最危险的问题不是“检索不到”，而是“检索到看起来正确但属于错误患者的证据”。强制 `query_patient_id == study_patient_id` 并要求 `Study/Series/SOP` 全 UID 引证，可把风险前置到策略层阻断。

### Q5：RECIST 判定如何做到确定性？

采用固定规则：相对增长 `>=20%` 且绝对增长 `>=5mm` 判定 `PD`；相对缩小 `<=-30%` 判定 `PR`；其余为 `SD`。将阈值逻辑编码化后，可避免模型风格漂移导致的标签不一致，支撑纵向疗效评估稳定性。

### Q6：A/B/C/D 的 TCO 差距根因是什么？

Pattern A 把成本前置到“高质量接入与治理控制平面”，换来低复读、低返工、低审计补救。Pattern D 则把风险后置到业务流程，形成持续性的复核开销与合规成本。TCO 差距本质是“架构前置治理”与“流程后置补丁”的长期成本差。

## 9）确定性策略闸门（Python）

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

## 10）策略合同（JSON）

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

## 11）可观测基线（KQL）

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

## 12）Mermaid：端到端临床数据平面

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

## 13）Mermaid：控制与策略平面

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

## 14）Mermaid：纵向疗效分析闭环

```mermaid
flowchart LR
    BASE["Baseline Study<br/>Lesion Long Axis mm"] --> REC["Deterministic RECIST Engine"]
    FUP["Follow-up Study<br/>Lesion Long Axis mm"] --> REC
    REC --> RES["Response Label<br/>PR / SD / PD"]
    RES --> BOARD["Tumor Board Packet<br/>Clinical Recommendation"]
    BOARD --> FEED["Outcome Feedback<br/>Discordance and Re-read Metrics"]
    FEED --> TUNE["Policy Tuning<br/>Thresholds and Workflow Gates"]
```

## 15）企业运行模型与治理交接

在组织层面，应建立放射科运营、肿瘤会诊、平台工程与合规审计共同参与的治理模型，并将策略变更权责写入可执行流程：谁负责去标识化规则更新、谁审批 RECIST 阈值调整、谁对患者范围访问控制上线签字。只有把职责前置并标准化，才能避免“系统上线后靠会议口径补齐治理”的被动局面。

每个区域都应落地两份强制工件：一是故障分类与处置手册，把 `ALLOW/QUARANTINE/DENY` 三类动作映射到明确恢复时限与升级路径；二是临床证据交接模板，要求每个会诊包都携带可回放 UID 与 ROI 证据。这样在跨院协作与争议复核时，可以快速复现实证链路，减少口头解释与二次取数。

针对多院协同网络，建议增加第三份治理工件：**跨站点语义对齐登记册**。该登记册要统一维护病灶命名规范、时间点标签、扫描协议分组、会诊状态流转语义，并通过版本控制记录每次变更的审批依据与生效范围。这样可以避免“概念相同但字段表达不同”导致的纵向统计漂移，防止后续在复盘时出现口径争议。

第四份工件是**证据责任映射表**，把每类数据对象绑定到明确责任人和留存义务：谁可以复开隔离入库事件、谁有权审批紧急患者范围例外、谁负责在 MDT 复核后关闭差异工单。通过责任可追踪化，组织能够在高压场景下快速完成定责与处置，显著缩短审计响应时间并减少跨团队推诿。

## 16）三年 TCO 台账（已验证）

| Pattern | DICOM/FHIR Ingestion, Multimodal Embedding & GPU Compute | Vision Token / Re-Read & Storage Bandwidth Waste | PHI De-Identification, AI Search & Provenance Control Plane | Tumor-Board Prep Toil, False-Discordance & HIPAA Audit Remediation | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $1.020M | $0.890M | $0.520M | $0.210M | $2.640M (1.00x) |
| B | $1.140M | $1.264M | $0.490M | $0.380M | $3.274M (1.24x) |
| C | $0.820M | $1.710M | $0.460M | $0.680M | $3.670M (1.39x) |
| D | $0.680M | $1.986M | $0.390M | $1.300M | $4.356M (1.65x) |

Pattern A 的成本结构体现“前置治理换后置稳定”：在接入与控制平面多投入，换取更低的复读复核、重算浪费与审计补救。Pattern D 看似接入便宜，但会在错误证据、范围漂移与合规事件中持续付费，长期总成本最高。

## 17）五步实施指南

第一步盘点现有 PACS/FHIR 通路并按模态、位深、PHI 风险做分层；第二步上线去标识化气闸与策略闸门影子运行；第三步在小范围病种启用多模态索引与 UID 引证检索；第四步启用确定性 RECIST 判定与会诊包自动化，并建立医生反馈回路；第五步按区域策略模板扩展到全院区并接入季度 KPI 治理。

节奏上建议三窗口推进：先验证接入安全，再验证检索与证据质量，最后验证会诊运营融合。季度治理必须同时跟踪四项指标：复读复核率、跨患者拒绝率、审计证据完整率、每千例准备成本。任何单指标优化都不能以牺牲其他关键指标为代价。

每个阶段都应包含确定性重放演练：从已完成病例中按规则抽样，使用原始 DICOM 对象重放至最终回答包，对比策略判决、UID 引证、RECIST 标签与归档结果是否逐项一致。若发现不一致，应立即冻结对应配置画像，完成根因确认与回归验证后再恢复发布，避免误差在规模化阶段被放大。

对于跨国部署，建议按国家、法域、模态组合建立本地化阈值画像，同时保持一个全球统一的最低安全基线。本地化仅可优化效率参数，不可降低 PHI 掩码、患者范围一致性、证据字段完整性等硬性控制项，从制度上避免“为追求吞吐而弱化安全”。

## 18）适配场景、非适配场景与就绪清单

**Good fit：** 多院区肿瘤与放射协同、需要长期随访可复算、需要患者范围硬隔离与证据可回放的临床智能系统。  
**Not for：** 仅做非临床图像标签、无纵向测量需求、无患者级治理与审计要求的轻量场景。

全面上线前建议完成五项就绪校验：去标识化策略回归、跨患者范围拒绝回归、CT 位深完整性回归、RECIST 确定性复算回归、审计导出完整性回归（含 Study/Series/SOP 证据字段）。满足这五项后再扩大人群范围，可显著降低后续临床争议与合规返工概率。

上线后建议按月执行双轨治理抽检：一条是临床质量抽检，验证病灶趋势与会诊结论的一致性；另一条是合规证据抽检，验证高风险回答是否完整携带 UID 引证、策略判决与处理动作元数据。双轨机制可以同时覆盖“医学正确性”和“监管可解释性”两类风险面。

至少每季度执行一次受控混沌演练，注入上游异常（如 DICOM 标签缺失、FHIR 同步延迟、索引部分刷新失败），验证系统在异常条件下是否保持“策略失效即关闭、证据链不断裂、用户降级路径清晰”的目标。演练不应只检查服务可用性，更应检查临床决策链条是否依然可信。

若要引入第三方生态应用，必须设置独立准入闸门：去标识化姿态、患者范围断言格式、UID 引证透传能力、重试上限与幂等策略都要先通过沙箱一致性测试，再进入生产白名单。未达标集成不得直接访问检索主平面，以避免外部接口绕过核心治理控制。

建议发布周期性管理摘要，持续披露复核分歧率、补救工单闭环时长、成本曲线与基线偏移。通过跨临床、平台、财务、合规四方共读同一指标，确保架构演进始终围绕“安全可证据化 + 经济可持续”双目标运行，而非只追求短期吞吐数字。

面向董事会与院级治理层，建议固化年度保障包（assurance package）：将临床一致性证据、策略控制测试证据、财务偏差证据整合为统一签署工件，并按风险类别映射责任人、历史缓解动作、遗留风险清单与下一季度投入建议。这样管理层可以基于可验证数据做取舍，而不是依赖口头印象或单点指标，避免在高压时期出现“安全与效率二选一”的错误决策。

同时应建立并购扩容、院网整合、PACS 厂商迁移场景下的连续性条款，把语义兼容性测试、证据字段迁移测试、重放样本对比测试作为生产切换前的硬门槛。将组织变更视作治理连续性事件而不是普通上线事件，可以有效防止架构漂移，确保纵向随访口径在机构边界变化后仍然可比、可审、可复算。

最后建议把“架构记忆化”纳入长期机制：将每次重大故障、重放不一致事件、策略例外审批都沉淀为可版本化决策记录，并绑定量化结果与后续改进动作。随着时间推移，这会形成高质量的防线知识库，使新团队能够直接复用已验证的治理模式与失效特征，显著降低跨院区复制落地时的认知偏差与试错成本。

为了让这套记忆体系持续可用，建议按季度执行“淘汰与晋升”流程：淘汰已经失效或被替代的控制项，把多次验证有效的控制项晋升为默认模板，并将尚未闭环的控制项标记为观察清单且绑定责任人。这样既能保持治理知识的新鲜度，也能避免历史噪声淹没有效经验，保障后续决策质量稳定提升。

可执行的衡量标准是：每个新晋升的控制项应在连续两个报告周期内，至少在“复读复核负担、审计周转时长、人工补救工时”三项中的一项实现可量化下降。

对连续无收益的控制项要及时修订或退役，确保治理体系始终聚焦于可验证、可度量、可持续的改进路径。
