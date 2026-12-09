# 生物制药生物反应器 `PAT` / Raman / `ISA-88` 批次谱系接地选型 FAQ（#596）

## 1) 场景定义与运行目标

本指南聚焦生物制药上游发酵的 `PAT` 多模态偏差调查与放行证据接地：在 `2,000 L` 反应器规模下，团队要同时处理在线 Raman 光谱（`400–3,200 cm-1`）、`OPC UA` 采样点（`pH`、`DO`、sparging）、`ISA-88` 配方阶段窗口、`LIMS` 离线糖基化检测，以及 `21 CFR Part 11` / `EU GMP Annex 11` 的 `ALCOA+` 审计要求。目标是在高并发批次窗口保持偏差解释一致、证据链完整、并严格阻断自动写回设定值。

运行目标可量化为三组：一是偏差识别时延 `P95 <= 6.5` 分钟，二是批次证据完整率 `>= 99.4%`，三是高风险写回拦截率 `100%`。这三组目标必须联动评估，不能只看单一模型准确率。因为制程偏差调查不仅是预测问题，还涉及工艺上下文重建、阶段对齐、审计追责与放行责任划分。

## 2) 四条路线摘要（Route A/B/C/D）

- **Route A（推荐）**：`Azure IoT Operations` 承接 `OPC UA` 边缘采集，`Microsoft Fabric Real-Time Intelligence` 在 `Eventhouse` 做 `ISA-88` 阶段对齐与 `PLS` 潜变量投影，`Azure AI Search` 负责混合检索与批次谱系过滤，`Azure AI Foundry` 仅做只读偏差解释与 CAPA 建议，并以不可变引用哈希固化证据。
- **Route B**：`Sartorius Umetrics SIMCA-online` + `Emerson DeltaV Spectral PAT` / `AVEVA PI Asset Framework`，在商用 PAT 验证方面成熟，但跨 `QMS/LIMS` 非结构化偏差证据检索成本高。
- **Route C**：手工 `PI` CSV 导出 + 通用向量检索，常见问题是 `ISA-88` 阶段时间戳漂移、Raman 基线漂移误读、`ALCOA+` 谱系断裂。
- **Route D（反模式）**：把 `2,800` 通道原始 Raman 阵列直接喂给 LLM，或允许 Agent 直接通过 `OPC UA` 写回喂料泵设定值，导致验证失效与批次损失暴露。

## 3) Route A 架构深拆（PAT 多模态 + 批次谱系）

### 3.1 边缘采集与阶段对齐：`Azure IoT Operations` + `ISA-88`

Route A 的第一层是时间语义统一。通过 `Azure IoT Operations` 把反应器传感器流、Raman 采样、配方阶段切换事件统一到可追踪时间线，再按 `ISA-88` 阶段窗口标记 inoculation、feed、hold、harvest 等关键片段，避免“跨阶段拼接”造成误判。

### 3.2 实时推理与检索接地：`Fabric RTI` + `Azure AI Search`

第二层是实时证据关联。`Fabric Eventhouse` 完成窗口聚合与异常分数计算，`Azure AI Search` 则把批次记录、偏差调查、SOP、历史 CAPA 与 `LIMS` 结果拉通检索。检索结果必须带阶段、批次、谱图片段与文档引用位置，保证每个结论都可追溯。

### 3.3 合规守卫与证据链：`Purview` + `ALCOA+`

第三层是合规与追责。`Microsoft Purview` 统一标签和访问策略，所有偏差结论都绑定不可变哈希、版本和责任主体。这样在监管复盘时，团队可直接回放“数据来源—分析步骤—结论输出”的全链路，而不是临时拼凑证据。

### 3.4 只读协同与写回阻断：`Azure AI Foundry`

第四层是执行边界。`Azure AI Foundry` 仅输出偏差解释与 CAPA 建议，默认禁止 `OPC UA` 写回设定值。任何设定值调整必须进入人工审批流程并记录双签核。该边界可显著降低“模型建议直接变成控制动作”的失控风险。

```mermaid
flowchart LR
  SensorEdge[OPC_UA_Edge_Stream] --> FabricRTI[Fabric_Eventhouse_ISA88_Windowing]
  RamanIngest[Raman_Spectral_400_3200] --> FabricRTI
  FabricRTI --> SearchPlane[Azure_AI_Search_Hybrid_Retrieval]
  SearchPlane --> FoundryCopilot[Foundry_Readonly_Deviation_Copilot]
  FoundryCopilot --> QaReview[QA_HITL_Review]
  QaReview --> CapaLog[Immutable_CAPA_Evidence_Log]
```

## 4) Route B（`Sartorius` / `SIMCA` / `DeltaV`）适配边界

Route B 在化学计量学模型验证和工艺工程师熟悉度方面有优势，特别是历史上已经围绕 `SIMCA` 与 `DeltaV` 建立控制策略的组织，能在短周期内落地局部优化。但当团队要求把 `QMS`、`LIMS`、批记录文本、偏差调查结论做统一语义检索时，跨系统证据拼接往往变成主要瓶颈。

此外，商业套件在“标准流程”上效率很高，但在跨区域法规差异、自定义审计字段、可编排发布门禁方面弹性有限。组织应权衡：是优先获得短期稳态工具链，还是优先获得可持续演进的统一治理面。

## 5) 四路线决策矩阵（12 项）

| 维度 | Route A（推荐） | Route B（Sartorius / SIMCA / DeltaV） | Route C（PI CSV + 通用 RAG） | Route D（原始谱图直喂 + 自动写回） |
|---|---|---|---|---|
| 1. 阶段语义一致性 | `ISA-88` 阶段窗口强约束，跨阶段误配显著降低。 | 设备侧一致性好，跨系统阶段语义需额外映射。 | 时间戳人工拼接误差高，阶段漂移频发。 | 无阶段边界防护，结论漂移不可控。 |
| 2. Raman 解释可信度 | `PLS` + 历史批次证据联合解释，引用可追溯。 | 光谱模型成熟但跨文档证据联动有限。 | 基线漂移易被误判为代谢异常。 | 原始高维阵列压缩后信息丢失严重。 |
| 3. 合规可审计性 | `ALCOA+` 哈希链完整，追责路径清晰。 | 套件内审计强，跨域证据聚合成本高。 | 手工导出链路造成审计断点。 | 直接写回违反验证边界风险高。 |
| 4. 写回安全边界 | 默认只读并强制人工双签核。 | 可配置边界但依赖实施规范。 | 脚本散落导致边界漂移。 | Agent 可直接写回，风险最大。 |
| 5. 多批次并发弹性 | 通过 RTI 与检索缓存保持稳定吞吐。 | 许可与实例扩展存在成本门槛。 | 人工清洗限制并发上限。 | 上下文爆炸导致延迟与失败率飙升。 |
| 6. 证据接地完整率 | 批次、阶段、文档三元关联完整。 | 工艺数据强，文本证据联动中等。 | 文档与时序关联常缺失。 | 几乎无法形成可复核证据闭环。 |
| 7. 运维演进速度 | 周级策略迭代并可灰度验证。 | 季度级变更更常见。 | 每次改造都依赖人工流程。 | 变更不可控且回滚困难。 |
| 8. 失效处置效率 | 指标与证据统一，定位路径短。 | 厂商协同链条较长。 | 证据分散导致排障慢。 | 事故面广且止损窗口短。 |
| 9. 成本可预测性 | 可按批次负载分层调度与预算治理。 | 许可结构在高并发下陡增。 | 人工成本随规模线性上升。 | 批次污染损失呈跳变放大。 |
| 10. 数据主权治理 | Purview 标签与访问策略统一。 | 跨套件策略一致性需要额外治理。 | CSV 流转增加泄露面。 | 治理缺失导致高监管风险。 |
| 11. 组织协同效率 | QA、工艺、IT 共用统一证据平面。 | 团队边界清晰但信息割裂。 | 协同依赖会议与邮件。 | 责任归属模糊且冲突频繁。 |
| 12. 三年 TCO | `$34.560M (1.00x)` | `$57.024M (1.65x)` | `$71.280M (2.06x)` | `$140.832M (4.08x)` |

## 6) 失效治理策略

生物反应器 PAT 场景最常见的失效不是单点模型误差，而是“感知链、语义链、审计链”三链错位：第一类是 Raman 蓝宝石窗污染或荧光饱和导致谱峰漂移；第二类是洁净区网络抖动触发 `OPC UA` 边缘缓存堆积，造成阶段时间戳回放顺序错乱；第三类是 `LIMS` 离线 HPLC 结果回写滞后，导致在线异常解释与放行结论不同步。治理策略必须把这三类故障放到同一套批次谱系框架里，按“识别、隔离、补证、复判、签核”五步执行。

针对谱图质量失真，建议在每个批次强制执行双阈值门禁：`Hotelling T2` 用于识别整体偏离，`Q residual` 用于识别局部重建误差。若任一指标超阈值，系统不直接输出 CAPA 结论，而是先触发“参考谱重匹配 + 光路健康检查 + 清洁日志核验”。针对网络分区，`OPC UA` 侧必须启用 store-and-forward，并记录缓存入队时刻、出队时刻、补传批次号与重排结果，避免时间线在回放时被误认为真实过程波动。

针对离线检验延迟，平台应把 `LIMS` 样本采集时间、实验完成时间、结果发布时间分开建模，防止把“实验室排队”误判为“过程质量恶化”。只有当在线特征与离线结果在同一 `ISA-88` 阶段窗口内完成证据对齐，QA 才允许进入最终放行决策。通过这种分层治理，团队可以在不牺牲审计严谨性的前提下，把异常处理从一次性人工救火转为可复用的工程闭环。

## 7) 交付蓝图与角色分工

推荐采用四泳道交付模型：`OT Process Control` 负责传感器、配方、执行器与边缘网关；`MSAT Chemometrics` 负责 Raman 光谱建模、异常解释与模型漂移监控；`QA/QP` 负责偏差分级、放行判定与审计签核；`Cloud Platform` 负责 `Eventhouse`、`Azure AI Search`、`Purview` 与函数门禁的稳定运行。四泳道既独立负责，也共享统一批次主键与证据字典，保证跨团队对同一事件的解释一致。

实施阶段建议分三波推进：第一波（`0-30` 天）完成数据契约与阶段映射，第二波（`31-90` 天）完成联调与演练，第三波（`91-180` 天）进入持续优化。每波都要定义交付产物：例如 OT 输出传感器校准包，MSAT 输出模型版本与阈值证明，QA 输出签核模板，平台团队输出审计可回放查询。这样可以避免“模型先行、证据滞后”的常见割裂问题。

```mermaid
flowchart LR
  OtLane[OT_Process_Control_Lane] --> BatchGate[Batch_Genealogy_Gate]
  MsatLane[MSAT_Chemometrics_Lane] --> BatchGate
  QaLane[QA_Review_Lane] --> BatchGate
  QpLane[QP_Disposition_Lane] --> BatchGate
  BatchGate --> GmpOps[Ops_24x7_GMP_Operations]
```

## 8) 六个深度问答（Q1-Q6）

**Q1：在发酵批次中，如何区分 Raman 荧光饱和造成的假异常与真实代谢偏移？**  
**A：** 关键做法是把“光学健康”与“生化健康”拆成两条判定轨。光学轨先看探头清洁记录、蓝宝石窗透过率、基线抬升斜率和暗电流噪声；生化轨再看葡萄糖、乳酸、`VCD` 与气体交换的协同变化。若只看单条谱峰，会把清洁不足、气泡遮挡、探头温漂等物理因素误判成代谢问题。建议在每批次固定采集 `8` 个参考窗口，分别覆盖接种后 `0.5h`、`2h`、`6h`、`12h`、`24h`、`48h`、`72h`、`96h`，并将在线判定与离线 HPLC 在 `30` 分钟容忍窗内对齐。只有当光学轨和生化轨都满足一致性条件，才允许输出“真实偏移”结论。  

**Q2：`ISA-88` 阶段边界在实际系统里最容易被什么打破，如何防止阶段错配污染训练集？**  
**A：** 最常见破坏来自两类事件：一是人工临时操作导致阶段切换事件晚写或漏写，二是边缘网关补传时把历史数据按接收时间而非发生时间入库。防护策略是对每条时序记录同时保留 `event_time`、`ingest_time`、`sequence_id`，并在进入训练集前执行阶段一致性审计。若同一记录在 `event_time` 与 `sequence_id` 上冲突，系统必须进入隔离区，不允许直接参与建模。建议每周抽样 `120` 条高风险片段执行人工复核，并以 `95%` 一致率作为阶段标签准入门槛，低于门槛时自动触发数据重建任务。  

**Q3：面对 `LIMS` 离线结果常见的 `4-24` 小时滞后，如何保证在线偏差结论不误导放行决策？**  
**A：** 在线系统只能给“候选解释”，不能直接给“放行结论”。具体做法是建立双态判定：`provisional` 表示在线初判，`release-eligible` 表示离线结果已对齐。当 `LIMS` 延迟超过阈值时，平台应自动延后高风险批次的最终建议，并给出缺失证据清单。对业务影响最大的不是延迟本身，而是延迟期间错误地把候选解释当成最终结论。建议在看板上同时展示 `lag_p50`、`lag_p95`、待补证批次数、超时批次数，并为 QA 预设三种动作模板：继续观察、追加采样、进入 CAPA。这样可以把不确定性显式化，避免“默认放行”的隐性风险。  

**Q4：为什么 Route C（CSV 导出 + 通用检索）在审计阶段经常失败，即使模型看起来可用？**  
**A：** 审计失败通常不是因为模型分数低，而是证据链无法闭环。CSV 流程会在导出、清洗、再入库之间引入多次手工转换，导致“同一字段多版本”“同一时间多口径”“同一结论缺来源”三类问题。监管审查关注的是可追溯性而不是平均精度：审查员会问某个结论对应的原始谱段、操作日志、审批动作是否一键回放。若答案需要跨 `5` 个文件夹手动拼接，即使模型 AUC 很高也会被判定控制不足。实践中，应优先建设原始证据链可回放能力，再讨论高级模型优化，否则后期返工成本会远高于前期节省的人天。  

**Q5：在 Route A 中，`Purview` 与 `Azure AI Search` 应如何协同，才能让批次谱系既可查又可控？**  
**A：** `Purview` 负责“谁可以看什么”，`Azure AI Search` 负责“在许可范围内如何高效找”。两者协同时要避免两种极端：一是只做检索性能不做权限裁剪，导致敏感批次被误暴露；二是只做权限不做检索优化，导致 QA 在紧急窗口找不到关键证据。建议把批次号、阶段号、样本号、文档版本、审批状态做成统一过滤维度，并把高风险批次默认绑定更严格的访问策略。对于跨站点协作，可通过策略模板把“研发可见、生产受限、审计全量”三种视图固化，既满足分权治理，也避免重复配置带来的运维错误。  

**Q6：如果组织要在 `180` 天内把 PoC 升级为受监管生产，最关键的量化里程碑是什么？**  
**A：** 建议设置四组里程碑：第 `30` 天完成数据契约与阶段映射；第 `60` 天完成门禁函数与只读边界；第 `120` 天完成跨团队演练并达到 `>=98%` 证据完整率；第 `180` 天完成外部审计预演并形成标准化周报。每组里程碑都要绑定可验证指标，例如调查时延、误警率、补证时长、签核周期、回滚成功率。若某项指标连续 `3` 周未达标，不应继续扩容，而应冻结变更窗口做专项整改。这样做的收益是把“上线冲动”转化为“可持续生产节奏”，确保技术进度与合规成熟度同步提升。

## 9) 生物反应器 `PAT` 谱系门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class BioreactorPatSnapshot:
    isa88_phase_aligned: bool
    hotelling_t2: float
    t2_limit: float
    q_residual: float
    q_limit: float
    alcoa_hash_present: bool
    opcua_setpoint_write_requested: bool


class BioreactorPatGenealogyGuard:
    """Deterministic guard for PAT deviation investigation and release grounding."""

    def evaluate(self, snap: BioreactorPatSnapshot) -> Dict[str, object]:
        reasons: List[str] = []

        if not snap.isa88_phase_aligned:
            reasons.append("ISA-88 phase misalignment detected.")

        if snap.hotelling_t2 > snap.t2_limit:
            reasons.append("Hotelling T2 exceeds configured control limit.")

        if snap.q_residual > snap.q_limit:
            reasons.append("Q-residual exceeds configured reconstruction limit.")

        if not snap.alcoa_hash_present:
            reasons.append("ALCOA+ immutable batch-hash evidence is missing.")

        if snap.opcua_setpoint_write_requested:
            reasons.append("Direct OPC UA setpoint write is blocked by policy.")

        should_block = len(reasons) > 0
        return {
            "should_block": should_block,
            "reason_count": len(reasons),
            "reasons": reasons,
        }


def _self_test() -> None:
    guard = BioreactorPatGenealogyGuard()

    blocked = guard.evaluate(
        BioreactorPatSnapshot(
            isa88_phase_aligned=False,
            hotelling_t2=5.8,
            t2_limit=4.2,
            q_residual=1.30,
            q_limit=1.05,
            alcoa_hash_present=False,
            opcua_setpoint_write_requested=True,
        )
    )
    assert blocked["should_block"] is True
    assert blocked["reason_count"] == 5

    passed = guard.evaluate(
        BioreactorPatSnapshot(
            isa88_phase_aligned=True,
            hotelling_t2=3.4,
            t2_limit=4.2,
            q_residual=0.82,
            q_limit=1.05,
            alcoa_hash_present=True,
            opcua_setpoint_write_requested=False,
        )
    )
    assert passed["should_block"] is False
    assert passed["reason_count"] == 0


if __name__ == "__main__":
    _self_test()
```

## 10) 门禁基础设施（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Deployment region')
param location string = resourceGroup().location

@description('Storage account name (3-24 lowercase alphanumeric)')
param storageAccountName string

@description('Function app name')
param functionAppName string

@description('Azure AI Search service name (2-60 lowercase letters, digits, or dashes)')
param searchServiceName string

@description('Application Insights connection string')
param appInsightsConnectionString string

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
  }
}

resource search 'Microsoft.Search/searchServices@2023-11-01' = {
  name: searchServiceName
  location: location
  sku: {
    name: 'standard'
  }
  properties: {
    publicNetworkAccess: 'enabled'
    disableLocalAuth: true
    hostingMode: 'default'
    partitionCount: 1
    replicaCount: 1
  }
}

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: '${functionAppName}-plan'
  location: location
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
  }
  properties: {
    reserved: true
  }
}

resource app 'Microsoft.Web/sites@2023-12-01' = {
  name: functionAppName
  location: location
  kind: 'functionapp,linux'
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'DOTNET-ISOLATED|8.0'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'dotnet-isolated'
        }
        {
          name: 'FUNCTIONS_EXTENSION_VERSION'
          value: '~4'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: storage.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appInsightsConnectionString
        }
        {
          name: 'AZURE_SEARCH_SERVICE_ENDPOINT'
          value: 'https://${search.name}.search.windows.net'
        }
      ]
    }
  }
}

resource blobDataReaderRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(app.id, storage.id, 'StorageBlobDataReader')
  scope: storage
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
  }
}

resource searchIndexDataReaderRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(app.id, search.id, 'SearchIndexDataReader')
  scope: search
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '1407120a-92aa-4202-b7e9-c0e197c71c8f')
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
  }
}

output functionPrincipalId string = app.identity.principalId
output searchEndpoint string = 'https://${search.name}.search.windows.net'
```

## 11) 14 天批次与阶段联查（KQL）

```kql
let StartTime = ago(14d);
let Raman = BioreactorRamanPat_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by BatchId_g, Phase_s
| project
    BatchId_g,
    Phase_s,
    RamanT2_d = todouble(HotellingT2_d),
    RamanQ_d = todouble(QResidual_d),
    RamanShiftCm_d = todouble(RamanPeakShiftCm_d);
let Telemetry = BioreactorOpcUaTelemetry_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by BatchId_g, Phase_s
| project
    BatchId_g,
    Phase_s,
    Ph_d = todouble(Ph_d),
    DoPct_d = todouble(DissolvedOxygenPct_d),
    SpargeSlm_d = todouble(SpargeFlowSlm_d);
let Genealogy = BioreactorBatchGenealogy_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by BatchId_g
| project
    BatchId_g,
    AlcoaHash_s = tostring(AlcoaHash_s),
    RecipeVersion_s = tostring(RecipeVersion_s),
    WritebackAttempt_b = tobool(WritebackAttempt_b);
Raman
| fullouter Telemetry on BatchId_g, Phase_s
| fullouter Genealogy on BatchId_g
| extend
    batch_id = tostring(coalesce(BatchId_g, BatchId_g1, BatchId_g2)),
    phase = tostring(coalesce(Phase_s, Phase_s1, "unknown")),
    t2 = todouble(coalesce(RamanT2_d, 0.0)),
    q_residual = todouble(coalesce(RamanQ_d, 0.0)),
    raman_shift = todouble(coalesce(RamanShiftCm_d, 0.0)),
    ph = todouble(coalesce(Ph_d, 0.0)),
    do_pct = todouble(coalesce(DoPct_d, 0.0)),
    sparge_slm = todouble(coalesce(SpargeSlm_d, 0.0)),
    has_alcoa_hash = iif(isempty(AlcoaHash_s), false, true),
    writeback_attempt = tobool(coalesce(WritebackAttempt_b, false))
| project-away
    BatchId_g,
    BatchId_g1,
    BatchId_g2,
    Phase_s,
    Phase_s1,
    RamanT2_d,
    RamanQ_d,
    RamanShiftCm_d,
    Ph_d,
    DoPct_d,
    SpargeSlm_d,
    AlcoaHash_s,
    RecipeVersion_s,
    WritebackAttempt_b
| project
    batch_id,
    phase,
    t2,
    q_residual,
    raman_shift,
    ph,
    do_pct,
    sparge_slm,
    has_alcoa_hash,
    writeback_attempt,
    guard_should_block = iif(
        t2 > 4.2
        or q_residual > 1.05
        or has_alcoa_hash == false
        or writeback_attempt == true,
        true,
        false
    )
| order by guard_should_block desc, t2 desc
```

## 12) 可观测性与审计闭环

在生物制药 PAT 体系里，可观测性必须围绕“批次谱系可回放”展开。核心不是堆指标，而是保证任意一条偏差结论都能追溯到原始信号、阶段语义、算法版本、审批动作。推荐把 `Eventhouse` 作为时序事实层，把 `Azure AI Search` 作为证据检索层，把 `Purview` 作为策略与标签层，再通过统一批次键做跨层关联。这样 QA 或 QP 在复核时可以先看摘要，再一键钻取到原始片段。

审计闭环建议采用三包模型：`Data Evidence Pack`（传感器与谱图片段）、`Decision Evidence Pack`（门禁判定与阈值命中）、`Release Evidence Pack`（签核动作与 CAPA 处置）。每个 Evidence Pack 都要带版本号、生成时间、责任角色和校验哈希。若任何一包缺失，系统应禁止输出最终放行建议，而不是静默降级。通过显式缺失机制，团队能在流程早期发现治理断点。

对于跨站点运行，建议按站点维度维护独立健康分数，避免“全局平均掩盖局部失控”。一旦某站点出现 Raman 质量异常、`OPC UA` 缓存堆积或 `LIMS` 延迟飙升，平台应自动把该站点切换到强化审查模式，并将该状态写入周报。这样管理层可以在资源调度和质量风险之间做透明决策，而不再依赖口头同步。

## 13) 基准实验与复现设计

复现实验建议覆盖 `12` 类扰动：探头污染、荧光饱和、阶段错标、边缘断网、补传重排、离线迟到、审批拥堵、文档版本冲突、检索误裁剪、标签漂移、权限错配、回滚失败。每类扰动至少执行 `30` 轮，并固定随机种子、模型版本、阈值版本，确保跨周结果可比较。实验输出不能只给均值，还要给分位数、失败样本、证据片段引用。

针对时延指标，推荐同时报告 `P50/P95/P99` 的调查闭环时长，并拆分为“信号采集、特征计算、证据检索、人工签核”四段。这样当 `P99` 抬升时，团队能快速判断瓶颈是在数据面、算法面还是审批面。针对质量指标，建议至少包含误警率、漏警率、补证率、重复偏差率，避免单指标优化掩盖系统性退化。

所有基准结果应标注 `measured`、`synthetic`、`anonymized_reported`，并在报告中明确 `independently_reproduced=false`。这一标注不是形式要求，而是帮助读者理解结论边界：哪些来自真实批次、哪些来自注入扰动、哪些来自脱敏历史样本。只有边界清晰，基准才能真正用于架构决策。

## 14) 运行手册与值班策略

建议把值班拆成“快速处置”和“深度诊断”两条并行通道。快速处置通道在 `15` 分钟内完成风险分级与动作选择，例如锁定高风险批次、暂停自动建议、通知 QA 预审；深度诊断通道在 `120` 分钟内完成根因归类、证据补齐和后续整改计划。两条通道共享同一批次主键和事件编号，避免信息分叉。

交接模板应固定五段：异常摘要、已执行动作、待确认假设、未完成风险、下一班次优先级。每段都要有明确责任人和完成时限。对于夜班，重点关注边缘缓存、阶段事件完整性与离线结果滞后；对于白班，重点关注模型漂移、阈值校准与审计证据归档。这样可以形成“夜间稳态、白天优化”的节奏分工。

当出现连续复发的同类偏差时，应自动升级为专项治理任务，不允许仅靠临时脚本修补。专项治理任务需包含影响面评估、临时控制、永久修复、回归验证四个阶段，并在周会关闭前给出量化结果。通过把运行经验结构化，值班手册才能持续进化而不是反复重置。

## 15) 风险清单与缓解优先级

第一优先级风险是“错误动作风险”：包括自动写回越权、审批链断裂、高风险批次误放行。第二优先级风险是“证据失真风险”：包括谱图污染未识别、阶段标签错配、离线结果错链。第三优先级风险是“运营退化风险”：包括补证积压、跨团队响应迟缓、变更窗口失控。每类风险都需要绑定阈值、自动动作、人工升级路径与复盘模板。

缓解优先级建议采用“影响度 × 发生概率 × 可检测性”三维评分。影响度关注患者与供应风险，发生概率基于历史偏差频次，可检测性评估现有监测是否足够提前预警。对于高影响且低可检测的风险，应优先投资传感器质量门禁与证据自动化；对于高发生但低影响风险，应优先通过流程标准化减少人工摩擦。

风险治理不应停留在登记表，还要进入发布门禁：若某项高风险指标连续超阈值，平台应自动冻结非必要变更。只有把风险评分与发布策略耦合，组织才能避免“问题已知但继续上线”的治理失效。该机制对受监管场景尤其关键，因为审计关注的不只是结果，还包括风险是否被持续管理。

## 16) 三年 TCO 明细（与第 5 节第 12 行一致）

### 16.1 成本分解表

基线假设：平台覆盖 `2,000 L` 反应器集群、年均 `1,920` 批次调查、`29` 条工艺线、`14` 个站点，按三年总成本核算。

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $11.520M | $9.120M | $7.680M | $6.240M | $34.560M (1.00x) |
| B | $12.864M | $22.080M | $8.640M | $13.440M | $57.024M (1.65x) |
| C | $9.600M | $11.040M | $28.320M | $22.320M | $71.280M (2.06x) |
| D | $8.640M | $6.720M | $24.960M | $100.512M | $140.832M (4.08x) |

### 16.2 相对 Route A 的财务差额

- Route B 较 Route A 增加 `$22.464M`。
- Route C 较 Route A 增加 `$36.720M`。
- Route D 较 Route A 增加 `$106.272M`。

## 17) 适配与不适配结论（Good fit vs Not for）

**Good fit**：需要在高并发批次窗口下同时满足工艺解释、证据可追溯、审计可回放与严格写回边界的生物制药组织。  
**Not for**：只追求短期报表可视化、缺乏验证门禁和责任链管理能力的团队。

```mermaid
flowchart TD
  StartNode[Need_Production_PAT_Governance] --> Q1Node{ISA88_Phase_Control_Required}
  Q1Node -->|Yes| Q2Node{ALCOA_Immutable_Evidence_Required}
  Q1Node -->|No| RouteCNode[Route_C_Limited_Pilot]
  Q2Node -->|Yes| Q3Node{Auto_Writeback_Prohibited}
  Q2Node -->|No| RouteBNode[Route_B_Kit_Centric]
  Q3Node -->|Yes| RouteANode[Route_A_Azure_Recommended]
  Q3Node -->|No| RouteDNode[Route_D_Anti_Pattern]
```

## 18) 五步落地指南

1. **定义数据契约**：冻结 Raman、`OPC UA`、`ISA-88`、`LIMS` 字段映射与批次主键语义。  
2. **建立只读边界**：将 `Foundry` 输出限定为解释和建议，禁止自动写回设定值。  
3. **固化证据链**：把 `ALCOA+` 哈希、审批动作、版本号写入不可变审计链。  
4. **打通实时闭环**：用 `Fabric RTI` 与 `Azure AI Search` 统一时序与文档证据检索。  
5. **持续节奏治理**：按 `7/30/90/180` 节奏复盘时延、误判、成本与审计指标。  

- [ ] Day-0: 校验 `Azure IoT Operations` 边缘采集与 `OPC UA` 安全策略已分层生效。
- [ ] Day-0: 验证 `ISA-88` 阶段窗口在 `2,000 L` 批次样本上对齐误差小于门限。
- [ ] Day-0: 验证 Raman `Hotelling T2` 与 `Q residual` 阈值已完成基线签核。
- [ ] Day-0: 检查 `ALCOA+` 批次哈希链、审批链、版本链可完整回放。
- [ ] Day-0: 确认所有 Agent 动作默认只读，`OPC UA` 写回通道处于阻断状态。
- [ ] Day-2: 复盘前两天 `P95` 调查时延、误警率、漏警率并更新阈值。
- [ ] Day-2: 抽样核验 `29` 条工艺线高风险批次的证据引用完整性。
- [ ] Day-2: 演练一次阶段漂移告警并验证人工双签核闭环时效。
- [ ] Day-2: 审核单位批次成本与复核时长是否达到预算区间。
- [ ] Day-2: 发布首轮周报并冻结下一次模型与策略变更窗口。

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false

