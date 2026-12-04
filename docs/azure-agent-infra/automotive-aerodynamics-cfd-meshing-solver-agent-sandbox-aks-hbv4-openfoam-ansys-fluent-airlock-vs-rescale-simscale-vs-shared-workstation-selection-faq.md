# 汽车与风机气动 CFD 智能体沙箱与求解编排选型 FAQ（OpenFOAM / Ansys Fluent / HBv4 / Managed Lustre / Rescale / TISAX）

## 1）执行摘要

本指南面向全球新能源车与风机气动工程组织：每天执行约 `1,850` 次外流场与电池热管理 CFD 仿真，单网格规模 `120M–480M` 单元，总状态数据约 `3.6 PB`，覆盖 `6` 个研发中心。平台目标是让智能体自动完成 CAD/STL 清洗、边界层网格构建、筛选求解与高保真验证，同时控制商业求解器令牌消耗，并满足原型知识产权隔离要求。

推荐路线为 Pattern A：在 AKS `HBv4`（`AMD EPYC Genoa-X` + `400 Gb/s` NDR）上运行 MPI 求解池，以 `Managed Lustre` 提供高吞吐 scratch 层，在 Kata/ACA 瞬态沙箱中执行 CAD 修复与网格生成，先跑 `OpenFOAM` 筛选再进入 `Ansys Fluent` 高保真 DES/LES，配合令牌 airlock 和 Chief Aerodynamicist HITL 审批，确保 `TISAX` AL3 原型隔离边界可验证。

关键原则是“先网格质量门禁，再商业令牌门禁，再高保真放行”。若跳过前置网格校验，劣化网格会直接占满 `Ansys Fluent` HPC pack 令牌并拖慢全局队列，最终既烧钱又误导工程结论。

## 2）业务场景与边界定义

在多中心并行研发中，问题往往不在“有没有算力”，而在“算力是否被正确工作负载消耗”。脏几何、漏面、负体积单元、边界层设置错误会导致收敛失真甚至发散；如果令牌系统没有隔离与节流，异常任务会长期占用商业许可证，挤占关键里程碑仿真。

工程团队需要同时平衡三类约束：几何/网格质量约束、求解资源与令牌约束、原型数据隔离约束。任何一个约束被弱化，都会在量产前的风阻与热管理决策中产生累计偏差，导致后续样车或样机验证返工。

建议将控制平面拆分为七个硬边界：CAD 修复边界、网格质量边界、筛选求解边界、高保真求解边界、令牌 airlock 边界、隔离合规边界、审批回放边界。七层边界都应具备指标、原因码和自动化回退策略，避免异常任务直接进入高成本环节。

此外，跨中心协作必须避免“共享工作站即共享风险”。没有隔离与配额时，单个中心的错误网格就会放大全局排队时延。平台应通过统一队列与分级优先级策略，保障关键里程碑模型优先完成。

建议把仿真任务分为“探索层、候选层、冻结层”三档，并为每档定义不同的网格质量门槛、令牌预算上限和排队优先级。这样既能保持创新探索速度，也能在冻结前把高风险任务收敛到可控范围，避免项目末期出现大规模回炉。

## 3）四类企业实现模式

### 3.1 Pattern A（推荐）：AKS HBv4 + Managed Lustre + 沙箱网格修复 + OpenFOAM 先筛选 + Ansys Fluent 令牌 airlock + TISAX 隔离审批

Pattern A 的核心是“分层求解与分层成本治理”。在沙箱中先完成几何修复和网格预检，再用 `OpenFOAM` 做批量筛选，把明显失真的模型挡在商业求解器外，随后仅将高价值候选送入 `Ansys Fluent` 做高保真验证。

该模式定义了清晰门禁：若 `TISAX` AL3 隔离或 IB/Lustre 基础验证失败，或发现无上限令牌占用行为，则 `403` 阻断；若网格 `skewness > 0.88` 或边界层 `y+ > 1.0` 则 `422` 拒绝；活跃 Fluent HPC pack 令牌超过 `512` 则 `429` 节流；原型冻结签核或 `Cd` 偏差超阈值时进入 `202` HITL。

Pattern A 的收益在于可复现：每次拒绝都给出可执行修复路径（几何补洞、网格重构、壁面层重设、令牌回收），每次放行都给出证据链（网格质量、筛选结果、令牌状态、审批记录），便于跨中心一致执行。

### 3.2 Pattern B：CAE SaaS HPC 经纪平台（Rescale / SimScale）

Pattern B 借助 `Rescale` 或 `SimScale` 提供托管目录、弹性编排和可视化运维，对快速扩容有优势，尤其适合项目初期试错阶段。

但在 `3.6 PB` 数据规模下，跨平台传输 transient field 与中间网格状态会产生明显 IO 成本与时延。若原型数据需维持 `TISAX` AL3 严格边界，外部控制平面还会引入额外合规审查和治理复杂度。

此外，SaaS 栈与内部 AKS/HPC 栈并行时，团队常面临双队列、双告警、双成本口径，导致容量规划和责任归属复杂化。

### 3.3 Pattern C：固定工作站农场 + 手工网格脚本

Pattern C 常见于历史沉淀环境：依赖固定 on-prem 或持久云工作站，配合人工脚本执行 STL 修复、网格参数设定与求解启动。短期迁移成本低，但在高并发需求下容易形成排队瓶颈。

手工流程对人员经验依赖高，参数漂移与脚本版本漂移难以避免。遇到车型冻结窗口，队列拥堵会将验证延后数天，直接影响试制节奏和样机决策质量。

该模式还容易造成离峰资源闲置与高峰资源短缺并存，综合成本并不低。

### 3.4 Pattern D（反模式）：共享 NFS 上无边界直接发起 Fluent MPI

Pattern D 允许智能体在未经网格门禁的情况下直接向共享 NFS 环境发起 `Ansys Fluent` MPI 作业。劣化网格与错误边界条件会长期占用商业令牌直到超时，拖慢队列并污染统计结果。

共享 NFS 元数据风暴会放大 MPI 抖动，造成 rank 不一致与中途失败；更严重的是未验证 `Cd` 偏差直接进入原型工装讨论，导致后续验证返工与成本外溢。该模式应在制度上明确禁用。

## 4）参考架构分层

建议采用九层解耦：几何接入层、修复编排层、网格质量层、筛选求解层、高保真求解层、令牌 airlock 层、存储与网络层、审批治理层、审计报表层。每层均应可独立扩容与独立复盘。

几何接入层负责 CAD/STL 入湖与版本追踪；修复层在沙箱中执行 watertightness 与拓扑修复；质量层计算 `y+`、`skewness` 与边界条件完整性；筛选层用 `OpenFOAM` 批量评估；高保真层用 `Ansys Fluent` 执行关键工况；airlock 层管控令牌借还；存储层依托 `Managed Lustre` 与 NDR；审批层处理冻结签核；报表层输出成本与质量趋势。

统一主键建议为 `simulation_candidate_id + geometry_revision_id + policy_version`，贯穿修复、网格、求解、令牌、审批全过程，确保任何一次争议都能在单一主键下追溯完整证据。

跨中心调度应结合业务优先级与资源公平性：里程碑工况优先、探索性工况可降级。通过策略化排队避免“谁先提交谁占满资源”的非确定性行为。

## 5）12 维对比矩阵

| 维度 | Pattern A（HBv4 + Lustre + 分层求解） | Pattern B（Rescale / SimScale SaaS） | Pattern C（固定工作站与手工流程） | Pattern D（无门禁直接 MPI） |
|---|---|---|---|---|
| 1. 网格质量前置治理 | 强制 `y+` 与 `skewness` 门禁 | 可配置但依赖外部流程一致性 | 多靠人工复核一致性不足且口径漂移 | 常跳过前置校验并放大返工风险 |
| 2. 求解成本可控性 | 先筛选后高保真节省令牌 | SaaS 按量弹性但单价偏高 | 闲峰浪费与高峰拥堵并存 | 无上限占用导致失控 |
| 3. 令牌 airlock 治理 | 令牌借还与配额可审计 | 需跨平台对接令牌状态 | 手工登记误差大且回收滞后明显 | 令牌长占无可见性并拖慢关键队列 |
| 4. 大规模并发性能 | HBv4 + NDR 适合 MPI 扩展 | 受网络与租户隔离影响 | 扩展性受硬件固定限制且弹性受限 | 并发发散概率高并引发资源抖动 |
| 5. 存储吞吐稳定性 | Managed Lustre scratch 高吞吐 | 传输大场数据成本高 | 本地盘碎片化明显 | 共享 NFS 易元数据风暴 |
| 6. 几何修复自动化 | 沙箱自治修复可回放 | 平台能力依赖供应商接口 | 脚本散落维护困难且版本治理薄弱 | 无修复直接求解导致失败重试放大 |
| 7. 合规隔离能力 | `TISAX` AL3 零出网可证 | 外部平面隔离审查复杂 | 隔离策略常不统一 | 原型数据泄露风险高 |
| 8. 结果可解释性 | 质量指标到决策全链可追溯 | 可观测但证据分层分散 | 记录不标准复盘困难 | 失败原因不可归因 |
| 9. 运维复杂度 | 中等复杂度且职责清晰 | 双平面协同复杂度上升 | 看似简单但人为负担重 | 事故处置复杂度最高 |
| 10. 交付时效稳定性 | 队列与优先级可预测 | 依赖外网传输稳定性 | 冻结窗口易排队延迟 | 超时失败拖慢全局 |
| 11. 扩展与复用能力 | 模板化规则可跨中心复用 | 可扩展但成本爬升快 | 扩展后一致性下降 | 扩展等于放大风险 |
| 12. 三年综合 TCO 韧性 | 以 `$2.400M (1.00x)` 稳态运行 | 商业与托管成本至 `$3.720M (1.55x)` | 固定资源与返工成本至 `$4.080M (1.70x)` | 令牌浪费与延误成本至 `$5.184M (2.16x)` |

## 6）推荐结论与反模式警示

对于高频气动仿真组织，Pattern A 是唯一同时满足网格质量门禁、令牌成本治理、高并发求解性能与合规隔离证据的路径。它把工程质量与资源成本统一在同一控制平面。

Pattern B 可用于弹性补位但不应取代核心求解主干；Pattern C 可做过渡但需尽快自动化升级；Pattern D 应列为制度级禁用反模式。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

Day 0：统一网格质量阈值、令牌策略、原因码字典与审批职责；Day 1：上线沙箱修复、OpenFOAM 筛选、Fluent airlock 门禁；Day 2：常态化跨中心回归，按周刷新异常网格库，按月校准令牌配额与优先级策略。

上线顺序建议先覆盖关键车型与关键风机工况，再扩展探索性任务。每阶段必须定义准入、回退与审批边界，避免里程碑临近时跳过质量门禁。

建议建立“仿真健康周会”：审查 `y+` 达标率、`skewness` 超限率、令牌峰值占用、`Cd` 偏差分布与队列时延，持续压缩无效求解比例。

同时应维护“异常网格样本库”：把每次失败任务的几何特征、网格参数、求解日志和修复方案结构化沉淀，并在后续任务提交阶段自动匹配相似问题。该机制可显著降低重复错误率，提高新成员上手效率。

## 8）架构师决策问答（Q1–Q6）

Q1：为什么必须先跑 OpenFOAM 再跑 Ansys Fluent？
A1：因为筛选求解可快速剔除明显异常工况，避免直接消耗商业令牌。先筛选后高保真可以在不牺牲质量的前提下显著降低成本与排队时延。对于每天 `1,850` 次任务的组织，这种分层机制可把大量低价值计算挡在高成本队列之外。

Q2：为何将网格 `skewness` 阈值设为 `0.88`？
A2：超过 `0.88` 的网格在复杂边界层区域更易引发收敛不稳，导致结果漂移与时长失控。硬门禁可防止低质量网格进入高成本求解队列，并避免把试错成本转移到后续风洞验证阶段。

Q3：`y+ <= 1.0` 的意义是什么？
A3：该约束用于保证近壁面解析质量，尤其对阻力系数与分离预测敏感。若 `y+` 目标失守，后续高保真结果即使收敛也可能缺乏工程可用性，并会放大跨中心结果对比的不一致。

Q4：为什么 Fluent 活跃令牌上限设为 `512`？
A4：该上限平衡并发吞吐与许可证成本，防止单批异常任务占满商业令牌。超过阈值触发 `429` 节流可保护关键工况优先执行，并保持冻结窗口前的队列可预测性。

Q5：何时必须触发 Chief Aerodynamicist HITL？
A5：当请求进入原型冻结签核或 `OpenFOAM` 与风洞 `Cd` 偏差超过 `4.0` counts 时必须触发。此类决策影响原型工装与预算，应由具备全局视角的负责人批准，并留下可审计决策依据。

Q6：如何判断平台具备安全扩圈就绪条件？
A6：在 `1,850` 日仿真、`120M–480M` 单元网格、`3.6 PB` 数据、`6` 中心规模下，持续观察网格达标率、令牌峰值、`Cd` 偏差稳定性、队列时延与审批闭环时效。连续两个周期稳定后再扩圈，并要求关键工况无高优先级回退事件。

补充建议：将季度拆为 `3` 个运营阶段、每阶段 `4` 周，分别度量门禁精度、重测时长、误报成本与复发率。任一关键指标连续 `2` 周恶化，应冻结扩圈并执行策略回放。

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


class AutomotiveAerodynamicsCfdSandboxGuard:
    """Deterministic release gate for automotive aerodynamics CFD sandbox dispatch."""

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
        tisax_al3_cad_enclave_and_ib_lustre_verified: bool,
        unbounded_ansys_license_checkout_detected: bool,
        max_cell_skewness: float,
        y_plus_boundary_layer_target: float,
        active_fluent_hpc_pack_tokens: int,
        openfoam_to_wind_tunnel_cd_delta_counts: float,
        prototype_tooling_freeze_signoff_requested: bool,
        chief_aerodynamicist_hitl_approved: bool,
    ) -> Decision:
        self._require_float("max_cell_skewness", max_cell_skewness)
        self._require_float("y_plus_boundary_layer_target", y_plus_boundary_layer_target)
        self._require_int("active_fluent_hpc_pack_tokens", active_fluent_hpc_pack_tokens)
        self._require_float("openfoam_to_wind_tunnel_cd_delta_counts", openfoam_to_wind_tunnel_cd_delta_counts)

        max_cell_skewness = float(max_cell_skewness)
        y_plus_boundary_layer_target = float(y_plus_boundary_layer_target)
        openfoam_to_wind_tunnel_cd_delta_counts = float(openfoam_to_wind_tunnel_cd_delta_counts)

        if chief_aerodynamicist_hitl_approved and not (
            prototype_tooling_freeze_signoff_requested or openfoam_to_wind_tunnel_cd_delta_counts > 4.0
        ):
            raise ValueError(
                "chief_aerodynamicist_hitl_approved=True requires tooling freeze signoff or Cd delta > 4.0"
            )

        if (not tisax_al3_cad_enclave_and_ib_lustre_verified) or unbounded_ansys_license_checkout_detected:
            return Decision(
                403,
                "BLOCK_UNVERIFIED_TISAX_ENCLAVE_OR_UNBOUNDED_FLUENT_LICENSE_CHECKOUT",
                "TISAX enclave verification failed or unbounded commercial license checkout detected.",
            )

        if max_cell_skewness > 0.88 or y_plus_boundary_layer_target > 1.0:
            return Decision(
                422,
                "REJECT_MESH_QUALITY_GATE_SKEWNESS_OR_YPLUS_BREACH",
                "Mesh skewness or y-plus boundary target breached quality policy thresholds.",
            )

        if active_fluent_hpc_pack_tokens > 512:
            return Decision(
                429,
                "THROTTLE_ACTIVE_FLUENT_HPC_PACK_TOKEN_SURGE",
                "Active Fluent HPC pack tokens exceeded safe dispatch quota.",
            )

        if (prototype_tooling_freeze_signoff_requested or openfoam_to_wind_tunnel_cd_delta_counts > 4.0) and not chief_aerodynamicist_hitl_approved:
            return Decision(
                202,
                "ESCALATE_TOOLING_FREEZE_OR_CD_DELTA_CHIEF_AERO_HITL",
                "Tooling freeze or elevated Cd delta requires Chief Aerodynamicist HITL approval.",
            )

        return Decision(
            200,
            "APPROVE_CFD_DISPATCH_MESH_AND_LICENSE_GUARDS_PASSED",
            "CFD dispatch passed enclave, mesh quality, token quota, and governance checks.",
        )


if __name__ == "__main__":
    guard = AutomotiveAerodynamicsCfdSandboxGuard()

    f1 = guard.evaluate(
        tisax_al3_cad_enclave_and_ib_lustre_verified=False,
        unbounded_ansys_license_checkout_detected=False,
        max_cell_skewness=0.70,
        y_plus_boundary_layer_target=0.8,
        active_fluent_hpc_pack_tokens=180,
        openfoam_to_wind_tunnel_cd_delta_counts=2.0,
        prototype_tooling_freeze_signoff_requested=False,
        chief_aerodynamicist_hitl_approved=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        tisax_al3_cad_enclave_and_ib_lustre_verified=True,
        unbounded_ansys_license_checkout_detected=False,
        max_cell_skewness=0.90,
        y_plus_boundary_layer_target=0.8,
        active_fluent_hpc_pack_tokens=180,
        openfoam_to_wind_tunnel_cd_delta_counts=2.0,
        prototype_tooling_freeze_signoff_requested=False,
        chief_aerodynamicist_hitl_approved=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        tisax_al3_cad_enclave_and_ib_lustre_verified=True,
        unbounded_ansys_license_checkout_detected=False,
        max_cell_skewness=0.80,
        y_plus_boundary_layer_target=0.9,
        active_fluent_hpc_pack_tokens=513,
        openfoam_to_wind_tunnel_cd_delta_counts=2.0,
        prototype_tooling_freeze_signoff_requested=False,
        chief_aerodynamicist_hitl_approved=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        tisax_al3_cad_enclave_and_ib_lustre_verified=True,
        unbounded_ansys_license_checkout_detected=False,
        max_cell_skewness=0.80,
        y_plus_boundary_layer_target=0.9,
        active_fluent_hpc_pack_tokens=320,
        openfoam_to_wind_tunnel_cd_delta_counts=4.5,
        prototype_tooling_freeze_signoff_requested=False,
        chief_aerodynamicist_hitl_approved=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        tisax_al3_cad_enclave_and_ib_lustre_verified=True,
        unbounded_ansys_license_checkout_detected=False,
        max_cell_skewness=0.80,
        y_plus_boundary_layer_target=0.9,
        active_fluent_hpc_pack_tokens=320,
        openfoam_to_wind_tunnel_cd_delta_counts=3.0,
        prototype_tooling_freeze_signoff_requested=False,
        chief_aerodynamicist_hitl_approved=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            tisax_al3_cad_enclave_and_ib_lustre_verified=True,
            unbounded_ansys_license_checkout_detected=False,
            max_cell_skewness=0.80,
            y_plus_boundary_layer_target=0.9,
            active_fluent_hpc_pack_tokens=True,
            openfoam_to_wind_tunnel_cd_delta_counts=3.0,
            prototype_tooling_freeze_signoff_requested=False,
            chief_aerodynamicist_hitl_approved=False,
        )
        raise AssertionError("bool-int rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            tisax_al3_cad_enclave_and_ib_lustre_verified=True,
            unbounded_ansys_license_checkout_detected=False,
            max_cell_skewness=float("nan"),
            y_plus_boundary_layer_target=0.9,
            active_fluent_hpc_pack_tokens=320,
            openfoam_to_wind_tunnel_cd_delta_counts=3.0,
            prototype_tooling_freeze_signoff_requested=False,
            chief_aerodynamicist_hitl_approved=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            tisax_al3_cad_enclave_and_ib_lustre_verified=True,
            unbounded_ansys_license_checkout_detected=False,
            max_cell_skewness=0.80,
            y_plus_boundary_layer_target=0.9,
            active_fluent_hpc_pack_tokens=320,
            openfoam_to_wind_tunnel_cd_delta_counts=3.0,
            prototype_tooling_freeze_signoff_requested=False,
            chief_aerodynamicist_hitl_approved=True,
        )
        raise AssertionError("cross-field invariant not triggered")
    except ValueError:
        pass

    print("AutomotiveAerodynamicsCfdSandboxGuard: all assertions passed.")
```

## 10）策略输入与决策输出样例（JSON）

```json
{
  "simulation_candidate_id": "sim-2026-12-05-0300",
  "geometry_revision_id": "geom-ev-suv-v12-r3",
  "daily_simulation_volume": 1850,
  "mesh_cells_min_max_million": [120, 480],
  "state_volume_pb": 3.6,
  "rd_centers": 6,
  "max_cell_skewness": 0.84,
  "y_plus_boundary_layer_target": 0.95,
  "active_fluent_hpc_pack_tokens": 388,
  "openfoam_to_wind_tunnel_cd_delta_counts": 2.6,
  "decision": "APPROVE_CFD_DISPATCH_MESH_AND_LICENSE_GUARDS_PASSED"
}
```

## 11）审计与可观测性查询（KQL）

```kql
let horizon = 30d;
let guard = CfdSolverDispatchGuard_CL
| where TimeGenerated > ago(horizon)
| extend JoinSimulationCandidateId = tostring(simulationCandidateId_s),
         JoinGeometryRevisionId = tostring(geometryRevisionId_s),
         GuardStatus = toint(statusCode_d),
         GuardDecision = tostring(decision_s),
         MaxSkewness = todouble(maxCellSkewness_d),
         TargetYPlus = todouble(yPlusBoundaryLayerTarget_d),
         ActiveTokens = toint(activeFluentHpcPackTokens_d),
         CdDeltaCounts = todouble(openfoamToWindTunnelCdDeltaCounts_d);
let telemetry = HbV4LustreSolverTelemetry_CL
| where TimeGenerated > ago(horizon)
| extend JoinSimulationCandidateId = tostring(simulationCandidateId_s),
         JoinGeometryRevisionId = tostring(geometryRevisionId_s),
         ProgramLine = tostring(programLine_s),
         SolverTier = tostring(solverTier_s),
         Site = tostring(site_s);
guard
| join kind=leftouter (telemetry) on JoinSimulationCandidateId, JoinGeometryRevisionId
| project-away JoinSimulationCandidateId1, JoinGeometryRevisionId1
| summarize
    TotalRuns = count(),
    Blocked403 = countif(GuardStatus == 403),
    Rejected422 = countif(GuardStatus == 422),
    Throttled429 = countif(GuardStatus == 429),
    Escalated202 = countif(GuardStatus == 202),
    Approved200 = countif(GuardStatus == 200),
    AvgSkewness = round(avg(MaxSkewness), 4),
    AvgYPlus = round(avg(TargetYPlus), 4),
    P95ActiveTokens = percentile(ActiveTokens, 95),
    AvgCdDeltaCounts = round(avg(CdDeltaCounts), 3)
    by ProgramLine, SolverTier, Site
| extend
    BlockRate = round(100.0 * todouble(Blocked403) / todouble(coalesce(TotalRuns, 1)), 2),
    RejectRate = round(100.0 * todouble(Rejected422) / todouble(coalesce(TotalRuns, 1)), 2),
    EscalationRate = round(100.0 * todouble(Escalated202) / todouble(coalesce(TotalRuns, 1)), 2)
| order by TotalRuns desc
```

## 12）Mermaid：分层求解与门禁流程

```mermaid
flowchart LR
    A[CAD and STL Intake] --> B[Ephemeral Mesh-Healing Sandbox]
    B --> C[Mesh Quality Gate]
    C --> D[OpenFOAM Screening Sweep]
    D --> E[Fluent Token Airlock]
    E --> F[HBv4 MPI Dispatch with Managed Lustre]
    F --> G[Deterministic CFD Gate]
    G -->|200| H[Promote Results]
    G -->|202| I[Chief Aerodynamicist HITL]
    G -->|403 422| J[Repair and Re-mesh]
    G -->|429| K[Throttle Solver Queue]
```

## 13）Mermaid：令牌治理与审批闭环

```mermaid
sequenceDiagram
    participant Agent as Solver Agent
    participant Airlock as Fluent Token Airlock
    participant Guard as CFD Dispatch Guard
    participant Chief as Chief Aerodynamicist
    Agent->>Airlock: request Fluent HPC pack tokens
    Airlock->>Guard: submit token and mesh metrics
    Guard-->>Agent: 200/403/422/429/202 decision
    Guard->>Chief: escalate when Cd delta or tooling freeze risk
    Chief-->>Guard: approve or reject
```

## 14）Mermaid：跨中心并发配额仲裁

```mermaid
graph TD
    R[Dispatch Requests from 6 Centers] --> T{Active Tokens > 512?}
    T -->|No| P[Run Hybrid Solver Plan]
    T -->|Yes| Q[Return 429 and Priority Queue]
    Q --> S[Program Milestone Arbitration]
```

## 15）选型决策树与 ROI 评估框架

决策树第一问应是“是否具备前置网格质量门禁与令牌 airlock”。若答案是否定，方案不应进入候选。第二问是“是否支持 OpenFOAM 筛选 + Fluent 高保真分层求解”；第三问是“是否在 `TISAX` AL3 边界内提供可回放审批证据”。

ROI 建议覆盖四层：无效求解削减收益、令牌成本控制收益、研发时效提升收益、原型返工风险降低收益。仅看算力单价会忽略失真结果导致的后续试制与风洞返工成本。

对于多中心组织，应按项目里程碑和工况关键度分层派发预算与令牌配额。通过策略化配额可避免探索性任务挤占关键验证任务，保障冻结窗口前的确定性交付。

同时建议将风洞回归结果与仿真门禁数据按候选主键自动关联，形成“仿真—实测偏差”连续看板。该看板可用于识别长期偏差来源，指导网格策略与湍流模型迭代，减少后续重复试验投入。

## 16）三年 TCO 与敏感性分析

### 16.1 三年 TCO 基线（USD）

| Pattern | AKS HBv4 InfiniBand & Managed Lustre Scratch Compute | Ephemeral Meshing Agent Sandbox, Token Airlock & CAE SRE Ops | Commercial Ansys Fluent HPC Packs & Rescale SaaS Markup | Divergent-Mesh Token Waste, Prototype Delay & TISAX Risk Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A（推荐） | $0.940M | $0.580M | $0.680M | $0.200M | **$2.400M (1.00x)** |
| Pattern B（SaaS 经纪） | $0.620M | $0.460M | $2.340M | $0.300M | **$3.720M (1.55x)** |
| Pattern C（固定农场） | $1.520M | $0.890M | $0.910M | $0.760M | **$4.080M (1.70x)** |
| Pattern D（无门禁直跑） | $1.280M | $0.380M | $1.620M | $1.904M | **$5.184M (2.16x)** |

### 16.2 敏感性分析（网格阈值与令牌配额）

若将 `skewness` 阈值从 `0.88` 放宽至 `0.92`，短期通过率上升但发散与失真风险显著增加；若把令牌上限从 `512` 提升到 `640`，队列时延可能降低，但商业许可证成本与异常任务占用风险同步上升。`y+` 阈值从 `1.0` 放宽到 `1.5` 则会降低近壁面解析质量。

建议按季度做阈值回归，结合风洞对比偏差、求解失败率、队列时延与令牌成本综合调参，避免单指标优化破坏整体工程可信度。

## 17）五步落地指南

第一步，建立 CAD 入湖与沙箱修复标准；第二步，上线网格质量门禁并固化 `y+`/`skewness` 阈值；第三步，接入 OpenFOAM 筛选与 Fluent 令牌 airlock；第四步，建立 `TISAX` AL3 隔离审计与 HITL 流程；第五步，按周回放异常案例并按月优化配额策略。

每一步都必须绑定可观测退出条件：网格达标率、令牌峰值、重测时长、`Cd` 偏差稳定性、审批闭环时效。无退出条件的扩圈会导致“算得更快但结论更不可信”。

同时应建设跨中心协同手册，明确仿真失败归因、修复分工、重测责任和里程碑升级路径，确保异常任务不会在不同中心重复踩坑。

建议在手册中加入“高风险异常一键封锁”流程：当某类网格缺陷在两个中心连续触发时，自动暂停同类模板提交并推送修复基线。该机制可以在问题扩散前快速止损，保障全局队列稳定。

## 18）Good fit vs Not for 总结

Good fit：适用于高并发气动仿真、商业令牌成本敏感、且必须维持 `TISAX` 隔离证据的组织，尤其需要把 `OpenFOAM`、`Ansys Fluent`、`HBv4`、`Managed Lustre`、`Rescale` 能力放入统一治理框架。

Not for：不适用于依赖共享工作站手工调度、缺乏网格门禁、无令牌配额治理、无法提供审批可回放证据的团队。规模越大，这些短板越会放大为成本与质量双重风险。

当网格质量、令牌治理、求解性能与审批证据在同一控制平面闭环时，气动仿真平台才能真正同时实现速度、质量与成本平衡。

最终成熟度应体现在三个维度同时提升：同等预算下更多有效工况、同等时长下更高结论可信度、同等规模下更低返工率。只有三者同步改善，平台扩圈才具备可持续价值。

进一步看，平台治理不应只关注“本次是否通过”，还要关注“为什么能稳定通过”。建议将每次调度的关键上下文统一沉淀为结构化记录：几何来源、网格修复版本、求解器参数模板、令牌借还轨迹、审批链路耗时、回归偏差解释。只有把这些证据长期累积，团队才能在人员轮换、项目切换、供应商升级时保持知识连续性，而不是每次都从头试错。

在组织协同层面，建议建立双周一次的“跨中心工况对标机制”，选取代表性车型与风机工况进行同口径重算，比较 `Cd`、升阻比、收敛步数、计算时长与异常原因码分布。若发现某中心在同工况下持续偏离，应自动触发策略审计与模板回滚，而不是仅靠人工经验判断。这一机制可以把局部实践快速转化为全局标准，显著提升规模化交付稳定性。

最后，扩圈策略应坚持“先可解释，再可扩展”。当门禁拒绝率、误拦截率和重测时长出现结构性波动时，优先修复规则、补齐样本、收敛模板，再开放更多业务线接入。通过这一节奏，平台能够在保持创新速度的同时守住质量底线，使研发、制造与财务三方在同一事实基线下协同决策。

并建议每季度开展一次跨域复盘，验证策略是否仍匹配最新产品节奏与组织目标。
