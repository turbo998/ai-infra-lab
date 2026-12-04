# 生物制药 Cheminformatics 分子对接智能体沙箱选型 FAQ

## 1）执行摘要

本指南聚焦生物制药发现阶段的高价值应用：`180` 名药化与计算化学研究人员需要在保密先导化合物序列上执行对话式结构构思、可解释分子筛选、构象生成与突发式 GPU 分子对接，并在触发外部 CRO 合成订单前完成可审计的人审门禁。核心目标是把“生成式提案速度”与“化学可行性、实验资源约束、知识产权隔离”统一在一条可验证的执行链上。

推荐 Pattern A：`Azure AI Foundry Agent Service + 零外连 CPU Airlock 沙箱 + Burst GPU Docking 池 + MedChem 人工签核门`，三年 TCO 为 **`$0.920M + $0.680M + $0.440M + $0.210M = $2.250M (1.00x)`**。  
对照模式总成本分别为：Pattern B **`$2.970M (1.32x)`**，Pattern C **`$3.285M (1.46x)`**，Pattern D **`$3.735M (1.66x)`**。差异本质并不只是算力与许可证价格，而是错误分子进入湿实验链后的资源浪费和知识产权泄漏尾部风险。

关键结论：生物制药智能体平台若不先建立“确定性化学门禁 + 生物安全门禁 + 跨项目隔离门禁”，再强的模型与再多的 GPU 也会被无效筛选、错误合成、合规返工吞噬。正确路径是“两段式执行”：先在 CPU 沙箱做确定性质量拦截，再把通过样本送入 GPU 对接池，并在 CRO 下单前挂接药化负责人签核。

## 2）业务场景与问题边界

在候选先导发现早期，团队通常面对三类并发压力：  
- **探索压力**：研究人员需要快速评估大量 SMILES/SELFIES 变体，要求高吞吐提案与快速反馈；  
- **严谨压力**：每个候选都要经过价态、反应性、结构警示、分子量和生物安全检查，避免把化学上不可行的结构推进；  
- **保密压力**：不同项目线之间存在严格知识产权边界，跨项目脚手架串读会直接触发专利与合作风险。

若平台只强调“生成速度”，常见后果是无效结构比例上升，湿实验订单被错误触发，CRO 资源被低价值分子占据，研究节奏反而变慢。反之，若平台只强调“审批”而没有自动化质量门禁，科学家会被手工检查拖垮，系统成为瓶颈。架构设计必须同时满足速度与可审计性，且能把错误尽量拦截在最低成本阶段。

在跨职能协作中，药化、计算、生物信息、法务与采购口径往往不一致：药化关注命中率与合成可行性，计算关注吞吐与资源利用，法务关注 IP 隔离与外部传输，采购关注合成成本与延期损失。如果平台没有统一的状态机与证据链，讨论会演变成“谁的看板更好看”，难以形成经营可执行结论。

此外，生物安全治理需要落在系统动作层，而非文档声明层。只有把双用途风险、受管制序列相似性、项目隔离和下单签核写成确定性策略，才能在规模化运行中保持一致性。否则同一规则在不同团队会被不同理解，长期积累不可控偏差。

进一步看，药物发现阶段的“失败成本曲线”并不线性：越靠近湿实验和外部采购节点，错误候选的边际损失会呈阶梯式抬升。架构设计如果把关键校验后移，前期看似提升了吞吐，实际上只是把问题堆积到更昂贵阶段统一爆发。为避免这种“吞吐幻觉”，建议把每次拒绝都关联到具体成本域（算力、人工、采购、合规）和责任域（药化、计算、法务、平台），让团队在同一事实平面做优先级取舍。

在多项目并行场景下，还应把“跨项目读取”定义为可度量风险而非抽象原则。可执行做法是：为每个 program_id 绑定独立策略版本、数据域和凭据作用域；任何跨域访问请求都要求带出审批链路与审计标签，缺失即阻断。这样做的收益不只在合规，更在于显著降低事后追责成本和跨团队协作摩擦，使平台能够在保持科研速度的同时稳定扩容。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：双段式 CPU Airlock + Burst GPU Docking 联邦沙箱

该模式在执行链上先做低成本高确定性门禁，再做高成本高吞吐推理。CPU Airlock 负责 RDKit 规范化价态、PAINS 警示、生物安全与隔离检查；GPU 池仅消费已通过样本，显著降低无效对接批次。通过 Private Link、策略签核与审计账本联动，可在保证研究速度的同时稳定控制湿实验浪费和 IP 风险。

### 3.2 Pattern B：商业 CADD 套件（Schrödinger LiveDesign + Glide/FEP+）

商业套件在后期高精度优化中优势明显，尤其在物理建模深度与专家工作流整合方面成熟。但在企业多智能体编排与自定义策略链场景，通常会面临较高许可成本与生态封闭度约束，跨平台自动化能力受限。

### 3.3 Pattern C：固定常驻 GPU 工作站 VM + 手工流水线

该模式易于快速启动，但长期会出现 GPU 空转、环境漂移、依赖分叉与复现实验困难。团队往往把精力消耗在环境修复和工单排错，而非科学决策本身。随着项目增多，维护成本和不一致风险同步上升。

### 3.4 Pattern D（反模式）：共享 JupyterHub + 未验证分子直连 CRO 下单

该模式把“提案”直接当“可下单候选”，跳过确定性门禁和项目隔离，最容易造成无效合成支出、跨项目脚手架暴露和审计失败。短期看操作简单，长期会形成最昂贵的返工路径。

## 4）端到端参考架构分层

建议采用六层解耦：
1. **交互与编排层**：Foundry Agent Service 承接对话、工具编排、任务上下文与可追踪会话；
2. **CPU Airlock 质量门禁层**：零外连沙箱执行 RDKit 价态修复、PAINS 警示、生物安全规则与结构限制；
3. **GPU 对接执行层**：AKS NAP 或 Azure Batch 按批次弹性分配 `NCads_H100_v5` 进行 BioNeMo / DiffDock / AutoDock-GPU 计算；
4. **决策与签核层**：融合评分、阈值策略与药化负责人 HITL 复核，控制 CRO 下单放行；
5. **治理与合规层**：私网隔离、跨项目边界、审计账本、成本标签、数据留存策略；
6. **运营反馈层**：队列拥塞治理、命中率复盘、湿实验浪费追踪与季度 TCO 校准。

工程上建议统一 `run_id + program_id + policy_version` 三元键，确保从输入提案到下单决策全过程可回放。每个关键信号应有“来源字段、计算窗口、阈值版本、责任域”四要素，避免不同团队在同一指标上出现语义漂移。

建议将“化学可行性门禁”与“资源容量门禁”分离：前者决定候选是否进入计算链，后者决定何时以及以何优先级调度 GPU。两类门禁混用会导致质量问题被误判为容量问题，或容量问题被误判为科学问题，直接影响排障效率。

对于外部 CRO 链路，建议所有放行请求默认进入可审计队列，只有满足签核条件与证据完整性才允许提交。这样可把高代价错误拦截在系统边界，而不是在外部合成后再做补救。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: CPU Airlock + Burst GPU Docking Split | Pattern B: Commercial CADD Suite | Pattern C: Persistent GPU Workstation VMs | Pattern D: Shared JupyterHub without Deterministic Gates |
|---|---|---|---|---|
| 1) 化学可行性确定性 | 高 | 中高 | 中 | 低 |
| 2) 生物安全门禁一致性 | 高 | 中 | 中低 | 低 |
| 3) 跨项目 IP 隔离能力 | 高 | 中高 | 中 | 低 |
| 4) GPU 利用率与弹性 | 高 | 中 | 低 | 中 |
| 5) 湿实验误下单控制 | 高 | 中高 | 中 | 低 |
| 6) 企业多智能体可编排性 | 高 | 中 | 中低 | 低 |
| 7) 审计可回放完整性 | 高 | 中高 | 中 | 低 |
| 8) 策略迭代与可解释性 | 高 | 中 | 中 | 低 |
| 9) Day-2 运维负担 | `1.55 FTE` | `1.70 FTE` | `2.25 FTE` | `2.40 FTE` |
| 10) 科学试错成本尾部风险 | 低 | 中 | 中高 | 高 |
| 11) 合规与 IP 事件风险 | 低 | 中 | 中高 | 极高 |
| 12) 3-Year TCO | `$0.920M + $0.680M + $0.440M + $0.210M = $2.250M (1.00x)` | `$1.040M + $0.540M + $1.180M + $0.210M = $2.970M (1.32x)` | `$1.620M + $0.810M + $0.420M + $0.435M = $3.285M (1.46x)` | `$0.580M + $0.960M + $0.390M + $1.805M = $3.735M (1.66x)` |

矩阵解读要点：Pattern A 并非仅追求最低采购费用，而是通过确定性门禁与分段资源策略同时压低“无效计算成本”和“错误湿实验成本”。Pattern B 在专业建模能力上强，但在开放编排与成本结构上更重；Pattern C 与 D 的主要问题是质量与治理成本后置，长期尾部损耗显著。

## 6）推荐结论与反模式警示

推荐结论：
- **结论一**：将 RDKit 价态与 PAINS 拦截设为对接前硬门禁，严禁以“后续人工补查”替代；
- **结论二**：将生物安全命中与跨项目泄漏风险设为最高优先级阻断，不得降级；
- **结论三**：将 GPU 批量调度与利用率联动节流，避免高峰期误触发资源争抢；
- **结论四**：将 CRO 下单前药化负责人签核写入状态机，形成责任闭环。

反模式警示：
- 让未验证结构直接进入 GPU 对接与外部下单；
- 用共享 Notebook 承载多项目敏感分子与统一凭据；
- 只看对接吞吐不看湿实验命中和返工；
- 把生物安全规则留在人工流程而非系统动作；
- 将成本异常归咎模型质量而忽略流程门禁缺失。

补充建议：平台应建立“否决证据库”，沉淀被拦截样本与原因分布。该库既能指导规则优化，也能向管理层解释为何某些看似高分候选仍应被阻断。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

**Day 0（规则与边界定义）**：冻结化学门禁字典、生物安全规则、项目隔离边界、CRO 下单签核策略。  
**Day 1（双段式沙箱上线）**：上线 CPU Airlock + GPU Burst 池 + 私网链路 + 基础审计字段。  
**Day 2（经营化运行）**：周度命中率复盘、月度容量校准、季度 TCO 与风险再平衡。

建议设置“失败样本回放日”：每周回放被拒绝、被节流、被升级的典型批次，确认规则命中是否正确，避免误拦截影响科学探索效率。

在组织协同上，建议把药化负责人、计算平台主管、合规代表、采购代表纳入固定评审节奏。这样可在同一证据平面上讨论“科学价值、资源价值、风险价值”，减少跨团队争议。

建议再补一层“实验-计算联动看板”：把对接评分分布、拒绝原因分布、湿实验回传命中率、下单到结果时延打通到同一周报模板。这样管理层可以同时看到“计算侧看起来成功”与“实验侧是否真的产生价值”的关系，避免只优化单点 KPI。实践中，很多组织在前三个月就会发现：只要把失败样本复盘机制跑顺，模型升级频率可以下降，但有效候选命中会更稳定，预算波动也更可控。

对于供应链协同，建议将 CRO 侧交付 SLA、异常退回原因、批次完整性校验结果纳入平台策略输入，而不是停留在邮件沟通。原因是化学与生物实验链条跨组织、跨系统，一旦没有结构化回传字段，平台很难判断失败到底来自候选质量、执行偏差还是外包链路波动。把外部回传标准化后，平台就能形成闭环优化，而不是反复依赖人工猜测。

最后，建议把“可复现性”纳入一线运营 KPI：同一批候选在相同策略版本下应得到可解释且稳定的处理结果。若出现同输入不同结论，必须自动触发策略回归检测与变更冻结，避免将不稳定行为带入湿实验与采购流程。这个机制看似增加前置约束，实则是保障规模化探索效率与预算确定性的关键。

## 8）架构师常见决策问答（Q1–Q6）

Q1：为何必须先 CPU 门禁再 GPU 对接？因为错误结构越早被拦截，边际损失越低。  
Q2：为何 PAINS 与价态错误要零容忍？这类错误会显著污染后续评分与实验优先级。  
Q3：为何要对高批次请求加节流？GPU 稀缺时若无限制放量，会挤占关键项目时段。  
Q4：为何 CRO 下单必须人审签核？外部合成成本与 IP 风险不可逆，必须责任到人。  
Q5：如何平衡速度与治理？通过自动化门禁提高基础质量，把人工聚焦在高价值边界判断。  
Q6：如何判断平台成功？看命中率提升、无效下单下降、队列稳定性提升、合规事件下降是否同步成立。

建议把 Q1-Q6 固化到运营指标：Q1 对应前置拦截率，Q2 对应结构错误占比，Q3 对应批次节流命中，Q4 对应签核时效与拒绝率，Q5 对应自动化覆盖率，Q6 对应季度综合收益评分。统一指标后，平台决策可持续迭代而非依赖个人经验。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class BiopharmaCheminformaticsDockingDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    run_id: str
    program_id: str


class BiopharmaCheminformaticsDockingSandboxGuard:
    MAX_PAINS_ALERTS = 0
    MAX_MOLECULAR_WEIGHT_DALTONS = 900.0
    MAX_GPU_POOL_UTILIZATION_PCT = 85.0
    MAX_GPU_DOCKING_LIGANDS = 500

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
        program_id: object,
        zero_egress_private_sandbox_verified: object,
        biosecurity_dual_use_toxin_hit: object,
        cross_program_scaffold_access_detected: object,
        rdkit_canonical_valence_valid: object,
        pains_structural_alert_count: object,
        molecular_weight_daltons: object,
        requested_gpu_docking_ligands: object,
        gpu_pool_utilization_pct: object,
        cro_wetlab_synthesis_order_requested: object,
        medicinal_chemistry_lead_signoff_verified: object,
        docking_confidence_score: object,
    ) -> BiopharmaCheminformaticsDockingDecision:
        rid = cls._validate_non_empty_str(run_id, "run_id")
        pid = cls._validate_non_empty_str(program_id, "program_id")

        zero_egress_ok = cls._validate_bool(
            zero_egress_private_sandbox_verified, "zero_egress_private_sandbox_verified"
        )
        toxin_hit = cls._validate_bool(biosecurity_dual_use_toxin_hit, "biosecurity_dual_use_toxin_hit")
        scaffold_leak = cls._validate_bool(
            cross_program_scaffold_access_detected, "cross_program_scaffold_access_detected"
        )
        valence_valid = cls._validate_bool(rdkit_canonical_valence_valid, "rdkit_canonical_valence_valid")
        cro_requested = cls._validate_bool(
            cro_wetlab_synthesis_order_requested, "cro_wetlab_synthesis_order_requested"
        )
        lead_signed = cls._validate_bool(
            medicinal_chemistry_lead_signoff_verified, "medicinal_chemistry_lead_signoff_verified"
        )

        pains_alerts = cls._validate_int(
            pains_structural_alert_count, "pains_structural_alert_count", minimum=0, maximum=100000
        )
        molecular_weight = cls._validate_float(
            molecular_weight_daltons,
            "molecular_weight_daltons",
            minimum=0.0,
            maximum=10000.0,
        )
        docking_ligands = cls._validate_int(
            requested_gpu_docking_ligands, "requested_gpu_docking_ligands", minimum=0, maximum=10000000
        )
        gpu_utilization = cls._validate_float(
            gpu_pool_utilization_pct, "gpu_pool_utilization_pct", minimum=0.0, maximum=100.0
        )
        _ = cls._validate_float(docking_confidence_score, "docking_confidence_score", minimum=0.0, maximum=1.0)

        if lead_signed and (not cro_requested):
            raise ValueError(
                "medicinal_chemistry_lead_signoff_verified=True requires cro_wetlab_synthesis_order_requested=True"
            )

        # F1
        if toxin_hit or scaffold_leak or (not zero_egress_ok):
            return BiopharmaCheminformaticsDockingDecision(
                http_status=403,
                action="BLOCK_BIOSECURITY_TOXIN_SCREEN_OR_CROSS_PROGRAM_SCAFFOLD_LEAK",
                reasons=("biosecurity_or_isolation_violation",),
                run_id=rid,
                program_id=pid,
            )

        # F2
        if (not valence_valid) or (pains_alerts > cls.MAX_PAINS_ALERTS) or (
            molecular_weight > cls.MAX_MOLECULAR_WEIGHT_DALTONS
        ):
            return BiopharmaCheminformaticsDockingDecision(
                http_status=422,
                action="REJECT_INVALID_RDKIT_VALENCE_OR_PAINS_REACTIVITY_ALERT",
                reasons=("molecule_quality_gate_failed",),
                run_id=rid,
                program_id=pid,
            )

        # F3
        if (docking_ligands > cls.MAX_GPU_DOCKING_LIGANDS) and (
            gpu_utilization > cls.MAX_GPU_POOL_UTILIZATION_PCT
        ):
            return BiopharmaCheminformaticsDockingDecision(
                http_status=429,
                action="THROTTLE_GPU_DOCKING_BATCH_CEILING_EXCEEDED",
                reasons=("gpu_capacity_guard_triggered",),
                run_id=rid,
                program_id=pid,
            )

        # F4
        if cro_requested and (not lead_signed):
            return BiopharmaCheminformaticsDockingDecision(
                http_status=202,
                action="ESCALATE_CRO_WETLAB_SYNTHESIS_ORDER_MEDCHEM_HITL",
                reasons=("medchem_human_review_required",),
                run_id=rid,
                program_id=pid,
            )

        # F5
        return BiopharmaCheminformaticsDockingDecision(
            http_status=200,
            action="DISPATCH_GOVERNED_CHEMINFORMATICS_SANDBOX_EXECUTION",
            reasons=("all_controls_satisfied",),
            run_id=rid,
            program_id=pid,
        )


if __name__ == "__main__":
    base = dict(
        run_id="RUN-200",
        program_id="PROG-01",
        zero_egress_private_sandbox_verified=True,
        biosecurity_dual_use_toxin_hit=False,
        cross_program_scaffold_access_detected=False,
        rdkit_canonical_valence_valid=True,
        pains_structural_alert_count=0,
        molecular_weight_daltons=540.2,
        requested_gpu_docking_ligands=180,
        gpu_pool_utilization_pct=62.0,
        cro_wetlab_synthesis_order_requested=False,
        medicinal_chemistry_lead_signoff_verified=False,
        docking_confidence_score=0.89,
    )

    ok = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(**base)
    assert ok.http_status == 200 and ok.action == "DISPATCH_GOVERNED_CHEMINFORMATICS_SANDBOX_EXECUTION"

    f4 = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-202", "cro_wetlab_synthesis_order_requested": True}
    )
    assert f4.http_status == 202

    f3 = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{
            **base,
            "run_id": "RUN-429",
            "requested_gpu_docking_ligands": 760,
            "gpu_pool_utilization_pct": 90.0,
        }
    )
    assert f3.http_status == 429

    f2_valence = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-422A", "rdkit_canonical_valence_valid": False}
    )
    assert f2_valence.http_status == 422

    f2_pains = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-422B", "pains_structural_alert_count": 1}
    )
    assert f2_pains.http_status == 422

    f2_weight = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-422C", "molecular_weight_daltons": 921.3}
    )
    assert f2_weight.http_status == 422

    f1_toxin = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-403A", "biosecurity_dual_use_toxin_hit": True}
    )
    assert f1_toxin.http_status == 403

    f1_scaffold = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-403B", "cross_program_scaffold_access_detected": True}
    )
    assert f1_scaffold.http_status == 403

    f1_egress = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-403C", "zero_egress_private_sandbox_verified": False}
    )
    assert f1_egress.http_status == 403

    precedence = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{
            **base,
            "run_id": "RUN-PREC",
            "zero_egress_private_sandbox_verified": False,
            "rdkit_canonical_valence_valid": False,
            "pains_structural_alert_count": 4,
            "requested_gpu_docking_ligands": 1200,
            "gpu_pool_utilization_pct": 99.0,
            "cro_wetlab_synthesis_order_requested": True,
            "medicinal_chemistry_lead_signoff_verified": False,
        }
    )
    assert precedence.http_status == 403

    try:
        BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
            **{**base, "run_id": "RUN-ERR-BOOL-INT", "pains_structural_alert_count": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
            **{**base, "run_id": "RUN-ERR-BOOL-FLOAT", "molecular_weight_daltons": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
            **{**base, "run_id": "RUN-ERR-NAN", "molecular_weight_daltons": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
            **{
                **base,
                "run_id": "RUN-ERR-INVAR",
                "cro_wetlab_synthesis_order_requested": False,
                "medicinal_chemistry_lead_signoff_verified": True,
            }
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("BiopharmaCheminformaticsDockingSandboxGuard: all assertions passed.")

```

## 10）策略基线（JSON）

```json
{
  "policy_id": "biopharma-cheminformatics-docking-sandbox-v1",
  "description": "Deterministic policy chain for governed biopharma cheminformatics and GPU docking workloads",
  "constants": {
    "MAX_PAINS_ALERTS": 0,
    "MAX_MOLECULAR_WEIGHT_DALTONS": 900.0,
    "MAX_GPU_POOL_UTILIZATION_PCT": 85.0,
    "MAX_GPU_DOCKING_LIGANDS": 500,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "run_id": "string/non-empty",
    "program_id": "string/non-empty",
    "zero_egress_private_sandbox_verified": "bool",
    "biosecurity_dual_use_toxin_hit": "bool",
    "cross_program_scaffold_access_detected": "bool",
    "rdkit_canonical_valence_valid": "bool",
    "pains_structural_alert_count": "int/0..100000",
    "molecular_weight_daltons": "float/finite/0..10000",
    "requested_gpu_docking_ligands": "int/0..10000000",
    "gpu_pool_utilization_pct": "float/finite/0..100",
    "cro_wetlab_synthesis_order_requested": "bool",
    "medicinal_chemistry_lead_signoff_verified": "bool",
    "docking_confidence_score": "float/finite/0..1"
  },
  "cross_field_invariants": [
    "medicinal_chemistry_lead_signoff_verified => cro_wetlab_synthesis_order_requested"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_BIOSECURITY_TOXIN_SCREEN_OR_CROSS_PROGRAM_SCAFFOLD_LEAK",
      "when": [
        "biosecurity_dual_use_toxin_hit",
        "cross_program_scaffold_access_detected",
        "!zero_egress_private_sandbox_verified"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_INVALID_RDKIT_VALENCE_OR_PAINS_REACTIVITY_ALERT",
      "when": [
        "!rdkit_canonical_valence_valid",
        "pains_structural_alert_count > MAX_PAINS_ALERTS",
        "molecular_weight_daltons > MAX_MOLECULAR_WEIGHT_DALTONS"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_GPU_DOCKING_BATCH_CEILING_EXCEEDED",
      "when": [
        "requested_gpu_docking_ligands > MAX_GPU_DOCKING_LIGANDS && gpu_pool_utilization_pct > MAX_GPU_POOL_UTILIZATION_PCT"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_CRO_WETLAB_SYNTHESIS_ORDER_MEDCHEM_HITL",
      "when": [
        "cro_wetlab_synthesis_order_requested && !medicinal_chemistry_lead_signoff_verified"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "DISPATCH_GOVERNED_CHEMINFORMATICS_SANDBOX_EXECUTION",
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
let Airlock = CheminformaticsAirlockAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRunId=tostring(RunId_g), JoinProgramId=tostring(ProgramId_g),
          ZeroEgress=tobool(ZeroEgressPrivateSandboxVerified_b),
          DualUseToxinHit=tobool(BiosecurityDualUseToxinHit_b),
          CrossProgramLeak=tobool(CrossProgramScaffoldAccessDetected_b),
          ValenceValid=tobool(RdkitCanonicalValenceValid_b),
          PainsCount=toint(PainsStructuralAlertCount_d),
          MolecularWeight=todouble(MolecularWeightDaltons_d),
          CroOrder=tobool(CroWetlabSynthesisOrderRequested_b),
          LeadSignoff=tobool(MedicinalChemistryLeadSignoffVerified_b);
let Docking = GpuDockingExecutionAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRunId=tostring(RunId_g), JoinProgramId=tostring(ProgramId_g),
          LigandBatch=toint(RequestedGpuDockingLigands_d),
          GpuUtilization=todouble(GpuPoolUtilizationPct_d),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d),
          QueueLatencyMs=toint(QueueLatencyMs_d);
Airlock
| join kind=leftouter Docking on JoinRunId, JoinProgramId
| project-away JoinRunId1, JoinProgramId1
| extend GuardAction = coalesce(GuardAction, "MissingGuardAction"),
         HttpStatus = coalesce(HttpStatus, -1),
         LigandBatch = coalesce(LigandBatch, 0),
         GpuUtilization = coalesce(GpuUtilization, 0.0),
         QueueLatencyMs = coalesce(QueueLatencyMs, 0)
| summarize
    Runs=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Dispatched200=countif(HttpStatus == 200),
    AvgLigandBatch=avg(LigandBatch),
    AvgGpuUtilization=avg(GpuUtilization),
    AvgQueueLatencyMs=avg(QueueLatencyMs)
  by JoinProgramId
| order by Dispatched200 desc, Runs desc
```

## 12）端到端架构图（Mermaid）

```mermaid
flowchart TB
    A[Chemist Prompt and Compound Proposal] --> B[Zero-Egress CPU Airlock Sandbox]
    B --> C[Deterministic RDKit Valence and PAINS Screening]
    C --> D[Biosecurity Dual-Use and Program Isolation Gate]
    D --> E[GPU Docking Burst Pool on AKS NAP or Azure Batch]
    E --> F[Score Fusion and MedChem HITL Gate]
    F --> G[CRO Synthesis Order Queue with Private Link]
    G --> H[Audit Ledger and Cost Governance Loop]
```

## 13）决策守卫链路图（Mermaid）

```mermaid
flowchart LR
    F1[F1 403 Block Biosecurity Hit or Cross-Program Scaffold Leak] --> F2[F2 422 Reject Invalid Valence or PAINS Reactivity Alert]
    F2 --> F3[F3 429 Throttle GPU Docking Batch Ceiling Exceeded]
    F3 --> F4[F4 202 Escalate CRO Wet-Lab Synthesis Order MedChem HITL]
    F4 --> F5[F5 200 Dispatch Governed Cheminformatics Sandbox Execution]
```

## 14）周度治理闭环图（Mermaid）

```mermaid
flowchart LR
    W1[Monday: Screening Policy and Assay Dictionary Review] --> W2[Tuesday: RDKit and Biosecurity Rule Drift Check]
    W2 --> W3[Wednesday: GPU Docking Capacity and Queue Calibration]
    W3 --> W4[Thursday: CRO Order Governance and Signoff Replay]
    W4 --> W5[Friday: Portfolio TCO and Program Risk Reconciliation]
    W5 --> W6[Monthly: Lead Optimization Throughput and Yield Retrospective]
```

## 15）企业运营模型与治理职责

建议建立“药化科学 - 计算平台 - 合规治理 - 采购执行”四方共治模型：  
- **药化科学团队**：定义候选优先级、签核边界与实验价值判断；  
- **计算平台团队**：维护沙箱基线、工具链版本、GPU 调度与审计采集；  
- **合规治理团队**：维护生物安全规则、项目隔离策略与例外审批；  
- **采购执行团队**：维护 CRO 下单流程、成本回收和供应商履约指标。

治理关键在于把“谁能放行”写进系统，而不是放在会议纪要中。每次放行都应带上规则版本、签核人、证据链接、有效期和回滚路径。没有完整锚点的放行请求不应进入外部执行。

建议建立“争议处理时限”机制：当科学价值与治理风险冲突时，必须在限定窗口内完成证据复核与裁决归档，避免项目长期等待造成研发节奏损失。

同时应建设“模型-流程双复盘”机制：不仅看模型预测质量，也看流程门禁是否在正确阶段拦截错误。双复盘有助于避免将流程问题误归因于模型，提升改进效率。

## 16）三年 TCO 台账与拐点解读

### 16.1 三年 TCO 明细（与矩阵第 12 行一致）

| Pattern | CPU/GPU Sandbox & AI Runtime | Cheminformatics Engineering & Model Ops | Scientific Licensing, Assay Data & IP Governance | Wet-Lab Synthesis Waste & IP Risk Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | `$0.920M` | `$0.680M` | `$0.440M` | `$0.210M` | **`$2.250M (1.00x)`** |
| Pattern B | `$1.040M` | `$0.540M` | `$1.180M` | `$0.210M` | **`$2.970M (1.32x)`** |
| Pattern C | `$1.620M` | `$0.810M` | `$0.420M` | `$0.435M` | **`$3.285M (1.46x)`** |
| Pattern D | `$0.580M` | `$0.960M` | `$0.390M` | `$1.805M` | **`$3.735M (1.66x)`** |

### 16.2 成本拐点与治理含义

成本拐点主要来自三类因素：  
1. **前置门禁拐点**：越早拦截低质量候选，后续 GPU 与湿实验损耗越低；  
2. **调度治理拐点**：批量请求与池化利用率若不联动，峰值时段成本会急剧放大；  
3. **外部执行拐点**：CRO 下单一旦错误触发，返工成本与时间成本通常不可逆。

Pattern A 的价值在于把高代价错误留在可回滚的数字阶段解决，而不是在外部湿实验阶段补救。对经营层而言，这种“早拦截、可追责、可复盘”的机制比单次吞吐峰值更具长期价值。

## 17）五步落地路线图

1. **建立统一分子提案契约**：定义输入格式、结构校验字段、责任人和证据链。  
2. **上线确定性质量门禁**：价态、PAINS、生物安全、分子量规则统一自动执行。  
3. **部署弹性 GPU 对接池**：按批量与利用率联动调度，避免无序抢占。  
4. **固化 CRO 下单签核链**：将药化人审门禁编码进状态机并记录审计锚点。  
5. **运营化复盘与校准**：周看质量拦截、月看容量与成本、季看收益与风险。

每一步都应设置可量化验收标准，例如：关键门禁命中后必须 100% 阻断；签核缺失请求必须 100% 升级；高负载节流策略必须在 SLA 内恢复队列稳定。

建议采用“高价值项目先行”推进顺序，先在分子复杂度高、订单成本高的项目线落地，再复制到标准化项目线。该顺序可更快验证平台真实价值并形成可复用模板。

## 18）Good fit / Not for / RAG readiness checklist

**Good fit**：
- 多项目并行且涉及敏感先导化合物研发；  
- 需要把智能体提案链与湿实验执行链安全衔接；  
- 需要在速度、质量、合规、成本之间持续平衡。

**Not for**：
- 仅做教学或无保密要求的公开分子演示；  
- 不具备基础私网隔离和审计能力；  
- 无法提供签核责任域和外部执行治理机制。

**RAG readiness checklist**：
- 是否具备标准化分子提案与审计主键；  
- 是否具备确定性质量门禁与生物安全规则；  
- 是否具备跨项目隔离与凭据边界控制；  
- 是否具备 GPU 调度节流与队列恢复策略；  
- 是否具备 CRO 下单签核与季度成本回放闭环。

补充建议：在全量推广前，应完成一轮“错误样本压力演练”，验证平台在高误差输入下仍能稳定阻断无效订单并保留完整证据链。只有在极端场景可控后，平台规模化才具备可持续性。
