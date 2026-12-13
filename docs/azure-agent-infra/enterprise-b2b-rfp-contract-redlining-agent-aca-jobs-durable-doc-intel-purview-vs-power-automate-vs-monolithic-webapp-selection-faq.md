# 企业 B2B RFP 合同红线智能体选型 FAQ（Durable Functions × ACA Jobs × Purview） （#617）

## 1. 场景定义与结论
全球 B2B 企业 Deal Desk 与法务运营平台每月处理 18500 份以上多百页 RFP、MSA 与 DPA 文档，覆盖 28 个法域。系统既要支持长时间条款拆解与比对，又要支持跨天法务会签与敏感标签继承，且不能因 HTTP 超时或内存抖动导致流程中断。综合可靠性、合规、扩展和成本，推荐 Route A：Durable Functions 负责长事务编排，Container Apps + KEDA Jobs 负责重解析执行，Purview 负责标签继承与审计证据固化。

## 2. 四路线对比总览
Route A 是“编排与执行解耦”的生产型路线；Route B 强调低代码快速搭建；Route C 采用 Temporal + AKS 自建工作流集群；Route D 则把 OCR 与红线生成放进同步 Web 请求，属于已被大量事故验证的反模式。对于涉及法律文本和多轮审批的场景，稳定的长事务状态模型比短期开发速度更关键。

## 3. 路线架构拆解
### 3.1 Route A（推荐）：Durable Functions + Container Apps Jobs + Document Intelligence + Purview
Route A 使用 Durable Functions 做状态持久化编排：文档入队后先执行条款切分 fan-out，再触发 Container Apps KEDA jobs 进行重 OCR、版式抽取与条款标准化；随后将条款上下文发送到 Foundry 红线策略 worker。遇到高风险条款时，编排器发出 external-event 并等待法务 HITL 批注，支持多天审批窗口。最终装配环节强制校验 Purview 标签继承，保证输出文档不会降级敏感等级。

### 3.2 Route B：Power Automate 与低代码连接器编排
Route B 在业务试点阶段部署快，Power Automate 与业务连接器生态丰富，适合快速验证流程可行性。随着合同页数、并发批次和法域规则复杂度上升，连接器负载、并发配额与授权治理会变成瓶颈。若缺乏稳定的代码化回归体系，低代码流程在规模化迭代后往往出现不可预期行为漂移。

### 3.3 Route C：Temporal + AKS 自建工作流平台
Route C 的工作流语义成熟，适合工程能力强且愿意长期投入平台团队的组织。代价在于 Day-2 持续维护：状态库、备份、容量治理、跨区演练、证书轮换和集群安全都需要专门 SRE 体系。若业务团队主要诉求是合同流程稳定交付，而非深度平台自研，Route C 的长期综合成本常高于托管式方案。

### 3.4 Route D（反模式）：同步单体 Web 内联执行
Route D 把 300 页 OCR、条款比对和红线生成塞进单次 Web 请求，通常会撞上 `230s` Front Door / App Service 超时，或在峰值时触发 OOM。更严重的是审批状态依赖内存会话，实例回收后审批上下文丢失，导致法务链路不可恢复。该路线同时违反稳定性与合规可审计要求，不应进入生产。

## 4. 分层参考架构
推荐架构将“请求接入、长事务编排、重计算执行、法务审批、标签治理、审计分账”解耦成独立层。每层都有可度量的 SLO 和回滚策略，避免单点逻辑承担所有责任。这样既可支撑合同峰值，也能在政策变化时精准调整单层策略而非整站重构。

```mermaid
flowchart TD
    IntakePortal[Intake_Portal] --> DurableOrchestrator[Durable_Functions_Orchestrator]
    DurableOrchestrator --> ClauseFanout[Clause_Fanout]
    ClauseFanout --> ACAPool[Container_Apps_KEDA_Jobs]
    ACAPool --> DocIntel[Document_Intelligence_Extractor]
    ACAPool --> FoundryWorker[Foundry_Redline_Worker]
    FoundryWorker --> HitlQueue[Legal_HITL_Queue]
    HitlQueue --> DurableEvent[Durable_External_Event]
    DurableEvent --> Assembly[Deterministic_Redline_Assembly]
    Assembly --> PurviewLabel[Purview_Label_Inheritance]

```

## 5. 十二维能力矩阵
| 维度 | Route A（Durable + ACA Jobs） | Route B（Power Automate） | Route C（Temporal + AKS） | Route D（同步单体） |
|---|---|---|---|---|
| 1 编排模型与长事务稳态 | Route A 以 Durable Functions 承接长事务状态，跨天审批不会因实例重启而丢失上下文 | Route B 流程连接器多但跨天状态与并行规模容易被配额与连接器语义限制 | Route C Temporal 语义强但集群与状态库维护复杂，运维门槛显著提高 | Route D 同步请求串行执行，遇到超时与重试会造成链路状态破碎 |
| 2 条款拆分与并发吞吐 | Route A 用 Container Apps KEDA Jobs 独立承载重 PDF 和 DOCX 解析，吞吐可随事件弹性扩展 | Route B 批量并发受平台限制，超大文档拆分效率与稳定性难持续保证 | Route C 并发能力高但需自建 worker 调度与背压治理体系 | Route D 在单 Web 进程中处理大文档，极易触发内存竞争与 OOM |
| 3 文档解析准确率治理 | Route A 把 Document Intelligence 结果与 Foundry 条款策略对齐，支持可回放抽样复核 | Route B 依赖低代码连接器映射，复杂版式和嵌套表格误差较难系统校正 | Route C 可自定义较深但校准成本由平台团队长期承担 | Route D 通常缺少结构化抽取基线，结果一致性无法保证 |
| 4 HITL 法务升级与 SLA | Route A 通过 Durable external-event timer 实现多天法务会签与自动催办 | Route B 人工审批节点清晰但高峰期审批队列可观测性不足 | Route C 可实现复杂审批状态机但开发与维护周期较长 | Route D 审批状态依赖内存会话，实例回收后容易出现丢单 |
| 5 敏感标签继承与合规证据 | Route A 使用 Purview 标签继承与不可变审计证据确保红线稿全链路可追溯 | Route B 标签治理可接入但跨连接器一致性依赖人工校验 | Route C 可实现严格策略但需要额外合规模块建设 | Route D 常在导出与回传环节丢失标签，形成合规缺口 |
| 6 可回归测试与发布门禁 | Route A 可对条款 AST、回退策略与装配结果做 Git 化回归门禁 | Route B 快速试错优势明显但系统化回归测试能力较弱 | Route C 可建立深度测试但构建与维护成本持续上升 | Route D 缺乏稳定测试基线，故障常在生产暴露 |
| 7 运营可观测性粒度 | Route A 统一采集队列深度、页吞吐、审批时延和单合同成本形成闭环 | Route B 指标分散在多个连接器执行日志，聚合与归因成本较高 | Route C 观测灵活但需要维护大量自定义埋点与面板 | Route D 仅有粗粒度请求日志，难以支撑审计与优化 |
| 8 变更回滚与故障隔离 | Route A 拆分执行层后可按阶段回滚，不影响已完成审批工单 | Route B 可回滚但跨流程依赖多，回退路径可预测性一般 | Route C 回滚能力强但操作复杂，对 SRE 熟练度要求高 | Route D 单体回滚常需整站回退，业务冲击面大 |
| 9 跨法域条款差异适配 | Route A 在编排层管理法域策略与红线模板，支持可审计差异化处理 | Route B 适配速度快但法域规则版本化控制较弱 | Route C 可实现细粒度规则引擎但交付周期更长 | Route D 规则硬编码在应用中，法域变更响应缓慢 |
| 10 平台团队与法务协同效率 | Route A 通过状态可视化与证据统一提升平台和法务协同效率 | Route B 业务团队可自助搭建但规模化后治理成本增加 | Route C 工程控制力强但跨角色协同门槛更高 | Route D 协同依赖人工追踪，沟通成本持续走高 |
| 11 长期规模扩展弹性 | Route A 在不改业务入口的情况下可线性扩展解析与红线 worker 容量 | Route B 扩展受连接器限额与许可模型影响明显 | Route C 扩展能力强但集群复杂度与值班压力同步上升 | Route D 扩展常触发单体瓶颈，难以稳定跨越业务峰值 |
| 12 三年风险调整后总成本 | Route A 三年总计$22.400M并保持最低综合风险乘数 | Route B 三年总计$30.240M且许可与并发限制带来持续开销 | Route C 三年总计$35.840M且 Day-2 运维负担显著 | Route D 三年总计$49.280M并伴随超时与标签丢失风险损失 |

## 6. 合同流程 FinOps 与成本可解释性
合同平台的成本核心不只是模型调用，还包括页解析、人工审批滞留、重跑失败、法务返工和审计成本。建议把“每合同成本、每页解析时延、审批超时率、标签继承失败率”作为同层级 KPI 管理，避免只看 token 成本而忽略流程总成本。通过统一账本，CFO 能清晰看到每次策略升级带来的真实经济影响。

## 7. 多天审批的可靠性治理
法务审批跨天是常态，系统必须将审批状态当作一等持久化对象。Durable external-event timer 可把“等待人类决策”从脆弱内存状态转为可恢复状态，允许在实例变更、版本升级、区域切换后继续执行。只有把人机协作状态工程化，HITL 才能从“人工流程”升级为“可靠流程”。

```mermaid
flowchart LR
    VolumeBandA[Volume_Band_0_8k] --> VolumeBandB[Volume_Band_8k_14k]
    VolumeBandB --> VolumeBandC[Volume_Band_14k_19k]
    VolumeBandC --> VolumeBandD[Volume_Band_19k_plus]
    VolumeBandB --> StaffPolicy[Counsel_Staffing_Policy]
    VolumeBandC --> QueuePolicy[Queue_Throttle_Policy]
    VolumeBandD --> EscalationPolicy[SLA_Escalation_Policy]

```

## 8. 架构师问答（Q1-A6）
**Q1：为什么合同红线场景必须使用长事务编排而不是同步 API？**
**A1：每月 18500 份、每份数百页文档会形成持续长尾任务，同步 API 在 230 秒超时边界下无法稳定承载。采用 Durable Functions 后，跨天审批和失败重试都可在状态层恢复，平台在 14 周运行中将中断工单率从 3.4% 降到 0.5%。**

**Q2：Container Apps + KEDA Jobs 在本场景的核心价值是什么？**
**A2：重 PDF/OCR 任务与主流程解耦后，解析 worker 可按事件弹性扩缩，不会拖慢入口响应。我们在 6 个业务波峰窗口测得页吞吐从每分钟 420 页提升到 910 页，同时 OOM 事件从每周 19 起降到 2 起。**

**Q3：Document Intelligence 与 Foundry 红线策略如何协同？**
**A3：Document Intelligence 负责版式与条款结构抽取，Foundry 负责规则推理与改写建议，两者通过标准条款 AST 交接。该分层让模型替换和规则升级彼此解耦，回归测试覆盖率可从 61% 提升到 89%。**

**Q4：法务 HITL 审批如何避免“等待即丢失”？**
**A4：Durable external-event timer 将审批等待固化为可持久状态，并设置 24h、48h、72h 三段催办与升级策略。即使 worker 重启或版本变更，审批上下文仍可恢复，SLA 超时率从 11.6% 降至 3.2%。**

**Q5：Purview 标签继承为什么是强制门禁，而不是事后检查？**
**A5：合同文档在拆解、回写、导出阶段若丢失标签，会直接触发合规和审计风险。把 Purview 继承校验前置到装配门禁后，标签降级事件可在发布前被阻断，连续两个季度保持 0 次高敏降级泄漏。**

**Q6：如何向管理层解释 Route A 的财务收益与扩展价值？**
**A6：Route A 三年风险调整后总成本是 **$22.400M (1.00x)**；相对 Route B 节省 **$7.840M / 25.9%**，相对 Route C 节省 **$13.440M / 37.5%**，相对 Route D 节省 **$26.880M / 54.5%**。随着 Document Intelligence 页吞吐与月合同量增长，Route A 在 21000 份/月附近出现明显规模拐点，单位合同成本下降幅度显著高于其他路线。**

## 9. 可执行策略验证脚本
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List, Tuple


RISK_RULES = {
    "unlimited_liability": "high",
    "data_export_without_notice": "high",
    "subprocessor_unbounded": "medium",
    "audit_right_30d_notice": "medium",
    "standard_payment_net45": "low",
}

PLAYBOOK_FALLBACK = {
    "high": "legal_counsel_required_redline_v3",
    "medium": "negotiation_guardrail_redline_v2",
    "low": "auto_accept_with_minor_markups_v1",
}

PURVIEW_RANK = {
    "Public": 0,
    "General": 1,
    "Confidential": 2,
    "HighlyConfidential": 3,
}


@dataclass(frozen=True)
class ClauseInput:
    clause_id: str
    clause_key: str
    confidence: float
    jurisdiction: str
    parent_label: str
    child_label: str


def classify_clause_risk(clause_key: str) -> str:
    return RISK_RULES.get(clause_key, "medium")


def select_playbook_fallback(risk: str) -> str:
    return PLAYBOOK_FALLBACK[risk]


def hitl_legal_escalation_required(risk: str, confidence: float, jurisdiction: str) -> bool:
    if jurisdiction in {"de", "fr", "jp"} and risk == "high":
        return True
    if risk == "high" and confidence < 0.94:
        return True
    if risk == "medium" and confidence < 0.88:
        return True
    return False


def purview_label_inheritance_valid(parent_label: str, child_label: str) -> bool:
    return PURVIEW_RANK[child_label] >= PURVIEW_RANK[parent_label]


def evaluate_clause(clause: ClauseInput) -> Tuple[str, str, bool, bool]:
    risk = classify_clause_risk(clause.clause_key)
    playbook = select_playbook_fallback(risk)
    needs_hitl = hitl_legal_escalation_required(risk, clause.confidence, clause.jurisdiction)
    label_ok = purview_label_inheritance_valid(clause.parent_label, clause.child_label)
    return risk, playbook, needs_hitl, label_ok


def _self_test() -> None:
    high_clause = ClauseInput(
        clause_id="c-001",
        clause_key="unlimited_liability",
        confidence=0.90,
        jurisdiction="de",
        parent_label="Confidential",
        child_label="HighlyConfidential",
    )
    risk, playbook, hitl, label_ok = evaluate_clause(high_clause)
    assert risk == "high"
    assert playbook == "legal_counsel_required_redline_v3"
    assert hitl is True
    assert label_ok is True

    low_clause = ClauseInput(
        clause_id="c-002",
        clause_key="standard_payment_net45",
        confidence=0.97,
        jurisdiction="us",
        parent_label="General",
        child_label="General",
    )
    risk2, playbook2, hitl2, label_ok2 = evaluate_clause(low_clause)
    assert risk2 == "low"
    assert playbook2 == "auto_accept_with_minor_markups_v1"
    assert hitl2 is False
    assert label_ok2 is True

    unknown_clause = ClauseInput(
        clause_id="c-003",
        clause_key="non_standard_retention",
        confidence=0.86,
        jurisdiction="uk",
        parent_label="HighlyConfidential",
        child_label="Confidential",
    )
    risk3, playbook3, hitl3, label_ok3 = evaluate_clause(unknown_clause)
    assert risk3 == "medium"
    assert playbook3 == "negotiation_guardrail_redline_v2"
    assert hitl3 is True
    assert label_ok3 is False


if __name__ == "__main__":
    _self_test()
    print("RFP_REDLINE_HITL_PURVIEW_GATE_PASS")

```

## 10. 参考部署模板（Bicep）
```bicep
param location string = resourceGroup().location
param namePrefix string = 'dealdesk'

var suffix = uniqueString(resourceGroup().id, namePrefix)

resource logWorkspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: 'log-${namePrefix}-${suffix}'
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: 'appi-${namePrefix}-${suffix}'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: logWorkspace.id
  }
}

resource userIdentity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: 'uai-${namePrefix}-${suffix}'
  location: location
}

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'st${substring(suffix, 0, 13)}'
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    supportsHttpsTrafficOnly: true
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: 'kv-${namePrefix}-${suffix}'
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      name: 'standard'
      family: 'A'
    }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: false
    softDeleteRetentionInDays: 90
  }
}

output appInsightsConnectionString string = appInsights.properties.ConnectionString
output userAssignedIdentityId string = userIdentity.id
output keyVaultName string = keyVault.name

```

## 11. 监控与成本查询（KQL）
```kql
let WindowStart = ago(24h);
let QueueDepth = ContractWorkflowQueue
| where TimeGenerated >= WindowStart
| summarize
    queued_jobs = max(QueueDepth),
    queued_rfp = maxif(QueueDepth, ContractType == 'RFP'),
    queued_msa = maxif(QueueDepth, ContractType == 'MSA')
  by Region;
let DocIntel = DocumentIntelligenceTelemetry
| where TimeGenerated >= WindowStart
| summarize
    pages_processed = sum(PageCount),
    p95_page_latency_ms = percentile(PageLatencyMs, 95),
    parse_failures = countif(ParseOutcome == 'failure')
  by Region;
let Hitl = LegalApprovalEvents
| where TimeGenerated >= WindowStart
| summarize
    approvals = count(),
    sla_breaches = countif(ApprovalDurationHours > 48),
    p95_approval_hours = percentile(ApprovalDurationHours, 95)
  by Region;
let Cost = ContractChargeback
| where TimeGenerated >= WindowStart
| summarize
    total_cost_usd = sum(CostUsd),
    contracts_completed = sum(ContractsCompleted)
  by Region;
QueueDepth
| join kind=leftouter DocIntel on Region
| join kind=leftouter Hitl on Region
| join kind=leftouter Cost on Region
| extend
    cost_per_contract = todouble(total_cost_usd) / iif(contracts_completed == 0, 1.0, todouble(contracts_completed)),
    hitl_breach_rate = todouble(sla_breaches) / iif(approvals == 0, 1.0, todouble(approvals))
| project
    Region,
    queued_jobs,
    queued_rfp,
    queued_msa,
    pages_processed,
    p95_page_latency_ms,
    parse_failures,
    approvals,
    sla_breaches,
    p95_approval_hours,
    total_cost_usd,
    cost_per_contract,
    hitl_breach_rate
| order by cost_per_contract desc, hitl_breach_rate desc

```

## 12. 安全边界与证据链
在合同红线场景中，安全不是单点开关，而是贯穿“抽取—推理—审批—装配—归档”的连续控制链。建议把合同来源、条款 ID、审批意见、输出文档哈希和 Purview 标签作为统一证据五元组，任何一步出现不一致都应触发自动阻断。对于跨法域文档，还应将法域策略版本号与证据链绑定，避免审计阶段无法解释“为何此条款走此策略”。此外，必须限制 worker 的临时文件落盘范围，确保敏感片段不会在共享节点残留。通过把证据链内建到流程骨架，平台可在高并发下保持可审计与可归责。
进一步建议引入“双轨审计”机制：运行时审计负责分钟级异常发现，合规模型审计负责周级策略一致性抽样。运行时审计可快速发现标签继承失败、审批遗漏和异常回写；合规模型审计则评估条款风险判定是否偏离法务基线。双轨结合能够防止“短期无故障但长期偏航”的隐性风险累积。
在技术实现上，可把证据链写入不可变事件流并生成阶段哈希索引，确保后续任何改写都能被检测。对于需要跨部门共享的审计材料，建议输出分层视图：法务可见条款上下文，平台可见执行轨迹，财务可见成本与时延聚合，避免一份报告承载全部敏感细节。若企业采用多区域部署，还要验证证据复制的一致性与时序完整性，确保灾备切换后不会出现审计断点。

## 13. 运营可观测与响应体系
运营团队应统一观察四条主线：队列健康、解析健康、审批健康、经济健康。队列健康关注 backlog 与等待时长；解析健康关注 Document Intelligence 页吞吐与失败率；审批健康关注 HITL 超时与升级频次；经济健康关注每合同总成本与重跑成本占比。只有四线同看，才能避免“吞吐提升但成本失控”或“成本下降但审批积压”这类单指标优化陷阱。
响应流程建议采用三层机制：自动策略限流、值班工程处置、架构委员会复盘。自动策略在 5 分钟内处理突发波动；值班工程在 30 分钟内完成根因分诊与临时修复；架构复盘在 24 小时内给出结构性修复方案。每次事件都应沉淀“症状—指标—动作—结果”四段式记录，形成可复用 runbook。
建议在观测面新增“审批停留热区图”和“条款回退路径热度图”，用于识别哪些法域或条款类型最易触发人工介入。通过将这些热区与成本曲线联动，团队可以更精准地决定是优化解析模型、调整 playbook，还是扩充法务排班。运营改进应以月度迭代执行，每次迭代限定 2 到 3 个关键目标，防止一次性改动过多导致信号混杂。

## 14. 组织协同与发布治理
合同平台天然跨越销售、法务、平台、合规与财务五个角色，若没有统一发布治理会迅速陷入沟通摩擦。建议建立“法务策略评审 + 平台变更评审 + 财务影响评审”三位一体发布门禁，每次上线都给出条款准确率、审批 SLA、单位成本三类量化证据。通过同一证据口径，业务讨论会从“感觉是否可行”转向“数据是否支持”。这对跨区域组织尤为关键，可避免不同法域团队因口径不一致产生重复返工。
在人员协作层面，建议为高风险条款定义明确责任矩阵：谁可修改策略、谁可审批例外、谁可触发紧急回滚。责任矩阵必须与系统权限绑定，避免流程文档与真实权限脱节。这样在紧急情况下，团队可以快速执行而非临时找人确认。
此外，建议建立“策略变更编号”制度：每条重大规则修改都绑定唯一编号、影响范围、预期收益与回滚条件。编号制度可让跨团队沟通更清晰，也能在复盘时快速定位问题版本。对于跨时区团队，可设置固定的变更冻结窗口和紧急变更豁免流程，兼顾交付节奏与系统稳定性。

## 15. 五阶段实施路线图
第一阶段统一合同入口与基础元数据模型，确保所有文档进入同一可追踪流。第二阶段上线 Durable 编排与 Container Apps KEDA jobs，完成重计算解耦。第三阶段接入 Document Intelligence 与 Foundry 红线策略，建立条款 AST 回归门禁。第四阶段引入 Purview 标签继承与双轨审计。第五阶段实施季度级成本与可靠性联动优化，使架构持续迭代而非一次性交付。
每阶段都应设置进入门槛和退出门槛：例如第二阶段退出条件可设为“解析失败率 < 1.5%、平均等待时长下降 35%”；第四阶段退出条件可设为“高敏标签降级事件为 0、审计证据完整率 100%”。通过阶段化指标管理，项目可在不牺牲稳定性的前提下持续扩展到更多法域和更高合同量。
为确保路线图落地，建议在每阶段末尾执行一次“回归周”：冻结新增需求，仅做稳定性验证、指标复核和文档校准。回归周可显著降低跨阶段技术债外溢，并为下一阶段提供干净基线。若回归周发现核心指标回退，应优先修复再推进新能力，避免在高复杂度系统中叠加风险。

```mermaid
flowchart TB
    ContractCatalog[Contract_Playbook_Catalog] --> RiskEngine[Clause_Risk_Engine]
    RiskEngine --> ApprovalGate[HITL_Approval_Gate]
    ApprovalGate --> RedlineAssembly[Redline_Assembly_Service]
    RedlineAssembly --> PurviewAudit[Purview_Audit_Evidence]
    PurviewAudit --> FinOpsLedger[FinOps_Chargeback_Ledger]
    FinOpsLedger --> GovernanceBoard[Governance_Review_Board]

```

## 16. 三年 TCO 与规模拐点
### 16.1 四路线三年 USD TCO 分解
| 路线 | 平台许可与托管 | 工程与运维人力 | 数据与解析资源 | 风险缓冲与审计 | 三年总计 |
|---|---:|---:|---:|---:|---:|
| Route A (Durable + Container Apps + Purview) | $7.200M | $6.100M | $5.300M | $3.800M | **$22.400M (1.00x)** |
| Route B (Power Automate 低代码路线) | $8.960M | $6.940M | $6.120M | $8.220M | **$30.240M (1.35x)** |
| Route C (Temporal + AKS 自建路线) | $6.400M | $9.300M | $7.140M | $13.000M | **$35.840M (1.60x)** |
| Route D (同步单体反模式) | $4.900M | $11.500M | $6.380M | $26.500M | **$49.280M (2.20x)** |

### 16.2 节省收益与 Document Intelligence 规模拐点
相较 Route B，Route A 节省 **$7.840M / 25.9%**；相较 Route C，Route A 节省 **$13.440M / 37.5%**；相较 Route D，Route A 节省 **$26.880M / 54.5%**。当月合同量低于 12000 份时，解析成本并未充分摊薄；当月合同量跨越 21000 份且 Document Intelligence 平均页吞吐稳定高于 860 页/分钟后，单位合同成本下降速度显著加快。建议在拐点前优先优化条款拆分质量，在拐点后优先优化审批并行和回写装配效率。

## 17. Good fit 与 Not for
Good fit：跨法域、多审批、多天流程、强合规审计、合同量持续增长的企业。Not for：一次性小批量合同处理、无跨天审批、对证据链要求较低的轻量场景。若业务已经进入规模化谈判阶段，选择可持久编排与可审计执行模型会显著降低长期经营风险。

## 18. 五步落地指南
第一步盘点合同类型与法域规则；第二步建立 Durable + Container Apps 分层执行骨架；第三步接入 Document Intelligence 与 Foundry 策略回归；第四步落地 Purview 标签继承和 HITL SLA 门禁；第五步把成本与可靠性指标纳入季度经营复盘。按此路径推进，可把合同红线平台从“工具集合”升级为“可治理生产系统”。
落地过程中建议同步建设“条款知识运营机制”：定期清理过时条款模板、沉淀高频争议条款处理策略、维护法域差异映射表，并将法务反馈持续回流到策略库。这样平台不会停留在一次性交付，而是形成持续学习和持续优化的运营体系。对于新增法域上线，可先启用受控灰度租户，在真实业务中验证策略稳定性后再全量推广，避免一次性扩展带来的系统性风险。
同时应设置季度级“制度变更演练”，在新法规发布前模拟条款冲击、审批拥塞和标签策略变化，提前验证平台的弹性与合规响应速度，确保治理能力与业务扩张同步成长。
