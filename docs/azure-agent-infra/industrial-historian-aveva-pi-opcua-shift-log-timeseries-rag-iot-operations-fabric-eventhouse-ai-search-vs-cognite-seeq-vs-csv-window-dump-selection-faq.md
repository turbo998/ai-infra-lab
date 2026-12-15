# 企业级工业时序历史库 `AVEVA PI` / `OPC UA` 与班组交接日志诊断 RAG 选型 FAQ：`Azure IoT Operations` + `Microsoft Fabric Eventhouse` + `AI Search` + `Microsoft Foundry`（推荐）vs `Cognite`/`Seeq` vs 自建时序栈 vs 原始 CSV 反模式

## 1. 执行摘要：把工业时序洪流从“提示词负担”重构为“可治理数据平面”
在下游炼化与电池制造场景，时序信号与文字日志之间的因果关联决定了故障定位速度。  
当企业同时运营 `450,000` 个 `AVEVA PI` 活跃标签、`320,000` 条 `OPC UA` 现场流与 `85,000` 条班组交接记录时，若仍把高频浮点数组直接塞入大模型上下文，系统会在告警高峰期同步触发吞吐拥塞、成本失控与解释不一致。  
本指南给出的推荐路线是 Route A：以 `Azure IoT Operations` 保障边缘采集与 DMZ 边界自治，以 `Microsoft Fabric Eventhouse` 承担时序下采样、异常分解与单位标准化，以 `AI Search` 负责日志与知识资产检索，以 `Microsoft Foundry` 智能体执行参数化只读 `KQL` 工具调用。

该路线的核心价值不在于“再接一个模型”，而在于把工业数据链路切分为四个可验证层：  
1. 采集与缓存层只负责可靠入站，不承担语义推理。  
2. 时序计算层只输出对齐后的窗口指标，不输出无约束原始波形。  
3. 检索层只返回受资产层级过滤后的证据片段，不返回越权信息。  
4. 诊断层只组合指标与证据并生成结论，不直接改写过程控制指令。

## 2. 场景定义与刚性约束：炼化与电池双行业的统一门槛
场景一是全球炼化与石化联合体：`18` 套关键装置、`1,200` 位中控与可靠性工程师、`1 Hz` 到 `10 Hz` 标签采样、压缩机喘振与精馏塔液泛定位 `P95 < 25s`。  
场景二是动力电池超级工厂：`320,000` 条 `OPC UA` 实时流、跨班次交接文本、缺陷批次溯源、露点漂移与张力抖动关联分析。  
两类场景共享四个不可回避且必须同时满足的硬约束条件：
- 资产路径权限必须可下钻到单机组、单产线、单班组。  
- 时序与文本必须按同一事件窗对齐，避免“时间错位结论正确性幻觉”。  
- 单位换算必须可回放可审计，例如 `psig->bar` 与 `degF->degC`。  
- 工具链必须在告警风暴期间保护历史库 RPC 线程，不允许突发查询挤占生产控制通道。

## 3. 四路线架构拆解：把采集、计算、检索、诊断边界显式化
```mermaid
flowchart TD
    PlantEdge[PlantEdgeOPCUA] --> IoTOpsBroker[AzureIoTOperationsBroker]
    PIStream[AVEVAPIAdapter] --> IoTOpsBroker
    IoTOpsBroker --> EventHubIngress[EventHubIngress]
    EventHubIngress --> EventhouseCompute[FabricEventhouseKQL]
    EventhouseCompute --> SearchGrounding[AISearchGrounding]
    ShiftLogRepo[ShiftLogRepository] --> SearchGrounding
    SearchGrounding --> FoundryAgent[MicrosoftFoundryAgent]
    FoundryAgent --> OperatorDesk[OperatorDecisionDesk]
```

### 3.1 Route A（推荐）：`Azure IoT Operations` + `Eventhouse` + `AI Search` + `Microsoft Foundry`
Route A 的关键设计是“边采边整形、边检索边裁剪、边诊断边留痕”。  
`Azure IoT Operations` 在 Purdue `L3.5` 边界内执行 `OPC UA` 采集与断链续传，`Eventhouse` 使用 `KQL` 完成窗口聚合、异常分解和单位归一，`AI Search` 对班组日志、HAZOP 记录、维护手册执行混合检索与语义重排，`Microsoft Foundry` 智能体仅调用参数化只读查询。  
该路线把模型输入限制为“窗口摘要+证据切片”，显著降低长提示词对延迟和成本的放大效应。

### 3.2 Route B：外部工业 DataOps SaaS（`Cognite` / `Seeq`）
Route B 优势在于工业模板成熟、资产语义预置较完整。  
但当企业既要保留本地 OT 网络主权又要做跨区数据复制时，双平面复制与外部订阅计费会放大长期总成本。  
同时，身份治理、审计和数据分级常分散在不同控制面，导致 IT 与 OT 团队需要维护多套审批与追责流程。

### 3.3 Route C：自建 `InfluxDB` / `TimescaleDB` + `Qdrant` on AKS
Route C 可提供高度可定制能力，但日常 SRE 成本显著偏高。  
高基数标签压缩策略、跨引擎时间戳一致性、DMZ 断链后的补传状态机都需要持续维护。  
在班次交接高峰和告警叠加时，自建链路若缺少统一负载护栏，常出现排队雪崩与恢复窗口拉长。

### 3.4 Route D（反模式）：同步直查 `PI` + 原始 `CSV` 波形塞入 LLM
Route D 的常见表象是“前期接入很快”，但生产风险最高。  
当每次调用携带 `10,000+` 浮点样本并叠加文本说明，模型上下文被噪声占据，单位换算与阈值判断更容易出现偏差。  
更严重的是告警风暴下直连历史库会拖垮 RPC 线程池，导致本该服务控制室的查询被诊断任务反向挤占。

## 4. 选型决策树：先护住现场系统，再优化诊断智能度
```mermaid
flowchart TD
    NeedHist{Need historian plus shift log diagnosis?} -->|Yes| NeedDmz{Need Purdue L35 isolation?}
    NeedHist -->|No| UseLight[Use simpler analytics path]
    NeedDmz -->|Yes| NeedWindow{Need deterministic window KQL?}
    NeedDmz -->|No| RiskEdge[Recheck OT governance]
    NeedWindow -->|Yes| NeedScope{Need AssetHierarchyPath scope filter?}
    NeedWindow -->|No| FixModel[Fix metric contract first]
    NeedScope -->|Yes| PickA[Choose RouteA]
    NeedScope -->|No| PilotB[Limited RouteB pilot]
```

建议将决策流程固化为三步并绑定发布门禁：  
1. 第一步先确认 OT 边界与历史库保护阈值，确保告警风暴时不冲垮采集与归档线程。  
2. 第二步再确认 `Eventhouse` 计算口径、单位换算口径与日志权限裁剪口径一致。  
3. 第三步最后确认诊断智能体只拿窗口摘要与证据片段，禁止注入原始高频浮点数组。

## 5. 十二维治理矩阵（含三年风险调整后成本）
| 维度 | Route A（推荐） | Route B | Route C | Route D |
|---|---|---|---|---|
| 1 边界隔离与采集韧性 | `Azure IoT Operations` 在 DMZ 内断链续传并保持资产级边界控制 | 外部平台接入顺畅但跨域复制链路长且边界协同复杂 | 自建可控但 DMZ 断链恢复逻辑维护负担重 | 同步直连历史库在告警期最易触发线程争用与链路抖动 |
| 2 时序窗口计算确定性 | `Eventhouse` 原生 `KQL` 窗口聚合和异常分解口径统一可复核 | SaaS 算子丰富但跨平台口径校验成本偏高 | 算子可自定义但跨引擎口径漂移风险长期存在 | 原始 CSV 拼接缺少稳态窗口口径与回放证据 |
| 3 单位标准化与工程语义 | `psig->bar` 与 `degF->degC` 规则版本化并可审计追踪 | 平台可配置但规则落地与审计路径跨系统分散 | 规则可写但团队变更后一致性难长期保障 | 模型临时换算不可验证且高峰期误差放大 |
| 4 文本证据检索可信度 | `AI Search` 混合检索叠加语义重排并按资产路径过滤 | 外部检索能力强但身份与证据链跨域整合成本高 | 自建检索灵活但索引质量与维护强依赖人力 | 把原始波形当上下文会稀释关键文本证据 |
| 5 诊断延迟稳定性 | 窗口摘要输入控制 token 体积，`P95` 更稳定可预测 | 外部链路跨域调用在峰值期尾时延抖动更明显 | 自建链路在扩容与压缩冲突时尾延迟波动较大 | 原始样本塞入上下文导致延迟与费用同步飙升 |
| 6 历史库保护能力 | 通过参数化只读查询限制并发和扫描范围保护 RPC 池 | 平台侧保护可用但本地历史库策略联动复杂 | 需要自行实现限流熔断与回退，运维负担高 | 无保护直查最容易造成历史库可用性下滑 |
| 7 运维与值守复杂度 | 分层职责明确，可由平台团队与 OT 团队协同值守 | 双供应商合同与权限治理导致流程链条变长 | 日常补丁、容量、索引和重放均需自担 | 早期简单但长期事故响应频率和复杂度最高 |
| 8 安全与合规可审计性 | 采集、计算、检索、诊断全链路留痕便于合规复盘 | 合规能力具备但审计数据分散在多平面 | 可做审计但实现质量受团队稳定度影响大 | 日志和证据碎片化，审计复盘难以闭环 |
| 9 扩展多工厂复用效率 | 资产模板与查询模板可复制，跨工厂扩展节奏快 | 工业模板成熟但多站点费用与授权耦合度高 | 可复制但每站点工程定制量大导致周期拉长 | 依赖人工清洗 CSV，扩展到多站点几乎不可持续 |
| 10 成本可预测性 | 计算、检索与诊断分层计费，预算与产能更容易规划 | 按标签与用户订阅叠加后长期费用上升明显 | 基础设施加人力双重成本在峰值季节放大 | token 与历史库超载双重成本不可控且波动大 |
| 11 故障隔离与恢复窗口 | 异常可在层间隔离并按窗口回补，恢复路径清晰 | 多平面依赖导致根因定位与恢复协同时间更长 | 自建链路恢复依赖核心成员经验，知识集中风险高 | 故障常跨层级联扩散，恢复窗口不可预测 |
| 12 三年风险调整总成本 | `$12.500M`，含采集治理、计算治理、检索治理与诊断治理平衡最优 | `$20.000M`，跨平台复制与订阅耦合导致长期成本偏高 | `$22.500M`，高运维与高复杂度并行叠加产生持续压力 | `$31.250M`，历史库保护缺失与高 token 输入形成双重成本黑洞 |

## 6. 适用边界与反模式警戒：何时坚持推荐路线，何时限定试点
当企业存在跨工厂统一治理诉求、严格资产权限裁剪诉求、告警风暴下稳定诊断诉求时，应优先采用 Route A。  
若企业已有成熟外部工业数据平台并且合同边界清晰，可在限定区域评估 Route B，但应同步建立统一审计桥接。  
Route C 仅适合具备强时序平台团队与长期预算承诺的组织。Route D 不应进入生产白名单。

建议将以下红线写入日常变更门禁与发布审计模板：
- 禁止把未下采样原始高频数组直接注入大模型上下文。  
- 禁止在告警风暴期间开放无阈值同步历史库扫描。  
- 禁止跨资产层级绕过 `AssetHierarchyPath` 权限过滤输出诊断证据。

## 7. 五步落地路线：从 OT 采集到诊断闭环的可执行蓝图
第一步，定义资产树与标签族群，明确每类标签的采样频率、窗口宽度与保留策略。  
第二步，落地 `Azure IoT Operations` 采集与缓冲，验证断链恢复、重放顺序与安全边界。  
第三步，在 `Eventhouse` 固化 `KQL` 模板，完成下采样、异常分解、单位归一与事件窗对齐。  
第四步，在 `AI Search` 建立日志和手册索引，绑定 `AssetHierarchyPath` 过滤并验证检索召回。  
第五步，在 `Microsoft Foundry` 组装诊断智能体，强制只读参数化查询与证据链输出格式。

每一步都必须配置准入阈值、回退阈值、证据阈值三套标准，防止上线速度超过治理成熟度。  
同时应把工艺专家与平台工程师共同纳入变更评审，确保模型结论与工艺语义一致。  
对于跨厂复制，建议以区域波次推进，先验证单厂稳定性再放大到集团级共享模板。

## 8. 架构师问答（Q1-A6）：工业历史库与班组日志 RAG 的关键抉择
**Q1:** 在 `450,000` 标签和 `1,200` 名操作人员场景下，为什么不能直接把 `PI` 波形批量送入模型？  
**A1:** 因为高频波形在上下文中占用大量 token，却不能稳定提供跨窗口统计语义。更稳妥的方法是先在 `Eventhouse` 做 `10s` 与 `30s` 双层窗口，再把异常分数、趋势斜率、阈值偏离量等摘要送入模型。这样既保护历史库 RPC，也提升推理可解释性，并在告警洪峰时维持 `P95` 可控。

**Q2:** `Azure IoT Operations` 在炼化和电池场景最关键的增益是什么？  
**A2:** 关键在于边缘采集自治与断链续传。现场网络抖动、维护窗口切换、网关重启都可能导致数据缺口。`Azure IoT Operations` 能把短时断链吸收在边缘并按顺序补传，避免诊断层看到“伪异常”。这对夜班值守尤其重要，因为运维团队需要可信时间轴而不是补丁式人工修复。

**Q3:** 为什么推荐把 `AI Search` 放在日志与手册检索层，而不是把文本直接拼接到提示词？  
**A3:** `AI Search` 的混合检索和语义重排可以先筛掉无关文本，再按 `AssetHierarchyPath` 做权限裁剪，只把高相关证据送给模型。这样可显著降低噪声文本比例，避免跨设备、跨班组、跨厂区的误引用，也让审计人员可以追溯每条结论对应的证据片段和索引版本。

**Q4:** Route B 的 `Cognite` 与 `Seeq` 何时仍有试点价值？  
**A4:** 当企业短期内缺少时序与资产语义团队、且特定工厂需要快速上线模板化分析时，Route B 仍可作为限域试点。前提是要提前评估跨平面治理成本、订阅成本与数据复制成本，并明确未来是否回归统一平台。若没有退出策略，试点往往会演化为长期耦合。

**Q5:** 如何验证单位换算与窗口聚合没有引入“看不见的工程偏差”？  
**A5:** 建议维护包含 `psig`、`bar`、`degF`、`degC` 的黄金样本集，并在每次查询模板升级后执行回归。回归结果需同时记录窗口边界、采样密度、异常阈值和换算误差上限。只要任一批次误差超过 `0.02`，就应自动降级到只读观察模式并触发人工复核。

**Q6:** 若必须在 `25s` 内给出压缩机喘振根因候选，怎样平衡速度与可靠性？  
**A6:** 先把工艺相关标签预分组并设定优先查询窗口，确保关键指标在首批 `KQL` 查询内返回；再把日志证据按班次和设备过滤后送入模型，避免广域检索拖慢响应。最终输出需要包含指标来源、日志来源和置信区间，便于值班工程师在单屏内完成判断并快速下发处置。

量化阈值建议可按以下数值门槛执行并持续复盘：`5`、`10`、`15`、`20`、`25`、`30`、`45`、`60`、`90`、`120`、`180`、`240`、`300`、`450`、`600`、`900`。  
在根因定位工作流中，应同时记录这些阈值对应的告警数、回执时长、误报比例、复盘结论与班次上下文，避免仅凭单次处置结论调整全局策略。  
若同一装置在连续 `3` 个班次都触发高于 `120` 的异常窗口计数，建议自动切换到强化保护模式并强制双人复核，确保生产安全优先级高于局部效率追求。  

补充建议一：把每个班次的诊断结论、回执动作、复盘结果写回统一知识库，形成可迭代的事件图谱。  
补充建议二：将 `18` 套装置按关键性分层，关键装置启用更严格查询预算与并发保护。  
补充建议三：对 `85,000` 条交接日志建立术语标准化词典，减少同义词导致的检索偏差。  
补充建议四：建立跨岗位复盘模板，明确工艺、设备、自动化、数据平台四方责任边界。  
补充建议五：把季度成本评审与故障复盘绑定，确保性能优化与预算治理同步推进。

补充建议六：围绕压缩机、换热器、塔器、干燥炉等关键资产建立“标签健康度画像”，将缺失率、漂移率、突变率、回补率、阈值命中率统一纳入同一评分卡，形成跨班次共享的稳定性基线。  
补充建议七：将历史库保护动作与班组交接模板强绑定，要求每次值守结束前输出“本班触发次数、最大并发、最大窗口延迟、最慢回执链路、已执行降级动作”五项摘要，减少跨班沟通损耗。  
补充建议八：在年度治理计划中预留专项预算用于模板回归、术语维护、权限审计和演练复盘，避免系统只在事故后被动修补而缺乏前瞻性工程投入。  

## 9. 确定性门禁脚本：时序采样、窗口计算与历史库保护校验
```python
from dataclasses import dataclass
from typing import List


@dataclass(frozen=True)
class HistorianWindow:
    window_name: str
    tag_rate_per_second: int
    downsample_ratio: float
    eventhouse_query_p95_seconds: float
    unit_parity_delta: float
    archive_rpc_guard_triggered: bool


def evaluate(windows: List[HistorianWindow]) -> str:
    if not windows:
        raise ValueError("windows must not be empty")

    peak_tag_rate = max(w.tag_rate_per_second for w in windows)
    if peak_tag_rate > 4500000:
        raise AssertionError(f"tag rate overflow: {peak_tag_rate}")

    min_ratio = min(w.downsample_ratio for w in windows)
    if min_ratio < 8.0:
        raise AssertionError(f"downsample ratio too small: {min_ratio}")

    max_query = max(w.eventhouse_query_p95_seconds for w in windows)
    if max_query > 25.0:
        raise AssertionError(f"query p95 too high: {max_query}")

    max_unit_delta = max(w.unit_parity_delta for w in windows)
    if max_unit_delta > 0.02:
        raise AssertionError(f"unit conversion parity drift: {max_unit_delta}")

    if any(w.archive_rpc_guard_triggered for w in windows):
        raise AssertionError("historian archive rpc guard triggered")

    return "INDUSTRIAL_HISTORIAN_PI_EVENTHOUSE_RAG_GATE_PASS"


if __name__ == "__main__":
    sample = [
        HistorianWindow("normal_shift", 2900000, 12.0, 8.4, 0.004, False),
        HistorianWindow("alarm_flood", 4100000, 10.0, 18.9, 0.007, False),
        HistorianWindow("maintenance_restart", 2500000, 14.0, 7.2, 0.003, False),
    ]
    token = evaluate(sample)
    print(token)
    print("peak_tag_rate=4100000, min_downsample=10.0, query_p95=18.9, unit_delta=0.007")
```

## 10. 生产级 Bicep：工业时序诊断控制平面（私网、RBAC、可观测）
```bicep
targetScope = 'resourceGroup'

@description('Deployment prefix')
@minLength(5)
param prefix string = 'histai'

@description('Deployment location')
param location string = resourceGroup().location

@description('Subnet resource ID for private endpoints')
param privateEndpointSubnetId string

var logName = '${prefix}log'
var appiName = '${prefix}appi'
var identityName = '${prefix}id'
var planName = '${prefix}plan'
var appName = '${prefix}app'
var eventHubNsName = '${prefix}ehns'
var eventHubName = '${prefix}ingest'
var searchName = '${prefix}srch'
var kvName = '${prefix}kv'

resource workspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: logName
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

resource identity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: identityName
  location: location
}

resource appPlan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  sku: {
    name: 'P1v3'
    tier: 'PremiumV3'
    size: 'P1v3'
    capacity: 1
  }
  kind: 'linux'
  properties: {
    reserved: true
  }
}

resource webApp 'Microsoft.Web/sites@2023-12-01' = {
  name: appName
  location: location
  kind: 'app,linux'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${identity.id}': {}
    }
  }
  properties: {
    serverFarmId: appPlan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'DOTNETCORE|8.0'
      minTlsVersion: '1.2'
      ftpsState: 'Disabled'
      appSettings: [
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appInsights.properties.ConnectionString
        }
        {
          name: 'EVENTHUB_NAMESPACE'
          value: eventHubNsName
        }
      ]
    }
  }
}

resource eventHubNs 'Microsoft.EventHub/namespaces@2024-01-01' = {
  name: eventHubNsName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
    capacity: 2
  }
  properties: {
    publicNetworkAccess: 'Disabled'
    zoneRedundant: true
  }
}

resource eventHub 'Microsoft.EventHub/namespaces/eventhubs@2024-01-01' = {
  parent: eventHubNs
  name: eventHubName
  properties: {
    messageRetentionInDays: 3
    partitionCount: 8
    status: 'Active'
  }
}

resource search 'Microsoft.Search/searchServices@2023-11-01' = {
  name: searchName
  location: location
  sku: {
    name: 'standard'
  }
  properties: {
    publicNetworkAccess: 'disabled'
    replicaCount: 2
    partitionCount: 2
    hostingMode: 'default'
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    enabledForDeployment: false
    enabledForDiskEncryption: false
    enabledForTemplateDeployment: false
    softDeleteRetentionInDays: 90
  }
}

resource eventHubPe 'Microsoft.Network/privateEndpoints@2023-09-01' = {
  name: '${prefix}ehpe'
  location: location
  properties: {
    subnet: {
      id: privateEndpointSubnetId
    }
    privateLinkServiceConnections: [
      {
        name: 'eventhub-namespace-connection'
        properties: {
          privateLinkServiceId: eventHubNs.id
          groupIds: [
            'namespace'
          ]
        }
      }
    ]
  }
}

resource dataSenderRole 'Microsoft.Authorization/roleDefinitions@2022-04-01' existing = {
  scope: resourceGroup()
  name: '2b629674-e913-4c01-ae53-ef4638d8f975'
}

resource eventHubSenderAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, identity.id, eventHubNs.id, 'hist-sender-role')
  scope: eventHubNs
  properties: {
    principalId: identity.properties.principalId
    roleDefinitionId: dataSenderRole.id
    principalType: 'ServicePrincipal'
  }
}

output appIdentityPrincipalId string = identity.properties.principalId
output eventHubNamespaceResourceId string = eventHubNs.id
output eventHubName string = eventHub.name
output aiSearchServiceName string = search.name
output keyVaultUri string = keyVault.properties.vaultUri
```

## 11. 生产级 KQL：时序异常窗口与班组交接日志关联分析
```kql
let WindowStart = ago(2h);
let WindowEnd = now();
let TagsRaw = HistorianTelemetry
| where Timestamp between (WindowStart .. WindowEnd)
| where AssetId in ('CrackerA', 'DistillationB', 'CoaterLineC')
| summarize AvgValue = avg(Value), MaxValue = max(Value), SampleCount = count() by bin(Timestamp, 10s), AssetId, TagName, Unit;
let TagsNormalized = TagsRaw
| extend NormalizedValue = case(Unit == 'psig', (AvgValue + 1.01325) * 0.0689476, Unit == 'degF', (AvgValue - 32.0) * 0.5555556, AvgValue)
| summarize AvgNorm = avg(NormalizedValue), MaxNorm = max(NormalizedValue), Samples = sum(SampleCount) by bin(Timestamp, 30s), AssetId, TagName;
let AnomalySeries = TagsNormalized
| make-series Metric = avg(AvgNorm) on Timestamp from WindowStart to WindowEnd step 30s by AssetId, TagName
| extend (AnomalyFlags, AnomalyScore, Baseline) = series_decompose_anomalies(Metric, 2.2, -1, 'linefit')
| mv-expand Timestamp to typeof(datetime), Metric to typeof(real), AnomalyFlags to typeof(long), AnomalyScore to typeof(real), Baseline to typeof(real)
| where AnomalyFlags != 0;
let ShiftLog = ShiftHandoffLog
| where LogTime between (WindowStart .. WindowEnd)
| project ShiftId, OperatorId, AssetId, LogTime, LogSummary;
AnomalySeries
| join kind=leftouter ShiftLog on AssetId
| where LogTime between (Timestamp - 15m .. Timestamp + 15m) or isempty(LogTime)
| summarize Alerts = count(), PeakScore = max(AnomalyScore), LastMetric = arg_max(Timestamp, Metric), RelatedLogs = dcountif(ShiftId, isnotempty(ShiftId)) by AssetId, TagName
| order by PeakScore desc, Alerts desc
```

## 12. 关键 SLO 与容量边界：用数据面预算保护诊断面稳定性
```mermaid
flowchart TD
    SampleBudget[TagSamplingBudget] --> WindowBudget[WindowAggregationBudget]
    WindowBudget --> QueryBudget[EventhouseQueryBudget]
    QueryBudget --> RetrievalBudget[AISearchRetrievalBudget]
    RetrievalBudget --> TokenBudget[FoundryTokenBudget]
    TokenBudget --> SLOBoard[SLOAndCostBoard]
```

建议将容量预算拆成五段：采样预算、窗口预算、查询预算、检索预算、token 预算。  
在炼化场景可把告警高峰定义为每 `5` 分钟滚动窗，当窗口内告警数超过阈值时自动收紧查询并发。  
在电池场景应对涂布和化成工段分别设置窗口模板，避免单一模板误伤多工艺差异。  
所有预算策略都应可参数化调节，并将调节记录纳入审计。

## 13. 安全与治理：IT/OT 协同下的最小权限与证据闭环
采集层需要按站点、产线、设备实施最小权限，查询层需要按资产路径实施最小可见性。  
诊断层输出必须携带证据引用与时间窗说明，禁止只给“黑盒结论”而无依据。  
建议把访问令牌生命周期控制在短时范围，并将越权尝试、重复查询、异常峰值写入统一告警。  
对跨区域部署，应同步建立区域级应急策略，确保单区域故障不会扩散为全局诊断中断。

## 14. 运维模型：白天优化模型，夜间保护生产
白天重点工作是优化窗口模板、校准检索排序、整理术语词典。  
夜间重点工作是守住历史库保护阈值、确认异常队列可回放、保证诊断链路可降级。  
建议建立双轨值守：平台值守关注数据面健康，工艺值守关注设备行为解释。  
当两条值守轨迹发现冲突时，默认以保守策略保护生产连续性，再开展根因复盘。

## 15. ROI 与组织落地：从单厂提效走向集团复用
若企业按单厂建设孤立诊断系统，知识沉淀很难跨厂迁移。  
采用 Route A 可将窗口模板、检索模板、诊断提示模板形成可复制资产，降低后续上线成本。  
在集团层面，统一模板与统一评审机制可让新工厂接入周期从季度缩短到月度。  
ROI 评估建议同时纳入停机损失降低、误报减少、值班效率提升与合规审计成本下降。

## 16. 三年风险调整后 TCO：把 `AVEVA PI` 保护能力纳入总账
### 16.1 成本口径与风险口径假设
本节以 `AVEVA PI` 历史库保护成本、时序计算成本、检索治理成本、诊断运维成本四类口径组成总成本。  
风险口径覆盖告警风暴冲击、跨域复制治理、运维人力波动、错误诊断导致的停机代价。  
所有路线都采用同一业务负载基线，确保比较公平且可复现。

### 16.2 路线级三年总成本对比（USD）
| 路线 | 三年风险调整后总成本（USD） | 相对倍率 |
|---|---:|---:|
| Route A（推荐） | `$3.800M` + `$4.100M` + `$2.900M` + `$1.700M` = **`$12.500M (1.00x)`** | `1.00x` |
| Route B | `$7.400M` + `$5.600M` + `$3.500M` + `$3.500M` = **`$20.000M (1.60x)`** | `1.60x` |
| Route C | `$4.900M` + `$5.200M` + `$7.100M` + `$5.300M` = **`$22.500M (1.80x)`** | `1.80x` |
| Route D | `$3.200M` + `$9.800M` + `$5.500M` + `$12.750M` = **`$31.250M (2.50x)`** | `2.50x` |

## 17. 上线核对清单：发布前必须一次性验证通过
- 校验 `Azure IoT Operations` 采集断链续传与事件顺序一致性。  
- 校验 `Eventhouse` 查询模板的窗口口径、单位口径与权限口径。  
- 校验 `AI Search` 索引过滤是否严格遵循资产层级范围。  
- 校验 `Microsoft Foundry` 智能体只调用参数化只读工具，不允许原始波形注入。  
- 校验历史库保护阈值触发时的自动降级和人工接管流程。

## 18. 结论：工业智能体的竞争力取决于“数据平面治理”，不是“提示词长度”
对于工业时序与班组日志联合诊断，架构优先级应始终是“先稳态、后智能”。  
Route A 通过采集、计算、检索、诊断分层治理，把可用性、可解释性、可审计性和可扩展性同时纳入同一工程闭环。  
只要企业坚持窗口化、证据化、最小权限化的设计原则，就能在高并发与高风险场景下持续提升诊断效率并控制总成本。
