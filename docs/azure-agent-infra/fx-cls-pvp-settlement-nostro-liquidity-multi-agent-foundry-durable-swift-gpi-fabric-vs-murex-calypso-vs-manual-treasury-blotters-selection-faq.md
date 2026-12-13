# 全球银行外汇 `CLS` / `PvP` 结算与 `Nostro` 流动性多智能体编排选型 FAQ（Route A/B/C/D）

## 1. 场景定义与业务边界
本指南聚焦全球一级银行外汇资金与结算平台在高压时窗内的生产选型问题。目标场景覆盖 `18` 个 `CLS` 可结算币种与 `14` 个非 `CLS` 新兴市场币种，日内毛额约 `$142B`，经净额压缩后形成约 `$4.1B` 的多边净融资需求，净额效率达到 `97.1%`。系统需要在 `07:00–12:00 CET` 的小时级入金窗口持续执行调度，并满足 `10:00 CET` 亚太硬截止要求。

业务层的关键约束不是单一支付成功率，而是结算安全边界、时窗纪律、日内头寸稳定性与审批可追溯性的组合约束。平台必须在实时 `SWIFT gpi` 回执流中追踪 `pacs.009` 与 `camt.054` 的现金阶梯变化，并将 `BCBS 248` 日内流动性监控规则落到可执行门禁。

因此，本文的核心问题是：如何在不放弃四眼审批与对账可审计性的前提下，把多智能体的预测、建议、编排能力嵌入到 `CLS` / `PvP` 结算链路中，并把 Herstatt 风险与日内透支风险控制在可证明边界内。

## 2. 成功判据与门禁体系
成功判据由五组硬门禁组成。第一组是结算路由门禁：`CLS` 可结算货币对必须走 `PvP` 主路径，禁止智能体直接发起双边 `pacs.009` 放款。第二组是流动性门禁：每次放行前都要完成 `Nostro` 余额与日内透支底线检查，确保 `BCBS 248` 约束下的可持续履约能力。

第三组是截止时间门禁：距离 `CET` 截止时间必须保留最小安全余量，防止临界时刻出现补救空间不足。第四组是消息完整性门禁：`UETR` 必须满足 RFC 4122 UUIDv4 规则并且通过幂等去重，避免重复放行与错配回执。第五组是职责分离门禁：超阈值金额强制四眼分离，`dealer_id` 与 `approver_id` 不可同人。

所有门禁采用 fail-closed 策略。只要任一校验失败，交易立刻停在气闸层并触发人工升级，不允许“先放行后补证”。该策略牺牲了局部速度上限，但换来全局风险可控与监管可解释性。

## 3. 分层解耦参考架构
### 3.1 数据接入与现金阶梯观测层
接入层负责统一吸收 `SWIFT gpi` 回执、核心账务流水、代理行报文和区域运营指令，并在统一事件语义下生成可追踪的 `SettlementDate/Currency/Uetr` 主键。`Microsoft Fabric Real-Time Intelligence` 在此层承担流式观测与汇总责任，为后续预测与放行决策提供同一事实底座。

为降低跨区域理解偏差，该层采用“全局字段必选 + 区域扩展字段受控注册”的模式。全局字段保障总部风险口径一致，扩展字段用于本地市场补充监管或节假日特例，避免各区域在截止窗口临时拼接字段造成调度偏差。

### 3.2 决策建议与编排控制层
`Microsoft Foundry` 多智能体在本层只承担“读与建议”职责，包括 `Nostro` 曲线预测、in/out swap 方案建议、异常批次优先级排序。它们不能直接放款，所有执行动作必须经 `Azure Durable Functions` 的确定性 saga 编排，保证每一步可重放、可补偿、可追责。

编排层将截止时间、安全余量、审批状态与回执一致性绑定到同一状态机。这样可以避免“模型建议正确但执行序列失控”的典型断层问题，使算法能力与流程纪律在同一个控制面收敛。

### 3.3 结算执行与审批气闸层
执行层通过 `Azure Service Bus` 会话有序队列承载结算指令，确保同一结算上下文的事件顺序可控，并利用重复检测机制抑制重复放行。四眼审批网关在此层强制执行职责分离与阈值管控，任何超限单据都必须具备可验证的双签证据。

气闸层同时维护 Herstatt 曝险与对手方限额约束。即使在紧急放行场景，若曝险超过限额也不得越界执行，避免将时效压力转化为不可承受的尾部信用风险。

### 3.4 端到端拓扑
```mermaid
flowchart TD
    Ingest[SWIFT gpi and core ledger ingestion] --> FabricRTI[Fabric real-time cash ladder]
    FabricRTI --> FoundryAgents[Foundry treasury multi-agent proposals]
    FoundryAgents --> DurableSaga[Durable Functions CLS pay-in saga]
    DurableSaga --> Airlock[ClsPvpNostroAirlockGuard]
    Airlock --> ServiceBusRail[Service Bus session settlement rail]
    ServiceBusRail --> Approval[Four-eyes approval gate]
    Approval --> Release[CLS PvP release orchestration]
    Release --> Audit[Intraday audit and BCBS 248 evidence]
```

## 4. 四路线定位与推荐
Route A 为推荐路径：`Foundry` 多智能体建议层 + `Durable Functions` 确定性编排 + `Fabric` 实时现金阶梯 + `Service Bus` 会话有序结算轨道。该路线把“预测能力”与“执行纪律”明确拆分，兼顾效率与风险边界。

Route B 为传统闭栈方案，代表产品是 `Murex` 与 `Calypso`。其优势在于成熟功能全集和行业认知度，但在跨区域快速策略迭代、平台可编程性和边际成本控制上常面临约束。

Route C 为人工台账与静态缓冲路线，依赖区域资金团队手工追踪。短期看上手快，长期会在一致性、时窗响应和人力负载上快速恶化。Route D 属于明确反模式，即无气闸的自治双边放款链路，会把可控业务波动放大成不可控风险暴露。

## 5. 十二维度权衡矩阵
| 维度 | Route A：Foundry + Durable + Fabric + Service Bus（推荐） | Route B：Murex / Calypso 闭栈套件 | Route C：人工资金台账与静态缓冲 | Route D：无围栏自治双边放款反模式 |
|---|---|---|---|---|
| 1. 结算安全边界 | `CLS` / `PvP` 路由和限额门禁可执行且可复盘 | 平台能力完整但定制门禁变更节奏偏重 | 人工遵循为主，边界执行受班次与经验影响 | 边界可绕过，违规路径难以及时阻断 |
| 2. 截止窗口纪律 | 截止余量、队列顺序、补偿动作在统一状态机内收敛 | 可实现但跨模块协同成本较高 | 依赖人工追单，窗口尾段抖动明显 | 窗口失控时易触发连锁错放 |
| 3. 日内流动性稳定 | `Nostro` 与透支底线校验自动化执行 | 可观测能力较强但扩展成本高 | 需要预留大额冗余缓冲，占资明显 | 波动放大导致资金占用与罚金激增 |
| 4. 回执一致性 | `UETR` 幂等去重和会话有序天然绑定 | 有能力支持但接口治理复杂 | 手工对账滞后，错配修复耗时 | 重复发送与重复执行风险高 |
| 5. 职责分离 | 超阈值四眼分离强制执行且证据完整 | 可配置但流程改造周期较长 | 人工分工易受高峰压力侵蚀 | 单人可触发高额放款，审计薄弱 |
| 6. 监控可解释性 | 交易级证据链统一，风险归因清晰 | 报表成熟但跨模块钻取成本较高 | 证据碎片化，跨区域复盘困难 | 事后解释缺口大，难满足审计要求 |
| 7. 跨区域复制效率 | 统一字段和策略模板可快速复制到新区域 | 复制受供应商排期与模板边界限制 | 复制依赖本地经验，质量波动大 | 复制的是风险积累而非能力沉淀 |
| 8. 峰值吞吐韧性 | 会话队列 + saga 补偿可控扩展 | 高吞吐可行但成本斜率较陡 | 人工处理在峰值时迅速拥塞 | 峰值阶段故障与错放概率同时上升 |
| 9. 运维复杂度 | 控制面集中，规则与执行路径一致 | 功能全面但运维体系偏重 | 表格与邮件链路隐性复杂度高 | 表面简单，真实修复复杂度极高 |
| 10. 锁定与可演进性 | 组件边界清晰，替换路径明确 | 供应商耦合度高，迁移摩擦大 | 人员流程锁定，技术沉淀薄弱 | 演进路径不稳定且风险外溢 |
| 11. 专家产能利用 | 让资深资金人员聚焦例外与策略优化 | 专家常被流程维护占用 | 大量时间消耗在重复核对 | 专家时间被事故处置持续吞噬 |
| 12. 三年总成本与主因 | $34.200M (1.00x)，成本主因是云平台与治理工程投入换取稳定风控 | $64.800M (1.89x)，成本主因是套件许可、集成与改造排期 | $86.400M (2.53x)，成本主因是人工台账、高冗余缓冲与超时返工 | $156.000M (4.56x)，成本主因是风险事件、罚金、失败重做与资本占用 |

## 6. Route A 深度拆解
Route A 的首要设计原则是“建议层与执行层分离”。多智能体可以提供预测、排序和方案，不直接触发支付放行。执行路径完全由确定性编排与门禁控制，确保任何高风险动作都能回放与审计。

第二个关键点是把 `Nostro` 监控从日报思维升级为分钟级事件思维。资金团队关注的不再只是静态余额快照，而是窗口内每次变动对后续放行能力的连锁影响。统一现金阶梯视图让跨区域协同从“口头同步”转为“事实同步”。

第三个关键点是让紧急流程也受到同一规则约束。紧急不意味着无条件放行，紧急意味着在可验证双签、曝险限额和截止余量三重条件下进行受控执行。

## 7. Route B/C/D 对比洞察
Route B 适合强调单体功能完整性的组织，但在跨区域快速迭代和成本弹性方面容易出现摩擦。尤其当业务需要频繁调整限额口径、窗口策略和异常分流规则时，闭栈改造周期可能压缩试错空间。

Route C 的主要问题不是“完全不可用”，而是随着规模提升，人工稳定性与一致性下降。当 `CLS` 时窗、跨币种链路和区域节假日冲突叠加时，人工台账模式常常需要通过更高缓冲和更高人力来兜底，结果是成本与风险同步上升。

Route D 的问题是结构性失控。它把智能体的速度优势用于绕过安全围栏，在短期局部指标上看似提速，长期却会在风险事件、审计缺口和资本占用上付出成倍代价。

## 8. 关键问题 Q1–Q6
**Q1：为什么必须把 `18` 个 `CLS` 币种与 `14` 个非 `CLS` 币种放在统一编排底座，而不是由区域系统各自处理？**  
**A：** 统一底座并不意味着抹平地区差异，而是保证核心规则一致。对于全球资金运营，截止窗口、净额计算、回执去重、四眼审批这四类规则若分散在区域系统中，跨区交接时会出现口径漂移，导致同一交易在不同系统得到冲突结论。统一底座允许总部定义核心门禁，各区域在受控扩展字段上表达本地特例，既保留灵活性又避免边界失真。

**Q2：`$142B` 毛额压缩到 `$4.1B` 净融资、`97.1%` 净额效率，对平台设计意味着什么？**  
**A：** 这意味着平台必须优先保障净额过程稳定，而不是追求单笔最快放行。净额效率本质上是系统级收益，任何重复放款、错序处理、回执错配都会侵蚀净额结果并放大资金占用。Route A 通过会话有序队列和幂等去重把“单笔正确”转化为“批次正确”，从而把净额效率稳定在可预测区间。

**Q3：为什么 `07:00–12:00 CET` 窗口里，`10:00 CET` 亚太硬截止需要单独做安全余量门禁？**  
**A：** 截止时间不是单一时刻，而是多区域联动的约束链。若系统在接近截止时仍按常规节奏放行，一旦出现网络抖动、回执延迟或人工复核，补救时间会瞬间消失。设置最小安全余量可以在窗口尾段主动降速和聚焦高优先级批次，避免把轻微延迟演变为系统性违约风险。

**Q4：`BCBS 248` 的日内流动性要求，如何在工程上落成可执行控制，而不是停留在报表层？**  
**A：** 工程落地的关键是把“监管指标”转成“交易前检查”。Route A 在每次放行前计算 `Nostro` 可用余额、预测流入流出和透支底线，任何低于底线的指令直接阻断并触发升级。这种前置控制比事后报表更有效，因为它在风险发生前就把不可接受路径关掉。

**Q5：为什么强调 `P95 <= 240 ms` 预放行校验，而不是只关注日终成功率？**  
**A：** 日终成功率无法解释窗口内拥塞。资金调度是链式过程，预放行校验若抖动过大，会把延迟放大到后续审批、回执、补偿步骤，最终侵蚀截止窗口。`P95 <= 240 ms` 保证的是可持续吞吐与可预测节奏，它直接决定系统在高峰时段是否还能保持稳定控制。

**Q6：Route A 相比 Route B/C/D 的商业价值如何量化，何时进入明确收益区间？**  
**A：** 三年总成本显示 Route A 为 `$34.200M`，Route B 为 `$64.800M`，Route C 为 `$86.400M`，Route D 为 `$156.000M`。对应节省分别为 `$30.600M`、`$52.200M`、`$121.800M`。从运营规模看，当日毛额达到 `>= $18B/day` 或 `CLS` 结算币种达到 `>= 6` 时，统一编排与门禁自动化通常会先于闭栈与人工路线进入净收益区间，并持续扩大优势。

## 9. Python 气闸守卫参考实现
```python
from __future__ import annotations

from dataclasses import dataclass
import re
from typing import Set


@dataclass(frozen=True)
class SettlementInstruction:
    settlement_date: str
    base_currency: str
    quote_currency: str
    amount_usd: float
    settlement_channel: str
    emergency_rescind: bool
    rescind_signer_a: str
    rescind_signer_b: str
    herstatt_exposure_usd: float
    counterparty_limit_usd: float
    nostro_opening_usd: float
    projected_inflow_usd: float
    projected_outflow_usd: float
    daylight_overdraft_floor_usd: float
    minutes_to_cet_cutoff: int
    uetr: str
    idempotency_key: str
    dealer_id: str
    approver_id: str


class ClsPvpNostroAirlockGuard:
    CLS_CURRENCIES: Set[str] = {
        "USD", "EUR", "GBP", "JPY", "CHF", "CAD", "AUD", "NZD", "SEK",
        "NOK", "DKK", "SGD", "HKD", "KRW", "ILS", "MXN", "ZAR", "HUF"
    }

    UETR_V4_RE = re.compile(
        r"^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$",
        re.IGNORECASE,
    )

    def __init__(self) -> None:
        self._seen_idempotency: set[str] = set()

    def _is_cls_eligible_pair(self, ins: SettlementInstruction) -> bool:
        return ins.base_currency in self.CLS_CURRENCIES and ins.quote_currency in self.CLS_CURRENCIES

    def _assert_cls_pvp_routing(self, ins: SettlementInstruction) -> None:
        if self._is_cls_eligible_pair(ins) and ins.settlement_channel != "CLS_PVP":
            dual_signed = bool(ins.rescind_signer_a.strip()) and bool(ins.rescind_signer_b.strip()) and ins.rescind_signer_a != ins.rescind_signer_b
            if not ins.emergency_rescind or not dual_signed:
                raise ValueError("CLS-eligible pair must route via PvP or emergency dual-signed rescind")
            if ins.herstatt_exposure_usd > ins.counterparty_limit_usd:
                raise ValueError("Herstatt exposure exceeds counterparty limit in bilateral bypass")

    def _assert_bcbs248_nostro_floor(self, ins: SettlementInstruction) -> None:
        projected_available = ins.nostro_opening_usd + ins.projected_inflow_usd - ins.projected_outflow_usd
        if projected_available < ins.daylight_overdraft_floor_usd:
            raise ValueError("BCBS 248 intraday Nostro floor breached")

    def _assert_cutoff_margin(self, ins: SettlementInstruction) -> None:
        if ins.minutes_to_cet_cutoff < 12:
            raise ValueError("cutoff safety margin is below 12 minutes")

    def _assert_uetr_and_idempotency(self, ins: SettlementInstruction) -> None:
        if not self.UETR_V4_RE.match(ins.uetr):
            raise ValueError("UETR must be RFC 4122 UUIDv4")
        if ins.idempotency_key in self._seen_idempotency:
            raise ValueError("duplicate idempotency key detected")
        self._seen_idempotency.add(ins.idempotency_key)

    def _assert_four_eyes(self, ins: SettlementInstruction) -> None:
        if ins.amount_usd > 25_000_000 and ins.dealer_id == ins.approver_id:
            raise ValueError("four-eyes separation violated above 25,000,000 USD")

    def validate(self, ins: SettlementInstruction) -> None:
        self._assert_cls_pvp_routing(ins)
        self._assert_bcbs248_nostro_floor(ins)
        self._assert_cutoff_margin(ins)
        self._assert_uetr_and_idempotency(ins)
        self._assert_four_eyes(ins)


def _self_test() -> None:
    guard = ClsPvpNostroAirlockGuard()

    ok = SettlementInstruction(
        settlement_date="2026-12-14",
        base_currency="EUR",
        quote_currency="USD",
        amount_usd=18_000_000,
        settlement_channel="CLS_PVP",
        emergency_rescind=False,
        rescind_signer_a="",
        rescind_signer_b="",
        herstatt_exposure_usd=2_000_000,
        counterparty_limit_usd=15_000_000,
        nostro_opening_usd=120_000_000,
        projected_inflow_usd=45_000_000,
        projected_outflow_usd=130_000_000,
        daylight_overdraft_floor_usd=20_000_000,
        minutes_to_cet_cutoff=34,
        uetr="9f9e5d6e-22a3-4f34-9b9d-8a8d7a2c6e11",
        idempotency_key="IDEMP-001",
        dealer_id="trader-a",
        approver_id="approver-b",
    )
    guard.validate(ok)

    def must_fail(mutator, needle: str) -> None:
        ins = SettlementInstruction(**ok.__dict__)
        ins = mutator(ins)
        try:
            guard.validate(ins)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if needle not in str(ex):
                raise AssertionError(f"expected '{needle}' in '{ex}'")

    must_fail(
        lambda i: SettlementInstruction(**{**i.__dict__, "settlement_channel": "BILATERAL_PACS009", "emergency_rescind": False}),
        "must route via PvP",
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "settlement_channel": "BILATERAL_PACS009",
            "emergency_rescind": True,
            "rescind_signer_a": "ops-1",
            "rescind_signer_b": "ops-2",
            "herstatt_exposure_usd": 20_000_000,
            "counterparty_limit_usd": 10_000_000,
        }),
        "Herstatt exposure exceeds counterparty limit",
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "nostro_opening_usd": 20_000_000,
            "projected_inflow_usd": 5_000_000,
            "projected_outflow_usd": 40_000_000,
            "daylight_overdraft_floor_usd": 10_000_000,
            "idempotency_key": "IDEMP-002",
            "uetr": "5f9462a0-5808-4ef6-b9d0-429ebb5f7e71",
        }),
        "BCBS 248 intraday Nostro floor breached",
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "minutes_to_cet_cutoff": 7,
            "idempotency_key": "IDEMP-003",
            "uetr": "65d9686d-c076-457e-9235-f0bb8f0ab4ba",
        }),
        "below 12 minutes",
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "uetr": "not-a-uuid",
            "idempotency_key": "IDEMP-004",
        }),
        "RFC 4122 UUIDv4",
    )

    guard.validate(
        SettlementInstruction(**{
            **ok.__dict__,
            "idempotency_key": "IDEMP-005",
            "uetr": "ea00bdf4-5c0d-4c79-8f95-2f8f6ddf1f8d",
            "amount_usd": 26_000_000,
            "dealer_id": "dealer-x",
            "approver_id": "approver-y",
        })
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "idempotency_key": "IDEMP-005",
            "uetr": "ea00bdf4-5c0d-4c79-8f95-2f8f6ddf1f8d",
        }),
        "duplicate idempotency key",
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "amount_usd": 30_000_000,
            "dealer_id": "same-user",
            "approver_id": "same-user",
            "idempotency_key": "IDEMP-006",
            "uetr": "6f31ca7d-8e05-4d7e-9061-ff018d4f64ef",
        }),
        "four-eyes separation violated",
    )


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep 最小可用部署骨架（零 `BCP` / 零 linter 警告）
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'clsnostro'

var suffix = uniqueString(resourceGroup().id)
var sbNamespaceName = toLower(take('${namePrefix}${suffix}sb', 50))
var sbQueueName = 'cls-payin-saga'
var ehNamespaceName = toLower(take('${namePrefix}${suffix}eh', 50))
var ehName = 'swift-gpi-camt054'
var kvName = toLower(take('${namePrefix}${suffix}kv', 24))
var appInsightsName = '${namePrefix}-${suffix}-appi'
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = toLower(take('${namePrefix}-${suffix}-orchestrator', 32))

var roleReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'acdd72a7-3385-48ef-bd42-f606fba81ae7')

resource sbNamespace 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: sbNamespaceName
  location: location
  sku: {
    name: 'Premium'
    tier: 'Premium'
    capacity: 1
  }
  properties: {
    disableLocalAuth: true
    minimumTlsVersion: '1.2'
    publicNetworkAccess: 'Enabled'
  }
}

resource clsQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  parent: sbNamespace
  name: sbQueueName
  properties: {
    requiresSession: true
    requiresDuplicateDetection: true
    duplicateDetectionHistoryTimeWindow: 'PT10M'
    lockDuration: 'PT2M'
    maxDeliveryCount: 10
    deadLetteringOnMessageExpiration: true
  }
}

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

resource gpiHub 'Microsoft.EventHub/namespaces/eventhubs@2024-01-01' = {
  parent: ehNamespace
  name: ehName
  properties: {
    partitionCount: 4
    messageRetentionInDays: 3
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: kvName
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

resource orchestratorApp 'Microsoft.App/containerApps@2024-03-01' = {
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
          name: 'cls-nostro-orchestrator'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'SERVICEBUS_NAMESPACE'
              value: sbNamespace.name
            }
            {
              name: 'SERVICEBUS_QUEUE'
              value: clsQueue.name
            }
            {
              name: 'EVENTHUB_NAMESPACE'
              value: ehNamespace.name
            }
            {
              name: 'EVENTHUB_NAME'
              value: gpiHub.name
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

resource uamiSbReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(sbNamespace.id, 'uami-sb-reader', uamiName, roleReader)
  scope: sbNamespace
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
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

resource uamiKvReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(keyVault.id, 'uami-kv-reader', uamiName, roleReader)
  scope: keyVault
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output serviceBusNamespace string = sbNamespace.name
output eventHubNamespace string = ehNamespace.name
output eventHubName string = gpiHub.name
output keyVaultUri string = keyVault.properties.vaultUri
```

## 11. KQL 结算回执与流动性联表对账
```kql
SettlementRailEvents
| join kind=fullouter SwiftGpiCashLadder on SettlementDate, Currency, Uetr
| extend EffectiveSettlementDate = coalesce(SettlementDate, SettlementDate1)
| extend EffectiveCurrency = coalesce(Currency, Currency1)
| extend EffectiveUetr = coalesce(Uetr, Uetr1)
| extend EffectiveTime = coalesce(EventTime, LadderTime)
| project-away SettlementDate1, Currency1, Uetr1
| summarize
    P95AirlockMs = percentile(AirlockValidationMs, 95),
    BreachCount = countif(HerstattBreach == true),
    CutoffMarginViolations = countif(CutoffMarginOk == false),
    DuplicateUetrBlocks = countif(DuplicateBlocked == true),
    FourEyesRejections = countif(FourEyesRejected == true),
    ReleasedCount = countif(ReleaseState == 'RELEASED')
  by EffectiveSettlementDate, EffectiveCurrency, bin(EffectiveTime, 1h)
| order by EffectiveTime desc, EffectiveCurrency asc
```

## 12. 发布阶段与回退策略
建议采用三阶段推进。阶段一在 `6` 个代表性币种簇执行影子运行，只输出建议不触发放行。阶段二扩展到 `16` 个币种簇并开启受控自动编排。阶段三覆盖全部 `32` 个币种范围并接入全球时区联动排班。

每阶段都必须连续通过路由门禁、流动性门禁、截止门禁、四眼门禁四类检查，且异常升级链路完整可追溯。若任一门禁在高峰窗口内出现持续性失败，系统必须自动降级到上一稳定配置，禁止在窗口中段引入新策略。

```mermaid
flowchart LR
    Stage1[Stage 1 shadow on 6 currency clusters] --> Stage2[Stage 2 controlled automation on 16 clusters]
    Stage2 --> Stage3[Stage 3 full rollout on 32 currencies]
    Stage3 --> GateCheck[Routing liquidity cutoff four-eyes gates]
    GateCheck --> Promote[Promote baseline]
    GateCheck --> Rollback[Rollback and freeze]
    Rollback --> Stage2
```

## 13. 组织协同与职责划分
推荐建立四层协同模型：全球资金策略层、平台工程层、区域运营层、风险与审计层。策略层负责限额与窗口规则定义，平台层负责执行面可靠性与变更治理，运营层负责日内处置与异常升级，审计层负责证据闭环与监管对接。

协同效率的关键在于统一语义与统一事件字典。若各层使用不同口径解释同一指标，即使系统技术可用，也会在窗口高峰时出现重复确认、责任不清和升级链路拥塞。

周度治理应覆盖四类指标：窗口准点率、门禁拦截质量、人工升级转化率、资本占用斜率。所有指标都要绑定责任人与改进时限，确保治理从“看报表”走向“改行为”。

## 14. 风险建模与韧性设计
本场景主要风险包括 Herstatt 暴露失控、截止窗口错放、`Nostro` 透支失衡、回执去重失效四类。Route A 的价值在于把这些风险直接映射到交易前控制，而不是依赖日终追溯。

韧性设计强调“高峰先稳，再谈增速”。当窗口进入尾段，系统应自动提升门禁优先级，降低低优先级批次并发，优先保障高风险高金额批次在可控节奏下完成。

演练机制应覆盖跨区域时钟偏差、消息乱序、审批链临时缺员、对手方额度突降等真实故障。持续演练比一次性压测更能提前暴露组织与系统耦合问题。

## 15. 运行时拓扑与治理闭环
运行时建议采用三队列拓扑：建议生成队列、执行编排队列、异常处置队列。三队列解耦后，可分别优化吞吐、稳定和恢复路径，避免单队列把所有压力耦合到同一点。

治理闭环由“事件采集 -> 门禁判定 -> 放行或阻断 -> 审批与补偿 -> 证据归档”组成。每个状态迁移都必须有可验证触发条件，确保事后复盘可精确还原决策过程。

```mermaid
flowchart TD
    Telemetry[SWIFT gpi and ledger telemetry] --> ProposalQueue[Proposal queue]
    ProposalQueue --> SagaQueue[Saga orchestration queue]
    SagaQueue --> AirlockGate[ClsPvpNostroAirlockGuard]
    AirlockGate --> ExceptionQueue[Exception handling queue]
    AirlockGate --> ReleaseRail[CLS PvP release rail]
    ReleaseRail --> AuditTrail[Intraday audit trail]
    ExceptionQueue --> AuditTrail
```

## 16. 三年 TCO 与 ROI 定量
### 16.1 三年六列成本表（`$142B` 日毛额 / `32` 币种范围）
| Route | Cloud/Fabric/Durable/Foundry Infra | Platform & ISO 20022 Engineering | Treasury & Liquidity Ops | Daylight Overdraft Buffer & Residual Fail Risk | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $9.300M | $6.300M | $10.200M | $8.400M | $34.200M (1.00x) |
| Route B | $27.900M | $9.600M | $14.700M | $12.600M | $64.800M (1.89x) |
| Route C | $3.900M | $3.600M | $26.100M | $52.800M | $86.400M (2.53x) |
| Route D | $11.400M | $7.800M | $21.600M | $115.200M | $156.000M (4.56x) |

### 16.2 相对 Route A 的节省与拐点
| 对比路线 | 三年差额 | 节省比例 | 解释 |
|---|---:|---:|---|
| Route B | $30.600M | 47.2% | 套件许可与改造排期在多区域联动下持续放大。 |
| Route C | $52.200M | 60.4% | 人工追单与高冗余缓冲导致资金占用与返工成本叠加。 |
| Route D | $121.800M | 78.1% | 无围栏放行引发风险事件与资本代价快速累积。 |

当日毛额达到 `>= $18B/day` 或 `CLS` 结算币种达到 `>= 6` 时，Route A 往往率先进入稳定净收益区间。规模继续扩大后，统一编排与自动门禁带来的边际优势会进一步拉大。

## 17. Good fit vs Not for
**Good fit：**
- 需要同时优化结算安全、窗口纪律、流动性效率与审计可解释性的全球资金团队。  
- 希望引入智能体能力但坚持“建议与执行分离”治理原则的机构。  
- 具备跨区域协同诉求并愿意以统一规则替代区域碎片流程的组织。  

**Not for：**
- 交易规模很小且可以容忍高度人工流程的短周期项目。  
- 缺乏最小平台工程能力且无法维护规则生命周期的团队。  
- 仍计划让智能体绕过审批与限额直接放款的组织。  

对于外汇结算业务，真正的长期竞争力来自“高峰期仍可持续正确”。Route A 的核心价值并非追求单笔极限速度，而是在复杂联动窗口中维持可证明的稳定控制。

从组织治理角度看，这类平台建设的深层收益还体现在跨年度能力复用。统一的结算主键、统一的门禁定义、统一的升级语义，会让新区域上线和新币种纳入不再从零开始，而是在既有控制框架上增量扩展。资金、风险、科技三方围绕同一事实视图协作后，争议焦点从“谁的数据口径更对”转向“哪个阈值更能降低尾部风险”，治理讨论质量显著提升。随着交易规模增长，这种语义统一带来的执行稳定性会转化为真实的资本效率优势，并显著降低临界窗口下的人为误判概率。

此外，统一控制面还能提升应急处置的可预测性。当区域突发网络波动或代理行回执延迟时，平台不需要临时拼接脚本或口头协调，而是沿既定升级路径自动收敛到可控状态。对管理层而言，这意味着风险暴露上限可以被量化并被持续验证，而不是依赖少数关键人员的经验判断。

## 18. 五步落地路线与执行清单
**五步落地路线：**
1. 统一全球 `SettlementDate/Currency/Uetr` 主键与状态机定义，消除区域口径偏差。  
2. 打通 `SWIFT gpi` 实时现金阶梯观测并建立统一事实层。  
3. 部署 `Foundry` 建议层与 `Durable` 执行层分离编排，落实门禁前置。  
4. 完成 `Service Bus` 会话有序轨道与四眼审批网关的联动验收。  
5. 以周为节奏执行压测、演练、复盘与阈值校准。  

**Day-0 / Day-2 生产执行清单：**
- Day-0: 固化币种清单、`CLS` 可结算对照表、区域窗口时钟与升级联系人矩阵。  
- Day-0: 校验 `SWIFT gpi` 接入映射，确认 `pacs.009` 与 `camt.054` 字段在统一主键上可追踪。  
- Day-0: 部署 `Nostro` 底线门禁并执行透支场景演练，验证阻断与升级路径。  
- Day-0: 启用 `UETR` UUIDv4 校验与幂等去重策略，验证重复指令被稳定拦截。  
- Day-0: 上线四眼审批阈值规则，确认 `$25,000,000` 以上交易强制职责分离。  
- Day-2: 执行高峰窗口压测，确认预放行校验 `P95 <= 240 ms` 且无门禁抖动放大。  
- Day-2: 执行截止余量演练，验证 `minutes_to_cet_cutoff >= 12` 规则在尾段窗口稳定生效。  
- Day-2: 开展 Herstatt 曝险超限演练，确认越限交易被阻断且证据链完整。  
- Day-2: 复核跨区域值守与应急流程，确认紧急双签在策略内可执行且不可滥用。  
- Day-2: 发布首轮生产验收包，覆盖时效、质量、风险、占资与人工介入率指标。  
