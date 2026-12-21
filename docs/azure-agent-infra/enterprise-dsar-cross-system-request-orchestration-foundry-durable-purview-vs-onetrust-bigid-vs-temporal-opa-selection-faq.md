# 企业跨系统 DSAR（访问导出/删除申请）编排选型 FAQ：Route A（`Foundry` 只读摘要 + `Durable Functions`/`Logic Apps` 编排 + `Entra ID` 身份绑定 + `Purview` 发现 + 各源执行器）vs Route B（`OneTrust`/`BigID`）vs Route C（`Temporal` + `OPA` + 自建连接器）vs Route D（邮件/表格转发）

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
  - 元数据发现（`Purview`）仅用于发现与分类，不等于“万能删除执行器”。
- **人工法律平面**：
  - 法务/隐私审批队列。
  - 冲突例外处理与最终责任确认。

## 5）12 维四路线同口径对比矩阵
- **商业平台证据边界（RFI/POC 前未核实）**：Route B 描述为设计期假设与公开定位摘要，不视作本场景能力实证结论。

| 维度 | Route A：Foundry + Durable/Logic + Entra + Purview + 各源执行器 | Route B：OneTrust/BigID | Route C：Temporal + OPA + 自建连接器 | Route D：邮件/表格转发 |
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
- Purview 负责发现与分类辅助；实际删除/导出动作仍由各源执行器承担。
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

## 10）Mermaid：端到端架构边界图
```mermaid
flowchart LR
  subgraph CP[控制平面]
    P[策略库: hold/保留/授权矩阵]
    I[身份核验与用途绑定策略]
    V[编排与连接器版本治理]
  end

  subgraph DP[运行数据平面]
    G[入口网关与请求归一化]
    O[Durable/Logic 编排运行时]
    S[请求状态与证据账本]
    D[Purview 发现与分类元数据]
    X[源执行器: CRM/客服/HRIS/SaaS]
    R[逐源回执采集器]
    A["Foundry 助手（只读分类摘要）"]
  end

  subgraph HP[人工法律平面]
    L[法务审批队列]
    PR[隐私运营队列]
  end

  P --> O
  I --> G
  V --> O
  G --> O
  O --> D
  O --> X
  X --> R
  R --> S
  O --> S
  O --> L
  O --> PR
  A --> O
```

## 11）Mermaid：终止态/等待态明确流程图
```mermaid
flowchart TD
  A[请求进入] --> B[核实主体身份与用途绑定]
  B -->|未核实| T1([终止: blocked_unverified_identity])
  B -->|已核实| C[检查 legal hold 与保留策略]
  C -->|删除与 hold/保留冲突| T2([终止: blocked_legal_hold_conflict])
  C -->|通过| D[发现受影响源]
  D --> E[逐源执行动作]
  E --> F{逐源结果聚合}
  F -->|全部成功| T3([终止: completed])
  F -->|任一 timeout/unknown/failed| G[标记 partial 并进入后续跟进]
  G --> T4([终止: partial_completed])
  E -->|请求撤销或策略版本变化| H[重做身份与策略校验]
  H -->|失败| T5([终止: revoked_or_policy_mismatch])
  H -->|通过| E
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
  - `RequiredSeats = ceil(18000*0.28*6.2/(22*390*0.78)) = ceil(4.675) = 5`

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

## 23）离线 dry-run Demo（身份门禁、hold 阻断、逐源 partial）
```python
from dataclasses import dataclass
from datetime import datetime, timedelta
from typing import Literal

@dataclass(frozen=True)
class DSAREvent:
    tenant_id: str
    request_id: str
    policy_version: str
    event_id: str
    operation: Literal["access_export", "erase"]
    identity_verified: bool
    legal_hold_conflict: bool
    revoked: bool
    expired_at: datetime
    source_outcomes: dict[str, Literal["ok", "timeout", "failed", "unknown"]]

class DSAREngine:
    def __init__(self) -> None:
        self.seen_events: set[tuple[str, str]] = set()
        self.executed_business: set[tuple[str, str, str]] = set()
        self.audit: list[tuple[str, str]] = []
        self.execution_count = 0

    @staticmethod
    def _business_key(e: DSAREvent) -> tuple[str, str, str]:
        return (e.tenant_id, e.request_id, e.policy_version)

    def process(self, e: DSAREvent, now: datetime) -> str:
        tenant_event = (e.tenant_id, e.event_id)
        if tenant_event in self.seen_events:
            self.audit.append((e.request_id, "duplicate_event_replay_ignored"))
            return "duplicate_event_replay_ignored"
        self.seen_events.add(tenant_event)

        if not e.identity_verified:
            self.audit.append((e.request_id, "blocked_unverified_identity"))
            return "blocked_unverified_identity"
        if e.legal_hold_conflict and e.operation == "erase":
            self.audit.append((e.request_id, "blocked_legal_hold_conflict"))
            return "blocked_legal_hold_conflict"
        if e.revoked:
            self.audit.append((e.request_id, "revoked_request"))
            return "revoked_request"
        if now >= e.expired_at:
            self.audit.append((e.request_id, "expired_request"))
            return "expired_request"

        key = self._business_key(e)
        if key in self.executed_business:
            self.audit.append((e.request_id, "duplicate_business_execution_blocked"))
            return "duplicate_business_execution_blocked"
        self.executed_business.add(key)
        self.execution_count += 1

        values = set(e.source_outcomes.values())
        if values == {"ok"}:
            self.audit.append((e.request_id, "completed"))
            return "completed"
        self.audit.append((e.request_id, "partial_completed"))
        return "partial_completed"

if __name__ == "__main__":
    now = datetime(2026, 12, 22, 2, 0, 0)
    engine = DSAREngine()
    base = dict(policy_version="v3")

    cases = [
        ("identity_unverified", DSAREvent(tenant_id="t1", request_id="REQ-1", event_id="e1", operation="access_export", identity_verified=False, legal_hold_conflict=False, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok"}, **base), "blocked_unverified_identity"),
        ("hold_blocks_erase", DSAREvent(tenant_id="t1", request_id="REQ-2", event_id="e2", operation="erase", identity_verified=True, legal_hold_conflict=True, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok"}, **base), "blocked_legal_hold_conflict"),
        ("partial_source_failure", DSAREvent(tenant_id="t1", request_id="REQ-3", event_id="e3", operation="access_export", identity_verified=True, legal_hold_conflict=False, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok","itsm":"failed"}, **base), "partial_completed"),
        ("same_business_new_event", DSAREvent(tenant_id="t1", request_id="REQ-3", event_id="e4", operation="access_export", identity_verified=True, legal_hold_conflict=False, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok","itsm":"ok"}, **base), "duplicate_business_execution_blocked"),
        ("same_event_cross_tenant_ok", DSAREvent(tenant_id="t2", request_id="REQ-9", event_id="e4", operation="access_export", identity_verified=True, legal_hold_conflict=False, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok"}, **base), "completed"),
        ("expired_request", DSAREvent(tenant_id="t1", request_id="REQ-5", event_id="e5", operation="access_export", identity_verified=True, legal_hold_conflict=False, revoked=False, expired_at=now, source_outcomes={"crm":"ok"}, **base), "expired_request"),
        ("revoked_request", DSAREvent(tenant_id="t1", request_id="REQ-6", event_id="e6", operation="erase", identity_verified=True, legal_hold_conflict=False, revoked=True, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok"}, **base), "revoked_request"),
        ("legal_completion", DSAREvent(tenant_id="t1", request_id="REQ-7", event_id="e7", operation="access_export", identity_verified=True, legal_hold_conflict=False, revoked=False, expired_at=now + timedelta(hours=8), source_outcomes={"crm":"ok","itsm":"ok"}, **base), "completed"),
    ]

    for label, event, expected in cases:
        got = engine.process(event, now)
        print(label, got)
        assert got == expected, f"{label}: expected {expected}, got {got}"

    assert engine.execution_count == 3, f"expected 3 executions, got {engine.execution_count}"
    print("execution_count", engine.execution_count)
    print("audit_rows", len(engine.audit))
```
- 边界：
  - 纯内存离线演示；
  - 不调用云服务；
  - 不处理真实个人数据；
  - 不执行真实不可逆删除动作。

## 24）SDK 适配示例（可注入 mock，不发真实云消息）
```python
from dataclasses import dataclass
import json
from typing import Any, Protocol

@dataclass(frozen=True)
class SourceActionRecord:
    tenant_id: str
    request_id: str
    source_id: str
    event_id: str
    payload_json: str

class MessageFactory(Protocol):
    def __call__(self, *, body: str, message_id: str, session_id: str, application_properties: dict[str, str]) -> Any: ...

def build_source_action_message(rec: SourceActionRecord, message_factory: MessageFactory) -> Any:
    message_id = json.dumps([rec.tenant_id, rec.event_id], ensure_ascii=True, separators=(",", ":"))
    session_id = json.dumps([rec.tenant_id, rec.request_id, rec.source_id], ensure_ascii=True, separators=(",", ":"))
    if len(message_id) > 128:
        raise ValueError("message_id_too_long")
    if len(session_id) > 128:
        raise ValueError("session_id_too_long")
    return message_factory(
        body=rec.payload_json,
        message_id=message_id,
        session_id=session_id,
        application_properties={"business_id": session_id},
    )

if __name__ == "__main__":
    captured: dict[str, Any] = {}
    calls = {"n": 0}
    def fake_factory(**kwargs: Any) -> dict[str, Any]:
        calls["n"] += 1
        captured.update(kwargs)
        return {"mock": True, **kwargs}

    msg = build_source_action_message(SourceActionRecord("tenant-a", "REQ-22", "crm", "evt-11", "{\"op\":\"access\"}"), fake_factory)
    assert msg["message_id"] == "[\"tenant-a\",\"evt-11\"]"
    assert msg["session_id"] == "[\"tenant-a\",\"REQ-22\",\"crm\"]"
    assert captured["body"] == "{\"op\":\"access\"}"
    print("sdk_adapter_mock_call_ok")
```
- 说明：`session_id` 仅保证该会话内顺序，不代表法律依据判定，也不替代业务幂等账本。

## 25）学习入口与来源边界
- H5 通用入口（可点击）：[Selector workbench](../../workshops/azure-agent-infra/selector.html)
- 该入口是通用学习工作台，当前不宣称已具备本题专属交互参数面板。

- 于 **2026-12-22（BJT）** 查阅公开资料：
  1. Foundry Agent Service  
     `https://learn.microsoft.com/en-us/azure/foundry/agents/overview`
  2. Durable Functions  
     `https://learn.microsoft.com/en-us/azure/durable-task/durable-functions/durable-functions-overview`
  3. Service Bus 重复检测  
     `https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection`
  4. Purview Catalog 概览  
     `https://learn.microsoft.com/en-us/purview/catalog-overview`
  5. Entra ID Governance  
     `https://learn.microsoft.com/en-us/entra/id-governance/`
  6. OneTrust 产品定位页  
     `https://www.onetrust.com/products/privacy-automation/`
  7. BigID 平台定位页  
     `https://bigid.com/platform/`
  8. Temporal workflow execution  
     `https://docs.temporal.io/workflow-execution`

- 范围边界：
  - 本轮未做云部署验收；
  - 未执行真实 SDK 绑定云调用；
  - 商业平台能力深度与报价仍保持 `unknown` / RFI；
  - 本文性能与成本数值均为 synthetic 规划输入，不是生产实测。

