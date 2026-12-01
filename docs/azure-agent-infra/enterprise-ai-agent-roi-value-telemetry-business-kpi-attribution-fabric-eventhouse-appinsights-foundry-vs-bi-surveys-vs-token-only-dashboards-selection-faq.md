# 企业级 AI Agent ROI 价值遥测与业务 KPI 归因选型 FAQ

## 1）执行摘要

本指南面向企业 AI Agent 价值证明场景：组织已在客服、研发、财务、供应链四条业务线上运行 `48` 个生产级智能体，覆盖 `42K` 员工与 `1.8M` 月度外部流程。核心目标不是展示“调用量”或“Token 消耗”，而是建立 CFO 可审计的结果归因体系，能够稳定回答三个问题：  
1) 工单分流是否真实发生且 7 天内未回流；  
2) 工程交付效率是否在可复现的对照组下持续改善；  
3) DSO 与关键周期时间是否在业务口径一致前提下形成可归因节省。

推荐 Pattern A：`Application Insights OTel Outcome Events + Microsoft Fabric Eventhouse / Power BI Holdout Cohort Attribution + Viva Insights Privacy-Aggregated Telemetry`，三年 TCO 为 **`$0.780M + $0.660M + $0.400M + $0.160M = $2.000M (1.00x)`**。  
对照组成本可按“平台订阅 + 分析运维 + 数据治理 + 风险准备金”拆解理解：Pattern B 合计 **`$2.480M (1.24x)`**，Pattern C 合计 **`$2.800M (1.40x)`**，Pattern D 合计 **`$3.360M (1.68x)`**。差异的核心不在单项采购价，而在长期口径治理、返工与审计重跑的尾部成本。

关键结论：ROI 平台必须先建立“隐私合规与结果真实性门禁”，再发布价值看板。若把调用规模、Token 数或提示词次数直接换算成人力节省，会在财务审计、工会评审与管理层决策中产生系统性偏差。

## 2）业务场景与问题边界

企业在智能体规模化后，价值证明通常出现四类断层：  
- **数据断层**：模型调用日志与业务结果日志分离，导致无法做闭环归因；  
- **口径断层**：不同部门对“分流成功”“效率提升”“节省金额”定义不一致；  
- **隐私断层**：过细粒度员工行为追踪触碰工会与隐私边界；  
- **治理断层**：看板变化快于审计流程，形成“数字很亮但不可复核”的报告风险。

在该场景中，平台必须同时满足两个方向：一是业务价值可追踪，二是个体隐私不可回推。尤其在欧盟工会场景，若无法保证聚合最小样本 `k >= 10`，即便指标“看起来有效”也不能用于管理考核或预算决策。

此外，价值归因必须反映“真实效果而非统计幻觉”。例如客服工单自动回复看似提升关闭率，但若 7 天内大量回开，应判定为无效分流；研发效率看似加快，但若返工与缺陷回流增加，也不能计入净收益。平台设计应把这些反向信号作为一等公民，而不是报表附注。

从组织协同视角看，ROI 平台不是单一技术系统，而是“指标治理操作系统”。若没有统一事件语义、统一审计主键、统一发布状态机，业务部门会继续以各自口径解释同一结论，最终导致预算讨论退化为“谁声音更大”。因此，项目立项阶段就应确定：哪些指标可用于经营决策、哪些指标只能用于工程观测、哪些指标仅可用于实验阶段，不得跨级引用。

从数据产品视角看，应把“可复核性”设计为首要特性。每个 KPI 都要可逆向追踪到原始事件与计算版本，能够回答“谁在何时以何规则算出这个数字”。当某个看板数字发生异常跳变，治理系统需要在分钟级定位是采集漂移、口径变更、实验样本污染，还是业务流程本身变化，而不是靠人工比对多个导出表格。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：AppInsights OTel 结果事件 + Fabric Eventhouse/Power BI 对照组归因 + Viva 隐私聚合遥测

该模式在统一数据平面中打通“智能体行为事件—业务结果事件—财务结果事件”。Application Insights 与 OpenTelemetry 提供标准化事件语义，Fabric Eventhouse 负责高吞吐聚合与时间序列对照，Power BI 负责可审计归因展示，Viva Insights 提供隐私聚合边界与组织级统计保护。其优势在于既能做高频运营看板，也能沉淀 CFO 级季度归因台账。

### 3.2 Pattern B：Amplitude / Mixpanel 商业分析 SaaS + 独立数仓同步

商业分析工具在产品分析体验与仪表板构建上成熟，适合前期快速启用。但当企业需要跨系统财务归因、复杂对照实验和隐私治理联动时，常出现额外同步链路、口径对齐与权限治理成本，长期上升为数据工程负担。

### 3.3 Pattern C：季度人工问卷 + 财务表格汇总

该模式实现门槛低，但时效与准确性不足。问卷主观偏差高，样本覆盖不稳定，且季度级回收速度无法支持运营调优。对 CFO 而言，这类结果更接近“感知报告”而非“可审计归因证据”。

### 3.4 Pattern D（反模式）：Token/调用量看板直接等价 FTE 节省

该反模式常见于扩张早期：把模型消耗指标直接映射业务价值，忽视业务结果验证与反向质量信号。短期看报表增长快，长期会导致预算错配、组织信任下降与价值投资决策偏差。

## 4）端到端参考架构分层

建议采用六层解耦：
1. **事件采集层**：智能体调用、工具执行、用户交互、流程节点事件统一采集；
2. **结果验证层**：工单回开、PR lead-time、DSO 与 cycle-time 结果事件标准化；
3. **归因计算层**：对照组、持有组、窗口期校准、方差评估与异常标注；
4. **隐私治理层**：最小样本阈值、匿名聚合、个人可识别内容屏蔽；
5. **发布控制层**：价值分卡发布门禁、审计签核、策略版本化；
6. **经营反馈层**：业务复盘、模型迭代、预算再分配与目标校准。

工程上应统一 `run_id + tenant_id + business_stream_id` 三元键，确保跨系统拼接一致。每个 KPI 需要绑定来源定义、计算窗口、对照组规则、排除规则和置信区间，避免指标在不同看板中语义漂移。

建议将“结果验证事件”与“行为事件”分别建模：行为事件反映系统做了什么，结果事件反映业务发生了什么，二者通过确定性关联键连接。这样既能支持实时运营告警，也能支撑月度财务审计。

在数据保留策略上，建议把明细事件、聚合事件、审计快照拆分到不同保留层级：明细事件用于短期排障与模型纠偏，聚合事件用于经营趋势洞察，审计快照用于季度与年度复核。三者共享统一主键，但保留时长、访问权限、脱敏强度不同，可显著降低合规冲突与存储浪费。

在多租户企业场景，建议按 `tenant_id + business_stream_id` 分区并引入热冷分层：热层承接近实时运营查询，冷层承接长周期归因回放。这样既保证运营时效，也避免审计查询挤占生产归因计算资源。对于跨区域组织，还应在区域内先完成匿名聚合再做跨区汇总，降低跨境数据争议。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: AppInsights + Fabric Eventhouse + Viva Privacy | Pattern B: Amplitude/Mixpanel + Warehouse Sync | Pattern C: Quarterly Survey + Spreadsheet Rollup | Pattern D: Token/Call Vanity Dashboard |
|---|---|---|---|---|
| 1) 业务结果可验证性 | 高 | 中高 | 中 | 低 |
| 2) 归因口径一致性 | 高 | 中 | 中低 | 低 |
| 3) 隐私聚合治理能力 | 高 | 中 | 中 | 低 |
| 4) CFO 审计可追溯性 | 高 | 中高 | 中低 | 低 |
| 5) 对照组实验可操作性 | 高 | 中 | 低 | 低 |
| 6) 反向质量信号纳入能力 | 高 | 中 | 低 | 低 |
| 7) 近实时运营洞察能力 | 高 | 中高 | 低 | 中 |
| 8) 跨部门口径对齐效率 | 高 | 中 | 低 | 低 |
| 9) Day-2 运维负担 | `1.45 FTE` | `1.80 FTE` | `2.10 FTE` | `2.30 FTE` |
| 10) 管理决策偏差风险 | 低 | 中 | 中高 | 高 |
| 11) 预算错配风险 | 低 | 中 | 中高 | 极高 |
| 12) 3-Year TCO | `$0.780M + $0.660M + $0.400M + $0.160M = $2.000M (1.00x)` | `$0.940M + $0.860M + $0.390M + $0.290M = $2.480M (1.24x)` | `$1.180M + $0.960M + $0.360M + $0.300M = $2.800M (1.40x)` | `$1.420M + $1.140M + $0.280M + $0.520M = $3.360M (1.68x)` |

矩阵解读要点：Pattern A 并非只追求最小投入，而是以“可验证价值 + 隐私合规 + 经营可解释”三者平衡实现最低风险总成本。Pattern B 在产品分析侧体验较好，但企业级归因与财务对齐成本偏高；Pattern C 与 D 的共同问题是无法稳定支撑预算决策与价值复盘。

## 6）推荐结论与反模式警示

推荐结论：
- **结论一**：将业务结果验证设为 ROI 发布前置门槛，禁止仅凭行为指标发布节省结论；
- **结论二**：将隐私聚合阈值与个体监控禁用策略写入系统动作链，不允许手工绕过；
- **结论三**：将方差审查与 CFO 签核纳入发布状态机，实现“可解释再发布”。

反模式警示：
- 以调用规模直接替代业务价值；
- 忽视 7 天回开导致虚高分流指标；
- 以个人粒度行为排名驱动管理决策；
- 无对照组口径直接宣布 ROI 收益；
- 先发布价值结论再补审计证据。

补充警示：不要把“观察到相关性”误当“证明了因果性”。例如工单下降可能同时受季节性、产品策略、渠道结构变化影响，若无对照组与排除规则，归因模型会系统性夸大智能体贡献。治理上应要求每次发布都附带“不可归因区间”与“置信约束说明”，明确哪些部分不能算作节省。

另一个高频风险是“指标漂移但阈值不更新”。当业务流程重构、组织职责调整或系统入口变更后，旧阈值可能不再有效。建议设立阈值评审节奏：月度校准运行阈值，季度校准经营阈值，年度校准治理边界阈值，并记录版本切换证据，避免历史数据与当前结论混用。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

**Day 0（定义与治理基线）**：统一 KPI 字典、结果验证规则、隐私阈值、对照组设计与审计字段。  
**Day 1（遥测与归因上线）**：打通 OTel 结果事件、Eventhouse 归因计算、Power BI 分卡草案与门禁策略。  
**Day 2（经营化运行）**：建立周度异常复盘、月度归因校准、季度 CFO 与工会联合审阅。

建议设置“价值回放演练日”：抽样检查指标从事件源到分卡发布的全链路，验证每个结论都可追溯到明确证据与规则版本。若任何环节无法解释，应阻断发布并进入修复流程。

Day 2 进入稳定运营后，建议建立“双速节奏”：运营团队按周追踪效率与体验信号，财务与合规按月审阅归因稳定性与例外处理质量。双速节奏可避免“为了追求周度波动而破坏季度可审计性”，也能避免“只做季度汇总导致运营修复滞后”。

## 8）架构师常见决策问答（Q1–Q6）

Q1：为何必须把业务结果验证放在前面？因为未验证结果只能证明“系统忙碌”，不能证明“业务获益”。  
Q2：为何 7 天回开率是分流有效性的关键？短周期回开可揭示伪关闭，避免把问题延迟误记为节省。  
Q3：为何必须禁止个体员工排名归因？该做法在多地合规中高风险，且会诱导行为扭曲，损害长期价值。  
Q4：为何 `k >= 10` 聚合阈值要硬门禁？它是防止个体可识别回推的核心保护，不应由报表层临时处理。  
Q5：何时触发 CFO 方差审查？当归因方差超过阈值或审计签核未完成时必须升级，不可发布。  
Q6：如何平衡速度与可信度？应联动优化时效、准确、隐私与解释性，避免“快但不可审计”。

建议把 Q1-Q6 对应到固定看板：Q1 对应结果验证通过率，Q2 对应 7 天回开率，Q3 对应个体监控违规拦截率，Q4 对应隐私聚合达标率，Q5 对应方差超阈与签核延迟，Q6 对应综合 ROI 可信度评分。统一口径后，业务、财务、合规、平台团队可在同一事实基线下协同优化。

为了避免“问答正确但执行偏差”，建议将 Q1-Q6 绑定到自动化审计工单：当任一指标连续超阈时自动触发整改任务并记录责任域。这样，FAQ 不只是培训材料，而是可执行的运营控制面。对管理层而言，看到的不再是静态解释文本，而是“问题—证据—动作—结果”的闭环链路。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class AgentBusinessOutcomeRoiDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    run_id: str
    tenant_id: str


class AgentBusinessOutcomeRoiAttributionGuard:
    MAX_REOPEN_RATE_PCT = 8.0
    MAX_INGESTION_LAG_MINUTES = 15
    MIN_PRIVACY_COHORT_SIZE = 10
    MAX_ATTRIBUTION_VARIANCE_PCT = 15.0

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
    def evaluate_run(
        cls,
        *,
        run_id: object,
        tenant_id: object,
        business_stream_id: object,
        contains_raw_prompt_pii: object,
        individual_employee_ranking_enabled: object,
        works_council_privacy_policy_attested: object,
        downstream_business_outcome_verified: object,
        seven_day_reopen_rate_pct: object,
        eventhouse_ingestion_lag_minutes: object,
        privacy_cohort_size: object,
        attribution_variance_pct: object,
        cfo_audit_signoff_required: object,
        cfo_audit_signoff_verified: object,
        value_confidence_score: object,
    ) -> AgentBusinessOutcomeRoiDecision:
        rid = cls._validate_non_empty_str(run_id, "run_id")
        tid = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(business_stream_id, "business_stream_id")

        has_raw_pii = cls._validate_bool(contains_raw_prompt_pii, "contains_raw_prompt_pii")
        ranking_enabled = cls._validate_bool(individual_employee_ranking_enabled, "individual_employee_ranking_enabled")
        privacy_attested = cls._validate_bool(works_council_privacy_policy_attested, "works_council_privacy_policy_attested")
        outcome_verified = cls._validate_bool(downstream_business_outcome_verified, "downstream_business_outcome_verified")
        cfo_required = cls._validate_bool(cfo_audit_signoff_required, "cfo_audit_signoff_required")
        cfo_verified = cls._validate_bool(cfo_audit_signoff_verified, "cfo_audit_signoff_verified")

        reopen_rate = cls._validate_float(seven_day_reopen_rate_pct, "seven_day_reopen_rate_pct", minimum=0.0, maximum=100.0)
        ingestion_lag = cls._validate_int(eventhouse_ingestion_lag_minutes, "eventhouse_ingestion_lag_minutes", minimum=0, maximum=100000)
        cohort_size = cls._validate_int(privacy_cohort_size, "privacy_cohort_size", minimum=0, maximum=1000000)
        variance_pct = cls._validate_float(attribution_variance_pct, "attribution_variance_pct", minimum=0.0, maximum=100.0)
        _ = cls._validate_float(value_confidence_score, "value_confidence_score", minimum=0.0, maximum=1.0)

        if cfo_verified and (not cfo_required):
            raise ValueError("cfo_audit_signoff_verified requires cfo_audit_signoff_required=True")
        if (variance_pct > cls.MAX_ATTRIBUTION_VARIANCE_PCT) and (not cfo_required):
            raise ValueError("attribution_variance_pct beyond threshold requires cfo_audit_signoff_required=True")

        # F1
        if has_raw_pii or ranking_enabled or (not privacy_attested):
            return AgentBusinessOutcomeRoiDecision(
                http_status=403,
                action="BLOCK_RAW_EMPLOYEE_CONTENT_TELEMETRY_OR_INDIVIDUAL_SURVEILLANCE_RANKING",
                reasons=("privacy_or_surveillance_violation",),
                run_id=rid,
                tenant_id=tid,
            )

        # F2
        if (not outcome_verified) or (reopen_rate > cls.MAX_REOPEN_RATE_PCT):
            return AgentBusinessOutcomeRoiDecision(
                http_status=422,
                action="REJECT_UNVERIFIED_TICKET_CLOSURE_OR_REOPENED_FALSE_DEFLECTION",
                reasons=("outcome_verification_or_reopen_violation",),
                run_id=rid,
                tenant_id=tid,
            )

        # F3
        if (ingestion_lag > cls.MAX_INGESTION_LAG_MINUTES) or (cohort_size < cls.MIN_PRIVACY_COHORT_SIZE):
            return AgentBusinessOutcomeRoiDecision(
                http_status=429,
                action="THROTTLE_EVENTHOUSE_INGESTION_LAG_OR_COHORT_SAMPLE_TOO_SMALL",
                reasons=("lag_or_privacy_cohort_violation",),
                run_id=rid,
                tenant_id=tid,
            )

        # F4
        if (variance_pct > cls.MAX_ATTRIBUTION_VARIANCE_PCT) or (cfo_required and (not cfo_verified)):
            return AgentBusinessOutcomeRoiDecision(
                http_status=202,
                action="ESCALATE_FINOPS_CFO_ATTRIBUTION_MODEL_VARIANCE_REVIEW",
                reasons=("attribution_variance_or_cfo_signoff_required",),
                run_id=rid,
                tenant_id=tid,
            )

        # F5
        return AgentBusinessOutcomeRoiDecision(
            http_status=200,
            action="PUBLISH_AUDITED_AGENT_ROI_ATTRIBUTION_SCORECARD",
            reasons=("all_controls_satisfied",),
            run_id=rid,
            tenant_id=tid,
        )


if __name__ == "__main__":
    base = dict(
        run_id="RUN-001",
        tenant_id="TENANT-A",
        business_stream_id="SERVICE",
        contains_raw_prompt_pii=False,
        individual_employee_ranking_enabled=False,
        works_council_privacy_policy_attested=True,
        downstream_business_outcome_verified=True,
        seven_day_reopen_rate_pct=3.0,
        eventhouse_ingestion_lag_minutes=6,
        privacy_cohort_size=48,
        attribution_variance_pct=7.5,
        cfo_audit_signoff_required=True,
        cfo_audit_signoff_verified=True,
        value_confidence_score=0.91,
    )

    ok = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(**base)
    assert ok.http_status == 200 and ok.action == "PUBLISH_AUDITED_AGENT_ROI_ATTRIBUTION_SCORECARD"

    f202_variance = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "attribution_variance_pct": 21.0}
    )
    assert f202_variance.http_status == 202

    f202_signoff = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "cfo_audit_signoff_verified": False}
    )
    assert f202_signoff.http_status == 202

    f429_lag = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "eventhouse_ingestion_lag_minutes": 30}
    )
    assert f429_lag.http_status == 429

    f429_cohort = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "privacy_cohort_size": 6}
    )
    assert f429_cohort.http_status == 429

    f422_unverified = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "downstream_business_outcome_verified": False}
    )
    assert f422_unverified.http_status == 422

    f422_reopen = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "seven_day_reopen_rate_pct": 11.0}
    )
    assert f422_reopen.http_status == 422

    f403_pii = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "contains_raw_prompt_pii": True}
    )
    assert f403_pii.http_status == 403

    f403_rank = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "individual_employee_ranking_enabled": True}
    )
    assert f403_rank.http_status == 403

    f403_policy = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "works_council_privacy_policy_attested": False}
    )
    assert f403_policy.http_status == 403

    precedence = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{
            **base,
            "contains_raw_prompt_pii": True,
            "downstream_business_outcome_verified": False,
            "eventhouse_ingestion_lag_minutes": 40,
            "attribution_variance_pct": 30.0,
        }
    )
    assert precedence.http_status == 403

    try:
        AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
            **{**base, "privacy_cohort_size": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
            **{**base, "seven_day_reopen_rate_pct": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
            **{**base, "value_confidence_score": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
            **{**base, "cfo_audit_signoff_required": False, "cfo_audit_signoff_verified": True}
        )
        raise AssertionError("Expected ValueError for signoff invariant")
    except ValueError:
        pass

    try:
        AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
            **{**base, "attribution_variance_pct": 20.0, "cfo_audit_signoff_required": False}
        )
        raise AssertionError("Expected ValueError for variance invariant")
    except ValueError:
        pass

    print("AgentBusinessOutcomeRoiAttributionGuard: all assertions passed.")
```

## 10）策略基线（JSON）

```json
{
  "policy_id": "agent-business-outcome-roi-attribution-v1",
  "description": "Deterministic policy for enterprise AI agent ROI attribution with privacy aggregation, verified business outcomes, and CFO-grade auditability.",
  "f1_block_conditions": {
    "action": "BLOCK_RAW_EMPLOYEE_CONTENT_TELEMETRY_OR_INDIVIDUAL_SURVEILLANCE_RANKING",
    "http_status": 403,
    "rules": [
      "contains_raw_prompt_pii == true",
      "individual_employee_ranking_enabled == true",
      "works_council_privacy_policy_attested == false"
    ]
  },
  "f2_reject_conditions": {
    "action": "REJECT_UNVERIFIED_TICKET_CLOSURE_OR_REOPENED_FALSE_DEFLECTION",
    "http_status": 422,
    "rules": [
      "downstream_business_outcome_verified == false",
      "seven_day_reopen_rate_pct > 8.0"
    ]
  },
  "f3_throttle_conditions": {
    "action": "THROTTLE_EVENTHOUSE_INGESTION_LAG_OR_COHORT_SAMPLE_TOO_SMALL",
    "http_status": 429,
    "rules": [
      "eventhouse_ingestion_lag_minutes > 15",
      "privacy_cohort_size < 10"
    ]
  },
  "f4_escalation_conditions": {
    "action": "ESCALATE_FINOPS_CFO_ATTRIBUTION_MODEL_VARIANCE_REVIEW",
    "http_status": 202,
    "rules": [
      "attribution_variance_pct > 15.0",
      "cfo_audit_signoff_required == true && cfo_audit_signoff_verified == false"
    ]
  },
  "f5_success_conditions": {
    "action": "PUBLISH_AUDITED_AGENT_ROI_ATTRIBUTION_SCORECARD",
    "http_status": 200,
    "rules": [
      "all_guard_conditions_pass"
    ]
  },
  "invariants": [
    "cfo_audit_signoff_verified implies cfo_audit_signoff_required",
    "attribution_variance_pct > 15.0 implies cfo_audit_signoff_required"
  ]
}
```

## 11）可观测与审计关联（KQL）

```kql
let RoiPolicyEvents =
    AgentRoiPolicyDecision_CL
    | where TimeGenerated > ago(7d)
    | extend JoinRunId = tostring(run_id_s), JoinTenantId = tostring(tenant_id_s)
    | project
        policy_ts = TimeGenerated,
        JoinRunId,
        JoinTenantId,
        policy_action = tostring(action_s),
        policy_http_status = toint(http_status_d),
        reopen_rate_pct = todouble(seven_day_reopen_rate_pct_d),
        attribution_variance_pct = todouble(attribution_variance_pct_d),
        outcome_verified = tobool(downstream_business_outcome_verified_b),
        privacy_attested = tobool(works_council_privacy_policy_attested_b);
let RoiTelemetrySignals =
    AgentRoiTelemetrySignal_CL
    | where TimeGenerated > ago(7d)
    | extend JoinRunId = tostring(run_id_s), JoinTenantId = tostring(tenant_id_s)
    | project
        telemetry_ts = TimeGenerated,
        JoinRunId,
        JoinTenantId,
        eventhouse_ingestion_lag_minutes = toint(eventhouse_ingestion_lag_minutes_d),
        privacy_cohort_size = toint(privacy_cohort_size_d),
        ranking_enabled = tobool(individual_employee_ranking_enabled_b),
        raw_prompt_pii = tobool(contains_raw_prompt_pii_b);
RoiPolicyEvents
| join kind=fullouter RoiTelemetrySignals on JoinRunId, JoinTenantId
| extend
    RunId = coalesce(JoinRunId, JoinRunId1),
    TenantId = coalesce(JoinTenantId, JoinTenantId1),
    Action = coalesce(policy_action, "NO_POLICY_ACTION"),
    HttpStatus = coalesce(policy_http_status, -1),
    ReopenRatePct = coalesce(reopen_rate_pct, -1.0),
    AttributionVariancePct = coalesce(attribution_variance_pct, -1.0),
    OutcomeVerified = coalesce(outcome_verified, false),
    PrivacyAttested = coalesce(privacy_attested, false),
    IngestionLagMinutes = coalesce(eventhouse_ingestion_lag_minutes, -1),
    PrivacyCohortSize = coalesce(privacy_cohort_size, -1),
    RankingEnabled = coalesce(ranking_enabled, false),
    RawPromptPii = coalesce(raw_prompt_pii, false)
| project
    Timestamp = coalesce(policy_ts, telemetry_ts),
    TenantId,
    RunId,
    Action,
    HttpStatus,
    ReopenRatePct,
    AttributionVariancePct,
    OutcomeVerified,
    PrivacyAttested,
    IngestionLagMinutes,
    PrivacyCohortSize,
    RankingEnabled,
    RawPromptPii
| project-away JoinRunId, JoinTenantId, JoinRunId1, JoinTenantId1
| order by Timestamp desc
```

## 12）端到端架构图（Mermaid）

```mermaid
flowchart LR
    A[Agent Runtime Events] --> B[Application Insights OpenTelemetry Collector]
    C[Business Outcome Events] --> B
    B --> D[Fabric Eventhouse Incremental Tables]
    D --> E[Holdout Cohort Attribution Engine]
    E --> F[AgentBusinessOutcomeRoiAttributionGuard]
    F --> G[Power BI CFO Scorecard]
    F --> H[Viva Insights Privacy Aggregation Gate]
    F --> I[FinOps and Audit Signoff Queue]
```

## 13）决策守卫链路图（Mermaid）

```mermaid
flowchart TD
    S[Start ROI Attribution Run] --> F1{F1 Privacy and Surveillance Gate}
    F1 -- hit --> B403[403 BLOCK_RAW_EMPLOYEE_CONTENT_TELEMETRY_OR_INDIVIDUAL_SURVEILLANCE_RANKING]
    F1 -- pass --> F2{F2 Outcome Verification and Reopen Gate}
    F2 -- fail --> B422[422 REJECT_UNVERIFIED_TICKET_CLOSURE_OR_REOPENED_FALSE_DEFLECTION]
    F2 -- pass --> F3{F3 Lag and Cohort Gate}
    F3 -- throttle --> B429[429 THROTTLE_EVENTHOUSE_INGESTION_LAG_OR_COHORT_SAMPLE_TOO_SMALL]
    F3 -- pass --> F4{F4 Variance and CFO Signoff Gate}
    F4 -- escalate --> B202[202 ESCALATE_FINOPS_CFO_ATTRIBUTION_MODEL_VARIANCE_REVIEW]
    F4 -- pass --> B200[200 PUBLISH_AUDITED_AGENT_ROI_ATTRIBUTION_SCORECARD]
```

## 14）周度治理闭环图（Mermaid）

```mermaid
flowchart LR
    M1[Monday: KPI Definition Drift Review] --> M2[Tuesday: Holdout Cohort Quality Check]
    M2 --> M3[Wednesday: Reopen and False Deflection Replay]
    M3 --> M4[Thursday: Privacy Aggregation and Works Council Review]
    M4 --> M5[Friday: CFO Variance Signoff and Scorecard Publish]
    M5 --> M6[Monthly: ROI Model Calibration and Budget Reallocation]
```

## 15）企业运营模型与治理职责

建议建立“业务-财务-合规-平台”四方共治模型：  
- **业务团队**：定义结果事件与可接受服务质量边界；  
- **财务团队**：定义归因口径、方差容忍度与预算映射规则；  
- **合规团队**：定义隐私阈值、聚合边界与员工保护规则；  
- **平台团队**：实现策略守卫、归因流水线与审计可回放能力。

治理重点是把争议前置：任何 ROI 结论都应附带“来源定义、样本范围、计算公式、排除规则、异常处理、责任人”六元信息。没有六元信息的指标，即使趋势向好也不得进入预算决策。

建议引入 RACI 责任映射并固化周会流程：数据问题谁修、口径冲突谁裁、发布阻断谁决策、例外批准谁承担。这样可避免“指标归平台、结果归业务、风险归合规、预算归财务”四方各自解释的治理真空。

建议再增加“争议仲裁时限”治理条款：当跨部门对同一指标解释不一致时，必须在约定时限内完成证据复核与结论归档，逾期则自动降级该指标在经营会议中的权重。通过制度化时限约束，可以减少长期悬而未决导致的决策延误。

## 16）三年 TCO 台账与拐点解读

### 16.1 三年 TCO 明细（与矩阵第 12 行一致）

| Pattern | Telemetry & Eventhouse Runtime | Attribution Data Engineering & BI Ops | Privacy Governance & CFO Audit | Misallocation & Rework Risk Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | `$0.780M` | `$0.660M` | `$0.400M` | `$0.160M` | **`$2.000M (1.00x)`** |
| Pattern B | `$0.940M` | `$0.860M` | `$0.390M` | `$0.290M` | **`$2.480M (1.24x)`** |
| Pattern C | `$1.180M` | `$0.960M` | `$0.360M` | `$0.300M` | **`$2.800M (1.40x)`** |
| Pattern D | `$1.420M` | `$1.140M` | `$0.280M` | `$0.520M` | **`$3.360M (1.68x)`** |

### 16.2 成本拐点与治理含义

成本拐点主要来自三类因素：  
1. **验证成本拐点**：当结果验证覆盖不足时，后续补录与追溯成本呈指数放大；  
2. **隐私成本拐点**：当聚合阈值控制不足时，组织会在审计期承担高额整改与停摆成本；  
3. **归因方差拐点**：当方差长期超阈而仍发布结果时，预算误配会在季度层面累积放大。

Pattern A 的价值在于把“后置争议成本”前移为“前置工程控制成本”，通过统一事件语义与守卫链降低尾部风险方差。对 CFO 而言，稳定、可解释、可回放的归因模型比短期高波动“漂亮数字”更具经营价值。

实践中还应关注“组织学习曲线拐点”：早期团队往往低估口径治理与审计联调工作量，导致第一年看似投入偏高。若架构选择正确，第二年开始会因复用统一口径、统一流水线、统一发布门禁而显著降低边际治理成本。TCO 评估应把这一学习曲线纳入，而不是只比较首年采购费用。

## 17）五步落地路线图

1. **统一事件与口径字典**：明确行为事件、结果事件与财务映射规则。  
2. **构建隐私与合规门禁**：固化聚合阈值、个体监控禁用、策略版本控制。  
3. **上线 F1-F5 守卫链**：先隐私、再真实性、再容量、再方差、最后发布。  
4. **建立对照组归因流水线**：沉淀实验设计、窗口期与异常回放机制。  
5. **形成经营闭环**：周复盘、月校准、季审计、预算联动再配置。

每一步都应设置可量化验收标准，例如：隐私门禁命中后必须 100% 阻断发布；结果验证失败事件必须在规定时限内进入复核队列；方差超阈事件必须在签核前禁止出现在 CFO 看板。

落地节奏上建议采用“单域试点—跨域复制—集团标准化”三阶段：先在一个业务流验证方法论，再扩展到高相似流程，最后沉淀成集团统一控制基线。该路径能在控制风险的同时形成可复制模板，降低后续扩展摩擦。

## 18）Good fit / Not for / RAG readiness checklist

**Good fit**：
- 已有多个生产智能体并进入预算与经营复盘阶段；
- 需要将技术指标转换为业务与财务可解释价值；
- 需要在隐私合规边界下运行跨部门价值归因体系。

**Not for**：
- 仅处于 PoC 阶段、无稳定业务结果数据；
- 无法提供结果验证事件与回开追踪能力；
- 希望直接用调用量替代价值结论的组织。

**RAG readiness checklist**：
- 是否具备标准化结果事件与对照组定义；
- 是否具备聚合阈值与个体监控禁用策略；
- 是否具备跨系统关联键与时序一致性策略；
- 是否具备方差审查与财务签核发布门禁；
- 是否具备季度级价值回放与预算校准机制。

补充建议：在全量推广前，应先选取 1-2 条业务流做灰度归因，验证“结果可回放、口径可复核、结论可解释”三项能力后再扩展。这样可以显著降低大规模上线时的组织摩擦与指标误读风险。

若企业已具备年度经营计划与季度预算滚动机制，可将 ROI 分卡直接嵌入预算复核流程：对“高可信收益”与“待验证收益”分别设定不同预算处理策略。这样可把技术价值评估转化为财务可执行动作，避免“看板很完整但预算不落地”的常见断层。
