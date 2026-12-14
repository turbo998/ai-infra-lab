# 企业级多模态视觉智能体选型 FAQ（Foundry PTU + AKS vLLM 级联） （#626）

## 1. 场景定义与执行结论
本指南面向保险理赔、零售防损、制造质检等高监管行业的多模态视觉智能体平台建设。目标工作负载不是实验室样例，而是每天 `>= 1.2M` 页 `300 DPI` 高分辨率扫描文档与 `>= 45,000` 小时 `1080p` 运营视频的连续处理，要求平台在峰值窗口仍能维持视觉证据对齐、跨页推理一致性、以及业务动作可审计。
企业在该场景里经常遇到同一难题：若全部请求直接送入高成本前沿视觉模型，延迟与账单会同时失控；若只依赖轻量模型，复杂跨页和跨帧语义会退化。Route A 通过 `AKS` 上 `vLLM` 服务 `Phi-4-multimodal` 进行关键帧去重与分块预筛，再把复杂样本路由到 `PTU` 托底的 `GPT-4o`，并用 Serverless 处理突发溢出，从架构层实现成本、延迟、质量三者的稳定平衡。
执行建议是把“模型能力选型”升级为“分层治理选型”：模型只是其中一层，更关键的是视觉 Token 预算路由、PII 出境拦截、SLO 分窗告警、以及跨业务单元统一 FinOps 归因。对于需要持续规模化交付的组织，Route A 是唯一能在性能与合规双约束下稳定运行三年的路线。

## 2. 四路线总体拓扑
```mermaid
flowchart LR
    Ingest[300 DPI Scans and 1080p Video Streams] --> Dedup[Phi-4-multimodal Keyframe and Tile Dedup]
    Dedup --> Router[APIM Visual-Token Budget Router]
    Router --> VLLM[AKS vLLM Tier on NC H100]
    VLLM --> PTU[Microsoft Foundry PTU GPT-4o]
    PTU --> Burst[Foundry Serverless Burst Spillover]
    Burst --> Results[Grounding Decisions and Action Plans]
    Results --> Audit[PII Redaction and Audit Ledger]
    Audit --> SRE[SRE and FinOps Control Board]
```

Route A 把预处理、路由、推理与审计串成单条可证明链路，使平台团队可以用统一指标解释每一次成本上升与时延波动。
Route B 以跨云多模态 SaaS 快速启动，但跨边界数据路径和驻留要求会抬高审计复杂度。
Route C 通过单体大模型硬扛所有任务，短期实现简单，长期会在 GPU 利用率与发布灵活性上出现结构性瓶颈。
Route D 缺乏关键帧筛选与 token 上限控制，属于典型的高成本高风险反模式。

## 3. 路线拆解与权衡
### 3.1 Route A（推荐）：Azure 分层多模态视觉级联平面
Route A 在入口层先执行文档版面切片、视频关键帧去重、与 OCR 置信度分级，把能够由 `Phi-4-multimodal` 稳定覆盖的样本留在 `AKS` `vLLM` 主平面完成推理，再把需要长上下文和跨证据链综合判断的样本升级到 `PTU` 保障的 `GPT-4o`。这种“双层视觉推理”并不是简单负载均衡，而是把成本曲线与质量曲线同时纳入可控区间。
该路线还要求把 APIM 视觉 token 预算路由作为硬门禁：每个业务单元、每类任务、每条流程都要有明确预算与熔断动作。平台方在预算耗尽时可以自动降级到低分辨率或抽样模式，避免雪崩式超支。

### 3.2 Route B：跨云多模态 SaaS（Vertex AI Gemini）
Route B 以 `Vertex AI` `Gemini` 多模态服务提供快速可用能力，适合短周期验证或跨云组织已有合同绑定场景。其优势在于上手快、托管操作轻、模型迭代由供应商主导。
但在受监管企业中，跨云传输与跨租户观测会放大数据驻留和审计协调成本。随着视觉工作负载持续提升，组织往往需要额外构建复杂的脱敏代理与补偿控制，最终导致治理总成本高于预期。

### 3.3 Route C：自建专属 GPU 单体模型平面
Route C 把所有页面与帧统一送入单体超大视觉模型，并长期占用 `ND H100 v5` 级别专属集群。它在架构图上看似直观，但缺乏分层策略时会把轻任务和重任务混为一谈，导致高价值算力被低复杂度请求挤占。
单体路线还会增加发布变更风险：任何模型升级或权重修订都可能影响全部链路，回滚粒度粗，故障半径大。对于强调持续交付的企业，这种路线在 Day-2 运维阶段通常不可持续。

### 3.4 Route D（反模式）：原始高分辨率 token 洪泛
Route D 直接把 `30 fps` 视频帧和未筛选 `300 DPI` 页面投递到前沿 PAYGO 端点，不做关键帧过滤、不做分块预算、不做优先级治理。该模式短期可以得到“功能可跑”的表象，但会迅速触发成本失控与尾延迟抖动。
更严重的问题是，token 洪泛会放大误召回与错误 grounding 的连锁效应，让人工复核队列在业务高峰期堆积，最终拖垮 SLA 与客户体验。

## 4. 选型决策树
```mermaid
flowchart TD
    Start[Need multimodal claims and video grounding platform] --> A{Daily 300 DPI pages >= 1.2M?}
    A -->|Yes| B{Daily 1080p video hours >= 45000?}
    A -->|No| C{Only short pilot and no strict P95 target?}
    B -->|Yes| D{Need P95 <= 4.0s and zero cross-cloud PII egress?}
    B -->|No| E[Route C]
    C -->|Yes| F[Route C]
    C -->|No| G[Route B]
    D -->|Yes| H[Route A]
    D -->|No| E
```

当组织已经处于高规模视觉任务阶段时，应优先选择 Route A 并把预算路由、PII 出境拦截和 P95 延迟门禁写入发布规则。
如果仍处在低风险试点阶段，可暂时采用 Route C，但必须提前定义迁移阈值与退出窗口。
Route B 适合跨云协同策略已成熟且审计团队能接受跨边界证据链的企业。
Route D 不应进入生产或准生产环境。

## 5. 十二维能力矩阵
| 维度 | Route A（推荐） | Route B | Route C | Route D（反模式） |
|---|---|---|---|---|
| 1 视觉路由精细度 | `Phi-4-multimodal` 与 `GPT-4o` 分层处理让轻重任务各走最优推理路径 | 跨云托管可用但路由策略可控性受供应商接口约束 | 单体模型对所有任务一视同仁导致资源调度粗放 | 不做路由治理，所有请求直接洪泛到高成本端点 |
| 2 P95 延迟可控性 | `AKS` `vLLM` 热路径吸收大部分请求并压低尾延迟 | 网络跨云链路增加抖动与排队不确定性 | 单体模型队列竞争明显，峰值时尾延迟易恶化 | 无关键帧过滤导致延迟与重试同步放大 |
| 3 视觉 token 成本治理 | APIM 预算路由可按业务单元和任务类型精细限额 | PAYGO 账单透明但跨云出入流量与调用费叠加 | 长期高规格 GPU 常驻导致利用率波动成本高 | token 消耗缺乏上限策略，成本爆炸概率最高 |
| 4 复杂推理覆盖能力 | `PTU` 托底 `GPT-4o` 保证跨页跨帧复杂案件推理质量 | `Gemini` 能力强但跨边界治理链较重 | 单体模型能力强但缺乏分层导致成本效率不佳 | 质量受输入噪声与洪泛拥塞双重影响 |
| 5 PII 出境控制 | 零跨云出境策略可在平台侧持续审计和回放 | 跨云路径增加数据主权与法务协同压力 | 可本地化部署但治理体系复杂且更新慢 | 反模式常伴随不受控上传与共享中间件 |
| 6 发布门禁可执行性 | 预算、延迟、漂移、出境四类门禁可自动化统一执行 | 门禁依赖外部可观测链路，协同成本较高 | 门禁依赖集群脚本与人工巡检，稳定性一般 | 发布决策多凭经验，缺乏可证明门禁 |
| 7 扩展弹性 | `AKS` 与 `PTU` 协同支持稳态与突发分层扩展 | 弹性可用但受供应商区域容量与合同影响 | 集群扩容慢且对单体模型耦合度高 | 扩展常靠粗暴加并发，副作用显著 |
| 8 可观测一致性 | 统一链路让 token、延迟、质量指标可跨层对齐 | 多平台数据拼接导致指标口径维护困难 | 单栈可观测统一但缺少层级归因能力 | 缺乏结构化遥测，定位问题效率低 |
| 9 运维复杂度 | 分层架构初期设计复杂但长期运维稳定可控 | 供应商托管减轻底层运维但治理协作负担重 | 自建全栈需要长期 SRE 与 GPU 平台投入 | 表面简单但事故恢复和复盘成本极高 |
| 10 质量回归风险 | 分层回归可按路径灰度发布并快速回滚 | 跨云变更节奏不可控，回归协调窗口受限 | 单体升级影响面大，回归成本高 | 输入噪声与策略缺失造成隐性质量退化 |
| 11 合规审计证据 | 路由与推理决策均可形成可追溯证据链 | 跨边界证据抽取与保留时限治理复杂 | 证据在单平台可留存但运维流程繁重 | 审计证据碎片化，难以支撑监管复核 |
| 12 三年风险调整后总成本 | Route A 三年总成本$24.000M并维持最低 token 枯竭与 SLA 违约风险 | Route B 三年总成本$40.000M受跨云成本与治理摩擦抬高 | Route C 三年总成本$48.000M受单体 GPU 长驻与运维负担放大 | Route D 三年总成本$60.000M因 token 洪泛与 SLA 赔付显著恶化 |

## 6. 适用边界与反模式警戒
Route A 适用于同时追求规模、质量、合规和成本纪律的企业，特别是需要长期处理高分辨率文档与长时视频证据链的组织。只要业务要求明确的 `P95 <= 4.0s` 目标和严格数据主权约束，就应优先采用该路线。
Route B 更适合跨云治理已成熟、并愿意为跨边界审计投入额外流程成本的团队。若审计与法务资源不足，后续治理负担会快速放大。
Route C 可作为阶段性过渡方案，用于快速承接现有 GPU 资产，但必须设定清晰的退出条件，避免长期被单体架构锁死。
Route D 不具备生产可持续性，应被列为必须淘汰的技术债模式。
为了提高组织执行稳定性，建议在方案评审中同步引入“业务承诺评分、平台承载评分、审计可证评分”三重门槛，只有三项同时达标才进入规模化推广。该机制能避免单一团队偏好主导决策，并显著降低上线后返工。

## 7. 五步落地路线与组织分工
第一步，完成视觉任务分层画像，明确哪些场景由 `Phi-4-multimodal` 直接处理，哪些场景必须进入 `GPT-4o` 深度推理。第二步，建立 APIM token 预算路由并把预算超限动作标准化。第三步，落地 `AKS` `vLLM` 主平面与 `PTU` 稳态容量，并定义 Serverless 溢出阈值。第四步，建设多窗口 SLO 与质量漂移联动告警。第五步，按周执行 FinOps 与质量联合复盘。
组织分工建议采用“双轨制”：平台团队负责运行时与容量治理，业务算法团队负责抽样标注与质量阈值维护，审计与安全团队负责 PII 出境控制与证据链抽检。只有三方在统一指标体系下协同，分层架构的收益才能持续兑现。

## 8. 架构师问答（Q1-A6）
**Q1：为什么多模态视觉平台不能直接全量依赖前沿模型端点？**
**A1：在 `>= 1.2M` 文档页和 `>= 45,000` 视频小时规模下，全量重模型推理会放大 token 成本与排队时延，导致预算和 SLA 同时失控。分层级联能把复杂样本留给高能力模型，把大多数标准样本留在高性价比路径处理。**

**Q2：`Phi-4-multimodal` 与 `GPT-4o` 的分工应如何定义？**
**A2：建议把关键帧去重、版面块分类、OCR 置信度筛选等高频前处理放在 `Phi-4-multimodal`；把跨页关联、跨帧语义冲突判定、复杂理赔解释等任务交给 `GPT-4o`。这种分工可在保证质量的同时降低 `PTU` 压力。**

**Q3：Route B 使用 `Vertex AI` `Gemini` 时最大的隐藏成本是什么？**
**A3：隐藏成本通常不是单次调用价，而是跨云数据治理、证据抽取、审计联动、法务评估带来的持续协同开销。随着规模提升，这些成本会从边缘问题变成核心瓶颈。**

**Q4：Route C 为何在三年周期内总成本仍然偏高？**
**A4：单体 GPU 架构会让轻任务和重任务争抢同一资源池，导致常驻算力冗余、升级窗口复杂、回滚粒度粗。长期看，平台与运维成本会显著高于分层路由模型。**

**Q5：如何证明视觉 token 预算门禁是真正可执行的？**
**A5：应在每个业务单元记录 token 配额、路由命中、溢出比率、降级动作与恢复时间，并把这些数据接入统一告警。若任一维度越过阈值，应自动阻断高风险发布并触发回归审查。**

**Q6：如何向管理层解释四路线三年 TCO 差异？**
**A6：Route A 三年总成本为 $24.000M (1.00x)，Route B 为 $40.000M (1.67x)，Route C 为 $48.000M (2.00x)，Route D 为 $60.000M (2.50x)。Route A 相比 Route B 节省 $16.000M / 40.0%，相比 Route C 节省 $24.000M / 50.0%，相比 Route D 节省 $36.000M / 60.0%，且更容易稳定满足视觉任务的延迟与质量目标。**

## 9. 确定性多模态级联门禁脚本
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class VisionShard:
    shard_id: str
    dpi: int
    frames: int
    phi4_tokens: int
    gpt4o_tokens: int
    p95_latency_ms: int
    pii_egress_blocked: bool


def cascade_hit_rate(shards: List[VisionShard]) -> float:
    if not shards:
        return 0.0
    phi4_only = [s for s in shards if s.gpt4o_tokens == 0]
    return round(len(phi4_only) / len(shards), 4)


def token_budget_guard(shards: List[VisionShard], limits: Dict[str, int]) -> Dict[str, float]:
    total_phi4 = sum(s.phi4_tokens for s in shards)
    total_gpt4o = sum(s.gpt4o_tokens for s in shards)
    total = max(total_phi4 + total_gpt4o, 1)
    gpt4o_ratio = round(total_gpt4o / total, 4)
    p95_latency = sorted(s.p95_latency_ms for s in shards)[int(max(len(shards) - 1, 0) * 0.95)]
    return {
        "gpt4o_ratio": gpt4o_ratio,
        "p95_latency_ms": p95_latency,
        "phi4_budget_ok": total_phi4 <= limits["phi4_tokens"],
        "gpt4o_budget_ok": total_gpt4o <= limits["gpt4o_tokens"],
    }


def release_gate(shards: List[VisionShard], limits: Dict[str, int]) -> Dict[str, object]:
    guard = token_budget_guard(shards, limits)
    hit = cascade_hit_rate(shards)
    pii_ok = all(s.pii_egress_blocked for s in shards)
    blocked = (
        (not guard["phi4_budget_ok"])
        or (not guard["gpt4o_budget_ok"])
        or guard["p95_latency_ms"] > 4000
        or guard["gpt4o_ratio"] > 0.38
        or hit < 0.55
        or (not pii_ok)
    )
    return {
        "cascade_hit_rate": hit,
        "gpt4o_ratio": guard["gpt4o_ratio"],
        "p95_latency_ms": guard["p95_latency_ms"],
        "phi4_budget_ok": guard["phi4_budget_ok"],
        "gpt4o_budget_ok": guard["gpt4o_budget_ok"],
        "pii_egress_blocked": pii_ok,
        "release_blocked": blocked,
    }


def _self_test() -> None:
    healthy = [
        VisionShard("a1", 300, 240, 18000, 3200, 3320, True),
        VisionShard("a2", 300, 180, 16000, 0, 3410, True),
        VisionShard("a3", 300, 360, 22000, 0, 2980, True),
        VisionShard("a4", 300, 420, 25000, 0, 3090, True),
    ]
    ok = release_gate(healthy, {"phi4_tokens": 120000, "gpt4o_tokens": 20000})
    assert ok["release_blocked"] is False
    assert ok["p95_latency_ms"] <= 4000

    risky = healthy + [VisionShard("r1", 300, 900, 60000, 42000, 4620, False)]
    bad = release_gate(risky, {"phi4_tokens": 120000, "gpt4o_tokens": 20000})
    assert bad["release_blocked"] is True
    assert bad["gpt4o_budget_ok"] is False
    assert bad["pii_egress_blocked"] is False


if __name__ == "__main__":
    _self_test()
    print("MULTIMODAL_VLM_CASCADE_PTU_VLLM_GATE_PASS")

```

## 10. 无密钥 Bicep 参考实现
```bicep
param namePrefix string = 'mm626'
param location string = resourceGroup().location
param aksClusterName string = 'prod-vision-aks'
param foundryAccountName string = 'prod-foundry-account'

var suffix = toLower(uniqueString(resourceGroup().id, namePrefix))
var storageName = 'st${substring(suffix, 0, 13)}'
var keyVaultSecretsUserRoleId = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4633458b-17de-408a-b874-0445c86b69e6')

resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: '${namePrefix}-law'
  location: location
  properties: {
    retentionInDays: 30
    features: {
      searchVersion: 1
    }
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: '${namePrefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: logAnalytics.id
    IngestionMode: 'LogAnalytics'
  }
}

resource uai 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: '${namePrefix}-uai'
  location: location
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: '${namePrefix}-kv'
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      name: 'standard'
      family: 'A'
    }
    accessPolicies: []
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    enabledForTemplateDeployment: false
    enabledForDiskEncryption: false
    enabledForDeployment: false
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    supportsHttpsTrafficOnly: true
    publicNetworkAccess: 'Disabled'
    accessTier: 'Hot'
  }
}

resource aksCluster 'Microsoft.ContainerService/managedClusters@2024-02-01' existing = {
  name: aksClusterName
}

resource foundryAccount 'Microsoft.CognitiveServices/accounts@2023-05-01' existing = {
  name: foundryAccountName
}

resource kvRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  scope: keyVault
  name: guid(keyVault.id, uai.id, 'kv-secrets-user')
  properties: {
    roleDefinitionId: keyVaultSecretsUserRoleId
    principalId: uai.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output appInsightsConnectionString string = appInsights.properties.ConnectionString
output sampleAppSetting array = [
  {
    name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
    value: appInsights.properties.ConnectionString
  }
]
output aksResourceId string = aksCluster.id
output foundryResourceId string = foundryAccount.id

```

## 11. KQL 关联查询
```kql
let vision = MultimodalInferenceTelemetry
| where TimeGenerated > ago(24h)
| summarize
    phi4_tokens = sum(Phi4Tokens),
    gpt4o_tokens = sum(Gpt4oTokens),
    p95_grounding_ms = percentile(GroundingLatencyMs, 95),
    pages = sum(ScannedPages),
    video_hours = sum(VideoHours)
  by bin(TimeGenerated, 30m), BusinessUnit;
let spillover = FoundryPtuSpilloverTelemetry
| where TimeGenerated > ago(24h)
| summarize ptu_calls = sum(PtuCalls), serverless_calls = sum(ServerlessCalls) by bin(TimeGenerated, 30m), BusinessUnit;
let quality = VisualGroundingQuality
| where TimeGenerated > ago(24h)
| summarize cascade_hit_rate = avg(Phi4CascadeHitRate), wrong_frame_rate = avg(WrongFrameRate) by bin(TimeGenerated, 30m), BusinessUnit;
vision
| join kind=inner spillover on TimeGenerated, BusinessUnit
| join kind=inner quality on TimeGenerated, BusinessUnit
| extend total_calls = ptu_calls + serverless_calls
| extend spillover_ratio = iff(total_calls == 0, 0.0, todouble(serverless_calls) / todouble(total_calls))
| project TimeGenerated, BusinessUnit, pages, video_hours, phi4_tokens, gpt4o_tokens, p95_grounding_ms, cascade_hit_rate, spillover_ratio, wrong_frame_rate
| summarize
    p95_of_p95_grounding_ms = percentile(p95_grounding_ms, 95),
    avg_spillover_ratio = avg(spillover_ratio),
    avg_cascade_hit_rate = avg(cascade_hit_rate),
    total_pages = sum(pages),
    total_video_hours = sum(video_hours)
  by BusinessUnit
| order by p95_of_p95_grounding_ms desc

```

## 12. 平台工程操作模型与例行节奏
```mermaid
flowchart LR
    Intake[Workload Profiling] --> Tiering[Phi-4-multimodal Cascade Tiering]
    Tiering --> Budget[PTU and Serverless Budget Guard]
    Budget --> Observe[Latency and Grounding SLO Analytics]
    Observe --> Govern[PII and Compliance Governance]
    Govern --> Improve[Weekly FinOps and Model Tuning Loop]
```

平台应建立“日巡检、周复盘、月审计”三级节奏，把 token 消耗、级联命中率、P95 延迟、PII 出境拦截、以及人工复核负载统一纳入同一看板。该做法能让管理层在同一视图下理解质量与成本变化，而不是在分散系统中被动追踪。
建议在每次模型升级前执行双轨验证：一条轨道验证视觉质量和业务可解释性，另一条轨道验证预算与延迟边界。只有双轨都通过时才允许扩大流量，避免“质量提升却成本失控”或“成本下降却质量退化”的单维优化。

## 13. 合规、审计与取证链设计
多模态场景的合规挑战不仅是文本脱敏，而是图像与视频中的隐性敏感信息治理。建议将“输入脱敏、处理中间件脱敏、输出证据脱敏”设计为连续流程，避免在单点做一次性处理后失去后续控制。
审计链设计应确保每次路由决策都可追溯到规则版本、预算策略、模型版本和人工审批记录。这样在监管复核或客户争议场景下，企业能够明确说明某条结论是如何形成，并证明没有跨边界泄露受限数据。
建议建立“证据完整性评分”，覆盖可追溯性、一致性、可重放性和最小披露四项指标。评分长期偏低时，应优先修复审计链而不是盲目扩容模型资源，因为缺失证据会在监管窗口放大业务风险。
此外建议把合规策略与业务优先级联动：高敏业务默认走最严格出境控制与全量审计，低敏业务可采用抽样审计，从而在不牺牲核心安全性的前提下保持平台效率。

## 14. 性能、可用性与韧性指标框架
建议把指标体系拆分为五层：输入层（页面数、视频小时、分辨率分布）、路由层（级联命中率、溢出比率）、推理层（P50/P95/P99 延迟）、质量层（grounding 准确率、误召回率）、治理层（预算偏差率、审计覆盖率）。五层指标必须共享统一时间窗口和统一业务标签，才能支持跨层归因。
对于韧性工程，建议设置“容量冲击演练日”，模拟高峰流量、模型降级、区域故障与审计抽检并发出现的复合场景，验证系统在混合压力下是否仍能满足核心 SLA。只有复合演练通过，平台才具备真实生产可信度。
在告警策略上，推荐采用多窗口 burn-rate 设计：5 分钟窗口捕捉突发异常，1 小时窗口识别持续退化，24 小时窗口判断系统性偏移。多窗口结合可减少误报并提高恢复动作精度。

## 15. 实施里程碑与迁移节奏
建议按照 `0-30` 天、`31-90` 天、`91-180` 天推进。第一阶段完成数据画像、级联规则与预算策略；第二阶段完成核心业务单元迁移与审计闭环；第三阶段完成跨区域扩展、成本优化和韧性演练常态化。
每个阶段都应绑定明确退出条件，包括延迟阈值、质量阈值、预算阈值、以及合规证据阈值。任一关键阈值未达标时，禁止继续扩大覆盖范围。
迁移过程中建议采用“影子运行 + 双读比对”方式，把新旧路线并行一段时间，确保业务结论一致后再切流。该策略可以显著降低大规模切换带来的回滚风险。
此外建议为一线运营团队提供结构化的异常处置词典，覆盖常见视觉噪声、帧错位、OCR 偏差、预算突增和延迟抖动等场景，帮助值班团队在压力窗口保持一致决策质量。

## 16. 三年风险调整后 TCO 与 ROI
### 16.1 三年期风险调整后 TCO 台账（美元）
| Route | Multimodal GPU & PTU Serving | Keyframe & Tile Pre-Filter Pipeline | Platform & FinOps Governance Ops | Token Exhaustion & SLA Breach Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $10.200M | $3.800M | $5.400M | $4.600M | **$24.000M (1.00x)** |
| Route B (Vertex AI Gemini Cross-Cloud) | $18.500M | $3.100M | $6.800M | $11.600M | **$40.000M (1.67x)** |
| Route C (Dedicated ND H100 Monolith) | $24.400M | $2.600M | $12.200M | $8.800M | **$48.000M (2.00x)** |
| Route D (Raw High-Res Token Flooding Anti-Pattern) | $28.600M | $1.200M | $6.200M | $24.000M | **$60.000M (2.50x)** |

### 16.2 节省额、触发阈值与落地建议
Route A 通过 `Phi-4-multimodal` 在前置级联中吸收高频视觉任务，并用 `PTU` 稳态容量承载 `GPT-4o` 复杂推理，形成质量与成本兼顾的生产基线。相较 Route B，Route A 节省 `$16.000M / 40.0%`；相较 Route C，节省 `$24.000M / 50.0%`；相较 Route D，节省 `$36.000M / 60.0%`。
当生产规模达到 `>= 1.2M` 高分辨率页面/日、`>= 45,000` 视频小时/日，并承诺 `P95 <= 4.0s` 视觉 grounding 目标时，应把级联命中率、token 预算偏差、PTU 溢出比率与跨云 PII 出境审计写入硬门禁。达到该阈值后，分层路线的 ROI 会显著高于单体模型或 token 洪泛模式。

## 17. 适配场景与不适配场景
适配场景包括：高规模视觉任务、严格数据主权要求、明确延迟目标、并且需要长期成本可预测性的企业。尤其适合需要同时服务理赔审核、门店巡检、制造质检等多业务线的集团型组织。
不适配场景包括：一次性演示性质项目、无持续治理团队支撑的临时实验、以及拒绝执行预算门禁与审计回放机制的团队。此类场景即使短期可跑，也难以在生产期保持稳定。
建议在组织层建立“模型路线评审委员会”，由平台、业务、风控和财务共同审查季度指标，防止单一角色以局部目标牺牲整体韧性。通过制度化协同，平台能够在持续增长中维持技术与经营双重可控。

## 18. 五步执行清单
第一步，完成多模态任务分层和数据敏感度标注，形成统一路由规则。第二步，建立 `AKS` `vLLM` 主平面并验证 `Phi-4-multimodal` 命中率。第三步，配置 `PTU` 容量与 Serverless 溢出阈值，联动 APIM token 预算策略。
第四步，落地全链路可观测与审计回放，确保每条推理结论都可追溯。第五步，按周执行 SLO 与 FinOps 联合复盘，持续优化级联策略、成本结构和跨团队协作机制。
为了避免执行过程中出现策略漂移，建议把每次规则变更写入版本化台账，记录变更动机、影响评估、回滚方案与验证结果。版本化治理能够让跨区域团队在长期演进中保持一致语义，避免“同名策略不同实现”导致的隐性风险。
