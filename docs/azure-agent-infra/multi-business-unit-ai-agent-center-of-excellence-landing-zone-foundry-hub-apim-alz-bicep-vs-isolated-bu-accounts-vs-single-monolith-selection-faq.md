# 多业务单元 AI Agent CoE 与 Landing Zone 平台选型 FAQ

## 1）执行摘要

本指南面向大型企业多业务单元智能体平台化场景：组织拥有 `14` 个自治业务单元，在 `6` 个 Azure 区域逐步接入 `120+` 个生产级智能体。核心目标不是单点上线某个模型服务，而是建立可复制、可审计、可分摊成本的 CoE 平台底座，确保各业务单元既能独立迭代，又不会出现跨单元数据串读、网关绕行、预算失控与治理口径分裂。

推荐 Pattern A：`Azure Landing Zones Hub-and-Spoke + Central APIM AI Gateway + Shared PTU Pool + Federated BU Foundry Projects + GitHub/Bicep Golden Templates`，三年 TCO 为 **`$0.820M + $0.690M + $0.420M + $0.170M = $2.100M (1.00x)`**。  
对照模式总成本分别为：Pattern B **`$2.583M (1.23x)`**，Pattern C **`$2.919M (1.39x)`**，Pattern D **`$3.486M (1.66x)`**。差异关键在于治理自动化与隔离边界是否前置，而非仅比较首年采购条目。

关键结论：多业务单元智能体平台若缺少中心网关、统一模板与分摊治理，最终会在合规审计、容量争抢、预算结算与事故追责阶段产生指数级摩擦。平台化成功的标志是“每次接入都更快、每次审计都更清晰、每次扩容都可解释”。

## 2）业务场景与问题边界

在多业务单元并行推进智能体项目时，常见断层集中在四个维度：  
- **治理断层**：不同业务单元各自采购、各自接网关、各自定义口径，导致集团层面无法统一风险视图；  
- **隔离断层**：网络、身份、数据、日志边界定义不一致，出现跨单元路径混用与权限膨胀；  
- **容量断层**：共享 PTU 池缺少配额规则与溢出机制，热点业务挤占其他业务的稳定容量；  
- **财务断层**：成本标签、归集规则与回收策略不统一，形成“技术能跑、账对不上”的长期隐患。

该类场景的核心矛盾是“自治速度”与“集中治理”的平衡。若平台过度集中，业务单元上线会被流程拖慢；若平台过度分散，集团层面会丧失安全、成本与审计控制。可行路径是“中心定义硬边界 + 单元在边界内自服务”，让标准化能力成为加速器而非阻力。

此外，外部用户可见的 Tier-1 智能体必须进入更严格审查链。企业不仅要回答“功能是否可用”，还要回答“是否经过架构与安全评审、是否可回溯、是否可在事故后追责复盘”。这要求平台把评审门禁编码进状态机，而不是依赖口头流程。

从运营角度，CoE 平台必须提供可持续的日常机制：统一模版升级节奏、统一策略漂移告警、统一跨域例外审批。若这些能力只在项目初期人工推动而没有系统化沉淀，业务规模一旦扩大，治理成本会迅速反超业务收益。

进一步看，平台治理应覆盖“请求进入、资源开通、策略执行、成本归集、异常回放”五段链路。每段链路都要有明确的输入输出契约与责任域边界，否则当出现跨区域容量拥塞或跨单元策略冲突时，团队只能通过临时会议协调，难以在业务时效内恢复稳定。建议在设计期就定义标准化异常分级，区分可自动修复问题与必须人工裁决问题，避免所有事件一律升级到同一审批队列。

在组织能力建设上，CoE 还应沉淀“模板产品经理 + 平台架构师 + FinOps 分析师 + 运营值班工程师”的协作机制。模板产品经理负责黄金模板演进优先级，平台架构师负责边界完整性，FinOps 分析师负责预算回收与偏差解释，运营值班工程师负责告警闭环与复盘证据归档。角色清晰后，平台决策可以从“个人经验驱动”转为“证据与机制驱动”。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：ALZ Hub-and-Spoke + 中央 APIM AI Gateway + 共享 PTU 池 + 联邦 BU Foundry 项目

该模式把“控制面统一”和“数据面隔离”同时落地：中心 Hub 承载网关、策略、模板、审计与容量协调；各业务单元在独立 Spoke 中按黄金模板创建项目、网络与发布流水线。其优势在于可复用、可治理、可结算，能够在规模增长时保持接入效率与风险稳定性。

### 3.2 Pattern B：每个业务单元独立订阅与独立供应商栈

该模式初期看似灵活，但长期会面临策略版本分叉、监控口径不一致、网络拓扑不可比与审计流程重复建设。随着业务数量增加，跨单元协同成本会持续上升，形成“局部最优、整体失衡”的典型结构。

### 3.3 Pattern C：单一共享 Foundry 工作区但缺少 BU 网络与 RBAC 隔离

该模式通过“一个平台覆盖全部需求”追求简化，但忽略隔离边界的必要性。随着业务并发增长，权限冲突、变更互扰、容量争抢与责任归属模糊会同步恶化，后续补救通常代价高昂。

### 3.4 Pattern D（反模式）：全业务单元绑定封闭单供应商专有 Agent PaaS

该模式将架构演进权与议价能力交给单一外部平台，短期上线快，长期容易出现迁移成本高、接口锁定深、治理可见性不足的问题。一旦企业需要跨区、跨法规或跨业务调整策略，平台弹性会明显受限。

## 4）端到端参考架构分层

建议采用六层解耦：
1. **接入与网关层**：统一经由中央 APIM AI Gateway，承载鉴权、配额、路由、策略与审计入口；
2. **平台控制层**：CoE 维护 ALZ、Bicep/AVM 黄金模板、策略基线与变更管控；
3. **容量协同层**：共享 PTU 池 + 单元配额 + 溢出预算门禁，保障公平性与弹性；
4. **单元执行层**：每个业务单元在独立 Spoke 中运行 Foundry 项目与业务流水线；
5. **治理与财务层**：成本标签、回收规则、策略命中、例外审批与责任归档统一沉淀；
6. **运营反馈层**：周度准入评审、月度容量再平衡、季度架构盘点与风险回放。

工程上建议统一 `request_id + bu_id + policy_version` 三元键，保障从接入申请到项目开通全链路可追溯。每条关键决策应记录“谁批准、何时批准、依据何策略、适用何期限”，避免后续出现历史不可重建问题。

建议将“模板合规信号”与“运行态容量信号”分离建模：前者决定是否允许准入，后者决定是否允许放量。这样可避免把合规问题伪装成容量问题，或把容量争抢误判为策略异常。

在网络设计上，应把私网互联、DNS 解析边界、私有终结点策略与跨区连通策略作为同一治理包发布。只有把这些基础能力模板化，业务单元才能真正实现自服务而不牺牲安全一致性。

建议将模板发布分为“实验版、候选版、稳定版”三轨：实验版用于验证新策略兼容性，候选版用于有限单元灰度，稳定版用于集团默认投放。三轨策略可以降低模板更新对全局交付的扰动，避免一次错误模板影响全部业务单元。每次版本提升都应附带回滚锚点与影响面评估，确保发生问题时能够在最短路径恢复。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: ALZ Hub-Spoke + Central Gateway + Shared PTU | Pattern B: Siloed Per-BU Subscriptions & Vendor Stacks | Pattern C: Single Monolith Workspace without BU Isolation | Pattern D: Closed Single-Vendor Agent PaaS Lock-In |
|---|---|---|---|---|
| 1) 隔离边界完整性 | 高 | 中 | 低 | 中低 |
| 2) 网关统一治理能力 | 高 | 中低 | 低 | 中 |
| 3) 模板合规可复制性 | 高 | 中 | 低 | 低 |
| 4) PTU 共享公平性 | 高 | 中低 | 低 | 中 |
| 5) 跨单元责任可追溯性 | 高 | 中 | 低 | 低 |
| 6) 外部 Tier-1 准入可审计性 | 高 | 中 | 低 | 低 |
| 7) 扩容与溢出控制能力 | 高 | 中 | 中低 | 低 |
| 8) 策略漂移可观测性 | 高 | 中 | 低 | 低 |
| 9) Day-2 运维负担 | `1.50 FTE` | `1.95 FTE` | `2.20 FTE` | `2.45 FTE` |
| 10) 治理冲突风险 | 低 | 中高 | 高 | 高 |
| 11) 预算错配风险 | 低 | 中高 | 高 | 极高 |
| 12) 3-Year TCO | `$0.820M + $0.690M + $0.420M + $0.170M = $2.100M (1.00x)` | `$1.000M + $0.860M + $0.413M + $0.310M = $2.583M (1.23x)` | `$0.770M + $1.130M + $0.399M + $0.620M = $2.919M (1.39x)` | `$0.640M + $1.350M + $0.316M + $1.180M = $3.486M (1.66x)` |

矩阵解读要点：Pattern A 的优势不在“最少流程”，而在“可预测的规模化效率”。当业务单元数量和区域数量持续增加时，统一控制面可显著降低冲突与返工成本，并把容量治理与财务治理联动到同一事实基线。

## 6）推荐结论与反模式警示

推荐结论：
- **结论一**：将中央网关作为强制入口，任何绕行路径均视为高风险并阻断；
- **结论二**：将黄金模板与成本标签作为准入前置条件，不允许“先上线后补治理”；
- **结论三**：将 PTU 配额与溢出预算门禁写入自动化策略，避免人工协调争抢；
- **结论四**：将外部 Tier-1 智能体纳入 ARB 安全签核，不允许口头豁免。

反模式警示：
- 多业务单元各自建设网关并混用身份路径；
- 用单一共享工作区承载全部单元生产流量；
- 成本标签缺失后再用人工表格补账；
- 将容量抢占问题留给人工沟通解决；
- 把外部高影响智能体发布当作普通变更处理。

补充建议：要把“例外流程”也产品化。没有可审计的例外机制，业务就会用临时通道绕过控制，最终削弱整个平台的可信边界。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

**Day 0（标准与边界定义）**：冻结 ALZ 基线、网关入口策略、模板版本、标签字典、准入 SLA。  
**Day 1（联邦自服务上线）**：上线申请门户、模板校验流水线、PTU 配额控制、溢出预算门禁。  
**Day 2（经营化运行）**：建立周度准入回放、月度容量重平衡、季度治理模型复盘与预算联动。

建议设置“平台演练日”：每周抽样若干单元请求，从申请到开通完整回放，验证每个动作是否有证据、有责任域、有版本锚点。若任一环节不可解释，应立即阻断后续放量。

在推广节奏上，建议先选择接入复杂度高、跨系统依赖多的两个业务单元做试点。通过高难度试点验证控制链稳定后，再复制到标准化程度更高的业务域，可降低后续迁移与改造风险。

## 8）架构师常见决策问答（Q1–Q6）

Q1：为什么必须强制经由中央网关？因为统一网关是策略一致性、审计一致性与容量一致性的唯一交汇点。  
Q2：为什么黄金模板要作为硬门禁？模板是跨单元复用质量的最小单元，不可退化为参考文档。  
Q3：为什么 PTU 配额要配置溢出预算？仅有配额会导致业务中断，只有配额加预算门禁才能平衡连续性与成本。  
Q4：为什么外部 Tier-1 智能体必须走 ARB？其风险影响面超出单个业务单元，必须在集团级审查。  
Q5：如何避免平台治理拖慢业务速度？通过模板化与自动化把“审批动作”转化为“机器可验证动作”。  
Q6：如何衡量 CoE 平台是否成功？看接入时长下降、策略违规下降、预算偏差下降、复盘效率提升是否同步成立。

建议把 Q1-Q6 映射到固定观测指标：Q1 对应网关覆盖率，Q2 对应模板合规通过率，Q3 对应配额冲突与溢出命中率，Q4 对应 ARB 排队与签核时效，Q5 对应申请到开通周期，Q6 对应年度治理成本曲线。统一映射后可避免“讨论很多、行动分散”。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class FederatedAgentCoeDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    bu_id: str


class FederatedAgentCoeLandingZoneGuard:
    MAX_BU_PTU_SHARE_PCT = 85.0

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
    def evaluate_request(
        cls,
        *,
        request_id: object,
        bu_id: object,
        routed_via_central_apim_gateway: object,
        cross_bu_data_access_detected: object,
        private_spoke_vnet_peered: object,
        avm_bicep_golden_template_verified: object,
        finops_cost_center_tags_complete: object,
        bu_ptu_utilization_pct: object,
        paygo_spillover_budget_exhausted: object,
        external_customer_facing_tier1: object,
        arb_security_signoff_required: object,
        arb_security_signoff_verified: object,
        monthly_provisioning_requests: object,
        provisioning_readiness_score: object,
    ) -> FederatedAgentCoeDecision:
        rid = cls._validate_non_empty_str(request_id, "request_id")
        bid = cls._validate_non_empty_str(bu_id, "bu_id")

        routed_gateway = cls._validate_bool(routed_via_central_apim_gateway, "routed_via_central_apim_gateway")
        cross_bu_access = cls._validate_bool(cross_bu_data_access_detected, "cross_bu_data_access_detected")
        vnet_peered = cls._validate_bool(private_spoke_vnet_peered, "private_spoke_vnet_peered")
        golden_template_ok = cls._validate_bool(avm_bicep_golden_template_verified, "avm_bicep_golden_template_verified")
        cost_tags_ok = cls._validate_bool(finops_cost_center_tags_complete, "finops_cost_center_tags_complete")
        spillover_exhausted = cls._validate_bool(paygo_spillover_budget_exhausted, "paygo_spillover_budget_exhausted")
        tier1_external = cls._validate_bool(external_customer_facing_tier1, "external_customer_facing_tier1")
        arb_required = cls._validate_bool(arb_security_signoff_required, "arb_security_signoff_required")
        arb_verified = cls._validate_bool(arb_security_signoff_verified, "arb_security_signoff_verified")

        ptu_utilization = cls._validate_float(bu_ptu_utilization_pct, "bu_ptu_utilization_pct", minimum=0.0, maximum=100.0)
        _ = cls._validate_int(monthly_provisioning_requests, "monthly_provisioning_requests", minimum=0, maximum=1000000)
        _ = cls._validate_float(provisioning_readiness_score, "provisioning_readiness_score", minimum=0.0, maximum=1.0)

        if arb_verified and (not arb_required):
            raise ValueError("arb_security_signoff_verified requires arb_security_signoff_required=True")
        if tier1_external and (not arb_required):
            raise ValueError("external_customer_facing_tier1 requires arb_security_signoff_required=True")

        # F1
        if (not routed_gateway) or cross_bu_access or (not vnet_peered):
            return FederatedAgentCoeDecision(
                http_status=403,
                action="BLOCK_BYPASSED_CENTRAL_AI_GATEWAY_OR_CROSS_BU_DATA_BLEED",
                reasons=("gateway_or_isolation_violation",),
                request_id=rid,
                bu_id=bid,
            )

        # F2
        if (not golden_template_ok) or (not cost_tags_ok):
            return FederatedAgentCoeDecision(
                http_status=422,
                action="REJECT_NON_COMPLIANT_GOLDEN_TEMPLATE_OR_MISSING_COST_TAGGING",
                reasons=("template_or_tagging_non_compliance",),
                request_id=rid,
                bu_id=bid,
            )

        # F3
        if (ptu_utilization > cls.MAX_BU_PTU_SHARE_PCT) or spillover_exhausted:
            return FederatedAgentCoeDecision(
                http_status=429,
                action="THROTTLE_BU_PTU_QUOTA_CEILING_EXCEEDED_SPILLOVER_GATE",
                reasons=("ptu_or_spillover_capacity_guard",),
                request_id=rid,
                bu_id=bid,
            )

        # F4
        if tier1_external and (not arb_verified):
            return FederatedAgentCoeDecision(
                http_status=202,
                action="ESCALATE_TIER1_EXTERNAL_AGENT_ARB_SECURITY_REVIEW",
                reasons=("arb_security_review_required",),
                request_id=rid,
                bu_id=bid,
            )

        # F5
        return FederatedAgentCoeDecision(
            http_status=200,
            action="PROVISION_GOVERNED_FEDERATED_BU_SPOKE_PROJECT",
            reasons=("all_controls_satisfied",),
            request_id=rid,
            bu_id=bid,
        )


if __name__ == "__main__":
    ok = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-200",
        bu_id="BU-01",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=62.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=120,
        provisioning_readiness_score=0.92,
    )
    assert ok.http_status == 200 and ok.action == "PROVISION_GOVERNED_FEDERATED_BU_SPOKE_PROJECT"

    f4 = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-202",
        bu_id="BU-02",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=64.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=True,
        arb_security_signoff_required=True,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=95,
        provisioning_readiness_score=0.88,
    )
    assert f4.http_status == 202 and f4.action == "ESCALATE_TIER1_EXTERNAL_AGENT_ARB_SECURITY_REVIEW"

    f3a = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-429A",
        bu_id="BU-03",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=91.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=410,
        provisioning_readiness_score=0.81,
    )
    assert f3a.http_status == 429

    f3b = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-429B",
        bu_id="BU-04",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=55.0,
        paygo_spillover_budget_exhausted=True,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=350,
        provisioning_readiness_score=0.86,
    )
    assert f3b.http_status == 429

    f2a = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-422A",
        bu_id="BU-05",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=False,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=52.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=140,
        provisioning_readiness_score=0.77,
    )
    assert f2a.http_status == 422

    f2b = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-422B",
        bu_id="BU-06",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=False,
        bu_ptu_utilization_pct=57.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=175,
        provisioning_readiness_score=0.79,
    )
    assert f2b.http_status == 422

    f1a = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-403A",
        bu_id="BU-07",
        routed_via_central_apim_gateway=False,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=42.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=130,
        provisioning_readiness_score=0.84,
    )
    assert f1a.http_status == 403

    f1b = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-403B",
        bu_id="BU-08",
        routed_via_central_apim_gateway=True,
        cross_bu_data_access_detected=True,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=True,
        finops_cost_center_tags_complete=True,
        bu_ptu_utilization_pct=48.0,
        paygo_spillover_budget_exhausted=False,
        external_customer_facing_tier1=False,
        arb_security_signoff_required=False,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=200,
        provisioning_readiness_score=0.83,
    )
    assert f1b.http_status == 403

    precedence = FederatedAgentCoeLandingZoneGuard.evaluate_request(
        request_id="REQ-PREC",
        bu_id="BU-09",
        routed_via_central_apim_gateway=False,
        cross_bu_data_access_detected=False,
        private_spoke_vnet_peered=True,
        avm_bicep_golden_template_verified=False,
        finops_cost_center_tags_complete=False,
        bu_ptu_utilization_pct=99.0,
        paygo_spillover_budget_exhausted=True,
        external_customer_facing_tier1=True,
        arb_security_signoff_required=True,
        arb_security_signoff_verified=False,
        monthly_provisioning_requests=900,
        provisioning_readiness_score=0.31,
    )
    assert precedence.http_status == 403

    try:
        FederatedAgentCoeLandingZoneGuard.evaluate_request(
            request_id="REQ-ERR-BOOL-INT",
            bu_id="BU-10",
            routed_via_central_apim_gateway=True,
            cross_bu_data_access_detected=False,
            private_spoke_vnet_peered=True,
            avm_bicep_golden_template_verified=True,
            finops_cost_center_tags_complete=True,
            bu_ptu_utilization_pct=60.0,
            paygo_spillover_budget_exhausted=False,
            external_customer_facing_tier1=False,
            arb_security_signoff_required=False,
            arb_security_signoff_verified=False,
            monthly_provisioning_requests=True,
            provisioning_readiness_score=0.93,
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        FederatedAgentCoeLandingZoneGuard.evaluate_request(
            request_id="REQ-ERR-BOOL-FLOAT",
            bu_id="BU-11",
            routed_via_central_apim_gateway=True,
            cross_bu_data_access_detected=False,
            private_spoke_vnet_peered=True,
            avm_bicep_golden_template_verified=True,
            finops_cost_center_tags_complete=True,
            bu_ptu_utilization_pct=True,
            paygo_spillover_budget_exhausted=False,
            external_customer_facing_tier1=False,
            arb_security_signoff_required=False,
            arb_security_signoff_verified=False,
            monthly_provisioning_requests=210,
            provisioning_readiness_score=0.90,
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        FederatedAgentCoeLandingZoneGuard.evaluate_request(
            request_id="REQ-ERR-NAN",
            bu_id="BU-12",
            routed_via_central_apim_gateway=True,
            cross_bu_data_access_detected=False,
            private_spoke_vnet_peered=True,
            avm_bicep_golden_template_verified=True,
            finops_cost_center_tags_complete=True,
            bu_ptu_utilization_pct=float('nan'),
            paygo_spillover_budget_exhausted=False,
            external_customer_facing_tier1=False,
            arb_security_signoff_required=False,
            arb_security_signoff_verified=False,
            monthly_provisioning_requests=220,
            provisioning_readiness_score=0.89,
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        FederatedAgentCoeLandingZoneGuard.evaluate_request(
            request_id="REQ-ERR-INVAR",
            bu_id="BU-13",
            routed_via_central_apim_gateway=True,
            cross_bu_data_access_detected=False,
            private_spoke_vnet_peered=True,
            avm_bicep_golden_template_verified=True,
            finops_cost_center_tags_complete=True,
            bu_ptu_utilization_pct=61.0,
            paygo_spillover_budget_exhausted=False,
            external_customer_facing_tier1=False,
            arb_security_signoff_required=False,
            arb_security_signoff_verified=True,
            monthly_provisioning_requests=230,
            provisioning_readiness_score=0.91,
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("FederatedAgentCoeLandingZoneGuard: all assertions passed.")
```

## 10）策略基线（JSON）

```json
{
  "policy_id": "federated-agent-coe-landing-zone-v1",
  "description": "Deterministic control chain for federated BU onboarding in a central CoE landing-zone model",
  "constants": {
    "MAX_BU_PTU_SHARE_PCT": 85.0,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "request_id": "string/non-empty",
    "bu_id": "string/non-empty",
    "routed_via_central_apim_gateway": "bool",
    "cross_bu_data_access_detected": "bool",
    "private_spoke_vnet_peered": "bool",
    "avm_bicep_golden_template_verified": "bool",
    "finops_cost_center_tags_complete": "bool",
    "bu_ptu_utilization_pct": "float/finite/0..100",
    "paygo_spillover_budget_exhausted": "bool",
    "external_customer_facing_tier1": "bool",
    "arb_security_signoff_required": "bool",
    "arb_security_signoff_verified": "bool",
    "monthly_provisioning_requests": "int/0..1000000",
    "provisioning_readiness_score": "float/finite/0..1"
  },
  "cross_field_invariants": [
    "arb_security_signoff_verified => arb_security_signoff_required",
    "external_customer_facing_tier1 => arb_security_signoff_required"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_BYPASSED_CENTRAL_AI_GATEWAY_OR_CROSS_BU_DATA_BLEED",
      "when": [
        "!routed_via_central_apim_gateway",
        "cross_bu_data_access_detected",
        "!private_spoke_vnet_peered"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_NON_COMPLIANT_GOLDEN_TEMPLATE_OR_MISSING_COST_TAGGING",
      "when": [
        "!avm_bicep_golden_template_verified",
        "!finops_cost_center_tags_complete"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_BU_PTU_QUOTA_CEILING_EXCEEDED_SPILLOVER_GATE",
      "when": [
        "bu_ptu_utilization_pct > MAX_BU_PTU_SHARE_PCT",
        "paygo_spillover_budget_exhausted"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_TIER1_EXTERNAL_AGENT_ARB_SECURITY_REVIEW",
      "when": [
        "external_customer_facing_tier1 && !arb_security_signoff_verified"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "PROVISION_GOVERNED_FEDERATED_BU_SPOKE_PROJECT",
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
let Gateway = AgentGatewayAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRequestId=tostring(RequestId_g), JoinBuId=tostring(BusinessUnitId_g),
          RoutedViaGateway=tobool(RoutedViaCentralApimGateway_b),
          CrossBuBleed=tobool(CrossBuDataAccessDetected_b),
          SpokePeered=tobool(PrivateSpokeVnetPeered_b),
          ExternalTier1=tobool(ExternalCustomerFacingTier1_b),
          ArbRequired=tobool(ArbSecuritySignoffRequired_b),
          ArbVerified=tobool(ArbSecuritySignoffVerified_b),
          PtuSharePct=todouble(BuPtuUtilizationPct_d),
          SpilloverBudgetExhausted=tobool(PaygoSpilloverBudgetExhausted_b),
          GoldenTemplateOk=tobool(AvmBicepGoldenTemplateVerified_b),
          CostTagsOk=tobool(FinopsCostCenterTagsComplete_b),
          ReadinessScore=todouble(ProvisioningReadinessScore_d);
let Provisioning = AgentProvisioningAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRequestId=tostring(RequestId_g), JoinBuId=tostring(BusinessUnitId_g),
          ProvisioningStatus=tostring(ProvisioningStatus_s),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d),
          MonthlyRequests=toint(MonthlyProvisioningRequests_d);
Gateway
| join kind=leftouter Provisioning on JoinRequestId, JoinBuId
| project-away JoinRequestId1, JoinBuId1
| extend ProvisioningStatus = coalesce(ProvisioningStatus, "MissingProvisioningRecord"),
         GuardAction = coalesce(GuardAction, "MissingGuardAction"),
         HttpStatus = coalesce(HttpStatus, -1),
         MonthlyRequests = coalesce(MonthlyRequests, 0)
| summarize
    Requests=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Provisioned200=countif(HttpStatus == 200),
    AvgPtuSharePct=avg(PtuSharePct),
    SpilloverHits=countif(SpilloverBudgetExhausted),
    CrossBuBleedHits=countif(CrossBuBleed)
  by JoinBuId
| order by Provisioned200 desc, Requests desc
```

## 12）端到端架构图（Mermaid）

```mermaid
flowchart TB
    A[BU Agent Request] --> B[Central APIM AI Gateway]
    B --> C[Hub Governance Plane]
    C --> D[Shared PTU Capacity Pool]
    C --> E[Federated BU Spoke Foundry Projects]
    E --> F[Private VNet + Policy Guardrails]
    F --> G[Telemetry + Chargeback + Audit Ledger]
    G --> H[Architecture Review Board Tier1 Review Queue]
```

## 13）决策守卫链路图（Mermaid）

```mermaid
flowchart LR
    F1[F1 403 Block Gateway Bypass or Cross-BU Bleed] --> F2[F2 422 Reject Non-Golden Template or Missing Cost Tags]
    F2 --> F3[F3 429 Throttle PTU Share or Spillover Budget Exhausted]
    F3 --> F4[F4 202 Escalate Tier1 External Agent ARB Review]
    F4 --> F5[F5 200 Provision Governed Federated BU Spoke Project]
```

## 14）周度治理闭环图（Mermaid）

```mermaid
flowchart LR
    W1[Monday: BU Onboarding Intake and Template Validation] --> W2[Tuesday: Gateway Routing and Network Isolation Review]
    W2 --> W3[Wednesday: PTU Share and Spillover Budget Calibration]
    W3 --> W4[Thursday: Chargeback Reconciliation and Policy Drift Check]
    W4 --> W5[Friday: ARB Tier1 Decision and Provisioning Release]
    W5 --> W6[Monthly: CoE Portfolio Rebalance and Capacity Planning]
```

## 15）企业运营模型与治理职责

建议建立“平台 CoE - 业务单元 - 安全治理 - 财务运营”四方共治模型：  
- **平台 CoE**：维护 Landing Zone、网关策略、模板版本、容量基线；  
- **业务单元团队**：提交需求、遵循模板、维护单元内业务逻辑与上线节奏；  
- **安全与架构治理团队**：负责 Tier-1 外部智能体审查、例外审批与风险回放；  
- **财务与 FinOps 团队**：负责配额成本归集、溢出预算、回收策略与偏差跟踪。

治理核心是把争议前置：每次开通都应绑定“模板版本、策略版本、网络边界、标签完整性、预算责任人、审批链证据”。没有这六类锚点的开通请求，不应进入生产路径。

建议引入 RACI 与时限机制：谁定义标准、谁执行、谁审核、谁最终裁决都应在流程中明确。并将逾期处理规则写入自动化，防止因责任不清导致请求长期积压。

为了避免平台治理“只管入口不管结果”，建议补充运行态经营指标：包括单元上线后七日稳定率、策略误拦截率、容量降级恢复时长、预算回收准确率、例外审批重复率。上述指标可与准入指标联动，形成“准入质量—运行质量—经营质量”三段式评估框架，确保平台不止上线快，还能长期稳。

## 16）三年 TCO 台账与拐点解读

### 16.1 三年 TCO 明细（与矩阵第 12 行一致）

| Pattern | Hub Gateway & Shared PTU Runtime | Platform CoE & Bicep Vending Ops | Chargeback FinOps & Policy Governance | Shadow-AI & Isolation Risk Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | `$0.820M` | `$0.690M` | `$0.420M` | `$0.170M` | **`$2.100M (1.00x)`** |
| Pattern B | `$1.000M` | `$0.860M` | `$0.413M` | `$0.310M` | **`$2.583M (1.23x)`** |
| Pattern C | `$0.770M` | `$1.130M` | `$0.399M` | `$0.620M` | **`$2.919M (1.39x)`** |
| Pattern D | `$0.640M` | `$1.350M` | `$0.316M` | `$1.180M` | **`$3.486M (1.66x)`** |

### 16.2 成本拐点与治理含义

成本拐点主要来自三类因素：  
1. **治理复用拐点**：统一模板和统一网关一旦稳定，新增业务单元的边际接入成本会显著下降；  
2. **容量冲突拐点**：缺少配额与溢出门禁时，局部峰值会放大为全局业务中断；  
3. **锁定风险拐点**：平台接口与策略无法演进时，迁移与重构成本会在第二年后快速升高。

Pattern A 的价值在于把“后置救火成本”转化为“前置工程控制成本”。从经营视角看，这种投入能稳定压低风险尾部方差，并使预算与技术路径持续对齐。

实际执行中常见一个隐性拐点：当业务单元数超过十个后，若仍采用人工追踪配额和手工对账，平台团队会被重复协调工作吞噬，导致真正的架构改进停滞。Pattern A 通过自动化配额与标签治理，把重复协调工作转化为机器可执行流程，从而释放架构团队产能投入到优化事项，例如模板抽象、跨区性能治理与风险前移设计。

## 17）五步落地路线图

1. **建立统一申请契约**：定义请求字段、责任边界、审批证据与 SLA。  
2. **固化黄金模板流水线**：模板校验、策略校验、标签校验必须自动化执行。  
3. **上线配额与溢出门禁**：共享 PTU 资源必须可观测、可节流、可追责。  
4. **接入 ARB Tier-1 审查链**：外部高影响智能体必须进入集团级审查状态机。  
5. **形成经营化复盘**：周看准入效率，月看容量与成本，季看风险与架构演进。

每一步都应设置可量化验收标准，例如：网关覆盖率必须持续高位；模板违规必须在上线前全部阻断；溢出预算耗尽必须自动降级并触发复核；Tier-1 请求未签核不得发布。

在推广批次安排上，建议按“高复杂、高敏感、高流量”优先级分层推进。先处理复杂度最高且收益最显著的业务单元，可快速暴露平台边界问题并完成修复，再把成熟能力向中低复杂度单元复制。该路径能同时提升平台可信度与组织采纳意愿，避免一次性大规模推广引发连锁摩擦。

## 18）Good fit / Not for / RAG readiness checklist

**Good fit**：
- 存在多个自治业务单元并行建设智能体；
- 需要集团级共享容量与单元级隔离并存；
- 需要把治理要求产品化为自动化门禁。

**Not for**：
- 仍处于单团队探索期且无跨单元协作需求；
- 缺少统一身份、网络与策略治理基础；
- 无法提供成本标签与预算归集能力。

**RAG readiness checklist**：
- 是否具备统一入口与统一策略版本锚点；
- 是否具备模板、标签、配额、审查的自动化门禁；
- 是否具备跨单元隔离与责任追溯能力；
- 是否具备容量冲突告警与溢出预算管控机制；
- 是否具备季度级架构复盘与治理改进闭环。

补充建议：在全量推广前，应先完成一轮跨区域演练，验证“接入可复制、隔离可证明、预算可回收、审计可重放”四项能力。只有在四项能力同时稳定后，平台扩张才具备持续性。

补充二：建议每季度开展一次“平台反事实演练”，选取已上线单元回放“若无中央网关、若无模板门禁、若无配额策略”三类场景的风险放大路径，用量化方式对比当前控制措施的真实收益。该演练能帮助管理层持续理解平台治理投入的经营价值，避免把关键控制误判为可删减成本项。
