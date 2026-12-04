# SAP S/4HANA 关键业务高可用切换防护选型 FAQ（Pacemaker / STONITH / Azure NetApp Files / ACSS）

## 1）执行摘要

在全球制造与消费品企业里，Tier-0 `SAP S/4HANA` 既是交易主账系统，也是供应链与财务结算的时间基准。生产高峰期间，一次错误的高可用切换会同时影响订单过账、发货确认、成本归集与月结流程。传统“先切再看”的应急习惯在云上规模化环境中风险极高，因为瞬时网络抖动、复制滞后或围栏失效都可能触发双主写入冲突，导致账务一致性受损。

推荐方案是 Pattern A：以 `ACSS` 统筹 SAP 拓扑与运维基线，基于 `Pacemaker` + `STONITH` 构建确定性围栏，结合 `Azure NetApp Files` 的应用一致性快照（AzAcSnap）与 `HANA System Replication` 零滞后守卫，在切换前完成“可切换性证明”。该路线的核心不是“更快切换”，而是“只在可验证条件满足时切换”，把事故扩散概率前置压低。

与 `SIOS` / `Veritas InfoScale` 商业套件相比，Azure 原生路径在平台协同、运维链路简化和证据回放一致性上更直接；与人工 Basis 值班 SSH 判定相比，可显著降低夜间疲劳误判；与关闭围栏或盲目翻转虚拟 IP 的反模式相比，能有效避免 split-brain 双主写入和长时间内存重载停机。

## 2）业务场景与边界定义

典型场景是全球企业运行 `12 TB` 级内存数据库双节点 HA 对，`ASCS/ERS` 采用 Enqueue Replication Server v2 跨可用区部署，`/hana/shared` 与 `/hana/data` 依赖 `Azure NetApp Files` 共享卷。业务高峰时，任何切换动作都不仅是基础设施事件，还会直接影响采购、生产、物流、财务凭证和对账链路。

必须明确的边界包括：  
1. 围栏边界：`STONITH` 必须处于有效武装状态，禁止无围栏切换；  
2. 复制边界：`HSR` 模式需满足 `SYNC` 或 `SYNCMEM`，并保证日志重放滞后在阈值内；  
3. 存储边界：`Azure NetApp Files` AzAcSnap 需验证最新快照可用于恢复回放；  
4. 并发边界：同一景观同时故障波次受限，避免运维资源争抢；  
5. 审批边界：Tier-0 生产 SID 接管与跨区域 DR 需双负责人批准。  

若任一边界缺失，切换动作将从“恢复手段”转化为“风险放大器”。因此生产级架构应把切换判定抽象成可执行策略守卫，让动作只在证据充分且责任清晰时触发。

## 3）四类企业实现模式

### 3.1 Pattern A（推荐）：ACSS + Pacemaker/STONITH + Azure NetApp Files AzAcSnap + Monitor 预切换守卫

Pattern A 的核心是“确定性前置判定 + 受控执行”。`ACSS` 负责维护 SAP 资源拓扑、依赖关系和运维基线；`Pacemaker` 负责资源编排与状态机管理；`STONITH` 负责失效节点隔离；`Azure NetApp Files` AzAcSnap 提供应用一致性快照与可验证恢复锚点；预切换守卫统一评估复制、时延、并发与审批条件。

该模式在事件时序上清晰分层：先验证围栏，再验证复制，再验证快照，再验证并发，再验证审批，最后才允许执行 takeover。任何一步不满足即阻断并给出可追溯原因，避免“边切边判断”的不确定操作。

在组织协同上，Pattern A 也更适合大型企业：Basis 团队、平台 SRE、存储团队、业务负责人与财务控制人可基于同一证据面板决策，减少跨团队争论和重复确认。

### 3.2 Pattern B：SIOS / Veritas InfoScale 商业高可用套件

Pattern B 提供成熟向导和跨平台集成能力，对异构环境整合有一定优势。对于已有长期商业套件投入的组织，可在短期内复用既有流程与人员经验。

其限制在于双控制面运维摩擦：Azure 原生围栏与商业套件围栏并存时，策略一致性与故障归因复杂度上升。许可成本、版本升级窗口和插件兼容性也会在长期运营中持续增加管理负担。

当企业追求“单一事实来源 + 单一审计证据链”时，双控制面的边界差异可能成为治理瓶颈，尤其在季度结账等高压窗口更易放大。

### 3.3 Pattern C：人工 Basis Pager + SSH Runbook 手动切换

Pattern C 可作为早期兜底手段，但在多区域高并发故障场景下稳定性不足。值班工程师需要在短时间内并行查看 `hdbnsutil -sr_state`、`crm_mon`、存储快照与业务队列状态，认知负载高，误判概率随疲劳显著上升。

手动流程的另一个问题是复盘证据离散。命令输出、聊天记录、审批邮件和执行日志分散在不同系统，导致后续审计与改进周期拉长，难以形成标准化持续优化。

### 3.4 Pattern D（反模式）：无围栏自动脚本或瞬时网络抖动触发盲切

Pattern D 常见于“只看探针不看复制”的简化脚本：探针抖动即切换，未验证 `STONITH` 状态、未校验 `HSR` 延迟、未检查快照可用性。该路径最危险的后果是双主写入冲突和账务不一致，修复成本远高于一次受控延迟切换。

即便未发生数据破坏，该反模式也常引发多小时恢复窗口，因为错误切换会触发额外重启、缓存重建和事务校验，业务感知停机时间被显著拉长。

## 4）参考架构分层

建议采用六层解耦设计：  
1. 拓扑治理层：`ACSS` 统一记录 SID、实例、节点与依赖关系；  
2. 高可用控制层：`Pacemaker` 管理资源状态，`STONITH` 负责强制隔离；  
3. 数据连续性层：`HSR` 复制状态与日志滞后监测；  
4. 存储保护层：`Azure NetApp Files` AzAcSnap 快照与恢复可行性验证；  
5. 预切换守卫层：策略引擎输出 `403/422/429/202/200` 决策；  
6. 可观测与审计层：`Azure Monitor for SAP Solutions` 汇聚证据并驱动复盘。  

通过分层职责，系统可以把“是否允许切换”与“如何执行切换”分离，防止执行链路在证据不足时被强行触发。每次故障处置应生成唯一关联 ID，串联遥测、审批、命令与结果，确保后续可重演。

## 5）12 维对比矩阵

| 维度 | Pattern A（ACSS + Pacemaker + STONITH + ANF AzAcSnap） | Pattern B（SIOS / Veritas InfoScale 商业套件） | Pattern C（人工 Basis SSH 切换） | Pattern D（无围栏盲切脚本） |
|---|---|---|---|---|
| 1. 围栏隔离确定性 | 围栏武装状态可持续校验且失败即阻断切换流程 | 提供围栏能力但与云原生围栏协同复杂度较高 | 手工核验围栏状态易受疲劳和时序误差影响 | 围栏缺失或弱化导致冲突写入风险显著放大 |
| 2. HSR 模式一致性 | 复制模式与滞后阈值受守卫强制约束执行 | 可支持校验但策略分布在多控制面维护繁重 | 依赖人工读取状态输出难以稳定一致判断 | 忽略复制约束常在切换后暴露数据错位问题 |
| 3. 快照恢复可验证性 | AzAcSnap 证据链完整且恢复演练可持续自动化 | 具备快照链路但跨工具回放证据拼接成本高 | 快照存在但恢复验证经常延后到事件之后 | 缺少快照验证导致回退路径成功率不可预测 |
| 4. 预切换决策透明度 | 每次判定均输出可解释状态码与阻断原因 | 判定逻辑较完善但内部可见性依赖定制深度 | 判定依据分散在个人经验与临时命令组合 | 决策黑箱化导致故障归因和问责非常困难 |
| 5. 并发故障波次韧性 | 并发节流策略前置可稳定控制景观切换压力 | 并发能力可扩展但成本和调优复杂度同步上升 | 多波次场景下人工调度容易出现资源争抢 | 并发盲切会触发级联故障并扩大停机范围 |
| 6. 审批链路可审计性 | 双负责人批准机制结构化固化且全程可追溯 | 可接审批流程但证据统一归档通常需额外开发 | 审批常依赖口头或即时消息缺乏强证据 | 无审批门禁导致高风险动作可被单点触发 |
| 7. 运维复杂度可控性 | 统一控制面减少跨工具切换并简化值班压力 | 双平面运维导致升级与排障路径更冗长复杂 | 人工 runbook 维护成本高且知识传承困难 | 初期看似简单但长期事故处理复杂度最高 |
| 8. 合规与审计适配性 | 审计字段前置设计支持监管抽检与内部稽核 | 合规能力可配但本地化映射工作量持续存在 | 审计材料通常事后补录难满足时效要求 | 合规证据缺失使监管处罚风险显著上升 |
| 9. 恢复时间稳定性 | 受控切换减少抖动并提高 MTTR 可预测性 | 恢复能力较强但依赖外部组件联动质量 | 恢复时间受人员状态与经验波动影响较大 | 错误切换后恢复时间常呈倍数级增长 |
| 10. 数据一致性风险 | 双主风险被围栏与复制守卫联合显著压低 | 可降低风险但跨套件一致性策略维护成本高 | 手工流程易遗漏边界条件导致一致性隐患 | 双主冲突概率最高且修复代价最重 |
| 11. 持续改进可操作性 | 复盘数据可直接回灌阈值实现闭环优化 | 平台分析能力强但改进落地链路较长 | 改进经验分散难转化为标准化策略模板 | 失败经验难沉淀导致同类问题重复发生 |
| 12. 三年综合 TCO | **$1.800M (1.00x)**，稳定与成本平衡最佳 | **$3.330M (1.85x)**，许可与双控制面成本偏高 | **$3.960M (2.20x)**，人工与停机成本持续累积 | **$5.400M (3.00x)**，数据风险与事故成本最高 |

## 6）推荐结论与反模式警示

Pattern A 是 Mission-Critical SAP 场景的首选，因为它把切换动作置于确定性证据门禁之后。该设计允许在必要时快速切换，但拒绝在证据不足时冒险切换，从根本上降低账务损坏与长停机风险。

反模式警示：任何“先切换后补证”的策略都不应进入 Tier-0 生产。尤其在 `STONITH` 未武装或复制模式不满足条件时，自动脚本执行应被严格禁止。

在集团级运维治理中，建议把切换门禁纳入统一变更管控：把每次 `403/422/429/202/200` 结果自动归档到同一事件工单，并附上复制状态快照、围栏状态证明、快照可恢复性证明与审批记录。这样可以让不同区域的值班团队在同一事实基线上协作，减少“口头确认”造成的信息偏差与重复操作。

此外，建议将关键阈值与业务日历联动管理。例如在月结、季结、促销节点前，提前收紧并发切换上限并提高审批要求；在常规低峰窗口则保持标准阈值，以兼顾稳态效率与高峰稳健性。通过“业务节奏驱动门禁参数”的治理方式，可显著降低关键时段的人为冒进风险。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

Day 0：完成 HA 资产盘点与边界建模，确认 SID 分级、节点角色、围栏配置、复制模式、快照策略与审批责任矩阵。  
Day 1：上线守卫策略与可观测链路，将 `Pacemaker`、`STONITH`、`HSR`、AzAcSnap 状态统一接入监控并绑定状态码决策。  
Day 2：执行切换演练与回滚演练，按月度窗口校验阈值有效性、审批时延与恢复质量，形成持续改进闭环。  

建议将演练分为三类：常规 AZ 演练、跨区域 DR 演练、月结冻结窗口演练。三类演练覆盖不同风险曲线，可避免只在低压场景“演练通过”却在高压场景失效。

为了避免演练流于形式，建议为每类演练设置强制验收口径：常规 AZ 演练必须验证应用连接重建时延与事务补偿一致性；跨区域 DR 演练必须验证数据回放窗口和回切流程；冻结窗口演练必须验证审批链路在高压时段仍能按时闭环。所有演练都要留下可机读证据，便于季度审计抽检与年度治理评估。

在组织落地层面，还应同步建设“角色到职责”的值班地图：Basis、平台、网络、存储、业务与财务控制角色要明确主责、备责与升级触发条件。通过标准化升级路径，可以在故障扩大前完成责任转接，避免关键动作因等待确认而延迟。

## 8）架构师决策问答（Q1–Q6）

Q1: 为何 `stonith_fencing_armed=False`、`split_brain_dual_primary=True` 或 `anf_azacsnap_verified=False` 直接返回 `403`？  
A1: 这些属于不可妥协的安全前提，任何一项失败都意味着切换基础不成立。继续执行将显著放大数据损坏与恢复复杂度。  

Q2: 为何 `hsr_replication_mode` 不在 `SYNC/SYNCMEM` 时返回 `422`？  
A2: 同步语义不满足时，切换后 RPO 无法保证。只有明确 DR 例外批准时才允许进入下一步，并需附加治理记录。  

Q3: 为何 `hsr_log_replay_lag_sec > 2.0` 或 `secondary_rowstore_preload_pct < 85.0` 也返回 `422`？  
A3: 日志滞后与预加载不足都会增加切换后恢复抖动。阈值门禁可提前暴露风险，避免在业务高峰承受不确定后果。  

Q4: 为何 `active_landscape_failovers > max_concurrent_failovers` 或冻结窗口无应急批准时返回 `429`？  
A4: 并发故障波次过高会导致运维与审批链路拥塞，冻结窗口下无应急批准会放大财务期间风险，必须节流。  

Q5: 何时触发 `202` 等待审批？  
A5: 当 `sap_sid_tier0_prd=True` 或 `cross_region_dr_switchover=True` 且未同时获得 Basis 负责人和财务控制人批准时，返回 `202`。  

Q6: 如何使用 `403/422/429/202/200` 走势优化运维？  
A6: 应按周统计状态占比、审批时延、回滚成功率、重放一致率与业务恢复时长。若 `422` 与 `202` 连续两周抬升，应暂停扩圈并先修复根因。  

补充建议：将季度健康目标拆为 `99.95%` 可用性、`<30` 分钟恢复、`100%` 审批留痕、`0` 次双主冲突四项硬指标，并按月公开追踪进展。

补充量化治理项：建议同时追踪 `P95` 切换前判定耗时（目标 `<180` 秒）、审批闭环中位时长（目标 `<12` 分钟）、演练覆盖率（目标 `>=95%`）、以及冻结窗口异常返工率（目标 `<1.5%`）。当任一指标连续 `3` 周偏离目标，应触发专项整改并冻结新增自动化策略发布。

补充执行纪律项：建议设定“每周不少于 `2` 次小演练、每月不少于 `1` 次跨区域演练、每季度不少于 `1` 次全链路审计回放”三层频率门槛，确保策略门禁不是文档条款，而是持续可验证的运营能力。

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


class SapS4HanaHaPacemakerFailoverGuard:
    """Deterministic guard for SAP S/4HANA HA pre-failover decisions."""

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

    @staticmethod
    def _require_mode(name: str, value: str) -> None:
        if not isinstance(value, str):
            raise TypeError(f"{name} must be str")

    def evaluate(
        self,
        *,
        stonith_fencing_armed: bool,
        split_brain_dual_primary: bool,
        anf_azacsnap_verified: bool,
        hsr_replication_mode: str,
        explicit_dr_async_override: bool = False,
        hsr_log_replay_lag_sec: float = 0.0,
        max_hsr_lag_sec: float = 2.0,
        secondary_rowstore_preload_pct: float = 100.0,
        min_preload_pct: float = 85.0,
        active_landscape_failovers: int = 0,
        max_concurrent_failovers: int = 2,
        period_close_freeze_active: bool = False,
        sev1_emergency_override: bool = False,
        sap_sid_tier0_prd: bool = False,
        cross_region_dr_switchover: bool = False,
        basis_lead_approved: bool = False,
        finance_controller_approved: bool = False,
    ) -> Decision:
        self._require_bool("stonith_fencing_armed", stonith_fencing_armed)
        self._require_bool("split_brain_dual_primary", split_brain_dual_primary)
        self._require_bool("anf_azacsnap_verified", anf_azacsnap_verified)
        self._require_mode("hsr_replication_mode", hsr_replication_mode)
        self._require_bool("explicit_dr_async_override", explicit_dr_async_override)
        self._require_float("hsr_log_replay_lag_sec", hsr_log_replay_lag_sec)
        self._require_float("max_hsr_lag_sec", max_hsr_lag_sec)
        self._require_float("secondary_rowstore_preload_pct", secondary_rowstore_preload_pct)
        self._require_float("min_preload_pct", min_preload_pct)
        self._require_int("active_landscape_failovers", active_landscape_failovers)
        self._require_int("max_concurrent_failovers", max_concurrent_failovers)
        self._require_bool("period_close_freeze_active", period_close_freeze_active)
        self._require_bool("sev1_emergency_override", sev1_emergency_override)
        self._require_bool("sap_sid_tier0_prd", sap_sid_tier0_prd)
        self._require_bool("cross_region_dr_switchover", cross_region_dr_switchover)
        self._require_bool("basis_lead_approved", basis_lead_approved)
        self._require_bool("finance_controller_approved", finance_controller_approved)

        if explicit_dr_async_override and not cross_region_dr_switchover:
            raise ValueError("explicit DR async override requires cross-region DR switchover context")

        if (basis_lead_approved != finance_controller_approved) and (
            sap_sid_tier0_prd or cross_region_dr_switchover
        ):
            raise ValueError("tier-0 PRD takeover or cross-region DR requires both approvals together")

        if (not stonith_fencing_armed) or split_brain_dual_primary or (not anf_azacsnap_verified):
            return Decision(
                403,
                "BLOCK_FENCING_OR_SPLIT_BRAIN_OR_SNAPSHOT",
                "STONITH is not armed, split-brain dual-primary is detected, or ANF AzAcSnap verification failed.",
            )

        if (
            (hsr_replication_mode not in {"SYNC", "SYNCMEM"} and not explicit_dr_async_override)
            or hsr_log_replay_lag_sec > max_hsr_lag_sec
            or secondary_rowstore_preload_pct < min_preload_pct
        ):
            return Decision(
                422,
                "REJECT_REPLICATION_OR_PRELOAD_CONDITION",
                "HSR mode, replay lag, or secondary preload condition does not satisfy pre-failover policy.",
            )

        if (
            active_landscape_failovers > max_concurrent_failovers
            or (period_close_freeze_active and not sev1_emergency_override)
        ):
            return Decision(
                429,
                "THROTTLE_FAILOVER_WAVE_OR_FREEZE_WINDOW",
                "Concurrent failover pressure is too high or period-close freeze is active without Sev1 override.",
            )

        if (sap_sid_tier0_prd or cross_region_dr_switchover) and not (
            basis_lead_approved and finance_controller_approved
        ):
            return Decision(
                202,
                "ESCALATE_DUAL_APPROVAL_REQUIRED",
                "Tier-0 PRD takeover or cross-region DR switchover requires dual Basis and Finance approval.",
            )

        return Decision(
            200,
            "APPROVE_ZERO_LAG_FENCED_TAKEOVER",
            "Pre-failover checks passed with fenced control, replication readiness, and governance approvals.",
        )


if __name__ == "__main__":
    guard = SapS4HanaHaPacemakerFailoverGuard()

    f1 = guard.evaluate(
        stonith_fencing_armed=False,
        split_brain_dual_primary=False,
        anf_azacsnap_verified=True,
        hsr_replication_mode="SYNC",
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        stonith_fencing_armed=True,
        split_brain_dual_primary=False,
        anf_azacsnap_verified=True,
        hsr_replication_mode="ASYNC",
        hsr_log_replay_lag_sec=3.0,
        secondary_rowstore_preload_pct=90.0,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        stonith_fencing_armed=True,
        split_brain_dual_primary=False,
        anf_azacsnap_verified=True,
        hsr_replication_mode="SYNC",
        hsr_log_replay_lag_sec=0.5,
        secondary_rowstore_preload_pct=90.0,
        active_landscape_failovers=3,
        max_concurrent_failovers=2,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        stonith_fencing_armed=True,
        split_brain_dual_primary=False,
        anf_azacsnap_verified=True,
        hsr_replication_mode="SYNCMEM",
        hsr_log_replay_lag_sec=0.3,
        secondary_rowstore_preload_pct=95.0,
        sap_sid_tier0_prd=True,
        basis_lead_approved=False,
        finance_controller_approved=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        stonith_fencing_armed=True,
        split_brain_dual_primary=False,
        anf_azacsnap_verified=True,
        hsr_replication_mode="SYNC",
        hsr_log_replay_lag_sec=0.4,
        secondary_rowstore_preload_pct=92.0,
        active_landscape_failovers=1,
        max_concurrent_failovers=2,
        sap_sid_tier0_prd=False,
        cross_region_dr_switchover=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            stonith_fencing_armed=1,
            split_brain_dual_primary=False,
            anf_azacsnap_verified=True,
            hsr_replication_mode="SYNC",
        )
        raise AssertionError("bool rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            stonith_fencing_armed=True,
            split_brain_dual_primary=False,
            anf_azacsnap_verified=True,
            hsr_replication_mode="SYNC",
            hsr_log_replay_lag_sec=float("nan"),
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            stonith_fencing_armed=True,
            split_brain_dual_primary=False,
            anf_azacsnap_verified=True,
            hsr_replication_mode="SYNC",
            cross_region_dr_switchover=True,
            basis_lead_approved=True,
            finance_controller_approved=False,
        )
        raise AssertionError("dual-approval invariant not triggered")
    except ValueError:
        pass

    print("SapS4HanaHaPacemakerFailoverGuard: all assertions passed.")
```

## 10）策略输入与决策输出样例（JSON）

```json
{
  "request_id": "sap-ha-wave-2026-12-05-01",
  "stonith_fencing_armed": true,
  "split_brain_dual_primary": false,
  "anf_azacsnap_verified": true,
  "hsr_replication_mode": "SYNCMEM",
  "explicit_dr_async_override": false,
  "hsr_log_replay_lag_sec": 0.7,
  "max_hsr_lag_sec": 2.0,
  "secondary_rowstore_preload_pct": 91.0,
  "min_preload_pct": 85.0,
  "active_landscape_failovers": 1,
  "max_concurrent_failovers": 2,
  "period_close_freeze_active": true,
  "sev1_emergency_override": true,
  "sap_sid_tier0_prd": true,
  "cross_region_dr_switchover": false,
  "basis_lead_approved": false,
  "finance_controller_approved": false,
  "expected_status_code": 202,
  "expected_decision": "ESCALATE_DUAL_APPROVAL_REQUIRED"
}
```

## 11）审计与可观测性查询（KQL）

```kql
let lookback = 24h;
SapS4HanaHaFailoverGuard_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(SapSid) and isnotempty(FailoverCorrelationId)
| project
    TimeGenerated,
    SapSid = tostring(SapSid),
    FailoverCorrelationId = tostring(FailoverCorrelationId),
    StatusCode,
    Decision,
    HsrReplicationMode,
    HsrLogReplayLagSec,
    SecondaryRowstorePreloadPct,
    ActiveLandscapeFailovers
| join kind=fullouter (
    SapInfraRuntimeTelemetry_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(SapSid) and isnotempty(FailoverCorrelationId)
    | project
        SapSid = tostring(SapSid),
        FailoverCorrelationId = tostring(FailoverCorrelationId),
        StonithFencingArmed = tobool(StonithFencingArmed),
        AnfAzAcSnapVerified = tobool(AnfAzAcSnapVerified),
        PacemakerClusterHealth = tostring(PacemakerClusterHealth),
        MonitorEventSeverity = tostring(MonitorEventSeverity),
        TelemetryTimeGenerated = TimeGenerated
) on SapSid, FailoverCorrelationId
| project-away SapSid1, FailoverCorrelationId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend ReplayLagSec = todouble(HsrLogReplayLagSec)
| extend PreloadPct = todouble(SecondaryRowstorePreloadPct)
| extend ConcurrentFailovers = toint(ActiveLandscapeFailovers)
| extend ClusterHealth = coalesce(PacemakerClusterHealth, "UNKNOWN")
| extend EventSeverity = coalesce(MonitorEventSeverity, "UNKNOWN")
| summarize
    TotalEvaluations = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95ReplayLagSec = percentile(ReplayLagSec, 95),
    P95PreloadPct = percentile(PreloadPct, 95),
    P95ConcurrentFailovers = percentile(ConcurrentFailovers, 95)
    by bin(TimeGenerated, 30m), DecisionText, ClusterHealth, EventSeverity
| order by TimeGenerated desc
```

## 12）Mermaid：预切换守卫主流程

```mermaid
flowchart LR
    A[ACSS Landscape Topology] --> B[Pacemaker Resource State]
    B --> C[STONITH Fence Validation]
    C --> D[HSR Mode and Lag Validation]
    D --> E[Azure NetApp Files AzAcSnap Check]
    E --> F[SapS4HanaHaPacemakerFailoverGuard]
    F --> G{Status Code}
    G -- 200 --> H[Execute Fenced Takeover]
    G -- 202 --> I[Dual Approval Queue]
    G -- 403 or 422 or 429 --> J[Block, Fix, or Throttle]
    I --> H
```

## 13）Mermaid：跨区域 DR 与回滚闭环

```mermaid
flowchart TD
    A[Primary Zone Degradation] --> B[Cross-Region DR Candidate]
    B --> C[Replication and Snapshot Guard]
    C --> D{Approval and Capacity Ready}
    D -- Yes --> E[Promote Secondary and Repoint Services]
    D -- No --> F[Hold and Continue Controlled Degradation]
    E --> G[Post-Cutover Validation]
    G --> H{Validation Pass}
    H -- Yes --> I[Close Incident]
    H -- No --> J[Trigger Rollback Plan]
```

## 14）Mermaid：月结冻结窗口治理节奏

```mermaid
flowchart LR
    A[Period-Close Freeze Calendar] --> B[Failover Guard Policy Snapshot]
    B --> C[Sev1 Override Review]
    C --> D[CAB Decision]
    D --> E[Controlled Action Execution]
    E --> F[Audit Evidence Archive]
    F --> A
```

## 15）选型决策树与 ROI 评估框架

第一层看业务关键度：若 SID 属于 Tier-0 主账链路，必须优先选择具备围栏硬约束与双审批门禁的方案。第二层看故障复杂度：若存在跨区域复制、共享存储与多系统耦合，应优先选择可验证守卫而非人工经验。第三层看组织成熟度：若值班体系跨时区且交接频繁，需优先构建结构化证据链与标准回滚模板。

ROI 建模建议采用“停机损失避免 + 误切换损失避免 + 运维效率提升 - 平台与治理成本”。停机损失可按业务高峰每小时价值估算，误切换损失可按历史恢复工时与账务修复成本估算，效率收益可按值班与专家工时节省估算。平台成本应覆盖计算、存储、监控、演练与审计运营。

建议把 ROI 结果按生产季节波动分层：季末结账期、供应链高峰期、常规期分别建模。不同阶段对恢复速度与风险容忍度不同，分层决策能显著提升预算使用效率。

实践中还应把“不可逆损失避免值”单独建模。对于 Tier-0 财务与供应链联动场景，一次双主冲突的后续影响通常超过单次停机损失，应单列“账务回补与稽核追溯成本”“监管问询与合规处罚风险准备”“品牌与客户履约补偿成本”三类项，避免在 ROI 评估中被平均化处理后低估风险。

在决策树的终端节点，建议增加“证据完整度评分”。当拓扑证据、复制证据、快照证据、审批证据任一低于门槛时，即使名义成本更低也不应进入生产。该评分机制能够抑制短期成本导向导致的高风险选型偏差。

## 16）三年 TCO 与敏感性分析

### 16.1 三年 TCO 基线（USD）

| Pattern | ACSS + Pacemaker STONITH + Azure NetApp Files AzAcSnap Pre-Failover Guard | HSR Zero-Lag Validation, Basis Automation & Monitor for SAP SRE | Third-Party HA Suite Licensing (SIOS / Veritas InfoScale) & Dual-Plane Ops | Split-Brain Recovery, Ledger Reconciliation & Extended Outage Loss | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.680M | $0.540M | $0.320M | $0.260M | **$1.800M (1.00x)** |
| Pattern B | $0.620M | $0.480M | $1.860M | $0.370M | **$3.330M (1.85x)** |
| Pattern C | $0.520M | $0.960M | $0.640M | $1.840M | **$3.960M (2.20x)** |
| Pattern D | $0.480M | $0.340M | $0.220M | $4.360M | **$5.400M (3.00x)** |

### 16.2 敏感性分析（复制滞后、预加载比例与并发切换压力）

当 `hsr_log_replay_lag_sec` 接近 `2.0` 阈值时，切换后数据一致性风险明显上升。  
当 `secondary_rowstore_preload_pct` 接近 `85.0` 下限时，接管后性能抖动与恢复时长会显著增加。  
当 `active_landscape_failovers` 接近并发上限时，运维与审批链路拥塞概率增大。  
当冻结窗口与高危事件叠加且缺少应急批准时，恢复动作会受到治理瓶颈约束。  

因此，应把复制质量、存储恢复、并发容量与审批时效作为联动指标观察。任意两项连续恶化两周，应暂停放量并优先修复根因后再恢复扩圈。

建议额外评估“阈值漂移敏感性”：当监控采样间隔变化、业务峰值结构变化或基础设施版本升级导致指标分布漂移时，原有阈值可能出现误报与漏报并存。应通过季度回放校准把 `2.0` 秒滞后阈值、`85.0%` 预加载阈值与并发上限动态重估，并在变更前执行灰度验证，避免策略突变影响生产稳定性。

## 17）五步落地指南

第一步，基于 `ACSS` 完成 SID 分级、依赖拓扑与责任矩阵固化。  
第二步，落地 `Pacemaker` + `STONITH` 围栏校验与 `Azure NetApp Files` AzAcSnap 证据检查。  
第三步，接入 `Azure Monitor for SAP Solutions` 并统一守卫状态码输出。  
第四步，建立 Tier-0 与跨区域场景双审批机制和标准回滚剧本。  
第五步，按月执行演练、按周复盘、按季审计，持续优化阈值与流程。  

每一步都必须绑定可量化验收指标与责任人，确保故障响应从“经验驱动”转为“证据驱动”。

## 18）Good fit vs Not for 总结

**Good fit：** 适合运行 Mission-Critical SAP 主账业务、对数据一致性和停机窗口高度敏感的企业；适合需要把围栏、复制、快照、审批统一到单一治理闭环的组织；适合追求可审计可回滚的长期稳定运营团队。  

**Not for：** 不适合只求快速搭建且缺少治理预算的项目；不适合拒绝围栏硬约束与双审批门禁的运行模式；不适合把自动脚本直接暴露给核心生产切换动作的团队。  

总体结论：在 SAP S/4HANA 高可用选型中，优先构建“可验证前置守卫 + 受控执行 + 完整证据链”的体系，才能在保障恢复速度的同时守住数据一致性与财务可信性。

长期看，企业应把该体系从“故障时可用”升级为“日常可演练、可审计、可持续优化”的运营能力。只有把技术门禁、组织责任、业务节奏和审计证据整合为统一机制，才能在复杂高压场景下稳定兑现高可用承诺。
