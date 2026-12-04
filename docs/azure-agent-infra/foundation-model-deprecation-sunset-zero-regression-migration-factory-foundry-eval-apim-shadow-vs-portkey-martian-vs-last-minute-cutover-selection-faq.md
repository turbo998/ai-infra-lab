# 基座模型退役与零回归迁移工厂选型 FAQ（Azure AI Foundry / APIM Shadow / PTU Swap）

## 1）执行摘要

当企业把生成式能力从“实验功能”升级为“生产基础设施”后，基座模型的版本退役不再是一次普通升级，而是持续发生的经营性风险事件。典型大型组织会同时运营 `340` 个生产级智能体与 LLM 微服务，覆盖 `28` 个业务单元，日均处理约 `1.8B` tokens，并维护 `92` 套 `PTU` 或 PAYG 部署。模型快照在 `6–9` 个月窗口内滚动退役时，平台若缺乏统一迁移机制，就会在退役日面临 `404/410` 不可用、工具调用结构漂移、以及“请求成功但语义偏移”的隐性事故。

推荐路线是 Pattern A：构建“迁移工厂”而非“临时切换脚本”。具体做法是以 `Azure AI Foundry` 维护模型生命周期注册表与黄金数据集评测流水线，以 `APIM` 承接 Shadow 镜像流量与加权灰度切换，以确定性 JSON/Tool-Call 结构守卫限制输出契约偏差，以 `PTU` 预留互换编排降低容量切换抖动，并用 `OpenTelemetry` 统一评测、延迟、漂移与成本信号。该路径把升级动作前移到可重复验证阶段，而不是把风险后移到退役当天。

与 `Portkey`、`Martian` 这类第三方网关相比，企业自控迁移工厂在契约可证明性、跨团队协作透明度和审计复盘深度上更强；与分散团队手工迁移相比，能够减少重复回归、临时补丁和跨系统误配；与无固定版本别名自动升级的反模式相比，可显著降低“无感退化”对关键业务流程的冲击。

## 2）业务场景与边界定义

该场景的核心问题不是“能否调用新模型”，而是“能否在业务无感的前提下完成模型代际迁移并维持契约稳定”。在多业务单元环境下，不同智能体对结构化输出、函数调用参数、工具重试语义、超时阈值和成本上限的依赖差异很大。任何一个环节缺少统一策略，都会导致“局部成功、全局失稳”的升级结果。

必须明确的边界条件包括：  
1. 结构边界：目标模型输出必须满足既定 JSON schema 与 tool-call 参数契约；  
2. 质量边界：黄金数据集准确率变化需控制在 `<= 0.5%` 绝对差内；  
3. 时延边界：`APIM` Shadow 路径 `P99` 回归不得超过 `+8%`；  
4. 容量边界：并发 `PTU` 切换波次需受控，避免跨业务单元级联抖动；  
5. 风险边界：临近退役窗口或一级监管工作负载必须进入 CAB 审批通道。  

此外，迁移工厂需要把“显性失败”与“隐性漂移”同时纳入闭环。显性失败通常表现为调用报错、契约不匹配、重试超限；隐性漂移通常表现为语义偏差、事实覆盖不全、工具选择路径改变但不触发错误码。只有同时监控两类信号，才能实现真正的零回归目标。

## 3）四类企业实现模式

### 3.1 Pattern A（推荐）：Azure AI Foundry 生命周期注册 + APIM Shadow 灰度 + 确定性契约守卫 + PTU 互换编排 + OpenTelemetry 漂移闸门

Pattern A 以“统一工厂”组织迁移全过程：在 `Azure AI Foundry` 维护模型版本、提示词工件、工具契约、黄金数据集与评测基线；在 `APIM` 上配置 Shadow 镜像与加权灰度，把同一输入并行投递到候选模型；在策略守卫中执行结构、质量、时延、容量和审批条件判定；最后通过 `PTU` 预留互换与自动回滚策略实现低风险切换。

该模式的关键价值是把迁移过程拆成可度量阶段：候选模型准入、离线评测达标、Shadow 行为对齐、灰度分流稳定、全量切换验收。每个阶段都有明确退出条件与责任归属，因此当某个阶段失败时，团队能够迅速定位并回滚，而不是在生产路径里“边跑边猜”。

在组织层面，Pattern A 还能统一业务、平台、质量与安全团队语言。业务团队关心准确率与响应体验，平台团队关心吞吐与成本，质量团队关心回归覆盖，安全团队关心审计与审批。迁移工厂把这些指标映射到同一套发布闸门，使跨团队决策从主观争论转向客观证据。

### 3.2 Pattern B：第三方路由与提示网关 SaaS（Portkey / Martian）

Pattern B 的优势是接入快、路由策略丰富、可快速实现多模型编排，对于初期试错阶段很有吸引力。通过统一网关可以较快接入多供应商模型，降低短期工程整合成本。

限制在于深度治理可见性与证据可迁移性。若企业需要对每个模型切换动作提供完整审计链，或需要把评测逻辑与内部 CAB 审批深度绑定，外部网关通常仍需叠加大量企业侧补充控制。随着规模扩大，策略分散与成本累积会逐步显现。

在退役窗口紧张时，第三方网关若无法与企业内部容量编排与回滚机制紧耦合，可能出现“路由已切、容量未备、评测未闭环”的错位风险，最终把发布复杂度从一个系统迁移到多个系统。

### 3.3 Pattern C：分散团队手工调参与电子表格跟踪切换

Pattern C 在小规模场景可短期维持，但在数百工作负载并发迁移时，人工维护极易出现版本错配、评测漏项和切换时序冲突。不同团队采用不同模板、不同口径、不同验收阈值，会导致全局状态无法实时对齐。

该模式最常见的问题是“文档显示完成，生产仍在漂移”。因为手工流程缺少自动化契约校验和统一遥测绑定，团队只能通过后验投诉或业务异常反向发现问题，修复成本显著高于前置预防。

当退役日期临近时，Pattern C 往往进入应急补丁模式：临时改提示词、临时禁用工具、临时放宽阈值。短期看似可过关，长期却会沉淀大量技术债，增加下一轮迁移难度。

### 3.4 Pattern D（反模式）：生产使用未固定版本别名自动升级，或退役日盲切模型字符串

Pattern D 的共同特征是把不确定性集中到最后时刻。无固定版本别名自动升级会引入不可预测行为变化，盲切模型字符串则跳过评测与 Shadow 验证。两者都可能造成“接口可用但业务错误”或“关键流程无声退化”。

该反模式还会弱化责任链：当出现偏差时，团队无法清晰回答“哪个版本、何时切换、为何放行、证据何在”。这不仅影响故障恢复效率，也会给监管、审计与客户信任带来持续压力。

## 4）参考架构分层

建议采用六层解耦架构：  
1. 生命周期注册层：在 `Azure AI Foundry` 记录模型版本、退役日期、候选替代版本、兼容性标签；  
2. 评测与基线层：管理黄金数据集、自动评测任务、阈值门禁与评测快照；  
3. 流量镜像与切换层：在 `APIM` 实现 Shadow、加权灰度、分群放量与回滚；  
4. 契约守卫层：执行 JSON schema/tool-call 一致性、质量与时延阈值、审批条件判断；  
5. 容量编排层：执行 `PTU` 互换波次计划、容量预热、峰值保护与成本限制；  
6. 可观测与治理层：通过 `OpenTelemetry` 汇聚漂移、延迟、成本、错误、审批轨迹并驱动 CAB 决策。  

每层只暴露最小必要职责。评测层不直接切流，切流层不直接放宽质量阈值，守卫层不直接修改容量策略。职责分离保证了“任何单点失误都不会直接演化为全局事故”。

在工程实践中，建议把迁移波次定义为不可变发布实体，包含目标模型版本、评测快照哈希、灰度比例计划、回滚目标、审批凭据。这样每次迁移都可完整复演，为后续复盘与合规审查提供统一证据包。

## 5）12 维对比矩阵

| 维度 | Pattern A（Foundry + APIM Shadow + 守卫 + PTU 编排） | Pattern B（Portkey / Martian 第三方网关） | Pattern C（分散团队手工迁移） | Pattern D（未固定别名自动升级或盲切） |
|---|---|---|---|---|
| 1. 生命周期可见性 | 版本退役与替代映射全链路登记可回放可审计 | 网关层可见性较好但企业内元数据仍需补齐 | 状态记录分散且跨团队对齐成本持续升高 | 变更来源模糊导致版本追溯能力明显不足 |
| 2. JSON 契约稳定性 | 结构守卫前置拦截并强制契约一致性验证 | 可做契约检查但深度依赖外部策略编排 | 人工抽查容易遗漏长尾结构偏差问题 | 运行时才暴露结构漂移并放大故障范围 |
| 3. Tool-call 参数一致性 | 函数调用参数差异可自动比对并阻断异常 | 可比较参数但跨环境差异解释成本较高 | 手工记录参数映射容易过期失真 | 调用语义漂移常在生产期后验发现 |
| 4. 评测回归治理强度 | 黄金集评测门禁与发布动作强绑定执行 | 可接外部评测但证据闭环需要额外拼接 | 回归覆盖受时间与人力约束不稳定 | 评测缺失导致回归风险在切换后暴露 |
| 5. Shadow 延迟控制能力 | APIM 镜像与加权策略可精细管控时延预算 | 路由层可控但深层链路抖动不易归因 | 缺统一镜像链路难以稳定测量延迟变化 | 盲切后无法提前识别时延退化趋势 |
| 6. PTU 切换容量韧性 | 互换编排可分波次控速并保留回滚余量 | 需额外对接企业容量体系避免资源冲突 | 容量计划依赖手工表格容易错配 | 临期切换常触发容量争抢与失败重试 |
| 7. 成本与收益可解释性 | FinOps 指标统一归档支持单位价值分析 | 网关费用透明但内外成本拆分复杂 | 成本分摊口径不一致难形成统一结论 | 事故成本隐性累积且难在早期感知 |
| 8. CAB 审批执行效率 | 审批条件结构化触发并自动附带证据包 | 可接审批流程但证据串联常需人工补充 | 审批资料准备周期长且重复劳动较多 | 紧急放行缺证据导致决策风险骤增 |
| 9. 回滚可执行性 | 灰度回退路径预置且回滚演练可自动化 | 具备回退能力但跨系统协同复杂 | 回滚方案文档化但执行一致性较弱 | 回滚路径临时拼接且成功率不可预测 |
| 10. 多团队协作一致性 | 指标、阈值、流程和证据使用同一标准 | 跨团队协作可行但边界责任需再约定 | 各团队自定义流程导致协同摩擦加剧 | 责任边界不清使故障处置效率下降 |
| 11. 退役日业务连续性 | 退役前完成全链路验证显著降低中断概率 | 可降低风险但受外部平台节奏影响 | 临近退役常进入应急补丁状态 | 退役日触发故障与静默漂移概率最高 |
| 12. 三年综合 TCO | **$1.900M (1.00x)**，投入与收益结构最均衡 | **$3.420M (1.80x)**，外部服务费与协作成本偏高 | **$4.180M (2.20x)**，人工复测与返工成本显著 | **$5.320M (2.80x)**，事故与应急溢出成本最高 |

## 6）推荐结论与反模式警示

在多业务单元并发迁移场景下，Pattern A 是唯一同时满足稳定性、可解释性与可扩展性的路线。它不是简单增加工具数量，而是把迁移动作编排为可验证、可审计、可回滚的工厂流程。

反模式警示非常明确：禁止在监管敏感生产中使用未固定版本别名自动升级，禁止在退役临界日绕过 Shadow 与黄金评测直接切换模型标识。任何“先上线再补证”的做法都会放大系统性风险。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

Day 0：建立迁移总台账。梳理 `340` 个工作负载的依赖图谱、退役时钟、契约等级、监管标签和容量归属，形成统一波次计划。  
Day 1：建立技术主链路。在 `Azure AI Foundry` 绑定评测流水线，在 `APIM` 启用 Shadow 与灰度策略，在守卫层落地质量与时延阈值，在 `OpenTelemetry` 建立统一遥测面板。  
Day 2：建立治理主链路。启用 CAB 审批模板、回滚演练机制、异常升级路径和周度复盘节奏，将迁移工厂纳入常态化运营。  

建议将迁移节奏设为“每周固定窗口 + 紧急窗口双轨制”。固定窗口用于常规波次推进，紧急窗口仅用于临近退役且已满足证据条件的场景。这样可以避免“所有问题都挤在最后两周”的组织拥塞。

## 8）架构师决策问答（Q1–Q6）

Q1：为什么 `target_model_json_tool_schema_verified=False` 或 `unpinned_auto_upgrade_alias_in_regulated_prod=True` 必须直接返回 `403`？  
A1：这两项属于发布前提条件，不满足意味着契约基础失效或版本控制失效。继续推进会把不确定性直接引入生产路径，因此应立即阻断。  

Q2：为什么 `golden_eval_pass_rate_delta_pct < -0.5` 返回 `422`？  
A2：准确率下降超过 `0.5%` 绝对差说明目标模型在核心样本上存在可观回归，必须先完成问题定位和回归修复，不能依赖线上兜底。  

Q3：为什么 `apim_shadow_p99_latency_regression_pct > 8.0` 也返回 `422`？  
A3：`P99` 超预算通常会放大级联超时和重试成本。若在 Shadow 阶段已出现超阈值，说明切换后体验与成本都可能失控，应先修复再放量。  

Q4：为什么 `concurrent_ptu_cutover_waves > 16` 触发 `429`？  
A4：并发波次过多会导致容量切换竞争与调度抖动。通过 `429` 节流可以优先保障关键工作负载并维持切换稳定性。  

Q5：为什么当 `days_until_model_retirement <= 14` 或 `tier1_regulated_agent_workload=True` 且未获 CAB 批准时返回 `202`？  
A5：临近退役或一级监管场景需要更高审慎度。`202` 表示技术条件可能已接近就绪，但治理条件尚未满足，必须等待 CAB 完整授权。  

Q6：如何使用 `403/422/429/202/200` 分布来指导迁移节奏？  
A6：应按周跟踪五类状态比例、审批时延、回滚次数、容量利用率、单位成本变化。若 `422` 与 `202` 同步抬升两周，说明质量和治理同时受压，应暂停扩圈并回放证据。  

补充建议：把 `1.8B` tokens 日负载按业务关键度分为三级，一级先行做双模型长期 Shadow，二级做短周期 Shadow，三级做抽样 Shadow。分级策略可在相同预算下获得更高风险覆盖率。

同时建议将每次问答门禁结果写入统一迁移纪要，并在周会中逐条核验“阈值是否触发正确、审批是否及时闭环、回滚预案是否可执行”。通过制度化复核，团队可在连续迁移波次中持续收敛误报与漏报。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math


@dataclass(frozen=True)
class Decision:
    status_code: int
    decision: str
    rationale: str


class FoundationModelSunsetMigrationFactoryGuard:
    """Deterministic guard for foundation model sunset migration factory."""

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
        target_model_json_tool_schema_verified: bool,
        unpinned_auto_upgrade_alias_in_regulated_prod: bool,
        golden_eval_pass_rate_delta_pct: float,
        apim_shadow_p99_latency_regression_pct: float,
        concurrent_ptu_cutover_waves: int,
        days_until_model_retirement: int,
        tier1_regulated_agent_workload: bool,
        ai_platform_cab_emergency_cutover_approved: bool,
    ) -> Decision:
        self._require_bool(
            "target_model_json_tool_schema_verified",
            target_model_json_tool_schema_verified,
        )
        self._require_bool(
            "unpinned_auto_upgrade_alias_in_regulated_prod",
            unpinned_auto_upgrade_alias_in_regulated_prod,
        )
        self._require_bool(
            "tier1_regulated_agent_workload",
            tier1_regulated_agent_workload,
        )
        self._require_bool(
            "ai_platform_cab_emergency_cutover_approved",
            ai_platform_cab_emergency_cutover_approved,
        )
        self._require_float(
            "golden_eval_pass_rate_delta_pct",
            golden_eval_pass_rate_delta_pct,
        )
        self._require_float(
            "apim_shadow_p99_latency_regression_pct",
            apim_shadow_p99_latency_regression_pct,
        )
        self._require_int(
            "concurrent_ptu_cutover_waves",
            concurrent_ptu_cutover_waves,
        )
        self._require_int(
            "days_until_model_retirement",
            days_until_model_retirement,
        )

        if ai_platform_cab_emergency_cutover_approved and not (
            tier1_regulated_agent_workload or days_until_model_retirement <= 14
        ):
            raise ValueError(
                "CAB emergency approval requires tier1 workload or retirement within 14 days"
            )

        if (
            not target_model_json_tool_schema_verified
            or unpinned_auto_upgrade_alias_in_regulated_prod
        ):
            return Decision(
                403,
                "BLOCK_SCHEMA_OR_ALIAS_VIOLATION",
                "JSON/tool schema verification failed or unpinned auto-upgrade alias detected in regulated production.",
            )

        if (
            golden_eval_pass_rate_delta_pct < -0.5
            or apim_shadow_p99_latency_regression_pct > 8.0
        ):
            return Decision(
                422,
                "REJECT_EVAL_OR_LATENCY_REGRESSION",
                "Golden dataset regression or APIM shadow P99 latency regression exceeded policy thresholds.",
            )

        if concurrent_ptu_cutover_waves > 16:
            return Decision(
                429,
                "THROTTLE_PTU_CUTOVER_WAVES",
                "Concurrent PTU cutover waves exceeded safe migration capacity.",
            )

        if (
            days_until_model_retirement <= 14
            or tier1_regulated_agent_workload
        ) and not ai_platform_cab_emergency_cutover_approved:
            return Decision(
                202,
                "ESCALATE_CAB_EMERGENCY_APPROVAL",
                "Retirement proximity or tier1 regulated workload requires CAB emergency cutover approval.",
            )

        return Decision(
            200,
            "APPROVE_MIGRATION_WAVE",
            "Migration wave passed schema, eval, latency, capacity, and governance controls.",
        )


if __name__ == "__main__":
    guard = FoundationModelSunsetMigrationFactoryGuard()

    f1 = guard.evaluate(
        target_model_json_tool_schema_verified=False,
        unpinned_auto_upgrade_alias_in_regulated_prod=False,
        golden_eval_pass_rate_delta_pct=0.0,
        apim_shadow_p99_latency_regression_pct=2.0,
        concurrent_ptu_cutover_waves=8,
        days_until_model_retirement=45,
        tier1_regulated_agent_workload=False,
        ai_platform_cab_emergency_cutover_approved=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        target_model_json_tool_schema_verified=True,
        unpinned_auto_upgrade_alias_in_regulated_prod=False,
        golden_eval_pass_rate_delta_pct=-0.7,
        apim_shadow_p99_latency_regression_pct=2.0,
        concurrent_ptu_cutover_waves=8,
        days_until_model_retirement=45,
        tier1_regulated_agent_workload=False,
        ai_platform_cab_emergency_cutover_approved=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        target_model_json_tool_schema_verified=True,
        unpinned_auto_upgrade_alias_in_regulated_prod=False,
        golden_eval_pass_rate_delta_pct=0.0,
        apim_shadow_p99_latency_regression_pct=2.0,
        concurrent_ptu_cutover_waves=17,
        days_until_model_retirement=45,
        tier1_regulated_agent_workload=False,
        ai_platform_cab_emergency_cutover_approved=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        target_model_json_tool_schema_verified=True,
        unpinned_auto_upgrade_alias_in_regulated_prod=False,
        golden_eval_pass_rate_delta_pct=0.0,
        apim_shadow_p99_latency_regression_pct=2.0,
        concurrent_ptu_cutover_waves=8,
        days_until_model_retirement=10,
        tier1_regulated_agent_workload=False,
        ai_platform_cab_emergency_cutover_approved=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        target_model_json_tool_schema_verified=True,
        unpinned_auto_upgrade_alias_in_regulated_prod=False,
        golden_eval_pass_rate_delta_pct=0.0,
        apim_shadow_p99_latency_regression_pct=2.0,
        concurrent_ptu_cutover_waves=8,
        days_until_model_retirement=45,
        tier1_regulated_agent_workload=False,
        ai_platform_cab_emergency_cutover_approved=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            target_model_json_tool_schema_verified=1,
            unpinned_auto_upgrade_alias_in_regulated_prod=False,
            golden_eval_pass_rate_delta_pct=0.0,
            apim_shadow_p99_latency_regression_pct=2.0,
            concurrent_ptu_cutover_waves=8,
            days_until_model_retirement=45,
            tier1_regulated_agent_workload=False,
            ai_platform_cab_emergency_cutover_approved=False,
        )
        raise AssertionError("bool rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            target_model_json_tool_schema_verified=True,
            unpinned_auto_upgrade_alias_in_regulated_prod=False,
            golden_eval_pass_rate_delta_pct=float("nan"),
            apim_shadow_p99_latency_regression_pct=2.0,
            concurrent_ptu_cutover_waves=8,
            days_until_model_retirement=45,
            tier1_regulated_agent_workload=False,
            ai_platform_cab_emergency_cutover_approved=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            target_model_json_tool_schema_verified=True,
            unpinned_auto_upgrade_alias_in_regulated_prod=False,
            golden_eval_pass_rate_delta_pct=0.0,
            apim_shadow_p99_latency_regression_pct=2.0,
            concurrent_ptu_cutover_waves=8,
            days_until_model_retirement=45,
            tier1_regulated_agent_workload=False,
            ai_platform_cab_emergency_cutover_approved=True,
        )
        raise AssertionError("cross-field invariant not triggered")
    except ValueError:
        pass

    print("FoundationModelSunsetMigrationFactoryGuard: all assertions passed.")
```

## 10）策略输入与决策输出样例（JSON）

```json
{
  "request_id": "model-sunset-wave-2026-12-05-01",
  "target_model_json_tool_schema_verified": true,
  "unpinned_auto_upgrade_alias_in_regulated_prod": false,
  "golden_eval_pass_rate_delta_pct": -0.2,
  "apim_shadow_p99_latency_regression_pct": 5.4,
  "concurrent_ptu_cutover_waves": 12,
  "days_until_model_retirement": 11,
  "tier1_regulated_agent_workload": true,
  "ai_platform_cab_emergency_cutover_approved": false,
  "expected_status_code": 202,
  "expected_decision": "ESCALATE_CAB_EMERGENCY_APPROVAL"
}
```

## 11）审计与可观测性查询（KQL）

```kql
let lookback = 24h;
ModelSunsetMigrationGuard_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(MigrationWaveId) and isnotempty(AgentWorkloadId)
| project
    TimeGenerated,
    MigrationWaveId = tostring(MigrationWaveId),
    AgentWorkloadId = tostring(AgentWorkloadId),
    StatusCode,
    Decision,
    GoldenEvalPassRateDeltaPct,
    ApimShadowP99LatencyRegressionPct,
    ConcurrentPtuCutoverWaves,
    DaysUntilModelRetirement,
    Tier1RegulatedAgentWorkload
| join kind=inner (
    ApimShadowCanaryTelemetry_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(MigrationWaveId) and isnotempty(AgentWorkloadId)
    | project
        MigrationWaveId = tostring(MigrationWaveId),
        AgentWorkloadId = tostring(AgentWorkloadId),
        ShadowTrafficSharePct,
        CanaryErrorRatePct,
        TelemetryTimeGenerated = TimeGenerated
) on MigrationWaveId, AgentWorkloadId
| project-away MigrationWaveId1, AgentWorkloadId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend EvalDelta = todouble(GoldenEvalPassRateDeltaPct)
| extend ShadowLatencyRegression = todouble(ApimShadowP99LatencyRegressionPct)
| extend CutoverWaves = toint(ConcurrentPtuCutoverWaves)
| extend RetirementDays = toint(DaysUntilModelRetirement)
| extend Tier1Flag = tobool(Tier1RegulatedAgentWorkload)
| extend ShadowShare = todouble(ShadowTrafficSharePct)
| extend CanaryErrorPct = todouble(CanaryErrorRatePct)
| summarize
    TotalWaves = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95EvalDelta = percentile(EvalDelta, 95),
    P95ShadowLatencyRegression = percentile(ShadowLatencyRegression, 95),
    P95CutoverWaves = percentile(CutoverWaves, 95),
    P95ShadowShare = percentile(ShadowShare, 95),
    P95CanaryErrorPct = percentile(CanaryErrorPct, 95),
    Tier1WaveCount = countif(Tier1Flag)
    by bin(TimeGenerated, 30m), DecisionText
| order by TimeGenerated desc
```

## 12）Mermaid：模型退役迁移主流程

```mermaid
flowchart LR
    A[Foundry Lifecycle Registry] --> B[Golden Dataset Eval Pipeline]
    B --> C[Schema and Tool Contract Verifier]
    C --> D[APIM Shadow Mirroring]
    D --> E[Weighted Canary Progression]
    E --> F[FoundationModelSunsetMigrationFactoryGuard]
    F --> G{Status Code}
    G -- 200 --> H[Promote Migration Wave]
    G -- 202 --> I[CAB Emergency Approval Queue]
    G -- 403 or 422 or 429 --> J[Block, Fix, or Throttle]
    I --> H
```

## 13）Mermaid：容量互换与回滚闭环

```mermaid
flowchart TD
    A[PTU Capacity Baseline] --> B[Wave Cutover Plan]
    B --> C[Progressive Traffic Shift]
    C --> D{SLO and Drift Gate}
    D -- Pass --> E[Increase Wave Percentage]
    D -- Fail --> F[Rollback to Prior Snapshot]
    F --> G[Incident Review and Patch]
    G --> B
```

## 14）Mermaid：组织治理与证据流

```mermaid
flowchart LR
    A[Product and Risk Owners] --> B[CAB Decision Board]
    B --> C[Migration Guard Outcomes]
    C --> D[OpenTelemetry Evidence Lake]
    D --> E[Weekly Governance Review]
    E --> F[Next Retirement Wave Plan]
    F --> B
```

## 15）选型决策树与 ROI 评估框架

第一层看退役压力：若关键工作负载在 `14` 天内进入退役窗口，必须采用可审计迁移工厂并提前完成双轨验证。第二层看契约复杂度：若工具调用链长、结构化字段多，必须优先建设确定性守卫与自动化回归。第三层看容量耦合度：若多业务单元共享 `PTU` 池，必须引入波次节流与回滚编排，避免容量争抢造成连锁影响。

ROI 建模建议采用“收益三段 + 成本四段”结构。收益三段包括：回归事故减少带来的损失避免、发布节奏稳定带来的效率增益、跨团队协作标准化带来的管理收益。成本四段包括：评测与镜像计算成本、容量预留与互换成本、治理运营成本、演练与审计成本。通过统一核算口径，组织才能比较不同模式的真实投入产出。

建议将 ROI 结果再映射到风险分层：一级关键链路要求更高稳定性权重，二级链路强调成本效率平衡，三级链路强调迁移速度。风险分层后，企业可把预算投向最能降低经营波动的环节，而不是平均分配资源。

## 16）三年 TCO 与敏感性分析

### 16.1 三年 TCO 基线（USD）

| Pattern | Foundry Eval Pipeline, APIM Shadow Mirroring & Schema Verifier | PTU Swap Orchestration, Prompt Adaptation & OpenTelemetry FinOps SRE | Third-Party Router SaaS Fees (Portkey / Martian) & Manual Re-Testing Labor | Sunset Outage Incidents, Silent Drift Remediation & Emergency PAYG Spillover | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.620M | $0.680M | $0.360M | $0.240M | **$1.900M (1.00x)** |
| Pattern B | $0.340M | $0.520M | $2.180M | $0.380M | **$3.420M (1.80x)** |
| Pattern C | $0.220M | $0.880M | $1.940M | $1.140M | **$4.180M (2.20x)** |
| Pattern D | $0.180M | $0.310M | $0.420M | $4.410M | **$5.320M (2.80x)** |

### 16.2 敏感性分析（评测回归、Shadow 时延与退役窗口）

当 `golden_eval_pass_rate_delta_pct` 逼近 `-0.5` 阈值时，`422` 拒绝率会明显抬升，说明模型能力与样本分布存在结构性偏移。  
当 `apim_shadow_p99_latency_regression_pct` 接近 `8.0` 上限时，即使准确率达标，用户体验与重试成本也会快速恶化。  
当 `concurrent_ptu_cutover_waves` 接近 `16` 上限时，调度拥塞会放大失败重试与回滚频率。  
当 `days_until_model_retirement <= 14` 且 CAB 未批准时，`202` 积压通常提示组织治理节奏落后于技术节奏。  

因此，敏感性分析不应只看单点指标，而应看“质量、时延、容量、治理”四维组合趋势。若四维中任意两维连续两周恶化，应暂停新增波次并优先修复根因。

## 17）五步落地指南

第一步，建立统一生命周期台账并标记每个工作负载的退役时钟、监管等级与容量归属。  
第二步，在 `Azure AI Foundry` 绑定黄金集评测流水线与候选模型准入门禁。  
第三步，在 `APIM` 启用 Shadow、灰度和自动回滚策略，并接入守卫决策流。  
第四步，建立 `PTU` 互换波次编排与 `OpenTelemetry` 多维看板。  
第五步，执行 CAB 例行审批、周度复盘、月度演练、季度审计，形成持续改进闭环。  

每一步都必须绑定可量化验收指标与责任人，确保迁移工厂从“可运行”升级到“可持续治理”。

## 18）Good fit vs Not for 总结

**Good fit：** 适合模型版本迭代频繁、监管要求严格、业务连续性要求高的企业；适合需要同时管理 `Azure AI Foundry`、`APIM`、`PTU`、`OpenTelemetry` 并保持结构化契约稳定的团队；适合希望把迁移风险前置治理而非事后补救的组织。  

**Not for：** 不适合只做一次性演示且缺乏治理预算的项目；不适合拒绝建立黄金集评测和 Shadow 验证的流程；不适合在关键生产链路里依赖未固定版本别名自动升级的运行模式。  

总体结论：围绕 `Portkey`、`Martian` 与企业自控迁移工厂的选择中，长期最优方案是把评测、镜像、守卫、容量和治理统一编排，使每次模型退役都成为可预测、可验证、可回滚的常规运营活动。
