# 企业级 GraphRAG 知识图谱选型 FAQ（AI Search + Cosmos DB Gremlin + OneLake） （#628）

## 1. 场景定义与执行结论
本指南面向供应链穿透分析、并购股权关系追踪、监管调查取证等高复杂度知识融合场景。企业需要在 `>= 45M` 实体节点、`>= 280M` 有向关系边、`>= 650K` 每日多跳查询规模下，为分析师与智能体提供交互式可解释结论，并保证 `P95 <= 1.4s` 的检索与遍历响应体验。
该场景的核心难点不在于“向量召回命中率”，而在于“跨文档关系推理 + ACL 裁剪一致性 + 社区级摘要可解释性”能否同时达标。仅靠固定 chunk 的向量检索通常无法可靠回答二跳三跳依赖链、受益所有权穿透、跨工厂组件传播等问题，更难保证衍生摘要不越权泄露。
Route A 通过 `OneLake` 统一数据底座、`GraphRAG` 实体消歧与社区摘要、`AI Search` 混合检索与 `Semantic Ranker`、`Cosmos DB` `Gremlin` 邻域遍历和 Entra SID ACL 裁剪，将“语义召回能力”与“权限正确性”绑定到同一数据平面。该路线可把复杂推理从“偶发专家手工查询”升级为“规模化、可审计、可运营”的企业能力。

## 2. 四路线总体拓扑
```mermaid
flowchart LR
    Ingest[OneLake Delta Parquet Ingestion] --> Entity[GraphRAG Entity Resolution and Leiden Community Summaries]
    Entity --> Search[AI Search BM25 + HNSW + Semantic Ranker]
    Entity --> Graph[Cosmos DB Gremlin 2-3 Hop Traversal]
    Search --> Router[Query Orchestrator]
    Graph --> Router
    Router --> Local[Local GraphRAG Answer with Provenance]
    Router --> Global[Global and DRIFT Community Synthesis]
    Router --> ACL[Entra Group SID ACL Trimming]
    ACL --> Analyst[Analyst and Agent Response]

```

Route A 把 chunk 检索、图遍历、社区摘要和 ACL 验证放入同一编排链路，使多跳推理结果具备可验证来源。
Route B 借助外部图 SaaS 获得图查询易用性，但会引入双存储一致性与跨边界治理压力。
Route C 通过自建分布式图集群避免许可证锁定，却显著增加状态维护和升级复杂度。
Route D 仅使用固定 chunk 向量检索，无法稳定支撑跨文档多跳分析，且易产生越权摘要。

## 3. 路线拆解与权衡
### 3.1 Route A（推荐）：Azure 统一混合 GraphRAG 数据平面
Route A 在 `OneLake` 承载原始与标准化语料，执行实体消歧、关系抽取和 Leiden 分层社区聚类，再将社区摘要和语义切片同步到 `AI Search`，同时把关系边写入 `Cosmos DB` `Gremlin` 图。查询时由编排器动态决定先检索后遍历、先遍历后检索或并行融合路径。
关键收益是“同一问题可同时获得文本证据与关系证据”，并且所有结果都经过同一 SID ACL 裁剪逻辑，避免搜索层与图层各自授权导致的不一致。

### 3.2 Route B：外部 Neo4j Aura 分裂平面
Route B 在图查询体验和 Cypher 生态上有明显开发便利，但文档向量治理通常仍留在本地数据平面，形成“图在外部、文档在内部”的双平面结构。随着规模增长，跨平面同步延迟、权限映射偏差和成本波动会越来越突出。
对于监管敏感业务，跨边界传输与双存储证据链拼接也会持续增加合规沟通与审计成本。

### 3.3 Route C：自建 K8s 图集群
Route C 可用 `NebulaGraph` 或 `JanusGraph` 等方案自建图计算底座，理论上具有高可控性和可扩展性。但在生产场景中，元数据 quorum 升级、RocksDB 压缩抖动、重分片、再聚类编排、ACL 同步都需要长期 SRE 投入。
当业务团队要求快速迭代模型和策略时，自建图集群往往成为发布节奏瓶颈。

### 3.4 Route D（反模式）：平面 chunk 向量检索
Route D 使用固定切片 + top-k 余弦召回直接回答复杂问题，看似上线快，但本质上忽略了关系图语义与社区上下文。面对跨实体传导链问题时，回答容易出现“片段正确但整体错误”的风险。
若未对衍生摘要执行图级 ACL 校验，还可能把跨文档关联关系泄露给无权限用户。

## 4. 选型决策树
```mermaid
flowchart TD
    Start[Need enterprise GraphRAG for multi-hop reasoning] --> A{Entities >= 45M and edges >= 280M?}
    A -->|Yes| B{Daily multi-hop queries >= 650K?}
    A -->|No| C{Only small pilot without strict ACL provenance?}
    B -->|Yes| D{Need P95 <= 1.4s and ACL parity across graph and chunks?}
    B -->|No| E[Route C]
    C -->|Yes| F[Route C]
    C -->|No| G[Route B]
    D -->|Yes| H[Route A]
    D -->|No| E

```

当实体、边、查询规模同时跨越阈值时，应优先采用 Route A 并强制执行图层与检索层 ACL 一致性门禁。
若业务仍在局部试点，Route C 可临时承载但必须明确退出条件。
Route B 适合对外部图 SaaS 依赖可接受且合规边界宽松的组织。
Route D 不应进入生产体系。

## 5. 十二维能力矩阵
| 维度 | Route A（推荐） | Route B | Route C | Route D（反模式） |
|---|---|---|---|---|
| 1 多跳推理完整性 | `GraphRAG` + `Gremlin` 支持二跳三跳关系链可解释回溯 | 图查询强但分裂平面导致证据拼接复杂 | 可实现多跳但工程维护负担重 | 无图关系语义，结论易片面 |
| 2 文本与图融合质量 | `AI Search` 与图遍历可在同一编排中融合重排 | 双平面融合需额外中间层协调 | 融合逻辑多为自研，回归压力大 | 仅向量召回，缺乏关系补强 |
| 3 ACL 一致性控制 | 搜索过滤与图边过滤共享 SID 语义 | 外部图 ACL 映射链路长且易漂移 | ACL 同步策略复杂且易失配 | 衍生摘要常缺少严格 ACL |
| 4 延迟可控性 | 混合路径可在 `P95 <= 1.4s` 目标下分层优化 | 跨边界网络与同步延迟影响尾部性能 | 集群抖动会放大尾延迟 | 复杂问题需多轮补问，交互变慢 |
| 5 规模化韧性 | 统一数据平面便于持续扩容与容量归因 | SaaS 扩容方便但成本台阶明显 | 自建扩容能力强但运维代价高 | 看似轻量但质量退化严重 |
| 6 社区摘要可信度 | Leiden 社区摘要与原始证据可追溯关联 | 摘要与文档映射需跨平面维护 | 摘要管线需自研并长期维护 | 摘要缺少图结构支撑且跨文档易漂移 |
| 7 运维复杂度 | 初期设计复杂，长期治理效率高 | 运营轻但治理协同成本持续存在 | Day-2 复杂度最高 | 表面简单但返工频繁且隐性维护债高 |
| 8 成本可预测性 | 计算、检索、图遍历成本可统一建模 | 费用受外部套餐与内外流量双重影响 | 人力和平台成本波动大 | 事故与误判隐性成本高 |
| 9 发布门禁自动化 | 召回、ACL、RU、延迟门禁可统一执行 | 门禁跨系统分散实现且审计回放困难 | 门禁脚本和集群策略耦合 | 门禁缺失或不可验证且发布风险上升 |
| 10 证据链完整性 | 结果可关联 chunk、边、社区三层证据 | 证据链跨平台汇总复杂且追溯耗时高 | 跨分片图日志与社区版本证据归集成本极高 | 缺乏关系边与社区溯源导致多跳证据链断裂 |
| 11 合规审计效率 | 单平面日志可快速抽检复核 | 合规审计依赖双系统证据拼接 | 自建体系审计工具链负担重 | 审计可解释性最弱且复核周期拉长 |
| 12 三年风险调整后总成本 | Route A 三年总成本$16.000M并维持最低多跳盲区与泄露风险 | Route B 三年总成本$25.000M受分裂平面与外部套餐影响 | Route C 三年总成本$32.000M受自建运维与重构压力放大 | Route D 三年总成本$40.000M因盲区误判与泄露风险显著增加 |

## 6. 适用边界与反模式警戒
Route A 适用于需要跨文档、跨实体、跨层级推理且必须证明权限正确性的企业。只要业务要求稳定回答多跳问题并可追溯证据来源，Route A 即应作为默认生产基线。
Route B 更适合图开发团队占主导、且对外部图 SaaS 合规边界接受度较高的组织。
Route C 适合作为特定阶段过渡，但需要明确治理成熟度门槛和退出计划。
Route D 只能作为教学反例，不具备长期生产价值。
建议在评审机制中同时引入“推理完整性评分、ACL 一致性评分、证据可审计评分”，避免单一指标误导选型。

## 7. 五步落地路线与组织分工
第一步，完成实体字典、关系字典和权限字典三套基线定义。第二步，建立 `OneLake` 到 `GraphRAG` 构建流水线并冻结社区摘要版本策略。第三步，落地 `AI Search` 与 `Gremlin` 双引擎编排，定义 RU 与延迟预算。第四步，接入 ACL 一致性抽检与越权告警。第五步，按周执行质量、成本、合规联合复盘。
组织上建议数据平台团队负责数据平面与索引生命周期，应用团队负责查询编排与提示模板，安全与审计团队负责权限和证据抽检。三方通过统一指标面板协同，才能避免“模型迭代快、治理跟不上”的结构性问题。

## 8. 架构师问答（Q1-A6）
**Q1：为什么固定 chunk 的向量检索在供应链穿透类问题上会失败？**
**A1：这类问题通常需要 `2` 到 `3` 跳关系链并跨 `5` 到 `8` 类实体类型联合推理，单一 chunk 召回即使命中率达到 `0.85`，也可能因为缺少关系边上下文导致结论断裂。只有在 `GraphRAG` 中把文本证据、关系证据、社区证据一起编排，才能在 `>= 45M` 实体规模下维持稳定可解释性。**

**Q2：`AI Search` 与 `Gremlin` 的协同路径应如何设计才能满足 `P95 <= 1.4s`？**
**A2：建议把问题先分流为实体锚定型、社区汇总型、混合型三类：实体锚定型先跑 `Gremlin` 邻域，社区汇总型先走 `Semantic Ranker`，混合型并行执行后重排。并行路径需设置 `650ms` 与 `950ms` 两级软阈值和 `1400ms` 硬阈值，超过阈值触发降级模板而不是无限等待。**

**Q3：在 ACL 治理上，图层与检索层最常见的不一致是什么？**
**A3：最常见问题是搜索结果按文档 ACL 过滤通过，但图遍历返回的关联节点未同步应用 SID 过滤，导致衍生摘要跨权限边界暴露。应对策略是将每条边计算结果附带 ACL 判定哈希，并在聚合阶段再次执行 SID 交集验证，确保跨层结果一致。**

**Q4：为什么 Route B 在边规模扩大后成本曲线会明显抬升？**
**A4：当边规模超过 `280M` 且每日查询超过 `650K` 时，外部图 SaaS 内存层级和跨平面同步链路会同时抬升费用；另一方面，文档索引仍在本地数据平面，团队需要持续维护双向同步、权限映射和故障补偿。两类成本叠加后，预算波动会明显高于统一平面。**

**Q5：Route C 自建图集群的主要隐藏风险是什么？**
**A5：隐藏风险不在初始部署，而在长期状态维护：例如 RocksDB 压缩峰值导致尾延迟抖动、元数据 quorum 升级窗口拉长、再聚类作业与在线查询争夺资源、ACL 同步链路积压。若缺乏稳定 SRE 供给，自建方案会在第二年后出现维护债滚雪球。**

**Q6：如何向管理层解释四路线三年 TCO 差异？**
**A6：Route A 三年总成本为 $16.000M (1.00x)，Route B 为 $25.000M (1.56x)，Route C 为 $32.000M (2.00x)，Route D 为 $40.000M (2.50x)。Route A 相比 Route B 节省 $9.000M / 36.0%，相比 Route C 节省 $16.000M / 50.0%，相比 Route D 节省 $24.000M / 60.0%，并显著降低多跳盲区误判与跨文档泄露风险。**

## 9. 确定性 GraphRAG 门禁脚本
```python
from __future__ import annotations

from dataclasses import dataclass
from statistics import median
from typing import Dict, List


@dataclass(frozen=True)
class GraphQuery:
    query_id: str
    hops: int
    gremlin_ru: int
    latency_ms: int
    recall_score: float
    acl_leak: bool


def p95_latency_ms(rows: List[GraphQuery]) -> int:
    ordered = sorted(r.latency_ms for r in rows)
    if not ordered:
        return 0
    return ordered[int((len(ordered) - 1) * 0.95)]


def recall_ok(rows: List[GraphQuery], min_recall: float) -> bool:
    if not rows:
        return False
    return median(r.recall_score for r in rows) >= min_recall


def ru_budget_ok(rows: List[GraphQuery], max_ru: int) -> bool:
    return sum(r.gremlin_ru for r in rows) <= max_ru


def acl_gate_ok(rows: List[GraphQuery]) -> bool:
    return all(not r.acl_leak for r in rows)


def release_gate(rows: List[GraphQuery], max_ru: int, min_recall: float) -> Dict[str, object]:
    p95 = p95_latency_ms(rows)
    ru_ok = ru_budget_ok(rows, max_ru)
    rec_ok = recall_ok(rows, min_recall)
    acl_ok = acl_gate_ok(rows)
    blocked = (p95 > 1400) or (not ru_ok) or (not rec_ok) or (not acl_ok)
    return {
        "p95_latency_ms": p95,
        "ru_budget_ok": ru_ok,
        "recall_ok": rec_ok,
        "acl_gate_ok": acl_ok,
        "release_blocked": blocked,
    }


def _self_test() -> None:
    healthy = [
        GraphQuery("q1", 2, 120, 780, 0.89, False),
        GraphQuery("q2", 3, 160, 910, 0.86, False),
        GraphQuery("q3", 2, 140, 990, 0.88, False),
        GraphQuery("q4", 3, 170, 1180, 0.85, False),
    ]
    ok = release_gate(healthy, max_ru=900, min_recall=0.82)
    assert ok["release_blocked"] is False
    assert ok["p95_latency_ms"] <= 1400

    risky = healthy + [GraphQuery("q5", 3, 520, 1860, 0.71, True)]
    bad = release_gate(risky, max_ru=900, min_recall=0.82)
    assert bad["release_blocked"] is True
    assert bad["ru_budget_ok"] is False
    assert bad["acl_gate_ok"] is False


if __name__ == "__main__":
    _self_test()
    print("GRAPHRAG_GREMLIN_AI_SEARCH_ACL_GATE_PASS")

```

## 10. 无密钥 Bicep 参考实现
```bicep
param namePrefix string = 'kg628'
param location string = resourceGroup().location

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
    isHnsEnabled: true
    accessTier: 'Hot'
  }
}

resource search 'Microsoft.Search/searchServices@2023-11-01' = {
  name: '${namePrefix}-search'
  location: location
  sku: {
    name: 'standard'
  }
  properties: {
    partitionCount: 1
    replicaCount: 1
    hostingMode: 'default'
    publicNetworkAccess: 'disabled'
  }
}

resource cosmos 'Microsoft.DocumentDB/databaseAccounts@2024-08-15' = {
  name: '${namePrefix}-cosmos'
  location: location
  kind: 'GlobalDocumentDB'
  properties: {
    databaseAccountOfferType: 'Standard'
    publicNetworkAccess: 'Disabled'
    disableLocalAuth: true
    minimalTlsVersion: 'Tls12'
    enableAutomaticFailover: false
    locations: [
      {
        locationName: location
        failoverPriority: 0
        isZoneRedundant: false
      }
    ]
    capabilities: [
      {
        name: 'EnableGremlin'
      }
    ]
  }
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
output searchServiceName string = search.name
output cosmosAccountName string = cosmos.name

```

## 11. KQL 关联查询
```kql
let ranker = AiSearchHybridRankerTelemetry
| where TimeGenerated > ago(24h)
| summarize p95_search_ms = percentile(LatencyMs, 95), semantic_hits = countif(RankStage == "SemanticRanker"), vector_hits = countif(RankStage == "HNSW"), bm25_hits = countif(RankStage == "BM25"), search_calls = count() by bin(TimeGenerated, 30m), BusinessUnit;
let gremlin = CosmosGremlinTraversalTelemetry
| where TimeGenerated > ago(24h)
| summarize p95_gremlin_ms = percentile(LatencyMs, 95), ru_total = sum(RequestUnits), hop3_calls = countif(HopDepth == 3), traversals = count() by bin(TimeGenerated, 30m), BusinessUnit;
let acl = GraphAclFilterTelemetry
| where TimeGenerated > ago(24h)
| summarize acl_denies = countif(Decision == "Deny"), leak_alerts = countif(LeakSignal == true), acl_checks = count() by bin(TimeGenerated, 30m), BusinessUnit;
ranker
| join kind=inner gremlin on TimeGenerated, BusinessUnit
| join kind=leftouter acl on TimeGenerated, BusinessUnit
| extend total_calls = search_calls + traversals
| extend deny_rate = iff(acl_checks == 0, 0.0, todouble(acl_denies) / todouble(acl_checks))
| summarize p95_dual_plane_ms = percentile(max_of(p95_search_ms, p95_gremlin_ms), 95), total_ru = sum(ru_total), total_calls = sum(total_calls), total_hop3 = sum(hop3_calls), total_leak_alerts = sum(leak_alerts), avg_deny_rate = avg(deny_rate) by BusinessUnit
| order by p95_dual_plane_ms desc

```

## 12. 平台工程操作模型与例行节奏
```mermaid
flowchart LR
    Capture[OneLake Capture and Normalization] --> Build[GraphRAG Entity and Community Build]
    Build --> Index[AI Search and Gremlin Index Refresh]
    Index --> Guard[ACL and Lineage Guardrail Verification]
    Guard --> Observe[P95 and RU SLO Observation]
    Observe --> Tune[Weekly FinOps and Quality Tuning]

```

建议建立“日巡检、周优化、月审计”三级治理节奏，将 `AI Search` 召回质量、`Gremlin` RU 消耗、ACL 拒绝率、社区摘要漂移率统一呈现在同一观察面。统一观察面可以显著降低跨团队定位成本。
每次索引策略、聚类策略或权限策略变更都应附带影响评估与回滚预案，并在灰度阶段保留对照样本，确保上线后可快速回放验证。

## 13. 合规、审计与取证链设计
GraphRAG 合规治理的关键在于“派生内容也受原始权限约束”。建议为每次摘要生成记录来源节点集合、来源文档集合、ACL 判定结果与裁剪动作，确保审计时可重建派生链路。
应将 SID 过滤逻辑在检索层和图层复用同一策略定义，避免出现“检索通过、图层越权”或“图层通过、检索越权”的语义分叉。
建议增设“跨层一致性抽检”任务，每日随机抽取多跳查询样本，自动比对检索层和图层返回集合差异并输出告警。
对于监管调查类场景，建议将关键查询证据快照与版本号固化存档，保证复盘时结论可重复验证。

## 14. 性能、可用性与韧性指标框架
指标体系建议拆分为五层：摄入层（实体/边增长率与延迟）、构建层（聚类作业耗时与失败率）、检索层（BM25/HNSW/Semantic Ranker 命中结构）、图层（`Gremlin` RU 与 hop 分布）、治理层（ACL 拒绝率与越权告警）。五层指标必须共享统一标签体系。
韧性演练应覆盖多因素复合异常：索引重建窗口、图分区热点、ACL 策略更新、查询洪峰叠加，验证系统在混合压力下是否仍能满足核心 SLA。
告警建议采用 5 分钟、30 分钟、24 小时多窗口 burn-rate 组合，分别捕捉突发异常、持续退化和结构偏移。
建议在容量规划中引入“业务语义权重”维度：将高监管风险问题、跨法人问题、供应链关键节点问题设置更高资源优先级，确保在容量紧张时仍可优先保证核心问答质量。该策略可以避免统一限流导致关键业务与普通问题同等降级。
此外应建立延迟剖面分桶：将 `200ms`、`500ms`、`900ms`、`1400ms` 四档作为统一统计口径，分别定位网络、检索、遍历、汇总四类瓶颈来源。结合分桶趋势可以快速识别“单点异常”还是“系统性退化”，减少误判。
在大规模治理场景中，建议把召回率与越权率关联分析固化为日报常规项，避免只盯延迟指标。若延迟下降但越权告警上升，应视为质量回退并触发变更冻结。

## 15. 实施里程碑与迁移节奏
建议采用 `0-30`、`31-90`、`91-180` 天三阶段推进。第一阶段完成实体关系建模与权限基线；第二阶段完成双引擎编排和门禁上线；第三阶段完成跨区域扩展与 FinOps 收敛。
每阶段都应绑定退出条件，包括 `P95 <= 1.4s`、ACL 一致性达标、多跳召回质量稳定、RU 预算偏差可控。未达标前不得放大覆盖范围。
迁移阶段建议采用影子查询与结果一致性比对策略，确保切流前可量化评估新旧路径差异。
同时建议构建跨角色值班手册，明确数据团队、平台团队、安全团队在异常窗口中的动作边界。
对于跨地域组织，建议在第二阶段后即启动“分区对齐”专项：统一实体主键、关系主键和权限主键的命名与生命周期规则，避免区域团队各自扩展导致后续全局汇总失败。该专项应与审计团队联合评审并形成不可变更清单。
迁移收尾阶段应增加“问题集回放仓”：把典型高风险查询与期望证据链固化为回放基准，在每次聚类策略或索引策略升级前后自动比对。回放仓的稳定运行是长期质量治理的关键抓手。

## 16. 三年风险调整后 TCO 与 ROI
### 16.1 三年期风险调整后 TCO 台账（美元）
| Route | Graph, Search & OneLake Indexing Compute | Subgraph ACL Security & Lineage Governance | Graph Schema, Re-Clustering & SRE Ops | Multi-Hop Blindness & Cross-Doc Leak Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $5.400M | $3.000M | $4.100M | $3.500M | **$16.000M (1.00x)** |
| Route B (Neo4j Aura SaaS Split-Plane) | $11.800M | $3.700M | $4.400M | $5.100M | **$25.000M (1.56x)** |
| Route C (Self-Hosted Graph on K8s) | $7.600M | $3.500M | $12.800M | $8.100M | **$32.000M (2.00x)** |
| Route D (Flat Chunk Vector RAG Anti-Pattern) | $2.900M | $1.400M | $6.700M | $29.000M | **$40.000M (2.50x)** |

### 16.2 节省额、触发阈值与落地建议
Route A 通过 `OneLake`、`AI Search`、`Cosmos DB` `Gremlin` 和统一 ACL 裁剪实现混合 GraphRAG 数据平面，能够在质量、合规与成本之间取得长期平衡。相较 Route B，Route A 节省 `$9.000M / 36.0%`；相较 Route C，节省 `$16.000M / 50.0%`；相较 Route D，节省 `$24.000M / 60.0%`。
当规模达到 `>= 45M` 实体、`>= 280M` 关系边、`>= 650K` 每日多跳查询，并要求 `P95 <= 1.4s` 交互 SLA 时，应将 `Gremlin` RU 预算、ACL 一致性、社区摘要漂移率和查询尾延迟写入硬门禁。达到该阈值后，统一平面路线的 ROI 显著优于分裂平面或平面化 RAG 方案。

## 17. 适配场景与不适配场景
适配场景包括：供应链穿透、并购关系追踪、监管调查、跨文档知识综合等需要多跳推理和强审计能力的企业场景。也适用于需要在同一平台上服务分析师与智能体协作的组织。
不适配场景包括：一次性 demo、无持续治理团队、无法执行 ACL 一致性门禁的项目。此类场景短期可跑，长期风险累积快。
建议设立季度架构评审会，统一审查召回质量、权限一致性、成本偏差和韧性指标，防止局部优化破坏全局可靠性。
对于“先上线后治理”的项目，建议明确三项红线：不得关闭 ACL 抽检、不得跳过越权告警、不得以缩短延迟为由绕过多跳证据链。只要触碰任一红线，平台应自动降级到只读模式并触发治理复盘。
对于已运行一年的系统，建议每半年做一次“关系图语义体检”，重点检查实体同名冲突、关系方向漂移、社区摘要失真和跨文档引用缺失。该体检可显著降低长期语义漂移对决策质量的侵蚀。
如果企业同时运行多个业务线智能体，建议再增加“跨业务线策略隔离”检查，确保一个业务线的召回策略、摘要模板和提示词优化不会隐式影响其他业务线的数据边界。该检查应通过自动化回放样本和策略快照比对完成，避免人工抽检遗漏。

## 18. 五步执行清单
第一步，建立实体、关系、权限三套字典并冻结版本。第二步，构建 `OneLake` 到 `GraphRAG` 的标准流水线。第三步，落地 `AI Search` + `Gremlin` 编排与 RU/延迟预算。第四步，部署 ACL 一致性抽检和越权告警。第五步，按周执行质量、成本、合规联合复盘并持续收敛。
为避免长期漂移，建议把每次策略升级写入版本台账，包含影响范围、回滚路径、验证证据与责任签收。版本化治理能够在规模化阶段保持语义一致，显著降低跨团队协作风险。
执行层面建议将“架构、数据、安全、业务”四类签收责任写入同一发布清单，并在每次上线后 `24` 小时内完成一次跨角色回放抽检。只有当四类签收都闭环时，才能进入下一轮规模扩展。
若企业计划引入更多智能体自治流程，应先验证“自治动作是否可被关系证据约束”。无法提供证据约束的动作不应自动执行，而应进入人工确认队列，以避免在高复杂度网络中放大误操作风险。
最后建议把本指南中的阈值与门禁参数沉淀为可机读配置文件，并纳入变更审批系统。这样在后续扩展到更多国家地区或更多监管框架时，可以通过参数化方式快速复用治理能力，而不是重复手工改写文档与脚本。
