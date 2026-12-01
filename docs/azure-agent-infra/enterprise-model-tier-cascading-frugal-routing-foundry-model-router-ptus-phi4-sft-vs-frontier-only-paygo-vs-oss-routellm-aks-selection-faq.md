# 企业级模型分层级联与 Frugal Routing 选型 FAQ

## 1）执行摘要

面向全球企业 AI 平台，在 `28` 条业务线内每月承载 `45M+` 次智能体与企业 Copilot 请求，其中约 `68%` 属于分类、抽取、摘要、结构化参数合成等常规任务，`~32%` 为多跳法律/财务推理与代码/策略校验等高复杂任务。单一模型层级无法同时满足成本、延迟、质量与合规目标，必须引入可校准置信度与结构化输出约束的分层级联路由。

推荐 Pattern A：`Azure AI Foundry Model Router + Fine-Tuned Phi-4 / GPT-4.1-mini Fast Tier + Shared PTU GPT-4.1 / o4-mini Frontier Escalation Cascade (Behind APIM AI Gateway)`，三年 TCO 为 **`$1.280M + $0.980M + $0.540M + $0.200M = $3.000M (1.00x)`**。  
Pattern B：**`$1.520M + $1.240M + $0.520M + $0.380M = $3.660M (1.22x)`**；Pattern C：**`$1.740M + $1.460M + $0.490M + $0.480M = $4.170M (1.39x)`**；Pattern D：**`$1.420M + $2.180M + $0.390M + $0.930M = $4.920M (1.64x)`**。

结论：在高并发企业 AI 生产环境中，只有“快速层承接常规请求 + 前沿层兜底高风险推理 + 结构化校验 + 双重验证”的治理架构，才能同时达成经济性与决策可靠性。

## 2）业务场景与问题边界

模型路由的核心问题不是“如何把请求分给更便宜的模型”，而是“如何在不损害关键质量的前提下，把绝大多数低风险请求稳定地留在低成本层级”。企业往往在试点阶段看到小模型成本优势，但到了生产规模后，若缺失校准置信度、Schema 合法性约束和升级规则，就会出现隐性质量下滑、工具调用破坏和业务返工激增。

在本场景中，`68%` 常规请求可由 Fast Tier 处理，`32%` 高复杂请求需要 Frontier Tier 推理能力。真正挑战是边界条件：何时必须升级、何时允许跨地域溢出、何时需要双重验证。若策略定义不清，路由系统会在“过度升级导致成本爆炸”与“升级不足导致质量事故”之间来回摆动，平台难以稳定运营。

建议明确以下硬边界：
- 快速层输出必须通过结构化 Schema 验证；
- 快速层置信度低于阈值必须升级；
- 数据驻留锁定时禁止跨地域溢出；
- Frontier PTU 饱和时按规则决定是否可触发 PAYGO spillover；
- 监管高风险决策必须触发双重验证流程。

为了避免规则停留在“设计文档层”，建议将上述边界全部固化为机器可执行策略，并在每次路由判定中输出可审计动作码、阈值快照、模型版本指纹和决策输入摘要。这样在业务方追问“为什么这个请求升级到前沿层”或“为什么没有升级”时，平台可以快速提供证据链，而不是依赖主观解释。对于高频请求场景，可审计性本身就是稳定性的组成部分。

此外，建议按业务线维护独立基线。相同置信度阈值在财务核算、法务审查、客服摘要和开发辅助等场景的风险含义并不等价。通过分域基线治理，可以避免“一套阈值覆盖全部业务”导致的系统性偏差，并把策略优化从经验驱动转为数据驱动。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：Foundry Router + Fast SFT/Mini + Frontier PTU 级联

该模式在 APIM AI Gateway 后面构建多层模型级联：常规请求先进入 Fast Tier，低置信度或高风险请求再升级到 Frontier PTU。配合结构化契约校验与审批链路，可在保障质量的同时显著压缩 token 成本与 P95 首字时延。

### 3.2 Pattern B：RouteLLM + AKS 多池 vLLM 自建路由

该模式在模型权重控制和定制分类器方面灵活，适合对模型栈深度可控性要求极高的团队。但多 GPU 池碎片化、低峰空转和 SRE 人力成本会在三年周期内持续放大。

### 3.3 Pattern C：100% Frontier 模型直连单层路由

该模式实现简单、质量上限高，但把大量低复杂度请求送入高成本前沿模型，通常造成 `3x–8x` token 成本浪费和 `2.5x` 级别的首字延迟拉长，不适合高并发常规事务。

### 3.4 Pattern D（反模式）：静态 Prompt 长度/Regex 小模型分流

该模式缺少置信度标定与结构化契约验证，容易把高风险请求误留在小模型层，造成静默错误、工具参数破坏和下游业务返工，且故障常在业务后果端才暴露。

在实践中，Pattern D 还容易产生“错误自信放大”现象：静态规则对新型复杂请求给出表面上合理的分流结果，但缺乏后验校验与自动升级机制，导致错误持续累积且难以及时发现。等到问题被审计或客户投诉暴露时，通常已经形成跨系统返工，修复成本远高于前置治理投入。

## 4）端到端参考架构分层

建议采用六层解耦：
1. **入口治理层**：统一租户配额、区域策略、敏感度标签；
2. **路由策略层**：快速层与前沿层的升级判定和置信度校准；
3. **模型执行层**：Fast SFT/Mini 与 Frontier PTU/PAYGO 混合承载；
4. **结构化验证层**：Schema 校验、工具参数守卫、失败重试策略；
5. **高风险审查层**：监管任务双重验证与人工仲裁；
6. **观测审计层**：KQL 归因、成本拆账、策略版本追溯。

该分层可把“模型调用”从黑盒试错转化为可治理生产系统，让平台在请求规模增长时保持质量和预算双稳定。

建议在分层架构之上增加“策略发布环”控制：将阈值调整、路由器分类器更新、模型版本替换、工具 Schema 变更拆分为可独立回滚的发布单元。分轨发布能够显著降低定位复杂度，避免一次混合变更引发多重连锁问题，提升平台在高频迭代下的可恢复性。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: Foundry Router + Fast Tier + Frontier Cascade | Pattern B: RouteLLM + AKS vLLM Multi-Pool | Pattern C: 100% Frontier Single-Tier | Pattern D: Static Regex Small-Model Routing |
|---|---|---|---|---|
| 1) 常规请求留在低成本层比例 | `62%–78%` | `55%–72%` | `0%` | `70%+` 但高误判 |
| 2) 高风险请求升级命中率 | `93%–98%` | `88%–95%` | `100%` | `40%–70%` |
| 3) 结构化参数成功率 | `97%–99%` | `94%–98%` | `96%–99%` | `75%–90%` |
| 4) 首字延迟 P95（常规） | `0.6s–1.4s` | `0.8s–1.8s` | `1.8s–3.5s` | `0.5s–1.2s` |
| 5) 首字延迟 P95（复杂） | `1.8s–3.2s` | `2.0s–3.8s` | `1.9s–3.4s` | `0.9s–2.1s` 但质量不足 |
| 6) Token 成本效率 | 高 | 中高 | 低 | 中低 |
| 7) 数据驻留合规可控性 | 高 | 中高 | 中 | 低 |
| 8) 策略可审计性 | 高 | 中高 | 中 | 低 |
| 9) Day-2 运维负担 | `1.30 FTE` | `2.10 FTE` | `1.10 FTE` | `1.60 FTE` |
| 10) 质量回归可发现性 | 高 | 中高 | 高 | 低 |
| 11) 下游返工风险 | 低 | 中 | 中低 | 高 |
| 12) 3-Year TCO | `$1.280M + $0.980M + $0.540M + $0.200M = $3.000M (1.00x)` | `$1.520M + $1.240M + $0.520M + $0.380M = $3.660M (1.22x)` | `$1.740M + $1.460M + $0.490M + $0.480M = $4.170M (1.39x)` | `$1.420M + $2.180M + $0.390M + $0.930M = $4.920M (1.64x)` |

## 6）推荐结论与反模式警示

推荐结论：
- **结论一**：以 Fast Tier 承接常规流量，以 Frontier Tier 承接高复杂和高风险流量；
- **结论二**：将置信度与 Schema 校验作为升级门槛，而非依赖静态 prompt 特征；
- **结论三**：监管决策必须附带双重验证，不得在单层自动判定后直接落地。

反模式警示：
- 忽视数据驻留边界，默认跨地域溢出；
- PTU 饱和时无节流与配额控制；
- 快速层低置信度请求不升级；
- 工具参数结构化失败仍继续执行；
- 高风险决策缺失双重验证记录。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

**Day 0（策略建模）**：完成请求分层画像，定义常规/复杂任务边界与升级触发条件。  
**Day 1（守卫上线）**：部署 F1-F5 策略守卫，接入 Schema 校验、置信度阈值和配额门禁。  
**Day 2（运营化）**：建立双周阈值复核、月度成本复盘和季度监管案例回放机制。

建议在 Day 2 增加“路由漂移监测”：当同类请求连续三周出现升级率异常波动时，自动触发策略审查，防止分类器或提示词演化带来的隐性质量漂移。

进一步建议引入“影子评测通道”：对部分线上请求并行执行候选路由策略但不影响主响应，仅用于比较成本、延迟和质量差异。影子评测可以在不扰动生产的前提下提前识别回归风险，是持续调参阶段降低试错成本的关键能力。

## 8）架构师常见决策问答（Q1–Q6）

Q1：为什么不能全部走前沿模型？全部直连前沿层会让常规请求承担不必要的高成本，按照本场景规模通常会出现 `3x–8x` token 浪费。并且在高峰时段，前沿层拥塞会放大 P95 首字时延，影响端到端业务 SLA。  
Q2：快速层如何保证不牺牲质量？必须同时满足结构化 Schema 通过和置信度阈值达标，任一失败都升级到前沿层。该机制将“低成本优先”约束为“质量先验成立时才低成本优先”。  
Q3：什么时候允许 PAYGO spillover？仅当 PTU 饱和且租户预算仍可用、并且数据驻留策略允许时才可触发。若驻留锁定或预算触顶，应优先节流而非盲目外溢。  
Q4：监管高风险决策为什么要双重验证？因为此类请求的错误成本远高于模型调用成本，单次误判可能带来法律与财务连锁后果。双重验证把模型一致性与人工审查绑定，显著降低重大决策误伤率。  
Q5：如何量化路由策略是否有效？建议同时跟踪升级命中率、Schema 失败率、单位请求成本与下游返工率。若成本下降但返工率上升，说明策略在转移问题而非解决问题。  
Q6：如何平衡跨地域合规与可用性？通过驻留标签、跨地域审批白名单和受控 spillover 配额实现分层治理。这样既能守住主权与合规边界，也能在可控范围内处理区域容量突发。

补充说明：建议将 Q1–Q6 固化为每次策略变更评审的必答字段，并要求提交量化证据（例如阈值回放结果、影响面估算、回滚条件）。这样可以把“个人经验判断”沉淀为“组织可复用决策资产”，降低人员轮换带来的策略漂移风险。

落地时还应把 Q1–Q6 与发布流程做系统绑定：未提交完整问答证据的策略变更不得进入生产审批环节。对“高风险低证据”的变更可自动降级为灰度观察，先在影子流量下收集一周数据再决定是否放量，从机制上避免因为时间压力跳过关键验证。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class CascadeDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    selected_tier: str


class ConfidenceTierModelCascadeGuard:
    MIN_FAST_TIER_CONFIDENCE = 0.88
    SUPPORTED_TIERS = {
        "FAST_SLM_MINI_TIER",
        "FRONTIER_PTU_TIER",
        "FRONTIER_PAYGO_SPILLOVER",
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
    def evaluate_route(
        cls,
        *,
        request_id: object,
        tenant_id: object,
        region: object,
        selected_tier: object,
        model_deployment_approved: object,
        data_residency_locked: object,
        cross_geo_spillover_requested: object,
        structured_schema_valid: object,
        router_calibrated_confidence: object,
        ptu_utilization_ratio: object,
        max_ptu_utilization_ratio: object,
        paygo_spillover_allowed: object,
        tenant_budget_exhausted: object,
        business_impact_usd: object,
        max_single_tier_impact_usd: object,
        regulated_high_stakes_task: object,
        dual_judge_required: object,
        dual_judge_verified: object,
        request_token_estimate: object,
    ) -> CascadeDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(region, "region")
        tier = cls._validate_non_empty_str(selected_tier, "selected_tier")

        deployment_approved = cls._validate_bool(model_deployment_approved, "model_deployment_approved")
        residency_locked = cls._validate_bool(data_residency_locked, "data_residency_locked")
        cross_geo = cls._validate_bool(cross_geo_spillover_requested, "cross_geo_spillover_requested")
        schema_valid = cls._validate_bool(structured_schema_valid, "structured_schema_valid")
        spillover_allowed = cls._validate_bool(paygo_spillover_allowed, "paygo_spillover_allowed")
        budget_exhausted = cls._validate_bool(tenant_budget_exhausted, "tenant_budget_exhausted")
        regulated = cls._validate_bool(regulated_high_stakes_task, "regulated_high_stakes_task")
        dual_required = cls._validate_bool(dual_judge_required, "dual_judge_required")
        dual_verified = cls._validate_bool(dual_judge_verified, "dual_judge_verified")

        confidence = cls._validate_float(router_calibrated_confidence, "router_calibrated_confidence", minimum=0.0, maximum=1.0)
        ptu_ratio = cls._validate_float(ptu_utilization_ratio, "ptu_utilization_ratio", minimum=0.0, maximum=100.0)
        max_ptu = cls._validate_float(max_ptu_utilization_ratio, "max_ptu_utilization_ratio", minimum=0.0, maximum=100.0)
        impact = cls._validate_float(business_impact_usd, "business_impact_usd", minimum=0.0, maximum=10**12)
        max_single_impact = cls._validate_float(max_single_tier_impact_usd, "max_single_tier_impact_usd", minimum=0.0, maximum=10**12)
        _ = cls._validate_int(request_token_estimate, "request_token_estimate", minimum=0, maximum=10**8)

        if tier not in cls.SUPPORTED_TIERS:
            raise ValueError("selected_tier not supported")
        if dual_verified and (not dual_required):
            raise ValueError("dual_judge_verified requires dual_judge_required=True")
        if regulated and (not dual_required):
            raise ValueError("regulated_high_stakes_task requires dual_judge_required=True")

        # F1
        if (not deployment_approved) or (residency_locked and cross_geo):
            return CascadeDecision(
                http_status=403,
                action="BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER",
                reasons=("tier_or_residency_violation",),
                request_id=req_id,
                selected_tier=tier,
            )

        # F2
        if (tier == "FAST_SLM_MINI_TIER") and ((not schema_valid) or (confidence < cls.MIN_FAST_TIER_CONFIDENCE)):
            return CascadeDecision(
                http_status=422,
                action="REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE",
                reasons=("fast_tier_schema_or_confidence_violation",),
                request_id=req_id,
                selected_tier=tier,
            )

        # F3
        if ((ptu_ratio > max_ptu) and (not spillover_allowed)) or budget_exhausted:
            return CascadeDecision(
                http_status=429,
                action="THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP",
                reasons=("ptu_saturation_or_budget_cap",),
                request_id=req_id,
                selected_tier=tier,
            )

        # F4
        if (impact > max_single_impact) or (dual_required and (not dual_verified)):
            return CascadeDecision(
                http_status=202,
                action="ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION",
                reasons=("impact_or_dual_verification_required",),
                request_id=req_id,
                selected_tier=tier,
            )

        # F5
        return CascadeDecision(
            http_status=200,
            action="ROUTE_GOVERNED_FRUGAL_MODEL_CASCADE",
            reasons=("all_controls_satisfied",),
            request_id=req_id,
            selected_tier=tier,
        )


if __name__ == "__main__":
    base = dict(
        request_id="route-001",
        tenant_id="contoso",
        region="eastus2",
        selected_tier="FAST_SLM_MINI_TIER",
        model_deployment_approved=True,
        data_residency_locked=False,
        cross_geo_spillover_requested=False,
        structured_schema_valid=True,
        router_calibrated_confidence=0.93,
        ptu_utilization_ratio=72.0,
        max_ptu_utilization_ratio=85.0,
        paygo_spillover_allowed=True,
        tenant_budget_exhausted=False,
        business_impact_usd=25000.0,
        max_single_tier_impact_usd=500000.0,
        regulated_high_stakes_task=False,
        dual_judge_required=False,
        dual_judge_verified=False,
        request_token_estimate=4200,
    )

    ok = ConfidenceTierModelCascadeGuard.evaluate_route(**base)
    assert ok.http_status == 200 and ok.action == "ROUTE_GOVERNED_FRUGAL_MODEL_CASCADE"

    f4_impact = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "business_impact_usd": 900000.0}
    )
    assert f4_impact.http_status == 202 and f4_impact.action == "ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION"

    f4_dual = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "dual_judge_required": True, "dual_judge_verified": False}
    )
    assert f4_dual.http_status == 202 and f4_dual.action == "ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION"

    f3_ptu = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "ptu_utilization_ratio": 92.0, "max_ptu_utilization_ratio": 85.0, "paygo_spillover_allowed": False}
    )
    assert f3_ptu.http_status == 429 and f3_ptu.action == "THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP"

    f3_budget = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "tenant_budget_exhausted": True}
    )
    assert f3_budget.http_status == 429 and f3_budget.action == "THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP"

    f2_schema = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "structured_schema_valid": False}
    )
    assert f2_schema.http_status == 422 and f2_schema.action == "REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE"

    f2_conf = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "router_calibrated_confidence": 0.70}
    )
    assert f2_conf.http_status == 422 and f2_conf.action == "REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE"

    f1 = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{**base, "model_deployment_approved": False}
    )
    assert f1.http_status == 403 and f1.action == "BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER"

    f1_precedence = ConfidenceTierModelCascadeGuard.evaluate_route(
        **{
            **base,
            "model_deployment_approved": False,
            "structured_schema_valid": False,
            "ptu_utilization_ratio": 99.0,
            "paygo_spillover_allowed": False,
            "business_impact_usd": 9999999.0,
        }
    )
    assert f1_precedence.http_status == 403 and f1_precedence.action == "BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER"

    try:
        ConfidenceTierModelCascadeGuard.evaluate_route(**{**base, "request_token_estimate": True})
        raise AssertionError("expected bool-as-int ValueError")
    except ValueError:
        pass

    try:
        ConfidenceTierModelCascadeGuard.evaluate_route(**{**base, "ptu_utilization_ratio": True})
        raise AssertionError("expected bool-as-float ValueError")
    except ValueError:
        pass

    try:
        ConfidenceTierModelCascadeGuard.evaluate_route(**{**base, "router_calibrated_confidence": float("nan")})
        raise AssertionError("expected NaN ValueError")
    except ValueError:
        pass

    try:
        ConfidenceTierModelCascadeGuard.evaluate_route(
            **{**base, "regulated_high_stakes_task": True, "dual_judge_required": False}
        )
        raise AssertionError("expected regulated_high_stakes_task invariant ValueError")
    except ValueError:
        pass

    try:
        ConfidenceTierModelCascadeGuard.evaluate_route(
            **{**base, "dual_judge_required": False, "dual_judge_verified": True}
        )
        raise AssertionError("expected dual judge invariant ValueError")
    except ValueError:
        pass

```

## 10）策略基线（JSON）

```json
{
  "policy_name": "confidence_tier_model_cascade_policy",
  "version": "2026-12-02",
  "mode": "enforced",
  "controls": {
    "f1": {
      "action": "BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER",
      "checks": [
        "model_deployment_approved",
        "data_residency_locked_with_cross_geo_spillover_requested"
      ]
    },
    "f2": {
      "action": "REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE",
      "checks": [
        "structured_schema_valid_on_fast_tier",
        "router_calibrated_confidence_gte_fast_tier_floor"
      ]
    },
    "f3": {
      "action": "THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP",
      "checks": [
        "ptu_utilization_ratio_lte_max_or_paygo_spillover_allowed",
        "tenant_budget_exhausted"
      ]
    },
    "f4": {
      "action": "ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION",
      "checks": [
        "business_impact_usd_lte_max_single_tier_impact_usd",
        "dual_judge_required_with_verified"
      ]
    },
    "f5": {
      "action": "ROUTE_GOVERNED_FRUGAL_MODEL_CASCADE"
    }
  },
  "supported_selected_tier": [
    "FAST_SLM_MINI_TIER",
    "FRONTIER_PTU_TIER",
    "FRONTIER_PAYGO_SPILLOVER"
  ]
}
```

## 11）可观测与审计联查（KQL）

```kql
let routing = ModelCascadeGuardDecisions
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, RequestId, SelectedTier, GuardAction, RouterCalibratedConfidence, PtuUtilizationRatio, TenantBudgetExhausted
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinSelectedTier = tostring(SelectedTier);
let runtime = ModelCascadeRuntimeMetrics
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, RequestId, SelectedTier, FrontierTokens, FastTierTokens, JsonSchemaFailureCount, DualVerificationPendingCount
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinSelectedTier = tostring(SelectedTier);
routing
| join kind=fullouter runtime on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinSelectedTier
| extend EffectiveTimeGenerated = coalesce(JoinTimeGenerated, JoinTimeGenerated1)
| extend EffectiveTenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend EffectiveRegion = coalesce(JoinRegion, JoinRegion1)
| extend EffectiveSelectedTier = coalesce(JoinSelectedTier, JoinSelectedTier1)
| extend UnifiedRequestId = coalesce(RequestId, RequestId1)
| extend UnifiedGuardAction = coalesce(GuardAction, "UNKNOWN")
| extend UnifiedRouterConfidence = todouble(coalesce(RouterCalibratedConfidence, real(null)))
| extend UnifiedPtuUtilizationRatio = todouble(coalesce(PtuUtilizationRatio, real(null)))
| extend UnifiedTenantBudgetExhausted = tobool(coalesce(TenantBudgetExhausted, bool(false)))
| extend UnifiedFrontierTokens = tolong(coalesce(FrontierTokens, long(0)))
| extend UnifiedFastTierTokens = tolong(coalesce(FastTierTokens, long(0)))
| extend UnifiedSchemaFailureCount = tolong(coalesce(JsonSchemaFailureCount, long(0)))
| extend UnifiedDualVerificationPendingCount = tolong(coalesce(DualVerificationPendingCount, long(0)))
| project-away JoinTimeGenerated, JoinTenantId, JoinRegion, JoinSelectedTier, JoinTimeGenerated1, JoinTenantId1, JoinRegion1, JoinSelectedTier1, TimeGenerated1, TenantId1, Region1, RequestId1, SelectedTier1
| summarize
    total_requests = count(),
    blocked_f1 = countif(UnifiedGuardAction == "BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER"),
    rejected_f2 = countif(UnifiedGuardAction == "REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE"),
    throttled_f3 = countif(UnifiedGuardAction == "THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP"),
    escalated_f4 = countif(UnifiedGuardAction == "ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION"),
    routed_f5 = countif(UnifiedGuardAction == "ROUTE_GOVERNED_FRUGAL_MODEL_CASCADE"),
    p95_router_confidence = percentile(UnifiedRouterConfidence, 95),
    p95_ptu_utilization = percentile(UnifiedPtuUtilizationRatio, 95),
    total_frontier_tokens = sum(UnifiedFrontierTokens),
    total_fast_tier_tokens = sum(UnifiedFastTierTokens),
    schema_failures = sum(UnifiedSchemaFailureCount),
    dual_verification_pending = sum(UnifiedDualVerificationPendingCount)
  by EffectiveTimeGenerated, EffectiveTenantId, EffectiveRegion, EffectiveSelectedTier
| extend f1_block_rate = blocked_f1 * 1.0 / max_of(total_requests, 1)
| extend f2_reject_rate = rejected_f2 * 1.0 / max_of(total_requests, 1)
| extend f3_throttle_rate = throttled_f3 * 1.0 / max_of(total_requests, 1)
| extend f4_escalation_rate = escalated_f4 * 1.0 / max_of(total_requests, 1)
| extend f5_route_rate = routed_f5 * 1.0 / max_of(total_requests, 1)
| order by EffectiveTimeGenerated desc
```

## 12）端到端架构图（Mermaid）

```mermaid
flowchart LR
    A["Enterprise Request Ingress<br/>45M+ monthly requests across 28 business lines"] --> B["Foundry Model Router<br/>Frugal tiering + confidence calibration"]
    B --> C["Fast SFT/Mini Tier<br/>Phi-4 or GPT-4.1-mini routine path"]
    C --> D["Schema + Confidence Gate<br/>JSON contract and threshold checks"]
    D --> E{"Escalation required?"}
    E -- "Yes" --> F["Frontier PTU Tier<br/>GPT-4.1 or o4-mini high-complexity reasoning"]
    E -- "No" --> G["Fast Tier Return<br/>Low latency structured output"]
    F --> H["Dual Verification Gate<br/>Regulated high-stakes decision review"]
    G --> I["APIM AI Gateway Audit Plane<br/>Cost, quality, policy telemetry"]
    H --> I
```

## 13）决策守卫链路图（Mermaid）

```mermaid
flowchart TD
    S["Start model routing request"] --> F1{"F1 Approved deployment and residency checks pass?"}
    F1 -- "No" --> B1["403<br/>BLOCK_UNAPPROVED_MODEL_TIER_OR_CROSS_GEO_DATA_RESIDENCY_SPILLOVER"]
    F1 -- "Yes" --> F2{"F2 Fast-tier schema and confidence checks pass?"}
    F2 -- "No" --> B2["422<br/>REJECT_FAST_TIER_SCHEMA_INVALID_OR_UNESCALATED_LOW_CONFIDENCE"]
    F2 -- "Yes" --> F3{"F3 PTU saturation and budget checks pass?"}
    F3 -- "No" --> B3["429<br/>THROTTLE_FRONTIER_PTU_SATURATION_OR_TENANT_TOKEN_BUDGET_CAP"]
    F3 -- "Yes" --> F4{"F4 Impact and dual-verification checks pass?"}
    F4 -- "No" --> B4["202<br/>ESCALATE_REGULATED_DECISION_FRONTIER_DUAL_VERIFICATION"]
    F4 -- "Yes" --> F5["200<br/>ROUTE_GOVERNED_FRUGAL_MODEL_CASCADE"]
```

## 14）周度治理闭环图（Mermaid）

```mermaid
flowchart LR
    A["Weekly routing governance review<br/>Platform, risk, and business owners"] --> B["Metric rollup<br/>Escalation rate, schema failure, PTU saturation, unit cost"]
    B --> C["Variance analysis<br/>By tenant, region, request class, selected tier"]
    C --> D["Policy tuning<br/>Confidence floor, spillover quota, verification thresholds"]
    D --> E["Replay drills<br/>Routine path, complex path, regulated path revalidation"]
    E --> F["Audit archive<br/>Decision evidence, approvals, and remediation actions"]
    F --> A
```

## 15）企业运营模型与治理职责

模型级联的运营核心是“谁对错误升级或漏升级负责”。平台团队负责路由策略、阈值管理和容量调度；业务团队负责任务分层标签和后果评估；风控与合规团队负责监管场景定义、双重验证标准和审计抽检。只有三方在统一指标体系下协作，才能避免“平台只降本、业务只求快、合规只加门槛”的目标冲突。

建议设置四组治理指标：稳定性（P95 时延、超时率、饱和率）、质量性（升级命中率、Schema 失败率、返工率）、经济性（单位请求成本、前沿层 token 占比）和合规性（双重验证完整率、跨地域外溢合规率）。四组指标必须联动评估，单看成本下降并不能证明策略有效。

在机制设计上，建议维护策略版本台账、决策证据台账、案例复盘台账。策略台账记录阈值调整依据与回滚条件；证据台账记录每次路由判定输入与动作；复盘台账记录误判根因、补救动作和防再发规则。三本台账联动后，可实现从业务异常快速追溯到模型级联决策链。

为提升执行一致性，建议建立“路由策略评审委员会”，按固定节奏审阅跨地域溢出申请、监管场景例外申请和阈值重大调整申请。委员会输出应结构化进入策略仓库，并与生产发布流程强绑定，避免关键策略被临时口头决策绕过。

在跨团队协作层面，建议将平台、业务、合规的职责进一步细化为“可交付工件”而非抽象角色：平台团队必须交付阈值变更回放报告与回滚预案，业务团队必须交付任务分层标签准确率评估，合规团队必须交付监管类请求抽样核验记录。只有当三类工件齐备且可追踪，路由策略才能在规模化迭代中保持稳定，不会因为单点经验变化而偏离初衷。

同时应建设“策略知识库”和“故障模式库”双库协同。策略知识库沉淀每一次阈值调整背景、收益与副作用；故障模式库沉淀典型漏升级、误升级、Schema 漂移、跨地域误外溢案例及修复脚本。双库协同可以显著缩短新团队接手时间，也能让季度审计从抽象讨论转为证据驱动，降低组织记忆断层带来的重复错误。

## 16）三年 TCO 台账与拐点解读

### 16.1 成本分解与验证总表

| Pattern | Platform / Runtime / Orchestration | Model / Token / Processing | Governance / Verification / Audit | Incident Rework / Ops Toil | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A: Foundry Router + Fast Tier + Frontier PTU Cascade | `$1.280M` | `$0.980M` | `$0.540M` | `$0.200M` | `$1.280M + $0.980M + $0.540M + $0.200M = $3.000M (1.00x)` |
| B: RouteLLM + AKS vLLM Multi-Pool | `$1.520M` | `$1.240M` | `$0.520M` | `$0.380M` | `$1.520M + $1.240M + $0.520M + $0.380M = $3.660M (1.22x)` |
| C: 100% Frontier Direct Routing | `$1.740M` | `$1.460M` | `$0.490M` | `$0.480M` | `$1.740M + $1.460M + $0.490M + $0.480M = $4.170M (1.39x)` |
| D: Static Regex Small-Model Routing Anti-Pattern | `$1.420M` | `$2.180M` | `$0.390M` | `$0.930M` | `$1.420M + $2.180M + $0.390M + $0.930M = $4.920M (1.64x)` |

### 16.2 规模拐点与选型解释

当月请求量跨过千万级，策略精度对总成本和总风险的影响将超过单模型价格差异。若升级规则过于保守，会把复杂请求误留在快速层并放大返工；若升级规则过于激进，则会把前沿层成本推高并拉长延迟。可持续路线是把阈值调优、容量治理和质量反馈做成闭环。

建议建立“升级收益曲线”：比较每 1% 升级率变化带来的成本增量与质量收益增量，寻找可接受拐点。并将监管类请求单独建模，不允许与常规请求共用同一收益曲线，以免高风险场景在平均指标下被掩盖。

从经营视角，建议同步跟踪“错误成本现金化”：把模型误判造成的人工返工、客户补偿、法务处理和延迟机会损失统一折算。许多组织只看 token 账单，忽略了错误后果成本，最终在财务上高估了低门槛路由方案的收益。

建议将 16.1 的四类成本按业务线、区域、请求类型做季度趋势拆分，观察“前沿成本”“返工成本”“审计成本”之间的联动关系。若出现“前沿成本下降但返工成本上升”的背离，通常说明升级阈值过于保守，需要立即回到第 8 节问答框架重新校准策略，以防质量债务跨季度累积。

进一步建议引入“策略健康度指数”：综合评估升级命中率稳定性、Schema 失败波动、监管双验完整率、单位成本波动和返工工时变化。该指数应按周计算、按月复盘、按季校准阈值边界。与单项指标相比，健康度指数更能反映系统整体状态，避免团队被局部优化误导。

在预算管理方面，可将前沿层成本拆分为“必要升级成本”和“策略误判成本”。必要升级成本来自真实高复杂请求，属于可接受投入；策略误判成本来自阈值配置不当、分类漂移或质量门禁缺失，属于应持续压降目标。将两者分离后，管理层可以更精准地判断投入产出，避免在错误成本未收敛时误判“降本已达成”。

最后，建议把成本治理与可靠性治理统一纳入同一个季度 OKR：不仅要求单位请求成本下降，也要求关键业务场景误判率和返工工时同步下降。若只追求账面成本下降，平台往往会通过压缩升级比例“短期好看、长期失血”；而将质量与成本绑定后，组织更容易形成可持续的 Frugal Routing 运营闭环。

这一点对长期平台治理尤为关键。

## 17）五步落地路线图

第一步，**请求分层建模**：定义常规与复杂请求边界和标签体系。  
第二步，**守卫策略落地**：接入 F1-F5 判定链并建立审计字段。  
第三步，**容量与预算治理**：设置 PTU 利用率阈值、spillover 配额和租户预算门禁。  
第四步，**监管决策双验**：固化高风险决策双重验证与人工仲裁流程。  
第五步，**持续优化闭环**：按周调参、按月复盘、按季演练和审计抽检。

## 18）Good fit / Not for / RAG readiness checklist

**Good fit（适配）**  
- 请求量大且任务复杂度分布明显；  
- 需要兼顾成本、时延、质量和合规；  
- 组织具备策略治理与可观测能力；  
- 可接受高风险决策的人机协同验证。

**Not for（暂不适配）**  
- 请求量小且复杂度单一；  
- 没有结构化输出契约或质量反馈体系；  
- 无法建立跨团队治理流程；  
- 对监管风险缺乏明确分级策略。

**RAG readiness（知识增强就绪度）**  
- 路由规则与阈值是否版本化；  
- 决策证据是否可检索与可复盘；  
- 失败样本是否可转化为回归集；  
- 合规审计问题是否可定位到具体路由批次。
