# 企业跨系统 DSAR（访问导出/删除申请）编排选型 FAQ：Route A（`Foundry` 只读摘要 + `Durable Functions`/`Logic Apps` 编排 + `Entra ID` 身份绑定 + 可替换 metadata discovery adapter + 各源执行器）vs Route B（`OneTrust`/`BigID`）vs Route C（`Temporal` + `OPA` + 自建连接器）vs Route D（邮件/表格转发）

> 🌐 **Language / 语言切换**: **[🇨🇳 中文版（当前）](enterprise-dsar-cross-system-request-orchestration-foundry-durable-purview-vs-onetrust-bigid-vs-temporal-opa-selection-faq.md)** | **[🇬🇧 English](enterprise-dsar-cross-system-request-orchestration-foundry-durable-purview-vs-onetrust-bigid-vs-temporal-opa-selection-faq.en.md)** | **[📚 返回目录](README.md)**

## 1）执行摘要
- 本文面向企业级 **数据主体权利请求**（DSAR/DSR）全生命周期编排：访问导出、删除申请、纠正协作。
- 核心约束：这不是“自动删库器”。法律依据与隐私审批必须通过人工/策略门禁，不允许模型自主不可逆删除。
- 在本文 synthetic 规划包络下，若组织已具备 Azure 身份与治理基础，Route A 通常是可落地基线。
- Route B（`OneTrust`/`BigID`）在商业隐私工作流场景可能更快起步，但能力深度与报价分项在 RFI/POC 前保持 `unknown`。
- Route C（`Temporal + OPA + 自建连接器`）适合平台工程能力成熟并能长期承担连接器维护的团队。
- Route D（邮件/表格流转）仅可短期过渡，不宜作为受监管生产方案。

## 2）范围与硬边界
- 本 FAQ 讨论请求编排、状态门禁、逐源执行与证据回执，不讨论“自动法律判定”。
- 主体身份未核实前，不可触达敏感源数据检索。
- legal hold / 保留策略冲突时，删除必须阻断并进入法律/隐私审批队列。
- 访问导出与擦除应分离处理，不可混为单一成功状态。
- 任一源 `timeout` / `unknown` / `failed` 时，不得把整单请求写成 `completed`。
- 撤销请求或策略版本变化后，必须重做身份与策略校验。
- 法律时限应作为法务确认的政策输入，不把单一“30天”泛化为所有法域硬性定律。

## 3）标准 DSAR 生命周期
1. 请求受理与意图归一化（导出/删除/纠正）。
2. 主体身份核实与用途绑定。
3. 保留策略与 legal hold 冲突检查。
4. 影响源发现与动作映射。
5. 各源执行（导出/删除/不动作/人工）。
6. 收集逐源回执与证据链。
7. 聚合状态判定（completed / partial / blocked / expired）。
8. 输出可审计响应包并结案。

## 4）控制平面与数据平面职责边界
- **控制平面**：
  - 身份核验策略、用途绑定规则（`Entra ID`）。
  - hold 优先级、保留例外、审批授权矩阵策略。
  - 编排定义与连接器契约版本治理。
- **运行数据平面**：
  - 请求编排引擎（`Durable Functions`/`Logic Apps`/`Temporal`）。
  - 事件重试与传输（`Service Bus` 或等价总线）。
  - 请求权威状态库与证据账本。
  - 各业务源执行器（CRM/工单/HRIS/SaaS）。
  - 元数据发现适配器（可接 Purview 安全/合规能力与存量目录）仅用于发现与分类，不等于“万能删除执行器”。
- **人工法律平面**：
  - 法务/隐私审批队列。
  - 冲突例外处理与最终责任确认。

## 5）12 维四路线同口径对比矩阵
- **商业平台证据边界（RFI/POC 前未核实）**：Route B 描述为设计期假设与公开定位摘要，不视作本场景能力实证结论。

| 维度 | Route A：Foundry + Durable/Logic + Entra + metadata discovery adapter + 各源执行器 | Route B：OneTrust/BigID | Route C：Temporal + OPA + 自建连接器 | Route D：邮件/表格转发 |
|---|---|---|---|---|
| 1. 先验身份门禁 | 强，编排显式前置 | 中强，模板能力依产品版本 | 强（需工程落地） | 弱 |
| 2. hold/保留冲突处理 | 强，独立阻断分支 | 中强，依产品策略模型 | 强（OPA可控） | 弱 |
| 3. 逐源回执完整性 | 强，事件与状态可追溯 | 中，报表深度依产品 | 强（需契约约束） | 弱 |
| 4. partial 语义稳定性 | 强，聚合状态明确 | 中 | 强 | 弱 |
| 5. 防重与重放控制 | 强，业务键与事件键分离 | 中，依实现细节 | 强（工程实现） | 弱 |
| 6. 源扩展灵活性 | 强，适配器模式 | 中，受产品边界约束 | 强 | 弱 |
| 7. 合规审计证据 | 强，链路完整 | 中强 | 强 | 弱 |
| 8. 运维复杂度 | 中 | 低中 | 高 | 中高（隐形人力） |
| 9. 成本透明度 | 高（云计量） | `unknown`（报价驱动） | 中高（自建可计量） | 低（人力黑箱） |
| 10. 首次落地速度 | 中 | 高（套件加速） | 中低 | 中（质量低） |
| 11. 法规适配弹性 | 强，策略版本可管控 | 中强 | 强（需治理投入） | 弱 |
| 12. 最佳适配 | Azure 治理成熟企业 | 偏商业套件组织 | 平台工程导向组织 | 仅短期过渡 |

## 6）Route A 参考画像
- Foundry 仅用于只读证据分类与摘要，不执行不可逆动作。
- Durable/Logic 负责编排终态、等待态、冲突态和证据回执聚合。
- Entra 负责请求者身份绑定与策略上下文。
- metadata discovery adapter 负责发现与分类辅助；绿色新建不依赖新建 Purview Data Map 账户，已有 Data Map 仅作为存量过渡并遵循迁移窗口；实际删除/导出动作仍由各源执行器承担。
- 价值点：
  - 生命周期可审计。
  - 冲突分支可终止且不可“漏执行”。
  - 易与企业既有 Azure 治理栈对齐。

## 7）Route B 参考画像（商业隐私工作流）
- 公开定位通常覆盖 DSR 工作流、审计与报表能力。
- 待核实项（RFI/POC）：
  - 针对本企业源清单的连接器深度与可维护性；
  - 删除动作语义与异常补偿策略；
  - 分层报价与实施边界（保持 `unknown` 直到合同确认）。
- 建议：未知项显式标注，不据营销文案做能力定论。

## 8）Route C 参考画像（自建耐久编排 + 策略引擎）
- `Temporal` 提供耐久编排与回放语义。
- `OPA` 负责策略决策（hold 优先级、删除允许条件）。
- 自建连接器覆盖多业务源执行动作。
- 代价：长期连接器维护与运维治理负担显著。

## 9）Route D 反模式画像
- 通过邮件和表格传递请求，状态一致性弱且审计链碎片化。
- 常见风险：
  - 身份核验与用途绑定不一致；
  - hold 冲突靠人工记忆处理；
  - 部分源失败却误报整单完成。

## 10）Mermaid：端到端架构边界图（请求计划先行，动作执行后置）
```mermaid
flowchart LR
  subgraph CP[控制平面]
    P[政策库: hold/保留/审批矩阵]
    RP[服务端请求计划库: 主体/用途/操作/policy版本/源清单]
    V[编排与连接器版本治理]
  end

  subgraph DP[运行数据平面]
    G[入口网关与请求归一化]
    H[服务端门禁: 主体/用途/审批/版本/hold]
    O[Durable/Logic 编排运行时]
    S[逐源状态账本 + 证据账本]
    D[Metadata discovery adapter]
    W[源动作 worker-side gate: 主体/用途/审批/撤销/hold]
    X[源动作执行器: CRM/客服/HRIS/SaaS]
    R[逐源回执聚合器]
    E[访问导出包受控暂存区]
    A["Foundry 助手（只读摘要）"]
  end

  subgraph HP[人工法律平面]
    L[法务审批队列]
    PR[隐私运营审批队列]
  end

  P --> H
  RP --> H
  V --> O
  G --> H
  H -->|通过| O
  H -->|拒绝| S
  O --> D
  O --> W
  W --> X
  X --> R
  R --> S
  O --> S
  O --> E
  O --> L
  O --> PR
  A --> O
```

## 11）Mermaid：终止态/等待态明确流程图（与最终状态机一致）
```mermaid
flowchart TD
  A[请求进入] --> B[加载服务端请求计划并校验主体/用途/审批]
  B -->|无计划或审批缺失| T1([终止: blocked_unapproved_plan])
  B -->|通过| C[校验撤销/过期/policy版本]
  C -->|失败| T2([终止: revoked_or_policy_mismatch_or_expired])
  C -->|通过| D{操作类型}
  D -->|erase| E[删除前 hold/保留冲突门禁]
  E -->|冲突| T3([终止: blocked_legal_hold_conflict])
  E -->|通过| F[按 expected_sources 派发源动作命令]
  D -->|access_export| F
  F --> G[接收逐源回执并更新状态账本]
  G --> H{expected_sources 是否全部 ok}
  H -->|否| W[[等待后续受信回执更新]]
  W --> G
  H -->|是 + access_export| J[进入 ready_for_delivery 并受控暂存导出包]
  J --> K{交付复核通过?}
  K -->|Pass| T4([终止: completed_access_export])
  K -->|Fail| T7([终止: delivery_blocked_*_manual_review])
  H -->|是 + erase| T5([终止: completed_erase])
  W -->|请求撤销| T6([终止: revoked_after_partial])
  T6 -.说明.-> N[已生效动作不可自动逆转]
```

## 12）量化 Q&A #1：每月请求量到多少适合独立编排通道？
| 参数 | 数值 | 单位 | 类型 |
|---|---:|---|---|
| RequestsPerMonth | 18,000 | 请求/月 | synthetic |
| ManualMinutesSavedPerRequest | 7.5 | 分钟/请求 | synthetic |
| LoadedRatePerHour | 58 | USD/小时 | synthetic |
| MonthlyProgramIncrement | 82,000 | USD/月 | synthetic 敏感性输入 |

- 公式：
  - `SavingsPerRequest = ManualMinutesSavedPerRequest / 60 * LoadedRatePerHour = 7.25 USD`
  - `MonthlySavings = RequestsPerMonth * SavingsPerRequest = 130,500 USD`
  - `BreakEvenRequests = ceil(MonthlyProgramIncrement / SavingsPerRequest) = 11,311 请求/月`
- 解释：
  - 在该组输入下，`18,000` 超过盈亏平衡量。
  - `MonthlyProgramIncrement` 为独立敏感性场景值，不直接由第 17 节路线总额推导。

## 13）量化 Q&A #2：隐私运营审批席位如何估算？
- 公式：
  - `RequiredSeats = ceil((RequestsPerMonth * HumanTouchRate * AvgReviewMinutes) / (WorkingDays * MinutesPerSeatPerDay * UtilizationCap))`
- synthetic 示例：
  - `RequestsPerMonth=18,000`
  - `HumanTouchRate=0.28`
  - `AvgReviewMinutes=6.2`
  - `WorkingDays=22`
  - `MinutesPerSeatPerDay=390`
  - `UtilizationCap=0.78`
  - `RequiredSeats = ceil(18000*0.28*6.2/(22*390*0.78)) = ceil(4.669176976869...) = 5`

## 14）量化 Q&A #3：hold 冲突审查工作量有多大？
- 公式：
  - `HoldConflictCases = RequestsPerMonth * HoldConflictRate`
  - `HoldReviewHours = HoldConflictCases * HoldReviewMinutes / 60`
- synthetic 示例：
  - `RequestsPerMonth=18,000`
  - `HoldConflictRate=0.11`
  - `HoldReviewMinutes=14`
  - `HoldReviewHours = 18,000 * 0.11 * 14 / 60 = 462.0 小时/月`

## 15）量化 Q&A #4：源不稳定时 partial 完成占比怎么估算？
- 公式：
  - `PartialRequests = RequestsPerMonth * PartialRate`
  - `FollowupHours = PartialRequests * FollowupMinutes / 60`
- synthetic 示例：
  - `RequestsPerMonth=18,000`
  - `PartialRate=0.09`
  - `FollowupMinutes=11`
  - `FollowupHours = 18,000 * 0.09 * 11 / 60 = 297.0 小时/月`

## 16）量化 Q&A #5：幂等键抑制重复执行的规模如何？
- 公式：
  - `DuplicateAttempts = RequestsPerMonth * ReplayCollisionRate`
  - `BlockedDuplicateActions = DuplicateAttempts * BlockRate`
- synthetic 示例：
  - `RequestsPerMonth=18,000`
  - `ReplayCollisionRate=0.017`
  - `BlockRate=0.996`
  - `BlockedDuplicateActions = 18,000 * 0.017 * 0.996 = 304.776 次/月`

## 17）三年 TCO（独立占位式 synthetic 规划）
- 以下为 synthetic 规划占位，不是供应商报价，也不是生产实测遥测。

| 分项（独立 synthetic 占位） | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| 平台/运行时预算占位 | 510,000 | `unknown` | 360,000 | 120,000 |
| 集成人工占位 | 420,000 | 260,000 | 610,000 | 410,000 |
| 运维人工占位 | 450,000 | 320,000 | 640,000 | 790,000 |
| 事故返工占位 | 210,000 | 280,000 | 310,000 | 980,000 |
| **三年合计** | **1,590,000** | **`unknown`** | **1,920,000** | **2,300,000** |

- 披露：
  - Route B 报价未实锤前维持 `unknown`；
  - 不可仅凭占位数值断言供应商优劣。

## 18）ROI 与成本比较的边界说明
- 需显式区分两类输入：
  - 第 12 节是敏感性参数场景；
  - 第 17 节是独立成本占位。
- 若未完成法务/财务口径对齐，不应把两者拼接为单一“确定性 ROI 模型”。

## 19）企业场景 A：B2C 平台用户权利请求
- 特征：
  - 跨 CRM、客服、营销系统请求量高；
  - 身份不匹配尝试频繁；
  - 对时限与证据包要求严格。
- 重点：
  - 身份先于数据；
  - 逐源回执；
  - partial 透明披露。

## 20）企业场景 B：员工与外包人员数据请求
- 特征：
  - HRIS、ITSM、协作系统身份交叠；
  - hold 冲突较常见；
  - 访问导出与删除适用规则不同。
- 重点：
  - hold 冲突阻断分支；
  - 导出/擦除分轨；
  - 版本变更重校验。

## 21）Day-0 启动清单
1. 定义标准请求状态与终止条件。
2. 定义主体核验证据模型。
3. 定义 hold 优先级与保留冲突门禁。
4. 定义逐源动作契约与回执结构。
5. 定义业务幂等键（tenant/request/source/policy_version）。
6. 定义撤销与策略变更重校验流程。
7. 定义 partial 响应包格式。
8. 定义必备观测字段。
9. 运行重放与重复事件故障注入。
10. 发布“禁止自主不可逆删除”控制声明。

## 22）Day-2 运维清单
1. 每周复盘未核实身份拦截趋势。
2. 每周复盘 hold 冲突积压与 SLA 风险。
3. 每月按源分析 partial 根因。
4. 每月审计幂等抑制效果。
5. 季度复算 synthetic 假设并对照观测值。
6. 源 API 变更后复核连接器契约。
7. 定期重跑撤销/策略变更演练。
8. 结案前复核证据包完整性。
9. 调整 timeout 与重试预算。
10. 法务政策更新后同步授权矩阵。

## 23）离线 dry-run Demo（最小可信请求计划 + 逐源状态机 + 公式断言）
```python
from dataclasses import dataclass
from datetime import datetime, timedelta
from decimal import Decimal, ROUND_CEILING, getcontext
import json
from typing import Literal

getcontext().prec = 50
ALLOWED_OPERATIONS = {"access_export", "erase"}
ALLOWED_RECEIPT_STATUS = {"ok", "timeout", "failed", "unknown"}

@dataclass(frozen=True)
class RequestPlan:
    tenant_id: str
    request_id: str
    operation: str
    approved_policy_version: str
    expected_sources: tuple[str, ...]
    identity_verified: bool
    purpose_bound: bool
    legal_privacy_approved: bool
    legal_hold_conflict: bool
    revoked: bool
    expires_at: datetime

@dataclass(frozen=True)
class DSAREvent:
    tenant_id: str
    request_id: str
    event_id: str
    operation: str
    policy_version: str
    source_receipts: dict[str, str]

class DSAREngine:
    def __init__(self) -> None:
        self.plans: dict[tuple[str, str, str], RequestPlan] = {}
        self.source_state: dict[tuple[str, str, str], dict[str, str]] = {}
        self.ready_for_delivery: set[tuple[str, str, str]] = set()
        self.completed_requests: set[tuple[str, str, str]] = set()
        self.seen_events: set[tuple[str, str]] = set()
        self.dispatched_commands: set[str] = set()
        self.audit: list[tuple[str, str]] = []
        self.outbox: list[tuple[str, str, str, str]] = []
        self.queued_command_count = 0

    @staticmethod
    def _request_key(tenant_id: str, request_id: str, operation: str) -> tuple[str, str, str]:
        return (tenant_id, request_id, operation)

    @staticmethod
    def _is_strict_bool(value: object) -> bool:
        return type(value) is bool

    def register_plan(self, plan: RequestPlan) -> None:
        if plan.operation not in ALLOWED_OPERATIONS:
            raise ValueError("invalid_plan_operation")
        for field_name in ("identity_verified", "purpose_bound", "legal_privacy_approved", "legal_hold_conflict", "revoked"):
            if not self._is_strict_bool(getattr(plan, field_name)):
                raise ValueError(f"invalid_{field_name}_type")
        if not plan.expected_sources or any((not isinstance(s, str) or not s.strip()) for s in plan.expected_sources):
            raise ValueError("invalid_expected_sources")

        key = self._request_key(plan.tenant_id, plan.request_id, plan.operation)
        existing = self.plans.get(key)
        if existing is None:
            self.plans[key] = plan
            self.source_state[key] = {source: "pending" for source in plan.expected_sources}
            return
        if existing == plan:
            return
        raise ValueError("conflicting_plan_update_requires_manual_review")

    def _validate_event_shape(self, e: DSAREvent) -> str | None:
        if not isinstance(e.operation, str):
            return "invalid_operation_type"
        if e.operation not in ALLOWED_OPERATIONS:
            return "invalid_operation"
        if not isinstance(e.event_id, str) or not e.event_id.strip():
            return "invalid_event_id_type"
        if not isinstance(e.policy_version, str) or not e.policy_version.strip():
            return "invalid_policy_version_type"
        if not isinstance(e.source_receipts, dict):
            return "invalid_source_receipts_shape"
        for source, status in e.source_receipts.items():
            if not isinstance(source, str) or not source.strip():
                return "invalid_source_key"
            if not isinstance(status, str):
                return "invalid_receipt_status_type"
            if status not in ALLOWED_RECEIPT_STATUS:
                return "invalid_receipt_status"
        return None

    @staticmethod
    def _command_id(tenant_id: str, request_id: str, operation: str, source: str) -> str:
        value = json.dumps([tenant_id, request_id, source, operation, "cmd-v1"], ensure_ascii=True, separators=(",", ":"))
        if len(value) > 128:
            raise ValueError("command_id_too_long")
        return value

    @staticmethod
    def _worker_gate(plan: RequestPlan, now: datetime) -> str | None:
        if now >= plan.expires_at:
            return "worker_gate_expired_request"
        if plan.revoked:
            return "worker_gate_revoked_request"
        if not plan.identity_verified or not plan.purpose_bound or not plan.legal_privacy_approved:
            return "worker_gate_blocked_unapproved_plan"
        if plan.operation == "erase" and plan.legal_hold_conflict:
            return "worker_gate_blocked_legal_hold_conflict"
        return None

    def _prevalidate_fanout_command_ids(self, plan: RequestPlan) -> list[tuple[str, str]]:
        return [
            (source, self._command_id(plan.tenant_id, plan.request_id, plan.operation, source))
            for source in plan.expected_sources
        ]

    def _dispatch_once(self, plan: RequestPlan, command_pairs: list[tuple[str, str]]) -> None:
        for source, command_id in command_pairs:
            if command_id in self.dispatched_commands:
                continue
            self.dispatched_commands.add(command_id)
            self.outbox.append((plan.tenant_id, plan.request_id, source, command_id))
            self.queued_command_count += 1

    def process(self, e: DSAREvent, now: datetime) -> str:
        shape_error = self._validate_event_shape(e)
        if shape_error:
            self.audit.append((e.request_id, shape_error))
            return shape_error

        key = self._request_key(e.tenant_id, e.request_id, e.operation)
        plan = self.plans.get(key)
        if plan is None:
            other_ops = [k for k in self.plans.keys() if k[0] == e.tenant_id and k[1] == e.request_id and k[2] != e.operation]
            reason = "operation_conflict" if other_ops else "blocked_unapproved_plan"
            self.audit.append((e.request_id, reason))
            return reason
        if key in self.completed_requests:
            self.audit.append((e.request_id, "request_already_completed"))
            return "request_already_completed"

        if e.policy_version != plan.approved_policy_version:
            self.audit.append((e.request_id, "policy_version_conflict"))
            return "policy_version_conflict"
        if now >= plan.expires_at:
            self.audit.append((e.request_id, "expired_request"))
            return "expired_request"
        if plan.revoked:
            self.audit.append((e.request_id, "revoked_request"))
            return "revoked_request"
        if not plan.identity_verified or not plan.purpose_bound or not plan.legal_privacy_approved:
            self.audit.append((e.request_id, "blocked_unapproved_plan"))
            return "blocked_unapproved_plan"
        if plan.operation == "erase" and plan.legal_hold_conflict:
            self.audit.append((e.request_id, "blocked_legal_hold_conflict"))
            return "blocked_legal_hold_conflict"

        state = self.source_state[key]
        for source in e.source_receipts.keys():
            if source not in state:
                self.audit.append((e.request_id, "invalid_receipt_source_scope"))
                return "invalid_receipt_source_scope"

        try:
            command_pairs = self._prevalidate_fanout_command_ids(plan)
        except ValueError as ex:
            self.audit.append((e.request_id, str(ex)))
            return str(ex)

        tenant_event = (e.tenant_id, e.event_id)
        if tenant_event in self.seen_events:
            self.audit.append((e.request_id, "duplicate_event_replay_ignored"))
            return "duplicate_event_replay_ignored"
        self.seen_events.add(tenant_event)

        worker_gate_error = self._worker_gate(plan, now)
        if worker_gate_error:
            self.audit.append((e.request_id, worker_gate_error))
            return worker_gate_error

        self._dispatch_once(plan, command_pairs)

        for source, status in e.source_receipts.items():
            if state[source] == "ok":
                continue
            state[source] = status

        all_ok = all(status == "ok" for status in state.values())
        if all_ok:
            if plan.operation == "access_export":
                self.ready_for_delivery.add(key)
                result = "ready_for_delivery_access_export"
            else:
                result = "completed_erase"
                self.completed_requests.add(key)
            self.audit.append((e.request_id, result))
            return result
        self.audit.append((e.request_id, "partial_completed"))
        return "partial_completed"

    def deliver_export(self, tenant_id: str, request_id: str, policy_version: str, now: datetime) -> str:
        key = self._request_key(tenant_id, request_id, "access_export")
        plan = self.plans.get(key)
        if plan is None:
            return "delivery_plan_not_found"
        if key not in self.ready_for_delivery:
            return "delivery_not_ready"
        if policy_version != plan.approved_policy_version:
            return "delivery_blocked_policy_version_conflict"
        worker_gate_error = self._worker_gate(plan, now)
        if worker_gate_error:
            return f"delivery_blocked_{worker_gate_error}"

        self.ready_for_delivery.remove(key)
        self.completed_requests.add(key)
        self.audit.append((request_id, "completed_access_export"))
        return "completed_access_export"

if __name__ == "__main__":
    now = datetime(2026, 12, 22, 2, 0, 0)
    engine = DSAREngine()
    engine.register_plan(RequestPlan("t1", "REQ-1", "access_export", "v3", ("crm",), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-2", "erase", "v3", ("crm",), True, True, True, True, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-3", "access_export", "v3", ("crm", "itsm"), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t2", "REQ-9", "access_export", "v3", ("crm",), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-5", "access_export", "v3", ("crm",), True, True, True, False, False, now))
    engine.register_plan(RequestPlan("t1", "REQ-6", "erase", "v3", ("crm",), True, True, True, False, True, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-7", "access_export", "v3", ("crm", "itsm"), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-10", "access_export", "v3", ("crm", "itsm"), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("t1", "REQ-11", "access_export", "v3", ("crm",), True, True, True, False, False, now + timedelta(hours=8)))

    cases = [
        ("hold_blocks_erase", DSAREvent("t1", "REQ-2", "e2", "erase", "v3", {"crm": "ok"}), "blocked_legal_hold_conflict"),
        ("partial_source_failure", DSAREvent("t1", "REQ-3", "e3", "access_export", "v3", {"crm": "ok", "itsm": "failed"}), "partial_completed"),
        ("partial_followup_to_ready", DSAREvent("t1", "REQ-3", "e4", "access_export", "v3", {"itsm": "ok"}), "ready_for_delivery_access_export"),
        ("same_event_replay", DSAREvent("t1", "REQ-3", "e4", "access_export", "v3", {"itsm": "ok"}), "duplicate_event_replay_ignored"),
        ("same_event_cross_tenant_ok", DSAREvent("t2", "REQ-9", "e4", "access_export", "v3", {"crm": "ok"}), "ready_for_delivery_access_export"),
        ("expired_request", DSAREvent("t1", "REQ-5", "e5", "access_export", "v3", {"crm": "ok"}), "expired_request"),
        ("revoked_request", DSAREvent("t1", "REQ-6", "e6", "erase", "v3", {"crm": "ok"}), "revoked_request"),
        ("operation_conflict", DSAREvent("t1", "REQ-7", "e7", "erase", "v3", {"crm": "ok"}), "operation_conflict"),
        ("unknown_or_missing_source_keeps_partial", DSAREvent("t1", "REQ-10", "e10", "access_export", "v3", {"crm": "ok"}), "partial_completed"),
        ("policy_version_conflict", DSAREvent("t1", "REQ-10", "e11", "access_export", "v2", {"itsm": "ok"}), "policy_version_conflict"),
        ("invalid_operation_delete", DSAREvent("t1", "REQ-11", "e12", "delete", "v3", {"crm": "ok"}), "invalid_operation"),
        ("invalid_receipt_status_type", DSAREvent("t1", "REQ-11", "e13", "access_export", "v3", {"crm": []}), "invalid_receipt_status_type"),  # type: ignore[dict-item]
        ("invalid_receipt_source_scope", DSAREvent("t1", "REQ-11", "e14", "access_export", "v3", {"erp": "ok"}), "invalid_receipt_source_scope"),
    ]

    for label, event, expected in cases:
        got = engine.process(event, now)
        print(label, got)
        assert got == expected, f"{label}: expected {expected}, got {got}"

    # 严格 bool 校验（计划注册阶段）
    try:
        engine.register_plan(RequestPlan("tX", "REQ-X", "access_export", "v3", ("crm",), "false", True, True, False, False, now + timedelta(hours=8)))  # type: ignore[arg-type]
        raise AssertionError("invalid identity_verified type not rejected")
    except ValueError as ex:
        assert str(ex) == "invalid_identity_verified_type"

    # 计划重放幂等不丢状态；冲突更新显式拒绝
    req3_key = ("t1", "REQ-3", "access_export")
    req3_state_before = dict(engine.source_state[req3_key])
    engine.register_plan(RequestPlan("t1", "REQ-3", "access_export", "v3", ("crm", "itsm"), True, True, True, False, False, now + timedelta(hours=8)))
    assert engine.source_state[req3_key] == req3_state_before
    try:
        engine.register_plan(RequestPlan("t1", "REQ-3", "access_export", "v4", ("crm", "itsm"), True, True, True, False, False, now + timedelta(hours=8)))
        raise AssertionError("conflicting plan update not rejected")
    except ValueError as ex:
        assert str(ex) == "conflicting_plan_update_requires_manual_review"
    assert engine.source_state[req3_key] == req3_state_before

    # access_export 到交付前终态分离：先 ready，再 delivery gate 完成
    assert engine.deliver_export("t1", "REQ-3", "v3", now) == "completed_access_export"
    assert engine.process(DSAREvent("t1", "REQ-3", "e4b", "access_export", "v3", {}), now) == "request_already_completed"
    assert engine.deliver_export("t1", "REQ-3", "v3", now) == "delivery_not_ready"
    assert engine.deliver_export("t2", "REQ-9", "v2", now) == "delivery_blocked_policy_version_conflict"

    # command_id 无歧义：tenant/request 含分隔符时不得冲突
    engine.register_plan(RequestPlan("a|b", "c", "access_export", "v3", ("crm",), True, True, True, False, False, now + timedelta(hours=8)))
    engine.register_plan(RequestPlan("a", "b|c", "access_export", "v3", ("crm",), True, True, True, False, False, now + timedelta(hours=8)))
    assert engine.process(DSAREvent("a|b", "c", "pipe-1", "access_export", "v3", {"crm": "ok"}), now) == "ready_for_delivery_access_export"
    assert engine.process(DSAREvent("a", "b|c", "pipe-2", "access_export", "v3", {"crm": "ok"}), now) == "ready_for_delivery_access_export"
    pipe_ids = [cmd for (t, r, s, cmd) in engine.outbox if (t, r, s) in {("a|b", "c", "crm"), ("a", "b|c", "crm")}]
    assert len(pipe_ids) == 2 and len(set(pipe_ids)) == 2

    # fan-out 预校验：任一 source command_id 超长时不允许部分派发，也不写 seen_event
    before_outbox = len(engine.outbox)
    before_queued = engine.queued_command_count
    before_seen = len(engine.seen_events)
    engine.register_plan(RequestPlan("t-long", "REQ-LONG", "access_export", "v3", ("crm", "x" * 130), True, True, True, False, False, now + timedelta(hours=8)))
    long_event = DSAREvent("t-long", "REQ-LONG", "e-long", "access_export", "v3", {"crm": "ok"})
    assert engine.process(long_event, now) == "command_id_too_long"
    assert engine.process(long_event, now) == "command_id_too_long"
    assert len(engine.outbox) == before_outbox
    assert engine.queued_command_count == before_queued
    assert len(engine.seen_events) == before_seen

    # 5 个量化 Q&A 公式断言（synthetic）
    req = Decimal("18000")
    savings_per_request = Decimal("7.5") / Decimal("60") * Decimal("58")
    monthly_savings = req * savings_per_request
    break_even = int((Decimal("82000") / savings_per_request).to_integral_value(rounding=ROUND_CEILING))
    seats_ratio = (req * Decimal("0.28") * Decimal("6.2")) / (Decimal("22") * Decimal("390") * Decimal("0.78"))
    required_seats = int(seats_ratio.to_integral_value(rounding=ROUND_CEILING))
    hold_review_hours = req * Decimal("0.11") * Decimal("14") / Decimal("60")
    followup_hours = req * Decimal("0.09") * Decimal("11") / Decimal("60")
    blocked_duplicate_actions = req * Decimal("0.017") * Decimal("0.996")

    assert savings_per_request == Decimal("7.25")
    assert monthly_savings == Decimal("130500.00")
    assert break_even == 11311
    assert str(seats_ratio).startswith("4.669176976869")
    assert required_seats == 5
    assert hold_review_hours == Decimal("462")
    assert followup_hours == Decimal("297")
    assert blocked_duplicate_actions == Decimal("304.776")

    # partial 后补齐完成时不重发已成功源动作；policy 版本冲突/形状错误不新增命令
    assert engine.queued_command_count == 7, f"expected 7 queued commands, got {engine.queued_command_count}"
    assert len({cmd for (_, _, _, cmd) in engine.outbox}) == engine.queued_command_count
    print("queued_command_count", engine.queued_command_count)
    print("audit_rows", len(engine.audit))
    print("formula_assertions_ok", seats_ratio)
```
- 边界：
  - 纯内存离线演示；
  - 不调用云服务；
  - 不处理真实个人数据；
  - 不执行真实不可逆删除动作；
  - 计数器仅表示“已入队源动作命令数”，不等于真实外部系统副作用执行数；
  - 生产 source worker 在副作用前仍需二次执行主体/用途/审批/撤销/hold 门禁；
  - 撤销仅阻断后续动作，不能自动逆转已生效删除。

## 24）SDK 适配示例（lazy 绑定 + 多源 fan-out 稳定命令 ID）
```python
from dataclasses import dataclass
import json
from typing import Any, Protocol
from typing import Literal

@dataclass(frozen=True)
class SourceActionRecord:
    tenant_id: str
    request_id: str
    source_id: str
    event_id: str
    operation: Literal["access_export", "erase"]
    payload_json: str

class MessageFactory(Protocol):
    def __call__(self, *, body: str, message_id: str, session_id: str, application_properties: dict[str, str]) -> Any: ...

def bind_servicebus_message() -> MessageFactory:
    from azure.servicebus import ServiceBusMessage
    return ServiceBusMessage  # type: ignore[return-value]

def _stable_id(parts: list[str], label: str) -> str:
    value = json.dumps(parts, ensure_ascii=True, separators=(",", ":"))
    if len(value) > 128:
        raise ValueError(f"{label}_too_long")
    return value

def build_source_action_message(rec: SourceActionRecord, message_factory: MessageFactory | None = None) -> Any:
    message_factory = message_factory or bind_servicebus_message()
    message_id = _stable_id([rec.tenant_id, rec.request_id, rec.source_id, rec.operation, "cmd-v1"], "message_id")
    session_id = _stable_id([rec.tenant_id, rec.request_id, rec.operation], "session_id")
    return message_factory(
        body=rec.payload_json,
        message_id=message_id,
        session_id=session_id,
        application_properties={"business_key": json.dumps([rec.tenant_id, rec.request_id, rec.operation], ensure_ascii=True, separators=(",", ":"))},
    )

if __name__ == "__main__":
    captured: dict[str, Any] = {}
    calls = {"n": 0}
    def fake_factory(**kwargs: Any) -> dict[str, Any]:
        calls["n"] += 1
        captured.update(kwargs)
        return {"mock": True, **kwargs}

    crm = SourceActionRecord("tenant-a", "REQ-22", "crm", "ingress-e", "access_export", "{\"operation\":\"access_export\"}")
    itsm = SourceActionRecord("tenant-a", "REQ-22", "itsm", "ingress-e", "access_export", "{\"operation\":\"access_export\"}")
    msg1 = build_source_action_message(crm, fake_factory)
    msg2 = build_source_action_message(itsm, fake_factory)
    msg1_retry = build_source_action_message(crm, fake_factory)

    assert msg1["message_id"] != msg2["message_id"]  # 多源 fan-out 不能共享 MessageId
    assert msg1["message_id"] == msg1_retry["message_id"]  # 同命令重试保持稳定
    assert msg1["session_id"] == msg2["session_id"]
    assert captured["body"] == "{\"operation\":\"access_export\"}"
    assert calls["n"] == 3

    before_errors = calls["n"]
    try:
        build_source_action_message(SourceActionRecord("t"*60, "r"*60, "s"*20, "evt", "erase", "{\"operation\":\"erase\"}"), fake_factory)
        raise AssertionError("expected message_id/session_id length rejection")
    except ValueError as ex:
        assert str(ex) in {"message_id_too_long", "session_id_too_long"}
    assert calls["n"] == before_errors  # 抛错时不调用工厂（无副作用）
    print("sdk_adapter_mock_call_ok")
```
- 说明：
  - `message_id` 是每个 source action 的传输命令身份，不等同业务授权幂等键；
  - `session_id` 仅保证同会话内顺序，不代表跨服务全局去重；
  - 本段仅验证 mock 契约，不代表已完成真实 SDK 云侧互操作验证。

## 25）学习入口与来源边界
- H5 通用入口（可点击）：[Selector workbench](../../workshops/azure-agent-infra/selector.html)
- 该入口是通用学习工作台，当前不宣称已具备本题专属交互参数面板。

- 于 **2026-12-22（BJT）** 查阅公开资料（逐项状态）：
  1. Foundry Agent Service（可读）  
     `https://learn.microsoft.com/en-us/azure/foundry/agents/overview`
  2. Durable Functions（可读）  
     `https://learn.microsoft.com/en-us/azure/durable-task/durable-functions/durable-functions-overview`
  3. Service Bus 重复检测（可读）  
     `https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection`
  4. Microsoft Purview 总览（可读）  
     `https://learn.microsoft.com/en-us/purview/purview`
  5. Purview Data Map（可读；明确“新 data governance 账户不可新建、存量维护至 2027-11-12，Purview 安全/合规能力不退休”）  
     `https://learn.microsoft.com/en-us/purview/data-map`
  6. Entra ID Governance（可读）  
     `https://learn.microsoft.com/en-us/entra/id-governance/`
  7. OneTrust 产品页（访问失败，重定向 404，标记 unverified）  
     `https://www.onetrust.com/products/privacy-automation/`
  8. OneTrust 官网定位页（可读，非产品深度证据）  
     `https://www.onetrust.com/`
  9. BigID 文档入口（可读）  
     `https://docs.bigid.com/`
  10. BigID 官网平台页（访问失败 403，标记 unverified）  
      `https://bigid.com/platform/`
  11. Temporal workflow execution（可读）  
      `https://docs.temporal.io/workflow-execution`

- 范围边界：
  - 本轮未做云部署验收；
  - 未执行真实 SDK 绑定云调用；
  - OneTrust/BigID 能力深度与报价仍保持 `unknown` / RFI（不可把访问失败条目视为已核实）；
  - 本文性能与成本数值均为 synthetic 规划输入，不是生产实测。

