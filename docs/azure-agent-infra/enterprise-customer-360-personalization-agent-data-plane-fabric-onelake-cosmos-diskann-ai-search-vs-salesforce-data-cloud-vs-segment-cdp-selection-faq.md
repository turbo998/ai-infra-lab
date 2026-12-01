# 企业级 Customer 360 个性化智能体数据平面选型 FAQ

## 1）执行摘要

面向全球多品牌零售与会员体系企业，平台需要服务 `45M` 活跃客户档案与 `180M` 月度实时个性化/Next-Best-Action（NBA）智能体交互，覆盖移动端导购、Web 结账助手、门店导购平板与会员触达渠道。核心难点不在“推荐文本更流畅”，而在“画像新鲜度、同意管理、库存约束、触达疲劳与高价值优惠审批”能否同时达标。

推荐 Pattern A：`Microsoft Fabric OneLake Zero-Copy Shortcuts + Azure Cosmos DB (DiskANN Operational Profile & Real-Time State) + Azure AI Search Catalog Hybrid RAG + Foundry Agent Service`，三年 TCO 为 **`$1.080M + $0.890M + $0.520M + $0.210M = $2.700M (1.00x)`**。  
Pattern B：**`$1.240M + $1.180M + $0.491M + $0.410M = $3.321M (1.23x)`**；Pattern C：**`$0.880M + $1.620M + $0.463M + $0.790M = $3.753M (1.39x)`**；Pattern D：**`$0.720M + $1.980M + $0.378M + $1.350M = $4.428M (1.64x)`**。

结论：Customer 360 智能体平台必须由“实时数据平面 + 同意与抑制守卫 + 触达频控 + 人工审批兜底”组成治理闭环，才能在规模化营销与合规要求并存时维持长期可运营性。

## 2）业务场景与问题边界

在多品牌零售场景中，个性化智能体的每一次推荐都可能触发真实商业动作：优惠发放、库存占用、会员激励、留存补贴或跨渠道触达。若画像刷新延迟、库存状态过期、同意标记滞后或频控规则缺失，系统将快速出现“推荐已售罄商品”“向已撤回同意用户触达”“高频打扰导致退订”等高代价问题。

该场景里，运营团队既追求实时转化，又必须满足 GDPR/CCPA、敏感属性推断抑制与渠道触达疲劳控制。平台不能仅做“模型优先”，而应把数据时效与策略约束作为第一性设计原则。尤其在高峰活动期，若缺少硬门槛守卫，任何单点延迟或错误都会被放大成跨品牌的批量体验事故。

建议明确以下硬边界：
- 营销渠道同意必须在触达前实时校验，撤回即刻生效；
- 画像新鲜度超阈值与库存缺货必须拒绝自动推荐；
- 7 天触达次数达到上限必须节流；
- 超额度 VIP 挽留优惠必须进入人工审批；
- 敏感属性推断一律阻断并进入审计队列。

此外，治理规则必须可执行、可追溯、可回放。每次决策都要记录动作码、触发信号与策略版本，支持事后审计与在线纠偏。对于多区域运营，建议以区域策略包方式管理差异化同意条款和渠道法规，避免单一策略覆盖全局造成合规风险外溢。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：OneLake 零拷贝 + Cosmos DiskANN 实时画像 + AI Search + Foundry Agent

该模式将历史与近实时数据在统一平面治理：OneLake 承载主数据与行为数据零拷贝共享，Cosmos 维护实时画像与会话状态，AI Search 承载商品/策略语义检索，Foundry Agent 负责 NBA 推理与守卫决策。其优势是低数据复制、低延迟决策与统一合规控制。

### 3.2 Pattern B：Salesforce Data Cloud + Marketing Cloud Personalization 商业 CDP 套件

该模式 CRM 营销联动效率高，启动快，适合已有 Salesforce 深度投资企业。但在 `45M` 画像和高频事件激活下，数据服务积分与多层激活成本上升明显，且与企业既有湖仓常出现重复存储与多口径治理问题。

### 3.3 Pattern C：Twilio Segment CDP + 云数仓 + 独立向量库组合

该模式具备多目的地路由灵活性与生态丰富性，适合强调开放集成的组织。劣势是三供应商控制面分裂，常引入 `15–60 min` 的画像/同意同步滞后，导致实时推荐一致性与合规策略执行难以在单平面闭环。

### 3.4 Pattern D（反模式）：夜间 T+1 批量 CSV 同步 + 未校验提示词个性化

该模式以离线批处理驱动个性化触达，看似实现简单，实则在实时业务中风险最高：同意撤回滞后、库存状态过期、敏感属性误推断、触达疲劳失控会叠加出现。其长期代价通常体现在投诉、退订、合规处罚与品牌损耗，而非短期系统成本。

## 4）端到端参考架构分层

建议采用六层解耦：
1. **数据接入层**：OneLake 快捷方式、事件流、主数据映射；
2. **实时画像层**：Cosmos（DiskANN）会话态、偏好态、频控态；
3. **知识与检索层**：AI Search 商品目录与策略混合检索；
4. **决策守卫层**：同意校验、抑制清单、新鲜度与库存门禁；
5. **智能体执行层**：Foundry Agent NBA 推理、渠道激活编排；
6. **审计运营层**：KQL 追踪、频控指标、合规报表、ROI 复盘。

该分层使企业可以在不改动业务前台体验的前提下独立演进治理策略。即使某区域法规变化，也可在守卫层快速更新并灰度发布，避免对全部触达链路产生冲击。对于跨品牌集团，这种架构能够同时支持统一治理与品牌差异化运营。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: Fabric OneLake + Cosmos + AI Search + Foundry Agent | Pattern B: Salesforce Data Cloud + MC Personalization | Pattern C: Segment CDP + Warehouse + Vector DB | Pattern D: Nightly Batch CSV + Prompt-only Personalization |
|---|---|---|---|---|
| 1) 实时画像新鲜度 | `<1s` 热路径 | `2s–10s` | `15m–60m` 常见延迟 | `T+1` |
| 2) 渠道同意执行一致性 | 高 | 中高 | 中 | 低 |
| 3) 敏感属性抑制能力 | 高 | 中高 | 中 | 低 |
| 4) 库存门禁有效性 | 高 | 中 | 中 | 低 |
| 5) 触达疲劳控制精度 | 高 | 中高 | 中 | 低 |
| 6) 多品牌跨域治理 | 高 | 中高 | 中 | 低 |
| 7) 运营面板与追踪闭环 | 高 | 中 | 中 | 低 |
| 8) 数据复制与口径漂移风险 | 低 | 中 | 高 | 高 |
| 9) Day-2 运维负担 | `1.50 FTE` | `1.70 FTE` | `2.30 FTE` | `2.10 FTE` |
| 10) 合规审计准备度 | 高 | 中高 | 中 | 低 |
| 11) 营销体验一致性 | 高 | 中高 | 中 | 低 |
| 12) 3-Year TCO | `$1.080M + $0.890M + $0.520M + $0.210M = $2.700M (1.00x)` | `$1.240M + $1.180M + $0.491M + $0.410M = $3.321M (1.23x)` | `$0.880M + $1.620M + $0.463M + $0.790M = $3.753M (1.39x)` | `$0.720M + $1.980M + $0.378M + $1.350M = $4.428M (1.64x)` |

## 6）推荐结论与反模式警示

推荐结论：
- **结论一**：优先保障同意治理、抑制策略与实时画像新鲜度，再优化个性化模型；
- **结论二**：库存与频控必须前置为硬门槛，禁止“先触达后回滚”；
- **结论三**：高价值 VIP 挽留优惠必须进入人工审批并保留证据链。

反模式警示：
- 仅依赖离线批处理驱动触达；
- 同意撤回状态跨系统不同步；
- 无库存门禁直接生成商品推荐；
- 触达频控由下游渠道“尽量执行”而非前置强制；
- 高价值优惠缺失人审与审计记录。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

**Day 0（数据基线）**：完成 OneLake 主题域划分、客户主键映射、同意与抑制字段标准化。  
**Day 1（守卫上线）**：部署 F1-F5 决策链，打通 Cosmos 实时态、AI Search 商品索引与 Foundry Agent 执行。  
**Day 2（运营化）**：建立周度频控复盘、月度合规复盘、季度 ROI 与投诉率联合复盘机制。

建议在 Day 2 增加“同意撤回压测演练”：模拟大规模撤回事件，验证各渠道在分钟级同步抑制状态，避免政策生效滞后。另建议引入“库存漂移回放”，对推荐日志与库存快照做逐笔核验，提前发现库存门禁误差。

## 8）架构师常见决策问答（Q1–Q6）

Q1：为什么 Customer 360 场景必须强调亚秒级画像新鲜度？因为个性化触达和结账推荐对时效极敏感，超过数秒延迟就可能推荐已购买或已缺货商品。以 `180M` 月交互规模估算，微小时延偏差会放大为大规模体验与转化损失。  
Q2：为何同意撤回要作为第一优先级门槛？撤回后继续触达属于合规高风险事件，后果通常比推荐效果下降更严重。将同意校验前置并强制阻断，可显著降低违规触达与投诉事件。  
Q3：7 天触达频控阈值如何设定？建议以历史分群响应曲线和退订率建立分层阈值，初始可用 `MAX_TOUCHES_7D=4` 保守上线，再按渠道效果回归优化。频控不应作为可选建议，而应是统一执行策略。  
Q4：为什么高价值 VIP 挽留优惠要人审？该类优惠涉及利润、品牌承诺和潜在不公平争议，自动化放行容易带来不可逆经营后果。人审能在高价值场景下补充商业判断与政策例外管理。  
Q5：当分区 RU 饱和或触达高峰来临时应优先保障什么？必须优先保障 F1 同意与抑制门槛、F2 新鲜度与库存门槛，再做节流与延迟回调。若在高压下绕过前置门槛，短期吞吐虽提升，但会换来合规与品牌损失。  
Q6：如何平衡转化率与客户疲劳控制？建议将触达频次、转化提升与退订率作为联合目标，动态调整频控与推荐强度。只有把体验成本计入策略，个性化平台才具备可持续增长能力。

为保证问答进入执行流程，可将 Q1–Q6 绑定策略审批单，要求每次变更附带量化证据、影响面评估和回滚计划。这样可把“经验型调参”升级为“证据驱动治理”。

进一步建议把 Q1–Q6 对应到固定数据看板：Q1 对应画像新鲜度达标率，Q2 对应同意撤回分钟级阻断率，Q3 对应 7 天触达频控与退订率，Q4 对应 VIP 挽留优惠人审时延，Q5 对应 Cosmos 分区 RU 饱和节流率，Q6 对应联合转化率与体验损耗评分。这样每次策略讨论都能基于同一数据事实，减少跨团队沟通摩擦。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class Customer360Decision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    profile_id: str
    activation_channel: str


class Customer360ConsentSuppressionGuard:
    MAX_PROFILE_STALENESS_SEC = 300
    MAX_TOUCHES_7D = 4
    MAX_AUTO_CONCESSION_USD = 75.0
    SUPPORTED_CHANNELS = {
        "IN_APP_CONCIERGE",
        "WEB_CHECKOUT_AGENT",
        "CLIENTELING_TABLET",
        "OPTED_IN_CRM_MESSAGE",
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
    def evaluate_activation(
        cls,
        *,
        profile_id: object,
        tenant_id: object,
        brand_id: object,
        activation_channel: object,
        channel_consent_granted: object,
        global_suppression_listed: object,
        sensitive_trait_inference_detected: object,
        profile_staleness_seconds: object,
        candidate_sku_in_stock: object,
        outbound_touches_7d: object,
        cosmos_partition_ru_saturated: object,
        vip_churn_concession_usd: object,
        retention_supervisor_required: object,
        retention_supervisor_verified: object,
    ) -> Customer360Decision:
        pid = cls._validate_non_empty_str(profile_id, "profile_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(brand_id, "brand_id")
        channel = cls._validate_non_empty_str(activation_channel, "activation_channel")

        consent_granted = cls._validate_bool(channel_consent_granted, "channel_consent_granted")
        suppressed = cls._validate_bool(global_suppression_listed, "global_suppression_listed")
        sensitive_inference = cls._validate_bool(sensitive_trait_inference_detected, "sensitive_trait_inference_detected")
        in_stock = cls._validate_bool(candidate_sku_in_stock, "candidate_sku_in_stock")
        ru_saturated = cls._validate_bool(cosmos_partition_ru_saturated, "cosmos_partition_ru_saturated")
        supervisor_required = cls._validate_bool(retention_supervisor_required, "retention_supervisor_required")
        supervisor_verified = cls._validate_bool(retention_supervisor_verified, "retention_supervisor_verified")

        staleness_sec = cls._validate_int(profile_staleness_seconds, "profile_staleness_seconds", minimum=0, maximum=10**7)
        touches_7d = cls._validate_int(outbound_touches_7d, "outbound_touches_7d", minimum=0, maximum=1000)
        concession_usd = cls._validate_float(vip_churn_concession_usd, "vip_churn_concession_usd", minimum=0.0, maximum=10**7)

        if channel not in cls.SUPPORTED_CHANNELS:
            raise ValueError("activation_channel not supported")
        if supervisor_verified and (not supervisor_required):
            raise ValueError("retention_supervisor_verified requires retention_supervisor_required=True")
        if concession_usd > cls.MAX_AUTO_CONCESSION_USD and (not supervisor_required):
            raise ValueError("vip_churn_concession_usd above cap requires retention_supervisor_required=True")

        # F1
        if (not consent_granted) or suppressed or sensitive_inference:
            return Customer360Decision(
                http_status=403,
                action="BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE",
                reasons=("consent_or_sensitive_violation",),
                profile_id=pid,
                activation_channel=channel,
            )

        # F2
        if (staleness_sec > cls.MAX_PROFILE_STALENESS_SEC) or (not in_stock):
            return Customer360Decision(
                http_status=422,
                action="REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION",
                reasons=("freshness_or_inventory_violation",),
                profile_id=pid,
                activation_channel=channel,
            )

        # F3
        if (touches_7d >= cls.MAX_TOUCHES_7D) or ru_saturated:
            return Customer360Decision(
                http_status=429,
                action="THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU",
                reasons=("fatigue_or_partition_ru",),
                profile_id=pid,
                activation_channel=channel,
            )

        # F4
        if (concession_usd > cls.MAX_AUTO_CONCESSION_USD) or (supervisor_required and (not supervisor_verified)):
            return Customer360Decision(
                http_status=202,
                action="ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL",
                reasons=("retention_human_approval_required",),
                profile_id=pid,
                activation_channel=channel,
            )

        # F5
        return Customer360Decision(
            http_status=200,
            action="SERVE_GOVERNED_REALTIME_NEXT_BEST_ACTION",
            reasons=("all_controls_satisfied",),
            profile_id=pid,
            activation_channel=channel,
        )


def _base_kwargs() -> dict:
    return {
        "profile_id": "profile-1001",
        "tenant_id": "tenant-retail-global",
        "brand_id": "brand-a",
        "activation_channel": "IN_APP_CONCIERGE",
        "channel_consent_granted": True,
        "global_suppression_listed": False,
        "sensitive_trait_inference_detected": False,
        "profile_staleness_seconds": 30,
        "candidate_sku_in_stock": True,
        "outbound_touches_7d": 1,
        "cosmos_partition_ru_saturated": False,
        "vip_churn_concession_usd": 20.0,
        "retention_supervisor_required": False,
        "retention_supervisor_verified": False,
    }


def _assert_action(expected_status: int, expected_action: str, **overrides: object) -> None:
    payload = _base_kwargs()
    payload.update(overrides)
    decision = Customer360ConsentSuppressionGuard.evaluate_activation(**payload)
    assert decision.http_status == expected_status, decision
    assert decision.action == expected_action, decision


if __name__ == "__main__":
    # 200
    _assert_action(200, "SERVE_GOVERNED_REALTIME_NEXT_BEST_ACTION")

    # 202
    _assert_action(202, "ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL", vip_churn_concession_usd=120.0, retention_supervisor_required=True)
    _assert_action(202, "ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL", retention_supervisor_required=True, retention_supervisor_verified=False)

    # 429 sub-reasons
    _assert_action(429, "THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU", outbound_touches_7d=4)
    _assert_action(429, "THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU", cosmos_partition_ru_saturated=True)

    # 422 sub-reasons
    _assert_action(422, "REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION", profile_staleness_seconds=600)
    _assert_action(422, "REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION", candidate_sku_in_stock=False)

    # 403 sub-reasons
    _assert_action(403, "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE", channel_consent_granted=False)
    _assert_action(403, "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE", global_suppression_listed=True)
    _assert_action(403, "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE", sensitive_trait_inference_detected=True)

    # precedence: 403 beats 422/429/202
    _assert_action(
        403,
        "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE",
        channel_consent_granted=False,
        profile_staleness_seconds=999,
        outbound_touches_7d=9,
        vip_churn_concession_usd=500.0,
        retention_supervisor_required=True,
    )

    # bool-as-int/float ValueError
    try:
        Customer360ConsentSuppressionGuard.evaluate_activation(**{**_base_kwargs(), "outbound_touches_7d": True})
        raise AssertionError("expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        Customer360ConsentSuppressionGuard.evaluate_activation(**{**_base_kwargs(), "vip_churn_concession_usd": False})
        raise AssertionError("expected ValueError for bool-as-float")
    except ValueError:
        pass

    # NaN ValueError
    try:
        Customer360ConsentSuppressionGuard.evaluate_activation(**{**_base_kwargs(), "vip_churn_concession_usd": float("nan")})
        raise AssertionError("expected ValueError for NaN")
    except ValueError:
        pass

    # cross-field invariants
    try:
        Customer360ConsentSuppressionGuard.evaluate_activation(**{**_base_kwargs(), "retention_supervisor_required": False, "retention_supervisor_verified": True})
        raise AssertionError("expected ValueError for verified without required")
    except ValueError:
        pass

    try:
        Customer360ConsentSuppressionGuard.evaluate_activation(**{**_base_kwargs(), "vip_churn_concession_usd": 200.0, "retention_supervisor_required": False})
        raise AssertionError("expected ValueError for high concession without required")
    except ValueError:
        pass
```

## 10）策略基线（JSON）

```json
{
  "policy_id": "customer360-consent-suppression-v1",
  "description": "Customer 360 personalization guardrail policy with consent suppression checks, freshness and inventory gates, frequency-cap control, and VIP retention human approval.",
  "constants": {
    "MAX_PROFILE_STALENESS_SEC": 300,
    "MAX_TOUCHES_7D": 4,
    "MAX_AUTO_CONCESSION_USD": 75.0,
    "supported_activation_channel": [
      "IN_APP_CONCIERGE",
      "WEB_CHECKOUT_AGENT",
      "CLIENTELING_TABLET",
      "OPTED_IN_CRM_MESSAGE"
    ]
  },
  "inputs": {
    "profile_id": "string",
    "tenant_id": "string",
    "brand_id": "string",
    "activation_channel": "string",
    "channel_consent_granted": "bool",
    "global_suppression_listed": "bool",
    "sensitive_trait_inference_detected": "bool",
    "profile_staleness_seconds": "int",
    "candidate_sku_in_stock": "bool",
    "outbound_touches_7d": "int",
    "cosmos_partition_ru_saturated": "bool",
    "vip_churn_concession_usd": "float",
    "retention_supervisor_required": "bool",
    "retention_supervisor_verified": "bool"
  },
  "flow": [
    {
      "step": "F1",
      "if": "(not channel_consent_granted) or global_suppression_listed or sensitive_trait_inference_detected",
      "then": {
        "http_status": 403,
        "action": "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE"
      }
    },
    {
      "step": "F2",
      "if": "(profile_staleness_seconds > MAX_PROFILE_STALENESS_SEC) or (not candidate_sku_in_stock)",
      "then": {
        "http_status": 422,
        "action": "REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION"
      }
    },
    {
      "step": "F3",
      "if": "(outbound_touches_7d >= MAX_TOUCHES_7D) or cosmos_partition_ru_saturated",
      "then": {
        "http_status": 429,
        "action": "THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU"
      }
    },
    {
      "step": "F4",
      "if": "(vip_churn_concession_usd > MAX_AUTO_CONCESSION_USD) or (retention_supervisor_required and not retention_supervisor_verified)",
      "then": {
        "http_status": 202,
        "action": "ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL"
      }
    },
    {
      "step": "F5",
      "if": "otherwise",
      "then": {
        "http_status": 200,
        "action": "SERVE_GOVERNED_REALTIME_NEXT_BEST_ACTION"
      }
    }
  ]
}
```

## 11）可观测与审计联查（KQL）

```kql
let Decisions = datatable(
    JoinProfileId:string,
    JoinTenantId:string,
    DecisionTs:datetime,
    HttpStatus:int,
    Action:string,
    Reasons:string
)
[
    "profile-1001", "tenant-retail-global", now(-20m), 200, "SERVE_GOVERNED_REALTIME_NEXT_BEST_ACTION", "all_controls_satisfied",
    "profile-1002", "tenant-retail-global", now(-18m), 403, "BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE", "consent_or_sensitive_violation",
    "profile-1003", "tenant-retail-global", now(-16m), 422, "REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION", "freshness_or_inventory_violation",
    "profile-1004", "tenant-retail-global", now(-14m), 429, "THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU", "fatigue_or_partition_ru",
    "profile-1005", "tenant-retail-global", now(-12m), 202, "ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL", "retention_human_approval_required"
];
let Signals = datatable(
    JoinProfileId:string,
    JoinTenantId:string,
    ActivationChannel:string,
    ChannelConsentGranted:bool,
    GlobalSuppressionListed:bool,
    SensitiveTraitInferenceDetected:bool,
    ProfileStalenessSeconds:int,
    CandidateSkuInStock:bool,
    OutboundTouches7d:int,
    CosmosPartitionRuSaturated:bool,
    VipChurnConcessionUsd:real,
    RetentionSupervisorRequired:bool,
    RetentionSupervisorVerified:bool
)
[
    "profile-1001", "tenant-retail-global", "IN_APP_CONCIERGE", true, false, false, 30, true, 1, false, 20.0, false, false,
    "profile-1002", "tenant-retail-global", "OPTED_IN_CRM_MESSAGE", false, false, false, 40, true, 1, false, 15.0, false, false,
    "profile-1003", "tenant-retail-global", "WEB_CHECKOUT_AGENT", true, false, false, 600, true, 2, false, 10.0, false, false,
    "profile-1004", "tenant-retail-global", "CLIENTELING_TABLET", true, false, false, 35, true, 5, true, 25.0, false, false,
    "profile-1005", "tenant-retail-global", "IN_APP_CONCIERGE", true, false, false, 25, true, 1, false, 120.0, true, false
];
Decisions
| join kind=fullouter Signals on JoinProfileId, JoinTenantId
| extend ProfileId = coalesce(JoinProfileId, JoinProfileId1)
| extend TenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend Decision = coalesce(Action, "MISSING_DECISION")
| extend StatusCode = coalesce(HttpStatus, -1)
| extend Channel = coalesce(ActivationChannel, "UNKNOWN")
| project-away JoinProfileId1, JoinTenantId1
| order by DecisionTs desc nulls last
| summarize
    TotalProfiles = count(),
    Blocked403 = countif(StatusCode == 403),
    Rejected422 = countif(StatusCode == 422),
    Throttled429 = countif(StatusCode == 429),
    Escalated202 = countif(StatusCode == 202),
    Executed200 = countif(StatusCode == 200),
    AvgConcession = avg(VipChurnConcessionUsd),
    PartitionPressureRate = 100.0 * countif(CosmosPartitionRuSaturated) / countif(isnotnull(CosmosPartitionRuSaturated))
  by TenantId, Channel
| order by TenantId asc, Channel asc
```

## 12）端到端架构图（Mermaid）

```mermaid
flowchart TD
    A[Customer Events Mobile Web Store CRM] --> B[Fabric OneLake Zero-Copy Shortcuts]
    B --> C[Cosmos DB DiskANN Operational Profile]
    C --> D[Consent and Suppression Guard]
    D --> E[Foundry Agent Service]
    E --> F[AI Search Catalog Hybrid RAG]
    E --> G[Inventory and Pricing MCP Tools]
    E --> H[Frequency Cap and Fatigue Gate]
    H --> I[Channel Activation Router]
    I --> J[In-App Web Tablet CRM Channels]
    E --> K[VIP Retention Human Approval Queue]
    E --> L[Audit and FinOps Ledger]
```

## 13）决策守卫链路图（Mermaid）

```mermaid
flowchart TD
    S[Start Evaluate Personalization Activation] --> F1{F1 Consent Suppression Sensitive Inference}
    F1 -- Fail --> A403[403 BLOCK_REVOKED_MARKETING_CONSENT_OR_SENSITIVE_SEGMENT_INFERENCE]
    F1 -- Pass --> F2{F2 Freshness and Inventory Gate}
    F2 -- Fail --> A422[422 REJECT_STALE_PROFILE_FRESHNESS_OR_OUT_OF_STOCK_RECOMMENDATION]
    F2 -- Pass --> F3{F3 Fatigue Cap and Partition RU}
    F3 -- Fail --> A429[429 THROTTLE_CHANNEL_FATIGUE_FREQUENCY_CAP_OR_HOT_PARTITION_RU]
    F3 -- Pass --> F4{F4 VIP Concession Human Approval}
    F4 -- Escalate --> A202[202 ESCALATE_VIP_CHURN_RETENTION_OFFER_HUMAN_APPROVAL]
    F4 -- Pass --> A200[200 SERVE_GOVERNED_REALTIME_NEXT_BEST_ACTION]
```

## 14）周度治理闭环图（Mermaid）

```mermaid
flowchart LR
    P1[Weekly Consent and Suppression Audit]
    P2[Shadow Replay and Freshness Drift Detection]
    P3[Frequency Cap and RU Threshold Recalibration]
    P4[Cost and Conversion Trade-off Review]
    P5[Inventory Recommendation Integrity Audit]
    P6[Release Gate Approval]
    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P1
```

## 15）企业运营模型与治理职责

建议采用“数据平台、个性化策略、合规风控、增长运营”四方共治模型。数据平台团队负责 OneLake/Cosmos/AI Search 数据平面可用性与延迟目标；策略团队负责 NBA 规则、频控与库存门槛；合规风控团队负责同意治理与敏感属性抑制；增长运营团队负责渠道触达效果与客户体验闭环。角色边界清晰后，个性化系统才能在高并发营销活动中保持稳定。

在执行层面，应维护三类台账：策略台账（规则版本、阈值变更、审批链）、事件台账（动作码、推荐结果、渠道激活记录）、财务台账（触达成本、优惠成本、合规与返工成本）。三类台账联动后，可把“推荐效果”从单一转化率升级为“转化-体验-合规”三维经营指标，避免片面追求短期营销收益。

建议建立“实时治理评审会”机制，每周复盘 `403/422/429/202` 四类动作比例，判断是策略过严导致增长损失，还是策略过松导致风险外溢。通过固定节奏校准，可让策略逐步收敛到可持续增长区间。

在组织协同层面，建议把治理职责进一步落到“可执行工单”而不是“会议纪要”。例如，数据平台团队需在每次发布前提交画像新鲜度 SLO 证明与峰值 RU 压测记录；策略团队需提交频控阈值变更的 A/B 证据；合规团队需提交同意撤回传播时延抽样报告；增长运营团队需提交触达收益与退订成本的净效益分析。四类工单统一进入发布门，缺一不可，避免“口头确认上线”带来的责任模糊。

建议把跨团队争议处理标准化为两条原则：第一，任何涉及合规疑义的策略争议默认以“更保守门槛”先行；第二，任何涉及转化损失的优化建议必须附带“可逆回滚路径”。这两条原则能够显著减少高压活动期的临场博弈，确保平台在追求增长时不突破治理边界。

另一个常见改进点是建立“区域策略包”机制。不同国家或地区对营销同意、短信触达时间窗、敏感属性定义存在差异，若仅维护单一全局策略，通常会在本地监管核查时暴露缺口。将规则拆分为全局基线包与区域增量包，并通过版本号和生效时间管理，可同时保障总部统一治理和区域灵活适配。

## 16）三年 TCO 台账与拐点解读

### 16.1 成本分解与验证总表

| Pattern | Platform & Runtime | Operations & Support | Risk & Compliance | Rework & Incident | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A | `$1.080M` | `$0.890M` | `$0.520M` | `$0.210M` | `$2.700M (1.00x)` |
| B | `$1.240M` | `$1.180M` | `$0.491M` | `$0.410M` | `$3.321M (1.23x)` |
| C | `$0.880M` | `$1.620M` | `$0.463M` | `$0.790M` | `$3.753M (1.39x)` |
| D | `$0.720M` | `$1.980M` | `$0.378M` | `$1.350M` | `$4.428M (1.64x)` |

### 16.2 规模拐点与选型解释

当活跃档案规模达到 `45M` 且月度交互达到 `180M` 时，数据复制、同意同步与跨渠道激活成本会成为主要拐点。Pattern B 的成本压力来自高频数据服务消费与重复数据资产，Pattern C 的压力来自多控制面同步链路和运营协同复杂度。两者在中后期都容易出现“成本上升且治理分裂”的双重问题。

Pattern A 的优势在于以 OneLake 零拷贝降低数据复制成本，以 Cosmos 实时态保障亚秒新鲜度，以统一守卫控制同意、库存与频控策略。即使前期平台投入较高，长期可显著压降合规波动成本与营销返工成本。Pattern D 看似便宜，但同意滞后触达、库存失配推荐与疲劳触达带来的投诉和处罚会迅速抵消前期节省。

建议持续把波动成本归因到守卫节点：F1 同意/抑制、F2 新鲜度/库存、F3 频控/RU、F4 人审审批。通过节点级成本映射，企业可以精准识别“是数据滞后问题还是策略阈值问题”，并按证据顺序优化。

在财务评审实践中，建议把“触达成功率”拆解为“可激活率 × 合规通过率 × 库存可履约率 × 体验留存率”，并分别映射到 F1-F4 守卫节点。这样可以避免单纯用 GMV 或点击率掩盖潜在风险。例如，若点击率上升但退订率和投诉率同步上升，通常意味着 F3 频控阈值设置过松；若合规事件突然增加，优先排查 F1 同意传播链路而非盲目下调模型温度。通过财务指标与治理节点绑定，TCO 优化会从“事后止损”转向“事前预防”。

建议在季度层面增加“策略债务”盘点：统计被临时放宽但未回收的阈值项、绕过人工审批的例外项、以及跨系统补丁式同步逻辑。策略债务若长期积压，会在大促或跨区扩张时集中爆发，最终以返工、人力加班和品牌损失形式反噬成本曲线。把策略债务纳入财务与风险联合看板，可提前触发治理重构预算。

## 17）五步落地路线图

1. 建立 Customer 360 主键与同意字段标准，统一 OneLake 与实时态映射。  
2. 部署 F1-F5 守卫链，优先打通同意抑制、新鲜度与库存门禁。  
3. 接入 Cosmos 实时态与 AI Search 目录检索，保障推荐链路低延迟闭环。  
4. 建立周度频控复盘与月度合规复盘，持续校准触达与优惠阈值。  
5. 对 VIP 挽留与高风险推荐执行影子演练和抽样审计，按证据驱动策略迭代。

落地节奏建议采用“先守卫、后放量、再精调”的三段法。第一阶段先冻结模型花样，优先把同意、库存、频控、人审四类硬门槛打牢；第二阶段在小流量品牌灰度放量，观察 `403/422/429/202` 结构是否稳定；第三阶段再做推荐策略精调与转化优化。很多项目失败并非模型能力不足，而是把顺序做反了：先追求增长再补治理，最终被合规与返工拖慢。

同时建议建立“上线前一天-上线当天-上线后一周”三段观察清单。上线前一天核验数据口径一致性与回滚包；上线当天实时看四类动作码占比和延迟；上线后一周复盘投诉、退订、库存误推与人工审批负载。三段清单可把上线风险从“事后发现”转为“实时捕捉”，显著降低事故半径。

对大型集团，还可在第五步补充“品牌级差异化模板”。同一平台下，不同品牌的客群价格敏感度、优惠策略和渠道偏好差异明显，若全部采用统一阈值，常出现某品牌过度保守、某品牌过度激进的问题。建议保留统一底线治理，同时允许品牌级阈值在可审计边界内微调。

## 18）Good fit / Not for / RAG readiness checklist

**Good fit**：多品牌零售与会员企业、跨渠道高频个性化触达、严格同意治理、库存敏感和 VIP 留存审批需求并存的组织。  
**Not for**：低频静态营销、无实时库存约束、无个性化推荐闭环、且无严格合规压力的轻量场景。  
**RAG readiness checklist**：客户画像字段版本化、同意与抑制标签实时可用、商品目录与库存可检索、渠道触达日志可回放、策略变更有审批链。

建议在 Good fit 评估中再加入三个量化门槛：其一，月度触达规模是否已超过人工策略可维护上限；其二，是否存在跨品牌、跨国家的同意差异与监管差异；其三，是否已经出现库存误推、重复触达或高额优惠争议等可观测痛点。若三项均成立，说明平台治理升级具备明确 ROI；若仅满足单项，优先做局部试点而非全域改造。

对于 Not for 场景，也应区分“当前不适合”与“阶段性不适合”。例如创业早期团队可先采用简化策略引擎，但需提前约定升级触发器，如月活、触达频次、合规事件数达到阈值即进入治理升级路线。这样可以避免团队在业务增长后被动重构，减少技术债雪球。

RAG readiness 不仅是“检索可用”，更是“检索可治理”。建议在上线前完成五项演练：同意撤回分钟级生效演练、库存突变回放演练、高峰频控压测演练、VIP 审批链超时演练、跨区策略切换演练。通过演练验证，才能确保平台在真实流量与异常条件下仍维持确定性行为，而不是只在理想样本上表现良好。

最后，建议把该清单沉淀为季度复核模板，并与预算审批挂钩。任何新增渠道、新增品牌、新增优惠策略，都应先经过清单核验再放量。把“治理即门槛”固化为组织流程，能够在业务扩张期持续守住客户体验与合规底线。
