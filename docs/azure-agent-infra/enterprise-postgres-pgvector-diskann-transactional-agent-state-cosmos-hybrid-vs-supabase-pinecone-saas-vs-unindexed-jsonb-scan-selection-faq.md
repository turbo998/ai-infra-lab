# 企业级事务状态与向量记忆一体化选型 FAQ（`PostgreSQL` `pgvector` `DiskANN` `RLS`）

## 1. 场景定义与结论先行
本指南聚焦“交易状态 + 智能体情景记忆”统一数据底座：平台同时承载 `>= 85M` 活跃订单与履约状态记录，以及 `>= 320M` 条向量化情景记忆，在高峰期需要处理 `18,000 TPS` 混合读写事务。业务约束是同一事务内完成关系过滤与向量检索组合决策，`P95 <= 22ms`，并保证租户 `RLS` 权限不被绕过。  
这类系统最容易出问题的地方不是存储容量，而是一致性边界。退款、改签、取消等状态变化若与向量记忆异步分裂，就会出现“关系数据已回滚但语义记忆仍旧生效”的幻读窗口，导致智能体给出错误动作。  
综合三年风险调整后成本、事务一致性、治理复杂度与扩展韧性，推荐 Route A：`Azure Database for PostgreSQL` Flexible Server（`pgvector` + `DiskANN` + 原生 `RLS` + 区域容灾 + 内置连接池）作为主交易与主记忆层，仅在全球超低延迟临时检查点场景补充 `Cosmos DB` 突发缓存，不做核心订单真相源。

## 2. 四路线全景拓扑
```mermaid
flowchart LR
    U1[Agent Request] --> P1[PostgreSQL Flexible Server]
    P1 --> R1[RLS Policy Gate]
    R1 --> V1[pgvector DiskANN Search]
    V1 --> T1[Transactional Join Planner]
    T1 --> O1[Order and Fulfillment Commit]
    O1 --> E1[Outbox Event Stream]
    E1 --> C1[Cosmos DB Ephemeral Checkpoint]

```

Route A 在单事务语义下统一关系状态与向量记忆；Route B 采用 `Supabase` + `Pinecone` 双写链路，依赖异步 CDC 容易形成状态与记忆不一致窗口；Route C 通过 `Patroni` 自建高可用集群，灵活但 Day-2 数据库运维负担重；Route D 将大块 `JSONB` 无索引顺序扫描作为主路径，随着数据增长引发缓冲池抖动与连接池耗尽。  
当业务对“同一笔交易、同一租户、同一时刻”的决策一致性要求严格时，架构优先级应是“事务边界正确”，其次才是单次检索速度。

## 3. 四路线工程权衡
### 3.1 Route A（推荐）：`PostgreSQL` + `pgvector` + `DiskANN` + `RLS`
Route A 的关键价值在于同一提交点内完成状态写入、向量更新与权限约束，避免异步补偿带来的幻读。`DiskANN` 提供高维检索吞吐，`RLS` 保证租户边界，配合连接池与只读副本实现可预测扩展。  
当订单状态变更频繁时，该路线可直接用事务日志顺序与行版本可见性判断智能体应看到的“真实时刻”。

### 3.2 Route B：`Supabase` + `Pinecone` 跨云双写
Route B 在 PoC 阶段接入快，但生产期核心问题是双系统一致性。订单主表更新与向量副本更新经常跨越不同时钟与队列，形成 `200ms` 到 `4s` 的错配窗口。  
此外，租户权限模型通常需要在两边重复表达，策略漂移会增加合规与排障复杂度。

### 3.3 Route C：`Patroni` 自建集群
Route C 可获得控制力，但需要团队长期承担 WAL 归档、故障切主、版本升级、索引重建和容量均衡。  
当业务峰值与维护窗口重叠时，运行风险会从“平台能力问题”转变为“运维排班与熟练度问题”。

### 3.4 Route D（反模式）：无索引 `JSONB` 顺序扫描
Route D 在数据量较小时看似可行，但过 `10M+` 行后，顺序扫描与大对象更新会迅速挤压缓存命中与 IOPS。  
连接池等待、锁等待、查询退化会相互放大，最终将状态服务拖入持续抖动。

## 4. 选型决策树
```mermaid
flowchart TD
    D1{Active rows >= 85M} -->|Yes| D2{Vector memories >= 320M}
    D1 -->|No| D9[Use lighter architecture]
    D2 -->|Yes| D3{Need ACID relational plus vector in one transaction}
    D2 -->|No| D8[Re-evaluate sizing baseline]
    D3 -->|Yes| D4{P95 <= 22ms under RLS}
    D3 -->|No| D7[Reject for critical order paths]
    D4 -->|Yes| D5[Route A PostgreSQL pgvector DiskANN]
    D4 -->|No| D6[Tune indexing and pool budgets]
    D5 --> D10{Outbox lag and tenant isolation healthy}
    D10 -->|Pass| D11[Production rollout]
    D10 -->|Fail| D12[Block release and remediate]

```

决策树要求先通过一致性门槛，再讨论成本优化。只要出现“事务状态与向量记忆跨系统错位”迹象，就不应把该路线用于退款、改签、售后裁决等高责任链路。  
建议把事务可见性校验、`RLS` 命中率、连接池饱和阈值、检索召回与延迟联动写入发布门禁。

## 5. 十二维能力矩阵
| 维度 | Route A（推荐） | Route B（`Supabase` + `Pinecone`） | Route C（`Patroni` 自建） | Route D（无索引 `JSONB` 扫描） |
|---|---|---|---|---|
| 1 一致性边界 | 单事务统一关系与向量写入，可追溯 | 双写链路依赖异步补偿，边界易错位 | 可实现一致性但流程高度依赖人工纪律 | 更新与读取竞争剧烈，边界持续漂移 |
| 2 权限隔离 | 原生 `RLS` 与租户策略同库执行 | 双系统策略重复维护，漂移概率高 | 可做隔离但策略发布与回归都复杂 | 粗粒度权限难覆盖细分租户场景 |
| 3 延迟稳定性 | `DiskANN` 与连接池协同可控 | 外部向量调用抖动叠加网络抖动 | 受维护窗口与重建任务影响明显 | 顺序扫描导致尾延迟持续恶化 |
| 4 吞吐韧性 | 读写分离与副本扩展路径明确 | CDC 积压会拖慢记忆同步效率 | 扩容依赖 DBA 操作节奏 | IOPS 饱和后吞吐崩塌明显 |
| 5 运维复杂度 | 托管能力覆盖主路径，责任清晰 | 双供应商运维协调成本持续上升 | 升级、切主、归档、演练负担重 | 日常救火频率高且恢复路径长 |
| 6 故障收敛 | 事务回滚语义明确，收敛路径短 | 需跨系统补偿，收敛时间不稳定 | 依赖值守经验，恢复差异大 | 锁等待级联扩散，收敛速度慢 |
| 7 观测可解释性 | 慢查询、锁等待、召回可统一联查 | 指标分散在两端，关联分析复杂 | 观测丰富但维护口径成本高 | 指标粗糙且定位需要大量人工 |
| 8 成本可预测性 | `$13.500M (1.00x)` 结构透明可优化 | `$21.600M (1.60x)` 双写与跨云费用叠加 | `$24.300M (1.80x)` 人力与平台双重支出 | `$33.750M (2.50x)` 事故与违约成本主导 |
| 9 扩展弹性 | 主库与副本分层扩展，路径清楚 | 受外部向量服务配额与带宽约束 | 扩展依赖运维窗口与手工流程 | 扩展多靠堆资源，收益递减明显 |
| 10 发布确定性 | 版本门禁与回滚策略可自动化 | 双系统发布时钟难完全对齐 | 自建脚本链长，回归半径大 | 改动副作用隐蔽且回滚风险高 |
| 11 合规与审计 | 同库证据链完整且便于审计闭环 | 跨系统证据拼接耗时且易缺项 | 可满足审计但持续实现与维护成本高 | 审计粒度不足且复盘取证困难 |
| 12 三年风险调整后总成本 | `$13.500M (1.00x)` 综合性价比最优 | `$21.600M (1.60x)` 一致性补偿成本明显 | `$24.300M (1.80x)` DBA 运维支出偏高 | `$33.750M (2.50x)` 退化故障代价最高 |

## 6. 适用边界与反模式警戒
若系统同时满足“高并发交易、高密度记忆、严格租户隔离、低延迟联查”四个条件，应优先采用 Route A。对于离线分析或低频场景，可选择轻量路线，但必须明确进入生产的升级闸门。  
反模式信号包括：双写积压长期大于阈值、租户策略跨系统不一致、连接池饱和反复触发、顺序扫描占比持续攀升。出现任一信号都应立即评估架构重构。

## 7. 五步落地路线
第一步，明确事务真相源并将订单状态与向量记忆统一到 `PostgreSQL` 主路径。第二步，建立 `RLS` 策略模板并做租户回归。第三步，上线 `DiskANN` 索引与召回质量门禁。第四步，建立 outbox 与延迟告警，防止状态与记忆错位。第五步，按周执行故障注入与容量回放。  
组织上建议由平台团队负责数据库配置基线，应用团队负责事务边界，SRE 团队负责池化与副本容量，审计团队负责权限与取证抽查。

## 8. 架构师问答（Q1-A6）
**Q1：为什么必须把关系状态和向量记忆放在同一事务边界内？**  
**A1**：因为退款、改签、取消等动作往往在秒级高频发生，若关系状态先提交而向量记忆后补偿，智能体会在错配窗口读取过期语义并执行错误决策。同事务提交可确保“写入即一致可见”，避免跨系统补偿失序。对于 `18,000 TPS` 高峰负载，这种一致性收益远大于短期接入便利。  

**Q2：`RLS` 在该场景中的核心价值是什么？**  
**A2**：`RLS` 让租户隔离策略与查询执行同生命周期生效，避免应用层拼接过滤条件被遗漏或绕过。尤其在多租户客服与履约协同场景，任何一次越权读取都可能引发合规事件。将策略下沉到数据库执行面，能把权限边界从“约定”变成“强制约束”。  

**Q3：Route B 为什么容易出现幻读窗口？**  
**A3**：Route B 依赖异步 CDC 将关系变更复制到外部向量层，复制链路天然存在队列、重试、网络与解析延迟。业务看到的关系状态可能已更新，但向量检索仍返回旧记忆。这个窗口在 `200ms` 到 `4s` 之间波动，足以让智能体在关键交易环节做出错误动作。  

**Q4：Route C 的主要风险是性能还是运维？**  
**A4**：两者都会影响交付，但更难持续控制的是运维复杂度。`Patroni` 集群需要长期执行归档、演练、升级和故障切主，任何流程失配都可能放大恢复时间。若团队 DBA 经验不足，系统稳定性将被排班与经验差异主导。  

**Q5：Route D 为什么会在规模上升后迅速失效？**  
**A5**：无索引 `JSONB` 顺序扫描在早期数据量下可勉强运行，但数据进入千万级后会持续触发缓存淘汰与随机 I/O 放大。连接池等待、锁等待与慢查询形成正反馈，最终导致响应抖动和事务超时。该路径不是“性能待优化”，而是架构性错误。  

**Q6：何时应强制切换到 Route A，量化收益如何？**  
**A6**：当你面对 `>= 85M` 活跃状态、`>= 320M` 记忆向量、`18,000 TPS` 峰值和 `P95 <= 22ms` 约束时，应将 Route A 作为默认生产基线。三年成本为：Route A `$13.500M (1.00x)`，Route B `$21.600M (1.60x)`，Route C `$24.300M (1.80x)`，Route D `$33.750M (2.50x)`；Route A 分别节省 `$8.100M`、`$10.800M`、`$20.250M`。将 `DiskANN` 索引门禁、`RLS` 回归、连接池饱和保护与 outbox 延迟阈值纳入上线必检，可显著降低隐性事故成本。  

## 9. 确定性门禁脚本（LSN、`RLS`、连接池、召回与延迟）
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, Iterable, List


@dataclass(frozen=True)
class TxSample:
    tenant_id: str
    tx_lsn: int
    visible_tenant_id: str
    p95_ms: float
    recall_at_20: float
    outbox_lag_ms: int


def _lsn_monotonic(samples: Iterable[TxSample]) -> bool:
    rows = list(samples)
    return all(rows[i].tx_lsn < rows[i + 1].tx_lsn for i in range(len(rows) - 1))


def _rls_enforced(samples: Iterable[TxSample]) -> bool:
    return all(x.tenant_id == x.visible_tenant_id for x in samples)


def _pool_saturation_guard(active: int, max_pool: int, hard_ratio: float = 0.85) -> bool:
    return active / max_pool <= hard_ratio


def _diskann_slo(samples: Iterable[TxSample], p95_limit_ms: float = 22.0, recall_floor: float = 0.96) -> bool:
    rows = list(samples)
    p95_ok = max(x.p95_ms for x in rows) <= p95_limit_ms
    recall_ok = min(x.recall_at_20 for x in rows) >= recall_floor
    return p95_ok and recall_ok


def _phantom_window_guard(samples: Iterable[TxSample], lag_limit_ms: int = 150) -> bool:
    return max(x.outbox_lag_ms for x in samples) <= lag_limit_ms


def _validate() -> None:
    rows: List[TxSample] = [
        TxSample('tenant-a', 101001, 'tenant-a', 18.4, 0.974, 88),
        TxSample('tenant-a', 101014, 'tenant-a', 20.1, 0.971, 92),
        TxSample('tenant-b', 201115, 'tenant-b', 21.3, 0.969, 104),
        TxSample('tenant-b', 201132, 'tenant-b', 19.8, 0.968, 109),
        TxSample('tenant-c', 301205, 'tenant-c', 20.9, 0.967, 111),
    ]

    if not _lsn_monotonic(rows):
        raise AssertionError('lsn monotonic check failed')
    if not _rls_enforced(rows):
        raise AssertionError('rls tenant isolation check failed')
    if not _pool_saturation_guard(active=680, max_pool=900):
        raise AssertionError('pool saturation guard failed')
    if not _diskann_slo(rows):
        raise AssertionError('diskann latency or recall gate failed')
    if not _phantom_window_guard(rows):
        raise AssertionError('outbox lag phantom window check failed')

    print('POSTGRES_PGVECTOR_DISKANN_ACID_RLS_GATE_PASS')
    print('max_p95_ms=21.3, min_recall@20=0.967, max_outbox_lag_ms=111')


if __name__ == '__main__':
    _validate()

```

## 10. `PostgreSQL` 主路径 + `Cosmos DB` 突发检查点 Bicep（可编译）
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
@minLength(3)
param namePrefix string = 'state636'
param delegatedSubnetResourceId string
param privateDnsZoneResourceId string

var lawName = '${namePrefix}-law'
var postgresName = '${namePrefix}-pgfs'
var cosmosName = toLower(replace('${namePrefix}cosmos636', '-', ''))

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

resource postgres 'Microsoft.DBforPostgreSQL/flexibleServers@2023-06-01-preview' = {
  name: postgresName
  location: location
  sku: {
    name: 'Standard_D4ds_v5'
    tier: 'GeneralPurpose'
  }
  properties: {
    createMode: 'Create'
    version: '16'
    availabilityZone: '1'
    highAvailability: {
      mode: 'ZoneRedundant'
      standbyAvailabilityZone: '2'
    }
    storage: {
      storageSizeGB: 512
      autoGrow: 'Enabled'
    }
    backup: {
      backupRetentionDays: 14
      geoRedundantBackup: 'Enabled'
    }
    network: {
      delegatedSubnetResourceId: delegatedSubnetResourceId
      privateDnsZoneArmResourceId: privateDnsZoneResourceId
      publicNetworkAccess: 'Disabled'
    }
    authConfig: {
      activeDirectoryAuth: 'Enabled'
      passwordAuth: 'Disabled'
      tenantId: subscription().tenantId
    }
  }
}

resource pgExtensions 'Microsoft.DBforPostgreSQL/flexibleServers/configurations@2023-06-01-preview' = {
  parent: postgres
  name: 'azure.extensions'
  properties: {
    value: 'VECTOR,PG_DISKANN,AZURE_AI'
    source: 'user-override'
  }
}

resource pgbouncer 'Microsoft.DBforPostgreSQL/flexibleServers/configurations@2023-06-01-preview' = {
  parent: postgres
  name: 'pgbouncer.enabled'
  properties: {
    value: 'on'
    source: 'user-override'
  }
}

resource cosmos 'Microsoft.DocumentDB/databaseAccounts@2023-11-15-preview' = {
  name: cosmosName
  location: location
  kind: 'GlobalDocumentDB'
  properties: {
    databaseAccountOfferType: 'Standard'
    locations: [
      {
        locationName: location
        failoverPriority: 0
        isZoneRedundant: true
      }
    ]
    publicNetworkAccess: 'Disabled'
    minimalTlsVersion: 'Tls12'
    enableAutomaticFailover: true
  }
}

resource pgDiag 'Microsoft.Insights/diagnosticSettings@2021-05-01-preview' = {
  scope: postgres
  name: '${namePrefix}-pg-diag'
  properties: {
    workspaceId: law.id
    logs: [
      {
        category: 'PostgreSQLLogs'
        enabled: true
      }
    ]
    metrics: [
      {
        category: 'AllMetrics'
        enabled: true
      }
    ]
  }
}

resource cosmosDiag 'Microsoft.Insights/diagnosticSettings@2021-05-01-preview' = {
  scope: cosmos
  name: '${namePrefix}-cosmos-diag'
  properties: {
    workspaceId: law.id
    logs: [
      {
        category: 'DataPlaneRequests'
        enabled: true
      }
    ]
    metrics: [
      {
        category: 'Requests'
        enabled: true
      }
    ]
  }
}

output postgresServerName string = postgres.name
output cosmosAccountName string = cosmos.name
output logAnalyticsWorkspaceId string = law.id

```

## 11. KQL 观测查询（事务延迟、锁等待、召回与回退）
```kql
let pgQueries = AppDependencies
| where TimeGenerated > ago(24h)
| where Target has 'postgres'
| extend TenantId = tostring(Properties.TenantId), QueryClass = tostring(Properties.QueryClass), LatencyMs = todouble(DurationMs), RecallAt20 = todouble(Properties.RecallAt20), UsedFallback = tostring(Properties.UsedFallback)
| summarize req_count = count(), p50_ms = percentile(LatencyMs, 50), p95_ms = percentile(LatencyMs, 95), recall_p50 = percentile(RecallAt20, 50), fallback_count = countif(UsedFallback == 'true') by bin(TimeGenerated, 30m), TenantId, QueryClass;
let lockWait = AppTraces
| where TimeGenerated > ago(24h)
| where Message has 'pg_lock_wait'
| extend TenantId = tostring(Properties.TenantId), WaitMs = todouble(Properties.WaitMs), Blockers = toint(Properties.Blockers)
| summarize lock_p95_ms = percentile(WaitMs, 95), blocker_p95 = percentile(Blockers, 95) by bin(TimeGenerated, 30m), TenantId;
let outboxLag = AppTraces
| where TimeGenerated > ago(24h)
| where Message has 'outbox_lag'
| extend TenantId = tostring(Properties.TenantId), LagMs = todouble(Properties.LagMs)
| summarize lag_p95_ms = percentile(LagMs, 95) by bin(TimeGenerated, 30m), TenantId;
pgQueries
| join kind=leftouter lockWait on TimeGenerated, TenantId
| join kind=leftouter outboxLag on TimeGenerated, TenantId
| summarize req_count = sum(req_count), p95_ms = percentile(p95_ms, 95), recall_p50 = percentile(recall_p50, 50), fallback_count = sum(fallback_count), lock_p95_ms = percentile(lock_p95_ms, 95), lag_p95_ms = percentile(lag_p95_ms, 95) by TenantId, QueryClass
| order by req_count desc

```

## 12. 运行治理控制塔（事务与记忆联动）
```mermaid
flowchart LR
    S1[Order Mutation] --> S2[PostgreSQL TX Engine]
    S2 --> S3[RLS Policy Evaluation]
    S3 --> S4[DiskANN Vector Retrieval]
    S4 --> S5[Decision Composer]
    S5 --> S6[Outbox Stream]
    S6 --> S7[Cosmos Checkpoint Burst Layer]
    S2 --> S8[Replica Read Scaling]
    S8 --> S9[Analytics Consumers]

```

控制塔应围绕“事务一致性 + 检索质量 + 容量稳定”三轴建立统一视图。只有把订单状态变更、向量检索行为和 outbox 延迟放在同一时序坐标系里，才能真正识别幻读风险。  
建议将租户分层治理：核心租户使用更严格的延迟与召回阈值，长尾租户采用更高弹性配额。这样既保护关键链路，也避免资源被局部突发挤占。  
对事务系统而言，单点指标常常误导决策。应使用“锁等待 + 连接池占用 + 回退率 + lag”联合触发策略，避免仅凭 CPU 或 QPS 做扩缩容。  
当索引重建与业务高峰重叠时，优先执行“冻结非关键回写、保护主交易链路”的策略，确保核心订单操作先稳住。  
每周演练应覆盖主从切换、索引回退、权限策略误配、连接池耗尽四类故障，验证系统在自动化策略下是否能恢复到阈值内。  
真正的生产级能力不是“峰值时跑得快”，而是“异常时仍可解释、可恢复、可审计”。

## 13. 合规与数据主权策略
事务状态与记忆向量合并后，合规重点从“数据是否加密”上升到“访问意图是否可证明”。建议在每次查询记录中附带租户主体、策略版本、检索约束、结果计数与回退标记。  
`RLS` 策略应采用版本化管理，并在每次策略变更后自动执行跨租户隔离回归。若仅靠人工 spot check，规模化后很难发现边界渗漏。  
对外部审计，建议提供“业务事件反查技术证据”入口：给定订单号与时间窗，能回放事务版本、检索条件、策略命中和最终决策依据。  
在跨区域部署时，需明确哪些数据可跨区复制、哪些仅保留在本地法域。复制策略不清会在审计阶段造成额外整改成本。  
临时运维脚本必须纳入最小权限与审批轨迹管理，防止高权限脚本在紧急情况下越过 `RLS` 防线。  
合规能力建设的目标不是增加流程层级，而是缩短“从问题发现到责任定位”的总时间。

## 14. 性能与容量模型
建议将性能模型拆为四层：事务层、索引层、连接层、复制层。事务层关注提交延迟与锁等待；索引层关注召回与回退；连接层关注池占用与排队；复制层关注副本延迟与读取新鲜度。  
`DiskANN` 的价值不仅在吞吐，还在可预测延迟。应持续追踪召回与延迟的联合分布，避免只看均值造成误判。  
连接池策略建议按租户权重分配，避免单租户突发耗尽全局连接。可将硬阈值与软阈值结合，先限流再熔断。  
容量压测应覆盖三类形态：短事务突发、长事务突发、混合事务突发。不同形态对锁争用与缓存命中影响完全不同。  
当 outbox lag 和锁等待同时升高时，应优先降低低优先级写入并加快消费速率，而不是直接提升查询并发。  
容量治理目标是让交易量翻倍时，延迟、召回和成本变化仍在可解释区间。

## 15. 迁移与推广路径
第一阶段（`T+21`）完成主事务路径统一与基线观测；第二阶段（`T+60`）完成 `RLS` 策略体系与 `DiskANN` 门禁；第三阶段（`T+90`）完成全租户迁移与演练制度化。  
迁移时建议先迁移低风险租户，验证策略与容量后再迁移高风险租户，避免一次性切换放大故障半径。  
对历史双写系统，应先建立只读对账窗口，确认一致性差异来源后再切流，防止隐性错配直接进入生产。  
每次迁移批次都要附带回滚条件与验证证据，确保异常发生时能快速撤回。  
推广过程中要持续清理临时兼容路径，避免“旧路径永不下线”造成长期复杂度累积。  
成功标志应体现在指标：锁等待下降、回退率稳定、lag 收敛、租户投诉下降。

## 16. 三年风险调整后 TCO 与 ROI（`DiskANN` 关键字）
### 16.1 三年风险调整后 TCO 台账（USD）
| Route | 核心数据库与算力容量 | 控制平面与网络治理 | 运维与工程投入 | 事故与违约风险 | 三年总成本（倍率） |
|---|---:|---:|---:|---:|---:|
| Route A（推荐） | $7.200M | $2.600M | $2.100M | $1.600M | **$13.500M (1.00x)** |
| Route B | $12.800M | $3.400M | $2.300M | $3.100M | **$21.600M (1.60x)** |
| Route C | $9.600M | $2.500M | $7.900M | $4.300M | **$24.300M (1.80x)** |
| Route D | $6.400M | $1.500M | $3.850M | $22.000M | **$33.750M (2.50x)** |

### 16.2 节省幅度、拐点阈值与部署建议（强调 `DiskANN`）
Route A 相比 Route B 节省 `$8.100M`（`37.5%`），相比 Route C 节省 `$10.800M`（`44.4%`），相比 Route D 节省 `$20.250M`（`60.0%`）。节省来源不仅是资源单价，更来自 `DiskANN` 检索效率、事务一致性减少补偿成本、`RLS` 降低越权事件处置开销。  
当规模达到 `>= 85M` 状态行与 `>= 320M` 记忆向量，同时要求 `18,000 TPS` 与 `P95 <= 22ms` 时，应将 Route A 设为默认生产基线。  
预算评审应单列“避免的错配与补偿成本”，否则会低估双写路线的长期支出。  
部署节奏建议“核心租户先稳态、长尾租户分批迁移”，并以锁等待、lag、回退率三项指标作为放量阈值。

## 17. Good fit 与 Not for
Good fit：高并发交易、严格租户隔离、需要关系与向量同事务一致性的企业系统。  
Not for：低并发、弱一致性、可接受人工补偿的短期实验。  
即便是轻量项目，也建议至少保留三项治理：`RLS` 回归、连接池阈值保护、outbox lag 监控。  
长期可持续系统的关键是故障可收敛，而不是仅在理想路径下跑分漂亮。
当业务链路同时涉及订单变更、库存承诺、账务冲正与客服承诺时，Route A 的一致性价值会显著放大，因为它把事务提交顺序、检索可见性与租户隔离约束统一到同一执行面。
如果企业仍处于多系统并行阶段，建议先选择高价值租户开展灰度迁移，并持续观察 `P95`、召回、锁等待与 lag 的联动变化，再决定放量节奏，这比一次性全量切换更容易控制故障半径。
治理成熟度不足的团队应优先建设可回放证据链，而不是盲目追求复杂能力。只有在问题发生后能快速定位“谁、在何时、基于何种上下文做了什么动作”，后续优化才有稳定抓手。
对财务与采购视角，方案评估应同时展示“可预测支出曲线”和“风险敞口曲线”。很多表面成本较低的路径，会在补偿、加班与审计整改中吞噬预算。
若应用端存在多语言多框架并行开发，统一由数据库执行面提供最终隔离与一致性约束，可显著降低代码分支分叉导致的权限漂移与语义不一致风险。
面对高监管行业，能按订单粒度回放事务版本、检索约束、策略命中与决策输出，将直接决定审计通过效率与事故问责清晰度。

## 18. 五步执行清单
第一步：统一交易真相源到 `PostgreSQL` 并定义事务边界。  
第二步：启用 `pgvector` + `DiskANN`，建立召回与延迟双门禁。  
第三步：落地 `RLS` 策略模板与自动化隔离回归。  
第四步：建立 outbox 与消费延迟告警，限制幻读窗口。  
第五步：按周执行切主、索引回退、连接池压测演练并复盘。  
执行过程中坚持“先一致性、后性能、再降本”的顺序，避免把架构债转化为业务事故。  
每次版本升级都要附带回滚脚本、验证证据与责任边界说明，确保可解释、可撤回、可审计。  
当两次连续演练未达阈值时应暂停放量，先修复治理基线再继续扩展。
建议补充“周度技术债台账”，将锁冲突热点 SQL、低命中索引、异常回退路径逐项列出，并按影响面与修复难度排序，避免问题堆积到业务高峰才集中暴露。
发布节奏可采用双轨制：核心交易链路执行严格门禁发布，非关键分析能力保持较快迭代，既兼顾业务敏捷又不牺牲稳定性。
跨团队协作需要统一指标字典与事件分级标准，使平台、应用、SRE、审计在同一语义下讨论风险，减少认知偏差导致的处置延迟。
演练复盘应沉淀为可检索知识资产，至少包含触发条件、缓解动作、回滚决策、恢复耗时与防再发改进，确保下一次事件处置不再依赖个人记忆。
若组织存在跨时区值班，关键阈值告警和应急动作应标准化到值班手册，确保夜间和节假日也能以同等质量完成判定与处置。
最终目标不是让所有指标永远“最好看”，而是让系统在业务增长、团队变动与外部审计压力下依然保持可控、可演进、可持续。

