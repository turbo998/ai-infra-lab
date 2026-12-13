# 输电变电站 `IEC 61850` / `GOOSE` / `IEC 62351` 零信任诊断智能体选型 FAQ（Route A/B/C/D）

## 1. 场景定义与边界条件
本指南聚焦高压输电数字化变电站的诊断智能体架构选型，目标是在不触碰保护动作链路的前提下，把故障后分析效率提升到可运营化水平。场景覆盖 `280` 座 `220 kV–500 kV` 变电站与 `19,600` 台保护与控制 `IED`。生产系统必须同时处理 `IEC 61850` 的 `GOOSE` / `SV` / `MMS` 数据语义，以及 `IEEE C37.111` `COMTRADE` 故障录波文件。

业务约束的核心是“读写边界绝对不可模糊”。平台要求智能体只做只读诊断，不得具备任何向一次设备下发控制命令的路径，不得具备 `XCBR` / `CSWI` 对象写操作能力，不得进入 `Purdue` Level 1/2 过程总线与站控总线。所有分析动作应在 `Purdue` Level 3.5 `DMZ` 单向镜像区完成。

监管与标准约束同时存在：`IEC 62351-8` 要求证书绑定角色，`NERC CIP`（`CIP-005`、`CIP-007`、`CIP-010`）要求电子安全边界、系统加固与变更可审计。最终交付目标是故障后根因分诊 `P95 <= 1.5 s`，同时保持 `<= 3 ms` 保护跳闸确定性链路不受影响。

## 2. 成功判据与门禁策略
该类场景的成功判据由四组硬门禁组成。第一组是分区门禁：智能体访问目标区必须固定为 `L3_5_DMZ_MIRROR`，任何指向 `L1_PROCESS_BUS` 或 `L2_STATION_BUS` 的请求一律拒绝。第二组是操作门禁：只读对象白名单以外全部阻断，尤其要阻断 `MMS_WRITE`、`GOOSE_PUBLISH`、`SV_INJECT`、`SBOw`、`Oper`、`Cancel`。

第三组是身份门禁：证书必须满足 `IEC 62351` 角色绑定约束，TTL 不得超过 `60` 分钟，签发者指纹必须来自受信 HSM 链路，角色必须是 `DIAGNOSTICS_READONLY`。第四组是单向门禁：数据二极管链路必须只接收，且 `COMTRADE` 文件校验值必须是 `64` 位十六进制 SHA-256。

门禁执行策略采用 fail-closed。任何校验失败都不会降级为警告，而是直接阻断并触发 OT SOC 升级流程。这样做的目的是把风险消灭在控制链路之外，而不是依赖事后取证弥补。

## 3. 分层解耦参考架构
### 3.1 采集与镜像层
采集层负责在不干扰站内实时控制的前提下，镜像 `IEC 61850` 关键遥测与故障录波数据到 `Purdue` Level 3.5。`Azure Arc` 与 `Azure IoT Operations` 组合用于统一边缘接入、资产标识、站点健康态势与镜像策略下发。镜像范围严格限定为诊断必需字段，避免无边界复制造成安全面膨胀。

该层要求建立站点级标准化主键，例如 `SubstationId`、`IedName`、`FaultEventId`。统一主键可显著降低跨站点对账摩擦，使故障模式识别从“人工拼字段”转向“可程序化聚类”。

### 3.2 威胁检测与身份治理层
`Microsoft Defender for IoT` 在本层承担工业协议 DPI、异常行为识别与违规写操作诱因检测。重点监控 `MMS Write` 异常尝试、`GOOSE` 欺骗广播、资产画像漂移与横向探索痕迹。`Azure Key Vault Managed HSM` 提供证书链与密钥托管能力，配合 `IEC 62351-8` 角色绑定实现短时凭证与最小权限。

治理目标不是“发现后再处理”，而是“发现即阻断、阻断即审计”。当异常出现时，平台应同时生成机器可读告警与审计可读证据，满足运行值守与合规审查双重诉求。

### 3.3 诊断编排与只读智能体层
`Microsoft Foundry` 诊断 Copilot 仅在只读上下文运行，负责任务编排、录波摘要、保护动作关联建议和故障假设排序。它不直接连接站控命令通道，不具备写回控制语义。任何涉及控制对象路径的请求都由气闸守卫拒绝。

通过“只读建议 + 人工确认”的机制，平台把智能体价值集中在诊断提效，而不把其能力外溢到控制执行。这样既提升工程效率，也维持继电保护领域最关键的安全边界。

### 3.4 端到端拓扑
```mermaid
flowchart TD
    IEDs[IEC 61850 IED telemetry] --> Mirror[IoT Ops L3.5 mirror airlock]
    Mirror --> Defender[Defender for IoT DPI and anomaly detection]
    Defender --> HsmId[Managed HSM IEC 62351 identity checks]
    HsmId --> RoGuard[Iec61850OtZeroTrustAirlockGuard]
    RoGuard --> FoundryRO[Foundry read-only diagnostics copilot]
    FoundryRO --> Triage[Post-fault triage and runbook suggestion]
    Triage --> Audit[NERC CIP evidence trail]
```

## 4. 四路线定位与推荐
Route A 为推荐路径：`Azure Arc` + `Azure IoT Operations` + `Defender for IoT` + `Managed HSM` + `Foundry` 只读诊断协同。它在保持继电保护边界不变的前提下提供可规模化诊断能力，尤其适合多站点统一治理场景。

Route B 由 `Nozomi` / `Dragos` 被动监测设备叠加继保厂商门户组成。其优势在于工业安全可见性较强，但跨平台联动、身份统一、知识闭环往往需要额外工程整合。Route C 依赖人工携带临时设备现场采集与离线分析，恢复周期与人力成本高。Route D 属于明确反模式，即 IT/OT 扁平互通并允许双向控制访问。

## 5. 十二维度权衡矩阵
| 维度 | Route A：Arc + IoT Ops + Defender + MHSM + Foundry（推荐） | Route B：Nozomi / Dragos + 厂商孤岛门户 | Route C：人工现场采集与离线排障 | Route D：扁平 SCADA VLAN 双向访问反模式 |
|---|---|---|---|---|
| 1. 控制边界清晰度 | `Purdue` 分区与只读门禁可执行且可复盘 | 可见性高但执行边界分散 | 边界依赖人工流程纪律 | 边界模糊且高危路径可达 |
| 2. 故障分诊时效 | `P95 <= 1.5 s` 目标可工程化治理 | 分析能力较强但数据链路割裂 | 现场往返导致恢复滞后 | 高风险操作与分析链路耦合 |
| 3. 保护确定性影响 | `<= 3 ms` 保护链路隔离可验证 | 通常可隔离但跨系统验证成本高 | 人工接入可能引入临时扰动 | 生产控制面受 IT 流量干扰 |
| 4. 身份与凭证治理 | `IEC 62351` 短凭证 + HSM 链路统一 | 设备级策略多，平台级一致性弱 | 临时凭证管理复杂 | 长凭证与共享账号风险高 |
| 5. 协议级威胁检测 | DPI 与写操作探测一体化 | 被动检测强，处置闭环需外接 | 依赖人工识别与经验判断 | 探测与阻断链路缺失 |
| 6. 审计可解释性 | `NERC CIP` 证据链完整、检索统一 | 报表可得但跨域关联较重 | 证据散落在站点与工单 | 证据断裂且复盘困难 |
| 7. 扩展复制效率 | 统一模板可快速复制到新站点 | 复制受设备与门户差异影响 | 复制依赖现场人力密度 | 复制的是风险而非能力 |
| 8. 运营复杂度 | 控制面集中、职责清晰 | 多系统协同复杂度较高 | 现场流程隐性复杂度极高 | 事故处置复杂度失控 |
| 9. 资本与人力效率 | 自动化诊断释放专家产能 | 工具能力强但整合开销高 | 大量时间消耗在搬运与核对 | 人力被事故反复牵引 |
| 10. 长期演进弹性 | 组件边界清晰，可分阶段替换 | 供应商耦合导致改造摩擦 | 技术沉淀受限于人工流程 | 控制与分析紧耦合，整改需停电割接 |
| 11. 安全事件暴露 | 高危写路径默认不可达 | 可见性高但阻断策略碎片化 | 暴露窗口取决于现场规范 | 站控总线暴露于跨域横向移动与误控风险 |
| 12. 三年总成本与主因 | $30.000M (1.00x)，核心投入在分区治理与可审计自动化 | $56.400M (1.88x)，核心成本在多套监测与门户并行 | $78.000M (2.60x)，核心成本在人工与恢复延迟 | $138.000M (4.60x)，核心成本在高额风险事件与整改代价 |

## 6. Route A 深度拆解
Route A 的第一原则是“保护总线不触碰”。无论智能体分析能力多强，都不能跨越 `Purdue` L1/L2 边界。通过 L3.5 单向镜像区承接 `COMTRADE` 与 `MMS` 只读数据，可在不改变继保控制路径的前提下完成算法增益。

第二原则是“身份短期化与角色硬绑定”。`IEC 62351` 角色与证书 TTL 约束让凭证天然过期，降低长期凭证滥用概率。配合 HSM 签发链，可把身份控制从流程约定变成技术事实。

第三原则是“检测与阻断一体化”。仅有检测告警不足以保证边界安全，必须把阻断动作与审计证据同步产出，才能在站点规模扩大后保持一致执行质量。

## 7. Route B/C/D 对比洞察
Route B 在工业被动检测领域有成熟实践，`Nozomi` 与 `Dragos` 的协议识别和资产画像能力可形成较好可见性基础。但若缺乏统一身份治理与集中编排，跨站点闭环效率容易受限。

Route C 的问题在于恢复链路太依赖现场资源。当多站并发故障出现时，工程师调度、临时设备扫描、离线复核会迅速拉长恢复周期，且难以保证每次都按统一标准执行。

Route D 的风险是结构性不可接受。IT/OT 扁平互通一旦允许双向命令路径，智能体或自动化工具就可能在错误上下文触发控制动作，带来不可逆的运行风险与监管后果。

## 8. 关键问题 Q1–Q6
**Q1：为什么必须把 `280` 座站和 `19,600` 台 `IED` 放在统一零信任诊断控制面，而不是让各区域独立治理？**  
**A：** 独立治理会导致字段口径、告警分级、证书策略和升级路径逐步漂移。站点数量上升后，这种漂移会让总部难以形成统一风险视图，也会让跨站协同复盘变得低效。统一控制面并不否定区域差异，而是把差异限制在受控扩展域内，保证关键边界规则一致执行。

**Q2：`<= 3 ms` 保护跳闸确定性约束对架构设计意味着什么？**  
**A：** 意味着诊断系统必须从设计上与保护控制链路彻底隔离。任何会增加站内控制面抖动的采集方式都应避免。采用 `Purdue` L3.5 单向镜像让分析流量与控制流量解耦，是在高可靠场景中引入智能能力的前提。

**Q3：为什么 `NERC CIP` 约束下仍然需要智能体辅助，而不是仅靠人工流程？**  
**A：** 监管要求的是可控与可审计，而不是排斥自动化。只要智能体被限定在只读诊断边界内，并把每一步证据落入审计链，它可以显著缩短故障后定位时间，同时提升跨站点一致性。问题不在于“用不用智能体”，而在于“是否有可证明的边界”。

**Q4：`IEC 62351-8` 的证书与角色约束如何转化为可执行门禁？**  
**A：** 关键做法是把角色、签发链和 TTL 前置到每次请求校验。证书过期、签发者不在受信列表、角色非只读任一项不满足都应立即拒绝。这样身份策略不再依赖人工巡检，而成为每次调用的硬条件。

**Q5：为什么强调故障后分诊 `P95 <= 1.5 s`，而不是只看日级平均恢复时间？**  
**A：** 平均值会掩盖高风险长尾。电网运行场景中，真正影响调度决策的是故障发生后的前几分钟响应质量。若分诊延迟尾部过大，调度与运维团队就无法在关键窗口内执行最优动作，最终放大停电范围与恢复成本。

**Q6：Route A 相比 Route B/C/D 的商业价值如何量化，何时进入明确收益区间？**  
**A：** 三年总成本中，Route A 为 `$30.000M`，Route B 为 `$56.400M`，Route C 为 `$78.000M`，Route D 为 `$138.000M`。对应节省分别为 `$26.400M`、`$48.000M`、`$108.000M`。当站点规模达到 `>= 28` 或受管保护 `IED` 达到 `>= 1,800` 时，统一分区治理与只读自动诊断通常率先进入稳定净收益区间。

## 9. Python 零信任气闸守卫参考实现
```python
from __future__ import annotations

from dataclasses import dataclass
import re
from typing import Set


@dataclass(frozen=True)
class OtDiagnosticRequest:
    substation_id: str
    ied_name: str
    fault_event_id: str
    target_zone: str
    operation: str
    object_path: str
    cert_ttl_minutes: int
    issuer_thumbprint: str
    role: str
    diode_rx_only: bool
    comtrade_sha256: str


class Iec61850OtZeroTrustAirlockGuard:
    BLOCKED_ZONES: Set[str] = {"L1_PROCESS_BUS", "L2_STATION_BUS"}
    BLOCKED_OPERATIONS: Set[str] = {"MMS_WRITE", "GOOSE_PUBLISH", "SV_INJECT", "SBOw", "Oper", "Cancel"}
    BLOCKED_OBJECT_TOKENS: Set[str] = {"XCBR", "XSWI", "CSWI", "PTRC"}
    TRUSTED_ISSUERS: Set[str] = {
        "2f9de0c4f6e2b9a8d1c0e8f74a9d2c61b4e8f3a5",
        "7a2c6e11d4f9b8830b1fd6ae4d7cc8e37f21d94b",
    }

    def _assert_purdue_boundary(self, req: OtDiagnosticRequest) -> None:
        if req.target_zone in self.BLOCKED_ZONES:
            raise ValueError("target zone is forbidden by Purdue boundary")
        if req.target_zone != "L3_5_DMZ_MIRROR":
            raise ValueError("target zone must be L3_5_DMZ_MIRROR")

    def _assert_readonly_allowlist(self, req: OtDiagnosticRequest) -> None:
        if req.operation in self.BLOCKED_OPERATIONS:
            raise ValueError("blocked operation requested")
        for token in self.BLOCKED_OBJECT_TOKENS:
            if token in req.object_path:
                raise ValueError("blocked control object path requested")

    def _assert_iec62351_identity(self, req: OtDiagnosticRequest) -> None:
        if req.cert_ttl_minutes > 60:
            raise ValueError("certificate TTL exceeds 60 minutes")
        if req.issuer_thumbprint.lower() not in self.TRUSTED_ISSUERS:
            raise ValueError("certificate issuer thumbprint is not trusted")
        if req.role != "DIAGNOSTICS_READONLY":
            raise ValueError("role must be DIAGNOSTICS_READONLY")

    def _assert_unidirectional_integrity(self, req: OtDiagnosticRequest) -> None:
        if not req.diode_rx_only:
            raise ValueError("data diode must be receive-only")
        if not re.match(r"^[0-9a-f]{64}$", req.comtrade_sha256, re.IGNORECASE):
            raise ValueError("COMTRADE SHA-256 must be 64 hex characters")

    def validate(self, req: OtDiagnosticRequest) -> None:
        self._assert_purdue_boundary(req)
        self._assert_readonly_allowlist(req)
        self._assert_iec62351_identity(req)
        self._assert_unidirectional_integrity(req)


def _self_test() -> None:
    guard = Iec61850OtZeroTrustAirlockGuard()

    ok = OtDiagnosticRequest(
        substation_id="SUB-0221",
        ied_name="IED-PROT-17",
        fault_event_id="FAULT-20261214-0007",
        target_zone="L3_5_DMZ_MIRROR",
        operation="MMS_READ",
        object_path="LD0/LLN0.Str",
        cert_ttl_minutes=45,
        issuer_thumbprint="2f9de0c4f6e2b9a8d1c0e8f74a9d2c61b4e8f3a5",
        role="DIAGNOSTICS_READONLY",
        diode_rx_only=True,
        comtrade_sha256="b4f1d8ce6d6fbb2fdd42f0a83a8f3e7615f9e58011730f78e6a8454b8d29b0aa",
    )
    guard.validate(ok)

    def must_fail(mutator, needle: str) -> None:
        req = OtDiagnosticRequest(**ok.__dict__)
        req = mutator(req)
        try:
            guard.validate(req)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if needle not in str(ex):
                raise AssertionError(f"expected '{needle}' in '{ex}'")

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "target_zone": "L2_STATION_BUS"}),
        "forbidden by Purdue boundary",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "target_zone": "L3_DMZ"}),
        "must be L3_5_DMZ_MIRROR",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "operation": "MMS_WRITE"}),
        "blocked operation requested",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "object_path": "LD0/CSWI.Pos"}),
        "blocked control object path requested",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "cert_ttl_minutes": 75}),
        "TTL exceeds 60 minutes",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "issuer_thumbprint": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"}),
        "thumbprint is not trusted",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "role": "ENGINEERING_ADMIN"}),
        "must be DIAGNOSTICS_READONLY",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "diode_rx_only": False}),
        "receive-only",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "comtrade_sha256": "abc123"}),
        "must be 64 hex characters",
    )


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep 最小可用部署骨架（L3.5 只读镜像与不可变归档）
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'otairlock'

var suffix = uniqueString(resourceGroup().id)
var ehNamespaceName = toLower(take('${namePrefix}${suffix}eh', 50))
var eventHubName = 'comtrade-l35-mirror'
var storageName = toLower(take('${namePrefix}${suffix}sa', 24))
var keyVaultName = toLower(take('${namePrefix}${suffix}kv', 24))
var appInsightsName = '${namePrefix}-${suffix}-appi'
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = toLower(take('${namePrefix}-${suffix}-ro-airlock', 32))

var roleReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'acdd72a7-3385-48ef-bd42-f606fba81ae7')
var roleStorageBlobDataReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')

resource ehNamespace 'Microsoft.EventHub/namespaces@2024-01-01' = {
  name: ehNamespaceName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
    capacity: 1
  }
  properties: {
    minimumTlsVersion: '1.2'
    publicNetworkAccess: 'Enabled'
    isAutoInflateEnabled: true
    maximumThroughputUnits: 10
  }
}

resource comtradeHub 'Microsoft.EventHub/namespaces/eventhubs@2024-01-01' = {
  parent: ehNamespace
  name: eventHubName
  properties: {
    partitionCount: 4
    messageRetentionInDays: 3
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
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowSharedKeyAccess: false
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storage
  name: 'default'
  properties: {
    isVersioningEnabled: true
  }
}

resource archiveContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'cip-comtrade-archive'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource archiveImmutability 'Microsoft.Storage/storageAccounts/blobServices/containers/immutabilityPolicies@2023-05-01' = {
  parent: archiveContainer
  name: 'default'
  properties: {
    immutabilityPeriodSinceCreationInDays: 3650
    allowProtectedAppendWritesAll: false
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'premium'
    }
    enableRbacAuthorization: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    enabledForTemplateDeployment: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'ApplicationInsights'
  }
}

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: uamiName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {}
}

resource roAirlockApp 'Microsoft.App/containerApps@2024-03-01' = {
  name: appName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${uami.id}': {}
    }
  }
  properties: {
    managedEnvironmentId: managedEnv.id
    configuration: {
      activeRevisionsMode: 'Single'
      ingress: {
        external: false
        targetPort: 8080
        transport: 'auto'
      }
    }
    template: {
      containers: [
        {
          name: 'iec61850-ro-airlock'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'EVENTHUB_NAMESPACE'
              value: ehNamespace.name
            }
            {
              name: 'EVENTHUB_NAME'
              value: comtradeHub.name
            }
            {
              name: 'ARCHIVE_CONTAINER'
              value: archiveContainer.name
            }
            {
              name: 'KEYVAULT_URI'
              value: keyVault.properties.vaultUri
            }
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
          ]
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 6
      }
    }
  }
}

resource uamiEhReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(ehNamespace.id, 'uami-eh-reader', uamiName, roleReader)
  scope: ehNamespace
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiStorageReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'uami-storage-reader', uamiName, roleStorageBlobDataReader)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiKvReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(keyVault.id, 'uami-kv-reader', uamiName, roleReader)
  scope: keyVault
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output eventHubNamespace string = ehNamespace.name
output eventHubName string = comtradeHub.name
output archiveContainerName string = archiveContainer.name
output keyVaultUri string = keyVault.properties.vaultUri
```

## 11. KQL 故障联表与违规动作汇总
```kql
SubstationFaultEvents
| join kind=fullouter OtProtocolDetections on SubstationId, IedName, FaultEventId
| extend EffectiveSubstationId = coalesce(SubstationId, SubstationId1)
| extend EffectiveIedName = coalesce(IedName, IedName1)
| extend EffectiveFaultEventId = coalesce(FaultEventId, FaultEventId1)
| extend EffectiveTime = coalesce(EventTime, DetectionTime)
| project-away SubstationId1, IedName1, FaultEventId1
| summarize
    P95TriageMs = percentile(PostFaultTriageMs, 95),
    UnauthorizedWriteBlocks = countif(UnauthorizedMmsWriteBlocked == true),
    GooseSpoofAlerts = countif(GooseSpoofDetected == true),
    DiodeViolations = countif(DiodeViolationDetected == true),
    CertRoleFailures = countif(CertRoleValidationFailed == true),
    FaultsClosed = countif(TriageState == 'CLOSED')
  by EffectiveSubstationId, EffectiveIedName, bin(EffectiveTime, 1h)
| order by EffectiveTime desc, EffectiveSubstationId asc
```

## 12. 发布阶段与回退策略
建议采用三阶段落地。阶段一在 `20` 座站点执行影子分析，不下发任何运行建议。阶段二扩展到 `90` 座站点并启用受控自动分诊。阶段三覆盖全部 `280` 座站点并接入统一值守体系。

每阶段都必须连续通过边界门禁、身份门禁、只读门禁与二极管门禁四类检查。若任一门禁在高峰时段持续失败，系统应立即回退到上一个稳定策略版本，并冻结非必要变更，直至问题闭环。

```mermaid
flowchart LR
    Stage1[Stage 1 shadow on 20 substations] --> Stage2[Stage 2 controlled triage on 90 substations]
    Stage2 --> Stage3[Stage 3 full rollout on 280 substations]
    Stage3 --> GateCheck[Purdue identity readonly diode gates]
    GateCheck --> Promote[Promote baseline]
    GateCheck --> Rollback[Rollback and freeze]
    Rollback --> Stage2
```

## 13. 组织协同与职责划分
该场景建议建立“继保工程、OT SOC、平台工程、合规审计”四层协同机制。继保工程负责设备语义与动作边界定义，OT SOC 负责实时告警处置与升级，平台工程负责系统可用性与策略发布，合规审计负责 `NERC CIP` 证据闭环。

协同效率来自统一事实模型。若各团队各自维护资产口径与告警等级，故障复盘会被无谓争论消耗。统一主键和统一事件字典可将讨论重心拉回风险减缓与恢复效率。

常态化治理应关注四类指标：故障分诊时延、违规动作拦截率、证书策略合规率、跨站点恢复一致性。这些指标必须绑定责任人与改进行动，避免治理停留在报表展示。

组织治理还应补充“跨班次认知一致性”指标。很多输电企业在白班与夜班使用不同术语描述同一类告警，导致交接时出现语义断层。建议将告警字段、处理动作、升级节点、关闭条件统一映射到标准词典，并在值班系统中强制使用。这样可以显著降低因为文本理解偏差造成的重复排查与误升级。

在多省区协同场景中，建议按“总部控制面 + 区域执行面 + 站点证据面”三层责权模型推进。总部定义边界政策与豁免准入规则，区域负责排班与资源协调，站点负责现场真实性反馈。三层模型的价值在于，当事件跨区域扩散时，决策链条不会因权限归属不清而延迟。

## 14. 风险模型与韧性设计
风险模型应覆盖协议欺骗、身份漂移、边界越权、链路回放四类主风险。Route A 通过“协议检测 + 身份短凭证 + 分区硬门禁 + 单向链路校验”构建叠加防线，使单点失效不演化为系统性风险。

韧性设计强调“先保边界再提效率”。在大规模站点并发故障场景中，平台应优先保证只读边界稳定，再逐步扩大自动化分诊吞吐，避免在高压期引入激进策略。

演练计划应覆盖通信抖动、证书轮换失败、录波文件损坏、告警风暴和跨班交接失误等真实场景。持续演练比单次测试更能检验体系成熟度。

风险量化建议采用“概率 × 影响 × 可检测性 × 可恢复性”四因子分层评分。对于保护误动作相关风险，应提高影响权重并设置更低触发阈值；对于告警噪声类风险，可通过可检测性与可恢复性补偿降低误报治理成本。通过统一评分模型，平台可以把整改资源优先投入到高风险高暴露项，而不是平均分配到所有问题。

此外，应把供应链变更纳入韧性设计主线。继保装置固件升级、边缘节点补丁、证书根链更新、镜像模板替换都可能改变运行时行为。建议每次供应链变更都执行最小化回归包：边界门禁回归、身份门禁回归、单向链路回归、审计完整性回归，并且形成可追溯版本签名。

## 15. 运行时拓扑与治理闭环
推荐三队列拓扑：镜像采集队列、诊断分诊队列、合规审计队列。这样可以将实时采集压力与分析计算压力分离，防止单队列拥塞传导到全链路。

治理闭环由“采集 -> 校验 -> 分诊 -> 升级 -> 归档”组成。每个状态迁移都应包含触发依据与责任主体，确保任何审计询问都能在分钟级给出可复核证据。

在容量规划方面，建议对三队列分别定义独立的背压策略与丢弃策略。镜像采集队列应优先保证关键事件不丢失，可接受低优先级诊断字段延迟；分诊队列应优先保证时效，必要时可把低优先级事件转入延迟处理通道；合规审计队列应保证最终一致与不可篡改，不应被临时性能优化绕过。分层背压可避免局部拥塞演变为系统性阻塞。

治理闭环还应绑定“策略版本可观测性”。每条分诊结论都应记录命中的门禁规则版本、证书策略版本、检测模型版本和知识库版本。这样在复盘时可以精确判断问题来自策略缺陷、数据偏差还是执行异常，减少拍脑袋式回退。

```mermaid
flowchart TD
    MirrorFeed[IEC 61850 mirrored feed] --> ValidationQueue[Boundary and identity validation queue]
    ValidationQueue --> TriageQueue[Fault triage queue]
    TriageQueue --> RoGate[Iec61850OtZeroTrustAirlockGuard]
    RoGate --> EscalationQueue[OT SOC escalation queue]
    RoGate --> KnowledgeHub[Read-only diagnostics knowledge hub]
    EscalationQueue --> ComplianceTrail[NERC CIP compliance trail]
    KnowledgeHub --> ComplianceTrail
```

## 16. 三年 TCO 与 ROI 定量
### 16.1 三年六列成本表（`280` 站点 / `19,600` IED）
| Route | Edge Arc/IoT Ops/Defender/MHSM/Cloud Infra | Purdue L3.5 Airlock & IEC 61850 Engineering | Protection Engineering & OT SOC Ops | NERC CIP Audit & Residual Misoperation Risk | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $8.700M | $5.700M | $9.000M | $6.600M | $30.000M (1.00x) |
| Route B | $23.400M | $6.900M | $15.300M | $10.800M | $56.400M (1.88x) |
| Route C | $3.600M | $2.700M | $34.500M | $37.200M | $78.000M (2.60x) |
| Route D | $9.900M | $6.300M | $18.600M | $103.200M | $138.000M (4.60x) |

### 16.2 相对 Route A 的节省与拐点
| 对比路线 | 三年差额 | 节省比例 | 解释 |
|---|---:|---:|---|
| Route B | $26.400M | 46.8% | 多套被动监测与门户并行导致治理与集成成本抬升。 |
| Route C | $48.000M | 61.5% | 人工现场流程在规模化场景下成本和时延双升。 |
| Route D | $108.000M | 78.3% | 扁平互通导致高危路径暴露和整改代价持续累积。 |

当受管输电站达到 `>= 28` 或受管保护 `IED` 达到 `>= 1,800` 时，Route A 常率先进入稳定净收益区间。规模继续扩大后，统一边界治理与自动分诊的边际优势会持续放大。

## 17. Good fit vs Not for
**Good fit：**
- 需要在不触碰保护控制链路前提下提升故障分诊效率的大规模输电运营方。  
- 希望将 `IEC 61850` 与 `NERC CIP` 要求落地为可执行门禁的组织。  
- 具备跨站点统一运维诉求并愿意投入平台化治理能力的团队。  

**Not for：**
- 站点数量很少且人工流程可长期稳定维持的短周期项目。  
- 缺乏 OT 与平台协同机制、无法维护策略生命周期的团队。  
- 仍希望保留双向命令访问并允许分析工具触达控制路径的组织。  

在电网保护场景中，速度价值必须服从边界价值。Route A 的核心意义是把“不能做错事”工程化，然后在安全前提下持续提升“更快做对事”的能力。

对于董事会与监管沟通，建议将价值表达分为三层：第一层是安全边界可证明，第二层是恢复效率可量化，第三层是长期成本可预测。三层叙事能够避免只谈降本或只谈技术先进性带来的偏差，帮助决策层理解为什么要在看似保守的边界策略上持续投入。

很多输电数字化项目受挫并非技术方案错误，而是上线后缺少持续治理节奏。建议固定“周度风险例会 + 月度跨站复盘 + 季度红队演练”三段机制，把指标、责任人、整改期限写入同一看板，确保每条问题都能追踪到闭环结果。

## 18. 五步落地路线与执行清单
**五步落地路线：**
1. 统一站点主键与设备命名规范，建立跨站点一致事件模型。  
2. 打通 L3.5 单向镜像链路，限定 `COMTRADE` / `MMS` 只读诊断数据面。  
3. 落地 `IEC 62351` 短凭证与角色绑定，固化只读身份策略。  
4. 上线协议级威胁检测与只读气闸守卫，形成阻断与审计联动。  
5. 以周为节奏执行压测、演练、复盘与阈值优化。  

**Day-0 / Day-2 生产执行清单：**
- Day-0: 固化 `Purdue` 分区映射、站点清单、关键 `IED` 目录与升级联系人。  
- Day-0: 验证 `IEC 61850` 镜像路径，确认 `GOOSE` 与 `MMS` 诊断数据在 L3.5 可读可追踪。  
- Day-0: 部署证书策略并校验 `IEC 62351` 角色绑定、TTL 约束与签发链一致性。  
- Day-0: 启用只读操作白名单，确认 `MMS_WRITE`、`SBOw`、`Oper` 等控制动作被稳定阻断。  
- Day-0: 校验数据二极管接收单向性与 `COMTRADE` SHA-256 完整性校验结果。  
- Day-2: 执行多站并发故障压测，确认故障分诊 `P95 <= 1.5 s` 稳定达标。  
- Day-2: 演练告警风暴场景，验证 OT SOC 升级路径与值守轮换机制不中断。  
- Day-2: 演练证书轮换与失效场景，确认失效凭证请求被即时拒绝并可审计。  
- Day-2: 复核 `NERC CIP` 证据链完整性，确保 `CIP-005/007/010` 关键记录齐全。  
- Day-2: 发布首轮验收包，覆盖时效、边界、合规、恢复和成本指标。  
