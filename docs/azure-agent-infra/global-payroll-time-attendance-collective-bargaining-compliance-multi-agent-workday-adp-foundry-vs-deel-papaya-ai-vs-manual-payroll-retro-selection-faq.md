# 全球薪酬、工时考勤与集体协议合规多智能体选型 FAQ（Workday / ADP GlobalView / Durable Functions）

## 1）执行摘要

全球薪酬运营的核心风险不在“能否算出一个净工资”，而在“能否在发薪锁定前，以可审计方式验证跨法域规则、工会协议和工时异常”。当企业覆盖 `85,000` 名受薪与工会计时员工、`38` 个国家、`48` 份 CBA、每个发薪周期处理 `2.1M` 条工时/班次/休假事件，并在 `< 4h` 的最终锁窗内完成 `SEPA`、`ACH`、`BACS` 释放前核验时，任何口径漂移都会被快速放大为补发、追缴与处罚风险。

推荐方案是 Pattern A：以 `Azure AI Foundry` 多智能体编排驱动国家批次并行审计，以 `Durable Functions` 提供 fan-out/fan-in 检查点与恢复语义，以 `Workday` 和 `ADP GlobalView` 只读连接器拉取主数据与薪资寄存器，再由确定性 Python 引擎执行 gross-to-net、`FLSA` 常规工资率加班重算和 CBA 条款一致性校验，最终由 Global Payroll Director HITL 签核后进入资金锁定。

与 `Deel`、`Papaya Global` 等聚合型方案相比，该架构在企业内控一致性、本地规则穿透和审计证据闭环方面更稳健；与人工抽查+事后 retro 方案相比，可显著降低 off-cycle 调账；与无约束 LLM 直改银行文件的反模式相比，可把风险前置阻断在治理边界内。

## 2）业务场景与边界定义

该场景同时包含跨国法规、工会协议、工时异常和资金释放时效四重压力。薪酬平台不仅要对账总额，更要解释每个高风险差异背后的规则来源：是排班津贴触发、是 `FLSA` regular-rate 口径变化、还是 CBA 夜班补偿条款覆盖。若解释链断裂，平台再快也无法通过审计与员工争议复核。

在最终锁窗前，团队需要同时处理新入离职、跨国调动、追溯补发、缺卡补录、加班重算、税前扣减与社保基数变动。任何一类数据进入错误路径，都可能导致净发偏差在国家层面成批出现。生产级架构必须在批次级别提供可重放、可暂停、可回滚的控制语义。

边界条件包括：一，HCM 到 Payroll Register 必须逐层 tie-out；二，银行文件不可被未经验证路径直接修改；三，高风险异常必须走人工签核；四，所有规则与计算均需可追溯到条款与分录。缺少任一条件，系统会从“自动化提效”转化为“自动化扩大损失”。

为了把边界从口号变成工程约束，建议在事件契约里显式引入四类强校验字段：来源系统批次序号、国家法域版本戳、CBA 条款快照哈希、资金释放相关审批令牌。每个字段都应参与幂等键构造并进入审计索引。这样即使在同一锁窗内发生多次补录或撤回，平台也能准确识别“同一业务事件的重放”与“新事实触发的增量计算”，避免出现重复入账与重复审批。

## 3）四类企业实现模式

### 3.1 Pattern A（推荐）：Foundry 多智能体编排 + Durable Functions 检查点 + Workday/ADP GlobalView 只读连接 + 确定性核验引擎 + HITL

Pattern A 的核心是“多智能体协作但单一治理口径”。各国家批次由编排器拆分并行，`Durable Functions` 提供状态持久化、失败重试和恢复点；`Workday` 与 `ADP GlobalView` 仅提供只读数据输入；确定性核验引擎负责 gross-to-net 与工时法规计算；高风险案件统一进入 Global Payroll Director 审批。

工程上建议采用“国家+发薪周期+版本”作为批次主键，结合事件哈希避免重复入账；对高复用规则（夜班津贴、节假日补偿、加班倍数）做规则快照缓存；对高波动输入（补卡、追溯调账）走增量重算。这样既能支撑并发吞吐，也能保持审计可解释性。

在生产落地时，可进一步把 Pattern A 的治理面拆成三条闭环：规则闭环（规则发布、灰度、回放、回滚）、数据闭环（主数据变更、映射校验、差异归因）、审批闭环（高风险命中、责任到人、时限升级）。三条闭环共享同一批次相关 ID，可确保稽核部门在一次查询里拿到“输入-计算-审批-放行”全链路证据，减少跨系统取证成本。

### 3.2 Pattern B：第三方全球薪酬聚合/EOR 智能化方案（Deel / Papaya Global）

Pattern B 的优势是快速覆盖国家和流程模板，适合早期全球化扩张阶段。通过标准化接口和集中服务，可在短时间内降低本地落地门槛。

但在大型企业场景中，深层企业内控规则、工会细则和历史争议口径往往难以完全映射，长期会出现“平台可算但企业不可签”问题。同时，外部费用结构在规模增长后会显著抬升总拥有成本。

此外，第三方聚合方案通常以标准国家模板覆盖普适流程，但企业内常见的薪酬特例（轮班津贴叠加、跨实体借调、历史追溯补差）往往需要额外定制层。若定制逻辑分散在多个配置面板与外部工单流程中，问题定位会出现“谁改了规则、何时生效、影响了哪些批次”难以快速回答的情况，导致关账窗口内响应效率下降。

### 3.3 Pattern C：人工薪酬专家抽查 + 事后 off-cycle retro 调整

Pattern C 在小规模组织中可短期维持，但在 `2.1M` 事件规模下，人工抽样覆盖率不足，错误常在发薪后才暴露。后续 retro 调整会叠加员工沟通压力、财务追踪压力和合规复核压力。

此外，人工口径对经验依赖强，人员交接时容易丢失隐性规则，导致同类事件在不同国家团队下出现不同处理结果，形成治理不一致。

更关键的是，Pattern C 对时间维度非常敏感：当多个国家在同一周进入发薪高峰，人工复核队列会出现“先到先审”而非“风险优先审”的拥塞现象。结果是低风险批次占用了复核资源，高风险批次反而在临近资金锁定时才被发现，迫使团队做被动延期或应急放行，两种路径都会推高合规与员工体验风险。

### 3.4 Pattern D（反模式）：无约束 LLM 直接计算净发并修改 pain.001 资金文件

Pattern D 最大风险在于把不确定推理直接变为资金动作。若缺乏寄存器对账、规则引用和审批边界，单次异常即可演变为批量错误打款，后果涉及劳动争议、罚款与资金回收成本。

该模式也会破坏责任链：一旦出现差异，难以界定是数据缺失、规则误配还是推理偏差。最终组织只能依赖事后追责，而无法形成事前预防。

从控制设计角度看，Pattern D 还会让“可解释性”与“可追责性”同时退化。因为输出路径没有规则快照与审批分层，复盘时无法证明某次净发结果是否遵循了当期有效条款。即便事后补做文档，也只是描述性材料而非可重放证据，难以满足高标准审计与监管问询。

## 4）参考架构分层

推荐采用六层：数据接入层、规则检索层、核验计算层、编排执行层、审批治理层、审计回放层。数据层统一 `Workday` 与 `ADP GlobalView` 输入；规则层维护国家法规与 CBA 条款；计算层执行 deterministic payroll verifier；编排层用 `Durable Functions` 管理批次生命周期；审批层承接高风险签核；审计层沉淀事件证据和可重演轨迹。

为避免跨国家批次串扰，建议将规则快照与批次版本绑定并写入事件元数据。这样在后续争议处理中可以准确复原“当时生效规则、输入数据、计算路径、审批动作”四元事实。

并发策略应区分常规批与风险批：常规批自动并行，风险批同步签核。通过分级并发可在锁窗压力下保持吞吐，同时确保关键异常不被淹没在批量流程里。

在实施层面，建议把每个国家批次拆成“输入就绪、规则绑定、差异复算、审批完成、待放行”五个状态，并以单向状态迁移约束防止回退写穿。每个状态迁移都写入事件审计流，并附带触发人、触发策略、触发时间。这样既能提升运维可观测性，也能让稽核在分钟级定位“在哪个状态发生了偏差、偏差是否被阻断、阻断后是否得到授权处理”。

## 5）12 维对比矩阵

| 维度 | Pattern A（Foundry + Durable + Workday/ADP + 确定性核验） | Pattern B（Deel / Papaya Global） | Pattern C（人工抽查 + retro） | Pattern D（无约束直改资金文件） |
|---|---|---|---|---|
| 1. 数据对账完整性 | HCM 到寄存器链路全程可核验 | 平台内完整但企业内控仍需补链 | 抽样策略为主且覆盖深度不足 | 对账链路脆弱且证据断点明显 |
| 2. CBA 规则解释能力 | 条款与计算结果可绑定并可回放 | 模板化支持充分但深定制受限 | 人工解释偏主观且口径易偏移 | 解释链缺失且条款回溯困难 |
| 3. FLSA 加班一致性 | 规则引擎统一重算并保持稳定 | 结果一致性依赖供应商配置深度 | 计算口径易随人员经验漂移 | 结果波动不可控且误差定位困难 |
| 4. 锁窗并发能力 | 检查点并发调度与恢复能力强 | 并发能力受外部配额与时窗影响 | 锁窗阶段经常出现复核队列拥塞 | 高并发误差会被批量放大扩散 |
| 5. 风险阻断能力 | 阈值守卫前置阻断并清晰分流 | 可扩展但集成链路复杂且依赖协同 | 问题常在发薪后阶段才被发现 | 阻断能力偏弱且高风险难前置 |
| 6. 审批责任闭环 | HITL 边界明确且记录可审计 | 可配置审批但流程分散可追溯弱 | 责任链条易断裂且交接摩擦高 | 责任边界模糊且问责路径不清 |
| 7. 变更治理能力 | 规则快照与版本治理保持联动 | 发布节奏受外部平台窗口影响 | 版本治理薄弱且发布审计不稳 | 变更约束不足且回滚纪律松散 |
| 8. 审计复盘效率 | 事件与计算重演流程一体化 | 复盘需跨系统拼接且协作成本高 | 复盘周期偏长且重复劳动较多 | 复盘基线缺失且证据聚合困难 |
| 9. 成本可预测性 | 成本曲线结构化透明且可控 | 外部费用随规模增长持续上升 | 人工与补发成本长期叠加上扬 | 罚险成本不可控且波动幅度大 |
| 10. 全球扩展能力 | 国家模板可复用且扩展节奏快 | 覆盖面广但深治理能力仍受限 | 扩展依赖人力投入呈线性增长 | 扩展会同步放大历史未解风险 |
| 11. 员工体验稳定性 | 错误前置发现并减少事后补发 | 体验稳定性取决于本地配置成熟度 | 迟发补发频繁影响员工体验信任 | 误发漏发风险高且争议恢复缓慢 |
| 12. 三年综合 TCO | **$2.100M (1.00x)**，投入均衡可持续 | **$3.780M (1.80x)**，外部费用占比高 | **$4.410M (2.10x)**，返工与补发开销大 | **$5.670M (2.70x)**，处罚与纠错成本最高 |

## 6）推荐结论与反模式警示

在多国家薪酬高并发场景，Pattern A 是唯一能同时满足“速度、准确、合规、审计”的长期方案。其本质不是增加更多自动化节点，而是让自动化节点受统一规则和审批边界约束。

反模式警示：不得让自由推理结果直接触达资金文件。任何绕过核验与签核的自动链路，都会在锁窗压力下把小偏差放大成系统性风险。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

Day 0：统一员工主数据、薪资项目映射、国家规则字典与 CBA 条款索引；定义批次主键和事件契约。Day 1：上线 Foundry 多智能体编排与 `Durable Functions` 检查点流程，接入 `Workday`/`ADP GlobalView` 只读连接并启用确定性核验。Day 2：接通高风险审批、审计回放面板与周度差异复盘机制。

实施重点包括：一，确保 time-attendance 到 payroll register 的可追溯键稳定；二，确保 `FLSA` 与 CBA 条款的规则快照可版本化；三，确保高风险批次在锁窗前获得可审计签核。只有三者同时达标，系统才能在 `< 4h` 窗口内稳定放行。

组织治理上应设置“全球薪酬策略评审会”，由薪酬、法务、人力、财务和平台工程共同审查规则变更。每次变更都需附带样本回放、影响分析和回滚预案，避免局部优化破坏全球一致性。

建议再补充一条“锁窗应急演练”机制：每月至少一次模拟高并发异常日，随机注入跨国家补录、规则版本切换和审批人缺席场景，验证系统在 `30 min` 内是否能完成节流、重排、替补审批与回放报告输出。把演练结果纳入季度治理评分，可显著降低真实业务高峰时的组织失配风险。

## 8）架构师决策问答（Q1–Q6）

Q1：为何必须同时接入 Workday 与 ADP GlobalView 并做只读拉取？
A1：因为主数据与寄存器在不同系统侧维护，`Workday` 与 `ADP GlobalView` 的只读对账是锁窗前可信基线。若跳过双源核验，净发误差会在批量释放后集中暴露。

Q2：为何 CBA/法规引用置信度阈值设为 `0.95`？
A2：低于 `0.95` 说明条款引用与计算绑定不足，存在解释风险。通过 `422` 阻断可在发薪前暴露问题，避免争议后置。

Q3：gross-to-net 人均偏差阈值为何是 `$1.50`？
A3：`$1.50` 是兼顾效率与风险的控制阈值。超过该值往往意味着映射或规则存在结构性偏移，应强制复核。

Q4：并发国家批次上限为何为 `60`？
A4：该上限用于保护审计与核验链路稳定。超过 `60` 触发 `429` 节流，可避免批量任务挤占关键国家窗口。

Q5：何时必须触发 Global Payroll Director HITL？
A5：当 aggregate retro variance 超过 `$75,000`，或命中 works-council/FLSA 异常时必须触发。此类事件影响重大，必须由责任人签核。

Q6：如何判断平台具备安全扩圈条件？
A6：连续 `2` 个周期内需同时满足对账达标、偏差稳定、节流可控、审批及时，并保持高风险批次零漏审。若任一关键指标连续 `3` 周恶化，应冻结扩圈并执行回放。

扩圈评估还应增加“国家差异压力测试”维度：针对工会条款密集国家、节假日规则复杂国家、跨币种结算国家分别抽取样本回放，并对比规则命中率、审批时延、回滚成功率。若任一维度低于预设门槛，不应进入下一波次。该做法可避免“平均指标看似达标，但关键国家仍不稳定”的盲点。

补充建议：按季度拆为 `3` 阶段、每阶段 `4` 周，持续跟踪 `38` 国家负载、`48` CBA 覆盖质量、异常命中率与审批时效，确保增长与治理同步。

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


class GlobalPayrollCbaVarianceAuditMultiAgentGuard:
    """Deterministic guard for global payroll CBA variance audit orchestration."""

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
        hcm_to_payroll_register_tieout_verified: bool,
        direct_unvalidated_ach_sepa_bankfile_write_detected: bool,
        cba_statutory_rule_citation_confidence: float,
        gross_to_net_recompute_discrepancy_usd_per_ee: float,
        durable_payroll_audit_inflight_country_batches: int,
        aggregate_cycle_retro_variance_usd: float,
        works_council_or_flsa_overtime_anomaly_hit: bool,
        global_payroll_director_hitl_approved: bool,
    ) -> Decision:
        self._require_float(
            "cba_statutory_rule_citation_confidence",
            cba_statutory_rule_citation_confidence,
        )
        self._require_float(
            "gross_to_net_recompute_discrepancy_usd_per_ee",
            gross_to_net_recompute_discrepancy_usd_per_ee,
        )
        self._require_int(
            "durable_payroll_audit_inflight_country_batches",
            durable_payroll_audit_inflight_country_batches,
        )
        self._require_float(
            "aggregate_cycle_retro_variance_usd",
            aggregate_cycle_retro_variance_usd,
        )

        if global_payroll_director_hitl_approved and not (
            works_council_or_flsa_overtime_anomaly_hit
            or aggregate_cycle_retro_variance_usd > 75000.0
        ):
            raise ValueError(
                "HITL approval requires anomaly hit or retro variance above threshold"
            )

        if (
            not hcm_to_payroll_register_tieout_verified
            or direct_unvalidated_ach_sepa_bankfile_write_detected
        ):
            return Decision(
                403,
                "BLOCK_UNTIED_OR_UNVALIDATED_BANKFILE_PATH",
                "HCM-to-register tie-out failed or direct unvalidated ACH/SEPA bank-file write detected.",
            )

        if (
            cba_statutory_rule_citation_confidence < 0.95
            or gross_to_net_recompute_discrepancy_usd_per_ee > 1.50
        ):
            return Decision(
                422,
                "REJECT_LOW_CITATION_CONFIDENCE_OR_G2N_DISCREPANCY",
                "Citation confidence dropped below threshold or gross-to-net discrepancy exceeded policy.",
            )

        if durable_payroll_audit_inflight_country_batches > 60:
            return Decision(
                429,
                "THROTTLE_INFLIGHT_COUNTRY_BATCH_SURGE",
                "Durable payroll audit inflight country batches exceeded safe capacity limit.",
            )

        if (
            aggregate_cycle_retro_variance_usd > 75000.0
            or works_council_or_flsa_overtime_anomaly_hit
        ) and not global_payroll_director_hitl_approved:
            return Decision(
                202,
                "ESCALATE_GLOBAL_PAYROLL_DIRECTOR_HITL",
                "Material retro variance or works-council/FLSA overtime anomaly requires director HITL approval.",
            )

        return Decision(
            200,
            "APPROVE_PAYROLL_PRE_LOCK_STAGING",
            "Payroll cycle passed tie-out, statutory citation, discrepancy, and batch-capacity controls.",
        )


if __name__ == "__main__":
    guard = GlobalPayrollCbaVarianceAuditMultiAgentGuard()

    f1 = guard.evaluate(
        hcm_to_payroll_register_tieout_verified=False,
        direct_unvalidated_ach_sepa_bankfile_write_detected=False,
        cba_statutory_rule_citation_confidence=0.98,
        gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
        durable_payroll_audit_inflight_country_batches=20,
        aggregate_cycle_retro_variance_usd=12000.0,
        works_council_or_flsa_overtime_anomaly_hit=False,
        global_payroll_director_hitl_approved=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        hcm_to_payroll_register_tieout_verified=True,
        direct_unvalidated_ach_sepa_bankfile_write_detected=False,
        cba_statutory_rule_citation_confidence=0.94,
        gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
        durable_payroll_audit_inflight_country_batches=20,
        aggregate_cycle_retro_variance_usd=12000.0,
        works_council_or_flsa_overtime_anomaly_hit=False,
        global_payroll_director_hitl_approved=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        hcm_to_payroll_register_tieout_verified=True,
        direct_unvalidated_ach_sepa_bankfile_write_detected=False,
        cba_statutory_rule_citation_confidence=0.98,
        gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
        durable_payroll_audit_inflight_country_batches=61,
        aggregate_cycle_retro_variance_usd=12000.0,
        works_council_or_flsa_overtime_anomaly_hit=False,
        global_payroll_director_hitl_approved=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        hcm_to_payroll_register_tieout_verified=True,
        direct_unvalidated_ach_sepa_bankfile_write_detected=False,
        cba_statutory_rule_citation_confidence=0.98,
        gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
        durable_payroll_audit_inflight_country_batches=22,
        aggregate_cycle_retro_variance_usd=82000.0,
        works_council_or_flsa_overtime_anomaly_hit=False,
        global_payroll_director_hitl_approved=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        hcm_to_payroll_register_tieout_verified=True,
        direct_unvalidated_ach_sepa_bankfile_write_detected=False,
        cba_statutory_rule_citation_confidence=0.98,
        gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
        durable_payroll_audit_inflight_country_batches=22,
        aggregate_cycle_retro_variance_usd=12000.0,
        works_council_or_flsa_overtime_anomaly_hit=False,
        global_payroll_director_hitl_approved=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            hcm_to_payroll_register_tieout_verified=True,
            direct_unvalidated_ach_sepa_bankfile_write_detected=False,
            cba_statutory_rule_citation_confidence=0.98,
            gross_to_net_recompute_discrepancy_usd_per_ee=True,
            durable_payroll_audit_inflight_country_batches=22,
            aggregate_cycle_retro_variance_usd=12000.0,
            works_council_or_flsa_overtime_anomaly_hit=False,
            global_payroll_director_hitl_approved=False,
        )
        raise AssertionError("bool-int/float rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            hcm_to_payroll_register_tieout_verified=True,
            direct_unvalidated_ach_sepa_bankfile_write_detected=False,
            cba_statutory_rule_citation_confidence=float("nan"),
            gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
            durable_payroll_audit_inflight_country_batches=22,
            aggregate_cycle_retro_variance_usd=12000.0,
            works_council_or_flsa_overtime_anomaly_hit=False,
            global_payroll_director_hitl_approved=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            hcm_to_payroll_register_tieout_verified=True,
            direct_unvalidated_ach_sepa_bankfile_write_detected=False,
            cba_statutory_rule_citation_confidence=0.98,
            gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
            durable_payroll_audit_inflight_country_batches=22,
            aggregate_cycle_retro_variance_usd=12000.0,
            works_council_or_flsa_overtime_anomaly_hit=False,
            global_payroll_director_hitl_approved=True,
        )
        raise AssertionError("cross-field invariant not triggered")
    except ValueError:
        pass

    print("GlobalPayrollCbaVarianceAuditMultiAgentGuard: all assertions passed.")
```

## 10）策略输入与决策输出样例（JSON）

```json
{
  "request_id": "global-payroll-cycle-2026-12-05-01",
  "hcm_to_payroll_register_tieout_verified": true,
  "direct_unvalidated_ach_sepa_bankfile_write_detected": false,
  "cba_statutory_rule_citation_confidence": 0.972,
  "gross_to_net_recompute_discrepancy_usd_per_ee": 0.82,
  "durable_payroll_audit_inflight_country_batches": 34,
  "aggregate_cycle_retro_variance_usd": 91800.0,
  "works_council_or_flsa_overtime_anomaly_hit": true,
  "global_payroll_director_hitl_approved": false,
  "expected_status_code": 202,
  "expected_decision": "ESCALATE_GLOBAL_PAYROLL_DIRECTOR_HITL"
}
```

## 11）审计与可观测性查询（KQL）

```kql
let lookback = 24h;
GlobalPayrollAuditGuard_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(CountryCode) and isnotempty(PayrollCycleId)
| project
    TimeGenerated,
    CountryCode = tostring(CountryCode),
    PayrollCycleId = tostring(PayrollCycleId),
    StatusCode,
    Decision,
    CbaStatutoryRuleCitationConfidence,
    GrossToNetRecomputeDiscrepancyUsdPerEe,
    DurablePayrollAuditInflightCountryBatches
| join kind=inner (
    DurablePayrollBatchTelemetry_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(CountryCode) and isnotempty(PayrollCycleId)
    | project
        CountryCode = tostring(CountryCode),
        PayrollCycleId = tostring(PayrollCycleId),
        BatchTelemetryTimeGenerated = TimeGenerated
) on CountryCode, PayrollCycleId
| project-away CountryCode1, PayrollCycleId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend CitationConfidence = todouble(CbaStatutoryRuleCitationConfidence)
| extend G2NDiscrepancy = todouble(GrossToNetRecomputeDiscrepancyUsdPerEe)
| extend InflightCountryBatches = toint(DurablePayrollAuditInflightCountryBatches)
| summarize
    TotalBatches = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95CitationConfidence = percentile(CitationConfidence, 95),
    P95G2NDiscrepancy = percentile(G2NDiscrepancy, 95),
    P95InflightBatches = percentile(InflightCountryBatches, 95)
    by bin(TimeGenerated, 30m), DecisionText
| order by TimeGenerated desc
```

## 12）Mermaid：全球薪酬锁窗前主流程

```mermaid
flowchart LR
    A[Workday HCM and Time Events] --> B[ADP GlobalView Register Snapshot]
    B --> C[Foundry Multi-Agent Orchestrator]
    C --> D[Durable Functions Country Batch Fan-out]
    D --> E[Deterministic Payroll and CBA Verifier]
    E --> F[Guard Evaluation]
    F --> G{Status Code}
    G -- 200 --> H[Pre-lock Staging Approved]
    G -- 202 --> I[Global Payroll Director HITL]
    G -- 403/422/429 --> J[Block, Reconcile, or Throttle]
```

## 13）Mermaid：异常分流与审批闭环

```mermaid
flowchart TD
    A[Input Contract Validation] --> B[403 Tie-out and Bankfile Gate]
    B --> C[422 Citation and G2N Discrepancy Gate]
    C --> D[429 Inflight Country Batch Gate]
    D --> E[202 Retro or FLSA/CBA Anomaly HITL Gate]
    E --> F[200 Approved Treasury Lock Package]
    J[Director Approval Record] --> E
    F --> K[Audit Evidence Store]
```

## 14）Mermaid：多国家扩圈节奏

```mermaid
flowchart LR
    A[Country Pilot Wave] --> B[Metric Baseline]
    B --> C[Two-cycle Stability Review]
    C --> D{Controls Healthy}
    D -- Yes --> E[Expand to Next Country Wave]
    D -- No --> F[Freeze and Replay Rule Set]
    F --> B
```

## 15）选型决策树与 ROI 评估框架

第一层先看劳动法规与工会暴露：若存在高密度 CBA 条款、复杂加班规则和严格资金释放约束，必须优先选择具备确定性核验与审批边界的架构。第二层看数据耦合度：若 HCM、工时、薪资寄存器分布在不同系统，需要统一沿袭键和对账口径，否则关账前会集中爆发差异。第三层看锁窗容量：在 `< 4h` 预锁窗口内，若缺少并发节流与批次恢复机制，平台会在高峰时段失稳。

ROI 建模建议采用“效率收益 + 风险避免收益 - 平台增量成本”。效率收益来自 retro 减少、人工核对下降和锁窗稳定提升；风险避免收益来自罚款降低、员工争议减少和错误打款风险压降；平台增量成本包括规则维护、计算资源、治理运营和审批流程。三者必须统一核算，才能得到真实投资回报。

同时应纳入“解释产能”指标：每个异常批次能否在限定时间内被复演并解释。解释产能越高，跨国家团队协同越顺畅，扩圈边际成本越低。

建议把 ROI 模型按“国家群组”拆分成三套曲线：成熟法域组、快速扩张法域组、高争议法域组。三组在审批耗时、争议处理成本、规则维护密度上差异显著，若仅用全局平均值会掩盖真实投入产出。通过分组曲线可更准确决定哪些国家应优先采用全自动路径，哪些国家应长期维持“自动化+人工签核”混合模式。

## 16）三年 TCO 与敏感性分析

### 16.1 三年 TCO 基线（USD）

| Pattern | Foundry Multi-Agent, Durable Verifier & CBA Search | Workday / ADP GlobalView MCP & Payroll Controls SRE | Third-Party EOR / Aggregator Fees (Deel / Papaya Global) & BPO Ops | Off-Cycle Retro Runs, Works-Council Fines & FLSA Back-Pay Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.640M | $0.720M | $0.430M | $0.310M | **$2.100M (1.00x)** |
| Pattern B | $0.330M | $0.540M | $2.520M | $0.390M | **$3.780M (1.80x)** |
| Pattern C | $0.210M | $0.960M | $1.890M | $1.350M | **$4.410M (2.10x)** |
| Pattern D | $0.380M | $0.320M | $0.290M | $4.680M | **$5.670M (2.70x)** |

### 16.2 敏感性分析（引用置信度、净发偏差与并发批次）

当规则引用置信度低于 `0.95`，异常解释成本会快速上升。gross-to-net 偏差若持续高于 `$1.50`，往往意味着映射或规则有结构性问题。并发批次若逼近 `60` 上限，节流和排队会挤压关键国家窗口。

建议将敏感性阈值绑定扩圈策略：阈值稳定时扩展国家波次，阈值恶化时冻结扩圈并回放规则快照，避免规模增长掩盖治理退化。

## 17）五步落地指南

第一步，完成全球薪酬数据契约与沿袭键标准化。第二步，建立 Foundry 多智能体编排与 `Durable Functions` 检查点。第三步，上线确定性薪酬核验与法规守卫。第四步，接通 Director HITL 与审计回放面板。第五步，按国家波次推进扩圈并保留可执行回滚预案。

每一步都必须绑定可量化验收指标和责任人。生产可用不等于治理达标，只有可解释、可回放、可签核的体系才具备持续扩展价值。

## 18）Good fit vs Not for 总结

**Good fit：** 适合多国家、多协议、高并发、强合规薪酬场景；适合需要把 `Workday`、`ADP GlobalView`、`FLSA`、CBA 规则和资金释放控制统一治理的组织；适合追求长期规模化稳定运营的全球人力财务团队。

**Not for：** 不适合只求快速演示且缺乏治理投入的项目；不适合拒绝确定性核验和审批边界的流程；不适合将自由推理直接映射到银行文件修改的组织。

总体结论：围绕 `Workday`、`ADP GlobalView`、`Deel`、`Papaya Global`、`FLSA`、`Durable Functions` 的选型比较中，优先选择具备规则引用、确定性复算、批次检查点与责任签核闭环的分层架构，才能在提效同时守住合规与员工体验底线。
