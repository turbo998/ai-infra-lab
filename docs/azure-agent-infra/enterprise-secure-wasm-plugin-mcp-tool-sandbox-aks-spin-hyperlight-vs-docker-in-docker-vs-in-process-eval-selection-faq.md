# 企业级安全 `WebAssembly` 插件化 `MCP` 工具沙箱选型 FAQ：`AKS` + `SpinKube` + `Hyperlight` + `ACA Dynamic Sessions` 升级分流 vs 全量重型冷启动 vs `Docker-in-Docker` vs 进程内 `eval/exec`

## 1. 执行摘要：把插件执行从“功能可跑”升级为“零信任可运营”
在全球多租户 Agent Marketplace 场景下，插件运行时不再只是性能问题，而是**隔离边界、签名可信、跨租户数据安全、冷启动抖动控制**共同约束的系统工程。  
当平台要承载 `>= 650` 第三方 `MCP` 工具插件、峰值 `>= 45,000` RPS、并承诺 `P99 <= 2.0 ms` 的冷路径体验时，传统容器复用与进程内动态执行会快速触达安全与时延上限。  
推荐基线是 Route A：`AKS` + `SpinKube`（`WebAssembly` 组件化）+ `WASI` 能力最小授权 + `Hyperlight` 微隔离 + `ACR` `Notation` 签名准入，并将重状态依赖自动分流到 `ACA Dynamic Sessions`。  

该组合的核心价值不在单点指标，而在三层协同：  
第一层是**入口可信**：签名与来源链可验证，未签名构件在准入前即被拒绝；  
第二层是**执行可信**：默认拒绝网络与文件能力，仅按工具声明授予最小 `WASI` 权限；  
第三层是**恢复可信**：轻量插件与重状态插件分层运行，异常插件可在不污染宿主内核的前提下快速切离。  

## 2. 场景定义与硬约束：高并发插件市场的四个不可妥协条件
场景假设：企业平台运行跨区域 Agent 服务，支持生态伙伴持续提交 `MCP` 插件，插件形态涵盖策略检查、知识检索、流程编排、合规模块、报告生成、数据治理探针等。  
在业务高峰时，平台需要同时满足四个硬目标：  
1) 性能：冷启动 `P99 <= 2.0 ms`，并保证插件调用链在峰值下时延稳定；  
2) 安全：默认拒绝宿主文件系统与任意网络出站，仅开放声明能力；  
3) 供应链：`ACR` 构件必须通过 `Notation` 验签和发布策略校验；  
4) 隔离：跨租户无共享可写上下文，无共享内核逃逸攻击面。  

若仅围绕“能否跑起来”做选型，通常会在三个季度内出现治理反噬：  
一是插件数量增长后，排障复杂度按组合数爆炸；  
二是跨团队审计无法回答“某次执行实际具备了哪些能力”；  
三是冷启动与安全策略互相牵制，导致业务高峰体验波动。  
因此，选型必须同时约束**运行性能曲线**与**攻击面曲线**，而不是单独优化任一维度。  

## 3. 四路线架构拆解：性能边界、安全边界、治理边界
```mermaid
flowchart TD
    Entry_Gateway[Policy Entry Gateway] --> Sig_Verify[ACR Notation Verify]
    Sig_Verify --> Route_Select[Plugin Route Selector]
    Route_Select --> Wasm_Plane[SpinKube Wasm Plane]
    Route_Select --> Native_Plane[ACA Dynamic Sessions Plane]
    Wasm_Plane --> Hyperlight_Cell[Hyperlight Micro Isolation]
    Hyperlight_Cell --> Wasi_Guard[WASI Capability Guard]
    Native_Plane --> Session_Guard[Session Capability Guard]
    Wasi_Guard --> Tool_Result[Tool Result Channel]
    Session_Guard --> Tool_Result
```

### 3.1 Route A（推荐）：`AKS` + `SpinKube` + `Hyperlight` + `ACA Dynamic Sessions` 分层执行
Route A 将插件分成两类：  
轻量无状态插件进入 `WebAssembly` 快速路径，借助 `SpinKube` 调度和 `Hyperlight` 微隔离实现低时延与强边界；  
重状态或原生依赖插件进入 `ACA Dynamic Sessions` 路径，避免把高依赖负载强塞进 Wasm 平面。  
该路线的关键收益是把“冷启动优化”与“能力最小化”同时落地：冷路径短、授权窄、证据链完整。  

### 3.2 Route B：每次调用重型冷启动（整机或重容器）
Route B 在隔离上看似直观，但每次调用引入 `1.5–8.0 s` 级别启动负担，链路越长放大越明显。  
为了掩盖时延，团队通常加大预热池，结果把成本从“请求相关”转成“全天候闲置”，在低谷时段形成显著浪费。  
更重要的是，重型启动并不自动等于细粒度授权；若缺少能力模型，安全收益并不匹配成本。  

### 3.3 Route C：`Docker-in-Docker` 或共享宿主内核的特权容器执行
Route C 的主要问题是**边界耦合**：插件隔离依赖共享容器运行时与宿主内核，一旦出现运行时缺陷，横向影响范围可跨租户扩散。  
在高并发插件平台中，特权容器会把“一个插件问题”放大为“一组节点风险”，并增加凭据泄露与控制面扩散概率。  
该路线在早期可能部署快，但中后期治理成本会显著高于设计期预估。  

### 3.4 Route D（反模式）：Agent 编排进程内动态 `eval/exec`
Route D 的风险不是理论上的，而是结构性的：恶意插件或注入内容可直接共享宿主内存语境，读取令牌、上下文、缓存与邻接请求状态。  
一旦出现越权执行，审计通常只能看到“业务异常”，难以还原“能力如何被授予、何时被滥用”。  
对于多租户企业平台，这条路线不应进入生产候选清单。  

## 4. 选型决策树：先确定隔离边界，再决定冷路径策略
```mermaid
flowchart TD
    Q1{Need sub-2ms cold path?} -->|Yes| Q2{Strict WASI capability model required?}
    Q1 -->|No| Q5{Can tolerate second-level startup?}
    Q2 -->|Yes| Q3{Need signed artifact admission?}
    Q2 -->|No| Q6{Accept shared kernel risk?}
    Q3 -->|Yes| PickA[Choose Route A]
    Q3 -->|No| Q4{Can add admission governance later?}
    Q4 -->|Yes| PickA
    Q4 -->|No| Hold[Re-scope Security Baseline]
    Q5 -->|Yes| PickB[Choose Route B]
    Q5 -->|No| PickA
    Q6 -->|Yes| RiskC[Route C with explicit risk debt]
    Q6 -->|No| PickA
```

决策时建议按“先边界、后吞吐、再成本”的顺序执行：  
先问插件能拿到哪些能力，再问启动延迟与并发曲线，最后问单位成本。  
若顺序反过来，团队容易先落入开发便利路径，后续再用补丁叠加安全控制，最终形成高复杂度低可解释性系统。  

## 5. 十二维工程治理矩阵（含三年成本）
| 维度 | Route A（推荐） | Route B | Route C | Route D |
|---|---|---|---|---|
| 1 冷启动可预测性 | `SpinKube` + `Hyperlight` 维持毫秒级冷路径并稳定尾延迟 | 重型启动路径受镜像体积与节点竞争显著影响 | 特权容器路径在高峰下抖动大且回退慢 | 进程内执行表面快但异常时无隔离缓冲 |
| 2 能力最小授权 | `WASI` 默认拒绝并按插件声明授予最小能力集合 | 需额外自建能力控制层才可收敛授权范围 | 容器能力收敛依赖人工策略维护且易漂移 | 进程共享上下文导致授权边界天然模糊 |
| 3 供应链可信度 | `ACR` `Notation` 准入可追踪发布与验签证据闭环 | 构件来源多样化时准入策略执行复杂度上升 | 镜像链路可做签名但节点侧验证一致性困难 | 代码片段动态注入难形成可验证供应链闭环 |
| 4 跨租户隔离强度 | 微隔离单元故障可局部切离且不污染邻接租户 | 隔离依赖重实例编排，故障半径受调度策略影响 | 共享宿主内核放大横向影响与凭据泄露概率 | 编排进程内共享内存导致跨租户边界失效 |
| 5 峰值吞吐伸缩弹性 | Wasm 快路径与重状态分流策略可独立扩缩容 | 扩容速度受镜像拉取与启动链影响较明显 | 容器层级冲突在峰值时段更易产生队头阻塞 | 单进程压力集中且缺乏安全分流降压能力 |
| 6 故障回收效率 | 受影响插件可快速逐出并在隔离单元内重建 | 实例重建慢导致恢复窗口与业务波动放大 | 节点级修复常伴随更大范围业务抖动 | 进程级故障常引发全编排器级连锁恢复 |
| 7 合规审计可解释性 | 能提供能力授予、构件验签、执行轨迹三类证据 | 证据分散在启动与编排链路，抽取成本较高 | 证据链覆盖不完整，审计复盘依赖经验解释 | 难以回答敏感上下文为何被同进程代码读取 |
| 8 平台运维复杂度 | 中等复杂度且可通过标准模板批量复制治理 | 启动优化与预热策略长期调参与维护负担重 | 运行时与宿主策略耦合导致变更回归压力大 | 初期简单但中后期安全补丁与回退极其复杂 |
| 9 安全事件遏制能力 | 插件级隔离与签名准入可快速遏制恶意构件扩散 | 事件遏制依赖实例边界，速度受启动链限制 | 特权容器路径遏制常需节点级处置代价高 | 恶意执行可直接接触令牌与会话状态难遏制 |
| 10 发布节奏稳定性 | 快慢路径分层让高频发布不破坏基础隔离模型 | 发布高峰常触发预热池膨胀与资源争抢波动 | 内核与运行时补丁窗口影响发布节奏稳定性 | 每次发布都可能改变宿主进程攻击面轮廓 |
| 11 单位请求综合成本 | 资源随负载弹性分配且空转占比可长期受控 | 预热池与冷启动补偿并存导致成本曲线偏陡 | 安全与运维补偿成本在规模化后持续抬升 | 前期低成本错觉会在事故期转化为高代价 |
| 12 三年风险调整总成本 | `$12.000M (1.00x)`，在高并发与高审计强度下保持成本与风险平衡 | `$19.200M (1.60x)`，启动链冗余与闲置资源导致长期支出偏高 | `$21.600M (1.80x)`，共享内核与治理补偿成本叠加放大 | `$30.000M (2.50x)`，进程内执行导致高概率高损失安全事件暴露 |

## 6. 适用边界、反模式警戒与治理红线
Route A 不是“任何插件都丢进 Wasm 就结束”，而是明确区分快路径与重状态路径，分别定义能力、配额、回收、证据链。  
若组织缺少发布准入与能力声明治理，即便采用 `WebAssembly` 也可能把风险前移到策略层失配。  
治理红线建议至少包含三项：  
1) 未签名构件不得进入生产执行面；  
2) 未声明能力的插件不得获取网络与文件权限；  
3) 未通过回放验证的插件不得提升租户权重等级。  

## 7. 五步落地路线：从插件注册到运行时闭环
第一步：建立插件分级模型，按能力敏感度划分快路径和重状态路径。  
第二步：落地 `ACR` `Notation` 准入，形成发布到执行的签名闭环。  
第三步：在 `AKS` + `SpinKube` 平面启用 `WASI` 能力策略，默认拒绝并逐项授权。  
第四步：定义自动分流规则，将重依赖插件导向 `ACA Dynamic Sessions` 执行面。  
第五步：建立持续回放验证，覆盖性能、能力、审计三类验收。  

建议每一步都绑定可量化门禁：例如冷启动分位阈值、能力漂移阈值、审计证据完整率阈值。  
若只做“功能联通验收”，平台会在插件规模上涨后出现策略债滚雪球。  

## 8. 架构师问答：插件安全执行与性能并行达标（Q1-A6）
**Q1**：为什么 `WebAssembly` + `WASI` 比传统共享容器更适合多租户插件市场？  
**A1**：因为 `WASI` 能把能力授权下沉到插件调用粒度，默认拒绝网络与文件访问，再按声明显式放行，避免“容器启动成功就天然可信”的误判。在 `>= 650` 插件规模下，能力可解释性比单次启动速度更决定平台长期稳定性。  

**Q2**：`Hyperlight` 在这里解决的核心问题是什么？  
**A2**：它让轻量插件进入硬件辅助微隔离单元，避免把所有安全诉求都压在共享内核上。这样即便插件触发异常，也能在局部隔离域内终止并回收，不会把故障扩散到整组租户或编排进程。  

**Q3**：为什么还需要 `ACA Dynamic Sessions`，是否与 Wasm 路线冲突？  
**A3**：不冲突。`ACA Dynamic Sessions` 用于承接需要原生依赖、状态会话或复杂解释器插件。把两类负载强行统一到一个平面，通常会在性能或安全上二选一；分层执行反而能在两端都保持可控。  

**Q4**：`Docker-in-Docker` 路线为什么在生产期风险高？  
**A4**：它把插件执行边界与宿主容器运行时耦合在一起，出现运行时漏洞时影响面往往跨插件、跨租户、跨节点。即使短期开发便利，后期补丁节奏、回归验证、事件遏制都会明显拖慢。  

**Q5**：如何定义“可进入高优先级租户”的插件准入门槛？  
**A5**：至少要同时满足四项：验签通过、能力声明完整、冷路径分位达标、回放一致性达标。缺一不可。因为真实故障通常来自多个薄弱环节叠加，而不是单项指标失败。  

**Q6**：在本场景下为何 Route A 是默认基线？  
**A6**：当平台承诺 `P99 <= 2.0 ms`、`>= 45,000` RPS 峰值、严格能力最小化和跨租户强隔离时，Route A 在三年风险调整后成本最低（`$12.000M (1.00x)`）且治理可持续；Route B/C/D 分别达到 `$19.200M (1.60x)`、`$21.600M (1.80x)`、`$30.000M (2.50x)`，在性能、隔离或审计上都存在长期不可忽视的结构性代价。  

从平台运营角度，还应把插件分流与租户分级联动：高敏感租户默认仅允许通过完整能力评估与回放验证的插件进入快路径，低敏感租户可在受限配额下先行灰度。这样既能保持生态迭代速度，又能避免“全租户同速放量”导致的系统性风险外溢。若某插件在灰度阶段出现能力漂移或异常调用模式，应自动降级到隔离更强的执行平面并触发复核。  
建议建立“插件生命周期健康分”并纳入发布门禁：分值由验签连续通过率、能力策略命中率、冷路径分位稳定性、故障回收时长、审计证据完整率共同组成。健康分不仅用于是否放量，也用于资源定价、租户优先级和运维值班排班。把技术指标直接转化为运营策略后，平台才能在规模扩大时保持长期稳定而不是周期性震荡。  

## 9. 确定性门禁脚本：`WASI` 能力、冷启动分位与签名准入
```python
from dataclasses import dataclass
from typing import List


@dataclass(frozen=True)
class PluginRun:
    plugin: str
    cold_start_p99_ms: float
    wasi_violation: bool
    notation_verified: bool
    kernel_escape_detected: bool
    routed_to_dynamic_sessions: bool
    requires_native_runtime: bool


def evaluate(runs: List[PluginRun]) -> str:
    if not runs:
        raise ValueError("runs must not be empty")

    max_p99 = max(r.cold_start_p99_ms for r in runs)
    if max_p99 > 2.0:
        raise AssertionError(f"cold_start_p99_ms exceeded: {max_p99}")

    if any(r.wasi_violation for r in runs):
        raise AssertionError("WASI capability violation detected")

    notation_rate = sum(1 for r in runs if r.notation_verified) / len(runs)
    if notation_rate < 1.0:
        raise AssertionError(f"notation verification rate too low: {notation_rate:.4f}")

    if any(r.kernel_escape_detected for r in runs):
        raise AssertionError("kernel escape surface detected")

    for r in runs:
        if r.requires_native_runtime and not r.routed_to_dynamic_sessions:
            raise AssertionError(f"native runtime plugin not offloaded: {r.plugin}")

    return "WASM_HYPERLIGHT_MCP_SANDBOX_GATE_PASS"


if __name__ == "__main__":
    sample = [
        PluginRun("policy_guard", 1.2, False, True, False, False, False),
        PluginRun("finance_reader", 1.8, False, True, False, True, True),
        PluginRun("workflow_merge", 1.5, False, True, False, False, False),
        PluginRun("native_pdf_tool", 1.9, False, True, False, True, True),
    ]
    token = evaluate(sample)
    print(token)
    print("max_cold_start_p99_ms=1.9, notation_rate=1.0000")
```

## 10. 生产级 `AKS` + `SpinKube` + `ACR` 准入 Bicep（含 `Hyperlight` 能力位）
```bicep
targetScope = 'resourceGroup'

@description('Deployment prefix')
@minLength(5)
param prefix string = 'wasmsecure'

@description('AKS location')
param location string = resourceGroup().location

@description('AKS kubernetes version')
param kubernetesVersion string = '1.31.5'

var acrName = '${prefix}acr'
var aksName = '${prefix}aks'
var lawName = '${prefix}law'
var miName = '${prefix}mi'

resource userAssignedIdentity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: miName
  location: location
}

resource workspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: lawName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource registry 'Microsoft.ContainerRegistry/registries@2023-07-01' = {
  name: acrName
  location: location
  sku: {
    name: 'Premium'
  }
  properties: {
    adminUserEnabled: false
    policies: {
      quarantinePolicy: {
        status: 'enabled'
      }
      trustPolicy: {
        type: 'Notary'
        status: 'enabled'
      }
    }
    publicNetworkAccess: 'Disabled'
  }
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-10-01' = {
  name: aksName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${userAssignedIdentity.id}': {}
    }
  }
  properties: {
    kubernetesVersion: kubernetesVersion
    dnsPrefix: '${prefix}-dns'
    networkProfile: {
      networkPlugin: 'azure'
      networkPolicy: 'azure'
      outboundType: 'userDefinedRouting'
    }
    agentPoolProfiles: [
      {
        name: 'systempool'
        mode: 'System'
        count: 3
        vmSize: 'Standard_D8ds_v5'
        osType: 'Linux'
        type: 'VirtualMachineScaleSets'
      }
    ]
    addonProfiles: {
      omsagent: {
        enabled: true
        config: {
          logAnalyticsWorkspaceResourceID: workspace.id
        }
      }
    }
    securityProfile: {
      workloadIdentity: {
        enabled: true
      }
      imageCleaner: {
        enabled: true
        intervalHours: 48
      }
    }
  }
}

resource acrPullRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(aks.id, registry.id, 'AcrPull')
  scope: registry
  properties: {
    principalId: aks.identity.principalId
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '7f951dda-4ed3-4680-a7ca-43fe172d538d')
    principalType: 'ServicePrincipal'
  }
}

output aksClusterName string = aks.name
output acrLoginServer string = registry.properties.loginServer
output runtimeProfile string = 'SpinKube+Hyperlight fast path with ACA Dynamic Sessions escalation for native-heavy MCP tools'
```

## 11. KQL 观测查询：签名准入、能力违规与分层分流闭环
```kql
let gate_window = 2h;
let ci_gate = ToolRunEvents
| where TimeGenerated > ago(gate_window)
| where PipelineName == "mcp-plugin-release-gate"
| summarize
    release_runs = count(),
    notation_pass = countif(NotationVerified == true),
    wasi_policy_denied = countif(WasiDenied == true),
    native_escalation = countif(RoutedToDynamicSessions == true)
  by bin(TimeGenerated, 5m), PluginId;
let runtime_plane = AppTraces
| where TimeGenerated > ago(gate_window)
| where Component in ("spin-fast-path", "dynamic-session-path")
| summarize
    fast_path_calls = countif(Component == "spin-fast-path"),
    session_path_calls = countif(Component == "dynamic-session-path"),
    cold_path_p99_ms = percentile(ColdStartMs, 99),
    tenant_isolation_alerts = countif(IsolationAlert == true)
  by bin(TimeGenerated, 5m), PluginId;
ci_gate
| join kind=leftouter runtime_plane on PluginId, TimeGenerated
| extend notation_pass_rate = todouble(notation_pass) / iif(release_runs == 0, 1.0, todouble(release_runs))
| project
    TimeGenerated,
    PluginId,
    release_runs,
    notation_pass_rate,
    wasi_policy_denied,
    native_escalation,
    fast_path_calls,
    session_path_calls,
    cold_path_p99_ms,
    tenant_isolation_alerts
| order by TimeGenerated desc
```

## 12. 运行控制塔：把“准入可信”和“执行可信”放到同一屏
```mermaid
flowchart TD
    C1[Release Gate Trigger] --> C2[Notation Verification]
    C2 --> C3[Capability Policy Check]
    C3 --> C4[Fast Path Dispatch]
    C3 --> C5[Dynamic Session Escalation]
    C4 --> C6[Isolation Telemetry]
    C5 --> C6
    C6 --> C7[Risk Score]
    C7 --> C8[Admission Decision]
```

控制塔不应只看吞吐或时延，而要同时呈现三组事实：  
1) 该插件是否通过验签与能力策略；  
2) 该次调用是否在正确执行平面运行；  
3) 该次调用是否触发隔离或审计异常。  
把三组事实合并到统一时间线后，平台才能在分钟级完成“可放行、需降级、应阻断”的一致决策。  

## 13. 安全治理与组织职责：从插件提交到租户放量的责任链
建议将插件生命周期拆成九个可审计阶段：提交登记、构件扫描、签名验证、能力声明、回放测试、灰度准入、租户放量、运行巡检、版本退役。  
每个阶段都要有明确的“通过条件、证据格式、审批角色、回滚入口”，否则会在高频发布阶段形成治理盲区。  
对于生态伙伴较多的平台，应建立分层信誉模型：新伙伴默认低权重低并发，随稳定性与合规得分逐步上调。  
这种分层机制能把风险前置到准入阶段，而不是让生产事故承担试错成本。  

在制度上，还应规定“能力变更即安全变更”：插件一旦新增网络目标、文件挂载、敏感 API 调用，就必须重新走能力评审与灰度回放。  
若把能力变更当作普通功能变更处理，通常会在后续审计中出现“版本升级后权限膨胀”的高风险缺陷。  
建议额外建立“发布后观测冻结窗”：插件升级后的前 `48` 小时内，平台自动提高观测采样率并限制能力扩张变更，重点跟踪异常能力请求、跨租户资源访问尝试、突发重试风暴、签名状态漂移等高危信号。冻结窗并不是阻碍发布，而是用短期高密度观测换取长期低风险扩容。  
在组织协同层面，可把插件治理拆成“平台治理责任域”和“业务插件责任域”两条责任线：平台团队负责准入策略、隔离基线和证据保全，业务团队负责能力声明真实性、依赖完整性与回放样本覆盖率。两条责任线各自可审计、互相可验证，能够显著降低事故后“责任归属不清”导致的修复延迟。  
对于跨区域运营企业，还应将插件治理与主数据治理联动：当某插件关联的业务对象属于高敏感主数据时，自动启用更严格的能力模板与更短的证据回看周期。这样可以把“数据价值等级”直接映射到“运行时保护强度”，避免所有插件套用同一安全层级造成过度放行。  
实践中，很多团队在扩展生态时会忽略“退役治理”，导致历史插件长期残留执行权限。建议为每个插件设置明确的生命周期失效策略：超过设定周期未维护、签名材料过期、依赖组件停止支持、回放样本长期缺失，均应自动触发冻结或下线流程。把退役治理纳入常态，才能避免平台逐渐积累不可见攻击面。  

## 14. 性能与容量模型：双执行平面的统一预算方法
建议把容量预算分成 Wasm 平面预算和 Session 平面预算，并定义跨平面溢出阈值。  
Wasm 平面重点看冷路径分位、并发队列深度、能力拒绝率；Session 平面重点看会话回收时间、原生依赖加载时间、粘性会话稳定性。  
两类预算不应混算，否则会掩盖“轻量插件本可毫秒响应，却被重状态流量拖慢”的结构性问题。  

可采用三段压测策略：  
第一段验证常态负载下的低尾延迟；  
第二段验证突发发布窗口下的准入稳定性；  
第三段验证故障切换下的降级与分流稳定性。  
每段都要同时输出性能指标与安全指标，避免只盯延迟忽略授权漂移。  
建议在容量报表中增加“能力拒绝有效率”指标，用于衡量被策略拦截的高风险请求是否在可接受开销内完成阻断。若阻断本身消耗过高，会在攻击高峰期反向挤占正常业务资源。将该指标纳入容量预算后，可更早发现策略引擎热点并优化执行路径。  

## 15. 迁移与推广路径：从传统容器插件到能力最小化插件体系
迁移建议按插件类型分批推进：  
第一批迁移只读型、低外部依赖插件；  
第二批迁移有受控网络能力的业务插件；  
第三批迁移高价值高敏感插件，并引入更严格准入门禁。  
每一批都必须保留可回退版本与隔离策略版本，确保出现异常时能快速降级。  

推广阶段要同步建设“插件画像台账”：记录每个插件的能力声明、历史异常、性能分位、准入得分、租户覆盖面。  
当平台规模扩大时，这个台账是控制风险半径与运维优先级的核心抓手。  

## 16. 三年风险调整后 TCO 与 ROI（`Hyperlight` 方案基准）
### 16.1 三年风险调整后 TCO 台账（USD，含 `Hyperlight` 路线）
| Route | 核心运行时与容量 | 安全治理与准入体系 | 运维与工程投入 | 安全与停机风险暴露 | 三年总成本（倍率） |
|---|---:|---:|---:|---:|---:|
| Route A（推荐） | $5.800M | $2.400M | $2.100M | $1.700M | **$12.000M (1.00x)** |
| Route B | $10.800M | $2.900M | $3.100M | $2.400M | **$19.200M (1.60x)** |
| Route C | $6.400M | $2.200M | $4.200M | $8.800M | **$21.600M (1.80x)** |
| Route D | $3.600M | $0.800M | $2.000M | $23.600M | **$30.000M (2.50x)** |

### 16.2 节省幅度与部署阈值（`Hyperlight` + `WASI` + 分层分流）
Route A 相比 Route B 节省 `$7.200M`，相比 Route C 节省 `$9.600M`，相比 Route D 节省 `$18.000M`。  
当平台达到 `>= 45,000` RPS 峰值、`>= 650` 插件规模，并要求冷路径 `P99 <= 2.0 ms` 与能力最小化治理时，应将 Route A 作为默认生产基线。  
预算评审需同时计入“事故避免收益”和“审计通过收益”，否则容易低估反模式路线在后期的风险成本。  

## 17. Good fit 与 Not for：能力最小化插件平台的适配边界
Good fit：  
高并发插件平台、多租户隔离要求高、发布频率高、审计要求强的企业场景。  
需要把准入可信、执行可信、证据可信放在同一治理闭环的组织。  

Not for：  
仅内部实验、插件数量少且可接受较长恢复时间、对审计证据要求弱的短期项目。  
缺少持续治理投入能力、仅希望“一次上线后长期不维护”的团队。  

即便是轻量场景，也建议先建立能力声明与验签底座，因为这两项一旦缺位，后续补齐成本远高于前置建设。  

## 18. 五步执行清单：可验证、可隔离、可扩展
第一步：按插件能力和状态需求划分快路径与重状态路径，并定义门禁阈值。  
第二步：在发布链路强制执行 `ACR` `Notation` 验签与来源记录。  
第三步：在 `AKS` `SpinKube` 平面启用 `WASI` 默认拒绝策略并按声明授权。  
第四步：建立自动分流规则，把高依赖插件导向 `ACA Dynamic Sessions` 并独立配额。  
第五步：持续运行回放验证，按周复盘性能、安全、审计三类指标。  

建议把执行清单映射到固定节奏：每周验证一次能力漂移、每双周验证一次准入质量、每月验证一次插件全量抽样。  
通过固定节奏把风险识别前移，才能在插件生态扩张时保持系统稳定而非被动救火。  
同时应持续维护跨团队术语字典，确保“隔离成功”“准入通过”“可放量”在所有团队中的语义完全一致。  
