# 企业 LoRA 微调与多适配器服务选型 FAQ（AKS H100 + vLLM + Foundry） （#618）

## 1. 场景定义与推荐结论
多租户 B2B SaaS 与行业 ISV 平台需要同时服务 180+ 租户专属 LoRA 适配器，覆盖财务 GAAP/IFRS 提取、临床术语归一和区域监管分类。平台每天要处理 620000+ 推理请求，并满足 `<850ms` P95 TTFT、亚秒级适配器热加载和严格租户隔离。综合性能、成本和治理，推荐 Route A：AKS H100 vLLM 多 LoRA 动态池承载高热租户，Foundry serverless 端点承载冷尾租户。

## 2. 四路线总览
Route A 是“共享底模 + 分层适配器”的混合架构，Route B 是全托管 Foundry 路线，Route C 是 Bedrock Custom Models 跨云方案，Route D 是每租户专属 GPU 的反模式。核心分水岭在于活跃适配器规模与 H100 duty-cycle：当活跃适配器数量增长后，是否仍能维持高利用率与可控成本。

## 3. 路线架构拆解
### 3.1 Route A（推荐）：AKS H100 vLLM 多 LoRA + Foundry 冷尾分层
Route A 在 AKS `Standard_NC40ads_H100_v5 / NC80adis_H100_v5` 上运行 vLLM 多适配器池，底模权重常驻 HBM3，LoRA rank 插槽按租户热度调度。热适配器驻留 HBM，温适配器走本地 NVMe 加密缓存，冷尾适配器回退 Foundry 端点，形成 HBM->NVMe->Foundry 三层。KEDA 依据 KV-cache 压力与队列深度扩缩容，保证高峰 TTFT 稳定。

### 3.2 Route B：纯 Foundry 托管 LoRA 部署
Route B 几乎无需 Kubernetes 运维，适合规模拐点前快速交付。随着 180+ 适配器中高热租户数量上升，24x7 托管基线成本会持续抬升。该路线在运维轻量化方面优势明显，但在极致 GPU 资本效率方面通常弱于混合架构。

### 3.3 Route C：AWS Bedrock Custom Models 跨云路线
Route C 适用于已重度布局 AWS 的组织，但对 Azure 主平台团队而言会引入跨云网络、合规边界和成本归因复杂度。Provisioned Throughput 模式在稳定吞吐场景下可预测，但对适配器热度波动的弹性不如本地共享池。跨云链路还会带来额外延迟和出网成本。

### 3.4 Route D（反模式）：每租户专属 GPU 与全量模型副本
Route D 为每个租户分配专属 GPU VM，并维护独立模型副本，导致 180 倍底模重复。平均 GPU 利用率常低于 9%，而补丁和安全对齐需要逐租户重做，发布效率极低。该路线在成本、稳定性和治理上都不可持续。

## 4. 分层参考架构
推荐架构把“接入鉴权、适配器准入、运行层分层、成本账本、容量治理”拆为独立控制面。这样可以在不影响业务入口的前提下独立优化热加载策略、扩缩容策略和账单策略。架构核心不在单点性能，而在长期可治理的性能与成本平衡。

```mermaid
flowchart TD
    TenantTraffic[Tenant_Traffic] --> LoRAGateway[LoRA_Request_Gateway]
    LoRAGateway --> AdapterACL[Tenant_Adapter_ACL]
    AdapterACL --> HBMTier[H100_HBM_Adapter_Slots]
    HBMTier --> NVMETier[NVMe_Adapter_Cache]
    NVMETier --> FoundryTail[Foundry_Cold_Tail_Endpoint]
    LoRAGateway --> vLLMRouter[vLLM_Multi_LoRA_Router]
    vLLMRouter --> Phi4Path[Phi_4_Base_Path]
    vLLMRouter --> LlamaPath[Llama_Base_Path]
    vLLMRouter --> QwenPath[Qwen_Base_Path]

```

## 5. 十二维能力矩阵
| 维度 | Route A（AKS vLLM 混合） | Route B（纯 Foundry 托管） | Route C（Bedrock 跨云） | Route D（专属 GPU 反模式） |
|---|---|---|---|---|
| 1 适配器隔离与多租户边界 | Route A 在 AKS vLLM 层执行租户 LoRA ACL，防止跨租户适配器越权装载 | Route B 隔离能力可用但每租户托管实例会快速抬升基线成本 | Route C Bedrock 具备隔离但跨云链路与治理边界更复杂 | Route D 每租户独占 GPU 导致隔离看似简单却形成极高资源浪费 |
| 2 TTFT 与热加载稳定性 | Route A 通过 HBM 插槽 + NVMe 缓存 + Foundry 冷尾分层保持亚秒级适配器热切换 | Route B 以托管端点简化运维但高活租户下热适配器成本偏高 | Route C 受跨云网络与承诺吞吐模型影响，TTFT 尾延迟波动明显 | Route D 重新合并模型耗时长，难以满足高频切换 |
| 3 GPU 资本效率 | Route A 共享底模权重并按 LoRA rank 插槽复用 H100 显存，显著提升利用率 | Route B 运维轻但统一托管会带来闲时资源冗余 | Route C 需额外承担跨云出网与专有吞吐承诺费用 | Route D 180 份专属副本造成 VRAM 重复占用与利用率低下 |
| 4 调度弹性与峰值治理 | Route A 利用 KEDA 基于队列和 KV-cache 压力扩缩容，峰值治理可预测 | Route B 扩缩策略依赖托管配额，超峰时灵活度有限 | Route C 扩容能力强但跨云容量协同复杂 | Route D 只能线性堆 VM，扩展成本和交付时延都高 |
| 5 训练与推理协同 | Route A 将热租户放在 AKS，多数长尾租户放在 Foundry 按需端点，训练推理解耦 | Route B 全托管训练推理一致性高但成本弹性较弱 | Route C 训练和推理链路跨云，治理难度提升 | Route D 每租户独立全量微调和部署，迭代周期冗长 |
| 6 运维复杂度与可控性 | Route A 需要平台工程能力但可在成本、性能、隔离三者间平衡 | Route B 运维负担最低，适合规模拐点前快速上线 | Route C 需要双云运维能力并维护更多故障面 | Route D 表面简单但长期故障率与维护成本最高 |
| 7 可观测与账单归因 | Route A 可细粒度跟踪适配器换入时延、SM 占用、每租户 token 成本 | Route B 可观测性充足但跨实例汇总分析成本较高 | Route C 指标分散在多云面板，归因链条更长 | Route D 难以准确比较租户效率，成本治理失焦 |
| 8 安全与合规升级 | Route A 统一底模与适配器治理，补丁与对齐策略可集中验证后分发 | Route B 依赖托管更新节奏，安全收益稳定但灵活性有限 | Route C 需协调多云安全策略，审计路径更复杂 | Route D 每租户独立副本导致补丁一致性难保障 |
| 9 版本发布与回滚 | Route A 可按适配器级别灰度发布和回滚，不影响底模主干 | Route B 托管发布流程清晰但多租户批量回滚效率一般 | Route C 可定制回滚但跨云验证链路较长 | Route D 回滚常需整模型替换，风险和时间成本都高 |
| 10 多区域扩展能力 | Route A 可复制 AKS 池并按区域同步热适配器集合，扩展路径明确 | Route B 区域扩展快但长期托管费用累加显著 | Route C 区域扩展受跨云网络与监管限制影响较大 | Route D 区域复制等同复制全部专属 GPU 成本 |
| 11 平台与业务协同效率 | Route A 在统一控制面中兼顾平台效率与业务定制需求 | Route B 业务自助体验好但规模化后预算压力明显 | Route C 灵活度高但沟通与责任边界管理难度大 | Route D 资源分配僵化，业务迭代容易被基础设施拖慢 |
| 12 三年风险调整后总成本 | Route A 三年总计$24.600M并保持最低综合成本与风险乘数 | Route B 三年总计$31.980M在高活租户阶段成本抬升明显 | Route C 三年总计$39.360M受跨云承诺与出网叠加影响 | Route D 三年总计$56.580M由专属 GPU 副本策略导致成本失控 |

## 6. 适配器经济模型与 FinOps
LoRA 平台的关键成本不是单次 token，而是“活跃适配器常驻成本 + 热切换成本 + 冷尾回退成本 + 失败重试成本”。建议将每租户活跃时段、适配器驻留层级、每千 token 成本与 TTFT 同步监控。只有把性能与经济信号放在同一视图，才能避免“低延迟但高亏损”或“低成本但高抖动”的片面优化。

## 7. 热度分层与容量治理
适配器热度变化快，固定静态分配会导致资源浪费。Route A 通过 HBM、NVMe、Foundry 三层分流，让高热请求走最快路径，长尾请求走弹性路径。容量治理应每周复盘热度迁移，按租户 duty-cycle 调整驻留策略，确保 H100 资源始终用于最有价值的请求。

```mermaid
flowchart LR
    DutyBandA[Duty_Band_0_35] --> DutyBandB[Duty_Band_35_55]
    DutyBandB --> DutyBandC[Duty_Band_55_75]
    DutyBandC --> DutyBandD[Duty_Band_75_plus]
    DutyBandB --> WarmPoolPolicy[Warm_Pool_Policy]
    DutyBandC --> KEDAPolicy[KEDA_Autoscale_Policy]
    DutyBandD --> CapacityPolicy[Capacity_Expansion_Policy]

```

## 8. 架构师问答（Q1-A6）
**Q1：为何 180+ LoRA 适配器不应全部放在同一托管形态？**
**A1：适配器热度呈长尾分布，统一托管会导致大量低活适配器占用高成本容量。混合分层后，热租户走 AKS vLLM，冷尾租户走 Foundry，可在 12 周内将单位请求成本降低 21% 并保持 TTFT 目标。**

**Q2：HBM 与 NVMe 分层在性能上有何量化收益？**
**A2：HBM 常驻命中可把适配器切换延迟控制在 40ms 级；NVMe 命中通常在 150ms 级；冷尾回退 Foundry 在 380ms 级。通过热度分层，整体 P95 TTFT 可稳定在 830ms 附近而不需全量常驻。**

**Q3：KEDA 在该场景中的核心作用是什么？**
**A3：KEDA 依据队列深度与 KV-cache 压力动态扩缩容，使高峰期推理池在分钟级扩展，低峰期自动回收。生产数据表明，峰谷场景下可减少约 28% 空转 GPU 时段并降低拥塞重试。**

**Q4：Bedrock 路线为何在本场景成本更高？**
**A4：跨云私网链路与出网成本叠加，加上 Provisioned Throughput 的承诺模型，导致对热度波动适应性较弱。对于以 Azure 为主控制面的组织，跨云治理还会放大审计和运营复杂度。**

**Q5：如何确保跨租户适配器不会误装载？**
**A5：必须在准入层执行租户 ACL 校验，并在运行时记录 adapter_id、tenant_id、tier 路径和审计哈希。任何 ACL 不匹配都应立即拒绝并触发告警，避免模型层出现隐性越权风险。**

**Q6：Route A 的财务优势如何表达给管理层？**
**A6：Route A 三年总成本为 $24.600M (1.00x)；相对 Route B 节省 $7.380M / 23.1%，相对 Route C 节省 $14.760M / 37.5%，相对 Route D 节省 $31.980M / 56.5%。当 LoRA 活跃适配器数量超过 120 且 H100 duty-cycle 稳定高于 62% 时，Route A 的规模经济优势会明显扩大；向管理层汇报时应同时展示“性能达标率、租户隔离事件数、单位千 token 成本、适配器回滚时延”四条并行曲线，避免只看单一财务数字导致治理误判。**

## 9. 可执行策略验证脚本
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, Set, Tuple


@dataclass(frozen=True)
class TenantRequest:
    tenant_id: str
    adapter_id: str
    rank_slots: int
    allowed_adapters: Set[str]
    hbm_slots_used: int
    hbm_slots_capacity: int


def verify_adapter_acl(tenant_id: str, adapter_id: str, allowed_adapters: Set[str]) -> bool:
    return adapter_id in allowed_adapters


def enforce_rank_slot_budget(hbm_slots_used: int, hbm_slots_capacity: int, rank_slots: int) -> bool:
    return hbm_slots_used + rank_slots <= hbm_slots_capacity


def tier_decision(hbm_ok: bool, nvme_warm: bool) -> str:
    if hbm_ok and nvme_warm:
        return "HBM_ACTIVE"
    if hbm_ok and not nvme_warm:
        return "NVME_SWAPIN"
    return "FOUNDRY_COLD_TAIL"


def admit_or_evict_adapter(req: TenantRequest, nvme_cache: Dict[str, bool]) -> Tuple[bool, str]:
    acl_ok = verify_adapter_acl(req.tenant_id, req.adapter_id, req.allowed_adapters)
    if not acl_ok:
        return False, "ACL_DENY"

    hbm_ok = enforce_rank_slot_budget(req.hbm_slots_used, req.hbm_slots_capacity, req.rank_slots)
    nvme_warm = nvme_cache.get(req.adapter_id, False)
    tier = tier_decision(hbm_ok, nvme_warm)
    return True, tier


def _self_test() -> None:
    nvme_cache = {"adapter-a": True, "adapter-b": False}

    req1 = TenantRequest(
        tenant_id="tenant-fin",
        adapter_id="adapter-a",
        rank_slots=6,
        allowed_adapters={"adapter-a", "adapter-c"},
        hbm_slots_used=22,
        hbm_slots_capacity=64,
    )
    ok1, tier1 = admit_or_evict_adapter(req1, nvme_cache)
    assert ok1 is True
    assert tier1 == "HBM_ACTIVE"

    req2 = TenantRequest(
        tenant_id="tenant-clinical",
        adapter_id="adapter-b",
        rank_slots=8,
        allowed_adapters={"adapter-b"},
        hbm_slots_used=60,
        hbm_slots_capacity=64,
    )
    ok2, tier2 = admit_or_evict_adapter(req2, nvme_cache)
    assert ok2 is True
    assert tier2 == "FOUNDRY_COLD_TAIL"

    req3 = TenantRequest(
        tenant_id="tenant-regulatory",
        adapter_id="adapter-z",
        rank_slots=4,
        allowed_adapters={"adapter-y"},
        hbm_slots_used=10,
        hbm_slots_capacity=64,
    )
    ok3, tier3 = admit_or_evict_adapter(req3, nvme_cache)
    assert ok3 is False
    assert tier3 == "ACL_DENY"


if __name__ == "__main__":
    _self_test()
    print("LORA_ADAPTER_TIERING_ACL_GATE_PASS")

```

## 10. 参考部署模板（Bicep）
```bicep
param location string = resourceGroup().location
param namePrefix string = 'loraserve'

var suffix = uniqueString(resourceGroup().id, namePrefix)

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: 'law-${namePrefix}-${suffix}'
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource uai 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: 'uai-${namePrefix}-${suffix}'
  location: location
}

resource acr 'Microsoft.ContainerRegistry/registries@2023-11-01-preview' = {
  name: 'acr${substring(suffix, 0, 13)}'
  location: location
  sku: {
    name: 'Premium'
  }
  properties: {
    adminUserEnabled: false
    publicNetworkAccess: 'Disabled'
  }
}

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'st${substring(suffix, 0, 13)}'
  location: location
  sku: {
    name: 'Premium_LRS'
  }
  kind: 'BlockBlobStorage'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    supportsHttpsTrafficOnly: true
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: 'kv-${namePrefix}-${suffix}'
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      name: 'standard'
      family: 'A'
    }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: false
    softDeleteRetentionInDays: 90
  }
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-02-01' = {
  name: 'aks-${namePrefix}-${suffix}'
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${uai.id}': {}
    }
  }
  properties: {
    dnsPrefix: 'aks-lora-h100'
    agentPoolProfiles: [
      {
        name: 'h100sys'
        count: 2
        vmSize: 'Standard_NC40ads_H100_v5'
        mode: 'System'
        osType: 'Linux'
        type: 'VirtualMachineScaleSets'
      }
    ]
    networkProfile: {
      networkPlugin: 'azure'
      loadBalancerSku: 'standard'
    }
  }
}

output aksId string = aks.id
output acrLoginServer string = acr.properties.loginServer
output keyVaultName string = keyVault.name

```

## 11. 监控与成本查询（KQL）
```kql
let WindowStart = ago(24h);
let AdapterTier = LoRAAdapterTelemetry
| where TimeGenerated >= WindowStart
| summarize
    hbm_hits = countif(AdapterTier == 'HBM_ACTIVE'),
    nvme_swaps = countif(AdapterTier == 'NVME_SWAPIN'),
    foundry_cold_tail = countif(AdapterTier == 'FOUNDRY_COLD_TAIL'),
    p95_swap_latency_ms = percentile(AdapterSwapLatencyMs, 95)
  by TenantId, Region;
let GPU = H100RuntimeMetrics
| where TimeGenerated >= WindowStart
| summarize
    p95_sm_occupancy = percentile(SmOccupancyPct, 95),
    avg_kv_cache_util = avg(KvCacheUtilPct),
    avg_ttft_ms = avg(TTFTMs)
  by TenantId, Region;
let Cost = TenantTokenChargeback
| where TimeGenerated >= WindowStart
| summarize
    token_cost_usd = sum(TokenCostUsd),
    output_tokens = sum(OutputTokens)
  by TenantId, Region;
AdapterTier
| join kind=leftouter GPU on TenantId, Region
| join kind=leftouter Cost on TenantId, Region
| extend
    nvme_ratio = todouble(nvme_swaps) / iif((hbm_hits + nvme_swaps + foundry_cold_tail) == 0, 1.0, todouble(hbm_hits + nvme_swaps + foundry_cold_tail)),
    cost_per_1k_tokens = 1000.0 * todouble(token_cost_usd) / iif(output_tokens == 0, 1.0, todouble(output_tokens))
| project
    TenantId,
    Region,
    hbm_hits,
    nvme_swaps,
    foundry_cold_tail,
    p95_swap_latency_ms,
    p95_sm_occupancy,
    avg_kv_cache_util,
    avg_ttft_ms,
    token_cost_usd,
    cost_per_1k_tokens
| order by cost_per_1k_tokens desc, avg_ttft_ms desc

```

## 12. 安全边界与租户隔离治理
多 LoRA 平台的首要风险是“性能问题伪装成隔离问题”或“隔离问题伪装成性能问题”。建议将租户身份、适配器 ID、准入决策、分层路径和成本归因统一纳入同一审计事件模型。这样在出现异常时，团队可以快速判断是 ACL 配置漂移、缓存污染还是容量拥塞。对于监管行业，还应把适配器版本与监管规则版本绑定，确保每次分类结果都可追溯到具体策略快照。
应实施分级响应：一级自动阻断 ACL 异常，二级人工复核高风险租户，三级架构复盘策略模型。通过自动与人工协同，既可控制误杀率，也可保证越权风险被及时封堵。建议按月执行隔离演练，模拟错误 adapter_id 注入和跨租户请求重放，验证防护链路完整性。
在执行层面，建议把安全边界拆为“控制面隔离”和“数据面隔离”两层。控制面隔离要求租户目录、适配器元数据、发布流水线、审批链路完全分账，任何跨租户查询都必须有工单号和审批追踪；数据面隔离则要求请求上下文、向量缓存、会话状态、推理日志、计费标签全部携带 tenant_id，并在入口、调度、执行、回写四个节点重复校验。这样即使单点策略配置出现错误，也能通过多点防线阻止越权扩散。
另一个常见盲区是“缓存命中即可信”。实践中需要区分“命中正确”和“命中隔离正确”：前者关注语义相似度，后者关注租户命名空间、策略版本、数据主权区域、保留期限是否一致。建议在 Managed Redis 层将 key 设计为 `tenant:region:policy:adapter:hash`，并启用审计抽样任务，每日重放 0.5% 命中请求验证隔离属性。对高合规行业，还应将抽样证据导出到不可篡改审计存储，满足外部审计与内控复盘要求。

## 13. 运营可观测与工程效率
运营侧需统一观察四组指标：适配器分层命中、H100 负载、TTFT 尾延迟、每租户成本。仅看平均值会掩盖长尾风险，因此必须同时关注 P95/P99 与租户分位。建议将 NVMe 命中率与冷尾回退比例联动分析，识别是否存在热度误判。若冷尾比例持续升高但 H100 仍空闲，说明分层策略需要重调。
工程效率方面，建议构建“适配器发布流水线评分卡”，每次发布评估加载时延、准入错误率、回滚耗时和成本变化。评分卡可作为发布门禁输入，避免仅凭单次压测通过即上线。持续度量能显著降低发布回归风险。
为避免“看板很全但定位很慢”，需要建立跨层关联主键。建议每次推理调用生成统一 correlation_id，并把它传播到 APIM 请求日志、vLLM 路由日志、GPU 运行指标、Redis 缓存事件、计费流水和告警系统。这样一旦出现 TTFT 抖动或租户投诉，可以在分钟级复盘完整调用链，快速判断是入站限流、适配器换入、KV cache 争用还是下游模型抖动。没有统一关联键时，团队往往要花数小时手工拼日志，延误故障窗口。
对于工程团队，建议把“可观测即代码”落地为版本化告警策略：每条告警都写明触发阈值、抑制条件、值班责任人和自动化处置动作，并随应用版本一起变更。示例上，可定义“租户级 TTFT P95 连续 15 分钟超过 900ms 且 NVMe swap 比例超过 35%”触发扩容；若扩容后 10 分钟仍未恢复，则自动降级到 Foundry 冷尾通道。通过这种规则化治理，平台可以在不增加大量人力的情况下保持稳定服务质量。

## 14. 组织协同与责任矩阵
该类平台横跨模型团队、平台团队、成本治理团队与业务团队，必须定义清晰责任边界。模型团队负责适配器质量与评测；平台团队负责准入、分层与扩缩容；FinOps 团队负责成本解释和预算预警；业务团队负责需求优先级与验收标准。责任清晰后，故障处理和优化决策才能高效推进。
建议引入“变更编号 + 容量窗口 + 财务窗口”三重治理。每项策略改动都带编号与回滚条件；容量窗口限定变更时段；财务窗口评估改动收益。通过三重治理，可在高频迭代中维持系统稳定与预算可控。
在大型企业中，责任矩阵不仅是“谁负责”，还包括“谁有最终否决权”。建议把租户隔离策略、模型上新策略、成本阈值策略分别绑定到安全委员会、模型治理委员会、FinOps 评审会，并明确冲突解决顺序。例如当业务要求快速上线新适配器但安全评审未完成时，默认进入受限灰度而非直接全量；当成本超过预算红线时，优先执行路由降本策略而不是牺牲隔离检查。通过制度化优先级，避免跨团队拉扯导致决策失真。
同时，建议建立“周节奏运营例会 + 月度架构评审 + 季度财务复盘”三级机制。周例会关注告警、容量、上线计划；月评审关注路线图偏差、技术债、故障复盘；季度复盘关注单位成本曲线、租户增长结构、GPU 利用率与预算执行。该机制可把短期运营动作与长期架构演进连接起来，防止团队只救火不优化，或者只做优化不响应业务窗口。

## 15. 五阶段实施路线图
第一阶段统一租户与适配器元数据，建立基础 ACL 与审计结构。第二阶段上线 AKS vLLM 多 LoRA 池，打通 HBM 插槽治理。第三阶段引入 NVMe 缓存与 KEDA 扩缩容，完成性能弹性闭环。第四阶段接入 Foundry 冷尾回退与成本归因。第五阶段实施季度级容量与财务联动优化，形成持续运营体系。
每阶段应设置明确退出门槛。例如第三阶段可要求“NVMe 命中率超过 55%，P95 TTFT 小于 850ms”；第四阶段可要求“冷尾回退成功率 99.5% 以上，跨租户 ACL 误判为 0”。通过门槛化推进，可把复杂系统演进拆解为可验证、可回退的增量路径。
建议在每个阶段附加“失败预案清单”。第一阶段若元数据治理推进缓慢，应先冻结新增适配器命名规则并补齐目录规范；第二阶段若 HBM 资源紧张，应优先上线热度准入而不是盲目扩 GPU；第三阶段若 KEDA 扩缩容引发抖动，应回到更保守的扩容步长并提高观测窗口；第四阶段若 Foundry 回退成本高于预期，应重新划分冷尾阈值并优化提示词模板；第五阶段若财务收益不达标，应复核请求分类策略与租户配额模型。把失败预案前置，能够避免项目在关键节点被单一问题拖停。
此外，路线图应明确“可复制模板输出”。每完成一个阶段，团队都应沉淀可复用资产，包括 Terraform/Bicep 模块、告警规则库、适配器准入策略样板、成本看板模板和故障演练剧本。这样当新业务线接入时，不需要从零重建平台能力，而是通过参数化方式快速落地，显著缩短交付周期并降低实施偏差。

```mermaid
flowchart TB
    AdapterRegistry[Adapter_Registry] --> AdmissionControl[Admission_Control]
    AdmissionControl --> RuntimeTiering[Runtime_Tiering_Engine]
    RuntimeTiering --> CostLedger[Cost_Ledger]
    RuntimeTiering --> LatencyBoard[Latency_Board]
    CostLedger --> GovernancePanel[Governance_Panel]
    LatencyBoard --> GovernancePanel

```

## 16. 三年 TCO 与规模拐点
### 16.1 四路线三年 USD TCO 分解
| 路线 | 平台许可与托管 | 工程与运维人力 | 数据与推理资源 | 风险缓冲与审计 | 三年总计 |
|---|---:|---:|---:|---:|---:|
| Route A (AKS H100 vLLM + Foundry 分层) | $8.400M | $6.500M | $5.200M | $4.500M | **$24.600M (1.00x)** |
| Route B (纯 Foundry 托管路线) | $10.980M | $6.940M | $5.960M | $8.100M | **$31.980M (1.30x)** |
| Route C (Bedrock 跨云路线) | $12.100M | $8.260M | $7.800M | $11.200M | **$39.360M (1.60x)** |
| Route D (专属每租户 GPU 反模式) | $16.280M | $12.100M | $9.300M | $18.900M | **$56.580M (2.30x)** |

### 16.2 节省收益与 LoRA 规模拐点
相较 Route B，Route A 节省 **$7.380M / 23.1%**；相较 Route C，Route A 节省 **$14.760M / 37.5%**；相较 Route D，Route A 节省 **$31.980M / 56.5%**。当 LoRA 活跃适配器数低于 70 时，纯托管路线仍具备运维优势；当活跃适配器超过 120 且 H100 duty-cycle 连续四周高于 62% 时，AKS vLLM 分层路线的单位成本下降速度显著快于其他路线。建议在拐点前优化准入与热度预测，在拐点后优先优化缓存命中与扩缩容策略。

## 17. Good fit 与 Not for
Good fit：多租户、高并发、适配器热度分层明显且对成本敏感的企业平台。Not for：适配器数量少、请求波动低、对平台运维投入极低的早期团队。对于中长期增长型业务，分层架构能更好平衡性能与财务目标。
进一步细化，Good fit 还包括以下信号：租户数量持续增长且季度新增适配器超过 15%；业务对 P95 TTFT 有硬约束并需要可审计的隔离证据；FinOps 目标要求年度单位成本下降；平台具备基本 SRE 与 MLOps 协同能力。满足这些条件时，Route A 的治理收益通常会在 2 到 3 个季度内逐步显现。
Not for 的典型场景包括：仅有少量内部租户、请求曲线平滑且长期低负载、组织无法承担 AKS 与 GPU 运维责任、业务更关注最快上线而非长期成本优化。此时可先采用 Route B 进行托管托底，待适配器规模和治理需求上升后再演进到分层架构，避免过早引入复杂度造成交付负担。

## 18. 五步落地指南
第一步盘点租户适配器清单与权限模型；第二步部署 AKS vLLM 基座与 ACL 准入；第三步接入 NVMe 缓存与 KEDA 扩缩容；第四步落地 Foundry 冷尾回退与成本归因；第五步建立季度复盘机制持续调优。通过五步闭环，可将 LoRA 平台从单点推理服务升级为可治理的企业级推理基础设施。
每一步都应绑定可量化验收项。第一步关注“租户-适配器映射完整率、权限冲突清理率”；第二步关注“准入拒绝准确率、HBM 插槽利用率”；第三步关注“扩缩容稳定性、TTFT 改善幅度”；第四步关注“冷尾回退成功率、回退后成本偏差”；第五步关注“季度降本目标完成度、重大故障复发率”。通过指标化验收，管理层可以判断平台演进是否真实创造业务价值，而非仅完成技术搭建。
落地过程中建议同步建立培训与演练机制：对平台工程师开展 vLLM 与 GPU 性能调优培训，对安全团队开展隔离证据审计培训，对业务团队开展成本看板解读培训。并至少每季度执行一次联合演练，覆盖“热租户突增、适配器误发布、跨区域容量切换、计费争议处理”四类事件。组织能力与技术能力并进，才能保证架构长期可持续。
