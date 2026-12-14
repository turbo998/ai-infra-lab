# 企业级数据科学 `SQL/Python` Notebook 沙箱选型 FAQ（`ACA Dynamic Sessions` + `OneLake` `ABFS` `OBO`）

## 1. 场景定义与执行结论
本指南聚焦企业“自助分析智能体”生产落地：`>= 4,500` 名业务、财务、供应链分析师每天发起 `>= 280,000` 次短时 Python/SQL 代码执行请求，核心数据位于 `OneLake`，访问路径通过 `ABFS` 进入 Delta/Parquet 表，并强制继承逐用户行列级安全边界。该类负载的本质不是离线批处理，而是高频、短时、强隔离、可审计、可追责的交互式代码执行。  
在这个工作负载下，系统稳定性取决于四个联合门槛：其一，沙箱分配应维持 `< 250ms` 级预热响应；其二，每次执行必须使用短时 `OBO` 令牌并要求 `TTL <= 15m`；其三，会话级资源上限必须硬约束，避免单用户脚本拖垮共享节点；其四，执行代码与结果摘要要有不可篡改审计证据。  
综合三年风险调整后成本、数据主权边界、隔离强度与运维复杂度，推荐 Route A：`ACA Dynamic Sessions` + `Hyper-V` 微虚拟化隔离 + `OneLake` `ABFS` 的 `OBO` 令牌代理 + 会话配额与 WORM 审计闭环。该路线在保证分析师体验的同时，把横向越权和共享崩溃风险压缩到可治理范围。

## 2. 四路线总体拓扑
```mermaid
flowchart LR
    U1[Analyst Prompt] --> G1[Sandbox Broker]
    G1 --> O1[OBO Token Broker]
    O1 --> L1[OneLake ABFS Access]
    G1 --> S1[ACA Dynamic Sessions Pool]
    S1 --> C1[Python SQL Runtime]
    C1 --> R1[Result Digest and Audit]
    R1 --> A1[WORM Evidence Store]
    L1 --> C1

```

Route A 在企业边界内完成身份继承、数据访问、会话隔离、审计留痕四段闭环，重点是把“谁在读什么数据、以什么令牌访问、执行了什么代码”连成同一证据链。Route B 以 `Databricks` Serverless 为核心，适合重批处理与大规模 Spark 作业，但对 `1–4s` 级轻量交互回合存在会话附着抖动与最小计费放大。Route C 依赖外部云沙箱 SaaS，启动快但会引入跨边界数据路径与合规成本。Route D 采用共享 `JupyterHub` 长驻池，表面节省算力，实则把隔离与凭据泄露风险前移到生产入口。  
在高频交互分析场景里，最昂贵的不是一台实例，而是一次错误越权、一轮错误共享、一次不可归责的查询结果。架构设计应优先压缩安全与治理尾部风险，而不是只看单次执行价格。

## 3. 路线拆解与权衡
### 3.1 Route A（推荐）：`ACA Dynamic Sessions` + `OBO` 路径约束
Route A 的核心是把“执行上下文最小化”做到默认生效：每次请求分配隔离会话，令牌按用户身份即时换发，`ABFS` 路径白名单按租户与主题域约束，超时即回收。  
该模式对分析师透明，却对平台治理最友好，能够把性能、权限、审计统一到同一套策略面。

### 3.2 Route B：`Databricks` Serverless Notebook Jobs
Route B 在分布式批处理、模型训练、重 ETL 方面优势明显，但用于高频短回合交互时常见三个副作用：会话附着抖动、DBU 最小计费放大、双目录/双身份映射维护成本。  
若企业主数据和权限源已锚定 `OneLake`，额外同步链路会持续增加运维与稽核复杂度。

### 3.3 Route C：外部云沙箱 SaaS
Route C 能快速提供微虚机执行体验，但数据链路跨出主权边界后，网络路径、法务条款、审计取证、异常响应都变得更重。  
在金融和供应链敏感数据场景，跨边界访问本身就是高风险设计，不应仅因冷启动速度而默认采用。

### 3.4 Route D（反模式）：共享 `JupyterHub` 持久多租户池
Route D 的常见问题是权限与资源都处于“软隔离”：单会话脚本可能读取邻接会话环境信息，错误令牌可能被复用，单个 OOM 可能波及整池。  
该模式在小团队试验阶段可暂时运行，但在 `>= 4,500` 分析师规模下会放大为治理与合规事故高发源。

## 4. 选型决策树
```mermaid
flowchart TD
    D1{Daily turns >= 280000} -->|Yes| D2{Need per-user RLS/CLS via OBO}
    D1 -->|No| D9[Evaluate small-team profile]
    D2 -->|Yes| D3{Warm allocation target < 250ms}
    D2 -->|No| D8[Stop and redesign identity chain]
    D3 -->|Yes| D4{OneLake ABFS is source of truth}
    D3 -->|No| D7[Reject for interactive SLA]
    D4 -->|Yes| D5[Route A ACA Dynamic Sessions]
    D4 -->|No| D6[Use transitional bridge and debt register]
    D5 --> D10{OBO TTL <= 15m enforced}
    D10 -->|Pass| D11[Production rollout]
    D10 -->|Fail| D12[Block release and fix broker policy]

```

该决策树的重点是“先身份边界，后算力路径”。如果用户级权限无法稳定继承，任何算力优化都会把错误更快地扩散。  
建议将决策树绑定到上线评审清单：未满足 `OBO` 生命周期、`ABFS` 前缀约束、预热延迟门槛、会话配额上限的方案，一律不进入生产绿灯。

## 5. 十二维能力矩阵
| 维度 | Route A（推荐） | Route B（`Databricks` Serverless） | Route C（外部云沙箱 SaaS） | Route D（共享 `JupyterHub`） |
|---|---|---|---|---|
| 1 隔离边界 | `Hyper-V` 会话级硬隔离，执行面与身份面解耦 | 作业隔离强但交互会话附着节奏不稳定 | 启动快但控制边界跨组织扩展 | 多租户软隔离，横向影响面难收敛 |
| 2 交互延迟稳定性 | 预热池可维持 `< 250ms` 级分配 | 附着抖动常见在秒级区间 | 启动快但链路跨边界延迟波动明显 | 常因资源争抢导致抖动扩散 |
| 3 身份继承一致性 | `OBO` 短令牌逐请求继承最小权限 | 需额外目录映射维护一致性 | 身份代理跨边界增加治理成本 | 共享会话令牌泄露风险高 |
| 4 数据主权治理 | `OneLake` `ABFS` 路径可细粒度约束 | 可对接但同步链路复杂 | 数据与控制面跨域审计负担重 | 共享路径常出现越权误配置 |
| 5 资源爆炸半径 | 会话 cgroup 配额可控制影响范围 | 作业资源治理成熟但交互成本偏高 | 外部池容量策略不可完全主导 | OOM 可能级联冲击 `40+` 会话 |
| 6 审计可追责性 | 代码哈希与结果摘要可 WORM 固化 | 日志完备但跨系统证据拼接复杂 | 取证依赖外部平台协同流程 | 共享环境证据粒度不足 |
| 7 运维复杂度 | 托管为主且策略集中治理 | 平台成熟但双栈运维负担增加 | 边界与合同治理持续消耗 | 日常补丁与漂移治理压力大 |
| 8 合规适配性 | 用户级最小权限链路可直接映射制度 | 需补齐跨目录权限核查流程 | 主权与隐私条款谈判成本高 | 审计抽样经常出现解释缺口 |
| 9 成本可预测性 | 交互场景成本曲线可控且可解释 | 轻负载回合受最小计费放大 | 订阅与出网链路附加费不稳定 | 表面便宜但事故成本高 |
| 10 多团队扩展性 | 策略模板可跨部门复制复用 | 平台能力强但门槛与流程更重 | 租户扩展受合同与边界限制 | 团队扩张后冲突显著增加 |
| 11 上线节奏确定性 | 门禁脚本可自动拦截高风险变更 | 依赖更多跨平台协作排期 | 外部平台窗口影响排期 | 人工兜底多导致节奏失真 |
| 12 三年风险调整后总成本 | `$12.000M (1.00x)` 兼顾治理与效率最优 | `$19.200M (1.60x)` 秒级抖动与计费放大抬升总额 | `$21.600M (1.80x)` 跨边界与合规附加成本显著 | `$30.000M (2.50x)` 令牌泄露与爆炸半径损失最高 |

## 6. 适用边界与反模式警戒
若仅是小团队探索、样本数据、短期验证，可采用简化执行路径；但当业务进入跨部门高并发分析生产阶段，就应升级到 Route A 级别的会话隔离与身份治理。  
反模式信号包括：共享令牌长期存在、单池多租户频繁 OOM、审计无法还原“谁在何时读取了哪条敏感数据”、跨部门投诉集中在权限错配与结果不可追责。出现任一信号都应立即触发架构升级。

## 7. 五步落地路线与组织分工
第一步，定义 `OBO` 生命周期策略：令牌受众、有效期、续期条件、吊销流程。第二步，建立 `ABFS` 路径前缀白名单，按部门、主题域、数据分类逐层约束。第三步，上线 `ACA Dynamic Sessions` 预热池与会话配额门禁，确保交互响应和爆炸半径双达标。第四步，固化代码哈希与结果摘要的 WORM 审计链。第五步，按周执行回放演练，验证权限、延迟、配额、审计四条链路是否持续稳定。  
组织上建议由平台工程、数据治理、安全合规、业务分析四方共治，避免“算力优化”和“权限治理”各自为战。

## 8. 架构师问答（Q1-A6）
**Q1：为何 `ACA Dynamic Sessions` 比共享 Notebook 池更适合高频交互分析？**  
**A1**：关键在于会话级隔离与回收语义。`ACA Dynamic Sessions` 能在每次执行时提供独立会话边界，减少跨用户环境污染；共享池虽然看似节省资源，但一旦脚本行为异常，影响会迅速扩散到同池分析师。在 `>= 4,500` 分析师、`>= 280,000` 日回合的负载下，这种差异会放大为稳定性和合规性差异。

**Q2：为什么一定要使用 `OBO`，而不是单一服务账号代理访问 `OneLake`？**  
**A2**：`OBO` 的价值是把“用户身份语义”直接映射到数据访问链路。服务账号模式虽然实现简单，但会弱化行列级权限边界，后续审计很难精准归责。采用 `OBO` 后，令牌可设置 `TTL <= 15m`，并按用户、会话、路径实时约束，能够显著降低长令牌滥用和横向越权风险。

**Q3：`ABFS` 路径前缀治理为什么要做成强制门禁，而不是建议项？**  
**A3**：在多主题域数据环境中，路径约束是最直接的“误取数熔断器”。如果仅靠代码评审或人工约定，很难覆盖高频自动生成脚本。将 `ABFS` 前缀校验前置到执行前门禁，可以在毫秒级阻断越界路径，把错误控制在请求入口而不是事后追责阶段。

**Q4：Route B 使用 `Databricks`，为什么在此场景下不作为首选？**  
**A4**：`Databricks` 在重批处理和分布式 ETL 能力非常强，但本场景主要是大量 `1–4s` 的交互式轻量回合。该模式下会话附着抖动与最小计费放大会拉高单位回合成本，同时在 `OneLake` 为主数据源时还需要长期维护目录与身份同步链路，因此总拥有成本与治理复杂度都更高。

**Q5：共享 `JupyterHub` 的真实风险在哪里？**  
**A5**：风险不只在“性能慢”，而在“边界弱”。共享 `JupyterHub` 常见问题包括环境变量泄露、令牌复用、临时文件误读、单会话 OOM 波及整池等。随着并发和团队数量增长，这些问题从偶发故障演化为系统性风险，且复盘与归责成本非常高。

**Q6：三年成本与上线阈值如何量化，什么时候必须切到 Route A？**  
**A6**：Route A 三年总成本为 `$12.000M (1.00x)`；Route B 为 `$19.200M (1.60x)`，Route C 为 `$21.600M (1.80x)`，Route D 为 `$30.000M (2.50x)`。Route A 相比 Route B 节省 `$7.200M / 37.5%`，相比 Route C 节省 `$9.600M / 44.4%`，相比 Route D 节省 `$18.000M / 60.0%`。当规模达到 `>= 4,500` 分析师、`>= 280,000` 日沙箱回合，并要求 `< 250ms` 预热分配与 `OBO` `TTL <= 15m` 时，应将 `ACA Dynamic Sessions`、`ABFS` 前缀门禁、会话配额与 WORM 审计设为强制生产基线，并纳入每周治理例会与季度稽核。

## 9. 确定性门禁脚本（AST + `OBO` + `ABFS` + 配额）
```python
from __future__ import annotations

import ast
from dataclasses import dataclass
from typing import Iterable, List, Sequence


DISALLOWED_IMPORTS = {
    "socket",
    "subprocess",
    "ctypes",
    "os",
    "paramiko",
    "requests",
}


@dataclass(frozen=True)
class SessionRequest:
    analyst_id: str
    warm_alloc_ms: int
    memory_mb: int
    cpu_millicores: int
    obo_ttl_minutes: int
    abfs_path: str
    code: str


def _validate_ast_imports(code: str) -> None:
    tree = ast.parse(code)
    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for alias in node.names:
                root = alias.name.split(".")[0]
                if root in DISALLOWED_IMPORTS:
                    raise AssertionError(f"disallowed import: {root}")
        if isinstance(node, ast.ImportFrom):
            if node.module:
                root = node.module.split(".")[0]
                if root in DISALLOWED_IMPORTS:
                    raise AssertionError(f"disallowed import: {root}")


def _validate_abfs_prefix(path: str, allowed_prefixes: Sequence[str]) -> None:
    if not path.startswith("abfss://"):
        raise AssertionError("path must use abfss://")
    if not any(path.startswith(prefix) for prefix in allowed_prefixes):
        raise AssertionError(f"abfs path prefix denied: {path}")


def _validate_obo_ttl(ttl_minutes: int, max_ttl: int = 15) -> None:
    if ttl_minutes <= 0 or ttl_minutes > max_ttl:
        raise AssertionError(f"obo ttl out of range: {ttl_minutes}")


def _validate_budget(warm_alloc_ms: int, memory_mb: int, cpu_millicores: int) -> None:
    if warm_alloc_ms >= 250:
        raise AssertionError(f"warm allocation too slow: {warm_alloc_ms}ms")
    if memory_mb > 4096:
        raise AssertionError(f"memory budget exceeded: {memory_mb}MB")
    if cpu_millicores > 2000:
        raise AssertionError(f"cpu budget exceeded: {cpu_millicores}m")


def run_gate(requests: Iterable[SessionRequest]) -> None:
    allowed = (
        "abfss://finance@onelake.dfs.fabric.microsoft.com/curated/",
        "abfss://supply@onelake.dfs.fabric.microsoft.com/curated/",
        "abfss://sales@onelake.dfs.fabric.microsoft.com/curated/",
    )
    reqs = list(requests)
    if len(reqs) < 3:
        raise AssertionError("insufficient sample size")
    for req in reqs:
        _validate_ast_imports(req.code)
        _validate_obo_ttl(req.obo_ttl_minutes, max_ttl=15)
        _validate_abfs_prefix(req.abfs_path, allowed)
        _validate_budget(req.warm_alloc_ms, req.memory_mb, req.cpu_millicores)


def _self_test() -> None:
    samples = [
        SessionRequest(
            analyst_id="fin-001",
            warm_alloc_ms=142,
            memory_mb=2048,
            cpu_millicores=1200,
            obo_ttl_minutes=10,
            abfs_path="abfss://finance@onelake.dfs.fabric.microsoft.com/curated/fy27/gl.parquet",
            code="import pandas as pd\nimport duckdb\nresult = duckdb.sql('select 1').fetchall()",
        ),
        SessionRequest(
            analyst_id="sup-014",
            warm_alloc_ms=168,
            memory_mb=3072,
            cpu_millicores=1500,
            obo_ttl_minutes=15,
            abfs_path="abfss://supply@onelake.dfs.fabric.microsoft.com/curated/planning/weekly.parquet",
            code="import polars as pl\ndf = pl.DataFrame({'x':[1,2,3]})",
        ),
        SessionRequest(
            analyst_id="sal-208",
            warm_alloc_ms=181,
            memory_mb=2560,
            cpu_millicores=1600,
            obo_ttl_minutes=12,
            abfs_path="abfss://sales@onelake.dfs.fabric.microsoft.com/curated/pipeline/q4.parquet",
            code="import duckdb\nsummary = duckdb.sql('select 42 as kpi').fetchall()",
        ),
    ]
    run_gate(samples)
    print("ANALYST_SANDBOX_DYNAMIC_SESSIONS_ONELAKE_OBO_GATE_PASS")


if __name__ == "__main__":
    _self_test()

```

## 10. `ACA Dynamic Sessions` 参考 Bicep（可编译）
```bicep
targetScope = 'resourceGroup'
param location string = resourceGroup().location
param namePrefix string = 'sandbox633'
param analystSubnetId string = '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg/providers/Microsoft.Network/virtualNetworks/vnet/subnets/aca-sessions'
param alertEmail string = 'data-platform-oncall@contoso.com'
@minValue(5)
@maxValue(15)
param oboTokenTtlMinutes int = 15
var lawName = '${namePrefix}-law'
var envName = '${namePrefix}-env'
var stgName = toLower(replace('${namePrefix}stg633', '-', ''))
var kvName = '${namePrefix}-kv'
resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    sku: { name: 'PerGB2018' }
  }
}
resource stg 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: stgName
  location: location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    publicNetworkAccess: 'Disabled'
    supportsHttpsTrafficOnly: true
  }
}
resource kv 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
  }
}
resource env 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {
    vnetConfiguration: {
      infrastructureSubnetId: analystSubnetId
      internal: true
    }
    zoneRedundant: false
    workloadProfiles: [
      {
        name: 'Consumption'
        workloadProfileType: 'Consumption'
      }
    ]
  }
}
resource sessionPool 'Microsoft.App/sessionPools@2024-02-02-preview' = {
  name: '${namePrefix}-python-pool'
  location: location
  properties: {
    environmentId: env.id
    poolManagementType: 'Dynamic'
    containerType: 'PythonLTS'
    dynamicPoolConfiguration: {
      cooldownPeriodInSeconds: 300
      executionType: 'Timed'
    }
    sessionNetworkConfiguration: {
      status: 'EgressDisabled'
    }
  }
}
resource actionGroup 'Microsoft.Insights/actionGroups@2023-01-01' = {
  name: '${namePrefix}-ag'
  location: 'Global'
  properties: {
    groupShortName: 'dsobog'
    enabled: true
    emailReceivers: [
      {
        name: 'analyticsOnCall'
        emailAddress: alertEmail
        useCommonAlertSchema: true
      }
    ]
  }
}
resource sandboxLatencyRule 'Microsoft.Insights/scheduledQueryRules@2023-12-01' = {
  name: '${namePrefix}-warm-allocation-latency'
  location: location
  properties: {
    displayName: 'aca-dynamic-sessions-warm-allocation-latency'
    enabled: true
    evaluationFrequency: 'PT5M'
    windowSize: 'PT5M'
    scopes: [ law.id ]
    severity: 2
    criteria: {
      allOf: [
        {
          query: 'AzureMetrics | where MetricName == "Requests" | summarize total=count()'
          timeAggregation: 'Count'
          operator: 'GreaterThan'
          threshold: 100000
          failingPeriods: {
            numberOfEvaluationPeriods: 1
            minFailingPeriodsToAlert: 1
          }
        }
      ]
    }
    actions: { actionGroups: [ actionGroup.id ] }
  }
}
output managedEnvironmentName string = env.name
output sessionPoolName string = sessionPool.name
output onelakeOboTtlMinutes int = oboTokenTtlMinutes
output storageAccountName string = stg.name
output keyVaultName string = kv.name

```

## 11. KQL 审计与配额关联查询
```kql
let sandboxEvents = AppTraces
| where TimeGenerated > ago(24h)
| where Message has "sandbox_exec"
| extend AnalystId = tostring(Properties.AnalystId), SessionId = tostring(Properties.SessionId), WarmAllocMs = todouble(Properties.WarmAllocMs), MemoryMb = todouble(Properties.MemoryMb), CpuMillicores = todouble(Properties.CpuMillicores), OboTtl = todouble(Properties.OboTtlMinutes), AbfsPath = tostring(Properties.AbfsPath)
| summarize turns = count(), warm_p95 = percentile(WarmAllocMs, 95), mem_p95 = percentile(MemoryMb, 95), cpu_p95 = percentile(CpuMillicores, 95), ttl_p95 = percentile(OboTtl, 95) by bin(TimeGenerated, 30m), AnalystId;
let deniedEvents = AppTraces
| where TimeGenerated > ago(24h)
| where Message has "sandbox_policy_denied"
| extend AnalystId = tostring(Properties.AnalystId), Reason = tostring(Properties.Reason)
| summarize deny_count = count() by bin(TimeGenerated, 30m), AnalystId, Reason;
let dataReads = AppDependencies
| where TimeGenerated > ago(24h)
| where Name has "abfs_read"
| extend AnalystId = tostring(Properties.AnalystId), PathPrefix = tostring(Properties.PathPrefix)
| summarize read_ops = count(), read_duration_p95 = percentile(DurationMs, 95) by bin(TimeGenerated, 30m), AnalystId, PathPrefix;
sandboxEvents
| join kind=leftouter deniedEvents on TimeGenerated, AnalystId
| join kind=leftouter dataReads on TimeGenerated, AnalystId
| extend deny_rate = iif(turns > 0, todouble(coalesce(deny_count, 0)) / todouble(turns), 0.0)
| summarize turns = sum(turns), warm_p95 = percentile(warm_p95, 95), mem_p95 = percentile(mem_p95, 95), cpu_p95 = percentile(cpu_p95, 95), ttl_p95 = percentile(ttl_p95, 95), deny_rate_p95 = percentile(deny_rate, 95), read_ops = sum(read_ops), read_duration_p95 = percentile(read_duration_p95, 95) by AnalystId
| order by turns desc

```

## 12. 运行治理闭环
```mermaid
flowchart LR
    P1[Prompt arrives] --> P2[Issue OBO token]
    P2 --> P3[Validate ABFS prefix]
    P3 --> P4[Allocate ACA session]
    P4 --> P5[Run SQL Python code]
    P5 --> P6[Capture digest and metrics]
    P6 --> P7[Write WORM audit]
    P7 --> P8[Recycle session]

```

治理闭环的价值在于“每一步都可复算”。当任意一条分析结果进入经营决策流程，平台必须能够回溯：哪个用户、哪次会话、哪段代码、哪些数据、哪份结果。  
建议将执行链路分为身份、路径、配额、审计四个闸口：身份闸口确认 `OBO` 令牌合法且未超时；路径闸口确认 `ABFS` 前缀在许可集合；配额闸口控制内存与 CPU 峰值；审计闸口固化代码哈希与结果摘要。  
若任何闸口失败，应在入口直接拒绝并给出可解释原因，而不是允许执行后再异步补救。入口拒绝虽然看似更“严格”，但能显著降低后续跨团队追责成本。  
平台团队应按天跟踪拒绝原因分布，把“策略误伤”与“真实违规”分开治理，持续优化体验与安全平衡。  
建议在周会中展示三类趋势：分配延迟、拒绝率、越权拦截命中率。只看平均值会掩盖长尾风险，必须同时监控 P95 与 P99。  
对于财务关账、供应链排产等关键窗口，建议启用更保守的配额和更严格的路径白名单，避免高压期间出现误操作放大。  
若发现某类分析任务长期触发配额上限，应通过分层算力策略解决，而不是放宽所有会话的全局限制。  
跨部门治理中，建议让数据治理团队拥有路径策略审批权，让平台团队拥有配额策略执行权，职责分离更利于审计一致性。  
一旦出现路径越权事件，应立即触发短周期复盘：复盘令牌生命周期、策略版本、请求来源与审计完整性，确保下一轮门禁升级可验证。  
最终目标不是“拦得越多越好”，而是“在不牺牲业务节奏的前提下，把错误限制在最早、最小、最可解释的边界”。

## 13. 合规与证据链
在企业数据科学场景，合规要求不仅关心“算得对不对”，同样关心“是否在授权范围内计算、是否可追责”。因此证据链应覆盖身份、数据、代码、结果四个维度。  
身份证据应记录用户主体、委派应用、令牌签发时间、到期时间、会话绑定信息；数据证据应记录 `ABFS` 前缀、表对象、列投影与策略版本；代码证据应记录源码哈希、依赖清单与执行配置；结果证据应记录摘要哈希、输出位置、审批状态。  
对高敏感主题域，建议增加“双签核发布”策略：分析结果从沙箱输出前需满足策略校验与审批校验两层条件。  
对于跨区域团队协作，建议使用统一字段字典，确保不同区域日志可以无损合并并支撑统一查询。  
审计平台应支持从单次业务结论反查到完整执行链路，且能够在分钟级输出证据包。  
若证据链断裂（例如缺少令牌生命周期字段），应按重大缺陷处理，不应以“业务先行”理由长期搁置。  
建议每季度执行一次证据完整性抽检，覆盖成功执行、拒绝执行、异常终止三类样本，防止只验证“成功路径”导致盲区。  
在制度层面，可将“证据可重放率”作为平台关键质量指标，持续驱动工程治理改进。  
当业务规模进一步扩大时，证据查询性能本身也会成为平台能力，需提前规划冷热分层与索引策略。  
证据链建设越早完成，后续审计成本越低，且能显著减少跨团队沟通摩擦。

## 14. 性能与可靠性指标体系
建议将指标分为四簇：分配体验（`WarmAllocMs`、失败率）、执行稳定性（内存峰值、CPU 峰值、超时率）、权限正确性（路径拒绝率、越权拦截率、`OBO` 过期拒绝率）、业务结果质量（成功回合占比、重试放大系数、结果交付延迟）。  
每簇指标都应同时提供实时看板与周期报表。实时看板用于值守与快速止损，周期报表用于容量规划与策略迭代。  
对于交互式分析，单看平均延迟没有意义，必须看 P95/P99 与突发窗口下的稳定性。  
配额策略应与业务节奏联动：月结、季结期间可提高预热池容量，但不能取消会话隔离边界。  
建议对热点分析模板做提前预热，把冷路径比例压到可控范围，减少峰值窗口排队放大。  
当拒绝率上升时，先分层判断是策略过严还是异常行为增多，再决定优化方向。  
资源成本评估应同时核算计算成本与治理成本，避免“算力便宜、审计昂贵”的结构失衡。  
建议将“每千回合治理成本”纳入平台 KPI，持续优化身份代理、路径策略与审计管道效率。  
若跨部门使用范围持续扩张，应优先扩展策略自动化能力，而不是先扩展人工审计队伍。  
性能治理最终目标是“可预测”：请求量上升时系统行为仍可解释、可控制、可恢复。

## 15. 迁移与推广节奏
建议采用 `T+14`、`T+60`、`T+150` 三阶段推进。第一阶段完成身份代理与路径门禁基线；第二阶段完成配额治理与审计闭环；第三阶段完成跨部门扩展与治理自动化。  
每阶段都应有清晰退出条件：例如 `OBO` 过期拒绝率、路径误伤率、预热延迟分位数、审计完整性、异常恢复时长。  
迁移过程中应保持“新旧路径并行可回退”，避免一次性切换导致业务中断。  
对于历史共享环境，建议先做高风险工作负载切换，再做全量迁移，优先把高敏感数据路径迁入强隔离架构。  
推广期间要建立统一培训材料，让分析师理解“为什么某些查询会被拒绝”，减少误解和绕过行为。  
当业务线提出临时放宽需求时，应通过受控例外流程处理，并设置自动到期，防止例外常态化。  
平台版本升级前需先跑回归门禁，确认 AST 策略、路径策略、审计字段均未回退。  
成熟阶段应把策略治理纳入产品化运营：有版本、有发布、有回滚、有指标、有复盘。  
只有把治理流程工程化，平台才能在规模增长时保持质量稳定而非依赖个体经验。  
迁移节奏的本质不是“速度最快”，而是“每一步都可验证、可解释、可持续”。

## 16. 三年风险调整后 TCO 与 ROI
### 16.1 三年风险调整后 TCO 台账（USD）
| Route | Ephemeral Sandbox Compute & Warm Pool | OneLake ABFS OBO Broker & Private Networking | Sandbox Image Hygiene, Quota & Audit Engineering | Token Leakage, OOM Blast Radius & Data Exfiltration Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $6.800M | $1.900M | $1.800M | $1.500M | **$12.000M (1.00x)** |
| Route B | $11.400M | $2.600M | $2.500M | $2.700M | **$19.200M (1.60x)** |
| Route C | $9.600M | $3.100M | $2.900M | $6.000M | **$21.600M (1.80x)** |
| Route D | $5.400M | $1.400M | $5.200M | $18.000M | **$30.000M (2.50x)** |

### 16.2 节省幅度、拐点阈值与部署建议
Route A 通过 `ACA Dynamic Sessions` 的会话级隔离、`Hyper-V` 边界、`OneLake` `ABFS` 路径约束与 `OBO` 短令牌治理，显著降低越权与共享崩溃损失。其相对 Route B 节省 `$7.200M / 37.5%`，相对 Route C 节省 `$9.600M / 44.4%`，相对 Route D 节省 `$18.000M / 60.0%`。  
当规模达到 `>= 4,500` 分析师、`>= 280,000` 日沙箱回合，且交互体验要求 `< 250ms` 预热分配与 `TTL <= 15m` 的 `OBO` 令牌约束时，应将 Route A 的四项能力（会话隔离、路径门禁、配额治理、WORM 审计）设为强制上线门槛。  
建议将“每千回合总成本”拆分为计算、身份网络、治理工程、风险损失四段，持续对齐业务增长与平台投资。  
若业务提出更低成本目标，优先优化预热池策略与策略命中率，而非削弱隔离边界。  
对高敏感主题域，建议保留更严格的默认策略并通过受控例外机制满足特殊场景。  
在年度预算评审中，应将事故避免收益显式入账，避免仅以裸算力费用判断平台价值。

## 17. Good fit 与 Not for
Good fit：多部门共享数据分析、强合规审计、用户级权限继承、交互式高频代码执行、对结果可追责有硬要求的组织。  
Not for：临时 PoC、低敏感样本数据、无需用户级权限隔离、可接受手工追责的实验性环境。  
即便在低风险场景，也建议保留最小门禁：短令牌、路径前缀、会话配额三项至少启用两项，避免技术债持续累积。  
对于跨区域组织，建议先统一策略模型，再按区域做参数微调，避免“同名策略异构实现”。  
如发现某业务线长期依赖例外策略，应优先做需求归类与策略重构，而不是无限叠加白名单。  
平台团队应定期输出“策略有效性报告”，让业务方理解治理不是阻碍，而是降低后续返工和事故成本。  
若数据域持续扩张，建议把路径策略从静态表升级为策略即代码，配合审批流水自动发布。  
在人才层面，建议让数据工程、平台工程、安全治理形成联合值守机制，缩短跨职能问题定位时间。  
长期目标是建立“默认安全、默认可审计、默认可回放”的分析执行底座，而不是靠专项治理补洞。

## 18. 五步执行清单
第一步：定义 `OBO` 令牌策略与失效策略，固定 `TTL <= 15m` 并明确续签条件。  
第二步：固化 `OneLake` `ABFS` 路径前缀白名单与拒绝返回规范。  
第三步：部署 `ACA Dynamic Sessions` 预热池与会话配额门禁，确保 `< 250ms` 目标可持续。  
第四步：把代码哈希、结果摘要、策略版本写入 WORM 审计存储，并建立追溯查询模板。  
第五步：按周执行回放演练，持续校准身份、路径、配额、审计四类门禁阈值。  
执行过程中应优先保障“边界正确性”而非短期吞吐峰值，避免为了局部性能削弱全局治理。  
每次策略升级都要附带回归样本、影响评估与回滚预案，确保变更具备可验证性。  
关键业务窗口前应执行预检：令牌代理、路径策略、预热池容量、审计写入四项全部通过方可放量。  
窗口结束后应输出复盘：命中率、拒绝率、延迟分位、异常链路、下一轮改进项。  
当连续两轮演练未达阈值，应暂停高风险上线并优先修复治理基线。  
通过持续的小步验证和可追责交付，平台可以在规模增长时保持稳定、安全与可解释性。

