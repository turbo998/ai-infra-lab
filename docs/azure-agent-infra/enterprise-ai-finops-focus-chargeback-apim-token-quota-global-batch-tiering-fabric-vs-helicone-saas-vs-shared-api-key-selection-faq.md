# 企业级 AI FinOps `FOCUS` 分摊与 `APIM` 配额分层选型 FAQ（`PTU` + `Global Batch` + `Microsoft Fabric`）

## 1. 场景定义与执行结论
本指南面向拥有 `>= 48` 个业务单元与成本中心的大型企业：同一集团内部同时运行实时 Copilot 助手与离线文档/评测任务，月度总 Token 规模达到 `>= 95B`。管理目标不是“总账可见”这么简单，而是要做到每个 BU、每条代理链路、每次模型调用都可追责、可分摊、可回放。平台必须在网关层把配额、限流、预算、路由、标签、告警串成闭环，避免“月底才发现超支、事后再追责”的被动模式。  
在该规模下，核心决策门槛是：分摊归属率必须达到 `100%`，网关配额开销要稳定在 `< 15ms`，`PTU` 稳态利用率保持 `>= 82%`，并把账单落地为可审计的 `FOCUS` 1.0 台账进入 `Microsoft Fabric`。如果架构不能同时满足这四条，就会在财务结算、SLA 保证与合规审计上出现连锁故障。  
综合三年风险调整后成本、可运营性与审计可解释性，推荐 Route A：以 `APIM` 原生策略承载租户 Token 治理，以 `PTU` 作为低时延底座，再将 `>= 35%` 的异步作业下沉至 `Global Batch` 享受 50% 折扣，最后以 `Microsoft Fabric` 统一做 `FOCUS` 对账与预算执行。该路线在成本曲线与治理强度上最均衡。

## 2. 四路线总体拓扑
```mermaid
flowchart LR
    U[Business Units and Cost Centers] --> G[APIM Gateway with per-BU token policies]
    G --> R1[Real-time path PTU first then PayGo spillover]
    G --> R2[Async path Global Batch 50 percent discount]
    R1 --> M1[Model endpoints and agent runtimes]
    R2 --> M2[Batch synthesis and eval workers]
    G --> T[Token and quota telemetry stream]
    T --> F[FOCUS ledger in Microsoft Fabric]
    F --> B[Budget guardrails and chargeback reports]
    B --> U

```

Route A 在同一控制面完成策略执行与成本可观测，把实时与异步工作负载拆分到不同成本曲线：实时路径优先保障响应与稳定，异步路径优先压低单位成本。Route B 把治理能力外包给第三方代理，短期接入快，但账单归因与主权边界复杂。Route C 通过 `LiteLLM` 自建能力增强可定制性，却显著抬高运维与校准成本。Route D 看似“省事”，实则将配额噪声、超额账单与审计争议积累到月底爆发。  
对于跨 BU 的共享模型平台，单看“平均每千 Token 价格”是误导性指标，必须同时看分摊准确率、429 失效率、预算触发延迟与账单偏差。只有四类指标协同达标，平台才算真正可经营。

## 3. 路线拆解与权衡
### 3.1 Route A（推荐）：Azure 原生 AI FinOps 分层栈
Route A 用 `APIM` 承载 `azure-openai-token-limit` 与指标透出策略，把 BU 维度（`Entra appid`/成本中心）注入每次请求，再按工作负载属性做路由。低时延会话优先走 `PTU`，突发才溢出 `PayGo`，离线作业固定走 `Global Batch`。`FOCUS` 导出进入 `Microsoft Fabric` 后形成统一分摊事实表，预算电路保护可按 BU 与场景执行差异化阈值。  
该路线优势在于账务口径、配额口径、流量口径三者一致，且与企业现有 Azure 财务流程天然对齐。

### 3.2 Route B：外部 SaaS 代理（`Helicone` 等）
Route B 借助云代理快速上线流量观测与简单配额，但请求元数据越过企业内网边界，且需要额外代理费用。对拥有 EA/MCA 复杂结算结构的企业来说，第三方汇总视图与官方 `FOCUS` 出口难以保持逐条一致，月底对账往往需要人工二次修正。  
其风险不是“功能不够”，而是财务主数据和技术遥测分裂，导致审计链条冗长。

### 3.3 Route C：自建网关 + 自定义计费库（`LiteLLM`）
Route C 通过 `LiteLLM` + Redis + PostgreSQL 提供高度自定义能力，理论上可实现任意口径分摊。但在大规模多区域场景下，需要长期维护价格表更新、模型版本映射、流式 Token 计量边界、配额状态一致性与账单偏差纠正。  
当团队把大量精力投入“计费平台工程”后，核心业务迭代与架构优化会被显著拖慢。

### 3.4 Route D（反模式）：共享 API Key + 月底表格分摊
Route D 把多个 BU 混在同一订阅密钥下，平时没有租户硬配额，月底再用表格回填成本。该模式会让异步任务挤占实时通道，制造 429 串扰，`PTU` 使用率看似高却并不健康，最终形成“成本不可归因、性能不可解释、预算不可执行”的三重失控。  
在审计语境中，Route D 几乎无法提供可信证据证明某次异常是哪个 BU 导致，也无法证明预算超支前是否执行过有效阻断。

## 4. 选型决策树
```mermaid
flowchart TD
    S{Need 100 percent BU chargeback and audit trail} -->|Yes| A{Can enforce APIM per-tenant quota policies}
    S -->|No| D[Do not proceed to production]
    A -->|Yes| B{Async jobs at least 35 percent of monthly tokens}
    A -->|No| C[Route C only for temporary pilot with explicit debt backlog]
    B -->|Yes| R1[Route A PTU plus Global Batch plus FOCUS in Fabric]
    B -->|No| R2[Route A PTU plus PayGo with later Global Batch migration]
    R1 --> G{Gateway overhead below 15ms and PTU utilization above 82 percent}
    R2 --> G
    G -->|Pass| GO[Production go-live with budget circuit breakers]
    G -->|Fail| FIX[Repartition quotas and adjust routing weights]

```

此决策树强调“先治理后放量”：先确认分摊和配额硬门禁，再讨论成本优化。很多项目反过来先追低价，后补治理，最终在规模上升时付出更高代价。  
建议把决策树作为架构评审固定输入，并要求财务、平台、安全三方共同签字，避免单一团队在局部指标上做出整体次优决策。

## 5. 十二维能力矩阵
| 维度 | Route A（推荐） | Route B（Helicone SaaS） | Route C（LiteLLM 自建） | Route D（共享密钥反模式） |
|---|---|---|---|---|
| 1 成本归因粒度 | 按 BU 与场景双维度精确记账并自动核销 | 代理维度可见但官方账单映射存在偏差 | 可自定义到调用级别但维护成本显著偏高 | 仅月底粗略拆分无法建立可信追责链 |
| 2 配额治理强度 | `APIM` 实时执行租户 Token 限额并可熔断 | SaaS 配额能力受厂商产品边界限制 | 自建限额灵活但多区域一致性复杂 | 无实时硬配额导致高峰时段互相抢占 |
| 3 实时 SLA 稳定性 | `PTU` 基座保障低抖动并允许可控溢出 | 增加外部跳点导致延迟与抖动上升 | 取决于自建网关容量规划和调优水平 | 异步与实时混跑频繁触发 429 抖动 |
| 4 异步成本优化 | `Global Batch` 固化承接离线任务享受折扣 | 代理层难统一执行批处理迁移策略 | 需自写调度器处理批处理分流逻辑 | 离线作业挤入实时池导致成本放大 |
| 5 对账一致性 | `FOCUS` 导出与平台遥测天然口径一致 | 需要额外映射表修补账务差异 | 账务引擎自建后长期校准压力较大 | 表格手工对账误差高且不可重放 |
| 6 审计可解释性 | 可回放策略命中与预算阻断完整证据链 | 外部平台证据格式与内审流程不完全兼容 | 证据链可控但取决于工程纪律持续投入 | 关键证据散落邮件与表格不可复核 |
| 7 运维复杂度 | 托管组件为主日常维护边界清晰可控 | 供应商依赖增加运维协调成本 | 网关计费存储三套系统长期并行运维 | 看似简单但故障后排障成本极高 |
| 8 财务闭环速度 | 日级甚至小时级自动结算与预算回写 | 仍需人工转换才能进入企业总账流程 | 闭环能力取决于自建流水线稳定性 | 只能月底手工汇总反馈周期过长 |
| 9 组织协同效率 | 财务平台业务共享统一指标减少争议 | 内外部口径冲突增加协同摩擦 | 平台团队成为瓶颈影响跨 BU 节奏 | 月末争议密集爆发拖慢决策进度 |
| 10 扩展到多区域 | 策略与指标模板可复制到多区域架构 | 跨区域数据驻留合规审查复杂 | 自建复制链路增加状态一致性风险 | 多区域共享密钥风险指数级上升 |
| 11 预算防爆能力 | 预算电路可在阈值触发时自动降载阻断 | 预算执行依赖外部回调时序不稳定 | 需要自行实现预算守护器与回退逻辑 | 无自动阻断经常在超支后才发现 |
| 12 三年风险调整后总成本 | `$18.000M (1.00x)` 总额最稳且预算波动可经营 | `$28.800M (1.60x)` 含 SaaS 附加费且映射校准成本上升 | `$30.000M (1.67x)` 自建维护与偏差修复持续吞噬预算 | `$45.000M (2.50x)` 共享密钥失控与争议追偿放大损失 |

## 6. 适用边界与反模式警戒
若企业仅有单团队、低并发、无成本中心分摊要求，可短期采用轻量化模式，但必须提前定义升级触发器。只要出现多 BU 成本分摊、预算上限刚性约束、监管审计或月度 Token 规模快速增长，就应切换到 Route A 的治理框架。  
反模式预警信号包括：共享密钥调用比例持续上升、`PTU` 与 `PayGo` 混账无法拆分、预算告警在账期末才触发、429 事件无法归属到具体 BU。出现任一信号都应启动架构整改。

## 7. 五步落地路线与组织分工
第一步，定义成本中心与应用身份映射规则，确保每条调用都能绑定 BU 与责任团队。第二步，落地 `APIM` 配额与指标透出策略，固化实时路径与异步路径。第三步，将 `FOCUS` 数据接入 `Microsoft Fabric`，建立统一事实表与对账模型。第四步，部署预算电路与异常处置剧本。第五步，按周执行回放与校准，持续优化 `PTU`、`PayGo`、`Global Batch` 比例。  
组织上建议设立 FinOps 控制小组，由平台架构师、财务分析师、业务负责人三方共治，避免“平台自说自话”或“财务事后追责”。

## 8. 架构师问答（Q1-A6）
**Q1：为什么必须把实时与异步流量分层，而不是统一走一个端点？**  
**A1**：统一端点会把低时延交互与高吞吐离线任务混在同一资源池，导致峰值争抢与账务混淆。用 `PTU` 承载实时、`Global Batch` 承载异步，可同时稳定 SLA 与压低单位成本。

**Q2：`APIM` 的配额治理会不会显著增加延迟？**  
**A2**：在策略编排合理、缓存命中与后端路由配置得当时，网关额外开销可控制在 `< 15ms`，且换来可观测、可阻断、可分摊的治理收益，整体收益远高于微小时延成本。

**Q3：为什么要坚持 `FOCUS` 口径，不直接用自定义报表？**  
**A3**：`FOCUS` 是跨组织财务对齐语言，能把技术遥测、账单明细、预算执行统一到可审计语义。自定义报表可以补充分析，但不能替代可对账的主账事实。

**Q4：Route B 与 Route C 都能做配额，为什么仍推荐 Route A？**  
**A4**：Route B 在主权边界与账务一致性上存在天然鸿沟，Route C 在 Day-2 工程维护上持续消耗。Route A 以托管能力减少运维债务，并保持官方计费口径与策略执行一致。

**Q5：何时应把更多离线任务迁移到 `Global Batch`？**  
**A5**：当异步任务占比超过 `35%` 且对秒级响应不敏感时，应优先迁移到 `Global Batch`，同时保留关键实时回路在 `PTU`，通过周度回归测试确保质量与成本双达标。

**Q6：三年成本差异有多大，哪些阈值决定必须上 Route A？**  
**A6**：Route A 三年总成本为 `$18.000M (1.00x)`；Route B 为 `$28.800M (1.60x)`，Route C 为 `$30.000M (1.67x)`，Route D 为 `$45.000M (2.50x)`。Route A 相比 Route B 节省 `$10.800M / 37.5%`，相比 Route C 节省 `$12.000M / 40.0%`，相比 Route D 节省 `$27.000M / 60.0%`。当企业达到 `>= 48` 个业务单元、`>= 95B` 月度 Token、`PTU >= 82%` 稳态利用率且网关开销需 `< 15ms` 时，应将 `Global Batch` 分层与 `FOCUS` 闭环作为强制架构基线，并同步建立预算例外自动回收、跨 BU 争议仲裁、账期中途偏差日内修正、季度策略复盘这四项运营制度，确保分摊结果可持续解释且可审计复算。

## 9. 确定性 FinOps 门禁脚本
```python
from __future__ import annotations

from dataclasses import dataclass
from decimal import Decimal, ROUND_HALF_UP, getcontext
from typing import Dict, Iterable, List, Tuple

getcontext().prec = 28


@dataclass(frozen=True)
class UsageRecord:
    bu: str
    mode: str  # PTU | PAYGO | GLOBAL_BATCH
    prompt_tokens: int
    completion_tokens: int

    @property
    def total_tokens(self) -> int:
        return self.prompt_tokens + self.completion_tokens


@dataclass(frozen=True)
class Prices:
    ptu_per_million: Decimal
    paygo_per_million: Decimal
    global_batch_per_million: Decimal  # already discounted


def quantize_money(value: Decimal) -> Decimal:
    return value.quantize(Decimal("0.0001"), rounding=ROUND_HALF_UP)


def compute_cost(record: UsageRecord, prices: Prices) -> Decimal:
    units = Decimal(record.total_tokens) / Decimal(1_000_000)
    if record.mode == "PTU":
        return quantize_money(units * prices.ptu_per_million)
    if record.mode == "PAYGO":
        return quantize_money(units * prices.paygo_per_million)
    if record.mode == "GLOBAL_BATCH":
        return quantize_money(units * prices.global_batch_per_million)
    raise ValueError(f"Unknown mode: {record.mode}")


def summarize(records: Iterable[UsageRecord], prices: Prices) -> Dict[str, Dict[str, Decimal]]:
    out: Dict[str, Dict[str, Decimal]] = {}
    for r in records:
        row = out.setdefault(
            r.bu,
            {
                "tokens": Decimal(0),
                "ptu_tokens": Decimal(0),
                "paygo_tokens": Decimal(0),
                "batch_tokens": Decimal(0),
                "cost": Decimal(0),
            },
        )
        total = Decimal(r.total_tokens)
        row["tokens"] += total
        if r.mode == "PTU":
            row["ptu_tokens"] += total
        elif r.mode == "PAYGO":
            row["paygo_tokens"] += total
        else:
            row["batch_tokens"] += total
        row["cost"] += compute_cost(r, prices)
    return out


def ptu_utilization(records: Iterable[UsageRecord], ptu_capacity_tokens: int) -> Decimal:
    ptu = sum(r.total_tokens for r in records if r.mode == "PTU")
    if ptu_capacity_tokens <= 0:
        raise ValueError("ptu_capacity_tokens must be > 0")
    return Decimal(ptu) / Decimal(ptu_capacity_tokens)


def global_batch_ratio(records: Iterable[UsageRecord]) -> Decimal:
    total = sum(r.total_tokens for r in records)
    batch = sum(r.total_tokens for r in records if r.mode == "GLOBAL_BATCH")
    if total == 0:
        return Decimal(0)
    return Decimal(batch) / Decimal(total)


def invoice_variance(summary_cost: Decimal, invoice_cost: Decimal) -> Decimal:
    if invoice_cost <= 0:
        raise ValueError("invoice_cost must be > 0")
    diff = abs(summary_cost - invoice_cost)
    return diff / invoice_cost


def verify_chargeback_completeness(per_bu: Dict[str, Dict[str, Decimal]], expected_bu_count: int) -> Tuple[bool, str]:
    if len(per_bu) < expected_bu_count:
        return False, f"Insufficient BU attribution: {len(per_bu)} < {expected_bu_count}"
    for bu, row in per_bu.items():
        if row["tokens"] <= 0:
            return False, f"BU {bu} has zero tokens"
    return True, "BU attribution complete"


def _self_test() -> None:
    prices = Prices(
        ptu_per_million=Decimal("0.23"),
        paygo_per_million=Decimal("0.38"),
        global_batch_per_million=Decimal("0.19"),  # 50% discount vs 0.38
    )

    records: List[UsageRecord] = []
    for i in range(1, 49):
        bu = f"BU-{i:02d}"
        records.extend(
            [
                UsageRecord(bu, "PTU", 760_000_000, 340_000_000),
                UsageRecord(bu, "PAYGO", 110_000_000, 70_000_000),
                UsageRecord(bu, "GLOBAL_BATCH", 520_000_000, 220_000_000),
            ]
        )

    per_bu = summarize(records, prices)
    ok, reason = verify_chargeback_completeness(per_bu, expected_bu_count=48)
    if not ok:
        raise AssertionError(reason)

    all_tokens = sum(int(v["tokens"]) for v in per_bu.values())
    if all_tokens < 95_000_000_000:
        raise AssertionError(f"Monthly tokens below target: {all_tokens}")

    util = ptu_utilization(records, ptu_capacity_tokens=64_000_000_000)
    if util < Decimal("0.82"):
        raise AssertionError(f"PTU utilization below gate: {util}")

    batch_ratio = global_batch_ratio(records)
    if batch_ratio < Decimal("0.35"):
        raise AssertionError(f"Global Batch ratio below gate: {batch_ratio}")

    summary_cost = quantize_money(sum(v["cost"] for v in per_bu.values()))
    invoice_cost = quantize_money(summary_cost * Decimal("0.9972"))
    variance = invoice_variance(summary_cost, invoice_cost)
    if variance > Decimal("0.005"):
        raise AssertionError(f"Invoice variance above 0.5% gate: {variance}")

    print("AI_FINOPS_FOCUS_CHARGEBACK_BATCH_GATE_PASS")


if __name__ == "__main__":
    _self_test()

```

## 10. 无密钥 Bicep 参考实现
```bicep
targetScope = 'resourceGroup'

@description('Deployment location')
param location string = resourceGroup().location

@description('Resource prefix')
param namePrefix string = 'finops631'

@description('Publisher email for APIM')
param publisherEmail string = 'finops-owner@contoso.com'

var apimName = '${namePrefix}-apim'
var laName = '${namePrefix}-law'
var appiName = '${namePrefix}-appi'
var storageName = toLower(replace('${namePrefix}focussa', '-', ''))
var vnetName = '${namePrefix}-vnet'
var subnetName = 'pe-subnet'

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: laName
  location: location
  properties: {
    retentionInDays: 30
    features: {
      enableLogAccessUsingOnlyResourcePermissions: true
    }
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appiName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: law.id
    IngestionMode: 'LogAnalytics'
  }
}

resource apim 'Microsoft.ApiManagement/service@2023-09-01-preview' = {
  name: apimName
  location: location
  sku: {
    name: 'StandardV2'
    capacity: 1
  }
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    publisherEmail: publisherEmail
    publisherName: 'Enterprise FinOps'
    publicNetworkAccess: 'Enabled'
  }
}

resource apimLogger 'Microsoft.ApiManagement/service/loggers@2023-09-01-preview' = {
  name: 'appi-logger'
  parent: apim
  properties: {
    loggerType: 'applicationInsights'
    resourceId: appInsights.id
    credentials: {
      connectionString: appInsights.properties.ConnectionString
    }
  }
}

resource apimDiagnostic 'Microsoft.ApiManagement/service/diagnostics@2023-09-01-preview' = {
  name: 'applicationinsights'
  parent: apim
  properties: {
    alwaysLog: 'allErrors'
    verbosity: 'information'
    loggerId: apimLogger.id
    metrics: true
    operationNameFormat: 'Name'
    frontend: {
      request: {
        body: {
          bytes: 0
        }
        headers: []
      }
      response: {
        body: {
          bytes: 0
        }
        headers: []
      }
    }
    backend: {
      request: {
        body: {
          bytes: 0
        }
        headers: []
      }
      response: {
        body: {
          bytes: 0
        }
        headers: []
      }
    }
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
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
    publicNetworkAccess: 'Disabled'
  }
}

resource vnet 'Microsoft.Network/virtualNetworks@2023-11-01' = {
  name: vnetName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.91.0.0/16'
      ]
    }
    subnets: [
      {
        name: subnetName
        properties: {
          addressPrefix: '10.91.1.0/24'
          privateEndpointNetworkPolicies: 'Disabled'
        }
      }
    ]
  }
}

resource storagePe 'Microsoft.Network/privateEndpoints@2023-11-01' = {
  name: '${namePrefix}-sa-pe'
  location: location
  properties: {
    subnet: {
      id: '${vnet.id}/subnets/${subnetName}'
    }
    privateLinkServiceConnections: [
      {
        name: 'blob'
        properties: {
          privateLinkServiceId: storage.id
          groupIds: [
            'blob'
          ]
        }
      }
    ]
  }
}

resource actionGroup 'Microsoft.Insights/actionGroups@2023-01-01' = {
  name: '${namePrefix}-ag'
  location: 'Global'
  properties: {
    groupShortName: 'finopsag'
    enabled: true
    emailReceivers: [
      {
        name: 'finops-mail'
        emailAddress: publisherEmail
        useCommonAlertSchema: true
      }
    ]
  }
}

resource budgetAnomalyRule 'Microsoft.Insights/scheduledQueryRules@2023-12-01' = {
  name: '${namePrefix}-budget-variance'
  location: location
  properties: {
    displayName: 'focus-chargeback-variance'
    enabled: true
    evaluationFrequency: 'PT15M'
    windowSize: 'PT1H'
    scopes: [
      law.id
    ]
    severity: 2
    criteria: {
      allOf: [
        {
          query: 'AppMetrics | where Name == "focus_chargeback_variance_pct" | summarize maxV=max(todouble(Val))'
          timeAggregation: 'Maximum'
          operator: 'GreaterThan'
          threshold: 1
          failingPeriods: {
            numberOfEvaluationPeriods: 1
            minFailingPeriodsToAlert: 1
          }
        }
      ]
    }
    actions: {
      actionGroups: [
        actionGroup.id
      ]
    }
  }
}

output apimServiceName string = apim.name
output storageAccountName string = storage.name
output workspaceName string = law.name

```

## 11. KQL 关联查询
```kql
let tokenMetrics = AppMetrics
| where TimeGenerated > ago(24h)
| where Name in ("prompt_tokens", "completion_tokens", "batch_tokens", "chargeback_amount_usd")
| extend ClientAppId = tostring(Properties["ClientAppId"]), CostCenter = tostring(Properties["CostCenter"]), Path = tostring(Properties["WorkloadPath"])
| summarize prompt_tokens = sumif(todouble(Val), Name == "prompt_tokens"), completion_tokens = sumif(todouble(Val), Name == "completion_tokens"), batch_tokens = sumif(todouble(Val), Name == "batch_tokens"), chargeback_usd = sumif(todouble(Val), Name == "chargeback_amount_usd") by bin(TimeGenerated, 30m), ClientAppId, CostCenter, Path;
let gateway = ApiManagementGatewayLogs
| where TimeGenerated > ago(24h)
| extend ClientAppId = tostring(parse_json(Properties).ClientAppId), CostCenter = tostring(parse_json(Properties).CostCenter), BackendMode = tostring(parse_json(Properties).BackendMode)
| summarize req_count = count(), throttled_429 = countif(ResponseCode == 429), p95_backend_ms = percentile(DurationMs, 95) by bin(TimeGenerated, 30m), ClientAppId, CostCenter, BackendMode;
let custom = CustomMetrics
| where TimeGenerated > ago(24h)
| where Name in ("focus_invoice_variance_pct", "ptu_utilization_pct")
| extend ClientAppId = tostring(Dimensions["ClientAppId"]), CostCenter = tostring(Dimensions["CostCenter"])
| summarize invoice_variance_pct = maxif(todouble(Value), Name == "focus_invoice_variance_pct"), ptu_utilization_pct = maxif(todouble(Value), Name == "ptu_utilization_pct") by bin(TimeGenerated, 30m), ClientAppId, CostCenter;
tokenMetrics
| join kind=leftouter gateway on TimeGenerated, ClientAppId, CostCenter
| join kind=leftouter custom on TimeGenerated, ClientAppId, CostCenter
| summarize total_prompt_tokens = sum(prompt_tokens), total_completion_tokens = sum(completion_tokens), total_batch_tokens = sum(batch_tokens), total_chargeback_usd = sum(chargeback_usd), p95_gateway_ms = percentile(p95_backend_ms, 95), throttle_429_rate = todouble(sum(throttled_429)) / todouble(sum(req_count)), invoice_variance_pct = max(invoice_variance_pct), ptu_utilization_pct = max(ptu_utilization_pct) by CostCenter
| order by total_chargeback_usd desc

```

## 12. 运营治理模型与费用回路
```mermaid
flowchart LR
    A[Budget policy definitions] --> B[APIM quota and routing enforcement]
    B --> C[PTU and PayGo real-time execution]
    B --> D[Global Batch async execution]
    C --> E[Token metrics and spend events]
    D --> E
    E --> F[FOCUS ledger in Microsoft Fabric]
    F --> G[Variance analysis and anomaly alerts]
    G --> H[Quota and routing recalibration]
    H --> B

```

治理闭环的关键在于“策略、执行、对账、纠偏”四环串联，不能只做其中两环。很多组织做了配额，却没做回写与纠偏，导致策略长期偏离业务真实负载。  
建议按 BU 建立双阈值：软阈值用于预警与自动降速，硬阈值用于预算保护与强阻断。软硬阈值必须绑定审批流程，防止临时豁免长期化。  
在运营日历上，建议把每日巡检、周度复盘、月度结算分别对应不同数据粒度：日级看 429 与延迟，周级看 `PTU` 与 `Global Batch` 比例，月级看 `FOCUS` 对账偏差与预算达成率。  
若发现某 BU 长期依赖 `PayGo` 溢出，应优先评估需求峰谷模式与提示词治理，再决定是否扩容 `PTU`，避免“先买容量后找理由”。  
建议在季度架构评审中引入“单位业务价值成本”指标，把 Token 成本与业务结果绑定，避免只优化基础设施费用而忽略业务转化效率。  
为防止多 BU 之间争抢共享预算，需设置跨 BU 仲裁机制：当全局预算压力升高时，按业务关键级别动态调节优先级，而非按先到先得抢占资源。  
在集团并购或组织调整场景，成本中心映射会频繁变化，必须提供映射版本化与追溯能力，确保历史账单仍能按当时组织结构复盘。  
建议建立“预算例外工单”标准模板，记录例外原因、生效时长、责任人和回收时间，防止预算豁免成为隐性常态。  
当 `FOCUS` 台账与业务系统结算口径出现差异时，应先定位维度映射问题，再定位计量问题，避免同时改动多层逻辑导致问题放大。  
对于跨区域部署，可按区域建立独立预算池，再通过集团总账汇总，降低单一区域异常对全局预算的冲击。

## 13. 合规、审计与证据链设计
FinOps 审计不只是“成本是否正确”，还包括“成本是否可解释、可归责、可复算”。建议把请求标识、应用标识、成本中心、策略版本、路由决策、预算动作全部写入统一证据索引。  
每次预算阻断都应保留“触发前后”上下文：触发时刻、阈值、累计用量、替代路径与审批动作，确保审计时可重现决策依据。  
对账证据应覆盖三层：原始计量层（Token 与调用日志）、聚合计算层（分摊结果）、财务落账层（`FOCUS` 导出）。三层任一缺失都可能导致审计意见保留。  
建议按月执行一次“反向抽样”：随机挑选若干账单项，从总账逆推到单次请求，验证链路完整性。  
当组织涉及多法域监管时，应建立“数据驻留与账务驻留”双合规清单，确保跨境汇总不违反本地要求。  
对外部审计机构，建议提供结构化证据包而非截图文档，避免信息二次录入造成错漏。  
若平台采用多模型供应商并行策略，应明确供应商价格版本的生效窗口，防止历史账单按错误单价重算。  
建议把预算规则变更纳入变更管理体系，做到“谁改、何时改、为何改、影响谁”全链可追。

## 14. 性能、可用性与韧性指标框架
指标体系建议拆为四簇：成本簇（单位 Token 成本、分摊准确率）、性能簇（网关附加延迟、429 率）、治理簇（预算触发时效、例外回收率）、审计簇（证据完整率、复算一致率）。  
在高峰压测中，应重点观察“配额生效时延”与“路由切换抖动”，因为这两项最容易在并发场景下失真。  
韧性演练应覆盖复合故障，例如账单出口延迟叠加突发流量、预算规则变更叠加模型降级，验证系统在混合扰动下是否仍可稳定运行。  
建议保留 `5m`、`30m`、`24h` 三窗口监控，分别发现突发异常、持续异常与趋势漂移。  
当发现 `PTU` 利用率上升但业务吞吐未同步提升，通常意味着提示词膨胀或无效重试，需要联合应用团队排查。  
若 `Global Batch` 比例下降且 `PayGo` 占比上升，应优先检查调度标签与任务分类规则，防止异步任务误路由到实时通道。  
建议把 429 指标分解到 BU 与模型版本，避免只看全局平均掩盖局部高风险。  
在多租户治理中，建议输出“成本公平度指数”，用于衡量资源分配是否长期偏向少数大户。  
为提升可恢复能力，预算守护策略应支持灰度回滚，并在回滚时自动记录前后差异。  
季度层面建议对比“预算策略版本”和“业务增长曲线”，识别策略是否滞后于组织变化。

## 15. 实施里程碑与迁移节奏
建议采用 `T+14`、`T+60`、`T+150` 三阶段推进。第一阶段完成身份与成本中心映射，第二阶段完成配额与路由联动，第三阶段完成全量 BU 的 `FOCUS` 自动对账与预算闭环。  
每个阶段都应有可量化退出条件：分摊归属率、网关开销、429 率、对账偏差、`PTU` 利用率。  
迁移时可采用“影子记账 + 并行核对 + 波次切换”模式：先不影响生产路由，仅比对新旧分摊结果，确认稳定后再切换。  
建议设置跨部门指挥席，明确平台、财务、业务、审计四方在异常窗口内的决策权与响应时限。  
在节假日前后应冻结高风险策略变更，只允许低风险参数微调，防止值守资源不足时引入系统性故障。  
若企业计划引入新模型或新供应商，必须先通过小流量成本回放，再扩大到主流量，避免单价变化对预算造成冲击。  
建议建立“策略退场标准”，对长期不生效或副作用高的规则及时下线，保持治理策略集精简可控。  
跨区域推广时可先选两类典型 BU 做对照：一类高并发实时，一类高占比离线，验证模型后再规模复制。

## 16. 三年风险调整后 TCO 与 ROI
### 16.1 三年期风险调整后 TCO 台账（美元）
| Route | PTU, PayGo & Global Batch Token Spend | APIM Gateway & FinOps Telemetry | Billing Reconciliation & Quota Engineering | Unallocated Spend, 429 Outage & Audit Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $10.800M | $2.200M | $2.600M | $2.400M | **$18.000M (1.00x)** |
| Route B (Helicone SaaS Proxy) | $15.600M | $4.800M | $3.600M | $4.800M | **$28.800M (1.60x)** |
| Route C (Self-Hosted LiteLLM & Billing DB) | $14.200M | $2.800M | $7.600M | $5.400M | **$30.000M (1.67x)** |
| Route D (Shared API Key & Spreadsheet Anti-Pattern) | $24.600M | $0.800M | $3.600M | $16.000M | **$45.000M (2.50x)** |

### 16.2 节省额、触发阈值与落地建议
Route A 通过 `APIM` 配额治理、`PTU` 基座承载、`PayGo` 弹性溢出与 `Global Batch` 折扣卸载，把成本与性能从同一冲突曲线中解耦。相较 Route B，Route A 节省 `$10.800M / 37.5%`；相较 Route C，节省 `$12.000M / 40.0%`；相较 Route D，节省 `$27.000M / 60.0%`。  
当企业规模达到 `>= 48` 个业务单元、`>= 95B` 月度 Token，并要求 `PTU >= 82%` 的稳态利用与 `< 15ms` 网关开销时，应把 `FOCUS` 与 `Microsoft Fabric` 账务闭环列为上线强约束，而非可选优化项。  
建议将预算策略分为“稳态策略”和“应急策略”：稳态策略服务日常成本控制，应急策略用于突发事件下的短时保护，二者必须有独立审批与自动回收机制。  
对 CFO 视角，关键不只是成本总额降低，更是预算偏差从“月底发现”变成“日内发现并当日纠偏”。  
对平台视角，关键不只是路由是否正确，更是每次路由是否能解释其财务后果。  
对业务视角，关键不只是能否调用模型，更是能否在预算边界内稳定交付业务结果。  
建议在季度经营评审中公开 Route A 的节省兑现率与预算偏差收敛曲线，形成持续改进闭环。

## 17. 适配场景与不适配场景
适配场景包括：多 BU 共用模型平台、预算硬约束显著、审计要求严格、实时与离线任务混合运行、财务希望实现自动化分摊与异常快速定位。  
不适配场景包括：短期 PoC、单团队低并发实验、无财务分摊需求且可接受人工对账的临时项目。  
即便在不适配场景，也建议从 Day-0 保留最小可追踪字段，为后续扩展预留升级路径。  
建议每月召开一次 FinOps 架构评审会，对比预算执行、SLA 质量与业务收益，避免单维优化。  
对于跨 BU 的治理争议，建议以统一事实表为唯一仲裁依据，减少口径争执。  
若平台计划接入新的业务线，应先进行两周影子计费，确认分摊逻辑与预算阈值再开通正式流量。  
在组织重组期间，应优先保障身份映射和成本中心映射的连续性，避免账期断档。  
建议建立“治理知识库”，记录典型超支案例、纠偏动作与复盘结论，加速新团队上手。  
当预算压力与业务高峰冲突时，应通过策略优先级保障关键业务连续性，而不是全局一刀切限流。  
对外部监管抽查，建议预先准备标准化证据包，缩短响应时间并降低合规风险。

## 18. 五步执行清单
第一步：建立 BU、应用身份、成本中心三元映射，确保任何请求都有唯一归属。  
第二步：在 `APIM` 落地配额、令牌计量与路由策略，区分实时与异步路径。  
第三步：将账单与遥测统一写入 `FOCUS` 主账，并在 `Microsoft Fabric` 生成分摊事实表。  
第四步：配置预算电路、异常告警与回退剧本，确保超支风险可自动收敛。  
第五步：按周复盘 `PTU`、`PayGo`、`Global Batch` 配比与业务收益，持续迭代策略。  
落地过程中要坚持“先可追责，再可优化”的原则；如果无法回答“这笔成本来自谁、为什么发生、能否预防”，就说明治理尚未完成。  
建议每次策略升级都附带回归样本与预期财务影响，避免仅凭经验调参。  
对于高敏业务线，可增加预算保护系数与更严格阈值，防止关键场景受噪声流量冲击。  
应把策略效果、预算执行和业务产出放在同一看板，促进平台与业务协同决策。  
若出现连续两周偏差扩大，应启动专项整改，优先检查映射表、路由标签与批处理分类规则。  
每个账期结束后应输出标准复盘报告：包含节省兑现率、超支原因、修复动作、下期改进计划。  
建议把“策略有效期”纳入治理，任何临时规则必须有自动失效时间，避免历史补丁长期遗留。  
对于新接入 BU，先采用保守配额与观察窗口，再逐步放量，降低初期误配置风险。  
当组织规模继续增长时，应提前规划治理域分片，避免单控制平面成为性能瓶颈。  
最终目标不是把成本压到最低，而是在可控风险与可解释预算前提下，把每一单位 Token 投入转化为可衡量业务价值。

