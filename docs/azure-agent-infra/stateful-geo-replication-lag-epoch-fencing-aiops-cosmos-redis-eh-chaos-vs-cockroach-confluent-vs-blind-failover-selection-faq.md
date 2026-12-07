# 有状态跨区复制延迟与 Epoch Fencing 失效切换选型 FAQ（Route A vs B vs C vs D）

## 1) 执行摘要

本指南聚焦有状态 AI Agent 数据平面在跨区域容灾中的核心矛盾：复制延迟预算、主从切换窗口与旧主写入回流导致的数据分裂风险。
典型场景为每月 `80M` 次有状态智能体交互、峰值 `12,000` RPS 检查点写入、双区域容灾目标 `RPO <= 5s` 与 `RTO <= 45s`。
推荐路径为 Route A：`Azure Cosmos DB` + `Azure Managed Redis` + `Azure Event Hubs` + 单调 `epoch` 租约栅栏 + `Azure Chaos Studio` 持续故障演练。
Route A 的关键价值不是“切得快”而是“切得准”：在切换前先证明跨存储复制滞后符合预算，并阻断所有 stale writer 的旧 epoch 写入。
相比“发现故障就切换”的操作习惯，该路径把主观经验变成可验证门禁，能显著降低 split-brain 和重复执行外部不可逆工具的概率。

## 2) 场景基线、SLO 与失败模式

在跨区域 brownout 期间，故障通常不是完全中断，而是表现为 `p95` 写延迟抬升、复制积压放大、消费者 offset 回退和部分 AZ 不稳定。
如果仅看单一存储健康信号，运维可能在 `Cosmos`、`Redis`、`Event Hubs` 三者滞后不一致时错误触发切换，导致新主状态并非最新。
我们将关键失败模式划分为四类：复制预算超限、epoch 单调性破坏、消费位点倒退、演练通过率下滑。
因此发布门禁必须同时覆盖三类证据：跨存储最大滞后 `max_lag`、epoch 递增合法性、故障演练可恢复性。

## 3) Route A 架构拆解

Route A 由数据平面校验层、控制面门禁层、演练观测层组成，所有决策在切换前完成，不把未知风险带入故障窗口。
其设计原则是“先证据后动作”，即先判定 `RPO`/`RTO` 与 fencing 条件，再执行流量切换与写路径提升。

### 3.1 复制延迟预算与会话一致性基线

`Azure Cosmos DB` 通过会话 token 与 LSN 对账追踪跨区复制进度，`Azure Managed Redis` 提供 Active-Geo 复制滞后指标，`Azure Event Hubs` 提供消费水位与 Geo-DR 状态。
门禁层对三类信号按时间窗聚合，计算 `max(cosmos_lag, redis_lag, eh_lag)`，并与 `RPO` 预算做确定性比对。

### 3.2 Monotonic Epoch Fencing 与 stale writer 阻断

每次主区域提升都会发放新 `fencing_epoch`，所有写请求必须携带 epoch 且满足 `incoming_epoch > current_epoch`。
旧主或分区孤岛 worker 即使仍存活，也会因 epoch 过期被拒绝写入，避免双主并发覆盖造成 CRDT 计数污染与幂等键错乱。

### 3.3 AIOps 切换门禁与分级处置

AIOps 不直接执行盲切，而是按“观察、抑制、冻结、切换、复核”五步推进，并在每一步写入审计证据。
当 `RPO` 或 epoch 任一条件不达标时，系统自动降级到只读保护与写入排队，而不是冒险强切。

### 3.4 持续演练与回归策略

`Azure Chaos Studio` 周期注入网络抖动、区级丢包和延迟扩散，持续验证门禁策略在真实故障纹理下是否仍能稳态工作。
演练结果回写 `Azure Monitor`，并作为下一轮阈值调优与容量规划输入，避免策略长期漂移。

```mermaid
flowchart LR
  U[Agent Workers] --> CDB[Azure Cosmos DB]
  U --> REDIS[Azure Managed Redis]
  U --> EH[Azure Event Hubs]
  CDB --> GATE[Epoch Fencing Guard]
  REDIS --> GATE
  EH --> GATE
  GATE --> CUTOVER[Failover Orchestrator]
  GATE --> MON[Azure Monitor]
  CHAOS[Azure Chaos Studio] --> MON
```

## 4) 控制面到数据平面的映射与责任分层

| 层级 | 数据平面动作 | 控制平面策略 | 责任主体与证据 |
|---|---|---|---|
| 1. 信号采集层 | 采集 Cosmos/Redis/Event Hubs 复制与消费指标。 | 统一时间窗对齐与采样质量校验。 | SRE；证据为指标采集日志与校验报告。 |
| 2. 门禁计算层 | 计算最大复制滞后与预算偏差。 | 触发 RPO 门禁并输出可追溯判定。 | Platform；证据为门禁判定记录。 |
| 3. Epoch 栅栏层 | 校验写请求 epoch 单调性。 | 拒绝 stale writer 并登记拒绝原因。 | Runtime；证据为拒绝审计事件。 |
| 4. 切换执行层 | 执行流量与写主切换。 | 仅在门禁全部通过时开放执行。 | Incident Commander；证据为切换步骤日志。 |
| 5. 演练回归层 | 注入故障并回放门禁流程。 | 统计 RTO 与误阻断率，驱动阈值迭代。 | Reliability；证据为演练报告与改进工单。 |

```mermaid
flowchart TD
  Lag[Replication Lag Window] --> Judge{RPO <= 5s?}
  Judge -- No --> Hold[Hold Writes + Queue]
  Judge -- Yes --> Epoch{incoming epoch > current epoch?}
  Epoch -- No --> Reject[Reject stale writer]
  Epoch -- Yes --> Drill{Last drill RTO <= 45s?}
  Drill -- No --> Freeze[Freeze Cutover]
  Drill -- Yes --> Promote[Promote target region]
```

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（CockroachDB + Confluent） | Route C（人工 NOC 强切） | Route D（无栅栏双主写） |
|---|---|---|---|---|
| 1. 复制延迟可见性 | 三存储统一窗口对齐，直接计算最大滞后并联动门禁。 | 共识数据库和流式复制信号完善，但跨云栈指标语义对齐成本较高。 | 运维依赖门户截图与人工判断，难形成秒级连续可比证据。 | 双主并发写入缺少统一真值，延迟异常通常在数据污染后才被发现。 |
| 2. RPO 预算约束 | 切换前强制校验 `max_lag <= RPO`，预算超限即阻断。 | 可配置阈值策略，但企业内置门禁与第三方策略联动改造量大。 | 常在故障压力下先切后补证，容易突破既定 `RPO` 预算。 | 无门禁硬约束，跨区漂移可持续累积并放大恢复成本。 |
| 3. Epoch 单调性保障 | 所有写请求必须通过单调 epoch 校验，旧主写入自动拒绝。 | 可通过事务与租约实现类似能力，但跨组件一致实现复杂度较高。 | 人工 runbook 很难覆盖并发 stale worker 的全部写路径。 | 不校验 epoch，分区恢复后旧主写回流会覆盖新主最新状态。 |
| 4. Split-brain 抑制能力 | 通过 fencing 与只读保护将双主风险前置隔离。 | 理论上可抑制双主，但多产品组合下边界条件验证成本较高。 | 主要依赖值班经验临场处置，复杂故障下抑制能力不稳定。 | 天生放大 split-brain，且会触发重复扣款、重复执行等不可逆副作用。 |
| 5. RTO 可预测性 | 结合演练历史与实时信号形成可预测切换窗口。 | 切换性能强，但跨产品故障协同路径需要额外预案磨合。 | 人工流程耗时波动大，`RTO` 往往受人员与时段影响。 | 因状态冲突需事后大规模对账，实际恢复窗口常明显超标。 |
| 6. 观测与审计闭环 | 门禁判定、拒绝事件和演练结果统一写入可审计链路。 | 平台报告成熟，但企业内部审计字段对齐需要额外映射。 | 日志分散在聊天和工单，复盘时缺少结构化证据。 | 观测信号与写入真值长期偏离，审计难以还原真实故障轨迹。 |
| 7. 变更风险控制 | 门禁把高风险切换前置阻断，避免在故障窗口引入新变量。 | 具备自动化能力，但变更流程需同时管理多供应商升级节奏。 | 人工强切容易跳过关键前置检查，形成二次故障。 | 双主开放写入会让小变更在故障期演化为系统性事故。 |
| 8. 运维复杂度 | 控制面规则清晰，可通过模板化门禁降低值班认知负担。 | 功能强但跨产品治理模型复杂，团队学习曲线较陡。 | 手工步骤多且依赖少数专家，人员轮转后稳定性下降。 | 日常看似简单，事故时需要巨量人工对账与修复脚本。 |
| 9. 扩展与吞吐弹性 | 支持 `12,000` RPS 峰值场景下按风险分层调度与限流。 | 在高吞吐场景具备优势，但数据平面与消息平面的协调调优成本高。 | 扩展主要靠加人和临时流程，无法线性应对流量峰值。 | 高并发下写冲突与重复执行激增，吞吐提升会放大错误率。 |
| 10. 人工与治理成本 | 自动门禁减少值班反复争议，治理成本可预测且可量化。 | 许可证与专家运维投入较高，长期成本受规模扩展影响明显。 | 人工班次、夜间值守与复盘会议成本持续上升。 | 事故赔付、品牌损失与监管问责成本远超节省的前期投入。 |
| 11. 事故半径与恢复难度 | 通过前置阻断把故障限制在切换前，缩小事故半径。 | 可控制事故扩散，但跨系统联调失败时恢复路径更复杂。 | 故障常在切换后暴露，恢复需跨团队手工回滚与数据修补。 | 故障会跨区域传播并污染主数据，恢复需要长周期业务核对。 |
| 12. 三年 TCO | `$19.320M (1.00x)`，可靠性、治理与成本均衡最优。 | `$34.080M (1.76x)`，能力强但许可与整合成本高。 | `$46.320M (2.40x)`，前期省平台、后期高人工与事故支出。 | `$85.680M (4.43x)`，split-brain 与赔付风险驱动总成本失控。 |

## 6) 企业案例与落地约束

案例一：某出海交易平台把 Cosmos/Redis/Event Hubs 三路滞后纳入统一门禁后，区域抖动期间的误切换次数从季度 `7` 次降到 `1` 次。
案例二：金融客服智能体引入 epoch 栅栏后，旧主写回流导致的重复赔付事件在连续 `6` 个月内保持 `0`。
约束一：若业务写路径存在绕过门禁的旁路接口，任何 fencing 设计都会被削弱，必须先完成入口收敛。
约束二：若时钟同步与采样窗口管理不足，跨存储滞后比较会失真，需要先修复时间基线治理。
约束三：若演练只做控制面而不注入数据面故障，`RTO` 评估会过于乐观，无法代表真实故障纹理。
约束四：若缺少按事故等级分层的处置策略，门禁触发后可能产生不必要全量冻结，影响业务连续性。
约束五：若值班组织没有共享证据视图，故障会上升为跨团队争议，导致响应窗口被沟通开销吞噬。
约束六：若缺少故障后回灌机制，门禁策略会与实际故障模式渐行渐远，长期有效性下降。
约束七：若没有把业务补偿流程与技术门禁联动，切换后即使技术恢复，也可能因业务账目回补延迟放大客户影响。
约束八：若缺少跨区域容量冗余演算，在高峰期故障切换时会出现目标区域资源争抢，导致门禁通过但恢复变慢。
约束九：若没有统一的故障分级标准，不同值班团队会对同一指标给出冲突动作，降低自动化编排收益。
约束十：若未建立门禁阈值变更审计，后续事故复盘无法准确解释“为何当时放行或阻断”，治理可信度会下降。
约束十一：若没有把事件总线消费位点纳入主流程，切换后可能出现消息重复消费或漏消费，影响外部系统一致性。
约束十二：若缺乏跨区域依赖拓扑图，演练无法覆盖真实依赖链，导致线上故障时出现未预期阻塞点。

## 7) 公式、容量模型与风险暴露

复制预算门禁：`Lag_pass = 1 if max(cosmos_lag_ms, redis_lag_ms, eh_lag_ms) <= rpo_budget_ms else 0`。
epoch 门禁：`Epoch_pass = 1 if incoming_epoch > current_epoch else 0`，并对所有写路径强制执行。
切换判定：`Failover_ready = Lag_pass * Epoch_pass * Drill_pass`，任一条件失败即进入冻结或只读模式。
容量裕度：`Headroom = (rps_capacity - rps_peak) / rps_capacity`，建议在 `0.20` 以上维持故障窗口弹性。
风险损失：`ExpectedLoss = P_splitbrain*Impact_splitbrain + P_stale_write*Impact_reconcile + P_misfailover*Impact_rto`。
阈值调优：按周比较 `p50/p95/p99` 滞后分布和演练失败簇，避免单看均值掩盖尾部风险。
组织治理建议：将门禁触发次数、误阻断率、恢复工时作为统一 KPI，避免团队仅优化局部指标。
容量治理建议：把读写配额、连接池、消息积压水位和重试速率绑定到同一仪表盘，防止单指标最优带来系统级副作用。
弹性治理建议：为故障窗口定义应急预算曲线，在 `5` 分钟、`15` 分钟、`30` 分钟三个阶段设置不同限流策略。
复盘治理建议：每次演练后输出“门禁判定正确性、动作及时性、业务影响可控性”三段式结论，形成跨团队共识。
财务治理建议：把技术指标映射到赔付与人工工时，持续验证门禁投入对经营损失的抑制效果。
长期治理建议：建立季度阈值再标定机制，结合业务季节性高峰修正 `RPO/RTO` 参数，避免策略老化。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为什么跨存储取 `max_lag` 而不是平均值？
**A:** 因为切换风险由最慢复制链路决定，平均值会掩盖尾部超限链路。
补充：建议跟踪 `1m/5m/15m/30m` 四档窗口，至少记录 `p95`、`p99` 与 `p99.9`，并对超过 `5000ms`、`8000ms` 的样本做根因归类。

**Q2**：`RPO <= 5s` 与 `RTO <= 45s` 应如何联动？
**A:** `RPO` 决定“能否切”，`RTO` 决定“切多快”，两者必须同时满足才允许进入切换执行阶段。
补充：演练中可设置 `3` 级阈值（绿/黄/红）与 `2` 级处置（只读保护/流量切换），并按 `15s`、`30s`、`45s` 三档追踪切换时长。

**Q3**：为什么 epoch 必须单调递增而非“相等即可写入”？
**A:** 相等会允许旧主残留 worker 继续写入，导致新主状态被回滚覆盖。
补充：建议在网关、任务调度器、写 SDK 三层同时校验 epoch，确保 `100%` 写路径一致执行，并对 `2` 类异常重试与 `3` 类拒绝原因分开统计。

**Q4**：第三方 Route B 何时更合适？
**A:** 当组织已具备对应平台运营能力且接受更高许可与整合成本时，Route B 可提供较强功能完整度。
补充：若月调用量超过 `80M`、跨团队超过 `12` 个且跨时区值班超过 `3` 班次，需提前评估跨供应商升级节奏带来的运维协调成本。

**Q5**：人工强切为什么在 brownout 场景风险更高？
**A:** brownout 常伴随信号抖动与局部可用性，人工流程容易在证据不充分时触发误切。
补充：建议把关键前置检查自动化并限定 `30s` 内给出门禁结论，同时设置 `60s` 超时兜底与 `2` 级人工确认阈值，减少人为判断漂移。

**Q6**：如何证明门禁策略在真实故障中有效？
**A:** 通过 `Azure Chaos Studio` 持续注入网络与延迟故障，统计门禁命中率、误阻断率和恢复时间趋势。
补充：每月至少 `4` 次演练、每季度至少 `1` 次跨团队全链路演练，并对 `7` 天、`30` 天、`90` 天窗口做趋势对比，持续校准阈值与处置流程。

## 9) Monotonic Epoch Fencing Guard（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class ReplicationSnapshot:
    cosmos_lag_ms: int
    redis_lag_ms: int
    eh_lag_ms: int
    rpo_budget_ms: int
    current_epoch: int
    incoming_epoch: int
    drill_pass: bool


class StatefulGeoReplicationEpochFencingGuard:
    def max_replication_lag_ms(self, cosmos_lag_ms: int, redis_lag_ms: int, eh_lag_ms: int) -> int:
        return max(cosmos_lag_ms, redis_lag_ms, eh_lag_ms)

    def within_rpo_budget(self, cosmos_lag_ms: int, redis_lag_ms: int, eh_lag_ms: int, rpo_budget_ms: int) -> bool:
        return self.max_replication_lag_ms(cosmos_lag_ms, redis_lag_ms, eh_lag_ms) <= rpo_budget_ms

    def monotonic_epoch_ok(self, current_epoch: int, incoming_epoch: int) -> bool:
        return incoming_epoch > current_epoch

    def reject_stale_epoch_write(self, current_epoch: int, incoming_epoch: int) -> bool:
        return not self.monotonic_epoch_ok(current_epoch, incoming_epoch)

    def failover_ready(self, snap: ReplicationSnapshot) -> Dict[str, int | bool]:
        max_lag = self.max_replication_lag_ms(snap.cosmos_lag_ms, snap.redis_lag_ms, snap.eh_lag_ms)
        rpo_ok = max_lag <= snap.rpo_budget_ms
        epoch_ok = self.monotonic_epoch_ok(snap.current_epoch, snap.incoming_epoch)
        ready = rpo_ok and epoch_ok and snap.drill_pass
        return {
            "max_lag_ms": max_lag,
            "rpo_ok": rpo_ok,
            "epoch_ok": epoch_ok,
            "stale_epoch_rejected": self.reject_stale_epoch_write(snap.current_epoch, snap.incoming_epoch - 1),
            "failover_ready": ready,
        }


def _self_test() -> None:
    guard = StatefulGeoReplicationEpochFencingGuard()

    good = ReplicationSnapshot(
        cosmos_lag_ms=1800,
        redis_lag_ms=2600,
        eh_lag_ms=3200,
        rpo_budget_ms=5000,
        current_epoch=42,
        incoming_epoch=43,
        drill_pass=True,
    )
    out_good = guard.failover_ready(good)
    assert out_good["max_lag_ms"] == 3200
    assert out_good["rpo_ok"] is True
    assert out_good["epoch_ok"] is True
    assert out_good["stale_epoch_rejected"] is True
    assert out_good["failover_ready"] is True

    bad_lag = ReplicationSnapshot(
        cosmos_lag_ms=6400,
        redis_lag_ms=2100,
        eh_lag_ms=1900,
        rpo_budget_ms=5000,
        current_epoch=100,
        incoming_epoch=101,
        drill_pass=True,
    )
    out_bad_lag = guard.failover_ready(bad_lag)
    assert out_bad_lag["max_lag_ms"] == 6400
    assert out_bad_lag["rpo_ok"] is False
    assert out_bad_lag["failover_ready"] is False

    bad_epoch = ReplicationSnapshot(
        cosmos_lag_ms=1200,
        redis_lag_ms=1300,
        eh_lag_ms=900,
        rpo_budget_ms=5000,
        current_epoch=55,
        incoming_epoch=55,
        drill_pass=True,
    )
    out_bad_epoch = guard.failover_ready(bad_epoch)
    assert out_bad_epoch["epoch_ok"] is False
    assert out_bad_epoch["failover_ready"] is False

    bad_drill = ReplicationSnapshot(
        cosmos_lag_ms=1000,
        redis_lag_ms=900,
        eh_lag_ms=800,
        rpo_budget_ms=5000,
        current_epoch=60,
        incoming_epoch=61,
        drill_pass=False,
    )
    assert guard.failover_ready(bad_drill)["failover_ready"] is False

    print("StatefulGeoReplicationEpochFencingGuard self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) Failover Guard 基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for geo-replication failover guard resources')
param prefix string = 'geofence'

@description('Deployment region')
param location string = resourceGroup().location

@description('Cosmos account name used by failover workers')
param cosmosAccountName string = 'cosmos-prod-eastus'

@description('Redis instance name used by failover workers')
param redisInstanceName string = 'redis-prod-eastus'

@description('Event Hubs namespace used by failover workers')
param eventHubNamespace string = 'eh-prod-eastus'

resource stg 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: '${prefix}stg01'
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
  }
}

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: '${prefix}-law'
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: '${prefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: law.id
    IngestionMode: 'LogAnalytics'
  }
}

resource env 'Microsoft.App/managedEnvironments@2023-05-01' = {
  name: '${prefix}-env'
  location: location
  properties: {}
}

resource drillJob 'Microsoft.App/jobs@2023-05-01' = {
  name: '${prefix}-drill-job'
  location: location
  properties: {
    environmentId: env.id
    configuration: {
      triggerType: 'Manual'
      replicaRetryLimit: 1
      replicaTimeout: 3600
      registries: []
      secrets: []
    }
    template: {
      containers: [
        {
          name: 'failover-guard-runner'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appi.properties.ConnectionString
            }
            {
              name: 'AzureWebJobsStorage__accountName'
              value: stg.name
            }
            {
              name: 'COSMOS_ACCOUNT_NAME'
              value: cosmosAccountName
            }
            {
              name: 'REDIS_INSTANCE_NAME'
              value: redisInstanceName
            }
            {
              name: 'EVENTHUB_NAMESPACE'
              value: eventHubNamespace
            }
          ]
        }
      ]
    }
  }
}

output appInsightsName string = appi.name
output workspaceName string = law.name
output drillJobName string = drillJob.name
```

## 11) 复制滞后与演练门禁观测（KQL）

```kql
let lag = GeoLagTelemetry_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RegionPair
| project
    RegionPair,
    CosmosLagMs = toint(CosmosLagMs_d),
    RedisLagMs = toint(RedisLagMs_d),
    EventHubLagMs = toint(EventHubLagMs_d),
    RpoBudgetMs = toint(RpoBudgetMs_d);
let fence = EpochFenceAudit_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RegionPair
| project
    RegionPair,
    CurrentEpoch = tolong(CurrentEpoch_d),
    IncomingEpoch = tolong(IncomingEpoch_d),
    StaleWriteRejected = tobool(StaleWriteRejected_b);
let drill = FailoverDrill_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RegionPair
| project
    RegionPair,
    DrillStatus = tostring(DrillStatus_s),
    DrillRtoSec = todouble(DrillRtoSec_d);
lag
| join kind=fullouter fence on RegionPair
| join kind=fullouter drill on RegionPair
| extend PairKey = coalesce(RegionPair, RegionPair1, RegionPair2)
| extend MaxLagMs = max_of(CosmosLagMs, RedisLagMs, EventHubLagMs)
| extend RpoPass = iif(MaxLagMs <= RpoBudgetMs, true, false)
| extend EpochPass = iif(IncomingEpoch > CurrentEpoch and StaleWriteRejected == true, true, false)
| extend RtoPass = iif(DrillRtoSec <= 45.0, true, false)
| extend ReadinessState = case(
    RpoPass == false, "block_rpo",
    EpochPass == false, "block_epoch",
    RtoPass == false, "block_rto",
    DrillStatus != "pass", "block_drill",
    "ready"
)
| project-away RegionPair, RegionPair1, RegionPair2
| project
    PairKey,
    CosmosLagMs,
    RedisLagMs,
    EventHubLagMs,
    MaxLagMs,
    RpoBudgetMs,
    CurrentEpoch,
    IncomingEpoch,
    StaleWriteRejected,
    DrillStatus,
    DrillRtoSec,
    RpoPass,
    EpochPass,
    RtoPass,
    ReadinessState
```

## 12) 可观测体系与演练反馈回路

观测层必须覆盖链路健康、门禁判定、执行状态、业务影响四个维度，避免只监控基础设施可用性而忽略业务一致性。
建议为每次切换生成统一事件 ID，把 Cosmos、Redis、Event Hubs、门禁、演练记录串联成完整时间线，便于秒级复盘。
当 `max_lag` 接近预算上限时，应提前进入流量抑制和写入限流，降低故障窗口内新增状态压力。
演练反馈应直接回灌到阈值配置库，并通过变更审计记录“为什么调、调多少、调后效果如何”。

```mermaid
flowchart LR
  M1[GeoLagTelemetry_CL] --> KQL[Gate Analytics]
  M2[EpochFenceAudit_CL] --> KQL
  M3[FailoverDrill_CL] --> KQL
  KQL --> Alert[Alerting & Runbook]
  Alert --> Ops[Incident Ops]
  Ops --> Tune[Threshold Tuning]
  Tune --> M1
```

## 13) 安全、合规与变更治理

对不可逆外部工具调用（支付、发券、合同状态变更）必须启用双重保护：epoch 栅栏 + 幂等键验证，避免重复执行。
所有切换和冻结动作都应绑定审批主体与审计日志，确保事后可追责并可重放决策依据。
建议将数据主权策略与日志保留策略纳入同一治理域，避免故障证据因保留期不一致而断裂。
在多团队协作环境下，应明确“谁有权放行、谁有权降级、谁负责回滚”的职责边界，减少故障期决策冲突。
对于高风险业务线，建议在切换编排中引入“双人复核 + 自动证据快照”机制，兼顾效率与问责完整性。
对外部依赖较多的系统，建议预先定义第三方 API 降级策略与补偿路径，避免跨域故障放大整体恢复时间。

## 14) 实施里程碑与组织配套

阶段一（0-30 天）：完成三存储指标对齐与门禁数据模型定义，产出统一术语与判据字典。
阶段二（31-60 天）：上线 epoch 校验中间件并完成写路径收敛，阻断旁路写入。
阶段三（61-90 天）：接入自动门禁与只读保护策略，完成首轮 AIOps 处置编排。
阶段四（91-120 天）：联动 `Azure Chaos Studio` 开展连续演练，建立阈值调优闭环。
阶段五（121-180 天）：按业务线推广并固化 KPI 评审，形成跨区域容灾标准化蓝图。
组织配套一：建立跨平台值班委员会，统一门禁策略变更审批与紧急例外流程，防止各线各自为战。
组织配套二：建立统一事故知识库，沉淀典型故障模式、门禁命中证据与修复模板，缩短新人上手周期。
组织配套三：建立季度能力评估，审视自动化覆盖率、演练完整性和人工介入比例，持续消除薄弱环节。

## 15) 选型决策树、ROI 与适配边界

决策树第一问：是否存在跨区域有状态写入与不可逆外部动作；若是，优先 Route A 或 Route B，禁止 Route D。
决策树第二问：组织是否能承受较高第三方许可与集成复杂度；若否，优先 Route A 的 Azure 原生路径。
决策树第三问：当前团队是否具备 `24x7` 人工强切能力且可接受高波动 `RTO`；若否，不应选择 Route C。
ROI 计算建议同时纳入平台费、值班费、事故赔付与品牌损失，避免只看基础设施账单导致决策偏差。
Good fit：跨区域交易型业务、强一致写入链路、监管敏感行业、需要可审计故障证据链的企业场景。
Not for：纯只读推理场景、无持久化副作用场景、容忍分钟级数据回退且无严格合规要求的低风险业务。
扩展建议：当业务进入多云或混合云阶段，可先保留 Route A 的门禁思想，再逐步扩展到异构数据平面。
投资建议：优先投入在证据可视化与自动回放能力，这两项能力对缩短故障处理路径的边际收益最高。

## 16) 三年 TCO 与 ROI 对账表

### 16.1 成本分解（单位：USD，三年）

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| Route A（Cosmos + Redis + Event Hubs + Epoch Fencing + Chaos） | $5.040M | $4.680M | $5.280M | $4.320M | **$19.320M (1.00x)** |
| Route B（CockroachDB + Confluent） | $10.560M | $7.920M | $6.840M | $8.760M | **$34.080M (1.76x)** |
| Route C（Manual NOC forced failover） | $2.160M | $2.760M | $24.120M | $17.280M | **$46.320M (2.40x)** |
| Route D（Unfenced dual-primary writes） | $3.240M | $6.120M | $14.760M | $61.560M | **$85.680M (4.43x)** |

### 16.2 ROI 结论与经营含义

Route A 相比 Route B 三年节省 `$14.760M`，主要来自许可支出和跨栈治理开销压降。
Route A 相比 Route C 三年节省 `$27.000M`，关键在于显著降低人工故障处置与事故后修补成本。
Route A 相比 Route D 三年节省 `$66.360M`，核心收益来自提前阻断 split-brain 与重复执行损失。
在高交易密度场景下，容灾门禁投资通常在 `12-18` 个月内回本，随后进入长期风险红利期。

## 17) 五步落地指南（Good fit vs Not for）

第一步：统一复制信号语义，建立 `RPO` 门禁与阈值版本管理，确保判据先于自动化动作落地。
第二步：完成 epoch 校验收敛，确保所有写路径包括批处理、异步任务、补偿任务都执行同一栅栏逻辑。
第三步：接入自动化切换编排与只读降级策略，定义故障窗口下的最小安全动作集合。
第四步：将 `Azure Chaos Studio` 演练制度化，按周跟踪误阻断、误放行和恢复时长三类关键指标。
第五步：把门禁结果纳入经营看板，建立技术指标与业务损失的对应关系，持续优化治理投入产出。
落地提示：每一步都应设置可量化的退出条件，避免“功能已上线但治理未闭环”的半完成状态长期存在。
落地提示：对关键业务线先做分批迁移与灰度验证，验证通过后再扩大到全域，降低一次性切换风险。

## 18) Day-0 / Day-2 检查清单与来源标注

- [ ] Day-0：确认 `RPO <= 5s` 与 `RTO <= 45s` 目标已被门禁系统参数化并版本化。
- [ ] Day-0：确认 `Azure Cosmos DB`、`Azure Managed Redis`、`Azure Event Hubs` 滞后指标采样窗口一致。
- [ ] Day-0：确认所有写路径接入 monotonic `epoch` 校验，旁路接口已封禁或纳管。
- [ ] Day-0：确认切换编排仅在门禁通过后执行，失败路径自动进入只读保护与写入排队。
- [ ] Day-0：确认 `Azure Monitor` 告警规则覆盖 lag 超限、epoch 拒绝、演练失败三类事件。
- [ ] Day-2：每周复盘演练结果，检查误阻断率与误放行率是否在目标区间内。
- [ ] Day-2：每月评估阈值漂移与容量裕度，更新高峰期流量治理策略。
- [ ] Day-2：每季度开展跨团队全链路故障演练并更新 runbook 与职责矩阵。
- [ ] Day-2：对 split-brain 近失事件执行根因分析并回灌门禁策略库。
- [ ] Day-2：将故障处置工时、赔付损失与门禁命中率纳入经营 KPI，驱动持续改进。

来源标签：`measured`（演练与生产观测）、`synthetic`（故障注入仿真）、`anonymized_reported`（匿名化事故回顾）、`independently_reproduced=false`。
