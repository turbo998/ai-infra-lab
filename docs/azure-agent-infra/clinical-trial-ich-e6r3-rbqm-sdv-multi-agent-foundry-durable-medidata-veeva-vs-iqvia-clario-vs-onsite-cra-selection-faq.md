# 临床试验 ICH E6(R3) RBQM 与 SDV 多智能体选型 FAQ：Route A（Azure AI Foundry + Durable Functions + Medidata Rave + Veeva Vault，推荐）vs Route B（IQVIA / Clario）vs Route C（现场 CRA 全量监查）vs Route D（未验证 LLM 自动关单反模式）

## 1) 执行摘要

本指南聚焦全球三期临床运营体系在 `ICH E6(R3)` 新监管语境下的核心矛盾：既要用 `RBQM` 提高异常发现与纠偏效率，又要维持盲态边界、审计可辩护性和跨区域执行一致性。
对于 `18` 项并行研究、`1,450` 站点、`42,000` 受试者、`6.8M` 年度 eCRF 事件与 `1.9M` 年度 ePRO 事件的组合，任何缺乏确定性门禁的自动化都会把偏差放大为系统性运营风险。
Route A 以 `Azure AI Foundry`、`Durable Functions`、`Medidata Rave`、`Veeva Vault` 与 `21 CFR Part 11` 审计链组合为主轴，在可解释性、时效、成本和治理韧性之间形成可落地的企业级均衡。

## 2) 工作负载基线与决策目标

数据入口采用 `Medidata Rave Web Services (RWS)` 与 `Clinical Views` 的 `ODM v1.3.2` 增量提取，按受试者、访视与表单变更时间戳执行幂等同步，并在入口层标注来源版本与站点粒度水印。
运营侧通过 `Veeva Vault CTMS` Monitoring Event 与 `eTMF` `TMF Reference Model` 工件绑定，把监查行动、偏差处置、CAPA 与关单证据建立一对一追溯关系，避免后续审计抽样时出现证据脱链。
语义血缘按 `CDISC SDTM IG v3.4` 显式覆盖 `DM`、`AE`、`EX`、`DS`、`LB`、`QS` 域，确保从采集到分析的字段映射、单位换算和版本迁移都可回放并可核验。
统计引擎对站点级多变量特征执行 `Mahalanobis distance D_M^2` 异常检测，用于捕获 digit-preference 与 vital-sign rounding fabrication 迹象，并结合核查路径给出可解释的触发原因。
低入组站点（`<8` subjects/site）采用 `Poisson-Gamma` empirical Bayes shrinkage 抑制方差漂移，避免小样本站点因偶然噪声被误判为高风险并触发不必要现场核查。
关键确定性校验规则固定为 `ICF signature timestamp <= first study procedure timestamp`，任何违反规则的记录在完成双签核前不得进入自动关单路径。
研究运营团队还需要把受试者撤回事件、方案偏离分级、实验室临界值复核与安全性随访时效并入统一事件语义层，避免同一风险在不同系统被重复计数或遗漏升级。
对于跨国站点的数据驻留限制，应在入口契约中明确本地化脱敏字段与跨区域可传输字段边界，使统计判定可用而敏感身份信息不越界扩散。
当 ePRO 与可穿戴连续流数据进入高峰时，建议对突发缺测和设备时间漂移应用独立质量标签，以免误把设备故障噪声解释为临床异常信号。

## 3) Route A 架构拆解与治理闭环

Route A 将采集网关、状态编排、统计判定、人审签核和不可篡改审计分层解耦，使模型解释能力与合规执行能力在架构上分离且可独立升级。
入口层由 `APIM` 承担身份、速率、租户策略与协议校验，执行层由 `Durable Functions` 持久化升级状态与补偿路径，解释层由 `Azure AI Foundry` 输出结构化风险摘要与处置建议。

### 3.1 控制面与数据面边界

控制面负责策略版本、审批职责、预算配额和审计锚点，数据面负责事件摄取、特征派生、评分执行与证据回放，二者通过版本契约而非脚本隐式耦合连接。
这种分层保证监管政策迭代不会破坏采集链路，同时让 Sponsor 与 CRO 在同一控制框架下执行差异化流程而不牺牲证据一致性。

### 3.2 确定性 RBQM 与 QTL 引擎

判定引擎把 `D_M^2` 多变量离群、`Poisson-Gamma` 收缩后事件率、ICF 与首次操作时序校验、Query 老化阈值与 SDV 积压率统一纳入可追溯规则图谱。
当 QTL 越界时，状态机会自动进入强制双签核分支，并冻结高影响 Query 自动关闭动作，直到医学与运营双角色完成一致性确认。

### 3.3 盲态防火墙与双签核闭环

盲态与非盲态数据通过角色域、租户域与策略域三层隔离，任何跨域读取都会触发阻断、告警与审计记录，不允许用提示词约定替代平台硬约束。
Lead CRA 与 Medical Monitor 双签核后才允许关单写回，随后将审批证据、规则版本和原始索引写入不可篡改账本以满足 `21 CFR Part 11` 可归属性要求。

### 3.4 运行韧性与可观测性

`Durable Functions` 的检查点与补偿动作确保在区域抖动、队列拥塞或上游接口短时失败场景下仍保持升级链路完整，不产生不可解释的半完成状态。
观测层持续输出 QTL breach rate、KRI trigger rate、dual-signoff latency、blinding interception ratio 与 replay success ratio，保证每次优化都在量化证据上闭环。
在中心统计监测执行层，建议把站点级风险评分拆分为数据完整性维度、方案依从维度和安全性维度，并对每个维度设置独立升级阈值与回退条件。
对于跨系统主键不一致场景，应在规则引擎之前完成受试者、访视与事件的确定性匹配，避免因为键冲突造成重复升级或证据错链。
当监查团队执行纠偏动作后，系统应记录纠偏前后关键指标差异并回写学习样本，以支持后续阈值优化和审计叙事一致化。

## 4) 旗舰 SVG 与 H5 工作台资产

下图展示控制面、数据面和盲态防火墙三泳道职责边界，确保架构评审会可直接核对监管映射、责任分配和异常处置路径。
![Clinical Trial ICH E6(R3) RBQM Multi-Agent Selection Architecture](assets/11-clinical-trial-ich-e6r3-rbqm-multi-agent-selection.svg)
- 旗舰架构 SVG：`docs/azure-agent-infra/assets/11-clinical-trial-ich-e6r3-rbqm-multi-agent-selection.svg`
- 交互式工作台 H5：`workshops/azure-agent-infra/h5/guide-573-rbqm-workbench.html`
- 7 卡评测甲板 H5：`workshops/azure-agent-infra/h5/guide-573-benchmark-cards.html`

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（商业纵向套件） | Route C（传统现场全量监查） | Route D（反模式） |
|---|---|---|---|---|
| 1. 法规映射 | 规则、签核、审计三链路闭环可回放且责任边界清晰 | 模板成熟但关键评分逻辑透明度不足且证据抽取受限 | 证据依赖人工汇总与会后补录，审计一致性明显波动 | 自动关单缺乏合规门禁，监管问询风险持续升高 |
| 2. 盲态隔离 | 角色域与租户域双重隔离并带策略拦截与告警 | 支持隔离但跨系统联调时边界一致性治理成本较高 | 依赖流程纪律与人工确认，交接期误触概率上升 | 可能跨域读取随机分组数据并破坏统计完整性 |
| 3. 发现与升级 | KRI/QTL 异常可在小时级触发升级并完成责任分发 | 触发较快但复杂自定义链路调试与验证周期更长 | 依赖现场回传与表格更新，发现到处置常跨越数周 | 触发逻辑不可验证且误报漏报并存，升级路径失控 |
| 4. SDV 资源效率 | 风险分层驱动 targeted SDV，显著降低低价值重复核查 | 策略可用但按试验扩展时授权成本持续抬升 | 全量人工核查导致差旅与人力成本持续走高 | 自动关单放大错误通过率并引发后续大规模返工 |
| 5. CDISC 血缘 | 从源事件到分析域映射均带版本封存与字段级回溯 | 主流程可追溯但深层映射导出灵活性受商业接口限制 | 跨表格与本地文件映射分散，语义一致性难长期保障 | 缺乏稳定血缘记录，监管复核时难以重建链路 |
| 6. 责任归属 | Lead CRA 与 Medical Monitor 双签核责任锚点明确 | 模板齐全但跨赞助方治理策略统一需要额外投入 | 责任常漂移到邮件与会议纪要中，追责成本偏高 | 系统缺少责任锚点，争议处理高度主观化 |
| 7. 集成弹性 | APIM MCP 网关解耦上游系统，替换与扩展成本可控 | 纵向集成效率高但跨供应商迁移存在锁定成本 | 手工桥接较多，迁移升级时需要大规模人工重构 | 短期接入看似便捷但长期重建代价与中断风险最高 |
| 8. 韧性预测 | 状态化补偿路径完备，峰值期间时延可预测可治理 | 基础性能稳定但复杂异常链路观测粒度受限 | 流程受人员节奏影响明显，峰值时延波动较大 | 故障恢复无制度化路径，扩散速度快且范围大 |
| 9. 可解释性 | 阈值与规则均可审阅，解释路径透明且可版本管理 | 关键评分模型透明度受限，检查应答准备成本偏高 | 经验驱动解释口径跨项目不一致且复用困难 | 输出不可验证且不可解释，监管辩护成功率低 |
| 10. 全球扩展 | 多区域策略模板参数化扩展并带本地法规覆盖 | 可区域化但跨法规对齐常需额外订阅与专业服务 | 区域扩展依赖本地经验复制，质量波动难避免 | 扩展越广冲突越多，平台缺乏前置法规拦截 |
| 11. 组织续航 | 自动化与制度化并行，降低人员流失造成的冲击 | 稳定性较好但预算弹性和路线主导权受合同约束 | 高强度差旅与手工核查导致流失和知识断层 | 依赖个人脚本与临时操作，组织续航能力不足 |
| 12. 三年 TCO | `$12.360M (1.00x)`，综合风险收益最优且可持续 | `$19.440M (1.57x)`，上线快但长期成本与黑箱风险偏高 | `$24.960M (2.02x)`，人工与差旅成本持续攀升 | `$41.280M (3.34x)`，返工与监管损失主导总成本 |

## 6) 法规约束映射与审计策略

Case 1（Global Oncology Phase III）：`780` 站点的肿瘤研究要求 RECIST 1.1 中央影像评估与 SAE `24h` 药物警戒协同，若关单链路无法提供规则版本和审批证据，监管问询会直接放大数据库锁定风险。
Case 2（Rare-Disease / Immunology Hybrid Trial）：跨 `670` EU/US/APAC 站点的去中心化试验需要 ePRO 与 home-nursing 协同执行，在 `ICH E6(R3)` Annex 2 语境下必须证明远程采集、角色隔离与签核链路同样可审计。
针对上述场景，审计策略要求每条高风险处置路径都能回放原始事件、映射版本、判定阈值、审批身份与时间戳，并能在检查会中做到分钟级证据定位。
若任一链路无法满足 `21 CFR Part 11` 电子签名绑定、`CDISC` 血缘追溯或盲态边界隔离要求，系统应默认回退到人工复核而非继续自动关单。

## 7) 容量假设、成本公式与仿真边界

核心差旅公式定义为 `VisitSpend_3yr = N_sites * Visits_per_site_yr * $3,400 * 3`，其中 `N_sites = 1,450`，Route C 的现场监查密度按 `6.4` visits/site/year 建模，Route A 的 targeted SDV 目标压降到 `2.6` visits/site/year。
因此仅差旅主项的三年节省可写为 `Delta_Travel = 1,450 * (6.4 - 2.6) * $3,400 * 3 = $56.20M` 级别的毛额潜力，实际落地再结合集中监测平台投入与监管准备成本进行净化修正。
计算与推理容量按 `TokenCompute_yr = Events_yr * AvgTokens_event / EffectiveTokensPerSecond` 估算，并在模型路由层加入风险分级，确保高风险事件获得更高解释预算而低风险事件走轻量路径。
监管暴露项采用 `LockSlipExposure = Delay_days * $480K/day` 评估，其中 `$480K/day` 代表 FDA BIMO Form `483` 后数据库锁定延误造成的综合损失锚点，用于比较不同路线的尾部风险承受能力。
本节所有账本输入与 H5 仿真参数保持一致，避免文档结论与可视化演示出现数值漂移。
容量治理还应覆盖提示词上下文窗口预算、工具调用并发上限与模型路由配额，以避免在高峰时段出现解释质量下降却监控不可见的隐性退化。
对于审计准备成本，可把证据检索时长、签核链路核对时长和问询答复组装时长纳入统一成本项，从而更真实反映不同路线的运营负担。
若组织采用多供应商并行策略，建议引入季度账本对账机制，核对订阅、算力、差旅、返工四类成本的偏差来源并形成可执行优化动作。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为什么在 `ICH E6(R3)` 场景下，`RBQM` 与 `SDV` 升级必须放在同一状态化工作流中执行？
**A**: 在 `18` 项并行试验与 `1,450` 站点规模下，分离脚本会导致触发、审批与关单状态漂移。统一 `Durable Functions` 可保证 `72` 小时内形成可回放闭环，并把误关单率压低到审计可接受区间。

**Q2**：为什么 Lead CRA 与 Medical Monitor 双签核必须是硬门禁而不是建议流程？
**A**: 当受试者规模达到 `42,000` 时，单角色判断误差会被放大。双签核把运营可行性与医学风险判断分离，可显著降低高影响 Query 误关概率，并提升 `21 CFR Part 11` 责任归属清晰度。

**Q3**：`Medidata Rave` 与 `Veeva Vault` 联动时如何确保 `CDISC` 血缘不失真？
**A**: 推荐对每个关键字段绑定来源系统、映射版本、转换参数与时间戳，并对 `ODM` 到 `SDTM` 的转换做版本封存。即便每年 `6.8M` 条 eCRF 增量也能保持稳定复盘能力。

**Q4**：Route B 具备成熟模板能力，为什么本轮不作为推荐路径？
**A**: `IQVIA` 与 `Clario` 在快速交付上有优势，但在高频检查问询中 Sponsor 对评分逻辑与证据导出的主导权更弱，随着 `1.9M` ePRO 事件并入，解释与联调成本持续上行。

**Q5**：Route C 的现场监查是否仍有价值，为什么只定义为补充路径？
**A**: Route C 在特殊站点稽核仍有必要，但若作为主路径，`6` 到 `10` 周信号滞后会扩大偏差积累并延迟纠偏。更合理方式是把现场监查用于高风险补充而非全量常态。

**Q6**：为什么 Route D 被定义为组织级反模式并要求策略层直接拦截？
**A**: 未验证模型直接关单并跨域读取随机分组数据会触发 `ICH E9` 统计完整性破坏、`21 CFR Part 11` 审计失败与 `483` 风险，监管后果与商业损失均不可接受。

## 9) 确定性运行时门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Sequence


@dataclass(frozen=True)
class TrialSignalRecord:
    trial_id: str
    site_id: str
    role_scope: str
    is_unblinded_dataset: bool
    has_medical_monitor_signoff: bool
    has_lead_cra_signoff: bool
    qtl_breach_score: float
    kpi_icf_to_procedure_hours: float
    kpi_query_age_hours: float
    kpi_sdv_backlog_ratio: float
    kris: tuple[float, ...]


@dataclass(frozen=True)
class ClinicalRbqmIchE6r3Guard:
    qtl_threshold: float = 1.0
    max_icf_to_procedure_hours: float = 24.0
    max_query_age_hours: float = 72.0
    max_sdv_backlog_ratio: float = 0.18

    def assert_blinding_firewall(self, records: Sequence[TrialSignalRecord]) -> None:
        for rec in records:
            if rec.role_scope == "BLINDED" and rec.is_unblinded_dataset:
                raise AssertionError(f"{rec.trial_id}/{rec.site_id}: blinded role cannot read unblinded dataset")

    def assert_dual_signoff_before_query_close(self, records: Sequence[TrialSignalRecord]) -> None:
        for rec in records:
            if rec.qtl_breach_score >= self.qtl_threshold:
                if not (rec.has_medical_monitor_signoff and rec.has_lead_cra_signoff):
                    raise AssertionError(
                        f"{rec.trial_id}/{rec.site_id}: qtl breach requires medical monitor and lead cra signoff"
                    )

    def assert_kri_and_qtl_guards(self, records: Sequence[TrialSignalRecord]) -> None:
        for rec in records:
            if rec.kpi_icf_to_procedure_hours > self.max_icf_to_procedure_hours:
                raise AssertionError(f"{rec.trial_id}/{rec.site_id}: icf-procedure lag exceeds guardrail")
            if rec.kpi_query_age_hours > self.max_query_age_hours:
                raise AssertionError(f"{rec.trial_id}/{rec.site_id}: query age exceeds guardrail")
            if rec.kpi_sdv_backlog_ratio > self.max_sdv_backlog_ratio:
                raise AssertionError(f"{rec.trial_id}/{rec.site_id}: sdv backlog exceeds guardrail")
            if not rec.kris:
                raise AssertionError(f"{rec.trial_id}/{rec.site_id}: at least one kri score is required")


def _sample_records() -> list[TrialSignalRecord]:
    return [
        TrialSignalRecord(
            trial_id="PH3-ONC-018",
            site_id="US-1042",
            role_scope="BLINDED",
            is_unblinded_dataset=False,
            has_medical_monitor_signoff=True,
            has_lead_cra_signoff=True,
            qtl_breach_score=0.82,
            kpi_icf_to_procedure_hours=6.5,
            kpi_query_age_hours=18.0,
            kpi_sdv_backlog_ratio=0.09,
            kris=(0.12, 0.18, 0.21),
        ),
        TrialSignalRecord(
            trial_id="PH3-IMM-007",
            site_id="DE-2207",
            role_scope="BLINDED",
            is_unblinded_dataset=False,
            has_medical_monitor_signoff=True,
            has_lead_cra_signoff=True,
            qtl_breach_score=1.08,
            kpi_icf_to_procedure_hours=9.0,
            kpi_query_age_hours=35.0,
            kpi_sdv_backlog_ratio=0.14,
            kris=(0.27, 0.31, 0.29),
        ),
    ]


def _run_self_test() -> None:
    guard = ClinicalRbqmIchE6r3Guard()
    records = _sample_records()
    guard.assert_blinding_firewall(records)
    guard.assert_dual_signoff_before_query_close(records)
    guard.assert_kri_and_qtl_guards(records)
    print("ClinicalRbqmIchE6r3Guard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) 控制面基础设施基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for clinical rbqm resources')
param prefix string = 'rbqm-ph3'

@description('Deployment region')
param location string = resourceGroup().location

@description('API Management service name')
param apimName string

@description('Storage account name for cdisc and audit exports')
param storageAccountName string

var lawName = '${prefix}-law'
var kvName = toLower(replace('${prefix}-kv-${uniqueString(resourceGroup().id)}', '_', '-'))

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 90
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource lawTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: '${law.name}/ClinicalRbqmAudit_CL'
  properties: {
    retentionInDays: 90
    totalRetentionInDays: 365
    schema: {
      name: 'ClinicalRbqmAudit_CL'
      columns: [
        { name: 'TimeGenerated', type: 'datetime' }
        { name: 'TrialId_s', type: 'string' }
        { name: 'SiteId_s', type: 'string' }
        { name: 'QtlScore_d', type: 'real' }
        { name: 'Decision_s', type: 'string' }
      ]
    }
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' existing = {
  name: apimName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output apimResourceId string = apim.id
output keyVaultUri string = keyVault.properties.vaultUri
output storageResourceId string = storage.id
```

## 11) 审计关联查询（KQL）

```kql
let rbqmSignals =
    ClinicalRbqmSignals_CL
    | where TimeGenerated > ago(14d)
    | project signal_trial_id = tostring(TrialId_s), signal_site_id = tostring(SiteId_s), qtl_score = todouble(QtlScore_d), kri_score = todouble(KriScore_d), signal_time = TimeGenerated;
let workflowAudit =
    ClinicalRbqmWorkflow_CL
    | where TimeGenerated > ago(14d)
    | project audit_trial_id = tostring(TrialId_s), audit_site_id = tostring(SiteId_s), decision = tostring(Decision_s), role_scope = tostring(RoleScope_s), audit_time = TimeGenerated;
rbqmSignals
| join kind=fullouter workflowAudit on $left.signal_trial_id == $right.audit_trial_id and $left.signal_site_id == $right.audit_site_id
| extend merged_trial_id = coalesce(signal_trial_id, audit_trial_id)
| extend merged_site_id = coalesce(signal_site_id, audit_site_id)
| extend merged_qtl_score = coalesce(qtl_score, 0.0)
| extend merged_kri_score = coalesce(kri_score, 0.0)
| extend merged_decision = coalesce(decision, 'UNREVIEWED')
| extend merged_role_scope = coalesce(role_scope, 'UNKNOWN')
| project-away audit_trial_id, audit_site_id
| summarize
    latest_signal_time = max(signal_time),
    latest_audit_time = max(audit_time),
    max_qtl_score = max(merged_qtl_score),
    avg_kri_score = avg(merged_kri_score),
    reviewed_sites = dcountif(merged_site_id, merged_decision != 'UNREVIEWED'),
    potential_unblinding_events = countif(merged_role_scope == 'BLINDED' and merged_decision == 'UNBLINDED_DATA_ACCESS')
  by merged_trial_id, merged_site_id
| order by max_qtl_score desc, avg_kri_score desc
```

## 12) Mermaid：控制面与数据面流向图

```mermaid
flowchart TB
    A[Site EDC and ePRO ingest via APIM MCP gateway] --> B[Deterministic RBQM engine in Durable Functions]
    B --> C[QTL and KRI breach classification]
    C --> D[Blinding firewall and role scope partition]
    D --> E[Lead CRA and Medical Monitor dual signoff]
    E --> F[EDC query closure and audit write to Confidential Ledger]
```

## 13) Mermaid：关键审批时序图

```mermaid
sequenceDiagram
    participant Site as Investigator Site
    participant APIM as APIM MCP Gateway
    participant Engine as Durable RBQM Engine
    participant CRA as Lead CRA
    participant MM as Medical Monitor
    participant Ledger as Confidential Ledger
    Site->>APIM: Submit SDV variance and protocol event bundle
    APIM->>Engine: Forward normalized CDISC payload with role scope
    Engine->>Engine: Evaluate Mahalanobis and Poisson-Gamma risk
    Engine-->>CRA: Request blinded review package and severity rationale
    CRA-->>MM: Escalate QTL breach with deterministic evidence
    MM-->>Engine: Approve or reject closure decision
    Engine->>Ledger: Persist signed decision and immutable audit trail
```

## 14) Mermaid：状态机与回退路径

```mermaid
stateDiagram-v2
    [*] --> Ingesting
    Ingesting --> RiskScoring
    RiskScoring --> BlindingFirewall
    BlindingFirewall --> AwaitingDualSignoff
    AwaitingDualSignoff --> QueryClosureApproved
    AwaitingDualSignoff --> QueryClosureRejected
    QueryClosureApproved --> AuditFinalized
    QueryClosureRejected --> CorrectiveActionOpen
    AuditFinalized --> [*]
    CorrectiveActionOpen --> RiskScoring
```

## 15) 选型决策树（Good fit vs Not for）

Case 1（Global Oncology Phase III, `780` sites）与 Case 2（Rare-Disease Hybrid, `670` sites）共同证明，监管强约束场景下必须优先保证盲态边界、签核归属和证据回放，而不是追求无门禁的表面自动化速度。
- Good fit：需要 `ICH E6(R3)` 与 `21 CFR Part 11` 双重审计可辩护、要求 `CDISC` 域级血缘可回放、并且必须在多区域并发下保持稳定升级闭环的 Sponsor 或大型 CRO。
- Good fit：希望把现场监查从全量模式转向风险分层 targeted SDV，并通过确定性门禁把误关单与返工损失压缩到可量化区间的运营团队。
- Good fit：要求 `Medidata Rave`、`Veeva Vault`、中心统计监测和签核审计形成统一控制面的企业级项目组合。
- Not for：只追求最短上线时间且不愿承担规则治理、审计演练与证据工程建设成本的临时性实验项目。
- Not for：允许跨域读取盲态数据、接受黑箱评分且无法提供事件级回放证据的组织环境。
- Not for：把未验证模型直接置于高影响 Query 关单路径并绕过双签核机制的流程设计。

## 16) 三年 TCO 与 ROI 账本

### 16.1 三年成本六列表（单位：USD Million）

| 路线 | 计算与运行时 | 平台与运维 | 人工与合规运营 | 事故与监管返工损失 | 三年总计 |
|---|---:|---:|---:|---:|---:|
| Route A（Foundry + Durable + 确定性 RBQM） | `$3.240M` | `$3.120M` | `$2.880M` | `$3.120M` | **`$12.360M (1.00x)`** |
| Route B（IQVIA / Clario 纵向套件） | `$10.080M` | `$2.760M` | `$2.880M` | `$3.720M` | **`$19.440M (1.57x)`** |
| Route C（现场 CRA 全量监查） | `$2.160M` | `$3.360M` | `$12.000M` | `$7.440M` | **`$24.960M (2.02x)`** |
| Route D（未验证 LLM 自动关单） | `$1.920M` | `$2.640M` | `$6.000M` | `$30.720M` | **`$41.280M (3.34x)`** |

### 16.2 ROI 解释与敏感性结论

从账本可见，Route A 相比 Route C 的三年节省为 `$12.600M`，节省率 `50.5%`；相比 Route D 的三年节省为 `$28.920M`，节省率 `70.1%`，并且在合规风险暴露上呈现更低尾部损失。
当 QTL breach rate 上升、签核时延拉长或站点规模继续扩张时，Route A 的状态化治理仍能把风险增量限制在可解释区间，而 Route C 与 Route D 的返工与锁库损失会呈非线性放大。
因此 ROI 结论不应只看平台费用，而应联合评估差旅压降、误关单减少、审计准备时长缩短和锁库延误损失收敛四个维度。

## 17) 五步落地路线图与组织治理建议

1. Phase 1: Day 0–30，完成 `RWS/Clinical Views` 增量提取契约、`Veeva Vault` 事件映射与 `CDISC` 域级血缘字段清单固化；Exit Gate：可在沙箱重放任意单站点事件链并验证字段完整性。
2. Phase 2: Day 31–60，落地 `D_M^2` 与 `Poisson-Gamma` 统计判定、ICF 时序硬门禁和 QTL 升级状态机；Exit Gate：高风险事件可在 `72h` 内完成自动升级并进入待签核状态。
3. Phase 3: Day 61–90，接入 Lead CRA 与 Medical Monitor 双签核流程、完善盲态隔离策略与审计账本写入；Exit Gate：随机抽样 `100` 条高风险关单均可输出完整签核证据包。
4. Phase 4: Day 91–135，部署多区域容量与故障演练机制，建立统一观测看板与月度成本归因；Exit Gate：跨区域故障演练期间回放成功率达到既定阈值且无证据链中断。
5. Phase 5: Day 136–180，执行监管模拟审查与运营制度化收口，固化变更门禁和季度回归基准；Exit Gate：检查会可在分钟级定位任意事件的规则版本、审批记录与原始索引。
该五阶段路线图强调先固化数据契约与规则基线，再逐步扩展到跨区域韧性和监管演练，确保每个阶段都有可量化退出条件而非主观完成判断。
在实际推进中，建议由临床运营、质量合规、平台工程和统计团队共管阶段门禁，减少单一职能视角带来的实施偏差。

## 18) 交付检查清单与来源

Day-0 / Day-2 Go-Live Verification Checklist（上线验证与运行稳定性核对）：

- [ ] Day-0：验证盲态与非盲态租户隔离策略，执行渗透测试确认无法跨域读取 DMC 非盲态数据。
- [ ] Day-0：验证 `21 CFR Part 11` 电子签名绑定链路，抽样检查签名身份、时间戳、审批理由与不可篡改写入一致性。
- [ ] Day-0：验证 `CDISC SDTM IG v3.4` 域级血缘回放，覆盖 `DM/AE/EX/DS/LB/QS` 字段映射与版本哈希。
- [ ] Day-0：冻结 QTL 阈值与统计模型版本，确认变更门禁要求回归证据与审批记录齐备。
- [ ] Day-0：验证 `ICF signature timestamp <= first study procedure timestamp` 规则在异常样本上的阻断有效性。
- [ ] Day-2：验证 `Mahalanobis D_M^2` 异常识别结果与人工复核一致率，并检查 digit-preference 伪造样本的命中情况。
- [ ] Day-2：验证 `Poisson-Gamma` 收缩在 `<8 subjects/site` 低入组站点上的稳定性，确认未产生系统性误报。
- [ ] Day-2：验证 Lead CRA + Medical Monitor 双签核后关单写回链路，确保未签核记录无法绕过状态机。
- [ ] Day-2：验证 DMC 非盲态隔离防火墙与审计告警联动，确认跨域访问请求全部留下可追踪证据。
- [ ] Day-2：验证容量与成本看板，确认 Route A / B / C / D 账本输出与 H5 卡片中的 `$12.360M/$19.440M/$24.960M/$41.280M` 一致。

补充校核说明：上线后首月应按周复核站点风险排序变化、签核队列拥塞分布与异常回放成功率，确保模型解释、规则判定与人工执行保持一致。
补充治理说明：对跨区域站点的本地法规差异应建立参数化策略层，不以人工口头约定替代系统约束，避免在审计抽样时出现策略证据缺失。
补充运营说明：当方案修订触发字段新增或编码变化时，必须同步更新血缘映射版本与回放脚本，并记录影响范围和回归结果，防止历史案例不可复现。
补充风险说明：对于连续出现的高频疑难 Query，建议建立专项根因库并固化处置模板，使后续试验能够复用已验证策略并缩短监管答复准备时间。
来源标签（中文，覆盖官方文档、监管框架、实测数据与仿真数据）：
- 官方文档（official_docs）：Azure AI Foundry、Durable Functions、APIM、Confidential Ledger、Medidata Rave、Veeva Vault 公开能力说明。
- 监管框架（anonymized_reported）：ICH E6(R3)、ICH E9、21 CFR Part 11、EU Annex 11、CDISC SDTM IG v3.4。
- 实测数据（measured）：本地演练中的状态机时延、签核链路完整性与回放成功率样本。
- 仿真数据（synthetic）：不同路线在规模扩展、QTL 波动和锁库延误下的成本敏感性曲线。
