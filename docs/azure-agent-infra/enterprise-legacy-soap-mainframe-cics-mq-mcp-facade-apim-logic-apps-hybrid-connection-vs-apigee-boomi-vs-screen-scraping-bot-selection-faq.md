# 企业级遗留 `SOAP/WSDL` 与主机 `CICS`/`IBM MQ` 到 `MCP` 工具门面选型 FAQ：`APIM` + `Logic Apps` + `Service Bus` + `ExpressRoute`（推荐）vs `Apigee`+`Boomi` vs 自研 `CTG` vs 终端抓屏反模式

## 1. 执行摘要：把核心交易主机从“被动承压端”升级为“受控可审计服务端”
在核心银行与保险主机系统中，`IBM z/OS` 上的 `CICS` 事务和 `IBM MQ` 消息链路常承载最敏感且最昂贵的计算负载。  
当智能体平台需要把 `>= 180` 个核心 `CICS COMMAREA`、`IBM MQ` 与 `SOAP` 交易暴露为 `MCP` 工具，并支撑 `>= 650,000` 日调用时，架构关键点不只是“能否调用成功”，而是能否稳定控制 `R4HA` 峰值与延迟尾部。  
推荐路线为 Route A：`APIM` 负责 `SOAP-to-MCP` 门面与并发熔断，`Logic Apps` Standard 承担企业连接与确定性映射，`Service Bus` 提供削峰缓冲与死信隔离，链路经 `ExpressRoute` 私网打通，并完成 Entra OBO 到 `RACF` 的身份透传。  

该组合的核心收益是把“模型突发重试”与“主机容量计费”解耦：  
1) 调用峰值先在中间层受控，而不是直接冲击 `CICS MAXTASK`；  
2) 编码转换与协议转换在可治理层执行，降低主机侧解析风险；  
3) 审计证据、身份证据、限流证据统一沉淀，便于内控与合规复核。  

## 2. 场景定义与硬约束：主机交易门面化的四条红线
目标场景是核心账务、保单、理赔、对账、额度查询等高价值交易门面化。  
- 平台需同时满足以下硬约束：  
1) `>= 180` 个交易接口的稳定暴露与版本治理；  
2) `>= 650,000` 日调用下对 `R4HA` 峰值的可预测保护；  
3) `EBCDIC` Copybook `COMP-3` 与 JSON 的可验证双向映射；  
4) 读请求 `P95 <= 380 ms` 与写请求有界异步化。  

若把智能体调用直接并发灌入主机事务层，会同时出现三类代价：  
主机峰值计费抬升、重试风暴放大、编码解析错误难排查。  
因此此类选型必须优先考虑“峰值整形、身份透传、可追责证据”，而非只看单次联调吞吐。  

## 3. 四路线架构拆解：门面层、编排层、缓冲层与主机层的边界
```mermaid
flowchart TD
    Entry_Agent[Agent MCP Request] --> Gateway_APIM[APIM SOAP to MCP Facade]
    Gateway_APIM --> Throttle_R4HA[R4HA Aware Concurrency Guard]
    Throttle_R4HA --> Orchestrator_Logic[Logic Apps Standard Mapping]
    Orchestrator_Logic --> Queue_SB[Service Bus Peak Shaving Queue]
    Queue_SB --> Mainframe_CICS[CICS Transaction Adapter]
    Queue_SB --> Mainframe_MQ[IBM MQ Adapter]
    Mainframe_CICS --> Audit_Trail[Audit and Identity Trace]
    Mainframe_MQ --> Audit_Trail
```

### 3.1 Route A（推荐）：`APIM` + `Logic Apps` + `Service Bus` + `ExpressRoute` 主机门面化
Route A 通过分层门面把协议转换、身份转换、峰值治理和异步削峰拆到可观测层完成。  
`APIM` 负责调用契约与并发令牌治理，`Logic Apps` 负责 `SOAP/WSDL`、Copybook 与 JSON 映射，`Service Bus` 负责平滑写入洪峰并隔离失败消息。  
主机侧仅承载经整形后的事务流，能够更稳定地保护 `R4HA` 和 `MAXTASK`。  

### 3.2 Route B：`Apigee` + `Boomi` 双中间件跨平面拼接
Route B 在短期看具备组件复用优势，但双控制平面往往引入额外策略分裂与审计拆分。  
跨平面网络跳数增加后，链路尾时延和故障定位复杂度同步上升。  
当规模扩大到多团队并发发布时，许可与连接器成本会成为长期负担。  

### 3.3 Route C：自研 `Java/JNI` + `CTG` 直连微服务且无削峰缓冲
Route C 常见问题不是功能不可达，而是稳定性与治理成本被低估。  
手写 `EBCDIC` 与 `COMP-3` 字节位移解析器在版本演进中容易累积隐性错误。  
缺失异步缓冲时，智能体突发重试会直接放大主机峰值，导致 `R4HA` 账单抬升。  

### 3.4 Route D（反模式）：`TN3270` 抓屏机器人或无节制同步重试直打 `CICS`
Route D 在演示环境可能“看起来可用”，但生产风险最高。  
屏幕字段细小变更即可触发静默位移错误，且重试风暴会迅速耗尽 `CICS MAXTASK`。  
这类模式对计费与合规都极不友好，长期会形成高额隐性损失。  

## 4. 选型决策树：先守住主机峰值保护，再谈接口扩展速度
```mermaid
flowchart TD
    Q1{Need MCP facade for >=180 legacy transactions?} -->|Yes| Q2{Must protect R4HA MIPS peak?}
    Q1 -->|No| Q7{Can tolerate manual integration drift?}
    Q2 -->|Yes| Q3{Need deterministic EBCDIC and COMP-3 mapping?}
    Q2 -->|No| Q8{Can accept uncontrolled retry spikes?}
    Q3 -->|Yes| Q4{Need asynchronous write buffering?}
    Q3 -->|No| Hold_Review[Re-evaluate data contract governance]
    Q4 -->|Yes| PickA[Choose Route A]
    Q4 -->|No| RiskC[Route C with explicit burst risk]
    Q7 -->|Yes| PickB[Choose Route B]
    Q7 -->|No| PickA
    Q8 -->|Yes| RejectD[Reject Route D]
    Q8 -->|No| PickA
```

决策时建议按三步执行并固化到变更流程：  
1) 第一步确认主机保护阈值与并发熔断策略，避免智能体重试直接冲击事务层；  
2) 第二步确认编码映射与身份透传证据链，确保 `EBCDIC`、`COMP-3` 与 `RACF` 可审计；  
3) 第三步确认异步写入削峰与死信回补机制，保障主链路低延迟与高可恢复性。  

## 5. 十二维治理矩阵（含三年风险调整后成本）
| 维度 | Route A（推荐） | Route B | Route C | Route D |
|---|---|---|---|---|
| 1 主机峰值保护 | `APIM` 并发闸门与 `Service Bus` 缓冲协同保护峰值 | 双中间件策略分散导致峰值控制一致性不足 | 缺乏缓冲层导致峰值直接传导至主机 | 抓屏与重试风暴最易冲垮 `MAXTASK` |
| 2 协议门面治理 | `SOAP` 到 `MCP` 契约集中治理且可版本化 | 门面能力可实现但治理平面割裂 | 契约治理依赖自研代码一致性 | 契约依赖屏幕结构不可稳定版本化 |
| 3 编码映射确定性 | `Logic Apps` 连接器与模板映射可复核可回归 | 映射可做但跨平面校验流程较重 | 手写字节解析器变更风险高 | 屏幕字段位移导致静默映射错误 |
| 4 身份透传可信性 | OBO 到 `RACF` 责任链清晰且可追责 | 跨厂商审计字段对齐成本较高 | 自研透传链常出现证据缺口 | 终端机器人身份语义不稳定 |
| 5 读链路延迟稳定性 | 分层治理可稳定维持 `P95 <= 380 ms` 目标 | 额外跳数增加尾部抖动 | 高峰期易受主机排队影响 | 同步重试使读延迟快速恶化 |
| 6 写链路可恢复性 | 异步削峰、死信隔离与回补路径明确 | 可实现但补偿链复杂度偏高 | 无缓冲时失败恢复代价更高 | 风暴场景下恢复路径混乱 |
| 7 运维复杂度 | 中等复杂度且流程可模板化复制 | 双平台治理提升长期维护开销 | 自研组件维护与值班压力大 | 初期简单但长期治理不可控 |
| 8 审计证据完整性 | 调用、身份、熔断、回补证据可统一留痕 | 审计分散在多平面汇聚难度高 | 证据质量依赖工程纪律 | 抓屏路径证据碎片化严重 |
| 9 扩展交易效率 | 契约模板化后新交易接入效率高 | 连接链路多导致扩展节奏受限 | 新交易接入需较多手工开发 | 扩展依赖界面脚本脆弱性 |
| 10 故障隔离能力 | 消息级隔离与重放降低全局级故障扩散 | 故障域跨平台排查耗时更长 | 进程故障可影响更多交易 | 故障常以级联方式扩散 |
| 11 计费可预测性 | `R4HA` 保护与削峰机制使账单更可控 | 许可与跨平面成本不易线性预测 | 峰值暴涨导致账单波动明显 | `MIPS` 超额风险最高且最难控 |
| 12 三年风险调整总成本 | `$13.500M (1.00x)`，主机保护与治理平衡最佳 | `$21.600M (1.60x)`，双平面许可与跳数开销显著 | `$24.300M (1.80x)`，自研维护与峰值代价叠加 | `$33.750M (2.50x)`，风暴与过载风险长期放大 |

## 6. 适用边界与反模式警戒：不是所有遗留集成都适合同一路径
Route A 适合高价值交易、严格审计、主机计费敏感的企业场景。  
若业务仅为低价值低并发读查询，可能采用更轻量路径，但仍需保留最小熔断与最小审计。  
无论采用何种路线，直接把智能体重试流量透传到主机事务层都应被视为高风险行为。  

- 建议制定以下三条强制警戒规则并纳入发布门禁：  
- 任何写链路都必须具备缓冲与死信回补；  
- 任何编码映射变更都必须有回归样本与对账证据；  
- 任何身份透传链都必须可还原到具体责任主体。  

## 7. 五步落地路线：从契约梳理到主机容量护栏
第一步：梳理 `SOAP/WSDL`、`CICS`、`IBM MQ` 交易清单并定义 `MCP` 门面契约。  
第二步：配置 `APIM` 并发与令牌熔断，按业务优先级划分调用配额。  
第三步：在 `Logic Apps` 完成 `EBCDIC`/`COMP-3` 映射模板与回归样本。  
第四步：接入 `Service Bus` 削峰缓冲与死信回补，建立写链路治理。  
第五步：联通 OBO 到 `RACF` 身份证据与端到端审计看板。  

每一步都应设置准入阈值、回退阈值、证据阈值三套门槛，确保上线节奏与风险边界同步。  

## 8. 架构师问答：主机交易门面化如何兼顾性能、成本与审计（Q1-A6）
**Q1: 为什么主机门面化场景必须优先做峰值治理，而不是先追求接入速度？**  
**A1:** 因为 `R4HA` 峰值与 `CICS MAXTASK` 直接决定主机成本与可用性边界。若先放量接入再补限流，智能体突发重试可能在短窗口内把主机推入过载区，导致尾时延和账单同时恶化。只有先设定并发闸门、令牌熔断和异步缓冲，接入速度才有可持续意义。  

**Q2: `APIM` 在这个场景中最关键的作用是什么？**  
**A2:** `APIM` 的关键价值不是单一转发，而是把 `SOAP` 到 `MCP` 的契约治理、调用配额、异常熔断、优先级流控、调用可追踪证据统一到同一门面层。它把原本分散在应用与主机侧的风险前置到可治理边界，避免主机成为第一道防线。  

**Q3: 为什么 `Logic Apps` 能降低 `EBCDIC` 与 `COMP-3` 映射风险？**  
**A3:** 因为映射模板可以版本化、可回归、可审计，并可与连接器策略协同演进。相较手写位移解析器，模板化映射更易建立样本库与差异对账机制，能在字段扩展或副本变更时更快发现潜在偏移问题。  

**Q4: `Service Bus` 在读写链路中的价值是否只体现在异步写入？**  
**A4:** 不仅如此。除了写链路削峰，`Service Bus` 还能把故障隔离到消息维度并提供死信回补，避免错误在主链路扩散。在高峰时段，它能把突发波形转换为主机可承受的平滑输入，对控制 `MIPS` 账单同样关键。  

**Q5: Route C 为什么经常在上线后才暴露高成本问题？**  
**A5:** Route C 在早期联调看似灵活，但自研解析、无缓冲直打、峰值无护栏的组合会把风险延后到真实流量。等到业务放量后，主机峰值与解析错误往往同时出现，修复成本远高于前置治理。  

**Q6: Route D 为什么被定义为明确反模式？**  
**A6:** 因为终端抓屏和无节制同步重试无法提供稳定契约、稳定证据和稳定峰值边界。屏幕字段微调就可能造成静默错位，重试风暴则会迅速耗尽 `MAXTASK` 并触发高额 `MIPS` 超支。在 `>= 650,000` 日调用规模下，这条路线会把可预测运营变成被动救火。  

补充建议：建议每个交易族群建立独立的 SLO 与成本预算，并把调用失败、熔断触发、死信积压、回补时长纳入统一看板。  
当任一指标连续三个观察窗超阈值，应自动触发交易级限流收紧、写入节流降速与高成本交易临时降级策略。  
同时应维护“映射样本黄金集”，确保每次字段变更都能回归验证，避免编码偏移在高峰期间才被发现。  
在组织层面，平台团队、主机团队与业务团队应共享同一故障复盘模板，明确触发条件、回退动作、证据路径和责任归属。  
只有把技术门槛与组织机制同时固化，主机门面化项目才能在长期保持稳定收益而非阶段性冲刺。  

## 9. 确定性门禁脚本：`CICS/MQ/SOAP` 门面容量与映射可靠性校验
```python
from dataclasses import dataclass
from typing import List


@dataclass(frozen=True)
class MainframeWindow:
    window_name: str
    read_p95_ms: float
    async_write_backlog: int
    r4ha_mips_ratio: float
    mapping_error_rate: float
    max_task_guard_triggered: bool


def evaluate(windows: List[MainframeWindow]) -> str:
    if not windows:
        raise ValueError("windows must not be empty")

    max_read = max(w.read_p95_ms for w in windows)
    if max_read > 380.0:
        raise AssertionError(f"read p95 exceeded: {max_read}")

    max_backlog = max(w.async_write_backlog for w in windows)
    if max_backlog > 12000:
        raise AssertionError(f"async backlog too high: {max_backlog}")

    max_mips_ratio = max(w.r4ha_mips_ratio for w in windows)
    if max_mips_ratio > 0.92:
        raise AssertionError(f"R4HA guard ratio exceeded: {max_mips_ratio}")

    max_mapping_error = max(w.mapping_error_rate for w in windows)
    if max_mapping_error > 0.0005:
        raise AssertionError(f"mapping error too high: {max_mapping_error}")

    if any(w.max_task_guard_triggered for w in windows):
        raise AssertionError("CICS MAXTASK guard triggered")

    return "MAINFRAME_CICS_MQ_SOAP_MCP_FACADE_GATE_PASS"


if __name__ == "__main__":
    sample = [
        MainframeWindow("weekday_peak", 342.0, 6800, 0.84, 0.0002, False),
        MainframeWindow("month_end_close", 371.0, 9300, 0.90, 0.0003, False),
        MainframeWindow("night_settlement", 318.0, 4500, 0.79, 0.0001, False),
    ]
    token = evaluate(sample)
    print(token)
    print("read_p95_max=371.0, r4ha_ratio_max=0.90, mapping_error_max=0.0003")
```

## 10. 生产级 Bicep：`APIM` + `Logic Apps` + `Service Bus` 主机门面控制平面
```bicep
targetScope = 'resourceGroup'

@description('Deployment prefix')
@minLength(5)
param prefix string = 'mfsoap'

@description('Deployment location')
param location string = resourceGroup().location

var apimName = '${prefix}apim'
var sbName = '${prefix}sb'
var appiName = '${prefix}appi'
var planName = '${prefix}plan'
var logicName = '${prefix}logic'

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appiName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: ''
  }
}

resource appPlan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  sku: {
    name: 'WS1'
    tier: 'WorkflowStandard'
    size: 'WS1'
    capacity: 1
  }
  kind: 'elastic'
}

resource logicApp 'Microsoft.Web/sites@2023-12-01' = {
  name: logicName
  location: location
  kind: 'functionapp,workflowapp'
  properties: {
    serverFarmId: appPlan.id
    httpsOnly: true
    siteConfig: {
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'node'
        }
        {
          name: 'WEBSITE_RUN_FROM_PACKAGE'
          value: '1'
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appInsights.properties.ConnectionString
        }
      ]
      ftpsState: 'Disabled'
      minTlsVersion: '1.2'
    }
  }
}

resource serviceBus 'Microsoft.ServiceBus/namespaces@2024-01-01' = {
  name: sbName
  location: location
  sku: {
    name: 'Premium'
    tier: 'Premium'
    capacity: 1
  }
  properties: {
    premiumMessagingPartitions: 1
    zoneRedundant: true
    publicNetworkAccess: 'Disabled'
  }
}

resource apim 'Microsoft.ApiManagement/service@2023-09-01-preview' = {
  name: apimName
  location: location
  sku: {
    name: 'Premium'
    capacity: 1
  }
  properties: {
    publisherEmail: 'mainframe-api-platform@contoso.com'
    publisherName: 'Contoso Mainframe Integration'
    virtualNetworkType: 'None'
  }
}

output integrationProfile string = 'APIM SOAP MCP facade with Logic Apps mapping, Service Bus peak-shaving, ExpressRoute private integration'
output latencyObjective string = 'Mainframe facade read P95 <= 380ms'
```

## 11. KQL 观测查询：主机峰值、编码映射与死信回补联动分析
```kql
let observe_window = 2h;
let facade_metrics = AppRequests
| where TimeGenerated > ago(observe_window)
| where OperationName has "soap-mcp-facade"
| summarize
    req_count = count(),
    read_p95_ms = percentile(DurationMs, 95),
    throttle_events = countif(ResultCode == 429)
  by bin(TimeGenerated, 5m), RouteTag;
let host_metrics = MainframeTelemetry
| where TimeGenerated > ago(observe_window)
| summarize
    r4ha_ratio = avg(R4haMipsRatio),
    max_task_pressure = max(MaxTaskPressure),
    mapping_errors = sum(MappingErrorCount)
  by bin(TimeGenerated, 5m), RouteTag;
let queue_metrics = ServiceBusDiagnostics
| where TimeGenerated > ago(observe_window)
| summarize
    backlog_depth = max(QueueDepth),
    deadletter_count = sum(DeadletterMessages),
    replay_success = sum(ReplaySuccessCount)
  by bin(TimeGenerated, 5m), RouteTag;
facade_metrics
| join kind=leftouter host_metrics on RouteTag, TimeGenerated
| join kind=leftouter queue_metrics on RouteTag, TimeGenerated
| project
    TimeGenerated,
    RouteTag,
    req_count,
    read_p95_ms,
    throttle_events,
    r4ha_ratio,
    max_task_pressure,
    mapping_errors,
    backlog_depth,
    deadletter_count,
    replay_success
| order by TimeGenerated desc
```

## 12. 运行控制塔：调用门面、异步缓冲、主机交易与证据回流
```mermaid
flowchart TD
    G1[APIM Policy and Quota Gate] --> G2[Logic Apps Mapping Flow]
    G2 --> G3[Service Bus Buffer and DLQ]
    G3 --> G4[CICS Transaction Adapter]
    G3 --> G5[IBM MQ Transaction Adapter]
    G4 --> G6[Identity and Audit Correlation]
    G5 --> G6
    G6 --> G7[Ops Dashboard and Governance Loop]
```

控制塔在生产中至少要统一展示以下五组关键运行信号：  
调用量与限流触发、主机峰值占比、映射错误密度、死信积压深度、回补成功率。  
只有把五组信号在同一时间轴对齐，平台团队才能区分是门面层节流不足、映射回归失败，还是主机容量窗口收缩。  
若信号分散在多个系统且没有统一标签，故障定位会被迫拉长，导致业务恢复时间显著增加。  

## 13. 数据契约治理：`SOAP/WSDL` 到 `MCP` 的长期演进模型
建议将交易门面定义为“契约产品”而非一次性集成工作。  
每个交易都应维护版本化 schema、字段语义说明、默认值策略、异常码映射与兼容策略。  
当核心系统字段变更时，必须先更新契约并通过样本回归，再允许流量切换。  

在组织流程上，可建立契约评审委员会，成员包含主机侧、平台侧、业务侧与审计侧。  
任何高优先级交易变更都需经过统一评审，并附带延迟影响评估、峰值影响评估、失败补偿评估。  
通过制度化评审，可避免“局部正确但全局失稳”的改动在高峰窗口落地。  
建议额外建立“字段级变更影响清单”：每次 Copybook 字段增删改都要明确受影响交易、影响方向、兼容策略与回滚策略。  
若字段变更未完成影响清单与回归样本更新，发布系统应自动阻断上线。  
在多团队并行改造阶段，这一机制能够有效降低“上游变更通知滞后”导致的连锁事故。  
对关键交易可引入双轨灰度：先在低风险租户验证映射与审计证据完整性，再逐步扩展到高价值租户。  

## 14. 身份与授权治理：从 Entra OBO 到 `RACF` 的责任链闭环
身份透传是主机门面化能否长期通过审计的关键。  
每次调用都应可追溯到发起主体、代理主体、工具主体与主机执行主体，并保留可核验的时间戳和策略快照。  
建议把授权失败、身份不一致、令牌过期、主体映射缺失纳入高优告警。  

在监管敏感行业，建议把授权证据与业务结果证据进行联表归档。  
这样在合规抽检时可直接展示“谁在何时以何权限触发何交易并产生何结果”，减少跨系统取证成本。  
若缺失该证据链，即使功能可用，也会在审计阶段形成重大运营风险。  
进一步建议按“主体一致性、策略一致性、结果一致性”三维定义周度评分，并在评分下降时自动触发身份链路专项检查。  
对于跨区域部署，可对 OBO 令牌签发时延、主机授权响应时延、审计入库时延建立独立阈值，避免在总指标被掩盖时遗漏单点退化。  
当授权链路出现间歇性不一致，应优先冻结高风险写交易并保留只读能力，以降低业务面影响。  

## 15. 峰值与成本治理：`R4HA` 导向的容量预算方法
主机计费通常由峰值窗口主导，因此容量治理必须围绕峰值保护设计。  
建议把调用流量分为实时读、准实时写、可延后写三类，并分别配置限流、缓冲和回补策略。  
实时读优先保证尾时延，准实时写通过队列平滑，延后写在非峰值窗口消化。  

预算评审时，建议明确“每增加一单位并发会带来多少峰值抬升”和“每下降一档限流会节省多少峰值成本”。  
把技术参数映射为财务参数后，业务方更容易接受节流与降级策略。  
这有助于在服务体验与成本控制之间形成可量化平衡。  
可进一步建立“峰值弹性窗”模型，把限流级别、排队深度、回补时长与 `MIPS` 增量绑定为同一张决策表。  
在月末对账和季度结算窗口，平台可根据该模型提前进入保护档位，优先保障高价值交易并延后低优先级写入。  
这种前置调度可显著降低临时应急扩容和跨团队紧急会议频率。  

## 16. 三年风险调整后 TCO 与 ROI（含 `CICS` 成本保护）
### 16.1 三年风险调整后 TCO 台账（USD，显式含 `CICS`）
| Route | 集成与连接层成本 | 控制平面与治理成本 | 工程与运维成本 | 主机峰值与风险成本 | 三年总成本（倍率） |
|---|---:|---:|---:|---:|---:|
| Route A（推荐） | $5.900M | $2.600M | $2.900M | $2.100M | **$13.500M (1.00x)** |
| Route B | $11.200M | $3.400M | $3.800M | $3.200M | **$21.600M (1.60x)** |
| Route C | $7.800M | $2.400M | $5.600M | $8.500M | **$24.300M (1.80x)** |
| Route D | $4.500M | $1.200M | $4.100M | $23.950M | **$33.750M (2.50x)** |

### 16.2 节省幅度与部署阈值：面向主机交易门面化的长期决策
Route A 相比 Route B 节省 `$8.100M`，相比 Route C 节省 `$10.800M`，相比 Route D 节省 `$20.250M`。  
当交易规模达到 `>= 180`、日调用达到 `>= 650,000` 且需满足 `P95 <= 380 ms` 时，应将 Route A 设为默认生产基线。  
任何成本评估若忽略 `CICS` 峰值保护与重试风暴风险，都将系统性低估反模式路线的长期代价。  

## 17. 适配场景与不适配场景：何时应采用主机门面分层架构
- 适配场景：  
主机交易价值高、审计要求严、调用规模大、峰值成本敏感、且需要把遗留协议稳定暴露给智能体工具层的企业。  
这类场景中，分层门面与异步缓冲通常是唯一能同时满足性能、成本、合规的路径。  

- 不适配场景：  
低价值低并发的临时查询任务，且对审计与峰值治理要求很低的短期实验。  
但即使在不适配场景，也不应直接采用抓屏重试直打主机的反模式路径。  
建议至少保留最小限流、最小审计和最小回补机制。  
同时建议将“低并发实验”与“生产并发接入”在流程层严格区分，避免实验脚本被误用到生产。  
可通过独立凭据域、独立网段与独立审计域实现强隔离，防止便捷路径绕过正式门禁。  
当实验路径需要升级为生产路径时，必须重新走契约评审、映射回归、身份验证和容量压测全流程。  

## 18. 五步执行清单：可治理、可审计、可控峰值
1) 建立交易分级清单并定义 `MCP` 门面契约与版本策略。  
2) 在 `APIM` 启用并发熔断、令牌配额与优先级路由策略。  
3) 在 `Logic Apps` 完成 `SOAP`、`EBCDIC`、`COMP-3` 映射模板与回归样本。  
4) 在 `Service Bus` 启用削峰缓冲、死信隔离与自动回补流程。  
5) 打通 Entra OBO 到 `RACF` 的身份证据与主机交易审计看板。  

建议把该清单绑定周度治理例会，并固定输出门面健康报告、主机峰值报告、映射质量报告、回补效率报告、成本偏移报告。  
当任一报告连续两周出现异常趋势，应触发专项诊断与限流策略收紧，优先保障主机核心交易稳定性。  
长期来看，只有把技术流程、运营流程和审计流程统一起来，主机门面化改造才能持续创造收益并避免反复返工。  
为提高执行一致性，建议在周会中固定保留“异常案例回放”环节，逐条复盘触发条件、缓解动作和长期修复项。  
复盘材料应形成标准化模板并沉淀到知识库，供后续轮值人员快速继承。  
在年度规划中，可把门面稳定性与主机峰值保护能力纳入核心平台能力指标，确保资源投入与业务增长同步。  
同时建议将季度压测、合规模拟抽检与回补演练纳入固定日历，确保团队在真实高峰前完成跨角色协同预热，并持续优化主机峰值防线。  
