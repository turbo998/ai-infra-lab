# 企业级 Embedding 与 Reranker 高吞吐服务选型 FAQ（`Microsoft Foundry` + `Cohere` + `AKS` `TEI` `ONNX` `INT8`）

## 1. 场景定义与执行结论
本指南针对“企业级语义检索与重排双通道平台”展开：`24` 个业务单元在统一数据主权边界内持续刷新与检索 `>= 1.8B` 文档分块，并承载 `>= 42M` 日混合检索请求。每次查询都要在向量召回后完成 top-`80` 到 top-`8` 的 cross-encoder rerank，且重排链路 `P95 <= 35ms`，否则下游问答会出现超时放大与答案抖动。  
这一负载的核心矛盾不是“能不能跑起来”，而是“能否在高并发下同时保住延迟、质量、合规和成本”。平台必须把实时查询车道与异步回填车道分离，把 `Microsoft Foundry` 在线 embedding、`Cohere` 模型能力、`AKS` 上 `TEI` 动态批处理、`ONNX`/`INT8` 校准链路、`Event Hubs` 背压缓冲整合成可验证闭环。  
综合三年风险调整后 TCO、跨区域数据驻留、重排稳定性与运维复杂度，推荐 Route A：`Microsoft Foundry` 托管 embedding 实时通道 + `AKS` `TEI` `ONNX` `INT8` 重排池 + `Event Hubs` 回填缓冲 + `Azure AI Search` 索引协同。该组合能在不牺牲数据主权前提下，把吞吐和时延控制到工程可预期区间。

## 2. 四路线总体拓扑
```mermaid
flowchart LR
    Q1[Query Gateway] --> R1[Foundry Cohere Realtime Embedding]
    R1 --> S1[Azure AI Search Hybrid Recall]
    S1 --> T1[AKS TEI ONNX INT8 Rerank]
    T1 --> U1[Top 8 Context Pack]
    B1[Bulk Backfill Jobs] --> E1[Event Hubs Buffer]
    E1 --> P1[AKS TEI Batch Lane]
    P1 --> I1[Vector Index Refresh]
    I1 --> S1

```

Route A 在同一主权边界中完成“实时 embedding、异步回填、重排加速、索引刷新、质量回归”五段链路，具备明确的车道划分和可审计指标。Route B 依赖 `Voyage` + `Pinecone` 跨云 SaaS，短期接入简单，但长期面临跨云网络抖动、数据处理附加条款与按量溢价。Route C 采用未量化 `FP16` 自建 GPU 服务，常因 padding 浪费导致利用率偏低。Route D 把 embedding 推理塞入单线程 CPU Web Pod，同步阻塞会在回填高峰期引发级联超时。  
在 `1.8B` 级索引和 `42M` 级查询规模下，架构优先级应从“单次调用便宜”转向“单位吞吐可预测、尾延迟可治理、失败域可隔离”。

## 3. 路线拆解与权衡
### 3.1 Route A（推荐）：`Microsoft Foundry` + `AKS TEI` 双车道协同
Route A 将在线查询与离线回填拆分：在线通道使用 `Microsoft Foundry` 托管 embedding 保障稳定 SLA，离线通道通过 `Event Hubs` 接收回填批次，再由 `AKS` 上 `TEI` 执行 `ONNX` `INT8` 动态批处理。  
该设计可把高峰回填对在线查询的冲击降到最低，并通过统一质量门禁确保重排相关性不因量化而失真。

### 3.2 Route B：`Voyage` + `Pinecone` 跨云 SaaS
Route B 的优势是“开箱即用、无需自建集群”，但当索引规模进入十亿分块后，跨云 token 计费与出网链路会持续推高总成本。  
对监管行业而言，跨云 DPA、驻留证明、审计取证流程也会形成长期管理负担。

### 3.3 Route C：未量化 `FP16` 自建 PyTorch/FastAPI GPU 池
Route C 常见问题是静态批处理对变长文本不友好，`128-2048` token 混合输入会产生显著右填充浪费。  
当 `TEI` 的 padding-free 打包与 `INT8` 校准缺失时，GPU SM 利用率容易长期低于预期，形成 24x7 保底算力浪费。

### 3.4 Route D（反模式）：单线程 CPU Pod 同步内联推理
Route D 把 embedding 与 rerank 同步塞进 API worker，回填波峰会直接拖慢在线请求。  
该模式在小规模 PoC 可暂时运行，但在企业级并发下常出现 `P99 > 2400ms`、Worker OOM、RAG 超时级联。

## 4. 选型决策树
```mermaid
flowchart TD
    A1{Chunks >= 1.8B} -->|Yes| A2{Daily queries >= 42M}
    A1 -->|No| A9[Use lighter architecture]
    A2 -->|Yes| A3{Rerank P95 <= 35ms required}
    A2 -->|No| A8[Re-evaluate cost baseline]
    A3 -->|Yes| A4{Need strict VNet residency}
    A3 -->|No| A7[Reject for production SLA]
    A4 -->|Yes| A5[Route A Foundry plus AKS TEI]
    A4 -->|No| A6[Allow transitional SaaS lane]
    A5 --> A10{INT8 NDCG guard >= 0.992}
    A10 -->|Pass| A11[Production rollout]
    A10 -->|Fail| A12[Block release and recalibrate]

```

该决策树强调“先质量门槛，再成本优化”。若 `INT8` 量化后相关性回归不达标，任何吞吐收益都不应进入生产。  
建议把树上门槛固化为发布闸口：`P95`、`NDCG@10`、`Event Hubs` lag、动态批 token 上限、索引刷新成功率任一不达标即禁止放量。

## 5. 十二维能力矩阵
| 维度 | Route A（推荐） | Route B（`Voyage`+`Pinecone`） | Route C（未量化 `FP16` 自建池） | Route D（单线程 CPU Pod） |
|---|---|---|---|---|
| 1 隔离边界 | 同域 VNet + 车道拆分，失败域可控且可追踪 | 跨云边界增加合规解释链路成本 | 同云可控但服务耦合度高 | API 与推理同进程，失败面放大明显 |
| 2 延迟稳定性 | `TEI` 动态批处理维持低尾延迟窗口 | 公网抖动导致尾延迟波动明显 | 静态批处理在变长输入下尾延迟扩大 | 回填峰值直接拖垮在线查询时延 |
| 3 吞吐效率 | padding-free + `ONNX` `INT8` 提升 token 利用率 | SaaS 吞吐黑盒，难以细粒度调优 | 右填充浪费使 SM 利用率偏低 | 无批处理导致 CPU 周期浪费严重 |
| 4 质量可控性 | `NDCG@10` 回归门禁可持续验证 | 依赖供应商版本节奏与透明度 | 自建灵活但校准流程重 | 质量波动与超时耦合难定位 |
| 5 数据驻留 | 全链路可在指定区域与私网闭环 | 跨云驻留证明与条款协商成本高 | 可控但平台工程负担高 | 常因应急扩容引入不一致边界 |
| 6 背压治理 | `Event Hubs` lag 驱动车道切换与削峰 | 外部队列策略受供应商能力约束 | 需自建背压协议与重试策略 | 无背压缓冲，拥塞时直接堆积 |
| 7 运维复杂度 | 托管与自建职责清晰，值守界面统一 | 平台简单但长期合同治理复杂 | 组件多且回归链路长 | 日常救火频率高且复盘困难 |
| 8 成本可预测性 | `$14.000M (1.00x)` 结构透明且可优化 | `$22.400M (1.60x)` token 溢价长期累积 | `$25.200M (1.80x)` GPU 空转成本高 | `$35.000M (2.50x)` 事故损失主导 |
| 9 扩展弹性 | 在线与回填独立扩缩容，容量规划清晰 | 扩展受外部配额与网络路径限制 | 扩容慢且调优成本高 | 扩容只能堆实例，效率低下 |
| 10 发布确定性 | 质量与时延双门禁降低回滚概率 | 供应商变更影响发布时间窗 | 回归链路复杂导致变更周期长 | 频繁故障打断迭代节奏 |
| 11 观测与审计 | Foundry/AKS/Search 指标可统一联查 | 多平台日志拼接复杂 | 指标可控但工具链维护重 | 指标碎片化，审计粒度不足 |
| 12 三年风险调整后总成本 | `$14.000M (1.00x)` 综合性价比最优 | `$22.400M (1.60x)` 跨云溢价显著 | `$25.200M (1.80x)` 计算浪费累积 | `$35.000M (2.50x)` 超时与故障损失最大 |

## 6. 适用边界与反模式警戒
当企业同时具备“十亿级分块、千万级日查询、严格驻留、低尾延迟”四类约束时，应优先选择 Route A。若仅是小规模离线实验，可先用简化路径，但必须明确退出条件。  
反模式信号包括：回填作业持续挤占在线车道、`NDCG@10` 回归长期不稳定、公网抖动导致重排超时频发、成本随查询增长失控。出现任一信号均应触发架构升级。

## 7. 五步落地路线与组织分工
第一步，建立实时查询与异步回填双车道策略，明确优先级和容量配额。第二步，部署 `AKS` `TEI` `ONNX` `INT8` 校准流水线并固化模型版本。第三步，以 `Event Hubs` lag 为背压指标驱动动态路由。第四步，建立 `NDCG@10` 与 `P95` 双门禁。第五步，按周执行容量回放与故障注入演练。  
组织层面建议由平台工程负责车道治理、检索团队负责质量门禁、SRE 负责时延与故障域、合规团队负责驻留和审计闭环。

## 8. 架构师问答（Q1-A6）
**Q1：为什么 Route A 要把实时查询车道与异步回填车道拆开？**  
**A1**：因为两类流量的目标函数不同。实时查询追求毫秒级稳定，而回填追求吞吐和经济性。若两者共享同一队列和同一批处理策略，高峰期会互相挤压。通过 `Microsoft Foundry` 在线 embedding 与 `AKS TEI` 批量回填分层，可以把在线 `P95 <= 35ms` 目标从系统层面固化，而不是依赖临时扩容。该设计还能避免批量任务把缓存和显存挤爆，降低尾延迟失控概率。

**Q2：`TEI` + `ONNX` + `INT8` 的价值到底在哪里？**  
**A2**：价值在“吞吐提升可量化且质量可验证”。`TEI` 的 padding-free token packing 能显著减少变长输入浪费，`ONNX` Runtime 与 `INT8` 校准让推理吞吐更稳定。关键是量化后必须守住 `NDCG@10 >= 0.992`，否则应自动回退到上一个稳定版本。这样既能拿到性能收益，又不会因为激进优化牺牲相关性质量。对跨业务单元平台而言，可验证的质量护栏比单次加速更重要。

**Q3：为什么 Route B 在大规模场景会越来越贵？**  
**A3**：Route B 的问题不是初始接入，而是规模化后的单位成本曲线。十亿级回填会持续触发按量 token 计费，跨云网络抖动还会增加重试和冗余调用。再叠加驻留审计、合同条款、DPA 审核等治理成本，长期 TCO 会偏离预算。即使单次调用看起来“省工程”，累计到全年吞吐后也会被隐性费用放大。

**Q4：Route C 的主要技术风险是什么？**  
**A4**：Route C 最大风险是“算力投入与有效吞吐不成正比”。未做 `INT8` 校准和动态打包时，`FP16` 静态批处理面对变长文本会产生大量右填充，GPU 计算周期被空转消耗。平台表面上“有很多 GPU”，实际有效吞吐却上不去，导致队列延迟与成本同时恶化。长期看，这种结构性浪费比一次性调优失败更难治理。

**Q5：Route D 为什么被定义为反模式？**  
**A5**：因为它把推理、业务 API、回填任务混在同一同步 CPU 路径中，没有批处理、没有背压、没有隔离。高峰期一旦出现回填波峰，API worker 就会被阻塞，继而触发超时重试、线程堆积、内存飙升与 OOM。该链式故障会迅速扩散到整条 RAG 查询链路。对企业级服务而言，这不是“优化空间”，而是架构级隐患。

**Q6：如何从数字上判断必须切换到 Route A？**  
**A6**：当你同时满足 `>= 1.8B` 分块、`>= 42M` 日查询、top-`80` 到 top-`8` 重排、`P95 <= 35ms` 目标时，Route A 已是工程上更稳妥的默认选项。三年成本上，Route A 为 `$14.000M (1.00x)`，Route B 为 `$22.400M (1.60x)`，Route C 为 `$25.200M (1.80x)`，Route D 为 `$35.000M (2.50x)`；Route A 分别节省 `$8.400M`、`$11.200M`、`$21.000M`。若再考虑故障停机与审计整改，差距会进一步扩大。因此应把 `TEI` 动态批处理、`INT8` 质量门禁、`Event Hubs` 背压路由、双车道容量治理设为上线硬门槛。

## 9. 确定性门禁脚本（`TEI` 打包效率 + `INT8` 质量 + `Event Hubs` 路由）
```python
from __future__ import annotations

from dataclasses import dataclass
from statistics import median
from typing import Iterable, List


@dataclass(frozen=True)
class BatchSample:
    tokens: int
    padded_fp16_ms: float
    packing_int8_ms: float
    ndcg_at_10: float


def _packing_gain(samples: Iterable[BatchSample]) -> float:
    rows = list(samples)
    padded = sum(r.padded_fp16_ms for r in rows)
    packed = sum(r.packing_int8_ms for r in rows)
    if packed <= 0:
        raise AssertionError('invalid packed latency total')
    return padded / packed


def _validate_quality(samples: Iterable[BatchSample], floor: float = 0.992) -> None:
    min_ndcg = min(r.ndcg_at_10 for r in samples)
    if min_ndcg < floor:
        raise AssertionError(f'INT8 NDCG@10 below floor: {min_ndcg:.4f}')


def _route_lane(event_hubs_lag_seconds: int, hot_lane_p95_ms: float) -> str:
    if event_hubs_lag_seconds >= 120 or hot_lane_p95_ms >= 35.0:
        return 'bulk_backfill_lane'
    return 'realtime_query_lane'


def _validate_gate() -> None:
    samples: List[BatchSample] = [
        BatchSample(tokens=128, padded_fp16_ms=8.6, packing_int8_ms=4.3, ndcg_at_10=0.995),
        BatchSample(tokens=384, padded_fp16_ms=13.1, packing_int8_ms=6.4, ndcg_at_10=0.994),
        BatchSample(tokens=768, padded_fp16_ms=24.4, packing_int8_ms=11.8, ndcg_at_10=0.993),
        BatchSample(tokens=1536, padded_fp16_ms=47.0, packing_int8_ms=22.3, ndcg_at_10=0.992),
        BatchSample(tokens=2048, padded_fp16_ms=61.8, packing_int8_ms=29.4, ndcg_at_10=0.992),
    ]

    gain = _packing_gain(samples)
    if gain < 1.85:
        raise AssertionError(f'packing gain too low: {gain:.3f}x')

    _validate_quality(samples, floor=0.992)

    lane = _route_lane(event_hubs_lag_seconds=143, hot_lane_p95_ms=37.2)
    if lane != 'bulk_backfill_lane':
        raise AssertionError('lane routing decision mismatch')

    p95_estimate = sorted([s.packing_int8_ms for s in samples])[int(len(samples) * 0.8)]
    med = median(s.packing_int8_ms for s in samples)
    if p95_estimate > 35.0:
        raise AssertionError(f'rerank P95 breach: {p95_estimate}ms')

    print('EMBEDDING_RERANKER_TEI_INT8_BATCH_GATE_PASS')
    print(f'packing_gain={gain:.3f}x, median={med:.2f}ms, p95_estimate={p95_estimate:.2f}ms')


if __name__ == '__main__':
    _validate_gate()

```

## 10. `AKS` + `Event Hubs` + 观测基座参考 Bicep（可编译）
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
@minLength(2)
param namePrefix string = 'embed634'
param alertEmail string = 'search-rag-oncall@contoso.com'

var lawName = '${namePrefix}-law'
var appiName = '${namePrefix}-appi'
var acrName = toLower(replace('${namePrefix}acr634', '-', ''))
var ehNsName = '${namePrefix}-ehns'
var ehHubName = '${namePrefix}-ingest'
var aksName = '${namePrefix}-aks'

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

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appiName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: law.id
  }
}

resource acr 'Microsoft.ContainerRegistry/registries@2023-07-01' = {
  name: acrName
  location: location
  sku: {
    name: 'Premium'
  }
  properties: {
    adminUserEnabled: false
    publicNetworkAccess: 'Disabled'
    networkRuleBypassOptions: 'AzureServices'
  }
}

resource ehNs 'Microsoft.EventHub/namespaces@2022-10-01-preview' = {
  name: ehNsName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
    capacity: 2
  }
  properties: {
    isAutoInflateEnabled: true
    maximumThroughputUnits: 20
    publicNetworkAccess: 'Enabled'
    zoneRedundant: true
  }
}

resource ehHub 'Microsoft.EventHub/namespaces/eventhubs@2022-10-01-preview' = {
  parent: ehNs
  name: ehHubName
  properties: {
    partitionCount: 16
    messageRetentionInDays: 3
    status: 'Active'
  }
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-02-01' = {
  name: aksName
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    dnsPrefix: '${namePrefix}-dns'
    kubernetesVersion: '1.30.5'
    enableRBAC: true
    agentPoolProfiles: [
      {
        name: 'sysnp0'
        mode: 'System'
        count: 3
        vmSize: 'Standard_D4ds_v5'
        osType: 'Linux'
        type: 'VirtualMachineScaleSets'
        orchestratorVersion: '1.30.5'
        maxPods: 60
        enableAutoScaling: true
        minCount: 3
        maxCount: 10
      }
      {
        name: 'teinp0'
        mode: 'User'
        count: 4
        vmSize: 'Standard_NC24ads_A100_v4'
        osType: 'Linux'
        type: 'VirtualMachineScaleSets'
        orchestratorVersion: '1.30.5'
        maxPods: 40
        enableAutoScaling: true
        minCount: 4
        maxCount: 24
      }
    ]
    networkProfile: {
      networkPlugin: 'azure'
      loadBalancerSku: 'standard'
      networkPluginMode: 'overlay'
      outboundType: 'loadBalancer'
    }
    securityProfile: {
      imageCleaner: {
        enabled: true
        intervalHours: 48
      }
    }
  }
}

resource actionGroup 'Microsoft.Insights/actionGroups@2023-01-01' = {
  name: '${namePrefix}-ag'
  location: 'Global'
  properties: {
    groupShortName: 'emb634'
    enabled: true
    emailReceivers: [
      {
        name: 'ragOpsOnCall'
        emailAddress: alertEmail
        useCommonAlertSchema: true
      }
    ]
  }
}

output applicationInsightsConnectionString string = appi.properties.ConnectionString
output eventHubsNamespace string = ehNs.name
output eventHubName string = ehHubName
output aksClusterName string = aks.name
output acrRegistryName string = acr.name

```

## 11. KQL 观测查询（重排时延、质量护栏、`Event Hubs` 背压）
```kql
let teiLatency = AppTraces
| where TimeGenerated > ago(24h)
| where Message has 'tei_rerank_request'
| extend Route = tostring(Properties.Route), Model = tostring(Properties.Model), BatchTokens = todouble(Properties.BatchTokens), LatencyMs = todouble(Properties.LatencyMs), Quant = tostring(Properties.Quant)
| summarize req_count = count(), p50_ms = percentile(LatencyMs, 50), p95_ms = percentile(LatencyMs, 95), batch_tokens_p95 = percentile(BatchTokens, 95) by bin(TimeGenerated, 30m), Route, Model, Quant;
let quality = AppTraces
| where TimeGenerated > ago(24h)
| where Message has 'rerank_quality_eval'
| extend Route = tostring(Properties.Route), NdcgAt10 = todouble(Properties.NdcgAt10)
| summarize ndcg_p50 = percentile(NdcgAt10, 50), ndcg_p95 = percentile(NdcgAt10, 95) by bin(TimeGenerated, 30m), Route;
let eventHubLag = AzureMetrics
| where TimeGenerated > ago(24h)
| where MetricName == 'IncomingMessages'
| summarize incoming = sum(Total) by bin(TimeGenerated, 30m), ResourceId;
teiLatency
| join kind=leftouter quality on TimeGenerated, Route
| join kind=leftouter eventHubLag on TimeGenerated
| extend quality_guard = iif(ndcg_p95 >= 0.992, 'pass', 'fail')
| summarize req_count = sum(req_count), p95_ms = percentile(p95_ms, 95), batch_tokens_p95 = percentile(batch_tokens_p95, 95), ndcg_p95 = percentile(ndcg_p95, 95), incoming = sum(incoming) by Route, Model, Quant, quality_guard
| order by req_count desc

```

## 12. 运行治理控制塔（双车道闭环）
```mermaid
flowchart LR
    Z1[Realtime Query Lane] --> Z2[Foundry Cohere Embedding]
    Z2 --> Z3[Search Recall Top80]
    Z3 --> Z4[AKS TEI ONNX INT8 Rerank]
    Z4 --> Z5[Top8 Context Output]
    Z6[Bulk Refresh Lane] --> Z7[Event Hubs Queue]
    Z7 --> Z8[TEI Batch Worker]
    Z8 --> Z9[Index Commit Gate]
    Z9 --> Z3

```

控制塔的核心不是“多加几台 GPU”，而是把流量类型拆分成可观测、可调度、可止损的两个车道：实时查询车道保证业务交互延迟，异步回填车道保证索引新鲜度。两条车道共享同一指标体系，但在调度策略上必须分离，防止回填洪峰挤压在线问答。  
建议把 `Event Hubs` lag、`TEI` 批 token 密度、重排 `P95`、索引提交成功率四项指标绑定到同一仪表盘，并配置跨指标联动告警。这样一旦出现“回填激增 + 延迟抬升 + 质量波动”联动信号，值守团队可以在分钟级定位到具体车道而不是全局盲目扩容。  
在发布策略上，推荐采用“慢车道先升级、快车道后升级”的金丝雀顺序。先在异步回填车道验证 `ONNX` `INT8` 新版本，再逐步放量到实时查询车道，可显著降低前台波动风险。  
当业务高峰来临时，控制塔应优先执行容量配额保护：实时车道保留最低算力保底，回填车道根据 lag 阈值自适应放大或收缩。若不做这个保护，平台会在高峰期间把最宝贵的在线吞吐让给低优先级批作业，最终引发问答超时雪崩。  
建议每周进行一次回放演练，模拟“索引重建高峰 + 模型热更新 + 网络抖动”三重扰动场景，验证系统在不人工干预条件下能否自动回到稳定区间。  
控制塔最终要交付三件事：可解释的调度决策、可证明的质量不回退、可预测的单位成本曲线。只有这三者同时成立，平台才能在规模增长时保持韧性。

## 13. 合规、驻留与证据链设计
在企业检索场景里，合规问题通常不是“能否回答”，而是“回答是否建立在可审计、可驻留、可追责的数据路径上”。因此证据链必须覆盖 embedding 输入、召回候选、重排打分、最终上下文四个阶段，并且每个阶段都要记录策略版本和执行时间戳。  
对于跨区域组织，建议将区域驻留策略做成不可变发布单元：模型版本、索引分片、日志存储和告警接收域必须同区域绑定，禁止在高峰期间临时跨区兜底。短期看这会牺牲一点弹性，长期看却能避免合规整改成本失控。  
`Pinecone` 或其他跨云 SaaS 路线在 PoC 阶段很常见，但进入生产后必须额外补齐三类证明：数据最小化证明、跨境传输合法性证明、故障取证时效证明。缺少任一证明都会让内部审计在季度评审中把平台判定为高风险。  
建议把审计查询设计成“从业务答案反查执行链路”的模式，而不是从底层日志倒推业务。前者更符合治理团队工作方式，也更容易在事故复盘会议中达成共识。  
在证据保留周期上，可将高敏感业务日志与常规日志分层：高敏感链路保留更长周期并启用只追加策略，常规链路保留短周期并聚合压缩。这样既满足审计要求，也避免存储成本无上限增长。  
证据链工程的目标不是增加文档数量，而是缩短“从异常发现到责任定位”的时间。若一个平台在 30 分钟内无法回答“是哪一批模型、哪一段索引、哪一组重排参数导致问题”，就不能称为生产级。

## 14. 性能与容量模型（从 token 密度到成本斜率）
建议把容量模型拆成四层：请求层（QPS、并发、峰谷比）、token 层（输入长度分布、批 token 密度）、算力层（GPU 利用率、内存占用、队列等待）、经济层（每百万查询综合成本）。四层模型必须联动，否则优化会出现“延迟下降但成本激增”或“吞吐上升但质量回退”的副作用。  
`TEI` 动态批处理在该场景中的价值，主要体现在变长文本下的 token 填充损耗控制。建议把“有效 token 占比”作为一等指标持续跟踪，而不是只看请求数。请求数增长并不等于系统效率提高，只有有效 token 占比提升才代表算力利用真正变好。  
对于 `INT8` 校准，平台应定义“性能收益区间”与“质量红线”双约束：若吞吐提升不足阈值，升级没有意义；若 `NDCG@10` 下降超过红线，升级必须回滚。把这两个规则写入自动门禁，比人工评审更稳定。  
在高峰前预演中，建议注入三类压力：短文本突发、长文本突发、混合文本突发。不同分布会触发完全不同的批处理行为，只有覆盖三类压力，容量计划才具备现实意义。  
当 lag 与延迟同时抬升时，优先执行“降回填、保在线”策略，并记录被延后任务的补偿窗口；当 lag 高但在线稳定时，可按计划扩回填车道。策略顺序必须标准化，避免值守人员在压力下做出相互冲突的临时决策。  
容量治理最终目标是形成“可预测斜率”：查询量翻倍时，成本和延迟增长应在可解释区间内，而不是随机波动。

## 15. 迁移与推广路径（90 天内完成主线切换）
建议采用三阶段迁移：阶段一（`T+21`）完成双车道拓扑与基础观测；阶段二（`T+60`）完成 `ONNX` `INT8` 校准流水线与质量闸门；阶段三（`T+90`）完成业务线全量切换与治理例行化。每个阶段都要有明确退出条件，不能靠“感觉稳定”进入下一步。  
阶段一重点是把原有单通道链路拆开，并建立最小可用告警。阶段二重点是把性能优化纳入可验证流程，防止“每次上线都像重新试验”。阶段三重点是业务协同：数据团队、平台团队、应用团队在同一指标口径下对齐目标。  
迁移期间必须保留回滚通道，但回滚策略不能等到事故后临时编写。建议在每次发布包中附带回滚脚本、回滚触发条件和回滚后验证清单。  
对历史系统中的同步 CPU 推理路径，建议先做流量分层迁移：低风险业务先迁移，高敏感业务在完成双周稳定观察后再迁移。这样能降低一次性切换带来的组织阻力。  
推广过程要避免“工具先行、机制滞后”。如果没有统一的评审机制与变更节奏，再好的技术栈也会在多人协作中失真。  
成功迁移的标志不是文档完成，而是三项指标同时稳定：`P95` 达标、质量闸门通过率稳定、每百万查询成本斜率可预测。

## 16. 三年风险调整后 TCO 与 ROI
### 16.1 三年风险调整后 TCO 台账（USD）
| Route | GPU与双车道算力容量 | 平台治理与网络链路 | `TEI`/`ONNX`/`INT8` 工程投入 | 事故与违约风险成本 | 三年总成本（倍率） |
|---|---:|---:|---:|---:|---:|
| Route A（推荐） | $8.400M | $2.100M | $2.000M | $1.500M | **$14.000M (1.00x)** |
| Route B | $14.200M | $3.200M | $2.100M | $2.900M | **$22.400M (1.60x)** |
| Route C | $15.800M | $1.800M | $4.600M | $3.000M | **$25.200M (1.80x)** |
| Route D | $9.800M | $1.200M | $4.500M | $19.500M | **$35.000M (2.50x)** |

### 16.2 节省幅度、拐点阈值与部署建议
Route A 相比 Route B 节省 `$8.400M`（`37.5%`），相比 Route C 节省 `$11.200M`（`44.4%`），相比 Route D 节省 `$21.000M`（`60.0%`）。该收益不仅来自算力价格，更来自 `TEI` 动态批处理降低填充浪费、`INT8` 校准提升吞吐密度、`Event Hubs` 背压防止在线拥塞。  
当规模达到 `>= 1.8B` 分块与 `>= 42M` 日查询，且重排目标为 top-`80` 到 top-`8`、`P95 <= 35ms` 时，应将 Route A 设为默认生产基线。若业务要求进一步降本，优先优化批 token 密度与队列调度，不应先削弱质量闸门。  
预算评审时建议将“避免的事故成本”单独列项：在线超时雪崩、重排质量回退、跨云驻留整改都应纳入经济模型，否则会系统性低估风险支出。  
对于高合规行业，建议把驻留证明和审计时效设为同级 KPI，与吞吐和时延一起纳入季度考核。这样才能避免平台在性能优化后留下合规短板。

## 17. Good fit 与 Not for
Good fit：需要私网驻留、跨部门共享、低尾延迟重排、可审计质量门禁的企业级检索平台；需要将实时查询与异步回填并行治理的大规模知识系统；需要在成本、质量、合规三维同时做硬约束管理的团队。  
Not for：仅面向小规模实验、对时延不敏感、无驻留要求、可接受人工回溯和偶发质量波动的短期项目。  
即便在低风险项目，也建议至少保留三项最小治理：队列背压、质量回归、容量护栏。缺少其中任一项，系统在规模上升时都会以故障形式偿还技术债。  
当业务方要求快速扩容时，平台团队应同步给出“扩容后质量与成本影响评估”，避免只看吞吐数字。  
长期看，真正可持续的平台不是“跑得最快”的平台，而是“在复杂约束下仍能稳定交付”的平台。

## 18. 五步执行清单
第一步：建立实时与回填双车道架构，定义各自容量上限与抢占策略。  
第二步：上线 `AKS TEI` 推理池，固化 `ONNX` `INT8` 校准与回归流程。  
第三步：接入 `Event Hubs` 背压路由，按 lag 与时延联合决策流量分配。  
第四步：把 `NDCG@10` 与 `P95` 写入发布闸门，未达标自动阻断。  
第五步：按周执行故障注入和容量回放，持续校准成本斜率与质量稳定性。  
执行期间应坚持“先边界正确，再性能拉满”的原则，避免为短期吞吐牺牲长期韧性。  
每次模型或参数变更都必须附带回滚方案和验证证据，确保任何升级都可解释、可撤回、可复盘。  
当连续两次演练未达阈值时，应暂停放量并优先修复治理基线。  
通过小步迭代与硬门禁并行，平台才能在规模增长中保持稳定、合规与经济可控。

