# 全球 AI 网关 BGP/RPKI/ROV 与 Anycast 黑洞缓解选型 FAQ（#608）

## 1. 场景定义与边界约束
本场景假设企业在全球部署 `64` 个 `/24` IPv4 与 `/48` IPv6 `Anycast` 前缀，分布在 `48` 个对等 PoP，承载 `180,000` RPS 的受监管 AI 与支付 API 入口流量。控制面以 `RFC 4271` 为基础，必须同时处理 `RFC 6811` 所定义的 `RPKI` `ROV` 校验、`RFC 7854` 的 `BMP` 多点采集、以及 `RFC 9234` `OTC` 相关路由泄露传播链。边界条件不是“只要检测到异常就立即切走流量”，而是要在跨洲负载、时区值班、监管窗口和客户 SLA 同时成立的前提下，确保动作既快又可解释。

更严格的约束来自业务连续性：任何自治策略都不允许以“全局前缀撤销”作为默认动作，也不允许在证据不足时跨区域排空容量。平台必须在同一个事件上下文里同时呈现路由真实性、PoP 健康度、入口请求损失、以及动作回退可行性，避免网络团队和业务团队分别在不同控制台做相互矛盾的决策。只有先定义清晰边界，后续架构和 TCO 对比才有可执行意义。

## 2. 成功判据与硬性门禁
成功标准有四个不可放宽的门槛：其一，劫持检测到流量缓解的链路 `P95 <= 12 s`；其二，进入自动动作前必须满足 `>= 3` 个独立 `BMP` 采集器共识；其三，缓解期间全球可用容量保留比例 `>= 65%`；其四，在任意 `180 s` fencing epoch 内排空 PoP 数量 `<= 2`。这四项指标缺一不可，因为它们分别对应响应速度、证据可信度、可用性下限和爆炸半径约束。

治理上还需要把“动作通过”拆成三层结果：自动执行、人工确认、拒绝执行。若 `ROA` 与起源 ASN 不匹配或出现 `/25` 子前缀注入，系统可直接阻断并触发限制动作；若证据共识不足则降级为人工确认；若容量门槛将被打穿则拒绝高风险动作并保留观测模式。该分层可以把快速响应与审慎控制统一到一个确定性状态机中，避免误报时出现反向放大。

## 3. 分层参考架构
### 3.1 边缘 Anycast 与 BMP/RPKI 采集层
入口层由 `Azure Front Door` `Anycast` 与 `Azure DDoS Protection` 构成，目标是把协议面攻击、突发流量和区域退化统一收敛到可观测入口。`Network Watcher` 与多路 `BMP` 采集器负责输出路由视图、对等状态和传播轨迹，`RPKI` `ROA` 元数据通过受控缓存刷新进入校验链路。该层关注“看见什么”而不是“立刻做什么”，任何动作建议都必须附带足够上下文。

### 3.2 确定性 ROA/ROV 与爆炸半径护栏层
决策层以 `ROV` 与 `ROA` 为第一门禁，拒绝未经授权起源 ASN 和越界子前缀。随后执行多采集器共识、容量保留和 PoP 排空上限判断，形成可回放的动作条件集合。即便 `Kentik` 与 `ThousandEyes` 提供外部观测证据，也只能作为补充信号，不能替代硬门禁。该层的核心价值是把“看起来危险”转化为“可证明危险”，再把动作范围压到受控区间。

### 3.3 分环流量切换与审计层
执行层采用 Observe、Controlled、Automated 三环机制。Observe 只记录不动作；Controlled 允许在限定区域执行低风险切换并强制人工确认；Automated 仅在门禁稳定满足时放行。每次动作都绑定单调递增 fencing epoch、冷却窗口、回退目标、以及动作后验证任务，审计日志包含动作前证据快照与动作后业务指标对账结果。

### 3.4 端到端拓扑流
```mermaid
flowchart LR
    Ingress[Front Door Anycast Ingress] --> Telemetry[BMP and Network Watcher Streams]
    Telemetry --> Validation[RPKI ROA and ROV Guard]
    Validation --> Policy[Blast Radius and Capacity Policy]
    Policy --> Action[Ringed Traffic Shift Or Hold]
    Action --> Audit[Immutable Incident Audit Trail]
```

## 4. 四路线定位与推荐
Route A（推荐）将入口、观测、策略、执行和演练纳入同一治理域，适用于高并发、强监管、强可用性承诺的组织。Route B 以 `Kentik`、`ThousandEyes` 与外部 GRE 清洗为主，观测能力强但闭环割裂；Route C 依赖人工 Looking-Glass 与运营商 `LOA` 升级，成本初期看似可控却难以满足秒级恢复；Route D 缺少 `ROV` 强制校验并允许无护栏自治撤销，属于应明确禁止的生产反模式。

推荐结论并非“云原生必然便宜”，而是“统一治理域下的确定性动作更可持续”。Route A 的优势来自行动纪律：以 `ROA`/`ROV` 约束动作起点，以共识与容量约束动作边界，以分环和回退约束动作节奏。这样既能压缩真实劫持窗口，也能在误报时保持系统不自伤。对于跨区域金融或支付入口，这是可被审计接受的最小策略集合。

## 5. 12 维度路线对照矩阵
| 评估维度 | Route A（Front Door + DDoS + Network Watcher + Foundry） | Route B（Kentik + ThousandEyes + 外部清洗） | Route C（人工 NOC + Looking-Glass + LOA） | Route D（无校验自治撤销） |
|---|---|---|---|---|
| 1 场景适配性与治理匹配度 | 面向高并发受监管入口，策略和执行同域治理，跨区一致性较强 | 观测能力突出但执行分散，需额外编排才能满足强监管闭环 | 适合低频故障环境，难以覆盖高并发与秒级承诺 | 在高风险场景下不可接受，极易放大局部异常 |
| 2 检测到缓解时延可达性 | 通过预置门禁和分环执行可逼近 `P95<=12s` 目标 | 跨平台联动导致动作延迟波动明显 | 人工升级常见 `45-180` 分钟暴露窗口 | 可能“很快”但不可控，错误动作代价极高 |
| 3 RPKI/ROV 与子前缀防御深度 | 强制 `ROA` 校验并阻断 `/25` 注入，证据可追溯 | 可观测到异常但防御策略依赖外部流程整合 | 主要依赖人工识别，防御一致性不足 | 默认接受可疑路由，缺少刚性验证 |
| 4 Anycast 爆炸半径护栏完备性 | 同时约束容量保留与PoP排空，避免全局黑洞 | 可设阈值但执行链路分裂，跨域一致性较弱 | 靠经验控制，难以稳定执行量化护栏 | 常触发过度撤销，易造成系统性自伤 |
| 5 误报抑制能力成熟度评估 | `BMP` 多采集器共识 + 冷却窗口可抑制噪声放大 | 多数据源有利于识别，但动作确认复杂 | 误报可人工过滤但代价高且响应慢 | 误报直接触发高危动作，风险不可控 |
| 6 控制面与数据面耦合治理质量 | 控制面判定可直接驱动受限数据面动作，耦合可管理 | 控制面强但数据面执行接口多，耦合脆弱 | 控制面与数据面分离明显，依赖人工桥接 | 耦合失控，策略与执行缺乏边界 |
| 7 审计与事后重放可追溯性 | 事件链完整保存，动作前后证据可重放可对账 | 多系统日志分散，重建时间线成本较高 | 工单记录可追溯但细粒度证据不连续 | 证据断层多，难通过严格审计 |
| 8 Chaos GameDay 可验证性与可复现度 | 可将演练纳入同一策略面，指标闭环明确 | 需要跨供应商协同演练，准备成本偏高 | 可演练但覆盖面受限，难以规模化 | 演练结果不稳定，无法形成可信基线 |
| 9 运维负担与NetSRE压力曲线 | 以自动化门禁降低夜间人工压力，值守聚焦例外 | 多控制台切换增加协同与值守摩擦 | 人工值守成本高，经验依赖强 | 事故期抢修压力极高且不可预测 |
| 10 锁定风险与迁移弹性空间 | 通过标准协议与分层接口降低深度锁定 | 供应商组合灵活但整合复杂度长期存在 | 供应商锁定较低但流程不可扩展 | 技术债与流程债双重锁定最严重 |
| 11 安全暴露面与拦截风险 | 明确限制中间链路解密与越权动作，曝光面可控 | 外部链路增多带来额外密钥与令牌治理压力 | 人工通道和临时账号易形成薄弱环节 | 缺乏最小权限与动作隔离，风险最高 |
| 12 三年TCO与成本驱动结构 | `$24.000M`(`1.00x`)：平台投入可控，演练和守护驱动稳态 | `$45.600M`(`1.90x`)：订阅与跨平台整合成本长期抬升 | `$62.400M`(`2.60x`)：人工值守和长暴露损失主导成本 | `$114.000M`(`4.75x`)：黑洞级事故与赔偿准备金主导 |

## 6. Route A 深度设计
Route A 的工程重点是控制面和数据面分拆。控制面负责证据摄取、`ROA` 解析、`ROV` 判定、配额和爆炸半径计算；数据面负责入口流量切换、PoP 权重调整和区域回退。两者通过可审计契约交互，杜绝直接脚本越权。这样即使模型侧关联分析出现偏差，也无法绕过硬门禁直接触发全局动作。

`RPKI-RTR`（`RFC 8210`）缓存验证策略建议采用双缓存与时序回放：主缓存提供在线判定，影子缓存用于异步比对与异常检测。`Front Door` origin group 的 weight/drain 机制必须绑定容量上限和排空上限，确保切换动作永远不会越过策略预算。`BMP` 共识建议引入来源独立性约束，避免三路采集都来自同一网络视角而造成“伪共识”。

## 7. Route B/C/D 失效模式对比
Route B 的常见失效模式是“看得见但收不住”：异常证据分散在多个平台，动作授权跨团队，真正执行时往往错过最佳窗口。Route C 的主要风险是“能解释但来不及”：人工流程审慎但响应慢，且跨时区交接会引入口径偏差。Route D 的失效模式最危险：动作速度快但约束缺失，可能把局部路由污染放大为全球业务事故。

对比结论是，失效模式不是工具优劣，而是治理结构差异。只有把证据可信度、动作边界和回退能力写成机器可执行规则，并由人工值守在例外路径上接管，系统才能在高压状态保持可预测行为。否则再丰富的观测也会被流程迟滞抵消，再快的自动化也会被缺少边界的动作反噬。

## 8. 量化 FAQ（Q1-A1 至 Q6-A6）
**Q1: 何时必须触发自动缓解而不是继续观测？**  
**A1:** 当三路独立 `BMP` 采集器同时报告同一前缀异常，且 `ROV` 判定为 Invalid，且入口损失率在 `30 s` 窗口内连续三次超过基线 `2.5x`，应进入 Controlled 或 Automated 环。示例：若基线失败率 `0.4%`，实时失败率升到 `1.2%`，放大倍数 `1.2 / 0.4 = 3.0`；满足倍数门槛后再检验容量门槛。若预计切换后保留容量 `72%`，高于 `65%`，可执行受控切换。

**Q2: 为什么要限制每个 `180 s` epoch 最多排空 `2` 个 PoP？**  
**A2:** 该限制用于抑制连锁过度反应。假设每个 PoP 承载均值 `1/48` 全局流量，但峰值时头部 PoP 承载可达均值 `1.8x`。若一次排空 `4` 个头部 PoP，潜在丢失容量约为 `4 × (1/48 × 1.8) = 15%` 以上，再叠加路由重收敛抖动，容易击穿剩余区域缓冲。限制为 `2` 个可把单轮冲击压在约 `7.5%` 量级，更符合稳定收敛。

**Q3: 如何计算切换动作是否满足 `P95 <= 12 s`？**  
**A3:** 以事件时间线拆分四段：告警汇聚 `t1`、策略判定 `t2`、入口执行 `t3`、业务验证 `t4`。总时延 `T = t1 + t2 + t3 + t4`。若历史窗口 200 次事件中第 190 位（P95）`T = 11.6 s`，则满足目标。若 `t2` 因证据争议从 `1.1 s` 升至 `3.4 s`，新的 `T` 可能超过 `12 s`，应优先优化证据汇聚和判定并发，而非盲目收紧执行阶段超时。

**Q4: Route A 相比 Route B 的财务优势如何落到月度预算？**  
**A4:** 三年节省 `USD 21.600M`，折算月度约 `21.600 / 36 = USD 0.600M`。若团队把其中 `35%` 用于演练与守护升级，仍有 `USD 0.390M` 月度净改善空间。若一次重大事故平均赔付与损失为 `USD 2.4M`，则仅需避免 `2.4 / 0.390 ≈ 6.15` 个月内一次事故，即可证明投入合理。该计算让财务、运营、技术共享同一收益模型。

**Q5: 何时应从 Automated 回退到 Controlled？**  
**A5:** 当任一门槛连续 `2` 个窗口触发异常：如共识采集器从 `>=3` 跌至 `2`、保留容量预测从 `68%` 跌至 `63%`、或回退验证失败率高于基线 `1.8x`。示例：若基线失败率 `0.5%`，阈值为 `0.9%`，实时连续两窗达到 `1.0%` 与 `1.1%`，应降环并触发人工确认。该规则避免自动化在证据衰减阶段继续扩大动作。

**Q6: 规模阈值为何设为 `>=8` Anycast 前缀或 `>=20,000` RPS？**  
**A6:** 当规模低于阈值时，人工流程的机会成本仍可能可控；超过阈值后，暴露窗口与协同摩擦呈非线性增长。以 `20,000` RPS 计算，`12 s` 中断对应请求影响约 `240,000` 次；若 `45 min` 人工窗口则是 `54,000,000` 次。两者比值 `54,000,000 / 240,000 = 225`，说明自动化门禁带来的时延缩短会直接转换成数量级差异的业务保护。

## 9. Python 守护器（BgpRpkiAnycastMitigationGuard）
```python
from __future__ import annotations

from dataclasses import dataclass
from ipaddress import ip_network


@dataclass(frozen=True)
class BgpIncident:
    incident_id: str
    prefix_cidr: str
    ip_family: str
    observed_prefix_len: int
    authorized_origin_asn: int
    observed_origin_asn: int
    roa_max_prefix_len: int
    confirming_collectors: int
    retained_capacity_ratio: float
    pops_drained_in_epoch: int
    previous_fencing_epoch: int
    fencing_epoch: int
    cooldown_seconds: int


class BgpRpkiAnycastMitigationGuard:
    def _verify_roa_and_rov(self, incident: BgpIncident) -> None:
        network = ip_network(incident.prefix_cidr, strict=False)
        if incident.ip_family not in ('ipv4', 'ipv6'):
            raise ValueError('unsupported ip_family')
        if incident.observed_origin_asn != incident.authorized_origin_asn:
            raise ValueError('ROV failure: unauthorized origin ASN')
        if incident.observed_prefix_len > incident.roa_max_prefix_len:
            raise ValueError('ROA failure: observed prefix length exceeds ROA maxPrefixLen')
        if incident.ip_family == 'ipv4' and incident.observed_prefix_len > 24:
            raise ValueError('ROV failure: ipv4 sub-prefix narrower than /24 detected')
        if incident.ip_family == 'ipv6' and incident.observed_prefix_len > 48:
            raise ValueError('ROV failure: ipv6 sub-prefix narrower than /48 detected')
        if network.prefixlen != incident.observed_prefix_len:
            raise ValueError('prefix length mismatch between CIDR and observed prefix length')

    def _verify_bmp_quorum(self, incident: BgpIncident) -> None:
        if incident.confirming_collectors < 3:
            raise ValueError('insufficient BMP collector quorum')

    def _verify_anycast_blast_radius(self, incident: BgpIncident) -> None:
        if incident.retained_capacity_ratio < 0.65:
            raise ValueError('Anycast capacity floor violated')
        if incident.pops_drained_in_epoch > 2:
            raise ValueError('too many PoPs drained in one epoch')

    def _verify_fencing_epoch_and_cooldown(self, incident: BgpIncident) -> None:
        if incident.fencing_epoch <= incident.previous_fencing_epoch:
            raise ValueError('fencing epoch must be strictly monotonic')
        if incident.cooldown_seconds < 180:
            raise ValueError('cooldown must be at least 180 seconds')

    def validate_incident(self, incident: BgpIncident) -> None:
        self._verify_roa_and_rov(incident)
        self._verify_bmp_quorum(incident)
        self._verify_anycast_blast_radius(incident)
        self._verify_fencing_epoch_and_cooldown(incident)


def _self_test() -> None:
    guard = BgpRpkiAnycastMitigationGuard()
    good = BgpIncident(
        incident_id='INC-2026-1208-001',
        prefix_cidr='203.0.113.0/24',
        ip_family='ipv4',
        observed_prefix_len=24,
        authorized_origin_asn=64510,
        observed_origin_asn=64510,
        roa_max_prefix_len=24,
        confirming_collectors=4,
        retained_capacity_ratio=0.78,
        pops_drained_in_epoch=2,
        previous_fencing_epoch=19,
        fencing_epoch=20,
        cooldown_seconds=240,
    )
    guard.validate_incident(good)

    def expect_fail(patch: dict, expected: str) -> None:
        payload = good.__dict__.copy()
        payload.update(patch)
        bad = BgpIncident(**payload)
        try:
            guard.validate_incident(bad)
            raise AssertionError('expected failure')
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f'expected {expected!r}, got {str(ex)!r}')

    expect_fail({'observed_origin_asn': 64511}, 'unauthorized origin ASN')
    expect_fail({'observed_prefix_len': 25, 'prefix_cidr': '203.0.113.0/25', 'roa_max_prefix_len': 25}, 'narrower than /24')
    expect_fail({'confirming_collectors': 2}, 'collector quorum')
    expect_fail({'retained_capacity_ratio': 0.61}, 'capacity floor violated')
    expect_fail({'pops_drained_in_epoch': 3}, 'too many PoPs drained')
    expect_fail({'fencing_epoch': 20, 'previous_fencing_epoch': 20}, 'strictly monotonic')
    expect_fail({'cooldown_seconds': 120}, 'at least 180 seconds')


if __name__ == '__main__':
    _self_test()
```

## 10. Bicep 最小可用部署骨架
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'bgprpkiguard'

var suffix = uniqueString(resourceGroup().id)
var eventHubNamespaceName = toLower(take('${namePrefix}${suffix}ehns', 50))
var eventHubName = 'bmp-rpki-telemetry'
var logAnalyticsName = '${namePrefix}-${suffix}-law'
var appInsightsName = '${namePrefix}-${suffix}-appi'
var afdProfileName = toLower(take('${namePrefix}${suffix}afd', 50))
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = 'bgp-rpki-mitigation-guard'

var roleReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'acdd72a7-3385-48ef-bd42-f606fba81ae7')
var roleEventHubsDataReceiver = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'a638d3c7-ab3a-418d-83e6-5f17a39d4fde')

resource eventHubNamespace 'Microsoft.EventHub/namespaces@2024-01-01' = {
  name: eventHubNamespaceName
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

resource bmpTelemetryHub 'Microsoft.EventHub/namespaces/eventhubs@2024-01-01' = {
  parent: eventHubNamespace
  name: eventHubName
  properties: {
    partitionCount: 4
    messageRetentionInDays: 3
    status: 'Active'
  }
}

resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: logAnalyticsName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 90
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

resource afdProfile 'Microsoft.Cdn/profiles@2023-05-01' = {
  name: afdProfileName
  location: 'Global'
  sku: {
    name: 'Premium_AzureFrontDoor'
  }
  properties: {}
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

resource mitigationGuardApp 'Microsoft.App/containerApps@2024-03-01' = {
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
          name: 'bgp-rpki-mitigation-guard'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'EVENTHUB_NAME'
              value: bmpTelemetryHub.name
            }
            {
              name: 'EVENTHUB_NAMESPACE_ID'
              value: eventHubNamespace.id
            }
            {
              name: 'LOG_ANALYTICS_ID'
              value: logAnalytics.id
            }
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'AFD_PROFILE_ID'
              value: afdProfile.id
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
        maxReplicas: 10
      }
    }
  }
}

resource uamiEventHubReceiver 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(eventHubNamespace.id, 'uami-eh-receiver', uamiName, roleEventHubsDataReceiver)
  scope: eventHubNamespace
  properties: {
    roleDefinitionId: roleEventHubsDataReceiver
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiLogReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(logAnalytics.id, 'uami-log-reader', uamiName, roleReader)
  scope: logAnalytics
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiAfdReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(afdProfile.id, 'uami-afd-reader', uamiName, roleReader)
  scope: afdProfile
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output eventHubNamespaceId string = eventHubNamespace.id
output eventHubName string = bmpTelemetryHub.name
output logAnalyticsId string = logAnalytics.id
output frontDoorProfileId string = afdProfile.id
```

## 11. KQL 关联查询
```kql
BmpRouteEvents
| join kind=fullouter GuardDecisionEvents on PrefixCidr, PopCode, IncidentId
| extend EffectivePrefix = coalesce(PrefixCidr, PrefixCidr1)
| extend EffectivePop = coalesce(PopCode, PopCode1)
| extend EffectiveIncident = coalesce(IncidentId, IncidentId1)
| extend EffectiveEventTime = coalesce(EventTime, DecisionTime)
| project-away PrefixCidr1, PopCode1, IncidentId1
| summarize
    P95DetectToShiftSeconds = percentile(DetectToShiftSeconds, 95),
    RpkInvalidBlocks = countif(RovState == 'Invalid'),
    SubprefixBlocks = countif(SubprefixLeakDetected == true),
    QuorumSuppressedAlerts = countif(CollectorQuorumMet == false),
    CapacityFloorBlocks = countif(RetainedCapacityRatio < 0.65),
    PopDrainBlocks = countif(PopsDrainedInEpoch > 2)
  by EffectivePrefix, bin(EffectiveEventTime, 5m)
| order by EffectiveEventTime desc, EffectivePrefix asc
```

## 12. 分环发布与回退策略
建议采用 Observe、Controlled、Automated 三环发布。Observe 环只做证据采集与风险评分，不触发写动作；Controlled 环允许受限流量迁移并强制双人确认；Automated 环仅在门禁连续稳定时放行。每次晋级前都要验证检测时延、误报率、容量保留、回退成功率四项指标，任何一项退化都应降环。该机制避免“功能已上线但纪律未上线”的治理错位。

回退设计应覆盖三层：流量回退、策略版本回退、值守流程回退。只回退流量而不回退策略，下一次抖动仍可能复发；只回退策略而不扩容值守，人工链路仍会堵塞。推荐把回退动作写成可执行 runbook，并在演练中验证回退耗时、回退后稳定期、以及二次触发概率，从而将回退从应急动作提升为常态能力。

```mermaid
flowchart LR
    Observe[Observe Ring] --> Controlled[Controlled Ring]
    Controlled --> Automated[Automated Ring]
    Automated --> Verify[Verify Latency Capacity and Replay]
    Verify --> Promote[Promote Policy Baseline]
    Verify --> Rollback[Rollback to Prior Ring]
    Rollback --> Controlled
```

## 13. 运营模型与 RACI 边界
NetSRE 负责路由证据质量、策略参数维护和动作后验证；AppSRE 负责业务影响判读、降级策略和客户沟通；Peering Desk 负责运营商协同、`LOA` 升级与互联变更窗口管理。三方必须共享统一事件词典，避免“网络事件已收敛但业务事件仍扩散”的断层。建议每次事件固定输出一个联合纪要，包含动作链、指标链、责任链三条时间线。

值守编排建议采用 follow-the-sun 模式下的标准交接包：当前前缀状态、活跃冷却计时、待确认动作、已触发但未完成的回退任务、以及与运营商沟通编号。交接包不是形式文档，而是动作连续性的核心资产。若交接缺失，自动化与人工路径将出现状态不一致，进而增加误动作概率和恢复时间。

为了避免职责边界被值班压力侵蚀，建议在季度层面建立“RACI 健康检查”：检查是否存在长期无人负责的告警类别、是否有跨团队争议长期悬而未决、以及是否出现“临时例外常态化”的治理漂移。该健康检查要与绩效目标绑定，促使组织持续修复流程缺口，而不是把问题推迟到下一次重大事故后再集中补课。这样可以显著降低跨团队协作中的隐性摩擦成本。

## 14. 风险模型与韧性控制
风险模型至少覆盖五类：起源伪造、子前缀劫持、采集器失真、容量塌陷、并发动作冲突。每类风险都应定义领先指标与滞后指标。例如领先指标可用“共识采集器数量下降速度”“容量预测波动率”，滞后指标可用“动作后请求失败率回落时间”“回退后重复触发率”。领先指标用于提前收紧权限，滞后指标用于评估治理有效性。

韧性控制强调“先保边界后提效率”。当证据可信度下降时，应自动降环并扩大人工确认范围；当证据恢复稳定时，再逐步恢复自动化等级。通过这种弹性策略，系统能够在不牺牲安全边界的前提下维持吞吐。对监管而言，这比单纯追求极速切换更有说服力，因为它展示了稳定、可解释、可审计的治理能力。

```mermaid
flowchart LR
    RiskInput[Route Signals and Business Impact] --> Model[Risk Classification]
    Model --> Lead[Leading Indicator Gates]
    Model --> Lag[Lagging Indicator Review]
    Lead --> Ring[Ring Permission Adjustment]
    Lag --> Threshold[Threshold Tuning]
    Threshold --> Ring
```

## 15. 运行拓扑与治理闭环
运行拓扑可分为四个环路：证据环路、策略环路、执行环路、复盘环路。证据环路负责采集和标准化；策略环路负责判定与授权；执行环路负责流量动作与回退；复盘环路负责阈值迭代与手册更新。四环路必须有明确定义的输入输出，否则看似完整的自动化体系会在跨团队交接时失真。

治理闭环建议设置周级和月级节奏。周级聚焦异常事件复盘与阈值微调；月级聚焦成本、可用性、审计结论对账。闭环不是汇报动作，而是控制系统长期稳定性的工程过程。只有持续执行闭环，Route A 的成本优势和可用性优势才能真正兑现。

在拓扑治理实践中，还应建立“策略漂移台账”：记录每次阈值调整的触发原因、预期收益、回退条件和观察窗口。台账的价值在于帮助团队区分短期补丁与长期改进，避免把一次偶发异常固化成永久策略。对于受监管系统，这类台账还能直接支撑审计问询，证明组织并非凭主观经验随意改动关键门禁，而是在结构化证据基础上逐步迭代。

## 16. 三年 TCO 与 ROI 量化
### 16.1 三年六列 USD TCO 明细
| Route | Edge & Observability Infra | RPKI/BMP Guard & Chaos Eng | 24x7 NetSRE & Peering Ops | Residual Hijack/Blackhole & SLA Risk | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $7.800M | $4.500M | $6.300M | $5.400M | **$24.000M (1.00x)** |
| Route B | $21.900M | $5.700M | $10.200M | $7.800M | **$45.600M (1.90x)** |
| Route C | $4.200M | $2.400M | $22.800M | $33.000M | **$62.400M (2.60x)** |
| Route D | $6.000M | $2.700M | $14.100M | $91.200M | **$114.000M (4.75x)** |

### 16.2 Route A 节省与规模拐点
相对 Route B，Route A 节省 **$21.600M / 47.4%**；相对 Route C，节省 **$38.400M / 61.5%**；相对 Route D，节省 **$90.000M / 78.9%**。规模拐点建议设置为：`>= 8` 个全球 `Anycast` 前缀或 `>= 20,000` RPS 受监管 API 入口流量。一旦规模越过拐点，统一治理域带来的时延压缩和风险约束收益会明显超过其平台投入。

## 17. Good fit vs Not for
✅ Good fit：全球分布入口、严格 SLA、强审计要求、具备 NetSRE 与 AppSRE 协同能力、愿意投入演练和规则工程。  
⛔ Not for：单区域低并发试验、缺少值守组织、无法维护策略门禁、对审计可追溯无明确要求、仍依赖临时脚本直接改路由。

在实践中，最容易误判的是“规模暂小所以不需要治理”。一旦业务上线国际市场，前缀数量、互联复杂度和监管压力会同步抬升。提前按 Route A 的最小控制集建设，通常比事后事故驱动式补齐更便宜，也更容易获得组织共识。

进一步看，Good fit 与 Not for 的区别并不只在技术栈，而在组织能否长期坚持“证据优先、边界优先、回退优先”的治理顺序。很多团队在平稳期能够遵守流程，但在高压期会倾向于跳过门禁直接执行动作，导致短期看似提速、长期却放大系统性风险。把治理顺序写入值班制度、审批链路和自动化平台之后，组织才能在不同负责人、不同时区、不同业务高峰下保持同样的风险姿态，这一点往往比单次性能优化更关键。

## 18. 五步落地与 Day-0 / Day-2 清单
**Day-0 / Day-2 生产执行清单：**
- Day-0: 盘点所有受监管 Anycast 前缀并建立业务责任映射。
- Day-0: 核验 `ROA` 与授权 ASN 清单并确认 `ROV` 默认策略。
- Day-0: 接入至少三路独立 `BMP` 采集器并做时序一致性检查。
- Day-0: 在 Observe 环启用容量护栏计算并记录基线分布。
- Day-0: 完成 NetSRE、AppSRE、Peering Desk 联合值守演练。
- Day-2: 启用 Controlled 环并限制每 `180 s` 最多排空两个 PoP。
- Day-2: 执行 `Azure Chaos Studio` 路由泄露演练并收集全链路证据。
- Day-2: 复核 `P95<=12s`、容量保留和误报抑制是否达标。
- Day-2: 更新 runbook、阈值与回退策略并记录变更审批链路。
- Day-2: 形成月度治理报告并提交财务与风险委员会联审。

补充治理提示：清单执行完成后，应在同一周内安排跨团队桌面推演，复核“证据是否完整、动作是否受限、回退是否可用、职责是否清晰”四项问题。这样做的目的是防止流程停留在文档层面，确保真正进入值班现场时每个角色都知道何时接管、如何接管以及何时退回自动化路径。
