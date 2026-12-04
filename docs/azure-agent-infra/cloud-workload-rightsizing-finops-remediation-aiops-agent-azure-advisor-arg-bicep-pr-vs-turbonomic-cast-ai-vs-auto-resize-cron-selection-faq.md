# 云工作负载智能降配与 IaC 优先 FinOps 治理选型 FAQ

## 1）执行摘要

本指南聚焦企业多订阅云工作负载降配场景：在 `180` 个 Azure Landing Zone 订阅中治理 `42,000` 个 VM、AKS、数据库与 PTU 资源，年度云支出约 `$64M`。目标是在不触发 IaC 漂移、月末 P99 抖动和承诺浪费的前提下，消除 `28%` 过配浪费。

推荐 Pattern A：`Azure Advisor` + `Resource Graph` + `FOCUS` 成本口径 + `Bicep`/Terraform what-if 校验 + Foundry 代理生成 PR。该模式将观测、决策、变更、审计统一到代码化流程，避免“脚本直改资源”导致反复回滚。

对比显示 Pattern A 三年 TCO 为 **`$1.640M (1.00x)`**，低于 Pattern B `$2.280M (1.39x)`、Pattern C `$2.493M (1.52x)` 与 Pattern D `$3.182M (1.94x)`。差值主要来自承诺浪费控制、事故储备下降与人力返工减少。

关键结论：FinOps 优化在企业生产中必须是 IaC 优先、可回滚、可审计的工程能力，而不是一次性改配置活动。只有持续治理闭环，节省才能稳定兑现。

## 2）业务场景与问题边界

典型企业云环境存在“建议多、落地慢、回滚多”三类问题。建议层面，`Azure Advisor` 给出大量降配信号，但若缺少业务上下文和 SLO 约束，团队难以直接执行。落地层面，手工修改常绕过 IaC，导致后续流水线回写冲突。回滚层面，未考虑峰值窗口会触发月末性能告警。

本方案把治理边界划分为五层：遥测采样层、建议汇聚层、策略判定层、IaC PR 变更层、发布验证层。每层均要求可追踪证据，确保每条降配建议都能回答“为何降、如何降、何时降、谁批准、何时回滚”。

在多业务单元组织中，还需处理承诺计划约束。若降配忽略 RI/Savings Plan 承诺结构，短期成本下降可能被承诺浪费抵消。治理策略应同时优化运行成本与承诺兑现率，避免指标互相打架。

建议将变更风险分级：Tier-1 有状态生产资源必须进入服务负责人审批，其余资源可自动化执行并批量合并。风险分级后再映射不同发布节奏，可在效率和稳态之间取得平衡。

同时应坚持 `FOCUS` 口径统一，防止不同团队使用不同成本定义造成“节省数字看似一致、口径实际不一致”的汇报偏差。

在 AKS 场景下，降配不仅是节点 SKU 数字变化，还涉及滚动驱逐与工作负载可用性。建议把 `maxSurge`、`maxUnavailable` 与 `PodDisruptionBudget` 联动校验：当业务服务的最小副本数与可用区分布无法承受并行驱逐时，策略层必须自动降并发并改为分批队列；同时把 drain 超时、重调度失败率、节点重建时延纳入发布门禁，避免“账单下降但可用性抖动”。

数据库类资源（Azure Database for PostgreSQL、Azure SQL Database、SQL Server on VM）降配更要关注缓存热态损失。实例从高规格降到低规格后，缓冲池命中率会在 `10` 至 `40` 分钟内下滑，读放大导致磁盘 IOPS 突刺并触发 burst-credit 耗尽，进而拉高 P99/P999 查询延迟。建议在策略引擎中引入“冷缓存恢复窗口”与“IOPS 信用下限”双阈值，若预测恢复窗口超过业务容忍时间则不进入自动合并。

对于 AI 推理型工作负载，PTU 与 PAYG 的溢出路径也应纳入同一决策面。若月内峰值主要集中在固定促销时段，优先使用 PTU 基座并允许短时 PAYG spillover；若负载方差极高且峰值不可预测，可提高 PAYG 比例但必须附带预算闸门和告警上限。这样才能避免“为了节省计算而把模型延迟风险转移到业务高峰”。

## 3）四类企业实现模式

### 3.1 Pattern A（推荐）：Azure Advisor + Resource Graph + FOCUS + IaC PR

Pattern A 以 `Azure Advisor` 建议为入口，结合 `Resource Graph` 资产元数据和 `FOCUS` 成本事实表做优先级排序，再由 Foundry 代理生成 `Bicep`/Terraform PR 并执行 what-if 验证。对 Tier-1 资源启用服务负责人 HITL 门禁。

该模式核心优势是“先证据、后变更”：每次改动都包含观测窗口、峰值冗余、承诺影响和回滚路径。对审计和运营团队而言，变更语义与财务语义可在同一主键上回放。

在工程实现上，Pattern A 应把建议主键与代码主键对齐：`recommendation_id` 映射 PR 标签，`subscription_id` 映射部署作用域，`policy_version` 映射策略快照。这样在故障复盘时可以直接回答“哪条建议在何时、由哪版策略、通过何种证据被执行”，并把故障成本回写到同一条优化事件中，形成可度量的学习闭环。

### 3.2 Pattern B：Turbonomic / CAST AI 商业优化套件

Pattern B（`Turbonomic` / `CAST AI`）在自动化降配、集群打包和资源调优方面能力成熟，尤其适合快速覆盖大量计算节点。但在 IaC 主导企业中，若直接 API 改资源而不回写代码，会引发状态偏移和流水线反复覆盖。

因此采用 Pattern B 时，应同步建设 GitOps 回写桥接，把平台建议转换为 `Bicep`/Terraform PR，而不是直接执行。否则短期节省会被反复回滚与故障处置吞噬。

如果企业已经购买 Turbonomic 或 CAST AI，也不应简单二选一。更稳妥的做法是将其作为“建议侧加速器”：平台负责候选建议发现与优先级评分，最终执行仍通过 IaC PR 与 what-if 门禁。该组合模型能够保留商业平台在优化算法上的优势，同时避免直接变更造成的状态漂移和审计断链。

### 3.3 Pattern C：命令式脚本自动降配

Pattern C 依赖 `az vm resize`、`az aks nodepool update` 等命令式作业，部署速度快但治理稳定性弱。若仅看 `7` 天均值而不看 `30` 天 P99 峰值，极易在月末关键窗口出现容量不足。

同时脚本改动通常不经过 `Bicep`/Terraform what-if 审查，造成 IaC 漂移和状态冲突。团队会陷入“脚本改完 -> 管道改回 -> 再次修改”的循环，运营效率持续下降。

此外，命令式脚本常缺少“承诺结构感知”。例如某些 VM 族仍在 RI 覆盖期内，脚本按即时利用率降配后会削弱承诺利用率，导致月末出现“运行账单下降但承诺浪费上升”的逆向结果。没有 FOCUS 成本映射与承诺偏移阈值时，这类反向损耗很难在变更前被识别。

### 3.4 Pattern D（反模式）：季度 CSV 人工推进

Pattern D 以季度导出报表和邮件推动为主，执行实现率低、时效差、证据链弱。建议通常在真正执行前已过时，且无法支撑高频资源变化场景。

人工流程还会放大协作成本：分析师、业务负责人、平台工程师反复沟通同一建议，最终节省兑现率偏低，组织信任下降。

从组织行为角度看，Pattern D 还会让优化责任被“流程化稀释”：每个团队都认为自己完成了表格动作，但没有任何系统对“建议是否真正落地并持续生效”负责。长期结果是节省数字难以复现，季度汇报与实际账单偏差持续扩大。

## 4）参考架构分层

建议采用六层解耦：数据采集层、建议融合层、策略判定层、IaC 变更层、发布门禁层、运营审计层。各层通过标准事件契约交互，杜绝跨层自由改写。

关键主键建议为 `recommendation_id + subscription_id + policy_version`，并贯穿 `Azure Advisor`、`Resource Graph`、`FOCUS` 和 PR 流水线。这样可以在成本、性能、审批三条轴线上进行统一回放。

策略判定层应同时检查 `30` 天观测窗口、P99 余量、RI/Savings Plan 承诺变化与 Tier-1 标签。只有多维条件同时满足，才允许进入自动化变更队列。

在组织治理上，应由 FinOps、平台、业务三方共同维护阈值字典，并在月度复盘中更新。阈值治理若缺席，系统会在“过度保守”与“过度激进”之间摆动。

建议在高峰前执行模拟演练，验证 `Bicep` what-if、回滚模板、审批链路、告警联动是否全部可用，确保变更窗口可控。

为降低 IaC 并发冲突，Terraform 应启用远程状态锁（如 Blob lease）并设置可观测的锁等待上限；Bicep 则建议使用 Deployment Stacks 管理资源集合边界，避免“部分资源被脚本改动、部分资源由模板声明”导致的漂移盲区。状态锁失败、Stack 漂移和审批超时都应作为阻断条件写入同一策略引擎，而不是由不同团队各自处理。

在财务侧，建议将 FOCUS 1.0 的 `effective_cost`、`amortized_commitment_cost` 与 `usage_quantity` 按资源标签回写到 chargeback 模型，形成“技术变更 -> 成本归因 -> BU 账单分摊”的可核对链路。只有做到成本口径与执行口径一致，业务部门才会接受自动化降配带来的预算再分配。

## 5）12 维对比矩阵

| 维度 / Dimension | Pattern A: Advisor + ARG + IaC PR Guard | Pattern B: Turbonomic / CAST AI Suite | Pattern C: Imperative Auto-Resize Script | Pattern D: Quarterly CSV and Email Campaign |
|---|---|---|---|---|
| 1) 建议可信度 | Azure Advisor+30天P99+ARG标签三重校验，建议误报率可控 | Turbonomic/CAST AI 评分强，但需映射企业标签规则 | 7天均值脚本判定，峰值上下文覆盖不足 | 季度快照建议滞后，执行时点偏差大 |
| 2) IaC 一致性 | Bicep/Terraform what-if 全量通过后才允许合并 | 若直改 API 会漂移，需额外 GitOps 回写桥 | 命令式改动默认绕过 IaC，漂移概率高 | 人工清单执行缺少代码基线约束 |
| 3) SLO 安全余量 | 要求降配后 P99 余量 `>=20%` 且月末窗口复核 | 平台可设保护阈值，需企业自定义业务边界 | 常忽略月末峰值，P99 余量易跌破阈值 | 无持续监测，异常常在上线后暴露 |
| 4) 承诺计划保护 | RI/SavingsPlan 偏移 `<=3.0%` 才可发布 | 平台支持成本优化，但承诺映射需定制 | 脚本常只看当期成本，忽略承诺结构 | 人工估算粗糙，承诺浪费难被及时发现 |
| 5) 跨订阅规模化 | `180` 订阅统一主键与策略模板分层执行 | 商业平台可规模化，但许可证成本上升快 | 脚本跨订阅维护复杂，失败重试开销大 | 人工流程跨团队协作摩擦显著 |
| 6) 审批可追责性 | Tier-1 资源强制服务负责人 HITL 审批留痕 | 平台审批可配，但企业审计对账需补链路 | 工单与脚本分离，责任边界不清晰 | 邮件审批无结构化证据，难追责 |
| 7) 并发执行韧性 | what-if 运行队列上限 `35`，防止队列拥塞雪崩 | 平台弹性较好，但高峰时段费用波动明显 | 自建并发控制薄弱，失败恢复依赖人工 | 并发能力低，批量建议积压严重 |
| 8) 审计回放速度 | recommendation 主键分钟级回放成本与性能证据 | 报告可回放，但跨系统主键对齐耗时 | 依赖脚本版本重放，结果稳定性不足 | 证据散落报表和邮件，回放周期长 |
| 9) Day-2 运维负担 | `1.40 FTE` 平台化运维，周度阈值校准自动执行 | `1.75 FTE` 商业平台运维+适配桥接维护并行 | `2.35 FTE` 脚本维护、失败重试与冲突排查负担重 | `2.90 FTE` 人工收集、沟通、核对与执行成本高 |
| 10) 节省兑现率 | IaC 合并到生产闭环，节省兑现率可持续提升 | 平台自动化高，但受回写流程成熟度影响 | 执行/回滚冲突频繁，兑现率波动大 | 人工推进长期低于目标区间 |
| 11) 运营风险尾部 | 自动门禁+审批链组合，尾部事故概率最低 | 平台能力强但依赖治理集成完整度 | 漂移与峰值误判导致尾部风险偏高 | 高延迟和低执行率导致浪费长期累积 |
| 12) 3-Year TCO | `$0.520M + $0.610M + $0.290M + $0.220M = $1.640M (1.00x)` | `$0.560M + $0.510M + $0.960M + $0.250M = $2.280M (1.39x)` | `$0.440M + $0.780M + $0.240M + $1.033M = $2.493M (1.52x)` | `$0.310M + $0.680M + $0.210M + $1.982M = $3.182M (1.94x)` |

矩阵解读：Pattern A 在治理深度与执行效率之间取得最佳平衡；Pattern B 适合快速落地但需控制许可与回写成本；Pattern C 与 D 的长期风险与返工成本显著偏高。

## 6）推荐结论与反模式警示

建议优先执行四项治理动作：
- 把 `Azure Advisor` 建议与 `Resource Graph` 资产标签、`FOCUS` 成本口径统一入库。
- 仅允许通过 `Bicep`/Terraform what-if 的变更进入执行阶段。
- 把 RI/Savings Plan 偏移与 P99 余量设为硬门禁。
- 对 Tier-1 生产降配启用服务负责人 HITL。

反模式警示：
- 直接命令式改资源而不更新 IaC。
- 只看平均利用率忽略峰值窗口。
- 只看账单下降忽略承诺浪费。
- 仅靠季度人工推进且无持续验证。

治理目标不是一次性降成本，而是建立可持续、可审计、可回滚的 FinOps 自动化能力。只有这样，节省才不会在下一次发布窗口被反向吞噬。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

Day0：定义资源分级、阈值字典、审批边界与回滚模板。Day1：上线建议融合、策略判定、IaC PR 自动化与 what-if 门禁。Day2：进入稳定运营，执行周度回归、月度节省复盘和季度阈值校准。

建议在 Day1 即接入全链路指标：建议命中率、PR 合并率、回滚率、节省兑现率、承诺偏移率、P99 告警率。指标可观测后，平台才能从“脚本化”升级为“工程化”。

对于多区域环境，可按订阅波次推进，先从低风险订阅试点，再扩展到高风险核心域。分波次能降低首次全量切换的不确定性。

同时要建立变更冻结窗口，避免峰值期叠加高风险改动。冻结期间仅允许通过紧急审批的必要调整，减少业务冲击。

在执行节奏上，建议把 `180` 订阅拆成“试点波次、扩展波次、核心波次”三层推进，每层都要求完成节省兑现、稳定性与回滚演练的门槛复核。对 AKS 集群应优先做 nodepool 级别演练，验证 `maxSurge`、PDB 与镜像拉取带宽在真实业务曲线下可承受；对数据库应在低谷窗口执行一次受控降配回放，观察缓存重热时延和 IOPS 信用恢复曲线后再放量。

## 8）架构师决策问答（Q1–Q6）

Q1：为何必须坚持 IaC 优先而非直接执行降配命令？
A1：在 `42,000` 资源和 `180` 订阅规模下，直接命令式调整会迅速造成漂移。Pattern A 要求每次改动都先通过 `Bicep` what-if，并记录回滚路径。只有代码化变更，才能让节省、稳定性与审计证据在同一链路上成立。

Q2：30 天观测窗口和 P99 余量门禁的价值是什么？
A2：若只看 `7` 天均值，月末峰值或促销窗口会被低估。我们把 `observation_window_days >= 30` 和降配后 `P99 >= 20.0%` 余量写成硬门禁，任何违反都会触发阻断。这样可以把“成本优化”限定在业务可承受边界内。

Q3：如何量化 RI/Savings Plan 承诺影响？
A3：策略层要求 `ri_savings_plan_stranded_delta_pct <= 3.0`，并在每次 PR 中输出承诺变化说明。若偏移超过阈值，即使实时账单下降也不允许自动合并。该机制避免出现“本月省钱、下月承诺浪费回补”的反向结果。

Q4：Turbonomic 与 CAST AI 在企业场景中的优劣如何判断？
A4：`Turbonomic` 和 `CAST AI` 在自动化调优能力上强，适合快速覆盖大规模节点，但若不建设 GitOps 回写桥接，会与 IaC 主线冲突。成本上 Pattern B 为 `$2.280M`，高于 Pattern A `$1.640M`，差额 `0.640M` 主要来自平台许可与适配工程。选择时应评估“自动化速度”与“IaC 一致性”是否同时满足。

Q5：何时必须人工审批，何时可自动合并？
A5：当 `tier1_stateful_or_prod_sku_downsize=True` 时必须服务负责人审批，否则触发 `202` 升级；非 Tier-1 且全部门禁通过可自动合并。并发层面设置 `concurrent_whatif_pr_runs <= 35`，防止 runner 队列拥塞导致验证失真。

Q6：如何判断该平台达到可规模化状态？
A6：建议同时满足 6 项信号并连续 `3` 个周期稳定：节省兑现率持续提升、P99 告警可控、承诺偏移低于 `3.0%`、what-if 通过率高位稳定、回滚率下降、审批时延可预测。若任一指标恶化，应缩小自动化范围并先修复阈值和流程。

补充建议：在每次月结前后分别执行一次回放演练，核验 `30` 天窗口、`20.0%` 余量与 `3.0%` 承诺偏移阈值是否仍然成立，避免季节性负载变化造成策略失配。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class CloudRightsizingDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    recommendation_id: str
    subscription_id: str


class CloudWorkloadRightsizingFinopsIacGuard:
    MIN_OBSERVATION_WINDOW_DAYS = 30
    MAX_RI_STRANDING_DELTA_PCT = 3.0
    MIN_P99_HEADROOM_AFTER_RESIZE_PCT = 20.0
    MAX_CONCURRENT_WHATIF_PR_RUNS = 35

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
    def evaluate_rightsizing(
        cls,
        *,
        recommendation_id: object,
        subscription_id: object,
        observation_window_days: object,
        concurrent_whatif_pr_runs: object,
        p99_resource_headroom_after_resize_pct: object,
        ri_savings_plan_stranded_delta_pct: object,
        direct_imperative_arm_mutation_requested: object,
        bicep_terraform_whatif_clean: object,
        tier1_stateful_or_prod_sku_downsize: object,
        service_owner_pr_approved: object,
    ) -> CloudRightsizingDecision:
        rid = cls._validate_non_empty_str(recommendation_id, "recommendation_id")
        sid = cls._validate_non_empty_str(subscription_id, "subscription_id")

        window_days = cls._validate_int(observation_window_days, "observation_window_days", 1, 365)
        concurrent_runs = cls._validate_int(
            concurrent_whatif_pr_runs, "concurrent_whatif_pr_runs", 1, 100000
        )
        p99_headroom = cls._validate_float(
            p99_resource_headroom_after_resize_pct,
            "p99_resource_headroom_after_resize_pct",
            0.0,
            1000.0,
        )
        ri_delta = cls._validate_float(
            ri_savings_plan_stranded_delta_pct,
            "ri_savings_plan_stranded_delta_pct",
            0.0,
            100.0,
        )

        direct_mutation = cls._validate_bool(
            direct_imperative_arm_mutation_requested,
            "direct_imperative_arm_mutation_requested",
        )
        whatif_clean = cls._validate_bool(
            bicep_terraform_whatif_clean, "bicep_terraform_whatif_clean"
        )
        tier1_downsize = cls._validate_bool(
            tier1_stateful_or_prod_sku_downsize, "tier1_stateful_or_prod_sku_downsize"
        )
        service_owner_approved = cls._validate_bool(
            service_owner_pr_approved, "service_owner_pr_approved"
        )

        if service_owner_approved and (not tier1_downsize):
            raise ValueError(
                "service_owner_pr_approved=True requires tier1_stateful_or_prod_sku_downsize=True"
            )

        # F1
        if direct_mutation or (p99_headroom < cls.MIN_P99_HEADROOM_AFTER_RESIZE_PCT) or (not whatif_clean):
            return CloudRightsizingDecision(
                http_status=403,
                action="BLOCK_DIRECT_ARM_MUTATION_IAC_DRIFT_OR_SLO_HEADROOM_BREACH",
                reasons=("drift_or_slo_headroom_violation",),
                recommendation_id=rid,
                subscription_id=sid,
            )

        # F2
        if (window_days < cls.MIN_OBSERVATION_WINDOW_DAYS) or (
            ri_delta > cls.MAX_RI_STRANDING_DELTA_PCT
        ):
            return CloudRightsizingDecision(
                http_status=422,
                action="REJECT_INSUFFICIENT_METRIC_WINDOW_OR_RI_COMMITMENT_STRANDING",
                reasons=("window_or_ri_commitment_violation",),
                recommendation_id=rid,
                subscription_id=sid,
            )

        # F3
        if concurrent_runs > cls.MAX_CONCURRENT_WHATIF_PR_RUNS:
            return CloudRightsizingDecision(
                http_status=429,
                action="THROTTLE_BULK_IAC_WHATIF_RUNNER_QUEUE_SATURATION",
                reasons=("whatif_runner_queue_saturation",),
                recommendation_id=rid,
                subscription_id=sid,
            )

        # F4
        if tier1_downsize and (not service_owner_approved):
            return CloudRightsizingDecision(
                http_status=202,
                action="ESCALATE_TIER1_STATEFUL_PROD_DOWNSIZE_SERVICE_OWNER_HITL",
                reasons=("tier1_service_owner_approval_required",),
                recommendation_id=rid,
                subscription_id=sid,
            )

        # F5
        return CloudRightsizingDecision(
            http_status=200,
            action="OPEN_OR_MERGE_VALIDATED_FINOPS_IAC_RIGHTSIZING_PR",
            reasons=("all_controls_satisfied",),
            recommendation_id=rid,
            subscription_id=sid,
        )


if __name__ == "__main__":
    base = dict(
        recommendation_id="ADV-2026-1205-001",
        subscription_id="sub-001",
        observation_window_days=30,
        concurrent_whatif_pr_runs=12,
        p99_resource_headroom_after_resize_pct=28.0,
        ri_savings_plan_stranded_delta_pct=1.6,
        direct_imperative_arm_mutation_requested=False,
        bicep_terraform_whatif_clean=True,
        tier1_stateful_or_prod_sku_downsize=False,
        service_owner_pr_approved=False,
    )

    assert CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(**base).http_status == 200
    assert CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
        **{**base, "tier1_stateful_or_prod_sku_downsize": True}
    ).http_status == 202
    assert CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
        **{**base, "concurrent_whatif_pr_runs": 40}
    ).http_status == 429
    assert CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
        **{**base, "observation_window_days": 14}
    ).http_status == 422
    assert CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
        **{**base, "direct_imperative_arm_mutation_requested": True}
    ).http_status == 403

    try:
        CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
            **{**base, "observation_window_days": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
            **{**base, "p99_resource_headroom_after_resize_pct": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
            **{**base, "ri_savings_plan_stranded_delta_pct": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
            **{**base, "ri_savings_plan_stranded_delta_pct": float("inf")}
        )
        raise AssertionError("Expected ValueError for Inf")
    except ValueError:
        pass

    try:
        CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
            **{
                **base,
                "tier1_stateful_or_prod_sku_downsize": False,
                "service_owner_pr_approved": True,
            }
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("CloudWorkloadRightsizingFinopsIacGuard: all assertions passed.")
```

## 10）策略基线（JSON）

```json
{
  "policy_id": "cloud-workload-rightsizing-finops-iac-guard-v1",
  "description": "Deterministic policy for IaC-first cloud rightsizing with SLO and commitment protection",
  "constants": {
    "MIN_OBSERVATION_WINDOW_DAYS": 30,
    "MAX_RI_STRANDING_DELTA_PCT": 3.0,
    "MIN_P99_HEADROOM_AFTER_RESIZE_PCT": 20.0,
    "MAX_CONCURRENT_WHATIF_PR_RUNS": 35,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "recommendation_id": "string/non-empty",
    "subscription_id": "string/non-empty",
    "observation_window_days": "int/1..365",
    "concurrent_whatif_pr_runs": "int/1..100000",
    "p99_resource_headroom_after_resize_pct": "float/finite/0..1000",
    "ri_savings_plan_stranded_delta_pct": "float/finite/0..100",
    "direct_imperative_arm_mutation_requested": "bool",
    "bicep_terraform_whatif_clean": "bool",
    "tier1_stateful_or_prod_sku_downsize": "bool",
    "service_owner_pr_approved": "bool"
  },
  "cross_field_invariants": [
    "service_owner_pr_approved => tier1_stateful_or_prod_sku_downsize"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_DIRECT_ARM_MUTATION_IAC_DRIFT_OR_SLO_HEADROOM_BREACH",
      "when": [
        "direct_imperative_arm_mutation_requested",
        "p99_resource_headroom_after_resize_pct < MIN_P99_HEADROOM_AFTER_RESIZE_PCT",
        "!bicep_terraform_whatif_clean"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_INSUFFICIENT_METRIC_WINDOW_OR_RI_COMMITMENT_STRANDING",
      "when": [
        "observation_window_days < MIN_OBSERVATION_WINDOW_DAYS",
        "ri_savings_plan_stranded_delta_pct > MAX_RI_STRANDING_DELTA_PCT"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_BULK_IAC_WHATIF_RUNNER_QUEUE_SATURATION",
      "when": [
        "concurrent_whatif_pr_runs > MAX_CONCURRENT_WHATIF_PR_RUNS"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_TIER1_STATEFUL_PROD_DOWNSIZE_SERVICE_OWNER_HITL",
      "when": [
        "tier1_stateful_or_prod_sku_downsize && !service_owner_pr_approved"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "OPEN_OR_MERGE_VALIDATED_FINOPS_IAC_RIGHTSIZING_PR",
      "when": [
        "all_controls_satisfied"
      ]
    }
  ]
}
```

## 11）可观测关联查询（KQL）

```kql
let Horizon = 30d;
let GuardAudit = FinopsRightsizingGuardAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRecommendationId=tostring(RecommendationId_s),
          JoinSubscriptionId=tostring(SubscriptionId_g),
          ObservationWindowDays=toint(ObservationWindowDays_d),
          ConcurrentWhatIfRuns=toint(ConcurrentWhatIfPrRuns_d),
          P99HeadroomPct=todouble(P99ResourceHeadroomAfterResizePct_d),
          RiStrandingDeltaPct=todouble(RiSavingsPlanStrandedDeltaPct_d),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d),
          WhatIfClean=tobool(BicepTerraformWhatIfClean_b);
let AdvisorTelemetry = AzureAdvisorIacWhatIfTelemetry_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRecommendationId=tostring(RecommendationId_s),
          JoinSubscriptionId=tostring(SubscriptionId_g),
          DirectMutation=tobool(DirectImperativeArmMutationRequested_b),
          Tier1Downsize=tobool(Tier1StatefulOrProdSkuDownsize_b),
          ServiceOwnerApproved=tobool(ServiceOwnerPrApproved_b);
GuardAudit
| join kind=leftouter AdvisorTelemetry on JoinRecommendationId, JoinSubscriptionId
| project-away JoinRecommendationId1, JoinSubscriptionId1
| extend DirectMutation = coalesce(DirectMutation, false),
         Tier1Downsize = coalesce(Tier1Downsize, false),
         ServiceOwnerApproved = coalesce(ServiceOwnerApproved, false)
| summarize
    Records=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Approved200=countif(HttpStatus == 200),
    AvgP99HeadroomPct=avg(P99HeadroomPct),
    AvgRiStrandingDeltaPct=avg(RiStrandingDeltaPct)
  by JoinSubscriptionId
| order by Records desc, AvgRiStrandingDeltaPct desc
```

## 12）治理拓扑图（Mermaid）

```mermaid
flowchart LR
    Advisor[Azure Advisor Recommendations]
    Arg[Resource Graph Enrichment]
    Focus[FOCUS Cost Model]
    Pr[Foundry IaC PR Generator]
    WhatIf[Bicep Terraform What-If Gate]
    Release[Approved Rightsizing Merge]

    Advisor --> Arg --> Focus --> Pr --> WhatIf --> Release
```

## 13）门禁状态机（Mermaid）

```mermaid
flowchart TD
    F1[F1 403 Drift or SLO Block]
    F2[F2 422 Window or RI Reject]
    F3[F3 429 What-If Queue Throttle]
    F4[F4 202 Tier1 Approval Escalation]
    F5[F5 200 Open or Merge PR]

    Start([Rightsizing Request]) --> F1 -->|pass| F2 -->|pass| F3 -->|pass| F4 -->|pass| F5
```

## 14）运营反馈闭环（Mermaid）

```mermaid
flowchart LR
    Audit[FinopsRightsizingGuardAudit]
    Telemetry[AzureAdvisorIacWhatIfTelemetry]
    Join[KQL Join and Coalesce]
    Kpi[FinOps and SLO KPI Board]
    Ops[Service and Platform Review]

    Audit --> Join
    Telemetry --> Join
    Join --> Kpi --> Ops
```

## 15）业务适配性判定

Pattern A 适合需要在多订阅大规模环境中持续推进降配并保持 IaC 一致性的企业。对于强调审计可追踪、回滚可执行和承诺成本可控的组织，该模式具有明显优势。

若企业当前尚未建立统一标签治理、阈值治理与审批治理，建议先补齐基础能力再扩大自动化范围。否则自动化速度越快，错误放大越快。

对以 AKS 和数据库为主的复杂工作负载，建议先在低风险订阅试点，以验证阈值适配和回滚流程，再推广到核心生产域。

若企业存在大量跨区域灾备或主备切换场景，还应把“降配后故障切换容量”纳入适配判定。实践中不少环境在主域运行稳定，但切到灾备域后因资源冗余不足触发连锁告警。建议将 DR 演练结果作为扩容/降配同等重要的准入证据，避免把单域优化误判为全局可用。

## 16）三年 TCO 与财务归因

### 16.1 四模式成本分解（单位：百万美元）

| Pattern | Telemetry, ARG & IaC What-If Runtime | FinOps GitOps Pipeline & Agent Engineering | Commercial FinOps / Optimization SaaS Licensing | Uncaptured Cloud Waste, IaC Drift & SLO Incident Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.520M | $0.610M | $0.290M | $0.220M | **$1.640M (1.00x)** |
| Pattern B | $0.560M | $0.510M | $0.960M | $0.250M | **$2.280M (1.39x)** |
| Pattern C | $0.440M | $0.780M | $0.240M | $1.033M | **$2.493M (1.52x)** |
| Pattern D | $0.310M | $0.680M | $0.210M | $1.982M | **$3.182M (1.94x)** |

### 16.2 收益观察点与 ROI 路径

Pattern A 的主要收益来自三部分：节省兑现率提升、事故储备下降、返工人力减少。建议把这三项分别量化并按订阅波次追踪，形成分层 ROI 看板。

成本分析应避免只看许可证或算力单价。对大规模组织来说，回滚频率和审批延迟造成的隐性成本往往更高，且更影响业务信心。

ROI 建议拆成“直接节省、避免损失、效率释放”三段：直接节省来自规格优化与承诺兑现，避免损失来自漂移与事故储备下降，效率释放来自审批和排障工时减少。若只统计第一段，会系统性低估 IaC 治理价值；若将三段统一到 FOCUS 有效成本口径，才能在董事会层面解释为何 Pattern A 的长期回报优于短平快脚本策略。

## 17）实施路线与治理清单

建议采用五步路线：统一口径、建立门禁、自动生成 PR、分波次发布、持续复盘。每一步都要定义输入、输出与责任边界，避免“流程有名无实”。

治理清单建议包含：标签覆盖率、what-if 通过率、P99 安全余量、承诺偏移率、审批时延、回滚率、节省兑现率。指标稳定后再提升自动化比例。

建议再增加两类“反向指标”：一是策略误杀率（本可安全降配但被门禁阻断的比例），二是策略漏放率（应阻断但被放行的比例）。两类指标通过月度抽样复核可持续调优阈值，避免治理系统长期停留在过度保守或过度激进的单边状态。

## 18）结论：Good fit / Not for / Readiness

Pattern A 是当前最适合企业级 FinOps 持续治理的路线：它同时满足可执行、可审计、可回滚、可扩展四项要求。对于 `42,000` 资源级别环境，该能力不是可选项而是基础设施能力。

更重要的是，Pattern A 把“技术正确性”和“财务正确性”绑定在同一执行轨道：每次改动既要通过 what-if 与 SLO 余量验证，也要通过 FOCUS 有效成本与承诺偏移核对。只有这两条线同时成立，企业才能在持续降本的同时保持业务稳态，并把自动化从工具能力升级为组织级经营能力。

不适合场景包括：没有 IaC 主线、没有统一口径、没有审批留痕、没有回滚机制。此类环境应先做治理底座建设，再考虑自动降配扩展。

Readiness 判定建议基于连续指标而非单次成功：至少连续 `3` 个周期满足核心门禁与运营阈值后，再进行全域推广。
