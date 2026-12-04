# 工业视觉缺陷检测 VLM 边云协同服务选型 FAQ

## 1）执行摘要

本指南面向高速制造 AOI 场景：`24` 条精密电子与动力电池产线、`60 fps` 的 `12MP` 相机输入、并要求产线本地 PLC 拒收动作在 `<25 ms` P99 内稳定完成。企业既要保证毫秒级动作确定性，又要把不确定缺陷样本升级到云端 VLM 做根因分类、返工建议与质量知识沉淀。

推荐 Pattern A：`双层确定性边缘反射 + 异步云端 VLM 升级`。三年 TCO 为 **`$0.840M + $0.660M + $0.410M + $0.240M = $2.150M (1.00x)`**。对照模式成本分别为 Pattern B **`$2.775M (1.29x)`**、Pattern C **`$3.225M (1.50x)`**、Pattern D **`$3.655M (1.70x)`**。

核心结论：工业视觉不是“把所有帧都送云端”就能提高质量。真正可持续的架构必须把确定性动作留在边缘、把复杂语义解释放在云端、把高风险动作放在人工签核门内，并将安全互锁、模型签名、链路饱和和误停线代价纳入统一状态机治理。

## 2）业务场景与问题边界

在高节拍制造线中，视觉系统承担的不只是识别任务，更是生产节拍、质量成本与设备安全之间的实时协调器。产线通常按秒甚至亚秒节拍推进，任何检测迟滞都会直接转化为漏检或误停线；任何治理缺失都会在跨班组、跨工厂扩展时放大为运营风险。

企业在推进视觉智能体时面临三重矛盾：第一，速度与准确性的矛盾，既要保证 `<25 ms` P99 决策闭环，又要减少细微缺陷漏检；第二，本地自治与云端洞察的矛盾，边缘必须可离线持续运行，而云端又承担模型升级与跨站点知识复用；第三，自动化与安全责任的矛盾，产线动作自动化程度越高，对签核、追溯与互锁机制要求越高。

此外，工厂环境具有天然的非平稳性：光照漂移、工件反光、夹具磨损、镜头污染、产线震动、批次材料差异都会改变图像分布。若架构没有把“漂移检测、阈值校准、失效回放、责任归因”前置成系统能力，模型性能会在数周内出现明显衰减，最终把问题推给人工巡检和返工队列。

在经营视角下，最昂贵的不是单次推理成本，而是“伪废品+漏放行+误停线”的复合损失：伪废品抬高原料与工时消耗，漏放行放大召回和信誉成本，误停线则以分钟级吞吐损失迅速侵蚀毛利。架构评估必须把这三类损失纳入同一财务口径，避免只看 GPU 或许可证账单导致决策偏差。

很多团队在早期验证阶段容易忽略“班次差异”和“工艺切换”对模型行为的影响：白班与夜班的环境光、设备温升、维护节奏、来料批次和操作手法并不一致，导致同一模型在不同班次出现稳定性差异。建议从第一天就按班次拆分监控看板，分别追踪误报率、漏检率、停线触发率、人工复核时长和恢复时长，并把这些指标映射到策略版本与设备状态。这样做可以在问题还处于可控阶段时快速定位“是模型漂移、设备漂移，还是流程漂移”，避免在月底复盘时才发现系统性偏差已经扩大到经营层面。

此外，制造现场常常存在“局部最优”陷阱：单条产线为了追求短期节拍，把阈值临时调得更激进，结果把风险外溢到下游复检、返工或客诉。为避免这种跨环节转移成本，建议把阈值变更纳入统一变更流程，要求填写预期收益、潜在副作用、回滚条件和观察窗口，并由质量与工艺双签核。平台层面可自动检测“阈值变化后异常结构是否恶化”，一旦恶化立即回滚并触发复盘。通过这种机制，组织可以在保障灵活性的同时保持全局一致性，确保每次优化都在可审计、可解释、可回退的边界内进行。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：双层确定性边缘反射 + 异步云端 VLM 升级

边缘侧在工业 IPC 上运行签名校验后的 ONNX/TensorRT 模型，完成毫秒级缺陷判断与 PLC 联动；仅把低置信或新型缺陷送入云端 VLM 升级通道，形成“快路径稳定、慢路径聪明”的协同机制。该模式天然适配离线生存、分级升级、跨站点知识回流和高风险动作签核。

### 3.2 Pattern B：商业专有机器视觉套件（Cognex / LandingAI）

商业套件在部署便捷性、标注工作台与行业模板上具有成熟优势，适合快速起步与标准化场景。但在多系统联动、开放编排、跨模型治理与大规模站点扩张时，常面临较高许可与接口约束。

### 3.3 Pattern C：100% 云端前沿 VLM 逐帧流式判定

该模式把边缘判断几乎完全外移到云端，容易遭遇 WAN 抖动、带宽峰值和可用性中断风险。即便模型能力强，也难满足高节拍产线对确定性时延和离线自治的硬约束。

### 3.4 Pattern D（反模式）：静态像素阈值 + 未签核云端直连 PLC 停线

静态规则在工况变化下会快速失效，并产生较高误报误停；若再叠加“未验证云端结果直接触发 PLC”路径，会把安全风险从技术问题升级为生产事故风险。

## 4）端到端参考架构分层

建议采用六层解耦：
1. **采集与执行层**：相机、工业网络、PLC 控制器与边缘 IPC；
2. **边缘推理层**：签名模型加载、ONNX/TensorRT 推理、毫秒级动作闭环；
3. **升级与缓冲层**：不确定样本环形缓冲、批次打包、可恢复上传；
4. **云端语义层**：Foundry 细粒度缺陷分类、根因标签、工艺建议；
5. **治理与签核层**：停线/配方覆盖请求的人审门、策略版本审计、互锁防绕过；
6. **运营与财务层**：误报漏报复盘、产线节拍看板、TCO 与风险储备校准。

工程实施中应统一 `frame_id + line_id + policy_version` 三元键，确保边缘与云端日志可精准对齐。每次动作结果应附带“来源模型、置信区间、执行延迟、签核状态、责任角色”字段，避免后续排障陷入口径争议。

同时建议将“安全互锁门禁”与“质量阈值门禁”彻底分离：安全门禁关注可执行性边界，不可降级；质量门禁关注识别精度，可在受控范围内迭代。若二者混用，运营团队会错误地把安全故障当成识别参数问题处理，造成治理盲区。

对于跨工厂复制，建议以模板化策略包发布：每次复制必须伴随模型摘要签名、产线参数映射、回放基线和灰度回退计划。这样可把站点扩展从“经验迁移”提升为“可验证交付”，显著降低上线波动和事故概率。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: Edge Reflex + Async Cloud VLM Escalation | Pattern B: Proprietary Machine Vision Suite | Pattern C: 100% Cloud Frontier VLM Streaming | Pattern D: Static Pixel Rules + Direct Cloud PLC Stop |
|---|---|---|---|---|
| 1) 边缘确定性时延能力 | 高 | 中高 | 低 | 中 |
| 2) 离线生存与连续生产 | 高 | 中 | 低 | 中 |
| 3) 安全互锁与动作可信 | 高 | 中高 | 中 | 低 |
| 4) 缺陷语义解释深度 | 高 | 中高 | 高 | 低 |
| 5) WAN 抖动韧性 | 高 | 中 | 低 | 中 |
| 6) 多系统集成开放性 | 高 | 中 | 中 | 低 |
| 7) 站点复制可扩展性 | 高 | 中 | 中低 | 低 |
| 8) 审计可回放完整性 | 高 | 中高 | 中 | 低 |
| 9) Day-2 运维负担 | `1.60 FTE` | `1.75 FTE` | `2.20 FTE` | `2.45 FTE` |
| 10) 误停线与伪废品尾部风险 | 低 | 中 | 中高 | 极高 |
| 11) 召回与漏检风险 | 低 | 中 | 中高 | 高 |
| 12) 3-Year TCO | `$0.840M + $0.660M + $0.410M + $0.240M = $2.150M (1.00x)` | `$0.790M + $0.520M + $1.210M + $0.255M = $2.775M (1.29x)` | `$1.480M + $0.710M + $0.390M + $0.645M = $3.225M (1.50x)` | `$0.510M + $0.890M + $0.360M + $1.895M = $3.655M (1.70x)` |

矩阵显示 Pattern A 的优势不在单点指标，而在“边缘确定性、云端解释力、治理闭环”三者协同。Pattern B 适合工具化快启；Pattern C 与 D 在高节拍和高可靠场景下长期成本与风险显著偏高。

## 6）推荐结论与反模式警示

推荐结论：
- **结论一**：将 PLC 安全互锁、签名模型校验、禁止云端直写 PLC 设为不可绕过硬门；
- **结论二**：将光学校准漂移、边缘 P99 超阈、运动模糊异常设为前置拒绝条件；
- **结论三**：将云端升级率与 WAN 利用率联动节流，防止缓冲爆仓导致级联拥塞；
- **结论四**：将停线/配方覆盖请求纳入质量工程师签核，确保动作责任闭环。

反模式警示：
- 把不确定缺陷都推给云端并等待回传再执行产线动作；
- 在未签名模型、未校准镜头、未知阈值漂移条件下继续自动动作；
- 用单一阈值规则覆盖全部工况并忽略批次与照明变化；
- 将云端分析结果直接触发 PLC 停线而不经本地互锁与人审；
- 只看检测准确率，不看误停线和伪废品造成的经营损耗。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

**Day 0（规则冻结）**：冻结互锁策略、签名策略、延迟 SLA、升级阈值、签核责任矩阵。  
**Day 1（双层路径上线）**：上线边缘快路径、云端慢路径、缓冲与重放、基础审计链。  
**Day 2（经营化运行）**：周度复盘误报漏报、月度校准容量与阈值、季度更新 TCO 与风险储备。

建议建立“班次级失效复盘”机制：按班次汇总被拒绝帧、被升级帧、被签核动作及最终工艺结论，形成可追溯的改进清单。对高频误判类型，应同步输出“规则修正建议 + 数据采样建议 + 光学维护建议”，把问题分层归因到模型、设备与流程。

在组织流程上，建议把质量、设备、工艺、IT/OT 安全、财务五方纳入固定节奏看板。每次策略变更都要明确“收益假设、风险边界、回滚条件、观测窗口”，并保留回放证据。这样才能让平台演进可解释、可审计、可持续。

## 8）架构师常见决策问答（Q1–Q6）

Q1：为何必须把快路径放在边缘？因为产线节拍对确定性时延有刚性约束。  
Q2：为何云端只处理不确定样本？因为云端更适合语义解释而非毫秒级动作。  
Q3：为何要联动升级率和 WAN 利用率节流？因为单看其一会遗漏拥塞放大效应。  
Q4：为何停线动作必须签核？因为停线与配方覆盖属于高影响不可逆决策。  
Q5：如何平衡准确率和连续生产？用分层门禁把风险分配到合适执行层。  
Q6：如何定义成功？同时看误报、漏检、停线时长、返工成本和审计合规稳定性。

建议将 Q1–Q6 转化为可执行指标：边缘 P99、升级率、缓冲滞留时长、签核时效、伪废品率、漏放行率、异常恢复时长。只有把这些指标映射到责任团队与治理动作，平台才能从“模型项目”变成“生产系统”。

## 9）确定性策略守卫（Python）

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

## 10）策略基线（JSON）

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

## 11）可观测与审计关联（KQL）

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

## 12）边缘-云端协同拓扑（Mermaid）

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

## 13）策略状态机（Mermaid）

```mermaid
flowchart TD
    F1[F1 403 Safety/Supply Chain Block]
    F2[F2 422 Optical/Latency Reject]
    F3[F3 429 Escalation Saturation Throttle]
    F4[F4 202 Human Escalation]
    F5[F5 200 Deterministic Execute]

    Start([Frame Input]) --> F1 -->|pass| F2 -->|pass| F3 -->|pass| F4 -->|pass| F5

```

## 14）运营指标回路（Mermaid）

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

## 15）业务适配性判定

### 15.1 Good fit

- 需要在本地毫秒级闭环并可离线连续运行的高节拍产线；
- 需要把不确定缺陷升级到云端并积累跨站点缺陷知识图谱；
- 需要对停线与配方覆盖动作进行分级签核和全链路审计；
- 需要统一评估误报、漏检、返工、停线与召回的综合经营成本。

**15.2 Not for**

- 低节拍且容许人工主导判定、对实时性要求不高的场景；
- 单站点小规模试验且暂无跨系统治理要求的短期项目；
- 无法提供基础 OT 安全互锁、签名发布和审计字段的组织环境；
- 仅关注模型准确率、暂不关注生产连续性与治理责任闭环的团队。

## 16）三年 TCO 与财务归因

### 16.1 四模式成本分解（单位：百万美元）

| Pattern | Edge/Cloud Vision Runtime & WAN | Vision ML & Edge MLOps Engineering | Factory MES Integration, Safety & Licensing | False-Scrap, Escape Recall & Line-Stop Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A (Recommended) | $0.840M | $0.660M | $0.410M | $0.240M | **$2.150M (1.00x)** |
| Pattern B | $0.790M | $0.520M | $1.210M | $0.255M | **$2.775M (1.29x)** |
| Pattern C | $1.480M | $0.710M | $0.390M | $0.645M | **$3.225M (1.50x)** |
| Pattern D (Anti-Pattern) | $0.510M | $0.890M | $0.360M | $1.895M | **$3.655M (1.70x)** |

建议将“误停线分钟成本”“漏放行召回成本”“伪废品材料与工时成本”拆成独立台账并按产线归集。只有把成本拆细到责任域，管理层才能准确识别投入优先级。

## 17）实施路线与治理清单

建议采用“五步法”推进：
1. **统一边界**：定义互锁、签核、升级、回滚边界与责任图谱；
2. **快慢分层**：边缘快路径先达成稳定 SLA，再引入云端慢路径语义增益；
3. **证据闭环**：将帧级证据、动作结果、签核记录与 MES 结果打通；
4. **运营校准**：按周校准阈值与容量，按月复盘误报漏检与停线结构；
5. **财务联动**：按季度更新 TCO、风险储备与产线收益曲线。

治理清单建议至少覆盖：模型签名发布、灰度分流、回滚开关、站点白名单、审计留存、班次复盘、异常演练、跨团队值班手册。清单不是形式材料，而是确保系统可持续运行的最小操作系统。

为了让治理机制真正落地，建议把每条清单项都绑定“触发条件、执行责任人、验证证据、超时升级路径”四元信息。例如当边缘时延连续三个窗口超过阈值时，系统不仅要自动降级到保守策略，还要自动生成排障工单并推送给当班设备工程师与质量负责人。这样可以避免“看到了异常但没人接手”的执行断层。

在多工厂部署中，最常见的问题并非算法本身，而是站点间参数漂移与操作习惯差异。建议将相机曝光、光源配置、输送速度、工装定位公差等关键变量纳入统一配置中心，并通过版本化发布控制同步节奏。任何站点的临时参数调整都必须写回配置基线并经过复核，否则会在后续升级时引入隐性回归。

建议建立“缺陷字典与工艺语义映射”机制，把视觉标签、MES 工单类型、返工动作、质量结论建立稳定映射关系。这样云端 VLM 输出才能被下游系统稳定消费，而不是每个班组按自然语言自行解释。语义映射稳定后，还可对历史缺陷做趋势聚类，提前发现设备老化或工艺偏移的早期信号。

对于财务侧，建议把“误停线分钟损失”“伪废品材料损失”“漏放行潜在召回准备金”“人工复核工时”拆分成可追踪指标，并与策略版本关联。这样每次策略升级都能清楚回答：成本变化来自识别效果提升、流程优化，还是仅仅把风险转移到了别处。只有在这种可解释的财务闭环下，平台扩张才具备可持续投资依据。

## 18）结论：Good fit / Not for / Readiness

结论上，Pattern A 适合把工业视觉从“单点算法成功”升级为“经营级系统成功”。它通过边缘确定性闭环保护产线节拍，通过云端语义升级提升缺陷解释力，通过签核与审计机制约束高风险动作，最终在质量、效率、合规与财务之间形成可持续平衡。

若组织当前缺乏 OT 安全基础、签名发布流程、跨团队治理节奏，可先补齐基础能力再推进大规模自动化，否则会在上线后快速遭遇误停线争议与责任归因困难。就绪判断应以可观测性、回滚能力、签核流程与跨部门协同成熟度为核心，而非仅以模型离线准确率作为单一标准。

补充一点，工业视觉平台的成熟度不应只由“检测准确率”定义，还应由“异常处置可预测性”定义。也就是说，当系统出错时，团队是否能在可接受时间内定位原因、恢复产线并给出可审计说明。把可恢复性设计进架构，往往比把单点精度再提升几个百分点更能决定长期业务价值。

最终判断是否进入规模化推广，可使用四个就绪信号：第一，边缘快路径在高峰班次连续稳定；第二，云端升级路径在带宽波动下仍可控；第三，高风险动作签核与回放证据完整；第四，财务指标证明风险储备和返工成本持续下降。四项同时满足时，平台才具备跨厂复制与持续运营的条件。

如果四项信号仅满足其二或其三，建议维持受控灰度而非全面铺开，通过补齐短板后再扩容，避免把可管理问题演化为系统性生产风险。

稳态优先，扩张次之，是工业场景长期成功的关键纪律。
