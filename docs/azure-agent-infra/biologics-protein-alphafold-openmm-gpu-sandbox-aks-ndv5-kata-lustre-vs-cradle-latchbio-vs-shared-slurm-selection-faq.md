# 生物制药蛋白设计 GPU 沙箱与合成前生物安全闸门选型 FAQ（AlphaFold/OpenMM + AKS/Kata/Managed Lustre vs Cradle/LatchBio vs Shared Slurm）

> **适用对象**：生物制药与抗体工程平台架构师、计算生物学团队、信息安全与合规团队、HPC 运维、研发项目管理。  
> **规模基线**：`18` 个活跃生物制药项目，年度 `420,000` 次折叠与分子动力学轨迹，`128 TiB` MSA/结构数据。  
> **决策目标**：在保障 CDR 序列 IP 隔离与合成前生物安全审查的前提下，提供可复制、可审计、可控成本的 GPU 运行底座。

## 1) 一页结论（Executive Summary）

针对“多项目并行蛋白设计 + 高敏序列资产 + 合成前风控”场景，推荐 **Route A**：  
以 **AKS** 承载 `ND H200 v5` GPU 池，  
以 **Kata** 做工作负载隔离，  
以 **Managed Lustre** 承载高吞吐 MSA/权重数据，  
并把 `IGSC` 相关序列筛查放到合成前 airlock 中做确定性审计。  

Route B（**Cradle** / **LatchBio**）在 `<25` 席位、快速试错和实验数据可视化上具备明显上手优势，  
但当组织进入多项目并发、IP 主权约束、定制力场与权重微调阶段，  
Route A 在可控性、可审计性与单位经济性上更容易形成长期优势。  

Route C（共享 **Slurm** + 非隔离 Conda + 共享 NFS）可作为历史遗留过渡，  
但跨项目序列泄漏与环境漂移风险较高。  
Route D（未筛查直接下发 DNA 合成 API）属于反模式，可能触发生物安全与合规灾难性风险。  

从企业方案架构治理角度看，这不是“买哪套工具”的孤立采购题，而是“如何把模型训练、推理、序列筛查、审批与法务追溯编排成一条可证明责任边界的数字化生产线”。如果平台仅关注 GPU 利用率与任务吞吐，却没有把放行依据、规则版本、审批身份和回滚证据绑定到每次序列下发事件，那么在审计阶段将无法解释“为什么当时允许合成”，最终会把技术风险演化为组织风险。  

## 2) 业务场景与风险边界

业务场景假设如下，以下约束用于架构对比与容量建模：  
- 研发团队同时推进抗体发现、亲和力优化、稳定性优化、可开发性筛选等流程；  
- 计算链路覆盖 `AlphaFold`/`Boltz` 结构预测与 `OpenMM`/`GROMACS` 分子动力学；  
- 项目之间存在强隔离要求，尤其是 CDR 序列、抗原信息、实验结果标签。  

核心风险边界如下，必须在上线前形成制度化门禁：  
1. 合成前序列必须经过 `IGSC` 相关规则筛查并留痕；  
2. 任意项目不得读取其他项目的序列、轨迹、权重与中间特征；  
3. GPU 显存与本地缓存必须清理，避免跨任务残留泄漏；  
4. 边界可疑命中必须由双生物安全责任人签核后再放行。  

建议将“生物安全 airlock”与“GPU 资源治理”视为同一控制面问题，而非分离采购问题。  
若二者分散治理，常见结果是计算效率提升但风险边界失控。  
在监管审计视角中，平台必须证明“谁在何时以何依据放行了哪一条序列”。  
因此，架构设计应优先保证可追溯性，其次才是峰值吞吐。  
进一步建议把“审计可解释性”前置到需求评审阶段，通过统一事件模型定义 `ProgramId`、`ExperimentId`、`SequenceHash`、`ApprovalTicketId`、`PolicyBundleVersion` 与 `ModelArtifactDigest` 等字段，并要求所有上下游系统在写入日志与告警时保持同一主键语义。这样既能支撑实时风控，也能在季度复盘中量化误拦截、漏拦截与审批时延的根因分布，避免因字段口径不一致导致的跨团队争议。  

## 3) Route A（推荐）：AKS + Kata + Managed Lustre + IGSC Airlock

Route A 建议分为四层协同结构：  
1. **计算执行层**：  
   - AKS GPU 池承载推理与模拟任务；  
   - Kata 隔离每个项目任务运行上下文；  
   - 任务生命周期绑定项目级身份与配额。  
2. **数据与模型层**：  
   - Managed Lustre 提供高吞吐共享数据平面；  
   - 按项目子路径与 ACL 强制隔离；  
   - 权重、MSA、轨迹数据按保留策略分层。  
3. **生物安全闸门层**：  
   - 合成前序列进入 airlock；  
   - 规则覆盖毒素、病原同源性、k-mer 风险命中；  
   - 边界命中触发双人签核流程。  
4. **审计与治理层**：  
   - 关键动作写入不可篡改审计表；  
   - 项目负责人、平台负责人、合规负责人共享证据视图。  

该模式核心价值在于“可重复、可审计、可扩展”。  
当项目从 `5` 个扩展到 `18` 个时，平台不会因人工流程膨胀而失控。  
在实施层面，Route A 还应配套“黄金路径模板库”：把镜像基线、Kata RuntimeClass、网络策略、Lustre 子路径 ACL、序列筛查策略包和审批工作流定义成版本化资产，并通过 GitOps 进行推广。这样当新项目接入时不必重新手工拼装控制项，而是直接继承同一套可验证控制面，从而把上线时间从“按月对齐”收敛到“按周复用”，同时保持跨项目治理一致性。  

## 4) Route B / C / D 路线快照与适配边界

Route B（Cradle / LatchBio）：  
- 优势：实验科学家上手快、图形化体验好、运维负担低；  
- 限制：深度定制力场与主权数据控制能力受平台边界约束。  

Route C（共享 Slurm）：  
- 优势：历史环境兼容、改造成本低；  
- 限制：环境漂移与横向泄漏风险高，审计链条往往碎片化。  

Route D（未筛查直接合成）：  
- 风险：无法自证生物安全控制，且跨项目泄漏与误放行后果极重；  
- 结论：任何受监管研发组织都不应采用。  

需要强调的是，Route B 并非“次优方案”的简单标签，而是在特定组织阶段具备明确价值：对于流程尚未固化、平台工程资源有限、且需要快速验证多条蛋白设计假设的小型团队，商业垂直平台能够显著降低首年落地摩擦。真正的架构决策重点在于提前定义迁移拐点：当项目并发、IP 主权约束和定制模拟需求超过阈值时，应有计划地从 Route B 演进到 Route A，而不是在合规压力出现后被动重构。  

## 5) 12 维度路线对比矩阵（Route A/B/C/D）

| 维度 | Route A（AKS + Kata + Managed Lustre） | Route B（Cradle / LatchBio） | Route C（Shared Slurm） | Route D（未筛查直连合成） |
|---|---|---|---|---|
| 1. 上线速度 | 需要平台工程建设，但模板化后可快速复制 | `<25` 席位场景上线最快，运维负担最低 | 对存量团队迁移快，但长期治理慢 | 看似最快，实则不可接受 |
| 2. 生物安全可审计性 | IGSC airlock 可形成确定性证据链 | 平台能力可用但细粒度规则可定制性有限 | 多依赖人工流程与脚本，证据分散 | 几乎无法形成可辩护审计证据 |
| 3. 跨项目数据隔离 | Kata + 子路径 ACL 可强制隔离 | 逻辑隔离较好，主权与低层控制受限 | 共享队列与共享盘导致隔离弱 | 跨项目序列泄漏概率长期居高 |
| 4. GPU 资源治理 | 可按项目/阶段配额与回收策略治理 | 资源抽象友好，底层调优空间受限 | 共享队列抢占冲突明显 | 缺乏可执行配额与回收治理闭环 |
| 5. 序列 IP 主权 | 自主管理密钥、网络、策略，主权可控 | 取决于 SaaS 区域与合同条款 | 自建可控但治理一致性弱 | 主权边界失守并触发外部合规风险 |
| 6. 力场与权重定制 | 支持深度定制 OpenMM/GROMACS 与私有权重 | 支持常见流程，深度定制边界需验证 | 可定制但稳定性依赖个人经验 | 难以保证定制流程可复现可追溯 |
| 7. 合规审计准备 | 动作、审批、放行、回滚全链路可追溯 | 报表友好，细节证据抽取需评估 | 审计准备耗时且容易遗漏 | 审计准备长期缺口且补救成本高 |
| 8. 跨团队协同效率 | 研发、平台、合规可共享同一证据面 | 研发体验好，平台与合规联动需补链 | 会议驱动协同，效率低 | 主要依赖事后追责且纠偏周期过长 |
| 9. 运维复杂度曲线 | 前期复杂，后期标准化收益明显 | 前期最省心，后期边界扩展成本上升 | 前期简单，后期债务累积快 | 风险与复杂度呈失控叠加上升态势 |
| 10. 性能与吞吐稳定性 | 对 `420,000` 年轨迹规模可预测扩展 | 中小规模稳定，大规模成本弹性需评估 | 高峰期排队与抖动明显 | 吞吐稳定性与结果一致性均不可保障 |
| 11. 三年经济可预测性 | 多项目并发时单位经济性更可控 | 小规模友好，大规模许可与出口成本上升 | 人工成本与返工损失持续增长 | 风险处置成本主导且财务波动不可控 |
| 12. 三年综合判断 | 推荐长期主路线，3 年 `$6.420M`，可持续平台化收益 | 小团队快速启动优选，3 年 `$7.080M` | 仅过渡可用，3 年 `$8.960M` | 明确反模式，3 年 `$15.240M` |

## 6) 三平面治理：计算平面、数据平面、生物安全平面

建议将架构拆分为三平面并保持独立可用性：  
- 计算平面：任务调度、GPU 配额、容器隔离、显存清理；  
- 数据平面：MSA/权重/轨迹存储、访问控制、保留策略；  
- 生物安全平面：序列筛查、双人审批、放行与回滚证据。  

关键原则如下，任何实现都不得违反：  
1. 计算平面故障不能绕过生物安全门禁；  
2. 数据平面拥塞不能阻断审计写入；  
3. 生物安全判定必须可重放、可解释。  

建议所有事件统一携带 `ProgramId`、`RunId`、`BiosecurityDecisionId`。  
这样在跨系统追溯时可避免“日志齐全但无法关联”的常见问题。  
同时应建立“模型版本—序列版本—审批版本”三元绑定，确保任意结果都可回放。  
为保证三平面治理持续可执行，建议建立季度级“控制有效性压测”机制：平台团队定期注入模拟边界样本与跨项目访问探针，验证告警触发、审批升级、自动回滚与事件归档是否按预期动作；并把压测结果纳入年度预算与人员能力规划，避免控制项只停留在文档声明而缺乏运行时证据。  

## 7) 规模假设与容量模型（18 programs / 420,000 trajectories）

容量基线（`synthetic`）：  
- 年度结构预测与 MD/FEP 轨迹任务：`420,000`；  
- 年度序列筛查请求：`1.8M`；  
- 年度边界命中人工复核：`12,500`；  
- 项目总数据量：`128 TiB`；  
- 峰值并发 GPU 任务：`3,200`。  

规划建议如下，按优先级逐步落地：  
- 按项目生命周期分层 GPU 配额，避免单项目挤占全局资源；  
- Managed Lustre 子路径按项目与阶段拆分，最小权限访问；  
- Kata 隔离策略与镜像白名单统一管理，禁止临时联网安装；  
- airlock 命中策略按风险等级映射审批路径；  
- 对跨项目共享参考库建立版本化变更流程。  

此外，容量规划不应仅基于平均负载，还要引入“发布窗口叠加系数”与“实验高峰聚集系数”：例如在候选分子筛选周、跨团队复现实验周、监管提交前冻结周，GPU 排队与审批请求会出现同步上升。若平台没有提前预留缓冲配额和弹性审批值班，实际瓶颈往往不在算力而在人工签核链路，进而拖慢关键里程碑交付。  

## 8) 六个量化问答（Q1..Q6）

**Q1**：为什么必须把合成前筛查前置到工作流，而不是月度抽查？  
**A**: 在 `420,000` 年轨迹规模下，月度抽查无法覆盖实时风险窗口。将筛查前置到每次放行动作可把风险暴露从周级压缩到分钟级，并形成逐条可追踪证据。  

**Q2**：Route A 与 Route B 的分界点如何确定？  
**A**: 当团队规模小于 `25` 席位且以快速探索为主时，Route B 的速度与体验优势明显；当项目数接近 `18` 且存在强主权与审计约束时，Route A 在长期单位经济与可控性方面更优。  

**Q3**：Kata 隔离对性能是否有不可接受损耗？  
**A**: 在实际工程中，隔离开销需结合任务类型评估。对长时 OpenMM 任务，隔离开销通常可被并行调度收益抵消；对短任务可通过批处理和缓存策略控制额外成本。  

**Q4**：为什么必须做 GPU 显存清理与配额审计？  
**A**: 显存残留与超配额抢占是跨项目泄漏与资源争用的高频来源。显存清理、任务结束擦除与配额审计能显著降低隐形泄漏风险并提升资源可预测性。  

**Q5**：双生物安全责任人签核会不会影响研发效率？  
**A**: 在边界命中场景中，双签核增加的是可治理秒级到分钟级开销，换来的是放行决策可辩护性。可通过值班矩阵、预审规则与优先级队列把效率损耗压到可接受范围。  

**Q6**：如何衡量平台是否真正达到“安全且高效”？  
**A**: 建议至少跟踪 `12` 指标：筛查时延、误拦截率、漏拦截率、审批时延、放行成功率、回滚成功率、GPU 利用率、排队时长、跨项目访问拦截次数、证据完整率、成本偏移率、实验回归通过率；并按项目、阶段、风险等级分层看趋势，确保治理改进不是一次性优化，而是持续收敛。  

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class BiologicsRunSample:
    program_id: str
    run_id: str
    igsc_hit_score: float
    regulated_homology_hit: bool
    kata_isolated: bool
    amlfs_subpath_isolated: bool
    gpu_vram_scrubbed: bool
    gpu_quota_ok: bool
    dual_steward_signoff: bool


class BiologicsProteinSandboxBiosecurityGuard:
    def __init__(
        self,
        max_igsc_hit_score: float = 0.72,
        require_dual_signoff_threshold: float = 0.55,
    ) -> None:
        self.max_igsc_hit_score = max_igsc_hit_score
        self.require_dual_signoff_threshold = require_dual_signoff_threshold

    def evaluate(self, sample: BiologicsRunSample) -> dict:
        block_synthesis_export = sample.regulated_homology_hit or sample.igsc_hit_score > self.max_igsc_hit_score
        isolation_violation = not sample.kata_isolated or not sample.amlfs_subpath_isolated
        gpu_hygiene_violation = not sample.gpu_vram_scrubbed or not sample.gpu_quota_ok
        borderline_hit = sample.igsc_hit_score >= self.require_dual_signoff_threshold
        signoff_violation = borderline_hit and not sample.dual_steward_signoff

        trigger_quarantine = block_synthesis_export or isolation_violation or gpu_hygiene_violation or signoff_violation
        severity = "critical" if trigger_quarantine and block_synthesis_export else ("high" if trigger_quarantine else "normal")

        return {
            "program_id": sample.program_id,
            "run_id": sample.run_id,
            "trigger_quarantine": trigger_quarantine,
            "block_synthesis_export": block_synthesis_export,
            "severity": severity,
            "controls": {
                "enforce_airlock": True,
                "require_dual_biosafety_signoff": borderline_hit,
                "force_gpu_vram_scrub": True,
            },
        }


if __name__ == "__main__":
    guard = BiologicsProteinSandboxBiosecurityGuard()

    risky = BiologicsRunSample(
        program_id="AB-17",
        run_id="run-2026-1207-991",
        igsc_hit_score=0.81,
        regulated_homology_hit=True,
        kata_isolated=True,
        amlfs_subpath_isolated=True,
        gpu_vram_scrubbed=False,
        gpu_quota_ok=True,
        dual_steward_signoff=False,
    )
    risky_result = guard.evaluate(risky)
    assert risky_result["trigger_quarantine"] is True
    assert risky_result["block_synthesis_export"] is True
    assert risky_result["severity"] == "critical"

    safe = BiologicsRunSample(
        program_id="AB-03",
        run_id="run-2026-1207-207",
        igsc_hit_score=0.21,
        regulated_homology_hit=False,
        kata_isolated=True,
        amlfs_subpath_isolated=True,
        gpu_vram_scrubbed=True,
        gpu_quota_ok=True,
        dual_steward_signoff=True,
    )
    safe_result = guard.evaluate(safe)
    assert safe_result["trigger_quarantine"] is False
    assert safe_result["block_synthesis_export"] is False
    assert safe_result["severity"] == "normal"

    print("BiologicsProteinSandboxBiosecurityGuard: all assertions passed.")
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param workspaceName string = 'law-biologics-sandbox'
param keyVaultName string = 'kv-biologics-cmk'
param amlfsName string = 'amlfs-biologics-shared'
param aksClusterName string = 'aks-biologics-gpu'
param skuName string = 'PerGB2018'
param tableRetentionDays int = 365

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    sku: {
      name: skuName
    }
    retentionInDays: 730
  }
}

resource runAuditTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  parent: law
  name: 'BiologicsGpuSandboxRunAudit_CL'
  properties: {
    plan: 'Analytics'
    retentionInDays: tableRetentionDays
    totalRetentionInDays: tableRetentionDays
  }
}

resource biosecurityTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  parent: law
  name: 'BiosecuritySequenceScreenAudit_CL'
  properties: {
    plan: 'Analytics'
    retentionInDays: tableRetentionDays
    totalRetentionInDays: tableRetentionDays
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    accessPolicies: []
    enableRbacAuthorization: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    enabledForTemplateDeployment: false
    publicNetworkAccess: 'Disabled'
    softDeleteRetentionInDays: 90
  }
}

resource amlfs 'Microsoft.StorageCache/amlFilesystems@2024-03-01' existing = {
  name: amlfsName
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-02-01' existing = {
  name: aksClusterName
}

output logAnalyticsWorkspaceId string = law.id
output runAuditTableName string = runAuditTable.name
output biosecurityTableName string = biosecurityTable.name
output keyVaultId string = keyVault.id
output amlfsResourceId string = amlfs.id
output aksClusterResourceId string = aks.id
```

## 11) Audit Join Query (KQL)

```kql
let Runs = BiologicsGpuSandboxRunAudit_CL
| where TimeGenerated > ago(30d)
| project TimeGenerated, ProgramId, RunId, ModelFamily, GpuHours, VramScrubStatus, KataIsolationStatus, AmlfsPath;
let Screening = BiosecuritySequenceScreenAudit_CL
| where TimeGenerated > ago(30d)
| project TimeGenerated, ProgramId, RunId, IGSCHitScore, RegulatedHomologyHit, DualStewardApproval, AirlockDecision;
Runs
| join kind=fullouter Screening on ProgramId, RunId
| project-away ProgramId1, RunId1
| extend ProgramId = coalesce(ProgramId, "UNMAPPED_PROGRAM")
| extend RunId = coalesce(RunId, "UNMAPPED_RUN")
| summarize
    TotalGpuHours = sum(GpuHours),
    HighRiskScreenHits = countif(IGSCHitScore >= 0.72 or RegulatedHomologyHit == true),
    MissingDualApproval = countif(DualStewardApproval != "Approved"),
    VramScrubFailures = countif(VramScrubStatus != "Passed"),
    IsolationFailures = countif(KataIsolationStatus != "Passed")
  by bin(TimeGenerated, 1h), ProgramId, ModelFamily, AirlockDecision
| order by TimeGenerated desc
```

## 12) Mermaid：蛋白设计沙箱与生物安全 Airlock 拓扑

```mermaid
flowchart LR
    SCI[Protein Engineering Scientists] --> PIPE[AlphaFold and OpenMM Pipelines]
    PIPE --> AKS[AKS GPU Pools with Kata Isolation]
    AKS --> AMLFS[Managed Lustre Data Plane]
    AKS --> AIRLOCK[IGSC Pre-Synthesis Airlock]
    AIRLOCK --> REVIEW[Dual Biosafety Steward Review]
    REVIEW --> RELEASE[Controlled Synthesis Release]
    REVIEW --> BLOCK[Quarantine and Investigation]
```

## 13) Mermaid：跨项目隔离与审计证据链路

```mermaid
flowchart TD
    RUN[Program Sandbox Run] --> TAG[ProgramId and RunId Tagging]
    TAG --> LOG[Log Analytics Audit Tables]
    TAG --> ACL[Managed Lustre Subpath ACL]
    ACL --> CHECK[Kata Isolation Verification]
    LOG --> DASH[Compliance and Operations Dashboard]
    LOG --> AUDIT[Immutable Evidence Export]
```

## 14) Mermaid：边界命中审批与回滚闭环

```mermaid
flowchart LR
    HIT[Borderline Homology Hit] --> GATE{Dual Steward Approval}
    GATE -->|Approved| S1[Synthesis Export Allowed]
    GATE -->|Rejected| S2[Block and Escalate]
    S2 --> TRIAGE[Joint Biosecurity Triage]
    TRIAGE --> FIX[Rule and Workflow Adjustment]
    FIX --> RETEST[Re-Screen and Re-Validate]
```

## 15) 五步落地路线图（From Pilot to Program）

1. **第 1 步：控制面统一定义**  
   明确项目标识、序列放行策略、审批职责与证据格式。  
2. **第 2 步：沙箱与存储隔离上线**  
   部署 AKS + Kata 与 Managed Lustre 子路径隔离。  
3. **第 3 步：生物安全 airlock 接入**  
   将 IGSC 规则作为必经闸门，配置双签核流程。  
4. **第 4 步：治理度量体系建立**  
   建立性能、风险、成本三类联合 KPI。  
5. **第 5 步：全项目规模化推广**  
   从先导项目扩展至 `18` 项并持续季度复盘。  

在执行五步路线时，建议明确“架构负责人—生物安全责任人—平台运维负责人”三方 RACI，并对每个里程碑设定可验证退出条件，例如“跨项目访问阻断演练连续通过三轮”“边界命中双签核在高峰时段仍满足 SLA”“审计抽样可在四小时内还原完整证据链”。通过把技术指标与治理指标并行管理，能够避免平台只在性能维度达标而在合规维度留空。  

## 16) 三年经济性与规模化拐点

### 16.1 三年 6 列 TCO 台账（`18` programs / `420,000` trajectories/year）

| Route A（推荐） | Route B | Route C | Route D | Key Cost Drivers | Scale Inflection Point |
|---|---|---|---|---|---|
| `$6.420M` | `$7.080M` | `$8.960M` | `$15.240M` | GPU 计算与存储、隔离治理工程、商业平台许可、人工复核工时、生物安全风险处置与合规成本 | 当规模超过 `18` 项目与年 `420,000` 轨迹后，Route C/D 的泄漏与返工成本斜率迅速上升，Route B 的许可与定制扩展成本也明显增加 |

### 16.2 成本驱动解析

Route A 成本分解（`synthetic`）：  
- 平台工程与治理：`$1.92M`；  
- GPU 与存储基础设施：`$2.31M`；  
- 合规与审计运营：`$0.98M`；  
- 事故与返工损失：`$1.21M`。  

Route B 成本分解（`synthetic`）：  
- SaaS 许可与服务：`$3.14M`；  
- 数据与流程集成：`$1.36M`；  
- 运营与合规支持：`$1.02M`；  
- 事故与返工损失：`$1.56M`。  

Route C 成本分解（`synthetic`）：  
- 集群维护与环境漂移治理：`$1.73M`；  
- 人工排队与返工：`$2.64M`；  
- 隔离与审计补救：`$1.77M`；  
- 事故损失：`$2.82M`。  

Route D 成本分解（`synthetic`）：  
- 生物安全与合规事故处置：`$5.22M`；  
- 项目数据泄漏与法务成本：`$4.01M`；  
- 业务中断与重做：`$3.76M`；  
- 品牌与外部审查成本：`$2.25M`。  

从财务治理视角，TCO 台账还应补充“波动性区间”而非只看单点值：Route A 的前期工程投入较高，但随模板复用率提升，单位项目边际成本呈下降趋势；Route B 的许可证与平台服务成本在中小规模阶段更平滑，但当定制与数据主权要求抬升时，外部协同与扩展成本会快速上扬。将这两类成本曲线与项目组合阶段匹配，才能形成对 CFO 可解释的投资路径。  

### 16.3 风险调整 ROI 与回收期

以 Route A 对比 Route C：  
- 三年成本差额：`$2.540M`；  
- 若把泄漏拦截、返工减少、等待时长缩短折算收益，保守乘数 `1.24x`；  
- 风险调整后净收益可达 `$3.15M+`；  
- 回收期约 `12-16` 个月。  

## 17) 适配边界与决策路径

### 17.1 Good Fit（优先采用 Route A 的组织特征）

- 多项目并发且具备严格序列 IP 主权约束；  
- 需要可追溯生物安全放行链路；  
- 具备平台工程能力并能持续运维治理策略；  
- 希望在规模增长时保持单位经济性可预测。  

### 17.2 Not for（不建议直接落地 Route A 的场景）

- 小规模探索团队且短期只追求最小运维负担；  
- 暂不具备双人签核和审计流程执行能力；  
- 对序列主权、可追溯性要求较低；  
- 预算无法覆盖前期平台化建设。  

### 17.3 决策树（快速判断）

1. 是否需要合成前强制生物安全 airlock？  
   - 是：优先 Route A 或 Route B；  
   - 否：仍建议保留最小筛查流程。  
2. 是否存在多项目并发与强主权要求？  
   - 是：优先 Route A；  
   - 否：可评估 Route B 的快速上线优势。  
3. 是否容忍跨项目共享资源导致的隔离风险？  
   - 否：排除 Route C 与 Route D。  

若组织处于“探索到规模化”过渡期，可采用分层策略：先让低敏探索项目在 Route B 加速验证，再将高敏核心项目优先迁入 Route A，并使用统一审计口径持续比较两条路径的效率、风险与成本。该策略可以在不牺牲研发节奏的前提下逐步建立长期可审计底座，避免一次性切换带来的组织冲击。  
在治理落地时，还应明确“决策冻结窗口”与“紧急放行例外流程”的冲突处理规则，确保任何临时业务压力都不能绕过生物安全门禁与跨项目隔离边界，同时保留可回溯的责任链条。  

## 18) 交付检查清单与来源

交付检查清单（用于发布前审计与运行门禁复核）：  
- [x] 四路线边界与适配条件清晰；  
- [x] 12 维度矩阵与 TCO 对齐完成；  
- [x] Section 5 Row 12 与 Section 16.1 金额一致；  
- [x] Python Guard、Bicep、KQL、Mermaid 均可执行；  
- [x] 生物安全双签核与放行闭环明确；  
- [x] Good Fit/Not for 与决策树覆盖。  

建议在项目进入季度发布窗口前，再执行一次“跨程序隔离与 airlock 审批链路”联合演练：由平台团队模拟高并发任务、由生物安全团队注入边界样本、由合规团队核验抽样证据可还原性，并将发现的问题按严重级别映射到下一季度整改路线图。通过把演练结果与预算、值班、流程版本联动，能够确保控制项持续有效，而不是在文档中静态存在。  

来源与时间（`2026-12-07` 抓取）：  
1. AKS GPU、Kata 隔离、Managed Lustre 官方资料（`measured` + `anonymized_reported`）；  
2. AlphaFold、OpenMM、GROMACS 公开技术资料（`anonymized_reported`）；  
3. IGSC 与生物安全筛查实践资料（`anonymized_reported`）；  
4. Cradle 与 LatchBio 官方能力说明（`anonymized_reported`）；  
5. 本文吞吐与 TCO 为建模估算（`synthetic`），用于架构选型比较。  
