# 核电 10 CFR 50.59 / UFSAR / Tech Spec 许可评估选型 FAQ（#612）

## 1. 场景定义与决策边界
本指南面向商业核电机组的许可工程生产场景，核心目标是在不降低核安全边界的前提下，把 `10 CFR 50.59` 适用性筛选与证据归档流程做成可重复、可审计、可回放的工程系统。典型电站由双机组压水堆组成，长期维护 `UFSAR` 活页体系、技术规格书 `LCO` 行动条款、`NRC` `SER` 历史评审结论，以及大量 `ECP`（Engineering Change Package）变更申请。若系统不能严格区分 `EFFECTIVE` 与 `SUPERSEDED` 修订状态，任何自动化建议都可能触发监管与安全双重风险。

决策边界包含四条硬约束。第一，所有问答与筛选结论必须绑定精确条款引用，不能以“语义相似”替代许可依据。第二，文档检索必须在查询前完成机组与修订状态过滤，禁止先检索后纠偏。第三，自动化代理只能给出带证据的候选结论，最终放行必须由持证许可工程师与值长（SRO）双签。第四，证据包必须进入不可变归档，满足 `10 CFR 50.71(e)` 和 `ASME NQA-1` 记录要求。

## 2. 企业场景与四路线对照
目标电站为双机组压水堆站点，维护超过 `32,000` 页的在役 `UFSAR` 文档体系，每年处理约 `1,800` 个 `ECP` 套件，且存在两次 `28` 天换料停堆窗口。每个变更包都要回答 `10 CFR 50.59(c)(2)` 八条准则（`(i)` 至 `(viii)`）是否触发，并确定是否需要 `10 CFR 50.90` `LAR`。时间压力集中在停堆窗口、监管问询窗口和重大设备改造阶段。

Route A（推荐）采用 `Document Intelligence` + `AI Search` + `Microsoft Foundry` 许可筛选代理 + WORM 证据气闸。Route B 采用 `DevonWay` 或 `Asset Suite` 原生搜索与工作流。Route C 保持资深许可工程师手工审阅活页夹和 PDF。Route D 采用修订盲向量分块的粗糙 RAG，混入过期设计限值，属于必须禁止的反模式。

## 3. 分层参考架构
### 3.1 文档接入与条款结构化
入口层使用 `Document Intelligence` `prebuilt-layout` 对 `UFSAR` 章节、修订条、表格页眉、脚注边界进行结构化提取，强制保留 `amendment_rev`、`revision_status`、`effective_status`、`unit_id` 四元标签。对于热工水力限值、包壳温度上限、DNBR 限值等关键表格，抽取过程要求行列关系完整，不允许按普通段落切片。该层输出的不是“文本块”，而是带许可语义的结构化证据单元。

### 3.2 检索与查询前门禁
检索层采用 `AI Search` 混合检索与语义排序，但必须执行查询前 OData 过滤：`unit_id eq '...' and revision_status eq 'EFFECTIVE'`。该规则不允许被客户端绕过。检索结果按照条款层级、文档来源、修订版本进行加权，优先返回在役条款与当前 `Tech Spec` `LCO` 关联段。若检索结果包含状态冲突，系统直接拒答并要求人工复核。

### 3.3 50.59 决策代理与双签流程
推理层在 `Foundry` 上运行 `10 CFR 50.59(c)(2)` 八准则判定代理，规则引擎结合 `NEI 96-07` Rev.1 解释口径，输出逐条判定、触发证据与反证引用。任何“可筛出”建议都必须附带 `UFSAR` 与 `LCO` 证据链。提交层执行双签门禁：Qualified Nuclear Licensing Engineer 与 SRO 同时签核后，结果才可进入 `ECP` 审批。

### 3.4 端到端许可筛选拓扑
```mermaid
flowchart LR
    IngestDoc[Intake Dossier] --> DocIntelParse[DocumentIntelligenceParse]
    DocIntelParse --> RevisionGate[EffectiveRevisionGate]
    RevisionGate --> AISearch[AISearchHybridRetrieval]
    AISearch --> FoundryScreening[Foundry5059ScreeningAgent]
    FoundryScreening --> DualSignoff[LicensingEngineerAndSROSignoff]
    DualSignoff --> WormLedger[ImmutableWormDossierLedger]
    FoundryScreening --> HumanReview[HumanReviewQueue]
    HumanReview --> FoundryScreening
```

## 4. 路线定位与推荐结论
Route A 的优势在于把“文档结构化、检索门禁、判定代理、双签留痕”做成同一治理域。它不是单点模型性能最优，而是监管语境下整体可控性最优。Route B 在工作流集成上有成熟沉淀，但对复杂核电表格和条款上下文的解析深度受产品能力限制，且高等级模块授权成本明显。Route C 的优点是保守可靠，但面对停堆窗口高峰时，人员疲劳与跨文档比对误差不可忽视。Route D 的问题是根因级：修订盲检索会把过期条款混入当前判定，等于把许可系统最关键的“版本正确性”前提直接破坏。

## 5. 12 维度路线矩阵
| 评估维度 | Route A（Document Intelligence + AI Search + Foundry） | Route B（DevonWay / Asset Suite） | Route C（人工活页夹+PDF审阅） | Route D（修订盲固定分块RAG） |
|---|---|---|---|---|
| 1 许可条款可追溯性 | 条款、修订、证据三位一体可回放 | 流程可追踪但条款颗粒较粗 | 可追溯但高度依赖人工记录 | 追溯链断裂且版本混杂 |
| 2 修订状态一致性 | 查询前强制过滤 EFFECTIVE 状态 | 状态治理依赖供应商配置深度 | 容易受人工筛选遗漏影响 | SUPERSEDED 与 EFFECTIVE 混用 |
| 3 表格语义完整性 | 复杂限值表按结构提取并保真 | 附件解析能力取决于插件能力 | 手动抽取易出现转录偏差 | 固定分块打散表格语义 |
| 4 50.59 八准则覆盖度 | 八条准则逐条判定并给出证据 | 有流程节点但准则映射需定制 | 覆盖可达成但耗时高 | 常出现准则漏判或误判 |
| 5 人机协同可控性 | 代理建议+双签门禁边界清晰 | 可配置协同但审签灵活度有限 | 全人工可控但效率不足 | 自动化越权风险显著 |
| 6 审计与监管应答效率 | 证据包可快速检索并直接复放 | 可输出审计包但字段颗粒有限 | 需人工拼包响应慢 | 审计证据链不完整 |
| 7 停堆窗口吞吐能力 | 并行筛选与门禁排队可扩展 | 中等吞吐且依赖模块授权 | 高峰期响应明显拥堵 | 易在高峰下失真失控 |
| 8 组织培训与知识沉淀 | 规则与案例可沉淀为策略资产 | 平台内沉淀能力中等 | 依赖个人经验传承 | 难形成稳定知识库 |
| 9 与现有系统集成复杂度 | API 与事件契约可标准化治理 | 集成快但深度扩展受限 | 集成最少但自动化弱 | 接入快但后患最大 |
| 10 长期运营韧性 | 版本治理与证据治理双闭环 | 供应商路线影响演进节奏 | 人员波动影响显著 | 风险随规模指数上升 |
| 11 安全与权限最小化 | 身份最小权限与审批链完整 | 具备权限模型但细化成本高 | 权限边界依赖人工纪律 | 权限扩散趋势不可控 |
| 12 三年TCO与成本结构 | $18.000M：算存与治理投入均衡 | $32.400M：许可模块和席位成本高 | $45.000M：人工与停堆延误主导 | $81.000M：误判返工与监管风险放大 |

## 6. Route A 深度设计
Route A 的关键不是“把核电文档喂给模型”，而是先把许可语义变成可验证数据面。`Document Intelligence` 负责结构化抽取，`AI Search` 负责状态约束检索，`Foundry` 负责准则推理，双签门禁负责最终决策边界，WORM 归档负责监管证据闭环。五层职责清晰后，任何单层能力调整都不会破坏整体合规性。

在性能设计上，建议把请求分为三类队列：常规筛选、停堆关键包、监管问询包。停堆关键包采用更严格的时延与重试策略，监管问询包优先保证证据完整性。该分层可以把同一平台的吞吐目标与质量目标解耦，避免单一指标驱动导致系统偏航。

## 7. Route B/C/D 关键失效模式
Route B 的主要失效是“流程完整但条款颗粒不足”。当核电许可问题涉及跨章节复杂引用时，粗粒度附件检索容易让判断证据链不够精确。Route C 的主要失效是“判断质量依赖个体峰值能力”，在多包并发与长时审阅条件下，疲劳导致的微小漏项会累积成重大延误。Route D 的失效最危险：它把版本边界从系统约束降级为概率猜测，容易产生“看似有引用、实则引用过期条款”的高风险结论。

## 8. 量化 FAQ（Q1-A1 至 Q6-A6）
**Q1: 为什么必须在查询前执行 `unit_id` 与 `revision_status` OData 过滤？**  
**A1:** 若电站双机组各有 `16,000+` 页文档，且历史修订版本平均 `5` 个，未过滤检索会把候选空间放大到在役空间的 `5x`。这会显著提高过期条款命中概率。通过 `unit_id` + `EFFECTIVE` 过滤，可把候选集合压缩到可控范围，并把无效证据在检索前剔除。  

**Q2: `10 CFR 50.59(c)(2)` 八准则如何转化为确定性门禁？**  
**A2:** 系统将 `(i)` 至 `(viii)` 建模为八个布尔触发位，并要求逐位给出支持/反对证据。若任一触发位为真，自动标记为 `SCREEN_IN_REVIEW_REQUIRED`，并进入双签流程。该方式确保“可筛出”结论必须满足八准则全量未触发。  

**Q3: 如何量化 `LCO` 裕量变化并避免误筛？**  
**A3:** 可设置 `lco_margin_delta_pct` 下限，例如 `-0.5%`。当变更导致裕量下降超阈值时，即使其他条款看似安全，也强制进入人工复核。该阈值不是替代工程判断，而是防止自动化在边界条件下给出过度乐观建议。  

**Q4: 停堆窗口中自动化节省如何估算？**  
**A4:** 若人工路径单包平均 `30` 小时，自动化后降到 `9` 小时，每年 `1,800` 包可节省约 `37,800` 工时。若关键路径延误成本按每小时 `$4,200` 估算，哪怕只减少 `120` 小时停堆延误，也能回收约 `$0.504M` 直接成本。  

**Q5: 何时应触发 `10 CFR 50.90` `LAR` 候选标记？**  
**A5:** 只要八准则任一触发，或证据链出现状态冲突、关键条款缺失、双签未完成，即标记为 `LAR` 候选。系统不得自动给出“可筛出”结论。通过保守门禁，可以把错误放行风险转化为可控的人工复核负担。  

**Q6: 三年 ROI 与规模拐点如何计算？**  
**A6:** 当年度处理量超过 `1,200` 包且每包平均引用条款超过 `25` 条时，Route A 的治理收益会显著超过纯人工路径。按三年 TCO 比较，Route A 相比 Route C 可节省 `$27.000M`，相比 Route D 可减少 `$63.000M` 风险暴露。规模越大，版本治理与证据治理的复利越明显。

## 9. Python 50.59 门禁自测
```python
from dataclasses import dataclass
from typing import Dict, List


CRITERIA_ORDER = [
    "c2_i_frequency_increase",
    "c2_ii_malfunction_likelihood_increase",
    "c2_iii_ssc_function_reduction",
    "c2_iv_design_basis_limit_exceeded",
    "c2_v_fsar_method_invalidated",
    "c2_vi_accident_type_new",
    "c2_vii_malfunction_type_new",
    "c2_viii_margin_of_safety_reduction",
]


@dataclass(frozen=True)
class ScreeningPayload:
    unit_id: str
    revision_status: str
    amendment_rev: int
    effective_rev: int
    lco_margin_delta_pct: float
    dual_signoff_complete: bool
    criterion_flags: Dict[str, bool]


def _validate_payload(payload: ScreeningPayload) -> None:
    if payload.revision_status != "EFFECTIVE":
        raise ValueError("revision_status must be EFFECTIVE")
    if payload.amendment_rev != payload.effective_rev:
        raise ValueError("amendment_rev must equal effective_rev")
    if payload.lco_margin_delta_pct < -0.5:
        raise ValueError("lco_margin_delta_pct violates deterministic floor")
    if not payload.dual_signoff_complete:
        raise ValueError("dual sign-off is mandatory")
    missing = [k for k in CRITERIA_ORDER if k not in payload.criterion_flags]
    if missing:
        raise ValueError(f"missing criteria flags: {missing}")


def _criterion_bitmask(payload: ScreeningPayload) -> int:
    bitmask = 0
    for idx, key in enumerate(CRITERIA_ORDER):
        if payload.criterion_flags.get(key, False):
            bitmask |= 1 << idx
    return bitmask


def evaluate_5059(payload: ScreeningPayload) -> Dict[str, object]:
    _validate_payload(payload)
    bitmask = _criterion_bitmask(payload)
    triggered: List[str] = [
        key for idx, key in enumerate(CRITERIA_ORDER) if bitmask & (1 << idx)
    ]
    requires_lar = bitmask != 0
    return {
        "unit_id": payload.unit_id,
        "triggered_count": len(triggered),
        "triggered_criteria": triggered,
        "requires_lar": requires_lar,
        "disposition": "SCREEN_IN_REVIEW_REQUIRED" if requires_lar else "SCREEN_OUT_WITH_RECORD",
    }


def _self_test() -> None:
    baseline = ScreeningPayload(
        unit_id="UNIT1",
        revision_status="EFFECTIVE",
        amendment_rev=33,
        effective_rev=33,
        lco_margin_delta_pct=0.2,
        dual_signoff_complete=True,
        criterion_flags={k: False for k in CRITERIA_ORDER},
    )
    ok = evaluate_5059(baseline)
    assert ok["requires_lar"] is False
    assert ok["triggered_count"] == 0

    lar_flags = {k: False for k in CRITERIA_ORDER}
    lar_flags["c2_iv_design_basis_limit_exceeded"] = True
    lar_case = ScreeningPayload(
        unit_id="UNIT2",
        revision_status="EFFECTIVE",
        amendment_rev=34,
        effective_rev=34,
        lco_margin_delta_pct=0.0,
        dual_signoff_complete=True,
        criterion_flags=lar_flags,
    )
    lar = evaluate_5059(lar_case)
    assert lar["requires_lar"] is True
    assert lar["triggered_count"] == 1

    try:
        bad = ScreeningPayload(
            unit_id="UNIT2",
            revision_status="SUPERSEDED",
            amendment_rev=34,
            effective_rev=34,
            lco_margin_delta_pct=0.0,
            dual_signoff_complete=True,
            criterion_flags={k: False for k in CRITERIA_ORDER},
        )
        evaluate_5059(bad)
        raise AssertionError("expected revision_status validation failure")
    except ValueError as ex:
        assert "EFFECTIVE" in str(ex)


if __name__ == "__main__":
    _self_test()
```

## 10. Secretless Azure Bicep 参考骨架
```bicep
targetScope = 'resourceGroup'

@description('Primary deployment region for the 50.59 screening control plane.')
param location string = resourceGroup().location

@description('Prefix used by all resources in this deployment.')
param prefix string = 'nuke59gate'


var suffix = uniqueString(resourceGroup().id, prefix)
var storageName = toLower(take('${prefix}${suffix}st', 24))
var queueName = 'licensing-screening-queue'
var sbNamespaceName = toLower(take('${prefix}${suffix}sb', 50))
var keyVaultName = toLower(take('${prefix}${suffix}kv', 24))
var identityName = '${prefix}-${suffix}-uami'
var lawName = '${prefix}-${suffix}-law'
var appiName = '${prefix}-${suffix}-appi'
var envName = '${prefix}-${suffix}-cae'
var appName = '${prefix}-decision-gate'

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleServiceBusDataSender = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')
var roleServiceBusDataReceiver = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4f6d3b9b-0f47-4f4a-b1c9-64db13f4f958')

resource evidenceStorage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
  properties: {
    isHnsEnabled: true
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    publicNetworkAccess: 'Disabled'
  }
}

resource evidenceBlobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: evidenceStorage
  name: 'default'
}

resource evidenceContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: evidenceBlobService
  name: 'ufsar-effective-dossier'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource screeningBus 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: sbNamespaceName
  location: location
  sku: {
    name: 'Premium'
    tier: 'Premium'
    capacity: 1
  }
  properties: {
    publicNetworkAccess: 'Disabled'
    minimumTlsVersion: '1.2'
    zoneRedundant: true
  }
}

resource screeningQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  parent: screeningBus
  name: queueName
  properties: {
    requiresSession: true
    lockDuration: 'PT5M'
    maxDeliveryCount: 8
    deadLetteringOnMessageExpiration: true
    defaultMessageTimeToLive: 'P7D'
  }
}

resource securityVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    softDeleteRetentionInDays: 90
  }
}

resource workspace 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appiName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: workspace.id
  }
}

resource screeningIdentity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: identityName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {
    appLogsConfiguration: {
      destination: 'azure-monitor'
    }
  }
}

resource decisionApp 'Microsoft.App/containerApps@2024-03-01' = {
  name: appName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${screeningIdentity.id}': {}
    }
  }
  properties: {
    managedEnvironmentId: managedEnv.id
    configuration: {
      ingress: {
        external: false
        targetPort: 8080
        transport: 'http'
      }
    }
    template: {
      containers: [
        {
          name: 'decision-gate'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'SERVICEBUS_NAMESPACE'
              value: screeningBus.name
            }
            {
              name: 'SERVICEBUS_QUEUE'
              value: screeningQueue.name
            }
            {
              name: 'DOSSIER_CONTAINER'
              value: evidenceContainer.name
            }
          ]
          resources: {
            cpu: json('1.0')
            memory: '2Gi'
          }
        }
      ]
      scale: {
        minReplicas: 2
        maxReplicas: 15
      }
    }
  }
}

resource storageRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(evidenceStorage.id, screeningIdentity.id, roleStorageBlobDataContributor)
  scope: evidenceStorage
  properties: {
    roleDefinitionId: roleStorageBlobDataContributor
    principalId: screeningIdentity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource sbSendRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(screeningBus.id, screeningIdentity.id, roleServiceBusDataSender)
  scope: screeningBus
  properties: {
    roleDefinitionId: roleServiceBusDataSender
    principalId: screeningIdentity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource sbReceiveRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(screeningQueue.id, screeningIdentity.id, roleServiceBusDataReceiver)
  scope: screeningBus
  properties: {
    roleDefinitionId: roleServiceBusDataReceiver
    principalId: screeningIdentity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output queueSessionMode string = 'requiresSession=true'
output dossierContainer string = evidenceContainer.name
output appIdentityPrincipalId string = screeningIdentity.properties.principalId
```

## 11. Azure Monitor / ADX KQL 关联审计
```kql
let lookback = 14d;
let Screening = Cfr5059DecisionAudit
| where TimeGenerated >= ago(lookback)
| extend RevisionIsEffective = iff(RevisionStatus =~ 'EFFECTIVE', 1, 0)
| summarize
    TotalPackages = count(),
    TriggeredPackages = countif(TriggeredCriteriaCount > 0),
    EffectiveRevisionRate = 100.0 * avg(todouble(RevisionIsEffective)),
    P50DecisionLatencyMs = percentile(DecisionLatencyMs, 50),
    P95DecisionLatencyMs = percentile(DecisionLatencyMs, 95)
  by bin(TimeGenerated, 1h), UnitId;
let Signoff = Cfr5059SignoffAudit
| where TimeGenerated >= ago(lookback)
| summarize
    DualSignCompleted = countif(SignoffState =~ 'DUAL_COMPLETE'),
    DualSignTimeout = countif(SignoffState =~ 'TIMEOUT')
  by bin(TimeGenerated, 1h), UnitId;
let Dossier = Cfr5059DossierArchiveAudit
| where TimeGenerated >= ago(lookback)
| summarize
    ImmutableWriteSuccess = countif(ArchiveResult =~ 'SUCCESS'),
    ImmutableWriteFailed = countif(ArchiveResult =~ 'FAILED')
  by bin(TimeGenerated, 1h), UnitId;
Screening
| join kind=leftouter Signoff on TimeGenerated, UnitId
| join kind=leftouter Dossier on TimeGenerated, UnitId
| extend DualSignCompleted = coalesce(DualSignCompleted, 0)
| extend DualSignTimeout = coalesce(DualSignTimeout, 0)
| extend ImmutableWriteSuccess = coalesce(ImmutableWriteSuccess, 0)
| extend ImmutableWriteFailed = coalesce(ImmutableWriteFailed, 0)
| extend TriggerRate = iff(TotalPackages == 0, 0.0, 100.0 * todouble(TriggeredPackages) / todouble(TotalPackages))
| project TimeGenerated, UnitId, TotalPackages, TriggeredPackages, TriggerRate, EffectiveRevisionRate, P50DecisionLatencyMs, P95DecisionLatencyMs, DualSignCompleted, DualSignTimeout, ImmutableWriteSuccess, ImmutableWriteFailed
| order by TimeGenerated desc, UnitId asc
```

## 12. 分阶段落地蓝图
第一阶段聚焦文档治理与状态治理：完成 `UFSAR` 修订标识清洗、`LCO` 条款映射、证据字段标准化。第二阶段聚焦筛选治理：把八准则推理、冲突拒答、双签流程联通。第三阶段聚焦运营治理：建立周/月/季指标看板与回放演练机制，让许可系统从“项目交付”转为“长期运营能力”。

为了避免“只做功能上线、不做制度闭环”的常见偏差，建议在阶段里程碑中加入强制验收门：阶段一必须抽样验证历史修订集的有效性映射准确率，至少覆盖高风险章节（反应堆冷却剂系统、应急堆芯冷却系统、安全壳压力温度包络、设计基准事故章节）并形成可追溯误差台账；阶段二必须验证八准则触发逻辑在冲突证据下的拒答路径，不仅看“能答对”，还要看“何时拒答”；阶段三必须把审计回放时间、证据完整率、双签及时率纳入管理层季度 KPI，确保系统在组织层面可持续。

落地策略还需要考虑站点差异。双机组同厂并不代表流程同构，机组年龄、改造历史、供应商体系、文档管理习惯都会影响上线顺序。推荐先选取一个机组的高频变更包类型做试点，再逐步扩展到跨系统、跨专业联合评审场景。对于跨机组共享的规则资产，必须引入版本分支与生效窗口管理，禁止“同名规则跨机组自动复用”。这可以显著降低初期误筛风险，并让培训节奏和规则节奏保持一致。

在数据与平台工程侧，建议把能力拆成四条可独立交付的流水线：文档入湖与结构化流水线、检索索引与状态过滤流水线、判定代理与证据引用流水线、审计归档与回放流水线。每条流水线都配置发布闸门和回滚路径，任何一条出现异常都可局部回退，避免全链路停摆。该做法在换料窗口前后的变更高峰期尤其关键，因为系统必须在保持审计质量的同时承受突发流量。

```mermaid
flowchart LR
    BacklogIntake[BacklogIntake] --> RevisionModel[RevisionModeling]
    RevisionModel --> CriteriaEngine[CriteriaEngine]
    CriteriaEngine --> DualApproval[DualApproval]
    DualApproval --> DossierArchive[DossierArchive]
    CriteriaEngine --> EscalationQueue[EscalationQueue]
    EscalationQueue --> RevisionModel
```

## 13. 组织与职责模型
建议采用“三角治理”模型：许可工程团队负责条款口径与判定规则，运行值班团队负责流程时效与异常处置，平台工程团队负责检索、推理、审计底座。三方通过统一的策略版本台账协作，任何规则变更都必须记录变更动机、影响范围、回退条件和验收指标。

在实际执行中，可以进一步细化为 RACI：许可工程负责人对准则解释口径“负责（Responsible）”，值班经理对停堆窗口 SLA “负责”，核安全委员会对关键门禁策略“批准（Accountable）”，平台架构师对系统实现“咨询（Consulted）”，内审与法规联络团队对证据输出“知会（Informed）”。当触发高风险准则时，系统自动升级到跨角色会签，避免单点角色在压力下做出不可逆判断。

建议建立“规则评审周会 + 异常复盘月会 + 合规演练季会”三层治理例会。周会关注新增案例和规则漂移，月会关注吞吐、误筛、复核工时与故障模式，季会关注监管抽检准备、跨机组一致性和人员胜任力。会后必须输出明确行动项、责任人、完成期限，并写入可搜索的治理知识库，确保组织记忆不会依赖个别资深人员口述。

## 14. 风险模型与韧性闭环
风险可分为四类：版本风险、证据风险、流程风险、权限风险。版本风险指有效修订识别错误；证据风险指引用链缺失或冲突；流程风险指高峰拥堵导致时效失真；权限风险指代理越权写入或越权读取。建议将四类风险映射到同一仪表盘，统一判断优先级。

在 `UFSAR` 两年期 `10 CFR 50.71(e)` 更新窗口，推荐把 `Document Intelligence` 的版面框坐标（页码、段落框、表格单元框）与条款编号一起落库，形成可定位的“引用坐标指纹”。当许可工程师复核筛选结论时，可以直接从结论跳转到原始页框，核对是否引用了正确修订文本和正确表格行列，避免仅凭语义相似段落做近似判断。该做法能显著降低跨章节引用时的误配风险，并提升监管问询下的回放效率。

在索引治理层，建议为 `AI Search` 建立安全裁剪别名切换机制：先在影子索引完成新一轮修订数据写入、ACL 安全裁剪校验和抽样问答回归，再通过别名原子切换将流量迁移到新索引。切换期间保留旧索引只读回退窗口，并将别名版本、切换时间、抽样通过率写入审计台账。这样既能控制 `UFSAR` 更新期间的检索一致性，也能避免一次性重建导致的服务抖动与证据链断点。

```mermaid
flowchart LR
    DetectAnomaly[DetectAnomaly] --> ClassifyRisk[ClassifyRisk]
    ClassifyRisk --> ContainImpact[ContainImpact]
    ContainImpact --> RecoverFlow[RecoverFlow]
    RecoverFlow --> ReplayEvidence[ReplayEvidence]
    ReplayEvidence --> TunePolicy[TunePolicy]
    TunePolicy --> DetectAnomaly
```

## 15. 运营治理节奏
治理节奏建议分层：周节奏处理规则漂移与异常样本，月节奏评估成本与吞吐，季节奏复核合规有效性与人员能力。每次复盘至少回答三个问题：是否引用了正确修订、是否执行了完整双签、是否保留了可复算证据。若任一答案不确定，即视为治理缺口并触发整改。

建议定义一组可持续追踪的运营指标：筛选完成时长 `P50/P95`、冲突拒答占比、人工复核命中率、`LAR` 候选识别召回率、证据包一次通过率、审计回放平均耗时、双签超时率、停堆窗口高峰排队深度、策略回滚次数与回滚成功率。指标不宜过多，但必须覆盖“时效、质量、合规、韧性、成本”五个维度。对关键指标设置红黄绿阈值并与值班响应手册绑定，可把运营响应从经验驱动转为规则驱动。

此外，治理节奏需要与培训节奏同步。每次策略升级都要附带“变更说明 + 案例演练 + 反例清单”，并在两周内抽样考核一线工程师和审批角色。对于新加入团队成员，应提供分层学习路径：先掌握 `10 CFR 50.59` 八准则，再掌握 `UFSAR` 与 `LCO` 映射方法，最后掌握系统操作与异常处置。这样可以降低人员流动对系统稳定性的影响。

## 16. 三年TCO与规模拐点
### 16.1 三年六列 USD TCO 表
| Route | 核心平台与检索底座 | 条款结构化与门禁工程 | 24x7 许可运营与值班 | 残余返工与监管风险成本 | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $7.200M | $4.100M | $3.900M | $2.800M | **$18.000M (1.00x)** |
| Route B | $15.300M | $4.600M | $5.200M | $7.300M | **$32.400M (1.80x)** |
| Route C | $6.000M | $3.500M | $18.900M | $16.600M | **$45.000M (2.50x)** |
| Route D | $4.200M | $1.900M | $14.700M | $60.200M | **$81.000M (4.50x)** |

### 16.2 节省与 UFSAR 规模拐点
Route A 相比 Route B 节省 **$14.400M / 44.4%**，相比 Route C 节省 **$27.000M / 60.0%**，相比 Route D 节省 **$63.000M / 77.8%**。当 `UFSAR` 在役页数超过 `25,000` 且年度变更包超过 `1,200` 时，版本门禁与证据气闸的复利收益会显著放大，手工路径的延迟与返工成本将成为主导。

## 17. Good fit vs Not for
✅ Good fit：拥有稳定许可工程队伍、明确审计义务、需要在停堆窗口内提升判定效率的核电运营组织。  
⛔ Not for：缺乏正式许可流程、没有双签机制、或不准备投入持续治理能力的团队。

在该场景中，技术选型不是“谁回答更像专家”，而是“谁能在监管抽检时证明每一步都可复算”。因此架构优先级应始终服从合规优先与证据优先。

## 18. Day-0 / Day-2 执行清单
- Day-0: 建立 `UFSAR` 修订状态字典并完成历史版本标签清洗。
- Day-0: 完成 `Document Intelligence` 表格抽取与关键字段验证样本。
- Day-0: 在 `AI Search` 强制启用 `unit_id + EFFECTIVE` 查询前过滤。
- Day-0: 配置 `Foundry` 八准则判定提示模板与证据引用格式。
- Day-0: 接通许可工程师与 SRO 双签工作流并验证拒绝路径。
- Day-2: 演练停堆窗口高峰并发筛选与队列回压策略。
- Day-2: 演练证据包抽检、审计回放与监管问询响应流程。
- Day-2: 演练策略回滚，验证旧版本不可用于新判定。
- Day-2: 复核吞吐、拒绝率、误筛率、复核时长与成本偏差。
- Day-2: 发布月度治理报告并更新下一周期容量与策略版本。

建议在 Day-2 结束后增加“治理就绪性签收”动作：由许可负责人、平台负责人、内审代表三方共同签字确认系统已满足本周期上线门槛。签收内容应包括规则版本、证据包模板版本、异常处理手册版本、回滚演练记录和当周关键指标截图。该动作可将“技术完成”与“治理完成”明确区分，避免系统在制度未就绪时提前扩大范围。

对于后续扩容，建议按照“单机组扩深、双机组扩面、多站点复制”三步路径推进。每一步都要求先完成压力演练与抽检演练，再进入下一步，确保系统能力增长与监管可信度同步增长。长期看，这种节奏化扩容能显著降低大规模推广过程中的返工成本与停堆窗口运营风险。


