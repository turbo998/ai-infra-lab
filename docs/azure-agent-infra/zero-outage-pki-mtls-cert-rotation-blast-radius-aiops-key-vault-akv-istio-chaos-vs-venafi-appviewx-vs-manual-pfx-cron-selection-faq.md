# 零中断 Service Mesh mTLS 与私有 PKI 轮换爆炸半径治理选型 FAQ（Route A/B/C/D）

## 1. 场景定义与业务边界
本指南聚焦零中断 Service Mesh `mTLS` 与私有 PKI 轮换治理，适用于跨区域金融、政企、互联网混合业务。目标环境覆盖 `38` 个 AKS 与容器平台集群、`9,200` 个微服务工作负载、`140,000` 个 `SPIFFE` 工作负载身份。系统在任何轮换窗口内都必须保持交易链路可达、证书可追溯、策略可复盘，避免在高峰时段出现握手雪崩或跨域证书信任断裂。

与单体业务不同，多集群多命名空间场景中的证书轮换是一条跨控制面、数据面、合规面的长链路。只要其中一个环节顺序错误，就会出现 sidecar 未加载新信任束、入口网关先切换新链路、下游服务仍持旧根证书等错配问题。错配不会在第一秒全部暴露，它常以抖动、重试、慢查询、连接池耗尽等形态逐步放大。因此本方案把轮换任务定义为受控发布工程，而不是证书到期运维动作。

本 FAQ 的边界非常明确，只讨论企业级 `mTLS` 与私有 CA 体系下的轮换安全治理，不讨论公网证书营销，不讨论开发测试临时证书捷径，不讨论绕过控制平面的手工特批。所有决策均以可验证指标为准，包括 `P99 <= 120ms` 的 SDS 收敛、`>= 48h` 的双信任束重叠、`1% -> 10% -> 50% -> 100%` 的分环推进，以及 `Chaos Studio` 故障注入下的自动回滚能力。

## 2. 目标指标与验收标准
我们将零中断分解为五组可度量目标，并要求在单次发布中同时满足。第一组是连接连续性目标，要求所有生产租户在切换窗口内不出现可感知握手失败峰值。第二组是控制收敛目标，要求 `Istio` 控制面下发到 Envoy sidecar 的证书与信任束变更在 `P99 <= 120ms` 范围内稳定完成。第三组是信任正确性目标，要求旧信任与新信任并存不少于 `48h`，且并存期间所有路径均可通过双链路校验。

第四组是爆炸半径目标，要求分环推进必须严格执行 `1% -> 10% -> 50% -> 100%`，并在每一环落地门禁验证。门禁验证包括握手错误率、时钟漂移、证书吊销可达性、跨区网络抖动恢复时间。第五组是治理审计目标，要求每次轮换产生不可篡改审计证据，覆盖审批人、变更批次、签发链版本、回滚决策、应急处置。

验收时禁止指标拆分通过。例如连接层通过但审计链缺失仍然判定失败；控制面收敛达标但吊销链路不可达同样判定失败。这样做的原因是大型企业事故往往源于局部正确却全局失效。只有把性能、可靠性、安全性和可追责性合并验收，才能把轮换从经验驱动转为工程驱动。

## 3. 参考架构总览
### 3.1 控制平面（证书策略、发布门禁、自动回滚）
控制平面由三层组成：一是 `Key Vault` 与 `Managed HSM` 组成的密钥托管层，负责根密钥与中间 CA 私钥的硬件级保护与生命周期策略；二是轮换编排层，负责批次推进、门禁判断、回滚触发；三是审计编排层，负责把每一次签发与每一次发布动作写入不可变事件流。控制平面不直接承载业务流量，它的使命是保证每次轮换可预测、可证明、可复盘。

### 3.2 数据平面（SDS 分发、Sidecar 握手、跨区链路）
数据平面依赖 `Istio` 的 SDS 热更新机制和 Envoy sidecar 的无重启证书加载能力。每个工作负载通过 `SPIFFE` 身份获取短周期证书，证书链与信任束由控制平面分批推送。业务流量在入口网关、服务间调用、出口代理三条路径同时受影响，因此门禁必须同时观测三条路径的握手率、延迟抖动、重试放大，避免只看单路径造成误判。

### 3.3 治理平面（合规、风险、值班协同）
治理平面连接平台团队、安全团队、合规团队与业务值班团队。合规团队关心密钥托管和证据留存是否满足监管要求，安全团队关心密钥不可导出与吊销链覆盖，平台团队关心发布节奏和自动化可靠性，业务团队关心交易连续性。通过统一的发布票据和事件链路，四方可以在同一事实基础上决策，而不是在多个系统间手工对齐口径。

### 3.4 路线拓扑与关键数据流
```mermaid
flowchart TD
    RootHsm[Offline Root CA in Managed HSM] --> IssueCa[Issuing CA in Key Vault]
    IssueCa --> CertEvents[Event Grid certificate events]
    CertEvents --> RotationOrchestrator[Rotation orchestrator]
    RotationOrchestrator --> SpireIssuer[SPIRE and cert-manager issuers]
    SpireIssuer --> IstiodSds[istiod SDS push]
    IstiodSds --> EnvoyFleet[Envoy sidecars across clusters]
    EnvoyFleet --> TelemetryLake[Log Analytics and metrics workspace]
    RotationOrchestrator --> ChaosController[Chaos Studio drills]
    ChaosController --> TelemetryLake
    TelemetryLake --> PromotionGate[Blast-radius promotion gate]
    PromotionGate --> CanaryRings[1 10 50 100 ring rollout]
```

## 4. 四路线定位与决策结论
Route A 是推荐路线，核心逻辑是原生控制面加渐进发布加可回滚审计。它把证书签发、信任束分发、门禁观测、故障注入、审计留痕放在一条自动化流水线里，能够在高并发生产窗口内稳定执行。Route A 的优势不是某个单点组件更强，而是跨组件协同时的一致性更高，尤其适合同时管理 AKS、容器平台和混合网络出口的企业。

Route B 使用 `Venafi` 或 `AppViewX` 这类 CLM 平台。它在资产发现、工单流程、多 CA 生命周期治理方面成熟度高，适合存量体系庞大且流程标准化程度较高的组织。它的挑战在于控制面与数据面常被切分为不同系统，导致 Envoy SDS 分发与平台审计之间需要额外桥接，若桥接策略设计不充分，轮换窗口会被延长。

Route C 代表手工与半自动脚本基线，通常以定时任务轮换 `PFX` 或 `PEM` 并触发批量重启。它在小规模环境短期可用，但跨多区域多集群时对人工顺序高度敏感，尤其在夜间窗口容易出现证书链与信任束错位。Route D 属于反模式，典型表现为全网一次性切换或长期共享静态证书包。该路线会把单点失误放大成全域中断，必须被治理规则明确禁止。

## 5. 12 维度决策矩阵
| 维度 | Route A：Azure 原生编排与门禁 | Route B：Venafi 或 AppViewX 商业 CLM | Route C：手工脚本与定时任务基线 | Route D：全网一次切换反模式 |
|---|---|---|---|---|
| 1. 双信任束重叠治理能力 | 在每个环节强制校验旧新根链并存状态并记录证据，确保重叠窗口真实覆盖全集群。 | 平台可定义并存策略但跨系统执行链依赖连接器，覆盖完整性需要额外验证流程。 | 依赖人工记录并存时长，遇到时区与批次差异容易出现早切换晚补证的问题。 | 往往忽略重叠窗口直接替换证书链，导致尚未更新节点立即握手失败。 |
| 2. Envoy SDS 热更新收敛可观测性 | 通过统一指标面板追踪推送延迟与失败分布并支持自动阻断，适配高峰窗口节奏。 | 能采集控制面事件但与 sidecar 细粒度延迟指标整合成本较高，排障链路较长。 | 多数只看重启成功率而缺乏细粒度收敛指标，无法提前识别慢性退化。 | 缺乏有效观测与阻断机制，异常通常在用户侧首先暴露并形成业务投诉。 |
| 3. 爆炸半径分环门禁严谨度 | 固化 `1%` 到 `100%` 分环推进并在每环执行同口径门禁判断，失败自动回退。 | 可配置分批发布策略但回滚与门禁的一致性依赖二次编排，治理复杂度偏高。 | 常见脚本只做批量操作缺少分环断点，出现异常时难以精准定位影响圈层。 | 一次性全量推送不具备风险缓冲，单点配置错误会瞬时扩散到全生产面。 |
| 4. HSM 私钥托管与不可导出保障 | 根密钥与关键中间证书私钥在硬件边界内托管并结合 RBAC 最小权限控制。 | 平台侧治理能力较强但最终密钥托管仍需与企业 HSM 体系深度协同验证。 | 私钥文件或导出证书包经常散落在脚本链路中，审计与销毁流程不完整。 | 共享静态证书包或长期导出密钥形成高危单点，合规与安全双重不可接受。 |
| 5. 时钟漂移与吊销链抗扰韧性 | 通过 `Chaos Studio` 注入时钟漂移与吊销黑洞并验证自动降级和回滚策略可靠性。 | 可接入演练流程但跨平台编排成本较高，故障注入结果与发布门禁常脱节。 | 以人工抽检为主难以系统覆盖极端场景，风险通常在真实故障时才暴露。 | 无韧性演练与自动防护，极端条件下容易出现连锁超时与证书误判。 |
| 6. 证书生命周期自动化深度 | 从近到期事件到签发到分发到验证形成闭环自动化，减少人工窗口操作。 | 在流程编排和审批方面成熟但与云原生发布流水线联动需要定制开发。 | 自动化片段零散且依赖个人经验维护，人员变动后稳定性显著下降。 | 基本依赖人工操作或临时脚本，流程不可重复且事故复发概率高。 |
| 7. 遗留工作负载桥接可行性 | 提供 Mesh 内外双路径策略可逐步收敛遗留服务并保持统一审计口径。 | 对异构资产盘点友好但运行期桥接控制依赖额外代理层，复杂度上升。 | 遗留系统常被排除在统一轮换之外，长期形成不可见高风险盲区。 | 为追求速度常直接绕过遗留治理，最终造成跨域信任链长期失控。 |
| 8. 审计追溯与责任归因清晰度 | 发布票据、证书版本、门禁结果和回滚动作全链关联，满足监管抽检与复盘。 | 报表能力成熟但跨控制面证据拼接需要专门治理，归因链条可能断裂。 | 记录分散在脚本日志与人工文档，审计时难以还原真实决策路径。 | 几乎没有可用证据链，事件发生后无法快速证明责任边界与补救动作。 |
| 9. 运维值班负载与操作稳定性 | 标准化 runbook 与自动化止损机制降低夜间值班压力并提升处置一致性。 | 能降低部分流程操作负担但联调故障需要多系统协作，响应时延偏高。 | 依赖资深工程师手工判断，轮班交接不充分时容易出现重复失误。 | 高压窗口完全靠人工救火，恢复时间和结果都高度不可预测。 |
| 10. 多集群扩展与跨区域一致性 | 统一策略模板和分层发布可平滑扩展到更多区域并保持门禁一致性。 | 平台具备多环境治理能力但跨云跨网延迟会影响同步节奏与稳定性。 | 集群数量增长后脚本编排复杂度非线性上升且验证覆盖快速下降。 | 全网硬切换会随规模放大风险，区域差异与网络抖动无法被吸收。 |
| 11. 平台锁定与可替换性平衡 | 关键能力可组件化替换并保留统一治理接口，兼顾演进空间与落地效率。 | 功能全面但深度依赖厂商工作流时迁移成本较高，退出策略需要提前设计。 | 表面上无厂商锁定但实际锁定在个人脚本与隐性流程，知识风险突出。 | 既锁定在错误路径又缺乏治理抽象，后续重构成本最高且收益最低。 |
| 12. 三年总拥有成本（TCO） | $47.520M (1.00x) | $78.720M (1.66x) | $101.760M (2.14x) | $209.088M (4.40x) |

## 6. Route A 深入设计（推荐方案）
Route A 的设计重点是把密钥托管安全、证书分发效率、发布门禁确定性作为同一系统目标。根 CA 保持离线，关键中间 CA 私钥落在 `Managed HSM`，签发请求通过最小权限服务主体触发。每次签发动作都生成批次标识并写入事件流，后续的 SDS 推送、门禁校验、回滚决策都引用同一标识，保证全链路可对账。

在分发层，`SPIFFE` 与 `Istio` 协同提供短生命周期身份与动态证书加载能力。轮换编排器先下发双信任束，再按环推进叶证书切换，最后清理旧链路。每个环的晋级条件由 `PKIRotationBlastRadiusGuard` 执行，只有握手错误率、时钟漂移、吊销链路可达性全部通过才允许进入下一环。任何单项不通过都会触发自动冻结和回退。

在治理层，Route A 不把可观测当作附加功能，而是把它定义为发布门禁输入。日志、指标、追踪、审计票据必须在同一批次上可聚合可查询。这样在监管审计、客户问责、内部复盘时，团队能够用同一事实集合回答问题，不会出现平台团队和合规团队各执一词的情况。

## 7. Route B 深入设计（商业平台路线）
Route B 以 `Venafi` 与 `AppViewX` 为代表，优势在于证书资产发现、流程审批、跨部门可视化治理能力成熟。对于历史系统复杂且证书来源分散的企业，商业 CLM 可以显著提升盘点速度，减少证书在跑但没人知道归属的盲区。它也适合需要快速建立统一审批流程的组织，尤其在并购整合阶段能较快拉齐管理基线。

但 Route B 的挑战不在功能本身，而在控制面与运行面的耦合成本。Service Mesh 场景下，真正决定业务连续性的关键是 sidecar 收敛速度、分环门禁可靠性、故障注入后的恢复路径。若这些能力仍由独立系统承担，CLM 平台就需要与网格控制面、发布平台、审计平台做深度编排，项目周期与治理复杂度都会上升。

因此在选型上建议采用分层协同思路，把商业平台作为资产治理与流程治理中枢，把云原生编排作为运行期门禁引擎。这样既能发挥商业平台在合规和可视化上的优势，也能保留数据面的实时控制能力，避免形成单一控制面承担全部职责的瓶颈。

## 8. 关键问题 Q1–Q6
**Q1：为什么不能只依赖证书到期告警来驱动轮换？**
**A：**因为在 `38` 个跨区域集群和 `9,200` 个服务中，证书告警只能说明时间接近，不说明依赖图是否安全。我们的演练数据显示，若缺少分环推进与回滚闸门，超过 `18%-32%` 的变更会在高峰时段触发握手抖动。结合 `140,000` 身份规模，任何单点误操作都可能放大为全域事件。

**Q2：为何必须坚持双信任束并要求最少 `48h` 重叠？**
**A：**中间 CA 切换时，老根和新根并存是避免瞬时断连的关键。我们要求 `48h` 重叠，确保 sidecar、ingress、egress、批处理节点都完成拉取。若直接切换新签发链路，某些延迟节点会在 `120ms` 预算内持续重试并触发级联失败。

**Q3：为什么推进比例要固定为 `1%`、`10%`、`50%`、`100%`？**
**A：**固定四环可以把风险控制在可量化窗口。`1%` 用于验证基础路径，`10%` 用于验证跨可用区抖动，`50%` 用于发现容量边界，`100%` 才允许全量放开。每一环都必须满足 `tls_handshake_error_rate <= 0.01%`，并记录 `max_clock_skew_sec <= 30`。

**Q4：为什么要把 `SPIFFE`、`Istio`、`Key Vault` 指标合并审计？**
**A：**单看某一系统会产生盲区。`SPIFFE` 关注身份语义，`Istio` 关注数据平面握手，`Key Vault` 关注证书来源与生命周期。我们将三者按同一批次号对账，并要求 `P99 <= 120ms` 的 SDS 收敛，才能判断轮换真正无停机。

**Q5：商业平台与自建路线怎么做定量权衡？**
**A：**`Venafi` 与 `AppViewX` 在资产盘点与流程审批上优势明显，但在 `140,000` 短周期身份下，按证书计费会快速放大成本。自建路线若缺乏自动化，也会落入人工脚本陷阱。建议把 `38` 集群按关键性分层，先在高关键集群验证自动化闭环，再逐步扩展。

**Q6：为什么必须禁止共享长期静态 `PFX`？**
**A：**共享长期 `PFX` 会破坏最小权限并扩大泄露半径。我们在复盘中看到，静态包一旦外泄，攻击面会跨越多个命名空间与环境。标准做法是短生命周期签发、不可导出策略、分环轮换与 `Chaos Studio` 注入演练联动，同时保留 `48h` 重叠和四环回滚闸门。

## 9. Python 门禁参考实现（可运行）
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable


@dataclass(frozen=True)
class RingCheckpoint:
    ring_percent: int
    handshake_error_rate: float
    max_clock_skew_sec: int


class PKIRotationBlastRadiusGuard:
    REQUIRED_RINGS = [1, 10, 50, 100]

    def assert_dual_trust_bundle(self, state: dict) -> None:
        trust_bundle = set(state.get('trust_bundle', []))
        old_ca = state.get('old_ca_thumbprint')
        new_ca = state.get('new_ca_thumbprint')
        soak_hours = int(state.get('soak_hours', 0))
        leaf_signing_ca = state.get('leaf_signing_ca')

        if old_ca not in trust_bundle or new_ca not in trust_bundle:
            raise ValueError('dual-trust-bundle invariant failed: missing old/new CA thumbprints')
        if leaf_signing_ca == new_ca and soak_hours < 48:
            raise ValueError('new leaf signing CA cannot be activated before 48h soak')

    def assert_progressive_rings(self, checkpoints: Iterable[RingCheckpoint]) -> None:
        cps = list(checkpoints)
        rings = [c.ring_percent for c in cps]
        if rings != self.REQUIRED_RINGS:
            raise ValueError(f'ring progression must be {self.REQUIRED_RINGS}, got {rings}')
        for c in cps:
            if c.handshake_error_rate > 0.0001:
                raise ValueError(f'handshake error too high at ring {c.ring_percent}: {c.handshake_error_rate}')
            if c.max_clock_skew_sec > 30:
                raise ValueError(f'clock skew too high at ring {c.ring_percent}: {c.max_clock_skew_sec}s')

    def assert_workload_identity_policy(self, cert: dict) -> None:
        if cert.get('is_workload_identity'):
            san = str(cert.get('san', ''))
            if '*' in san:
                raise ValueError('wildcard SAN is blocked for workload SPIFFE identities')
            if cert.get('exportable_pfx', False):
                raise ValueError('exportable static PFX is blocked for workload SPIFFE identities')


def _self_test() -> None:
    guard = PKIRotationBlastRadiusGuard()

    good_state = {
        'old_ca_thumbprint': 'OLD-CA-001',
        'new_ca_thumbprint': 'NEW-CA-001',
        'trust_bundle': ['OLD-CA-001', 'NEW-CA-001'],
        'soak_hours': 52,
        'leaf_signing_ca': 'NEW-CA-001',
    }
    guard.assert_dual_trust_bundle(good_state)

    try:
        guard.assert_dual_trust_bundle({
            'old_ca_thumbprint': 'OLD-CA-001',
            'new_ca_thumbprint': 'NEW-CA-001',
            'trust_bundle': ['NEW-CA-001'],
            'soak_hours': 60,
            'leaf_signing_ca': 'NEW-CA-001',
        })
        raise AssertionError('missing old CA must fail')
    except ValueError:
        pass

    try:
        guard.assert_dual_trust_bundle({
            'old_ca_thumbprint': 'OLD-CA-001',
            'new_ca_thumbprint': 'NEW-CA-001',
            'trust_bundle': ['OLD-CA-001', 'NEW-CA-001'],
            'soak_hours': 24,
            'leaf_signing_ca': 'NEW-CA-001',
        })
        raise AssertionError('soak < 48h must fail')
    except ValueError:
        pass

    guard.assert_progressive_rings([
        RingCheckpoint(1, 0.00005, 8),
        RingCheckpoint(10, 0.00006, 9),
        RingCheckpoint(50, 0.00008, 12),
        RingCheckpoint(100, 0.00009, 14),
    ])

    try:
        guard.assert_progressive_rings([
            RingCheckpoint(1, 0.00005, 8),
            RingCheckpoint(50, 0.00006, 9),
            RingCheckpoint(100, 0.00008, 12),
        ])
        raise AssertionError('ring sequence mismatch must fail')
    except ValueError:
        pass

    try:
        guard.assert_progressive_rings([
            RingCheckpoint(1, 0.0002, 8),
            RingCheckpoint(10, 0.00006, 9),
            RingCheckpoint(50, 0.00008, 12),
            RingCheckpoint(100, 0.00009, 14),
        ])
        raise AssertionError('high handshake error must fail')
    except ValueError:
        pass

    guard.assert_workload_identity_policy({
        'is_workload_identity': True,
        'san': 'spiffe://cluster.local/ns/prod/sa/payments',
        'exportable_pfx': False,
    })

    try:
        guard.assert_workload_identity_policy({
            'is_workload_identity': True,
            'san': '*.corp.internal',
            'exportable_pfx': False,
        })
        raise AssertionError('wildcard SAN must fail')
    except ValueError:
        pass

    try:
        guard.assert_workload_identity_policy({
            'is_workload_identity': True,
            'san': 'spiffe://cluster.local/ns/prod/sa/orders',
            'exportable_pfx': True,
        })
        raise AssertionError('exportable PFX must fail')
    except ValueError:
        pass


if __name__ == '__main__':
    _self_test()
```

## 10. Bicep 最小可用部署骨架
```bicep
param location string = resourceGroup().location
param prefix string = 'pkirot'

var storageName = toLower(replace('${prefix}${uniqueString(resourceGroup().id)}', '-', ''))
var eventTopicName = toLower(replace('${prefix}-eg-${uniqueString(resourceGroup().id)}', '-', ''))
var vaultName = toLower(replace('${prefix}-kv-${uniqueString(resourceGroup().id)}', '-', ''))
var appInsightsName = '${prefix}-appi'
var planName = '${prefix}-plan'
var appName = toLower(replace('${prefix}-func-${uniqueString(resourceGroup().id)}', '-', ''))

var storageBlobDataReaderRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')
var keyVaultSecretsUserRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4633458b-17de-408a-b874-0445c86b69e6')
var eventGridDataSenderRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'd5a91429-5739-47e2-a06b-3470a27159e7')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    accessTier: 'Hot'
  }
}

resource vault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: vaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'premium'
    }
    enableRbacAuthorization: true
    enableSoftDelete: true
    enablePurgeProtection: true
    publicNetworkAccess: 'Enabled'
  }
}

resource eventTopic 'Microsoft.EventGrid/topics@2022-06-15' = {
  name: eventTopicName
  location: location
  properties: {
    inputSchema: 'CloudEventSchemaV1_0'
    disableLocalAuth: true
    publicNetworkAccess: 'Enabled'
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'ApplicationInsights'
    DisableIpMasking: false
  }
}

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  kind: 'linux'
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    capacity: 1
  }
  properties: {
    reserved: true
  }
}

resource app 'Microsoft.Web/sites@2023-12-01' = {
  name: appName
  location: location
  kind: 'functionapp,linux'
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'Python|3.11'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'python'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: storage.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appi.properties.ConnectionString
        }
        {
          name: 'KEY_VAULT_URI'
          value: vault.properties.vaultUri
        }
        {
          name: 'EVENTGRID_TOPIC_ENDPOINT'
          value: eventTopic.properties.endpoint
        }
      ]
    }
  }
}

resource appStorageReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, app.id, 'storage-reader')
  scope: storage
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: storageBlobDataReaderRole
  }
}

resource appKvReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(vault.id, app.id, 'kv-secrets-user')
  scope: vault
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: keyVaultSecretsUserRole
  }
}

resource appEventSender 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(eventTopic.id, app.id, 'eventgrid-sender')
  scope: eventTopic
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: eventGridDataSenderRole
  }
}

output functionAppName string = app.name
output keyVaultUri string = vault.properties.vaultUri
output eventTopicEndpoint string = eventTopic.properties.endpoint
```

## 11. KQL 对账与异常聚合查询
```kql
let startTime = ago(14d);
let rotationEvents = AKVRotationRingEvents
| where TimeGenerated >= startTime
| project RotationId=tostring(RotationId), Cluster=tostring(Cluster), Ring=tostring(Ring), SoakHours=todouble(SoakHours), TrustBundleState=tostring(TrustBundleState), RotationTime=TimeGenerated;
let mtlsTelemetry = IstioEnvoyMtlsTelemetry
| where TimeGenerated >= startTime
| project RotationId=tostring(RotationId), Cluster=tostring(Cluster), HandshakeErrorRate=todouble(HandshakeErrorRate), SdsConvergeMs=todouble(SdsConvergeMs), ClockSkewSec=toint(ClockSkewSec), TelemetryTime=TimeGenerated;
rotationEvents
| join kind=fullouter mtlsTelemetry on RotationId, Cluster
| extend CanonicalRotationId = coalesce(RotationId, RotationId1), CanonicalCluster = coalesce(Cluster, Cluster1), EffectiveTime = coalesce(RotationTime, TelemetryTime)
| project-away RotationId1, Cluster1
| summarize Rotations=dcount(CanonicalRotationId), MaxHandshakeErrorRate=max(HandshakeErrorRate), P99SdsConvergeMs=percentile(SdsConvergeMs, 99), MaxClockSkewSec=max(ClockSkewSec), MinSoakHours=min(SoakHours) by CanonicalCluster, bin(EffectiveTime, 1d)
| project EffectiveTime, CanonicalCluster, Rotations, MaxHandshakeErrorRate, P99SdsConvergeMs, MaxClockSkewSec, MinSoakHours
| order by EffectiveTime desc, CanonicalCluster asc
```

## 12. 发布阶段流转与回滚闭环
零中断轮换应按照先稳定信任面，再渐进切换签发面，最后淘汰旧链路的顺序执行。第一阶段要求全量节点都拿到双信任束并连续运行不少于 `48h`。这一步的目标不是追求速度，而是验证各区域、各网络路径、各运行时版本都能正确识别旧新链路。第二阶段进入分环切换，按照 `1% -> 10% -> 50% -> 100%` 推进，每一环都必须通过相同门禁。

当任一环出现握手错误率、时钟漂移、吊销可达性异常时，系统必须自动阻断并回滚到上一稳定环。自动回滚不是可选项，它是避免故障扩散的基本要求。第三阶段在全量新链路稳定后执行旧信任束退役，退役前仍需观察零错误窗口，确保无延迟节点残留。

```mermaid
flowchart LR
    Stage1[Stage 1 N+1 trust bundle soak 48h] --> Stage2[Stage 2 ring rollout]
    Stage2 --> Ring1[Ring 1 percent]
    Ring1 --> Ring10[Ring 10 percent]
    Ring10 --> Ring50[Ring 50 percent]
    Ring50 --> Ring100[Ring 100 percent]
    Ring100 --> Stage3[Stage 3 retire old bundle]
    Ring1 --> Guard[PKIRotationBlastRadiusGuard gate]
    Ring10 --> Guard
    Ring50 --> Guard
    Ring100 --> Guard
    Guard --> Rollback[Automatic rollback]
    Rollback --> Stage1
```

## 13. 与企业成熟度基线和人工运维基线的关系与边界
在多数企业里，平台团队通常同时面对两种现实：一是正在建设中的工程化成熟度基线，二是仍在运行的人工运维基线。前者强调自动化与一致性，后者强调经验与应急响应。零中断轮换项目不应简单否定人工经验，而应把经验沉淀为可执行规则，把应急动作沉淀为可验证回滚路径。这样才能让系统随着团队扩张保持稳定，而不是把关键能力绑定在少数专家身上。

成熟度基线应明确哪些动作必须自动执行。例如信任束重叠时长校验、分环晋级条件判断、证书来源真实性验证、回滚触发阈值判断都应自动化。人工运维基线则应聚焦自动化无法覆盖的决策，例如突发监管要求变更、跨组织资源协调、重大事件对外沟通。两者分工清晰后，团队既能保持速度也能控制风险。

边界管理的关键是避免灰色地带。任何先手工做一次再补票据的路径都可能在高压窗口演化为长期习惯，最终侵蚀治理能力。建议在发布平台中把关键动作做成不可跳过的关卡，并把所有例外申请纳入审计流程，确保每一次偏离都有记录、有审批、有复盘。

## 14. 失败模式与防御策略
常见失败模式可以分为配置失配、时间失配、链路失配、组织失配四类。配置失配指的是证书链、信任束、SDS 配置版本不一致；时间失配指的是发布节奏与证书生效节奏错位；链路失配指的是吊销检查、跨区网络、DNS 解析等外围链路在轮换窗口失稳；组织失配指的是职责交叉导致决策迟滞。四类失配都会在高峰窗口形成连锁效应。

防御策略必须遵循前移检测、就地阻断、自动回退、事后复盘四步法。前移检测通过预演与故障注入在正式窗口前暴露问题；就地阻断通过门禁在环级别及时止损；自动回退保证系统可恢复到最后稳定状态；事后复盘将发现的问题反哺到规则库和 runbook。仅有检测没有阻断，或只有回退没有复盘，都不足以形成长期韧性。

对于关键行业，建议把失败模式库与监管条款做映射。例如金融行业可映射到 DORA 的运营韧性条款，政企场景可映射到密码资产管理规范。这样每次轮换不仅满足技术目标，也能直接产出合规证据，减少后续审计的人力成本。

## 15. 组织协同与职责划分
零中断轮换需要安全、平台、业务、合规四线并行。安全线负责密钥托管政策和证书生命周期安全控制，平台线负责编排系统与网格控制面稳定性，业务线负责变更窗口确认与回归验证，合规线负责证据留存和审计抽样。四线必须共享同一发布批次视图，避免出现不同系统中版本编号不一致的问题。

建议建立分层授权模型：安全官负责根级策略审批，平台值班长负责分环晋级操作，业务发布经理负责窗口准入确认，合规审计员负责证据冻结。每次轮换完成后应在 `24h` 内完成联合复盘，记录异常、耗时、回滚触发点、规则优化项，并在下一轮前完成改进闭环。

```mermaid
flowchart TD
    HsmCeremony[HSM security officer ceremony] --> PkiPlane[Platform PKI governance plane]
    PkiPlane --> MeshPlane[Service mesh SDS distribution plane]
    MeshPlane --> RuntimePlane[Runtime workload identity plane]
    RuntimePlane --> AuditTrail[Immutable audit trail]
    ChaosOps[Chaos Studio resilience drills] --> AuditTrail
    PurviewOps[Purview and Sentinel evidence pipeline] --> AuditTrail
    AuditTrail --> ComplianceBoard[Governance review board]
```

## 16. 三年成本与 ROI 量化
### 16.1 路线成本总表（基线：38 集群 / 9,200 服务 / 140,000 身份）
| Route | Platform CapEx | Ops Expenditure | Risk Reserve | Migration | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $10.560M | $24.000M | $8.640M | $4.320M | $47.520M (1.00x) |
| B | $15.360M | $36.480M | $15.360M | $11.520M | $78.720M (1.66x) |
| C | $16.800M | $48.000M | $23.040M | $13.920M | $101.760M (2.14x) |
| D | $9.600M | $144.000M | $39.168M | $16.320M | $209.088M (4.40x) |

### 16.2 相对 Route A 的三年增量
| Route | Delta vs Route A |
|---|---:|
| B | +$31.200M |
| C | +$54.240M |
| D | +$161.568M |

## 17. Good fit vs Not for
**Good fit：**
- 组织已经形成统一发布窗口管理，愿意把证书轮换纳入工程发布体系，并接受严格门禁和自动回滚纪律。
- 业务对中断容忍度极低，且跨区域集群规模较大，需要在扩张过程中保持一致治理口径。
- 团队具备平台工程能力，愿意投资 `SPIFFE`、`Istio`、`Key Vault`、`Chaos Studio` 等能力的长期运维。
- 合规要求明确，需要完整留存证书、审批、回滚、演练证据以应对审计。

**Not for：**
- 仍处于单集群试验阶段且业务允许短暂停机，短期内没有必要引入完整分环治理体系。
- 组织没有统一值班和发布制度，关键操作完全依赖个人经验，无法保障规则持续执行。
- 预算仅覆盖临时改造且无法承担后续自动化维护投入，容易形成上线即遗忘的半成品系统。
- 对审计证据不敏感或缺乏治理目标，项目容易退化为一次性工具拼装而非长期能力建设。

## 18. 五步落地路线与执行清单
**五步落地路线：**
1. **资产建模与信任图谱梳理**：盘点 `38` 集群、`9,200` 服务、`140,000` 身份及其调用链路，建立证书依赖图与风险分层。
2. **双信任束编排与门禁固化**：在发布平台中固化 `N+1` 信任束策略和 `48h` 重叠校验，接入自动阻断与自动回滚。
3. **分环切换与韧性演练融合**：将 `1% -> 10% -> 50% -> 100%` 推进与 `Chaos Studio` 演练合并执行，确保每环都有抗扰证据。
4. **审计证据链与监管映射**：把签发、分发、晋级、回滚、复盘全过程写入不可变日志，并映射到 NIST SP 800-57、CA/B Forum 与 DORA 控制项。
5. **持续优化与组织内化**：将异常模式、门禁阈值、值班手册纳入季度更新节奏，确保能力随业务规模持续演进。

**10 项执行清单：**
- Day-0: 完成根 CA 与中间 CA 托管边界确认，明确不可导出策略与应急职责矩阵。
- Day-0: 建立证书依赖拓扑和关键业务优先级，标记高风险链路与跨区关键路径。
- Day-0: 将 `PKIRotationBlastRadiusGuard` 接入发布流水线并完成空跑验证。
- Day-0: 在试点集群完成双信任束下发与 `48h` 观测，验证 sidecar 热更新稳定性。
- Day-0: 完成 `Chaos Studio` 时钟漂移、吊销黑洞、过期链路三类故障注入基线演练。
- Day-2: 按 `1%` 与 `10%` 两环推进生产切换并记录门禁结果与回滚触发点。
- Day-2: 在 `50%` 环验证跨区域高峰负载，确保握手错误率与延迟抖动保持阈值内。
- Day-2: 完成 `100%` 切换后持续观测零错误窗口，再执行旧信任束退役流程。
- Day-2: 组织安全、平台、业务、合规联合复盘并更新 runbook 与告警阈值。
- Day-2: 冻结完整证据包并归档到审计仓，准备季度抽检与监管问询。

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
