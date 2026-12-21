# 企业汽车保修索赔裁定智能体选型 FAQ：Route A（`Microsoft Foundry Agent Service` + `Durable Functions` + `Service Bus` + `Azure SQL/Cosmos DB` + `APIM` + `Entra ID` + `Teams`）vs Route B（`Tavant Warranty` / `Pega`）vs Route C（`Temporal + LangGraph`）vs Route D（邮件/表格/RPA 串接）

> 🌐 **Language / 语言切换**: **[🇨🇳 中文版（当前）](enterprise-automotive-warranty-claim-adjudication-foundry-durable-functions-vs-tavant-pega-vs-temporal-selection-faq.md)** | **[🇬🇧 English](enterprise-automotive-warranty-claim-adjudication-foundry-durable-functions-vs-tavant-pega-vs-temporal-selection-faq.en.md)** | **[📚 返回目录](README.md)**

## 1）执行摘要
- 本文面向企业汽车保修索赔裁定场景，重点是：证据不完整、审批异步、赔付授权必须幂等且可审计。
- 在本文给定的 synthetic 规划包络下，推荐基线为 **Route A**（`Microsoft Foundry Agent Service` + `Durable Functions`）。
- **Route B**（`Tavant Warranty` / `Pega`）在“偏好商业套件”的组织中仍然可行，但价格分解与部分能力深度仍需通过 RFI/POC 核验。
- **Route C**（`Temporal + LangGraph`）适合平台工程能力成熟、可长期承担自建编排与治理的团队。
- **Route D**（邮件 + 表格 + RPA）仅作为过渡反模式，不应作为长期生产架构。

## 2）范围与硬边界
- 本 FAQ 讨论的是**运营流程编排与索赔治理**，不是车辆安全诊断。
- Agent 只可做证据提取、摘要与路径建议，不可独立执行不可撤销付款。
- 最终付款放行必须由服务端验证审批主体、对象、时效和业务状态。
- 本文所有数值标注遵循：
  - `synthetic`：公式化规划估算；
  - `not_measured`：本文未做生产实测；
  - `unknown`：供应商未公开或需商业报价确认。

## 3）标准索赔生命周期（目标流程）
1. 受理与身份校验。
2. VIN、合同条款、维修工单与票据证据归一化。
3. 确定性规则判定（保障范围、除外责任、工时上限、配件矩阵）。
4. 缺件分支：补件请求与等待。
5. 疑点分支：欺诈/滥用信号升级至人工。
6. 人工审批（maker-checker 或分级授权）。
7. 幂等授权账本写入（防重复赔付）。
8. 结算对账、冲正与争议处理闭环。

## 4）端到端架构职责分层
- **控制平面（Control Plane）**：
  - 身份与策略（`Entra ID`、RBAC/ABAC、环境策略）。
  - API 策略配置、策略版本治理与治理元数据（`APIM` 控制配置）。
  - 发布门禁与回滚控制。
- **运行数据平面（Runtime Data Plane）**：
  - APIM 运行时请求处理（鉴权校验、限流执行、路由转发）。
  - 长周期状态机与定时器（`Durable Functions` 或 `Temporal`）。
  - 事件传输与顺序处理（`Service Bus Sessions`）。
  - 授权账本（`Azure SQL` / `Cosmos DB`）。
  - 证据检索（可选 `AI Search` 只读检索层）。
- **人工审批平面（Human Plane）**：
  - `Teams` 审批卡片与运营控制台。
  - 超时提醒、升级与人工接管。

## 5）12 维四路线对比矩阵
- **商业平台证据边界（RFI/POC 前均未核实）**：本矩阵中 Route B 的描述属于设计期假设与定位摘要，不应视作“已对该赔付幂等场景完成产品能力实证”。  

| 维度 | Route A：Foundry + Durable + SB + SQL/Cosmos | Route B：Tavant/Pega | Route C：Temporal + LangGraph | Route D：邮件/表格/RPA |
|---|---|---|---|---|
| 1. 编排确定性 | 强，可代码化状态机 | 中，依产品配置深度 | 强，事件历史可回放 | 弱，跨工具割裂 |
| 2. 审批治理 | 强，服务端门禁可验证 | 中强，能力随套件而异 | 强，但需自建 | 弱，人工绕过风险高 |
| 3. 幂等赔付控制 | 强，账本主键可防重 | 中，依实现细节 | 强，若工程落地到位 | 弱，重复放款风险高 |
| 4. 审计时间线 | 强，状态迁移可复盘 | 中，报表模型受限 | 强，历史链清晰 | 弱，证据拼接困难 |
| 5. 补件循环 | 强，天然等待态 | 中强 | 强 | 弱 |
| 6. 欺诈分支编排 | 强，显式分支 | 中，需扩展 | 强，可定制 | 弱 |
| 7. 运维复杂度 | 中 | 低中 | 高 | 中高（隐性人力） |
| 8. 多区域可移植性 | 中强 | unknown（产品边界） | 强（需平台投入） | 弱 |
| 9. 集成灵活性 | 强，API/事件契约 | 中，受产品边界约束 | 强 | 中（脆弱） |
| 10. 成本透明度 | 高（云资源可分项） | unknown（报价驱动） | 中高（自建可计量） | 低（人力黑箱） |
| 11. 首次落地速度 | 中 | 高（套件加速） | 中低 | 中（质量低） |
| 12. 适配场景 | Azure 治理成熟企业 | 偏商业套件组织 | 平台工程导向组织 | 不宜用于关键财务控制 |

## 6）Route A 参考落地画像（本文推荐）
- 组件组合：
  - `Microsoft Foundry Agent Service`：证据摘要、规则解释、只读工具编排。
  - `Durable Functions`：长周期工作流、定时器、补偿分支。
  - `Service Bus Sessions`：有序事件、重试与防抖。
  - `Azure SQL/Cosmos DB`：授权账本（幂等写入与状态约束）。
  - `APIM`：调用策略、配额、边界与审计入口。
  - `Entra ID`：服务身份与人工审批身份治理。
- 适配原因：
  - 生命周期状态可追溯；
  - 补件与等待成本可控；
  - 财务动作前可强制人工门禁。

## 7）Route B 参考画像（商业保修平台）
- 公开页面可见的产品定位：
  - `Tavant Warranty`：保修业务平台定位；
  - `Pega`：制造与流程自动化平台能力。
- 选型注意：
  - 套件通常提升首发速度；
  - 但“幂等授权账本语义、回放粒度、欺诈分支工程能力”需合同级核验；
  - 价格分项、扩展边界与上线责任要以 RFI/SOW 明确（否则维持 `unknown`）。

## 8）Route C 参考画像（自建耐久编排）
- 常见组合：
  - `Temporal` 负责耐久工作流；
  - `LangGraph` 负责 Agent 图编排；
  - 数据层与总线由平台团队自选。
- 优势：
  - 细粒度控制能力强；
  - 适合多语言与跨团队编排规范统一。
- 代价：
  - Day-2 持续维护成本高（升级、韧性、可观测、策略治理）。

## 9）Route D 反模式画像
- 常见链路：
  - 邮件受理 -> 表格流转 -> RPA 宏触发付款。
- 主要风险：
  - 无统一权威状态机；
  - 重试与抄送导致重复处理；
  - 异常分支绕开审批链和审计链。
- 建议：
  - 仅作过渡方案并设置明确退场里程碑。

## 10）Mermaid：控制平面治理与运行数据平面执行
```mermaid
flowchart LR
  subgraph CP[平台控制平面]
    CFG[策略/配置仓]
    AUTHZ[Entra 身份与审批策略]
    REL[发布与版本门禁]
  end

  subgraph DP[运行数据平面]
    APIMRT[APIM 运行时网关]
    ORCH[Durable 编排器]
    RULES[确定性规则引擎]
    BUS[Service Bus Sessions]
    LEDGER[SQL/Cosmos 授权账本]
    OUTBOX[Outbox 结算事件]
    SETTLE[结算适配器]
    RECON[对账处理器]
    AGENT[Foundry 助手（仅证据解释）]
  end

  subgraph HP[人工平面]
    OPS[索赔运营台]
    APPROVER[审批任务队列]
    FRAUD[欺诈复核台]
  end

  CFG --> APIMRT
  AUTHZ --> APIMRT
  REL --> APIMRT
  APIMRT --> ORCH
  ORCH --> RULES
  ORCH --> BUS
  BUS --> ORCH
  ORCH --> APPROVER
  ORCH --> FRAUD
  ORCH --> LEDGER
  LEDGER --> OUTBOX
  OUTBOX --> SETTLE
  SETTLE --> RECON
  AGENT --> ORCH
  OPS --> ORCH
```
- 边界说明：
  - APIM 请求处理属于运行数据平面；
  - APIM 的策略/版本/授权治理属于控制平面；
  - `Service Bus` 的消息去重窗口与 `MessageId` 仅是传输层保护，业务付款幂等必须由授权账本业务键保证。

## 11）Mermaid：补件循环、欺诈分支、审批门禁与结算回执流程
```mermaid
flowchart TD
  A[受理索赔] --> B[执行资格与金额规则]
  B -->|缺件| C[发起补件并等待截止]
  C -->|收到补件| D[重跑规则]
  D -->|仍缺件或不合格| T1([终止：转人工跟进，不可授权])
  C -->|超时| T1
  B -->|规则通过| E{疑点信号?}
  D -->|规则通过| E
  E -->|deny| T2([终止：欺诈拒绝，不可授权])
  E -->|clear| F[创建审批任务（对象/版本/金额/有效期）]
  F --> G{审批决策}
  G -->|reject| T3([终止：审批拒绝，不可授权])
  G -->|决策时已过期| T4([终止：审批过期，不可授权])
  G -->|approve 且未过期| H{授权门禁}
  H -->|业务键冲突或重复| T5([终止：人工复核，不新增授权])
  H -->|新授权写入成功| I[仅发送一次结算 outbox 事件]
  I --> J{结算回执}
  J -->|ack=ok| T6([终止：已结算])
  J -->|ack=uncertain 或 none| T7([终止：待人工对账])
```

## 12）量化 Q&A #1：达到多少案件规模才跨过投入盈亏平衡？
- 参数表（`synthetic`，默认 USD）：

| 参数 | 数值 | 单位 | 用途 |
|---|---:|---|---|
| Cases | 42,000 | 案件/月 | 规划吞吐 |
| DuplicateRateReduction | 0.18 | 比例 | 重复返工下降假设 |
| ReworkMinutes | 11 | 分钟/件 | 可避免返工时长 |
| LoadedRatePerHour | 52 | USD/小时 | 综合人力单价 |
| MonthlyIncrementalInvestment | 70,000 | USD/月 | 敏感性场景输入；独立于第 17 节路线总额 |

- 公式：
  - `SavingsPerCase = DuplicateRateReduction * ReworkMinutes / 60 * LoadedRatePerHour = 1.716 USD/件`
  - `MonthlyLaborSavings = Cases * SavingsPerCase = 72,072 USD/月`
  - `BreakEvenCases = ceil(MonthlyIncrementalInvestment / SavingsPerCase) = 40,793 件/月`
- 解释：
  - 在该组假设下，`42,000 > 40,793`，月度节省可覆盖月度增量投入。
  - 该值属于独立敏感性场景，不是由第 17 节路线总额直接推导。

## 13）量化 Q&A #2：审批席位怎么估算？
- 公式：
  - `RequiredSeats = ceil((Cases * ApprovalTouchRate * AvgReviewMinutes) / (WorkingDays * MinutesPerSeatPerDay * TargetUtilization))`
- synthetic 示例：
  - `Cases=42,000`
  - `ApprovalTouchRate=0.22`
  - `AvgReviewMinutes=4.8`
  - `WorkingDays=22`
  - `MinutesPerSeatPerDay=390`
  - `TargetUtilization=0.78`
  - `RequiredSeats = ceil(42000*0.22*4.8/(22*390*0.78)) = ceil(6.6272189) = 7`
- 规划提示：
  - `0.85` 这类利用率阈值应视为规划假设，需通过排队仿真与生产观测确认。

## 14）量化 Q&A #3：欺诈升级阈值如何平衡？
- 公式：
  - `EscalatedCases = Cases * SuspicionRate`
  - `FalsePositiveCost = EscalatedCases * FPShare * ExtraReviewMinutes / 60 * LoadedRate`
- synthetic 示例：
  - `Cases=42,000`
  - `SuspicionRate=0.09`
  - `FPShare=0.37`
  - `ExtraReviewMinutes=7`
  - `LoadedRate=52`
  - `FalsePositiveCost = 42000*0.09*0.37*7/60*52 = 8,484.84 USD/月`
- 边界：
  - 优化目标应是“可控误报工作量”，而非“最大化拦截数量”。

## 15）量化 Q&A #4：业务幂等键可拦截多少重复赔付风险？
- 公式：
  - `ExpectedDuplicateAttempts = Cases * RetryCollisionRate`
  - `BlockedDuplicatePayoutValue = ExpectedDuplicateAttempts * AvgPayout * BlockRate`
- synthetic 示例：
  - `Cases=42,000`
  - `RetryCollisionRate=0.012`
  - `AvgPayout=480`
  - `BlockRate=0.995`
  - `BlockedDuplicatePayoutValue = 42000*0.012*480*0.995 = 240,710.40 USD/月`
- 边界：
  - 仅靠传输层去重不足以保障付款安全，必须做业务键幂等校验。

## 16）量化 Q&A #5：对账不确定性积压如何估算？
- 公式：
  - `UncertainSettlementBacklog = Cases * ReconciliationUncertaintyRate`
  - `ManualReconHours = UncertainSettlementBacklog * MinutesPerCase / 60`
- synthetic 示例：
  - `Cases=42,000`
  - `ReconciliationUncertaintyRate=0.015`
  - `MinutesPerCase=12`
  - `ManualReconHours = 126 小时/月`
- 边界：
  - 当不确定率超过 `2.5%`，应触发集成与流程联动复盘。

## 17）三年 TCO：独立占位式 synthetic 规划表
- 下表是**sealed synthetic planning inputs**，不是供应商报价，也不是实测性能结论。

| 分项（独立 synthetic 占位） | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| 平台/运行时预算占位 | 420,000 | `unknown` | 280,000 | 95,000 |
| 集成人工占位 | 360,000 | 210,000 | 520,000 | 340,000 |
| 运维人工占位 | 390,000 | 270,000 | 510,000 | 620,000 |
| 事故返工占位 | 180,000 | 230,000 | 240,000 | 760,000 |
| **三年合计** | **1,350,000** | **`unknown`** | **1,550,000** | **1,815,000** |

- 披露：
  - 这些分项是独立规划占位，不是本文中可完全复算的供应商报价模型；
  - 不能仅据此宣称某供应商路线“必然更优”。
- Route B 披露：
  - `known_subtotal = 210,000 + 270,000 + 230,000 = 710,000`
  - 最终总额在供应商报价与范围分解确认前保持 `unknown`。
- 对商业平台“中/受限”等比较在本文中属于设计假设，必须由 RFI/POC 证据补全。

## 18）盈亏平衡敏感性示例（供应商无关假设）
- 复用参数：
  - `SavingsPerCase = 1.716 USD/件`
  - `MonthlyIncrementalInvestment = 70,000 USD/月`
  - `BreakEvenCases = 40,793 件/月`
- 边界：
  - `MonthlyIncrementalInvestment = 70,000` 是独立敏感性假设，并非由第 17 节路线总额直接推导；
  - 不能仅凭该值得出“某供应商路线必然优于其他路线”的结论。
- 规划解释：
  - 低于该规模时，更适合分阶段上线或缩小覆盖范围；
  - 高于该规模时，示例敏感性计算显示治理投入更容易被业务量吸收。
- 本节为规划估算，不宣称排队时延或 SLA 的生产实测。

## 19）企业场景 A：全球 OEM 经销商保修网络
- 场景特征：
  - 跨国家、跨经销商、多格式证据输入；
  - 首次受理证据不完整比例高；
  - 客诉回拨 SLA 压力大。
- 关键落地点：
  - 补件等待态与超时升级；
  - 区域化审批路由；
  - 授权账本优先，避免重复放行。

## 20）企业场景 B：汽车金融与延保联动索赔
- 场景特征：
  - OEM 与金融方联合审批；
  - 放款审计责任更严格；
  - 冲正与追账事件更频繁。
- 关键落地点：
  - 分级授权与 maker-checker；
  - 对账与冲正分支一等公民化；
  - 按合同类型隔离审批权限与时效。

## 21）Day-0 启动清单
1. 定义标准索赔状态机与不可变迁移 ID。
2. 定义业务幂等键（`tenant_id` + `claim_id` + `authorization_version`）与传输重放键（`event_id`）。
3. 配置审批提醒、升级与超时策略。
4. 定义补件重试与过期处理机制。
5. 定义疑点分支进入/退出规则。
6. 明确身份角色（Agent、裁定员、审批员、对账员）。
7. 定义 API/事件契约版本治理。
8. 统一关键观测字段（状态、时延、重试、补偿）。
9. 执行重放与重复事件故障注入测试。
10. 发布“禁止自主赔付”控制声明。

## 22）Day-2 运维清单
1. 每周复盘超时与升级分布。
2. 每月审计重复事件拦截有效性。
3. 按区域和金额带重平衡审批队列。
4. 复盘欺诈误报工作量与阈值效果。
5. 季度重算 TCO 与人力假设。
6. 校验规则版本迁移对在途案件影响。
7. 追踪对账不确定性趋势与根因。
8. 合规窗口前执行审计链完整性检查。
9. 定期演练补偿/冲正故障场景。
10. 权限矩阵变化后同步更新策略门禁。

## 23）离线 dry-run Demo（业务幂等 + 行为断言，纯标准库）
```python
from dataclasses import dataclass
from datetime import datetime, timedelta
from typing import Literal

@dataclass(frozen=True)
class ClaimEvent:
    tenant_id: str
    claim_id: str
    authorization_version: str
    contract_id: str
    rule_version: str
    event_id: str
    action: str
    amount_cents: int
    approval_expiry: datetime
    approved: bool | None
    settlement_ack: str | None

class ClaimEngine:
    def __init__(self) -> None:
        self.seen_events: set[tuple[str, str]] = set()
        self.business_auth: dict[tuple[str, str, str], dict[str, object]] = {}
        self.audit: list[tuple[str, str]] = []
        self.outbox_dispatch_count = 0

    @staticmethod
    def _business_key(e: ClaimEvent) -> tuple[str, str, str]:
        return (e.tenant_id, e.claim_id, e.authorization_version)

    @staticmethod
    def _fingerprint(e: ClaimEvent) -> tuple[str, int, str]:
        return (e.contract_id, e.amount_cents, e.rule_version)

    def handle(self, e: ClaimEvent, now: datetime) -> str:
        if e.action != "authorize":
            self.audit.append((e.claim_id, "invalid_action"))
            return "invalid_action"
        if isinstance(e.amount_cents, bool) or not isinstance(e.amount_cents, int):
            self.audit.append((e.claim_id, "invalid_amount_type"))
            return "invalid_amount_type"
        if e.amount_cents <= 0:
            self.audit.append((e.claim_id, "invalid_amount_value"))
            return "invalid_amount_value"
        if e.approved is not None and type(e.approved) is not bool:
            self.audit.append((e.claim_id, "invalid_approved_type"))
            return "invalid_approved_type"
        tenant_event_key = (e.tenant_id, e.event_id)
        if tenant_event_key in self.seen_events:
            self.audit.append((e.claim_id, "duplicate_event_replay_ignored"))
            return "duplicate_event_replay_ignored"
        self.seen_events.add(tenant_event_key)
        if e.settlement_ack not in {None, "ok", "uncertain"}:
            self.audit.append((e.claim_id, "invalid_settlement_ack"))
            return "invalid_settlement_ack"

        key = self._business_key(e)
        fp = self._fingerprint(e)
        existing = self.business_auth.get(key)
        if existing is not None:
            old_fp = existing["fingerprint"]
            old_status = existing["status"]
            if old_fp != fp:
                self.audit.append((e.claim_id, "business_conflict_manual_review"))
                return "business_conflict_manual_review"
            if old_status == "authorized_pending_reconciliation" and e.settlement_ack == "ok":
                existing["status"] = "authorized_and_settled"
                self.audit.append((e.claim_id, "reconciliation_confirmed_settled"))
                return "reconciliation_confirmed_settled"
            if old_status == "authorized_pending_reconciliation" and e.settlement_ack in {None, "uncertain"}:
                self.audit.append((e.claim_id, "reconciliation_still_pending_manual"))
                return "reconciliation_still_pending_manual"
            self.audit.append((e.claim_id, "duplicate_business_authorization_blocked"))
            return "duplicate_business_authorization_blocked"

        if e.approved is False:
            self.audit.append((e.claim_id, "rejected_manual_followup"))
            return "rejected_manual_followup"
        if e.approved is None:
            self.audit.append((e.claim_id, "pending_human_approval"))
            return "pending_human_approval"
        if now >= e.approval_expiry:
            self.audit.append((e.claim_id, "approval_expired_manual_followup"))
            return "approval_expired_manual_followup"

        status: Literal["authorized_and_settled", "authorized_pending_reconciliation"]
        if e.settlement_ack == "ok":
            status = "authorized_and_settled"
        else:
            status = "authorized_pending_reconciliation"
        self.business_auth[key] = {"fingerprint": fp, "status": status, "authorization_count": 1}
        self.outbox_dispatch_count += 1
        if status == "authorized_and_settled":
            self.audit.append((e.claim_id, "authorized_and_settled"))
            return "authorized_and_settled"
        self.audit.append((e.claim_id, "authorized_pending_reconciliation"))
        return "authorized_pending_reconciliation"

if __name__ == "__main__":
    now = datetime(2026, 12, 22, 1, 0, 0)
    engine = ClaimEngine()
    base = dict(contract_id="CTR-1", rule_version="r5")

    cases = [
        ("approved_ok", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TEST", authorization_version="v1", event_id="evt-a", action="authorize", amount_cents=54000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "authorized_and_settled"),
        ("cross_tenant_same_event_id", ClaimEvent(tenant_id="tenant-b", **base, claim_id="CLM-B-1", authorization_version="v1", event_id="evt-a", action="authorize", amount_cents=45000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "authorized_and_settled"),
        ("rejected", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-REJ", authorization_version="v1", event_id="evt-b", action="authorize", amount_cents=78000, approval_expiry=now + timedelta(minutes=10), approved=False, settlement_ack=None), "rejected_manual_followup"),
        ("expired_at_now", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-EXP", authorization_version="v1", event_id="evt-c", action="authorize", amount_cents=62000, approval_expiry=now, approved=True, settlement_ack="ok"), "approval_expired_manual_followup"),
        ("same_event_replay", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TEST", authorization_version="v1", event_id="evt-a", action="authorize", amount_cents=54000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "duplicate_event_replay_ignored"),
        ("same_business_new_event", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TEST", authorization_version="v1", event_id="evt-d", action="authorize", amount_cents=54000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "duplicate_business_authorization_blocked"),
        ("business_conflict_amount", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TEST", authorization_version="v1", event_id="evt-e", action="authorize", amount_cents=54100, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "business_conflict_manual_review"),
        ("no_ack", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-NACK", authorization_version="v2", event_id="evt-f", action="authorize", amount_cents=91000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack=None), "authorized_pending_reconciliation"),
        ("uncertain_ack", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-UNS", authorization_version="v3", event_id="evt-g", action="authorize", amount_cents=93000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="uncertain"), "authorized_pending_reconciliation"),
        ("pending_uncertain_followup", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-NACK", authorization_version="v2", event_id="evt-j", action="authorize", amount_cents=91000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="uncertain"), "reconciliation_still_pending_manual"),
        ("pending_to_settled_ack_update_after_expiry", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-NACK", authorization_version="v2", event_id="evt-i", action="authorize", amount_cents=91000, approval_expiry=now - timedelta(minutes=1), approved=True, settlement_ack="ok"), "reconciliation_confirmed_settled"),
        ("post_settled_followup", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-NACK", authorization_version="v2", event_id="evt-m", action="authorize", amount_cents=91000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="uncertain"), "duplicate_business_authorization_blocked"),
        ("invalid_action", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-BAD", authorization_version="v4", event_id="evt-h", action="noop", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "invalid_action"),
        ("invalid_approved_type", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TYPE", authorization_version="v5", event_id="evt-k", action="authorize", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved="false", settlement_ack="ok"), "invalid_approved_type"),
        ("invalid_approved_int_zero", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TYPE2", authorization_version="v5", event_id="evt-k2", action="authorize", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved=0, settlement_ack="ok"), "invalid_approved_type"),
        ("invalid_approved_int_one", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TYPE3", authorization_version="v5", event_id="evt-k3", action="authorize", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved=1, settlement_ack="ok"), "invalid_approved_type"),
        ("invalid_approved_float_zero", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TYPE4", authorization_version="v5", event_id="evt-k4", action="authorize", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved=0.0, settlement_ack="ok"), "invalid_approved_type"),
        ("invalid_approved_float_one", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-TYPE5", authorization_version="v5", event_id="evt-k5", action="authorize", amount_cents=1000, approval_expiry=now + timedelta(minutes=10), approved=1.0, settlement_ack="ok"), "invalid_approved_type"),
        ("invalid_amount_type", ClaimEvent(tenant_id="tenant-a", **base, claim_id="CLM-AMT", authorization_version="v6", event_id="evt-l", action="authorize", amount_cents=0.1, approval_expiry=now + timedelta(minutes=10), approved=True, settlement_ack="ok"), "invalid_amount_type"),
    ]

    for label, event, expected in cases:
        result = engine.handle(event, now)
        print(label, result)
        assert result == expected, f"{label}: expected {expected}, got {result}"

    assert len(engine.business_auth) == 4, f"expected 4 business authorizations, got {len(engine.business_auth)}"
    assert engine.outbox_dispatch_count == 4, f"expected 4 outbox dispatches, got {engine.outbox_dispatch_count}"
    nack_key = ("tenant-a", "CLM-NACK", "v2")
    assert engine.business_auth[nack_key]["status"] == "authorized_and_settled"
    print("business_authorizations", len(engine.business_auth))
    print("outbox_dispatch_count", engine.outbox_dispatch_count)
    print("audit_rows", len(engine.audit))
```
- 工程边界说明：
  - 内存 set/dict 仅用于离线演示，不具备崩溃持久性和并发原子性。
  - 生产环境需依赖持久唯一约束、事务 outbox、下游业务幂等与对账闭环。
  - 示例不执行真实付款，不做云调用。

## 24）Service Bus SDK 适配边界示例（离线可测，不发送真实消息）
```python
from dataclasses import dataclass
import json
from typing import Any, Protocol

@dataclass(frozen=True)
class OutboxRecord:
    tenant_id: str
    claim_id: str
    authorization_version: str
    event_id: str
    payload_json: str

class MessageFactory(Protocol):
    def __call__(self, *, body: str, message_id: str, session_id: str, application_properties: dict[str, str]) -> Any: ...

def bind_azure_service_bus_message_factory() -> MessageFactory:
    from azure.servicebus import ServiceBusMessage
    return ServiceBusMessage

def _compact_id(parts: list[str]) -> str:
    return json.dumps(parts, ensure_ascii=True, separators=(",", ":"))

def build_service_bus_message(rec: OutboxRecord, message_factory: MessageFactory) -> Any:
    transport_message_id = _compact_id([rec.tenant_id, rec.event_id])
    session_id = _compact_id([rec.tenant_id, rec.claim_id, rec.authorization_version])
    if len(transport_message_id) > 128:
        raise ValueError("message_id_too_long")
    if len(session_id) > 128:
        raise ValueError("session_id_too_long")
    return message_factory(
        body=rec.payload_json,
        message_id=transport_message_id,           # 传输层重放标识（tenant 级限定、无歧义）
        session_id=session_id,                     # 仅在该 session_id 内保证顺序
        application_properties={"business_id": session_id},
    )

if __name__ == "__main__":
    captured: dict[str, Any] = {}
    call_count = {"n": 0}
    def fake_factory(**kwargs: Any) -> dict[str, Any]:
        call_count["n"] += 1
        captured.update(kwargs)
        return {"mock": True, **kwargs}

    record = OutboxRecord("tenant-a", "CLM-100", "v3", "evt-900", "{\"amount\":54000}")
    _msg = build_service_bus_message(record, fake_factory)
    assert captured["message_id"] == "[\"tenant-a\",\"evt-900\"]"
    assert captured["session_id"] == "[\"tenant-a\",\"CLM-100\",\"v3\"]"
    assert captured["application_properties"]["business_id"] == "[\"tenant-a\",\"CLM-100\",\"v3\"]"
    assert captured["body"] == "{\"amount\":54000}"
    same_tenant_same_event = build_service_bus_message(OutboxRecord("tenant-a", "CLM-200", "v1", "evt-900", "{\"amount\":1}"), fake_factory)["message_id"]
    other_tenant_same_event = build_service_bus_message(OutboxRecord("tenant-b", "CLM-200", "v1", "evt-900", "{\"amount\":1}"), fake_factory)["message_id"]
    assert same_tenant_same_event == "[\"tenant-a\",\"evt-900\"]"
    assert other_tenant_same_event == "[\"tenant-b\",\"evt-900\"]"
    assert same_tenant_same_event != other_tenant_same_event

    collision_a = build_service_bus_message(OutboxRecord("a:b", "CLM-X", "v1", "d", "{\"amount\":1}"), fake_factory)["message_id"]
    collision_b = build_service_bus_message(OutboxRecord("a", "CLM-X", "v1", "b:d", "{\"amount\":1}"), fake_factory)["message_id"]
    assert collision_a != collision_b

    before_invalid = call_count["n"]
    try:
        build_service_bus_message(OutboxRecord("t"*100, "CLM-L", "v1", "e"*100, "{\"amount\":1}"), fake_factory)
        raise AssertionError("expected message_id_too_long")
    except ValueError as ex:
        assert str(ex) == "message_id_too_long"
    assert call_count["n"] == before_invalid

    before_invalid = call_count["n"]
    try:
        build_service_bus_message(OutboxRecord("tenant-a", "C"*120, "V"*20, "evt-z", "{\"amount\":1}"), fake_factory)
        raise AssertionError("expected session_id_too_long")
    except ValueError as ex:
        assert str(ex) == "session_id_too_long"
    assert call_count["n"] == before_invalid
    print("sdk_adapter_mock_call_ok")

# Session 顺序仅限单一 session_id，不代表跨服务/跨版本业务防重。
# 本示例离线不调用 bind_azure_service_bus_message_factory，也不执行真实云发送。
```

## 25）学习入口与来源核验边界
- H5 学习入口（可点击）：[Selector workbench](../../workshops/azure-agent-infra/selector.html)
- 该入口是通用架构学习台，尚未实现保修业务专用参数交互。

- 于 **2026-12-22（BJT）** 查阅公开文档：
  1. Foundry Agent Service 概览  
     `https://learn.microsoft.com/en-us/azure/foundry/agents/overview`
  2. Durable Functions 概览  
     `https://learn.microsoft.com/en-us/azure/durable-task/durable-functions/durable-functions-overview`
  3. Service Bus 重复检测  
     `https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection`
  4. Azure AI Search RBAC  
     `https://learn.microsoft.com/en-us/azure/search/search-security-rbac`
  5. AI Gateway 与 APIM service 边界  
     `https://learn.microsoft.com/en-us/azure/ai-gateway/overview`  
     `https://learn.microsoft.com/en-us/azure/ai-gateway/compare-api-management-service`
  6. APIM 网络与 private endpoint 范围  
     `https://learn.microsoft.com/en-us/azure/api-management/virtual-network-concepts`  
     `https://learn.microsoft.com/en-us/azure/api-management/private-endpoint`
  7. Temporal workflow execution 官方文档（历史重放、Activities、Signals）  
     `https://docs.temporal.io/workflow-execution`
  8. Tavant 保修 URL 重定向目标  
     `https://tavant.com/wp-content/uploads/2023/12/Tavant_Aftermarket_TU_Automotive_Warranty_4.0-1.pdf`  
     （本轮仅可读取 PDF 原始字节，未完成文本级能力核验，详细能力映射保持未核实）
  9. Pega 汽车页面  
     `https://www.pega.com/industries/manufacturing/automotive`  
     （可支撑制造/汽车/售后流程定位，不足以单独证明赔付幂等与回放语义）

- 范围边界：
  - 本文是规划选型文档，不是部署验收报告；
  - 本轮未创建任何云资源；
  - 未执行真实赔付交易；
  - 本文数字不应解释为生产实测遥测。
