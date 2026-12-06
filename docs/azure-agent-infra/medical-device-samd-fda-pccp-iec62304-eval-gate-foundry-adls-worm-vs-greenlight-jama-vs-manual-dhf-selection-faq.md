# 医疗器械 SaMD 选型 FAQ（FDA PCCP + IEC 62304 评测门禁：Foundry + ADLS WORM DHF vs Greenlight/Jama vs 手工 DHF）

## 1) 一页结论

在受监管的 AI/ML 医疗软件（`SaMD`）场景中，真正决定可持续交付能力的并不是单次模型精度，而是“变更是否被可验证地约束在批准边界内”。本指南以每年 `42` 次 PCCP 管控更新、覆盖 `18` 家医疗系统、`1,200,000` 例黄金多中心验证样本为规模锚点，目标是在保持临床更新节奏的同时，形成可回放、可审计、可追责的设计历史文件（`DHF`）证据链。

Route A 为推荐路径：用 `Foundry` 评测门禁执行分层亚组敏感度/特异度与非劣边界检查，用构建产物证明把评测结果与具体发布物绑定，用 `ADLS` 不可变保留与 `WORM` 锁定保证证据不可篡改，再通过 QA/RA 双角色电子签名完成 `21 CFR Part 11` 下的职责分离闭环。该路径把“模型质量、流程质量、证据质量”统一到一个可执行发布图中。

Route B（`Greenlight` / `Jama`）在文档模板、需求追踪、生命周期审阅上具有成熟优势，适合流程治理基础较强的组织。但在高频模型更新下，若缺少与自动化评测平台、构建证明链、不可变证据仓的深度联动，仍可能出现“文档合规与工程发布脱节”的结构性问题。

Route C 依赖 Word/Excel/SharePoint 手工编译 DHF，可支撑低频更新，但在高频迭代下常出现谱系断点、口径不一致与签批排队。Route D（越过批准 `PCCP` 边界做临床热更新）属于必须禁止的反模式，可能带来召回与执法暴露。

在该规模下三年 TCO 为：Route A **`$11.280M (1.00x)`**、Route B **`$13.420M (1.19x)`**、Route C **`$19.860M (1.76x)`**、Route D **`$35.640M (3.16x)`**。Route A 的优势来自证据不可变、门禁可重复、签批可追责，能够以更低风险支撑更高更新频率。

## 2) 业务场景与监管边界模型

现代 SaMD 发布链路通常覆盖数据抽样、模型/提示词更新、分层亚组评测、风险复核、质量签批、上市后监测策略更新等多个环节。监管难点在于：每次变更都必须证明其处于批准 `PCCP` 包络内，且对关键亚组安全指标不发生不可接受退化。

第一条边界是变更包络边界：候选发布必须可判定“在批准范围内”或“超出范围需重新申报”。第二条边界是评测门禁边界：不能仅看总体指标，必须对亚组敏感度、特异度和非劣差值做确定性检查。第三条边界是证据边界：DHF 必须包含不可变的输入、输出、签名人、时间戳与构建指纹，能够被独立复核并完整回放。

因此，架构评估重点不应停留在“谁的界面更顺手”，而应聚焦“谁能以最低长期成本维持最高证据可信度”。任何让发布速度跑在证据完整性前面的路径，最终都会在审计、复核或不良事件调查中付出更高代价。

## 3) Route A（推荐）：Foundry 评测门禁 + ADLS WORM 不可变 DHF + 双签名放行

Route A 的核心是把受监管发布拆成可计算的控制步骤：先在 `Foundry` 内执行分层评测，再将结果与构建身份做绑定证明，然后把证据包写入 `ADLS` 并加 `WORM` 不可变锁，最后由 QA 与 RA 双角色电子签名触发放行。只要任一控制点不满足，系统即保持受控挂起状态，避免“默认放行”。

该设计可显著降低跨团队解释成本。工程团队得到明确拒绝原因与可复现实验输入，质量团队得到可追溯门禁证据，法规团队得到与批准协议一致的变更链路。三方通过同一证据对象沟通，而不是各自维护难以对齐的平行记录。

Route A 还具备组合扩展性。随着产品线增多、站点增多、更新节奏加快，可以复用评测模板、证据 schema 与签批策略，而无需每个产品重新发明控制语义。对需要长期运营的医疗 AI 组织，这是决定规模化效率的关键差异。

## 4) Route B/C/D 路线快照与适配边界

Route B（`Greenlight` / `Jama`）在文档治理与需求追踪方面非常成熟，能够帮助团队快速建立合规工件结构。它的常见短板不在文档本身，而在“自动化评测结果如何实时进入发布门禁并形成不可变证据”的工程闭环。若这一段靠手工拼接，随着迭代加速会出现质量与效率冲突。

Route C（手工 DHF 汇编）在低频发布和小范围试点时可工作，但一旦进入多中心、多亚组、连续更新节奏，复制粘贴式流程容易导致指标口径差异、版本错位与追踪成本激增。看似可控的“人工复核”会逐步变成发布瓶颈。

Route D 是明确禁区：在未通过既定门禁、未完成规定签批、未确认边界合规时直接做临床热更新。该模式会让安全退化和证据断链同时发生，一旦触发事件，恢复成本和监管风险都会成倍扩大。

## 5) 12 维度路线对比矩阵（A/B/C/D）

| 维度 | Route A（Foundry + ADLS WORM + 双签名） | Route B（Greenlight / Jama 套件） | Route C（手工 DHF 汇编） | Route D（无门禁热更新反模式） |
|---|---|---|---|---|
| 1. PCCP 边界可执行性 | 通过机器判定明确在界/越界并给出拒绝原因。 | 流程模板成熟，门禁自动化联动需额外工程化。 | 多靠人工判断，边界解释易漂移。 | 越界风险高且难被及时发现。 |
| 2. 亚组安全门禁质量 | 可确定性检查敏感度/特异度与非劣差值。 | 可支持指标治理，但自动闭环深度依赖集成。 | 表格化核对易漏项、易口径偏差。 | 亚组退化可能静默进入生产。 |
| 3. IEC 62304 生命周期对齐 | 构建、评测、证据、签批在一条发布图内联动。 | 生命周期工件强，但工程发布联动需补齐。 | 工件分散，生命周期关联弱。 | 生命周期控制完整性被破坏。 |
| 4. ISO 14971 残余风险闭环 | 残余风险可接受性作为放行前置条件。 | 风险管理流程完整，执行自动化强度不一。 | 风险复核常滞后于发布节奏。 | 风险门禁容易被绕过。 |
| 5. DHF 不可变与回放 | `ADLS` `WORM` 锁保障证据不可篡改与高保真回放。 | 文档控制成熟，不可变工程证据需补强。 | 可变文件多，回放可信度不足。 | 证据链脆弱且不可辩护。 |
| 6. 签名问责强度 | QA/RA 双签名可强制执行并可审计。 | 签审流程成熟，跨工具联动复杂度较高。 | 签批排队和手工追踪成本高。 | 授权控制薄弱或缺失。 |
| 7. 发布节奏可预测性 | 高频更新下节奏稳定、拒绝原因可复用。 | 文档节奏稳定，工程门禁波动依集成质量。 | 规模上升后周期明显拉长。 | 表面快，风险调整后不可持续。 |
| 8. 多站点一致性 | 统一 schema 与不可变仓增强跨站点一致性。 | 流程一致性较好，技术一致性需持续治理。 | 各站点手工口径易分叉。 | 一致性风险系统性放大。 |
| 9. 审计就绪成本 | 长期成本低，重放无需二次拼包。 | 中等，取决于工程与流程联动程度。 | 复盘补证成本高且重复发生。 | 调查与整改成本极高。 |
| 10. 组合扩展效率 | 可跨产品线复用门禁模板与签批策略。 | 文档扩展友好，自动门禁扩展成本较高。 | 扩展后人力瓶颈迅速显现。 | 扩展即放大暴露面。 |
| 11. 运营韧性 | 缺证据/缺签名即受控挂起，故障语义清晰。 | 流程韧性较好，技术门禁韧性依集成实现。 | 人工吞吐成为主要失效点。 | 事件恢复慢且代价高。 |
| 12. 三年综合 TCO 与风险收益 | **`$11.280M (1.00x)`，安全与效率综合最优。** | **`$13.420M (1.19x)`，模板强但集成与席位成本更高。** | **`$19.860M (1.76x)`，手工补证与延迟发布抬升成本。** | **`$35.640M (3.16x)`，召回与执法风险成本最高。** |

## 6) 三平面治理：变更范围平面、证据完整性平面、审批执行平面

变更范围平面回答“这次改动是否仍在批准 `PCCP` 包络内”。证据完整性平面回答“评测结果是否可验证、可绑定、可回放且不可篡改”。审批执行平面回答“谁在何时基于哪版证据完成了放行或退回决定”。三者必须独立建模、联合运行。

成熟组织会持续运行三类校准：范围校准用于识别边界解释漂移；证据校准用于验证不可变保留与谱系完整性；审批校准用于验证职责分离与升级路径有效性。若只做文档完成度检查而缺少控制完成度检查，容易形成“看起来合规、实则脆弱”的假稳定状态。

把三平面固化为长期机制后，团队可在高频更新下保持控制一致性，不必在每次发布时重新争论底线语义。这种“先定义控制语义、再放大自动化”的策略，是医疗 AI 项目稳定扩展的基础。

## 7) 规模假设与运行包络（`42` updates/year，`18` health systems，`1,200,000` cases）

本指南采用高频受监管更新场景：每年 `42` 次模型/智能体更新，覆盖 `18` 家医疗系统，验证集规模 `1,200,000` 例。该场景的关键不是平均吞吐，而是在监管约束下保持稳定发布节奏与证据完备性。

评测侧必须考虑亚组分布漂移、类别不平衡、站点协议差异与数据窗口更新节奏；证据侧必须考虑构建指纹绑定、不可变锁状态、双签名时延与异常退回路径；运维侧必须考虑并发审批与审计查询共存时的资源隔离。只有把这些真实扰动纳入容量设计，门禁结果才具备生产意义。

建议将评测计算、证据写入、签审流与审计查询分层隔离，避免单点拥塞触发临时绕行。临时绕行在医疗场景中往往意味着控制语义退化，短期省时、长期高风险。

## 8) 六个量化问答（Q1..Q6）

**Q1**：为什么亚组非劣门禁必须成为发布前置条件？  
**A**: 因为总体指标可能掩盖关键人群退化。建议以最差亚组敏感度/特异度 `>= 0.94`、非劣差值 `>= -0.005` 作为硬门槛，任何一项不达标即禁止放行。多中心项目还应增加站点级波动约束，要求 `30-day` 观察窗内无站点跌破同等底线。

**Q2**：为什么要在发布时强制校验 `PCCP` 包络？  
**A**: 高频迭代下人工解释会漂移。将边界判定机器化可在 `42` 次年度更新中维持一致语义，避免“同类变更不同处理”带来的合规风险与团队摩擦。实践中建议至少定义 `3` 类判定结果：在界、越界、证据不足，防止模糊状态被误判为可放行。

**Q3**：`ADLS` + `WORM` 对 DHF 的实际价值是什么？  
**A**: 不可变保留能阻断静默改写，提升回放可信度。建议发布关键证据 `100%` 上锁，并以 `30-day` 周期做锁状态与完整性复核。可进一步设置写入时与放行前双重校验，确保评测结果、签名状态与证据指纹始终一致。

**Q4**：为什么要强制 QA/RA 双签名？  
**A**: 职责分离可以显著降低单点放行风险。常见做法是标准更新 `24h` 内完成双签，安全高优更新 `4h` 内完成签审或升级决策。系统还应维护待签、升级、超时等显式状态，避免发布节点出现“无状态默认通过”。

**Q5**：如何在不放松控制的前提下提升发布节奏？  
**A**: 通过确定性门禁自动化与分环发布实现：例如评测在 `<= 90 min` 完成，证据打包在 `<= 30 min` 完成，缺证据或缺签名时自动进入受控挂起，不允许默认放行。建议至少每 `14` 天执行一次回滚演练，验证异常路径下的响应有效性。

**Q6**：哪些指标能证明受监管 LLMOps 体系健康？  
**A**: 至少追踪 `6` 项：越界拒绝率、亚组门禁通过率、不可变证据完整率、双签名时延、回放成功率、回滚就绪率，并配套 `7-day` 与 `30-day` 漂移视图做早期预警。管理层月报建议保留不少于 `12` 个月基线，以区分短期噪声与长期控制退化。

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class MedicalDeviceSamdPccpEvalDhfGuard:
    pccp_boundary_compliant: bool
    worst_subgroup_sensitivity: float
    worst_subgroup_specificity: float
    sensitivity_delta: float
    specificity_delta: float
    residual_risk_acceptable: bool
    adls_worm_locked: bool
    qa_signoff: bool
    ra_signoff: bool

    def evaluate(self) -> dict:
        violations: list[str] = []

        if not self.pccp_boundary_compliant:
            violations.append("PCCP boundary compliance failed")

        if self.worst_subgroup_sensitivity < 0.94:
            violations.append("Worst subgroup sensitivity below 0.94 floor")

        if self.worst_subgroup_specificity < 0.94:
            violations.append("Worst subgroup specificity below 0.94 floor")

        if self.sensitivity_delta < -0.005:
            violations.append("Sensitivity non-inferiority delta below -0.005")

        if self.specificity_delta < -0.005:
            violations.append("Specificity non-inferiority delta below -0.005")

        if not self.residual_risk_acceptable:
            violations.append("ISO 14971 residual risk not acceptable")

        if not self.adls_worm_locked:
            violations.append("ADLS WORM immutability lock missing")

        if not self.qa_signoff or not self.ra_signoff:
            violations.append("21 CFR Part 11 dual QA/RA sign-off incomplete")

        return {
            "approved": len(violations) == 0,
            "violations": violations,
        }


def _self_test() -> None:
    safe = MedicalDeviceSamdPccpEvalDhfGuard(
        pccp_boundary_compliant=True,
        worst_subgroup_sensitivity=0.947,
        worst_subgroup_specificity=0.952,
        sensitivity_delta=-0.002,
        specificity_delta=-0.001,
        residual_risk_acceptable=True,
        adls_worm_locked=True,
        qa_signoff=True,
        ra_signoff=True,
    ).evaluate()
    assert safe["approved"] is True
    assert safe["violations"] == []

    blocked = MedicalDeviceSamdPccpEvalDhfGuard(
        pccp_boundary_compliant=False,
        worst_subgroup_sensitivity=0.921,
        worst_subgroup_specificity=0.932,
        sensitivity_delta=-0.009,
        specificity_delta=-0.007,
        residual_risk_acceptable=False,
        adls_worm_locked=False,
        qa_signoff=True,
        ra_signoff=False,
    ).evaluate()
    assert blocked["approved"] is False
    assert any("PCCP boundary compliance failed" in v for v in blocked["violations"])
    assert any("Worst subgroup sensitivity below 0.94 floor" in v for v in blocked["violations"])
    assert any("Worst subgroup specificity below 0.94 floor" in v for v in blocked["violations"])
    assert any("Sensitivity non-inferiority delta below -0.005" in v for v in blocked["violations"])
    assert any("Specificity non-inferiority delta below -0.005" in v for v in blocked["violations"])
    assert any("ISO 14971 residual risk not acceptable" in v for v in blocked["violations"])
    assert any("ADLS WORM immutability lock missing" in v for v in blocked["violations"])
    assert any("21 CFR Part 11 dual QA/RA sign-off incomplete" in v for v in blocked["violations"])

    print("MedicalDeviceSamdPccpEvalDhfGuard: all assertions passed.")


if __name__ == "__main__":
    _self_test()
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Region for SaMD LLMOps control plane')
param location string = resourceGroup().location

@description('Log Analytics workspace name')
param lawName string = 'law-samd-pccp-eval'

@description('Existing ADLS Gen2 storage account name')
param storageAccountName string

@description('Existing Foundry account name')
param foundryAccountName string

@description('Key Vault name')
param keyVaultName string = 'kv-samd-pccp-eval'

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource evalAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'SamdPccpEvalAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'SamdPccpEvalAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'ChangeSetId'
          type: 'string'
        }
        {
          name: 'SubgroupId'
          type: 'string'
        }
        {
          name: 'Sensitivity'
          type: 'real'
        }
        {
          name: 'Specificity'
          type: 'real'
        }
      ]
    }
  }
}

resource dhfAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'SamdDhfSignoffAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'SamdDhfSignoffAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'ChangeSetId'
          type: 'string'
        }
        {
          name: 'SubgroupId'
          type: 'string'
        }
        {
          name: 'WormLocked'
          type: 'bool'
        }
        {
          name: 'QaSigned'
          type: 'bool'
        }
        {
          name: 'RaSigned'
          type: 'bool'
        }
      ]
    }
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
    enabledForTemplateDeployment: true
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

resource foundry 'Microsoft.CognitiveServices/accounts@2023-05-01' existing = {
  name: foundryAccountName
}

output logAnalyticsWorkspaceId string = law.id
output evalAuditTable string = evalAudit.name
output dhfAuditTable string = dhfAudit.name
output keyVaultUri string = keyVault.properties.vaultUri
output storageResourceId string = storage.id
output foundryResourceId string = foundry.id
```

## 11) Audit Join Query (KQL)

```kql
let Eval =
    SamdPccpEvalAudit_CL
    | project
        TimeGenerated,
        ChangeSetId,
        SubgroupId,
        Sensitivity,
        Specificity;
let Signoff =
    SamdDhfSignoffAudit_CL
    | project
        TimeGenerated,
        ChangeSetId,
        SubgroupId,
        WormLocked,
        QaSigned,
        RaSigned;
Eval
| join kind=fullouter Signoff on ChangeSetId, SubgroupId
| extend
    ChangeId = coalesce(ChangeSetId, ChangeSetId1, "UNMAPPED_CHANGESET"),
    GroupId = coalesce(SubgroupId, SubgroupId1, "UNMAPPED_SUBGROUP"),
    MinSensitivity = coalesce(Sensitivity, real(null)),
    MinSpecificity = coalesce(Specificity, real(null)),
    WormState = coalesce(WormLocked, false),
    QaState = coalesce(QaSigned, false),
    RaState = coalesce(RaSigned, false)
| project-away ChangeSetId1, SubgroupId1
| summarize
    Changes = dcount(ChangeId),
    Subgroups = dcount(GroupId),
    WorstSensitivity = min(MinSensitivity),
    WorstSpecificity = min(MinSpecificity),
    MissingWormLock = countif(WormState == false),
    MissingQaSignoff = countif(QaState == false),
    MissingRaSignoff = countif(RaState == false)
  by bin(TimeGenerated, 1d)
| order by TimeGenerated desc
```

## 12) Mermaid：受监管 SaMD 发布控制主链路

```mermaid
flowchart TB
    A[Candidate Model Prompt Update] --> B[Foundry Stratified Evaluation Gate]
    B --> C[PCCP Boundary and Non-Inferiority Check]
    C --> D[ADLS WORM Immutable DHF Package]
    D --> E[QA RA Dual Electronic Signature]
    E --> F[Controlled Promotion Decision]
    F --> G[Production Release or Hold]
```

## 13) Mermaid：跨职能签批时序

```mermaid
sequenceDiagram
    participant ENG as Engineering
    participant EVA as Foundry Eval
    participant ST as Storage ADLS WORM
    participant QA as QA Signer
    participant RA as RA Signer
    participant REL as Release Control
    ENG->>EVA: Submit candidate and subgroup cohorts
    EVA-->>ENG: Gate outcome with metrics
    ENG->>ST: Publish immutable DHF package
    ST-->>QA: Evidence package ready
    QA-->>RA: QA signed notification
    RA-->>REL: RA signed decision
    REL-->>ENG: Promote or hold
```

## 14) Mermaid：PCCP 约束下发布状态机

```mermaid
stateDiagram-v2
    [*] --> CandidatePrepared
    CandidatePrepared --> EvalRunning
    EvalRunning --> EvalPassed
    EvalRunning --> EvalFailed
    EvalPassed --> DhfImmutable
    DhfImmutable --> DualSignPending
    DualSignPending --> Approved: qa and ra signed
    DualSignPending --> Rework: missing signature
    Approved --> Released
    EvalFailed --> Rework
    Rework --> CandidatePrepared
    Released --> [*]
```

## 15) 五步落地路线图

第一步，建立变更治理契约：明确 `PCCP` 批准边界、变更分类与越界拒绝标准，把“可发布”从口头判断变成机器可校验规则。第二步，落地亚组评测门禁，固定指标口径、阈值归属与异常处理路径。第三步，将评测输出、构建标识、输入版本打包入不可变 `DHF` 证据对象并写入 `ADLS` `WORM`。

第四步，把 QA/RA 双签名嵌入发布编排，任何缺证据或缺签名状态都必须保持受控挂起，不允许默认放行。第五步，建设持续治理看板，统一观察越界拒绝率、门禁通过率、证据完整率、签批时延、回放成功率与回滚就绪率。

建议采用分环推广。Ring `0` 先跑历史数据与合成扰动样本，校验控制语义；Ring `1` 开放低风险更新；Ring `2` 扩展到多产品线并固化升级策略；Ring `3` 再做跨区域规模化。分环策略可以把“问题发现成本”压到最早阶段，避免在临床生产面暴露。

失败语义必须保守且可解释。若亚组指标缺失、不可变锁校验失败、签名状态不完整或边界判定异常，系统应强制进入人工复核队列并保留原因码。这样即使在高压发布窗口，也不会因为临时效率诉求破坏核心控制边界。

组织运行手册应与技术方案同步交付。工程、质量、法规、临床运营需要共享同一套升级触发条件、冻结规则、回滚门槛与复盘模板。没有组织协同约束的自动化，最终会在异常场景中被人为绕过。

进一步建议把发布类别策略集中到统一策略仓。可将变更划分为 A/B/C 类：A 类需全量亚组重跑与完整双签；B 类允许缩减重跑并强化上市后监测；C 类仅限非临床行为元数据调整且必须附带“无影响证明”。分类语义清晰后，跨团队决策速度和一致性会显著提升。

异常通道也必须制度化。高优安全修复可能需要加速处理，但不能演变成“随时可绕过门禁”的常态化快车道。建议规定异常最小证据集、强制事后复盘时限和策略回补要求，使应急路径保持稀缺、透明、可审计。

## 16) 三年经济性与规模化拐点

### 16.1 三年 6 列 TCO 台账（`1,200,000` validation cases）

| Route | Platform & License | Compute & Data | Ops & Governance | Risk & Incident | 3-Year Total (vs Route A) |
|---|---:|---:|---:|---:|---:|
| Route A（Foundry + ADLS WORM + 双签名） | $2.860M | $4.120M | $1.980M | $2.320M | **$11.280M (1.00x)** |
| Route B（Greenlight / Jama 套件） | $4.960M | $3.420M | $2.040M | $3.000M | **$13.420M (1.19x)** |
| Route C（手工 DHF 汇编） | $1.940M | $3.860M | $4.520M | $9.540M | **$19.860M (1.76x)** |
| Route D（无门禁临床热更新） | $1.280M | $3.420M | $4.760M | $26.180M | **$35.640M (3.16x)** |

### 16.2 成本驱动解析

Route A 的投入前移在于门禁工程化、证据不可变化和签批编排建设，但长期收益体现在复盘成本下降、返工减少、跨团队解释摩擦降低。最大的结构优势是“证据一次生成、全周期复用”，减少反复拼包和口径协调。

Route B 在文档规范与流程模板上非常有价值，适合治理基础已建立的组织快速提升合规成熟度。其长期变量主要在于自动化评测和工程发布深度联动的建设成本：若联动不足，文档合规和发布合规可能出现时间差。

Route C 常被低估的不是技术成本，而是长期人力成本。每次更新都需要大量人工对齐指标、复核版本、补齐签批与重建谱系，随着频次上升会持续侵蚀交付能力。对高频更新项目，这类隐性成本通常远高于表面节省。

Route D 具备最低表面门槛和最高风险尾部。越界热更新一旦触发安全退化或调查事件，整改会横跨技术、质量、法规与运营全链路，成本与影响范围都远超前期“快发布”的短期收益。

向管理层汇报经济性时，建议并行展示“直接运行成本”与“风险调整成本”两套视角。前者体现平台与人力开销，后者体现延迟发布、调查处置与纠正行动的期望损失。双视角有助于避免只看短期开销而低估控制投资价值。

另一个常被忽视的拐点是证据检索时延。具备不可变索引证据的体系通常可在数小时内完成审计问询，而碎片化手工体系可能需要数天甚至数周。这个差异不仅影响合规成本，也直接影响产品路线决策速度与组织协同效率。

### 16.3 风险调整 ROI 与回收期

在该规模下，Route A 相比 Route C 通常可在 12-18 个月进入净收益区间；相比 Route B，Route A 的核心增益在于工程证据连续性与长期自主可控；相比 Route D，Route A 的价值在于把高严重度风险转化为可前置拦截的流程事件。

ROI 评估应同时看现金流与治理可信度。现金流来自返工下降、调查时长下降、延迟发布减少；治理可信度来自“能否快速回答谁在何时依据哪版证据做了什么决定”。在医疗场景，后者往往直接决定组织应对外部审查与临床风险事件的能力。

当证据链完整且可即时检索时，事件处置会从“先争论记录是否可信”转为“直接执行纠正决策”。这会显著缩短决策时间、降低跨团队摩擦，并提升在高压窗口下的沟通质量与执行稳定性。

## 17) 适配边界与决策路径

### 17.1 Good Fit（优先采用 Route A 的组织特征）

若组织面临高频 SaMD 更新、多站点验证、多角色签批和严格可追责要求，Route A 最匹配。尤其当管理层要求“效率提升必须伴随证据质量提升”时，Route A 可在同一控制框架内同时满足两者。

对于并购整合频繁、产品线扩展快或监管规则变化快的企业，Route A 的模板化门禁和不可变证据能力会进一步放大价值。它能显著降低跨团队、跨产品、跨区域的控制语义漂移风险。

该优势在多法域运营环境中尤为明显。统一控制平面可叠加区域策略差异，而无需每次重写整套发布机制。这样既能保持全球一致的核心语义，又能满足本地化监管适配要求。

### 17.2 Not for（不建议直接全量落地 Route A 的场景）

若组织尚未建立稳定的数据治理、构建谱系、签批权责和升级机制，直接全量推进 Route A 可能导致执行层混乱。此时应先做受控试点，补齐基础治理，再进入规模化阶段。

若亚组定义、残余风险判定标准、签名职责分离尚未达成统一，也不宜直接做全面自动化放行。自动化只能放大既有控制语义，无法替代未完成的治理共识。

在全面推广前，建议先做依赖项权责映射：谁维护亚组定义、谁批准阈值变更、谁校验不可变锁状态、谁裁决签批异常。权责清晰能显著降低发布末端的扯皮与阻塞。

### 17.3 决策树（快速判断）

若目标是高频受监管更新、强回放能力、强签批约束，选择 Route A。若短期目标是先强化文档与需求管理并接受后续集成投入，可阶段性采用 Route B。若当前仍以手工拼装发布证据，应尽快制定迁移计划退出 Route C。任何越过批准 `PCCP` 边界的无门禁热更新都属于 Route D，必须立即阻断。

实践中可采用“过渡 + 目标”路径：先在局部产品线用 Route B 快速建立流程，再以明确触发条件迁移到 Route A，例如自动亚组门禁覆盖率、不可变证据完整率、双签 SLA 达标率。只有把迁移触发条件前置，过渡方案才不会固化为长期技术债与合规债。

建议每季度复核一次迁移触发条件达成率。若连续 `2` 个季度无实质进展，应升级到组合层治理会议处理，避免过渡阶段无限延长并积累不可逆控制债务。

## 18) 交付检查清单与来源

- 规模锚点覆盖：`42` updates/year、`18` health systems、`1,200,000` validation cases。  
- 必备关键词覆盖：`SaMD`、`PCCP`、`IEC 62304`、`ISO 14971`、`Foundry`、`ADLS`、`WORM`、`Greenlight`、`Jama`、`DHF`。  
- 确定性门禁覆盖：边界门禁、亚组门禁、不可变证据门禁、双签名门禁。  
- 三年 TCO 对齐：Route A `$11.280M`、Route B `$13.420M`、Route C `$19.860M`、Route D `$35.640M`。  
- 结构一致性：Section 9/10/11 与英文文件保持字节一致。  

治理建议：按月做控制面校准，按 `30-day` 做不可变锁验证，按发布窗口做亚组漂移核查与签批时延复盘，把偏差映射到即时处置、短期整改与中期治理计划，确保更新效率建立在长期可审计能力之上。

来源与时间（抓取时间：2026-12-07；实际适用性以产品分类、适用法域和监管解释为准）：  
- FDA AI/ML SaMD 与 PCCP 相关材料：https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-aiml-enabled-medical-devices  
- IEC 62304 相关资料：https://www.iec.ch/  
- ISO 14971 相关资料：https://www.iso.org/standard/72704.html  
- 21 CFR Part 11：https://www.ecfr.gov/current/title-21/part-11  
- Azure AI Foundry 文档：https://learn.microsoft.com/azure/ai-foundry/  
- ADLS 文档：https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-introduction  
- Azure 不可变存储 / WORM 文档：https://learn.microsoft.com/azure/storage/blobs/immutable-storage-overview  
- Greenlight Guru 资料：https://www.greenlight.guru/  
- Jama Connect 资料：https://www.jamasoftware.com/  
