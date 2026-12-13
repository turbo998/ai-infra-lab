# 全球收单机构 `ISO 8583` 争议处理网关选型 FAQ（Route A/B/C/D）

## 1. 场景定义与业务约束
本指南面向全球 Tier-1 收单机构与支付处理商的争议与预争议处理平台，业务覆盖 `48` 个收单市场、`180,000` 家企业商户，实时承接峰值 `6,400 TPS` 的 `ISO 8583` 授权与清算交换流。争议侧每天进入约 `42,000` 条友好欺诈、拒付、预争议告警，并要求在卡组织时限内完成证据组装、退款判定、申诉提交与审计归档。

争议处理不是孤立工作流，而是资金安全、合规边界、商户体验和运营效率的交叉面。平台既要满足 Visa `CE 3.0` 在 `[120, 365]` 天历史交易匹配中的严格证据规则，又要满足 Mastercard Collaboration `72h` 预争议处理窗口，同时确保 `PCI DSS` v4.0 的持卡人数据环境隔离不被破坏。若架构边界不清晰，系统会在高并发与高时效压力下迅速暴露失控风险。

本指南的核心目标是定义一套可生产落地的收单争议架构决策框架：把 AI 智能体能力引入证据编排与流程自动化，同时通过 `Managed HSM` 令牌化与 `APIM` 工具网关把明文 PAN 与代理运行面彻底解耦。只有做到“性能可观测、风险可隔离、证据可追溯、成本可量化”，平台才能在长期运营中持续稳定。

## 2. 验收目标与门禁策略
验收采用四层门禁。第一层是数据安全门禁，要求代理执行面只处理 `TOK_` 替代标识，不得读取或缓存任何 `13–19` 位可通过 Luhn 校验的明文 PAN。第二层是证据有效性门禁，要求 `CE 3.0` 核验满足“至少 `2` 笔历史无争议已结算交易”且处于 `[120, 365]` 天窗口内，并且每笔交易至少匹配 `2` 个属性，且必须包含 `device_id` 或 `ip_hash` 之一。

第三层是资金动作门禁，要求 `0420` 冲正与预争议退款具备幂等键去重，防止重复退款或重复冲正；同时要求 `refund_cents <= settled_cents`，并保证 `sla_remaining_hours >= 2.0`，避免在时限尾部触发不可控人工兜底。第四层是系统性能门禁，要求 `MCP` 工具调用 `P95 <= 95 ms`，并在峰值窗口保持顺序一致与可追踪状态迁移。

门禁执行遵循“前置阻断优先”原则。只要发现明文 PAN 泄漏、证据不足、幂等冲突或 SLA 不足任一异常，就必须在资金动作前阻断请求并写入审计事件。该策略可以避免“先执行再补救”导致的合规与损失放大，把风险控制在可恢复范围内。

## 3. 分层参考架构
### 3.1 协议接入与工具编排平面
协议接入平面负责收敛多来源争议事件，包括 `ISO 8583` 消息、商户运营事件、卡组织告警和外部证据索引。`APIM` 作为统一入口，将代理可访问能力收敛为最小化工具集，明确请求结构、认证边界、节流策略与可审计调用轨迹。所有工具调用在接入层完成请求签名、调用标签和租户上下文注入，确保后续流程具备可验证来源。

为了降低跨市场差异复杂度，接入平面采用“市场规则模板 + 商户覆盖参数”双层配置。市场模板固化卡组织规则基线，商户参数定义可选证据字段和补充策略。该设计避免在高峰时段通过代码热修复处理规则差异，减少发布风险与回归成本。

### 3.2 令牌化与争议决策平面
决策平面将资金安全与智能体能力拆分治理。`Managed HSM` 提供令牌化与密钥托管，智能体只消费 `TOK_` 标识与脱敏属性，不接触明文 PAN。争议核验逻辑由守卫组件执行，包括 `CE 3.0` 历史匹配、幂等检查与 SLA 余量评估，决策结果再传递到资金动作编排器。

资金动作编排器采用有状态 saga 机制，按案例维度串行处理 `0420` 冲正、预争议退款、证据上送和状态回写。若任一步骤失败，系统按补偿策略回退并保留完整动作链，避免“局部成功、全局失真”的账务风险。该平面强调确定性顺序和一致性，不追求不可解释的并发冒进。

### 3.3 证据治理与审计平面
证据治理平面负责把 `VROL`、Mastercard 协作、商户补件与内部决策日志统一归档。归档存储启用不可变策略并保留完整索引，支持按照 `AcquirerMarket`、`MerchantId`、`DisputeCaseId` 进行快速检索。每次证据对象写入都绑定哈希与状态版本，形成可复核证据链。

审计平面同时服务合规团队与运营团队。合规团队关注数据访问边界、密钥操作与审批留痕；运营团队关注处理时效、自动化命中率与资金回收效率。通过统一的观测语义，两个团队在同一事实集上协同，而不是各自维护割裂报表。

### 3.4 端到端流程拓扑
```mermaid
flowchart TD
    SwitchIn[ISO 8583 switch ingress] --> ApimGate[APIM MCP gateway]
    ApimGate --> TokenAirlock[Managed HSM token airlock]
    TokenAirlock --> AgentTools[Dispute MCP tools on TOK_ data]
    AgentTools --> CeVerifier[CE 3.0 eligibility verifier]
    CeVerifier --> SagaQueue[Service Bus dispute saga queue]
    SagaQueue --> ActionOrch[0420 reversal and refund orchestrator]
    ActionOrch --> VrolBundle[VROL and collaboration payload builder]
    VrolBundle --> WormArchive[Immutable evidence archive]
    ActionOrch --> OpsTelemetry[AppInsights and KQL telemetry]
```

## 4. 四路线定位与决策结论
Route A 为推荐路径：`APIM` 零明文网关 + `Managed HSM` 令牌化 + `Service Bus` 顺序化 saga + 不可变证据归档。该路线核心价值是把“智能体效率”建立在“强安全边界”之上，既能保持 `P95 <= 95 ms` 工具延迟，又能把代理执行面排除在 `PCI DSS` 关键明文域之外。

Route B 代表 `FIS`、`Fiserv` 等闭栈争议平台。其优势是流程标准化和初期落地速度较快，适合组织能力尚未成形的团队。劣势在于规则定制排期长、费用结构刚性高、证据字段扩展受供应商节奏约束，难以持续适配高频商户创新。

Route C 是传统后台分析师门户与 CSV/PDF 手工上传模式，初始改造阻力小，但长期依赖 `260+` 分析师人工操作，劳动成本与误操作风险持续抬升。Route D 属于反模式，将代理直接接入交换机套接字或明文 PAN 表，既扩大 `PCI DSS` 审计范围，也放大重复冲正和重复退款的金融风险。

## 5. 十二维对比矩阵
| 维度 | Route A：APIM + Managed HSM + Service Bus（推荐） | Route B：FIS / Fiserv 闭栈争议中心 | Route C：人工门户与 CSV/PDF 流程 | Route D：代理直连交换机与明文表反模式 |
|---|---|---|---|---|
| 1. 明文数据暴露面 | 代理仅消费 `TOK_` 与脱敏属性，明文 PAN 永不进入代理执行面。 | 平台通常提供屏蔽机制，但扩展字段和脱敏深度受供应商约束。 | 分析师桌面常见明文字段，审计边界和泄漏风险扩大。 | 明文 PAN 在代理路径中流动，合规风险极高。 |
| 2. 协议编排一致性 | `APIM` 统一治理工具契约与调用节流，跨市场规则可模板化复用。 | 编排框架成熟但客制化周期长，快速试错能力不足。 | 流程依赖人工理解，跨班组一致性难保障。 | 无统一编排边界，异常路径不可控。 |
| 3. `CE 3.0` 证据命中率 | 结构化核验自动执行 `[120, 365]` 窗口与属性匹配门禁。 | 支持基础能力但新证据字段映射通常需要外部排期。 | 人工检索效率低，漏检与超时概率高。 | 规则执行不稳定，证据有效性难保证。 |
| 4. 幂等与资金安全 | `stan_idempotency_key` 去重与退款上限守卫阻断重复动作。 | 平台具备幂等能力，但可观测细节可能受限。 | 人工重复提交常见，退款一致性依赖经验。 | 重试直接触发财务重复风险。 |
| 5. SLA 可达性 | `72h` 窗口可通过队列优先级与自动化并发稳定兑现。 | 可达性较好但高峰扩展受合同与容量限制。 | 超时主要由人工排队导致。 | 系统冲突与拥塞使 SLA 易失守。 |
| 6. 性能与吞吐弹性 | 在 `6,400 TPS` 高峰下保持规则执行与状态迁移可观测。 | 吞吐稳定但升级策略依赖供应商版本节奏。 | 吞吐受人力上限约束，峰值能力不足。 | 高并发争用核心交换链路，整体稳定性差。 |
| 7. 合规审计准备度 | 审计证据自动沉淀并支持案例级回放。 | 合规报告完备但跨系统取证成本偏高。 | 审计资料分散，准备周期长且易漏项。 | 合规缺陷集中，审计失败概率高。 |
| 8. 规则变更交付周期 | 通过模板与参数更新实现周级迭代，回归路径清晰。 | 常见 `8–14` 周变更排期，业务响应偏慢。 | 变更依赖培训与人工执行，扩散速度慢。 | 缺乏治理导致变更不可追踪。 |
| 9. 运维可观测性 | `AppInsights` + `KQL` 提供端到端案例链路与异常诊断。 | 运维视图统一但深度诊断接口可能受限制。 | 指标来源多头，难形成统一事实。 | 观测数据噪声高且定位成本大。 |
| 10. 厂商依赖与可迁移性 | 关键能力组件化，替换单一外部服务的难度可控。 | 路线黏性高，迁移通常需要额外整合项目。 | 表面中立但沉淀在人工知识中。 | 强耦合核心系统，迁移代价最高。 |
| 11. 人员效率与质量 | 自动化守卫释放分析师能力，聚焦复杂争议复核。 | 自动化较高但流程扩展弹性受限。 | 高强度人工操作导致效率与质量波动。 | 人员既要处理故障又要救火合规。 |
| 12. 三年总拥有成本（TCO） | $31.200M (1.00x) 依托令牌化自动化与规则内建节流降本 | $59.400M (1.90x) 受闭栈费用和排期成本共同推高 | $78.000M (2.50x) 人工密集和超时损失持续累积 | $139.200M (4.46x) 合规罚损与重复资金动作叠加放大 |

## 6. Route A 深入设计（推荐）
Route A 的第一原则是“先隔离再智能”。通过 `Managed HSM` 令牌化，平台把 PAN 从争议智能体执行面剥离，代理仅看到 `TOK_` 与必要业务属性，从根源收缩 `PCI DSS` 关键暴露面。即使代理链路出现异常，也不会直接扩散为明文持卡数据泄漏。

第二原则是“先守卫再动作”。`CE 3.0` 核验、幂等检查、退款上限与 SLA 余量都在资金动作前执行。只有守卫全部通过，系统才会推进冲正、退款和证据提交。该顺序可以把损失控制在动作之前，避免事后逆向追账带来的高额处置成本。

第三原则是“证据即流程副产物”。每次状态迁移自动写入证据归档，而不是依赖人工补录。证据对象包含规则版本、关键匹配字段、动作决策和时间戳链路，既支撑卡组织复核，也支撑内部审计与模型迭代。

## 7. Route B/C/D 深入比较
Route B 在组织能力不足时提供了相对平滑的起步路径，但其代价是灵活性受限。面对新商户模式、跨境数字商品、设备指纹创新等场景，若每次都等待供应商周期，平台会逐步落后于争议对抗节奏。长期看，这种外部排期依赖会侵蚀竞争力。

Route C 依赖大量人工分析师逐案检索并上传材料，短期可以维持运转，但在交易规模持续增长后，人工流程会迅速触达瓶颈。超时、漏传、重复操作和口径不一致会在高峰期同步暴露，导致资金回收效率和商户满意度下降。

Route D 的问题是结构性不可接受。代理直连交换机和明文数据表，会把实验性能力直接带入核心资金路径，一旦发生重试风暴或规则误判，就可能触发重复冲正、双重退款、合规处罚和声誉损害，风险远超性能收益。

## 8. 关键问题 Q1–Q6
**Q1：在 `48` 市场和 `180,000` 商户规模下，为什么必须把代理流量先收敛到 `APIM` 工具网关？**  
**A：**统一入口可强制执行认证、节流、模式校验和审计标记，避免多端直连造成策略漂移。对于跨市场规则差异，模板化配置可以在不改动核心代码的前提下快速落地，显著降低上线风险。

**Q2：`6,400 TPS` 的 `ISO 8583` 高峰流量如何与争议自动化并行而不互相争用？**  
**A：**Route A 将争议动作编排与授权交换链路解耦，通过队列化 saga 串行化案例处理，避免在实时交易连接池上直接执行代理重负载逻辑。这样可以保持核心交易稳定，同时提升争议处理吞吐可预测性。

**Q3：Visa `CE 3.0` 为什么强调 `[120, 365]` 天窗口和至少 `2` 笔匹配？**  
**A：**该规则用于证明争议交易与历史正常交易存在可信连续性。平台必须在指定窗口内检索无争议已结算记录，且满足属性交叉匹配，否则证据链不成立，后续申诉成功率会显著下降。

**Q4：Mastercard Collaboration 的 `72h` 时限对系统设计意味着什么？**  
**A：**意味着平台不能依赖日终批处理。系统必须在案例进入后优先分配自动化资源，预留至少 `2` 小时 SLA 安全余量用于人工复核与补件，确保关键时刻不会因队列拥塞而失守。

**Q5：为什么强调 `P95 <= 95 ms` 的工具时延门禁？**  
**A：**争议流程是多步骤链路，单步抖动会在串行流程中累积放大。稳定的 `95 ms` 级时延有助于保持端到端 SLA 可达性，并减少高峰时段积压带来的连锁延期风险。

**Q6：面对 `42,000` 日告警量，自动化如何避免重复退款和超额退款？**  
**A：**平台在每个案例动作前强制执行 `stan_idempotency_key` 去重、`refund_cents <= settled_cents` 上限约束与 SLA 余量检查，先阻断再执行，避免重试风暴触发重复 `0420` 冲正或重复退款。与闭栈争议中心常见 `$1.45–$2.80/case` 费用抬升相比，该守卫链路在高量场景下能显著压缩单位处置成本；同时通过自动化减少 `$45–$120` 中票争议因人工成本过高而被放弃的比例。结合三年总成本锚点，Route A 为 `$31.200M`，相对 Route B `$59.400M`、Route C `$78.000M`、Route D `$139.200M` 的差额优势会直接体现在财务回收率与损失控制上。

## 9. Python 门禁守卫参考实现（可运行）
```python
from __future__ import annotations

from dataclasses import dataclass
import re
from typing import Iterable


@dataclass(frozen=True)
class PriorTransaction:
    days_before_dispute: int
    status: str
    ip_hash: str
    device_id: str
    shipping_hash: str
    account_id: str


@dataclass(frozen=True)
class DisputeRequest:
    pan_token: str
    narrative_text: str
    ip_hash: str
    device_id: str
    shipping_hash: str
    account_id: str
    settled_cents: int
    refund_cents: int
    sla_remaining_hours: float
    stan_idempotency_key: str


class CardDisputeMcpAirlockGuard:
    RAW_PAN_RE = re.compile(r"\b\d{13,19}\b")

    def __init__(self) -> None:
        self._seen_idempotency_keys: set[str] = set()

    @staticmethod
    def _luhn_ok(candidate: str) -> bool:
        checksum = 0
        alt = False
        for ch in reversed(candidate):
            d = int(ch)
            if alt:
                d *= 2
                if d > 9:
                    d -= 9
            checksum += d
            alt = not alt
        return checksum % 10 == 0

    def _assert_no_raw_pan(self, req: DisputeRequest) -> None:
        if not req.pan_token.startswith("TOK_"):
            raise ValueError("PCI DSS airlock violation: pan_token must start with TOK_")
        for token in self.RAW_PAN_RE.findall(req.narrative_text):
            if self._luhn_ok(token):
                raise ValueError("PCI DSS airlock violation: raw PAN-like digits detected in narrative_text")

    def _ce30_match_count(self, req: DisputeRequest, tx: PriorTransaction) -> tuple[int, bool]:
        fields = (
            ("ip_hash", req.ip_hash == tx.ip_hash),
            ("device_id", req.device_id == tx.device_id),
            ("shipping_hash", req.shipping_hash == tx.shipping_hash),
            ("account_id", req.account_id == tx.account_id),
        )
        matched = [name for name, ok in fields if ok]
        has_required_anchor = ("ip_hash" in matched) or ("device_id" in matched)
        return len(matched), has_required_anchor

    def _assert_ce30_eligibility(self, req: DisputeRequest, prior: Iterable[PriorTransaction]) -> None:
        eligible = 0
        for tx in prior:
            if tx.status != "undisputed_settled":
                continue
            if not (120 <= tx.days_before_dispute <= 365):
                continue
            matched_count, has_anchor = self._ce30_match_count(req, tx)
            if matched_count >= 2 and has_anchor:
                eligible += 1
        if eligible < 2:
            raise ValueError("CE 3.0 verifier failed: need >=2 eligible prior undisputed settled transactions")

    def _assert_refund_guard(self, req: DisputeRequest) -> None:
        if req.stan_idempotency_key in self._seen_idempotency_keys:
            raise ValueError("0420 idempotency violation: duplicate stan_idempotency_key")
        if req.refund_cents > req.settled_cents:
            raise ValueError("refund_cents cannot exceed settled_cents")
        if req.sla_remaining_hours < 2.0:
            raise ValueError("insufficient collaboration SLA buffer: sla_remaining_hours < 2.0")
        self._seen_idempotency_keys.add(req.stan_idempotency_key)

    def validate(self, req: DisputeRequest, prior: Iterable[PriorTransaction]) -> None:
        self._assert_no_raw_pan(req)
        self._assert_ce30_eligibility(req, prior)
        self._assert_refund_guard(req)


def _self_test() -> None:
    guard = CardDisputeMcpAirlockGuard()
    req = DisputeRequest(
        pan_token="TOK_8f12c9a1f3",
        narrative_text="customer claims digital service mismatch and requests review",
        ip_hash="ip-001",
        device_id="dev-901",
        shipping_hash="ship-88",
        account_id="acct-42",
        settled_cents=25900,
        refund_cents=25900,
        sla_remaining_hours=8.5,
        stan_idempotency_key="MKT48-CASE-1001",
    )
    prior = [
        PriorTransaction(150, "undisputed_settled", "ip-001", "dev-901", "ship-10", "acct-42"),
        PriorTransaction(210, "undisputed_settled", "ip-001", "dev-777", "ship-88", "acct-42"),
        PriorTransaction(80, "undisputed_settled", "ip-001", "dev-901", "ship-88", "acct-42"),
    ]
    guard.validate(req, prior)

    def must_fail(test_req: DisputeRequest, test_prior: list[PriorTransaction], expected: str) -> None:
        g = CardDisputeMcpAirlockGuard()
        try:
            g.validate(test_req, test_prior)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f"expected '{expected}' in '{ex}'")

    raw_pan_req = DisputeRequest(**{**req.__dict__, "narrative_text": "card 4111111111111111 used by customer"})
    must_fail(raw_pan_req, prior, "raw PAN-like")

    bad_token_req = DisputeRequest(**{**req.__dict__, "pan_token": "PAN_411111"})
    must_fail(bad_token_req, prior, "pan_token must start with TOK_")

    ce_fail_prior = [
        PriorTransaction(100, "undisputed_settled", "ip-001", "dev-901", "ship-10", "acct-42"),
        PriorTransaction(170, "chargeback_lost", "ip-001", "dev-901", "ship-10", "acct-42"),
    ]
    must_fail(req, ce_fail_prior, "CE 3.0 verifier failed")

    refund_fail_req = DisputeRequest(**{**req.__dict__, "refund_cents": 30000})
    must_fail(refund_fail_req, prior, "cannot exceed")

    sla_fail_req = DisputeRequest(**{**req.__dict__, "sla_remaining_hours": 1.5})
    must_fail(sla_fail_req, prior, "sla_remaining_hours")

    g2 = CardDisputeMcpAirlockGuard()
    g2.validate(req, prior)
    dup_req = DisputeRequest(**{**req.__dict__, "stan_idempotency_key": "MKT48-CASE-1001"})
    try:
        g2.validate(dup_req, prior)
        raise AssertionError("expected duplicate key failure")
    except ValueError as ex:
        if "duplicate stan_idempotency_key" not in str(ex):
            raise AssertionError(str(ex))


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep 最小可用部署骨架
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'carddisp'
@allowed([
  'Standard'
  'Premium'
])
param serviceBusSku string = 'Standard'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}sa', 24))
var serviceBusName = toLower(take('${namePrefix}-${suffix}-sb', 50))
var appInsightsName = '${namePrefix}-${suffix}-appi'
var identityName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = toLower(take('${namePrefix}-${suffix}-mcp', 32))

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleServiceBusDataSender = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')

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
  name: '${storage.name}/default'
  properties: {
    isVersioningEnabled: true
  }
}

resource vrolEvidenceContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  name: '${storage.name}/default/vrol-evidence'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource serviceBus 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: serviceBusName
  location: location
  sku: {
    name: serviceBusSku
    tier: serviceBusSku
  }
  properties: {
    disableLocalAuth: true
    publicNetworkAccess: 'Enabled'
    minimumTlsVersion: '1.2'
  }
}

resource disputeSagaQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  name: '${serviceBus.name}/dispute-saga'
  properties: {
    lockDuration: 'PT2M'
    requiresSession: true
    requiresDuplicateDetection: true
    duplicateDetectionHistoryTimeWindow: 'PT10M'
    maxDeliveryCount: 10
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
  name: identityName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {}
}

resource mcpGateway 'Microsoft.App/containerApps@2024-03-01' = {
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
          name: 'mcp-dispute-gateway'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'DISPUTE_SAGA_QUEUE'
              value: disputeSagaQueue.name
            }
            {
              name: 'VROL_EVIDENCE_CONTAINER'
              value: vrolEvidenceContainer.name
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

resource uamiBlobRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'uami-blob-role', identityName, roleStorageBlobDataContributor)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataContributor
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiQueueRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(serviceBus.id, 'uami-queue-role', identityName, roleServiceBusDataSender)
  scope: serviceBus
  properties: {
    roleDefinitionId: roleServiceBusDataSender
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output gatewayName string = mcpGateway.name
output queueName string = disputeSagaQueue.name
output evidenceContainer string = vrolEvidenceContainer.name
```

## 11. KQL 对账与时效观测
```kql
DisputeCaseTimeline
| join kind=fullouter DisputeFinancialActions on AcquirerMarket, MerchantId, DisputeCaseId
| extend CanonicalMarket = coalesce(AcquirerMarket, AcquirerMarket1)
| extend CanonicalMerchant = coalesce(MerchantId, MerchantId1)
| extend CanonicalCaseId = coalesce(DisputeCaseId, DisputeCaseId1)
| extend EffectiveTime = coalesce(CaseTimestamp, ActionTimestamp)
| project-away AcquirerMarket1, MerchantId1, DisputeCaseId1
| summarize
    P95ToolLatencyMs = percentile(ToolLatencyMs, 95),
    Ce30EligibleCases = countif(Ce30Eligible == true),
    Duplicate0420Blocked = countif(IdempotencyBlocked == true),
    RefundOverLimitBlocked = countif(RefundOverLimit == true),
    SlaRiskCases = countif(SlaRemainingHours < 2.0),
    ResolvedCases = countif(CaseStatus == 'RESOLVED')
  by CanonicalMarket, CanonicalMerchant, CanonicalCaseId, bin(EffectiveTime, 1d)
| order by EffectiveTime desc, CanonicalMarket asc, CanonicalMerchant asc
```

## 12. 发布阶段与回退策略
建议采用三阶段渐进发布：第一阶段在 `6` 个市场进行影子并行，只输出建议不执行资金动作；第二阶段扩展到 `18` 个市场，允许低风险案例自动执行；第三阶段覆盖 `48` 市场并启用全量自动化闭环。每阶段必须同时通过安全、证据、SLA、性能四类门禁。

当任一门禁连续失败，系统应自动降级至上一稳定阶段并冻结规则变更。冻结期间只允许故障修复与证据补齐，不允许功能扩展。通过这样的收敛机制，平台可以在高峰与跨市场复杂度下保持可控演进，而不是在异常中继续放大风险。

```mermaid
flowchart LR
    Stage1[Stage 1 shadow on 6 markets] --> Stage2[Stage 2 controlled auto actions on 18 markets]
    Stage2 --> Stage3[Stage 3 full rollout on 48 markets]
    Stage3 --> GateReview[Security evidence SLA performance gates]
    GateReview --> Pass[Promote baseline]
    GateReview --> Rollback[Freeze and rollback]
    Rollback --> Stage2
```

## 13. 组织协同与职责划分
组织协同建议分为四层：收单业务团队、平台工程团队、合规与风控团队、运营交付团队。业务团队定义争议策略与商户分层，平台团队负责执行面与可观测性，合规团队负责 `PCI DSS` 与证据审计，运营团队负责 SLA 管理和跨市场例外处置。

为了避免“规则设计”和“执行落地”脱节，建议建立每周跨团队评审会，固定审阅规则命中率、自动化通过率、超时案例占比、重复动作阻断率和资金回收效率。评审输出必须绑定责任人、完成期限和复核条件，确保整改闭环。

同时应维护供应商边界策略。即使与 `FIS` 或 `Fiserv` 协同，也要保留核心案例主键、证据索引、规则版本和审计日志主控权，避免关键运营能力被外部系统锁定。

## 14. 风险模型与韧性建设
本场景风险主要集中在四类：明文数据泄漏、证据不足导致申诉失败、重复资金动作、跨市场规则漂移。每类风险都需要专门控制：明文泄漏依赖令牌化与内容扫描阻断；证据不足依赖规则前置核验；重复动作依赖幂等键与状态机互斥；规则漂移依赖模板治理与变更审批。

韧性建设建议采用“演练驱动”而非“事故驱动”。每月模拟高峰流量、接口抖动、队列拥塞、规则回退和审计抽检，验证平台在压力下是否仍能稳定输出可辩护证据。只有在常态演练中暴露问题，生产高峰才不会以事故形式暴露。

风险指标应同时覆盖技术与业务两面：技术侧关注时延、可用性、阻断率，业务侧关注胜诉率、回收额、超时率、人工介入率。双维指标共同治理，才能避免单一性能优化掩盖业务损失。

## 15. 运行拓扑与治理闭环
运行拓扑建议将事件分为三条队列：证据准备队列、资金动作队列、外部提交队列。证据准备队列优先保障规则核验完整性，资金动作队列保障幂等与顺序，外部提交队列保障时限达成。分队列治理可以防止局部拥塞拖垮全链路。

治理闭环依赖统一案例状态机。每个案例从接入、核验、动作、提交到归档都必须具备状态标签与时间戳，且状态跳转需要明确触发条件。通过标准化状态机，跨市场团队可在同一语义下协同，降低误解成本。

```mermaid
flowchart TD
    Intake[Case intake and normalization] --> EvidenceQueue[Evidence preparation queue]
    EvidenceQueue --> CeGate[CE 3.0 and airlock gates]
    CeGate --> ActionQueue[Financial action queue]
    ActionQueue --> SubmitQueue[External submission queue]
    SubmitQueue --> Archive[Immutable archive and audit]
    Archive --> Review[Weekly governance review]
```

## 16. 三年成本与 ROI 量化
### 16.1 三年 6 列成本总表（`48` 市场 / `180,000` 商户 / 年 `15.3M` 案例）
| Route | Platform CapEx | Data & Integration | Operations & Labor | Risk & Loss Exposure | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $8.400M | $5.100M | $7.800M | $9.900M | $31.200M (1.00x) |
| Route B | $21.600M | $7.200M | $13.500M | $17.100M | $59.400M (1.90x) |
| Route C | $4.200M | $4.500M | $31.800M | $37.500M | $78.000M (2.50x) |
| Route D | $12.600M | $9.300M | $22.500M | $94.800M | $139.200M (4.46x) |

### 16.2 相对 Route A 的节省
| 对比路线 | 三年差额 | 节省比例 | 解释 |
|---|---:|---:|---|
| Route B | $28.200M | 47.5% | Route A 降低闭栈许可与排期成本，规则迭代更可控。 |
| Route C | $46.800M | 60.0% | Route A 减少人工密集处理和超时弃案损失。 |
| Route D | $108.000M | 77.6% | Route A 避免重复资金动作与高额合规罚损累积。 |

## 17. Good fit vs Not for
**Good fit：**
- 需要在高并发收单争议场景下同时满足安全隔离、证据时效与资金一致性的组织。  
- 希望引入智能体自动化但不愿扩大 `PCI DSS` 明文域暴露范围的支付平台。  
- 需要跨市场快速迭代规则且可持续控制 TCO 与运营风险的团队。  

**Not for：**
- 案例体量极低且可接受完全人工处理的地区型项目。  
- 缺乏最小平台工程能力且无法维护规则治理节奏的组织。  
- 仍计划让代理直连明文核心系统并忽视幂等约束的团队。  

在全球收单业务中，真正决定长期绩效的不是某次模型命中，而是整个平台是否能在高峰压力、跨市场差异和合规审查下保持稳定。Route A 通过“强边界 + 强守卫 + 强证据”把复杂度转化为可治理流程，适合追求规模化与可审计并行落地的企业。

## 18. 五步落地路线与执行清单
**五步落地路线：**
1. 完成 `48` 市场规则梳理与商户分层映射，定义统一案例主键与状态机。  
2. 部署 `APIM` + `Managed HSM` 令牌化边界，确保代理只处理 `TOK_` 替代标识。  
3. 建立 `CE 3.0` 与幂等守卫组件，并接入 `Service Bus` 顺序化 saga 执行。  
4. 打通 `VROL` 与协作提交流程，落地不可变证据归档和 KQL 观测报表。  
5. 以周为节奏执行规则演练、异常复盘和成本校准，持续优化自动化收益。  

**Day-0 / Day-2 生产执行清单：**
- Day-0: 完成 `ISO 8583` 消息字段清单、案例主键规则、`AcquirerMarket` 映射和日志脱敏策略固化。  
- Day-0: 在试点市场部署 `APIM` 工具入口，验证认证、节流、模式校验和调用审计字段完整性。  
- Day-0: 完成 `Managed HSM` 令牌策略与密钥轮换参数配置，执行明文泄漏阻断与回归扫描。  
- Day-0: 建立 `Service Bus` 会话队列和去重窗口，验证 `stan_idempotency_key` 幂等行为与补偿回退。  
- Day-0: 配置 `VROL` 证据容器不可变策略、索引结构和访问控制，完成抽样写读自检。  
- Day-2: 开展峰值压测，验证 `6,400 TPS` 条件下工具调用 `P95 <= 95 ms` 与队列顺序一致性。  
- Day-2: 执行 `CE 3.0` 专项核验演练，确认 `[120, 365]` 天窗口与 `>=2` 属性匹配规则稳定生效。  
- Day-2: 开展 `72h` 协作时限回放，验证 `sla_remaining_hours >= 2.0` 安全余量告警与升级路径。  
- Day-2: 复核资金动作日志，确认退款不超限、重复冲正阻断、失败补偿和案例闭环一致。  
- Day-2: 发布首轮生产验收包，覆盖胜诉率、超时率、自动化通过率、阻断率与成本快照。  
