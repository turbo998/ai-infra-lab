# 企业级机密 GPU Enclave RAG 推理选型 FAQ（AKS + NCC40ads_H100_v5 + Azure Attestation + Managed HSM SKR） （#630）

## 1. 场景定义与执行结论
本指南聚焦多方联合但互不互信的高敏场景：主权银行反欺诈联盟、生物医药多发起方临床清洁室、国防 IP 工程协作仓。此类场景同时要求 `>= 18` 租户隔离、`>= 2.4M` 每日机密推理与 RAG 合成会话，以及在主机内存、虚拟化层、GPU `VRAM` 全链路零明文暴露。
核心挑战并非“吞吐够不够”，而是“是否可证明地只在经硬件证明的执行边界内解封密钥与模型”。若没有复合硬件证明、`SKR` 条件释放与运行期漂移监控，即便使用 TLS 和磁盘加密，也无法满足内存态与显存态防泄露要求。
Route A 通过 `AKS` 机密 GPU 池、`SEV-SNP`、`Azure Attestation`、`Managed HSM`、`SKR` 联动，构建可证明的封闭执行路径，在满足 `SKR` `P95 <= 120ms` 与端到端 `P95 <= 1.6s` 前提下兼顾性能与合规。

## 2. 四路线总体拓扑
```mermaid
flowchart LR
    Tenant[Consortium Tenants] --> Broker[Policy Broker]
    Broker --> AKS[AKS Confidential Pod on NCC40ads_H100_v5]
    AKS --> CPU[SEV-SNP Encrypted VM Memory]
    AKS --> GPU[H100 Confidential GPU TEE and Encrypted VRAM Path]
    AKS --> MAA[Azure Attestation Composite Quote Verification]
    MAA --> SKR[Managed HSM SKR Release Policy]
    SKR --> Model[Encrypted Model Weight and RAG Chunk Unseal]
    Model --> Result[Attested Inference Response]

```

Route A 将 CPU 证明、GPU 证明、密钥释放策略和推理执行路径绑定为同一闭环。
Route B 在 CPU enclave 与普通 GPU 之间跨云拼接，导致关键路径在 `VRAM` 与 `PCIe` 上失去同等级保护。
Route C 通过物理隔离换取控制力，但交付周期与扩容弹性受限。
Route D 仅在静态与传输态加密，内存与显存仍暴露明文，属于不可接受反模式。

## 3. 路线拆解与权衡
### 3.1 Route A（推荐）：Azure 端到端机密 GPU 清洁室栈
Route A 由 `AKS` `NCC40ads_H100_v5` 机密节点池、`SEV-SNP` 内存加密、`Azure Attestation` 复合证明、`Managed HSM` `SKR` 条件放行与机密容器密钥解封链路组成。模型权重与检索片段仅在通过证明后进入 enclave 内解密。
该路线重点是“证明先行、解封后行、漂移即阻断”：先验真再放钥匙，任何证明字段偏离都拒绝解封。

### 3.2 Route B：AWS Nitro CPU 分裂代理路径
Route B 以 `AWS Nitro` CPU enclave 处理部分证明逻辑，再转发到标准 GPU 执行。该模式会在跨边界转发时引入重加密与序列化开销，同时在 GPU `VRAM` 侧缺乏同等级证明闭环。
对于需要“全链路零明文”的联盟场景，Route B 的信任边界不连续，审计解释成本较高。

### 3.3 Route C：本地气隙机房 + 自建 HSM 笼
Route C 可通过专线机房、物理 HSM、人工固件轮转构建高控制度环境，但常见瓶颈是交付与扩容。硬件采购、机房改造、固件验证与灾备联调往往需要数月周期。
当业务存在突发流量或租户新增需求时，Route C 的弹性与时效压力明显。

### 3.4 Route D（反模式）：标准明文 RAM/VRAM 集群
Route D 只做磁盘加密与传输加密，推理时仍将权重、提示词和中间向量以明文落入 RAM 与 `VRAM`。一旦主机转储、驱动漏洞或运维越权发生，泄露面极大。
在监管审计中，Route D 通常无法证明“解密只发生在可证明边界内”。

## 4. 选型决策树
```mermaid
flowchart TD
    Start[Need confidential GPU clean-room inference] --> A{Tenants >= 18 and turns >= 2.4M per day?}
    A -->|Yes| B{Need zero cleartext in RAM, hypervisor and VRAM?}
    A -->|No| C{Only short-term pilot with lower confidentiality demand?}
    B -->|Yes| D{Need SKR P95 <= 120ms and attested inference P95 <= 1.6s?}
    B -->|No| E[Route C]
    C -->|Yes| F[Route C]
    C -->|No| G[Route B]
    D -->|Yes| H[Route A]
    D -->|No| E

```

若租户规模、会话规模和证明时延门槛同时达到高压区间，应优先采用 Route A 并把证明失败阻断写入发布门禁。
若仅是短期概念验证且无强监管约束，可阶段性考虑 Route C。
Route B 适合特定过渡用途，但不宜作为机密 GPU 主线。
Route D 在任何受监管生产环境都不应被列入候选清单。

## 5. 十二维能力矩阵
| 评估条目 | A路线（机密闭环，推荐） | B路线（Nitro 分裂代理） | C路线（气隙自建笼） | D路线（明文显存反模式） |
|---|---|---|---|---|
| 1 机密边界闭环能力 | CPU 与 GPU 证明、解封、执行链路可形成连续闭环 | CPU enclave 与标准 GPU 边界割裂且难形成连续证明 | 物理边界较强但软硬件协同闭环建设成本极高 | 明文运行区间过大导致机密边界实质失效 |
| 2 显存态数据防泄露能力 | H100 机密模式与加密通道可降低 `VRAM` 泄露面 | GPU 侧缺乏同等级保护导致显存暴露窗口扩大 | 依赖人工流程与设备隔离，覆盖一致性受人因影响 | `VRAM` 明文暴露且无法提供可验证防护证据 |
| 3 证明与密钥联动强度 | Azure Attestation 与 SKR 策略可原子联动放钥 | 证明与执行跨云拆分导致策略联动路径冗长 | 联动可做但维护复杂且轮转流程成本显著 | 无证明即放钥或常驻秘钥风险极高 |
| 4 时延与性能可控性 | 可在证明门槛下兼顾 `P95` 推理时延目标 | 跨云代理与序列化路径会放大尾时延抖动 | 本地链路时延可控但峰值扩容能力有限 | 峰值看似快但安全门槛缺失不可接受 |
| 5 多租户隔离强度 | 租户隔离策略可与证明策略同步执行 | 跨边界租户策略一致性校验复杂 | 物理隔离强但租户弹性隔离能力不足 | 共享明文执行平面导致租户隔离脆弱 |
| 6 固件与测量治理能力 | 可持续追踪 `mr_enclave` 与 `host_data` 漂移 | 固件与执行面分离导致测量一致性校验困难 | 固件治理依赖人工窗口且升级节奏受限 | 缺乏有效测量治理与漂移阻断机制 |
| 7 运维复杂度可控性 | 前期设计复杂但长期可标准化自动运维 | 联合多云链路导致协同与排障复杂度上升 | Day-2 维护压力与人工步骤长期偏高 | 表面简化但事故与追责成本持续攀升 |
| 8 成本可预测性 | 机密计算与治理成本可统一建模测算 | 费用受跨云传输与双栈运维叠加影响 | 资本开支与维护开支波动区间较大 | 隐性泄露与处罚成本高度不可预测 |
| 9 发布门禁自动化能力 | 证明、放钥、推理、漂移可一体化门禁执行 | 门禁跨平台分散实现且审计回放路径偏长 | 可实现但脚本与人工环节耦合度过高 | 缺乏可验证门禁且上线风险不可控 |
| 10 取证与审计可复盘性 | 证明日志与解封日志可关联形成完整证据链 | 跨云证据聚合复杂导致复盘成本上升 | 证据完整但采集与归档效率受人工制约 | 关键证据缺失使审计复盘难以成立 |
| 11 合规与主权数据适配性 | 满足多方机密计算与主权边界治理诉求 | 合规解释受跨云执行边界影响明显 | 合规可达成但交付与变更周期较长 | 难以满足机密计算审计硬性条款 |
| 12 三年风险调整后总成本 | A路线三年账本为$16.000M，并把显存暴露与审计缺证风险压在最低区间 | B路线三年账本为$25.600M，Nitro 分裂代理与跨云治理使综合开销明显抬升 | C路线三年账本为$32.000M，气隙机房运维、固件轮转与人工稽核长期放大成本 | D路线三年账本为$40.000M，明文RAM与VRAM暴露带来最高泄露与处罚风险 |

## 6. 适用边界与反模式警戒
若企业必须向监管方证明“密钥只在可证明 enclave 内解封”，Route A 是优先选项。该路线适合多租户联盟业务、跨组织联合建模和高敏研发协作。
Route B 更像过渡策略，适合短期对比实验，不建议作为长期机密 GPU 底座。
Route C 适用于极端物理隔离偏好场景，但应提前评估交付时长与容量弹性损失。
Route D 只能作为反模式示例，不具备上线资格。
评审时建议将泄露面、证明完整性、密钥放行时延、审计复盘时长作为四条硬指标。

## 7. 五步落地路线与组织分工
第一步，定义租户隔离模型、证明策略模型、密钥放行模型三套基线。第二步，落地 `AKS` `NCC40ads_H100_v5` 机密池并接入 `SEV-SNP` 运行基线。第三步，接入 `Azure Attestation` 与 `Managed HSM` `SKR` 联动。第四步，打通推理执行链与漂移监测链。第五步，按周执行泄露面审计、性能复盘与策略轮换。
组织上建议平台团队负责集群与固件策略，密码与密钥团队负责 SKR 策略与轮换，安全审计团队负责复盘证据链，业务团队负责租户策略分层与例外审批。

## 8. 架构师问答（Q1-A6）
**Q1：为什么“GPU 机密模式开启”不能只看配置项？**
**A1：因为配置项只能说明“声明已开启”，不能证明“运行时持续生效”。在 `>= 18` 租户与 `>= 2.4M` 日会话规模下，必须联合验证 `SEV-SNP` 报告、GPU 机密模式状态、`mr_enclave` 与 `host_data` 摘要一致性，并在任何一项漂移时立即阻断放钥。只有这样才能证明机密边界未被旁路。**

**Q2：`SKR` 时延为什么要单独设 `P95 <= 120ms`？**
**A2：`SKR` 是密钥可用性的硬门。若 `SKR` 时延从 `80ms` 漂移到 `260ms`，推理尾时延会被放大且重试压力会堆积在密钥路径。把 `P95 <= 120ms` 设为硬门槛，可以在早期发现密钥链路拥塞、证明缓存异常和策略误配置问题。**

**Q3：Route B 的核心短板在哪里？**
**A3：核心短板在于信任边界不连续：`AWS Nitro` enclave 侧证明通过后，GPU 侧执行仍可能发生在未同级证明的平面，且跨云序列化路径增加了链路复杂度。对于要求零明文内存暴露的场景，这种分裂会显著增加审计解释难度。**

**Q4：Route C 为什么总成本会高于 Route A？**
**A4：Route C 的硬件与场地投入不是唯一成本，更大成本在长期治理：固件测量轮换、手工证明核验、密钥制度审计、灾备演练与容量备用。随着租户数量与会话规模增长，这些人工与流程成本会持续抬升。**

**Q5：如何处理运行期证明漂移而不造成大面积中断？**
**A5：建议采用分层隔离：先隔离异常租户会话，再暂停受影响节点池，最后触发固件与策略回放核验。并行保留只读推理兜底路径，保证业务可降级不中断，同时确保密钥不会在可疑节点上解封。**

**Q6：向审计委员会与预算委员会联合汇报时，怎样表达四条路线的资金效率与风险效率？**
**A6：可按同一三年口径给出并列账本：Route A = $16.000M (1.00x)；Route B = $25.600M (1.60x)；Route C = $32.000M (2.00x)；Route D = $40.000M (2.50x)。若以 Route A 为基准，Route B 的差额是 $9.600M / 37.5%，Route C 的差额是 $16.000M / 50.0%，Route D 的差额是 $24.000M / 60.0%。在 `Managed HSM` 约束下，当租户 `>= 18`、日会话 `>= 2.4M`、`SKR` `P95 <= 120ms`、端到端 `P95 <= 1.6s` 同时成立时，A路线的风险调整收益最稳定。**

## 9. 确定性机密 GPU 门禁脚本
```python
from __future__ import annotations

from dataclasses import dataclass
from hashlib import sha256
from statistics import median
from typing import Dict, List


@dataclass(frozen=True)
class QuoteSample:
    quote_id: str
    attestation_claims: Dict[str, str]
    gpu_cc_mode: str
    mr_enclave: str
    host_data: str
    skr_latency_ms: int
    inference_latency_ms: int
    unauthorized_unseal_attempt: bool


EXPECTED_MR_ENCLAVE = sha256(b"consortium-enclave-v630").hexdigest()
EXPECTED_HOST_DATA = sha256(b"tenant-policy-bundle-v630").hexdigest()


def validate_claims(sample: QuoteSample) -> bool:
    claims = sample.attestation_claims
    tee = claims.get("x-ms-isolation-tee.x-ms-attestation-type", "")
    return (
        tee == "sevsnpvm"
        and sample.gpu_cc_mode == "on"
        and sample.mr_enclave == EXPECTED_MR_ENCLAVE
        and sample.host_data == EXPECTED_HOST_DATA
    )


def p95(values: List[int]) -> int:
    ordered = sorted(values)
    if not ordered:
        return 0
    return ordered[int((len(ordered) - 1) * 0.95)]


def evaluate_release(samples: List[QuoteSample]) -> Dict[str, object]:
    quote_ok = all(validate_claims(s) for s in samples)
    no_unauthorized_unseal = all(not s.unauthorized_unseal_attempt for s in samples)
    p95_skr = p95([s.skr_latency_ms for s in samples])
    p95_inference = p95([s.inference_latency_ms for s in samples])
    blocked = (
        not quote_ok
        or not no_unauthorized_unseal
        or p95_skr > 120
        or p95_inference > 1600
    )
    return {
        "quote_ok": quote_ok,
        "no_unauthorized_unseal": no_unauthorized_unseal,
        "p95_skr_latency_ms": p95_skr,
        "p95_inference_latency_ms": p95_inference,
        "release_blocked": blocked,
    }


def _self_test() -> None:
    good_claims = {"x-ms-isolation-tee.x-ms-attestation-type": "sevsnpvm"}
    healthy = [
        QuoteSample("q1", good_claims, "on", EXPECTED_MR_ENCLAVE, EXPECTED_HOST_DATA, 88, 1080, False),
        QuoteSample("q2", good_claims, "on", EXPECTED_MR_ENCLAVE, EXPECTED_HOST_DATA, 92, 1190, False),
        QuoteSample("q3", good_claims, "on", EXPECTED_MR_ENCLAVE, EXPECTED_HOST_DATA, 99, 1320, False),
        QuoteSample("q4", good_claims, "on", EXPECTED_MR_ENCLAVE, EXPECTED_HOST_DATA, 110, 1420, False),
    ]
    ok = evaluate_release(healthy)
    assert ok["release_blocked"] is False
    assert ok["p95_skr_latency_ms"] <= 120
    assert ok["p95_inference_latency_ms"] <= 1600

    bad = healthy + [
        QuoteSample(
            "q5",
            {"x-ms-isolation-tee.x-ms-attestation-type": "sevsnpvm"},
            "off",
            EXPECTED_MR_ENCLAVE,
            EXPECTED_HOST_DATA,
            180,
            2210,
            True,
        )
    ]
    bad_result = evaluate_release(bad)
    assert bad_result["release_blocked"] is True
    assert bad_result["no_unauthorized_unseal"] is False


if __name__ == "__main__":
    _self_test()
    print("CONFIDENTIAL_GPU_MAA_SKR_ENCLAVE_GATE_PASS")

```

## 10. 无密钥 Bicep 参考实现
```bicep
param namePrefix string = 'ccgpu630'
param location string = resourceGroup().location
param tenantId string = tenant().tenantId
param hsmAdminObjectId string

var suffix = toLower(uniqueString(resourceGroup().id, namePrefix))
var vnetName = '${namePrefix}-vnet'
var aksSubnetName = 'snet-aks'
var privateSubnetName = 'snet-private'
var storageName = 'st${substring(suffix, 0, 13)}'

resource vnet 'Microsoft.Network/virtualNetworks@2023-09-01' = {
  name: vnetName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.60.0.0/16'
      ]
    }
    subnets: [
      {
        name: aksSubnetName
        properties: {
          addressPrefix: '10.60.1.0/24'
        }
      }
      {
        name: privateSubnetName
        properties: {
          addressPrefix: '10.60.2.0/24'
          privateEndpointNetworkPolicies: 'Disabled'
        }
      }
    ]
  }
}

resource maa 'Microsoft.Attestation/attestationProviders@2021-06-01' = {
  name: '${namePrefix}-maa'
  location: location
  properties: {}
}

resource hsm 'Microsoft.KeyVault/managedHSMs@2023-07-01' = {
  name: '${namePrefix}-mhsm'
  location: location
  sku: {
    family: 'B'
    name: 'Standard_B1'
  }
  properties: {
    tenantId: tenantId
    initialAdminObjectIds: [
      hsmAdminObjectId
    ]
    enablePurgeProtection: true
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Disabled'
  }
}

resource hsmPrivateEndpoint 'Microsoft.Network/privateEndpoints@2023-09-01' = {
  name: '${namePrefix}-hsm-pe'
  location: location
  properties: {
    subnet: {
      id: '${vnet.id}/subnets/${privateSubnetName}'
    }
    privateLinkServiceConnections: [
      {
        name: 'hsmConnection'
        properties: {
          privateLinkServiceId: hsm.id
          groupIds: [
            'managedhsm'
          ]
        }
      }
    ]
  }
}

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: '${namePrefix}-law'
  location: location
  properties: {
    retentionInDays: 30
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: '${namePrefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: law.id
    IngestionMode: 'LogAnalytics'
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
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    publicNetworkAccess: 'Disabled'
  }
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-05-01' = {
  name: '${namePrefix}-aks'
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    dnsPrefix: '${namePrefix}-dns'
    kubernetesVersion: '1.30'
    networkProfile: {
      networkPlugin: 'azure'
    }
    agentPoolProfiles: [
      {
        name: 'sysnp'
        mode: 'System'
        count: 1
        vmSize: 'Standard_D4s_v5'
        osType: 'Linux'
        vnetSubnetID: '${vnet.id}/subnets/${aksSubnetName}'
      }
    ]
  }
}

resource confidentialGpuPool 'Microsoft.ContainerService/managedClusters/agentPools@2024-05-01' = {
  name: 'nccgpu'
  parent: aks
  properties: {
    mode: 'User'
    count: 1
    vmSize: 'Standard_NCC40ads_H100_v5'
    osType: 'Linux'
    workloadRuntime: 'KataCcIsolation'
    vnetSubnetID: '${vnet.id}/subnets/${aksSubnetName}'
  }
}

output attestationProviderName string = maa.name
output managedHsmName string = hsm.name
output aksClusterName string = aks.name

```

## 11. KQL 关联查询
```kql
let attestation = AzureDiagnostics
| where TimeGenerated > ago(24h)
| where Category in ("AttestationProviderLogs", "AksAudit")
| summarize attestation_failures = countif(ResultType !in ("Success", "Succeeded")), unauthorized_unseal_attempts = countif(tostring(OperationName) has "UnsealDenied"), gpu_cc_drift = countif(tostring(Properties_s) has "gpu_cc_mode=off") by bin(TimeGenerated, 30m), TenantId;
let skr = AzureDiagnostics
| where TimeGenerated > ago(24h)
| where Category == "ManagedHSMAuditEvent"
| summarize keyrelease_p95_ms = percentile(todouble(DurationMs), 95), keyrelease_calls = countif(OperationName == "KeyRelease"), keyrelease_denies = countif(ResultType !in ("Success", "Succeeded")) by bin(TimeGenerated, 30m), TenantId;
let enclave = ContainerLogV2
| where TimeGenerated > ago(24h)
| where LogMessage has_any ("NCC40ads_H100_v5", "SEV-SNP", "enclave", "SKR")
| summarize inference_p95_ms = percentile(todouble(extract("latency_ms=([0-9]+\.?[0-9]*)", 1, LogMessage)), 95), inference_calls = count(), enclave_boot_failures = countif(LogMessage has "boot_failed") by bin(TimeGenerated, 30m), TenantId;
attestation
| join kind=inner skr on TimeGenerated, TenantId
| join kind=leftouter enclave on TimeGenerated, TenantId
| summarize attestation_failures = sum(attestation_failures), unauthorized_unseal_attempts = sum(unauthorized_unseal_attempts), gpu_cc_drift = sum(gpu_cc_drift), keyrelease_p95_ms = percentile(keyrelease_p95_ms, 95), keyrelease_denies = sum(keyrelease_denies), inference_p95_ms = percentile(inference_p95_ms, 95), enclave_boot_failures = sum(enclave_boot_failures), inference_calls = sum(inference_calls) by TenantId
| order by keyrelease_p95_ms desc

```

## 12. 运行治理模型与轮转机制
```mermaid
flowchart LR
    Intake[Encrypted Prompt Intake] --> Quote[CPU and GPU Composite Quote Check]
    Quote --> Release[Managed HSM SKR Key Release]
    Release --> Infer[Confidential Inference Execution]
    Infer --> Audit[Evidence, Latency, and Drift Telemetry]
    Audit --> Rotate[Firmware, Policy, and Key Rotation Loop]

```

建议采用“证明采样、放钥回放、漂移回滚”三段运行机制：证明采样负责持续核验，放钥回放负责延迟与拒绝率观测，漂移回滚负责在异常时切断可疑节点。
对多租户联盟而言，建议按租户风险级别定义差异化放钥策略，高敏租户默认更严格的证明阈值与更短策略 TTL。
每次驱动、固件或策略更新前，先执行密钥链路压测和拒绝场景回放，避免在高峰时段暴露突发抖动。
建议补充“租户证明热图”与“放钥队列热图”双看板：前者展示不同租户在不同时段的证明成功密度，后者展示放钥队列等待时长分布。双看板联动后，可快速识别是证明层退化还是密钥层拥塞。
对于跨机构协同推理，建议预置“联邦租户隔离沙箱”，在策略升级前先在沙箱中回放高敏样本，确认策略变更不会放大某一租户的泄露面或时延抖动，再进入主平面。

## 13. 合规、审计与证据链设计
机密 GPU 治理的关键不是“是否加密”，而是“是否可复现地证明解密发生在可信边界内”。建议将证明报告、放钥日志、容器镜像摘要、租户策略版本统一关联到同一审计索引。
审计抽样建议覆盖三类高风险样本：跨租户并发峰值样本、固件更新窗口样本、异常重试样本。每类样本都应包含从证明到响应的完整链路证据。
面向外部合规评估，应提供可验证的“拒绝案例”证据，证明系统在条件不满足时确实阻断了放钥与执行。
建议按季度组织一次“明文暴露零容忍演练”，专门验证 RAM 与 `VRAM` 链路中不存在可读明文残留。
建议新增“证明口径一致性审计”：抽查同一请求在网关日志、证明日志、容器日志中的请求标识是否一致，防止因日志映射错误导致审计证据链断裂。
若联盟成员使用不同合规框架，应维护“条款对照索引”，将本地监管条款映射到统一策略字段，确保跨法域复核时口径一致。

## 14. 性能、可用性与韧性指标框架
指标应分为四簇：证明簇（证明成功率、证明延迟、漂移告警率）、放钥簇（`SKR` 成功率、拒绝率、`P95` 时延）、执行簇（端到端推理延迟、GPU 机密模式偏移）、审计簇（证据完整率、复盘耗时）。四簇指标共同决定上线资格。
韧性演练建议采用复合扰动：例如证明服务抖动叠加密钥峰值请求，或节点轮转叠加租户突发负载，验证系统在复合压力下是否仍能满足核心门槛。
告警模型建议保留 `5m`、`30m`、`24h` 三窗口，分别覆盖突发、持续和趋势异常，并将异常分级映射到不同处置剧本。
若出现推理延迟改善但证明拒绝率上升，应视为安全退化而非性能优化。
建议为 GPU 驱动升级建立“灰度护栏”：灰度期间单独统计证明拒绝率、放钥拒绝率、机密模式漂移率三项指标，任一指标超阈值即自动回滚到上一驱动基线。
对外部审计窗口，建议同步输出“证据完备度分数”，将证明、放钥、执行、回放四类证据量化，帮助审计团队快速判断复核优先级。

## 15. 实施里程碑与迁移节奏
建议采用 `T+14`、`T+60`、`T+150` 三阶段：第一阶段完成机密基线与策略建模，第二阶段完成证明与放钥闭环，第三阶段完成跨租户规模化与审计固化。
每阶段结束都需满足硬门槛：`SKR` `P95 <= 120ms`、端到端 `P95 <= 1.6s`、证明失败可阻断、漂移告警可追责。
迁移切换可采用“镜像观测 + 波次放量”，按租户批次逐步切换，避免一次性切流放大风险。
建议建立跨角色值守机制，明确平台、密钥、安全、业务团队在异常窗口中的决策边界。
建议在阶段切换点执行“红蓝联合演练”：红队模拟未授权放钥、蓝队验证阻断链路与审计回放，确保门禁策略不仅在正常路径生效，也能在异常路径稳定拒绝。
对于节假日或突发监管检查窗口，可启用“审计优先模式”，暂时提高证据落盘频率并压缩日志异步延迟，保证关键证据在窗口内可即时检索。

## 16. 三年风险调整后 TCO 与 ROI
### 16.1 三年期风险调整后 TCO 台账（美元）
| Route | Confidential GPU & Enclave Compute | Attestation, Managed HSM & SKR Control | Clean-Room Ops, Firmware & Key Governance | Memory-Exfiltration, IP Leak & Audit Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $6.400M | $3.200M | $3.600M | $2.800M | **$16.000M (1.00x)** |
| Route B (AWS Nitro CPU-Split Proxy) | $9.400M | $3.800M | $5.200M | $7.200M | **$25.600M (1.60x)** |
| Route C (Air-Gapped On-Prem HSM Cage) | $12.800M | $4.600M | $9.800M | $4.800M | **$32.000M (2.00x)** |
| Route D (Standard Cleartext VRAM Anti-Pattern) | $4.800M | $1.000M | $5.400M | $28.800M | **$40.000M (2.50x)** |

### 16.2 节省额、触发阈值与落地建议
Route A 通过 `AKS`、`NCC40ads_H100_v5`、`SEV-SNP`、`Azure Attestation`、`Managed HSM`、`SKR` 的连续链路实现机密计算闭环。相较 Route B，Route A 节省 `$9.600M / 37.5%`；相较 Route C，节省 `$16.000M / 50.0%`；相较 Route D，节省 `$24.000M / 60.0%`。
当规模达到 `>= 18` 联盟租户、`>= 2.4M` 每日机密推理会话，并要求 `SKR` `P95 <= 120ms` 与端到端证明推理 `P95 <= 1.6s` 时，应将 `Managed HSM` 策略命中率、证明拒绝阻断率、`VRAM` 模式漂移告警率写入硬门禁。达到该阈值后，Route A 的成本与风险曲线最稳健。
进一步建议把“租户差异化阈值”写入策略：高敏租户默认更严格的放钥并发上限与更短策略 TTL，普通租户采用标准阈值，以平衡联盟协作效率与风险控制强度。

## 17. 适配场景与不适配场景
适配场景包括：多方联合风控建模、联合临床数据协作、国防敏感设计协同等需要“可证明机密边界”的任务。
不适配场景包括：仅追求低成本演示、无证明治理团队、无法执行密钥策略审计的项目。
建议设立季度机密计算评审会，统一检查证明指标、放钥指标、执行指标与审计指标。
对于短期试点项目，仍应保留“证明失败即阻断”的底线，避免在试点阶段引入错误习惯。
对于联盟治理委员会，建议每月复核一次“租户风险分层清单”，核查高敏租户是否误落入标准策略档位，并检查例外策略是否按时过期回收，避免临时放宽长期化。
同时可建立“机密算力用量与风险预算联动表”，把租户算力配额、异常拒绝率、审计工时消耗放在同一视图，支撑下一周期的预算与策略联动决策。
该联动表还应记录策略误触发恢复时长，用于识别治理流程中的低效环节。
对于跨组织轮值团队，建议每月执行一次“操作手册一致性核对”，确保各团队使用同一套异常处置步骤与证据命名规范，避免交接时产生执行偏差。

## 18. 五步执行清单
第一步，确定租户隔离与证明策略基线；第二步，部署机密 GPU 节点与证明服务；第三步，打通 `Managed HSM` `SKR` 条件放钥链；第四步，建立漂移监控与拒绝回放机制；第五步，按周执行性能与审计联合复盘。
建议将策略变更、固件变更、密钥轮换、镜像升级统一纳入版本台账，确保每个变更都有明确责任人与回退路径。
发布治理上可设置“四方签收闸门”，上线后 `24` 小时内完成证明拒绝样本与放钥异常样本复盘，全部达标后再扩大租户覆盖。
对于跨监管区域部署，建议增加法域策略模板库和租户分层清单，避免用单一模板覆盖全部地区而产生合规偏差。
可额外建立“固件测量快照库”，对每次固件变更保留前后测量摘要、验证结论、回滚命令与责任签收。该快照库可显著缩短跨期审计时的证据准备时间。
