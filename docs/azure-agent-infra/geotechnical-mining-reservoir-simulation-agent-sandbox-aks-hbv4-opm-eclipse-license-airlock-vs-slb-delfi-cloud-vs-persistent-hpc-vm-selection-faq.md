# 地质采矿与储层模拟智能体沙箱选型 FAQ（OPM Flow / Eclipse / SLB Delfi / HBv4 / FlexLM / PRMS）

## 1）执行摘要

本指南面向全球能源、CCUS 碳封存与深部采矿企业，解决“如何把多相渗流与地质力学仿真从专家工坊搬到可审计、可扩展、可回滚的企业级智能体平台”这一核心问题。目标场景是每月 `3,800` 组多实现 ensemble 历史拟合与边界工况回放，既要保证 Darcy 质量守恒与 CFL 收敛质量，又要满足 PRMS 储量申报和 CO2 注入压力上限报送的合规要求。

推荐路线是 Pattern A：用 Azure AI Foundry 智能体做任务编排，调度临时型 AKS/Azure Batch `HBv4` MPI 池运行 `OPM Flow` 预筛，再通过 `FlexLM` 租约气闸限流调用 `Eclipse` 商业求解器完成监管关键样本。该路线将“高频样本成本控制”与“关键样本监管可信”拆开治理，可在不牺牲工程边界的前提下降低总体 TCO。

在企业实践中，失败往往不是算法不够强，而是缺乏确定性门禁：许可证争抢、集群排队、甲方审批、地质模型边界有效性校验分散在不同系统。我们把这些约束压缩为统一策略面：质量守恒误差 `<= 0.5%`、盖层断裂压力裕度 `>= 15.0%`、商业座席并发 `<= 12`、MPI 运行并发 `<= 40`，并将 PRMS/注入报送场景强制升级到首席储层工程师 PE 签核。

## 2）业务场景与问题边界

典型跨国油气与采矿集团拥有多盆地、多资产、多监管口径并行运行的现实：一侧是地质解释团队希望扩大历史拟合样本密度，另一侧是生产与合规团队要求每次结论都可追溯到可验证的物理求解链路。若仅靠人工调度，仿真作业排队与许可证抢占会迅速吞噬评估周期，导致重大井位决策和注入窗口审批延迟。

在该场景中，`OPM Flow` 与 `Eclipse` 的角色并不对立。前者适合做大规模参数预筛和敏感性收敛筛选，后者适合承接需要商业模型一致性与历史口径连续性的关键报送样本。`HBv4` 提供高内存带宽和低延迟互连，能够在 MPI 规模扩展时维持较稳定的迭代效率，但成本与调度弹性必须由策略层动态平衡。

问题边界应明确划分为六类：模型输入完整性、网格与 EOS 边界有效性、求解收敛质量、许可证供应稳定性、审计留痕完整性、监管签核闭环完整性。任何一个环节断裂都可能造成“数值结果存在但业务结论不可用”。因此系统不能只回答“算出来了没有”，还要回答“能否用于 PRMS 或注入报送”。

## 3）四类企业实现模式

### 3.1 Pattern A（推荐）：Foundry 智能体 + 临时 HBv4 沙箱 + OPM Flow 预筛 + FlexLM 气闸

Pattern A 将每月 `3,800` 组 ensemble 任务拆成两段：先用 `OPM Flow` 在临时 `HBv4` MPI 池完成约 `85%` 的高通量预筛，把明显不满足质量守恒或断裂裕度边界的样本提前淘汰；再把剩余约 `15%` 的关键样本经 `FlexLM` 租约气闸送入 `Eclipse` 进行监管级求解与归档。

该模式把许可证稀缺性纳入一等约束：商业座席并发上限 `12`、租约 TTL 与回收策略可观测、作业优先级按资产风险和报送紧迫度动态排序。与此同时，所有样本都需要经过质量守恒误差与盖层裕度双门禁，确保“进入报送链路”的数据在物理层面先达标。

### 3.2 Pattern B：SLB Delfi / DecisionSpace 商业云工作台全托管

Pattern B 依赖 `SLB Delfi` 或 DecisionSpace 一体化云工作台，优势是地学解释、井网优化和商业求解流程的界面整合度高，地质与工程协作门槛低，适合需要快速形成统一操作面的团队。

但在智能体高频批处理场景下，按用户席位和算力时长叠加计费会迅速放大成本，尤其当代理每天自动发起大量不确定性扰动实验时，许可证与云服务费的乘积效应明显。同时，数据与流程绑定在商业平台内，若没有额外抽象层，企业在跨平台迁移与审计复盘时会受限。

### 3.3 Pattern C：常驻 HPC 工作站 VM + 非气闸化 FlexLM 直连

Pattern C 看似“最熟悉”：每个资产团队维持长期常驻 H 系列工作站虚机，作业由人工脚本触发，`FlexLM` 许可证直接在团队间竞争。短期部署快，但常见结果是离峰 CPU 利用率低于 `22%`，高峰阶段反而因许可证饥饿卡住关键井控计算。

因为缺少统一编排和可观测调度，团队通常无法在分钟级回答“哪个样本为什么排队、谁占用了座席、何时释放、是否触发了质量门禁”。当资产数与作业数上涨时，运维成本与沟通成本会同时失控，最终抵消原本希望获得的灵活性。

### 3.4 Pattern D（反模式）：纯神经代理外推且不经有限体积求解校验

Pattern D 把神经代理或语言模型的外推结果直接用于井底压力、CO2 羽流迁移或采场稳定性判断，不再回到有限体积求解器验证守恒约束。这类路径在演示环境可能看似快速，但在真实资产上会制造高概率误判，尤其在超出训练分布的地层参数组合下风险极高。

一旦该路径进入储量申报或注入压力申报链路，企业将同时承担工程风险与合规风险：前者表现为井控与盖层完整性隐患，后者表现为 PRMS/监管口径下的可追溯性缺失与责任界定困难。因此该模式应被明确定义为禁止项。

## 4）参考架构分层

建议采用七层解耦：数据接入层、模型预处理层、仿真编排层、求解执行层、门禁判定层、报送审批层、审计归档层。每层均通过标准契约传递上下文，避免“脚本穿透多层直接改状态”造成不可解释行为。

数据接入层负责统一井史、压测、岩石与流体参数版本；模型预处理层负责网格、EOS、边界条件一致性检查；仿真编排层负责把任务分流到 `OPM Flow` 或 `Eclipse`；求解执行层映射到临时 `HBv4` MPI 池与商业座席池。门禁层执行守恒误差、断裂裕度与许可证并发阈值；审批层承载首席储层工程师 PE 决策；归档层输出可审计报送包。

关键主键建议固定为 `ensemble_run_id + asset_field_id + policy_version`，并贯穿事件流、审计日志、工单与 PR 记录。这样在任何一次复盘中都能快速回答：该结论来自哪次求解、使用何种模型版本、是否经过 PE 签核、是否满足 PRMS 证据链。

## 5）12 维对比矩阵

| 维度 | Pattern A（Foundry + OPM Flow 预筛 + HBv4 + FlexLM 气闸） | Pattern B（SLB Delfi / DecisionSpace 全托管） | Pattern C（常驻 HPC VM + 直连 FlexLM） | Pattern D（神经外推不经 FVM 校验） |
|---|---|---|---|---|
| 1. 物理一致性门禁 | 守恒误差 `<=0.5%` 与断裂裕度 `>=15.0%` 双阈值阻断 | 平台可配置守恒检查，但跨资产阈值统一需额外流程 | 依赖团队脚本与人工复核，阈值一致性弱 | 无有限体积回归验证，守恒偏差不可控 |
| 2. 求解器组合效率 | `85%` 用 OPM Flow 预筛，`15%` 走 Eclipse 监管样本 | 商业求解器覆盖全面，但高频批处理成本陡增 | 全量商业求解导致座席争抢与离峰闲置并存 | 仅代理外推，缺乏高风险样本回归求解 |
| 3. 许可证治理 | FlexLM 气闸限流，座席上限 `12` 且 TTL 自动回收 | 平台内置授权机制，外部审计可见性取决于合同接口 | 无统一租约治理，关键作业易被低优先级抢占 | 通常绕开商业求解器，监管可信度不足 |
| 4. 计算资源弹性 | 临时 HBv4 池按批次拉起回收，减少长驻浪费 | 托管弹性较好，但细粒度成本控制受供应商策略影响 | 常驻节点长期占用，离峰利用率常低于 `22%` | 计算成本表面较低，但决策失真代价极高 |
| 5. 并发队列控制 | MPI 并发上限 `40`，超限返回 `429` 节流 | 平台队列能力成熟，但拥塞策略黑盒化风险存在 | 队列与优先级依赖人工调度，透明度不足 | 无严肃队列治理，结果时延不可预测 |
| 6. 审批与责任边界 | PRMS/注入报送强制 PE 签核并留痕可回放 | 审批流程可配置，但跨系统责任映射需定制 | 审批散落在邮件或会议纪要，证据链断裂 | 无法形成可审计签核，责任不可界定 |
| 7. 成本可解释性 | 计算、许可证、事故储备可按同一主键归因 | 费用项丰富但分摊口径依赖供应商导出模型 | 成本分散在多账单与人工工时，核算颗粒度粗 | 成本看似低，后续纠偏与事故成本巨大 |
| 8. 可迁移与可替换性 | OPM 与商业求解解耦，迁移策略可分阶段推进 | 数据与流程平台耦合度高，迁移切换周期长 | 脚本可迁移但治理能力难复制 | 模型外推路径不可监管，迁移价值有限 |
| 9. 运维复杂度 | 初期门禁建设中等，稳定后自动化收益高 | 平台运维较轻，但接口治理和合同治理较重 | 运维持续依赖资深工程师手工维护 | 运维表面简单，实质风险累积 |
| 10. 故障回滚可行性 | 每次调度保留求解上下文与参数快照便于回放 | 依赖平台导出能力，跨域回放可能受限 | 回滚常靠人工恢复，时效与一致性差 | 无可验证回滚路径 |
| 11. 合规报送适配 | 满足 PRMS 证据链与监管问询追踪需求 | 可做合规封装，但跨工具取证复杂 | 合规包生成手工化，审计成本高 | 不满足监管报送可信要求 |
| 12. 三年综合 TCO 韧性 | 以 `$2.300M (1.00x)` 为基线，成本与风险可同步收敛 | 受许可与 SaaS 叠加影响达到 `$3.358M (1.46x)` | 长驻资源与人工治理累积至 `$3.933M (1.71x)` | 事故与审计储备放大至 `$4.232M (1.84x)` |

## 6）推荐结论与反模式警示

在“高频批处理 + 强监管签核 + 商业许可证稀缺”三重约束同时存在时，Pattern A 是唯一能稳定扩展的方案。它通过 OPM 预筛降低商业求解开销，再把关键样本留给 Eclipse，并以统一门禁保证报送可信度。

Pattern B 可作为特定团队的协作加速器，但不宜替代企业级治理底座。Pattern C 可用于过渡期小规模试点，不应长期承载核心资产。Pattern D 必须明确定义为红线禁用路径，防止“速度幻觉”替代工程正确性。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

Day 0：完成资产分级、模型版本治理、FlexLM 座席策略、HBv4 配额与安全边界梳理，定义守恒误差与断裂裕度阈值字典，并在审批系统中固化 PRMS/注入报送签核责任人。

Day 1：上线 Foundry 编排与门禁策略，打通 OPM 预筛、商业求解气闸、审计日志和工单联动。此阶段要求每次失败都能生成可解释原因码，确保现场团队能在小时级完成纠偏，而不是在周级等待跨部门会签。

Day 2：进入稳定运营，按周执行收敛质量回归，按月执行成本归因与许可证利用率复盘，按季度评估阈值与并发策略。对高风险资产维持更严格的自动化比例上限，确保系统扩展不以牺牲地层安全边界为代价。

## 8）架构师决策问答（Q1–Q6）

Q1：为什么必须采用 OPM Flow 与 Eclipse 的分层求解，而不是统一跑商业求解器？
A1：每月 `3,800` 组 ensemble 中，真正进入监管报送链路的通常只占一部分。若全部走商业求解，许可证成本与排队时延会同时放大。采用 `85%` OPM 预筛 + `15%` Eclipse 精算，可把高通量筛查与高可信报送拆开治理，同时保证关键样本仍在商业口径下可复核。

Q2：HBv4 在这个场景里的价值如何量化？
A2：`HBv4` 的高缓存与内存带宽特性对 MPI 型渗流求解十分关键，尤其在网格规模扩大、时间步细化时可减少同步等待。实践上，团队应把并发阈值设为 `40` 以内，并结合作业大小分级调度，避免“追求满载”导致队列抖动与收敛质量下降。

Q3：FlexLM 气闸为什么要单独建设，而不是让求解器直接取座席？
A3：直接取座席会造成“低优先级实验挤占高优先级报送”问题。气闸将座席上限固定为 `12`，并对租约 TTL、续租规则、抢占策略进行可观测治理。这样可以明确谁在什么时间占用了许可证，且能把监管关键作业置于更高优先级，减少业务冲突。

Q4：质量门禁中 `0.5%` 与 `15.0%` 的阈值含义是什么？
A4：`0.5%` 对应守恒误差上限，用于拦截数值偏离过大的样本；`15.0%` 对应盖层断裂压力裕度下限，用于防止注入或开发方案逼近地层完整性红线。二者共同作用于“能否进入报送链路”，一旦任意一项失败，系统必须返回阻断并触发修正流程。

Q5：何时必须人工签核，何时允许自动派发？
A5：凡涉及 PRMS 储量或注入压力上限报送，必须由首席储层工程师 PE 签核；普通技术筛查在通过门禁且不触发风险标签时可自动派发。该规则把高风险决策集中在明确责任人手中，同时保留自动化吞吐能力，避免所有任务都进入慢速审批通道。

Q6：如何判断平台已经具备规模化推广条件？
A6：建议连续 `3` 个周期满足六项信号：守恒误差超标率下降、断裂裕度告警可控、商业座席争抢显著减少、MPI 队列等待时长稳定、报送签核时延可预测、回放复现实验一致性稳定。若其中任一信号恶化，应先缩小覆盖范围并修复门禁参数，再继续扩展到更多资产域。

补充阈值建议：将关键资产批次的首轮收敛通过率目标设为 `95%`，并要求 `12` 个商业座席中至少预留 `2` 个给紧急监管样本，避免常规扫描批次挤占报送时隙。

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


class SubsurfaceReservoirSimulationSandboxGuard:
    """Deterministic guard for subsurface simulation agent dispatch."""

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
        unverified_surrogate_extrapolation_only: bool,
        deck_eos_grid_bounds_valid: bool,
        mass_balance_error_pct: float,
        caprock_fracture_pressure_margin_pct: float,
        flexlm_commercial_seats_requested: int,
        active_ensemble_mpi_jobs: int,
        prms_reserves_or_injection_limit_filing: bool,
        chief_reservoir_pe_signoff: bool,
    ) -> Decision:
        self._require_float("mass_balance_error_pct", mass_balance_error_pct)
        self._require_float("caprock_fracture_pressure_margin_pct", caprock_fracture_pressure_margin_pct)
        self._require_int("flexlm_commercial_seats_requested", flexlm_commercial_seats_requested)
        self._require_int("active_ensemble_mpi_jobs", active_ensemble_mpi_jobs)

        mass_balance_error_pct = float(mass_balance_error_pct)
        caprock_fracture_pressure_margin_pct = float(caprock_fracture_pressure_margin_pct)

        if chief_reservoir_pe_signoff and not prms_reserves_or_injection_limit_filing:
            raise ValueError(
                "chief_reservoir_pe_signoff=True requires prms_reserves_or_injection_limit_filing=True"
            )

        if (
            unverified_surrogate_extrapolation_only
            or caprock_fracture_pressure_margin_pct < 15.0
            or not deck_eos_grid_bounds_valid
        ):
            return Decision(
                403,
                "BLOCK_UNVERIFIED_SURROGATE_OR_CAPROCK_FRACTURE_MARGIN_BREACH",
                "Physics verification and caprock margin must be safe before any filing-bound run.",
            )

        if mass_balance_error_pct > 0.5 or flexlm_commercial_seats_requested > 12:
            return Decision(
                422,
                "REJECT_MASS_BALANCE_DIVERGENCE_OR_FLEXLM_LEASE_STARVATION",
                "Mass-balance drift or commercial-seat contention exceeds the deterministic limit.",
            )

        if active_ensemble_mpi_jobs > 40:
            return Decision(
                429,
                "THROTTLE_HBV4_MPI_ENSEMBLE_POOL_SATURATION",
                "HBv4 MPI queue is saturated and must be throttled to preserve convergence quality.",
            )

        if prms_reserves_or_injection_limit_filing and not chief_reservoir_pe_signoff:
            return Decision(
                202,
                "ESCALATE_PRMS_RESERVES_OR_INJECTION_FILING_PE_HITL",
                "Regulated filing path requires Chief Reservoir Engineer PE signoff.",
            )

        return Decision(
            200,
            "DISPATCH_EPHEMERAL_HBV4_RESERVOIR_SIMULATION_ENSEMBLE",
            "All deterministic safety, license, and filing controls are satisfied.",
        )


if __name__ == "__main__":
    guard = SubsurfaceReservoirSimulationSandboxGuard()

    f1 = guard.evaluate(
        unverified_surrogate_extrapolation_only=True,
        deck_eos_grid_bounds_valid=True,
        mass_balance_error_pct=0.2,
        caprock_fracture_pressure_margin_pct=19.0,
        flexlm_commercial_seats_requested=4,
        active_ensemble_mpi_jobs=10,
        prms_reserves_or_injection_limit_filing=False,
        chief_reservoir_pe_signoff=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        unverified_surrogate_extrapolation_only=False,
        deck_eos_grid_bounds_valid=True,
        mass_balance_error_pct=0.7,
        caprock_fracture_pressure_margin_pct=20.0,
        flexlm_commercial_seats_requested=5,
        active_ensemble_mpi_jobs=12,
        prms_reserves_or_injection_limit_filing=False,
        chief_reservoir_pe_signoff=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        unverified_surrogate_extrapolation_only=False,
        deck_eos_grid_bounds_valid=True,
        mass_balance_error_pct=0.2,
        caprock_fracture_pressure_margin_pct=18.0,
        flexlm_commercial_seats_requested=7,
        active_ensemble_mpi_jobs=44,
        prms_reserves_or_injection_limit_filing=False,
        chief_reservoir_pe_signoff=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        unverified_surrogate_extrapolation_only=False,
        deck_eos_grid_bounds_valid=True,
        mass_balance_error_pct=0.2,
        caprock_fracture_pressure_margin_pct=18.5,
        flexlm_commercial_seats_requested=6,
        active_ensemble_mpi_jobs=20,
        prms_reserves_or_injection_limit_filing=True,
        chief_reservoir_pe_signoff=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        unverified_surrogate_extrapolation_only=False,
        deck_eos_grid_bounds_valid=True,
        mass_balance_error_pct=0.2,
        caprock_fracture_pressure_margin_pct=21.0,
        flexlm_commercial_seats_requested=8,
        active_ensemble_mpi_jobs=24,
        prms_reserves_or_injection_limit_filing=True,
        chief_reservoir_pe_signoff=True,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            unverified_surrogate_extrapolation_only=False,
            deck_eos_grid_bounds_valid=True,
            mass_balance_error_pct=0.2,
            caprock_fracture_pressure_margin_pct=20.0,
            flexlm_commercial_seats_requested=4,
            active_ensemble_mpi_jobs=True,
            prms_reserves_or_injection_limit_filing=False,
            chief_reservoir_pe_signoff=False,
        )
        raise AssertionError("bool-int rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            unverified_surrogate_extrapolation_only=False,
            deck_eos_grid_bounds_valid=True,
            mass_balance_error_pct=float("nan"),
            caprock_fracture_pressure_margin_pct=20.0,
            flexlm_commercial_seats_requested=4,
            active_ensemble_mpi_jobs=8,
            prms_reserves_or_injection_limit_filing=False,
            chief_reservoir_pe_signoff=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            unverified_surrogate_extrapolation_only=False,
            deck_eos_grid_bounds_valid=True,
            mass_balance_error_pct=0.2,
            caprock_fracture_pressure_margin_pct=20.0,
            flexlm_commercial_seats_requested=4,
            active_ensemble_mpi_jobs=8,
            prms_reserves_or_injection_limit_filing=False,
            chief_reservoir_pe_signoff=True,
        )
        raise AssertionError("cross-field invariant rejection not triggered")
    except ValueError:
        pass

    print("SubsurfaceReservoirSimulationSandboxGuard: all assertions passed.")
```

## 10）策略基线（JSON）

```json
{
  "version": "2026-12-05",
  "domain": "subsurface_reservoir_and_geomechanics",
  "policy": {
    "runtime": {
      "preferred_hpc_pool": "HBv4_ephemeral_mpi",
      "max_active_ensemble_mpi_jobs": 40,
      "max_flexlm_commercial_seats": 12,
      "solver_split": {
        "opm_flow_prescreen_ratio_pct": 85,
        "eclipse_or_cmg_final_ratio_pct": 15
      }
    },
    "quality_gates": {
      "mass_balance_error_pct_max": 0.5,
      "caprock_fracture_pressure_margin_pct_min": 15.0,
      "deck_eos_grid_bounds_valid_required": true
    },
    "governance": {
      "prms_reserves_or_injection_limit_filing_requires_pe_signoff": true,
      "decision_log_retention_days": 365,
      "filing_packet_required_fields": [
        "ensemble_run_id",
        "asset_field_id",
        "solver_path",
        "mass_balance_error_pct",
        "caprock_fracture_pressure_margin_pct",
        "chief_reservoir_pe_signoff"
      ]
    }
  }
}
```

## 11）可观测关联查询（KQL）

```kql
SubsurfaceSimulationSandboxAudit_CL
| where TimeGenerated > ago(30d)
| extend JoinEnsembleRunId = tostring(EnsembleRunId_s), JoinAssetFieldId = tostring(AssetFieldId_s)
| join kind=inner (
    Hbv4MpiFlexlmTelemetry_CL
    | where TimeGenerated > ago(30d)
    | extend JoinEnsembleRunId = tostring(EnsembleRunId_s), JoinAssetFieldId = tostring(AssetFieldId_s)
) on JoinEnsembleRunId, JoinAssetFieldId
| project-away JoinEnsembleRunId1, JoinAssetFieldId1
| extend
    MassBalanceErrorPct = coalesce(todouble(MassBalanceErrorPct_d), todouble(MassBalanceErrorPct_s)),
    CaprockFractureMarginPct = coalesce(todouble(CaprockFractureMarginPct_d), todouble(CaprockFractureMarginPct_s)),
    ActiveMpiJobs = coalesce(toint(ActiveMpiJobs_d), toint(ActiveMpiJobs_s)),
    FlexlmSeatsRequested = coalesce(toint(FlexlmSeatsRequested_d), toint(FlexlmSeatsRequested_s)),
    GuardDecision = coalesce(GuardDecision_s, "UNKNOWN")
| summarize
    Runs = count(),
    Rejects403 = countif(GuardDecision == "BLOCK_UNVERIFIED_SURROGATE_OR_CAPROCK_FRACTURE_MARGIN_BREACH"),
    Rejects422 = countif(GuardDecision == "REJECT_MASS_BALANCE_DIVERGENCE_OR_FLEXLM_LEASE_STARVATION"),
    Throttles429 = countif(GuardDecision == "THROTTLE_HBV4_MPI_ENSEMBLE_POOL_SATURATION"),
    Escalations202 = countif(GuardDecision == "ESCALATE_PRMS_RESERVES_OR_INJECTION_FILING_PE_HITL"),
    P95MassBalanceError = percentile(MassBalanceErrorPct, 95),
    P95CaprockMargin = percentile(CaprockFractureMarginPct, 95),
    PeakMpiJobs = max(ActiveMpiJobs),
    PeakFlexlmSeats = max(FlexlmSeatsRequested)
  by bin(TimeGenerated, 1d), JoinAssetFieldId
| order by TimeGenerated desc
```

## 12）治理拓扑图（Mermaid）

```mermaid
flowchart LR
    A[Field Data and Deck Intake] --> B[Foundry Orchestrator]
    B --> C[OPM Flow Prescreen on HBv4 MPI Pool]
    C --> D{{Mass Balance <= 0.5 and Caprock Margin >= 15.0}}
    D -- Pass --> E[FlexLM Lease Airlock]
    E --> F[Eclipse Regulatory Run]
    D -- Fail --> G[Reject and Recalibration Work Item]
    F --> H[PE Signoff and Filing Package]
```

## 13）门禁状态机（Mermaid）

```mermaid
stateDiagram-v2
    [*] --> Intake
    Intake --> F1_Block: Surrogate Only or Margin Breach
    Intake --> F2_Reject: Mass Balance > 0.5 or FlexLM Seats > 12
    Intake --> F3_Throttle: Active MPI Jobs > 40
    Intake --> F4_Escalate: Filing True and PE Signoff False
    Intake --> F5_Dispatch: All Checks Pass
    F1_Block --> [*]
    F2_Reject --> [*]
    F3_Throttle --> [*]
    F4_Escalate --> [*]
    F5_Dispatch --> [*]
```

## 14）运营反馈闭环（Mermaid）

```mermaid
flowchart TD
    A[Daily Telemetry Aggregation] --> B[Guard Decision Trend Review]
    B --> C[Reservoir Engineering and FinOps Joint Tuning]
    C --> D[Policy Version Update]
    D --> E[Replay Validation on Representative Deck Sets]
    E --> F[Weekly Change Advisory Review]
    F --> A
```

## 15）业务适配性判定

Pattern A 适合同时具备三类诉求的组织：需要大规模多实现批处理、需要把商业求解资源用于高价值样本、需要在监管问询时提供完整证据链。它不是“更贵的自动化”，而是把原本分散在团队经验中的关键约束固化为可执行平台能力。

对于资产规模较小、监管约束较轻且商业许可证充足的团队，Pattern B 可能在短期交付速度上更有吸引力。但一旦任务量和协作团队增长，缺少统一主键与门禁治理的路径会迅速暴露成本和责任边界问题。

## 16）三年 TCO 与财务归因

### 16.1 四模式成本分解（单位：百万美元）

| Pattern | HBv4 Ephemeral HPC & Storage Runtime | Solver Sandbox, MPI & Agent Engineering | Commercial Subsurface Solver & SaaS Licensing | License Starvation, Non-Physical Extrapolation & Reserves Audit Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.880M | $0.660M | $0.540M | $0.220M | **$2.300M (1.00x)** |
| Pattern B | $0.910M | $0.520M | $1.680M | $0.248M | **$3.358M (1.46x)** |
| Pattern C | $1.520M | $0.690M | $1.180M | $0.543M | **$3.933M (1.71x)** |
| Pattern D | $0.490M | $0.740M | $0.420M | $2.582M | **$4.232M (1.84x)** |

### 16.2 收益观察点与 ROI 路径

ROI 评估建议拆解为三段：求解成本节省、许可证冲突减少、错误报送风险抑制。Pattern A 的主要优势在于同时优化三段，而不是仅优化算力单价。企业可按资产域建立“每千次仿真有效结论成本”指标，追踪 OPM 预筛比例、商业座席利用率与报送复核通过率三者关系。

财务归因应采用统一主键，把作业批次、门禁结果、审批时延、报送结果映射到同一账务维度。这样 CFO 与储层团队在讨论预算时能基于同一事实表，而不是各自维护不可对齐的报表口径。

## 17）实施路线与治理清单

建议采用五步路线：第一步完成数据与模型主键标准化；第二步上线门禁策略与错误码字典；第三步部署 FlexLM 气闸与 HBv4 弹性队列；第四步打通 PE 签核与报送归档；第五步建立周月季三级复盘。每一步都必须定义进入条件与退出条件，避免“上线即完成”的错觉。

治理清单建议至少覆盖：质量守恒误差分布、断裂裕度异常率、座席利用率与争抢率、MPI 队列等待分位数、报送签核 SLA、复盘闭环时效。指标体系必须可追溯到具体批次，才能支撑高风险资产的长期治理。

此外建议建立“跨盆地知识迁移账本”：把已验证的网格裁剪策略、时间步调优经验、EOS 参数修正记录沉淀为可复用模板，并在每次新资产上线时执行差异化评估。该机制可显著减少重复试错，避免团队在不同区域重复支付同类学习成本，同时提升首轮上线的质量与可预测性。

## 18）结论：Good fit / Not for / Readiness

Good fit：具备多资产并发仿真、监管报送责任重、商业许可证稀缺且希望持续扩展自动化能力的企业。Not for：仅需低频演示、没有监管申报压力、或无法投入最小治理建设的人群。Readiness 判定应同时满足技术、流程、责任三条线，任何一条缺失都不建议直接全量推广。

当组织把 OPM Flow、Eclipse、HBv4、FlexLM、PRMS 签核放在同一治理闭环后，智能体平台才能真正从“算得更快”升级为“算得可用、可审、可持续”。这也是能源与采矿企业在下一阶段数字化竞争中的关键分水岭。
